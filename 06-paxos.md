# 06 · Paxos 算法（Paxos）

> 共识 = 让一组会宕机、消息会丢/延迟的节点，就"某个值"达成不可撤销的一致；Paxos 是第一个被严格证明正确的共识协议，用**递增提案号 + 两阶段（Prepare/Accept）+ 多数派**保证"只会选出一个值"。它是选主、原子提交、复制日志的共同底座，也以晦涩难懂著称。重要度 ⭐⭐。📄Lamport《The Part-Time Parliament》(1998) / 《Paxos Made Simple》(2001)

## 🎯 一句话核心

在网络不可靠、节点会宕机的前提下，Paxos 保证多个 Proposer 即使并发提案，最终**被"确定（chosen）"的值有且只有一个**，且一旦确定就不会更改。其秘诀是：每个提案带一个全局递增的**提案号 n**，Acceptor 用"承诺不再接受更小 n"来排斥旧提案，用**多数派两两必相交**来保证唯一性——**没有单点、没有中心裁判，靠多数派逼近可靠**（延续 [01-overview-fallacies](01-overview-fallacies.md) 的方法论）。

## 📖 核心原理

**共识问题（Consensus）是什么？** 一组节点要就某个值达成一致，且满足：**一致性（Agreement）**——所有节点最终认定同一个值；**有效性（Validity）**——被选中的值必须是某个节点真实提出过的；**可终止性（Termination）**——非拜占庭前提下最终能出结果。难点全在 [01-overview-fallacies](01-overview-fallacies.md) 说的三个不可靠：消息会丢/延迟/乱序、节点会随时宕机、无法区分"对方挂了"还是"响应还没回来"。共识是分布式的**基石**——**选主、原子提交、复制日志本质都是共识**（对一个日志槽里放哪个值反复达成共识）。FLP 不可能性定理指出：纯异步 + 允许一个节点故障时，没有确定性算法能同时保证一致性与可终止性；Paxos 的做法是牺牲"理论上的一定终止"（用超时/Leader 在工程上推进），换取"永不出错的一致性"——**它只要求进展是有条件的，但绝不允许选出两个不同值**。

**Basic Paxos 三种角色（一个物理节点可同时兼任多个）：**

| 角色 | 中文 | 职责 |
|---|---|---|
| **Proposer** | 提案者 | 发起提案，驱动两阶段，试图让某个值被选中 |
| **Acceptor** | 接受者 | 对提案投票；**多数 Acceptor 接受即"选中"**；持久化自己的承诺与已接受值 |
| **Learner** | 学习者 | 学习最终被选中的值（如应用到状态机），不参与决策 |

关键在于**决策权分散在 Acceptor 群体**，没有任何单点说了算。一个值被"确定（chosen）"的定义是：**被一个多数派（Quorum，通常是 ⌊N/2⌋+1 个）的 Acceptor 接受了同一个 (n, value)**。

**为什么"两阶段"缺一不可？** 若只有 Accept 一个阶段，两个 Proposer 并发提不同值、各自凑到不同 Acceptor 的多数，就可能选出两个值。Prepare 阶段的作用是**先探测**：Proposer 在真正提值前，先向多数 Acceptor 申请"用提案号 n 占坑"，同时**打听有没有更早被接受的值**——如果有，它就必须**放弃自己的值、改提那个已被接受的值**。这条"继承已接受值"的规则，配合多数派相交，正是唯一性的数学根源。

**多数派（Quorum）保证唯一性：** 任意两个多数派**必有交集**（两个超过半数的集合不可能不相交）。于是若值 v 已被多数派 Q1 接受而确定，任何后续用更大 n 发起的 Proposer，其 Prepare 打到的多数派 Q2 必与 Q1 相交，交集里的 Acceptor 会把 v 回报给它，逼它继续提 v——**从而不可能再选出另一个值**。这就是 Paxos 安全性的核心不变式。

## 🔧 关键方法 / 流程 / 架构

**Basic Paxos 两阶段（严格版，对标 Lamport 论文）：**

**阶段一 · Prepare（准备 / 占坑与打听）**
1. Proposer 选一个**全局递增且唯一**的提案号 `n`（如"轮次号.节点ID"保证不重复），向**至少多数** Acceptor 发送 `Prepare(n)`。
2. Acceptor 收到 `Prepare(n)`：若 `n` **大于**它见过的所有提案号 → **承诺（promise）**今后不再接受编号 `< n` 的任何提案，并**返回它已接受过的最大提案号对应的 (acceptedN, acceptedValue)**（若从未接受过则返回空）；否则忽略/拒绝。

**阶段二 · Accept（接受 / 提值）**
3. Proposer 若收到**多数** Acceptor 的 promise：确定要提的值 `value`——**若任一 promise 带回了已接受值，则必须选其中 acceptedN 最大的那个值**；**若全部为空，才可用自己的值**。然后向这些 Acceptor 发 `Accept(n, value)`。
4. Acceptor 收到 `Accept(n, value)`：只要**没有**承诺过更大的编号（即 `n` 仍 ≥ 它承诺的编号）→ **接受**该提案，持久化 `(n, value)`；否则拒绝。
5. 一旦 `(n, value)` 被**多数** Acceptor 接受 → 值被**确定（chosen）**。Acceptor 把结果告知 Learner（或 Learner 主动学习），共识完成。

```
   Proposer                Acceptor A   Acceptor B   Acceptor C        (多数=2/3)
      │                        │            │            │
 ①选提案号 n=5                 │            │            │
      │────Prepare(5)─────────►│            │            │
      │────Prepare(5)──────────┼───────────►│            │
      │                        │            │            │
      │   ②A/B 没见过更大号 → 承诺不再收 <5，回报"已接受值"(此处为空)
      │◄───Promise(5, 无)──────│            │            │
      │◄───Promise(5, 无)──────┼────────────│            │
      │                        │            │            │
 ③收到多数 Promise 且都为空    │            │            │
   → 用自己的值 value=X        │            │            │
      │────Accept(5, X)───────►│            │            │
      │────Accept(5, X)────────┼───────────►│            │
      │                        │            │            │
      │   ④A/B 未承诺更大号 → 接受并持久化 (5, X)
      │◄───Accepted(5, X)──────│            │            │
      │◄───Accepted(5, X)──────┼────────────│            │
      │                        │            │            │
 ⑤被多数(A,B)接受 → 值 X 被"确定(chosen)" ──► 通知 Learner
```

**继承已接受值的关键分支（保证唯一性）：** 若在 ② 中有 Acceptor 回报了 `(acceptedN=3, acceptedValue=Y)`，则 Proposer 在 ③ **必须放弃 X、改提 Y**（`Accept(5, Y)`）——因为 Y 可能已被之前的多数派确定，绝不能覆盖。

**活锁（Livelock）问题：** 两个 Proposer 交替抬高提案号——P1 发 Prepare(1)、P2 发 Prepare(2) 让 P1 的 Accept(1) 被拒、P1 再发 Prepare(3) 让 P2 的 Accept(2) 被拒……如此往复，**谁的 Accept 都成功不了**，系统活着却无进展（这是 FLP 不可能性在工程上的体现）。

**解法 → 选一个稳定 Leader（Multi-Paxos）：** 只让唯一的 Leader 发起提案，杜绝提案号竞争。更进一步，**Leader 稳定后可跳过 Prepare 阶段**：第一次为整段日志做一次 Prepare 占据高编号，之后**连续对多个日志槽只跑 Accept 阶段**，把每次共识从两轮 RTT 降到一轮，用于**复制日志**（状态机复制）。这就是工业界真正使用的 **Multi-Paxos**，其形态已非常接近 [07-raft](07-raft.md)——Raft 可视为对 Multi-Paxos 加上"强 Leader + 明确任期 + 日志连续性约束"的更易懂重述。

## 🔑 要点速记

- **共识三要素**：Agreement（一致）/ Validity（值须被提过）/ Termination（能终止）；选主、原子提交、复制日志都是共识。
- **三角色**：Proposer 提案 / Acceptor 投票（多数接受即 chosen）/ Learner 学习结果；一节点可兼任。
- **两阶段**：Prepare(n) 占坑并打听已接受值 → Accept(n, value) 提值；被**多数** Acceptor 接受 → 值确定。
- **提案号 n 全局递增且唯一**；Acceptor 承诺"不再接受更小 n"，并回报已接受的最大提案值。
- **Accept 提的值不一定是自己的**：若 Prepare 回报了已接受值，必须选 acceptedN 最大者，**不能覆盖可能已确定的值**——这是唯一性根源。
- **多数派两两必相交** → 一旦某值被一个多数派确定，后续 Proposer 必被逼继承同一值 → **绝不会选出两个不同值**。
- **活锁**：多 Proposer 抬号互相拒绝 → 引入 **Leader（Multi-Paxos）**，稳定后跳过 Prepare 连续提交，接近 Raft。

## ❓ 高频面试题

**Q：Basic Paxos 为什么必须是两个阶段？只保留 Accept 行不行？**
A：不行。若只有 Accept，两个 Proposer 并发提不同值、各自凑到不同的 Acceptor 多数，就会选出两个值，破坏一致性。Prepare 阶段有两个不可替代的作用：①用递增提案号 `n` **占坑**——让 Acceptor 承诺不再接受更小的号，从而使旧提案的 Accept 失效，实现"新压旧"；②**打听**——收集 Acceptor 已接受过的值，一旦发现有值可能已被确定，Proposer 必须放弃自己的值改提那个已接受值。正是"Prepare 先探测再决定提什么值"这一步，配合多数派相交，才保证了全局只会确定一个值。

**Q：Paxos 是怎么保证"只选出一个值"的？请说到数学根源。**
A：核心是**多数派两两必有交集**这一不变式。设值 v 被多数派 Q1 接受而确定。任何之后用更大提案号 `n'` 发起的 Proposer，其 Prepare 必须打到一个多数派 Q2；由于 Q2 与 Q1 相交，交集里至少一个 Acceptor 接受过 v，会在 promise 里把 v 回报给新 Proposer。而 Paxos 规则强制：Proposer 若收到任何已接受值，**必须提其中 acceptedN 最大的值**，也就是被逼着继续提 v。如此归纳下去，无论多少轮、多少 Proposer，都只会确定 v。所以唯一性不靠时间、不靠中心裁判，纯靠"多数派相交 + 继承已接受值"两条规则。

**Q：什么是 Paxos 的活锁？Multi-Paxos 如何解决，为什么更快？**
A：活锁指多个 Proposer 交替抬高提案号、互相让对方的 Accept 被拒，导致谁也提交不成功——系统活着但无进展（FLP 不可能性的工程投影）。解法是选一个**稳定 Leader**，只有它能发起提案，消除提案号竞争。Multi-Paxos 进一步优化：Leader 稳定后**为整段日志只做一次 Prepare**占据高编号，之后对连续的日志槽**只跑 Accept 阶段**，把每个值的共识从两轮 RTT 降到一轮，非常适合**复制日志**这种要连续对多个位置达成共识的场景。这也是它比 Basic Paxos 快、且被工业界真正采用的原因。

**Q：Basic Paxos 和 Multi-Paxos、Raft 是什么关系？**
A：Basic Paxos 只解决"对**单个值**达成一次共识"，且有活锁、性能差，不能直接用于实际系统。Multi-Paxos 是它的工程化：加稳定 Leader、跳过重复 Prepare，用来对**一串日志槽连续共识**，实现状态机复制。Raft（[07-raft](07-raft.md)）解决的是同一问题，可看作 Multi-Paxos 的"易懂重述"——它用强 Leader、明确的任期（term）、以及"日志必须连续、只能顺序追加"的约束，把 Paxos 里最难理解的部分结构化。Lamport 的 Paxos 以晦涩著称，Raft 正是**为"更容易理解和实现"而设计**的。

## ⚠️ 易错点 / 加分项

- ⚠️ **别以为 Proposer 一定提交自己的值**——Accept 阶段的值取决于 Prepare 的回报：只要有 Acceptor 回报了已接受值，就必须选 acceptedN 最大的那个，不能用自己的。这一步是新手最常答错、也是唯一性的命门。
- ⚠️ **"多数接受"才叫 chosen，不是"某个 Acceptor 接受"**——单个 Acceptor 接受不算确定；被 ⌊N/2⌋+1 个接受才不可撤销。Learner 判断已确定也需看到多数派的接受。
- ⚠️ **提案号 n 必须全局唯一且递增**——常用"计数.节点ID"编码保证不同 Proposer 不会撞号，否则承诺机制失效。
- ✅ **加分**：能点出 Paxos 与 [01-overview-fallacies](01-overview-fallacies.md) 的关系——它正是"不信任单节点、靠多数派 Quorum 在不可靠之上逼近可靠"方法论的教科书实现；并能引用 FLP 不可能性说明为何要靠 Leader/超时在工程上推进终止性。
- ✅ **加分**：能区分 Basic / Multi-Paxos，并说清"跳过 Prepare"如何把两轮降为一轮、如何演化到状态机复制与 Raft，显示读过一手论文而非八股。
- 🔗 下一步：更易理解的共识实现 → [07-raft](07-raft.md)；理论地基（三大不可靠、多数派方法论）→ [01-overview-fallacies](01-overview-fallacies.md)；框架落地见 [`../spring-learning/07-spring-cloud`](../spring-learning/07-spring-cloud)，速答见 [`../interview/01-cheatsheet/10-distributed`](../interview/01-cheatsheet/10-distributed)。
