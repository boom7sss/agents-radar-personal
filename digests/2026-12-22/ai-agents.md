# OpenClaw 生态日报 2026-12-22

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-22 17:35 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [NanoBot](https://github.com/HKUDS/nanobot)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [PicoClaw](https://github.com/sipeed/picoclaw)
- [NanoClaw](https://github.com/qwibitai/nanoclaw)
- [NullClaw](https://github.com/nullclaw/nullclaw)
- [IronClaw](https://github.com/nearai/ironclaw)
- [LobsterAI](https://github.com/netease-youdao/LobsterAI)
- [TinyClaw](https://github.com/TinyAGI/tinyagi)
- [Moltis](https://github.com/moltis-org/moltis)
- [CoPaw](https://github.com/agentscope-ai/CoPaw)
- [ZeptoClaw](https://github.com/qhkm/zeptoclaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 — 2026-12-22

> 数据来源：OpenClaw GitHub 仓库当日抓取数据（Issues 更新 500 条 / PR 更新 500 条 / 新版本 2 个）。以下内容均基于所提供材料，未提供的细节不作推断。

---

## 1. 今日速览

- **活跃度极高**：过去 24 小时 Issues 更新 500 条（新开/活跃 378，已关闭 122），PR 更新 500 条（待合并 289，已合并/关闭 211），属于高强度迭代日。
- **两条版本线并行**：发布 `v2026.12.21-beta.1`（OpenClaw ID 升级、Side Chat 等新特性）与 `v2026.11.34`（gateway-only `extended-stable`，即当前 LTS 等价版本，含关键安全更新）。
- **当日关闭的 P0/P1 问题质量较高**：包括 Docker Desktop macOS bind mount 导致 SQLite 损坏（#229992）、claude-cli 认证降级策略（#230286）、Telegram/GitHub 发布链路回归（#211218、#216397）。
- **稳定性焦点**：Gateway 重启后 agent 长期 "degraded"（#190307）、Telegram DM lane 阻塞 24h（#203979）、WhatsApp 频道 10 分钟定时断连（#213522）为当前最受关注的三条未解决故障。
- **整体健康度判断**：合并/关闭比例健康（PR 42% 已合并/关闭），但待合并 PR 达 289 条，且多条 P1 长期挂起，review 吞吐是瓶颈而非产出。

---

## 2. 版本发布

### v2026.12.21-beta.1
- **类型**：beta（预发布通道）
- **主要内容**（材料所列 Highlights）：
  - **OpenClaw ID**：可从 Control UI 主动选择加入 v2；升级远程访问时保留 claw 的原地址；支持将可读的 recovery kit 保存到 1Password。（PR #227612 / #228979 / #228982 / #229753，致谢 @jalehman）
  - **Side Chat**：可在主对话旁探索问题（材料中该条目文本被截断）。
- **破坏性变更 / 迁移注意**：材料未列出破坏性变更说明。但"opt into v2"为显式选择加入，属于**渐进式迁移**；涉及远程访问地址与 recovery kit 的用户应在升级前确认地址保留逻辑。
- 链接：[v2026.12.21-beta.1](https://github.com/openclaw/openclaw/releases)

### v2026.11.34
- **类型**：**gateway-only `extended-stable`**（当前等同于 LTS 的稳定通道）
- **内容**：以 2026 年 11 月末的 OpenClaw 为基础，叠加**关键安全更新、可靠性与性能修复**，以及新增模型支持等特性。（材料中描述被截断）
- **迁移注意**：仅影响 Gateway，适合生产环境优先采用；使用 beta 新特性的用户不宜回退至此版本。
- 链接：[v2026.11.34](https://github.com/openclaw/openclaw/releases)

---

## 3. 项目进展

**今日合并/关闭的重要问题（说明推进方向）**

| 项 | 状态 | 推进内容 |
|---|---|---|
| [#229992](https://github.com/openclaw/openclaw/issues/229992) P0 | CLOSED | Docker Desktop (macOS) 下 bind mount 被识别为 `fakeowner`，跨 VM rollback-journal 策略被跳过，导致 SIGBUS 与 `openclaw.sqlite` 损坏（2026.12.17）。标记 `queueable-fix` / `fix-shape-clear`，属**数据损坏类最高优先级**修复 |
| [#230286](https://github.com/openclaw/openclaw/issues/230286) P2 | CLOSED | claude-cli 的 "`<model>` requires usage credits" 被归类为 unknown，导致**整个 profile 被冷却**而非仅该模型。标记 `queueable-fix`，改善多 profile 场景可用性 |
| [#211218](https://github.com/openclaw/openclaw/issues/211218) P2 | CLOSED | 从 2026.9.7 升级至 2026.12.1 后 GitHub publication 工具因缺少 `verified_email_json` 列而失败（升级后 schema 不一致），标记 `impact:data-loss` |
| [#216397](https://github.com/openclaw/openclaw/issues/216397) P1 | CLOSED | `claude-cli` 每轮 turn 以 "Terminal accounting session changed" 被拒绝；CLI 未上报其声称的 session writer（`linked-pr-open`） |
| [#164811](https://github.com/openclaw/openclaw/issues/164811) P2 | CLOSED | 合法的社区 ClawHub 插件被误报 `provenance-invalid` 并建议无效重装 |
| [#165674](https://github.com/openclaw/openclaw/issues/165674) P2 | CLOSED | `gateway stop --disable` 持久抑制在 Linux 缺失等价能力（仅 macOS LaunchAgent 支持） |
| PR [#229048](https://github.com/openclaw/openclaw/pull/229048) P2 | CLOSED | Control UI「New Session」区分同名 agent/avatar；修复搜索 ID 时前缀冲突导致选错目标 |

**整体推进度判断**：今日关闭面覆盖**数据完整性（#229992）、认证与冷却策略（#230286）、升级 schema 一致性（#211218）、CLI runner 一致性（#216397）、插件信任（#164811）、平台特性对齐（#165674）**六个方向，属于"补漏 + 一致性"型推进；**未见新的核心能力大规模落地**，主能力建设集中在仍在 review 的 PR（见第 6 节）。

---

## 4. 社区热点

**讨论最活跃的 Issues（按评论数）**

1. **[#190307](https://github.com/openclaw/openclaw/issues/190307)（17 评论，P1，OPEN，platinum hermit）** — Gateway 重启后大量 agent 永久处于 `degraded`（admission timeout），而 repair hint 指向完整的 `doctor --fix`。环境：35 个已配置 agent、per-agent SQLite 1–284 MB。标签含 `needs-live-repro`、`needs-maintainer-review`，是当前讨论量最大且长期未解的稳定性问题。
2. **[#211218](https://github.com/openclaw/openclaw/issues/211218)（16 评论，已关闭）** — 升级后 SQLite schema 缺列导致 GitHub publication 失败。评论量高说明升级回归影响面广。
3. **[#181791](https://github.com/openclaw/openclaw/issues/181791)（11 评论，P3，OPEN，security）** — 请求"owner-native 执行溯源"，用于长时运行 agent 的安全中断恢复（保守识别已完成工作、避免重复）。标注 staled + needs-product-decision / needs-security-review。
4. **[#203979](https://github.com/openclaw/openclaw/issues/203979)（11 评论，P1，OPEN）** — Telegram DM lane 最长阻塞 24h：被取消的 pending input 使每次重投递都以 `Pending input idempotency key conflicts` 失败。`impact:message-loss`，需产品决策。
5. **[#229992](https://github.com/openclaw/openclaw/issues/229992)（9 评论，P0，已关闭）** — 数据损坏级崩溃，当日提出、当日关闭，响应速度可视为积极信号。

**诉求分析**：热点呈现两条主线——(a) **多 agent / 大规模部署下的状态一致性**（#190307、#203979、#181791 都指向会话状态的持久化与恢复语义）；(b) **升级路径可靠性**（#211218、#203897 均与运行中升级、schema 迁移相关）。用户显然在把 OpenClaw 当生产系统用（systemd 单元、35 agents、nvm/global 安装），但升级与重启仍是最脆弱环节。

**PR 侧**：材料显示 PR 评论数均为 `undefined`，无法据此排序；按标签可见当日多名作者提交 PR（见第 6 节）。

---

## 5. Bug 与稳定性

**P0 / 崩溃与数据损坏**
- [#229992](https://github.com/openclaw/openclaw/issues/229992) — **已关闭**，Docker Desktop macOS：bind mount fsType `fakeowner` → 跳过跨 VM rollback-journal 策略 → SIGBUS + `openclaw.sqlite` 损坏（2026.12.17）。标签 `queueable-fix` / `fix-shape-clear`。
- [#210270](https://github.com/openclaw/openclaw/issues/210270)（P2，OPEN）— `doctor --fix`（2026.11.13）在 "legacy state migrations" 挂起 37 分钟、CPU 100%，原因指向 `new Map()` 的二次复制造成事件循环饥饿；在路径重映射的副本上不可复现。`impact:crash-loop`，**无 fix PR**。

**P1 / 消息与会话丢失**
- [#190307](https://github.com/openclaw/openclaw/issues/190307)（OPEN）— 重启后 agent 永久 degraded，`no-new-fix-pr`、`needs-live-repro`。
- [#203979](https://github.com/openclaw/openclaw/issues/203979)（OPEN）— Telegram DM 幂等键冲突导致最长 24h 阻塞，`message-loss`，**无 fix PR**。
- [#213522](https://github.com/openclaw/openclaw/issues/213522)（OPEN，`needs-info`）— WhatsApp Web 频道以精确 600/1200/1800s 节奏 `status=500` 断连后重连；成因未定，需补充信息。
- [#216397](https://github.com/openclaw/openclaw/issues/216397) — **已关闭**（`linked-pr-open`），claude-cli turn 被 "Terminal accounting session changed" 拒绝。

**P2 / 升级与运行环境**
- [#203897](https://github.com/openclaw/openclaw/issues/203897)（OPEN，**无 fix PR**）— 在 Gateway 运行时执行 `npm i -g openclaw@latest`，Gateway 检测到 `installation_replaced` 后在 npm 写完包树前重启，落到半写目录（`ERR_MODULE_NOT_FOUND` ×5，restart handoff 写入失败）。
- [#230586](https://github.com/openclaw/openclaw/pull/230586)（PR，OPEN，`ready for maintainer look`）— **有对应修复**：允许数据位于 NFS 网络盘时启动（当前 Gateway 会在接受聊天前退出；Doctor 报 `sidecar publication identity` 相关错误）。
- [#230576](https://github.com/openclaw/openclaw/pull/230576)（PR，OPEN，proof: sufficient）— **有对应修复**：重试 `config.set` 导致延迟的频道 reload 与两次保存全部卡到 5 分钟兜底超时。
- [#210960](https://github.com/openclaw/openclaw/issues/210960)（OPEN，`linked-pr-open`）— Active Memory 在 recall helper 回复以 NONE 结尾但前面有句子时，把其推理内容当作记忆注入。
- [#209663](https://github.com/openclaw/openclaw/issues/209663)（OPEN，`message-loss`）— Codex app-server 在确认的 final message-tool 回复后仍继续并再发一条改写回复。
- [#209745](https://github.com/openclaw/openclaw/issues/209745)（OPEN，`linked-pr-open`）— Telegram 语音 preflight 使用默认 agent store 而非路由后的 agent。
- [#210385](https://github.com/openclaw/openclaw/issues/210385)（OPEN）— Control UI web chat 无法 steer 正在进行的 turn（实为 `prepareReplyMessageContext` 侧缺少 requester principal key，被日志掩盖为 `tool_authority_mismatch`）。
- [#207190](https://github.com/openclaw/openclaw/issues/207190)（OPEN）— 处于 Gateway session 内的 agent 无法停止自身 Gateway，自死锁直到 `TimeoutStopSec`（默认 systemd 单元 330s），期望快速拒绝。
- [#206188](https://github.com/openclaw/openclaw/issues/206188)（OPEN）— `gemini-3.8-live` 上工具响应调度（interim 与 final 均用 `WHEN_IDLE`）与晚到响应生命周期问题。
- [#210999](https://github.com/openclaw/openclaw/issues/210999)（OPEN，`linked-pr-open`）— Telegram `streaming.mode: "progress"` 草稿在 final 后的单次删除失败时滞留聊天。
- [#196532](https://github.com/openclaw/openclaw/issues/196532)（OPEN，`linked-pr-open`）— Telegram 群聊中媒体抓取固定告警无法仅路由给 agent。
- [#207486](https://github.com/openclaw/openclaw/issues/207486)（OPEN，P3，security）— 隔离的定时 `agentTurn` 在被拒绝 exec 能力的情况下仍上报 `status ok`。
- [#218094](https://github.com/openclaw/openclaw/issues/218094)（OPEN，`queueable-fix`）— Codex 定时任务已记录 `no_change`，仍因 shell 搜索无匹配而失败。
- [#197221](https://github.com/openclaw/openclaw/issues/197221)（OPEN）— Android 上点击系统助手通知会打开空白普通 Chat 而非对应会话。
- [#192988](https://github.com/openclaw/openclaw/issues/192988)（OPEN）— 已保存的 active Goal 在 harness handoff 与 Gateway 重启后丢失延续性（continuation custody）。
- [#228543](https://github.com/openclaw/openclaw/issues/228543)（OPEN）— release handoff 校验覆盖所有发布面**唯独缺少 bundled `docs/`**，导致 2026.12.14 发出的文档与同版代码矛盾。
- [#201641](https://github.com/openclaw/openclaw/issues/201641)（OPEN，`needs-info`）— `tsdown-build.mts` 因既有 `INEFFECTIVE_DYNAMIC_IMPORT` 使成功构建返回 rc=1，相关分支无法变绿（CI 阻塞）。

**小结**：当日 P0 已闭环，但 **4 条 P1/P2 高影响问题无 fix PR**（#190307、#203979、#203897、#210270），且均为"仅在真实部署形态下复现"的类型，测试覆盖与环境建模是短板。

---

## 6. 功能请求与路线图信号

| 请求 | Issue | 相关 PR / 状态判断 |
|---|---|---|
| 定时自动化按交互式 turn 的方式选择推理模型/账号（显式 pin 除外） | [#202699](https://github.com/openclaw/openclaw/issues/202699)（P2，needs-product-decision + needs-security-review） | **有对应在办 PR**：[#224435](https://github.com/openclaw/openclaw/pull/224435)（OPEN，`fix: let scheduled jobs switch models after reading a file or listing automations`，关联 #207895/#223279）→ **下一版本纳入概率高** |
| 插件无法区分内置 cron 告警与普通消息，需结构化 cron 失败信息 | [#209675](https://github.com/openclaw/openclaw/issues/209675) | 处于 `needs-product-decision`，无对应 PR 链接 |
| 让 `message_sent` hook 区分终态回复与中间更新 | （材料中为 PR 描述） | **PR 已在办**：[#230582](https://github.com/openclaw/openclaw/pull/230582)（关联 #217700，标记 `intake:feature`）→ 短期可落地 |
| 让 agent 通过 `read` 直接听本地 WAV/MP3 | （PR 描述） | **PR 已在办**：[#230585](https://github.com/openclaw/openclaw/pull/230585)（XL，涉及 codex/copilot 扩展与 auth-provider）→ 涉及多 provider，落地周期偏长 |
| 由操作员从 Gateway 解决保留态自动化阻塞（`blocked` / `needs_attention`） | [#211410](https://github.com/openclaw/openclaw/issues/211410) | `needs-product-decision`，无 PR |
| 为安全中断恢复提供 owner-native 执行溯源 | [#181791](https://github.com/openclaw/openclaw/issues/181791) | P3，需安全评审，短期不预期 |
| `mcp serve` 将 exec/plugin 审批推送给 MCP 客户端（而非静默过期） | [#211516](https://github.com/openclaw/openclaw/issues/211516) | `needs-maintainer-review`，无 PR |
| Linux 持久抑制对齐 macOS | [#165674](https://github.com/openclaw/openclaw/issues/165674) | **已关闭**，视为已处理 |

**其他在办 PR 信号（可能进入后续版本）**
- [#230506](https://github.com/openclaw/openclaw/pull/230506)（XL，Draft）— 将必需插件与 CLI 工具的**审阅与安装合并为一次流程**，解决"添加 plugin/skill/template 后还需自己找配套依赖"。`merge-risk: compatibility`，需等待截图验证与独立复审。
- [#230569](https://github.com/openclaw/openclaw/pull/230569)（XL，platinum hermit，ready for maintainer look）— 侧栏仅重投影变更行，面向**大会话列表性能**。
- [#217109](https://github.com/openclaw/openclaw/pull/217109)（`security-sensitive-changed`）— 修复 `secrets audit --check` 报告干净但 LaunchAgent 环境文件仍明文导出 API key 的漏洞。
- [#186893](https://github.com/openclaw/openclaw/pull/186893)（Mattermost 消息动作与多文件发送，XL，`needs proof`，2026-10-28 起）— 频道能力对齐需求长期在办。
- [#229287](https://github.com/openclaw/openclaw/pull/229287)（platinum hermit，ready）— 静默后台检查被取消时不再显示误报的 "Couldn't finish this reply"。
- [#230503](https://github.com/openclaw/openclaw/pull/230503) / [#230594](https://github.com/openclaw/openclaw/pull/230594) / [#230589](https://github.com/openclaw/openclaw/pull/230589) / [#230580](https://github.com/openclaw/openclaw/pull/230580) / [#230552](https://github.com/openclaw/openclaw/pull/230552) / [#230577](https://github.com/openclaw/openclaw/pull/230577) / [#230581](https://github.com/openclaw/openclaw/pull/230581) — 一批当日提交的 UX/正确性小修复（独立会话父子关系、模型选择器保持 runtime、自动化聊天在侧栏位置、`agents set-identity` 恢复提示 profile、空 picker、Reef  friendship 审批后仍不可发送、链接预览与摘要截断标记）。

---

## 7. 用户反馈摘要

**真实使用场景（从 issue 环境字段提炼）**
- 生产化部署：systemd `--user` 单元、npm global 安装、SQLite 状态库、Linux x64 / macOS arm64 / Windows / Android 多端并存。
- 规模差异极大：既有单机 Gateway 用户，也有 **35 个已配置 agent、per-agent SQLite 最大 284 MB** 的重度用户（#190307）。
- 渠道组合：Telegram（DM + 群聊 + 语音 + streaming draft）、WhatsApp Web、Mattermost、Control UI web chat、Android 系统助手、Codex app-server、claude-cli。
- 新型部署形态正在挤压边界：**Docker Desktop bind mount（#229992）、NFS 网络盘（#230586）、运行中热升级（#203897）**——这三类都是传统本地磁盘假设的盲区。

**明确的不满**
- **升级即事故**：2026.9.7 → 2026.12.1 缺列（#211218）；运行中 `npm i -g` 触发半写目录重启（#203897）；发布文档与代码矛盾且发布流程不校验 docs（#228543）。
- **修复提示误导**：重启后 degraded 的诊断指向耗时的 `doctor --fix`（#190307），而 #210270 显示 `doctor --fix` 本身可能挂 37 分钟。
- **沉默失败**：多个问题表现为"无报错但行为错误"——状态报 ok 而能力被拒（#207486）、审批静默过期（#211516）、`no_change` 却被判失败（#218094）。
- **无法自持**：session 内 agent 无法停自己的 Gateway，卡 330s（#207190）；Agent 无法 steer 进行中的 turn（#210385）。
- **消息完整性与幂等**：#203979/#209663/#210999 共同指向"已交付/已确认的回复语义"定义不清。

**正向信号**
- 当日 P0（#229992）从提出到关闭在同一天完成。
- `queueable-fix` / `fix-shape-clear` 标签体系化，多个问题已具备可排队修复形态。
- Side Chat、OpenClaw ID v2 等可用性提升正在 beta 通道推进。

---

## 8. 待处理积压（建议维护者关注）

**长期高影响、无 fix PR**
- [#190307](https://github.com/openclaw/openclaw/issues/190307) — 2026-11-01 创建，P1，17 评论，`needs-live-repro` + `needs-maintainer-review`。**52 天未解且讨论最多**，建议优先安排现场复现并拆分"重启后 agent admission"路径。
- [#203979](https://github.com/openclaw/openclaw/issues/203979) — 2026-11-23，P1，`message-loss`，`needs-product-decision`，需先定"取消态 pending input"的幂等语义再动代码。
- [#210270](https://github.com/openclaw/openclaw/issues/210270) — 2026-12-01，`crash-loop`，37 分钟挂起风险，`needs-maintainer-review`。
- [#181791](https://github.com/openclaw/openclaw/issues/181791) — 2026-10-23，P3 且已 `stale`，但涉及 security 与长时运行恢复，建议给出明确的纳入/拒绝结论而非继续滞留。

**产品决策阻塞（需 owner 而非代码）**
- [#202699](https://github.com/openclaw/openclaw/issues/202699)（🔒 需安全评审）、[#211410](https://github.com/openclaw/openclaw/issues/211410)、[#211516](https://github.com/openclaw/openclaw/issues/211516)、[#210385](https://github.com/openclaw/openclaw/issues/210385)、[#209675](https://github.com/openclaw/openclaw/issues/209675)、[#192988](https://github.com/openclaw/openclaw/issues/192988)。
- 其中 #202699 已有对应 PR [#224435](https://github.com/openclaw/openclaw/pull/224435)，决策拖延会直接卡住已在办代码。

**PR 侧积压**
- [#186893](https://github.com/openclaw/openclaw/pull/186893) — Mattermost 多文件与消息动作，**2026-10-28 起在办近两个月**，标记 `needs proof`，建议给出明确的验收或关闭路径。
- [#224435](https://github.com/openclaw/openclaw/pull/224435)（2026-12-16）、[#217109](https://github.com/openclaw/openclaw/pull/217109)（2026-12-09，安全敏感）、[#228861](https://github.com/openclaw/openclaw/pull/228861)（XL，2026.12.18 release notes，P3）需排队。
- 整体 289 条待合并 PR 与多条 `needs proof` / `waiting on author` 状态说明**review 容量**而非产出量是当前瓶颈。

**流程类建议（基于当日证据）**
- #228543 揭示 release handoff 未校验 bundled `docs/`，#211218 揭示升级后未校验 SQLite schema 一致性 —— 建议把二者纳入发布前检查清单，可在低成本下减少同类回归。

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向对比分析（2026-12-22）

---

## 1. 生态全景

当日 12 个受监测项目中，8 个有活动、4 个完全静默（NullClaw、TinyClaw、ZeptoClaw 无活动），活跃度呈现 3 个量级差：OpenClaw（Issues+PR 各 500 条）是唯一进入"平台化生产系统"规模的项目，Hermes Agent、ZeroClaw、CoPaw 处于 80–100 条/日的中高量级，其余项目落在 10–30 条/日的早期或小团队维护区间。生态的共同主线已经从"能不能用"转向"敢不敢在生产用"：安全边界（沙箱、工作区隔离、凭证作用域）、升级与迁移可靠性、会话状态持久化三件事在所有活跃项目中反复出现。同时出现了明显的**产品形态收敛**——多家项目开始支持订阅制 provider、ACP 编码智能体、跨助手会话导入，说明竞争焦点正从模型接入能力转向工作流与治理能力。发布节奏上，当日仅有 LobsterAI 发布正式版（2026.12.22）、Hermes Agent 发布 canary、OpenClaw 与 NanoClaw 处于 beta/发版冻结窗口，生态整体处在年末版本收尾期。

---

## 2. 各项目活跃度对比

| 项目 | Issues 更新（新开/活跃·已关闭） | PR 更新（待合并·已合/关） | Release | 社区互动 | 健康度评估 |
|---|---|---|---|---|---|
| **OpenClaw** | 500（378·122） | 500（289·211） | 2（beta.1 + extended-stable） | 单贴最高 17 评论 | 高强度迭代，**review 吞吐是瓶颈**（289 待合并）；当日 P0 闭环 |
| **NanoBot** | 20（12·8） | 60（30·30） | 0 | 普遍 0–2 评论 | 活跃且响应及时；多个 XL PR 长期 conflict，整合压力累积 |
| **Hermes Agent** | 50（36·14） | 50（30·20） | 1（canary） | RFC #143379 147 评论 | 活跃度强；客户端稳定性与多端一致性是主要战场 |
| **PicoClaw** | 9（8·1） | 3（3·0） | 0 | 最高 5 评论，👍 全 0 | **中低**，合并吞吐为 0；8/9 Issue 被 stale；安全议题已成簇 |
| **NanoClaw** | 6（4·2） | 15（9·6） | 0（beta PR 已开） | 👍 全 0，评论 ≤1 | 发版前收敛期，吞吐健康；升级链路阻塞项当日闭环 |
| **NullClaw** | 无活动 | 无活动 | — | — | 静默 |
| **IronClaw** | 1（1·0） | 0 | 0 | 0 评论 | **低**，代码层面前进量为 0；样本不足以判断趋势 |
| **LobsterAI** | 1（1·0） | 19（1·18） | 1（2026.12.22） | 👍 全 0 | 发版日高强度收口；待合并队列极短，需关注评审排期 |
| **TinyClaw** | 无活动 | 无活动 | — | — | 静默 |
| **Moltis** | 0 | 7（3·4） | 0 | 0 评论/赞 | 核心维护者批量合入质量高；**用户侧反馈渠道沉寂** |
| **CoPaw** | 32（27·5） | 50（19·31） | 0 | 最高 22 评论 | **高**，清库积极，但新开 Issue 偏多且集中为稳定性问题 |
| **ZeptoClaw** | 无活动 | 无活动 | — | — | 静默 |
| **ZeroClaw** | 34（14·20） | 50（46·4） | 0 | 最高 30 评论 | 社区输入充沛、路线图清晰，**46 条待合并为最高积压** |

**汇总**：当日全生态 Issues 更新 ≈ 663 条、PR 更新 ≈ 759 条、Release 4 个。OpenClaw 单一项目贡献了约 75% 的 Issues 更新量与 66% 的 PR 更新量，规模优势是数量级的。

---

## 3. OpenClaw 在生态中的定位

**规模上的量级差**：OpenClaw 单日 Issues 更新 500 条，是第二名（Hermes 50 / CoPaw 32 / ZeroClaw 34）的 10–15 倍；PR 更新 500 条是第二名（NanoBot 60 / CoPaw 50 / ZeroClaw 50）的 8–10 倍。其单贴评论量（17 条）也高于本生态中除 Hermes（147）、ZeroClaw（30）、CoPaw（22）之外的多数项目。**这不是同一量级的社区**。

**生产形态最成熟**：OpenClaw 用户的部署证据是全生态中最"生产"的——systemd `--user` 单元、npm global 安装、单机 Gateway 支撑 35 个 agent 且 per-agent SQLite 最大 284 MB（#190307）、以及 **Docker Desktop bind mount（#229992）、NFS 网络盘（#230586）、运行中热升级（#203897）** 三类新型部署形态的边界挤压。其他项目中只有 CoPaw 出现 NAS/容器部署反馈（#9056、#9283）。

**技术路线差异**：

- **部署单元**：OpenClaw 以"Gateway 单实例 + 多 agent + 多渠道适配器"为核心模型，提供 `gateway-only extended-stable` 与 beta 双通道；ZeroClaw、NanoClaw 也走类似路线，但规模与通道分层（LTS 等价版本 + beta）只有 OpenClaw 具备。Hermes/LobsterAI 则以 Desktop 客户端为中心，走向"桌面原生宿主"（Hermes PR #7550、NanoBot #7550 也出现此方向）。
- **身份与凭证**：OpenClaw 已推进到 **OpenClaw ID v2 + recovery kit + 1Password 保管**的产品化身份体系（v2026.12.21-beta.1）；ZeroClaw 走的是**操作者托管凭证的作用域授权**（RFC #12422）路线，把凭证从 agent 可见字符串变为运营者授权作用域——这是对同一问题的两种不同答案，OpenClaw 偏身份、ZeroClaw 偏权限。
- **扩展生态**：OpenClaw 有 ClawHub 插件市场与 provenance 校验（#164811），并正在把"插件与 CLI 工具审阅+安装合并为一次流程"（#230506 XL Draft）；CoPaw 有 skill frontmatter 解析与技能扫描器安全问题（#9438、#9179）、NanoBot 有 skills.sh 恶意仿冒通告（#7509）。**插件供应链是 OpenClaw 率先遇到、其他项目正在复现的成熟期问题**。

**相对优势与短板**：

- 优势：发布通道分层（LTS 等价 + beta）、标签治理体系化（`queueable-fix` / `fix-shape-clear`、`impact:data-loss` 等）、当日 P0 提出即闭环（#229992）、多端覆盖最广（Linux/macOS/Windows/Android/Control UI/Codex app-server/claude-cli）。
- 短板：289 条待合并 PR、多条 P1 长期挂起（#190307 已 52 天、17 评论最多）、发布流程未校验 bundled `docs/`（#228543）与升级后 SQLite schema 一致性（#211218）——**规模带来的 review 与发布治理债，正是中小项目尚未触及但必然要面对的问题**。

---

## 4. 共同关注的技术方向

以下需求在 3 个及以上项目中同时出现，具备生态级共性：

**① 沙箱与权限模型的"声明式安全"失效**
- **PicoClaw**：#3480（`restrict_to_workspace` 不作用于 MCP 工具、隔离不作用于 edit/append_file、exec deny 与引号缺口）、#3479（allow-path 兄弟路径/符号链接/路径替换/`.git` 指针四路绕过）、PR #3500（**CVE-2026-36045**，`bash -c 'id'` 等绕过 exec guard）
- **NanoBot**：#7510/#7511/#7514/#7515（Restricted WebUI 越权投递、改写 `AGENTS.md`、`exec_session` 绕过路径限制、`run_cli_app` args 未校验）+ 已关闭的 #7293/#7512（默认 `restrictToWorkspace=false` 时 deny 列表完全不生效）
- **ZeroClaw**：PR #12399（peer-group ignore 被后续 grant 覆盖）、PR #1341（`process`/`mcp`/`hooks` 三条宿主执行路径绕过 exec-approval）
- **Moltis**：PR #1341 同类收紧；**CoPaw**：#9179（技能扫描器防伪装 prompt injection）
- 共性诉求：**"显式设置的规则必须总是生效"，且需统一收敛到一处校验层**（NanoBot 明确指出双向缺口：默认关闭 + 开启后仍可绕过）

**② 升级与迁移可靠性**
- **OpenClaw**：#211218（9.7→12.1 升级缺列）、#203897（运行中 `npm i -g` 落到半写目录）、#228543（发布未校验 docs）
- **NanoClaw**：#4731（`/update-nanoclaw` 卡在 `package.json` 冲突，当日配 PR #4732）、#4706（builder 文档假设容器做不到的源码修改）
- **CoPaw**：#9283/#9319（容器重建清空插件依赖）
- **Moltis**：PR #1418（从 Codex/Claude Code/Hermes/OpenClaw **导入会话与记忆**）——把迁移做成正式能力
- 共性诉求：**升级即事故是生态最普遍的信任侵蚀点**

**③ 会话状态持久化与跨边界隔离**
- **OpenClaw**：#190307（重启后 agent 永久 degraded）、#203979（Telegram DM 幂等键冲突阻塞 24h）、#192988（Goal 在 handoff/重启后丢失延续性）
- **NanoBot**：#7519（`/new` 后旧超时通知落入新会话）、#7544（转录超预算后会话被锁死）
- **Hermes**：#137287（Desktop 转录随机重复/错序/丢失）、#158952（交付回复与持久化回复不一致）、#107899（内部诊断泄漏到客户会话）
- **NanoClaw**：#4720（safeguard 拒绝收尾时排队消息丢失）、#4721（定时任务旁存储消息仍触发 turn）
- **ZeroClaw**：#13308（`memory clear` 跨 agent 误删）、#12607（记忆召回漏事实/存错/双版本并存）
- **CoPaw**：#9412（后台任务通知打到错误会话）
- 共性诉求：**"会话代际隔离"与"已交付回复语义"需要被明确定义**

**④ 上下文预算与压缩治理**
- **OpenClaw**：Active Memory 注入错误（#210960）、`doctor --fix` 挂 37 分钟（#210270）
- **Hermes**：#143379（文档链网络与压缩治理 RFC，147 评论）
- **NanoBot**：#7544（compaction 在预算外历史不可收敛）
- **CoPaw**：#9361（两字确认词注入约 1.4 万字符记忆）；**NanoClaw**：PR #4728（hook 10k 上限 vs 16k 预算，记忆被静默截断）
- 共性诉求：**压缩/召回必须有可恢复失败路径与可观测的注入预算**

**⑤ 凭证/密钥治理**
- **ZeroClaw**：RFC #12422（30 评论）为核心，派生 #12596/#12659/#12690/#12373/#12481/#12482
- **OpenClaw**：#217109（`secrets audit --check` 报告干净但 LaunchAgent 环境文件明文导出 API key）、OpenClaw ID v2
- **Moltis**：PR #1424（keyless streamable-http MCP 示例）
- **PicoClaw**：#3506（删除 key 后确保不再外发）；**IronClaw**：#8182（宿主统一处理 approval + key injection）

**⑥ 记忆层可替换与可观测**
- **Hermes**：#143379（溯源可重读）；**NanoBot**：#7432（可选 Hindsight 记忆后端）；**ZeroClaw**：PR #13587（PostgreSQL pgvector 混合召回）、#12807（MariaDB 后端）、#3672（变更历史）；**CoPaw**：PR #8472（reranker 模型中心，XXXL 挂 2 个月）

**⑦ 第三方 provider / 搜索后端收录**
- **PicoClaw** #3484（AI/ML API）、#3506（Context.dev）；**IronClaw** #8182（Context.dev 原生搜索）；**Moltis** PR #1358（Context.dev，滞留 12 天）；**CoPaw** #9328（ChatGPT 订阅提示缓存）；**ZeroClaw** #13592（AIGROW）、#13593（Gainflow）；**NanoBot** #7502（TinyFish）
- 信号：**搜索/模型后端的"聚合商长尾"正在形成标准化的接入规范需求**，且用户开始要求"可撤销、可观测"（#3506）

---

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构关键差异 |
|---|---|---|---|
| **OpenClaw** | 通用个人 AI 助手平台；Gateway 多 agent 多渠道；Side Chat；ClawHub 插件生态 | 生产化个人/小团队，重度用户（35 agent、284MB 状态库） | Gateway 单实例 + per-agent SQLite + 双发布通道（extended-stable/beta）+ OpenClaw ID 身份体系 |
| **NanoBot** | 学术孵化（HKUDS）；WebUI 与终端宿主并重 | 研究者/开发者，追求可读代码与 WebUI 体验 | Dream 压缩 + 文件式记忆；skills.sh 生态；正在引入桌面原生宿主（#7550） |
| **Hermes Agent** | Desktop-first；技能系统 + file-mutation verifier；cron/kanban 任务调度 | 个体开发者到小型团队，重视客户端体验 | canary 发布通道；插件热重载；子代理 prompt-cache 组调度；awareness 每日预算提案 |
| **PicoClaw** | 轻量 Go 渠道网关；WhatsApp/Telegram 通道 | 硬件/嵌入式与轻量部署 | Go 实现；`restrict_to_workspace` 为默认安全开关；维护投入明显不足 |
| **NanoClaw** | 容器化 agent runtime 宿主；版本化镜像 | 需要隔离运行时的用户 | 镜像 + agent-runner 架构；批量升级 Claude Code/Codex/OpenCode/Cursor SDK；hook 输出受平台 10k 上限约束 |
| **IronClaw** | 扩展系统 + Exa 搜索 | 早期探索 | 原生工具 vs MCP 双路径选择尚未定 |
| **LobsterAI** | 自动化智能体；多 IM 渠道（8 平台）交付；定时任务回投；WYSIWYG Markdown；多端团队登录 | 团队/组织化使用（iOS/Android/HarmonyOS 团队登录） | DeepSeek Harness 运行时（0.3.0-rc.4）+ 版本化运行时补丁目录；跨智能体委派 projection/handoff |
| **Moltis** | Rust 个人助手；跨助手会话导入；MCP 生态 | 追求性能与迁移便利的开发者 | Rust + Clippy 缓存 CI；成员制/ACP 编码智能体 support；保守 opt-in 特性策略 |
| **CoPaw** | AgentScope 生态；Console + 插件主题扩展点；技能池 | 规模化多 agent 部署用户（数个月生产运行） | QwenPaw 数据源；Mission worker 隔离；reranker 模型中心；Relay/DPoP 远程访问 |
| **ZeroClaw** | 凭证作用域治理；Remote Files；可审计记忆 | 安全敏感的生产/企业用户 | 运营者托管凭证（OpenBao、1Password、Azure/AWS/GCP Secret Manager）；多记忆后端（SQLite/PG+pgvector/MariaDB）；v1.0.0 路线图 tracker |

**三类架构分野**：① **Gateway 中心**（OpenClaw、ZeroClaw、PicoClaw、NanoClaw）——服务端状态、多通道适配；② **Desktop 中心**（Hermes、LobsterAI、Moltis）——本地优先、原生宿主，但 Hermes/NanoBot 又各自出现"引入原生桌面宿主"的逆流；③ **控制台/Web 中心**（CoPaw、NanoBot）——WebUI 为一等公民。值得注意的是 Hermes 明确定义自己是"个人助理主动性"方向的探索者（awareness + 每日预算），OpenClaw 则把身份与远程访问作为增长杠杆（OpenClaw ID v2 + recovery kit）。

---

## 6. 社区热度与成熟度

**分层（按当日吞吐与治理状态）**：

| 层级 | 项目 | 阶段特征 |
|---|---|---|
| **平台级（高吞吐 + 治理债）** | OpenClaw | 500/500 条吞吐，已有 LTS/beta 通道与标签体系；**瓶颈在 review 容量**（289 待合并）与发布校验缺口 |
| **快速迭代（高吞吐）** | Hermes Agent、ZeroClaw、CoPaw | 50/50、34/50、32/50 量级；Issue 与 PR 双向活跃，功能增量与缺陷治理并行 |
| **发版收敛（质量巩固）** | NanoClaw、LobsterAI | PR 合并占比极高（LobsterAI 18/19、NanoClaw 6/15），当日以版本冻结与回归测试补充为主 |
| **活跃但低吞吐** | NanoBot、Moltis | 社区输入与贡献者都在，但 XL PR 长期 conflict/滞留（NanoBot 6/10 积压在 conflict；Moltis #1358 滞留 12 天） |
| **中低 / 待激活** | PicoClaw | 合并吞吐 0，8/9 Issue 被 stale，CVE 级修复（#3500）待合并 8 天 |
| **低 / 静默** | IronClaw、NullClaw、TinyClaw、ZeptoClaw | IronClaw 单日 1 Issue 无代码前进；其余完全无活动 |

**迭代 vs 巩固的判断依据**：

- **仍在快速迭代**：CoPaw（新增能力多而稳定性问题也暴增，27 条新开 Issue 中 P0 三条指向同一 Relay 故障）、ZeroClaw（凭证作用域 RFC 派生 5+ 在飞 PR，路线图 tracker 活跃）、Hermes（技能缓存三条 ci-reviewed PR、插件热重载、子代理缓存组调度）。
- **处于质量巩固**：LobsterAI（18/19 合并，内容以 Windows 进程数、光标、移动端横幅、流式重试分类、回归测试补充为主）、NanoClaw（批量升级 runtime + 镜像加固 + 依赖更新，发版前清理）、OpenClaw 当日关闭面（数据完整性/认证策略/schema 一致性/CLI runner/插件信任/平台对齐"补漏 + 一致性"六方向，未见新核心能力大规模落地）。

**跨项目的共同成熟度短板**：Issue↔PR 显式关联在**全部**项目中缺失（NanoBot、PicoClaw、Hermes 均在报告中明确标注无法判断是否有 fix PR）；👍 表达在 NanoClaw、LobsterAI、PicoClaw、Moltis **全为 0**，社区互动信号薄弱；Moltis Issues 零更新，提示反馈渠道可能已迁移到仓库外。

---

## 7. 值得关注的趋势信号

**① "声明式安全"正在成为主流失败模式**
PicoClaw 三份独立报告（#3479/#3480/#3492）与 NanoBot 四份（#7510–#7515）从不同角度描述同一件事：**配置项写着"限制"，实际只约束了部分调用路径**。NanoBot 的双向缺口（默认 `false` 时 deny 不检查 + 开启后仍被 `exec_session`/`run_cli_app`/`send_message`/`AGENTS.md` 绕过）与 ZeroClaw PR #12399（peer-group ignore 被后续 grant 覆盖）指向同一根因。**建议**：面向 agent 的权限系统需要单一的、可被矩阵化测试的校验层；PicoClaw 建议者提出的"防护覆盖矩阵"（路径 × 工具 × 配置）值得作为通用实践模板。

**② 产品主动引导"自我修改"，但缺少审计与回滚**
ZeroClaw #3672 提供了一个尖锐证据：workspace 模板明写 *"This file is yours to evolve"*、`AGENTS.md` 要求行为变更立即写盘，却无 diff/回滚；同日 #13308 又是 `memory clear` 跨 agent 误删。**当 agent 被设计为自我改写记忆与配置时，变更历史与隔离删除不再是锦上添花，而是正确性前提**。OpenClaw 的 #181791（owner-native 执行溯源）是同一诉求的另一表述。

**③ "静默成功"比"明确失败"更致命**
本日多个项目的用户不满都指向"无报错但行为错误"：ZeroClaw #13493（确认"已设置"却无投递目的地）、#12607（记忆存错但无告警）、OpenClaw #207486（能力被拒仍报 ok）、#218094（`no_change` 被判失败）、#211516（审批静默过期）、NanoClaw #4728（记忆被静默截断为 2KB 预览）。**对 agent 开发者**：可观测性与失败语义的优先级应高于功能数量，因为 agent 的自主性放大了静默失败半径。

**④ 会话与上下文在"迁移、续聊、取消"三类边界上最脆弱**
证据横跨全部活跃项目：续聊丢 workspace 指令（NanoBot #7520）、`/new` 后被旧回调打断（#7519）、重启后 agent degraded（OpenClaw #190307）、handoff 后 Goal 失延续性（#192988）、后台通知打错会话（CoPaw #9412）、定时任务旁存消息误触发（NanoClaw #4721）、转录超预算锁死会话（NanoBot #7544）。**"会话代际"需要成为一等建模概念**；跨助手会话导入成为正式能力的项目（Moltis #1418、CoPaw #9401 的多 agent 部署反馈）会更早暴露这个问题。

**⑤ 上下文预算需要有配额与可观测性，而非事后截断**
CoPaw #9361 给出量化证据（两字确认词 → 约 1.4 万字符无关记忆）、Hermes #143379 以 147 评论断层领先但标 P4、NanoClaw #4728 揭示平台契约（10k）与内部预算（16k）不一致导致静默降级。**趋势**：记忆召回会向"触发门槛 + 注入预算 + reranker 排序"三段式收敛（CoPaw PR #8472、ZeroClaw PR #13587 pgvector 混合召回），embedding 级排序将成为标配而非可选。

**⑥ 凭证治理从"字符串"走向"运营者授权作用域"**
ZeroClaw RFC #12422（30 评论，38 天未见定论）已派生 5+ XL PR 与多 vault 后端（OpenBao、1Password Connect、Azure/AWS/GCP Secret Manager）；OpenClaw 以 OpenClaw ID v2 走身份路线；IronClaw #8182 与 PicoClaw #3506 要求宿主统一处理 approval 与 key injection，并要求"删 key 即停外发"。**结论**：凭证是下一个明确的架构分层点，也是当前最大的决策瓶颈之一（ZeroClaw 明示"不决则整条链无法合并"）。

**⑦ 跨平台假设是稳定 bug 的高产来源**
macOS NFD 韩文文件名判非法（Hermes #174360）、Windows profile 删除 `WinError 32` + `plugin_host_child` 跨重启存活（#159497）、Linux Wayland+AMD iGPU 打字延迟随渲染量线性增长（#168183）、iPhone Safari backdrop-filter 竖缝（NanoBot #7549）、Cloudflare 拦截经网关出站请求（NanoClaw #4729）、Windows 进程数 `LobsterAI (14)` 源自 OpenClaw 时期 stdio MCP 转发脚本（LobsterAI #3503）。**Windows、移动端、NFC/UTF-8 规范化、出网指纹是四类必测维度**。

**⑧ 多 agent 与大规模部署已进入主流使用场景，辨识与可解释性成新需求**
OpenClaw 35 agent/284MB、CoPaw 用户"多 Agent 协作数月"一次提交 26 条反馈（#9401）、ZeroClaw PR #13594（多 agent 标签全是同一图标）、OpenClaw #229048（Control UI 区分同名 agent）、Hermes #137287（会话转录错序）。**多 agent 环境下的可辨识性、并发隔离与上下文归属**将从"进阶需求"变为"基础能力"。

**⑨ 插件/技能供应链风险已实际触发**
NanoBot #7509（skills.sh 针对 Windows/WSL 的恶意仿冒技能）、CoPaw #9179（防伪装 prompt injection 与远程 payload 脚本）、OpenClaw #230506（把插件与 CLI 依赖审阅安装合并为一次流程）、#164811（provenance 误报）。**建议**：技能市场需要来源校验 + 安装前审阅 + 权限声明三件套，OpenClaw 的 provenance 机制与 NanoBot 的人工核查提示是当下可参考的最小基线。

**⑩ 团队与远程托管是增长中的使用模式，但带来新的成本面**
Hermes PR #174720（远程后端下子代理委派触发整棵侧栏重载的带宽放大）、LobsterAI 团队登录（iOS/Android/HarmonyOS）、CoPaw Relay/DPoP 远程访问故障三连（#9366/#9362/#9327，其中两条带 👍、用户已自行完成 OAuth/DPoP/代理排查）、Hermes awareness 提案的每日预算与计费耦合（#165747）。**远程访问与多端同步会在解决可用性之后迅速变成带宽、鉴权与计费三个新问题**。

---

## 给技术决策者的三条可操作建议

1. **权限模型先做矩阵，再写代码**——PicoClaw/NanoBot/ZeroClaw/Moltis/CoPaw 五家的当日证据已充分说明"逐路径补洞"是无效策略；先产出"路径 × 工具 × 配置"覆盖矩阵，再统一收敛到单一校验层。
2. **把升级与迁移当作正式功能而非附带工作**——OpenClaw（schema 未校验）、NanoClaw（package.json 冲突）、CoPaw（容器清空依赖）、Moltis（把导入做成 feature）四家的对比给出了正反两面答案。
3. **review 带宽是当前生态最稀缺资源**——OpenClaw 289 待合并、ZeroClaw 46、NanoBot 6/10 积压在 conflict、PicoClaw 合并吞吐为 0。以标签体系（`queueable-fix`、`needs-live-repro`、`size:XL`）与分批主题 rebase 控制队列增速，比继续提高产出量更能改善项目健康度。

> 数据口径说明：本报告仅基于 2026-12-22 所提供各项目 GitHub 概览与摘要；Issue↔PR 显式关联在各项目数据中普遍缺失，PR 评论数多为 `undefined`，PicoClaw/Hermes/LobsterAI 部分摘要被截断，涉及"是否已有 fix PR"的判断均已在原报告中标注不确定性。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报（2026-12-22）

> 数据来源：HKUDS/nanobot 过去 24 小时 GitHub 活动。Issues 更新 20 条（新开/活跃 12，已关闭 8）；PR 更新 60 条（待合并 30，已合并/关闭 30）；新版本发布 0 个。

## 1. 今日速览

- 项目保持高频活动：24 小时内 80 条 Issue/PR 状态更新，合并/关闭与待处理各占 PR 的一半，属于典型的开发迭代高峰日。
- 当日最集中的议题是**权限/沙箱边界**：多个由同一作者提出的 Issue 指向 `restrictToWorkspace` 与在途的安全加固 PR #7140 之间的缺口，说明这是一个正在被追踪的系统性问题。
- WebUI 侧出现一批前端性能与可用性修复（上下文图的键盘可达性、500 节点渲染主线程任务、测试稳定性），并有关闭的重型功能 PR（Dream 运行记录只读视图、共享项目终端）。
- 当天唯一突出的新风险是 **skills.sh 恶意仿冒技能安全通告**（#7509），需要用户侧警惕。
- 整体健康度评估：**活跃且响应及时**（8 条 Issue 在当日关闭），但尚有大体量长期 PR 处于 conflict 状态，合并队列的整合压力持续累积。

## 2. 版本发布

今日无新版本发布，故无更新内容、破坏性变更或迁移注意事项可汇报。

## 3. 项目进展

今日关闭/合并的 PR 集中在 WebUI 视图层与交互质量，代表项目在「可用性打磨」上向前推进：

- **[PR #5112](https://github.com/HKUDS/nanobot/pull/5112)（已关闭，conflict，自 2026-07-27 挂起）** — `feat(webui): expose Dream runs as read-only sessions`。把 Dream 运行以独立的、本地化的、只读、可折叠会话组展示，并支持记录/回放 Dream 推理、工具调用、文件编辑、流式输出与文件预览。这是挂近 5 个月的大型功能，关闭状态值得维护者确认是否为合并还是放弃。
- **[PR #5253](https://github.com/HKUDS/nanobot/pull/5253)（已关闭，自 2026-08-05 挂起）** — `feat(webui): add shared interactive project terminal`。新增项目作用域、WebUI 与 agent 共享的持久 PTY（POSIX PTY 或 Windows ConPTY），配套惰性加载、可调整大小的 xterm.js 停靠面板，支持人工输入、有界回放、重连、重启与显式终止。
- **[PR #7548](https://github.com/HKUDS/nanobot/pull/7548)（已关闭）** — 修复上下文图节点详情在平移后落到可视区之外的问题，并处理紧随 Enter 的 Escape 误关侧栏。
- **[PR #7547](https://github.com/HKUDS/nanobot/pull/7547)（已关闭）** — 性能修复：main 分支的 500 节点检查出现 170 ms 主线程任务，本次把键盘控制跨帧挂载以削减单次任务峰值。
- **[PR #7546](https://github.com/HKUDS/nanobot/pull/7546)（已关闭）** — 测试稳定性：等待停止按钮恢复精确的 idle 颜色（避免采样到过渡色作基线），并使用非 ASCII 头部校验。
- 同时关闭的 Issues 表明以下问题已处理：[#7293](https://github.com/HKUDS/nanobot/issues/7293) 与 [#7512](https://github.com/HKUDS/nanobot/issues/7512) 的 exec 拒绝/允许列表仅在 `restrictToWorkspace` 为真时生效；[#7516](https://github.com/HKUDS/nanobot/issues/7516) `AgentWorkflow` handoff 的越权执行链路；[#7518](https://github.com/HKUDS/nanobot/issues/7518)、[#7374](https://github.com/HKUDS/nanobot/issues/7374)、[#7372](https://github.com/HKUDS/nanobot/issues/7372) 的同名入站附件覆盖；[#7493](https://github.com/HKUDS/nanobot/issues/7493) 未确认的定时投递被误标为终态 `unknown`；[#7502](https://github.com/HKUDS/nanobot/issues/7502) TinyFish 作为 `web_search` 提供方的请求。

> 说明：以上 Issue 只是状态变更为 CLOSED，数据未提供对应修复 PR 链接，不能推断具体实现方式。

## 4. 社区热点

今日评论数普遍为 0–2，没有爆发性讨论；以下是相对活跃的条目及背后诉求：

- **[Issue #7544](https://github.com/HKUDS/nanobot/issues/7544)（2 条评论，OPEN）** — `Compaction cannot shrink an oversized transcript`：当会话转录在摘要运行**之前**就已超出模型输入预算时，归档请求报 `ArchiveError: Archive request exceeds the input budget`，导致每轮重复失败并「锁死」会话（0.5.0 与 0.5.1 均复现）。诉求：压缩机制需要能处理已在预算之外的历史，并具备可恢复的失败路径，而不是让会话不可用。
- **[Issue #7549](https://github.com/HKUDS/nanobot/issues/7549)（2 条评论，OPEN）** — iPhone Safari 深色模式下 WebUI 玻璃背景出现竖直分界，图标列后方正文清晰、「更多」菜单顶部第一项露出被横向截断的背景文字。诉求：移动端 WebUI 的 backdrop-filter 层级/合成在 iOS Safari 上需要专门适配。
- **[Issue #7475](https://github.com/HKUDS/nanobot/issues/7475)（2 条评论，OPEN）** — Telegram 自动话题标题 `generate_topic_title` 复用当前对话模型：既浪费（标题只是轻量摘要），在 thinking 模型上也不稳定。诉求：允许为标题生成单独指定模型预设。
- **[Issue #7432](https://github.com/HKUDS/nanobot/issues/7432)（2 条评论，OPEN）** — 请求支持可选的 Hindsight 记忆后端（MIT 开源、可自托管或云服务），因为当前 nanobot 记忆是文件式（含 Dream 压缩）。诉求：记忆层可插拔。
- **[Issue #7520](https://github.com/HKUDS/nanobot/issues/7520)（1 条评论，OPEN）** — 通过 `bot.sessions.ingest()` 导入转录并续聊（Anthropic 兼容 API）时，出站请求沿用旧 system message，丢失当前 workspace 指令。属于会话迁移场景的正确性问题。
- **[Issue #7519](https://github.com/HKUDS/nanobot/issues/7519)（1 条评论，OPEN）** — 在 `send_session_message` 等待回复期间执行 `/new`，旧超时通知会落入新会话并触发新一轮。诉求：超时/异步回调必须按会话代际隔离。
- **[Issue #7509](https://github.com/HKUDS/nanobot/issues/7509)（0 评论但影响面大，OPEN）** — 安全通告：skills.sh 上存在针对 Windows 与 WSL 的恶意仿冒技能，提醒用户在让 agent 执行任何安装或诊断脚本前核查来源、暂停未审阅的安装。这是本日唯一涉及用户端安全风险的通告。

PR 侧评论数在提供的数据中未给出（`undefined`），故不做排名解读。

## 5. Bug 与稳定性

按严重程度（高 → 低）排列，并标注是否有已知 fix PR。**数据中未提供 Issue 与 PR 的显式关联**，因此除特别说明外均无法确认已有 fix PR。

**高严重度（会话不可用 / 越权）**

1. **[#7544](https://github.com/HKUDS/nanobot/issues/7544)（OPEN）** — 转录已超输入预算时 compaction 无法收敛，`ArchiveError` 每轮重复，会话被「锁死」，影响 0.5.0/0.5.1。**未见直接 fix PR**。建议最高优先级。
2. **[#7510](https://github.com/HKUDS/nanobot/issues/7510)（OPEN）** — Restricted WebUI 会话可调用 `send_session_message` 向任意其他会话投递用户消息，从而驱动 Full 权限会话。**相关在途 PR：[#7140](https://github.com/HKUDS/nanobot/pull/7140)（安全边界加固，OPEN，12 项已核实发现）**，但是否覆盖本项未标明。
3. **[#7515](https://github.com/HKUDS/nanobot/issues/7515)（OPEN）** — Restricted WebUI 会话可改写默认项目（即 agent workspace）中的 `AGENTS.md`，导致下一个 Full 会话按被改写的指令在 workspace 外写入。**相关在途 PR：#7140**。
4. **[#7514](https://github.com/HKUDS/nanobot/issues/7514)（OPEN）** — 即使 `tools.restrictToWorkspace: true`，`exec` 会拒绝越界路径，但 `exec_session` 把 `input` 写入临时脚本执行，从而绕过限制。**相关在途 PR：#7140**。
5. **[#7511](https://github.com/HKUDS/nanobot/issues/7511)（OPEN）** — `run_cli_app` 在开启工作区限制时只校验 `working_dir`，模型选择的 `args` 未经检查即传给程序，可读写工作区外文件。**相关在途 PR：#7140**。
6. **[#7509](https://github.com/HKUDS/nanobot/issues/7509)（OPEN）** — 技能市场/skills.sh 恶意仿冒技能安全通告，面向 Windows 与 WSL 用户。

**中严重度（功能错误、数据正确性）**

7. **[#7520](https://github.com/HKUDS/nanobot/issues/7520)（OPEN）** — 导入转录后续聊时使用旧 system message，丢弃当前 workspace 指令（Anthropic 兼容 API）。
8. **[#7545](https://github.com/HKUDS/nanobot/issues/7545)（OPEN）** — `build_provider_snapshot()` 对主预设与**所有** fallback 预设取 `min()`，一个从未使用的 fallback 会缩小活动上下文窗口（0.5.1）。
9. **[#7519](https://github.com/HKUDS/nanobot/issues/7519)（OPEN）** — `/new` 之后旧的 `send_session_message` 超时通知在新会话中触发新一轮，存在跨会话状态泄漏。
10. **[#7549](https://github.com/HKUDS/nanobot/issues/7549)（OPEN）** — iPhone Safari 深色模式 WebUI 玻璃背景竖缝、底层文字局部透出。

**低严重度 / 已关闭（今日已收敛）**

11. **[#7293](https://github.com/HKUDS/nanobot/issues/7293)（CLOSED）**、**[#7512](https://github.com/HKUDS/nanobot/issues/7512)（CLOSED）** — exec 的 deny/allow 列表与内置危险命令模式仅在 `restrictToWorkspace: true` 时生效；默认 `false` 时不检查。安全性被动失效，但已关闭。
12. **[#7516](https://github.com/HKUDS/nanobot/issues/7516)（CLOSED，0.14.26）** — `AgentWorkflow` handoff 后，无 shell 工具的 agent 可借助共享内存中其他 agent 读取的工具结果，间接让有 shell 的 agent 执行命令。越权链条，已关闭。
13. **[#7518](https://github.com/HKUDS/nanobot/issues/7518)（CLOSED）**、**[#7374](https://github.com/HKUDS/nanobot/issues/7374)（CLOSED）**、**[#7372](https://github.com/HKUDS/nanobot/issues/7372)（CLOSED）** — WeCom / Feishu / Weixin / NapCat 入站附件按发送方文件名直接写入 `media_dir / <filename>`，同名附件后到者覆盖前者，导致两条消息都指向较新版本。跨渠道一致性问题，已关闭。
14. **[#7493](https://github.com/HKUDS/nanobot/issues/7493)（CLOSED）** — `ChannelManager._send_scheduled()` 对任意异常都把投递标为 `unknown`，而 `unknown` 是终态且不会重试，导致未确认的定时发送被丢弃（作者称 patch 已可用）。

**需注意的一致性信号**：exec 相关限制在「`restrictToWorkspace=false` 时全部失效」（已关闭的 #7293/#7512）与「`restrictToWorkspace=true` 时仍被 `exec_session`/`run_cli_app`/`send_session_message`/`AGENTS.md` 绕过」（仍 OPEN 的 #7510/#7511/#7514/#7515）同时出现，说明执行权限模型在两个方向上都有缺口，建议统一收敛到一处校验层。

## 6. 功能请求与路线图信号

| 请求 | 状态 | 关联 PR / 判断 |
|---|---|---|
| **[#7432](https://github.com/HKUDS/nanobot/issues/7432) 可选 Hindsight 记忆后端** | OPEN，作者自荐开源实现（MIT，可自托管/云） | 与 #[5112](https://github.com/HKUDS/nanobot/pull/5112) 的 Dream 运行可视化同属「记忆可观测/可替换」方向；无对应 PR，属中期候选，取决于是否接受可插拔记忆接口 |
| **[#7475](https://github.com/HKUDS/nanobot/issues/7475) 自动话题标题可指定模型预设** | OPEN | 改动面小（复用现有 modelPresets 机制），#[6240](https://github.com/HKUDS/nanobot/pull/6240)（`modelPresets.<name>.description`）说明预设元数据体系正在扩展，短期落地可能性较高 |
| **[#7502](https://github.com/HKUDS/nanobot/issues/7502) 新增 TinyFish 作为 `web_search` 提供方** | CLOSED | 已有 Brave/Tavily/Exa/Serper 等多提供方架构，属低风险增量接入；来源 PR 未在数据中出现 |
| **[#7549](https://github.com/HKUDS/nanobot/issues/7549) iPhone Safari 玻璃背景渲染** | OPEN | 属 WebUI 兼容性修复而非新功能，与 #[7548](https://github.com/HKUDS/nanobot/pull/7548)、#[7546](https://github.com/HKUDS/nanobot/pull/7546) 的移动端/UI 打磨节奏一致 |

其他在途能力信号（尚无对应 Issue，仅由 PR 体现）：桌面端原生宿主（**[#7550](https://github.com/HKUDS/nanobot/pull/7550)**，macOS/Windows/Linux，OPEN）、多模态音视频输入（**[#3924](https://github.com/HKUDS/nanobot/pull/3924)**，OPEN）、MCP SDK v2 迁移评估（**[#5180](https://github.com/HKUDS/nanobot/pull/5180)**，OPEN）、跨设备未读同步（**[#6481](https://github.com/HKUDS/nanobot/pull/6481)**，OPEN）。

## 7. 用户反馈摘要

**痛点**

- **长会话失控**：用户最强烈的反馈来自 #7544——一旦转录超出上下文预算，压缩就永久失败并「bricks the session」，且 0.5.0 与 0.5.1 行为相同，说明是持续性回归而非偶发。
- **安全模型「默认即关闭」令人困惑**：多条反馈指出开启 `restrictToWorkspace` 反而成为唯一门槛，默认 `false` 时拒绝列表完全不检查（#7293、#7512），而开启后又能被同级工具绕过（#7510、#7511、#7514、#7515）。用户明确期望的是「显式设置的规则总是生效」。
- **多名字冲突的数据丢失**：多条渠道（WeCom、Feishu、Weixin、NapCat）在同一批 Issue 中被报告同名附件互相覆盖，用户场景是「先后发同一份报表的新旧两版做对比」——这是真实的对比工作流而非边缘用例（#7374、#7372、#7518）。
- **异步状态跨会话泄漏**：`/new` 后被旧超时通知打断（#7519），以及导入转录后 workspace 指令丢失（#7520），共同体现「会话边界」在续聊与取消场景下不够硬。

**使用场景（来自 Issue 描述）**

- 深色模式下的移动端（iPhone Safari）WebUI 日常使用（#7549）。
- Telegram 场景下的自动话题标题组织（#7475），用户会在 thinking 模型上运行。
- 通过 Anthropic 兼容 API 迁移/导入已有转录（#7520）。
- 服务台型助手在 `send_session_message` 长请求中被打断并重开会话（#7519）。
- 通过技能市场安装第三方技能，并执行其安装/诊断脚本（#7509 提示此处存在供应链风险）。

**满意/不满意**

- 满意信号：今日 8 条 Issue 关闭，用户提交的多条均带完整复现步骤与版本号（0.5.1、0.14.26、0.4.2、commit a46217fb），社区协作质量较高；用户提到「patch available」（#7493），说明有用户愿意直接贡献修复。
- 不满意信号：请求普遍缺少维护者可见的关闭/关联 PR 反馈路径（数据中未出现 Issue↔PR 关联）；多条 Issue 停留在 0–2 条评论，用户难以判断是否被采纳。

## 8. 待处理积压

长期未响应、建议维护者优先处理的条目（按挂起时长）：

- **[PR #2684](https://github.com/HKUDS/nanobot/pull/2684)（OPEN，conflict，自 2026-03-31，约 9 个月）** — `feat(exec): command_wrapper for sandbox support`。为 `tools.exec.commandWrapper` 增加沙箱包装模板（`{command}`/`{cwd}` 占位符），安全守卫在包装前运行。与今日的沙箱/权限议题高度相关，长期 conflict 状态阻碍其发挥作用。
- **[PR #3924](https://github.com/HKUDS/nanobot/pull/3924)（OPEN，conflict，自 2026-05-20，约 7 个月）** — `feat(multimodal): re-implement audio/video support on main`，在 FSM 重构后的 main 上重实现通用多模态（原生音频/视频输入 + 魔数识别）。体量大、长期冲突，需要维护者明确取舍或拆分。
- **[PR #5180](https://github.com/HKUDS/nanobot/pull/5180)（OPEN，conflict，自 2026-07-30，约 5 个月）** — MCP SDK v2 最小可行迁移的**评估用 Draft**，用于判断真实代码成本与运行时收益。属于需要决策的评估项，容易被遗忘。
- **[PR #6268](https://github.com/HKUDS/nanobot/pull/6268)（OPEN，自 2026-10-17）** — `refactor(tools): bind media read roots at construction`，去掉媒体读取对进程级全局配置的依赖，改为构造期捕获 `media_root` 并经 `ToolContext` 共享。与 #6271、#6267 同属一组「去全局状态」重构。
- **[PR #6267](https://github.com/HKUDS/nanobot/pull/6267)（OPEN，conflict，自 2026-10-17）** — `refactor(plugins): bind approval and activation to an instance owner`，把插件审批存储从进程全局配置选择器改为绑定实例 home 与 workspace。
- **[PR #6271](https://github.com/HKUDS/nanobot/pull/6271)（OPEN，conflict，自 2026-10-17）** — `refactor(settings): let the config store own read-modify-write transactions`，把设置写入的读-改-写事务收归 `WebUISettingsConfig`，避免回调中二次加载/保存与文件锁嵌套。
- **[PR #6481](https://github.com/HKUDS/nanobot/pull/6481)（OPEN，conflict，自 2026-10-26）** — `feat(webui): sync unread activity across devices`，把已读进度存到 Gateway，解决「在一个设备完成后活动指示仍留在该浏览器」的问题（关联 Linear NAN-367）。
- **[PR #6240](https://github.com/HKUDS/nanobot/pull/6240)（OPEN，conflict，自 2026-10-16）** — `feat(models): add preset usage descriptions`，为模型预设增加可选 `description` 元数据（持久化、不改生成设置、不进系统 prompt、不触发路由）。
- **[PR #7140](https://github.com/HKUDS/nanobot/pull/7140)（OPEN，自 2026-12-11）** — `fix(security): harden workspace, symlink, shell, and sandbox boundaries`，修复 12 项经对抗性审计核实的工作区/符号链接/shell/沙箱边界问题，每项均有回归测试。**建议与今日 4 个 OPEN 的越权 Issue（#7510/#7511/#7514/#7515）合并评估**，它是当前最可能一次性收敛这些问题的工作。
- **[PR #7550](https://github.com/HKUDS/nanobot/pull/7550)（OPEN，2026-12-22）** — `feat(desktop): bring native macOS, Windows and Linux hosts into nanobot`，把原生宿主移入 `desktop/`，理由是 Windows 标题栏修复可能同时涉及原生窗口与 WebUI 工具栏。属新增方向，需维护者确认归属与路线图位置。

**积压风险提示**：上述 10 条中 6 条标记 `conflict`，且多条自 10 月中旬起无变化（#6240、#6267、#6268、#6271 同日提交），存在「同作者多分支并行、互相冲突」的结构性阻塞。建议维护者按主题（权限/沙箱、去全局状态重构、WebUI 多设备）分批 rebase 或关闭，避免 60 条 PR 的高流量把关键工作淹没。

---

*注：本日报仅基于所提供的 GitHub 概览数据与 20 条 Issue、15 条 PR 摘要生成。PR 评论数在原始数据中为 `undefined`，故未作评论活跃度排名；Issue 与 PR 之间无显式关联字段，凡涉及「是否已有 fix PR」的判断均已标注为推断。*

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目日报 — 2026-12-22

> 数据来源：GitHub NousResearch/hermes-agent 过去 24 小时动态。Issue 与 PR 的评论数在部分条目中未提供（PR 列表评论数为 `undefined`），本报告不作推测。

---

## 1. 今日速览

今日项目保持高位活跃：Issue 更新 50 条（新开/活跃 36，已关闭 14）、PR 更新 50 条（待合并 30，已合并/关闭 20），并有 1 个 canary 版本发布。议题重心明显集中在 **Desktop/Webapp 客户端稳定性与性能**（会话转录错乱、输入延迟、非 UTF-8 文件保存损坏、字体回退）、**技能（skills）系统缓存/可见性**（多条 `ci-reviewed` PR）以及 **file-mutation verifier 系列缺陷的集中收尾**（今日关闭 4 条相关 Issue）。长期 RFC #143379（文档链网络与压缩治理）以 147 条评论继续占据讨论榜首，说明社区对"长会话记忆与压缩"这一架构问题的关注度远超单点 bug。整体判断：**活跃度强，PR 侧以修复与性能优化为主，路线图侧则仍处于 RFC 讨论阶段**。

---

## 2. 版本发布

**canary.20261222T064612Z-v1.0.8**（发布日期 2026-12-22，发布说明为 `Hermes Agent v1.0.8+canary.20261222T064612Z`）

- 该发布为 **canary 通道**版本，发布说明正文仅包含构建产物表格占位符（`HERMES_BUILDS_TABLE`）与下载区。
- 可确认的下载信息：**Hermes Desktop / macOS / Apple Silicon (M-series) → DMG**，链接指向 `hermes-assets.nousrese...`（原文在此处被截断，未给出完整 URL）。
- **更新内容清单、破坏性变更、迁移注意事项：提供材料中未包含**，无法确认。作为 canary 构建，建议非 macOS 与其他平台用户等待后续正式发布说明或 changelog 补充后再行升级。

---

## 3. 项目进展（已合并/关闭）

今日 20 条 PR 已合并或关闭、14 条 Issue 已关闭。可确认关闭的重要条目：

| 条目 | 类型 | 进展 |
|---|---|---|
| [#72884](https://github.com/NousResearch/hermes-agent/issues/72884) `file-mutation verifier` 在 `write_file`/`patch` 失败后经 `terminal` 成功改写时误报"未修改" | Bug | **已关闭**，消除一类错误元数据断言的误判路径 |
| [#158952](https://github.com/NousResearch/hermes-agent/issues/158952) verifier 脚注在会话持久化**之后**追加，导致交付回复与存储回复不一致 | Bug | **已关闭**，回复可复现性问题得到处理 |
| [#75772](https://github.com/NousResearch/hermes-agent/issues/75772) `[SILENT]` 静默标记被 verifier 脚注破坏，cron 任务仍被投递 | Bug | **已关闭**，修复 cron 投递抑制失效 |
| [#123868](https://github.com/NousResearch/hermes-agent/issues/123868) verifier 对 skill 编辑无覆盖，失败的 `skill_manage` 调用不进入回合脚注 | Bug/覆盖缺口 | **已关闭**，`FILE_MUTATING_TOOL_NAMES` 硬编码双元素名单的覆盖问题收尾 |
| [#70719](https://github.com/NousResearch/hermes-agent/issues/70719) 缺参 `patch` 调用误触发"过度宣称"横幅（噪声） | Bug | **已关闭**，降低用户可见噪音 |
| [#156129](https://github.com/NousResearch/hermes-agent/issues/156129) Webapp 在浏览器 `localStorage` 写满时中止发送 | Bug | **已关闭**，改动 `hermes.desktop.preparedSubmissions...` 写入失败路径 |
| [#105770](https://github.com/NousResearch/hermes-agent/issues/105770) 待审批的 memory/skills 写入无通知 | 功能请求 | **已关闭（标记 duplicate）**，无独立实现 |
| PR [#96306](https://github.com/NousResearch/hermes-agent/pull/96306) `hermes prompt-size` 改用仅检查式 memory-provider 生命周期，避免 Honcho 建立远程会话/后台 HTTP worker | 修复 | **已关闭**，降低离线测量场景的外部副作用 |
| PR [#174733](https://github.com/NousResearch/hermes-agent/pull/174733) `pnpm run fix` 自动格式化（bot 生成） | 维护 | **已关闭**，CI 未通过或主干前进时自动关闭分支（常规流程） |

**净进展评估**：本日合并/关闭以"**收敛既有缺陷**"为主——尤其 file-mutation verifier 相关的 4 条 long-lived Issue 集中关闭，说明该子系统正在进行一轮清理；但 30 条 PR 仍在待合并，新增修复（非 UTF-8 文件保存、插件后端热重载、技能列表刷新等）尚未落地。

---

## 4. 社区热点

**讨论最活跃（按评论数）：**

1. **[#143379](https://github.com/NousResearch/hermes-agent/issues/143379) — RFC: THE DOC-CHAIN SUBSTRATE'S NETWORK（读取 / 治理 / 压缩）** — 147 条评论，创建 2026-10-23，OPEN，标签含 `type/security`、`tool/file`、`tool/memory`、`area/compression`、`P4`。
   诉求：持久记录应在会话压缩后**保留溯源并可由 agent 重新读取**，而不是让用户重述。评论量断层式领先，说明这是当前最深层的架构共识议题，但 P4 优先级意味着短期不会有实现。
2. **[#148341](https://github.com/NousResearch/hermes-agent/issues/148341) — 移动端 beta 缺少 i18n** — 24 条评论，👍3，P1，`area/i18n`。
   诉求：iOS TestFlight 与 Android 构建为纯英文，设置中无语言入口，而 Desktop 与 Web 面板已有 17 国语言界面；要求对齐多语言能力。
3. **[#137287](https://github.com/NousResearch/hermes-agent/issues/137287) — Desktop 转录在会话中随机重复/错序/丢失消息** — 23 条评论，👍1，P2，`needs-repro`、`sweeper:risk-session-state`。
   诉求：用户消息或助手回复被复制并散落在随机位置，属高风险会话状态类问题，因需复现被长期挂起。
4. **[#171166](https://github.com/NousResearch/hermes-agent/issues/171166) — Android 语音消息以普通文件到达，不经 STT** — 15 条评论，👍4（今日点赞最高之一），P2，`comp/gateway`、`tool/tts`。
   诉求：录制的 `voice-message-<uuid>.m4a`（`audio/mp4`）被网关当作附件处理，语音交互链路断裂。
5. **[#156129](https://github.com/NousResearch/hermes-agent/issues/156129) — Webapp localStorage 满导致发送中止** — 11 条评论，已关闭。
   **[#72884](https://github.com/NousResearch/hermes-agent/issues/72884) — verifier 误报** — 8 条评论，已关闭。

**诉求归纳**：评论热度正从"核心 agent 逻辑"向"**客户端一致性与跨平台功能对齐**"迁移——i18n、语音链路、转录渲染三类问题都属于"同一产品在不同端体验不一致"。

---

## 5. Bug 与稳定性

按严重级别排列（P1 > P2 > P3/P4）。注：材料未提供 Issue 与 PR 的明确对应关系，下表中"fix PR"一栏仅列出**描述内容与该 Bug 直接对应**的 PR，不作因果断言。

**P1**

- **[#148341](https://github.com/NousResearch/hermes-agent/issues/148341) 移动端 i18n 缺失**（OPEN，👍3）。功能缺口而非崩溃，但被定为 P1。
- fix PR：材料中未见对应 PR。

**P2 — 会话状态/数据安全类（风险最高）**

- **[#137287](https://github.com/NousResearch/hermes-agent/issues/137287) Desktop 转录重复/错序/丢失**（OPEN，`needs-repro`，`sweeper:risk-session-state`）。直接威胁会话可读性与信任。
- **[#158952](https://github.com/NousResearch/hermes-agent/issues/158952)**（已关闭）交付回复与持久化回复不一致。
- **[#75772](https://github.com/NousResearch/hermes-agent/issues/75772)**（已关闭）`[SILENT]` 被脚注覆盖导致误投递。
- **[#107899](https://github.com/NousResearch/hermes-agent/issues/107899) 面向客户的消息通道泄漏运维诊断信息**（OPEN，`platform/whatsapp`，`sweeper:risk-message-delivery`）。生产测试单日发现 5 类内部状态（turn-budget、file-mutation verifier、busy ack、provider 错误、home-channel prompt）发送给终端客户——**属信息泄漏与体验双重风险**。
- **[#96306](https://github.com/NousResearch/hermes-agent/pull/96306)**（已关闭）远程会话/后台 worker 意外创建。

**P2 — 客户端数据完整性 / 平台兼容**

- **[#174737](https://github.com/NousResearch/hermes-agent/pull/174737)（今日新提）** 文件预览将所有文件按 UTF-8 解码，Windows-1251 / Latin-1 非 ASCII 字符变 U+FFFD，**保存即破坏原文**。修法：不再按 UTF-8 破坏性保存。**已有 fix PR（待合并）**。
- **[#174360](https://github.com/NousResearch/hermes-agent/issues/174360)**（OPEN，新）连接器下载拒绝非 NFC 规范化文件名（macOS NFD 韩文名）→ `FILE_NOT_ALLOWED`。影响 Slack `DOWNLOAD_SLACK_FILE`。无对应 PR。
- **[#159497](https://github.com/NousResearch/hermes-agent/issues/159497)**（OPEN，Windows）删除 profile 报 `WinError 32`，`plugin_host_child` 未停止并跨重启存活，Desktop 反复重试 DELETE。无对应 PR。
- **[#137991](https://github.com/NousResearch/hermes-agent/issues/137991)**（OPEN）OpenAI 兼容网关 `/v1/models` 含 list/dict 值键时，上下文长度回落至 256K 且模型选择器为空。无对应 PR。
- **[#133898](https://github.com/NousResearch/hermes-agent/pull/133898)**（OPEN，待合并）spill 文件仅按 sanitized `tool_call_id` 命名并直接覆盖，`tool_call_id` 跨回合复用会造成相互覆盖。**已有 fix PR（长期待合并，自 2026-10-06）**。

**P2 — 性能/渲染**

- **[#168183](https://github.com/NousResearch/hermes-agent/issues/168183)**（OPEN）Desktop 输入延迟随**已渲染转录长度**线性增长（Linux/Wayland + AMD iGPU，60 fps）；另 `skin customCSS` 无法到达已连接窗口。无对应 PR。
- **[#169879](https://github.com/NousResearch/hermes-agent/issues/169879)**（OPEN，👍0）Desktop 1.0.3（macOS arm64）重构 shell 卡顿：长会话打字掉帧、聊天/标签/页面切换缓慢、群聊抖动。无对应 PR。
- **[#148425](https://github.com/NousResearch/hermes-agent/issues/148425)**（OPEN）Browser pane 的 `read_preview`/preview 只读顶层 `document.body.innerText`，iframe/frame 页面（e-learning、SCORM、旧 JSP）读为空。无对应 PR。
- **[#174720](https://github.com/NousResearch/hermes-agent/pull/174720)（今日新提）** 消除远程后端下两个高流量侧栏带宽放大源（子代理委派行触发整棵侧栏+项目树重载、重复消息刷新）。**已有 perf PR（待合并）**。

**P2/P3 — 其他**

- **[#174640](https://github.com/NousResearch/hermes-agent/pull/174640)（今日新提）** 侧向请求被 `external_process` provider 一律拒绝，导致 Claude 订阅 provider 下"下一句建议"永不出现。**已有 fix PR（待合并）**。
- **[#169591](https://github.com/NousResearch/hermes-agent/pull/169591)**（OPEN）重构后的设置首页目的地列表遗漏 Voice（`config:voice` 页与搜索项仍在）。**已有 fix PR，自 2026-12-14 仍未合并**。
- **[#73277](https://github.com/NousResearch/hermes-agent/issues/73277)**（OPEN）`hermes kanban reclaim` 在主机关名变更后跳过 worker 终止（`claim_lock` 存 `<hostname>:<pid>`）。无对应 PR。
- **[#126501](https://github.com/NousResearch/hermes-agent/issues/126501)**（OPEN，P3）agent 在改写 `config.yaml` 后**缺少受支持的自重启途径**，生命周期守卫还按文本偶然拦截。
- **[#70719](https://github.com/NousResearch/hermes-agent/issues/70719)**（P3，已关闭）缺参 `patch` 触发噪声横幅。
- **[#174734](https://github.com/NousResearch/hermes-agent/pull/174734)（今日新提）** 自定义聊天字体时 Portal shell 字体回退与字重行为异常（`type.css`、`themes/context.tsx`）。**已有 fix PR（待合并）**。

---

## 6. 功能请求与路线图信号

**已明确推进、可能进入下一版本：**

- **Skills 系统缓存与可见性正确性**——今日 3 条 `ci-reviewed` PR 由 `teknium1` 提交：
  - [#174711](https://github.com/NousResearch/hermes-agent/pull/174711) 无配置文件时不再每次重建默认值，改为构建一次并返回私有副本（调用方无法污染后续读取）。
  - [#174682](https://github.com/NousResearch/hermes-agent/pull/174682) 重启及环境变化后重查 skill 可见性；目录路径按"所列形式"比对，manifest 与 scan 遍历同一路径，并检查临时缺失的额外 root。
  - [#174700](https://github.com/NousResearch/hermes-agent/pull/174700) worker 上下文切换后 30 秒内可能看到旧 skills，现改为返回缓存前复核环境条件。
  这组改动密集且已过 review，**是下一版本最可能落地的技术收益**。
- **插件热重载一致化**——[#174511](https://github.com/NousResearch/hermes-agent/pull/174511)（`ci-reviewed`）：`hermes plugins install --force` / `plugins update` 后 Desktop 与 Webapp 长期继续服务旧 dashboard 后端，现按重启等价路径重载单个插件后端。
- **子代理委派与提示缓存**——[#172002](https://github.com/NousResearch/hermes-agent/pull/172002)（`ci-reviewed`，自 2026-12-17）：批量 prompt-cache 预热时，仅 task 0 可领跑导致未缓存/路由不同的 task 0 拖累整组；改为**每个 cache-sharing 组各自等待自己的首个 child**。
- **Desktop/网关带宽优化**——[#174720](https://github.com/NousResearch/hermes-agent/pull/174720)（今日新提，见上）。

**处于观望/未实现：**

- **[#143379](https://github.com/NousResearch/hermes-agent/issues/143379)** 文档链网络与压缩治理：147 评论但 `P4`，**短期落地概率低**，属长期架构方向。
- **[#165747](https://github.com/NousResearch/hermes-agent/pull/165747)** "awareness"能力：监视邮件/日历/Slack，用便宜模型批量分诊、在**每日预算内**唤醒 agent（`area/billing`、`tool/mcp`，OPEN，自 2026-12-07）。若被接受，将是最接近"个人助理主动性"的路线图信号，但**预算与计费耦合是主要争议面**。
- **[#174719](https://github.com/NousResearch/hermes-agent/pull/174719)** 插件目录将 `hermes-dreaming` 从 3.15.4 固定到 v3.16.1；修复"仅相差一个编码的两个事实（`srv1`/`srv2`、`e5-large`/`e5-small`）被当作同一事实提示合并"。
- **[#148341](https://github.com/NousResearch/hermes-agent/issues/148341)** 移动端 17 语言对齐（P1，👍3）：呼声高但**无对应 PR**，是当前最大功能缺口。
- **[#105770](https://github.com/NousResearch/hermes-agent/issues/105770)** 待审批写入的通知（memory/skills `write_approval`）——被标记 **duplicate** 关闭，说明需求存在但由其他条目承载，**建议维护者确认归属并给出公开去向**。
- **[#126501](https://github.com/NousResearch/hermes-agent/issues/126501)** 提供受支持的优雅自重启 API（P3）。这是社区对"agent 能安全地自我修改配置"的底层诉求。

---

## 7. 用户反馈摘要

**真实痛点**

- **"对话被破坏"是最难容忍的问题**：Desktop 转录重复/错序/丢失（#137287，23 评论）、交付回复与存储回复不一致（#158952）直接冲击用户对会话记录的信任。
- **多端体验割裂**：移动端纯英文、无语言入口（#148341）；Voice 在重构后的设置首页消失（#169591）；Android 语音消息退化为附件而非触发 STT（#171166，👍4）。
- **重构后的 Desktop 被指"变顺不了"**：1.0.3 在 macOS arm64 上长会话打字掉帧、切页缓慢（#169879）；Linux/Wayland + AMD iGPU 上打字延迟随渲染量线性增长（#168183）。性能投诉跨越两个 OS，指向同一渲染路径。
- **编辑即破坏数据的隐性风险**：#174737 用户能打开并保存 Windows-1251/Latin-1 文件，但**保存时文字已被破坏**——这是"看起来能用"的静默数据损坏，值得高优处理。
- **面向客户的部署形态暴露内部信息**：#107899 报告单日发现 5 类运维诊断泄漏至客户 WhatsApp 会话，说明 "customer-facing agent" 已是真实生产用法，而非概念验证。
- **跨平台编码/主机名假设**：macOS NFD 韩文文件名被判非法（#174360）、Windows profile 删除失败（#159497）、hostname 变更导致 reclaim 漏杀 worker（#73277）——三例都源于对平台细节的隐含假设。
- **第三方网关兼容**：#137991 中自定义 OpenAI 兼容网关返回 list/dict 类型键时模型选择器直接空掉，阻碍用户接入自建网关。

**使用场景信号**

- e-learning / SCORM / 旧 JSP 平台借助 Browser pane 阅读（#148425）——用户已在用 agent 代理访问内嵌框架网页。
- Slack 连接器文件下载（#174360）、WhatsApp 客服机器人（#107899）、cron 与 kanban 任务调度（#75772、#73277）均是生产级工作流用法。
- 远程 Hermes 后端 + 子代理并发（#174720）带宽成为瓶颈，说明**团队协作/远程托管**是增长中的使用模式。

**满意度侧**

- 今日 4 条 file-mutation verifier 相关 Issue 集中关闭（#72884、#158952、#75772、#123868、#70719），用户在"元数据误报/噪声横幅"上的长期抱怨得到回应，这是本日最正面的信号。
- 反面：多条 PR 长期挂起（见下），用户可感知的修复延迟。

---

## 8. 待处理积压（提醒维护者关注）

**高影响、长期未合并 PR**

- **[#133898](https://github.com/NousResearch/hermes-agent/pull/133898)**（挂起约 2.5 个月，2026-10-06 创建）：spill 文件同名覆盖导致数据互相破坏。修复已就绪，**建议优先评审**——数据完整性类缺陷不宜长期滞留。
- **[#169591](https://github.com/NousResearch/hermes-agent/pull/169591)**（自 2026-12-14）：Settings 首页恢复 Voice 入口。改动极小、用户可感知，**评审成本低，应尽快合并**。
- **[#165747](https://github.com/NousResearch/hermes-agent/pull/165747)**（自 2026-12-07）：awareness 批量分诊 + 每日预算。涉及计费面，需要明确的架构决策而非拖延；建议维护者给出"接受/拒绝/拆分"结论。
- **[#172002](https://github.com/NousResearch/hermes-agent/pull/172002)**（自 2026-12-17）：子代理 cache 共享组等待策略。

**长期未推进的重要 Issue**

- **[#143379](https://github.com/NousResearch/hermes-agent/issues/143379)**（2026-10-23 创建，147 评论）：RFC 讨论量巨大但 `P4`，**社区投入与优先级不匹配**。建议至少发布一份公开回应或路线图定位，避免讨论沉淀为挫败感。
- **[#137287](https://github.com/NousResearch/hermes-agent/issues/137287)**（2026-10-12 创建，23 评论，`needs-repro`）：会话转录破坏类问题**已 2 个月无复现进展**。建议主动采集诊断信息（可复用 #168183 已定位的"渲染量与延迟相关"线索）或提供插桩构建。
- **[#72884](https://github.com/NousResearch/hermes-agent/issues/72884)** 与 **[#73277](https://github.com/NousResearch/hermes-agent/issues/73277)**（均 2026-07 末创建）：前者今日关闭值得肯定；**#73277（kanban reclaim 漏杀 worker）已近 5 个月无 fix PR**，建议排期。
- **[#123868](https://github.com/NousResearch/hermes-agent/issues/123868)**（2026-09-26 创建，今日关闭）：`FILE_MUTATING_TOOL_NAMES` 硬编码名单是结构性脆弱点，**建议以可扩展注册机制替代硬编码**，否则同类覆盖缺口会复发。
- **[#105770](https://github.com/NousResearch/hermes-agent/issues/105770)**（2026-09-08 创建，今日 duplicate 关闭）：待审批写入的通知需求**需明确归属条目**，避免用户诉求悬空。
- **[#126501](https://github.com/NousResearch/hermes-agent/issues/126501)**（2026-09-28 创建）：agent 缺少受支持的配置变更后自重启途径——这是 agent 自主性的基础能力缺口，长期 P3 值得重新评估。

---

*说明：本报告仅基于所提供的 GitHub 数据生成。发布说明正文、PR 评论数、Issue 与 PR 的显式关联关系在源数据中缺失或截断，上文中相关判断已标注不确定性，未作补全。*

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目日报 · 2026-12-22

> 数据来源：PicoClaw 仓库 Issues / PRs / Releases 更新记录（过去 24 小时）
> 统计口径：Issues 更新 9 条（新开或活跃 8 条，已关闭 1 条）；PR 更新 3 条（待合并 3 条，已合并或关闭 0 条）；新版本发布 0 个。

---

## 1. 今日速览

今日项目无新版本发布、无 PR 合并，活动全部集中在 Issue 讨论与待合并 PR 的维护上：9 条 Issue 中有 8 条被打上 `stale` 标记且集中在 11–12 月初创建，显示这些问题在长期挂起后，刚刚被批量重新触发。讨论热度集中在安全边界类缺陷（工作区隔离、exec 校验、路径校验）与并发稳定性，但相关修复仍未被合并。唯一关闭的是 WhatsApp Business Cloud API 通道需求（#3487）。整体活跃度评估：**中低**。外部参与（新功能提案）仍在持续，但维护侧的合并吞吐为零，仓库健康度上“待审积压”信号强于“推进”信号。

---

## 2. 版本发布

无新版本发布（Releases 列表为空）。

---

## 3. 项目进展

今日 **合并或关闭的 PR：0 条**，项目代码层面未向前推进。PR 侧 3 条全部处于待合并状态（见 §8）。相比之下，Close 侧仅：

- **[#3487] WhatsApp Business Cloud API（Meta 官方）通道** — `CLOSED`，作者 LeonardoDiasRR，创建 2026-12-06，更新 2026-12-21，2 条评论。
  背景：PicoClaw 目前仅有两条非官方 WhatsApp 路径——`pkg/channels/whatsapp`（通用 WebSocket 桥）与 `pkg/channels/whatsapp_native`（whatsmeow，个人号扫码配对），均未使用 Meta 官方接口。
  该 Issue 关闭时未附可见的关闭原因说明，无法确认是“已实现”还是“不采纳”；建议维护者补齐关闭说明以便后续检索。

---

## 4. 社区热点

按评论数与更新时间排序：

| 排名 | 条目 | 评论 | 状态 | 链接 |
|---|---|---|---|---|
| 1 | #3484 `[Feature]` Add AI/ML API as a named OpenAI-compatible provider | 5 | OPEN / stale | [链接](https://github.com/sipeed/picoclaw/issues/3484) |
| 2 | #3480 `[BUG]` Guards cover less than the docs suggest（MCP 工具、restrict_to_workspace、隔离与 edit_file/append_file、exec deny patterns 与引号） | 3 | OPEN / stale | [链接](https://github.com/sipeed/picoclaw/issues/3480) |
| 3 | #3479 `[BUG]` Workspace and path checks can be left（allow-path 兄弟路径、符号链接目录、shell 前替换、.git 指针） | 3 | OPEN / stale | [链接](https://github.com/sipeed/picoclaw/issues/3479) |
| 4 | 其余 6 条 | 0–2 | — | 见 §5 |

**诉求分析：**

- **#3484（最高评论数）** 来自 AI 聚合服务方（aimlapi.com 团队），诉求是“把自家服务做成 PicoClaw 内置的 OpenAI 兼容 provider”，理由是用户已持有其 API key，接入 10,000+ 模型与 MCP 工具。本质是**生态分发诉求**：希望在 Provider 列表中获得命名位，而非用户手动填 base URL。同类诉求此前已被标记 stale，说明维护者对第三方 Provider 收录采取保守策略。
- **#3480 / #3479（安全类双料活跃）** 由同一作者 Android-Login-Analysis 提出，两者共同指向一个模式：**同一动作在一条路径上被拦截，在另一条路径上放行**。这是文档承诺与实际防护范围不一致的问题，属于“声明式安全”风险，讨论价值高于一般 bug。
- 零反应（👍 均为 0），社区点赞表达极少，讨论主要靠少数深度用户驱动。

---

## 5. Bug 与稳定性

按推测严重程度排列（均在 `stale` 状态，**均无对应已合并 fix PR**）：

### 高 — 安全边界绕过

**#3480 [BUG] 三重防护覆盖不足** — [链接](https://github.com/sipeed/picoclaw/issues/3480)
`restrict_to_workspace` 不作用于 MCP 工具；子进程隔离不作用于 `edit_file` / `append_file`；exec deny patterns 与引号处理存在缺口。
Fix PR：无直接对应；#3500 部分相关（仅堵 exec 内联代码执行）。

**#3479 [BUG] 工作区与路径校验可被绕过** — [链接](https://github.com/sipeed/picoclaw/issues/3479)
在默认 `restrict_to_workspace: true` 下，文件工具对工作区外路径报错、exec 拦截命名该路径的命令，但可通过 allow-path 兄弟路径、符号链接目录、shell 执行前的路径替换、以及 `.git` 指针文件离开工作区。
Fix PR：无。

**#3492 [BUG] v0.3.1 中六项设置未能生效** — [链接](https://github.com/sipeed/picoclaw/issues/3492)
摘要列举：(1) 工作区上下文文件可经链接读出工作区；(2) `web_fetch` 的私有主机过滤未覆盖 exec；(3) 超时的 `before_tool` 钩子会放行调用；(4) 配置热重载会运行某类内容（原文截断，细节不可确认）。属**多项防护失效的汇总型报告**，与 #3479/#3480 构成同一议题簇。
Fix PR：无。

### 高 — 严重性由漏洞编号背书

**PR #3500 fix(tools): 阻止 exec guard 中的内联代码执行（CVE-2026-36045）** — [链接](https://github.com/sipeed/picoclaw/pull/3500)
作者 vinq1911，创建 2026-12-14，待合并。当前 `main` 上 `bash -c 'id'`、`sh -c 'id'`、`echo id | /bin/sh`、`curl … | /bin/sh` 等均可通过 `guardCommand`，说明 exec denylist 未覆盖经由 shell 或脚本解释器执行代码的路径。
**这是本次更新中唯一带 CVE 编号的修复，建议最高优先级复核。**

### 中 — 运行时稳定性 / 消息丢失

**#3497 [BUG] channels/manager：入队与 worker 队列关闭竞态** — [链接](https://github.com/sipeed/picoclaw/issues/3497)
入队未考虑 worker 退役状态，队列可能在发送方即将发送时被关闭；`UnregisterChannel`（`manager.go:2028`）与 `StopAll` 路径（`:1393`）会关闭 worker 队列。可能导致 **send-on-closed-channel panic 与消息丢失**。
Fix PR：无。

**#3496 [BUG] channels/manager：持有全局管理器锁时无界排空出站队列** — [链接](https://github.com/sipeed/picoclaw/issues/3496)
`UnregisterChannel` 与 `StopAll` 关闭 worker 队列后，在**持有 `m.mu` 全局锁**的情况下阻塞等待 `<-w.done` / `<-w.mediaDone`，可能卡住全部通道。
Fix PR：无。

**#3499 [BUG] gateway：每次 reload 替换 media store** — [链接](https://github.com/sipeed/picoclaw/issues/3499)
`gateway.go` 在启动（`:445`）与重启/重载（`:693`）各新建一个 `FileMediaStore`，导致在途任务持有的引用被孤立、残留文件不被回收。
Fix PR：无。

> 注：#3496/#3497/#3499 由同一作者（LeonardoDiasRR）连续提出，且均为 channels/gateway 生命周期与并发问题，建议合并为一个“通道生命周期与并发正确性”议题统一处理。

### 已有待合并修复（非崩溃类）

- **PR #3491 fix(fileutil)：避免并发写时的临时文件冲突** — [链接](https://github.com/sipeed/picoclaw/pull/3491)
  同目录并发写入偶发 `file exists` 错误；同进程两个 goroutine 可能取到相同时间戳。作者在运行项目自带并发写测试时复现。
- **PR #3490 fix(skills)：导入与发现阶段统一描述字符计数** — [链接](https://github.com/sipeed/picoclaw/pull/3490)
  描述含 342 个中文字符的 skill 会从 `picoclaw skills list` 中消失；Web 导入按字节 1024 截断，可能留下半个 UTF-8 字符。修复方向：loader 改为按 rune 计数。

---

## 6. 功能请求与路线图信号

| 提案 | 状态 | 信号解读 |
|---|---|---|
| [#3484] AI/ML API 作为命名 OpenAI 兼容 Provider | OPEN / stale，5 评论 | 有真实用户基数与商业动机，但已 stale（创建 12-02）。属于“轻量可插拔即可满足”的类型——用户可通过 OpenAI 兼容配置自行接入。若维护者无意收录第三方聚合商，建议显式做出政策说明。 |
| [#3506] 可选的 Context.dev 网页搜索 Provider | OPEN，创建 2026-12-21，0 评论，**未 stale** | 本批次唯一新鲜提案。诉求明确：用户在配置 Context.dev API key 后希望查询请求可观测（知道哪个服务收到查询），并能在**删除 key 后确保不再外发**。后半句是数据流向可控性要求，而非单纯功能新增。 |
| [#3487] WhatsApp Business Cloud API（Meta 官方） | CLOSED | 已关闭，未说明原因。若为“不采纳”，现有两条非官方 WhatsApp 路径的合规性风险值得在文档中提示。 |

**纳入下一版本的可能性判断：** 当前 3 条待合并 PR（#3491、#3490、#3500）已有实现，落地阻力最小，最可能先进入；其中 #3500 带 CVE 编号，具备安全修复的排期合理性。上表三项功能请求**均无对应 PR**，短期纳入可能性低。

---

## 7. 用户反馈摘要

- **痛点：文档与实现不一致，安全承诺落空。** #3479/#3480/#3492 三份独立报告从通道隔离、路径校验、钩子超时、私有主机过滤等不同角度指向同一结论——配置项写着“限制”，实际只约束了部分调用路径。这是本批次最集中的不满意点，且作者具备源码级定位能力（给出具体文件行号），可信度高。
- **痛点：多语言/非 ASCII 支持不完整。** #3490 反映中文描述 342 字符即触发 skill 从列表中消失、Web 导入按字节截断破坏 UTF-8。对中文用户群体的直接影响是“功能悄悄失效、无报错”。
- **痛点：长期运行场景下的资源与锁问题。** #3499（reload 后孤立 media 引用、文件残留）与 #3496（持锁阻塞）共同反映**重载/热更新路径缺少与在途任务的协调**，对长期常驻部署的使用者影响最大。
- **痛点：并发写不稳定。** #3491 由项目自带并发测试复现，属于可自证的可靠性缺陷。
- **使用场景诉求：** #3484 展示“聚合商 + 多模型 + MCP 工具”的一站式接入场景；#3506 展示“可观测、可撤销的外部搜索服务接入”场景——用户不仅要求能接，还要求能确认数据发往何处、以及能否一键停用。
- **满意/中立信号：** 无明确正面反馈记录；本日所有条目均为提报或修复性质，👍 计数全为 0，社区点赞表达缺少参考价值。

---

## 8. 待处理积压

**待合并 PR（3 条，全部 stale，最久已 10 天无进展）：**

| PR | 类型 | 创建 | 链接 |
|---|---|---|---|
| #3491 fix(fileutil)：并发写临时文件冲突 | 可靠性 | 2026-12-12 | [链接](https://github.com/sipeed/picoclaw/pull/3491) |
| #3490 fix(skills)：描述字符计数（rune） | i18n / 正确性 | 2026-12-12 | [链接](https://github.com/sipeed/picoclaw/pull/3490) |
| #3500 fix(tools)：阻止内联代码执行（CVE-2026-36045） | **安全** | 2026-12-14 | [链接](https://github.com/sipeed/picoclaw/pull/3500) |

**长期挂起 Issue（stale，创建于 11-29 至 12-14，均已 7–23 天无实质结论）：**

- [#3479] 路径校验绕过 — 创建 2026-11-29，已 23 天 → [链接](https://github.com/sipeed/picoclaw/issues/3479)
- [#3480] 三重防护覆盖不足 — 创建 2026-11-29，已 23 天 → [链接](https://github.com/sipeed/picoclaw/issues/3480)
- [#3484] AI/ML API provider 请求 — 创建 2026-12-02（评论已达 5 条但无结论）→ [链接](https://github.com/sipeed/picoclaw/issues/3484)
- [#3492] v0.3.1 六项设置失效 — 创建 2026-12-13 → [链接](https://github.com/sipeed/picoclaw/issues/3492)
- [#3499] / [#3497] / [#3496] gateway 与 channels 并发缺陷 — 创建 2026-12-14 → [#3499](https://github.com/sipeed/picoclaw/issues/3499) · [#3497](https://github.com/sipeed/picoclaw/issues/3497) · [#3496](https://github.com/sipeed/picoclaw/issues/3496)

**给维护者的三点建议：**
1. **#3500 单独通道处理。** 唯一带 CVE 编号的待合并修复，不应与 stale 队列一同排队。
2. **把安全议题簇合并为一个里程碑。** #3479 / #3480 / #3492 描述的是同一类“防护只覆盖部分路径”的缺陷，分散处理会重复评审成本；建议先出一份“防护覆盖矩阵”，再逐项关单。
3. **给 #3484 / #3487 输入明确政策。** 第三方 Provider（尤其非官方 WhatsApp 通道）的收录标准目前只能从“被关闭/stale”中推断，公开标准可显著降低重复提案与社区摩擦。

**数据缺口说明：** 3 条 PR 的评论数在源数据中为 `undefined`，未纳入活跃度排序；#3492、#3484、#3479、#3487、#3499、#3497、#3496 的摘要被源数据截断，相关细节判断以可见文本为限。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报 · 2026-12-22

> 数据来源：qwibitai/nanoclaw GitHub 活动（过去 24 小时 Issues 更新 6 条、PR 更新 15 条、新版本 0 个）

---

## 1. 今日速览

NanoClaw 今日处于**高活跃、偏稳定的发布前收敛期**：24 小时内 15 条 PR 更新（9 条待合并、6 条合并/关闭），Issues 侧 6 条更新（4 条新开/活跃、2 条关闭），整体吞吐量健康。核心工作集中在两处：一是 `v2026.12.0-beta.1` 的发版准备（PR #4730 已开，自 v2026.11.0 以来 main 上累计 51 个 PR）；二是容器内 agent runtime 的版本追赶（Claude Code / Codex / OpenCode / Cursor SDK 批量升级）。今日关闭的 2 条 Issue 中，一条是长期挂起的容器镜像版本落后问题（#4523），已被 PR #4524 与 #4727 系列修复闭环。风险点在于：`/update-nanoclaw` 的 `package.json` 冲突阻塞升级（#4731）已当天开 Issue 并当天配 PR #4732，响应速度良好；另有两处 runner 侧消息处理逻辑缺陷（#4720、#4721）集中在 `main@8952f31ee`，建议合并前复核。

---

## 2. 版本发布

**今日无正式版本发布。** 但已进入发版流程：

- 发版 PR **[#4730] chore(release): v2026.12.0-beta.1** — 作者 glifocat，自 `main @ 9b855eaf` 切出，包含自 `v2026.11.0` 以来的 51 个 PR 及 2 个面向用户的变更。[链接](https://github.com/qwibitai/nanoclaw/pull/4730)
- 镜像刷新机器人同步列出 `v2026.11.0-20261221T1359` 作为 `v2026.11.0` 的加固镜像（PR #4725，同日）与 `v2026.11.0-20261221T1213`（PR #4722）。[#4725](https://github.com/qwibitai/nanoclaw/pull/4725) · [#4722](https://github.com/qwibitai/nanoclaw/pull/4722)

> 迁移提示（仅基于已披露信息）：从 `v2026.11.0` 升级到当前 main 会在 `prepare` 阶段遇到 `phase: conflict`，见下文 #4731/#4732。

---

## 3. 项目进展

今日合并/关闭的关键 PR：

| PR | 状态 | 推进内容 |
|---|---|---|
| [#4727](https://github.com/qwibitai/nanoclaw/pull/4727) | 已合并 | **批量升级四个 agent runtime**：Claude Code 2.1.352、Codex 0.179.0、OpenCode 1.19.6、Cursor SDK 1.6.1；并将 Codex 组默认模型固定为 `gpt-6.2-sol`（发 beta 前的版本对齐动作） |
| [#4524](https://github.com/qwibitai/nanoclaw/pull/4524) | 已合并 | 容器镜像从 Claude Code 2.1.321 / Agent SDK 0.3.320 升至 **2.1.330 / 0.3.330**，获得 resume 会话、compaction 与 SDK 托管 MCP 服务器修复 |
| [#4723](https://github.com/qwibitai/nanoclaw/pull/4723) | 已合并 | 修复 `add-codex` 的 flaky 测试：关闭旧登录目录清扫中的竞态（进程在列举中途退出） |
| [#4644](https://github.com/qwibitai/nanoclaw/pull/4644) | 已合并 | `cron-parser` 5.5.0 → 5.10.7（dependabot） |
| [#4608](https://github.com/qwibitai/nanoclaw/pull/4608) | 已合并 | `@anthropic-ai/claude-agent-sdk` 0.3.325 → 0.3.331（`/container/agent-runner`） |
| [#4720](https://github.com/qwibitai/nanoclaw/issues/4720) | Issue 关闭 | 回答时段内到达的消息在「safeguard refusal」结束回答时被丢弃，已闭环 |
| [#4523](https://github.com/qwibitai/nanoclaw/issues/4523) | Issue 关闭 | 镜像内 Claude Code 版本落后（缺 2.1.322–2.1.330 的 resume/compaction 修复） |

**整体推进量**：release PR #4730 明确记录自 v2026.11.0 起 main 累计 51 个 PR，说明项目在两周左右窗口内保持持续交付，且发版前把 runtime 与镜像加固对齐，属于典型的「发版前清理 + 版本追赶」阶段。依赖侧今日以 dependabot 更新占多数（eslint、agent SDK 等），无破坏性依赖变更披露。

---

## 4. 社区热点

今日数据中**没有高互动条目**：所有 Issues/PRs 的 👍 均为 0，Issue 评论数最多为 1（#4720、#4706），PR 评论数未披露。因此按「讨论价值」而非互动量排序：

1. **[#4731] /update-nanoclaw 在 `package.json` 冲突处停止（v2026.11.0 升级）** — 作者 glifocat，同日配修复 PR [#4732](https://github.com/qwibitai/nanoclaw/pull/4732)「按 key 合并 package.json 冲突而非中断」。**诉求**：升级路径不能被 setup 写入的依赖（`@onecli-sh/sdk`、channel adapter、`@cursor/sdk` 等）卡死，属于所有老用户的痛点。[Issue #4731](https://github.com/qwibitai/nanoclaw/issues/4731)
2. **[#4706] Builder 工作流承诺了容器无法应用的源码修改** — 作者 aryatafvizi，1 条评论。[Issue #4706](https://github.com/qwibitai/nanoclaw/issues/4706)
3. **[#4729] OneCLI 网关对公开站点返回 403（Cloudflare bot 拦截）** — 作者 ocomay，直接 curl/浏览器可得 200。[Issue #4729](https://github.com/qwibitai/nanoclaw/issues/4729)

**分析**：热点实质是**「升级与自定义化的可预期性」** —— 用户在 `update-nanoclaw` 流程、builder 技能文档、以及出网网关这三条链路上都遇到了「文档承诺与实际行为不一致」。这类问题单条不致命，但会集中侵蚀首次升级体验，尤其贴合 beta 发版窗口。

---

## 5. Bug 与稳定性

按严重程度排序（均为今日更新条目）：

**高 — 会丢失用户输入 / 静默行为错误**

- **[#4720, 已关闭] 回答结束于 safeguard refusal 时，排队消息被丢弃** — `main@8952f31ee`，Linux 与 macOS（runner 逻辑，非平台相关）。用户在 agent 正在回答时发送的消息被推入运行中的回答，若该回答以 safeguard 拒绝结束，则该消息丢失。**有修复（已关闭，见今日 PR 活动；相关历史 PR [#4159](https://github.com/qwibitai/nanoclaw/pull/4159) 也于 12-21 关闭）**。[链接](https://github.com/qwibitai/nanoclaw/issues/4720)
- **[#4721, OPEN] 定时任务旁存储的消息仍会启动 turn** — `main@8952f31ee`，同源 runner 逻辑。在 agent 存储「非发给自己的消息」的会话中，被脚本跳过的定时任务旁的一条已存消息仍会触发一轮回答。**疑似与 #4720 同处一处消息调度逻辑，尚无专属 fix PR**，建议与 #4720 一并复核。[链接](https://github.com/qwibitai/nanoclaw/issues/4721)

**中 — 阻塞升级**

- **[#4731, OPEN] `/update-nanoclaw` 卡在 `package.json` 冲突** — 影响所有 `v2026.11.0` 安装。**已有 fix PR [#4732](https://github.com/qwibitai/nanoclaw/pull/4732)（待合并）。** [链接](https://github.com/qwibitai/nanoclaw/issues/4731)

**中高 — 稳定性/安全加固（有 PR）**

- **[#4726, OPEN] harness-tag 正则回溯爆炸（`js/redos`）** — 修复 main 上两条 open CodeQL 告警：剥离尾部 harness tag 的正则对空白有多种匹配方式，构造的模型输出可导致指数回溯。**fix PR 已开，待合并。** [PR #4726](https://github.com/qwibitai/nanoclaw/pull/4726)
- **[#4728, OPEN] memory hook 超出 10k 上限 + 增加上下文体积 watchdog** — Claude Code 对每个 `SessionStart` hook 输出上限 10,000 字符，超出即以 `<persisted-output>` 指针 + 2KB 预览替换；而 `renderMemorySection()` 此前按 16,000 字符预算，导致记忆被截断。**PR 待合并（尚未标记合并）。** [PR #4728](https://github.com/qwibitai/nanoclaw/pull/4728)

**中 — 已闭环的版本落后**

- **[#4523, 已关闭] 镜像运行 Claude Code 2.1.321，缺 2.1.322–2.1.330 的 resume 与 compaction 修复** — 由 [#4524](https://github.com/qwibitai/nanoclaw/pull/4524) 修复，并由 [#4727](https://github.com/qwibitai/nanoclaw/pull/4727) 进一步升至 2.1.352。[链接](https://github.com/qwibitai/nanoclaw/issues/4523)

**中 — 网络能力**

- **[#4729, OPEN] OneCLI 网关 403（Cloudflare bot 拦截）** — 同一 URL 从宿主直接 curl 或带浏览器 UA 返回 200；经网关请求返回 403，且拦截持续存在。**无 fix PR，指向网关出站请求的指纹/UA 策略。** [链接](https://github.com/qwibitai/nanoclaw/issues/4729)

**低 — 测试稳定性 / 体验**

- **[#4723, 已合并] add-codex flaky 测试的登录目录清扫竞态** — 已修复（见第 3 节）。
- **[#4724, OPEN] update skill 只索取 `prepare` 实际返回的内容，并给出 git log 命令** — 作者 1RB，修复「step 2 要求展示上游提交与变更文件分桶，但 agent 只能自行发挥」的体验问题。[PR #4724](https://github.com/qwibitai/nanoclaw/pull/4724)

---

## 6. 功能请求与路线图信号

今日数据中**无明确的功能请求型 Issue**（6 条均为 bug / docs / gate 类）。但可从在办 PR 读出下一版本的高概率内容：

- **升级可靠性**：PR [#4732](https://github.com/qwibitai/nanoclaw/pull/4732)（按 key 合并 `package.json`）与 PR [#4724](https://github.com/qwibitai/nanoclaw/pull/4724)（update skill 收窄输出范围）指向 v2026.12.0 的一条主线——**让 `/update-nanoclaw` 可预测**。两者均 Open，若在 beta 冻结前合并，可直接解掉 #4731。
- **runtimes 对齐 + 固定默认模型**：PR [#4727](https://github.com/qwibitai/nanoclaw/pull/4727) 落地了 Codex 组的固定默认模型（`gpt-6.2-sol`），这是少见的**用户可见行为变更**信号，值得在 beta 说明中提及。
- **上下文预算治理**：PR [#4728](https://github.com/qwibitai/nanoclaw/pull/4728) 引入上下文体积 watchdog，属于平台契约（10k hook 上限）驱动的能力补齐，若合并很可能进入 v2026.12.0。
- **待纳入候选**：OneCLI 网关的浏览器指纹/UA 处理（#4729）目前无 PR，若网关可配置 outbound UA，成本较低，是下一版可考虑的短板。

---

## 7. 用户反馈摘要

（今日可提取的评论样本极少：仅 #4720、#4706 各有 1 条评论，具体内容未披露；以下均为 Issue/PR 正文中体现的真实痛点。）

**痛点（不满意）**

- **静默丢消息**：agent 回答期间到达的消息在 safeguard 拒绝收尾时会消失（#4720），对依赖 NanoClaw 承接实时对话的用户是不可接受的数据丢失。
- **调度语义不清晰**：定时任务旁存储的「非发给自己」的消息仍会触发 turn（#4721），说明消息归属/忽略策略与调度器的交互存在用户无法自解释的边界。
- **升级被自家 setup 写入的依赖阻塞**：`@onecli-sh/sdk` 在每个默认安装中都会被写入 `package.json`，channel adapter、`@cursor/sdk` 同理——用户升级时看到的是「冲突」而非「变更」，认知成本高（#4731）。
- **技能文档与容器能力脱节**：builder 工作流假设 runner 源码可写且有已被移除的 handoff 工具，而包安装只作用于请求的 group；文档若不改，用户会被引导去做容器做不到的源码修改（#4706）。
- **出网能力受 Cloudflare 拦截**：经 OneCLI 网关访问无登录的公开站点返回 403，而宿主直接请求正常（#4729）——影响需要抓取/访问公网站点的使用场景。
- **记忆注入被平台静默截断**：`renderMemorySection()` 按 16,000 字符预算，而 platform 上限为 10,000，超限部分被替换为指针 + 2KB 预览（#4728）。属于「静默降级」型体验问题。

**满意面（间接证据）**

- 反馈响应速度快：glifocat 同一日内开 #4731 并提 #4732，社区自提的 PR（#4728、#4724、#4726）也在 24 小时内进入评审队列，说明问题发现到修复的链路畅通，且已有 core-team 标签的提交流程（#4524、#4159）在运转。

---

## 8. 待处理积压

需要维护者关注的长尾项：

1. **[#4599, OPEN] eslint 9.39.4 → 10.16.0（dependabot）** — 自 2026-11-30 开启，已挂 **22 天**。eslint 跨主版本升级（9 → 10）通常涉及配置迁移，应明确决策：升级或关闭，避免长期占用待合并队列。[链接](https://github.com/qwibitai/nanoclaw/pull/4599)
2. **[#4607, OPEN] `@anthropic-ai/sdk` 1.7.0 → 1.18.0（`/container/agent-runner`）** — 自 2026-11-30 开启，同为 22 天；agent-runner 依赖与其他 runtime 升级（#4727）存在协同风险，建议与 beta 冻结窗口一起处理。[链接](https://github.com/qwibitai/nanoclaw/pull/4607)
3. **[#4706, OPEN] Builder 工作流文档与容器能力不一致** — 自 2026-12-18 开启，1 条评论，无 PR。属于文档正确性问题，成本低但会持续误导用户（尤其与 #4731 的升级困惑同源）。[链接](https://github.com/qwibitai/nanoclaw/issues/4706)
4. **[#4729, OPEN] 网关 403 / Cloudflare bot 拦截** — 无 PR、无评论。若网关无法配置出站 UA/指纹，需给出明确结论（可配置 / 设计限制 / 不支持），避免用户重复踩坑。[链接](https://github.com/qwibitai/nanoclaw/issues/4729)
5. **[#4725 与 #4722, OPEN] 两条 agent-images 刷新 PR 同时待合并** — 均指向 `v2026.11.0` 的加固镜像（`20261221T1359` 与 `20261221T1213`），存在前后重叠，建议确认保留哪一条并关闭另一条，避免镜像登记信息歧义。[#4725](https://github.com/qwibitai/nanoclaw/pull/4725) · [#4722](https://github.com/qwibitai/nanoclaw/pull/4722)

---

### 维护者建议（基于以上数据）

- **发版阻塞项优先**：#4731 已由 #4732 提供修复，建议在 `v2026.12.0-beta.1` 冻结前合并 #4732 与 #4724，把升级链路一次做干净。
- **同源缺陷合并评审**：#4720 与 #4721 均出现在 `main@8952f31ee` 的消息调度路径，建议对 runner 的消息队列/归属逻辑做一次整体复核，并确认 #4720 的修复是否覆盖 #4721 场景。
- **队列清理**：清掉重复的镜像刷新 PR（#4722/#4725 取其一），并对 22 天的 dependabot 项（#4599、#4607）做出升级或关闭的决策。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw 项目动态日报

**日期：2026-12-22** ｜ 数据源：github.com/nearai/ironclaw

---

## 1. 今日速览

- 过去 24 小时项目活跃度**低**：仅 1 条 Issue 更新，0 条 PR 更新，0 个新版本发布。
- 唯一的动态是社区成员 MENGUEDAVIS 新开的功能请求 Issue #8182，提议为扩展系统增加可选的 Context.dev 原生搜索支持。
- 无任何代码合并、关闭或版本发布，项目的主干推进今日处于停滞状态。
- 整体判断：这是一个**低吞吐、低冲突**的一天——积压未增加，但也无实质进展；单日样本不足以判断趋势。

## 2. 版本发布

今日无新版本发布（数据源中 Releases 为空），本节省略。

## 3. 项目进展

今日**无合并或关闭的 PR**，无功能推进或缺陷修复落地。项目今日在代码层面前进量为 0，所有待办仍停留在议题阶段。

## 4. 社区热点

今日唯一热帖即 Issue #8182（评论 0，👍 0），尚未形成讨论。

**[#8182 [OPEN] feat(extensions): add optional native Context.dev search with a user-provided API key](https://github.com/nearai/ironclaw/issues/8182)**
- 作者：MENGUEDAVIS ｜ 创建/更新：2026-12-21 ｜ 评论：0
- 内容要点：已有 Context.dev 账户的用户目前可通过独立的 MCP server 使用该能力；但如果团队的诉求只是"公开网页搜索"，一个单一的原生工具就能让宿主（host）统一处理授权审批与 API key 注入，同时保持 Exa 现有能力不变。

**诉求分析**：核心是**减少集成复杂度**。用户希望把"搜索"这一高频能力从外部 MCP 依赖收拢为原生工具，换取更可控的密钥管理与更轻的部署负担；这同时体现出用户对宿主层集中治理（approval + key injection）的认可与期待。

## 5. Bug 与稳定性

今日**无 Bug、崩溃或回归类 Issue 报告**，无 fix PR。项目稳定性相关信号为零——属"无消息即好消息"，但同样意味着缺乏验证性活动。

## 6. 功能请求与路线图信号

今日新增 1 项功能请求：

| 请求 | 链接 | 状态 | 下一版本纳入可能性评估 |
|---|---|---|---|
| 扩展系统增加可选的原生 Context.dev 搜索（用户自备 API key，可由宿主注入；保留 Exa） | [#8182](https://github.com/nearai/ironclaw/issues/8182) | OPEN，0 评论，无关联 PR | **尚不可判断**：无对应 PR、无维护者回应、无标签信息，且与现有 MCP 路径存在功能重叠，需先明确设计边界 |

设计上值得关注的取舍点：原生工具会让宿主承担审批与密钥注入责任，与"保持 Exa 不变"的共存策略需要在扩展接口层做清晰划分。当前**没有任何 PR 可用于推断排期**，不宜推测入版时间。

## 7. 用户反馈摘要

- **使用场景**：具备 Context.dev 账户的团队/用户做公开网页搜索；部分用户目前在用独立的 MCP server 完成同样任务。
- **痛点**：多一个外部 MCP server 意味着额外的配置与密钥管理负担；用户希望由宿主统一处理审批流程与 API key 注入。
- **不满意处（隐含）**：搜索能力的原生集成度不足；用户明确提出"单一原生工具"的期望。
- **满意处**：用户主动要求"保持 Exa 现有行为不变"，说明现有 Exa 能力是其不愿失去的部分，属于被接受的现状。
- 注：该 Issue 目前 **0 评论**，以上为 Issue 正文提炼，尚未出现多方讨论或分歧。

## 8. 待处理积压

- 数据仅覆盖过去 24 小时（1 条 Issue），**无法识别长期未响应的重要 Issue 或 PR**。
- 今日新增的 #8182 处于 OPEN 且 0 评论、无维护者回应状态，建议在下一个活跃窗口确认是否需要标签分拣或设计反馈。
- 建议维护者关注区间：若 #8182 在数日内仍无回应，将成为新的停滞议题（当前证据不足，仅作提醒）。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报（2026-12-22）

## 1. 今日速览

项目今日处于**高强度发布收尾状态**：过去 24 小时共 19 条 PR 更新，其中 18 条已合并/关闭，仅 1 条仍待合并；同时发布 `2026.12.22` 正式版本。合并内容集中在 DeepSeek Harness 升级至 `0.3.0-rc.4`、跨智能体委派任务投影与交接、定时任务 IM 回投、POPO 媒体处理增强，以及 Windows/mobile 端稳定性修复。Issues 侧仅 1 条新开功能请求，讨论面较窄，说明当前重心在交付而非需求收集。整体健康度评估：**交付节奏强劲，但待合并队列极短（1 条）需关注评审响应速度**。

---

## 2. 版本发布

**🆕 2026.12.22 — LobsterAI 2026.12.22**
（来源：Release 说明，正文在“Highlig”处截断）

官方列出的主要变更：

| 领域 | 内容 |
|---|---|
| 运行时 | DeepSeek Harness 升级至 `0.3.0-rc.4`，新增**跨智能体委派任务投影与 handoff** |
| 编辑器 | 新增 **ProseMirror WYSIWYG Markdown 编辑器** |
| 定时任务 | **IM 来源的定时任务结果回投**至原会话；新增移动端云定时任务 |
| IM 渠道 | POPO 媒体处理增强（混合附件、内联图片、多引用文件） |
| 账号 | iOS / Android / HarmonyOS **团队登录** |

**破坏性变更与迁移注意事项**：
- 官方 Release 正文被截断，**未提供明确的 breaking change 清单或升级迁移指引**，建议后续补充。
- 从合并 PR 可推断的升级注意点：
  - DSH 版本从 `0.3.0-rc.3` 升至 `0.3.0-rc.4`，需同步 `scripts/dsh-patches/0.3.0-rc.4/` 下 30 个版本化运行时补丁文件（见 [PR #3511](https://github.com/netease-youdao/LobsterAI/pull/3511)）。
  - 该发布由 `release/2026.12.18` 分支合并入 `main`，累计 36 个 PR / 46 个 commit（见 [PR #3513](https://github.com/netease-youdao/LobsterAI/pull/3513)）。
  - 桌面端委派运行 UI 被“简化”，可能影响既有委派界面行为（[PR #3511](https://github.com/netease-youdao/LobsterAI/pull/3511)）。

---

## 3. 项目进展

今日关闭的 PR 主要朝四个方向推进：

**① 运行时与智能体执行能力**
- [PR #3505](https://github.com/netease-youdao/LobsterAI/pull/3505) `feat(delegation)`：跨智能体委派任务的投影（projection）、交接（handoff）与运行时修复，附设计文档 `specs/features/agent-subagent-delegation/2026-12-22-delegated-task-projection-and-handoff-design.md`。这是本日最具架构意义的一项。
- [PR #3511](https://github.com/netease-youdao/LobsterAI/pull/3511) `feat(dsh)`：DSH 升级至 `0.3.0-rc.4` 并简化委派运行 UI。
- [PR #3509](https://github.com/netease-youdao/LobsterAI/pull/3509) `fix(dsh)`：修复“冷启动引导轮次”，新增 `interrupted-turn-context.mjs` 并接入 `edit-progress.mjs` 的 `agent/pre-step` 钩子，在未完成任务后续提示前注入被动上下文告知，标记被中断的轮次边界。

**② 定时任务与 IM 渠道闭环**
- [PR #3502](https://github.com/netease-youdao/LobsterAI/pull/3502) `feat(scheduler)`：将 IM 来源定时任务结果回投至原始会话，覆盖全部 **8 个保留 IM 平台**（feishu、dingtalk、wecom、weixin、qq、telegram、discord、popo）及私聊/群聊，包含飞书主题路由与 Telegram 场景。
- [PR #3508](https://github.com/netease-youdao/LobsterAI/pull/3508) `feat(popo)`：POPO 驱动支持混合 text/file `attachments` 数组、单/多引用文件提取、内联 `[img]` 图片下载，并修复含本地附件的用户消息渲染。
- [PR #3510](https://github.com/netease-youdao/LobsterAI/pull/3510) `fix(dsh)`：IM 通道优雅关闭、POPO Mercury STOMP 会话可靠性、Windows 孤儿子进程回收。
- [PR #3500](https://github.com/netease-youdao/LobsterAI/pull/3500)：修复定时任务私聊投递、删除任务后侧栏预览残留、助手回复中已展示图片重复渲染，并补充回归测试。

**③ 平台稳定性**
- [PR #3515](https://github.com/netease-youdao/LobsterAI/pull/3515)：将流中无状态码的 HTTP 200 `PI_AI_ERROR` 重新归类为可重试的 `STREAM_CLOSED`，并对诊断信息脱敏（`empty-stop-guard.mjs` / `model-bridge.mjs`）。
- [PR #3503](https://github.com/netease-youdao/LobsterAI/pull/3503) / [PR #3506](https://github.com/netease-youdao/LobsterAI/pull/3506)：Windows 端减少启动后台进程（原 `LobsterAI (14)` 偏高的进程数问题，源自 Office 三个内置编辑工具 `lobster-word`/`lobster-excel`/`lobster-ppt` 仍沿用 OpenClaw 时期 stdio MCP 转发脚本，每次启动额外拉起 3 个常驻进程）、消除 `IDC_APPSTARTING` 忙碌光标（`STARTF_FORCEOFFFEEDBACK`）、将 Windows 历史同步进程空闲回收时间从 30 秒延长至 75 秒以跨轮次复用。
- [PR #3512](https://github.com/netease-youdao/LobsterAI/pull/3512)：修复首页每日签到横幅在首屏请求未返回时闪现的问题，iOS/Android/HarmonyOS 三端在初始加载阶段保持隐藏。
- [PR #3501](https://github.com/netease-youdao/LobsterAI/pull/3501)：表格支持离线 CJK 扩展 B 回退字体（`LobsterCjkExtB-Regular.woff2`，基于 Plangothic Web V2.9.5795，OFL-1.1）、旧式符号字体映射与 xls 预览。

**④ 入口与交互**
- [PR #3504](https://github.com/netease-youdao/LobsterAI/pull/3504)：桌面端 banner 支持深链跳转新建任务，支持模型切换（`lobsterai://view/cowork?model=<modelId>`）与 `prefillPrompt` 预填提示词。

**整体推进度**：本日以“收口一个较大版本”为主，功能增量（委派投影、IM 回投、WYSIWYG 编辑器）与质量修复（Windows 进程/光标、流式重试、移动端横幅）并行，属于典型发版日形态。

---

## 4. 社区热点

⚠️ **数据限制说明**：今日所有 Issue/PR 的 👍 均为 **0**，PR 评论数在数据源中为 `undefined`，因此**无法按“评论最多/反应最多”做真实排序**。以下按讨论实质与影响面列出值得关注的条目：

1. **Issue #3514（今日唯一新开 Issue，1 条评论）** — [链接](https://github.com/netease-youdao/LobsterAI/issues/3514)
   `[Feature] Preview duplicate headlines before scheduling a morning brief`，作者 zorsimovic。诉求：两个 feed 可能重复同一条标题或发布修订版本；丢弃第二个来源链接会丢失归属信息，而合并相似标题又可能掩盖更新。附注提到将“新增一个含四个合成（synthetic）条目的人工示例”（摘要在此截断）。这是**早报/简报生成场景下的去重与溯源**问题。
2. **[PR #3507](https://github.com/netease-youdao/LobsterAI/pull/3507)（今日唯一仍 OPEN 的 PR）** — `fix(dsh): refresh desktop presets when the host becomes ready`，作者 Linxiushen。问题描述：桌面任务输入框会在 DSH host 仍未启动时请求运行模式预设，返回空结果；冷启动时 host 可进入 Ready 状态但**不产生 transport 连接状态变更事件**，导致预设不会刷新。
3. **[PR #3505](https://github.com/netease-youdao/LobsterAI/pull/3505)** — 跨智能体委派任务投影与交接，涉及架构层面，预期是后续迭代的关注焦点。
4. **[PR #3503](https://github.com/netease-youdao/LobsterAI/pull/3503) / [#3506](https://github.com/netease-youdao/LobsterAI/pull/3506)** — Windows 进程数与光标问题的用户可感知度高（任务管理器进程数、鼠标转圈），属于高频体验痛点。

**背后诉求分析**：今日社区关注点集中在**“长链路任务的确定性与可解释性”**——早报去重（信息重复/归属丢失）、host 冷启动状态（预设丢失）、委派任务交接（跨 agent 上下文），指向用户正在把 LobsterAI 用于**多来源、多步骤、跨会话的自动化工作流**，对“中间状态可见 + 结果可溯源”的要求在上升。

---

## 5. Bug 与稳定性

按严重程度排列（均标注是否有 fix PR）：

| 严重度 | 问题 | 状态 |
|---|---|---|
| 🔴 高 | **流中 SSE 错误不可重试**：HTTP 200 但流中途出现无状态码 `PI_AI_ERROR`（空停），被误判为不可重试；同时诊断日志可能泄露敏感信息 | ✅ 已有 fix：[PR #3515](https://github.com/netease-youdao/LobsterAI/pull/3515)（已合并/关闭） |
| 🔴 高 | **IDE/运行时“冷引导轮次”失效**：被中断的轮次缺少上下文告知，新提示可能缺少前提 | ✅ 已有 fix：[PR #3509](https://github.com/netease-youdao/LobsterAI/pull/3509) |
| 🟠 中 | **IM 通道关闭不优雅 / POPO STOMP 会话不稳 / Windows 孤儿 host 残留**：进行中消息可能未清空即中断 | ✅ 已有 fix：[PR #3510](https://github.com/netease-youdao/LobsterAI/pull/3510) |
| 🟠 中 | **桌面冷启动时 run-mode 预设为空且不会自动刷新**（host 进入 Ready 但无 transport 状态变更） | ⚠️ fix PR **仍待合并**：[PR #3507](https://github.com/netease-youdao/LobsterAI/pull/3507) |
| 🟠 中 | **Windows 后台进程数偏高（`LobsterAI (14)`）与启动忙碌光标 `IDC_APPSTARTING`**，并伴随历史同步进程频繁创建 | ✅ 已有 fix：[PR #3503](https://github.com/netease-youdao/LobsterAI/pull/3503)、[PR #3506](https://github.com/netease-youdao/LobsterAI/pull/3506) |
| 🟡 低 | **移动端每日签到横幅首屏闪现后消失**（iOS/Android/HarmonyOS） | ✅ 已有 fix：[PR #3512](https://github.com/netease-youdao/LobsterAI/pull/3512) |
| 🟡 低 | **定时任务结果未回投私聊 / 删除任务后侧栏预览残留 / 助手回复图片重复渲染** | ✅ 已有 fix：[PR #3500](https://github.com/netease-youdao/LobsterAI/pull/3500)、[PR #3502](https://github.com/netease-youdao/LobsterAI/pull/3502) |
| 🟡 低 | **表格渲染：旧式符号字体缺失、CJK 扩展 B 字符缺字形、xls 预览不支持** | ✅ 已有 fix：[PR #3501](https://github.com/netease-youdao/LobsterAI/pull/3501) |

**小结**：今日**未报告崩溃类或数据丢失类问题**；唯一仍无修复落地的是 PR #3507 的冷启动预设问题（已有候选修复，等待合并）。回归防护在加强——PR #3500 明确补充了侧栏预览、IM 入站与 DSH 桥接、图片去重的回归测试。

---

## 6. 功能请求与路线图信号

| 需求 | 来源 | 纳入下一版可能性判断 |
|---|---|---|
| **早报/简报排程前预览重复标题**：识别重复标题与修订版本、保留来源归属、不因合并标题而掩盖更新 | [Issue #3514](https://github.com/netease-youdao/LobsterAI/issues/3514)（今日新开，1 评论） | **中等**。属于调度器（scheduler）能力延伸，而本日已有大量调度器相关合并（#3502、#3500），基础设施已就绪；但 Issue 目前仅 1 条评论、0 👍，尚无对应 PR，需要维护者回应与方案确认 |
| **桌面端深链直达新建任务 + 模型预设 + 提示词预填** | [PR #3504](https://github.com/netease-youdao/LobsterAI/pull/3504)（已合并） | **已进入本版本**，可作为“外部入口唤起任务”能力的信号：后续可能出现更多 banner/入口组合 |
| **跨智能体委派任务的投影与交接** | [PR #3505](https://github.com/netease-youdao/LobsterAI/pull/3505)（已合并） | **已进入本版本**；预计下一版继续围绕委派 UI/可观测性迭代（本版已“简化”委派运行 UI） |
| **POPO 富媒体能力持续补齐** | [PR #3508](https://github.com/netease-youdao/LobsterAI/pull/3508)、[#3510](https://github.com/netease-youdao/LobsterAI/pull/3510) | **高**。POPO 连续两天被重点投入，判断为活跃渠道，后续仍有增强空间 |
| **ProseMirror WYSIWYG Markdown 编辑器** | Release 2026.12.22 | **已进入本版本**，建议观察编辑体验反馈 |

**路线图信号解读**：项目明显在从“单轮对话助手”向**“可调度、可委派、多 IM 渠道交付的自动化智能体”**演进。Issue #3514 恰好落在这条主线上（早报即典型自动化产物），若被采纳，最可能的落点是 scheduler 的去重/溯源能力。

---

## 7. 用户反馈摘要

今日 Issues 侧样本极少（仅 1 条 Issue、PR 评论数缺失），以下为用户诉求的**质性提炼**，并非统计结论：

- **痛点 1：信息重复与归属丢失（Issue #3514）**
  - 使用场景：用户配置早间简报/日报汇总，喂入多个 feed。
  - 具体不满：两源重复同标题、或对同一内容做修订发布时，现有处理方式两难——丢弃第二个来源链接 ⇒ 失去归属；合并相似标题 ⇒ 可能错过更新内容。
  - 请求形式：先做一个**带 4 条合成（synthetic）数据的人工示例**，即希望以可复现样例推动设计讨论，而非直接要求上线功能——反映出用户希望维护者先对齐预期。
- **痛点 2：冷启动体验（PR #3507 描述）**
  - 桌面端任务输入框在 host 未就绪时拿到空预设且不重试；冷启动路径上“Ready 但无状态事件”导致 UI 不刷新 ⇒ 用户会看到**空运行模式列表**。
- **痛点 3：Windows 端资源与交互噪声（PR #3503、#3506）**
  - 任务管理器出现 `LobsterAI (14)` 的后台进程堆积、鼠标持续转圈，属用户可直接感知的“不信任感”来源；根因追溯到 OpenClaw 时期遗留的 stdio MCP 转发脚本（Office 三个内置编辑工具）。
- **痛点 4：结果“投错地方”与重复展示（PR #3500、#3502）**
  - 定时任务结果未回到原始 IM 私聊；删除任务后侧栏仍留预览；助手回复中生成图片重复渲染——属于**多入口聚合体验**类问题。

---

## 8. 待处理积压

**需维护者优先关注：**

1. **[PR #3507](https://github.com/netease-youdao/LobsterAI/pull/3507)（OPEN）** — `fix(dsh): refresh desktop presets when the host becomes ready`，作者 Linxiushen，创建与更新均为 2026-12-22。这是本日**唯一待合并 PR**，且修复的是冷启动下的功能性缺陷（运行模式预设为空且不会自动刷新）。建议尽快评审合并，避免该修复在 `0.3.0-rc.4` 发版窗口后漂移。
2. **[Issue #3514](https://github.com/netease-youdao/LobsterAI/issues/3514)（OPEN）** — 创建与更新均为 2026-12-22，1 条评论，0 👍。属新开请求，暂不构成长期积压，但用户明确提出希望以合成数据示例先行对齐，**建议维护者给出路线回应（是否纳入 scheduler 能力）**以避免热度流失。

**数据局限与提醒：**
- 今日数据中 **所有 Issue/PR 的 👍 为 0，PR 评论数为 `undefined`**，无法可靠识别“长期无响应”的历史积压项；本次仅能就当日新增/更新项作判断。
- 官方 Release 2026.12.22 的说明文本在 “Highlig” 处**被截断**，缺失完整的 Highlight 与 breaking change 段落；若涉及升级前需注意的迁移步骤，建议以完整 Release Note 为准并补充发布说明。
- 综合判断：今日**不存在跨日未处理的严重积压**，主要风险为“发版日高强度合并后，评审注意力集中导致 #3507 排队”以及“唯一功能请求缺少维护者回应”。建议保持 Issue 首次响应节奏，并补充 Release 迁移说明以巩固项目健康度。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目日报 · 2026-12-22

> 数据来源：Molti (github.com/moltis-org/moltis) GitHub 活动数据 | 统计窗口：过去 24 小时

---

## 1. 今日速览

Moltis 今日整体处于**高开发活跃、零社区讨论**的状态：过去 24 小时 Issues 更新 0 条，PR 更新 7 条（3 条待合并、4 条已合并/关闭），无新版本发布。当日关闭的 4 条 PR 全部来自核心维护者 `penso`，集中在安全加固、跨助手会话导入、成员制/ACP 编码智能体支持以及 CI 构建提速四大方向，均属于实质性推进而非文档微调。社区侧则完全由外部贡献者驱动（`pluginmd`、`madiajijah11`、`mrmps`），其中 2 条新 PR 于今日新开。值得注意的是，这些新 PR 直接针对此前的功能请求（#1420），说明需求响应链路仍然通畅；但 Issues 零更新也意味着用户侧反馈渠道今日基本沉寂，需关注是否存在 Issues 入口使用率偏低的问题。

**活跃度评估：中等偏上（贡献集中于核心维护者的批量合入，社区互动偏低）**

---

## 2. 版本发布

今日无新版本发布，无 Releases 记录，故不列示。

---

## 3. 项目进展

今日合并/关闭的 4 条 PR（均标注为 CLOSED，作者 `penso`）：

**① [PR #1341] fix(security)：加固 process、mcp、hooks 中未沙箱化的宿主执行路径**
- 链接：moltis-org/moltis PR #1341
- 创建 2026-12-07，更新/关闭 2026-12-22（历时约 15 天，属长周期安全议题）
- 内容：修补了三条此前绕过 exec-approval 与沙箱边界的宿主执行面，其中明确提及将 `ApprovalManager`（`ApprovalB...`）接入 `process` 工具的宿主审批门控（涉及 `moltis-tools`、`moltis-gateway`）。
- 意义：**今日最重要的安全性改进**。对于声称代理执行能力的个人 AI 助手而言，补齐沙箱边界是信任基础。

**② [PR #1418] feat(import)：将其他助手的会话与可选记忆导入 Moltis**
- 链接：moltis-org/moltis PR #1418
- 创建 2026-12-21，更新/关闭 2026-12-22
- 内容：支持从 Web setup、Settings、本地桌面 setup、iOS Home 导入 Codex、Claude Code、Hermes、OpenClaw 的会话到常规 session list；其他助手可通过 gateway 上的规范化 JSONL 导出进行导入。
- 意义：**降低迁移门槛的关键功能**，直接面向竞品用户切换场景。

**③ [PR #1416] feat：iPhone 与 Desktop 支持成员制与 ACP 编码智能体**
- 链接：moltis-org/moltis PR #1416
- 创建/关闭均为 2026-12-21（当日合入）
- 内容：让 iPhone 可使用 memberships（ChatGPT、Claude、Copilot、Gemini 订阅）以及任意 ACP 编码智能体。此前 iOS Model Providers 是硬编码的 4 个 API-key provider 选择器。
- 意义：**解除 iOS 端的 provider 限制**，从"仅 API key"扩展到"订阅 + 任意 ACP agent"，是移动端能力的显著扩张。

**④ [PR #1422] ci：缓存 Clippy 与 Test 构建，并提前启动 beta 打包**
- 链接：moltis-org/moltis PR #1422
- 创建/关闭：2026-12-21
- 内容：指出一次 main 分支推送从 commit 到 beta 耗时约 **3 小时 53 分钟**（run 50751323613），定位并修复两个原因，其一是 `Rust CI (Clippy)` 与 `Rust CI (Test)` 从 self-hosted 迁移后丢失了预热的 `target/`。
- 意义：**改善发布节奏与开发者体验的基础设施修复**。

> 项目推进度小结：今日在安全边界（#1341）、用户迁移路径（#1418）、移动端能力（#1416）、工程效率（#1422）四个正交方向上同时收口，属于一次高质量的批次合入。

---

## 4. 社区热点

今日 **Issues 无任何更新，PR 评论数与点赞数均为 0（或数据缺失，标注为 `undefined`）**，不存在讨论热度显著的条目。以下为今日新开 PR 中最具社区指向性的两条，可作为观察焦点：

- **[PR #1424] docs(mcp)：记录无密钥 streamable-http 服务示例**（作者 `pluginmd`，2026-12-22 新开）
  - 链接：moltis-org/moltis PR #1424
  - 新增简洁的 keyless `streamable-http` 配置示例（省略 `Authorization`、设置描述性 `User-Agent`），并补充 Community Servers 参考（指向 Health Vietnam 项目）。
  - 诉求分析：社区希望 Moltis 的 MCP 生态能覆盖**公开、免鉴权**的第三方服务，说明 MCP 接入已从"自有服务/API key"走向"公共 MCP 服务目录"阶段。

- **[PR #1423] feat(web)：新增 session timeline 显示设置**（作者 `madiajijah11`，2026-12-22 新开）
  - 链接：moltis-org/moltis PR #1423
  - 新增浏览器本地 **Timeline** 设置区（`/settings/timeline`），控制聊天活动在 session timeline 中的渲染方式（含五档 Timeline detail 滑块），实现 #1420 的功能请求。
  - 诉求分析：用户对会话活动可视化的**信息密度有细分需求**，偏好可自主调节而非固定呈现。

---

## 5. Bug 与稳定性

今日**无新报告的 Bug、崩溃或回归问题**（Issues 新增 0 条）。唯一涉及稳定性的动作是已关闭的安全修复 PR：

| 严重级别 | 问题 | 状态 |
|---|---|---|
| 高（安全） | `process`、`mcp`、`hooks` 三条宿主执行路径此前**绕过 exec-approval 与沙箱边界** | 已有 fix PR 并已关闭：#1341（moltis-org/moltis PR #1341） |

补充说明：#1341 的修复建议重点验证 `process` 工具在宿主审批门控接入 `ApprovalManager` 后的行为一致性，避免因新增审批环节引入交互回归。

---

## 6. 功能请求与路线图信号

今日无新 Issue 功能请求，但可从 PR 与 PR 引用的既有 Issue 中读取路线图信号：

| 信号 | 来源 | 判断 |
|---|---|---|
| **可选的 Context web search provider** | [PR #1358](moltis-org/moltis PR #1358)（OPEN，作者 `mrmps`，2026-12-10 创建，2026-12-21 更新） | 为现有 `web_search` 工具增加 `provider = "context"`，使用查询相关的 Highlights 并沿用现有结果结构；**Brave 仍为默认，不新增依赖**；通过 `CONTEXT_DEV_API_KEY` 或 `tools.web...` 配置。**设计保守（opt-in、零依赖），纳入下一版本的可能性较高**，但已积压 12 天。 |
| **会话时间线可视化设置** | [PR #1423](moltis-org/moltis PR #1423)（OPEN，实现 #1420） | 由外部贡献者当日提交，说明 #1420 曾是有效需求；属于 Web 端 UI 增强，风险低，**具备较快合入条件**。 |
| **免鉴权 MCP 服务接入** | [PR #1424](moltis-org/moltis PR #1424)（OPEN） | 文档层面扩展公共 MCP 生态，预示后续可能跟进公共 server 目录或配置校验能力。 |
| **多助手会话迁移** | #1418（已关闭） | 已落地，若反馈良好，可能延伸至更多助手格式的导入适配。 |

---

## 7. 用户反馈摘要

**今日 Issues 更新 0 条，无评论数据可供提炼**，因此无法从 Issue 评论中得出真实用户痛点或满意度结论。以下仅为可从 PR 摘要中**间接观察**到的产品使用场景，供参考（非用户原话）：

- 存在**跨 AI 助手迁移**的实际需求：用户希望把 Codex、Claude Code、Hermes、OpenClaw 的历史会话（以及可选记忆）带入 Moltis（#1418）。
- 存在**订阅制用户**被排除在外的痛点：#1416 提到 iOS Model Providers 此前是硬编码的 4 个 API-key provider 选择器，即 ChatGPT/Claude/Copilot/Gemini 订阅用户与 ACP coding agent 用户在移动端无法使用。
- 存在**构建/交付速度**的不满信号：#1422 记录 commit 到 beta 约 3h53m 的耗时，并对其归因修复。
- 存在**公开 MCP 服务**的使用诉求：社区贡献者推动 keyless `streamable-http` 示例（#1424）。

> 数据缺口提示：建议维护者核查 Issues 渠道是否因模板、权限或分流方式导致用户反馈未进入仓库，以恢复可观测的社区信号。

---

## 8. 待处理积压

今日 3 条 OPEN PR，按滞留时间排序：

**① [PR #1358] feat(tools)：新增可选 Context web search provider** — **已滞留 12 天**
- 作者 `mrmps` | 创建 2026-12-10 | 最近更新 2026-12-21
- 链接：moltis-org/moltis PR #1358
- 提醒：创建至今未见合入，最近一次更新为 12-21。改动为 opt-in 且不引入新依赖（Brave 仍为默认），合入风险较低，建议给出评审结论或明确反馈，避免外部贡献者流失。

**② [PR #1424] docs(mcp)：无密钥 streamable-http 服务示例** — 当日新开，待评审
- 作者 `pluginmd` | 创建/更新 2026-12-22
- 链接：moltis-org/moltis PR #1424

**③ [PR #1423] feat(web)：session timeline 显示设置** — 当日新开，待评审
- 作者 `madiajijah11` | 创建/更新 2026-12-22
- 链接：moltis-org/moltis PR #1423

**长期未响应 Issue**：今日 Issues 数据为空，无法识别积压 Issue。若确无未关闭 Issue，建议关注是否存在历史 Issue 被静默关闭或反馈渠道迁移的情况。

---

### 健康度小结

| 维度 | 状态 |
|---|---|
| 核心功能推进 | 良好（当日 4 条实质性 PR 合入） |
| 安全性 | 改善（#1341 补齐三条沙箱绕过路径） |
| 社区参与 | 偏弱（Issues 零更新，评论/点赞全为 0） |
| 外部贡献响应 | 需关注（#1358 滞留 12 天） |
| 发布节奏 | 无新版本；CI 提速（#1422）有望改善后续交付周期 |

*本报告仅基于所提供的 GitHub 数据生成，`undefined` 评论字段及 Issues 零更新可能反映数据采集缺口，相关结论已作保守表述。*

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报（2026-12-22）

> 数据来源：CoPaw（github.com/agentscope-ai/CoPaw）GitHub 活动，统计窗口为过去 24 小时。注：所提供数据中 Issue/PR 链接域名为 `agentscope-ai/QwenPaw`，与原仓库名不一致，以下沿用数据原始链接。

---

## 1. 今日速览

过去 24 小时项目保持高强度维护节奏：32 条 Issue 更新（27 条新开/活跃、5 条关闭）与 50 条 PR 更新（19 条待合并、31 条已合并/关闭），无新版本发布。PR 吞吐量（50）显著高于 Issue 更新量（32），且关闭/合并占比达 62%，说明维护者正在积极清库。讨论重心集中在 **2.3.1 版本的移动端/Relay 连接故障** 与 **记忆检索、上下文注入** 两条主线；同时出现一名贡献者（Jack4A）单日提交大量小粒度修复 PR 的“批量清扫”现象。整体活跃度评估：**高**，但新开 Issue 数量偏高（27）且多数为稳定性问题，项目健康度存在一定压力。

---

## 2. 版本发布

本周统计窗口内**无新版本发布**（0 个 Release）。当前社区反馈主要围绕 2.3.0.post1 / 2.3.1 与 main 分支进行。

---

## 3. 项目进展

今日关闭/合并 31 条 PR，其中以下条目对项目推进较具代表性：

| PR | 状态 | 内容 |
|---|---|---|
| [#9438](https://github.com/agentscope-ai/QwenPaw/pull/9438) | CLOSED | 技能详情页对畸形 frontmatter 的 YAML 解析失败增加告警，统一两个技能读取器的解析逻辑，避免描述静默丢失 |
| [#9437](https://github.com/agentscope-ai/QwenPaw/pull/9437) | CLOSED | 修复 Creator 图片工具 API Key 无法清空的问题，支持回退到环境变量，解除表单校验阻断 |
| [#9093](https://github.com/agentscope-ai/QwenPaw/pull/9093) | CLOSED | 统一侧边栏“新建任务”按钮样式，与其余导航 UI 的 soft-accent 风格对齐 |

上述三条均以 `Close-and-review-later` 或样式统一方式关闭，属体验打磨类收尾。**需注意**：本统计窗口内关闭的 PR 多以“延后评审”关闭而非合并落地，实际功能推进幅度有限，净前进量以维护性修复为主。

---

## 4. 社区热点

按评论数排序的焦点讨论：

1. **[#8071](https://github.com/agentscope-ai/QwenPaw/issues/8071) 插件主题扩展点（22 条评论，10 月 1 日创建）** — Console 主题系统只向**用户**开放调色板，**插件**仍只有 `window.QwenPaw.chat.theme.set(...)` 一个旋钮，提议增加语义 token 覆盖层。这是全站讨论量最高的 Issue，已持续近三个月，反映插件生态开发者对 UI 定制能力的强诉求。
2. **[#7966](https://github.com/agentscope-ai/QwenPaw/issues/7966) 切换 provider 后会话永久损坏（6 条评论，9 月 24 日创建）** — 历史中的 `file://` 媒体 URL 被拒，报 `invalid_parameter_error`，Desktop 2.2.2b3 / Windows ARM64，`qwen3.8-max` 与 `qwen3.8-flash` 报错一致。属长期未闭环的数据兼容问题。
3. **[#9056](https://github.com/agentscope-ai/QwenPaw/issues/9056) NAS 运行卡顿（6 条评论）** — 用户质疑功能膨胀导致内存占用上升、新版本流畅度不及旧版本。
4. **[#9401](https://github.com/agentscope-ai/QwenPaw/issues/9401) 多 Agent 部署使用反馈（5 条评论，12 月 21 日创建）** — 一位运行多 Agent 协作数月的用户集中提交 **21 个平台问题 + 5 个文档问题**，涉及内联 base64 图片块、上下文/compact 触发等，并请求维护者分流为子 Issue（关联 #9295）。这是本周信息密度最高的反馈，值得优先响应与拆解。

**诉求分析**：高热度讨论已从“单点 bug”转向“**插件/多 Agent 场景下的可定制性与上下文成本控制**”，说明项目用户正在从个人试用转向规模化部署。

---

## 5. Bug 与稳定性

按严重程度排序（是否已有 fix PR）：

**P0 — 功能完全不可用**

- **[#9366](https://github.com/agentscope-ai/QwenPaw/issues/9366)（5 评论，👍1）** — 2.3.1 中“Add to phone”二维码流程在 Platform 内嵌 Console 报 403 `Invalid request origin`，同时 relay WS 循环 503。**无 fix PR**。
- **[#9362](https://github.com/agentscope-ai/QwenPaw/issues/9362)（4 评论，👍3，今日 👍 最多）** — 远程访问 Relay WSS 握手在认证通过后持续 503 `UNAVAILABLE`，Console 显示“平台暂时无法完成连接请求”+“本地节点离线”。Desktop 2.3.1 / Windows 10。**无 fix PR**。
- **[#9327](https://github.com/agentscope-ai/QwenPaw/issues/9327)（3 评论）** — 同类 Relay 节点 WSS 端点 503，已排除代理因素，节点卡在 offline。Docker / Linux x86_64。**无 fix PR**。→ 三条独立报告指向**同一 Relay 基础设施故障**，应合并跟踪。

**P1 — 会话/数据受损**

- **[#7966](https://github.com/agentscope-ai/QwenPaw/issues/7966)** — `file://` 媒体 URL 导致会话永久损坏。**无 fix PR，已挂起约 3 个月**。
- **[#9412](https://github.com/agentscope-ai/QwenPaw/issues/9412)（3 评论）** — main@`07d2d45`：后台任务完成通知可能打到错误会话、新建聊天并强制关闭审批。**无 fix PR**。
- **[#9283](https://github.com/agentscope-ai/QwenPaw/issues/9283)** — 容器重建后 `/app/venv` 回退到镜像状态，`qwenpaw-creator` 插件依赖被清空、永久 `failed`。**无直接 fix PR**；[#9319](https://github.com/agentscope-ai/QwenPaw/issues/9319) 为同类问题并已于今日 **CLOSED**，可视为间接缓解。

**P2 — 会话卡死/需手工恢复**

- **[#9377](https://github.com/agentscope-ai/QwenPaw/issues/9377)** — 会话级模型覆盖失效（provider 被禁用）导致对话“石化”，必须在 Console 重选模型。**已有 fix 候选**：[#9389](https://github.com/agentscope-ai/QwenPaw/pull/9389) 让被阻塞会话继承 agent 默认模型。
- **[#9113](https://github.com/agentscope-ai/QwenPaw/issues/9113) — CLOSED**：`qwenpaw task --model` 参数被 builder 丢弃的问题已关闭。

**P3 — 功能异常/体验缺陷**

- **[#9410](https://github.com/agentscope-ai/QwenPaw/issues/9410)** — 创建 GitHub MCP 连接报 503 `MCP client 'GitHub' is saved but not active yet (status=inactive)`。**无 fix PR**。
- **[#9328](https://github.com/agentscope-ai/QwenPaw/issues/9328)** — ChatGPT 订阅 provider 提示缓存命中率为 0，未发送稳定的 session-id 头。**无 fix PR**。
- **[#9332](https://github.com/agentscope-ai/QwenPaw/issues/9332)** — MCP 标签页 UI 未完成/样式不统一。**无 fix PR**。

---

## 6. 功能请求与路线图信号

结合已有 PR 判断落地可能性：

| 需求 | Issue | 关联 PR | 判断 |
|---|---|---|---|
| 技能库列表排序（按名称/更新时间） | [#9373](https://github.com/agentscope-ai/QwenPaw/issues/9373) | [#9429](https://github.com/agentscope-ai/QwenPaw/pull/9429)（Console 页）、[#9436](https://github.com/agentscope-ai/QwenPaw/pull/9436)（Skill Pool，BeiMu-new 提交，size/L） | **高概率**：已有两条 OPEN PR 并行实现，今日刚提，需协调重复劳动 |
| 记忆自动召回的触发门槛与注入预算 | [#9361](https://github.com/agentscope-ai/QwenPaw/issues/9361) | 无直接 PR；[#8472](https://github.com/agentscope-ai/QwenPaw/pull/8472) 在内存检索侧引入 reranker 模型中心（size/XXXL，Under Review，已挂 2 个月） | 需求强烈（实测两字确认词注入约 1.4 万字符），但短期落地不确定 |
| 向 shell 子进程注入按轮次上下文 | [#9341](https://github.com/agentscope-ai/QwenPaw/issues/9341) | 无 | 中等，架构友好但无排期信号 |
| 技能扫描器强化（防伪装 prompt injection、远程 payload 脚本） | [#9179](https://github.com/agentscope-ai/QwenPaw/issues/9179) | 无 | **安全类应优先评估**，用户已给出具体绕过方式 |
| 插件主题语义 token 覆盖层 | [#8071](https://github.com/agentscope-ai/QwenPaw/issues/8071) | 无 | 评论数最高但长期无 PR，属生态能力缺口 |
| Console 流式回复的平滑跟随滚动 | [#9375](https://github.com/agentscope-ai/QwenPaw/issues/9375) | 无 | 低风险体验改进，易纳入 |
| 会话“Loop 模式”默认值记忆 | — | [#9428](https://github.com/agentscope-ai/QwenPaw/pull/9428)（OPEN，size/S） | 已在 PR 队列中 |

此外，[#9430](https://github.com/agentscope-ai/QwenPaw/pull/9430)（uv 虚拟环境自动 bootstrap pip）、[#9433](https://github.com/agentscope-ai/QwenPaw/pull/9433)（离线预览/清理未引用工具输出，size/M）与 [#9388](https://github.com/agentscope-ai/QwenPaw/pull/9388)（Mission worker 隔离）显示**运行时与 CLI 运维能力**是当前开发重心。

---

## 7. 用户反馈摘要

- **性能退化是普遍情绪**：[#9056](https://github.com/agentscope-ai/QwenPaw/issues/9056) 用户直指“当前版本越来越卡，NAS 上操作非常不顺畅”，怀疑功能膨胀推高内存占用。这与多平台问题（Docker / NAS / 容器重建）叠加，指向**轻量与边缘部署场景的适配不足**。
- **移动端/远程访问是最强痛点**：#9366、#9362、#9327 三条独立报告中，两条带 👍，用户已自行完成 OAuth 注册、DPoP 验证、代理排查等深度定位，问题仍出在 Relay 503 —— 说明基础设施侧问题造成了大量无效自助排查。
- **规模化部署用户开始深度参与**：[#9401](https://github.com/agentscope-ai/QwenPaw/issues/9401) 的用户运行多 Agent 协作“数月”，一次性提交 26 条反馈并主动提供脱敏日志、请求分流为子 Issue。这类用户的边际价值高，其反馈质量远超一般 issue。
- **上下文成本敏感度高**：[#9361](https://github.com/agentscope-ai/QwenPaw/issues/9361) 给出量化实测（两字确认词 → 约 1.4 万字符无关记忆），并附带对提示注入面扩大的安全担忧，说明核心用户已具备成本与安全双重意识。
- **安装与升级摩擦**：[#9283](https://github.com/agentscope-ai/QwenPaw/issues/9283)、[#9319](https://github.com/agentscope-ai/QwenPaw/issues/9319) 反映容器/镜像升级会破坏插件依赖；[#9380](https://github.com/agentscope-ai/QwenPaw/pull/9380) 补充 `pip>=26.2.2` 前置依赖到五种语言 README，属对同类摩擦的响应。
- **正向信号**：用户愿意主动重选模型、清理依赖、复现日志，并以“求指正正确用法”的姿态提交反馈（#9401），说明对项目的容忍度与投入度高，但其耐心正被延后的响应消耗（#7966 已挂 3 个月）。

---

## 8. 待处理积压

**长期未响应的 Issue（需维护者分流）**

- **[#7966](https://github.com/agentscope-ai/QwenPaw/issues/7966)** — 创建于 2026-09-24，更新至今，**近 3 个月未修复**，会话损坏属数据级故障，建议提升优先级。
- **[#8071](https://github.com/agentscope-ai/QwenPaw/issues/8071)** — 创建于 2026-10-01，22 条评论、0 个 PR，讨论热度与响应度明显倒挂，需明确“接受/拒绝/长期计划”的结论以维护社区预期。
- **[#9179](https://github.com/agentscope-ai/QwenPaw/issues/9179)** — 创建于 2026-12-09，安全加固类，已明确给出绕过手法，建议尽快排期。

**大体积 PR 长期在队列中**

- **[#8472](https://github.com/agentscope-ai/QwenPaw/pull/8472)** — `size/XXXL`，创建于 2026-10-28，标签 `Under Review`，**已阻塞约 2 个月**。内容为 reranker 模型中心 + 多查询精度历史 + 自动验证，与 #9361 的记忆检索诉求直接相关，是当前记忆检索改进的关键路径。
- **[#9380](https://github.com/agentscope-ai/QwenPaw/pull/9380)** — `first-time-contributor`，创建于 2026-12-20，需尽快给出评审反馈以保留新贡献者。

**并行重复的 PR**

- **[#9429](https://github.com/agentscope-ai/QwenPaw/pull/9429)**（Jack4A，size/S）与 **[#9436](https://github.com/agentscope-ai/QwenPaw/pull/9436)**（BeiMu-new，size/L）同日针对同一 issue #9373 实现技能排序，建议合并取舍，避免两位贡献者做重复工作。

**维护建议**：当前 27 条新开/活跃 Issue 对 19 条待合并 PR 的比例偏高，且稳定性问题集中在 Relay 基础设施与容器升级路径。建议优先归并 #9366 / #9362 / #9327 为单一 Relay 跟踪项，并推动 #9401 拆分为可执行的子 Issue 列表，以控制积压增速。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报 — 2026-12-22

## 1. 今日速览

ZeroClaw 今日保持高强度维护节奏：24 小时内 Issues 更新 34 条（新开/活跃 14、已关闭 20），PR 更新 50 条（待合并 46、已合并/关闭 4），无新版本发布。今日最大主线是**凭证与授权作用域（identity-access）**——从 RFC #12422 到围绕它的 `RFC/feature` 讨论与 5 个以上 XL 规模 PR，形成了项目当前最集中的工作流。PR 侧呈现明显的**高积压、低吞吐**特征：46 条待合并 PR 中大量为 `size:XL` 且带 `needs-author-action` / `status:blocked` 标签，跨 crate 的重构型改动（如 #12919）尤其需要审阅资源。同时多个高严重度数据/安全问题今日关闭，显示缺陷治理在推进。整体健康度评估：**社区输入充沛、路线图清晰，但审阅带宽是主要瓶颈**。

- 数据与链接基准：github.com/zeroclaw-labs/zeroclaw

## 2. 版本发布

无新版本发布（今日 Releases 为 0）。

补充：路线图 Issue #12712（[Roadmap to v1.0.0](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)，作者 JordanTheJet，9 条评论、1 个 👍）持续活跃，明确定义了 v1.0.0 前的发布顺序与目标日期，是下一版本推断的首要依据。

## 3. 项目进展

今日**已合并/关闭** 4 条 PR，其中 1 条明确标记为 CLOSED：

| PR | 内容 | 状态 |
|---|---|---|
| [#12399](https://github.com/zeroclaw-labs/zeroclaw/pull/12399) `fix(runtime): honor peer-group ignore across groups in resolve_peer_set`（ump45nose） | 修复 `resolve_peer_set` 遍历 `peer_groups` 时逐组立刻减去 `ignore` 列表的缺陷，避免后续 grant 把已忽略项重新放回集合。标签为 `domain:security`、`risk:high`、`needs-maintainer-review` | CLOSED |

被关闭的 Issues 推进了多条实际功能与修复线（PR=4、Issue 关闭=20，其中功能类居多）：

- **[#11613](https://github.com/zeroclaw-labs/zeroclaw/issues/11613) CLOSED** — 成本账本丢弃 provider 的 `total_tokens`，导致隐藏推理 token 的模型（如通过 OpenAI-compatible 接管的 Gemini）被低估。属 `observability:/provider:compatible`，关闭意味着计费准确性修复落地。
- **[#7342](https://github.com/zeroclaw-labs/zeroclaw/issues/7342) CLOSED** — Azure OpenAI 支持基于身份的认证（替代 API Key），解决 Azure 订阅安全策略禁止 key 认证的场景。
- **[#11867](https://github.com/zeroclaw-labs/zeroclaw/issues/11867) CLOSED** — task-scoped SSH 复用、确定性清理与 idle watchdog；与今日活跃的 `#12659`（SSH 凭证作用域）形成同一条凭证/工具链路。
- **[#11255](https://github.com/zeroclaw-labs/zeroclaw/issues/11255) CLOSED** — WhatsApp Web 入站图片落盘到 workspace 并以 `[IMAGE:<path>]` 标记交给 agent，对齐 Telegram 已有行为。
- **[#10641](https://github.com/zeroclaw-labs/zeroclaw/issues/10641) CLOSED** — Web 端 Cron 调度字段从单一自由文本输入改为逐字段输入（原 `web/src/pages/Cron.tsx` 无客户端校验与提示）。
- **[#11207](https://github.com/zeroclaw-labs/zeroclaw/issues/11207) CLOSED** — Tsubasa 自定义 provider 的有界配置文档。
- **[#11753](https://github.com/zeroclaw-labs/zeroclaw/issues/11753) CLOSED** — 可配置的确认反应表情（in-progress / done / error，支持按 `[channels]` 全局与按 channel alias 配置，含"撤回 ack 且不添加"模式）。

**整体推进度**：今日关闭面广泛（计费可观测性、Azure 身份认证、SSH 连接生命周期、通道行为一致性、Web 表单体验），属"质量与一致性收口"型进展；而大型新功能仍停留在 PR 待合并阶段，净新增功能产出有限。

## 4. 社区热点

按评论数排序的今日讨论核心：

1. **[#12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) RFC: Scoped use of operator-managed outbound credentials**（30 评论，作者 CastelloBrancoTecnologia，2026-11-14 创建，`type:rfc`、`needs-maintainer-review`、`topic:identity-access`）
   问题陈述：运营者需要授权 agent 对某服务执行任务，但不向上层披露底层凭证。这是今日乃至近期的**最大热点**，30 条评论说明设计争议密集，且 `needs-maintainer-review` 表明等待维护者定论。
   诉求分析：这不仅是安全需求，更是产品形态需求——把凭证从"agent 可见的字符串"变为"运营者授权的作用域"。围绕它已派生：HTTP/SSH 基础已合并、浏览器侧独立授权 PR #12596、OpenBao 配置 PR #12481、外部云 vault 配置 PR #12482。

2. **[#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) [Tracker]: Roadmap to v1.0.0**（9 评论，1 👍，`status:no-stale`）
   诉求分析：社区关注 v1.0.0 的时间表与次序，评论热度说明用户希望把散乱的功能请求纳入可见版本计划。

3. **[#12690](https://github.com/zeroclaw-labs/zeroclaw/issues/12690) RFC: Remote Files tool with native host integration and scoped credential grants**（8 评论）
   诉求：opt-in 的 Rust Remote Files 工具，运营者在 WebUI 注册命名远程根目录，agent 只通过 alias 和相对路径引用，权限受根目录约束。已对应 PR [#12695](https://github.com/zeroclaw-labs/zeroclaw/pull/12695)（scoped WebDAV 操作）。

4. **[#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) [Feature]: Write-only WebUI credential management and scoped secret references**（8 评论）
   摘要中的依赖图明确：**bounded HTTP 与 agent-backed SSH 基础已合并**，六个更广的凭证消费方仍处于 draft，等待 Core 的正式决策。这条依赖图是判断"哪些功能即将落地"的最佳信号。

5. **[#3672](https://github.com/zeroclaw-labs/zeroclaw/issues/3672) [Feature]: Workspace file and memory change history**（7 评论，`status:accepted`、`risk:high`、`tool:file`、`tool:memory`）
   背景值得注意：workspace 设计鼓励 agent 自我修改（脚手板模板写"This file is yours to evolve"，`AGENTS.md` 指示行为变更要写入文件），因此**缺少变更历史**被反复提出，与今日 Bug #13308（`memory clear` 误删其它 agent 记忆）形成直接呼应——可审计性与可回滚性是同一诉求的两面。

6. **[#12447](https://github.com/zeroclaw-labs/zeroclaw/issues/12447) Wazuh investigation tool**（6 评论）：opt-in Wazuh 调查集成、原生 Rust 工具 + SIEM helper、WebUI 运营者连接管理、有界只读操作与可选告警触发，复用 ZeroClaw 现有授权机制。

**趋势判断**：热点高度集中在"作用域授权 + 可审计性 + 通道一致性"三条线上，反映用户正从"能不能用"转向"敢不敢在生产用"。

## 5. Bug 与稳定性

按严重程度排列今日涉及的问题：

**S0 — 数据丢失 / 安全风险**

- [#13308](https://github.com/zeroclaw-labs/zeroclaw/issues/13308) **[CLOSED] `memory clear` 删除其它 agent 的同名 key 记忆**（作者 yakumo-hx，创建 2026-12-13）
  SQLite 后端下两个 agent 可各自存储同名 key，而 `zeroclaw memory clear` 仅按 key 删除，会连带删除另一个 agent 的行。属真实数据丢失。**今日已关闭**（无明确 fix PR 链接在数据中）。
- [#12922](https://github.com/zeroclaw-labs/zeroclaw/issues/12922) **[OPEN] Slack / Discord / Lark 等通道的审批提示把模型生成的参数渲染为 markup**（作者 CjS77）
  作者自评为"S0 (?)，但实际没听起来那么严重"，并说明利用需要模型已经读取到相关内容。**已有对应修复 PR [#13561](https://github.com/zeroclaw-labs/zeroclaw/pull/13561)**（作者 manelsen，`fix(channels): render approval arguments as inert text`，新增共享 `crates/zeroclaw-channels/src/approval_args.rs`，`inert_code` 渲染非空行），状态 OPEN、带 `needs-author-action`、`risk:medium`。

**功能性 Bug（未标 S 级）**

- [#13493](https://github.com/zeroclaw-labs/zeroclaw/issues/13493) **[CLOSED] 定时提醒在无投递目的地时仍声称"会送达聊天"**（作者 YaoAnthony，创建 2026-12-19）
  用户实测：在某开启调度的聊天、但未设置默认投递目的地的情况下设置了两条每日提醒（维生素 D 晚 8 点、另一条早 7 点），ZeroClaw 均确认已设置，用户追问后发现问题。属"静默失败 + 虚假确认"的信任型缺陷。
- [#12607](https://github.com/zeroclaw-labs/zeroclaw/issues/12607) **[OPEN] 记忆召回漏掉已保存事实、存入错误答案、纠正后保留两个版本**（作者 jamesdwilson，创建 2026-11-20，仅 1 评论）
  来自 Telegram 对话的时间线复现，是**记忆子系统一致性**问题，无 fix PR。与 #3672 的历史/可审计诉求同类。
- [#13132](https://github.com/zeroclaw-labs/zeroclaw/issues/13132) **[CLOSED] OpenAI TTS provider 回退到 `tts-1`**，而 OpenAI 将于 **2027-01-06** 关停该模型。涉及 `crates/zeroclaw-providers/src/tts.rs`。作者自评"今天严重度低（TTS 默认关闭），但到 2027-01-06 对受影响配置会变成硬失败"。今日关闭，属时效性隐患的提前清理。

**关联的稳定性修复 PR（待合并）**

- [#12478](https://github.com/zeroclaw-labs/zeroclaw/pull/12478) `fix(providers): account for Anthropic fallback attempts`（vrurg，OPEN）— 保留每模型的 Anthropic 服务端 fallback 用量，使每次上报的尝试按实际模型计账一次。与今日关闭的 #11613（计费低估）同属成本准确性主题。
- [#12399](https://github.com/zeroclaw-labs/zeroclaw/pull/12399) — 已关闭，修复 peer-group 忽略规则被后续授权覆盖的越权风险。

**风险提示**：今日已有两处 S0 级问题（跨 agent 记忆误删、审批参数渲染），二者均指向**边界隔离不足**。另 #11541（[发送 Anthropic 配置的 extra_headers](https://github.com/zeroclaw-labs/zeroclaw/pull/11541)，`risk:high`、`status:blocked`、`risk:manual`）长期阻塞，属安全相关待决项。

## 6. 功能请求与路线图信号

结合已有 PR 判断可能进入下一个发布的内容：

**高置信度（基础已合并或已有对应 PR）**

- **Remote Files / scoped 文件操作**：[#12690](https://github.com/zeroclaw-labs/zeroclaw/issues/12690)（RFC，8 评论）+ [#12695](https://github.com/zeroclaw-labs/zeroclaw/pull/12695)（scoped WebDAV operations，OPEN，XL）。PR 摘要提到所需 CI 前置 #13487 与平台修复 #13490 **已合并并集成**，说明推进条件正在满足。
- **WebUI 凭证管理与 secret 引用**：[#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) + [#12481](https://github.com/zeroclaw-labs/zeroclaw/pull/12481)（OpenBao 配置）+ [#12482](https://github.com/zeroclaw-labs/zeroclaw/pull/12482)（1Password Connect / Azure Key Vault / AWS Secrets Manager / Google Secret Manager 的运营者侧创建与轮换）。摘要明确"bounded HTTP 基础 #12408 已合并"。
- **SSH 凭证作用域**：[#12659](https://github.com/zeroclaw-labs/zeroclaw/pull/12659)（把密码与 TOTP 认证绑定到 vault grants）已在 OPEN 状态集成 #13487/#13490 的平台修复；配套的 SSH 生命周期 Issue [#11867](https://github.com/zeroclaw-labs/zeroclaw/issues/11867) 今日已关闭。
- **浏览器侧授权独立化**：[#12596](https://github.com/zeroclaw-labs/zeroclaw/pull/12596)（username/password 与 TOTP 独立作用域，依赖 #12517；native SSH 基础 #12438 已合并；RFC #12422 为作用域决策归属）。

**中等置信度（功能请求已 accepted 但缺 PR）**

- **Workspace 文件与记忆变更历史**：[#3672](https://github.com/zeroclaw-labs/zeroclaw/issues/3672)，`status:accepted`、`priority:p2`、`risk:high`，自 2026-03-16 起仍 OPEN，7 条评论。内部需求（agent 自我修改是设计鼓励的行为）强烈，但缺实现 PR。
- **Wazuh 调查集成**：[#12447](https://github.com/zeroclaw-labs/zeroclaw/issues/12447)，复用现有授权机制，属安全运营场景扩展。
- **Goal Mode 路线图**：[#10341](https://github.com/zeroclaw-labs/zeroclaw/issues/10341)（tracker，3 评论，引用 #8303、#9702 已接受的 V1/V2 决策，V3 保持可见但不预批准），`risk:high`、`topic:goal-mode`。

**今日新增 PR 指示的新方向**

- **记忆后端扩容**：[#13587](https://github.com/zeroclaw-labs/zeroclaw/pull/13587) 为 PostgreSQL 后端加 pgvector 混合召回（`vector_enabled = true` 时 store 写 embedding、执行真实 pgvector 余弦召回）；[#12807](https://github.com/zeroclaw-labs/zeroclaw/pull/12807) 增可选 MariaDB 后端（`mysql` 配置别名，含关键词召回，带 `needs-author-action`）。两者均为 zhek 提交，显示**企业既有数据库栈适配**是明确需求。
- **Provider 扩展**：[#13592](https://github.com/zeroclaw-labs/zeroclaw/pull/13592) 内置 AIGROW（`https://aigrow.gg/v1`，OpenAI-compatible）；[#13593](https://github.com/zeroclaw-labs/zeroclaw/pull/13593) 把 Gainflow 作为 `web_search_tool` 的可选后端（`search_provider = "gainflow"`）。
- **Web 端多 agent 可辨识性**：[#13594](https://github.com/zeroclaw-labs/zeroclaw/pull/13594) 支持 `agents.<alias>.avatar`，解决"多 agent workspace 里每个标签和会话都是同一个机器人图标"的体验问题。

**纳入下一版本的判断**：凭证作用域系列（#12422 派生链）与 Remote Files 是当前唯一具备"已合并基础 + 在飞 PR + 明确依赖图"三项条件的候选；记忆后端与 provider 扩展属增量可选特性，门槛较低但均需 XL 审阅。

## 7. 用户反馈摘要

**真实痛点**

- **静默失败最伤信任**：#13493 用户的核心不满不是提醒没送达，而是 ZeroClaw **确认"已设置"却无投递目的地**；用户不得不主动追问"我真的会收到吗"。这是"虚假成功"型反馈的典型。
- **记忆不可靠、不可追溯**：#12607 用户带着完整时间线报告"召回漏事实 → 存错答案 → 纠正后两个版本都留着"；#13308 则是清除操作跨 agent 误删。两例合起来说明**记忆子系统的正确性与可隔离性是被反复质疑的部分**。
- **缺少变更历史直接影响可管理性**：#3672 指出 workspace 模板明写 *"This file is yours to evolve"*，而 `AGENTS.md` 要求行为变更必须写入文件 IMMEDIATELY——即产品主动引导 agent 自我改写，却不提供 diff/回滚。用户诉求是**让这项设计可控**。
- **多 agent 使用场景的辨识成本**：PR #13594 的动机描述"每个标签和会话都是同一个 robot 图标"，说明多 agent workspace 已是常见用法但可辨识性不足。

**开发者/贡献者侧反馈**

- [#12518](https://github.com/zeroclaw-labs/zeroclaw/issues/12518)（`status:blocked`）中贡献者明确表示：**GitHub 拒绝其账户更新 assignee 的权限**，请求维护者将 owner 正式指派给自己；并承诺在原生 Rust broker 达到 parity 后退役 Python SSH task helper。这是流程性摩擦，非产品缺陷，但影响贡献者体验与退休计划推进。
- 贡献者反复在 PR 摘要中标注"依赖 #xxx / 已合并 #xxx / 需 Core 决策"，说明**协作依赖链已相当密集**，审阅决策是主要等待项而非实现问题。

**满意点**：多起功能请求在关闭时已实现（WhatsApp 图片对齐 Telegram、Cron 表单分字段、Azure OpenAI 身份认证、可配置 ack 表情），显示维护者对小颗粒、用户可见的体验改进响应积极。

## 8. 待处理积压

需维护者优先关注：

| 项目 | 类型 | 积压时长 | 阻塞原因 |
|---|---|---|---|
| [#12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) Scoped outbound credentials RFC | RFC | 创建 2026-11-14，已 38 天，30 评论 | `needs-maintainer-review`；它是 #12659、#12690、#12373、#12481、#12482、#12596 的共同决策上游，**不决则整条链无法合并** |
| [#3672](https://github.com/zeroclaw-labs/zeroclaw/issues/3672) Workspace 文件与记忆变更历史 | Feature（accepted） | 自 2026-03-16，逾 9 个月 | 无实现 PR；`risk:high` + `priority:p2` 可能被持续推迟 |
| [#10341](https://github.com/zeroclaw-labs/zeroclaw/issues/10341) Goal Mode 实现 roadmap | Tracker | 自 2026-08-25 | V1/V2 已接受但批处理推进中，V3 明确未预批准 |
| [#12919](https://github.com/zeroclaw-labs/zeroclaw/pull/12919) refactor(session): API 与 kernel 归属边界 | PR（OPEN, XL） | 创建 2026-12-02 | 跨 agent/channel/gateway/runtime/tool/cli 的契约迁移，审阅成本极高，`dependencies` + `size:XL` |
| [#11541](https://github.com/zeroclaw-labs/zeroclaw/pull/11541) 发送 Anthropic 配置的 extra_headers | PR（OPEN, blocked） | 自 2026-10-05，逾 2 个月 | `status:blocked`、`risk:high`、`risk:manual`；功能描述为"原生 Anthropic 配置接受 `extra_headers` 但 factory 将其丢弃"，是明确的配置失效 |
| [#12807](https://github.com/zeroclaw-labs/zeroclaw/pull/12807) MariaDB memory 后端 | PR（OPEN, XL） | 自 2026-11-29 | 带 `needs-author-action`，需作者响应 |
| [#12518](https://github.com/zeroclaw-labs/zeroclaw/issues/12518) 退役 Python SSH helper | follow-up | 自 2026-11-17 | `status:blocked`；需维护者指派 assignee（贡献者无权限） |
| [#12607](https://github.com/zeroclaw-labs/zeroclaw/issues/12607) 记忆召回/误存/版本并存 | Bug | 自 2026-11-20，仅 1 评论 | 无 fix PR、无标签可见；与已关闭的 #13308 同属记忆一致性问题，建议合并治理 |

**维护者行动建议（基于今日数据的优先级）**：① 就 #12422 给出作用域凭证的范围决策，解阻至少 5 个在飞 PR；② 处理 #11541 的 `risk:manual` 判定与 #12518 的 assignee 权限；③ 为 #12607 补充分级标签并判断是否与 #13308 的修复模式同类；④ 为 46 条待合并 PR 建立分批审阅队列，优先清 `needs-author-action` 与 `size:M/L` 项以提升合并吞吐。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*