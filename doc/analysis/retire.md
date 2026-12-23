# mimalloc 的 retire 如何保留和回收空页

本文分析提交 `8c532c32c3c96e5ba1f2283e032f69ead8add00f`（[版本宏 217](../../include/mimalloc.h#L11)，2.1.7）。下文的页是 mimalloc 的 `mi_page_t`，每页装同一规格的块。文中数值按默认 Windows x64、`MI_SECURE=0`、无 padding 计算。

**当普通规格队列只剩一张页时，释放最后一块会让这张空页暂留在原队列。** 它仍归原 heap，随时可以复用。若一直空闲，默认小页在第 16 次有效的非强制扫描时到期，中页在第 4 次到期。只要显式调用 `mi_heap_collect(heap, false)`，后续遍历也会释放仍为空的页，无需等到倒计时结束。

[页布局与 span 分配](README.md) · [三条路径总览](figures/overview.svg) · [full page](full-page.md) · [abandon](abandon.md)

![空页保留、复用、倒计时到期和全堆收集](figures/preview/retire-flow.png)

[全部流程图](flows.html#retire-flow) · [放大主图](figures/retire-flow.svg)

## 为什么要保留最后一张空页

假设同一线程反复申请并释放一个 64 字节的对象，目标队列起初为空，期间没有其他分配或显式收集。每次释放都会使 `used` 归零。若此时立即交还页，下一次同规格请求就要重新查找并可能切分 span、初始化页、建立空闲链，再把页挂到队列中。如果恰好释放了整个段的最后一张页，还会引入段的交还与重新获取。

```text
mi_malloc(64)
    ├─ 首次申请，初始化页并建立空闲链
    └─ 分配一个 block，used = 1
             │
             ▼
         mi_free(p)
             ├─ used = 0
             ├─ 普通队列中只有这一页，retire_expire = 16
             └─ 页和已建立的空闲链留在原队列
                       │
                       ▼
                  mi_malloc(64)
                       └─ 复用同一页，used = 1
```

这里复用的是页，下一次拿到的块地址可能不同。这个策略利用了同一规格的分配请求常在短时间内重复出现的特点。仅在普通队列只剩一页时提供保留机会，可以减少同一规格同时积压多张空页的情况。若需求转向其他规格，后续缺页触发的扫描会逐步收回暂留的空间。

## 1. 从最后一个块到保留决策

![最后一块释放后如何选择保留或直接交还](figures/retire-decision.svg)

[`mi_free_block_local`](../../src/free.c#L30-L54) 将块挂到 `page->local_free`，执行 `--page->used`。减到 0 后直接调用 `_mi_page_retire`。仍有在用块时才可能走 `_mi_page_unfull`。因此即使原页挂在 full 队列，最后一块也有机会在该队列中直接触发空页决策。

跨线程释放时，归还的块可能还在 `heap->thread_delayed_free` 或页级 `xthread_free` 上，`used` 依旧包含它们。所有者处理 [`_mi_free_delayed_block`](../../src/free.c#L163-L187) 时先恢复延迟通知，再[收取页级链并扣减数量](../../src/page.c#L181-L248)，最后走本地路径处理通知块。因此最后一次减到 0 可能发生在所有者的下一次通用分配中。`mi_page_all_free` [只判断 `used == 0`](../../include/mimalloc/internal.h#L572-L577)，不会主动帮调用者收链。

[`_mi_page_retire`](../../src/page.c#L431-L470) 首先清除 `has_aligned`，因为页里已没有需要还原起点的对齐块。接下来按 **当前所在队列** 作决定。

| 当前队列和位置 | 处理结果 | 设计上的取舍 |
| --- | --- | --- |
| 普通队列，`first == page && last == page` | 设置 `retire_expire`，扩大 heap 的待扫描范围，原地返回 | 下一批同规格申请可复用页及已建好的空闲链 |
| 普通队列，还有其他页 | `_mi_page_free(page, pq, false)` | 队列还有候选页，减少空页滞留 |
| `MI_BIN_FULL` 或 `MI_BIN_HUGE` | 同样直接交还 | 两个特殊队列都不参与普通规格的复用搜索 |

这里的“唯一”只针对这一个普通队列。例如规格相同的 P 已在 full 队列，Q 独自在普通队列。Q 被清空时照样满足保留条件。反过来，普通队列中的另一页即使实际上已经用满，只要尚未移出，就会使 Q 失去保留资格。检查成本为常数，无需逐页统计实际可用空间。

[`mi_page_queue_is_special`](../../src/page-queue.c#L40-L50) 比较的是队列标称大小和 `MI_MEDIUM_OBJ_SIZE_MAX`。`_mi_page_retire` 中的 `bsize < MI_MAX_RETIRE_SIZE` 已被注释，恰好等于中等对象上限的普通页仍可保留。`page_no_retire` 也在**保留分支**递增。启用统计后，输出中的 [`-noretire`](../../src/stats.c#L333-L340) 表示避免立即交还的累计事件，不代表当前空页数。

## 2. 16 和 4 的来源

[`retire_expire`](../../include/mimalloc/types.h#L312-L320) 是页上 7 位的计数。`MI_RETIRE_CYCLES` 固定为 16，具体用 16 还是 4 取决于 `mi_page_block_size(page)`。按[尺寸宏](../../include/mimalloc/types.h#L164-L201)和[实际分配分支](../../src/segment.c#L1499-L1521)计算如下。

| 块规格，默认 x64 | 页的标称尺寸 | 进入保留分支时的初值 |
| --- | ---: | ---: |
| 不超过 `MI_SMALL_PAGE_SIZE / 4`，即 16 KiB | 64 KiB | 16 |
| 大于 16 KiB，且不超过 `MI_MEDIUM_PAGE_SIZE / 4`，即 128 KiB | 512 KiB | 4 |
| 超过 128 KiB，走 large 或 huge 分配 | 按所需空间分配 | 特殊队列直接释放 |

源码中小对象上限旁的注释写着 8 KiB。当前 x64 宏展开为 `(1 << (13 + 3)) / 4 = 16384` 字节，所以下文直接测试了 16 KiB 边界。还要区分两件事。

- `MI_SMALL_SIZE_MAX` 控制小请求直达快路径，等于 [128 个机器字](../../include/mimalloc.h#L123-L124)，x64 上为 1 KiB。2 KiB 的分配也可以在清空时保留 16 轮。
- 决策使用分配器的实际块大小。规格取整、padding 和额外的对齐空间都可能使块比请求更大。调试版本验证边界时应读 `page->block_size`。

## 3. 谁推动倒计时

![暂留页扫描的触发路径、队首判断、倒计时与全堆收集](figures/retire-scan.svg)

### 3.1 常规分配只在找不到合适的普通页时触发扫描

[`mi_page_queue_find_free_ex`](../../src/page.c#L715-L769) 先收链、尝试扩容，并把已满的页移出。整个目标队列都找不到可用页时，才在 `mi_page_fresh` 前执行 `_mi_heap_collect_retired(heap, false)`。此次扫描看的是这个 heap 中的候选范围，所以一个规格缺页也能推动别的规格过期。第一次取新页失败后的重试还能再走到这里。

例如本地实测，释放唯一的 4 KiB 块后，该页计数为 16。首次申请 8 KiB 需要新页，4 KiB 页计数降至 15。第二次 8 KiB 申请命中原页，计数仍为 15。下一次 4 KiB 申请选回原页，计数归零。仅等待一段时间，或者反复命中其他已有空位的页，都不能保证推进倒计时。`heartbeat` 也没有参与此处的计数。

### 3.2 扫描器只检查候选区间里每个 bin 的队首

[`_mi_heap_collect_retired`](../../src/page.c#L472-L499) 使用 heap 的 `page_retired_min/max` 作为闭区间。初始化值为 [`MI_BIN_FULL, 0`](../../src/init.c#L116-L127)，此时下界大于上界，循环直接跳过。保留页只会拓宽区间，扫描时则从空区间重新计算。

1. 取 `pq->first`。队列为空或队首计数为 0 时跳过。
2. 队首计数非零但 `used != 0` 时，将计数清零。该页已经复用，不能释放。
3. 队首仍为空时，先减 1。若 `force` 为真或减到 0，调用 `_mi_page_free`。否则把该 bin 计入新的最小和最大索引。
4. 扫描结束后用新范围覆盖旧范围。没有剩余候选时恢复为空区间。

扫描的查找开销与区间宽度相关，不需要走完整条页链。实际释放的成本还包括 span 合并和可能的段释放。实际带有非零计数的页也可能落在扫描范围之外。例如接管页可被[插到原队首前面](../../src/page.c#L256-L270)，[heap 合并](../../src/heap.c#L414-L445)按 bin 追加页链，也没有合并两个 heap 的候选区间。离开队首或落在区间外的页可能暂时不再倒计时，仍可被后续分配或全堆遍历处理。

### 3.3 显式收集有第二轮处理

[`mi_heap_collect_ex`](../../src/heap.c#L124-L188) 先处理 heap 延迟释放、扫描 retired 候选，然后用 [`mi_heap_page_collect`](../../src/heap.c#L85-L113) 遍历所有队列。第二轮只要收链后 `used == 0`，就直接交还页。公开接口的 `force=false` 因而不能用于模拟“一轮倒计时”。

| 路径 | 暂留页扫描 | 后续是否遍历全部页 | 仍有活块的页 |
| --- | --- | --- | --- |
| 普通找页失败 | 非强制 | 该步骤没有全堆遍历 | 保持原状或取消旧标记 |
| `mi_heap_collect(h, false)` | 非强制 | 是，空页直接释放 | 保留 |
| `mi_heap_collect(h, true)` | 强制 | 是，另有段级收集 | 保留 |
| `_mi_heap_collect_abandon(h)` | 强制 | 是，先禁用新的 heap 延迟通知 | 摘页并交给 abandon 流程 |

## 4. 复用时为什么还有非零标记

![直达快路径与通用路径对 retire_expire 的不同处理](figures/retire-reuse.svg)

[普通找页](../../src/page.c#L763-L795)选中已有页后显式写 `retire_expire = 0`。小请求还有一条更短的路径。[`mi_heap_malloc_small_zero`](../../src/alloc.c#L116-L129) 通过直达表拿到页，若 `free` 仍有块，[`_mi_page_malloc_zero`](../../src/alloc.c#L28-L42) 直接弹出一块并递增 `used`。这条路径不会写倒计时字段。若 `free` 为空，只有 `local_free` 有块，则仍需进入通用路径收链。

因此，调试时可能同时看到 `used = 1` 与 `retire_expire = 16`。优先看 `used`。扫描器会通过第 2 步取消旧计数，若在扫描前又用空了该页，最后一次释放会重新运行保留决策。

## 5. 真正交还后，内存去了哪里

![页从 heap 摘除、空闲 span 合并和 segment 的三种后续处理](figures/retire-release.svg)

1. [`_mi_page_free`](../../src/page.c#L409-L429) 要求全页为空，且没有线程正在向 heap 压入该页的延迟块。它清除对齐标志，[摘链并更新直达表和页数](../../src/page-queue.c#L214-L236)，将 `xheap` 设为空，再调用 `_mi_segment_page_free`。
2. [`mi_segment_page_clear`](../../src/segment.c#L991-L1023) 扣减页统计，从 `capacity` 字段开始清理页描述符，保留段管理字段并恢复 heap tag。清理的是管理信息，不保证把整个用户数据区写零。
3. [`mi_segment_span_free_coalesce`](../../src/segment.c#L661-L704) 将页占用的一段连续 slice 与相邻空闲 span 合并，普通且仍归线程所有的段把结果放回线程的空闲 span 队列。`segment->used` 随后减 1，这个计数的单位是页。
4. [`_mi_segment_page_free`](../../src/segment.c#L1025-L1048) 先判断 `segment->used == 0`，成立就释放整个段。否则，若剩下的页均已 abandon，就交出整段。还有本线程持有的页时仅尝试处理到期的 purge。

页的保留期与操作系统的内存回收分开计时。允许 purge 时，[空闲范围登记逻辑](../../src/segment.c#L535-L595) 使用 `purge_mask` 和毫秒级 `purge_expire`。[默认选项](../../src/options.c#L70-L93) 中 `purge_delay` 为 10 ms，设为 0 会尝试立即处理，负数会[禁止段级 purge](../../src/segment.c#L855-L861)。这些选项不改变 16 和 4。

即使整段都空了，[`mi_segment_free`](../../src/segment.c#L951-L982) 也将 `force` 标为未使用，最终经 [`mi_segment_os_free`](../../src/segment.c#L387-L412) 进入 [`_mi_arena_free`](../../src/arena.c#L612-L690)。直接来自 OS 的分配会交给 OS 释放，arena 内的段则归还位图中的占用范围并按条件安排 purge。因此页从队列消失、段可复用、进程驻留内存下降可能发生在三个不同时间。

## 6. 可复现实验

下面用内部函数隔离倒计时，再用公开接口验证全堆遍历。前两页分别只有一个在用块，释放后不再给它们分配。页到期后仅通过队列判断是否移除，不再读取旧页指针。

| 采样点 | 16 KiB 页 | 32 KiB 页 |
| --- | ---: | ---: |
| 最后一块释放后 | 16 | 4 |
| 第 3 次非强制扫描后 | 13 | 1 |
| 第 4 次扫描后 | 12 | 队列空 |
| 第 16 次扫描后 | 队列空 | 队列空 |

第二组 64 字节实验中，直接复用同一页后读到 `used=1, expire=16`，再扫描读到 `after_scan=0`。再次释放该块并调用 `mi_heap_collect(h, false)`，结果为 `normal_collect empty=1`。

在仓库根目录启动已配置 Windows SDK、MSVC 头文件与库路径的 x64 Developer PowerShell，将下方程序保存为 `retire.c`。实验用 Clang 22.1.0 单独编译，直接包含 `src/static.c` 以读取内部状态，无需再链接 mimalloc。程序只用于该提交的白盒验证。

```powershell
clang -std=c11 -O1 -DNDEBUG -DMI_STAT=1 -DMI_WIN_NOREDIRECT=1 -Iinclude -Isrc retire.c -o retire.exe -lpsapi -lshell32 -luser32 -ladvapi32 -lbcrypt
.\retire.exe
```

```c
#include "static.c"
#include <stdio.h>

int main(void) {
  mi_heap_t* h = mi_heap_get_default();
  void* a = mi_malloc(16384);
  void* b = mi_malloc(32768);
  if (!a || !b) return 1;
  mi_page_t* p = _mi_ptr_page(a);
  mi_page_t* q = _mi_ptr_page(b);
  mi_free(a);
  mi_free(b);
  printf("start=%d,%d\n", p->retire_expire, q->retire_expire);
  for (int i = 1; i <= 16; i++) {
    _mi_heap_collect_retired(h, false);
    if (i == 3) printf("tick3=%d,%d\n", p->retire_expire, q->retire_expire);
    if (i == 4) printf("tick4=%d medium_empty=%d\n", p->retire_expire,
                       mi_page_queue(h,32768)->first == NULL);
  }
  printf("tick16 small_empty=%d\n", mi_page_queue(h,16384)->first == NULL);

  void* x = mi_malloc(64);
  if (!x) return 2;
  p = _mi_ptr_page(x);
  mi_free(x);
  x = mi_malloc(64);
  if (!x || p != _mi_ptr_page(x)) return 3;
  printf("reuse used=%u expire=%d\n", (unsigned)p->used, p->retire_expire);
  _mi_heap_collect_retired(h, false);
  printf("after_scan=%d\n", p->retire_expire);
  mi_free(x);
  mi_heap_collect(h, false);
  printf("normal_collect empty=%d\n", mi_page_queue(h,64)->first == NULL);
  return 0;
}
```
