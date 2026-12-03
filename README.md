# 你好，我是 bbben 👋

关注 **Linux、云计算与 DevOps/SRE**，也在学习 **AI 大模型基础设施**。

这里记录我的技术探索、实践作品和知识整理。项目大多从具体问题出发，尽量把文档、测试和发布流程补齐。

## 🧭 关注方向

### 运维与基础设施

- **Linux**：系统管理、服务运行与问题排查，理解应用背后的运行环境。
- **云计算与容器**：围绕 Docker 与 Kubernetes 实践应用交付，关注镜像构建、运行配置与服务部署。
- **DevOps**：通过 GitHub Actions 实践 CI/CD，把代码检查、测试、构建与镜像发布串成可重复的流程。
- **SRE**：从可观测性、故障排查与可靠性的角度看待服务能否持续、稳定地运行。

这些方向彼此相连：应用需要运行环境，部署需要可重复的流程，长期运行则需要对系统状态和故障有足够的理解。

### AI 大模型基础设施

- **模型部署与推理服务**：关注模型如何部署、推理服务如何运行，以及背后的资源管理。
- **Agent 与工具链**：了解大模型与工具、上下文、工作流的结合方式。

目前以学习和实践为主，会随着实际探索不断调整。

## 🛠️ 实践作品

### ☀️ [光伏空调可视化](https://github.com/Mike666wq/photovoltaic-air-conditioner)

面向光伏空调实验的数据导入、交互可视化与实时监控项目，也承载了从应用构建、容器交付到 Kubernetes 发布维护的实践。

**主要技术：** React · TypeScript · Node.js · GitHub Actions · Docker · GHCR · Kubernetes

- **持续集成**：PR 与主分支提交触发类型检查、单元测试、实时 API 测试及前端构建；构建生产镜像并执行健康接口、页面与场景读写的容器冒烟检查。
- **容器交付**：Docker 多阶段构建分离构建环境与运行环境，配置健康检查，镜像默认以非 root 用户运行。
- **版本发布**：版本 Tag 触发校验与镜像发布，通过 Buildx 构建并推送 GHCR，记录镜像 digest，将版本号与提交 SHA 注入页面。
- **Kubernetes 运维**：部署文档覆盖镜像更新、发布状态检查、日志查看与修订回滚，以及 PVC 持久化、Secret 和 HTTPS/Ingress 接入。

流水线自动完成校验、构建和镜像发布，集群更新由人工执行。实时模块采用单副本、Recreate 发布策略。

→ [CI 工作流](https://github.com/Mike666wq/photovoltaic-air-conditioner/blob/main/.github/workflows/ci.yml) · [镜像发布](https://github.com/Mike666wq/photovoltaic-air-conditioner/blob/main/.github/workflows/release.yml) · [Kubernetes 运维说明](https://github.com/Mike666wq/photovoltaic-air-conditioner/blob/main/deploy/README.md)

### 📚 [个人知识站](https://github.com/Mike666wq/knowledge-web)

基于 VitePress 的个人 Markdown 笔记站，把知识整理与容器化交付结合起来：笔记更新进入构建流程，生成可部署的静态站点镜像。

**主要技术：** VitePress · GitHub Actions · Docker Buildx · GHCR · Nginx

- **构建与发布**：GitHub Actions 在 PR 中验证镜像构建，在主分支更新或版本 Tag 推送后发布 GHCR 镜像。
- **质量检查**：镜像构建依次执行笔记同步、Markdown 语法检查与 VitePress 构建，检查失败会中止构建。
- **多阶段镜像**：Node.js 阶段构建静态产物，Nginx 阶段提供站点服务，运行镜像不包含构建工具链。
- **交付优化**：Buildx 与 Actions 缓存加速构建；Nginx 配置 gzip、哈希资源长期缓存与页面重新验证。

当前自动化流程止于镜像发布，可通过 Docker 或 Compose 手动部署。

→ [镜像构建工作流](https://github.com/Mike666wq/knowledge-web/blob/main/.github/workflows/build-image.yml) · [Dockerfile](https://github.com/Mike666wq/knowledge-web/blob/main/Dockerfile) · [Nginx 配置](https://github.com/Mike666wq/knowledge-web/blob/main/nginx.conf)

### 🧩 [Alma Console for Orca](https://github.com/Mike666wq/orca-alma)

一个 Orca 编辑器插件：把本地 AI Agent 应用 Alma 的项目、会话与任务编排接进编辑器，附带一个可选的 MCP 桥接，供 Orca 启动的 Agent 调用。

**主要技术：** TypeScript · Node.js · Orca Plugin API · MCP · WebSocket

- 编辑器标签页与右侧栏两种界面，支持会话浏览、继续对话、消息版本切换与分支、附件与图片。
- 任务编排入口覆盖后台运行、例行任务、看板与终端会话。
- MCP 桥接提供 76 个工具驱动 `alma` CLI。

MIT 许可，随使用中遇到的问题更新。

→ [插件目录](https://github.com/Mike666wq/orca-alma/tree/main/plugin) · [MCP 桥接](https://github.com/Mike666wq/orca-alma/tree/main/bridge)

### 🍅 [番茄钟](https://github.com/Mike666wq/tomato-clock)

自用的 Windows 桌面番茄钟：计时时是一条贴着屏幕顶端的悬浮胶囊，不占任务栏、不抢焦点；计时状态在主进程，关掉窗口照样走。

**主要技术：** Electron · TypeScript · React

- 专注 / 短休 / 长休自动流转，可自建计时模板；主题即项目分类，统计各主题的时间占比与打断率。
- 数据全在本机 JSON，零账号零云，支持 CSV 导出。
- 打包全部在 GitHub Actions 上完成：推 `master` 出 `latest-build` 预发布，打 `v*` 标签出正式 Release。

### 🖥️ [Open WebUI 客户端](https://github.com/Mike666wq/open-webui-frontend)

定制的 Open WebUI 前端与配套后端，前端同时产出 Android 客户端 APK。前端仓库发布带校验清单的前端制品与 APK，后端仓库消费已校验的版本、构建多架构镜像并推送 GHCR。

**主要技术：** Svelte · Tauri · Python · GitHub Actions · Docker

- 前后端工作流串联：前端发布带校验清单的制品，后端校验后同步 `frontend.lock.json` 并构建镜像。
- 镜像同时构建 `linux/amd64` 与 `linux/arm64`，冒烟测试通过后把 digest 提升为 `latest`。

### 🛠️ 其他项目

- **[PhotoScreen](https://github.com/Mike666wq/PhotoScreen)** —— C++20 / Qt 截图小工具，提供 macOS DMG 与 Windows 安装包。
- **[CZU-Network-connect](https://github.com/Mike666wq/CZU-Network-connect)** —— 校园网自动认证助手，识别学校已有的 Dr.COM 门户并按页面实际协议提交；桌面版支持 macOS 与 Windows，Android 版为预发布。
- **[magpie 移动端](https://github.com/Mike666wq/magpie-usage-moblie)** —— magpie 网页控制面板的 Android 壳，复用网页端界面，通过 GitHub Release 分发 APK。
- **[skills](https://github.com/Mike666wq/skills)** —— 个人技能与协作角色定义集合，附带可重跑的评测基座。
- **[pv-ac-monitor](https://github.com/Mike666wq/pv-ac-monitor)** / **[bms](https://github.com/Mike666wq/bms)** —— 实验现场的数据采集桌面程序。
- **[blog](https://github.com/Mike666wq/blog)** / **[toutiao](https://github.com/Mike666wq/toutiao)** —— 早期学习项目，保留作记录。

---

如果你对 Linux、云计算、DevOps/SRE 或 AI 大模型基础设施感兴趣，欢迎围绕具体项目交流想法。
