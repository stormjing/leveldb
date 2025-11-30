# LevelDB 源码精读计划 (4周挑战)

**目标**：精通 LevelDB 核心原理（LSM-Tree、Arena 内存管理、并发控制），为搜索技术深入和高级后端面试做准备。
**当前进度分支**：`learning`
**作者**：Jules (Assist for User)

---

## 📅 前置准备 (Week 0 - ASAP)

**核心痛点攻克**：C++11 Memory Model 与 Atomics
LevelDB 的核心并发组件 `SkipList` 严重依赖内存序。为了看懂源码，你需要补习以下概念：

1.  **Atomicity (原子性)** vs **Ordering (顺序性)**：
    *   理解为什么 `i++` 不是原子的。
    *   了解 `std::atomic<T>`。
2.  **Memory Orders (内存序)**：
    *   **Relaxed (`memory_order_relaxed`)**: 只保证原子性，不保证顺序。
    *   **Acquire (`memory_order_acquire`)**: 读操作。保证该操作之后的读写不会被重排到该操作之前。
    *   **Release (`memory_order_release`)**: 写操作。保证该操作之前的读写不会被重排到该操作之后。
    *   *LevelDB 场景*：写线程用 `Release` 发布数据，读线程用 `Acquire` 看到发布的数据。
3.  **LevelDB 的封装**：
    *   阅读 `port/port_posix.h` 或 `port/atomic_pointer.h`。LevelDB 为了兼容旧编译器，早期自己封装了 AtomicPointer。现在的版本多用 C++11 标准库，但理解这个历史对读懂旧代码很有用。

---

## 📅 Week 1: 地基与数据格式 (Foundation)

**目标**：理解数据在磁盘和内存中究竟长什么样。这是理解一切 I/O 的基础。

### 核心模块
*   **Utils**: `Arena`, `Coding`, `Status`
*   **SSTable**: `Block`, `TableBuilder`

### 必读文件
1.  `util/arena.h` / `util/arena.cc` (内存管理)
2.  `util/coding.cc` (编码)
3.  `table/block_builder.cc` (Block 构建)
4.  `table/format.cc` (SSTable 格式)

### 🔑 核心入口类
*   `Arena`: 简单的内存池。
*   `BlockBuilder`: SSTable 数据块的构建器。

### ❓ 深度思考题 (面试/原理)
1.  **Arena 内存分配策略**
    *   *问题*：LevelDB 为什么不直接用 `malloc`/`new`？Arena 是如何解决内存碎片（Memory Fragmentation）问题的？
    *   *源码线索*：查看 `AllocateFallback` 函数。默认 `kBlockSize` (4096 bytes) 是如何被切分的？如果申请一个非常大的内存块（> 4KB），Arena 会怎么处理？
    *   *你的笔记*：(在此处记录)

2.  **变长编码 (Varint)**
    *   *问题*：在 `util/coding.cc` 中，`PutVarint32` 是如何实现的？相比于定长 4 字节 int，Varint 在存储 "小整数"（如长度字段）时有什么优势？这对于数据库存储密度有什么影响？
    *   *你的笔记*：(在此处记录)

3.  **Restart Points (前缀压缩优化)**
    *   *问题*：SSTable 的 Block 中 "Restart Points" (重启点) 的作用是什么？它如何权衡 "空间压缩率" (Common Prefix 压缩) 和 "查找速度" (二分查找 vs 线性扫描)？
    *   *源码线索*：`BlockBuilder::Add` 中的 `counter_ < options_->block_restart_interval` 逻辑。
    *   *你的笔记*：(在此处记录)

---

## 📅 Week 2: 内存组件与并发 (In-Memory & Concurrency)

**目标**：攻克写路径的热点。理解 LevelDB 如何在不加锁的情况下实现读操作。

### 核心模块
*   **MemTable**: 内存表
*   **SkipList**: 跳表 (并发核心)

### 必读文件
1.  `db/memtable.h` / `db/memtable.cc`
2.  `db/skiplist.h` (也就是 MemTable 的底层结构，**重点中的重点**)
3.  `db/write_batch.cc`

### 🔑 核心入口类
*   `MemTable`
*   `SkipList`

### ❓ 深度思考题 (面试/原理)
1.  **无锁并发读 (Lock-Free Read)**
    *   *问题*：`SkipList` 的 `Insert` 操作需要外部加锁（在 `DBImpl` 中加），但 `Find` (Read) 操作完全不用锁。这是如何做到的？
    *   *源码线索*：仔细阅读 `db/skiplist.h` 中的 `FindGreaterOrEqual` 和 `SetNext`。观察 `std::memory_order_acquire` 和 `release` 的配对使用。解释为什么读者永远不会看到 "半写入" 的节点？
    *   *你的笔记*：(在此处记录)

2.  **Key 的内部结构 (InternalKey)**
    *   *问题*：`MemTable` 存储的 Key 实际上是 `UserKey + SequenceNumber + Type`。为什么 `SequenceNumber` 要按**降序**排列？（提示：这跟 `Get` 操作时想读到最新的版本有关）。
    *   *你的笔记*：(在此处记录)

3.  **WriteBatch 的原子性**
    *   *问题*：LevelDB 支持 `WriteBatch`（批量写）。在 `InsertInto` 函数中，它是如何遍历 Batch 并插入 MemTable 的？如果中途失败了怎么办（虽然内存写很难失败）？这保证了什么级别的原子性？
    *   *你的笔记*：(在此处记录)

---

## 📅 Week 3: 版本控制与 LSM 结构 (Versioning & LSM)

**目标**：理解 LSM-Tree 的 "Tree" 是如何维护的。文件分层、Compaction 挑选逻辑。

### 核心模块
*   **VersionSet**: 版本集合管理
*   **Manifest**: 元数据存储

### 必读文件
1.  `db/version_set.h` / `db/version_set.cc` (最复杂的文件之一)
2.  `db/version_edit.cc`
3.  `db/filename.cc`

### 🔑 核心入口类
*   `VersionSet`
*   `Version` (代表数据库在某一时刻的一个快照视图)

### ❓ 深度思考题 (面试/原理)
1.  **Level 0 vs Level N 的区别**
    *   *问题*：Level 0 的 SSTable 文件之间允许 Key 重叠，而 Level > 0 不允许。这直接决定了读路径在 L0 必须由新到旧遍历所有文件，而在 Ln 只需要二分查找。
    *   *源码线索*：找到 `Version::Get` 函数，看它是如何区分处理 L0 和其他 Level 的。
    *   *你的笔记*：(在此处记录)

2.  **引用计数 (Reference Counting)**
    *   *问题*：`Version` 类也是用引用计数的。当发生 Compaction 生成新 Version 时，旧 Version 可能还在被某个读请求（Iterator）使用。LevelDB 是如何保证旧文件不被立即删除的？
    *   *源码线索*：`VersionSet::current_` 以及 `Version::Ref()` / `Unref()`。
    *   *你的笔记*：(在此处记录)

3.  **Compaction Score (谁该被合并？)**
    *   *问题*：LevelDB 什么时候触发 Compaction？阅读 `Finalize` 函数，了解 `compaction_score_` 是怎么算的。除了 "文件总大小" (Size Compaction)，LevelDB 还有一个 "Seek Compaction"，它是为了解决什么问题？
    *   *你的笔记*：(在此处记录)

---

## 📅 Week 4: 整合与胶水层 (The Glue)

**目标**：串联整个读写流程。WAL (Write-Ahead Log)、故障恢复、流量控制。

### 核心模块
*   **DBImpl**: 数据库主逻辑
*   **Log**: 日志读写

### 必读文件
1.  `db/db_impl.h` / `db/db_impl.cc` (总入口)
2.  `db/log_writer.cc`
3.  `db/log_reader.cc`

### 🔑 核心入口类
*   `DBImpl`

### ❓ 深度思考题 (面试/原理)
1.  **写压力控制 (Backpressure / MakeRoomForWrite)**
    *   *问题*：这是一个极高频的面试题。当写入速度过快，后台 Compaction 来不及合并时，LevelDB 会怎么做？
    *   *源码线索*：在 `db_impl.cc` 的 `MakeRoomForWrite` 函数中。寻找 `usleep` 和 `cv_.Wait()`。它定义了哪几个阈值（L0 文件数达到 8? 12?）？这如何防止 OOM？
    *   *你的笔记*：(在此处记录)

2.  **Crash Recovery (故障恢复)**
    *   *问题*：`DBImpl::Open` 时会调用 `Recover`。它是如何利用 `MANIFEST` 文件和 `LOG` (WAL) 文件将数据库恢复到崩溃前的一致状态的？
    *   *你的笔记*：(在此处记录)

3.  **快照 (Snapshot) 的本质**
    *   *问题*：用户调用 `GetSnapshot()` 拿到的 `Snapshot` 对象本质上只是一个 `SequenceNumber`。结合 Week 2 的知识，解释为什么读取时带着这个 SequenceNumber 就能实现 "Repeatable Read"（可重复读）？旧数据是如何被清理的（与 Snapshot 的关系）？
    *   *你的笔记*：(在此处记录)
