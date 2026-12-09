# Rewards Dashboard

`Rewards Dashboard` 是面向 Microsoft Rewards Script 的 Web 管理控制台。启用脚本的 Control API（`API_MODE=true`）并完成控制台配置后，即可通过 `http://<主机 IP>:8890` 查看账户状态、积分余额、运行记录和趋势统计，也可在网页中启动、停止、重启或计划运行任务，以及管理脚本配置。

本项目的数据保存在本地，不会将账户信息发送到第三方服务。

## 支持的 Microsoft Rewards Script 项目

| 项目 | 说明 |
| --- | --- |
| [中国本土化项目](https://github.com/chiihero/Microsoft-Rewards-Script) | 支持中文日志格式，并针对中国大陆使用场景进行了本土化适配。 |
| [原版项目](https://github.com/TheNetsky/Microsoft-Rewards-Script) | 支持原版英文日志格式及 Control API。 |

## 本分支更新

本分支在原版控制台基础上增加了以下功能：

- **多语言页面支持**：提供英语、简体中文、西班牙语、法语、德语、巴西葡萄牙语、俄语、日语和韩语切换器，主要界面已本地化，未覆盖文本安全回退英文。
- **自动选择语言**：首次访问时匹配浏览器首选语言，之后使用浏览器本地存储记住用户选择。
- **本地化格式**：数字、日期、时间和相对时间会跟随当前界面语言显示。
- **保留英文界面**：原有英文页面仍可使用，可随时切换，不影响已有数据。
- **多版本日志兼容**：同时解析原版 Microsoft Rewards Script `4.3.2` 的英文日志，以及中国本土化项目 `4.3.2.4`、`4.3.6` 的中文日志。
- **新版统计恢复**：兼容中文 `ACCOUNT-START`、`ACCOUNT-END`、`RUN-START`、`RUN-END` 等事件，使时间线、热力图、积分历史和运行记录能够正常生成数据。
- **更多中文事件支持**：兼容账户等待、账户跳过、账户错误、流程失败、连续记录保护、集群 Worker 退出和登录批准提示。
- **失败分支标签兼容**：`4.3.6` 在存在失败活动时会改写 `ACCOUNT-END`、`RUN-END` 的标签文字（`账户存在失败活动`、`账户处理结束，存在失败活动`）。解析改为按字段结构匹配，标签文案变化不再影响积分历史、时间线、热力图和运行记录。
- **日志排序与载入数量修正**：日志列表按条目捕获时刻排序，不再按机器人打印的时间文本做字典序比较（中文格式与 CONTROLLER 行混排时会错位）；“Load N” 按钮的数量改为取机器人 Control API 报告的日志缓冲区大小（未报告时按 2000），并在 8 种界面语言下显示本地化文案。
- **PWA 缓存更新**：语言资源已加入离线缓存，缓存版本升级后可正确加载多语言界面。
- **同步上游 v2.3.0**：合并了上游控制台的多服务器、活动明细、运行状态识别等新能力，见下节。

### 上游 v2.3.0 同步内容

本次合并了上游 [mgrimace/rewards-dashboard](https://github.com/mgrimace/rewards-dashboard) `v2.3.0` 的功能，并与本分支的中文日志兼容、多语言界面合并使用：

- **多服务器（“连接”页面）**：可同时接入多台机器人的 Control API。每台服务器有独立的账户、历史、计划任务和运行控制，支持添加、编辑、测试、启用、停用、拖动排序和移除；移除服务器只清除连接信息，控制台内的历史数据仍然保留。
- **控制条切换服务器**：顶部控制条可选择运行控制、计划任务、配置和诊断的目标服务器；“概览”和“账户”会合并所有已启用的服务器。
- **活动状态明细**：“账户”页面新增活动抽屉，按奖励日显示逐项活动状态、积分明细、打卡进度和连续记录看板。该页面依赖机器人的 v5 结构化日志，见“日志兼容范围”。
- **运行状态识别更准确**：区分 `sleeping`（等待下次运行）、`interrupted`、`stopped`、`success` 等结果，并能识别任务被跳过或提前结束，页面上的进度、持续时间和上次结果同步更新。
- **积分目标**：在“配置”页面设置每日积分目标，达到目标时提示；清空目标即关闭提醒。
- **邮箱显示开关**：页脚可隐藏或显示邮箱地址，隐藏时账户显示为 `ACCOUNT_n`，便于截图和分享。
- **主题扩展**：新增 ashen 主题和主题预览（下拉框中直接显示配色预览），主题令牌补充了 `warning` 语义色；本分支的四个自研主题已补齐该令牌。
- **数据库维护**：升级到多服务器结构前会自动备份为 `dashboard-before-multiserver-*.sqlite`；“连接”页面可把单台服务器导出为 `dashboard-single-server-*.sqlite`。
- **配置页面扩展**：支持机器人 v5 新增的配置项，仍采用“只提交差异字段”的安全保存方式。
- **版本号规则调整**：本分支版本号改为「上游三段版本号 + 第四段修订号」，例如上游 `2.3.0` 对应本分支 `2.3.0.1`；后续修复只递增第四段。Git 标签使用 `vX.Y.Z.N`（如 `v2.3.0.1`），不再使用之前独立的 `1.x` 序号。

### 日志兼容范围

控制台根据日志标题和消息字段生成账户历史与运行统计。目前同时支持[原版项目](https://github.com/TheNetsky/Microsoft-Rewards-Script)和[中国本土化项目](https://github.com/chiihero/Microsoft-Rewards-Script)的以下两组日志格式：

控制台按日志标题选择规则，中文规则以消息中的字段结构（`获得积分=`、`现余额=`、`处理账户数=` 等）为准，因此 `4.3.6` 改写标签文案后仍然能够解析。

| 事件 | 4.3.2 英文格式 | 4.3.2.4 / 4.3.6 中文格式 |
| --- | --- | --- |
| 运行开始 | `Starting Microsoft Rewards Script` | `启动微软奖励脚本` |
| 账户开始 | `Starting account` | `开始处理账户` |
| 账户完成 | `Completed account` | `账户完成`、`账户存在失败活动`（4.3.6 失败分支） |
| 全部完成 | `Completed all accounts` | `全部账户完成`、`账户处理结束，存在失败活动`（4.3.6 失败分支） |
| 账户等待 | `Waiting ... seconds before starting...` | `等待 ... 秒后开始下一个账户` |
| 账户错误 | `email: error` | `email &#124; 错误=...` |
| 账户跳过 | `Skipped account` | `跳过账户` |
| 流程失败 | `Mobile/Desktop flow failed for...` | `账户的移动端/桌面端流程失败` |
| 连续记录保护 | `Snapshot complete` | `快照完成` |
| Worker 退出 | `Worker ... exit` | `worker ... 退出` |
| 登录批准数字 | `Please approve login and select number` | `请批准登录并选择数字` |

> [!IMPORTANT]
> 日志兼容更新对更新后收到的日志生效。修复前已经被跳过的历史日志不会自动重新解析；只有仍在 Control API 重放缓冲区内、且尚未被控制台标记为已处理的日志才可能重新进入解析流程。

> [!NOTE]
> “活动状态”明细依赖 v5 的 `ACTIVITY-RESULT`、`PUNCHCARD-BROWSER` 以及 `ACCOUNT-END` 末尾的活动计数（`8 completed, 6 incomplete, ...`）。中国本土化项目 `4.3.6` 目前不输出这些字段，因此中文日志下“账户”页面会显示“首次完整 v5 运行后显示活动明细”的占位提示；积分历史、时间线、热力图和运行记录不受影响。

> [!NOTE]
> `4.3.6` 的 `RUN-SKIP`（按 `humanize.skipWhenCompletedToday` 跳过本次运行）和 `CLUSTER-PRIMARY` 目前只作为普通日志显示，不参与统计；被跳过的一次运行会在约 5 分钟后因无活动而过期关闭。

## 截图

| 桌面端 | 移动端 |
| --- | --- |
| ![桌面端截图](./docs/Screenshot-dash.png) | ![移动端截图](./docs/Screenshot-mobile.png) |

## 功能

- **完全本地运行**：全部数据保存在本地，账户数据由用户自行掌控。
- **账户概览**：查看每个账户的积分、运行状态、错误信息与当天收益。
- **积分时间线与热力图**：按账户展示每日积分变化、周分隔和历史趋势；悬停可查看具体日期、积分变化和总余额。
- **无密码登录批准**：检测日志中的两位批准数字，并显示 60 秒实时倒计时。
- **持久化历史**：解析后的事件写入本地 SQLite 数据库，控制台或机器人重启后仍保留数据。
- **实时运行状态**：显示当前任务进度、已处理账户、获得积分和下一个账户等待时间。
- **运行控制**：支持开始、停止、重启、强制停止以及关闭 Control API。
- **多服务器**：在“连接”页面管理多台机器人的 Control API，并按服务器查看历史与运行控制。
- **活动状态明细**：按奖励日查看逐项活动状态、积分明细、打卡进度和连续记录看板（需要 v5 日志）。
- **积分目标与邮箱显示开关**：可设置每日积分目标提醒，并可一键隐藏邮箱地址。
- **计划任务**：支持控制台本地调度器和机器人容器调度器，并可排除指定账户。
- **配置管理**：可视化修改常用配置，也可通过原始 JSON 编辑器提交差异配置。
- **实时日志**：通过 SSE 显示日志，支持级别筛选、搜索、暂停、自动滚动、下载和清空。
- **诊断工具**：查看错误文本、截图、HTML 页面转储，并可清除账户登录会话。
- **主题支持**：保留上游全部主题（Nord、Dracula、Catppuccin、Gruvbox、Tokyo Night、ashen 等），并新增 `Rewards Nexus`、`Bing Nebula`、`Search Pulse`、`Streak Forge` 四个自研主题；主题下拉框带配色预览。
- **响应式布局**：针对移动设备提供简化布局。
- **多语言界面**：支持英语、简体中文、西班牙语、法语、德语、巴西葡萄牙语、俄语、日语和韩语即时切换，并根据浏览器语言自动选择。

## Docker 快速开始

1. 在机器人服务中启用 Control API：

   ```env
   API_MODE=true
   API_TOKEN=请填写足够长的随机字符串
   ```

   然后选择下文的“暴露 `3010` 端口”或“外部 Docker 网络”方案，使 Dashboard 能够连接 Control API。

> [!TIP]
> 如果需要通过控制台修改机器人计划任务和配置，还需在机器人服务中启用 `API_ALLOW_SCHEDULE_WRITE=true` 和 `API_ALLOW_CONFIG_WRITE=true`。

2. 在仓库根目录将环境变量模板复制为 `.env`：

   Linux 或 macOS：

   ```bash
   cp env.example .env
   ```

   Windows PowerShell：

   ```powershell
   Copy-Item env.example .env
   ```

   以上步骤适用于 Dashboard 使用独立 `compose.yaml` 启动的情况。Microsoft Rewards Script 仍使用它自己的 `env.example` 和 `.env` 保存账户信息及 `API_TOKEN`。

3. 编辑 `.env`，至少确认以下配置。`CONTROL_API_TOKEN` 必须与机器人服务的 `API_TOKEN` 完全一致：

   ```env
   CONTROL_API_TOKEN=请填写与机器人相同的令牌
   TZ=Asia/Shanghai
   ```

   `CONTROL_API_URL` 取决于连接方式：暴露宿主机端口时使用 `http://host.docker.internal:3010`，通过外部网络连接时使用 `http://microsoft-rewards-script:3010`。

   > [!TIP]
> `.env` 中的连接信息只会在首次启动时作为“默认服务器”导入一次，之后新增或修改服务器请在“连接”页面完成。

如果将本项目的 `rewards-dashboard` 服务合并到 Microsoft Rewards Script 的 `compose.yaml`，组合配置将以机器人项目目录为根，并直接使用机器人的 `.env`。此时无需再为 Dashboard 创建单独的 `.env`，在 Dashboard 服务中将令牌映射为 `CONTROL_API_TOKEN: "${API_TOKEN}"` 即可。

> [!IMPORTANT]
> 合并 `compose.yaml` 前，还必须将本项目内层的 `rewards-dashboard` 目录完整复制到 Microsoft Rewards Script 项目根目录，否则 `build.context: ./rewards-dashboard` 无法找到 Dashboard 的 `Dockerfile` 和源代码。

合并后的目录结构应类似：

```text
Microsoft-Rewards-Script/
├─ compose.yaml
├─ .env
├─ config/
├─ sessions/
└─ rewards-dashboard/
   ├─ Dockerfile
   ├─ package.json
   ├─ server.js
   ├─ lib/
   └─ public/
```

4. 编译构建 Dashboard Docker 镜像：

   ```bash
   docker compose build rewards-dashboard
   ```

   页脚版本按以下顺序确定：

   1. 构建参数 `APP_VERSION`（发布工作流传入 Git 标签）；
   2. 源码中已写入的版本（发布工作流生成的 `rewards-dashboard-vX.Y.Z.N.zip` 已把标签写进该文件）；
   3. `rewards-dashboard/package.json` 的 `version` 字段。

   所以 `docker compose build` 和 `docker compose up -d --build` 不需要额外参数，
   镜像页脚就是 `package.json` 里的版本。需要自定义显示时，在 `.env` 里设置
   `APP_VERSION`，或直接传构建参数：

   ```bash
   docker compose build --build-arg APP_VERSION=v2.3.0.1-test rewards-dashboard
   ```

   仓库里的 `public/version.js` 保存的是 `Development` 占位值，只用于 `node server.js`
   直接运行源码的场景。GitHub Release 页面自动生成的 `Source code (zip)` 保留该占位值，
   用它构建会回落到 `package.json` 的版本；部署请优先下载 `rewards-dashboard-vX.Y.Z.N.zip`，
   它构建出的镜像保留标签版本。

   Release 说明由发布工作流根据当前 Git 标签与上一个标签之间的提交自动生成，直接提交到
   `main` 的变更也会列出；重新运行同一个标签的工作流时，会更新已有 Release 的说明。

5. 启动容器：

   ```bash
   docker compose up -d
   ```

   也可以使用一条命令完成重新构建和启动：

   ```bash
   docker compose up -d --build
   ```

6. 查看容器状态，确认服务正常运行：

   ```bash
   docker compose ps
   ```

7. 浏览器访问 `http://<主机 IP>:8890`。

### Control API 连接方式

以下两种方式任选其一，不需要同时配置。

#### 方案一：暴露 `3010` 端口

在 `microsoft-rewards-script` 服务中映射 Control API 端口：

```yaml
ports:
  - "3010:3010"
```

Dashboard 使用宿主机地址连接：

```env
CONTROL_API_URL=http://host.docker.internal:3010
```

Linux Docker 还需在 `rewards-dashboard` 服务中加入：

```yaml
extra_hosts:
  - "host.docker.internal:host-gateway"
```

Dashboard 服务合并片段参见 [sample-stack-compose-port.yaml](sample-stack-compose-port.yaml)。此方案会将 Control API 暴露到宿主机；请设置足够强的 `API_TOKEN`，并通过防火墙限制不必要的外部访问。

#### 方案二：外部 Docker 网络

先创建外部网络：

```bash
docker network create rewards-network
```

将 `microsoft-rewards-script` 和 `rewards-dashboard` 服务同时加入该网络：

```yaml
networks:
  - rewards-network

networks:
  rewards-network:
    name: rewards-network
    external: true
```

Dashboard 通过机器人容器名称连接，无需向宿主机暴露 `3010` 端口：

```env
CONTROL_API_URL=http://microsoft-rewards-script:3010
```

Dashboard 服务及外部网络合并片段参见 [sample-stack-compose.yaml](sample-stack-compose.yaml)。推荐使用此方案，将 Control API 保留在 Docker 网络内部。合并时还需把机器人现有的 `microsoft-rewards-script` 服务加入 `rewards-network`。

## 裸机快速开始

需要 Node.js `22.13+`，因为项目使用内置的 `node:sqlite`。控制台本身不依赖第三方 npm 包。

先在机器人项目中启动 Control API：

```bash
API_TOKEN=some-long-random-string node scripts/api/server.js
```

然后配置并启动控制台。`CONTROL_API_TOKEN` 必须与机器人的 `API_TOKEN` 相同：

```bash
cp rewards-dashboard/env.example rewards-dashboard/.env
# 编辑 CONTROL_API_URL 和 CONTROL_API_TOKEN
cd rewards-dashboard
npm start
# 浏览器访问 http://localhost:8890
```

## 身份验证

控制台浏览器登录保护由以下变量独立控制：

```env
DASHBOARD_USERNAME=用户名
DASHBOARD_PASSWORD=密码
```

只有两个值都不为空时，HTTP Basic Authentication 才会启用。任意一个为空，浏览器访问控制台时都不会出现登录提示。

这不会关闭控制台与机器人 Control API 之间的身份验证。无论是否启用浏览器登录保护，`CONTROL_API_TOKEN` 仍必须与机器人的 `API_TOKEN` 一致。

## 可选的 Control API 权限

以下功能由机器人 Control API 控制，默认关闭：

| 在 Control API 中设置 | 解锁功能 |
| --- | --- |
| `API_ALLOW_SCHEDULE_WRITE=true` | 允许控制台修改机器人容器中的计划任务。 |
| `API_ALLOW_CONFIG_WRITE=true` | 允许“配置”页面保存更改；未启用时配置为只读，保存会返回 `403`。 |
| `API_ALLOW_CONFIG_REVEAL=true` | 允许“配置”页面显示敏感字段；未启用时 Webhook URL 和令牌显示为 `***REDACTED***`。 |

## 页面说明

### 连接

管理控制台连接的机器人 Control API：添加、编辑、测试、启用、停用、拖动排序和移除服务器。令牌保存在控制台数据库中且不会再显示，修改地址时需要重新填写令牌。每台服务器都有独立的账户、历史、计划任务和运行控制。

`CONTROL_API_URL` 和 `CONTROL_API_TOKEN` 只在首次启动时作为默认连接导入，之后的改动请在该页面完成。

### 概览

显示账户数量、总积分、上次运行收益、异常账户和下次计划运行等统计卡片。任务运行期间还会显示实时进度、已完成/运行中/等待中的账户数量，以及每个账户的积分时间线或热力图。多台服务器已启用时，统计卡片会合并各服务器的数据。

### 账户

将机器人 `.env` 中配置的账户与日志中实际观察到的数据合并展示，包括当前余额、当天收益、运行状态、连续签到、连续记录保护、地区、语言、TOTP 与恢复邮箱是否已配置、代理地址及认证状态，以及历史运行数据。还支持单账户运行、批量运行和删除控制台中的账户历史。

账户凭据仍由机器人的 `.env` 管理，本页面不会编辑密码、TOTP 密钥、恢复邮箱或代理凭据。

每个账户可以展开“活动状态”抽屉，按奖励日查看逐项活动状态、积分明细（PC / 移动端 / 应用）、打卡进度和连续记录看板。机器人 v4 只提供按来源的积分拆分，v5 才有逐项活动状态；缺少数据时页面会说明原因（例如账户因机器人评分过高而未运行、最近一次运行被跳过或提前结束）。中文日志目前不提供这些活动字段，因此该抽屉只显示占位说明。

勾选“包含已移除和已停用的服务器”可以浏览这些服务器保留的历史账户数据；移除连接只会清除地址和令牌。

### 日志

通过 SSE 实时显示 Control API 日志，支持日志级别筛选、文本搜索、暂停并缓冲、自动滚动、加载更多、下载和清空。

### 运行记录

显示最近 `14 / 30 / 90` 天的每日积分图表、机器人运行历史和进程退出记录。即使进程崩溃而没有输出 `RUN-END`，Control API 的退出状态仍可用于结束运行记录，避免任务永久显示为“运行中”。

时间线、热力图和每日积分图表的数据主要来自成功解析的 `ACCOUNT-END` 事件。

运行记录表格支持“加载更早的运行”和“显示全部已记录运行”，并按服务器筛选；进程退出列表来自当前已启用的 Control API。

### 计划任务

支持两种调度位置：

- **当前控制台**：计划任务运行在控制台进程中，支持错过运行策略。
- **机器人容器**：使用机器人容器内部的 Docker cron，控制台离线时仍可触发。

可设置 Cron 表达式、预设时间、排除账户、错过运行策略和“已有任务运行时跳过”。如果两种调度器同时启用，页面会提示可能重复运行。

### 配置

用于管理机器人的 `config.json`。常用选项提供可视化控件，也可直接编辑原始 JSON。保存时只发送实际变化的字段，不会提交完整配置；敏感字段保持脱敏，防止 `***REDACTED***` 覆盖真实令牌。Control API 的配置校验错误会直接显示在页面中。

### 诊断

可以查看机器人保存的错误文本、截图和 HTML 页面转储。还可查看账户会话状态并清除会话，用于处理常见登录问题。

清除会话会立即登出对应账户，下次运行时需要重新登录，并可能需要重新完成双重验证。

## 工作原理

### 每台服务器一条 SSE 连接

控制台为每个已启用的 Control API 维护独立的事件流（`lib/multiEventHub.js`、`lib/eventHub.js`），各自有 `Last-Event-ID` 游标和断线重连退避，再合并成一条浏览器事件流广播给所有标签页，并标明事件来源服务器。即使同时打开十个页面，每台机器人侧仍只需一条连接。

### 两条数据路径

原始日志通过 SSE 实时发送到浏览器，同时经过 `lib/parser.js` 解析后写入 `lib/store.js` 管理的 SQLite 数据库。Control API 的内存日志缓冲区会随进程退出而消失，而控制台数据库中的积分历史、运行记录、活动和本地计划任务可以跨重启保留。

### 日志解析与版本兼容

`lib/parser.js` 首先移除 Docker 添加的 RFC3339 时间戳和 ANSI 颜色码，然后解析应用日志：

```text
[本地时间] [用户] [级别] 平台 [标题] 消息
```

解析器根据稳定的事件标题（例如 `ACCOUNT-END`）选择对应规则，再将英文或中文消息转换成相同的内部事件结构。中文规则锚定在字段尾（`获得积分=`、`原余额=`、`现余额=`、`持续秒数=` 等），不匹配标签文字，因此 `4.3.6` 按运行结果切换标签（`账户完成` / `账户存在失败活动`）也不会漏掉数据：

```js
{
  kind: "account-end",
  email: "user@example.com",
  gained: 50,
  oldPoints: 1000,
  newPoints: 1050,
  durationSec: 30
}
```

因此 `4.3.2` 英文日志和 `4.3.2.4`、`4.3.6` 中文日志最终都会写入相同的数据库字段，前端图表无需区分日志语言或标签文案。

`4.3.6` 新增的 `RUN-SKIP`（按 `humanize.skipWhenCompletedToday` 跳过本次运行）和 `CLUSTER-PRIMARY` 目前只作为普通日志显示，不参与统计；被跳过的一次运行会在约 5 分钟后被判定为无活动而过期关闭。

### 实时积分

机器人在运行过程中会输出余额和积分变化，Control API 将解析后的实时状态放入 `/status`，并通过 `/events` 的 `status` 事件推送完整状态快照。控制台同时轮询 `/status` 并接收 SSE 状态更新，因此任务尚未结束时也能显示实时积分；账户结束后，以 `ACCOUNT-END` 中的最终数据作为权威结果。

### 独立的两层认证

- `CONTROL_API_TOKEN`：控制台服务器访问机器人 Control API 时使用的 Bearer Token。
- `DASHBOARD_USERNAME` / `DASHBOARD_PASSWORD`：浏览器访问控制台时使用的 Basic Authentication。

两层认证互相独立。

### 无第三方 npm 运行依赖

控制台服务器不依赖第三方 npm 包。图表使用 `public/charts.js` 生成内联 SVG，并通过 CSS 变量读取主题颜色，因此可以跟随主题显示；原版提供的主题均保留。

## 环境变量

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `CONTROL_API_URL` | 空 | 首次启动时导入的默认 Control API 地址；之后在“连接”页面管理。旧数据库的回落值为 `http://microsoft-rewards-script:3010`。 |
| `CONTROL_API_TOKEN` | 空 | 默认连接的 Bearer Token，必须与该机器人的 `API_TOKEN` 相同；迁移后以数据库中的连接令牌为准。 |
| `DASHBOARD_USERNAME` | 空 | 可选的控制台 Basic Auth 用户名。 |
| `DASHBOARD_PASSWORD` | 空 | 可选的控制台 Basic Auth 密码；用户名和密码必须同时设置。 |
| `PORT` | `8890` | 控制台 HTTP 监听端口。 |
| `TZ` | `UTC` | 控制台时区，用于将积分记录归入正确日期。 |
| `DASHBOARD_TITLE` | `Microsoft Rewards` | 控制台显示名称。 |
| `POLL_MS` | `5000` | 状态轮询间隔，单位为毫秒；日志使用 SSE 推送。 |
| `LOG_REPLAY` | `300` | SSE 连接建立时重放的日志行数。 |
| `DATA_DIR` | `./data` | `dashboard.sqlite` 所在目录；Docker 中默认为 `/data`。 |

## 数据与隐私

- 控制台数据库默认位于 `DATA_DIR/dashboard.sqlite`。
- 浏览器界面可能显示完整邮箱地址，但不会从 Control API 接收密码、恢复邮箱内容、TOTP 密钥或代理密码。
- 日志和诊断内容可能包含邮箱、错误信息或页面截图，请妥善保护控制台访问权限和数据目录。
- 删除账户历史只会删除控制台数据库中的状态、历史和活动，不会修改机器人 `.env` 中的账户配置。
- 连接令牌以明文保存在 SQLite 中，请同时保护好 `.env`、Docker 主机和数据备份；控制台对外可访问时建议启用 `DASHBOARD_USERNAME` / `DASHBOARD_PASSWORD`。
- 需要分享界面截图时，可以使用页脚的邮箱显示开关临时隐藏邮箱地址。
- 多服务器迁移前的备份（`dashboard-before-multiserver-*.sqlite`）和单服务器导出（`dashboard-single-server-*.sqlite`）同样包含历史数据，请按敏感文件对待。

## 升级说明

升级到包含中文日志兼容的版本后：

1. 执行 `docker compose up -d --build` 重新构建并启动控制台容器。
2. 浏览器执行一次强制刷新，或等待新版 Service Worker 接管页面。
3. 启动一次机器人任务。
4. 在“账户”和“运行记录”页面确认新任务已产生积分历史。

如果修复前的中文日志已经被控制台读取，它们可能已作为普通日志跳过，不会自动补写到历史数据库。建议保留现有数据库，并从下一次运行开始积累数据；只有在明确接受丢失旧控制台历史时，才考虑重新创建数据库。

### 升级到多服务器版本

本次同步的上游版本把控制台改为多服务器结构，启动时会自动迁移数据库：

1. 停止旧的容器，再执行 `docker compose up -d --build`。旧版 `CONTROL_API_URL` / `CONTROL_API_TOKEN` 会被导入为“默认服务器”。
2. 迁移前会在数据目录生成 `dashboard-before-multiserver-*.sqlite` 备份。自定义表结构可能需要手动迁移。
3. 需要回退时：停止控制台，把当前 `dashboard.sqlite` 及其 `-wal`、`-shm` 文件移出，将备份或单服务器导出重命名为 `dashboard.sqlite`，并在 `.env` 中配置该服务器。自动运行的计划会被保留。
4. 也可以用 `scripts/clean-historical-credentials.js` 清理历史凭据残留。

> [!WARNING]
> 备份和导出文件都包含历史数据与明文连接令牌，请同样按敏感文件保护。

## 故障排查

### 无法连接 Control API

检查 `CONTROL_API_URL`。Docker 容器中的 `localhost` 指向控制台容器本身，应使用机器人服务名称，或配合 `extra_hosts` 使用 `host.docker.internal`。

### Control API 拒绝令牌

确认 `CONTROL_API_TOKEN` 与机器人的 `API_TOKEN` 完全一致。

### 浏览器没有出现登录提示

必须同时设置非空的 `DASHBOARD_USERNAME` 和 `DASHBOARD_PASSWORD`。缺少任意一个值都会关闭浏览器登录保护。

### 保存配置返回 403

在机器人 Control API 环境中启用 `API_ALLOW_CONFIG_WRITE=true`。

### 无法显示敏感配置

在机器人 Control API 环境中启用 `API_ALLOW_CONFIG_REVEAL=true`。建议同时启用 `API_TOKEN`，不要将允许显示敏感配置的 API 暴露到不可信网络。

### 每日积分在错误的时间换日

正确设置控制台的 `TZ`，例如 `TZ=Asia/Shanghai`。

### 计划任务没有触发

检查调度器位置、Cron 表达式、启用状态、排除账户、错过运行策略、上次运行结果，以及是否同时启用了两个调度器。

### 时间线或热力图没有数据

依次检查：

1. 日志中是否存在 `ACCOUNT-END`；
2. 英文日志是否包含 `Completed account`；
3. 中文日志是否包含 `账户完成`、`获得积分`、`原余额`、`现余额` 和 `持续秒数`；
4. 控制台是否已更新到包含双格式解析器的版本；
5. 更新后是否至少完整运行过一次机器人任务；
6. `DATA_DIR` 是否可写，且 `dashboard.sqlite` 是否被正确持久化。

### “活动状态”抽屉没有数据

活动明细需要机器人 v5 的 `ACTIVITY-RESULT`、`PUNCHCARD-BROWSER` 和活动计数字段。中国本土化项目 `4.3.6` 不输出这些字段，因此该抽屉只会显示占位说明；积分历史与图表仍会正常记录。若使用 v5 英文日志，请先完整运行一次任务，再刷新页面。

### 运行控制按钮无响应

顶部控制条作用于当前选中的目标服务器。当存在多台服务器时，请先在控制条中选择服务器，或在“连接”页面启用对应服务器。

### 多语言界面没有生效

- 使用页面右上角的语言选择器重新选择所需语言；
- 强制刷新浏览器页面；
- 如果以 PWA 安装，关闭后重新打开；
- 确认 `public/i18n.js` 与 `public/locales.js` 均可从服务器正常访问；
- 确认浏览器没有继续使用旧版 Service Worker 缓存。

## 项目结构

```
rewards-dashboard/
├─ compose.yaml                        # Dashboard 独立部署配置
├─ env.example                         # Docker 部署环境变量模板
├─ sample-stack-compose.yaml           # Dashboard 合并片段：外部网络方案
├─ sample-stack-compose-port.yaml      # Dashboard 合并片段：3010 端口方案
├─ docs/                               # README 截图
└─ rewards-dashboard/                  # 需要复制到机器人项目的应用目录
   ├─ Dockerfile
   ├─ package.json                      # version 字段是页脚版本的最后回落值
   ├─ env.example                       # 裸机运行环境变量模板
   ├─ server.js                         # HTTP 服务、API 路由和事件接入
   ├─ scripts/
   │  └─ clean-historical-credentials.js # 清理历史凭据残留
   ├─ lib/
   │  ├─ apiClient.js                   # Control API 客户端和 SSE 日志转换
   │  ├─ multiEventHub.js               # 每台服务器一条 SSE，合并广播给浏览器
   │  ├─ eventHub.js                    # 单台服务器的 SSE 与重连
   │  ├─ connections.js                 # 多服务器连接管理与健康检查
   │  ├─ parser.js                      # 英文/中文日志解析器
   │  ├─ activityModel.js               # 活动状态与积分归因模型
   │  ├─ activityStore.js               # 活动明细存储
   │  ├─ outcome.js                     # 运行结果（成功/停止/中断/失败）判定
   │  ├─ store.js                       # SQLite 数据存储与状态归并
   │  ├─ serverSql.js                   # 按服务器隔离的查询
   │  ├─ serverDataMigration.js         # 单服务器 → 多服务器数据库迁移
   │  ├─ legacyExport.js                # 单服务器导出
   │  ├─ redact.js                      # 敏感字段脱敏
   │  ├─ historicalCredentials.js       # 历史凭据处理
   │  └─ scheduler.js                   # 控制台本地计划任务
   └─ public/
      ├─ app.js                        # 前端入口、控制条和全局状态
      ├─ i18n.js                       # 界面翻译、语言状态与英文回退
      ├─ locales.js                    # 多语言注册表与主流语言词包
      ├─ serverViews.js                # 按服务器复用各标签页
      ├─ pointsGoal.js                 # 积分目标提醒
      ├─ emailMask.js                  # 邮箱地址隐藏
      ├─ themeSelector.js              # 主题下拉框与配色预览
      ├─ charts.js                     # SVG 图表、时间线和热力图
      ├─ sw.js                         # PWA 离线缓存
      ├─ themes/                       # 上游主题与本分支自研主题
      └─ views/                        # 各标签页实现（含 connections、activityTable）
```

## 仓库信息

| 项目         | 信息                                                                                                      |
| ------------ | --------------------------------------------------------------------------------------------------------- |
| 上游仓库     | [mgrimace/rewards-dashboard](https://github.com/mgrimace/rewards-dashboard)（main 分支）    |
| 本仓库       | [zhang00963/rewards-dashboard](https://github.com/zhang00963/rewards-dashboard) `main` 分支 |
| 应用包版本   | `2.3.0.2`（在上游三段版本号后追加第四段修订号）；Docker 构建优先使用 `APP_VERSION` 构建参数，其次沿用源码中的版本，最后回落到 `package.json` 的 `version`；`node server.js` 直接运行时显示 `Development` |
| 最后同步上游 | 已合并上游 `v2.3.0`（`d1d8295`），同步日期 2026-12-08；上一次同步基线为 `0afbfe8`（2026-09-15） |
| 版本约定     | 本分支版本号以 `上游版本 + 第四段修订号` 表示：上游发布 `X.Y.Z` 后，本分支合并并发布 `X.Y.Z.1`；同一上游版本的后续修复继续递增第四段（`X.Y.Z.2`、`X.Y.Z.3`…）；纯本分支修复只递增第四段，不改动上游三段号，Git 标签同样使用 `vX.Y.Z.N` |
