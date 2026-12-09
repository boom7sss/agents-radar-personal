# AI CLI 工具社区动态日报 2026-12-09

> 生成时间: 2026-12-09 11:23 UTC | 覆盖工具: 9 个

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

# AI CLI 工具生态横向对比分析报告（2026-12-09）

## 1. 生态全景

当前 AI CLI 工具已从"能用"阶段进入"工程化打磨"阶段：今日各工具的高热议题几乎全部集中在稳定性（会话挂起、连接断连、资源泄漏）、认证与凭据生命周期、以及跨端/跨平台一致性上，而非新功能创新。同时，企业级能力成为集体发力点——Claude Code 的组织级 `lockedEffortLevel` 与 Vertex 登录、Copilot CLI 的分平台沙箱策略、OpenCode 的企业 IdP 与网关 Provider 接入，都指向 B 端场景。Provider/网关生态也在快速扩张（LiteLLM、Portkey、Kong、Inference.net），显示工具层正试图与模型层解耦。整体看，这是一个功能趋同、竞争转向可靠性、成本可控性与治理能力的阶段。

## 2. 各工具活跃度对比

> 数据来源为各日报列举条目；"—"表示日报未给出对应统计或无活动。

| 工具 | Release（今日） | 热点 Issue 数（列举/评论规模） | 重要 PR 数 | 今日突出信号 |
|---|---|---|---|---|
| Claude Code | v2.1.340 | 10（#91945 34👍；#91265、#82155 高关注） | 2（全部列出，PR 稀少） | 企业管控 + 恶意评论安全治理 |
| OpenAI Codex | rust-v0.175.0 稳定版 + 6 个预发布 | 10（#25828 41 评论；容量错误多条） | 10（均 copyberry[bot]，CLOSED） | "模型容量不足"集中爆发 |
| Gemini CLI | v0.73.0 + v0.74.0-preview.0 + nightly | 10（#22323 14 评论；#21409 8👍） | 10 | 子代理可靠性与安全修复 |
| Copilot CLI | v1.0.123 ~ v1.0.124-3（5 个） | 10（#2165 24👍；#5611 11 评论） | 3（不足 10） | MCP OAuth + 语音听写 |
| Kimi Code CLI | 无活动 | — | — | 过去 24 小时无活动 |
| OpenCode | v2.5.0 + opencode-native 4 个 preview | 10（#45278 53 评论/36👍） | 10 | Rust 客户端 + Provider 扩张 |
| Pi | 无 | 10（#7547 102 评论） | 10 | Windows 支持路径大讨论 |
| Qwen Code | v0.29.7 + preview + nightly + SDK | 10（#14724 558 评论） | 10 | CI 噪音 + 1.0 内核演进 |
| DeepSeek TUI | 无 | 2（全部，材料仅 2 条） | 2（全部） | 会话恢复一致性 |

**观察**：Codex、Gemini CLI、OpenCode、Pi、Qwen Code 的 PR 活跃度明显高于 Claude Code（仅 2 条）和 Copilot CLI（仅 3 条）；Copilot CLI 与 DeepSeek TUI 的 PR 数量受材料限制，需谨慎解读。Qwen Code 单 Issue 达 558 条评论，是数据中的极端值，主要由 CI 跟踪机器人式失败告警贡献，属噪音而非真实用户讨论。

## 3. 共同关注的功能方向

多个工具社区呈现出高度重合的诉求：

- **MCP 健壮性与 OAuth 生命周期**：Claude Code（#111341 启动失败重试、#115764 网络断连）、Copilot CLI（#4203/#5636 令牌过期即丢工具，静默刷新缺失）、Pi（#12931 refresh token 因进程被杀丢失）、Gemini CLI（#30524 MCP 指令送达）。**"令牌刷新应静默、连接应可恢复"是跨工具的共性缺口。**
- **会话恢复与长会话可靠性**：DeepSeek TUI（#7142 早期轮次不可达、#7745 工具卡片丢失）、Copilot CLI（#4805 锁文件导致会话不可恢复）、Pi（#12939 durable sleep 永不唤醒）、Claude Code（#82155 长会话卡顿）。共同痛点是**恢复路径的"静默丢失"**。
- **进程生命周期与凭据/锁冲突**：Pi（#12931、#12635 锁文件残留）、Copilot CLI（#4805）、OpenCode（#53433 工具调用无超时致永久挂起）——均指向"进程可能被强制终止"这一现实约束下的健壮性设计。
- **错误语义与可观测性**：Codex（#64238 安全阻断无解释、容量错误无诊断）、OpenCode（#63189 限流被归类为 UnknownProviderError、#69380 traceparent 被覆盖）、Pi（#12208 JSON 模式退出码不一致）。社区要求**"错误可区分、状态可信"**。
- **平台一致性**：Claude Code（Desktop/VS Code/TUI/Web 能力差异）、Copilot CLI（Linux 与 Windows 补齐）、Claude Code 的 riscv64 请求、Pi 的 Windows 路径收敛（#7547）。
- **企业/组织级能力**：Claude Code（lockedEffortLevel）、Copilot CLI（分平台沙箱 + 企业 MCP 注册表 #3772/#4999）、OpenCode（企业 IdP、LiteLLM/Portkey/Kong 网关）。**网关兼容 + 统一认证 + 策略下发**是集体方向。
- **成本与缓存调优**：Claude Code（#115705 Projects 上下文膨胀 8320 万 token）、Pi（#11127 idle 缓存预热窗口）、Gemini CLI（#30597 折叠与 prompt caching 一致性）。

## 4. 差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 技术路线特征 |
|---|---|---|---|
| **Claude Code** | 企业管控、IDE/桌面深度集成、MCP 生态 | 企业团队、VS Code 用户 | 托管设置+组织策略；跨端一致性是短板 |
| **OpenAI Codex** | Cloud 任务脚本化、TUI 编辑器化（Vim 模式） | 自动化/脚本用户、终端重度用户 | Cloud 与本地能力对齐；容量问题暴露为最大风险 |
| **Gemini CLI** | 子代理（subagent）体系、AST 感知代码理解 | 复杂多步任务、代码库分析 | 模型原生 shell 亲和、事件/沙箱架构探索（#19873） |
| **Copilot CLI** | 认证集成、分平台沙箱、语音/Computer Use | GitHub/企业用户、无头自动化 | 绑定 GitHub 生态与 Entra 认证；MCP OAuth 与沙箱为重心 |
| **OpenCode** | 多 Provider/网关接入、Rust 原生客户端 | 多模型网关用户、自托管/企业 | Provider 解耦激进（LiteLLM/Portkey/Kong）；Rust 重写预览 |
| **Pi** | 插件化（p4→pi 重命名）、本地推理（llama.cpp）、RPC 集成 | 扩展开发者、本地模型用户、外部宿主集成方 | 插件 + 凭据共享体系；RPC 模式作为被集成入口 |
| **Qwen Code** | Web Shell 一等交互面、1.0 事件驱动内核、性能/资源治理 | Web/GUI 用户、扩展开发者 | 事件驱动 loop kernel；Rust 原生加速；CI 门禁工程化 |
| **DeepSeek TUI** | TUI 会话恢复、模型目录同步、Provider 接入 | 终端用户、目录维护者 | 小步前进；数据量最少，成熟度信息有限 |
| **Kimi Code CLI** | —（今日无活动） | — | 材料不足，无法评估 |

**核心分野**：Codex/Gemini 代表"模型厂商自研 CLI 的能力纵深"路线；OpenCode/Pi 代表"模型无关的 Provider 聚合 + 插件化"路线；Copilot CLI 走"GitHub 生态绑定 + 企业认证"路线；Qwen Code 则在 Web Shell 与 CI 工程化上投入较重。

## 5. 社区热度与成熟度

- **讨论最热**：OpenCode（#45278 支付 53 评论/36👍，为所有工具中单条点赞最高）、Codex（容量错误十余条议题叠加，41 条评论级）、Qwen Code（#14724 558 条评论，但属 CI 噪音）。
- **真实用户互动密度高**：Claude Code（#91945 34👍、#82155 25👍）、Copilot CLI（#2165 24👍）、Pi（#7547 102 条评论的开放式讨论）显示其社区以真实使用反馈为主。
- **快速迭代阶段**：Qwen Code（每日稳定+preview+nightly+SDK 多线发布、1.0 内核分片合入）、OpenCode（v2.5.0 + Rust 客户端一日 4 个 preview）、Codex（稳定版 + 6 个 alpha）、Copilot CLI（一日 5 个版本）——均处于高频迭代期。
- **相对稳定的社区形态**：Claude Code 和 DeepSeek TUI 的 PR 数量少（分别为 2、2），前者或反映 PR 门槛/内外部开发模式，后者反映小规模社区；需注意 Kimi Code CLI 今日无任何活动，无法判断活跃度。
- **成熟度警示**：Qwen Code 的 CI 失败跟踪淹没真实议题（#14724 长期 OPEN、多条"no test identified"），是工程化成熟度与社区信号质量冲突的典型案例；Pi、Codex 的今日 bug 多为当日提出当日关闭，反映响应速度快但可能存在回归。

## 6. 值得关注的趋势信号

1. **"容量/配额错误"成为商业化最大风险点**：Codex 十余条议题显示付费用户在配额充足时仍遭遇 300 秒级重试、成功率低至约 20%，且横跨多平台、多为账号级。这说明**服务端定向重试与账号容量核算的透明化**是厂商必须解决的产品信任问题——对选择工具的团队，应关注供应商是否提供服务级可观测性。

2. **凭据与进程生命周期的健壮性是被低估的系统性风险**：Pi（RPC 进程被杀丢 refresh token）、Copilot CLI（锁文件残留致会话不可恢复）、OpenCode（工具调用无超时永久挂起）三条独立线索共同说明：**长驻/短驻进程混合的场景下，凭据、锁、超时的设计需作为一等公民**。开发者在做集成（尤其 RPC/无头模式）时应优先评估这些边界。

3. **错误语义要可编程、可区分**：OpenCode 要求区分限流与未知错误、Codex 要求解释安全阻断、Pi 要求 JSON 模式退出码一致——**自动化与 CI 集成方依赖稳定且可分类的错误契约**。选型时建议检查各工具的错误类型体系与退出码规范。

4. **Provider 解耦 + 企业统一认证是工具层新的竞争轴**：OpenCode 一日内并入 LiteLLM、Portkey、Kong 与企业 IdP，Pi 在 Vertex 上提供 Claude 模型、Copilot CLI 强化 Entra——**模型层与工具层解绑**让团队可以"选工具不锁模型"。但 OpenCode（#33704）同时暴露"供给增多、管理体验滞后"的矛盾，GUI 化配置或成下一需求。

5. **安全治理进入社区自发阶段**：Claude Code Issue 区出现伪装成修复方案的 PowerShell 恶意评论，社区当日提交防护工作流（#115627）；同时 Gemini CLI（路径穿越 #30705、命令注入 #30702）、OpenCode（`*.env` 读取策略未生效 #67938）显示**默认安全边界仍是薄弱环节**。对把敏感仓库交给 agent 的团队，需优先核实读取策略是否如文档所述强制执行。

6. **RPC/无头集成成为新的使用形态**：Pi（被 T3 Code、Paseo 驱动）、Copilot CLI（Windows 计划任务崩溃）、Codex（`codex exec --cloud` 脚本化）表明 CLI 正从交互终端转向**可被外部程序编排的服务**，相应地对超时、reload、错误契约提出更高要求。

7. **平台一致性是尚未解决的"长尾税"**：Windows（Codex 回归集中、Copilot 沙箱崩溃、Pi 路径收敛）、Wayland（Gemini #21983）、CJK 输入法（OpenCode #60469）等问题反复出现，说明**跨平台一致性投入不足**会持续消耗用户信任，选型时应优先验证目标平台的实际可用性。

---

*说明：本报告所有数据与结论均严格来自所提供各工具日报；Kimi Code CLI 今日无活动、DeepSeek TUI 与 Copilot CLI 的 PR/Issue 条目数受材料限制，相关对比已作标注，未作外推。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告（数据截止 2026-12-09）

> 说明：本期 PR 列表的评论数均为 `undefined`、👍 均为 0，无法据此排出“评论最高”的 PR。以下“热门”依据 Issue 中的讨论热度与 PR 的修复影响面综合判断，并如实标注状态（所列 PR 均为 OPEN，无 merged/draft 记录）。

---

## 1. 热门 Skills 排行

由于 PR 侧无可用评论数据，此处以“围绕该 Skill 的社区讨论与影响面”排序，前 5 位为核心项。

1. **skill-creator**（元工具，修复类 PR 集中）
   - 功能：创建/校验/打包 Skill 的官方工具链。
   - 热点：触发率评测失真、YAML frontmatter 解析错误、脚本无法直接执行。相关 Issue #556（0% 触发率）、#1352（并行 worker 交叉匹配导致假阴性）。
   - 状态：OPEN（PR #1298、#1681、#1997）
   - 链接：https://github.com/anthropics/skills/pull/1298

2. **mcp-builder**
   - 功能：构建 MCP Server 的 Skill。
   - 热点：适配 `mcp>=2.0.0` 的 `streamable_http_client` 重命名与自定义 header 配置方式。
   - 状态：OPEN（PR #1742）
   - 链接：https://github.com/anthropics/skills/pull/1742

3. **webapp-testing**
   - 功能：端到端测试 Web 应用。
   - 热点：`with_server.py` 使用 `shell=True` 的安全风险（PR #1980）；`element_discovery.py` 对 textarea/select 识别错误（PR #1976）。
   - 状态：OPEN
   - 链接：https://github.com/anthropics/skills/pull/1980

4. **docx**
   - 功能：Word 文档处理。
   - 热点：LibreOffice 超时误报成功（PR #1792）、合并 run 时丢失命名空间导致非法 XML（Issue #2018）、孤儿注释检测（PR #1734）。
   - 状态：OPEN
   - 链接：https://github.com/anthropics/skills/pull/1792

5. **xlsx**
   - 功能：Excel 重算与外部链接分析。
   - 热点：Windows 下 `socket.AF_UNIX` 崩溃（Issue #1120）、工作表级定义名解析遗漏（PR #2019）。
   - 状态：OPEN
   - 链接：https://github.com/anthropics/skills/pull/2019

6. **pdf**
   - 功能：PDF 处理。热点：SKILL.md 中 8 处大小写引用错误。状态：OPEN（PR #538）
   - 链接：https://github.com/anthropics/skills/pull/538

7. **algorithmic-art / pptx**
   - 功能：生成艺术与演示文稿。热点：`wrapAround()` 越界逻辑错误（PR #1977）、`thumbnail.py` 参数校验（PR #1975）。状态：OPEN
   - 链接：https://github.com/anthropics/skills/pull/1977

---

## 2. 社区需求趋势

- **平台化协作**：组织内 Skills 共享库、免手动上传（Issue #228，17 评论 / 👍8）。
  https://github.com/anthropics/skills/issues/228
- **信任与安全**：社区 Skill 冒用 `anthropic/` 命名空间，构成信任边界滥用（Issue #492，46 评论，讨论最热）。
  https://github.com/anthropics/skills/issues/492
- **评测与质量保障**：Skill 触发率评测不可靠（Issue #556、#1352）；提出“推理质量门”流水线（Issue #1385）。
  https://github.com/anthropics/skills/issues/1385
- **上下文成本治理**：`claude-api` 单次注入约 156k tokens（Issue #1487）；描述未说明“何时使用”（Issue #2064）；skill-creator 文档化臃肿（Issue #202）。
  https://github.com/anthropics/skills/issues/1487
- **Agent 状态与治理**：紧凑记忆符号化（Issue #1329）、Agent 治理安全模式（Issue #412）。
  https://github.com/anthropics/skills/issues/1329
- **贡献扩展方向**：Web3 智能合约审计（PR #1771）、HPC/Slurm 运维（PR #1615）、文档排版质检（PR #514）、Markdown 转视频（PR #1703）。

---

## 3. 高潜力待合并 Skills

均为 OPEN 状态，按落地可行性排列：

- **mcp-builder 兼容修复**（PR #1742）：针对明确的版本变更，改动面小，收益直接。
  https://github.com/anthropics/skills/pull/1742
- **webapp-testing 安全修复**（PR #1980）：移除 `shell=True`，安全类问题优先级高。
  https://github.com/anthropics/skills/pull/1980
- **xlsx 定义名解析**（PR #2019）：附带 Issue #2013，可复现的假阴性场景。
  https://github.com/anthropics/skills/pull/2019
- **docx 超时校验**（PR #1792）、**algorithmic-art 越界**（PR #1977）、**pptx 参数校验**（PR #1975）：三者均为小范围确定性修复，作者为 gerardrecinto / TINGyu123644。
  https://github.com/anthropics/skills/pull/1792
- **skill-creator 系列**（PR #1298、#1681、#1997）：回应多项高讨论 Issue，但覆盖面广，评审周期或较长。
  https://github.com/anthropics/skills/pull/1681
- **新 Skill 提案**：pyxel（PR #525，2026-03 创建、长期维护）、document-typography（PR #514）。
  https://github.com/anthropics/skills/pull/525

---

## 4. Skills 生态洞察

**社区当下最集中的诉求是“把 Skill 从能用做到可信、可控”：一方面要求修复工具链与评测系统的可靠性缺陷，另一方面要求解决命名空间冒用、上下文膨胀、组织内共享这类平台级治理问题；新增 Skill 提案的热度反而低于修复与治理类讨论。**

---

# Claude Code 社区动态日报（2026-12-09）

## 1. 今日速览

今天发布的 v2.1.340 版本加入了管理员强制设置 `lockedEffortLevel` 的权限，以及面向 Vertex AI 企业组织的 Google 登录支持；企业管控能力成为本次更新的主线。社区方面，Windows 平台上 Cowork VM 导致内核资源泄漏，以及 macOS 上反复出现“等待 API 响应”的超时卡顿，是两类高关注度的问题；此外，有人提交了用于隐藏恶意评论的工作流 PR，以应对 12 月 7 日起在 Issue 区传播 PowerShell 恶意脚本的垃圾评论攻击。

## 2. 版本发布

**v2.1.340**
- 在托管设置中新增 `lockedEffortLevel`，管理员可为整个组织锁定 effort 级别。
- `/login` 新增 Google 登录，供在 Anthropic Enterprise Admin Console 中管理、使用 Vertex AI 的组织使用，替代其自有 gcloud 凭证。
- 链接：anthropics/claude-code Release v2.1.340

## 3. 社区热点 Issues

1. **#91945 [CLOSED] VS Code 会话列表只能“归档”**（12 评论 / 👍34）——会话侧边栏的关闭 X 图标被 Archive 取代，用户无法真正移除会话。这是本批 Issues 中点赞最高的一条，反映出会话管理体验的退步。
   anthropics/claude-code Issue #91945

2. **#91265 [OPEN] Cowork VM 在 Windows 上导致内核池泄漏**（11 评论）——涉及 Token/File/SeAt 句柄泄漏，进而造成全系统 UI 卡顿，属于严重的性能与稳定性问题，且附带复现步骤。
   anthropics/claude-code Issue #91265

3. **#82155 [OPEN] macOS 上长时间会话反复卡在“Waiting for API response”**（7 评论 / 👍25）——在到 api.anthropic.com 的 RTT 仅为 33ms 的网络下，重试退避仍达到 2 分钟以上；长时间运行的可靠性受到质疑。
   anthropics/claude-code Issue #82155

4. **#115705 [OPEN] Projects 上下文与用量过度累积**（3 评论）——多阶段项目中累计约 8320 万 token，直接关系到成本与上下文管理，属于新近的高价值反馈。
   anthropics/claude-code Issue #115705

5. **#111350 [OPEN] 请求支持 riscv64**（5 评论 / 👍4）——要求提供原生二进制或 Node.js 回退，涉及打包与平台覆盖。
   anthropics/claude-code Issue #111350

6. **#110673 [OPEN] 桌面版 Code 标签页支持 Code Mode**（4 评论 / 👍11）——实验性的 `CLAUDE_CODE_EXPERIMENTAL...` Code Mode 尚未进入 Desktop，社区呼声较高。
   anthropics/claude-code Issue #110673

7. **#111341 [OPEN] MCP：对启动时不可用的服务器进行重试或懒连接**（2 评论）——目前启动重试失败后整个会话都不会再尝试连接，只能手动执行 `/mcp` 重连。
   anthropics/claude-code Issue #111341

8. **#115764 [CLOSED] 远程 MCP 在 VPN 或网络中断后保持断连**（2 评论）——Desktop 从不重启 stdio 服务器，Code 不重试失败的 http 服务器，是网络容错方面的缺口。
   anthropics/claude-code Issue #115764

9. **#115720 [OPEN] 陈旧记忆导致把“有意排除”误报为缺陷**（2 评论）——memory 机制会误导模型判断，涉及模型可靠性与记忆管理。
   anthropics/claude-code Issue #115720

10. **#110584 [OPEN] TUI 中 @ 自动补全应包含未跟踪文件**（3 评论）——已是“仍然是 bug”的状态，影响日常文件引用效率。
    anthropics/claude-code Issue #110584

> 其他值得留意的同类问题：桌面版会话头部不再显示工作目录名（#102349，回归）；命令面板链接无法用集成浏览器打开（#109543，已关闭）。

## 4. 重要 PR 进展

本批仅 2 条 PR，故全部列出：

1. **#115627 [OPEN] 新增隐藏恶意评论的 Action 工作流**——自 2026-12-07 起，新账号在 bug 报告下回复伪装成修复方案的 PowerShell 命令，该命令会下载并执行隐藏脚本；此工作流用于自动隐藏含此类下载执行命令的评论。这属于社区安全治理事项，建议维护者尽快跟进。
   anthropics/claude-code PR #115627

2. **#95698 [OPEN] 修复插件 hook 脚本执行方式**（作者：claude[bot]）——将 ralph-wiggum 与 output-style 内置插件的 hook 由裸路径改为经 bash 并以带引号路径执行，关联 #95673 与 #78490 的一半。
   anthropics/claude-code PR #95698

## 5. 功能需求趋势

- **IDE 与桌面端集成**：VS Code 会话管理（#91945）、桌面版 Code Mode（#110673）、链接用集成浏览器打开（#109543）、并行会话计划视图（#102526）、侧边栏信息可读性（#104843）。
- **MCP 健壮性**：启动失败的服务器重试或懒连接（#111341）、网络中断后重连（#115764）、向模型暴露 outputSchema（#90150，已被标为 stale 后关闭）。
- **性能、成本与上下文**：内存与内核资源泄漏（#91265）、Projects 上下文膨胀（#115705）、长时间会话的超时卡顿（#82155）。
- **平台覆盖**：riscv64 支持（#111350）、Windows 平台多条问题集中出现。
- **可扩展性与插件 API**：支持流式读取运行中工具的输出（#103200）、云端会话缺少 surface 导致插件面板无法渲染（#106320）。

## 6. 开发者关注点

- **稳定性优先于新功能**：API 响应卡顿、内存泄漏、MCP 断连三大问题均直接影响长时间会话的可用性，痛点集中在“重试与恢复机制”。
- **成本可控性**：Projects 模式下 token 累计量巨大，开发者希望有更明确的上下文与用量治理手段。
- **企业管控**：新版 `lockedEffortLevel` 与 Enterprise 下的 Google/Vertex 登录，表明组织级策略配置正在成为重点方向。
- **安全治理**：Issue 区出现针对 bug 报告的恶意 PowerShell 钓鱼评论，社区已自发提交防护工作流，需官方关注。
- **一致性缺口**：同类能力在 Desktop、VS Code、TUI、Web 之间存在差异（如 Code Mode、surface、MCP 重连），跨端一致性是高频诉求。

*说明：以上内容均来自所提供的 GitHub 数据，未加入外部信息；PR 仅 2 条，未足 10 条。*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报（2026-12-09）

## 1. 今日速览
今天 Codex 发布了稳定版 **rust-v0.175.0**，新增 `codex exec --cloud` 脚本化云任务、覆盖全部工作树的 `/diff` 视图，以及 TUI 对话上限配置项；同时批量推送了 rust-v0.176.0-alpha.41~45 与 rust-v0.177.0-alpha.1 等预发布版本。社区侧最突出的信号是 **“Selected model is at capacity”** 容量错误集中爆发，涉及 Windows、macOS 桌面端与 CLI，多个付费账号报告 300 秒级重试等待。PR 侧则由 copyberry[bot] 主导，围绕 Cloud 线程复用、插件目录与 TUI Vim 模式集中推进。

## 2. 版本发布
- **rust-v0.175.0（稳定版）**：支持用 `codex exec --cloud` 从脚本运行 Cloud 任务、恢复已有 Cloud 线程并以 JSON 流式输出结果（#65586）；`/diff` 现在展示整个工作树的 staged、unstaged 与 untracked 变更，即使从子目录调用也可用（#65094、#65211）；新增 `tui.max_conversatio…`（原文截断）配置项。
- **预发布版**：rust-v0.177.0-alpha.1、rust-v0.176.0-alpha.41 ~ alpha.45、rust-v0.175.0-alpha.28.1，发布说明均无详细变更日志。
- 链接: openai/codex Releases

## 3. 社区热点 Issues（按关注度挑选 10 条）

1. **#25828 [OPEN] 手机验证码无法发送** — 41 条评论、11 👍，是今日讨论量最高的议题。印尼用户无法完成 `auth.openai.com/add-phone` 验证，登录链路被阻断，属账号准入级问题。链接: openai/codex Issue #25828

2. **#64598 [OPEN] HTTP 200 后流失效 + 容量报错** — 35 条评论。Windows 桌面端请求返回 200 后流被关闭，提示模型容量不足并等待约 300 秒，作者统计六天成功率约 46%。链接: openai/codex Issue #64598

3. **#64238 [OPEN] 安全审查阻断缺少解释** — 21 条评论。任务反复因 “Extra care for cybersecurity” 中止，但不告知触发该检查的具体操作，影响可调试性。链接: openai/codex Issue #64238

4. **#64618 [OPEN] Windows 桌面端 329–359 秒重试延迟** — 18 条评论。Plus 配额充足仍反复出现容量错误，作者用原生 HTTP/SSE 复现。链接: openai/codex Issue #64618

5. **#64986 [OPEN] 账号级容量错误、配额仅用 5%** — 17 条评论。Windows 桌面端 303–372 秒定向重试，指向账号维度而非全局容量。链接: openai/codex Issue #64986

6. **#65794 [OPEN] 跨模型/跨套餐持续容量错误** — 13 条评论、4 👍。Plus 剩余 99% 配额仍进入 300–360 秒重试循环。链接: openai/codex Issue #65794

7. **#17332 [CLOSED] TUI 粘贴文本折叠开关** — 11 条评论、14 👍，本轮点赞最高。请求为 TUI 增加原始文本/占位符切换设置，已关闭说明需求被处理。链接: openai/codex Issue #17332

8. **#65771 [OPEN] Pro 账号一周不可用** — 8 条评论。gpt-6.2-sol / gpt-6.2-astra / gpt-6-luna 均报容量不足，302–371 秒等待且每次仅推进一步，成功率约 20%。链接: openai/codex Issue #65771

9. **#66349 [OPEN] macOS 原生端与 CLI 复现容量错误** — 7 条评论，12-08 新建、今日更新。CLI 0.174.0 + GPT-6.2 Sol 中等推理可复现，说明问题非单一平台。链接: openai/codex Issue #66349

10. **#64084 [OPEN] Windows 更新后审批选择器消失** — 13 条评论。ChatGPT Work 会话中审批选择器缺失，属沙箱/审批链路的回归。链接: openai/codex Issue #64084

其他值得留意：#64434（$100 Pro 套餐持续容量失败）、#64632（CLI v0.172.0 重连延迟）、#60111（Windows 沙箱拒绝 VeraCrypt NTFS 盘）、#63952（Gmail 连接器时间戳缺失）。

## 4. 重要 PR 进展（均为 copyberry[bot] 提交，状态 CLOSED）

1. **#66599 切换 TUI 视图时复用活跃 Cloud 线程** — 仍有活跃 attachment 与缓存视图时不再走服务端 resume。链接: openai/codex PR #66599
2. **#66589 Cloud `/plugins` 展示已安装 ChatGPT 插件** — 现有 `/plugins` 仅按工作目录列出目录，Cloud 用户无法看到账号级插件。链接: openai/codex PR #66589
3. **#66567 Cloud 支持提及已安装插件** — 终端补全此前只检索本地目录，Cloud 用户无法发现账号插件。链接: openai/codex PR #66567
4. **#66558 为 Cloud 选择器新增账号级插件目录** — 独立于本地安装状态暴露 `AccountPluginCatalog`。链接: openai/codex PR #66558
5. **#66559 保留 TUI 提交与召回中的插件提及** — 召回编辑时保留插件身份与参数，避免退化为纯文本。链接: openai/codex PR #66559
6. **#66606 托管回合交接时保留 agent 消息** — 修复挂起根回合时丢失初始提示/已接受消息及重试导致的消息重复。链接: openai/codex PR #66606
7. **#66604 项目指令加载超时从 10 秒提升至 5 分钟** — 慢速指令发现会拖垮线程启动或回合。链接: openai/codex PR #66604
8. **#66576 恢复 worker 时保留沙箱元数据保护** — 权限配置丢弃 workspace 后其符号链接元数据仍需防护。链接: openai/codex PR #66576
9. **#66588 / #66562 TUI Vim 模式增强** — 新增 `P`/`X`/`S` 普通模式绑定，并支持数字前缀（`3w`、`2dd`、`2d3w`）。链接: openai/codex PR #66588 | openai/codex PR #66562
10. **#66580 Code Mode 延迟加载当前时间工具** — 通过 `features.defer_current_time_tool` 从初始工具列表移除时钟函数，降低工具清单体积。链接: openai/codex PR #66580

另有 #66586、#66565、#66555 延续“保留活跃 TUI 线程视图”的主题（Command Center 切换、侧边会话、会话切换），可视为一组连贯的 TUI 状态保活改造。

## 5. 功能需求趋势
- **Cloud 与本地的一致性**：插件目录、插件提及、Cloud 线程复用相关 PR 密集，社区与管理层都在推动 Cloud 侧拥有与本地同等的能力。
- **TUI 可配置性与编辑器化**：从 #17332（粘贴折叠开关）到 Vim 数字前缀、`P/X/S` 绑定，TUI 正朝成熟的编辑器体验演进。
- **Hooks 与安装器信任机制**：#21615 请求为本地 IDE/wrapper 安装器提供受支持的 hook 信任申请方式（9 条评论），反映第三方集成诉求。
- **自动化与会话可靠性**：#41995 指出调度心跳的 NOTIFY 结果在分页/重载后从线程消失，指向自动化结果的可持久化需求。
- **连接器与工具调用精度**：#63952 的 Gmail 连接器时间戳缺失，属工具层数据完整性问题。

## 6. 开发者关注点
- **容量错误是当前第一痛点**：#64598、#64618、#64986、#65794、#65771、#66349、#65202、#65582、#64434、#64632 十条以上议题指向同一现象——付费账号（Plus/Pro，含 $100 Pro）在配额充足时仍报 “Selected model is at capacity”，伴随 300 秒级服务端定向重试，成功率可低至约 20%，且横跨 Windows 桌面端、macOS 原生端与 CLI，多个报告为账号特定而非全局。
- **可观测性不足**：安全审查阻断（#64238）与容量错误均缺少可定位的诊断信息，开发者无法自行判断是账号、模型还是网络问题。
- **Windows 平台回归集中**：审批选择器消失（#64084）、沙箱拒绝 VeraCrypt 挂载盘（#60111）、容量与重连问题，Windows 用户在本期议题中占比显著。
- **登录准入链路脆弱**：验证码无法下发（#25828）虽单一，但完全阻断新用户使用，热度居高不下。

---
*说明：以上内容严格基于提供的 GitHub 数据整理，未补充外部信息；PR 评论数为 undefined，故未作量化引用。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报 · 2026-12-09

## 今日速览

今日发布三个版本（v0.73.0 正式版、v0.74.0-preview.0 预览版及一个 nightly），核心变化集中在 Docker 沙箱与运行时镜像重构、Web 搜索超时限制。社区侧最突出的信号是子代理（subagent）体系的可靠性问题：hang、虚假成功上报、配置失效等 P1/P2 缺陷集中更新，同时多项 PR 聚焦 LaTeX 渲染吞掉 `$` 变量、checkpoint 路径穿越等安全与正确性修复。

---

## 版本发布

- **v0.73.0**（正式版）：包含 v0.71.0 changelog、版本号推进及 IDE CLI 通信相关修复（`fix(core): quote IDE CLI comm...`，更新说明被截断）。
- **v0.74.0-preview.0**（预览版）：
  - `fix(core)`：为 Web 搜索增加时间上限，并在中止（abort）后停止重试（#30415）。
  - `refactor(docker)`：改为在干净的多阶段 Node 22 运行时上打包 CLI（#30415465 系列，说明截断）。
- **v0.73.0-nightly.20261209.g47337ee16**：
  - `chore(docker)`：从默认沙箱镜像中移除全局 npm/npx，并补充 opt-in 说明（#30672）。
- 完整对比链接：https://github.com/google-gemini/gemini-cli/compare/v0.73.0-nightly.20261208.g1de1add13...v0.73.0-nig

---

## 社区热点 Issues

1. **#22323 [OPEN][P1] 子代理 MAX_TURNS 中断被上报为 GOAL 成功**（14 评论，👍2）
   `codebase_investigator` 在未做任何分析就触达回合上限时，仍返回 `status: "success"` / `Termination Reason: "GOAL"`，掩盖了中断。这会误导模型后续推理，是当前评论最多的 Issue。
   https://github.com/google-gemini/gemini-cli/issues/22323

2. **#21409 [OPEN][P1] Generalist agent 永久挂起**（8 评论，👍8）
   一旦委派给通用 agent 便无限挂起，简单如创建文件夹也卡死，用户等待长达一小时。👍 数最高，说明影响面广。
   https://github.com/google-gemini/gemini-cli/issues/21409

3. **#21983 [OPEN][P1] 浏览器子代理在 Wayland 下失败**（4 评论）
   Linux Wayland 用户无法使用 browser subagent，属平台兼容性硬缺陷。
   https://github.com/google-gemini/gemini-cli/issues/21983

4. **#19873 [OPEN][P2] 利用模型的 bash 亲和性：零依赖 OS 沙箱 + 执行后意图路由**（9 评论）
   提议围绕 Gemini 3 原生擅用 POSIX 工具（grep/cat/sed/awk）的特性重构执行模型，是架构层面的重要讨论。
   https://github.com/google-gemini/gemini-cli/issues/19873

5. **#21968 [OPEN][P2] Gemini 不愿主动使用 skills 和子代理**（7 评论）
   用户反馈仅在显式指令下才会调用自定义 skill/子代理，相关任务也不会自动触发。与 #22323、#21409 共同指向子代理调度策略问题。
   https://github.com/google-gemini/gemini-cli/issues/21968

6. **#22745 [OPEN][P2] 评估 AST 感知的文件读取、搜索与映射**（7 评论）
   EPIC 追踪用 AST 精确读取方法边界，以减少工具调用回合数，影响未来代码理解效率。
   https://github.com/google-gemini/gemini-cli/issues/22745

7. **#22672 [OPEN][P2] Agent 应阻止/劝阻破坏性操作**（4 评论）
   模型在复杂 git 操作中会使用 `git reset`、`--force` 等危险命令，需要安全护栏。
   https://github.com/google-gemini/gemini-cli/issues/22672

8. **#24246 [OPEN][P2] 工具数超过 128 个时触发 400 错误**（3 评论）
   工具规模与上层 API 限制冲突，需要更智能的工具筛选机制。
   https://github.com/google-gemini/gemini-cli/issues/24246

9. **#30648 [OPEN][need-triage] LaTeX 渲染从模型输出中吞掉 shell 环境变量 `$`**（3 评论）
   新近问题（12-05 创建）：`stripMathDelimiters` 会删除 `$GEMINI_API_KEY`、`$$` PID 引用、PowerShell `$env:X` 中的 `$`，导致 TUI 中显示的安装命令出错。今日已有对应 PR #30696。
   https://github.com/google-gemini/gemini-cli/issues/30648

10. **#22267 [OPEN][P2] Browser Agent 忽略 settings.json 中的 maxTurns 等覆盖项**（5 评论）
    配置系统与 AgentRegistry 脱节，削弱了用户对子代理行为的控制力。
    https://github.com/google-gemini/gemini-cli/issues/22267

---

## 重要 PR 进展

1. **#30696 [OPEN] fix(cli): 在 LaTeX 渲染中保留 shell 环境变量与 Windows 路径**
   修复 `$GEMINI_API_KEY`/`$GOOGLE_CLOUD_PROJECT` 丢失 `$`、bash `$$` 之间文本被删除、PowerShell `$env:` 被破坏的问题，直接对应 Issue #30648。
   https://github.com/google-gemini/gemini-cli/pull/30696

2. **#30705 [OPEN][P1][security] fix(core): 将 legacy checkpoint 回退路径限制在 checkpoint 目录内**
   旧路径由原始 tag 拼接，`x/../../name` 之类可让 `/chat resume`、`/chat delete` 读写或删除目录外的 `.json` 文件，属路径穿越安全隐患。
   https://github.com/google-gemini/gemini-cli/pull/30705

3. **#30524 [OPEN] fix(core): 将 MCP server 指令保留在 Tier 1 系统指令中**
   避免 MCP `initialize.instructions` 被拼接到 Tier 2 `projectMemory`，确保交互模式下能送达模型。
   https://github.com/google-gemini/gemini-cli/pull/30524

4. **#30702 [OPEN] fix(skills/ci): ci.mjs 改用 execFileSync 参数数组，替代 shell 插值**
   `BRANCH` 来自 `process.argv[2]` 并被插入 `gh`/`git` shell 字符串，存在命令注入风险。
   https://github.com/google-gemini/gemini-cli/pull/30702

5. **#30698 [OPEN] fix(telemetry): 用 logPrompts 控制 `gen_ai.system_instructions` 导出**
   当 `telemetry.logPrompts` 关闭时，不再向 OTLP traces/logs 导出系统指令，保护隐私。
   https://github.com/google-gemini/gemini-cli/pull/30698

6. **#30699 [OPEN] fix(core): 传播非 ENOENT 的会话删除错误**
   此前删除失败被吞掉并谎报"删除完成"，修复后用户能感知真实失败。
   https://github.com/google-gemini/gemini-cli/pull/30699

7. **#30700 [OPEN][P2] fix(tools): 让 read_background_output 遵守 abortSignal**
   修复 `delay_ms` 等待和文件 I/O 期间忽略中止信号的问题，改善取消响应速度。
   https://github.com/google-gemini/gemini-cli/pull/30700

8. **#30597 [OPEN] fix(core): 旧工具响应折叠改为幂等并按批触发**
   将内存压力触发的 `collapseOlderFunctionResponses` 置于可回收字节阈值之后，以在长会话中保留隐式 prompt caching。
   https://github.com/google-gemini/gemini-cli/pull/30597

9. **#30590 [OPEN][P3] feat(core,cli): 新增逐工具调用超时 `tools.callTimeout`**
   默认 `0`（禁用），超时触发 AbortSignal 并返回可恢复错误，为子代理 hang 问题提供缓解手段（关联 #21409 等）。
   https://github.com/google-gemini/gemini-cli/pull/30590

10. **#30535 [OPEN][P2][help wanted] feat(cli): 非交互模式支持 `/skill-name` 并刷新已链接 skills**
    补齐 #21165 剩余缺口：在 `handleSlashCommand` 中注册 `SkillCommandLoader` 并处理 `activate_skill` 结果。
    https://github.com/google-gemini/gemini-cli/pull/30535

> 另注：**#30459**（扩展 simple-git 不安全配置标志的回归测试）与 **#30456**（限制 MCP 服务账号模拟令牌接收方、要求 scopes）今日均已 CLOSED。

---

## 功能需求趋势

- **子代理（Subagent）体系成熟度**：数量最多的议题集中在子代理 —— 挂起（#21409）、中断误报成功（#22323）、不主动使用 skills/子代理（#21968）、忽略配置（#22267）、符号链接不被识别（#20079）、评估体系缺失（#22601）、Sprint 规划（#20195）、示例 agent 策展（#18283）。
- **AST 感知的代码理解**：EPIC #22745 与 #22746 探索用 AST 精确读取/搜索/映射代码库，以减少工具调用回合，代表性能优化路线。
- **安全与破坏性操作护栏**：对 `git reset`/`--force` 的约束（#22672）、浏览器会话锁恢复（#22232），以及今日 PR 中的路径穿越、命令注入、SA 模拟令牌限制等。
- **模型原生 shell 工作流**：#19873 提出围绕模型 bash 亲和性设计沙箱与意图路由；同时 #23571 反映模型在随机位置生成临时脚本带来的清理负担。
- **平台与终端兼容性**：Wayland（#21983）、WSL2 图片粘贴（PR #30516）、Windows 路径与 LaTeX 渲染（#30648 / #30696）。

---

## 开发者关注点

- **可靠性是首要痛点**：子代理"卡死"和"假成功"直接破坏自动化信任；#21409 的 8 个 👍 与 #22323 的 14 条评论显示社区迫切需要可观测的终止原因与真正的超时机制。
- **配置应被尊重**：多个 Issue 指出 settings.json 覆盖项被忽略（#22267）、符号链接 agent 不被识别（#20079），反映配置加载路径分散、行为不一致。
- **新近渲染回归**：#30648 中 LaTeX→Unicode 处理吞掉 `$` 符号破坏 TUI 中的 setup 指令，当日即出现修复 PR，社区响应迅速。
- **隐私与安全默认值**：telemetry 在关闭 `logPrompts` 时仍可能导出系统指令（#30698）、checkpoint 路径穿越（#30705）等，说明安全边界需持续收紧。
- **长会话性能**：工具响应折叠与 prompt caching 的交互（#30597）显示开发者开始关注多轮长会话的隐式缓存一致性。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报（2026-12-09）

## 1. 今日速览
今日发布 5 个版本（v1.0.123 至 v1.0.124-3），核心集中在**语音听写**、**分平台沙箱文件系统规则**与 **MCP OAuth 配置能力**。社区侧，MCP OAuth 令牌过期导致工具丢失、Entra 登录窗无法粘贴、会话锁文件导致会话无法恢复等问题持续发酵；同时沙箱在 Windows 无交互场景下的崩溃问题新增反馈。

---

## 2. 版本发布

**v1.0.124 系列（4 个补丁版本）**
- **新增**：回答 Copilot 追问时可用语音听写；通过 `voice.language` 指定听写语言，替代自动检测。
- **新增/改进**：用 `/sandbox` 查看和编辑分平台（Windows / Linux / macOS / 全部）的文件系统规则；通过 `sandbox.userPolicy.filesystem.platforms` 独立配置各平台规则。
- **MCP**：可为远程 MCP 服务器设置 `oauthScopes`，而无需指定 `oauthClientId`。
- **Computer Use**：现已支持 Linux。
- **修复**：已批准的项目扩展“无变更恢复”时不再重复请求批准；修复 `/share` 导出与搜索进度标签可能错误引用文件夹名的问题。

**v1.0.123（2026-12-08）**
- 当技能信息因超出 prompt 预算被截断或省略时给出警告，并指向 `SKILL_CHAR_BUDGET` 调整上限。
- 可在 `/settings` 中选择启用编程式工具调用（默认关闭，重启后生效）。

> 说明：语音听写与 `voice.language` 的引入、Linux 上的 Computer Use 是本期最值得试用的事项。

---

## 3. 社区热点 Issues（按关注度择选 10 条）

1. **[#5611](https://github.com/github/copilot-cli/issues/5611)（OPEN，11 条评论）** macOS 上 `/login` 选择 Microsoft Entra 后，登录窗无法键盘输入或粘贴。评论最多，影响企业用户登录主路径。
2. **[#1733](https://github.com/github/copilot-cli/issues/1733)（CLOSED，10 评论，👍10）** PowerShell/CMD 中粘贴失效、右键粘贴插入乱码。获赞最高的输入问题之一，已关闭。
3. **[#2165](https://github.com/github/copilot-cli/issues/2165)（OPEN，9 评论，👍24）** Ubuntu 密钥链支持损坏，且官方排障文档有误。点赞数最高，Linux 认证体验的长期痛点。
4. **[#4805](https://github.com/github/copilot-cli/issues/4805)（OPEN，8 评论）** 崩溃宿主遗留的 `inuse.<pid>.lock` 永不回收，导致已保存会话无法重新打开（数据本身未损坏）。影响会话可靠性。
5. **[#4203](https://github.com/github/copilot-cli/issues/4203)（CLOSED，6 评论，👍6）** 远程 MCP（OAuth）访问令牌过期时强制交互式重登，而非用 refresh_token 静默刷新，导致工具被丢弃。与今日版本新增的 `oauthScopes` 相关。
6. **[#5452](https://github.com/github/copilot-cli/issues/5452)（OPEN，3 评论）** `azure-devops` MCP 的 OAuth 强制弹出原生 broker 窗口且完全阻断复制粘贴，无浏览器回退。与 #5611 同属“登录窗阻塞粘贴”类问题。
7. **[#5636](https://github.com/github/copilot-cli/issues/5636)（OPEN，2 评论）** 短时效访问令牌（30 分钟）到期时连接被关闭，令牌刷新完成前订阅恢复已放弃，会话反复丢失工具。
8. **[#5664](https://github.com/github/copilot-cli/issues/5664)（OPEN，2 评论）** Opus 5.5 的 `narration` 块被当作 reasoning 显示，1.0.118 起 `task_complete` 摘要不再复述，导致“最终答案不可见”。
9. **[#5699](https://github.com/github/copilot-cli/issues/5699)（OPEN，2 评论，👍4）** 请求以可选方式恢复 1.0.120 移除的经典 transcript，因简洁时间线无法展示完整推理与全部工具调用。与 #5664 呼应，指向渲染模型问题。
10. **[#5707](https://github.com/github/copilot-cli/issues/5707)（OPEN，1 评论，新）** Windows 计划任务无登录用户运行时，`--sandbox` 下所有 shell 命令以 `0xC0000142` 退出。影响无头自动化场景。

其他值得留意：**[#5712](https://github.com/github/copilot-cli/issues/5712)**（可信 VS Code 工作区跳过信任提示，`.mcp.json` 服务器永不加载）、**[#5714](https://github.com/github/copilot-cli/issues/5714)**（交互模式下 Opus 5.5 思考块仅剩签名、内容为空）、**[#3772](https://github.com/github/copilot-cli/issues/3772)/[#4999](https://github.com/github/copilot-cli/issues/4999)**（企业 MCP 注册表需支持 OAuth 读取且搜索不显示企业结果）。

---

## 4. 重要 PR 进展

过去 24 小时内更新的 PR 共 **3 条**，且均无明显功能说明或未获评审，因此不满足“挑选 10 个”的条件（数据中不存在这么多 PR）。按实际内容列出：

1. **[#5000](https://github.com/github/copilot-cli/pull/5000)（OPEN，2026-09-29 创建）** 由已发布的 Copilot CLI Release 触发 npm tarball 发布，npm 认证使用 OIDC 可信发布而非 npm token，并提供显式 tag 的手动恢复路径。对 npm 分发链路较为关键。
2. **[#5710](https://github.com/github/copilot-cli/pull/5710)（OPEN，2026-12-08 创建）** 新增初始 devcontainer 配置文件。便于贡献者搭建开发环境。
3. **[#4355](https://github.com/github/copilot-cli/pull/4355)（OPEN，2026-08-04 创建）** 标题与描述均为“Merge”，无有效信息，无法判断内容。

---

## 5. 功能需求趋势

- **远程 MCP OAuth 稳定性**：静默刷新令牌（#4203、#5636）、避免强制交互登录与原生 broker 窗（#5452）、`oauthScopes` 配置（今日版本已部分落地）。这是当前最集中的方向。
- **企业/私有 MCP 注册表**：支持认证读取（#3772）与企业注册表搜索可见性（#4999）。
- **终端渲染与透明性**：恢复经典 transcript（#5699）、修复推理/最终答案不可见（#5664、#5714）。
- **输入与登录交互**：粘贴失效（#1733）、登录窗无法粘贴（#5611、#5452）、语音听写（版本已加入）。
- **无头自动化与沙箱**：Windows 计划任务下 `--sandbox` 崩溃（#5707）、长路径权限拒绝（#5095）、大会话导致 stdio 挂起（#5592）。
- **UI 可定制**：顶部标签页（Issues / PR / Gists）可重定向到 ADO 等工具（#5153）。
- **云会话与通知**：云会话启动失败或过慢（#5716）；允许 agent 通过桌面应用发送自定义通知（#5715）。

---

## 6. 开发者关注点

- **认证摩擦是最大痛点**：Entra 登录窗阻塞键盘与粘贴、Ubuntu 密钥链损坏且文档有误、MCP OAuth 令牌过期即丢工具，重复出现且影响企业场景。
- **会话可靠性**：崩溃遗留锁文件使会话不可恢复（#4805）；超大会话（events.jsonl ~808 MB）经 SDK 调用 `get_events()` 导致 stdio 挂起（#5592）。
- **“看不到输出”类问题**：推理块为空、最终答案被吞、简洁时间线信息不足；多条独立 Issue 指向同一渲染/摘要设计。
- **无头/自动化可用性**：Windows 无登录用户下沙箱崩溃、长路径权限拒绝，影响 CI 与计划任务用户。
- **平台一致性**：Linux（Computer Use、沙箱规则）与 Windows（沙箱、长路径）的补齐仍在进行中。

---

*注：部分 Release 条目原文存在截断（如“War”“Model hidd”等），本日报仅呈现可确证内容；PR 数量不足 10 条，已按实际数据列出并说明。*

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-09

## 1. 今日速览

v2.5.0 发布，将远程 MCP 服务器改为跨目录共享单连接，解决多目录场景下连接数膨胀问题；同时 Rust 编写的终端客户端 `opencode-native` 一日内连发 4 个 preview 版本，是今日最活跃的工程动向。社区侧，账单支付失败（意大利、多卡种全部被拒）与 v2.4.3 权限策略未生效两个问题热度最高，前者累计 53 条评论、36 个赞。远程访问（OpenTunnel）在 Windows 与 Linux 上同日出现“隧道在线但连接全断”的故障报告，值得关注是否为同一底层问题。

## 2. 版本发布

- **v2.5.0**：远程 MCP 服务器现在在所有已打开目录间共享一条连接，而非每个目录各开一条（多目录时可累积至数百条连接）；可在单个服务器上设置 `pool: false` 退出共享。
- **opencode-native 0.1.0-preview.1 / .2 / .3 / .4**（`cli-rs-v0.1.0-preview.x`）：Rust 编写的新终端客户端，外观与操作沿用 `opencode` TUI，使用同一服务器且服务器随包分发。官方说明仅为预览：仅在 Linux x64 上实际验证，macOS、Windows 与 Linux arm64 构建方式相同但未验证；问题请提交至 issue 并注明使用 `opencode-native`。

## 3. 社区热点 Issues

1. **[#45278](https://github.com/anomalyco/opencode/issues/45278) 续费支付被拒（OPEN，53 评论，36 👍）** — 同一张卡已正常支付约三个月后突然被拒，卡与银行均无异常。今日评论数最高的议题，付费用户续订受阻，直接影响收入与信任。
2. **[#52958](https://github.com/anomalyco/opencode/issues/52958) 意大利地区所有支付方式被拒（CLOSED，39 评论）** — 实体卡、Apple Pay、Stripe Link、新建虚拟卡全部失败。与上条共同指向支付通道/风控的地区性问题，虽已关闭但讨论量说明影响面不小。
3. **[#67938](https://github.com/anomalyco/opencode/issues/67938) v2.4.3 未强制执行 `*.env` 读取的 ask 策略（OPEN，14 评论，severity:high）** — 文档规定读取应弹出确认，实际为静默读取。属于安全/权限类高严重度回归，涉及敏感凭据保护，建议优先处理。
4. **[#69315](https://github.com/anomalyco/opencode/issues/69315) Windows 上 `pair --remote` 报 “storage unavailable”（OPEN）** — 失败发生在隧道创建阶段，远程配对完全不可用。
5. **[#69361](https://github.com/anomalyco/opencode/issues/69361) Linux 桌面端隧道显示在线但边缘节点拒绝所有 TLS 连接（OPEN）** — 配对链接在任何设备（含本机）均不可用。与 #69315 同日出现，疑似远程访问服务端的共性问题。
6. **[#53433](https://github.com/anomalyco/opencode/issues/53433) 工具调用无超时，单个未结算调用永久挂起步骤（OPEN）** — 报告者两小时内遇到约 15 次；`read` 无超时而上限，grep/glob/webfetch 有。只能手动 `session.interrupt` 或重启进程恢复，属稳定性关键缺陷。
7. **[#67512](https://github.com/anomalyco/opencode/issues/67512) aisdk：对话中系统更新被降级为用户消息，破坏 Plan→Build 切换（OPEN）** — 自 v2.4.2 起，Plan 模式只读规则被写入冻结的初始 system prompt，切换模式后约束失效，涉及模式隔离的正确性。
8. **[#69311](https://github.com/anomalyco/opencode/issues/69311) `GET /api/session` 返回滞后的 `time.idle`（CLOSED）** — 滞后消息流 1.5 小时以上且无数据库写入即自行恢复；长驻 serve 进程持有冻结读快照。对依赖该字段做忙碌/空闲判断的集成影响明显。
9. **[#63189](https://github.com/anomalyco/opencode/issues/63189) Claude 订阅额度上限被归类为 UnknownProviderError（CLOSED）** — 插件无法区分限流与其他错误，导致限流响应逻辑失效；已有对应修复 PR。
10. **[#33704](https://github.com/anomalyco/opencode/issues/33704) 请求提供 GUI 以编辑自定义 Provider 与管理模型列表（OPEN，15 评论）** — 目前自定义 provider 管理仍依赖配置，属于长期高呼声的易用性需求。

其他值得留意：#69379（canonical provider 配置泄漏到图像请求，已标记 repro-simulated）、#69372（Page Up/Down 仅滚动半屏）、#60469（TUI 中文输入法预编辑文本在浅色主题下不可见）。

## 4. 重要 PR 进展

1. **[#68347](https://github.com/anomalyco/opencode/pull/68347) feat(core): 新增 LiteLLM provider（含 SSO 登录与模型发现）** — 将 LiteLLM 作为内置 provider，支持 Sign in with LiteLLM；关联 #48938。对多模型网关用户价值最大。
2. **[#68709](https://github.com/anomalyco/opencode/pull/68709) feat(core): 新增企业身份登录** — 一次登录企业 IdP 后复用该身份，面向团队/企业部署场景。
3. **[#69096](https://github.com/anomalyco/opencode/pull/69096) feat(core): 新增 Portkey provider** — 内置 Portkey，置于 `portkey` 功能开关之后。
4. **[#69097](https://github.com/anomalyco/opencode/pull/69097) feat(core): 新增 Kong AI Gateway provider** — 面向运行 AI Proxy 的 Kong 网关路由。
5. **[#69381](https://github.com/anomalyco/opencode/pull/69381) / [#69383](https://github.com/anomalyco/opencode/pull/69383) fix(core): 仅向兼容包传递 canonical provider** — 修复 #69379：`loadCatalogPackage` 无差别注入 `provider: <canonical>`，非 OpenAI/Anthropic 兼容包将其视为未知设置，波及图像请求。两个 PR 解决同一问题，其一来自机器人账号。
6. **[#69369](https://github.com/anomalyco/opencode/pull/69369) fix(core): 正确归类 Claude Agent 订阅限额错误** — 关闭 #63189、#63197，在最新 `dev` 上重做，替代 #63197。
7. **[#68557](https://github.com/anomalyco/opencode/pull/68557) fix(core): 子代理执行前先持久化关联** — 在父会话运行中的工具调用上先保存子会话 ID，关闭 #67948，改善子代理可追溯性。
8. **[#69380](https://github.com/anomalyco/opencode/pull/69380) fix(ai): 保留 HTTP 请求中显式的 `traceparent`** — Effect 的 HTTP 客户端会覆盖已有 `traceparent`，影响链路追踪接入；关闭 #49038。
9. **[#69354](https://github.com/anomalyco/opencode/pull/69354) feat(core): 实验性会话媒体接口** — 新增 `GET /api/experimental/session/:sessionID/media`（`experimental.session.media`）。
10. **[#69378](https://github.com/anomalyco/opencode/pull/69378) feat(core): 支持 `OPENCODE_DISABLE_IROH_DISCOVERY` 关闭 Iroh 发现** — 为受限网络或隐私敏感环境提供关闭自动发现的开关。

补充动向：`cli-rs` 相关的媒体扫描顺序、标识与等待修复（#69368，CLOSED）说明 Rust 客户端的功能仍在快速补齐；#69384 为 `@opencode/ai-sdk-provider` 补充 Console API 文档。

## 5. 功能需求趋势

- **Provider 生态扩张**：今日 PR 中 LiteLLM、Portkey、Kong AI Gateway、企业 IdP 登录集中出现，方向是“网关/SDK 兼容 + 企业统一认证”，与 #33704 提出的 GUI 化 provider 管理形成呼应——供给在增多，管理体验仍是缺口。
- **桌面/Web 客户端体验打磨**：启动页选择（#69176）、WebUI 字体粗细与 Desktop 不一致（#66337）、附件序号与缩略图编号（#68705），反映用户已从“能用”转向“细节一致”。
- **终端体验与国际化**：TUI 中文输入法预编辑不可见（#60469）、翻页仅半屏（#69372），说明键盘交互与 CJK 输入是高频使用面。
- **远程访问与配对**：`pair --remote`、OpenTunnel 相关故障与“隧道在线但不可用”的观测性问题，是桌面端跨设备使用的核心链路。
- **可观测性与错误分类**：限流被归为未知错误（#63189）、`time.idle` 陈旧（#69311）、`traceparent` 被覆盖（#69380），社区在要求“错误可区分、状态可信、链路可追踪”。

## 6. 开发者关注点

- **支付与订阅阻塞最伤**：两条支付议题合计近百条评论，且横跨多卡种、多钱包、跨地区，说明并非个别卡片问题；对商业转化影响直接，应优先给出官方说明。
- **权限与模式隔离的信任问题**：`*.env` 读取未按文档提示（#67938）与 Plan→Build 切换后只读约束失效（#67512），都是“文档说一套、系统做一套”，对把敏感仓库交给 agent 的开发者影响最大。
- **会话/步骤可能被永久卡死**：工具调用无超时（#53433）只能靠中断或重启恢复，属于必须处理的稳定性质缺陷。
- **远程访问可用性不明**：同日两份报告分别显示“创建隧道失败”与“隧道在线但连接被拒”，缺少可区分的健康状态，是排查难点。
- **限流语义需可编程**：插件生态依赖错误类型区分限流/配额，错误分类错误会让自动化策略静默失效。
- **一点观察**：今日多组修复以“同一问题的多个 PR”形式并行出现（#69381 与 #69383、#69369 替代 #63197），提示审查与归并节奏值得关注，避免重复工作。

*注：以上内容均依据所提供的 GitHub 数据整理；各 Issue/PR 的完整讨论细节未在数据中给出，建议点击链接查看原文。*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报 — 2026-12-09

## 1. 今日速览

今日无新版本发布，社区讨论集中在 **Windows 兼容性**（#7547 单帖 102 条评论，是绝对焦点）以及 **pi-durable / RPC 模式的可靠性问题**（多条当日提出、当日关闭的 bug）。模型侧出现了对 **MiniMax M4** 和 **OpenRouter 上 Google Gemini 4 新模型** 缺失的反馈，两者均已被关闭处理。

---

## 2. 版本发布

过去 24 小时无新 Release。

---

## 3. 社区热点 Issues（10 条）

1. **#7547 [OPEN] Windows 使用现状大调查（102 评论，👍2）**
   https://github.com/earendil-works/pi/issues/7547
   关于「Windows 上有太多运行 Pi 的方式，不知道该把精力放在修 bug、写文档还是做安装体验上」的征集帖。102 条评论说明 Windows 用户基数大，但平台支持路径尚未收敛，是当前社区讨论热度最高的议题。

2. **#11127 [OPEN] 允许配置 idle 缓存预热窗口（7 评论，👍1）**
   https://github.com/earendil-works/pi/issues/11127
   当前 `cacheWarming: "idle"` 默认 30 分钟，与 prompt cache TTL 配合下存在浪费，社区希望可配置为 60/120 分钟。属于成本/性能调优类需求。

3. **#10702 [OPEN] llama.cpp provider 的 thinking 支持不完整（6 评论，👍4）**
   https://github.com/earendil-works/pi/issues/10702
   #9528 之后仍有两处缺口：分级 `reasoning_effort` 被忽略、卸载模型时丢失 thinking 状态。点赞数是本期最高之一，本地推理用户关注度高。

4. **#12208 [OPEN] JSON 模式在 agent 出错时仍返回退出码 0（5 评论）**
   https://github.com/earendil-works/pi/issues/12208
   与文本模式的退出码 1 行为不一致，已标记 `fix-available`。对做 CI/脚本集成的开发者影响直接。

5. **#9481 [OPEN] 对齐 Codex 的 turn-attribution 元数据（3 评论，👍1）**
   https://github.com/earendil-works/pi/issues/9481
   希望 Pi 生成 Codex 兼容的 session/thread/turn 身份，一个 `turn_id` 覆盖整轮顶层 agent 运行。涉及与 Codex 生态的互操作性。

6. **#12931 [CLOSED] MCP OAuth：短生命周期 RPC 进程被杀导致 refresh token 丢失（2 评论）**
   https://github.com/earendil-works/pi/issues/12931
   进程在刷新 Notion token 期间被 SIGKILL，轮换后的 refresh token 丢失并被 Notion 撤销授权。典型的进程生命周期与凭据管理冲突问题。

7. **#12927 [CLOSED] RPC 模式下 prompt 响应被 pre-run 自动压缩阻塞（1 评论）**
   https://github.com/earendil-works/pi/issues/12927
   大上下文下压缩耗时 60 秒以上，`RpcClient.prompt()` 30 秒即超时。影响以 RPC 方式驱动 Pi 的集成方（如 T3 Code）。

8. **#12939 [CLOSED] pi-durable：reconcile 期间到期的 sleep 永不被唤醒（2 评论）**
   https://github.com/earendil-works/pi/issues/12939
   无 `onWake` 时任务可能永久停留在 `sleeping`，`waitForIdle()` 永不返回。属于 durable 执行器的正确性缺陷。

9. **#12940 [CLOSED] OpenRouter 目录缺少 Gemini 4 Carbon / Neon / Hydrogen（2 评论）**
   https://github.com/earendil-works/pi/issues/12940
   `pi --list-models` 只能看到 `google/gemini-4-argon`。模型目录同步滞后问题。

10. **#12934 [CLOSED] 在 tools/call 上发送 `_meta["agent-working-dir"]`（1 评论）**
    https://github.com/earendil-works/pi/issues/12934
    Roots 已在 SEP-2577（2026-07-28 规范）中弃用，Pi 缺少每请求工作目录信号，导致 MCP server 无法正确解析相对路径。涉及 MCP 规范跟进。

---

## 4. 重要 PR 进展（10 条）

1. **#12936 [OPEN] feat(p4)：在外部账号插件间共享凭据生命周期**
   https://github.com/earendil-works/pi/pull/12936
   共享凭据替换与刷新协调逻辑，避免各账号插件重复实现生命周期管理。

2. **#12932 [OPEN] feat(p4)：在插件间共享外部登录流程**
   https://github.com/earendil-works/pi/pull/12932
   抽出可复用的外部登录流程，使账号插件能复用与模型 provider 相同的服务端交互和页面 UI。

3. **#12925 [CLOSED] feat(p4,chord,durable)：p4 更名为 pi**
   https://github.com/earendil-works/pi/pull/12925
   `p4.` 前缀全面改为 `pi.`，覆盖内置插件、kinds、interfaces、views、routes、stores、registries 及 agent 工具名。影响面很大。

4. **#12926 [CLOSED] feat(ai,tui,coding-agent)：模型排序与标注，llama.cpp preset 优先展示**
   https://github.com/earendil-works/pi/pull/12926
   llama.cpp 路由器会同时列出 preset、`--models-dir` 与 Hugging Face 缓存导致重复，此 PR 做排序与去重。与 #10702 同一作者，本地模型体验持续打磨。

5. **#11371 [OPEN] feat(ai)：在 Google Vertex AI 上提供 Claude 模型**
   https://github.com/earendil-works/pi/pull/11371
   基于 #11370，`google-vertex` 新增 13 个未弃用的 Claude 模型（如 `claude-opus-4-8@default`）。

6. **#12614 [OPEN] Google AI Ultra 计划支持**
   https://github.com/earendil-works/pi/pull/12614
   新增对 Google AI Ultra 订阅方案的支持。

7. **#12923 [CLOSED] fix(p4)：浏览器中拒绝的登录链接在已登录时给出明确提示**
   https://github.com/earendil-works/pi/pull/12923
   替代 #12898，改为展示独立页面而非静默打开 Pi，同时覆盖邀请链接与 owner 链接。

8. **#12929 [CLOSED] feat(mcp,coding-agent)：在每次 MCP 调用上标注调用方 agent 身份**
   https://github.com/earendil-works/pi/pull/12929
   为 MCP 调用增加调用方身份信息，便于服务端做审计与权限判断。

9. **#12635 [CLOSED] fix(chord,p4)：macOS 与 BSD 上的进程锁随持有者结束而释放**
   https://github.com/earendil-works/pi/pull/12635
   原先基于 `$TMPDIR` 中的 socket 文件，持有者被 SIGKILL 或崩溃后会残留锁文件，导致后续加锁阻塞。改为内核锁语义。

10. **#12808 [OPEN] examples：新增 models-metadata 扩展示例**
    https://github.com/earendil-works/pi/pull/12808
    注册 `models_metadata` 工具与 `/models-metadata <file>` 命令，附带对 models-metadata 语法的校验。方便扩展开发者参考。

---

## 5. 功能需求趋势

- **平台与运行方式收敛**：Windows 支持路径过多（#7547）是最大规模讨论；RPC 模式（#12922、#12927、#12931）被越来越多外部工具（T3 Code、Paseo）用于驱动 Pi，暴露了超时、reload、凭据刷新等一批集成问题。
- **模型覆盖与目录同步**：MiniMax M4（#12810）、OpenRouter 上的 Gemini 4 新模型（#12940）缺失；PR 侧则有 Vertex 上的 Claude 模型（#11371）与 Google AI Ultra（#12614）。
- **本地推理（llama.cpp）体验**：thinking/reasoning_effort 支持（#10702）与模型列表排序去重（#12926）两条并行推进。
- **成本与缓存调优**：idle 缓存预热窗口可配置（#11127）。
- **协议与生态互操作**：Codex turn 元数据对齐（#9481）、MCP 工作目录信号（#12934）、MCP 调用身份标注（#12929）、MCP OAuth 凭据管理。
- **durable 执行正确性**：sleep 唤醒（#12939）、length stop 应压缩重试而非直接 done（#12935）、可重试响应后跨模型移交（#12916）。

---

## 6. 开发者关注点

- **退出码与错误语义一致性**：JSON 模式与文本模式在 agent 出错时的退出码不一致（#12208），直接影响脚本和 CI 使用者。
- **RPC 集成的健壮性**：30 秒超时对长压缩场景过短（#12927）；缺少 `reload` RPC 命令使非 TUI 宿主无法触发热重载（#12922）。
- **进程生命周期与凭据/锁的冲突**：短生命周期 RPC 进程被杀导致 OAuth refresh token 丢失（#12931）；文件式进程锁在进程异常退出后残留（#12635）。两处都指向「进程可能被强制终止」这一现实约束。
- **终端与 TUI 边界情况**：fullscreen 模式下 `onTerminalInput` 收不到焦点事件（#12938）、iTerm2 + tmux 3.7c 下多行粘贴直接提交（#12933）。这类问题零散但直接影响日常输入体验。
- **测试环境可移植性**：overlayfs 上目录大小不一致导致 env 差异测试失败（#12920），反映 CI 环境多样化带来的测试脆弱性。
- **会话默认值记忆**：`/resume` 的排序方式不被记住（#12930），`/tree` 已有持久化先例，属于一致性体验缺口。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报（2026-12-09）

## 1. 今日速览

今日发布稳定版 v0.29.7 及 v0.29.7-preview.0，核心修复为 Managed Agent / Hosted Hook 的大输入分块处理（单次输入+消息快照控制在 8 MiB 预算内）。CI 稳定性仍是社区最大噪音源：过去 24 小时更新的 50 条 Issue 中多数为 main 分支 CI 失败跟踪，部分已关闭。功能侧亮点集中在 1.0 Preview 事件驱动内核逐步合并进 main、大会话导出/提示时间戳的 Rust 原生加速，以及 Web Shell 与 serve 包的持续重构。

## 2. 版本发布

- **v0.29.7（稳定版）**：发布说明以 marker 形式给出，未提供详细变更条目。
- **v0.29.7-preview.0**：包含 `fix(managed-agent): chunk Hosted Hook inputs above 60 KiB within the 8 MiB budget`（#19393，作者 doudouOUC），以及 `feat(ci): support remote ...`（摘要截断）。
- **v0.29.6-nightly.20261208.833e2a4b**：`fix(serve,core)` 加固冷目录 sidecar 重试、ETag 未命中时复用 org stamp，并补全 cache-key/LRU 测试（作者 wenshao）。
- **sdk-typescript-v0.1.48**：随附 CLI 0.29.7（同一分支/ref 从源码构建）。

链接：https://github.com/QwenLM/qwen-code/releases

## 3. 社区热点 Issues

1. **#14724 [OPEN] Main CI 失败：Managed Agent gate 未识别测试**（558 评论，自 10-19 起持续）——全仓讨论量最高的 Issue，反映 Managed Agent 关卡长期无法定位失败测试。https://github.com/QwenLM/qwen-code/issues/14724
2. **#17045 [OPEN, P1] tracking(core): 将 1.0 Preview loop kernel 分片合入 main**——1.0 Preview 将 agent loop 重构为单一 `query()` 入口的事件驱动内核，本 Issue 跟踪逐步开放各 surface，是理解后续架构演进的关键线索。https://github.com/QwenLM/qwen-code/issues/17045
3. **#18489 [OPEN, P1] bug(serve): v0.28.7 worktree 保留在 30 万文件 .qwen 快照上因 O(N²) `regularFiles.includes` 与 W² 定时器冻结事件循环 6–8 分钟**——23 工作区长驻 daemon 的严重性能回归，直接影响 `/health` 等所有请求。https://github.com/QwenLM/qwen-code/issues/18489
4. **#19580 [OPEN, P2] bug(managed-agent): 大量 Hosted Session 同时从 idle 挂起恢复时 Turn 失败**——云环境中超过一半的 Turn 失败，与今日 #19393 分块修复同属 Hosted Hook 稳定性主题。https://github.com/QwenLM/qwen-code/issues/19580
5. **#18998 [OPEN, P2] tracking: CI 端到端流水线速度、效率与合并门禁优化**——协调 PR 验证流水线、测试结构、构建缓存与审批门禁的系统性改进。https://github.com/QwenLM/qwen-code/issues/18998
6. **#19684 [OPEN] Main CI 失败：E2E `tui-checkpoint-restore` H11a 真实模型编辑的创建/热恢复/冷恢复**——当日新报，涉及 checkpoint 恢复链路，值得跟进。https://github.com/QwenLM/qwen-code/issues/19684
7. **#19676 [OPEN] Main CI 失败：`ts-file-size-ratchet` 测试超出生产 TS/TSX 文件体积棘轮**——说明代码体积治理约束正在对主分支施压。https://github.com/QwenLM/qwen-code/issues/19676
8. **#18776 [OPEN, P3] Agent Collaboration: 在原生子会话活动指示器中展示远程会话**——希望 `experimental.agentCollaboration` 调用的远程会话与 Web Shell 的 `create_sub_session` 共用同一出行指示器。https://github.com/QwenLM/qwen-code/issues/18776
9. **#18159 [OPEN] 支持内置 Web Shell 自定义面板**——用户希望在不 fork/重建 Web Shell 的前提下，在官方页面旁挂载自有视图。https://github.com/QwenLM/qwen-code/issues/18159
10. **#18666 / #18645 [OPEN] tracking(web-shell): shell 模式历史丢失草稿标签、历史面板遮挡编辑行；触屏友好侧栏操作后续项**——Web Shell 交互细节的连续跟踪，作者 wenshao。https://github.com/QwenLM/qwen-code/issues/18666 · https://github.com/QwenLM/qwen-code/issues/18645

## 4. 重要 PR 进展

1. **#19699 refactor(serve): 将五个工具模块迁入 serve 包**（qqqys）——含 ACP 模型选项辅助、辅助模型选择器、启动 profiler、undici loader 与 shell 历史。https://github.com/QwenLM/qwen-code/pull/19699
2. **#19701 feat(extensions): 支持工作区扩展声明与只读版本选择**（yiliang114）——工作区自有扩展声明的首个纵向切片，含双语设计文档、manifest 读取器与校验器。https://github.com/QwenLM/qwen-code/pull/19701
3. **#19624 perf(core,serve): 以原生投影流式导出大型会话**（wenshao，自报 review）——为 HTML/Markdown/JSON/JSONL 导出引入流式原生投影与分块 HTTP 传输。https://github.com/QwenLM/qwen-code/pull/19624
4. **#19623 perf(core,serve): 新增 Rust 双轨 prompt-time 扫描器**（wenshao）——加速计算会话最后用户提示时间戳、活跃对话叶子、UUID Bloom 过滤与全转录前缀 SHA-256。https://github.com/QwenLM/qwen-code/pull/19623
5. **#19616 fix(serve): 提供过期 daemon 更新状态并缓存自动更新设置**（wenshao）——缓存过期后立即返回上次已知状态并后台刷新，避免轮询请求阻塞在 registry 查询上。https://github.com/QwenLM/qwen-code/pull/19616
6. **#19535 fix(web-shell): 在 clear/switch 时中止 SSE 流并在 pagehide 释放**（wenshao）——修补三处客户端 SSE 拆除缺口，避免废弃浏览器会话泄漏连接。https://github.com/QwenLM/qwen-code/pull/19535
7. **#19687 feat(ci): 在 no-op base merge 与 rebase 后保留 Approval gate 审批**（yiliang114）——语义 diff 未变时保留有效审批，否则 fail closed。https://github.com/QwenLM/qwen-code/pull/19687
8. **#19645 perf(cli): 避免 CLI 测试设置中的急切 UI/DOM 与每用例临时目录开销**（yiliang114）——不改生产代码、不削弱隔离，削减四项逐文件/逐用例开销。https://github.com/QwenLM/qwen-code/pull/19645
9. **#19661 fix(ci): 为含覆盖率的 main 通道重新定价单测步骤**（wenshao）——Linux 单测上限 45→55 分钟，分片外层背停 60→75，并记录测算依据。https://github.com/QwenLM/qwen-code/pull/19661
10. **#16612 feat(web-shell): 在 Split View 窗格中显示浮动 todo 面板**——TodoPanel 为 App 级、未挂载于 `ChatPane`，此 PR 为窗格加入自身浮动 todo chip。https://github.com/QwenLM/qwen-code/pull/16612

## 5. 功能需求趋势

- **性能与资源治理**：Issue、PR 两侧都高频出现——serve 事件循环冻结（#18489）、Rust 原生加速（#19623）、大会话流式导出（#19624）、CLI 测试开销（#19645），以及代码体积棘轮（#19676）。
- **Managed Agent / Hosted Session 稳定性**：大输入分块（#19393）、并发恢复失败（#19580）、dedicated CI gate（#14724、#18288）。
- **多智能体与子会话协作**：`experimental.agentCollaboration`、原生子会话活动指示器（#18776）。
- **Web Shell 作为一等交互面**：自定义面板（#18159）、Split View todo（#16612）、SSE 拆除（#19535）、触屏侧栏与历史面板（#18645、#18666）。
- **扩展与工作区自有声明**：工作区扩展声明与版本选择（#19701）。
- **1.0 Preview 架构演进**：事件驱动 loop kernel 分片落地（#17045）。
- **CI/合并门禁体验**：流水线提速（#18998）、审批保留（#19687）、失败报告细化（#16319）。

## 6. 开发者关注点

- **CI 噪音与定位困难**：大量 main 分支失败 Issue 标注 “no test identified”，其中 #14724 已累计 558 条评论仍 OPEN；社区同时推动失败报告精化（#16319）与流水线整体提速（#18998）。
- **长驻 serve daemon 的回归风险**：v0.28.7 引入的 6–8 分钟事件循环冻结（#18489）对多工作区用户影响严重，是升级前需要评估的 P1 缺陷。
- **负载下的并发稳定性**：Hosted Session 批量恢复时 Turn 失败（#19580）表明闲置挂起/恢复路径需要排队与退避策略。
- **测试与门禁的“定价”透明化**：多个 PR 为超时与分片背停给出实测依据（#19661、#19645），反映开发者希望门禁阈值可解释而非拍脑袋。
- **不 fork 即可扩展内置界面**：Web Shell 自定义面板、Split View 内 todo、扩展声明等需求共同指向“官方页面 + 用户自有能力”的可组合性诉求。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报（2026-12-09）

## 1. 今日速览

过去 24 小时内无新版本发布。社区动态集中在 TUI 会话恢复与模型目录同步两条线上：一条已关闭的 release-blocker Issue（#7142）披露了 live message window 中途重新挂载导致早期轮次不可达的问题，今日有一份 PR（#7745）针对 `/resume` 工具卡片丢失进行修复；另一方向是 Providers/Catalog 侧的同步与扩展（#7744、#7743）。整体看，稳定性（会话生命周期一致性）与模型目录/提供商接入是当日的两个主轴。

## 2. 版本发布

过去 24 小时内无新 Release。

## 3. 社区热点 Issues

> 说明：过去 24 小时内更新的 Issue 共 2 条，以下全部列出，未凑满 10 条。

**#7142 [CLOSED] [bug, release-blocker, v0.10.3] tui: live message window can re-root mid-session — earlier turns unreachable, no seam summary, no lifecycle event**
- 作者：vanderberghenry-oss | 创建 2026-10-29 | 更新 2026-12-09 | 评论 7
- 价值：直接关联 v0.10.3 的发布验收，属于 release-blocker。摘要显示已在 11 月 2 日（UTC）完成一次发布验收：**source fixes landed; incident evidence open**，并验证了自动关闭恢复 guard（commit 7b54e7f572）与原 PR #7180 合并（commit 00226bbfbb8）。问题本身描述了会话中途消息窗口重新挂载后，早期轮次不可达、缺少 seam summary、也没有 lifecycle 事件——这是 TUI 长会话可追溯性的核心缺陷。
- 社区反应：7 条评论，是本期唯一有实质讨论的条目；已关闭但“incident evidence open”，说明验收证据链仍在跟进。
- 链接：codewhale-hq/Codewhale Issue #7142

**#7744 [OPEN] fix(catalog): reconcile curated selections with current Models.dev rows**
- 作者：laozidabo | 创建 2026-12-08 | 更新 2026-12-08 | 评论 0
- 价值：指出 catalog refresh 无法更新内置 fallback catalog，原因是 seed selections 与当前 Models.dev 行冲突。这会影响模型可选列表的时效性，属于“目录与上游数据源一致性”类问题。贡献类型标注为 branch/commit/patch，说明有具体改动待评审。
- 社区反应：目前无评论、无点赞，尚处早期。
- 链接：codewhale-hq/Codewhale Issue #7744

## 4. 重要 PR 进展

> 说明：过去 24 小时内更新的 PR 共 2 条，以下全部列出，未凑满 10 条。

**#7745 [OPEN] fix(tui): restore every tool card when a session resumes**
- 作者：SparkofSpike | 创建/更新 2026-12-09
- 内容：`/resume` 通过把存储的消息投影为 transcript cells 来重放会话，但该投影只为 `update_plan` 和 `show_data` 两个工具重建 tool card，其余 `tool_use` 块被丢弃。该 PR 旨在恢复所有工具卡片。与 #7142 同属“会话恢复一致性”主题，值得联动关注。
- 链接：codewhale-hq/Codewhale PR #7745

**#7743 [OPEN] feat(providers): add Inference.net bundled descriptor**
- 作者：atbe | 创建/更新 2026-12-08
- 内容：新增 `inference-net`（Inference.net）为内置 OpenAI 兼容 provider descriptor（`https://api.inference.net/v1`），改动位于 `crates/config/assets/provider_...`。是 Provider 生态扩展的增量改动。
- 链接：codewhale-hq/Codewhale PR #7743

## 5. 功能需求趋势

基于本期有限的 Issue/PR 资料，可提炼出以下方向（均为材料直接支撑，未作外推）：

- **会话恢复与生命周期一致性**：早期轮次不可达、缺少 seam summary/lifecycle 事件（#7142）与 `/resume` 工具卡片丢失（#7745）指向同一类需求——长会话的可追溯与完整回放。
- **模型目录与上游数据同步**：curated selections 与 Models.dev 当前行冲突导致 fallback catalog 无法刷新（#7744）。
- **新提供商接入**：以 OpenAI 兼容 descriptor 形式接入 Inference.net（#7743），体现 provider 层持续扩展。

## 6. 开发者关注点

- **发布验收证据链**：#7142 虽已关闭，但仍标注 “source fixes landed; incident evidence open”，并附带具体 commit 引用，说明发布块级问题需要可核验的修复与证据，而非仅关闭状态。
- **恢复路径的“静默丢失”**：无论是消息窗口 re-root 还是 tool card 投影裁剪，共同痛点是被丢弃内容既无提示（无 seam summary）、也无事件（no lifecycle event），排查成本高。修复需同时覆盖数据恢复与可观测性。
- **目录数据冲突的治理**：fallback catalog 与上游 Models.dev 的 seed 冲突是结构性问题，需要调和机制而不只是单点修补。

---

*备注：本期 Releases 为空；Issues 与 PR 各仅 2 条，故未按 10 条配额填充。所有信息均来自所提供数据源。*

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*