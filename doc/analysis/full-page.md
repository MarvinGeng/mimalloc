# mimalloc 的 full page 如何移出分配队列，又如何回来

本文针对提交 `8c532c32c3c96e5ba1f2283e032f69ead8add00f`（[版本宏 217](../../include/mimalloc.h#L11)，2.1.7）。下文的 page 指 mimalloc 管理的一张页，页内所有块的规格相同。实验采用 Windows x64，未启用 padding、secure 或 `MI_HUGE_PAGE_ABANDON`。

**判断页是否在 full 队列里，读 `in_full`。判断能否立即分配，读 `free`。判断是否还有扩容空间，比较 `capacity` 和 `reserved`。** 三个判断发生在不同时间。以 4 KiB 块为例，一个页装下 16 块。第 16 次申请成功后它仍在原队列，第 17 次申请找不到块才将它移入 `MI_BIN_FULL`。随后在原线程释放一块，页就回到原规格队列的尾部。

[页布局与 span 分配](README.md) · [三条路径总览](figures/overview.svg) · [全部流程图](flows.html#full-flow) · [放大主图](figures/full-flow.svg)

![从普通页移入 full，到释放后移回队尾或交还整页](figures/preview/full-flow.png)

## 1. 怎样识别一张满页

每个 heap 的 `pages[]` 包含按规格划分的双向队列，另有两个特殊队列。`MI_BIN_HUGE = 73` 用于 large 和 huge 分配，`MI_BIN_FULL = 74` 混放从普通队列移出的不同规格的页。full 队列的 `block_size` 是识别队列的哨兵值，移队时页自身的 `block_size` 保留真实规格。常规分配只查目标规格队列，长时间没有空位的页因而无需反复参与搜索。

依据见 [bin 常量](../../include/mimalloc/types.h#L193-L201)、[heap 布局](../../include/mimalloc/types.h#L500-L545)、[队列初始化](../../src/init.c#L54-L68) 和 [选择页所属队列](../../src/page-queue.c#L144-L164)。

| 观察值 | 能确定什么 | 还要检查什么 |
| --- | --- | --- |
| `free == NULL` | 快路径此刻取不到块 | `local_free`、跨线程释放、剩余可扩容量 |
| `used == capacity` | 已初始化的块都还计在 `used` 中 | 可能仍有 `capacity < reserved`，也可能有待处理的远程释放 |
| `used == reserved` | 计数上整页已用满 | 可能尚未再次找页，或其他线程刚归还了块 |
| `flags.x.in_full == 1` | 稳定状态下挂在 `heap->pages[MI_BIN_FULL]` | 队列迁移之后也可能收到了空闲块 |
| `used == 0` | 所有块都已在本页完成释放记账 | 进入空页处理，可能保留也可能交回 segment |

[页结构](../../include/mimalloc/types.h#L303-L339)的 `reserved` 来自可用页字节数除以块大小。页起始地址可能有对齐调整或额外偏移，不能对所有规格直接用标称页大小计算。`capacity` 记录已经建立空闲链的块数，包括后来被分配出去的块。[初始化与扩容](../../src/page.c#L599-L708)会分批建立链表。默认 `MI_SECURE=0` 时每批最多取 `max(4, floor(4096 / block_size))` 块，再受剩余容量限制。4 KiB 示例每次扩 4 块。

在所有者完成一次操作、页状态稳定时，[调试断言](../../src/page.c#L80-L112)检查以下关系。

```text
used + len(free) + len(local_free) = capacity <= reserved
```

尚未收取的 `xthread_free` 块和 heap 延迟链上的本页块都还计在 `used` 里。把它们再加到左侧会重复计数。只读 `used` 也无法精确回答应用还持有多少块。[可用性辅助函数](../../include/mimalloc/internal.h#L572-L596)中，`mi_page_immediate_available` 只看 `free`，`mi_page_has_any_available` 判断 `used < reserved` 或页级远程链非空。后者用于回收废弃段时筛选页。

## 2. 分配慢路径何时移队

`_mi_page_malloc_zero` 弹出 `free` 链头并执行 `used++`，成功路径到此已完成页记账。它没有“拿到最后一块就移队”的操作。小请求可通过 `pages_free_direct` 直达页，链空才转通用分配。较大请求直接进入 `_mi_malloc_generic`。以默认 x64 为例，直达路径的请求上限为 1 KiB，4 KiB 示例每次都经过通用路径。

入口见 [alloc.c 的取块逻辑](../../src/alloc.c#L28-L42)、[请求分流](../../src/alloc.c#L116-L165)、[直达表取页](../../include/mimalloc/internal.h#L434-L439) 和 [通用分配](../../src/page.c#L899-L942)。

![普通分配从挑选候选页到进入 full 的决策过程](figures/full-allocate.svg)

[`mi_find_free_page` 与 `mi_page_queue_find_free_ex`](../../src/page.c#L715-L795)分两层检查。先尝试队首，通常收一次链就能返回。`MI_SECURE >= 3` 时队首有机会先随机扩容。队首未命中才进入循环，从首项开始按图检查。循环里先保存 `next`，因为移队会覆盖页的链接。最终只有 **收集后仍取不到块且已无扩容空间** 才执行 `mi_page_to_full`。没有按 7/8 等使用率阈值提前迁移。

如果原队列耗尽，先执行 `_mi_heap_collect_retired(heap, false)`，再走 `mi_page_fresh`。第一次取新页返回 `NULL` 时会重查一次，因为接管废弃段可能已把合适的页直接放入 heap。若 `mi_find_page` 最终仍失败，外层通用分配还有一次强制收集和重试。[large / huge 分流](../../src/page.c#L827-L893)绕开这套普通队列搜索。

## 3. 移队改变哪些字段

移队只改变页在同一 heap 中的队列位置。`xheap`、所属线程、`page_start` 和 `block_size` 都保持不变。即使页中有长期存活的对象，也无需搬迁任何块。

[`mi_page_to_full`、`_mi_page_unfull`](../../src/page.c#L349-L372)共用 [`mi_page_queue_enqueue_from`](../../src/page-queue.c#L268-L305)。下表以原队列 `P → Q`、full 队列 `F` 为例。

| 时刻 | 普通队列 | full 队列 | P 的 `in_full` | `heap->page_count` |
| --- | --- | --- | --- | --- |
| 移出前 | P → Q | F | 0 | 不变 |
| P 进入 full | Q | F → P | 1 | 不变 |
| P 释放一块，仍有在用块 | Q → P | F | 0 | 不变 |

迁移先修补来源队列的前后指针和首尾，再把页接到目标尾部。来源失去队首或目标从空变为非空时，调用 [`mi_heap_queue_first_update`](../../src/page-queue.c#L166-L206) 刷新适用的小规格直达表。空队列对应 `_mi_page_empty`。相比之下，新建或接管页调用 `mi_page_queue_push` 插在队首并增加页数，彻底摘页调用 `mi_page_queue_remove` 并减少页数。

退出 full 时，`mi_heap_page_queue_of` 会优先按 `in_full` 选队列。因此 `_mi_page_unfull` 暂时清除此位以计算原规格队列，随后恢复此位，再交给迁移函数写最终状态。这个临时动作由拥有页的线程执行。跨线程释放方不修改这些双向链表。

进入 full 后还会做一次 `_mi_page_free_collect(page, false)`，尽量接收迁移附近到达的远程释放。此函数只整理块链和计数，不会主动执行 unfull。一个已收到空闲块的页可以暂时仍挂在 full 队列。

## 4. 释放怎样把页带回普通队列

### 4.1 本地释放

![本地释放和延迟释放在所有者线程合流，先判断是否为空再判断是否移队](figures/full-unfull.svg)

[`mi_free`](../../src/free.c#L136-L161) 比较当前线程 ID 与 `segment->thread_id`。本地释放时，`flags.full_aligned` 把 `in_full` 和 `has_aligned` 合在一次判断中。两位均为零才跳过满页检查。有任一位就走 `mi_free_generic_local`，必要时先将对齐后的内部指针还原到真实块起点。

[`mi_free_block_local`](../../src/free.c#L30-L54) 按下面的优先级处理。

1. 将块压入 `local_free`，执行 `--used`。这块内存要等空闲链整理后才能从 `free` 取出。
2. 若结果为 0，直接调用 `_mi_page_retire`。仍在 full 队列的空页属于特殊队列，跳过保留期，直接 `_mi_page_free`。
3. 只有结果非零且 `check_full && in_full` 成立，才执行 `_mi_page_unfull`。本地只还一块就可以触发，无需等到半空。

第 2 条可以在跨线程批量归还时稳定观察到。其他块先被收取，最后处理 heap 延迟链上的块，使 `used` 直接从 1 变 0。

### 4.2 远程释放的两条链

![释放者根据低两位选择页级远程链或 heap 延迟链](figures/full-remote.svg)

跨线程释放通过 [`mi_free_block_mt`](../../src/free.c#L239-L289) 进入 [`mi_free_block_delayed_mt`](../../src/free.c#L193-L237)。这里假定段仍归原线程所有。页的原子字段 `xthread_free` 将链头指针与低两位的状态合在一起，两个部分都由 CAS 更新。`mi_tf_set_block` 保留状态，`mi_tf_set_delayed` 保留链头。参见 [状态定义](../../include/mimalloc/types.h#L242-L247) 和 [拆装函数](../../include/mimalloc/internal.h#L535-L570)。

| 低两位 | 当前远程释放者的操作 | 为什么这样做 |
| --- | --- | --- |
| `0 · MI_USE_DELAYED_FREE` | CAS 抢到 `FREEING`，读取 `xheap`，把当前块压入 `heap->thread_delayed_free`，最后改为 `NO` | 让所有者从 heap 层找到这张页，尤其是常规分配不再扫描的 full 页 |
| `1 · MI_DELAYED_FREEING` | 其他释放者直接压入页级链，保留该标志 | 已有一个线程在访问 heap，卸下 heap 前要等它完成 |
| `2 · MI_NO_DELAYED_FREE` | 直接压入页级链 | 本轮已有块承担通知，后续块可以批量收取 |
| `3 · MI_NEVER_DELAYED_FREE` | 直接压入页级链，普通重置无法覆盖 | 正在脱离或已经脱离 heap，接管后才恢复 |

**进入 `mi_free_block_delayed_mt` 后，分流只看延迟标志。** `MI_USE_DELAYED_FREE` 指定下一次远程释放如何通知 heap，单凭这个值无法断定已有块等待处理。新页初始化时 `xthread_free == 0`，低位已是 `MI_USE_DELAYED_FREE`。[`mi_page_to_full`](../../src/page.c#L364-L372) 也没有切换该标志。源码中把首次延迟释放描述为只出现在 full 页的注释，不能用作本版本的分支条件。普通页同样会让第一个远程释放的块进入 heap 链。

### 4.3 所有者为什么先恢复通知，再处理两条链

以线程 A 持有满页 P，线程 B 依次释放 P 中的块 x 和 y 为例。以下时序假设在 B 完成前 A 没有运行收集。

![远程线程归还两个块、原线程收取通知和移队的时序](figures/full-sequence.svg)

[`_mi_heap_delayed_free_partial`](../../src/page.c#L313-L343) 原子摘下当前 heap 链，逐块调用 [`_mi_free_delayed_block`](../../src/free.c#L163-L187)。处理顺序有三个关键点。

- **先恢复通知。** 若先收页级链，再从 `NO` 改为 `USE`，中间新来的释放可能只进页链。此时旧通知已经被取走，新释放又没产生通知，full 页可能长期无人处理。先恢复后，新来的释放者可以独立产生下一轮通知。
- **再扣除页级链上的块。** [`_mi_page_thread_free_collect`](../../src/page.c#L181-L248) 用 CAS 摘链并保留标志，遍历计数，接入 `local_free`，按实际数量扣减 `used`。若 `free` 为空则整体转入 `free`。最后用 `track_stats=false, check_full=true` 处理 x，避免重复统计，也确保最后一个块能触发空页处理。
- **竞争未结束时重试。** 若遇到 `FREEING`，[尝试切换函数](../../src/page.c#L140-L171) 最多让出执行权 4 次，仍未完成就返回失败。partial 将该块放回 heap 链继续处理其他块。`_mi_heap_delayed_free_all` 则循环到本轮全部成功。通用分配通常只调用 partial，显式收集或线程退出会调用 all。

因此远程 `mi_free` 返回不意味着页已经移队。原线程如果持续命中其他规格的直达快路径，处理延迟链的时点也会推后。

## 5. 与 retire 和 abandon 的交点

| 触发事件 | full 页的结果 |
| --- | --- |
| 一批远程释放使 `used` 归零 | 仍属特殊队列，`_mi_page_retire` 直接将页交还 segment |
| 已 unfull，后来最后一块被释放 | 重新按普通队列是否仅有这一页来决定保留 |
| 原线程退出时仍有在用块 | heap 遍历包含 full 队列。禁用新 heap 通知、排空已有通知后，摘页并清除 `in_full` 和 heap 指针 |
| 其他线程接管仍然满的页 | `_mi_page_reclaim` 按规格插入队首。下次分配搜索时才重新判断是否移入 full |

源码见 [空页决策](../../src/page.c#L440-L470)、[全队列遍历](../../src/heap.c#L26-L52)、[摘页](../../src/page.c#L375-L405) 和 [接管入队](../../src/page.c#L256-L270)。延伸阅读见 [retire](retire.md) 与 [abandon](abandon.md)。

## 6. 可复现实验

下面是一次运行中对**第一页**的采样。`heapQ` 表示 heap 延迟链非空，`pageQ` 表示该页远程链非空。工作线程结束后再读状态，避免读到尚未完成的更新。

| 采样点 | used | capacity | reserved | in_full | 低两位 | heapQ | pageQ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 分配 4 块 | 4 | 4 | 16 | 0 | 0 | 0 | 0 |
| 分配 16 块 | 16 | 16 | 16 | 0 | 0 | 0 | 0 |
| 分配第 17 块 | 16 | 16 | 16 | 1 | 0 | 0 | 0 |
| 工作线程释放两块并结束 | 16 | 16 | 16 | 1 | 2 | 1 | 1 |
| 原线程处理延迟链 | 14 | 16 | 16 | 0 | 0 | 0 | 0 |

最后输出 `tail=1`。另做三次变体实验，每次都相应调整清理范围，保证每块只释放一次。

- 只分配 4 块就让工作线程归还两块，观察到 `in_full=0, flag=2, heapQ=1, pageQ=1`，验证普通页同样使用 heap 延迟链。
- 分配 17 块后由原线程直接释放第 1 块，观察到 `used=15, in_full=0, tail=1`。
- 让工作线程归还前 16 块，排空后 full 队列为空，heap 只剩第 17 块所在的页。这时应改查队列和 `page_count`，不要解引用已交还的 P。

在仓库根目录启动已配置 Windows SDK、MSVC 头文件与库路径的 x64 Developer PowerShell，将下方程序保存为 `full.c`。实验用 Clang 22.1.0 单独编译，直接包含 `src/static.c` 以读取内部状态，无需再链接 mimalloc。程序只用于该提交的白盒验证。

```powershell
clang -std=c11 -O1 -DNDEBUG -DMI_STAT=1 -DMI_WIN_NOREDIRECT=1 -Iinclude -Isrc full.c -o full.exe -lpsapi -lshell32 -luser32 -ladvapi32 -lbcrypt
.\full.exe
```

```c
#include "static.c"
#include <stdio.h>

static void* b[17];

static DWORD WINAPI remote(LPVOID arg) {
  (void)arg;
  mi_free(b[0]);
  mi_free(b[1]);
  return 0;
}

static void show(mi_page_t* p) {
  printf("used=%u cap=%u res=%u full=%d flag=%d heapQ=%d pageQ=%d\n",
    (unsigned)p->used, (unsigned)p->capacity, (unsigned)p->reserved,
    mi_page_is_in_full(p), mi_page_thread_free_flag(p),
    mi_page_heap(p)->thread_delayed_free != NULL, mi_page_thread_free(p) != NULL);
}

int main(void) {
  mi_heap_t* h = mi_heap_get_default();
  for (int i = 0; i < 17; i++) {
    b[i] = mi_malloc(4096);
    if (!b[i]) return 1;
    if (i == 3 || i == 15 || i == 16) show(_mi_ptr_page(b[0]));
  }
  mi_page_t* p = _mi_ptr_page(b[0]);
  HANDLE t = CreateThread(NULL, 0, remote, NULL, 0, NULL);
  if (!t || WaitForSingleObject(t, INFINITE) != WAIT_OBJECT_0) return 2;
  CloseHandle(t);
  show(p);
  _mi_heap_delayed_free_all(h);
  show(p);
  printf("tail=%d\n", mi_page_queue(h,4096)->last == p);
  for (int i = 2; i < 17; i++) mi_free(b[i]);
  mi_collect(true);
  return 0;
}
```
