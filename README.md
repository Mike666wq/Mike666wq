# 你好，我是 bbben 👋

**当前重心：把 Alma 这类本地 AI Agent 接进编辑器，做成每天真正在用的工具。** 其余时间在 Linux / 云计算 / DevOps 上做工程实践，以及把实验现场的数据采集与可视化跑通。

这里记录技术探索、实践作品和知识整理。项目大多从具体问题出发，做完会补上文档、测试和发布流程。

## 🧭 关注方向

### Agent 与 AI 基础设施（当前主要投入）

- **Agent 工具链**：研究大模型与工具、上下文、工作流的结合方式，关注 Agent 在真实任务里能不能可靠完成工作。
- **编辑器集成**：把 Agent 的会话、项目、任务编排接进编辑器，减少在终端和网页之间来回切换。
- **MCP 与插件**：通过 MCP 协议和插件机制扩展 Agent 的能力边界。

### 系统与基础设施

- **Linux**：系统管理、服务运行与问题排查。
- **云计算与容器**：Docker 与 Kubernetes 的应用交付，镜像构建、运行配置与服务部署。
- **DevOps**：用 GitHub Actions 把检查、测试、构建、发布串成可重复的流程。
- **SRE**：从可观测性、故障排查与可靠性的角度看服务能否长期稳定运行。

### 工业数据采集

- **现场协议**：Modbus RTU、PLC 寄存器映射、电表与 BMS 的点表核对。
- **数据落地**：本地 SQLite 分区存储、历史查询与导出，云端只做实时快照与回看。

## 🛠️ 实践作品

### 🧩 [Alma Console for Orca](https://github.com/Mike666wq/orca-alma) · 当前主力项目

把 [Alma](https://github.com/stablyai/orca) 这个本地 AI Agent 应用接进 Orca 编辑器的插件：在编辑器标签页或右侧栏浏览 Alma 的项目与会话、继续对话、逐条选择模型、查看运行中的任务，另有一个可选的 MCP 桥接把同一套能力开放给 Orca 启动的 Agent。

**主要技术：** TypeScript · Node.js · Orca Plugin API · MCP · WebSocket

- **会话工作台**：完整的聊天界面，支持消息版本切换、重新生成、分支、附件与图片、上下文用量与压缩。
- **任务编排**：后台运行、例行任务、看板、蜂群（herdr）与终端会话的统一入口。
- **Alma 数据视图**：用量统计、模型供应商、图片库、连接状态、扩展、技能库、记忆与回收站。
- **MCP 桥接**：76 个工具驱动 `alma` CLI，供 Orca 启动的 Agent 调用。

目前版本 0.69.0，已在 Orca 1.4.286 上验证。MIT 许可。

→ [README](https://github.com/Mike666wq/orca-alma#readme) · [插件目录](https://github.com/Mike666wq/orca-alma/tree/main/plugin) · [MCP 桥接](https://github.com/Mike666wq/orca-alma/tree/main/bridge)

### ☀️ [光伏空调可视化](https://github.com/Mike666wq/photovoltaic-air-conditioner)

面向光伏空调实验的数据导入、交互可视化与实时监控项目，同时承载从应用构建、容器交付到 Kubernetes 发布维护的完整实践。

**主要技术：** React · TypeScript · Node.js · GitHub Actions · Docker · GHCR · Kubernetes

- **持续集成**：PR 与主分支提交触发类型检查、单元测试、实时 API 测试及前端构建；构建生产镜像并执行健康接口、页面与场景读写的容器冒烟检查。
- **容器交付**：Docker 多阶段构建分离构建环境与运行环境，配置健康检查，镜像默认以非 root 用户运行。
- **版本发布**：版本 Tag 触发校验与镜像发布，通过 Buildx 构建并推送 GHCR，记录镜像 digest，将版本号与提交 SHA 注入页面。
- **Kubernetes 运维**：部署文档覆盖镜像更新、发布状态检查、日志查看与修订回滚，以及 PVC 持久化、Secret 和 HTTPS/Ingress 接入。

当前流水线自动完成校验、构建和镜像发布，集群更新由人工执行。实时模块采用单副本、Recreate 发布策略。

→ [CI 工作流](https://github.com/Mike666wq/photovoltaic-air-conditioner/blob/main/.github/workflows/ci.yml) · [镜像发布](https://github.com/Mike666wq/photovoltaic-air-conditioner/blob/main/.github/workflows/release.yml) · [Kubernetes 运维说明](https://github.com/Mike666wq/photovoltaic-air-conditioner/blob/main/deploy/README.md)

### 🔋 现场数据采集网关

两个配套的 Windows 桌面程序，用 C# + WinForms + .NET Framework 4.8 写成，直接编译运行、无需 Visual Studio，随包携带 SQLite 依赖。

- **[pv-ac-monitor](https://github.com/Mike666wq/pv-ac-monitor)** —— 光伏空调实验的 Modbus RTU 测点采集：4 台设备、37 个测点，实时监控、本地 SQLite 分区记录、Excel/CSV 导出、受控的单寄存器写入（出厂默认关闭）。
- **[bms](https://github.com/Mike666wq/bms)** —— 电池管理系统监控：自定义串口协议组帧与半包/粘包重组、多 Pack 电芯电压与温度、告警、分期分库存储与流式导出。

两个项目都内置模拟设备，没有实机也能完整演示与自测；构建与自检全部在 GitHub Actions 的 `windows-latest` 上跑。

### 📚 [个人知识站](https://github.com/Mike666wq/knowledge-web)

基于 VitePress 的个人 Markdown 笔记站，把知识整理与容器化交付结合起来：笔记更新进入构建流程，生成可部署的静态站点镜像。

**主要技术：** VitePress · GitHub Actions · Docker Buildx · GHCR · Nginx

- **构建与发布**：GitHub Actions 在 PR 中验证镜像构建，在主分支更新或版本 Tag 推送后发布 GHCR 镜像。
- **质量检查**：镜像构建依次执行笔记同步、Markdown 语法检查与 VitePress 构建，检查失败会中止构建。
- **多阶段镜像**：Node.js 阶段构建静态产物，Nginx 阶段提供站点服务，运行镜像不包含构建工具链。
- **交付优化**：Buildx 与 Actions 缓存加速构建；Nginx 配置 gzip、哈希资源长期缓存与页面重新验证。

当前自动化流程止于镜像发布，可通过 Docker 或 Compose 手动部署。

→ [镜像构建工作流](https://github.com/Mike666wq/knowledge-web/blob/main/.github/workflows/build-image.yml) · [Dockerfile](https://github.com/Mike666wq/knowledge-web/blob/main/Dockerfile) · [Nginx 配置](https://github.com/Mike666wq/knowledge-web/blob/main/nginx.conf)

### 🍅 [番茄钟](https://github.com/Mike666wq/tomato-clock)

自用的 Windows 桌面番茄钟：计时时是一条贴着屏幕顶端的悬浮胶囊，不占任务栏、不抢焦点；计时状态在主进程，关掉窗口照样走。

**主要技术：** Electron · TypeScript · React · .NET 8（音乐控制）

- 专注 / 短休 / 长休自动流转，可自建计时模板；主题即项目分类，统计各主题的时间占比与打断率。
- 数据全在本机 JSON，零账号零云，支持 CSV 导出。
- 打包全部在 GitHub Actions 上完成：推 `master` 出 `latest-build` 预发布，打 `v*` 标签出正式 Release。

### 🔌 [magpie 移动端](https://github.com/Mike666wq/magpie-usage-moblie)

magpie 网页控制面板的 Android 壳：Usage、Routing、Providers、登录和手机布局都复用网页端，不在 App 里重写。

**主要技术：** Kotlin · XML · WebView · Gradle

- 处理了 WebView 的导航回调身份、加载进度、超时重试、Activity 重建与后台恢复等边界情况。
- 支持从屏幕左边缘拖出地址簿，多面板地址快速切换。
- 通过 GitHub Release 分发 APK，MIT 许可。

### 🖥️ [Open WebUI 客户端](https://github.com/Mike666wq/open-webui-frontend)

定制的 Open WebUI 前端与配套后端，前端同时产出 Android 客户端 APK。前端仓库发布前端制品与 APK，后端仓库消费已校验的前端版本、构建多架构镜像并推送 GHCR。

**主要技术：** Svelte · Tauri · Python · GitHub Actions · Docker

- 前后端工作流串联：前端发布带校验清单的制品，后端校验后同步 `frontend.lock.json` 并构建镜像。
- 镜像同时构建 `linux/amd64` 与 `linux/arm64`，冒烟测试通过后把 digest 提升为 `latest`。

### 🛠️ 其他工具

- **[PhotoScreen](https://github.com/Mike666wq/PhotoScreen)** —— C++20 / Qt 截图小工具，提供 macOS DMG 与 Windows 安装包。
- **[CZU-Network-connect](https://github.com/Mike666wq/CZU-Network-connect)** —— 校园网自动认证助手，识别学校已有的 Dr.COM 门户并按页面实际协议提交，桌面版支持 macOS 与 Windows，Android 版为预发布。
- **[skills](https://github.com/Mike666wq/skills)** —— 个人技能与协作角色定义集合，附带可重跑的评测基座。
- **[blog](https://github.com/Mike666wq/blog)** / **[toutiao](https://github.com/Mike666wq/toutiao)** —— 早期的 PHP 博客与 FastAPI 新闻后端，作为学习记录保留。

---

如果你对 Agent 工具链、工业数据采集或 DevOps 实践感兴趣，欢迎围绕具体项目交流。
