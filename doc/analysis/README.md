# mimalloc 2.1.7 的页管理与线程间交接

本文对照仓库的 `v2.1.7` 标签（`8c532c32`）说明一次分配怎样取得空间，以及页用满、用空或所属线程退出之后会发生什么。数值示例采用默认 x64 布局，未启用 padding 和 secure。

| 想了解的问题 | 源码分析与可复现实验 |
| --- | --- |
| 页已分完，为什么仍在普通队列？其他线程释放一块后，谁来移队？ | [Full Page · 满页的移出和返回](full-page.md) |
| 最后一块释放后，什么情况下会留下空页？16 和 4 如何计数？ | [Retire · 空页暂留、复用与交还](retire.md) |
| 线程退出后，谁负责仍在使用的对象？释放和分配怎样触发接管？ | [Abandon 与 Reclaim · 页和段的所有权转移](abandon.md) |

![分配、释放与线程退出触发的三条路径](figures/preview/overview.png)

查看[总览矢量图](figures/overview.svg)，或在本地用浏览器打开 [flows.html](flows.html) 浏览全部 18 张图。复制图集时请保留同级的 `figures/` 目录。

## 1. 同一个 segment 可以容纳不同大小的页

默认 x64 下，一个普通 segment 占 32 MiB，划分为 512 个 64 KiB 的 slice。其中一部分用于段元数据。页占用一组连续的 slice，页内每个 block 的大小相同，页与页之间的 `block_size` 和 `slice_count` 都可以不同。

```text
普通 segment 内的一种布局
  ├─ 段元数据
  ├─ Small  A     1 slice       block_size = 64 B
  ├─ Small  B     1 slice       block_size = 4 KiB
  ├─ Medium C     8 slices      block_size = 32 KiB
  ├─ Large  D     3 slices      block_size = 192 KiB
  ├─ Large  E    16 slices      block_size = 1 MiB
  └─ 空闲 span
```

下表按[页分配分支](../../src/segment.c#L1499-L1521)及[尺寸宏](../../include/mimalloc/types.h#L164-L210)划分。分配器使用的块大小可能已经包含规格取整、填充或额外对齐空间。

| 类别 | 块大小或对齐条件 | 页占用的空间 | 每页 block 数 |
| --- | --- | --- | --- |
| Small | `block_size ≤ 16 KiB` | 1 个 slice，64 KiB | 多个 |
| Medium | `16 KiB < block_size ≤ 128 KiB` | 8 个 slice，512 KiB | 多个 |
| Large | `128 KiB < block_size ≤ 16 MiB` | 按需取连续的 slice，范围为 3 至 256 个 | 1 |
| Huge | `block_size > 16 MiB`，或请求的对齐超过 16 MiB | 独占一个按需确定大小的 huge segment | 1 |

超大对齐优先走[专用 huge 分配](../../src/alloc-aligned.c#L28-L54)。对于普通页，[`mi_segments_page_alloc`](../../src/segment.c#L1386-L1408) 先计算页的字节数，再除以 slice 大小。Medium 传入固定的 `MI_MEDIUM_PAGE_SIZE`，因此新建时始终划出 8 个连续 slice。此后在同一页中分配其他块，无需再次划出 8 个 slice。

Large 传入实际块大小。至多 512 KiB 时按 64 KiB 向上取整，超过 512 KiB 时按 512 KiB 向上取整。例如，192 KiB 的 Large 页只占 3 个 slice，比 Medium 页占用的空间少。768 KiB 的块则需要 1 MiB，即 16 个 slice。两者都可以和其他页共用一个普通 segment。

## 2. `page_start` 在页的使用期间保持固定

[`mi_page_init`](../../src/page.c#L655-L671) 将第一个 block 的起始**虚拟地址**存入 `page->page_start`。它与页描述符 `mi_page_t*`、页所在的第一个 slice 的起点、当前可分配块的链头 `page->free` 分别表示不同的位置。

[起始偏移计算](../../src/segment.c#L315-L346)会考虑按块大小对齐，并为小块增加偏移以减小缓存冲突。例如块大小为 64 B 时，slice 起点已经满足块对齐，再额外跳过 3 个块。

```text
slice 起点        page_start
   ↓                 ↓
   ┌─────────────────┬──────────┬──────────┬─────┬─────────────┐
   │ 192 B 起始偏移   │ block 0  │ block 1  │ ... │ block 1020  │
   └─────────────────┴──────────┴──────────┴─────┴─────────────┘
   reserved = (65536 - 192) / 64 = 1021
```

- [建立空闲链](../../src/page.c#L569-L597)时，第 `i` 个块的地址为 `page_start + i × block_size`。`reserved` 表示总容量上限，`capacity` 表示已经建链的容量。
- [释放对齐分配的对象](../../src/free.c#L56-L85)时，用户指针 `p` 可能位于块内部。按字节计算 `(p - page_start) % block_size`，从 `p` 减去该偏移即可得到真实块首地址。
- 页的分配、释放单个块、扩容、移队、暂留、脱离和接管均保留这个基址。[交还整页](../../src/segment.c#L1009-L1020)时会清理描述符。以后用同一片空间创建新页时重新计算基址。

## 3. 从空闲 span 划出一张页

同一 segment 内一段连续的空闲 slice 构成一个空闲 span。它可以来自尚未分配的空间，也可以来自已交还的页。每个 span 用首个 slice 的描述符作为链表节点。[线程的段管理数据](../../include/mimalloc/types.h#L665-L690)以双向链表组织不同大小的空闲 span，同一条链上可以有来自多个普通 segment 的节点。

| 查找对象 | 队列 | 依据 |
| --- | --- | --- |
| 能提供目标规格 block 的现有页 | `heap->pages[bin]`，通常记作 `pq` | block 大小 |
| 能划出新页的连续空间 | `heap->tld->segments.spans[bin]`，通常记作 `sq` | 所需 slice 数量 |

`segment.c` 中的 `tld` 参数类型为 `mi_segments_tld_t*`，所以这里使用的 `tld->spans` 就是表中第二行的数组。[`mi_slice_bin`](../../src/segment.c#L177-L193) 把所需的 slice 数量映射到起始 bin。[队列初始化表](../../src/init.c#L95-L105)记录的是每个 bin 的容量上限。

| bin | 1 至 7 | 8 | 9 | 10 | 11 |
| --- | --- | --- | --- | --- | --- |
| 空闲 span 的 slice 数 | 与 bin 编号相同 | 8 至 10 | 11 至 12 | 13 至 14 | 15 至 16 |

[查找循环](../../src/segment.c#L772-L803)从起始 bin 向上查找。队列为空或没有合适节点时继续下一档。每个候选都要满足实际长度足够、所在 arena 符合请求这两个条件。例如，需要 10 个 slice 时，起始 bin 为 8，其中的 8、9 个 slice 的节点都必须跳过。

下面以申请 Small 页为例。假设前 3 个 bin 为空，`spans[4]` 的首个节点 A 满足 arena 条件。

```text
申请 1 个 slice
    │
    ├─ spans[1] → spans[2] → spans[3]    均为空
    └─ spans[4] → A ⇄ B ⇄ C
                  │
                  ▼ 摘下 A，切分为 1 + 3
                [0] [1][2][3]
                 │      └── 剩余 3 个 slice 作为空闲 span 插回 spans[3] 队首
                 └───────── 前 1 个 slice 用于新建 Small 页
```

[`mi_segment_slice_split`](../../src/segment.c#L760-L770) 在空间过大时切分空闲 span。长度恰好匹配时直接使用。若提交页内存失败，会归还前面的范围并尝试[合并相邻空闲 span](../../src/segment.c#L661-L702)。

如果始终没有合适的 span，分配器会[尝试接管废弃段，再考虑申请新段](../../src/segment.c#L1361-L1379)。若接管已经把匹配页放回 heap，上层会重新查询页队列。详见 [Abandon 与 Reclaim](abandon.md)。

## 4. 验证各类页能否共用一个段

在 Windows x64 下，依次申请以下块并保持它们存活。通过 `_mi_ptr_page(p)` 和 `_mi_page_segment(page)` 取得元数据，一次运行结果如下。地址布局受已有分配和配置影响，表中同段结果说明这些页可以共存。

| 请求 | 实际 block_size | slice_count | reserved | 与第一张页同段 |
| ---: | ---: | ---: | ---: | --- |
| 64 B | 64 B | 1 | 1021 | 是 |
| 4 KiB | 4 KiB | 1 | 16 | 是 |
| 32 KiB | 32 KiB | 8 | 16 | 是 |
| 192 KiB | 192 KiB | 3 | 1 | 是 |
| 512 KiB | 512 KiB | 8 | 1 | 是 |
| 1 MiB | 1 MiB | 16 | 1 | 是 |
| 17 MiB | 17 MiB | 272 | 1 | 否，独占 huge segment |

最后一行的 272 是用于该页的 slice 数，不含段元数据。将下方代码保存为 `sizes.c`，在配置好 Windows SDK 和 MSVC 环境的 x64 Developer PowerShell 中，从仓库根目录单独编译运行。

```powershell
clang -std=c11 -O1 -DNDEBUG -DMI_STAT=1 -DMI_WIN_NOREDIRECT=1 -Iinclude -Isrc sizes.c -o sizes.exe -lpsapi -lshell32 -luser32 -ladvapi32 -lbcrypt
.\sizes.exe
```

```c
#include "static.c"
#include <stdio.h>

int main(void) {
  const size_t sizes[] = {64, 4096, 32*1024, 192*1024, 512*1024, 1024*1024, 17*1024*1024};
  const size_t count = sizeof(sizes) / sizeof(sizes[0]);
  void* blocks[sizeof(sizes) / sizeof(sizes[0])];
  mi_segment_t* first = NULL;
  for (size_t i = 0; i < count; i++) {
    blocks[i] = mi_malloc(sizes[i]);
    if (blocks[i] == NULL) return 1;
    mi_page_t* p = _mi_ptr_page(blocks[i]);
    mi_segment_t* s = _mi_page_segment(p);
    if (i == 0) first = s;
    printf("req=%zu block=%zu slices=%u reserved=%u same=%d huge=%d\n",
           sizes[i], p->block_size, (unsigned)p->slice_count, (unsigned)p->reserved,
           s == first, s->kind == MI_SEGMENT_HUGE);
  }
  for (size_t i = 0; i < count; i++) mi_free(blocks[i]);
  mi_collect(true);
  return 0;
}
```
