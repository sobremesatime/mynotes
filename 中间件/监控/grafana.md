# Grafana 可视化监控平台

> 本文从「为什么监控数据需要可视化」出发，层层递进讲解 Grafana 的定位、核心概念、数据源接入与仪表盘体系，并用伪 Go 代码演示如何从"命令行查指标"平滑接入可视化大盘。

## 一、Grafana 概述

### 1.1 什么是 Grafana

- Grafana 是一个**开源的数据可视化与监控平台**，由 Torkel Ödegaard 发起、现由 Grafana Labs 维护，使用 **Go 语言**编写（后端）+ TypeScript（前端）。
- 它的核心能力是**把各种数据源的数据统一查询、渲染成图表**：折线图、柱状图、热力图、表格、仪表盘（Gauge）等。
- 它**支持几十种数据源**：Prometheus、Loki、Elasticsearch、MySQL/PostgreSQL、InfluxDB、CloudWatch、ClickHouse……

> **关键认知**：**Grafana 本身不存储监控数据**，它只是"查询 + 渲染 + 展示"的一层，真正存数据的是它背后的数据源（如 Prometheus）。不要把它当成数据库来用。

### 1.2 定位：它和 Prometheus / Kibana 有什么不同

初学者容易把 Grafana 和 Prometheus 混为一谈，其实两者是**采集存储**与**可视化**的分工关系。对比三款常见工具：

| 维度 | Grafana | Prometheus 自带 UI | Kibana |
| --- | --- | --- | --- |
| 定位 | 统一可视化 + 告警平台 | 时序采集与存储（含简易查询页） | 日志检索与可视化 |
| 是否存数据 | **不存储**，只查询渲染 | **存储**时序数据 | 不存储，查询 ES |
| 数据源 | 几十种（多源统一） | 只查自身 | 主要查 Elasticsearch |
| 图表能力 | 极强（面板/模板变量/大盘） | 基础（临时查 PromQL） | 强（偏日志/分析） |
| 告警 | Unified Alerting（统一告警） | 通过 Alertmanager | 通过 Watcher/告警 |
| 典型角色 | 监控大屏、业务看板 | 指标采集存储引擎 | 日志分析（ELK 的 K） |

一句话：**Prometheus 负责"采集 + 存储"，Grafana 负责"可视化 + 告警展示"**，二者是配套关系，而不是二选一。

### 1.3 应用场景

- **监控大盘**：服务器、中间件、K8s 集群的指标大屏（CPU、内存、QPS、延迟）。
- **业务看板**：订单量、支付成功率、DAU 等业务指标实时展示。
- **日志可视化**：接入 Loki / Elasticsearch，做日志检索与错误趋势大盘。
- **统一告警**：基于面板查询配置告警规则，多通道通知（钉钉、企微、邮件、Webhook）。
- **容量报表**：周期性统计资源使用趋势，支撑扩容决策。

## 二、为什么需要可视化（演进主线）

### 2.1 最初的做法：命令行 / 直接调 Prometheus API 看指标

监控刚上线时，最朴素的方式是**直接用 HTTP 请求 Prometheus 的 PromQL 查询接口**，把返回的裸 JSON 打印出来看：

```go
// 最原始：直接调用 Prometheus 的 HTTP API，把裸 JSON 打印到终端
func QueryOnce(baseURL, promQL string) {
    // /api/v1/query 是"瞬时查询"接口
    u := baseURL + "/api/v1/query?query=" + url.QueryEscape(promQL)

    resp, _ := http.Get(u)
    defer resp.Body.Close()

    body, _ := io.ReadAll(resp.Body)
    // 直接把一大坨 JSON 打到屏幕上
    fmt.Println(string(body))
}

func main() {
    // 想看看网关的请求 QPS
    QueryOnce("http://localhost:9090", `rate(http_requests_total[5m])`)
}
```

输出大概是这样（真实返回会有一大堆标签）：

```text
{"status":"success","data":{"resultType":"vector","result":[
  {"metric":{"instance":"web-01","job":"gateway"},"value":[1697200000,"123.4"]},
  {"metric":{"instance":"web-02","job":"gateway"},"value":[1697200000,"118.9"]}
]}}
```

单个指标、单次查询时，这样看勉强够用。

### 2.2 问题出现：指标多了以后，裸数据没法看

当监控指标从几条涨到几百条，问题集中爆发——我们真正想同时观察的，是**同一时刻的多条曲线之间的关系**：

```go
// 需求：同时看网关的 QPS、P99 延迟、错误率三条曲线，判断是否异常
func WatchKeyMetrics(baseURL string) {
    // 问题一：一次只能查一个表达式，三条曲线要发三次请求
    qps := QueryOnce(baseURL, `sum(rate(http_requests_total[5m]))`)
    lat := QueryOnce(baseURL, `histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))`)
    err := QueryOnce(baseURL, `sum(rate(http_requests_total{status=~"5.."}[5m]))`)

    // 问题二：三个数字只是一瞬间的快照，看不出"趋势"
    fmt.Println("QPS:", qps, " P99:", lat, " 错误率:", err)

    // 问题三：想知道"是不是在涨"，只能自己不停循环打印、用眼睛比对
    for range time.Tick(15 * time.Second) {
        // 每次刷新都是往屏幕上再挤三行数字……异常还是靠人肉判断
    }
}
```

裸数据解决了"有没有这个值"，却解决不了"这个值是不是在变坏"。

### 2.3 核心问题：人需要的是"直观的趋势图 + 一眼看出异常"，而不是"一堆数字"

- **数字是离散的**，人脑要自己在心里画折线、算斜率，才能判断趋势，非常反直觉；
- **异常是相对的**：P99 从 200ms 涨到 800ms，单看数字不刺眼，画成曲线立刻就"抬头"了；
- **多指标要对比**：QPS 涨了、延迟也涨了，到底是流量导致还是故障导致，需要**同屏对比**；
- **告警要统一**：靠人肉盯命令行无法 7×24 值守，必须有一套规则化、可通知的机制。

### 2.4 解决思路：把数据源接入统一的可视化平台，用面板（Panel）把指标画成图

问题的本质是：**数据已经躺在 Prometheus 里了，缺的不是数据，而是一层"把数据变成图"的展示层。**

于是引入一个**统一的可视化平台**：

- 它通过**数据源插件**连接 Prometheus（以及 Loki、MySQL、ES……）；
- 用**面板（Panel）**把一个 PromQL 查询渲染成折线图 / 面积图；
- 用**仪表盘（Dashboard）**把多个面板拼成一屏大盘；
- 用**时间范围选择器 + 模板变量**让大盘"可交互、可切换"。

![](grafana.assets/01-evolution-cli-to-dashboard.svg)

## 三、没有可视化平台的痛点

把上一节的矛盾展开，如果没有 Grafana 这类统一可视化平台，日常运维会踩到四类硬伤：

1. **无法直观发现趋势与异常**：裸 JSON / CLI 数字只能看瞬时快照，趋势、突刺、拐点全靠人肉比对，故障往往"事后才发现"。
2. **工具切换成本高、信息割裂**：查指标开 Prometheus，查日志开 Kibana，查 DB 开客户端，看业务又是另一个后台，同一时刻的关联信息拼不到一起。
3. **无法共享与协作**：指标查询语句散落在个人电脑上，团队没有统一的"大屏语言"，新同事上手要靠口口相传。
4. **无法做统一告警展示**：没有统一入口来配置规则、查看触发历史、静默与分组，告警要么没有、要么风暴式刷屏。

![](grafana.assets/02-without-visualization-pain.svg)

> 这四点正是 Grafana 要解决的问题：**用统一数据源解决"割裂"，用仪表盘解决"共享"，用面板图表解决"直观"，用统一告警解决"值守"。**

## 四、Grafana 整体架构

从整体看，Grafana 是"**多数据源统一接入、查询后渲染成大屏、并驱动告警**"的一层平台。核心链路：

- **数据源（Datasource）**：通过插件接入 Prometheus / Loki / MySQL / Elasticsearch 等，**数据仍存在这些后端里**；
- **查询（Query）**：面板发起查询，Grafana 把查询翻译成对应数据源的语法（如 PromQL），调用其后端 API；
- **面板（Panel）**：一次查询 + 一种可视化类型，构成大盘的最小展示单元；
- **仪表盘（Dashboard）**：多个面板 + 变量 + 时间范围的集合，可分享、可导出 JSON；
- **告警与通知（Alerting）**：基于面板查询评估告警规则，命中后通过 Contact Point 发送通知。

> **再强调一次**：Grafana **不存储时序数据**，它只是数据源的"前端"。删掉 Grafana，Prometheus 里的数据还在；删掉 Prometheus，Grafana 的大盘就全部空白。

![](grafana.assets/03-grafana-architecture.svg)

## 五、核心概念与术语

### 5.1 DataSource（数据源）

- 数据源是 Grafana **查询数据的入口**，通过插件实现，配置项通常包括：**URL、访问方式（Access）、认证信息**。
- 访问方式（Access mode）有两个关键选项：
  - **Server（默认）**：Grafana 后端去请求数据源，浏览器不直连，**更安全**，推荐；
  - **Browser**：浏览器直接请求数据源，需要数据源可被浏览器访问且配置 CORS。

### 5.2 Dashboard（仪表盘）与 Panel（面板）

- **Panel（面板）**：一个**查询 + 一种可视化**的最小单元，如"网关 QPS 折线图"。
- **Dashboard（仪表盘）**：一个面板的**容器**，还包含标题、变量、时间范围、行分组等，整体以 **JSON** 形式描述。
- Dashboard 的 JSON 就是它的"源码"，可以**纳入 Git 做版本管理**（监控即代码）。

### 5.3 Query（查询）与 Query Editor

- **Query**：面板向数据源发起的一次取数请求。
- **Query Editor**：Grafana 提供的查询编辑器，会**根据数据源类型动态变化**——选 Prometheus 就是 PromQL 输入框，选 MySQL 就是 SQL 编辑器。
- 一个面板可以配**多个 Query**（A、B、C……），叠加显示或用 `Transform` 做运算。

### 5.4 Variable（模板变量）与 Row（行分组）

- **Variable（模板变量）**：下拉选择框，让同一个 Dashboard 能按不同 `instance` / `namespace` / `job` 动态切换，避免为每个环境复制一份大盘。
- **Row（行分组）**：把面板折叠成一行一行的"分区"，让大屏结构更清晰。

### 5.5 Annotation（标注）与 Alert（告警）

- **Annotation（标注）**：在时间轴上叠加事件标记（如发版、重启），方便"对照事故时间点看指标"。
- **Alert（告警）**：基于面板查询或数据源配置的规则，评估后触发通知。

### 5.6 Organization / User / Team（多租户与权限）

- **Organization（组织）**：最顶层的多租户隔离单元，数据源和 Dashboard 默认按组织隔离。
- **User / Team**：用户与团队，Dashboard 和文件夹可以按团队授权（View / Edit / Admin）。

核心对象的关系如下：

| 对象 | 作用 | 包含关系 |
| --- | --- | --- |
| DataSource | 查询数据的入口 | 被 Panel 引用 |
| Panel | 一次查询 + 一种可视化 | 属于 Dashboard |
| Dashboard | 面板容器 + 变量 + 时间范围 | 属于 Folder / Organization |
| Variable | 动态切换查询条件 | 被 Panel 查询引用 |
| Annotation | 时间轴上的事件标记 | 属于 Dashboard |
| Alert Rule | 基于查询的告警规则 | 引用 Panel/DataSource，触发 Contact Point |

## 六、数据流：一次查询是怎么渲染成图的

一个面板从"发起查询"到"屏幕上出现曲线"，大致经历五步：

1. **面板发起查询**：按面板配置的 Query（如 PromQL）+ 当前时间范围，生成请求；
2. **数据源插件调用后端**：Prometheus 数据源插件把请求翻译成 HTTP 调用 `POST /api/v1/query_range`，带上 `query`、`start`、`end`、`step`；
3. **返回时间序列 JSON**：Prometheus 返回 `matrix` 类型的时间序列数据；
4. **Grafana 转换（Transform）**：把结果整理成统一的 **DataFrame**，必要时做 join / 计算 / 重命名；
5. **渲染成图表**：按面板可视化类型（折线、柱状、表格）绘制，并套用 **legend、单位、阈值线**等配置。

> 面板本身**不存数据**，它是一个"每次刷新都重新查询"的视图；所以时间范围一改，所有面板都会重新发起查询。

![](grafana.assets/04-dashboard-panel.svg)

![](grafana.assets/05-query-render-sequence.svg)

## 七、模板变量：让仪表盘"动"起来

如果每个环境、每台机器都单独建一个大盘，维护成本会爆炸。**模板变量（Variable）**让一份大盘适配所有场景：

- 定义变量 `$instance`（类型 Query，取值来自 `label_values(up, instance)`）；
- 在面板查询里直接引用：`rate(http_requests_total{instance="$instance"}[5m])`；
- 用户在下拉框切换 `$instance`，Grafana 会把变量值**替换进 PromQL**，所有引用它的面板**同步重查、同步重绘**。

变量的关键点：

- **联动**：变量之间可以级联，比如先选 `$namespace`，再让 `$instance` 只列出该命名空间下的实例；
- **作用域**：变量是 Dashboard 级的，切换一次，所有面板一起变；
- **传参原理**：本质是**字符串替换**——变量值被填进查询表达式后再发给数据源，因此要注意注入与转义（多选时逗号拼接）。

![](grafana.assets/06-template-variable.svg)

## 八、告警：Grafana Alerting

Grafana 8 之后引入 **Unified Alerting（统一告警）**，把原来依赖 Prometheus Alertmanager 的告警能力收拢到 Grafana 内，也支持对接多种数据源。

核心流程：

1. **告警规则（Alert Rule）**：基于一个查询定义触发条件（如 `P99 > 500ms 持续 5 分钟`），这个查询可以复用面板里的查询；
2. **评估（Evaluation）**：按固定频率（如每分钟）执行查询并判断条件；
3. **状态（State）**：结果分为
   - **Normal**：正常；
   - **Alerting / Firing**：命中条件，触发告警；
   - **No Data**：查询返回空（到底是"没流量"还是"采集挂了"，需要显式决定如何处理，别默认当正常）；
   - **Error**：查询报错（如 PromQL 写错、数据源连不上）。
4. **通知渠道（Contact Point）**：命中后发到钉钉 / 企微 / 邮件 / Slack / Webhook；
5. **分组（Grouping）与静默（Silence）**：把同一类告警合并成一条，避免风暴；维护窗口用静默临时屏蔽。

**与 Alertmanager 的关系与取舍**：

- 若已用 Prometheus 生态，**Alertmanager** 在分组、抑制（inhibit）、静默上更成熟，适合大规模告警；
- **Grafana 统一告警**上手快、能把多数据源（Prometheus 之外的 Loki/MySQL 等）的告警集中管理，适合中小规模、追求统一入口的场景；
- 两者可以**并存**：核心指标告警交给 Alertmanager，Grafana 侧做大盘内的统一展示与轻量告警。

![](grafana.assets/07-alerting-flow.svg)

## 九、典型场景：Grafana + Prometheus 监控体系全景

生产里最常见的"监控三件套"分工如下：

- **Prometheus**：负责**采集 + 存储**时序数据（`scrape` 拉取指标，TSDB 落盘）；
- **Grafana**：负责**可视化**，接入 Prometheus 做成大盘，并提供统一告警入口；
- **Alertmanager**：负责**告警的分组、抑制与通知路由**（由 Prometheus 触发）。

接入 **Loki** 后，还能把**日志**和**指标**放在同一个 Grafana 里：指标大盘发现某服务 P99 飙升，直接切到 Loki 面板按 `{app="order"}` 查同时段错误日志，**在同一屏完成"发现问题 → 定位问题"**。

> 对照 Prometheus 笔记的概念：Prometheus 的 **metric（指标）+ label（标签）** 正好对应 Grafana 里的 **legend / 变量/时间序列**；Prometheus 的 **PromQL** 就是 Grafana 面板查询框里写的东西。**Grafana 不重复造采集/存储的轮子，只做它最擅长的一层——把 Prometheus 已经存好的数据画出来。**

## 十、深入实战

### 10.1 接入 Prometheus 数据源

在 Grafana 里新增一个 Prometheus 数据源，核心配置项如下（也可用 API 配置）：

```yaml
# 数据源核心配置（对应 UI 里的字段）
name: prometheus-main         # 数据源名称，面板查询时选用
type: prometheus              # 数据源插件类型
url: http://prometheus:9090   # Prometheus 服务地址
access: proxy                 # Server(proxy)：由 Grafana 后端转发请求，推荐
isDefault: true               # 设为默认数据源
jsonData:
  timeInterval: 15s           # 最小查询步长，避免查询过密
  httpMethod: POST            # 查询用 POST，适合长表达式
```

> `access: proxy` 即"Server 模式"：**由 Grafana 后端去访问 Prometheus**，浏览器不直连，天然免去跨域与内网暴露问题。

### 10.2 一个面板的查询示例

把网关的 QPS 画成折线图，最常用的一条 PromQL：

```promql
# 5 分钟窗口内的每秒请求数（按实例分组）
sum by (instance) (rate(http_requests_total[5m]))
```

面板上还要配置这些"渲染细节"，否则图能画出来但不好用：

- **Legend（图例）**：用 `{{instance}}` 显示每个实例的曲线名，而不是一串原始标签；
- **Unit（单位）**：QPS 用 `reqps`，延迟用 `ms`，内存用 `bytes`，避免"数字对了但看不懂量级"；
- **Thresholds（阈值）**：给曲线加"黄/红"阈值线，超线自动变色，异常一眼可见；
- **Min/Max**：QPS 的 Y 轴最小值设为 0，避免曲线被"拉伸"失真。

### 10.3 用 Go 伪代码自动创建 / 更新仪表盘（监控即代码）

手工点 UI 建大盘，既难协作也难回溯。Grafana 提供 HTTP API，可以把 **Dashboard JSON 当作代码**提交：

```go
// 把 Dashboard JSON 通过 Grafana HTTP API 落地为代码（监控即代码）
// POST /api/dashboards/db  —— 新建或更新一个仪表盘
func UpsertDashboard(grafanaURL, apiToken string, dashboard map[string]any) error {
    // 1. 组装请求体：dashboard + overwrite + 文件夹
    payload := map[string]any{
        "dashboard": dashboard,   // 仪表盘的 JSON 定义（面板、变量、查询都在这）
        "overwrite": true,        // 同名则覆盖，实现幂等更新
        "folderUid": "ops",       // 放到指定文件夹
        "message":   "update by CI", // 变更说明，写入版本历史
    }
    body, _ := json.Marshal(payload)

    // 2. 带 API Token 发起请求
    req, _ := http.NewRequest("POST", grafanaURL+"/api/dashboards/db", bytes.NewReader(body))
    req.Header.Set("Content-Type", "application/json")
    req.Header.Set("Authorization", "Bearer "+apiToken)

    resp, err := http.DefaultClient.Do(req)
    if err != nil {
        return err
    }
    defer resp.Body.Close()
    if resp.StatusCode != http.StatusOK {
        return fmt.Errorf("create dashboard failed: %d", resp.StatusCode)
    }
    return nil
}

func main() {
    // dashboard.json 存在 Git 里，CI 流水线里调用本函数完成"发布大盘"
    var dash map[string]any
    data, _ := os.ReadFile("dashboard.json")
    json.Unmarshal(data, &dash)

    UpsertDashboard("http://grafana:3000", os.Getenv("GRAFANA_TOKEN"), dash)
}
```

要点：

- `overwrite: true` 让接口**幂等**——重复执行结果一致，适合 CI 反复运行；
- Dashboard JSON 纳入 **Git 版本管理**，配合 Code Review，大盘变更可追溯、可回滚；
- API Token 通过**环境变量 / 密钥管理**注入，**绝不硬编码进代码**。

### 10.4 从"命令行查指标"到"可视化大盘"的完整切换

呼应第二章的伪 Go 代码，把"命令行打印裸 JSON"改造成"接入 Grafana 大盘"：

```go
// 改造前（第二章）：自己发 HTTP 请求，把裸 JSON 打印出来
//   QueryOnce("http://localhost:9090", `rate(http_requests_total[5m])`)
//   → 屏幕上只有一串 JSON，趋势靠人脑想，异常靠人眼盯

// 改造后：同样的 PromQL 交给 Grafana 面板，人只需要"看大盘"
//   1. 数据源只配置一次：access=proxy 指向 Prometheus
//   2. 面板查询里填同一个表达式，渲染成折线图
const panelQuery = `sum by (instance) (rate(http_requests_total[5m]))`

// 需要"代码化"时，把这个查询塞进 Dashboard JSON，走 API 发布（见 10.3）
dashboard := map[string]any{
    "title": "网关监控大盘",
    "panels": []map[string]any{{
        "title": "QPS",
        "type":  "timeseries",             // 折线/时间序列面板
        "targets": []map[string]any{{
            "expr":         panelQuery,     // 与命令行里写的 PromQL 完全一致
            "legendFormat": "{{instance}}", // 图例显示实例名
        }},
        "fieldConfig": map[string]any{
            "defaults": map[string]any{
                "unit": "reqps",            // 单位：每秒请求数
            },
        },
    }},
}
UpsertDashboard("http://grafana:3000", token, dashboard)
```

对比一下差异：

| 维度 | 命令行查指标（改造前） | Grafana 大盘（改造后） |
| --- | --- | --- |
| 输出 | 裸 JSON / 数字 | 折线图（趋势、阈值、单位） |
| 多指标 | 发多次请求、用眼睛拼 | 同屏多面板对比 |
| 趋势/异常 | 靠人脑判断 | 曲线 + 阈值线一眼可见 |
| 共享协作 | 查询语句在个人电脑上 | 大盘 JSON 入 Git、可分享 |
| 值守 | 靠人肉盯屏 | 统一告警 7×24 通知 |

## 十一、常见问题与踩坑

- **以为 Grafana 存数据**：它只是查询渲染层，**数据在数据源里**；数据源一挂，大盘全空。
- **数据源时间范围与面板不一致**：数据源默认时间范围、面板自身时间范围、URL 参数三者可能打架，排查时先确认"面板实际发了什么时间范围"。
- **查询过重拖垮数据源**：大盘一刷新，几十个面板同时打 Prometheus，很容易把数据源查挂。要用**合理 step**、避免超大范围 `sum`、必要时开启查询缓存。
- **rate 窗口太小导致断线**：`rate(...[1m])` 在采集间隔大于窗口时会丢点断线，窗口一般应为**采集间隔的 4 倍以上**（如 15s 采集用 `[5m]`）。
- **模板变量滥用导致查询爆炸**：变量多选后字符串替换会让表达式瞬间膨胀，`{instance=~"a|b|c|..."}` 越多越慢，要限制可选范围。
- **告警里的 No Data 处理**：No Data 不等于"正常"。若是"服务没流量"和"采集挂掉"要区分对待，配置规则时显式设定 No Data 的行为。
- **Dashboard JSON 版本管理混乱**：多人从 UI 直接改大盘会互相覆盖，建议**以 JSON 为准**、通过 API/CI 发布。
- **权限与匿名访问安全**：开启匿名访问或组织权限过宽，可能把内网指标暴露给未授权用户，生产务必收敛权限、启用鉴权。

## 十二、总结

1. **为什么出现**：监控数据堆在 Prometheus 里是"数字/JSON"，人需要的是**直观的趋势图**，缺的是一层把数据结构化展示的平台。
2. **解决什么问题**：用**多数据源统一接入 + 面板/仪表盘**解决"看得懂"，用**模板变量**解决"可切换"，用**统一告警**解决"7×24 值守"。
3. **带来什么效果**：趋势与异常一眼可见、监控大屏可共享协作、告警可集中配置与通知，是 Prometheus 体系里不可或缺的"脸面"。
4. **核心概念**：DataSource、Panel、Dashboard、Query、Variable、Annotation、Alert。
5. **核心原理**：面板发起查询 → 数据源插件调后端（如 Prometheus HTTP API）→ 返回时间序列 → Transform 成 DataFrame → 渲染成图；**Grafana 本身不存储数据**。
6. **关键设计**：Dashboard 以 **JSON** 描述 → 可纳入 Git、可通过 API 发布，实现"**监控即代码**"；模板变量本质是**查询字符串替换**。
7. **告警取舍**：Grafana **Unified Alerting** 上手快、可统一多数据源；**Alertmanager** 在分组/抑制/静默上更成熟、适合大规模，两者可并存。
8. **选型边界**：Grafana 只做"**可视化 + 告警展示**"，采集存储交给 Prometheus、日志交给 Loki/ES——**它是配套的"脸"，不是独立的"脑"**。

---

> 可视化平台解决的是「**怎么把一堆数字一眼看懂**」的问题。理解 Grafana 与 Prometheus「采集存储 vs 可视化」的分工，就理解了整套监控体系为什么这样搭。
