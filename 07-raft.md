# 07 · Raft 算法（Raft）

> Raft 是一个**为"可理解性"而设计**的共识算法，用来让一组节点在崩溃故障下就一份**复制日志（Replicated Log）**达成一致，从而实现一个可容错的复制状态机。它把共识拆成三个正交子问题——**Leader Election（选主）、Log Replication（日志复制）、Safety（安全性）**——每一块都能单独讲清。功能等价于 Paxos 但明显更易懂、更易工程化，是 etcd/Consul/TiKV 的共识内核。重要度 ⭐⭐⭐。📄Diego Ongaro & John Ousterhout,《In Search of an Understandable Consensus Algorithm》(Raft, USENIX ATC 2014)

## 🎯 一句话核心

**选一个强 Leader，所有写请求都经 Leader，日志只从 Leader 单向流向 Follower，被"多数派（Quorum）"复制的日志才算 committed。** Raft 用**强领导者 + 任期 Term（逻辑时钟）+ 多数派**这三板斧，把"多节点达成一致"这件难事变成一件可以照着流程图实现的事。只要**多数节点存活且能互通**，集群就能持续对外提供一致的服务。

## 📖 核心原理

**为什么需要 Raft？** 分布式系统要在部分节点宕机时仍不丢数据、不出分歧，本质要解决**共识（Consensus）**：让多个节点对"一系列操作的顺序"达成一致。理论上 Paxos（[06-paxos](06-paxos.md)）已解决，但 Paxos 极难理解、更难正确实现，工业界长期"人人都在用 Paxos 的变体，却没人说得清自己实现的是不是对的"。Raft 的**首要设计目标就是可理解性（understandability）**——用**问题分解**和**减少状态空间**（更强的约束、更少的不确定分支）换取工程可实现性，正确性等价于 Paxos。

**复制状态机（Replicated State Machine）模型。** 每个节点 = 一致性模块 + 一份日志 + 一个状态机。客户端命令先被一致性模块（Raft）追加为**日志条目（log entry）**，各节点日志内容与顺序一旦一致，各自的状态机**按同一顺序应用（apply）同一批命令**，就必然到达同一状态。所以共识问题 = **保证各节点的复制日志完全一致**。Raft 的全部机制都是围绕"让日志安全地保持一致"。

**Raft 把共识分解为三个子问题（记牢，这是 Raft 的骨架）：**

| 子问题 | 解决什么 | 核心手段 |
|---|---|---|
| **Leader Election 选主** | 没有 Leader 时选出一个新的 | 心跳超时 + 任期 Term + 多数票 + 随机化超时 |
| **Log Replication 日志复制** | Leader 把客户端命令一致地复制到全体 | AppendEntries + 日志匹配 + 多数派 commit |
| **Safety 安全性** | 保证一旦 commit 绝不丢、绝不出现分歧 | 选举限制 + 只提交当前 term + Leader Completeness |

**强领导者（Strong Leader）是 Raft 的灵魂。** 与 Paxos"人人平等、任何节点都能提议"不同，Raft 规定：**任一时刻至多一个 Leader，日志只从 Leader 单向流向 Follower，客户端所有写都走 Leader。** 这个强约束极大简化了系统——冲突解决、日志一致性判断都集中在 Leader，一处正确即可，这正是 Raft 比 Paxos 好懂的关键。代价是 Leader 是写入瓶颈与单点（靠快速重选缓解）。

**任期 Term —— Raft 的逻辑时钟。** 时间被切成连续编号的 **term**，每个 term 以一次选举开始。term 号**单调递增**，每发起一次选举就 +1。它有两个不可替代的作用：①**充当逻辑时钟**，让节点识别过期信息；②**检测并驱逐过期 Leader**。规则：每个 RPC 都带发送者的 term；**收到更大的 term 就立刻更新自己的 term 并退回 Follower**；**收到比自己小的 term 的请求则直接拒绝**。于是"老 Leader"从分区里回来一发消息就会发现自己 term 落后，主动下台——不需要额外的故障检测。一个 term 内**至多一个 Leader**（选举需多数票，多数派唯一）。

## 🔧 关键方法 / 流程 / 架构

### 三种角色与状态转换

任一时刻，每个节点处于 **Follower / Candidate / Leader** 之一：

- **Follower（跟随者）**：被动，只响应 Leader 和 Candidate 的 RPC，不主动发起。正常时集群是"1 Leader + N Follower"。
- **Candidate（候选人）**：选举期间的过渡态，用于拉票竞选 Leader。
- **Leader（领导者）**：处理所有客户端请求，周期性向所有 Follower 发**心跳**维持权威。

```
                    ┌──────────────────────────────────────────┐
                    │                                          │
              启动 / 收到更大 term / 发现新 Leader              │
                    │                                          │
                    ▼                                          │
              ┌───────────┐   选举超时(没收到心跳)         ┌───────────┐
   ┌────────► │ Follower  │ ───── term+1, 投自己 ────────► │ Candidate │
   │          └───────────┘   并向所有节点拉票(RequestVote) └───────────┘
   │                ▲                                    │    │    │
   │   发现更高term / │                     拿到多数票    │    │    │ 选举再次超时
   │   已有合法Leader │                    (成为 Leader) │    │    │ (选票瓜分)
   │                │                                   ▼    │    │ → term+1 重新选举
   │          ┌───────────┐                       ┌───────────┐ │  (循环回 Candidate)
   └───────── │  Leader   │ ◄─────────────────────┘           │◄┘
              └───────────┘  发现更高 term 立即退位              │
                    │                                          │
                    └── 周期性广播心跳(空 AppendEntries)维持权威 ┘
```

### ★ 选主 Leader Election（流程）

1. 集群启动时全体是 Follower。Leader 周期性发心跳（空的 AppendEntries）。
2. Follower 在**选举超时（election timeout）**内没收到 Leader 心跳 → 认为 Leader 失效，发起选举：**自己 term + 1，转为 Candidate，先投自己一票**，并行向所有其他节点发 **RequestVote RPC**。
3. 三种结局：
   - **赢得选举**：收到**多数派（含自己，(N/2)+1 票）**的投票 → 成为 Leader，立即广播心跳宣示权威、阻止新选举。
   - **别人先当选**：收到某 AppendEntries，其 term ≥ 自己 → 承认对方为 Leader，退回 Follower。
   - **平票 / 无人过半（split vote 选票瓜分）**：本轮选举超时无结果 → term 再 +1，开新一轮选举。
4. **投票约束**：每个节点在**一个 term 内最多投一票**（先到先得），且只投给**日志不比自己旧**的 Candidate（见安全性）。多数派唯一，保证一个 term 至多一个 Leader。
5. **★ 随机化选举超时（randomized election timeout，如 150~300ms 内随机）**：这是 Raft 解决"选票瓜分"的关键小技巧。各节点超时时刻错开，大概率只有一个节点最先超时并抢先拉票、抢先当选，把出现平票的概率压到很低；即便偶发平票，下一轮随机化也能快速收敛。

### ★ 日志复制 Log Replication（流程）

日志条目结构：`(term, index, command)`——**term** 是创建它的 Leader 的任期，**index** 是它在日志中的位置。

```
① 客户端 ──写命令──► Leader
                       │  ② Leader 把命令作为新 entry 追加到本地日志(尚未 commit)
                       ▼
        ③ 并行发 AppendEntries RPC ──► 所有 Follower(带 prevLogIndex/prevLogTerm 做一致性检查)
                       │
                       ▼
        ④ 一旦该 entry 被"多数派"成功复制 → Leader 将其标记为 committed
                       │      (同时该 entry 之前的所有 entry 也随之 committed)
                       ▼
        ⑤ Leader 把 committed 命令 apply 到状态机 ──► ⑥ 回复客户端成功
                       │
                       ▼
        ⑦ 后续 AppendEntries/心跳携带 leaderCommit，Follower 得知并 apply 到各自状态机
```

- **committed（已提交）的定义**：一条 entry 被**多数派节点**持久化后即为 committed；**committed 即不可撤销、最终一定会被所有状态机应用**。这是对客户端的承诺。
- **心跳 = 空的 AppendEntries**（不带 entry），既维持 Leader 权威、抑制新选举，也顺带传播 `leaderCommit` 推进 Follower 的提交。
- **日志匹配特性（Log Matching Property）**：每个 AppendEntries 携带**紧邻新条目之前那条**的 `prevLogIndex` 与 `prevLogTerm`。Follower 只有在本地该位置的 term 匹配时才接受，否则拒绝。由此可归纳证明：**若两节点的日志在某 index 上 term 相同，则该 index 及之前的所有条目完全相同。** 一致性检查像"归纳步进"，保证日志前缀始终一致。
- **冲突修复**：Follower 落后或有脏尾（旧 Leader 遗留未提交的分叉）时，AppendEntries 会因一致性检查失败被拒；Leader 递减对该 Follower 的 `nextIndex` 重试，直到找到双方一致的位点，然后**用自己的日志覆盖 Follower 之后的所有冲突条目**。Leader 从不修改/删除自己的日志（append-only），冲突永远是 Follower 让步。

### ★ 安全性 Safety（Raft 正确性的核心，三条约束缺一不可）

1. **选举限制（Election Restriction）——只有"日志足够新"的节点才能当选。** RequestVote 携带 Candidate 的 `lastLogIndex/lastLogTerm`；投票者若发现**自己的日志比 Candidate 更新**（先比 lastLogTerm 大者更新，term 相同则 index 长者更新），就**拒绝投票**。于是能拿到多数票的 Candidate，其日志必然"至少和多数派中任何一个一样新"——**已 committed 的条目必然已在多数派上，因此新 Leader 一定包含全部已提交条目**。这保证了 committed 数据永不因换主而丢失。
2. **Leader 只提交当前 term 的日志（不通过计数提交旧 term 条目）。** 一条来自**旧 term** 的条目，即便此刻已复制到多数派，Raft 也**不允许 Leader 仅凭"多数派"就把它判为 committed**——因为它可能被后来的更高 term Leader 覆盖（论文 Figure 8 的经典反例）。Raft 的规则：**Leader 只对"自己当前 term 内的新条目"用多数派规则提交；旧 term 的条目，靠在它们之上提交一条当前 term 的条目而被"顺带"提交。**
3. **Leader Completeness / State Machine Safety —— 状态机安全。** 综合前两条可证：一旦某条目在某 term 被 committed，它必然出现在所有更高 term 的 Leader 日志里；因此**任一节点在某 index 应用了某条命令，其他节点绝不会在同一 index 应用不同命令**——所有状态机执行完全相同的命令序列。这是 Raft 对上层的最终安全承诺。

### ★ 脑裂与多数派（网络分区下为何不出两个有效 Leader）

发生网络分区时，Raft 靠**"任何决策都需多数派"**天然免疫脑裂：

```
5 节点集群，网络分区为 [A B] 与 [C D E]
┌────────────── 分区 P1 (2 节点) ──────────────┐   ┌──── 分区 P2 (3 节点) ────┐
│  A(旧Leader)  B                              │   │  C   D   E              │
│  A 想提交日志：只能凑到 2 票 < 多数(3)        │   │  超时→选举：C 拿到 3 票  │
│  ⇒ 无法 commit 任何新日志(卡住、不推进)      │   │  ⇒ 成为新 Leader(更高term)│
│  A 也无法当选新 Leader(拿不到多数)            │   │  正常对外提供服务、可 commit│
└──────────────────────────────────────────────┘   └──────────────────────────┘
分区恢复后：A 收到 C 更高 term 的消息 → A 立即退位为 Follower，
          回滚自己未提交的脏日志，接受 C 的日志。全程无数据分歧。
```

要点：**少数派分区选不出 Leader（拿不到多数票），也无法提交任何日志**；只有**含多数节点的那一侧**能选主、能提交。因为多数派两两必然相交，**不可能同时存在两个都能拿到多数票的 Leader**，也就**不可能有两个 Leader 各自提交冲突日志**——一致性（Safety）在分区下依然不破，牺牲的是少数派侧的**可用性**（这正是 CAP 中分区时选 CP，见 [02-cap](02-cap.md)）。注意：旧 Leader 在少数派侧可能"自认为还是 Leader"，但它提交不了任何东西，一旦网络恢复即被更高 term 驱逐。

### 成员变更（Membership Change）

集群要增删节点时，**不能直接从旧配置切到新配置**——切换的瞬间新旧配置可能各自凑出多数派而选出两个 Leader。Raft 给两种方案：

- **联合共识（Joint Consensus，两阶段）**：先进入过渡配置 `C_old,new`，此阶段任何决策需**同时**得到 `C_old` 和 `C_new` 两个多数派的同意（因此不可能分裂出两个 Leader）；待 `C_old,new` 提交后再切到 `C_new`。配置变更本身也是一条日志条目，走正常复制流程，允许变更期间不停服。
- **单节点变更（single-server change）**：每次只增/删一个节点。因为一次只动一个，旧多数派与新多数派必然相交，天然不会脑裂，实现更简单，是 etcd 等实际采用的方式。

## 🔑 要点速记

- Raft 目标 = **可理解的共识**：靠**问题分解**（选主/日志复制/安全性）+ **强 Leader** 约束换来工程可实现性，正确性等价 Paxos。
- **强 Leader 单向流**：写只走 Leader，日志只从 Leader 流向 Follower；一个 term 至多一个 Leader。
- **Term = 逻辑时钟**：每选举 +1，单调递增；**见更大 term 就退位并更新**，用于识别/驱逐过期 Leader。
- **选主**：选举超时→Candidate→term+1→投自己→拉票→拿**多数票**当选；**随机化超时**防选票瓜分。
- **日志复制**：Leader append → 并行 AppendEntries → **多数派复制即 committed** → apply 状态机 → 回客户端；**心跳=空 AppendEntries**。
- **committed = 多数派持久化 = 不可撤销**；`prevLogIndex/prevLogTerm` 一致性检查支撑**日志匹配特性**。
- **Safety 三约束**：①**选举限制**（日志够新才当选，保 committed 不丢）②**只提交当前 term 条目**（Figure 8 反例）③**Leader Completeness / 状态机安全**。
- **多数派免疫脑裂**：少数派选不出 Leader、提交不了日志；多数派两两相交，绝不出现两个有效 Leader。
- **成员变更**：Joint Consensus（两阶段、双多数派）或单节点变更，防切换期脑裂。
- 落地：**etcd、Consul、TiKV、RocketMQ DLedger、CockroachDB**；对比 [06-paxos](06-paxos.md)、[08-zab](08-zab.md)。

## ❓ 高频面试题

**Q：Raft 是怎么把"共识"这个难题拆开的？为什么说它比 Paxos 好懂？**
A：Raft 把共识分解成三个可以分别攻克的子问题：**选主（Leader Election）**——没 Leader 时靠心跳超时 + term + 多数票选一个出来，用随机化超时避免选票瓜分；**日志复制（Log Replication）**——所有写走 Leader，Leader append 后并行 AppendEntries，被多数派复制即 committed 再 apply；**安全性（Safety）**——用选举限制、只提交当前 term、Leader Completeness 保证 committed 绝不丢也不分歧。比 Paxos 好懂的根因有二：一是**问题分解**，二是**用"强 Leader"这个强约束缩小了状态空间**——Paxos 人人可提议、要处理各种并发提案冲突；Raft 规定日志只从唯一 Leader 单向流出、冲突永远 Follower 让步，需要推理的分支大大减少。它的功能和 Paxos 等价，只是把复杂度用更强的约束"换"成了可理解性。

**Q：Term（任期）在 Raft 里到底起什么作用？没有它会怎样？**
A：term 是 Raft 的**逻辑时钟**，每次发起选举 +1、单调递增，一个 term 内至多一个 Leader。它有两个不可替代的作用：**①识别过期信息**——每个 RPC 都带 term，节点"见到更大 term 就更新自己并退回 Follower，见到更小 term 就拒绝"，于是被网络分区隔离过的老 Leader 一旦回归、发消息发现 term 落后，就会**自动退位**，无需额外的故障检测机制。**②保证唯一 Leader**——当选要多数票、多数派唯一，所以同一 term 不可能有两个 Leader。没有 term，系统就无法区分"谁是当前合法 Leader、谁是过期的",脑裂后老 Leader 会继续以为自己有效而破坏一致性。term 本质是 Lamport 逻辑时钟在共识里的应用（[04-time-and-clocks](04-time-and-clocks.md)）。

**Q：一条日志什么时候算"提交（committed）"？为什么 Raft 规定 Leader 不能直接提交上一个 term 的日志？**
A：一条 entry 被**多数派节点持久化**后即 committed，committed 意味着**不可撤销、最终必被所有状态机应用**——这是对客户端的承诺，回复客户端成功前必须先 committed。但 Raft 特别规定：**Leader 只能用"多数派"规则提交自己当前 term 产生的条目，不能仅凭'旧 term 的条目已复制到多数派'就判它 committed**。原因是论文 Figure 8 的反例：一条旧 term 条目即便一度复制到多数派，若尚未被"当前 term 的提交"锚定，仍可能被后来更高 term 的 Leader 用自己的日志覆盖掉——如果此时就当它 committed 并回了客户端，就会出现"已提交却被回滚"的灾难。解决办法是：旧 term 条目要靠**在它之上再提交一条当前 term 的条目**而被"顺带"提交，此后它就安全了。这是 Raft 安全性里最反直觉、最容易被忽略的一条。

**Q：网络分区（脑裂）时，Raft 为什么不会出现两个 Leader 各自提交、导致数据分裂？**
A：靠**"一切决策需多数派（Quorum）"**。分区后，只有**包含多数节点的那一侧**能选出 Leader、能把日志复制到多数派从而 commit；**少数派那一侧既选不出新 Leader（拿不到多数票），旧 Leader 也提交不了任何新日志（凑不齐多数），只能卡住**。由于任意两个多数派必然相交（鸽巢原理），**不可能同时存在两个都拿到多数票的 Leader**，也就不可能有两个 Leader 提交冲突日志。分区恢复后，少数派侧的老 Leader 收到更高 term 立即退位，回滚自己未提交的脏日志、接受新 Leader 的日志。所以分区期间 Raft 牺牲的是**少数派侧的可用性**（那部分客户端写会失败），换取**一致性永不破坏**——即 CAP 里分区时选 CP（[02-cap](02-cap.md)）。注意"两个 Leader"在**不同 term**下短暂共存是可能的（老 Leader 还没意识到自己过期），但老的那个绝对提交不了数据，因此无害。

**Q：为什么新选出的 Leader 一定不会丢失已提交的数据？**
A：靠**选举限制**。Raft 规定投票者只会把票投给"**日志至少和自己一样新**"的 Candidate（先比 lastLogTerm，term 相同再比日志长度 index）。而任何已 committed 的条目，按定义已存在于**多数派**节点上；一个 Candidate 要当选也必须拿到**多数派**的票——两个多数派必然相交，相交的那个节点持有全部已提交条目且不会投给比它旧的 Candidate。因此**能当选的 Leader，其日志必然已包含所有已提交条目**（Leader Completeness）。这样换主时 committed 数据一定在新 Leader 手里，绝不会丢——新 Leader 只会把自己的日志正向复制/覆盖给 Follower，从不需要"从别处捞回"丢失的已提交数据。

## ⚠️ 易错点 / 加分项

- ⚠️ **"多数派复制成功"≠"立刻 committed"**：如果那是**旧 term** 的条目，Leader 不能直接判 committed（Figure 8）。只有**当前 term** 的条目多数派复制才可提交，旧条目靠其上的新条目顺带提交。这是面试区分"背过 Raft"和"真读过论文"的分水岭。
- ⚠️ **别把 Raft 的 committed 等同于"已 apply 到状态机"**：committed 是"多数派持久化、承诺不撤销"，apply 是随后（甚至异步）把命令喂给状态机。回客户端前要 committed，但 apply 可略滞后。
- ⚠️ **随机化选举超时不是可有可无的优化**：没有它，多个 Follower 会几乎同时超时、同时拉票，反复选票瓜分选不出 Leader。随机化把"同时"打散，是 Raft 能稳定收敛的关键工程点。
- ⚠️ **Leader 从不删改自己的日志**：冲突永远是 Follower 被 Leader 覆盖（append-only + 单向流）。理解这点才能讲清冲突修复（递减 nextIndex 回退到一致点再覆盖）。
- ⚠️ **成员变更不能一步到位**：直接换配置会因新旧配置各自成多数派而选出两个 Leader。必须走 Joint Consensus（双多数派）或单节点变更。这是 Raft 里最易被忽略却在生产中真会踩的坑。
- ✅ **加分：讲清 Raft vs Paxos vs ZAB 的定位**。Raft、[08-zab](08-zab.md)（ZooKeeper）本质都是"强 Leader + 多数派"的工程化共识，思想同源；[06-paxos](06-paxos.md)（尤其 Multi-Paxos）更底层、更灵活但更难实现。能点出"Raft 用可理解性换来了工业界的广泛落地（etcd/TiKV/Consul）"比只背流程高一档。
- ✅ **加分：把 Raft 串回地基**。term 是逻辑时钟对共识的应用（[04-time-and-clocks](04-time-and-clocks.md)）；多数派 Quorum 是"不信任单节点、靠冗余逼近可靠"的直接体现（[01-overview-fallacies](01-overview-fallacies.md)）；分区时的 CP 取舍呼应 [02-cap](02-cap.md)。
- 🔗 下一步：ZooKeeper 的共识协议 → [08-zab](08-zab.md)；更底层的共识经典 → [06-paxos](06-paxos.md)；框架落地（注册中心/配置中心用 etcd/Consul）见 [`../spring-learning/07-spring-cloud`](../spring-learning/07-spring-cloud)；速答卡 [`../interview/01-cheatsheet/10-distributed`](../interview/01-cheatsheet/10-distributed)。
