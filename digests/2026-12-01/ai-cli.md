# AI CLI 工具社区动态日报 2026-12-01

> 生成时间: 2026-12-01 16:05 UTC | 覆盖工具: 9 个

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

# AI CLI 工具生态横向对比分析报告（2026-12-01）

## 1. 生态全景

当前 AI CLI 工具已从“能否跑通”进入“能否可靠承载长时间、多代理、跨平台工作流”的阶段：本日几乎所有活跃项目的高热议题都集中在**代理生命周期、后台任务误杀、配额与计费透明度**三类“信任级”问题上，而非单纯功能缺失。与此同时，多个项目（OpenCode、Pi、Qwen Code、Gemini CLI）出现了明显的**V2 迁移欠账与回归潮**，说明版本演进速度已超过稳定性治理的节奏。平台层面，**Windows/WSL 与桌面端**成为缺陷最密集的区域，而认证、OAuth、凭据存储等“非 AI 环节”正在成为新的阻塞点。安全侧信号也在增强：沙箱加固、破坏性命令约束、CI 凭据治理在多项目中同时浮现。

## 2. 各工具活跃度对比

| 工具 | Issues（今日更新） | PR（今日更新） | Release 情况 | 备注 |
|---|---|---|---|---|
| Claude Code | 10 条热点（+其他约 5 条） | 1 条（无摘要，无法判断） | v2.1.333 | 新增 REVIEW.md、单 agent 中止 |
| OpenAI Codex | 22 条新增/更新（列 10 条） | 15 条（均由 copyberry[bot] 提交，均 CLOSED） | 5 个 alpha（0.174.0-alpha.10~14，仅版本号） | PR 集中在 TUI 测试、沙箱、代理认证 |
| Gemini CLI | 10 条热点（+3 条补充） | 10 条（列 10） | v0.73.0-nightly.20261201 | 安全类 PR 推进中 |
| GitHub Copilot CLI | 10 条精选（+4 条补充） | **0 条** | v1.0.118 / v1.0.118-3 | 精简转录默认开启 |
| Kimi Code CLI | — | — | — | **过去 24 小时无活动** |
| OpenCode | 50 条更新（列 10） | 50 条更新（列 10） | 无 | 数据量最大 |
| Pi (pi-mono) | 10 条（+4 条补充） | 10 条（列 10） | 无 | 终端性能与 Provider 兼容为主线 |
| Qwen Code | 10 条（+2 条） | 10 条 | v0.29.1-nightly.20261201 | CI 失败机器人刷屏 |
| DeepSeek TUI | **4 条（全部）** | 15 条（列 10） | 无 | 素材受限，👍 均为 0 |

> 说明：Claude Code、Codex、Gemini、Copilot、Pi、Qwen 的 Issue/PR 数均为报告中列举条目，非仓库全量统计；OpenCode 为报告明确给出的 50/50；DeepSeek TUI 为素材全量 4 Issue/15 PR。

## 3. 共同关注的功能方向

**① 代理/子代理生命周期与结果可信度（覆盖面最广）**
- Claude Code：#87140/#100973 后台 agent 被 Esc 或撤回消息静默杀掉；v2.1.333 新增“单独停止某个 agent”。
- Gemini CLI：**#22323 [P1] subagent 触达 MAX_TURNS 却上报 GOAL 成功**；#21409 [P1] generalist agent 永久挂起（8👍）；#21968 模型不主动使用 subagent。
- OpenCode：#57097 V2 丢失子代理侧栏；PR #66990 新增 `subagent_wakeup`。
- Codex：#62611 事件驱动休眠与自动恢复（面向子代理/CI）。
- DeepSeek TUI：#7617 迁移状态根后子代理存储切换失败。

**② 配额、成本与用量可观测性**
- Codex：#41220 配额异常消耗追踪器（112 评论，自 8 月未收敛）、#58530 12 月额度政策（103👍）、#53113 每次运行成本回执。
- OpenCode：#62529 订阅共享配额误报（20 评论）、#67525 显示免费模型却按 Step 5 计费。
- Claude Code：#112194 Opus 5.5 上下文消耗约 2.5 倍；#100413 advisor 阻塞 6 分钟后超时。
- Copilot CLI：#5622 OTel span 丢失 `gen_ai.usage.*` 并误报父模型名；#5607 推理模型过早压缩。

**③ 配置生效一致性与“静默失败”**
- Gemini CLI：#22267 Browser Agent 忽略 settings.json 的 maxTurns；#20079 符号链接 agent 文件不被识别。
- Copilot CLI：#5440 `.instructions.md`/`applyTo` 被静默忽略；#5485 错误信息与实际原因不符。
- Claude Code：#100317 定时任务忽略 settings.json 的 model；#97677 插件 MCP server 因同 URL 被静默丢弃。
- Pi：#12158 机器写入状态混入 settings.json（4👍）。
- OpenCode：#49895、#65913 WSL 剪贴板提示成功但无效。

**④ 跨平台一致性（Windows/WSL/桌面端）**
- OpenCode 最集中：#52266 每子进程闪黑窗（第三次重复上报）、#67293 按键 80ms 延迟、#64591 冷重启丢标签、#67371 权限提示只显示 `*`。
- Codex：#62943 Windows 权限与执行位置选择器丢失、#62967 macOS 忽略网络设置、#62722 重启连接错误。
- Copilot CLI：#5621 插件 hooks 自 1.0.114 起 Windows 失效、#5591 凭据管理器被灌满、#5611 macOS Entra 登录无法输入。
- Gemini CLI：#21983 Wayland 下 browser subagent 失败。
- Pi：#9549 全屏大转录单核打满、#12317 Windows 单次 EIO 即退出 129。

**⑤ 安全边界与破坏性操作约束**
- Gemini CLI：#22672 应劝阻 `git reset`/`--force`；PR #30552 YOLO 模式一致性、#30417 a2a-server 认证与路径穿越加固。
- Copilot CLI：#4156 `git branch -D` 未请求权限。
- Qwen Code：PR #18858/#18866 bwrap 沙箱后端、#18863 CI 环境白名单加固。
- OpenCode：#67533 artifact 页面沙箱与本地服务边界。

**⑥ 会话组织与多会话隔离**
- Claude Code：#15193 Chrome 标签组隔离（38👍）、#42050 跨端统一（34👍）。
- OpenCode：#52154 会话历史未隔离（13👍，已有 PR #67531 修复）。
- Codex：#47196 会话导出/导入格式。

## 4. 差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 技术路线特征 |
|---|---|---|---|
| **Claude Code** | 深度工作流编排（workflow/agent 中止语义）、`/code-review` 与仓库规则文件 | 企业团队、重度代码审查场景 | 强调仓库内约定（REVIEW.md）、Gateway 与企业计费；桌面端占比高 |
| **OpenAI Codex** | 沙箱与权限模型、Rust 侧底层健壮性（PTY、进程退出时序）、托管用量回执 | 平台集成方、CI/自动化研究者 | 大量 bot 提交的底层测试类 PR，维护方优先修不稳定性根源 |
| **Gemini CLI** | subagent 编排成熟度、原生 bash 亲和（#19873 零依赖 OS 沙箱）、AST 感知检索 | 开源扩展开发者、Linux 桌面用户 | 夜间版迭代节奏，安全 PR 与 deflake 并行 |
| **GitHub Copilot CLI** | 终端交互打磨（精简转录、主题）、Agent Plugins 生态、OTel 可观测 | GitHub 生态与企业身份用户（Entra） | 插件规范（.instructions.md/hooks）与 SDK 选项，PR 活跃度低 |
| **OpenCode** | 桌面端 + TUI + 手机，多端状态同步、Code Mode、provider 接入 | 多会话重度用户、跨平台开发者 | 高 PR 吞吐（50/日），V2 迁移回归集中，生态文档由社区贡献 |
| **Pi** | 本地模型（llama.cpp autoload）、多 Provider 流式细节、终端渲染性能 | 本地模型/自托管用户、RPC 集成方 | 扩展与 MCP 为中心，维护者+高频贡献者直接修 TUI/ai 层 |
| **Qwen Code** | Managed Agent 架构（拉取式调度、zero-Push）、CI 可靠性 | 内部托管平台与 Java SDK 用户 | 沙箱（bwrap）与 CI 门禁治理投入显著，CJK 友好 |
| **DeepSeek TUI** | 多聊天平台桥接（Telegram/飞书/企微）、Runtime SDK 事件流语义 | 群聊机器人/桥接集成用户 | 外部贡献者集中清扫小缺陷，事故证据闭环要求严格 |

## 5. 社区热度与成熟度

**热度最高（按可量化信号）**
- **Codex**：#41220 单条 112 评论、#58530 达 103👍，声量绝对值最高，但情绪以配额与降配不满为主。
- **OpenCode**：日更 50 Issue + 50 PR，且 #62529（20 评论）、#52154（13👍）质量较高，处于**高吞吐 + 快速修补**阶段。
- **Claude Code**：#15193 38👍、#42050 34👍，需求票数集中且指向明确的产品方向。

**快速迭代阶段**
- **OpenCode、Pi、Qwen Code**：均无稳定 Release 但 PR 密集（Pi 单日多条由同一贡献者提交的 TUI 修复；Qwen 夜间版 + 10 条 PR 含沙箱与 CI 治理），属典型高速演进期，**建议锁定版本使用**。
- **Gemini CLI**：夜间版连续发布，P1 bug 与安全 PR 同时推进，属“边修边发”。

**成熟度相对稳定但存在信任债**
- **Claude Code、Copilot CLI**：有明确版本号与 changelog，但 Copilot CLI 今日 **PR 为 0**，且多个回归问题（#5621 有清晰的 1.0.112 vs 1.0.114+ 版本对照）修复滞后，存在“定位清晰、修复慢”的落差。
- **DeepSeek TUI**：数据量最小（4 Issue/15 PR），社区规模有限，但发布阻塞项（#7142）验收标准明确，治理相对规范。

**无活动**：Kimi Code CLI 过去 24 小时零动态，本期无法评估。

## 6. 值得关注的趋势信号

**① “静默失败”正在取代“功能缺失”成为首要信任风险**
跨 5 个工具出现同类模式：配置被忽略不报错（Gemini #22267、Copilot #5440、Claude #100317/#97677）、提示成功但操作无效（OpenCode #49895/#65913）、错误信息与真实原因不符（Copilot #5485、Pi #12510）。**对开发者的参考价值**：选型时应优先验证“失败是否可见”，而非仅看功能列表；集成方应为关键路径自行加可观测埋点。

**② 配额与计费透明度直接决定社区情绪**
Codex 最高赞（103👍）与最高评论（112）均指向用量；OpenCode 出现“显示免费、实际计费”（#67525）与配额误报（#62529）。**参考价值**：企业采购应要求每次运行的 token/成本回执（Codex #53113 方向），并把“显示模型 = 实际路由模型”列入验收项。

**③ 代理编排的“中止与终止语义”成为核心 API 面**
Claude Code 已在版本中落地“单独停止某个 agent”，而 Gemini 曝出 MAX_TURNS 误报成功（#22323）、Codex/Pi 分别提出休眠恢复与 `subagent_wakeup`。**参考价值**：多代理工作流的可靠性取决于真实的终止原因与可恢复性，评估工具时应测试“中断后状态是否可解释”。

**④ V2 迁移回归是当前最集中的工程风险**
OpenCode（子代理侧栏、会话分组、`/handoff`）、Copilot（插件 hooks 跨版本失效）均出现“旧版有、新版丢”。**参考价值**：升级前应对照旧版核心工作流做回归清单，尤其是插件/规则加载路径。

**⑤ 平台短板高度集中在 Windows/WSL 与桌面端**
OpenCode 的 Windows 问题存在**第三次重复上报未修**（#52266），Codex 桌面端单日多条回归，Copilot 凭据管理器被灌满影响系统其他应用（#5591）。**参考价值**：Windows 团队选型应将桌面端稳定性权重上调，并关注“副作用外溢到系统层”类问题。

**⑥ 安全治理从“模型行为”扩展到“基础设施”**
除传统的破坏性命令约束（Gemini #22672、Copilot #4156）外，出现 CI 凭据缺失导致安全扫描失效（DeepSeek #7626，`GITHUB_CODEWHALE_SECURITY_PAT` 未配置、默认令牌 403）、a2a-server 路径穿越加固（Gemini #30417）、沙箱后端可选化（Qwen bwrap）。**参考价值**：采用 AI CLI 的组织应把 CI 凭据配置、沙箱后端选择、告警可读性纳入安全基线，而非仅依赖模型侧提示词约束。

---

*本报告严格基于所提供的 2026-12-01 各工具社区摘要整理，所有 Issue/PR 编号、评论数、👍 数与版本号均直接引用原文；摘要中标注为截断、`undefined` 或无摘要的条目未做补全或推断。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告（数据截止 2026-12-01）

> 数据说明：提供的 PR 列表评论数均显示为 `undefined`，因此"热门 PR"无法按评论数真实排序。以下排行综合 **更新时间（近期活跃度）、是否引用/修复 Issue、功能影响力** 给出，并如实标注数据缺失。所有状态均来自源数据（列表内 PR 均为 OPEN，未标注 merged/draft）。

---

## 1. 热门 Skills 排行（PR）

| # | Skill / PR | 功能 | 讨论热点 | 状态 |
|---|---|---|---|---|
| 1 | **skill-creator** 触发评测修复 [#1298](https://github.com/anthropics/skills/pull/1298) | 修复 skill 触发评测的误报/无效分数；并行 worker 探测竞争、Windows 上 `select()` 失败 | 直接关系 Skill 评测可靠性，与 Issue #556、#1352 的"触发率 0%/误判"问题同源 | OPEN（更新 2026-09-16） |
| 2 | **mcp-builder** MCP v2 兼容 [#1742](https://github.com/anthropics/skills/pull/1742) | 适配 `mcp>=2.0.0` 的 `streamable_http_client` 重命名与自定义 header 配置（Fixes #1668） | MCP 生态升级带来的兼容性痛点 | OPEN（更新 2026-10-08） |
| 3 | **pyxel** 复古游戏开发 [#525](https://github.com/anthropics/skills/pull/525) | Python 复古游戏创建、调试、验证（无头输入驱动运行、逐帧检查） | 老牌高关注提案，跨度从 2026-03 到 2026-11 仍活跃 | OPEN（更新 2026-11-01） |
| 4 | **document-typography** [#514](https://github.com/anthropics/skills/pull/514) | 文档排版质量控制：孤词换行、孤行标题、编号错位 | 通用文档产出质量，覆盖面广 | OPEN（更新 2026-03-13） |
| 5 | **notion-spec-to-implementation** + **quantitative-resume-auditor** [#1245](https://github.com/anthropics/skills/pull/1245) | 将产品/技术 spec 拆解为 Notion 可执行任务；简历量化审计 | 工作流自动化方向的新 Skill 提案 | OPEN（更新 2026-10-15） |
| 6 | **md2video-audio** [#1703](https://github.com/anthropics/skills/pull/1703) | 将 Markdown 直接编译为带拟真配音的 MP4 | 零成本内容生产，Markdown 转多媒体的需求 | OPEN（更新 2026-09-15） |
| 7 | **scnet-hpc** [#1615](https://github.com/anthropics/skills/pull/1615) | 通过 SSH + Slurm 操作 SCNet HPC 集群 | 垂直领域（科研/HPC）扩展 | OPEN（更新 2026-08-24） |
| 8 | **proofcore-contract-auditor** [#1771](https://github.com/anthropics/skills/pull/1771) | Solidity/Rust 智能合约静态分析，审计证明锚定 TON 链 | Web3 安全审计方向，偏厂商定制 | OPEN（更新 2026-09-16） |

---

## 2. 社区需求趋势（Issues）

- **Skill 评测与触发机制可靠性**（最集中的技术诉求）
  - [#556](https://github.com/anthropics/skills/issues/556)：`run_eval.py` 下 `claude -p` 从不触发 skill（全查询 0% 触发率），13 评论、7 👍。
  - [#1352](https://github.com/anthropics/skills/issues/1352)：并行 worker 交叉匹配 UUID，静默产生近零触发率。
  - 对应修复 PR #1298、#1681、#1997 均围绕评测/打包流程。
- **安全与信任边界**（讨论最热）
  - [#492](https://github.com/anthropics/skills/issues/492)：社区 Skill 以 `anthropic/` 命名空间分发，冒充官方，构成信任边界滥用——46 评论，是全部 Issues 中讨论最多的一条。
- **团队/组织级 Skill 共享与分发**
  - [#228](https://github.com/anthropics/skills/issues/228)：希望在 Claude.ai 内组织级直接共享 Skill（当前需手动下载上传），17 评论、8 👍。
  - [#189](https://github.com/anthropics/skills/issues/189)：`document-skills` 与 `example-skills` 插件内容重复，占用上下文。
- **上下文开销控制**
  - [#1487](https://github.com/anthropics/skills/issues/1487)：`claude-api` 单次工具调用即注入约 156k tokens，耗尽上下文窗口。
  - [#202](https://github.com/anthropics/skills/issues/202)（CLOSED）：skill-creator 过于"教学文档化"，拖累 token 效率。
- **新 Skill 方向提案**：compact-memory（长时智能体状态压缩，[#1329](https://github.com/anthropics/skills/issues/1329)）、agent-governance（智能体治理/审计，[#412](https://github.com/anthropics/skills/issues/412)，CLOSED）、Reasoning Quality Gate（质量门禁流水线，[#1385](https://github.com/anthropics/skills/issues/1385)）。

---

## 3. 高潜力待合并 Skills（近期活跃、聚焦修复且引用具体 Issue）

以下 PR 均 **未合并**，因关联明确 Issue 且有持续更新，落地可能性相对较高：

- **#1742 mcp-builder MCP v2 兼容** — Fixes #1668，2026-10-08 更新。[[链接]](https://github.com/anthropics/skills/pull/1742)
- **#1298 skill-creator 触发评测隔离 + Windows 修复** — 对应社区高频评测问题，2026-09-16 更新。[[链接]](https://github.com/anthropics/skills/pull/1298)
- **#1681 skill-creator `package_skill.py` 直接执行修复** — 解决 `ModuleNotFoundError`，2026-11-19 更新（近期最活跃）。[[链接]](https://github.com/anthropics/skills/pull/1681)
- **#2019 xlsx 外部链接作用域定义名解析** — Fixes #2013，2026-11-03 更新。[[链接]](https://github.com/anthropics/skills/pull/2019)
- **#1980 webapp-testing 去除 `shell=True`** — 安全加固（命令注入风险），2026-11-01 更新。[[链接]](https://github.com/anthropics/skills/pull/1980)
- **#1792 docx 超时误报为成功** — 校验输出不再带修订标记，2026-11-01 更新。[[链接]](https://github.com/anthropics/skills/pull/1792)
- **#1950 claude-api `pause_turn` 恢复指引更新** — 对齐 SDK 1.1.0 自动恢复，2026-11-10 更新。[[链接]](https://github.com/anthropics/skills/pull/1950)

> 同一作者（gerardrecinto）提交的 #1977/#1976/#1975 均为小范围 bug 修复并各自 Fixes 具体 Issue，属"低风险易合入"批次。

---

## 4. Skills 生态洞察

**当前社区在 Skills 层面最集中的诉求是"可信、可评测、省上下文"——即 Skill 的安全分发边界、触发/评测机制的准确性，以及运行时对上下文窗口的开销控制，而非单纯追求更多新 Skill。**

---

*注：源数据中 PR 评论数缺失（`undefined`），若需精确"按评论数"排行需补充数据。*

---

# Claude Code 社区动态日报（2026-12-01）

## 1. 今日速览

今日发布 v2.1.333，为 `/code-review` 引入仓库根目录 REVIEW.md 支持，并允许 Claude 在 workflow 中单独终止某一个 agent 而保留其余继续运行。社区方面，多会话隔离、统一会话体验、以及 Opus 5.5 上下文消耗异常（#112194）是讨论最集中的议题。此外，多个关于后台 agent 被误杀的数据丢失类 bug 持续活跃。

---

## 2. 版本发布

**v2.1.333** — https://github.com/anthropics/claude-code/releases

- `/code-review` 支持 REVIEW.md：本地审查将遵循仓库默认分支根目录下的 REVIEW.md 规则。
- Claude 可以停止 workflow 中单个正在运行的 agent，其余 agent 继续执行。
- Gateway 新增 `error.details.error_code: spend_limit_rea...`（摘要截断，原始说明不完整）。

---

## 3. 社区热点 Issues（10 条）

1. **#15193 [OPEN] Chrome 多会话支持（标签组隔离）**
   https://github.com/anthropics/claude-code/issues/15193
   29 条评论、38 👍，是今日热度最高的需求。多会话并行是 Chrome 集成走向实用的前提，社区诉求强烈。

2. **#112194 [OPEN] Opus 5.5 每条用户消息消耗上下文约为 2.5 倍（回归）**
   https://github.com/anthropics/claude-code/issues/112194
   自 2026-11-23 起出现，客户端版本与 effort 相同。属于模型侧疑似回归，直接影响成本和可用性，值得优先关注。

3. **#42050 [OPEN] Desktop、Mobile 与 CLI 的会话、设置与项目统一**
   https://github.com/anthropics/claude-code/issues/42050
   7 条评论、34 👍，高票跨端一致性需求，反映多端体验割裂的长期痛点。

4. **#87140 [OPEN] 主输入框按 Esc 会杀掉后台 agent（数据丢失）**
   https://github.com/anthropics/claude-code/issues/87140
   后台 agent 被静默终止，直到任务通知才暴露。属于数据丢失级别的交互缺陷。

5. **#100973 [OPEN] Desktop 撤回/编辑消息会杀掉全部后台任务**
   https://github.com/anthropics/claude-code/issues/100973
   包括撤回点之前启动的任务；终端版 rewind 则保留任务。与 #87140 同属后台任务生命周期问题。

6. **#104925 [OPEN] Bypass 模式下无 rm 的命令触发“Dangerous rm operation”提示并卡死子 agent**
   https://github.com/anthropics/claude-code/issues/104925
   误报的权限提示会阻塞后台 subagent，之后 worktree 隔离又拒绝已批准的调用，形成连锁阻塞。

7. **#100317 [OPEN] Desktop 定时任务忽略 settings.json 的 model**
   https://github.com/anthropics/claude-code/issues/100317
   设为 Default 时会静默跟随最近一次交互会话的模型与 effort，导致定时任务行为不可预测。

8. **#96508 [OPEN] 浏览器面板仍拦截解析到 127.0.0.1 的同源子资源（#86362 回归）**
   https://github.com/anthropics/claude-code/issues/96508
   上一 issue 以“已完成”关闭但无关联修复或版本，本地开发场景持续受阻，说明修复闭环存在问题。

9. **#100413 [OPEN] advisor 工具阻塞 subagent 6 分钟后返回 execution_time_exceeded**
   https://github.com/anthropics/claude-code/issues/100413
   一次会话中 4 个 review agent 全部命中，白白消耗 6 分钟墙钟时间，影响审查流程效率。

10. **#75733 [OPEN] 向 agent 暴露“重命名会话”工具（ccd_session_mgmt）**
    https://github.com/anthropics/claude-code/issues/75733
    10 条评论、21 👍，会话管理自动化的小而明确的需求，社区共鸣较高。

> 其他值得留意：#97677（VS Code 中插件 MCP server 因与 claude.ai connector 同 URL 被静默丢弃，CLI 正常）、#108712（Artifact/Docs 查看器拒绝 Safari）、#104001（SSH 会话下 Browser pane 登录态丢失）、#109838（Desktop 新会话界面 mod 外观缺失）。

---

## 4. 重要 PR 进展

过去 24 小时内更新的 PR 仅 **1 条**，不满足挑选 10 条的条件，以下为全部内容：

- **#82981 [OPEN] Claude/automatizar inventario insumos w4n98s** — 作者 Eduardo-neira，2026-07-31 创建，2026-11-30 更新。
  https://github.com/anthropics/claude-code/pull/82981
  无摘要描述，无法判断具体功能或修复内容。

因此本期不做 PR 重要性排序。

---

## 5. 功能需求趋势

- **多会话与跨端统一**：#15193（Chrome 标签组隔离）、#42050（Desktop/Mobile/CLI 统一会话与项目）、#100952（多台电脑间切换聊天）共同指向“多会话、多设备一致性”。
- **后台 agent 生命周期可控性**：#87140、#100973、#104925，以及 v2.1.333 新增的“单独停止某个 agent”，说明 agent 编排与中止语义正成为核心体验。
- **桌面端与 IDE 插件一致性**：#97677、#107029、#109838 反映 Desktop 插件面与 VS Code 集成存在功能缺口。
- **TUI 与界面可定制**：#93034（auto 主题支持自定义亮/暗主题）、#109838（mod 外观），属较低优先级的体验类诉求。
- **远程与网络环境支持**：#104001、#110445（Remote Control 后台会话收到消息时唤醒），指向 SSH/Tailscale/远程控制场景。
- **会话管理工具化**：#75733 希望 agent 能主动重命名会话。

---

## 6. 开发者关注点

- **后台任务被误杀造成数据丢失**：Esc 键、消息撤回/编辑都会静默终止后台 agent，且 Desktop 与终端行为不一致，是当前反馈中风险最高的痛点。
- **静默行为与配置被忽略**：定时任务忽略 settings.json 的 model（#100317）、插件 MCP server 被静默丢弃（#97677）——问题本身不报错，排查成本高。
- **误报提示引发连锁阻塞**：Bypass 模式下与 rm 无关的命令触发危险操作提示，进而阻塞 subagent 与 worktree 隔离（#104925）。
- **修复闭环与回归**：多处“已关闭”问题实际未修复（#96508 指出 #86362 无关联 fix/version），削弱社区对 issue 状态的可信度。
- **成本与延迟**：Opus 5.5 上下文消耗异常（#112194）与 advisor 六分钟超时（#100413）直接转化为费用与等待时间。
- **平台集中在 macOS/Windows 桌面端**：20 条热点 issue 中绝大多数带有 `area:desktop` 或桌面平台标签，桌面端稳定性是社区反馈的主要来源。

---

*说明：Issue 中的日期、作者、评论数、👍 数均直接取自所给数据；v2.1.333 第 3 条因原文截断未做补全。*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报（2026-12-01）

## 今日速览

今日社区最集中的讨论仍围绕**用量配额异常消耗**（#41220，112 条评论）与 **12 月额度政策**（#58530，103 👍），两者合计占据了大半社区声量。与此同时，22 条新增/更新 Issue 显示 **Windows 与 macOS 桌面端回归问题**（权限选择器丢失、沙箱网络设置被忽略）正在集中爆发。PR 侧则由 copyberry[bot] 批量提交的 15 条修复构成，覆盖 TUI 测试稳定性、Linux 沙箱 TMPDIR、代理认证等底层问题。

---

## 版本发布

过去 24 小时内共发布 5 个 alpha 版本：`rust-v0.174.0-alpha.10` 至 `rust-v0.174.0-alpha.14`。Release 说明均仅为版本号本身，**未包含可分析的变更内容**，因此无法确认具体更新点。

- https://github.com/openai/codex/releases

---

## 社区热点 Issues

1. **[#41220] 用量/配额异常消耗跨报告追踪器**（112 评论，23 👍）
   作为元级 tracker，汇总了多份“订阅配额或购买额度消耗速度明显快于基线”的用户报告，是目前社区声量最大的议题。高评论数说明问题已持续数月（自 2026-08-27 创建）仍未收敛。
   https://github.com/openai/codex/issues/41220

2. **[#58530] 12 月额度限制：为 Plus 保留 ChatGPT High 与 Codex/Work 访问权**（72 评论，103 👍）
   唯一获得三位数点赞的 Issue，反映 Plus 用户对降配的强烈抵触，是当前社区情绪的风向标。
   https://github.com/openai/codex/issues/58530

3. **[#62943] Windows：11/21 更新回归——新对话丢失权限与执行位置选择器，Max 推理档位消失**（49 评论，25 👍）
   典型的“更新即回归”问题，直接影响桌面端核心交互路径。
   https://github.com/openai/codex/issues/62943

4. **[#62967] macOS 桌面端：Local Work 忽略已启用的网络访问设置，强制 `CODEX_SANDBOX_NETWORK_DISABLED=1`**（29 评论）
   沙箱配置与实际行为不一致，对依赖网络访问的工作流是阻断性问题。
   https://github.com/openai/codex/issues/62967

5. **[#62722] Windows：快速重启报错 “Connection for host ID local not found”**（27 评论）
   影响 Pro 用户的重连可靠性，属于高频复现的可用性缺陷。
   https://github.com/openai/codex/issues/62722

6. **[#51478] HTTP 429 + Retry-After 导致 ChatGPT Web 与 Windows 桌面端无法加载既有对话**（15 评论）
   限流错误直接阻断历史会话读取，是限流机制与客户端重试逻辑耦合不良的体现。
   https://github.com/openai/codex/issues/51478

7. **[#53861] Computer Use 在 macOS 后台操作时导致系统级按键双发**（13 评论）
   涉及系统级输入注入的正确性，风险面较广。
   https://github.com/openai/codex/issues/53861

8. **[#55990] 原生资源治理：进度感知预算、有界推理升级与压缩安全续接**（11 评论）
   针对模型效率与成本控制的架构级建议，与配额议题形成呼应。
   https://github.com/openai/codex/issues/55990

9. **[#53113] 在托管版 Codex 中暴露每次运行的用量与成本回执**（9 评论）
   面向自动化研究/验证工作流的可观测性需求，与 #41220 的配额争议同源。
   https://github.com/openai/codex/issues/53113

10. **[#48000] 支持 SEP-2640：Skills Extension**（12 👍）
    点赞数在功能请求中较高，指向 MCP 生态集成的社区期待。
    https://github.com/openai/codex/issues/48000

> 其他值得留意的条目：#47196（无损可移植的会话导出/导入）、#47652（全局工具白名单）、#62611（事件驱动休眠与自动恢复，面向 CI/CD 与子代理）。

---

## 重要 PR 进展

以下 15 条 PR 均由 copyberry[bot] 于 2026-12-01 提交并标记为 CLOSED，评论数未记录。

1. **#65021 TUI 启动测试等待完整 PTY 输入** —— 修复 PTY 主端写入可能分片到达导致测试提前读取的问题。
   https://github.com/openai/codex/pull/65021
2. **#65017 输出关闭后不再延迟沙箱进程退出** —— 避免在所有输出流已关闭时仍等待最多 20ms 的沙箱拒绝输出。
   https://github.com/openai/codex/pull/65017
3. **#65012 TUI 作业控制测试等待线程附加** —— 防止在启动画面阶段过早挂起 TUI。
   https://github.com/openai/codex/pull/65012
4. **#65008 V3 worker 停止时等待槽位释放** —— 新增 `CodexThread::stop_worker`，避免单槽位下替换 worker 失败。
   https://github.com/openai/codex/pull/65008
5. **#65007 TUI 侧栏大 JPEG 预览** —— 全量解码触及 32 MiB 预算上限时改用缩略图解码。
   https://github.com/openai/codex/pull/65007
6. **#65004 启动测试等待 Command Center 分组头** —— 消除 `thread/list` 与加载画面竞态导致的测试失败。
   https://github.com/openai/codex/pull/65004
7. **#64993 在世界状态中始终追踪保留的命令会话** —— 将 `command_sessions_world_state` 标记为已移除的兼容标志。
   https://github.com/openai/codex/pull/64993
8. **#64976 修复 Linux 文件系统沙箱中相对 `TMPDIR` 的解析** —— 修正 `environment/info` 与文件系统 helper 工作目录不一致的问题。
   https://github.com/openai/codex/pull/64976
9. **#64960 处理多次命令审批拒绝后的 Stop** —— 修复排队中的第二次拒绝阻塞 Stop 的时序问题。
   https://github.com/openai/codex/pull/64960
10. **#64942 将 JWT bearer 授权绑定到 HTTPS 代理钩子** —— 沙箱内客户端可在不持有上游 JWT 的情况下向白名单 HTTPS 端点认证。
    https://github.com/openai/codex/pull/64942

> 其余：#64939（Code Mode `ALL_TOOLS` 暴露 TypeScript 签名）、#64935（回合里程碑关键路径快照）、#64932（分页 TUI 历史恢复 Cloud 会话）、#64930（agents 总览同时发现本地与云端任务）、#64923（记录 Responses WebSocket 回退 HTTP 的触发原因）。

---

## 功能需求趋势

- **用量与成本可观测性**：从 #41220、#53113、#33880 到 #55990，社区反复要求暴露每次运行的 token/成本明细、按回合请求计数与中断回合的最终用量，并在此基础上做**预算与资源治理**。
- **沙箱与权限模型精细化**：#47652（全局硬性工具白名单）、#55256（“Ask for approval”不可用）、#62967（网络设置被忽略）、#64942（代理认证）共同指向对权限边界的可控性诉求。
- **会话/项目可移植性**：#47196 提出官方的项目与会话导出导入格式，支撑跨设备与 Git 工作流；#57412 反映跨端（Windows/Android Remote）会话可见性不一致。
- **长时与自动化工作流**：#62611（事件驱动休眠与自动恢复）、#53113（自动化研究程序的成本回执）显示 Codex 正被用于 CI/CD 与长时间代理任务。
- **生态与协议集成**：#48000 请求支持 MCP SEP-2640 Skills Extension，点赞数居前。
- **Computer Use 可靠性**：#53861 暴露系统级输入注入的正确性问题。

---

## 开发者关注点

- **配额消耗体感与计费透明度是首要痛点**：最高声量 Issue 与最高点赞 Issue 均指向用量，且#41220 自 8 月持续至今，说明信任成本在累积。
- **桌面端回归频发**：Windows（#62943、#62722、#61123、#63717）与 macOS（#62967、#53861）均有多条独立缺陷，更新时间集中在 12-01，提示近期版本存在跨平台稳定性压力。
- **限流错误与客户端逻辑耦合**：#51478 中 429 与 Retry-After 直接导致历史会话不可读，属于体验断层。
- **认证链路问题**：#61123 中浏览器可登录但 Windows 客户端持续报“Failed to load account information”，影响 Plus 用户。
- **测试与底层健壮性投入上升**：今日 PR 大量集中在 TUI 测试竞态、进程退出时序与沙箱路径解析，表明维护方正优先处理不稳定性根源。

---

*说明：以上内容严格基于所提供的 GitHub 数据，未引入外部信息。Release 说明仅含版本号，故未推断变更内容；PR 评论数字段在数据中为 `undefined`，已如实标注。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报（2026-12-01）

## 1. 今日速览

今日发布 v0.73.0-nightly.20261201.g60f8082b1 夜间版本。社区讨论高度集中在 **subagent/agent 可靠性**：多个 P1 级 bug（子代理 MAX_TURNS 误报成功、generalist agent 永久挂起、Wayland 下 browser subagent 失败）持续更新。同时 web search 超时、后台 shell 输出丢失、a2a-server 安全加固等 PR 推进中。

---

## 2. 版本发布

**v0.73.0-nightly.20261201.g60f8082b1**
- 自动化版本 bump（对应 PR #30556）
- 相较前一夜间版的 full changelog 仅指向对比页，未列出具体变更条目
- https://github.com/google-gemini/gemini-cli/compare/v0.73.0-nightly.20261130.g60f8082b1...v0.73.0-nightly.20261201.g60f8082b1

**v0.73.0-nightly.20261130.g60f8082b1**
- 引入 v0.71.0 的 Changelog（PR #30426）
- fix(core)：修复 IDE CLI 命令的引号处理问题
- https://github.com/google-gemini/gemini-cli/pull/30426

---

## 3. 社区热点 Issues（10 条）

1. **#22323 [P1] Subagent 达到 MAX_TURNS 却报告为 GOAL 成功** — 14 条评论，今日讨论最热。`codebase_investigator` 在未做任何分析前触达轮次上限，却上报 `status: success` / `Termination Reason: GOAL`，掩盖了中断。这是 agent 结果可信度的核心 bug。
   https://github.com/google-gemini/gemini-cli/issues/22323

2. **#21409 [P1] Generalist agent 永久挂起** — 8 条评论、8 个 👍（今日最高赞）。任务一旦委派给 generalist agent 即永久卡死，用户曾等待长达一小时。高赞说明影响面广。
   https://github.com/google-gemini/gemini-cli/issues/21409

3. **#21983 [P1] browser subagent 在 Wayland 下失败** — Linux Wayland 环境下 browser 子代理失败，影响桌面 Linux 用户体验。
   https://github.com/google-gemini/gemini-cli/issues/21983

4. **#22186 [P1] get-shit-done 输出钩子导致崩溃** — 在输出接近完成（打印用户摘要）时崩溃 gemini，属可复现的崩溃路径。
   https://github.com/google-gemini/gemini-cli/issues/22186

5. **#19873 [P2] 零依赖 OS 沙箱 + 执行后意图路由** — 利用 Gemini 3 模型“原生 bash 用户”的偏好，通过沙箱化 POSIX 工具链（grep/cat/sed/awk）充分释放模型能力。架构级 enhancement，9 条评论。
   https://github.com/google-gemini/gemini-cli/issues/19873

6. **#21968 [P2] Gemini 不会主动使用 skills 与 sub-agents** — 用户反馈模型仅在显式指令下才调用自定义 skill/子代理，相关任务中不会自发使用，指向 agent 编排策略问题。
   https://github.com/google-gemini/gemini-cli/issues/21968

7. **#22267 [P2] Browser Agent 忽略 settings.json 覆盖配置（如 maxTurns）** — `AgentRegistry` 读取配置但 Browser Agent 完全忽略全局/项目级覆盖，配置系统一致性问题。
   https://github.com/google-gemini/gemini-cli/issues/22267

8. **#22672 [P2] Agent 应停止/劝阻破坏性操作** — 模型在复杂 git 操作中偶发使用 `git reset`、`--force` 等，即使存在更安全替代。安全相关的高优先级行为约束需求。
   https://github.com/google-gemini/gemini-cli/issues/22672

9. **#24246 [P2] 工具数 >128（描述称 >400）时触发 400 错误** — 期望 agent 更智能地按启用范围限制工具集，影响大型扩展场景。
   https://github.com/google-gemini/gemini-cli/issues/24246

10. **#22745 [P2] AST 感知文件读取/搜索/映射评估** — EPIC 追踪是否值得引入 AST 感知工具，以单次调用更精确读取方法边界、减少轮次；关联 #22746 推荐 tilth/glyph 作为起点。
    https://github.com/google-gemini/gemini-cli/issues/22745 （关联 https://github.com/google-gemini/gemini-cli/issues/22746）

> 其余值得留意：#23571（模型在随机位置生成 tmp 脚本）、#20079（`~/.gemini/agents/*.md` 为符号链接时不被识别）、#22598（建议通过 `/chat share` 暴露 subagent 轨迹）。

---

## 4. 重要 PR 进展（10 条）

1. **#30552 [security] 尊重 YOLO 模式于 taint 与 build 文件检查** — 安全相关，修复 YOLO 模式被忽略的问题；替代此前因生命周期机器人过期自动关闭的 #30268。
   https://github.com/google-gemini/gemini-cli/pull/30552

2. **#30415 [P1] 为 web search 增加超时并在中止时停止重试** — 修复 #29594 报告的挂起：`google_web_search` 无时间限制等待模型请求，导致 agent 卡在单次工具调用。
   https://github.com/google-gemini/gemini-cli/pull/30415

3. **#30417 [P2, extensions] a2a-server 安全加固** — 修复三个漏洞：强制执行 Bearer token 认证、加固 `createTask` 信任边界、阻止 restore 路径穿越。
   https://github.com/google-gemini/gemini-cli/pull/30417

4. **#30557 后台 shell 时携带受限初始输出与工具提示** — 修复 #30544：命令转入后台时原先仅返回“输出已隐藏”，现补充捕获的初始输出。
   https://github.com/google-gemini/gemini-cli/pull/30557

5. **#30564 [perf] 跨 Windows 启动缓存检测到的 GPU 模型** — 缓存命中可跳过 `systeminformation.graphics()`（原先会派生 8 个 GPU 相关 PowerShell 子进程），优化 Clearcut `START_SESSION` 遥测性能。
   https://github.com/google-gemini/gemini-cli/pull/30564

6. **#30459 为 simple-git unsafe 配置标志添加回归测试** — 对应 #30416；生产修复（`GIT_EXTENSION_OPTIONS` 启用 `getSafeGitEnv()` 所需 unsafe 类别）已在 #30441 落地，本 PR 仅补测试。
   https://github.com/google-gemini/gemini-cli/pull/30459

7. **#30419 未扫描内容的文件夹应标记为截断** — 修复 `getFolderStructure()` 中 `...` 截断标记承诺与实际 `readFullStructure()` 行为不符的问题。
   https://github.com/google-gemini/gemini-cli/pull/30419

8. **#30418 追加 prompt 时不对非字符串 part text 做 stringify** — 修复 `appendToLastTextPart()` 以 `'text' in lastPart` 判断却直接插值 `lastPart.text` 的类型隐患。
   https://github.com/google-gemini/gemini-cli/pull/30418

9. **#30556 [chore/release] 版本 bump 至 0.73.0-nightly.20261201** — 今日夜间版对应 PR。
   https://github.com/google-gemini/gemini-cli/pull/30556

10. **#30562 回滚“将 branch_protection 降级为 log”** — 回滚 #2934。
    https://github.com/google-gemini/gemini-cli/pull/30562

> 今日关闭：#30312（准确描述 Windows 所选 shell）、#30316（保留自定义 model alias 生成设置，#30238）。

---

## 5. 功能需求趋势

- **Subagent / Agent 编排成熟度**：subagent 生命周期与结果上报（#22323）、主动使用技能与子代理（#21968）、团队冲刺（#20195）、仓库内示例 agent 培育（#18283）、轨迹可观测（#22598）、`codebase_investigator` 改进（#18282）。
- **语义化代码理解**：AST 感知读取/搜索/映射（#22745、#22746）以减少回合数，提升 investigator 精度。
- **原生 bash 亲和与沙箱**：零依赖 OS 沙箱 + 执行后意图路由（#19873），围绕模型原生 POSIX 工具偏好的架构探索。
- **Browser Agent 健壮性**：会话接管与锁恢复（#22232）、配置覆盖（#22267）、Wayland 兼容（#21983）。
- **安全与行为约束**：劝阻破坏性命令（#22672）、a2a-server 认证与路径穿越防护（#30417）、YOLO 模式一致性（#30552）。
- **任务追踪与工具治理**：原生文件工具维护 task tracker 实验（#21000）、工具数超限治理（#24246）。

---

## 6. 开发者关注点

- **挂起/卡死是首要痛点**：generalist agent 无限挂起（#21409）、web search 无超时（#30415 / #29594）、交互式提示卡死（创建 vite app，#22465）。超时与中止语义亟需统一。
- **结果可信度**：subagent 在 MAX_TURNS 下误报成功（#22323），开发者需要真实终止原因而非掩盖。
- **配置生效一致性**：`settings.json` 覆盖在 Browser Agent 上失效（#22267），符号链接 agent 文件不被识别（#20079）。
- **安全边界明确化**：要求模型在 git/DB 等操作中优先安全替代（#22672）；安全类 PR（#30552、#30417）推进中。
- **工具规模与上下文治理**：工具数增多触发 400（#24246）、模型在随机目录生成临时脚本污染工作区（#23571）。
- **可观测与可分享**：希望经 `/chat share` 查看 subagent 轨迹以做评估（#22598）。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报（2026-12-01）

## 1. 今日速览

今日发布 v1.0.118 及其预发布版 v1.0.118-3，核心变化是默认启用精简对话转录（工具调用折叠为单行，Ctrl+O 切换折叠/分组/详细视图），并新增 SDK 会话选项以排除会话自有扩展。Issue 侧无明显单一爆点，但围绕转录与终端交互体验（#1481 SHIFT+ENTER 误提交，28 条评论）、主题定制（#1504，26 👍）以及插件/认证/平台兼容性的一批问题持续发酵，其中多个为长期跟踪或回归类缺陷。

## 2. 版本发布

**v1.0.118 / v1.0.118-3**
- **精简转录默认开启**：每次工具调用序列折叠为一行，降低长会话的输出噪音。
- **视图切换**：`Ctrl+O` 在折叠、分组、详细三种视图间循环；`/settings timelineExpansion` 可设定默认值。
- **SDK 会话选项**：支持排除"会话自有扩展"（session-owned extensions），同时保留其他来源的扩展可用。
- 链接：github.com/github/copilot-cli Releases

> 注意：PR 在过去 24 小时内更新数为 0，本期无合并/评审进展可报道。

## 3. 社区热点 Issues（精选 10 条）

1. **#1481 [已关闭] SHIFT+ENTER 应换行却直接提交** — 评论 28、👍 19，是本期讨论量最高的话题。用户指出 CTRL+ENTER 换行与主流聊天应用的习惯相反，误提交风险直接影响日常输入体验。链接：github/copilot-cli Issue #1481

2. **#1504 [开放] 支持自定义主题并可分享** — 👍 26，为 Issue 中点赞最高。诉求是在现有基础主题之上支持 JSON 主题文件并便于共享，属于可访问性与个性化方向。链接：github/copilot-cli Issue #1504

3. **#5440 [开放] Agent Plugins 1.0 的 `.instructions.md` 与 `applyTo` 被静默忽略** — 影响按官方插件格式打包的用户：skills、MCP、自定义 agent 能加载，但规则文件不生效且无提示。属插件生态兼容性关键缺陷。链接：github/copilot-cli Issue #5440

4. **#5621 [开放] 插件 hooks 自 1.0.114 起在 Windows 失效** — 报告者给出 1.0.112 可用、1.0.114/115/117 均失效的版本对照，指向明确的回归。链接：github/copilot-cli Issue #5621

5. **#5591 [开放] Windows 凭据管理器被 copilot-mcp-oauth / copilot-keychain-chunk 条目灌满** — 累积数百条且不清理，导致其他应用 `CredWrite` 报错 8（如 `az devops login` 失败），影响面超出本工具本身。链接：github/copilot-cli Issue #5591

6. **#5611 [开放] macOS 上 Microsoft Entra 登录窗口无法键盘输入或粘贴（v1.0.117）** — 企业用户登录路径直接被阻断。链接：github/copilot-cli Issue #5611

7. **#5607 [开放] 推理模型在窗口 30–40% 处即触发压缩** — 上下文估算持续计入旧推理 token，报告称 107 分钟内发生 19 次压缩，严重影响 BYOK 推理模型的工具密集会话。链接：github/copilot-cli Issue #5607

8. **#4156 [已关闭] 强制删除 git 分支被误判、未请求权限** — `git push --delete` 会触发权限请求，而 `git branch -D` 不会，属破坏性操作权限分类问题，安全相关。链接：github/copilot-cli Issue #4156

9. **#5485 [开放] 同机第二个 CLI 执行 `/remote on` 报"入站账户连接已禁用"** — 远程控制同一时刻仅允许一个进程托管，错误信息未说明真实原因，易误导排查。链接：github/copilot-cli Issue #5485

10. **#5622 [开放] OTel：write_agent 后的子代理 span 丢失 gen_ai.usage.* 并误报父模型名** — 影响可观测性与用量计费统计的准确性。链接：github/copilot-cli Issue #5622

其他值得留意：**#4606**（Google Workspace MCP OAuth 因 issuer 尾部斜杠不匹配，已关闭）、**#5627**（macOS VPN split-DNS 重连后 HTTP MCP 初始化不恢复）、**#5626**（协调者会话在超过 3 小时、8+ 子会话下长时间无响应，已关闭）、**#5625**（桌面端右侧面板内嵌 HTML 浏览器，已关闭）。

## 4. 重要 PR 进展

过去 24 小时内更新的 Pull Request 为 **0 条**，本期无可报道的 PR。建议结合下一期数据观察 v1.0.118 后续修复是否以 PR 形式提交。

## 5. 功能需求趋势

- **插件与扩展生态**：Agent Plugins 1.0 规则文件失效（#5440）、插件 hooks 在 Windows 上回归（#5621）、SDK 排除会话自有扩展（v1.0.118）——扩展机制的加载语义与跨平台一致性是当前焦点。
- **终端交互与可访问性**：快捷键习惯（#1481）、iTerm2 粘贴（#4296）、自定义主题（#1504），指向输入层与显示层的体验打磨。
- **上下文与性能**：推理模型过早压缩（#5607）、长会话因压缩与空闲提示变慢（#5626），反映长时运行场景的效率诉求。
- **可观测性**：OpenTelemetry span 与 usage 属性正确性（#5622）。
- **平台与企业集成**：Windows 凭据存储、macOS 登录与 VPN/MCP 重连、Entra 与 Google Workspace 认证，显示企业网络与身份环境下的稳定性需求集中。

## 6. 开发者关注点

- **回归问题定位清晰但修复滞后**：多个 Issue 已给出可用/不可用版本对照（如 #5621 的 1.0.112 对比 1.0.114+），开发者期待明确修复时间线。
- **"静默失败"最伤信任**：规则文件被忽略（#5440）、错误信息与实际原因不符（#5485），缺少提示导致排查成本高。
- **副作用外溢到系统层**：凭据管理器被写满（#5591）、破坏性命令绕过权限请求（#4156），被视为比 UI 缺陷更严重的问题。
- **配置与文档歧义**：`--allow-tool` 的 toolName 映射说明不清（#1482，已关闭），headless 场景的权限配置仍需改善。
- **长会话可靠性**：协调者阻塞（#5626）与频繁压缩（#5607）共同构成重负载使用者的核心痛点。

---

*数据窗口：2026-12-01 前 24 小时内更新的 Releases、Issues 与 Pull Requests。以上内容均基于所提供数据整理，未补充外部信息。*

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 — 2026-12-01

## 1. 今日速览

过去 24 小时 OpenCode 仓库无新版本发布，但社区活跃度保持高位：50 条 Issue 与 50 条 PR 在本日内有更新。最突出的信号是 **V2 版本回归与跨平台（Windows/WSL）稳定性问题集中爆发**，涉及配额计费异常、桌面端会话状态丢失、TUI 剪贴板失效等；同时 PR 侧有多项针对 Code Mode、权限错误可读性和会话历史隔离的修复。

## 2. 版本发布

过去 24 小时内无新 Release。

## 3. 社区热点 Issues（Top 10）

1. **#62529 — ChatGPT 订阅共享配额误报（20 评论 / 👍11）**
   macOS 上 OpenCode 2.2.5 连 "Hello" 都报用量上限，日志显示 `subscription_sharing_usage_limit_exceeded`，而用户侧仍有余额。这是本日讨论最热的问题，直接影响可用性，很可能与订阅鉴权或配额统计口径有关。
   [链接](https://github.com/anomalyco/opencode/issues/62529)

2. **#52266 — Windows 每个子进程闪烁黑窗（15 评论 / 👍8）**
   spawn 未传 `CREATE_NO_WINDOW`，导致约每秒弹出一次 `git.exe` 控制台窗口。这是 #22414、#31629 的第三次重复上报，长期未修，反映 Windows 平台基础体验欠账。
   [链接](https://github.com/anomalyco/opencode/issues/52266)

3. **#52154 — 会话间消息历史未隔离（12 评论 / 👍13）**
   多会话并行时，方向键上翻拿到的是全局历史而非当前会话。点赞数最高之一，是高频工作流痛点，已有对应 PR（#67531）。
   [链接](https://github.com/anomalyco/opencode/issues/52154)

4. **#49895 — WSL 图片粘贴静默失败（9 评论 / 👍3）**
   未安装 wl-clipboard/xclip 时 Ctrl+V 无任何反馈。建议直接读取 Windows 剪贴板以去除 Linux 依赖，与 #65913 同属 WSL 剪贴板问题簇。
   [链接](https://github.com/anomalyco/opencode/issues/49895)

5. **#14791 — Agent 偏好 bash，忽略 grep/glob 工具（CLOSED，8 评论 / 👍7）**
   模型绕过结构化检索工具直接用 `rg`/`grep`，影响工具调用可观测性和权限控制。今日关闭，值得关注其修复方式。
   [链接](https://github.com/anomalyco/opencode/issues/14791)

6. **#67293 — 桌面侧栏终端性能与 API 设计（8 评论）**
   Windows 上每次按键约 80ms 延迟，且 API 缺少写入文档、只能文本读取、无回滚缓冲。提出的是"面向 Agent 的终端 API"设计问题，而非单点 bug。
   [链接](https://github.com/anomalyco/opencode/issues/67293)

7. **#67533 — 允许 artifact 页面查询本地服务（7 评论）**
   artifact 响应带 `sandbox allow-scripts`，文档为不透明源、拿不到 cookie，无法做会话全文搜索。触及本地服务的沙箱安全模型。
   [链接](https://github.com/anomalyco/opencode/issues/67533)

8. **#64591 — Windows 冷重启后会话标签丢失（7 评论）**
   标签条在内置服务注册前被裁剪，会话本体仍在侧栏。属于桌面端持久化时序 bug。
   [链接](https://github.com/anomalyco/opencode/issues/64591)

9. **#67525 — 显示 Hy4 flash Free，实际按 Step 5 计费（6 评论，今日新建）**
   界面标注免费模型为默认，请求却走 Step 5 并消耗 OpenCode Go 配额。涉及计费透明性，用户信任风险高，需优先排查。
   [链接](https://github.com/anomalyco/opencode/issues/67525)

10. **#57097 — 恢复子代理在会话侧栏的展示（6 评论 / 👍5）**
    V1 有、V2 迁移中丢失的能力，可点击打开子代理子会话。属于典型的 V2 功能回归，社区希望回到 V1 行为。
    [链接](https://github.com/anomalyco/opencode/issues/57097)

> 补充关注：#67486（Code Mode 手机号脱敏误改 Slack 时间戳，已关闭）、#57814（Zen Go `deepseek-v4.1-flash` 间歇性 `content_filter` 且 `prompt_tokens=0`，已关闭）。

## 4. 重要 PR 进展（Top 10）

1. **#67547 — 错误 Toast 支持选中复制（OPEN）**
   此前 toast 内文本不可选，属于小而实用的可用性修复。
   [链接](https://github.com/anomalyco/opencode/pulls/67547)

2. **#67531 — 将提示历史限定到当前会话（OPEN，Closes #52154）**
   把 Up/Down 从全局历史改为会话级历史，直接回应今日热门 Issue。
   [链接](https://github.com/anomalyco/opencode/pulls/67531)

3. **#67552 — Code Mode 后台执行在启动前对语法错误快速失败（OPEN）**
   基于 #67278 的缩小版修复，避免语法错误进入 job 执行阶段。
   [链接](https://github.com/anomalyco/opencode/pulls/67552)

4. **#65769 — Code Mode shell 运行至结束、移除超时（OPEN）**
   `tools.shell` 不再接受 `timeout` 参数，命令跑到退出为止。行为变更较大，需留意长命令挂起风险。
   [链接](https://github.com/anomalyco/opencode/pulls/65769)

5. **#65489 — 新增 Google Antigravity provider（OPEN）**
   作为 #28889 所讨论 ACP 路线的实现，替换此前因"混合两处无关改动"被关的 #65430。新模型/provider 接入是持续需求。
   [链接](https://github.com/anomalyco/opencode/pulls/65489)

6. **#62408 — 权限错误中包含匹配的 deny 规则（OPEN，Closes #44521）**
   提升权限拒绝时的可诊断性，属开发者体验改进。
   [链接](https://github.com/anomalyco/opencode/pulls/62408)

7. **#67546 / #67551 — Inbox 与列表同步外部会话归档事件（OPEN，Closes #67548）**
   两个 PR 分别处理通过 `PATCH /api/session/:sessionID` 归档/取消归档后的状态同步，体现多端状态一致性正在被系统性修补。
   [链接 #67546](https://github.com/anomalyco/opencode/pulls/67546) · [链接 #67551](https://github.com/anomalyco/opencode/pulls/67551)

8. **#67483 — 更新时使用 catalog 选择结果（CLOSED）**
   修复 Code Mode 命名空间在更新时发出未在 catalog 中选中的签名，导致签名变更追踪错误。
   [链接](https://github.com/anomalyco/opencode/pulls/67483)

9. **#66990 — 新增 `subagent_wakeup` 配置（CLOSED）**
   在子代理工具调用后结束当前回合，承接 #63382 之后的控制流调整。
   [链接](https://github.com/anomalyco/opencode/pulls/66990)

10. **#67277 — 中文移动端 Usage 标签改为"用量"（OPEN，Closes #67276）**
    从"用法"修正为"用量"，对应 token/context 消耗语境，属 i18n 细节修正。
    [链接](https://github.com/anomalyco/opencode/pulls/67277)

> 另：#67554 由 bot 提交 `docs(skills): add setup-dev skill`（已关闭）；#67550、#65334 为生态文档列表更新（Kling AI skill、agent-steward 插件）。

## 5. 功能需求趋势

- **V2 功能回归**：子代理侧栏（#57097）、会话分组/文件夹（#54115）、`/handoff` 长会话交接（#49286）多次被提及，社区明确希望找回 V1 能力或补齐长期会话管理。
- **会话组织与隔离**：按会话隔离历史（#52154）、标签分组、标签持久化（#64591），反映重度多会话用户的组织需求。
- **跨平台一致性**：Windows / WSL2 相关条目占比极高（#52266、#49895、#65913、#67293、#67371、#64591），涵盖窗口、剪贴板、终端性能与权限提示。
- **Agent 可编程接口**：让 artifact 页面查询本地服务（#67533）、侧栏终端提供面向 Agent 的写入/回滚 API（#67293）、在响应元数据中暴露 auto/fusion 路由选中的上游模型（#60309）。
- **模型与 provider 接入**：Google Antigravity provider（PR #65489）、多模型路由透明化（#60309）、移动端语音识别语言设置（#56973）。
- **插件与渲染扩展**：在桌面聊天内内联渲染插件提供的交互式 HTML/JS（#57818）。

## 6. 开发者关注点

- **计费与配额可信度**：订阅共享配额误报（#62529）与"免费模型被计费"（#67525）指向同一类信任问题——显示与实际路由不一致，建议优先核查模型解析与配额记账链路。
- **Windows 平台体验是最大短板**：从每秒闪窗到按键延迟、冷启动标签丢失、权限提示只显示 `*`（#67371），问题密集且存在多次重复上报未修。
- **V2 迁移的功能与稳定性欠账**：多项需求本质是"V1 有、V2 丢了"，迁移遗留正在转化为社区摩擦。
- **静默失败普遍**：WSL 图片粘贴无提示（#49895）、剪贴板提示成功但粘贴无效（#65913）、Code Mode 脱敏误改数据（#67486），开发者希望失败可见、可诊断。
- **沙箱与安全边界待明确**：artifact 页面的 CSP 不透明源限制（#67533）与浏览器工具忽略远端代理（#50476），说明本地服务的权限/网络模型需要更清晰的文档与设计。
- **生态文档贡献活跃**：多个 PR 集中于 skills 与插件列表，社区正自发扩展 ecosystem 页面。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报 · 2026-12-01

## 1. 今日速览

今日无新版本发布，社区讨论集中在**终端渲染性能**与**多模型/多 Provider 兼容性**两条主线：全屏模式下大转录重绘导致 CPU 饱和（#9549）持续升温，OpenAI reasoning 丢失（#12367）已关闭，而 `opencode-go` 模型目录与上游漂移（#12717）成为新的讨论焦点。PR 侧，llama.cpp 本地模型的发现流程（#12730、#12005）、OAuth 回调服务资源泄漏修复（#12725）以及 TUI 键入解码修复（#12728）推进较快。

## 2. 版本发布

无（过去 24 小时无新 Release）。

## 3. 社区热点 Issues（Top 10）

1. **#9549 [OPEN] 全屏大转录每帧重绘，resize 时整段重发（单核打满）** — 评论 21。Windows Terminal 下的性能痛点，带实测数据与 `pi -ne` 纯净复现，是当前最高热度的性能议题。[链接](https://github.com/earendil-works/pi/issues/9549)

2. **#4180 [CLOSED] 链接不再可点击** — 评论 23。近期更新切换到 alternate term mode 后超链接失效，已因大型重构关闭，涉及终端交互模式的行为回归。[链接](https://github.com/earendil-works/pi/issues/4180)

3. **#11071 [OPEN] 通过 AssistantMessage 保留结构化 provider 失败元数据** — 评论 9。要求为 HTTP 状态码、provider 错误码与可重试性提供统一类型契约，是提升错误诊断质量的基础设施型需求。[链接](https://github.com/earendil-works/pi/issues/11071)

4. **#12367 [CLOSED] [prio:p0] OpenAI 丢弃 reasoning items（prefix_mismatch）** — 评论 6。1.6.0 后间歇出现 reasoning 丢弃，P0 级别并已关闭，影响推理模型会话连续性。[链接](https://github.com/earendil-works/pi/issues/12367)

5. **#12076 [OPEN] 压缩逻辑：Pi 在工具循环中静默结束而非压缩** — 评论 5。1.5.2 + vLLM 环境下接近上下文上限时陷入压缩循环，属上下文管理的核心可靠性问题。[链接](https://github.com/earendil-works/pi/issues/12076)

6. **#11114 [OPEN] codemode `only` 模式下隐藏工具被重新声明，导致 prompt-cache miss** — 评论 5，👍1。直接影响缓存命中率与成本，属 codemode 加载流程的正确性缺陷。[链接](https://github.com/earendil-works/pi/issues/11114)

7. **#12158 [OPEN] 将机器写入的状态移出 settings.json** — 评论 4，👍4。今天是点赞最高的 Issue 之一，主张把 `lastChangelogVersion` 等运行时状态拆到 `state.json`，呼应已有 `auth.json` 的做法，可减少配置被工具改写带来的混乱。[链接](https://github.com/earendil-works/pi/issues/12158)

8. **#12147 [OPEN] RPC 模式：session_start 期间的扩展对话框无法应答** — 评论 3。Pi 发出 `extension_ui_request` 后不读取响应、约 20ms 即以 0 退出，直接影响 RPC 集成方与扩展生态。[链接](https://github.com/earendil-works/pi/issues/12147)

9. **#12717 [CLOSED] `opencode-go` 模型列表与 OpenCode 官方目录漂移，且刷新无法移除模型** — 评论 2。暴露 pi.dev 模型目录的同步与删除机制缺陷，与 #12484（新增 decision 模型分类器）互为镜像。[链接](https://github.com/earendil-works/pi/issues/12717) / [#12484](https://github.com/earendil-works/pi/issues/12484)

10. **#12573 [OPEN] Bedrock 的 "Too many tokens" 限流不自动重试** — 评论 2。两种限流同为 `ThrottlingException`，但仅 "Too many requests" 触发重试，长任务在 Bedrock 上会被 token 限流打断。[链接](https://github.com/earendil-works/pi/issues/12573)

> 其他值得一提：#12317（Windows 单次 EIO/EPIPE 即 `process.exit(129)`，已关闭）、#12733（Herdr 全屏下键入卡顿 1–3 秒，已关闭）、#12510（codemode 解析错误仅给行列号，模型盲重试）、#12514（Turn Prefix Summary 上下文不足）。

## 4. 重要 PR 进展（Top 10）

1. **#12730 [OPEN] 启用 autoload 时在 `/model` 中显示未加载的 llama.cpp 模型** — 从 Hugging Face 缓存与 `--models-dir` 列出模型，首次请求时由 router 按需加载。[链接](https://github.com/earendil-works/pi/pull/12730)

2. **#12005 [OPEN] 简化 llama.cpp 安装指南** — 增加桌面应用说明与 `llama serve` 启动方式，明确默认按需加载、`--no-models-autoload` 为可选项。[链接](https://github.com/earendil-works/pi/pull/12005)

3. **#12325 [OPEN] 修复 GitHub Copilot 新启用模型在 `pi update --models` 后仍不可见** — `availableModelIds` 仅在 token 刷新时更新，模型刷新不会同步，Fixes #11006。[链接](https://github.com/earendil-works/pi/pull/12325)

4. **#12682 [OPEN] [inprogress] 修复 durable：索引字符串按纯文本存储** — 原先把索引列存为 JSON 字符串字面量（如 `"pi.tool"` 含引号），手写查询须写成 `kind = '"pi.tool"'`。[链接](https://github.com/earendil-works/pi/pull/12682)

5. **#12725 [OPEN] 关闭共享 OAuth 回调服务器时关闭残余 socket** — `close()` 仅调用 `server.close()` 且响应缺少 `connection: close`，浏览器预连接 socket 长期占用。Closes #12724。[链接](https://github.com/earendil-works/pi/pull/12725)

6. **#12728 [OPEN] 在 Input 与 `/tree` 搜索中解码 shifted 与 CSI-u 可打印键** — 补上 `decodePrintableKey()` 遗漏的两处处理器（#3436 引入）。[链接](https://github.com/earendil-works/pi/pull/12728)

7. **#12720 [OPEN] `@` 文件补全查询前为 fd 选项加 `--` 终止符** — `escapeRegex` 不转义 `-`，导致 `@-test`、`@src` 等前导连字符查询异常。Closes #12719。[链接](https://github.com/earendil-works/pi/pull/12720)

8. **#12706 [CLOSED] 为 `mcp.json` 发布 JSON Schema** — 托管于 `https://pi.dev/schemas/mcp.schema.json`，与 models/settings/keybindings/theme schema 保持一致，Closes #12563。[链接](https://github.com/earendil-works/pi/pull/12706)

9. **#12574 [CLOSED] 重试 Bedrock "Too many tokens" 限流** — 区分 token 限流与请求限流，Closes #12573。[链接](https://github.com/earendil-works/pi/pull/12574)

10. **#12708 [CLOSED] 将 prompt 排队到同 tick 内另一 prompt 已启动的运行中** — 修复两次 `prompt()` 同时触达空闲会话时第二次报 `Agent is already processing a prompt`。Fixes #12186。[链接](https://github.com/earendil-works/pi/pull/12708)

> 另：#8558（autoload 时显示 llama preset）已关闭；#11878（允许 codemode 中声明本地 tools/console）已关闭；#12721 为文档类提交。

## 5. 功能需求趋势

- **本地模型集成（llama.cpp）**：模型发现、autoload、preset 展示与文档简化形成一条完整链路（#12730、#12005、#8558）。
- **模型目录治理**：`opencode-go` 扩展目录滞后、刷新无法删除模型（#12717）；新增 decision 分类模型（#12484）；Copilot 新模型不可见（#12325）。目录同步与删除语义是共性缺口。
- **Provider 兼容与流式细节**：Google Vertex 流式工具参数 `partialArgs`/`willContinue`（#12621）、DeepSeek 中段 system 消息位置（#12658）、Bedrock 限流分类（#12573）。
- **上下文与压缩质量**：压缩循环（#12076）、Turn Prefix Summary 上下文不足（#12514）。
- **性能与终端渲染**：全屏重绘（#9549）、键入卡顿（#12733）、超链接失效（#4180）。
- **扩展与自动化集成**：RPC 模式对话框应答（#12147）、MCP prompts 支持请求（#11439，已关闭为 no-action）、`mcp.json` schema（#12706）。

## 6. 开发者关注点

- **终端稳定性**：Windows 上单次 EIO/EPIPE 即 `process.exit(129)`（#12317）、Git Bash 长 RPC 命令静默截断且 `truncated: false`（#12340），均属"静默失败"，对排障极不友好。
- **错误可诊断性**：主张统一失败元数据契约（#11071）、codemode 解析错误附带源码片段（#12510）、显式 `--prompt-template` 后缀不匹配时给出诊断（#12731），共同指向"错误信息应可直接行动"。
- **配置与状态卫生**：机器写入状态混入 `settings.json`（#12158，👍4）是点赞最高的需求之一，社区希望配置可被人类安全编辑与版本管理。
- **缓存与成本**：隐藏工具重新声明导致 prompt-cache miss（#11114），开发者已开始以缓存命中率为优化目标审视实现。
- **并发与排队语义**：同 tick 双 `prompt()` 冲突（#12708/#12186）反映 RPC 与流式调用方的排队行为需更明确。
- **响应者多为维护者与高频贡献者**：如 acmerfight 单日提交多个 TUI/ai 修复（#12720、#12725、#12728），mitsuhiko 参与 durable 存储修正，社区修复供给较活跃。

*说明：以上内容均依据所提供 GitHub 数据整理，未引入外部信息；发布日期、评论数与点赞数均按数据原样引用。*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 · 2026-12-01

## 1. 今日速览

今日发布 `v0.29.1-nightly` 夜间版，核心改动是修复 CI 中遗留 transcript 渲染器的抓取路径（改走代理、npm 镜像并启用已验证缓存）。社区侧，CI 失败机器人持续刷屏（单个失败报告评论数高达 170 条），同时 managed-agent 的拉取式调度、大 heredoc 命令导致 ACP 子进程卡死等实质问题成为讨论焦点。

---

## 2. 版本发布

**v0.29.1-nightly.20261201.1948bd1f**
- `fix(ci)`：将 legacy transcript renderer 的抓取改经代理、npm registry 镜像，并使用已验证缓存（作者 @wenshao）。
- 🔗 https://github.com/QwenLM/qwen-code/releases

---

## 3. 社区热点 Issues（10 条）

1. **#18342 Main CI 失败：E2E Tests — no test identified**（OPEN，评论 170）
   机器人报告的 E2E 失败，附带"Provisional"说明（若新 push 通过即可关闭）。评论量最高，反映 CI 噪音对社区的干扰。
   🔗 https://github.com/QwenLM/qwen-code/issues/18342

2. **#18258 Managed Agent gate 失败：HostedMonitorRunFaultGatesIT 等 +28**（OPEN，评论 88）
   Java SDK 全量测试中的托管进程故障门禁连片失败，指向 managed-agent 稳定性。
   🔗 https://github.com/QwenLM/qwen-code/issues/18258

3. **#18252 E2E 失败：cron-tools.test.ts 等 +73**（OPEN，评论 70）
   默认未注册 cron tools 等 73 项 E2E 失败，涉及定时工具链。
   🔗 https://github.com/QwenLM/qwen-code/issues/18252

4. **#18264 Qwen Code CI 失败**（CLOSED，评论 42）
   已关闭的 CI 失败报告，说明部分失败已被后续 run 覆盖。
   🔗 https://github.com/QwenLM/qwen-code/issues/18264

5. **#18514 proposal(managed-agent)：为 Hosted Harness 启用拉取式调度**（OPEN，评论 21，P2）
   提议让 Hosted Harness 通过出站 HTTP 长轮询从 Java 控制面认领可运行 Session，并广播协议能力与可用槽位。属于 managed-agent 架构层面的重要设计讨论。
   🔗 https://github.com/QwenLM/qwen-code/issues/18514

6. **#18781 Managed Agent gate 失败：SessionRecoveryInitialStateTest 等 +46**（OPEN，评论 16）
   Session 恢复初始状态相关测试失败，涉及恢复语义正确性。
   🔗 https://github.com/QwenLM/qwen-code/issues/18781

7. **#18857 bug(core)：PermissionManager 在 WASM 中反复重解析 heredoc，冻结 ACP 子进程至被 SIGKILL**（OPEN，评论 5，P2）
   在 `qwen serve`（v0.29.1、Node v26.12.1）下，单条含大 heredoc（约 18 KB）的 `run_shell_command` 会导致 ACP 子进程卡死。属真实性能/可用性缺陷，作者 @wenshao。
   🔗 https://github.com/QwenLM/qwen-code/issues/18857

8. **#14596 ci：docs_only 快车道跳过 Run Prettier，文档 PR 变绿却让 main 变红**（CLOSED，评论 5，P2）
   分类为 `docs_only` 的 PR 未真正跑 Prettier 仍报 success，导致 main 后续变红。已关闭，暴露 CI 门禁漏洞。
   🔗 https://github.com/QwenLM/qwen-code/issues/14596

9. **#18696 deflake：web-shell 生成 UI 保留实际 App/Worker @smoke**（OPEN，评论 5，P3）
   CI Failure Patrol 标记为不稳定测试并触发同 commit 重跑（重跑通过＝非确定性，否则为真 bug）。
   🔗 https://github.com/QwenLM/qwen-code/issues/18696

10. **#17787 deflake：Managed Runtime 无法获知调用结果时阻塞会话**（CLOSED，评论 4，P1）
    高优先级 flaky 测试，涉及 managed runtime 在结果不确定时阻塞会话的行为。
    🔗 https://github.com/QwenLM/qwen-code/issues/17787

---

## 4. 重要 PR 进展（10 条）

1. **#18858 feat(verify-pr)：为 trusted-shared-kernel 轮次新增宿主编排 bwrap 后端**（@wenshao）
   在 Linux 上为 `/verify-pr` 增加可选的 Bubblewrap 轻量沙箱后端，与现有容器后端并存。
   🔗 https://github.com/QwenLM/qwen-code/pull/18858

2. **#18866 feat(review)：新增 Linux bwrap 回退后端与两阶段离线安装加固**（@wenshao）
   为 `/review` 的可信共享内核执行提供 bwrap 回退，并用两阶段离线生命周期脚本加固依赖安装。
   🔗 https://github.com/QwenLM/qwen-code/pull/18866

3. **#18863 fix(ci)：加固 verify 通道的环境白名单、/tmp 隔离与代理 staging**（@wenshao）
   收紧非特权安装/构建步骤的环境隔离，防范恶意生命周期脚本。
   🔗 https://github.com/QwenLM/qwen-code/pull/18863

4. **#14985 fix(daemon)：分离 ACP 启动预算并限定恢复等待**（@ZedingZhang）
   为 ACP 进程创建与 initialize 握手分别设置超时预算，配对总时长受限，避免启动阶段互相挤占。
   🔗 https://github.com/QwenLM/qwen-code/pull/14985

5. **#18883 fix(serve)：保留 parked 结果并停止整批接管**（@yiliang114）
   接管取消时不再对整批 pending 执行施加单一 30 秒截止，已结算执行从 broker 响应恢复原结果。
   🔗 https://github.com/QwenLM/qwen-code/pull/18883

6. **#18878 fix(managed-agent)：解除 MySQL CI 单测阶段阻塞**（@doudouOUC）
   直接针对前述 Managed Agent MySQL 门禁失败的修复。
   🔗 https://github.com/QwenLM/qwen-code/pull/18878

7. **#18870 feat(managed-agent)：派生 channel 凭据并路由 pull-only 侧查询与客户端文件（P5.3）**（CLOSED，@doudouOUC）
   实现 zero-Push 发布设计 #18819 的 P5.3：holder-channel body 凭据、pull-only 侧查询与客户端文件路由。
   🔗 https://github.com/QwenLM/qwen-code/pull/18870

8. **#18868 fix(cli)：会话标题长度按 Unicode 码点计数**（@Anurag1428）
   修复 #18867：改用码点而非 UTF-16 码元计数，避免 BMP 外字符（如 U+20BB7）被误算两位。
   🔗 https://github.com/QwenLM/qwen-code/pull/18868

9. **#18855 feat(scheduled-tasks)：支持多个 Channel 投递目标**（@jkxiao）
   Web Shell 中持久会话的定时任务最多可选 16 个 Channel 实例，每个实例一个目的地。
   🔗 https://github.com/QwenLM/qwen-code/pull/18855

10. **#18864 ci(harness)：为 Harness 与 qwen PR 提供 lite CI 与一票批准门禁**（@sorrycc）
    限定在 `packages/harness`、`packages/qwen` 的 PR 走轻量 CI 路径，并设单一批准合并规则与指定 owner。
    🔗 https://github.com/QwenLM/qwen-code/pull/18864

---

## 5. 功能需求趋势

- **Managed Agent 架构演进**：拉取式调度（#18514）、zero-Push 发布（#18819/#18870）、共享外部工作区退役（#18881）构成当前最活跃的方向，聚焦 Hosted Harness 与控制面的解耦。
- **沙箱与执行安全**：`/verify-pr`、`/review` 新增 bwrap 后端及 CI 环境白名单加固（#18858、#18866、#18863），显示对不可信代码执行的重视。
- **CI/测试可靠性**：大量 deflake、CI 失败机器人报告与 docs_only 门禁漏洞（#14596），是社区最密集的议题类别。
- **国际化与 CJK 友好**：会话标题按码点计数（#18868）、CJK 上下文告警准确性（#14982），体现非英文用户诉求。
- **定时任务与多通道投递**：scheduled-tasks 支持多 Channel 目标（#18855）。

---

## 6. 开发者关注点

- **CI 噪音与信噪比**：机器人 CI 失败报告占据评论量前列（170、88、70 条），且多为"Provisional/可能已覆盖"，维护者与社区被大量重复报告牵扯。
- **managed-agent 稳定性**：MySQL 门禁、Session 恢复、托管运行时结果不确定时阻塞会话（P1）等连片失败，是当前最大质量风险。
- **真实性能缺陷**：大 heredoc 命令导致 WASM 中 PermissionManager 反复重解析并冻结 ACP 子进程（#18857），影响 `qwen serve` 可用性。
- **CI 门禁有效性**：docs_only 快车道跳过 Prettier 仍报绿，反映分类式 CI 存在合规盲点。
- **测试非确定性治理**：CI Failure Patrol 的固定判定逻辑（重跑通过＝flaky，否则为真 bug）已成为日常流程的一部分，flaky 测试清理是高频需求。

> 说明：以上内容均基于本次提供的 GitHub Releases、Issues、PR 数据整理，未补充外部信息。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报（2026-12-01）

> **数据说明**：本次可用素材共包含 4 条 Issue 与 15 条 PR（PR 列表按评论数取前 15）。所有 Issue 的 👍 数均为 0，PR 评论数在数据中记为 `undefined`，因此下文的“社区反应”仅基于评论数量与标签状态，不对热度做主观放大。

---

## 1. 今日速览

今日无新版本发布，焦点集中在 v0.10.3 的发布验收与遗留阻塞项：TUI 会话“中途重根”问题（#7142）已关闭，但其事故证据仍标记为未完结；`auth chatgpt` 在浏览器登录成功后仍校验失败（#7203）持续有讨论。PR 侧当日有大量外部贡献者提交集中合并，主要围绕 TUI 状态栏偏好、Runtime SDK 的 SSE/取消语义，以及 Telegram/飞书/企微桥接的渲染与投递正确性。此外，一条夜间安全扫描 Issue（#7626）暴露了安全告警清单无法读取的配置缺口。

---

## 2. 版本发布

过去 24 小时无新 Release，本节省略。

---

## 3. 社区热点 Issues

> 素材中过去 24 小时更新的 Issue 仅 4 条，无法凑足 10 条，以下为全部条目，并标注其价值权重。

**① #7203 [OPEN] `auth chatgpt` 登录成功但令牌校验失败（v0.10.3，Windows）**
- 作者 onicli，创建 2026-11-03，更新 2026-11-30，8 条评论，为当前讨论最活跃的 Issue。
- 现象：`codewhale auth chatgpt` 完成浏览器登录后报 `ChatGPT token signature or identity claims failed verification`；随后 `codewhale auth status --provider openai-codex` 仍报告异常状态。
- 重要性：直接阻断 OpenAI/Codex 提供方的认证链路，属用户上手即撞墙的问题；跨 0.10.2 与 0.10.3 复现，且限定 Windows。
- 链接：codewhale-hq/Codewhale Issue #7203

**② #7142 [CLOSED] TUI 活动消息窗口可在会话中途重根**
- 标签：`bug`、`release-blocker`、`v0.10.3`；作者 vanderberghenry-oss，创建 2026-10-29，更新 2026-12-01，6 条评论。
- 现象：重根后早期轮次不可达，且没有接缝摘要（seam summary）、没有生命周期事件。
- 状态细节：正文标注“source fixes landed; incident evidence open”，并列出已验证的自动 off 恢复保护提交 `7b54e7f572` 与原 PR #7180 合并 `00226bbfbb8`。
- 重要性：虽已关闭，但作为发布阻塞项，其“事故证据未闭环”意味着验收尚未完全收口，值得跟踪后续。
- 链接：codewhale-hq/Codewhale Issue #7142

**③ #7433 [OPEN] 提案：agent 工作前的维护者闸门 + 工作后的回归阶段**
- 标签：`bug`、`enhancement`、`area:tui`、`area:mcp`、`area:core`、`area:state`；作者 7jrxt42BxFZo4iAnN4CX，创建 2026-11-20，更新 2026-12-01，4 条评论。
- 内容：提出为行为变更建立协议，作者已核查开放与关闭 Issue 中无重复，最接近的是已关闭的 #6541、#6506 以及触发本提案的 #7432；落点在 `CONTRIBUTING` 文档。
- 重要性：这是流程/治理层面的提案，涉及 agent 改动如何被把关与回归，对项目协作质量影响面大，且横跨 core/state/mcp/tui 多个领域标签。
- 链接：codewhale-hq/Codewhale Issue #7433

**④ #7626 [OPEN] 2026-12-01 安全扫描：告警清单不可读**
- 标签：`area:install`、`area:state`、`accessibility`；作者为 `devin-ai-integration[bot]`，创建与更新均为 2026-12-01，0 条评论。
- 内容：夜间安全扫描无法读取 GitHub 告警清单——`GITHUB_CODEWHALE_SECURITY_PAT` 未配置，默认集成令牌在两个告警端点均返回 HTTP 403；正文以表格给出告警、分类、处置与证据。
- 重要性：并非代码缺陷而是安全观测能力的缺口，意味着依赖告警的自动化巡检当前处于“盲区”，需要尽快补齐凭据配置。
- 链接：codewhale-hq/Codewhale Issue #7626

---

## 4. 重要 PR 进展

> 素材共 15 条 PR。绝大多数由外部贡献者 NieZhuZhu 在同日提交并已关闭，呈现“集中清扫小缺陷”的特征；仅 #7639、#7617 保持 OPEN。以下按影响面选取 10 条。

**① #7639 [OPEN] fix(wecom)：观察超时时完成已开启的预览**
- 作者 NieZhuZhu，标签 `bug`、`contributor:external`。
- 问题：企微已展示部分轮次内容后观察超时，桥接把超时通知作为独立回复发出，而原预览仍在等待结束帧。改法：将累积回复透传下去以收尾。
- 链接：codewhale-hq/Codewhale PR #7639

**② #7638 [CLOSED] fix(runtime-sdk)：采用最后一个 SSE 事件与有效 ID**
- 标签 `bug`、`area:runtime-api`、`contributor:external`。
- 问题：SSE 帧重复 `event`/`id` 字段时，旧逻辑取首值，可能让 Fleet 事件带回更早的状态与重放游标；现在改用最后一个 `event` 与最后一个有效 `id`，并忽略特定 ID。
- 链接：codewhale-hq/Codewhale PR #7638

**③ #7631 [CLOSED] fix(runtime-sdk)：允许取消空闲的 Fleet 事件流**
- 标签 `bug`、`area:runtime-api`、`contributor:external`。
- 内容：`fleetEvents` 新增可选 `AbortSignal` 并透传给请求，复用与其它路径一致的取消机制，解决等待下一事件时无法中止请求的问题。
- 链接：codewhale-hq/Codewhale PR #7631

**④ #7635 [CLOSED] fix(tui)：切换 provider 时保留状态栏偏好**
- 标签 `bug`、`area:tui`、`contributor:external`。
- 问题：`/statusline` 选择器在当前 provider 无余额 API 时会隐藏 Account balance，而从此状态保存会把该项从共享偏好中删除；修复为对隐藏项保留既有选择。
- 链接：codewhale-hq/Codewhale PR #7635

**⑤ #7630 [CLOSED] fix(tui)：已保存 fleet 的模型过滤器接受粘贴输入**
- 标签 `bug`、`area:tui`、`contributor:external`。
- 内容：`/fleet setup` 中已保存团队的协调者（`o`）与成员（`e`）行内模型过滤器原先丢弃括号粘贴内容，现与新建团队选择器一致地接受粘贴并做单行处理。
- 链接：codewhale-hq/Codewhale PR #7630

**⑥ #7617 [OPEN] fix(engine)：为被迁移的状态根重根委派存储切换**
- 作者 SparkofSpike，标签 `bug`、`area:tools`、`contributor:external`。
- 问题：用户通过链接迁移状态根后，委派子代理存储无法接入，导致会话切换中止并报“Engine 会话不再匹配”；修复点在 `ensure_subagent_store_cutover`。与已关闭的 #7142 同属“重根”主题。
- 链接：codewhale-hq/Codewhale PR #7617

**⑦ #7620 [CLOSED] fix(feishu)：确认消息投递后再视为已发送**
- 标签 `bug`、`contributor:external`。
- 内容：飞书桥接在计入“已发送”前先检查 API 返回；非零返回码走既有的聊天消息兜底，兜底再失败则上报投递错误。
- 链接：codewhale-hq/Codewhale PR #7620

**⑧ #7627 [CLOSED] fix(bridge)：接受前缀后的多行群组提示**
- 标签 `bug`、`contributor:external`。
- 问题：企微群中把 `/ds` 单独放一行会导致整条消息被丢弃，前缀后跟制表符同样如此；共享桥接解析器改为在前缀后接受空白，同时保留多行消息其余内容。
- 链接：codewhale-hq/Codewhale PR #7627

**⑨ #7632 [CLOSED] fix(bridge)：多选问答接受具名选项**
- 标签 `bug`、`contributor:external`。
- 问题：文档告知用户可用文字作答，但对含 `Inspect files`、`List tests` 的多选题，`/answer Inspect files, List tests` 会重复提问而非同时选中；现修复为可解析具名选项。
- 链接：codewhale-hq/Codewhale PR #7632

**⑩ #7633 [CLOSED] fix(web)：兼容缺少新 Abort API 的浏览器修复文档搜索**
- 标签 `area:web`、`contributor:external`。
- 问题：仅有 `AbortController`、缺少 `AbortSignal.any`/`AbortSignal.timeout` 的浏览器上完整搜索索引加载失败；现改用请求自身的 controller 同时承担取消与 8 秒超时。
- 链接：codewhale-hq/Codewhale PR #7633

**补充（同批高价值小修）**
- #7634：Telegram 桥接在内联代码中保留 Markdown 链接示例，代码外的链接仍渲染为 Telegram 链接。
- #7637：Telegram 代码块内三反引号提前闭合/被剥离的问题，两条渲染路径均修正。
- #7636：文档修正——飞书与企微群前缀应为 `/ds` 而非 `/cw`（README 与实际 `groupPrefix` 默认值不符）。
- #7628 / #7629：官网复制反馈在切换安装方式时复位；切换语言时保留当前查询串与锚点（如 `/en/install?...#install-cargo` 到 `/zh/install`）。
- 链接：#7634、#7637、#7636、#7628、#7629（均为 codewhale-hq/Codewhale PR 编号）

---

## 5. 功能需求趋势

基于本次素材，社区关注方向可归纳为：

1. **多聊天平台桥接的健壮性**：Telegram、飞书、企微相关修复占据 PR 大头（#7634/#7636/#7637/#7620/#7627/#7632/#7639），集中在渲染保真（代码块、内联代码中的链接）、投递确认、群组前缀与多行输入、具名选项作答。
2. **会话/状态一致性**：“重根（re-root）”是重复出现的主题——TUI 活动消息窗口重根（#7142）与迁移状态根后子代理存储切换失败（#7617），指向状态根迁移与多代理委派的边界场景。
3. **Runtime API 的事件流语义**：SSE 重复字段取值（#7638）与空闲流可取消（#7631），反映 Fleet 事件消费方对正确性与可中止性的需求。
4. **TUI 交互细节**：状态栏跨 provider 的偏好保持（#7635）、fleet 过滤器粘贴支持（#7630），属高频日常操作体验。
5. **认证提供方接入**：ChatGPT/Codex 认证校验失败（#7203），属新模型/提供方接入链路上的阻塞点。
6. **供给流程与安全观测**：维护者闸门与回归阶段提案（#7433）、安全扫描凭据缺口（#7626），体现从“修 bug”向“控质量、保观测”的延伸。

> 说明：本次素材中未出现明确的 IDE 集成、性能优化或新模型支持的 Issue/PR，故不作推断。

---

## 6. 开发者关注点

- **认证链路是上手第一道坎**：#7203 在 Windows 上跨 0.10.2/0.10.3 复现，登录成功但令牌签名/身份声明校验失败，社区已积累 8 条评论，是当前最需要回应的用户痛点。
- **发布阻塞项的闭环标准**：#7142 虽已关闭，但“源码修复已落地、事故证据仍开放”的表述说明维护者对 release-blocker 有明确的验收要求，开发者会关注证据何时补齐。
- **外部贡献者集中提交带来的一致性问题**：同日多条桥接修复（#7636 尤其明显）显示文档与实际配置（`/cw` 与 `/ds`）存在漂移，提示需要文档与代码默认值的对齐机制。
- **行为变更缺少协议**：#7433 直指“没有 Issue 覆盖行为变更协议”，开发者希望有前置维护者闸门与后置回归阶段，降低 agent 改动带来的回归风险。
- **自动化巡检的凭据治理**：#7626 显示 `GITHUB_CODEWHALE_SECURITY_PAT` 未配置、默认令牌在两个告警端点均 403，安全扫描实际处于失效状态，属于需要运维侧立即处理的基础设施问题。
- **状态/存储边界的隐蔽缺陷**：#7142 与 #7617 都发生在“根被移动/切换”之后，且 #7617 的报错表现为“Engine 会话不再匹配”，这类症状对用户不透明，建议补充可诊断的生命周期事件与接缝摘要（与 #7142 缺失项一致）。

---

*本期共引用 4 条 Issue、15 条 PR（其中 10 条展开说明），全部信息均来自给定 GitHub 数据。*

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*