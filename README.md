# Source Manager 源管理器

把你自己收集的影视源、直播源、电台、书源，自动整理成一份干净、能直接用的订阅地址，填进 TVBox 等播放器就能看。

- 自己部署在自己电脑 / NAS / N1 盒子上，数据都在你手里
- 不用手动一条条试源：它会自动测速、去重、拉黑失效的源
- **本项目不提供任何源**（不内置、不分发），需要你自己添加自己的源

---

## 先跑起来（3 步，大约 5 分钟）

### 第 1 步：启动

先准备一台装了 Docker 的机器（电脑、NAS、N1 盒子、软路由都行；x86 或 arm 都支持）。

把下面这段命令**整段复制**到终端，改两个地方再执行：

```sh
docker run -d --name tvbox-aggregator \
  -p 8801:8801 \
  -v /你的数据目录/data:/app/data \
  -e BASE_URL=http://192.168.1.100:8801 \
  ghcr.io/lovezd801/tvbox-aggregator:latest
```

需要改的只有两处：

| 要改的地方 | 改成什么 |
|---|---|
| `/你的数据目录/data` | 你机器上的一个**绝对路径**（例如 `/vol1/docker/tvbox/data` 或 `D:/tvbox/data`）。所有数据都存这里，以后升级不要改它 |
| `http://192.168.1.100:8801` | 运行这台机器的**局域网 IP + 端口**（以后手机、盒子都用这个地址访问） |

> 口令**不用填**：第一次启动会自动生成一个随机口令，并打印在启动日志里（下一步教你怎么看）。
> 想自己指定口令：加一行 `-e ADMIN_TOKEN=你的口令`。

**喜欢用 docker compose？** 在任意目录建一个 `docker-compose.yml`：

```yaml
services:
  tvbox-aggregator:
    image: ghcr.io/lovezd801/tvbox-aggregator:latest
    container_name: tvbox-aggregator
    ports:
      - "8801:8801"
    volumes:
      - /你的数据目录/data:/app/data   # 必须写绝对路径，以后一直用这个目录
    environment:
      - BASE_URL=http://192.168.1.100:8801   # 改成你的 局域网IP:端口
      # 口令不填就行；想固定口令就取消下面这行注释
      # - ADMIN_TOKEN=你的口令
    restart: unless-stopped
```

然后在这个目录里执行：

```sh
docker compose up -d
```

> 说明：项目自带的 `docker-compose.yml` 与 `.env.example` 里示例口令是 `123456`（装好直接能登，公网请改成强口令）；如果你像上面这样**自己写 compose、不写 `ADMIN_TOKEN`**，则与 `docker run` 一致——首次启动自动生成随机口令并打印在启动日志里（`docker compose logs | grep "后台口令" | tail -1`）。

### 第 2 步：找到后台地址和口令

启动完成后，在终端里执行：

```sh
docker logs tvbox-aggregator 2>&1 | grep -E "Admin:|后台口令" | tail -2
```

会看到类似这样的两行：

```
  > Admin:   http://192.168.1.100:8801/admin
  > 后台口令: 9f3c1a7b2d4e8f60a1b2c3d4e5f6a7b8
```

浏览器打开 **Admin** 那一行的网址，输入**后台口令**，就进后台了。

- 用 compose 启动的，把上面命令里的 `docker logs tvbox-aggregator` 换成 `docker compose logs` 即可：

  ```sh
  docker compose logs | grep -E "Admin:|后台口令" | tail -2
  ```
- 已经改过后台密码、想查**现在生效的口令**（不用翻日志）：

  ```sh
  docker exec tvbox-aggregator node -e "const {DatabaseSync}=require('node:sqlite');let t='';try{const r=new DatabaseSync('/app/data/tvbox.db',{readOnly:true}).prepare(\"SELECT value FROM kv WHERE key='admin_token'\").get();if(r&&r.value)t=r.value.trim()}catch(e){}console.log(t||process.env.ADMIN_TOKEN||'(未设置)')"
  ```

- **忘了口令**：把容器删掉，用第 1 步同样的命令加上 `-e ADMIN_TOKEN_RESET=1` 重新启动一次；它会清掉旧密码、重新生成一个随机口令并打印在日志里。看到新口令、能登录之后，再去掉 `ADMIN_TOKEN_RESET=1` 重启一次（不然每次重启都会换口令）。

### 第 3 步：第一次用做什么

1. **添加自己的源**：登录后台，到对应页面添加你自己的源（TVBOX / MACCMS 点播源、直播源、电台、书源）。工具不提供源，需要你自己准备。
2. **点「立即聚合」**：它会自动测速、去重、筛选，第一次会慢一点（几分钟），等进度跑完。
3. **填进 TVBOX（或播放器）**：把下面这些地址填到你的设备里：

| 用什么 | 填什么地址 |
|---|---|
| TVBOX 点播/综合订阅 | `http://<你的IP>:8801/` |
| 直播（看电视频道） | `http://<你的IP>:8801/live-config` |
| 电台 | `http://<你的IP>:8801/radio.txt`（或 `/radio.m3u`） |
| 书源（阅读软件） | `http://<你的IP>:8801/book-sources.json` |

> 以后想换源、改设置，都在后台点点点就行，不用改文件、不用重启。

---

## 它能做什么

- **五类源统一管理**：TVBOX 点播、MACCMS 点播、LIVE 直播、RADIO 电台、BOOK 书源，各自有页面，也能跨类统一治理（线路登记表、黑名单）。
- **自动测速 + 健康度**：定期检查每个源通不通、快不快，失效的自动标出来，可以一键拉黑/清理，也可设成自动拉黑。
- **自动聚合**：按你的筛选规则，把能用的源合成最终订阅产物；支持定时自动跑（默认每天凌晨 5 点）。
- **去重与合并**：重复站点、重复线路、重复直播地址自动识别（也可人工复核）。
- **免装播放器也能看/听**：电台、直播、书源都有网页直接看/听/读的公开页面，分享链接即可给朋友用。
- **开放接口**：公开订阅地址可直接给 TVBOX、Legado、各类播放器使用。

界面截图：

![聚合概览](docs/screenshots/overview.png)

![TVBOX 源管理](docs/screenshots/admin-tvbox-sources.png)

![LIVE 直播源管理](docs/screenshots/admin-live-sources.png)

![BOOK 书源仓库](docs/screenshots/admin-books-repos.png)

![线路登记表](docs/screenshots/lines-registry.png)

![公开收音机页](docs/screenshots/public-radio.png)

---

## 常用操作

### 升级到新版本（数据不会丢）

所有数据（源、设置、收藏、密码）都在你挂载的那个数据目录里，升级只是换掉程序，不碰数据。**升级前建议先备份一下数据目录。**

**docker run 启动的**：用原来的命令和同一个数据目录，拉新镜像后重建容器：

```sh
docker pull ghcr.io/lovezd801/tvbox-aggregator:latest
docker stop tvbox-aggregator
docker rm tvbox-aggregator
# 再用第 1 步那条 docker run 命令启动一次（参数保持完全一样）
docker run -d --name tvbox-aggregator \
  -p 8801:8801 \
  -v /你的数据目录/data:/app/data \
  -e BASE_URL=http://192.168.1.100:8801 \
  ghcr.io/lovezd801/tvbox-aggregator:latest
```

**docker compose 启动的**：

```sh
docker compose pull
docker compose up -d
```

> ⚠️ 删除旧容器时**不要加 `-v`**（`docker rm -v`、`docker compose down -v` 会把数据一起删掉），也不要去删数据目录。
> 想回到旧版本：把命令里的镜像标签换成旧版本号（如 `:5.5.0`）重建即可，数据照样保留。

### 备份 / 换一台机器

```sh
# 先停容器（避免数据写一半）
docker stop tvbox-aggregator
# 把数据目录整个打包（路径换成你自己的）
tar czf tvbox-data-backup.tar.gz -C /你的数据目录/data .
docker start tvbox-aggregator
```

换机器时：把备份解压到新机器上的数据目录，用第 1 步的命令启动即可（数据、设置、密码都在里面）。

### 改后台密码

登录后台 →「设置 → 管理密码」，改完立刻生效，重启也不会丢。

### 让它在后台自动跑

默认每天凌晨 5 点自动聚合一次，可在后台「设置 → 定时与运行」里改时间或改成手动触发。

---

## 常见问题

| 遇到的情况 | 怎么办 |
|---|---|
| 浏览器打不开后台 / 一直转圈 | ① 先看容器是不是在跑：`docker ps` 里 `tvbox-aggregator` 状态是不是 `Up`；② 地址里的 IP 要用**局域网 IP**（不是 `localhost`，那是本机自己用）；③ 访问的是 `http://IP:8801/admin` |
| 忘了后台口令 | 见上面「第 2 步」里的「忘了口令」 |
| 电视盒子能打开但加载不出节目 / 黑屏 / 图片视频不出来 | 一般是没有填 `BASE_URL`，或填成了 `127.0.0.1`。`BASE_URL` 必须填**盒子也能访问到的局域网 IP:端口**（如 `http://192.168.1.100:8801`），然后重新启动容器 |
| 镜像拉不下来 / 很慢 | 换用镜像加速前缀：`docker pull ghcr.nju.edu.cn/lovezd801/tvbox-aggregator:latest`，拉完再 `docker tag ghcr.nju.edu.cn/lovezd801/tvbox-aggregator:latest ghcr.io/lovezd801/tvbox-aggregator:latest`，然后用原命令启动 |
| 升级会不会丢源和设置 | 不会。数据都在你挂载的数据目录里，删容器、换镜像都不动它（别加 `-v`、别删目录） |
| 8801 端口被占用 | 把 `-p 8801:8801` 左边改成别的端口，例如 `-p 9000:8801`，然后访问 `http://IP:9000/admin` |
| 用过 IP 白名单后进不去后台了 | 见下方「进阶 → Docker 与 IP 白名单（访问不了怎么办）」 |
| N1 盒子等低配设备内存不够 / 被杀 | 登录后台 →「设置」里一键套用「低配设备(N1)」预设；启动容器时给足内存（N1 建议 `--memory 896m --memory-swap 896m`） |
| 页面是英文 / 想换回中文 | 后台右上角可以切换显示语言 |

---

## 进阶（一般不用看）

### 环境变量（启动时用）

| 变量 | 说明 | 不填时 |
|---|---|---|
| `ADMIN_TOKEN` | 后台口令。**不填/留空**就自动生成 32 位随机口令并打印在启动日志；想固定就填你自己的（项目自带 compose / `.env.example` 里示例值是 `123456`） | 自动生成随机口令，打印在启动日志 |
| `ADMIN_TOKEN_RESET` | 临时设 `1` 重启一次：清掉在线密码，重新生成随机口令（或回退到 `ADMIN_TOKEN`） | 不重置 |
| `BASE_URL` | 盒子/客户端访问这台机器用的地址，如 `http://192.168.1.100:8801` | 自动猜一个局域网地址（Docker 里经常猜错，建议手动填） |
| `PORT` | 容器内部监听端口（默认 `8801`） | `8801` |
| `DATA_DIR` | 数据目录（容器内默认 `/app/data`，对应你挂载的宿主机目录） | `/app/data` |
| `TZ` | 时区，影响日志时间和定时任务 | `Asia/Shanghai` |
| `CRON_SCHEDULE` | 定时聚合的时间（cron 写法） | `5 5 * * *`（每天 05:05，后台也能改） |
| `TRUSTED_PROXIES` | 前面另挂了 nginx/Caddy 反向代理时，填代理的 IP 网段 | 只信任本机回环 |

数据目录里放的就是这些东西：`tvbox.db`（所有源、设置、密码）、`logs/`（开了日志落盘才有）、`jars/`（缓存）、`error-report/`（异常报告）。容器以 `node` 用户（uid 1000）运行，宿主机目录如果写不进去，执行一次 `sudo chown -R 1000:1000 你的数据目录`。

其余上百个可调参数都在后台「设置」里，每项都有中文说明；需要全量说明可在后台的「帮助」页查看。优先级是：**后台设置 > 环境变量 > 内置默认**。

### 公开地址一览（给播放器/客户端用）

路径都接在 `http://<你的IP>:8801` 后面：

| 地址 | 内容 | 给谁用 |
|---|---|---|
| `/` 或 `/index.json` | 点播/综合订阅配置 | TVBox 等 |
| `/api/:key` | 单条源的订阅 | 单独订阅某个源 |
| `/live-config`、`/live.json` | 直播源配置 | 直播播放器 |
| `/radio.txt`、`/radio.m3u`、`/radio.json` | 电台列表（三种格式） | 电台播放器 |
| `/book-sources.json` | 书源（只含已启用的） | Legado 等阅读器 |
| `/notice.json` | 服务公告 | 可选 |
| `/status-summary` | 健康检查（不用口令） | 监控 / Docker 健康检查 |

> 如果在后台开启了「签名链接」或「产物 IP 白名单」，上面这些地址需要带签名或来自白名单 IP 才能打开；本机访问永远放行。

### 版本标签与更新

镜像支持 `linux/amd64`、`linux/arm64`、`linux/arm/v7`（电脑、NAS、N1、电视盒子都能用），三个平台一起发布。

| 标签 | 含义 |
|---|---|
| `latest` | 最新版 |
| `5.6.0` | 当前精确版本（想固定版本就用这种） |
| `5.6` / `5` | 对应次版本线 / 主版本线最新 |
| `sha-<提交号>` | 固定到某次提交 |

- 查当前版本：`curl http://127.0.0.1:8801/version`
- 后台里点左下角版本号，可以直接看每个版本更新了什么
- 版本清单（客户端更新检查用）：<https://raw.githubusercontent.com/lovezd801/tvbox-integrated/refs/heads/main/latest.json>

### Docker 与 IP 白名单（访问不了怎么办）

后台可以设置 IP 白名单（默认不限制）。开启后，**本机访问（127.0.0.1）和 Docker 容器默认网关永远放行**，防止把自己锁死。

**白名单建议这么写**（后台「设置 → 控制台 → IP 白名单」）：

```text
192.168.1.0/24, 172.16.0.0/12
```

- `192.168.1.0/24`：你的局域网网段（按实际改）
- `172.16.0.0/12`：覆盖所有 Docker 网桥（`172.17.x.x` ~ `172.31.x.x`）

如果前面还挂了反向代理容器或另一台机器，把代理地址同时写进环境变量 `TRUSTED_PROXIES`，这样白名单才能认到真实来源 IP。

**IP 白名单把自己锁住了怎么恢复**

1. 先备份数据：

   ```sh
   docker cp tvbox-aggregator:/app/data ./tvbox-data-backup-$(date +%Y%m%d)
   ```

2. 从容器内部清空白名单（走容器内本机地址，一定放行）：

   ```sh
   docker exec tvbox-aggregator node -e "fetch('http://127.0.0.1:8801/admin/tunables',{method:'PUT',headers:{'Content-Type':'application/json','Authorization':'Bearer <当前后台口令>'},body:JSON.stringify({adminIpWhitelist:'',productIpWhitelist:''})}).then(r=>r.text()).then(t=>console.log(t))"
   ```

   返回 `{"success":true}` 就好了；如果提示聚合进行中（409）就等聚合结束再试一次。

3. 还是不行：停掉容器，用备份恢复数据目录后再启动；或者删掉容器，用第 1 步的命令加上 `-e ADMIN_TOKEN_RESET=1` 重建（口令会重新生成并打印在日志里）。

---

## 说明

- **本项目不提供任何源**（影视源、直播源、电台、书源、订阅地址等均不提供、不内置、不分发）。本项目只提供聚合工具的 Docker 镜像，由你自己部署、自行添加与管理自己的源，并自行确保所接入内容的合法合规。
- 本仓库只放使用说明和版本清单，不含源代码、私钥或运行数据。
- 镜像为发布构建：不内置任何源数据或内容。
- 问题反馈请通过你获取本项目的渠道联系作者。
