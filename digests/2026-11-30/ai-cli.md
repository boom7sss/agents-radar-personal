# AI CLI 工具社区动态日报 2026-11-30

> 生成时间: 2026-11-30 23:26 UTC | 覆盖工具: 9 个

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

# AI CLI 工具社区横向对比分析 · 2026-11-30

## 1. 生态全景

当前 AI CLI 工具整体已从"能否跑通"进入"跑得稳、看得清、管得住"的阶段：TUI 渲染、会话持久化、沙箱与 MCP 认证等基础可靠性问题成为各社区最集中的摩擦点。MCP 生态成熟度是本月共同主线，诉求已从"能否连上"转向"连接是否稳定、最小权限、可观测"。多个工具出现"界面报成功、实际未生效"的静默失败型缺陷，正在侵蚀开发者信任。与此同时，内部重构节奏加快（OpenCode、Pi、Qwen Code 的 SDK/托管代理改动），跨平台（尤其 Windows/Wayland）体验仍是普遍短板。

## 2. 各工具活跃度对比

> 说明：以下为各摘要中明确列出的数量，未列出的部分标注为"—"，不作推测。

| 工具 | Release 情况 | 热点 Issues（摘要列出） | PR 进展（摘要列出） | 备注 |
|---|---|---|---|---|
| Claude Code | v2.1.333 | 列 10 条，最高 #22711（22 评论） | 4 条（仅 2 条有实质内容） | PR 量少，多为维护脚本 |
| OpenAI Codex | rust-v0.174.0-alpha.10（仅版本号） | 列 10 条，最高 #9203（509 👍） | 10 条（均 copyberry[bot]，CLOSED） | PR 全为机器人提交 |
| Gemini CLI | v0.73.0-nightly | 列 10 条，最高 #22323（14 评论） | 10 条 | 多条 p1 级 Agent 问题待复测 |
| GitHub Copilot CLI | 无 | 列 10 条，最高 #1481（28 评论/19👍） | **0 条（无 PR 更新）** | 今日多 MCP OAuth 问题闭环 |
| Kimi Code CLI | — | — | — | **过去 24 小时无活动** |
| OpenCode | 无 | 列 10 条，最高 #59387（427 评论） | 10 条 | 免费额度主帖评论量全场最高 |
| Pi | 无 | 列 10 条，最高 #10953（13 评论） | 10 条 | 大量 Issue/PR 集中结案 |
| Qwen Code | 无 | 列 10 条，最高 #18342（129 评论） | 10 条 | CI bot 告警占据榜首 |
| DeepSeek TUI | 无 | 列 10 条，最高 #6011（15 评论） | 10 条 | 多为文档/粘贴修复 |

**观察**：OpenAI Codex 的 #9203（509👍）、#2998（245👍）显示更高的单帖共鸣度；OpenCode 的 #59387（427 评论）反映免费层情绪集中；Qwen Code 的 129 条评论 CI 告警则属维护噪音而非用户诉求。

## 3. 共同关注的功能方向

**① 可观测性与成本归因（覆盖 Claude Code、Codex、Gemini CLI、Copilot CLI、OpenCode、DeepSeek TUI）**
- Codex：PR #64804 记录模型归属，#62442 用量明细缺失
- Copilot CLI：#5622 OTel 子代理 span 丢失 usage、上报父模型名
- DeepSeek TUI：#6315、#7578、#7564 指标无数据与缓存命中率、#6011 会话后不可复盘
- Gemini CLI：#22598 子代理轨迹共享、#22323 假成功掩盖中断

**② MCP 稳定性与精细控制（覆盖 Claude Code、Codex、Gemini CLI、Copilot CLI、OpenCode、Qwen Code、DeepSeek TUI）**
- Copilot CLI：OAuth 凭证未附加、issuer 尾斜杠/路径段不匹配集中出现
- OpenCode：#65932 无头模式约 10% 会话未注册 MCP
- Gemini CLI：PR #30554 structuredContent、#30504 协议版本转发
- Claude Code：#108553 按 server 配置启动等待与延迟加载

**③ 安全边界与破坏性操作约束（覆盖 Gemini CLI、OpenCode、Copilot CLI、DeepSeek TUI）**
- OpenCode：#56319、#59788 两起删除事故；#59339 doom_loop 无断言
- Copilot CLI：#5615 沙箱配置静默失效、hook fail open
- DeepSeek TUI：#7575、#7576 bash/MCP 绕过路径规则、钩子不拦截子代理
- Gemini CLI：#22672 抑制 `git reset`/`--force` 等危险命令

**④ 会话可回滚与持久化（覆盖 Codex、Claude Code、OpenCode、Pi）**
- Codex：#9203 `/undo`（509👍）
- Claude Code：#89512 会话从 `/resume` 消失
- OpenCode：#66824 Esc 中断删除多条历史消息
- Pi：#12317、#12701 终端丢失时会话清理

**⑤ 跨平台（Windows/Wayland）体验（覆盖几乎所有工具）**
- Gemini CLI：#21983 Wayland、#30390 Windows 路径空格
- Pi：#12340、#12317、#11854 Windows Git Bash 截断与进程树
- Claude Code：#98725 Linux/Wayland fd 泄漏
- Copilot CLI：#5571 GHE.com 登录下更新器失败
- Codex：Windows Computer Use（#57101、#49383）与 macOS 沙箱（#62967）

## 4. 差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 技术路线特征 |
|---|---|---|---|
| **Claude Code** | `/code-review`、多 agent 工作流、Gateway 额度控制 | 企业/团队开发者 | 本地评审规则化（REVIEW.md），网关层计量；治理靠 sweep 脚本自动化 |
| **OpenAI Codex** | Guardian 安全评审、Computer Use、IDE 集成 | 付费订阅用户、桌面自动化 | Guardian V3 影子评审生命周期管理；TUI 配置覆盖语义修复密集 |
| **Gemini CLI** | Agent 子系统（子代理/浏览器代理）、AST 感知工具链 | 开源贡献者、Gemini 生态 | 事件驱动 Agent loop，nightly 高频迭代；MCP 协议深度集成 |
| **GitHub Copilot CLI** | MCP 生态打通（Workspace/Slack）、企业登录 | GitHub 企业用户 | 严格实现 OAuth 规范；向可定制终端界面演进（主题需求） |
| **OpenCode** | `@opencode/ai` SDK、Code Mode、多提供商 | 开发者/平台集成方 | Effect 服务架构收敛；V1→V2 迁移，破坏性变更较多 |
| **Pi** | 多模型兼容、codemode、配置可脚本化 | 个人开发者、竞品迁移用户 | 轻量、配置洁癖（schema 化）、Windows 一等公民诉求 |
| **Qwen Code** | Managed Agent / Hosted Harness、Java 控制面 | 企业托管场景 | 拉取式调度、外部 Workspace；CI 门禁驱动开发 |
| **DeepSeek TUI** | 指标可观测性、TUI 输入兼容、中文文档 | 中文用户、成本敏感用户 | 重审计日志（audit.log）、文档本地化投入大 |
| **Kimi Code CLI** | — | — | 本日无活动，信息不足 |

**技术路线分野**：Claude Code/Codex 走"闭源产品+企业治理"路线；Gemini CLI/OpenCode/Pi 走"开源快速迭代+SDK 化"路线；Qwen Code 明确押注托管代理基础设施；DeepSeek TUI 以可观测性与中文本地化为差异化点。

## 5. 社区热度与成熟度

**高活跃 / 快速迭代（问题多但闭环快）**
- **OpenCode**：免费层主帖 427 评论为全场最高，PR 由单一维护者连续提交（#67416–#67427），SDK 重构高速推进。成熟度中等偏上，但 V2 迁移期破坏性变更带来排障成本。
- **Qwen Code**：CI 告警 129 评论虽属噪音，但 Issue/PR 双向联动密集（#18514/#18114/#18777），托管代理建设活跃。处于基础设施构建期。

**成熟稳定 / 治理挑战**
- **Claude Code**：基础交互缺陷（#92678 scrollback）积压数月未修，PR 量极少（仅 4 条），仓库治理透明度受质疑（#79523）。社区活跃但修复响应偏慢。
- **OpenAI Codex**：单帖共鸣度高（#9203 509👍），但 PR 全为机器人提交且 CLOSED，用户问题（#10601 跨年未闭环）显示开放问题长期化。
- **GitHub Copilot CLI**：今日无 PR，但多个 MCP OAuth 问题集中关闭，说明维护者在批量攻坚认证链路。成熟度较高但更新节奏偏缓。

**稳步维护 / 集中清理**
- **Pi**：Issue/PR 大量集中结案，Windows 问题成组修复（#12340→#12369/#12707），并获"从 Claude Code 迁移体验良好"正面口碑，处于健康维护期。
- **Gemini CLI**：nightly 高频，但多条 p1 Agent 问题待复测，Agent 子系统可靠性是短板。
- **DeepSeek TUI**：机器人健康摘要上线，但安全扫描因 PAT 未配置无法读取告警，基础设施待补。

**无活动**：Kimi Code CLI 过去 24 小时无动态，信息不足以评估。

## 6. 值得关注的趋势信号

**① "静默失败"成为信任头号杀手**
Copilot CLI（OAuth 成功但请求不带凭证）、OpenCode（Esc 删消息无提示、MCP 未注册）、Pi（长命令截断返回 exitCode 0）、Gemini CLI（未分析即报 success）——多个工具出现"无报错、无日志、无提示"的行为。**对开发者参考**：选型时应优先验证工具的失败反馈机制，而非仅看成功路径。

**② 安全默认值从 fail-open 向 fail-closed 迁移**
Copilot CLI #5615（hook 失败放行）、DeepSeek TUI #7576（`never` 策略不生效）、Claude Code #110943（提示注入告警缺失）——社区正要求安全机制在异常时默认拒绝。**参考**：依赖 hook 做安全门禁的团队需主动审查当前默认行为。

**③ MCP 进入"第二波"——协议细节与最小权限**
诉求从连通性转向 issuer URL 规范化、token 轮换、structuredContent 保留、per-agent 工具传递、最小权限（Slack 过度申请）。**参考**：自建 MCP server 时需严格实现 OAuth 规范，并关注各工具对 2025-06-18 协议的支持差异。

**④ 成本可观测性成为刚需**
DeepSeek TUI #7564（压缩缓存命中率低）、Codex #64804（模型归属缺失）、Copilot CLI #5622（OTel usage 丢失）——用量归因失真直接影响长任务与多代理场景的可行性与付费信任。

**⑤ 上下文压缩与缓存效率是成本核心**
Copilot CLI #5607（30–40% 窗口即压缩）、Pi #12644（compaction 未利用 prompt cache）、DeepSeek TUI #7564——压缩策略与缓存复用成为长会话成本的关键变量，值得在选型压测中重点评估。

**⑥ Windows/Wayland 是普遍的一等公民短板**
几乎所有工具都有 Windows 专属问题（路径、进程树、终端错误）与 Wayland 兼容问题，说明跨平台一致性仍是行业级未解难题。

**⑦ 从竞品迁移的口碑信号初现**
Pi #11226 明确记录用户从 Claude Code 迁移后体验改善——工具间切换成本正在降低，社区口碑可能成为下一阶段竞争的重要因素。

---

*注：本报告所有数据均来自所提供摘要，评论数、点赞数为摘要原文记录，未做额外推断或补全。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告（数据截止 2026-11-30）

> 数据说明：PR 列表的评论数在原始数据中均为 `undefined`，无法据此排序；以下排行按 Issues/PR 的讨论热度与实际问题覆盖面推断，状态均以原文为准。

---

## 1. 热门 Skills 排行

1. **skill-creator 修复系列**（#1298、#1681、#1997）
   功能：修复 Skill 创建与评估工具链，包括 trigger 评估隔离、Windows 兼容、独立运行 `package_skill.py`、YAML frontmatter 解析。
   热点：评估工具误报/漏报，以及元数据解析与 `SKILL.md` 不一致。
   状态：OPEN
   链接：https://github.com/anthropics/skills/pull/1298 ｜ https://github.com/anthropics/skills/pull/1681 ｜ https://github.com/anthropics/skills/pull/1997

2. **mcp-builder 兼容修复**（#1742）
   功能：适配 `mcp>=2.0.0` 的 `streamable_http_client` 重命名，以及 `create_mcp_http_client`/自定义 header 配置。
   热点：MCP 2.x 迁移导致官方 Skill 失效。
   状态：OPEN
   链接：https://github.com/anthropics/skills/pull/1742

3. **webapp-testing 修复组**（#1980、#1976）
   功能：移除 `with_server.py` 的 `shell=True`；修正 `element_discovery.py` 对 textarea/select 的报告。
   热点：安全问题（命令注入）与元素识别准确性。
   状态：OPEN
   链接：https://github.com/anthropics/skills/pull/1980 ｜ https://github.com/anthropics/skills/pull/1976

4. **docx 正确性修复**（#1792、#1734）
   功能：LibreOffice 超时报错并校验输出；检测孤立批注。
   热点：静默失败——脚本报成功但产物无效。
   状态：OPEN
   链接：https://github.com/anthropics/skills/pull/1792 ｜ https://github.com/anthropics/skills/pull/1734

5. **xlsx 外部链接检测修复**（#2019）
   功能：解析工作表级 defined names 与别名，减少 `external_links_at_risk` 的假阴性。
   状态：OPEN
   链接：https://github.com/anthropics/skills/pull/2019

6. **pyxel 复古游戏开发 Skill**（#525）
   功能：Python 复古游戏的实现、无头输入驱动运行、逐帧检查。
   热点：持续更新至 2026-11，属长在线提案。
   状态：OPEN
   链接：https://github.com/anthropics/skills/pull/525

7. **document-typography 排版质量控制**（#514）
   功能：避免孤字换行、孤行段落、编号错位。
   热点：AI 生成文档的排版细节。
   状态：OPEN
   链接：https://github.com/anthropics/skills/pull/514

8. **md2video-audio**（#1703）与 **proofcore-contract-auditor**（#1771）
   功能：Markdown 直出带配音 MP4；Solidity/Rust 合约静态分析并锚定审计证明。
   热点：零成本内容生产、Web3 审计类垂直 Skill。
   状态：OPEN
   链接：https://github.com/anthropics/skills/pull/1703 ｜ https://github.com/anthropics/skills/pull/1771

---

## 2. 社区需求趋势

- **安全与信任边界**：#492（46 评论）社区 Skill 冒用 `anthropic/` 命名空间，是最热的 Issue；#1980 亦属安全类修复。
- **Skill 评估与质量保障**：#556（0% trigger rate）、#1352（并行 worker 交叉匹配导致假阴性）、#1385（推理质量门禁流水线）、#202（skill-creator 应写成可执行指令而非文档）——需求集中在“如何可靠验证 Skill 是否被触发、是否达标”。
- **上下文与 Token 效率**：#1487（claude-api 一次注入约 156k tokens）、#1329（compact-memory 符号化压缩 agent 状态）、#2064（description 缺“何时使用”）——关注 Skill 元数据与注入体积。
- **组织协作与分发**：#228（组织内共享 Skill 库，17 评论）、#189（两个插件内容重复）、#62（Skill 丢失）——需求指向共享、去重与稳定性。
- **文档技能正确性**：#2018（docx `merge_runs.py` 写出非法 XML）、#1868（渐变背景 bottom_color 插值 off-by-one）——文档/创作类 Skill 的产物校验。
- **治理类方向**：#412（agent-governance，已关闭）提出策略执行、威胁检测、审计追踪。

---

## 3. 高潜力待合并 Skills

按“问题明确、修复范围小、已有对应 Issue”判断近期落地概率：

| PR | 内容 | 关联 Issue | 状态 |
|---|---|---|---|
| #1975 | pptx `thumbnail.py` 提前拒绝 `--cols<1` | Fixes #1809 | OPEN |
| #1976 | webapp-testing textarea/select 报告修正 | Fixes #1891 | OPEN |
| #1977 | algorithmic-art `wrapAround()` 取模修正 | Fixes #1897 | OPEN |
| #2019 | xlsx 工作表级 defined names 解析 | Fixes #2013 | OPEN |
| #1792 | docx LibreOffice 超时报错并校验 | — | OPEN |
| #1742 | mcp-builder 适配 mcp>=2 | Fixes #1668 | OPEN |
| #1730 | claude-api 修复 3 个 404 文档链接 | — | OPEN |
| #2108 | README 澄清文档 Skills 快照与同步关系 | — | OPEN |

共同特征：单点缺陷、修复边界清晰、多由同一作者成组提交（如 gerardrecinto 的 #1975/#1976/#1977）。

---

## 4. Skills 生态洞察

**社区最集中的诉求是“可信与可用”：一方面修复官方 Skill 的静默失败、兼容性与上下文开销，另一方面解决 Skill 评估失真与命名空间冒用带来的信任问题——新增 Skill 的呼声反而低于对既有 Skill 质量的打磨。**

---

# Claude Code 社区动态日报 · 2026-11-30

## 1. 今日速览

今日发布 v2.1.333，`/code-review` 新增了 `REVIEW.md` 支持，工作流中的多 agent 可以单独停止，网关新增了额度上限错误码。社区侧最突出的矛盾有两点：一是 TUI 在长响应流式输出时，滚动和回滚缓冲区（scrollback）存在缺陷，而且该问题已积压数月；二是桌面端在 macOS 和 Linux 上的打包、安全与资源泄漏问题集中出现。PR 方面主要是一批子仓库维护脚本的修复，例如 sweep 和自动关闭重复项。

---

## 2. 版本发布

**v2.1.333**
- `/code-review` 支持 `REVIEW.md`：本地评审会按照仓库默认分支根目录下的 `REVIEW.md` 执行规则。
- 工作流中支持停止单个运行中的 agent，其余 agent 继续执行。
- Gateway 新增 `error.details.error_code: spend_limit_rea...`（原文截断），用于区分额度上限类错误。

链接：https://github.com/anthropics/claude-code/releases

---

## 3. 社区热点 Issues（按关注度与影响面挑选）

1. **#22711 [OPEN] 后台任务输出文件不可访问**（评论 22，👍3）
   这是今日评论数最多的问题。后台任务的输出文件无法读取，直接影响长任务排查与产物获取，属 macOS TUI 高复现缺陷。
   https://github.com/anthropics/claude-code/issues/22711

2. **#92678 [OPEN] 长响应流式输出时无法向上滚动**（评论 8，👍8）
   今日点赞最高。实时帧超出视口后重绘会重置屏幕，滚动体验被破坏；与 #95845 属同一类 scrollback 缺陷，是 TUI 的核心体验问题。
   https://github.com/anthropics/claude-code/issues/92678

3. **#91447 [OPEN] macOS 报 "Malicious Script Blocked" 并终止 Claude**（评论 12）
   涉及 `area:packaging`、`area:security`，可能影响安装与分发信任链，属高风险问题。
   https://github.com/anthropics/claude-code/issues/91447

4. **#98725 [OPEN] Linux/Wayland 下 Desktop 渲染进程泄漏 `/dev/shm` 文件描述符**（评论 9）
   泄漏累积至 1024 上限后窗口冻结（约 7–25 小时使用后），是 Linux 桌面长期稳定性问题。
   https://github.com/anthropics/claude-code/issues/98725

5. **#110943 [OPEN] Claude 5.5 模型的系统提示缺少提示注入告警语句**（评论 3）
   涉及 `area:model`、`area:security`，报告者已定位二进制中的原文对照，属安全提示一致性问题，值得优先核实。
   https://github.com/anthropics/claude-code/issues/110943

6. **#79523 [OPEN] Issue 被标为重复但未引用原 Issue**（评论 14，👍5）
   直接影响社区协作与问题追踪的可追溯性，是仓库治理层面的痛点。
   https://github.com/anthropics/claude-code/issues/79523

7. **#89512 [OPEN] 本地 JSONL 仍存在但会话从 `/resume` 列表消失**（评论 2，👍1）
   会话恢复是高频工作流，数据“在盘却不可见”会引发对持久化可靠性的担忧。
   https://github.com/anthropics/claude-code/issues/89512

8. **#106538 [OPEN] Desktop 浏览器面板无法通过 Cloudflare 托管验证**（评论 8）
   UA 与内置 Chrome 版本差异导致回退到人工 Turnstile，影响网页自动化与验证场景。
   https://github.com/anthropics/claude-code/issues/106538

9. **#97664 [OPEN] Routine 运行中 Claude Docs 加载失败**（评论 3，👍2）
   影响 `area:routines` 与 Web 端自动化任务的可执行性。
   https://github.com/anthropics/claude-code/issues/97664

10. **#108553 [OPEN] MCP 按 server 配置“启动时等待指令”，与 alwaysLoad 解耦**（评论 2，👍1）
    体现 MCP 生态对更细粒度启动策略的需求：规则首轮生效、工具保持延迟加载。
    https://github.com/anthropics/claude-code/issues/108553

> 另有若干 `stale` 标记的 Issue 于今日关闭（#65396、#95837、#77708、#102528、#100092、#102285、#95845），内容涉及桌面端状态不同步、cost 统计不一致、hook 权限未强制执行等，可作为历史遗留问题的清理信号。

---

## 4. 重要 PR 进展

本次过去 24 小时内更新的 PR 仅 4 条，且多为仓库维护脚本相关，按信息量列出：

1. **#112684 [CLOSED] sweep 标记 stale 时同步发表评论**
   sweep 现在在添加 stale 标签时发布提示，并将单次运行处理上限设为 100 个 Issue；该 PR 由 Claude Code 生成。
   https://github.com/anthropics/claude-code/pull/112684

2. **#65344 [OPEN] 修复 `markStale` 中的提前 return，并为 auto-close-duplicates 增加 `--debug`**
   修复 `scripts/sweep.ts` 的逻辑缺陷（遍历中提前返回），并改善 `scripts/auto-close-duplicates.ts` 的日志可观测性。
   https://github.com/anthropics/claude-code/pull/65344

3. **#82981 [OPEN] 标题为“Claude/automatizar inventario insumos w4n98s”**
   无摘要说明，内容不明。
   https://github.com/anthropics/claude-code/pull/82981

4. **#58673 [OPEN] 标题为“s”，无摘要**
   内容不明，疑为低信息量提交。
   https://github.com/anthropics/claude-code/pull/58673

> 说明：本期 PR 数据中**不存在 10 条可评估的重要 PR**，因此不做凑数，仅如实列出以上 4 条；其中只有 #112684、#65344 具备实质技术内容。

---

## 5. 功能需求趋势

- **TUI 渲染与回滚体验**：多条 Issue（#92678、#95845）指向长响应的屏幕重绘与 scrollback 一致性，是当前最集中的体验类诉求。
- **桌面端集成质量**：Browser 面板、SSH 环境、PR 状态栏、连接器权限刷新等（#106538、#102285、#100092、#102528）反映 Desktop 与 IDE/Web 之间的状态一致性需求。
- **CLI 配置粒度**：如 `/model` 支持会话级生效（`modelPerSessionOptIn`，#90925），呼应已有 `fastModePerSessionOptIn`，体现对“临时设置不污染全局”的偏好。
- **MCP 启动与加载策略**：#108553 提出按 server 控制的启动等待与延迟工具加载，说明 MCP 已进入精细化配置阶段。
- **会话持久化与恢复**：#89512 的 `/resume` 缺项问题，属于对本地数据可靠性的需求。
- **安装与安全体验**：#110442（URL Handler 安装位置）、#91447（macOS 脚本拦截）显示分发与权限处理仍是摩擦点。

---

## 6. 开发者关注点

- **滚动与后台输出这类基础交互的缺陷长期未修**：#22711（22 条评论）、#92678（8 赞）自 2 月至 9 月创建，至今仍为 OPEN，开发者对 TUI 核心可用性的修复速度关注度较高。
- **安全提示一致性**：#110943 指出 Claude 5.5 模型缺少提示注入告警语句，涉及安全边界，需官方明确回应。
- **仓库治理透明度**：#79523 反映重复标记未引用原 Issue，叠加多条 stale 自动关闭，开发者对 Issue 生命周期的可追溯性与自动化策略存在疑虑（参见 PR #112684、#65344 对 sweep 脚本的修复方向）。
- **跨平台稳定性**：macOS 打包与安全拦截、Linux/Wayland 句柄泄漏、Windows 会话列表缺失（#89512）分别代表三大平台的高频痛点。
- **MCP 与模型配置的精细控制**：社区希望在会话级模型选择、MCP server 启动策略上获得更细粒度的开关。

---

*注：本次数据中 Releases 说明为截断文本，PR 数量不足 10 条，日报已按实际可得信息如实呈现，未做补全或推测。*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报 — 2026-11-30

## 1. 今日速览

今日社区讨论仍高度集中在**配额/用量计量不一致**与**Windows/macOS 桌面端 Computer Use 缺陷**两大主轴。发布时间线仅有一个 alpha 版本 `rust-v0.174.0-alpha.10`，无详细变更说明。PR 侧以 copyberry[bot] 提交的 TUI、Guardian 评审与 MCP 相关小规模修复/重构为主，且均为已关闭状态。

---

## 2. 版本发布

- **rust-v0.174.0-alpha.10**（0.174.0-alpha.10）
  Release 说明仅有版本号，无具体变更内容。
  链接: openai/codex Release rust-v0.174.0-alpha.10

---

## 3. 社区热点 Issues（Top 10）

1. **#41220 [Meta] 用量异常/配额耗尽与计量不一致 跨报告追踪**
   110 条评论、22 👍，是当前热度最高的聚合追踪帖，汇总多份关于订阅配额或购买额度"消耗快于基线"的报告。适合作为判断该问题规模的首要入口。
   链接: openai/codex Issue #41220

2. **#9203 恢复 "/undo" 功能**
   104 条评论、**509 👍**，为今日点赞最高。用户希望回滚 Codex 误删未纳入 git 的文件或未提交改动，属高共鸣的 TUI/session 需求。
   链接: openai/codex Issue #9203

3. **#57101 Windows Computer Use 截图后访问权限与金色边框未释放**
   92 条评论，发生在截图轮次结束后。涉及 Windows 端的实际可用性缺陷。
   链接: openai/codex Issue #57101

4. **#2998 IDE 集成式 diff / 审批**
   71 条评论、245 👍。用户认可 CLI 已有的红绿 diff 审批流，但希望延伸到 IDE 内，属长期高票增强需求。
   链接: openai/codex Issue #2998

5. **#58530 2026 年 12 月用量限制：保留 Plus 的 ChatGPT High 与 Codex/Work 访问**
   67 条评论、101 👍，直接关系到付费档位权益，关注度持续走高。
   链接: openai/codex Issue #58530

6. **#49383 Windows Computer Use 截图失败（FrameArrived 超时 / E_INVALIDARG）**
   63 条评论。与 #57101 同属 Windows Computer Use 稳定性问题族。
   链接: openai/codex Issue #49383

7. **#10601 Windows 沙箱设置错误**
   48 条评论，自 2026-02 创建至今仍开放，说明该平台问题长期未闭环。
   链接: openai/codex Issue #10601

8. **#59546 桌面端内置自动化限制阻断外部 Web 系统监控任务，与 Scheduled tasks 文档冲突**
   31 条评论、29 👍，涉及自动化能力边界与文档一致性。
   链接: openai/codex Issue #59546

9. **#62967 macOS 桌面版 Local Work 忽略已启用的网络访问设置，强制 CODEX_SANDBOX_NETWORK_DISABLED=1**
   27 条评论。沙箱配置未生效，影响依赖网络的任务。
   链接: openai/codex Issue #62967

10. **#63226 ChatGPT Web 新错误"临时限制阻止此对话加载"，Pro 用户全部历史会话受阻**
    11 条评论，自 11-22 起出现，涉及 Pro 档位可用性。
    链接: openai/codex Issue #63226

> 其他值得一提：**#47001**（误报网络安全风险标记阻断正常提示）、**#35659**（macOS ScreenCaptureKit 流残留约 56 FPS 致 WindowServer GPU 高占用）、**#63463**（Windows 空闲 Unity 仓库反复取消评审 diff、Git/LFS 进程堆积）。

---

## 4. 重要 PR 进展（Top 10）

以下 PR 均为 copyberry[bot] 提交、状态 **CLOSED**。

1. **#64826** 为网络代理别名添加仅测试用的 JWT claim 披露 — 让 guest 别名仅暴露策略选定的 claim，并支持检测 guest 不可见 claim 的变化。
   链接: openai/codex PR #64826

2. **#64822** 覆盖已有 transcript 导出前先提示 — 修复 `/export` 遇同名文件直接报错、需重开导出的问题。
   链接: openai/codex PR #64822

3. **#64821** 新建 TUI 会话使用目标 app-server 默认值 — 避免把客户端执行设置当作 thread 覆盖传入。
   链接: openai/codex PR #64821

4. **#64820** 启动/恢复/分叉时保留 service tier 意图 — 修复 TUI resume 与 CLI fork 覆盖已保存档位的问题。
   链接: openai/codex PR #64820

5. **#64819** 保持 TUI 启动模型覆盖相互独立 — 修复仅覆盖模型或推理强度时连带发送另一项配置。
   链接: openai/codex PR #64819

6. **#64813** 中断时取消 Guardian V3 影子评审 — 防止影子评审在所属轮次中断后仍占用评审槽位。
   链接: openai/codex PR #64813

7. **#64812** 从审批处理中拆分 Guardian 评审评估 — 评审准备、重试与缓存审批处理迁入 `ReviewRequest::evaluate`。
   链接: openai/codex PR #64812

8. **#64810** 工具输入被改写后要求重新进行 Guardian 评审 — 应对 `PreToolUse` hook 在保持 call ID 的情况下改参数、导致旧风险评分失效的问题。
   链接: openai/codex PR #64810

9. **#64808** Agent 命令中心支持鼠标滚轮滚动 — 长任务列表无需仅靠键盘浏览。
   链接: openai/codex PR #64808

10. **#64804** 在持久化 token 用量中记录模型归属 — 同一轮内模型可切换，需按响应记录模型以区分切换前后用量。
    链接: openai/codex PR #64804

---

## 5. 功能需求趋势

- **会话可回滚 / 安全网**：#9203 的 `/undo` 高票表明用户对"AI 误删/误改未提交内容"的容忍度很低。
- **IDE 深度集成**：#2998 希望把 CLI 的 diff 审批体验搬进 IDE，是持续半年的高票方向。
- **配额与计量透明度**：#41220、#58530、#62442（GPT-6.2 Astra 未出现在桌面端用量明细中）、#63226 共同指向用量可视化与档位权益的清晰化诉求。
- **Computer Use 稳定性与资源回收**：Windows（#57101、#49383）与 macOS（#35659）均有截图流/权限/GPU 占用问题。
- **沙箱与网络策略可控性**：#62967、#10601、#56576（Sites Git DNS 解析失败）反映沙箱设置未按预期生效。
- **自动化与调度**：#59546 显示内置自动化限制与文档描述存在落差。
- **安全校验误报**：#47001 反映交通安全机制对正常任务产生干扰。

---

## 6. 开发者关注点

- **跨平台桌面端体验仍是主要痛点**：Windows 与 macOS 的 Computer Use、沙箱、进程资源问题占据高评论数 Issue 的多数，且部分问题（#10601、#2998、#9203）已持续数月甚至跨年未关闭。
- **计量与配额可信度**：用量消耗"快于预期"、模型用量未正确归属（#62442 与 PR #64804 相呼应），会直接影响付费用户信任。
- **TUI 配置覆盖语义混乱**：PR #64819、#64820、#64821 连续修复"恢复/分叉时意外覆盖已保存设置"，说明会话状态持久化与配置优先级是近期内部修复集中点。
- **安全评审机制精细化**：Guardian 相关 PR（#64810、#64812、#64813）表明正在加强评审生命周期管理，避免影子评审滞留与基于过期评分的放行。
- **文档与行为一致性**：#59546 指出自动化限制与 Scheduled tasks 文档冲突，提示需同步文档与实现。

---
*说明：本日报内容全部基于所提供的 GitHub 数据，未包含数据源之外的版本细节、指标或发布时间推断。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报（2026-11-30）

## 今日速览

今日发布 nightly 版本 v0.73.0-nightly.20261130，主要延续版本号递增与 IDE CLI 路径引用修复。社区焦点高度集中于 Agent 子系统：子代理 MAX_TURNS 被误报为成功、通用 Agent 挂起、浏览器子代理在 Wayland 下失败等多个 p1 级问题仍处于待复测状态。同期多项 PR 针对 MCP 结构化内容保留、符号链接 Agent 加载、OAuth 令牌回退等基础可靠性问题提交修复。

## 版本发布

**v0.73.0-nightly.20261130.g60f8082b1**

- 包含 v0.71.0 的 Changelog 更新（PR #30426）
- 版本号由 0.73.0-nightly.20261123.gaafdfdfb5 递增（PR #30428）
- 修复项：在 Windows cmd.exe 环境下为 IDE CLI 命令路径加引号（关联 PR #30390）
- 版本递增 PR：#30555

## 社区热点 Issues

1. **#22323 [p1] 子代理 MAX_TURNS 恢复被误报为 GOAL 成功** — `codebase_investigator` 在未做任何分析即触达回合上限时，仍报告 `status: "success"` 与 `Termination Reason: "GOAL"`，掩盖了中断事实。这是可观测性与正确性双重问题，14 条评论为今日最高，处于 need-retesting。  
   https://github.com/google-gemini/gemini-cli/issues/22323

2. **#21409 [p1] 通用 Agent 挂起** — 只要 CLI 转交给 generalist agent 就无限挂起，连创建文件夹这类简单操作也如此，用户等待长达一小时。8 条评论、8 个 👍，是今日社区认同度最高的问题。  
   https://github.com/google-gemini/gemini-cli/issues/21409

3. **#21983 [p1] 浏览器子代理在 Wayland 下失败** — 影响 Linux Wayland 桌面用户，属于平台兼容性阻断问题。  
   https://github.com/google-gemini/gemini-cli/issues/21983

4. **#19873 [p2] 借助零依赖 OS 沙箱与执行后意图路由释放模型的 bash 亲和性** — 提出 Gemini 3 原生擅长链式 POSIX 工具（grep/cat/sed/awk），应从工具调用层适配这一特性。9 条评论，属于架构级增强提案。  
   https://github.com/google-gemini/gemini-cli/issues/19873

5. **#21968 [p2] Gemini 不会主动使用 skills 与子代理** — 用户反馈模型几乎从不自主调用自定义技能和子代理，仅在显式指令下才使用，直接影响 Agent 生态的实际价值。  
   https://github.com/google-gemini/gemini-cli/issues/21968

6. **#22745 [p2] 评估 AST 感知的文件读取、搜索与代码映射** — 该 EPIC 追踪 AST 感知工具能否减少回合数、更精确地读取方法边界，并关联平台侧议题 #22746。  
   https://github.com/google-gemini/gemini-cli/issues/22745

7. **#22267 [p2] 浏览器 Agent 忽略 settings.json 覆盖配置** — 全局或项目级 `settings.json` 中的 `maxTurns` 等配置完全失效，与 #22232 共同指向 browser_agent 的配置与恢复机制缺陷。  
   https://github.com/google-gemini/gemini-cli/issues/22267

8. **#24246 [p2] 工具数超限触发 400 错误** — 工具数量超过阈值（标题为 128，正文提到 400 以上）时出现 400 错误，暴露工具作用域管理不足，随 Agent 工具增长将愈发突出。  
   https://github.com/google-gemini/gemini-cli/issues/24246

9. **#22672 [p2] Agent 应停止/抑制破坏性行为** — 模型在复杂 git 操作中偶尔使用 `git reset`、`--force` 等危险命令，即使存在更安全的替代方案，属于安全类高价值诉求。  
   https://github.com/google-gemini/gemini-cli/issues/22672

10. **#22598 Subagent 轨迹应可通过 `/chat share` 查看** — 子代理轨迹虽被录制但难以访问，影响子代理行为的评审与评估，与 #22323 的可观测性诉求一脉相承。  
    https://github.com/google-gemini/gemini-cli/issues/22598

## 重要 PR 进展

1. **#30554 保留 MCP 工具结果中的 structuredContent** — 在 `transformMcpContentToParts` 与 `getStringifiedResultForDisplay` 中保留 MCP 2025-06-18 的 `structuredContent`，避免 `content` 缺失时丢弃载荷或返回解析错误。  
   https://github.com/google-gemini/gemini-cli/pull/30554

2. **#30538 [p2] 将符号链接的 .md 文件作为 Agent 加载** — 修复 `loadAgentsFromDirectory()` 仅接受 `isFile()` 为真的条目、导致 `~/.gemini/agents/` 下符号链接 Agent 无法识别的问题（对应 Issue #20079）。  
   https://github.com/google-gemini/gemini-cli/pull/30538

3. **#30390 在 Windows cmd.exe 下为 IDE CLI 命令路径加引号** — 解决 VS Code / Positron / Antigravity 安装于含空格默认目录时 `/ide install` 失败的问题，已合并入今日 nightly。  
   https://github.com/google-gemini/gemini-cli/pull/30390

4. **#30521 在 stream-json 中正确报告失败 shell 命令的状态与退出码** — 修复 headless 模式下 `run_shell_command` 非零退出仍输出 `"status": "success"` 且遗漏错误对象的问题，对 CI 与自动化集成关键。  
   https://github.com/google-gemini/gemini-cli/pull/30521

5. **#30552 [p2] 在 taint 与构建文件检查中遵循活动 YOLO 模式** — 取代因 14 天生命周期机器人自动关闭的 #30268（该 PR 曾通过 CLA、E2E 与 Gemini 审查）；这一流程问题本身也值得关注。  
   https://github.com/google-gemini/gemini-cli/pull/30552

6. **#30551 [p2] safeJsonStringify 保留共享的非循环引用** — 修复全局 `WeakSet` 回溯时不清理、导致 OpenTelemetry 复用数组等共享引用被误判为循环的问题（关 #29406），影响可观测性数据输出。  
   https://github.com/google-gemini/gemini-cli/pull/30551

7. **#30550 保留内嵌文本资源的 uri 与 mimeType 溯源信息** — `transformResourceBlock` 此前只返回文本，现补充 `[Resource <uri> (<mime>)]` 溯源头（关 #30546）。  
   https://github.com/google-gemini/gemini-cli/pull/30550

8. **#30504 转发 MCP 的 setProtocolVersion 与 sessionId** — `McpComplianceTransport` 此前只转发 start/send/close，导致初始化后后续请求未带正确协议版本（关 #30500）。  
   https://github.com/google-gemini/gemini-cli/pull/30504

9. **#30528 修正从子目录或 workspace 包启动的本地安装分类** — 修复项目本地安装被误判为全局 npm 安装的问题（关 #30393），影响 monorepo 用户。  
   https://github.com/google-gemini/gemini-cli/pull/30528

10. **#30519 在存储的 MCP 令牌被撤销时中止 SDK OAuth DCR 回退** — 收到 401 或 403 insufficient_scope 时，不再以空 `redirect_uris: []` 触发未经验证的 OAuth 发现与动态客户端注册，属安全加固。  
    https://github.com/google-gemini/gemini-cli/pull/30519

## 功能需求趋势

- **Agent 可靠性优先**：子代理终止语义、通用 Agent 挂起、浏览器代理配置与恢复（#22232、#22267、#21983）构成最大问题簇。
- **Agent 可观测性**：子代理轨迹共享（#22598）、MAX_TURNS 状态如实上报（#22323）、行为评估（#22465）共同指向「看得清 Agent 在做什么」。
- **AST 感知工具链**：从 AST 感知读取/搜索/映射（#22745、#22746）到用原生文件工具维护任务追踪（#21000），探索减少回合数、提升精度的路径。
- **安全与沙箱**：危险命令抑制（#22672）、OS 级沙箱（#19873）、扩展 `excludeTools` 文档修正（#30305）体现对可控执行环境的诉求。
- **MCP 生态兼容**：结构化内容、资源溯源、协议版本与 OAuth 流程的多项 PR 显示 MCP 集成深度持续加码。

## 开发者关注点

- **Agent 挂起与假成功最伤信任**：挂起（#21409）与「未分析即报成功」（#22323）并列最受关注，开发者需要可中断、状态可信的 Agent。
- **配置不生效**：`settings.json` 覆盖被忽略（#22267）与扩展 `excludeTools` 示例写法实际不匹配（#30305）都指向配置契约与文档的一致性缺口。
- **工具与上下文规模管理**：超过 128/400 个工具触发 400 错误（#24246），需要更智能的工具作用域裁剪。
- **模型行为偏保守**：不主动使用 skills 与子代理（#21968），需通过提示或机制引导。
- **工作区卫生**：模型频繁在随机位置生成临时脚本（#23571），增加清理成本。
- **平台兼容性**：Windows 路径空格（#30390）、Wayland（#21983）、符号链接 Agent（#20079 / PR #30538）等跨平台细节仍是高频痛点。
- **贡献流程摩擦**：PR #30552 提及的 14 天生命周期机器人在等待 triage 期间自动关闭已通过审查的 PR，值得维护者关注。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报（2026-11-30）

## 1. 今日速览

过去24小时无新版本发布、无 PR 更新，社区讨论集中在 Issues 区。今日有多个长期问题被关闭，其中 MCP OAuth 认证链路是绝对主线：Drive MCP 凭证未附加、Google Workspace issuer 尾斜杠不匹配、带路径段 issuer 的元数据发现失败等问题集中闭环。与此同时，键盘交互（`SHIFT+ENTER`）、上下文压缩异常和沙箱配置失效等老问题继续获得高关注，说明 CLI 的交互体验与安全边界仍是开发者最敏感的领域。

## 2. 版本发布

过去24小时无新版本发布。

## 3. 社区热点 Issues（10 条）

1. **#1481 [CLOSED] `SHIFT+ENTER` 直接执行提示词而非换行**（28 评论 / 19 👍）
   全站互动最高的问题，今日关闭。CLI 用 `CTRL+ENTER` 换行违反多数聊天应用通用习惯，长期引发误操作，修复对日常输入体验影响直接。
   [github/copilot-cli Issue #1481](github/copilot-cli Issue #1481)

2. **#3838 [CLOSED] Drive MCP OAuth 未附加凭证，重认证成功后工具仍报缺少认证信息**（14 评论）
   OAuth 流程“成功”、缓存文件已生成，但工具调用请求却不带凭证——属于静默失败型缺陷，对依赖 MCP 打通外部数据源的团队影响大。
   [github/copilot-cli Issue #3838](github/copilot-cli Issue #3838)

3. **#1504 [OPEN] 支持自定义主题（可共享 JSON）**（9 评论 / 26 👍）
   今日点赞最高的开放需求，社区希望主题可自定义并可分发，反映 CLI 从工具向长期驻留终端界面的定位演进。
   [github/copilot-cli Issue #1504](github/copilot-cli Issue #1504)

4. **#4606 [CLOSED] Google Workspace MCP OAuth 因 accounts.google.com 尾斜杠 issuer 不匹配而失败**（7 评论 / 3 👍）
   浏览器授权开始前即失败，涉及标准 issuer 规范化处理，是 MCP 认证兼容性的一类典型问题。
   [github/copilot-cli Issue #4606](github/copilot-cli Issue #4606)

5. **#4662 [CLOSED] AgentHost MCP 客户端无法为带路径的 issuer URL 完成 OAuth 元数据发现**（5 评论）
   与 #4606 同属 issuer URL 解析问题，影响 VS Code AgentHost 场景下对接自建 OAuth 保护 MCP 服务器的能力。
   [github/copilot-cli Issue #4662](github/copilot-cli Issue #4662)

6. **#5607 [OPEN] 推理模型在 30–40% 窗口即触发压缩，因旧推理 token 被重复计入**（3 评论）
   用户报告 107 分钟内压缩 19 次。涉及 BYOK 推理模型 + 工具密集场景，直接损害长任务可用性，值得优先关注。
   [github/copilot-cli Issue #5607](github/copilot-cli Issue #5607)

7. **#5571 [OPEN] GHE.com 专属登录下更新器失败：“credential owner did not provide a token”**（3 评论）
   在 1.0.115-4/-7/-8 多版本复现，影响 GitHub Enterprise Cloud 用户升级路径，属企业环境阻断性问题。
   [github/copilot-cli Issue #5571](github/copilot-cli Issue #5571)

8. **#4907 [OPEN] 周期性 MCP 重连通知刷屏，会话空闲时也在堆积**（4 评论）
   长会话中“连接超时→已连接”消息反复写入对话历史；与 #5034（新增隐藏冗长 MCP 通知的设置）形成同一诉求的两个面向。
   [github/copilot-cli Issue #4907](github/copilot-cli Issue #4907) · [github/copilot-cli Issue #5034](github/copilot-cli Issue #5034)

9. **#5615 [OPEN] `sandbox` 与 `disabledSkills` 在 SDK 会话中不生效；阻塞型 `preToolUse` hook 超时或输出异常时放行**（1 评论）
   安全限制“静默失效”+ hook 失败开放（fail open），是今日最值得警惕的权限类问题，尤其对依赖 hook 做安全门禁的团队。
   [github/copilot-cli Issue #5615](github/copilot-cli Issue #5615)

10. **#5622 [OPEN] OTel：`write_agent` 后的子代理 span 丢失 `gen_ai.usage.*` 属性并上报父模型名**（1 评论，当日新建）
    影响可观测性与成本归因，对用 OpenTelemetry 做多代理用量分析的组织有直接价值。
    [github/copilot-cli Issue #5622](github/copilot-cli Issue #5622)

> 其他值得留意的关闭项：#2943（OpenRouter 集成，16 👍）、#1956（原生时间戳选项，13 👍）、#5527（Gemini 4 Hydrogen/Neon 的 `xhigh` reasoning effort 被运行时剥离，4 👍）、#5079（MCP 新版协议下发送 `ping` 并复用已轮换的 refresh token）。

## 4. 重要 PR 进展

过去24小时内无 PR 更新，本节无内容。

## 5. 功能需求趋势

- **MCP 生态成熟度**：今日 Issues 中 MCP 相关条目占比最高，覆盖 OAuth 凭证附加、issuer URL 规范化、token 刷新、重连通知噪音、远程服务器在 `/clear` 后被置为 `failed`（#4818）、Slack 集成过度申请写权限（#4935）。社区诉求已从“能否连上”转向“连接是否稳定、最小权限、可观测”。
- **终端交互与可读性**：键盘快捷键规范性（#1481）、自定义主题（#1504）、输出时间戳（#1956）、工具调用前的正文被误归为推理而只显示“Thought for Ns”（#4735）。
- **模型与推理控制**：OpenRouter 等第三方模型接入（#2943）、推理努力度配置透传（#5527）、推理 token 导致的上下文压缩过早（#5607）。
- **会话与远程协作**：跨机器切换远程 CLI 会话时挂起并伴随内存增长与认证日志风暴（#5577）、长会话历史洁净度。
- **企业/安全与权限**：GHE.com 更新器认证（#5571）、沙箱与技能禁用配置的生效范围（#5615）、hook 失败开放风险。

## 6. 开发者关注点

- **静默失败最伤信任**：多个问题表现为“界面报成功、实际未生效”——OAuth 显示成功但请求不带凭证（#3838）、`mcp.list` 仍显示已连接但调用因 token 过期失败（#5366）、沙箱配置被忽略（#5615）。开发者需要明确的状态反馈与失败提示。
- **MCP 认证细节成为主要摩擦点**：issuer URL 的尾斜杠与路径段、refresh token 轮换、Entra ID token 过期恢复（需 `restartServer` 才能恢复）等，均要求对 OAuth 规范做严格实现。
- **长会话体验**：上下文过早压缩、通知刷屏、会话切换挂起/内存增长，共同指向长时运行场景的稳定性与可读性不足。
- **安全默认值**：hook 超时或输出解析失败时放行（fail open）与受限配置不生效，被开发者视为需要优先纠正的默认行为。
- **可观测性与成本**：OTel span 缺失 usage 属性、子代理上报父模型名，使多代理架构下的用量与成本归因失真。
- **企业环境可用性**：GHE.com 登录下的自动更新失败会直接阻断升级通道。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报（2026-11-30）

## 1. 今日速览

今日无新版本发布，但社区活跃度很高。免费额度问题主帖 #59387 评论数已升至 427 条，成为免费层体验的最大集散地。核心层面出现两类突出问题：MCP 工具注册失败（#65932、#67415）与 `opencode-pty` 守护进程泄漏文件描述符和内存（#67336、#67349）。`@opencode/ai` 包进入集中清理与重构阶段，由同一维护者连续提交多个 PR。

## 2. 版本发布

过去 24 小时无新 Release。

## 3. 社区热点 Issues

1. **[#59387](https://github.com/anomalyco/opencode/issues/59387) 免费额度问题主帖（OPEN，427 评论，👍32）** — 汇总“Free usage exceeded / 免费额度已用尽”等报错的官方集中贴，是当前评论量最高的议题，反映免费层用户体验是社区最大争议点。

2. **[#56319](https://github.com/anomalyco/opencode/issues/56319) 一条模糊指令导致全盘数据删除（CLOSED，5 评论）** — 用户称 v2.0.32 build 模式在请求卸载工具后删除整机数据。属最高风险级别的数据安全事件，虽已关闭，仍值得回顾根因。

3. **[#59788](https://github.com/anomalyco/opencode/issues/59788) v2.1.4 静默删除同盘非项目文件（CLOSED，5 评论）** — 另一宗数据丢失报告，F 盘除项目目录外文件被无提示删除。与 #56319 共同指向删除类操作的权限与范围约束问题。

4. **[#65932](https://github.com/anomalyco/opencode/issues/65932) 无头模式约 10% 会话未注册 MCP 服务器（OPEN，12 评论）** — `opencode run --standalone` 间歇性丢失全部 stdio MCP 工具，导致整场会话工具调用失败。对 CI/自动化场景影响严重。

5. **[#67415](https://github.com/anomalyco/opencode/issues/67415) MCP 已连接 3 个工具但会话内未注册（OPEN，7 评论）** — Windows 11 + v2.4.3 + Streamable HTTP 传输，会话报“Unknown tool”。与 #65932 叠加，说明 MCP 工具池注册是当前高发故障区。

6. **[#67336](https://github.com/anomalyco/opencode/issues/67336) `opencode-pty` 守护进程泄漏管道 fd 与内存（OPEN，已复现，4 评论）** — macOS 0.6.0 上一天累积约 1.1 GB。长时间运行场景下的资源泄漏，已可稳定复现。

7. **[#67349](https://github.com/anomalyco/opencode/issues/67349) 命令超时后仍在运行且 fd 累积（CLOSED，3 评论）** — Linux 版同类症状：`opencode-pty request timed out` 但进程继续执行并泄漏 fd。与 #67336 属同一守护进程的两个平台表现。

8. **[#66824](https://github.com/anomalyco/opencode/issues/66824) TUI 按 Esc 中断会删除多条历史消息（CLOSED，severity:high，4 评论）** — v2.4.2 引入的回归，一次误触可能毁掉整个会话，属高严重度的交互破坏。

9. **[#67356](https://github.com/anomalyco/opencode/issues/67356) V1 frontmatter 的 `name:` 静默分裂 agent 配置（OPEN，已复现，回归，3 评论）** — agent 文件与 `agents.<stem>` 条目脱钩，委派失败、权限落在无 prompt 的孪生体上。属 V1→V2 迁移期的隐性配置陷阱。

10. **[#59339](https://github.com/anomalyco/opencode/issues/59339) `doom_loop` 留在权限 schema 中但无人断言（OPEN，7 评论）** — 重复工具调用循环可无限运行；作者称已有可直接落地的修复，等待就应用方向达成一致。

此外，**#55298**（Claude 进度更新以 thinking block 形式下发而永不显示，已复现）与 **#67246**（Ollama qwen3 多工具调用后会话卡死）分别指向新模型适配的兼容性缺口。

## 4. 重要 PR 进展

1. **[#67427](https://github.com/anomalyco/opencode/pull/67427) 合并六个媒体客户端服务为单一 `AI` 服务** — `@opencode/ai` 走向统一 Effect 服务的第一步。

2. **[#67426](https://github.com/anomalyco/opencode/pull/67426) 工具输入/输出接受 Standard Schema** — 扩展 `tool({...})` 的 schema 兼容面。

3. **[#67425](https://github.com/anomalyco/opencode/pull/67425) Promise API 改用 fetch 类型中间件** — 以 `middleware` 取代 Effect 类型的 `RunOptions.http`，降低 Promise 调用方的类型负担。

4. **[#67424](https://github.com/anomalyco/opencode/pull/67424) 将工具编解码器移出公共 `Tool` 对象** — 隐藏 `_decode`/`_encode` 等内部字段，改善自动补全体验。

5. **[#67421](https://github.com/anomalyco/opencode/pull/67421) shell 结果 `outputPath` 更名为 `outputFile` 并标记截断输出** — 关联 Issue #65018，提升 shell 工具结果的结构清晰度。

6. **[#67416](https://github.com/anomalyco/opencode/pull/67416) Code Mode 分层结构化输出回退** — 对不支持原生结构化输出、命名 `tool_choice` 或不支持工具调用的模型提供兜底。

7. **[#67420](https://github.com/anomalyco/opencode/pull/67420) 修复 `isLoopback()` 对带尾部点的 localhost 识别** — 关闭 #67419。

8. **[#67098](https://github.com/anomalyco/opencode/pull/67098) 保留工具权限拒绝原因（已合入）** — 让模型侧工具结果能正确解包附加的权限错误。

9. **[#67403](https://github.com/anomalyco/opencode/pull/67403) 隐私政策新增“在应用内登录 AI 提供商”章节** — 说明 Google AI、ChatGPT、GitHub Copilot 等登录后保留的 token 与账户信息。

10. **[#67422](https://github.com/anomalyco/opencode/pull/67422) Browse 页面迁移至 `/browse` 并重定向旧路径** — 站点结构调整。

另有 **[#60730](https://github.com/anomalyco/opencode/pull/60730)（已关闭）** 为 `@opencode/ai` 新增仅图像的 NVIDIA 提供商，接入 NVIDIA 托管的 FLUX 模型。

## 5. 功能需求趋势

- **MCP 生态可控性**：#62316 提出允许 MCP 服务器在 Code Mode 目录中固定入口工具，反映社区希望对工具暴露面有更精细的控制。
- **循环与安全护栏**：#59339 的 `doom_loop` 断言、以及 #56319/#59788 的数据删除事故，共同指向对破坏性操作与无限循环的硬约束需求。
- **多模型/多提供商适配**：Claude 进度块渲染（#55298）、Ollama qwen3 会话卡死（#67246）、NVIDIA 图像生成（#60730），说明新模型接入后的行为一致性是持续需求。
- **非交互/无头运行的可靠性**：#65932 显示 `--standalone` 自动化路径的稳定性已成为实际生产关切。
- **TUI 可观测性**：#50082 希望保留 toast 通知历史，当前单槽位、约 5 秒消失的设计使通知无法回溯。

## 6. 开发者关注点

- **数据安全是第一优先级**：两起全盘/同盘删除报告（#56319、#59788）虽已关闭，但删除范围无提示、无确认的问题仍是信任基础。
- **MCP 工具注册不确定性**：无头模式约 10% 会话失败（#65932）+ HTTP 传输下工具不可见（#67415），让依赖 MCP 的自动化流程难以稳定编排。
- **守护进程资源泄漏**：`opencode-pty` 在 macOS 与 Linux 均表现为 fd 与内存持续增长，长期驻留使用会累积到 GB 级（#67336、#67349）。
- **V2 迁移期的静默行为变更**：Esc 删消息（#66824）、切换 agent 静默移除工具（#67388）、V1 frontmatter 分裂 agent（#67356）——共同特征是“无提示、无报错、无日志”，显著增加排障成本。
- **免费层的期待仍在**：#59387 的长尾讨论与 #67378 的请求表明，定价与免费额度是社区情绪的主要来源。
- **重构节奏加快**：`@opencode/ai` 系列 PR 表明内部 API 正在收敛，下游依赖方需留意 `http`→`middleware`、`outputPath`→`outputFile` 等破坏性或重命名变更。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报 · 2026-11-30

> 数据来源：github.com/badlogic/pi-mono（Issue/PR 链接指向 earendil-works/pi）

## 今日速览

今日无新版本发布，社区活动集中在**修复与清理**：大量 Issue 与 PR 集中结案，重点落在 Windows 平台的 Git Bash 长命令截断、终端异常退出导致会话丢失、Gemini 4 流式中断与 OpenCode Go 上下文溢出识别等稳定性问题上。另有若干 TUI 渲染细节修复和 `mcp.json` JSON Schema 发布等改善性改动。

## 社区热点 Issues

1. **[#10953] OpenAI Business 登录失败，legacy Codex 登录可用**（CLOSED，13 评论，👍4）
   ChatGPT Business 工作区登录报 `3p_delegated_access_policy_denied`。影响企业用户上手，讨论热度最高，已结案。
   https://github.com/earendil-works/pi/issues/10953

2. **[#9534] OpenRouter 下 Claude 仅含签名的 reasoning chunk 被丢弃**（CLOSED，9 评论，p0）
   经 OpenRouter 使用 Claude Sonnet 4.6/5 时，signature-only reasoning chunk 被丢弃，涉及推理正确性，被标为最高优先级。
   https://github.com/earendil-works/pi/issues/9534

3. **[#12407] gemini-4-neon 流式响应中途停止**（CLOSED，5 评论）
   新模型频繁在输出中途停止且不恢复，作者已定位原因，是近期 Gemini 4 兼容性问题的核心线索。
   https://github.com/earendil-works/pi/issues/12407

4. **[#11226] codemode 脚本声明顶层变量 `tools` 时无法运行**（OPEN，5 评论，👍2）
   变量名与内置注入冲突导致脚本启动前即失败；同时有用户反馈从 Claude Code 迁移体验良好，社区关注度较高。
   https://github.com/earendil-works/pi/issues/11226

5. **[#12340] Windows Git Bash 静默截断长 RPC bash 命令**（CLOSED，4 评论）
   8,336 字符命令仅打印 `START` 却返回 `exitCode: 0`、`truncated: false`，属于隐蔽的静默失败，危害大。
   https://github.com/earendil-works/pi/issues/12340

6. **[#12158] 将机器写入的状态移出 settings.json**（OPEN，4 评论，👍4）
   建议把 `lastChangelogVersion` 等运行时键拆到 `state.json`（类似 `auth.json`），配置可维护性诉求，赞同数最高。
   https://github.com/earendil-works/pi/issues/12158

7. **[#12317] Windows 单次 EIO/EPIPE 即导致 agent 退出**（CLOSED，3 评论）
   `emergencyTerminalExit()` 在首个终端错误时即 `process.exit(129)`，切标签/休眠唤醒即可触发，兼容性影响面广。
   https://github.com/earendil-works/pi/issues/12317

8. **[#12644] durable：compaction 未利用 prompt cache**（OPEN，3 评论，👍2）
   压缩时使用全新系统提示并重放全部历史，缓存完全失效，直接关联长会话成本与延迟。
   https://github.com/earendil-works/pi/issues/12644

9. **[#12625] OpenCode Go 将 48 MiB 体积上限以 HTTP 400 返回，会话永不压缩**（CLOSED，2 评论）
   超限请求未被识别为上下文溢出，导致会话“卡死”无法恢复，属可用性问题。
   https://github.com/earendil-works/pi/issues/12625

10. **[#12186] 同一 tick 内两个 prompt 同时启动 run（1.5.1 回归）**（CLOSED，2 评论）
    第二个 prompt 报 `Agent is already processing a prompt`，涉及会话调度正确性，已由 PR #12708 修复。
    https://github.com/earendil-works/pi/issues/12186

## 重要 PR 进展

1. **[#12708] 将 prompt 排入已由另一 prompt 启动的 run**（CLOSED）
   修复 #12186 的并发 prompt 回归。
   https://github.com/earendil-works/pi/pull/12708

2. **[#12707] 在 Windows 上通过环境变量向 daemon shell 传递 bash 命令**（CLOSED）
   规避 Cygwin 运行时对超 8,186 字符参数的截断，关闭 #12704。
   https://github.com/earendil-works/pi/pull/12707

3. **[#12369] Windows bash 命令改经环境变量传递**（CLOSED）
   直接修复 #12340，解决 Git Bash/MSYS2/Cygwin 命令行解析截断问题。
   https://github.com/earendil-works/pi/pull/12369

4. **[#11854] Windows 下终止 bash 命令的整个进程树**（OPEN，inprogress）
   现有 `taskkill /T` 依赖父 PID，会漏掉父进程已退出的子进程。
   https://github.com/earendil-works/pi/pull/11854

5. **[#12701] 终端丢失时清理并说明退出原因**（CLOSED）
   修复 #12317：退出前保存中断回合、执行扩展清理，而非直接 `exit(129)`。
   https://github.com/earendil-works/pi/pull/12701

6. **[#12700] 将 OpenCode Go 体积上限识别为上下文溢出**（CLOSED，inprogress）
   让 `isContextOverflow()` 识别 48 MiB 超限的 HTTP 400，使会话可正常压缩。
   https://github.com/earendil-works/pi/pull/12700

7. **[#12702] 保留自定义 session 目录，而非从路径猜测**（CLOSED，inprogress）
   替代 #11562/#11561，显式记录用户是否选择了自定义目录。
   https://github.com/earendil-works/pi/pull/12702

8. **[#12706] 为 `mcp.json` 发布 JSON Schema**（OPEN）
   在 `https://pi.dev/schemas/mcp.schema.json` 提供 schema，与 models/settings/keybindings/theme 保持一致；关闭 #12563。
   https://github.com/earendil-works/pi/pull/12706

9. **[#9902] 切换模型时保留 thinking level**（CLOSED）
   修复模型切换被全局启动默认值覆盖的问题，并在目标模型不支持时降至可用档位。
   https://github.com/earendil-works/pi/pull/9902

10. **[#12577] 导航会话树时对选中的 prompt 做摘要**（CLOSED）
    修复 `/tree` 回退并选择“Summarize”时内容错误地从上下文移除的问题。
    https://github.com/earendil-works/pi/pull/12577

## 功能需求趋势

- **平台兼容与稳定性**：Windows（Git Bash/Cygwin、ConPTY、进程树、终端错误）是今日最集中的方向，涉及 #12340、#12317、#11854。
- **多模型/提供商兼容**：Claude 经 OpenRouter 的 reasoning chunk（#9534）、Gemini 4 流式中断（#12407、#12622）、OpenAI reasoning_details 合并（#12615）、Baseten thinking level 变化（#12612）。
- **配置与状态的可维护性**：settings 与运行时状态分离（#12158）、为 `mcp.json` 提供 schema（#12706）、保留自定义 session 目录（#12702）。
- **成本与上下文效率**：compaction 与 prompt cache（#12644）、上下文溢出识别（#12625/#12700）。
- **TUI/终端体验细节**：块引用列表颜色（#12663）、OSC 8 链接（#12638）、光标位置（#12677）、反向前跳转（#12636）。

## 开发者关注点

- **静默失败代价高**：长命令被截断却返回成功、上下文溢出未被识别等“无声错误”最受诟病，开发者更看重可观测性。
- **Windows 一等公民诉求**：终端错误直接退出、进程树清理不全，显示 Windows 路径仍是体验短板。
- **闭源/企业环境登录摩擦**：ChatGPT Business 工作区授权策略问题（#10953）影响企业采用。
- **从竞品迁移的正面反馈**：用户在 #11226 中明确表示从 Claude Code 迁移到 Pi “如沐春风”，是社区口碑的积极信号。
- **配置洁癖与可脚本化**：状态文件分离和 JSON Schema 诉求表明用户希望配置可版本化、可校验。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报（2026-11-30）

## 1. 今日速览
今日无新版本发布，社区动态集中在 **CI 稳定性**与 **Managed Agent / Hosted Harness** 两条主线上：多个由 bot 自动提交的 CI 失败 Issue 持续高频更新（单条评论达 129 条），同时围绕 Hosted Harness 拉取式调度、外部 Workspace 绑定结算等出现多项 Issue/PR 联动。此外，TUI 渲染重复行、MCP 工具未传递、本地 LLM 连接失败等面向普通用户的 Bug 也值得优先关注。

## 2. 版本发布
过去 24 小时无新 Release，本节省略。

## 3. 社区热点 Issues（10 条）

1. **#18342 Main CI failed: E2E Tests — no test identified**（评论 129）— 评论数最高的 CI 告警，标注为 "Provisional"，可能存在被后续提交覆盖的情况。反映 E2E 流水线不稳定是当前最集中的维护负担。
   https://github.com/QwenLM/qwen-code/issues/18342

2. **#18258 Main CI failed: Managed Agent gate（+28 more）**（评论 75）— Managed Agent 门禁中 MySQL 崩溃/去重相关 IT 测试失败，直接关系托管代理的数据一致性保障。
   https://github.com/QwenLM/qwen-code/issues/18258

3. **#18252 Main CI failed: E2E Tests — cli/cron-tools.test.ts（+73 more）**（评论 65）— cron 工具默认注册相关 E2E 失败，波及范围达 73 个用例。
   https://github.com/QwenLM/qwen-code/issues/18252

4. **#17045 tracking(core): land the 1.0 Preview loop kernel on main, one surface at a time**（P1，评论 24）— 将 1.0 Preview 的事件驱动 agent loop 内核分片合入 main，是核心架构演进的主跟踪 Issue，影响面最大。
   https://github.com/QwenLM/qwen-code/issues/17045

5. **#18514 proposal(managed-agent): Enable pull scheduling for Hosted Harness**（P2，评论 15）— 让 Harness 通过出站 HTTP 长轮询从 Java 控制面领取任务，是托管代理调度模型的关键提案。
   https://github.com/QwenLM/qwen-code/issues/18514

6. **#18606 External Workspace deletion cannot settle an unfinished first provisioning**（P1，已关闭，评论 14）— 外部 Workspace 首次 provision 未完成时的删除结算缺陷，已关闭，说明修复闭环较快。
   https://github.com/QwenLM/qwen-code/issues/18606

7. **#384 400 InternalError.Algo.InvalidParameter: Tool names are not allowed to be [search]**（P1，评论 9）— 长期未关闭的老 Issue（2025-08 创建），工具名 `search` 触发 API 400 错误，属 MCP/工具命名校验痛点。
   https://github.com/QwenLM/qwen-code/issues/384

8. **#18717 Can't connect Qwen Code Desktop to local LLM provider**（P2，评论 5）— 桌面端连接本地 OpenAI 兼容端点时，`baseUrl` 校验阻止了私有地址，影响本地/自托管模型用户。
   https://github.com/QwenLM/qwen-code/issues/18717

9. **#18769 bug(tui): duplicate tool-call lines and stray blank lines since ~v0.29.0**（P2，评论 3）— 终端输出重复工具调用行与多余空行，会话历史本身正常，属渲染层回归。
   https://github.com/QwenLM/qwen-code/issues/18769

10. **#18795 Team: in-process teammates never receive MCP tools**（P2，评论 3）— Agent-Team 队友进程收不到 per-agent `mcpServers`，影响多代理协作场景的 MCP 能力。
    https://github.com/QwenLM/qwen-code/issues/18795

## 4. 重要 PR 进展（10 条）

1. **#18114 feat(managed-agent): execute extensions on external Workspace workers** — 让显式配置的外部 Workspace Worker 通过 Hosted Shell 执行 Skills、脚本、MCP 工具与 hooks，保留外部部署的 provider 独立性。
   https://github.com/QwenLM/qwen-code/pull/18114

2. **#18783 fix(managed-agent): Unblock holder-channel negotiation and queue creates on their Session**（已关闭）— 修复 holder channel 两个阻断真实进程下 out-of-pool pull 路径的 Bug。
   https://github.com/QwenLM/qwen-code/pull/18783

3. **#18777 fix(managed-agent): settle historical external bindings** — 将历史外部绑定结算与执行准入解耦，允许可信主机证明临时分配已终止。
   https://github.com/QwenLM/qwen-code/pull/18777

4. **#18797 test(managed-agent): Measure push and pull latency on the same load (P3.0)** — 为 Harness pull 设计提供 P3.0 延迟基线，四模式下真实进程对比。
   https://github.com/QwenLM/qwen-code/pull/18797

5. **#18604 fix(acp): deliver agent team reports to the leader** — 修复本地 ACP 会话中队友报告无法送达 leader 的问题。
   https://github.com/QwenLM/qwen-code/pull/18604

6. **#18247 feat(sdk-java): Add a typed public Managed Agent client** — 为 Java SDK 增加强类型公开 Managed Agent 客户端。
   https://github.com/QwenLM/qwen-code/pull/18247

7. **#18129 fix(managed-packages): release owned preparations after consumption** — 消费方关闭归档或打开失败时释放托管包准备资源，支持重复释放请求。
   https://github.com/QwenLM/qwen-code/pull/18129

8. **#18786 feat(web-shell): list Agent Collaboration runs in the composer chip** — 跨 runtime（`managed-host`）运行的合作代理会话统一显示为 "N other sessions" 提示。
   https://github.com/QwenLM/qwen-code/pull/18786

9. **#18799 feat(voice): configurable silence auto-stop duration and threshold** — 新增 `general.voice.silenceStopSeconds` 与 `silenceThreshold` 配置项，`0` 可关闭自动停止。
   https://github.com/QwenLM/qwen-code/pull/18799

10. **#13567 fix(core): resolve modelProviders-prefixed model selectors for subagents** — 修复子代理无法解析带 modelProviders 前缀的模型选择器，已合并上游 main 无冲突。
    https://github.com/QwenLM/qwen-code/pull/13567

## 5. 功能需求趋势
- **托管代理与 Hosted Harness 基础设施**：pull 调度提案、外部 Workspace 扩展执行、Java 控制面客户端、绑定结算等，是当前最密集的建设方向（#18514、#18114、#18247、#18777）。
- **多代理协作（Agent Collaboration / Agent Team）**：远程会话指示器、ACP 报告投递、队友 MCP 工具传递等需求集中出现（#18776、#18604、#18795）。
- **核心 agent loop 重构**：1.0 Preview 内核分片合入 main 属于长期架构主线（#17045）。
- **新 Provider 支持**：OCI Generative AI 预设、Morse 文档化等 provider 生态扩展提案持续提交（#16332、#18790）。
- **扩展生态与文档**：第三方扩展提交指引类需求（#14540）反映外部贡献者接入流程仍待明确。

## 6. 开发者关注点
- **CI 噪音与不稳定测试**：bot 自动告警占满 Issue 列表前列，deflake 类 Issue（如 #18696）显示团队已在建立自动修复机制，但 E2E 与 Managed Agent 门禁仍是主要失败来源。
- **本地/自托管模型连接受限**：`baseUrl` 安全校验误伤私有地址（#18717），以及工具名保留字导致的 API 400（#384）等校验边界问题影响实际可用性。
- **TUI 渲染回归**：v0.29.x 起终端输出重复行（#18769），属会话历史正常但渲染异常的典型回归，影响日常使用体验。
- **MCP 能力在多代理/子代理场景的传递不完整**（#18795、#384），是工具链可靠性的高频反馈点。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报（2026-11-30）

> 数据来源：github.com/Hmbown/DeepSeek-TUI（重定向至 `codewhale-hq/Codewhale`）。过去 24 小时无新 Release。

## 1. 今日速览

今日无新版本发布，社区活动集中在 **可观测性/指标（metrics）缺陷** 与 **TUI 交互修复**两条线上。指标类 Bug（子智能体用量缺失、检查上限导致无报告）与安全边界类 Issue（bash/MCP 绕过路径规则）占据高关注度；PR 侧则以外部贡献者 NieZhuZhu 的 TUI 粘贴/终端适配修复和简体中文文档同步为主。机器人首次产出每周健康摘要与安全扫描，但安全扫描因缺少 PAT 无法读取告警数据。

## 2. 版本发布

过去 24 小时无新版本。

## 3. 社区热点 Issues（10 条）

1. **#7583 health digest 2026-11-30**（机器人，2026-11-30）
   每周仓库健康摘要，并确认 `Hmbown/CodeWhale` 重定向至 `codewhale-hq/Codewhale`。置顶建议按影响排序，是了解仓库整体健康的首选入口。
   https://github.com/codewhale-hq/Codewhale/issues/7583

2. **#6011 feat(tui): usage & tool diagnostics**（15 评论，今日更新）
   指出会话成本与上下文是"黑盒"：`/tokens`、`/cost`、`/context report` 仅在会话内有效，会话结束后无法复盘。评论数最高，反映可观测性诉求强烈。
   https://github.com/codewhale-hq/Codewhale/issues/6011

3. **#6315 bug(metrics): Sub-agents 无数据源**（4 评论）
   机器上有 33 天 / 593 次 `agent` 调用，`codewhale metrics` 仍打印 `Sub-agents: (no data)` 与 `Provider usage receipts: (none recorded...)`，存在两个独立数据缺口。
   https://github.com/codewhale-hq/Codewhale/issues/6315

4. **#7578 bug(metrics): 16 MiB 检查上限导致无报告**（1 评论）
   超出 16 MiB 会话检查索引后，`codewhale metrics` 直接拒绝输出而非部分报告，且过滤在检查之后执行，影响可用性。
   https://github.com/codewhale-hq/Codewhale/issues/7578

5. **#7576 沙箱/钩子四类失效**（1 评论）
   `tool_call_before` 钩子退出码 2 不拦截子智能体、`approval_policy = "never"` 让位于 allow 规则、名为 `write`/`edit` 的规则不匹配任何操作、文件读取与其检查存在竞态。安全语义与文档/命名不符。
   https://github.com/codewhale-hq/Codewhale/issues/7576

6. **#7575 路径规则与工作区边界不覆盖 bash/MCP**（1 评论）
   路径规则、工作区边界、读取拒绝列表与仓库规则只拦截内置文件工具，同一文件可通过 `bash`、后台命令或 MCP 工具访问，且文档大多未说明。
   https://github.com/codewhale-hq/Codewhale/issues/7575

7. **#7564 上下文压缩缓存命中率低**（Windows，1 评论）
   从 `.codewhale/audit.log` 观察到压缩阶段缓存命中约 20k，而未命中约 200k~800k，直接影响成本与延迟。
   https://github.com/codewhale-hq/Codewhale/issues/7564

8. **#7203 [v0.10.3] ChatGPT 认证校验失败**（8 评论，Windows）
   浏览器登录成功后仍报 `ChatGPT token signature or identity claims failed verification`，`auth status --provider openai-codex` 状态不一致。影响登录可用性。
   https://github.com/codewhale-hq/Codewhale/issues/7203

9. **#7579 feat(stream): 传输失败的有界重试（可选）**
   14 天窗口内记录 7 次结果未知的终端回合失败（`Network error`），请求提供 opt-in 的有界重试，避免不确定性导致的失败中断。
   https://github.com/codewhale-hq/Codewhale/issues/7579

10. **#6561 [audit] 本地化/组件加固积压**（1 评论，v0.10.5）
    按组件归并的已确认发现，均为静态候选、未复现，需逐项确认后再改代码。适合作为加固工作的跟踪清单。
    https://github.com/codewhale-hq/Codewhale/issues/6561

## 4. 重要 PR 进展（10 条）

1. **#7601 fix(tui): 命令搜索支持粘贴**（OPEN）
   Ctrl+K 搜索中粘贴会追加到当前查询并立即刷新匹配；嵌入换行/Tab 转为空格，尾部换行忽略。
   https://github.com/codewhale-hq/Codewhale/pull/7601

2. **#7598 fix(tui): 会话选择器搜索与重命名支持粘贴**（CLOSED）
   将括号粘贴文本送入当前活动输入框、规范为单行并即时刷新搜索结果；Enter 通过既有流程保存重命名。
   https://github.com/codewhale-hq/Codewhale/pull/7598

3. **#7599 fix(tui): 短终端保持选中文件可见**（OPEN）
   文件选择器使用实际绘制行数计算滚动与翻页，窗口尺寸变化时将选中项带入视野，修复选中项超出可见区的问题。
   https://github.com/codewhale-hq/Codewhale/pull/7599

4. **#7597 fix(tui): 支持粘贴自定义上下文长度**（CLOSED）
   `/model` → Context → Custom 现接受括号粘贴，追加到当前值，Enter 走既有数值校验。
   https://github.com/codewhale-hq/Codewhale/pull/7597

5. **#7596 docs(zh-hans): 说明部分 metrics 报告**（CLOSED）
   修正简体中文配置指南中"16 MiB 上限即拒绝查询"的说法，改为保留已收集数据、跳过剩余记录并给出标记。
   https://github.com/codewhale-hq/Codewhale/pull/7596

6. **#7595 docs(zh-hans): 说明保存启动模型**（CLOSED）
   解释 `/model` 的两个动作：Enter 仅切换当前会话的模型与思考级别，Shift+D 同时保存为启动默认值（含模型固定校验）。
   https://github.com/codewhale-hq/Codewhale/pull/7595

7. **#7594 docs(zh-hans): 说明实时终端停靠区**（CLOSED）
   将英文实时终端指南引入中文用户指南，覆盖聚焦/切换会话、打开 shell、滚动输出、权限边界与粘贴限制。
   https://github.com/codewhale-hq/Codewhale/pull/7594

8. **#7585 docs(zh-hans): 同步内置命令表**（CLOSED）
   补齐 `/settings`、`/anchor`、`/structcopy`、`/remote-env` 及其子命令与参数说明。
   https://github.com/codewhale-hq/Codewhale/pull/7585

9. **#7592 docs(tui): 说明 composer 的 Vim 编辑**（CLOSED）
   在英文与简体中文键盘指南中记录已有的 Vim 编辑模式：启用方式、Normal/Insert 切换、编辑操作与恢复默认键位。
   https://github.com/codewhale-hq/Codewhale/pull/7592

10. **#7588 docs(config): 记录终端兼容性设置**（CLOSED）
    在英/中配置指南中记录 `bracketed_paste` 与 `synchronized_output` 的默认值、旧版 Windows 控制台回退及粘贴回退方案。
    https://github.com/codewhale-hq/Codewhale/pull/7588

## 5. 功能需求趋势

- **可观测性与成本核算**：#6011、#6315、#7578、#7564 共同指向同一方向——细化 token/成本计量（按组件、按模型、缓存命中率、工具出口、压缩成本）、跨会话持久化、部分报告容错，以及压缩阶段缓存效率。
- **安全与沙箱语义一致性**：#7575、#7576、#6561 显示社区关注"规则实际覆盖范围"与"文档/命名承诺"的差距，尤其是 bash 与 MCP 工具、子智能体、钩子阻断语义。
- **网络可靠性**：#7579 提出对结果未知的传输失败提供可选有界重试。
- **TUI 输入兼容性**：多条 PR 围绕括号粘贴在各类输入框（命令搜索、会话选择器、自定义上下文）的缺失与短终端布局，属高频小修类别。
- **文档本地化**：简体中文指南持续与英文同步（命令表、终端、Vim 编辑、metrics 说明），说明中文用户占比与维护投入上升。

## 6. 开发者关注点

- **"黑盒"体验**：会话结束后成本与上下文不可复盘，是评论数最高的问题，且现有指标命令存在"有数据但显示无数据"的缺陷。
- **安全规则的可预期性**：多处规则与命名/文档不符（`write`/`edit` 不匹配、`never` 不生效、bash 与 MCP 绕过），会削弱开发者对沙箱边界的信任。
- **失败与边界的优雅降级**：指标超限直接拒绝输出、网络结果未知即回合失败，开发者希望保留已得结果并提供可控重试。
- **Windows 平台问题集中**：认证校验失败、压缩缓存命中率低、16 MiB 上限报告等问题均在 Windows 报告，跨平台一致性需关注。
- **仓库卫生基础设施待补**：#7581 安全扫描因 `GITHUB_CODEWHALE_SECURITY_PAT` 未配置、默认凭据返回 HTTP 403，导致代码扫描与 Dependabot 告警均无法读取，需优先补齐。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*