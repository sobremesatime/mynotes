# Prometheus 监控系统

> 本文从「为什么需要监控」出发，层层递进讲解 Prometheus 的定位、数据模型、采集机制与告警体系，并用伪 Go 代码演示如何从"人肉运维"平滑接入体系化监控。

## 一、Prometheus 概述

### 1.1 什么是 Prometheus

- Prometheus 是一个**开源的系统与业务监控、告警工具包**，由 SoundCloud 团队开发，使用 **Go 语言**编写，是 **CNCF 毕业项目**（与 Kubernetes 同批，也是 K8s 监控的事实标准）。
- 它的核心是**拉取模型（Pull）**：由 Prometheus Server 主动、周期性地去被监控目标上"抓取"指标，而不是等着目标上报。
- 使用**多维数据模型**：所有数据都是一条条带标签（label）的**时间序列**，指标名 + 标签唯一标识一条序列。
- 自带**时序数据库（TSDB）**：抓取到的样本直接写进本地 TSDB，无需依赖外部存储即可查询、绘图。
- 配套 **PromQL** 查询语言、**Alertmanager** 告警组件、**Grafana** 可视化，构成一套完整的监控闭环。

### 1.2 定位：它和日志系统 / 传统监控有什么不同

监控领域常被混淆的三类系统是**指标（Metrics）**、**日志（Logging）**、**链路追踪（Tracing）**。Prometheus 属于第一类，且与传统的 Zabbix 思路完全不同：

| 维度 | Prometheus | Zabbix | ELK（日志） |
| --- | --- | --- | --- |
| 数据形态 | 多维时序指标（metric） | 数值指标 + 阈值 | 全文日志 |
| 采集方式 | **Pull 主动拉取** | Agent 主动上报（Push） | 采集器推送日志 |
| 数据模型 | metric + label 多维 | 主机 / 监控项 | 非结构化文档 |
| 查询语言 | PromQL（强大灵活） | 内置简单函数 | Lucene / DSL |
| 适合回答 | "**过去 5 分钟 QPS 是多少**" | "**这台机器 CPU 超了吗**" | "**这次报错为什么发生**" |
| 存储 | 自带 TSDB（本地） | 数据库 | 倒排索引 |

> **关键认知**：指标、日志、链路三者是**互补**而非替代关系。Prometheus 擅长"**可量化的趋势与告警**"，日志擅长"**事后定位到具体一行**"。生产上通常是「**Prometheus 看趋势与告警，Grafana 看板，ELK 查日志**」的组合。

### 1.3 应用场景

- **服务指标监控**：QPS、响应延迟、错误率、并发数等业务与系统指标。
- **Kubernetes 监控**：抓取 kubelet、cAdvisor、kube-state-metrics，是云原生监控标准方案。
- **主机 / 中间件监控**：配合 node_exporter、mysqld_exporter、redis_exporter 等。
- **告警**：按规则判定异常，经 Alertmanager 分组、抑制后推送通知。
- **容量与趋势分析**：长期观察指标走势，做容量规划与性能回归。

## 二、为什么需要监控系统（演进主线）

### 2.1 最初的做法：出问题再登录服务器人肉排查

最早只有一个服务、一台机器，出问题时运维 ssh 上去看日志、`top` 一下 CPU，基本够用。代码里只有业务逻辑，**没有任何监控埋点**。

```go
// 最初：一个只有业务逻辑的 HTTP 服务，没有任何监控埋点
package main

import "net/http"

func main() {
    http.HandleFunc("/order", func(w http.ResponseWriter, r *http.Request) {
        // 只有业务逻辑：创建订单
        createOrder(r)
        w.Write([]byte("ok"))
    })
    http.ListenAndServe(":8080", nil)
}

// 服务到底健康不健康？QPS 多高？延迟多大？—— 全靠出事后 ssh 上机器看
func createOrder(r *http.Request) {
    // ...省略业务实现
}
```

### 2.2 问题出现：服务变多后，人肉排查失效

服务拆成微服务、实例扩到几十上百个之后，问题接踵而来：

- 出问题时要一台台登录，**排查成本随实例数线性暴涨**；
- 只能靠 `log.Printf` 打印**事后的一行日志**，回答不了"**过去 5 分钟 QPS 是多少**""**P99 延迟有没有劣化**"这类**时间维度**的问题；
- 指标散落在 N 台机器上，**没有一个全局视角**，无法聚合、无法对比趋势。

```go
// 变多之后：只能靠日志打印，无法回答"过去 5 分钟 QPS 是多少"
func (h *Handler) Order(w http.ResponseWriter, r *http.Request) {
    start := time.Now()
    if err := doCreateOrder(r); err != nil {
        log.Printf("create order failed: %v", err) // 事后的一行日志
        http.Error(w, "fail", 500)
        return
    }
    log.Printf("create order ok, cost=%v", time.Since(start)) // 只能零散地看到单条耗时
    // ❌ 问题：这些日志无法回答 "近 5 分钟 QPS"、"P99 延迟"、"错误率"
    // ❌ 想把所有实例的 QPS 加起来？只能 grep 几十台机器的日志再手工数
}
```

### 2.3 核心问题：我们需要的是"可量化的时间序列数据"，而不是"事后的一行日志"

日志是**离散事件**：它记录了"某一刻发生了什么"，便于事后定位，却难以表达"**指标随时间的变化**"。

而运维真正关心的是**可量化、可聚合、可按时间查询**的数据：

- **可量化**：QPS=1200、错误率=0.3%、P99=85ms —— 是**数值**，能比较大小、能画曲线；
- **可聚合**：把 100 个实例的 QPS 加起来 = 集群总 QPS，把错误数按接口分组；
- **可回溯**：任意时间点上这些数值是多少，形成一条**时间序列（time series）**。

一句话：**日志回答"发生了什么"，时间序列回答"现在和过去好不好、趋势如何"。** 这是两种本质不同的数据，需要两套系统。

### 2.4 解决思路：把指标持续采集下来、存入时序库、按时间查询与告警

既然要的是时间序列，思路就很自然了，分三步：

1. **持续采集**：让每个服务**定期暴露**自己的当前指标，由一个统一组件**周期性地把它们拉下来**（而不是出事了才去翻日志）；
2. **存入时序库**：把「指标 + 时间戳 + 数值」按时间顺序持久化，形成可长期回溯的时间序列；
3. **按时间查询与告警**：用查询语言对时间序列做聚合/计算（如"5 分钟内平均 QPS"），并基于规则**自动判定异常、触发告警**。

这就是 Prometheus 的核心工作方式。对照下图，可以看到"人肉运维"到"体系化监控"的切换：

![](prometheus.assets/01-evolution-human-to-monitoring.svg)

## 三、传统监控方式的痛点

把上一章的问题展开，靠"日志 + 人工排查"和"散装脚本"的监控方式有四类硬伤：

1. **无历史趋势**：只有当前或事后的一行日志，没有连续的指标曲线，无法回答"**什么时候开始变慢的**"。
2. **无法量化**：只能描述"好像有点慢"，拿不出 QPS / 延迟 / 错误率的具体数值，无法比较、无法定 SLA。
3. **被动响应**：只有等服务挂了、用户投诉了才知道，**缺少主动的阈值判定与告警**。
4. **无法聚合**：指标分散在 N 台机器上，想把全局 QPS 加总、按接口分组，只能人工汇总，效率极低。

![](prometheus.assets/02-traditional-monitoring-pain.svg)

> 这四点正是 Prometheus 要解决的问题：**用持续抓取解决"无趋势"，用多维时序解决"无法量化/难以聚合"，用告警规则解决"被动响应"。**

## 四、Prometheus 整体架构

从整体看，Prometheus 是"**一个 Server 主动抓取 + 若干组件协同**"的结构，五类角色分工明确：

- **Prometheus Server**：核心组件，负责三件事 —— **抓取（Retrieval）**、**存储（TSDB）**、**查询（PromQL）**。
- **被监控目标 + Exporter**：目标本身暴露 `/metrics` 端点；如果目标原生不支持（如 Linux 主机、MySQL），就用 **Exporter** 把它的指标翻译成 Prometheus 格式。
- **Pushgateway**：为**短生命周期任务**（如定时批处理）提供中转，让它们先推送、再由 Server 拉取。
- **Alertmanager**：接收 Server 发出的告警，负责**分组、抑制、静默**并路由到不同通知渠道。
- **Grafana**：连接 Prometheus 作为数据源，绘制可视化看板（本身不属于 Prometheus 核心，但标配）。

![](prometheus.assets/03-prometheus-architecture.svg)

> 一句话记住数据流：**Prometheus Server 周期性地 Pull 各个 Target 的 `/metrics` → 写入 TSDB → 由 PromQL 查询、由 Grafana 展示、由告警规则判定后交给 Alertmanager。**

## 五、核心概念与术语

### 5.1 metric（指标名）与 label（标签）

- **metric（指标名）**：描述"测的是什么"，如 `http_requests_total`、`node_cpu_seconds_total`。
- **label（标签）**：指标的**维度**，是键值对，如 `{method="GET", status="200", instance="10.0.0.1:8080"}`。
- **指标名 + 一组标签**唯一确定一条**时间序列（time series）**。标签把"一个大指标"拆成多个维度组合，这正是"多维数据模型"的由来。

### 5.2 sample（样本）：timestamp + value

一条时间序列上的每个数据点叫一个 **sample（样本）**，它是：

```text
sample = (timestamp, value)
```

即"**某个时刻的某个数值**"。例如 `http_requests_total{method="GET"} 1027 @ 2026-10-15T10:00:00Z`。

### 5.3 job 与 instance

- **instance（实例）**：一个可被抓取的目标端点，如 `10.0.0.1:8080`。
- **job（任务）**：一组**同类 instance** 的集合（同一类采集任务），如 `job="api-server"` 下挂着 10 个实例。
- 场景：想只看某个服务 `job="api-server"` 的所有实例，就按 job 聚合；想看单个实例，就按 instance 过滤。

### 5.4 exporter（导出器）

目标自己不吐指标时，用一个**独立的采集程序**去读取它、并把指标转成 Prometheus 文本格式暴露出来：

- 主机指标 → `node_exporter`
- MySQL → `mysqld_exporter`
- Redis → `redis_exporter`
- Nginx → `nginx_exporter`

### 5.5 TSDB 时序数据库 与 保留期

- Prometheus 自带 **TSDB**，数据按**时间分块（block）**存储，默认本地磁盘，开箱即用。
- **保留期（retention）**：`--storage.tsdb.retention.time`（默认 **15 天**），过期数据自动删除。
- 它是**为近期查询与告警而生**的，不是长期存储方案（长期需接 Thanos / VictoriaMetrics / 远程写）。

### 5.6 拉取模型（Pull）vs 推送模型（Push）

| 维度 | Pull（拉取，Prometheus 默认） | Push（推送，如 Zabbix / StatsD） |
| --- | --- | --- |
| 谁主动 | **Server 主动去目标拉** | 目标主动上报 |
| 目标是否存活 | 拉不到 = 目标挂了，**天然可判定存活** | 不上报 ≠ 挂了，需额外机制 |
| 配置中心 | 集中在 Server 侧，**易于统一管理** | 分散在各上报方 |
| 短生命周期任务 | 不友好（没等拉就退出了） | 友好 |
| 典型做法 | 长驻服务用 Pull，一次性任务用 **Pushgateway** 兜底 | —— |

## 六、数据模型与四种指标类型

### 6.1 一条时间序列长什么样

Prometheus 的一切数据都是"**指标名 + 标签集 → 若干 (时间戳, 数值) 样本**"。展开成文本（`/metrics` 端点的格式）就是：

```text
http_requests_total{method="GET", status="200", instance="10.0.0.1:8080"} 1027 1697356800
#  指标名          label（维度，键值对）                                       value timestamp(秒)
```

- **指标名**：测什么（HTTP 请求总数）；
- **标签**：细分维度（方法、状态码、实例）；
- **value + timestamp**：每个点就是一个样本。

同一条时间序列会随时间不断追加新样本：`@10:00 → 1027`、`@10:01 → 1105`、`@10:02 → 1193`…… 这串点构成"时间序列"，也正是画曲线和算速率的基础。

![](prometheus.assets/04-data-model.svg)

### 6.2 四种指标类型

Prometheus 提供四种指标类型，**选错类型会导致 PromQL 用不了**（尤其是 `rate()` 只能用于 Counter）：

| 类型 | 含义 | 是否单调递增 | 典型用途 | 常用函数 |
| --- | --- | --- | --- | --- |
| **Counter** | 只增不减的累计值 | ✅ 只增 | 请求总数、错误总数、已发送字节 | `rate()` / `increase()` |
| **Gauge** | 可增可减的瞬时值 | ❌ 可上下 | 当前内存占用、在线人数、温度 | 直接看 / `delta()` |
| **Histogram** | 分桶统计分布 | ✅ 各桶累计 | 请求延迟分布、响应大小分桶 | `histogram_quantile()` |
| **Summary** | 客户端算好分位数 | ✅ 整体累计 | 延迟分位数（客户端计算） | 直接看 `{quantile="0.99"}` |

四种类型各给一个伪 Go 示例：

```go
// Counter：请求总数，只会累加 —— 用 rate() 求速率
httpReqs := prometheus.NewCounterVec(
    prometheus.CounterOpts{Name: "http_requests_total", Help: "HTTP 请求总数"},
    []string{"method", "status"},
)
httpReqs.WithLabelValues("GET", "200").Inc() // 每次请求 +1，只增不减

// Gauge：当前在线人数，可增可减 —— 直接读值
online := prometheus.NewGauge(prometheus.GaugeOpts{Name: "online_users", Help: "当前在线人数"})
online.Inc()  // 用户进入 +1
online.Dec()  // 用户离开 -1

// Histogram：请求延迟分布，按桶累计 —— 用 histogram_quantile() 求 P99
latency := prometheus.NewHistogram(prometheus.HistogramOpts{
    Name:    "http_request_duration_seconds",
    Help:    "请求耗时分布",
    Buckets: []float64{0.01, 0.05, 0.1, 0.5, 1, 5}, // 分桶要贴合业务量级
})
latency.Observe(0.037) // 观测到一次 37ms 的请求，落入对应桶

// Summary：分位数在客户端算好（服务端只读，代价是分位数不可再聚合）
latencySummary := prometheus.NewSummary(prometheus.SummaryOpts{
    Name:       "rpc_duration_seconds",
    Objectives: map[float64]float64{0.5: 0.05, 0.9: 0.01, 0.99: 0.001},
})
latencySummary.Observe(0.037)
```

![](prometheus.assets/05-metric-types.svg)

> **选型提示**：要算速率/增长率 → Counter；要看当前值 → Gauge；要算 P99 且需要跨实例聚合 → **Histogram**（Summary 的分位数不可再聚合，是常见误区）。

## 七、采集机制：Pull + 服务发现

### 7.1 抓取周期与 targets

- Prometheus 按 `scrape_interval`（默认 **15s**）周期性地去每个 **target** 的 `/metrics` 端点抓取一次，得到当前所有样本。
- `scrape_timeout`（默认 10s）单次抓取超时时间，超过则记为一次抓取失败（这本身也是可用性信号）。

### 7.2 服务发现（Service Discovery）

问题是：**在动态环境中 targets 的地址是变化的**（K8s Pod 随时增删、扩容换 IP），不可能手工维护一份 IP 列表。于是引入**服务发现**：

- **静态文件 SD（file_sd）**：把 targets 写在 JSON/YAML 文件里，Prometheus 监听文件变化 —— 简单、适合传统部署；
- **Kubernetes SD（kubernetes_sd）**：直接问 K8s API "当前哪些 Pod/Service/Endpoints"，实例自动上下线 —— 云原生标准做法；
- 其他：Consul SD、DNS SD、EC2 SD 等。

### 7.3 relabel（重打标签）

从服务发现拿到的原始标签（如 K8s 的 `__meta_kubernetes_pod_name`）往往不适合直接使用，需要在抓取前后用 **relabel_configs** 做过滤与改写：

- **keep/drop**：只保留满足条件的 target（如只抓 `app=api` 的 Pod）；
- **改写标签**：把 K8s 元数据映射成易读的业务标签（如把 `__meta_kubernetes_pod_label_app` → `app`）；
- **替换抓取地址**：用 `__address__` 控制真正去拉取的地址与端口。

![](prometheus.assets/06-pull-service-discovery.svg)

## 八、PromQL 查询入门

PromQL 是 Prometheus 的查询语言，围绕"**时间序列 + 时间函数 + 聚合**"展开。常用操作：

```promql
# 1) rate：把 Counter 转成"每秒速率"（必须用于 Counter，且窗口 ≥ 2 个采样点）
rate(http_requests_total[5m])                 # 近 5 分钟平均每秒请求数 = QPS

# 2) sum by：按维度聚合（把多实例/多状态码加总）
sum by (method) (rate(http_requests_total[5m]))   # 按请求方法汇总 QPS

# 3) increase：一个时间窗口内的增量（不是速率，是总量）
increase(http_requests_total[1h])             # 近 1 小时新增了多少请求

# 4) topk：取最大的前 N 条（找热点）
topk(3, rate(http_requests_total[5m]))        # QPS 最高的 3 个序列

# 5) histogram_quantile：由 Histogram 桶估算分位数（P99 延迟）
histogram_quantile(0.99,
  sum by (le) (rate(http_request_duration_seconds_bucket[5m])))
```

**为什么 `rate()` 必须配合 Counter 使用？**

- Counter 是**只增的累计值**（如总请求数是 1027、1105、1193……），它永远变大，**绝对值没有意义**——你不会想看"总请求数"，你想看的是"**每秒多少请求**"。
- `rate()` 做的正是：**用窗口内最后一个值减去第一个值，再除以时间**，把"累计值"变成"**每秒速率**"。
- 因此它只能套在**单调递增**的 Counter 上；如果套在可增可减的 Gauge 上，结果会毫无意义（甚至为负）。

> 顺带一提：`rate()` 的窗口至少要有 **2 个采样点**（`≥ 2 × scrape_interval`）才计算得出，窗口过小会出现尖刺或空值。

## 九、告警：Alertmanager

告警是一条链路，分四段：

1. **规则判定**：Prometheus Server 按 `alerting rules` 周期评估 PromQL 表达式，条件满足（如 `rate(errors[5m]) > 1`）就产生一条告警。
2. **pending → firing**：新告警先进入 **pending**（等待 `for` 指定的持续时间），持续满足才升级为 **firing**（真正触发），避免瞬时抖动误报。
3. **推送 Alertmanager**：firing 的告警被推给 Alertmanager（它才是"通知大脑"）。
4. **分组 / 抑制 / 静默 → 通知**：Alertmanager 处理后再发给各通知渠道：
   - **分组（grouping）**：把同一类告警（如同一服务的几百条）合并成一条通知；
   - **抑制（inhibition）**：高级别告警出现时，抑制低级别重复告警（如"机器宕机"抑制"其上所有服务告警"）；
   - **静默（silence）**：在指定时间段内主动屏蔽某类告警（如发版窗口、维护期）。

![](prometheus.assets/07-alerting-flow.svg)

> **注意**：Prometheus 只负责"**判定并发出**"告警，真正的**去重、分组、路由、通知**由 Alertmanager 负责，两者职责分离。

## 十、深入实战（Go 伪代码 + 配置）

### 10.1 给业务埋点：用 prometheus/client_golang

```go
import (
    "github.com/prometheus/client_golang/prometheus"
    "github.com/prometheus/client_golang/prometheus/promhttp"
)

var (
    // Counter：请求总数，按方法与状态码打标签
    httpReqs = prometheus.NewCounterVec(
        prometheus.CounterOpts{
            Name: "http_requests_total",
            Help: "HTTP 请求总数",
        },
        []string{"method", "status"},
    )
    // Histogram：请求延迟分布，用于算 P99
    httpLatency = prometheus.NewHistogramVec(
        prometheus.HistogramOpts{
            Name:    "http_request_duration_seconds",
            Help:    "HTTP 请求耗时分布",
            Buckets: []float64{0.005, 0.01, 0.05, 0.1, 0.5, 1, 5},
        },
        []string{"method"},
    )
)

func init() {
    // 注册到默认注册表，之后 /metrics 才能暴露出来
    prometheus.MustRegister(httpReqs, httpLatency)
}
```

### 10.2 暴露 /metrics 端点

```go
func main() {
    mux := http.NewServeMux()

    // 业务路由
    mux.HandleFunc("/order", func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        status := "200"
        if err := doCreateOrder(r); err != nil {
            status = "500"
        }
        // 埋点：结束后一次性记录「计入次数」+「耗时」
        httpReqs.WithLabelValues(r.Method, status).Inc()
        httpLatency.WithLabelValues(r.Method).Observe(time.Since(start).Seconds())
        w.Write([]byte("ok"))
    })

    // 关键：把 /metrics 端点交给 promhttp，Prometheus 就来这里抓取
    mux.Handle("/metrics", promhttp.Handler())

    http.ListenAndServe(":8080", mux)
}
```

### 10.3 Prometheus 抓取配置（prometheus.yml 片段）

```yaml
global:
  scrape_interval: 15s      # 抓取周期
  evaluation_interval: 15s  # 告警规则评估周期

scrape_configs:
  # 1) 静态配置：传统部署，地址写死
  - job_name: "api-server"
    static_configs:
      - targets: ["10.0.0.1:8080", "10.0.0.2:8080"]

  # 2) K8s 服务发现：自动发现 Pod，并重打标签
  - job_name: "kubernetes-pods"
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep                      # 只抓带对应注解的 Pod
        regex: "true"
      - source_labels: [__meta_kubernetes_pod_label_app]
        target_label: app                 # 把 K8s label 映射成业务标签 app

alerting:
  alertmanagers:
    - static_configs:
        - targets: ["alertmanager:9093"]

rule_files:
  - "rules.yml"     # 加载告警规则文件
```

### 10.4 告警规则示例（rules.yml 片段）

```yaml
groups:
  - name: api-alerts
    rules:
      # 高错误率：5 分钟内 5xx 速率超过 1 QPS，持续 2 分钟才告警
      - alert: HighErrorRate
        expr: sum(rate(http_requests_total{status=~"5.."}[5m])) > 1
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "接口 5xx 错误率过高"
          description: "近 5 分钟 5xx 速率 {{ $value }}，请立即排查"

      # 高延迟：P99 超过 0.5 秒
      - alert: HighLatencyP99
        expr: histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket[5m]))) > 0.5
        for: 3m
        labels:
          severity: warning
        annotations:
          summary: "接口 P99 延迟超过 500ms"
```

### 10.5 从"人肉运维"到"体系化监控"的完整切换

把第二章那个"只有业务逻辑、靠日志打印"的服务，改造成"**埋点 + 暴露 /metrics + 由 Prometheus 抓取 + 有告警**"的体系化监控，对照如下：

| 环节 | 改造前（2.1 / 2.2） | 改造后（本章） |
| --- | --- | --- |
| 指标来源 | `log.Printf` 事后一行日志 | Counter / Histogram 埋点 |
| 数据形态 | 离散文本事件 | 多维时间序列 |
| 采集方式 | 出事了 ssh 上机器看 | Prometheus 每 15s 自动 Pull |
| 查询 | grep 日志、人工数 | PromQL 聚合（sum/rate/topk） |
| 告警 | 用户投诉才知道 | 规则判定 → Alertmanager 通知 |
| 历史趋势 | 无 | TSDB 保留 15 天，可回溯曲线 |

```go
// 改造前：只有一个日志，无法回答"QPS / P99 / 错误率"
//   log.Printf("create order ok, cost=%v", time.Since(start))

// 改造后：同一处业务逻辑，注入三个可量化的时间序列
func (h *Handler) Order(w http.ResponseWriter, r *http.Request) {
    start := time.Now()
    status := "200"
    if err := doCreateOrder(r); err != nil {
        status = "500"
    }
    // ① 计数类：请求总数（Counter）→ 后续用 rate() 求 QPS
    httpReqs.WithLabelValues(r.Method, status).Inc()
    // ② 分布类：延迟分布（Histogram）→ 后续用 histogram_quantile() 求 P99
    httpLatency.WithLabelValues(r.Method).Observe(time.Since(start).Seconds())
    // ③ /metrics 端点已由 promhttp 暴露 → Prometheus 每 15s 自动抓取
}
```

> 落地清单：**① 引入 client_golang 并在 `init()` 注册指标 → ② 在关键路径埋点（Counter/Histogram）→ ③ 暴露 `/metrics` → ④ 在 prometheus.yml 配置抓取 → ⑤ 写告警规则 → ⑥ Grafana 配看板。**

## 十一、常见问题与踩坑

- **Counter 不能用绝对值**：Counter 只增，直接看它没意义，必须用 `rate()` / `increase()` 转成速率或增量。
- **rate 的时间窗口要 ≥ 2 个采样点**：窗口太小（如 `[10s]` 而 `scrape_interval=15s`）算不出结果或产生尖刺，一般用 `[5m]` 起步。
- **label 基数爆炸（cardinality）**：绝不把 `user_id`、`request_id`、URL 全路径这类**高基数**值当 label，会让时间序列数量爆炸、内存被打爆；高基数的东西应放进日志而非指标。
- **scrape_interval 与告警延迟的关系**：抓取越稀疏，发现异常越慢；告警延迟 ≈ `scrape_interval` + 规则 `for` 时长，两者要一起权衡。
- **Pull 模型下短生命周期任务**：定时批处理可能"没等抓取就退出了"，应改用 **Pushgateway** 中转（先 push，再由 Server 拉取）。
- **Histogram 分桶要合理**：桶设置要贴合业务量级（如延迟用 5ms/10ms/50ms/100ms/500ms/1s），桶太少 P99 不准，桶太多则序列数膨胀。
- **别把 Prometheus 当长期存储**：本地 TSDB 默认只保留 15 天，且**无副本、单机容量有限**；长期/多集群存储需接 Thanos、VictoriaMetrics 或远程写。
- **别用 Prometheus 存业务大 value**：它只存数值型时间序列，非数值（如日志文本、订单详情）应交给日志系统。
- **Gauge 上误用 rate()**：Gauge 可增可减，`rate()` 结果无意义，Gauge 直接取值或配合 `delta()`。

## 十二、总结

1. **为什么出现**：服务拆多、实例变多后，靠日志和 ssh 人肉排查既无趋势、无法量化、也无法聚合，运维急需一套能回答"**过去/现在好不好**"的监控体系。
2. **解决什么问题**：用**拉取模型**持续采集指标，用**多维时序数据**量化 QPS / 延迟 / 错误率，用 **PromQL** 聚合分析，用**告警规则 + Alertmanager** 主动预警。
3. **带来什么效果**：监控从"被动救火"变为"主动预警"，指标可量化、可回溯、可聚合，是云原生时代的基础设施（K8s 监控事实标准）。
4. **核心概念**：metric（指标名）+ label（标签）唯一标识时间序列；sample = (timestamp, value)；job 是一组同类 instance；exporter 把不支持的目标翻译成指标。
5. **核心原理**：**Pull 模型** + **TSDB** —— Server 周期抓取 `/metrics` 写入时序库，再按时间查询与告警；Pull 天然可判定目标存活。
6. **关键设计**：四种指标类型分工明确（**Counter 算速率、Gauge 看瞬时值、Histogram 算分位数、Summary 客户端算分位**）；`rate()` 只能用于 Counter；服务发现 + relabel 应对动态环境。
7. **告警设计**：Prometheus 只负责**判定并发出**，Alertmanager 负责**分组 / 抑制 / 静默 / 通知**，职责分离；`for` 时长用于抑制抖动误报。
8. **选型边界**：Prometheus 是**指标监控**系统，擅长趋势与告警，**不是日志系统、也不是长期存储**；标准组合是「**Prometheus 采指标 + Grafana 看板 + Alertmanager 告警 + ELK 查日志**」。

---

> 监控系统解决的是「**现在和过去到底好不好**」的问题。理解时间序列与 Pull 模型，就理解了 Prometheus 的一切——数据模型、指标类型、采集机制、告警链路，都是围绕它们展开的。
