# AI CLI 工具社区动态日报 2026-12-08

> 生成时间: 2026-12-08 10:56 UTC | 覆盖工具: 9 个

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

# AI CLI 工具生态横向对比分析报告（2026-12-08）

> 数据来源：各工具 GitHub 仓库当日社区摘要。所有数字均取自所提供材料；摘要中未给出确切数量的，标注为“未披露”，不做推断。

---

## 1. 生态全景

当前 AI CLI 工具生态已从“能力展示”阶段进入“工程可靠性”阶段：各社区讨论重心普遍从新功能转向**沙箱隔离、权限模型、会话状态一致性、容量与限流**等基础可用性问题。Agent/Subagent 的自主性与可信度成为新的分水岭——结果误报、失控循环、挂起等“自动化失控”问题在多个工具中同时出现。同时，跨平台（尤其 Windows）适配、MCP 生态兼容、第三方 provider 适配构成持续的工程债务。付费用户的容量与计费问题在 Codex、OpenCode 中直接转化为高热度争议，显示商业交付链路已成为用户体验的关键一环。多个项目的修复节奏被生命周期机器人、CI 噪音等流程问题拖累，维护流程本身开始影响产品迭代速度。

---

## 2. 各工具活跃度对比

| 工具 | Release 情况 | Issues（提及/亮点数） | PR（提及数） | 活跃度评级（基于当日信号） |
|---|---|---|---|---|
| **Claude Code** | v2.1.339（Haiku 5.5、跨账号会话提示） | 10 条热点 + 4 条补充 | 2 条（均 CLOSED） | 高（Issue 侧；PR 侧偏低） |
| **OpenAI Codex** | 7 个 Rust alpha 预发布（0.176.0-alpha.34→40，无变更说明） | 10 条热点 + 3 条补充 | 10 条（copyberry[bot] 批量） | 高（发布高频、PR 密集） |
| **Gemini CLI** | v0.73.0-nightly（仅镜像标签变更） | 10 条热点 + 1 条备注 | 10 条（多为待推进/被自动关闭） | 高（Issue 讨论热；流程摩擦明显） |
| **GitHub Copilot CLI** | v1.0.123-0/-1/-2 + v1.0.122 | 10 条热点 | 1 条 | 中高（发布多、PR 极少） |
| **Kimi Code CLI** | 无 | 无 | 无 | 无活动 |
| **OpenCode** | v2.4.6（音视频读取） | 10 条热点 | 10 条（内存优化系列为主） | 高（Issue+PR 双热） |
| **Pi** | 无新 Release | 10 条热点 + 2 条附 | 10 条 | 高（Issue+PR 双热） |
| **Qwen Code** | v0.29.6 + desktop + SDK v0.1.47 + nightly | 10 条 + 3 条补充 | 10 条 + 1 条补充 | 高（多产物发布、PR 密集） |
| **DeepSeek TUI** | 无 | 2 条（均为健康机器人） | 3 条（均为 OPEN） | 低 |

**说明**：Issue/PR 数为摘要中列出的条目数，非仓库当日总量；Claude Code、Copilot CLI、DeepSeek TUI 的摘要明确说明因数量不足未凑满 10 条 PR。

---

## 3. 共同关注的功能方向

多个工具社区在同一天指向同一批需求，说明这些是 AI CLI 品类的结构性痛点：

**① 沙箱与权限模型的可靠性（跨工具最集中）**
- **Claude Code**：Auto 模式权限分类器拦截用户明确指令且无拒绝理由（#98478）；Windows ARM64 Cowork 沙箱无法就绪（#66535）；Linux bwrap 沙箱损坏（#64799）。
- **Copilot CLI**：`sandbox`/`disabledSkills` 在 SDK 会话中不生效、钩子 fail open（#5615）；Windows 无登录用户下 `--sandbox` 全部失败（#5707）。
- **Codex**：macOS 桌面端强制 `CODEX_SANDBOX_NETWORK_DISABLED=1` 覆盖用户网络设置（#62967）。
- **共同诉求**：限制必须“真实生效、可解释、可容错”，而非静默绕过。

**② 会话状态与并发一致性**
- **Pi**：两个进程共享同一 session JSONL 无占用检测导致分支分叉（#12266、#8300）。
- **OpenCode**：切换 Responses-API 后 `Missing function_call_output` 使会话卡死（#68981）；多客户端竞争导致服务一分钟启动四次（#68983）。
- **Copilot CLI**：崩溃遗留 `inuse.<pid>.lock` 使会话无法重开（#4805）；跨 CLI/桌面会话同步（#4082，👍19）。
- **Qwen Code**：VSCode 创建的会话在 Desktop 不可见（#19380）。
- **Codex**：归档任务无法删除（#46182，👍19）；未完成工作应可持久化恢复（#55485）。

**③ Agent 自主性与可信度**
- **Gemini CLI**：Subagent 达 MAX_TURNS 却上报成功（#22323）；模型不主动使用 skills/子代理（#21968）；Agent 永久挂起（#21409，👍8）。
- **Claude Code**：静默跳过用户定义工作流步骤（#112404）；safeguards 误判正常讨论。
- **Pi**：自动压缩失败无限重试（#12483）；单条消息约千次垃圾工具调用（#12909）。
- **共同诉求**：结果状态必须可信，需要“熔断”机制，错误必须显式而非错报成功。

**④ 上下文压缩与令牌管理**
- **Pi**：压缩摘要膨胀（#12242，9 次压缩 17k→164k 字符）、压缩死锁（#12914）、cacheWarming 静默失效（#10956）。
- **Qwen Code**：大 MCP 结果后 `/compress` 无法恢复会话（#19506）；microcompaction 持久化（#19512）。
- **共同诉求**：压缩不能放大上下文，不能静默失效。

**⑤ MCP 生态兼容与认证**
- **Gemini CLI**：`structuredContent` 兼容 MCP 2025-06-18（#30554）、资源溯源（#30550）。
- **Copilot CLI**：远程 MCP 反复要求重登（#5651）、凭据写入污染系统凭据库（#5591）、混合 VCS 下 `/mcp search` 400（#4374）。
- **Claude Code**：Linux 沙箱致 MCP server 无法启动（#64799）。
- **共同诉求**：MCP 连接稳定、认证持久、规范兼容。

**⑥ 第三方 provider 与配置有效性**
- **OpenCode**：`tool_choice:"required"` 与新 Anthropic 模型 400 冲突（#46735）；自定义路由下缓存未命中致每轮 10k–20k 未缓存计费（#64783）。
- **Qwen Code**：vLLM 后端 OpenAI 兼容层易 400（#14112）。
- **Gemini CLI**：Browser Agent 忽略 `settings.json` 覆盖（#22267）；`null` 配置段致启动崩溃（#30645）。
- **共同诉求**：配置必须生效、provider 策略差异需被吸收。

**⑦ 付费与容量链路**
- **Codex**：账户级容量错误（#43337，85 评论）、HTTP 200 后流关闭成功率约 46%（#64598）、分离 ChatGPT/Codex 额度（#60835）。
- **OpenCode**：续费支付被拒（#45278，52 评论）、免费额度误报（#69065）。
- **Claude Code**：日本用户 API credits 支付失败（#80055）。

---

## 4. 差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 技术路线特征 |
|---|---|---|---|
| **Claude Code** | 深度 Agent 工作流、插件与持久身份/记忆（PR #25879）、原生二进制分发 | 团队级自动化、依赖固定流程的开发者 | Bun 编译原生二进制（受限平台可移植性争议 #105074）；强调配置分层（#106965）；IDE 集成（#108680） |
| **OpenAI Codex** | 桌面端全栈体验（Browser Use、Sites、音频/听写）、企业消费计划 | 付费 Pro/企业用户、多入口（CLI/macOS/Windows） | Rust 高频 alpha 通道；AI bot 批量提交 PR，工程化推进元数据缓存、Windows 沙箱路径、企业计划识别 |
| **Gemini CLI** | Subagent 架构、AST 感知代码理解（EPIC #22745）、零依赖 OS 沙箱探索（#19873） | 关注 Agent 生态与代码理解能力的开发者 | 夜间版迭代；GCP 沙箱镜像管理；14 天生命周期机器人治理 PR |
| **GitHub Copilot CLI** | 沙箱权限治理、Session Log Viewer 画布、企业策略合规 | 企业/IT 管控环境、headless/CI | Windows 沙箱重点投入（权限重试、断点续跑）；组织级“允许全部须强制沙箱”（v1.0.122）；技能预算告警 |
| **OpenCode** | 多 provider 兼容、Rust CLI 内存治理、音视频多模态 | 自建/第三方模型接入者、桌面端用户 | Rust 客户端集中内存审计（语法树、工具输出、blob 引用）；V2 Session API 结构化输出（#65530） |
| **Pi** | 上下文压缩子系统、扩展 API/RPC、多托管 provider 接入（#11370 六家） | 扩展开发者、脚本化/CI 用户 | 内核锁替代 socket 文件锁（#12635）；json 模式退出码修复（#12913）；XDG 目录迁移 |
| **Qwen Code** | Managed Agent / Hosted Harness、1.x 事件驱动内核（#17045）、ACP 协议对齐 | 托管 Agent 用户、跨端（Desktop/VSCode/WebShell） | 多产物同步发布（CLI/Desktop/SDK/nightly）；编译期 `maxTurns` 校验；CI 稳定性治理 |
| **Kimi Code CLI** | — | — | 当日无活动，无法评估 |
| **DeepSeek TUI** | 安全依赖维护、简体中文本地化术语治理 | 中文用户 | Rust workspace 依赖同步（RustSec 修复 #7742）；术语表与文档对齐 |

**核心差异**：
- **平台策略**：Claude Code 走原生二进制（牺牲广平台覆盖），Copilot CLI 与 Codex 重投入 Windows 企业场景，Pi/OpenCode 走 Rust 客户端性能路线。
- **Agent 治理哲学**：Gemini CLI 与 Claude Code 都在处理“模型是否遵循意图”，但前者聚焦 Subagent 架构层，后者聚焦工作流步骤与 safeguards 行为。
- **商业化侧重**：Codex 与 OpenCode 的社区讨论已深度涉及额度、支付、容量；Copilot CLI 与 Qwen Code 更偏企业合规与托管可靠性。

---

## 5. 社区热度与成熟度

**社区活跃度梯队（基于当日讨论密度与情绪）**
- **第一梯队（讨论最热）**：Claude Code、OpenAI Codex、Gemini CLI、OpenCode、Pi、Qwen Code。均呈现“热门 Issue + 密集 PR”的双热结构，且当日均有实质技术动作。
- **第二梯队**：GitHub Copilot CLI（发布频繁、Issue 热，但 PR 极少，修复主要靠官方内部节奏）、Claude Code 的 PR 侧（当日仅 2 条且均 CLOSED）。
- **低活跃**：DeepSeek TUI（仅机器人健康报告 + 3 条 OPEN PR）、Kimi Code CLI（当日无活动）。

**成熟度信号**
- **快速迭代但伴流程摩擦**：Gemini CLI 多个已通过测试的 PR 因 14 天生命周期机器人在感恩节被自动关闭（#30552 前身等）；Pi 今日 9 个 issue 以 `[untriaged]` 建单即关闭。迭代快，但 triage 吞吐与流程公平性承压。
- **CI 噪音成为负担**：Qwen Code 多条 bot 自动报告的 CI 失败 Issue 长期开启（#18258 226 评论、#18342 244 评论，且多为 “no test identified”），影响真实问题判读。
- **付费信任风险上升**：Codex 容量错误跨数月未收敛（#43337 自 9 月），OpenCode 与 Claude Code 出现支付/额度问题，说明规模扩张期商业交付链路的稳定性尚未跟上功能迭代。
- **AI 起草报告成常态**：Pi 明确披露 #12899、#13009 由 coding agent 起草并附测量数据，报告质量结构化、可复现，但也抬高了维护者吞吐压力。

---

## 6. 值得关注的趋势信号

**信号一：可靠性问题正从“功能缺陷”上升为“自动化信任危机”。**
错报成功（Gemini #22323）、静默跳过步骤（Claude #112404）、失控重试与垃圾调用循环（Pi #12483、#12909）都属于“系统声称完成但实际未完成”的类型，对后续自动化决策的伤害高于显式失败。**对开发者的参考价值**：在设计 Agent 编排层时，应为每一步引入显式的“熔断 + 状态校验”，不要信任单一 success 标记；CI/脚本消费 CLI 时应依赖退出码而非输出文本——Pi 的 #12913 正是修复“失败却返回 0”的实例。

**信号二：沙箱与权限的“静默绕过”是被低估的安全风险。**
Copilot CLI 的 fail open（#5615）、Codex 强制断网（#62967）、Claude 分类器无理由拒绝（#98478）表明：权限系统既可能过度拦截，也可能静默失效。**参考价值**：企业部署前应实测“限制是否真实生效”，不要把 sandbox/allowlist 当作已兑现的承诺；对安全敏感场景，应要求拒绝理由可审计。

**信号三：配置与作用域分层是跨工具的共性缺口。**
Claude 的用户级本地覆盖（#106965，👍11）、Gemini 的 `null` 配置崩溃（#30645）与 settings 被忽略（#22267）、Pi 的 XDG 迁移（#12895）指向同一件事：多环境、多项目、多客户端下的配置语义仍不清晰。**参考价值**：选型时应评估工具的配置分层能力（全局/项目/会话/本地覆盖），这直接影响团队协作与 CI 可复现性。

**信号四：跨平台尤其是 Windows 是“一等公民”之争的战场。**
Claude（ARM64 Cowork、AppX 升级锁）、Codex（沙箱路径、MCP 命名管道）、Copilot CLI（无登录用户沙箱、UNC 路径）、Pi（终端回显、进程树、MCP 残留）、Gemini（Wayland 浏览器代理、PowerShell 7 ACL）——五家工具在 Windows/Linux 桌面端同日报告平台特定问题。**参考价值**：若团队主力为 Windows 或 Wayland Linux，应优先验证目标工具的沙箱、终端与子进程管理在该平台的表现，而非仅看功能列表。

**信号五：provider 适配的成本被严重低估。**
`tool_choice:"required"` 冲突、system prompt 缓存未命中导致每轮 10k–20k 未缓存计费（OpenCode #64783）、vLLM 兼容层 400（Qwen #14112）说明接入第三方模型的真实成本不仅是“配置一个 endpoint”。**参考价值**：自建/混合模型部署需预算 token 成本异常与失败重试的工程投入；对成本敏感场景应实测缓存命中率。

**信号六：维护流程与 bot 治理开始影响产品节奏。**
生命周期机器人误关 PR（Gemini）、CI 噪音淹没真实信号（Qwen）、AI bot 批量提交 PR（Codex copyberry[bot]）——自动化在提速的同时也在制造新的噪音。**参考价值**：评估开源工具时，除功能外也应看其 triage 效率与 PR 处理公平性，这决定了你提的 issue/PR 能否被有效响应。

---

*本报告严格基于所提供各工具 2026-12-08 社区摘要生成；活跃度评级为基于当日信号的定性判断，非仓库历史统计。Kimi Code CLI 当日无活动，DeepSeek TUI 仅机器人报告与中文本地化/安全依赖维护，故相关分析维度从简。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
数据截止：2026-12-08 ｜ 来源：github.com/anthropics/skills

> 说明：本次提供的 PR 数据中评论数均为 `undefined`、点赞均为 0，因此“热门 Skills 排行”按 Issue 引用关系、被修复的 Issue、更新活跃度与影响面综合判断，而非评论数排名。所有状态均基于所给数据。

## 1. 热门 Skills 排行（按受影响 Skills 与 Issue 关联度）

| # | Skill / PR | 功能 | 社区讨论热点 | 状态 |
|---|---|---|---|---|
| 1 | [mcp-builder #1742](https://github.com/anthropics/skills/pull/1742) | 适配 `mcp>=2.0.0` 的 API 变更（`streamable_http_client` 重命名、自定义 Header 配置方式） | 直接修复 #1668，牵涉 MCP 生态集成断裂，影响面最大 | OPEN |
| 2 | [skill-creator #1298](https://github.com/anthropics/skills/pull/1298) | 修复触发评估的误判、Windows 兼容、运行时失败处理 | Skill 开发工具链本身不可靠，被多个 Issue 反复提及 | OPEN |
| 3 | [claude-api（Issue #1487）](https://github.com/anthropics/skills/issues/1487) | 官方内置 skill | 单次工具调用即注入约 156k tokens，直接耗尽上下文 | OPEN |
| 4 | [docx #1792](https://github.com/anthropics/skills/pull/1792) / [docx #1734](https://github.com/anthropics/skills/pull/1734) | LibreOffice 超时报错而非误报成功；孤立批注检测 | 文档 Skill 的“静默失败”问题（报成功但输出错误） | OPEN |
| 5 | [webapp-testing #1980](https://github.com/anthropics/skills/pull/1980) | 移除 `with_server.py` 中的 `shell=True` | 将未净化命令交给 shell 的安全隐患 | OPEN |
| 6 | [xlsx #2019](https://github.com/anthropics/skills/pull/2019) | 解析工作表级定义名与别名（修复 #2013） | 公式外链风险漏报的假阴性 | OPEN |
| 7 | [document-typography #514](https://github.com/anthropics/skills/pull/514) | 文档排版质控：孤行、寡段、编号错位 | 独立社区贡献，面向所有生成文档的通用问题 | OPEN |
| 8 | [academy-guide #1730](https://github.com/anthropics/skills/pull/1730) | 替换 2 个硬 404 的文档 URL | 官方文档链接失效，更新持续至 2026-12-02，维护者关注信号 | OPEN |

## 2. 社区需求趋势（来自 Issues）

- **信任与安全边界**：[Issue #492](https://github.com/anthropics/skills/issues/492)（46 评论）社区 Skill 冒用 `anthropic/` 命名空间，是讨论量最高的话题。
- **组织级协作与分发**：[Issue #228](https://github.com/anthropics/skills/issues/228)（17 评论，👍8）希望在 Claude.ai 内直接共享 Skill，免去手动上传 `.skill` 文件。
- **Skill 评测/触发可靠性**：[Issue #556](https://github.com/anthropics/skills/issues/556)（13 评论）`run_eval.py` 触发率为 0%；[Issue #1352](https://github.com/anthropics/skills/issues/1352) 多 worker 下 UUID 串扰导致假阴性。这是工具链自身的质量诉求。
- **上下文经济**：[Issue #1487](https://github.com/anthropics/skills/issues/1487) 要求 Skill 按需加载、避免一次性注入巨量 token；[Issue #1329](https://github.com/anthropics/skills/issues/1329) 提出 `compact-memory` 符号化压缩状态。
- **质量门禁/治理类新 Skill 提案**：[Issue #1385](https://github.com/anthropics/skills/issues/1385)（推理质量门禁流水线）、[Issue #412](https://github.com/anthropics/skills/issues/412)（agent-governance，已 CLOSED）。
- **文档 Skill 描述规范**：[Issue #2064](https://github.com/anthropics/skills/issues/2064) 指出 description 需说明“何时使用”而非仅“做了什么”；[Issue #202](https://github.com/anthropics/skills/issues/202)（已 CLOSED）批评 skill-creator 文档化、非可执行。
- **跨平台稳定性**：[Issue #1120](https://github.com/anthropics/skills/issues/1120) xlsx 在 Windows 上 `AF_UNIX` 崩溃；[Issue #62](https://github.com/anthropics/skills/issues/62) Skill 消失。

## 3. 高潜力待合并 Skills（评论活跃 / 长期维护中，均 OPEN）

- [skill-creator #1298](https://github.com/anthropics/skills/pull/1298)：更新至 2026-09-16，触及评测核心缺陷，若合并将连带改善 #556/#1352。
- [skill-creator #1997](https://github.com/anthropics/skills/pull/1997)：修正 YAML frontmatter 标量解析，避免评测与描述优化使用错误元数据。
- [skill-creator #1681](https://github.com/anthropics/skills/pull/1681)：支持 `package_skill.py` 直接执行（修复 `ModuleNotFoundError`）。
- [notion-spec-to-implementation / quantitative-resume-auditor #1245](https://github.com/anthropics/skills/pull/1245)：将产品规格转为 Notion 可执行任务，工作流自动化方向。
- [pyxel #525](https://github.com/anthropics/skills/pull/525)：复古 Python 游戏开发与无头验证，2026-03 起持续更新。
- [scnet-hpc #1615](https://github.com/anthropics/skills/pull/1615)：Slurm/SSH 集群运维 Skill。
- [md2video-audio #1703](https://github.com/anthropics/skills/pull/1703)：Markdown 直出带配音 MP4。
- [proofcore-contract-auditor #1771](https://github.com/anthropics/skills/pull/1771)：Solidity/Rust 智能合约静态审计并链上存证。
- [document-typography #514](https://github.com/anthropics/skills/pull/514)：通用文档排版质控。

> 注：以上 PR 在数据中评论数未提供，无法据此确证“评论活跃”，此处依据提交/更新活跃度与影响面筛选。

## 4. Skills 生态洞察

**社区最集中的诉求是“可信与可用”：让 Skill 不冒名、不误报成功、不吞上下文，且其开发/评测工具链本身先要可靠。**

---
*数据来源为给定 PR/Issue 列表，仅展示 50 条中的前 20 PR 与前 15 Issue；部分 PR 摘要为空（如 #1734），已标注但未补充推断内容。*

---

# Claude Code 社区动态日报（2026-12-08）

## 1. 今日速览

今日发布 v2.1.339，在 `/model` 中新增 Haiku 5.5（Bedrock、Vertex、Foundry），并引入跨账号/组织继续会话前的终端提示。社区侧，Windows ARM64 上 Cowork 沙箱无法就绪（#66535）与 macOS 上截图/JS 工具跨扩展失败（#16239）是评论最集中的两个未解决问题；另一批涉及模型行为（跳过用户定义工作流步骤、误触发 safeguards、自动权限分类器拦截用户明确指令）的 Issue 持续引发讨论。

## 2. 版本发布

**v2.1.339**
- `/model` 新增 Haiku 5.5，覆盖 Bedrock、Vertex 与 Foundry。
- 当对话将切换到与开始时不同的账号或组织继续时，终端会先弹出提示，提供“退出 / 更换登录 / 在副本中继续”选项。
- 新增“不再询问”（don't ask again）选项（原文在此处截断，具体适用场景未完整给出）。

## 3. 社区热点 Issues（10 条）

1. **#66535 [OPEN] Windows ARM64 / Snapdragon X Plus 上 Cowork 沙箱始终无法就绪** — 19 条评论、12 👍，是今日评论最多的 Issue；ARM64 Windows 上的 Cowork 可用性受阻，影响面明确。 [链接](https://github.com/anthropics/claude-code/issues/66535)
2. **#16239 [OPEN] 截图与 JavaScript 工具报错 “Cannot access a chrome-extension:// URL of different extension”** — 17 条评论、21 👍，为今日点赞最高；带复现步骤，浏览器扩展类工具链在 macOS 上受直接影响。 [链接](https://github.com/anthropics/claude-code/issues/16239)
3. **#98478 [OPEN] Auto 模式权限分类器拦截用户在同一会话中明确下达的操作（合并、部署、读取测试凭据、验证性读取）** — 10 条评论；长任务被反复中断，且拒绝理由缺失，是自动化工作流的核心痛点。 [链接](https://github.com/anthropics/claude-code/issues/98478)
4. **#112404 [OPEN] Claude 在多次运行中静默跳过用户自定义 slash command 工作流的强制步骤** — 涉及模型与 Agent 行为一致性，对依赖固定流程的团队风险较高。 [链接](https://github.com/anthropics/claude-code/issues/112404)
5. **#73694 [CLOSED] Windows AppX 更新/重启失败（0x80073d02），CoworkVMService 占用包文件锁** — 13 条评论；已关闭，但反映了 Windows 桌面端升级路径的稳定性问题。 [链接](https://github.com/anthropics/claude-code/issues/73694)
6. **#64799 [CLOSED] merged-usr 系统（Arch）上 bwrap 沙箱损坏，导致 MCP server 无法启动** — 12 条评论、6 👍；Linux 沙箱与 MCP 生态的兼容性问题，已标记 stale 关闭。 [链接](https://github.com/anthropics/claude-code/issues/64799)
7. **#80055 [CLOSED] 日本用户无法购买 API credits，卡授权成功但支付失败** — 13 条评论；计费链路问题，涉及多张卡（含新发卡）。 [链接](https://github.com/anthropics/claude-code/issues/80055)
8. **#105074 [OPEN] 建议将 JS bundle 作为“非官方支持、社区维护”产物发布，覆盖无原生二进制的平台** — 指出自 2.1.113 起仅提供 Bun 编译的原生二进制，FreeBSD/OpenBSD/NetBSD/illumos/Termux/QNX 等平台被排除在外。 [链接](https://github.com/anthropics/claude-code/issues/105074)
9. **#106965 [OPEN] 支持 `~/.claude/settings.local.json`（用户级本地覆盖），为 #81990 的再次提议** — 仅 1 条评论但有 11 👍，说明配置分层需求有较强共识。 [链接](https://github.com/anthropics/claude-code/issues/106965)
10. **#115127 [OPEN] Windows 桌面端：点击建议的快捷回复只填入输入框，按 Enter 不发送** — 当日新建、带复现；交互细节缺陷影响日常使用。 [链接](https://github.com/anthropics/claude-code/issues/115127)

另可留意：#115123（v2.1.339 退出时误报 “ignores BUN_INSPECT” 警告，与今日新版本直接相关）、#108680（VS Code 按 session id 归档/取消归档命令）、#93836（Android 权限弹窗误触，已关闭）、#96046（泰语会话中助手语言随机切换，已关闭）。

## 4. 重要 PR 进展

过去 24 小时内更新的 PR 仅 2 条，且均为 **CLOSED**，数量不足以挑选 10 条：

1. **#25879 [CLOSED] 新增 persistent-identity 插件：为 Claude Code 实例提供名称与记忆** — 源自作者并行编排多个 Claude Code 实例的 Emacs 包 Magnus，为每个 agent 提供持久名称与记忆文件。 [链接](https://github.com/anthropics/claude-code/pull/25879)
2. **#65286 [CLOSED] fix(plugins)：为 plugin-dev 补充缺失的 plugin.json manifest** — 修复 `plugins/plugin-dev/.claude-plugin/plugin.json` 缺失导致的插件发现与安装失败。 [链接](https://github.com/anthropics/claude-code/pull/65286)

## 5. 功能需求趋势

- **配置与作用域分层**：`~/.claude/settings.local.json` 用户级本地覆盖（#106965，11 👍），反映多环境/多项目下配置隔离诉求。
- **跨平台可移植性**：为非原生二进制平台发布社区维护 JS bundle（#105074），与 Windows ARM64（#66535）、Arch merged-usr（#64799）问题共同指向平台覆盖不足。
- **IDE / 编辑器集成深化**：VS Code 侧希望开放按 session id 归档/取消归档的命令接口（#108680），便于其他扩展集成。
- **插件与 Agent 身份/记忆**：社区 PR #25879 探索多实例场景下的持久身份与记忆。
- **权限与自动化的可控性**：Auto 模式分类器（#98478）、移动端权限弹窗误触（#93836）显示权限交互既需更少打扰也需更准。

## 6. 开发者关注点

- **权限系统是最大摩擦点**：自动模式分类器拦截用户明确指令且缺乏拒绝理由（#98478），权限弹窗易被误触（#93836），均直接影响长任务连续性与安全性。
- **模型行为可靠性**：静默跳过用户定义工作流步骤（#112404）、safeguards 误判正常讨论（#104470、#104490、#104571）、助手语言漂移（#96046）、尝试恢复已被用户停止的后台 agent（#104576）——社区对“遵循用户意图”的一致性要求强烈。
- **平台与沙箱稳定性**：Windows ARM64 Cowork（#66535）、Windows AppX 升级文件锁（#73694）、Linux bwrap 沙箱（#64799）是跨平台部署的主要阻塞项。
- **版本回归需关注**：#115123 报告 2.1.339 在 Windows 退出时误报 BUN_INSPECT 警告，建议升级后验证。
- **计费链路**：#80055 的支付失败问题虽已关闭，但对日本地区付费用户影响直接。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报 — 2026-12-08

## 1. 今日速览

今日最突出的信号是**容量与限流问题持续发酵**：多条高评论量 Issue 集中反映付费账户在周额度充足的情况下仍频繁遇到 "Selected model is at capacity"，覆盖 macOS、Windows、CLI 与桌面端多个入口。与此同时，AI 自动提交的批次 PR（copyberry[bot]）密集合并，集中在 app-server 元数据缓存、Windows 沙箱路径解析、企业消费计划识别等工程化方向，显示团队正推进底层稳定性与企业适配。

## 2. 版本发布

过去 24 小时连续发布 7 个 Rust 预发布版本：`rust-v0.176.0-alpha.34` 至 `alpha.40`。发布说明仅含版本号，无具体变更内容，属于高频迭代的 alpha 通道，不包含可供解读的功能信息。

## 3. 社区热点 Issues

1. **#43337 — 账户级容量错误，尽管周额度充足**（85 评论，👍7）
   ChatGPT Pro 20x 用户在 `gpt-6-astra`、`gpt-5.6-luna` 上遇到账户特定的容量报错。评论量居首，是本周期最受关注的限流争议。
   https://github.com/openai/codex/issues/43337

2. **#62967 — macOS 桌面端 Local Work 忽略网络访问设置**（34 评论，👍9）
   应用强制设置 `CODEX_SANDBOX_NETWORK_DISABLED=1`，覆盖用户已启用的网络权限，属于沙箱行为与配置不一致的高影响缺陷。
   https://github.com/openai/codex/issues/62967

3. **#47270 — 桌面端 Browser Use 无法发现 Chrome 与内置浏览器标签**（34 评论）
   缺少 ChatGPT 浏览器路由，导致浏览器工具发现失败，影响 Browser Use 核心可用性。
   https://github.com/openai/codex/issues/47270

4. **#60537 — Linux 桌面听写 ducking 永久降低播放增益**（32 评论，👍9）
   音频流在听写结束前消失时，播放增益无法恢复，属可本地复现的回归。
   https://github.com/openai/codex/issues/60537

5. **#64598 — HTTP 200 后流被关闭，约 300 秒重试延迟**（31 评论）
   用户统计六天成功率约 46%，是容量问题中数据最具体的报告，对判断影响面很有参考价值。
   https://github.com/openai/codex/issues/64598

6. **#46182 — 归档的云端任务无法删除**（29 评论，👍19）
   归档界面仅有 Unarchive 而无 Delete，是本批 Issue 中点赞最高者之一，反映长期未满足的基础管理需求。
   https://github.com/openai/codex/issues/46182

7. **#42950 — Sites 公开站点被 Cloudflare 拦截外部访客**（29 评论）
   影响 Codex Sites 对外发布场景，涉及可用性与托管链路问题。
   https://github.com/openai/codex/issues/42950

8. **#63466 — GPT-6.2 Astra / Sol 行为回归**（21 评论，👍15）
   用户报告发布后四个既有应用受持续行为问题影响，执行不可靠、需过多人工监督，属于模型行为层面的质量反馈。
   https://github.com/openai/codex/issues/63466

9. **#44364 — Windows 下无 TUN 时 Chrome 控制失败**（20 评论，👍6）
   作者给出 `cua_repl launch.mjs` 代理规避方案，具备可操作的排障价值。
   https://github.com/openai/codex/issues/44364

10. **#16669 — 允许调整聊天内容宽度**（17 评论，👍52）
    点赞数全场最高，说明界面阅读体验这一轻量需求拥有最广泛的共鸣。
    https://github.com/openai/codex/issues/16669

补充值得关注：#55485 提出"未完成工作应可持久化恢复"的产品级诉求；#60835 建议为付费订阅者分离 ChatGPT 与 Codex 用量额度；#66349 为今日新报的 macOS 端账户关联容量错误。

## 4. 重要 PR 进展

以下均为 copyberry[bot] 于 2026-12-08 提交并关闭的 PR：

1. **#66364 — 从已提交的线程历史填充 turn 元数据缓存**
   避免历史写入时漏更新导致元数据不完整，无需重读存储的 item 正文。
   https://github.com/openai/codex/pull/66364

2. **#66360 — 在 Agents 概览中以只读方式打开归档会话**
   避免选中搜索结果即恢复会话，让用户先审阅再决定是否继续。
   https://github.com/openai/codex/pull/66360

3. **#66359 — 为 app-server 增加实验性唯一目录创建**
   新增 `fs/create...` 接口，处理并发请求选择同名路径时的冲突。
   https://github.com/openai/codex/pull/66359

4. **#66345 — 统一 Windows 沙箱 profile 根路径解析**
   读写根共用同一解析器，展开 `USERPROFILE` 并用规范化路径过滤排除项。
   https://github.com/openai/codex/pull/66345

5. **#66343 — 即时渲染实时 Dot 消息并显示行内进度**
   解决此前需等待历史读取、输入指示器仅显示省略号的问题。
   https://github.com/openai/codex/pull/66343

6. **#66340 — 支持企业消费计划**
   识别 `hc_consumption`、`law`、`finserv` 工作区计划，避免遗漏托管配置与线程用量上报。
   https://github.com/openai/codex/pull/66340

7. **#66319 — 允许网关 base URL 使用回环 HTTP**
   解除 HTTPS 强制要求，便于与本地明文 HTTP 网关完成注册。
   https://github.com/openai/codex/pull/66319

8. **#66317 — Windows 支持启动器提供的 MCP 命名管道**
   此前仅 Unix 支持该端点，Windows 启动器需要可先验证监听者的本地传输。
   https://github.com/openai/codex/pull/66317

9. **#66314 — Guardian 审查历史保留已投递的异步消息**
   修复回复缺少对应问题时语义丢失（如仅剩 "Yes"）的问题。
   https://github.com/openai/codex/pull/66314

10. **#66311 — 为图像生成输入保留源路径**
    避免跨操作系统路径在读取历史时无法通过绝对路径校验。
    https://github.com/openai/codex/pull/66311

另：#66328 允许受本地执行约束时建立 Cloud CLI 连接；#66312 统一插件 manifest 加载。

## 5. 功能需求趋势

- **会话与任务生命周期管理**：归档会话只读打开、删除归档任务、未完成工作的持久化与安全恢复（#46182、#39839、#55485、#66360），是本周期最密集的产品诉求簇。
- **桌面端界面可调性**：聊天内容宽度可调（#16669，👍52）、Activity 侧栏保留项目上下文（#66046）。
- **付费额度模型细化**：分离 ChatGPT 推理与 Codex 用量额度（#60835），反映商业用户对计费透明度的关注。
- **浏览器与外部工具集成稳定性**：Browser Use 标签发现、Chrome 控制、插件安装挂起（#47270、#44364、#21672），是跨平台集成的主要故障源。
- **IDE 集成**：VS Code 扩展完成回合后卡在流式状态（#50084），虽评论不多但直接影响日常编码工作流。

## 6. 开发者关注点

- **容量错误的长期化**：多个 Issue 跨越数月仍在更新（#43337 自 9 月、#42169 自 9 月、#64598 自 11 月），且今日仍有新报（#66349），说明问题未收敛，付费用户对"额度可用但模型不可用"的感知尤为强烈。
- **平台差异明显**：Windows 与 Linux 桌面端的沙箱、网络、音频与连接问题占比较高，macOS 则是 Browser Use 与容量错误的主要报告来源。
- **基础可用性优先于新功能**：高赞 Issue 集中在删除归档、调整宽度、侧栏上下文等小需求，以及流式状态卡死、网络设置被忽略等功能性缺陷，提示社区更在意日常流程的确定性。
- **模型行为质量成为独立议题**：#63466 将执行不可靠、需过多人工监督作为核心问题提出，指向对模型行为稳定性的持续审视。

---

*说明：上述内容均基于提供的 GitHub 数据整理；版本发布未提供变更说明，故未做功能推断。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报（2026-12-08）

## 今日速览

今日发布 v0.73.0 夜间版，唯一变更是为被取代的沙箱镜像打上 `update-available` 生命周期标签，属基础设施维护而非功能更新。社区方面，Subagent 可靠性仍是绝对焦点：MAX_TURNS 被误报为成功（#22323）、通用 Agent 挂起（#21409）、browser 子代理在 Wayland 下失败（#21983）等多条 P1 级问题持续活跃讨论。此外，一批 2026-11-23 至 11-30 期间提交的修复 PR 因 14 天生命周期机器人在感恩节假期期间被自动关闭或临近超期，安全与 MCP 相关修复仍在等待推进。

## 版本发布

**v0.73.0-nightly.20261208.g1de1add13**
- 变更：`chore(gcp)` 为被取代的沙箱镜像添加 `update-available` 生命周期标签（PR #30629）
- 影响：仅涉及 GCP 沙箱镜像管理，无用户可见功能变更
- 关联：版本号提升 PR #30674（自动生成）
- https://github.com/google-gemini/gemini-cli/releases

## 社区热点 Issues（按重要性排序）

1. **#22323 [P1] Subagent 达到 MAX_TURNS 却上报 GOAL 成功** — 14 条评论，今日最热。`codebase_investigator` 在未做任何分析就触及回合上限时仍返回 `status: "success"`，掩盖了中断事实。这是 Agent 结果可信度的核心问题，已进入 need-retesting 阶段。
   https://github.com/google-gemini/gemini-cli/issues/22323

2. **#21409 [P1] 通用 Agent 永久挂起** — 8 条评论、8 个点赞（本批最高赞同），用户报告简单操作如建文件夹也会挂起长达一小时。高赞说明影响面广，直接损害日常可用性。
   https://github.com/google-gemini/gemini-cli/issues/21409

3. **#21983 [P1] browser 子代理在 Wayland 下失败** — Linux Wayland 用户无法使用浏览器子代理，属平台兼容性阻断问题。
   https://github.com/google-gemini/gemini-cli/issues/21983

4. **#19873 [P2] 利用模型的 bash 亲和性：零依赖 OS 沙箱 + 执行后意图路由** — 9 条评论。提议让 Gemini 3 充分发挥其原生 POSIX 工具链使用能力，属较大型架构增强，讨论度仅次于 #22323。
   https://github.com/google-gemini/gemini-cli/issues/19873

5. **#21968 [P2] Gemini 不主动使用 skills 和子代理** — 即使任务高度相关，模型也不自发调用自定义技能/子代理，需显式指令。这直接削弱了 Agent 生态的价值，是功能设计层面的关键反馈。
   https://github.com/google-gemini/gemini-cli/issues/21968

6. **#22745 [P2] 评估 AST 感知的文件读取、搜索与代码库映射** — EPIC 级追踪，7 条评论，配套 #22746 调查 AST 感知 CLI 工具（推荐 tilth / glyph）。目标是减少回合数、提升 `codebase_investigator` 精度。
   https://github.com/google-gemini/gemini-cli/issues/22745

7. **#22267 [P2] Browser Agent 忽略 settings.json 覆盖（如 maxTurns）** — 配置系统失效问题，与 #22232 的会话接管/锁恢复需求同源（同一作者 hsm207）。
   https://github.com/google-gemini/gemini-cli/issues/22267

8. **#22672 [P2] Agent 应阻止/劝退破坏性操作** — 复杂 git 操作中模型可能使用 `git reset` 或 `--force` 等命令，缺少更安全的替代引导。安全相关，值得优先关注。
   https://github.com/google-gemini/gemini-cli/issues/22672

9. **#23571 [P2] 模型频繁在随机位置创建临时脚本** — 限制 shell 执行后，模型在多个目录生成 edit 脚本，污染工作区，影响干净提交。
   https://github.com/google-gemini/gemini-cli/issues/23571

10. **#24246 [P2] 工具数超过 128 个时触发 400 错误** — 期望 Agent 更智能地限制启用工具范围，属工具规模扩展的容量瓶颈。
    https://github.com/google-gemini/gemini-cli/issues/24246

（备注：文档类 #29937 指 README 的 MCP 示例误导性地使用 `@github` 等前缀，建议更正并区分 checkpointing 与 session 管理，社区关注度较低但影响新用户理解。）

## 重要 PR 进展

1. **#30417 [CLOSED, P2] 加固 a2a-server 安全** — 修复三个漏洞：强制 Bearer 令牌鉴权（`GEMINI_IPC_SECRET` / `CODER_AGENT_AUTH_TOKEN`）、`Host`/`Origin` localhost 校验、防止恢复路径穿越。安全等级高但当前为 CLOSED 状态，需关注是否重开。
   https://github.com/google-gemini/gemini-cli/pull/30417

2. **#30552 [OPEN, security] YOLO 模式下正确应用 taint 与构建文件检查** — 作者注明其前身 #30268 已通过 CLA、E2E 与 Gemini review，却因 14 天生命周期机器人在感恩节周末被自动关闭，反映流程问题。
   https://github.com/google-gemini/gemini-cli/pull/30552

3. **#30554 [OPEN] MCP 工具结果保留 `structuredContent`** — 兼容 MCP 2025-06-18，避免丢弃或解析报错。
   https://github.com/google-gemini/gemini-cli/pull/30554

4. **#30550 [OPEN] MCP 嵌入文本资源保留 uri 与 mimeType 溯源** — 修复 #30546，在嵌入资源前附加轻量溯源头。
   https://github.com/google-gemini/gemini-cli/pull/30550

5. **#30551 [OPEN, P2, enterprise] safeJsonStringify 保留共享非循环引用** — 修复 #29406，原实现用全局 WeakSet 且回溯时不删除，导致 OTel 复用数组等被误判为循环。
   https://github.com/google-gemini/gemini-cli/pull/30551

6. **#30677 [OPEN] SDK：会话恢复时重建遗留工具调用历史** — 改用 `convertSessionToClientHistory()` 保留仅含元数据的 `toolCalls` 及响应，修复恢复后历史丢失。
   https://github.com/google-gemini/gemini-cli/pull/30677

7. **#30678 [OPEN] 清理 setup 失败时遗留的 mkdtemp 临时目录** — 覆盖 `modifiable-tool.ts` 等路径的异常清理。
   https://github.com/google-gemini/gemini-cli/pull/30678

8. **#30675 [OPEN] Windows ACL 检查时剥离 PSModulePath** — 修复从 PowerShell 7（`pwsh`）启动时调用 `powershell.exe` 5.1 失败的问题。
   https://github.com/google-gemini/gemini-cli/pull/30675

9. **#30645 [OPEN] settings.json 中 null / 非对象 schema 段保留默认值** — 防止 `advanced: null`、`hooksConfig: null`、`security.auth: null` 引发启动 `TypeError` 崩溃。
   https://github.com/google-gemini/gemini-cli/pull/30645

10. **#30672 [CLOSED] 默认沙箱镜像移除全局 npm/npx 并文档化 opt-in** — `ARG INCLUDE_NPM` 默认 false，镜像仅含 Node.js 22 与内置 gemini CLI，收紧默认攻击面。
    https://github.com/google-gemini/gemini-cli/pull/30672

## 功能需求趋势

- **Subagent / Agent 可靠性**（最高频）：从结果误报（#22323）、挂起到调用意愿不足（#21968）、配置不生效（#22267），覆盖可信度、稳定性、可控性三个维度。
- **代码理解能力升级**：AST 感知的文件读取、搜索与代码库映射（#22745、#22746），以及改进 `codebase_investigator`（#18282，含是否改名为更通用的 `explore_context`）。
- **Agent 示例与生态建设**：在官方仓库内整理可复用的子代理示例（#18283），Local Subagent Sprint 1（#20195）。
- **安全与破坏性防护**：破坏性命令劝阻（#22672）、AST 之外的沙箱方案（#19873）。
- **工具容量与规模问题**：工具数超限导致 400（#24246）。
- **开发者体验细节**：未发送草稿持久化（#30508，opt-in `general.saveDraftPrompt` + `/save-prompt`）、临时文件治理（#23571、#21000 原生文件工具维护任务跟踪器）。
- **文档准确性**：MCP 示例与 checkpointing/会话管理概念区分（#29937）。

## 开发者关注点

1. **Agent 结果不可信**：成功状态与实际中断不一致（#22323）是当前最刺痛用户的问题——错报成功比显式失败更危险，会误导后续自动化决策。
2. **挂起与平台兼容**：通用 Agent 永久挂起（#21409，8 赞）与 Wayland 下浏览器代理失败（#21983）构成多平台可用性缺口。
3. **配置系统失效**：Browser Agent 完全忽略 `settings.json`（#22267），叠加 `null` 配置段导致启动崩溃（#30645），用户对"配置能生效、能容错"的诉求强烈。
4. **工作区污染与副作用**：随机临时脚本（#23571）与破坏性 git 命令（#22672）反映对"可预测、可清理、低风险"执行行为的期待。
5. **贡献流程摩擦**：多个已通过测试的 PR（#30552 前身、#30417、#30419、#30418 等）因 14 天生命周期机器人被自动关闭，社区对维护流程的公平性与及时性存在隐性不满，值得维护者关注。
6. **MCP 生态兼容**：围绕 `structuredContent` 与资源溯源的连续修复（#30550、#30554）显示 MCP 集成正处于快速打磨期。

---

*数据范围：github.com/google-gemini/gemini-cli，过去 24 小时更新。Issue/PR 状态以所提供数据为准。*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报（2026-12-08）

## 今日速览
今日发布 v1.0.123 系列三个补丁版，重点是 Windows 沙箱的权限重试与断点续跑，以及 Session Log Viewer 的画布操作。社区 Issue 集中在沙箱/权限、MCP 连接与认证可靠性、会话管理三大主题；新标题中 Windows 无登录用户下 `--sandbox` 全部命令失败（#5707）最值得关注。PR 侧过去 24 小时仅 1 条更新，为 WebSocket responses 关闭方式的文档补充。

---

## 版本发布

**v1.0.123-2**
- 在受支持的 Windows 主机上，若 IT 策略阻止沙箱创建，会以更窄权限重试。
- 沙箱中途拦截命令后，可补充路径并让 Copilot 继续执行，无需重跑已完成步骤，且 Copilot 会被告知中断情况。

**v1.0.123-1**
- 改进：Agent 可加载、检查、配置、选择并导航 Session Log Viewer 画布。
- 修复：内容过滤器终止回复时，模型无内容提示由重复显示改为只出现一次；精简后的 shell 输出中保留不同 pytest warning 与 traceback。

**v1.0.123-0**
- 新增：技能信息因超出 prompt 预算被截断或省略时给出警告，并指向 `SKILL_CHAR_BUDGET` 调整限制。
- 新增：在 `/settings` 中选择启用程序化工具调用（默认关闭，重启后生效）。

**v1.0.122（2026-12-07）**
- 组织可要求“允许全部”模式必须强制启用沙箱，外部工具单独授权。
- MCP 配置中设置 `workspaceIndependent: true`，可让符合条件的本地 MCP 服务器工具更快跨工作区可用。
- 本地会话相关改进。

链接: github.com/github/copilot-cli/releases

---

## 社区热点 Issues（10 条）

1. **#4805 [OPEN] 崩溃主机遗留的 `inuse.<pid>.lock` 导致会话无法重新打开（评论 8）**
   会话数据本身完好但锁文件不被回收，属高频反复触发问题，讨论最活跃。
   github/copilot-cli Issue #4805

2. **#5707 [OPEN] Windows 计划任务无登录用户时 `--sandbox` 下每条命令以 0xC0000142 退出（评论 1，12-08 新建）**
   影响 headless/CI 场景，与今日沙箱改进直接相关，是新的关键回归信号。
   github/copilot-cli Issue #5707

3. **#5591 [OPEN] CLI 向 Windows 凭据管理器写入数百条 `copilot-mcp-oauth`/`copilot-keychain-chunk` 条目，导致其他应用 CredWrite error 8（评论 2）**
   影响系统级凭据写入，波及 `az devops login` 等第三方工具，危害面广。
   github/copilot-cli Issue #5591

4. **#5651 [OPEN] 远程 MCP 服务器反复要求交互式重新登录，持久化 OAuth 凭据不可读（评论 2，需人工分诊）**
   企业用户每天需重登 5 次以上，严重损害 MCP 使用体验。
   github/copilot-cli Issue #5651

5. **#5571 [OPEN] 仅 GHE.com 登录场景下更新器失败：“GitHub credential owner did not provide a token”（评论 7，👍1）**
   GHEC 数据驻留用户的升级路径被阻断，复现版本覆盖 1.0.115 多个补丁。
   github/copilot-cli Issue #5571

6. **#5615 [OPEN] `sandbox` 与 `disabledSkills` 在 SDK 会话或会话中途修改时不生效；阻塞型 `preToolUse` 钩子在超时/输出异常时 fail open（评论 2）**
   安全限制被静默绕过，属安全相关高优问题。
   github/copilot-cli Issue #5615

7. **#4082 [OPEN] CLI 与 Copilot 桌面应用之间的跨应用会话同步（评论 5，👍19）**
   本日点赞最高的功能请求，反映多端协同的强需求。
   github/copilot-cli Issue #4082

8. **#4374 [OPEN] 在带有非 GitHub（Azure DevOps）git remote 的每个仓库中 `/mcp search` 返回 400（评论 2，👍6）**
   混合 VCS 环境下 MCP 注册表浏览完全不可用。
   github/copilot-cli Issue #4374

9. **#5586 [OPEN] Windows：已存在的 UNC 路径在 1.0.114 被内容排除误拒（相对 1.0.108 的回归）（评论 1）**
   权限回归问题，与今日 Windows 沙箱权限重试改进相关。
   github/copilot-cli Issue #5586

10. **#5699 [OPEN] 恢复 1.0.120 移除的经典 transcript 作为可选样式（评论 1，👍2）**
    渲染变更引发用户反弹，说明终端交互偏好需要配置化。
    github/copilot-cli Issue #5699

---

## 重要 PR 进展

过去 24 小时仅 1 条更新，无法凑足 10 条，按实际来源如实列出：

1. **#4770 [OPEN] 记录 WebSocket responses 的关闭方式（作者 1fanwang，更新 2026-12-07）**
   说明模型默认使用 WebSocket responses 端点，当网络阻断 WebSocket 或出现 "400 input item ID does not be..." 类失败时，需记录如何关闭该传输方式。
   github/copilot-cli PR #4770

---

## 功能需求趋势

- **会话管理**：会话锁回收（#4805）、跨 CLI/桌面应用会话同步（#4082）、经典 transcript 可选化（#5699）、时间线默认展开（#2959、#5137）等渲染/会话体验诉求集中。
- **MCP 可靠性**：远程 HTTP MCP 在 `/clear` 或会话重启后滞留失败（#4818）、OAuth 凭据反复失效（#5651）、注册表搜索失败（#4374）。
- **沙箱与权限模型**：组织级强制沙箱与外部工具授权（已在 v1.0.122 部分落地），社区继续反馈 SDK 会话绕过与 fail-open（#5615）、UNC 路径误判（#5586）。
- **企业/认证环境**：GHE.com 登录下更新失败（#5571）、GHEC 数据驻留下 MCP 策略拉取 401/403（#4378，已关闭）。
- **平台细节**：Windows 主题跟随 OS 而非终端背景（#4961，已关闭）、Windows 凭据管理器污染（#5591）。
- **插件/扩展接口**：向内置插件暴露稳定的 turn ID（#5487，已关闭）、带 Memory 时上下文归因接口报错（#5325，已关闭）。

---

## 开发者关注点

- **沙箱可用性**：Windows 上 IT 策略、计划任务无登录用户、UNC 路径三类场景均导致命令被拒或崩溃，是当前最集中的痛点；今日发布的权限重试与断点续跑是针对性改进。
- **安全限制的“静默失效”**：sandbox、disabledSkills 在 SDK 会话或运行中修改后未生效，preToolUse 钩子 fail open，开发者对“限制不可靠”尤其敏感。
- **MCP 认证与持久化**：OAuth 凭据不可读、频繁重登、凭据条目泄漏到系统凭据库，直接影响企业日常使用。
- **企业/数据驻留适配**：GHE.com 登录和 data residency 场景下更新与策略拉取失败，阻碍升级与 MCP 接入。
- **终端交互偏好**：对 1.0.120 移除经典 transcript、默认折叠输出/思考的不满，说明可视化行为应提供显式配置项。

---

*注：本期数据中 PR 更新仅 1 条，故未凑满 10 条；部分 Issue 摘要原文被截断，文中仅引用可见信息。*

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报（2026-12-08）

## 1. 今日速览

今日发布 v2.4.6，新增在 Gemini 原生 API 下通过 `read` 工具直接读取音视频文件的能力。社区侧两条主线最值得关注：一是 Go 托管模型输出畸形 XML/DSML 工具调用导致执行失败（#50206）这一高危问题仍在持续；二是大量桌面端与 Rust CLI 的稳定性、内存与平台兼容问题集中涌现。PR 侧 simonklee 批量提交的 `cli-rs` 内存优化系列构成当日最大技术动作。

## 2. 版本发布

**v2.4.6**
- 音视频文件读取：在 Gemini 原生 API（`generate-content` 与 `interactions`）下，可用 `read` 工具直接读取受支持的音视频文件，并配备独立的滚动媒体预算与压缩体积估算。
- 链接：https://github.com/anomalyco/opencode/pull/68384

## 3. 社区热点 Issues

1. **#45278 订阅续费支付被拒（52 评论，36 👍）** — 同一张卡使用约三个月后突然无法续费，排除了卡片与银行问题。评论量与点赞数均为当日最高，属于直接影响付费用户的账务问题。
   https://github.com/anomalyco/opencode/issues/45278

2. **#50206 [severity:high] Go 模型输出畸形 XML/DSML 工具调用（21 评论）** — 托管模型常返回类似 `<｜DSML｜>` 的非法载荷而非合法 tool-call，导致工具执行失败。标记为 high 且持续两个多月未解，是最影响可用性的推理层缺陷。
   https://github.com/anomalyco/opencode/issues/50206

3. **#56890 [reproduced] 提交首条 prompt 后 Home/End 失效（14 评论）** — 已复现的 TUI 输入回归，直接影响日常编辑体验。
   https://github.com/anomalyco/opencode/issues/56890

4. **#69013 桌面端移动会话后目标项目列表为空（11 评论）** — 数据在库中正确但 UI 不显示，阻塞用户按目录整理会话。当日新建即获 11 条讨论，复现面较广。
   https://github.com/anomalyco/opencode/issues/69013

5. **#65530 [FEATURE] V2 Session API 支持 JSON Schema 结构化输出（6 评论）** — 作者表示愿意贡献实现，属于 SDK 层的可编程性增强。
   https://github.com/anomalyco/opencode/issues/65530

6. **#69047 Windows 无限 "Works" 状态（5 评论）** — 两个系统上均出现，导致新旧会话均不可用，属阻断级桌面缺陷。
   https://github.com/anomalyco/opencode/issues/69047

7. **#69057 Windows 浅色主题下集成终端输入不可见（5 评论）** — 已模拟复现，浅色背景下默认文字仍近白色，终端基本不可用。
   https://github.com/anomalyco/opencode/issues/69057

8. **#46735 [CLOSED] 结构化输出强制 `tool_choice: "required"` 遭新版 Anthropic 模型 400 拒绝（5 评论）** — 揭示了 JSON Schema 输出与 `toolChoice` 的冲突，虽已关闭，但与 #65530 的结构化输出需求直接相关。
   https://github.com/anomalyco/opencode/issues/46735

9. **#64914 Linux 桌面端在 KDE 上泄漏 inotify 实例直至耗尽上限（3 评论）** — 资源泄漏会导致整个用户环境文件监听失效，影响面超出应用本身。
   https://github.com/anomalyco/opencode/issues/64914

10. **#69053 iOS 朗读"双重语音"（4 评论）** — 新回复开始时未取消上一段朗读，导致两路语音叠加，属移动端可感知的体验缺陷。
    https://github.com/anomalyco/opencode/issues/69053

## 4. 重要 PR 进展

1. **#69090 / #69089 修复 vLLM 模型发现** — 原逻辑仅保留 `/v1/models` 中特定 owner 的条目，导致 vLLM Rust 前端（`vllm-frontend-rs`）模型无法被发现；两 PR 均关联 #69085，属重复修复需协调合并。
   https://github.com/anomalyco/opencode/pull/69090 ｜ https://github.com/anomalyco/opencode/pull/69089

2. **#69080 释放已挂载 diff 的语法树** — 修复每个已挂载的 edit、patch 与 Code Mode diff 长期持有语法树导致的内存增长。
   https://github.com/anomalyco/opencode/pull/69080

3. **#69081 停止在每次行更新时复制工具输出** — 消息任一部位变更都会触发全部工具输出复制，属高频路径上的性能浪费。
   https://github.com/anomalyco/opencode/pull/69081

4. **#69086 不在已加载消息中保留 provider 回放状态** — `opencode-native` 内存计划第 5 步，用于削减常驻内存。
   https://github.com/anomalyco/opencode/pull/69086

5. **#69087 将 transcript 媒体按引用读取** — 当服务端以 blob 存储媒体时，客户端改为读取引用，内存计划第 5 步的第三项。
   https://github.com/anomalyco/opencode/pull/69087

6. **#69079 仅挂载视口附近的选择行** — 对话框与插件面板中的列表改为按视口挂载，降低大列表开销。
   https://github.com/anomalyco/opencode/pull/69079

7. **#69082 共享相同模型列表、避免按 key 重建行** — 消除随模型目录和会话规模线性增长的三项开销。
   https://github.com/anomalyco/opencode/pull/69082

8. **#69084 视频瓦片显示静态帧而非暂停播放器** — 来自 Rust 客户端内存审计，避免为不可见视频保留播放器实例。
   https://github.com/anomalyco/opencode/pull/69084

9. **#69069 将 quiet chrome、滑动抽屉、模型选择器与自动化转为正式功能** — 把日常使用的五项实验特性毕业为默认体验。
   https://github.com/anomalyco/opencode/pull/69069

10. **#66728 修复合并子代理报告时丢失早期终端回复** — 当后台 shell 早于子代理结束时，早期 terminal 回复会被覆盖，此 PR 予以保留。
    https://github.com/anomalyco/opencode/pull/66728

## 5. 功能需求趋势

- **结构化输出与 SDK 可编程性**：#65530 要求 V2 Session API 支持 JSON Schema 结构化输出，#46735 则暴露了现有 `tool_choice: "required"` 实现与新版 Anthropic 模型的冲突，二者共同指向"可靠的机器可解析输出"这一方向。
- **TUI 长会话导航**：#64367 提出 transcript 大纲与跳转到任意消息起点，#68191 希望 `tabs.scope` 增加 `"location"` 以仅显示当前目录的会话，均针对多轮长会话的组织效率。
- **桌面端可视化定制**：#62857 要求显示消息发送时间戳，#54364 要求为标签页分配自定义强调色，反映用户对桌面端个性化与信息密度的诉求。
- **输入体验**：#54737 提议在输入框内支持 Markdown，延续对输入区表达能力的关注。
- **多模型与自定义路由支持**：#64783（已关闭）与 #64416 分别涉及自定义路由下的提示缓存策略和 OVHcloud 托管 Qwen 模型的流式结束标记缺失，说明第三方 provider 兼容仍是需求热点。

## 6. 开发者关注点

- **托管推理稳定性为首要痛点**：#50206 的畸形工具调用输出与 #64416 的 `finish_reason` 缺失，都表现为"请求成功但结果不可用"，且需要重试，对自动化流程伤害最大。
- **provider 适配的边界情况**：#46735 的 `tool_choice` 与新版 Anthropic 模型不兼容、#64783 的 GPT 系模型 system prompt 未命中缓存导致每轮 10k–20k 未缓存输入计费，说明不同 provider 的策略差异仍在造成真实成本与失败。
- **跨平台桌面质量**：Windows（#69047 无限 "Works"、#69057 终端不可见、#68983 服务重复启动竞争）、macOS（#69013 会话列表为空）、Linux/KDE（#64914 inotify 泄漏）在 24 小时内集中出现，平台特定缺陷密度偏高。
- **会话与服务状态一致性**：#68981（切换到 Responses-API 后 `Missing function_call_output` 使会话卡死）与 #68983（多客户端竞争导致后台服务一分钟内启动四次）显示状态机与并发协调仍有缺陷。
- **内存与性能治理**：simonklee 围绕 `cli-rs` 的一系列内存 PR 表明 Rust 客户端正处于集中审计阶段，语法树、工具输出复制、列表挂载与媒体 blob 是主要成本来源。
- **免费额度与计费反馈**：#69065 反映会话刚开始即提示免费额度用尽，与 #45278 的支付被拒共同构成付费路径上的信任风险。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报 · 2026-12-08

> 数据来源：github.com/badlogic/pi-mono（earendil-works/pi）。过去 24 小时无新 Release。

## 1. 今日速览

今天无新版本发布，社区焦点集中在**压缩/上下文管理的稳定性**和**会话并发安全**两条主线：自动压缩失败进入无限重试（#12483）、压缩摘要逐次膨胀（#12242）、压缩死锁（#12914）同时存在，而"两个进程共享同一会话文件导致分支分叉"被两处独立报告（#12266、#8300）。同时有一批今日新建并已关闭的 issue（#12904、#12909、#12911 等）集中在**性能与扩展性**上，多名用户明确披露由 AI 编码代理起草报告。

## 2. 版本发布

过去 24 小时无新 Release。

## 3. 社区热点 Issues（10 条）

1. **[#10256] [CLOSED] 终端颜色查询回显泄漏进 prompt，BEL 触发外部编辑器（Windows mintty / ConPTY）** — 27 条评论，今日讨论量最高。0.99.x 受影响、0.87.1 正常，属于明确的版本回归，已关闭。
   https://github.com/earendil-works/pi/issues/10256

2. **[#10956] [OPEN] cacheWarming "idle" 在扩展处理 turn_end 后静默失效** — 21 条评论、👍7。报告给出 507 次 `cache_warming_decision` 事件全部落在 `continuationProbability: 1`、无一在 0.15 的量化证据，说明 idle 预热实际从未触发。
   https://github.com/earendil-works/pi/issues/10956

3. **[#12483] [OPEN][prio:p0] 自动压缩失败后恢复工作并无限重试** — 每次失败均撞上 128k 输出上限，随即再次触发压缩，形成死循环直至手动停止。p0 级别 + 循环风险，最需优先处理。
   https://github.com/earendil-works/pi/issues/12483

4. **[#12242] [OPEN] 压缩摘要随每次更新膨胀（9 次压缩从 17k 涨到 164k 字符）** — 第九次压缩耗时 588 秒、75k 输出 token；另一台机器 5 次后达 88k。压缩本身在放大上下文，与 #12483 相互作用。
   https://github.com/earendil-works/pi/issues/12242

5. **[#12914] [CLOSED] 对话超出目标模型上下文窗口时压缩死锁** — 从 1M 上下文模型切到 500k 模型时，`compact()` 卡死。今日新建即关闭，说明响应迅速。
   https://github.com/earendil-works/pi/issues/12914

6. **[#12266] [CLOSED] 空闲的第二实例用陈旧 leaf 追加，分叉会话树（恢复后落到空分支）** — 与 #8300 同一根因：无进程级占用检测。
   https://github.com/earendil-works/pi/issues/12266

7. **[#8300] [CLOSED] 允许两个进程共享同一 session JSONL，无 in-use 检测** — 早期报告，今日更新并关闭，可视为并发会话问题的正式收敛点。
   https://github.com/earendil-works/pi/issues/8300

8. **[#12899] [CLOSED] 长会话打字卡顿：footer 每次渲染都重算上下文用量与 token 总计** — 报告给出具体数据：226k 条目、428 MB、压缩 513 次，且未加载任何扩展。属可量化性能问题。
   https://github.com/earendil-works/pi/issues/12899

9. **[#12909] [CLOSED] 单条消息的工具调用上限 + 退化循环检测** — 一条消息流式产生约 1,000 次垃圾 bash 调用。与 #12483 同属"失控循环"类风险。
   https://github.com/earendil-works/pi/issues/12909

10. **[#12904] [CLOSED] 按需懒加载 highlight.js 语法与 lovely-mermaid** — 目前启动即同步加载 core + 191 个语法，建议改为首次使用时加载。
    https://github.com/earendil-works/pi/issues/12904

> 附：#12749（Windows 上 MCP stdio 服务在宿主被强杀后残留）、#12807（每次 registerProvider 触发全量模型运行时刷新）亦值得跟踪，因篇幅未列入正文。
> https://github.com/earendil-works/pi/issues/12749 · https://github.com/earendil-works/pi/issues/12807

## 4. 重要 PR 进展（10 条）

1. **[#12913] / [#12908] [CLOSED] json 模式下失败回合返回非零退出码** — 修复 `pi --mode json` 在最后一轮 error/abort/输出上限时仍返回 0 的问题（关闭 #12208）。两个 PR 同日提交，后者标题直接标注 closes #12208。
   https://github.com/earendil-works/pi/pull/12913 · https://github.com/earendil-works/pi/pull/12908

2. **[#11854] [OPEN][inprogress] Windows 上杀掉 bash 命令的整棵进程树** — 现有 `taskkill /F /T /PID` 依赖父 pid 链，会漏掉父进程已退出的子进程。
   https://github.com/earendil-works/pi/pull/11854

3. **[#12635] [OPEN] macOS/BSD 进程锁改为内核锁** — 原先以 `$TMPDIR` 下的 socket 文件表示所有权，持有者被信号杀死后锁文件残留，导致后续获取一直失败直至手工删除。
   https://github.com/earendil-works/pi/pull/12635

4. **[#12903] [CLOSED] 无存储凭据时也能用 LLAMA_BASE_URL 刷新 llama.cpp 目录** — 让 env 配置路径与 `/login` 路径行为一致。
   https://github.com/earendil-works/pi/pull/12903

5. **[#11370] [OPEN] 新增 DeepInfra、Nebius、Ollama Cloud、Scaleway、SiliconFlow、StepFun 六个托管推理提供商** — 模型来自 models.dev，选题依据贡献者活跃度与 issue 请求，是本期最大的模型覆盖变更。
   https://github.com/earendil-works/pi/pull/11370

6. **[#12885] [OPEN] 在扩展加载时注册 editor / footer 工厂** — 新增 `registerEditor()` / `registerFooter()`，消除 session_start 前内置组件的闪烁。
   https://github.com/earendil-works/pi/pull/12885

7. **[#12754] [CLOSED] 向扩展暴露 login/logout 与 LlamaClient** — 扩展自建 llama-server 后可自动登录该 provider。
   https://github.com/earendil-works/pi/pull/12754

8. **[#12902] [OPEN] /model 过滤草稿模型并去重** — 关闭 #12711，改进模型选择列表质量。
   https://github.com/earendil-works/pi/pull/12902

9. **[#12895] [OPEN] p4 文件迁入 XDG 基础目录** — 从 `~/.pi/p4/<name>` 按文件类型分目录存放（ERNDL-1538，含 D1–D11 决策）。
   https://github.com/earendil-works/pi/pull/12895

10. **[#10528] [OPEN][inprogress] 重构 Nix 打包** — 清理 package.nix、改用 `makeBinaryWrapper`、跳过版本检查，已持续两个月。
    https://github.com/earendil-works/pi/pull/10528

> 另：#12900（从环境与 pi 1.0 导入 provider 登录）、#12825（onboarding 中从备份恢复 Pi）今日或近日关闭；#12614 "Google AI Ultra plan" 无描述，无法评估。
> https://github.com/earendil-works/pi/pull/12900 · https://github.com/earendil-works/pi/pull/12825

## 5. 功能需求趋势

- **上下文压缩与缓存预热治理**：#12242、#12483、#12914、#10956 四例指向同一子系统，是本周期最集中的方向。
- **会话并发安全**：#12266、#8300 要求进程级占用检测与 leafId 一致性。
- **性能与启动成本**：#12899（渲染热路径重算）、#12904（懒加载 191 个语法）、#12907（worker bundle 首次构建 7s vs 0.1s）、#12807（provider 注册触发全量刷新）。
- **扩展 API 与 RPC 能力**：#12910（RPC 客户端无法识别 extension 对话框对应的工具调用）、#12911（为浏览器/Workers 导出纯 session helper）、#12885、#12754 扩展能力持续扩张。
- **模型与 provider 覆盖**：PR #11370 批量接入六家托管推理；#12902 优化 /model 列表。
- **平台兼容性**：Windows（#10256、#12749、#11854、#12905）、macOS/BSD（#12635）修复占比高。

## 6. 开发者关注点（痛点与高频需求）

- **循环与失控行为**：自动压缩无限重试（#12483）与单条消息约千次垃圾工具调用（#12909）都缺少"熔断"机制，这是当前最伤信任度的缺陷类型。
- **Windows 一等公民化**：终端颜色回显、MCP 子进程残留、进程树杀不干净、CRLF 技能注册失败（#12905），四项独立问题均只在 Windows 出现。
- **脚本化可靠性**：json 模式失败却返回 0（#12208 / #12913）直接影响 CI 与包装脚本，社区已自带修复。
- **AI 代理起草报告成为常态**：#12899 与 #12909 均明确标注由 coding agent 起草并附带测量数据，报告质量趋于结构化、可复现，同时也抬高了维护者的 triage 吞吐压力（今日 9 个 issue 以 `[untriaged]` 建单即关闭）。
- **JWT 解码正确性**：#12912 指出 `openai-codex` 中 `decodeJwt` / `extractAccountId` 对 Base64URL 的 UTF-8 载荷直接调用 `atob()`，属凭据链路潜在隐患。
  https://github.com/earendil-works/pi/issues/12912

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报（2026-12-08）

## 今日速览

v0.29.6 正式发布，并同步推出桌面版、TypeScript SDK v0.1.47（捆绑 CLI 0.29.6）及 nightly 构建。核心变化是 Managed Agent 为扩展 subagent 引入编译期校验的 `maxTurns` 上限。与此同时，托管 Harness 的可靠性与会话调度问题占据 Issues/PR 讨论主线，CI 失败告警话题仍在持续更新。

## 版本发布

- **v0.29.6**：Release v0.29.6（详细说明见 release notes）。本次更新的一项核心改动来自 PR #19280：`feat(managed-agent): enforce maxTurns for extension subagents`。
- **desktop-v0.29.6**：Qwen Code Desktop 同步版本，含 PR #19280 与 Hosted Harness 交付相关性能改动。
- **sdk-typescript-v0.1.47**：捆绑 CLI 版本 0.29.6（从与 SDK 相同的分支/ref 构建）。
- **v0.29.6-nightly.20261207.38f7c8bf**：nightly 构建，含 PR #19280。

## 社区热点 Issues

1. **#18258 [OPEN] Managed Agent gate CI 失败**：`HostedMonitorRunFaultGatesIT.fg8cProcessCrashesNeverDuplicateOrFabricateOnMySql` 等 28 项以上失败，226 条评论。托管 Agent 门禁长期未通过，是当前最热的稳定性信号。
2. **#18342 [CLOSED] E2E Tests CI 失败（no test identified）**：244 条评论为本期最高；已关闭，说明跑通后得到解决。
3. **#18264 [OPEN] Qwen Code CI 失败（no test identified）**：110 条评论，CI 稳定性问题，标注 `scope/ci-cd`。
4. **#18269 [OPEN] Managed Agent gate — HostedHookCancelFaultGatesIT 等 35 项以上失败**：49 条评论，涉及 Hosted failover E2E。
5. **#19232 [OPEN] 提案：停止丢失已结算的 Hosted Turns 并缩减常驻调度积压**：P2/性能/延迟；提到 Java 侧 Turn 停留在 `ACCEPTED` 的问题，是 #19230 的后续，属于托管 Agent 核心可靠性改进。
6. **#17045 [OPEN] tracking(core)：将 1.0 Preview loop kernel 分批落地到 main**：P1，事件驱动内核 + 单一 `query()` 入口，属路线图级核心重构。
7. **#19386 [OPEN] tracking：Managed Agent /acp 协议与 Daemon /acp 对齐**：目前仅为最小 ACP v1 HTTP/SSE 试点，协议统一是托管 Agent 生态关键。
8. **#19506 [OPEN] 大 MCP 结果超出 provider 输入上限后，手动 /compress 无法恢复会话**：P2/令牌管理；WebShell 中上下文使用率为 68.5% 时，因 `mcp__browser__evaluate_script` 调用后请求失败，属高频实用痛点。
9. **#19380 [OPEN] Cross-client workspace slug 不一致：VSCode 创建的会话在 Desktop 中不可见**（core 0.29.1 与扩展 0.29.5）：影响跨客户端会话连续性。
10. **#16030 / #18486 Linux AppImage 打包问题**：前者为图像粘贴因缺少 WebKitGTK 9 个库而失败，后者为当前 Mesa 下灰窗（libwayland-client 缺 `wl_fixes_interface`），反映 Linux 分发质量。

其他值得留意：#19337 Qwen Subscription 周额度用量展示（功能请求）；#14288 僵尸会话子进程（已关闭）；#14112 vLLM 后端 OpenAI 兼容 provider 全部 400。

## 重要 PR 进展

1. **#19522** `fix(managed-agent): Reclaim drained external Shell capture channels`：Workspace Worker 可连续执行多次前台 Shell，把 64 通道限制为同时保留的输出捕获数量，而非历史累计。
2. **#19513** `fix(managed-agent): reclaim drained external Shell capture channels`：与 #19522 同主题的另一实现，在达到 64 通道上限时按需回收已排空的捕获。
3. **#19512** `fix(core): preserve microcompaction across session resume`：把自动 microcompaction 的编辑持久化到会话记录并在重建历史时重放，原始工具结果仍保留。
4. **#19458** `perf(serve): 消除活跃工作区会话目录缓存抖动与同步目录统计`：修复会话列表多秒级延迟。
5. **#19502** `perf(managed-agent): authenticate a Hosted event push with one query`：写入者校验从只读事务内四次读取降为单次查询。
6. **#19488** `fix(core): 在 QWEN_HOME 重定位时保留 dotfiles 输出样式设置`：修复文档化的 dotfiles 用法。
7. **#19508** `test(cli): 通过共享循环结算模型工具批次`：为移除 Ink TUI 旧循环做准备，约 70 个用例迁移到共享循环。
8. **#19517** `fix(core): 聚合 PR 失败状态时忽略已取消/陈旧及被取代的 check run`：改善 PR 检查判定。
9. **#19285** `fix(cli): Windows 上通过 node 解析 npm-cli.js 探测 npm 版本`：修复 `/doctor`、`/status` 在 Windows 上的 npm 检测。
10. **#19381** `feat(web-shell): 对回复选段进行解释或分支`：转录文本选择弹窗新增三个选择域操作（含基于当前对话上下文的解释）。

另：#19519 客户端分离时关闭虚拟 subagent SSE 流；#19494（Issue）与分页 `read_file` 输出混入展示头相关。

## 功能需求趋势

- **Managed Agent 与 Harness 可靠性**：Turn 结算、调度积压、fault gates、通道回收、ACP 协议对齐，构成当前最密集的开发方向。
- **1.x 核心内核演进**：事件驱动 loop kernel 分批落地（#17045），并伴随 TUI 旧循环清理。
- **性能与延迟**：会话目录缓存（#19458）、事件推送鉴权（#19502）等 `category/performance`、`scope/latency` 项。
- **令牌/上下文管理**：microcompaction 持久化（#19512）、大 MCP 结果后的压缩恢复（#19506）。
- **IDE 与跨客户端集成**：VSCode 远程 webview 失败模式（#12059）、workspace slug 不一致（#19380）。
- **订阅与用量可见性**：周额度展示（#19337）。
- **平台打包**：Linux AppImage（#16030、#18486）与 Windows CLI 探测（#19285）。

## 开发者关注点

- **CI 稳定性是头号噪音源**：多条 bot 自动报告的 CI 失败 Issue 长期开启，评论数极高，且多为 “no test identified”，影响对真实问题的判读。
- **托管 Agent 行为一致性**：Turn 已结算却仍显示 `ACCEPTED`、Shell 启动失败后的结果结算等，开发者希望状态语义明确。
- **跨端体验断裂**：Desktop 与 VSCode 扩展在会话存储与渲染上的差异（slug 不匹配、AppImage 灰窗或粘贴失败）直接影响产品可用性。
- **第三方 provider 兼容**：vLLM 后端的 OpenAI 兼容层易 400（无参工具序列化、`tool_choice:"required"` 不支持），阻碍自定义模型接入。
- **会话管理健壮性**：僵尸子进程、恢复后上下文丢失等长会话场景问题受关注。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报（2026-12-08）

## 1. 今日速览

今日无新版本发布。过去 24 小时动态集中在两类工作：一是针对 TUI 锁文件的 RustSec 安全公告修复（涉及 `serde_json` 与 `rustix`），二是简体中文文档与本地化术语的对齐整理。此外，自动生成的仓库健康周报（#7738）已开启，覆盖 2026-11-30 → 2026-12-07 周期。

> 注：数据来源标注为 `Hmbown/DeepSeek-TUI`，但实际条目均来自 `codewhale-hq/Codewhale`（摘要称 `Hmbown/CodeWhale` 重定向至该仓库）。以下链接以提供的数据为准。

## 2. 版本发布

过去 24 小时无新 Release。

## 3. 社区热点 Issues

过去 24 小时内仅更新 2 条 Issue，均来自自动健康检查机器人，无法按要求筛选 10 条。以下为全部内容：

1. **#7583 [CLOSED] health digest 2026-11-30**
   - 链接：codewhale-hq/Codewhale Issue #7583
   - 内容：覆盖 2026-11-23 → 2026-11-30 的每周仓库健康摘要，只读运行，未产生 PR 或分支变更；含按影响力排序的建议动作（摘要截断于第 1 项）。已在 2026-12-07 更新并关闭，评论 1 条。
   - 关注理由：作为上周健康检查的收尾条目，可作为追踪建议动作落实情况的参照。

2. **#7738 [OPEN] health digest 2026-12-07**
   - 链接：codewhale-hq/Codewhale Issue #7738
   - 内容：覆盖 2026-11-30 → 2026-12-07 的每周健康摘要，同样为只读运行；建议动作第 1 项以 “Un...”（摘要截断）开头，具体内容未完整展示。当前 0 评论。
   - 关注理由：本周新增的健康报告，后续维护者的处理计划值得跟进。

## 4. 重要 PR 进展

过去 24 小时内仅更新 3 条 PR，均为 OPEN 状态，无法按要求筛选 10 条。以下为全部内容：

1. **#7742 fix(pet): update serde_json and rustix in the TUI lockfile**
   - 作者：laozidabo ｜ 创建/更新：2026-12-08
   - 链接：codewhale-hq/Codewhale PR #7742
   - 内容：Pet 拥有独立的 Cargo workspace，在根 workspace 更新后，其锁定构建仍解析到受三条 RustSec 公告影响的版本。该 PR 将 `serde_json` 从 1.0.151 升级至 1.0.157（对应 RUSTSEC-2026-0649 等），并同步更新 `rustix`。
   - 关注理由：属于安全修复，优先级较高，建议优先审查合并。

2. **#7741 docs(zh_hans): align composer wording and the zh-Hans locale terms**
   - 作者：SparkofSpike ｜ 创建/更新：2026-12-08
   - 链接：codewhale-hq/Codewhale PR #7741
   - 内容：修正简体中文界面与 `docs/zh_hans/GLOSSARY.md` 及英文源文档的偏离。例如文档中把 composer 写作“输入区”，而 locale 中使用其他译法，现已对齐；共涉及三项同类问题。
   - 关注理由：提升中文文档一致性，对中文用户阅读体验有直接帮助。

3. **#7740 docs(zh_hans): unify split terminology and extend the glossary**
   - 作者：SparkofSpike ｜ 创建/更新：2026-12-08
   - 链接：codewhale-hq/Codewhale PR #7740
   - 内容：术语表已对相关词汇作出裁定，但简体中文文档中出现同一英文术语对应两三种不同中文译法的情况，甚至出现在同一句中；该 PR 统一 “split” 相关术语并扩充术语表。
   - 关注理由：与 #7741 同属中文术语治理，二者配合可系统性收敛翻译漂移。

## 5. 功能需求趋势

基于本次提供的 Issues 数据，无法提炼实质性的功能需求方向。两条 Issue 均为仓库健康摘要机器人产出，且摘要被截断，未呈现具体的功能诉求（如 IDE 集成、性能、新模型支持等）。PR 侧可见的趋势是**安全依赖维护**与**中文本地化一致性**两条线，但这属于维护性工作而非功能需求。

如需功能需求趋势分析，建议补充完整的 Issue 列表与健康摘要正文。

## 6. 开发者关注点

- **依赖安全**：PR #7742 显示子 workspace（Pet）的锁文件在根 workspace 更新后仍滞后于安全公告，存在被遗漏的 RustSec 风险，说明多 workspace 的依赖同步需要机制化处理。
- **本地化质量**：PR #7740、#7741 连续指出简体中文文档与术语表、英文源之间的漂移，且问题集中在同一英文词多种译法、文档与界面用词不一致，说明需要更严格的术语校验流程。
- **健康报告跟进**：#7583 已关闭、#7738 已开启，但健康摘要中的具体建议动作在提供的数据中被截断，维护者是否落实尚不明确。

---

*说明：本日报严格基于所提供数据生成。要求中的“各取 10 条”因过去 24 小时实际仅有 2 条 Issue 与 3 条 PR 更新而无法满足，已如实列全部条目。*

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*