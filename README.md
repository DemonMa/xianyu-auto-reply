# 闲鱼自动回复系统

基于 FastAPI + React + MySQL + Redis + Playwright 的闲鱼多账号自动化系统。

主系统负责账号管理、消息收发、自动回复、自动发货、商品发布与后台管理；`promotion` 子项目负责返佣账号、选品规则、素材库、发布规则、删除规则和相关修复任务。

本仓库为个人裁剪分支：按需求精简了前端界面模块，并通过 GitHub Actions 定时同步上游更新、保持裁剪结果不被还原。

## 更新日志

### 2026-12-10（裁剪分支首版）

基于上游 `zhinianboke/xianyu-auto-reply` 的 Fork 做了以下修改，仅调整前端入口与菜单，后端 API、数据库表、调度任务保留不动：

1. 删除根目录 `推荐云服务器CDN-www.hsykj.com.url`。
2. 关于页、公开首页移除微信群 / QQ群 / 微信公众号 / Telegram / 赞赏支持二维码区块，删除 `HomeContacts.tsx`。
3. 侧边栏移除「公告管理」「广告&通告」「资金流水」「使用教程」「意见反馈」「广告申请」「免责声明」。
4. 移除「商品监控」整组菜单及其前端路由。
5. 移除仪表盘文字广告模块。
6. 移除登录后弹出的公告弹窗（`PopupAnnouncementModal.tsx`）及登录时重置弹窗标记的代码。
7. 删除公开广告首页 `Home.tsx`，根路径 `/` 现在直接跳转到 `/login`。
8. README 删除演示网站、作者说明、网盘源码地址与交流群二维码表格，改成本更新日志。
9. 新增 `.github/workflows/auto-sync.yml`：定时合并上游更新，冲突时以本仓库为准，并在每次同步后重新应用裁剪，保证被删除的功能不会被带回。
10. 新增自有镜像发布链路：同步有新提交后自动构建并推送 `ghcr.io/demonma/xianyu-*:main`；新增 `deploy-custom.sh` 一键部署脚本，默认关闭远程广告与公告合并。
11. 新增国内网络最终方案：`deploy-domestic.sh` 与 `push-images-to-acr.sh`，脚本由自有服务器托管、镜像放 ACR / TCR，两台服务器用同一条命令完成拉取与部署。
12. `auto-sync.yml` 改为同步上游后推送源码到 Gitee，并自动构建推送四个镜像到 ACR；GHCR 不再作为默认发布链路。
13. 部署定案为混合镜像方案：前端使用自有裁剪镜像 `ghcr.io/demonma/xianyu-frontend:main`，后端三项复用国内阿里云镜像并通过 `ENABLE_REMOTE_*=false` 关闭远程广告与公告；新增 `update-now.sh` 一键更新脚本，并修复站内信接口缺失导致的 404 弹窗。

前端 `npm run build`（`tsc && vite build`）验证通过；原文件备份在 `历史/v1-20261210/`。

## 功能概览

### 主系统

| 功能 | 简介 |
| --- | --- |
| 多账号管理 | 闲鱼多账号登录、兼职共享扫码（普通用户管理本人会话）、状态管理、Cookie 维护与续期 |
| 自动回复 | 文本、图片、API 关键词、默认回复及商品专属回复 |
| AI 回复 | 大模型上下文对话、智能回复及可选的生成前确认消息 |
| 在线聊天 | 会话管理、消息收发、断线自动恢复与聊天记录补偿 |
| 自动发货 | 卡券与虚拟商品发货、自动补发及发货记录，闲鱼代销订单逐级校验对接码 |
| 商品发布 | 素材库、地址库、AI 上架、单品与批量发布、定时发布（支持单条与批量删除，管理员可管理所有用户规则）及自动续售 |
| 订单与评价 | 订单同步、状态跟踪、自动评价及求小红花 |
| 商品采集与分销 | 商品采集、货源管理、分销对接及提货逐级对接码校验、代理提货链接开关与结算 |
| 用户管理 | 用户查询（支持余额不为0筛选）、角色权限、账号启停、余额调整、全用户余额与流水异常检测，操作列查询用户资金流水与结算记录，改密撤销主系统旧登录会话 |
| 资金管理 | 充值、提现、资金流水与管理员付款订单查询（日期默认当天），支持指定页跳转 |
| 通知管理 | 多渠道消息、发货、账号状态及上新监控通知 |
| 安全设置 | 注册与登录限流、账号锁定、邮箱后缀及 IP 限制、人脸截图短期签名访问及上级禁用保护 |
| 定时任务 | 系统任务间隔配置、启停、手动执行及安全频率检查 |
| 日志查询 | 注册、登录（支持结果筛选）、邮件、安全、回复、发货、发布与风控日志（安全日志自动保留最近 20 天） |
| 请求日志 | 网页接口的请求参数、响应参数与文件元数据记录 |
| 系统管理 | 系统设置（含充值注册与提现开关）、首页自助解封、公告、反馈、广告管理、站内信模板及批量发送、个人收件箱与支付充值 |
| 服务维护 | 使用管理员分销秘钥查询服务状态、在线账号与全局总数，以及重启三个后端服务 |
| 仪表盘 | 管理员全局、今日及本人统计按查询来源独立加载，提供订单金额趋势 |
| 远程接口 | Token 远程获取、账号查询、Cookie 同步、商品发布、订单及消息日志查询 |

### 返佣子系统

| 功能 | 简介 |
| --- | --- |
| 返佣账号 | 账号登录、状态管理与 Cookie 维护 |
| 选品规则 | 按规则选品并写入素材库 |
| 素材库 | 商品文案、图片、淘口令、短链、库存及发布状态管理 |
| 发布与删除规则 | 定时发布、删除返佣商品 |
| 补偿任务 | 商品 ID 回写、短链修复与卡券补偿 |

### 移动端

提供 Android 客户端，支持消息、订单、商品和账号管理。详见 [移动端说明](xianyu-mobile/README.md)。

## 技术栈

后端采用 FastAPI、SQLAlchemy、MySQL、Redis、Playwright 和 APScheduler；网页采用 React、TypeScript、Vite 和 TailwindCSS；支持 Docker Compose 部署。

## 快速开始

### 当前实际部署方案（2026-12-11 起生效）

本仓库两台服务器实际采用**混合镜像**部署，而非下方各历史方案：

- 前端：`ghcr.io/demonma/xianyu-frontend:main`（本仓库裁剪后自行构建）。
- 后端三项（backend-web / websocket / scheduler）：`registry.cn-shanghai.aliyuncs.com/zhinian-software/xianyu-*:latest`（国内阿里云镜像）。
- `.env` 中 `ENABLE_REMOTE_ADS=false`、`ENABLE_REMOTE_ANNOUNCEMENTS=false`、`ENABLE_REMOTE_POPUP_ANNOUNCEMENTS=false`，避免后端把广告与公告带回前端。

这样做的原因：上游预构建镜像会覆盖裁剪结果；而 GHCR 后端镜像的单层体积过大，国内拉取会卡住。混合方案只让前端走自有裁剪镜像，后端走国内镜像，兼顾裁剪保留与拉取速度。

**日常更新**：上游同步与前端镜像构建由 GitHub Actions 自动完成，服务器侧只需在各自部署目录执行更新脚本：

```bash
# 服务器 A（root 用户，部署目录 /root）
bash /root/update-now.sh

# 服务器 B（ubuntu 用户，docker 需 sudo，部署目录 /opt/xianyu-auto-reply）
sudo bash /home/ubuntu/update-now.sh
```

脚本依次拉取前端裁剪镜像与后端三项镜像、重建容器（保留 MySQL / Redis 数据与 `.env` 配置）、重新应用站内信 404 拦截补丁、打印容器状态。补充说明：容器内 nginx 的站内信拦截补丁在容器重建后会丢失，脚本已包含自动重打逻辑，无需手动处理。

> 下方「国内网络一条命令部署（ACR）」等章节为早期规划方案，实际未采用（ACR 实例未开通）。仅作记录保留，不作为当前部署依据。

### 最终方案：国内网络一条命令部署（早期方案，未采用）

适用于两台服务器都在国内、需要避开 GitHub / GHCR 的场景。服务器 A 兼作构建机和脚本托管机，镜像放在国内镜像仓库。

一次性准备：

1. 在阿里云 ACR 或腾讯云 TCR 创建命名空间，并建立 4 个仓库：`xianyu-frontend`、`xianyu-backend-web`、`xianyu-websocket`、`xianyu-scheduler`。
2. 把 `deploy.sh`、`update.sh`、`deploy-domestic.sh` 放到服务器 A 的 Web 目录，使 `http://SERVER_A/xianyu/deploy-domestic.sh` 可访问。已有 Nginx 可加如下配置后 `nginx -t && systemctl reload nginx`：

```nginx
location /xianyu/ {
    alias /var/www/html/xianyu/;
    autoindex off;
}
```

3. 在构建机登录国内仓库并推送镜像：

```bash
echo '<密码>' | docker login registry.cn-shanghai.aliyuncs.com -u '<账号>' --password-stdin
REGISTRY='registry.cn-shanghai.aliyuncs.com/NAMESPACE' bash push-images-to-acr.sh
```

两台服务器执行同一条命令：

```bash
curl -fsSL http://SERVER_A/xianyu/deploy-domestic.sh | sed 's/\r$//' | SCRIPT_BASE='http://SERVER_A/xianyu' REGISTRY='registry.cn-shanghai.aliyuncs.com/NAMESPACE' bash
```

`SERVER_A` 与 `NAMESPACE` 替换为实际值。该命令只做「从国内仓库拉镜像 + 本机启动容器」，不构建镜像，不访问 GitHub。默认安装目录 `/opt/xianyu-auto-reply`；已有 `.env` 会被保留，只强制更新镜像地址与标签。

仓库设为 Public 时无需登录；设为 Private 时，两台服务器先执行：

```bash
echo '<密码>' | docker login registry.cn-shanghai.aliyuncs.com -u '<账号>' --password-stdin
```

后续更新：在构建机重新执行 `push-images-to-acr.sh`，再在每台服务器执行：

```bash
cd /opt/xianyu-auto-reply && bash update.sh
```

### 自动同步：GitHub 更新 → Gitee → ACR

`.github/workflows/auto-sync.yml` 每 6 小时运行一次，也可在 Actions 页面手动 Run workflow。流程是：

1. 合并上游 `zhinianboke/xianyu-auto-reply` 的更新。
2. 重新应用裁剪，保证已删文件不会回来。
3. 推送到 GitHub `main`。
4. 推送同一份源码到 Gitee `main`。
5. 构建并推送 4 个镜像到 ACR，标签为 `main` 与 `latest`。

需要在 GitHub 仓库的 Settings → Secrets and variables → Actions → New repository secret 中添加：

| Secret | 值 |
| --- | --- |
| `GITEE_USER` | Gitee 账号名 |
| `GITEE_TOKEN` | Gitee 私人令牌（Personal Access Token），需仓库推送权限 |
| `GITEE_REPO` | Gitee 仓库名；不填时默认与 GitHub 仓库同名 |
| `ACR_REGISTRY` | 阿里云 ACR 域名，例如 `registry.cn-shanghai.aliyuncs.com` |
| `ACR_NAMESPACE` | ACR 命名空间 |
| `ACR_USERNAME` | ACR 登录用户名 |
| `ACR_PASSWORD` | ACR 固定密码 |

ACR 固定密码在阿里云 ACR 控制台的「访问凭证（Access Credential）」中设置。`ACR_USERNAME` 填登录用户名，`ACR_PASSWORD` 填固定密码，不填账号登录密码。

Gitee 仓库作为镜像使用，不要在网页端手动改文件；否则自动推送会因为历史分叉而失败。若一键部署命令直接从 Gitee raw 下载脚本，Gitee 仓库需设为 Public。

镜像推送成功后，各服务器不需要重新构建，只需在部署目录执行：

```bash
cd /opt/xianyu-auto-reply && bash update.sh
```

若 GitHub Actions 构建 ACR 失败，可在国内构建机上执行手动补推：

```bash
REGISTRY='registry.cn-shanghai.aliyuncs.com/NAMESPACE' bash push-images-to-acr.sh
```

### 使用远程 MySQL / Redis 部署

先安装 Docker / Compose，准备好远程数据库与 Redis，并把 `deploy_remote.sh` 放到服务器 A 的同一脚本目录，再执行：

```bash
curl -fsSL http://SERVER_A/xianyu/deploy_remote.sh | sed 's/\r$//' | bash
```

首次运行生成 `.env.remote` 后退出。填写真实连接信息并授权部署机访问，再执行一次同样的命令完成部署；后续更新也在原目录重新执行该命令，沿用原配置。数据库或 Redis 在宿主机上时，使用容器可访问的宿主机地址，不能填写 `127.0.0.1`。远程 MySQL 的 `max_connections` 应覆盖所有服务连接池上限，单实例默认配置建议不少于 4000。

### 源码 Docker 部署

先安装 Git、Docker 和 Docker Compose，然后执行：

```bash
git clone https://github.com/DemonMa/xianyu-auto-reply.git
cd xianyu-auto-reply
bash build.sh rebuild
```

首次运行会生成 `.env` 并构建启动；自定义配置后，重新执行 `bash build.sh rebuild`。

源码更新在仓库目录执行：

```bash
git pull --ff-only
bash build.sh rebuild
```

有本地修改时先自行保存或合并修改。源码部署通过 `build.sh` 重建，`update.sh` 用于预构建镜像部署。

| 命令 | 用途 |
| --- | --- |
| `bash build.sh start` | 启动服务 |
| `bash build.sh stop` | 停止服务 |
| `bash build.sh restart` | 重启服务 |
| `bash build.sh logs` | 查看日志 |
| `bash build.sh status` | 查看状态 |

### 极验配置（可选）

极验接入参数见 [环境变量示例](backend-web/.env.example)。Docker 在原部署目录的 `.env` 配置，远程数据库部署使用 `.env.remote`。源码和桌面启动器使用 `backend-web/.env`，返佣子系统使用 `promotion/backend/.env`。未配置的项沿用原默认值。修改后重新创建 Docker 应用容器，或重启对应的源码服务。

### 直接运行源码

准备 Python 3.11+、Node.js 18+、MySQL 8 和 Redis，克隆仓库。以下命令以 Linux / macOS 为例。

1. 分别将 [Backend-Web](backend-web/.env.example)、[WebSocket](websocket/.env.example)、[Scheduler](scheduler/.env.example) 的 `.env.example` 复制为同目录下的 `.env`，已有文件保留。填写相同的数据库及 Redis 连接信息，提前创建数据库；服务间 URL 按实际地址填写。三个服务的 `STATIC_DIR` 指向同一绝对目录，Backend-Web 与 Scheduler 的 `BACKUP_DIR` 也指向同一绝对目录。MySQL 的 `max_connections` 应覆盖所有服务连接池上限并预留管理连接，单实例默认配置建议不少于 4000。
2. 为三个后端分别打开终端，进入 `backend-web`、`websocket`、`scheduler` 目录，各执行一次：

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   python -m pip install -e .
   ```

   Windows 激活命令为 `.venv\Scripts\activate.bat`（CMD）或 `.\.venv\Scripts\Activate.ps1`（PowerShell）。

   在 WebSocket 的虚拟环境中安装浏览器：

   ```bash
   python -m playwright install chromium
   python -m patchright install chromium
   ```

   Linux 缺少浏览器系统依赖时，使用 `python -m playwright install --with-deps chromium`。

3. 在各服务终端执行 `python main.py`，先启动 Backend-Web 并等待数据库初始化成功，再启动 WebSocket 和 Scheduler。
4. 在仓库根目录打开另一个终端启动网页：

   ```bash
   cd frontend
   npm ci
   npm run dev
   ```

   默认访问 `http://127.0.0.1:9000`；后端地址不同则在 `frontend/.env.local` 配置 `VITE_BACKEND_SERVICE_URL`。

更新直接运行的源码时，在仓库根目录执行 `git pull --ff-only`。在三个后端的虚拟环境中重新安装 Python 依赖，在 WebSocket 的虚拟环境中重新执行浏览器安装命令。然后在前端目录执行 `npm ci`，再重启四个进程。有本地修改时先保存或合并修改，保留已有 `.env`。

商品搜索和数据罗盘采集通过内部 HTTP 调用 WebSocket，更新时将 Backend-Web 和 WebSocket 升级到同一版本。

主系统的表结构和初始数据统一由 Backend-Web 在启动时检查并补齐。升级时先更新并等待 Backend-Web 初始化成功，再启动同版本的 WebSocket 和 Scheduler。首次为历史量较大的自动回复日志表补齐索引时，建议安排在低峰期。

### Docker 访问配置

Docker 前端默认绑定 `0.0.0.0`，端口由 `FRONTEND_PORT` 配置（默认 `9000`）。在云安全组和服务器防火墙放行对应 TCP 端口后，可直接访问 `http://服务器公网IP:9000`，无需域名。后端不发布宿主机端口。

如果只通过同机 Nginx / 宝塔反向代理访问，部署或更新前在 `.env`（远程数据库部署用 `.env.remote`）中设置 `FRONTEND_BIND_ADDRESS=127.0.0.1`，然后重新创建应用容器。这种模式保留反代传来的客户端 IP；公网直连模式只使用容器收到的连接地址。在宿主机实际代理 `location` 中配置：

```nginx
proxy_pass http://127.0.0.1:9000;
proxy_http_version 1.1;
proxy_set_header Host $host;
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
proxy_set_header X-Forwarded-For $remote_addr;
proxy_set_header X-Real-IP $remote_addr;
proxy_read_timeout 86400s;
```

代理端口与 `FRONTEND_PORT` 保持一致。公网使用时，将 `FRONTEND_PUBLIC_URL` 配置为实际的公网 IP 加端口或域名地址；直接运行源码时还需检查 `BACKEND_WEB_PUBLIC_URL`，以确保文件和提货链接可访问。

### 返佣子系统

返佣子系统单独运行：将 [推广后端配置](promotion/backend/.env.example) 复制为同目录的 `.env` 并填写与主系统相同的数据库、Redis 及共享静态目录；在 `promotion/backend` 创建并激活虚拟环境，执行 `python -m pip install -e .` 和 `python main.py`。另开终端在 `promotion/frontend` 执行 `npm ci` 和 `npm run dev`，默认访问 `http://127.0.0.1:9001`。

### 首次登录

全新数据库初始化成功后，默认管理员账号为 `admin`，密码为 `admin123`，登录后修改密码。已有管理员账号和密码不会被重置。

## 许可证

本项目采用 [GNU Affero General Public License v3.0 (AGPL-3.0)](LICENSE) 开源协议。

**⚠️ 禁止商业用途：本项目仅供学习研究使用，严禁任何形式的商业用途。**

## 免责声明

本项目仅供技术学习和研究使用，使用者需自行承担使用风险。请遵守相关平台的使用条款和法律法规。

- 本项目不对使用本系统造成的任何后果负责
- 请勿用于违反闲鱼平台规则的行为
- 请勿用于商业用途
- 使用本系统可能存在账号风险，请谨慎使用

## 🧸 特别鸣谢

本项目参考了以下开源项目：

- **[XianYuApis](https://github.com/cv-cat/XianYuApis)** - 提供了闲鱼API接口的技术参考
- **[XianyuAutoAgent](https://github.com/shaxiu/XianyuAutoAgent)** - 提供了自动化处理的实现思路
- **[myfish](https://github.com/Kaguya233qwq/myfish)** - 提供了扫码登录的实现思路


感谢这些优秀的开源项目为本项目的开发提供了宝贵的参考和启发！

## Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=zhinianboke/xianyu-auto-reply&type=Date)](https://star-history.dera.page/#zhinianboke/xianyu-auto-reply&Date)
