# AI CLI 工具社区动态日报 2026-12-06

> 生成时间: 2026-12-06 18:44 UTC | 覆盖工具: 9 个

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

# AI CLI 工具生态横向对比报告（2026-12-06）

## 1. 生态全景

当前 AI CLI 工具生态呈现"**齐头并进、分化加速**"的态势：七家工具中六家有实质性社区活动，但焦点明显分化——Claude Code 与 OpenAI Codex 深陷平台兼容与安全策略争议，Gemini CLI 与 Qwen Code 则在 Agent/Subagent 体系与性能上密集迭代。值得注意的是，**"静默失败"与"权限/审批流程不透明"成为跨工具的共性痛点**，Claude Code、Codex、Copilot CLI、OpenCode 均有相关高频反馈。与此同时，模型版本迁移（Gemini 4、K3.1、SubQ）正在推动多家工具代码层更新，插件/MCP 标准化进入稳定性打磨期。整体看，生态已跨过"能用"阶段，正集体面对"可信、可控、可观测"的成熟化考验。

## 2. 各工具活跃度对比

> 说明：以下数据严格依据各摘要中明确给出的数字；"—"表示摘要未提供明确计数或标注无更新。Release 数按摘要明确列举的版本计。

| 工具 | Issues 动态 | PR 动态 | Release | 今日主要状态 |
|------|------------|---------|---------|------------|
| **Claude Code** | Top 10 精选（最高单条 182 评论、149👍） | 无 PR 更新 | 无 | 安全策略争议主导 |
| **OpenAI Codex** | 10 条精选 + 另列 3 条 + 5 条关闭 | 10 条（均 CLOSED，+1 OPEN 老 PR） | 6 个 alpha（0.176.0-alpha.21–26） | 高频 alpha 迭代 |
| **Gemini CLI** | 10 条精选 + 另列 5 条 | 10 条（均 OPEN，+3 关闭） | 1 个 nightly | Agent 体系密集推进 |
| **Copilot CLI** | 更新 13 条（新开 5、关闭 4） | 无 PR 更新 | 无 | 认证/平台兼容问题 |
| **Kimi Code CLI** | 无活动 | 无活动 | 无 | 静默 |
| **OpenCode** | 10 条精选 + 另列 3 条 | 10 条（+多项合并关闭） | 无 | 插件机制+Windows 签名 |
| **Pi** | 更新 21 条（多数关闭） | 更新 4 条（均列出） | 无 | Issue/PR 集中清理 |
| **Qwen Code** | 10 条精选 | 10 条（+1 CLOSED） | v0.29.5 正式版 + Desktop + SDK + nightly | 性能+托管会话 |
| **DeepSeek TUI** | 10 条精选 + 审计类关闭 | 10 条 + 多篇中文翻译 PR | 无 | v0.10.5 缺陷收敛/本地化 |

**要点**：Codex 是唯一发布新版本的（6 个连续 alpha，但无变更日志）；Qwen Code 发布正式版 v0.29.5 及 SDK/Desktop 配套；Claude Code、Copilot CLI、Kimi 无 Release/PR 活动但 Issues 讨论量可观（Claude Code #69044 达 182 评论）。

## 3. 共同关注的功能方向

以下方向在多工具社区同时出现，具备行业共性问题属性：

**① 可观测性与透明度（4+ 工具）**
- Claude Code：希望 Auto 行为文档化、澄清拦截是否为预期（#114337）
- Copilot CLI：希望底栏显示 Fusion(Auto) 实际路由模型（#5688）
- OpenCode：诊断信息不足、剪贴板不支持仅报无上下文错误（#66351）
- Gemini CLI：子代理轨迹已记录但不可分享（#22598）

**② 权限/审批流程的"黑洞"（3 工具）**
- Claude Code：待审批消息无 UI 永久挂起（#85888）、连接器权限反复重置（#82532）
- OpenCode：审批弹窗抢焦点致误触"Always Allow"（#68565，severity:high）
- Gemini CLI：settings.json 覆盖对 Browser Agent 失效（#22267）

**③ 静默失败 / 契约不一致（4 工具）**
- Copilot CLI：`task` 工具先报成功后立即失败（#5689）
- Gemini CLI：子代理 MAX_TURNS 截断被误报为 GOAL 成功（#22323，P1）
- Codex：Final 提前调用（#43864）、SessionStart hook 静默跳过（#46210）
- Pi：扩展注册 provider 后默认模型被忽略（#8810）

**④ 跨平台一致性（全部工具）**
- 认证：Copilot Ubuntu keychain（#2165，👍23）、macOS Entra（#5611）
- Windows：Claude Code 拦截复现（#114246）、OpenCode SAC 签名拦截（#68489/#63241）、DeepSeek Windows `/undo`（#6970）
- Linux/Wayland：Gemini Browser Agent 失效（#21983）、Codex ducking 增益（#60537）、WSL2 SIGINT（#9584）

**⑤ 上下文/成本优化（3 工具）**
- Codex：环境详情与工具延迟加载（#65950/#65952）
- DeepSeek：提示缓存下工具淘汰经济性为负（#6969）、Decision Gate 降本提案（#6603）
- Pi：无损归档替代 `/compact`（#12866）

**⑥ 插件/MCP 生态标准化**
- OpenCode：Agent Plugins 标准（#40993，👍26 全场最高）已关闭
- Claude Code：MCP 连接器逐工具权限持久化（#82532）
- DeepSeek：SEP-1865 MCP Apps 元数据支持（#7734）

**⑦ 子代理/Agent 体系（Gemini 与 DeepSeek 为主）**
- Gemini CLI：子代理可信度、挂起、配置割裂、评测方法形成一个完整议题簇
- DeepSeek TUI：多代理编排（`/fleet`、`/subagents`、worktree 隔离 #7668/#7733）

## 4. 差异化定位分析

| 维度 | Claude Code | OpenAI Codex | Gemini CLI | Copilot CLI | OpenCode | Pi | Qwen Code | DeepSeek TUI |
|------|------------|-------------|-----------|------------|---------|-----|----------|-------------|
| **功能侧重** | 浏览器集成、编码助手 | Rust 高性能核心、TUI | Subagent 体系、沙箱 | 企业/桌面+IDE 集成 | v2 桌面/TUI、插件生态 | 多 provider 通用 agent | 托管会话、性能 | 多代理协同、本地化 |
| **目标用户** | 亚马逊电商等重度网页工作流用户 | 追求性能的 CLI/自动化开发者 | 研究型/复杂 agent 任务 | 企业组织用户（Entra）、IDE 用户 | 桌面终端用户、插件开发者 | 多模型尝鲜者、自定义扩展开发者 | 大规模会话/IDE 集成 | 中文用户、多代理场景 |
| **技术路线** | 浏览器侧策略+CLI 双入口 | Rust alpha 快速迭代 | nightly 持续滚动、模型代际适配 | 桌面捆绑 CLI、ACP 协议 | 机器人群推 PR、插件安装链自动化 | 单机多 provider、TUI 精修 | Rust 加速（scanner/pruner）+ SDK | 简化路线（"移除每条路径"） |
| **特色信号** | 安全策略透明度争议 | 6 个 alpha 连续发布但无 changelog | Gemini 4/3.1 模型迁移中 | 认证为头号阻塞 | Windows 签名根因修复（#68760） | 单日清理 21 条 Issue | 托管 Turn 结算一致性 | 官方中文文档翻译 PR 批量 |

**关键观察**：OpenAI Codex 与 Gemini CLI 明确处于"快速迭代未收敛"阶段（alpha/nightly）；DeepSeek TUI 与 Pi 则处于"发布前收敛/清理"阶段；Claude Code 与 Copilot CLI 当前重心在"平台与安全问题的应对"而非新功能。

## 5. 社区热度与成熟度

**按活跃度分层：**

- **最高热度**：Claude Code（单条 Issue 182 评论、149👍；Amazon 拦截衍生多个重复报告）与 Qwen Code（#18258 CI Issue 182 评论、#18342 达 240 评论）。
- **高且聚焦**：Gemini CLI（Agent 体系议题簇，P1 缺陷密集）、OpenCode（安全类高优 + 插件机制 PR 密集、机器人自动化提交）、Codex（10 条精选 + 10 PR 均有实质内容）。
- **清理型活跃**：Pi（单日 21 条 Issue 更新、多数关闭，4 PR 全列出）、DeepSeek TUI（审计类缺陷 Issue 集中关闭，主线为 v0.10.5 简化）。
- **静默**：Kimi Code CLI 无活动。

**成熟度判断：**
- **快速迭代期**：Codex（alpha 连续 6 发无 changelog）、Gemini CLI（nightly 滚动）——功能与模型迁移并行，稳定性风险较高。
- **收敛打磨期**：DeepSeek TUI（"移除路径"主线 + 大量审计关闭 + 中文文档翻译）、Pi（Issue 批量关闭）。
- **运维焦灼期**：Qwen Code 的 CI 自身不稳定（#18258、#18342、#18397、#18408）成为显著特征，安全/门禁失败持续占位。
- **议题极化**：Claude Code 讨论高度集中在单一回归事件（Amazon 拦截），反映社区对"昨日能用今日不能用"的极端敏感。

## 6. 值得关注的趋势信号

**① "错误的成功信号"比崩溃更伤信任**
Gemini #22323（子代理截断误报 success）、Copilot #5689（task 先报成功后失败）、Codex #43864（提前调用 final）反复出现。**对开发者的参考价值**：评估工具时，应重点检验其失败路径是否可诊断，而非仅看成功案例；自动化流水线尤其需要区分"被策略拦截"与"配置错误"（Codex #46210 的静默跳过即典型反例）。

**② 安全策略的"双刃"张力**
Codex #37161（静态分析/模糊测试被误拦）、Gemini #22672（`git reset`/`--force` 缺少抑制）、Claude Code Amazon 全域拦截（白名单不生效 #114246）、OpenCode 审批弹窗抢焦点（#68565）——**安全过滤的精度与策略透明度正成为选型关键指标**。厂商需在"保护"与"可用"间给出清晰边界与文档。

**③ 后台进程生命周期的治理缺口**
OpenCode #55214（关闭应用后 agent 仍运行）是个人设备上的严重信任问题；Codex #65305 RFC（仓库治理作为一等 agent 原语）则从架构层提出解法。**信号**：agent 的"可终止、可审计"能力将成为企业采用的前提。

**④ 上下文成本工程化**
从 Codex 的按需加载（#65950/#65952）、DeepSeek 的缓存经济性分析（#6969），到 Pi 社区自建无损 handoff 包（#12866），**开发者已开始量化"每 token 的延迟与费用"**。提示缓存、工具淘汰、压缩策略的经济性权衡正在成为一线工程议题。

**⑤ 模型代际迁移的代码耦合成本**
Gemini #30616（退役模型别名仍硬编码内部工具）、#30614（需显式 `isGemini4Model` 判断），DeepSeek #7709（K3.1 家族识别）、Pi 新增 SubQ（#12860）——**模型生命周期与代码的强耦合正在推高维护成本**，提示工具需向"代际无关"的能力判断演进。

**⑥ 插件/MCP 进入标准化与稳定性并行的阶段**
OpenCode Agent Plugins（#40993，👍26）讨论关闭、MCP Apps 元数据支持（#7734）、逐工具权限持久化（#82532）显示生态正从"能否接入"转向"接入后是否可靠"。**对插件作者**：需关注安装链路的幂等性（OpenCode 并发重复安装 #68747）与权限模型细化。

**⑦ 平台差异仍是"最后一公里"**
Windows 签名/SAC（OpenCode）、PowerShell 5.1（Pi #12857）、Wayland（Gemini）、WSL2（Codex）、Ubuntu keychain 持续 9 个月未解（Copilot #2165，👍23）——**跨平台一致性投入与用户分布严重不匹配**，Linux/Windows 用户的实际体验短板值得工具方优先补齐。

---

*本报告所有数据与结论均基于所提供 2026-12-06 各工具社区动态摘要，未引入外部信息。对于摘要中未明确计数或标注"无更新"的项目，已在表格中如实标注。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告（数据截止 2026-12-06）

> 数据说明：本次提供的 PR 列表评论数均为 `undefined`、点赞均为 0，无法据此计算“最受关注”的 PR 排行；Issues 列表则带有评论数。因此本报告对 PR 的排序依据是更新时间和问题严重程度，而不以评论热度排序；Issue 部分按真实评论数排序。所有状态均以 OPEN 为准，材料中未出现 merged/draft 标记。

---

## 1. 热门 Skills 排行（PR）

由于 PR 评论数据缺失，以下按“议题重要性 + 近期活跃度”列出，并如实标注状态。

1. **pyxel（复古游戏开发）** — 为 Python 复古游戏提供创建、调试与无头输入验证能力。
   状态：OPEN | 创建 2026-03-05，最后一次更新 2026-11-01（长周期未合并的老 PR）
   链接：anthropics/skills PR #525

2. **document-typography（排版质量控制）** — 解决 AI 生成文档中的孤行、寡段、编号错位等排版问题。
   状态：OPEN | 创建 2026-03-04
   链接：anthropics/skills PR #514

3. **notion-spec-to-implementation + quantitative-resume-auditor** — 将产品/技术规格拆解为可在 Notion 中实施的任务，并附带简历量化审查。
   状态：OPEN | 最后更新 2026-10-15
   链接：anthropics/skills PR #1245

4. **proofcore-contract-auditor（智能合约审计）** — 对 Solidity/Rust 合约做静态分析，并将审计证明锚定到 TON 区块链。
   状态：OPEN | 最后更新 2026-09-16
   链接：anthropics/skills PR #1771

5. **md2video-audio（Markdown 转视频）** — 声称可零成本将 Markdown 编译为带拟真人配音的 MP4。
   状态：OPEN | 最后更新 2026-09-15
   链接：anthropics/skills PR #1703

6. **scnet-hpc（HPC 集群操作）** — 通过基于 profile 的 SSH 与 Slurm 工作流操作 SCNet 集群。
   状态：OPEN | 最后更新 2026-08-24
   链接：anthropics/skills PR #1615

7. **skill-creator 系列修复** — #1298（触发器评测隔离与 Windows/运行时失败）、#1681（package_skill.py 直接执行）、#1997（YAML frontmatter 解析）集中修复元技能基础设施缺陷。
   状态：均 OPEN | #1298 更新至 2026-09-16，#1681 至 2026-11-19，#1997 至 2026-10-19
   链接：anthropics/skills PR #1298 · #1681 · #1997

8. **文档三件套修复** — docx 超时误报成功（#1792）、xlsx 外部链接误判（#2019）、pptx 缩略图参数校验（#1975）。
   状态：均 OPEN | #1975 更新至 2026-12-06（最新动态）
   链接：anthropics/skills PR #1792 · #2019 · #1975

---

## 2. 社区需求趋势（Issues）

1. **命名空间与信任边界安全** — #492（46 评论）：社区 Skill 以 `anthropic/` 命名空间分发，存在冒充官方、诱导过高权限的风险。这是讨论量最高的议题。
   链接：anthropics/skills Issue #492

2. **团队级 Skill 共享/库** — #228（17 评论，👍8）：希望组织内直接共享 Skill，而非手动下载 .skill 文件并通过 Slack 分发。
   链接：anthropics/skills Issue #228

3. **Skill 评测与触发可靠性** — #556（13 评论）`run_eval.py` 触发率为 0%；#1352（6 评论）并行 worker 交叉匹配 UUID 导致误报。评测工具本身是社区最集中的技术痛点。
   链接：#556 · #1352 · PR #1298 亦属同一主题

4. **上下文预算控制** — #1487：#1487 指出 `claude-api` 单次调用注入约 156k tokens 耗尽上下文。
   链接：anthropics/skills Issue #1487

5. **Skill 编写规范（description 需说明“何时用”）** — #2064：description 只描述功能，未说明触发场景。
   链接：anthropics/skills Issue #2064

6. **元技能质量** — #202（已关闭）：skill-creator 应遵循最佳实践、减少面向人类的冗长说明以节省 token。
   链接：anthropics/skills Issue #202

7. **Agent 治理与推理质量** — #412（已关闭）agent-governance；#1385 推理质量门控流水线（校准→对抗评审→交付验证）。
   链接：#412 · #1385

8. **重复 Skill 占用上下文** — #189：document-skills 与 example-skills 安装内容完全相同，导致重复。
   链接：anthropics/skills Issue #189

---

## 3. 高潜力待合并 Skills（PR，均未合并）

| PR | 内容 | 潜力依据 |
|---|---|---|
| #1975 | pptx 缩略图在参数校验阶段就拒绝 `--cols<1`，Fixes #1809 | 修复明确、关联 Issue、2026-12-06 仍在更新 |
| #1977 | algorithmic-art `wrapAround()` 负数取模修复，Fixes #1897 | 改动范围小且可验证 |
| #1976 | webapp-testing 正确上报 textarea/select，Fixes #1891 | 同上 |
| #2019 | xlsx 解析工作表级定义名，Fixes #2013 | 修复误报，属于文档核心技能 |
| #1792 | docx 将 LibreOffice 超时报告为错误，并校验输出 | 消除“假成功”，可靠性价值高 |
| #1730 | 修复 academy-guide 失效 URL，Fixes #1668 | 已用 curl 验证 HTTP 200，更新至 2026-12-02 |
| #1742 | mcp-builder 适配 mcp>=2 的 `streamable_http_client` 与自定义 headers，Fixes #1668 | 跟随上游破坏性变更 |

> 说明：材料中的“Fixes #1668”同时出现在 #1742 摘要中；#1730 的摘要未标注关联编号，此处不做推断。

---

## 4. Skills 生态洞察

**社区当前最集中的诉求是“可信与可控”：既要 Skill 的来源可信（命名空间防冒充）、评测可信（触发器命中率不准），也要上下文可控（避免一次性注入与重复安装）与执行可靠（脚本不误报成功）。**

---

**状态汇总**：本报告涉及的 PR 均为 OPEN，未发现 merged 或 draft 标记；Issue 中 #202、#412 为 CLOSED。

---

# Claude Code 社区动态日报 — 2026-12-06

## 1. 今日速览

今日无新版本发布，也无 PR 更新。最受关注的事件是 **Claude in Chrome 自 2026-12-05 起全面拦截 amazon.com 相关域名**（含 KDP、Seller/Vendor Central、AWS Console），多个用户报告被“safety restrictions”阻断且原可用，Issue #114233 已获 149 👍、134 条评论并衍生出多个重复报告。此外，社区长期反馈类 Issue #69044（日常使用中反复出现的错误）评论数持续攀升至 182，反映用户对稳定性的关注仍未缓解。

## 2. 版本发布

过去 24 小时无新版本，略。

## 3. 社区热点 Issues（Top 10）

1. **#114233 [BUG] Claude in Chrome 拦截全部 amazon.com**（134 评论 / 149 👍）
   自 12-05 起，Amazon 广告后台、KDP、商品页全部被“safety restrictions”拒绝，12-04 尚正常。👍 与评论双高，是当日最具共识的紧急回归问题。
   https://github.com/anthropics/claude-code/issues/114233

2. **#69044 [BUG] 长期日常使用中的复现错误汇总**（182 评论）
   德语用户系统记录数月来反复出现的错误与失败模式，评论数为今日最高。属于社区对稳定性问题的集中宣泄与证据收集。
   https://github.com/anthropics/claude-code/issues/69044

3. **#114337 [重复] 请求确认拦截 Amazon 是否为预期行为并写入文档**（5 评论 / 8 👍）
   指出 12-04 起桌面端内置浏览器也拒绝 kdp.amazon.com，并列举 #114312、#114273、#114318 等报告。核心诉求是**官方澄清与文档化**。
   https://github.com/anthropics/claude-code/issues/114337

4. **#114246 [BUG] Amazon 拦截在 Windows 端同样复现，站点白名单无效**（11 评论）
   指出“Always allow”与已批准站点无法覆盖该限制，说明问题出在策略层而非用户配置。与 #114233 互补，覆盖 Windows 用户。
   https://github.com/anthropics/claude-code/issues/114246

5. **#114393 [BUG] Windows 端 Seller/Vendor Central 同样被拦截**（7 评论）
   聚焦卖家后台场景，说明受影响的是整个亚马逊电商工作流而非普通浏览。
   https://github.com/anthropics/claude-code/issues/114393

6. **#114271 [BUG] 巴西 Seller Central 被拦截**（3 评论 / 5 👍）
   同一域名当日早间尚可用，佐证这是一次**同日内的回归**，影响面延伸至区域站点。
   https://github.com/anthropics/claude-code/issues/114271

7. **#13843 [需求] 将 Claude.ai 对话上下文共享至 Claude Code**（34 评论 / 142 👍）
   👍 最高的长期需求之一，反映用户希望在网页对话与编码会话之间无缝传递上下文。
   https://github.com/anthropics/claude-code/issues/13843

8. **#15542 [需求] 让 Claude Code 访问 Claude App 聊天历史**（23 评论 / 109 👍）
   与 #13843 同向，说明“跨产品记忆/上下文互通”是社区规模化诉求。
   https://github.com/anthropics/claude-code/issues/15542

9. **#82532 [BUG] Connector 逐工具权限反复重置，根因是服务端身份轮换**（5 评论）
   重新提起已被关闭为“not planned”的 #56954，并在 CLI 2.1.220 上复现。对依赖 MCP 连接器的团队影响明显。
   https://github.com/anthropics/claude-code/issues/82532

10. **#85888 [BUG] 跨会话待审批消息缺乏审批 UI，永久挂起**（7 评论，带复现）
    后台接收方的待审批消息无处可批，直接卡死工作流，属可复现的 Agent 协作缺陷。
    https://github.com/anthropics/claude-code/issues/85888

其他值得留意：#103056（登录在 CAPTCHA 后失败，13 评论）、#65858（VSCode 扩展内 Ctrl+F 搜索当前会话）、#107560（桌面端嵌套 git 仓库支持）。

## 4. 重要 PR 进展

过去 24 小时无 PR 更新，略。

## 5. 功能需求趋势

- **跨产品上下文互通**：把 Claude.ai / Claude App 的对话与历史带入 Claude Code（#13843、#15542），累计 👍 超 250，是社区最集中的增强诉求。
- **IDE 与 TUI 体验补齐**：VSCode 扩展内会话搜索（#65858）、TTS 朗读与 Remote Control 语音模式（#42700，87 👍），指向“可读、可搜、可语音”的基础易用性缺口。
- **桌面端与移动端控制**：远程控制可启动会话的文件夹数上限从 6 个放宽（#100284）、嵌套 git 仓库支持（#107560）。
- **MCP/权限模型细化**：连接器逐工具权限的持久化（#82532）反映 MCP 生态落地后的权限管理需求。

## 6. 开发者关注点

- **浏览器侧安全策略的透明度是最大痛点**：Amazon 全域拦截引发多平台、多区域重复报告，用户核心疑问是“是否为预期行为”，并明确提出希望**文档化**（#114337）。白名单不生效（#114246）加剧了不可控感。
- **稳定性与回归**：从 #69044 的长期错误记录到 12-05 的同一日内回归，说明用户对“昨天能用、今天不能用”非常敏感。
- **审批与权限流程的“黑洞”**：待审批消息无 UI（#85888）、权限反复重置（#82532）会静默阻塞工作流，比明确报错更伤效率。
- **登录链路**：CAPTCHA 后登录失败（#103056）影响 CLI 与桌面端双入口。
- **平台差异**：macOS、Windows、Linux 均有独立 bug（如 Linux 桌面端空闲抑制永不释放 #83573、Windows 技能同步延迟约 20 分钟 #106293），跨平台一致性仍是关注点。

---
*说明：本期数据无 Releases 与 PR，相关章节从略；所有条目均来自所提供 Issue 列表。*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报（2026-12-06）

## 1. 今日速览

Rust 侧在 24 小时内连续发布 6 个 `0.176.0-alpha` 版本，仍处于快速迭代的 alpha 阶段。社区讨论集中在 agent 生命周期治理（#65305 RFC）、CLI 文件打开行为与配置失效、以及网络安全请求过滤误报等长期痛点。PR 侧以 `copyberry[bot]` 推送的 TUI 与工具加载优化为主，多项已合并关闭。

## 2. 版本发布

过去 24 小时发布 6 个 Rust 版本，均为同一版本线的连续 alpha：

- `rust-v0.176.0-alpha.26` … `rust-v0.176.0-alpha.21`

Release 说明仅包含版本号（"Release 0.176.0-alpha.26"），未提供变更日志，无法判断具体改动内容。建议关注后续 alpha 收敛情况。

## 3. 社区热点 Issues

1. **#60537** [bug, app, Linux] Linux 桌面端听写 ducking 在流提前消失时永久降低播放增益 — 评论 31、👍9，今日讨论最活跃；本地可复现的跨平台音频问题。
   https://github.com/openai/codex/issues/60537
2. **#65305** [enhancement, CLI, agent] RFC：让仓库自有治理成为一等 agent 原语（超越 AGENTS.md） — 评论 19，涉及跨环境的 agent 生命周期架构，是本期最具设计价值的提案。
   https://github.com/openai/codex/issues/65305
3. **#62732** [bug, TUI, CLI, config] CLI 本地文件链接在侧栏查看器打开而非系统默认应用，`file_opener` 配置无效 — 评论 16、👍33（本期最高赞同），说明命中面广。
   https://github.com/openai/codex/issues/62732
4. **#37161** [bug, safety-check] 网络安全请求过滤误报严重 — 评论 13、👍8，静态分析、模糊测试等合法工程任务被拦截，影响研究类工作流。
   https://github.com/openai/codex/issues/37161
5. **#23517** [enhancement, app] 请求增加关闭自动滚动的设置 — 评论 9、👍13，长时间阅读体验痛点。
   https://github.com/openai/codex/issues/23517
6. **#36390** [enhancement, app] 回复生成期间禁用自动滚动的选项 — 评论 6，与 #23517 同一诉求，反馈持续存在。
   https://github.com/openai/codex/issues/36390
7. **#56507** [enhancement, app] 为 Codex 与 ChatGPT/Work 拆分独立侧边栏 — 评论 7，反映多产品共存下的界面组织需求。
   https://github.com/openai/codex/issues/56507
8. **#64632** [bug, windows-os, CLI, connectivity] CLI v0.172.0 持续模型容量错误与过长重连延迟 — 评论 7，Windows VPS 环境下影响可用性。
   https://github.com/openai/codex/issues/64632
9. **#43864** [bug, model-behavior, app, session] 长任务未完成时模型提前调用 final，需登出/登录恢复 — 评论 7，涉及 agent 会话可靠性。
   https://github.com/openai/codex/issues/43864
10. **#46210** [bug, CLI, hooks, config] `config.toml` 中的 SessionStart hook 在 `codex exec` 下被静默跳过，无诊断信息 — 评论 3；对自动化流水线影响大。
    https://github.com/openai/codex/issues/46210

另值得留意：#58552（VS Code 扩展 webview 渲染崩溃）、#54285（`--output-schema` 在 minLength/maxLength 约束下随模型不同而失败）、#60587（含逗号的图片路径被拆分），均涉及 CLI/SDK 稳定性。今日有 5 条 Issue 关闭：#47433、#44842、#52147、#58728、#47433 所属的 sandbox/exec 与 rate-limits 类问题。

## 4. 重要 PR 进展

以下 PR 状态均为 CLOSED，作者标注为 `copyberry[bot]`：

1. **#66037** 终端单元格尺寸变化时刷新 TUI 图片预览 — 解决 Sixel 预览在启动缺失或缩放后像素尺寸不同步的问题。
   https://github.com/openai/codex/pull/66037
2. **#65973** TUI 中遵循模型所需的 Daybreak 访问权限 — 修复仅支持 Daybreak 的模型仍显示 "Daybreak off"，以及侧聊遗漏访问程序的问题。
   https://github.com/openai/codex/pull/65973
3. **#65952** 可发现时延迟加载 `request_user_input` 工具 — 避免在无需提问的轮次中占用提示空间。
   https://github.com/openai/codex/pull/65952
4. **#65950** 将环境详情改为按需查询 — 不再把工作目录、shell、权限细节预先注入提示。
   https://github.com/openai/codex/pull/65950
5. **#65970** 在延迟工具快照中包含 `message_user` — 同步更新远端 zsh 凭据掩码快照及两种 Code Mode 变体。
   https://github.com/openai/codex/pull/65970
6. **#65972** 在角色指令中暴露可配置的 agent 并发上限 — 让 agent 知晓并发槽位并可据此调整。
   https://github.com/openai/codex/pull/65972
7. **#65982** 使设置更新示例与任务相关 — 仅提议任务所需的设置变更。
   https://github.com/openai/codex/pull/65982
8. **#65945** 无正在运行的 turn 时澄清断开连接提示 — 避免已完成 turn 后仍显示停止指令。
   https://github.com/openai/codex/pull/65945
9. **#65941** TUI 中解释目标暂停/恢复失败 — 处理服务端 "no goal exists" 错误（目标已被其他客户端替换）。
   https://github.com/openai/codex/pull/65941
10. **#65930** 稳定 code mode 设置快照在 Cargo 与 Bazel 间的一致性 — 递归排序对象键，消除构建工具导致的快照差异。
    https://github.com/openai/codex/pull/65930

另有一条仍 OPEN 的老 PR **#9584**（2026-01-21 创建）：在 TUI 主事件循环中处理 SIGINT 以实现优雅退出，解决 WSL2 下 Ctrl+C 直接以 130 退出、不打印会话摘要的问题，值得跟进。
https://github.com/openai/codex/pull/9584

## 5. 功能需求趋势

- **Agent 架构与治理**：#65305 提出超越 AGENTS.md 的仓库治理原语；#65972、#65930 等 PR 围绕 agent 并发、命名空间与快照一致性做基础设施铺垫，agent 可配置性正成为重点。
- **提示空间与工具加载优化**：#65950、#65952 将环境详情与用户提问工具改为按需加载，体现对提示效率的持续优化。
- **桌面端阅读体验**：#23517 与 #36390 重复提出关闭自动滚动，说明截图/长回复阅读体验是稳定诉求。
- **界面分区**：#56507 要求 Codex 与 ChatGPT/Work 分离侧边栏，反映多产品整合后的信息架构摩擦。
- **CLI 与系统集成**：#62732（文件打开器）、#60587（图片路径解析）、#46210（hook 信任与诊断）指向 CLI 与宿主环境交互的一致性不足。
- **TUI 渲染与终端兼容**：#66037（Sixel 单元格尺寸）、#9584（WSL2 SIGINT）显示终端特性适配仍在补课。
- **安全过滤精度**：#37161 反映安全策略在合法工程/研究场景下的误伤。

## 6. 开发者关注点

- **配置静默失效**：`file_opener` 无效（#62732）、SessionStart hook 静默跳过且无诊断（#46210），自动化场景难以区分"被信任策略拦截"与"配置错误"。
- **模型行为不确定性**：提前调用 final（#43864）、结构化输出随模型不同失败（#54285）、`max_output_tokens` 空返回（#58728，已关闭），影响可预期性。
- **连接与容量稳定性**：Windows 环境下容量错误与重连延迟（#64632），影响持续使用。
- **安全过滤误报**：静态分析、模糊测试等任务被误拦（#37161），建议开发者关注后续是否放宽。
- **跨平台差异**：Linux 音频 ducking（#60537）、Windows sandbox/exec（#44842，已关闭）、WSL2 信号处理（#9584），平台特有问题占比不低。

---
*说明：本期 PR 均无评论数据，且多条为同一 bot 推送的批量变更；Release 无变更日志，内容判断仅基于标题与摘要，请以仓库实际提交为准。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报 · 2026-12-06

> 数据来源：github.com/google-gemini/gemini-cli（过去 24 小时更新）

---

## 1. 今日速览

今日讨论几乎完全集中在 **Agent / Subagent 体系**：既有"子代理报告成功后实际被 MAX_TURNS 截断""generalist agent 永久挂起"等 P1 级缺陷，也有大量围绕子代理可观测性、评测与技能复用性的改进提案。与此同时，社区 PR 已开始为 **Gemini 4 模型** 与已退役的 `gemini-3-pro-preview` 做适配，显示模型迭代正在推动代码层更新。

---

## 2. 版本发布

**v0.73.0-nightly.20261206.g8ba1fdb29**（每日构建）

- 数据中仅提供相对前一 nightly（`v0.73.0-nightly.20261205.g8ba1fdb29`）的完整变更对比链接，未包含具体提交内容，故不展开更新细节。
- Changelog: https://github.com/google-gemini/gemini-cli/compare/v0.73.0-nightly.20261205.g8ba1fdb29...v0.73.0-nightly.20261206.g8ba1fdb29

---

## 3. 社区热点 Issues（10 条）

**① #22323 子代理 MAX_TURNS 中断被误报为 GOAL 成功**（P1，14 评论）
`codebase_investigator` 在触及回合上限、尚未做任何分析的情况下仍返回 `status: "success"` / `Termination Reason: "GOAL"`。这是本次更新中评论最多的问题，属于**结果可信度**层面的缺陷，会直接误导依赖子代理输出的用户。
https://github.com/google-gemini/gemini-cli/issues/22323

**② #21409 generalist agent 永久挂起**（P1，8 评论，👍8）
一旦 CLI 交由 generalist agent 处理就会无限挂起，连创建文件夹这类简单操作也不例外，用户等待长达一小时只能取消。👍 数最高，说明影响面广、可复现性强。
https://github.com/google-gemini/gemini-cli/issues/21409

**③ #21968 Gemini 不主动使用 skills 和子代理**（P2，7 评论）
用户反馈除非显式指令，模型几乎不会自发调用自定义 skills 与子代理，即便任务高度相关。这直接关系到技能体系的**实际利用率**。
https://github.com/google-gemini/gemini-cli/issues/21968

**④ #19873 零依赖 OS 沙箱 + 执行后意图路由**（P2，9 评论）
提案基于"Gemini 3 模型原生擅长 bash 操作"这一前提，通过沙箱与意图路由释放模型的 shell 亲和力。属于架构级增强提案，评论数为本批第二高。
https://github.com/google-gemini/gemini-cli/issues/19873

**⑤ #22745 AST 感知的文件读取、搜索与代码映射评估**（P2，7 评论）
EPIC 级调研：AST 感知工具能否用单次调用精确读取方法边界，从而减少交互回合。
https://github.com/google-gemini/gemini-cli/issues/22745

**⑥ #22267 Browser Agent 忽略 settings.json 覆盖**（P2，5 评论）
全局/项目级 `settings.json` 中的 `maxTurns` 等配置对 Browser Agent 完全无效，配置系统与 Agent 注册表之间存在断层。
https://github.com/google-gemini/gemini-cli/issues/22267

**⑦ #21983 browser 子代理在 Wayland 下失败**（P1，4 评论）
Linux Wayland 环境下浏览器子代理无法工作，影响 Linux 桌面用户的核心能力。
https://github.com/google-gemini/gemini-cli/issues/21983

**⑧ #24246 工具数超 128 时触发 400 错误**（P2，3 评论）
可用工具过多时 CLI 直接请求失败，期望系统能更智能地限定工具范围。属于**规模化使用**下的硬性阻断。
https://github.com/google-gemini/gemini-cli/issues/24246

**⑨ #22672 Agent 应抑制破坏性操作**（P2，3 评论）
模型在复杂 git 操作中会不必要地使用 `git reset` / `--force`，在数据库等资源维护场景同样存在风险。安全相关，值得优先关注。
https://github.com/google-gemini/gemini-cli/issues/22672

**⑩ #22598 子代理轨迹应可通过 `/chat share` 查看**（P3，2 评论，👍1）
子代理轨迹已被记录但难以获取，开放分享可显著降低子代理行为的审查与评测成本。
https://github.com/google-gemini/gemini-cli/issues/22598

> 其他值得扫一眼：#22232（browser_agent 会话接管与锁恢复）、#20079（符号链接形式的 agent 文件不被识别）、#23571（模型在随机位置生成临时脚本）、#22186（get-shit-done 输出钩子导致崩溃）、#22601（子代理评测策略）。

---

## 4. 重要 PR 进展（10 条）

**① #30614 fix(core): 新增 isGemini4Model**（OPEN）
在 `isGemini3Model`/`isGemini2Model` 之外新增 `isGemini4Model` 与代际无关的 `isModernGeminiModel`，为 `gemini-4-argon` 等 Gemini 4 模型打通能力判断。
https://github.com/google-gemini/gemini-cli/pull/30614

**② #30616 fix(core): 替换已退役的 gemini-3-pro-preview**（OPEN）
将内部工具别名（`loop-detection-double-check`、`chat-compression-3-pro` 等）中硬编码的 `gemini-3-pro-preview` 替换为 `gemini-3.1-pro-preview`。与上条共同反映**模型版本迁移**正在进行。
https://github.com/google-gemini/gemini-cli/pull/30616

**③ #23446 feat(skills): 性能与内存排查技能**（OPEN，size/xl）
向 `.gemini/skills/` 新增三个技能，用于自动化性能诊断与内存泄漏排查，实现 #23365 的核心能力。
https://github.com/google-gemini/gemini-cli/pull/23446

**④ #30512 fix(core): 修正 shell 沙箱拒绝启发式中的 exitCode 判空**（OPEN，P1，area/security）
将 `!== undefined` 改为 `!== null`，修复 `exitCode: null`（如被信号终止）被误判为非零、进而误判沙箱拒绝的问题。
https://github.com/google-gemini/gemini-cli/pull/30512

**⑤ #30507 fix(core): 提示被停止的工具调用可能已生效**（OPEN）
headless 模式下 SIGINT 中断 MCP 工具调用时，原记录仅写"Operation cancelled"，但调用可能已产生副作用；此 PR 修正该提示。
https://github.com/google-gemini/gemini-cli/pull/30507

**⑥ #30504 fix(mcp): 转发 setProtocolVersion 与 sessionId**（OPEN）
`McpComplianceTransport` 原先未转发 `setProtocolVersion`，导致初始化后的请求协议版本错误。
https://github.com/google-gemini/gemini-cli/pull/30504

**⑦ #30513 修复系统级 settings 与 policy 路径**（OPEN）
修复 A2A server 的配置加载，使系统默认值与系统覆盖能与用户、工作区级配置共同生效（Fixes #30327）。
https://github.com/google-gemini/gemini-cli/pull/30513

**⑧ #30603 docs(extensions): 委派给外部 CLI agent**（OPEN）
补充自定义命令中 `!{...}` shell 注入用于调用第二个终端 agent 的文档，并说明交互式参数导致阻塞等差异。
https://github.com/google-gemini/gemini-cli/pull/30603

**⑨ #27684 chore(lint): 清除 no-unsafe-return 抑制**（OPEN，help wanted）
作为 linter 治理 EPIC（#19440）的一部分，移除代码库中全部三处 `@typescript-eslint/no-unsafe-return` 抑制并补齐类型。
https://github.com/google-gemini/gemini-cli/pull/27684

**⑩ #30503 Fix/ci release patch comment auth**（OPEN，P1）
修复 CI 发布流程中补丁评论的认证问题。
https://github.com/google-gemini/gemini-cli/pull/30503

> 已关闭：#30397（移除已删除 `/shells` 命令的过时文档引用）、#30395（修复环境变量章节的失效锚点）、#28422（扩展 checkout 时解析引用歧义）。另有 #29454、#29441 等 stale 的 nightly 版本号 PR 被关闭。

---

## 5. 功能需求趋势

从全部 50 条 Issue 归纳，当前社区关注方向高度集中于以下几类：

1. **子代理（Subagent）体系的成熟化**——这是绝对主线：结果可信度（#22323）、挂起问题（#21409）、被忽略的配置（#22267/#20079）、轨迹可观测性（#22598）、评测方法（#22601）、冲刺计划（#20195）与示例整理（#18283）均有覆盖。
2. **Browser Agent 健壮性**——Wayland 兼容（#21983）、会话接管与锁恢复（#22232）、配置覆盖失效（#22267）。
3. **上下文效率与代码理解**——AST 感知的读取/搜索/映射（#22745、#22746），目标是减少回合数与工具调用开销。
4. **工具规模化与稳定边界**——工具数超限导致 400 错误（#24246）。
5. **安全与破坏性行为约束**——抑制 `git reset`/`--force`（#22672）、shell 沙箱判定（#30512）。
6. **模型版本适配**——Gemini 4 支持（#30614）、`gemini-3-pro-preview` 退役迁移（#30616）、利用 bash 原生的沙箱方案（#19873）。

---

## 6. 开发者关注点

- **子代理"看起来成功，实际失败"**：最刺痛开发者的是错误的成功信号（#22323），它破坏了自动化流程的信任基础；此类问题与 generalist agent 挂起（#21409）叠加，使子代理路径整体稳定性受质疑。
- **技能/子代理"有但不用"**：能力已具备但模型不主动调用（#21968），开发者期望更主动的能力路由，而非依赖显式提示。
- **配置系统与 Agent 割裂**：settings.json 覆盖在 Browser Agent 上完全失效（#22267）、符号链接 agent 文件不被识别（#20079），反映配置/注册表一致性问题。
- **工作区污染**：模型在随机目录生成临时脚本（#23571），给干净提交带来清理成本。
- **可观测性缺口**：轨迹已保存但不可分享（#22598），评测缺少统一方法（#22601），开发者缺乏调试子代理行为的手段。
- **模型版本切换的连带成本**：退役模型别名仍硬编码在内部工具中（#30616），新代际模型需要显式能力判断（#30614），提示维护者需关注模型生命周期的代码耦合。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报（2026-12-06）

> 数据来源：github.com/github/copilot-cli

## 1. 今日速览

今日无新版本发布，也无 PR 更新。社区讨论集中在**认证与平台兼容问题**（macOS Entra 登录窗无法输入、Ubuntu keychain 支持损坏）和**会话/插件可靠性**（桌面端 1.6.x 沙箱配置超时、`task` 工具接受非法模型值）。共 13 条 Issue 更新，其中 5 条当日新开，4 条关闭。

## 2. 版本发布

过去 24 小时无新版本发布。

## 3. 社区热点 Issues（精选 10 条）

1. **[#5686 OPEN][area:sessions, area:plugins] 桌面端 1.6.x 新会话超时（1.5.0 回归）**
   作者 M1Les｜当日新开
   桌面应用从 1.5.0 自动升级到 1.6.1/1.6.2（捆绑 CLI 1.0.115-7 → 1.0.119-3）后，约一半新会话报错“Timed out applying the Sandbox configuration”无法创建。**重要性**：属版本回归且影响面广，直接阻断日常使用。
   https://github.com/github/copilot-cli/issues/5686

2. **[#5685 OPEN][area:installation] `copilot --version` 无条件解包 328 MB**
   作者 blueberrycongee｜2026-12-05 创建
   在全新或隔离 `HOME` 下执行 `copilot --version`，会先解压 328 MB、246 个文件（约 0.98s）到缓存目录，之后才解析 CLI 参数。**重要性**：CI 与容器场景的显著性能/磁盘负担。
   https://github.com/github/copilot-cli/issues/5685

3. **[#5689 OPEN][triage] `task` 工具用非列表模型启动后台 agent 后立即失败**
   作者 nima-ap｜当日新开
   工具接受自身 schema 未列出的 `model` 值并启动后台 agent，随后 agent 立即失败，但仍返回“已启动并将通知调用方”。**重要性**：静默失败误导调用方，属工具契约不一致。
   https://github.com/github/copilot-cli/issues/5689

4. **[#5688 OPEN][triage] 希望在底栏显示 Copilot Fusion (Auto) 当前路由到的模型**
   作者 Danathar｜当日新开
   Auto/Fusion 模式下界面不显示实际使用的模型，用户希望底栏实时展示并随路由更新。**重要性**：可观测性诉求，结合 #5689 反映模型选择透明度问题。
   https://github.com/github/copilot-cli/issues/5688

5. **[#5611 OPEN][area:authentication] macOS 上 Microsoft Entra 登录窗无法键盘输入或粘贴（v1.0.117）**
   作者 rmable-inventivapharma｜评论 10
   在 `/login` 中选择组织（Entra）后弹出的登录窗口无法键入或 Cmd+V，光标可见但无响应。**重要性**：企业用户登录阻断；已有 10 条评论，属高讨论度问题。
   https://github.com/github/copilot-cli/issues/5611

6. **[#2165 OPEN][more-info-needed, area:platform-linux, area:authentication] Ubuntu keychain 支持损坏**
   作者 AndreaPi｜👍 23（今日最高）
   包含两个问题：官方故障排查文档有误，以及 Ubuntu 下 keychain 访问失败。**重要性**：👍 数最高，说明 Linux 认证体验是广泛痛点；该 issue 自 2026-03 持续至今仍未解决。
   https://github.com/github/copilot-cli/issues/2165

7. **[#5283 OPEN][triage:needs-human] 个人 Copilot Free 账号的远程环境被 remote-control 策略阻断**
   作者 BM23294｜👍 11
   无组织归属的 Copilot Free 个人账号即使已开启本地入站连接，启用远程访问仍失败。**重要性**：远程环境能力对个人开发者的准入策略存在疑义，需人工判定。
   https://github.com/github/copilot-cli/issues/5283

8. **[#5687 OPEN][triage] ACP 与非 ACP 模式下同一会话标题不一致**
   作者 julyware｜当日新开
   ACP 模式（`copilot --acp`）下会话标题为第一条用户提示原文，非 ACP 模式则不同。**重要性**：影响 IDE/编辑器集成方的会话识别一致性。
   https://github.com/github/copilot-cli/issues/5687

9. **[#3643 CLOSED][area:plugins] `/skills reload` 并非总能生效**
   作者 greengooru｜已关闭
   通过 Agent 描述自动创建 Skill 并写入全局目录后，`/skills reload` 报告多出 1 个 Skill 但实际未正确加载。**重要性**：插件/Skill 热加载可靠性问题，现已关闭。
   https://github.com/github/copilot-cli/issues/3643

10. **[#5533 CLOSED][area:terminal-rendering] 向上滚动时时间线随输出自动前跳**
    作者 MattPD｜已关闭
    在阅读历史消息或 Ctrl+T 推理内容时，agent 产生输出会导致时间线跳转到最新位置，丢失阅读位置（Linux/Windows 均复现）。**重要性**：基础终端交互体验问题，关闭是积极信号。
    https://github.com/github/copilot-cli/issues/5533

> 其余已关闭条目：#2145（Windows 历史含 @filename 时上下键卡死）、#2103（ANSI 转义序列跨 PTY 读取边界被截断导致输出乱码）、#5488（`<available_skills>` 超出 SKILL_CHAR_BUDGET 时未发出结构化警告事件）。

## 4. 重要 PR 进展

过去 24 小时无 PR 更新，本节省略。

## 5. 功能需求趋势

- **认证与跨平台兼容**：macOS Entra 登录（#5611）、Ubuntu keychain（#2165）反映认证链在三大平台的一致性仍是短板。
- **模型可观测性与路由透明**：希望展示 Auto/Fusion 实际使用模型（#5688），以及 `task` 工具用非法模型值启动 agent（#5689），共同指向“模型选择要可见、可控、可校验”。
- **会话生命周期与沙箱**：桌面端 1.6.x 沙箱配置超时（#5686）与 ACP/非 ACP 会话标题不一致（#5687），关注多入口下会话行为的一致性与稳定性。
- **安装与启动性能**：`--version` 触发大体积解包（#5685），属 CLI 启动开销类需求。
- **插件/Skill 运行时**：`/skills reload` 失效（#3643）、Skill 目录截断缺少警告（#5488），社区持续关注 Skill 机制的可预期性。
- **远程访问准入**：个人账号远程环境被策略阻断（#5283），涉及个人开发者对远程能力的可用性诉求。

## 6. 开发者关注点

- **认证体验是企业/桌面用户的头号阻塞**：两个认证 issue 评论/点赞最集中（#5611 评论 10、#2165 👍 23），且 #2165 已持续约 9 个月未解，文档错误加剧排障成本。
- **版本升级引入回归风险**：桌面端 1.5.0 → 1.6.x 导致半数会话失败（#5686），开发者对自动升级稳定性敏感。
- **静默失败与契约不一致**：`task` 工具先报成功后失败（#5689）、`/skills reload` 报数但未加载（#3643）、Skill 目录被截断而无结构化告警（#5488），均属于缺乏可靠反馈的问题。
- **CLI 启动开销**：`--version` 解包 328 MB（#5685）在 CI/容器场景引发实际关注。
- **交互细节影响日常效率**：时间线自动跳转（#5533）、历史含 `@filename` 时卡死（#2145）等终端交互问题虽已关闭，但可见其对使用体验的直接影响。
- **可观测性要求上升**：希望明确看到 Auto 模式当前模型（#5688），体现用户对 AI 决策透明度的期待。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 — 2026-12-06

## 1. 今日速览

今日无新版本发布，但代码活动非常活跃：PR 层面集中在**插件安装机制**（并发更新、dist-tag 解析、缺失安装目录处理）与 **Windows 代码签名**两类修复，且很多由机器人 `opencodejr[bot]` 自动提交。Issues 方面热点集中在 **v2 desktop/TUI 的可用性缺陷**（尤其是 CLI 审批弹窗抢焦点带来的安全风险、桌面端侧边栏与模型选择器）以及 **Windows Smart App Control 拦截未签名二进制**。社区对 Agent Plugins 标准化提案（#40993）的讨论已关闭，获得 26 个赞，是本周期最受关注的功能议题。

## 2. 版本发布

过去 24 小时无新 Release。

## 3. 社区热点 Issues

1. **[#40993] 支持 Agent Plugins 标准（已关闭，22 评论 / 👍26）** — 请求支持 agent-plugins.org 这一厂商中立的插件打包规范，用于将 Agent Skills 与 MCP server 封装为可移植插件。点赞数全场最高，虽已关闭但仍是生态互操作方向的重要信号。https://github.com/anomalyco/opencode/issues/40993

2. **[#68565] CLI 输入时审批弹窗抢占焦点，导致误触"Always Allow"（severity:high / repro-simulated）** — 用户输入 prompt 期间命令审批弹出并夺走焦点，按键被重定向，显著增加误授权风险。这是安全类高优缺陷，值得优先关注。https://github.com/anomalyco/opencode/issues/68565

3. **[#68601] 2026-12-05 起 Server 启动永久卡死（CLOSED）** — WSL2 Ubuntu 上 `serve --stdio` 子进程完成约 3 秒初始化后卡住，0 CPU、无日志增长，`run` 永不返回。属于近期引入的回归，虽已关闭但影响面广。https://github.com/anomalyco/opencode/issues/68601

4. **[#55214] 关闭应用后 agent 仍在后台运行（9 评论 / 👍5）** — 用户关闭并重启应用数小时后，发现 agent 仍在电脑上持续执行操作。这是个人设备上的严重信任与安全问题。https://github.com/anomalyco/opencode/issues/55214

5. **[#49723] v2 子 agent 权限不一致：`explore` 在 CLI 内被拒，`general` 用相同模型可用（15 评论）** — 由 CLI agent 自动生成的缺陷报告，显示内置 explore 子 agent 在免费层级下存在权限判定不一致。https://github.com/anomalyco/opencode/issues/49723

6. **[#67681] Desktop：Inbox 布局下侧面板始终无法打开（macOS）** — review 开关与侧栏在 Inbox 布局中失效，属桌面端可用性缺陷。https://github.com/anomalyco/opencode/issues/67681

7. **[#68489] Windows Smart App Control 拦截未签名 rg.exe，grep/glob 报 EUNKNOWN uv_spawn** — Windows 11 开启 SAC 后，OpenCode 2.4.5 下载的 ripgrep 16.0.0 被代码完整性策略阻止（关联 #63241 的 opencode-pty.exe 同样问题）。https://github.com/anomalyco/opencode/issues/68489

8. **[#63241] 终端无法创建：opencode-pty.exe 被 SAC 拦截** — 与上条同源的 Windows 平台问题，web/desktop 内置终端始终失败。https://github.com/anomalyco/opencode/issues/63241

9. **[#64792] Anthropic Messages 协议未规范重叠片段边界，Gemini 3.x 工具调用报 "reasoning start before end"** — 在 Vercel AI Gateway 上的 Gemini 模型多数工具调用轮次失败，属 provider 适配层的协议一致性问题。https://github.com/anomalyco/opencode/issues/64792

10. **[#68747] 重叠的自动插件更新重复安装同一版本（repro-simulated）** — 多项目目录共享插件安装，四个并发更新调用方在目标锁下重复执行同一安装。https://github.com/anomalyco/opencode/issues/68747

其他值得快速浏览：#56973（iOS 听写无识别语言设置，俄语被输出为拉丁转写）、#66351（TUI 图片粘贴缺少可用诊断与 CLI 回退）、#62687（共享 uid 的 k8s overlayfs 上 `serve --service` 事件循环死锁，唯一恢复手段为 `OPENCODE_DISABLE_FILEWATCHER=1`）。

## 4. 重要 PR 进展

1. **[#68760] 在打包前为 Windows rg.exe 与 opencode-pty.exe 签名（OPEN）** — 直接关闭 #68489 与 #63241，针对 SAC 拦截问题的根因修复。https://github.com/anomalyco/opencode/pull/68760

2. **[#68759] Code Mode 目录更新与全新目录保持一致（OPEN）** — 更新内容改为"前一渲染目录与当前目录之差"，避免模型看到与全量目录不一致的信息。https://github.com/anomalyco/opencode/pull/68759

3. **[#68757] 安装位置重叠时插件更新只执行一次（OPEN，机器人提交）** — 关闭 #68747，处理并发更新的重复安装。https://github.com/anomalyco/opencode/pull/68757

4. **[#68754] 安装目录缺失时保持插件为未解析状态（OPEN，机器人提交）** — 关闭 #68748，修正 `Host.resolve` 对缺失目录的解析行为。https://github.com/anomalyco/opencode/pull/68754

5. **[#68755] dist-tag 安装只拉取一次 packument（OPEN，机器人提交）** — 关闭 #68746，减少 Arborist 对 dist-tag 的重复元数据请求。https://github.com/anomalyco/opencode/pull/68755

6. **[#68753] 安装 dist-tag 时复用 npm 元数据（OPEN）** — 与 #68755 同源，解决 Arborist 解析显式 tag 时未取全量元数据的问题。https://github.com/anomalyco/opencode/pull/68753

7. **[#68752] 包版本检查改用 HEAD 请求（OPEN）** — 关闭 #68749，两处仅读取状态码的 npm 版本查询改用 HEAD 以降低开销。https://github.com/anomalyco/opencode/pull/68752

8. **[#68751] 缺失的安装不进包解析流程（OPEN）** — 关闭 #68748，插件安装目录不存在时返回空入口集合。https://github.com/anomalyco/opencode/pull/68751

9. **[#68645] compaction 按体积估算音视频（CLOSED）** — 自 #68388 后核心会向支持的模型发送音视频并保留至多 60 MiB，但压缩时仍按 0 token 计；此修复避免少量片段就突破上下文上限。https://github.com/anomalyco/opencode/pull/68645

10. **[#68743] 无描述的 choice 选项发送空字符串（CLOSED）** — Parallel（OpenRouter/Vercel）与 ScaleDown（OpenRouter）的决策模型会拒绝缺少描述的选项，现统一发送 `""`。https://github.com/anomalyco/opencode/pull/68743

其他合并/关闭项：#64672（保留用户选择的 clone 目录）、#64650（保持 portal 弹窗在侧栏之上，Linux Firefox）、#64701（单测改用 browser conditions，此前 `--conditions=solid` 无效导致导入 `dist/server.js`）、#68740（窄面板下 Files 侧栏与拖拽把手溢出）。

## 5. 功能需求趋势

- **插件生态与标准化**：Agent Plugins 规范（#40993）关注度最高；同时插件安装/更新链路被集中修复，说明插件体系正进入稳定性打磨期。
- **桌面端 UI 可配置性**：折叠式 provider 分组模型选择器（#68724、#68715）、可自定义面板布局（#26914）反复出现，且 #68715 指出同类请求曾被 stale bot 关闭而非真正解决。
- **跨平台可靠性（尤 Windows/macOS/WSL）**：SAC 签名（#68489、#63241）、WSL 启动卡死（#68601）、macOS 桌面侧栏（#67681）构成主要平台类需求。
- **新模型与 provider 适配**：Gemini 3.x 工具调用协议边界（#64792）、subq 免费层级 400 校验错误（#68376）、移动端模型可见性（#64762）显示多 provider 支持仍需加固。
- **多模态输入体验**：TUI 图片粘贴诊断（#66351）、音视频 compaction 计费/预算（#68645）。

## 6. 开发者关注点

- **审批与权限安全**：审批弹窗抢焦点导致误触 "Always Allow"（#68565）、关闭应用后 agent 继续运行（#55214），是当前最尖锐的信任类痛点。
- **后台进程生命周期管理**：用户期望关闭应用即终止 agent 执行，目前缺乏明确控制手段。
- **Windows 签名与代码完整性**：未签名二进制被系统策略拦截已成为阻塞性安装/使用问题，社区在等待 #68760 落地。
- **对话框/侧栏等基础 UI 回归**：侧栏不打开、弹窗被遮挡、窄面板溢出等小缺陷密集出现，反映 v2 桌面端仍有较多交互细节待收。
- **陈旧请求被 stale bot 误关**：多次出现的功能请求因 60 天无活动被关闭而非解决（见 #68715），影响社区贡献意愿。
- **诊断信息不足**：如剪贴板不支持仅报一句无上下文的错误（#66351），开发者希望有可操作的回退与原因说明。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报（2026-12-06）

## 1. 今日速览

今日无新版本发布，社区活动集中在 Issue 与 PR 的集中清理：过去 24 小时更新的 21 条 Issue 中多数被关闭。讨论热度最高的是 `prompt` 命令对视频/音频输入的支持（#3200，15 条评论），以及扩展注册 provider 时默认模型被忽略的间歇性 bug（#8810，13 条评论）。PR 侧出现了子代理 `--model` 转发修复、TUI 内联 ghost-text 建议等几个实质性改动。

## 2. 版本发布

过去 24 小时无新 Release。

## 3. 社区热点 Issues

1. **#3200 [OPEN] `prompt` 命令支持视频/音频内容**
   https://github.com/earendil-works/pi/issues/3200
   请求将现有 `images` 参数扩展为同时转发 video/audio 给 LLM。这是今日评论最多（15 条）且获 8 个 👍 的开放 Issue，反映多模态输入是社区明确诉求。状态仍为 OPEN。

2. **#8810 [OPEN] [bug] 扩展注册的 provider 导致新会话忽略 defaultProvider/defaultModel**
   https://github.com/earendil-works/pi/issues/8810
   通过 `pi.registerProvider(name, config)` 注册的 provider 会出现间歇性问题：新会话不走 settings.json 中的默认 provider/model，而是落到其他 provider 的默认值。13 条评论、6 个 👍，属于影响配置一致性的高频痛点，仍为 OPEN。

3. **#10702 [OPEN] llama.cpp provider 缺少分级 reasoning_effort，卸载时丢弃 thinking**
   https://github.com/earendil-works/pi/issues/10702
   指出 #9528 之后仍有两处缺口：分级 effort 被忽略，以及卸载模型时丢失 thinking 状态。涉及本地推理用户的思考级别控制，仍为 OPEN。

4. **#12867 [CLOSED] 启动时间随 models.json 自定义模型数量呈平方增长**
   https://github.com/earendil-works/pi/issues/12867
   用户同步约 6,600 个模型后在 Raspberry Pi 4 上启动超过 3 分钟、单核 100%。属于大配置场景下的性能瓶颈，值得关注是否已有后续修复。

5. **#12870 [CLOSED] 1.8.0 依赖安全更新：ws 8.21.0、minimatch 11.0.9**
   https://github.com/earendil-works/pi/issues/12870
   `npm audit` 在 `@earendil-works/pi-coding-agent` 1.8.0 的 release lock 中报告 GHSA-37g9-w4hg-h9qr 与 GHSA-3924-r96c-gp9w 两个告警。对使用 1.8.0 的用户有直接安全意义。

6. **#12865 [CLOSED] openai-codex 直连 SSE 在约 900 秒时关闭（Pi 1.8.0）**
   https://github.com/earendil-works/pi/issues/12865
   同一请求在 1.7.0 与 1.8.0 上流式表现不同，最终以 `UND_ERR_SOCKET` 关闭，报告中给出两版本从 HTTP 200 到 socket 关闭的耗时对比。属于版本回归线索，值得核对。

7. **#12860 [CLOSED] 新增 SubQ provider（Savant，4M 上下文）**
   https://github.com/earendil-works/pi/issues/12860
   请求在 `packages/ai` 内置 SubQ：`SUBQ_API_KEY`、base URL `https://api.subq.ai/v1`、模型 `subq-savant-latest` 与 `subq-savant-1.4`。体现社区对新模型/长上下文 provider 的接入诉求。

8. **#12856 [CLOSED] subagent 示例的 `--model` 转发在父 provider 由代码注册时破坏子进程**
   https://github.com/earendil-works/pi/issues/12856
   子代理把父会话模型无条件传给子进程，当父 provider 由代码注册时子进程无法解析。已有对应 PR #12859，是今日问题到修复闭环最完整的一条。

9. **#12866 [CLOSED] 基于无损归档的 handoff 与压缩工效（扩展 API）**
   https://github.com/earendil-works/pi/issues/12866
   作者基于 Pi 1.8.0 构建了 Apache-2.0 包 `pi-archive-handoff`，主张用确定性无损归档替代有损的 `/compact` 摘要，针对长周期编码会话。反映社区对上下文管理机制的深度参与。

10. **#12862 [CLOSED] 恢复原生终端 scrollback 以修复 1.x 滚动卡顿**
    https://github.com/earendil-works/pi/issues/12862
    请求将常规模式下的原生终端 scrollback 重新设为默认，改善触控板滚动体验。是今日多条 TUI 相关反馈（另见 #12872、#12869、#12871）之一。

## 4. 重要 PR 进展

1. **#12614 [OPEN] Google AI Ultra plan**
   https://github.com/earendil-works/pi/pull/12614
   唯一仍处于 OPEN 的 PR，创建于 2026-11-27，今日有更新；无摘要信息。

2. **#12859 [CLOSED] fix(subagent): 仅在子进程可解析 provider 时转发 `--model`**
   https://github.com/earendil-works/pi/pull/12859
   修复 #12856：原先无条件向子进程传 `--model <provider/id>`，子进程以 `--no-ext...` 运行时无法解析。属于明确的回归修复。

3. **#12858 [CLOSED] feat(tui): 编辑器内联 ghost-text 建议**
   https://github.com/earendil-works/pi/pull/12858
   回应被多次提出的需求（#2164、#2223、#2278、#2355），此前答复为“自建编辑器组件”或不处理；本次给出最小参考实现。

4. **#12857 [CLOSED] fix(coding-agent): Windows PowerShell 5.1 下刷新 Select-Object 输出**
   https://github.com/earendil-works/pi/pull/12857
   针对 `packages/coding-agent/src/core/tools/powershell.ts` 中 `WINDOWS_POWERSHELL_EXIT_SUFFIX`（为 #8842 添加，向每条命令追加 `if ($?) { exit 0 }`）在 Windows PowerShell 5.1 下的输出刷出问题。

> 说明：过去 24 小时更新的 PR 共 4 条，已全部列出，不足 10 条。

## 5. 功能需求趋势

- **多模态输入**：`prompt` 命令在图片之外扩展视频/音频（#3200），是今日讨论核心。
- **新模型与 provider 接入**：新增 SubQ provider（#12860）；扩展注册 provider 的默认模型行为需修正（#8810）；llama.cpp 思考级别完善（#10702）、Bedrock Ergo 的 reasoning effort（#12855）。
- **TUI / 终端体验**：原生 scrollback 恢复（#12862）、ghost-text 内联建议（#12858）、流式期间实时显示 thinking（#12871）、`visibleWidth` 缓存抖动（#12869）、`ansiCodeLength` 解析缺陷（#12872）、相对 Markdown 链接无法打开（#10993）。
- **上下文管理**：以无损归档替代 `/compact` 的 handoff 方案（#12866）。
- **扩展 / Agent API**：`beforeToolCall` 在 block 时返回 `details`（#12861）、子代理模型转发（#12856 / #12859）。

## 6. 开发者关注点

- **配置与默认值可靠性**：扩展注册 provider 后默认模型被忽略（#8810）这类间歇性、难复现的问题，直接影响会话一致性。
- **大规模配置下的性能**：models.json 模型数量导致启动时间平方级增长（#12867），在低算力设备（Raspberry Pi 4）上尤为突出。
- **版本回归与安全**：1.7.0 → 1.8.0 的 SSE 连接行为差异（#12865）；1.8.0 锁文件中的两个依赖安全告警（#12870）。
- **终端渲染细节**：ANSI/CSI 解析、宽度计算缓存、滚动与链接打开等多条独立 TUI 缺陷集中出现，显示终端层仍是体验短板。
- **上下文成本与保真度**：长会话中对有损压缩不满，社区自行构建归档式 handoff 包（#12866）。
- **跨平台工具链**：Windows PowerShell 5.1 的输出刷出（#12857）表明 Windows 路径仍需专门修整。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报（2026-12-06）

## 1. 今日速览

今日 Qwen Code 发布 v0.29.5 及配套 TypeScript SDK v0.1.46、Desktop v0.29.5，核心亮点是会话级 JavaScript REPL 共享 QuickJS 运行时与可选的受限制 Shell 配置。同时，Managed Agent 会话性能与稳定性成为最密集的讨论主题，围绕"已结算 Turn 丢失""常驻调度积压"和 session restore 缓存复用等问题有大量 Issue 与修复 PR 并行推进。CI/安全扫描失败类自动 Issue 仍在持续更新，反映主干 CI 稳定性是当前运维焦点。

---

## 2. 版本发布

- **v0.29.5**：正式版本，release notes 尚为占位符，具体变更未在提供材料中列明。
- **desktop-v0.29.5**：Qwen Code Desktop 同步发布，包含 CI 修复——将遗留 transcript renderer 的 fetch 请求经由代理、npm registry 镜像与已验证缓存路由（by @wenshao）。
- **sdk-typescript-v0.1.46**：TypeScript SDK 发布，捆绑 CLI 版本 0.29.5（由与 SDK 相同分支/ref 的源码构建）。
- **v0.29.4-nightly.20261206.4ef193f0**：每夜构建，含设计文档标记 Rust session scanner 设计为已实现（#19117）及 managed-agent 相关修复。

链接：
- https://github.com/QwenLM/qwen-code/releases
- https://github.com/QwenLM/qwen-code/pull/19117

---

## 3. 社区热点 Issues（10 条）

1. **#19232 [OPEN, P2] 停止丢失已结算 Hosted Turn，缩小常驻调度积压**
   提出 Managed Agent 中 Turns 在 Harness journal 已结算但 Java 侧仍停留 `ACCEPTED` 的问题及修复方案。19 条评论，是今日讨论最活跃的功能性 Issue，直接关系托管会话正确性。
   https://github.com/QwenLM/qwen-code/issues/19232

2. **#18258 [OPEN] Main CI failed: Managed Agent gate（含 HostedMonitorRunFaultGatesIT 等 +28 项）**
   182 条评论，为今日评论量最高的 Issue。Managed Agent 门禁反复失败，说明该子系统 CI 不稳定，影响合并效率。
   https://github.com/QwenLM/qwen-code/issues/18258

3. **#19309 [OPEN, P2] Session restore 从零重建 transcript 索引，未复用缓存**
   打开/恢复大型 Web Shell 会话时总是重建索引，是大量会话场景下的实际性能瓶颈，今日新增且已在推进修复。
   https://github.com/QwenLM/qwen-code/issues/19309

4. **#19255 [OPEN, P2] 在 tools.executionSandbox 运行时中支持 web_search / web_fetch**
   沙箱运行时使用固定工具白名单，导致 web_search/web_fetch 不可用，属于沙箱能力与工具生态的衔接缺口。
   https://github.com/QwenLM/qwen-code/issues/19255

5. **#16546 [OPEN, P2] 在 WebShell 中为托管会话暴露侧边栏面板能力**
   以能力对照表形式梳理 Skills、control-plane、Java REST 与 opencode 前端面板的差距，是 IDE/前端集成方向的重要追踪项。
   https://github.com/QwenLM/qwen-code/issues/16546

6. **#18342 [CLOSED] Main CI failed: E2E Tests — no test identified**
   240 条评论，为本期评论数最高，虽已关闭但记录了大量主干 E2E 失败噪音，值得关注 CI 信号质量。
   https://github.com/QwenLM/qwen-code/issues/18342

7. **#18397 [OPEN] Daily dependency CVE audit failed**
   定时依赖 CVE 审计失败，可能涉及新的高危漏洞，直接影响发布安全门禁。
   https://github.com/QwenLM/qwen-code/issues/18397

8. **#18408 [OPEN] Nightly CodeQL scan did not finish**
   每夜 CodeQL 扫描未完成，Security 标签页无法更新，安全可见性受影响。
   https://github.com/QwenLM/qwen-code/issues/18408

9. **#19159 [OPEN, ready-for-human] perf(ci): Lint & Static 后续优化**
   承接 #18991 的 Oxlint 双轨与 ESLint 并发改造，列出后续高 ROI 瓶颈（helper 测试、Prettier/oxfmt、shellcheck、增量测试）。
   https://github.com/QwenLM/qwen-code/issues/19159

10. **#12059 [OPEN, P3] vscode-ide-companion 覆盖远端 webview 失败模式**
    针对远程窗口转发端口 Host 门禁、IPv6 CSP、Remote-SSH/WSL 场景的遗留缺口，是 VS Code 远程开发体验的关键补齐。
    https://github.com/QwenLM/qwen-code/issues/12059

---

## 4. 重要 PR 进展（10 条）

1. **#19323 冷启动会话恢复复用缓存 transcript 索引**
   对应 #19309，冷恢复时读取并填充共享内存索引，快照未变时不再重建。
   https://github.com/QwenLM/qwen-code/pull/19323

2. **#19326 消除 catalog 缓存、sidecar enrichment 与重启恢复中的主线程同步 I/O**
   针对 daemon 会话服务热路径，保持大型工作区对并发轻量请求的响应性。
   https://github.com/QwenLM/qwen-code/pull/19326

3. **#19325 Rust transcript pruner 单遍 SHA-256 与并行增量前缀校验**
   将前缀哈希并入同一磁盘读取趟次，并对大会话使用并行分块校验。
   https://github.com/QwenLM/qwen-code/pull/19325

4. **#19319 有界 catalog 头部扫描跨越早期大快照**
   让 Rust 扫描器与 JS 单开读取器在首记录过大时越过 64 KiB 窗口，上限 1 MiB。
   https://github.com/QwenLM/qwen-code/pull/19319

5. **#19321 Rust 双轨用量回放与 token 账本聚合**
   为用量仪表盘引入 Rust 快速路径，加速未持久化会话回放与月度 token 聚合，并保留自动回退。
   https://github.com/QwenLM/qwen-code/pull/19321

6. **#19324 Managed Agent journal 事务减少 SQL 语句**
   Session Store 提交改用一次锁定读取代五次同行语句，并单次解析记录（#19315 的 J2 项）。
   https://github.com/QwenLM/qwen-code/pull/19324

7. **#19298 清除高危与严重生产 CVE 审计发现**
   升级根工作区与独立 live-host 包中的脆弱依赖，目标为零高危/严重发现，响应 #18397。
   https://github.com/QwenLM/qwen-code/pull/19298

8. **#19293 VS Code 在 Linux 下用系统 Node 运行捆绑 CLI**
   避免以 Electron 二进制（`ELECTRON_RUN_AS_NODE=1`）启动 ACP agent / serve daemon。
   https://github.com/QwenLM/qwen-code/pull/19293

9. **#19301 修复 Desktop RPM 依赖元数据可解析性**
   修正 `glibc >=` 等版本约束与未限定的 libwebkit2gtk 依赖，使 Tauri RPM 打包可解析。
   https://github.com/QwenLM/qwen-code/pull/19301

10. **#19314 [CLOSED] 合并流式 Hosted 文本以减少 journal 提交**
    流式助手文本以更少事务提交（#19232 的 C 项），每个模型消息的首段文本仍立即提交。
    https://github.com/QwenLM/qwen-code/pull/19314

---

## 5. 功能需求趋势

- **性能与大规模会话**：会话恢复缓存、catalog 扫描、transcript 剪枝、主线程 I/O 消除、SSE 并发上限（#15815）等大量 PR 集中于大工作区/大会话的响应性。
- **托管会话（Managed Agent）正确性与吞吐**：Turn 结算一致性、调度积压、子智能体委派与并发 takeover 是持续热点（#19232、#17408、#17247、#14070、#17523）。
- **IDE / 前端集成**：VS Code 远程 webview、WebShell 侧边栏能力对齐、模型选择器 UI（#19300）等前端体验需求稳定出现。
- **沙箱与工具生态**：executionSandbox 下工具白名单扩展（如 web_search/web_fetch）是新的能力诉求。
- **CI/CD 与安全左移**：CVE 审计、CodeQL、E2E 与 Lint/Static 流水线自身成为持续优化对象。

---

## 6. 开发者关注点

- **CI 噪音与可诊断性**：多条自动 Issue 反复出现"no test identified"及同类门禁失败（#18342、#18288），开发者更关心"能定位到具体失败测试"而非仅告警。
- **托管会话的丢弃与重试语义**：已结算 Turn 在 Java 侧长期停留 `ACCEPTED`、预准入拒绝仍消耗重试预算（#17523）、并发 takeover 返回 409（#14070），暴露重试与状态机边界问题。
- **大会话体验**：restore 重建索引、主线程同步 I/O 造成卡顿，是实测反馈中的高频痛点。
- **桌面/打包与平台兼容**：RPM 依赖解析、Linux 下 Electron 作为 Node 使用等平台细节被持续修复。
- **编辑器使用体验**：用户反馈 ask-before-edits 未按预期询问、拒绝窗口无法输入原因、终端渲染重叠及 VS Code 中是否需另装 CLI 等（#1895），指向交互一致性与文档说明需求。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

## DeepSeek TUI 社区动态日报（2026-12-06）

> 数据来源：github.com/Hmbown/DeepSeek-TUI（Issues/PR 链接指向 codewhale-hq/Codewhale）

### 1. 今日速览

今日无新版本发布，社区活动集中在 v0.10.5「简化」路线的推进上：多条审计类缺陷 Issue 集中关闭，PR 侧则以 shell 输出编码修复、子代理 worktree 隔离、TUI 中日韩字符宽度适配以及大规模简体中文文档翻译为主线。整体看，项目正处于发布前的缺陷收敛与本地化打磨阶段。

### 2. 版本发布

过去 24 小时无新 Release。多个 Issue 显示 v0.10.5 仍是当前迭代目标（如简化路线 Issue #7486、web UI 统一 Issue #7235）。

### 3. 社区热点 Issues

1. **#6970 [CLOSED] Windows 下 `/undo` 命令严重缺陷**（11 条评论）
   发布验收类问题，涉及回滚与调用 UUID 绑定；摘要显示源码与 macOS 路径已修复，最终 Windows 验收仍开放。讨论量最高。
   https://github.com/codewhale-hq/Codewhale/issues/6970

2. **#6969 [CLOSED] 延迟工具箱淘汰在提示缓存下经济性为负**
   指出淘汰延迟工具会触发完整前缀重新预填充并产生写入溢价，缓存失效成本高于收益，影响付费提供商场景的成本模型。
   https://github.com/codewhale-hq/Codewhale/issues/6969

3. **#6603 [OPEN] 为常规 agent 决策增加可选 Decision Gate**（6 条评论）
   当前每条用户消息都会唤醒大模型判断意图与工具需求，简单消息也要 1–3 秒和真实费用；提出用小模型筛掉常规决策以提速降本。
   https://github.com/codewhale-hq/Codewhale/issues/6603

4. **#7688 [CLOSED] Steer 输入在消费它的轮次结束后才送达模型**
   已结束轮次的 steer 指令可能延迟送达并被当作新指令，涉及 turn 生命周期与状态同步的正确性。
   https://github.com/codewhale-hq/Codewhale/issues/7688

5. **#7648 [CLOSED] Skills 按需开关无法保证特定 skill 稳定存在**
   直指按需加载技能的可靠性缺口，与技能索引、`always_load` 发现性相关。
   https://github.com/codewhale-hq/Codewhale/issues/7648

6. **#7702 [OPEN] Runtime API 下自动化权限无法使用**（macOS 相关）
   创建请求被拒、编辑被拒、已保存记录被暂停且不可运行，同一守卫导致三种症状，影响自动化能力落地。
   https://github.com/codewhale-hq/Codewhale/issues/7702

7. **#7486 [OPEN] 0.10.5：让 Codewhale 更简单**
   维护者提出的版本主线：每项变更都“移除一条路径”（重复实现、旧模式、冗余设置），不新增表面。
   https://github.com/codewhale-hq/Codewhale/issues/7486

8. **#7235 / #7237 [OPEN] 统一 Web UI，退役 runtime_web/app.mjs**
   目前 `codewhale web` 与共享 React 应用是两套渲染器，导致设计漂移与重复修复（#7235 为父任务，#7237 为子任务）。
   https://github.com/codewhale-hq/Codewhale/issues/7235

9. **#7668 [OPEN] `/fleet`、`/agents`/`/whales`、`/subagents` 的工作流打通**
   目标是让用户保存一次 whale 即可用于单项任务与协同 Fleet 任务，涉及多代理编排体验。
   https://github.com/codewhale-hq/Codewhale/issues/7668

10. **#6559 [CLOSED] 审计：fail-open 路径、被吞错误与假 PASS 门禁**
    安全与可靠性类静态审计，虽标记候选待复现，但揭示错误处理与门禁可信度的系统性风险。
    https://github.com/codewhale-hq/Codewhale/issues/6559

> 补充：审计类 Issue #7474（12 项缺陷）、#7477（14 项缺陷）、#7469（7 项缺陷）、#6557（TOCTOU 竞态）、#6558（子进程生命周期）均于近期关闭，属发布前缺陷收敛的重要信号。

### 4. 重要 PR 进展

1. **#7734 [CLOSED] 支持 SEP-1865 MCP Apps 元数据与 app-only 工具隔离**
   为 Engine 与 Runtime API 增加 `ui://` 支持，使 Desktop 与 `codewhale web` 可安全渲染交互式 MCP App 视口。
   https://github.com/codewhale-hq/Codewhale/pull/7734

2. **#7709 [OPEN] 让 Kimi/Moonshot 路由识别 K3.1 家族**
   上游谓词仅匹配 `k3` 裸 id，导致 `kimi-k3.1-pro[-highspeed]` 等型号无法被识别。
   https://github.com/codewhale-hq/Codewhale/pull/7709

3. **#7735 [OPEN] 严格 UTF-8 解码失败后回退到 Windows ANSI 代码页**
   修复整缓冲解码路径（同步结果、全量输出视图、尾窗口）上的 shell 输出乱码问题。
   https://github.com/codewhale-hq/Codewhale/pull/7735

4. **#7731 [OPEN] 跨轮询保持持久 UTF-8 状态解码 raw shell 增量与尾部**
   补齐部分 UTF-8 字节的 holdback，处理跨片段的字符切分。
   https://github.com/codewhale-hq/Codewhale/pull/7731

5. **#7733 [OPEN] 子代理 worktree 隔离向下继承并与所属 worktree 串行化写声明**
   涉及隔离继承、写声明串行化等四条行为边界变更。
   https://github.com/codewhale-hq/Codewhale/pull/7733

6. **#7730 [OPEN] 按来源（模型 vs 运行时）分类终止轮次错误**
   新增 `TurnErrorSource` 枚举并锁定在 turn 状态上，便于区分故障归属。
   https://github.com/codewhale-hq/Codewhale/pull/7730

7. **#7729 [OPEN] TUI 使用显示宽度填充与 CJK 感知截断**
   覆盖审批卡片、fleet 名册、阶段条与技能管理器四处界面（修复 #7728）。
   https://github.com/codewhale-hq/Codewhale/pull/7729

8. **#7704 [OPEN] CJK 标签按显示宽度填充，zh-Hans 改用全角冒号**
   延续 #7273/#7314，修复 TUI 中残留的列错位与标点问题。
   https://github.com/codewhale-hq/Codewhale/pull/7704

9. **#7723 [OPEN] 统一 MCP 读辅助工具名称列表**
   引入共享常量 `MCP_READ_HELPER_TOOLS` 与 `is_mcp_read_helper`，消除重复定义。
   https://github.com/codewhale-hq/Codewhale/pull/7723

10. **#7732 [OPEN] 文档澄清 Desktop 与共享 Web 的贡献边界**
    在 `CONTRIBUTING.md` 与 `docs/WEB.md` 中说明本仓库 Engine/CLI/Runtime 与独立 UI 仓库的界限（关联 #7724）。
    https://github.com/codewhale-hq/Codewhale/pull/7732

> 同时可见多篇简体中文翻译 PR（#7727、#7726、#7725、#7700、#7701），覆盖 NATIVE_RUNTIME、PLUGIN_PROVIDERS、CREATOR_MODE、PLUGIN_MARKETPLACE、VOICE_INPUT 等文档。

### 5. 功能需求趋势

- **成本与性能优化**：Decision Gate（#6603）、提示缓存下的工具淘汰经济性（#6969）表明社区高度关注 per-message 的延迟与费用。
- **多代理 / 编排能力**：whale 保存复用、`/fleet`、`/subagents`、worktree 隔离（#7668、#7733）指向多任务协同方向。
- **MCP 与扩展生态**：SEP-1865 MCP Apps 支持（#7734）、MCP 读辅助工具统一（#7723）、工具投影统一设计（#5633）。
- **Web/桌面接口统一**：两份渲染器合并（#7235/#7237）是架构简化重点。
- **本地化与 CJK 体验**：大量中文翻译 PR 与显示宽度/标点修复，说明中文用户群是活跃贡献来源。
- **可靠性审计常态化**：大批“verified defects”审计 Issue 形成固定节奏，覆盖状态一致性、进程生命周期与安全门禁。

### 6. 开发者关注点

- **平台差异痛点突出**：Windows 的 `/undo`（#6970）、ANSI 代码页（#7735）、路径相关缺陷，以及 macOS 自动化权限（#7702）反复出现，跨平台一致性是高频痛点。
- **状态与生命周期正确性**：steer 延迟送达（#7688）、TOCTOU 竞态（#6557）、子进程清理（#6558）显示持久状态与并发时序是核心风险区。
- **错误可见性**：fail-open 与被吞错误（#6559）、`metrics` 超限不输出报告（#7578）说明开发者希望失败可诊断而非静默。
- **按需加载的确定性**：Skills 开关（#7648）、延迟工具淘汰（#6969）反映“按需”机制在实际使用中需要可预测性。
- **简化诉求**：维护者与社区同向——0.10.5 以“移除路径”为主线（#7486），减少重复实现与冗余设置。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*