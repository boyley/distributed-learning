# 27 · 分布式链路追踪（Distributed Tracing）

> 一次请求在微服务里跨了十几个服务，慢了/错了却不知道卡在哪一环——链路追踪用一个 **traceId** 把整条调用链串起来，用 **span** 记录每一段的耗时与父子关系，让"一次请求走过哪些服务、各花多久"可视化。理论鼻祖是 Google 的 **Dapper** 论文。重要度 ⭐⭐。📄Google Dapper (2010) / W3C Trace Context

## 🎯 一句话核心

单体应用一个方法栈就能定位问题；微服务里一次请求横跨 A→B→C→D 多个进程、多台机器，传统日志各自记各自的，**串不起来**。链路追踪的本质是：给每次请求生成一个**全局唯一 traceId**，随调用在服务间**透传（Context Propagation）**，每一段调用记一个 **span**（带 spanId、parentSpanId、起止时间），最终按父子关系拼成一棵**调用树**——于是"请求经过谁、谁调谁、每段多久、错在哪"一目了然。

## 📖 核心原理

**要解决什么问题。** 微服务化后，一个用户请求可能扇出到网关、订单、库存、支付、风控等一连串服务（还常常并发扇出）。当它变慢或报错，单看某个服务的日志只能看到"我这段耗时 200ms"，却看不到**上下游全貌**：到底是我慢，还是我等下游等得慢？错误从哪一环冒出来？没有一条把所有服务串起来的线，排障基本靠猜和捞日志对时间。链路追踪就是补上这条线。

**★ Dapper 的核心模型（重点，务必记牢）。** Google Dapper 论文奠定了业界几乎所有实现的模型，两个核心概念：

| 概念 | 含义 | 关键字段 |
|---|---|---|
| **Trace** | 一次完整请求的**全链路**，端到端一整条 | 一个 `traceId` 贯穿始终 |
| **Span** | 链路中的**一个工作单元 / 一次调用**（如一次 RPC、一次 DB 查询） | `spanId`、`parentSpanId`、开始/结束时间戳、服务名、tag、log |

- **`traceId`：全局唯一，贯穿整条链**——同一次请求经过的所有服务、所有 span 都带同一个 traceId。凭它就能把散落在几十台机器上的日志聚成一条链。
- **`spanId` + `parentSpanId`：构成调用树**——每个 span 有自己的 spanId，并记录"我的父 span 是谁"。根 span（入口，如网关）没有父；子 span 的 parentSpanId 指向调用它的那个 span。靠这层父子指针，扁平的 span 列表能还原成一棵**调用树**，表达"谁调用了谁、谁是谁的下游"。
- **时间戳**：每个 span 记开始/结束时间，相减就是这段耗时；把所有 span 按时间轴画出来就是**火焰图 / 甘特图**，一眼看出瓶颈在哪段。

**★ 上下文传播（Context Propagation）——链路能串起来的关键。** span 分散在不同进程里，靠什么串成同一个 trace？靠调用时把追踪上下文（traceId、当前 spanId 等）**随请求透传**给下游。跨进程时塞进传输载体的元数据里：

- **HTTP**：放进请求头。业界两大标准头格式——**B3**（Zipkin 系，`X-B3-TraceId` / `X-B3-SpanId` / `X-B3-ParentSpanId` / `X-B3-Sampled`）和 **W3C Trace Context**（`traceparent` / `tracestate`，现代事实标准）。
- **RPC / MQ**：塞进 RPC 的 attachment / MQ 消息头。
- 下游收到后，**取出 traceId 继续用、以收到的 spanId 作为自己的 parentSpanId**，生成新 span——链路就一环扣一环连上了（RPC 见 [21-rpc](21-rpc.md)）。

> 传播丢了，链路就断了。跨线程池、跨异步、跨消息队列时上下文最容易丢，是埋点框架要重点处理的地方（通常靠 ThreadLocal + 装饰器传递）。

**采样（Sampling）——为什么不能全量。** 每个请求都埋点、上报、存储，对被追踪系统的 CPU/网络和后端存储都是可观开销（Dapper 论文明确指出全量采集不现实）。所以按比例**采样**：

- **头部采样（head-based）**：在入口就按固定比例（如 1%）决定这条 trace 采不采，采样决定随上下文透传，全链路一致。简单、开销可控，但**可能漏掉恰好没被采样的慢/错请求**。
- **尾部采样（tail-based）**：先收集，等这条 trace 结束后再决定——可以"只保留出错的、慢的"。更聪明但要缓存全部 span、成本更高。
- 常见折中：低比例随机采样 + 对错误/慢请求强制采样。

## 🔧 关键方法 / 流程 / 架构

**一次请求的调用树（traceId 贯穿，spanId/parentSpanId 组树）：**

```
一次下单请求  traceId = abc123（全链路唯一，所有 span 共享）

Span A  spanId=1  parent=null   [Gateway 网关]          ├──────────── 210ms ────────────┤
  └─ Span B  spanId=2  parent=1  [OrderService 订单]      ├────────── 180ms ──────────┤
       ├─ Span C  spanId=3  parent=2  [InventoryService]      ├─ 40ms ─┤       （串行）
       └─ Span D  spanId=4  parent=2  [PaymentService]                 ├──── 120ms ────┤ ★慢
              └─ Span E  spanId=5  parent=4  [DB 扣款]                      ├─ 100ms ─┤ ★根因

时间轴 ──────────────────────────────────────────────────────────────────►
读法：网关 210ms 里 180ms 花在订单服务；订单里支付 120ms 是大头；
      支付里 DB 扣款 100ms 是真正瓶颈 → 一眼定位到 Span E。
```

- **父子关系**：parentSpanId 把扁平 span 列表还原成树（A→B→{C, D→E}）。
- **耗时归因**：某段"自身耗时" = span 总耗时 − 子 span 耗时，据此区分"我自己慢"还是"等下游慢"。

**追踪系统的数据流：**

```
业务服务(埋点/Agent) ──产生 span──► 异步上报(Collector) ──► 存储(ES/HBase等) ──► UI 查询/可视化
        ▲ traceId 随请求头透传给下游        ▲ 采样后只传一部分
```

**埋点方式对比：**

| 方式 | 做法 | 优缺点 |
|---|---|---|
| **手动埋点（Manual / SDK）** | 代码里显式创建 span、打 tag | 灵活、可埋业务语义；但**侵入代码**、易漏埋 |
| **字节码增强 / Agent（无侵入）** | 启动挂 `-javaagent`，运行时织入已知框架（HTTP/RPC/DB/MQ）的埋点 | **零代码改动**、覆盖全；代表 **SkyWalking**。但只能覆盖框架已支持的组件 |

**主流实现：**

| 实现 | 特点 |
|---|---|
| **Google Dapper** | 论文鼻祖，定义 Trace/Span 模型，后世都从它来 |
| **SkyWalking** | 国产主流（Apache），**字节码增强 Agent 无侵入**，含拓扑/指标/告警，一站式 APM |
| **Zipkin** | Twitter 开源，最早的 Dapper 开源实现，B3 头格式来源 |
| **Jaeger** | Uber 开源（CNCF），云原生生态常用 |
| **OpenTelemetry (OTel)** | **CNCF 标准**，统一 Tracing/Metrics/Logs 的 API/SDK/协议(OTLP)，正在收敛成事实标准；替代已停更的 OpenTracing/OpenCensus |

**四大能力（追踪系统对外提供的价值）：**

1. **链路拓扑**：聚合所有 trace 自动画出服务依赖调用图。
2. **耗时分析**：火焰图定位"慢在哪一段"，做性能优化。
3. **故障定位**：按 traceId 直达出错 span，看到异常堆栈与上下文。
4. **依赖分析**：谁依赖谁、强弱依赖、循环依赖，为容量/降级/拆分决策提供依据。

## 🔑 要点速记

- 解决痛点：微服务一次请求跨多服务，慢了/错了不知卡在哪——**用一条链串起全链路**。
- **Dapper 模型**：`Trace` = 一次请求全链路（一个 traceId 贯穿）；`Span` = 一次调用单元（spanId + parentSpanId + 起止时间）。
- **traceId 全局唯一贯穿整条链；spanId + parentSpanId 构成调用树**（这是最核心的一句）。
- **上下文传播**：traceId/spanId 随请求透传，HTTP 用 **B3** 或 **W3C `traceparent`** 头；断了链路就断。
- **采样**：全量开销大 → 按比例采样（头部/尾部），错误与慢请求可强制留存。
- **埋点**：手动 SDK（灵活但侵入） vs **Agent 字节码增强（无侵入，SkyWalking 代表）**。
- 主流：Dapper（鼻祖）、SkyWalking（国产/无侵入）、Zipkin、Jaeger、**OpenTelemetry（标准）**。
- **可观测性三大支柱**：**Logging（日志）+ Metrics（指标）+ Tracing（追踪）**——三者互补，追踪解决"跨服务串联与耗时归因"。

## ❓ 高频面试题

**Q：分布式链路追踪要解决什么问题？核心原理是什么？**
A：解决微服务下"一次请求跨多个服务，出错/变慢却定位不到是哪一环"的问题。核心原理来自 Google Dapper：给每次请求生成一个**全局唯一 traceId** 并随调用在服务间透传，每一段调用记录一个 **span**（含 spanId、parentSpanId、起止时间）。traceId 把散落各机器的记录聚成一条链，spanId/parentSpanId 的父子指针把 span 拼成**调用树**，起止时间给出每段耗时。于是能可视化"请求经过哪些服务、调用关系、各段耗时、错在哪"。

**Q：traceId 和 spanId 有什么区别？链路是怎么串起来的？**
A：**traceId 是整条链的全局唯一标识，一次请求经过的所有服务、所有 span 都用同一个**，靠它把日志聚成一条链；**spanId 标识链中的单个调用单元，parentSpanId 指向调用者**，靠父子关系还原成调用树。串起来靠**上下文传播**：调用下游时把 traceId、当前 spanId 放进 HTTP 头（B3 或 W3C `traceparent`）或 RPC attachment，下游取出后沿用 traceId、以收到的 spanId 作为自己的 parentSpanId 生成新 span，一环扣一环。跨线程/异步/MQ 时上下文最易丢，需要框架专门传递（ThreadLocal + 装饰器）。

**Q：全量埋点开销大，采样怎么做？会不会漏掉出问题的请求？**
A：Dapper 明确指出全量采集对系统和存储都不可承受，所以按比例采样。**头部采样**在入口按固定比例决定采不采、决定随上下文透传保证全链路一致，简单低开销，但确实**可能漏掉恰好没被采到的慢/错请求**；**尾部采样**等 trace 结束再决定，可"只留出错/超慢的"，更精准但要缓存全部 span、成本高。工程折中：低比例随机采样 + 对错误和超慢请求强制采样，兼顾开销与不漏关键问题。

**Q：手动埋点和 Agent 字节码增强有什么区别？SkyWalking 为什么流行？**
A：**手动埋点**在代码里显式建 span、打业务 tag，灵活、能表达业务语义，但**侵入代码、容易漏埋、升级维护累**；**字节码增强 Agent** 通过 `-javaagent` 在运行时对已知框架（HTTP/RPC/DB/MQ）自动织入埋点，**零代码改动、覆盖面全**，代价是只能覆盖已适配的组件。SkyWalking 正是走 Agent 无侵入路线的国产 APM，一站式提供追踪 + 拓扑 + 指标 + 告警，接入几乎不用改业务代码，所以在国内广泛使用。

**Q：可观测性三大支柱是什么？Tracing 和日志、Metrics 各解决什么？**
A：**Logging（日志）、Metrics（指标）、Tracing（追踪）**。日志记录离散事件的详细上下文（排查细节），但跨服务天然割裂；Metrics 是聚合的时序数值（QPS、延迟、错误率），适合看趋势和告警，但只有"面"没有"单次请求的因果"；**Tracing 补的正是"单次请求跨服务的串联与逐段耗时归因"**。三者互补：Metrics 发现异常 → Tracing 定位是哪条链/哪一环 → Logging 看那一环的具体上下文。成熟做法是三者用 traceId 打通（日志里带 traceId，指标异常能跳到对应 trace）。

## ⚠️ 易错点 / 加分项

- ⚠️ **把 traceId 和 spanId 搞混**：traceId 是"整条链一个、全局唯一"，spanId 是"每次调用一个"；串链靠 traceId，建树靠 spanId+parentSpanId，别说反。
- ⚠️ **以为链路自动就通**：上下文必须显式传播，尤其**跨线程池、异步回调、MQ**时 ThreadLocal 会丢，导致 trace 断成两截——这是埋点框架和自研埋点最常见的坑。
- ⚠️ **误以为要全量采集**：全量开销不可承受，生产一定采样；但要保证"错误/慢请求"尽量被留下，否则最该看的 trace 反而没采到。
- ✅ **加分**：说清 **OpenTelemetry 是标准（API/SDK/OTLP 协议）而 SkyWalking/Jaeger/Zipkin 是实现**，OTel 正把 Tracing/Metrics/Logs 收敛统一、替代已停更的 OpenTracing/OpenCensus——体现你跟进了可观测性生态演进。
- ✅ **加分**：把追踪接回地基——traceId 需要一个**全局唯一 ID**（[16-distributed-id](16-distributed-id.md)）；链路依赖**上下文随 RPC 透传**（[21-rpc](21-rpc.md)）；而"收不到响应无法判断对方状态"的困境（[01-overview-fallacies](01-overview-fallacies.md)）正是要靠追踪+日志才能事后还原真相。
- 🔗 框架落地（Spring Cloud Sleuth / Micrometer Tracing / SkyWalking 接入）见 [`../spring-learning/07-spring-cloud`](../spring-learning/07-spring-cloud)；面试速答见 [`../interview/01-cheatsheet/10-distributed`](../interview/01-cheatsheet/10-distributed)。
