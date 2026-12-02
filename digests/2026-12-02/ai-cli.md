# AI CLI 工具社区动态日报 2026-12-02

> 生成时间: 2026-12-02 09:19 UTC | 覆盖工具: 9 个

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

_今日横向对比暂时不可用；其余日报内容已正常生成。_

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告

**数据来源**：anthropics/skills（官方仓库）｜**数据截止**：2026-12-02

**数据说明**：所提供 PR 列表的评论数均为 `undefined`（不可用），因此“热门 Skills 排行”无法依据评论数严格排序。下文以社区参与特征（Issue 讨论、修复关联、维护者互动）与提交内容代表性为排序依据，并如实标注评论数缺失。

---

## 1. 热门 Skills 排行（PR）

1. **fix(mcp-builder): 适配 mcp>=2 的 `streamable_http_client` 与自定义 headers** — PR #1742（OPEN）
   - 功能：修复 `mcp>=2.0.0` 中客户端重命名及自定义 HTTP header 配置方式变更导致的问题（关联 Issue #1668）。
   - 热点：MCP（模型上下文协议）版本兼容性，属于影响广泛的基础设施型修复。
   - 状态：OPEN｜评论数：undefined｜👍 0
   - https://github.com/anthropics/skills/pull/1742

2. **fix(skill-creator): 隔离触发评估并处理 Windows 与运行时故障** — PR #1298（OPEN）
   - 功能：修复 trigger evaluation（触发评估）的假阴性/无效评分问题：并行探测竞争、Windows 上子进程管道 `select()` 失败、运行时故障被误判为“未触发”。
   - 热点：Skill 自身评估工具链的可靠性（与 Issue #556、#1352 同向）。
   - 状态：OPEN｜评论数：undefined｜👍 0
   - https://github.com/anthropics/skills/pull/1298

3. **Add notion-spec-to-implementation and quantitative-resume-auditor skills** — PR #1245（OPEN）
   - 功能：将产品/技术规格转为可由 Claude Code 执行的 Notion 任务（含验收标准）；另附简历量化审计 Skill。
   - 热点：规格→实现的自动化工作流。
   - 状态：OPEN｜评论数：undefined｜👍 0
   - https://github.com/anthropics/skills/pull/1245

4. **webapp-testing: 移除 `with_server.py` 中的 `shell=True`** — PR #1980（OPEN）
   - 功能：消除将未净化命令字符串传入系统 shell 的安全隐患。
   - 热点：Skill 脚本的**安全性**（命令注入）。
   - 状态：OPEN｜评论数：undefined｜👍 0
   - https://github.com/anthropics/skills/pull/1980

5. **Add pyxel skill（复古游戏开发）** — PR #525（OPEN）
   - 功能：基于 Pyxel 的 Python 复古游戏创建、调试与验证，含无头输入驱动运行与逐帧检查。
   - 热点：创意/游戏类 Skill；提交时间较早、更新至 2026-11-01，属长期在审条目。
   - 状态：OPEN｜评论数：undefined｜👍 0
   - https://github.com/anthropics/skills/pull/525

6. **fix(docx): LibreOffice 超时须报错并校验输出** — PR #1792（OPEN）
   - 功能：`accept_changes.py` 在 `soffice` 超时时返回 Error，且仅在确认输出 DOCX 不再含 `w:ins`/`w:del` 修订标记后才报告成功。
   - 热点：document skills 的正确性。
   - 状态：OPEN｜评论数：undefined｜👍 0
   - https://github.com/anthropics/skills/pull/1792

7. **Add proofcore-contract-auditor（智能合约公证）** — PR #1771（OPEN）
   - 功能：对 Solidity/Rust 合约做静态分析，并将审计证明锚定到 TON 区块链。
   - 热点：Web3 方向的垂直 Skill 扩展。
   - 状态：OPEN｜评论数：undefined｜👍 0
   - https://github.com/anthropics/skills/pull/1771

8. **fix(xlsx): 解析工作表级 defined names 与别名** — PR #2019（OPEN）
   - 功能：修复 `recalc.py` 中 `external_links_at_risk` 仅检查工作簿级 `defined_names` 导致的假阴性（关联 Issue #2013）。
   - 热点：Office 文档 Skill 的边界场景。
   - 状态：OPEN｜评论数：undefined｜👍 0
   - https://github.com/anthropics/skills/pull/2019

> 注：以上 8 条均为 OPEN 状态；所给数据中未出现 merged 或 draft 标记，故不作推断。

---

## 2. 社区需求趋势（Issues）

- **信任与安全边界（最热）**：社区 Skill 以 `anthropic/` 命名空间分发、冒充官方，存在用户授予过高权限的风险 —— Issue #492（46 评论，3 👍）。
  https://github.com/anthropics/skills/issues/492
- **组织级 Skill 共享**：目前需下载 `.skill` 文件再经 Slack/Teams 传递、手动上传，期待共享 Skill 库 —— Issue #228（17 评论，8 👍）。
  https://github.com/anthropics/skills/issues/228
- **Skill 触发/评估工具失效**：`run_eval.py` 中 `claude -p` 从不触发 Skill（全查询 0% 触发率）—— Issue #556（13 评论，7 👍）；并行 worker 交叉匹配 UUID 导致假阴性 —— Issue #1352（6 评论，3 👍）。
  https://github.com/anthropics/skills/issues/556 ｜ https://github.com/anthropics/skills/issues/1352
- **上下文效率与记忆压缩**：`claude-api` 单次工具调用即注入约 156k tokens —— Issue #1487；提案 `compact-memory`（符号化表示压缩代理状态）—— Issue #1329（10 评论）。
  https://github.com/anthropics/skills/issues/1487 ｜ https://github.com/anthropics/skills/issues/1329
- **输出质量治理**：提案三阶段推理质量门（预任务校准 → 对抗评审 → 交付验证）—— Issue #1385（8 评论）；`skill-creator` 应改为“可执行指令”而非开发文档式说明 —— Issue #202（CLOSED，8 评论）。
  https://github.com/anthropics/skills/issues/1385 ｜ https://github.com/anthropics/skills/issues/202
- **组织/治理类 Skill**：agent-governance（策略执行、威胁检测、信任评分、审计追踪）—— Issue #412（CLOSED，6 评论）。
  https://github.com/anthropics/skills/issues/412
- **Skill 描述质量**：`theme-factory` 等描述只说明做什么、未说明何时使用，影响触发 —— Issue #2064（5 评论）。
  https://github.com/anthropics/skills/issues/2064
- **打包/依赖重复**：`document-skills` 与 `example-skills` 插件内容相同，导致上下文重复 —— Issue #189（6 评论，9 👍）。
  https://github.com/anthropics/skills/issues/189
- **非 Skill 类平台诉求**：账户邮箱不可更改（Issue #1143，7 评论，20 👍，为列表中 👍 最高）；Skill 消失报错（Issue #62，10 评论）。
  https://github.com/anthropics/skills/issues/1143 ｜ https://github.com/anthropics/skills/issues/62

**趋势归纳**：需求重心从“新增领域 Skill”部分转向 **Skill 的可靠性、安全与可分发性**——评估工具准确触发、上下文开销可控、命名空间可信、组织内可共享。

---

## 3. 高潜力待合并 Skills

- **PR #1742 — mcp-builder 兼容 mcp>=2**：直接关联 Issue #1668，涉及基础设施，兼容性修复落地价值高。
  https://github.com/anthropics/skills/pull/1742
- **PR #1298 — skill-creator 评估隔离与跨平台修复**：与高讨论度 Issue #556/#1352 指向同一根因，若合并可同时缓解多个高频问题。
  https://github.com/anthropics/skills/pull/1298
- **PR #1681 — `package_skill.py` 支持直接执行**：修复 `ModuleNotFoundError: scripts.quick_validate` 及用法路径（2026-11-19 仍有更新，维护活跃）。
  https://github.com/anthropics/skills/pull/1681
- **PR #1997 — `parse_skill_md` 正确解析 YAML frontmatter 标量**：影响评估与描述优化命令的元数据准确性。
  https://github.com/anthropics/skills/pull/1997
- **PR #2019 — xlsx 工作表级 defined names**：关联 Issue #2013，修复范围明确、可验证。
  https://github.com/anthropics/skills/pull/2019
- **PR #525 — pyxel 复古游戏 Skill**：2026-03 提交、2026-11-01 仍在更新，是列表中存续最久的开放新增 Skill PR。
  https://github.com/anthropics/skills/pull/525
- **PR #1730 — academy-guide 失效 URL 替换**：低风险文档修复，作者经 `curl -sIL` 验证 HTTP 200，更新至数据截止日（2026-12-02）。
  https://github.com/anthropics/skills/pull/1730

> 数据中未提供任何 PR 的 review 状态或合并时间线，上述“潜力”判断仅基于关联 Issue、更新活跃度与修复明确性，不代表官方评审倾向。

---

## 4. Skills 生态洞察

**当前社区最集中的诉求是把 Skills 从“能写出来”变成“可信、可测、可安全分发”——评估触发要准、脚本要安全、命名空间要防冒充、组织内要能共享。**

---

*附带数据质量说明：PR 列表评论数字段全部为 `undefined`，可能因抓取失败，故第 1 节排序未按评论数执行；如需严格的“按评论数排行”，建议重新抓取该字段。*

---

# Claude Code 社区动态日报 · 2026-12-02

> 数据来源：github.com/anthropics/claude-code｜统计窗口：过去 24 小时

---

## 1. 今日速览

v2.1.334 发布，`/model` 列表在模型超过 25 个时新增搜索框，Windows Arm 支持 `/desktop`。社区侧，围绕 **用量配额异常消耗** 的两个成本类 Issue 仍是热度中心（#38335 累计 880 条评论、476 👍），桌面端与 MCP、权限配置相关的一批跨平台问题持续活跃。

---

## 2. 版本发布

**v2.1.334**
- `/model` 命令：当模型列表超过 25 个时显示搜索框，支持按名称与模型 ID 匹配；按 ↓ 后可输入 `s` 及数字键快捷选择（#107237，关联 #99239）。
- Windows：在 Arm 设备上新增 `/desktop` 命令及 `claude --desktop` 启动方式。
- Release notes 中提及 "Added an Auto-" 条目，原文截断，具体内容无法确认。

---

## 3. 社区热点 Issues（10 条）

1. **[#38335] Claude Max 会话限额自 2026-03-23 起异常快速耗尽** — OPEN｜880 评论｜476 👍｜标签：bug, area:cost, regression
   本仓库评论量最高的成本类回归问题，跨越大半年仍在更新，说明配额计算问题对重度 CLI 用户影响巨大且尚未闭环。👉 anthropics/claude-code Issue #38335

2. **[#91870] Mods：让 Claude 可扩展性提升 10 倍** — OPEN｜287 评论｜132 👍｜标签：enhancement, area:hooks, area:plugins
   社区主导的扩展机制提案，作者已在帖内发布 Oct 1 进展更新，属于少数有维护者级互动的高热度增强需求。👉 anthropics/claude-code Issue #91870

3. **[#105621] 10 月中旬起限额消耗显著加快（Max + Windows 桌面端，工作流未变）** — OPEN｜16 评论｜标签：bug, duplicate, area:cost, area:desktop
   与 #38335 同属成本类问题在桌面端的复现，被标为 duplicate，可作为配额问题跨平台一致性的佐证。👉 anthropics/claude-code Issue #105621

4. **[#105334] 桌面端宣称支持 MCP elicitation，却静默拒绝请求** — OPEN｜11 评论｜17 👍｜标签：has repro, area:mcp, area:desktop
   带复现步骤，且给出了 CLI 2.1.311 正常、桌面端 2.1.308 异常的对照，是桌面端 MCP 行为不一致的典型样本。👉 anthropics/claude-code Issue #105334

5. **[#89438] MCP OAuth 对接 Microsoft Entra ID 失败（AADSTS9010010 / AADSTS650053）** — OPEN｜9 评论｜标签：area:auth, area:mcp
   原 Issue 被 stale-bot 关闭后重新提交，企业身份提供商场景的阻塞问题，影响面集中在受管环境。👉 anthropics/claude-code Issue #89438

6. **[#97574] 桌面端 Code 标签页忽略 `ANTHROPIC_BASE_URL`，终端 CLI 正常** — OPEN｜7 评论｜11 👍｜标签：has repro, area:networking, area:desktop
   对使用自建网关或代理的团队是硬阻塞，CLI 与桌面端配置读取不一致的模式与 #105334 类似。👉 anthropics/claude-code Issue #97574

7. **[#92582] `permissions.blockReadsOutsideWorkingDirectories` 忽略项目级与本地设置中的 `additionalDirectories`** — OPEN｜3 评论｜标签：has repro, area:cli, area:permissions
   安全相关配置层级被错误合并，可能导致预期外放行或阻断，值得企业用户关注。👉 anthropics/claude-code Issue #92582

8. **[#102806] 桌面端本地 MCP server 启动失败后不再重试，Claude 无法按需重连** — OPEN｜6 评论｜标签：area:mcp, area:desktop
   直接破坏 Remote Control 使用场景，暴露 MCP 连接生命周期缺少恢复机制。👉 anthropics/claude-code Issue #102806

9. **[#110211] PostToolBatch SDK 回调超时导致会话崩溃并抛空 AbortError，即使设置 `onFailure: continue`** — OPEN｜3 评论｜标签：has repro, area:hooks, area:agent-sdk
   Agent SDK 的失败语义与文档不符，影响在 hook 中做批处理副作用的自动化流水线。👉 anthropics/claude-code Issue #110211

10. **[#90394] 建议将 per-project memory 与设置存入项目目录** — OPEN｜5 评论｜标签：enhancement, memory
    当前记忆存于 `~/.claude/projects/<path-mangled>/memory/`，团队多机协作时难以共享，是记忆机制设计层面的诉求。👉 anthropics/claude-code Issue #90394

> 其他值得留意的更新：#86153（heredoc 使用持续出错）、#110466（关闭 attribution 后仍写入 Co-Authored-By trailer）、#113220（模型擅自添加审批步骤、删除用户指定细节）、#78267（链接识别吞入全角标点与 CJK 文本）、#103297（`/clear` 后已完成子代理残留于页脚且计时器冻结）、#91366（Windows/MSIX 桌面端引发内核 BSOD，作者称有 4 个月证据）。

---

## 4. 重要 PR 进展

过去 24 小时内更新的 PR **仅 1 条**，故不凑数，仅列实际条目：

1. **[#65344] fix(scripts): 修正 markStale 中的提前 return，并为 auto-close-duplicates 增加 `--debug`** — OPEN｜作者 FrancescoCastaldi
   修改 `scripts/sweep.ts` 的外层分页循环，使其在 cutoff 处干净终止；同时调整 `scripts/auto-close-duplicates.ts` 的日志详细度并新增调试开关。虽属仓库内部维护脚本，但与 stale 关闭流程直接相关（参见 #89438 被 stale-bot 误关的情况）。👉 anthropics/claude-code PR #65344

---

## 5. 功能需求趋势

- **成本与配额可观测性**：#38335、#105621 指向同一方向——用户需要更透明的用量计量与归因，而非仅事后抱怨消耗过快。
- **扩展机制（Hooks / Plugins）**：#91870 代表社区对更深层可扩展性（"Mods"）的诉求；配合 #110211、#103297 可见 hook 与 agent 视图的可靠性同样被重点关注。
- **MCP 与身份认证**：#105334、#89438、#102806 共同构成"企业级 MCP 接入"主题——elicitation 交互、OAuth 对接受管 IdP、连接恢复。
- **桌面端与 CLI 行为一致性**：#97574（base URL）、#105334（MCP）、#92582（权限配置层级）反复出现同一模式：桌面端未复用 CLI 已有的配置与能力。
- **终端体验（TUI）细化**：#48789 要求可隐藏/自定义 extended thinking 的 "Thinking" 标签，延续 `spinnerVerbs` 的自定义思路；#78267 为 CJK 与全角标点的 hyperlink 渲染缺陷。
- **记忆与配置的本地化/协作化**：#90394 希望 per-project memory 随项目目录走。
- **模型行为可控性**：#86153、#113220、#110466 反映社区希望模型严格遵守指令边界（heredoc 用法、不擅自增改文档内容、尊重 attribution 关闭设置）。

---

## 6. 开发者关注点

- **用量成本是首要痛点**：两条成本类 Issue 合计占据最高互动量（#38335 的 476 👍 远超其他条目），且被标记为 regression，用户普遍认为是回归而非用法问题。
- **桌面端"二等公民"观感**：至少 4 条活跃 Issue（#97574、#105334、#102806、#105621）都属于"CLI 正常、桌面端异常"，可能推动桌面端统一复用 CLI 的配置与 MCP 实现。
- **配置语义需更明确**：权限设置层级合并（#92582）、attribution 开关被忽略（#110466）、失败策略 `onFailure: continue` 未生效（#110211），均属"配置写了但行为不符"，对自动化与合规场景风险较高。
- **stale-bot 误伤真实缺陷**：#89438 明确记录原 Issue 因无活动被自动关闭后再重开，社区对 Issue 生命周期管理的信任度受影响。
- **稳定性事件值得跟进**：#91366 报告桌面端与系统级 BSOD 的关联（含作者自述的对照观察），虽评论数少，但潜在影响面最大。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报 — 2026-12-02

## 1. 今日速览

今日主线是 **稳定性与资源治理**：社区反馈集中在 MCP 进程泄漏、桌面端崩溃与连接中断三类问题上，多条高热度 Issue 已持续数周。版本侧，`rust-v0.173.0` 正式发布，带来自定义状态栏对齐与终端 Markdown 渲染增强；同时 0.174、0.175 的 alpha 序列密集推进。PR 侧以配置网关、Bedrock 适配和 TUI 键盘布局兼容为主。

## 2. 版本发布

- **rust-v0.173.0**（正式版）
  - 自定义状态栏支持左对齐、居中、右对齐，或按终端宽度分散排列（#62569、#62637）。
  - 终端 Markdown 渲染改进：Mermaid 流程图箭头支持多行标签；显示公式中的下花括号支持标签；`\widetilde` 支持单字符重音。
- **预发布**：`rust-v0.175.0-alpha.1`、`.2`、`.3`，以及 `rust-v0.174.0-alpha.15`、`.16`、`.17` 相继发布，release notes 无额外说明。

## 3. 社区热点 Issues

1. **#38350 定时任务自动暂停**（77 条评论，2 👍）— 网页版定时任务在成功执行后自行从启用变为暂停，用户未做任何操作。评论数最多，属高影响行为异常。
   openai/codex Issue #38350
2. **#30408 MCP 进程泄漏，内存达 9+ GB**（74 条评论，23 👍）— app-server 为每个会话创建整套全局 MCP 进程，归档或关闭时从不回收。👍 数最高，资源泄漏对长时使用者影响显著。
   openai/codex Issue #30408
3. **#61348 让 ChatGPT + Work + Codex 成为持续工程工作区**（50 条评论）— 长文特性请求，主张从"一次性任务"转向连续工作区。反映用户对跨对话上下文延续的强烈诉求。
   openai/codex Issue #61348
4. **#63783 Windows ARM64 升级后启动失败**（19 条评论，14 👍）— 更新至 26.1120.6357.0 后报 "Missing scope instance"。👍 比例高，属回归型问题。
   openai/codex Issue #63783
5. **#64598 HTTP 200 后流中断，"模型达到容量上限"**（15 条评论）— 桌面端大量请求收到 200 后流被关闭，随后约 300 秒重试，六天成功率 46%。量化数据使其可信度高。
   openai/codex Issue #64598
6. **#63582 macOS 27.2.1 唤醒解锁后崩溃**（15 条评论）— 崩溃于 `CFUUIDCreateString`，多个构建版本可复现。
   openai/codex Issue #63582
7. **#64114 Linux 全局搜索 HTTP 404**（13 条评论）— 官方 APT 源安装版本中，ChatGPT 与 Space 全局搜索失败，浏览器搜索正常，指向客户端请求路径问题。
   openai/codex Issue #64114
8. **#59308 API Key 用户 Fork 必然失败**（11 条评论）— 未登录 ChatGPT 的纯 API Key 用户在 Windows 桌面端无法 Fork，暴露鉴权路径耦合。
   openai/codex Issue #59308
9. **#41614 大会话库导致启动崩溃循环**（5 条评论）— sqlite 状态回填超过固定 30 秒超时；重建还会丢失置顶和自定义会话名，涉及数据持久性风险。
   openai/codex Issue #41614
10. **#63861 并发线程静默 429 退避**（4 条评论）— 多线程共享重试截止时间，导致数分钟静默等待。对多 agent 并发场景影响直接。
    openai/codex Issue #63861

> 另注：#48705（CLI `/cd` 影响其他会话工作目录）与 #52530（周额度异常下降）已关闭。

## 4. 重要 PR 进展

1. **#65173 移除 `codex cloud` 与 `codex apply` 命令** — 需拒绝已退役命令名，避免被误解析为交互式提示。属 CLI 表面收缩。
   openai/codex PR #65173
2. **#65188 扩展托管网关 OAuth 配置** — 允许自定义 scope 与 client ID，无需再硬编码授权和令牌 URL。
   openai/codex PR #65188
3. **#65200 OAuth 发现强制要求 client ID** — 修正在未配置时回退到 `codex` 导致选错客户端的问题。
   openai/codex PR #65200
4. **#65193 在账户限额中暴露网关消费额** — 使客户端可对网关账户展示已用金额与上限。
   openai/codex PR #65193
5. **#65168 自定义模型提供商月度消费读取** — 新增可选 `usage_url` 并暴露 `read_provider_usage`。
   openai/codex PR #65168
6. **#65185 为 Bedrock Runtime profiles 启用 Responses Lite** — 覆盖全部 `global.` 与 `us.` 模型配置。
   openai/codex PR #65185
7. **#65184 Bedrock 继承内置工具能力** — 修正 Bedrock catalog 清空 bundled tool mode、导致 Code Mode 配置失效的问题。
   openai/codex PR #65184
8. **#65167 `thread/sample` 流式输出临时文本** — 通过 `textDelta` 通知让客户端边生成边显示，减少首字等待。
   openai/codex PR #65167
9. **#65162 / #65176 TUI 非 ASCII 键盘布局修复** — 修复俄语布局下 Ctrl+C/Ctrl+D 失效，并支持 Unicode 键位保存。
   openai/codex PR #65162 · PR #65176
10. **#65159 处理终端颜色回复不吞输入** — 修复启动探测与输入读取交接时 Escape 序列被误判的问题。
    openai/codex PR #65159

> 补充：#65190 跨 TUI 后端校验线程身份、#65164 按来源过滤托管线程列表、#65186 实时诊断脱敏，均属多后端一致性与安全加固。

## 5. 功能需求趋势

- **会话与项目可移植性**：#47196 官方项目/会话导出导入格式，#61348 连续工程工作区，#65068 持久化项目进度追踪——三者为同一诉求的不同切面。
- **多后端一致性**：Cloud 任务、CLI 会话、GitHub review 在 TUI 中混排（#65164、#65190），反映后端增多后的一致性问题。
- **企业级网关与计费**：OAuth 扩展、消费额读取、自定义 provider usage_url 集中出现，指向托管网关场景。
- **云厂商适配**：Bedrock 相关 PR 成组出现，扩展第三方推理后端。
- **可访问性与国际化**：俄语等非 ASCII 布局的键位修复、Unicode 支持。
- **性能与资源治理**：MCP 进程回收、大会话库启动超时、并发限流退避。

## 6. 开发者关注点

- **资源泄漏不可接受**：#30408 的 23 个 👍 表明长时间运行用户对 orphaned 进程极其敏感。
- **静默失败最伤体验**：HTTP 200 后流中断（#64598）、429 数分钟静默退避（#63861）、定时任务无声暂停（#38350），共同点是缺乏明确错误与可控重试。
- **Windows/macOS/Linux 三端各有回归**：#63783、#63582、#64114、#64186 分别覆盖启动、唤醒、搜索、连接，跨平台稳定性仍是短板。
- **鉴权路径耦合**：纯 API Key 用户被 Fork 功能挡住（#59308），与网关 OAuth 系列 PR 呼应。
- **状态可靠性**：#41614 重建丢弃置顶与自定义会话名，触及用户数据信任。
- **上下文连续性**：多个高评论 Issue 指向同一核心——用户希望 Codex 记住"工程状态"而非每次重开。

---
*说明：以上内容均依据所提供的 GitHub 数据整理，数据点截至 2026-12-02。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报 · 2026-12-02

## 1. 今日速览

今日主线仍是 **Agent 子系统稳定性**：多个 P1 级 Issue（子代理误报成功、generalist agent 挂起、Wayland 下浏览器子代理失败）持续更新，评论活跃。发布侧新增 nightly 与 v0.72.0 正式版，nightly 中统一了 `GOOGLE_CLOUD_PROJECT_ID` 回退逻辑并补齐 ACP 的 `session/close` 能力。PR 侧集中在沙箱策略安全、MCP 协议修正与 Hook 机制补强。

## 2. 版本发布

- **v0.72.0（正式版）**：包含 v0.70.0 变更日志；修复嵌套 `.gitignore` 否定规则在 `dir/**` 模式下的处理；修复 Windows 相关 CLI 扩展（摘要截断）。[PR #30380](https://github.com/google-gemini/gemini-cli/pull/30380) · [PR #30370](https://github.com/google-gemini/gemini-cli/pull/30370)
- **v0.73.0-nightly.20261202.ge98c23e8a**：统一支持 `GOOGLE_CLOUD_PROJECT_ID` 回退（core 与 cli）；ACP 实现 `session/close` 并声明该能力。[PR #30493](https://github.com/google-gemini/gemini-cli/pull/30493) · [PR #30568](https://github.com/google-gemini/gemini-cli/pull/30568)
- **v0.73.0-preview.2**：含 v0.71.0 变更日志及 IDE CLI 通信引号修复；对应 [changelog PR #30580](https://github.com/google-gemini/gemini-cli/pull/30580)。另有 [版本号升级 PR #30578](https://github.com/google-gemini/gemini-cli/pull/30578) 指向下一 nightly。
- **v0.72.0-preview.1**：cherry-pick 补丁版本。[PR #30565](https://github.com/google-gemini/gemini-cli/pull/30565)

## 3. 社区热点 Issues（10 条）

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) P1｜子代理 MAX_TURNS 被误报为 GOAL 成功** — `codebase_investigator` 在未做任何分析即达到轮次上限的情况下仍返回 `status: "success"`。14 条评论，为今日最热；误报成功会掩盖中断，直接影响用户对子代理结果的信任。
2. **[#21409](https://github.com/google-gemini/gemini-cli/issues/21409) P1｜generalist agent 永久挂起** — 连创建文件夹这类简单任务也会挂起，用户等待长达一小时。8 👍 + 8 评论，是用户体感最强的可用性阻塞问题。
3. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968) P2｜Gemini 不够主动使用 skills 与子代理** — 仅在显式指令下触发。反映技能/子代理的自动调度能力不足，关系到"多代理"设计能否兑现价值。
4. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) P2｜利用模型 bash 亲和性的零依赖 OS 沙箱与执行后意图路由** — 针对 Gemini 3 原生偏好 POSIX 工具链的特性做架构级增强，属方向性提案（effort/large）。
5. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) P2｜AST 感知的文件读取、搜索与代码映射影响评估** — EPIC 级调研，目标是用单次调用精确读取方法边界以减少轮次；[#22746](https://github.com/google-gemini/gemini-cli/issues/22746) 为其平台侧子项，建议以 tilth 或 glyph 为起点。
6. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246) P2｜工具数过多触发 400 错误** — 标题为 >128 tools，正文描述为超过 400 个工具时出现 400 错误（原文表述不一致，待澄清）。涉及工具作用域裁剪策略。
7. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983) P1｜Wayland 下浏览器子代理失败** — 平台兼容性问题，Linux 桌面用户受影响，状态为需复测。
8. **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267) P2｜Browser Agent 忽略 settings.json 覆盖（如 maxTurns）** — 配置不生效，且与 [#22232](https://github.com/google-gemini/gemini-cli/issues/22232)（浏览器会话接管与锁恢复）同属浏览器代理可靠性议题。
9. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672) P2｜Agent 应阻止破坏性行为** — 复杂 git 操作中偶发使用 `git reset` 或 `--force`，涉及数据库等资源维护，属安全治理方向。
10. **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571) P2｜模型在随机位置创建临时脚本** — 限制为 shell 执行后，模型在多目录生成编辑脚本，污染工作区、增加清理成本。

其他值得留意：[#22186](https://github.com/google-gemini/gemini-cli/issues/22186)（输出 hook 导致崩溃，P1）、[#20079](https://github.com/google-gemini/gemini-cli/issues/20079)（agents 目录下符号链接不被识别）、[#22598](https://github.com/google-gemini/gemini-cli/issues/22598)（子代理轨迹应可通过 `/chat share` 查看）、[#22465](https://github.com/google-gemini/gemini-cli/issues/22465)（创建 vite 应用卡在交互式提示）。

## 4. 重要 PR 进展（10 条）

1. **[#30415](https://github.com/google-gemini/gemini-cli/pull/30415) [CLOSED] P1｜为 web search 增加时限，abort 时停止重试** — 解决 `google_web_search` 无超时导致的 agent 挂起（对应 #29594）。
2. **[#30579](https://github.com/google-gemini/gemini-cli/pull/30579)｜沙箱策略文件损坏时不再丢弃只读与 override 限制** — 当前 `SandboxPolicyManager.loadConfig()` 在解析失败时回退到 `DEFAULT_CONFIG`，截断的策略文件会静默放开限制，属安全相关修复。
3. **[#30552](https://github.com/google-gemini/gemini-cli/pull/30552)｜taint 与构建文件检查尊重 YOLO 模式** — 标注为安全性变更，接替此前被生命周期机器人自动关闭的 #30268。
4. **[#30504](https://github.com/google-gemini/gemini-cli/pull/30504)｜McpComplianceTransport 转发 setProtocolVersion 与 sessionId** — 修复 initialize 后协议版本未传递至底层 `StreamableHTTPClientTransport` 的问题（#30500）。
5. **[#30550](https://github.com/google-gemini/gemini-cli/pull/30550)｜为内嵌文本资源保留 uri 与 mimeType 出处** — 修复 `transformResourceBlock` 丢弃来源元数据的问题（#30546）。
6. **[#30523](https://github.com/google-gemini/gemini-cli/pull/30523)｜迁移时将 Hook trigger 正则分支拆为字面量条目** — Claude 的 `startup|resume|clear|compact|fork` 被按整串精确匹配，导致迁移后的 hook 从不执行（#30514）。
7. **[#30491](https://github.com/google-gemini/gemini-cli/pull/30491)｜BeforeTool/AfterTool hook 输入加入 tool_call_id** — 便于按 id 配对调用前后事件（#29975）。
8. **[#30339](https://github.com/google-gemini/gemini-cli/pull/30339) [CLOSED]｜ACP 模式暴露 BeforeAgent hook 拒绝与停止原因** — 修复 `gemini --acp` 下 hook 阻断被静默的问题（#30114、#30132）。
9. **[#30335](https://github.com/google-gemini/gemini-cli/pull/30335) [CLOSED]｜不再用空字符串覆盖 core.sshCommand** — `getSafeGitEnv()` 设置空值导致 Git 所有 SSH 操作直接失败。
10. **[#30331](https://github.com/google-gemini/gemini-cli/pull/30331) [CLOSED]｜保留 MCP 环境变量中含有 `=` 的值与空值** — `gemini mcp add -e` 使用 `split('=')` 截断值且仍返回 0；配套 [#30332](https://github.com/google-gemini/gemini-cli/pull/30332) 支持逗号分隔的 MCP 工具过滤。

另：[#30459](https://github.com/google-gemini/gemini-cli/pull/30459) 为 simple-git unsafe 配置标志补充回归测试（生产修复已在 #30441 落地）。

## 5. 功能需求趋势

- **子代理可观测性与可信度**：误报成功（#22323）、轨迹分享（#22598）、评估子代理行为，说明社区从"能用"转向"可验证"。
- **代理调度质量**：技能与子代理的自动选用（#21968）、限制工具数量避免 400（#24246）、拦截破坏性命令（#22672）。
- **平台与 IDE/协议集成**：ACP 能力补全（session/close、hook 停止语义）、Wayland 兼容、IDE CLI 通信修复。
- **MCP 生态健壮性**：协议版本传递、资源出处、CLI 参数解析，多条 PR 集中于此。
- **代码理解增强**：AST 感知读取/搜索/映射（#22745、#22746）作为减少轮次的方向性实验。
- **沙箱与策略安全**：策略文件损坏的失败开放问题、YOLO 模式语义一致性。

## 6. 开发者关注点

- **挂起问题是最大痛点**：generalist agent（#21409）、web search（PR #30415 已关闭修复）、vite 交互提示（#22465）均表现为"卡死"，对日常使用影响最直接。
- **静默失败与误报**：子代理报成功、MCP CLI 返回 0 却写坏值、hook 拒绝不提示，开发者反复强调需要明确的失败信号。
- **配置不生效**：settings.json 被 Browser Agent 忽略、符号链接形式的 agent 不被识别，配置层一致性受质疑。
- **工作区污染与安全性**：随机临时脚本、`git reset`/`--force` 的使用，以及对沙箱策略解析失败时"失败开放"的担忧。
- **跨平台摩擦**：Windows CLI 扩展、Wayland 浏览器代理，提示测试覆盖需向平台边界倾斜。

*说明：以上内容均基于所提供的 GitHub 数据整理；Issue #24246 中"128"与"400"工具数的不一致为原始描述如此，未作推断。*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报（2026-12-02）

## 1. 今日速览

过去 24 小时内，Copilot CLI 连续发布 6 个版本（v1.0.118 至 v1.0.119-4），主要围绕会话目录切换、Program Resume Protocol 自动恢复会话、简洁转录视图及插件更新反馈做迭代。社区讨论集中在后台 shell 完成通知触发的 HTTP 400、Agent Plugins 1.0 格式兼容、远程 MCP OAuth 令牌刷新失败，以及自 1.0.114 起 Windows 上 Plugin hooks 失效等回归问题。当日新增 PR 仅 1 条，属许可证本地化文档更新，无代码级合并进展。

## 2. 版本发布

**v1.0.119-4**
- **新增**：Settings 中启用 Change session directory 工具，允许 agent 在会话中途将工具切换到另一已存在目录，无需重新加载项目配置。
- **修复**：插件更新会报告哪些插件已变更、哪些已是最新，无需重装。

**v1.0.119-3**
- **修复**：以 `cd` 进入工作目录后读取 `~-`、`$_` 或上一目录时，返回 `cd` 设置的值而非终端此前目录；`/clear` 或 `/reset` 关闭会话时恢复未发送的 prompt，而非静默丢失。

**v1.0.119-2**
- **修复**：被 Ctrl+C 中断的子代理与工具调用在简洁转录中显示为 cancelled 而非 failed；prompt 因模型不可用失败或被 prompt hook 拦截后，prompt 与回复仍各占独立行；工作区 MCP server 与工具可可靠加载。

**v1.0.119-1**
- **修复**：Windows 沙箱内 pnpm 12 安装与 uv tool 命令可用，dotnet 构建无需等待 MSBuild 服务器超时；后台 agent 失败时自动恢复等待中的会话，无需额外 prompt。

**v1.0.119-0**
- **新增**：支持 OSC 7577（Program Resume Protocol）的终端重启后，自动恢复已保存的本地会话。
- **改进**：Assisted Permissions 可对当前目录下仅含 Copilot 文件工具改动的本地 Git 提交跳过确认。

**v1.0.118（2026-12-01）**
- 默认展示简洁转录，连续工具调用折叠为一行；Ctrl+O 切换折叠/分组/详细视图，`/settings timelineExpansion` 可设默认值；新增 SDK 会话选项，可排除会话自有扩展而保留其他扩展源。

链接：github.com/github/copilot-cli/releases

## 3. 社区热点 Issues（10 条）

1. **[#4946](github.com/github/copilot-cli/issues/4946) [OPEN] 后台 shell 完成通知后出现 HTTP 400 `content[].thinking`**（10 条评论，👍1）
   后台 shell 命令跨轮次完成后，运行时投递 `system.notification`，随后请求报 400。评论数最高，涉及 sessions 与 models 核心链路，影响长任务工作流稳定性。

2. **[#4203](github.com/github/copilot-cli/issues/4203) [OPEN] 远程 MCP（OAuth）令牌过期强制交互式重认证**（6 条评论，👍6）
   缓存 access token 过期时 CLI 直接判定需重新登录并丢弃工具，即便存在有效 refresh token。点赞数最高，反映企业 OAuth MCP 场景的强需求，目前仍开放。

3. **[#5440](github.com/github/copilot-cli/issues/5440) [OPEN] Agent Plugins 1.0：`.instructions.md` 与 `applyTo` 被静默忽略**（6 条评论）
   按 Agent Plugins 1.0.0 格式打包时，skills、MCP、custom agents 可加载，但 `com.github.copilot/rules/` 下规则文件被忽略。直接影响插件生态标准化落地。

4. **[#4773](github.com/github/copilot-cli/issues/4773) [OPEN] 重复 MCP discovery 对已加载命名空间报 "Found 0 tools"**（5 条评论，👍2）
   误导性结果导致 agent 判定集成不可用并跳过必要步骤，属 MCP 工具发现可靠性问题。

5. **[#4950](github.com/github/copilot-cli/issues/4950) [OPEN] BYOK 自定义 provider 被强制贪心采样（temperature=0）**（5 条评论，👍1）
   自 1.0.81 起对 OpenAI 兼容端点固定发送 `temperature:0`、`top_p:0.95` 等参数，导致推理模型退化及上下文溢出时静默挂起。BYOK 用户的代表性痛点。

6. **[#4680](github.com/github/copilot-cli/issues/4680) [OPEN] 向自定义 OpenAI 兼容端点发送错误模型 ID**（5 条评论）
   使用非 OpenAI 模型名（如 `mimo-v2.5`）时 CLI 仍发送 `gpt-5.4-nano`，直接导致会话中断，与 #4950 共同构成自定义模型支持的两大阻塞。

7. **[#5577](github.com/github/copilot-cli/issues/5577) [OPEN] v1.0.115 远程 CLI 会话切换挂起，伴随内存泄漏与认证变更日志风暴**（3 条评论，👍1）
   跨机器切换会话失去交互响应，内存持续增长，属 sessions 远程能力的高严重度问题。

8. **[#5621](github.com/github/copilot-cli/issues/5621) [OPEN] 自 1.0.114 起 Windows 上 Plugin hooks 不再运行**（1 条评论，👍1）
   从 marketplace 安装的插件其 `sessionStart`、`preToolUse`、`Stop` hooks 在 1.0.112 正常、1.0.114/115/117 失效，报告给出了清晰的版本对比，属明确回归。

9. **[#5591](github.com/github/copilot-cli/issues/5591) [OPEN] Windows 凭据管理器被 MCP OAuth / keychain 条目淹没**（1 条评论）
   CLI 累积数百条 `copilot-mcp-oauth`/`copilot-keychain-chunk` 且从不清理，导致其他应用（如 `az devops login`）写入凭据失败（CredWrite error 8），影响超出 CLI 本身。

10. **[#5638](github.com/github/copilot-cli/issues/5638) [OPEN] 新 Timeline "groups" 选项误展开单个工具调用**（0 条评论，当日新建）
    与 v1.0.118 新引入的转录分组功能直接相关，是今日版本特性的即时反馈，值得跟进。

其他值得留意的已关闭项：[#3904](github.com/github/copilot-cli/issues/3904)（CloudQueryError 阻断 `/chronicle standup` 已有本地回退）、[#4156](github.com/github/copilot-cli/issues/4156)（`git branch -D` 被误分类为无需权限的破坏性操作）、[#4814](github.com/github/copilot-cli/issues/4814)（voice mode 安装遇 Foundry Local NuGet feed 401）、[#4296](github.com/github/copilot-cli/issues/4296)（iTerm2 中 Cmd+V 粘贴失效）。

## 4. 重要 PR 进展

过去 24 小时内 PR 更新共 1 条，不足以筛选 10 条：

- **[#5634](github.com/github/copilot-cli/pull/5634) [OPEN] 修订 LICENSE.md，新增法语版本**（作者 nkasuku，2026-12-01 创建）
  为 GitHub Copilot CLI 许可证加入法语译文并补充细节，以符合魁北克法律要求。属文档/法务性质变更，不涉及功能。

## 5. 功能需求趋势

根据本次提供的 Issues 材料，可归纳出以下方向：

- **插件与定制化治理**：Agent Plugins 1.0 格式兼容（#5440）、插件 hooks 回归（#5621），以及新增的托管设备 `--plugin-dir` 限制需求（#5639，提及 `strictKnownMarketplaces`、`strictPluginOnlyCustomization`），说明企业受管环境对插件来源管控诉求上升。
- **自定义模型 / BYOK 支持**：错误模型 ID 注入（#4680）与强制采样参数（#4950）两项并存，表明 OpenAI 兼容端点的接入体验是持续缺口。
- **MCP 可靠性**：OAuth 静默刷新（#4203）、工具发现误报（#4773）、stdio server 在会话 ID 切换时被丢弃（#4920）、不可用 server 报 "waiting on ide" 并挂起（#4552）、VPN 重连后 HTTP MCP 初始化不恢复（#5627）。
- **会话与远程能力**：后台 agent 自动恢复（已在 v1.0.119-1 改进）、远程控制单实例限制（#5485）、远程会话切换挂起（#5577）。
- **终端与转录 UI**：简洁转录视图为新增特性，随即出现分组展开行为反馈（#5638）。
- **Windows 平台支持**：凭据管理器条目泄漏（#5591）、sandbox 内工具链（已在 v1.0.119-1 修复）、plugin hooks（#5621）。

## 6. 开发者关注点

- **回归风险高度敏感**：多条 Issue 明确给出"某版本可用、某版本失效"的版本对照（#5621 的 1.0.112 vs 1.0.114+），开发者倾向于用版本二分定位问题，对 1.0.11x 系列的稳定性预期较高。
- **静默失败最伤体验**：规则文件被忽略（#5440）、prompt 丢失（已在 v1.0.119-3 修复）、工具发现报 0（#4773）、MCP server 被静默丢弃（#4920）——"无报错但不生效"是高频抱怨模式。
- **BYOK/自定义模型的参数控制权**：开发者希望 CLI 不要替其决定采样参数与模型 ID（#4950、#4680）。
- **OAuth 与企业网络场景**：refresh token 未被利用（#4203）与 VPN split-DNS 重连后无法恢复（#5627）指向长连接与凭据生命周期的健壮性不足。
- **跨应用副作用**：凭据管理器被塞满导致其他工具写入失败（#5591）、破坏性 git 操作未触发权限确认（#4156），是影响信任度的安全/环境类反馈。
- **权限与托管策略**：Assisted Permissions 对 Copilot 自身改动的 Git 提交跳过确认（v1.0.119-0）与社区提出的 `--plugin-dir` 限制（#5639）显示，权限粒度与受管设备策略正在成为核心议题。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-02

## 1. 今日速览

今日无新版本发布，社区焦点集中在**数据安全与服务可靠性**：Windows 平台出现 200+ GB 递归删除导致数据丢失的严重事故（#67586），另有安全类问题指更新检查请求泄露个人 bearer token（#67575）。同时，后台服务管理（自动恢复、休眠后误杀、重启竞争）与 V2 会话/插件能力相关反馈持续升温。

## 2. 版本发布

过去 24 小时无新 Release。

## 3. 社区热点 Issues（10 条）

1. **#67586 [Windows][严重数据丢失] 递归删除导致 200+ GB 个人与项目数据丢失**
   平台/windows、area/core、type/bug。用户报告 OpenCode 会话中针对 G: 盘的删除操作丢失超 200 GB 数据，评论 11 条为今日最高，属最高优先级安全事件。
   https://github.com/anomalyco/opencode/issues/67586

2. **#67575 更新检查请求 opencode.ai/update/ 泄露个人 bearer token**
   area/install-upgrade、platform/linux、type/bug。已配置模型个人 token 的用户，在版本检查时 token 被一并发送，属安全与隐私问题，评论 5 条。
   https://github.com/anomalyco/opencode/issues/67575

3. **#54181 [severity:high] 托管服务卡死、看门狗恢复丢失会话（404）、重启竞争**
   service 相关问题组合导致本地服务无响应并静默销毁会话，涉及 2.0.25/2.0.26 版本对比，评论 8 条。
   https://github.com/anomalyco/opencode/issues/54181

4. **#56032 server：增加禁用服务启动时自动恢复会话的选项**
   服务启动会无条件恢复所有挂起会话，未清理停机时在途回合会自行消耗 token 且无配置可关闭，👍10 为今日最高之一。
   https://github.com/anomalyco/opencode/issues/56032

5. **#53019 [FEATURE] v2 插件无法转换助手文本用于展示（或完成时）**
   插件需要处理模型输出中的标记文本，👍14 为今日最高，反映插件扩展能力是强需求。
   https://github.com/anomalyco/opencode/issues/53019

6. **#53382 [FEATURE] Desktop/Web 会话内容宽度可调**
   关联多个历史请求及已关闭的 wide-mode 实现，👍4、评论 10 条，属长期未满足的 UI 体验诉求。
   https://github.com/anomalyco/opencode/issues/53382

7. **#47665 cli(v2)：带 --server 时位置参数目录仍在本地解析，远程路径失败**
   已复现，`opencode2 <dir> --server` 本地 chdir 报 ENOENT，影响远程开发工作流。
   https://github.com/anomalyco/opencode/issues/47665

8. **#58111 主机休眠后健康的后台服务被误杀**
   探针超时被当作无响应，客户端向正常服务发送 SIGTERM/SIGKILL 并重建，影响在途工作。
   https://github.com/anomalyco/opencode/issues/58111

9. **#59677 侧边栏会话成本虚高约 10⁶ 倍（catalog 费率按 $/token 而非 $/M token）**
   会话成本显示约 $8.3M，计费单位换算错误直接影响用户对成本的信任。
   https://github.com/anomalyco/opencode/issues/59677

10. **#57199 provider：cacheFormat "anthropic" 将 cache_control 放入 tool message content，网关忽略导致工具结果后无缓存**
    影响 Anthropic 兼容网关的缓存命中与成本，属 provider 兼容性关键问题。
    https://github.com/anomalyco/opencode/issues/57199

其他值得留意：#67726 AMD Token Lab 报 "Invalid Token Lab API key"（昨日正常）；#67717 Code Mode `llm()` 带 schema 报 "Tool 'respond' not found"（已关闭）；#67639 用户反馈 Beam Free 模型疑似下架（已关闭）；#45926 apply_patch 未处理 CRLF 导致混合换行（已复现）；#49428 Windows 桌面服务将用户主目录与盘符根注册为幽灵项目。

## 4. 重要 PR 进展（10 条）

1. **#67736 [contributor] fix(pairing)：Desktop/TUI/CLI 配对二维码编码可达的本地与隧道链接**
   此前 TUI `/pair` 编码 `127.0.0.1`、Desktop 仅编码隧道 URL，修复后扫码可用。
   https://github.com/anomalyco/opencode/pull/67736

2. **#67733 [contributor] feat(desktop)：在 Pair a device 对话框中编辑配对地址**
   关闭 #67459，操作项调整为 Edit、Refresh 等。
   https://github.com/anomalyco/opencode/pull/67733

3. **#67739 chore(cli-rs)：发布包中在 opencode-native 旁附带 TypeScript server**
   修改 release-cli-rs 工作流，使发布归档符合分发计划。
   https://github.com/anomalyco/opencode/pull/67739

4. **#67729 fix(cli-rs)：移植 auth login 顺序、AppImage 环境与 run stdin 中止**
   对齐 dev 分支三项变更，含 `google-ai-plan` 排序调整。
   https://github.com/anomalyco/opencode/pull/67729

5. **#67734 [needs:compliance] fix(mcp)：按连接记住不支持的 resource templates**
   属 #67617 的一部分，处理资源模板发现；SSE 重连与鉴权告警仍开放。
   https://github.com/anomalyco/opencode/pull/67734

6. **#67728 [needs:compliance] fix(app)：在恢复的会话路由上显示不可用的服务器**
   关闭 #67516，针对 WSL 发行版 sidecar 未就绪场景。
   https://github.com/anomalyco/opencode/pull/67728

7. **#67716 fix(app)：无标签页的会话保持侧边区域可用**
   修复 Inbox 布局路由到未打开 shell 标签的会话问题（关闭 #67681）。
   https://github.com/anomalyco/opencode/pull/67716

8. **#67485 fix(core)：使用 Ollama 已加载模型的窗口**
   基于 #67482 的后续提交，改进 Ollama 上下文窗口选择。
   https://github.com/anomalyco/opencode/pull/67485

9. **#63097 fix(acp)：命令流式输出保留至执行器返回**
   关闭 #53914，从 #53913 变基并收窄为命令流式修复。
   https://github.com/anomalyco/opencode/pull/63097

10. **#67307 [contributor] feat(tui)：原生剪贴板不可用时回退到 wl-clipboard/xclip**
    Linux 下 OpenTUI 通过 Wayland 访问剪贴板失败时的回退方案，关联 #66351。
    https://github.com/anomalyco/opencode/pull/67307

此外，文档类 PR 持续补充生态：#67682 添加 opencode-github-app，#63750 添加 @neuraltrust/opencode-trustguard 插件。#67731 为 `/fork` 选择器新增 Full session 行（已关闭）。

## 5. 功能需求趋势

- **插件扩展能力**：v2 插件需要能转换/拦截助手文本输出（#53019，👍14），并需要能应答会话表单事件（PR #59655）。
- **UI/桌面体验**：会话内容宽度可调（#53382）、移动端 agent 选择器缺失（#62332）、`/fork` 会话全量入口等。
- **远程与多端协作**：`--server` 远程路径解析（#47665）、配对二维码可达性（PR #67736、#67733）。
- **服务生命周期控制**：禁用自动恢复（#56032）、休眠/唤醒后的服务稳定性（#58111）、重启竞争（#54181）。
- **provider 兼容与成本准确性**：Anthropic 缓存格式（#57199）、成本单位换算（#59677）、第三方模型接入（#67726）。

## 6. 开发者关注点

- **数据安全与破坏性操作防护**是今日最大痛点：Windows 递归删除事故（#67586）需要更严格的删除确认与作用域限制；更新检查泄露 token（#67575）需要敏感信息隔离。
- **后台服务不稳定且缺乏可配置性**：自动恢复消耗 token、休眠后误杀健康服务、看门狗恢复丢会话，三者共同侵蚀对本地服务的信任。
- **V2 迁移中的一致性问题**：CLI 远程路径、Code Mode schema 调用、Plan/Build 模式切换（#66939，已关闭）、标题 agent 行为异常（#54185）等。
- **跨平台细节**：Windows 幽灵项目（#49428）、PowerShell 下 `service status` 不可识别（#67591）、Linux 剪贴板回退（PR #67307）。
- **成本可观测性**：成本显示数量级错误（#59677）与缓存失效（#57199）直接影响用户对费用的判断。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报（2026-12-02）

数据来源：github.com/badlogic/pi-mono（earendil-works/pi）。过去 24 小时无新版本发布；Issues 更新 42 条，PR 更新 25 条。

## 1. 今日速览

今日社区焦点集中在 **Windows 终端兼容性**：OSC 颜色查询应答泄漏进输入框（#10256）与相应修复 PR #12750 同日推进，另有大型会话重绘、连接清理等性能与资源问题持续发酵。同时，新模型与推理服务接入需求活跃，包括 Gemini 4 长解码、多家托管推理厂商与 llama.cpp 集成。

## 2. 版本发布

过去 24 小时无新版本发布。

## 3. 社区热点 Issues（10 条）

1. **#10256 [OPEN] 终端颜色查询应答泄漏进 prompt，BEL 触发外部编辑器**（26 条评论，👍4）
   0.99.x 在 mintty/ConPTY 等 Windows 终端启动时把 `;0;rgb:...` 等应答写入输入框并打开外部编辑器，0.87.1 不受影响。评论量为今日最高，属高影响回归，PR #12750 已给出修复方案。
   https://github.com/earendil-works/pi/issues/10256

2. **#9549 [OPEN] 大型会话每帧重绘，resize 触发整体重发，单核满载**（21 条评论）
   Windows 11 / Windows Terminal 下的全屏性能问题，报告的复现数据由本地 agent 协助采集并披露。全屏大型会话可用性是高频痛点。
   https://github.com/earendil-works/pi/issues/9549

3. **#4180 [CLOSED] 超链接不再可点击**（23 条评论）
   更新后因切换备用终端模式导致 URL 无法点击，现以 `closed-because-bigrefactor` 关闭。互动量大，说明 TUI 交互回归对日常使用影响显著。
   https://github.com/earendil-works/pi/issues/4180

4. **#12076 [OPEN] 压缩逻辑：Pi 静默结束工具循环而非执行压缩**（5 条评论）
   Pi 1.5.2 + vLLM 下，接近上下文上限时反复压缩无效后静默终止。涉及长任务可靠性，且与本地推理后端组合相关。
   https://github.com/earendil-works/pi/issues/12076

5. **#11921 [OPEN] [fix-available] tool_search 对 direct MCP 工具返回“未找到”**（👍1）
   以 `exposure: "direct"` 声明的 MCP 工具从未写入系统提示，导致检索失败。已有修复，影响 MCP 扩展生态的正确性。
   https://github.com/earendil-works/pi/issues/11921

6. **#12147 [OPEN] RPC 模式下 session_start 期间的扩展对话框无法应答**
   Pi 发出 `extension_ui_request` 后不读取响应，约 20ms 后以状态 0 退出。直接影响以 RPC 模式做自动化的集成方。
   https://github.com/earendil-works/pi/issues/12147

7. **#12749 [CLOSED] Windows 上 pi 被强制关闭后 stdio MCP 子进程不被回收**
   宿主机退出后 MCP 服务器及孙进程残留，`close()` 无法执行。资源泄漏类问题，对长期运行的开发环境有实际影响。
   https://github.com/earendil-works/pi/issues/12749

8. **#10386 [OPEN] [durable] 期望支持宿主 coding-agent 扩展（AgentSession 运行时或 hook 对齐）**
   要求 pi-durable 能托管 coding-agent 扩展，属平台扩展能力诉求（👍2）。
   https://github.com/earendil-works/pi/issues/10386

9. **#12727 [CLOSED] 输入对话框与 /tree 搜索丢失 Shift/CSI-u 可打印按键**
   xterm `modifyOtherKeys` 环境下大写字母与符号在主编辑器可用、在对话框中被吞。同日多笔相关修复 PR 跟进。
   https://github.com/earendil-works/pi/issues/12727

10. **#12586 [OPEN] 为 Gemini 4 在 Google 适配器中支持可选 automaticContinuation（Long Decode）**
    `google-generative-ai` 与 `google-vertex` 的 `buildParams()` 目前硬编码 `automaticContinuation: false`。新模型能力启用需求。
    https://github.com/earendil-works/pi/issues/12586

另：一批由 AizenvoltPrime 提交的可注入性需求（#12745–#12748，ModelRuntime 内存配置、请求钩子、llama.cpp 客户端导出、Bedrock 适配 `options.fetch`）均于当日关闭，反映扩展作者对可测试性与代理配置的强烈需求。

## 4. 重要 PR 进展（10 条）

1. **#12750 [OPEN] fix(tui)：丢弃失去起始的终端颜色应答**
   修复 #10256，并覆盖 #10717、#10742、#10970、#12254 及 #10250 中 DA1 后的完整应答；相比 #11642 不扣留或延迟输入。今日最关键修复。
   https://github.com/earendil-works/pi/pull/12750

2. **#11370 [OPEN] feat(ai,coding-agent)：新增 DeepInfra、Nebius、Ollama Cloud、Scaleway、SiliconFlow、StepFun 六家提供方**
   基于 models.dev 的厂商活跃度与 issue 需求选取，堆叠于 #11369。属大范围模型接入扩展。
   https://github.com/earendil-works/pi/pull/11370

3. **#12763 [OPEN] fix(coding-agent)：导出会话头统计全部 usage**
   关闭 #12762；原头部仅统计 assistant 消息，而 `/session` 与页脚还计入缓存预热、工具结果、压缩与分支 usage，导致数字不一致。
   https://github.com/earendil-works/pi/pull/12763

4. **#12759 [OPEN] fix(coding-agent)：工具路径保留已存在的 @ 开头目录**
   修复内置文件工具无条件剥离前导 `@`（为兼容模型复制 `@file` 引用）导致 `@` 命名目录不可用的问题，关闭 #12758。
   https://github.com/earendil-works/pi/pull/12759

5. **#12757 [OPEN] fix(coding-agent)：对齐 auth.provider 型 MCP 服务器的 /mcp 登录 UI 与提示**
   CLI 已适配 `auth.provider`（如 Radius），但 `/mcp` 扩展未同步，关闭 #12756。
   https://github.com/earendil-works/pi/pull/12757

6. **#12754 / #12752 [CLOSED] feat(llama)：向扩展暴露 login/logout 与 LlamaClient**
   允许扩展自行管理 llama 服务器并在 setup 后自动登录提供方。
   https://github.com/earendil-works/pi/pull/12754

7. **#12751 [CLOSED] 修复 `pi auth login llama.cpp` 报 Unknown provider**
   llama.cpp 不在内置提供方目录（#12096），其内置扩展在会话启动时才注册提供方。降低本地推理用户的登录门槛。
   https://github.com/earendil-works/pi/pull/12751

8. **#12744 [CLOSED] fix(ai,mcp,p2)：回环服务器关闭时清理浏览器空闲连接**
   浏览器预连接/保活套接字在 `http.Server.close()` 后残留，属连接与资源泄漏修复。
   https://github.com/earendil-works/pi/pull/12744

9. **#12740 [CLOSED] fix(tui,coding-agent)：Input 与 /tree 的 Shift+Backspace/Delete，及 p2 与示例中的可打印键**
   #12728 的后续补齐，覆盖 Kitty 键盘协议与 `modifyOtherKeys` 下的按键解码缺口（关联 #12727）。
   https://github.com/earendil-works/pi/pull/12740

10. **#12720 [CLOSED] fix(tui)：`@` 文件补全调用 fd 时用 `--` 终止选项**
    以 `-` 开头的查询（如 `@-test`）会被当作 fd 选项，`escapeRegex` 未处理连字符，关闭 #12719。
    https://github.com/earendil-works/pi/pull/12720

其他：#12764 提交“仅思考内容响应”的展示方案提案；#12768 新增 p3 参考文档；#12725 修复共享 OAuth 回调服务器未关闭残余套接字。

## 5. 功能需求趋势

- **终端兼容性与 TUI 健壮性**：Windows（mintty、ConPTY、Windows Terminal）、xterm `modifyOtherKeys`、Kitty 键盘协议下的颜色查询、超链接、按键解码、autowrap 漂移、全屏重绘等问题密集出现，是当前最高频方向。
- **模型与提供方接入**：Gemini 4 Long Decode（automaticContinuation）、六家托管推理厂商批量接入、llama.cpp 登录与管理、Kimi K2.7 Code 推理输出异常，显示对新模型与多后端的需求旺盛。
- **MCP 与扩展生态**：direct/deferred 工具暴露与提示注入、`/mcp` 登录 UI、Windows stdio 子进程回收、RPC 模式下扩展对话框交互。
- **可扩展性与可测试性**：ModelRuntime 请求钩子、内存模型配置、可注入 `fetch`、Bedrock requestHandler、llama 客户端导出等改造请求集中出现，常与代理配置和单元测试需求绑定。
- **长任务与上下文管理**：压缩循环失败、上下文上限附近的静默终止、Long Decode 续写。

## 6. 开发者关注点

- **Windows 是当前缺陷最集中的平台**：颜色应答泄漏、子进程残留、全屏性能、渲染漂移均出自 Windows 终端栈，跨终端一致性需系统治理。
- **回归敏感与归档节奏**：0.99.x 引入的启动输入污染被视为高影响回归；同时今日大量 issue 以 `no-action`、`untriaged`、`closed-because-bigrefactor` 关闭，部分修复由等效 PR 承接，建议关注替代方案是否合入。
- **本地/自托管推理链路的可用性**：vLLM、llama.cpp 组合下出现登录失败、压缩失效、思考内容被误当回复，社区希望提供方发现与注册机制更一致。
- **代理与网络环境**：`fetch` 注入、requestHandler、OAuth 回调套接字清理等请求说明企业代理与测试环境适配是明确痛点。
- **一致性细节**：会话统计口径、路径解析对 `@` 的处理、CLI 与扩展 UI 提示不一致，虽为小缺陷但反馈频率高。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报（2026-12-02）

## 今日速览

今日发布 v0.29.2 稳定版，新增只读 Session Skills API，并支持 Web Shell 按模型配置思考（think）设置；同时 SDK TypeScript v0.1.43 跟随 CLI 0.29.2 同步发布。社区方面，CI 流水线失败类自动报告仍占据 Issue 高评论榜，Managed Agent 的跨副本、时钟一致性问题成为 PR 修复主线。Web Shell 的 worktree 路径解析与 Artifacts 面板状态同步则是真实用户反馈的新痛点。

---

## 版本发布

**v0.29.2（稳定版）**
- 新增只读 API `GET /v1/agents/sessions/{sessionId}/skills`，返回用户可调用 Session Skills 的有序名称与描述（[PR #18674](https://github.com/QwenLM/qwen-code/pull/18674)）。
- Web Shell 的 Settings → Models 现在支持按模型配置 think（思考）设置。

**sdk-typescript v0.1.43**
- SDK 打包 CLI 版本 0.29.2（来源为 npm 上最新稳定 CLI）。发布 PR：[#18952](https://github.com/QwenLM/qwen-code/pull/18952)。

**v0.29.2-preview.0 / v0.29.1-nightly.20261201.f074366e**
- 两者均包含 CI 修复：将旧 transcript renderer 的拉取路由经代理、npm registry 镜像与校验缓存（[PR #18678](https://github.com/QwenLM/qwen-code/pull/18678)，作者 @wenshao）。

---

## 社区热点 Issues

1. **[#18342](https://github.com/QwenLM/qwen-code/issues/18342) Main CI failed: E2E Tests — no test identified**（185 评论，OPEN）
   自动 CI 失败报告，评论量最高。报告自带"临时性"声明，说明失败可能已被新提交覆盖，但持续堆积的评论反映 CI 稳定性仍是社区最大噪音源。

2. **[#18258](https://github.com/QwenLM/qwen-code/issues/18258) Managed Agent gate — HostedMonitorRunFaultGatesIT.fg8cProcessCrashesNeverDuplicateOrFabricateOnMySql**（110 评论，OPEN）
   Managed Agent 故障门禁测试在 MySQL 上失败，涉及进程崩溃后不重复/不伪造的语义保证。评论多说明该测试门禁是发布关键路径。

3. **[#18514](https://github.com/QwenLM/qwen-code/issues/18514) proposal(managed-agent): Enable pull scheduling for Hosted Harness**（24 评论，OPEN，P2）
   提议让 Hosted Harness 通过出站 HTTP 长轮询从 Java 控制平面领取可运行的 Session 工作，Harness 自报协议能力与可用槽位。是社区少见的架构级提案，值得关注设计讨论。

4. **[#18781](https://github.com/QwenLM/qwen-code/issues/18781) Managed Agent gate — SessionRecoveryInitialStateTest.withdrawingAnAttemptAndCancellingCannotHideALostBoundJournal**（20 评论，OPEN）
   会话恢复初始状态测试失败，指向"撤回尝试并取消时不能隐藏丢失的绑定日志"这一数据一致性约束。

5. **[#18269](https://github.com/QwenLM/qwen-code/issues/18269) Managed Agent gate — HostedHookCancelFaultGatesIT.fg13dDeleteDrainsHeldAsyncHook…**（13 评论，OPEN）
   Hosted Hook 取消相关故障门禁在 MySQL 上失败，涉及会话结束/删除时的一次性语义。

6. **[#18921](https://github.com/QwenLM/qwen-code/issues/18921) Web Shell: 点击指向 git worktree 内文件的相对路径时打开 'GET /stat: ENOENT'**（4 评论，OPEN，P2，2026-12-02 新建）
   真实用户报告：worktree 由 `/git/worktrees` 列出，却对文件路径解析不可见。影响 agent 在 worktree 中写文件后的可点击预览，是今日新出现的明确缺陷。

7. **[#18911](https://github.com/QwenLM/qwen-code/issues/18911) web-shell: Artifacts 面板在会话运行时回收后保留陈旧标签页**（4 评论，OPEN，P2）
   0.28.4 上的真实事故：daemon 空闲卸载会话后，Artifacts 面板标签页未与 daemon 状态对账，点击报原始 ENOENT。暴露 Web Shell 与 daemon 生命周期解耦问题。

8. **[#14248](https://github.com/QwenLM/qwen-code/issues/14248) Managed Agent: Turn 调度租约使用 JVM 时钟，时钟超前的节点会抢占活跃 Turn**（3 评论，OPEN，P2）
   较早期（2026-10-15 创建）但今日仍有更新，指出 `dispatch_lease_until` 依赖 `Clock.systemUTC()` 的安全隐患。今日已有对应修复 PR（见下）。

9. **[#17666](https://github.com/QwenLM/qwen-code/issues/17666) 功能请求：让内置 image_gen 工具支持 Qwen 订阅认证**（3 评论，OPEN，P2）
   Plus 订阅已含 AI 图像生成，用户希望同一订阅在 Qwen Code 的 image_gen 工具中生效，属于账号/权益打通需求。

10. **[#18934](https://github.com/QwenLM/qwen-code/issues/18934)……**（见 PR 章节）
    补充一条 Issue 层关注：**[#17816](https://github.com/QwenLM/qwen-code/issues/17816) web-shell: 从冷会话恢复 Artifacts 标签页失败，"No session with id"**（4 评论，OPEN，P2）。与 #18911 同源，共同反映冷/热会话状态恢复缺陷。

---

## 重要 PR 进展

1. **[#18934](https://github.com/QwenLM/qwen-code/pull/18934) perf(managed-agent): Batch Hosted Harness message reads**
   Hosted Harness 将各 Session 历史中未缓存的 inline 消息体按最多 32 条成批请求；Session Store 在单一 retirement lease 下校验 writer 授权并按请求顺序校验消息体，降低读取开销。

2. **[#18953](https://github.com/QwenLM/qwen-code/pull/18953) fix(managed-agent): Run Turn dispatch leases on database time**
   将 Turn 调度租约与重试截止时间从各 Java 实例时钟迁移到数据库时钟，直接回应 Issue #14248 的时钟漂移抢占问题。

3. **[#18955](https://github.com/QwenLM/qwen-code/pull/18955) feat(managed-agent): Make ACP v1 stateless across replicas and harden P0**
   将 Managed Agent ACP v1 的 HTTP/SSE 端点改造为无状态多副本服务，无需粘性会话、不强依赖 Redis 或 RocketMQ LiteTopic，同时关闭 P0 运维问题。

4. **[#18958](https://github.com/QwenLM/qwen-code/pull/18958) feat(mods): let Mods read the session's messages and identity**
   允许 Mods 在所有宿主中调用 `$.session.messages()` 与 `$.session.identity()`。messages 按 transcript 从旧到新返回主对话记录，扩展 Mod 的能力边界。

5. **[#18956](https://github.com/QwenLM/qwen-code/pull/18956) feat(hooks): 当 onFailure 为 "block" 的 hook 失败时阻断动作**
   命令或 HTTP hook 可设置 `onFailure` 为 `"continue"`（默认）或 `"block"`；设为 block 后失败行为等同 exit code 2，例如 PreToolUse 失败将拒绝该调用。

6. **[#18950](https://github.com/QwenLM/qwen-code/pull/18950) feat(web-shell): 支持自定义左侧栏条目与主区域视图**
   在 Web Shell 客户端 API 中为宿主应用提供一流支持，可在顶部主导航等处注入自定义左栏条目和自定义主区域视图，增强嵌入式集成能力。

7. **[#18887](https://github.com/QwenLM/qwen-code/pull/18887) feat(web-shell): 在会话徽标上呈现 GitHub PR 关注信号**
   在会话目录、概览、选择行与详情中，为已绑定的 GitHub PR 徽标加入实时开发者关注信号，与现有 PR 编号和生命周期信息并列。

8. **[#18832](https://github.com/QwenLM/qwen-code/pull/18832) feat(web-shell): 为子会话任务新增 Stop 控制**（关闭 #18821）
   在右侧子会话任务面板为运行中的子任务添加 Stop 按钮（含等待输入状态），复用 `DaemonClient.cancel(sessionId)` 与对应 POST 接口。

9. **[#18171](https://github.com/QwenLM/qwen-code/pull/18171) fix(lsp): 拉取诊断不支持时回退到推送诊断**
   Qwen Code 现声明 `textDocument.publishDiagnostics` 并按服务器连接与文档缓存最新报告；服务器对 `textDocument.diagnostic` 返回 `-32601`（方法未找到）时回退查询，提升对 LSP 服务器差异的兼容性。

10. **[#18858](https://github.com/QwenLM/qwen-code/pull/18858) feat(verify-pr): 为 trusted-shared-kernel 轮次增加宿主编排的 bwrap 后端**
    在 Linux 上为 `/verify-pr` 增加可选的 Bubblewrap 轻量沙箱后端（与现有容器后端并存），用于分类为 trusted-shared-kernel 的轮次。

---

## 功能需求趋势

- **Managed Agent 架构演进**：pull 调度（#18514）、无状态多副本 ACP（#18955）、数据库时钟一致性（#18953）、批量消息读取（#18934）——多副本、跨节点一致性是当前主线。
- **Web Shell 深度集成**：自定义导航与主视图（#18950）、PR 关注信号（#18887）、子会话 Stop（#18832）——Web Shell 正从 UI 界面演进为可嵌入宿主平台的界面层。
- **会话生命周期与状态恢复**：#18911、#17816 均指向 daemon 回收/冷会话恢复时的状态对账缺失，属于高频缺陷方向。
- **扩展点能力**：Mods 读取会话（#18958）、hook 失败策略（#18956）、LSP 回退（#18171）——可编程性与兼容性需求持续上升。
- **账号权益打通**：image_gen 与 Qwen 订阅认证（#17666）。

## 开发者关注点

- **CI 稳定性是第一噪音**：评论榜前列几乎全为 CI 失败自动报告（#18342、#18258、#18264、#18287、#18380、#18590），且多条标注"临时性/可能已被覆盖"，说明自动生成报告的去重与自动关闭机制有待改进。
- **Managed Agent 测试门禁脆弱**：#18258、#18781、#18269、#18287 均聚焦托管 Agent 在 MySQL、故障注入场景下的测试，稳定性直接影响发布节奏。
- **时钟与分布式一致性**：JVM 时钟漂移导致 Turn 抢占（#14248），已成为真实安全/正确性担忧，并有专门修复。
- **Web Shell 与 daemon 状态脱节**：worktree 路径解析（#18921）、Artifacts 陈旧标签页（#18911）、冷会话恢复（#17816）构成同一类用户可感知故障。
- **供应链与安全流水线**：依赖 CVE 审计失败（#18397）、Nightly CodeQL 未完成（#18408）持续未闭环，另有隔离 fork 评审凭据的 CI PR（[#18470](https://github.com/QwenLM/qwen-code/pull/18470)）；分支评审改用 job-scoped GitHub token 替代维护者级 bot PAT，属于凭据安全改进。

---

*注：部分 Release 说明在原始数据中被截断，本文仅呈现可确认的内容；Issue/PR 评论数中标注 `undefined` 者以原数据为准。*

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报（2026-12-02）

> 数据来源：github.com/Hmbown/DeepSeek-TUI（条目链接均指向 codewhale-hq/Codewhale 仓库）

## 1. 今日速览

今日无新版本发布，社区活动集中在 Issues 与 PR 两条线：4 条 Issue 更新中 2 条为当日新建，分别指向 Skills 按需加载的可靠性缺口与安全巡检 PAT 缺失的持续阻塞；PR 侧 22 条更新以依赖升级为主，另有沙箱、指标展示、委派存储等实质性修复。外部贡献者（尤其是 NieZhuZhu 的桥接渲染修复系列）活跃度显著。

## 2. 版本发布

过去 24 小时无新版本发布。

## 3. 社区热点 Issues（共 4 条，全部列出）

1. **#7433 [OPEN] 提案：在 agent 工作前增加维护者门禁，工作后增加回归阶段**
   涉及 bug/enhancement 及 tui、mcp、core、state 多个领域，评论数最多（4 条）。作者指出此前在 #6541、#6506 关闭后仍无覆盖"行为变更协议"的 Issue，本条源自 #7432 案例，属于流程治理层面的基础性提案，值得维护者优先讨论。
   https://github.com/codewhale-hq/Codewhale/issues/7433

2. **#7648 [OPEN] Skills：按需开关无法让指定 skill 稳定常驻**
   当日报新建，2 条评论。涉及 tui、install、state。作者已排查 "skills index"、"always_load"、"skill discoverability"、"on-demand skills" 等关键词，指出 #7432 只覆盖渲染与预算回归，本条聚焦"无法可靠保证某 skill 存在"的能力缺口，直接影响用户对 Skills 机制的信任。
   https://github.com/codewhale-hq/Codewhale/issues/7648

3. **#7651 [OPEN] 安全巡检 2026-12-02**
   由 devin-ai-integration[bot] 当日自动提交，暂无评论。核心问题：`GITHUB_CODEWHALE_SECURITY_PAT` 未配置，默认集成 token 在两个告警端点均返回 HTTP 403，导致夜间安全巡检连续第三轮（同 #7626、#7581）无法读取告警清单。属于运维阻塞项，非产品 bug，但会持续造成安全可见性空白。
   https://github.com/codewhale-hq/Codewhale/issues/7651

4. **#7641 [OPEN] bug(subagent)：subagents.v3.json 的 16 MiB 硬上限静默丢弃已完成的 agent**
   Linux/TUI/core/state，暂无评论。复现路径清晰：子 agent 完成后结果未提交，父进程仅抛出可重试告警（`delegated store exceeds th...`）而非失败。该行为会掩盖数据丢失，属于可信度较高的正确性缺陷。
   https://github.com/codewhale-hq/Codewhale/issues/7641

> 说明：提供的 24 小时 Issue 更新仅 4 条，未凑满 10 条，此处据实全列。

## 4. 重要 PR 进展（按重要性排序，共 10 条）

1. **#7649 [OPEN] fix(sandbox)：bubblewrap 探测失败时拒绝 workspace-write 命令**
   外部贡献者 EddieMurphy89。问题在于 `bwrap::is_available()` 探测失败后，`SandboxManager::select_sandbox` 对 workspace-write 返回 `SandboxType::None`，造成沙箱静默降级，属安全相关修复。
   https://github.com/codewhale-hq/Codewhale/pull/7649

2. **#7650 [OPEN] feat(metrics)：文本报告中按模型展示缓存读取、命中率与推理量**
   外部贡献者 ruanchaves，对应 #6011 第 2 项。`--json` 输出已含这些字段，但文本报告只打印费用与输入/输出 token，补齐后可提升日常成本观测效率。
   https://github.com/codewhale-hq/Codewhale/pull/7650

3. **#7617 [OPEN] fix(engine)：为迁移后的 state root 重新锚定委派存储切换**
   SparkofSpike 提交，与 Issue #7641 同一问题域。用户将 state root 迁移到链接后，委派子 agent 存储无法接入，导致会话切换中止、UI 报"Engine session 不再匹配"。
   https://github.com/codewhale-hq/Codewhale/pull/7617

4. **#7640 [OPEN] fix(bridges)：跨回复保留更长的 Markdown 围栏**
   NieZhuZhu。桥接分片时，四反引号包裹的教程示例会被按原宽度重开重闭，造成渲染错误，修复后长脚本文档在分片回复中保持正确。
   https://github.com/codewhale-hq/Codewhale/pull/7640

5. **#7639 [CLOSED] fix(wecom)：观察超时时结束已打开的预览**
   NieZhuZhu。WeCom 已展示部分轮次而观察超时时，原实现把超时通知作为独立回复发送，原预览仍等待结束帧；修复为复用累积回复完成预览。
   https://github.com/codewhale-hq/Codewhale/pull/7639

6. **#7638 [CLOSED] fix(runtime-sdk)：SSE 帧取最后一个 event 与有效 ID**
   NieZhuZhu。字段重复时原实现取首个值，可能给 Fleet 事件错误的状态与重放游标。
   https://github.com/codewhale-hq/Codewhale/pull/7638

7. **#7637 [CLOSED] 保留 Telegram 代码块内的三反引号**
   NieZhuZhu。Telegram 回复含三反引号示例时，桥接会提前闭合代码块，纯文本重试路径还会删除反引号；两条渲染路径均已修复。
   https://github.com/codewhale-hq/Codewhale/pull/7637

8. **#7636 [CLOSED] docs(bridges)：飞书/WeCom 群前缀更正为 /ds 而非 /cw**
   divya0795。README 写 `/cw`，但飞书代码为 `FEISHU_GROUP_PREFIX || "/ds"`，文档与实现不一致，属易误导用户的文档缺陷。
   https://github.com/codewhale-hq/Codewhale/pull/7636

9. **#7566 [OPEN] build(deps)：Bump codewhale-hq/Codewhale 至 f3cd488**
   Dependabot，CI 依赖更新，已跨多日持续更新。
   https://github.com/codewhale-hq/Codewhale/pull/7566

10. **#7643 / #7642 [CLOSED] chore(deps)：npm_and_yarn 组 cross-spawn 7.0.6→7.1.2 及 glob 更新**
    两条 Dependabot PR 均已于当日关闭（分别覆盖 /web 与 /crates/engine/extension-host）。
    https://github.com/codewhale-hq/Codewhale/pull/7643
    https://github.com/codewhale-hq/Codewhale/pull/7642

## 5. 功能需求趋势

基于本轮全部 4 条 Issue 的标签与内容，可提炼出以下方向：

- **状态与持久化可靠性（area:state 出现 4/4 次）**：是本轮最集中的主题，涉及委派子 agent 存储上限（#7641）、迁移后存储切换（#7617）、Skills 常驻能力（#7648）与巡检状态读取（#7651）。
- **Skills 管理机制**：从"按需加载"转向"可确定地保证某 skill 存在"，指向 `always_load`/skill 索引类的显式声明能力。
- **流程与安全治理**：维护者门禁 + 回归阶段的提案（#7433）与自动化安全巡检的凭据供给（#7651），反映社区对变更可控性与安全可见性的诉求。
- **TUI 层面的可见性问题**：多条 Issue 均涉及"静默丢弃/静默降级/告警代替失败"，用户期望更明确的错误暴露。

## 6. 开发者关注点

- **静默失败是核心痛点**：16 MiB 上限丢 agent 结果仅给可重试告警（#7641）、bubblewrap 探测失败降级为无沙箱（#7649），都表现为"不报错的错误"，是最影响信任的一类问题。
- **错误信息可操作性**：Issue #7648 反复通过关键词自查以证明非重复，说明现有索引与文档难以让用户自助判断 skill 状态。
- **文档与实现漂移**：#7636 显示群前缀文档与代码默认值不一致；建议补充文档-代码一致性校验。
- **外部贡献活跃但需审阅**：NieZhuZhu 一人贡献 5 条桥接/运行时修复（4 条已关闭），ruanchaves、EddieMurphy89 提交了指标与沙箱修复；维护者审阅带宽可能是当前瓶颈。
- **重复性运维阻塞**：`GITHUB_CODEWHALE_SECURITY_PAT` 缺失已第三次记录（#7626、#7581、#7651），需从流程上一次性解决而非持续开单。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*