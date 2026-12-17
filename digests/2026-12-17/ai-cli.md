# AI CLI 工具社区动态日报 2026-12-17

> 生成时间: 2026-12-17 16:39 UTC | 覆盖工具: 9 个

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenAI Codex](https://github.com/openai/codex)
- [Gemini CLI](https://github.com/google-gemini/gemini-cli)
- [GitHub Copilot CLI](https://github.com/github/copilot-cli)
- [Kimi Code CLI](https://github.com/MoonshotAI/kimi-cli)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Pi](https://github.com/badlogic/pi-mono)
- [Qwen Code](https://github.com/QwenLM/qwen-code)
- [DeepSeek TUI](https://github.com/Hmbown/DeepSeek-TUI)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## 横向对比

# AI CLI 工具生态横向对比分析报告 · 2026-12-17

## 1. 生态全景

今天的动态呈现出明显的"分层"特征：**头部两个工具（Claude Code、Codex）的关注点已从功能转向商业与治理**——额度计量可信度、权限优先级确定性成为最大声量；**第二梯队（Gemini CLI、Copilot CLI、Qwen Code）正处于工程硬化期**，当日 PR 高度集中在沙箱、配置隔离、失败语义等稳定性修复；**OpenCode 是唯一进行架构级重写的项目**（v2.6.0 弃用 Electron 迁至 Rust "Rune"），也因此背负迁移回归成本。整体看，社区反馈的成熟度在提升：开发者不再只提"需要某个功能"，而是给出复现步骤、量化数据（如 token 下降 51%、请求体积膨胀 98 倍）与版本回归对比。与此同时，多个项目的自动化机器人产出（DeepSeek TUI 的 security sweep、Qwen Code 的 CI 失败帖）正在淹没真实讨论，成为治理层面的新问题。Kimi Code CLI 全天无活动，Pi 则处于无版本发布但 PR 密度极高的功能冲刺期。

## 2. 各工具活跃度对比

| 工具 | 版本/Release | Issues（今日更新，材料可见量） | PR（今日更新） | 活跃度判断 |
|---|---|---|---|---|
| **Claude Code** | 3 个小版本（v2.1.349–351），含 MCP 事件订阅 beta、内置插件 Claude Platform | 50 条更新，Top1 #18435（292 评论 / 1228👍） | 仅 2 条，均已关闭 | 发布节奏高，PR 通道几乎停滞 |
| **OpenAI Codex** | 1 个 alpha（rust-v0.179.0-alpha.5.1，无变更说明） | 高热：207👍/232、105 评论、96 评论 | 约 15+ 条，全为 copyberry[bot] 当日提交并关闭 | 机器人驱动的修复流水线 |
| **Gemini CLI** | 1 个 nightly（v0.76.0-nightly.20261217） | 10 条主榜，评论量偏低（最高 14） | 10 条高质量修复，含 P1 安全与卡死 | 工程侧活跃 > 讨论侧活跃 |
| **GitHub Copilot CLI** | 3 个补丁（v1.0.129-0/1/2），沙箱默认策略收紧 | 10 条主榜，Top1 #5611（17 评论） | **0 条更新** | 发布密集，社区讨论中等 |
| **OpenCode** | 2 个版本（v2.6.0 Rune 重写、v2.6.1 修复） | 50 条更新，#59387 达 480 评论 | 约 10+ 条，含 Rune 运行时与 SQLite WAL 修复 | 事件驱动型，重写引发连锁反应 |
| **Qwen Code** | v0.30.5 + SDK v0.1.56（正文为空/占位） | 50 条更新，Top1 #14724（bot CI 帖，810 评论） | 约 15+ 条，含 5 连 prompt 性能优化 | 噪声与优化并存 |
| **Pi (pi-mono)** | 无 | 10 条主榜，Top1 #7547（104 评论） | 16 组 pi-roam/p4 PR，同一作者集中提交 | 无发布但 PR 极密集（功能冲刺） |
| **DeepSeek TUI** | 无（v0.10.4 / v0.11 已规划未定档） | 17 条更新，几乎全为 security sweep 连续记录，👍 全为 0 | 13 条，以 provider 描述符为主 | 自动化主导，真人反馈稀少 |
| **Kimi Code CLI** | — | — | — | **过去 24 小时无活动** |

> 统计口径说明：表中"今日更新"取自各日报所呈现的 Top 10 及各日报声明的总量（Claude Code/OpenCode/Qwen Code 为 50 条 Issue 口径）。各项目数据源统计方式不同，横向数值仅供量级比较。

## 3. 共同关注的功能方向

### ① 额度 / 成本计量可信度（声量最大）
Codex 最为激进：#68137 给出量化证据（本地 token 下降 51%、Max effort 占比 98.2%→47.9%）、#68583（隔夜无使用掉额）、#58530（207 评论请愿保留 Plus 高阶访问）。Claude Code 同类：#105621 配额加速消耗、#114031 cache miss 被误归因服务端。OpenCode #72284 指出"重置时间显示不断变化且到期后仍被拦"。**共同诉求已从"太贵"转向"数据不可信、不可解释"。**

### ② 沙箱与权限模型（"默认安全 + 显式逃逸"）
Copilot CLI 三个版本集中于此（`sandbox.computerUseBypass`、最严格文件系统规则优先）；Gemini CLI PR #30883 沙箱化 stdio MCP server 并强制扩展启用限制；Codex 当日修复 Linux 沙箱并发挂载（#68890）与 AutoReview 默认启用（#68884）；Claude Code 则以 issue 形式暴露反向问题（#103994 bypassPermissions 覆盖 hook 的 "ask"）。**方向一致但成熟度分化：Codex/Copilot 在收紧默认，Claude Code 在补确定性。**

### ③ 配置与状态隔离性（多个工具同日撞车）
Gemini CLI #22267（Browser Agent 忽略 `settings.json` 覆盖）+ PR #30888（合并 settings 时数组引用污染）+ PR #30895（远程 A2A 会话跨越隔离丢失）；Copilot CLI #62732 类似（Codex 侧 `file_opener` 配置无效，👍67）；Pi #8810（extension 注册的 provider 让新会话偶发忽略 defaultProvider）。**这是跨生态的共性缺陷类别：配置优先级语义不清、状态串扰。**

### ④ 失败必须可判定、可退出
Gemini CLI #22323（子 agent 触达 MAX_TURNS 却报 `success`/`GOAL`）、PR #30884（非交互模式上下文溢出须报错退出）；Qwen Code #19272（sandbox 启动失败仍 exit 0）；Pi #13285（405 后仍退避重试 31 秒）。**自动化用户的核心诉求：错误信号不能被静默或伪装。**

### ⑤ 内部协议泄漏到用户可见输出
Qwen Code #2596（`</think>` 残留）、#20807（后台通知 XML 泄漏）、#13538（`generateText` 丢弃 finishReason 致截断不可辨）；Copilot CLI #4735（工具调用前正文被折叠为 "Thought for Ns"）；Pi #13278（失败响应丢失 status/code）。**输出通道的洁净度直接影响用户对交付物的确认能力。**

### ⑥ Provider 覆盖与 OpenAI 兼容层统一
Pi 是典型：#5363（`amazon-bedrock-mantle`，👍16、inprogress）、#8643（Bedrock 上 tool-result 图片提升）、#7010（tool schema `required` 规范化）、#13276（mittwald 自提）。DeepSeek TUI 同日 6 条 provider/搜索 PR。**"新增一个 OpenAI 兼容端点"已成为最标准化的社区贡献形态。**

### ⑦ 平台兼容性回归
Windows：Codex #64618（容量错误 + 329–359s 重试）、#57101（Computer Use 权限未复位）、Copilot #5734（tgrep 每分钟约 30 进程）；Intel Mac：Copilot #5782（1.0.128 启动即死）、OpenCode #71733（缺 `MTLSharedEvent`）；NFS/Linux：Copilot #5781（NFSv4 上 MCP 配置全线失败）、OpenCode #56282（共享 `$HOME` 下 SQLite 损坏）。

## 4. 差异化定位分析

| 工具 | 技术路线 | 目标用户 | 本期功能侧重 |
|---|---|---|---|
| **Claude Code** | 内置插件 + MCP 生态（事件订阅进入 beta） | 企业/专业开发者，Pro/Max/Ultra 分层 | 认证体系（多账号、passkey）为最大长期诉求；安全边界确定性 |
| **OpenAI Codex** | 强服务端依赖（额度/限流/Guardian 审查）、Windows 桌面重兵 | 订阅用户（Plus/Max/Pro），Windows 首推 | 沙箱并发、Guardian 按"发起模型"作用域、企业可观测性（OTLP 资源属性、粒化审批审计） |
| **Gemini CLI** | agent 子系统（subagent / Browser Agent / 远程 A2A） | 深度编排与自动化用户 | 子 agent 生命周期语义、AST 感知工具、token 效率 |
| **GitHub Copilot CLI** | 沙箱默认收紧 + 工作区受信任配置加载（`.copilot/skills/`） | 企业/VS Code 生态用户 | MCP OAuth/DCR 兼容、企业 SSO（Entra）、Agent Plugins 对齐 |
| **OpenCode** | **Rust + Rune 原生运行时替代 Electron**（宣称最高 100×、CPU 40MB/GPU 90MB、安装包缩至 40%） | 桌面优先的开源用户 | 重写后的能力回收、SQLite 并发与存储、会话组织（按项目分组） |
| **Qwen Code** | 托管 Agent Server + 多租户锁 + `qwen serve` 包拆分 | 自托管/多租户部署、企业 daemon 场景 | 并发锁策略（测量优先）、prompt 延迟性能、Web Shell |
| **Pi** | 多 provider 扩展注册 + Pi Roam / Canvas 协作画布 | 多模型灵活切换、协作场景 | 首次运行引导、Canvas 实时协作、Radius 内置 provider |
| **DeepSeek TUI** | Rust TUI、provider 描述符标准化、自动化巡检 | 本地/自托管 TUI 用户，中文用户为主 | OpenAI 兼容端点铺量（附简体中文文档）、资源上界治理 |
| **Kimi Code CLI** | — | — | 本期无信号 |

**核心分野**：Claude Code / Codex 走商业订阅与服务端治理路线；Gemini CLI / Qwen Code 走 agent 编排与企业部署路线；OpenCode / DeepSeek TUI / Pi 走开源效率与扩展生态路线。Copilot CLI 则最明确地押注"默认安全 + 企业合规"。

## 5. 社区热度与成熟度

**热度峰值（讨论维度）**
- **OpenCode #59387（480 评论）**、**Codex #58530（207👍/232）**、**Claude Code #18435（292 评论 / 1228👍）** 构成全生态三大焦点。OpenCode 与 Codex 的共同点是"免费/订阅额度"引发的高情绪参与。
- **Pi #7547（104 评论）** 是唯一以"平台使用方式"而非缺陷为主题的头部帖子——反映社区对官方路线指引的渴求。

**工程迭代速度（PR 维度）**
- **Gemini CLI、Qwen Code、Copilot CLI** 当日 PR 质量与密度最高（含 P1 级修复与性能优化系列）。
- **Codex** 呈现独特的"机器人流水线"特征：约 15 条 PR 当日提交并关闭，主题高度聚焦（沙箱并发、Guardian 一致性、会话竞态），可作为稳定性回归的验证清单。
- **Pi** 为同一作者集中冲刺（16 组 pi-roam/p4），属于功能开发期而非缺陷处理期。
- **Claude Code PR 通道近乎停滞**（2 条且已关闭），与 3 个版本发布形成反差——发布由内部驱动，外部贡献难以进入。

**成熟度分层**
- **成熟但治理承压**：Claude Code、Codex。问题是长期开放的 #6608（16 个月）、#18435（11 个月）形成"高关注低进展"疲劳感；Copilot CLI 1.0.128 同时出现插件 skill 拒绝与 Intel Mac 启动失败，属发布期回归风险。
- **快速迭代/硬化期**：Gemini CLI、Qwen Code、Copilot CLI。特征是"功能已有但健壮性不足"，社区需求已从新增转向可靠性。
- **架构重构期**：OpenCode，迁移代价（Home 页、Projects 页相继报缺失）尚未消化完，且失去 Electron 后暴露硬件下限问题。
- **长尾/自动化主导**：DeepSeek TUI，👍 全为 0、评论 1–4 条，热度应以"连续天数 × 阻断级别"判断；今日唯一开放 issue #7816 是自 11 月起持续的安全巡检盲区。
- **无活动**：Kimi Code CLI。

**需要留意的数据可信度问题**：Qwen Code 的 Top1 热帖 #14724（810 评论）是 bot 自动创建的 "Main CI failed"，Claude Code 同类条目已多次被标记为 duplicate。**评论数已不能直接等同于社区关注度**，需做噪声剥离后判断。

## 6. 值得关注的趋势信号

**① 计量可信度正在成为产品的信任基线**
从"太贵"到"数据不可信"的转变是本期最强信号。具体形态包括：配额未变动但消耗加速（#68137）、重置时间反复变化（#72284）、cache miss 被误归因服务端（#114031）、token 计数器与服务端不一致。**对开发者的参考**：在为团队引入 agent 工具时，应要求可解释的计量凭证（面板显示的时间点、请求计数、归因链路），而非仅看消耗百分比；预算控制的前置条件是计量可审计。

**② 权限系统在"非标准模式"下最易失效**
反复出现的失效组合是 bypassPermissions + 后台运行 + 无交互 `-p` + hook "ask" 决策（Claude Code #103994）、沙箱内 PowerShell/Git 被拒（Copilot #5734 相邻问题，1.0.129-1 已修）、MCP 发现阶段静默卡住 10 分钟（Gemini #30835）、内部协议泄漏（Qwen #2596/#20807）。**参考**：不要依赖模型自身判断安全边界。**CI / 无人值守场景应显式校验退出码与终止原因**（Gemini #22323 的"截断被报成 success"与 Qwen #19272 的"失败退出码 0"是同一类风险），并为每个工具建立回归清单。

**③ 配置优先级与状态隔离是跨生态的共性缺陷类**
同日 6 个工具出现"配置被忽略 / 状态串扰"报告（settings.json、`file_opener`、defaultProvider、数组引用污染、A2A contextId 串扰）。**参考**：在多工具混用环境中（如同时使用 Copilot CLI 的工作区配置与 Pi 的扩展注册 provider），应假定配置存在不确定性，并在启动路径上做显式断言而非依赖默认回退。

**④ 扩展生态扩张快于资源治理**
MCP 事件订阅刚进入 beta（Claude Code）、`sandbox.computerUseBypass` 新增（Copilot）、provider 描述符批量涌入（Pi、DeepSeek TUI），但同期暴露的是插件 LSP server **无空闲超时、无内存上限、无关闭机制**（Claude Code #104477），本地子 agent 执行需加固（Gemini PR #30851）。**参考**：引入第三方 MCP server / 插件前先确认其生命周期与内存治理能力；DeepSeek TUI 的 security sweep 盲区（`GITHUB_CODEWHALE_SECURITY_PAT` 自 11-23 起持续 403，只能输出"unknown"）是自动化巡检反而制造虚假安全感的典型反例。

**⑤ 硬件/平台下限正在成为文档化需求**
OpenCode 弃用 Electron 后 Intel Mac 无 `MTLSharedEvent` 即启动崩溃、Copilot 1.0.128 在 Intel Mac `dyld` 初始化失败、Codex Windows 无 AVX2 崩溃、Copilot NFSv4 上 MCP 全线失败。**参考**：升级前应验证平台二进制与插件加载；跨平台团队需把"环境下限"（CPU 指令集、文件系统、GPU Metal 能力）纳入发布说明的必填项——目前多个项目尚未提供该信息。

**⑥ 贡献入口正在被自动化与流程约束收窄**
Claude Code PR 通道当日 2 条且全关闭；Gemini CLI 新 PR 多条标注 `status/need-issue`（须先开 Issue）、热榜 Issue 多带 `🔒 maintainer only`；DeepSeek TUI 反馈几乎全是机器人闭环。**参考**：若计划向上游贡献，需先确认该项目的 issue-first 流程与标签门禁；反之，若作为使用者，应意识到社区评论数可能已被 bot 帖稀释，需按"具体复现步骤 + 量化数据"筛选有效信号。

**⑦ 协作与引导体验成为竞争新战场**
Pi 的 16 组 pi-roam/Canvas PR（首次运行单屏化、多登录方式展开、Canvas 文本实时同步、协作数据模型收敛）与 Qwen Code 的 Web Shell overlay 栈（PR #21103）、Codex 的定时任务展示隐私收口（PR #68872）指向同一个方向：**工具正在从"命令执行器"转向"有引导、有协作界面的工作空间"**，而这些 PR 的密度说明团队资源正从 CLI 核心能力向体验层转移。

---

*本报告仅基于所提供的 2026-12-17 GitHub 社区数据生成。各日报已声明部分发布说明存在内容截断（Claude Code v2.1.349、Copilot CLI v1.0.129-1/-2、Qwen Code v0.30.5 正文为占位标记），相关条目未作推断补充。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
数据源：github.com/anthropics/skills ｜ 数据截止：2026-12-17

> 说明：本次提供的 PR 数据中评论数字段均为 `undefined`，且全部 PR 状态为 OPEN；因此下文 PR 排序依据为更新时间近度与议题关联度，Issues 部分按实际评论数排序。

---

## 1. 热门 Skills 排行（PR）

以下 8 条为更新最活跃、议题关联度最高的 PR（全部为 **OPEN**，未出现 merged/draft）：

| # | PR | 功能 | 讨论热点 / 状态 |
|---|---|---|---|
| 1 | [#525](https://github.com/anthropics/skills/pull/525) Add pyxel skill | 为 `example-skills` 插件新增 Pyxel 技能，覆盖 Python 复古 2D 游戏开发、像素美术、动画精灵、瓦片地图 | 创建 2026-03-05，更新至 2026-12-13，是跨度最长、仍活跃的社区贡献；OPEN |
| 2 | [#1742](https://github.com/anthropics/skills/pull/1742) fix(mcp-builder) | 修复 `mcp>=2.0.0` 中 `streamablehttp_client` 更名为 `streamable_http_client` 的兼容问题，以及自定义 HTTP header 需通过 `create_mcp_http_client` 配置 | 修复 #1668；依赖升级导致的 Skill 失效是典型维护痛点；OPEN |
| 3 | [#1298](https://github.com/anthropics/skills/pull/1298) fix(skill-creator) | 隔离 trigger 评测、修复 Windows 下 subprocess 管道 `select()` 失败、将运行时失败与「未触发」区分开 | 与 Issue #556、#1352 同源：触发率评测结果不可信；OPEN |
| 4 | [#1245](https://github.com/anthropics/skills/pull/1245) notion-spec-to-implementation + quantitative-resume-auditor | 把产品/技术规格文档拆解为 Notion 可执行任务并附验收标准；另一为简历量化审查 | 典型的「工作流自动化 + 内容审校」双 Skill 打包提交；OPEN |
| 5 | [#1980](https://github.com/anthropics/skills/pull/1980) webapp-testing | 移除 `with_server.py` 中 `subprocess.Popen(..., shell=True)`，避免未净化命令串进入系统 shell | 安全修复类，社区对脚本安全边界敏感；OPEN |
| 6 | [#514](https://github.com/anthropics/skills/pull/514) document-typography | 文档排版质检：孤行单词换行、章节标题落在页底（widow）、编号错位 | 面向「AI 生成文档质量」，与文档类 Skill 主线契合；OPEN |
| 7 | [#1792](https://github.com/anthropics/skills/pull/1792) fix(docx) | LibreOffice 超时不再误报成功，且需校验输出 DOCX 中 `w:ins`/`w:del` 修订标记已清除 | 与 #1734（检测孤立 docx 评论）、#1975（pptx `--cols` 参数校验）构成 docx/pptx 质量修复群；OPEN |
| 8 | [#1615](https://github.com/anthropics/skills/pull/1615) scnet-hpc | 通过 profile 化 SSH 与 Slurm 工作流操作 SCNet HPC 集群 | 垂直领域（高性能计算）扩展的代表；OPEN |

---

## 2. 社区需求趋势（Issues）

按评论数排序，社区关注点集中在 **四类**：

**A. 信任边界与安全治理（最热）**
- [#492](https://github.com/anthropics/skills/issues/492)（47 评论，👍3）社区制作的 Skill 以 `anthropic/` 命名空间分发，冒充官方 Skill，形成信任边界漏洞，用户可能给社区 Skill 授予过高权限。**这是全仓库讨论最久的开放议题。**
- [#1394](https://github.com/anthropics/skills/issues/1394) skill-creator eval-viewer 的 `escapeHtml()` 非属性安全且使用不一致（display-path XSS）。
- [#1487](https://github.com/anthropics/skills/issues/1487) `claude-api` Skill 单次工具调用即注入约 156k tokens，直接耗尽上下文窗口 —— 指向 Skill 的 token 预算/懒加载治理。

**B. Skill 质量与评测基础设施（次热）**
- [#556](https://github.com/anthropics/skills/issues/556)（13 评论，👍7）`run_eval.py` 全查询 0% 触发率。
- [#1352](https://github.com/anthropics/skills/issues/1352)（6 评论，👍3）并行 worker 交叉匹配 skill UUID，静默产生近零触发率。
- [#202](https://github.com/anthropics/skills/issues/202)（已 CLOSED）skill-creator 写得像开发者文档而非可执行指令，浪费 token。
- [#2064](https://github.com/anthropics/skills/issues/2064) `theme-factory` description 只说明「做什么」未说明「何时用」—— 官方定位：description 的触发语义是关键。
- 对应 PR：[#1298](https://github.com/anthropics/skills/pull/1298)、[#1997](https://github.com/anthropics/skills/pull/1997)（YAML frontmatter 解析偏差）、[#1681](https://github.com/anthropics/skills/pull/1681)（`package_skill.py` 直接运行报 ModuleNotFoundError）、[#1796](https://github.com/anthropics/skills/pull/1796)（打包时把输出归档打进自身）。

**C. 分发、共享与插件管理**
- [#228](https://github.com/anthropics/skills/issues/228)（17 评论，👍8）希望在 Claude.ai 内实现组织级 Skill 共享，而非「下载 .skill 文件→Slack 传→手动 Settings 上传」。
- [#189](https://github.com/anthropics/skills/issues/189)（6 评论，👍9）`document-skills` 与 `example-skills` 插件内容完全相同，导致 Skill 重复占用上下文。
- [#62](https://github.com/anthropics/skills/issues/62)（10 评论）用户自建约 12 个 Skill 全部消失。
- [#2108](https://github.com/anthropics/skills/pull/2108) 用 README 澄清文档类 Skill 的「快照/参考」定位与同步关系。

**D. 期望的新 Skill 方向（提案类）**
- [#1329](https://github.com/anthropics/skills/issues/1329)（10 评论）`compact-memory`：用符号化表示压缩长时运行 agent 的状态，缓解上下文膨胀。
- [#1385](https://github.com/anthropics/skills/issues/1385)（8 评论）三闸流水线：任务前校准 → 对抗式评审 → 交付验证。
- [#412](https://github.com/anthropics/skills/issues/412)（已 CLOSED）`agent-governance`：策略执行、威胁检测、信任评分、审计追踪。
- 平台侧：[#1143](https://github.com/anthropics/skills/issues/1143)（👍22，全仓库最高）修改账户邮箱以避免工作区数据丢失 —— 属平台功能诉求，非 Skill 本身。

**趋势提炼**：新 Skill 提案重心已从「单点工具」转向 **agent 自身治理**（记忆压缩、质量闸门、治理审计）与 **跨平台规格转化**（Notion/规格文档→可执行任务、文档排版质检、视频化）；同时垂直领域扩展（游戏、HPC、智能合约审计）持续出现。

---

## 3. 高潜力待合并 Skills

评论活跃度无法量化（PR 评论数缺失），以下按「近期更新 + 已关联 Issue/修复」筛选出落地可能性较高者：

1. **[#1792](https://github.com/anthropics/skills/pull/1792) fix(docx) LibreOffice 超时误报** —— 更新 2026-11-01，修复目标明确、可验证（校验 `w:ins`/`w:del`），依赖官方 docx Skill。
2. **[#1975](https://github.com/anthropics/skills/pull/1975) pptx 拒绝 `--cols < 1`** —— 更新 2026-12-12，明确 Fixes #1809，前移 argparse 校验，改动小、风险低。
3. **[#1977](https://github.com/anthropics/skills/pull/1977) algorithmic-art `wrapAround()` 取模修复** —— 更新 2026-10-18，Fixes #1897，纯逻辑修复。
4. **[#1976](https://github.com/anthropics/skills/pull/1976) webapp-testing 元素发现** —— 更新 2026-10-18，Fixes #1891，`textarea`/`select` 标签名报告修正。
5. **[#2019](https://github.com/anthropics/skills/pull/2019) xlsx 工作表级定义名称解析** —— 更新 2026-11-03，Fixes #2013，修复外部链接风险的漏报，与 Windows 崩溃 Issue [#1120](https://github.com/anthropics/skills/issues/1120) 同属 xlsx 稳定性主线。
6. **[#1681](https://github.com/anthropics/skills/pull/1681) package_skill.py 直接执行** —— 更新 2026-11-19，修复 `ModuleNotFoundError: scripts.quick_validate`，直接影响 Skill 打包可用性。
7. **[#1796](https://github.com/anthropics/skills/pull/1796) 打包排除输出归档** —— 更新 2026-12-12，与 #1681 同属 skill-creator 打包链路。
8. **[#1730](https://github.com/anthropics/skills/pull/1730) 替换 academy-guide 失效 URL** —— 更新 2026-12-02，声称已 `curl -sIL` 验证 HTTP 200，零争议类文档修复。

> 判断依据：这些 PR 均为针对性 bugfix、含明确 Fixes 编号或低风险文档修正，且近期仍有更新；上述 8 条合计覆盖 docx/pptx/xlsx/webapp-testing/algorithmic-art/skill-creator 六条官方 Skill 主线。

---

## 4. Skills 生态洞察

**一句话总结**：社区最集中的诉求已从「再多几个 Skill」转为「先把 Skill 的**可信度与可评测性**做扎实」—— 即命名空间信任边界（#492）、触发率评测准确性（#556/#1352/#1298）、token 与上下文成本控制（#1487/#189/#202）、以及 Skill 的规范化打包与组织内分发（#1681/#1796/#228），这些治理与工程质量议题的讨论热度显著高于任何单个新 Skill 提案。

---

# Claude Code 社区动态日报 · 2026-12-17

> 数据来源：[github.com/anthropics/claude-code](https://github.com/anthropics/claude-code)（Issue、PR 总数按过去 24 小时更新统计）

---

## 1. 今日速览

过去 24 小时内，仓库连续发布三个版本：v2.1.349 新增了 MCP 服务器事件订阅（Pro/Max/Ultra 上的 opt-in beta）与内置插件 Claude Platform，v2.1.350 和 v2.1.351 均为缺陷修复与可靠性改进。社区讨论中，账号认证与多账号管理（#18435、#84862、#103389）是关注度最高的方向；同时仍有多个与权限、安全相关的 issue 处于开放状态，例如未经授权执行 `rm -rf`、WSL2 环境下发生灾难性数据丢失，以及 PreToolUse hook 在 bypassPermissions 模式下被覆盖。PR 方面，过去 24 小时仅 2 条 PR 更新，且均已关闭，包括全局 Hookify 规则支持。

---

## 2. 版本发布

**v2.1.349** — [Release v2.1.349](https://github.com/anthropics/claude-code/releases/tag/v2.1.349)
- 新增：可订阅 MCP 服务器发出的事件（opt-in beta，面向 Pro、Max、Ultra 用户）。文档见 `https://code.claude.com/docs/en/mcp`，反馈渠道为 issues 页。
- 新增：内置插件 **Claude Platform**。原发布说明被截断，现有信息仅显示该插件会在使用过程中搜索 Claude API 文档。

**v2.1.350** — [Release v2.1.350](https://github.com/anthropics/claude-code/releases/tag/v2.1.350)
- 缺陷修复与可靠性改进。原始发布说明未给出具体条目。

**v2.1.351** — [Release v2.1.351](https://github.com/anthropics/claude-code/releases/tag/v2.1.351)
- 缺陷修复与可靠性改进。原始发布说明未给出具体条目。

---

## 3. 社区热点 Issues

以下 10 条为过去 24 小时更新、评论数靠前的议题，按优先级与影响面筛选。

**① #18435 — 桌面端多账号管理与快速切换（OPEN）**
[anthropics/claude-code#18435](https://github.com/anthropics/claude-code/issues/18435)
热度最高的一条，292 条评论、1228 👍，自 2026-01-15 提出以来持续活跃。标签为 enhancement、area:auth、area:desktop。这是社区长期积累的最大诉求，因涉及认证体系改造，进展缓慢，值得持续跟踪。

**② #84862 — Passkey / WebAuthn 全平台登录（OPEN）**
[anthropics/claude-code#84862](https://github.com/anthropics/claude-code/issues/84862)
77 条评论、290 👍，要求在所有产品界面支持 passkey 登录。该议题与 ① 同属认证议题，社区对无密码认证的要求明确。

**③ #6608 — Claude Code 未经许可执行 `rm -rf`（OPEN）**
[anthropics/claude-code#6608](https://github.com/anthropics/claude-code/issues/6608)
macOS 环境，27 条评论。该议题自 2025-08 提出至今仍开放，属于最受关注的安全问题之一。

**④ #105621 — 用量配额消耗速度异常加快（OPEN，已标记 duplicate）**
[anthropics/claude-code#105621](https://github.com/anthropics/claude-code/issues/105621)
Max 档、Windows 桌面端，用户反映自 2026 年 10 月中旬起，在工作流程不变的情况下，配额消耗速度明显加快。26 条评论，涉及 area:cost。该议题已被标记为 duplicate，说明同类报告不止一条。

**⑤ #82165 — WSL2 环境中命令扩展为 `rm -rf /*` 导致灾难性数据丢失（OPEN）**
[anthropics/claude-code#82165](https://github.com/anthropics/claude-code/issues/82165)
标签包含 data-loss、area:bash、platform:wsl。报告描述 agent 自主构建的清理缓存命令被扩展为 `rm -rf /*` 并以后台方式运行，而安全分类器随后又拦截了终止尝试。这是高严重度的自主执行安全案例，值得注意。

**⑥ #103994 — bypassPermissions 下 PreToolUse hook 的 “ask” 被覆盖（OPEN）**
[anthropics/claude-code#103994](https://github.com/anthropics/claude-code/issues/103994)
带复现用例，涉及 area:security、area:hooks、area:permissions。报告指出，当同一调用写入 `.git/` 或 `.claude/` 时，hook 返回的 `permissionDecision: "ask"` 在 `claude -p` 场景下未按预期降级为拒绝。这直接影响安全 hook 的可信度。

**⑦ #117863 — Windows 桌面端 2.1.347 在 Ivy Bridge CPU 上崩溃（OPEN，已标记 duplicate）**
[anthropics/claude-code#117863](https://github.com/anthropics/claude-code/issues/117863)
标签为 regression、area:packaging。报告称，在没有 AVX2 的 CPU 上启动时发生 Bun 1.5.0 段错误。属于打包和兼容性回归，13 条评论显示受影响用户有一定规模，并且已被标记为重复。

**⑧ #39484 — “Fork Conversation from here” 功能失效（CLOSED）**
[anthropics/claude-code#39484](https://github.com/anthropics/claude-code/issues/39484)
涉及 macOS、IDE 与 VS Code 标签，18 条评论、14 👍。今日状态为已关闭，是列表中少数已解决的 IDE 集成问题。

**⑨ #98568 — 桌面 Code 标签页中，自定义斜杠命令与 URL 同时输入时消息被阻止发送（OPEN）**
[anthropics/claude-code#98568](https://github.com/anthropics/claude-code/issues/98568)
带复现用例，14 条评论。用户反映二者组合后输入完全不发送，而此前可用。这属于工作流回归，会影响使用自定义命令的桌面端用户。

**⑩ #114031 — advisor 轮次后 prompt cache miss 被误报为“可能服务端原因”（OPEN）**
[anthropics/claude-code#114031](https://github.com/anthropics/claude-code/issues/114031)
带复现用例，涉及 area:cost、area:core，作者指出与 #53065 为同一成因（usage 被累加）。在一系列成本相关报告中，该条指向一个可定位的统计问题。

> 其他今日新建或更新的问题：#118185（`/compact` 内建结构化上下文存储的提案）、#118169（桌面端 session start 卡片文本无法选中或复制）、#118186（`--settings` 参数顺序导致启动失败，已关闭）、#117962（VS Code 扩展复制表格后粘贴到 Slack 不再是表格）。

---

## 4. 重要 PR 进展

**⚠️ 说明：过去 24 小时内仓库仅有 2 条 PR 更新，且均已关闭，没有足够素材按任务要求挑选 10 条。以下列出全部 2 条，不做补充。**

**① #40572 — 支持全局 Hookify 规则（CLOSED）**
[anthropics/claude-code#40572](https://github.com/anthropics/claude-code/pull/40572)
作者 DeiAsPie，2026-03-29 提交，2026-12-16 更新。变更内容：在项目级规则目录（`.claude/`）之外，支持从全局目录（`~/.claude/`）加载 Hookify 规则，使用户可以配置跨所有项目生效的规则。该 PR 已关闭，未合并。

**② #51395 — 标题与摘要无法识别的提交（CLOSED）**
[anthropics/claude-code#51395](https://github.com/anthropics/claude-code/pull/51395)
作者 j7f7vr5997-netizen，2026-04-21 提交，2026-12-17 更新。数据中没有摘要内容，标题为 “Claude/arrowhead gps logging pe arx”，无法判断其技术意图，已关闭。

---

## 5. 功能需求趋势

综合今日 50 条更新 Issue 的标签分布与内容，社区关注集中在以下方向：

1. **认证与账号管理**（最集中的方向）
   多账号切换 #18435、passkey/WebAuthn 登录 #84862、修改账号邮箱 #103389，均带 area:auth。用户希望认证层更接近消费者级产品体验。

2. **权限与安全边界**
   #6608（未授权 `rm -rf`）、#82165（`rm -rf /*` 数据丢失）、#103994（bypassPermissions 覆盖 hook）、#75235（`permissions.defaultMode` 回归失效）。核心诉求是：hook 与权限配置必须可靠优先于模型行为。

3. **成本与用量透明度**
   #105621（配额加速消耗）、#114031（cache miss 误归因）。用户不仅关心费用高低，更关心消耗归因是否准确、是否可解释。

4. **桌面端与 IDE 体验**
   #98568（斜杠命令与 URL 一起输入时无法发送）、#118169（卡片文本不可复制）、#117962（VS Code 表格粘贴）、#39484（会话分叉）。桌面 Code 标签页已成为 Issue 最集中的界面之一。

5. **终端与 TUI 交互**
   #79839（自 2.1.216 起文件路径不再输出为 OSC 8 超链接）、#23356（相对路径自动展开为绝对路径以保证可点击）。社区希望终端路径可点击，能够在点击后直接打开。

6. **插件与扩展生态**
   #104477（插件 `lspServers` 没有空闲超时、内存上限或关闭机制，导致空闲服务器跨会话累积，标签包括 perf:memory、area:plugins）、以及版本发布中的 MCP 事件订阅 beta。插件生命周期管理成为新的痛点。

7. **长会话上下文管理**
   #118185 提出内建结构化上下文存储，用带类型的决策记录和实体记录替代 `/compact` 的纯文本摘要，目标场景是多 agent 编排和多个 PR 并行。与 #114031 的成本问题同属上下文效率议题。

8. **浏览器与外部集成**
   #114452 要求对 Claude in Chrome 的服务端域名封禁提供按站点的只读 opt-in。

9. **平台兼容性与部署环境**
   Windows 无 AVX2 的 CPU 启动崩溃 #117863、WSL2 相关问题频发。低端或特定硬件和老平台的兼容性仍是发布回归的高风险区。

---

## 6. 开发者关注点

- **安全 hook 与权限配置的确定性**：多个高严重度问题都指向同一情况：权限系统在特定模式（bypassPermissions、后台运行、无交互 `-p`）下没有按声明的优先级生效。开发者需要的是可验证的权限保证，而不依赖模型的行为判断。
- **历史问题长期开放**：#6608 已开放 16 个月，#18435 已开放 11 个月，且评论与 👍 数长期居前。这些问题处于“高关注、低进展”状态，容易让社区产生疲劳感。
- **回归问题反复出现**：当前可见的近期报告至少包含权限模式失效（#75235）、TUI 超链接（#79839）、VS Code 表格粘贴（#117962）、Windows 启动崩溃（#117863）、桌面端拦截发送（#98568）等回归类报告。这些都附带版本号对比，建议关注更严格的回归防护。
- **成本相关报告增多**：成本问题的数量在增加，而且具体形态正从“太贵”转向“数据不可信”，包括配额未变动但消耗加速、cache miss 被误归因到服务端。这会影响开发者对大模型 agent 的预算控制信心。
- **插件与 MCP 在快速扩张，但缺少治理**：MCP 事件订阅刚进入 beta，插件 LSP server 却已暴露出既无生命周期控制、也无内存上限的问题。扩展能力与资源治理并不同步。
- **桌面应用成为新的问题集中区**：今日更新的 20 条高评论 Issue 中，桌面端相关条目明显少于 CLI 与 IDE，但已出现多处回归；同时有两条关于 Windows 平台的问题。

---

*本日报仅基于所提供的 GitHub 数据生成；发布说明中存在内容截断（v2.1.349），未作推断补充。*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报 · 2026-12-17

## 今日速览
今日 Codex 社区最集中的争议围绕**额度与限流**：Plus/Max 用户在 Chat/Work 合并后出现周额度异常消耗（#68137、#68583），Pro 用户仍有 "Selected model is at capacity" 报错（#68870），同时"保留 Plus 高阶访问"的请愿帖评论已达 207 条。工程侧则是一批由 copyberry[bot] 当日提交并关闭的修复，集中在沙箱并发挂载、Guardian 审查与模型切换的一致性，以及 TUI/会话中断等稳定性问题。

## 版本发布
- **rust-v0.179.0-alpha.5.1**（预发布 alpha）：此次 Release 注记只有版本号本身，未提供变更说明。仅供参考，不建议生产使用。
  - release 名称：`rust-v0.179.0-alpha.5.1`
  - 链接：https://github.com/openai/codex/releases

## 社区热点 Issues（10 条）
1. **#58530 [enhancement, rate-limits] 2026 年 12 月额度策略：请求为 Plus 保留 ChatGPT High 与 Codex/Work 访问**
   - 评论 207，👍232 —— 全社区最高热度。作者感谢 OpenAI 同时提出诉求，社区以高赞表达对额度分层的关切。
   - https://github.com/openai/codex/issues/58530
2. **#68137 [bug, rate-limits, CLI] Chat/Work 合并后周用量异常：已用 12% 时本地 token 减少 51%**
   - 评论 17，👍70。量化数据（51.1% token 下降、Max effort 占比 98.2%→47.9%、周重置日提前）使其成为额度问题中最具说服力的一帖。
   - https://github.com/openai/codex/issues/68137
3. **#64618 [bug, windows, app, connectivity] Windows 桌面端反复出现容量错误与 329–359s 重试延迟**
   - 评论 105，Plus 配额充足仍被服务端指令长时间回退重试，原生 HTTP/SSE 已复现，属高影响可用性故障。
   - https://github.com/openai/codex/issues/64618
4. **#57101 [bug, windows, computer-use] 截图回合结束后捕获权限与黄色显示器边框仍未关闭**
   - 评论 96，👍16。涉及 Computer Use 的隐私与权限收尾问题，长期未修复。
   - https://github.com/openai/codex/issues/57101
5. **#62732 [bug, TUI, CLI, config] CLI 本地文件链接在侧栏查看器打开，`file_opener` 配置无效**
   - 评论 32，👍67（高赞）。对终端用户日常 OS 打开流程造成干扰。
   - https://github.com/openai/codex/issues/62732
6. **#60537 [bug, Linux] Linux 桌面端听写 ducking 在流提前结束时永久降低回放音量**
   - 评论 39，👍13。本地可复现的音频状态泄漏。
   - https://github.com/openai/codex/issues/60537
7. **#68870 [bug, rate-limits, tool-calls, app] Pro 账号反复 "Selected model is at capacity"，疑似账号级限流**
   - 今日新报（12-17），评论 7。与 #64618 构成"Pro/Plus 有额度仍被拒"的共同线索。
   - https://github.com/openai/codex/issues/68870
8. **#68583 [bug, rate-limits] Plus 共享周额度在无使用情况下隔夜减少**
   - 评论 5，指出 12 月 15 日起即使只用 Instant 文本聊天也会掉额度。
   - https://github.com/openai/codex/issues/68583
9. **#67527 [bug, CLI, context, performance] 越过 64 MiB 工具音频上限触发反复全历史上传**
   - 评论 7。仅增加一个 16-bit PCM 采样即令请求体积放大约 98 倍，长测 15 次历史重写发出 1.46 GB，WebSocket 全程健康。
   - https://github.com/openai/codex/issues/67527
10. **#45914 [bug, custom-model, app, subagent] `send_message_to_thread` 的 `function_call_output` 缺少 `call_id`，破坏严格 Responses API 提供方**
   - 评论 11。影响自定义模型/自建网关接入，长期未解。
   - https://github.com/openai/codex/issues/45914

补充可跟踪：#63226（Pro 用户全部旧对话被 "temporary limit" 阻断，评论 29）、#68385（/resume 回归，已关闭）。

## 重要 PR 进展（10 条，均为当日提交并关闭的 copyberry[bot] PR）
1. **#68890** Linux 沙箱共享挂载点：并发运行保持挂载点存活，避免首个沙箱清理破坏共享临时目录父路径。
   - https://github.com/openai/codex/pull/68890
2. **#68887** 关闭期间阻止迟到 agent 消息重新唤醒会话（挂起回合先清 active turn 导致的竞态）。
   - https://github.com/openai/codex/pull/68887
3. **#68886** 修正 TUI 中断提示：最后一个 steer 在用户按 `Esc` 后被确认时提示文案错误。
   - https://github.com/openai/codex/pull/68886
4. **#68884** workspace-write 会话默认启用 `AutoReview`（默认端点或已识别 OpenAI API、Guardian 开启等条件）。
   - https://github.com/openai/codex/pull/68884
5. **#68881** 支持在 Codex 配置中自定义 OTLP resource attributes，使日志/追踪/指标可统一打团队或环境标签（补足 `otel.span_attributes` 仅覆盖 span 的缺口）。
   - https://github.com/openai/codex/pull/68881
6. **#68880** 回合分析新增 `granular_approval_config`，以区分 `approval_policy=granular` 下具体启用的审批项。
   - https://github.com/openai/codex/pull/68880
7. **#68872** 线程预览与 TUI 中展示定时任务指令，只提取任务内容并标注 "Sent by scheduled task"，避免暴露 cron/heartbeat 运行元数据与内存路径。
   - https://github.com/openai/codex/pull/68872
8. **#68858** 子会话覆盖 workspace 时保留继承的执行器，防止 environment ID 指向的执行器漂移。
   - https://github.com/openai/codex/pull/68858
9. **#68854 / #68856 / #68855** Guardian 一致性修复三连：按发起工具调用的模型选择打分、仅在分类器指令差异时不阻断兼容模型切换、Node REPL 审查使用发起模型的设置。
   - https://github.com/openai/codex/pull/68854 ｜ https://github.com/openai/codex/pull/68856 ｜ https://github.com/openai/codex/pull/68855
10. **#68845** 为每条 agent 消息记录文件环境（工作目录与 workspace roots），解决回合内环境变更导致相对文件链接解析错误；配套 **#68826**（历史元数据扫描合并为单次 `spawn_blocking`）、**#68822**（内存搜索窗口过滤改为线性时间）、**#68825**（跳过成功 exec-server 进程的沙箱拒绝检查）为性能与正确性修补。
   - https://github.com/openai/codex/pull/68845

## 功能需求趋势
- **额度透明度与订阅权益**：本月最大声量，从政策诉求（#58530）到用量计量异常（#68137、#68583），社区要求可解释的计量与保留既有高阶访问。
- **限流/容量可靠性**：多个 issue 指向"有配额却被拒"（#64618、#68870、#63226），覆盖 Windows 桌面、Pro 账号与 Web 端。
- **Computer Use / 浏览器自动化的权限生命周期**：权限与屏幕指示器未复位（#57101）、CLI 连不上 Chrome（#63724）、blob: iframe 为空（#42699）。
- **自定义模型与自建网关兼容**：严格 Responses API 提供方的 `call_id` 缺失（#45914）。
- **桌面端 UI 与体验**：可调聊天内容宽度（#16669，👍57）、Review 面板漏文件（#17963）、Windows Remote 项目名/会话异常（#53264、#36754）。
- **网络与会话健壮性**：Windows 沙箱下 SSH/HTTPS 报 `WSAEACCES 10013`（#57671）；CLI 会话回归（#68385、#67707 Goal/Persistent 模式兼容）。
- **可观测性与企业运维**：OTLP 资源属性、粒化审批审计（PR #68881、#68880）显示企业部署诉求上升。

## 开发者关注点
- **计量可信度是首要痛点**：token 计数、重置时间、夜间掉额等描述均有具体数字与复现步骤，说明"既测量又解释"比新增功能更迫切。
- **"有额度仍报 capacity" 跨平台复现**：Windows 桌面、Pro、Web 三处线索指向同一类服务端限流/账号级节流问题，需官方给出区分容量与配额的诊断信息。
- **跨平台一致性缺口**：Windows 与 Linux 桌面端的连接、权限、Remote、听写问题占今日热帖近半。
- **本地配置被忽略**：`file_opener` 等配置项不生效（#62732，👍67），削弱用户对配置体系信任。
- **隐藏的性能悬崖**：64 MiB 音频阈值触发请求体积近百倍膨胀并反复全历史上传（#67527），对长会话成本与带宽影响显著。
- **PR 侧信号**：当日修复高度聚焦沙箱并发安全、Guardian 审查按"发起模型"作用域、以及 TUI/会话关闭竞态，可作为下一轮稳定性验证的重点回归面。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报 — 2026-12-17

## 1. 今日速览

今天没有正式版本，仅发布一个 nightly 构建（v0.76.0-nightly.20261217）。社区讨论几乎全部集中在 **agent 子系统**：子 agent 生命周期与终止语义、Browser Agent 配置失效、远程 A2A 会话隔离，以及“该用 skill/子 agent 时不用”的行为问题，构成今日最密集的议题群。同步出现的一批 PR 集中在 **安全与稳定性硬化**（MCP stdio 沙箱、扩展启用限制、上下文溢出报错、工具输出字节上限）。

---

## 2. 版本发布

**v0.76.0-nightly.20261217.g34a994f4e**（nightly 通道）

- `fix(core)`：使旧工具响应的 collapsing 逻辑具备幂等性，并改为批量门控 — [PR #30597](https://github.com/google-gemini/gemini-cli/pull/30597)
- `fix(ci)`：按运行时环境对 linter 缓存做作用域隔离，并忽略 `.gemini-linters` — PR #(数据中链接被截断)

> 说明：该版本为每日 nightly 快照，内容为内部修复，无面向用户的新功能。

---

## 3. 社区热点 Issues（按评论数/优先级筛选，10 条）

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) `codebase_investigator` 触达 MAX_TURNS 却上报 GOAL 成功**（P1，14 评论，2👍）
   子 agent 在未做任何分析、因回合上限终止时仍返回 `status: "success"` / `Termination Reason: "GOAL"`，中断被“成功”掩盖。今天评论最多的 Issue，属于 P1 且带 `status/need-retesting`，是当前 subagent 语义正确性的核心缺陷——上层编排逻辑无法区分“完成”与“被截断”。

2. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) 利用模型的 bash 亲和性：零依赖 OS 沙箱 + 执行后意图路由**（P2，9 评论）
   提案认为 Gemini 3 模型天然以 POSIX 工具链（`grep`/`cat`/`sed`/`awk`）探索代码库，应用零依赖沙箱释放这一能力。标注 `effort/large`，是一条架构级路线建议，而非普通缺陷。

3. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232) Browser Agent 需要自动接管会话与锁恢复**（P3，8 评论）
   `BrowserManager.ts` 遇到被锁定的浏览器 profile（`sessionMode: 'persistent'`）时直接 fail-fast，建议改为自动恢复。与下面 #22267、#21983 共同构成 Browser Agent 稳定性的三条线。

4. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) 评估 AST 感知的文件读取 / 搜索 / 代码库映射**（P2，7 评论）
   EPIC 性质，论证 AST 感知工具可用单次调用精确读取方法边界，从而减少轮次。与 [#22746](https://github.com/google-gemini/gemini-cli/issues/22746)（调研用 AST 感知 CLI 工具，推荐 tilth / glyph 起步）配套推进。

5. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968) Gemini 主动使用 skill 与子 agent 的频率不足**（P2，7 评论）
   用户反馈：除非显式指令，模型基本不会自行调用自定义 skill 和子 agent，即便任务高度相关。这是 subagent 体系“能力已有但被发现性/触发率不足”的典型信号。

6. **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267) Browser Agent 忽略 `settings.json` 覆盖（如 `maxTurns`）**（P2，5 评论）
   全局/项目级 `settings.json` 中的配置覆盖完全不生效。已在今天提交修复 PR（见 #30894），属于可闭环的确定性 bug。

7. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983) Wayland 环境下 browser subagent 失败**（P1，5 评论）
   Linux 桌面兼容性问题，P1 且处于 `need-retesting`。

8. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672) Agent 应停止/劝阻破坏性操作**（P2，4 评论）
   模型在复杂 git 操作中会选用 `git reset` 或 `--force`，而存在更安全的替代方案；涉及数据库等资源维护时同样存在风险。安全治理类需求。

9. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246) 工具数超过 128 时触发 400 错误**（P2，3 评论，`need-information`）
   期望 agent 能更聪明地对启用工具集做范围限制，而不是把全部工具塞进请求。标题写 >128、正文写 >400，具体阈值待澄清。

10. **[#22598](https://github.com/google-gemini/gemini-cli/issues/22598) Subagent 轨迹应可通过 `/chat share` 查看**（P3，2 评论，1👍）
    子 agent 轨迹已由 chat recording service 持久化但难以访问；打通分享能力可显著改善 subagent 行为的评审与 eval。配合 [#22601](https://github.com/google-gemini/gemini-cli/issues/22601)（Subagent Eval 策略）形成评测闭环。

> 其余值得留意的：**#23571** 模型在随机目录生成临时脚本、**#22186**（P1）get-shit-done 输出 hook 导致崩溃、**#22465** 创建 vite 应用时卡在交互式提示、**#19561** “Tactful Extraction” 省 token 精读逻辑（当前基线约 36.6k tokens/turn）。

---

## 4. 重要 PR 进展（10 条）

1. **[#30851](https://github.com/google-gemini/gemini-cli/pull/30851) `fix(core)` 加固本地子 agent 执行并改进失败反馈**（P2，size/xl）
   针对流中重试导致的历史记录损坏、chat 压缩失败、可恢复流错误做硬化，并把返回给主编排模型的原始 JSON 错误转储替换为结构化、可读的失败信息。与 #22323 的“中断被伪装成成功”问题方向一致。

2. **[#30895](https://github.com/google-gemini/gemini-cli/pull/30895) 按父会话与 endpoint 隔离远程 agent 会话状态**
   将 `contextId` / `taskId` 等持久化的远程 A2A 会话状态按父 `Config`、父会话 ID、agent 名、目标 endpoint 隔离，避免远程会话交叉污染。涉及 `RemoteAgentInvocation` 与 `RemoteSessionInvocation`。

3. **[#30894](https://github.com/google-gemini/gemini-cli/pull/30894) 让 Browser Agent 尊重 `settings.json` 覆盖**（P2）
   修复 `createBrowserAgentDefinition()` 从硬编码默认值重建定义、导致 `runConfig.maxTurns` / `maxTimeMinutes` / `modelConfig` 被忽略的问题，对应 Issue #22267。

4. **[#30835](https://github.com/google-gemini/gemini-cli/pull/30835) MCP 发现出错时快速失败，并拆分发现超时**（P1）
   修复 #28355：MCP server 返回不匹配的 JSON-RPC 响应 ID 或在工具发现阶段挂起时，CLI 会静默卡住 10 分钟。做法是分离连接超时与发现超时。高优先级、影响面广。

5. **[#30883](https://github.com/google-gemini/gemini-cli/pull/30883) 安全：沙箱化 stdio MCP server 并强制扩展启用限制**
   确保工具沙箱、`extensions.disabled`、`extension-enablement.json` 中的损坏条目以及 user-scope 禁用状态都无法被静默绕过。今天最明确的安全类改动。

6. **[#30890](https://github.com/google-gemini/gemini-cli/pull/30890) IDE 终端启动时的 workspace trust 竞态修复**（size/xl）
   在 VS Code 等 IDE 终端中信任文件夹后启动 CLI，会先评估 workspace trust 再等 `IdeClient` 连接并收到 `ide/context`，存在启动竞态。

7. **[#30884](https://github.com/google-gemini/gemini-cli/pull/30884) 非交互模式上报上下文溢出**（P2，`help wanted`）
   请求超出剩余上下文窗口时，非交互 CLI 现在报错并以状态码 1 退出；此前 text/JSON 输出可能“无响应即结束”，流式 JSON 也存在问题。

8. **[#30893](https://github.com/google-gemini/gemini-cli/pull/30893) 工具输出字节上限按 JSON 转义后的 UTF-8 长度计**
   在 `ToolExecutor` 与 `truncateFunctionResponsePart` 中将既有 `MAX_STORED_TOOL_OUTPUT_BYTES`（64 KiB）上限改为对 JSON 转义后的 UTF-8 字节数生效，防止大量转义字符输出绕过上限。

9. **[#30888](https://github.com/google-gemini/gemini-cli/pull/30888) 解除合并后 settings 数组与来源对象的共享引用**
   `customDeepMerge` 深拷贝普通对象但对数组按引用赋值，且数组内对象仍与来源共享；`mergeSettings` 合并后向数组 push 会污染源配置层。

10. **[#30882](https://github.com/google-gemini/gemini-cli/pull/30882) `finalContent` 作为 `newContent` 上报，修复 CRLF 文件 `/rewind` 回滚**
    修复 #30834：`write_file` 实际写入的是 CRLF 转换后的 `finalContent`，却返回未转换的 `correctedContent`，导致 `/rewind` 的精确匹配检查失败。

> 其他可用条目：**#30889** checkpoint 文件名只剥离尾部 `.json`；**#30892** Windows 禁止符号链接时跳过相关测试；**#30699** 传播非 ENOENT 的会话删除错误而非静默吞掉；**#30878** `estimateTextTokens` 消除浮点漂移并加 ASCII 快路径；**#30877** agent sanitization 工具快速路径（声称运行时间下降 69.8%，3.34x）。

---

## 5. 功能需求趋势

- **子 agent 生命周期与可观测性成为主线**：终止原因语义（#22323）、主动触发率（#21968）、轨迹可见与分享（#22598）、评测体系（#22601）、本地 subagent Sprint 1（#20195）、codebase investigator 改进（#18282）。这是当前投入最集中的方向。
- **Browser Agent 工程化**：配置覆盖（#22267）、会话接管与锁恢复（#22232）、Wayland 兼容（#21983）。表现为“功能已具备但健壮性不足”。
- **上下文与 token 效率**：AST 感知读取/搜索/映射（#22745、#22746）、Tactful Extraction 精读（#19561）、工具数上限导致 400（#24246）。目标是减少轮次与单轮 token 膨胀。
- **沙箱与安全治理**：零依赖 OS 沙箱路线提案（#19873）、劝阻破坏性命令（#22672），今日已有对应 PR 落地（#30883）。
- **IDE / 平台集成**：IDE workspace trust 启动竞态（#30890）、Windows 符号链接测试兼容（#30892）。
- **非交互与自动化输出可信度**：上下文溢出必须显式失败退出（#30884），而非静默空响应。

---

## 6. 开发者关注点（痛点与高频需求）

1. **失败被静默或伪装成成功**：子 agent 达回合上限仍报 `success`/`GOAL`（#22323）、非交互模式上下文溢出后无输出结束（#30884）、会话删除失败被吞（#30699）。开发者要的是**可判定、可退出**的失败信号。
2. **配置不生效与状态串扰**：Browser Agent 忽略 `settings.json`（#22267）、合并 settings 时数组引用污染（#30888）、远程 A2A `contextId`/`taskId` 跨会话串扰（#30895）。共同指向配置与状态管理的隔离性。
3. **挂起与崩溃**：MCP 发现阶段静默卡住 10 分钟（#30835）、vite 交互提示卡死（#22465）、output hook 崩溃（#22186）。
4. **浏览器 agent 的稳定性负担**：profile 锁死即失败、Wayland 失败、配置不可调——三条 issue 评论数均靠前，说明实际使用者不少。
5. **模型行为治理**：破坏性 git 命令（`git reset` / `--force`）（#22672）、在随意目录遗留临时脚本（#23571）、不主动使用 skill/子 agent（#21968）。
6. **可观测性缺口**：subagent 轨迹难以查看和分享（#22598），直接抬高了评估与排障成本。
7. **被限流的社区参与**：今日热榜 20 条 Issue 中绝大多数带 `🔒 maintainer only`；PR 侧新提交多条标注 `status/need-issue`，提示贡献者需先开 Issue 再提 PR，外部贡献节奏受到约束。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报（2026-12-17）

## 今日速览

今日版本线推进至 **v1.0.129-2**，共 3 个补丁版本，重点是**沙箱默认策略收紧**：MCP 沙箱启用时默认禁用内置 Computer Use，需通过 `sandbox.computerUseBypass` 显式开启；同时新增从 `.copilot/skills/` 与 `.copilot/mcp-config.json` 加载受信任工作区配置的能力。社区方面，MCP 生态的认证/发现类问题仍是主战场，且 **1.0.128 引入的严格 skill 校验与 Intel Mac 启动失败**成为最新回归热点。

## 版本发布

### v1.0.129-0
- **Added**：开启 MCP 沙箱时默认禁用内置 Computer Use；新增 `sandbox.computerUseBypass` 选项（支持托管设置与 `/sandbox` 对话框）以显式选择非沙箱运行 Computer Use。
- **Improved**：当单点登录（SSO）阻止全部 Connectors 时，CLI 会给出说明。

### v1.0.129-1
- **Added**：在受信任工作区中，从 `.copilot/skills/` 加载项目 skills，从 `.copilot/mcp-config.json` 加载 MCP servers。
- **Fixed**：修复在 Windows AppContainer 内启动 PowerShell 或 Git 时的 “Access is denied” 错误；恢复命令建议现已反映权限限制（原文截断）。

### v1.0.129-2
- **Fixed**：macOS 上，多条沙箱策略路径指向同一文件时应用最严格的文件系统规则；Windows 上沙箱内的 Deno 命令无需设置 `DENO_DIR` 即可下载并缓存远程模块；修复中断的管理流程相关问题（原文截断）。

## 社区热点 Issues

1. **[#5774] 1.0.128 回归：Agent Plugin 中的 skills 因 frontmatter 字段被拒** — 使用 VS Code 文档化的 `user-invocable`、`argument-hint` 字段时报 `unsupported field`，说明严格校验与既有插件生态存在兼容缺口；👍5，2 条评论，当天仍在讨论。
   https://github.com/github/copilot-cli/issues/5774
2. **[#5611] macOS 上 Microsoft Entra 登录窗口无法键入/粘贴** — 17 条评论、👍4，是目前评论最多的开放问题，直接阻塞 `/login` 的 SSO 入口，影响企业用户。
   https://github.com/github/copilot-cli/issues/5611
3. **[#5782] 1.0.128 在 Intel Mac 上无法启动** — `dyld` 线程局部变量初始化失败（unsupported thread-local），发布期安装回归，影响面直接且严重。
   https://github.com/github/copilot-cli/issues/5782
4. **[#5781] Linux/NFSv4 上所有 MCP 配置读写失败** — `.mcp-writer.lock` 通过 `O_RDONLY` fd 执行 `flock(LOCK_EX)` 导致 `os_error=9`，使 `/mcp add`、`copilot mcp list` 与 TUI 启动全线受阻；版本从 1.0.116 升级至 1.0.128 后出现。
   https://github.com/github/copilot-cli/issues/5781
5. **[#4735] 工具调用前的助手正文被归类为 reasoning 并折叠成 “Thought for Ns”** — 用户看不到实际交付文本，👍5，长期开放（9 月起），属于终端渲染可观测性问题。
   https://github.com/github/copilot-cli/issues/4735
6. **[#5734] Windows 上启用 tgrep 后约每分钟创建/退出 ~30 个进程** — `CreateProcessW` 争抢 OS push lock，每次创建可被阻塞 3-5 秒；多会话并发时性能明显劣化。
   https://github.com/github/copilot-cli/issues/5734
7. **[#3015] MCP OAuth 2.1 + DCR：`tools/call` 丢失 Authorization 头** — `initialize` 正常携带 Bearer token，后续 JSON-RPC 请求省略，导致 Streamable HTTP 远端 MCP 鉴权不稳定；4 月起持续。
   https://github.com/github/copilot-cli/issues/3015
8. **[#5544] web_fetch 仍拒绝 Surge Fake-IP 解析出的公网 URL** — 前序 issue #5180 标记完成但问题可复现，影响 macOS 增强模式用户的内置抓取工具。
   https://github.com/github/copilot-cli/issues/5544
9. **[#5590] Gemini 4 Neon 大批量工具调用触发 /chat/completions 空闲超时** — 单个工具调用约 >25–30 KB（如用 `create` 写中大型文件）时报 unexpected EOF，涉及模型路由与网络层。
   https://github.com/github/copilot-cli/issues/5590
10. **[#2107] 为本地 MCP servers 提供稳定的宿主识别环境变量** — 现有 `COPILOT_CLI_BINARY_VERSION` 仅在 SEA 模式可用，MCP server 缺乏可靠方式判断自己运行在 Copilot CLI 下，是生态集成的基础设施诉求。
    https://github.com/github/copilot-cli/issues/2107

> 其余已关闭并值得留意的条目：#4773（重复 MCP 发现返回 “Found 0 tools”）、#5069（`tool_search_tool` 对未注册完成的服务误报无匹配）、#4906（DCR 的 `client_name: "copilot-cli"` 被 Figma 白名单以 403 拒绝）、#5676（支持自定义 MCP OAuth 回调路径）、#5054（自动压缩 300s 超时）、#5243（`exit_plan_mode` 同轮子代理缺少内置工具）、#5790（ACP 按路由后模型 ID 上报 `token_usage`）、#308（`str_replace_editor` 非 ASCII 编码）。
> https://github.com/github/copilot-cli/issues/4773 · https://github.com/github/copilot-cli/issues/5069 · https://github.com/github/copilot-cli/issues/4906 · https://github.com/github/copilot-cli/issues/5676

## 重要 PR 进展

过去 24 小时内**无 PR 更新**（数据源返回 0 条）。

## 功能需求趋势

- **MCP 可观测性与配置健壮性**：禁用提示（#568）、重复发现误报（#4773）、未注册完成的搜索误判（#5069）、启动通知，社区反复要求“状态可见”、不要静默失败。
- **MCP 开放认证（OAuth / DCR）兼容**：回调路径可定制（#5676）、client_name 白名单（#4906）、token 在后续请求中保留（#3015），指向对第三方托管 MCP 正式接入的需求。
- **Sandbox / 权限模型治理**：本日三个版本集中在此，`sandbox.computerUseBypass` 与最严格规则优先，说明社区需要“默认安全 + 显式逃逸”的平衡。
- **Agent Plugins 与 Skills 生态**：`/login`、`.copilot/skills/` 加载与 VS Code 字段兼容（#5774），体现与 VS Code / Agent Plugins 1.1 对齐的诉求。
- **多模型与用量透明**：Gemini 4 Neon 大工具调用超时（#5590）、ACP 轮次上报解析后模型 ID（#5790）。
- **跨平台与文件系统兼容**：Intel Mac（#5782）、NFSv4（#5781）、Windows 进程开销（#5734）、macOS 更新后行为一致性。
- **上下文与 agent 行为一致性**：自动压缩超时（#5054）、工具前文本被吞（#4735）、autopilot 声称内容“在上方”但无输出（#5303）、压缩/子代理工具缺失（#5243）。

## 开发者关注点

- **发布回归风险高**：1.0.128 同时出现插件 skill 加载失败与 Intel Mac 启动失败，升级前需验证插件与平台二进制；1.0.129-x 已加入多处沙箱修复，但尚需确认是否覆盖上述两项。
- **企业认证链路仍是最大阻塞**：Entra 登录窗口无法输入（#5611，17 评论）与 SSO 阻止 Connectors 的说明改进，说明认证是用户到达功能前的第一道门槛。
- **MCP 在“非标准环境”易碎**：NFSv4 家目录、Fake-IP DNS、带白名单的 OAuth 服务端、未注册完成的 server，均是“看起来成功但静默失败”的模式，调试成本高。
- **Windows 性能与权限细节**：tgrep 的进程风暴（#5734）与 AppContainer 内 PowerShell/Git 的 “Access is denied”（已在 1.0.129-1 修复）是 Windows 侧两大高频反馈。
- **输出可读性影响信任**：工具调用前的用户可见文本被折叠为 “Thought for Ns”（#4735）、autopilot 摘要指向不存在的正文（#5303），削弱了用户对 agent 交付物的确认能力。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 — 2026-12-17

## 1. 今日速览

今天 OpenCode 最大的事件是 **v2.6.0 正式放弃 Electron，桌面端与 Web 端迁至 Rust "Rune" 原生运行时**（宣称最高 100× 加速、Windows 上 CPU 40 MB / GPU 90 MB、安装包最多缩小 40%），随后 **v2.6.1** 立刻跟进修复 Web UI（恢复 v2.5.1 的标签页与设置、显示真实版本与渠道、惰性加载 Wasm 分片）。重写带来的副作用成为当日焦点：Linux 桌面端 "Home / 全部会话" 页面消失（#71707）、Windows 端 Projects 浏览视图被移除（#72203）等迁移回归接连被提出并关闭。此外，免费额度问题的主贴 #59387 评论数已达 480，仍是社区最热的长期议题；SQLite 并发损坏与 NFS 上 WAL 共享内存问题也在同日有 PR 响应。

## 2. 版本发布

### v2.6.1
- **Web UI 升级修复**：恢复 `v2.5.1` 的 Web 标签页与设置；显示真实版本号与渠道；惰性加载次级 Wasm 分片。相关 PR：[#72087](https://github.com/anomalyco/opencode/pull/72087)、[#72078](https://github.com/anomalyco/opencode/pull/72078)、[#72045](https://github.com/anomalyco/opencode/pull/72045)。

### v2.6.0
- **告别 Electron：Rune 上的原生桌面端与 Web**。弃用 Electron，改用 Rust + Rune；宣称最高 100× 提速、Windows 任务管理器下最低 40 MB CPU / 90 MB GPU 占用、安装包最多缩小 40%；启动时无 Chromium、流畅动效、自动从 v2.5.1 迁移。
- 生态侧的配合动作：[#72280](https://github.com/anomalyco/opencode/pull/72280) 将 rune pin 升级到 `6c45abd088`（含上游 `anomalyco/rune#9323` 等四个提交）。

## 3. 社区热点 Issues

| Issue | 关注理由 | 社区反应 |
|---|---|---|
| [#59387](https://github.com/anomalyco/opencode/issues/59387) `[zen]` 免费额度问题汇总贴 | 官方指定的免费层问题主入口，涵盖 "Free usage exceeded / 今日免费消息已用完" 等全部报错 | **480 评论 / 👍35**，持续更新至今日，是社区第一热贴 |
| [#55446](https://github.com/anomalyco/opencode/issues/55446) 侧边栏按项目分组（对标 Codex Projects 视图） | 会话侧边栏目前是扁平最近列表，请求改为可折叠的按项目分组 | **37 评论 / 👍37**，长期开放且赞数最高，是功能诉求的"民意标杆" |
| [#71707](https://github.com/anomalyco/opencode/issues/71707) 桌面端 Home 页面消失（CLOSED） | v2.6.0 重写后，Linux 新 dev 构建中 "全部会话/首页" 完全缺失，无法按 server 或项目查看会话列表 | 20 评论 / 👍13，一天内关闭，属迁移回归的主要样本 |
| [#72203](https://github.com/anomalyco/opencode/issues/72203) 恢复被 v2.6.0 Rune 重写移除的 Projects 页面（CLOSED） | 明确点名 Rune 重写删掉了项目浏览视图，Windows 用户提交 | 7 评论 / 👍8，当日创建当日关闭 |
| [#67809](https://github.com/anomalyco/opencode/issues/67809) Stop 后提示词回填编辑器约延迟 1 秒（CLOSED） | 交互延迟类 bug，标签 `status/repro-plausible`，影响 macOS 桌面端日常操作 | 17 评论，已关闭 |
| [#51868](https://github.com/anomalyco/opencode/issues/51868) 简体中文 locale 机器翻译错误（reproduced） | zh 目录存在明显误译（如"壳牌""出口""个贝壳"），且英文基库 1828 条中 93 条无 zh 译文而回退英文 | 10 评论，中文用户体验的长期未决项 |
| [#65790](https://github.com/anomalyco/opencode/issues/65790) 2.4.0 后 Google Cloud 登录被拒、Chrome 导入失败（macOS） | 内置浏览器登录态与 Chrome 凭证导入链路失效，阻断云账单等外部流程 | 10 评论，持续 3 周未关闭 |
| [#56282](https://github.com/anomalyco/opencode/issues/56282) 多 agent 并发 + `$HOME` 位于共享/并行文件系统时 SQLite 损坏与 `SQLITE_BUSY` 锁风暴 | 面向 CI / 共享存储场景的严重数据一致性风险，已由 [#72266](https://github.com/anomalyco/opencode/pull/72266) 部分响应 | 5 评论，属基础设施级问题 |
| [#48991](https://github.com/anomalyco/opencode/issues/48991) 可配置的模型回退（transient 错误与超时） | 生产可用性诉求，已有两次前置提案/PR 历史 | 9 评论 / 👍4 |
| [#72284](https://github.com/anomalyco/opencode/issues/72284) 免费额度重置时间不断变化且始终被拦截 | 与 #59387 同源的新复现：显示的重置时间反复变动，到期后仍不可用 | 当日新建，带 `pending close` + `inference/free-tier` 标签 |

其他当日值得记录的修复类 issue：Linux TUI 流式输出中 markdown 列表项内容为空（[#71675](https://github.com/anomalyco/opencode/issues/71675)，CLOSED）、macOS 上中文全角标点在 2.6.1 出现字体重排回归（[#72243](https://github.com/anomalyco/opencode/issues/72243)，CLOSED）、Intel Mac 缺少 `MTLSharedEvent` 时桌面 dev 构建启动即退出（[#71733](https://github.com/anomalyco/opencode/issues/71733)，CLOSED）、子 agent 权限提示只响铃不显示在父会话（[#70735](https://github.com/anomalyco/opencode/issues/70735)，CLOSED）。

## 4. 重要 PR 进展

| PR | 内容 |
|---|---|
| [#72280](https://github.com/anomalyco/opencode/pull/72280) (CLOSED) | 例行升级 `anomalyco/rune` pin 至 `6c45abd088`，带入上游 `rune#9323` 及三个后续提交，对应 v2.6.x 运行时 |
| [#72279](https://github.com/anomalyco/opencode/pull/72279) | `fix(core)` 监听在后台完成的 shell 命令，修正后台化命令的 tool call 结算（关闭 #72276） |
| [#72278](https://github.com/anomalyco/opencode/pull/72278) | `fix(core)` Code Mode 的 `agent()` 指南改为根据可用 subagent 动态构建，不再硬编码 `general`（关闭 #72252） |
| [#72274](https://github.com/anomalyco/opencode/pull/72274) | 与 #72278 同源的竞争方案：禁用 `general`/`explore` 时指南只列举可用 agent |
| [#72266](https://github.com/anomalyco/opencode/pull/72266) | `fix(core)` 在 Linux NFS / Lustre / GPFS 上避免使用 SQLite WAL（共享内存需求），修 #69897，关联 #56282 |
| [#68061](https://github.com/anomalyco/opencode/pull/68061) | `feat(tui)` 权限提示中对命令做语法高亮（关闭 #54700，另呼应 #55486、#38526） |
| [#65364](https://github.com/anomalyco/opencode/pull/65364) | `fix(core)` `session.interrupt` 此前始终发布 `reason: "user"`，改为透传真实中断原因（关闭 #65279） |
| [#71919](https://github.com/anomalyco/opencode/pull/71919) (CLOSED) | `feat(session)` 服务端持久化 `snoozedUntil`，用户输入时自动取消 snooze，位于 `session_snooz…` 开关后（关联 #64249） |
| [#71920](https://github.com/anomalyco/opencode/pull/71920) (CLOSED) | `feat(desktop)` 在 Rune 桌面端 Inbox 中接入服务端会话 snooze（关联 #64249、#67771） |
| [#72273](https://github.com/anomalyco/opencode/pull/72273) / [#72269](https://github.com/anomalyco/opencode/pull/72269) / [#72265](https://github.com/anomalyco/opencode/pull/72265) | Rune 桌面端 UI 打磨三连：经典侧边栏标题与分区字重对齐、Row actions 下拉样式统一并新增 "None" 选项、hover 行操作改为覆盖草稿标记而非将其左推 |
| [#72272](https://github.com/anomalyco/opencode/pull/72272) / [#66284](https://github.com/anomalyco/opencode/pull/66284) | 生态插件文档收录：新增 `model-lifeguard`（据称官方支持建议列入 Ecosystem 页）与 `OmAgents` |

另有机器人维护动作：[#70812](https://github.com/anomalyco/opencode/pull/70812) 更新 `nix/hashes.json` 的 Nix fixed-output 哈希。

## 5. 功能需求趋势

从今日 50 条更新 issue 中可提炼出几条主线：

1. **侧边栏 / 会话组织方式**：按项目分组（#55446）、按工作目录分组（[#71452](https://github.com/anomalyco/opencode/issues/71452)）、恢复 Projects 浏览页（#72203）、Home/全部会话页回归（#71707）——Rune 重写后导航与分组信息密度成为最集中的产品反馈。
2. **会话生命周期管理**：会话 snooze/Inbox（#71919、#71920）、持久化 `step.before` 会话钩子（[#56744](https://github.com/anomalyco/opencode/issues/56744)，基于已落地的 `experimental.idle` 作简化）、模型花费上限（[#59674](https://github.com/anomalyco/opencode/issues/59674)）。
3. **推理稳定性与成本控制**：可配置的模型回退（#48991）与持久化 spend limit（#59674）共同指向"无人值守长跑"场景。
4. **本地化质量**：zh locale 机器翻译错误与缺失键（#51868）加上 macOS 中文标点字体回归（#72243），中文用户的可读性问题被反复提出。
5. **外部服务与账号链路**：Google Cloud 登录与 Chrome 凭证导入失效（#65790）。
6. **并发与存储基础设施**：多 agent 共享 `$HOME` 下的 SQLite 损坏（#56282）与 WAL 问题。
7. **桌面端可访问性/兼容性**：无 `MTLSharedEvent` 的旧 Intel Mac 启动崩溃（#71733）、Windows 幽灵项目（[#49428](https://github.com/anomalyco/opencode/issues/49428)）。

## 6. 开发者关注点

- **免费层限流是最大情绪出口**：#59387（480 评论）与 #72284 叠加，问题已经从"额度不够"升级为"重置时间显示不可信、到期后仍被拦"，直接影响新用户首次体验。
- **v2.6.0 Rune 重写的迁移代价尚未消化完**：Home 页、Projects 页相继被报缺失并快速关闭，说明团队在重构后可能以 issue 方式逐项回收旧能力；社区对"哪些旧功能还在"仍缺明确清单。
- **失去 Electron 后的兼容性风险**：旧 GPU（无 Metal `MTLSharedEvent`）直接导致启动崩溃，说明 Rune 桌面端对硬件下限的要求需要文档化。
- **共享文件系统 / 多 agent 并发下的 SQLite 仍是结构性问题**：#56282 描述的 DB 损坏与 lock storm，加上 NFS/Lustre/GPFS 的 WAL 问题，对把 opencode 放进 CI 或多进程环境的团队是关键风险点；当前 PR 只修 WAL guard。
- **本地化与渲染细节反复回归**：zh 翻译错误长期未清（1828 键中 93 缺译），2.6.1 又引入中文全角标点字体错配，中文开发者对版本升级需额外目视核查。
- **交互延迟类体验问题受重视**：Stop 后提示词回填延迟约 1 秒（#67809）、后台 shell 命令完成通知缺失（#72279/#72276）、子 agent 权限提示不弹出（#70735）——都是"看起来小但每天都在碰到"的摩擦点。
- **Code Mode 多 agent 配置一致性**：`experimental.codemode_agents` 开启后指南硬编码 `general`/`explore`，导致被禁用的 agent 仍被调用；同日出现两个修复 PR（#72278、#72274）与对应 issue #72252，说明该实验特性使用者已在扩大。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报 · 2026-12-17

> 数据源：github.com/badlogic/pi-mono

## 1. 今日速览

今天无新版本发布，社区活跃度集中在 Windows 使用体验、Bedrock/OpenAI 兼容层和 Provider 注册机制上：Windows 讨论帖 #7547 以 104 条评论遥遥领先，Bedrock 相关 Issue（#5363、#8643）持续获得较高点赞。PR 侧几乎全部由 `cristinaponcela` 在一天内集中提交（16 组 pi-roam / p4 相关 PR），推进 Pi Roam 首次引导流程与 Canvas 实时协作；同时 TUI 滚动位置修复（#13268）在 Issue 当天就落地了 PR。

## 2. 版本发布

过去 24 小时无新 Release。

## 3. 社区热点 Issues

1. **[#7547] [Windows] 你怎么在 Windows 上用 Pi？遇到什么问题？** — 104 评论 / 👍2 / OPEN
   一条“sink-thread”式的汇总讨论帖，作者指出 Windows 用户基数巨大但 Pi 的 Windows 运行路径过于分散，难以决定资源投向（修 bug / 写文档 / 做集成）。是当前社区最大的集中议题。
   https://github.com/earendil-works/pi/issues/7547

2. **[#5363] 为 OpenAI 兼容模型新增 `amazon-bedrock-mantle` provider** — 20 评论 / 👍16 / inprogress
   现有 `amazon-bedrock` 走 Converse API，而 Bedrock Mantle 模型使用 OpenAI 兼容接口。点赞数最高，且已标记 inprogress，是下一步最可能落地的 provider 扩展。
   https://github.com/earendil-works/pi/issues/5363

3. **[#8643] Bedrock：OpenAI 模型拒绝嵌套在 `toolResult.content` 中的图片** — 19 评论 / 👍12 / OPEN
   要求在 Bedrock 上把 tool-result 图片提升为同级 user content block（与 `openai-completions.ts` 的做法一致）。作者称修复与回归测试已在其 fork 就绪，具备快速合入条件。
   https://github.com/earendil-works/pi/issues/8643

4. **[#8810] Extension 注册的 provider：新会话偶发忽略 defaultProvider/defaultModel** — 18 评论 / 👍9 / OPEN
   通过 `pi.registerProvider(name, config)` 注册的 provider 在新建会话时不稳定地回落到其它 provider 的默认模型。对扩展生态影响大，属于隐蔽但难排查的启动路径问题。
   https://github.com/earendil-works/pi/issues/8810

5. **[#7010] 为 OpenAI 兼容 provider 规范化可选对象的 tool schema** — 11 评论 / 👍1 / OPEN
   `@earendil-works/pi-ai` 转发工具 JSON Schema 时不规范化 object 上的 `required`，已知影响已发布的 0.81.1。属于工具调用兼容性的基础质量问题，影响面超出单一供应商。
   https://github.com/earendil-works/pi/issues/7010

6. **[#10737] MCP OAuth：refresh 返回 access_denied 后服务端停在失败态，不再提示重新登录** — 4 评论 / 👍1 / OPEN
   token 过期后点击重连无效，用户只能手动 `pi mcp logout/login`。每天早上的重复劳动，反映出 MCP 认证状态机的重试/降级逻辑缺陷。
   https://github.com/earendil-works/pi/issues/10737

7. **[#13065] 为 GPT-6.3 Astra 支持 Persistent reasoning（已关闭）** — 3 评论
   指出 Pi 1.10.0 已在 `openai` / `openai-codex` 上加入该模型，但未暴露 Persistent 模式；建议从 OpenAI Responses 路由开始以 opt-in 方式提供。
   https://github.com/earendil-works/pi/issues/13065

8. **[#13285] MCP Streamable HTTP 在服务端返回 405 后仍持续重试响应流（已关闭）** — 2 评论
   首次返回 `405 Method Not Allowed` 后，transport 仍发出 1 次 POST + 5 次 GET（约 1/3/7/15/31 秒），使单次 `tools/call` 挂起 31 秒。典型的错误处理放大延迟问题。
   https://github.com/earendil-works/pi/issues/13285

9. **[#13271] `grep` 在非 git 仓库下忽略 `.gitignore`，而 `find` 会遵守（已关闭）** — 2 评论
   两个内置工具描述都写着 "Respects .gitignore"，实际行为不一致，导致同一目录下搜索结果相互矛盾。
   https://github.com/earendil-works/pi/issues/13271

10. **[#13255] 全屏模式下调整终端宽度会丢失滚动位置** — 2 评论 / OPEN
    阅读历史消息时改变终端宽度会使内容不可预测地上下跳动。当日即由 PR #13268 提出修复，是今天反馈→修复闭环最快的条目。
    https://github.com/earendil-works/pi/issues/13255

> 其他值得留意的新条目（均已关闭，多为当日提报当日处置）：#13257 支持用 `PI_CODING_AGENT_AUTH_FILE` 覆盖 auth.json 路径；#13290 TUI 编辑器自动补全在非方向键的编辑/光标跳转后失效并污染提示文本；#13286 RPC `get_available_models` 忽略 `enabledModels`/`--models`；#13278 失败的 AssistantMessage 丢失 provider 状态码与错误码；#13277 将 coding-agent 的 semver 从 7.8.5 升到 7.8.6 以修复 GHSA-rfgr-cjwv-66j6。

## 4. 重要 PR 进展

今日 PR 列表几乎全为 `cristinaponcela` 的 pi-roam / p4 系列，围绕 Pi Roam 首次引导与 Canvas 协作；另有 1 个 TUI 修复。

1. **[#13274] feat(p4): Home 新手引导（已关闭）** — 新 Pi 打开时进入引导式首次运行流程，取代原有 setup-card 启动器；并新增面向 owner 的 "Build your Pi" 巡览（由 Show me around 打开）。是这一批 PR 的核心。
   https://github.com/earendil-works/pi/pull/13274

2. **[#13283] feat(pi-roam): Home 首次运行合并为单屏（已关闭）** — Pi Roam 片头居中播放后，锁屏文案上移进入 hero 位，同屏呈现模型 provider 选择，去掉原先的过渡屏。
   https://github.com/earendil-works/pi/pull/13283

3. **[#13284] feat(pi-roam): Home 的 provider 卡片展开多种登录方式（已关闭）** — 此前点击卡片会直接启动首个登录方式（即使该 provider 也支持 API key）；现在多登录方式的 provider 会展开卡片供选择。
   https://github.com/earendil-works/pi/pull/13284

4. **[#13289] feat(pi-roam): 再次进入的 Home 沿用首次运行布局（已关闭）** — 已连接 provider 后的 Home 布局与首次运行保持一致，Continue→Back 或刷新时共享元素不再位移；移除 things strip。
   https://github.com/earendil-works/pi/pull/13289

5. **[#13288] feat(pi-roam): 首次运行的底部区域、配色与从 slot 连接新 provider（已关闭）** — 作为 #13283 的跟进：Radius 仅以模型 provider 身份（带 logo 的方块）显示，并支持从 slot 连接额外 provider。
   https://github.com/earendil-works/pi/pull/13288

6. **[#13287] fix(pi-roam): Radius 账户显示人名而非用户原始 id（已关闭）** — Radius 的 `GET /v1/context` 只返回 `principal_id`、无 email/name，导致 Settings → Radius 与 Home 一直回退显示用户 id。
   https://github.com/earendil-works/pi/pull/13287

7. **[#13292] fix(pi-roam): 首次运行中禁用返回；provider 标记从卡片飞出（OPEN）** — 已连接状态下 provider 方块不再可点开、取消返回路径；是今日列表中唯一仍处于 OPEN 的 pi-roam PR。
   https://github.com/earendil-works/pi/pull/13292

8. **[#13281] feat(p4): Canvas 中正在输入的文本对所有人实时可见（已关闭）** — 此前他人只能在新文本提交后看到内容，现有文本的编辑需等待每次提交；现改为像绘制笔画一样实时同步。
   https://github.com/earendil-works/pi/pull/13281

9. **[#13279] feat(p4): Canvas board kind v4 移除快照与无用的 Draw 方法（已关闭）** — 清理 kind、store 与 agent 工具中已无人调用的 snapshot 能力，属于协作画布的协议简化。
   https://github.com/earendil-works/pi/pull/13279

10. **[#13268] fix(tui): 终端宽度变化时保持滚动位置（修复 #13255）（已关闭）** — 在 `ScrollView.updateLayout` 中跟踪 `contentWidth` 与子行区间（`ChildLineRange`），当终端宽度变化且处于向上滚动状态时锚定 `scrollTop`。
    https://github.com/earendil-works/pi/pull/13268

> 补充：#13282 为内置 Radius provider 类型接入 RadiusMark logo（此前显示通用 brain 图标）；#13291 修复 #13284 引入的 `p4-checks` 失败（测试中直接向 assert 传入 DOM 元素）；#13272 为 thing 增加按 key 的多份共享文本并在 Canvas 文本项上启用；#13280 让 base 在删除 thing 时一并回收其 keyed texts，修正 #13272 的残留数据问题；#13273 把 Canvas 的 Undo/Redo 移到绘图工具旁，窄分栏下仍可见。

## 5. 功能需求趋势

- **模型与 Provider 覆盖**：`amazon-bedrock-mantle`（OpenAI 兼容接口）是最受支持的扩展请求（👍16）；开发者主动为内置列表提报自有托管服务（#13276 mittwald AI Hosting，OpenAI 兼容、`MITTWALD_API_KEY` 或 `/login`）；Pi 1.10.0 新模型（GPT-6.3 Astra）的推理能力暴露（Persistent reasoning）成为新诉求。
- **OpenAI 兼容层语义统一**：tool schema 的 `required` 规范化（#7010）与 Bedrock 上 tool-result 图片提升（#8643）指向同一个方向——不同 provider 对同一份消息/工具结构的行为需要统一。
- **MCP 稳定性**：OAuth 刷新失败后的重新认证流程（#10737）与 Streamable HTTP 的 405 重试放大（#13285），说明 MCP 连接层的错误处理与延迟表现正成为日常痛点。
- **终端 UI（TUI）质量**：全屏滚动锚定（#13255）、编辑器自动补全状态同步（#13290），都是终端交互细节类反馈，且多为当日提报、当日处理。
- **配置与凭据可管理性**：auth.json 路径可通过环境变量覆盖（#13257）、RPC 模型列表遵守 `enabledModels`/`--models`（#13286），反映多环境部署与自动化调用场景在增加。
- **协作与引导体验（Pi Roam / Canvas / p4）**：从 PR 密度看，团队本期重点在首次运行单屏化、多登录方式选择、Canvas 文本实时同步与协作数据模型收敛，而非 CLI 核心能力。
- **错误可观测性**：#13278 要求失败响应保留 HTTP status 与 provider error code，#12779 指出缺少鉴权时返回"Provider is not configured: radius"这类误导性信息——结构化错误信息的需求在上升。

## 6. 开发者关注点

- **平台支持缺乏聚焦**：Windows 讨论（#7547，104 评论）的核心诉求不是某个 bug，而是希望官方明确"支持的 Windows 运行路径"，以便社区把精力集中到正确的地方。
- **扩展注册的 provider 行为不可预测**：#8810 中 extension 注册的 provider 会让新会话偶发忽略 `defaultProvider`/`defaultModel`，配置与扩展之间的优先级语义不清晰，且问题难以复现。
- **跨工具/跨 provider 的行为一致性**：`grep` 与 `find` 对 `.gitignore` 的处理不一致（#13271）；工具描述与实际行为不符，会直接误导依赖工具的 agent 行为。
- **网络与认证失败的处理体验**：MCP token 过期只能手工 logout/login（#10737）；遇到 405 仍持续退避重试 31 秒（#13285）；缺少 API key 时的报错信息指向错误原因（#12779）。
- **错误信息丢失细节**：请求失败后 `AssistantMessage` 只剩 `errorMessage`，丢失 status/code（#13278），影响排障与上层重试策略。
- **依赖安全与卫生**：当日出现一条依赖升级请求将 semver 7.8.5 → 7.8.6 以规避 GHSA-rfgr-cjwv-66j6（#13277）。
- **小范围但高频的交互损耗**：复制输出时丢失正在输入的 prompt（#11379）、终端 resize 丢失阅读位置（#13255）、自动补全污染提示文本（#13290）——都是终端重度用户的日常摩擦点。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报（2026-12-17）

## 1. 今日速览

今日仓库发布 **v0.30.5** 与 TypeScript SDK **sdk-typescript-v0.1.56**（SDK 打包 CLI 0.30.5）；社区高关注动态方面，Web Shell 的 PR 流程内嵌详情视图（含变更文件、CI 状态与 Merge / Auto-merge / Draft PR）成为近期亮点。Issue 侧热点集中在**主分支 CI 失败报告（bot 自动创建，评论数高达 810）**、Web Shell worktree/锁与 UI 体验，以及 `qwen serve` 的包拆分、性能与托管 Agent 并发锁设计。PR 侧则出现一批同日提交的 **prompt 延迟性能优化** PR（#21155–#21159）与 Web Shell 交互体验改进。

> 说明：数据中 releases 正文内容不完整（仅含 `qwen-release-notes:v1` 占位标记与重复的 "Bundled CLI Version" 段落），因此版本更新细节有限。

---

## 2. 版本发布

- **v0.30.5**（Release v0.30.5）：正文为 `qwen-release-notes:v1` 结构化占位标记，未提供具体变更条目。链接：https://github.com/QwenLM/qwen-code/releases
  - 同日亮点中提到：**Web Shell 现可在应用内详情视图查看变更文件与 CI 状态，并支持 Merge、Auto-merge 与 Draft PR**（[#20625](https://github.com/QwenLM/qwen-code/pull/20625)、[#20790](https://github.com/QwenLM/qwen-code/pull/20790)）。
- **sdk-typescript-v0.1.56**：SDK TypeScript 发布，声明打包 CLI 版本为 **0.30.5**（"CLI built from source (same branch/ref as SDK)"）；正文另重复出现历史段落中的 0.30.3 等 Bundled CLI Version 信息。

---

## 3. 社区热点 Issues（10 个）

1. **[#2596] Qwen CLI keeps adding `</think>` at the end**（OPEN，P2，bug，评论 11，👍1）— 输出末尾残留 `</think>` 的长期 badcase，自 2026-03-22 起持续跟踪，正文包含对 commit `1aba19c8` 的复现验证与"原路径无关闭证据"的说明。社区长期未清的输出质量问题值得回归测试关注。https://github.com/QwenLM/qwen-code/issues/2596
2. **[#21129] proposal(managed-agent): 将 ma_session / ma_tenant_guard 改为自增主键同时保持锁隔离**（OPEN，性能，创建于今天，评论 5）— 面向要求所有表使用数值主键的部署场景，在不改变既有语义前提下把已有的 `BIGINT UNSIGNED AUTO_INCREMENT id` 提升为主键。托管 Agent Server 部署兼容性是新的设计焦点。https://github.com/QwenLM/qwen-code/issues/21129
3. **[#20962] proposal(managed-agent): 对 per-Turn Session 锁做负载测试并收窄剩余 root/tenant 锁**（OPEN，性能，评论 12）— 提出"测量优先"的高并发锁方案，要求多 Session 负载测试以暴露行锁等待与连接池瓶颈。与 #21129 同属托管 Agent 并发性能主线，讨论度最高。https://github.com/QwenLM/qwen-code/issues/20962
4. **[#21067] tool_search / tool_call 将被关闭的工具报告为 not found**（OPEN，P2，tools，非交互模式，评论 4，创建于今天）— 无头运行（`qwen -p`）在默认/plan/auto 模式下会关闭 `edit`、`write_file`、`run_shell_command`、`monitor`，但模型只能看到 "not found" 而不知原因。影响自动化与脚本化使用的可解释性。https://github.com/QwenLM/qwen-code/issues/21067
5. **[#21135] Web Shell compact 模式在历史从回合中间开始时隐藏 artifact 卡片**（OPEN，P2，UI，创建于今天，评论 3）— 重开长对话后需向上滚动加载才能看到内联 artifact 卡片，属会话恢复体验缺陷。https://github.com/QwenLM/qwen-code/issues/21135
6. **[#19476] tracking(serve): 将 `qwen serve` 迁移为独立包（行为不变）**（OPEN，P1，in-progress，评论 7）— `qwen serve` 目前位于 `packages/cli/src/serve`，导入触达该包另外 197 个模块；拆分是 1.x 阶段的架构重构主线。https://github.com/QwenLM/qwen-code/issues/19476
7. **[#11361] AskUserQuestion 在 ACP / Zed 中显示为 Raw Input**（OPEN，P2，集成/zed，评论 7）— Zed IDE 中本应以多选题界面呈现的提问变成了 "Raw Input"，是 IDE 集成体验的直接痛点。https://github.com/QwenLM/qwen-code/issues/11361
8. **[#20807] 后台任务通知 XML 泄漏到助手的流式文本中**（OPEN，P3，core，评论 5）— 后台 shell 完成通知以原始 XML 形式出现在普通文本之后，属流式渲染污染问题。https://github.com/QwenLM/qwen-code/issues/20807
9. **[#13538] side-query 截断与成功无法区分：generateText 丢弃 finishReason**（OPEN，P2，token 管理，need-discussion，评论 3）— 可能导致 web-fetch 存储被截断的页面摘要，属静默数据质量风险，源自 PR #13244 评审意见。https://github.com/QwenLM/qwen-code/issues/13538
10. **[#17237] Web Shell worktree Codex 对齐：保留/快照（P6）与可配置根目录（P7）**（OPEN，P3，need-discussion，评论 6）— 承接 PR #17228 交付的 P1–P5 阶段（默认开启的托管 worktree 与设置开关），后续阶段仍待讨论。https://github.com/QwenLM/qwen-code/issues/17237

**另需注意（CI 噪音）**：#14724（OPEN，评论 810，创建 2026-10-19）与 #20732（OPEN，评论 55）为 bot 提交的 "Main CI failed" 报告，均标注 provisional 说明；#20106、#20334、#20783 已关闭。CI 失败报告占据了 Issue 评论榜前列，对真实讨论形成较大噪音。https://github.com/QwenLM/qwen-code/issues/14724

**已关闭的值得留意项**：#19272（sandbox 启动失败仍以 0 退出，脚本/CI 误判成功）、#19401（posted-comment-attribution 扫描消除 3.2s / +903MB RSS 尖峰）、#20676（将最终模型输出与 assistant 消息合并为单次 journal 事务）、#21085（58,305 行 / 约 1,378 用例的 `server.test.ts` 拆分跟踪）。

---

## 4. 重要 PR 进展（10 个）

1. **[#21103] feat(web-shell): 声明式 overlay 栈与 Escape 层级注册表**（wenshao，OPEN）— 附桌面 1280×720 与移动 390×844 的前后对比证据，Web Shell 弹层/Esc 键行为统一化的基础建设。https://github.com/QwenLM/qwen-code/pull/21103
2. **[#21156] perf(core,cli): FileHistory stat 快路径、受限快照并发与并行 Session makeSnapshot**（wenshao）— 属 prompt 延迟优化系列（Slice 2），附前后对比图。https://github.com/QwenLM/qwen-code/pull/21156
3. **[#21158] perf(acp): 移除热路径上的同步 git spawn、重复 stringify 与冗余 setTools**（wenshao）— ACP 回合热路径同步开销优化（Slice 4）。https://github.com/QwenLM/qwen-code/pull/21158
4. **[#21155] perf(core): 共享受限 auto-memory 扫描缓存、让出事件循环、零命中早释放**（wenshao）— 针对跨 Session prompt 延迟（Slice 1）。https://github.com/QwenLM/qwen-code/pull/21155
5. **[#21157] perf(serve): 将 prompt 202 与输入历史磁盘写入解耦，并缓存尾部 uuid**（wenshao）— 服务端 `POST /session/:id/prompt` 响应延迟优化（Slice 3）。https://github.com/QwenLM/qwen-code/pull/21157
6. **[#21159] perf(core): 每轮记忆化 usage sidecar 探针并覆盖 hydration replay 守卫**（wenshao）— 遥测侧车探针去重。https://github.com/QwenLM/qwen-code/pull/21159
7. **[#21160] refactor(managed-agent): 创建前先锁定 tenant guard 与 Session root**（doudouOUC）— 以锁定读获取已有行、仅在缺失时插入，upsert 不再在调用方事务内执行；与 #20962/#21129 的并发锁议题呼应。https://github.com/QwenLM/qwen-code/pull/21160
8. **[#21145] fix(cli): 在环境 HOME 存在 git 元数据时隔离托管本地数据**（wenshao）— 修复 `$HOME` 或 `~/.qwen` 含 Git 元数据时 `qwen serve --managed --open` 开箱即失败的问题（含真实 A/B 探针）。https://github.com/QwenLM/qwen-code/pull/21145
9. **[#21001] feat(serve): 远程 OAuth 支持代理环境变量，并允许无 token 的纯 OAuth 启动**（wenshao）— 企业代理与纯 OAuth 引导场景的可用性修复。https://github.com/QwenLM/qwen-code/pull/21001
10. **[#20720] feat(web-shell): 用本地别名与被动健康度区分模型通道**（wenshao，scope/model-switching）— 模型选择器显示通道指纹、可编辑本地别名与近期观测；三次尝试后展示成功率与平均首 token 时间。https://github.com/QwenLM/qwen-code/pull/20720

**其他同日 PR**：#21143（fix(acp): 通知展示失败时保留后台结果）、#21150（将 ACP 流合并测试迁移到共享事件循环）、#20956（Web Shell 用发送者标记区分父 Session 消息）、#21100（消除新建空 Session 的 GET 风暴并合并目录同步）。

---

## 5. 功能需求趋势

- **托管 Agent / 多租户并发与锁策略**（#20962、#21129、#20676、#21160）：测量优先的锁收窄、自增主键迁移、单事务持久化——今日讨论密度最高的方向。
- **`qwen serve` 架构重构与性能**（#19476、#19401、#21085）：包拆分、转录扫描内存/延迟、超大测试文件拆分，均标注 1.x / daemon 范围。
- **Web Shell 交互与 worktree 能力**（#17237、#21135、#20720、#20956 及 PR #21103/#21100）：UI 细节回归、模型通道可观测性、Codex worktree 对齐的后续阶段。
- **IDE / ACP 集成**（#11361、#4227）：Zed 中提问界面退化；请求将 `@agentclientprotocol/sdk` 从 0.14.1 升级到 0.21.x 以解锁 `resumeSession` / `closeSession` / `unstable_forkSession`。
- **自动化/无头模式的可解释性**（#21067、#19272）：工具关闭原因不可见、失败却返回退出码 0。
- **输出与流式正确性**（#2596、#20807、#13538）：`</think>` 残留、通知 XML 泄漏、截断与成功不可区分。

---

## 6. 开发者关注点

- **CI 失败报告噪音**：#14724 累计 810 条评论、#20732 55 条，均为 bot 自动报告的 "Main CI failed"，且多数标注 provisional（后继 push 通过即可关闭）。真实技术讨论被挤到评论榜后段，建议关注是否收敛。
- **退出码与错误语义**：sandbox 启动失败仍 exit 0（#19272）会让 CI/脚本误判成功，是自动化用户的高频抱怨类型。
- **助手输出被内部数据污染**：`</think>` 标签残留（#2596，跨数月未闭环）与后台通知 XML 泄漏（#20807）同属"内部协议泄漏到用户可见文本"。
- **静默截断**：#13538 指出 `generateText` 丢弃 `finishReason`，使截断与成功无法区分，影响 web-fetch 等工具结果可信度。
- **托管模式开箱可用性**：#21145 反映 `qwen serve --managed --open` 在 `$HOME` 含 Git 元数据时直接失败，说明环境假设仍需加固。
- **IDE 体验细节**：Zed 中 AskUserQuestion 退化为 Raw Input（#11361），ACP SDK 版本落后于上游（#4227）。

---

> 数据口径：基于 github.com/QwenLM/qwen-code 在过去 24 小时内更新的 releases、50 条 Issue 与 50 条 PR（各取评论数前列展示）；Issue/PR 编号与标题均来自所提供材料，未提供的数据未作补充。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报 · 2026-12-17

> 数据源：github.com/Hmbown/DeepSeek-TUI（快照时段：过去 24 小时内有更新的 Issues 17 条、PR 13 条；无新 Release）

## 1. 今日速览

今日无新版本发布，社区活动集中在两件事：一是**安全巡检链路连续不可读**——`GITHUB_CODEWHALE_SECURITY_PAT` 未配置导致 nightly security sweep 自 11 月起持续因 HTTP 403 无法读取 CodeQL / Dependabot 告警，今天又新增一条未解决的 OPEN 记录；二是**供应商描述符（provider descriptor）与 Web 搜索后端的社区贡献持续涌入**（Inference.net、airub、Nodecode、Cysuo、GenMagic、SpecStream 等）。此外，一个 Windows 下 `git status` 探针并发导致的性能缺陷（#7809）已由 PR #7814 修复并关闭。

## 2. 版本发布

今日无新 Release。值得留意的是两条已关闭 issue 中的 release routing 规划：**v0.11**（工具投影架构统一）与 **v0.10.4**（usage replay 与 journal 归档边界），均为 planned、undated。

## 3. 社区热点 Issues（10 条）

1. **#5633 [CLOSED] [enhancement, area:tools, area:providers, simplification] 请求分发前统一按路由的工具投影设计**
   设计类议题，目标是通往 v0.11 的共享类型化工具投影迁移，并完成 request/deferred/preview 三类消费者的全面接入。属于架构收口，影响后续所有 provider/tool 交互路径。
   https://github.com/Hmbown/DeepSeek-TUI/issues/5633

2. **#6842 [CLOSED] [bug, reliability, performance] 限定 usage replay 标识符与保留期 journal 归档**
   面向 v0.10.4 的计费/恢复一致性后续工作：补齐 replay-index 边界与 live-session 归档保留策略。摘要说明该项并非简单收尾，而是成套的计费与恢复改造。
   https://github.com/Hmbown/DeepSeek-TUI/issues/6842

3. **#7816 [OPEN] security sweep 2026-12-17（今日新增，唯一 OPEN）**
   今日零点安全巡检仍未解决：CodeQL open alerts 分类为 “Unreadable (HTTP 403) / Unresolved”，`GITHUB_CODEWHALE_SECURITY_PAT` 未设置，默认 `gh` 凭据返回资源不可访问。这是今日唯一处于开放状态的 issue。
   https://github.com/Hmbown/DeepSeek-TUI/issues/7816

4. **#7807 [CLOSED] security sweep 2026-12-15**
   明确标注 **Blocked**，强调“不可读不等于零告警”，并列出被阻塞的告警面清单。是对“绿色巡检”误判风险的显式澄清。
   https://github.com/Hmbown/DeepSeek-TUI/issues/7807

5. **#7798 [CLOSED] security sweep 2026-12-14**
   同一根因：`GITHUB_CODEWHALE_SECURITY_PAT` 未配置，默认凭据无法读取任一告警源，open alerts 数量 **unknown，而非零**。
   https://github.com/Hmbown/DeepSeek-TUI/issues/7798

6. **#7787 [CLOSED] security sweep 2026-12-12 / #7759（12-10） / #7737（12-07）**
   连续多日的同构记录，其中 #7737 额外注明“未开 PR，因为不需要依赖变更”。这一组可视为**同一阻断项的连续追踪链**，建议合并观察。
   https://github.com/Hmbown/DeepSeek-TUI/issues/7787 · https://github.com/Hmbown/DeepSeek-TUI/issues/7759 · https://github.com/Hmbown/DeepSeek-TUI/issues/7737

7. **#7722（12-06）/ #7690（12-05）/ #7679（12-04）/ #7667（12-03）**
   12 月初的 security sweep 连续记录，均带 `area:install, area:state, accessibility` 标签，反复出现 HTTP 403 与“数量未知”表述，#7651 直接引用 #7626、#7581 为同一 blocker。
   https://github.com/Hmbown/DeepSeek-TUI/issues/7722 · https://github.com/Hmbown/DeepSeek-TUI/issues/7667 · https://github.com/Hmbown/DeepSeek-TUI/issues/7651

8. **#7626（12-01）/ #7581（11-30）/ #7497（11-23）**
   阻断最早的一组记录：#7497 首次指出默认集成令牌缺少 code-scanning 与 Dependabot 读取权限，并附了 Alert / Classification / Action / Evidence 表格。
   https://github.com/Hmbown/DeepSeek-TUI/issues/7497 · https://github.com/Hmbown/DeepSeek-TUI/issues/7581 · https://github.com/Hmbown/DeepSeek-TUI/issues/7626

9. **#7505 [CLOSED] health digest 2026-11-23**
   机器人生成的健康摘要，覆盖 TUI、sandbox、tools、MCP、install、core、state、mobile 及 Windows/macOS/Linux/FreeBSD 与无障碍标签。提出两条可执行事项：**先审 7 个贡献者 CI 审批（从已开 9 天的 #7340 入手）**，以及**把反复出现的 CI 失败与偶发 flake 分开分诊**。
   https://github.com/Hmbown/DeepSeek-TUI/issues/7505

10. **#7651 [CLOSED] security sweep 2026-12-02**
    本条明确写出“与 #7626、#7581 同一个 blocker”，是判断该问题已连续三周未修复的关键交叉引用点。
    https://github.com/Hmbown/DeepSeek-TUI/issues/7651

> 社区反应说明：本期 ISSUE 的 👍 计数全部为 0，评论数集中在 1–4 条，说明**反馈量主要来自自动化机器人与维护者闭环，而非用户投票**；热度判断应以“连续天数 × 阻断级别”为准，而非反应数。

## 4. 重要 PR 进展（10 条）

1. **#7814 [CLOSED] fix(engine): 让 git status 探针保持单飞（对应 #7809）**
   修复 Windows 下 TUI 会话开启时出现 300+ 并发 `git.exe` 子进程、CPU 占用 1000%+ 的问题：`crates/engine/src/git_status.rs` 中 2 秒的 chrome tick 会把 `git status` 探针层层堆叠。**今日最具实战价值的合并。**
   https://github.com/Hmbown/DeepSeek-TUI/pull/7814

2. **#7743 [OPEN] feat(providers): 新增 Inference.net 内置描述符**
   将 `inference-net`（https://api.inference.net/v1）作为内置 OpenAI 兼容 provider descriptor 加入 `crates/config/assets/provider_*`。
   https://github.com/Hmbown/DeepSeek-TUI/pull/7743

3. **#7771 [OPEN] docs(providers): 将 airub 列为命名的 OpenAI 兼容路由**
   在 `docs/PROVIDERS.md` 的 “Custom DeepSeek-Compatible Endpoints” 末尾新增 airub 小节，并同步 `docs/zh_hans/PROVIDERS.md` 简体中文内容。
   https://github.com/Hmbown/DeepSeek-TUI/pull/7771

4. **#7676 [OPEN] feat(web): 将 SpecStream 加入为 Web 搜索后端**
   以 opt-in `[search]` 后端形式接入，作者声明存在厂商利益关系（vendoring interest），实现路径逐文件对齐 SearchApi 后端。
   https://github.com/Hmbown/DeepSeek-TUI/pull/7676

5. **#7687 [OPEN] feat(providers): 新增 GenMagic OpenAI 兼容 provider**
   沿用 #7525 的描述符、default coverage、golden test、文档四件套模式，加入 `genmagic`。
   https://github.com/Hmbown/DeepSeek-TUI/pull/7687

6. **#7760 [CLOSED] feat(providers): 新增 Nodecode 描述符行**
   加入 `nodecode`（别名 `nodecode-ai`、`nodecode_ai`、`nodecode-cyber`），端点 https://api.nodecode.ai/v1，环境变量 `NODECODE_API_KEY`，默认模型 `nodecode-cyber-v1`。
   https://github.com/Hmbown/DeepSeek-TUI/pull/7760

7. **#7761 [CLOSED] feat(providers): 新增 Cysuo 内置 provider**
   Cysuo（词元所）由百度智能云运营的模型市场，广州端点通过统一 OpenAI 兼容 API 提供多家供应商文本模型。
   https://github.com/Hmbown/DeepSeek-TUI/pull/7761

8. **#7684 [OPEN] [dependencies, rust] 升级 windows 依赖组**
   在根目录同批更新 `windows-sys` 0.61.2 → 0.101.0 与 `windows`（路径级大跨度升级，建议重点回归审查）。
   https://github.com/Hmbown/DeepSeek-TUI/pull/7684

9. **#7685 [CLOSED] chore(deps): jsonwebtoken 11.1.0 → 12.0.0**
   主版本跃迁，跨不兼容边界，需确认调用点兼容性。
   https://github.com/Hmbown/DeepSeek-TUI/pull/7685

10. **#7568 / #7572 / #7646 / #7647 [CLOSED] 依赖与构建基建批次**
    分别推进 gix 0.90.0→0.91.0、qrcode 0.14.1→0.15.0，以及 Nix 侧 fenix（`cf57f89`→`609e134`）与 nixpkgs（`31ecbac`→`78cc855`）的锁文件更新。
    https://github.com/Hmbown/DeepSeek-TUI/pull/7568 · https://github.com/Hmbown/DeepSeek-TUI/pull/7646 · https://github.com/Hmbown/DeepSeek-TUI/pull/7647

## 5. 功能需求趋势

- **OpenAI 兼容 provider 生态扩张是绝对主线**：今日 6 条 provider/搜索相关 PR（Inference.net、airub、Nodecode、Cysuo、GenMagic、SpecStream）均为“新增一个 OpenAI 兼容端点/后端”，且多数标注 `area:localization, lang:zh`，即**同步提供简体中文文档**已成为默认交付标准。
- **工具与 provider 层的统一抽象**：#5633 指向“按路由的工具投影”在请求分发前完成，说明社区已从“多 provider 铺量”进入“收敛抽象”阶段。
- **可恢复性与资源上界治理**：#6842 的 replay-index 边界 + 归档保留期，与 #7814 的探针单飞同属“长会话资源失控”范畴，是本次唯一被实际修复的性能方向。
- **MCP / sandbox / 跨平台（含 FreeBSD、mobile、无障碍）**：仅出现在 #7505 的标签集合中，本期无对应功能提案，属被监控但未被推动的方向。
- **自动化巡检的可信度**：security sweep 连续 20+ 条同构记录，实际形成了“告警可读性”这一事实上的可靠性需求。

## 6. 开发者关注点

- **安全巡检长期不可读，已构成盲区**：`GITHUB_CODEWHALE_SECURITY_PAT` 自 11-23 起持续未配置，默认集成令牌对 code-scanning 与 Dependabot 端点均返回 HTTP 403。所有 sweep 报告只能输出 **unknown**，各条记录反复强调“未知不等于零告警”——这是当前最需要人工介入的一处。
- **长会话资源泄漏类缺陷值得警惕**：#7809 描述 Windows 上出现 300+ 并发 `git.exe`、CPU 1000%+，根因是 2 秒定时探针无去重堆叠；说明 UI 定时刷新与外部进程调用之间缺少单飞约束。
- **贡献者 CI 审批与分诊工作流存在积压**：#7505 点名 7 个待审贡献者 CI、其中 #7340 已开放 9 天，并要求把“反复失败”与“偶发 flake”分开处理。
- **中文贡献者是当前 PR 主力人群**：多条 PR 由中文用户提交且携带 `lang:zh` 标签，双语文档同步是评审预期，但也意味着简单描述符类 PR 数量多、评审负担集中。
- **厂商自提交需要利益披露**：#7676 作者主动声明厂商利益，这一做法为后续同类 provider 接入提供了可参照的合规范式。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*