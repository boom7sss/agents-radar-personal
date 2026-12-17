# OpenClaw 生态日报 2026-12-17

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-17 16:39 UTC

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

# OpenClaw 项目动态日报 — 2026-12-17

## 1. 今日速览

- 项目保持极高活跃度：过去 24 小时 Issues 更新 500 条（新开/活跃 256，已关闭 244），PR 更新 500 条（待合并 211，已合并/关闭 289），发布 2 个版本，属典型的高吞吐开源项目水平。
- 维护者 @vincentkoc、@steipete、@eleqtrizit 与 @roboclaw-bot 是今日主要贡献者，核心工作集中在 Gateway 启动稳定性、会话状态正确性、缓存命中率统计与安全边界收紧。
- 稳定性信号偏紧：多个 P1/crash-loop 类问题（#219387、#181120、#211588、#179698）仍处开放状态且无 fix PR，涵盖 Gateway 内存、主线程阻塞、磁盘回收失效等。
- 功能侧出现新方向信号：Mistral 5 Flash/Nano 支持（PR #226152）、MCP OAuth 预注册客户端（#116052）、Active Memory 插件化升级决策（#151178）等，均在讨论推进中。
- 整体健康度评估：**活跃但存在技术债堆积**——大量 stale/P2 议题（部分自 2026-07 起），需要维护者集中排期。

---

## 2. 版本发布

### v2026.12.15-beta.3

- **Gateway 启动可靠性修复**：大 session store 场景下 Gateway 可稳定启动，且后台 prewarm 中断 model preparation 时不再失败（#223582、#218343，相关 #218309）。作者 @steipete，致谢 @SunnyShu0925、@vincentkoc、@alexph-dev。
- 摘要中另提及“编辑 one-time watcher 时……”的修复描述在数据中被截断，无法确认完整内容。
- 破坏性变更与迁移注意事项：**数据中未提供**。

### v2026.12.14

- **会话删除精确匹配**：删除会话时现在会删除你选中的那个精确 key，即使另一会话仅大小写不同（#223781，@vincentkoc）。
- **运行时不可用的显式提示**：若某聊天的已保存 runtime 不可用，OpenClaw 会明确告知，而非在切换模式时静默切换运行时（描述截断）。
- 破坏性变更与迁移注意事项：**数据中未提供**。

> 说明：两个 release 均未描述破坏性变更；如需升级，建议关注上述行为变更（会话删除精确匹配、runtime 不再静默切换）。

---

## 3. 项目进展

今日合并/关闭 289 个 PR，其中数据中明确标注为 CLOSED 且有实际内容的高价值条目：

| PR | 内容 | 影响 |
|---|---|---|
| [#226141](https://github.com/openclaw/openclaw/pull/226141) | 允许 agent 在“Ask me”/“Auto-review”会话（如 managed worktree 上新会话）的 Codex runtime 中回读被截断的大型工具输出 | 修复工具输出被截断后无法读取“Full output”文件的可用性问题，P2/security |
| [#225556](https://github.com/openclaw/openclaw/pull/225556) | 导入 workspace dotenv 文件时过滤 Node compile cache 设置，仅保留在受信环境；worker cache 继承不变 | 安全加固，缩小工作区注入面 |
| [#226149](https://github.com/openclaw/openclaw/pull/226149) | ACPX 在重试中保留未测量的 cache input，避免计数器缺失被当作“已测量为零” | 成本/用量归因准确性 |

**整体推进评估**：合并流主要推进“安全边界收紧 + 用量统计准确性 + 本地/子系统可用性”三条线，属于稳定性维护期而非大功能落地期。PR #226150、#226167、#226169、#226146、#226154、#226163 等仍为 OPEN 状态，方向同上。

---

## 4. 社区热点

按评论数排序的高热议题（数据中未提供逐条 👍 详情，反应数普遍为 0）：

1. **[#164294](https://github.com/openclaw/openclaw/issues/164294)**（47 评论，OPEN，P2）— Gateway 状态库 `state/openclaw.sqlite` 的 WAL auto-checkpoint 自启动起每次都被 in-process reader 阻塞，**从未完成**。自 2026-10-03 起持续至今，标签含 `clawsweeper:needs-maintainer-review`。
2. **[#191944](https://github.com/openclaw/openclaw/issues/191944)**（41 评论，OPEN，stale）— macOS Intel x64 上 `openclaw gateway stop` 与 `stop --force` 均以 `ServiceInspectionError: Process ancestry could not be fully inspected` 失败；被标记需安全审查。
3. **[#192547](https://github.com/openclaw/openclaw/issues/192547)**（33 评论，OPEN，P2，impact:crash-loop）— 受限 ARM64 主机（1 GiB cgroup、无 swap、单 CPU、Node 24.22.1）上 Gateway ready 后于首个真实模型响应前 OOM。
4. **[#181662](https://github.com/openclaw/openclaw/issues/181662)**（24 评论，OPEN，P2）— npm 全局安装下 `openclaw update` 使受管 Gateway 停止约 19 分钟，停机时间随版本增长。
5. **[#141172](https://github.com/openclaw/openclaw/issues/141172)**（19 评论，OPEN，P2，impact:session-state）— 在首次 session commit 前死亡的 run 永久泄漏 `agent.run.started`，trajectory flush 外键失败、`appendTranscriptEventSync` 抛 `session-entry-missing`。
6. **[#127195](https://github.com/openclaw/openclaw/issues/127195)**（18 评论，OPEN，diamond lobster）— 11 个文件 16 处调用点抛出**完全相同的** `Session "<key>" changed while starting work. Retry.`，无 reason code，生产环境不可诊断。

**背后诉求**：热点议题高度集中在“**可观测性缺失**”与“**不可诊断的失败模式**”——用户反复强调无法从生产输出/收据判定失败原因（#127195、#160494、#141172），并要求可检查的中间状态（#179685）。这说明社区当前最强的痛点是运维可见性，而非缺少功能。

---

## 5. Bug 与稳定性

### P1 / 崩溃与回归（均无 fix PR，需优先处置）

- **[#219387](https://github.com/openclaw/openclaw/issues/219387)**（OPEN，P1，12-12 新建）— 2026.12.10 `lean` profile 下，每次后台 usage-refresh 失败都会替换共享 worker host 并使无关轮次失败（“The database connection was lost”），标签 `needs-live-repro`。**属回归**。
- **[#211588](https://github.com/openclaw/openclaw/issues/211588)**（OPEN，P1，crash-loop）— 2026.12.1（macOS，Node 26.14）中，agent 运行期加载插件会在 Gateway 主线程同步重拷贝并哈希全部插件包及依赖闭包，造成 **2.5–11.7 s 停顿**。
- **[#181120](https://github.com/openclaw/openclaw/issues/181120)**（OPEN，P1，crash-loop）— macOS Gateway 间歇无响应，主线程阻塞于关闭 worker MessagePort，需重启。
- **[#179698](https://github.com/openclaw/openclaw/issues/179698)**（OPEN，P1，source-repro）— 自 2026.10.1 起（源于 #161806），隔离 cron 轮转被 `usageFamilySessionIds` 钉住，`maxDiskBytes` 永远无法回收 cron 历史。
- **[#121558](https://github.com/openclaw/openclaw/issues/121558)**（OPEN，P1，maintainer，data-loss）— cron 隔离运行在 `claude-cli` agent 上把模型运行叙述（“Connected. Let me pull the daily summaries…”）并入最终播报消息。**已有 linked PR 开放**。

### P2 / 功能正确性与数据完整性

- **[#164294](https://github.com/openclaw/openclaw/issues/164294)** WAL auto-checkpoint 永不完成（见上文）。
- **[#191944](https://github.com/openclaw/openclaw/issues/191944)** macOS gateway stop 失败。
- **[#192547](https://github.com/openclaw/openclaw/issues/192547)** ARM64 内存受限 OOM。
- **[#181662](https://github.com/openclaw/openclaw/issues/181662)** 更新停机 ~19 分钟。
- **[#141172](https://github.com/openclaw/openclaw/issues/141172)** run 泄漏 `agent.run.started`。
- **[#160494](https://github.com/openclaw/openclaw/issues/160494)** 持久 session 绑定 cron 在 session 轮转时被 admission 拒绝且重试重复被拒（message-loss）。
- **[#194662](https://github.com/openclaw/openclaw/issues/194662)** 通知桥触发的 wake 会**凭空生成发送者**，主 session 继续维护该虚构线程（data-loss）。
- **[#211218](https://github.com/openclaw/openclaw/issues/211218)** 2026.12.1 后 GitHub 发布失败：实时 SQLite schema 缺 `verified_email_json` 列（source-repro）。
- **[#182143](https://github.com/openclaw/openclaw/issues/182143)** memory search sqlite-vec KNN 对每个候选重算 `vec_distance_cosine`，650 向量索引约 1 s/查询。
- **[#194164](https://github.com/openclaw/openclaw/issues/194164)** Gateway 启动后不自动建索引，需 agent 主动调用 `memory_search` 才创建 indexing manager（2026.10.10）。
- **[#210881](https://github.com/openclaw/openclaw/issues/210881)** 2026.12.1 起编辑被隔离的 MEMORY.md/USER.md 不按文档恢复。

### P3 / UX 摩擦

- **[#192688](https://github.com/openclaw/openclaw/issues/192688)** Telegram 群内空 final 会向群发送“OpenClaw couldn't finish this request”而非保持沉默。

### 今日新增的修复 PR（OPEN，待合并）

- **[#226161](https://github.com/openclaw/openclaw/pull/226161)**（P1，data-loss）— 修复 `openclaw memory forget --session <id>` 会连带删除 MEMORY.md 中无关内容的问题（关闭 #226159）。
- **[#226163](https://github.com/openclaw/openclaw/pull/226163)**（message-loss）— 已禁用的 IRC 账号/频道不再能发出站消息。
- **[#226158](https://github.com/openclaw/openclaw/pull/226158)**（auth-provider）— Talk 回复使用已保存的 voice model（ElevenLabs Flash）而非回退到 Multilingual v2。
- **[#226150](https://github.com/openclaw/openclaw/pull/226150) / [#226167](https://github.com/openclaw/openclaw/pull/226167)** — 缓存命中率改为基于已测量输入计算（900 读数 / 100 其他测量 / 1000 未测量应显示 90% 而非 45%）。
- **[#226168](https://github.com/openclaw/openclaw/pull/226168)** — 修复 Linux Quick Chat 在 Stop/Start Gateway 后重试同一草稿导致重复运行。
- **[#226152](https://github.com/openclaw/openclaw/pull/226152)** — Mistral 5 Flash/Nano 支持（原错误提供 Medium reasoning，且两模型拒绝自动标题所用的 `temperature: 0`）。
- **[#226146](https://github.com/openclaw/openclaw/pull/226146)** — Bedrock 固定输出宽度模型校验 + Titan Multimodal 嵌套 output length 修复。
- **[#225691](https://github.com/openclaw/openclaw/pull/225691)**（XL）— Linux 终端与服务配置目录（`XDG_CONFIG_HOME`）不一致时无法发现已安装 Gateway。
- **[#225622](https://github.com/openclaw/openclaw/pull/225622)** — `GOOGLE_CLOUD_LOCATION` 仅限受信环境来源（安全加固）。
- **[#226165](https://github.com/openclaw/openclaw/pull/226165)** — 移除设备最后一个 role 时复用同一配对清理流程。

---

## 6. 功能请求与路线图信号

| 需求 | Issue | 判断 |
|---|---|---|
| 允许 operator 覆盖模型请求失败的用户可见文案（billing/rate_limit/auth/overloaded 目前为固定英文句子） | [#167341](https://github.com/openclaw/openclaw/issues/167341) | 端侧运营痛点明确，成本低；标签 `needs-product-decision`，尚在产品决策阶段 |
| memory FTS 增加 CJK bigram tokenizer（trigram 对 2 字中文查询 0 命中） | [#170997](https://github.com/openclaw/openclaw/issues/170997) | 有 source-repro + linked PR，**纳入下一版本可能性中等偏高** |
| Active Memory 将 escalation 决策下放给插件 provider（决定是否进入 deep recall） | [#151178](https://github.com/openclaw/openclaw/issues/151178) | 已有 linked PR 开放，架构选择明确，**可能性中等** |
| 多个 policy alias 解析到同一已配置模型 | [#140213](https://github.com/openclaw/openclaw/issues/140213) | 有决策包，P3，优先级低 |
| MCP OAuth 支持预注册客户端（authorization_code），面向无 Dynamic Client Registration 的 auth server | [#116052](https://github.com/openclaw/openclaw/issues/116052) | 有安全/认证维度 + 3 👍，**明确的企业接入阻塞点**，值得排期 |
| IMAP 持久化处理交接与可检查的逐消息结果 | [#179685](https://github.com/openclaw/openclaw/issues/179685) | 用户自述为小型 opt-in 可靠性增强，与“可观测性”主线一致 |
| cron 增加 `--until` / `--max-runs` 与累计运行计数 | [#130247](https://github.com/openclaw/openclaw/issues/130247) | 调度器无终止条件的明确缺口 |

**会话/记忆类信号**：CJK 搜索（#170997）与 Active Memory 插件化（#151178）最贴近“个人 AI 助手”主干体验，且均有 linked PR；Mistral 5 与 Bedrock 修复（PR #226152/#226146）显示模型适配层在持续扩张。

---

## 7. 用户反馈摘要

**主要痛点**

- **运维可见性严重不足**：多个长期议题反复表述“我无法从安装环境判定是哪个 guard 拒绝的”“收据只带共享字符串”“我不猜”（#160494、#127195、#141172）。这是社区最高频的不满。
- **更新/重启成本过高**：npm 全局安装下每次 update 停机约 19 分钟且逐版本增长（#181662）；Linux Quick Chat 在 Gateway 重启后重复执行请求（PR #226168）；升级到 2026.12.1 后 GitHub 发布因缺列直接失败（#211218）。
- **升级引入的行为回退**：2026.10.1 起 cron 历史无法被磁盘预算回收（#179698）；2026.12.1 起编辑被隔离的记忆文件不再恢复（#210881）；2026.12.10 `lean` profile 下无关轮次被连带失败（#219387）。用户明确指出“worked before, now fails”。
- **成本/用量不可归因**：委托 ACP 子 run 的 token 与费用不计入 tasks ledger，父轮 $0.04 vs 子 run $14.14（#130257）；缓存命中率在重试缺少 telemetry 时被稀释（PR #226150/#226167 正在修）。
- **资源受限环境不友好**：ARM64 1 GiB 环境启动后 OOM（#192547）；20 个 agent 的 Windows 主机空闲时持续消耗 100–170% 单核（#192496，已关闭但用户称现象仍在）。
- **隐私/安全取向明显**：用户关注 OAuth 无 DCR 场景（#116052）、token 无法清除的死循环（#189206，已关闭）、认证/授权类议题普遍带 `needs-security-review` 或 `impact:security`。

**满意/有效之处**

- 记忆隔离机制（MEMORY.md/USER.md 被排除自动上下文）被用户认真跟进并期待文档化恢复路径（#210881）；memory forget 导致误删的 bug 已在上游开出 P1 修复 PR（#226161）。
- 会话删除精确匹配、runtime 不可用显式提示（v2026.12.14）属于用户可直接感知的体验改善方向。
- 浏览器 subagent 标签清理、插件加载主线程阻塞等议题均有具体复现与量化数据（2.5–11.7 s、~1 s/查询），说明用户群技术密度高，反馈质量好。

---

## 8. 待处理积压（建议维护者重点关注）

**最长期未解决的高价值议题**

- **[#116052](https://github.com/openclaw/openclaw/issues/116052)** — 创建 2026-07-29（近 5 个月），11 评论，3 👍，唯一带 `impact:security` + `impact:auth-provider` 的功能缺口；标注 `needs-security-review` 与 `needs-product-decision`。
- **[#141172](https://github.com/openclaw/openclaw/issues/141172)** — 2026-09-07，session 状态泄漏与 transcript FK 失败，19 评论仍 OPEN，`no-new-fix-pr`。
- **[#127195](https://github.com/openclaw/openclaw/issues/127195)** — 2026-08-21，17 评论，`diamond lobster` 评级但缺产品决策，导致生产不可诊断。
- **[#130257](https://github.com/openclaw/openclaw/issues/130257) / [#130247](https://github.com/openclaw/openclaw/issues/130247)** — 2026-08-26 同日提交的成本归因与 cron 终止条件，均 17 评论、均标注 `fix-shape-clear`（前者）却仍待 `needs-maintainer-review`。
- **[#164294](https://github.com/openclaw/openclaw/issues/164294)** — 创建 2026-10-03，47 评论为今日最高，但仍 `needs-info` + `needs-maintainer-review`；WAL checkpoint 永不完成属长期后台健康隐患。

**需决策的关键阻塞**

- **[#184803](https://github.com/openclaw/openclaw/issues/184803)**（CLOSED，Talk 关闭 spoken task receipt）、**[#192496](https://github.com/openclaw/openclaw/issues/192496)**（CLOSED，空闲 CPU 占用）、**[#189206](https://github.com/openclaw/openclaw/issues/189206)**（CLOSED，设备 token 清除死循环）——三者在关闭时用户均报告现象仍存或路径未打通，建议复核关闭理由是否完备。

**PR 侧**

- **[#138596](https://github.com/openclaw/openclaw/pull/138596)**（OPEN，P1，XL，stale）— 让 CLI/子进程 agent 的委托 `openclaw.chat` 可工作；自 2026-09-04 起滞留，状态 `needs proof`。
- **[#195298](https://github.com/openclaw/openclaw/pull/195298)**（OPEN，P1）— 防止大量 usage refresh 突发饿死 agent admission，修复 #195270；自 2026-11-08 等待。
- **[#225691](https://github.com/openclaw/openclaw/pull/225691)**（OPEN，XL，`waiting on author`，含 `merge-risk: compatibility`）— Linux Gateway 发现逻辑，影响 lifecycle/reinstall/audit/backup/recovery 多条路径。

> 数据说明：PR 评论数在本份数据中标注为 `undefined`，故 PR 侧仅能按标签、状态与滞留时长排序；建议后续补齐 PR 互动指标以支持更精确的热度判断。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比报告

**日期：2026-12-17** ｜ 数据口径：各项目当日 GitHub 活动快照（Issues/PR/Release 计数与条目内容）

---

## 1. 生态全景

个人 AI 助手类开源项目正在从“功能竞赛”转入“可靠性竞赛”：今日没有一个项目发布大功能，全部头部项目的合并流都指向稳定性、安全边界与可观测性。同时生态出现明显的**安全审计共振**——同一个报告者 `Tardfyou` 在 PicoClaw、NullClaw、IronClaw 三个项目同期提交了同类 shell/审批绕过缺陷，说明社区已开始以对抗性测试的方式检验 agent 护栏。活跃度则高度分化：OpenClaw（500 级 PR/Issue 更新）与 ZeroClaw（72 条更新）、NanoBot（48 条）形成第一梯队，而 TinyClaw、ZeptoClaw 当日零活动、Moltis/NullClaw/PicoClaw 处于个位数。共识痛点集中在三处：**工具结果保真度、上下文/成本可控性、失败的可诊断性**，而非缺少新能力。

---

## 2. 各项目活跃度对比

| 项目 | Issue 更新（新开/活跃 · 关闭） | PR 更新（待合并 · 合并/关闭） | Release | 健康度评估 |
|---|---|---|---|---|
| **OpenClaw** | 500（256 · 244） | 500（211 · 289） | 2（v2026.12.15-beta.3、v2026.12.14） | 极高活跃；4 项 P1 无 fix PR，技术债与 stale 议题堆积（最早自 2026-07） |
| **ZeroClaw** | 22（17 · 5） | 50（29 · 21） | 0 | 高吞吐、闭环快；多个 `risk:high` XL PR 滞留 1–4 个月；2 项 S1 中有 1 项未修 |
| **NanoBot** | 11（8 · 3） | 37（5 · 32） | 0 | **今日最健康**：32 PR 合并、队列低位；债务收敛（死代码 -2,533 行），Issue 侧响应偏慢 |
| **CoPaw（QwenPaw）** | 23（18 · 5） | 29（29 · **0**） | 0 | 活动中等、**合流停滞**：29 PR 全未合并，含 XXXL 级；2 项 P0（CJK 上下文低估、Windows 并发写） |
| **Hermes Agent** | 50（50 · **0**） | 50（40 · 10） | 3（v1.0.6 + 2 canary） | 交付强、闭环弱（Issue 零关闭）；移动端 Beta 与 Desktop 重设计两条风险线集中 |
| **LobsterAI** | 3（3 · 0） | 12（1 · 11） | 0（发布分支 `release/2026.12.14` 已合 main，64 PR/152 commit） | 中高：发布分支收敛；#3457 跨版本重复阻塞、风控申诉无闭环 |
| **IronClaw** | 4（4 · 0） | 0 | 0 | 低活跃、集中对抗性审计；3 项授权/解析缺陷（2 项高危）无 fix PR |
| **PicoClaw** | 3（3 · 0） | 0 | 0 | 低活跃、无代码推进；3 项安全绕过缺陷披露 3 天无 PR |
| **NullClaw** | 3（3 · 0） | 0 | 0 | 停滞；3 项安全策略绕过（2 项高危），无评论/无响应 |
| **NanoClaw** | 1（新开 #4696） | 2 待合并（#4637、#4695） | 0 | 低—中：提交维持、整合停滞（#4637 滞留 12 天） |
| **Moltis** | 0 | 1（#1358） | 0 | 低活跃；单 PR 待审 7 天 |
| **TinyClaw / ZeptoClaw** | 0 | 0 | 0 | 当日无活动 |

> 注：OpenClaw 的 500/500 为统计上限值，属“极高吞吐”信号而非精确计数；PR 评论数在多份源数据中为 `undefined`，无法按互动量排序。

---

## 3. OpenClaw 在生态中的定位

**规模级差**：OpenClaw 今日 500 条 Issue + 500 条 PR 更新 + 2 个 release，与第二名 ZeroClaw（22/50）相差一个数量级，与 NanoBot（11/37）、Hermes（50/50）相差 10–45 倍。单日关闭 244 Issue/289 PR 的闭环量，已超过多数同侪的存量。**它不再是“其中一个项目”，而是生态的中心参照物**——其余项目多数在功能上对标它，或在其未覆盖的场景做切口。

**相对优势**
- **演进速度与覆盖面**：同时在推进模型适配层（Mistral 5 Flash/Nano、Bedrock 固定输出宽度、Titan Multimodal）、协议层（MCP OAuth 预注册客户端）、架构层（Active Memory 插件化）、安全边界（dotenv 过滤 Node compile cache、`GOOGLE_CLOUD_LOCATION` 仅限受信环境）四条线，宽度是同侪难及的。
- **社区技术密度最高**：用户提交的议题带完整复现与量化数据（插件加载主线程停顿 2.5–11.7 s、sqlite-vec KNN 约 1 s/查询、父轮 $0.04 vs 子 run $14.14），说明核心用户群是重度生产使用者，反馈可直接驱动修复。
- **文档化意识**：破坏性变更声明、release 与 issue 编号互引最完整。

**技术路线差异**
- OpenClaw 走**底座型路线**：Gateway + worker host + session store（SQLite WAL）+ cron + 记忆隔离（MEMORY.md/USER.md）+ MCP + 浏览器 subagent，是一个常驻服务式个人助手内核，复杂度最高。
- 相比之下 NanoBot/Hermes 走**产品化封装**（WebUI/Desktop/移动端一体化），PicoClaw/NullClaw/IronClaw 走**安全边界优先的精简内核**，ZeroClaw/NanoClaw/Moltis 走**渠道与工具扩展**。

**社区规模对比**：讨论深度（OpenClaw 单议题最高 47 评论、Hermes 31 评论、NanoBot 4 评论）显示 OpenClaw 已形成“可争论的社区”，NanoBot 仍以“报告—修复”为主，PicoClaw/NullClaw/IronClaw 则接近“单人审计驱动”。

**风险对称面**：规模也放大了债务——4 项 P1（#219387、#181120、#211588、#179698）无 fix PR，其中 #219387 为 12-12 新建的回归；#164294 以 47 评论居首却仍 `needs-info`；#138596、#195298 等 P1 PR 自 9 月/11 月滞留。Hermes 的 OOM 与数据丢失类议题、NanoBot 的 #5256（4.5 个月）也呈现同类“长龄 P1/P2 无人接管”特征，这是生态共性而非 OpenClaw 独有。

---

## 4. 共同关注的技术方向

| 方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **安全护栏一致性 / 失败即阻断** | PicoClaw（#3493/#3494/#3495）、NullClaw（#1100/#1101/#1102）、IronClaw（#8180/#8179/#8181）、OpenClaw（#225556、#225622、#226163）、ZeroClaw（PR #12387）、CoPaw（PR #7871/#7926） | 同一策略必须在所有执行路径生效：PTY 动作绕过 `allowRemote`/`guardCommand`、cron 生产实例从不调用 `setShellPolicy`、名称裁剪不一致导致空格变体绕过、`global_auto_approve` 默认短路 `profile_gate`、同意判定依赖模型可控输入、单引号内 `\` 转义与 POSIX 不一致、hook 超时 fail-open、模型参数 `command_confirm` 覆盖 `allow_command` |
| **上下文与成本可控性** | ZeroClaw（#10780：#10780 已 `status:in-progress`）、CoPaw（#9295/#8882）、NanoClaw（#4696）、OpenClaw（PR #226150/#226167、#130257）、Hermes（#169875） | token 预算式主动压缩被移除后配置项“存在但不生效”；CJK 触发阈值低估 5–7 倍导致 68 次连续失败；Tavily 调用次数与返回文本量无上限、无 per-turn budget；缓存命中率因未测量读数被稀释；子 run 成本不计入父账本；摘要滚雪球回注至 160K 字符 |
| **工具结果保真度与叙述一致性** | NanoBot（#7396/#7398/#7402）、OpenClaw（PR #226141）、Hermes（#169875） | `list_dir` 误报空目录、模型丢弃已返回文件名、未读文件即编造内容；截断后无法回读 Full output；工具输出截断可被字面量 `<<<TRUNCATED>>>` 绕过（CoPaw #7871） |
| **可观测性与 fail-loud** | OpenClaw（#127195/#160494/#141172）、ZeroClaw（#12767/#13458/#13248/#13426）、CoPaw（#9310）、Hermes（#147629）、NanoBot（#7402） | 16 处调用点抛同一无 reason code 字符串；MCP 启动失败后工具永久缺失而 `/health` 仍绿；notification 被误判为 response；MCP 首次超时永久禁用客户端；worker 失败统一上报 “unknown”；钩子/拦截器失败静默放行 |
| **可插拔存储与记忆层** | IronClaw（#7664）、CoPaw（#4439、PR #9154、#8882）、OpenClaw（#151178）、ZeroClaw（PR #10407） | 记忆/会话存储通过插件 provider 可替换并以 MCP 暴露契约；long-term memory 归档改状态机而非删除；Active Memory 将 escalation 决策下放插件；持久会话提示词附件 |
| **跨端一致性（桌面/移动/i18n/权限）** | Hermes（#148341/#163539/#171267/#168792/#171822）、LobsterAI（PR #3467/#3468/#3470）、CoPaw（#9315）、NanoClaw | 移动端缺 17 语言、缺引用回复、富块退化、多 profile 网关不可用；桌面权限同步到三端；同症状缺陷重复出现 |
| **渠道能力与消息语义** | ZeroClaw（#11553、PR #13470；#11743）、NanoBot（#7404）、LobsterAI（#5168、PR #3461） | Signal 转发+评论需 per-alias debounce 与附件批次合并；Telegram/Slack 缺推理流式展示；QQ C2C 原生流式（上游 SDK 已支持）；定时任务与 IM 自动化的历史同步 |
| **企业接入与认证** | OpenClaw（#116052）、ZeroClaw（#12707 + ADR-017）、Hermes（PR #161934）、LobsterAI（#3464）、ZeroClaw（PR #12882） | MCP OAuth 预注册客户端（无 DCR 的 auth server）；OIDC refresh grant 设备绑定会话；BYO OpenTelemetry 含凭据脱敏；RFC 9728/8414 元数据与 DCR；`web_fetch` 来源（provenance）规则防数据外泄 |
| **跨平台文件/编码细节** | NanoBot（#7380 BOM、#7392 空格路径）、ZeroClaw（#13389 UTF-16LE 日志）、CoPaw（#9335 Windows `os.replace`） | Windows 编辑器 BOM、含空格 host-key 路径、UTF-16LE daily log 导致 memory 列表失败、单文件 `chats.json` 并发写 PermissionError |

---

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构关键差异 |
|---|---|---|---|
| **OpenClaw** | 全栈个人助手内核：Gateway 生命周期、会话状态机、cron、记忆隔离、MCP、多模型适配、浏览器 subagent | 重度开发者、自托管运维者、需要精细成本归因的团队 | 常驻 Gateway + 独立 worker host + SQLite（WAL）session store；按 profile/alias 区分模型与策略；ACP/ACPX 委派子 run |
| **ZeroClaw** | 多渠道 + 私有 webapp 聊天 + 沙箱化工具（firejail） | 多 agent 并行诊断者、脱离第三方 IM 的私有部署者 | 渠道 abstraction + per-alias debounce；Mission Control WebUI；cron 绑定会话（RFC #6954）；破坏性 provider profile 语义 |
| **NanoBot** | WebUI/桌面端体验与性能、TUI、cron 与 SQLite 写入治理 | 偏桌面应用型用户、Python 生态开发者 | WebUI 应用壳 + composer/thread 分拆；Python 网关与 TUI schema 契约对齐；`jobs.json` 串行合并写；桌面包与 PyPI 发布边界隔离 |
| **Hermes Agent** | 移动/桌面/Web 三端 + Hermes Cloud 推送 + 多 profile 网关 + 本地低显存模型 + Kanban worker | 常驻服务型个人助手用户、自托管与 Windows 部署者 | canary 日更流水线；relay 模式推送；本地运行时推荐矩阵（16 GB GPU / 32 GB）；团队 Gateway 多路复用 |
| **CoPaw（QwenPaw）** | Hub + Docker runtime 生产部署、本地模型引擎自管理（llama.cpp/MLX）、Harness 切换、Console 后台任务 | 生产部署者、插件与本地推理重度用户 | 插件系统 + 工作区级会话存储（SQLite 默认）；模型回退冷却链路；AgentScope 生态整合 |
| **LobsterAI** | 桌面 companion + 三端远程控制 + DSH Runtime + MCP 连接器目录 + 定时任务/IM 自动化 | 消费级桌面用户（含中文用户群、越南等区域渠道） | Electron 主进程协商远程控制能力；DSH Runtime 小版本对齐（0.2.2-rc.5→0.3.0-rc.3）；发布分支式整合 |
| **IronClaw** | 可插拔记忆（MCP 契约）+ 结构化审批 + shell 解析 guard | 协议/安全导向的早期采用者 | provider 侧 draft（#7661）+ Mnesis Core 为首个消费者；`PermissionMode::Ask` 与效果声明分离；`ShellQuote` 分段解析 |
| **PicoClaw / NullClaw** | 极简工具链（shell / cron / agent-hooks）+ 护栏一致性 | 安全审计者、精简自托管者 | 工具层 hook/interceptor + `allowRemote`/`guardCommand`/`allow_command` 多开关；PTY 动作与 cron 执行路径 |
| **NanoClaw / Moltis / TinyClaw / ZeptoClaw** | 提供方适配（OpenCode）、工具扩展（web_search 多 provider）、镜像刷新 | 少量自托管与自动化研究者 | 合流通道稀疏；镜像 bot 自动刷新（#4695）；零依赖扩展。

---

## 6. 社区热度与成熟度

**第一层：极高活跃、生态中枢** — **OpenClaw**。500 级更新、每日 2 release、议题可争论（最高 47 评论）。形态最成熟，同时债务与 stale 议题最厚（最早议题自 2026-07 未闭环）。

**第二层：快速迭代（高吞吐 + 合流顺畅）**
- **ZeroClaw**：22 Issue / 50 PR / 21 合并，修复闭环快；但高风险 XL PR 积压是结构性瓶颈。
- **NanoBot**：32/37 PR 当日关闭、队列低位、死代码 -2,533 行，**“快速迭代 + 债务收敛”样本**；短板是 Issue 侧（#5256 已 4.5 个月无 PR）。
- **Hermes Agent**：3 release + canary 日更、10 PR 合并（含 2026-10-20 积压集中消化），交付力最强之一；但 50 条活跃 Issue 零关闭，属“**交付强、闭环弱**”。

**第三层：质量巩固 / 合流停滞**
- **CoPaw**：29 PR 全未合并，XXXX 级改动互锁（本地模型三件套需按序合并），P0 缺陷仅 1 项有对应 PR。形态属“质量巩固”，但通道阻塞。
- **LobsterAI**：以发布分支整合（64 PR/152 commit）方式收敛，关闭的 3 条 PR 为明确缺陷修复；用户侧阻塞（#3457 跨版本重复）待闭环。
- **IronClaw / PicoClaw / NullClaw**：无代码推进、以安全披露为主，处于“**审计驱动、待响应**”阶段。

**第四层：处于停滞 / 观察** — **NanoClaw**（PR #4637 滞留 12 天、唯一功能修复待合）、**Moltis**（单 PR 待审 7 天）、**TinyClaw / ZeptoClaw**（当日零活动）。

**成熟度判据小结**：能同时做到“高吞吐 + 低队列 + 快速闭环”的仅 NanoBot；OpenClaw 以规模取胜但闭环滞后；Hermes 与 CoPaw 分别被“Issue 零关闭”和“PR 零合并”卡住。**生态当前瓶颈已从“写代码”转为“评审带宽与合流能力”。**

---

## 7. 值得关注的趋势信号

1. **安全护栏的“覆盖面审计”成为主流验证方式。** 一个报告者同日跨 PicoClaw/NullClaw/IronClaw 提交同类绕过（PTY 动作、名称裁剪、`<` 重定向、`\` 转义、默认自动批准短路、hook fail-open）。含义：单点检查有效 ≠ 路径全覆盖。对开发者的启示是建立**统一前置检查层**（`allowRemote`/`guardCommand`/审批/interceptor 作为所有执行路径公共前置），而非在各工具内各自实现。

2. **“配置项存在但不生效”比缺陷更伤信任。** ZeroClaw #10780（`keep_recent`/`collapse_tool_results` 因主动压缩被移除而惰性化）、CoPaw #9295（compact 阈值对 CJK 低估 5–7 倍、实测 349 万 tokens）、Hermes #169875（摘要滚雪球回注 160K 字符）。上下文预算是**跨项目最集中的技术债**。建议：以 token 预算（而非消息数）为一等公民，并对触发判据加遥测与断言。

3. **fail-silent 已成为共识级反模式。** MCP 瞬时失败后工具永久缺失且 `/health` 仍绿（ZeroClaw #12767）、MCP 首次超时永久禁用客户端（CoPaw #9310）、trace 事件静默丢弃（#13248）、Gemini 顶层工具参数静默丢弃（#13458）、16 处抛同一无 reason code 字符串（OpenClaw #127195）。行业趋势明确：**健康检查必须反映真实依赖状态，失败必须带可检索的 reason code**。

4. **工具层结果保真度是用户信任的下一个临界点。** NanoBot 同一作者连提 #7396/#7398/#7402（列表误报空、丢弃文件名、未读文件即编造）+ OpenClaw #226141（截断后无法回读）+ CoPaw #7871（截断标记可被字面量绕过）。这意味着“工具返回”与“模型叙述”之间缺少可验证的保真契约——建议在产品侧提供“本轮是否调用工具/原始结果”的显式信号（NanoBot #7402 的诉求）。

5. **可插拔记忆/存储层成为架构级共识。** IronClaw #7664（memory over MCP，Mnesis Core 为首个消费者，provider 侧 #7661 仍 draft）、CoPaw #4439 + PR #9154（工作区级可插拔会话存储）、OpenClaw #151178（Active Memory escalation 决策下放插件）、ZeroClaw #10407（持久会话提示词附件）。共同方向：**把记忆与会话存储从内核中解耦，通过插件 + 开放契约替换**。

6. **多模型/本地推理适配层持续扩张。** OpenClaw（Mistral 5 Flash/Nano 拒绝 `temperature: 0`、Bedrock 固定输出宽度、Titan Multimodal）、Hermes #170027（16 GB GPU / 32 GB 推荐模型矩阵）、CoPaw 本地模型三件套（llama.cpp GPU 控制 + 受管 MLX + Console 界面）、LobsterAI #3463（DeepSeek `reasoning_effort: "off"` 触发 422）。趋势：**模型多样性带来的不是能力增益，而是兼容性税**，适配层需成为独立可测模块。

7. **企业就该路线（OAuth/OIDC/OTel）成为落地硬门槛。** OpenClaw #116052（MCP OAuth 预注册客户端，近 5 个月未决、唯一带 `impact:security`+`impact:auth-provider`）、ZeroClaw #12707（ADP-017 设备绑定 OIDC refresh grant）、Hermes PR #161934（BYO OTel 含凭据脱敏）、LobsterAI PR #3464（RFC 9728/8414 + DCR）。提示：**无 DCR 的 auth server 是明确的企业接入阻塞点**，优先级应高于一般增强。

8. **上游能力变化驱动渠道迭代。** NanoBot #7404 援引腾讯官方 SDK（qqbot-nodejs）已提供 C2C streaming 请求原生流式；ZeroClaw #11743 要求 Telegram/Slack 对齐 Matrix 已有的推理流式展示。趋势：**渠道方原生流式/富交互开放后，轮询完整回包的旧模式会成为体验落差**，需建立“上游能力变更 → 适配跟进”的机制。

9. **产品层需求指向“主动助手”。** Hermes #158538（Proactivity，31 评论、跨月、核心维护者发起）要求自动识别航班/预约/截止日期/待回复消息并创建任务；相邻能力已有 PR #171601（把已评审计划交给指定执行器）。这是本日唯一“从被动响应转向主动代理”的强信号，需注意其与“可控性/成本”诉求的张力——**主动行为必须搭配预算与可解释性**。

10. **评审与合流能力成为生态真实瓶颈。** 同日可见：CoPaw 29 PR 零合并、ZeroClaw 高风险 XL 滞留 36–112 天（PR #10407/#11441/#12882 均“前置就绪缺裁决”）、Hermes 50 Issue 零关闭且老 PR（2026-04）僵尸化、NanoClaw #4637 滞留 12 天、LobsterAI #2967 积压 6 周。建议实践：**按“就绪度”而非提交时间排期**（前置依赖已合并者优先）、对 XL 改动强制拆分、对 3 个月以上 P2 做显式优先级审计、对僵尸 PR 给出合并或关闭结论。

---

**给技术决策者的三条取舍线索**
- 需要**最完整的个人助手内核与最大社区密度** → OpenClaw（接受技术债与 P1 排队）。
- 需要**高迭代节奏 + 低积压的参考实现** → NanoBot（Issue 侧需自行兜底）。
- 需要**协议/安全/记忆可插拔的架构样本** → IronClaw + CoPaw #9154 + ZeroClaw #12882 三者的组合比任一单项目更具参考价值。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目日报 — 2026-12-17

## 1. 今日速览

今日 NanoBot 保持高强度维护节奏：24 小时内 37 条 PR 更新（32 条已合并/关闭，5 条待合并）、11 条 Issue 更新（8 条新开/活跃，3 条已关闭）、0 个新版本发布。合并内容以 WebUI 缺陷修复、性能优化和代码重构为主，其中死代码清理 PR 净减少 1,422 行，WebUI 设置面板一次修复 11 处交互缺陷，项目整体呈"快速迭代 + 债务收敛"的健康态势。社区侧新提出 2 项产品体验增强（"无工具调用提示"、完整文件列表保留）和 1 项 QQ 原生流式回复适配请求，均尚未有对应 PR，属于本周可关注的新需求信号。活跃度评估：**高**，维护者响应速度快、Issue 与 PR 闭环效率高。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日已合并/关闭的 PR 集中在四个方向：

- **WebUI 稳定性与体验打磨**：`#7429` 修复移动端/桌面端 Automations 输入框聚焦时的滚动条与布局跳动；`#7424` 修复跨段落拖选时引用高亮圆角丢失的回归；`#7423` 修复隐藏主题标题挤压新提问的问题；`#7418` 统一 Show more/Show less 折叠标签与消息气泡样式。合计关闭 4 个待交付的 WebUI 问题。
  - https://github.com/HKUDS/nanobot/pull/7429
  - https://github.com/HKUDS/nanobot/pull/7424
  - https://github.com/HKUDS/nanobot/pull/7423
  - https://github.com/HKUDS/nanobot/pull/7418

- **设置面板批量修复**：`#7414` 一次性修复 Models、Providers、MCP、Apps、Automations、Calendar、Runtime Config 与 Runtime Diagnostics 共 11 处 UX 缺陷（含模型预设卡片移动端适配）。
  - https://github.com/HKUDS/nanobot/pull/7414

- **网关与调度性能**：`#7427` 修复 cron 与 SQLite 写入瓶颈（并发到期检查改为准入限流、`jobs.json` 串行合并写），并处理 WebUI reflow、bundle 体积与字体权重问题（NAN-906..NAN-914），直接对应问题 #7100 所述的持久化压力背景。
  - https://github.com/HKUDS/nanobot/pull/7427

- **架构重构与代码收口**：`#7417` 按行为拆分 WebUI 应用壳、输入框与线程（2,628 行 composer 拆出 233 行 `useComposerCommands.ts`）；`#7421` 全仓死代码清理（288 文件，+1,111 / -2,533）；`#7351` 将部署输入与会话验证移出仓库根目录（根目录从 31 项降至 29 项）。
  - https://github.com/HKUDS/nanobot/pull/7417
  - https://github.com/HKUDS/nanobot/pull/7421
  - https://github.com/HKUDS/nanobot/pull/7351

- **契约对齐与功能修复**：`#7426` 修复 MCP `tool_search` 无法通过条件分支（then/else）中的参数名检索工具（关闭 #7422）；`#7425` 修复 TUI 配置编辑器与 Python 网关响应 schema 漂移的 2 处解码缺陷（9 文件改动）。
  - https://github.com/HKUDS/nanobot/pull/7426
  - https://github.com/HKUDS/nanobot/pull/7425

**整体推进评估**：单日 32 条 PR 关闭属于高峰值；修复类占多数，且多为维护者 chengyongru 批量推进的"扫清积压"型工作。项目在功能边界上没有明显推进，但技术债、UI 细节与性能瓶颈均有实质收敛。

## 4. 社区热点

- **Issue #7388 — 可配置 `queueMode`（steer / followup）**（评论 4，今日评论最多）
  用户指出当前忙碌会话收到追问消息会中断正在进行的 turn（`steer` 行为），而当用户分 2-3 次口述同一需求时体验很差。诉求指向"会话调度策略应为用户可选"，而非硬编码。
  https://github.com/HKUDS/nanobot/issues/7388

- **Issue #5256 — `/goal` 消息在等待用户回答时产生几十条重复回复**（评论 3，👍 1，8 月创建至今仍 OPEN）
  这是今日反应数最高的 Issue。用户描述单条 `/goal` 触发大量近乎相同的回复，直到用户干预或模型自行识别才停止。背后诉求是"代理在空闲等待态下的输出收敛"。
  https://github.com/HKUDS/nanobot/issues/5256

- **PR #7387 — 桌面端导入本地已有安装的会话与设置**（OPEN，待合并）
  新增 Settings → System → Local data → Choose source，网关自动探测已知数据目录。反映用户存在多设备/多安装并用的迁移需求。
  https://github.com/HKUDS/nanobot/pull/7387

- **PR #7428 — Codex 长期 Guidance 与时间预算跨工具调用生效**（OPEN，待合并）
  Persistent 档位此前丢失了模型专属指令与时间预算，长工具调用后既无时钟更新也无截止时间。属于 provider 层的指令一致性诉求。
  https://github.com/HKUDS/nanobot/pull/7428

## 5. Bug 与稳定性

按严重程度排列：

**高 — 功能阻塞**

- **#7396 `list_dir` 将仅含 `build` 或 `dist` 文件的目录误报为空**（OPEN，今日新建，暂无 fix PR）
  工具说明称跳过的只是"常见噪音目录"，但实现把同名文件也过滤了。同一用户所在工作区已引发后续一系列工具输出不一致问题。
  https://github.com/HKUDS/nanobot/issues/7396

- **#5256 `/goal` 回复风暴**（OPEN，👍 1，自 2026-08-05 长期未解决）
  数十条重复回复在等待态持续产生，属于输出失控类缺陷，至今无关联 fix PR。持续时间长，建议优先核查。
  https://github.com/HKUDS/nanobot/issues/5256

**中 — 配置/持久化行为异常**

- **#7100 Gateway 重启后 Dream 与 Heartbeat 丢失运行历史**（OPEN，评论 2）
  不改配置重启网关即清空 last run time 与 last status，而普通定时任务在相同条件下可保留。今日 `#7427` 的 `jobs.json` 写入序列化属于相关领域改动，但未声明修复本 Issue。
  https://github.com/HKUDS/nanobot/issues/7100

- **#7380 带 UTF-8 BOM 的 `config.json` 被拒绝**（OPEN，今日更新）
  报 "Unexpected UTF-8 BOM" 与 line 1 column 1 语法错误，Windows 记事本保存场景易触发。暂无 fix PR。
  https://github.com/HKUDS/nanobot/issues/7380

- **#7392 WebUI 远程连接：带空格的 pinned host-key 路径破坏校验与 SSH 复用**（CLOSED，macOS 数据目录）
  症状为每个隧道请求都重新握手导致极慢，且 host-key 文件生成后连接持续失败。已关闭，但数据中未见对应 fix PR 编号。
  https://github.com/HKUDS/nanobot/issues/7392

**中 — 已有修复**

- **#7422 MCP `tool_search` 漏检 then/else 内的参数名与描述**（CLOSED）—— 已由 PR `#7426` 修复。
  https://github.com/HKUDS/nanobot/issues/7422 ｜ https://github.com/HKUDS/nanobot/pull/7426

**低 — 首装流程**

- **#7393 全新安装首次保存模型预设报 409**（CLOSED）
  添加 Anthropic key 后保存首个预设失败，提示"preset with this name already exists"但实际无预设。已关闭。
  https://github.com/HKUDS/nanobot/issues/7393

**回归类（PR 描述中标记 regression，均已关闭）**：`#7424`（引用高亮圆角）、`#7420`（turn-sync 哈希未覆盖抽取后的 thread hooks/types），均由 `#7417` 重构引发并当日修复返回。

## 6. 功能请求与路线图信号

- **QQ C2C 原生流式回复 — #7404**（OPEN，今日新建）
  历史上 #3333 因"无原生流式端点"被关闭；用户指出腾讯现已在官方 SDK（qqbot-nodejs）中提供 C2C streaming。此请求具备"上游条件已变"的明确依据，优先级可能高于一般增强请求。
  https://github.com/HKUDS/nanobot/issues/7404

- **"本轮未调用工具"提示 — #7402**（OPEN，enhancement）
  用户列出 `docs/AGENTS.md` 后，助手在未真正读取文件的情况下回了一句"这是 `docs/AGENTS.md` 的内容"并给出段落。诉求是提供可选的显式信号，让用户辨别人工生成的回答与基于工具结果的回答。属于可观测性增强。
  https://github.com/HKUDS/nanobot/issues/7402

- **完整列表请求时保留所有返回文件名 — #7398**（OPEN，enhancement）
  与 #7396 同一作者：`list_dir` 返回了两个文件，助手最终只呈现 `notes`。属于工具结果保真度问题。
  https://github.com/HKUDS/nanobot/issues/7398

- **可配置队列模式 — #7388**（OPEN，今日 4 条评论，讨论最热）
  鉴于评论活跃度，该请求有较大概率被纳入近期迭代；目前仓库内无相关 PR。
  https://github.com/HKUDS/nanobot/issues/7388

- **已有占位功能**：桌面端本地数据导入（PR `#7387`）与 Codex Persistent 指令修复（PR `#7428`）处于待合并状态，桌面端打包边界由 `#7367` 隔离（仅加边界与测试，尚不含桌面应用本体）。
  https://github.com/HKUDS/nanobot/pull/7387 ｜ https://github.com/HKUDS/nanobot/pull/7428 ｜ https://github.com/HKUDS/nanobot/pull/7367

## 7. 用户反馈摘要

从今日 Issue 内容提炼的真实痛点：

- **工具输出与模型叙述不一致是今日最集中的抱怨**。三位同一作者（xinyi-hou）连续提交 #7396、#7398、#7402，共同场景是"工作区文件列表操作用户无法信任结果"：`list_dir` 误报空目录、模型丢弃已返回的文件名、模型在未读文件时编造内容。这不是三个孤立 bug，而是"工具层结果保真度"缺失的系统性信号。
- **异步等待态体验差**。用户在 #5256 与 #7388 中反复提到等待模型回答或处理时间过长时的不良行为：要么爆炸式重复回复，要么后续消息打断正在进行的任务，而分多次口述需求是真实高频场景。
- **Windows / macOS 环境细节被忽视**。BOM 编码（#7380）与含空格路径（#7392）两类问题说明跨平台文件与路径处理存在盲区，用户已明确描述各自系统的触发路径（Windows 编辑器保存、macOS 数据目录）。
- **一次性初始化体验矛盾**。#7393 反映新装后"提示预设已存在但实际没有"，属于状态判定与实际存储不同步，对首次使用者的信任建立影响较大。
- **上游能力已就绪的期待**。#7404 中用户主动援引腾讯官方 SDK 文档，表明社区期望项目及时跟进渠道方新增能力，而非长期停留在轮询完整回答的旧模式。
- **正面信号**：恢复型 bug（#7422、#7392、#7393）在当日即被标记关闭，且多个 WebUI 细节缺陷被同一维护者批量修复，说明反馈闭环速度可接受；对 Windows/macOS 这类环境特定问题仍缺少快捷归因工具。

## 8. 待处理积压

**长期未响应 / 悬置**

- **Issue #5256 — `/goal` 重复回复风暴**：2026-08-05 创建，已持续约 4.5 个月，👍 1、3 条评论，仍为 OPEN 且无关联 PR。这是今日数据中历时最长的功能性缺陷，建议维护者明确标注处理计划。
  https://github.com/HKUDS/nanobot/issues/5256

- **Issue #7100 — Gateway 重启后 Dream/Heartbeat 历史丢失**：2026-12-09 创建，已更新两轮但无 fix PR；与今日合并的 `#7427`（`jobs.json` 写入序列化）高度相关，建议关联追踪。
  https://github.com/HKUDS/nanobot/issues/7100

**待合并 PR（5 条中的代表项）**

- **PR #7428**（OPEN，provider/feature，P2）— Codex 持久化指令与时间预算。
- **PR #7387**（OPEN）— 桌面端从本地安装导入会话与设置。
- **PR #7367**（OPEN）— 隔离桌面端输入与核心打包/PyPI 发布（前置条件型，等待桌面应用本身落地）。
- https://github.com/HKUDS/nanobot/pull/7428 ｜ https://github.com/HKUDS/nanobot/pull/7387 ｜ https://github.com/HKUDS/nanobot/pull/7367

**观察项**：今日 37 条 PR 中 32 条关闭，剩余 5 条待合并，队列处于低位，不存在明显 PR 阻塞；主要需关注的是 **Issue 侧处理速度慢于 PR 侧**——今日 8 条新增/活跃 Issue 中仅 3 条在当日关闭，且三条"工具输出保真度"类问题（#7396、#7398、#7402）均无负责人分配，建议合并为一个一致性问题统一评估。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报

**日期：2026-12-17**｜数据来源：Hermes Agent (github.com/nousresearch/hermes-agent) GitHub 数据

---

## 1. 今日速览

- **高活跃度，交付节奏快**：过去 24 小时 Issues 更新 50 条（全部为新开/活跃，0 条关闭），PR 更新 50 条（待合并 40 条、已合并/关闭 10 条），发布 3 个版本，属于本周高交付强度的一天。
- **稳定分支推进节奏正常**：稳定版 v1.0.6 上线，主修复是 Hermes Cloud 移动推送通知在网关重启后的持久化问题；同时两个 canary 版本（20261216T232433Z、20261217T064500Z）发布，说明 canary 流水线保持每日两次左右的构建频率。
- **质量风险偏高、积压明显**：50 条活跃 Issue 中大量为 P2 级别 Bug，集中在移动端（iOS/Android Beta）、Gateway 多 profile 与多路复用、Desktop 重设计回归；今日关闭 0 条 Issue，需关注。
- **社区讨论焦点清晰**：最热 Issue 是“主动性（Proactivity）”功能设计（#158538，31 评论）与 Desktop 重设计回归追踪（#163051，19 评论），代表用户对“主动助手”和 UI 稳定性两条主线的诉求。
- **整体健康度评估：活跃度 5/5，合并吞吐 3/5，Issue 闭环 2/5**。交付能力强，但 Bug 与功能请求的消化速度落后于新增，建议关注待合并的 40 个 PR 与长期挂起的 P2。

---

## 2. 版本发布

### v1.0.6（稳定版）
- **核心变更**：修复 Hermes Cloud 移动推送通知问题——此前配对可成功但 Team Gateway 侧推送仍处于断开状态，且重启网关无效。现 Hermes 在 relay 模式下保持外发推送可用，并持久记住重启结果。
- **破坏性变更**：依据现有发布说明，未声明破坏性变更。
- **迁移注意事项**：无需额外迁移步骤；受影响用户（配对成功但推送不达）建议升级后重启网关验证推送链路。

### canary.20261216T232433Z-v1.0.6 与 canary.20261217T064500Z-v1.0.6（预发布）
- 两个 canary 构建面向测试用户，release 说明以 Hermes Desktop 多平台下载表（macOS Apple Silicon DMG 等）为主，未包含额外变更说明。
- **建议**：稳定版用户忽略 canary；如需参与推送/Gateway 相关验证，可跟踪最新 canary。

**判断**：本次发布属于“针对性缺陷修复”型发布，非功能型发布，风险等级低。若推送通知是关键链路，建议升级至 v1.0.6。

---

## 3. 项目进展（今日合并/关闭 PR）

今日共有 10 个 PR 合并/关闭，其中可见的主要条目如下：

| PR | 状态 | 内容 |
|---|---|---|
| [#141847](https://github.com/NousResearch/hermes-agent/pull/141847) | CLOSED | 将 legacy `webui` 来源标签识别为本地账户，修复 `source='webui'` 会话被 `authorize_history()` 拒绝的问题 |
| [#141848](https://github.com/NousResearch/hermes-agent/pull/141848) | CLOSED | Windows：原生 wrapper 优先于 npm 暂存的 POSIX shim，修复 `WinError 193` 启动失败 |
| [#141846](https://github.com/NousResearch/hermes-agent/pull/141846) | CLOSED | 检查点捕获预暂存大小门控 + git 超时时进程树终止（源自 1.2 TB VHDX 被 `git add -A` 暂存的真实事故） |
| [#165682](https://github.com/NousResearch/hermes-agent/pull/165682) | CLOSED | TUI：Linux/Windows 下恢复 copy-on-select，并为暗色终端提供可见选区 |
| [#170027](https://github.com/NousResearch/hermes-agent/pull/170027) | CLOSED | 本地运行时：为 16 GB GPU / 32 GB RTX Spark 引入推荐模型 Inkling 2 Mini（64K 窗口，全 GPU 运行） |
| [#142209](https://github.com/NousResearch/hermes-agent/pull/142209) | CLOSED | dashboard_auth：不再把 OIDC 解码失败误报为 "Provider unreachable"（503） |

**推进评估**：
- 三笔 Windows 相关修复（#141848、#141846、#142209 中的认证错误归因）实质提升了 Windows/自托管场景的可靠性，属于“把长期隐患清掉”。
- #170027 完成本地模型推荐矩阵扩展，是唯一带功能属性的合并项，提升了低显存设备的开箱体验。
- 整体今日合并量偏修复型，未见大型架构或功能级合入；**10 个合并中有 4 个来自同一作者（spwarty）且创建于 2026-10-20，属于积压较久的 PR 被集中消化**——这说明项目近期在清理老旧 PR 队列，值得继续观察。

---

## 4. 社区热点

**讨论最活跃的 Issue**

1. **#158538 — Proactivity in Hermes**（31 评论，P3，feature）
   https://github.com/NousResearch/hermes-agent/issues/158538
   诉求：用户希望 Hermes 在对话中识别“需要帮助的时间点”（航班、预约、截止日期、欠回复的消息）并自动创建任务，而不是只在用户显式请求时才调度。这是**从“被动响应”到“主动助手”**的核心范式请求，也是评论数最多、跨度最长（11/21 起）的议题，反映社区最长的期待。

2. **#163051 — Desktop 重设计回归追踪**（19 评论，4 👍，P2，bug）
   https://github.com/NousResearch/hermes-agent/issues/163051
   诉求：作为 #152168 默认启用的重设计界面后的集中追踪单，用户在此汇总 Bug、UX 问题与回归。4 个 👍 是今日可见 Issue 中的最高反应数，说明桌面端稳定性是用户的明确不满点。

3. **#168875 — ChatGPT 订阅下 GPT-Live 追加被拒**（11 评论，P2）
   https://github.com/NousResearch/hermes-agent/issues/168875
   诉求：`session.thinking` 等 append wire 被 `chatgpt.com/backend-api/codex/realtime/calls` 拒绝，需要 session/delegation 的 context.append wire 支持。属于第三方 provider 协议兼容问题，讨论密集。

**观察**：热度前三分别对应“产品愿景”“UI 稳定性”“第三方兼容”，三段诉求差异明显；值得注意所有热帖均为 **OPEN**，尚无对应修复 PR，社区讨论在“设计层”多于“解决层”。

---

## 5. Bug 与稳定性

按严重程度排列（今日报告/更新的 Bug）：

### P2 · 阻塞或严重影响可用性

- **#168172 Gateway ABBA 死锁（exit 75）** — 插件发现锁与 `YAML_ENV_LOCK` 互锁，Windows 网关事件循环冻结被 watchdog 强制退出。**无 fix PR**。
  https://github.com/NousResearch/hermes-agent/issues/168172
- **#169875 迭代压缩摘要滚雪球** — 前次摘要以 "PRESERVE all" 反复回注（最多 160K 字符），无输出遥测，首条用户消息被截到 4K。涉及上下文质量与成本。**无 fix PR**。
  https://github.com/NousResearch/hermes-agent/issues/169875
- **#168792 iOS Beta 多 profile 网关不可用** — 非 launch profile 上 `model.options/commands.catalog not_found`、`prompt.submit permission_denied`（v1.0.2）。**无 fix PR**。
  https://github.com/NousResearch/hermes-agent/issues/168792
- **#152307 Desktop 多 profile 下 clarify 卡片返回 expired** — 用户答复丢失。**无 fix PR**。
  https://github.com/NousResearch/hermes-agent/issues/152307
- **#147629 Kanban worker 失败被统一上报为 "unknown; retained by owner" 并触发熔断** — 掩盖真实失败原因。**无 fix PR**。
  https://github.com/NousResearch/hermes-agent/issues/147629
- **#147500 移动端 Android Beta：更新徽标与“需要手动重启”无法清除** — 自托管且已最新时状态永久不消。**无 fix PR**。
  https://github.com/NousResearch/hermes-agent/issues/147500
- **#130013 Kanban worker OOM（MemoryMax 硬上限 4 GiB）** — `min()` 常量覆盖半内存约束，导致合法测试套件被 OOM kill。**无 fix PR**（v0.21.4 已存在，长期未解）。
  https://github.com/NousResearch/hermes-agent/issues/130013
- **#171356 iOS 语音消息未转写** — 以原始 `.m4a` 附件到达，未进 STT 管道。**无 fix PR**（#168875 涉及相邻的 GPT-Live 音频链路，可关注是否相关）。
  https://github.com/NousResearch/hermes-agent/issues/171356
- **#171822 iOS 返回后重开会话丢失进行中任务** — 仅显示旧对话。**无 fix PR**（创建于今日，属新回归迹象）。
  https://github.com/NousResearch/hermes-agent/issues/171822
- **#159687 全新 macOS 首次安装无法授予权限** — `computer-use install` 装到 `~/.hermes/tools`，权限流程却指向 `/Applications/CuaDriver.app`。**无 fix PR**。新用户首日体验阻断，优先级建议上调。
  https://github.com/NousResearch/hermes-agent/issues/159687

### P3 · 一般

- **#145472 Desktop 反应（👍）会被保存但不通知 agent** — 反应无法用作学习信号。**无 fix PR**。
  https://github.com/NousResearch/hermes-agent/issues/145472
- **#156814 移动端图片/MEDIA 附件渲染到消息末尾**，不随文内位置。**无 fix PR**。
  https://github.com/NousResearch/hermes-agent/issues/156814
- **#163051 桌面重设计回归追踪单**（见社区热点）。
- **#169377 `unknown_execution` 会话 FIFO 队首阻塞，重启后仍在，仅能手动作 `/discard`**（标注 feature，实际表现为可用性缺陷）。**无 fix PR**。
  https://github.com/NousResearch/hermes-agent/issues/169377

### 已有修复 PR 的队列

今日在开的修复类 PR 多为当日新提、尚未合并，可作为上述问题的候补处置，但**未与上述具体 Issue 明确关联**：

- [#171817](https://github.com/NousResearch/hermes-agent/pull/171817) fix(skills)：技能索引重新优先走 hermes-assets（修复 #171500 引入的回归）
- [#171821](https://github.com/NousResearch/hermes-agent/pull/171821) fix(desktop)：选中会话后立即显示目标与任务
- [#171823](https://github.com/NousResearch/hermes-agent/pull/171823) fix(agent)：cwd 被桌面自动更新删除后，路径批处理容忍 `FileNotFoundError`
- [#171824](https://github.com/NousResearch/hermes-agent/pull/171824) fix(desktop)：已有 Bot Chat 中显示注入的 DM 提示

**结论**：今日无 P0/P1 级 Bug 报告，无崩溃风暴；但**移动端与 Gateway 多 profile 相关问题形成明显的“同类聚集”**，且今日 Bug 修复 PR 与具体 Issue 的关联度低。建议维护者按“移动端可靠性”与“Desktop 重设计回归”两条线做批量收敛。

---

## 6. 功能请求与路线图信号

| 请求 | 说明 | 关联 PR / 纳入可能性判断 |
|---|---|---|
| [#158538 Proactivity](https://github.com/NousResearch/hermes-agent/issues/158538) | 自动识别需要帮助的时间点并自行创建任务 | 无对应 PR；评论 31 条、跨月讨论、作者为核心维护者 teknium1 → **高概率进入中长期路线图**，但涉及设计决策，短期不会全面落地 |
| [#171601 计划交给指定执行器](https://github.com/NousResearch/hermes-agent/pull/171601) | 保持当前会话规划模型，把已评审计划交给命名执行器 | **已有 PR（teknium1，当日）**，方向与“多模型协同/委派”一致，是 Proactivity 的相邻能力，**最值得关注的下一个合入项** |
| [#161934 BYO OTel 采集器导出](https://github.com/NousResearch/hermes-agent/pull/161934) | 用户自带 OpenTelemetry collector，含隐私围栏与凭据脱敏 | **已有 PR**，企业/自托管场景刚需，属于合规向增强 |
| [#164604 Discord access groups](https://github.com/NousResearch/hermes-agent/pull/164604) | 一个 bot 服务多服务器，按用户/角色映射 profile | **已有 PR**，多租户 Discord 运营场景 |
| [#171825 Slack 回合开始即开任务卡](https://github.com/NousResearch/hermes-agent/pull/171825) | 长回合无工具调用时不再静默 | **已有 PR**，属体验优化、风险小 |
| [#148341 移动端 17 语言 i18n](https://github.com/NousResearch/hermes-agent/issues/148341) | 移动 Beta 目前仅英文，Desktop/Web 已支持 17 语言 | 无 PR；补齐多端一致性的明确缺口，**具备按版本排期特征** |
| [#163539 移动端滑动引用回复](https://github.com/NousResearch/hermes-agent/issues/163539) | 与 WhatsApp/Telegram/Signal 一致的交互 | 无 PR；低风险体验项 |
| [#144018 桌面端 emoji 选择器](https://github.com/NousResearch/hermes-agent/issues/144018) | 聊天输入框内可搜索分类 emoji 面板 | 无 PR；低风险体验项 |
| [#171267 移动端渲染插件聊天块](https://github.com/NousResearch/hermes-agent/issues/171267) | Desktop/Web 的 hermes-genui 富块在移动端退化为原始显示 | 无 PR；插件生态一致性诉求 |

**路线图信号解读**：项目当前明显处于**“先稳定再扩展”**阶段——40 个待合并 PR 中多数为 P2/P3 修复与可选功能，核心维护者（teknium1）同时推进“主动代理”愿景与修复型工作。**最可能进入下一版本的是 #171601（计划委派）+ #171817（技能索引回归）+ #171823/#171821/#171824（桌面修复）**。长期悬而未决的是移动端一致性类需求（i18n、富块渲染、滑动引用）——它们已积累 6 周以上，需要一个统一的移动端质量版本。

---

## 7. 用户反馈摘要

**真实痛点（按频次与情绪强度）**

1. **移动端 Beta 成为最大不满来源**。iOS/Android Beta 在浏览器端/桌面端已有的能力上出现系统性缺口：无 i18n（#148341）、无引用回复（#163539）、富块渲染退化（#171267）、图片位置错乱（#156814）、语音消息不转写（#171356）、返回后丢任务（#171822）、状态徽标永不消失（#147500）、多 profile 网关不可用（#168792）。用户情绪是**“功能不齐而不是功能不好”**，属于平台差距型不满。
2. **Desktop 重设计后的信任损耗**。追踪单 #163051 被反复更新（19 评论 + 4 👍），说明回归仍在持续产出；结合 #152307 的“答复丢失”，用户对**回归后的取证与可见性**不满。
3. **Windows 与自托管部署场景显著增强**。今日三个已合并 Windows 修复 +#142209 的 OIDC 误报修复，说明自托管/Windows 用户群体活跃并且会话详细（含真实日期与事故描述），是项目稳定的重要反馈来源。
4. **首次上手体验脆弱**。macOS 新用户 `computer-use install` 路径不一致导致权限无法授予（#159687），属于**首日流失风险**，这类反馈虽少但成本最高。
5. **“主动性”是用户最深的期待**。#158538 以 31 条评论成为最长讨论，用户以具体生活场景（航班、预约、截止日期、待回复消息）举证，诉求已从“更快的回答”转向“替我记着我需要做的事”——这是最有分量的产品级反馈。

**使用场景观察**：多 profile / 多服务器运营（Discord、Gateway 多路复用）、长会话与上下文成本控制（#169875）、本地低显存设备（#170027）、插件富交互（hermes-genui）——组合起来指向一个共同画像：**把 Hermes 当作常驻服务、多端协作、带自托管倾向的个人助手**。

---

## 8. 待处理积压

需维护者关注的长龄条目：

| 条目 | 年龄 | 备注 |
|---|---|---|
| [#130013 Kanban worker 4 GiB OOM 硬上限](https://github.com/NousResearch/hermes-agent/issues/130013) | 创建 2026-10-01（约 2.5 个月） | v0.21.4 起即存在，今日仍为 OPEN，无 PR。影响 worker 承载能力的根因性缺陷 |
| [#145472 Desktop 反应不通知 agent](https://github.com/NousResearch/hermes-agent/issues/145472) | 创建 2026-10-27 | 反应作为学习信号完全失效，价值—成本比高，长期无处置 |
| [#147629 Kanban 失败原因被掩盖](https://github.com/NousResearch/hermes-agent/issues/147629) | 创建 2026-11-01 | 调用 #146685 / #143837 的现场数据，仍未收敛 |
| [#144018 桌面 emoji 选择器](https://github.com/NousResearch/hermes-agent/issues/144018) | 创建 2026-10-24 | P3 体验项，低争议、周期偏长 |
| [#148341 移动端 i18n](https://github.com/NousResearch/hermes-agent/issues/148341) | 创建 2026-11-03，9 评论 2 👍 | 平台一致性缺口，需排期表态 |
| [#152307 Desktop clarify 答复丢失](https://github.com/NousResearch/hermes-agent/issues/152307) | 创建 2026-11-10，P2 | 数据丢失类问题，优先级未与严重性匹配 |
| PR [#13011 codex/claude-code 技能文档更新](https://github.com/NousResearch/hermes-agent/pull/13011) | 创建 2026-04-20（约 8 个月） | 带 `sweeper:risk-security-boundary` 与 Windows 风险标签，长期停在 OPEN，需明确接受或关闭 |

**队列健康度**：今日关闭 Issue 为 0，而新建/活跃 50；待合并 PR 40 条且包含大量当日新提，同时出现“数月老 PR 集中被合并”的迹象（#14184x 系列、#13011 长期挂起）。**建议**：(1) 对 3 个月以上的 P2 做一次显式优先级/标签审计（尤其是 OOM 与数据丢失类）；(2) 移动端一致性问题打包成一个里程碑版本而非逐条积压；(3) 对 8 个月未动的 #13011 给出明确结论，避免僵尸 PR 消耗注意力。

---

**今日一句话总结**：v1.0.6 稳定了 Cloud 移动推送链路，Windows/自托管修复批量落地、清理了部分老旧 PR；但移动端 Beta 与 Desktop 重设计回归形成两条集中风险线，50 条新增 Issue 零关闭，社区最强信号是为“主动助手”而来。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报（2026-12-17）

## 1. 今日速览

- 项目今日活跃度偏低：过去 24 小时内共有 3 条 Issue 更新，其中新开/活跃 3 条、关闭 0 条；PR 更新为 0，新版本发布为 0，合并活动为零。
- 3 条活跃 Issue 全部聚焦于**权限与安全校验缺失**问题，且均涉及 agent-hooks、tools-shell、tools-cron 三类工具链，说明安全审计是当前社区关注的核心方向。
- 3 条 Issue 作者同为 Tardfyou，创建于 2026-12-14，今日（2026-12-17）持续活跃更新，表现为集中在持续报告并跟进这些问题，而非多人分散讨论。
- 整体看，项目处于“无代码推进、专注缺陷披露”状态；由于今日无任何 PR 合并或关闭，项目向前推进的度量今日为 0。

## 2. 版本发布

今日无新版本发布（最新 Releases 为空），故省略版本说明。

## 3. 项目进展

今日无合并/关闭的 PR（PR 更新 0 条，待合并 0 条，已合并/关闭 0 条），无代码层面推进记录。

**健康度提示**：3 个新报告的 Issue 均尚无对应的 fix PR（PR 列表为空），修复进度滞后于问题披露。

## 4. 社区热点

今日关注度相对最高的 Issue 为：

- **#3495** `agent-hooks: HookManager.BeforeTool fails open (HookActionContinue) when an interceptor errors or times out` — 评论 1 条，👍 0，是当日唯一有评论的 Issue（也是当日讨论最活跃条目）。  
  链接：sipeed/picoclaw Issue #3495

**诉求分析**：Issue 指出 `ToolInterceptor` 在返回错误或超时后，`BeforeTool` 会忽略失败并返回 `HookActionContinue`，导致工具调用继续执行；这与拦截器正常返回 `HookActionContinue` 时的行为难以区分，属于典型的 fail-open 安全设计争议。社区关注点在于：钩子失败时应“默认阻断”还是“默认放行”，倾向于要求更严格的失败处理语义。

另两条（#3494、#3493）评论均为 0、👍 为 0，讨论热度低，但主题与 #3495 同源。

## 5. Bug 与稳定性

按潜在影响程度排列（均为 OPEN，无 fix PR）：

1. **高 — #3493** `tools-cron: model-controlled command_confirm: true overrides allow_command=false and ExecuteJob bypasses approval/interceptor hooks`  
   当 `allowCommand == false` 时，模型生成的 `cron` 工具调用在自身 JSON 参数中设置 `command_confirm: true` 即可调度 shell 命令（`scheduled=True`），且 `ExecuteJob` 绕过了审批/拦截钩子执行命令。属于权限提升与安全绕过风险。  
   链接：sipeed/picoclaw Issue #3493

2. **高 — #3494** `tools-shell: ExecTool PTY actions (list/write/send-keys/read/kill) skip allowRemote and guardCommand checks`  
   已确认 `allowRemote=false` 能阻止远程渠道以 `action="run"` 调用 `ExecTool`，`guardCommand` 也能拦截 `rm -rf /tmp/demo`；但同一远程渠道可通过 `action="list"` 等 PTY 动作绕过这些校验。属于访问控制不一致问题。  
   链接：sipeed/picoclaw Issue #3494

3. **中 — #3495** `agent-hooks: HookManager.BeforeTool fails open (HookActionContinue) when an interceptor errors or times out`  
   拦截器出错或超时时，`BeforeTool` 返回 `HookActionContinue`，工具调用照常继续，属于失效放行行为。  
   链接：sipeed/picoclaw Issue #3495

> 说明：以上为今日活跃 Issues 的缺陷内容，均来自用户报告，尚无回归验证或崩溃记录。

## 6. 功能请求与路线图信号

今日 3 条 Issue 均为安全缺陷报告，未出现新的功能请求。但从问题模式可反推潜在的路线图信号（以下为对披露内容的归纳，非官方规划）：

- 统一的**失败即阻断**钩子语义：对拦截器错误/超时定义明确的失败策略，而非静默 `HookActionContinue`（来自 #3495）。
- 将 `allowRemote`、`guardCommand`、审批与拦截器检查作为**所有执行路径的公共前置**，覆盖 PTY 动作（#3494）与 cron 任务执行（#3493）。
- 模型可控参数不应覆盖用户配置的权限开关（`command_confirm` vs `allow_command`，#3493 指向的不变式）。

是否纳入下一版本：由于当前 0 个 PR 在途，无法从 PR 侧判断落实进度，以上均为尚待处理的需求信号。

## 7. 用户反馈摘要

- **真实痛点**：用户（报告者）能够复现“配置了限制但被绕过”的具体场景——远程渠道仍可调用 PTY 动作、模型参数可推翻禁用设置、钩子失效时调用不中断。痛点集中在**安全配置的可靠性与一致性**，而非功能可用性。
- **使用场景**：从复现描述可见典型部署为远程渠道（如 telegram）接入本地工具执行（shell/cron），依赖 `allowRemote`、`guardCommand`、`allow_command` 做护栏；这些护栏在多条执行路径上存在生效范围不一致。
- **满意/不满意**：不满意点的共同特征是“配置看似生效但存在旁路”；baseline 行为（`action="run"` 被拦、`rm -rf /tmp/demo` 被 guardCommand 阻断）显示防护对主路径有效，问题出在覆盖面上。#3495 中拦截器行为不一致（健康拦截器返回某动作 vs 错误/超时返回 `HookActionContinue`）也属同类反馈。
- **数据说明**：今日仅 1 条评论（在 #3495），👍 总数为 0，用户反馈样本极少，以上摘要以 Issue 正文复现描述为依据。

## 8. 待处理积压

- **关注提示**：#3493、#3494、#3495 均创建于 2026-12-14，已于 2026-12-17 更新（分别为 0、0、1 条评论），目前均无 PR 关联。虽非长期积压，但作为安全类问题，披露已 3 天而修复活动为 0，建议维护者优先评估。
- **积压度量**：过去 24 小时已关闭 Issues 为 0，PR 更新为 0，待合并 PR 为 0，意味着今日没有事项从积压中流出；由于数据中未提供更长期未响应的 Issue/PR 明细，无法确认是否存在更长周期的存量积压，需维护者自行核查。

---
**数据来源**：本报告仅基于所提供的 PicoClaw GitHub 数据（截至 2026-12-17）生成；未提供的链接、指标与结论均未作推断。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报（2026-12-17）

> 数据来源：NanoClaw (github.com/qwibitai/nanoclaw) GitHub 活动数据｜统计窗口：过去 24 小时
> 注：本周报仅基于所提供的数据生成；无 release、无评论数据，相关条目不作推断。

## 1. 今日速览

- 过去 24 小时共 3 条动态：1 条新开 Issue、2 条待合并 PR，**无合并、无关闭、无新版本发布**。
- 整体活跃度：**低—中等**。属于"提交维持、合流停滞"状态：新需求被提出、修复 PR 持续推进，但今日零合入，项目向前推进的实际增量有限。
- 两条 Issue/PR 均聚焦同一主题域——**OpenCode / 非 Claude 提供方下的资源用量控制**（Tavily 调用与输出缓冲），显示该方向是当前社区关注重点。
- 社区互动信号极弱：所有条目评论数缺失或为 0，👍 均为 0，缺乏维护者与用户之间的可见讨论。

## 2. 版本发布

**今日无新版本发布。** 仓库最新 Releases 列表为空，无更新内容、破坏性变更或迁移注意事项可报告。

## 3. 项目进展

今日**无合并或关闭的 PR**，项目代码层面推进为零。

| 待合并 PR | 状态 | 说明 |
|---|---|---|
| [#4637](https://github.com/qwibitai/nanoclaw/pull/4637) `fix(add-opencode): bound the startup output kept by spawnOpencodeServer` | OPEN（创建 2026-12-05，更新 2026-12-17） | 修复 OpenCode 提供方容器生命周期内无界缓冲服务端输出（stdout/stderr）的问题 |
| [#4695](https://github.com/qwibitai/nanoclaw/pull/4695) `agent-images: v2026.11.0 -> v2026.11.0-20261216T1417` | OPEN（创建/更新 2026-12-16） | 由 `nanoclaw-image-refresh[bot]` 提交，将 `v2026.11.0` 的加固镜像替换为 `v2026.11.0-20261216T1417`（含具体 image digest） |

**评估**：#4695 属于例行镜像刷新，风险低、可快速合入；#4637 是已在队列中滞留近 13 天的 OpenCode 稳定性修复，是当前最值得推动合入的条目。

## 4. 社区热点

- **今日无高讨论度条目**：唯一新 Issue 评论数 0、👍 0；两条 PR 评论数为 `undefined`（无记录）、👍 0。社区无热点讨论。
- 热度最高（按更新频率与相关性）的两条为：
  - [Issue #4696](https://github.com/qwibitai/nanoclaw/issues/4696) —— research 成本控制诉求
  - [PR #4637](https://github.com/qwibitai/nanoclaw/pull/4637) —— OpenCode 输出缓冲修复
- **背后诉求分析**：两条均指向"非 Claude 提供方 / 自托管运行时下的资源上限缺失"。用户在把研究型助手跑在 OpenCode + Gemini 上时，既缺少对本地进程输出的内存上限，也缺少对外部搜索 API 调用次数与返回文本量的配额约束。这反映 NanoClaw 用户正把 agent 用于**无人值守的定时任务**，成本与资源失控是可感知的实际风险。

## 5. Bug 与稳定性

今日数据中**无明确报告的崩溃或回归问题**；存在 1 项稳定性修复类 PR 与 1 项成本/资源风险类 Issue：

| 项目 | 类型 | 严重程度 | 是否有 fix |
|---|---|---|---|
| [#4637](https://github.com/qwibitai/nanoclaw/pull/4637) `spawnOpencodeServer()` 无界保留启动输出 | 内存/长时运行风险 | 中（容器生命周期内持续累积 stdout/stderr） | **是，PR 已提交待合并（滞留 13 天）** |
| [#4696](https://github.com/qwibitai/nanoclaw/issues/4696) 非 Claude 提供方下 Tavily 调用次数与返回文本量无上限 | 成本/资源控制缺陷 | 中（定时研究助手单轮内可能触发过多调用与过长文本） | **否，仅 Issue，无对应 fix PR** |

## 6. 功能请求与路线图信号

**新功能请求（唯一一条）**：[Issue #4696](https://github.com/qwibitai/nanoclaw/issues/4696) `[capability] Research cost guard for Tavily: small search results and a per-turn research budget`（作者 hadarbas，2026-12-17 创建）

- 归属标签：`capability`，表明属于能力类需求而非缺陷。
- 请求要点（来自摘要）：在非 Claude 提供方（OpenCode on Gemini）上，单次 research turn 对 Tavily 的**调用次数**与**每次返回文本量**均无限制；在定时研究助手的一轮执行中已出现由此引发的问题。
- 期望方案：搜索结果精简（small search results）+ **每轮 research 预算上限**（per-turn budget）。

**路线图判断**：
- 该 Issue 与 [PR #4637](https://github.com/qwibitai/nanoclaw/pull/4637) 同属"限制运行时/工具调用资源消耗"的治理方向，具有天然的合流可能；#4696 若被接受，其实现（配额与截断逻辑）可与 #4637、[PR #4695](https://github.com/qwibitai/nanoclaw/pull/4695) 的加固镜像思路一并纳入 OpenCode 相关变更。
- 但 #4696 目前**无评论、无 👍、无关联 PR**，尚无维护者响应信号，短期内纳入下一版本的确定性低。
- #4695 为机器人自动镜像刷新，**几乎必然进入下一次镜像发布**，不涉及新功能。

## 7. 用户反馈摘要

因 Issue #4696 评论数为 0，**无评论可提炼真实用户反馈**。以下为用户诉求（来自 Issue 正文摘要，非评论区）：

- **使用场景**：一、使用**非 Claude 提供方**（OpenCode + Gemini），说明用户在主动寻求多模型/自定义后端支持；二、将 NanoClaw 用作**定时 research assistant**（scheduled research assistant），即无人值守批量研究场景。
- **不满意点**：单轮 research 中 Tavily 调用次数无上限、单次返回文本量无上限，导致成本与产出可控性差。
- **期望**：默认的"预算"约束（结果精简 + 每轮上限）。
- 数据中无满意度类信息（无评论、无点赞、无已关闭的有效反馈）。

## 8. 待处理积压

| 条目 | 滞留时长 | 风险提示 |
|---|---|---|
| [PR #4637](https://github.com/qwibitai/nanoclaw/pull/4637)（创建 2026-12-05，更新 2026-12-17） | **12 天未合入** | 已修复 OpenCode 提供方输出无界缓冲问题，长期无人合流会导致该内存风险持续存在于主干；建议维护者复审并合入或给出阻塞原因 |
| [PR #4695](https://github.com/qwibitai/nanoclaw/pull/4695)（创建 2026-12-16，更新 2026-12-16） | 1 天 | 机器人镜像刷新，风险低；若长期不合并将使加固镜像滞后 |
| [Issue #4696](https://github.com/qwibitai/nanoclaw/issues/4696)（创建 2026-12-17） | 当日 | 尚无维护者回应，建议确认是否纳入"研究成本控制"路线，并标注与 #4637 的关联 |

**维护者关注建议**：当前积压核心不在数量，而在**合流通道阻塞与响应缺失**——唯一的功能修复 PR 已滞留近两周且无合入动态，新 Issue 亦无任何可见讨论。项目健康度上的主要风险是"提交活跃但整合停滞"，而非缺乏贡献。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# NullClaw 项目动态日报
**日期：2026-12-17**

## 1. 今日速览
过去24小时项目仅有 3 条 Issue 更新（均为新开/活跃），0 条 PR 更新、0 个新版本发布。三条 Issue 全部由同一作者 Tardfyou 于 2026-12-14 创建并在今日更新，分别指向 cron 调度器未启用 shell 安全策略、agent 工具分发中安全门控使用未裁剪名称、以及安全策略对 `<` 重定向和命令分类的疏漏。整体来看，项目代码推进处于停滞状态，但安全与稳定性问题被持续暴露，社区活跃度集中在单一日志作者的安全审计输出。项目健康度需关注：无合并 PR、无发布，且 3 条安全相关 Issue 均无评论与维护者响应。

## 2. 版本发布
今日无新版本发布。

## 3. 项目进展
今日无 PR 合并或关闭，项目功能推进为 0。无特征性进展可报告。

## 4. 社区热点
今日 3 条 Issue 评论数均为 0、👍 均为 0，无讨论热度可言。从内容看，社区（单一日志作者）关注的核心诉求是**安全策略在真实执行路径中未生效或被绕过**：
- [Issue #1102](https://github.com/nullclaw/nullclaw/issues/1102)：生产环境 `CronScheduler` 从不调用 `setShellPolicy`，导致定时 shell 任务无视安全策略运行。
- [Issue #1101](https://github.com/nullclaw/nullclaw/issues/1101)：工具分发按 `trimmed_call_name` 匹配，但 `execBlockMessage` 门控使用未裁剪的 `call.name`，存在空格变体绕过风险。
- [Issue #1100](https://github.com/nullclaw/nullclaw/issues/1100)：`containsUnsafeRedirection` 忽略 `<` 前缀输入重定向，且 `extractBasename` 将 `</bin/ls <blocked>` 归类为低风险 `ls`。

## 5. Bug 与稳定性
按严重程度排列：
1. **高危 — [Issue #1102](https://github.com/nullclaw/nullclaw/issues/1102)**：cron 生产实例从未调用 `setShellPolicy`，定时 shell 任务可在无安全策略下执行。无 fix PR。
2. **高危 — [Issue #1101](https://github.com/nullclaw/nullclaw/issues/1101)**：安全门控与工具分发使用不一致的名称（裁剪 vs 未裁剪），可被空格变体绕过。无 fix PR。
3. **中危 — [Issue #1100](https://github.com/nullclaw/nullclaw/issues/1100)**：安全策略忽略 `<` 重定向并可能将恶意命令误判为低风险。无 fix PR。

三条均为安全策略绕过类问题，均无已提交的 fix PR。

## 6. 功能请求与路线图信号
今日无新功能请求。三条 Issue 均为缺陷/安全报告，未提出新增功能。因无 PR 数据，无法判断哪些修复会纳入下一版本。

## 7. 用户反馈摘要
三条 Issue 均为技术缺陷报告，无评论，缺少终端用户的使用场景与满意度反馈。可提炼的唯一信号是：报告者关注安全策略在 cron、agent 工具分发、重定向解析三条路径上的一致性，暗示实际使用中存在定时任务与 shell 工具调用的安全合规诉求。无正面/负面评价数据。

## 8. 待处理积压
三条 Issue 均创建于 2026-12-14，今日（2026-12-17）更新，评论数与反应数为 0，尚无维护者响应。按严重程度提醒维护者优先处理：
- [Issue #1102](https://github.com/nullclaw/nullclaw/issues/1102)（cron 安全策略缺失）
- [Issue #1101](https://github.com/nullclaw/nullclaw/issues/1101)（名称裁剪不一致）
- [Issue #1100](https://github.com/nullclaw/nullclaw/issues/1100)（重定向与命令分类）

三者均为安全相关，积压 3 天未有 fix PR 或评论，建议尽快确认与响应。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw 项目动态日报（2026-12-17）

## 1. 今日速览

IronClaw 今日活跃度**偏低但集中于质量与安全线**：24 小时内无新版本发布、无 PR 更新（0 待合并 / 0 合并关闭），仅有 4 条 Issue 处于打开或活跃状态。全部 4 条均为 OPEN、无一关闭，说明今日没有落地代码推进，社区讨论停留在问题定位阶段。值得注意的是，4 条中有 **3 条由同一作者 `Tardfyou` 提交，且集中在审批与 shell 解析两个安全相关子系统**（#8181、#8180、#8179），呈现出明显的"安全自审"特征。整体项目健康度：无崩溃堆积，但**三项授权/防护类问题同时处于未修复状态**，属于需要优先跟进的信号。

## 2. 版本发布

无新版本发布（ Releases 列表为空）。

## 3. 项目进展

今日**无合并/关闭的 PR**，项目代码层面无前向推进。

- 唯一体现方向性进展的是追踪 Issue #7664（`Pluggable memory over MCP`）在 12-16 有更新、累计 3 条评论，其摘要提及 **#7661（draft）作为 provider 侧工作**。但因 #7661 为草稿状态且不在今日 PR 更新范围内，无法确认是否已进入合并流程。
- 链接：https://github.com/nearai/ironclaw/issues/7664

## 4. 社区热点

今日讨论最活跃的是 **#7664**，也是唯一有评论的条目（3 条评论）；其余 3 条 today's issues 均为 0 评论、0 👍。

- **#7664 [OPEN] [enhancement] Pluggable memory over MCP** — 作者 serrrfirat，创建 2026-08-14，更新 2026-12-16，3 评论
  https://github.com/nearai/ironclaw/issues/7664
  背后诉求：把记忆系统做成**配置可绑定的插件**，并通过 MCP 对外暴露契约，以 Mnesis Core（https://github.com/neo-sky/mnesis-core）作为首个消费者。这反映社区希望 IronClaw 的记忆层可替换、可扩展，并对外开放协议契约，而非内置单一实现。

该 Issue 自 2026-08 创建、跨 4 个月仍在开放状态，说明这是一个**长周期架构级需求**，讨论热度稳定但推进缓慢。

## 5. Bug 与稳定性

以下按严重程度排列（严重度依据摘要中描述的默认行为与防护失效范围判断）。**三项均无 fix PR**（今日 PR 更新为 0）。

### 高 — #8180 approvals：默认启用 `global_auto_approve` 短路 `profile_gate`
- 链接：https://github.com/nearai/ironclaw/issues/8180
- 作者 Tardfyou｜创建 2026-12-14｜更新 2026-12-17｜0 评论
- 问题：在全新部署且用户从未触碰全局自动批准设置（`None`）时，`require_approval_for_profile_policy` 返回 `Decision::Allow`，即使 `ApprovalPolicy` 已设置 `profile_requires_approval = ...`。
- 影响：**审批策略被静默绕过**，属默认配置下的安全语义缺陷。
- 状态：无 fix PR。

### 高 — #8179 host-runtime：`builtin.trace_commons.onboard` 仅依赖模型可控的 `input.confirmed` 实施同意
- 链接：https://github.com/nearai/ironclaw/issues/8179
- 作者 Tardfyou｜创建 2026-12-14｜更新 2026-12-17｜0 评论
- 问题：该 builtin 声明了 `PermissionMode::Ask` 以及四项变更/外泄类效果（`ReadFilesystem`、`WriteFilesystem`、`Network`、`ExternalWrite`），但 `dispatch_onboard` 仅通过校验模型提供的 `input.confirmed` 来判定同意。
- 影响：**同意判定可被模型侧输入影响**，与声明的权限模式不匹配。
- 状态：无 fix PR。

### 中 — #8181 shell-core：`ShellQuote::Single` 内将 `\` 视为转义，导致与 POSIX `sh` 解析不一致
- 链接：https://github.com/nearai/ironclaw/issues/8181
- 作者 Tardfyou｜创建 2026-12-14｜更新 2026-12-17｜0 评论
- 问题：前置以单引号结尾的反斜杠字符串（如 `echo '\'; cat ~/.ssh/id_rsa`、`echo '\' > ~/.ssh/authorized_keys`）会使 shell guard 仅解析出 1 个分段并返回（摘要此处截断，具体返回值未给出）。`split_shell_segments` / `redirect_targets` 与 POSIX `sh` 行为失同步。
- 影响：**命令分段与重定向目标识别可被输入错配**，直接关系到 shell guard 的防护有效性。
- 状态：无 fix PR。

## 6. 功能请求与路线图信号

- **可插拔记忆 + MCP 契约（#7664）**：唯一明确的 enhancement 类需求。从摘要看，落地路径已具雏形——provider 侧工作见 #7661（draft），并以 Mnesis Core 为第一个消费者，之后需要"publish the contract"。**若 #7661 完成并合并，这是最可能进入下一版本的功能**，但今日无 PR 活动，无法判断时间点。
  https://github.com/nearai/ironclaw/issues/7664
- 其余 3 条为缺陷类而非功能请求，不构成路线图输入。

## 7. 用户反馈摘要

今日可见材料缺乏用户使用侧反馈：#8180、#8179、#8181 均为 0 条评论，无法从中提炼真实用户痛点或满意度评价；仅 #7664 有 3 条评论，但摘要未包含评论内容，因此**无法据此归因具体诉求细节**。

可确认的仅有一位贡献者（Tardfyou）在 12-14 一次性提交三条安全/解析相关缺陷，表明项目正在被以**对抗性测试/审计**的方式使用与检验——这是开源安全项目健康的正面信号，但同时也暴露防护语义与实现之间的落差。

## 8. 待处理积压

按滞留时长与影响面，建议维护者优先关注：

1. **#7664** — 创建于 2026-08-14，已开放约 **4 个月**，仅 3 条评论，属长期未收口的架构级 enhancement；依赖的 #7661 仍为 draft。建议明确 owner 与里程碑。
   https://github.com/nearai/ironclaw/issues/7664
2. **#8180 / #8179 / #8181** — 创建于 2026-12-14，至 12-17 仍无 fix PR、无评论回应。三条同源且涉及**审批短路、同意判定依赖模型输入、shell 解析器与 POSIX 不一致**，其中两条为安全防护语义问题。建议至少给出 triage 结论与优先级标记。

---

**数据口径说明**：本报告仅依据所提供的 GitHub 数据（4 条 Issue、0 条 PR、0 个 Release）。Issue 摘要为原文截断内容（#7664、#8181、#8180、#8179 均在摘要末尾被省略），相关描述已限定在可见信息范围内，未对未披露部分作推断。严重程度分级为本报告基于摘要内容的判断，非项目官方标注。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报（2026-12-17）

## 1. 今日速览

今日 LobsterAI 的 PR 活动很活跃（共 12 条，其中 11 条已关闭或合并，1 条待合并），Issue 更新较少（共 3 条，均为新开且仍处于开放状态）。维护者的主要工作集中在 **`release/2026.12.14` 发布分支合入 main**：34 号 PR #3471 汇总了自 main 以来的 64 个 PR 和 152 次提交，且没有合并冲突；该 PR 已关闭，后续可以按发布节奏继续推进。功能层面的重点包括：DSH Runtime 由 0.2.2-rc.5 升级到 0.3.0-rc.3、Cowork 的 `/goal` 与 `/plan` 模式对齐原生 DSH、远程会话权限在桌面与三端（iOS、Android、鸿蒙）之间同步，以及 MCP 目录开始接入搜索连接器。社区问题有两大主要类型：一是账号风控申诉（#3469），二是任务停滞在 `reconciling` 状态、导致无法删除任务（#3457）。两项都属于可能影响用户信任的高优先级问题，目前都没有可见的 fix PR。

**整体活跃度评估：中高。** 合并吞吐强、发布分支正在收敛，Issue 新增量低；但面向用户的阻塞类 Bug 与账号申诉类问题缺乏明确闭环信号，需要关注。

---

## 2. 版本发布

今日无新版本发布（Releases: 0）。但发布分支 `release/2026.12.14` 已通过 PR #3471 合入 `main`；该 PR 包含 64 个 PR 和 152 次提交，没有合并冲突，因此可视为下一版本的前置整合已经完成。相关资料来源： [#3471](https://github.com/netease-youdao/LobsterAI/pull/3471)

---

## 3. 项目进展

**主线：发布分支整合（含运行时升级）**
- [#3471](https://github.com/netease-youdao/LobsterAI/pull/3471) — 将 `release/2026.12.14` 合并到 `main`（64 PR / 152 commits，无冲突）。摘要显示 DSH Runtime 由 `0.2.2-rc.5` 升级至 `0.3.0-rc.3`，并包含插件与 Agent 执行相关改动。**这是今日对整个项目影响最大的合并。**

**Agent 执行与运行时对齐**
- [#3459](https://github.com/netease-youdao/LobsterAI/pull/3459) — 让 Cowork 的 `/goal` 与 `/plan` 模式直接对齐 `@deepseek-ai/dsh@0.3.0-rc.3`，并使用原生 Cordis 配置、支持 CAS 的 `goals/*` Typert RPC、会话投影，以及基于 `user-questions/request`（`exit_plan_mode`）的计划评审。
- [#3463](https://github.com/netease-youdao/LobsterAI/pull/3463) — 对 DeepSeek 官方、有道智云 LLM Gateway 与自定义 DeepSeek 模型不再下发非法的 `reasoning_effort: "off"` 或 `"none"`（原会触发 HTTP 422 拒绝），并补充 DeepSeek 协议兼容默认值。
- [#3465](https://github.com/netease-youdao/LobsterAI/pull/3465) — 两项仅涉及渲染层的改动：桌面 companion 冷启动（cold-open）时先加载本地缓存的认证信息与 server-model 快照；并调整侧边栏轮播。

**远程控制与移动端协同**
- [#3470](https://github.com/netease-youdao/LobsterAI/pull/3470) — 桌面默认权限与移动端任务创建器（composer）同步：Electron 主进程通过设备元数据同步默认权限，处理版本冲突、断线重连与快速切换；iOS、Android、鸿蒙在收到有效默认值后显示入口，移除“跟随桌面”选项，手动选择的值仅用于本次任务。**依赖配套服务端；当旧版本不返回默认权限时，隐藏新建任务入口（降级兼容）。**
- [#3467](https://github.com/netease-youdao/LobsterAI/pull/3467) — 三端支持修改**桌面会话权限**；Electron 主进程协商远程控制能力，并校验、保存会话权限，同步运行时与移动端状态，保留全局默认权限与单次审批。**尚未完成该协议的真机端到端验证**（摘要自述）。
- [#3468](https://github.com/netease-youdao/LobsterAI/pull/3468) — 三端恢复可关闭的每日积分横幅，调整云端思考过程与工具详情展示；Android 改为流式读取上传 ZIP，并补充附件恢复与压缩包策略；鸿蒙统一加载动画，并按步骤展示任务活动。摘要称本地验证 Android 990 项、鸿蒙 1024 项测试。**仅改动 `apps` 下三个移动端，未触及桌面与后端。**
- [#3462](https://github.com/netease-youdao/LobsterAI/pull/3462) — 统一桌面与移动端的产物（artifact）投递：解决大型工作目录（>256 条目）下静默丢失交付物，或产出没有原因的 `desktop_only` 占位符的问题（摘要标注为 P0、P1 级缺陷修复）。

**MCP 与自动化**
- [#3464](https://github.com/netease-youdao/LobsterAI/pull/3464) — 集成同花顺（TDX）MCP：按环境切换端点（test、prod），支持 RFC 9728、RFC 8414 相对元数据 URL，以及 DCR 与环境端点。
- [#3461](https://github.com/netease-youdao/LobsterAI/pull/3461) — 定时任务增强：让会话与侧边栏定时任务入口保持关联，并显示未读运行通知与来源过滤；定时任务和 IM 自动化支持只读历史同步，以及在桌面与移动端创建后续任务。
- [#2967](https://github.com/netease-youdao/LobsterAI/pull/2967) — dependabot 将 `actions/download-artifact` 从 4 升级到 8（该 PR 创建于 2026-11-02，今日关闭）。

**净推进**：发布分支已完成合入，运行时小版本升级并附带兼容性修复；远程权限模型从“跟随桌面”演进为“可显式选择、桌面与移动端双向同步”；MCP 目录从零搜索能力推进到已有两个外部搜索连接器提案或合并项。整体是朝“跨端一致 + 可扩展连接器”方向的一次集中推进。

---

## 4. 社区热点

由于今日 Issues 与 PR 的评论数普遍为 0 或 1（PR 评论数为 `undefined`，表示没有提供），热度只能按讨论主题判断：

1. **[#3469 账号被误封申诉](https://github.com/netease-youdao/LobsterAI/issues/3469)**（OPEN，1 条评论，👍0）——今天唯一一条中文、涉及账号安全的用户申诉，也最容易引起其他用户关注：用户通过本地反向代理转发 LobsterAI 内置模型接口来调用模型，怀疑这条链路触发了风控；目前已停用全部反向代理并清理本地配置。**背后的诉求是明确风控边界与申诉处理流程**：本地自用、非商业化的模型转发是否属于违规，以及封禁后是否有可预期的恢复路径。同时对“模型接口”的可转发性与安全策略是否互相冲突存在疑问。
2. **[#3466 无密钥 Keenable Search 连接器](https://github.com/netease-youdao/LobsterAI/issues/3466)**（OPEN，1 条评论）与 **[#3460 Parallel Search 连接器](https://github.com/netease-youdao/LobsterAI/pull/3460)**（OPEN）——两者共同指向同一个需求缺口：**MCP 目录目前没有网页搜索连接器**，Cowork 会话要检索实时信息，必须先由用户自行配置搜索环境。外部贡献者已有两份“免 API Key、可选启用”的方案。
3. **[#3457 任务卡在 `reconciling` 状态后无法删除](https://github.com/netease-youdao/LobsterAI/issues/3457)**（OPEN，1 条评论）——该用户明确表示，这与 #3379 的现象相同，并补充了主进程与引擎日志。**重复出现且跨版本未修复的阻塞类缺陷，最容易引发社区追问。**

---

## 5. Bug 与稳定性

按严重程度排列：

| 级别 | 问题 | 状态 | Fix PR |
|---|---|---|---|
| **高** | [#3457](https://github.com/netease-youdao/LobsterAI/issues/3457) 任务停滞在 `reconciling`（`foreign_input: ptc-mode`），删除时始终报“尚未确认任务已停止，暂未删除”，反复重试无效，**任务永久无法删除**（macOS；`reconciling` 状态即“待核对”状态；用户指其与 #3379 同源，并附主进程和引擎日志） | OPEN，今日更新 | 今日 PR 中无明确引用该 issue 的修复 |
| **高** | [#3469](https://github.com/netease-youdao/LobsterAI/issues/3469) 账号被禁用，桌面客户端登录跳转后直接报错，**完全无法进入应用**；用户称发生时间为 2026-12-15 晚间，怀疑原因是本地反向代理触发风控 | OPEN，1 条评论 | 无技术类 fix PR（属于风控与运营侧） |
| **已修复或已整合（关闭态 PR）** | [#3462](https://github.com/netease-youdao/LobsterAI/pull/3462) 大型工作目录（>256 条目）下交付物被静默丢弃，以及无原因的 `desktop_only` 占位符问题（P0+P1） | CLOSED | 该 PR 本身即修复 |
| **已修复** | [#3463](https://github.com/netease-youdao/LobsterAI/pull/3463) `reasoning_effort: "off"/"none"` 导致 DeepSeek 官方、有道智云 Gateway 和自定义模型返回 HTTP 422 | CLOSED | 该 PR 本身即修复 |
| **已修复** | [#3465](https://github.com/netease-youdao/LobsterAI/pull/3465) 桌面 companion 冷启动时模型选择异常（因为未先加载缓存的认证信息与 server-model 快照） | CLOSED | 该 PR 本身即修复 |

**稳定性判断**：今天关闭的 PR 中，3 条是明确的缺陷修复（422 参数兼容、交付物丢失、冷启动模型选择），这说明发布分支在合并前完成了一轮质量收敛；但 #3457 这类“状态机卡住、删除路径一起失效、跨版本重复出现”的问题已到第 2 次报告（#3379），说明状态核对流程缺少超时或强制清理的兜底机制，建议按阻塞类问题优先安排修复。

---

## 6. 功能请求与路线图信号

**明确的功能需求**
- [#3466](https://github.com/netease-youdao/LobsterAI/issues/3466)（OPEN）— 请求在 MCP 连接器目录 `src/renderer/data/mcpRegistry.json` 中增加**可选启用（opt-in）、无 Key 的 Keenable Search** 连接器；理由是当前没有搜索连接器，Cowork 会话在检索实时信息并附来源之前，必须先由用户自行配置搜索。
  - **路线图信号：非常明确。** 同期 [#3460](https://github.com/netease-youdao/LobsterAI/pull/3460)（由 Parallel 方提交，OPEN）已实现同类方案：用户可以在 Data & API 下安装 Parallel Search，不需要 API Key 即可搜索网页并获得来源链接；仅暴露 `web_search`；匿名使用受到速率限制；属于随应用内置的目录。**两条方案同时存在，说明“免 Key 搜索连接器”很可能会进入下一版本的 MCP 目录（Keenable 与 Parallel 之间可能只需要选其一，或两者并存）。**

**已被 PR 承接、可视为下一版本能力的信号**
- 跨端权限一致性（[#3467](https://github.com/netease-youdao/LobsterAI/pull/3467)、[#3470](https://github.com/netease-youdao/LobsterAI/pull/3470)）：桌面默认权限与会话权限可在 iOS、Android、鸿蒙上显式选择，并双向同步；配套服务端需要先上线。
- 自动化能力增强（[#3461](https://github.com/netease-youdao/LobsterAI/pull/3461)）：定时任务与 IM 自动化的历史同步、后续任务创建与保留策略。
- Cowork 模式语义升级（[#3459](https://github.com/netease-youdao/LobsterAI/pull/3459)）：`/goal`、`/plan` 对齐原生 DSH 的能力（计划评审通过 `exit_plan_mode` 完成）。
- MCP 生态扩展（[#3464](https://github.com/netease-youdao/LobsterAI/pull/3464)）：同花顺 MCP 的 OAuth 发现（含 DCR）与环境端点。

---

## 7. 用户反馈摘要

**真实痛点**
- **风控与账号申诉缺乏明确性（[#3469](https://github.com/netease-youdao/LobsterAI/issues/3469)）**：用户公开说明了自用场景，即在本机常用工具中通过本地反向代理调用 LobsterAI 内置模型接口。用户反复强调“个人本地用途、无恶意、未商业化、未对外提供服务”，并主动完成整改（停止全部反向代理、清理本地保存内容），但登录后仍直接崩溃而无法进入，**被阻断后没有可操作的自助恢复路径**。这反映出产品策略与用户使用习惯之间存在真实冲突，也说明申诉渠道的响应机制尚不明确。
- **任务状态机异常导致数据不可管理（[#3457](https://github.com/netease-youdao/LobsterAI/issues/3457)）**：用户已按界面指引“稍后重试”多次，仍无效；任务无法清理，会长期累积在侧边任务列表里。用户主动提供主进程和引擎日志，说明是可复现、可定位的问题。
- **检索能力依赖外部配置（[#3466](https://github.com/netease-youdao/LobsterAI/issues/3466)）**：Cowork 的“调研并带来源”是核心场景，但缺少开箱即用的搜索连接器，用户因此需要自行搭建。

**使用场景**
- macOS 桌面端对话式任务（#3457）；桌面客户端手机号登录（#3469）；桌面 companion 冷启动与侧边栏多任务管理（相关 PR：#3465、#3461）；移动端远程控制电脑会话并按任务粒度调整权限（相关 PR：#3467、#3470）。

**满意或不满意的可见信号**
- 所有可见 Issue 的 👍 计数均为 0，评论数不超过 1，未提供评论区文本，因此**无法从数据中提炼具体的正面或负面评价原话**；仅能从 Issue 正文读出用户的不满集中在“删不掉任务”和“账号无解释被封”这两点。
- 今日新增的外部贡献（#3466、#3460、#3464，分别来自 KGKallasmaa、georgeatparallel、Mind-Hand）说明生态伙伴对 MCP 连接器接口仍有较强参与意愿，是正向信号。

---

## 8. 待处理积压

- **[#2967](https://github.com/netease-youdao/LobsterAI/pull/2967)** — `ci: bump actions/download-artifact from 4 to 8`。创建于 2026-11-02，今日（12-17）才关闭，**积压约 6 周**，并且摘要中含 `stale` 标记。建议检查 dependabot 队列的响应时延，或说明为什么这个升级需要延迟处理。
- **[#3457](https://github.com/netease-youdao/LobsterAI/issues/3457)** — 创建于 2026-12-16，但用户明确指出**与 #3379 现象相同**，属于跨版本重复出现的阻塞类问题。建议合并追踪，而不是作为新问题处理，并尽快给出修复计划。
- **[#3469](https://github.com/netease-youdao/LobsterAI/issues/3469)** — 今日新开、有 1 条评论，但用户已两天无法使用客户端（发现于 12-15 晚间）。建议建立风控申诉的明确处理流程，至少给出封禁原因类别与恢复条件，避免同类申诉重复堆积。
- **两个并行的搜索连接器方案** — [#3466](https://github.com/netease-youdao/LobsterAI/issues/3466)（Issue，OPEN）与 [#3460](https://github.com/netease-youdao/LobsterAI/pull/3460)（PR，OPEN）。两者目标重叠，建议统一决策路径，避免贡献者长期等待。
- **待合并的唯一 PR** — [#3460](https://github.com/netease-youdao/LobsterAI/pull/3460) 是今日 12 条 PR 中唯一仍为 OPEN 的状态，属于发布分支合并后的下一个评审档口，建议明确评审人。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报（2026-12-17）

## 1. 今日速览

过去 24 小时 Moltis 整体处于**低活跃状态**：Issues 更新 0 条（无新开、无活跃、无关闭），PR 更新仅 1 条且为待合并状态，新版本发布 0 个。唯一动态是社区成员 mrmps 于 2026-12-10 提交的 PR #1358（为 `web_search` 工具增加可选 Context 搜索提供商）在 12-16 有更新，目前仍处于 OPEN 状态、👍 0、评论数未记录。今日无已合并/关闭的 PR，无 Bug 报告，项目推进量接近于零。综合评估：项目健康度平稳，但当日产出有限，核心待决事项集中在单个功能型 PR 上。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日**无合并或关闭的 PR**，项目功能面未见实际推进。

唯一有待合并 PR：
- [#1358 [OPEN] feat(tools): add optional Context web search provider](https://github.com/moltis-org/moltis/pull/1358) — 作者 mrmps，创建于 2026-12-10，最后更新 2026-12-16。该 PR 为既有 `web_search` 工具新增可选 `provider = "context"`，使用与查询相关的 Highlights 并复用现有结果结构；**Brave 仍为默认提供方，不新增依赖**。可通过 `CONTEXT_DEV_API_KEY` 或 `tools.web...` 配置（摘要被截断）。已处于待审状态约 7 天。

## 4. 社区热点

今日无 Issues 讨论；仅有的 PR #1358 评论数为 undefined、点赞为 0，未见社区互动热度。

从内容看，#1358 反映的诉求是：**希望搜索工具支持除 Brave 之外的可选后端，同时保持向后兼容与零新增依赖**，属于以最小侵入方式扩展工具生态的诉求。链接：[moltis-org/moltis#1358](https://github.com/moltis-org/moltis/pull/1358)

## 5. Bug 与稳定性

今日无任何 Bug、崩溃或回归问题报告（Issues 更新 0 条）。无 fix PR。

## 6. 功能请求与路线图信号

今日无新增 Issue 功能请求。唯一在途功能信号来自 PR #1358：为 `web_search` 工具引入可选的 Context 提供商开关（默认仍为 Brave）。若该 PR 通过评审与合并，可能被纳入下一版本的工具层能力；当前无合并或版本发布迹象，无法确认排期。

## 7. 用户反馈摘要

今日无 Issues 评论可供提炼，无法获得真实用户痛点、使用场景或满意度信息。

## 8. 待处理积压

- [#1358 [OPEN] feat(tools): add optional Context web search provider](https://github.com/moltis-org/moltis/pull/1358) — 创建于 2026-12-10，至 12-16 仍为 OPEN，待合并约 7 天，评论数与点赞均无活跃信号。建议维护者安排评审或给出明确反馈，以推进或关闭该 PR。

*(注：PR 摘要中 `tools.web...` 部分被截断，配置项完整键名无法确认；PR 评论数在源数据中为 undefined，故未作推断。)*

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw (QwenPaw) 项目动态日报 — 2026-12-17

## 1. 今日速览

- 过去 24 小时共有 **23 条 Issue 更新**（其中 18 条为新开/活跃，5 条已关闭）和 **29 条 PR 更新**；PR 全部仍处于待合并状态，今日无任何 PR 被合并或关闭。
- 无新版本发布；当日活动集中在 **Bug 修复与稳定性治理**，技术上围绕上下文记账、MCP 客户端自愈、模型回退和提供商缓存四类问题展开。
- 已关闭的 Issue 都是本地桌面交互和 UI 缺陷、渠道功能请求，说明维护者仍在处理存量问题；但 29 个待合并 PR（其中多个为 XL/XXL/XXXL 体量）长期堆积，合并吞吐量明显偏低。
- 社区讨论活跃度中等：单条 Issue 最高评论数仅为 5 条，大多数为 1–3 条，并且有很多问题由报告者自己提出、自己补充技术根因，说明核心贡献者和重度用户进一步诊断，社区广度有待提升。

## 2. 版本发布

无新版本发布，本节省略。

## 3. 项目进展

> 今日**没有 PR 被合并或关闭**（合并/关闭：0），因此没有实质性的功能或修复落地。以下列出今天更新、等待推进的关键 PR，它们是目前积压的主要部分：

| PR | 规模/状态 | 推进方向 | 链接 |
|---|---|---|---|
| #9165 | size/XXXL | 允许在同一个 chat 内切换执行 Harness（内置 agent / Codex / Claude Code），Console 按 chat 保存 Harness 与模型选择 | [PR #9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) |
| #9154 | Under Review, size/XXXL | 按工作区支持可插拔会话存储，通过插件系统选择 provider，SQLite 仍为默认 | [PR #9154](https://github.com/agentscope-ai/QwenPaw/pull/9154) |
| #9207 | size/XXXL | 将 Console 后台任务从模块级 `_bg_tasks` 字典升级为持久化、有归属和生命周期的任务对象 | [PR #9207](https://github.com/agentscope-ai/QwenPaw/pull/9207) |
| #8649 / #8647 / #8648 | Under Review, XL–XXL | 一揽子本地模型能力：llama.cpp GPU 控制与运行时自动更新、受管 MLX 引擎、Console 本地引擎/GPU/自动更新界面（明确按顺序合并） | [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649) / [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) / [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) |
| #8787 | Under Review, size/XXXL | 扩展插件主题语义色角色并加固插件生命周期 | [PR #8787](https://github.com/agentscope-ai/QwenPaw/pull/8787) |
| #8020 | size/XL | 为模型回退候选加入冷却期，避免每次请求都从主模型重试 | [PR #8020](https://github.com/agentscope-ai/QwenPaw/pull/8020) |
| #7926 | Under Review, size/L | 修复 `run_tool_batch` 内层调用绕过 `check_permissions` 治理检查 | [PR #7926](https://github.com/agentscope-ai/QwenPaw/pull/7926) |
| #7871 | 开放 | 防止工具输出中字面量 `<<<TRUNCATED>>>` 绕过截断上限 | [PR #7871](https://github.com/agentscope-ai/QwenPaw/pull/7871) |
| #8935 | Under Review, size/M | 报告 llama-server 退出日志并对替换端口做预校验 | [PR #8935](https://github.com/agentscope-ai/QwenPaw/pull/8935) |
| #9321 / #9268 / #9230 | size/S–M | Console 批处理编辑保留文件卡片、混合 chunk URL 时聊天历史可用、独立启动前发布绑定端口 | [#9321](https://github.com/agentscope-ai/QwenPaw/pull/9321) / [#9268](https://github.com/agentscope-ai/QwenPaw/pull/9268) / [#9230](https://github.com/agentscope-ai/QwenPaw/pull/9230) |
| #9333 | size/S（当日新增） | 按会话限定 ChatGPT 订阅的 `session-id` 亲和性，Refs #9328 | [PR #9333](https://github.com/agentscope-ai/QwenPaw/pull/9333) |

**健康度评估**：当日唯一“前进”的指标是新建了一条针对性强的 fix PR（#9333，对应当日新开 Issue #9328，反应迅速）。但 29 个待合并 PR 中大多是 11 月 9 日–12 月 11 日创建的大体量改动（包含三个互相依赖的本地模型 PR），它们对评审能力形成瓶颈，建议维护者拆分合并或明确取舍。

## 4. 社区热点

| 讨论 | 评论 | 诉求分析 |
|---|---|---|
| [#9259](https://github.com/agentscope-ai/QwenPaw/issues/9259) [CLOSED] v2.3.1-beta.3 桌面端发送后输入框残留文本（回归） | 5 | 当日最热。作者自己定位到“会话路由切换到新会话后从 localStorage 恢复文本”，属于典型的回归缺陷，已关闭，但可能仍需要从 #9315 的同症状跟踪回归。 |
| [#4439](https://github.com/agentscope-ai/QwenPaw/issues/4439) 是否以插件形式集成外部记忆系统（如 hindsight） | 4 | 一条自 2026-05-16 起开放至今的需求，持续有人参与。背后的诉求是**记忆系统可插拔**，与 #9154（可插拔会话存储）走的是同一条“插件化存储层”方向。 |
| [#8882](https://github.com/agentscope-ai/QwenPaw/issues/8882) 长期记忆的引用计数归档设计（失效条目作为状态变更而非删除） | 4 | 指出 README 承诺 “Never forgets” 与用户体感“老是忘事”加陈旧条目堆积之间的矛盾，指向长期记忆蒸馏策略存在结构性缺陷。 |
| [#9310](https://github.com/agentscope-ai/QwenPaw/issues/9310) MCP stdio driver 首次连接超时后永久禁用该客户端 | 3 | 多个 MCP 客户端时，会话启动会随机丢失某些工具。诉求是**连接自愈与自动重试**，属于对 agent 工具可用性的关键依赖。 |
| [#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295) compact 触发阈值对 CJK 严重低估 5–7 倍 | 3 | 生产部署实测 42 条消息累积 349 万 prompt tokens，导致连续 68 次请求失败。这是当日**技术影响面最大**的讨论，且直接点出 #7965 的媒体回收修复因触发判据问题而失效。 |

**观察**：当日热点集中在“长期记忆质量”与“上下文预算治理”两条主线上；用户群体明显包含**生产部署者**（#9295 提到部署实测数据、#9320 提到 Hub 部署），他们提供的信息质量高，具备影响代码的能力。

## 5. Bug 与稳定性（按严重程度排序）

### P0 — 服务不可用 / 会话崩溃

1. **[#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295) CJK 上下文记账低估导致无界增长**，OPEN，评论 3。实测为 262K 窗口的 13 倍、68 次请求连续失败，v2.3.0.post1 仍复现。**无直接 fix PR**，但 #8020（回退冷却）与 #8882（记忆归档）方向相关；这是当日最需要优先定位的缺陷。
2. **[#9335](https://github.com/agentscope-ai/QwenPaw/issues/9335) Windows 上创建会话间歇性 `PermissionError(13)`**，OPEN，评论 1。作者指向根因：每个工作区的聊天元数据使用单个 `chats.json`，并通过未经保护的 `os.replace` 更新；在并发或 Windows 文件锁下会偶发失败。**无 fix PR**。
3. **[#9329](https://github.com/agentscope-ai/QwenPaw/issues/9329) ChatGPT 订阅共享额度用尽时未触发模型回退**，OPEN，评论 2。回退已开启且备选 provider 可用，仍然失败。**相关但非直接**：#8020（回退候选冷却）属于回退链路改造，不修复此判据。

### P1 — 功能失效 / 显著回归

4. **[#9310](https://github.com/agentscope-ai/QwenPaw/issues/9310) MCP stdio 首次连接超时后永久禁用客户端**，OPEN，评论 3。导致工具集随机丢失。**无 fix PR**。
5. **[#9259](https://github.com/agentscope-ai/QwenPaw/issues/9259) 桌面端发送后输入框残留提交文本（beta.3 回归）**，CLOSED，评论 5。同日关闭。
6. **[#9315](https://github.com/agentscope-ai/QwenPaw/issues/9315) 发送命令后文本框内容未清空（偶发）**，CLOSED，评论 2。与 #9259 为同类症状。
7. **[#9328](https://github.com/agentscope-ai/QwenPaw/issues/9328) ChatGPT 订阅提供商 prompt cache 命中率为 0**，OPEN，评论 2，内容为未发送稳定的 session-id 头。**已有 fix PR [\#9333](https://github.com/agentscope-ai/QwenPaw/pull/9333)（当日提交）**，是今日唯一有对应修正在处理的缺陷。
8. **[#9316](https://github.com/agentscope-ai/QwenPaw/issues/9316) Hub 2.3.0 调用 `/api/agents/backends`，旧 runtime 报 `Agent 'backends' not found`**，OPEN，评论 2。**典型的版本错配兼容性问题**：Hub 2.3.0.post1 搭配 runtime 2.2.2.post1。
9. **[#9320](https://github.com/agentscope-ai/QwenPaw/issues/9320) `qwenpaw update` 硬编码 8088 端口探测误报，uv 创建的 venv 无 pip 导致安装失败**，OPEN，评论 2。安装/升级链路可用性问题。

### P2 — UI / 交互

10. **[#9331](https://github.com/agentscope-ai/QwenPaw/issues/9331) 设置界面选项显示闪烁，无法选择记忆写入模型**，OPEN，评论 1（v2.3.1）。
11. **[#9332](https://github.com/agentscope-ai/QwenPaw/issues/9332) MCP 标签页 UI 未完成/过时**，OPEN，评论 1。按钮风格不统一，disable/enable 选项缺乏引导。
12. **[#9330](https://github.com/agentscope-ai/QwenPaw/issues/9330) `quoteResponse` 容器缺少 `box-sizing: border-box` 导致宽内容溢出**，OPEN，评论 1。

**稳定性小结**：12 条缺陷相关 Issue 中，仅 1 条有 fix PR（#9328→#9333），2 条已关闭。上下文预算（#9295）与并发文件写入（#9335）是当前最大的稳定性风险。

## 6. 功能请求与路线图信号

| 需求 | 判断 | 依据 |
|---|---|---|
| **可插拔记忆/存储后端** | **高概率纳入后续版本** | [#4439](https://github.com/agentscope-ai/QwenPaw/issues/4439)（外部记忆系统集成，5 月开放至今）与 [#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154)（可插拔会话存储，已在评审）方向高度一致，插件扩展点是既定路线。 |
| **Responses API 服务端续传以节省带宽** | **中高概率** | [#9117](https://github.com/agentscope-ai/QwenPaw/issues/9117) 提出的 `previous_response_id` + `store` 请求与现有 provider 层改造（#9333 同区域）在同工作面上，实现路径清晰，属于低成本高收益。 |
| **本地模型与引擎自管理** | **已在推进，最可能的下一版本内容** | [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649)/[#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647)/[#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) 三件套 + [#8935](https://github.com/agentscope-ai/QwenPaw/pull/8935) 已 Review 多时，形成完整功能闭环。 |
| **Harness 会话内切换** | **中等概率，需拆分** | [#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) 为 XXXL 改动且依赖插件 Harness，评审成本高。 |
| **工作区产物隔离到 `.qwenpaw/`** | **中等概率，属体验性改进** | [#9070](https://github.com/agentscope-ai/QwenPaw/issues/9070) 抱怨 harness 会在项目目录生成大量文件；实现代价小，与“插件生命周期加固”（#8787）可并行。 |
| **长期记忆归档改为状态机而非删除** | **路线层面待表态** | [#8882](https://github.com/agentscope-ai/QwenPaw/issues/8882) 直接触及 “Never forgets” 的产品承诺，需要设计层答复。 |
| **官方移动端 App** | **已关闭，短期无信号** | [#7976](https://github.com/agentscope-ai/QwenPaw/issues/7976) 当日关闭，用户已自行做非官方安卓客户端。 |
| **Zalo Bot 官方渠道** | **已关闭** | [#5168](https://github.com/agentscope-ai/QwenPaw/issues/5168)（越南市场渠道请求）当日关闭，无渠道扩展信号。 |

## 7. 用户反馈摘要

**真实痛点**

- **上下文与记忆的“体感不一致”**：一边是“老是忘记重要的东西”，一边是老旧条目不断堆积（#8882 引 #7571）；另一边是 CJK 场景下上下文会无界增长，导致请求连续失败（#9295）。用户对“上下文内存管理”这条最核心链路的信任度明显下降。
- **工具可用性不稳定**：MCP 客户端会因首次超时被永久禁用（#9310），`run_tool_batch` 内层调用会绕过权限治理检查（#7926），工具输出截断可被字面量标记绕过（#7871）。这三条共同指向**批量执行和外部连接路径上的安全与稳定性缺口**。
- **升级与版本错配造成部署风险**：Hub 2.3.0 与 runtime 2.2.2 之间出现 API 不兼容（#9316）；`qwenpaw update` 在 uv venv 中因没有 pip 而失败，且端口探测会误报（#9320）。
- **Windows 平台的并发缺陷**：`chats.json` 单文件写入在 Windows 上会偶发拒绝访问（#9335），对于插件派生子会话的场景影响明显。
- **UI 质量被明确批评**：一条已关闭 Issue 直言“UI 和 UX 相当糟糕”——素材劣质、配色与圆角/组件风格不统一、小屏适配差、布局重叠；并且指出记忆向量/重排/语音识别等模型配置散落在各个 agent，而不是统一的模型配置页；长会话切换没有任何加载反馈。

**使用场景**

- 生产部署（Hub + Docker runtime）——见 #9295、#9316、#9320，均为带完整环境版本的实测报告。
- 通过插件派生子会话（#9335 提及）。
- 多 MCP 客户端配置的默认 agent（#9310）。
- AgentScope Platform 免费实例的远程接入（#9334，询问 SSH 暴露方式：Tailscale / cloudflared 等）。
- 大批量图像上传后多轮迭代修改（#9117），对回传带宽非常敏感。
- 越南用户群希望接入 Zalo 渠道（#5168）。

**满意之处**

- 多条反馈明确肯定产品本身：用户表示“非常喜欢使用 QwenPaw harness，整体工作方式很满意”，问题集中在产物污染项目目录这一具体体验（#9070）。
- 已关闭的桌面输入框残留问题（#9259、#9315）对反复提交/双发有直接影响的回归，响应速度可接受。

## 8. 待处理积压（需维护者关注）

**长期开放、当日仍有活动的 Issue**

- **[#4439](https://github.com/agentscope-ai/QwenPaw/issues/4439)**（创建 2026-05-16，7 个月）外部记忆系统插件化集成 —— 讨论持续，但缺乏官方结论，与 #9154 应做统一表态。
- **[#8882](https://github.com/agentscope-ai/QwenPaw/issues/8882)**（创建 2026-11-24）长期记忆引用计数归档方案 —— 是设计级议题，需要维护者给出取舍意见，否则 #7571 同类反馈会持续出现。
- **[#9070](https://github.com/agentscope-ai/QwenPaw/issues/9070)**（创建 2026-12-04）harness 产物收敛到 `.qwenpaw/` —— 实现成本低、用户明确且评价积极，建议优先接纳。

**长期未合并、体量大、已成瓶颈的 PR**

- **[#7871](https://github.com/agentscope-ai/QwenPaw/pull/7871)**（创建 2026-09-18，3 个月）工具输出截断绕过修复 —— 改动小、性质是安全/正确性缺陷，却长期悬置，建议尽快决策。
- **[#7926](https://github.com/agentscope-ai/QwenPaw/pull/7926)**（创建 2026-09-22，3 个月，Under Review）`run_tool_batch` 绕过权限检查 —— 同样是安全治理问题，拖延成本高。
- **[#8020](https://github.com/agentscope-ai/QwenPaw/pull/8020)**（创建 2026-09-29，近 3 个月）模型回退候选冷却 —— 直接关系到当日 #9329（回退未触发）所暴露的回退链路可靠性，建议提升优先级。
- **[#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649) / [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) / [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648)**（创建 2026-11-09，XL/XXL 三件套）本地模型 GPU/MLX/自动更新 —— 明确声明按顺序合并，建议先处理 #8649（基础件），否则三者会互相延迟。
- **[#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154)**（创建 2026-12-08，XXXL，Under Review）可插拔会话存储 —— 是 #4439 类需求的技术落点，评审应给出明确时间表。

**需要维护者做兼容性表态的现场问题**

- [#9316](https://github.com/agentscope-ai/QwenPaw/issues/9316) 与 [#9320](https://github.com/agentscope-ai/QwenPaw/issues/9320) 反映 Hub 与 runtime、安装器之间的版本矩阵处理不当。建议明确新旧版本兼容边界，并修正 `qwenpaw update` 的端口探测与 venv 依赖假设，否则升级体验会持续成为负面点。

---

**数据说明**：本文所有条目、版本号、Issue/PR 编号与描述均来自所提供的 CoPaw GitHub 24 小时数据快照；PR 评论数字段在源数据中为 `undefined`，故未做数值引用。**注**：源数据中多条链接显示仓库名为 `agentscope-ai/QwenPaw`，与任务给出的 `agentscope-ai/CoPaw` 不一致，本文链接按源数据原样保留，建议使用前核对仓库归属。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报 — 2026-12-17

## 1. 今日速览

今日 ZeroClaw 仓库维持高活跃度：24 小时内 22 条 Issue 更新（17 条新开/活跃、5 条已关闭）、50 条 PR 更新（29 条待合并、21 条已合并/关闭），无新版本发布。工作重心集中在**渠道消息合并（Signal/分片消息）**、**发布与 CI 流水线加固**、**MCP/Provider 工具链健壮性**三个方向。Issue 侧出现两个 S1「workflow blocked」级别缺陷（Gemini 顶层工具参数被丢弃、Cross-Platform Build 重试校验失败），但后者已关闭。与此同时，WebUI 操作体验（Mission Control 多智能体布局、agent-first 工作区）与 ZeroCode 交互改进被连续提出，显示产品层需求正在升温。整体健康度：**高吞吐、修复闭环快，但存在多个标 `risk:high` 的长期高风险 PR 积压未合并**。

---

## 2. 版本发布

今日无新版本发布。

---

## 3. 项目进展

今日关闭 5 条 Issue，其中 4 条为发布/CI 工具链缺陷修复，1 条为运行时稳定性修复：

- **#13453 [CLOSED] 重试旧版本会导致 Scoop 桶降级** — 发布器重试旧 release 时可能覆盖较新的 Scoop manifest（S2）。
  https://github.com/zeroclaw-labs/zeroclaw/issues/13453
- **#13333 [CLOSED] Cross-Platform Build 重试拒绝兄弟目标成功产物** — 重试单个目标时，插件检查拒绝了其他目标的保留归档（S1 workflow blocked）。
  https://github.com/zeroclaw-labs/zeroclaw/issues/13333
- **#11943 [CLOSED] Docker Publish 手动 dispatch 保护** — 拒绝推送非 `vX.Y.Z` release tag 的 ref。
  https://github.com/zeroclaw-labs/zeroclaw/issues/11943
- **#13248 [CLOSED] 日志写入线程落后时 trace 事件被静默丢弃** — `record_event` 经容量 1,024 的有界队列写入，队列满时事件丢失（S2）。
  https://github.com/zeroclaw-labs/zeroclaw/issues/13248

待合并 PR 侧有数个已推进到评审末期的 XL 级改动：

- **PR #11441 `feat(runtime): bind cron main jobs to the conversation they were created from` (RFC #6954, 2b/3)** — 其前置依赖 PR #11438（会话所有者）与 #11440（holding-crate 例外）已合并，本条为其最后一步。
  https://github.com/zeroclaw-labs/zeroclaw/pull/11441
- **PR #13090 `feat(gateway): keep client trim_context in the history trim breadcrumb`** — 代码已获 IftekharUddin 批准，配套文档例外 PR #13091 已开出。
  https://github.com/zeroclaw-labs/zeroclaw/pull/13090 · https://github.com/zeroclaw-labs/zeroclaw/pull/13091

**推进幅度评估**：今日进展以「CI/发布可靠性加固」和「长周期功能收尾」为主，未出现对核心 runtime 语义的重大变更合并；项目稳定性收益明显大于功能增量。

---

## 4. 社区热点

| 排名 | 条目 | 评论 | 诉求分析 |
|---|---|---|---|
| 1 | [#10780 OPEN] 恢复按 token 预算的主动上下文压缩 | 6 | **最热议题**。v0.8.5 移除了 `context_compression`，`keep_recent` / `collapse_tool_results` 实际失效；剩余的唯一主动裁剪是消息数驱动。已被标 `priority:p1` + `status:accepted` + `status:in-progress`，属架构级回归。<br>https://github.com/zeroclaw-labs/zeroclaw/issues/10780 |
| 2 | [#11553 OPEN] 可靠合并被拆分的入站消息 | 4 | Signal 将转发文件与评论作为两条消息送达，全局 debounce 默认关闭且以到达时间计量。需求是**按渠道（per-alias）debounce + 保留附件的批次合并**，并已有对应 PR。<br>https://github.com/zeroclaw-labs/zeroclaw/issues/11553 |
| 3 | [#11830 OPEN] 移除 Release 工作流的整文件 digest 断言 | 3 | 摘要 SHA-256 断言过于脆弱，希望保留语义断言并改为具名断言。<br>https://github.com/zeroclaw-labs/zeroclaw/issues/11830 |

PR 侧（数据源未提供 PR 评论数，以下按标签规模与更新时效选取关注点）：

- **PR #10407 OPEN `feat(sessions): add persistent session prompt attachments`** — 为持久 Chat 会话增加最多 4 条有界提示词，重启保留、会话重置/删除/TTL 清理时移除。标签覆盖全栈且为 `size:XL` / `risk:high`，自 2026-08-27 起长期开启。
  https://github.com/zeroclaw-labs/zeroclaw/pull/10407
- **PR #12059 OPEN `feat(providers)!: honor runtime-profile thinking for OpenAI`** — 带破坏性变更标记（`!`），使共享同一 OpenAI alias 的两个 profile 可选择不同 thinking 级别。
  https://github.com/zeroclaw-labs/zeroclaw/pull/12059

**背后诉求**：热点集中在「**上下文与模型行为的可控性**」（token 预算压缩、thinking 级别、会话提示词）和「**多渠道消息语义一致性**」两类问题，说明用户已进入深度使用阶段，关注点从「能用」转向「行为可预测、可配置」。

---

## 5. Bug 与稳定性

按严重程度排列：

**S1 — workflow blocked**

- **#13458 [OPEN] Gemini 顶层工具参数被静默丢弃**
  使用 Gemini provider 的 prompt-based tool calling 时，模型有时返回参数直接位于顶层的 `<tool_call>` 对象，而非被解析。**未见关联 fix PR。**
  https://github.com/zeroclaw-labs/zeroclaw/issues/13458
- **#13333 [CLOSED] Cross-Platform Build 重试拒绝兄弟目标产物** — 已关闭（见进展章节）。
  https://github.com/zeroclaw-labs/zeroclaw/issues/13333

**S2 — degraded behavior**

- **#13426 [OPEN] Streamable HTTP MCP 传输将 notification 当作 response**
  `parse_jsonrpc_response_text`（`crates/zeroclaw-tools/src/mcp_transport.rs:1821`）反序列化首个 JSON-RPC 消息，notification 会被误判为响应。**未见关联 fix PR。**
  https://github.com/zeroclaw-labs/zeroclaw/issues/13426
- **#12767 [OPEN] 渠道启动时 MCP 瞬时失败导致工具永久缺失，且 /health 仍为绿**
  首次出现于 v0.8.7，在 HTTP 429/503 或 connection refused 后，agent 直到重启都没有 MCP 工具，而健康检查不报错——**可观测性与恢复能力双重缺陷**。**未见关联 fix PR。**
  https://github.com/zeroclaw-labs/zeroclaw/issues/12767
- **#13389 [OPEN] UTF-16LE 编码的日志文件使 Markdown memory 列表失败**
  daily log（`memory/YYYY-MM-DD.md`）以带 BOM 的 UTF-16LE 保存时，即便仅启用 Core 也会导致 memory 列表失败。**未见关联 fix PR。**
  https://github.com/zeroclaw-labs/zeroclaw/issues/13389
- **#10780 [OPEN] 主动 token 预算上下文压缩缺失** — 已 `status:in-progress`，有维护者已接受。
  https://github.com/zeroclaw-labs/zeroclaw/issues/10780
- **#13453, #13248 [CLOSED]** — 已修复（见进展章节）。

**已存在的相关安全/健壮性 fix PR（尚未合并）**

- **PR #12386 `fix(tools): bound Notion API response body and tool output sizes`** — 以 `NOTION_MAX_RESPONSE_BYTES`（2 MiB）+ `read_bounded` 限制响应体，覆盖 `query_database` / `read_page` / `create_*` 等全部方法。标签 `needs-author-action`。
  https://github.com/zeroclaw-labs/zeroclaw/pull/12386
- **PR #12387 `fix(security): insert '--' before invocation in firejail sandbox wrapper`** — `wrap_invocation` 在程序名以 `-` 开头时 fail closed 返回 `InvalidInput`。标签 `needs-author-action`。
  https://github.com/zeroclaw-labs/zeroclaw/pull/12387
- **PR #12388 `fix(discord): validate custom emoji and percent-encode unsafe chars in reaction URLs`** — 校验 `<a:name:id>` 语法并限定名称字符集。
  https://github.com/zeroclaw-labs/zeroclaw/pull/12388

**风险提示**：上述三个 fix PR 自 2026-11-11 起均处于 `needs-author-action` 状态，已滞留超过一个月，建议维护者推动。

---

## 6. 功能请求与路线图信号

**高确定性（已有实现或在制品）**

- **#11553 拆分消息合并 → 对应 PR #13470 `fix(channels): preserve split media in per-alias debounce batches`**（今日新开）。为接收 Side 的 alias 提供更长的入站窗口且不拖慢无关渠道，新 map 结构保留。**纳入下一版本概率高。**
  https://github.com/zeroclaw-labs/zeroclaw/issues/11553 · https://github.com/zeroclaw-labs/zeroclaw/pull/13470
- **#11743 在 Telegram / Slack 流式草稿中显示推理内容** — 状态 `status:in-progress`；Matrix 的 `single_message` 草稿已具备该能力，本次为跨渠道对齐。
  https://github.com/zeroclaw-labs/zeroclaw/issues/11743
- **私有 webapp 聊天渠道系列 PR**：MVP（#13313）、PWA 化（#13330）、历史保留窗口（#13316）、Markdown 渲染（#13315），构成一条完整的产品线，均为 XL 规模、待合并。
  https://github.com/zeroclaw-labs/zeroclaw/pull/13313 · https://github.com/zeroclaw-labs/zeroclaw/pull/13330 · https://github.com/zeroclaw-labs/zeroclaw/pull/13316 · https://github.com/zeroclaw-labs/zeroclaw/pull/13315
- **live 设置与模型切换不重启守护进程** — #13258 提出在 v0.9.2 目标版本中，切换单个 agent 的模型并应用受支持的 V4 设置，不重启 daemon、不打断其他 agent（当前流式输出中切模型会返回 `SESSION_BUSY`）。
  https://github.com/zeroclaw-labs/zeroclaw/issues/13258

**WebUI 操作体验系列（Part of #13413，可独立启动）**

- **#13414 最多四 agent 的自适应 Mission Control 布局** — 解决多 agent 对比需频繁切 tab 或受限于两栏分割的问题。
  https://github.com/zeroclaw-labs/zeroclaw/issues/13414
- **#13415 由自然语言描述生成可编辑的 agent 人格**
  https://github.com/zeroclaw-labs/zeroclaw/issues/13415
- **#13418 简化的 agent-first WebUI 工作区** — 直接切换 agent、恢复工作、查看指令。
  https://github.com/zeroclaw-labs/zeroclaw/issues/13418

**ZeroCode 交互（今日新增，无评论）**

- **#13468 展开 Config 字段完整说明** — 键盘可访问的浮层/面板，用于查看被截断的字段解释。
  https://github.com/zeroclaw-labs/zeroclaw/issues/13468
- **#13467 在外部编辑器中打开 prompt composer**
  https://github.com/zeroclaw-labs/zeroclaw/issues/13467

**安全/架构级（风险高，周期长）**

- **#12707 [Tracker] 守护进程持有的 OIDC refresh grant（ADR-017）** — 协调 device-bound Zerocode 会话的实现，设计来源于已合并的 #12496 修订。
  https://github.com/zeroclaw-labs/zeroclaw/issues/12707
- **PR #12882 `feat(tools): provenance rule for web_fetch targets`** — 当 `[web_fetch].allowed_domains = ["*"]` 时，模型可构造任意公网地址，路径或查询串可能将对话数据带往其自选主机；该 PR 引入来源（provenance）规则，配套文档例外 PR #13469 今日新开。
  https://github.com/zeroclaw-labs/zeroclaw/pull/12882 · https://github.com/zeroclaw-labs/zeroclaw/pull/13469

---

## 7. 用户反馈摘要

**真实痛点**

1. **上下文管理退化带来的不可控感**：#10780 指出 proactive token-budget compaction 被移除后，仅剩消息数裁剪，`keep_recent` / `collapse_tool_results` 变成「惰性」配置项——配置存在但不生效，是用户最不愿见到的行为。
2. **静默失败最不可接受**：多个 Issue 共同指向「没有报错但功能不工作」——MCP 瞬时失败后工具消失且 `/health` 仍绿（#12767）、trace 事件静默丢弃（#13248）、Gemini 工具参数被静默丢弃（#13458）。用户期望 fail loud 而非 fail silent。
3. **跨渠道语义不一致**：Signal 拆分的转发+评论（#11553）、Telegram/Slack 缺少 Matrix 已有的推理流式展示（#11743），说明用户在多渠道之间横向比较，渠道能力差距被直接感知。
4. **操作摩擦**：切换 agent 模型触发 `SESSION_BUSY` 需重载 daemon（#13258）；多 agent 对比要切 tab（#13414）；prompt composer 过小、Config 说明被截断（#13467、#13468）。
5. **配置门槛**：#13415 指出用户能描述想要的助手，但未必熟悉 ZeroClaw 的工作区结构——这是新手转化的明确阻力点。

**使用场景信号**

- 多 agent 并行对比与诊断（Research agent 等具名 agent 被提及）。
- 自托管、脱离第三方 IM 的私有对话渠道（PR #13313 的动机陈述）。
- 从 Signal 等渠道接收带附件的转发内容并作为单一任务处理。

**满意度方面**：现有材料未包含正面评价或点赞数据（展示的所有条目 👍 均为 0），因此无法从本数据源提炼满意度信号；这本身也提示社区表达以「问题上报」为主，缺少正向反馈渠道。

---

## 8. 待处理积压

按滞留时长排序，建议维护者优先处理的条目：

| 条目 | 类型 | 创建时间 | 状态 | 关注点 |
|---|---|---|---|---|
| [PR #10407](https://github.com/zeroclaw-labs/zeroclaw/pull/10407) | feat(sessions) 持久化会话提示词附件 | 2026-08-27（约 112 天） | OPEN, `size:XL`, `risk:high` | 全栈 XL 改动，与 agent / channel / provider / runtime / skills / MCP 多域交叉，评审成本高，需明确拆分为可合并子 PR 或给出取舍结论 |
| [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) | p1 上下文压缩回归 | 2026-09-11（约 97 天） | OPEN, `status:in-progress` | 唯一 `priority:p1` 活跃项，已被接受但搁置近三个月，是社区最高讨论量议题（6 评论） |
| [PR #11441](https://github.com/zeroclaw-labs/zeroclaw/pull/11441) | cron 绑定会话（RFC #6954 第 2b/3 步） | 2026-10-02（约 76 天） | OPEN, `size:XL`, `needs-author-action` | 依赖已全部就位，只差合并，是「差一步落地」的典型 |
| [PR #12059](https://github.com/zeroclaw-labs/zeroclaw/pull/12059) | OpenAI runtime-profile thinking（破坏性） | 2026-10-27（约 51 天） | OPEN, `size:XL` | 携带 `!` 破坏性标记，需明确版本落地窗口与迁移说明，否则长期悬置会阻塞相关 profile 配置设计 |
| [PR #12386](https://github.com/zeroclaw-labs/zeroclaw/pull/12386) | Notion 响应体大小上限 | 2026-11-11（约 36 天） | OPEN, `needs-author-action` | 安全/资源上限类修复，与 #12387、#12388 同批滞留，建议打包评审 |
| [PR #12387](https://github.com/zeroclaw-labs/zeroclaw/pull/12387) | firejail 沙箱参数注入防护 | 2026-11-11 | OPEN, `needs-author-action`, `risk:medium` | 安全修复，改动量 XS，理应快速合并 |
| [PR #12388](https://github.com/zeroclaw-labs/zeroclaw/pull/12388) | Discord 自定义 emoji 校验与 URL 百分号编码 | 2026-11-11 | OPEN, `risk:medium` | 同上，小体量安全修复 |
| [PR #12882](https://github.com/zeroclaw-labs/zeroclaw/pull/12882) | web_fetch 来源规则 | 2026-12-01 | OPEN, `risk:high`, `size:XL`, `needs-author-action` | 涉及数据外泄风险的高价值安全功能；今日已有配套文档例外 PR #13469，需尽快给出设计裁决 |
| [#12767](https://github.com/zeroclaw-labs/zeroclaw/issues/12767) | MCP 启动失败后永久降级且健康检查不报错 | 2026-11-27 | OPEN，无 fix PR | S2 且首次出现于 v0.8.7，跨版本存在；「/health 仍绿」使其容易被忽视 |
| [#11839](https://github.com/zeroclaw-labs/zeroclaw/issues/11839) | macOS Universal 桌面构建逼近 180 分钟超时并卡发布门 | 2026-10-18（约 60 天） | OPEN | 直接 gating 发布，慢 runner 可阻塞整个 release，属系统性风险 |
| [#11830](https://github.com/zeroclaw-labs/zeroclaw/issues/11830) | 移除 Release 工作流整文件 SHA-256 断言 | 2026-10-17（约 61 天） | OPEN | 与 #11839 同属发布流水线脆弱性，建议合并为一个「发布可靠性」专题 |

**给维护者的三条建议**

1. **优先清空 `risk:high` + `needs-author-action` 队列**：#10407、#11441、#12882 三个 XL PR 均满足「前置就绪但缺裁决」，建议本周内各给出明确结论（合并 / 拆分 / 关闭），避免评审带宽被长期占用。
2. **把 #10780 作为 p1 的排期锚点**：它是唯一 p1、且被重新提及最多（今日再获 6 条评论），其解决与否直接影响上下文相关配置项的可信度。
3. **补齐静默失败的可观测性**：#12767、#13248（已关）、#13458、#13426 共同指向一条主线——MCP / provider 层面的失败缺乏用户可见信号。推动「fail loud + 健康检查反映真实依赖状态」作为统一原则，比逐条修复更具杠杆。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*