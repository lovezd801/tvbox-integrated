# Source Manager 源管理器 · 版本与发布信息

本仓库用于发布 Source Manager 源管理器的 Docker 镜像说明与版本公告。  
**本项目不提供任何源，仅提供自行搭建聚合服务的 Docker 镜像**（需自行准备并管理自己的源）。  
**源代码不在本仓库**。

## 目录

- [1 · Docker 镜像](#1--docker-镜像)
- [2 · 功能地图](#2--功能地图)
  - [界面一览（实拍图）](#界面一览实拍图)
- [3 · 环境变量（部署级）](#3--环境变量部署级)
- [4 · 后台可调参数（运行时参数）](#4--后台可调参数运行时参数)
- [5 · 部署与运行补充](#5--部署与运行补充)
  - [升级与回退](#升级与回退)
  - [公开产物端点速查](#公开产物端点速查)
  - [Docker 与 IP 白名单（访问不了怎么办）](#docker-与-ip-白名单访问不了怎么办)
- [6 · 说明](#6--说明)

---

## 1 · Docker 镜像

镜像发布在 GitHub Container Registry（GHCR）：

```
ghcr.io/lovezd801/tvbox-aggregator
```

支持架构：`linux/amd64`、`linux/arm64`、`linux/arm/v7`（PC / NAS / N1 / 电视盒子 / arm 设备，三平台同步发布到同一标签）；可用 `docker buildx imagetools inspect ghcr.io/lovezd801/tvbox-aggregator:latest` 查看实际包含的平台。

| 标签          | 含义               |
| ----------- | ---------------- |
| `latest`    | 最新构建             |
| `5.6.0`     | 当前精确版本           |
| `5.5.0`     | 上一精确版本           |
| `5.6`       | 次版本线（5.6.x 最新构建） |
| `5`         | 主版本线（5.x 最新构建）   |
| `sha-<提交号>` | 固定到某次提交的构建       |

拉取：

```sh
docker pull ghcr.io/lovezd801/tvbox-aggregator:latest
```

运行（示例）：

```sh
docker run -d --name tvbox-aggregator \
  -p 8801:8801 \
  -v /path/to/data:/app/data \
  -e ADMIN_TOKEN=123456 \
  ghcr.io/lovezd801/tvbox-aggregator:latest
```

- 上面 `ADMIN_TOKEN=123456` 是示例口令，可直接登录后台 `http://<IP>:8801/admin`（公网/多人环境请改成强口令）  
- 也可以**不传** `ADMIN_TOKEN`：首次启动会自动生成随机口令并打印在启动日志（`docker logs tvbox-aggregator | grep "后台口令"`）
- 数据目录：容器内 `/app/data`（建议挂载到宿主机持久化）
- 默认端口：`8801`
- 环境变量清单见下文「[3 · 环境变量](#3--环境变量部署级)」；保留数据升级与 compose 升级步骤见「[5 · 部署与运行补充](#5--部署与运行补充)」里的「升级与回退」。

> 国内网络拉取 ghcr.io 不畅时，可尝试镜像加速前缀（如 `ghcr.nju.edu.cn/lovezd801/tvbox-aggregator:latest`，拉完 `docker tag` 改回原名），或由能直连的机器 `docker pull` 后 `docker save` / `docker load` 中转。

## 2 · 功能地图

```mermaid
mindmap
  root((Source Manager))
    后台入口
      源管理
        TVBOX 源
        MACCMS 源
        LIVE 直播
        RADIO 电台
        BOOK 书源
        Local Pkg 本地包
      线路与治理
        Lines 线路
        Blacklist 黑名单
        Filter Review 过滤审查
        Search 搜索配额
      日志与状态
        Agg Logs 聚合日志
        Op Logs 操作日志
        LIVE Logs 实时日志
        Routes 路由
      设置
        聚合调度
        质量与测速
        内容
        其他
    核心流程
      接入源
        订阅地址
        本地包
        书源
      拉取与校验
        定时聚合
        手动聚合
        验活与测速
      清洗与合并
        去重
        名称定制
        分类整理
        直播与电台合并
      黑名单与过滤
        源
        站点
        线路
        组
        台
      输出产物
        订阅配置 JSON
        客户端直接消费
    系统能力
      检查更新
      Docker 部署
      中英双语
      数据本地存储
```

### 主流程

```mermaid
flowchart LR
    A[订阅源 / 本地包 / 书源] --> B[拉取与解析]
    B --> C[验活 · 测速 · 去重]
    C --> D[名称定制 · 分类 · 合并]
    D --> E[黑名单 / 过滤审查]
    E --> F[输出订阅产物]
    F --> G[TVBox 等客户端]
    H[后台定时 / 手动触发] -.调度.-> B
```

> 以上导图用 Mermaid 编写，GitHub 会直接渲染成图；如需图片版，可在支持 Mermaid 的编辑器里导出 PNG/SVG。

### 五类源全流程（添加 → 聚合 → 过滤 → 产物）

下面 5 张图分别对应 TVBOX / MACCMS / LIVE / RADIO / BOOK 五类源，每类都从「添加源」走到「生成产物」，并标出关键的过滤与剔除环节。图中出现的参数名可在 §4 查到默认值与说明。

#### TVBOX 流程

```mermaid
flowchart TD
  subgraph P1["① 添加源"]
    TV1["订阅地址 / 本地包 / 线路注册"] --> TV2["抓取配置 JSON<br>strictSniff 拒绝非 TVBox 配置<br>多仓按 maxMultiRepoDepth 展开"]
  end
  subgraph P2["② 聚合"]
    TV3["站点验活与测速<br>siteProbeConcurrency / siteTimeoutMs / speedTimeoutMs"] --> TV4["去重 dedupUrlKey<br>名称定制 sourceNameSuffix<br>内嵌直播登记 tvboxLiveTransplant"]
  end
  subgraph P3["③ 过滤与剔除"]
    TV5["公告 / 激活码 / 网盘 / 登录墙过滤<br>窗口健康度 siteProductWindowKeep<br>慢站候补 standbySpeedMs"] --> TV6["层级黑名单<br>siteAutoBlacklistHealth / autoCleanBatchMax<br>可逐条查看与解黑"]
  end
  subgraph P4["④ 生成产物"]
    TV7["/index.json 与 /api/:key<br>JAR 预缓存 jarPrefetch"]
  end
  TV2 --> TV3
  TV4 --> TV5
  TV6 --> TV7
```

#### MACCMS 流程

```mermaid
flowchart TD
  subgraph P1["① 添加源"]
    M1["采集站接口<br>ac=list / ac=videolist"] --> M2["Step1.5 批量验活<br>maccmsRetryDelayMs / maccmsRetryBudgetMs"]
  end
  subgraph P2["② 聚合"]
    M3["抓取资源站并解析播放线路"] --> M4["按源权重排序<br>并入站点集合"]
  end
  subgraph P3["③ 过滤与剔除"]
    M5["与 TVBOX 共用站点级过滤链<br>公告 / 激活码 / 网盘 / 登录墙<br>窗口健康度与候补"] --> M6["层级黑名单<br>可逐条查看与解黑"]
  end
  subgraph P4["④ 生成产物"]
    M7["合并进 /index.json<br>与 TVBOX 站点一起输出"]
  end
  M2 --> M3
  M4 --> M5
  M6 --> M7
```

#### LIVE 流程

```mermaid
flowchart TD
  subgraph P1["① 添加源"]
    L1["直播订阅源 / TVBOX 内嵌直播登记"] --> L2["下载清单<br>liveDownloadConcurrency / liveBodyMaxMb"]
  end
  subgraph P2["② 聚合"]
    L3["解析 m3u / txt 并合并成树<br>源 → 组 → 台"] --> L4["频道连通性测速<br>channelProbeConcurrency / channelProbeCron<br>channelSpeedTtlDays"]
  end
  subgraph P3["③ 过滤与剔除"]
    L5["窗口可用占比自动拉黑<br>liveAutoBlacklistHealth / liveAutoBlacklistMinUrls<br>空源连续轮次 liveEmptyAutoBlacklistStreak"] --> L6["层级黑名单与重复线路剔除<br>迟滞自动解黑 lineageAutoUnblacklist"]
  end
  subgraph P4["④ 生成产物"]
    L7["/live-config 与 /live.json"]
  end
  L2 --> L3
  L4 --> L5
  L6 --> L7
```

#### RADIO 流程

```mermaid
flowchart TD
  subgraph P1["① 添加源"]
    R1["RADIO 订阅源 / 我的收藏库"] --> R2["抓取播放列表<br>radioFetchTimeoutFloorMs"]
  end
  subgraph P2["② 聚合"]
    R3["解析台 / 组树<br>按源权重排序"] --> R4["台级连通性测速<br>radioProbeConcurrency / radioProbeCron<br>radioSpeedTtlDays"]
  end
  subgraph P3["③ 过滤与剔除"]
    R5["源 / 台 / 组三层自动拉黑<br>radioAutoBlacklistHealth / radioAutoBlacklistMinUrls<br>空源连续轮次 radioEmptyAutoBlacklistStreak"] --> R6["层级黑名单<br>台级与组级可自动解黑"]
  end
  subgraph P4["④ 生成产物"]
    R7["/radio.txt · /radio.m3u · /radio.json"]
  end
  R2 --> R3
  R4 --> R5
  R6 --> R7
```

#### BOOK 流程

```mermaid
flowchart TD
  subgraph P1["① 添加源"]
    B1["书源订阅仓库 / 手动导入 / 我的收藏"] --> B2["导入书源<br>bookImportTimeoutMs / bookAccelHopsMax<br>bookRegistryMax 软上限"]
  end
  subgraph P2["② 书源检测（独立流水线）"]
    B3["书源检测 bookCheckBatchMax<br>搜索面 bookTestKeyword"] --> B4["Legado 链路校验 bookChainValidateEnabled<br>搜索 → 详情 → 目录 → 首章正文"]
  end
  subgraph P3["③ 过滤与剔除"]
    B5["窗口健康度自动停用 bookAutoDisableHealth<br>连续空壳停用 bookAutoDisableEmptyStreak<br>推广标记 bookPromoLinePct / bookPromoCharPct"] --> B6["自动启用自愈通道 bookAutoRecoverBatchMax<br>操作日志带快照可撤回"]
  end
  subgraph P4["④ 生成产物"]
    B7["/book-sources.json<br>只含启用状态的书源"]
  end
  B2 --> B3
  B4 --> B5
  B6 --> B7
```

> **关于 BOOK 的调度**：BOOK 走独立的「书源检测」流水线，不进聚合轮次（不出现在聚合日志里，而是记录「检测轮次」）。互斥方向是：全量聚合在飞时书源检测排队、聚合收尾自动补跑；反过来书源检测在跑不会挡住全量聚合启动。

---

### 界面一览（实拍图）

> 展示完整链路：**多类源接入与健康治理 → 跨源线路登记 → 五类公开浏览入口（浏览器直接看/听，免播放器）**。截图均已避开敏感源与凭据。

#### 1. 聚合概览：五类源指标、产物台变化与 30 天走势

![聚合概览](docs/screenshots/overview.png)

#### 2. TVBOX 源管理：健康百分比、单仓/多仓分类、测速徽标与批量治理

![TVBOX 源管理](docs/screenshots/admin-tvbox-sources.png)

#### 3. LIVE 直播源：按关键词过滤源列表，支持分离模式（按源）与合并模式（去重混合）

![LIVE 直播源管理](docs/screenshots/admin-live-sources.png)

#### 4. BOOK 书源仓库：仓库级启停统计、更新/检测双时间与一键刷新全部仓库

![BOOK 书源仓库](docs/screenshots/admin-books-repos.png)

#### 5. 线路登记表：TVBOX / MACCMS / LIVE / RADIO / BOOK 五类线路统一台账与拉黑治理

![线路登记表](docs/screenshots/lines-registry.png)

#### 6. 公开收音机页：分享一个链接，对方不用装任何播放器就能在浏览器里听电台（同体系支持 LIVE 看直播、BOOK 在线阅读）

![公开收音机页](docs/screenshots/public-radio.png)

---

## 3 · 环境变量（部署级）

优先级：**后台设置（KV）> 环境变量 > 内置默认**。下表是部署/容器级变量（非 tunables 或启动期读取）；后台可调的参数（清单见 §4）同样都支持用「同名环境变量」作为出厂默认。

| 变量                  | 默认值                                           | 说明 / 推荐                                                                                       |
| ------------------- | --------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `ADMIN_TOKEN`       | 无（示例 `123456`；**留空则首次启动自动生成随机口令并打印在启动日志**）    | 管理后台初始登录口令；后台在线改密后以 KV 为准；忘记时用 `ADMIN_TOKEN_RESET=1` 重启回退到本变量（本变量也留空则重新生成随机口令）                |
| `ADMIN_TOKEN_RESET` | 未设                                            | 设为 `1` 时启动清空在线密码（回退 `ADMIN_TOKEN`；若它也留空则重新生成随机口令并打印在启动日志）                                     |
| `PORT`              | `8801`（镜像内默认）                                 | 服务监听端口                                                                                        |
| `BASE_URL`          | 自动探测局域网 IP                                    | 外部访问地址（JAR/图片/播放链接改写用）；**Docker 部署建议显式填写**，如 `http://192.168.1.100:8801`                      |
| `DATA_DIR`          | `./data`（镜像内 `/app/data`）                     | 数据目录（数据库、配置、日志、缓存）                                                                            |
| `STORAGE_BACKEND`   | 空 = 自动降级（better-sqlite3 → node:sqlite → JSON） | 可强制 `sqlite-native` / `node-sqlite` / `json`                                                  |
| `TZ`                | `Asia/Shanghai`（镜像内置）                         | 时区，影响日志日期与定时任务                                                                                |
| `CRON_SCHEDULE`     | `5 5 * * *`（每天 05:05）                         | 定时聚合 cron；后台「设置 → 聚合调度」也可改                                                                    |
| `REFRESH_TOKEN`     | 空 = 随机生成                                      | 刷新令牌（客户端刷新用）                                                                                  |
| `TRUSTED_PROXIES`   | 空（仅本机回环视为可信代理）                                | 可信反向代理网段，逗号分隔 CIDR；**只有直连命中这些网段/回环时才采信 `X-Forwarded-For` 第一跳**（防伪造）。前面挂了 nginx 容器/另一台机器时填其 IP |
| `DMZ`               | 未设（智能地址响应只允许 LAN 主机）                          | 设为 `0` 才允许公网 Host 访问智能地址响应                                                                    |

---

## 4 · 后台可调参数（运行时参数）

下表列出 **164 项**常用可调参数（另有内部更新源地址 `updateCheckUrl` 未列入），每项都可以在后台「设置」页修改，也可以用「环境变量」在启动时注入默认值（后台保存的值优先）。  
生效时机：**即时** = 保存后下一请求生效；**下轮聚合** = 下一轮聚合/检测生效；**重启** = 需重启进程。

> 后台入口：`/admin#settings/schedule`（调度）、`#settings/content`（内容开关）、`#settings/quality`（质量与测速）、`#settings/other`（其他）、`#settings/console`（控制台：密码 / IP 白名单 / 备份恢复 / 恢复出厂等）。


### 4.0 设备预设（一键套用）

后台「设置」页可一键套用设备预设，再按需微调：

| 预设                  | 适用                          | 关键参数                                                                                                                                                                                                                                                                                                                                                  |
| ------------------- | --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 标准设备（`standard`）    | 普通 PC / NAS / 服务器           | 全部内置默认                                                                                                                                                                                                                                                                                                                                                |
| 低配设备 (N1)（`lowend`） | N1 / OpenWRT / 小内存 arm64 设备 | `siteProbeConcurrency`=8<br />`siteProbeBudgetMs`=300000<br />`fetchConcurrency`=6<br />`liveDownloadConcurrency`=2<br />`liveBodyMaxMb`=4<br />`liveIndexMode`="lazy"<br />`channelProbeConcurrency`=12<br />`fetchTimeoutMs`=8000<br />`siteTimeoutMs`=5000<br />`speedTimeoutMs`=8000<br />`aggregationTimeoutMs`=3600000<br />`jarCacheMaxMb`=256 |
| 高性能（`perf`）         | 多核大内存服务器                    | `siteProbeConcurrency`=48<br />`siteProbeBudgetMs`=120000<br />`fetchConcurrency`=32<br />`liveDownloadConcurrency`=16<br />`channelProbeConcurrency`=80                                                                                                                                                                                              |

### 4.1 并发（concurrency）

| 参数（key / 环境变量）                                             | 默认 · 范围     | 生效   | 说明 · 推荐                                                                                         |
| ---------------------------------------------------------- | ----------- | ---- | ----------------------------------------------------------------------------------------------- |
| `siteProbeConcurrency`<br />`SITE_PROBE_CONCURRENCY`       | 30（1 ~ 64）  | 下轮聚合 | 同时探测的站点数量，低配设备建议 8-12 **推荐：PC 30；N1 8~12**                                                      |
| `fetchConcurrency`<br />`FETCH_CONCURRENCY`                | 20（1 ~ 64）  | 下轮聚合 | 每层多仓展开同时抓取的配置数上限；没配 edge proxy 时 MacCMS 源的本地验活也吃这一档（原先验活一轮放全量，慢源会被自己挤成成片超时） **推荐：PC 20；N1 4~6** |
| `liveDownloadConcurrency`<br />`LIVE_DOWNLOAD_CONCURRENCY` | 10（1 ~ 32）  | 下轮聚合 | 同时下载直播源文件的数量 **推荐：PC 10；N1 2~6**                                                                |
| `channelProbeConcurrency`<br />`CHANNEL_PROBE_CONCURRENCY` | 50（1 ~ 128） | 下轮聚合 | 直播频道连通性测速的并发数 **推荐：PC 50；N1 12**                                                                |
| `radioProbeConcurrency`<br />`RADIO_PROBE_CONCURRENCY`     | 8（1 ~ 128）  | 下轮聚合 | RADIO 台级连通性测速的并发数 **推荐：8；N1 可 4**                                                               |

### 4.2 超时与预算（timeout）

| 参数（key / 环境变量）                                                     | 默认 · 范围                 | 生效   | 说明 · 推荐                                                                                                                         |
| ------------------------------------------------------------------ | ----------------------- | ---- | ------------------------------------------------------------------------------------------------------------------------------- |
| `siteProbeBudgetMs`<br />`SITE_PROBE_BUDGET_MS`                    | 180000（30000 ~ 1200000） | 下轮聚合 | 整批测速的时间上限，超时未测的标记为 timeout **推荐：180000；N1 300000**                                                                              |
| `fetchTimeoutMs`<br />`FETCH_TIMEOUT_MS`                           | 5000（1000 ~ 60000）      | 下轮聚合 | 抓取单个配置 JSON 的超时 **推荐：5000；慢源/N1 8000**                                                                                          |
| `siteTimeoutMs`<br />`SITE_TIMEOUT_MS`                             | 5000（500 ~ 30000）       | 下轮聚合 | 单站点 API 验活的超时 **推荐：5000**                                                                                                       |
| `proxyFetchTimeoutMs`<br />`PROXY_FETCH_TIMEOUT_MS`                | 30000（5000 ~ 120000）    | 即时   | 公开代理端点（/proxy）回源拉取的超时。慢源 / 大文件被 30s 腰斩时调大；想更快失败则调小。                                                                             |
| `proxyMediaTimeoutMs`<br />`PROXY_MEDIA_TIMEOUT_MS`                | 60000（10000 ~ 300000）   | 即时   | 图片等媒体代理（/img/*）回源拉取的超时，比 /proxy 宽松一档（大图常被 CDN 慢速吐）。                                                                             |
| `jarFetchTimeoutMs`<br />`JAR_FETCH_TIMEOUT_MS`                    | 120000（10000 ~ 600000）  | 即时   | JAR 代理（/jar/:key）回源拉取的超时：JAR 几 MB 级别，给得最宽；慢仓库被 120s 腰斩时调大。                                                                      |
| `playerHeadTimeoutMs`<br />`PLAYER_HEAD_TIMEOUT_MS`                | 15000（3000 ~ 120000）    | 即时   | 播放页媒体代理（/p/:token/stream）等响应头的超时：拿到头即解除，正文是流不受它约束。慢源被 15s 腰斩时调大。                                                                |
| `playerApiTimeoutMs`<br />`PLAYER_API_TIMEOUT_MS`                  | 10000（2000 ~ 60000）     | 即时   | 播放页拉采集站列表/详情接口（ac=list / ac=videolist）的超时：慢采集站整站不可用时调大；想更快失败则调小。                                                                |
| `bookRecoverVerifyTimeoutMs`<br />`BOOK_RECOVER_VERIFY_TIMEOUT_MS` | 21000（3000 ~ 120000）    | 下轮聚合 | 自动停用药后自愈通道重新验活单个书源的探针超时（与批量检测单源预算同量级；独立通道不占批量轮预算）。慢书源被 21s 判死时调大。                                                               |
| `speedTimeoutMs`<br />`SPEED_TIMEOUT_MS`                           | 5000（1000 ~ 60000）      | 下轮聚合 | 配置源响应时间筛选阈值，超过则过滤 **推荐：5000；N1 8000**                                                                                           |
| `aggregationTimeoutMs`<br />`AGGREGATION_TIMEOUT_MS`               | 1800000（0 ~ 7200000）    | 下轮聚合 | 本轮聚合的时间上限：到点中止本轮（打断在飞抓取，产物保持上一版）并落一条失败日志；0 = 不限制（若真卡死会一直占住聚合锁） **推荐：1800000；N1 3600000**                                        |
| `channelProbeTimeoutMs`<br />`CHANNEL_PROBE_TIMEOUT_MS`            | 5000（1000 ~ 60000）      | 下轮聚合 | 单个直播频道 URL 测速的超时                                                                                                                |
| `channelProbeBudgetMs`<br />`CHANNEL_PROBE_BUDGET_MS`              | 3600000（0 ~ 7200000）    | 下轮聚合 | 整批频道测速的时间上限，超预算不再启动新探测、已测结果照常保存；默认 1 小时，0 = 不限制                                                                                 |
| `radioProbeTimeoutMs`<br />`RADIO_PROBE_TIMEOUT_MS`                | 5000（1000 ~ 60000）      | 下轮聚合 | 单个 RADIO URL 测速的超时                                                                                                              |
| `radioProbeBudgetMs`<br />`RADIO_PROBE_BUDGET_MS`                  | 0（0 ~ 7200000）          | 下轮聚合 | 整批 RADIO 测速的时间上限，超预算不再启动新探测、已测结果照常保存；0 = 不限制（默认）                                                                                |
| `bookProbeTimeoutMs`<br />`BOOK_PROBE_TIMEOUT_MS`                  | 8000（2000 ~ 30000）      | 下轮聚合 | 探测一个书源时**每一次**网络请求的超时（默认 8000）。一个书源最多有可达面/搜索面/正文页三次往返，每次各算一次 ⇒ 单项调小会让慢书源被误判成不可达                                                 |
| `bookSourceBudgetMs`<br />`BOOK_SOURCE_BUDGET_MS`                  | 30000（5000 ~ 120000）    | 下轮聚合 | 一个书源从开始到结束的总时间上限（默认 30 秒；链路校验并入后一个源最多五段网络往返，21s 会在慢源上中途砍断并误计失败轮数）。内含上面那几次单次超时，逐次加起来没有上限时一个挂起的源能把整轮检测堵死；到点如实记 unreachable 并写一句人话 |
| `bookImportTimeoutMs`<br />`BOOK_IMPORT_TIMEOUT_MS`                | 20000（5000 ~ 120000）    | 下轮聚合 | 从 URL 导入书源仓库时抓取那份 JSON 的超时（默认 20 秒）。书源仓库动辄几 MB 挂在境外 CDN 上，20 秒仍失败就换加速前缀或改成本地粘贴导入                                                |
| `bookAccelHopsMax`<br />`BOOK_ACCEL_HOPS_MAX`                      | 2（`1` / `2` / `3`）      | 下轮聚合 | 直连失败时最多改走几个加速前缀重试（默认 2，与 RADIO 侧同口径）。每多一跳就多等一个超时 ⇒ 3 封顶；设 1 = 只试直连，最快但最容易把「只是没挂代理」的书源判成不可达                                      |
| `bookCheckStaleMs`<br />`BOOK_CHECK_STALE_MS`                      | 900000（60000 ~ 3600000） | 下轮聚合 | 检测状态停在「检测中」超过这个时间（默认 15 分钟）就自救为「上一轮已中断」并显示停在 N/M。防止某个源挂住或进程重启后，页面永远显示「检测中 987/1014」且刷新也一样                                       |
| `radioFetchTimeoutFloorMs`<br />`RADIO_FETCH_TIMEOUT_FLOOR_MS`     | 15000（5000 ~ 60000）     | 下轮聚合 | 抓单个 RADIO 源的超时下限（默认 15 秒）。实际超时 = max(全局抓取超时, 这个下限)；播放列表常挂跨国 CDN，只按全局 5 秒会把慢源误判成抓取失败                                             |
| `scrapeTimeoutMs`<br />`SCRAPE_TIMEOUT_MS`                         | 20000（5000 ~ 60000）     | 下轮聚合 | 抓取 TVBox 源列表页 / MacCMS 资源站接口时**每一页**的超时（默认 20 秒）。列表页常挂在境外且体量大；调小会让第 2 页之后的分页静默变空（当作没有更多源）                                       |

### 4.3 传输与压缩（transport）

| 参数（key / 环境变量）                               | 默认 · 范围             | 生效 | 说明 · 推荐                                                                                                                                          |
| -------------------------------------------- | ------------------- | -- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `fallbackProxyUrl`<br />`FALLBACK_PROXY_URL` | 空                   | 重启 | 所有出站请求的兜底代理。留空 = 关闭（直连）。支持 `http://host:port` / `https://host:port` / `socks5://host:port`。设置后聚合抓取、直播验活、RADIO 探测、书源检测等全部走该代理 **推荐：按需（境外源多时填代理）** |
| `compressUi`<br />`COMPRESS_UI`              | true（true / false）  | 即时 | 对 /status、/admin、配置编辑器、构建器等浏览器页面启用 gzip/br（浏览器均支持；不影响 APP 产物接口） **推荐：保持 true**                                                                   |
| `compressUiBr`<br />`COMPRESS_UI_BR`         | true（true / false）  | 即时 | 客户端声明 br 时优先用 Brotli（比 gzip 再小约 25%）；仅浏览器页面启用，APP 产物接口不会发 br **推荐：保持 true**                                                                      |
| `compressAdminApi`<br />`COMPRESS_ADMIN_API` | true（true / false）  | 即时 | 浏览器 fetch 的管理/看板 JSON 启用 gzip（单响应上限 2MB）；APP 产物接口（/、/index.json、/api/:key、/live/:key 等）不受此开关影响，保持明文 **推荐：保持 true**                               |
| `compressMinBytes`<br />`COMPRESS_MIN_BYTES` | 1024（256 ~ 1048576） | 即时 | 响应体小于该值不压缩（避免越压越大与浪费 CPU）                                                                                                                        |


### 4.4 界面、收藏、日志与更新（ui）

#### 日志落盘

| 参数（key / 环境变量）                              | 默认 · 范围                                     | 生效 | 说明 · 推荐                                                                             |
| ------------------------------------------- | ------------------------------------------- | -- | ----------------------------------------------------------------------------------- |
| `logFileEnabled`<br />`LOG_FILE_ENABLED`    | false（true / false）                         | 重启 | 把实时日志同时写入 data/logs/YYYY-MM-DD.log（默认关；开启后按天滚动 + 单天上限 + 保留天数） **推荐：false；排障时 true** |
| `logFileMaxMB`<br />`LOG_FILE_MAX_MB`       | 20（1 ~ 500）                                 | 重启 | 单天文件超过该大小后停止写入并留一条截断标记（刻意不做多文件轮转，以保住「按天」语义）                                         |
| `logFileKeepDays`<br />`LOG_FILE_KEEP_DAYS` | 7（1 ~ 90）                                   | 重启 | 启动时清理更早的日志文件（仅当开启落盘时）                                                               |
| `logFileLevel`<br />`LOG_FILE_LEVEL`        | `info`（`debug` / `info` / `warn` / `error`） | 重启 | 写入日志文件的最低严重级（info=信息及以上；调 warn/error 只留告警与错误，减磁盘噪声）。security 恒落。实时日志面板不受影响。         |

#### 界面 / 收藏 / 更新检查

| 参数（key / 环境变量）                                                | 默认 · 范围                      | 生效 | 说明 · 推荐                                                                                                                         |
| ------------------------------------------------------------- | ---------------------------- | -- | ------------------------------------------------------------------------------------------------------------------------------- |
| `treeSearchHitLimit`<br />`TREE_SEARCH_HIT_LIMIT`             | 100（10 ~ 1000）               | 即时 | TVBOX 源树内搜索最多显示多少个命中站点；超出部分不显示，提示里如实显示「还有 N 个未显示，缩小关键词」。默认 100。                                                                 |
| `treeSearchDebounceMs`<br />`TREE_SEARCH_DEBOUNCE_MS`         | 200（0 ~ 2000）                | 即时 | TVBOX 源列表顶部筛选框输入后的防抖延迟；0 = 不防抖（每次按键立即筛选）。默认 200ms。                                                                              |
| `treeSearchAncestorOnly`<br />`TREE_SEARCH_ANCESTOR_ONLY`     | true（true / false）           | 即时 | 开 = 命中源只显示命中站点 + 到顶层根的祖先路径（未命中的兄弟节点不显示），并高亮命中站点；关 = 退回命中源整树展开（不裁剪、不高亮，提示按完整命中数显示、不追加未显示数）。默认开。                                  |
| `booksManualImport`<br />`BOOKS_MANUAL_IMPORT`                | true（true / false）           | 即时 | 在 BOOK 页把「手动导入」组置顶，组内提供「名称 + 书源 JSON/地址」添加表单。默认开（关闭时保持原顺序、不显示表单）。🔴 首屏**不**替你把这一组展开（我的收藏默认不要展开）：要看组里的条目或表单，点组头箭头或「全部展开」。        |
| `tvboxFavorites`<br />`TVBOX_FAVORITES`                       | true（true / false）           | 即时 | 在 TVBOX 页显示「我的收藏」块（容器不可删除，条目可增改删）。关闭只隐藏界面：收藏的站点仍参与聚合；要停用请用层级拉黑。                                                                 |
| `favOnlyProductTvbox`<br />`FAV_ONLY_PRODUCT_TVBOX`           | false（true / false）          | 即时 | 产物只输出「我的收藏」里的站点，其余站点全部不进产物。默认关（产物 = 全量 + 收藏置顶保底）。                                                                               |
| `favOnlyProductLive`<br />`FAV_ONLY_PRODUCT_LIVE`             | false（true / false）          | 即时 | 直播产物只输出「我的收藏」里的台/线路，其余直播源全部不进产物。默认关。                                                                                            |
| `favOnlyProductRadio`<br />`FAV_ONLY_PRODUCT_RADIO`           | false（true / false）          | 即时 | RADIO 三份产物（/radio.txt /radio.m3u /radio.json）只输出「我的收藏」里的台，其余台全部不进产物。默认关。                                                        |
| `favOnlyProductBooks`<br />`FAV_ONLY_PRODUCT_BOOKS`           | false（true / false）          | 即时 | /book-sources.json 只输出「我的收藏」里的书源，其余书源全部不进产物。默认关。                                                                                |
| `booksFavorites`<br />`BOOKS_FAVORITES`                       | true（true / false）           | 即时 | 在 BOOK 页显示「我的收藏（手动导入）」组（容器不可删除，条目可改可删）。关闭只隐藏这一组：组里的书源仍参与书源产物；要停用请用行菜单里的拉黑。添加表单另见「BOOK 手动导入面板」。                                  |
| `radioFavorites`<br />`RADIO_FAVORITES`                       | true（true / false）           | 即时 | 在 RADIO 页显示「我的收藏库」块（容器不可删除，组/台可增改删）。关闭只隐藏界面：库里的台仍参与聚合产物；要停用请用台/组/源三层拉黑。                                                         |
| `liveFavorites`<br />`LIVE_FAVORITES`                         | true（true / false）           | 即时 | 在 LIVE 页显示「我的收藏」块（容器不可删除，条目可增改删）。关闭只隐藏界面：收藏的线路仍参与聚合；要停用请用层级拉黑。                                                                  |
| `favUploadTvbox`<br />`FAV_UPLOAD_TVBOX`                      | false（true / false）          | 即时 | 开启后，TVBOX 页「我的收藏」可上传本地清单：同地址的更新名字、新地址的加入独立收藏库，不会删除，也不改产物排序。关闭时服务端直接 403。                                                        |
| `favUploadLive`<br />`FAV_UPLOAD_LIVE`                        | false（true / false）          | 即时 | 开启后，LIVE 页「我的收藏」可上传本地清单：同地址的更新名字、新地址的加入收藏，不会删除。关闭时服务端直接 403。                                                                    |
| `favUploadRadio`<br />`FAV_UPLOAD_RADIO`                      | false（true / false）          | 即时 | 开启后，RADIO 页「我的收藏库」可上传本地清单：已有台只改名称与分组、新台加入收藏库（组不存在时连带建组），依赖行不动，不会删除。关闭时服务端直接 403。                                                |
| `favUploadBook`<br />`FAV_UPLOAD_BOOK`                        | false（true / false）          | 即时 | 开启后，BOOK 页「我的收藏」可上传本地书源：同地址的更新名字与规则正文（改名也收）、新地址的加入收藏，启用状态/拉黑/检测读数不变，不会删除。关闭时服务端直接 403。                                          |
| `defaultLang`<br />`DEFAULT_LANG`                             | `auto`（`auto` / `zh` / `en`） | 即时 | 「未选择时」的界面语言。auto = 跟随浏览器语言（旧行为）；zh / en = 强制该语言。⚠️ 只影响**默认层** —— 用户在页面上点过语言开关（写入 localStorage）后，其选择**永远优先**，这里改不动他。 **推荐：auto** |
| `updateCheckEnabled`<br />`UPDATE_CHECK_ENABLED`              | true（true / false）           | 即时 | 打开后台页时自动查新版本（结果缓存）。默认开：每次打开后台即查，失败静默不打扰；手动「检查更新」恒可用。 **推荐：true**                                                                |
| `updateCheckIntervalHours`<br />`UPDATE_CHECK_INTERVAL_HOURS` | 12（1 ~ 168）                  | 即时 | 自动检查的缓存有效期，默认 12 小时。失败不写缓存，下次会重试。 **推荐：12**                                                                                     |


### 4.5 安全与过滤（guard）

#### 4.5.1 访问控制、鉴权与签名

| 参数（key / 环境变量）                                               | 默认 · 范围              | 生效   | 说明 · 推荐                                                                                                                                                                                                                                                |
| ------------------------------------------------------------ | -------------------- | ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `blockPrivate`<br />`BLOCK_PRIVATE`                          | true（true / false）   | 即时   | 拒绝 127.x / 192.168.x / localhost / file: 等源 **推荐：保持 true（安全）；仅自用本地代理才关**                                                                                                                                                                               |
| `netguardFakeipAllow`<br />`NETGUARD_FAKEIP_ALLOW`           | true（true / false）   | 即时   | OpenClash/Clash 在 fake-ip 模式下会把所有域名解析成 198.18.0.0/15（IPv6 fc00::/18）假地址，导致私网防护把全部出站目标误杀。开启后：仅当某域名的**全部**解析记录都落在这些段时视为「代理假答」放行（真实连接由代理完成）；与真实内网混合时仍拦截。默认开（透明代理环境即开即用）；不用 fake-ip 的部署在这里关掉即可。                                                            |
| `ipFamilyPolicy`<br />`IP_FAMILY_POLICY`                     | 0（`0` / `1` / `2`）   | 即时   | 按地址族过滤源/线路/LIVE/仓库/站点/频道/组；字面量 IP 直接判，域名按 A/AAAA 解析缓存判（双栈/无证据不拦）                                                                                                                                                                                       |
| `liveInnerIpFamilyFilter`<br />`LIVE_INNER_IP_FAMILY_FILTER` | 1（`0` / `1`）         | 下轮聚合 | 逐条合并树频道 URL 判地址族：整台全被剔则不进树，有其它族备选则只剔该条。依赖上方总闸（总闸=全开时本键无事可做）                                                                                                                                                                                            |
| `adminIpWhitelist`<br />`ADMIN_IP_WHITELIST`                 | 空                    | 即时   | 逗号/空格/换行分隔的 IP 或 CIDR（如 192.168.1.0/24, 10.0.0.5）；留空 = 不限制。仅对 /admin 及其子路径生效（登录页与全部管理接口）；回环地址始终放行。判定用「解析后的客户端 IP」：直连为准，仅可信代理（本机 + TRUSTED_PROXIES）才采信 X-Forwarded-For 第一跳。 **推荐：留空或 192.168.1.0/24；Docker 宿主机访问需补 172.16.0.0/12**                      |
| `productIpWhitelist`<br />`PRODUCT_IP_WHITELIST`             | 空                    | 即时   | 逗号/空格/换行分隔的 IP 或 CIDR；留空 = 关闭（不限制）。开启后只允许名单内地址读取公开产物（/、/index.json、/live-config、/live.json、/radio.txt、/radio.m3u、/radio.json、/book-sources.json、/v/:viewKey...、/notice.json），其余 403。⚠️ 风险：盒子 / 播放器或动态 IP 用户会被直接拒掉，托管给他人使用通常不建议开启；回环地址始终放行。 **推荐：建议留空** |
| `authFailLimit`<br />`AUTH_FAIL_LIMIT`                       | 5（1 ~ 20）            | 即时   | 时间窗口内累计多少次「登录表单提交失败」（doLogin verify 带 X-Login-Attempt: 1 标记；默认 5）就触发锁定。页面并发请求 / 脚本误用死 token 的失败走下一颗（authApiFailLimit，默认 50）。成功登录立即清零。调大 = 对自己手滑更宽容；调小 = 对爆破更狠。 **推荐：5**                                                                                |
| `authFailWindowMs`<br />`AUTH_FAIL_WINDOW_MS`                | 30000（5000 ~ 600000） | 即时   | 失败次数的统计窗口（默认 30000 = 30 秒）：窗口外的旧失败自动滑出，不与新一轮累计。原口径是「连续失败」（无时间窗）—— 加窗后，隔几分钟各错一次不再累计触发。                                                                                                                                                                  |
| `authLockMs`<br />`AUTH_LOCK_MS`                             | 30000（5000 ~ 600000） | 即时   | 触发锁定后的封禁时长（默认 30000 = 30 秒）：期间带错凭证的请求一律 401（前端显示倒计时并全禁输入），锁满自动解锁、不延长。                                                                                                                                                                                  |
| `authApiFailLimit`<br />`AUTH_API_FAIL_LIMIT`                | 50（1 ~ 500）          | 即时   | 非登录表单的带凭证失败（页面并发请求 / 脚本误用死 token）单独一桶，默认 50 次才锁 —— 正常使用永远撞不到，只有持续锤 API 才锁。登录表单提交失败走上一颗（authFailLimit，默认 5）。                                                                                                                                            |
| `signedUrlEnabled`<br />`SIGNED_URL_ENABLED`                 | false（true / false）  | 即时   | 开启后 /index.json 等产物端点需要带 HMAC 签名（?token=xxx\&exp=时间戳）才能访问，防止陌生人直接拿到产物。关闭则默认所有人完全访问。开启后可在下方生成签名链接 **推荐：按需；公网暴露建议开**                                                                                                                                     |
| `signedUrlExpiry`<br />`SIGNED_URL_EXPIRY`                   | 604800（60 ~ 7776000） | 即时   | 签名 URL 的有效时长（秒）。默认 604800 = 7 天。最小 60 秒，最大 90 天。改后已生成的旧链接仍按旧有效期走，新链接按新值生成 **推荐：604800（7 天）**                                                                                                                                                           |
| `cleanLocalRefs`<br />`CLEAN_LOCAL_REFS`                     | true（true / false）   | 即时   | 移除 api/ext 指向 127.0.0.1 / localhost 的站点与直播（私有部署且自用代理时可关闭）                                                                                                                                                                                              |

#### 4.5.2 内容过滤与产物开关

| 参数（key / 环境变量）                                                       | 默认 · 范围                    | 生效   | 说明 · 推荐                                                                                                                                                                                                                                                                                                                                                   |
| -------------------------------------------------------------------- | -------------------------- | ---- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `siteFilterNoticeEnabled`<br />`SITE_FILTER_NOTICE`                  | true（true / false）         | 即时   | 识别并移除“公告位”站点：ext 指向告示图、name 含公众号/免费/贩卖等公告文案、纯免责长句（网盘工具类与可搜索站点豁免）                                                                                                                                                                                                                                                                                          |
| `activationEndpointFilterEnabled`<br />`ACTIVATION_ENDPOINT_FILTER`  | true（true / false）         | 即时   | 从产物剔除指向强制激活码弹窗端点的站点：api/jar/ext 命中内置精确表（124.223.214.31 / 47.96.82.41 任意端口），或 api 为公网裸 IPv4 且路径是 drpy2/.py 载荷形状（换 IP 也命中）。明细节 reason=activation-ip / activation-shape                                                                                                                                                                                      |
| `panPlaybackEnabled`<br />`PAN_PLAYBACK`                             | false（true / false）        | 即时   | 默认关：从产物剔除网盘类站点（api/ext 含 csp_ 网盘 spider 标识或真实网盘域名，不看名字——名字的音同替代对此无效；工具站保留）。开启后网盘站回到产物并维持既有公告豁免。明细节 reason=netdisk-playback **推荐：默认 false（要网盘站点再开）**                                                                                                                                                                                                       |
| `panPlaybackAutoBlacklist`<br />`PAN_PLAYBACK_AUTO_BLACKLIST`        | true（true / false）         | 下轮聚合 | 默认开，独立开关。网盘类播放开关停用时被剔除的站点，同时写进层级黑名单的站点层（来源标为「网盘站点」，可在黑名单页/源行/树头看到，也可手动解黑）。只影响可见性与人工解黑，不改变剔除行为；豁免站不剔也不写。关闭后照旧剔除，但不再留下黑名单条目                                                                                                                                                                                                                                 |
| `noticeAutoBlacklist`<br />`NOTICE_AUTO_BLACKLIST`                   | true（true / false）         | 下轮聚合 | 默认开，独立开关。公告词表/告示图/免责长句三信号命中而剔出产物的站点，同时写进层级黑名单的站点层（来源标为「公告站点」，可在黑名单页/源行/树头看到，也可手动解黑）。只影响可见性与人工解黑，不改变剔除行为；豁免站不剔也不写。字面嫌疑（未命中词表）不走这颗闸，只在树上打角标                                                                                                                                                                                                                 |
| `publicSafeEnabled`<br />`PUBLIC_SAFE_ENABLED`                       | false（true / false）        | 即时   | 默认关。打开后公开播放页只展示管理员标记为「公开可见」的源，未标记的全部隐藏。关闭则公开页走全量（当前行为） **推荐：默认 false（公开页只展示指定源时开）**                                                                                                                                                                                                                                                                       |
| `panLoginMarkEnabled`<br />`PAN_LOGIN_MARK`                          | true（true / false）         | 即时   | 聚合时给站点判定「是不是打开内容要先扫码登录/设置 cookies」，结果只写进后台标记与过滤审查明细，**不剔除、不拉黑**。判定以**实测**为主：真访问站点里的一个资源，读它返回的提示；结构字段（载荷引用登录凭证 / 播放落在网盘）只当**辅导依据**。每条标记都写明它是「实测命中」「结构判定·未实测」还是「未验证」，三档不合并。关掉后不再产出这份标记（历史标记随下一轮聚合清空）                                                                                                                                                        |
| `panLoginJarScan`<br />`PAN_LOGIN_JAR_SCAN`                          | true（true / false）         | 即时   | 开启后对 spider(JAR) 站点**读取本地已缓存的配置包**里的文字，看它是否写着扫码登录 / 设置 cookies。零网络请求（绝不为取证去下载包），结果只作为**依据**显示在标记明细里，**不参与判定、不参与拉黑**——包里有这句话只证明配置这么写，不等于这次访问真撞了墙。一轮最多读 80 个包、64 MB（现网 143 个命中包合计 121 MB），排到预算之外的站会明写「预算已用满、这一包没读到」，不会写成「包里没有提示」；包不在缓存、缓存里存的是下载失败的错误页、包超单包体积上限，各写各的原因。一个配置包常被很多站共用（现网最多 97 站共摊同一个包），所以依据行会带上「同包 N 站共摊」——它是包级依据，不是这一站自己的证据。关掉后 JAR 站的依据列少这一行 |
| `panLoginOutboundVerify`<br />`PAN_LOGIN_OUTBOUND_VERIFY`            | false（true / false）        | 下轮聚合 | 默认关。开启后聚合会**真的**逐站走一遍「首屏 → 分类 → 某个资源详情」，读返回体里的扫码登录 / 设置 cookies 提示（同一把出站门控、同一份超时、同一套请求拼装）。这是新增的批量外呼，只在明确接受外呼时开启。spider(JAR) 站改走它的采集接口；接口没有返回可解析内容时记「采集路径未走通」，只有这一类站允许用结构字段定成「结构判定·未实测」。只读到列表页、取不到资源的一律记「未验证」，**不算干净**                                                                                                                                     |
| `panLoginVerifyScope`<br />`PAN_LOGIN_VERIFY_SCOPE`                  | `static`（`static` / `all`） | 下轮聚合 | 只在「外呼验证」开启时生效。仅结构依据命中的站 = 便宜，逐站把已有推断升级成实测（默认）；全部站点 = 扫描整个产物，能扫出结构字段看不出的墙，但按产物顺序抽到上限为止（未验的站点在明细里显式标「未验证」，不算干净）                                                                                                                                                                                                                                             |
| `panLoginVerifyLimit`<br />`PAN_LOGIN_VERIFY_LIMIT`                  | 200（0 ~ 5000）              | 下轮聚合 | 一轮聚合最多验多少站。候选超出即截断，日志与明细都记「被上限截断 N 站」。每站最多三次请求（首屏 / 分类 / 详情，命中提示就早停），所以上限 200 的实际外呼是数百次量级。配 0 = 本轮一站都不验（与关掉验证等效，但保留候选计数读数）                                                                                                                                                                                                                                |
| `panLoginAutoBlacklist`<br />`PAN_LOGIN_AUTO_BLACKLIST`              | false（true / false）        | 下轮聚合 | 默认关。开启后把**实测命中**的站点写进层级黑名单（站点层，可见 / 可手动解黑 / 来源标注为网盘登录）：只认真外呼拿到返回体并命中提示的那批。结构推断、未验证、「只到列表页」都不在这一档里 —— 验证过的事实才配自动写权限。解黑只能手动（判据是启发式，不自动解除）                                                                                                                                                                                                                   |
| `panLoginStaticAutoBlacklist`<br />`PAN_LOGIN_STATIC_AUTO_BLACKLIST` | false（true / false）        | 下轮聚合 | 默认关，且是**单独一颗闸**：只作用于「结构判定·未实测」那批站点（原理上只有 spider(JAR) 站会落到这一档，因为服务端走不通它的采集接口又没有客户端可跑）。推断错了不该有不可逆后果，所以想按推断拉黑必须另外同意这一次。非 JAR 站的字面推断不构成判定，这一档对它们不生效；解黑同样只能手动                                                                                                                                                                                                  |
| `tvboxLiveTransplant`<br />`TVBOX_LIVE_TRANSPLANT`                   | true（true / false）         | 下轮聚合 | 聚合时把 TVBox 配置内嵌的直播源登记进 LIVE TAB 的源注册表（按 URL 幂等：不重复、已禁用的绝不复活、名字/权重一字不改；拉黑状态不受影响）。要停用某个内嵌源，去 LIVE TAB 源列表里关它即可，下一轮聚合起不再抓取 **推荐：保持 true**                                                                                                                                                                                                                    |
| `sourceNameSuffixEnabled`<br />`SOURCE_NAME_SUFFIX`                  | true（true / false）         | 即时   | 按「站点 → 所属源」映射，把站点名末尾的「线路名」统一为当前源名（无后缀则追加）。关掉后站点名完全保持上游原样（后台改名将不再反映到客户端） **推荐：保持 true**                                                                                                                                                                                                                                                                    |
| `simplifyNamesEnabled`<br />`SIMPLIFY_NAMES`                         | false（true / false）        | 即时   | 客户端产物里的站点名 / 直播分组名 / 台名，去掉图标与装饰符号（可选截断），缓解小屏设备名字被截断看不到全部。默认关：会丢失原显示的辨识度。后台 TAB 的展示名不受影响 **推荐：默认 false（小屏设备可开）**                                                                                                                                                                                                                                           |
| `simplifyStripSymbols`<br />`SIMPLIFY_STRIP_SYMBOLS`                 | true（true / false）         | 即时   | 删除 emoji、制表符（┃）、几何图形（◆●★）等装饰字符。数字与 CCTV6 / 4K 这类名字不受影响；若过滤后名字变空则自动保留原名                                                                                                                                                                                                                                                                                    |
| `simplifyNameMaxChars`<br />`SIMPLIFY_NAME_MAX_CHARS`                | 0（0 ~ 40）                  | 即时   | 超过该长度（按字符计）的名字截断并加省略号；0 = 不截断。去符号只能短一两个字符，小屏问题的真正解法是这一步                                                                                                                                                                                                                                                                                                   |
| `favOnlyProductTvbox`<br />`FAV_ONLY_PRODUCT_TVBOX`                  | false（true / false）        | 即时   | 产物只输出「我的收藏」里的站点，其余站点全部不进产物。默认关（产物 = 全量 + 收藏置顶保底）。                                                                                                                                                                                                                                                                                                         |
| `favOnlyProductLive`<br />`FAV_ONLY_PRODUCT_LIVE`                    | false（true / false）        | 即时   | 直播产物只输出「我的收藏」里的台/线路，其余直播源全部不进产物。默认关。                                                                                                                                                                                                                                                                                                                      |
| `favOnlyProductRadio`<br />`FAV_ONLY_PRODUCT_RADIO`                  | false（true / false）        | 即时   | RADIO 三份产物（/radio.txt /radio.m3u /radio.json）只输出「我的收藏」里的台，其余台全部不进产物。默认关。                                                                                                                                                                                                                                                                                  |
| `favOnlyProductBooks`<br />`FAV_ONLY_PRODUCT_BOOKS`                  | false（true / false）        | 即时   | /book-sources.json 只输出「我的收藏」里的书源，其余书源全部不进产物。默认关。                                                                                                                                                                                                                                                                                                          |
| `ruleBlacklistWrite`<br />`RULE_BLACKLIST_WRITE`                     | false（true / false）        | 下轮聚合 | 站点被「屏蔽规则」（正则或关键字）命中时，除即时过滤外**同时写入站点层层级黑名单**：带「自动 · 规则命中」来源标记、可在黑名单页逐条查看与解黑（解黑会记为规则例外）。默认关闭 —— 一条贪心关键字能把半个产物刷进列表。                                                                                                                                                                                                                                          |
| `ruleBlacklistBatchMax`<br />`RULE_BLACKLIST_BATCH_MAX`              | 20（0 ~ 200）                | 下轮聚合 | 每轮聚合/重建最多把多少条规则命中项写入层级黑名单（防一条贪心规则一次性刷满列表）。**设为 0 表示「本轮不写」**（临时停写但仍保留可见性口径，日志会留痕）。                                                                                                                                                                                                                                                                         |
| `siteProductWindowKeep`<br />`SITE_PRODUCT_WINDOW_KEEP`              | true（true / false）         | 下轮聚合 | 站点本轮探测确定性失败（404/空/错误）时，若它最近 N 次探测的可用占比仍不低于「线路自动拉黑健康度下限」，仍留在产物里（名字后标 [窗口 X/N]），不因一次聚合失败就把昨天还能看的站点清掉。窗口大小共用「健康度采样窗口」，阈值共用线路那一颗（与自动拉黑同一把尺，防「这轮留、下轮黑」抖跳）。关掉 = 回到单轮失败即剔除                                                                                                                                                                                       |
| `standbySpeedMs`<br />`STANDBY_SPEED_MS`                             | 5000（1000 ~ 60000）         | 下轮聚合 | 站点可用（探测通过）但单次探测耗时 ≥ 此值（默认 5000ms）即「留作候补」：不进本轮产物，登记行与层级树全保留，下轮变快**自动回产物**（恢复无状态，每轮现算）。与窗口健康度过滤（siteProductWindowKeep / lineAutoBlacklistHealth）各管半边：慢站走这条、窗口占比低走那条。设大 = 更少站进候补；调小 = 更严。                                                                                                                                                                    |
| `tvboxEmptyAutoBlacklistEnabled`<br />`TVBOX_EMPTY_AUTO_BLACKLIST`   | true（true / false）         | 下轮聚合 | 抓取成功、结构合法、但**整条配置解析出 0 个站点**的 TVBOX 线路/单层源，自动写入层级黑名单（来源标「自动 · 零站点」，黑名单页可逐条解除）。零站点对产物本就没有贡献 ⇒ 关掉的是噪音不是内容；下一轮它若有自有产出，级联重估会**自动解除**这条。全部命中去重（dup）**不算空**；多仓壳（ok_multi）**不判空** —— 壳下零子源分不清是「storeHouse 真为空」还是「深度上限未展开」，自动写权限不许猜。                                                                                                                              |

#### 4.5.3 自动拉黑、巡查与自愈

| 参数（key / 环境变量）                                                                   | 默认 · 范围                              | 生效   | 说明 · 推荐                                                                                                                                                                                                                                                                                                                                                                                                             |
| -------------------------------------------------------------------------------- | ------------------------------------ | ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `aggStaleReset`<br />`AGG_STALE_RESET`                                           | false（true / false）                  | 下轮聚合 | 聚合超过 max(总预算×1.5, 30分钟) 仍未结束时，除记 error / 操作日志外，额外复位互斥位使下一轮能跑（默认关：只报告不复位，避免与可能仍在后台跑的原任务并行）                                                                                                                                                                                                                                                                                                                           |
| `channelProbeSamples`<br />`CHANNEL_PROBE_SAMPLES`                               | 1（1 ~ 3）                             | 下轮聚合 | 每个 URL 先后测几次取中位数（抗抖动）；1 = 单次（默认），2/3 = 多次采样                                                                                                                                                                                                                                                                                                                                                                         |
| `strictSniff`<br />`STRICT_SNIFF`                                                | true（true / false）                   | 下轮聚合 | 拒绝不是 TVBox 配置的 JSON（网页伪装、字典等） **推荐：保持 true**                                                                                                                                                                                                                                                                                                                                                                        |
| `jarPrefetch`<br />`JAR_PREFETCH`                                                | true（true / false）                   | 下轮聚合 | 聚合完成后把最终配置引用的 JAR 预下载到本地缓存，客户端首次请求免等待                                                                                                                                                                                                                                                                                                                                                                               |
| `jarCacheMaxMb`<br />`JAR_CACHE_MAX_MB`                                          | 512（0 ~ 8192）                        | 下轮聚合 | data/jars 的硬上界，超出后按最旧先删「已不再被引用且满 3 天」的缓存；0 = 不设上限（只靠 30 天宽限期回收） **推荐：512；N1 256**                                                                                                                                                                                                                                                                                                                                   |
| `liveBodyMaxMb`<br />`LIVE_BODY_MAX_MB`                                          | 64（1 ~ 256）                          | 下轮聚合 | 单个直播列表正文允许下载的最大体积，超过即判该源失败；低配设备建议 8~~16（峰值内存≈本值×直播下载并发） \*\*推荐：64；N1 4~~16\*\*                                                                                                                                                                                                                                                                                                                                      |
| `liveIndexMode`<br />`LIVE_INDEX_MODE`                                           | `auto`（`auto` / `full` / `lazy`）     | 下轮聚合 | 公开播放页 LIVE 列表的索引驻留方式：auto=按设备规格自动（内存<4GB 的低配档走懒解析，其余全量索引）；full=全量索引常驻（真树约 +285MB RSS，好设备才扛得住）；lazy=按组懒解析+组级 LRU（常驻只有计数与少数组，老设备/N1 用）。三种模式列表内容与随机语义完全一致，只差内存与首次建列耗时 **推荐：auto（低内存自动 lazy）**                                                                                                                                                                                                                          |
| `liveLazyGroupMax`<br />`LIVE_LAZY_GROUP_MAX`                                    | 6（1 ~ 64）                            | 下轮聚合 | 播放页直播索引=按组懒解析 时，允许驻留的组级迷你索引个数（LRU 淘汰最久未用的）；调大=多组间切换更快、多占内存，调小=更省。只影响 lazy 档，改后即时生效无需重启                                                                                                                                                                                                                                                                                                                              |
| `retryBackoff`<br />`RETRY_BACKOFF`                                              | true（true / false）                   | 下轮聚合 | 抓取失败按重试延迟序列退避重试 **推荐：保持 true**                                                                                                                                                                                                                                                                                                                                                                                      |
| `retryDelaysMs`<br />`RETRY_DELAYS_MS`                                           | `5000,10000,20000`                   | 下轮聚合 | 逗号分隔，1-4 段，如 5000,10000,20000                                                                                                                                                                                                                                                                                                                                                                                       |
| `maccmsRetryDelayMs`<br />`MACCMS_RETRY_DELAY_MS`                                | 700（0 ~ 10000）                       | 下轮聚合 | Step1.5 批量验活失败后的单次短退避；0 = 立即重试。仅在「失败退避重试」开启时生效                                                                                                                                                                                                                                                                                                                                                                      |
| `maccmsRetryBudgetMs`<br />`MACCMS_RETRY_BUDGET_MS`                              | 5000（0 ~ 60000）                      | 下轮聚合 | Step1.5 整轮的额外等待上限：预算耗尽后不再重试（0 = 不重试）                                                                                                                                                                                                                                                                                                                                                                                |
| `retryOnlyKnownGood`<br />`RETRY_ONLY_KNOWN_GOOD`                                | true（true / false）                   | 下轮聚合 | 从未成功过的源本轮只试 1 次、不做退避重试（可省下聚合耗时的一半以上）。只影响「退避重试」——同一轮内的双 UA / 加速前缀 / 代理回退不受影响；用户手动「抓树」也仍然会重试。关闭则对所有失败源一律退避重试 **推荐：保持 true**                                                                                                                                                                                                                                                                                           |
| `maxMultiRepoDepth`<br />`MAX_MULTI_REPO_DEPTH`                                  | 3（`1` / `2` / `3` / `4` / `5` / `6`） | 下轮聚合 | 多仓索引 JSON 递归展开的最大层数                                                                                                                                                                                                                                                                                                                                                                                                 |
| `siteAutoBlacklistHealth`<br />`SITE_AUTO_BLACKLIST_HEALTH`                      | 30（0 ~ 100）                          | 下轮聚合 | TVBOX 站点滚动窗口可用占比低于此值自动拉黑（写层级黑名单 site 层；窗口须满才判；0=永不拉黑） **推荐：30（保守 20）**                                                                                                                                                                                                                                                                                                                                              |
| `autoCleanBatchMax`<br />`AUTO_CLEAN_BATCH_MAX`                                  | 5（1 ~ 50）                            | 下轮聚合 | 每轮聚合按窗口阈值自动拉黑站点的最大数量（判据为滚动窗口可用占比，不再数连续失败）                                                                                                                                                                                                                                                                                                                                                                           |
| `siteProbeSuspectMinSamples`<br />`SITE_PROBE_SUSPECT_MIN_SAMPLES`               | 10（1 ~ 1000）                         | 下轮聚合 | 一轮探测里至少这么多个站点参与、且成功率低于 10% 才判「疑似断网」（此时不写 0 窗、跳过站点自动拉黑）。默认 10；站点总数不到 10 的实例请把这里调到不超过你的站点数，否则真断网时会被当成样本不足而照写 0 窗                                                                                                                                                                                                                                                                                                      |
| `patrolSiteProbeBatchMax`<br />`PATROL_SITE_PROBE_BATCH_MAX`                     | 5（0 ~ 50）                            | 下轮聚合 | 巡查（空闲轻量轮）站点段每轮探测几个站点（候选从聚合产物快照按游标轮转切片；0 = 站点段关闭）。超时/并发/预算复用聚合 Step 6 同键（siteTimeoutMs/siteProbeConcurrency/siteProbeBudgetMs），与聚合轮分开计额 **推荐：0（关巡查）或 5**                                                                                                                                                                                                                                                             |
| `sitePatrolAutoBlacklistBatchMax`<br />`SITE_PATROL_AUTO_BLACKLIST_BATCH_MAX`    | 1（0 ~ 50）                            | 下轮聚合 | 巡查站点段顺带按窗口阈值自动拉黑站点的每轮上限，与聚合轮 autoCleanBatchMax 分开计额（巡查读数来自轻量切片，比聚合轮保守）；0 = 巡查轮只记窗不判黑                                                                                                                                                                                                                                                                                                                                |
| `lineAutoBlacklistHealth`<br />`LINE_AUTO_BLACKLIST_HEALTH`                      | 30（5 ~ 90）                           | 下轮聚合 | 线路**最近 N 次探测**的可用占比低于此值才自动拉黑（默认 30；N =「健康度采样窗口」默认 10；窗口没满一律不判，最近一次失败但占比够的线路照常保留）                                                                                                                                                                                                                                                                                                                                    |
| `registryDeadSourceAttempts`<br />`REGISTRY_DEAD_SOURCE_ATTEMPTS`                | 30（0 ~ 200）                          | 下轮聚合 | 登记表族（TVBOX 线路/LIVE/MACCMS 源）从未成功且累计尝试达到此值 ⇒ 直接判黑（P-3 首成功开窗的兜底出口；0 = 关闭兜底，从未成功的源只能人工处理）                                                                                                                                                                                                                                                                                                                              |
| `healthWindowSize`<br />`HEALTH_WINDOW_SIZE`                                     | 10（3 ~ 50）                           | 下轮聚合 | 自动拉黑只看**最近 N 次**探测（N = 本项）：窗口没满一律不判（既不进分子也不进分母）；窗口满后，**窗口内可用占比**低于对应阈值才拉黑。默认 10 ⇒ 这不是「连续 10 次都失败」：10 次里只剩 2 次可用（20%）就已经低于 30% 那条线；反过来最近一次失败但占比够的照常保留。窗口就存在读数自己身上，四处各一份：直播 = 频道测速缓存、RADIO 台/组 = RADIO 台级测速缓存、RADIO 源 = RADIO 源登记表、书源 = 书源登记表                                                                                                                                                                         |
| `lineAutoBlacklistBatchMax`<br />`LINE_AUTO_BLACKLIST_BATCH_MAX`                 | 5（1 ~ 50）                            | 下轮聚合 | 每轮聚合自动拉黑线路的最大数量                                                                                                                                                                                                                                                                                                                                                                                                     |
| `liveAutoBlacklistEnabled`<br />`LIVE_AUTO_BLACKLIST`                            | true（true / false）                   | 下轮聚合 | 频道级测速完成后，**窗口可用占比**（一条地址最近 healthWindowSize 次探测里成功的比例）低于 liveAutoBlacklistHealth 的台（频道）/线路（组/源）自动拉黑（默认开启）                                                                                                                                                                                                                                                                                                           |
| `liveAutoBlacklistHealth`<br />`LIVE_AUTO_BLACKLIST_HEALTH`                      | 30（5 ~ 90）                           | 下轮聚合 | 一条地址最近 healthWindowSize 次（默认 10）探测的**窗口可用占比**低于此值即拉黑，默认 30%（需开启直播自动拉黑）。窗口没满的地址本轮不判（既不进分子也不进分母）；超时 / 连不上 / 被拦这一类抖动档失败整条剔除，不参与占比；没有窗口字段的旧读数才退回「最近一次」口径                                                                                                                                                                                                                                                                |
| `liveAutoBlacklistMinUrls`<br />`LIVE_AUTO_BLACKLIST_MIN_URLS`                   | 3（1 ~ 50）                            | 下轮聚合 | 台/组/源三层统一：一个对象名下至少要有这么多**窗口够格**的 URL（满 healthWindowSize 次，或没有窗口字段的旧读数）才参与判定，避免小样本误杀（台级按频道名全局生效，门槛过低会波及其它源的同名台；设 1 = 恢复旧行为）                                                                                                                                                                                                                                                                                          |
| `liveAutoBlacklistBatchMax`<br />`LIVE_AUTO_BLACKLIST_BATCH_MAX`                 | 5（1 ~ 50）                            | 下轮聚合 | 每轮频道测速后自动拉黑台/线路的最大数量（最差的优先）                                                                                                                                                                                                                                                                                                                                                                                         |
| `liveEmptyAutoBlacklistEnabled`<br />`LIVE_EMPTY_AUTO_BLACKLIST`                 | true（true / false）                   | 下轮聚合 | 直播源**下载成功且清单解析通过、但一条频道都没有**时，连续 liveEmptyAutoBlacklistStreak 轮如此才写入层级黑名单（源级，标「自动 · 直播源零台」）。默认开启 —— 一条命中就摘掉整个源、杀伤面比组级一条 deny 更大，觉得太狠可在设置里手动关闭。与「抓取失败」是两回事：失败的那一轮既不累计也不清零（未知不定罪）；名下的台全被黑名单剔掉的源**不算**空源（那是黑名单在起作用，不是源空）。单轮上限与台/线路共用 liveAutoBlacklistBatchMax，不另开第二份闸门。⚠️ 拉黑后的源不再被抓取、没有新读数 ⇒ 本档条目**不参与**迟滞自动解黑，只能在黑名单 TAB 手动解除或点操作日志那行的「撤回」                                                                            |
| `liveEmptyAutoBlacklistStreak`<br />`LIVE_EMPTY_AUTO_BLACKLIST_STREAK`           | 3（1 ~ 30）                            | 下轮聚合 | 连续多少轮「抓取解析成功但 0 个频道」才自动拉黑该直播源（默认 3；设 1 = 单轮即判，上游一次截断或半份文件就可能误杀）。中途只要有一轮解析出内容就归零，失败轮不推进也不归零                                                                                                                                                                                                                                                                                                                          |
| `radioAutoBlacklistEnabled`<br />`RADIO_AUTO_BLACKLIST`                          | true（true / false）                   | 下轮聚合 | RADIO 源刷新后，**窗口可用占比**（该源登记表最近 healthWindowSize 次抓取里成功的比例，默认 10）低于 radioAutoBlacklistHealth 且试过足够次数的源自动拉黑（默认开；每轮最多写 radioAutoBlacklistBatchMax 条，操作日志可撤回；行上「抓树」是只读探测，**不**跑本判定）。⚠️ 现在这颗**只管源级** —— 台级/组级各有自己的开关（radioAutoBlacklistChannelEnabled / radioAutoBlacklistGroupEnabled），因为组级一条会剔掉整组、杀伤面比源级之下的单条地址大得多）。源级条目**不参与**自动解黑（RADIO 源没有可信的健康读数通道，宁可不放行），只能在黑名单 TAB 手动解除                                           |
| `radioAutoBlacklistHealth`<br />`RADIO_AUTO_BLACKLIST_HEALTH`                    | 30（5 ~ 90）                           | 下轮聚合 | RADIO 三层共用这一颗百分比，默认 30%，口径都是**窗口可用占比**（最近 healthWindowSize 次里成功的比例，默认 10）：源级 = 该源登记表自己的窗口，满窗且占比低于此值才拉黑（源级没有旧读数兜底，攒不满一整个窗口的行永不判）；组级 = 该组名下**窗口够格的去重地址**里达标者的占比，低于此值即整组拉黑，另有一条硬规则「够格地址里一条达标都没有 ⇒ 不看阈值、不看样本闸直接拉组」；台级**不看这颗百分比定罪**，满窗仍不达标的地址还要失败性质属确定性档（HTTP 非 2xx / 返回内容不是音频流）才算坏。窗口没满的地址本轮不判（既不进分子也不进分母）；台/组级对没有窗口字段的旧读数退回「最近一次非失败即可达」；这一颗只管百分比，台级那把确定性档闸在 radioAutoBlacklistChannelEnabled 里说明                       |
| `radioAutoBlacklistMinAttempts`<br />`RADIO_AUTO_BLACKLIST_MIN_ATTEMPTS`         | 2（1 ~ 20）                            | 下轮聚合 | RADIO 源至少被抓取过这么多次才过样本闸，避免「刚登记、只抓过一次就失败」被当场拉黑（默认 2）。⚠️ 设 1 并不等于单样本即判定：源级真正的门槛是**窗口**（满 healthWindowSize 次，默认 10，才进判定），所以设 1 只是把这一道闸打开                                                                                                                                                                                                                                                                                |
| `radioAutoBlacklistBatchMax`<br />`RADIO_AUTO_BLACKLIST_BATCH_MAX`               | 3（1 ~ 50）                            | 下轮聚合 | 每轮 RADIO 自动拉黑最多写的条数，**源级 + 台级 + 组级三级共享这一份额度**（源级优先，最差的优先；设 0 由开关控制，本项最小 1）                                                                                                                                                                                                                                                                                                                                          |
| `radioAutoBlacklistPatrolBatchMax`<br />`RADIO_AUTO_BLACKLIST_PATROL_BATCH_MAX`  | 1（0 ~ 50）                            | 下轮聚合 | 巡查（空闲时的轻量轮）顺带跑的 RADIO 自动拉黑每轮最多写几条，与测速后的那轮**分开计额**：本项默认 1（测速轮 radioAutoBlacklistBatchMax 默认 3，巡查比它保守）；0 = 巡查轮不判，测速轮不受影响。判什么仍由 radioAutoBlacklistEnabled / radioAutoBlacklistChannelEnabled / radioAutoBlacklistGroupEnabled 三颗开关决定，判据与测速轮完全相同                                                                                                                                                                        |
| `patrolVerifyBlacklistBatchMax`<br />`PATROL_VERIFY_BLACKLIST_BATCH_MAX`         | 1（0 ~ 20）                            | 下轮聚合 | 巡查末尾对拉黑条目做轻量重探的每轮配额：只探「自动拉黑来源 + 非手动 + 非级联」且 id 是 URL 的条目（line/repo/source 层），按拉黑时间从早到晚取。探测与「重试」完全同口径（tvbox/maccms/live 三类源各自的单源探测），结果只写登记表证据（健康窗口/最近尝试时刻）——**绝不解黑**；解黑仍由每轮聚合开头的迟滞自动解黑（需连续健康天数）判定。默认 1（验的是你自己配置过的源，与 RADIO 段每轮刷新同性质）；0 = 关闭验黑。手动拉黑永不被自动机制触碰                                                                                                                                                          |
| `radioAutoBlacklistChannelEnabled`<br />`RADIO_AUTO_BLACKLIST_CHANNEL`           | true（true / false）                   | 下轮聚合 | 一条 RADIO 流地址的**全部原始写法**都要有 TTL 内读数、全部落在「窗口已满且窗口可用占比 < radioAutoBlacklistHealth」这一侧、且失败性质全属**确定性档**（HTTP 非 2xx / 返回内容不是音频流）时才拉黑这条地址（拉黑键 = 归一化后的流地址，与直播线路同键；默认开；超时 / 连不上 / 被拦属抖动，不判；每轮受 radioAutoBlacklistBatchMax 约束，操作日志可撤回）。这一层的条目属于**监测自动拉黑** ⇒ 开了 lineageAutoUnblacklistEnabled 后可被自动解黑                                                                                                                          |
| `radioAutoBlacklistGroupEnabled`<br />`RADIO_AUTO_BLACKLIST_GROUP`               | true（true / false）                   | 下轮聚合 | 某个 RADIO 分组名下**窗口够格的去重流地址**里，达标（窗口已满且窗口可用占比 ≥ radioAutoBlacklistHealth）者的占比低于该阈值、且够格地址数达到 radioAutoBlacklistMinUrls 时，整组拉黑；另有一条硬规则：够格地址里一条达标都没有（且至少有一条）⇒ 不看阈值、不看样本闸直接拉组（子全黑则父必黑）。默认开；组名是**跨源全局**生效的，所以只要该组名还出现在任何本轮取数失败或被禁用的 RADIO 源里，本轮就不判它。这一层的条目属于**监测自动拉黑** ⇒ 开了 lineageAutoUnblacklistEnabled 后可被自动解黑                                                                                                          |
| `radioAutoBlacklistMinUrls`<br />`RADIO_AUTO_BLACKLIST_MIN_URLS`                 | 3（1 ~ 50）                            | 下轮聚合 | 组级判定要求该组名下至少有这么多个**窗口够格**的去重流地址（满 healthWindowSize 次，或没有窗口字段的旧读数）才参与（默认 3，与直播侧 liveAutoBlacklistMinUrls 同值同语义）。⚠️ 台级**不用**这一项：实测 RADIO 2320 台里 2315 台（99.8%）只有 1 个地址，套这个门槛会让台级永远一条都不判 ⇒ 台级改用「该地址全部原始写法都是确定性不可达」当样本闸（见 radioAutoBlacklistChannelEnabled）                                                                                                                                                             |
| `radioEmptyAutoBlacklistEnabled`<br />`RADIO_EMPTY_AUTO_BLACKLIST`               | false（true / false）                  | 下轮聚合 | RADIO 源**正文读到了、但解析出 0 个台**（订阅文件为空，或正文不是可识别的播放列表 —— 两者都不产出，与「连不上/超时」分开计）时，连续 radioEmptyAutoBlacklistStreak 轮如此才写入层级黑名单（源级，标「自动 · RADIO 源零台」）。默认关闭（用户 2026-11-06 令「三类空源自动拉黑，默认关」）：源级一条 deny 摘掉该源全部 RADIO 台。两个刻意排除：自建收藏库空库**不算**（删掉最后一台是正常状态，同一口径）；识别而来的源（台由聚合按直播树维护）不判，拉黑它等于顺手拉黑一条直播源。抓取失败的那一轮既不累计也不清零（未知不定罪）。单轮上限与源/台/组三级共用 radioAutoBlacklistBatchMax。⚠️ 本档条目**不参与**自动解黑（与源级健康度那档同一边界）：只能在黑名单 TAB 手动解除或点操作日志那行的「撤回」 |
| `radioEmptyAutoBlacklistStreak`<br />`RADIO_EMPTY_AUTO_BLACKLIST_STREAK`         | 3（1 ~ 30）                            | 下轮聚合 | 连续多少轮「正文读到但解析出 0 个台」才自动拉黑该 RADIO 源（默认 3；设 1 = 单轮即判，一次限速页 / 半份文件就可能误杀）。只要有一轮解析出台就归零；抓取失败与「抓树」（只读探测）都不推进也不归零                                                                                                                                                                                                                                                                                                          |
| `bookAutoDisableEnabled`<br />`BOOK_AUTO_DISABLE`                                | true（true / false）                   | 下轮聚合 | 书源检测后，命中任一把尺的书源自动停用（enabled=false）：/book-sources.json 产物不再包含它，登记行与原始 JSON 保留，操作日志带快照可撤回。三把尺（都只看本轮测过的行，不追溯历史）：① 最近 healthWindowSize 次窗口满且可用占比低于 bookAutoDisableHealth；② 连续 bookAutoDisableEmptyStreak 轮「可达但正文空壳」（检测通过归零，未知轮不动）；③ 从未成功且累计尝试 ≥ registryDeadSourceAttempts（死源网，与线路域同一把尺）。单轮最多停用 bookAutoDisableBatchMax 条                                                                                               |
| `bookAutoDisableEmptyStreak`<br />`BOOK_AUTO_DISABLE_EMPTY_STREAK`               | 3（1 ~ 20）                            | 下轮聚合 | 连续这么多轮「搜索成功但正文是空壳」即自动停用该源。与窗口占比是两把不同的尺：前几轮全通、最近连续空壳这种新恶化会被占比摊平，只有这把尺抓得住。未知（连不上/限速/预算耗尽）既不加也不清零。                                                                                                                                                                                                                                                                                                                     |
| `bookAutoDisableHealth`<br />`BOOK_AUTO_DISABLE_HEALTH`                          | 30（5 ~ 90）                           | 下轮聚合 | 书源登记表最近 healthWindowSize 次（默认 10）检测的**窗口可用占比**低于此值即自动停用，出厂 30%（由旧「书源自动拉黑健康度下限」60 并入并改档；旧键 KV 残值不再读）。⚠️ 窗口没满一律不判 ⇒ 刚导入、一次没测通的书源不会被满窗 0% 定罪（窗口由首次成功开窗，pushSeededHealthSample）；登记表的 health 字段就是这个窗口占比（无窗口 = null = 未测），只用于「最差的优先」排序                                                                                                                                                                                    |
| `bookAutoDisableBatchMax`<br />`BOOK_AUTO_DISABLE_BATCH_MAX`                     | 20（1 ~ 50）                           | 下轮聚合 | 每轮自动停用最多写的条数（默认 20；三把尺共享同一份额度，按证据最差者优先）。设 1 = 最保守；总开关（书源自动停用）关着时本项不参与                                                                                                                                                                                                                                                                                                                                               |
| `bookCheckBatchMax`<br />`BOOK_CHECK_BATCH_MAX`                                  | 20（1 ~ 200）                          | 下轮聚合 | 一轮书源巡检/未显式指定条数时最多探测多少个书源（默认 20，最差健康度优先、最久未测的先补；单源串行）。后台「全部检测」按钮**不受此限**（它按登记表上限全量跑，显式 limit 上探 bookRegistryMax）；轮询进度看得到 done/total，未测的下一轮继续 **推荐：20；N1 可 10**                                                                                                                                                                                                                                                       |
| `bookRegistryMax`<br />`BOOK_REGISTRY_MAX`                                       | 5000（100 ~ 20000）                    | 下轮聚合 | 登记表最多保留多少个书源（默认 5000）。批量导入时只收差额，超出条记 registry_full 并跳过（软上限 = 防库与产物体积失控，不是拒服务）                                                                                                                                                                                                                                                                                                                                       |
| `bookPromoLinePct`<br />`BOOK_PROMO_LINE_PCT`                                    | 30（5 ~ 90）                           | 下轮聚合 | 正文里**整行都是推广内容**的行的占比达到这个值（默认 30%）即标记为疑似广告源。调低更严（宁可错杀），调高更松（宁可放过推广）                                                                                                                                                                                                                                                                                                                                                  |
| `bookPromoCharPct`<br />`BOOK_PROMO_CHAR_PCT`                                    | 50（5 ~ 95）                           | 下轮聚合 | 正文总字符里属于推广内容的比例达到这个值（默认 50%）即标记为疑似广告源。与上面那条是「或」的关系，任一命中即标                                                                                                                                                                                                                                                                                                                                                           |
| `bookPromoShortChars`<br />`BOOK_PROMO_SHORT_CHARS`                              | 200（50 ~ 2000）                       | 下轮聚合 | 正文短于这个字符数（默认 200）且出现任意推广行，即判定「整篇被替换成推广」。短文里几条链接就等于全部内容，比例阈值在这种场景下反而不灵敏                                                                                                                                                                                                                                                                                                                                              |
| `bookChainValidateEnabled`<br />`BOOK_CHAIN_VALIDATE`                            | true（true / false）                   | 下轮聚合 | 检测并入 Legado 式链路校验：搜索通过后继续取 详情页→目录→首章正文（各步启发式解析、只走同站链接），任一步请求失败或正文为空即判「链路死亡」（标记 dead-chain，检测不通过）。搜索响应是 JSON 接口（取不到链接）的源自动跳过不算失败。关掉 = 回到只测搜索面                                                                                                                                                                                                                                                                        |
| `bookTestKeyword`<br />`BOOK_TEST_KEYWORD`                                       | `斗破苍穹`                               | 下轮聚合 | 书源检测（含链路校验）搜索步用的关键词。选用一本大众常收的知名书（默认「斗破苍穹」）；换关键词后判据不变：搜索响应须含该词、首书名须与它相关                                                                                                                                                                                                                                                                                                                                              |
| `scrapeMaxPages`<br />`SCRAPE_MAX_PAGES`                                         | 10（1 ~ 50）                           | 下轮聚合 | 一次最多翻多少页源列表（默认 10）。每页一个请求 ⇒ 调大直接拉长每轮聚合时间；上游改版导致分页永不结束时会一直抓到上限                                                                                                                                                                                                                                                                                                                                                       |
| `channelSpeedTtlDays`<br />`CHANNEL_SPEED_TTL_DAYS`                              | 7（1 ~ 90）                            | 下轮聚合 | 直播频道测速读数多少天后算过期（默认 7），过期即当没有读数（重新测、不拿旧数参与判定）。调长 = 少测但可能用旧数判拉黑；调短 = 多测但更贴现实                                                                                                                                                                                                                                                                                                                                          |
| `radioSpeedTtlDays`<br />`RADIO_SPEED_TTL_DAYS`                                  | 1（1 ~ 90）                            | 下轮聚合 | RADIO 台速读数多少天后算过期（默认 1，从 7 降下来）。过期即当没有读数；台速徽标、自动拉黑判定、树上速度标注三处共用这一条线。**这一颗也决定自动拉黑什么时候开始真判**：台/组级要窗口满 10 格才判，而一格只在过期重测那一轮攒下 ⇒ 7 天时满窗要 ~70 天（现网实测全部停在 2 格 = 永不判定），1 天则约 8 天满窗。调大 = 少外呼但判定更晚，调小 = 多外呼但判定更快                                                                                                                                                                                                              |
| `siteHealthTtlDays`<br />`SITE_HEALTH_TTL_DAYS`                                  | 14（1 ~ 180）                          | 下轮聚合 | 站点健康记录多少天后不再计入健康分布与最差线路（默认 14）。调长会让长期不抓的旧源继续占位；调短则只有近期真抓过的源才算数                                                                                                                                                                                                                                                                                                                                                      |
| `lineDupAutoBlacklistEnabled`<br />`LINE_DUP_AUTO_BLACKLIST`                     | true（true / false）                   | 下轮聚合 | 连续多轮整条线路与其它线路完全重复（产物只保留一份）的线路自动拉黑；本轮按健康度与最近耗时给候选排队，只对更差的那几条动手 —— 产物保留哪一份由源权重降序加先见顺序定，不是这个开关挑的（默认开；每轮最多写 lineDupAutoBlacklistBatchMax 条，操作日志可撤回）                                                                                                                                                                                                                                                                     |
| `lineDupAutoBlacklistStreak`<br />`LINE_DUP_AUTO_BLACKLIST_STREAK`               | 3（1 ~ 30）                            | 下轮聚合 | 连续多少轮「整条线路全重复」才自动拉黑（默认 3；设 1 = 当轮即判定，上游一次抖动就可能误杀）                                                                                                                                                                                                                                                                                                                                                                   |
| `lineDupAutoBlacklistBatchMax`<br />`LINE_DUP_AUTO_BLACKLIST_BATCH_MAX`          | 2（1 ~ 50）                            | 下轮聚合 | 每轮自动拉黑重复线路的最大条数（默认 2；即使大面积命中也是一轮一轮走，日志里看得见、撤得回）                                                                                                                                                                                                                                                                                                                                                                     |
| `lineageAutoUnblacklistEnabled`<br />`LINEAGE_AUTO_UNBLACKLIST`                  | true（true / false）                   | 下轮聚合 | 仅对**监测自动拉黑**的四类来源（线路健康度 / 直播台与线路 / 组下无台 / RADIO 台与组）且非手动、非级联的条目生效；RADIO 两层的证据与拉黑侧**同一把尺**（窗口可用占比，窗口没满的读数既不放行也不定罪）。需同时满足静默期 + 连续健康读数 + 单轮上限。默认开（不想让好转的条目自动回产物就在这里关掉）                                                                                                                                                                                                                                                 |
| `lineageAutoUnblacklistSilenceDays`<br />`LINEAGE_AUTO_UNBLACKLIST_SILENCE_DAYS` | 14（7 ~ 365）                          | 下轮聚合 | 条目从拉黑起至少静默这么多天才有资格被自动解黑（默认 14；判据见文件头）                                                                                                                                                                                                                                                                                                                                                                               |
| `lineageAutoUnblacklistHealthyStreak`<br />`LINEAGE_AUTO_UNBLACKLIST_STREAK`     | 5（1 ~ 30）                            | 下轮聚合 | 需要连续多少次聚合轮判定"有证据健康"才放行（同一自然日至多推进一次 ⇒ N 次至少跨 N 天）；判坏归零，无证据冻结                                                                                                                                                                                                                                                                                                                                                         |
| `lineageAutoUnblacklistBatchMax`<br />`LINEAGE_AUTO_UNBLACKLIST_BATCH_MAX`       | 5（0 ~ 50）                            | 下轮聚合 | 每轮聚合最多自动解除多少条（静默最久的优先），限制单次影响面                                                                                                                                                                                                                                                                                                                                                                                      |
| `bookAutoRecoverBatchMax`<br />`BOOK_AUTO_RECOVER_BATCH_MAX`                     | 20（0 ~ 50）                           | 下轮聚合 | BOOK 自动启用通道每天最多恢复多少条（默认 20）。只限制「每日启用」，不限制探测（活跃 streak 行每日必测）。0 = 关闭验黑与启用、不写调度键；但 自动停用出口仍照常打结构化标记（事实不可丢，日后开通道能区分手动）。                                                                                                                                                                                                                                                                                                 |
| `channelProbeCron`<br />`CHANNEL_PROBE_CRON`                                     | `0 */12 * * *`                       | 即时   | 5-6 段 cron 表达式，如 0 \*/12 * * \*（改后自动重新调度）                                                                                                                                                                                                                                                                                                                                                                           |
| `radioProbeCron`<br />`RADIO_PROBE_CRON`                                         | `10 */12 * * *`                      | 即时   | 5-6 段 cron 表达式，如 0 \*/12 * * \*（改后自动重新调度）                                                                                                                                                                                                                                                                                                                                                                           |
| `bookCheckCron`<br />`BOOK_CHECK_CRON`                                           | `20 */12 * * *`                      | 即时   | 5-6 段 cron 表达式，如 0 \*/12 * * \*（改后自动重新调度；单轮检测条数由「书源单轮检测上限」控制）                                                                                                                                                                                                                                                                                                                                                       |


#### 4.5.4 聚合日志与轮次明细

| 参数（key / 环境变量）                                        | 默认 · 范围            | 生效   | 说明 · 推荐                                                                         |
| ----------------------------------------------------- | ------------------ | ---- | ------------------------------------------------------------------------------- |
| `aggLogsMax`<br />`AGG_LOGS_MAX`                      | 50（10 ~ 500）       | 下轮聚合 | 后台聚合历史日志的最大保留数量                                                                 |
| `aggTrendMaxDays`<br />`AGG_TREND_MAX_DAYS`           | 90（30 ~ 90）        | 下轮聚合 | 按自然日归档的聚合趋势最多保留多少天（最多 3 个月 = 90 天：N1 空间与 /overview 页面载荷都按这把尺收口；与「聚合日志保留条数」互不影响） |
| `aggRoundDetailTvbox`<br />`AGG_ROUND_DETAIL_TVBOX`   | true（true / false） | 下轮聚合 | 开 = 每轮聚合日志记录 TVBOX 站点级新增/移除/异常清单；关 = 只记录各类数量前后值与变化量。默认开（只存 diff，不存整树）。          |
| `aggRoundDetailMaccms`<br />`AGG_ROUND_DETAIL_MACCMS` | true（true / false） | 下轮聚合 | 开 = 每轮聚合日志记录 MACCMS 源新增/移除/状态变化清单；关 = 只记录数量前后值与变化量。默认开。                         |
| `aggRoundDetailLive`<br />`AGG_ROUND_DETAIL_LIVE`     | true（true / false） | 下轮聚合 | 开 = 每轮聚合日志记录 LIVE 源级新增/移除/状态变化/异常清单（与上一版树对比，只存 diff 不存整树）；关 = 只记录数量前后值与变化量。默认开。 |
| `aggRoundDetailRadio`<br />`AGG_ROUND_DETAIL_RADIO`   | true（true / false） | 下轮聚合 | 开 = 每轮聚合日志记录 RADIO 源级新增/移除/状态变化/异常清单（与上一版树对比）；关 = 只记录数量前后值与变化量。默认开。             |
| `aggRoundDetailBook`<br />`AGG_ROUND_DETAIL_BOOK`     | true（true / false） | 下轮聚合 | 开 = 每轮书源批量检测记录书源新增/移除/状态变化/异常清单；关 = 只记录数量前后值与变化量。默认开。                           |

---

## 5 · 部署与运行补充

- **端口与健康检查**：默认端口见上；健康检查 `GET /status-summary`（公开、无需令牌），Docker 镜像已内置 `HEALTHCHECK`（每 30s）。
- **数据目录**：`data/tvbox.db`（SQLite 主库）或 `tvbox-data.json`（JSON 后端）、`data/logs/`（开启日志落盘后按天滚动）、`data/jars/`（JAR 缓存）、`data/error-report/`（异常退出报告）。容器内路径 `/app/data`，建议挂载到宿主机并确保属主 `1000:1000`（容器以 `node` 用户运行）。
- **时区**：镜像默认 `Asia/Shanghai`，可用 `TZ` 覆盖。
- **后台登录**：`http://<host>:<port>/admin`，初始口令 = `ADMIN_TOKEN`（示例 `123456`；未设置则首次启动自动生成随机口令并打印在启动日志的「后台口令」一行）；可在「设置 → 控制台 → 管理密码」在线修改。
  - 查当前生效口令（含在线改过的）：


    ```sh
    ```

|   |   |   |   |   |
| - | - | - | - | - |

````
docker exec tvbox-aggregator node -e "const {DatabaseSync}=require('node:sqlite');let t='';try{const r=new DatabaseSync('/app/data/tvbox.db',{readOnly:true}).prepare(\"SELECT value FROM kv WHERE key='admin_token'\").get();if(r&&r.value)t=r.value.trim()}catch(e){}console.log(t||process.env.ADMIN_TOKEN||'(未设置)')"
```
````

|   |   |   |
| - | - | - |

- 或直接看启动日志：`docker logs tvbox-aggregator 2>&1 | grep "后台口令" | tail -1`
- 启动成功后的输出（示例：未设置 `ADMIN_TOKEN`，自动生成随机口令）：
  ```text
    Source Manager
    > 版本:     5.5.0
    > 版本日期: 2026-12-29T17:15:21.177Z
    > Git 版本: 366e6aa
    > Admin:   http://192.168.12.152:8898/admin
    > 后台口令: 9f3c1a7b2d4e8f60a1b2c3d4e5f6a7b8   [未配置 ADMIN_TOKEN ⇒ 自动生成（已存数据目录 KV，重启不变）]
    > 提示:     口令已存数据目录 KV（重启不变）；可在后台「设置 → 管理密码」修改；忘记口令：带 ADMIN_TOKEN_RESET=1 重启一次重新生成
    > Local:   http://localhost:8898/
    > Network: http://192.168.12.152:8898/
    > Status:  http://192.168.12.152:8898/status
    > Cron:    0 5 * * * (mode: selective)

    TVBox 填入地址: http://192.168.12.152:8898/
  ```

|   |   |   |
| - | - | - |



```
口令为 32 位随机 hex（上例为示例值）；`[ ]` 内是来源（环境变量 / 在线改密 KV / 自动生成）；Docker 里用 `docker compose logs | grep "后台口令" | tail -1` 取同一行。
```

- **访问控制**：IP 白名单分「管理后台」与「产物」两组（`/admin#settings/console`），回环地址（127.0.0.1 / ::1）与 **Docker 容器默认网关**始终放行；公网暴露建议配合反向代理 + HTTPS。详见下方「Docker 与 IP 白名单」。
- **升级**：见下方「[升级与回退](#升级与回退)」——沿用同一个 `-v` 数据目录换镜像重建即可，保留源/收藏/设置。
- **日志**：后台「日志」相关 TAB 查看聚合/操作/实时日志；需要落盘时打开 `logFileEnabled`。

### 升级与回退

**可以保留数据升级。** 所有源、收藏、拉黑、口令链接 token 和设置都存在宿主机挂载目录（容器内 `/app/data`）里，换镜像只是换掉程序外壳，不动你的数据目录。主版本号不变的小/中版本更新（如 `5.4.x → 5.5.0`）存储格式兼容，直接升即可；**跨主版本的大升级（如 `4.x → 5.0.0`）或特殊说明的版本，建议先备份数据目录再升**。

三条铁律：

1. **挂载参数 `-v` 必须沿用同一个目录**：数据在宿主机那个目录里；注意 `-v` 后面写**绝对路径**（写成 `./data` 相对路径会被 Docker 当成命名卷，数据不落在你以为的文件夹里）。
2. **删容器 ≠ 删数据**：`docker rm <容器名>` 只删容器，不会删宿主机数据目录。**绝对不要加 `-v`**（`docker rm -v` / `docker compose down -v` 会把卷一起删掉），也不要去删数据目录。
3. **想保险先备份**：跨大版本或数据很重要时，升级前把宿主机数据目录打包一份（命令见下）。

**方式 A：用 `docker run` 启动的容器**

```sh
# ① 拉取新镜像（也可钉精确版本如 :5.5.0）
docker pull ghcr.io/lovezd801/tvbox-aggregator:latest

# ② 停掉并删除旧容器（只删程序外壳，数据仍在宿主机目录；不要加 -v）
docker stop <容器名>
docker rm <容器名>

# ③ 用原来的参数 + 同一个数据目录路径重新启动（-v 写绝对路径）
docker run -d --name <容器名> \
  -p 8801:8801 \
  -v /宿主机/绝对路径/data:/app/data \
  -e ADMIN_TOKEN=<你原来的后台口令> \
  -e BASE_URL=http://<主机IP>:8801 \
  ghcr.io/lovezd801/tvbox-aggregator:latest

# ④ 验证版本与访问（显示新版本号即成功，源/设置/收藏全保留）
curl http://127.0.0.1:8801/version
```

**方式 B：用 Docker Compose 启动的容器**

如果还没有 `docker-compose.yml`，先用这份最小示例（`image` 直接指向 GHCR 预构建镜像，不是源码自建）：

```yaml
services:
  tvbox-aggregator:
    image: ghcr.io/lovezd801/tvbox-aggregator:latest
    container_name: tvbox-aggregator
    ports:
      - "8801:8801"
    volumes:
      - /宿主机/绝对路径/data:/app/data   # 必须写绝对路径，首次部署后一直沿用同一个目录
    environment:
      - ADMIN_TOKEN=123456   # 示例口令，公网请改强口令；写成空值（ADMIN_TOKEN=）则首次启动自动生成随机口令并打印在启动日志
      - BASE_URL=http://<主机IP>:8801
    restart: unless-stopped
```

升级时执行（compose 文件不在当前目录时加 `-f 路径/docker-compose.yml`）：

```sh
# compose 的 image: 已指向 ghcr.io 预构建镜像时：
docker compose pull && docker compose up -d

# 如果是本地拉源码自建的（compose 里是 build: .）：
docker compose build && docker compose up -d
```

- 上面两条都**不要加 `-v`**，也不要执行 `docker volume prune`。
- 可选的事前备份（先停容器保证 SQLite 已落盘，或挑空闲时段）：

```sh
docker stop <容器名>
tar czf data-bak-$(date +%Y%m%d-%H%M).tar.gz -C /宿主机/绝对路径/data .
docker start <容器名>
```

- 若升级后想回退：用同一数据目录把上面 `docker run` 最后的镜像标签换成旧版本（如 `:5.4.2`）重建即可。

### 公开产物端点速查

客户端（TVBox / 播放器 / 阅读器）消费的就是下面这些公开端点，路径相对 `http://<host>:<port>`：

| 端点                                          | 内容                      | 消费方                 |
| ------------------------------------------- | ----------------------- | ------------------- |
| `/index.json`                               | TVBOX + MACCMS 聚合后的订阅配置 | TVBox 等客户端          |
| `/api/:key`                                 | 单条源/线路的配置               | 按源单独订阅              |
| `/live-config` · `/live.json`               | LIVE 直播合并树              | 直播客户端               |
| `/radio.txt` · `/radio.m3u` · `/radio.json` | RADIO 电台列表（三种格式）        | 电台播放器               |
| `/book-sources.json`                        | BOOK 书源（仅启用状态）          | Legado 等阅读器         |
| `/notice.json`                              | 停服/服务公告（独立端点，可选内嵌进产物）   | 查看公告                |
| `/status-summary`                           | 健康检查（公开、无需令牌）           | 容器 HEALTHCHECK / 监控 |



> 若开启签名链接（`signedUrlEnabled`）或产物 IP 白名单（`productIpWhitelist`），上述产物端点需带签名或来自白名单 IP 才能访问；回环地址始终放行。

### Docker 与 IP 白名单（访问不了怎么办）

#### 默认放行规则

开启 IP 白名单后，以下来源**始终放行**（防误配把自己锁死）：

- 回环地址：`127.0.0.0/8`、`::1`（含 `::ffff:127.0.0.1`）；
- **Docker 容器默认网关**：例如 `-p 8801:8801` 时，在宿主机上访问 `127.0.0.1:8801` 的请求进入容器后来源是网桥网关（通常 `172.17.0.1`，自定义网络如 `172.18.0.1`），视同本机访问放行。

> 注意：经**另一个容器里的反向代理**或**另一台机器**转发时，来源是代理的 IP（不是网关），仍会按白名单判定。

#### 解法一：白名单里补 Docker 网桥网段（推荐）

在后台 `/admin#settings/console` →「IP 白名单」里把 Docker 网桥网段加入管理后台白名单，例如：

```text
192.168.1.0/24, 172.16.0.0/12
```

- `192.168.1.0/24`：你的局域网段（按实际改）；
- `172.16.0.0/12`：覆盖所有 Docker 默认/自定义网桥（`172.17.x.x` ~ `172.31.x.x`）；
- 想收窄范围，可只写网关或单个网段：`172.17.0.0/16` 或 `172.17.0.1/32`（自定义网络请用 `docker network inspect <网络名>` 查实际网关）。

若前面还挂了反向代理（nginx/Caddy 容器或另一台机器），把代理地址同时写进环境变量 `TRUSTED_PROXIES`，这样白名单才能按真实客户端 IP 判定。

> 也可改用 `--network host` 启动容器（容器内直接看到真实 `127.0.0.1`，无需补网桥段）。

#### 解法二：被 403 锁死了怎么恢复（先备份数据 → 通用代码 → 重新拉 Docker）

> 适用于：白名单写错 / 换了网络导致进不去后台。下面命令里的 `<容器名>`、`<数据目录>`、`<ADMIN_TOKEN>` 按实际替换。

**第 1 步 · 先备份数据**

```sh
# 方式 A：从容器里拷出整个数据目录（推荐）
docker cp <容器名>:/app/data ./tvbox-data-backup-$(date +%Y%m%d)

# 方式 B：直接打包宿主机上挂载的数据目录
tar czf tvbox-data-backup-$(date +%Y%m%d).tar.gz -C <数据目录> .
```

**第 2 步 · 从容器内部清空白名单（走容器内回环，必然放行）**

```sh
docker exec <容器名> node -e "fetch('http://127.0.0.1:8801/admin/tunables',{method:'PUT',headers:{'Content-Type':'application/json','Authorization':'Bearer <ADMIN_TOKEN>'},body:JSON.stringify({adminIpWhitelist:'',productIpWhitelist:''})}).then(r=>r.text()).then(t=>console.log(t))"
```

- 端口 `8801` 是容器内 `PORT`（若你改过 `PORT` 环境变量请对应替换）；
- `<ADMIN_TOKEN>` 用**当前生效**的后台口令（在线改过密码的用新密码）；
- 返回 `{"success":true}` 即已清空，白名单下一请求生效，刷新 `/admin` 即可；
- 若返回 `409 Aggregation in progress`（聚合进行中）或口令忘了：等聚合结束重试，或直接走第 3 步。

**第 3 步 · 重新拉镜像并重建容器**

```sh
# 拉最新镜像（可换成具体版本号如 :5.5.0）
docker pull ghcr.io/lovezd801/tvbox-aggregator:latest

# 停掉并删除旧容器（数据在宿主机挂载目录里，不会丢）
docker rm -f <容器名>

# 用同一份数据目录重建
docker run -d --name <容器名> \
  -p 8801:8801 \
  -v <数据目录>:/app/data \
  -e ADMIN_TOKEN=<ADMIN_TOKEN> \
  -e BASE_URL=http://<主机IP>:8801 \
  ghcr.io/lovezd801/tvbox-aggregator:latest
```

- 忘了后台口令：在上面 `docker run` 里临时加 `-e ADMIN_TOKEN_RESET=1`，启动后在线密码会被清空并回退到 `ADMIN_TOKEN`（若也没设 `ADMIN_TOKEN` 则自动生成一个新的随机口令，打印在启动日志「后台口令」一行），确认能登录后去掉该变量重启即可。
- 若第 2 步清不掉且想回到改白名单之前：停容器后用备份覆盖数据目录（`tar xzf tvbox-data-backup-*.tar.gz -C <数据目录>` 或 `cp -a tvbox-data-backup-*/. <数据目录>/`），再 `docker start <容器名>`。
- 最后验证：`curl --noproxy '*' http://127.0.0.1:8801/version` 有返回，浏览器打开 `http://<主机IP>:8801/admin` 能进即恢复。

---

## 6 · 说明

- **本项目不提供任何源**（影视源、直播源、电台、书源、订阅地址等均不提供、不内置、不分发）。本项目只提供**聚合工具**的 Docker 镜像，由你自己部署、自行添加与管理自己的源，并自行确保所接入内容的合法合规。
- 本仓库不含任何源代码、私钥或运行数据，仅公开版本信息。
- 镜像为发布构建：不内置任何源数据或内容。
- 问题反馈请通过你获取本项目的渠道联系作者。
