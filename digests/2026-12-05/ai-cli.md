# AI CLI 工具社区动态日报 2026-12-05

> 生成时间: 2026-12-05 14:11 UTC | 覆盖工具: 9 个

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

# AI CLI 工具生态横向对比分析报告（2026-12-05）

## 1. 生态全景

当前 AI CLI 工具已从"能用"进入"可靠性攻坚"阶段：今日 9 个工具中，几乎所有社区讨论都围绕**代理/子代理失败、状态误报、平台兼容**展开，而非新功能竞赛。Windows 与企业受管环境（WDAC/AppLocker、Entra、ConstrainedLanguage）在 Codex、Copilot CLI、OpenCode、Pi 中同时成为最大痛点簇。与此同时，生态扩张仍在推进——OpenCode 的 LiteLLM/Antigravity 接入、Qwen Code 的多云 provider 预设、Gemini CLI 的 AST 感知工具提案，显示"多模型可插拔 + 执行层重构"是路线图主线。一个共性信号是：**失败必须可见**成为跨工具最强烈的诉求（Gemini #22323 误报成功、Codex hooks 缺失败信号、Qwen #13113 会话打不开）。

## 2. 各工具活跃度对比

| 工具 | Issues（今日更新） | PR（今日更新） | Release | 备注 |
|---|---|---|---|---|
| Claude Code | 50 条更新（全部 CLOSED） | 1 | v2.1.337 | Issues 集中清理，多带 stale/duplicate |
| OpenAI Codex | 10+ 热点（含多条新报） | 10 | 6 个 alpha（0.176.0-alpha.8~17） | alpha 密集但无变更说明；升级已有平台包缺失风险 #65881 |
| Gemini CLI | 10 条热点（多条 P1/P2） | 10 | v0.73.0-nightly | Docker 重构为 Node 22 多阶段 |
| GitHub Copilot CLI | 10+ 热点 | 1（Dependabot） | 3 个（v1.0.122-1/-0、v1.0.121） | PR 活动极低 |
| Kimi Code CLI | 0 | 0 | — | 过去 24 小时无活动 |
| OpenCode | 10 条热点 | 10 | v2.4.5 | MCP 断连保持可用 |
| Pi | 10 条热点 | 5 | 无 | 多条以 untriaged/no-action 关闭 |
| Qwen Code | 10 条热点（多条 P1） | 10 | 无 | CI 失败类 Issue 霸榜（单条 231 评论） |
| DeepSeek TUI | 5（全部列出） | 11 | 无 | Issue 不足 10 条，PR 以依赖更新为主 |

数据说明：Claude Code 的 50 条为清理性更新（全部 CLOSED），与 Codex/Gemini 的开放讨论不具可比性；Codex alpha 版本 Release 说明仅含版本号，无变更内容。

## 3. 共同关注的功能方向

- **长任务/代理可靠性**：Gemini（#22323 子代理中断误报成功、#21409 通用代理永久挂起）、Codex（#55485 未完成工作需跨中断存活、#34289 hooks 缺失败信号）、Qwen（#18489 守护进程事件循环冻结）、Claude Code（#86200 后台 subagent 卡死、#88556 冷启动注册失败）、Pi（#12846 长工具调用阻塞消息投递）。这是覆盖工具最多、最一致的方向。
- **Windows 平台稳定性**：Codex（#35940 沙箱会话泄漏、#53650 Browser Use 启动失败）、Copilot CLI（#4683/#5679 PowerShell ConstrainedLanguage）、OpenCode（#52266 控制台黑窗第三次上报、#68070 西里尔文路径）、Pi（#9129 进程树未杀、#7547 101 评论大讨论）。
- **模型/provider 可插拔与回退**：OpenCode（#65419 Antigravity、#68347 LiteLLM、#48991/#68447 模型回退链）、Qwen（#16332 OCI 预设、MiniMax-M4、Gemma 3/4 图像输入）、Pi（#12769 迁移 Interactions API、#10416 Stateless MCP）、Copilot CLI（#5413 子代理模型可用性不一致）。
- **安全与权限加固**：Qwen（#18874 子代理转录仅属主权限、#18397 CVE 审计失败、#18408 CodeQL 中断）、DeepSeek TUI（#7690 安全扫描因缺 PAT 无法读取告警）、Copilot CLI（组织可强制 allow-all 必须配沙箱，v1.0.122-1）。
- **可观测性与用量透明度**：OpenCode（#68429 会话上下文用量端点）、DeepSeek TUI（#7650 metrics 展示 cache 命中率与 reasoning、#5581 计数器持久化）、Qwen（#19129 缓存命中率诊断）、Copilot CLI（#5666 恢复完整推理输出）。
- **交互体验与配置一致性**：Copilot CLI（#92 `/ask` 纯问答模式 👍10、#5678 `--add-dir` 在 ACP 下失效、#5440 插件规则静默忽略）、Gemini（#21968 skills/子代理需显式指令才触发、#22267 浏览器代理忽略 settings 覆盖）、Claude Code（#76092 终端标题控制、#88435 ToolSearch 语义与文档不一致）。

## 4. 差异化定位分析

- **Claude Code**：成熟的插件/终端集成路线（`/plugin install <git address>`、mod 面板）。其 Issues 以清理为主，功能侧重 TUI 可定制、IDE 集成、权限文件规模扩展性（#88556 348KB 权限项致冷启动失败）。目标用户偏重度开发者，痛点从"功能"转向"配置扩展性与环境假设"。
- **OpenAI Codex**：Rust 内核 + 密集 alpha 迭代，PR 集中在底层打磨（PTY 安全 #65872、远程 hook 分块 #65892、goal 命名空间 #65829、web 搜索后端切换 #65815）。面向企业/桌面端，但分发链路（npm 静默失败 #41283、平台包缺失 #65881）与 Windows 沙箱是实现落地的主要障碍。
- **Gemini CLI**：Agent 子系统是绝对重心，并有明确的架构级提案（#19873 零依赖 OS 沙箱 + 意图路由、#22745 AST 感知代码库映射）。技术路线偏向"利用模型原生 bash 能力 + 结构化代码理解"，目标用户看重代理编排与可评审性。
- **GitHub Copilot CLI**：最鲜明的企业治理定位——组织可强制沙箱式 allow-all、OpenTelemetry 滚动导出、MCP 工作区独立加载。目标用户为企业受管环境，代价是 Windows 强管控场景兼容问题集中。
- **OpenCode**：生态对接最激进（LiteLLM、Antigravity、ACP 双向驱动、OIDC SSO、`.well-known` 组织配置、PayPal），v2.4.5 主打 MCP 断连韧性。定位偏"多模型中立客户端 + 企业自托管"。
- **Qwen Code**：工程效能导向，Issues/PR 高度集中于 CI 提速、打包体积门禁、转录索引加速（#19163 多线程 Rust 剪枝器）。技术栈最深（Rust helper、bwrap 沙箱、无状态 Harness），同时向非 Qwen 模型生态扩展。
- **Pi**：扩展 API 与性能优化并重（#12837 长会话 O(n) 开销、#12845 热路径正则、#12831 受管设置草案），偏扩展开发者与本地化部署。
- **DeepSeek TUI**：规模最小，聚焦可观测性（metrics 文本报告）与 provider 接入，产品化诉求（#4986 一等桌面应用）尚在讨论。
- **Kimi Code CLI**：今日无活动，无法评估。

## 5. 社区热度与成熟度

**热度第一梯队**：Codex（#36040 iOS Remote 回归 138 评论、#48500 👍28）、Gemini CLI（代理类 P1/P2 密集，👍8–9 的高赞 Issue）、Copilot CLI（#92 👍10、#3518 👍12）、OpenCode（#65419 👍19、#52266 👍8 + 20 评论）、Pi（#7547 Windows 大讨论 101 评论）。

**成熟度观察**：
- **进入维护/清理期**：Claude Code（50 条 Issues 全部 CLOSED，多为 stale/duplicate；仅 1 条 PR），并出现"部分提案长期未响应"的迹象（#74664 因 stale 未采纳）。
- **快速迭代期**：Codex（24 小时 6 个 alpha）、Copilot CLI（3 个版本）、OpenCode（v2.4.5 + 10 个功能 PR）、Qwen Code（10 个工程 PR，多条直指 P1）。
- **CI 噪音偏高的项目**：Qwen（#18342 单条 231 评论、#18258 170 评论的自动开单）、Pi（大量 untriaged/no-action 关闭）。这类数据影响"真实需求"的识别，阅读时需区分。
- **Kimi Code CLI 今日无任何活动**，不宜作热度判断。

## 6. 值得关注的趋势信号

1. **"失败可见性"正在成为质量基线**：多个工具出现"错误被包装成成功"（Gemini #22323）、"挂起无限等待"（#21409）、"静默失败退出 0"（Codex #41283）。对开发者的参考：评估工具时应把"失败信号是否可编程捕获"（hooks 载荷、退出码、事件 ID）列为选型指标，而非只看功能表。
2. **hooks/事件系统成为自动化关键路径，但语义仍不完整**：Codex 缺 PostToolUse 失败信号、多会话下 TMUX_PANE 归属错误；Gemini 新增 tool_call_id 配对（#30491）。依赖 hooks 构建 CI/审批流的团队需预留事件归属与失败信号的补偿逻辑。
3. **Windows 与受管企业环境是生态级短板**：四个工具同日出现 Windows 相关问题，且 OpenCode #52266 为第三次重复上报。企业部署应以 Windows + WDAC/AppLocker + 非 ASCII 路径作为验收场景。
4. **模型回退链与多 provider 从需求变为实现**：OpenCode #68447、LiteLLM #68347；Qwen 多云预设。但 OpenCode #68457 揭示"自动压缩在 `switchModel()` 后仍重试旧 provider"——回退逻辑的一致性仍需验证，不能默认可用。
5. **协议层向结构化与无状态演进**：Pi 请求 Stateless MCP 双代际支持（#10416）、Gemini AST 感知工具提案、Qwen 无状态 Harness Action parking（#18149）。这预示着下一阶段的性能优化不在模型侧，而在"减少轮次与上下文膨胀"的工具层设计。
6. **供应链与依赖安全暴露系统性盲点**：Codex npm 平台包缺失、Pi undici 精确锁定致安全公告无法规避（#12835/#12834）、Qwen CVE 审计与 CodeQL 扫描中断、DeepSeek TUI 安全扫描缺 PAT 权限。对决策者的建议：把"依赖可升级性"与"安全扫描可用性"纳入工具准入评估，而非仅看功能。

---

*说明：以上分析严格基于所提供各工具日报内容；提及的评论数、点赞数、版本号、Issue/PR 编号均为原文数据，未作外部补充。Release 变更细节在 Codex alpha 系列中以原文"仅版本号、无变更说明"为准。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告（数据截止 2026-12-05）

> 说明：本次提供的 PR 数据中评论数字段为 undefined，故「热门 Skills 排行」以 PR 的更新活跃度、影响范围与跨条目关联度作为关注度代理指标；Issues 部分使用真实评论数。所有状态均来自提供材料。

---

## 1. 热门 Skills 排行

材料中没有任何 PR 显示 merged 状态，以下均为 **OPEN**。按社区讨论强度和生态影响排序：

1. **skill-creator 系列修复**（PR #1298、#1681、#1997；关联 Issue #1352、#556）
   功能：修复官方 skill 创建工具的触发器评估。触发评估存在假阴性（多个 worker 命令探测竞争、Windows 下 select() 失败）、直接运行 `package_skill.py` 报 `ModuleNotFoundError`、YAML frontmatter 标量解析错误导致元数据与 SKILL.md 不一致。
   讨论热点：评估可靠性——多个独立 Issue 报告触发率接近 0%。
   状态：OPEN｜https://github.com/anthropics/skills/pull/1298 ｜ #1681 ｜ #1997

2. **mcp-builder 兼容 mcp>=2**（PR #1742）
   功能：适配 `streamablehttp_client` 重命名为 `streamable_http_client`，并经由 `create_mcp_http_client` 配置自定义 HTTP headers。
   讨论热点：跟进 Issue #1668，反映 MCP SDK 升级对技能维护的冲击。
   状态：OPEN｜https://github.com/anthropics/skills/pull/1742

3. **webapp-testing 安全与正确性**（PR #1980、#1976）
   功能：#1980 移除 `with_server.py` 中的 `shell=True` 以消除命令注入风险；#1976 修正 `element_discovery.py` 对 textarea/select 的错误识别。
   讨论热点：面向浏览器测试的技能同时涉及安全与元素识别。
   状态：OPEN｜https://github.com/anthropics/skills/pull/1980 ｜ #1976

4. **document-typography**（PR #514）
   功能：对生成文档做排版质量控制——孤行（1-6 词换行）、寡行段落（标题困于页底）与编号错位。
   讨论热点：针对“AI 生成文档质量”的通用痛点。
   状态：OPEN｜https://github.com/anthropics/skills/pull/514

5. **docx / xlsx 文档技能修复**（PR #1792、#1734、#2019；关联 Issue #2018）
   功能：LibreOffice 超时须报错并校验修订标记；检测孤立批注；解析工作表作用域定义名以避免外部链接漏报；Issue #2018 指出合并 run 会写出非法 XML。
   讨论热点：Office 文档脚本的正确性与静默失败。
   状态：OPEN｜https://github.com/anthropics/skills/pull/1792 ｜ #2019 ｜ #1734

6. **pyxel 复古游戏技能**（PR #525）
   功能：用 Python 创建、调试、验证复古游戏，支持无头输入驱动运行与逐帧检查。
   讨论热点：创建时间较早（2026-03），更新活跃至 2026-11。
   状态：OPEN｜https://github.com/anthropics/skills/pull/525

7. **算法艺术 wrapAround 修复**（PR #1977，Fixes #1897）
   功能：旧实现对所有负值返回 max、超上限返回 0，改为取模并处理负数，结果落在 [0, max)。
   讨论热点：明显的逻辑缺陷修复，含 #1891/#1809 同作者同批次修复。
   状态：OPEN｜https://github.com/anthropics/skills/pull/1977

8. **claude-api 文档更新**（PR #1950；关联 Issue #1487）
   功能：Python 工具运行器已支持 SDK 1.1.0 的 `pause_turn` 自动恢复；Issue #1487 报告该技能单次工具调用注入约 156k tokens 耗尽上下文。
   讨论热点：文档滞后与上下文成本。
   状态：OPEN｜https://github.com/anthropics/skills/pull/1950

---

## 2. 社区需求趋势（源自 Issues）

- **安全与信任边界（最热）**：Issue #492（46 条评论）——社区技能以 `anthropic/` 命名空间分发，冒充官方技能，存在获取过高权限的风险。https://github.com/anthropics/skills/issues/492
- **团队级技能共享与分发**：Issue #228（17 条评论）——希望 Claude.ai 内支持组织级技能共享，免去下载 .skill 文件、经 Slack/Teams 手动上传的流程；Issue #189 报告 document-skills 与 example-skills 内容重复，造成上下文重复。https://github.com/anthropics/skills/issues/228 ｜ #189
- **技能评估与触发可靠性**：Issue #556（13 条）`claude -p` 触发率 0%；Issue #1352 并行 worker 交叉匹配 UUID 导致假阴性。https://github.com/anthropics/skills/issues/556 ｜ #1352
- **上下文与记忆管理**：Issue #1329 提议 `compact-memory` 符号化记法压缩代理状态；#1487 反映上下文被单次注入耗尽。https://github.com/anthropics/skills/issues/1329 ｜ #1487
- **AI 输出质量门控与治理**：Issue #1385 三段式质量门流水线；Issue #412 提议 agent-governance（策略执行、威胁检测、信任评分、审计）；#202 批评 skill-creator 更像人类文档，指令风格浪费 token。https://github.com/anthropics/skills/issues/1385 ｜ #412
- **技能元数据规范**：Issue #2064 指出 theme-factory 描述只说“做什么”未说“何时用”。https://github.com/anthropics/skills/issues/2064
- **平台功能（非 Skills 本体）**：Issue #1143 账号邮箱变更（21 👍，本批最高赞）。https://github.com/anthropics/skills/issues/1143

> 注意：材料中未出现“代码审查”“测试生成”作为独立需求方向的相关条目，故不作推断。

---

## 3. 高潜力待合并 Skills（评论活跃、未合并）

材料中所有 PR 均无评论数，以下按更新活跃度、跨条目关联和明确修复（Fixes #）筛选：

- **PR #1977 / #1976 / #1975**（作者 gerardrecinto）：分别 Fixes #1897、#1891、#1809，均更新于 2026-10-18 至 10-27，范围小、修复明确，最可能优先落地。https://github.com/anthropics/skills/pull/1977 ｜ #1976 ｜ #1975
- **PR #1742**：修复 #1668，更新至 2026-10-08。https://github.com/anthropics/skills/pull/1742
- **PR #2019**：修复 #2013，更新至 2026-11-03。https://github.com/anthropics/skills/pull/2019
- **PR #1730**（作者 GISWLH）：替换 academy-guide 的 2 个 404 链接并用 curl 验证 200，更新至 2026-12-02，是本批最新更新。https://github.com/anthropics/skills/pull/1730
- **PR #1681**（作者 Kuldeeep18）：修复直接运行 package_skill.py 的报错，更新至 2026-11-19。https://github.com/anthropics/skills/pull/1681
- **PR #2108**（作者 marlon-agents）：在 README 说明文档技能的参考状态与同步关系，引用导出里程碑 #1447、#330，更新至 2026-11-03。https://github.com/anthropics/skills/pull/2108

新增技能类待合并项：PR #1771（proofcore-contract-auditor，Solidity/Rust 合约静态分析 + TON 链上存证）、#1245（Notion 规格转实现 + 量化简历审计）、#1703（md2video-audio，Markdown 转带旁白 MP4）、#1615（scnet-hpc，SSH + Slurm 集群操作）。

---

## 4. Skills 生态洞察

**一句话总结：社区当前最集中的诉求是“可信与可控”——既要防止技能冒充官方、修复评估/触发与文档脚本的静默错误，也要团队级共享和更省的上下文占用；新增技能提案的呼声远低于对质量、安全与分发治理的改进需求。**

---

*附带说明：本批 Issue 中存在与 Skills 本体无关的账户功能请求（#1143、#62），已在报告中标注为平台层面问题，未纳入技能需求趋势。*

---

# Claude Code 社区动态日报（2026-12-05）

> 数据来源：github.com/anthropics/claude-code（过去 24 小时更新）

## 1. 今日速览

今日新增 Release v2.1.337，主要优化了 mod 面板交互与终端内 `/plugin install` 的 Git 地址安装能力。Issues 端 50 条更新全部为 CLOSED 状态，其中多数带有 `stale` 或 `duplicate` 标签，说明清理动作集中发生。唯一开放动作来自自动清理流程的 PR #112684，它将把“标记 stale”与“发布通知”合并为同一操作。

## 2. 版本发布

**v2.1.337**
- mod 面板新增 `overflowY="scroll"`；在 `ui.key` 中加入 unbound chords（未绑定按键组合）；为运行中的 `Progress` 增加 spinner；mod 的 Markdown 中文件路径变为可点击。
- 终端新增 `/plugin install <git address>`：可直接输入或粘贴 `git@`、`https://` 或 `owner/repo` 形式的地址进行安装。
- 链接：anthropics/claude-code Release v2.1.337

## 3. 社区热点 Issues（10 条）

1. **#57295 [CLOSED] Claude 以 @Human 呼叫项目所有者，但所有者正是该用户**（28 评论）
   模型行为在 @ 提及上出现角色误认，是评论数最高的问题，说明模型对“人类身份”的指代逻辑受到关注。
   链接：anthropics/claude-code Issue #57295

2. **#57853 [CLOSED] Bun 1.3.14 JSC GC segfault（SlotVisitor::drain），AMD Ryzen 5 5500 / Linux x86_64_baseline**（22 评论）
   所有平台二进制表现一致，涉及打包/运行时底层稳定性，且带 `has repro`，对 Linux 用户影响面大。
   链接：anthropics/claude-code Issue #57853

3. **#82092 [CLOSED] Apps gateway 下发的 `otlpEndpoint` 缺少 `otlpHeaders`，Desktop 遥测全部因 `missing_token` 被拒**（19 评论，👍7）
   本次列表中点赞最高，且是完整链路（网关配置 → 遥测）问题，直接影响企业侧可观测性。
   链接：anthropics/claude-code Issue #82092

4. **#76092 [CLOSED] 请求提供禁用/自定义终端标题的设置**（👍5）
   终端标题被持续改写且无法控制，是体验类需求中呼声最高的一条。
   链接：anthropics/claude-code Issue #76092

5. **#88435 [CLOSED] ToolSearch 的 `+term` 前缀同时匹配描述，未实现“必须出现在名称中”**
   文档语义与实现不一致，影响工具检索的可预期性，属 API 契约类缺陷。
   链接：anthropics/claude-code Issue #88435

6. **#88434 [CLOSED] macOS 上 `--print` 报 “Not logged in”：Keychain OAuth 查找依赖 `$USER` 且无 uid 兜底**
   非交互场景下的认证脆弱性，对 CI/脚本化调用影响明显。
   链接：anthropics/claude-code Issue #88434

7. **#88556 [CLOSED] `settings.local.json` 体积过大（348KB / 2438 条权限项）导致冷启动后自定义 subagents 注册失败**
   权限文件规模触发冷启动回归，对重度用户与多 subagent 工作流是实质阻塞。
   链接：anthropics/claude-code Issue #88556

8. **#86200 [CLOSED] 后台 subagent 在首次工具调用前卡死，无法自恢复，需手动 kill**
   Agents 后台执行的可靠性问题，与 #88556 共同指向 subagent 生命周期管理。
   链接：anthropics/claude-code Issue #86200

9. **#86607 [CLOSED] 会话重命名不传播到已连接的 Remote Control 会话**
   跨端状态同步缺陷，影响桌面端与移动端协同场景。
   链接：anthropics/claude-code Issue #86607

10. **#88538 [CLOSED] WSL2 下 `~/.claude/commands/` 经 symlink 指向 drvfs 时，非交互式会话完全不可见**
    常见 WSL2 配置下的命令/技能加载失效，反映跨文件系统路径处理的边界问题。
    链接：anthropics/claude-code Issue #88538

## 4. 重要 PR 进展（1 条）

1. **#112684 [CLOSED] sweep 标记 stale 时同步在 Issue 下评论**
   变更点：在添加 stale 标签的同时发布 stale 通知，且单次运行最多标记 100 个 Issue。这是本次唯一 PR，解释了今日 Issues 更新集中且多为 `stale` 的原因。
   链接：anthropics/claude-code PR #112684

> 说明：过去 24 小时内仅 1 条 PR 更新，无法凑足 10 条；以上为全部 PR 动态。

## 5. 功能需求趋势

从全部 Issues 的标签与内容看，社区关注集中在以下方向：

- **Agent / Subagent 可靠性**（area:agents）：后台执行卡死、冷启动注册失败，是新增痛点最密集的区域。
- **权限与配置规模**（area:permissions）：`settings.local.json` 增大后的性能与正确性问题开始显现。
- **IDE 集成**（area:ide, platform:vscode）：Windows/VSCode 下终端面板、快捷键、状态栏等交互问题反复出现。
- **TUI / 终端体验**（area:tui, area:statusline, keybindings）：状态行渲染、终端标题控制、按键组合拦截等，偏向可定制性诉求。
- **打包与运行时稳定性**（area:packaging）：Bun/JSC segfault、长时间会话崩溃，跨 Linux 与 Windows 均有报告。
- **认证与跨端协同**（area:auth, area:desktop）：OAuth 环境依赖、会话状态不传播。
- **技能/命令加载**（area:skills）：WSL2 symlink 等跨文件系统场景。

（未见新模型支持类议题出现在本次数据中。）

## 6. 开发者关注点

- **稳定性优先**：Bun 运行时 segfault 与后台 subagent 卡死是最具破坏性的两类问题。
- **状态不一致**：文档描述与实现不一致（ToolSearch `+term`），以及跨端状态不传播（会话重命名）。
- **配置扩展性**：权限文件变大后引发冷启动失败，重度用户缺乏扩容方案。
- **环境假设过强**：依赖 `$USER` 的 Keychain 查找、对 symlink 路径的可见性、Windows 用户名含空格导致崩溃，均属环境边界假设不足。
- **可定制性**：终端标题、按键绑定、每轮 token/时间用量持久化（#74664）等控制权需求明确，但相关 Issue 多已被标记 `stale`，说明部分提案未被采纳或长期未响应。

---

*注：本次数据中所有 Issues 均为 CLOSED，部分带 `stale`、`duplicate`、`invalid` 标签；上述重要性判断基于评论数、点赞数与标签，不含官方处置结论。*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报（2026-12-05）

## 1. 今日速览

今日最显著的是 **0.176.0-alpha 系列密集发布**（alpha.8 至 alpha.17 共 6 个），但新版 npm 升级已出现缺失平台包的问题（#65881）。社区侧，iOS Remote 只显示近期对话的回归问题（#36040）以 138 条评论高居讨论榜首；同时大量 PR 集中在 agent/goal 工具、远程 hook 传输与 PTY 安全性的底层打磨上。

## 2. 版本发布

过去 24 小时发布 6 个 alpha 预发布版本，Release 说明均仅为版本号，未提供变更细节，无法从中提炼具体更新内容：

- rust-v0.176.0-alpha.17
- rust-v0.176.0-alpha.16
- rust-v0.176.0-alpha.15
- rust-v0.176.0-alpha.14
- rust-v0.176.0-alpha.9
- rust-v0.176.0-alpha.8

相关风险：Issue #65881 报告升级到 0.176.0-alpha.16 时提示成功，但 macOS x64 平台包不完整，`codex --version` 报缺失可选依赖。建议使用该系列前先确认平台包。
链接：openai/codex Issue #65881

## 3. 社区热点 Issues（10 个）

1. **#36040 iOS Remote 只列出有近期对话的项目（回归）** — 138 条评论，👍7。iOS 端通过 Remote Control 连接 macOS 主机时项目列表异常，是当前评论量最大、影响面最广的回归问题。
   https://github.com/openai/codex/issues/36040

2. **#35940 Windows `codex sandbox` 每次调用泄漏一个登录会话** — 24 条评论，👍4。lsass 持续增长直至需要重启，属严重资源泄漏，影响 Windows CLI 长期使用。
   https://github.com/openai/codex/issues/35940

3. **#64598 HTTP 200 后流关闭并提示"模型容量已满"，重试约 300s** — 24 条评论。六天内成功率仅 46%，严重影响桌面端采样稳定性。
   https://github.com/openai/codex/issues/64598

4. **#48500 托管 app-server 的 hooks 沿用首个客户端的 TMUX_PANE（0.157 回归）** — 23 条评论，👍28（本批最高点赞）。hooks 事件被错误归属到其他终端面板，影响多会话用户。
   https://github.com/openai/codex/issues/48500

5. **#34289 PostToolUse 载荷缺少失败信号，PostToolUseFailure 从不触发** — 15 条评论。hooks 无法区分工具调用成功与否，阻碍依赖 hooks 的自动化工作流。
   https://github.com/openai/codex/issues/34289

6. **#55485 功能请求：未完成工作须能跨中断存活（持久化 Job 状态、安全恢复、工作区校验）** — 7 条评论。直指长时间运行工程任务的核心可靠性缺口，并询问路线图。
   https://github.com/openai/codex/issues/55485

7. **#44236 GitHub `@codex review` 把合法 PR-head SHA 误判为缺失 ref** — 6 条评论。导致 PR 代码审查无法启动，影响 CI/协作流程。
   https://github.com/openai/codex/issues/44236

8. **#41283 `npm install` 平台包下载失败仍退出 0，留下损坏的 CLI** — 6 条评论。安装静默失败，用户难以定位问题，与今日 #65881 同属分发链路隐患。
   https://github.com/openai/codex/issues/41283

9. **#56698 功能请求：恢复 Codex Desktop 内与项目无关的 Quick Chat 弹窗** — 4 条评论，👍13。无需离开当前工作即可快速提问，是讨论度较高的体验类需求。
   https://github.com/openai/codex/issues/56698

10. **#53650 Windows 上 Browser/Computer Use 启动 MXC 报 0x80070005** — 6 条评论。桌面端浏览器与计算机使用功能在 Windows 上无法启动，影响核心能力可用性。
    https://github.com/openai/codex/issues/53650

其他值得留意：#19215（GPT 5.5 额度过早耗尽）、#51976（按 5 小时/每周用量阈值自动暂停目标）、#65860（当日新报"模型容量已满"）、#64571（Windows 主机远程控制看不到项目）。

## 4. 重要 PR 进展（10 个）

以下 PR 均为 copyberry[bot] 于 2026-12-05 提交并已关闭（CLOSED）：

1. **#65892 分块传输大型远程 hook 输入** — 避免单次写入的 JSON 经 Base64 编码后超出 exec-server 传输限制，改为每块最大 10 MiB 换行分隔分块发送。
   https://github.com/openai/codex/pull/65892

2. **#65872 启动 PTY 进程时拒绝无效工作目录** — 修复工作目录缺失时 PTY 可能落到用户主目录、导致命令操作意外文件的问题。
   https://github.com/openai/codex/pull/65872

3. **#65866 对 V3 agents 遵循 direct-message 设置** — 修复启用 `disable_direct_message` 后 `send_message` 仍可用的问题。
   https://github.com/openai/codex/pull/65866

4. **#65829 将 goal 工具归入 `goals` 命名空间** — `create_goal`/`get_goal`/`update_goal` 以限定名注册与执行，统一进度跟踪。
   https://github.com/openai/codex/pull/65829

5. **#65815 app-server 客户端可按线程选择 web 搜索后端** — 新增实验性 `useSearchMcp` 参数（thread/start、resume、fork），在 Search MCP 与其他后端间切换。
   https://github.com/openai/codex/pull/65815

6. **#65814 上报允许放行的 UserPromptSubmit hook 消息** — 此前 hooks 只能在阻断时报告原因，现在放行提示时也可携带原因消息。
   https://github.com/openai/codex/pull/65814

7. **#65812 默认从模型可见目录中省略 skill 描述** — 使 `omit_skill_descriptions` 稳定并默认开启，目录仅保留 skill 名称与路径/执行器定位。
   https://github.com/openai/codex/pull/65812

8. **#65811 默认使用精简的独立 web 搜索说明** — 按当前步骤模型 slug 选择 `web.run` 描述，保留选定模型的示例与用法提示。
   https://github.com/openai/codex/pull/65811

9. **#65810 托管网关注册时允许已批准的推理提供方** — 修复注册托管网关后推理被固定到网关、管理员无法提供其他推理提供方的问题。
   https://github.com/openai/codex/pull/65810

10. **#65807 在生命周期事件与历史中保留客户端 turn ID** — 修复恢复后难以将记录轮次与发起请求对应的问题。
    https://github.com/openai/codex/pull/65807

其他：#65817（Guardian 上下文纳入文件型工具音频转写）、#65816（TUI 状态行显示已暂存的 Cloud 模型选择）、#65808（将 TUI 转录历史编辑移入 ThreadView）、#65835（工作负载身份与 helper 配置错误提示）。

## 5. 功能需求趋势

- **长任务可靠性**：持久化 Job 状态、中断后安全恢复、工作区重校验（#55485）；长任务反复无提示停止（#58929）。
- **配额与限流可控性**：按 5 小时/每周用量阈值自动暂停目标（#51976）；限流/容量错误影响正常使用（#19215、#64598、#65860）。
- **hooks 能力完善**：失败信号缺失（#34289）、多会话环境下事件归属错误（#48500）。
- **桌面端与远程控制体验**：Remote Control 项目/对话可见性（#36040、#64571）；恢复项目无关的 Quick Chat（#56698）。
- **Windows 平台稳定性**：沙箱资源泄漏（#35940）、MXC 沙箱与 Browser/Computer Use 启动失败（#61996、#53650）。
- **分发与安装健壮性**：npm 静默失败与平台包缺失（#41283、#65881）。

## 6. 开发者关注点

- **Windows 是当前痛点最集中的平台**：沙箱会话泄漏、MXC 沙箱 PowerShell/Python 探测异常、浏览器与计算机使用启动失败等多条问题并存。
- **回归问题占比高**：多条 Issue 明确标注版本回归（0.157 hooks、iOS Remote），开发者对版本升级的信心受影响。
- **hooks 与 agent 编排已成为自动化关键路径**，但失败信号与事件归属仍不可靠。
- **安装/升级链路缺乏失败校验**：成功退出码掩盖损坏安装，建议在升级后显式校验平台包。
- **限流与容量错误的可解释性不足**：HTTP 200 后断流、约 300s 重试、成功率偏低，直接影响生产可用性判断。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报（2026-12-05）

## 今日速览

今日发布 v0.73.0 夜间构建，Docker 镜像重构为基于 Node 22 的多阶段干净运行时，并捆绑 CLI。社区讨论几乎被 Agent 子系统主导：子代理失败被误报为成功、通用代理挂起、浏览器代理配置失效等 P1/P2 缺陷持续发酵，同时 AST 感知工具、零依赖沙箱等架构级提案获得较多评论。

## 版本发布

**v0.73.0-nightly.20261205.g8ba1fdb29**（夜间构建）
- Docker 打包重构：在干净的 Node 22 多阶段运行时上直接分发捆绑 CLI，减少镜像污染（PR #30601）
- 依赖维护：更新工作区依赖与沙箱运行时版本锁定（同一作者 DavidAPierce）

## 社区热点 Issues

1. **#22323 [P1] 子代理 MAX_TURNS 中断被误报为 GOAL 成功** —— `codebase_investigator` 尚未做任何分析即触及轮次上限，却返回 `status: "success"` / `Termination Reason: "GOAL"`，掩盖了中断事实。这是可靠性可信度问题，14 条评论为今日最高。
   https://github.com/google-gemini/gemini-cli/issues/22323

2. **#21409 [P1] 通用代理（generalist agent）永久挂起** —— 连创建文件夹这类简单操作也会卡死，最长等待一小时。8 条评论、8 个 👍，是今日点赞最高的 Issue，说明受影响用户面广。
   https://github.com/google-gemini/gemini-cli/issues/21409

3. **#19873 [P2] 借助模型 bash 亲和力：零依赖 OS 沙箱 + 执行后意图路由** —— 提案认为 Gemini 3 原生擅长串联 grep/sed/awk 等 POSIX 工具，应围绕此设计沙箱与路由，减少对专有工具的依赖。架构层面讨论，9 条评论。
   https://github.com/google-gemini/gemini-cli/issues/19873

4. **#22745 [P2] 评估 AST 感知的文件读取、搜索与代码库映射** —— EPIC 议题，目标是通过单次工具调用精确读取方法边界以缩短轮次。配套提案 #22746 建议以 tilth 或 glyph 作为起点。
   https://github.com/google-gemini/gemini-cli/issues/22745

5. **#21968 [P2] Gemini 不会主动使用 skills 与子代理** —— 用户反馈必须显式指令才会触发自定义 skill/子代理，即使任务高度相关。这直接影响代理编排能力的实际价值。
   https://github.com/google-gemini/gemini-cli/issues/21968

6. **#22267 [P2] 浏览器代理忽略 settings.json 覆盖（如 maxTurns）** —— AgentRegistry 之外的配置读取路径存在缺陷，导致浏览器代理行为无法通过全局/项目配置调整。
   https://github.com/google-gemini/gemini-cli/issues/22267

7. **#21983 [P1] 浏览器子代理在 Wayland 下失败** —— Linux Wayland 环境兼容性缺陷，属于环境适配类的明确阻断问题。
   https://github.com/google-gemini/gemini-cli/issues/21983

8. **#24246 [P2] 工具数超过 128 时报 400 错误** —— 启用工具过多时触发 API 400，期望代理能更智能地裁剪工具作用域。工具生态扩张后的规模化问题。
   https://github.com/google-gemini/gemini-cli/issues/24246

9. **#22672 [P2] 代理应抑制破坏性操作** —— 模型在复杂 git 操作中偶尔使用 `git reset` 或 `--force`，即使在存在更安全替代方案时，涉及分支与数据库等资源的安全性。
   https://github.com/google-gemini/gemini-cli/issues/22672

10. **#22598 [P3] 子代理轨迹应可通过 `/chat share` 查看** —— 轨迹已由 chat recording 服务保存但难以访问，影响子代理行为的评审与评估。
    https://github.com/google-gemini/gemini-cli/issues/22598

## 重要 PR 进展

1. **#30638 `fix(core)`：为 web_fetch 增加整体超时并在中止时停止回退** —— 增加 120 秒总时限，覆盖重试、回退 HTTP 抓取、响应体读取与摘要生成，超时后立即终止回退链。
   https://github.com/google-gemini/gemini-cli/pull/30638

2. **#30640 `fix(cli)`：mcp add 的 `-e` 环境变量解析保留 `=` 与空值** —— 此前 `split('=')` 会静默截断含多个等号的值，修复数据损坏问题（已关闭）。
   https://github.com/google-gemini/gemini-cli/pull/30640

3. **#30639 `fix(cli)`：拆分 mcp add 中逗号分隔的 `--include-tools` / `--exclude-tools`** —— 文档声明为逗号列表，但 yargs 原样存储，导致过滤失效（已关闭）。
   https://github.com/google-gemini/gemini-cli/pull/30639

4. **#30635 `fix(cli)`：deleteSession 要求严格数字索引** —— 避免 UUID 未命中时回退到 `parseInt`，防止误删其他会话。
   https://github.com/google-gemini/gemini-cli/pull/30635

5. **#30634 `fix(scripts)`：敏感关键字检查保留精确 Git 路径** —— Git 会对特殊文件名加引号，此前被跳过的文件从未接受禁用 model id 检查。
   https://github.com/google-gemini/gemini-cli/pull/30634

6. **#29859 `fix(cli)`：在任务树中显示执行中的子代理工具调用** —— 非根调度器更新保留 `executing` 状态，修复子代理工作在执行期间从 UI 消失的问题（已关闭）。
   https://github.com/google-gemini/gemini-cli/pull/29859

7. **#30632 `fix(cli)`：终端设置支持 JSONC** —— `/terminal-setup` 现可接受含注释与尾逗号的 VS Code 键位配置文件，并保留已有绑定与注释。
   https://github.com/google-gemini/gemini-cli/pull/30632

8. **#30496 `fix(cli)`：检查点恢复失败时保留历史并停止重放** —— 恢复失败后不再回放检查点中的工具调用，避免二次副作用。
   https://github.com/google-gemini/gemini-cli/pull/30496

9. **#29239 `fix(cli)`：修复窄宽度下 ghost text 换行死循环** —— `getGhostTextLines` 的 while 循环在单词宽度超过输入宽度时无法收敛，属高优先级 UI 稳定性修复。
   https://github.com/google-gemini/gemini-cli/pull/29239

10. **#30491 `feat(hooks)`：BeforeTool/AfterTool 钩子输入中加入 tool_call_id** —— 使钩子可按 id 配对同一调用的前后事件，无需依赖顺序推断。
    https://github.com/google-gemini/gemini-cli/pull/30491

## 功能需求趋势

- **代理编排与可靠性**：子代理、通用代理、浏览器代理是绝对重心，涉及状态上报准确性、轮次限制、配置生效与并发会话接管（#22232）。
- **代码理解能力升级**：AST 感知的读取、搜索与代码库映射（#22745、#22746）指向用结构化分析替代逐行扫描以降低轮次消耗。
- **沙箱与执行模型**：零依赖 OS 沙箱（#19873）、Docker 镜像精简，显示对与模型原生 bash 能力匹配的执行层有明确诉求。
- **可观测性与评估**：子代理轨迹分享（#22598）、行为评估用例（#22465 建议新增 vite 交互场景 eval）、钩子事件配对，均服务于可评审性。
- **工具规模治理**：超量工具触发 400 错误（#24246），需要按需裁剪工具集。
- **平台兼容性**：Wayland 下的浏览器代理、符号链接形式的 agent 定义文件（#20079）。

## 开发者关注点

- **失败必须可见**：最强烈的诉求是错误不能被包装成成功（#22323），挂起不能被无限等待（#21409）。
- **配置应被尊重**：settings.json 覆盖对浏览器代理无效（#22267），破坏了对配置层的信任预期。
- **行为约束偏保守**：对 `git reset`、`--force` 等破坏性命令的自动抑制呼声明确（#22672），临时脚本散落各目录也增加清理成本（#23571）。
- **隐式能力调用不足**：skills 与子代理需显式指令才触发（#21968），削弱了扩展机制的自动价值。
- **交互式提示易卡死**：vite 应用创建卡在交互提示（#22465），说明 TTY 交互场景仍需专门处理。
- **运维与构建细节**：npm 12 下 `allow-remote` 默认收紧导致 `npm ci` 失败（#30526），以及跨平台换行符（CRLF）影响 diff 展示（#30489），属于影响日常开发流的细节问题。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报（2026-12-05）

## 今日速览

今日发布三个版本（v1.0.122-1 / v1.0.122-0 / v1.0.121），核心方向是**企业级沙箱与权限管控**（组织可强制 allow-all 模式必须配合沙箱）、MCP 工作区独立加载提速，以及 Browser Use 0.3.0 与终端外观/插件安装体验改进。社区方面，Windows 企业环境的 PowerShell ConstrainedLanguage 兼容问题集中爆发（两条相关 Issue 同日更新），同时上下文自动压缩抖动、推理输出展示、会话恢复等体验类议题持续升温。

---

## 版本发布

**v1.0.122-1**
- 新增：允许组织仅在有强制沙箱执行的前提下启用 allow-all 模式，外部工具仍需单独授权。
- 改进：Browser Use 升级至 0.3.0，支持提示词中的浏览器 Profile 名称、更可靠的 iframe 与截图处理、修复前进/后退。
- 链接：github.com/github/copilot-cli/releases

**v1.0.122-0**
- 新增：MCP 配置中设置 `workspaceIndependent: true`，可让符合条件的本地 MCP 服务器工具跨工作区更快可用。
- 改进：通过 `COPILOT_OTEL_FILE_EXPORTER_MAX_BYTES` 为本地 OpenTelemetry 导出启用按大小滚动，归档文件不会自动删除。
- 链接：github.com/github/copilot-cli/releases

**v1.0.121**（2026-12-04）
- `/settings` 新增 `transparentBackground`，使用 GitHub 主题时保留终端背景与透明度。
- 支持从 HTTPS ZIP 归档安装 marketplace 插件，可选 SHA-256 校验。
- 修复此前失败的后续问题（follow-up questions）展示。
- 链接：github.com/github/copilot-cli/releases

---

## 社区热点 Issues

1. **#92 /ask 模式（OPEN，9 评论，👍10）** — 社区长期呼声：希望有纯问答模式，避免 Agent 总是直接改代码或执行终端命令。高赞说明这是交互范式的核心诉求。
   github.com/github/copilot-cli/issues/92

2. **#5611 macOS 上 Microsoft Entra 登录窗口无法输入/粘贴（OPEN，8 评论）** — 影响企业用户在 macOS 上的登录可用性，属阻断级认证缺陷。
   github.com/github/copilot-cli/issues/5611

3. **#4683 / #5679 PowerShell ConstrainedLanguage 模式问题（两条 OPEN）** — 在 AppLocker/WDAC 强制的企业 Windows 环境中，每条命令都因 `$host.SetShouldExit()` 报伪错误，`initScripts` 场景下还会因 `$Error.RemoveAt` 提前中止。两条同日更新，指向同一企业兼容性根因。
   github.com/github/copilot-cli/issues/4683
   github.com/github/copilot-cli/issues/5679

4. **#5440 Agent Plugins 1.0 的 `.instructions.md` 与 `applyTo` 被静默忽略（OPEN，7 评论）** — 插件打包规范与 CLI 实际加载行为不一致，影响插件生态可用性。
   github.com/github/copilot-cli/issues/5440

5. **#3518 支持取消归档/恢复已归档项目会话（OPEN，5 评论，👍12）** — 误归档长会话后无法恢复，点赞数偏高，属会话管理刚需。
   github.com/github/copilot-cli/issues/3518

6. **#5675 静态上下文接近阈值时自动压缩抖动（OPEN）** — 嵌入 SDK 的大型工具目录场景下，1.0.86→1.0.108 出现回归，涉及上下文内存管理核心路径。
   github.com/github/copilot-cli/issues/5675

7. **#5666 恢复完整持久推理输出（OPEN，3 评论）** — 新推理展示改为 2 行滚动摘要，用户认为信息量下降，反映透明度取舍争议。
   github.com/github/copilot-cli/issues/5666

8. **#4468 `--server --stdio` 不释放扩展宿主进程（OPEN）** — 每会话 4 个进程累积直至服务器退出，桌面应用托管场景的资源泄漏。
   github.com/github/copilot-cli/issues/4468

9. **#5678 `--add-dir` 在 `--acp` 模式下对路径权限被忽略（OPEN）** — ACP 模式仅信任工作目录与临时目录，影响非交互集成的文件访问。
   github.com/github/copilot-cli/issues/5678

10. **#5413 子代理无法运行 `hydrafusion`/`hydrafusion-max`（OPEN）** — `task` 工具列出了这些模型但子代理不可用，暴露模型可用性在工具间不一致。
    github.com/github/copilot-cli/issues/5413

（其他值得留意：#5672 AHP 会话内存飙升/`auth_change` 遥测循环虽已 CLOSED 但在 1.0.120 仍复现；#4692 企业默认模型 `MAI-Code-1.1-Flash` 在 CLI 不可用已 CLOSED；#5683 侧边栏应从 git worktree 恢复会话。）

---

## 重要 PR 进展

过去 24 小时内仅 1 条 PR 更新，无法凑足 10 条，如实列出：

1. **#5680（CLOSED）[dependencies, docker]** — Dependabot 将 `/container` 中的 debian 基础镜像从 `a72b443` 升至 `8aa5a7b`（trixie-slim），属常规依赖更新。
   github.com/github/copilot-cli/pull/5680

> 说明：本日 PR 活动极低，社区改动主要集中在 Issue 侧。

---

## 功能需求趋势

- **交互模式细分**：`/ask` 纯问答模式（#92）——用户需要"只答不改"的低风险交互。
- **会话与工作区管理**：取消归档（#3518）、侧边栏跨 git worktree 恢复（#5683）、`resume_session`/`suspend_session` 工具与暂停动作（#5549）。
- **终端渲染与推理透明度**：恢复完整推理输出（#5666）、思考完成后自动折叠（#5531）。
- **企业环境兼容**：PowerShell ConstrainedLanguage（#4683/#5679）、Entra 登录、企业默认模型可用性（#4692）。
- **上下文与性能管理**：自动压缩抖动（#5675）、扩展宿主进程泄漏（#4468）、AHP 会话内存飙升（#5672）。
- **插件与模型生态一致性**：Agent Plugins 1.0 规范落地（#5440）、子代理模型可用性（#5413）。

---

## 开发者关注点

- **企业受管 Windows 是明显痛点**：WDAC/AppLocker 下的 PowerShell 包装器硬编码问题重复出现，直接影响可用性。
- **上下文压缩与内存稳定性**：嵌入 SDK 的大型工具目录场景出现回归，长会话内存增长被反复报告。
- **工具/配置语义不一致**：`askUser: false` 仅 CLI 生效（#4260）、`--add-dir` 在 ACP 下失效（#5678）、插件规则被静默忽略（#5440）——同一配置在不同入口行为不同。
- **会话生命周期管理不足**：归档不可逆、进程不释放、跨 worktree 不恢复，反映持久化与会话治理仍需补强。
- **推理透明度取舍**：推理展示变简后用户反馈信息量下降，需在简洁与可审计之间找平衡。

> 注：以上内容均基于所提供 GitHub 数据整理，未补充外部信息。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-05

## 今日速览

今日发布 v2.4.5，核心改进是 MCP 服务器断连后的工具可用性与会话恢复机制。社区方面，Windows 平台问题持续占据讨论热度（黑窗闪烁、fs.read 非 ASCII 路径、桌面端离线图标），同时模型回退链与 LiteLLM provider 等基础设施类 PR 集中出现，显示生态对接正在加速。

## 版本发布

**v2.4.5** — MCP Servers Survive Dropped Connections
- MCP 服务器断开连接后，其工具保持可用，下次调用时自动重连；新会话直接使用各服务器保存的工具列表，不再等待连接建立。
- 相关 PR: [#67926](https://github.com/anomalyco/opencode/pull/67926)

## 社区热点 Issues

1. **[#52266](https://github.com/anomalyco/opencode/issues/52266) Windows 每次生成控制台进程闪烁黑窗（20 评论，👍8）**
   `spawn` 未传 `CREATE_NO_WINDOW`，导致 git.exe 等进程约每秒弹出一次黑窗。属第三次重复上报（前有 #22414、#31629），说明问题长期未根治，已有修复 PR #60471 但当前状态为 CLOSED。

2. **[#65419](https://github.com/anomalyco/opencode/issues/65419) 内置 Antigravity provider（👍19，本批最高）**
   基于 `antigravity-acp` 运行时接入 Google Antigravity。点赞数远超其他条目，反映社区对新模型/新运行时接入的强烈兴趣。

3. **[#56890](https://github.com/anomalyco/opencode/issues/56890) 提交 prompt 后 Home/End 键失效（12 评论，已复现）**
   TUI 输入体验的回归问题，影响日常高频操作，已有对应修复 PR #68264。

4. **[#63920](https://github.com/anomalyco/opencode/issues/63920) 服务重启后空闲会话被顶到列表顶部（10 评论）**
   空闲会话在无用户操作情况下 `time_updated` 被刷新，属会话存储层的状态污染，影响多会话管理体验。

5. **[#53914](https://github.com/anomalyco/opencode/issues/53914) ACP 在长命令多执行周期下提前结束流式返回（9 评论）**
   影响 Zed 等 ACP 客户端的集成正确性，与今日 ACP 相关功能需求（#66354）形成呼应。

6. **[#48991](https://github.com/anomalyco/opencode/issues/48991) 可配置的模型回退（7 评论，👍4）**
   针对瞬时错误与超时自动切换模型，用户明确指出该需求曾以 #7602、#20105 形式提出过，属长期呼声；今日已有实现 PR #68447。

7. **[#68237](https://github.com/anomalyco/opencode/issues/68237) Web UI 中 Caps Lock 开启时 Ctrl+键误触发 Ctrl+Shift 快捷键（7 评论）**
   可能导致意外切换「自动接受权限」，涉及安全敏感行为，值得优先处理。

8. **[#68070](https://github.com/anomalyco/opencode/issues/68070) `fs.read` API 对 Windows 西里尔文路径返回 FileNotFoundError（4 评论）**
   国际化路径处理的正确性缺陷，ASCII 路径正常，属平台+编码交叉问题。

9. **[#68479](https://github.com/anomalyco/opencode/issues/68479) 桌面端 Logo 与通知图标运行时从 opencode.ai 加载（3 评论）**
   离线或防火墙环境下图标失效，已有 PR #68487 提供打包方案，属低成本高收益修复。

10. **[#58323](https://github.com/anomalyco/opencode/issues/58323) Mistral 系工具调用 ID 归一化把 GLM ID 压成 "chatcmplt"（4 评论，已复现）**
    导致 Mistral Large 上出现 400 "Duplicate tool call id"，是协议适配层过度归一化的典型案例。

## 重要 PR 进展

1. **[#68347](https://github.com/anomalyco/opencode/pull/68347) feat(core): 新增 LiteLLM provider，支持 SSO 登录与模型发现**
   内置 `litellm` provider，覆盖登录、模型发现与文档，关联 #48938，可显著扩展可用模型面。

2. **[#68447](https://github.com/anomalyco/opencode/pull/68447) feat(core): 为 agent 增加模型回退链**
   在 agent 配置中加入有序 fallback 模型列表，直接关闭 #48991，是今日最具用户价值的功能 PR 之一。

3. **[#68429](https://github.com/anomalyco/opencode/pull/68429) feat(server): 新增实验性会话上下文用量与原始数据端点**
   只读端点，保留原有 `GET /api/session/:id/context` 不变，且不引入 SQLite 迁移，对 SDK/插件调用方零破坏。

4. **[#68487](https://github.com/anomalyco/opencode/pull/68487) fix(ui): 打包 Logo 与通知图标，不再从 opencode.ai 加载**
   关闭 #68479，解决离线/防火墙环境下的图标缺失。

5. **[#68264](https://github.com/anomalyco/opencode/pull/68264) fix(tui): PageUp/Down 与 Home/End 交由聚焦输入框处理**
   关闭 #68243，关联 #56890，修复 TUI 中分页键始终滚动转录、Home/End 无效的问题。

6. **[#68492](https://github.com/anomalyco/opencode/pull/68492) fix(app): 让添加菜单的快捷键留在菜单内**
   关闭 #50815，修正 `Ctrl+U`（约 35px）被压入 20px 槽位导致的溢出问题。

7. **[#63781](https://github.com/anomalyco/opencode/pull/63781) fix(core): 已退出的 shell 应报告为完成而非后台运行**
   处理超时触发与进程退出之间的竞态，避免用户误判命令状态。

8. **[#68348](https://github.com/anomalyco/opencode/pull/68348) docs: 为组织记录 `.well-known/opencode` 端点**
   面向企业分发的配置下发机制文档化，关联 #55354，配合 SSO/远程服务器方向。

9. **[#68464](https://github.com/anomalyco/opencode/pull/68464) feat(app): 实验性展示回复中提及的媒体文件**
   当回复在内联代码中提及图片/视频/音频路径时直接呈现，提升多模态工作流可用性。

10. **[#68488](https://github.com/anomalyco/opencode/pull/68488) docs: 将 API 参考移至 Build 栏目下**
    避免顶层 API 标签与 Console 推理 API 混淆，属文档信息架构调整。

## 功能需求趋势

- **模型/provider 生态对接**：Antigravity provider（#65419）、LiteLLM（#68347）、模型回退链（#48991 / #68447）共同指向「多模型可插拔 + 自动容错」；Mistral/GLM（#58323）、Cloudflare Workers AI（#30381）则暴露适配层细节问题。
- **平台一致性（尤其 Windows）**：黑窗闪烁、非 ASCII 路径、Caps Lock 快捷键、Nix 同版本重建复用陈旧 CLI（#68310）等，构成最密集的缺陷簇。
- **IDE / 编辑器集成**：ACP 反向驱动外部 agent（#66354）、ACP 流式周期（#53914）表明双向 ACP 是社区明确的下一步。
- **企业化与远程访问**：OIDC SSO 设备授权连接远程服务（#59248）、`.well-known` 组织配置（#68348）。
- **可用性与界面定制**：分组项目分类（#68436）、可调聊天输入高度（#67724）、离线资源打包（#68479）。
- **商业化配套**：PayPal 支付（#62639）反映订阅与计费渠道诉求。

## 开发者关注点

- **Windows 一等公民地位**：多个高评论 Issue 与 PR 集中于 Windows 平台，重复上报（#52266 第三次）说明修复节奏与用户预期存在落差。
- **重试与故障转移逻辑不一致**：自动压缩在 `session.retry` 钩子 `switchModel()` 后仍重试旧 provider（#68457），与正常生成路径行为不一致，是模型回退需求背后的现实痛点。
- **跨平台编码与路径健壮性**：西里尔文路径失败（#68070）、俄语听写无识别语种设置（#56973）显示国际化支持仍不完整。
- **状态与生命周期语义清晰化**：空闲会话被误标为更新（#63920）、等待 Console 事件的会话显示为空闲（#68483）、已退出 shell 被误报为后台（#63781），共同指向「状态机语义需收紧」。
- **离线与私有环境适配**：运行时外链资源（#68479）、SSO 与远程服务器（#59248）说明企业自托管场景需求上升。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报 · 2026-12-05

## 今日速览
过去 24 小时无新版本发布，但社区讨论集中在稳定性与兼容性问题上。Windows 支持、MCP 协议升级、依赖安全（undici 固定版本）是今日最突出的议题；多条 issue 以 `untriaged` 或 `no-action` 状态关闭，显示维护者正在积极清理问题。PR 方向集中于 AI 回放兼容性、TUI 热路径性能与长会话性能优化。

## 版本发布
无。

## 社区热点 Issues

1. **#7547 Windows 使用体验大讨论（101 评论）** — 集中的 Windows 支持讨论线程，涉及运行方式、文档和 bug 修复的资源分配。社区反应最热烈，适合 Windows 用户参与。
   https://github.com/badlogic/pi-mono/issues/7547

2. **#10956 cacheWarming "idle" 静默失效** — 当扩展处理 `turn_end` 且上下文含自定义/压缩消息时，idle 预热从不触发（507 次决策事件全部落在 `continuationProbability: 1`）。影响缓存命中率，值得排查。
   https://github.com/badlogic/pi-mono/issues/10956

3. **#10416 支持 Stateless MCP（2026-07-28 版本）** — 请求 `pi-mcp` 在 stdio 与 Streamable HTTP 上双代际支持，同时保持旧服务器可用。👍9 表明协议升级关注度高。
   https://github.com/badlogic/pi-mono/issues/10416

4. **#12835 / #12834 undici 固定版本安全告警** — `pi-coding-agent` 1.8.0 精确锁定 undici 8.12.4，受 13 条已在 8.14.1 修复的公告影响，全新安装也会命中。两个重复 issue 均标记 CLOSED，需确认是否已跟进。
   https://github.com/badlogic/pi-mono/issues/12835

5. **#9129 Windows 下 bash 超时未杀死进程树** — `killProcessTree` 用 `taskkill /F /T` 配合 Git for Windows 的 MSYS2 bash 时留下孤儿进程，影响 Windows 自动化可靠性。
   https://github.com/badlogic/pi-mono/issues/9129

6. **#12807 registerProvider 触发全量模型运行时刷新** — 每次注册/注销 provider 或虚拟模型都会触发一次完整 refresh，扩展多时性能受影响，已标记 untriaged。
   https://github.com/badlogic/pi-mono/issues/12807

7. **#12713 扩展重注册 MCP 服务器时丢失 /mcp 会话开关** — 关闭的扩展 MCP 服务器在下一次重注册后自动恢复；短时 OAuth token 场景下频繁触发，已有可用修复。
   https://github.com/badlogic/pi-mono/issues/12713

8. **#12846 长工具调用期间无法投递排队消息** — 5 分钟级工具运行期间，Enter 发送的消息只能等工具结束才投递，交互明显迟滞。属体验类高频痛点。
   https://github.com/badlogic/pi-mono/issues/12846

9. **#12847 扩展收不到 triggerTurn:false 消息的 message_end** — 与 `docs/extensions.md` 文档描述不一致，文档与实现存在偏差，影响扩展开发者。
   https://github.com/badlogic/pi-mono/issues/12847

10. **#12843 Code Mode 嵌套调用的文件路径从分支摘要中丢失** — 分支摘要会漏记 Code Mode 脚本读写过的文件路径，影响会话恢复准确性。
    https://github.com/badlogic/pi-mono/issues/12843

## 重要 PR 进展

1. **#12848 fix(ai)：避免回放时重复的 reasoning 别名** — 将 `opencode-go` 的回放规范化推广到所有设置了 `requiresReasoningContentOnAssistantMessages` 的 OpenAI Completions 后端。
   https://github.com/badlogic/pi-mono/pull/12848

2. **#12845 fix(tui)：将标点正则移出 findWordBackward** — 每次向后跳词都重编译全局 RegExp，属编辑器热路径，改为预先编译。
   https://github.com/badlogic/pi-mono/pull/12845

3. **#12837 fix(coding-agent)：削减随会话长度增长的每轮开销** — 指出 `emitBoundary()` 在处理器前后各构建一次 `event.context` 等长会话下的重复工作。
   https://github.com/badlogic/pi-mono/pull/12837

4. **#12831 Draft：为管理员增加受管设置** — 管理员可通过系统级 settings 文件覆盖用户、项目与 override 设置（macOS/Linux/Windows 路径）。草案阶段。
   https://github.com/badlogic/pi-mono/pull/12831

5. **#12614 Google AI Ultra plan** — 内容为空，社区可关注后续补充。
   https://github.com/badlogic/pi-mono/pull/12614

（注：过去 24 小时更新的 PR 仅 5 条，其余为已列项。）

## 功能需求趋势
- **MCP 协议演进**：#10416 要求支持 Stateless MCP 双代际，并与 #12713 的重注册问题共同构成 MCP 生态的持续议题。
- **扩展 API 完善**：#12847（消息事件一致性）、#12671（滚转到条目）、#12849（选中文本变换钩子）显示扩展开发者对 API 覆盖面的要求上升。
- **性能与长会话**：#12807 的模型运行时刷新、#12837 的长会话 O(n) 开销、#12845 的热路径正则，反映性能优化成为持续诉求。
- **跨平台体验**：Windows 相关的 #7547、#9129、#11217 构成最大的问题簇。
- **新版 API 迁移**：#12769 请求将内置 Google AI Studio 从 legacy `generateContent` 迁移到 Interactions API。

## 开发者关注点
- **Windows 原生体验仍是最大痛点**：进程树终止、滚轮缩放、讨论线程都指向 Windows 兼容性缺口。
- **依赖安全与版本锁定**：undici 精确锁定导致安全公告无法通过升级规避，影响所有安装副本。
- **文档与实现不一致**：#12847 指出扩展事件文档描述与实际行为不符，影响开发信任。
- **交互响应性**：长工具调用阻塞消息投递（#12846）、状态指示消失（#11519）等影响日常使用的效率。
- **维护节奏**：大量 issue 以 `no-action`/`untriaged` 关闭，建议开发者关注关闭原因再跟进，避免重复提交。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 · 2026-12-05

## 1. 今日速览

今日无新版本发布，社区焦点集中在 **CI 稳定性**与**性能/安全加固**两线：Managed Agent 与 SDK Java 的 CI 失败连续多日霸榜评论数前列，同时 `qwen serve` 守护进程的事件循环冻结（P1）、会话索引膨胀导致不可打开（P1）等长期痛点持续更新。PR 侧以 CI 提速、子代理会话记录权限加固、转录索引加速为代表，多由核心贡献者在今日提交。

## 2. 版本发布

过去 24 小时无新 Release。

## 3. 社区热点 Issues

1. **#13113 [OPEN][P1] 会话不可打开：转录快照超出 256 MiB 硬编码索引上限**
   长期会话的 `.jsonl` 转录随文件访问量呈二次增长，超过硬编码上限后会话完全无法打开。影响面大、已存在两月，是当前最严重的用户可用性缺陷。
   https://github.com/QwenLM/qwen-code/issues/13113

2. **#18489 [OPEN][P1] `qwen serve` v0.28.7 工作区保留逻辑冻结事件循环 6–8 分钟**
   23 个工作区、30 万文件的 `.qwen` 快照下，`regularFiles.includes` 的 O(N²) 行为叠加 30 秒计时器导致 `/health` 全面饥饿。升级即触发，对长驻守护进程用户影响直接。
   https://github.com/QwenLM/qwen-code/issues/18489

3. **#18258 [OPEN] Main CI 失败：Managed Agent gate（+28 项）**
   评论数第二高（170 条），Bot 自动跟踪的 SQL 托管进程故障门禁测试反复失败，反映 Managed Agent 测试基础设施的持续性不稳定。
   https://github.com/QwenLM/qwen-code/issues/18258

4. **#18342 [CLOSED] Main CI 失败：E2E Tests — no test identified**
   231 条评论为今日最高。报告为"暂定"性质，说明主分支已推进、可能被后续运行覆盖，属于典型的 CI 噪声闭环。
   https://github.com/QwenLM/qwen-code/issues/18342

5. **#18149 [OPEN] 提案：扩大 Action parking 范围（无状态 Harness 第四阶段续作）**
   #18115 首增量仅停放冷恢复已接受的等待，多数真实 Session 仍驻留内存。无状态化路线图的关键下一步，值得架构层关注。
   https://github.com/QwenLM/qwen-code/issues/18149

6. **#18397 [OPEN] 每日依赖 CVE 审计失败**
   定时审计任务失败，可能因新增高危漏洞或执行异常，直接影响发布安全门禁。
   https://github.com/QwenLM/qwen-code/issues/18397

7. **#18408 [OPEN] 夜间 CodeQL 扫描未完成**
   JavaScript 腿被取消，Security 标签页停止更新，安全可见性出现缺口。
   https://github.com/QwenLM/qwen-code/issues/18408

8. **#18874 [OPEN][P2] 加固子代理转录文件为仅属主权限**
   跟随 PR #18219 对主会话转录的加固，发现子代理转录路径存在同样的 umask 凭据暴露风险。
   https://github.com/QwenLM/qwen-code/issues/18874

9. **#14070 [OPEN][P2] 同一 Session 并发接管加载返回 409，浪费退避步骤**
   Hosted Harness 重启后消息中继与协调器同时发起接管，失败方需整轮退避。多代理并发场景下的调度效率问题。
   https://github.com/QwenLM/qwen-code/issues/14070

10. **#16332 [OPEN][P3] 新增 OCI Generative AI 提供商预设**
    按 CONTRIBUTING 的 Tier 1 流程提议，反映社区对多云提供商预置（而非仅主流云）的持续需求。
    https://github.com/QwenLM/qwen-code/issues/16332

其他值得留意：#19159（Lint & Static 后续优化）、#18776（在原生子会话指示器中展示远程会话）。

## 4. 重要 PR 进展

1. **#19242 使用可写事务处理 Skill 授权**
   写者鉴权与授权查询置于同一事务，Session 根锁全程保护查询。
   https://github.com/QwenLM/qwen-code/pull/19242

2. **#19241 CI 提速：并行化 helper 测试并缓存全量 Prettier 扫描**
   针对 Lint & Static 剩余两大瓶颈。
   https://github.com/QwenLM/qwen-code/pull/19241

3. **#19240 将 npm 包解压体积预算从 160 MiB 提至 161 MiB**
   因夜间 TUI 对齐运行触碰上限；同时更新固定默认值的测试。
   https://github.com/QwenLM/qwen-code/pull/19240

4. **#19239 加固子代理转录文件权限**
   POSIX 下以仅属主权限创建与维护，路径不安全或无法验证时失败关闭。
   https://github.com/QwenLM/qwen-code/pull/19239

5. **#19163 多线程 Rust 剪枝器 + 异步前缀哈希加速转录索引**
   扩展零依赖 Rust helper，加速大转录的冷启动与增量索引，直指 #13113 类问题。
   https://github.com/QwenLM/qwen-code/pull/19163

6. **#18858 为 `/verify-pr` 增加宿主编排的 bwrap 后端**
   面向 Linux 上 `trusted-shared-kernel` 轮次的可选轻量沙箱，与容器后端并存。
   https://github.com/QwenLM/qwen-code/pull/18858

7. **#19224 A2A 任务在转录读取错误后保持可恢复**
   文件系统错误时返回可重试的 JSON-RPC `-32012`，不保存失败观测结果。
   https://github.com/QwenLM/qwen-code/pull/19224

8. **#18526 扩展支持单存储多版本工作区安装**
   同名扩展可在不同工作区运行不同版本，工作区版本共享用户本地存储。
   https://github.com/QwenLM/qwen-code/pull/18526

9. **#19152 向 MiniMax 预设新增 MiniMax-M4**（已关闭）
   100 万 token 上下文、131,072 输出上限，支持文本/图像/视频输入。
   https://github.com/QwenLM/qwen-code/pull/19152

10. **#18137 为 Gemma 3 与 Gemma 4 接受图像输入**
    覆盖 Hugging Face 模型 id，避免图像被替换为文本占位符（自报评审中）。
    https://github.com/QwenLM/qwen-code/pull/18137

其他：#18630（Gemini 2.5 输出上限提至 64K）、#16556（网关/云模型 id 形状的上下文与图像测试）、#16461（`ui.startExpanded` TUI 默认展开）、#17756（修复截断 JSONL 行后缀记录抢救）、#19238（健康探针不进入传输捕获）。

## 5. 功能需求趋势

- **新模型与提供商支持**：Gemma 3/4 图像输入、Gemini 2.5 输出上限、MiniMax-M4、OCI Generative AI 预设，社区推动模型能力矩阵向非 Qwen 生态扩展。
- **CI/CD 与工程效能**：Issue 与 PR 高度集中于 Lint/静态检查提速、打包体积门禁、测试并行化。
- **性能**：转录索引、事件循环冻结、会话规模增长是反复出现的性能主题。
- **Managed Agent 与多代理协作**：Action parking、并发接管、远程会话可视化（#18776）构成无状态 Harness 路线图的连续需求。
- **安全与权限**：转录/子代理文件权限加固、CVE 审计、CodeQL 扫描可用性。

## 6. 开发者关注点

- **CI 噪声与可行动性**：大量 Bot 自动开单（#18342 单条 231 评论），报告标注"暂定"、无具体测试可定位，增加分流负担。
- **可观测性缺口**：CVE 审计与 CodeQL 夜间扫描中断，安全信号链不完整。
- **大规模场景稳定性**：多工作区长驻守护进程、超大转录、并发接管等规模化路径上的 P1/P2 缺陷集中暴露。
- **缓存与遥测**：#19129 提议在缓存输入 token 下降时记录可能原因，反映开发者对 prompt cache 命中率诊断工具的需求。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报（2026-12-05）

> 数据来源：github.com/Hmbown/DeepSeek-TUI（Issue/PR 链接均指向 codewhale-hq/Codewhale）。今日无新版本发布，过去 24 小时共 5 条 Issue 更新、11 条 PR 更新。Issue 总数不足 10 条，以下列出全部 5 条。

## 1. 今日速览

今日无新版本发布，社区动态集中在缺陷修复与新 Provider 接入。两个最值得注意的信号：一是 steer 输入在回合结束后被重复投递给模型（#7688），二是夜间安全扫描因 PAT 未配置而无法读取告警列表（#7690），两者都属于影响可靠性与安全可见性的核心问题。此外，外部贡献者提交了 metrics 文本报告增强（#7650）与 GenMagic OpenAI 兼容 Provider（#7687）。

## 2. 版本发布

过去 24 小时无新 Release。

## 3. 社区热点 Issues

1. **[#7688] Steer 输入可能在消费它的回结束后才送达模型**（OPEN，作者 SparkofSpike）
   影响核心回合语义：已结束回合的 steer 指令可能被模型二次读取，被误认为用户在新回合重复了该指令。作者表示难以复现，属于偶发但语义严重的缺陷。今日新建，0 评论。
   https://github.com/Hmbown/DeepSeek-TUI/issues/7688

2. **[#7690] 2026-12-05 安全扫描**（OPEN，作者 devin-ai-integration[bot]）
   夜间扫描无法读取任何告警列表：`GITHUB_CODEWHALE_SECURITY_PAT` 未配置，默认集成 token 缺少 code-scanning 与 Dependabot 告警权限。明确说明“未读到的告警数未知而非零”，属于安全可见性缺口。今日新建。
   https://github.com/Hmbown/DeepSeek-TUI/issues/7690

3. **[#7680] Android/Termux：委托持久化存储准入打开 `/` 失败（EACCES），导致子 agent 会话关闭中止**（OPEN，作者 manuti）
   v0.10.4 在 Android/Termux 上每次 TUI 启动都会在引擎派生前记录两次该 WARN。涉及移动端可用性的实际阻塞问题。
   https://github.com/Hmbown/DeepSeek-TUI/issues/7680

4. **[#5581] 分步 /cache 行与待处理用量计数器的回合中持久化**（OPEN，作者 Hmbown，4 评论）
   长期跟踪项，摘要显示目标版本为 v0.10.5（计划中、未定日期），将与可观测性工作一起安排按调用缓存投影及待处理计数器恢复/对账。社区讨论相对活跃。
   https://github.com/Hmbown/DeepSeek-TUI/issues/5581

5. **[#4986] feat(desktop)：面向项目与 agent 工作流的一等桌面应用**（OPEN，作者 JoeKerF，3 评论，1 👍）
   指出当前 TUI 与本地浏览器客户端都无法提供完整桌面产品体验，用户仍需自行管理终端、工作目录、后台进程与按项目 shell。是唯一获得点赞的 Issue，反映对桌面化体验的明确需求。
   https://github.com/Hmbown/DeepSeek-TUI/issues/4986

## 4. 重要 PR 进展

1. **[#7689] fix(skills)：标记被取代的 skills 快照并修正 always_load 文档**（OPEN，SparkofSpike，今日新建）
   让后续 skills 快照明确声明取代先前快照（当前 `skills_context_runtime_message` 以普通 `<system-reminder>` 渲染），并修正 always_load 文档，源自 #7666 的工作。
   https://github.com/Hmbown/DeepSeek-TUI/pull/7689

2. **[#7650] feat(metrics)：文本报告按模型展示 cache read、命中率与 reasoning**（OPEN，ruanchaves，外部贡献）
   对应 #6011 第 2 项。`codewhale metrics --json` 已包含这些数据，但文本报告此前只输出费用与输入/输出 token。
   https://github.com/Hmbown/DeepSeek-TUI/pull/7650

3. **[#7687] feat(providers)：新增 GenMagic OpenAI 兼容 Provider**（OPEN，founden-bot，今日新建）
   按 #7525 的 descriptor、默认覆盖、golden test 与文档模式，将 `genmagic` 作为内置 OpenAI 兼容 Provider 接入。
   https://github.com/Hmbown/DeepSeek-TUI/pull/7687

4. **[#7685] chore(deps)：jsonwebtoken 11.1.0 → 12.0.0**（OPEN，dependabot）
   主版本升级，需关注破坏性变更。
   https://github.com/Hmbown/DeepSeek-TUI/pull/7685

5. **[#7686] chore(deps)：regex 1.13.1 → 1.13.2**（OPEN，dependabot）
   补丁版本升级。
   https://github.com/Hmbown/DeepSeek-TUI/pull/7686

6. **[#7684] chore(deps)：windows 组 2 项更新**（OPEN，dependabot）
   `windows-sys` 0.61.2 → 0.101.0 及 `windows` 相关更新，跨度较大。
   https://github.com/Hmbown/DeepSeek-TUI/pull/7684

7. **[#7683] chore(deps)：bump codewhale-hq/Codewhale（Action）836ba65 → 0c95c03**（OPEN，dependabot）
   GitHub Actions 引用更新。
   https://github.com/Hmbown/DeepSeek-TUI/pull/7683

8. **[#7682] chore(deps)：softprops/action-gh-release 3.0.4 → 3.0.5**（OPEN，dependabot）
   https://github.com/Hmbown/DeepSeek-TUI/pull/7682

9. **[#7681] chore(deps)：bump publish Action 43c87b4 → 0c95c03**（OPEN，dependabot）
   与 #7570 同类目标的再次更新。
   https://github.com/Hmbown/DeepSeek-TUI/pull/7681

10. **[#7566] chore(deps)：bump codewhale-hq/Codewhale（Action）836ba65 → 4ba9a87**（CLOSED，dependabot）
    同类 Actions 引用更新，已关闭。
    https://github.com/Hmbown/DeepSeek-TUI/pull/7566

> 补充：#7570（publish Action 更新，CLOSED）亦在过去 24 小时更新。

## 5. 功能需求趋势

基于本次 5 条 Issue 的标签与内容，可归纳出三个方向：

- **可观测性与用量计量**：#5581（分步 /cache 行、待处理计数器持久化）、#7650（metrics 文本报告展示 cache 命中率与 reasoning）共同指向对缓存与用量数据的细粒度、可持久、可读性需求。
- **跨平台与安装体验**：#7680（Android/Termux 存储准入失败，标签含 area:install、area:mobile）、#4986（一等桌面应用）反映移动端与桌面端产品化体验的诉求。
- **核心可靠性与状态一致性**：#7688（steer 输入跨回合重复投递）、#7680（子 agent 会话关闭中止）、#5581（计数器恢复/对账）均属 area:core / area:state，显示回合语义与持久化状态一致性是当前焦点。

另：安全告警可读性（#7690）虽为单条，但涉及 CI/安装与状态领域，值得持续关注。

## 6. 开发者关注点

- **缺陷可复现性与语义正确性**：#7688 作者明确表示无法在本地复现，偶发缺陷的诊断成本高，回合边界上的输入投递语义需要更明确的保证。
- **安全流程的可见性缺口**：#7690 强调“未知不等于零”，缺少专用 PAT 会使夜间扫描失去意义，需要为集成 token 补充 code-scanning 与 Dependabot 权限。
- **非标准环境的启动噪音**：Android/Termux 上每次启动固定产生两条 WARN（#7680），影响移动端体验，且文件系统根目录准入逻辑需针对受限环境调整。
- **非交互式工作流需求**：#4986 显示部分用户不愿管理终端、工作目录、后台进程与按项目 shell，桌面化封装被明确请求。
- **既有能力的暴露不足**：#7650 反映数据已在 `--json` 中，但默认文本报告未呈现，低成本增强即可提升日常可用性。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*