# mimalloc 的 abandon 与 reclaim 如何交接仍有活块的页

本文分析提交 `8c532c32c3c96e5ba1f2283e032f69ead8add00f`（[版本宏 217](../../include/mimalloc.h#L11)，2.1.7）。下文以默认配置下的非主线程退出为主线。heap 指线程用于分配的堆，page 是容纳同一规格块的页，segment 是管理多张页和空闲空间的段，span 是一组连续的 slice。arena 则管理一片可供多个线程使用的内存区域。

**abandon 让旧线程可以退出，同时保留其他线程仍在使用的块。** 旧 heap 按页解除关联，其他线程按整段取得处理权，再把仍有活块的页分配给新 heap。指针所指的块无需搬迁。释放方有时能直接接管整段，有时只把块挂到页上，由后续扫描结算。

[页布局与 span 分配](README.md) · [三条路径总览](figures/overview.svg) · [full page](full-page.md) · [retire](retire.md)

![从线程退出、页脱离到整段接管及新 heap 归属](figures/preview/abandon-flow.png)

[全部流程图](flows.html#abandon-flow) · [放大主图](figures/abandon-flow.svg)

## 从线程 A 退出到线程 B 接管

假设 A 将两个已分配的块交给 B 后退出，B 仍持有这两个块。此时释放整页会使 B 的指针失效。mimalloc 保留这些对象所在的空间，撤销 A 的管理关系。下图分别列出 A 的退出路径，以及 B 可能触发的两种接管路径。

```text
线程 A 调用 mi_thread_done() 或执行退出回调
    │
    ▼
_mi_thread_heap_done()
    ├─ 将附加 heap 的页并入 backing heap
    └─ 非主 backing heap 执行 _mi_heap_collect_abandon()
          │
          ▼
       mi_heap_collect_ex(MI_ABANDON)
          ├─ 设置 NEVER，阻止继续写入旧 heap 的延迟链
          ├─ 排空旧通知，强制扫描暂留空页
          └─ 逐页收取远程链
                ├─ 页已空 → _mi_page_free()，segment.used 减 1
                └─ 仍有活块 → _mi_page_abandon()
                               摘页，清空 xheap，segment.abandoned 加 1

每次交还或摘下页后检查段
    ├─ used == 0 → 释放整段
    ├─ used > abandoned → 旧线程仍管理该段
    └─ used == abandoned > 0 → mi_segment_abandon()
          ├─ 移除旧线程空闲 span 队列中的对应节点
          └─ 清零 thread_id，登记废弃段
```

此时 B 可以继续使用尚未释放的块。下图中的两条入口互为可选路径。接管前，B 不需要先分配新的对象。

```text
线程 B 调用 mi_free(p)                     线程 B 调用 mi_malloc(size)
    │                                          │
    ▼                                          ▼
mi_free_block_mt()                       需要新页且本线程无合适 span
    │                                          │
    ▼                                          ▼
_mi_segment_attempt_reclaim()            mi_segment_reclaim_or_alloc()
    │                                          └─ mi_segment_try_reclaim()
    ├─ 未认领 → 走远程释放                         ├─ 无可用候选 → 申请新段
    └─ 按地址认领成功                             └─ 扫描认领成功，决定接管
          │                                          │
          └──────────────────┬───────────────────────┘
                             ▼
                      mi_segment_reclaim()
                             ├─ 设置 B 的线程 ID，恢复空闲 span 队列
                             ├─ 为每张活页先写新 xheap，再恢复 USE 并收链
                             └─ 空页交还，活页进入目标 heap，空段释放
                             │
             ┌───────────────┴──────────────────┐
             ▼                                  ▼
       释放入口继续处理                    分配入口继续处理
       再次调用 mi_free(block)             重查页队列或从空闲 span 取页
       本次按本地路径记账
```

此外，显式收集也能处理废弃段。普通的废弃段扫描可以只清理空页，再将仍有活块的段重新发布。第 4 节分别说明这些路径的条件和例外。

## 1. 先分清三个层次的所有权

[同一线程的多个 heap 共享 segment](../../include/mimalloc/types.h#L478-L484)，而页各自指向所属 heap。调试时必须区分“页没有 heap”“段没有所属线程”和“段可由我接管”这三件事。

| 观察对象 | 关键字段 | 单位和含义 |
| --- | --- | --- |
| [page](../../include/mimalloc/types.h#L303-L339) | `xheap`、`heap_tag` | 当前 heap 地址和归属标签。脱离时地址清零，标签供接管时选 heap |
| page | `used`、`xthread_free` | `used` 包括在用块和已远程归还但还未扣减的块。`xthread_free` 存放远程空闲链头和低两位延迟标志 |
| [segment](../../include/mimalloc/types.h#L457-L475) | `used`、`abandoned` | 仍占用段空间的页数、其中已经脱离 heap 的页数，满足 `abandoned <= used` |
| segment | `thread_id`、`abandoned_visits` | 发布后线程 ID 为 0，访问数从 1 开始，接管后访问数归零 |
| [arena](../../src/arena.c#L41-L65) | `blocks_inuse`、`blocks_abandoned` | 前者标出占用的内存范围，后者标出废弃段的起始块。废弃期间底层范围仍被占用 |
| [线程局部数据](../../include/mimalloc/types.h#L680-L700) | `segments.count`、`segments.reclaim_count` | 当前持有的段数，以及其中通过接管得到的段数。用于限制释放线程积累过多段 |

假设同一段有两页 P 和 Q，P 含一个活块，Q 尚待处理。摘下 P 后，`P.xheap == NULL`，段上 `(used, abandoned) = (2, 1)`，此时段的线程 ID 还可以是旧线程。若 Q 也有活块，摘下 Q 后为 `(2, 2)`。若 Q 已空，直接释放 Q 后为 `(1, 1)`。两种顺序最终都能触发整段交出。

## 2. 原线程退出时如何停止对旧 heap 的访问

![线程退出时附加 heap 合并、停止通知、排空与逐页处理](figures/abandon-heap.svg)

### 2.1 进入清理的条件

[`mi_thread_done → _mi_thread_done`](../../src/init.c#L430-L456) 可以显式调用，也有[自动退出回调](../../src/init.c#L378-L400)。Windows 静态库走 FLS，动态库可由 DLL 线程退出事件处理，Unix 常用 pthread key 析构。heap 尚未初始化、或回调线程 ID 与 heap 所有者不符时，不继续执行该 heap 的退出流程。

[`_mi_thread_heap_done`](../../src/init.c#L325-L371) 先重设默认 heap，转到本线程的 backing heap，再对附加 heap 调用 `mi_heap_delete`。非主 backing heap 随后执行 `_mi_heap_collect_abandon`，最后汇总统计并回收线程数据。主 backing heap 在这一退出分支中跳过 abandon。

| 入口 | 在用页的去向 |
| --- | --- |
| [`mi_heap_delete` 删除附加 heap](../../src/heap.c#L414-L465) | `mi_heap_absorb` 按 bin 把页链移交同线程的 backing heap，包含 full 队列。旧堆的延迟链在交接前后分别处理 |
| `mi_heap_delete` 处理 backing heap | 直接调用 `_mi_heap_collect_abandon` |
| [`mi_heap_destroy`](../../src/heap.c#L372-L391) 处理允许销毁的 heap | 批量销毁页，原有分配不能继续使用。源码对不满足 `no_reclaim` 条件的情形另有断言和回退分支 |
| `mi_heap_collect(h, false/true)` | 公开接口选择 `MI_NORMAL` 或 `MI_FORCE`，不会将 h 中仍有活块的页逐页 abandon |

附加 heap 被吸收时有一段两边都存活的窗口。[`_mi_page_queue_append`](../../src/page-queue.c#L307-L343) 先写新 `xheap`，再等待正在访问 heap 的远程释放结束，最后由 `mi_heap_absorb` 排空旧 heap 剩下的通知。只有 backing heap 随后进入 abandon，才需要切断对所有旧 heap 的访问。

### 2.2 为何要先设置 NEVER，再排空通知

[`mi_heap_collect_ex`](../../src/heap.c#L124-L180) 在 `MI_ABANDON` 模式下，执行回调及适用的主线程特殊处理后，依次完成下面几步。

1. [遍历全部队列](../../src/heap.c#L26-L52)，包括 `MI_BIN_HUGE` 和 `MI_BIN_FULL`。对每页调用 `_mi_page_use_delayed_free(page, MI_NEVER_DELAYED_FREE, false)`。
2. 调用 `_mi_heap_delayed_free_all` 排空已经进入 `heap->thread_delayed_free` 的块。此时不再有新的远程释放能向旧 heap 发通知。
3. 调用 `_mi_heap_collect_retired(heap, true)`，先清理暂留的空页。
4. 再次遍历全部页，[`mi_heap_page_collect`](../../src/heap.c#L92-L122) 强制收取页级链。更新后若 `used == 0`，直接释放页。否则执行 `_mi_page_abandon`。
5. 检查 heap 延迟链已空，再尝试收集废弃段与 arena。这里传给后两者的强制条件是 `collect == MI_FORCE`，线程退出时为假。

跨线程释放使用 [`xthread_free` 的低两位](../../include/mimalloc/types.h#L241-L247) 协调。释放者若从 `USE` 改为 `FREEING`，接下来会读取 `xheap` 并向其延迟链压入一块，完成后改为 `NO`。[设置 NEVER 的代码](../../src/page.c#L140-L171) 遇到 `FREEING` 会让出执行权并重试，直到该次 heap 访问结束。此后，看到 `NEVER` 的释放者只能向该页的原子链压块，不会再去读取旧 heap。

如果先排空再禁用，两个步骤之间仍可能插入一条旧 heap 通知。反过来先禁用，再排空，[处理旧通知时](../../src/free.c#L163-L187)传入的 `override_never=false` 会保留 `NEVER`，不会重新打开入口。页级链仍然允许并发追加，所以最后一次逐页收集后也可能有远程块到达，接管时必须再收取一次。

## 3. 页脱离之后，何时可以发布整个段

![废弃页数上升、在用页数下降都可能触发整段发布](figures/abandon-publish.svg)

[`_mi_page_abandon`](../../src/page.c#L375-L405) 先保存旧 heap 的段管理上下文，再调用 [`mi_page_queue_remove`](../../src/page-queue.c#L214-L236) 摘页。这一步修正首尾和直达表，减少页数，清空 `next/prev` 和 `in_full`。确认延迟状态为 `NEVER` 后，执行 [`mi_page_set_heap(page, NULL)`](../../include/mimalloc/internal.h#L544-L553)。该函数以 release 语义写 `xheap`，仅在新 heap 非空时重写 tag。

接着 [`_mi_segment_page_abandon`](../../src/segment.c#L1115-L1130) 增加 `segment->abandoned`。另一条入口 [`_mi_segment_page_free`](../../src/segment.c#L1025-L1048) 在交还空页时减少 `segment->used`。两处共同覆盖了上文 P、Q 示例的两种收尾顺序。若 `used == 0`，优先释放整个段。若 `used == abandoned > 0`，进入 [`mi_segment_abandon`](../../src/segment.c#L1078-L1113)。

- 按 `slice_count` 遍历各 span，从旧线程的空闲 span 队列移除所有空闲范围，保留空闲标志。此后旧线程不能再从这段取新页。
- 尝试处理已经登记的 purge。非 arena 段或启用 `mi_option_abandoned_page_purge` 时请求强制处理，仍受 [`allow_purge` 和掩码](../../src/segment.c#L575-L595) 约束。活块内容保持有效。
- 更新废弃段统计，扣除旧线程持有的段和字节数，设置 `thread_id = 0` 与 `abandoned_visits = 1`。若此段曾被接管，撤销 `was_reclaimed` 并减少该线程的 `reclaim_count`。
- 调用 `_mi_arena_segment_mark_abandoned` 发布，具体方式取决于段的来源。

### 3.1 位图、线程 ID 和独占处理权

[`arena.c` 的发布和定向认领](../../src/arena.c#L751-L814)与[游标取段](../../src/arena.c#L816-L871)实现了两种不同的认领协议。

| 操作 | arena 内的段 | arena 外的段 |
| --- | --- | --- |
| 发布 | 设起始块的 `blocks_abandoned` 位并增加全局计数 | 线程 ID 清零，增加全局计数 |
| 已知释放地址，尝试认领该段 | 原子清除该位，只有原位为 1 的竞争者成功，成功后写入当前线程 ID | 对 `thread_id` 做强 CAS，期望值为 0，新值为当前线程 ID |
| 扫描寻找段 | 以随机 arena 为起点，查找置位项并原子清位。此时暂时保留 `thread_id == 0` | 游标无法枚举这类段 |
| 检查后仍不接管 | 重新发布废弃位并恢复全局计数 | 无游标路径 |

[位图操作](../../src/bitmap.c#L131-L154) 通过原子 AND/OR 返回修改前的位。多个线程即使同时看到某个废弃位，也只有取得原始置位值的线程能独占检查。扫描者清位后，其他线程还可能看到 `thread_id == 0`，但无法再成功清同一位。它们仍可通过页级链归还块。

全局 `abandoned_count` 包括非 arena 段，取段检查期间也会暂时减 1。它适合估算工作量，不能当作某次游标遍历一定能取得的段数。本提交没有用全局废弃段链表来承载这些对象，[`_mi_abandoned_await_readers`](../../src/segment.c#L1069-L1072) 只保留空实现。

## 4. 三种接管入口

### 4.1 在另一个线程调用 free 时按地址认领

![释放时检查选项、接管比例和原子认领，失败后回到常规远程释放](figures/abandon-free.svg)

[`mi_free_block_mt`](../../src/free.c#L239-L289) 在本次释放统计和链表操作之前，检查 `mi_option_abandoned_reclaim_on_free` 和段的线程 ID。默认选项为 1。若 ID 为 0，使用释放线程的默认 heap 调用 [`_mi_segment_attempt_reclaim`](../../src/segment.c#L1257-L1269)。

函数先复查段仍无主，再检查 `2 × reclaim_count > count`。条件为真就放弃此次接管，以免一个主要负责释放的线程持有太多别人的段。比较的是 **接管前** 的计数，恰好一半时仍可尝试。例如本线程持有 2 个段，其中 1 个来自接管，再接管一个后会变成 2/3。下次尝试才会被这个限制拦住。

- **认领成功。** 先执行 `mi_segment_reclaim`，然后递归调用一次 `mi_free(block)`。当前块还没被归还，保证接管过程中它所在的页不会被当作空页清走。第二次进 `mi_free` 时段已属于本线程，走本地释放并只结算一次。
- **未尝试或失败。** 走正常远程释放。若仍为 `NEVER`，块压到页级 `xthread_free`，`used` 暂时不变。若别的线程已经接管并恢复了 `USE`，则按新状态选择 heap 通知链或页级链。

非 arena 段在此版本依赖已知地址的释放来触发接管。若所有释放都因关闭选项或限额而未接管，又没有后续释放，arena 扫描没有途径找到这些段。分析这类滞留时，应先查 `memid.memkind` 和释放线程的计数。

### 4.2 分配需要新段时扫描 arena

![分配缺页时按预算检查候选段及访问次数](figures/abandon-scan.svg)

[`mi_segments_page_alloc`](../../src/segment.c#L1386-L1410) 先找本线程合适的空闲 span。找不到时才走 `mi_segment_reclaim_or_alloc → mi_segment_try_reclaim`。直接创建专用 huge segment 的路径不走这个普通 span 搜索。

此版本的 [`mi_segment_reclaim_or_alloc`](../../src/segment.c#L1361-L1379) 直接尝试接管，未命中时才调用 `mi_segment_alloc`。选项表将 [`segment_cache` 标为已废弃](../../src/options.c#L69)，这条路径没有单独查询 Segment Cache 的步骤。申请新段时，[`mi_segment_os_alloc`](../../src/segment.c#L811-L835) 调用 [`_mi_arena_alloc_aligned`](../../src/arena.c#L378-L418)，优先尝试允许使用的 arena。在 arena 无法满足需求且允许直接从 OS 分配的情况下，才向操作系统申请。

[扫描预算](../../src/segment.c#L1279-L1290) 依赖全局废弃段数 N 和 `mi_option_max_segment_reclaim` 的百分数 p。p 限于 0 到 100，默认 10。N 或 p 为 0 则跳过本轮分配扫描。其余情况先做整数计算，N 不超过 10000 时取 `(N × p) / 100`，更大时先做 `N / 100` 再乘 p。结果限制在 1 至 1024，且仅当 `N > 8` 时才把低于 8 的值上调为 8。默认配置下，N 为 5、9、100 时预算依次为 1、8、10。预算限制的是尝试数，成功接管数量没有保证。

每次成功取得候选后，[`mi_segment_try_reclaim`](../../src/segment.c#L1291-L1332) 先递增 `abandoned_visits`，检查 [arena 匹配规则](../../src/arena.c#L89-L101)，再调用 [`mi_segment_check_free`](../../src/segment.c#L1144-L1185)。后者在段尚未归入新线程时先收链、清空页并合并 span。此时空闲范围[不会挂进扫描线程的空闲队列](../../src/segment.c#L613-L642)。扫描发现以下任一条件就把 `has_page` 置为真。

- 已有或合并出的空闲 span 足够容纳所需的 slice 数量。
- 页的实际块规格与请求相同，且 `used < reserved` 或页级远程链非空。

检查后的判断有固定优先级。

| 顺序 | 条件 | 处理方式 |
| --- | --- | --- |
| 1 | `used == 0` | 接管以恢复段管理状态，随即释放整段，继续搜索 |
| 2 | `has_page && is_suitable` | 正式接管，并将结果返回本次申请 |
| 3 | `abandoned_visits > 3 && is_suitable` | 即使没有当前所需的空间也接管，再继续搜索。初值为 1，因此第 3 次分配扫描命中该段即可触发 |
| 4 | 其他情况 | 尝试到期 purge，重新发布，继续搜索 |

这里的“匹配”允许普通 heap 使用非独占 arena，或者要求请求的 arena ID 与段的 arena ID 一致。即使 arena 不匹配也会先检查空页，因此完全空的段仍可能被清理。

### 4.3 显式收集与线程退出时的扫描

![主线程的预先接管与所有 heap 都可能执行的废弃段清理](figures/abandon-collect.svg)

[`mi_heap_collect_ex`](../../src/heap.c#L124-L176) 在不同位置调用两个函数，其目的与副作用有区别。

| 阶段 | 函数 | 对仍有活块的段做什么 |
| --- | --- | --- |
| 处理当前 heap 之前，满足 `force_main` 时 | [`_mi_abandoned_reclaim_all`](../../src/segment.c#L1271-L1277) | 尝试接管本次游标可枚举的段，活页进入当前线程的 heap |
| 当前 heap 遍历完成后 | [`_mi_abandoned_collect`](../../src/segment.c#L1335-L1355) | 收链清空页。空段经接管后释放，有活页则按需 purge 并重新发布 |

`force_main` 要求当前主线程就是 heap 所有者、使用 backing heap 且 `!heap->no_reclaim`。定义 `NDEBUG` 时还要求 `collect == MI_FORCE`，未定义时使用 `collect >= MI_FORCE`，因而也涵盖 `MI_ABANDON`。这组条件与主线程退出函数是否调用 abandon 是两个判断。

后置收集在 `MI_FORCE` 时以当时的全局计数为尝试上限，其他模式包括 `MI_ABANDON` 上限为 1024。它不会增加分配搜索用的 `abandoned_visits`。把 `max_segment_reclaim` 调成 0 仅关掉分配时的那条扫描，按地址接管与上述收集仍有各自入口。

## 5. 正式接管如何恢复页和段

![新线程恢复段归属、按 tag 关联 heap、重启通知并逐页判断活性](figures/abandon-reclaim.svg)

三个入口最终汇入 [`mi_segment_reclaim`](../../src/segment.c#L1187-L1255)。

1. 写入当前线程 ID，清零访问次数，设置 `was_reclaimed`，更新新线程的段数、字节数、接管计数和废弃段统计。遍历时跳过段自己的元数据区。
2. 对空闲 span 合并并放入新线程的队列。对仍占用的页，验证 `NEVER`、`xheap == NULL` 和已摘链状态，减少页级废弃统计与 `segment->abandoned`。
3. [`_mi_heap_by_tag`](../../src/heap.c#L298-L309) 先尝试传入 heap，再遍历本线程的其他 heap。找不到相同 tag 时选传入 heap，并报告 `EINVAL`。同段中的页因此可以挂到同线程的不同 heap。
4. **先写新 `xheap`，再用 `override_never=true` 恢复 `MI_USE_DELAYED_FREE`。** 若先允许通知，远程线程可能在 heap 指针尚为空时读取它。恢复后再收一次页级链，覆盖先前检查和正式接管之间到达的释放。
5. 全空页执行 `mi_segment_page_clear` 并使用合并后的 span 继续遍历。有活块的页通过 [`_mi_page_reclaim`](../../src/page.c#L256-L270) 按块规格压入队首。即使所有块都还在用，也不会在这里直接进入 full 队列。
6. 遍历完成时 `segment->abandoned == 0`。若 `segment->used == 0`，释放整段并返回 `NULL`。否则返回当前段。

### 为什么接管成功也可能让上层收到 NULL

对分配入口而言，找到所需页和找到可切分的 span 要分开处理。只有请求规格匹配、页有可用空间且 `heap == target_heap` 时，才置 `right_page_reclaimed=true`。此时 [`mi_segment_reclaim_or_alloc`](../../src/segment.c#L1361-L1379) 刻意返回 `NULL`，由[普通找页循环](../../src/page.c#L755-L761) 再查一次刚更新的队列。若只是得到足够大的空闲 span，则返回段并重试按 slice 分配。诊断分配失败时应同时查看返回值、`right_page_reclaimed` 和上层重试结果。

## 6. 这个提交的三个边界情况

**起始 arena 的第 0 位会被游标首轮跳过。** [游标初始化](../../src/arena.c#L816-L838)令 `bitmap_idx = 0`，取下一个候选时从 `mi_bitmap_index_bit_in_field(previous->bitmap_idx) + 1` 开始。因此起始 arena 的第一个 field 从位 1 起扫，切换到其他 arena 时才将位置重置为 0。[位图索引](../../src/bitmap.h#L33-L58) 中的 0 确实代表首位。只有一个 arena 且目标段位于索引 0 时，即使主线程强制收集也可能遗漏它。下面的模式 4 实测复现了这一点。按地址清位仍可成功。该观察限于当前提交和布局，不足以单独判定应用存在泄漏。

**`no_reclaim` 的适用范围要逐处核对。** [`mi_heap_new_in_arena`](../../src/heap.c#L235-L246) 创建的 heap 设置了该字段，主线程预先接管会检查它。不过本提交的 `_mi_segment_attempt_reclaim` 与 `mi_segment_try_reclaim` 入口没有同样的直接判断。分析接管目标时还需看当前默认 heap、arena 匹配和 tag。

**专用 huge 页有独立的历史分支。** 默认[未启用 `MI_HUGE_PAGE_ABANDON`](../../include/mimalloc/types.h#L95-L100)。当跨线程释放没有通过接管转成本地释放时，huge 段可先[尝试 reset 块中除链表头外的范围](../../src/segment.c#L1477-L1494)，再继续延迟释放。本地额外以 `-DMI_HUGE_PAGE_ABANDON=1` 做语法检查，[free.c 第 245 行](../../src/free.c#L239-L248) 访问的 `segment->page_kind` 在当前 [`mi_segment_t`](../../include/mimalloc/types.h#L447-L475) 中不存在，Clang 报错。本报告没有将该可选分支视为已经可运行的路径。

## 7. 可复现实验

每种模式单独启动一个进程。生产线程分配同页的两个 4 KiB 块 a 和 b 后执行 `mi_thread_done`。主线程等待其退出，用仍存活的 b 定位页和段。`pages` 输出的是 `abandoned/used` 页数，`used` 单独输出块数，`pageQ` 表示页级远程链非空。初始观察均为 `owner0=1 heap0=1 flag=3 pages=1/1 used=2 pageQ=0`。

| 模式 | 执行条件 | 本地观察 |
| --- | --- | --- |
| 0 | 主线程释放 a，允许按地址接管 | 归属恢复，`flag=0 pages=0/1 used=1 pageQ=0` |
| 1 | 先关闭按地址接管，再释放 a | 仍无主，`flag=3 pages=1/1 used=2 pageQ=1`。a 已在远程链上 |
| 2 | 同模式 1，再用全新线程请求 4 KiB | `same_page=1`。收取 a 后又分配一块，`used=2 pageQ=0`，段已归新线程 |
| 3 | 禁止新的 arena 分配，按地址接管 | `arena=0`，释放 a 后同样恢复归属，`used=1` |
| 4 | 不预占首段，主线程先 `mi_collect(true)` | `idx=0 arenas=1 after_force=1`，原段仍无主。随后释放 a 能定向接管 |

模式 0 到 3 的 `pin` 用来占住首段，减少起始位跳过对实验的干扰。模式 2 另起线程是为了让它没有自己的空闲 span，在申请新段前触发扫描。所有模式最后都恢复按地址接管并释放 b，实测 `remaining=0`。环境变量、预留 arena 数量、分配布局或其他并发分配会改变扫描命中结果。实验只验证表中受控时序，没有覆盖所有竞争交错。

在仓库根目录启动已配置 Windows SDK、MSVC 头文件与库路径的 x64 Developer PowerShell，将下方程序保存为 `abandon.c`。实验用 Clang 22.1.0 单独编译，直接包含 `src/static.c` 以读取内部状态，无需再链接 mimalloc。程序只用于该提交的白盒验证。

```powershell
clang -std=c11 -O1 -DNDEBUG -DMI_STAT=1 -DMI_WIN_NOREDIRECT=1 -Iinclude -Isrc abandon.c -o abandon.exe -lpsapi -lshell32 -luser32 -ladvapi32 -lbcrypt
0..4 | ForEach-Object { .\abandon.exe $_ }
```

```c
#include "static.c"
#include <stdio.h>

static void *a, *b;

static DWORD WINAPI produce(LPVOID arg) {
  (void)arg;
  a = mi_malloc(4096);
  b = mi_malloc(4096);
  mi_thread_done();
  return 0;
}

static void show(void) {
  mi_page_t* p = _mi_ptr_page(b);
  mi_segment_t* s = _mi_page_segment(p);
  printf("arena=%d owner0=%d heap0=%d flag=%d pages=%zu/%zu used=%u pageQ=%d\n",
    s->memid.memkind == MI_MEM_ARENA, s->thread_id == 0, mi_page_heap(p) == NULL,
    mi_page_thread_free_flag(p), s->abandoned, s->used, (unsigned)p->used,
    mi_page_thread_free(p) != NULL);
}

static DWORD WINAPI consume(LPVOID arg) {
  (void)arg;
  void* c = mi_malloc(4096);
  if (!c) return 1;
  printf("same_page=%d\n", _mi_ptr_page(c) == _mi_ptr_page(b));
  show();
  mi_free(c);
  mi_thread_done();
  return 0;
}

static int run_thread(LPTHREAD_START_ROUTINE fn) {
  HANDLE t = CreateThread(NULL, 0, fn, NULL, 0, NULL);
  DWORD code = 1;
  if (!t || WaitForSingleObject(t, INFINITE) != WAIT_OBJECT_0) return 1;
  GetExitCodeThread(t, &code);
  CloseHandle(t);
  return (int)code;
}

int main(int argc, char** argv) {
  int mode = argc > 1 ? atoi(argv[1]) : 0;
  mi_heap_get_default();
  void* pin = (mode == 4 ? NULL : mi_malloc(128));
  if (mode == 3) mi_option_enable(mi_option_disallow_arena_alloc);
  if ((!pin && mode != 4) || run_thread(produce) || !a || !b) return 1;
  show();
  if (mode == 4) {
    mi_segment_t* s = _mi_page_segment(_mi_ptr_page(b));
    if (s->memid.memkind != MI_MEM_ARENA) return 3;
    printf("idx=%zu arenas=%zu\n", (size_t)s->memid.mem.arena.block_index,
           (size_t)mi_arena_count);
    mi_collect(true);
    printf("after_force=%zu\n", _mi_arena_segment_abandoned_count());
    show();
  }
  mi_option_set_enabled(mi_option_abandoned_reclaim_on_free, mode == 0 || mode >= 3);
  mi_free(a);
  show();
  if (mode == 2 && run_thread(consume)) return 2;
  mi_option_enable(mi_option_abandoned_reclaim_on_free);
  mi_free(b);
  mi_free(pin);
  mi_collect(true);
  printf("remaining=%zu\n", _mi_arena_segment_abandoned_count());
  return 0;
}
```

## 8. 排查内存滞留时的观察顺序

1. 先读 `page->used` 和页级链头，区分用户仍持有的块和已经归还但尚未结算的块。仅在已同步的调试现场查看非原子字段。
2. 再看 `xheap`、延迟标志、`segment->thread_id` 与 `used/abandoned`，区分单页脱离、整段已发布和正在接管。
3. 查 `memid.memkind`、arena 位图索引和接管条件。用 [`pages/segments` 下的 `-abandoned` 统计](../../src/stats.c#L333-L340) 观察趋势，结合 `_mi_arena_segment_abandoned_count()` 判断扫描可见性。
4. 如果段已经交还，继续检查 [arena 的释放和 purge](../../src/arena.c#L612-L690)。废弃计数归零不保证操作系统的驻留内存立即下降。
