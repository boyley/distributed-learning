# 12 · TCC（Try-Confirm-Cancel）

> TCC 是**应用层的两阶段柔性事务**：把每个业务操作拆成 `Try / Confirm / Cancel` 三个方法，用业务上的"**预留资源**"代替数据库的锁。相比 [2PC](11-2pc-3pc.md) 在 DB 层锁行、拿全局锁扛长事务，TCC 把两阶段搬到业务层——性能高、无长事务锁，代价是**每个操作要手写三个方法 + 处理三大异常**。重要度 ⭐⭐⭐。📕对标 Seata TCC / 蚂蚁金融级分布式事务实践

## 🎯 一句话核心

把"一次业务操作"拆成两阶段：**Try 先冻结/预留资源**（如冻结余额、预扣库存，但不真正生效），协调器确认所有服务 Try 都成功后统一 **Confirm 真正提交**（把冻结转成实扣）；只要有一个 Try 失败，就对已 Try 的服务统一 **Cancel 释放预留**。本质是**用业务补偿代替数据库锁**的 2PC——锁的粒度从"数据库行锁 + 长事务"降成"一条预留记录 + 各自的本地短事务"。

## 📖 核心原理

**TCC 与 2PC 是"同构"的两阶段，但锚在不同层：**

- **2PC**（[11-2pc-3pc](11-2pc-3pc.md)）：协调器操纵的是**数据库/资源管理器（RM）**。Prepare 阶段各 DB 执行 SQL 但**不提交**，持有行锁与事务，等 Commit。锁的持有时间 = 整个分布式事务时长，故有**同步阻塞、长事务锁**的硬伤。
- **TCC**：协调器操纵的是**应用服务**。三个阶段全是**各自独立提交的本地短事务**——Try 提交时就把"预留"落库并释放本地锁，不占用跨服务的长锁。一致性靠"要么都 Confirm、要么都 Cancel"的**业务补偿**保证，而非数据库回滚。

**为什么"预留"能顶替锁？** 关键在于 Try 不做终态变更，只做**可撤销的中间态**。例：扣 100 元余额，Try 不是 `balance -= 100`，而是 `frozen += 100`（可用余额 = balance - frozen 因此立刻对外体现为"钱被占住了"，但 balance 本身没动）。这样：Confirm = `balance -= 100; frozen -= 100`（真扣）；Cancel = `frozen -= 100`（解冻）。两个方向都能从 Try 的中间态出发，且各自是本地事务，无需跨库锁。

**一致性强度**：TCC 提供**最终一致性偏强的语义**——在 Try 全成功后，Confirm 阶段被协调器**不断重试直到成功**（Confirm 不允许业务失败，只允许技术性失败后重试），因此结果确定收敛到"全部提交"或"全部取消"。它比 [Saga](14-saga.md) 的隔离性更好（Try 有预留/冻结，能防住中间态被别人看到脏值），但比 2PC 的强隔离弱（Try 与 Confirm 之间，资源已被预留但未终态提交，属于业务可见的中间态）。

**协调器的角色**：需要一个**事务管理器（TM）**记录全局事务与每个分支的状态（Try/Confirm/Cancel 各处于什么阶段），并负责在第二阶段驱动 Confirm/Cancel、失败重试、记录日志。工程上常用 **[Seata](15-seata-selection.md) 的 TCC 模式**、或蚂蚁 SOFA 等框架承担。

## 🔧 关键方法 / 流程 / 架构

**正常流程（全成功）与回滚流程（Try 失败）：**

```
                     事务管理器 TM（Seata TCC 等）
                             │
        ┌──── Phase 1 Try（预留资源，各自本地短事务提交）────┐
        ▼                    ▼                              ▼
   库存服务.Try          余额服务.Try               积分服务.Try
   预扣库存(冻结)         冻结余额                    冻结积分
        │                    │                              │
        └──────────► 所有 Try 都成功？ ◄─────────────────────┘
                             │
          ┌──────────────────┴──────────────────┐
          │ 是：Phase 2 Confirm                  │ 否（任一 Try 失败/超时）：
          ▼ （真正提交，失败则重试到成功）        ▼ Phase 2 Cancel（释放预留，幂等）
   库存.Confirm 实扣冻结库存               库存.Cancel 释放预扣
   余额.Confirm 实扣冻结余额               余额.Cancel 解冻余额
   积分.Confirm 实扣冻结积分               积分.Cancel 解冻积分
          │                                      │
          ▼                                      ▼
     全局事务提交 ✅                         全局事务回滚 ↩️
```

**三个方法的契约（写 TCC 必须遵守）：**

| 方法 | 职责 | 约束 |
|---|---|---|
| **Try** | 检查 + **预留资源**（冻结/预扣），落一条冻结记录 | 只做可撤销的中间态；这里做完所有业务校验，Try 成功即视为"业务上可成功" |
| **Confirm** | 把预留**转为终态**（真扣） | **只用 Try 预留的资源**，不再校验；**必须幂等**；理论上不允许失败，失败就重试 |
| **Cancel** | **释放**预留（解冻） | **必须幂等**；必须能处理"空回滚" |

**★ 三大异常（TCC 的灵魂，几乎必考）：**

TCC 的三阶段都是独立网络调用 + 独立本地事务，加上网络会乱序/超时/重试（[01-overview-fallacies](01-overview-fallacies.md) 的"网络不可靠"），必然引出三个坑，**不处理就会资金/库存错乱**：

```
① 空回滚（Try 没执行，却收到 Cancel）
   Try 请求因网络超时根本没到达 → TM 认为分支失败 → 发起 Cancel
   → Cancel 到了，但本地根本没预留过任何资源 → 若"傻傻地解冻"会解冻不存在的东西
   ✅ 对策：Cancel 先查事务状态/冻结记录；无 Try 记录 → 空跑返回成功（记一条"已 Cancel"状态）

② 悬挂（Cancel 比 Try 先到，之后 Try 才姗姗来迟）
   网络乱序：Cancel 先到并空回滚 → 随后迟到的 Try 才到 → Try 傻傻预留资源
   → 这份预留再也没有 Confirm/Cancel 来处理 → 资源被永久冻结（悬挂）
   ✅ 对策：Try 执行前先查"该事务是否已被 Cancel/已终结"，是则直接跳过、不预留

③ 幂等（Confirm/Cancel 因超时被重试多次）
   TM 没收到 Confirm 的响应 → 重发 Confirm → 若不幂等会重复扣款
   ✅ 对策：Confirm/Cancel 用事务状态机/防重表保证同一分支只生效一次（[19-idempotency](19-idempotency.md)）
```

**工程落地：一张"事务控制表"通杀三坑。** 每个分支维护一张记录 `(xid 全局事务ID, branchId, status)` 的表，status ∈ {TRIED, CONFIRMED, CANCELLED}：
- **Try** 时插入一条 `TRIED`（同时用它做**悬挂检测**：若已存在 `CANCELLED` 记录则说明 Cancel 先到过，直接放弃 Try）。
- **Cancel** 时若查无 `TRIED` 记录 → 直接插入 `CANCELLED` 并返回成功（**空回滚** + 为②留下"已取消"标记防悬挂）；若已是 `CANCELLED` → 幂等返回。
- **Confirm/Cancel** 都先判 status，已处理过就直接返回（**幂等**）。

**代码骨架（下单：扣库存 + 扣余额，伪代码）：**

```java
// —— 库存服务 ——
@TwoPhaseBusinessAction(name="stockTcc", commitMethod="confirm", rollbackMethod="cancel")
boolean tryDeduct(BusinessActionContext ctx, Long skuId, int n) {
    if (cancelled(ctx.xid)) return true;          // ② 悬挂：已取消则不预留
    if (available(skuId) < n) return false;        // Try 里做校验，不足则失败→触发 Cancel
    freezeStock(skuId, n);                          // 预扣：frozen += n（可用=total-frozen 立刻体现）
    insertRecord(ctx.xid, TRIED);
    return true;
}
boolean confirm(BusinessActionContext ctx) {
    if (status(ctx.xid) == CONFIRMED) return true;  // ③ 幂等
    realDeduct(...);        // total -= n; frozen -= n
    mark(ctx.xid, CONFIRMED); return true;
}
boolean cancel(BusinessActionContext ctx) {
    if (status(ctx.xid) == CANCELLED) return true;  // ③ 幂等
    if (noRecord(ctx.xid)) { mark(ctx.xid, CANCELLED); return true; } // ① 空回滚 + 防悬挂标记
    releaseStock(...);      // frozen -= n（解冻）
    mark(ctx.xid, CANCELLED); return true;
}
// —— 余额服务同理：Try 冻结余额、Confirm 实扣、Cancel 解冻 ——
```

## 🔑 要点速记

- TCC = **业务层的 2PC**：`Try 预留 → Confirm 真提交 → Cancel 释放`，用"预留"替代数据库锁。
- 三阶段**各是独立提交的本地短事务**，不持有跨服务长锁 → 性能高、无 2PC 的同步阻塞。
- **Try 里做全部校验并冻结资源；Confirm 只提交不校验、不允许业务失败只重试；Cancel 释放预留。**
- **三大异常必背**：**空回滚**（Try 没来先来 Cancel）、**悬挂**（Cancel 先到 Try 后到致资源永冻）、**幂等**（Confirm/Cancel 被重试）。
- 三坑统一解法：一张 `(xid, status)` **事务控制表** + 状态判断（空回滚查无记录即空跑、悬挂靠"已 Cancel"标记、幂等靠状态机）。
- 隔离性介于 2PC 与 [Saga](14-saga.md) 之间：有预留能挡脏读，但 Try→Confirm 间存在业务可见的中间态。
- 缺点：**每个操作手写三个方法 + 处理三异常，强侵入业务、开发成本高**，只值得用在核心链路。
- 适用：**支付、账户扣款、库存扣减**等强一致 + 高并发核心场景；框架落地看 [Seata TCC](15-seata-selection.md)。

## ❓ 高频面试题

**Q：TCC 和 2PC 的本质区别？为什么说 TCC 性能更好？**
A：两者都是两阶段协议，区别在**作用层**。2PC 由协调器操纵数据库/RM，Prepare 阶段执行 SQL 但不提交、**持有行锁和事务直到全局提交**，锁的持有时间 = 整个分布式事务，故有同步阻塞和长事务锁。TCC 把两阶段搬到**应用层**：Try/Confirm/Cancel 每一步都是**各自独立提交的本地短事务**，Try 一提交就释放了本地锁，只在业务表上留一条"冻结"记录来占位。所以 TCC **不占用跨服务的长锁**，并发和吞吐远高于 2PC。代价是一致性从"数据库自动回滚"变成"业务手写补偿"，且要自己处理空回滚/悬挂/幂等。

**Q：★ TCC 的空回滚和悬挂是什么？怎么解决？（高频）**
A：都源于网络的超时、乱序与重试。**空回滚**：Try 请求超时根本没到分支服务，TM 判定分支失败转而下发 Cancel，Cancel 到时本地压根没预留过资源，此时若"照常解冻"就会操作不存在的数据。解法：Cancel 先查事务控制表，**查无 Try 记录就空跑返回成功**，并落一条"已 Cancel"状态。**悬挂**：网络乱序导致 Cancel 比 Try 先到，Cancel 空回滚后，迟到的 Try 才到并**照常预留了资源**，可这份预留再没有 Confirm/Cancel 来收尾，资源被永久冻结。解法：**Try 执行前先查该事务是否已被 Cancel/终结，是就直接放弃预留**。工程上一张 `(xid, status)` 表就能同时解决两者——空回滚时写下 `CANCELLED` 标记，正好被后来的 Try 读到从而防住悬挂。

**Q：为什么规定 Try 里做校验、Confirm 里不能失败？**
A：这是 TCC 保证收敛的关键契约。**所有业务校验（余额够不够、库存足不足）都必须在 Try 阶段完成**——Try 成功就等于向 TM 承诺"这笔业务在业务上一定能成"。到第二阶段，只要有一个分支 Try 失败就全体 Cancel；一旦所有分支 Try 都成功，TM 就进入 Confirm，而 **Confirm 只允许技术性失败（网络/宕机）并被无限重试直到成功，不允许业务失败**（不能到 Confirm 才发现"余额不够"）。因为此时资源已在 Try 预留好，Confirm 只是把冻结转实扣，逻辑上必然成立。若把校验留到 Confirm，一旦失败就进退两难——不能回滚（其他分支可能已 Confirm）、又提交不了，破坏一致性。

**Q：TCC、Saga、可靠消息（本地消息表/事务消息）怎么选？**
A：都是柔性事务，权衡不同：**TCC**——两阶段 + 预留，隔离性最好（能挡脏读）、一致性偏强，但要手写三方法、强侵入，适合**支付/库存等强一致核心链路**。**[Saga](14-saga.md)**——把长事务拆成一串本地事务，每步配一个补偿操作，**无预留、无隔离**（中间态直接可见，可能脏读），但侵入小、适合**流程长、参与方多、可接受最终一致**的业务（如订单履约、旅行预订）。**[可靠消息](13-reliable-message.md)**——靠本地消息表/事务消息把"本地操作 + 发消息"原子化，下游异步消费 + 幂等，**彻底解耦、吞吐最高，但只保证最终一致、时序上有延迟**，适合**异步、能容忍延迟**的场景（如下单后异步加积分/发通知）。一句话：**要隔离和强一致选 TCC，流程长选 Saga，能异步选可靠消息**；框架层面看 [Seata 选型](15-seata-selection.md)（AT/TCC/Saga/XA 四模式对比）。

## ⚠️ 易错点 / 加分项

- ⚠️ **Try 不能做终态操作**——直接 `balance -= 100` 就没法安全 Cancel 了。必须做**可撤销的预留**（`frozen += 100`），Confirm 才把冻结转实扣、Cancel 才解冻。这是 TCC 能补偿的前提。
- ⚠️ **别忘了空回滚和悬挂**——只写"正常三方法"是新手 TCC，生产必挂。面试只要能主动讲出这两个异常 + 用一张事务控制表解决，立刻高一档。
- ⚠️ **Confirm/Cancel 必须幂等**——TM 收不到响应会重试，不幂等会重复扣款/重复解冻（[19-idempotency](19-idempotency.md)）。幂等和空回滚要靠**同一张状态表**统一判定，别各写各的。
- ✅ **加分**：点出 TCC 隔离性介于 2PC 与 Saga 之间——**有预留能挡脏读，但 Try→Confirm 之间仍有业务可见中间态**，属于弱于串行化的隔离级别；需要时可加"业务锁"补强。
- ✅ **加分**：说清 TCC 的成本本质——**它把数据库帮你做的"锁 + 回滚"外包给了业务代码**，所以性能换来的是开发/维护复杂度，**只在核心资金/库存链路值得**，边缘业务用 Saga 或可靠消息更划算。
- 🔗 上游对比 [11-2pc-3pc](11-2pc-3pc.md)；同级方案 [13-reliable-message](13-reliable-message.md)、[14-saga](14-saga.md)；框架选型 [15-seata-selection](15-seata-selection.md)；幂等基础 [19-idempotency](19-idempotency.md)；框架落地见 [`../spring-learning/07-spring-cloud`](../spring-learning/07-spring-cloud)。
