# 分布式系统深度学习合集 🌐（原理 + 面试）

> 系统讲透**分布式系统的理论与工程**：从 CAP/一致性/共识，到复制/分区/分布式事务/服务治理/数据扩展。**框架无关、每篇自带面试题**。
> 权威对标：**《Designing Data-Intensive Applications》(Martin Kleppmann)** + **Raft / Paxos 原始论文** + **[JavaGuide 分布式面试大纲](https://javaguide.cn/distributed-system/distributed-system-interview-questions.html)**——课程按这两条权威线合成，力求不漏考点。

**配套**：框架代码见 [`../spring-learning/07-spring-cloud`](../spring-learning/07-spring-cloud)；面试速答见 [`../interview/01-cheatsheet/10-distributed`](../interview/01-cheatsheet/10-distributed)；Redis 锁/缓存见 [`../storage-learning/redis`](../storage-learning/redis)。规范见 [`_CONVENTIONS.md`](./_CONVENTIONS.md)。

---

## 一、知识点索引（推荐按编号顺序）

图例：✅ 已写 · ⬜ 待生成 | 出处：📕DDIA · 📄论文 · 🌐JavaGuide

### 一阶段 · 理论基石
| # | 知识点 | 一句话 | 出处 | 状态 |
|---|---|---|:--:|:--:|
| 01 | [分布式系统概览与八大谬误](01-overview-fallacies.md) | 什么是分布式、8 谬误、网络/时钟/进程不可靠 | 📕Ch.8 | ⬜ |
| 02 | [CAP 定理](02-cap.md) | C/A/P 三选二、CP vs AP、常见误读 | 🌐 | ⬜ |
| 03 | [BASE 与一致性模型](03-consistency-models.md) | BASE、强/弱/最终、线性/因果/顺序一致性 | 📕Ch.9 | ⬜ |
| 04 | [时间与时钟](04-time-and-clocks.md) | 物理时钟问题、Lamport 逻辑时钟、向量时钟、TrueTime/HLC | 📕Ch.8 | ⬜ |

### 二阶段 · 共识与复制
| # | 知识点 | 一句话 | 出处 | 状态 |
|---|---|---|:--:|:--:|
| 05 | [复制 Replication](05-replication.md) | 主从/多主/无主、同步异步、复制延迟三问题 | 📕Ch.5 | ⬜ |
| 06 | [Paxos 算法](06-paxos.md) | Basic Paxos 角色/两阶段、Multi-Paxos | 📄 | ⬜ |
| 07 | [Raft 算法](07-raft.md) | 选主、日志复制、安全性、成员变更 | 📄 | ⬜ |
| 08 | [ZAB 协议](08-zab.md) | ZooKeeper 崩溃恢复 + 原子广播、vs Raft | 📄 | ⬜ |
| 09 | [Gossip 协议](09-gossip.md) | 最终一致传播、反熵、适用 | 🌐 | ⬜ |
| 10 | [分区与分片 Partitioning](10-partitioning.md) | 范围/哈希分区、rebalancing、路由 | 📕Ch.6 | ⬜ |

### 三阶段 · 分布式事务
| # | 知识点 | 一句话 | 出处 | 状态 |
|---|---|---|:--:|:--:|
| 11 | [分布式事务与 2PC/3PC](11-2pc-3pc.md) | 原子提交、协调者阻塞、3PC 改进 | 📕Ch.9 | ⬜ |
| 12 | [TCC](12-tcc.md) | Try-Confirm-Cancel、空回滚/悬挂/幂等 | 🌐 | ⬜ |
| 13 | [本地消息表与事务消息](13-reliable-message.md) | 可靠消息最终一致、RocketMQ 事务消息 | 🌐 | ⬜ |
| 14 | [Saga 模式](14-saga.md) | 长事务补偿、编排 vs 协同 | 🌐 | ⬜ |
| 15 | [Seata 与事务选型](15-seata-selection.md) | AT/TCC/Saga/XA、各方案选型对比 | 🌐 | ⬜ |

### 四阶段 · 基础组件
| # | 知识点 | 一句话 | 出处 | 状态 |
|---|---|---|:--:|:--:|
| 16 | [分布式 ID](16-distributed-id.md) | UUID/号段/雪花/Redis、时钟回拨 | 🌐 | ⬜ |
| 17 | [分布式锁](17-distributed-lock.md) | Redis/Redlock/ZK/etcd 对比、看门狗、误删 | 🌐 | ⬜ |
| 18 | [一致性哈希](18-consistent-hashing.md) | 哈希环、虚拟节点、雪崩、应用 | 🌐 | ⬜ |
| 19 | [幂等性设计](19-idempotency.md) | token/唯一约束/状态机/去重表、场景 | 🌐 | ⬜ |
| 20 | [分布式选主](20-leader-election.md) | Leader Election、ZK/etcd/Raft 实现 | 🌐 | ⬜ |

### 五阶段 · 服务治理与通信
| # | 知识点 | 一句话 | 出处 | 状态 |
|---|---|---|:--:|:--:|
| 21 | [RPC 原理](21-rpc.md) | 调用流程、代理/序列化/网络/负载、HTTP vs RPC | 🌐 | ⬜ |
| 22 | [序列化](22-serialization.md) | JSON/Protobuf/Hessian/Kryo 对比选型 | 🌐 | ⬜ |
| 23 | [服务注册与发现](23-service-discovery.md) | ZK/Eureka/Nacos/Consul、CP vs AP、健康检查 | 🌐 | ⬜ |
| 24 | [负载均衡](24-load-balancing.md) | 客户端/服务端、轮询/加权/哈希/最少连接 | 🌐 | ⬜ |
| 25 | [限流](25-rate-limiting.md) | 令牌桶/漏桶/滑动窗口、单机 vs 分布式、Sentinel | 🌐 | ⬜ |
| 26 | [熔断与降级](26-circuit-breaker.md) | 熔断状态机、舱壁隔离、降级、Sentinel/Resilience4j | 🌐 | ⬜ |
| 27 | [分布式链路追踪](27-tracing.md) | traceId/spanId、Dapper 模型、SkyWalking/Zipkin | 🌐 | ⬜ |
| 28 | [API 网关](28-api-gateway.md) | 路由/鉴权/限流/聚合、Spring Cloud Gateway | 🌐 | ⬜ |

### 六阶段 · 数据与扩展
| # | 知识点 | 一句话 | 出处 | 状态 |
|---|---|---|:--:|:--:|
| 29 | [分库分表](29-sharding.md) | 垂直/水平、分片键、扩容、跨库 JOIN/事务/分页 | 🌐 | ⬜ |
| 30 | [分布式缓存与一致性](30-distributed-cache.md) | 多级缓存、缓存一致性、热点治理 | 🌐 | ⬜ |
| 31 | [ZooKeeper](31-zookeeper.md) | 数据模型、临时/顺序节点、Watcher、四大应用 | 🌐 | ⬜ |
| 32 | [最终一致性方案与数据同步](32-eventual-consistency.md) | MQ/binlog 订阅/对账/补偿 | 🌐 | ⬜ |

---

## 二、学习路线图

```mermaid
graph TD
    subgraph S1["① 理论基石"]
      A01[01 挑战/谬误] --> A02[02 CAP] --> A03[03 一致性模型] --> A04[04 时钟]
    end
    subgraph S2["② 共识与复制"]
      A04 --> A05[05 复制] --> A06[06 Paxos] --> A07[07 Raft]
      A07 --> A08[08 ZAB] --> A09[09 Gossip] --> A10[10 分区]
    end
    subgraph S3["③ 分布式事务"]
      A10 --> A11[11 2PC/3PC] --> A12[12 TCC] --> A13[13 可靠消息]
      A13 --> A14[14 Saga] --> A15[15 Seata选型]
    end
    subgraph S4["④ 基础组件"]
      A15 --> A16[16 分布式ID] --> A17[17 分布式锁] --> A18[18 一致性哈希]
      A18 --> A19[19 幂等] --> A20[20 选主]
    end
    subgraph S5["⑤ 服务治理"]
      A20 --> A21[21 RPC] --> A23[23 注册发现] --> A24[24 负载均衡]
      A24 --> A25[25 限流] --> A26[26 熔断降级] --> A27[27 链路追踪] --> A28[28 网关]
    end
    subgraph S6["⑥ 数据与扩展"]
      A28 --> A29[29 分库分表] --> A30[30 分布式缓存] --> A31[31 ZooKeeper] --> A32[32 最终一致性]
    end
```

---

## 三、面试冲刺清单（必须讲透 + 权衡）

- **CAP**：准确表述（P 是前提、C/A 二选一）、CP/AP 举例、"三选二"的常见误读。
- **一致性模型**：线性一致 vs 最终一致 vs 因果一致，别只会说"最终一致"。
- **共识**：Raft 的选主 + 日志复制 + 为什么多数派；Paxos vs Raft；ZAB vs Raft。
- **分布式事务**：2PC 的阻塞与协调者单点、TCC 三大异常（空回滚/悬挂/幂等）、可靠消息、Saga 补偿、Seata 四模式选型。
- **分布式 ID / 锁 / 幂等**：工程落地题，重点是**异常场景与兜底**（时钟回拨、锁误删、看门狗、重复请求）。
- **一致性哈希**：为什么、虚拟节点解决什么、数据倾斜。
- **注册发现**：ZK(CP) vs Eureka/Nacos(AP) 的取舍。

---

## 四、进度总表

**共 32 篇** · 已完成 **1** · 待生成 **31**（按需生成，告诉我编号或"继续下一批"）。

> 每篇：一句话核心 → 核心原理 → 关键方法/图 → 要点速记 → **高频面试题** → 易错加分。权威出处见各篇顶部。
