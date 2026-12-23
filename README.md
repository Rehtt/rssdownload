# RSSDownload

RSSDownload 是一款面向 [蜜柑计划（Mikan Project）](https://mikanani.me/) 的自托管追番工具。
添加 MyBangumi RSS 后，RSSDownload 默认每 10 分钟检查一次更新，自动获取新条目的种子并交给 aria2 下载。

[Docker Compose 部署](#docker-compose-部署) · [首次使用](#首次使用) · [从源码运行](#从源码运行) · [运行配置](#常用运行配置) · [更新日志](CHANGELOG.md)

![运行概览，显示订阅数量、最近发现的条目、下载状态和上次检查时间](docs/screenshots/dashboard.png)

截图中的发布标题、发布时间和文件大小来自[蜜柑计划公开 RSS](https://mikanani.me/RSS/Classic)。订阅配置、检查时间和下载进度为演示数据。

- **只追新集**。首次同步默认仅记录已有条目。想补看时，可以手动下载指定条目，也可以选择下载 RSS 中的全部当前条目。
- **按订阅管理下载目录**。每条订阅都可以单独指定目录、暂停同步或归档。归档后保留历史记录和已下载文件。
- **在浏览器中管理任务**。按订阅和状态筛选条目，查看进度、暂停或继续下载，重新提交失败的任务。
- **配置网络和做种策略**。可为 RSS 和种子请求设置 HTTP(S) 或 SOCKS5 代理，按时间或分享率限制做种。

<details>
<summary>查看订阅管理和下载进度截图</summary>

### 订阅管理

![订阅管理，显示各订阅的下载目录、上次检查时间和启用开关](docs/screenshots/subscriptions.png)

### 条目与下载

![条目与下载，显示各集大小、识别结果、下载进度和任务操作](docs/screenshots/items.png)

</details>

## Docker Compose 部署

推荐在 Linux 主机上使用 Docker Engine 和 Docker Compose v2。
仓库中的 [docker-compose.yml](docker-compose.yml) 会同时启动 RSSDownload 和
`superng6/aria2:a2b-latest`，无需另装 aria2。

> [!IMPORTANT]
> 默认的 A2B 模式需要 `NET_ADMIN` 权限和只读挂载的 `/lib/modules`，不适用于 rootless Docker 或 Docker Desktop。
> 默认端口映射将 Web 服务发布到宿主机的所有网络接口。仅需本机访问时，将端口映射改为 `127.0.0.1:${RSSDOWNLOAD_PORT:-8080}:8080`。

### 1. 准备配置

```bash
git clone https://github.com/Rehtt/rssdownload.git
cd rssdownload
cp .env.example .env
```

编辑 `.env`，为以下两项设置不同的强密码。

| 变量 | 用途 |
| --- | --- |
| `RSSDOWNLOAD_ADMIN_PASSWORD` | 首次登录 Web 界面的管理员密码，至少 8 个字符 |
| `ARIA2_RPC_SECRET` | RSSDownload 连接 aria2 时使用的密钥 |

如需让下载文件归当前宿主机用户所有，将 `PUID` 和 `PGID` 分别设为 `id -u` 和 `id -g` 的输出。
可通过 `RSSDOWNLOAD_PORT` 和 `ARIA2_BT_PORT` 调整 Web 和 BT 端口。aria2 RPC 仅在 Compose 内部网络开放。

### 2. 启动服务

```bash
mkdir -p data/aria2 downloads
docker compose up -d
```

在宿主机上打开 <http://127.0.0.1:8080>，使用默认用户名 `admin` 和刚设置的管理员密码登录。
如果部署在 NAS 上，请将 `127.0.0.1` 换成 NAS 的局域网地址。

## 首次使用

### 1. 连接 aria2

在「设置」中按部署方式填写以下选项，点击「测试 aria2」，连接成功后点击「保存设置」。

| 设置 | 使用仓库提供的 Compose | 两个服务都直接运行在本机 |
| --- | --- | --- |
| aria2 JSON-RPC 地址 | `http://aria2:6800/jsonrpc` | `http://127.0.0.1:6800/jsonrpc` |
| RPC Secret | `.env` 中的 `ARIA2_RPC_SECRET` | aria2 的 `--rpc-secret` |
| 默认下载目录 | `/downloads`，对应宿主机的 `./downloads` | aria2 可写的目录，留空沿用 aria2 配置 |

下载目录以 **aria2 所在的环境** 为准。例如，使用 Compose 时将某条订阅的目录设为
`/downloads/Fall`，文件就会保存到宿主机的 `./downloads/Fall`。

### 2. 添加 MyBangumi 订阅

1. 登录蜜柑计划，复制个人 RSS 地址，格式为 `https://mikanani.me/RSS/MyBangumi?token=...`。请勿公开其中的 token。
2. 进入「订阅管理」，点击「添加订阅」，粘贴地址。按需填写显示名称和下载目录。
3. 选择首次同步方式，点击「添加并同步」。

| 首次同步方式 | 当前 RSS 中已有的条目 | 后续新条目 |
| --- | --- | --- |
| 仅建立基线（默认） | 只记录，可手动下载 | 自动下载 |
| 下载当前条目 | 将所有有效条目加入下载队列 | 自动下载 |

修改已有订阅的 RSS 地址后，系统会为新地址重新建立基线。

### 3. 查看下载进度

在「概览」查看最近发现的条目和调度状态。在「条目与下载」中点击标题查看任务详情和错误信息。
如果首次同步后条目显示「未请求」，且你选择了「仅建立基线」，这是正常现象。点击「手动下载」即可下载指定条目。

### 做种策略如何生效？

- 做种时间以分钟为单位，支持小数；`0` 表示下载完成后不做种。
- 做种比例 `0` 表示不按分享率停止；同时设置时间和比例时，任一条件先满足即
  停止做种。
- 任一设置留空时，RSSDownload 不向 aria2 覆盖该选项。设置只影响之后提交给
  aria2 的任务，不会修改已经存在的任务。

## 从源码运行

### 1. 构建程序

从源码构建需要 Go 1.26.4、Node.js 24+ 和 pnpm 11+：

```bash
pnpm --dir web install --frozen-lockfile
make build
```

构建完成后，可执行文件位于 `dist/rssdownload`。如果已经有构建好的可执行文件，
可以直接进入下一步。

### 2. 启动 aria2

已有 aria2 服务时，只需确认 JSON-RPC 已启用。下面是一份可以直接使用的本机
配置示例：

```bash
aria2c \
  --enable-rpc=true \
  --rpc-listen-all=false \
  --rpc-listen-port=6800 \
  --rpc-secret='replace-with-a-secret' \
  --continue=true
```

请记住这里设置的 RPC Secret，稍后需要在 RSSDownload 中填写。

### 3. 启动 RSSDownload

首次启动必须设置管理员密码，密码至少包含 8 个字符：

```bash
RSSDOWNLOAD_ADMIN_PASSWORD='change-me-now' ./dist/rssdownload
```

打开 <http://127.0.0.1:8080>，使用用户名 `admin` 和刚刚设置的密码登录。
管理员创建成功后，后续启动直接运行 `./dist/rssdownload` 即可。

默认数据目录为 `./data`。登录后按[首次使用](#首次使用)一节中的本机配置连接 aria2。

## 常用运行配置

| 环境变量 | 默认值 | 用途 |
| --- | --- | --- |
| `RSSDOWNLOAD_ADMIN_PASSWORD` | 无 | 首次创建管理员或重置密码时使用 |
| `RSSDOWNLOAD_ADMIN_USERNAME` | `admin` | 管理员用户名 |
| `RSSDOWNLOAD_LISTEN` | `127.0.0.1:8080` | Web 服务监听地址 |
| `RSSDOWNLOAD_DATA_DIR` | `./data` | 配置、订阅和历史记录的数据目录 |
| `RSSDOWNLOAD_COOKIE_SECURE` | `false` | 使用 HTTPS 时设为 `true` |
| `RSSDOWNLOAD_TRUSTED_PROXIES` | 无 | 受信任的反向代理 IP 或 CIDR，逗号分隔 |
| `RSSDOWNLOAD_OIDC_ISSUER_URL` | 无 | OIDC 服务的 issuer 地址，通过 Discovery 获取端点 |
| `RSSDOWNLOAD_OIDC_CLIENT_ID` | 无 | OIDC 客户端 ID |
| `RSSDOWNLOAD_OIDC_CLIENT_SECRET` | 无 | OIDC 客户端密钥 |
| `RSSDOWNLOAD_OIDC_REDIRECT_URL` | 无 | 完整回调地址，路径为 `/api/v1/auth/oidc/callback` |
| `RSSDOWNLOAD_OIDC_ALLOWED_EMAILS` | 无 | 允许登录的完整邮箱，逗号分隔 |

监听地址等选项也可以通过 `--listen`、`--data-dir`、`--trusted-proxies` 参数
指定，命令行参数优先于环境变量。

### OIDC 登录

保留密码登录的同时，可以接入一个支持 Discovery、授权码流程和 PKCE S256 的
OIDC 身份服务。在身份服务中注册一个 Web / confidential 客户端，注册精确回调
地址（不使用通配符），并允许 `openid email` scope。例如在 `.env` 中设置：

```dotenv
RSSDOWNLOAD_OIDC_ISSUER_URL=https://id.example.com
RSSDOWNLOAD_OIDC_CLIENT_ID=rssdownload
RSSDOWNLOAD_OIDC_CLIENT_SECRET=replace-with-client-secret
RSSDOWNLOAD_OIDC_REDIRECT_URL=https://rss.example.com/api/v1/auth/oidc/callback
RSSDOWNLOAD_OIDC_ALLOWED_EMAILS=alice@example.com,bob@example.com
RSSDOWNLOAD_COOKIE_SECURE=true
# 按实际代理地址填写，避免信任整个公网或不必要的内网范围。
RSSDOWNLOAD_TRUSTED_PROXIES=127.0.0.1,::1
```

使用 Compose 时修改后执行 `docker compose up -d`；从源码运行时需将这些变量
导出到进程环境。五项 OIDC 配置全部为空时禁用；部分配置、空白名单或无效地址会
使启动报错。issuer 和回调必须为 HTTPS，本机开发允许 `http://localhost` 或
回环 IP。回调应指向浏览器访问的地址；使用前端开发服务时可注册
`http://127.0.0.1:5173/api/v1/auth/oidc/callback`，由 Vite 代理回后端。

身份服务必须在 ID Token 中返回 `email` 和布尔值 `email_verified=true`；缺少
邮箱声明时会查询 UserInfo，并要求其 `sub` 与 ID Token 一致。邮箱必须命中
白名单，白名单会去除每项首尾空格并忽略大小写，不接受域名或通配符。

登录页会自动显示“OIDC 登录”。登录请求有效期为 10 分钟，只能使用一次，服务
重启后需要重新发起。身份服务暂时不可用时仍可使用密码登录。通过 OIDC 登录的
用户都映射到现有管理员，拥有全部管理权限，共享相同订阅、下载和设置，不自动
创建账号。首次启动仍需设置本地管理员密码。

会话与密码登录相同，有效期为七天；退出仅注销本应用，不联动身份服务退出。
修改白名单并重启只影响新登录，已有会话仍沿用原有效期。需要统一撤销时，可使用
下方的管理员密码重置命令。

### 忘记管理员密码

先停止正在运行的 RSSDownload，再执行：

```bash
RSSDOWNLOAD_DATA_DIR='./data' \
RSSDOWNLOAD_ADMIN_USERNAME='admin' \
RSSDOWNLOAD_ADMIN_PASSWORD='new-password' \
./dist/rssdownload admin reset-password
```

密码重置后，已有登录会话会全部失效。

## 更新与备份

### Docker Compose

在项目目录中执行以下命令，拉取最新稳定版镜像并重建容器。

```bash
docker compose pull
docker compose up -d
```

备份前执行 `docker compose stop`，分别备份以下数据。恢复时将数据放回对应位置，再执行 `docker compose up -d`。

| 内容 | 存储位置 |
| --- | --- |
| RSSDownload 配置、订阅和历史记录 | Docker 命名卷 `rssdownload-data` |
| aria2 配置 | `./data/aria2` |
| 下载文件 | `./downloads` |
| 部署参数和密钥 | `.env`，请妥善保管 |

### 直接运行可执行文件

停止 RSSDownload 后，复制整个数据目录即可完成备份；恢复时将数据目录放回原位
再启动程序。aria2 下载的文件不在此数据目录中，需要按自己的下载目录单独备份。

## 公网访问建议

直接运行可执行文件时，RSSDownload 默认只监听本机回环地址。使用仓库提供的 Compose 时，Web 端口默认发布到宿主机的所有网络接口。如果需要通过局域网或公网使用，建议放在 HTTPS
反向代理之后，并设置 `RSSDOWNLOAD_COOKIE_SECURE=true`。不要将未加密、无访问
控制的管理页面直接暴露到公网。

使用反向代理时，请把 `RSSDOWNLOAD_TRUSTED_PROXIES` 设置为代理的 IP 或网段
（例如 `127.0.0.1,::1` 或 `172.16.0.0/12`），登录限流才能按真实客户端 IP
计数，而不是把所有访客都算在代理地址上。未配置时会忽略所有
`X-Forwarded-*` 请求头。

## 当前边界

- 目前仅支持 Mikan MyBangumi RSS 地址。
- 实际下载由独立的 aria2 服务完成。使用仓库提供的 Compose 时会一并启动该服务。
- 不负责解析番剧名、集数、字幕组或画质，也不负责文件改名和媒体库整理。
- 归档订阅不会删除 aria2 任务或已下载文件。
- 当前为单管理员模式。

## 开发

```bash
# 运行全部测试
make test

# 分别启动后端和前端开发服务
RSSDOWNLOAD_ADMIN_PASSWORD='change-me-now' make dev-api
make dev-web
```

前端开发服务默认地址为 <http://127.0.0.1:5173>。

### 本地构建容器镜像

```bash
docker build \
  --build-arg VERSION=dev \
  --build-arg COMMIT="$(git rev-parse HEAD)" \
  --build-arg BUILD_TIME="$(date -u +'%Y-%m-%dT%H:%M:%SZ')" \
  -t rssdownload:dev .
```

正式版本会在推送合法的 `v*` 标签时自动构建 `linux/amd64` 和 `linux/arm64`
镜像，并发布到 `ghcr.io/rehtt/rssdownload`。稳定版本同时维护语义化版本标签和
`latest`；预发布版本不会覆盖 `latest`。GHCR package 首次创建时默认为私有，
维护者需要在 GitHub 的 Package settings 中将其可见性改为 Public，Compose
才能在未登录 GHCR 的主机上直接拉取。
