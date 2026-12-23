# AI CLI 工具社区动态日报 2026-12-23

> 生成时间: 2026-12-23 17:23 UTC | 覆盖工具: 9 个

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

# AI CLI 工具生态横向对比报告

**日期：2026-12-23** ｜ 数据来源：各工具 GitHub 仓库过去 24 小时社区动态

---

## 1. 生态全景

今日生态整体呈现"**回归与稳定性治理优先于新功能**"的态势：Claude Code 与 OpenAI Codex 均以补丁版本或预发布通道推进，未引入重大特性；社区讨论高度集中于突发回归（Chrome 拦截、VS Code 上下文膨胀、Windows 沙箱提权失败）与资源泄漏类缺陷（Windows 凭据库被塞满、MCP 无超时导致会话卡死）。与此同时，**Agent/Subagent 的可靠性成为横跨多个工具的最大共识议题**——MAX_TURNS 误报成功、审批语义不可靠、静默失败被反复提及。MCP 已从"能否接入"跨入"接入后能否治理"的阶段，权限粒度、超时机制、企业白名单成为新的工程必修课。桌面端（Rune、Skydive、Pi Roam）与 SDK 可编程集成则是本轮迭代的两条主要增长线，能力扩展速度明显快于跨平台稳定性收敛。

---

## 2. 各工具活跃度对比

| 工具 | Issue 数（24h 更新） | PR 数（24h 更新） | Release 情况 | 主要平台/验证方式 |
|---|---|---|---|---|
| **Claude Code** | Top 10 + 4 条补充 | 10 条（全部关闭，同一贡献者） | **2 个补丁版**：v2.1.356 / v2.1.357（仅缺陷修复） | GitHub 仓库（anthropics/claude-code） |
| **OpenAI Codex** | Top 10 + 5 条补充 | 10 条 + 4 条补充（TS/Python SDK 为主线） | **1 个正式版**：rust-v0.180.0；alpha.2–alpha.10 密集预发布 | GitHub 仓库（openai/codex） |
| **Gemini CLI** | Top 10 + 6 条补充（均带 maintainer-only 标签） | 10 条 OPEN + 4 条 CLOSED | 无新 Release | GitHub 仓库（google-gemini/gemini-cli） |
| **GitHub Copilot CLI** | Top 10 + 7 条补充 | **仅 1 条**（#5548 OPEN 逾一月） | **3 个预发布**：v1.0.130-4 / -5 / -6 | GitHub 仓库（github/copilot-cli） |
| **Kimi Code CLI** | 无活动 | 无活动 | 无 | GitHub 仓库（MoonshotAI/kimi-cli） |
| **OpenCode** | 10 条 + 6 条补充 | 10 条 + 文档 1 条（cli-rs 移植为主） | 无新 Release | GitHub 仓库（anomalyco/opencode） |
| **Pi** | 10 条 + 9 条补充 | 10 条 + 4 条补充 | 无新 Release（在网 1.11.0） | GitHub 仓库（earendil-works/pi） |
| **Qwen Code** | Top 10 + 6 条补充（含 bot CI 报告） | 10 条 + 4 条补充 | **1 个 nightly**：v0.31.0-nightly.20261222 | GitHub 仓库（QwenLM/qwen-code） |
| **DeepSeek TUI** | **仅 6 条**（源数据标注） | 9 条已合并 + 1 条待审 + 3 条其他 | 无新 Release（在网 0.10.6） | 仓库指向 codewhale-hq/Codewhale |

**活跃度分布要点**：
- **发布节奏**：Copilot CLI（3 个预发布）、Codex（1 正式 + 8 alpha）、Claude Code（2 补丁）、Qwen Code（1 nightly）共 4 家有实质发布动作。
- **PR 活跃度**：Gemini CLI 与 Codex 的 PR 讨论密度最高；Copilot CLI 仅 1 条 PR，说明其贡献者吞吐明显更低。
- **数据来源差异**：Claude Code、DeepSeek TUI 的 PR 状态以"关闭而非合并"呈现，与 Codex 的"推进中"不同；各工具 Issue 编号跨度差异巨大（Claude Code 已达 #119841，Copilot CLI 仅 #5846），但编号本身不构成可比性指标，需结合评论量判断讨论密度。

---

## 3. 共同关注的功能方向

| 方向 | 涉及工具 | 具体诉求 |
|---|---|---|
| **成本/上下文可观测性** | Claude Code（#116934 上下文膨胀、#81691 向模型暴露 token 计量）、Gemini CLI（#19561 每轮约 36.6k token 基线、#22745 AST 感知降轮次）、Codex（0.180.0 `--effort`/`--verbosity`）、Copilot CLI（#4638 上下文窗口被高估） | 从"抱怨账单"转向要求**结构化成本控制接口**：预算下发给模型、上下文按需收窄、能力元数据准确 |
| **Agent/Subagent 可靠性** | Gemini CLI（#22323 MAX_TURNS 误报成功、p1）、Copilot CLI（#5843 agent 未完成审计即下结论）、Claude Code（#95764 模型行为静默变更）、Codex（#52503 审批状态机） | **失败必须可见**：错误状态不得伪装为成功；行为变更需前向通知 |
| **MCP 治理与权限** | OpenCode（#75500 无 per-request 超时致会话永久卡死、#54100 企业白名单）、Copilot CLI（#5830/#5846 skill 权限模型异常、审批噪音）、Gemini CLI（#30883 stdio MCP 沙箱加固）、Pi（#13485 mcp.json 与 CLI 对齐） | 从"能连上"进入"断连可恢复、可治理、一次授权按作用域生效" |
| **会话连续性/会话作用域** | Claude Code（#11455 会话交接，持续一年高热）、Copilot CLI（#4704 按 cwd 过滤、#5836 超大会话恢复卡死、#5443 worktree 不回收）、OpenCode（#51213 共享目录抢占、#60839 休眠后丢窗） | 稳定命名、cwd/branch 暴露、按目录管理、跨进程状态一致性 |
| **认证与凭据管理** | Copilot CLI（#5611 macOS Entra 登录窗无法输入、#5591 Windows 凭据库被塞满、#5840 token 被拒）、Claude Code（#29910 内置密钥管理）、Codex（#70221/#70217 多 OAuth 凭证） | 企业身份链路端到端可用 + 凭据清理机制 + 多实例凭证管理 |
| **桌面端/跨平台一致性** | Codex（#69290/#68518 Skydive 两平台连接失败、#68349 请求 Linux 版）、Copilot CLI（Windows 沙箱回归、Intune 部署）、OpenCode（Wayland 无边框、NVDA 标题空白）、Pi（Windows 弹窗、Zellij 滚轮） | 能力扩展需配套平台稳定性收敛；无障碍与平台细节成为主要反馈源 |
| **Chat 输入/交互手感** | Claude Code（#71369 标签页状态、#79706 图片协议）、Codex（#70261 Vim 模式）、Pi（reduced-motion、光标跳回、IME 处理）、OpenCode（#55152 输入框缩放） | TUI 与 composer 的编辑手感、可发现性进入竞争点 |
| **严格的工具/权限白名单** | Claude Code（#54103 allowed-tools 缺失、#54094 插件路径含空格分词）、OpenCode（#75695 非法 tool schema 致 LM Studio 400）、Gemini CLI（#24246 工具过多触发 400） | 声明与实际行为偏差、schema 严格校验应纳入自动化测试 |

---

## 4. 差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 技术路线特征 |
|---|---|---|---|
| **Claude Code** | 官方插件/文档体系、TUI 富媒体、多 agent 协作 | 电商/广告投放、企业内网等高阻塞场景的专业用户 | 补丁式稳态发布；插件脚手架（hookify/commit-commands）暴露文档与实现漂移，需以校验式文档替代手写描述 |
| **OpenAI Codex** | **SDK 可编程集成**（TS 迁移至 `codex app-server` + function tools、Python Pydantic `output_type`）、推理强度细粒度控制 | 宿主应用嵌入、平台化集成团队 | 宿主应用导向：保留 `run()`/`runStreamed()` API 同时替换底层传输；桌面端（Skydive）跨平台补齐节奏快于稳定性 |
| **Gemini CLI** | Agent/Subagent 评测与可观测性、AST 感知代码理解、浏览器 agent | 长时任务、多工作区工程团队 | 内部工作流（`maintainer only` + `workstream-rollup` 标签）；大量安全加固 PR（stdio MCP 沙箱、Whisper SHA-256、trust 规则优先级） |
| **GitHub Copilot CLI** | 企业身份（Entra）、Windows/PowerShell 集成、插件与 MCP | 企业批量部署（Intune）、Microsoft 生态内开发者 | 预发布高频但 PR 吞吐极低；缺陷集中于认证链路与并发存储（`COPILOT_HOME` 文件锁） |
| **OpenCode** | 桌面端（v2 / Rune）交互与无障碍、**Rust CLI（`cli-rs`）双实现对齐** | 桌面重度用户、开源社区贡献者 | `cli-rs` 并行维护上游 TS 实现，当日 5+ 条移植 PR；MCP 可靠性与企业策略为下一阶段重点 |
| **Pi** | Pi Roam（Web/Mac 界面）打磨、Provider 适配层、上下文压缩控制权 | 桌面 + 终端混合用户、Obsidian 等笔记生态用户 | 进入可用性打磨期：当日十余个 roam Issue/PR 闭环；WebKit 与 Windows 为缺陷富集区 |
| **Qwen Code** | **Managed Agent 服务化与多租户治理**、Web Shell 作为主要交互前台 | 平台化部署、多租户服务运营方 | 投入最集中于服务端（双面多租户状态、层级工作区指令、会话删除批处理）；CI 噪声成为首要注意力消耗 |
| **DeepSeek TUI** | MCP 配置安全、Bridge 集成层（钉钉/微信/webhook）可靠性、简体中文文档治理 | 中文用户、IM 集成场景 | 自研集成被生产场景倒逼加固（当日 4 个 Bridge 修复）；本地化缺少 CI 门禁已被维护者显式记为欠账 |
| **Kimi Code CLI** | — | — | 过去 24 小时无活动，当日无法评估 |

---

## 5. 社区热度与成熟度

**高热度、讨论密集（社区活跃度高）**
- **Claude Code**：#114233 单条 276 评论 / 378 赞，为全生态讨论量最高的 Issue，且已持续近三周未关闭；#11455 持续一年高热。
- **Qwen Code**：CI 失败 bot 报告评论量达 226 与 129，虽属流程噪音但反映流水线在生产级使用中被持续关注。
- **OpenCode**：#4283 累计 162 评论 / 140 赞并今日关闭，为跨年长线讨论；#60839、#51213 等"会话失联"类问题点赞密度高。
- **OpenAI Codex**：#62732 单个 issue 75 赞（本日点赞最高），Windows 相关问题在评论榜前 10 中占 5 条。

**成熟稳定、活动收敛**
- **Pi**：当日十余个 Issue/PR 闭环，多为 reduced-motion、光标跳回、文案质量等细节，属**成熟期打磨**特征。
- **DeepSeek TUI**：仅 6 条 Issue 更新、9 个 PR 合并，节奏紧凑且多为定点修复，社区规模较小但维护响应快（P1 缺陷当日即合并修复）。
- **Gemini CLI**：Issues 均带维护者内部标签，说明社区可见度被有意收窄，反馈渠道以内部工作流为主。

**快速迭代阶段**
- **OpenAI Codex**：0.180.0 正式版 + alpha.2 至 alpha.10 连发，主线大规模合并中；TS SDK 架构实质转向（`codex exec` → `codex app-server`）。
- **GitHub Copilot CLI**：3 个预发布同日发布，但 PR 仅 1 条且已 OPEN 逾一月，呈"版本迭代快、外部贡献收敛慢"结构。
- **OpenCode**：`cli-rs` 双实现并行维护，当日 5+ 条移植 PR，工程主线之一是双实现一致性。
- **Qwen Code**：Managed Agent 服务层多个 P0/P1 提案与大面积性能优化并行，属投入最集中的重构窗口。

**成熟度风险提示**
- 回归问题在多个工具同日出现（Claude Code #116934、Codex #69384、Copilot CLI #5836、OpenCode #74880、Pi #13570），说明**升级前缺少可回滚基线与影响范围说明**是生态共性问题，跨版本兼容性验证普遍不足。

---

## 6. 值得关注的趋势信号

**1. "静默失败"是当前最强的负面反馈信号**
Gemini CLI #22323（MAX_TURNS 报成功）、Copilot CLI #5843（未完成审计即下结论）、Pi #10956（cacheWarming 静默失效）、Qwen Code #21886（后台通知写入错误会话）、DeepSeek TUI #7917（MCP 同名覆盖却回报 "added"）——五个工具在同一天暴露同类问题。
**参考价值**：评审 AI 工具时，"错误是否显式上报、中断是否可检测"应作为与功能覆盖度并列的选型指标；自动化无人值守工作流的可行性直接取决于此。

**2. 成本治理正从"账单抱怨"转向"工程接口"**
Claude Code #81691 要求向模型暴露实时预算与按任务计量，Gemini CLI #19561 关注每轮上下文基线，Codex 0.180.0 将推理强度/verbosity/reasoning-summary 暴露给本地命令，Copilot CLI #4638 指出上下文窗口被高估。
**参考价值**：可预期一年内"上下文预算 API + 按会话生效的推理配置"将成为标配；集成方应预留配置入口，避免成本不可控。

**3. 审批（Approval）语义是三平台共性薄弱环节**
Copilot CLI #5830/#5846（skill 审批噪音）、Codex #52503/#16911（"Always allow" 未被尊重）、Claude Code #54103/#54094（allowed-tools 与路径引用偏差）——"一次授权、按作用域生效"是共同诉求。
**参考价值**：严格权限模式下的白名单完整性（工具声明 vs 实际调用）应纳入采购验收测试；否则生产交互会被审批打断。

**4. MCP 进入"治理期"，超时与隔离是硬需求**
OpenCode #75500（无 per-request 超时致会话永久卡死）、#54100（企业白名单）、Gemini CLI #30883（stdio MCP 沙箱）、Copilot CLI #5840（远程 MCP token 被拒）。多个工具的严重缺陷均集中在 MCP 连接与凭证链路。
**参考价值**：多进程/远程 MCP 场景下，"断连可恢复"比"支持更多 server"更重要；建议在自建集成中主动加超时与重试边界。

**5. 多实例并发暴露存储层设计欠账**
Copilot CLI #5838（共享 `COPILOT_HOME` 5 秒文件锁超时）、Codex #69145（catalog > 128 MiB 致 TUI 断连）、OpenCode #51213（共享数据目录抢占会话）、Gemini CLI #30932（清理误删活跃会话）。
**参考价值**："单人多会话 + 后台子代理"已成常见工作流，但多数工具的存储与调度层尚未为此设计；团队部署前需实测并发写入路径。

**6. 文档与实现漂移可用 CI 门禁治理**
Claude Code 当日 10 个关闭 PR 中，3 条为 README/manifest 描述与命令实现脱节（#79150、#79149、#54424），另 4 条为插件脚手架可用性（#79148、#79140、#79131、#54429）。DeepSeek TUI #7802/#7927 则暴露本地化缺少合并前门禁。
**参考价值**：以"由 CI 校验的文档"替代手写能力描述，可同时消除贡献者与用户两侧的排查成本。

**7. 平台差异仍是最大 bug 来源，Windows 与 WebKit 为缺陷富集区**
Codex Windows 相关占评论榜前 10 的 5 条（含版本间回归）；Copilot CLI 高热度缺陷全部与 Windows/macOS 特定行为相关；Pi 的 IME keyCode 229、detached 子进程弹窗、WebKit 滚动锚定集中在同两个平台组合；OpenCode 三平台同日均有新反馈。
**参考价值**：跨平台工具选型时，应把"目标平台是否有可用对照基线版本"作为风险项；迁移到新版本前优先确认自身平台路径。

**8. SDK 化是工具嵌入宿主应用的主路径**
Codex 的 TS SDK 迁移 + function tools、Python SDK 的 Pydantic `output_type`，与 OpenCode `cli-rs` 双实现对齐、Qwen Code 将 `qwen serve` 从 CLI 包抽离（#19476，197 处跨模块引用）方向一致。
**参考价值**：计划将 AI CLI 嵌入自有系统的团队，可优先评估已提供稳定编程接口与结构化输出能力者；同时注意接口仍在演进（Codex 明确为"实验性 function tools"）。

**9. 本地化与文档基础设施正在被当作工程质量问题处理**
DeepSeek TUI 的 EPIC 重建（#7802）与合并前审校缺失（#7927）、Qwen Code 的层级工作区指令（#22144）、Gemini CLI 的自定义命令冲突规则文档化（#31025），显示文档与多语言支持正从"附属品"转为有 tracking 记录的正式工作项。
**参考价值**：对中文团队，本地化质量的长期演化值得纳入供应商评估的软性维度。

---

*说明：本报告严格依据所提供各工具社区动态摘要整理，未作外部信息补全。各工具 Issue/PR 编号跨度、评论量级差异较大，跨工具对比以"讨论密度与缺陷性质"为准，编号数值不具可比性。Kimi Code CLI 当日无活动，不参与趋势归纳。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
数据来源：github.com/anthropics/skills，数据截止 2026-12-23

> 说明：本次抓取中，PR 评论数均返回 undefinied/undefined，无法按评论数排序。以下"热门 Skills"以 Issues 相关讨论热度（评论数）+ PR 更新活跃度作为代理指标，并注明数据局限。所有 PR 状态均为 OPEN（数据中未见 merged 记录）。

---

## 1. 热门 Skills 排行（PR，关注度最高）

| # | Skill / PR | 功能 | 社区讨论热点 | 状态 | 链接 |
|---|---|---|---|---|---|
| 1 | **pyxel** (#525) | 用 Python 做复古游戏开发（2D、像素画、精灵动画、tilemap），接入 example-skills 插件市场 | 长期活跃，最后更新 2026-12-13，跨度自 3 月起持续被维护，是列表中生命周期最长的社区 Skill 提案 | OPEN | [PR #525](https://github.com/anthropics/skills/pull/525) |
| 2 | **docx**（#1792 / #1734） | 修复 `accept_changes.py` 在 LibreOffice 超时时误报成功，仅在确认 `w:ins`/`w:del` 修订标记消除后才报告成功；另检测孤立批注 | 文档类 Skill 的"静默失败"问题成集中痛点，多个 PR 围绕 docx 可靠性 | OPEN | [PR #1792](https://github.com/anthropics/skills/pull/1792) · [PR #1734](https://github.com/anthropics/skills/pull/1734) |
| 3 | **mcp-builder** (#1742 / #2211) | 适配 `mcp>=2.0.0` 的 `streamable_http_client` 重命名与自定义 header；评估运行不完整时改为报错而非打分/崩溃 | MCP 2.x 破坏性变更引发的适配需求，与技术社区 MCP 相关 Issue 呼应 | OPEN | [PR #1742](https://github.com/anthropics/skills/pull/1742) · [PR #2211](https://github.com/anthropics/skills/pull/2211) |
| 4 | **skill-creator** (#1298 / #1997 / #1681) | 隔离触发评估、处理 Windows 与运行时失败；正确解析 YAML frontmatter 标量；支持 `package_skill.py` 直接执行 | 元 Skill 自身稳定性是最大社群焦点，直接关联 Issues #556/#1352/#1383 | OPEN | [PR #1298](https://github.com/anthropics/skills/pull/1298) · [PR #1997](https://github.com/anthropics/skills/pull/1997) · [PR #1681](https://github.com/anthropics/skills/pull/1681) |
| 5 | **notion-spec-to-implementation** + **quantitative-resume-auditor** (#1245) | 将产品/技术规格转化为可实现的 Notion 任务，含验收标准；简历量化审计 | 工作流自动化类 Skill，最后更新 2026-10-15 | OPEN | [PR #1245](https://github.com/anthropics/skills/pull/1245) |
| 6 | **md2video-audio** (#1703) | 零成本将 Markdown 编译为带拟人配音的 MP4 视频 | 内容生产型 Skill，体现"Markdown 一键多模态输出"趋势 | OPEN | [PR #1703](https://github.com/anthropics/skills/pull/1703) |
| 7 | **proofcore-contract-auditor** (#1771) | 面向 Web3，静态分析 Solidity/Rust 合约并将审计证明锚定至 TON 区块链 | 垂直领域（智能合约）审计型 Skill，更新频繁 | OPEN | [PR #1771](https://github.com/anthropics/skills/pull/1771) |
| 8 | **document-typography** (#514) | 文档排版质控：避免孤字换行、段首标题落页底、编号错位 | 文档质量类，虽创建较早（3 月）仍被引用 | OPEN | [PR #514](https://github.com/anthropics/skills/pull/514) |

---

## 2. 社区需求趋势（来自 Issues）

按评论热度排序的需求方向：

1. **信任边界与安全** — Issue #492（47 评论，最高）指出社区 Skill 使用 `anthropic/` 命名空间冒充官方 Skill，存在信任边界滥用风险，属社区第一关注点。[Issue #492](https://github.com/anthropics/skills/issues/492)
2. **Skill 共享与组织协作** — Issue #228（17 评论，👍8）希望 Claude.ai 支持组织内共享 Skill 库，而非手动下载 `.skill` 文件再上传。[Issue #228](https://github.com/anthropics/skills/issues/228)
3. **评估/触发机制可靠性** — Issue #556（13 评论，👍7）`run_eval.py` 触发率 0%；#1352 并行 worker 交叉匹配 UUID 造成假阴性；#1383 skill-creator 多个 benchmark 静默失败。反映社区对 Skill 可测性诉求强烈。[Issue #556](https://github.com/anthropics/skills/issues/556) · [Issue #1352](https://github.com/anthropics/skills/issues/1352) · [Issue #1383](https://github.com/anthropics/skills/issues/1383)
4. **Agent 记忆/上下文压缩** — Issue #1329 提出 `compact-memory` 符号化表示以压缩长程 Agent 状态；Issue #1487 则指出 `claude-api` Skill 单次注入约 156k tokens 耗尽上下文，凸显上下文效率需求。[Issue #1329](https://github.com/anthropics/skills/issues/1329) · [Issue #1487](https://github.com/anthropics/skills/issues/1487)
5. **AI 输出质量治理** — Issue #1385 提出三闸门流水线（预任务校准 → 对抗审查 → 交付验证）；Issue #412 提案 `agent-governance`（策略执行、威胁检测、审计）。[Issue #1385](https://github.com/anthropics/skills/issues/1385) · [Issue #412](https://github.com/anthropics/skills/issues/412)
6. **文档/表格类 Skill 稳定性** — Issue #189（文档与示例插件内容重复导致上下文重复）、#1120（xlsx `recalc.py` 在 Windows 因 `AF_UNIX` 崩溃）、#2064（theme-factory 描述缺"何时使用"）。[Issue #189](https://github.com/anthropics/skills/issues/189) · [Issue #1120](https://github.com/anthropics/skills/issues/1120) · [Issue #2064](https://github.com/anthropics/skills/issues/2064)
7. **平台级账号功能** — Issue #1143（👍22，点赞最高）请求支持修改账号邮箱以防工作区数据丢失，属跨平台需求而非 Skill 本身。[Issue #1143](https://github.com/anthropics/skills/issues/1143)

**方向归类**：工作流自动化（Notion 规格→任务）、质量治理/审查（对抗审查、治理）、评估测试工具链、上下文效率、文档可靠性、垂直领域专业 Skill（Web3 审计）。

---

## 3. 高潜力待合并 Skills（活跃但未合并）

- **skill-creator 系列修复**（#1298、#1997、#1681）：三者对应高热度 Issues，且 UP 指问题可复现，但均无 close 关键词，合并进度受 issue 闭环影响，属"高影响但需要维护者推动"。[PR #1298](https://github.com/anthropics/skills/pull/1298) · [PR #1997](https://github.com/anthropics/skills/pull/1997) · [PR #1681](https://github.com/anthropics/skills/pull/1681)
- **mcp-builder #1742**：直接对应 MCP 2.x 兼容性，若 mcp 2.x 广泛部署，优先级高。[PR #1742](https://github.com/anthropics/skills/pull/1742)
- **webapp-testing #1980**（安全，移除 `shell=True` 命令注入面）/[PR #1980](https://github.com/anthropics/skills/pull/1980)；**web-artifacts-builder #2214**（锁定 `react-resizable-panels` 主版本 3）/ [PR #2214](https://github.com/anthropics/skills/pull/2214)；**pdf #2212**（保留 `/Kids` 子控件的可填字段）/ [PR #2212](https://github.com/anthropics/skills/pull/2212)——均出自同一贡献者近期（2026-11）提交，更新至 12-22，是近期最活跃的一批小修复。
- **docs #2108**：澄清 document skills 快照状态与同步关系，属仓库治理类，低风险易合。[PR #2108](https://github.com/anthropics/skills/pull/2108)

---

## 4. Skills 生态洞察

**一句话总结**：当前社区最集中的诉求不是"要更多新 Skill"，而是**要让已有 Skill 可信、可测、可共享**——即命名空间信任边界安全、触发评估链路的正确性（skill-creator/run_eval）、以及组织级共享能力，其次才是垂直领域（Web3、视频、工作流）的新 Skill 覆盖。

---

*数据局限提示：PR 评论数与 👍 在本批数据中缺失（均显示 undefined/0），因此"热门排行"基于更新活跃度与关联 Issue 热度推断，非严格评论数排序。所有列出的 PR 在数据中均为 OPEN 状态。*

---

# Claude Code 社区动态日报 · 2026-12-23

> 数据来源：github.com/anthropics/claude-code ｜ 过去24小时 Releases / Issues / PRs

## 1. 今日速览

今日发布两个仅含"Bug 修复与可靠性改进"的补丁版本（v2.1.356、v2.1.357），无新功能。社区最激烈的讨论仍是 "Claude in Chrome 全面拦截 amazon.com"（#114233，276 条评论、378 赞），从 12 月 5 日持续至今仍未关闭；同时 VS Code 扩展 2.1.346 引入的上下文膨胀回归（#116934）被多方复现，成为成本敏感用户的核心关切。另有 10 个 PR 集中关闭，全部来自同一贡献者的文档/脚本/插件修复，说明仓库出现了一轮小范围清理合并。

## 2. 版本发布

| 版本 | 变更 |
|---|---|
| v2.1.357 | Bug fixes and reliability improvements |
| v2.1.356 | Bug fixes and reliability improvements |

两个版本均未列出具体修复条目，仅声明"缺陷修复与可靠性改进"。结合 #116934 中用户指出的 2.1.346 → 2.1.339 回滚现象，建议升级前先确认自身工作流是否仍受该回归影响，必要时保留可回滚版本。

## 3. 社区热点 Issues（Top 10）

1. **[#114233] Claude in Chrome 全面拦截 amazon.com（OPEN）** — 276 评论 / 378 赞
   https://github.com/anthropics/claude-code/issues/114233
   12 月 5 日起所有 amazon.com 地址（Amazon Ads、KDP 报表、商品页）均报 "not allowed due to safety restrictions"，而 12 月 4 日晚间仍正常。这是今日热度最高的 issue，近三周未解决、评论数持续攀升，属于直接影响电商/广告投放工作流的平台级故障，值得最高优先级关注。

2. **[#116934] VS Code 扩展 2.1.346 起 Bash 工具结果膨胀 3–7 倍，上下文增长约 2.4 倍（OPEN）** — 34 评论 / 60 赞
   https://github.com/anthropics/claude-code/issues/116934
   带复现步骤，回滚到 2.1.339 即恢复正常。涉及 area:cost 与 area:tools，直接放大 token 消耗，是成本敏感团队当前最需要规避的回归。

3. **[#11455] 会话交接 / 连续性支持（OPEN）** — 64 评论 / 29 赞
   https://github.com/anthropics/claude-code/issues/11455
   2025 年 11 月提出、至今仍在活跃讨论。长期高讨论度说明"跨会话上下文延续"是社区公认的能力缺口。

4. **[#93201] 内置浏览器忽略内部主机名白名单（*.habifino.local）（OPEN）** — 28 评论 / 58 赞
   https://github.com/anthropics/claude-code/issues/93201
   每个动作都弹出 "Site-level permissions are disabled for this site"。企业内网/内控环境用户的高频受阻点，点赞数反映覆盖面广。

5. **[#29910] 内置密钥管理 + 可选第三方集成（OPEN）** — 22 评论 / 43 赞
   https://github.com/anthropics/claude-code/issues/29910
   跨 TUI 与安全领域的长期功能请求，指向"凭据管理产品化"的诉求。

6. **[#95764] Opus 5 工具调用间的叙述文本被折叠为 thinking 块（OPEN）** — 17 评论 / 20 赞
   https://github.com/anthropics/claude-code/issues/95764
   自 9 月 11 日起，代码块被丢弃、Desktop 端完全不可见，而模型误以为用户已看到。这是影响可解释性与协作可靠性的模型层行为回归。

7. **[#81691] 向模型暴露实时订阅预算与按任务 token 计量（OPEN）** — 13 评论 / 6 赞
   https://github.com/anthropics/claude-code/issues/81691
   让模型能"规划会话"而非靠猜。与 #116934 形成呼应：社区希望在成本维度上获得可控性。

8. **[#71369] 终端标签页标题反映 agent 状态（未读/活跃）（OPEN）** — 12 评论 / 1 赞
   https://github.com/anthropics/claude-code/issues/71369
   面向 tmux/终端用户的多会话可见性需求，典型的低成本高体验收益请求。

9. **[#79706] 支持终端图形协议实现内联图片显示（OPEN）** — 10 评论 / 19 赞
   https://github.com/anthropics/claude-code/issues/79706
   TUI 体验方向的代表性需求，反映终端用户对富媒体输出的期待。

10. **[#119841] Desktop (macOS) 主窗口卡在 Cloudflare Turnstile 403 循环（OPEN，标记 invalid）** — 7 评论 / 1 赞
    https://github.com/anthropics/claude-code/issues/119841
    当日新建 issue，版本 19.56994.1，与 #119808 同类。虽被标记 invalid，但属于登录阻断类问题，需确认是否为区域性/环境性问题。

其他值得扫一眼的：#109648（Desktop 会话菜单无法键盘打开）、#118428（持久化 /voice 默认音色）、#116854（语音通话中转写内容堆积为排队消息）、#101702 / #112482（多 agent 场景下的会话识别与跨用户 agent 消息）。

## 4. 重要 PR 进展（10 条，均已于 2026-12-22 关闭）

1. **[#79150] docs: 对齐 code-review README 与实际校验式命令**
   https://github.com/anthropics/claude-code/pull/79150
   README 仍在描述 git blame 流水线、0–100 置信度打分与 80 阈值，而命令已不再实现这些逻辑。

2. **[#79149] docs: 对齐 commit-push-pr README 声明的能力**
   https://github.com/anthropics/claude-code/pull/79149
   文档称"分析分支所有提交""生成测试计划清单"，实际命令仅注入 `git status` 与 `git diff HEAD`。

3. **[#79148] fix: 示例规则文件名补齐必需的 hookify. 前缀**
   https://github.com/anthropics/claude-code/pull/79148
   hookify 加载器仅发现 `.claude/hookify.*.local.md`，而随附的 4 个示例均缺前缀，导致示例开箱不可用。

4. **[#79140] fix: 用 disable-model-invocation 隐藏 ralph-wiggum 命令**
   https://github.com/anthropics/claude-code/pull/79140
   原键 `hide-from-slash-command-tool` 被 CLI 接受但从不读取，模型仍可通过 Skill 工具调用本应仅限用户使用的 `/ralph-loop`。

5. **[#79139] docs: pr-review-toolkit 的贡献指南改为指向仓内 agents 目录**
   https://github.com/anthropics/claude-code/pull/79139
   原文档指向外部贡献者无法访问的私有仓库 `claude-cli-internal`。

6. **[#79131] fix: validate-settings.sh 在无小写 frontmatter 键匹配时不再中止**
   https://github.com/anthropics/claude-code/pull/79131
   `grep` 返回 1 触发 `set -euo pipefail`，脚本在打印任何诊断前静默退出，排查成本高。

7. **[#54429] fix(hookify): 去掉 hookify.* 导入前缀以适配带版本缓存**
   https://github.com/anthropics/claude-code/pull/54429
   源码布局中 `core/`、`matchers/`、`utils/` 直接位于插件根目录，不存在 `hookify/` 包，导致导入失败。

8. **[#54424] fix(plugin-dev): manifest 文档中 repository 字段标注为仅字符串**
   https://github.com/anthropics/claude-code/pull/54424
   运行时 schema 仅接受 string，传入对象会导致安装失败，文档与实现此前不一致。

9. **[#54103] fix(commit-commands): 补全 commit-push-pr 的 allowed-tools 覆盖**
   https://github.com/anthropics/claude-code/pull/54103
   `/commit-push-pr` 实际会调用 `git diff HEAD`、`git branch --show-current`、`git checkout -b` / `git switch -c`，均未列入白名单，严格权限模式下会被拦截。

10. **[#54094] fix: 插件 hook 命令中为 $CLAUDE_PLUGIN_ROOT 加引号**
    https://github.com/anthropics/claude-code/pull/54094
    五个内置插件直接引用 `${CLAUDE_PLUGIN_ROOT}`，当路径含空格（如 `Company Name`）时 `/bin/sh` 会做分词，导致 hook 失效。

**共性观察**：10 个 PR 全部由同一贡献者提交，集中在文档与实现不一致、插件脚手架可用性、权限白名单三类问题，且均为关闭状态而非合并，反映出仓库对官方插件/文档类改动的审核存在较高关注度。

## 5. 功能需求趋势

- **成本与上下文可观测性**：`area:cost` 标签下聚集了 #116934（工具结果膨胀）、#81691（预算与 token 计量下发给模型）、#114233 的连带成本问题——社区正从"抱怨账单"转向"要求结构化成本控制接口"。
- **终端 TUI 体验补强**：#71369（标签页状态）、#79706（图片协议）、#118428（持久化语音默认值）显示终端用户要求 TUI 具备与 GUI 对等的可发现性与状态反馈。
- **浏览器与权限模型**：#93201（内部主机名白名单）、#113233（项目内无法打开内置浏览器）指向同一痛点——站点级权限策略与实际网络环境不匹配，企业用户受阻明显。
- **安全与凭据管理**：#29910 提议内置 secrets 管理并支持第三方集成，是安全维度的长期主线需求。
- **多 agent / 多会话协作**：#11455（会话交接）、#101702（ListAgents 缺少 cwd/branch）、#112482（跨用户 agent 消息，含授权与溯源）构成一条正在成形的"团队级 agent 编排"需求线。
- **语音交互**：#118428、#118885、#113351、#116854 四条相关 issue 同框，语音能力的**一致性与状态管理**问题（账号间行为不一致、消息堆积、缺少默认值持久化）比功能新增更突出。
- **桌面端可访问性**：#109648（会话菜单无法键盘打开）、#112633 与 #111334（侧栏隐藏/取消固定后无法恢复）、#119841（Turnstile 阻塞）暴露了 Desktop 界面状态机的边界缺陷。

## 6. 开发者关注点

1. **回归优先于新功能**：Chrome 拦截（#114233）与 VS Code 上下文膨胀（#116934）都是"昨天还正常、今天不行"的突发回归，社区诉求集中在可回滚版本、明确的影响范围说明与修复时间线。
2. **严格权限模式下的白名单完整性**：#54103 与 #54094 表明插件命令声明的 `allowed-tools`、路径引用与集成的实际行为存在系统偏差，严格权限用户会反复踩坑。
3. **文档与实现漂移**：#79150、#79149、#54424 三处均属 README/manifest 描述的能力已与命令实现脱节，建议以校验式文档（由 CI 验证）替代手写描述。
4. **模型行为变更缺乏显著通知**：#95764 中代码块被静默丢弃且 Desktop 不可见，说明模型侧行为变化需要更强的可观测性与前向通知机制。
5. **跨会话/跨机器状态连续性**：#11455 持续一年仍高热，叠加 #101702 中"session"难以被 agent 自身解析，缓解手段（稳定命名、cwd/branch 暴露、交接语义）是提升多 agent 实用性的前置条件。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报（2026-12-23）

## 今日速览

今日最显著的变化是 **rust-v0.180.0 正式版落地**，`codex exec` / `codex review` 新增 `--effort` 推理强度控制，本地运行还支持 `--verbosity` 与 `--reasoning-summary`，并将 service tier、审批审阅器、web search、memory 读取等能力直接暴露给本地命令。与此同时，`0.181.0` 的 alpha 通道密集迭代（alpha.2 至 alpha.10）。社区侧，Windows 平台上 Skydive 与沙箱权限相关的回归问题占据评论榜前列，TypeScript/Python SDK 的 app-server 迁移与结构化输出能力也成为 PR 批量推进的重点。

## 版本发布

**rust-v0.180.0**
- 在 `codex exec` 和 `codex review` 中可用 `--effort` 设置推理强度；本地运行额外支持 `--verbosity` 和 `--reasoning-summary`（#68370、#68374、#68378）。
- 可直接从本地 `codex exec` 命令控制 service tier、approval reviewer、web search 与 memory 读取（对应 issue 号在原文中截断，未完整给出）。
- 链接：https://github.com/openai/codex/releases

**rust-v0.181.0-alpha.2 ~ alpha.10**（alpha.3、alpha.4、alpha.5、alpha.6、alpha.7、alpha.8、alpha.9、alpha.10、alpha.2）
- 均为常规预发布版本，数据源未提供具体更新说明。
- 注：过去 24 小时内 alpha 通道连发多个版本，反映主线仍在大规模合并中。

## 社区热点 Issues

1. **#69290 [Windows] Skydive 在 Store 包位于副盘时报 "Unexpected Skydive process"** — 评论 68、👍26，今日讨论热度最高。用户点击侧边栏 Skydive 会反复弹出该错误后才打开界面。社区反应强烈，说明 Windows 桌面端的 Skydive 启动路径与安装位置耦合存在明显缺陷。
   https://github.com/openai/codex/issues/69290

2. **#69384 [Windows] 提权沙箱回归：`CreateProcessWithLogonW failed: 3`** — 评论 56、👍11。从 `26.1212.4238.0 / codex-cli 0.178.0-alpha.5` 升级到 `26.1215.4371.0 / 0.179.0-alpha.5.1`、切换到 `WindowsApps` 下 app-contained command-runner 路径后沙箱启动失败。属于明确的版本间回归，影响使用沙箱的 Windows 用户。
   https://github.com/openai/codex/issues/69384

3. **#62732 [CLI/TUI] 本地文件链接在侧边栏查看器打开，`file_opener` 配置无效** — 评论 37、👍75（本日点赞最高）。macOS + Ghostty 环境下，点击文件链接不会调用 OS 默认应用，配置项形同失效。高赞表明这是广泛存在的日常使用阻碍。
   https://github.com/openai/codex/issues/62732

4. **#52503 [Web/GitHub] Always allow 后仍反复审批、审批卡片丢失、长任务上传结果丢失** — 评论 31。Dots 编码工作流中 `create_blob` 反复请求授权，跨 10 月 7 日起持续阻塞已授权的操作。涉及审批状态机与长时任务可靠性。
   https://github.com/openai/codex/issues/52503

5. **#68518 [macOS] Skydive 每个任务都报 "Couldn't connect to Skydive"（TimeoutError Code 23）** — 评论 30。ChatGPT desktop `26.1212.41730` 自带 Skydive，ChatGPT Business 订阅下完全不可用。与 #69290 共同构成 Skydive 在两大桌面平台的连接稳定性问题。
   https://github.com/openai/codex/issues/68518

6. **#67099 [Windows] Codex 侧边栏混入 ChatGPT 项目与聊天** — 评论 28、👍24。切换至 Codex 后「项目」「置顶」区仍显示 ChatGPT 内容，属于产品边界/会话隔离问题，影响桌面端用户心智。
   https://github.com/openai/codex/issues/67099

7. **#68349 [Linux] 请求将 Skydive 引入 Linux** — 评论 8、👍21。作者引用官方公告，指出现仅有 macOS 版本。高赞说明 Linux 用户对桌面端能力有明确诉求。
   https://github.com/openai/codex/issues/68349

8. **#34278 [App] 按线程的 Auto 模式，同时路由模型与推理强度** — 评论 15、👍13。三方原型无法在提交前原子地同时更新模型与推理强度，导致 `Error submitting message`。与今日 0.180.0 的推理强度控制方向呼应。
   https://github.com/openai/codex/issues/34278

9. **#69145 [Windows/CLI] `/plugins` 在 catalog 超过 128 MiB 时断开 TUI 并令会话变只读** — 评论 7、👍13。daemon 仍存活但 TUI 卡在 "Reconnecting to server…"。属于插件规模增长带来的新边界问题。
   https://github.com/openai/codex/issues/69145

10. **#65672 [Windows] Chrome 扩展全页截图反复超时，而 DOM 与视口捕获正常** — 评论 15。通过 `mcp__cua_repl.js` 的官方 Chrome 扩展路径做只读页面检查时全页截图不可用，影响浏览器类工作流。
    https://github.com/openai/codex/issues/65672

> 其他值得留意：#50981（Windows 下选择 MXC、存在文件系统授权时以 `0x80070002` 在 shell 启动前失败）、#16911（MCP 工具审批被反复请求）、#65878（Dots 委派的本地会话覆盖 Full Access 权限）、#40071（VS Code 扩展缺失 "max" 推理强度设置）、#36390（希望可关闭生成中自动滚动）。

## 重要 PR 进展

1. **#70271 TypeScript SDK 从 `codex exec` 切换到 `codex app-server`** — 保留 `run()` / `runStreamed()` API，每轮启动 app server 并通过 stdio 交换 JSON-RPC，轮次结束后关闭进程。这是 SDK 架构的实质转向。
   https://github.com/openai/codex/pull/70271

2. **#70272 TypeScript SDK 新增实验性 function tools** — 允许应用向 `run()` / `runStreamed()` 传入 `FunctionTool` 定义与回调，Codex 可直接在宿主 Node.js 进程或 Code Mode 中调用函数。
   https://github.com/openai/codex/pull/70272

3. **#70270 TypeScript SDK 增加 app-server 启动与请求辅助函数** — 与 `CodexExec` 共享 CLI 发现、`PATH` 处理与配置序列化逻辑，并提供通过 stdio 启动 `codex app-server` 的 helper。
   https://github.com/openai/codex/pull/70270

4. **#70268 TypeScript SDK 增加 app-server 事件与 goal continuation 适配器** — 新增 `AppServerEvents` 将 app-server 通知转换为 SDK 线程事件，并将实时事件与最终 turn 快照对齐。
   https://github.com/openai/codex/pull/70268

5. **#70259 Python SDK 支持 Pydantic 结构化输出** — 新增 `output_type`，用一个 Pydantic 模型同时定义请求 schema 并解析最终响应，替代此前手写 JSON Schema + 自行解析的做法。
   https://github.com/openai/codex/pull/70259

6. **#70350 提高 exec-server Noise socket 与 relay stream 上限至 256** — 入站 Noise WebSocket 上限由 64 提升到 256，单 relay 连接活跃 stream 上限由 128 提升到 256，共享出站队列同步扩容。
   https://github.com/openai/codex/pull/70350

7. **#70337 skill discovery 期间为路径解析与元数据查询加上限** — 防止卡住的文件系统查询阻塞技能发现；同时避免回退到未解析符号链接而绕过基于路径的 opt-out，以及把元数据超时误判为缺失。
   https://github.com/openai/codex/pull/70337

8. **#70348 不再把纯音频检查点上报为会话压缩** — 音频预算控制复用了压缩检查点与回放路径，导致仅音频变化时客户端也收到 compaction 开始/完成事件。
   https://github.com/openai/codex/pull/70348

9. **#70230 本地线程删除改由可选的后端确认把关** — 新增默认关闭的 `features.backend_first_thread_delete`；启用后在默认后端、非 FedRAMP 的 ChatGPT 账户上批量发送线程删除事件。
   https://github.com/openai/codex/pull/70230

10. **#70221 / #70217 网关 provider 支持每个 provider 多个 OAuth 凭证，并将请求绑定到所有必需的网关 OAuth 会话** — 解决 provider 选择器只显示单一登录状态、共享凭证无法表达第二凭证需求，以及单会话跟踪导致排队任务感知不到第二会话登出的问题。
    https://github.com/openai/codex/pull/70221
    https://github.com/openai/codex/pull/70217

> 另：#70352（宿主可为托管审核的 Guardian catalog 路由作担保）、#70342（Guardian 审核按 delivery ID 跟踪发送者快照）、#70312（消除 deferred Noise 连接测试的伪重连）、#70261（TUI composer 新增 Vim `~` 大小写切换，可通过 `vim_normal.toggle_case` 配置）。

## 功能需求趋势

- **推理强度与模型能力的细粒度控制**：0.180.0 引入 `--effort` / `--verbosity` / `--reasoning-summary`；社区侧 #34278 要求按线程的 Auto 模式同时路由模型与推理强度，#40071 反映 VS Code 扩展缺失 "max" 档。推理配置正从全局走向按会话、按命令。
- **桌面端能力跨平台补齐（Skydive / Linux）**：#68349 高赞请求 Linux 版 Skydive，与 #69290、#68518 两平台的 Skydive 可用性缺陷形成对照——能力扩展速度快于各平台稳定性。
- **SDK 与可编程集成**：TS SDK 整体迁移到 `codex app-server` 并开放 function tools，Python SDK 引入 Pydantic `output_type`，方向是让 Codex 更易嵌入宿主应用并受控调用本地函数。
- **会话与项目管理语义**：#26836（项目文件夹重命名后更新线程工作目录）、#24731（全局新会话默认 No project）、#67099（Codex 侧边栏混入 ChatGPT 内容）共同指向桌面端的项目/会话边界需要更严谨。
- **交互体验细节**：#36390（关闭生成中自动滚动）、#42587（composer 上下文感知的后续提示建议）、#70261（Vim 模式编辑）显示 TUI/composer 的编辑手感正成为竞争点。

## 开发者关注点

- **Windows 平台是当前最集中的痛点来源**：评论榜前 10 中至少 5 条为 Windows（#69290、#69384、#67099、#65672、#69145），沙箱权限、MSIX/WindowsApps 路径、副盘安装、Chrome 扩展截图四类问题并存，且 #69384 为版本间明确回归。
- **审批（approval）语义的可靠性是高频抱怨**：#52503、#16911、#58511 以及 #65878 都指向同一类问题——"Always allow" 不被尊重、审批卡片丢失、权限被下游会话覆盖、站点安全门不放行也不提示。这是自动化工作流能否无人值守运行的关键。
- **本地文件与工作目录的路径处理**：#62732（`file_opener` 无效，75 赞）、#26836（重命名后工作目录陈旧）、#70337（符号链接绕过 opt-out）说明路径相关逻辑既影响日常体验也涉及安全边界。
- **大规模配置下的健壮性**：#69145（catalog > 128 MiB 导致 TUI 断连）、#70350（socket/stream 上限提升）、#70337（为 FS 查询加上限）表明社区与维护方都在应对资源上限被突破后的退化行为。
- **登录与凭证多实例场景**：#70221、#70217 反映出使用多个网关 provider 的团队在 OAuth 会话管理上存在实际摩擦。

*说明：以上内容均基于所提供 GitHub 数据整理，PR 的评论数与部分 issue/PR 描述在源数据中被截断；所有 PR 状态以源数据标注为准。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报
**日期：2026-12-23** | 数据来源：github.com/google-gemini/gemini-cli

---

## 1. 今日速览

今日无新版本发布，社区焦点集中在 **Agent/Subagent 可靠性** 上：p1 级 Issue #22323 持续讨论 subagent 达到 MAX_TURNS 后仍上报 `GOAL` 成功、掩盖中断的缺陷；PR 侧则集中出现一批安全与稳定性修复，包括 stdio MCP server 沙箱加固、Whisper 模型下载 SHA-256 校验、并发会话清理误删问题。文档类小 PR 亦有密集提交。

---

## 2. 版本发布

过去 24 小时内无新 Release。

---

## 3. 社区热点 Issues（Top 10）

| # | 标题 | 标签/优先级 | 评论/👍 | 重要性 |
|---|---|---|---|---|
| [#22323](https://github.com/google-gemini/gemini-cli/issues/22323) | Subagent recovery after MAX_TURNS is reported as GOAL success, hiding interruption | p1 / bug / need-retesting | 14 / 2 | **今日评论最多**。`codebase_investigator` 在触及最大轮次限制、未做任何分析的情况下仍上报 `status: success` + `Termination Reason: GOAL`，导致中断被静默吞掉，直接影响 Agent 结果可信度。 |
| [#19873](https://github.com/google-gemini/gemini-cli/issues/19873) | Leverage model's bash affinity via Zero-Dependency OS Sandboxing & Post-Execution Intent Routing | p2 / enhancement / effort:large | 9 / 1 | 面向 Gemini 3 原生 bash 使用习惯，提出无依赖 OS 沙箱 + 执行后意图路由方案，是 Agent 执行层架构性提议。 |
| [#22232](https://github.com/google-gemini/gemini-cli/issues/22232) | Enhance browser_agent resilience: Automatic session takeover and lock recovery | p3 / feature / customer-issue | 8 / 0 | `BrowserManager.ts` 在 persistent 模式浏览器 profile 被锁时采用 fail-fast 策略，需求自动会话接管与锁恢复。 |
| [#22745](https://github.com/google-gemini/gemini-cli/issues/22745) | Assess the impact of AST-aware file reads, search, and mapping | p2 / customer-issue | 7 / 1 | EPIC 级调研：AST 感知的文件读取/搜索/代码库映射能否用单次工具调用精确定位方法边界、减少轮次。 |
| [#21968](https://github.com/google-gemini/gemini-cli/issues/21968) | Gemini does not use skills and sub-agents enough | p2 / bug / need-retesting | 7 / 0 | 用户反馈模型几乎不会主动调用自定义 skill 与 subagent，除非显式指令——直接影响扩展生态的价值兑现。 |
| [#21983](https://github.com/google-gemini/gemini-cli/issues/21983) | browser subagent fails in wayland | p1 / bug / agent/browser | 5 / 1 | **p1 平台兼容性缺陷**：Wayland 环境下 browser subagent 失败。 |
| [#23571](https://github.com/google-gemini/gemini-cli/issues/23571) | Model frequently creates tmp scripts in random spots | p2 / bug | 4 / 0 | 限制模型只能通过 shell 执行后，模型在各目录散落生成编辑脚本，造成工作区清理负担。 |
| [#22672](https://github.com/google-gemini/gemini-cli/issues/22672) | Agent should stop/discourage destructive behavior | p2 / customer-issue | 4 / 1 | 复杂 git 操作中模型会使用 `git reset`、`--force` 等危险命令，即使存在更安全替代方案；涉及 DB 等资源维护场景。 |
| [#21000](https://github.com/google-gemini/gemini-cli/issues/21000) | Experiment with using native file tools for creating and maintaining the task tracker | p3 / bug | 4 / 0 | 用原生文件工具维护 task tracker 的探索性实验（摘要信息较少，需跟进）。 |
| [#24246](https://github.com/google-gemini/gemini-cli/issues/24246) | Gemini CLI encounters 400 error with > 128 tools | p2 / bug / need-information | 3 / 0 | 标题与正文阈值不一致（标题 >128，正文 >400）导致 400 错误，期望 Agent 更智能地收窄工具作用域；标签为 need-information。 |

**其他值得留意（未入 Top 10）**：[#22186](https://github.com/google-gemini/gemini-cli/issues/22186) p1 `get-shit-done` output hook 崩溃；[#20195](https://github.com/google-gemini/gemini-cli/issues/20195) Local Subagent Sprint 1；[#19561](https://github.com/google-gemini/gemini-cli/issues/19561) “Tactful Extraction” 降低每轮约 36.6k token 的上下文基线；[#22601](https://github.com/google-gemini/gemini-cli/issues/22601) Subagent Eval Strategy；[#22598](https://github.com/google-gemini/gemini-cli/issues/22598) subagent 轨迹通过 `/chat share` 可见；[#21432](https://github.com/google-gemini/gemini-cli/issues/21432) 提升 Agent “自我认知”（CLI flags/hotkeys）。注：以上 20 条 Issue 均带 `🔒 maintainer only` 与 `workstream-rollup` 标签，属维护者内部跟踪工作流。

---

## 4. 重要 PR 进展（Top 10）

| # | 标题 | 状态 / 规模 | 内容 |
|---|---|---|---|
| [#31030](https://github.com/google-gemini/gemini-cli/pull/31030) | fix(core): report the Gemini CLI version as telemetry service.version | OPEN / size:s | OpenTelemetry resource 的 `service.version` 错报为 `process.version`，导致所有 span/log/metric 携带 Node.js 运行时版本（如 `v20.19.2`）而非 CLI 版本。 |
| [#31022](https://github.com/google-gemini/gemini-cli/pull/31022) | fix(cli): preserve SessionStart additionalContext after /clear | OPEN / size:m | 让 `/clear` 后保留 `SessionStart` hook 返回的 `additionalContext`，与 startup/resume 在 `AppContainer.tsx`、`gemini.tsx` 中的处理保持一致。 |
| [#30989](https://github.com/google-gemini/gemini-cli/pull/30989) | fix(core): correct folder trust rule precedence | OPEN / size:m / need-issue | 修复 `LoadedTrustedFolders.isPathTrusted()` 规则优先级缺陷：较长同级目录名下存放的 `TRUST_PARENT` 规则会覆盖显式规则。 |
| [#30949](https://github.com/google-gemini/gemini-cli/pull/30949) | fix: verify Whisper model downloads using SHA-256 | OPEN / size:m | 对应 issue #30891，为 Whisper 模型下载引入固定 SHA-256 校验，提升下载完整性与安全性。 |
| [#30883](https://github.com/google-gemini/gemini-cli/pull/30883) | fix(security): sandbox stdio MCP servers and enforce extension enablement limits | OPEN / size:l | 对 stdio MCP server 与扩展启用实施用户限制，防止工具沙箱、`extensions.disabled`、`extension-enablement.json` 损坏条目、user-scope 禁用被静默绕过。 |
| [#30932](https://github.com/google-gemini/gemini-cli/pull/30932) | fix(cli,core): protect active concurrent sessions during cleanup | OPEN / size:xl | 修复另一终端执行 `cleanupExpiredSessions()` 时误删活跃会话文件（含刚启动的 header-only 会话、resume 会话、subagent 文件），并恢复元数据。 |
| [#30841](https://github.com/google-gemini/gemini-cli/pull/30841) | fix(core): eliminate local-output false positives in untrusted flag checks | OPEN / area:security / pr-nudge-sent | 消除 `findUntrustedFlags` 中本地 shell 输出的误报（#30004、#29682），这些误报会使 `YOLO`/`AUTO_EDIT`/`DEFAULT` 运行中止，同时不放宽 YOLO 安全检查与 Build File Protection。 |
| [#31018](https://github.com/google-gemini/gemini-cli/pull/31018) | ci: migrate npm publishing workflow to OSS Exit Gate | OPEN / size:l / need-issue | 将 `.github/actions/publish-release/action.yml` 的公开发布从 Wombat Dressing Room 迁移至 Google OSS Exit Gate。 |
| [#31025](https://github.com/google-gemini/gemini-cli/pull/31025) | docs(cli): document source-prefix conflict resolution for custom commands | OPEN / size:s | 更新自定义命令文档与 `FileCommandLoader` JSDoc，以匹配 `SlashCommandResolver` 的名称冲突解析行为。 |
| [#31027](https://github.com/google-gemini/gemini-cli/pull/31027) | docs: fix broken relative links in subagents and hooks reference | OPEN / size:xs | 修复两处失效的相对 Markdown 链接（`docs/core/subagents.md` 指向 `remote-agents.md` 等）。 |

**已关闭 PR**：[#30684](https://github.com/google-gemini/gemini-cli/pull/30684) `packages/cli/examples/models-metadata/` 参考客户端示例（CLOSED）；[#30692](https://github.com/google-gemini/gemini-cli/pull/30692) 拒绝未知 flag 前置的 `mcp add`（此前会静默写入 `command: ""` 并退出 0）；[#30690](https://github.com/google-gemini/gemini-cli/pull/30690) 修复 `mcp add/remove` 将同 scope 其他 MCP server 的 `$VAR`/`${VAR}` 占位符展开并可能把密钥落盘的问题；[#30689](https://github.com/google-gemini/gemini-cli/pull/30689) 修正 `~` 展开到 `GEMINI_CLI_HOME` 而非真实 home 目录的行为。另有文档小修 [#31026](https://github.com/google-gemini/gemini-cli/pull/31026)（bare URL 角括号包裹，markdownlint MD034）。

---

## 5. 功能需求趋势

1. **Subagent/Agent 可靠性与可观测性**（最集中）：MAX_TURNS 状态误报（#22323）、subagent 评测策略（#22601）、轨迹可通过 `/chat share` 查看（#22598）、Local Subagent Sprint（#20195）、改进 codebase investigator（#18282）、模型主动使用 skill/subagent（#21968）。
2. **上下文与 Token 效率**：Tactful Extraction 控制读数膨胀（#19561，基线约 36.6k token/turn，曾观测 +15k/turn）；AST 感知读取/搜索/代码库映射（#22745、#22746，推荐以 tilth 或 glyph 为起点）。
3. **安全与破坏性行为约束**：不可信 flag 误报、MCP 沙箱与扩展启用限制、防止 `git reset`/`--force` 等危险操作（#22672）、YOLO 安全边界（#30841）。
4. **工具数量与工具作用域管理**：#24246 工具过多触发 400，期望按需收窄启用工具集合。
5. **浏览器 Agent 韧性**：profile 锁恢复与会话接管（#22232）、Wayland 兼容（#21983）。
6. **平台/环境兼容性**：Wayland、`GEMINI_CLI_HOME` 与 `~` 展开、并发会话文件清理。
7. **可观测性与遥测**：`service.version` 正确上报 CLI 版本（#31030）；Agent 对自身 flags/hotkeys 的“自我认知”（#21432）。

---

## 6. 开发者关注点（痛点汇总）

- **静默失败与错误状态掩盖**：subagent 达到轮次上限仍报成功（#22323）、`mcp add` 写入空 command 却退出 0（#30692）——失败不可见是最强的负面反馈。
- **Agent 行为不可控/不可预测**：随机目录散落临时脚本（#23571）、destructive 命令（#22672）、卡在交互式提示（#22465 vite app）、Wayland 下 browser subagent 失败（#21983）。
- **扩展能力“写了但不被用”**：模型不会自发调用 skill 与 subagent（#21968）。
- **安全默认值与误报之间的平衡**：untested flag 检查误报阻断运行（#30841 涉及 #30004、#29682）；`mcp add/remove` 曾可能把展开后的密钥写入 `settings.json`（#30690）。
- **令牌成本可见度**：每轮上下文基线偏高、大文件读取造成上下文膨胀（#19561）。
- **文档与示例缺口**：自定义命令 source-prefix 冲突规则未文档化（#31025）、subagents/hooks 文档断链（#31027）、缺少仓库内 subagent 示例（#18283）。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-23** | 数据来源：github.com/github/copilot-cli

---

## 今日速览

今日共发布 3 个预发布版本（v1.0.130-4/5/6），核心修复集中在 PowerShell 路径权限误判与短终端下的权限提示可用性，并新增 `copilot --resume-all` 会话恢复能力。社区侧最受关注的是 Windows 凭据管理器被大量 `copilot-mcp-oauth` / `copilot-keychain-chunk` 条目塞满导致其他应用 `CredWrite` 失败的严重问题（#5591）；此外 MCP Skill 权限模型与后台子代理稳定性相关 issue 密集出现，指向 MCP/插件权限与并发会话存储两个薄弱环节。PR 侧仅有 1 条更新，安装脚本的稳定版/预发布版排序问题仍未合并。

---

## 版本发布

### v1.0.130-6
- 仅标注 "Fixes and changes"，未披露具体细节。
- 链接：https://github.com/github/copilot-cli/releases/tag/v1.0.130-6

### v1.0.130-5
**Fixed**
- PowerShell 中以路径分隔符进行裁剪/切分的命令（如 `$root.TrimEnd('\')`），以及用 `$path.StartsWith($root + '\')` 做路径校验的写法，不再触发对盘符根目录的访问授权请求。
- 在 `Set-Location (Join-Path ...)` 之后，后续路径不再被错误地按其他位置进行校验。
- 链接：https://github.com/github/copilot-cli/releases/tag/v1.0.130-5

### v1.0.130-4
**Added**
- 新增 `copilot --resume-all`，可重新打开上次退出时在该目录下已加载的本地会话。

**Improved**
- 在较矮的终端窗口中，权限提示将审批选项与可滚动的工具输出分离，无需翻页即可直接响应（原文在 "Assiste…" 处截断）。
- 链接：https://github.com/github/copilot-cli/releases/tag/v1.0.130-4

> 说明：三个版本均以预发布标签形式发布，官方未公开完整变更日志，建议关注后续正式版说明。

---

## 社区热点 Issues（10 条）

### 1. #5591 — Windows 凭据管理器被 Copilot CLI 条目淹没，导致其他应用 `CredWrite` 报错
- 状态：OPEN | 标签：`area:authentication, area:platform-windows, area:mcp` | 评论 7 | 👍 3 | 更新 2026-12-22
- 链接：https://github.com/github/copilot-cli/issues/5591
- 重要性：**今日最高危问题**。CLI 在 Windows Credential Manager 中持续累积数百条 `copilot-mcp-oauth` / `copilot-keychain-chunk` 条目且从不清理，直到凭据库无法再写入，导致 `az devops login`、`cmdk…` 等第三方应用登录失败。这是典型的资源泄漏型缺陷，影响范围超出 Copilot 本身，属于系统级破坏性 bug，应优先关注。

### 2. #5611 — macOS 上 Microsoft Entra 登录窗口无法键盘输入与粘贴
- 状态：OPEN | 标签：`area:authentication` | 评论 18 | 👍 4 | 更新 2026-12-23
- 链接：https://github.com/github/copilot-cli/issues/5611
- 重要性：评论数为今日最多。在 `/login` 中选择 "Your organization (Microsoft Entra)" 后弹出的登录窗口中，光标可见但键入与 `Cmd+V` 均无效，意味着 macOS 企业用户**完全无法完成 Entra 登录**。这是企业部署的阻塞性认证缺陷。

### 3. #1733 — 终端内粘贴失效（已关闭）
- 状态：CLOSED | 标签：`area:input-keyboard` | 评论 12 | 👍 10 | 更新 2026-12-23
- 链接：https://github.com/github/copilot-cli/issues/1733
- 重要性：👍 数为今日最高（10），说明这是长期高频痛点。PowerShell/CMD 下粘贴命令无效、右键粘贴插入乱码字符串，而从 2026-02-28 提出至今日更新已持续近 10 个月。虽已 CLOSED，但作为跨平台输入体验的代表性问题值得跟踪其关闭原因与后续回归。

### 4. #5838 — Windows 共享 `COPILOT_HOME` 时后台代理因 5 秒 `config.json` 锁超时死亡
- 状态：OPEN | 标签：`area:agents, area:plugins, area:configuration` | 评论 1 | 更新 2026-12-23
- 链接：https://github.com/github/copilot-cli/issues/5838
- 重要性：新提出的严重并发缺陷。多会话与后台子代理并发访问共享 `COPILOT_HOME` 时，在工具执行阶段因 `rt_storage::global_state::load_fresh` 的 5 秒文件锁超时而终止。直接打击多会话/子代理这一核心工作流，且错误信息暴露内部存储路径，属结构性设计问题。

### 5. #5830 — MCP 来源的 Skills 权限与信任模型异常
- 状态：OPEN | 标签：`area:permissions, area:plugins, area:mcp` | 评论 2 | 更新 2026-12-23
- 链接：https://github.com/github/copilot-cli/issues/5830
- 重要性：MCP 已成为生态扩展主干，但其 Skills 走的是另一套权限/信任模型，使用体验"cumbersome"。与 #5846 形成同主题呼应（见下），构成一组待收敛的权限设计问题。

### 6. #5846 — MCP Skill 加载后对无关工具调用反复弹出审批（新）
- 状态：OPEN | 标签：`triage` | 评论 0 | 更新 2026-12-23
- 链接：https://github.com/github/copilot-cli/issues/5846
- 重要性：报告环境为 Windows + v1.0.130-6（即今日最新版本），加载 MCP server 提供的 skill 后，CLI 对**无关的** tool call 也反复弹出 "Allow this MCP skill execute operation?"。与 #5830 同源，说明 MCP Skill 的权限粒度判定存在误触发，直接影响日常可用性。

### 7. #5283 — 个人 Copilot Free 账号的远程环境被 remote-control 策略阻断
- 状态：OPEN | 标签：`triage:needs-human` | 评论 7 | 👍 14 | 更新 2026-12-22
- 链接：https://github.com/github/copilot-cli/issues/5283
- 重要性：👍 14 为今日最高，社区共鸣强。个人账号（无组织成员身份）开启远程访问失败，尽管本地入站连接设置显示已启用。远程/托管环境是 CLI 的扩展方向，此策略冲突需人工研判，属于产品策略层面的问题而非单纯代码缺陷。

### 8. #5836 — 超大会话恢复导致终端无响应（114 版本后的回归）
- 状态：OPEN | 标签：`area:sessions` | 评论 1 | 更新 2026-12-23
- 链接：https://github.com/github/copilot-cli/issues/5836
- 重要性：长期使用单一会话的用户在 v1.0.114 后可正常恢复，使用更新版本则恢复即卡死，连一次按键都无法响应。明确的版本回归（regression）且有可用对照基线，定位成本低、修复价值高，也与 v1.0.130-4 的 `--resume-all` 新特性直接相关。

### 9. #5840 — Windows 上 Azure DevOps 远程 MCP 每次新会话都弹浏览器 Entra 登录，且返回被拒 token
- 状态：OPEN | 标签：`area:mcp` | 评论 1 | 更新 2026-12-23
- 链接：https://github.com/github/copilot-cli/issues/5840
- 重要性：已登录状态下仍频繁弹出浏览器登录窗，且 Entra token source 返回的是被拒绝的 access token。这是 MCP 远程认证链路的实际阻塞点，与 #5611（Entra 登录窗）共同指向企业身份认证体验问题。

### 10. #4704 — `/resume` 与 `/session` 无法按当前工作目录过滤（👍 2）
- 状态：OPEN | 标签：`area:sessions` | 评论 1 | 👍 2 | 更新 2026-12-23
- 链接：https://github.com/github/copilot-cli/issues/4704
- 重要性：自 2026-09-03 提出、今日仍在活跃更新。`/resume` 与 `/session` 列出跨所有项目的历史会话，无法限定到当前 repo/cwd，随会话量增长愈发难用。与 v1.0.130-4 的 `--resume-all`（按目录恢复）形成互补，是实现"按目录作用域管理会话"的直接需求。

**其他值得留意的条目**
- #5847（Intune 部署 Microsoft Store 包安装上下文问题，已由 Microsoft Intune Support 复现）：https://github.com/github/copilot-cli/issues/5847
- #5844（GitHub App 安装令牌无法调用仅由默认可用性策略启用的模型，返回 400 `model_not_supported`）：https://github.com/github/copilot-cli/issues/5844
- #4638（model 详情错误地以 `max_prompt_tokens` + `max_output_tokens` 推导上下文窗口）：https://github.com/github/copilot-cli/issues/4638
- #5443（每个会话保留独立 Git worktree，非活跃后不回收，磁盘持续膨胀）：https://github.com/github/copilot-cli/issues/5443
- #5715（希望 agent 能通过桌面 App 发送自定义通知，目前仅支持会话级事件）：https://github.com/github/copilot-cli/issues/5715
- #5508（主 agent 空闲时，后台子代理的 `agent_idle` 通知仍被扣留 60 秒，已关闭）：https://github.com/github/copilot-cli/issues/5508
- #5843（用户反馈 agent 未按要求完成文件审计，提前给出未验证结论，`triage`）：https://github.com/github/copilot-cli/issues/5843

---

## 重要 PR 进展

> 过去 24 小时内本仓库**仅有 1 条 PR 更新**，因此无法按要求挑选 10 条。以下为该唯一 PR 的完整信息，其余条目不编造。

### #5548 [OPEN] install: sort stable releases after their prereleases
- 作者：mohitmishra786 | 创建 2026-11-21 | 更新 2026-12-22 | 👍 0
- 链接：https://github.com/github/copilot-cli/pull/5548
- 内容：修复 #5547。安装脚本使用 `VERSION=prerelease` 时通过 `git ls-remote --sort "version:refname"` 取最后一个 tag；由于 Git 的版本排序把 `v1.0.114` 排在 `v1.0.114-0` 之前，脚本会在稳定版发布后错误安装该版本的最后一个预发布构建，即一个更旧的构建。
- 重要性：直接影响预发布通道用户的升级正确性。今日发布的 v1.0.130-4/5/6 正是预发布标签形式，若此排序问题存在，会让安装脚本误导用户拿到错误版本，与今日版本发布主题高度相关。目前已 OPEN 逾一个月尚未合并。

---

## 功能需求趋势

从本期全部 Issue 可提炼出以下六个社区关注方向：

1. **会话生命周期与恢复管理（`area:sessions`，最多条目）**
   - 超大历史会话恢复卡死（#5836）、按 cwd 过滤 `/resume`/`/session`（#4704）、回收非活跃会话的 Git worktree 释放磁盘（#5443）。
   - 与 v1.0.130-4 新增 `--resume-all` 方向一致：社区需求正从"能恢复"转向"按目录/规模精细管理与资源回收"。

2. **MCP 与插件权限模型需要收敛（`area:mcp / area:plugins / area:permissions`）**
   - Skills 走独立信任模型（#5830）、无关 tool call 反复触发 skill 审批（#5846）、远程 MCP 反复弹登录并返回被拒 token（#5840）。
   - 趋势判断：MCP 已从"能接入"阶段进入"接入后不好用"阶段，权限粒度、审批上下文与 token 缓存是下一批必修项。

3. **认证与企业身份（`area:authentication`）**
   - Entra 登录窗在 macOS 无法输入（#5611，18 条评论）、Windows 凭据条目无限累积（#5591）、Entra token 被拒（#5840）。
   - 企业场景构成主要阻力：登陆、令牌持久化与凭据清理三处均出现系统级故障。

4. **Windows 平台一致性与终端输入（`area:platform-windows` / `area:input-keyboard`）**
   - 今日修复的 PowerShell 路径权限误判、Windows `config.json` 锁竞争（#5838）、Windows 粘贴失效历史 issue（#1733）。
   - 平台差异仍是主要 bug 来源，本期所有高热度缺陷均与 Windows 或 macOS 特定行为相关。

5. **多会话/并行代理的健壮性（`area:agents`）**
   - 共享 `COPILOT_HOME` 下的文件锁超时（#5838）、后台子代理 `agent_idle` 通知延迟 60 秒（#5508）。
   - 并行使用多个会话与后台子代理正在成为常见工作流，但存储与调度层尚未为此设计。

6. **模型能力与策略可见性 + agent 行为可控性**
   - 上下文窗口不应由 prompt/output 上限相加推导（#4638）；GitHub App 令牌看不到仅由默认可用性策略启用的模型（#5844）；agent 自定义桌面通知（#5715）；agent 未完成审计即下结论（#5843）。
   - 反映用户希望模型可用性、上下文能力与 agent 行为对使用者更透明、更可干预。

---

## 开发者关注点

**高频痛点（按影响面排序）**

- **认证与凭据链路的端到端不可用**：macOS Entra 登录窗无法输入（#5611）、Windows 凭据库被塞满并影响其他应用（#5591）、Entra token 被拒（#5840）。三者叠加意味着企业用户在有组织身份的环境下很可能无法顺利完成登录，这是当前最应先解决的问题集。
- **MCP Skill 审批噪音**：同一个用户故事在 #5830 与 #5846 中两次出现——skill 用了另一套信任模型，且会在无关工具调用时反复弹窗。开发者要的是"一次授权、按作用域生效"，而不是逐次打断。
- **权限提示的可用性细节**：v1.0.130-5 修复了 PowerShell 路径写法触发盘符根目录授权（如 `$root.TrimEnd('\')`、`$path.StartsWith($root + '\')` 以及 `Set-Location (Join-Path ...)` 后的路径判定）；v1.0.130-4 让短终端下审批选项与滚动输出分离。这两条是本期最"解气"的修复，说明过度授权与提示布局长期困扰 PowerShell/窄窗口用户。
- **并发生存能力**：共享 `COPILOT_HOME` 的 5 秒文件锁超时（#5838）与 `agent_idle` 通知被扣 60 秒（#5508）显示并发会话/子代理的调度与存储尚未稳态。
- **会话规模与磁盘成本**：单个会话跨月使用后恢复即卡死（#5836），以及每会话一个不回收 worktree（#5443）。重度用户开始为"用得久"付代价，需要清理/归档与作用域过滤能力（配合 #4704）。
- **Windows 集成与分发的现实阻塞**：Intune 通过 Microsoft Store（new）方式部署失败，且已获 Microsoft Intune Support 复现（#5847）；安装脚本在预发布通道可能装到旧构建（PR #5548）。二者都会直接影响企业批量落地。
- **令牌与模型策略的可见性缺口**：GitHub App 安装令牌即便具备 `organization_copilot_requests: read`，也看不到仅由企业 "Default availability for released models" 策略启用的模型，调用返回 400 `model_not_supported`（#5844）；模型详情用 prompt + output token 上限相加推导上下文还会高估（#4638）。自动化与集成场景需要更准确的模型可用性与能力信息。

**维护者视角提示**
- 今日 23 条更新 Issue 中有 2 条被标记 `triage:needs-human` / `triage`，且多为当日新建（#5843/#5844/#5846/#5847），另有 #5842 内容与仓库无关（疑似误提交）。新 issue 涌入速度快于处理速度，建议对 MCP 权限类问题建立聚合标签以减少重复报告。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-23

## 一、今日速览

今日无新版本发布，社区重心集中在 **v2（Rune 桌面端）稳定性与 MCP 健壮性**。最长寿的高热 Issue #4283（剪贴板复制失效，162 条评论、140 👍）今日关闭，标志着一条持续一年多的交互缺陷线索收尾；同时 MCP 客户端缺少请求级超时（#75500）导致会话永久卡死的严重问题被提出并获讨论。PR 侧以 `cli-rs` 包对上游 TS 实现的一批移植修复为主，另有桌面端搜索框交互重构（POC）与浏览器插件工具 schema 修复推进中。

---

## 二、社区热点 Issues

**1. #4283 [已关闭] 复制到剪贴板不生效** — 162 评论 / 140 👍
全社区讨论量最高的 Issue，历时约一年后于今日关闭。用户从响应中选中文本无法复制，直接影响日常交互；超高 👍 说明这是最广泛的共性痛点，值得关注其最终修复路径。
https://github.com/anomalyco/opencode/issues/4283

**2. #52958 [已关闭] OpenCode Go 订阅在意大利全部支付方式被拒** — 44 评论 / 10 👍
用户尝试实体卡、Apple Pay、Stripe Link、虚拟 Mastercard 均被拒；叠加 162 评论的 #4283，说明账户/支付通道与商业订阅是社区高频摩擦点。
https://github.com/anomalyco/opencode/issues/52958

**3. #75500 [新开] MCP 客户端缺少 per-request 超时，会话 in-flight 工具调用永久卡死** — 10 评论
提出当日即获讨论的严重问题：MCP 服务器重启或连接断开时，`tools/call` 及其后续队列无超时机制，会话被永久卡死（macOS / v2）。这是多进程与远程 MCP 场景下的可靠性核心缺陷，优先级最高。
https://github.com/anomalyco/opencode/issues/75500

**4. #51213 [开放] 共享数据目录的多服务器会“抢回”仍在运行中的会话** — 12 评论 / 2 👍
第二个 OpenCode 服务器共享数据目录时，启动恢复逻辑会接管另一台服务器正在执行的会话，把 in-flight 工具调用标记为 aborted。已标注 reproduced，属于多实例/团队部署的典型事故。
https://github.com/anomalyco/opencode/issues/51213

**5. #60839 [开放] TUI 在电脑休眠唤醒后丢失会话窗口，退回开始界面** — 11 评论 / 11 👍
会话本身继续运行且历史完好，但窗口停止显示，长时间运行的会话因此“看不见”。11 👍 显示该体验问题影响面广。
https://github.com/anomalyco/opencode/issues/60839

**6. #54100 [开放] 企业 MCP 安全策略：远程服务器白名单 + 保留本地 MCP** — 8 评论
面向企业管理员的需求：允许组织级强制策略，放行远程 MCP 白名单的同时仍可使用本地 MCP。是“企业可控性”这一方向上最具体的诉求。
https://github.com/anomalyco/opencode/issues/54100

**7. #75582 [已关闭] 桌面端内联 HTML 预览在真实会话中始终不渲染** — 5 评论
自路由改造 #72714（在文件查看器内内联预览本地 HTML）后，从文件树/开关/链接打开本地 `.html` 只落到空白的嵌入槽。属近期改动引入的回归。
https://github.com/anomalyco/opencode/issues/75582

**8. #74880 [已关闭] 变体 `options` 对象自 2.6 起被原样发送，导致 400 "Unsupported parameter: options"** — 3 评论
v1 配置写法 `{"options": {...}}` 不再被解包为 provider options，而是作为顶层字段发出，触发 `/v1/responses` 400。已标注 regression，影响既有用户配置的向后兼容。
https://github.com/anomalyco/opencode/issues/74880

**9. #75695 [开放] `browser_tabs_list` 工具 schema 缺少 `properties` 键，LM Studio 报 HTTP 400** — 2 评论
桌面端每次请求注入 44 个 `browser_*` 客户端工具，其中一个 schema 非法，导致第三方推理端直接拒绝请求。已 reproduced，且当日已有对应修复 PR（见下）。
https://github.com/anomalyco/opencode/issues/75695

**10. #69237 [开放] 已存 OpenAI API Key 显示 “No key”，但 ChatGPT OAuth 为当前登录** — 2 评论 / 1 👍
Voice 场景下同时存在 OAuth 登录与 API Key 时，移动端显示“无密钥”且不提供 OpenAI 语音模型——OAuth 过滤在 Voice 查询前已隐藏 realtime 模型。当日已有修复 PR 关闭该问题。
https://github.com/anomalyco/opencode/issues/69237

> 其他值得留意的短名单：#74340 桌面端（Rune / Linux Wayland）窗口无边框且无最小化/最大化/关闭按钮（已关闭）；#75316 macOS 桌面浏览器从文件夹加载的扩展立即被判定“已变更”并保持禁用；#75689 Windows 上 NVDA 读到的 Automations 分组标题为空白（无障碍）；#30704 支持消费官方 MCP Registry（含自托管/私有，已关闭）；#54757 Skills 文档 Catalogs 的 `index.json` 格式与 agent-skills-discovery-rfc 0.2.0 不一致。

---

## 三、重要 PR 进展

**1. #75697 [OPEN] fix(core)：为无字段的开放工具输入补上 `properties` 键**
直接关闭 #75695。针对 browser 插件 `tabs.list` 这类“开放 struct 无字段”的输入，补齐 `properties` 键以生成合法 schema，消除 LM Studio 的 HTTP 400。由贡献者 bot 提交，是当日最快的 Issue→PR 闭环之一。
https://github.com/anomalyco/opencode/pull/75697

**2. #75517 [CLOSED] fix(core)：ChatGPT OAuth 活跃时保留 OpenAI realtime 语音模型**
关闭 #69237。修复 OAuth 过滤在 Voice 查询前先行隐藏 `gpt-realtime-*` 模型的问题，恢复 Voice 的模型可用性。
https://github.com/anomalyco/opencode/pull/75517

**3. #75691 [OPEN] fix(cli-rs)：对话框打开时将输入模式按 modal 处理**
关闭 #75687。在插件 `ui.dialog.show` 对话框内，opencode-native 的按键应答被错误路由，本 PR 修正输入模式判定。
https://github.com/anomalyco/opencode/pull/75691

**4. #75587 [OPEN] feat(desktop)：POC，VS Code 风格会话搜索 + `>` 命令模式**
将统一搜索框改造为 VS Code 式搜索，并引入 `>` 命令模式；关联 #74357、#73672、#49543。属探索性原型，若被接受将改变桌面端搜索主交互。
https://github.com/anomalyco/opencode/pull/75587

**5. #74410 [CLOSED] feat(desktop)：搜索中移除文件条目，会话改为模糊匹配**
同一搜索工作线的后续：统一搜索对话框移除文件匹配、对会话做模糊匹配，与 #75587 构成一条清晰的搜索体验演进路径。
https://github.com/anomalyco/opencode/pull/74410

**6. #75703 [OPEN] feat(desktop)：将项目切换器的操作项固定到页脚**
把 `Other projects` 等尾部动作行固定在项目切换器底部，避免长列表下操作项被滚走。
https://github.com/anomalyco/opencode/pull/75703

**7. #75482 [OPEN] fix(desktop)：assistive 模式下把变更文件行暴露为标题（#75418）**
在 `OPENCODE_ACCESSIBILITY=on` 的 assistive（辅助）模式下，让变更文件行作为 heading 暴露，改善屏幕阅读器导航。
https://github.com/anomalyco/opencode/pull/75482

**8. #75609 / #75607 / #75608（simonklee，均为已关闭的 cli-rs 移植修复）**
三条同批次的 `cli-rs` 上游移植：#75609 在 fork session 对话框中隐藏已暂存的 revert 提示（移植 #71885）；#75607 在子任务运行期间保持后台 subagent 活动摘要处于激活态（移植 #71540）；#75608 计算 tab busy 时忽略空闲前创建的待处理提示（移植 #73288）。
https://github.com/anomalyco/opencode/pull/75609
https://github.com/anomalyco/opencode/pull/75607
https://github.com/anomalyco/opencode/pull/75608

**9. #75606 / #75605 / #75603（simonklee，均为已关闭的 cli-rs 修复/测试）**
继续同一移植线：#75606 支持直接输入 `@skill-id` 附加 skill（不依赖弹窗，移植 #71331）；#75605 修正翻页滚动步长（整页 / 半页，移植 #69374）；#75603 在 `media::kept_prompts_match_typescript` 中归一化 `%7E` 临时目录 URL，修复 Windows 上最后一个失败用例。
https://github.com/anomalyco/opencode/pull/75606
https://github.com/anomalyco/opencode/pull/75605
https://github.com/anomalyco/opencode/pull/75603

**10. #75514 [CLOSED] fix(core)：将 login flag 置于自定义 PTY 参数之前**
关闭 #74427。调整 shell 启动参数顺序，把 login flag 放在自定义命令参数前，同时保留原有行为。
https://github.com/anomalyco/opencode/pull/75514

> 另有文档类 PR #75699：在 Plugins 列表新增 `opencode-extella` 插件条目（生态目录扩充）。

---

## 四、功能需求趋势

从今日 Issue 分布看，社区需求集中在四条主线：

1. **MCP 的可靠性与企业可控性**（#75500 请求超时、#54100 企业安全策略白名单、#30704 官方 MCP Registry 消费）：MCP 已从“能连上”进入到“断连可恢复、可被组织治理”的阶段，是当前最活跃的技术议题。
2. **桌面端（v2 / Rune）交互与无障碍补齐**：#55152 消息输入框可缩放且缩放精确持久、#66167 桌面端 `/clear` 就地重置会话、#74682 Web 拼写检查按需懒加载多语言词典、#75689/#75482 屏幕阅读器与 assistive 模式；桌面端功能完成度与可访问性正成为主要反馈来源。
3. **多实例与运行时会话一致性**：#51213 共享数据目录的会话接管、#60839 休眠唤醒后 TUI 丢失会话视图，指向“会话状态在进程/睡眠边界上的一致性”。
4. **配置与可观测性细节**：#74880 要求 v1 配置形状继续可用（向后兼容）、#54881 希望 LLM 请求带 root session id 头以便跨 sub-agent 归因与追踪。

---

## 五、开发者关注点

- **卡死类缺陷优先级最高**：MCP 无超时、多服务器抢占会话、TUI 休眠后失窗，三者共同表现是“会话仍在跑但无法感知或恢复”，对长任务用户伤害最大。
- **v2 迁移的兼容性与回归敏感**：2.6 起 `options` 配置形状不再解包（#74880）、路由改动导致 HTML 预览失效（#75582）、Wayland 窗口无边框（#74340）——多为近期改动引入，社区对 regression 标签响应积极。
- **跨平台与无障碍缺口集中暴露**：Wayland 无窗口控件、Windows 下 NVDA 标题空白、macOS 扩展被不断判为“已变更”，Linux/macOS/Windows 三个平台的问题在同一天都有新反馈。
- **第三方推理端兼容**：非法 tool schema 会直接让 LM Studio 等客户端整请求失败（#75695），工具 schema 生成的严格校验应纳入自动化测试。
- **账户/支付与计费是长期摩擦点**：订阅支付在特定地区全部被拒（#52958），与 OAuth/API Key 显示不一致（#69237）同属账户域问题。
- **`cli-rs` 正在快速对齐上游 TS 实现**：当日 5+ 条移植 PR 覆盖 skill 附加、翻页、子任务状态、fork 对话框提示等 TUI 行为，说明 Rust CLI 已成为并行维护的重点包，双实现一致性是当前工程主线之一。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报 · 2026-12-23

数据来源：`github.com/badlogic/pi-mono`（earendil-works/pi）

## 1. 今日速览

今日无新版本发布，社区活动仍以 Pi Roam（Web/Mac 端界面）的缺陷收敛为主：一天内有十余个 roam 相关 Issue 与 PR 闭环，涵盖 reduced-motion 流式文本不可见、新会话打字光标跳回、IME 输入法按键误触、WebKit 滚动跳动等细节修复。模型侧与 Provider 层的两处高关注问题（cacheWarming 静默失效、OpenAI Responses `max_output_tokens` 被压缩到 16）仍在讨论或刚闭环，反映上下文管理与 token 预算计算是目前最敏感的领域。

## 2. 版本发布

过去 24 小时无新 release。（注：Issue #13570 提到 Pi 1.11.0 相对 1.10.0 出现 Obsidian 链接回归，可作为当前版本状态参考。）

## 3. 社区热点 Issues（10 条）

1. **[#10956] cacheWarming “idle” 在扩展接管 `turn_end` 后静默失效** — OPEN，24 评论 / 👍9，今日讨论量最高。报告者给出 507 条 `cache_warming_decision` 事件样本，显示 idle 预热从未以 0.15 概率触发，仅走 `continuationProbability: 1` 路径，怀疑上下文含自定义或 compaction 消息时预热链路被静默短路。影响 prompt 缓存经济性。
   https://github.com/earendil-works/pi/issues/10956

2. **[#9656] Windows + Zellij 全屏下鼠标滚轮滚的是 prompt 历史而非对话记录** — OPEN，17 评论 / 👍7，跨平台终端复用场景的老问题持续有热度（9 月中开单至今）。
   https://github.com/earendil-works/pi/issues/9656

3. **[#13485] Roam `mcp.json` 需支持 headers 与固定 OAuth client** — OPEN，untriaged，4 评论。希望 Pi Roam 的 MCP 配置能与 Pi CLI 的 `mcp.json` 对齐，支持 `!command` 形式的动态 header 值，属于声明式配置一致性诉求。
   https://github.com/earendil-works/pi/issues/13485

4. **[#13258] pi-durable 需在 run 边界等待扩展工作** — OPEN，3 评论 / 👍2。希望即使 run 失败或用户按 Stop，Durable 仍等待扩展收尾，用于 Git 快照式撤销/重做 agent 操作，直指扩展生命周期与持久化语义。
   https://github.com/earendil-works/pi/issues/13258

5. **[#11552] 对不受支持的 tool-result 图片格式做可恢复处理** — OPEN，3 评论。建议在提交给 provider 前校验 MIME 类型，改为模型可见的文本 fallback 而非非法 image block，作者表示可贡献实现，属于健壮性提案。
   https://github.com/earendil-works/pi/issues/11552

6. **[#13448] pi-roam `install.sh` 误判 glibc Linux 为 musl** — OPEN，bug，3 评论。装有 `musl-tools` 的 glibc 系统被报 “Linux with musl has no Node build for the server”，直接阻断安装。
   https://github.com/earendil-works/pi/issues/13448

7. **[#13562] OpenAI Responses 修改一个字符的 system prompt 后 `max_output_tokens` 被 clamp 到 16** — CLOSED，3 评论。长 system prompt 单字符编辑使回复预算从 17,902 掉到 16，请求 `input` 完全一致，且用 `pi -ne` 与本地 mock、独立 `pi-ai` 均复现；属于高影响 token 预算计算缺陷。
   https://github.com/earendil-works/pi/issues/13562

8. **[#12964] google-interactions: 纯图片消息报 400 “Missing text in content of type text”** — CLOSED，3 评论 / 👍1。`gemini-4-neon` 在无伴随文本的图片消息下报错，属 provider 适配层边界条件。
   https://github.com/earendil-works/pi/issues/12964

9. **[#13183] 默认自动压缩在 32k 模型上反复摘要** — CLOSED，2 评论。36 条普通回复触发了 16 次摘要请求，首次压缩后每条 prompt 都再次压缩，可能暴露压缩触发与上下文估算的激进策略。
   https://github.com/earendil-works/pi/issues/13183

10. **[#13570] TUI: Obsidian `obsidian://` 链接在 Pi 1.11.0 失去可点击性** — CLOSED，bug，2 评论 / 👍1。1.10.0 可点击、1.11.0 退化为纯文本，属于版本间回归，报告者已在 Markdown 渲染层复现。
    https://github.com/earendil-works/pi/issues/13570

其他已闭环的小项（供参考）：#10683 OpenAI OAuth 模型选择器显示静态目录、#11925 `/clear` 保留模型与思考等级、#10650 codemode 保留嵌套 Error 消息、#13584 允许扩展控制 `ctx.compact()` 保留量、#13586 Roam 分页文件发现与变更订阅、#13528 新会话光标跳回、#13576 reduced-motion 隐藏流式文本、#13572 HTML widget 插入回答段落、#13563 macOS Pi switcher 列出远程 Pi、#13204 qwen-token-plan-individual 新增模型。

## 4. 重要 PR 进展（10 条）

1. **[#13590] chore(pi-roam): 升级 elanor-react 0.3.0 → 0.3.2** — 关闭。接入 reduced-motion 流式修复（elanor#240），文本随到达即时显示，footer 等待回答结束。
   https://github.com/earendil-works/pi/pull/13590

2. **[#13582] fix(pi-roam): reduced-motion 下跳过回答 footer 淡入** — 关闭。Reduce Motion 开启时 Copy/Quote/时间戳立即可见；关闭时仍保留 300ms 淡入。
   https://github.com/earendil-works/pi/pull/13582

3. **[#13580] fix(pi-roam): elanor-markdown 升级到 0.3.1** — 关闭。将 `marked-cjk-friendly` 固定到 0.1.3，解决 npm 拉到 0.1.4 导致粗体/斜体显示为原始星号（修复 #13515）。
   https://github.com/earendil-works/pi/pull/13580

4. **[#13554] fix(pi-roam): 各输入框忽略 IME 的 Enter/Escape** — 打开。`isComposing || keyCode === 229` 时忽略确认键，针对 WebKit 在确认 keydown 前先触发 `compositionend` 的行为（#13518 后续）。
   https://github.com/earendil-works/pi/pull/13554

5. **[#13559] fix(pi-roam): 输入法 composition 刚结束后的按键保护** — 关闭。在 `composer.tsx` 跟踪输入法生命周期，compositionend 后 50ms 内的按键视为输入法按键不处理。
   https://github.com/earendil-works/pi/pull/13559

6. **[#13541] fix(pi-roam): 改进内置插件的页面文案** — 打开。修正多处以规则代替指引、语法不通的英文文案，提升界面可读性。
   https://github.com/earendil-works/pi/pull/13541

7. **[#13537] fix(env): Windows 下 daemon、ssh、ssh-keygen 不再弹出控制台窗口** — 关闭。定位到 pi-env daemon 在 bash 工具执行时新开终端窗口的问题（worker `detached: true` 链路）。
   https://github.com/earendil-works/pi/pull/13537

8. **[#13526] fix(coding-agent, durable, env): shell 退出后的 bash 超时计时与 Durable 退出码** — 关闭。shell 运行时间从 `spawn()` 起算，并修复 Durable（pi-roam p4 使用）bash 工具的同类问题。
   https://github.com/earendil-works/pi/pull/13526

9. **[#13525] fix(coding-agent): 恢复被已销毁 session 替换的虚拟模型** — 关闭。虚拟模型注册携带 owner 与栈，session 销毁时释放注册并回滚到上一版本，保证共享 `ModelRuntime` 在子 session 退出后仍正确路由。
   https://github.com/earendil-works/pi/pull/13525

10. **[#13532] fix(pi-roam): WebKit 上仅在静止时绘制上方行** — 关闭。解决 Safari/WebKit 长 transcript 向上滚动时因滚动事件任务内 DOM 变更导致 scroll anchoring 失效的跳动（修复 #13531）。
    https://github.com/earendil-works/pi/pull/13532

其他：**[#13566]** 在模型中添加对话框中将 Radius 与 OpenRouter 排序靠前（用 `ModelProvider.sortKey`）；**[#13565]** 为 `InterfaceHeading` 增加可选 `sortKey` 排序能力，同序按标题字母序；**[#13430]** 窄 composer（≤40rem）下上下文仅显示 meter，隐藏 token 数与窗口大小；**[#13457]** macOS 上由宿主应用管理 pi-env，避免 LaunchAgent 被隐私系统识别为独立程序；**[#9157]** Session Tree 搜索框补上光标块。

## 5. 功能需求趋势

- **Pi Roam 扩展性与配置一致性**：`mcp.json` 与 CLI 对齐（headers、固定 OAuth client，#13485）、插件在回答中嵌入 HTML widget（#13572）、插件向 macOS 切换器注入远程 Pi（#13563）、分页文件发现与变更订阅（#13586）、interface/model provider 排序键（#13565、#13566）。
- **上下文与压缩控制权**：`ctx.compact({ keepRecentTokens })`（#13584）、32k 模型上压缩过于激进（#13183）、idle cache warming 静默失效（#10956）、`/clear` 保留模型与思考等级（#11925）——上下文预算正从“核心策略”升级为“可配置、可诊断”。
- **模型目录与 Provider 适配**：新模型加入 allowlist（#13204）、OAuth 下展示账号可用模型而非静态目录（#10683）、纯图片消息的 Google interactions 兼容（#12964）、不支持图片格式的降级（#11552）。
- **跨平台终端与输入法健壮性**：Windows + Zellij 滚轮路由（#9656）、TUI 链接渲染回归（#13570）、IME 组合键处理（#13554、#13559）、WebKit 滚动锚定（#13532）。
- **扩展生命周期与持久化语义**：pi-durable 在 run 边界等待扩展收尾（#13258）、虚拟模型 ownership/栈式回滚（#13525）。

## 6. 开发者关注点

- **可观测性的缺失代价高**：cache warming（#10956）与自动压缩（#13183）的问题都表现为“静默”——没有触发、没有告警，只能靠人工统计事件日志发现，是两条最耗时的排查。
- **token 预算计算的确定性**：`max_output_tokens` 因单字符 system prompt 编辑从 17,902 骤降到 16（#13562），开发者能稳定复现并下沉到 `pi-ai` 独立验证，说明预算推导逻辑需要更可预测、更好测试。
- **WebKit / Windows 是当前缺陷富集区**：滚动锚定、IME keyCode 229、`detached` 子进程弹窗、shell 超时等均集中在这两个平台组合。
- **两端配置需统一**：Roam 与 CLI 的 `mcp.json` 能力不对等，被视为阻碍“声明式管理”的主要摩擦点。
- **UI 细节的质量敏感度上升**：reduced-motion、光标跳回、Obsidian 链接可点击性、英文文案质量等小项都在当天获得讨论与修复，说明 Pi Roam 已进入可用性打磨期。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 · 2026-12-23

> 数据来源：github.com/QwenLM/qwen-code（过去 24 小时更新）

## 一、今日速览

今日社区讨论主要围绕**主干 CI 稳定性**与 **Managed Agent 服务层**展开：CI 失败相关 Issue 在评论数榜单上占据了大多数位置，涉及 Managed Agent gate、E2E、Config 与 video_gen 等测试；与此同时，wenshao 密集提交了多条性能优化（会话删除批处理、跳过 artifact 快照扫描）、Managed Agent 加固与 Web Shell 交互增强类 PR。功能层面，视频生成内置工具、Inbox 经验检索、Goal Stages 可视化与层级化工作区指令，构成新的需求与实现方向。

## 二、版本发布

**v0.31.0-nightly.20261222.d94cbeef**
- 一项加固变更：`fix(managed-agent): harden warm worker pool refill atomicity, failure observability, and standby pins`（作者 @wenshao）。
- 要点：提升 warm worker pool 补充的原子性、补充失败可观测性、固定 standby 的连接。
- 链接：https://github.com/QwenLM/qwen-code/releases

## 三、社区热点 Issues（精选 10 条）

1. **#20732 [CLOSED] Main CI failed: Qwen Code CI — no test identified**（评论 226，bot）
   当前评论数最多，持续跟踪主干 CI 未识别测试的失败，已被关闭。可作为判断主干流水线是否可信的风向标。
   https://github.com/QwenLM/qwen-code/issues/20732

2. **#20783 [OPEN] Main CI failed: E2E Tests — no test identified**（评论 129，bot）
   E2E 通道同类失败仍在进行中，与 #20732 一起构成 CI 噪声的核心问题。
   https://github.com/QwenLM/qwen-code/issues/20783

3. **#21246 [OPEN] Main CI failed: Managed Agent gate — ManagedExtensionTransportTest.concurrent409RetriesBothSucceedWithoutClobberingNewerConfirmedEpoch**（评论 87）
   Managed Agent gate 的并发 409 重试测试失败（另有 +1 项），涉及 SDK Java（full）/ Windows / Java 21 作业，是服务端并发正确性问题。
   https://github.com/QwenLM/qwen-code/issues/21246

4. **#20962 [OPEN] proposal(managed-agent): load-test per-Turn Session locks and narrow the remaining root and tenant locks**（评论 60，@doudouOUC）
   针对 Managed Agent Server 的 per-Turn Session 锁提出一个“测量优先”的方案：先做多 Session 负载测试，量化行锁等待与连接池压力，再收窄 root/tenant 锁，属于高并发性能的结构性议题。
   https://github.com/QwenLM/qwen-code/issues/20962

5. **#21166 [OPEN] Main CI failed: Managed Agent gate — ManagedWorkspaceAdmissionTest.internalTeamLeadPinsPrivatePolicyAndSeparatesPublicReplay**（评论 54）
   工作区准入与策略固定相关测试失败，指向 Managed Agent 的租户/策略隔离边界。
   https://github.com/QwenLM/qwen-code/issues/21166

6. **#21907 [CLOSED] proposal(managed-agent): reduce journal transaction and public streaming costs per Hosted Turn**（评论 6，P0，@doudouOUC）
   目标是在保持首字延迟和重连可靠性的前提下，减少每个 Hosted Turn 的数据库事务与公共流式开销，并分别度量短回复与长回复两种成本。该提案获 P0 优先级且已关闭，说明已被采纳处理。
   https://github.com/QwenLM/qwen-code/issues/21907

7. **#21886 [OPEN] Background task notifications can be delivered into a different session's transcript**（评论 5，P2，bug，@bantoilatoi）
   后台任务 `<task-notification>` 可能被写入不属于该项目目录的会话记录，属于会话隔离的正确性缺陷，对多工作区用户风险较高。
   https://github.com/QwenLM/qwen-code/issues/21886

8. **#21691 [CLOSED] feat(core): Add built-in video generation, editing, and extension to the CLI and Web Shell**（评论 4，@liuxuely0626）
   提议在 Core 中内置 `video_gen` 工具，支持配置视频模型、端点和凭据，在 CLI 与 Web Shell 中生成、编辑、扩展视频；该 Issue 已关闭，与今日 CI 中 `config.video.test.ts` 的失败（#22101）相互呼应，表明相关实现正在实施。
   https://github.com/QwenLM/qwen-code/issues/21691

9. **#21902 [OPEN] Bun AOT Preview Stage 2: updater integration, CI guardrails, archive size, and multi-platform expansion**（评论 5，P3，@yiliang114）
   承接 #21268：Linux x64（glibc）的 Bun AOT 预览版已通过 P0/P1 资格验证并发布，第二阶段将推进 updater 集成、CI guardrail、归档体积与多平台扩展。
   https://github.com/QwenLM/qwen-code/issues/21902

10. **#13384 [OPEN] ci(flaky): Test lane fails on vitest-worker onTaskUpdate RPC timeout under runner load**（评论 4，P2，@wenshao）
    测试全部通过但 vitest 以未处理的 `onTaskUpdate` RPC 超时退出，导致 test lane 不稳定；这是长期存在的 CI 误报，会影响合并判断。
    https://github.com/QwenLM/qwen-code/issues/13384

> 其他值得留意的已更新条目：#22101（今日新增，`config.video.test.ts` 中 video_gen 注册失败）、#22071（今日新增，ManagedSchemaJournalMySqlIT 失败，+11 项）、#19476（P1，tracking：将 `qwen serve` 从 CLI 包抽离，当前有 197 处跨模块引用）、#19337（周额度用量展示，已关闭）、#17054（Web Shell Markdown 内联批注，已关闭）、#22032（侧边栏常驻宿主入口）。

## 四、重要 PR 进展（精选 10 条）

1. **#21519 feat(managed-agent,web-shell): add dual-surface multi-tenant service status and fleet ops console**（@wenshao）
   交付完整的双面多租户状态架构：租户侧观测位于 Web Shell，平台侧 fleet 运维 API 与控制台保持内部专用。
   https://github.com/QwenLM/qwen-code/pull/21519

2. **#22154 perf(session): batch sidecar and snapshot cleanup on session delete**（@wenshao）
   针对 10,000 条目工作区删除会话时触发数百次同步目录扫描和重复元数据锁重写的问题进行批处理优化，附前后 benchmark 证据。
   https://github.com/QwenLM/qwen-code/pull/22154

3. **#22153 perf(core): skip and prefilter artifact snapshot scans during session delete**（@wenshao）
   避免删除大会话时逐行解析 JSONL 以查找 web-preview artifact 快照（多数工作区磁盘上并无快照），与 #22154 一起构成一次大型会话删除优化。
   https://github.com/QwenLM/qwen-code/pull/22153

4. **#17320 feat(core): give the model a read-only get_context_remaining tool**（@xxwtiancai）
   为模型提供只读上下文预算工具，返回上下文窗口、已用令牌（路由未上报真实计数前标注为估算）、剩余量等，属于 agent 自省能力的增强。
   https://github.com/QwenLM/qwen-code/pull/17320

5. **#22081 fix(worker-gateway): harden reply status clamping, poll connectionId, CLI env validation, and guard coverage**（@wenshao）
   #22022 落地的独立 NAT worker gateway 的后续加固，修复合并后对抗式审计发现的五类边界失败，并补齐变异覆盖校验。
   https://github.com/QwenLM/qwen-code/pull/22081

6. **#22119 / #22120 / #22121 feat(inbox): opt-in behavior records and bounded history backfill（episode ledger · experience retrieval · SDK & Web Shell）**（@wenshao，Wave 1）
   一组面向 `main` 的三个独立 PR：行为记录与有界历史回填、按工作区检索历史经验、SDK 与 Web Shell 侧接入；重点回答“历史导入是否需同意、是否会重复计数同一 PR”以及“工作区权限被撤销后已保存的 guidance 如何处理”。
   https://github.com/QwenLM/qwen-code/pull/22119 · https://github.com/QwenLM/qwen-code/pull/22120

7. **#22144 feat(managed-agent): support hierarchical workspace instructions per working directory**（@doudouOUC）
   为 Hosted Session 增加向上递归的层级工作区指令：在嵌套目录中工作的 Session 会收到从 Workspace 根到当前目录路径上的每个 `QWEN.md` 与 `AGENTS.md`。
   https://github.com/QwenLM/qwen-code/pull/22144

8. **#21978 feat(serve): Archive and unarchive sessions when the workspace directory is missing**（@JohnKeating1997）
   当已注册的二级工作区目录缺失时，用户仍可归档/取消归档符合条件的会话，并保留 workspace ID、session ID 与消息；移动会话不丢失数据。
   https://github.com/QwenLM/qwen-code/pull/21978

9. **#22115 feat(web-shell): add Goal Stages inline flow graph and 4-tab inspector**（@yiliang114，基于 #22110）
   为可选 `experimental.goalStages` 功能提供 Web Shell 界面：持久多阶段 Goal 进度、交互式依赖可视化、交付物链接等。
   https://github.com/QwenLM/qwen-code/pull/22115

10. **#22167 / #22149 feat(web-shell): 本地图表化筛选行 & Usage 页按需 Generated UI 交互分析**（@wenshao）
    前者让用户在不调用模型、不丢失原始行号的情况下对选中/筛选表格行本地绘图；后者在 Usage 页面引入按需的 Generated UI 交互分析，均附桌面与移动端前后对比截图。
    https://github.com/QwenLM/qwen-code/pull/22167 · https://github.com/QwenLM/qwen-code/pull/22149

> 其他值得留意：#21206（Web Shell Diagnostics 内置有界 daemon 日志 tail 查看器 + SDK 客户端支持）、#21955（修复 `@` 资源菜单中空的 generated-ui/池条目、以及概览 MCP 计数与 MCP Manager 不一致）、#22157 [CLOSED]（Windows 下不再在 `@TempDir` 中运行 attestation worker）。

## 五、功能需求趋势

- **Managed Agent 服务化与多租户治理**：状态观测双面架构（#21519）、层级工作区指令（#22144）、会话锁与租户锁收窄（#20962）、per-Hosted-Turn 事务与流式成本压缩（#21907）——这是当前投入最集中的方向。
- **性能与延迟**：会话删除路径的批处理/预过滤（#22153、#22154）、首字延迟与重连可靠性（#21907）、`serve` 包边界重构以降低耦合（#19476）、Bun AOT 打包体积与多平台（#21902）。
- **工具与内容生成能力**：内置视频生成/编辑/扩展（#21691）已进入实现期；模型侧上下文预算自省工具（#17320）代表 agent 能力精细化。
- **Web Shell 成为主要交互前台**：Goal Stages 流程可视化（#22115）、本地表格图表（#22167）、Usage 交互分析（#22149）、Diagnostics 日志查看（#21206）、Markdown 内联批注（#17054）、侧边栏常驻宿主入口（#22032）、频道 allowlist 从观测到的联系人中选择（#16931）。
- **持久化记忆与经验复用**：opt-in 稳定抽取窗口以复用前缀（#18724 评审升级）、Inbox 行为记录与经验检索（#22119/#22120）。
- **订阅与用量可见性**：周额度使用百分比与重置时间、`/usage` 与 `/statusline` 展示（#19337）。
- **CI/CD 质量**：多条 flaky 与 gate 失败被长期跟踪（#13384、#20732、#20783）。

## 六、开发者关注点

- **CI 噪声已成为首要痛点**：#20732（226 评论）、#20783（129 评论）以及今日新增的 #22101、#22071 都带有 bot 的“Provisional”说明——“main 已推进、新一次 push run 尚未结束，若通过即可忽略”。高频、高评论量的 CI 失败报告正在消耗社区注意力，并对“能否安全合并”的判断造成干扰。
- **Managed Agent gate 的测试稳定性**：#21246、#21166 指向并发 409 重试、工作区准入策略固定、MySQL journal 等测试，覆盖面包括 SDK Java（full）、Windows、Java 21，说明平台矩阵下的稳定性仍需收敛。
- **测试环境依赖导致的失败**：#22157 将 attestation worker 从 JUnit `@TempDir` 中移出，并改用专用的探测目录，以避免 Windows 下的问题；#13384 报告了 vitest-worker 的 RPC 超时问题，即使测试全部通过，进程也会退出 1，这类“全绿仍红”的误报最影响对 PR 的判断。
- **会话数据隔离与工作区边界**：#21886（通知跨会话写入）与 #21978（工作区目录缺失时仍可归档）反映多工作区、多会话场景下的数据归属与可用性诉求。
- **性能问题要求提供证据**：多条 PR 以“Before/After benchmark 证据 + 截图”为标准提交（#22153、#22154、#22167、#22149、#21955），说明社区已形成以可复现测量支撑性能变更的共识。
- **等待人工评审的流程效率**：#18724 明确以“review escalation”形式请求维护者 triage PR #15924（+2072/−24，21 文件，可合并），#14973 为 PR #14129 的延后评审发现；评审环节的排队等待是贡献者可见的摩擦点。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报 · 2026-12-23

> 数据来源：github.com/Hmbown/DeepSeek-TUI（Issues 实际指向 codewhale-hq/Codewhale 仓库）
> 当日无新 Release，社区活动集中在 **MCP 配置安全、TUI 主题渲染、Bridge 稳定性修复与简体中文文档治理** 四条线。

---

## 1. 今日速览

- 过去 24 小时无新版本发布，但 **0.10.6 相关的问题修复密集落地**：MCP 重名覆盖（#7917）、主题导入后 Agent View 仍显示默认蓝色（#7930）、终端 Home 屏版本号背景块（#7931）均已定位并有对应 PR 合并。
- **Bridge 系列稳定性修复成为本日 PR 主力**（#7938–#7941 连续四连），集中处理 webhook 饱和、过期回复路由、超时响应与消息 claim 回滚，属于长期被诟病的投递可靠性问题。
- **简体中文文档治理启动**：#7802 提出 EPIC 级重建计划，#7927 请求审校 0.10.6 新增中文文案，说明本地化流程缺口已被维护者正式承认。

---

## 2. 版本发布

> 过去 24 小时无新 Release（0.10.6 为当前在网版本，commit `a09cc877ef35`）。

---

## 3. 社区热点 Issues

> 说明：数据源过去 24 小时内更新的 Issue 共 **6 条**，不足 10 条，此处全部列出。

### ⚠️ #7917 `[bug, agent-ready, area:mcp, priority:p1]` 添加同名 MCP server 会静默覆盖并丢失配置
- 作者：Hmbown｜更新：2026-12-23｜评论：3｜👍 0
- **为何重要**：`codewhale mcp add` 与 `/mcp add` 使用已存在的名称时会**静默替换**该 server，手写的 `env`、headers、工具过滤器、超时配置全部丢失，且被禁用的 server 会被重新启用。这是 P1 级数据丢失风险，直接破坏用户对配置持久化的信任。
- **社区反应**：3 条评论，已标记 `agent-ready`（可交由 Agent 自动处理），并有 PR #7932 合并修复。
- 链接：codewhale-hq/Codewhale Issue #7917

### #7927 `[lang:zh]` 请求审校 0.10.6 新增的简体中文文案
- 作者：Hmbown｜更新：2026-12-23｜评论：4｜👍 0
- **为何重要**：0.10.6 的新增中文文本未经本地化审校者审阅就进入了 `main`（commit `472b99e5a266…`），维护者主动 @SparkofSpike 请求 review 并承诺修复。反映**本地化缺少合并前门禁**这一流程问题。
- **社区反应**：4 条评论，为当日 Issue 中讨论最活跃的一条。
- 链接：codewhale-hq/Codewhale Issue #7927

### 🟢 #7930 `[bug, area:tui, needs-triage]` 导入主题后 Agent View 仍保留默认蓝色选中行
- 作者：Hmbown｜更新：2026-12-23｜评论：1｜👍 0（已 CLOSED）
- **为何重要**：导入主题后终端大部分已切换配色，但 Agent View 的选中行与分隔线仍为默认 navy，在暖色主题下尤为刺眼。版本 0.10.6（`a09cc877ef35`）。根因不在 Agent View 本身，而是多数视图直接使用 `palette::` 常量。
- 链接：codewhale-hq/Codewhale Issue #7930

### 🟢 #7919 `[bug, agent-ready, priority:p2, simplification]` 同一 helper 的多份拷贝行为不一致
- 作者：Hmbown｜更新：2026-12-23｜评论：1｜👍 0（已 CLOSED）
- **为何重要**：一处简化类 Issue 涵盖三个真实体验缺陷——小米 MiMo 按量计费用户只设置 token-plan key 时得到的是 provider 拒绝而非“key missing”；Windows 上打开被其他进程占用的 Chat 会话时抛出原始系统错误；Fleet 状态文本过长。
- 链接：codewhale-hq/Codewhale Issue #7919

### 📋 #7802 `[documentation, area:localization, tracking]` EPIC：重建简体中文文档
- 作者：SparkofSpike｜创建：2026-12-14｜更新：2026-12-23｜评论：0
- **为何重要**：`docs/zh_hans/` 自 #5482 起与英文源并行维护，已出现**版本漂移、术语分裂、可读性下降**三类问题。这是本地化方向的长期跟踪主线，与 #7927 互为因果。
- 链接：codewhale-hq/Codewhale Issue #7802

### 🪄 #7931 `[cosmetic, area:tui, needs-triage]` Home 屏版本号被绘制在深色背景块上
- 作者：Hmbown｜更新：2026-12-22｜评论：0
- **为何重要**：Home 屏上 `v0.10.6 (a09cc877ef35)` 以及文件夹与分支之间的 `·` 落在深色方块上，而产品名、目录、分支直接绘制在水面上，视觉不一致。属纯外观问题，但影响首屏观感。
- 链接：codewhale-hq/Codewhale Issue #7931

---

## 4. 重要 PR 进展

### 9 个 PR 已合并（CLOSED）

1. **#7932** `fix(mcp)` 拒绝添加已存在的 MCP server 名称 — 修复 #7917 的根因，`codewhale mcp add` 与 `/mcp add` 两条路径均改为拒绝重名，不再丢弃 `env`/headers/过滤器/超时与 `enabled = false` 状态。作者：Hmbown
   链接：codewhale-hq/Codewhale PR #7932
2. **#7935** `fix` 统一 MiMo key 校验、relay 锁竞争与 Fleet 标签 — 对应 #7919 的三处 helper 拷贝发散；Xiaomi MiMo 改为「计费模式感知」的单一 env 规则驱动 key 查找与存在性判断。作者：Hmbown
   链接：codewhale-hq/Codewhale PR #7935
3. **#7933** `fix(tui)` 导入主题后为所有视图着色 — 修复 #7930；根因在于多数视图直接使用 `palette::` 常量，未走 `ColorCompatBackend` 的替换路径。作者：abdelrahmanwesamgad
   链接：codewhale-hq/Codewhale PR #7933
4. **#7941** `fix(bridge-core)` 回滚失败的消息 claim 并隔离合并写入 — `ThreadStore.claimMessage` 在持久化 claim 失败时回滚 `inflight[messageKey]`，使瞬时写失败后的重投被正确识别为 `"new"` 而非误判。作者：NieZhuZhu
   链接：codewhale-hq/Codewhale PR #7941
5. **#7940** `fix(hooks)` 防止 webhook 饱和阻塞本地 outbox 追加 — 即使 `WEBHOOK_MAX_INFLIGHT` 全部被慢端点占用，本地 JSONL 生命周期 outbox 追加仍保持非阻塞，超量投递进入有界 FIFO 队列。作者：NieZhuZhu
   链接：codewhale-hq/Codewhale PR #7940
6. **#7939** `fix(dingtalk-bridge)` outbox 满时刷新过期回复路由 — `DingTalkBridge.accept()` 触及持久队列上限且待投递条目正等待已过期 `sessionWebhook` 时，持久化新的有效路由。作者：NieZhuZhu
   链接：codewhale-hq/Codewhale PR #7939
7. **#7938** `fix(weixin-bridge)` 让非 2xx 超时响应走重试 — 移除 `apiGet` 中对 `524`/`"timeout"` 的提前返回，改为 reject 并交由 `waitForLogin` 既有重试循环处理，避免把 HTML 响应当成有效结果。作者：NieZhuZhu
   链接：codewhale-hq/Codewhale PR #7938
8. **#7937** `fix(skill-install)` 剥离 YAML 行内注释 — 对未加引号的 frontmatter plain scalar、块标量头（含 `|2-` 等显式缩进标记）、块序列项统一去除 YAML 1.2 行内注释。作者：NieZhuZhu
   链接：codewhale-hq/Codewhale PR #7937
9. **#7934** `fix(tools)` 持久终端 shell 退出时立即上报 — 命令结束持久 shell（`exit 3`、`set -e` + 失败、`exec`、信号）后不再等满超时再报「仍在运行」，而是返回 `exited`。作者：yunshu0909
   链接：codewhale-hq/Codewhale PR #7934

### 待审查（OPEN）

10. **#7942** `fix(engine)` 让慢速显式 MCP 连接继续保持运行 — Fixes #7909。引擎对显式选择的 MCP server 握手最多等待 5 秒，且该 5 秒被同时用作连接截止时间，超时即中止尝试。作者：Walternater
    链接：codewhale-hq/Codewhale PR #7942

### 其他

- **#7936** `feat(web)` 新增 Olostep 作为 web 搜索提供方 — 作为可选 `[search]` 后端接入 Web 工具，附带作者披露的厂商利益声明（OPEN）。
  链接：codewhale-hq/Codewhale PR #7936
- **#7928** `docs` 修正 Fleet 角色设置说明与过期的贡献者路径 — 拆为两个 commit，仅文档改动，无 Rust 变更（CLOSED）。
  链接：codewhale-hq/Codewhale PR #7928
- **#7832 / #7830** 依赖升级：`softprops/action-gh-release` 3.0.5 → 3.0.6；`ansi-to-tui` 8.0.1 → 9.0.0（dependabot，CLOSED）。
- **#7687** `feat(providers)` 新增 GenMagic OpenAI 兼容 provider（`genmagic`）— 遵循 #7525 的 descriptor/默认覆盖/金测试/文档模式（CLOSED）。
  链接：codewhale-hq/Codewhale PR #7687

---

## 5. 功能需求趋势

1. **MCP 生态成熟度**：从「能连」转向「配置安全与连接容错」——重名覆盖保护（#7917/#7932）、显式选择的慢速 server 握手超时导致误中断（#7909/#7942）。MCP 是当前优先级最高的功能域。
2. **TUI 主题与视觉一致性**：主题导入未覆盖全部视图（#7930/#7933）、Home 屏文本渲染瑕疵（#7931）表明 TUI 进入打磨期，配色需走统一的 palette 抽象层。
3. **Bridge / 集成层可靠性**：钉钉、微信、webhook、通用 bridge-core 连续 4 个 PR 均围绕队列饱和、过期路由、瞬时失败重试与状态回滚，官方自研集成正被生产场景倒逼加固。
4. **Provider 与凭据模型**：新增 OpenAI 兼容 provider（GenMagic）、修复小米 MiMo「计费模式感知」key 校验，说明多 provider + 多计费形态的凭据规则正在标准化。
5. **本地化即文档基础设施**：#7802 的 EPIC 重建与 #7927 的 merge 前审校缺失，指向同一需求——需要在 CI 层面为简体中文文本与文档建立门禁。
6. **终端工具语义精度**：持久 shell 退出应即时反馈（#7934），属于 Agent 工具返回值语义的一次细化。

---

## 6. 开发者关注点

- **静默数据丢失最伤信任**：MCP 同名覆盖会抹掉手写配置并悄悄重新启用被禁用的 server，且命令回报「added」。用户预期「拒绝 + 报错」而非「覆盖 + 成功」。
- **错误信息不表达真实原因**：MiMo 按量计费用户只配 token-plan key 时收到 provider 拒绝而非明确的「key missing」；Windows 锁竞争暴露原始系统错误；Fleet 状态文本过长——三者被归入同一「helper 拷贝发散」Issue，暗示代码复用缺口正在制造体验不一致。
- **超时语义混淆**：引擎把「握手进度提示」的 5 秒阈值同时当作连接截止时间（#7909），以及持久 shell 已退出却等到超时才报「仍在运行」（#7934），两处都说明超时逻辑缺少「完成/失败/仍在进行」三态区分。
- **跨平台细节仍需盯**：Windows 文件/会话锁的报错体验是当日唯一显式平台差异问题。
- **社区贡献门槛与透明度**：外部贡献已进入 provider 新增（#7687、#7936），其中 #7936 作者主动声明厂商利益；维护者通过 #7802 的 tracking EPIC 显式记录本地化欠账，流程透明度在改善。

---

**备注**：本日报所有条目均基于上述 Issue/PR 的标题、标签与摘要事实；摘要字段在原文中被截断的部分（以 `...` 结尾）未作推测性补全。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*