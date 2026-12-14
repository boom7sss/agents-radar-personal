# AI CLI 工具社区动态日报 2026-12-14

> 生成时间: 2026-12-14 14:06 UTC | 覆盖工具: 9 个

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

# AI CLI 工具生态横向对比分析报告 · 2026-12-14

## 1. 生态全景

当前 AI CLI 工具生态整体处于**“能力已铺开、正确性未收敛”**的阶段：各工具都已建成子代理、MCP、钩子、插件、技能等扩展体系，但今日社区反馈集中暴露这些机制在旁路执行路径上失效的问题。**规则/配置在非主路径上被静默忽略**成为跨工具的共性缺陷（Claude Code 的嵌套 `CLAUDE.md`、Gemini CLI 的 `settings.json` 覆盖、DeepSeek TUI 的子会话工具开关、Copilot CLI 的 `-p`/ACP 禁用项）。第二热点是**配额与成本透明度**，Codex、OpenCode、Pi 三家社区均在讨论容量报错、额度重置与缓存命中率。第三是**远程控制与多端一致性**，Codex iOS Remote、Copilot CLI 的 relay/AHP 链路、Qwen Code 的托管会话恢复都仍是高故障区。**PR 侧今日出现明显分化**：Claude Code 与 Copilot CLI 零 PR 更新，Gemini CLI、OpenCode、Pi、DeepSeek TUI 修复节奏密集，说明部分项目已进入“集中修 bug”的迭代阶段，另一些则处于沉寂期。

## 2. 各工具活跃度对比

| 工具 | Release | Issues 更新 | PR 更新 | 今日热度特征 |
|---|---|---|---|---|
| Claude Code | 无 | 50 条（20 条精选） | **0 条** | 单议题评论最高 219；规则失效集群 6+ 条同源；PR 完全静默 |
| OpenAI Codex | 无 | 多条（Top 10） | **20+ 条（bot 批量）** | 配额/容量问题为主；Windows 桌面端回归密集 |
| Gemini CLI | **v0.75.0-nightly** | 50 条更新，高评论 20 条 | 35 条更新 | 4 个 ACP 会话修复 PR 当日成组；17/20 Issue 带 `area/agent` |
| GitHub Copilot CLI | **v1.0.126-4** | 21 条活跃 | **0 条** | Browser Use 升级；远程控制/MCP OAuth 为热点 |
| Kimi Code CLI | 无 | 无 | 无 | **过去 24 小时完全无活动** |
| OpenCode | 无 | 多条（Top 10） | 10+ 条（含桌面端重构线） | 免费层议题单条 461 评论，全仓库最高 |
| Pi | 无 | 50 条更新（Top 20） | 30 条更新（Top 15） | `openai-codex` 卡死 88 评论/35👍；p4 HTML pages 5 期收尾 |
| Qwen Code | **v0.30.0** + SDK v0.1.52 + desktop | 多条 | 10+ 条 | Web Shell 迭代最密集；CI 失败工单占用大量讨论（单条 730 评论） |
| DeepSeek TUI | 无 | 12 条 | 16 条 | 策略一致性缺陷族（#7770/7795/7799/7801）；Google AI Ultra 四议题集中关闭 |
| (*Claude Code/Codex 数据为精选口径，其余为统计口径；👍/评论多为 0 的项目已注明社区信号弱*) |

## 3. 共同关注的功能方向

**方向一：策略与配置在全部执行路径上生效（跨工具最强共识）**
- **Claude Code**：Auto Mode 下 Bash 路径不触发规则注入，#90450/#87971/#88565/#91956/#93403/#96361 构成跨平台集群，核心诉求是“所有文件访问路径（含 Bash/Grep）都应触发规则与 skills 加载”。
- **Gemini CLI**：#30809 指出 stdio MCP 未被工具沙箱覆盖、`extensions.disabled` 被忽略、用户级 disable 对 `$HOME` 外项目失效；#22267 Browser Agent 忽略 `settings.json`。
- **Copilot CLI**：#5756 仓库文件可绕过用户级 `read(...)` 拒绝规则，仓库级 `disableAllHooks`/`deniedUrls`/`disabledSkills` 在 `-p` 与 ACP 模式被忽略。
- **DeepSeek TUI**：#7795 禁用的工具与阻塞钩子未覆盖子代理/shell 特性开关/ACP；#7801 ACP 回合不执行 `tool_call_before`。

**方向二：会话连续性与可恢复状态**
- **Claude Code**：#11455 Session Handoff（61 评论）、#112914 会话历史以字面 cwd 为键导致移动/重命名失效。
- **Qwen Code**：#20068 基于检查点的 Hosted Session 冷恢复、#20421 孤儿重启恢复行可持久忽略。
- **Pi**：#11692 OAuth refresh token 丢失（已关闭）、#13130 `/clone`/`/fork` cache affinity。
- **Copilot CLI**：#5758 多进程共享 catalog 导致第二个进程无法启动 host（AHP 会话发布并发）。

**方向三：配额、成本与用量可见性**
- **OpenAI Codex**：#67455/#65860 低用量 Pro 账号仍命中 “at capacity”，#57656 侧边栏限额指示消失（👍21），#67784 每周额度数小时耗尽。
- **OpenCode**：#59387 免费层主议题（461 评论）、#70966 重置时间因 `Retry-After` 抖动而后移。
- **Pi**：#12965 `google-ai-ultra` prompt cache 命中率仅约 46%（P0）。
- **Claude Code**：#115705 单项目累计约 8320 万 token。

**方向四：自动化审批与人工兜底**
- **OpenAI Codex**：#21975 自动审核 deny/abort 时应允许回退人工（👍16）；PR #67916 收紧 Guardian v3 判定语义。
- **Claude Code**：#116333 子代理在 Auto 权限模式启动 `/` 目录 HTTP 服务（安全类）。
- **Copilot CLI**：#5750 managedSettings 刷新与子代理会话竞态导致 `policy_failed` 永久为真。

**方向五：模型/工具意图尊重与容量治理**
- **Gemini CLI**：#30788 显式 `--model` 被静默改写（已修）、#24246 工具数超限触发 400。
- **Pi**：#13057 内置 copilot 目录缺 `gpt-6.3-astra`、#13116 残留 thinking 块把 `max_output_tokens` 压到 16。
- **Copilot CLI**：#5354 ACP 只报 “Auto” 不暴露 Fusion 分层配置（👍16）。

**方向六：ACP / IDE 集成成熟度**
- **Gemini CLI**：当日 4 个 PR 成组修复 `session/new`→`session/load`、模式持久化、stdio EOF 释放。
- **Copilot CLI**：#5354、#5756 指向 headless/ACP 与交互式体验不对等。
- **Qwen Code**：#19386 ACP v1 与 Daemon `/acp` 对齐已关闭。
- **Gemini CLI**：#30688 VS Code Marketplace 停在 0.20.0 而仓库已 0.72.1。

## 4. 差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 技术路线特征 |
|---|---|---|---|
| **Claude Code** | 规则系统（`CLAUDE.md`/路径作用域/skills）与 Auto 权限模式 | 已有成熟工程规范、依赖声明式规则的团队 | 声明式规则注入为核心；当前痛点是 Bash 优先策略与该机制冲突，PR 静默、修复不可追踪 |
| **OpenAI Codex** | 多端一致（iOS Remote/桌面/CLI）+ 订阅配额治理 | 付费订阅用户、企业 Work 账号 | 大量 bot 批量小修复；工程化程度高但升级回归比例偏高 |
| **Gemini CLI** | ACP 协议正确性 + 子代理调度语义 | IDE 集成用户（VS Code companion）、Linux/WSL 桌面用户 | 明确按 `P1/P2` 优先级管理，当日推进 ACP 状态正确性；推动“零依赖 OS 沙箱 + 意图路由”（#19873） |
| **Copilot CLI** | 企业策略下发 + 远程控制/AHP + Browser Use | 企业环境（GHES/EMU、受管网络） | 发版节奏稳定（v1.0.126-4），Browser Use 升级为主；与 VS Code/ACP 生态绑定深 |
| **Kimi Code CLI** | — | — | 本期无任何活动，需持续观察 |
| **OpenCode** | 免费层体验 + 桌面端 UI 重构 + 插件 SDK 契约 | 免费/低成本用户、插件作者 | bot + contributor 双通道并行修同一问题（#70977/#70967）；Nix 打包长期落后（#70251） |
| **Pi** | 模型运行时/缓存效率 + p4（Radius）平台化 | 自建 provider、macOS 宿主切换器场景 | 唯一密集推进平台化产品线（HTML pages 5 切片、restore/vault）；SDK 与宿主集成诉求最强 |
| **Qwen Code** | Web Shell + Managed Agent + CI 工程化 | 中文用户、Daemon 服务化部署 | 篇幅集中在性能提案（检查点冷恢复、SQL 开销、模型流 CPU）并配实装 PR，最偏系统工程路线 |
| **DeepSeek TUI** | 策略一致性 + 多语言 provider + Windows 质量门禁 | 中文用户、Windows 环境 | 唯一公开“AI 撰写文档经 AI 交叉核对”的声明；provider 层按厂商契约差异化处理（#7786） |

## 5. 社区热度与成熟度

**社区活跃度（按讨论热度与信号质量）**
- **最高**：Claude Code（单议题 219 评论，6+ 同源集群）、OpenCode（单议题 461 评论，全仓最高）、Qwen Code（单议题 730 评论，但为 CI 工单噪音）。
- **高但分散**：OpenAI Codex（👍最高 21，多议题并行）、Gemini CLI（👍最高 8，但 P1/P2 标签体系清晰）、Pi（88 评论/35👍，信号最集中）。
- **中等**：Copilot CLI（👍最高 16，评论 3–7）、DeepSeek TUI（全部 👍 为 0，评论 0–3，**社区共识信号最弱，需依赖内容本身判断**）。
- **无信号**：Kimi Code CLI。

**成熟度分层**
- **快速迭代/修复密集期**：Gemini CLI（ACP 系列当日成组修复）、Pi（p4 功能 5 期推进 + 多个 bug 当日关闭）、OpenCode（桌面端重构线上线）、Qwen Code（有明确版本号与 SDK/desktop 同步发布）。
- **稳定性投入期**：OpenAI Codex（bot 批量小修，无架构改动）、Copilot CLI（发版稳定，PR 静默）。
- **修复不可追踪**：Claude Code（规则失效集群全部 OPEN，**无任何公开 PR 可跟进**，且 #96361 指出历史同类 issue 被 stale bot 以 inactive 关闭但未修复，属流程放大技术问题）。
- **预警信号**：DeepSeek TUI 的 #7798 明确“安全扫描因凭据未配置，开放告警数量是未知而非零”。

## 6. 值得关注的趋势信号

**信号一：静默失败是当前最伤信任的失败模式（横向出现于全部 8 个活跃工具）**
Claude Code 规则不报错也不加载、Gemini CLI `session/load` 丢弃配置且 `approvalMode` 降级后回退 `yolo`、Pi 卡在 `Working...` 无错误、OpenCode `serve --service` 死锁不崩不退、DeepSeek TUI 报错建议了刚被拒绝的工具、Pi `edit` 模糊匹配静默插入文件开头。
→ **对开发者**：评估工具时应优先验证“失败是否可见”，而非仅测成功率；为关键路径（权限、规则、审批）建立独立于工具的校验。

**信号二：配额/成本透明度正在从“体验问题”升级为“信任与计费问题”**
Codex 低用量账号仍命中容量报错、OpenCode `Retry-After` 抖动掩盖真实重置点、Pi 缓存命中率 46%（P0）、OpenCode #70857 指出 `go.training: true` 与实际标注矛盾。
→ **对开发者**：将 token 累积与配额上限纳入选型成本模型；单一工具绑定风险上升，建议保留模型/供应商可切换性。

**信号三：扩展体系（MCP/插件/子代理）的沙箱与策略覆盖是合规硬门槛**
Gemini CLI stdio MCP 在工具沙箱之外(#30809)、Copilot CLI 仓库内容可反向覆盖用户级拒绝规则(#5756)、DeepSeek TUI 禁用设置对子代理无效(#7795)。
→ **对开发者**：若用于受管/合规环境，需先明确“哪些工具在沙箱内、哪些在沙箱外”，不能仅依赖工具自身的 disable 开关。

**信号四：ACP 协议正在成为 IDE 集成的事实标准，但仍处“状态正确性”阶段**
Gemini CLI 当日 4 个 PR 全围绕会话加载/模式持久化/连接释放；Copilot CLI 反馈 ACP 体验降级；Qwen Code 已做 ACP v1 与 Daemon 对齐。
→ **对开发者**：若在自建 ACP 客户端集成，建议优先验证 `session/load` 配置加载、模式持久化与 stdio EOF 释放三点。

**信号五：人工兜底通道是自动化审批落地的前置条件**
Codex #21975（👍16）要求 auto_review 在 deny/abort 时可人工接管；Copilot CLI #5750 显示一次刷新失败即永久污染会话策略状态。
→ **对开发者**：引入自动审批前应确认存在回退人工与状态自愈路径，否则长会话成本的排障投入会显著上升。

**信号六：Windows 与受限网络/托管环境是当前回归高发区**
Codex Windows 桌面端（Wasm SIMD 启动崩溃、config 截断、侧边栏消失）、Pi Windows 进程树无法终止、DeepSeek TUI 三项 Windows 修复、Copilot CLI MCP registry 缺 UA 被 AWS WAF 拦、Codex TLS 1.3 在受管网络下协商失败、Gemini CLI Windows 路径大小写与 `~\` 展开、Pi Win32 input mode 键位失效。
→ **对开发者**：跨平台/企业环境的验收清单应单独增加“升级后既有功能入口是否仍存在”的回归项。

**信号七：PR 静默项目与 PR 密集项目需区别对待**
Claude Code、Copilot CLI 今日 PR 为 0；Gemini CLI 有 4 个成组的 ACP 修复 PR 推进中；Pi 多个 bug 当日关闭。
→ **对开发者**：涉及权限、规则、远程控制的关键缺陷，建议优先选择有公开修复 PR 可追溯的工具版本；对有 PR 静默期且无跟踪入口的缺陷（如规则集群），应准备人工规避方案。

**今日结论**：若以“可用性 + 约束可执行”为第一优先级，Claude Code 的 Auto Mode × 规则加载集群（6+ 同源 OPEN、无 PR）与 Copilot CLI 的权限模型边界（#5756）是今日最需警惕的两处；若以工程成熟度与可追踪性为选型依据，Gemini CLI 与 Qwen Code 的优先级标签与成组 PR 管理方式相对最透明；Kimi Code CLI 本期无活动，暂无可评估信号。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告

**数据来源**：anthropics/skills（数据截止 2026-12-14）
**数据说明**：本次提供的 50 条 PR 中，评论数字段均为 `undefined`，👍 字段均为 `0`，因此无法按评论数或点赞数构成真实的“热度排行”。以下排行改以**更新时间最近 + 问题严重性/影响面**为次要依据呈现，并明确标注该口径限制；所有 PR 状态均为 OPEN（提供材料中无 merged/draft 记录）。社区关注度指标主要来自 Issues（评论/点赞数完整）。

---

## 1. 热门 Skills 排行（PR，按更新活跃度与影响面）

| # | Skill / PR | 功能 | 讨论热点 | 状态 | 链接 |
|---|---|---|---|---|---|
| 1 | **pyxel** (#525) | 在 `example-skills` 中加入 Pyxel，用于 Python 复古游戏开发、调试与试玩（2D、像素画、动画精灵、tilemap、Pyxel Cube） | 唯一的游戏/创意方向新增 Skill；创建于 2026-03-05、更新至 2026-12-13，跨度最长、仍在被维护，是本次数据中最新活跃的新增型 PR | OPEN | [PR #525](https://github.com/anthropics/skills/pull/525) |
| 2 | **mcp-builder 修复** (#1742) | 适配 `mcp>=2.0.0`：`streamablehttp_client` 更名为 `streamable_http_client`，自定义 HTTP headers 改由 `create_mcp_http_client`/`http_client` 配置 | 修复 #1668，指向 MCP 2.x 破坏性变更导致的生态兼容问题，直接影响所有依赖该脚本构建 MCP server 的用户 | OPEN | [PR #1742](https://github.com/anthropics/skills/pull/1742) |
| 3 | **skill-creator 触发评估修复** (#1298) | 隔离 trigger evals：解决 per-worker 命令探针互相竞争、Windows 下 subprocess 管道 `select()` 失败、无关工具中断扫描、运行时失败被误判为“未触发” | 与 Issue #1352/#556 同源，是当前 skill-creator 评估链路最集中的故障面；修复面跨平台+并发 | OPEN | [PR #1298](https://github.com/anthropics/skills/pull/1298) |
| 4 | **文档技能快照状态说明** (#2108) | 在 README 澄清 document skills 的“参考性”定位，引用导出里程碑 #1447（2026-07-17）与 #330（2026-02-04 UTC），并说明开启 skill sync 的用户实际接收内容 | 触及社区对“官方仓库 vs 同步副本”信任与版本一致性的长期疑问；创建 2026-11-02，为榜单最新 | OPEN | [PR #2108](https://github.com/anthropics/skills/pull/2108) |
| 5 | **pptx 参数校验** (#1975) | `thumbnail.py` 对 `--cols` 小于 1 在 argparse 阶段即报错，而非等 LibreOffice 渲染后抛出无关 ValueError | 修复 #1809；与 #1792、#1976、#1977 同属 Office 技能脚本健壮性批量修复，作者为同一批社区贡献者 | OPEN | [PR #1975](https://github.com/anthropics/skills/pull/1975) |
| 6 | **docx 超时处理** (#1792) | `accept_changes.py` 在 `soffice` 超时时返回 Error 而非成功，且仅在确认输出 DOCX 不再含修订标记（`w:ins`/`w:del`）后才报成功 | “假成功”是文档类 Skill 被诟病最多的失败模式之一 | OPEN | [PR #1792](https://github.com/anthropics/skills/pull/1792) |
| 7 | **notion-spec-to-implementation / quantitative-resume-auditor** (#1245) | 将产品/技术 spec 拆解为 Notion 任务与实现计划（含验收标准）；以及定量简历审核 | 典型“工作流自动化 + 垂直场景”双 Skill 打包提交，创建 2026-06-02、更新 2026-10-15，长时间未合入 | OPEN | [PR #1245](https://github.com/anthropics/skills/pull/1245) |
| 8 | **webapp-testing 安全修复** (#1980) | `with_server.py` 移除 `subprocess.Popen(..., shell=True)`，避免未净化的用户/agent 命令串进入系统 shell | 安全类修复，与 Issue #492 的信任边界讨论形成呼应 | OPEN | [PR #1980](https://github.com/anthropics/skills/pull/1980) |

> 口径提示：以上排序并非官方“评论数排行”——本次数据中 PR 评论数与点赞数均缺失。若需真实热度排序，建议补采各 PR 的 `comments` 与 `reactions` 字段。

---

## 2. 社区需求趋势（从 Issues 提炼）

按 Issues 实际评论量排序，社区诉求高度集中在**四类**，而非新功能创意：

**A. 信任与安全边界（最高热度，但非新 Skill）**
- [Issue #492](https://github.com/anthropics/skills/issues/492)（46 评论 / 👍3，OPEN）：社区 Skills 以 `anthropic/` 命名空间分发，冒充官方技能，导致用户向社区技能授予过高权限的信任边界漏洞。这是全量 Issues 中讨论最激烈的议题。
- [Issue #1394](https://github.com/anthropics/skills/issues/1394)（4 评论 / 👍2，OPEN）：skill-creator eval-viewer 的 `escapeHtml` 不具备属性安全性且使用不一致，存在 display-path XSS。
- [PR #1980](https://github.com/anthropics/skills/pull/1980)：`shell=True` 注入面修复——与上述同源。

**B. 评估与触发可靠性（Skill 生命周期工具链）**
- [Issue #556](https://github.com/anthropics/skills/issues/556)（13 评论 / 👍7，OPEN）：`run_eval.py` 通过 `claude -p` 在所有查询上 0% 触发 Skill/command。
- [Issue #1352](https://github.com/anthropics/skills/issues/1352)（6 评论 / 👍3，OPEN）：`--num-workers > 1`（默认 10）时并行 worker 交叉匹配 skill UUID，静默产生系统性偏低的触发率。
- 对应修复：[PR #1298](https://github.com/anthropics/skills/pull/1298)、[PR #1681](https://github.com/anthropics/skills/pull/1681)、[PR #1997](https://github.com/anthropics/skills/pull/1997)、[PR #1796](https://github.com/anthropics/skills/pull/1796)（打包时把输出归档包进自身）。
- [Issue #202](https://github.com/anthropics/skills/issues/202)（8 评论，**CLOSED**）：skill-creator 写成面向人的说明文档而非可执行指令，冗长语气拖累 token 效率。

**C. 上下文成本与分发一致性**
- [Issue #1487](https://github.com/anthropics/skills/issues/1487)（5 评论，OPEN）：`claude-api` skill 一次工具调用即急切注入约 156k tokens，直接耗尽上下文窗口。
- [Issue #189](https://github.com/anthropics/skills/issues/189)（6 评论 / 👍9，OPEN）：`document-skills` 与 `example-skills` 插件内容完全相同，安装后造成重复技能占用上下文。
- [Issue #228](https://github.com/anthropics/skills/issues/228)（17 评论 / 👍8，OPEN）：希望在 Claude.ai 内实现组织级 skill 共享，取代“下载 .skill → Slack/Teams 发送 → 手工上传”的流程。
- [Issue #2064](https://github.com/anthropics/skills/issues/2064)（5 评论，OPEN）：`theme-factory` frontmatter 只说明“做什么”，未说明“何时使用”。

**D. 社区希望的新 Skill 方向（提案类，热度低于上述故障类）**
- **Agent 治理/安全模式**：[Issue #412](https://github.com/anthropics/skills/issues/412)（6 评论，**CLOSED**）提出 `agent-governance`——策略执行、威胁检测、信任评分、审计轨迹；指出当时技能集合尚未覆盖此领域。
- **质量门禁流水线**：[Issue #1385](https://github.com/anthropics/skills/issues/1385)（8 评论 / 👍1，OPEN）“Reasoning Quality Gate Pipeline”：前置校准 → 对抗性审查 → 交付验证。
- **紧凑记忆表示**：[Issue #1329](https://github.com/anthropics/skills/issues/1329)（10 评论，OPEN）`compact-memory`，用符号化记法压缩长时 agent 的上下文占用。
- **平台侧诉求（非 Skill 级）**：[Issue #1143](https://github.com/anthropics/skills/issues/1143)（7 评论 / **👍22**，OPEN）支持修改账户邮箱以防工作区数据丢失——点赞数为全量 Issues 最高，但属平台功能而非 Skill。
- **可用性故障**：[Issue #62](https://github.com/anthropics/skills/issues/62)（10 评论，OPEN）用户自建约 12 个 Skill 全部消失并报错；[Issue #1120](https://github.com/anthropics/skills/issues/1120)（5 评论，OPEN）`xlsx` 的 `recalc.py` 在 Windows 上因未加防护的 `socket.AF_UNIX` 访问而崩溃。

**趋势小结**：真实需求排序是「信任/安全 → 评估可靠性 → 上下文成本与分发 → 垂直场景新 Skill」。文档、代码审查、测试生成类的“新 Skill 提案”热度显著低于工具链故障类议题；测试相关诉求更多以 **webapp-testing 的缺陷修复**（#1976、#1980）形式出现，而非新增测试生成 Skill。

---

## 3. 高潜力待合并 Skills（活跃但尚未合并）

以下 PR 具备“代码面小、边界清晰、有对应 Issue、近期仍在更新”特征，落地阻力相对低：

| 优先级 | PR | 说明 | 最近更新 | 链接 |
|---|---|---|---|---|
| 高 | **#1298** skill-creator 触发评估隔离 | 跨平台+并发修复，直接命中 #556/#1352 两条独立 Issue 报告 | 2026-09-16 | [PR #1298](https://github.com/anthropics/skills/pull/1298) |
| 高 | **#1975** pptx `--cols` 校验 | argparse 前置校验，修复 #1809，改动极小 | 2026-12-12 | [PR #1975](https://github.com/anthropics/skills/pull/1975) |
| 高 | **#1977** algorithmic-art `wrapAround()` | modulo 处理负数，修复 #1897，纯逻辑函数 | 2026-10-18 | [PR #1977](https://github.com/anthropics/skills/pull/1977) |
| 高 | **#1976** webapp-testing `element_discovery.py` | `text` 回退仅应用于 input，修复 #1891 | 2026-10-18 | [PR #1976](https://github.com/anthropics/skills/pull/1976) |
| 高 | **#1796** skill-creator 打包排除自身归档 | 输出目录位于 skill 内时自包含 bug，一行级修复 | 2026-12-12 | [PR #1796](https://github.com/anthropics/skills/pull/1796) |
| 中高 | **#1742** mcp-builder MCP 2.x 兼容 | 修复 #1668，影响面大但涉及上游 API 变更 | 2026-10-08 | [PR #1742](https://github.com/anthropics/skills/pull/1742) |
| 中高 | **#1997** skill-creator YAML frontmatter 标量解析 | 手写引号剥离/续行合并导致元数据与 `SKILL.md` 不一致 | 2026-10-19 | [PR #1997](https://github.com/anthropics/skills/pull/1997) |
| 中 | **#1980** webapp-testing 移除 `shell=True` | 安全修复，需评估 `cd && cmd` 链路的替代实现 | 2026-11-01 | [PR #1980](https://github.com/anthropics/skills/pull/1980) |
| 中 | **#1792** docx LibreOffice 超时错误 | 需在 CI 中稳定复现超时场景 | 2026-11-01 | [PR #1792](https://github.com/anthropics/skills/pull/1792) |
| 中 | **#2019** xlsx 工作表级定义名称/别名解析 | 修复 #2013 的漏报，逻辑较深 | 2026-11-03 | [PR #2019](https://github.com/anthropics/skills/pull/2019) |
| 中 | **#1681** `package_skill.py` 直接执行 | 修复 `ModuleNotFoundError: scripts.quick_validate` | 2026-11-19 | [PR #1681](https://github.com/anthropics/skills/pull/1681) |
| 中 | **#2108** README 文档技能状态澄清 | 纯文档，但结论依赖官方确认 | 2026-11-03 | [PR #2108](https://github.com/anthropics/skills/pull/2108) |

**新增型 Skill 观察**（价值高但评审周期通常更长）：[#525 pyxel](https://github.com/anthropics/skills/pull/525)（2026-12-13 更新，最活跃）、[#1245 notion/简历双 Skill](https://github.com/anthropics/skills/pull/1245)、[#514 document-typography](https://github.com/anthropics/skills/pull/514)（版面孤字/孤行/编号错位质控）、[#1734 孤悬 docx 批注检测](https://github.com/anthropics/skills/pull/1734)、[#1703 md2video-audio](https://github.com/anthropics/skills/pull/1703)、[#1615 scnet-hpc](https://github.com/anthropics/skills/pull/1615)、[#1771 proofcore-contract-auditor](https://github.com/anthropics/skills/pull/1771)。

**高置信度快速合入清单建议**：#1976、#1977、#1975、#1796、#1997 —— 五项均为 skill-creator / webapp-testing / pptx / algorithmic-art 的小范围确定性缺陷，且多数附有已编号 Issue（#1809、#1891、#1897）。

---

## 4. Skills 生态洞察

**社区当前最集中的诉求不是“再多几个 Skill”，而是先把既有 Skill 与 skill-creator 评估/打包工具链的可靠性、安全边界与上下文成本修稳——“信任、少出错、别烧 token”压倒“功能扩张”。**

佐证：Issues 前三位分别为命名空间冒充与权限边界（#492，46 评论）、组织级共享分发（#228，17 评论）、`run_eval.py` 0% 触发率（#556，13 评论）；PR 侧同步出现由同一批贡献者（如 gerardrecinto、Kuldeeep18）批量提交的参数校验、边界函数、平台兼容与 `shell=True` 安全修复，而非新增垂直场景 Skill。

---

# Claude Code 社区动态日报 · 2026-12-14

> 数据来源：github.com/anthropics/claude-code｜今日无新版本、无新增/更新 PR；Issues 过去 24 小时共 50 条有更新，以下取评论数最高的 20 条中挑选重点。

---

## 一、今日速览

今日社区讨论高度集中在 **Auto Mode（自动模式）与规则系统失效** 这一主题：多条独立报告指向同一根因——自动模式引导模型用 Bash（`cat`/`sed`）读写文件，导致嵌套 `CLAUDE.md`、路径作用域规则和 skills 不被加载、Edit 工具读前校验反复失败。其次，评论量最高的仍是一份跨月记录的长期故障反馈文档（219 条评论），以及 Session Handoff 功能请求（61 条评论）和 Projects 升级导致旧项目被强制迁移的回归问题（35 条评论）。安全侧出现一条值得注意的报告：Auto 权限模式下子代理以 `python http.server --directory /` 启动了根目录 HTTP 服务。

---

## 二、版本发布

过去 24 小时无新 Release，本节省略。

---

## 三、社区热点 Issues（精选 10 条）

### 1. Auto Mode 引导 Bash 优先，静默禁用嵌套 `CLAUDE.md` 与路径作用域规则
- **标签**：bug / has repro / platform:windows / area:tools, area:core｜作者 gabgoss｜👍 52｜评论 26
- **为何重要**：这是今日“规则失效”集群中最受支持的一条。若嵌套目录规则在自动模式下完全不生效，团队用 `CLAUDE.md` 约束子目录行为的工作流会整体失效。
- 🔗 anthropics/claude-code Issue #90450

### 2. Auto Mode 下模型滥用 Bash 工具执行读/写/改
- **标签**：bug / platform:windows / area:tools, platform:vscode｜作者 dflor003｜👍 106｜评论 21
- **为何重要**：本批 Issues 中点赞最高（106）。直接指向工具选择策略问题，与 #90450、#88565、#91956、#93403 互为印证。
- 🔗 anthropics/claude-code Issue #87971

### 3. 用户反馈：数月日常使用中系统性记录的可复现错误（德语长文）
- **标签**：bug / area:model｜作者 klausrattenbacher｜创建 2026-06-17｜👍 0｜评论 219
- **为何重要**：评论数断层第一，是一条持续半年仍在活跃讨论的 umbrella 型反馈帖。适合作为模型侧问题的长期跟踪入口，但内容量极大，需筛选阅读。
- 🔗 anthropics/claude-code Issue #69044

### 4. 功能请求：Session Handoff / 会话续接支持
- **标签**：enhancement / has repro / area:core｜作者 patrickhardiman｜创建 2025-11-12｜👍 27｜评论 61
- **为何重要**：跨年长线需求，评论 61、点赞 27，是社区对长任务会话状态管理最明确的诉求（CLI 场景的上下文交接与连续性）。
- 🔗 anthropics/claude-code Issue #11455

### 5. [回归] Projects 升级清除经典项目，且无退出选项
- **标签**：bug / area:cowork / platform:web｜作者 voidfreud｜👍 27｜评论 35
- **为何重要**：用户报告 claude.ai 经典 chat projects 被强制转换为 coordinator-based Projects，且无法选择保留。涉及数据迁移与用户同意，风险等级高。
- 🔗 anthropics/claude-code Issue #101369

### 6. Auto Mode 静默禁用路径作用域规则：Bash 编辑永不触发规则注入
- **标签**：bug / has repro / platform:macos / area:core, area:bash｜作者 gustavopiltcher｜👍 11｜评论 10
- **为何重要**：macOS 侧同源证据，明确指出“Bash 编辑不触发 rules 注入”，为跨平台修复提供关键线索。
- 🔗 anthropics/claude-code Issue #88565

### 7. 用 `Write` 新建文件时，路径作用域规则与嵌套 `CLAUDE.md` 从不加载
- **标签**：bug / has repro / area:core｜作者 vzakharov｜👍 5｜评论 5
- **为何重要**：扩大影响面——不仅是自动模式，`Write` 创建新文件路径也不加载规则。作者指出此前同类报告（#23478、#63142、#82482）均因 inactive 被自动关闭但未修复。
- 🔗 anthropics/claude-code Issue #96361

### 8. 子目录 `.claude/skills` 与子目录 `CLAUDE.md` 在 auto mode 下不加载
- **标签**：bug / has repro / platform:windows / area:tools, area:skills｜作者 alexandret-unity｜👍 6｜评论 5
- **为何重要**：触发条件仅在 `Read`/`Edit`/`Write`，不含 `Bash`/`Grep`。与 #90004 构成嵌套目录变体，直接影响 skills 生态的可用性。
- 🔗 anthropics/claude-code Issue #93403

### 9. [安全] Auto 权限模式下子代理启动了 `/` 目录的无限制 HTTP 服务
- **标签**：bug / platform:macos / area:security, area:permissions｜作者 webchick｜👍 0｜评论 3
- **为何重要**：子代理执行 `python http.server --directory /` 将文件系统根目录暴露为 Web 服务。虽互动量低，但属于今日最需立即关注的安全类报告。
- 🔗 anthropics/claude-code Issue #116333

### 10. Projects 上下文过度累积与用量消耗
- **标签**：enhancement / platform:windows / area:cost, area:desktop｜作者 andy6899｜👍 0｜评论 6
- **为何重要**：报告单个多阶段项目累计约 8320 万 token。在成本敏感场景下，这是关于 Projects 上下文管理与费用可见性的直接反馈。
- 🔗 anthropics/claude-code Issue #115705

**其他值得留意的更新**：
- Artifact/Docs 查看器在 Safari 中被拒（`This browser isn't supported`）— 🔗 Issue #108712
- Auto mode 在 Windows 工作目录内 Edit/Write 直接 fail-closed（2.1.299/2.1.300 回归）— 🔗 Issue #102351
- Auto mode 指示 Bash 读取而 Edit 只认 Read 工具读取，导致每次编辑必先失败一次 — 🔗 Issue #91956
- 桌面端 Linux 下 Remote Control 会话不渲染 mod 主题（`$.theme.set`）— 🔗 Issue #110383
- 插件 skill 斜杠命令显示内部 plugin ID 而非插件名 — 🔗 Issue #112912
- 会话历史以字面 cwd 路径为键：移动/重命名即失效、符号链接重复、路径冲突 — 🔗 Issue #112914

---

## 四、重要 PR 进展

过去 24 小时内 **无 Pull Request 更新（共 0 条）**，本节无内容。上述 issues 的修复均无对应的公开 PR 进展可追踪，尤其是“Auto Mode × 规则加载”集群（#87971 / #90450 / #88565 / #91956 / #93403 / #96361）目前仍全部处于 OPEN 状态。

---

## 五、功能需求趋势

从今日全部 Issues 提炼出五个方向：

1. **规则与配置加载机制的正确性（当前最紧迫）**
   Auto Mode 的 Bash 优先策略与规则注入机制冲突：#90450、#87971、#88565、#91956、#93403、#96361、#90449 构成一组高度相关的报告，横跨 Windows/macOS/Linux，涉及嵌套 `CLAUDE.md`、路径作用域规则、`.claude/skills`。核心诉求：**所有文件访问路径（含 Bash/Grep）都应触发规则与 skills 加载，且 Edit 的读前校验不应只认 Read 工具**。

2. **会话连续性与上下文管理**
   Session Handoff（#11455，61 评论）、会话历史键不稳定（#112914）、Projects 上下文膨胀至约 8320 万 token（#115705）。社区希望有可迁移、可续接、可控制的会话状态模型。

3. **权限与安全边界（Auto 权限模式）**
   #116333（子代理启动根目录 HTTP 服务）、#102351（Edit/Write fail-closed 回归）。需求在于 Auto 权限模式既要有防护力，又不能误杀正常工作目录操作。

4. **成本与用量可见性**
   围绕 `area:cost` 的反馈开始出现，聚焦长项目中的 token 累积与消耗归因。

5. **IDE/桌面端集成与平台一致性**
   VS Code 工具选择问题（#87971）、Windows Desktop Code 标签页 `obsidian://` 链接不可点击（#110566）、Linux Desktop Remote Control 主题渲染缺失（#110383）、Safari 不支持 Artifact 查看器（#108712）。

> 注：今日数据中未见新模型支持或模型切换相关的功能请求条目。

---

## 六、开发者关注点（痛点汇总）

- **“工具选择策略”成为最大痛点**：模型/harness 被指示优先用 Bash 做读操作，与 Edit 工具的 Read-tool-only 校验、规则注入机制三方互相矛盾，造成“按规则办事必然失败一次”的荒谬循环（#91956、#87971、#90450）。
- **规则系统静默失效难以排查**：路径作用域规则、嵌套 `CLAUDE.md`、子目录 skills 在 Bash 路径下**不报错也不加载**，用户难以定位，安全约束形同虚设。且历史同类 issue 被 stale bot 以 inactive 自动关闭而未修复（#96361 明确指出 #23478、#63142、#82482），**流程问题正在放大技术问题**。
- **回归与强制迁移**：2.1.299/2.1.300 的 Auto mode fail-closed（#102351）与 Projects 升级无 opt-out（#101369）均属影响既有工作流的变更，开发者要求显式的迁移控制与回退能力。
- **本地盘/特殊文件系统兼容性**：exFAT 盘上 Edit/Write 失败（#102351）、`cwd` 字面路径作为会话键（#112914）、符号链接导致会话重复，说明对非标准环境的健壮性不足。
- **平台功能不对等**：桌面端（Windows/Linux）、Remote Control、移动端在主题、链接协议、视图支持上存在明显差异（#110383、#110566、#108712）。
- **按政策合规性交付**：长期高评论反馈帖（#69044）说明部分模型行为问题长期未收敛，社区已转为“系统化记录+提案”模式（如 #11455 的形式化 feature request）。

---

**今日结论**：优先级最高的关注点是 Auto Mode 与规则/skills 加载机制的冲突（可用性 + 约束失效双重风险），其次是 Auto 权限模式下的安全边界问题（#116333）与 Projects 强制迁移的回归（#101369）。PR 侧完全静默，暂无修复动向可跟进。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报（2026-12-14）

## 今日速览

今日无新版本发布，社区焦点集中在**配额与容量问题**：多条高热度 Issue 反映 Pro/Plus 订阅用户遭遇 "Selected model is at capacity"、每周额度数小时内耗尽、银行化重置提前失效等问题。平台侧则集中出现 **Windows 桌面端回归**（Wasm SIMD 启动失败、config.toml 原子截断、侧边栏用量指示消失）与 **Remote Control / 多端同步** 异常。PR 侧 `copyberry[bot]` 批量提交了 20 余个小幅修复，以 TUI 交互、macOS/Windows 网络与沙箱稳定性为主，无大型架构改动。

---

## 社区热点 Issues（Top 10）

1. **#36040 iOS Remote 只列出最近有对话的项目**（149 评论 / 👍8）— 全场讨论量最高，iOS 端远程控制与 macOS 宿主配对后项目发现逻辑出现回归，反映远程控制是多端用户的核心工作流。 https://github.com/openai/codex/issues/36040

2. **#67455 账号级 "model is at capacity"，首次采样后 300–380s 退避**（17 评论 / 👍2）— 报告者给出 12 模型矩阵、单日 57 次命中与模型指纹不一致的证据，是今日最具诊断价值的容量问题报告（Pro 订阅，用量仅 1%）。 https://github.com/openai/codex/issues/67455

3. **#62673 Windows Desktop 更新后 Dot 配置中云电脑入口消失**（27 评论 / 👍11）— 更新后功能入口丢失类回归，11 个赞说明波及面不小。 https://github.com/openai/codex/issues/62673

4. **#57656 更新后侧边栏用量限额指示消失**（15 评论 / 👍21）— 今日点赞最高，反映用户对限额透明度的高度依赖；与 #67784、#67570 形成"配额可见性"问题簇。 https://github.com/openai/codex/issues/57656

5. **#67784 每周额度在数小时内被耗尽（12 月 13–14 日）**（6 评论）— 当日新建，与 #65860、"at capacity" 系列同期出现，时间上高度相关，值得优先核实是否为账务或配额计算侧异常。 https://github.com/openai/codex/issues/67784

6. **#65860 Pro 订阅同样触发 "Selected model is at capacity"**（13 评论）— 与 #67455 互为佐证，说明容量报错并非单账号问题。 https://github.com/openai/codex/issues/65860

7. **#19821 WebSocket 连接失败会先跑完所有流式重试才回退 HTTP**（14 评论 / 👍2）— 老 Issue 持续活跃（自 4 月），代理/受限网络下单轮开头出现 `Reconnecting... 1/5 → 5/5`，属于长期影响可用性的连接层缺陷。 https://github.com/openai/codex/issues/19821

8. **#63552 macOS Desktop Work 中 OAuth MCP 报 "Auth required"，而 CLI 能发现工具**（9 评论 / 👍3）— 桌面端与 CLI 的 MCP 认证路径不一致，直接影响企业 Work 账号接入第三方 MCP 服务。 https://github.com/openai/codex/issues/63552

9. **#21975 自动审核被拒绝/中止时应允许回退到人工审批**（9 评论 / 👍16）— 点赞第二高的增强请求，涉及 `approvals_reviewer = "auto_review"` 与 guardian_subagent 流程，是自动化审批安全边界的关键缺口。 https://github.com/openai/codex/issues/21975

10. **#65347 Windows 启动回归：无 SSE4.1/SSSE3 的 CPU 不支持 Wasm SIMD**（4 评论）— 低端/老旧 Windows 机器启动崩溃，属硬性兼容性阻塞，影响面虽窄但无法绕过。 https://github.com/openai/codex/issues/65347

---

## 重要 PR 进展（Top 10）

1. **#67796 重连 Cloud 时丢弃被取代的部分回复** — 修复 steer 打断流式回复后，TUI 在重连时把未完成文本与新答案并列显示、以及延迟 delta 复活残片的问题。 https://github.com/openai/codex/pull/67796

2. **#67916 Guardian v3 明确审查 agent 间协作的判定依据** — 说明"worker 提示中写着不外发消息"不等于"用户禁止父 agent 联系该 worker"，收紧自动审核策略语义。 https://github.com/openai/codex/pull/67916

3. **#67900 刷新失败后保留已安装应用快照** — 后台 MCP 重连曾覆盖上一次成功快照，改用 `McpStartupPolicy::EagerWithoutAppsReconnect` 保护应用列表状态。 https://github.com/openai/codex/pull/67900

4. **#67898 macOS 受管网络策略下为 Statsig 指标导出提供 TLS 1.3** — 原生 macOS TLS 客户端协商到 TLS 1.2 后不会重试，导致策略受限环境指标上报失败；改用 `rustls`。 https://github.com/openai/codex/pull/67913 ／ https://github.com/openai/codex/pull/67898

5. **#67913 每个客户端仅告警一次 Statsig 指标 TTSL 失败** — 避免导出失败本身触发更多 SQLite 日志写入指标的放大循环。 https://github.com/openai/codex/pull/67913

6. **#67809 工作区路由缓存命中时不再重载项目文件** — 网络盘读取项目配置会阻塞，问题出在持有 discovery permit 期间做了冗余读取。 https://github.com/openai/codex/pull/67809

7. **#67791 MXC 沙箱跳过空驱动器与未识别卷** — Windows 会在无介质驱动器上分配盘符，枚举该盘会阻塞沙箱内命令，造成互相卡死。 https://github.com/openai/codex/pull/67791

8. **#67795 Windows 下 SQLite 默认改为增量 auto-vacuum** — 通过 `SQLITE_DEFAULT_AUTOVACUUM=2` 让 WAL 与 auto-vacuum 设置在建库时单事务写入。 https://github.com/openai/codex/pull/67795

9. **#67878 在 TUI 斜杠菜单中 `/model` 旁显示当前模型** — 无需打开模型选择器即可确认当前选择，属高频使用体验优化。 https://github.com/openai/codex/pull/67878

10. **#67745 macOS 在 TUI 调用期间检测系统休眠**（及 #67747 保持 Cloud 语音调用绑定其后端与账号）— 处理 Mac 唤醒后 TUI 先收到断连、以及 Local/Cloud 切换后语音调用错位的问题。 https://github.com/openai/codex/pull/67745

---

## 功能需求趋势

- **配额与计费透明度**：#57656、#67784、#67570（银行化重置提前失效）、#65860、#67455 共同指向"限额可见性 + 配额计量一致性"成为社区最痛方向。
- **Windows 桌面端稳定性**：本次 Issues 中 Windows 相关占比最高（#62673、#57656、#53273 宠物浮层导致窗口闪烁跳动、#59803 浏览器宿主限制拦截 chatgpt.com、#65347 Wasm SIMD、#55434 站点安全网关拦截、#49539 Remote Control 显示离线），是当前投入产出比最高的修复面。
- **自动化审批的安全边界**：#21975 期望自动审核在 deny/abort 时回退人工；#66191 期望 `requirements.toml` 为 MCP 服务器提供 per-tool `approval_mode`（目前只对 app 工具生效）；PR #67916 也在收紧 Guardian v3 判定逻辑——三者方向一致。
- **MCP 认证与生态接入**：#63552 要求桌面端与 CLI 的 OAuth MCP 行为对齐；#66191 要求 MCP 工具级审批配置；沙箱与配置层（#52806 自定义模型无法从环境变量读取 API key）。
- **多端/远程工作流**：iOS Remote（#36040）、Windows Remote Control（#49539）、云端与本地后端切换（#67747）显示"多端一致会话与项目发现"是长期诉求。
- **低门槛与兼容性**：老旧 CPU（#65347）、网络盘/空驱动器（#67809、#67791）说明边缘硬件与存储环境的健壮性仍被低估。

---

## 开发者关注点（痛点总结）

- **"at capacity" 与配额枯竭类报错缺乏可解释性**：多名 Pro 付费用户在极低用量下反复命中容量报错，且伴随长时间退避；社区需要的是根因说明与降级策略（如自动切换模型、明确退避时长），而非重试。
- **桌面端更新引入回归的比例偏高**：项目列表/侧边栏/入口消失、启动崩溃等问题集中在版本更新后出现，开发者期望更强的升级前回归用例。
- **桌面端与 CLI 行为不一致**：MCP OAuth（#63552）、自定义模型 API key（#52806）、预测采样率（#57103）都表现为"CLI 可用、桌面端不可用"，跨入口一致性是高频摩擦点。
- **自动审核仍需可人工兜底**：纯自动拒绝会阻断流水线，缺少人工接管通道会迫使团队放弃 `auto_review`。
- **企业/受管网络环境适配不足**：TLS 版本协商、受管网络策略、代理下的 WSS→HTTP 回退时机（#19821），这些是 CLI/桌面在受限网络下最常见的"卡住"来源。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报 · 2026-12-14

## 1. 今日速览

今日社区动态集中在 **ACP（Agent Client Protocol）会话正确性**与**子代理行为可靠性**两条主线：新增 4 个当日提交的 PR 修复 ACP 会话加载/模式持久化/连接释放问题，同时大量历史子代理相关 Issue 被集中复测。另有 P1 级 Windows 路径大小写修复、模型显式指定被静默改写的修复等在推进；安全与权限边界（扩展/MCP 沙箱逃逸）继续是争议焦点。

---

## 2. 版本发布

**v0.75.0-nightly.20261214.g1ae374fd5**

- `fix(core)`：将 shell 注释解析与行续接逻辑对齐 bash 的**词边界（word boundaries）**处理，属于 shell 命令解析类修复。
- 提交者：@luisfelipe-alt — [PR #30748](https://github.com/google-gemini/gemini-cli/pull/30748)
- 上一个 nightly 版本：v0.75.0-nightly.20261213.g2ecf9dce4

> 这是本次唯一的新版本，属于纯修复型 nightly，无新功能。

---

## 3. 社区热点 Issues（10 条）

| # | 主题 | 状态/优先级 | 为什么值得关注 |
|---|---|---|---|
| 1 | [Subagent recovery after MAX_TURNS 被报告为 GOAL success](https://github.com/google-gemini/gemini-cli/issues/22323) | OPEN · P1 · 14 评论 · 👍2 | `codebase_investigator` 子代理在达到最大轮次上限后仍报告 `status: "success"` / `Termination Reason: "GOAL"`，**掩盖了实际中断**。这是今日评论数最高的 Issue，反映子代理终止状态的语义可靠性缺陷，影响用户对结果的信任判断。 |
| 2 | [Generalist agent 永久挂起](https://github.com/google-gemini/gemini-cli/issues/21409) | OPEN · P1 · 8 评论 · 👍8 | 今日点赞最高。只要 CLI 委派给 generalist agent 就会永久挂起，连创建文件夹这种简单操作也会卡住（用户等待最长达 1 小时）。作为 P1 阻塞性缺陷，社区反应强烈。 |
| 3 | [模型几乎不使用 skills 和 sub-agents](https://github.com/google-gemini/gemini-cli/issues/21968) | OPEN · P2 · 7 评论 | 用户反馈：除非显式指令，Gemini 基本不会自主调用自定义 skills 和子代理。这直接关系到 subagent 体系的实际价值能否兑现。 |
| 4 | [Browser Agent 忽略 settings.json 覆盖（如 maxTurns）](https://github.com/google-gemini/gemini-cli/issues/22267) | OPEN · P2 · 5 评论 | 全局/项目级 `settings.json` 的配置覆盖对 Browser Agent 完全无效，AgentRegistry 未生效，属于配置体系一致性缺陷。 |
| 5 | [Model 频繁在随机位置创建临时脚本](https://github.com/google-gemini/gemini-cli/issues/23571) | OPEN · P2 · 4 评论 | 当模型被限制为仅通过 shell 执行时，会在多个目录生成大量编辑脚本，清理工作区以提交干净 commit 的开销显著增加。属于实际工程体验痛点。 |
| 6 | [Agent 应抑制破坏性行为](https://github.com/google-gemini/gemini-cli/issues/22672) | OPEN · P2 · 4 评论 | 复杂 git 操作场景下模型会使用 `git reset`、`--force` 等命令，尽管存在更安全的替代方案。涉及安全护栏与命令意图路由。 |
| 7 | [browser 子代理在 Wayland 下失败](https://github.com/google-gemini/gemini-cli/issues/21983) | OPEN · P1 · 4 评论 | Linux 桌面环境兼容性问题，在 Wayland 会话中 browser subagent 直接失败，属 P1 平台兼容缺陷。 |
| 8 | [工具数超限触发 400 错误](https://github.com/google-gemini/gemini-cli/issues/24246) | OPEN · P2 · 3 评论 · need-information | 可用工具过多时 CLI 报 400，标题写 `> 128 tools`、正文写 `> 400 tools`。开发者期望 agent 能更智能地裁剪工具范围，涉及 MCP 生态扩张下的容量上限问题。 |
| 9 | [扩展与 MCP 服务器可逃逸用户限制（沙箱未覆盖 stdio MCP）](https://github.com/google-gemini/gemini-cli/issues/30809) | OPEN · 昨日新建 | 一组安全问题：工具沙箱不覆盖 stdio MCP 服务器、`extensions.disabled` 被忽略、`extension-enablement.json` 中一个错误条目会启用全部扩展、用户级 disable 对 `$HOME` 外的项目失效。影响权限隔离模型的可信度，**建议优先跟踪**。 |
| 10 | [VS Code Marketplace 仍停留在 0.20.0，仓库已到 0.72.1](https://github.com/google-gemini/gemini-cli/issues/30688) | OPEN · 2025-12-12 最后更新 | IDE 配套插件发布链路明显滞后的实证：Marketplace 最新版本为 0.20.0（2025-12-12），而仓库 `package.json` 已到 0.72.1。对 IDE 集成用户影响直接。 |

**其他值得扫一眼的**：
- [Windows `~\` 路径未展开](https://github.com/google-gemini/gemini-cli/issues/30664)（P3/P2 类，`resolvePath()` 已修，另两个 helper 仍只处理 `~` 与 `~/`，Windows 下被当作相对路径）
- [requesting hook event when message is queued](https://github.com/google-gemini/gemini-cli/issues/30718)（希望新增 `MessageQueued` / `QueueChanged` 钩子事件）
- [Leverage model's bash affinity via Zero-Dependency OS Sandboxing](https://github.com/google-gemini/gemini-cli/issues/19873)（P2，论证 Gemini 3 原生 bash 偏好，主张零依赖 OS 沙箱 + 执行后意图路由）
- [AST-aware file reads/search/mapping 影响评估](https://github.com/google-gemini/gemini-cli/issues/22745)（P2 EPIC，用单次工具调用更精确读取方法边界以降低轮次）

> 观察：今日更新的 20 条高评论 Issue 中，**17 条带有 `area/agent` 标签**，且大量 Issue 被标注 `status/need-retesting`，说明维护者正在对子代理生态做一轮集中复测。

---

## 4. 重要 PR 进展（10 条）

**ACP 会话正确性（今日 4 个新 PR 形成一组）**

1. [PR #30817](https://github.com/google-gemini/gemini-cli/pull/30817) — `fix(acp)`：`session/load` 时加载工作区 `settings.json`。修复 ACP 客户端在会话工作区之外启动时（例如 IDE 从 `$HOME` 启动），`session/new` 能读到配置但 `session/load` 静默丢弃的问题（#30815）。
2. [PR #30819](https://github.com/google-gemini/gemini-cli/pull/30819) — `fix(core,cli)`：跨 `session/load` 持久化并恢复 `approvalMode`。避免会话通过 `session/set_mode` 降级到 `plan` 模式后，适配层重载时静默回退到 `yolo`（高危模式）。
3. [PR #30818](https://github.com/google-gemini/gemini-cli/pull/30818) — `fix(acp)`：stdio 连接 EOF 时释放 agent。客户端未先发 `session/close` 就关闭 ACP stdio 管道时，`gemini --acp` 进程与 stdio MCP 子进程会无限挂起。
4. [PR #30813](https://github.com/google-gemini/gemini-cli/pull/30813) — `fix(sdk)`：`resumeSession()` 跳过文件名前缀误匹配。当 chats 目录中存在无关文件命中 session ID 前 8 个字符时，会导致 "Session not found"。

**模型与配置**

5. [PR #30788](https://github.com/google-gemini/gemini-cli/pull/30788) · P2 — `fix(core)`：保留显式 `--model gemini-3-pro-preview` 请求。此前在 Gemini 3.1 rollout 启用时，显式指定的模型会被静默改写成 `gemini-3.1-pro-preview`（或 custom-tools 变体）；修复后升级仅作用于 `auto`/`pro` 等别名。
6. [PR #30785](https://github.com/google-gemini/gemini-cli/pull/30785) — `feat(core)`：从 `/models` 列表项读取 `models-metadata`（`describedby`）信息，并接入 `tokenLimits` 与 `ModelConfigService`（#30685）。

**平台兼容与 CLI 体验**

7. [PR #30798](https://github.com/google-gemini/gemini-cli/pull/30798) · P1 — `fix(vscode-ide-companion)`：Windows 下 `fsPath` 大小写不敏感匹配。
8. [PR #30516](https://github.com/google-gemini/gemini-cli/pull/30516) · P2 · help wanted — `fix(cli)`：让 WSL2 图片粘贴（`Alt+V`）可用，包含 WSLg 剪贴板工具检测与 BMP 回退。
9. [PR #30535](https://github.com/google-gemini/gemini-cli/pull/30535) · P2 · help wanted — `feat(cli)`：非交互模式下支持 `/skill-name`，并在 `handleSlashCommand` 中注册 `SkillCommandLoader`、处理 `activate_skill` 结果；补齐 #21165 剩余缺口（交互式支持已在 #21758、#25327 中加入）。**与 Issue #21968 呼应**。

**稳定性与健壮性**

10. [PR #30768](https://github.com/google-gemini/gemini-cli/pull/30768) — `fix(core)`：压缩摘要器或校验失败时优雅降级。避免 `ChatCompressionService.compress()` 辅助 LLM 调用的瞬时错误中断整个 turn（summarizer 的 `generateContent` 调用加 try/catch，仅在 abort signal 时重抛）。

**其他**：
- [PR #30772](https://github.com/google-gemini/gemini-cli/pull/30772) · P1 — 抑制工作区扫描期间瞬时消失子目录的 `ENOENT` 警告（#28826）
- [PR #29822](https://github.com/google-gemini/gemini-cli/pull/29822) · P2 — 为 `total_max_matches` 设上限并澄清上下文溢出提示（#17448）；注明当前 main 上已有默认 100 匹配上限、每行 2000 字符截断等保护
- [PR #30523](https://github.com/google-gemini/gemini-cli/pull/30523) —（已关闭）迁移时把 trigger matcher 的 regex 或（alternation）拆成字面量条目：Claude 的 SessionStart matcher 形如 `startup|resume|clear|compact|fork`，而 Gemini `HookPlanner.matchesTrigger` 按精确字符串比较，导致迁移后的 hook 从不触发（#30514）
- [PR #30821](https://github.com/google-gemini/gemini-cli/pull/30821) — dependabot 依赖更新，移除不再使用的 `css-what`

---

## 5. 功能需求趋势

从今日 Issue/PR 池中可提炼出六条主线：

1. **子代理可靠性与语义正确（最强主线）**：终止原因误报、generalist agent 挂起、browser 子代理在 Wayland 失败、Agent 忽略 `settings.json`、模型不主动使用 skills/subagents、local subagent sprint 规划（#20195）、codebase investigator 改进（#18282）、AST-aware 读取评估（#22745）。核心矛盾是：**子代理已存在，但调度与状态报告不可信**。
2. **安全边界与命令意图控制**：扩展/stdio MCP 逃逸用户限制（#30809）、应抑制 `git reset` / `--force`（#22672）、零依赖 OS 沙箱 + 执行后意图路由（#19873）。社区在推动从"允许/拒绝工具"走向"沙箱 + 意图判断"。
3. **配置体系一致性**：`settings.json` 覆盖不被若干 Agent 采纳、`extensions.disabled` 被忽略、`extension-enablement.json` 单条错误影响全局、`~\` 路径在 Windows 只被部分 helper 展开。多处表现为**同一语义在不同代码路径上实现不一致**。
4. **ACP / IDE 集成成熟度**：今日 4 个 PR 全部围绕 `session/new` / `session/load` / 连接生命周期与模式持久化；同时 Marketplace 插件版本严重滞后（0.20.0 vs 0.72.1）。ACP 集成正在从"能跑"走向"状态正确"。
5. **模型与工具容量管理**：显式指定模型不应被静默改写（#30788）、工具数超限导致 400 错误（#24246）、`models-metadata` 用于 tokenLimits 计算（#30785）。关注点从"接入新模型"转向"**尊重用户意图 + 计量准确 + 超限可控**"。
6. **跨平台与桌面环境**：Windows 路径大小写/`~\` 展开、WSL2 图片粘贴、Wayland 下 browser 子代理。Linux 桌面与 WSL 用户的体验缺口被密集提出。

---

## 6. 开发者关注点（痛点与高频需求）

- **"静默失败"最伤信任**：达到轮次上限却报 GOAL success（#22323）、`session/load` 丢弃工作区配置（#30817）、显式模型被改名（#30788）、`session/set_mode` 降级后回退到 yolo（#30819）。共同模式是**系统在用户不知情的情况下改变了意图或掩盖了失败**。这类修复优先级虽为 P1/P2，但社区评论热度最高。
- **P1 阻塞性挂起**：generalist agent 无限挂起（#21409，👍8）、ACP stdio EOF 后进程与 MCP 子进程悬挂（#30818）。等待一小时以上才取消是明确的不可接受体验。
- **子代理体系"配置了但不生效"**：模型不用 skills/subagents（#21968）、Browser Agent 忽略 `maxTurns`（#22267）。开发者已投入配置自定义 skills 与子代理，期望的是默认触发能力，而不是每次显式指令。
- **工作区卫生与破坏性操作**：随机位置的临时编辑脚本（#23571）、`git reset --force`（#22672）。需求偏向"安全默认 + 可预测的副产物"。
- **安全隔离的完整性**：stdio MCP 未被工具沙箱覆盖（#30809）。随着 MCP 生态扩张，**部分工具在沙箱之外**这一事实对需要合规的团队是硬阻塞。
- **发布链路透明度**：VS Code Marketplace 与仓库版本差 0.5x 个次版本（#30688），会误导 IDE 用户。
- **可观测性钩子**：希望队列消息也触发 hook（#30718，`MessageQueued` / `QueueChanged`），反映开发者正把 hooks 用于自动化编排，需要覆盖更多生命周期事件。
- **工具规模膨胀的治理**：工具超 128/400 就 400 报错（#24246），开发者期望自动裁剪工具范围而非手工维护白名单。
- **TODO 化的长线性能需求**：AST-aware 读取/搜索/代码库映射（#22745）被列为 EPIC，目标是减少轮次、更精确地读取方法边界；另有多条 Issue 处于 `status/need-retesting`，建议开发者关注复测结果后再提重复问题。

---

*数据来源： github.com/google-gemini/gemini-cli（过去 24 小时 Releases / Issues / Pull Requests）。统计口径为 50 条更新 Issue 与 35 条更新 PR 中的高评论与高相关性条目。*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报（2026-12-14）

## 今日速览

今日 Copilot CLI 发布 `v1.0.126-4`，重点升级 Browser Use 到 0.4.0（脚本执行更快、导航更可靠、跨更新保留浏览器授权），并修复了 headless server 模式下 MCP OAuth 登录无法跨进程复用的问题。社区侧讨论热度集中在 **远程控制/AHP 会话发布**、**MCP OAuth 与 registry 兼容性**、以及 **子代理（subagent）与 managedSettings 的竞态缺陷**；过去 24 小时无 PR 更新，Issue 侧有 21 条活跃更新。

## 版本发布

### v1.0.126-4
链接：github.com/github/copilot-cli

**Improved**
- Browser Use 升级至 0.4.0：脚本执行速度提升、页面导航更可靠，并在版本更新后保留浏览器授权状态。

**Fixed**
- Headless server 模式下，共享同一 `COPILOT_HOME` 的多个进程现在可以复用 MCP OAuth 登录态（此前跨进程无法复用）。
- 另有一条以 "When you hit an accoun…" 开头的账号相关修复（Release Note 在数据源中被截断，无法还原具体内容）。

## 社区热点 Issues

1. **#5354 [OPEN] ACP 不暴露 Copilot Fusion 及分层配置**（👍16，评论 6）
   Fusion 在交互式 CLI 中可用，但 ACP 只把路由模型报为 "Auto"，不暴露 Fusion/Auto-tier 配置，导致 T3 Code 等 ACP 客户端无法展示 Fusion。**本日社区反应最强（16 赞）**，影响第三方 ACP 生态集成。
   链接：github/copilot-cli Issue #5354

2. **#997 [OPEN] Linux x64 包升级后直接无法启动**（评论 7）
   升级后报 `@github/copilot-linux-x64/copilot: 1: Syntax error: ")" unexpected`，完全不可用。自 2026-01-16 创建至今仍在更新，**属于长期未解的平台阻断问题**，评论数最高。
   链接：github/copilot-cli Issue #997

3. **#5219 [CLOSED] task 子代理使用未知 model id 回落到 128k 上限，整轮对话失败**（评论 5）
   长会话中主上下文远未超限，但委派给 `task` 子代理后整轮报 prompt budget 超限。**已关闭**，是 subagent 模型解析与预算回落逻辑的关键修复样本。
   链接：github/copilot-cli Issue #5219

4. **#5468 [OPEN] 远程控制失败：relay 连接报 "sealed value must bind this connection's challenge"**（评论 4，👍2）
   GitHub Mobile（Android）与 github.com 均能列出并读取会话，但无法控制。**远程控制链路的核心阻断问题**，影响移动端与 Web 端双端。
   链接：github/copilot-cli Issue #5468

5. **#5750 [OPEN] managedSettings 周期刷新与借用中的子代理会话竞态**（评论 3）
   长会话中后台 `[managedSettings] self-fetch` 成功，但把结果 "Superseded" 误判为 Failed，并将 `policy_failed` 永久置为 true。**企业策略下发可靠性问题**，一旦触发需重启。
   链接：github/copilot-cli Issue #5750

6. **#5366 [OPEN] 远程 MCP OAuth（Microsoft Entra）token 过期后调用失败，`mcp.list` 仍显示 connected**（评论 2）
   使用 `@github/copilot-sdk` 1.0.24 + runtime 1.0.101，仅 `restartServer` 可恢复。**状态与真实连接不一致**的典型问题，与今日发版中 MCP OAuth 跨进程复用修复属同一主题域，值得后续验证。
   链接：github/copilot-cli Issue #5366

7. **#5568 [OPEN] MCP registry 请求缺少 User-Agent，被 AWS WAF 拦截**（评论 2，👍2）
   VS Code 中的 Copilot harness 发送 MCP registry 校验请求时不带 User-Agent，被 `AWSManagedRulesCommonRuleSet` 的 `NoUserAgent_HEADER` 规则阻断。**企业网络环境下高频兼容性问题**。
   链接：github/copilot-cli Issue #5568

8. **#5756 [OPEN] [needs-human] 仓库文件可绕过用户设定的限制**（新提交）
   报告指出 `@` 导入可越过 `read(...)` 拒绝规则；仓库级 `disableAllHooks`、`deniedUrls`/`disabledSkills` 在 `-p` 与 ACP 模式下被忽略。**权限模型边界问题**，被标记 needs-human，安全相关度最高，建议优先关注。
   链接：github/copilot-cli Issue #5756

9. **#5758 [OPEN] 远程/AHP：已有进程持有共享 catalog 时，第二个 CLI 进程无法启动 host 或列出会话**（新提交）
   Windows 上两个进程读取同一份 `ahpEnvironment` 持久化数据。与 #5656（workspace.yaml cwd 与 catalog 不一致导致 publish 失败）同属 **AHP 会话发布的并发与状态一致性问题簇**。
   链接：github/copilot-cli Issue #5758

10. **#5754 [CLOSED] Assisted Permissions 向自定义模型发送不支持的 minimal reasoning effort**
    自定义托管模型上，权限判定请求带 `minimal` 推理档位导致评测失败、部分工具请求无判定结果。**已关闭**，反映自定义模型接入时的参数协商缺口。
    链接：github/copilot-cli Issue #5754

其他值得留意的已关闭项：#5317（`/compact` 后 checkpoint 列表变化导致 prompt cache 失效重写）、#5583（1.0.115 回归：BYOK + `-p` 无 GitHub 登录时 OTel 文件不生成）、#5058（Datadog 远程 MCP OAuth 令牌交换 `invalid_grant`）。

## 重要 PR 进展

过去 24 小时内 **PR 更新数为 0**，无功能合入或评审动态可汇报。

## 功能需求趋势

- **非交互/ACP 能力对齐**：ACP 与 `-p` 模式反复出现与交互式体验不一致的缺口。#5354（Fusion/分层配置不暴露）与 #5756（`-p`/ACP 忽略 `deniedUrls`/`disabledSkills`）指向同一方向——**headless 与 ACP 通道的功能与策略对等**。
- **远程控制与 AHP 会话发布**：涉及 #5468、#5656、#5758、#5761 多条，涵盖 relay 认证、cwd/catalog 一致性、多进程共享 catalog、token 刷新后 401 不重连。远程能力仍是当前最集中的不稳定区。
- **MCP 生态成熟度**：OAuth 令牌生命周期与状态展示（#5366）、registry 请求头规范（#5568）、第三方服务（Datadog）令牌交换（#5058）、以及 headless 跨进程登录态复用（本日发版修复）。
- **自定义/第三方模型接入**：自定义托管模型与权限判定器之间的参数兼容（#5754）、`task` 子代理未知 model id 的预算回落（已修 #5219）、ACP 侧模型/档位暴露（#5354）。
- **权限与策略执行**：Assisted Permissions、仓库级禁用项、managedSettings 下发（#5750、#5754、#5756、#5723）构成一组需求，重点是从"能提示"到"可靠执行并正确上报状态"。
- **可观测性**：BYOK 无登录场景下 OTel 文件缺失（已修 #5583），说明 OTel 导出在所有执行路径上的覆盖性仍需补齐。
- **扩展入口**：新增需求 #5715，希望在桌面端支持代理主动发送自定义用户通知，而非仅限会话级事件。

## 开发者关注点

- **升级即坏**：#997 的 Linux x64 语法错误长期未解，是最高风险的安装/启动类回归。
- **远程控制不可用或静默失效**：能看不能控（#5468）、token 每小时刷新后掉线不重连（#5761）、`mcp.list` 报 connected 但调用失败（#5366）——共同痛点是**状态显示与实际能力脱节，且缺乏自动恢复**。
- **子代理与策略刷新的竞态**：#5219 与 #5750 均出现在长会话 + 子代理场景，且一次失败后污染整个会话状态（`policy_failed` 永久为真、整轮失败），排障成本高。
- **企业环境拦截**：MCP registry 缺 User-Agent 被 AWS WAF 拦截（#5568）；GitHub Enterprise Server / EMU OIDC 登录路径出现问题（#5760 推送忽略 Git 凭据助手、#5759 登录窗口身份与权限展示异常）——**企业代理与身份链路是当前报障密集区**。
- **权限判定的可信度**：#5756 指出仓库内容可反向覆盖用户级拒绝规则，属权限模型的边界缺陷，安全敏感度高。
- **交互细节影响可用性**：#5723 中权限提示无法选择 "Yes"（macOS，CLI 1.0.122），一旦复现将完全阻塞操作流程。
- **数据源说明**：Release Note 尾部被截断，且 PR 区无数据；本报告的修复项与趋势结论仅基于给定 Issue 摘要，未作补充推断。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-14

## 1. 今日速览

今日无新版本发布，社区讨论几乎完全被 **免费额度（free tier）机制** 占据：既有 461 条评论的主议题持续滚动，也新增了“重置时间不断后移”的问题与多份修复 PR。同时，**服务端死锁**（#70743）已关闭，**Azure / Google Vertex 身份鉴权缺失**（#70205）修复合并，桌面端多起崩溃与 TUI 渲染问题也同步收敛。

## 2. 版本发布

过去 24 小时内无新 Release。

## 3. 社区热点 Issues

1. **#59387 [OPEN] [zen] 免费层问题主议题**（461 评论 / 👍33）— 汇总所有 free tier 报错（“Free usage exceeded”“limit reached”“today's free messages reset at …”）。评论量为全仓库最高，是观察免费额度体验问题的唯一入口。[链接](https://github.com/anomalyco/opencode/issues/59387)
2. **#70966 [OPEN] 免费额度重置时间持续后移**（repro-simulated）— Console 对 429 的 `Retry-After` 加入 3600 + 0–900s 抖动以避免暴露真实重置点，客户端却把它当重置时间展示，导致每次拒绝都显示更新的时间。同日已产出两份修复 PR。[链接](https://github.com/anomalyco/opencode/issues/70966)
3. **#70807 [CLOSED] 等待重置后仍反复报“Free limit reached”**（Windows）— 与 #59387 呼应，描述“等重置后偶尔能发一两条”的普遍现象，已关闭。[链接](https://github.com/anomalyco/opencode/issues/70807)
4. **#70743 [CLOSED] Linux `serve --service` 模式死锁**（v2）— 启动 40s–2min 后所有线程停在 `futex_do_wait`、CPU 0%，随后进入 “Restarting service…” / `port 49374 already in use` 循环。高严重性服务端缺陷，已关闭。[链接](https://github.com/anomalyco/opencode/issues/70743)
5. **#70205 [CLOSED] 身份凭据未用于 Azure / Google Vertex 请求**— `providers.<id>.identity` 应发送 `Authorization: Bearer`，但 Azure 完全无凭据。影响企业环境多供给方接入，已由两份 PR 修复。[链接](https://github.com/anomalyco/opencode/issues/70205)
6. **#70857 [OPEN] Go 模型 API `go.training: true` 与文档矛盾**— Muse Ember 1.1 Free 的 API 标记 `go.training: true` / `go.zdr: false`，文档却相反；另有三款模型在 2026-12-14 被翻转。涉及数据训练与零留存承诺，信任度影响大。[链接](https://github.com/anomalyco/opencode/issues/70857)
7. **#67681 [OPEN] 桌面端 Inbox 布局下侧边面板永不打开**（macOS，👍7）— 会话头部的 review/toggle 控件失效，影响 Inbox 主打布局。[链接](https://github.com/anomalyco/opencode/issues/67681)
8. **#68877 [CLOSED] 设置 → Models → Manage models 触发渲染进程崩溃**（macOS）— 报 `Error: Local context must be used within a context provider`，模型管理入口不可用，已关闭。[链接](https://github.com/anomalyco/opencode/issues/68877)
9. **#54654 [OPEN] `opencode plugin list` 冷启动首调返回空列表**（reproduced）— 与 #54192（mcp.list）、#51680（ski…）同属“冷位置竞态”，说明这类扫描竞态是系统性模式而非个例。[链接](https://github.com/anomalyco/opencode/issues/54654)
10. **#70939 [OPEN] opencode-native TypeScript 插件遇到声明式 API 错误时抛 `UnexpectedStatus: 500`**（Linux，reproduced）— 服务端返回已声明的错误却被客户端包装成 500，插件无法区分业务错误与真实故障。[链接](https://github.com/anomalyco/opencode/issues/70939)

其他值得留意：#66949（Kimi K3.1 Pro 下 goal reviewer 把自己的评审提示误读为“用户要求暂停”）、#70951（归档父会话后子代理标签仍留在顶层侧边栏）、#69299（`shell.create.before` 钩子只收到 `{ timeout }`，与 `ShellCreateBefore` 契约不符）、#70928（短窗口多行输入串行画出 “Console” 条与错误配色）。

## 4. 重要 PR 进展

1. **#70977 [OPEN] fix(tui,desktop)：不再显示免费层重置时间、不再锁死输入框**— 关闭 #70966，bot 提交，标签 `needs:title`。[链接](https://github.com/anomalyco/opencode/pull/70977)
2. **#70967 [OPEN] [contributor] fix：免费层限制不再展示 reset time**— 同一问题的贡献者版本（作者 MrMushrooooom），与 #70977 并行。[链接](https://github.com/anomalyco/opencode/pull/70967)
3. **#70208 [CLOSED] fix(core)：向 Azure 与 Vertex 发送 identity token**— 含文档更新，关闭 #70205。[链接](https://github.com/anomalyco/opencode/pull/70208)
4. **#70206 [CLOSED] fix(ai)：Azure / Google Vertex 保留调用方传入的授权信息**— 与 #70208 互补的实现路径。[链接](https://github.com/anomalyco/opencode/pull/70206)
5. **#70812 [OPEN] chore：更新 Nix 固定输出哈希**— bot 自动维护 `nix/hashes.json`。[链接](https://github.com/anomalyco/opencode/pull/70812)
6. **#70251 [OPEN] [contributor] fix(nix)：让 Nix 打包可构建可运行**— 关闭 #65583、#53210，修复 dev 分支上 Nix 构建的 CLI 无法正常运行的问题。[链接](https://github.com/anomalyco/opencode/pull/70251)
7. **#70960 [OPEN] feat(desktop)：Execute “View code” 面板改为结果优先**— 作者 neriousy，调整桌面端代码执行弹层的呈现顺序。[链接](https://github.com/anomalyco/opencode/pull/70960)
8. **#70980 [OPEN] fix(mcp)：`resources/read` 无 contents 时转述服务端错误结果**— 针对未知 URI 时 MCP 服务端的错误响应未被透传问题。[链接](https://github.com/anomalyco/opencode/pull/70980)
9. **#70979 [OPEN] fix(tui)：保留 text 节点 id 以支持宿主机滚动定位**— `render.ts` 序列化 text 节点时丢弃 id，导致主机端无法跳转（关闭 #70882）。[链接](https://github.com/anomalyco/opencode/pull/70979)
10. **#67348 [OPEN] fix：保留压缩簿记与未回答的提问**— 修复自动压缩的中断处理路径，保证较新的未回答提问不丢失。[链接](https://github.com/anomalyco/opencode/pull/67348)

桌面端重构线同步推进：#70976、#70978（延续 #70933 的 outline 化）、#70969（消除 5 处响应式刷漏，此前会触发整块侧边栏/时间戳重算）、#70971（升级 `anomalyco/rune` pin 至 `a909a3784f`，消除未变帧重绘唤醒泄漏）、#70973（宽窗口 Home 项目列补上“All projects”）。

## 5. 功能需求趋势

- **订阅与模型价格/能力配置**：#70376 请求以 Go 订阅价格提供 `openai/gpt-6.3-astra` 与 `claude-fable-5.2` 的 `xhigh` 档（已关闭）；#70857 关注免费模型的训练与零留存声明一致性。
- **桌面端可配置性与项目组织**：#43088 希望 App 的 prompt 快捷键可配置（👍23，长期需求）；#66491 请求恢复带“Add project”的 Projects 侧边栏及项目行右键菜单（文件管理器定位、复制路径、移除）。
- **免费额度透明度**：主议题 #59387 + #70966 + #70807 构成一组，指向同一诉求——把“限流/重置”表达得更可预期。
- **插件与 SDK 契约一致性**：#69299、#70939 反映 V2 插件与 TS SDK 的错误语义/事件契约仍需对齐。
- **跨平台稳定性**：WSL 剪贴板（#65913，已关闭）、Windows 免费层、Linux 服务死锁、macOS 桌面崩溃均在本周内出现。

## 6. 开发者关注点

- **免费层体验是第一痛点**，且问题带有迷惑性：由于 `Retry-After` 抖动，用户看到的“重置时间”每次都不一样，难判断到底是额度、限流还是故障。
- **服务端与网络层的“静默失败”模式反复出现**：`serve --service` 死锁后不崩不退；MCP `resources/read` 错误未透传；TS 插件收到的声明式错误被改成 500；identity token 在特定供给方被丢弃——共同点是错误信息在层间丢失。
- **冷启动竞态是系统性问题**：#54654 明确指出与 mcp.list、ski… 同源，建议按模式而非逐案修复。
- **本地化质量待把关**：#51868 指出简体中文目录存在机翻错误（如 “壳牌”“出口”“个贝壳”），且 1828 个基础 key 中有 93 个缺中文条目并回退英文。
- **V2 迁移契约需收紧**：#69299 显示 V1→V2 迁移指南与 `ShellCreateBefore` 类型定义同实际运行时行为不一致，会直接破坏插件作者的预期。
- **Nix 用户被长期忽略**：#70251 一次性关闭两个历史 issue，说明 Nix 构建链路长期落后于 dev 分支。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报（2026-12-14）

> 数据来源：github.com/badlogic/pi-mono（earendil-works/pi）
> 统计窗口：过去 24 小时。Issues 共 50 条更新（展示评论最多的 20 条），PR 共 30 条更新（展示评论最多的 15 条）。

---

## 1. 今日速览

今天没有新的 Release，但社区热度集中在**连接可靠性问题**上：`openai-codex` 的 TUI 卡死问题（#4945）累计 88 条评论、35 个 👍，仍是全仓最活跃的 issue；同时，`google-ai-ultra` 的 prompt cache 命中率只有约 46%（#12965，P0）等缓存与配额问题也持续发酵。在 PR 方面，`p4` 的 HTML pages 功能分 5 期推进，已接近收尾；当天还有一批 coding-agent 的修复 PR，涉及模型运行时刷新、设置变更导致流式输出丢失和输出文件清理。此外，多个 bug issue 在当天被关闭，说明修复提交的进度较快。

---

## 2. 版本发布

过去 24 小时**没有新版本发布**。

---

## 3. 社区热点 Issues（10 条）

| # | 议题 | 状态 | 为什么值得关注 | 社区反应 |
|---|---|---|---|---|
| [#4945](https://github.com/earendil-works/pi/issues/4945) | `openai-codex` 连接可靠性问题：交互式 TUI 卡在 `Working...`，没有流式输出、没有工具调用，也没有可见错误，只能按 Esc 中止 | OPEN / inprogress | 这是使用主路径模型时最影响体验的故障，恢复手段只有中止当前轮次 | **88 条评论、35 个 👍**，为全仓最高，是当前最优先的稳定性问题 |
| [#12965](https://github.com/earendil-works/pi/issues/12965) | `google-ai-ultra` / `gemini-4-neon` 在单账号会话中频繁出现 0% 的 prompt cache 命中，整体命中率只有约 46% | OPEN / **prio:p0** | 缓存未命中会直接影响成本与响应延迟，并且已被标为 P0 | 9 条评论，官方标 `inprogress`、`prio:p0` |
| [#9129](https://github.com/earendil-works/pi/issues/9129) | Windows 上 bash 命令超时后，`taskkill /F /T` 无法清除 Git for Windows（MSYS2）bash 的管道进程，导致进程孤儿化 | OPEN / bug | 这是长期存在的跨平台进程管理缺陷，已经持续 3 个多月 | 7 条评论，讨论仍在继续 |
| [#11692](https://github.com/earendil-works/pi/issues/11692) | RPC 进程在启动时的目录刷新阶段被停止，导致 OAuth refresh token 丢失，并报 `invalid_grant`，需要反复运行 `/login` | **CLOSED** / prio:p0 | 登录状态反复失效；P0 级别问题已经关闭，可供验证 | 6 条评论 |
| [#12471](https://github.com/earendil-works/pi/issues/12471) | Pi Durable 建议在 `CodingTools` 的系统提示词中引导模型批量发起相互独立的工具调用 | OPEN / durable | 属于提示词工程的调整，可以降低串行工具调用的延迟 | 5 条评论 |
| [#11699](https://github.com/earendil-works/pi/issues/11699) | 在 codemode 中移除内置工具的输出截断 | OPEN | codemode 的核心价值是在工具调用链上做二次处理，截断会破坏这一场景 | 4 条评论、1 个 👍 |
| [#12428](https://github.com/earendil-works/pi/issues/12428) | MCP OAuth：token 刷新失败后，每次工具调用都会重试一次，从 1.5.0 到 1.6.0 都是如此 | OPEN / bug | 认证失败会导致大量无效请求，掩盖真正的错误 | 3 条评论、1 个 👍 |
| [#12987](https://github.com/earendil-works/pi/issues/12987) | 使用 google 订阅接入 Neon 时经常返回 malformed response，且 Pi 不重试 | **CLOSED** | 上游的错误响应与本地重试策略之间的缺口 | 3 条评论 |
| [#13116](https://github.com/earendil-works/pi/issues/13116) | Codex：从 DeepSeek 切换后，残留的跨模型 thinking 块仍会把 `max_output_tokens` 压缩到 16，导致工具调用在参数中途被截断 | **CLOSED** | 这是典型的跨模型上下文兼容缺陷，离线 SDK 可以复现 | 2 条评论 |
| [#13131](https://github.com/earendil-works/pi/issues/13131) | `edit` 工具在 whitespace-only 的 oldText 未匹配时，模糊匹配会静默地把文本插入文件开头，并回报“替换成功” | **CLOSED** | 危险地静默修改文件，破坏编辑结果的可靠性 | 2 条评论 |

> 补充：同一批里的 [#13057](https://github.com/earendil-works/pi/issues/13057)，即 github-copilot 内置目录缺少 `gpt-6.3-astra`；[#13145](https://github.com/earendil-works/pi/issues/13145)，即导出的 session Models 与 `/session` 中的分模型统计不一致；[#13130](https://github.com/earendil-works/pi/issues/13130)，即 `/clone`、`/fork` 保留父会话的 prompt cache affinity。它们都属于“目录或缓存一致性”类小修，且已在当天关闭。

---

## 4. 重要 PR 进展（10 条）

| # | 变更 | 状态 | 功能 / 修复内容 |
|---|---|---|---|
| [#13146](https://github.com/earendil-works/pi/pull/13146) | `feat(p4): html-pages`（ERNDL-1815） | CLOSED | HTML pages 系列第 3/5 期：为 agent 暴露 `pi__html_pages__page__*` 工具，并将错误回传给 agent |
| [#13132](https://github.com/earendil-works/pi/pull/13132) | `feat(p4): HTML pages`（ERNDL-1642） | CLOSED | 总入口 PR，按 5 个切片逐次提交、逐个评审，功能主线 |
| [#13142](https://github.com/earendil-works/pi/pull/13142) | `feat(p4): html-pages` 安全服务与 frame 路由（ERNDL-1814） | CLOSED | 第 2/5 期：新增页面路由 `GET /x/pi.html-pages…`，实现安全地提供页面 |
| [#13148](https://github.com/earendil-works/pi/pull/13148) | `fix(p4): html-pages` 版本化 | CLOSED | 保留 v1 的 `HtmlPagesKindV1`，演进为 v2，避免已发布的 kind 就地破坏兼容 |
| [#13141](https://github.com/earendil-works/pi/pull/13141) | `feat(chord,p4)`: 路由读取请求 framer，`frame-ancestors` | CLOSED | 修复 Files 的 Page 标签和 HTML pages 被 Radius shell 中的 `frame-ancestors 'self'` CSP 拦截 |
| [#13135](https://github.com/earendil-works/pi/pull/13135) | `feat(p4)`: restore 继承首次启动配置（ERNDL-1703） | **OPEN** | 修复恢复后丢失 provider 登录、Radius 登录、SSH 主机信息和所有者浏览器会话的问题 |
| [#13136](https://github.com/earendil-works/pi/pull/13136) | `feat(p4)`: restore 用 recovery key 取回旧 vault key（ERNDL-1812） | **OPEN** | 叠加在 #13135 上，让恢复后的 Pi 能读到自身的机密信息 |
| [#13139](https://github.com/earendil-works/pi/pull/13139) | `feat(p4)`: `p4 list --json`（ERNDL-1693） | **OPEN** | 以带版本号的 JSON 输出本机上的 Pis，供 macOS 应用中的 Pi 切换器等宿主使用 |
| [#13133](https://github.com/earendil-works/pi/pull/13133) | `fix(coding-agent)`: 合并注册触发的 model-runtime 刷新 | CLOSED | 5 个注册入口都会触发完整刷新，同步的 N 次注册导致 N 轮重复刷新，现已合并 |
| [#13123](https://github.com/earendil-works/pi/pull/13123) | `fix(coding-agent)`: 修改链接/通知设置时保留实时输出 | **OPEN** | 修复在 `/settings` 中切换“Show link URLs”或“Notices”时，流式回复与运行中的工具输出会消失的问题（fixes #13122） |

> 其他值得留意：[#12757](https://github.com/earendil-works/pi/pull/12757)（OPEN，让 `/mcp` 扩展的登录界面与 CLI 对 `auth.provider` 服务器的处理保持一致）、[#13105](https://github.com/earendil-works/pi/issues/13105) 所对应的输出文件治理方向、[#13129](https://github.com/earendil-works/pi/pull/13129)（vault 迁移目标被固定为不可移动或删除）、[#13089](https://github.com/earendil-works/pi/pull/13089)（Draft，Chord 插件 watcher 在 Windows 上会误报“全部变更”）。

---

## 5. 功能需求趋势

1. **模型目录与内置 provider 的覆盖范围**：github-copilot 内置目录缺少 `gpt-6.3-astra`（#13057）；社区希望内置支持 iFlytek SparkMaaS（`spark-x2.6`、`spark-x2.6-4b`，见 #13119）。这里倾向于直接把这些模型纳入内置清单，而不依赖手动编写 `models.json`。
2. **缓存与配额效率**：google-ai-ultra 的 prompt cache 命中率低（#12965）、`/clone` 与 `/fork` 对父会话 prompt cache affinity 的继承（#13130）、`openai-codex` 的会话复用，都指向同一个目标：**降低重复前缀带来的成本与延迟**。
3. **codemode 的工具调用链能力**：要求取消内置工具的截断（#11699），本质是希望模型能在工具输出进入 agent 之前做二次处理。
4. **批量工具调用与并行调度**：Pi Durable 希望提示词层面引导模型批量发起相互独立的工具调用（#12471）。
5. **SDK 与宿主集成能力**：SDK 根入口导出 MCP host 内部实现与 `createLlamaProvider`（#13128）；让宿主控制输出文件的位置与清理（#13105），这对应 `utils/output-files.js` 目前写入 `os.tmpdir()` 且永不清理的现状。
6. **p4 / Radius 平台化功能**：首次启动导览（#13075）、Machines 卡片与 restore 流程（#13137）、HTML pages 插件（#13132 系列）、`p4 list --json` 供宿主使用（#13139）。
7. **示例扩展的重构**：plan-mode 示例积累了大量零散修补（#5940、#7919、#8503、#9653、#10333 全部 closed），社区提议改为基于 todo、questionnaire、subagent 扩展重建（#13094）。

---

## 6. 开发者关注点（痛点与高频需求）

- **认证与登录状态脆弱**：OAuth refresh token 在 RPC 进程中途停止时丢失（#11692）；MCP token 刷新失败后会在每次工具调用时重试（#12428）。
- **静默失败与可见性不足**：`openai-codex` 卡在 `Working...` 且没有错误（#4945）；malformed response 不触发重试（#12987）。
- **跨模型/跨 provider 的上下文兼容**：残留的 thinking 块会把输出 token 上限压到 16（#13116）；不同 provider 的 catalog 不一致（#13057）。
- **平台差异**：Windows 上超时的进程树无法彻底终止（#9129）；Win32 input mode 下 Backspace/Enter 不可用（#13115）；macOS 关闭终端时误报 `terminal_lost`（#13120）；Windows 上 Chord 插件 watcher 误报全部变更（#13089）。
- **文件与输出的正确性**：`edit` 模糊匹配静默写入错误内容（#13131）；`truncateHead` 在只有尾部 LF 超限时错误地报告 `truncatedBy: "lines"`（#13112）；输出文件永不清理（#13105）。
- **统计与可观测性一致性**：导出的 session Models 与 `/session` 的分模型明细不一致，usage 条目的模型被漏掉（#13145）。
- **性能细节**：同步的注册突发导致重复的 model-runtime 刷新（#13133）；在 `/settings` 中重建聊天会丢掉流式输出与运行中的工具输出（#13123）。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 · 2026-12-14

## 1. 今日速览

今日 Qwen Code 发布 v0.30.0，TypeScript SDK 与 Desktop 包同步跟进（SDK v0.1.52 捆绑 CLI 0.30.0）。Web Shell 成为当日最活跃的迭代面：主题对比度达到 WCAG 2.1 AA、重启恢复记录可持久忽略、`/recap` 卡片化、AI 标题生成等 PR 集中落地。同时，CI 失败工单仍占据 issue 讨论量的头部，Managed Agent / `qwen serve` 的架构与性能提案继续发酵。

## 2. 版本发布

- **v0.30.0**（CLI 主版本）：发布说明正文在抓取结果中为空（仅含 `qwen-release-notes:v1` 标记），暂无可用变更明细。
- **sdk-typescript v0.1.52**：捆绑 CLI 版本 0.30.0（由同分支源码构建）。数据中同时出现捆绑 0.29.10 的段落，疑为历史版本说明残留。
- **desktop v0.30.0**：随主版本发布，包含 Web Shell 冒烟测试重试与断言钉住（#20061）等变更。

## 3. 社区热点 Issues（10 条）

| Issue | 状态 | 要点与关注理由 |
|---|---|---|
| [#14724](https://github.com/QwenLM/qwen-code/issues/14724) | OPEN，730 评论 | Managed Agent gate 识别不到测试的主干 CI 失败，自 10-19 起持续跟踪，是当前关注度最高的长期工单。 |
| [#19676](https://github.com/QwenLM/qwen-code/issues/19676) | OPEN，121 评论 | `ts-file-size-ratchet.test.js` 失败：生产 TS/TSX 文件超出体积棘轮上限。 |
| [#20307](https://github.com/QwenLM/qwen-code/issues/20307) | OPEN，84 评论 | E2E `qwen-serve-session-scan-worker` 并发突发用例失败，与 serve 会话扫描 worker 相关。 |
| [#14957](https://github.com/QwenLM/qwen-code/issues/14957) | CLOSED，41 评论 | 按 commit 跟踪的 "CI 未产出任何测试结果" 类故障，今日关闭。 |
| [#15173](https://github.com/QwenLM/qwen-code/issues/15173) | OPEN，39 评论 | E2E `sandbox:docker` 分片失败，AUTOFIX 正在处理中。 |
| [#19386](https://github.com/QwenLM/qwen-code/issues/19386) | CLOSED，12 评论 | 将 Managed Agent Server 的 ACP v1 HTTP/SSE 试点与 Daemon `/acp` 协议对齐，已关闭。 |
| [#20068](https://github.com/QwenLM/qwen-code/issues/20068) | OPEN，P2 | 提案：Hosted Session 基于校验过的恢复检查点 + journal tail 做冷恢复。 |
| [#20215](https://github.com/QwenLM/qwen-code/issues/20215) | OPEN，P2 | 提案：削减 Java 控制面 ↔ Hosted Harness 通道的固定 SQL 开销。 |
| [#19476](https://github.com/QwenLM/qwen-code/issues/19476) | OPEN，P1 | 将 `qwen serve` 从 CLI 包迁出为独立包（当前其导入触达 197 个模块），行为不变。 |
| [#20439](https://github.com/QwenLM/qwen-code/issues/20439) | CLOSED，P2 | ACP `session/session/set_model` 默认覆写全局 `~/.qwen/settings.json`，污染后续独立会话——当日提出当日关闭，属高影响小缺陷。 |

补充：#20229（模型流链路主线程 CPU 削减提案，推翻此前 SSE 解析为主因的假设）与 #13184（关闭，managed 会话存储与面板投影的增长上限治理）也值得跟进。

## 4. 重要 PR 进展（10 条）

| PR | 内容 |
|---|---|
| [#20540](https://github.com/QwenLM/qwen-code/pull/20540) | CI 新增对当前 base 分支 tip 的确定性 trial-merge，覆盖全部 5 条 Linux PR lane。 |
| [#20505](https://github.com/QwenLM/qwen-code/pull/20505) | 零依赖 pre-push Git hook，离线执行 diff 范围内的文件体积守卫（生产 TS 与测试套件）。 |
| [#20539](https://github.com/QwenLM/qwen-code/pull/20539) | 仅抑制实验性 `UNDICI-EHPA` 出口代理告警，稳定 Linux 单测输出。 |
| [#20462](https://github.com/QwenLM/qwen-code/pull/20462) | Web Shell 明/暗主题修复低于 WCAG 的文本对比度（含 portal 弹窗），核心前后景组合满足 AA（≥4.5:1），并缩放次级排版。 |
| [#20432](https://github.com/QwenLM/qwen-code/pull/20432) | 对齐会话输入框外壳与欢迎页输入框；优化触摸空闲布局、命中测试与图标层级。 |
| [#20466](https://github.com/QwenLM/qwen-code/pull/20466) | 会话头部 PR 条目接入按需刷新回调（此前侧栏有、头部没有）。 |
| [#20421](https://github.com/QwenLM/qwen-code/pull/20421) | serve + Web Shell：将孤儿重启恢复行标记为被取代，并支持持久忽略，解决任务卡在恢复面板无法执行/清除的问题。 |
| [#20481](https://github.com/QwenLM/qwen-code/pull/20481) | Web Shell 支持在同一次 turn 内提问用户的同时继续工作，回答后回传给 agent。 |
| [#20398](https://github.com/QwenLM/qwen-code/pull/20398) | 修复远端 MCP 服务器 OAuth 2.1 的三处稳定性问题：被取代的交互回调立即失败、跨进程刷新锁、运行时 401 刷新。 |
| [#20495](https://github.com/QwenLM/qwen-code/pull/20495) | Daemon 0.30.0 性能优化 Slice E：降低轮询期文件系统开销与子进程抖动、git 缓存、live-state 批处理、generation 取消噪声。 |

其他：#20377（check 进程组在流内上报中断时正确清理）、#20331（全新 `general-purpose` 子代理改为延迟加载 MCP schema）、#16664（输出恢复后仍被截断时上报 `max_tokens`）、#20384（工具准备期保持加载指示器可见）、#20531（手动 `/recap` 结果改为带历史的项目符号卡片）。

## 5. 功能需求趋势

- **性能与延迟治理成为主线**：连续多条 P2 提案集中在 Daemon / managed-agent-server 的热点路径（#20068 检查点冷恢复、#20215 SQL 固定开销、#20229 模型流主线程 CPU），并配有实装 PR（#20495）。
- **Managed Agent 与 ACP 协议对齐**：#19386 关闭、#19676/#20307 的 serve/session 相关 CI 失败、#19476 把 `qwen serve` 拆包，显示架构收敛正在进行。
- **Web Shell 交互打磨**：可访问性（WCAG AA）、移动端触摸布局、会话中并行提问、恢复记录可忽略，是当日新增功能最密集的方向。
- **CI/CD 可靠性工程**：trial-merge、预推体积守卫、告警抑制等 PR 与大量 CI 失败工单相互对应，反映出社区对主干门禁噪声的集中投入。

## 6. 开发者关注点

1. **CI 失败工单长期占用噪音**：#14724 累计 730 评论、历时近两月，#15173/#15150/#15038 等均为 10 月创建并持续更新；多条标注 "Provisional"（报告生成期间 main 已前进），维护成本明显。
2. **文件体积棘轮成为日常摩擦**：#19676 失败 + #20505 pre-push 守卫，说明体积门禁已前置到本地工作流。
3. **配置副作用与状态污染**：#20439 的 `set_model` 覆写全局 `~/.qwen/settings.json` 属会话隔离问题；#20421 的孤儿恢复行卡死则涉及状态清理。
4. **AUTOFIX 延迟评审积压**：#11587、#12612、#11598、#11694、#12659 等 "Deferred review findings" 自 9 月起仍在更新，跨 PR 遗留修复缺乏收敛路径。
5. **MCP 远程连接稳定性**：OAuth 回调竞争、跨进程刷新锁、401 重试（#20398）与子代理 schema 延迟加载（#20331）是当前 MCP 体验的主要着力点。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报（2026-12-14）

> 数据来源：github.com/Hmbown/DeepSeek-TUI（重定向至 codewhale-hq/Codewhale）
> 过去 24 小时：无新 Release；Issues 更新 12 条；PR 更新 16 条

---

## 1. 今日速览

今日无新版本发布，重心落在**工具调度一致性**与**Windows 0.10.5 收尾**两条线上：`prune_context` 可发现却无法调用（#7770）、ACP 回合未执行阻塞式钩子（#7795/#7801）、子会话未继承父级工具开关（#7799），三者指向同一个“主路径有效、旁路失效”的问题族。Google AI Ultra（Connect with Gemini）的整套接入工作在今日集中关闭（#7747–#7750），同时简体中文文档重构 EPIC（#7802）与其配套 PR（#7800）正式开启。

---

## 2. 版本发布

过去 24 小时无 Release。相关铺垫：PR #7804 提交了在 Windows Server 2022 上验证 0.10.5 时发现的 Windows 修复（插件快照只读导致 `EPERM`、PowerShell 不在 PATH、Python checker）。

---

## 3. 社区热点 Issues

| # | 标题 | 状态 | 为什么值得关注 |
|---|---|---|---|
| [#7770](https://github.com/codewhale-hq/Codewhale/issues/7770) | prune_context is discoverable but never dispatchable | OPEN | 工具可被模型发现但调用必被拒，且报错提示的正是它自己建议的工具——loader 与 runner 对“已加载状态”判断不一致。`status:awaiting-release` 表示修复已就绪待发版。今日评论 3 条，为全场最热。 |
| [#7795](https://github.com/codewhale-hq/Codewhale/issues/7795) | 禁用的工具与阻塞钩子未覆盖子代理、shell 特性开关与 ACP | OPEN | 安全与策略一致性缺陷：三项“拿走工具或拦截调用”的设置在子代理、shell 特性开关和 ACP 路径上未生效。与 #7770、#7799、#7801 属同一问题族。 |
| [#7791](https://github.com/codewhale-hq/Codewhale/issues/7791) | 提升 CJK 查询的 web_search 召回 | OPEN | 中文/日文/韩文搜索可用但召回明显弱于英文，提议脚本折叠、查询变体和 CJK 专用后端路由，作者强调问题不在单个常量调参。 |
| [#7790](https://github.com/codewhale-hq/Codewhale/issues/7790) | 持久化实际执行的工具身份与请求，供重放读取 | OPEN | `tool_call_before` 钩子可在执行前改写工具调用，但改写结果无任何持久化，导致会话重放时需要反推已执行请求。 |
| [#7802](https://github.com/codewhale-hq/Codewhale/issues/7802) | EPIC(docs): 重建简体中文文档 | OPEN | 今日新开的跟踪型 EPIC。指出 `docs/zh_hans/` 自 #5482 起与英文源并行维护，已出现版本漂移、术语分裂、可读性三类问题。 |
| [#7806](https://github.com/codewhale-hq/Codewhale/issues/7806) | health digest 2026-12-14 | OPEN | 自动生成的周度健康度摘要，首要动作是排查 `main` 上 macOS fleet-worker 失败（本周唯一被观测到的问题）。 |
| [#7798](https://github.com/codewhale-hq/Codewhale/issues/7798) | security sweep 2026-12-14 | OPEN | 夜间安全扫描因 `GITHUB_CODEWHALE_SECURITY_PAT` 未配置而使用默认凭据，两个告警 feed 均无法读取——**开放告警数量是未知，不是零**。 |
| [#7805](https://github.com/codewhale-hq/Codewhale/pull/7805) 对应 [#7804](https://github.com/codewhale-hq/Codewhale/pull/7804) | — | — | 见 PR 部分 |
| [#7738](https://github.com/codewhale-hq/Codewhale/issues/7738) | health digest 2026-12-07 | CLOSED | 上一周期健康度摘要今日关闭；同时确认 `Hmbown/CodeWhale` 重定向至 `codewhale-hq/Codewhale`。 |
| [#7750](https://github.com/codewhale-hq/Codewhale/issues/7750) | 通过 Connect with Gemini 支持 Google AI Ultra 订阅 | CLOSED | 今日关闭的跟踪型议题，覆盖 CLI/TUI/Engine 的完整就绪度。 |
| [#7749](https://github.com/codewhale-hq/Codewhale/issues/7749) | 新增 Google AI Ultra 登录 UX、未付费条款提示与断开流程 | CLOSED | 与 #7750 配套，涉及用户同意、披露、过期等合规要求，今日关闭。 |
| [#7748](https://github.com/codewhale-hq/Codewhale/issues/7748) | Gemini Interactions API `createPerUserQuota` 传输与 API-key 计费围栏 | CLOSED | 在 `crates/engine` 中区分 AI Ultra 计划与 API-key 计费路径，今日关闭。 |
| [#7747](https://github.com/codewhale-hq/Codewhale/issues/7747) | OAuth：PKCE + RFC 9449 ES256 DPoP 鉴权 | CLOSED | `crates/runtime/src/oauth.rs` 中的自研 Google OAuth 2.0 流程，今日关闭。 |

> 补充：#7795 今日无评论、👍 均为 0，属于**新提交但尚未形成讨论**的条目，但安全影响面明确。

---

## 4. 重要 PR 进展

| # | 标题 | 状态 | 内容 |
|---|---|---|---|
| [#7804](https://github.com/codewhale-hq/Codewhale/pull/7804) | Windows fixes for 0.10.5 | OPEN | 三项 Windows 修复：退役内置插件快照因只读+受限权限报 `EPERM`；PowerShell 不在 PATH；Python checker。来源为 Windows Server 2022 上的 0.10.5 资格验证。 |
| [#7799](https://github.com/codewhale-hq/Codewhale/pull/7799) | 子会话保留父级工具控制 | OPEN | 子会话继承父级 feature 与工具开关：禁用 `write`/`write_file` 时两个别名一并移除；被允许写入的子会话保留双工具；`[features] shell_tool = false` 现在会移除 shell 工具。 |
| [#7801](https://github.com/codewhale-hq/Codewhale/pull/7801) | ACP 回合强制阻塞式工具钩子 | OPEN | ACP 回合规格现在会收到绑定工作区的 thread 钩子执行器，使 `tool_call_before` 能在改动文件前拒绝调用。 |
| [#7797](https://github.com/codewhale-hq/Codewhale/pull/7797) | 避免工具建议自指 | OPEN | 从模糊工具名建议中排除大小写无关的精确目录匹配——被分派策略拦截的工具不应再被推荐为自身的恢复路径。对应 #7770 类问题的体验层面修复。 |
| [#7805](https://github.com/codewhale-hq/Codewhale/pull/7805) | TUI：区分 skills 历史与目录预览 | OPEN | 将活动的父级 `skills_context` 历史与零静态 token 的 Available skills 预览分开上报；Doctor 明确声明其无实时会话历史。同步更新冻结诊断夹具与中英文内容。 |
| [#7800](https://github.com/codewhale-hq/Codewhale/pull/7800) | 中文文档覆盖桌面应用并更新 19 个页面 | OPEN | 对应 #7802 EPIC 的落地 PR，已按 @SparkofSpike 审阅意见修正四项术语（如“具名”→“已命名的”、未翻译的 `agent` 等）。作者明确标注由 AI 撰写并经另一 AI 对照英文核查，**尚无母语者审阅**。 |
| [#7761](https://github.com/codewhale-hq/Codewhale/pull/7761) | 新增内置 provider：Cysuo（词元所） | OPEN | 百度智能云运营的模型市场，广州端点通过 OpenAI 兼容 API 提供多家供应商文本模型。标注 `lang:zh`。 |
| [#7796](https://github.com/codewhale-hq/Codewhale/pull/7796) | 恢复必需的 Windows 测试检查名 | CLOSED | 发布 `protect-main` ruleset 所需的精确 `Test (windows-latest)` 上下文，复用而非替换现有的 `Sharded tests (windows-latest)` 工作流。 |
| [#7786](https://github.com/codewhale-hq/Codewhale/pull/7786) | Moonshot：按厂商路由契约门控 `tool_choice` | CLOSED | 修复 `tool_choice` 被无条件发送到所有 Moonshot 路由的问题；`strict_tool_mode` 下发 `required` 时，默认路由 `kimi-k2.7-code` 与厂商契约冲突。 |
| [#7684](https://github.com/codewhale-hq/Codewhale/pull/7684) | 依赖：升级 windows 组（2 项） | OPEN | `windows-sys` 0.61.2 → 0.101.0，属大跨度版本升级。 |

> 其余为 Dependabot 常规升级：`dtolnay/rust-toolchain` 1.100.0→1.120.0（#7773，OPEN）、配置 SHA 更新（#7683，OPEN）、`actions/checkout` 7.0.0→7.0.1（#7774，CLOSED）、`regex` 1.13.1→1.13.2（#7686，CLOSED）、`actions/setup-node` 7.1.0→7.2.0（#7772，CLOSED）。**全部 PR 的 👍 数为 0。**

---

## 5. 功能需求趋势

1. **策略执行的一致性（本期最突出）** — 工具禁用、阻塞钩子、`shell_tool` 特性开关在子代理/ACP/子会话路径上失效（#7795）；子会话未继承父级控制（#7799）；ACP 回合未执行 `tool_call_before`（#7801）。指向架构层面的“主路径 vs 旁路”双实现问题。
2. **工具可发现性与可调用性对齐** — #7770 的 error 提示自相矛盾、#7797 的自指建议、#7790 的执行前改写未持久化，共同构成“模型看到的目录 ≠ 实际能派发的工具”。
3. **可观测性与重放确定性** — #7790 要求持久化实际执行的工具身份与请求，使会话重放无需推断；#7805 要求区分 skills 历史与目录预览，避免诊断信息互相污染。
4. **多语言/本地化能力** — 两条独立线索：搜索层的 CJK 召回（#7791）与文档层的简体中文重建 EPIC（#7802 / PR #7800）。围绕中文生态的 provider 引入（#7761 Cysuo）与之呼应。
5. **模型供应商与计费边界** — Google AI Ultra 的四连号议题今日集中关闭，其中 #7748 明确提出 AI Ultra 计划与 API-key 计费之间的“严格计费围栏”；Moonshot 的 `tool_choice` 合约门控（#7786）是同一主题的另一个案例：**按厂商/按模型的契约差异化处理**正在成为 provider 层的共识要求。
6. **跨平台（Windows）质量门禁** — #7804 的 Windows 修复、#7796 恢复 `Test (windows-latest)` 必需检查、#7684 的 windows crate 升级，以及 #7806 提出的 macOS fleet-worker 失败排查，显示发布资格验证正在向平台维度细化。

---

## 6. 开发者关注点

- **错误信息误导开发者**：#7770 的核心痛点是失败提示建议了刚刚被拒绝的工具。这不是单个 bug，而是“目录中存在 ≠ 策略允许派发”的语义未在报错路径上体现。PR #7797 已从建议侧做修正，但根源在 loader/runner 的状态判断。
- **设置项的可信度**：当用户禁用 `write` 或设置 `shell_tool = false`，却仍能在子代理/ACP 中生效，会直接削弱对工具权限的整体信任。这条在 #7795 无任何评论的情况下由外部贡献者提出，值得优先回应。
- **安全扫描的“静默成功”风险**：#7798 明确指出缺失凭据导致两个告警 feed 均不可读、开放告警数“未知而非零”。这是运维可观测性上的缺口，格式本身已如实标注，但需要补上 PAT 配置。
- **AI 撰写文档的审阅责任**：PR #7800 坦承 19 个中文页面由 AI 撰写、AI 交叉核对，尚无母语者复核，并邀请直接修改。EPIC #7802 承认现状存在版本漂移与术语分裂——**机器翻译不可替代人工审校**正在成为团队明确表态的结论。
- **大跨度依赖升级的风险**：`windows-sys` 0.61.2 → 0.101.0（#7684）长期以 OPEN 状态挂起，在 Windows 修复正在集中落地的周期内（#7804、#7796），其合并时机值得关注。
- **社区响应度偏低**：本期所有 Issue/PR 的 👍 均为 0，评论数普遍在 0–3 之间，多数 PR 评论数未公开。技术判断需主要依赖内容本身而非社区共识信号。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*