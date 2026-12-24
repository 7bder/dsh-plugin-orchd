<p align="center"><img src="assets/icon-256.png" width="88" alt="dsh-plugin-orchd 图标"></p>

# dsh-plugin-orchd

**不用离开对话，也能看清 orchd 项目到哪一步了。**

把当前会话的 orchd 项目带进 DeepSeek Harness（DSH）右侧栏：六状态任务看板、DAG 依赖与阻塞链、验收标准与验证命令、两阶段审查时间线、想法看板和设计字段，让**多智能体任务编排**的进展都在对话旁边。**只读，自动跟随会话，不用切窗口。**

[中文](#中文) · [English](#english)

---

## 中文

### 为什么值得装

如果你已经在项目里用 orchd 管任务，`dsh-plugin-orchd` 让你在和 agent 对话时，不切终端、不翻文件，也能看清项目：

- **同屏、自动跟随**：打开哪个项目的会话，右侧栏就显示哪个项目；不用配置项目路径，也不用自己找入口。
- **看得到进展，也看得到依据**：除了状态计数，还能看验收标准、验证命令、上下游依赖、写范围与审查时间线。
- **足够克制**：任务面板不出现 `claim` / `done` / `review` / `merge` / `amend` 等写操作；情况不对时不会只说“出错了”，而是点名失败环节。
- **还没接入也有下一步**：项目没有接入 orchd 时，面板给出可复制的命令，也可以把接入指令交给当前会话的 agent（注入前先给你看全文）。

适合已经在项目里使用 orchd、希望边对话边看项目状态的人。它不做跨项目聚合，也不是在面板里直接改任务状态的工具。

![主视图：项目状态就在对话旁边，状态条、搜索、任务列表与右侧栏页签](assets/screenshot-1.png)

*主视图：打开项目会话，右侧栏显示当前项目的任务看板。*

### 30 秒上手

开始前确认：

- 项目已经接入 orchd（项目根或容器主工作树下有 `.orchd/`）。没接入的话，下面的“六张图看功能”第 6 张就是接入入口。
- Python **≥ 3.11** 在 `PATH` 上（`python` / `py -3` / `python3` 会依次探测，也可在配置里指定 `pythonPath`）。
- DSH 提供右侧栏页签席位。插件本身不自带 orchd 引擎，也不会替你安装它。

**从插件市场安装（推荐）**

1. 在 DSH 打开 **插件 → 插件市场**，搜索 `dsh-plugin-orchd`、`orchd`、`任务编排`、`多智能体`、`DAG`、`任务看板` 或 `工作流`，点安装。
2. 按界面提示启用；若提示需要重启 DSH，重启后继续（宿主侧模块不热替换）。
3. 打开你要看的 orchd 项目会话 → 在右侧栏点 **orchd 任务**。会话标题栏里的 orchd 图标也可以打开 / 收起面板。

**命令行安装**

```sh
# 普通 dsh web：把 web 换成你实际使用的 profile 名
dsh plugin --profile web add dsh-plugin-orchd
```

DSH Desktop 的 `desktop` profile 由应用托管：请优先用应用内的插件市场安装；若用命令行，请使用应用自带的终端，并且不要加 `--profile`：

```sh
dsh plugin add dsh-plugin-orchd
```

### 六张图看功能

#### 1. 任务看板：项目状态一眼看到

状态条同时是筛选器；可按任务 ID / 名称搜索、按模块多选筛选、按重要度 / 难度 / 模块 / 状态排序。默认按**最近活跃**倒序，每行右侧带时间标签；列表支持 800+ 任务的虚拟滚动。

![任务看板：按最近活跃排列，每行带状态、模块、重要度和时间标签](assets/screenshot-1.png)

#### 2. 依赖图：谁在等谁，不用自己猜

依赖按层排开；点一个任务可聚焦它的上下游闭包。图上有五种镜头——依赖链、伞包、逻辑波次、重要性、文件冲突——还支持缩放与「含终态任务」全图。

悬空依赖、循环依赖和自依赖都会**显式标注**：悬空的任务用红色虚框和横幅点出来，不会静默少画一条。关键路径也会显示在图上。

![依赖图：聚焦一个任务看上下游闭包，红色虚框标出悬空上游](assets/screenshot-2.png)

#### 3. 任务详情：做没做完，点开就有依据

点开任一任务，可看到简介、验收标准、验证命令（可复制）、详档路径、写范围、上游依赖与下游引用（可点击跳转）、审查时间线。详情页工具条固定，长正文往下滚，返回和操作按钮不会跟着跑掉。

![任务详情：验收标准、可复制的验证命令、写范围、上游依赖和审查时间线](assets/screenshot-3.png)

#### 4. 找任务：任务再多，也能定位

状态条点一下就能筛；搜索框、模块多选和排序都收在同一处。任务多时列表会虚拟化，只画屏幕里看得到的行，滚动仍然跟手。

![筛选与排序：模块多选和排序选项在搜索区下方展开，默认最近活跃](assets/screenshot-4.png)

#### 5. 想法 IDEAS：不止是一份静态文档

想法按「论证中 / 待补充 / 待拆解 / 已转任务 / 已覆盖」分组，显示“等你裁决”或“等 agent 拆解”。归档只计数、不加载全文，并与任务池对照出已转任务。

点开一条想法可以看详档；页面只提供**可复制的下一步命令**，不替你点 `propose` / `confirm` / `close`。

![想法看板：状态筛选、归档计数、等待裁决标签和已转任务数](assets/screenshot-5.png)

#### 6. 接入入口：没接入 orchd，也知道下一步

检测结果有四态，各自说清情况：

| 状态 | 你会看到 |
|---|---|
| 未接入 orchd | 在项目根目录执行的接入命令，或“让当前会话的 agent 接入”的入口 |
| 已安装，未初始化 | 明确提示还缺任务定义，并指出定义文件位置 |
| 就绪 | 进入任务看板、依赖图与想法 |
| 异常 | 点名失败环节，并给出建议下一步和原始诊断 |

选“让 agent 帮我接入”时，面板先把**将要注入的消息全文**展示出来，由你确认后才发给当前会话的 agent；插件本身不 clone、不运行安装器、不直接写项目。

![接入入口：未接入 orchd 时给出可复制命令，并预览将注入给 agent 的消息](assets/screenshot-6.png)

### 只读边界与刷新节奏

- 面板会调用的 orchd 子命令走**白名单**，白名单外直接拒绝（fail-closed）；子进程环境会剥掉会话身份，不直读账本、不碰锁、不写项目文件。
- 对项目只读；仅有的两条 `POST` 路由都只服务于接入入口：一条取将要注入的文本（不发送），另一条在用户显式确认后转发消息给当前会话的 agent。
- **访问边界**：这些 HTTP 路由没有 DSH 的访问检查；浏览器里打开的网页可以调用它们。这里保证的是“能做什么”的限制，不等于访问控制。
- 不注册面向模型的工具，也不做文件导出；诊断信息只复制到剪贴板。
- 不做 WebSocket 推送：面板在前台可见时每 5 秒探测一次 revision，有变化才静默重取；页面隐藏时暂停。另有缓存、手动刷新按钮，以及读取超时 / 失败的明确提示。
- 只跟当前会话的项目，不提供跨项目总览或项目切换器；切换会话，面板跟着切换。视图、筛选与图的开合状态按会话各自记忆。

### 常见问题

#### 右侧栏没有「orchd 任务」页？

先确认插件已安装并启用、DSH 在安装后重启过；再看当前 DSH 是否提供右侧栏页签席位。也可以点会话标题栏里的 orchd 图标打开。

#### 在插件市场搜不到？

市场搜索匹配插件名、作者、简介和分类，不读 README 全文，也不读 npm 的 `keywords`。可以搜 `dsh-plugin-orchd`、`orchd`、`任务编排`、`多智能体`、`DAG`、`任务看板`、`依赖图`、`审查` 或 `工作流`；简介更新后，需要等目录刷新。

#### 项目明明有 orchd，却显示“未接入”或“异常”？

看面板给出的状态说明：未接入会指出缺少的接入步骤；异常会点名失败环节（例如找不到 Python、定义文件无法解析、布局指向不存在的工作树）并给建议下一步。可以先点“重新检测”。

#### 为什么有时不是实时？

面板没有常驻引擎，也没有推送通道；可见时每 5 秒探测 revision，变化才静默取新数据。想立刻确认可点刷新按钮。读取失败时若手里还有上一份快照，会继续显示旧数据并标注“可能已过期”。

#### 它会不会替 agent 认领任务或改状态？

不会。任务和想法的写操作按钮都不存在于这个面板里；接入 agent 只会收到你确认过的接入消息。

### 配置（可选）

不配就能用。需要时在 profile 的 `cordis.patch.yml` 中 `- id: orchd-tasks` 的 `config:` 下覆盖，全部有默认值：

```yaml
- id: orchd-tasks
  name: dsh-plugin-orchd
  config:
    pythonPath: null          # null = 自动探测
    requestTimeoutMs: 20000   # 单次引擎调用超时
    cacheTtlMs: 5000          # 看板缓存 TTL
    pollTtlMs: 30000          # 轮询 TTL
    detectTtlMs: 10000        # 四态检测缓存 TTL
    maxProjectContexts: 8     # 每会话项目上下文的 LRU 上限
    orchdCoreRepo: null       # 接入入口展示的引擎仓库；null = 默认地址
    allowRoots: []            # 调试用白名单；空 = 不额外收敛
```

### 卸载

在 DSH 的插件管理页移除 `dsh-plugin-orchd`，或执行：

```sh
dsh plugin --profile web remove dsh-plugin-orchd
```

卸载后如需清理残留的空依赖目录，请按你实际使用的 profile 检查；插件不保留自己的项目数据。

### 许可与链接

MIT。orchd 引擎本体见 [7bder/orchd-core](https://github.com/7bder/orchd-core)，DSH 见 [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)。

---

## English

**Track multi-agent task orchestration for the current orchd project while you chat in DSH.** `dsh-plugin-orchd` puts the six-state task board, DAG dependencies and blocking chains, acceptance criteria and verification commands, the two-stage review timeline, ideas board and design fields in the DeepSeek Harness right sidebar — **read-only, session-bound, no project switching.**

### Why it is useful

- **The right project, automatically.** Open an orchd project's session and the panel shows that project. No project path or picker to configure.
- **State with evidence.** Acceptance criteria, verification commands, write scope, upstream/downstream references and the review timeline are one click away.
- **Read-only by design.** No `claim`, `done`, `review`, `merge` or `amend` UI. Broken states name the failed stage instead of showing a generic error.
- **A next step when not connected.** A project without orchd gets copyable setup commands, or a prompt that the current session's agent can run — shown in full before you confirm it.

The six images above use the Chinese UI and show, in order: the task board, dependency graph, task detail, filter/sort panel, ideas board, and the not-installed setup entry. The panel follows DSH's interface language.

### Quick start

Requirements:

- The project is already on orchd (`.orchd/` at the project root or container main worktree).
- Python **≥ 3.11** is on `PATH` (`python`, `py -3` and `python3` are tried in order); `pythonPath` can override this.
- DSH offers the right-sidebar tab seat. The plugin does not bundle or install orchd.

From the plugin market:

1. Open **Plugins → Plugin market**, search `dsh-plugin-orchd`, `orchd`, `task orchestration`, `multi-agent`, `DAG`, `task board` or `workflow`, and install it.
2. Enable it as prompted; restart DSH if asked (host modules are not hot-replaced).
3. Open the orchd project's session and select **orchd 任务** in the right sidebar. The orchd icon in the session header also opens/closes the panel.

Command line:

```sh
# dsh web: replace web with the profile you actually use
dsh plugin --profile web add dsh-plugin-orchd

# DSH Desktop: use the app's own terminal and do NOT add --profile
dsh plugin add dsh-plugin-orchd
```

### What you get

- **Task board** — status strip doubles as a one-click filter; search, module multi-select and sorting; default order is recent activity (terminal tasks included); time labels on every row; virtual scrolling for large boards.
- **Dependency graph** — layered dependencies, focus on upstream/downstream closure, five lenses (chain, umbrellas, waves, importance, file conflicts), zoom, critical path. Cycles, self-dependencies and missing upstream tasks are explicitly labelled; missing tasks are drawn as red dashed cards.
- **Task detail** — brief, acceptance criteria, copyable verification command and detail-doc path, write scope, clickable upstream/downstream references and review timeline. The toolbar stays fixed while the body scrolls.
- **Ideas (IDEAS)** — status groups, archive counts compared against the task pool, “waiting on you” badges, converted-task counts. Opening an idea shows its detail doc and copyable next-step commands only.
- **Four-state detection and setup entry** — `not installed` / `installed, uninitialized` / `ready` / `broken`. The not-installed state offers commands or a confirm-first agent prompt; a broken state names the failed stage, its next step and raw diagnostics.

### Read-only and refresh model

- Engine calls use a fail-closed command whitelist; child environments strip session identity; the plugin does not read the ledger directly, touch locks or write project files.
- The project view is read-only. Both `POST` routes serve only the setup entry (fetching the text to be injected, then forwarding it only after explicit confirmation).
- **Access boundary:** these HTTP routes have no DSH access check, so a web page open in your browser could call them. The guarantee here limits what the plugin does; it is not access control.
- No model-facing tools are registered; diagnostics are copied to the clipboard, not written to files.
- No push channel: while visible, the panel probes the revision every 5 s and silently refetches only on change. Cached data, a manual refresh button, explicit timeout handling and stale-snapshot notices are included.
- Session-bound: switch sessions to switch projects. It is not a cross-project dashboard, and it remembers views/filters per session.

### Configuration

Works with defaults. Override under the `config:` of `- id: orchd-tasks` in the profile's `cordis.patch.yml`:

| Key | Default | Purpose |
|---|---|---|
| `pythonPath` | `null` | `null` = auto-detect |
| `requestTimeoutMs` | `20000` | Per-call engine timeout |
| `cacheTtlMs` / `pollTtlMs` / `detectTtlMs` | `5000` / `30000` / `10000` | Board / poll / detection cache TTL |
| `maxProjectContexts` | `8` | Per-session context LRU size |
| `orchdCoreRepo` | `null` | Engine repo shown by the setup entry |
| `allowRoots` | `[]` | Debug-only root allowlist; empty adds no restriction |

### Uninstall and license

Remove `dsh-plugin-orchd` from DSH's plugin manager, or run `dsh plugin --profile web remove dsh-plugin-orchd` (replace `web` with your profile). MIT licensed. Orchd engine: [7bder/orchd-core](https://github.com/7bder/orchd-core); DSH: [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness).
