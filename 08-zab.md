# 08 · ZAB 协议（ZooKeeper Atomic Broadcast）

> ZAB 是 **ZooKeeper 专用**的、支持**崩溃恢复的原子广播（Atomic Broadcast）**协议：它保证所有节点以**完全相同的顺序**应用同一批事务，从而让整个集群对外表现为"单一系统映像"。核心就两种模式——正常时**消息广播**（类 2PC 简化版），Leader 挂了就**崩溃恢复**（选主 + 数据同步）。思想与 [07-raft](07-raft.md) 高度相通：多数派 + 任期（epoch）+ 日志有序。重要度 ⭐⭐。📗ZooKeeper 论文 / [31-zookeeper](31-zookeeper)

## 🎯 一句话核心

ZAB = **主备（Primary-Backup）模式下的原子广播 + 崩溃恢复**。所有写请求都由唯一 Leader 串行转成带 **zxid** 的 **Proposal** 广播，收到**多数派 ACK** 后再 COMMIT；Leader 一旦崩溃，集群自动重新选主并做**数据同步**，保证**已提交的事务绝不丢失、未达成多数的事务被丢弃**，且全局顺序不乱。

## 📖 核心原理

**ZAB 不是通用共识算法，而是为 ZooKeeper 的"主从复制 + 全局有序"量身定制的。** ZooKeeper 的数据模型是一棵 ZNode 树，所有**写操作（事务）必须经由 Leader**、并在所有副本上**按同一顺序**回放，读才能保证一致。ZAB 要解决的正是两件事：**正常运行时如何把事务可靠、有序地广播出去**，以及**Leader 崩溃后如何恢复到一个一致的状态并选出新 Leader**。这就是它名字里"Atomic Broadcast（原子广播）+ 崩溃恢复"的含义。

**为什么是"原子"广播？** 广播的每个事务对全体节点而言要么都最终生效、要么都不生效（原子性），且**所有节点看到的事务顺序完全一致**（全序）。ZAB 用两把锁死顺序：一是 **Leader 与 Follower 之间用 FIFO（TCP）通道**，先发的 Proposal 一定先到；二是每个事务带一个**全局单调递增的 zxid**，节点严格按 zxid 顺序处理，绝不允许"跳号"提交。于是即便消息在网络里乱七八糟，落到状态机上的顺序也是唯一确定的。

**为什么必须有崩溃恢复模式？** 分布式三大不可靠（[01-overview-fallacies](01-overview-fallacies.md)）决定了 Leader 随时可能宕机或与集群分区。若 Leader 在"已广播 Proposal 但还没来得及让多数派 COMMIT"时挂掉，新 Leader 必须能判定：哪些事务已经被多数派接受（**必须保留并同步给所有人**），哪些只在旧 Leader 本地存在（**必须丢弃**）。ZAB 的恢复模式通过**选出"拥有最大 zxid 的节点"当新 Leader** + **数据同步**来完成这件事，保证恢复后集群回到一个前缀一致的状态。这与 Raft"新 Leader 必须包含全部已提交日志"的选举限制是同一思想。

**两个关键安全保证（记牢）**：① **已经被 COMMIT（多数派接受）的事务，在后续任何时刻都不能丢失**；② **只在崩溃旧 Leader 上出现、从未达成多数的事务，必须被彻底丢弃**（否则会破坏全序，出现"幽灵事务"）。ZAB 的全部设计都是为这两条服务。

## 🔧 关键方法 / 流程 / 架构

**① 消息广播模式（Broadcast，正常运行）——类 2PC 的简化版**

Leader 收到写请求，生成带 zxid 的 Proposal，广播给所有 Follower；Follower 持久化后回 ACK；Leader 收到**含自己在内的多数派 ACK** 即发 COMMIT。注意：它比 [11-2pc-3pc](11-2pc-3pc.md) 简化——**只需多数派 ACK 而非全体**，因此不会像 2PC 那样被单个节点卡死（无阻塞点）。

```
消息广播（正常）：只要多数派 ACK 即提交，不需全体
     Client
       │ write
       ▼
   ┌────────┐   ①Proposal(zxid)   ┌──────────┐
   │ Leader │ ─────────────────►  │Follower F1│ ──► 持久化 → ②ACK
   │        │ ─────────────────►  │Follower F2│ ──► 持久化 → ②ACK
   └────────┘                     └──────────┘
       │  ③ 收到「多数派 ACK」(含自己) 
       │  ④ 广播 COMMIT ─────────►  各 Follower 应用事务
       ▼
   回复 Client OK
  顺序保证：Leader→Follower 走 FIFO(TCP) + zxid 严格递增，逐条按序提交
```

**② 崩溃恢复模式（Recovery，Leader 挂了）——重新选主 + 数据同步**

```
崩溃恢复（Leader 失联）：
  Step1 选举 Fast Leader Election
        每个节点投票，比较 (epoch, zxid) —— 谁 zxid 最大谁当选
        目的：新 Leader 必含「最新的已提交事务」，不丢数据
                     │
                     ▼
  Step2 发现/建立新 epoch（朝代+1）
        新 Leader 递增 epoch，旧 epoch 的消息一律作废（防旧主复活捣乱）
                     │
                     ▼
  Step3 数据同步 Sync
        新 Leader 以自己的日志为准，把「已提交事务」补齐给每个 Follower：
          · Follower 缺的 → DIFF/TRUNC/SNAP 补齐或截断多余部分
          · 未达多数的旧 Proposal → 被丢弃
        多数 Follower 同步完成 → 集群可用
                     │
                     ▼
  Step4 回到「消息广播」模式，正常对外服务
```

**★ zxid：64 位事务 ID（ZAB 的灵魂）**

```
zxid = 64 bit
 ┌───────────────────────┬───────────────────────┐
 │  高 32 位：epoch       │  低 32 位：counter      │
 │  朝代/任期(选主一次+1) │  同一 epoch 内递增计数   │
 └───────────────────────┴───────────────────────┘
 · 每选出一个新 Leader，epoch +1，counter 归零重新计
 · 比较大小：先比 epoch，再比 counter
 · 作用①：epoch 让「旧 Leader 复活」时因 epoch 更小而被拒绝，避免脑裂捣乱（≈ Raft 的 term）
 · 作用②：counter 保证同一朝代内事务全局有序、不跳号
```

**选主与数据一致性**：Fast Leader Election 的核心投票依据就是 zxid——**谁的 zxid 最大（数据最新），谁优先当选**；这从机制上保证新 Leader 一定**拥有全部已提交事务**，从而恢复后不会丢已提交数据。这与 Raft 选举时"日志更新（up-to-date）者才能当选"如出一辙。

## 🔑 要点速记

- ZAB = ZooKeeper 专用的**支持崩溃恢复的原子广播**协议：保证事务在所有节点**同序应用**。
- **两种模式**：正常 = **消息广播**（Leader Proposal → 多数派 ACK → COMMIT，类 2PC 简化版）；Leader 挂 = **崩溃恢复**（选主 Fast Leader Election + 数据同步）。
- **只需多数派 ACK**（非全体），故无 2PC 的单点阻塞；提交靠 Quorum。
- **zxid 64 位** = 高 32 位 **epoch（朝代/任期）** + 低 32 位**递增 counter**；比较先 epoch 后 counter。
- **epoch** 让旧 Leader 复活也无法捣乱（epoch 更小被拒），作用同 Raft 的 term。
- **顺序双保险**：Leader↔Follower **FIFO(TCP)** + **zxid 严格递增**，逐条按序提交。
- **选主选 zxid 最大者** → 新 Leader 必含最新已提交事务 → **已提交不丢、未达多数丢弃**。
- ZooKeeper 由此提供三大保证：**顺序一致性、原子性、单一系统映像**。

## ❓ 高频面试题

**Q：ZAB 有哪两种模式？分别在什么时候工作、干什么？**
A：**消息广播（Broadcast）**用于正常运行：Leader 把每个写请求包成带 zxid 的 Proposal 广播给 Follower，收到**含自己在内的多数派 ACK** 后广播 COMMIT，各节点按 zxid 顺序应用——本质是 **2PC 的简化版，但只要多数派而非全体**，所以没有 2PC 的阻塞点。**崩溃恢复（Recovery）**用于 Leader 宕机/失联：先 **Fast Leader Election** 选出新主（选 zxid 最大者），再 **数据同步**把已提交事务补齐给所有 Follower、丢弃未达多数的残留 Proposal，最后切回广播模式。两句话记：**正常靠广播、故障靠恢复**。

**Q：zxid 是什么？高低位各是什么、为什么要有 epoch？**
A：zxid 是 64 位全局事务 ID，**高 32 位是 epoch（朝代/任期），低 32 位是同一 epoch 内的递增 counter**。counter 保证同一朝代事务严格有序、不跳号；**epoch 保证 Leader 更替后旧 Leader 即使复活也捣不了乱**——它的 epoch 比新朝代小，Follower 会拒绝它的旧 Proposal，从而避免脑裂/幽灵事务。这与 Raft 的 **term** 是同一设计：用单调递增的任期号给"谁是当前合法 Leader"划清边界。比较 zxid 时先比 epoch 再比 counter。

**Q：ZAB 怎么保证"已提交的事务不丢、没提交的被丢弃"？**
A：靠**选举限制 + 数据同步**两步。选举时投票比较 zxid，**只选拥有最大 zxid（数据最新）的节点当 Leader**——因为已提交事务必然被多数派持有，而新 Leader 从多数派中产生，所以它一定包含全部已提交事务，不会丢。恢复阶段新 Leader 以自己日志为基准做同步：Follower 缺的用 DIFF/SNAP 补齐，多出来的（旧 Leader 遗留但未达多数的 Proposal）用 TRUNC 截断丢弃。两者结合，保证集群恢复到一个**前缀一致**的状态。

**Q：ZAB 和 Raft 有什么异同？（高频）**
A：**思想相通**——都靠**多数派（Quorum）** 达成提交、都用**单调递增的任期号**（ZAB 的 epoch ≈ Raft 的 term）隔离新旧 Leader、都保证**日志/事务全局有序**、都要求新 Leader 拥有最新已提交数据。**差异**：Raft 定位**通用、强调易理解**，把共识拆成清晰的 Leader 选举 + 日志复制 + 安全性三块，是可独立复用的算法；ZAB 是**为 ZooKeeper 的主从复制定制**，强调**全局有序的原子广播**并与崩溃恢复深度耦合，正常运行走"Proposal→多数 ACK→COMMIT"的广播流程。一句话：**Raft 是通用共识、ZAB 是为 ZK 定制的原子广播，二者内核一致**。

**Q：ZAB 的消息广播和 2PC 有什么区别？**
A：形似（都有"提议—确认—提交"两阶段），但关键差异是：**2PC 要求所有参与者都 ACK 才能提交**，任一参与者慢或挂就**全局阻塞**（[11-2pc-3pc](11-2pc-3pc.md) 的核心缺陷）；ZAB **只需多数派 ACK** 即可 COMMIT，少数慢/挂节点不影响提交，且配合崩溃恢复模式，**Leader 挂了能自动选新主继续**，而 2PC 的协调者是单点、挂了会长时间阻塞。所以说 ZAB 是"能容错、无阻塞的 2PC 简化版"。

## ⚠️ 易错点 / 加分项

- ⚠️ **ZAB ≠ Paxos，也不是通用共识**：它是**为 ZooKeeper 定制的原子广播**协议，强调"主备 + 全局有序"，不能拿去当通用 Paxos/Raft 用。回答时别把三者混为一谈。
- ⚠️ **提交只需多数派、不是全体**——别把它说成"所有 Follower ACK 才 COMMIT"，那是 2PC 不是 ZAB。
- ⚠️ **epoch 别只说"版本号"**：要点出它的作用是**隔离新旧 Leader、防止旧主复活捣乱**，等价于 Raft 的 term，这是给分的关键。
- ✅ **加分**：能把 zxid 拆成 `epoch(高32) + counter(低32)`，并说清"选主比 zxid 大小、比较先 epoch 后 counter"，比只背"64 位事务 ID"高一档。
- ✅ **加分**：能把 **ZAB 的顺序保证** 落到"**FIFO(TCP) 通道 + zxid 严格递增 + 逐条按序提交**"三点，并点明这正是 ZooKeeper 能提供**顺序一致性**的底层原因。
- ✅ **加分**：能主动做 **ZAB vs Raft vs 2PC** 三方对比——多数派共同、epoch/term 相通、2PC 需全体而阻塞——体现体系化理解。
- 🔗 相关：通用共识对照 → [07-raft](07-raft.md)；两阶段提交对照 → [11-2pc-3pc](11-2pc-3pc.md)；分布式地基（三大不可靠）→ [01-overview-fallacies](01-overview-fallacies.md)；ZAB 之上的 ZooKeeper 组件用法 → [31-zookeeper](31-zookeeper)。
