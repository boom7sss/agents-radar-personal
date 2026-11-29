# AI CLI 工具社区动态日报 2026-11-29

> 生成时间: 2026-11-29 18:43 UTC | 覆盖工具: 9 个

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

# AI CLI 工具社区横向对比分析报告（2026-11-29）

## 1. 生态全景

当日九款主流 AI CLI 工具**均无新版本发布**（Qwen Code 除外，发布 v0.29.1 正式版及每日构建），社区动态以 Issue 修复收尾与安全/稳定性议题为主。**MCP 已成为贯穿所有工具的核心基础设施**，但各社区暴露的问题从"能否连接"转向"认证可靠性、上下文占用、策略执行一致性"等深层问题。**Agent 子系统的可靠性**（终止语义误报、无限挂起、产出物丢失）成为 Claude Code、Codex、Gemini CLI、OpenCode、Qwen Code 共同的痛点。与此同时，**安全边界与凭据治理**（MCP token 明文输出、审批策略被旁路、OAuth 凭据不传递）在多个工具中集中浮现，说明生态已进入从功能扩张到工程化收敛的阶段。

## 2. 各工具活跃度对比

| 工具 | Issues 更新 | PR 更新 | Release | 当日主要状态 |
|------|------------|---------|---------|------------|
| **Claude Code** | 20 条高互动（全部 CLOSED） | 10 条（1 CLOSED / 9 OPEN） | 无 | 集中关闭缺陷，PR 以仓库维护与插件工具链修复为主 |
| **OpenAI Codex** | 10 条热点 + 3 关闭 | 10 条（部分 CLOSED） | 无 | Windows 桌面端阻塞性问题为主，PR 侧重内部服务质量 |
| **Gemini CLI** | 10 条热点（P1/P2 混合） | ~15 条（多为当日新建小修复） | 无 | Agent 子系统缺陷待复测，PR 高频小型修复 |
| **GitHub Copilot CLI** | 48 条更新（17/20 带 `area:mcp`） | 无 | 无 | MCP 认证链路集中清理，多为 CLOSED |
| **Kimi Code CLI** | 无 | 无 | 无 | 过去 24 小时无活动 |
| **OpenCode** | 10 条热点 + 补充 | 10 条 | 无 | v2.4.2 发版收尾，沙盒架构与迁移问题并行 |
| **Pi** | 10 条热点（多个 OPEN） | 10 条（多为 CLOSED） | 无 | TUI 输入健壮性与压缩/缓存效率双线 |
| **Qwen Code** | 10 条热点 + 补充 | 10 条 | **v0.29.1 + nightly** | Managed Agent 调度改造，CI 失败噪音高 |
| **DeepSeek TUI** | 3 条（全部 OPEN） | 3 条（全部 OPEN） | 无 | 样本量最小，聚焦策略执行一致性安全缺陷 |

> 注：Claude Code 的"20 条高互动 Issue 全部 CLOSED"是筛选后口径；Copilot CLI 的 48 条为当日全部更新量。各源统计口径不一，表中数据仅反映当日摘要所述范围。

## 3. 共同关注的功能方向

**（1）MCP 的成熟化治理（全生态）**
- **认证可靠性**：Copilot CLI 最集中——"OAuth 成功但请求不带凭据"（#3838）、令牌停止刷新致全部提示失效（#4929）、回调端口不匹配（#4795）。
- **上下文占用**：Copilot CLI #3539（System/Tools 占 73% 上下文）、OpenCode #47721（52 张图片超 50 上限）。
- **协议演进**：Pi 落地无状态 MCP 协议 `2026-07-28`（#12479/#12652）；Gemini CLI 修复 MCP 指令注入层级（#30524）、协议版本转发（#30504）。
- **安全收窄**：Codex #31328 不再向直连 MCP 服务器暴露 turn 上下文；Qwen Code #17854/#18667 指出 MCP 信任与调用守卫缺口。

**（2）Agent 子系统的可靠性与安全边界**
- **终止语义误报**：Gemini CLI #22323（子代理达 MAX_TURNS 却报 GOAL 成功）、OpenCode #59339（`doom_loop` 无断言）。
- **挂起与生命周期**：Gemini CLI #21409（generalist agent 无限挂起）、Copilot CLI #4850（后台子代理无限运行）、OpenCode #66889（subagent 深度限制）。
- **产出物与状态丢失**：Qwen Code #18651（worktree 清理误删 gitignore 交付物）、Pi #12181（LiveDoc 永不可读）。
- **安全护栏**：Gemini CLI #22672（阻止 `git reset`/`--force`）、DeepSeek TUI #7575/#7576（策略对 `bash`/MCP/子代理失效）。

**（3）配置与行为一致性**
- **配置被忽略**：Gemini CLI #22267（settings.json 覆盖被 Browser Agent 忽略）、Codex #28443（`enabled=false` 被忽略）、OpenCode #49550（agent 级配置静默丢弃）。
- **文档与行为不符**：Claude Code #99130（Mods 默认开启与文档不符）、DeepSeek TUI #7575（限制未覆盖 `bash`）。

**（4）扩展机制（Skills/插件/Mods）**
- **手动可发现性**：Gemini CLI #30535（`/skill-name` 手动激活）、#21968（模型不主动用技能）↔ Claude Code skills-over-MCP（#106550）。
- **插件能力边界**：Claude Code #103676（`$.http`）、#109000（Mod 自主 MCP 调用）、OpenCode #60976（GUI 插件加载，17 👍）。

**（5）上下文压缩与缓存成本**
- Pi #12572（CJK token 低估致压缩永久失败）、#12664（压缩复用缓存前缀）；OpenCode #58128（硬编码重试）、#53107（413 无法恢复）；Qwen Code #15486（压缩后重复估算）。这是唯一横跨四款工具、且直接关联**使用成本**的共性诉求。

**（6）Windows 与跨平台稳定性**
- Codex Windows 桌面端五项阻塞性故障（#62918/#63042/#59941/#64618）；OpenCode Windows conhost 进程与主进程崩溃（#67107/#67158）；Claude Code 跨平台 UI 缺陷集中。

## 4. 差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 技术路线特征 |
|------|---------|---------|------------|
| **Claude Code** | Mods 插件体系、MCP+Skills 融合、桌面端体验 | 终端重度开发者、插件开发者 | 以扩展生态拉动，Issue 治理（stale 策略）成熟，插件工具链稳健性为当前重点 |
| **OpenAI Codex** | 桌面端（Work/Cloud）、Computer Use、Browser Use | 桌面端一体化用户、企业集成 | 内部服务质量驱动（缓存/连接器/并行工具调用），安全信任边界收紧明显 |
| **Gemini CLI** | Agent 子系统、AST 感知代码理解、OS 沙箱 | 研究者、Agent 工程团队 | EPIC 式调研驱动（#19873/#22745），小型高频修复，跟进 Claude Code 技能交互范式 |
| **GitHub Copilot CLI** | MCP 生态集成（企业身份/第三方服务） | 企业团队、VS Code 用户 | 逐例修补 OAuth 认证链路，企业 IdP（Entra）适配为短板，PR 静默 |
| **OpenCode** | 桌面端项目模型、插件系统、实验沙盒 | 桌面 GUI 用户、插件开发者 | 2.x 数据模型迁移中，实验性 Agent 沙盒（bubblewrap），发版工程化收紧 |
| **Pi** | TUI 交互健壮性、持久化（Durable）、协议前沿 | 终端极客、自建 agent harness 者 | 最前沿的 MCP 无状态协议落地，非拉丁文本与缓存成本敏感，贡献流程有摩擦 |
| **Qwen Code** | Managed Agent 托管调度、外部 Workspace | 托管式部署、企业集成方 | 从轮询放置转向拉取式认领（#18514→#18690），CI/E2E 自动化投入重，安全审查沙箱分层 |
| **DeepSeek TUI** | 策略/沙箱安全语义 | 安全敏感用户 | 本期样本小（3+3），核心矛盾是"限制可被旁路"，处于验证早期 |

**总体区分**：Claude Code 与 OpenCode 偏**扩展生态型**；Codex 与 Qwen Code 偏**托管/桌面一体化**；Gemini CLI 与 Pi 偏**协议/研究前沿**；Copilot CLI 是**企业 MCP 集成**的典型样本；DeepSeek TUI 处于**窄而深**的安全验证阶段。

## 5. 社区热度与成熟度

**热度分层（基于当日互动量）**
- **最高热**：GitHub Copilot CLI（48 条 Issue 更新）、Qwen Code（#18342 单条 95 评论、#18252 64 评论）、OpenAI Codex（#62918 29 评论）。Qwen Code 的高评论量部分来自**自动生成的 CI 失败报告**，属噪音，需折价看待。
- **高热且聚焦**：Gemini CLI（P1 缺陷评论集中）、OpenCode（#28030 22 评论/22 👍）、Claude Code（#16550 41 评论/79 👍，反映长期核心诉求）。
- **小而深**：Pi（输入层缺陷评论集中但用户群窄）、DeepSeek TUI（3 条 Issue，样本不足）。

**成熟度信号**
- **治理成熟**：Claude Code 的 stale 清理策略 PR（#112436/#112684）显示维护者主动回应"误关高价值 Issue"，Issue 治理最系统。
- **发版工程化**：OpenCode 的发布前门禁（#67168 tag 需先过 verify）、Qwen Code 的分层审查沙箱，说明从追速度转向控质量。
- **快速迭代中**：Pi（协议前沿 + 高频小 PR）、Qwen Code（Managed Agent 架构重构进行时）、OpenCode（2.x 数据模型迁移未完成，数据丢失风险 #50130 仍 OPEN）。
- **相对停滞**：Kimi Code CLI 当日无活动；GitHub Copilot CLI 当日无 PR，修复依赖 Issue 清理而非代码公开推进。

## 6. 值得关注的趋势信号

**（1）"限制被旁路"比"没有限制"更危险。** DeepSeek TUI #7575/#7576、Qwen Code #17854/#18667、Codex 安全拦截误报（#34118/#53639）共同表明：**声明的安全策略必须在所有执行路径（bash、MCP、子代理、后台任务）一致生效**。对构建企业 agent 的开发者：不要假设文件级 deny-list 能覆盖 shell 逃逸，需在架构层做策略注入而非工具层打补丁。

**（2）MCP 正从"连接协议"变为"治理协议"。** 认证链路不一致（Copilot CLI）、上下文泄露（Codex #31328）、无状态协议演进（Pi）、指令注入层级（Gemini CLI）说明 MCP 的生产化痛点在**身份、上下文与生命周期**，而非连接本身。选型时应评估各工具对 OAuth 刷新、多服务器对账、token 预算的控制粒度。

**（3）Agent 的"成功"语义不可信是可量化的信任危机。** Gemini CLI #22323（中断报成功）、#30521（失败命令报 `success`）、Qwen Code #15486（并发下拒绝）揭示：**在 CI/无头场景中，agent 的输出契约需要独立的退出码与状态校验**，不能依赖模型的自我报告。构建自动化流水线的团队应增加外部断言层。

**（4）上下文成本正成为一等公民。** 压缩失败（CJK 低估）、硬编码重试、413 无法恢复、缓存前缀不复用——这些问题的共同点是**把成本从"能用"变成"用不起"**。开发者应优先关注各工具是否支持**可配置的重试/超时/预算**（OpenCode #58128、Pi 缓存复用），而非只看上下文窗口标称值。

**（5）非拉丁文本与跨平台是长期被低估的缺口。** Pi #12572（CJK token 估算）、Gemini CLI Wayland/Node 12 兼容、Codex/OpenCode 的 Windows 稳定性，说明**主流工具的默认路径高度偏向英文 + macOS**。多语言或混合平台的团队需预留验证与回归成本。

**（6）硬编码默认值是被反复点名的反模式。** OpenCode（重试/`/btw` 超时/目录超时）、Pi（tokens 估算）、Codex（重试延迟）三地出现，建议技术决策者在评估工具时把**默认值可配置性**列为首要筛选条件之一。

---

**综合判断**：生态整体已从 2025 年的"功能抢占"进入 **2026 年的"工程化与信任基建"阶段**——MCP 治理、Agent 可靠性、安全边界一致性、成本可控性将成为下一轮工具差异化的主战场。当前社区治理最成熟的是 Claude Code，协议最前沿的是 Pi，托管架构推进最快的是 Qwen Code，而企业 MCP 集成与 Windows 稳定性分别是 Copilot CLI 与 Codex/OpenCode 最需补齐的短板。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告

> 数据来源：github.com/anthropics/skills；数据截止 2026-11-29。所有 PR 评论数字段（"评论: undefined"）在源数据中缺失，以下"关注度"以 Issue 评论数与 PR 更新活跃度综合判断，不做虚构补全。

---

## 1. 热门 Skills 排行（PR）

| # | Skill / PR | 功能 | 讨论热点 | 状态 |
|---|---|---|---|---|
| 1 | mcp-builder 修复 [#1742](https://github.com/anthropics/skills/pull/1742) | 适配 `mcp>=2.0.0` 中 `streamablehttp_client` → `streamable_http_client` 重命名，及自定义 header 通过 `create_mcp_http_client` 配置 | 关联 issue #1668；MCP SDK 破坏性升级导致的兼容问题；创建至更新跨度约 1 个月 | OPEN |
| 2 | skill-creator 触发评估隔离 [#1298](https://github.com/anthropics/skills/pull/1298) | 修复 trigger eval 误报遗漏/无效分数：并行 worker 命令探测竞争、Windows 上 subprocess pipe 的 `select()` 失效、无关工具中断扫描、运行时失败被误判为非触发 | 与 #556、#1352、#1997 共同指向 skill-creator 评估管线可靠性；更新至 2026-09-16 | OPEN |
| 3 | md2video-audio [#1703](https://github.com/anthropics/skills/pull/1703) | 零成本将 Markdown 编译为带拟真旁白的 MP4 视频 | 内容自动化（文档→视频）新方向；创建 2026-09-01，更新 09-15 | OPEN |
| 4 | pyxel 复古游戏开发 [#525](https://github.com/anthropics/skills/pull/525) | 用 Python/Pyxel 创建、调试、验证复古游戏，支持无头输入驱动运行与逐帧检查 | 老牌长尾 PR（创建 2026-03-05，更新 2026-11-01），持续维护；游戏/可视化验证方向 | OPEN |
| 5 | webapp-testing 安全修复 [#1980](https://github.com/anthropics/skills/pull/1980) | `with_server.py` 去除 `shell=True`，避免未净化的用户/agent 命令字符串进入系统 shell | 安全类修复；创建 2026-10-06，更新 11-01 | OPEN |
| 6 | notion-spec-to-implementation + quantitative-resume-auditor [#1245](https://github.com/anthropics/skills/pull/1245) | 将产品/技术 spec 拆解为可执行的 Notion 任务（含验收标准）；另一 skill 做简历量化审计 | 规格→任务工作流自动化；创建 06-02，更新 10-15 | OPEN |
| 7 | proofcore-contract-auditor [#1771](https://github.com/anthropics/skills/pull/1771) | 对 Solidity / Rust 智能合约做静态分析，并将审计证明锚定到 TON 区块链 | Web3 垂直场景；更新 2026-09-16 | OPEN |
| 8 | document-typography [#514](https://github.com/anthropics/skills/pull/514) | 生成文档的排印质量控制：孤行词换行、标题孤悬页底、编号错位 | 文档产出质量；创建 2026-03-04，13 天内有更新后停止 | OPEN |

> 说明：源数据中所有 PR 的评论数字段均为 undefined、点赞均为 0，故排序依据为功能影响面、关联 Issue 密度与更新活跃度。

---

## 2. 社区需求趋势（源自 Issues）

- **Skill 可信与命名空间安全（最高热度）**：Issue [#492](https://github.com/anthropics/skills/issues/492)（46 评论）指出社区 skill 以 `anthropic/` 命名空间分发、冒充官方，构成信任边界滥用风险。这是当前讨论量最大的议题。
- **组织级 Skill 共享 / 分发**：[#228](https://github.com/anthropics/skills/issues/228)（17 评论，👍8）希望 Claude.ai 内支持组织内共享 skill，替代"下载 .skill 文件再经 Slack 分发、手动上传"的现状。
- **Skill 评估与触发可靠性（工程痛点集中区）**：[#556](https://github.com/anthropics/skills/issues/556)（`claude -p` 触发率 0%）、[#1352](https://github.com/anthropics/skills/issues/1352)（并行 worker 交叉匹配 skill UUID 导致假阴性）、[#202](https://github.com/anthropics/skills/issues/202)（skill-creator 应改为操作型而非教学文档）——社区强烈期待 skill-creator 从"文档"转为"可验证工具链"。
- **外部 Skill 贡献通道**：[#1329](https://github.com/anthropics/skills/issues/1329)（compact-memory，用符号化记法压缩长时 agent 状态）延续 #1328 关于"是否欢迎外部贡献"的追问。
- **Agent 质量与治理**：[#1385](https://github.com/anthropics/skills/issues/1385) 提出"推理质量门"三段式管线（任务前校准 → 对抗评审 → 交付验证）；[#412](https://github.com/anthropics/skills/issues/412)（已关闭）提议 agent-governance（策略执行、威胁检测、信任评分、审计）。
- **上下文占用与去重**：[#1487](https://github.com/anthropics/skills/issues/1487) 指出 `claude-api` skill 单次工具调用注入约 156k tokens；[#189](https://github.com/anthropics/skills/issues/189)（👍9）反映 document-skills 与 example-skills 插件内容重复导致上下文冗余。
- **Skill 描述规范**：[#2064](https://github.com/anthropics/skills/issues/2064) 指出 theme-factory 的 description 只说明"做什么"、未说明"何时用"——对应 skill 触发设计的最佳实践诉求。
- **文档类 skill 的稳定性缺陷**：docx（[#2018](https://github.com/anthropics/skills/issues/2018) 合并 run 时丢失命名空间声明、写出非法 XML）、pptx、xlsx、slack-gif-creator（[#1868](https://github.com/anthropics/skills/issues/1868) 渐变底色插值差一）等底层脚本 bug 密集。

---

## 3. 高潜力待合并 Skills（近期可能落地）

- **#1298 skill-creator 评估修复**（[链接](https://github.com/anthropics/skills/pull/1298)）：直接对位社区呼声最高的 #556 / #1352 系列问题，且已有维护动作至 09-16；一旦合入可解锁多条相关 issue。
- **#1980 webapp-testing 去除 shell=True**（[链接](https://github.com/anthropics/skills/pull/1980)）：安全类、改动面小、逻辑清晰，属典型易合入修复。
- **#1975 / #1976 / #1977 一组小修**（[pptx](https://github.com/anthropics/skills/pull/1975)、[webapp-testing](https://github.com/anthropics/skills/pull/1976)、[algorithmic-art](https://github.com/anthropics/skills/pull/1977)）：同一作者（gerardrecinto）、均带 Fixes 链接（#1809 / #1891 / #1897）、均为边界条件修正，合入阻力低。
- **#2019 xlsx 定义名解析**（[链接](https://github.com/anthropics/skills/pull/2019)）：修复 #2013 中工作表级定义名/别名漏检导致的外部链接风险假阴性，功能影响面明确。
- **#1681 / #1997 skill-creator 工程修复**（[链接1](https://github.com/anthropics/skills/pull/1681)、[链接2](https://github.com/anthropics/skills/pull/1997)）：分别解决脚本独立执行 `ModuleNotFoundError` 与 YAML frontmatter 标量解析偏差，与 #1298 同属一条修复主线。
- **#2108 README 澄清文档 skills 快照状态**（[链接](https://github.com/anthropics/skills/pull/2108)）：纯文档改动，引用可验证的导出里程碑（#1447 / #330），合入门槛最低。

---

## 4. Skills 生态洞察

**社区当前最集中的诉求是"可信与可验证"：一边要求收紧 skill 的分发命名空间与安全边界（#492、#1980），一边要求把 skill-creator 的评估/触发从不可靠的启发式修成可信工具链（#556、#1352、#1298、#1997）——即先解决"skill 能不能被信任、能不能被验证"，再谈扩张生态。**

---

*注：本报告仅基于所供数据；PR 评论数与点赞字段在源数据中缺失，未作任何推断性补充。*

---

# Claude Code 社区动态日报（2026-11-29）

## 1. 今日速览

今日无新版本发布，社区动态集中在 Issues 集中关闭——过去24小时更新的 20 条高互动 Issue 全部为 CLOSED，涵盖桌面端、插件/Mods、MCP、Skills 等模块的缺陷修复与功能落地。桌面端（Windows/macOS）与插件/Mods 体系是本轮修复的主战场；PR 侧则集中在仓库维护脚本（stale 清理逻辑）与插件开发工具的稳健性修复。

## 2. 版本发布

过去24小时无新 Release。

## 3. 社区热点 Issues（10 条）

1. **[#16550][CLOSED] 允许 Claude 写入/更新项目文件** — 41 条评论、79 👍，是今日互动量最高的 Issue，反映社区对核心写文件能力的长期高关注。[链接](https://github.com/anthropics/claude-code/issues/16550)
2. **[#16210][CLOSED] SDK 不读取项目级 MCP 与 Slash Commands** — 11 条评论、54 👍，影响 Agent SDK 用户的项目级配置加载，属高赞缺陷。[链接](https://github.com/anthropics/claude-code/issues/16210)
3. **[#106550][CLOSED] 支持 skills over MCP** — 社区要求在 MCP 之上支持 Skills，体现 MCP 与 Skills 两大扩展体系的融合诉求。[链接](https://github.com/anthropics/claude-code/issues/106550)
4. **[#103676][CLOSED] Mods 增加 `$.http` 能力** — 此前 mod 环境缺失 `fetch`/`Request` 等，无法自发 HTTPS 请求，该需求直指 Mods 沙箱能力边界。[链接](https://github.com/anthropics/claude-code/issues/103676)
5. **[#109000][CLOSED] 桌面端 auto 模式允许 Mod 自身发起 MCP 调用** — 涉及插件权限与 auto 模式策略，关系 Mods 实际可用性。[链接](https://github.com/anthropics/claude-code/issues/109000)
6. **[#99130][CLOSED] Mods 在 2.1.288 上被远程关闭（与文档不符）** — 文档称 2.1.287 起默认开启，实际 rollout 开关为关，属文档与行为不一致问题。[链接](https://github.com/anthropics/claude-code/issues/99130)
7. **[#105909][CLOSED] 桌面端 4.29.0：`ccd_pr set_monitor` 拒绝 Auto-fix** — 对 `gh pr create` 创建的 PR 无法开启自动修复，影响 PR 自动化工作流。[链接](https://github.com/anthropics/claude-code/issues/105909)
8. **[#105800][CLOSED] Remote Control 空闲会话不释放，每目录 32 会话即满** — 迫使归档历史记录，是远程多会话工作流的高频痛点。[链接](https://github.com/anthropics/claude-code/issues/105800)
9. **[#104950][CLOSED] 问题卡片打开时排队消息发送空内容** — 模型收到空用户消息，属会话交互中的数据丢失类缺陷。[链接](https://github.com/anthropics/claude-code/issues/104950)
10. **[#106946][CLOSED] `/design-sync` 无法同步至已迁移的设计系统** — 7 👍，文档未提供替代方案，影响设计工作流用户。[链接](https://github.com/anthropics/claude-code/issues/106946)

## 4. 重要 PR 进展（10 条）

1. **[#112436][CLOSED] 不再将可复现或高影响 Issue 标记为 stale** — 对 `has repro`、`reproduced`、`data-loss`、`high-priority` 标签的 Issue 跳过 stale 处理，直接改善社区 Issue 治理。[链接](https://github.com/anthropics/claude-code/pull/112436)
2. **[#112684][OPEN] 标记 stale 时在 Issue 下留言** — 增加 stale 通知评论，并将单次运行上限设为 100 条，提升清理透明度。[链接](https://github.com/anthropics/claude-code/pull/112684)
3. **[#65344][OPEN] 修复 `markStale` 过早 return，并为 auto-close-duplicates 增加 `--debug`** — 修正 `scripts/sweep.ts` 逻辑缺陷并改善日志排查。[链接](https://github.com/anthropics/claude-code/pull/65344)
4. **[#89404][OPEN] `validate-agent.sh` 不再在首个警告处中断** — 修复 `set -e` 与 `((x++))` 交互导致的误报，关联 Issue #83803。[链接](https://github.com/anthropics/claude-code/pull/89404)
5. **[#85323][OPEN] 插件开发：解析块标量形式的 agent description** — 补修 `validate-agent.sh` 对多行 `description: |` / `>` 的解析缺陷。[链接](https://github.com/anthropics/claude-code/pull/85323)
6. **[#87077][OPEN] 修复 pr-review-toolkit 中所有 agent 的无效 YAML frontmatter** — 未加引号的描述标量被误解析为嵌套映射。[链接](https://github.com/anthropics/claude-code/pull/87077)
7. **[#95698][OPEN] 捆绑插件 .sh hooks 通过 bash 以带引号路径执行** — 修复 ralph-wiggum 与 output-style 插件的 hook 注册问题，关联 #95673、#78490。[链接](https://github.com/anthropics/claude-code/pull/95698)
8. **[#82358][OPEN] MCP Guard 插件：MCP 配置安全加固** — 针对 `claude mcp get` 将 bearer token 明文输出到终端的问题（#82351）。[链接](https://github.com/anthropics/claude-code/pull/82358)
9. **[#83738][OPEN] 修复符号链接路径展开** — 解决 `claude install` 在部分 Linux 上使用字面 `%h` 而非展开后的家目录路径（#83484）。[链接](https://github.com/anthropics/claude-code/pull/83738)
10. **[#86626][OPEN] 新增 bash/zsh/fish shell 补全并与已安装 CLI 保持同步** — 改善 CLI 使用体验，兼容 macOS 自带 bash 3.2。[链接](https://github.com/anthropics/claude-code/pull/86626)

## 5. 功能需求趋势

- **Mods / 插件体系扩展**：`$.http` 请求能力、Mod 自主发起 MCP 调用、Mods 默认开启状态等需求密集，说明 Mods 正成为社区重点投入的扩展方向。
- **MCP 与 Skills 融合**：skills-over-mcp 需求出现，表明用户希望统一两套扩展机制。
- **SDK 项目级配置**：SDK 读取项目级 MCP 与 Slash Commands 的诉求，指向嵌入式/自动化场景的工程化需求。
- **远程与多会话工作流**：Remote Control 会话上限、`ccd_pr` 自动修复是自动化协作链路的关注点。
- **桌面端体验一致性**：终端字体（Nerd Font）、双语隔离字符显示、表格闪烁等 UI 细节反复出现，反映桌面端打磨仍是重点。
- **CLI 易用性**：shell 补全 PR 体现对命令行交互体验的持续投入。

## 6. 开发者关注点

- **会话数据可靠性**：问题卡片打开时排队消息变为空内容（#104950）属于数据丢失类问题，对信任度影响大。
- **安全与凭据暴露**：`claude mcp get` 明文输出 bearer token（#82351，对应 PR #82358）是显著安全隐患。
- **文档与行为不一致**：Mods 默认开启状态（#99130）、`/design-sync` 无替代方案（#106946）反映文档需与 rollout 实际状态同步。
- **插件/Agent 配置格式稳健性**：多个 PR 集中修复 YAML frontmatter 与块标量解析，说明插件开发工具链对格式容错不足。
- **跨平台缺陷集中**：Windows 与 macOS 桌面端缺陷（`--user-data-dir` 被忽略、会话状态不可见、bidi 字符显示、表格闪烁）占比较高，跨平台一致性仍是痛点。
- **Issue 治理**：stale 清理策略的两个 PR 显示维护者正回应社区对误关高价值 Issue 的担忧。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报（2026-11-29）

## 1. 今日速览

今日无新版本发布，社区讨论集中在 Windows 桌面端的连接与本地执行故障，以及 macOS 桌面端的多项体验缺陷。Codex Desktop 在 Windows 上出现新 Work 聊天无法发送、容量错误与超长重试、沙箱本地命令全部失败等阻塞性问题；PR 侧则以内部服务质量提升为主，涉及 MCP 上下文安全收窄、连接器缓存重构、并行工具调用与远程技能发现性能。

## 2. 版本发布

过去 24 小时无新 Release。

## 3. 社区热点 Issues

1. **[#62918](https://github.com/openai/codex/issues/62918) [Windows] 新 Work 聊天无法发送 + 重启报 “Connection for host ID local not found”**
   Windows 桌面端会话级连接异常：旧聊天可用，新 Work 聊天首条消息无法发送，重启后主进程报 host 连接错误。评论 29、👍 9，是当日讨论最热的 Issue，指向本地 app-server 与主机连接管理缺陷。

2. **[#63042](https://github.com/openai/codex/issues/63042) [Windows] Work Local/Cloud 选择器在线时消失、离线时重现（v26.1117.41037）**
   状态相关问题：在线时选择器消失，离线时又出现，说明 UI 状态与网络/后端能力探测耦合错误。评论 20、👍 13，点赞数为当日最高之一，影响 Work 模式可用性。

3. **[#63267](https://github.com/openai/codex/issues/63267) macOS 桌面听写使用 AirPods 时 10 秒超时**
   已收到音频帧仍超时，导致长听写被阻断（桌面版 26.1117.41037，macOS 27.0.1，Apple Silicon）。评论 17，反映音频输入管线与超时策略问题。

4. **[#31376](https://github.com/openai/codex/issues/31376) Responses HTTP 请求可能在响应头前挂起且无有界重试（CLI/TUI 跨平台）**
   长期未关闭的问题：`codex exec` 在 CLOSE_WAIT 死连接上无限挂起，无读超时、无重试。评论 16，对非交互式 CI/脚本使用场景影响重大。

5. **[#34118](https://github.com/openai/codex/issues/34118) [Chrome 扩展] 对只读 mp.weixin.qq.com 文章的误拦截**
   浏览器扩展站点拦截误判，评论 16，作者使用 CLI 0.145.0-alpha.18 与 gpt-5.6-sol。反映安全拦截策略的误报成本，且问题已持续数月未解决。

6. **[#35659](https://github.com/openai/codex/issues/35659) Computer Use 结束后 ScreenCaptureKit 流仍以约 56 FPS 运行，导致 macOS WindowServer GPU 占用高**
   资源泄漏类性能问题：会话结束后采集流未被释放。评论 15，对长时间使用桌面端的用户影响明显。

7. **[#53639](https://github.com/openai/codex/issues/53639) [Windows][Browser Use] 微信分析页在 Ask 与 Always allow 下均在审批前被拦截**
   安全审批流程问题：即使设为始终允许仍在审批前拦截。评论 13，与 #34118 共同显示 Browser Use 站点拦截策略存在系统性误判。

8. **[#59941](https://github.com/openai/codex/issues/59941) [Windows Desktop 26.1103.31037] CreateProcessSecurityEnvironment 0x8007000F 阻断所有本地命令**
   自动更新后本地命令在启动前即失败，连最小 PowerShell `Get-Location` 也无法执行。评论 12，属高严重度的沙箱回归问题。

9. **[#19343](https://github.com/openai/codex/issues/19343) 功能请求：为 Plan 模式增加 `plan_mode_model` 配置覆盖**
   允许 Plan 模式独立选择模型，与主会话模型解耦。评论仅 5 但 👍 36，为当日点赞最高的需求类 Issue，显示社区对模型配置粒度的强烈诉求。

10. **[#64618](https://github.com/openai/codex/issues/64618) [Windows][Codex Desktop] Plus 配额充足仍反复出现容量错误与服务器指示的 329–359 秒重试延迟**
    当日新建 Issue，通过原生 HTTP/SSE 复现（桌面版 26.1120.50957，内嵌核心 0.171.0-alpha.13.2）。评论 5，反映重试与容量判定逻辑对可用性影响较大。

> 另有 #28443（[CLOSED] 远程精选插件忽略 `enabled=false` 配置，👍 15）、#31396 与 #26988 两个 CLI 崩溃类 Issue 于今日关闭，可关注后续修复版本。

## 4. 重要 PR 进展

1. **[#64629](https://github.com/openai/codex/pull/64629) [CLOSED] 让 Ctrl+C 退出启动文件夹信任提示**
   将“退出 Codex”与“返回 Agent Command Center”拆为独立控制，使用 Esc 或返回按钮，改善启动流程交互。

2. **[#64616](https://github.com/openai/codex/pull/64616) [CLOSED] 修复 TUI Git diff 中未跟踪文件的处理**
   修复 Git 引用路径、文件名带前后空白、或文件在列举与比较之间消失时，未跟踪文件被静默遗漏的问题。

3. **[#31328](https://github.com/openai/codex/pull/31328) [apps] 不再向直连 MCP 服务器暴露 Codex turn 上下文**
   安全相关：用户自配置与插件 MCP 服务器处于受管连接器信任边界之外，停止向其工具调用附带原始 turn/thread/workspace/plugin/trace 上下文，减少宿主实现信息暴露。

4. **[#31457](https://github.com/openai/codex/pull/31457) feat(exec-server)：基于 ACK 的 Noise 中继重试**
   解决 rendezvous WebSocket 丢记录后有序 Noise nonce 前沿停滞、JSON-RPC 流无法恢复的问题。

5. **[#31471](https://github.com/openai/codex/pull/31471) [faster-connectors]（1/4）将 Apps 缓存逻辑提取到 ConnectorRuntimeManager**
   把 Codex Apps 工具缓存收拢到统一运行时管理器，并按账户/ChatGPT 用户/工作区限定运行时上下文，为连接器性能优化铺路。

6. **[#31472](https://github.com/openai/codex/pull/31472) codex-mcp：串行化连接器运行时刷新**
   每个活跃连接器上下文增加显式刷新锁，`hard_refresh_codex_apps_runtime` 在共享锁下执行一次无缓存的 `tools/list`，避免并发刷新。

7. **[#31474](https://github.com/openai/codex/pull/31474) 增加 turn 开始时 MCP 与连接器可用性分析**
   扩展 `codex_turn_event`，记录 turn 开始时暴露的 MCP 服务器名与连接器身份，取策略后首次冻结快照并排序去重，用于可观测性。

8. **[#31591](https://github.com/openai/codex/pull/31591) 为 Codex Apps 启用并行工具调用**
   新增默认关闭的 `codex_apps_parallel_tool_calls` 特性，仅对宿主自有的 `codex_apps` MCP 服务器生效，保持第三方 MCP 行为不变。

9. **[#31507](https://github.com/openai/codex/pull/31507) perf(skills)：批量读取远程技能发现**
   新增通用批量远程文件读取原语 `ExecutorFileSystem::read_files`，避免远程线程启动时按技能文件逐个发起 RPC。

10. **[#31116](https://github.com/openai/codex/pull/31116) [multi-agent] 重载时保留子代理环境**
    修复空闲子代理被卸载重载时，已保存环境被管理器默认值覆盖、导致环境丢失的问题。

> 另：#31201（插件元数据缓存 30 秒过期，减少重复发现开销）、#31305（ThreadStore 自持派生元数据）、#31268（澄清 guardian reviewer 权限说明）也在今日更新。

## 5. 功能需求趋势

- **模型/模式配置粒度**：`plan_mode_model`（#19343，👍 36）代表社区希望按模式独立配置模型，而非全局统一。
- **桌面端线程导航与深链**：#30790 请求通过深链或 app-server API 定位到具体线程轮次/条目，体现对可追溯性与外部集成的需求。
- **个性化扩展**：#20863 希望 `pet.json` 支持自定义动画序列与活动事件，反映用户对 UI 个性化能力的期待。
- **连接可靠性**：#31376、#64618 表明有界重试、超时与容量判定是跨平台的高频诉求，尤其是非交互式执行场景。
- **安全策略精度**：#34118、#53639、#64337 均涉及安全拦截误报（浏览器站点拦截、安全审查误判），社区需要更细粒度的放行与审计机制。

## 6. 开发者关注点

- **Windows 桌面端稳定性是当前最大痛点**：新聊天无法发送、连接主机错误、沙箱 `CreateProcessSecurityEnvironment` 失败、容量错误与 5 分钟级重试延迟集中在同一平台，且多为阻塞性故障。
- **macOS 资源与输入管线问题**：Computer Use 采集流泄漏导致 GPU 高占用、AirPods 听写超时，均影响持续使用体验。
- **安全拦截误报成本高**：只读文章与已授权操作在审批前被阻断，开发者希望 Ask/Always allow 语义真正生效，并在授权场景下避免误判。
- **CLI/TUI 网络健壮性**：无界等待的 HTTP 请求与缺失重试机制，使 CI 与非交互脚本易挂起，需引入读超时与有界重试。
- **插件与 MCP 行为一致性**：#28443（插件配置被忽略）虽已关闭，但配合多个 MCP 相关 PR，说明插件开关、上下文传递与刷新语义正被系统性地梳理。
- **平台兼容性回归**：多个已关闭 Issue 涉及旧版 macOS Intel 与 Linux 上的崩溃，提示升级过程需关注老平台回归测试。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报（2026-11-29）

## 1. 今日速览

今日无新版本发布，社区活跃度集中在大规模 Bug 修复与 Agent 子系统的稳定性议题上。Issues 侧，多个 P1 级别的子代理问题（MAX_TURNS 误报成功、generalist agent 挂起、Wayland 下 browser subagent 失败）持续更新并等待复测；PR 侧，近 15 条中绝大多数为当日新建的小型修复，覆盖 MCP 诊断、流式输出错误状态、安装分类与 CI 工作流等。

## 2. 版本发布

过去 24 小时无新 Release。

## 3. 社区热点 Issues

1. **#22323 Subagent 达到 MAX_TURNS 被误报为 GOAL 成功**（P1，14 评论）
   `codebase_investigator` 子代理在结果中声明达到最大轮次限制、未做任何分析，却仍上报 `status: "success"` 与 `Termination Reason: "GOAL"`，导致中断被掩盖。这是当日评论最多的 Issue，说明子代理终止语义的准确性是社区最关心的正确性问题。
   https://github.com/google-gemini/gemini-cli/issues/22323

2. **#21409 Generalist agent 无限挂起**（P1，8 评论，8 👍）
   只要 `gemini-cli` 转交 generalist agent 就会永久挂起，简单如创建文件夹的操作也会卡住，用户等待长达一小时。高点赞数表明影响面广，是当前最影响可用性的缺陷之一。
   https://github.com/google-gemini/gemini-cli/issues/21409

3. **#21983 browser subagent 在 Wayland 下失败**（P1，4 评论）
   Linux Wayland 环境下浏览器子代理直接失败，影响浏览器自动化能力在主流 Linux 桌面上的可用性。
   https://github.com/google-gemini/gemini-cli/issues/21983

4. **#22267 Browser Agent 忽略 settings.json 覆盖项**（P2，5 评论）
   全局或项目级 `settings.json` 中的配置（如 `maxTurns`）被 Browser Agent 完全忽略，配置系统的一致性问题。
   https://github.com/google-gemini/gemini-cli/issues/22267

5. **#19873 借助模型 bash 亲和性实现零依赖 OS 沙箱与执行后意图路由**（P2，9 评论）
   提出利用 Gemini 3 模型原生以 POSIX 工具链（`grep`/`cat`/`sed`/`awk`）操作代码库的特性，配套零依赖沙箱。属于方向性较大的增强提案，讨论热度仅次于头号 Bug。
   https://github.com/google-gemini/gemini-cli/issues/19873

6. **#22745 评估 AST 感知的文件读取、搜索与代码库映射**（P2，7 评论）
   EPIC 级调研：AST 感知工具可在单次调用中更精确读取方法边界，减少轮次消耗。关系到 agent 检索效率的长期演进。
   https://github.com/google-gemini/gemini-cli/issues/22745

7. **#21968 Gemini 不主动使用 skills 与 sub-agents**（P2，7 评论）
   用户反馈：除非显式指令，模型几乎不会自主调用自定义 skills 和子代理，即使任务高度相关。直接指向子代理/技能生态的实际使用率问题。
   https://github.com/google-gemini/gemini-cli/issues/21968

8. **#30092 unassign-inactive-assignees 无法识别关联 PR**（6 评论）
   自动化工作流无法识别已关联的 PR，导致持有待合并 PR 的贡献者在 7 天后仍被取消指派。属于贡献者体验问题，且已有对应修复 PR。
   https://github.com/google-gemini/gemini-cli/issues/30092

9. **#22232 增强 browser_agent 韧性：会话接管与锁恢复**（P3，6 评论）
   当浏览器 profile 被锁（如 `sessionMode: 'persistent'`）时，`BrowserManager.ts` 采用过于激进的 fail-fast 策略，需要自动接管与恢复机制。
   https://github.com/google-gemini/gemini-cli/issues/22232

10. **#22672 Agent 应阻止/抑制破坏性行为**（P2，3 评论）
    模型在复杂 git 操作中会使用 `git reset` 或 `--force`，而存在更安全的替代方案。涉及安全护栏，值得持续关注。
    https://github.com/google-gemini/gemini-cli/issues/22672

其他值得留意：#24246（超过 128 个工具时触发 400 错误）、#23571（模型在随机目录生成临时脚本）、#20079（`~/.gemini/agents/` 下符号链接不被识别为子代理）。

## 4. 重要 PR 进展

1. **#30535 feat(cli): 支持 `/skill-name` 手动激活技能**（P2，help wanted）
   支持通过 `/<skill-name>` 与 `/<skill-name> <task>` 手动调用 Agent Skills，对齐 Claude Code 的手动技能调用方式，并关闭 #21165。与 #21968 的「模型不主动使用技能」问题形成互补。
   https://github.com/google-gemini/gemini-cli/pull/30535

2. **#30527 fix(core): headless MCP 诊断中传播底层错误**（#30517）
   修复无头/非交互模式下 MCP 诊断吞掉底层错误、并错误建议在非交互环境运行 `/mcp list` 的问题。
   https://github.com/google-gemini/gemini-cli/pull/30527

3. **#30524 fix(core): 将 MCP server instructions 保留在 Tier 1 系统指令中**
   不再把 `initialize.instructions` 拼接到 Tier 2 的 `projectMemory`，确保 MCP 服务器指令在交互模式下能到达模型。
   https://github.com/google-gemini/gemini-cli/pull/30524

4. **#30521 fix(cli): stream-json 模式下为失败 shell 命令报告错误状态与退出码**
   当前 `run_shell_command` 非零退出时仍输出 `"status": "success"` 且遗漏错误对象与退出码，影响基于流式输出的自动化集成。注意该 PR 标记为 `status/need-issue`。
   https://github.com/google-gemini/gemini-cli/pull/30521

5. **#30533 fix(core): 随轮次取消媒体 token 计数**
   将轮次的 abort signal 传递给内容生成器并转发到 Code Assist 的 HTTP 请求，使用户取消后能立即停止，而无需等待模型生成。
   https://github.com/google-gemini/gemini-cli/pull/30533

6. **#30529 fix(ci): 在 unassign-inactive-assignees 工作流中识别关联 PR**（#30092）
   修复跨引用 PR 无法被识别、活跃贡献者被误取消指派的问题，直接回应社区反馈。
   https://github.com/google-gemini/gemini-cli/pull/30529

7. **#30528 fix(cli): 正确分类从子目录或 workspace 包启动的项目本地安装**（#30393）
   此前从项目子目录或 monorepo workspace 包启动时，项目本地安装会被误判为全局 npm 安装。
   https://github.com/google-gemini/gemini-cli/pull/30528

8. **#30523 fix(hooks): 迁移时将触发器匹配的 alternation 拆为字面量条目**（#30514）
   Claude SessionStart 的匹配器是正则 alternation（`startup|resume|...`），而 `HookPlanner.matchesTrigger` 按精确字符串比较，导致迁移后的 hook 永不触发。
   https://github.com/google-gemini/gemini-cli/pull/30523

9. **#30504 fix(mcp): 从 McpComplianceTransport 转发 setProtocolVersion 与 sessionId**（#30500）
   `McpComplianceTransport` 仅转发 start/send/close 与回调，initialize 之后的 `setProtocolVersion` 未到达被包装的 StreamableHTTPClientTransport，影响后续请求。
   https://github.com/google-gemini/gemini-cli/pull/30504

10. **#30526 fix(build): 允许远程 tarball，使 `npm ci` 在 npm 12 上可用**（#30525）
    npm 12 默认 `allow-remote=none`，而 lockfile 从 registry.npmjs.org 解析 `@google/*`，导致 `EALLOWREMOTE` 失败。
    https://github.com/google-gemini/gemini-cli/pull/30526

另：#30491 为 BeforeTool/AfterTool hook 输入加入 `tool_call_id`，便于按 id 配对调用的前后事件；#29978 修复 `read_background_output` 丢弃超长/边界行的问题；#30297（已关闭）在 ACP 模式下截断过大的 shell 与 MCP 输出。

## 5. 功能需求趋势

- **子代理与 Agent 可靠性**：今日榜单被 `area/agent` 标签主导，焦点在终止状态语义（#22323）、代理挂起（#21409）、配置覆盖失效（#22267）、锁恢复与韧性（#22232）以及不使用技能/子代理（#21968）。
- **技能（Skills）生态**：手动技能调用 PR（#30535）与新提出的技能激活需求呼应，说明社区希望提升技能的显式可发现性与可控性。
- **执行环境与沙箱**：#19873 提出零依赖 OS 沙箱与执行后意图路由，配合 #22672 的破坏性命令约束需求，指向更安全、可审计的 shell 执行模型。
- **代码理解效率**：#22745 与 #22746 以 EPIC 形式调研 AST 感知的读取、搜索与代码库映射，目标是在更少轮次内更精确地定位代码。
- **协议与集成兼容**：MCP 相关修复（#30527、#30524、#30504）以及与 Claude 迁移场景的 hook 兼容（#30523）持续出现，反映 ACP/MCP 多协议支持下的兼容性打磨需求。

## 6. 开发者关注点

- **Agent 卡死与误报最为敏感**：generalist agent 无限挂起、子代理把中断报成成功，是点赞与评论最集中的痛点，直接影响对 agent 输出的信任。
- **平台兼容问题**：Wayland 下 browser subagent 失败、Node/npm 12 下 `npm ci` 失败，说明跨环境可用性仍有缺口。
- **配置系统的可预测性**：`settings.json` 覆盖被忽略、工具数量超限触发 400 错误（#24246），让开发者难以稳定控制 agent 行为。
- **工作流与贡献者体验**：自动化取消指派误伤活跃贡献者（#30092 及其修复 PR #30529），以及多条「缺少 `.md`/锚点失效」类的文档链接修复，说明仓库基础设施与文档维护是持续存在的低层级但高频的需求。
- **无头/自动化输出契约**：#30521 反映 headless `stream-json` 输出中成功/失败状态与实际退出码不一致，对构建 CI 集成的团队尤其重要。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报（2026-11-29）

## 1. 今日速览

过去 24 小时无新版本发布、无 PR 更新，但 Issue 区集中更新了 48 条议题，其中 **MCP（Model Context Protocol）相关占据绝对主导地位**——20 条高评论 Issue 中有 17 条带有 `area:mcp` 标签，集中暴露于 OAuth 认证链路、启动时服务器发现/重连、以及凭据传递失败。今日榜单中绝大多数 Issue 已标记为 CLOSED，说明维护方在集中清理 MCP 认证与生命周期相关的历史问题，但仍有若干关键议题处于 OPEN 状态。

## 2. 版本发布

无。

## 3. 社区热点 Issues

1. **[#3838] Drive MCP OAuth 未附加凭据，重新认证成功后工具仍报"缺少认证凭据"（OPEN）**
   社区评论最多且仍开放的认证问题：OAuth 浏览器流程报告成功、本地缓存文件已生成，但 Drive 工具调用请求未携带凭据。涉及 OAuth 缓存与实际请求构造之间的脱节，对依赖远程 MCP 的团队影响直接。评论 13 条。
   https://github.com/github/copilot-cli/issues/3838

2. **[#4929] 进程内认证令牌停止刷新，所有提示失效直至重启（CLOSED）**
   长运行进程的令牌刷新失败后，所有普通提示与 `/ask` 均返回授权错误，且 `/login` 无法恢复，只能重启。对长期会话用户是高影响问题，评论 15 条，为今日讨论最热。
   https://github.com/github/copilot-cli/issues/4929

3. **[#3539] System/Tools 占用 73% 上下文窗口（146k/200k），首条消息即触发自动压缩（CLOSED）**
   多 MCP 服务器与插件配置下，System/Tools 段占 146k tokens，用户首条消息前即出现负剩余空间。直接关系多 MCP 场景的可用性上限，获 3 个 👍。
   https://github.com/github/copilot-cli/issues/3539

4. **[#4847] 自动托管设置刷新破坏 IDE MCP 重载并禁用 /allow-all（CLOSED）**
    VS Code 长会话中，managed-settings 自动刷新在重载动态注入的 IDE MCP 服务器时失败，连带影响 `/allow-all`。企业环境 + IDE 集成的交叉问题，获 4 个 👍。
   https://github.com/github/copilot-cli/issues/4847

5. **[#3622] Windows 剪贴板复制静默失败（CLOSED）**
    复制操作看似成功但粘贴得到旧内容，Windows 平台终端渲染/输入相关缺陷，获 4 个 👍，属于高频日常体验痛点。
    https://github.com/github/copilot-cli/issues/3622

6. **[#4795] Atlassian MCP OAuth 回调 URL 不匹配（随机端口 vs 注册的 33418）（CLOSED）**
    WSL Ubuntu 上连接 Atlassian MCP 时回调端口不匹配，获 9 个 👍，为今日点赞最高的条目，说明第三方 MCP OAuth 集成是广泛关注点。
    https://github.com/github/copilot-cli/issues/4795

7. **[#5250] macOS 上 Entra-broker MCP 服务器启动失败：并发登录被拒且未恢复缓存令牌（CLOSED）**
    两个 Entra 保护的远程 MCP 服务器在会话启动时连接失败，暴露出并发 sign-in 与缓存令牌恢复两处缺陷。
    https://github.com/github/copilot-cli/issues/5250

8. **[#4582] 静态 oauthClientId 的 Entra ID 服务器授权请求缺少 scope 参数，导致 AADSTS900144（CLOSED）**
    对使用静态客户端 ID、不做动态注册的企业 MCP 场景是明确阻断性缺陷，反映企业 OAuth 配置路径覆盖不足。
    https://github.com/github/copilot-cli/issues/4582

9. **[#4598] MCP 启动仅连接 18 个服务器中的 3 个且不重试，重载会在会话中销毁活动句柄（CLOSED）**
    服务器静默不连接、以及会话中途句柄被销毁，是同一子系统的两个症状，对重度 MCP 用户影响显著。
    https://github.com/github/copilot-cli/issues/4598

10. **[#4850] 后台子代理在工具活动停止后可能无限保持运行状态（OPEN）**
    后台 review 子代理在活动停止后长时间保持"运行中"，状态停在 100 次工具调用、0 个完成回合。属于 agent 生命周期管理问题，仍开放，值得关注。
    https://github.com/github/copilot-cli/issues/4850

## 4. 重要 PR 进展

过去 24 小时内无 PR 更新，本部分无内容。

## 5. 功能需求趋势

从今日 48 条更新议题可提炼出以下方向：

- **MCP 认证与 OAuth 兼容性（最集中）**：涵盖令牌刷新、回调端口、issuer URL 带路径、scope 参数缺失、`grant_types_supported` 被忽略（#3982）、并发登录冲突等。企业身份提供商（Entra ID）与第三方服务（Atlassian、Drive）的接入是主要摩擦点。
- **MCP 服务器生命周期管理**：启动发现不全、重复重连（#5091）、重载销毁句柄（#4598）、`--additional-mcp-config` 在启动对账中被移除（#4636）等，指向配置对账与重连策略的稳定性。
- **上下文窗口与自动压缩**：多条议题（#3539、#3542）指向 MCP 工具 schema 体积过大导致压缩循环，社区期待更精细的上下文预算控制。
- **企业/托管策略（managed settings）**：策略刷新与认证顺序、锁定逻辑失败关闭（#4602、#4957）等，反映企业部署场景的健壮性需求。
- **平台稳定性与日常体验**：Windows 剪贴板、stdio MCP 子进程崩溃导致终端冻结（#3067）、Ubuntu 20.04 运行时兼容（#3296）等平台层问题。
- **Agent/子代理行为管理**：后台子代理状态失控（#4850）。

## 6. 开发者关注点

- **认证链路是当前最大痛点**：多个独立议题反复出现"OAuth 成功但请求不带凭据"、"令牌不刷新"、"`/login` 无法恢复进程"等，说明认证状态在进程生命周期与请求构造之间缺乏一致性保障，长会话用户受害最深。
- **多 MCP 配置下的资源与稳定性**：工具 schema 挤占上下文、服务器连接不全、重连风暴，三者共同构成重度 MCP 用户的可用性瓶颈。
- **企业环境适配不足**：静态客户端 ID、带路径的 issuer、并发 sign-in、托管策略刷新顺序等问题集中出现，企业用户期望明确的配置路径与更完善的失败恢复。
- **第三方集成一致性**：Atlassian、Google Drive、Azure DevOps/WorkIQ 等 MCP 集成各自暴露不同缺陷，社区希望有统一的 OAuth 处理实现而非逐例修补。
- **平台细节仍待打磨**：Windows 剪贴板与终端冻结、Linux 运行时兼容等基础问题虽非新议题，但因影响日常操作而持续获得 👍 关注。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 — 2026-11-29

## 今日速览

今日无新版本发布，但 v2.4.2 的 release 回合并（#66487）和配套的 CI/发布流程修复 PR（#67168、#67169）集中推进，说明 2.4.2 发布收尾仍在进行。Issue 侧，桌面端项目模型和工作区归属问题（#55133、#50979、#28030）持续收尾，服务端迁移与会话恢复类缺陷（#50130、#53107、#54827）仍是主要讨论点。PR 侧出现实验性 Agent 沙盒架构（#67011）、子 agent 深度限制修复（#66889）和 MCP 事件流池化修复（#67164）等核心改动。

## 社区热点 Issues

1. **[#28030 [CLOSED] 桌面端支持删除项目](https://github.com/anomalyco/opencode/issues/28030)** — 22 条评论、22 👍，是今日互动最高的 Issue。桌面端长期缺少删除项目入口，社区认可度高，现已关闭，说明该能力已落地。
2. **[#50130 [OPEN] 迁移完成后创建的 V1 会话永不导入](https://github.com/anomalyco/opencode/issues/50130)** — 已复现。V1→V2 迁移状态存于 `kv['migration.v1-v2']`，一旦标记完成，后续出现的 V1 会话将被永久忽略，属于数据丢失风险，应优先关注。
3. **[#50979 [CLOSED] 会话移入空 git 仓库会改写 global 项目的 worktree](https://github.com/anomalyco/opencode/issues/50979)** — 已复现并关闭。与 #55133 同源，涉及项目身份识别缺失时 worktree 被错误重指向。
4. **[#58128 [OPEN] LLM API 失败后不应停止重试](https://github.com/anomalyco/opencode/issues/58128)** — 指出 `model-retry.ts` 硬编码 10 次、最大 10s 退避的策略不合理，涉及核心重试默认值，影响所有长任务场景。
5. **[#60976 [OPEN] Web 应用加载 `./gui-experimental` 插件](https://github.com/anomalyco/opencode/issues/60976)** — 17 👍，为今日点赞较高需求。GUI 插件目前只在部分入口加载，社区希望 Web 端（窗口初始化阶段）也能识别。
6. **[#59339 [OPEN] v2 权限 schema 保留 `doom_loop` 但无任何断言](https://github.com/anomalyco/opencode/issues/59339)** — 指出重复工具调用循环可无限运行，作者称已有可实施修复，属于 agent 安全/稳定性议题。
7. **[#53107 [OPEN] HTTP 413 载荷拒绝后会话无法恢复](https://github.com/anomalyco/opencode/issues/53107)** — V2 将 413 归类为 `payload-too-large`，但 `SessionStep` 只对 `context-overflow` 触发恢复，含内联图片的会话可能每次续写都失败。
8. **[#47721 [OPEN] 单次请求累积 52 张图片超出上限 50](https://github.com/anomalyco/opencode/issues/47721)** — 已复现。图片迭代场景下缺少请求前裁剪，直接触发上游 `invalid_request_error`。
9. **[#67104 [OPEN] 慢网络下模型目录拉取超时，启动阻塞约 21s](https://github.com/anomalyco/opencode/issues/67104)** — 今日新报。硬编码 ~10s 超时对上 11.6MB 响应体，慢链路下启动体验明显受损。
10. **[#67158 [OPEN] 桌面端浏览器面板权限检查崩溃主进程](https://github.com/anomalyco/opencode/issues/67158)** — 今日新报，2.4.2 上 Electron 主进程未捕获异常，属可复现的稳定性缺陷。

补充关注：**[#54862](https://github.com/anomalyco/opencode/issues/54862)**（内置重试耗尽时调用 `session.retry` hook，与 #58128 同属重试策略集群）、**[#67149](https://github.com/anomalyco/opencode/issues/67149)**（插件订阅 MCP 事件，与今日 MCP 相关 PR 呼应）、**[#49550](https://github.com/anomalyco/opencode/issues/49550)**（agent 级 `request.body`/`settings` 从未传到 provider）。

## 重要 PR 进展

1. **[#67011 feat(core): 实验性 Agent 沙盒架构（Linux & macOS）](https://github.com/anomalyco/opencode/pull/67011)** — 新功能，部分推进 #48411，含 Linux bubblewrap 方案，取代 #65168，是今日架构层面最重的一块。
2. **[#66889 fix(core): 达到深度上限的会话隐藏 subagent 工具](https://github.com/anomalyco/opencode/pull/66889)** — 关闭 #53356，防止超深嵌套继续派生 subagent。
3. **[#67164 fix(core): 将池化 MCP 事件流限定到各持有者声明](https://github.com/anomalyco/opencode/pull/67164)** — 修复既有 MCP 事件订阅泄漏：某 Location 的流在 disconnect/remove/URL 替换后仍占用共享池槽位。
4. **[#67162 fix: 将模型速度数据重新置于 `model_speeds` 开关之后](https://github.com/anomalyco/opencode/pull/67162)** — 在发版前回滚 #65877 的暴露范围，属发布前风险控制。
5. **[#67168 fix(ci): 发布 tag 需先过 verify，跳过不稳定的 Windows 单测](https://github.com/anomalyco/opencode/pull/67168)** — 稳定版不再在完整测试门禁前推 tag；dev/beta 构建不受影响。已关闭。
6. **[#67169 chore(release): 恢复 v2.4.2 changelog 并豁免发布 PR](https://github.com/anomalyco/opencode/pull/67169)** — 补回缺失的 v2.4.2 变更记录，并阻止合规机器人关闭自动发布 PR。已关闭。
7. **[#67174 fix(gui): `/btw` 等待 provider 超时而非硬编码 5 分钟](https://github.com/anomalyco/opencode/pull/67174)** — 关闭 #67173，解决慢响应模型被提前放弃的问题。
8. **[#67172 fix(desktop): 允许系统关机越过首次退出提示](https://github.com/anomalyco/opencode/pull/67172)** — 修复 macOS 重启/关机/注销被一次性提示模态框阻塞。
9. **[#67153 fix(tui): 编辑重复文件提及后不再产生重复附件](https://github.com/anomalyco/opencode/pull/67153)** — 关闭 #67152，在自动补全 chip 上保存完整提及元数据。另见 **[#67175](https://github.com/anomalyco/opencode/pull/67175)**（移动端 Automations 入口与失败状态徽标）。
10. **[#61124 docs(ecosystem): 收录 tokenjuice 输出压缩插件](https://github.com/anomalyco/opencode/pull/61124)** — 生态文档类 PR，同期还有 **[#67142](https://github.com/anomalyco/opencode/pull/67142)**（opencode-thread-goal）、**[#64147](https://github.com/anomalyco/opencode/pull/64147)**（mirafleet，已关闭），显示社区插件生态在持续补充。

## 功能需求趋势

- **插件系统深化**：GUI 插件加载（#60976，17 👍）、插件订阅 MCP 事件（#67149）、插件在 `SessionIdle.background` 声明后台任务（#60860），社区希望插件能覆盖更多生命周期与事件面。
- **Agent 循环与安全**：`doom_loop` 断言缺失（#59339）、subagent 深度限制（#66889）、沙盒架构（#67011），指向对 agent 自主行为边界的收紧。
- **重试与容错策略可配置**：内置重试硬编码（#58128）、重试耗尽回调 hook（#54862）、413 恢复缺失（#53107），构成同一主题集群。
- **项目/会话归属模型**：桌面端删除项目（#28030）、空仓库会话归属（#50979）、跨目录会话合并到 global（#55133）、迁移后会话丢失（#50130），是 2.x 数据模型最集中的争议区。
- **UI 可读性细节**：压缩摘要默认折叠（#48596，8 👍）、终端复制后不取消选中（#53693），属体验打磨型需求。

## 开发者关注点

- **硬编码默认值被反复点名**：重试次数与间隔（#58128）、`/btw` 的 5 分钟超时（#67174）、模型目录 10s 超时（#67104），开发者希望这些值由 provider 或配置决定而非写死。
- **Windows 平台稳定性**：conhost.exe 大量后台进程（#67107，2.4.2）、浏览器面板主进程崩溃（#67158），加上 CI 跳过不稳定 Windows 单测（#67168），Windows 端质量是当前薄弱环节。
- **请求体大小管理**：内联图片累积超限（#47721）与 413 无法恢复（#53107）叠加，说明缺少请求前的自动裁剪/压缩策略。
- **provider/配置传递链路断裂**：agent 级 `request.body` 与 `request.settings` 配置后被静默丢弃（#49550），以及插件代际销毁后 AISDK 缓存仍复用旧 SDK（#67116），属于难以自查的配置失效问题。
- **迁移与状态清理**：V1→V2 迁移的单向标记（#50130）、已删除 worktree 的位置记录不清理导致 reload 503（#54827），提示状态管理需要更完善的清理与回退机制。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报 · 2026-11-29

## 今日速览

今日无新版本发布，社区活跃度集中在 TUI 输入健壮性与会话压缩/缓存效率两条线上：ANSI 转义与鼠标分片上报导致的编辑器卡死、乱码问题持续发酵（#11383、#11172），而压缩流程的 token 估算与缓存前缀复用问题成为新焦点（#12572、#12664）。PR 侧，MCP 无状态协议 `2026-07-28` 的落地与 Google AI Pro/Ultra 登录支持是最主要的两组变更。

## 版本发布

过去 24 小时无新 Release，省略。

## 社区热点 Issues

1. **#11383 [OPEN] 粘贴 ANSI 导致提示符残留转义序列，未闭合的 bracketed paste 使编辑器完全卡死（Ctrl+C 失效）**
   评论 7。`pi-tui` 1.4.0 下的输入处理缺陷，用户粘贴含转义的终端输出即可复现，且无法用中断键自救，属高影响可用性问题。
   https://github.com/earendil-works/pi/issues/11383

2. **#10618 [CLOSED] GNU screen 下继承的 COLORTERM 绕过 screen 保护，TUI 完全失去颜色**（更新于 2026-11-28）
   评论 7。Pi 只要 `COLORTERM` 声明 truecolor 就启用 24 位输出，而 screen 会透传该变量，导致渲染降级；已关闭，说明已有处置。
   https://github.com/earendil-works/pi/issues/10618

3. **#11172 [OPEN] 分片鼠标上报把残留序列打进提示符：转义超时刷出半个序列，剩余部分被当作输入**
   评论 5。与 #11383 同属转义序列边界处理问题，提交者提供了基于已发布 `StdinBuffer` 与 `Editor` 的最小复现。
   https://github.com/earendil-works/pi/issues/11172

4. **#12444 [CLOSED] [prio:p0] `openai-codex-responses`：`max_output_tokens` 截断破坏 WebSocket 续传，`function_call` 参数重序列化触发 `prefix_mismatch`**
   评论 5，P0 级。涉及 `gpt-6.2-astra` 会话中 `previous_response_id` 续传中断、回退重发全量 input 的严重回归，已关闭。
   https://github.com/earendil-works/pi/issues/12444

5. **#12572 [OPEN] 基于字符的 token 估算偏低时压缩永久失败（大 maxTokens + 中文/CJK 会话）**
   评论 3。1.6.1 + `deepseek/deepseek-flash` 在约 984k 上下文触发压缩后报错，CJK 文本的低估导致压缩反复失败，对中文用户尤为关键。
   https://github.com/earendil-works/pi/issues/12572

6. **#12181 [OPEN] [bug, durable] 主机在回答中途重启会残留进度增量，使 LiveDoc 永久不可读**
   评论 2。`pi-durable` 1.5.2 + Cloudflare Workers 持久化场景下的数据一致性问题，影响生产可用性。
   https://github.com/earendil-works/pi/issues/12181

7. **#7772 [OPEN] 降低内存占用**（mitsuhiko 自用跟踪，更新于 2026-11-28）
   评论 4。指出 highlight.js 延迟加载可省约 7MB、kitty 图片逐张重复占内存、jiti/magicast 内存开销大，是性能优化的主线清单。
   https://github.com/earendil-works/pi/issues/7772

8. **#12507 [OPEN] [durable] 为 Chord 的 store 增加 Postgres 后端**
   评论 2，👍1。用户以 Durable 构建 Web agent harness，因其余技术栈使用 Postgres，希望经 `StoreStorage` 获得原生支持。
   https://github.com/earendil-works/pi/issues/12507

9. **#12600 [CLOSED] 为宿主管理的文件传输开放公共 MCP 扩展钩子**
   评论 4。对应 MCP Files 扩展草案，要求 `@earendil-works/pi-mcp` 暴露请求能力与扩展自定义结果的公共接口，是 MCP 生态扩展性的关键一步。
   https://github.com/earendil-works/pi/issues/12600

10. **#5366 [CLOSED] 会话树支持删除分支**（`shift-d`）
    评论 4，👍2。用户频繁在 `/tree` 中切换分支导致分支堆积，删除能力是高频工作流诉求。
    https://github.com/earendil-works/pi/issues/5366

补充观察：#12658（deepseek-flash 保留会话中途 system 消息）、#12484（将 OpenCode Go 决策模型加入 classifier，👍2）显示模型适配层仍在快速跟进第三方提供商差异；#12667（`print-api-key --model` 在 key 来自环境变量或 models.json 时误报 "Model not found"）为当日新报的 CLI 缺陷。

## 重要 PR 进展

1. **#12652 [CLOSED] Mcp 2026 07 28**（mitsuhiko）
   为 `pi-mcp` 与 Pi 的 MCP 扩展加入无状态协议修订 `2026-07-28`，基于 #12479 重做，引用 #10416。
   https://github.com/earendil-works/pi/pull/12652

2. **#12479 [CLOSED] [inprogress] feat(mcp, coding-agent)：支持无状态 MCP 协议 2026-07-28**
   旧版本服务器保持兼容；问题在于 `2025-11-25` 之前所有连接都以 `initialize` 开头，而该方案对真实服务器的 `server/discover` 前置行为做了修正。
   https://github.com/earendil-works/pi/pull/12479

3. **#12657 [CLOSED] 为 google-ai-plan provider 增加 Google AI Pro 支持（#12614 后续）**
   将登录从仅 Ultra 扩展到 **Google AI Pro** 与 **AI Ultra**，provider/登录标签相应改名。
   https://github.com/earendil-works/pi/pull/12657

4. **#12614 [OPEN] Google AI plan**
   上述 PR 的前置变更，仍在开启状态。
   https://github.com/earendil-works/pi/pull/12614

5. **#12662 [CLOSED] fix(coding-agent)：工具延迟注册时保持 transcript 的工具顺序（#12547）**
   修复 `/reload` 未变更代码或 resume 时，扩展在 `session_start` 中 await 后注册工具导致 system prompt 工具列表被 `_applyToolLoadout` 重排的问题。
   https://github.com/earendil-works/pi/pull/12662

6. **#12659 [CLOSED] fix(codemode)：防护非数组的 promptGuidelines**
   修复 MCP 或扩展工具提供非数组 `promptGuidelines` 时 `guidelines.flatMap is not a function` 报错，在 `createCodemodeExtension` 中用 `Array.isArray(...)` 归一化。
   https://github.com/earendil-works/pi/pull/12659

7. **#12574 [OPEN] fix(ai)：重试 Bedrock "Too many tokens" 限流**
   关闭 #12573。Bedrock 将 token 与请求限流统一报为 `ThrottlingException`，Pi 目前仅因消息含 "Too many requests" 才重试，token 限流会直接暴露给用户。
   https://github.com/earendil-works/pi/pull/12574

8. **#12664（对应 Issue）[CLOSED] 压缩摘要复用缓存提示前缀**
   `pi-coding-agent` 1.7.0 的压缩请求完全冷启动，无法复用会话缓存前缀（`compaction.js:483-513`），建议保留 system prompt、tools 与 sessionId。
   https://github.com/earendil-works/pi/issues/12664

9. **#12668（对应 Issue）[CLOSED] tui：`paintBox` 与 `sliceWithWidth` 的 HStack 合成快路径（渲染约 5 倍提速）**
   约 15 行改动，加速水平分屏/多窗格布局与覆盖层。
   https://github.com/earendil-works/pi/issues/12668

10. **#12521 [CLOSED] [no-action] 贡献者审批请求（#12156、#12239、#12150、#12243、#12428 已测试修复）**
    因贡献者审批门禁，PR #12519、#12520 被自动关闭，作者请求维护者回复 `lgtm` 以便重开，反映外部贡献流程的摩擦。
    https://github.com/earendil-works/pi/issues/12521

## 功能需求趋势

- **MCP 协议与扩展性**：无状态协议 `2026-07-28` 落地（#12479/#12652）、公共扩展钩子（#12600）、非数组字段防护（#12659），MCP 正从"能连"走向"可扩展、可治理"。
- **持久化后端多样化**：Durable/Chord 在 Cloudflare Durable Objects 之外希望支持 Postgres（#12507），面向自建 Web agent harness。
- **压缩与上下文管理**：压缩失败（#12572）、压缩复用缓存前缀（#12664）、分支管理（#5366）共同指向长会话的成本与可靠性。
- **TUI 交互健壮性**：ANSI/鼠标序列边界（#11383、#11172）、GNU screen 配色（#10618）、列表引用首行着色（#12663）、分屏渲染性能（#12668）。
- **模型与提供商适配**：DeepSeek 中途 system 消息保留（#12658）、OpenCode Go 决策模型接入（#12484）、Google AI Pro/Ultra 登录（#12614/#12657）、Bedrock 限流重试（#12574）。
- **安全隔离**：Gondolin 扩展增加文件、网络与环境变量隔离控制（#12669）。
- **性能与内存**：内存占用跟踪（#7772）与渲染快路径（#12668）。

## 开发者关注点

- **输入层边界情况是当前最大痛点**：终端转义序列的拆分与超时处理既造成提示符污染，又可能让编辑器彻底失去响应（Ctrl+C 无效），修复优先级应高于一般 UI 问题。
- **非拉丁文本的 token 估算不可靠**：字符级估算在 CJK 场景低估，直接导致压缩永久失败，影响中文用户的长会话可用性。
- **缓存与成本意识增强**：从 #12664 到 #12444，开发者对缓存前缀复用与续传机制的敏感性明显上升，期望避免无谓的全量重发。
- **持久化一致性**：Durable 场景下的部分写入会污染 LiveDoc 状态，属于需要原子性或恢复语义的基础设施问题。
- **贡献流程摩擦**：审批门禁自动关闭 PR 迫使贡献者公开请求 `lgtm`，对社区贡献积极性有负面影响。
- **CLI 与配置来源的一致性**：#12667 显示 API key 来源（auth.json / 环境变量 / models.json）不一致会造成误导性报错，属于易用性细节但高频遇到。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报（2026-11-29）

## 1. 今日速览

今日社区焦点集中在 **Managed Agent / Hosted Harness 的调度与外部 Workspace 稳定性**：多个 P1 级缺陷指向外部工作区首次预配、首轮文件写入与 Worker 认领失败，同时托管侧的“拉取式调度”（pull scheduling）进入端到端落地阶段。此外，v0.29.1 正式版发布，CI 与 E2E 测试失败类 Issue 仍占据高评论量榜单。

## 2. 版本发布

- **v0.29.1**（正式版）：本次 Release Notes 未包含具体变更明细，配套由 qwen-code-review-bot 提交的发布 PR 同步了 package.json 版本与 CHANGELOG。
  - Release: https://github.com/QwenLM/qwen-code/releases
  - 发布 PR: [#18689](https://github.com/QwenLM/qwen-code/pull/18689)
- **v0.29.0-nightly.20261128.c66e3b5a**（每日构建）：包含修复“Harness 替换后恢复 Action parking”的问题（[#18453](https://github.com/QwenLM/qwen-code/pull/18453)）等变更。

> 说明：今天的 Highlights 提到 Hosted Harness 改为通过工作轮询（work poll）认领已释放的 Session，替代轮询放置（round-robin），并带有加固的轮询逻辑和一个默认关闭的可选设置（[#18592](https://github.com/QwenLM/qwen-code/pull/18592)、[#18624](https://github.com/QwenLM/qwen-code/pull/18624)）。

## 3. 社区热点 Issues（10 条）

1. **[#18342] Main CI 失败：E2E Tests — no test identified**（OPEN，95 条评论）
   CI 主分支 E2E 失败，虽为临时性报告（“Provisional”），但评论量最高，说明 CI 稳定性仍是团队高频关注点。
   https://github.com/QwenLM/qwen-code/issues/18342

2. **[#18252] Main CI 失败：E2E cron-tools.test.ts 等 +73**（CLOSED，64 条评论）
   涉及 cron 工具默认注册的 E2E 批量失败，已关闭，可作为 CI 失败归因的参考样本。
   https://github.com/QwenLM/qwen-code/issues/18252

3. **[#18258] Main CI 失败：Managed Agent gate — HostedMonitorRunFaultGatesIT 等 +28**（OPEN，56 条评论）
   MySQL 场景下的托管进程故障门禁失败，直指 Managed Agent 的可靠性测试。
   https://github.com/QwenLM/qwen-code/issues/18258

4. **[#18606] 外部 Workspace 删除无法结束未完成的首次预配**（P1，14 条评论）
   在首次 Runtime 预配未完成时请求 DELETE 无法收敛，属于真实嵌入宿主流程中的资源生命周期缺陷。
   https://github.com/QwenLM/qwen-code/issues/18606

5. **[#18631] 外部 Workspace 首轮文件操作停滞并丢失原始 Harness 附件**（P1，13 条评论）
   两个首轮 Session 的写文件 Turn 无法结束（一个停在 `turn.started`，一个 `glob` 后未到达 `write_file`），影响外部文件托管可用性。
   https://github.com/QwenLM/qwen-code/issues/18631

6. **[#15486] 自动压缩后下一次请求大小估算重复计算 pending tool result 并额外加 20K**（P1，11 条评论）
   导致 Turn 被中止或以 `max_tokens: 1` 发送，属上下文性能/Token 管理的核心 bug。
   https://github.com/QwenLM/qwen-code/issues/15486

7. **[#18514] 提案：为 Hosted Harness 启用拉取式调度**（P2，10 条评论）
   Hosted Harness 通过出站 HTTP 长轮询从 Java 控制面认领可运行 Session，并上报协议能力与可用槽位——今日调度改造的上游提案。
   https://github.com/QwenLM/qwen-code/issues/18514

8. **[#17854] AUTO 模式：服务器级 MCP 信任绕过 LLM 分类器**（P1，安全，4 条评论）
   已信任服务器上新增的工具可零审查执行，属结构性安全问题，值得安全敏感用户关注。
   https://github.com/QwenLM/qwen-code/issues/17854

9. **[#18667] MCP App 工具在重连时绕过执行器边界调用守卫**（P3，安全，4 条评论）
   “修复而不重放”的不变式仅声明未强制，MCP 安全路径仍存在缺口。
   https://github.com/QwenLM/qwen-code/issues/18667

10. **[#18651] 子代理 worktree 清理在成功运行后删除被 gitignore 的交付物**（P2，5 条评论）
    生成的 `reports/result.csv` 在任务成功后随 worktree 一并被删，影响子代理产出物可靠性。
    https://github.com/QwenLM/qwen-code/issues/18651

其他值得留意的：**[#18648]** 外部 Workspace 引导阶段间歇性拒绝 Worker 认领（P1）；**[#18460]** Managed Agent 拒绝带嵌入外部运行时客户端的 workspace 文件（P2）；**[#18562]** `/advisor` 模型选择器写入 settings.json 时引入空字节损坏配置。

## 4. 重要 PR 进展（10 条）

1. **[#18690] feat(managed-agent): 端到端打通 P1.2 holder 通道**
   在 #18684 请求存储与 #18688 SDK 传输层之上，让拉取式持有 Session 的调用以请求形式流转，是 #18514 提案的第 2 步。
   https://github.com/QwenLM/qwen-code/pull/18690

2. **[#18677] fix(serve): 让持久化的 worktree Session 走其所属 workspace**
   修正持久化 Serve 会话摘要与 workspace 归属的对应关系，checkout 信息保留在 worktree 元数据与 transcript 中。
   https://github.com/QwenLM/qwen-code/pull/18677

3. **[#18526] feat(extensions): 支持单存储多版本 workspace 扩展**
   同名扩展可在不同 workspace 安装不同版本，全局安装仍沿用原目录，workspace 版本共享用户本地存储。
   https://github.com/QwenLM/qwen-code/pull/18526

4. **[#18652] fix(core): 保留子代理 worktree 中被忽略的报告文件**
   清理前检查被忽略的交付物，发现报告则保留 checkout 与分支并回传位置，直接回应 #18651。
   https://github.com/QwenLM/qwen-code/pull/18652

5. **[#18679] fix(ci): 在长回答故障转移中保留 Runtime 身份**
   以持久本地 Runtime 注册启动两个 Broker，使替换后的 Broker 能先协调原 Workspace 绑定。
   https://github.com/QwenLM/qwen-code/pull/18679

6. **[#17474] feat(managed-agent): 将外部前台 Shell 接入 Broker 与控制面 [17357 B/2]**
   覆盖 Runtime Broker 的 dispatch/cancel/reconcile/close 栅栏与控制面 profile 协商。
   https://github.com/QwenLM/qwen-code/pull/17474

7. **[#18355] feat(review): 分层沙箱切换、CLI 能力门禁与外部内容白名单降级**
   完成分层审查沙箱推广的 Phase 2-A，将自动 PR 审查从单层容器加无沙箱回退切换为无条件分层失败关闭。
   https://github.com/QwenLM/qwen-code/pull/18355

8. **[#18470] fix(ci): 隔离 fork 审查的模型凭证**
   fork 审查改用作业级 GitHub token，而非维护者级 bot PAT，降低凭证泄露面。
   https://github.com/QwenLM/qwen-code/pull/18470

9. **[#18686] fix(ci): 用 bwrap 在自托管 runner 上隔离 /tmp**
   防止审查代理硬编码 `/tmp/verify-*` 等路径耗尽宿主 1M inode 的 tmpfs。
   https://github.com/QwenLM/qwen-code/pull/18686

10. **[#18676] fix(cli): 在下一个 Goal 轮次接纳排队的 Enter 输入**
    改善 Ink 终端中 Goal 运行期间的交互输入时序。
    https://github.com/QwenLM/qwen-code/pull/18676

其他：**[#15562]** 桌面端跨重启持久化 Web Shell 目录；**[#18681]** 为 `/verify-pr` 增加 MySQL 8.4 通用数据库验证配方；**[#18653]** 贡献指南新增“本地先过合并门禁”章节（含中文翻译）。

## 5. 功能需求趋势

- **托管智能体与调度架构**：拉取式调度、holder 通道、外部前台 Shell 接入等提案与 PR 密集出现，Managed Agent 正从放置模型向认领模型演进。
- **外部 Workspace 生命周期**：首次预配、删除收敛、引导期 Worker 认领构成当前最集中的 P1 缺陷簇。
- **上下文与 Token 管理**：自动压缩后的大小估算、32K 上下文自定义提供商的工具/系统负载裁剪与预检提示（[#12886](https://github.com/QwenLM/qwen-code/issues/12886)）持续被讨论。
- **Web Shell / 智能 UI**：状态化交互与智能 UI 补全（[#14019](https://github.com/QwenLM/qwen-code/issues/14019)）、触屏侧边栏后续项与历史草稿标签（[#18666](https://github.com/QwenLM/qwen-code/issues/18666)、[#18645](https://github.com/QwenLM/qwen-code/issues/18645)）。
- **扩展多版本与打包**：workspace 级多版本扩展；Arch Linux 打包对 Node 24/26 的兼容疑问（[#18601](https://github.com/QwenLM/qwen-code/issues/18601)）。
- **MCP 安全模型**：服务器级信任与调用守卫的执行缺口需要系统性收敛。

## 6. 开发者关注点

- **CI 噪音与稳定性**：多条高评论 Issue 均为自动生成的 CI 失败报告，且多为“临时性”判断，需减少重复报告、加快归因。
- **P1 缺陷集中在 Managed Agent 服务端**：外部 Workspace 的预配、文件写入与认领失败反复出现，是当前最痛的可用性瓶颈。
- **配置与数据安全**：`/advisor` 写入 settings.json 时产生空字节损坏（[#18562](https://github.com/QwenLM/qwen-code/issues/18562)），影响配置文件可信度。
- **子代理产出物丢失**：worktree 清理误删 gitignore 交付物，已有对应修复 PR。
- **安全审查缺口**：MCP 信任与重连重放不变式“声明未强制”，需要从结构上保证而非依赖路径差异。
- **自托管基础设施卫生**：fork 凭证隔离、runner `/tmp` 隔离与 ECS runner 版本陈旧（[#17085](https://github.com/QwenLM/qwen-code/issues/17085)）反映对共享基础设施隔离的持续投入。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报（2026-11-29）

> 数据来源：github.com/Hmbown/DeepSeek-TUI（数据中的 Issue/PR 链接均指向 codewhale-hq/Codewhale）。过去 24 小时无新版本发布，共 3 条 Issue、3 条 PR 更新。

## 1. 今日速览

今日没有新版本发布，社区动态集中在**安全边界与策略执行的实际行为与文档不符**：两条 New Issue（#7575、#7576）指出路径规则、工作区边界、read deny-list 与钩子审批策略对 `bash`、MCP 工具、子代理等路径覆盖不足。同时 v0.10.5 的简化与稳定性工作继续推进，包括 ACP 残留进程回收（#7524）与多项低风险简化（#7520）。

## 2. 版本发布

过去 24 小时无新 Release。

## 3. 社区热点 Issues（本期数据共 3 条，全部列入）

**#6969 [OPEN] 延迟工具箱逐出在 provider prompt caching 下经济净负**（asto18089，创建 2026-10-13，更新 2026-11-29，7 条评论）
- 核心论点：deferred-toolbox 逐出机制会导致全前缀重新 prefill 与写入溢价，并留下永久性 stale recovery 记录，且预算对 wire-byte 不敏感。
- 重要原因：评论数最多，是当前唯一持续讨论中的 Issue，直接影响付费 provider 场景的成本模型与 v0.10.4 的调度安排（摘要提及 release routing 目标为 v0.10.4，计划未定日期）。
- 链接：codewhale-hq/Codewhale Issue #6969

**#7576 [OPEN] 阻塞钩子跳过子代理、`approval_policy = "never"` 让位于 allow 规则、名为 `write`/`edit` 的规则不匹配任何内容、文件读取与检查存在竞态**（Android-Login-Analysis，创建/更新 2026-11-29，0 评论）
- 核心内容：四项设置的实际行为弱于文档或名称所示，涉及 sandbox、tools、mcp、core，平台为 Linux。
- 重要原因：属于审批与沙箱安全语义缺陷，可能造成"看起来被禁止、实际被放行"的风险，对依赖钩子做安全管控的用户影响直接。
- 链接：codewhale-hq/Codewhale Issue #7576

**#7575 [OPEN] 路径规则、工作区边界、read deny-list 与 repository law 不覆盖 `bash` 或 MCP 工具，文档基本未说明**（Android-Login-Analysis，创建/更新 2026-11-29，0 评论）
- 核心内容：多项文件限制只拒绝内置文件工具，同一文件仍可通过 `bash`（也包括后台任务）与 MCP 工具访问；同时带有 documentation 标签。
- 重要原因：与 #7576 同源（同一作者、同日提交），共同指向"限制可被旁路"和"文档未披露"两类问题。
- 链接：codewhale-hq/Codewhale Issue #7575

## 4. 重要 PR 进展（本期数据共 3 条，全部列入）

**#7524 [OPEN] fix(acp): 回收逃逸的代理后代进程、上报登录状态、对外部拒绝做类型化**（Hmbown，创建 2026-11-24，更新 2026-11-29）
- 内容：补齐 #7504 遗留的 CW-8373 三部分（v0.10.3 的 ACP 资格认证）。包括停止或中断时回收 worker host 上的残留代理进程、上报 sign-in 状态、对外部拒绝进行类型化处理。
- 链接：codewhale-hq/Codewhale PR #7524

**#7520 [OPEN] 0.10.5 simplify：统一凭据解析器、统一 reviewed-facts 表、清理死代码调用、移除 skills 的 `listing_*` 开关**（Hmbown，创建 2026-11-24，更新 2026-11-29）
- 内容：从 #7486 中挑选的四项低风险简化。摘要说明自本 PR 打开以来，main 已直接落地其中三项（`api_key_env` resolver、reviewed facts 仅保留在 `catalog_corrections.json`、以及第三项未完整显示）。
- 链接：codewhale-hq/Codewhale PR #7520

**#7577 [OPEN] fix(tui): 保留尖括号包裹的 Markdown 超链接**（ZainnQureshii，创建/更新 2026-11-29，标注 contributor:external）
- 内容：修复 `[label](<url>)` 形式链接在终端无法打开目标的问题（例如含括号的 Wikipedia URL），属于 TUI 渲染层修复。
- 链接：codewhale-hq/Codewhale PR #7577

## 5. 功能需求趋势

基于本期有限的 3 条 Issue，可提炼出以下方向（样本量小，结论仅供参考）：

- **策略执行一致性（主要方向）**：#7575 与 #7576 均要求路径规则、工作区边界、read deny-list、repository law、审批钩子对 `bash`、后台任务、MCP 工具、子代理等所有执行路径一致生效，而非仅作用于内置文件工具。
- **文档与行为对齐**：#7575 带 documentation 标签，社区期望文档明确说明哪些限制不覆盖哪些工具。
- **成本与缓存感知调度**：#6969 关注逐出/再准入机制在 provider prompt caching 下的经济性，以及 wire-byte 敏感的预算。
- **稳定性与收敛**：#7524（进程残留回收）、#7520（简化、清理死代码）体现出对运行时整洁度与配置面收敛的持续需求。

## 6. 开发者关注点

- **"限制可被旁路"是当前最集中的痛点**：文件级限制对 `bash` 与 MCP 工具失效，且文档基本未披露，用户难以判断真实安全边界。
- **配置项名实不符**：`approval_policy = "never"` 仍让位于 allow 规则、名为 `write`/`edit` 的规则不匹配任何内容、`tool_call_before` 钩子退出 2 时被跳过子代理——多项设置行为弱于名称或文档承诺。
- **竞态问题**：文件读取与其检查之间存在竞态，属于安全相关时序缺陷。
- **缓存经济性需量化**：社区要求对逐出/再准入做经济性资格评估（#6969），并关注永久 stale recovery 记录带来的长期负担。
- **简化与去冗余**：维护者侧（Hmbown）通过 #7520 收敛凭据解析与配置开关，反映配置面膨胀后的维护压力。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*