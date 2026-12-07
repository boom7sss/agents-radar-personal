# AI CLI 工具社区动态日报 2026-12-07

> 生成时间: 2026-12-07 23:50 UTC | 覆盖工具: 9 个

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

# AI CLI 工具生态横向对比分析报告（2026-12-07）

## 1. 生态全景

当前 AI CLI 工具生态已从"功能竞赛"进入"可靠性与信任建设"阶段：八个工具中有六个在本期出现"静默失败"类问题（状态丢失、权限未生效、错误被掩盖），说明规模化使用后，隐式行为成为主要摩擦源。用量限额与计费透明度在四个工具中同时成为情绪最强的议题（Claude Code、Codex、OpenCode、Copilot CLI）。子代理/多 Agent 体系正从概念走向工程化，Gemini CLI、Qwen Code、OpenCode、Codex 均在补齐执行环境隔离、回合上限与可观测性。同时，企业级诉求（托管策略、沙箱强制、MCP 信任模型收紧）在 Copilot CLI、OpenCode、Gemini CLI 中明显上升。整体看，各项目处于"核心功能已成型、边界条件与运维细节待打磨"的成熟度区间。

## 2. 各工具活跃度对比

| 工具 | Release（过去 24h） | 热点 Issues | PR 更新 | 今日焦点 | 活跃度评级 |
|---|---|---|---|---|---|
| **Claude Code** | v2.1.339（Haiku 5.5 多平台接入） | 2 个 amazon.com 屏蔽 Issue 合计 221 赞、176+20 评论；#53223 指令合规 35 评论 | **0 条** | Chrome 回归屏蔽 amazon.com | 高（讨论）/ 低（代码） |
| **OpenAI Codex** | 10 个 `rust-v0.176.0-alpha.28–37`（**均无变更说明**） | #58530 Plus 限额 108 评论/135 赞；多条容量限流报告 | 50 条（展示 15 条，**全为 copyberry 机器人、状态 CLOSED**） | 订阅权益与限流体验 | 高（版本）/ 中（人工参与度不明） |
| **Gemini CLI** | v0.72.1 补丁 + v0.73.0 nightly | #22323 子代理误报成功 14 评论；#21409 generalist 挂起 8 赞 | 核心修复为主（MCP 信任、超时、凭证清理） | 子代理可靠性与可观测性 | 高（均衡） |
| **GitHub Copilot CLI** | 1.0.122 正式版 + 1.0.123-0 / -1 预发布 | #5571 GHE 更新器失败 7 评论；沙箱/MCP 认证静默失效 | **仅 1 条**（#4770，2026-09 创建） | 权限与认证子系统风险 | 中（发布活跃、PR 稀少） |
| **Kimi Code CLI** | — | — | — | **过去 24 小时无活动** | 无 |
| **OpenCode** | 无 | #59387 免费层主贴 **445 评论**；#68970 Nemotron VL 全量误拒 | 10+ 核心 PR（远程 MCP 池化、Code Mode、托管策略） | 免费层可用性 + Code Mode 基础设施 | 极高 |
| **Pi** | 无 | #10256 终端序列泄漏 27 评论；#12483 压缩死循环（P0） | 17 条（六 provider 扩展、可配置摘要模型） | 压缩机制与 Windows 可靠性 | 高 |
| **Qwen Code** | v0.29.6 + desktop + TS SDK 0.1.47 | #18258 CI 失败 **210 评论**；#19414 MCP 审批门绕过（P1） | 10 条（并发死锁、/acp 协议、性能） | Managed Agent 可靠性与性能 | 极高 |
| **DeepSeek TUI** | 无 | 3 条（**全部为机器人自动巡检**，且实际归属 codewhale-hq/Codewhale） | 0 条 | 无实质社区动态 | 无 |

> 口径说明：Issues 数为日报中列出的"热点/更新条目数"，非仓库总量；PR 数为过去 24 小时更新数。

## 3. 共同关注的功能方向

**① 用量限额与计费透明度（4 个工具）**
- Claude Code：#41502 `--wait-on-usage-limit`、#56978 会话中优雅降级，诉求为"限流可编程、可等待、可自动化"。
- Codex：#58530（108 评论/135 赞）要求 Plus 保留 High/Codex/Work 访问；#65943 在 38% 使用率下仍报容量不足。
- OpenCode：#59387 免费层主贴 445 评论；#42938 Go 套餐 100% 后 Zen 余额 $39.89 未生效。
- Copilot CLI：#5700 Linux 上 Copilot Free 无可用模型。

**② 静默失败 / 隐式状态变更（6 个工具，最普遍痛点）**
- Claude Code：#85603 TUI 输入静默丢弃、#82311 Bash cwd 泄漏、#79859 Skill 参数替换破坏字面金额。
- Gemini CLI：#22323 子代理 MAX_TURNS 误报 `status: "success"`。
- OpenCode：#68704 子代理静默回退默认模型推高成本、#55378 纯 reasoning 回合静默结束。
- Copilot CLI：#5615 沙箱与 `disabledSkills` 在 SDK 会话中静默失效、#5436 403 被掩盖为认证失败。
- Qwen Code：#19435 流式增量被误读导致文本静默丢失、#19192 WebShell 误报失败。
- Pi：#11055 钩子抛错后请求仍会发出。

**③ 子代理 / 多 Agent 体系成熟化（4 个工具）**
- Gemini CLI：#22598 轨迹分享、#22601 评测、#21968 能力发现、#22267 配置继承。
- Qwen Code：v0.29.6 引入编译期校验 `maxTurns`；#18795 Agent-Team 队友收不到 MCP 工具。
- Codex：#66257 父 Agent 限制子执行环境、#61773 精确线程唤醒 API（第三方 Synloq 提出）。
- OpenCode：#68704 子代理模型选择可见性。

**④ MCP 信任模型与安全边界收紧（4 个工具）**
- Gemini CLI：#30669 服务器级 trust 改为按首次逐项授权；#22672 抑制危险 git 操作。
- Copilot CLI：#5651 远程 MCP OAuth 凭据反复丢失（每天重登 5 次以上）。
- OpenCode：#52237 远程 MCP 一次失败后永久不重试；#68977 池化远程 MCP。
- Qwen Code：#19414 项目级 subagent 经 `mcpServers` 绕过审批门（P1）。

**⑤ 性能与资源占用（3 个工具，均为量化反馈）**
- Qwen Code：#19315 SQL 减少 12.6%、#19401 3.2 秒停顿/+903 MB RSS、#19402 RSS +808 MB。
- Pi：#12899 428 MB/513 次压缩会话卡顿；#12242 摘要 9 次压缩从 17k 膨胀至 164k 字符。
- Codex：#35659 Computer Use 会话结束后 ScreenCaptureKit 流仍以约 56 FPS 运行。

**⑥ 跨平台一致性（4 个工具，Windows 集中）**
- Copilot CLI：#5586 Windows UNC 路径被误拒、#5095 长路径。
- Pi：#12749 MCP stdio 子进程不回收、#11854 进程树回收。
- Qwen Code：#19267 Windows monitor 输出、#18891 非拉丁键盘快捷键失效。
- Codex：Windows 端 Dots 入口丢失（#62673）、提权应用输入拦截（#45388）。

## 4. 差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 技术路线特征 |
|---|---|---|---|
| **Claude Code** | 云平台模型接入（Bedrock/Vertex/Foundry）、浏览器自动化（Chrome）、沙箱与 worktree | 企业内受控环境开发者、需要多平台模型 | 依赖 Issue 讨论驱动，**本期 PR 为 0**，透明度低 |
| **Codex** | 桌面 App + Computer Use + Dots、SDK、app-server | 桌面生产力用户、多设备工作流 | 高频 alpha 发版（10 个/日）但**无变更说明**；PR 由 copyberry 机器人批量提交，人工参与度不可辨 |
| **Gemini CLI** | 子代理体系、Browser Agent、AST 感知代码理解、零依赖沙箱 | 关注扩展性与代码库理解的开发者 | 明确的路线图化（Sprint、EPIC 编号），cherry-pick 补丁发布，工程纪律较强 |
| **Copilot CLI** | 企业沙箱强制策略、SDK 扩展、程序化工具调用、Session Log Viewer | GitHub 企业用户、GHE.com、扩展开发者 | 破坏性变更沟通不足（SDK 包重命名无别名、transcript 移除无 opt-in） |
| **OpenCode** | 免费层引流、Code Mode（REPL/globalThis 隔离）、远程 MCP 池化、托管策略 | 免费/个人用户 + 企业管控 | 2000+ 行级别的核心 PR 日更，基础设施演进最激进；V1→V2 迁移期存储层问题突出 |
| **Pi** | 本地 + 云 provider 并行（llama.cpp、DeepInfra 等六家）、压缩机制、扩展 API | 自托管与本地模型用户、扩展作者 | 社区 PR 主导（mitsuhiko 等），no-action 关闭策略引发并发安全议题留存 |
| **Qwen Code** | Managed Agent / Hosted Harness 服务端、TypeScript SDK、/acp 协议 | IDE/ACP 集成方、托管 Agent 使用者 | **唯一以可量化性能指标驱动 Issue 的工具**（SQL 数、RSS、停顿秒数）；Rust 加速路径 |
| **DeepSeek TUI** | —（本期无实质动态） | — | 仅自动化健康巡检；仓库重定向至 codewhale-hq/Codewhale，追踪需注意 |

## 5. 社区热度与成熟度

**社区热度（按本期讨论强度）**
- **第一梯队**：OpenCode（#59387 单贴 445 评论）、Qwen Code（CI Issue 210 评论 + 密集 P1/P2）、Claude Code（Chrome 回归双 Issue 221 赞）、Codex（#58530 135 赞）。
- **第二梯队**：Gemini CLI（多 P1 子代理议题，点赞分散）、Pi（27 评论回归 + 高赞 TUI 复制议题）。
- **第三梯队**：Copilot CLI（评论数普遍个位数，但问题指向性强）、DeepSeek TUI（仅机器人巡检）、Kimi Code CLI（无活动）。

**成熟度判断**
- **快速迭代期**：Codex（日发 10 alpha）、OpenCode（核心 PR 日更、V2 迁移未完成）、Pi（扩展 API 与 p4 迁移并行）。
- **工程纪律期**：Gemini CLI（cherry-pick 补丁、路线图化 Issue）、Qwen Code（版本+SDK+桌面同步发版、量化性能跟踪）。
- **信任修复期**：Copilot CLI（权限/认证子系统问题集中，破坏性变更沟通不足）、Claude Code（讨论活跃但 PR 停滞，回归问题依赖版本发布修复）。
- **数据不足以评估**：DeepSeek TUI、Kimi Code CLI。

**值得注意的反差**：Codex 版本发布最频繁但说明全为占位、PR 全为机器人批量提交，属"自动化程度高、人工信号稀薄"的形态；Claude Code 讨论最热但 PR 为 0，属"社区反馈驱动、改动集中于官方"的形态。

## 6. 值得关注的趋势信号

**① "失败要可见"正在成为事实标准**
六个工具的同时段问题指向同一结论：静默降级（假成功、回退默认模型、错误藏在 HTTP 200 流、403 伪装成认证失败）比直接报错更伤信任。**对开发者的参考价值**：在自动化流水线中接入 CLI 时，不应仅依赖退出码与 `status` 字段，需额外校验实际产出（如 Gemini CLI #22323 的子代理假成功），并在升级前用小样本验证。

**② 限流应可编程，而非阻塞交互**
Claude Code `--wait-on-usage-limit`、Codex 300 秒以上不可解释重试、OpenCode 免费层排障主贴，共同表明限流的设计对象正从"单次交互"转向"自动化编排"。**参考价值**：为长任务设计重试与降级路径时，应假定配额是外部可变量；当前多数工具未提供编程式恢复钩子。

**③ 多 Agent 的安全边界正从"模型行为"转向"配置信任"**
Qwen Code 项目级 `.qwen/agents/*.md` 可绕过 MCP 审批（P1）、Gemini CLI 服务器级 trust 改为逐项授权、Copilot CLI 沙箱静默失效，说明风险面已移至本地配置与信任继承。**参考价值**：审查仓库内提交的 agent 配置文件应与审查代码同等对待；跨工具统一的是"配置即权限"这一心智模型。

**④ 回归问题的版本归属与发布说明质量成为成熟度分水岭**
Pi #10256（0.87.1 正常 / 0.99.x 出错）、Copilot CLI #5586（1.0.114 对 1.0.108 回归）、Codex #47756（MCP OAuth 0.156.1 回归）、OpenCode #55378（因归属 V1 被关闭、在 V2 重现）。**参考价值**：升级前核对 MCP 相关配置与已知回归清单；对关键工作流保留可回退的上一版本。

**⑤ 性能问题开始附带可复现指标，运维成本显性化**
Qwen Code 的 SQL 语句数/RSS/停顿秒数、Pi 的 428 MB 会话与 164k 字符摘要、Codex 的 GPU 占用，表明长会话与大规模 transcript 已成为真实瓶颈，而非理论风险。**参考价值**：为长期会话规划存储与索引策略，关注各工具的压缩/导出机制是否可控（Pi #7602 可配置摘要模型即为正向信号）。

**⑥ 发布渠道信息密度下降值得警惕**
Codex 十个 alpha 版本无任何变更说明、Copilot CLI 破坏性变更无迁移说明，使社区被迫以 Issue 反向推断变更。**参考价值**：对依赖这些工具的内部平台，建议以固定版本 + 自建冒烟测试取代"跟最新"，降低不可见变更带来的风险。

---
*本报告严格基于所提供的 2026-12-07 各工具日报数据整理，未引入外部信息。评论数、点赞数、PR 状态均沿用原文口径；Codex PR 评论数与 Gemini CLI PR 评论数原文缺失或为 undefined，相应部分未做量化比较。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告（数据截止 2026-12-07）

> 说明：本次 PR 数据的评论数字段均为 `undefined`（源数据缺失），因此“热门”只能依据源数据中的排序位置判断，无法给出具体评论数。所有条目状态均来自源数据。

## 1. 热门 Skills 排行

| # | Skill / PR | 功能 | 讨论热点 | 状态 |
|---|---|---|---|---|
| 1 | [PR #1742](https://github.com/anthropics/skills/pull/1742) mcp-builder 修复 | 适配 `mcp>=2` 中 `streamable_http_client` 重命名与自定义 header 配置 | 依赖库 API 破坏性变更导致工具失效 | OPEN |
| 2 | [PR #1298](https://github.com/anthropics/skills/pull/1298) skill-creator 修复 | 隔离 trigger 评测，修复 Windows 子进程与运行时失败处理 | 评测误报、跨平台兼容性 | OPEN |
| 3 | [PR #1245](https://github.com/anthropics/skills/pull/1245) notion-spec-to-implementation + quantitative-resume-auditor | 将 Notion 规格转为可执行任务；简历量化审计 | 产品/技术规格落地工作流 | OPEN |
| 4 | [PR #1980](https://github.com/anthropics/skills/pull/1980) webapp-testing 安全修复 | 移除 `with_server.py` 中的 `shell=True` | 命令注入风险 | OPEN |
| 5 | [PR #1792](https://github.com/anthropics/skills/pull/1792) docx 修复 | LibreOffice 超时正确报错，并校验输出无修订标记 | 静默失败导致错误成功报告 | OPEN |
| 6 | [PR #525](https://github.com/anthropics/skills/pull/525) pyxel | Python 复古游戏开发、无头输入测试与帧检查 | 游戏开发场景的 Skills 覆盖 | OPEN |
| 7 | [PR #514](https://github.com/anthropics/skills/pull/514) document-typography | 检测孤行、寡段、编号错位等排版问题 | AI 生成文档的排版质量控制 | OPEN |
| 8 | [PR #2108](https://github.com/anthropics/skills/pull/2108) 文档状态说明 | 澄清 document skills 的快照与同步关系 | 仓库定位与版本同步透明度 | OPEN |

## 2. 社区需求趋势（来自 Issues）

- **信任与安全边界**：[Issue #492](https://github.com/anthropics/skills/issues/492)（46 评论）指出社区 Skill 以 `anthropic/` 命名空间分发，存在冒充官方、诱导授权的问题，是讨论最集中的议题。
- **组织级分发与协作**：[Issue #228](https://github.com/anthropics/skills/issues/228) 希望支持组织内共享 Skill 库，取代手动下载 `.skill` 文件并通过 Slack 传递。
- **评测与触发可靠性**：[Issue #556](https://github.com/anthropics/skills/issues/556)、[Issue #1352](https://github.com/anthropics/skills/issues/1352) 反映 `run_eval.py` 触发率为零及多 worker 下 UUID 错配，说明社区核心关心“Skill 是否被正确调用”。
- **上下文与 token 效率**：[Issue #1487](https://github.com/anthropics/skills/issues/1487) 指出 `claude-api` 单次注入约 156k tokens；[Issue #2064](https://github.com/anthropics/skills/issues/2064) 指出 description 未说明使用时机。这两条都指向 Skill 描述与加载策略。
- **Skill 编写质量**：[Issue #202](https://github.com/anthropics/skills/issues/202)（已关闭）批评 skill-creator 像文档而非可执行指令，token 效率低。
- **跨平台稳定性**：[Issue #1120](https://github.com/anthropics/skills/issues/1120)（Windows 上 `AF_UNIX` 崩溃）、[Issue #2018](https://github.com/anthropics/skills/issues/2018)（docx 输出非法 XML）。
- **新方向提案**：[Issue #1329](https://github.com/anthropics/skills/issues/1329) 的 compact-memory、[Issue #1385](https://github.com/anthropics/skills/issues/1385) 的推理质量门控流水线、[Issue #412](https://github.com/anthropics/skills/issues/412) 的 agent-governance（已关闭）。

总体看，社区需求已从“多加功能”转向**分发治理、评测可信度、上下文成本与跨平台健壮性**。

## 3. 高潜力待合并 Skills

以下 PR 状态均为 **OPEN**；这些 PR 有明确关联 Issue、影响面清晰，属于修复类，落地阻力较低：

- [PR #1742](https://github.com/anthropics/skills/pull/1742) — mcp-builder 适配 `mcp>=2`，修复 #1668；作者另有 [PR #1681](https://github.com/anthropics/skills/pull/1681) 修复 skill-creator 直接执行问题，同一作者连续提交，维护意愿强。
- [PR #1975](https://github.com/anthropics/skills/pull/1975) — 参数校验前置，修复 #1809，改动范围小。
- [PR #1977](https://github.com/anthropics/skills/pull/1977) — `wrapAround()` 取模修复，修复 #1897；[PR #1976](https://github.com/anthropics/skills/pull/1976) 修复 #1891，同一作者三连修复。
- [PR #2019](https://github.com/anthropics/skills/pull/2019) — xlsx 外部链接误判修复，修复 #2013。
- [PR #1997](https://github.com/anthropics/skills/pull/1997) — YAML frontmatter 解析修正，直接影响评测与描述优化结果。
- [PR #1730](https://github.com/anthropics/skills/pull/1730) — 替换 academy-guide 失效链接，已用 `curl` 验证 200。

新增 Skill 类 PR（#525 pyxel、#514 document-typography、#1703 md2video-audio、#1771 proofcore-contract-auditor、#1615 scnet-hpc）功能完整但多为单人提案，评论数缺失，落地不确定性较高。

## 4. Skills 生态洞察

**当前社区最集中的诉求是让 Skills “可信且可控”：命名空间与授权边界可信、触发与评测结果可信、上下文开销可控，并能在各平台稳定运行，功能新增已退居其次。**

---

# Claude Code 社区动态日报（2026-12-07）

## 1. 今日速览

今日社区焦点是 Claude in Chrome 自 2026-12-05 起屏蔽 amazon.com 的严重回归问题：两个相关 Issue 合计获得 221 个点赞，引发广泛关注。同时，安全与架构类长期问题持续发酵，其中 CLAUDE.md/AGENTS.md 指令合规性无法强制这一 Issue 已积累 35 条评论。今日无新增 PR；版本发布方面新增了 Haiku 5.5 的模型端点支持。

## 2. 版本发布

**v2.1.339**
- 在 Bedrock、Vertex 和 Foundry 上，`/model` 新增 Haiku 5.5 支持。
- 当对话在与其起始账户或组织不同的账户或组织上继续时，终端会弹出提示，并提供退出、切换登录、在副本中继续三个选项。
- 部分提示项（原文截断，仅见 “don't ask again” 选项）新增“不再询问”选择。

## 3. 社区热点 Issues（Top 10）

1. **#114233 [OPEN] Claude in Chrome 屏蔽全部 amazon.com**（176 评论 / 👍201）— 2026-12-05 起所有 amazon.com 地址均报"安全限制"，12-04 尚正常。今日讨论量最大的回归问题，影响 Amazon Ads、KDP 报表和商品页等实际业务场景。[链接](https://github.com/anthropics/claude-code/issues/114233)

2. **#114273 [OPEN] 同类 amazon.com 屏蔽问题（macOS）**（20 评论 / 👍31）— 同一现象的另一份报告，并指出同一 Chrome 配置下 walmart.com 及其他零售站点不受影响，有助于定位屏蔽范围。[链接](https://github.com/anthropics/claude-code/issues/114273)

3. **#53223 [OPEN] CLAUDE.md/AGENTS.md 指令合规"架构上无法强制"**（35 评论 / 👍5，自 2026-04 持续）— 作者列举安全后果并称有 10+ 独立报告。这是触及核心安全模型的结构性问题，值得长期跟踪。[链接](https://github.com/anthropics/claude-code/issues/53223)

4. **#86069 [CLOSED] Windows/MSIX 跨会话消息未提交**（42 评论）— 消息进入目标 composer 但从不发送，导致会话无响应；现已关闭，说明已处理。[链接](https://github.com/anthropics/claude-code/issues/86069)

5. **#85603 [CLOSED] TUI 中途输入被静默丢弃**（29 评论）— 交互式 TUI 在回合结束时丢弃排队输入；已关闭。[链接](https://github.com/anthropics/claude-code/issues/85603)

6. **#41502 [OPEN] 请求 `--wait-on-usage-limit` 标志**（21 评论 / 👍5）— 远程控制会话遇到用量上限时，本地终端弹出不可关闭的提示，会无限期阻塞会话。与下方 #56978、#55945 构成同一痛点集群。[链接](https://github.com/anthropics/claude-code/issues/41502)

7. **#56978 [OPEN] 会话中途触达用量上限的优雅处理**（19 评论 / 👍3）— Max 计划 + Opus 1M 上下文下，429 错误直接锁死会话。[链接](https://github.com/anthropics/claude-code/issues/56978)

8. **#102874 [OPEN] Routines API 对活跃 Project 返回 403"项目已暂停"**（14 评论 / 👍13）— 自动化编排可靠性问题，影响 Project 定时任务。[链接](https://github.com/anthropics/claude-code/issues/102874)

9. **#78818 [OPEN] 沙箱在 linked worktree 中固化 `.git/config.lock`**（12 评论 / 👍4，已标记 reproduced）— 阻塞 git config 写入，影响使用 worktree 的开发者工作流。[链接](https://github.com/anthropics/claude-code/issues/78818)

10. **#52477 [OPEN] 模型覆盖用户记忆中明确指定的代词**（21 评论 / 👍7）— 模型行为与记忆字段优先级问题，涉及 `area:model` 与 `memory`。[链接](https://github.com/anthropics/claude-code/issues/52477)

**其他值得留意**：#111239（Desktop 活动面板无法固定，👍17）、#79859（Skill 工具对 SKILL.md 正文做 `$N` 位置替换，破坏字面金额）、#82311（Bash 工具共享 shell 的 cwd 静默泄漏）。

## 4. 重要 PR 进展

今日过去 24 小时内**无更新的 Pull Request**（共 0 条），社区改动仍以 Issue 讨论形式呈现。

## 5. 功能需求趋势

- **用量上限与配额体验**：#41502（wait-on-usage-limit）、#56978（会话中优雅降级）、#55945（tokens 耗尽时触发 Hook 并暴露恢复时间）三项需求指向同一方向：用量限流应可编程、可等待、可被自动化处理，而非阻塞交互。
- **TUI/UI 可配置性与安全性细节**：#55915（周起始日周一的 heatmap）、#55854（权限提示中"否"不用数字、误触数字回退为"是"），反映国际化和误操作防护的诉求。
- **远程控制与免手操作**：#111520 请求类似 Claude App 的免提语音会话模式，#41502 关注远程控制会话的可用性，说明远程/移动端工作流关注度上升。
- **模型支持**：新版本已在三大云平台（Bedrock、Vertex、Foundry）的 `/model` 中加入 Haiku 5.5，属于"多平台模型接入"趋势的落地。

## 6. 开发者关注点

- **回归问题的时效性**：amazon.com 屏蔽仅相隔一天出现，且影响真实商业流程（广告、KDP），社区对"前一天可用、次日失效"的回归反应强烈，说明站点级策略变更需要更透明的发布说明。
- **安全边界与指令合规**：#53223 与 #90426（Claude 生成的文件名与 XFence 安全软件冲突）显示，开发者在把 Claude Code 接入受控环境时，对"AI 行为可预测、可审计"的要求很高。
- **会话状态可靠性**：从 TUI 输入丢失（#85603）、跨会话消息不提交（#86069）到 Bash cwd 泄漏（#82311）、Skill 参数替换（#79859），多个高评论问题都指向"隐式状态被静默改变"，这是当前最集中的开发者痛点。
- **工具链集成摩擦**：worktree 沙箱锁文件（#78818）、Routines API 403（#102874）说明在与 git、自动化平台等外部工具协作时仍有明显摩擦。

---
*本期基于 github.com/anthropics/claude-code 过去 24 小时内的 Release、Issue 与 PR 数据整理。*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报 · 2026-12-07

> 数据来源：github.com/openai/codex（过去 24 小时内更新的 Releases、Issues、Pull Requests）

## 1. 今日速览

今日 Codex 仓库出现 **10 个 `rust-v0.176.0-alpha.*` 预发布版本**（alpha.28–alpha.37），但 Release 说明均为占位文本，未披露具体变更。社区侧最热议题是 **Plus 订阅用量限额**（#58530，108 条评论、135 赞），同时多条 Pro/Work 用户的 **“模型容量不足”限流与长重试等待**报告持续更新。PR 方面，当日更新几乎全部由 copyberry 机器人提交（共 50 条，展示 15 条），覆盖 SDK 解耦、子 Agent 执行环境隔离、Guardian 审核指标与 TUI 修复等方向，但展示条目状态均为 **CLOSED**。

## 2. 版本发布

过去 24 小时发布 `rust-v0.176.0-alpha.28` 至 `rust-v0.176.0-alpha.37` 共 10 个 alpha 版本。

- 说明：各版本 Release 正文仅为“Release 0.176.0-alpha.XX”，**未包含变更日志或功能说明**，无法据此判断具体更新内容。建议关注后续正式版本或对应 PR 列表。
- 链接：[openai/codex Releases](https://github.com/openai/codex/releases)

## 3. 社区热点 Issues（10 条）

1. **#58530 [enhancement, rate-limits] December 2026 usage limits: preserve access to ChatGPT High and Codex/Work on Plus**
   - 作者 HoshizoraArchive，108 条评论 / 135 👍，是当前讨论最热烈的议题。诉求是让 Plus 用户在 2026 年 12 月用量限额调整后仍能保留对 ChatGPT High 与 Codex/Work 的访问。社区反应强烈，属于订阅权益层面的核心关切。
   - https://github.com/openai/codex/issues/58530

2. **#66251 [bug, windows-os, rate-limits, CLI, app, connectivity] Pro 500: “Selected model is at capacity” across 3 models with 307–373 s retry delays on Windows**
   - 当日新建（12-07），codex-cli 0.174.0、Pro 500 订阅、Windows x64 环境。三个模型同时报容量不足，重试等待长达 307–373 秒，反映容量与重试策略问题。
   - https://github.com/openai/codex/issues/66251

3. **#65943 [bug, rate-limits, app, connectivity] Pro 500: “Selected model is at capacity” in HTTP 200 streams with 301 to 374 s waits at 38% usage**
   - 使用率仅 38% 仍出现容量错误，且错误以 HTTP 200 流内形式返回，等待 301–374 秒。对排查限流判定逻辑有较高参考价值。
   - https://github.com/openai/codex/issues/65943

4. **#63226 [bug, rate-limits, session] [ChatGPT Web][Nov 22–23] New “A temporary limit is preventing this chat from loading” error blocks all existing chats on Pro**
   - 自 11 月 22 日起，Pro 用户打开既有会话时报临时限额错误，影响面广且持续未解决。
   - https://github.com/openai/codex/issues/63226

5. **#35659 [bug, app, computer-use, performance] Codex Computer Use leaves ScreenCaptureKit stream running at ~56 FPS, causing high WindowServer GPU on macOS**
   - Computer Use 会话结束后 ScreenCaptureKit 流仍在约 55–56 FPS 运行，导致 WindowServer GPU 占用偏高，属典型性能/资源泄漏问题（7 月创建，仍在更新）。
   - https://github.com/openai/codex/issues/35659

6. **#53560 [bug, sandbox, app] macOS desktop Work approvals immediately fail with “approval request is no longer active”**
   - macOS 桌面端 Work 的审批点击 Allow/Approve 后立即失败，而同账号在 Web 端正常，指向桌面端审批会话状态问题。
   - https://github.com/openai/codex/issues/53560

7. **#62673 [bug, windows-os, app, computer-use, dots] [Windows][Dots] Cloud computer entry missing from Dot profile after desktop app update**
   - 11 月 20 日应用更新后，Windows 桌面端 Dot 配置中的云端计算机入口消失，影响 Dots 功能可用性。
   - https://github.com/openai/codex/issues/62673

8. **#21803 [enhancement, app, session] Cross-device sync for Codex Projects and Chats**
   - 15 条评论 / 67 👍，请求同一账号下 Projects 与 Chats 的跨设备同步。热度高，反映多设备工作流需求。
   - https://github.com/openai/codex/issues/21803

9. **#61773 [enhancement, app, subagent, app-server] Authenticated exact-thread wake-up API for Codex Desktop threads**
   - 来自开源多 Agent 中继项目 Synloq 的实践需求：希望为 Desktop 线程提供带鉴权的精确唤醒 API，用于角色间消息投递。体现第三方生态对可编程接口的诉求。
   - https://github.com/openai/codex/issues/61773

10. **#47756 [bug, windows-os, auth, mcp, CLI] [MCP OAuth][Windows] Codex CLI 0.156.1 fails reading 401 metadata challenge**
    - 同一 MCP 服务器与配置下，0.155.0 正常而 0.156.1 无法解析 401 元数据挑战，属于明确的 CLI 版本回归，对 MCP 接入方影响直接。
    - https://github.com/openai/codex/issues/47756

> 其他值得留意：#63627（Xcode MCP `server/discover` 回归，已 CLOSED）、#45388（Windows 提权应用下 Computer Use 输入被拦截）、#63053（安全提示阻断授权应用开发）。均见 [Issues](https://github.com/openai/codex/issues)。

## 4. 重要 PR 进展（10 条）

> 说明：以下 PR 均更新于 12-07，作者为 copyberry[bot]，评论数字段未提供，状态均为 **CLOSED**。

1. **#66263 Make TypeScript SDK declarations independent of the MCP SDK**
   - 已发布类型声明引用了 `@modelcontextprotocol/sdk`，但 Codex SDK 仅将其列为开发依赖，导致使用方必须自行安装。此 PR 让声明文件不再依赖 MCP SDK。
   - https://github.com/openai/codex/pull/66263

2. **#66257 Let parent agents limit child execution environments**
   - 新增可选 `environment` 限制，父 Agent 可将子任务限定在单一（或零个）执行环境中，提升多环境下的委派安全性。
   - https://github.com/openai/codex/pull/66257

3. **#66231 Bind permission replies to live requests**
   - 修复权限回复与取消请求之间的竞态：工具撤回请求后，迟到的客户端回复可能被误处理；同时处理路径无法本地化的情况。
   - https://github.com/openai/codex/pull/66231

4. **#66236 Expose caller-supplied turn IDs in app-server notifications and history**
   - 在 app-server 通知与线程历史中暴露调用方提供的 turn ID，便于客户端将 turn 与自身记录关联。
   - https://github.com/openai/codex/pull/66236

5. **#66235 Gracefully stop background terminals on Unix**
   - 清理后台终端时先发送信号而非直接杀进程组，使命令有机会执行关闭钩子。
   - https://github.com/openai/codex/pull/66235

6. **#66234 Preserve Guardian policy templates in scored reviews**
   - 配置拒绝阈值时原样透传策略模板，评分输出契约仍只要求报告 `p_deny`。
   - https://github.com/openai/codex/pull/66234

7. **#66248 Add failure reasons to Guardian shadow worker metrics**
   - 为失败计数器补充原因维度，以区分批次超时、提供方失败与序列化失败。
   - https://github.com/openai/codex/pull/66248

8. **#66247 Load platform trust roots once per local managed proxy launch**
   - 启用 TLS 拦截时，本地托管代理启动会两次读取系统信任根（上游校验与子进程 CA bundle）；此改动只读取一次。
   - https://github.com/openai/codex/pull/66247

9. **#66239 Keep TUI callbacks and pending input with their originating views**
   - 修复线程/后端切换发生在 TUI 排空回调前时，回调被错误应用到新编辑器视图的问题。
   - https://github.com/openai/codex/pull/66239

10. **#66238 Shorten Vim mode indicators in the TUI**
    - 移除 `Vim: ` 前缀（占 5 列），在 composer 底栏直接显示 `NORMAL` / `INSERT` / `REPLACE`，为其他状态项腾出空间。
    - https://github.com/openai/codex/pull/66238

（另：#66256 启动预热阶段跳过 host skill 发现；#66237 Guardian 审核跳过执行器能力探测；#66249 记录准入 turn 的访问计划选择；#66252 账号语音设置支持 `spokenLanguage` 本地化预览。）

## 5. 功能需求趋势

从本期 Issues 看，社区关注方向集中在：

- **订阅权益与用量限额**：#58530（Plus 保留 High/Codex/Work 访问）、#63226、#59428，限额政策是当前最强情绪点。
- **容量与限流体验**：#66251、#65943，错误以 HTTP 200 流返回、重试等待数百秒，指向限流判定与重试策略需优化。
- **跨设备/跨平台连续性**：#21803（Projects/Chats 同步）、#47087（本地聊天历史跨平台迁移）。
- **可编程接口与多 Agent 协作**：#61773（精确线程唤醒 API）、#58530 标签涉及 subagent/app-server，第三方生态希望以 API 方式集成 Desktop 线程。
- **桌面端 UI/会话组织**：#18778（在顶部显示运行中标签页）、#54928（Workspace Tabs 与 Work 模式指示）、#18778 获 15 👍。
- **Computer Use 稳定性与开销**：#35659（ScreenCaptureKit 流泄漏）、#45388（提权应用输入被拦截）、#62673（Dots 云端计算机入口丢失）。
- **MCP/IDE 集成**：#63627（Xcode MCP 回归，已关闭）、#47756（MCP OAuth 在 Windows 的 CLI 回归）。

## 6. 开发者关注点

- **限流与重试可解释性**：多条报告显示在低使用率下仍触发“model is at capacity”，且等待 300 秒以上、错误藏在 HTTP 200 流中，开发者难以定位与规避。
- **版本回归风险**：MCP OAuth（#47756）与 Xcode MCP（#63627）均表现为“上一版本可用、新版本失败”，建议升级前核对 MCP 相关配置。
- **平台差异明显**：Windows 端集中出现 Dots 入口丢失、提权应用输入拦截、账号切换不切换会话（#57405）等问题；macOS 端集中在审批失效与 DNS 解析失败（#56576）。
- **性能与资源占用**：Computer Use 残留采集流造成 GPU 高占用，是长时间使用桌面 Agent 的开发者需关注的隐性成本。
- **工作流连续性缺失**：跨设备同步与本地历史迁移均仍为增强请求，多机开发者目前缺少官方支持的迁移路径。
- **订阅层级影响使用**：Pro 500 与 Plus 用户均反馈额度/容量问题，Enterprise 用户则报告账号切换后会话未切换（#57405），各层级均有明确痛点。

---
*注：本期所有 alpha 版本均无变更说明；PR 评论数字段缺失，故未标注评论量。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报（2026-12-07）

## 今日速览

今日发布 v0.72.1 补丁版本（由 cherry-pick 修复 PR #30593 构成），同时 nightly 通道推进至 v0.73.0-nightly.20261207。社区讨论高度集中于 **子代理（subagent / agent）可靠性与可观测性**：MAX_TURNS 被误报为成功、generalist agent 挂起、浏览器子代理配置失效等 P1 问题持续活跃。PR 侧以核心稳定性修复为主，涵盖 MCP 工具信任、超时控制与凭证清理。

## 版本发布

- **v0.72.1**：补丁版本，将 PR #30593 的修复通过 cherry-pick 合入 release/v0.72.0 分支。对应 changelog PR：#30667。
- **v0.73.0-nightly.20261207.g8ba1fdb29**：nightly 例行构建，无详细更新说明。

## 社区热点 Issues

1. **#22323 [P1] 子代理 MAX_TURNS 恢复被报告为 GOAL 成功** — 评论 14，👍2
   `codebase_investigator` 在未做任何分析即达到回合上限时，仍返回 `status: "success"` 与 `Termination Reason: "GOAL"`，掩盖了中断。这是子代理结果可信度的根本性问题，讨论热度最高。
   https://github.com/google-gemini/gemini-cli/issues/22323

2. **#19873 [P2] 零依赖 OS 沙箱 + 执行后意图路由** — 评论 9
   主张利用 Gemini 3 模型对 bash/POSIX 工具链的原生亲和性，通过沙箱与意图路由提升工具使用效率，属于架构方向性提案。
   https://github.com/google-gemini/gemini-cli/issues/19873

3. **#21409 [P1] Generalist agent 永久挂起** — 评论 8，👍8（今日点赞最高）
   只要 CLI 委派给 generalist agent 就会无限挂起，简单如创建文件夹也会卡死，用户等待长达一小时。影响面广，社区认同度高。
   https://github.com/google-gemini/gemini-cli/issues/21409

4. **#21968 [P2] Gemini 很少主动使用 skills 与子代理** — 评论 7
   用户反馈模型仅在显式指令下才调用自定义 skills / 子代理，相关场景下不会主动触发，反映能力发现机制不足。
   https://github.com/google-gemini/gemini-cli/issues/21968

5. **#22745 [P2] 评估 AST 感知的文件读取、搜索与代码库映射** — 评论 7
   EPIC 级调研：AST 感知工具可更精确地在单次工具调用内读取方法边界，减少回合数。关联 #22746（平台侧 AST CLI 工具调研，推荐 tilth 或 glyph）。
   https://github.com/google-gemini/gemini-cli/issues/22745

6. **#22267 [P2] Browser Agent 忽略 settings.json 覆盖（如 maxTurns）** — 评论 5
   AgentRegistry 虽读取配置，但 Browser Agent 完全无视全局/项目级覆盖，配置体系一致性存疑。
   https://github.com/google-gemini/gemini-cli/issues/22267

7. **#22232 [P3] 增强 browser_agent 韧性：自动会话接管与锁恢复** — 评论 6
   当前 `BrowserManager.ts` 在持久化模式下遇到浏览器 profile 被锁时采取“快速失败”策略，建议改为自动接管。
   https://github.com/google-gemini/gemini-cli/issues/22232

8. **#22672 [P2] Agent 应阻止/抑制破坏性操作** — 评论 4
   模型在复杂 git 操作中偶尔使用 `git reset` 或 `--force`，即便存在更安全的替代方案，涉及资源维护时的安全性。
   https://github.com/google-gemini/gemini-cli/issues/22672

9. **#24246 [P2] 工具数超过 128 时触发 400 错误** — 评论 3
   （摘要正文写作“超过 400 个工具”，与标题不一致，需以原文为准。）期望模型能更智能地限制启用范围内的工具数量。
   https://github.com/google-gemini/gemini-cli/issues/24246

10. **#23571 [P2] 模型频繁在随机位置创建临时脚本** — 评论 4
    限制模型仅通过 shell 执行后，它会在多个目录生成编辑脚本，给清理工作区和干净提交带来显著开销。
    https://github.com/google-gemini/gemini-cli/issues/23571

其它值得留意：#21983（Wayland 下浏览器子代理失败，P1）、#22598（子代理轨迹应可通过 `/chat share` 查看）、#22601（子代理评测策略）。

## 重要 PR 进展

1. **#30669 MCP 服务器级信任需首次确认**（core，维护者）
   修复 #30369：服务器级 `trust: true` / `ProceedAlwaysServer` 不再对该服务器所有工具永久跳过确认，改为按首次出现逐项授权。
   https://github.com/google-gemini/gemini-cli/pull/30669

2. **#30672 Docker 默认沙箱镜像移除全局 npm/npx**（chore）
   将 `ARG INCLUDE_NPM` 默认设为 `false`，镜像仅含 Node.js 22 与捆绑的 gemini CLI，并补充 opt-in 说明。
   https://github.com/google-gemini/gemini-cli/pull/30672

3. **#30671 初始化时清理残留 projects.json 临时文件**
   修复 #30652：`gemini --version` / `--help` 等快速调用会在 `~/.gemini/` 留下零字节临时文件并持续累积。
   https://github.com/google-gemini/gemini-cli/pull/30671

4. **#30590 可配置的单次工具调用超时 `tools.callTimeout`**（P3）
   新增秒级超时（默认 0 表示禁用），到时触发 AbortSignal 并返回可恢复结果。
   https://github.com/google-gemini/gemini-cli/pull/30590

5. **#30585 `/auth signout` 清除已保存的 Gemini API Key**
   修复 #30582：登出此前只清除 OAuth 凭证，HybridToken 中的 API Key 仍残留。
   https://github.com/google-gemini/gemini-cli/pull/30585

6. **#30552 在污染检查与构建文件检查中尊重 YOLO 模式**（security）
   替代被 14 天生命周期机器人自动关闭的 #30268。
   https://github.com/google-gemini/gemini-cli/pull/30552

7. **#30587 修复超大单行后台日志尾部丢失**（P2，help wanted）
   `read_background_output` 在单行超过 64KB 读取上限时会静默返回空内容，此 PR 同时避免 UTF-8 乱码。
   https://github.com/google-gemini/gemini-cli/pull/30587

8. **#29382 为 cli_help 子代理注入运行时参考数据**（P3）
   解决 #21432：该代理此前会臆造 CLI 参数（如推荐已弃用的 `--yolo`）、遗漏快捷键或编造斜杠命令。
   https://github.com/google-gemini/gemini-cli/pull/29382

9. **#30661 支持删除短 ID 或含连字符的会话**
   修复 `--session-id` 名称短于 8 字符或前 8 字符内包含 `-` 时无法通过 `--delete-session` / `/resume` 删除的问题。
   https://github.com/google-gemini/gemini-cli/pull/30661

10. **#29822 限制 search 总匹配数并优化上下文溢出提示**（P2）
    针对 #17448 的 grep/ripgrep 上下文溢出问题，为 `total_max_matches` 增加上限并澄清提示信息。
    https://github.com/google-gemini/gemini-cli/pull/29822

另：#30415（已合并/关闭，为 web search 加时限并在中止时停止重试，对应 #29594 挂起）、#30660（非交互模式下跳过终端兼容性警告）。

## 功能需求趋势

- **子代理体系成熟化**：可观测性（#22598 轨迹分享）、评测（#22601）、错误语义（#22323）、能力发现（#21968）、仓库内示例代理（#18283）、codebase_investigator 改进（#18282）构成完整路线图（Sprint 1 见 #20195）。
- **Browser Agent 独立方向**：配置继承（#22267）、锁恢复韧性（#22232）、Wayland 兼容（#21983）。
- **AST 感知代码理解**：#22745 与 #22746 共同指向减少回合数的代码库映射能力。
- **安全与破坏性行为约束**：#22672（抑制危险 git 操作）、#30552 / #30669（MCP 信任模型收紧）。
- **执行环境与沙箱**：#19873（零依赖 OS 沙箱）、#30672（精简默认沙箱镜像）。

## 开发者关注点

- **挂起与无响应是首要痛点**：generalist agent 永久挂起（#21409）与 web search 无时限等待（#29594，已由 #30415 处理）说明“无上限等待”是反复出现的设计缺陷；`tools.callTimeout`（#30590）正是针对性举措。
- **错误状态不可信**：子代理在达到回合上限时仍报告成功（#22323），使自动化流程无法识别失败。
- **配置不一致**：Browser Agent 忽略 settings.json（#22267）、符号链接子代理不被识别（#20079），降低配置可预期性。
- **Agent 自主性调优的两面**：用户既希望模型更主动使用 skills/子代理（#21968），又希望其避免破坏性命令（#22672）和随机创建临时脚本（#23571）。
- **工作区整洁与凭证管理**等细节问题（#30671、#30585）持续被社区修复，体现日常使用体验的关注。

---
说明：本期 35 条 PR 的评论数均显示为 undefined，故 PR 部分按功能重要性与标记（priority、area）而非社区讨论热度选取。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报（2026-12-07）

## 今日速览

今日发布三个版本（1.0.122 正式版及 1.0.123 两个预发布），重点围绕会话日志查看器、技能提示预算告警、程序化工具调用开关和企业沙箱强制策略。社区侧最受关注的是 GHE.com 账号更新失败的更新器认证问题（7 条评论），同时多项涉及权限静默失效、MCP 认证凭据丢失、Windows 路径与长路径拒绝的问题持续发酵，提示权限与认证子系统仍是最集中的风险面。

## 版本发布

- **v1.0.122（2026-12-07 正式版）**：组织可仅允许在强制沙箱下使用 allow-all 模式，外部工具需单独授权；MCP 配置新增 `workspaceIndependent: true`，使合格本地 MCP 服务器工具可更快跨工作区可用；含本地会话相关改动（原文截断）。
- **v1.0.123-0**：当技能信息因超出提示预算被截断或省略时给出告警并指向 `SKILL_CHAR_BUDGET` 调整上限；`/settings` 可选择性开启程序化工具调用（默认关闭，重启后生效）。
- **v1.0.123-1**：改进 Session Log Viewer 画布，智能体可加载、检查、配置、选择和导航；修复内容过滤中止回复时“无内容返回”提示重复出现的问题，以及压缩会话中 pytest 警告与回溯被合并的问题。

## 社区热点 Issues

1. **#5571 [OPEN] GHE.com 专用登录导致更新器失败**（7 条评论）— PowerShell 环境下多个 1.0.115 版本复现，提示 "GitHub credential owner did not provide a token"。影响企业云用户升级链路，是今日讨论最热的认证问题。
   https://github.com/github/copilot-cli/issues/5571
2. **#5615 [OPEN] `sandbox` 与 `disabledSkills` 在 SDK 会话中静默失效**（2 条评论，1 👍）— 用户自设限制未被强制执行，阻塞型 `preToolUse` 钩子在超时或输出异常时 fail-open。涉及安全边界，值得优先关注。
   https://github.com/github/copilot-cli/issues/5615
3. **#5651 [OPEN] 远程 MCP 服务器反复要求重新登录**（2 条评论，`triage:needs-human`）— 持久化 OAuth 凭据不可读、缓存的 refresh grant 丢失，有用户报告每天需登录 5 次以上，影响所有 Entra ID 保护服务器。
   https://github.com/github/copilot-cli/issues/5651
4. **#5699 [OPEN] 恢复经典 transcript 作为可选项**（1 条评论，1 👍）— 1.0.120 移除后，精简 transcript 无法展示完整推理与逐次工具调用，反映可观测性回退引发的用户不满。
   https://github.com/github/copilot-cli/issues/5699
5. **#5586 [OPEN] Windows 已有 UNC 路径被内容排除误拒**（1 条评论）— 1.0.114 相对 1.0.108 的回归，预检阶段以组织内容策略为由拒绝访问，影响企业 Windows 工作流。
   https://github.com/github/copilot-cli/issues/5586
6. **#5690 [OPEN] Gemini 4 Neon 下 `additionalProperties` 映射中的数组对象损坏**（1 条评论）— 元素变为 null/false/数字，破坏 `ask_user` 的带标签选项，属于新模型兼容性问题。
   https://github.com/github/copilot-cli/issues/5690
7. **#5492 [CLOSED] 扩展 SDK 包名改为 `@microsoft/copilot-sdk` 无别名、无发布说明**（1 条评论）— 导致现有扩展 `ERR_MODULE_NOT_FOUND`，是破坏性变更沟通不足的典型案例（已关闭）。
   https://github.com/github/copilot-cli/issues/5492
8. **#5436 [CLOSED] OpenAI 兼容的 403 结构化错误被掩盖为认证失败**（1 条评论）— 未展示 `error.message`/`error.code`，增加自定义 provider 排障成本（已关闭）。
   https://github.com/github/copilot-cli/issues/5436
9. **#5701 [OPEN] 定时提示：macOS 休眠后 `/every` 停止、`/restart` 重置 `/after` 倒计时**（0 条评论）— 新建 issue，调度可靠性问题，影响自动化使用场景。
   https://github.com/github/copilot-cli/issues/5701
10. **#5700 [OPEN] Linux 上 Copilot Free 无可用模型**（0 条评论）— 策略拒绝模型但 CLI 已启用，涉及免费层与平台策略一致性。
    https://github.com/github/copilot-cli/issues/5700

## 重要 PR 进展

过去 24 小时内仅更新 1 条 PR，无法凑足 10 条，据实列出：

1. **#4770 [OPEN] 记录 WebSocket responses 的退出选项**（作者 1fanwang，创建于 2026-09-08）— 模型默认使用声明支持的 WebSocket responses 端点，当网络阻断 WebSocket 或会话因 "400 input item ID does not be..." 失败时需要退路，此 PR 补充相关文档。
   https://github.com/github/copilot-cli/pull/4770

## 功能需求趋势

- **可观测性与会话透明**：恢复经典 transcript（#5699）、按工具调用归因 token（#5695）表明用户需要更细粒度的推理、工具调用与成本视图。
- **权限与钩子精细化**：`preToolUse` 输入需包含权限类型与解析后路径（#5696），使护栏钩子能像权限系统一样分类工具调用。
- **隐私与数据保护**：可选 PII 检测，在提示与附件送达模型前识别姓名、邮箱、电话（#5698）。
- **交互方式改进**：在聊天中而非表单里提出澄清问题（#4865，2 👍）、复制历史助手回复（#5484，1 👍）。
- **多模型与 provider 兼容**：Gemini 4 Neon 参数解析（#5690）、OpenAI 兼容错误透传（#5436）。
- **企业/平台适配**：GHE.com 认证、数据驻留（#4378）、Windows UNC 与长路径（#5586、#5095）。

## 开发者关注点

- **“静默失效”最伤信任**：沙箱与禁用技能未生效、MCP 服务器被静默丢弃（#4378）、403 被伪装成认证失败，开发者反复强调配置应被强制执行且失败应明确提示。
- **认证生命周期**：GHE.com 更新器令牌缺失、远程 MCP OAuth 凭据丢失导致频繁重登，是企业与日常使用的主要阻塞点。
- **破坏性变更沟通**：SDK 包重命名无别名无说明、transcript 移除未提供 opt-in，社区呼吁更平滑的迁移路径。
- **Windows 平台回归**：UNC 路径与 256 字符长路径被误拒，影响非交互与企业环境。
- **新模型接入质量**：模型特定参数解析与传输（WebSocket）问题需更完善的兼容与回退机制。
- **自动化可靠性**：定时提示受休眠与重启影响，后台智能体与 code-mode 并发调用出现回归（#5697、#5693，均已关闭），说明并发与调度路径仍需加固。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-07

## 1. 今日速览

今日无新版本发布，但社区活跃度集中在两件事上：一是免费层（Zen Free）的可用性问题持续发酵——主贴评论已达 445 条，且新增 Nemotron VL 免费视觉模型对所有图片报"内容安全"误拒的严重问题；二是 Code Mode 与远程 MCP 的基础设施改进密集落地，多个核心 PR 同日提交，同时伴随若干会话状态、压缩与持久化的回归缺陷被复现和讨论。

## 2. 版本发布

过去 24 小时无新 Release。

## 3. 社区热点 Issues（精选 10 条）

1. **[#59387] 免费层问题主贴（445 评论，👍33）** — 免费层排障的统一入口，涵盖"Free usage exceeded""Free usage limit reached"等提示。超高评论数说明免费额度的限制与报错体验仍是最大社区焦点。
   https://github.com/anomalyco/opencode/issues/59387

2. **[#68970] 免费 Nemotron VL 拒绝所有图片（11 评论，今日创建）** — 任何图片（包括"沙滩上的猫"这类无害内容）都被"input rejected by content safety screening"拒绝，免费视觉层实际不可用。影响所有依赖免费视觉能力的用户。
   https://github.com/anomalyco/opencode/issues/68970

3. **[#42938] Go 套餐用满 100% 后 Zen 余额 $39.89 未被使用（CLOSED，12 评论）** — 开启"Use balance"仍被 12 小时封锁。该问题已关闭，但暴露了订阅与余额计费逻辑不一致的痛点。
   https://github.com/anomalyco/opencode/issues/42938

4. **[#52237] 远程 MCP 服务器一次失败后永久不重试（24 评论，👍5）** — macOS 睡眠/唤醒断开长连接后，服务长期停留在 `failed` 状态，新建会话或重启 TUI 都无法恢复，只能重启服务。对依赖远程 MCP 的团队影响较大。
   https://github.com/anomalyco/opencode/issues/52237

5. **[#55378] 仅含 reasoning 的助手回合被静默结束（[reproduced]，17 评论）** — 回合以 reasoning 结束、无文本无工具调用时，agent 直接停止，属于 OpenCode 2 上的回归（原 #49673 曾因版本归属被关闭）。
   https://github.com/anomalyco/opencode/issues/55378

6. **[#68704] 子代理缺省 model 静默回退到 provider 默认模型（CLOSED，9 评论）** — 未指定 `model:` 的子代理实际使用 `glm-5.4` 而非会话配置的 `glm-5.3-flash`，UI 与日志均无提示，导致成本上升。典型"静默行为"争议。
   https://github.com/anomalyco/opencode/issues/68704

7. **[#68981] "Missing function_call_output" 卡死会话（今日创建，4 评论）** — 切换到 Responses-API 模型（SubQ）后每次请求都 400 失败，问题与自动压缩后的工具调用历史相关，属于跨 provider 会话兼容性缺陷。
   https://github.com/anomalyco/opencode/issues/68981

8. **[#50260] 删除会话遗留 V2 之前的孤立数据行（[reproduced]，6 评论）** — 只删 `session_v2`/`session_message`，遗留 `session`/`message`/`part`/`todo` 孤儿行，UI 不可见但持续占用数据库空间。
   https://github.com/anomalyco/opencode/issues/50260

9. **[#44696] 代理环境将 `/tmp/opencode` 宣称为可写但属主为他人（[2.0, reproduced]，7 评论）** — 环境提示误导 agent 偏好该目录，在多用户主机上会直接失败。涉及代理环境契约的正确性。
   https://github.com/anomalyco/opencode/issues/44696

10. **[#68524] 移动端权限面板抢焦点导致误点"Always Allow"（CLOSED，4 评论）** — 正在输入时权限请求弹窗抢走焦点，原本要点模型选择器的点击落到"Always Allow"上，属于安全敏感的交互缺陷。
    https://github.com/anomalyco/opencode/issues/68524

> 其他值得一提：#68941（Web 端会话工作目录被外部删除后所有 location 接口 404，命令列表静默失效）、#56890（提交提示后 Home/End 键失效）、#56973（iOS 听写无识别语言设置，俄语输出拉丁转写）。

## 4. 重要 PR 进展（精选 10 条）

1. **[#68977] feat(core): 默认按池化方式管理远程 MCP 服务器** — 新功能，本地服务器的对应改造另见 #65625。与 #52237 的失败重试痛点直接相关。
   https://github.com/anomalyco/opencode/pull/68977

2. **[#68919] feat(core): 通过托管策略关闭远程访问** — 新增 `experimental.server.pair` 策略动作（deny `*`），Closes #59683，为企业场景提供禁用远程配对的管控手段。
   https://github.com/anomalyco/opencode/pull/68919

3. **[#68429] feat(server): 新增实验性会话上下文用量与原始数据端点** — 两个无状态只读 `GET` 端点，15 个文件改动（+2,798 / −5），对核心代码仅触及 compaction.ts 中 5 处 export，不改运行时行为。
   https://github.com/anomalyco/opencode/pull/68429

4. **[#68798] fix(core): 将 Code Mode 目录重建为块结构并精确更新** — 取代 #68759，关联 #64230，属 Code Mode 目录管理的重构与修复。
   https://github.com/anomalyco/opencode/pull/68798

5. **[#68978] feat(codemode): 立即溢出过大的 REPL 绑定** — 顶层超大绑定直接落盘到 `codemode_re…`（已 CLOSED），缓解 Code Mode 内存压力。
   https://github.com/anomalyco/opencode/pull/68978

6. **[#68979] feat(codemode): 为每个会话提供空的 globalThis** — 在 Code Mode REPL 中注入每会话独立的空 `globalThis` 绑定（已 CLOSED），强化会话隔离。
   https://github.com/anomalyco/opencode/pull/68979

7. **[#68959] fix(core): 依据快照而非 GC 判定 Code Mode 运行是否持有 fetch 响应** — 修复 #68958 中"脚本丢弃的响应"判定错误（已 CLOSED），涉及 Code Mode 资源生命周期。
   https://github.com/anomalyco/opencode/pull/68959

8. **[#68884] feat(cli-rs): 为 opencode-native 发布签名并附带第三方声明** — 首次 `opencode-native` 发布前的必要准备（已 CLOSED），补齐发布链的合规与签名环节。
   https://github.com/anomalyco/opencode/pull/68884

9. **[#67859] feat: 启用 Google AI Ultra 套餐登录** — 删除 `google_ai_plan` 特性开关，Google AI Ultra 登录默认开启，同步更新 providers 文档并在首页加横幅。
   https://github.com/anomalyco/opencode/pull/67859

10. **[#68061] feat(tui): 权限提示中的命令语法高亮** — Closes #54700（另见 #55486、#38526），提升用户在批准命令前的可读性，间接有助于安全审查。
    https://github.com/anomalyco/opencode/pull/68061

> 补充：#68982（消除 TUI 会话滚动测试的时序竞争，修复 Linux/Windows CI 反复出现的 flake）、#65311（断线重连后重试会话读取而非退回启动页，Closes #60839）、#66586（终端重启后上报待恢复会话，OSC 7577 协议，Closes #66462）。

## 5. 功能需求趋势

- **计费与额度透明度**：免费层限制、Go 套餐 100% 后的 12 小时封锁、Zen 余额不生效（#59387、#42938），社区要求更清晰的用量与余额联动说明。
- **代理/子代理行为的可见性**：子代理静默回退默认模型（#68704）、agent 回合静默结束（#55378），反映出对"隐式决策"的普遍不信任，倾向于显式日志与 UI 提示。
- **MCP 与会话基础设施的可靠性**：远程 MCP 失败不重试（#52237）、事件持久化无法在 CLI server 启用（#42839）、会话删除遗留数据（#50260）、压缩失败（#68897），构成"会话与连接状态管理"这一连续主题。
- **桌面 GUI 的项目管理能力**：分组项目/命名项目组（#68436、#39284）、删除项目（#65378），桌面端功能请求集中在项目列表的组织与清理。
- **TUI 可定制性与可用性**：内容区宽度/水平留白可配置（#25142，👍6）、Home/End 键行为（#56890）、权限提示语法高亮（#68061）。
- **平台本地化与移动体验**：iOS 听写识别语言（#56973）、移动端权限弹窗抢焦点（#68524）。

## 6. 开发者关注点

- **免费层的实际可用性**：主贴 445 条评论叠加 Nemotron VL 全量误拒（#68970），"免费额度 + 内容安全"的组合是当前最伤体验的问题。
- **静默失败与成本风险**：模型回退、会话卡死、命令列表静默失效（#68704、#68981、#68941）都缺少显式报错，开发者反复要求"失败要可见"。
- **持久化与数据一致性**：孤立数据行（#50260）、无法开启 `events.persist`（#42839）说明 V1→V2 迁移期的存储层仍不干净。
- **测试与 CI 稳定性**：多个 PR（#68982 等）专门处理 TUI 测试 flake，反映 CI 噪声正在消耗维护精力。
- **回归问题的版本归属**：如 #55378 所指，问题因提交到 OpenCode 1 而被关闭、在 2 上重现，版本维度的 triage 流程仍需改进。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报 · 2026-12-07

数据来源：github.com/badlogic/pi-mono（earendil-works/pi）。今日无新版本发布，过去 24 小时有 26 条 Issue、17 条 PR 更新。

## 1. 今日速览

今天最值得关注的是压缩（compaction）机制的集中爆发问题：摘要体积逐次膨胀、失败后无限重试、压缩模型不可配置，三条线索同日活跃。其次是会话并发安全——多个 Issue 指向两个 Pi 进程写入同一 session 文件会产生分叉，目前均以 no-action 关闭。Windows 平台问题（终端颜色序列泄漏、进程树/MCP 子进程无法回收）也持续积压。

## 2. 版本发布

过去 24 小时无新 Release。

## 3. 社区热点 Issues

1. **#10256 [CLOSED][bug] 终端颜色查询回复泄漏进提示词，BEL 触发外部编辑器**（27 评论，👍4）
   0.99.x 在 mintty/ConPTY 上启动时会打开外部编辑器，提示词中混入 `rgb:...` 颜色序列。0.87.1 不受影响，属明显回归。33 天内热度最高、已关闭，说明回归修复路径清晰。

2. **#12483 [OPEN][bug, prio:p0] 自动压缩失败后继续工作并无限重试**（4 评论）
   每次压缩都撞上 128k 输出上限，随后继续正常工作并立即再次触发压缩，形成死循环，需人工中断。P0 级且仍开放，是当前最严重的稳定性风险。

3. **#12242 [OPEN][bug] 压缩摘要每次更新都膨胀（9 次压缩从 17k 涨到 164k 字符）**（7 评论）
   第 9 次压缩耗时 588 秒、输出 75k token。与 #12483 相互印证：压缩成本不可控。

4. **#12807 [OPEN][untriaged] 每次 registerProvider 都触发完整 model-runtime 刷新**（4 评论）
   注册/注销 provider 与虚拟模型都会同步更新后调用 `refresh({ allowNetwork: false })`。扩展生态扩大后，反复注册 provider 的性能代价会被放大。

5. **#12749 [OPEN] Windows 上 pi 宿主被强制关闭后，MCP stdio 服务器永不回收**（3 评论）
   宿主被强杀时 `close()` 不执行，`packages/mcp` 无力清理孙进程。与 PR #11854 同属 Windows 进程生命周期问题。

6. **#12899 [CLOSED][untriaged] 长会话输入卡顿：footer 每次渲染都重算上下文用量**（2 评论）
   226k 条目、428 MB、已压缩 513 次的会话下无扩展也严重卡顿。已关闭，性能修复可期。

7. **#7885 [CLOSED] npm search 不再索引新发布的 pi-packages（8 月 4 日后无新包名）**（19 评论，👍1）
   `pi-affix-prompt` 已发布但搜索不到，gallery 疑似镜像 npm search。直接影响包生态的可见性，讨论量大。

8. **#8300 + #12266 [CLOSED][no-action] 两个进程共享同一 session 文件导致分支分叉**（各 3/6 评论）
   无 in-use 检测、无进程级锁；空闲实例以过期 `leafId` 追加条目后，resume 落到空分支。两次报告均 no-action 关闭，但风险仍在。

9. **#11055 [OPEN] pi-durable：允许 beforeRequest 拒绝请求**（3 评论，👍1）
   钩子抛错只进 `onReport`，请求仍会发出，且错误在事后才传播。扩展作者需要真正的请求拦截能力。

10. **#8019 [CLOSED][no-action] 保留硬换行与软换行语义，保证 TUI 选择复制准确**（6 评论，👍11）
    今日点赞最高。与 #11660（复制折行代码块粘贴成断裂命令）同源，说明渲染与复制路径的宽度/换行语义不一致是长期痛点。

其他值得留意：#7855（截断报错，👍8）、#12888（冷恢复后 deferred MCP 工具在首个提示中丢失）、#12893（`/scoped-models` 无法删除失效条目）。

## 4. 重要 PR 进展

1. **#11370 [OPEN] 新增 DeepInfra、Nebius、Ollama Cloud、Scaleway、SiliconFlow、StepFun 六个托管推理 provider**
   作者 mitsuhiko，叠加在 #11369 之上，基于 models.dev 的选择，是今天规模最大的功能扩展。

2. **#7602 [CLOSED] 可配置的摘要模型**（关闭 #7553）
   为压缩和分支摘要增加可选模型与思考等级，provider 错误会处理压缩上下文窗口限制。与 #12242/#12483 的压缩问题直接呼应。

3. **#12885 [OPEN] 在扩展加载时注册 editor/footer 工厂**
   消除首个 `session_start` 前内置组件的闪现，新增 `registerEditor()`/`registerFooter()` API。

4. **#12902 [OPEN] / #12754 [CLOSED] 向扩展暴露 llama client**
   扩展可自行管理 llama-server，并支持 login/logout（#12754 已关闭，#12902 为后续迭代）。

5. **#12903 [CLOSED] 无存储凭据时从 LLAMA_BASE_URL 刷新 llama.cpp 目录**
   修复仅通过 `LLAMA_BASE_URL`/`LLAMA_API_KEY` 配置（不走 `/login`）时目录不刷新的问题。

6. **#11854 [OPEN][inprogress] 在 Windows 上终止 bash 命令的整个进程树**
   `taskkill /T` 依赖父 PID，会漏掉父进程已退出的进程；该 PR 改为彻底回收。与 #12749 同向。

7. **#12895 [OPEN] Pi 的文件迁入 XDG 基础目录**
   `~/.pi/p4/<name>` 按类型迁移到 XDG 路径，附 D1–D11 设计决策。

8. **#12900 [OPEN] / #12825 [CLOSED] p4 登录与备份恢复**
   #12900 从环境变量和 pi 1.0 导入 provider 登录（内置 `p4.login-import` 插件）；#12825 在 onboarding 中从备份恢复新 Pi。

9. **#12883 [OPEN] TUI 宽度快速路径纳入制表符绘制与块元素**
   修复 #12869，将 visibleWidth 快路径从纯 ASCII 扩展到 U+2500–U+257f 与 U+2580–U+259f，带框转录行免于字素切分。

10. **#12898 [OPEN] 修复 owner link 二次访问错误回落到登录页**
    同时有 #12891/#12890 两个 Nix model catalog pin 更新（作者自述预期会与上游 nix.yml 冲突，仅为文档目的提交）。

## 5. 功能需求趋势

- **压缩机制可配置化与成本控制**：#12242、#12483、#7602 表明社区要求可调摘要模型、可控体积与重试上限。
- **模型与 provider 扩展**：#11370 一次性补齐六个托管 provider；llama.cpp 本地链路（#12902、#12903、#12754）也在完善，本地与云并行。
- **扩展 API 能力边界**：#12807、#11055、#12885 说明扩展作者需要请求拦截、加载期组件注册与更低开销的 provider 注册。
- **TUI 渲染/复制语义**：#8019、#11660、#12881（tab 与三空格换行不一致）、#12883 构成一组宽度与换行一致性问题。
- **Windows 平台可靠性**：#10256、#12749、#11854 集中在进程树回收与终端控制序列处理。
- **会话并发与存储**：#8300、#12266、#12893 涉及多进程写入安全、失效模型条目的清理。
- **MCP 生命周期**：#12749、#12888、#12901（Azure 认证刷新）指向 MCP 的连接、恢复与认证。

## 6. 开发者关注点

- **回归敏感**：#10256 明确 0.87.1 正常、0.99.x 出错，升级路径上的回归对用户信心影响大。
- **长会话性能与存储压力**：#12899 的 428 MB、513 次压缩会话显示当前会话存储规模已超出舒适区间。
- **扩展作者体验**：错误无法中止请求（#11055）、组件闪现（#12885）、provider 注册全量刷新（#12807）是三类高频摩擦。
- **进程清理**：Windows 上 bash 子进程与 MCP stdio 服务器在宿主异常退出后残留（#11854、#12749）。
- **包发现**：#7885 中 npm search 停更导致新包不可见，直接影响第三方包的采用。
- **复制粘贴可用性**：#8019 的高赞与 #11660 共存，说明 TUI 复制的换行语义亟需统一。

---
以上内容均基于提供的 GitHub Issue/PR 数据整理。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报（2026-12-07）

## 1. 今日速览

今日社区围绕 **Managed Agent / Hosted Harness** 的可靠性展开密集迭代：v0.29.6 正式版与 desktop、TypeScript SDK 同步发布，核心特性是为扩展 subagent 引入编译期校验的 `maxTurns` 上限。与此同时，一个 P1 级 MCP 安全漏洞（项目级 subagent 可绕过 MCP 审批门）被报告，另有 OpenAI 兼容流式响应丢字的 P2 Bug 被复现于 0.29.6 与 0.29.4。性能优化线继续推进，涉及 SQL 热路径、会话导出与大 transcript 重放。

## 2. 版本发布

- **v0.29.6**（正式版）：为扩展 subagent 增加编译期校验的 `maxTurns` 限制，按每 Turn 的模型轮次强制执行（#19280）；Hosted Harness 可靠性地修复了死会话持有者应即时关闭排队 prompt 的问题。
- **desktop-v0.29.6**：桌面端同步上述变更。
- **sdk-typescript-v0.1.47**：TypeScript SDK 发布，捆绑 CLI 0.29.6。
- **v0.29.6-nightly.20261207 / v0.29.5-nightly.20261206**：夜间构建，内容与 #19280 一致。

## 3. 社区热点 Issues（10 条）

1. **[#18258](https://github.com/QwenLM/qwen-code/issues/18258) [OPEN] Main CI failed: Managed Agent gate** — 210 条评论，今日最热话题。MySQL 上进程崩溃不应重复或伪造数据等故障门失败，反映托管 Agent 测试基础设施稳定性压力。
2. **[#19414](https://github.com/QwenLM/qwen-code/issues/19414) [OPEN][P1] 项目级 subagent 可经 mcpServers 绕过 MCP 审批门** — 安全类问题，`.qwen/agents/*.md` 声明的 MCP 服务器被合并进 subagent 配置后自动发现，绕过了审批。值得安全敏感的团队优先关注。
3. **[#19435](https://github.com/QwenLM/qwen-code/issues/19435) [OPEN][P2] OpenAI 兼容流式增量被误读为累积快照，文本静默丢失** — 在 0.29.6 / 0.29.4 上可复现（"1","10"," days" 返回 "10 days"），影响对接第三方 provider 的 CLI 用户。
4. **[#19232](https://github.com/QwenLM/qwen-code/issues/19232) [OPEN][P2] 停止丢失已结算的 Hosted Turn 并缩减常驻调度积压** — 26 条评论，托管 Agent 服务端核心架构议题，跟踪 #19230 的测量结果。
5. **[#19315](https://github.com/QwenLM/qwen-code/issues/19315) [OPEN][P2] 削减 Java Session Store 热路径 SQL** — 报告 2026-12-07 云上 A/B 显示每完成 Turn 的 SQL 语句减少 12.6%（4 offered Turns/s）。
6. **[#19401](https://github.com/QwenLM/qwen-code/issues/19401) [OPEN][P2] serve 评论归因 transcript 扫描性能** — 实测 3.2 秒停顿、+903 MB RSS 峰值与 >512 MiB 截断，属可量化的大规模回归。
7. **[#19402](https://github.com/QwenLM/qwen-code/issues/19402) [OPEN][P2] 大 transcript 用量回退** — 39 个文件占 35 天冷重放的 74%，RSS 增加 808 MB，并计划将 Phase 1 发现异步化。
8. **[#19162](https://github.com/QwenLM/qwen-code/issues/19162) [OPEN][P2] ACP session/new 仅通告当前模型** — `--list-models` 列出全部 provider 模型，但 `--acp` 只返回激活模型，影响 IDE/ACP 客户端多模型选择。
9. **[#19192](https://github.com/QwenLM/qwen-code/issues/19192) [OPEN][P1] WebShell 在审批先于工具结果时误判 shell 工具失败** — UI 层误报"Execution failed"，实际后置成功，影响交互可信度。
10. **[#18891](https://github.com/QwenLM/qwen-code/issues/18891) [OPEN][P2] 非拉丁键盘布局下裸字母快捷键失效** — TUI 选择列表 j/k 与 Vim 普通模式在俄语等布局下失效，涉及国际化可用性。

其他值得留意：#18795（Agent-Team 队友收不到 MCP 工具）、#18889（Python SDK 分叉会话丢失目标 ID）、#18853（MCP 结构化内容重复投递）、#19428（macOS Conversations 目录与 iCloud 同步冲突）。

## 4. 重要 PR 进展（10 条）

1. **[#19439](https://github.com/QwenLM/qwen-code/pull/19439) fix(managed-agent): 并发 Harness 回复在 MySQL 上死锁** — 通过唯一业务键定位行，仅锁定对应请求，修复循环等待。
2. **[#19396](https://github.com/QwenLM/qwen-code/pull/19396) feat(managed-agent): 对齐 /acp 传输与协议（P1）** — 统一 JSON-RPC 2.0 错误封装、会话/权限、用量与 WebSocket，堆叠于 P0 #19391。
3. **[#19450](https://github.com/QwenLM/qwen-code/pull/19450) fix(core): 修复误指向与失败的自动会话标题** — 解决长开场 prompt 下漏命名、或从无关召回记忆取标题的三个叠加缺陷。
4. **[#19416](https://github.com/QwenLM/qwen-code/pull/19416) perf(serve): 优化 HTML 会话导出并让出事件循环** — 消除数秒级事件循环停顿，同时保持导出输出与安全不变量。
5. **[#19441](https://github.com/QwenLM/qwen-code/pull/19441) fix(cli): npm 自更新时校验并重试平台原生包** — 检查暂存清单是否声明当前 OS/架构的原生可选包，npm 静默失败时在线重校验后重试一次。
6. **[#19421](https://github.com/QwenLM/qwen-code/pull/19421) perf(core): 扩展 Rust 用量重放快路径** — 支持顶层 forkedFrom 过滤与嵌套时间戳，并将 Phase-1 发现改为异步，避免整文件回退 JS。
7. **[#19426](https://github.com/QwenLM/qwen-code/pull/19426) feat(ask-user): 结构化推荐选项字段并补全 CLI i18n** — 以可选布尔 `recommended` 替换硬编码英文 "(Recommended)"，端到端贯通。
8. **[#18526](https://github.com/QwenLM/qwen-code/pull/18526) feat(extensions): 支持单存储多版本工作区扩展** — 不同工作区可安装同名扩展的不同版本，全局安装保持不变。
9. **[#19267](https://github.com/QwenLM/qwen-code/pull/19267) fix(core): Windows 上保留 monitor 输出** — Windows 改用非分离监控进程，Linux/macOS 保持原有进程组行为，取消路径不变。
10. **[#18609](https://github.com/QwenLM/qwen-code/pull/18609) feat(verify-pr): 保真变换协议与机械性阻断审查门** — 针对提取-重打包变换静默丢失、仅 root 容器运行掩盖属主代码路径等验证盲点加固。

其他：#19411（双轨 Rust 扫描器加速 PR 回填，已关闭）、#18914（无仓库工作区的绑定 PR 状态刷新）、#18139（Kimi K3 强制推理保留）、#19434（在真实通道上验证重复 Skill 批次）。

## 5. 功能需求趋势

- **性能与资源占用是压倒性主线**：大量 Issue/PR 附有具体测量（SQL 语句数、RSS 峰值、停顿秒数、冷重放占比），集中在 daemon/serve 的 transcript 扫描、会话恢复索引、HTML 导出与 usage 回放。
- **Managed Agent / Hosted Harness 可靠性与协议一致性**：死会话、已结算 Turn 丢失、调度积压、/acp 协议对齐构成一个持续演进的服务端子系统。
- **扩展与多 Agent 能力**：subagent 的 `maxTurns` 限制、工作区多版本扩展、Agent-Team 的 MCP 工具传递，显示扩展生态正在细化。
- **MCP 集成质量**：审批门绕过（安全）、结构化内容重复投递、队友工具缺失，反映 MCP 已成为安全与工具层的重点。
- **SDK 与 IDE/ACP 集成**：TypeScript SDK 持续发版，ACP 模型目录通告、Python SDK 会话分叉等问题指向第三方集成体验。
- **国际化与可访问性**：非拉丁键盘快捷键失效、CLI 文案 i18n、macOS 存储路径可配置，是较低频但明确的用户诉求。

## 6. 开发者关注点

- **正确的失败信号**：多个高优先级问题都是"静默错误"——流式文本被丢弃仍报成功、WebShell 误报失败、验证门存在盲点。开发者希望工具在出错时明确报错，而非静默降级。
- **安全边界**：项目级配置（`.qwen/agents/*.md` 的 mcpServers）被发现可绕过审批，提示本地配置与信任边界的审查需求。
- **大规模可用性**：大 transcript、大 session、长时间重放场景的内存与延迟表现是高频实测反馈来源（#19401、#19402）。
- **跨平台细节**：Windows monitor 输出、macOS iCloud 同步、非拉丁键盘布局，表明跨平台一致性仍是未竟事项。
- **CI 稳定性**：主 CI 失败类 Issue（#18258 达 210 条评论）持续占据热度，托管 Agent 测试门禁的偶发性维护成本值得团队关注。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报（2026-12-07）

## 1. 今日速览

今日无新版本发布，也无 PR 更新。过去 24 小时内仓库仅有 3 条自动化机器人（devin-ai-integration[bot]）创建的 Issue 产生更新：一条上周健康摘要已关闭，另有本周健康摘要与安全扫描两条新开 Issue。需注意：这批 Issue 实际归属 `codewhale-hq/Codewhale`（`Hmbown/CodeWhale` 重定向至该仓库），并非 `Hmbown/DeepSeek-TUI`。

## 2. 版本发布

过去 24 小时无新 Release，本节省略。

## 3. 社区热点 Issues

过去 24 小时内更新的 Issue 共 3 条，均为自动化任务生成，全部列出（不足 10 条，按实际情况呈现）：

1. **#7738 [OPEN] health digest 2026-12-07** — 本周仓库健康摘要（窗口 2026-11-30 → 2026-12-07 UTC），只读运行，未产生 PR、推送或分支变更。摘要开头提及按影响力排序的建议动作（"**Un..."，原文截断）。值得关注：这是每周例行的健康巡检入口。
   链接：codewhale-hq/Codewhale Issue #7738

2. **#7737 [OPEN] security sweep 2026-12-07** — 夜间安全扫描（2026-12-07 UTC）。因无需依赖变更而未开 PR。表格显示 "CodeQL code-scanning alerts (all open)" 分类为 "Unknown (could not read)"，即扫描告警未能读取，需人工确认。
   链接：codewhale-hq/Codewhale Issue #7737

3. **#7583 [CLOSED] health digest 2026-11-30** — 上周健康摘要（窗口 2026-11-23 → 2026-11-30 UTC），现已关闭，有 1 条评论。同样为只读运行、无代码变更。
   链接：codewhale-hq/Codewhale Issue #7583

以上三条 👍 均为 0，未见人工社区讨论；#7583 有 1 条评论（内容未提供）。

## 4. 重要 PR 进展

过去 24 小时内无 PR 更新，本节无内容可汇总。

## 5. 功能需求趋势

基于本次提供的 Issue 数据，**无法提炼出社区功能方向**：3 条 Issue 全部为自动化健康巡检/安全扫描，未包含用户功能诉求，也未见 IDE 集成、性能、新模型支持等方向的讨论。建议在后续日报中引入更长时间窗口或更多人工 Issue 数据后再做趋势分析。

## 6. 开发者关注点

同样受限于数据，仅能给出以下基于原文的观察：

- **仓库自动化运维健全**：健康摘要与安全扫描已形成每周/每夜的例行机制，且均为只读、不改动代码（符合原文 "no PRs, pushes, or branch changes were made"）。
- **CodeQL 告警状态未知**：#7737 显示开放中的 CodeQL 扫描告警"无法读取（could not read）"，这与仓库可见性或权限可能有关，值得维护者核查（原文未给出根因）。
- **仓库重定向**：`Hmbown/CodeWhale` 会重定向到 `codewhale-hq/Codewhale`，追踪动态时需注意目标仓库，避免与 `Hmbown/DeepSeek-TUI` 混淆。

---

*说明：本日报严格依据所提供数据生成；因 24 小时窗口内仅 3 条自动化 Issue 有更新，第 3、4 部分未凑满 10 条，第 5、6 部分的趋势判断受到数据限制。*

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*