# OpenClaw 生态日报 2026-12-21

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-21 19:50 UTC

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

# OpenClaw 项目动态日报 · 2026-12-21

## 1. 今日速览

项目处于高强度运转状态：过去 24 小时共 500 条 Issue 更新（新开/活跃 419 条、关闭 81 条，开源状态约 16%）与 500 条 PR 更新（待合并 274 条、已合并/关闭 226 条），并发布 2 个版本。

社区提交量远超关闭率，说明待处理队列仍在快速膨胀，维护者消化速度是当前项目健康度的主要瓶颈。

从热榜内容看，问题集中在**消息丢失、会话状态与 provider 认证降级**三大类，且多个 P1 级问题（#211588、#159858、#203979、#197422、#183802）均处于 `needs-maintainer-review` 状态且标注 `no-new-fix-pr`，即尚无对应修复 PR。

值得关注的是新出现的安全相关 Issue #228546（Telegram 发起回合在单 owner 密码 Gateway 上的权限映射），以及一批 OpenClaw ID v2 相关的 PR（#229765、#229752、#229753、#229776），显示身份体系迁移正在落地。

---

## 2. 版本发布

### 2.1 v2026.12.18-beta.3（beta）

发布说明亮点：

- **配额耗尽后的兼容降级**：当模型配额用尽时，兼容的 fallback 模型可以从已记录的工具结果（recorded tool results）继续执行，无需重复已完成的工作，也不会丢失已委派任务的状态（#227712、#227348，致谢 @VACInc 与 @daniel-lxs）。
- **Gateway 重启后的一次性任务恢复**：发布说明提及重启后过期的一次性任务处理（one-shot ...），但摘要在此处被截断，具体行为无法从所提供材料确认。
- 该 beta 版本发布说明其余部分在数据源中被截断，**未提供破坏性变更或迁移注意事项**。

### 2.2 v2026.12.17（正式版）

- 规模：**241 commits · 199 pull requests · 88 contributors**。
- 该版本发布说明标注 Release notes 与 changelog 内容一致、以两种格式呈现，并指向文档站 `https://docs.openclaw.ai/releases/20...`（链接在数据源中被截断）。
- 本版**未在提供的材料中列出具体变更项、破坏性变更或迁移指引**。

> 提示：两个版本在数据源中的说明均存在截断，建议维护者在日报发布时补全 highlights 与 breaking change 段落，否则用户在升级决策中缺乏依据。

---

## 3. 项目进展

今日已合并/关闭的 226 条 PR 中，热榜可见的代表性条目：

| PR | 状态 | 推进内容 |
|---|---|---|
| [#229761](https://github.com/openclaw/openclaw/pull/229761) | CLOSED | 大 session 列表翻页后释放已呈现 session 的行对象图（原实现会在翻页完成后仍保留 materialized row graphs），降低 Gateway 内存驻留。标注 `ready for maintainer look`、`🐚 platinum hermit`。 |
| [#229763](https://github.com/openclaw/openclaw/pull/229763) | CLOSED | 父 session 行因标签/活动变化刷新时，不再重建含数千子代理的 child list，改为增量刷新，针对"数千 subagent"场景的投影开销。 |
| [#229762](https://github.com/openclaw/openclaw/pull/229762) | CLOSED | 优化全量扫描：避免对同一 map 的 key 做重复查找（walk keys + 逐 key lookup）。 |
| [#229779](https://github.com/openclaw/openclaw/pull/229779) | OPEN | 修复 main 分支依赖检查（`createLevelCompletion` 导出但无外部消费方）。 |
| [#229777](https://github.com/openclaw/openclaw/pull/229777) | OPEN | 修复 TUI 斜杠命令补全 helper 被 Knip 判为未使用导出的 `check-dependencies` 失败（Closes #229775）。 |

**整体判断**：今日已关闭的 PR 主线是 **Gateway/session 内存占用与投影重建开销治理**（#229761、#229763、#229762 三条同姓 vincentkoc/obviyus/steipete 提交），与 P1 Issue #159858（worker 常驻堆内存 ~650 MB）的诉求方向一致，但 #159858 本身尚无修复 PR。

同时 CI 健康度出现小波动：main 分支 `check-dependencies` 连续被 Knip 报未使用导出，已由两个 XS 级 PR 分别覆盖 TUI 两处，属低风险但需合并以免 CI 长期红灯。

---

## 4. 社区热点

按评论数排序的高讨论条目：

**1. [#50093](https://github.com/openclaw/openclaw/issues/50093) — WhatsApp 重连后回填漏收消息（24 评论，👍1，仍在 OPEN）**
标记 `impact:message-loss`、`needs-product-decision`、`needs-live-repro`。用户报告 WhatsApp Web 连接因 503 断开再重连后，停机窗口内发往被监控群组的消息既未投递也未记录。这是全站评论最多的 Issue，且自 2026-03-19 创建至今近 9 个月未有结论。

**2. [#114414](https://github.com/openclaw/openclaw/issues/114414) — Dated TODO sweep（23 评论）**
机器人 `openclaw-barnacle[bot]` 生成的过期 TODO 清扫，指出 `.github/workflows/openclaw-live-and-e2e-checks-reusable.yml:4859` 中"修复或移除陈旧的 staged Codex 认证、选定规范 CI 认证路径"。属工程债跟踪条目。

**3. [#183048](https://github.com/openclaw/openclaw/issues/183048) — 出站队列 `unknown_after_send` 无 CLI 可查/可结（21 评论，`impact:message-loss`）**
Slack 投递落入 `unknown_after_send` 后仅由 delivery-recovery 做 3 轮、约每 2 分钟一次的 reconcile，随后静默停止；运维侧没有 CLI 可检视或结清这些条目。诉求核心是**可观测性与人工兜底入口缺失**。

**4. [#127195](https://github.com/openclaw/openclaw/issues/127195) — 16 处调用点抛出字节级相同的错误串（18 评论，已 CLOSED）**
11 个文件中 16 个生产调用点返回完全一致的 `Session "<key>" changed while starting work. Retry.`，无 reason code / call-site tag，生产输出无法定位原因。**已关闭**，是今日高讨论 Issue 中少数被关闭的一条。

**5. [#211588](https://github.com/openclaw/openclaw/issues/211588) — agent 运行期间加载插件在 Gateway 主线程重拷贝全部依赖（15 评论，P1，`impact:crash-loop`）**
macOS / Node 26.14 / 2026.12.1 上，agent 运行期间的 plugin registry load 会把每个插件包及其完整依赖闭包复制+hash 到新一代目录，**同步占用 Gateway 主线程，造成 2.5–11.7 s 停顿**。需维护者审核，无 fix PR。

**6. [#164965](https://github.com/openclaw/openclaw/issues/164965) — voice-call 需支持通话语言设置（13 评论）**
classic（非 realtime）呼叫固定使用 en-US 语音识别与英文 `<Say>`。

**7. [#159858](https://github.com/openclaw/openclaw/issues/159858) — 允许空闲 worker isolate 释放内存（13 评论，P1）**
小型自托管 Gateway 上，11–12 个长寿命 worker isolate 常驻约 **650 MB V8 堆**，除重启外无释放手段，用户希望提供 opt-in 机制让空闲 worker 退出。

**8. [#228546](https://github.com/openclaw/openclaw/issues/228546) — Telegram 发起的 `deep_research` 在单 owner 密码 Gateway 上被拒绝（7 评论，`impact:security`）**
2026.12.16、`gateway.auth.mode: "password"`、owner 通过 `commands.ownerAllowFrom` 配置且未设 `gateway.roles` 时，channel-owner admission 始终映射到共享 gateway-owner profile，被 session-work authority 拒绝。由 2026-12-20 新建、次日即到 7 评论，是**新近涌现的安全边界问题**。

**9. [#229150](https://github.com/openclaw/openclaw/issues/229150) — Antigravity 可在不检查已配置备份模型的情况下结束回合（7 评论，当日新建）**
Antigravity 在回合开始前拒绝时，用户收到空回复，且未走 backup model 路径。与今日 beta 版"配额耗尽走 fallback"的改进方向构成同一主题的两面。

**诉求归纳**：高评论条目高度集中于**消息可靠性（丢失/回填/未知投递状态）**，其次是**可观测性**（无 reason code、无进度输出、无 CLI 检视）和**小主机资源约束**。这三类问题对应用户实际部署形态——自托管、低成本硬件、多通道消息中转。

---

## 5. Bug 与稳定性

### P1（严重）

| Issue | 症状 | Fix PR |
|---|---|---|
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | 插件加载在 Gateway 主线程同步拷贝/hash 全量依赖，2.5–11.7 s 停顿（`impact:crash-loop`） | ❌ 无（`no-new-fix-pr`，需维护者审核） |
| [#159858](https://github.com/openclaw/openclaw/issues/159858) | 空闲 worker isolate 常驻 ~650 MB 堆，仅重启可释放 | ❌ 无（需 product-decision） |
| [#203979](https://github.com/openclaw/openclaw/issues/203979) | 2026.11.6 Telegram DM 通道最长被阻塞 24 h：取消的 pending input 使每次重投都因 `Pending input idempotency key conflicts` 失败 | ❌ 无（需 product-decision） |
| [#183802](https://github.com/openclaw/openclaw/issues/183802) | Agent SQLite 事务完成阶段停滞 **35–61 s**，回调与准入等待都很短；高负载下阻塞 session transcript 写入 | ❌ 无（`needs-maintainer-review`） |
| [#197422](https://github.com/openclaw/openclaw/issues/197422) | Control UI Gateway WebSocket 断开后 Talk 仍继续委派，Gateway 工具随后报 `operator run authority requires its admitted Gateway` | ⚠️ 标注 `source-repro`，未见关联 fix PR（该条与 #228546 同属 authority 校验主题） |

### P2

| Issue | 症状 | Fix PR |
|---|---|---|
| [#113159](https://github.com/openclaw/openclaw/issues/113159) | 用量限制冷却忽略真实重置时间，仅 OpenAI/Codex 走真实 reset，Anthropic 及其他 provider 走兜底 | ✅ 已有 [#215186](https://github.com/openclaw/openclaw/pull/215186) 关联修复（CLOSED 状态待确认，PR 仍 OPEN） |
| [#158144](https://github.com/openclaw/openclaw/issues/158144) | `claude-cli` 后端的长寿命 session 固定绑定到首个选中的 Anthropic profile，达周限额后每回合都退化为 model fallback，而非切换 `auth.order` 下一个 profile | ❌ 无；与 #113159 同源 |
| [#229150](https://github.com/openclaw/openclaw/issues/229150) | Antigravity 拒绝回合时直接结束且不检查备份模型，返回空回复 | ❌ 无（当日新报） |
| [#202954](https://github.com/openclaw/openclaw/issues/202954) | 自动更新每 ~2 h 复现 `managed-service-stop-failed`（"Gateway process changed during maintenance drain"），观察到一个双 PID gateway cgroup，失败被持续重试 | ❌ 无 |
| [#192088](https://github.com/openclaw/openclaw/issues/192088) | `config.patch` 触发 restart-required 变更时未告知 Gateway 将自我重启（`env.vars.OTEL_*`、`OPENCLAW_*` 等） | ❌ 无 |
| [#203326](https://github.com/openclaw/openclaw/issues/203326) | Browser Talk `agent-consult` 报 `No route-compatible authentication source is configured for openai`，当 OpenAI 仅通过 Codex 订阅 OAuth 可用时 | ❌ 无 |
| [#228546](https://github.com/openclaw/openclaw/issues/228546) | 单 owner 密码 Gateway 上 Telegram 发起的 `deep_research` 被 session-work authority 拒绝（权限映射错误） | ❌ 无（`needs-info`） |
| [#217111](https://github.com/openclaw/openclaw/issues/217111) | `acpx` skill 的 `<location>` 在 plugin-skills symlink 与 npm 路径间翻转，导致 prompt cache 失效 | ⚠️ 有 linked PR 在跑 |
| [#213710](https://github.com/openclaw/openclaw/issues/213710) | 子代理完成回合未告知父代理其回复会到达用户，模型遂以第三人称备忘录口吻输出 | ⚠️ 有 linked PR 在跑 |
| [#198634](https://github.com/openclaw/openclaw/issues/198634) | 发给 provider 的请求数组非 append-only：大量回合的**首个**请求即与上次请求产生差异（测得 25–38% 的已存用户消息） | ❌ 无（`needs-live-repro`） |
| [#203476](https://github.com/openclaw/openclaw/issues/203476) | 浏览器扩展每个 job 都新建一个已保存的"OpenClaw"标签组（Brave / Chrome saved tab groups） | ❌ 无（`needs-live-repro`） |
| [#203471](https://github.com/openclaw/openclaw/issues/203471) | `doctor --lint` 快照数据库期间无任何进度输出，长任务观感似挂死（RPi5，约 2 GB 状态库） | ❌ 无 |
| [#201251](https://github.com/openclaw/openclaw/issues/201251) | `openclaw update` 2026.11.3→2026.11.5 耗时 **5409 s**：基线采集遍历受保护根目录全部文件，DB 集合被复制 5 次 | ⚠️ 标注 `source-repro`，无 fix PR |
| [#204701](https://github.com/openclaw/openclaw/issues/204701) | `backup git create` 硬编码 `GIT_TIMEOUT_MS = 120s` 导致定时备份反复失败，需可配置超时与表级排除 | ❌ 无 |

### 已关闭（回归风险待跟踪）

- [#210696](https://github.com/openclaw/openclaw/issues/210696) — npm-global 安装转为 prepared-release 布局后，内置更新器无法识别 release 的 package-manager owner，跳过更新并报 `unmanaged-package-install`。标记 `fix-shape-clear` / `queueable-fix`，已关闭。
- [#198514](https://github.com/openclaw/openclaw/issues/198514) — `openclaw update cleanup` 不回收在 `openclaw update` 之外升级（`npm i -g` 等）时 Doctor 生成的 `<database>.pre-startup-migration-<id>.bak` 备份组。已关闭。
- [#127195](https://github.com/openclaw/openclaw/issues/127195) — 错误串无 reason code（见社区热点）。已关闭。

### 当日新报 PR 级修复

- [#229769](https://github.com/openclaw/openclaw/pull/229769) — 当另一 session 命中 MCP 工具服务器限流（HTTP 429 + retry delay）时，暂停本 session 的工具发现刷新，避免双 session 争抢同一限流额度。
- [#229768](https://github.com/openclaw/openclaw/pull/229768) — `tools.media.audio.preferredModel` 精确匹配优先账号（原实现因 `google/gemini-3-flash-preview` 与 `gemini-3-flash-preview` 写法差异选错账号），Closes #229764。标注 `ready for maintainer look`。
- [#228299](https://github.com/openclaw/openclaw/pull/228299) — headless Linux（无桌面 keyring）下 `agy 1.6.1` 的 token 存于 `~/.gemini/antigravity-cli/antigravity-oauth-token-unified`，修复 OpenClaw 隔离目录下 Antigravity 登录失败。
- [#229755](https://github.com/openclaw/openclaw/pull/229755) — `/devices` 选中名为 "Cedar" 的 SSH 机器时会误删草稿中的 "never"（两台机器一台就叫 "Never"），修复即以覆盖。标注 `proof: screenshot`。

---

## 6. 功能请求与路线图信号

**1. voice-call 能力扩展（成组出现，来自同一作者 @saftall）**
- [#164965](https://github.com/openclaw/openclaw/issues/164965)：通话语言设置，让 classic 呼叫可识别/朗读非英语语音（当前固定 en-US 识别与英文 `<Say>`）。
- [#164954](https://github.com/openclaw/openclaw/issues/164954)：为电话呼叫提供**受控工具白名单**（如 `message` + 指定 MCP 工具），替代当前"只读 vs 全量工具策略"的二选一；并支持 `toolsBySender` 的来电者身份。
- [#174301](https://github.com/openclaw/openclaw/issues/174301)：`transfer_call` —— 将实时通话转交给人工（agent tool、Gateway RPC、CLI 与 realtime 内置，类比 `openclaw_end_call`），需 operator 白名单目标。
这三条均为 OPEN、`needs-product-decision` 且部分带 `needs-security-review`，**尚无对应 PR**。若被采纳将成长为 voice-call 插件的一大版本特性集。

**2. 钩子契约扩展**
- [#166158](https://github.com/openclaw/openclaw/issues/166158)：向 `before_tool_call` 钩子暴露 host 解析后的 `message` 目标（`derivedTargets`，类比现有 `derivedPaths`），让策略插件能区分"回复当前聊天"与"发送到其他目标"。OPEN，`needs-product-decision`。

**3. 本地模型生命周期管理（已有对应 PR）**
- [#216199](https://github.com/openclaw/openclaw/pull/216199) / [#216459](https://github.com/openclaw/openclaw/pull/216459)：让 llama.cpp 本地模型可自定义空闲卸载时长（当前新配置硬编码 `localService.idleStopMs` 10 分钟，且无法区分插电/电池），并在打开聊天时按需加载该聊天的本地模型。两条均为 XL 级、OPEN，标注 `merge-risk: compatibility` 与 `merge-risk: security-boundary`，**合并门槛较高**，短期落地概率受限。

**4. 其他需求**
- [#204020](https://github.com/openclaw/openclaw/issues/204020)：macOS 深链路由 `openclaw://session?sessionKey=...` 打开并聚焦指定 session，对齐 Control UI 的 `/chat/<agentId>/<sessionRef>` 稳定 URL 契约。`needs-maintainer-review`。
- [#203471](https://github.com/openclaw/openclaw/issues/203471)：`doctor --lint` 进度提示（详见 Bug 章节）。

**5. 身份体系 v1→v2 迁移（今日密度最高的 PR 簇，均为 @jalehman 提交、当日新建）**
- [#229776](https://github.com/openclaw/openclaw/pull/229776)：修复切到 OpenClaw ID v2 后，经 v2 隧道连接的 Control UI 无法开启推送通知（`push.web.subscribe` 返回 `UNAVAILABLE: OpenClaw ID browser binding is un...`）。
- [#229765](https://github.com/openclaw/openclaw/pull/229765)：允许 claw 的 owner 在新设备确认验证码之前先批准该设备（两设备显示相同 code，如 `HWBW-YY82` 的流程问题）。关联 #229756。
- [#229752](https://github.com/openclaw/openclaw/pull/229752)：Discovery 服务尚未启用 v2（所有 `/v2/*` 失败）时给出明确提示并指明是哪个配置步骤失败。
- [#229753](https://github.com/openclaw/openclaw/pull/229753)：把 recovery kit 做成人类可读、可保存到 1Password（当前下载的 `.txt` 是 raw JSON：`{"accountId":…,"checksum":…}`）。

**路线图判断**：v2 身份迁移是当前最明确的在途主线（4 条同日 PR、覆盖推送通知、设备批准、失败诊断、恢复凭证四类体验缺口）；消息可靠性（#50093、#183048、#203979、#229150）虽讨论度高但明确标注 `needs-product-decision`，短期内难以进入下一版本；Gateway 内存/投影治理已在今日合入的 PR 中得到部分推进。

---

## 7. 用户反馈摘要

**不满意点**

- **静默丢消息最伤信任**：WhatsApp 重连窗口的消息既不投递也不记录（#50093）；出站队列 `unknown_after_send` 只做 3 轮 reconcile 后静默停止且无 CLI 可介入（#183048）；Antigravity 拒绝回合时用户收到空回复（#229150）；Telegram DM 通道可被单个卡住的 pending input 阻塞最长 24 h（#203979）。四类现象共同指向"失败发生时用户无从得知、也无从修复"。
- **失败信息不可定位**：`Session "<key>" changed while starting work. Retry.` 在 16 个调用点字节级相同（#127195，已关闭）；`config.patch` 自我重启不作提示（#192088）。
- **长任务缺乏反馈**：`doctor --lint` 在 2 GB 状态库上无进度输出、观感似挂死（#203471）；`openclaw update` 实测 5409 s、DB 复制 5 次（#201251）；小主机 ~650 MB 常驻堆只能靠重启释放（#159858）。
- **认证/配额降级路径不一致**：仅 OpenAI/Codex 使用 provider 真实重置时间（#113159）；`claude-cli` 长会话被钉死在首个限额 profile（#158144）；OpenAI 仅经 Codex 订阅 OAuth 时 Talk consult 直接报无可用认证源（#203326）；Antigravity 不检查备份模型（#229150）。今日 beta 版"配额耗尽走兼容 fallback"的改进方向与这批反馈完全吻合。
- **权限模型在多入口下不一致**：单 owner 密码 Gateway 上 Telegram 发起的 `deep_research` 被拒（#228546）；Control UI 断连后 Talk 仍继续委派、Gateway 工具报错（#197422）。
- **产品体验粗糙处**：浏览器扩展为每个 job 新建保存的标签组（#203476）；子代理完成回合让模型以第三人称备忘录口吻输出（#213710）；`acpx` skill 路径翻转击穿 prompt cache（#217111）；选 SSH 机器时误删草稿里的 "never"（#229755）；recovery kit 是 raw JSON 而非可读凭证（#229753）。

**典型部署场景（从环境字段归纳）**

- 小型自托管：Raspberry Pi 5（约 2 GB 状态库，#203471）、"small hosts"（#159858）。
- Linux / WSL2 + systemd user 安装 + SQLite 状态（#201251、#202954、#203979）；Node 24.22.3 与 Node 26.12.1 / 26.14 均出现。
- 多通道：WhatsApp、Slack、Telegram、Webchat、Browser Talk、voice-call。
- 多 provider 混用：Anthropic（含多 token profile）、OpenAI/Codex 订阅 OAuth、Antigravity、Gemini、llama.cpp 本地方案。
- macOS + Control UI 与 iOS/Android 多客户端（#229737 iPhone/iPad 共用 Gateway 时 Talk 状态互相干扰）。

**正面信号**

- 今日 beta highlights 中"配额耗尽可从已记录工具结果继续、不重复已完成工作、不丢失委派任务"直接回应了 #113159 / #158144 / #229150 一族反馈，是准确的痛点命中。
- #127195、#210696、#198514 等有明确复现与修复形态的 Issue 已被关闭，说明"描述清晰 + 可复现"的条目仍在正常流转。

---

## 8. 待处理积压

**长期未决的高优先级条目（建议维护者优先排期）**

| Issue | 创建日 | 停留 | 阻塞原因 |
|---|---|---|---|
| [#50093](https://github.com/openclaw/openclaw/issues/50093) WhatsApp 重连回填 | 2026-03-19 | **约 9 个月**，24 评论、全站最高 | `needs-product-decision` + `needs-live-repro` + `no-new-fix-pr` |
| [#113159](https://github.com/openclaw/openclaw/issues/113159) 配额冷却时间 | 2026-07-23 | 约 5 个月 | `stale` + `needs-product-decision`；已有关联 PR #215186，但 Issue 仍未关 |
| [#114414](https://github.com/openclaw/openclaw/issues/114414) Dated TODO sweep | 2026-07-27 | 约 5 个月 | CI 陈旧 Codex 认证待修或移除 |
| [#159858](https://github.com/openclaw/openclaw/issues/159858) 空闲 worker 释放内存（P1） | 2026-09-27 | 约 3 个月 | `needs-product-decision` + `needs-maintainer-review` |
| [#158144](https://github.com/openclaw/openclaw/issues/158144) claude-cli profile 钉死 | 2026-09-25 | 约 3 个月 | `needs-security-review` + `needs-product-decision` |
| [#164965](https://github.com/openclaw/openclaw/issues/164965) / [#164954](https://github.com/openclaw/openclaw/issues/164954) voice-call 语言与工具白名单 | 2026-10-04 | 约 2.5 个月 | `needs-product-decision`，两条同作者互为上下文 |
| [#183048](https://github.com/openclaw/openclaw/issues/183048) 出站队列 unknown 条目无 CLI（21 评论） | 2026-10-25 | 约 2 个月 | `needs-product-decision` |
| [#183802](https://github.com/openclaw/openclaw/issues/183802) SQLite 事务 35–61 s 停滞（P1） | 2026-10-25 | 约 2 个月 | `needs-maintainer-review` |
| [#197422](https://github.com/openclaw/openclaw/issues/197422) Talk 断连后仍委派（P1，👍1） | 2026-11-12 | 约 1 个月 | `source-repro` 齐备但无 fix PR |
| [#202954](https://github.com/openclaw/openclaw/issues/202954) 自动更新每 2 h 复现失败 | 2026-11-21 | 约 1 个月 | 持续重试噪音，缺 owner |
| [#201251](https://github.com/openclaw/openclaw/issues/201251) 升级耗时 5409 s | 2026-11-18 | 约 1 个月 | `source-repro` 齐备，无 fix PR |

**结构性提醒**

1. **`no-new-fix-pr` + `needs-maintainer-review` 组合广泛存在**：热榜前 30 条 Issue 中绝大多数同时带这两个标签，说明瓶颈不在"无人报告"，而在**进入决策与指派修复**这一环。P1 中有 5 条处于此状态。
2. **`needs-product-decision` 是最大单一阻塞原因**：消息回填 (#50093)、配额冷却 (#113159)、voice-call 三项需求、出站队列 CLI (#183048)、worker 内存策略 (#159858)、Antigravity 备份检查 (#229150) 均卡于此。建议将这类条目集中做一次产品决策批处理，而非逐条等待。
3. **CI 红灯需尽快合并**：#229779 与 #229777 是同日提交的两个 XS 级修复，针对同一 `check-dependencies` 失败（TUI 两处未使用导出），合并成本极低但若不合并 main 会持续报红。
4. **高门槛 XL PR 需拆解**：#216199 与 #216459（本地模型加载/卸载策略）互为 stacked PR，均带 `merge-risk: compatibility` 与 `merge-risk: security-boundary`，自 2026-12-08/09 起挂起。若短期无法合并，建议明确拆分范围以便分步落地。
5. **当日即高评论的新 Issue 需快速响应**：#228546（权限映射，`needs-info`）与 #229150（Antigravity 空回复）分别在 1 天和当日达到 7 评论，且都关联已知的同族问题（#197422、#113159），适合合并处置而非各自孤立跟踪。

---

**数据来源说明**：本日报所有信息均取自上文提供的 OpenClaw GitHub 数据快照；两个 release 的说明文本及部分摘要字段在数据源中存在截断，相关章节已如实标注，未作补充推断。

---

## 横向生态对比

# AI 智能体开源生态横向对比报告（2026-12-21）

> 依据：本次提供的 15 个仓库 24 小时社区快照。所有数字均取自上文明细，未作外部补充；部分字段（评论数、release 正文）在源数据中缺失或截断，相关结论已标注。

---

## 1. 生态全景

生态呈现明显的"**头部积压、长尾静默**"分化：OpenClaw 以单日 1000 条 Issue/PR 更新和 2 个版本发布形成绝对体量优势，但高优先级队列正在膨胀；NanoBot、NanoClaw、CoPaw、ZeroClaw、LobsterAI、Hermes Agent 六家以每日 30–100 条 PR 吞吐构成健康的第二梯队。技术路线高度同质化，已收敛为"**Gateway/Runtime + 多通道消息接入 + 插件与 MCP 工具 + 多 provider 认证/配额管理 + 会话持久化**"五大模块，差异主要落在移动端、本地模型、企业部署形态。**当前全生态的共同瓶颈不是功能缺失，而是消息可靠性、长会话上下文治理与升级/安装的可信度**，这三类问题在几乎所有活跃项目中同时出现。社区参与度普遍薄弱（多数项目评论数与点赞数为 0），贡献由少数核心维护者驱动，审查带宽而非代码产出成为增长上限。行业级关注点正从"能力扩张"转向"**可控性：权限边界、可观测性、失败可自愈**"。

---

## 2. 各项目活跃度对比

| 项目 | Issues（新/活跃 · 关闭） | PR（待合并 · 合并/关闭） | Release | 健康度评估 |
|---|---|---|---|---|
| **OpenClaw** | 419 · 81（共 500 更新） | 274 · 226（共 500 更新） | 2（beta.3 + v2026.12.17） | ⚠️ 高活跃但积压膨胀；5 条 P1 无 fix PR；2 个 release 说明在数据源截断 |
| **NanoBot** | 5 · 5 | 2 · 104 | 无 | ✅ 优秀：Bug 当日 Issue→PR→关闭；104 条已合并改动未打包发版 |
| **Hermes Agent** | 45 · 5 | 40 · 10 | 1 canary | ⚠️ 活跃但评审带宽受限；40 条待合并；P2 中 7 项无 fix PR |
| **PicoClaw** | 8 · 2 | 2 · 0 | 无 | 🔴 偏积压驱动：0 合并，含 CVE-2026-36045 的 PR #3500 已 stale |
| **NanoClaw** | 4 · 4 | 9 · 35 | 无 | ⚠️ 合并强但修复与回归并行；10–11 月 PR 评审周期约 2 个月 |
| **NullClaw** | 0 · 0 | 2 · 0 | 无 | 🔵 低活跃、无风险；Issues 零流量，无用户侧输入 |
| **IronClaw** | 1 · 0 | 0 · 0 | 无 | 🔵 低活跃；仅 1 条功能请求（0 评论、0 赞） |
| **LobsterAI** | 0 · 1 | 1 · 13 | 无 | ⚠️ 合并量大、高危全当日闭环；但 PR 作者集中度过高（fisherdaddy 独占 8 条），外部参与近零 |
| **TinyClaw** | — | — | — | ⚪ 过去 24 小时无活动 |
| **Moltis** | 2 · 1 | 6 · 3 | 无 | ✅ 中高活跃；供应链类 Issue 重复提交无回应；#1358 挂起 11 天 |
| **CoPaw** | 27 · 4 | 29 · 21 | 无 | ⚠️ 高活跃但风险集中：上下文无界增长等 3–4 类阻断级缺陷无 fix PR |
| **ZeptoClaw** | 0 · 1 | 0 · 0 | 无 | 🔵 静默期；#546 关闭无关联 PR，归档不可追溯 |
| **ZeroClaw** | 17 · 20 | 22 · 28 | 无 | ⚠️ 高活跃、关闭量高于新增；S0 级 #9647 跨 5 个月未解；多 XL PR 长期停滞 |

**汇总观察**：中等以上活跃项目 8 个（OpenClaw、NanoBot、Hermes、NanoClaw、LobsterAI、Moltis、CoPaw、ZeroClaw），其中仅 OpenClaw 与 Hermes 有 release 产出——**版本交付节奏普遍慢于修复节奏**，用户无法及时受惠于已合并改动。

---

## 3. OpenClaw 在生态中的定位

**体量与社区规模**：OpenClaw 单日 500 Issue + 500 PR 更新，是第二名（NanoBot 106 条 PR、CoPaw 50 条）的 5–10 倍量级；v2026.12.17 单版本即含 241 commits / 199 PR / 88 contributors。**88 名贡献者参与单一版本，是所有快照中唯一达到"社区项目"规模的指标**——其余项目多为 1–8 名核心维护者闭环（LobsterAI 的 13 条合并中 8 条出自一人，NanoBot 由 `chengyongru` 主导，NanoClaw 由 glifocat 自报自修）。

**优势**：
- 覆盖面最完整：多通道（WhatsApp/Slack/Telegram/Webchat/Browser Talk/voice-call）、多 provider（Anthropic 多 token profile、OpenAI/Codex、Antigravity、Gemini、llama.cpp 本地）、多客户端（macOS + Control UI + iOS/Android），这是其他项目均不具备的广度。
- 已进入**产品化阶段**而非原型阶段：有 `doctor --lint`、`openclaw update`、backup、release notes 站点、身份体系 v1→v2 迁移（今日 4 条同族 PR 覆盖推送通知、设备批准、失败诊断、恢复凭证）。
- 问题沉淀质量高：Issue 带 `source-repro` / `needs-live-repro` / `no-new-fix-pr` 等结构化标签，可支撑决策批处理。

**劣势与风险**：
- **健康度最差的结构性指标**：开源状态约 16%，热榜前 30 条中绝大多数同时带 `no-new-fix-pr` + `needs-maintainer-review`；`needs-product-decision` 是最大单一阻塞原因（#50093 已挂约 9 个月、24 评论居全站首位）。
- **release 说明截断**，用户升级决策缺乏依据。

**技术路线差异**：OpenClaw 走"**重型 Gateway 模式**"——长寿命 worker isolate、session 列表投影、SQLite 事务与 transcript 写入、session-work authority 校验，因而付出的代价正是自身 P1 缺陷清单（#211588 插件加载 2.5–11.7 s 主线程停顿、#159858 常驻 ~650 MB 堆、#183802 SQLite 事务滞留 35–61 s）。Rust 系项目（Moltis、ZeroClaw 均含 `Rust CI` 路径）与轻量 Python 项目（NanoBot）在同类问题上路径不同，但**"内存常驻"与"上下文无界"是跨语言的共同难题**。

---

## 4. 共同关注的技术方向

| 主题 | 涉及项目 | 具体诉求 |
|---|---|---|
| **消息不丢失 / 投递可观测** | OpenClaw（#50093 WhatsApp 重连漏收、#183048 `unknown_after_send` 无 CLI）、NanoBot（#7494 Telegram 多 topic 覆盖、#7493 定时发送被判 `unknown` 终态）、NanoClaw（#4558/#4717/#4720）、PicoClaw（#3497 队列关闭 panic）、ZeroClaw（#11553 Signal 消息被拆分、#10863 无限重试阻塞 long polling） | 失败必须可见、可查、可重试；静默丢弃是最伤信任的行为 |
| **配额/限流降级与 fallback 一致性** | OpenClaw（#113159 仅 OpenAI/Codex 走真实 reset、#158144 claude-cli 钉死首 profile、#229150 Antigravity 不查备份模型；beta.3 已改进）、Hermes（#166022 Z.ai 429 无跨 provider fallback）、CoPaw（#9329 ChatGPT 额度耗尽不触发 fallback） | 跨 provider 的配额语义需要统一抽象 |
| **上下文与长会话治理** | CoPaw（#9295 42 条消息累积 349 万 tokens、#9323 89 技能 22.6k 字符全量注入）、OpenClaw（#159858 堆常驻、#198634 请求数组非 append-only 破坏 prompt cache）、Hermes（#170560 溢出后仍先压缩）、ZeroClaw（#11670 令牌计数） | compact/回收必须与触发判据解耦；固定 token 开销需可见 |
| **权限/沙箱边界与凭据作用域** | ZeroClaw（#12422 RFC 29 评论、#9647 知识图谱无 per-agent 归属、#11058 高危命令豁免）、PicoClaw（#3480/#3479/#3500 路由不一致与 CVE）、OpenClaw（#228546 Telegram→deep_research 被拒、#197422 Talk 断连仍委派）、Moltis（#1417 `tool_context` 泄漏、#1413 PyPI 占位包名）、Hermes（#133946 审批升级到不了所选 transport） | 同一安全策略必须在文件工具/MCP/子进程/exec/PTY 全路由一致；"凭据可用但不可见"成为设计目标 |
| **MCP 与工具链健壮性** | PicoClaw（#3480 MCP 不受工作区限制）、CoPaw（#9310 MCP stdio 首连超时后永久失效）、OpenClaw（#229769 跨 session 共享 429 预算）、NanoBot（#7501 `apply_patch` 生命周期）、IronClaw（#8182 原生搜索替代独立 MCP server） | MCP 连接需自愈；多 session 需共享限流额度；减少"可避免的工具失败与冗余 LLM 回合" |
| **后台任务持久化与多 agent 并发** | NanoBot（#7389 SQLite WAL Kanban + 资源锁、#7489 父子任务私有通信）、Hermes（#169556 Kanban notifier 活锁）、ZeroClaw（#10969 cron 抖动窗口） | 跨重启状态、依赖排序、独占资源锁；同一 cron 表达式的多 agent 同时触发需 jitter |
| **第三方搜索/模型 provider 接入潮** | PicoClaw（#3506 与 #3484 均提 Context.dev / AI·ML API）、NullClaw（#1106 Context.dev opt-in）、IronClaw（#8182 Context.dev 原生工具）、Moltis（#1358 Context.dev）、CoPaw（#9408/#9409 Context.dev） | **Context.dev 在同日出现于 5 个不同项目**，是本期最集中的外部依赖信号；共性诉求是 opt-in、默认路径不变、宿主统一托管 API key 与审批 |
| **i18n / 本地化** | NanoBot（#7500 瑞典/拉脱维亚/波兰语，覆盖 WebUI 与 Telegram/Discord 原生命令菜单）、Moltis（#1421 瑞典语 1682/1682 keys 100%）、Hermes（#173902 i18n 标签） | 本地化范围已从"页面"扩展到**原生平台菜单与通道配置表单** |
| **升级与安装可信度** | CoPaw（#9336 exFAT 盘升级后工作区全崩、#9319 镜像重建清掉 plugin_runtime 致 PawApp 集体 failed）、OpenClaw（#210696 内置更新器识别不了 prepared-release、#201251 升级耗时 5409 s）、Hermes（#174125 无 AVX CPU 上桌面构建 SIGILL）、NullClaw（#1099 Alpine 升级挂 7 天） | 升级前正常、升级后异常是最伤用户信任的模式 |
| **跨助手会话/记忆迁移** | Moltis（#1418 导入 Codex、Claude Code、Hermes、OpenClaw + 标准 JSONL 导出）、NanoBot（#7432 Hindsight 记忆后端） | 降低切换成本已成为主动竞争手段 |

---

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构关键差异 |
|---|---|---|---|
| **OpenClaw** | 全能型个人助手平台：多通道 + 多 provider + voice-call + Control UI + 身份体系 v2 | 自托管重度用户（RPi5、Linux/WSL2 + systemd、多通道混用） | 重型 Gateway + 长寿命 worker isolate + SQLite transcript；以内存/延迟为代价换取会话与投影的完整性 |
| **NanoBot** | WebUI 体验打磨 + 通道细节修复 + 本地化 | 桌面/Web 端个人用户 | 侧重 WebUI 渲染与 i18n；后台任务治理（Kanban、worker 调度）为下一步基础设施方向 |
| **Hermes Agent** | Desktop + 移动端 + 无人值守编排 + 可选技能生态 | 自托管网关 + 移动端组合用户；多 profile/多 bot 运营者 | canary 通道；computer-use 与语音能力持续升级；adversarial-review 等"可选技能"形态的生态扩张 |
| **PicoClaw** | 嵌入式/多通道 + 安全加固 | 长期运行 gateway 的多通道部署者（使用 PTY 后台 shell） | Go 系通道管理器与热重载；当前主战场是 exec 护栏与并发生命周期 |
| **NanoClaw** | agent-runner 投递时序 + Codex 集成 | 长期会话 + 定时调度 + 小规格云主机（2 vCPU / Docker） | 容器化 runner + Codex 路径；正从"可用"走向"去抖动" |
| **NullClaw / IronClaw** | 极简 + 扩展系统 | 轻量自托管；企业侧需宿主托管凭证的团队 | 均以 provider/扩展可插拔为核心，代码面小、变更风险低 |
| **LobsterAI** | DSH 桌面会话恢复 + 移动端商业化（试用页、StoreKit、鸿蒙适配） | 中文/移动优先用户（iOS/Android/鸿蒙） | 桌面 SQLite + Host 就绪自动核对；已进入支付与商业化阶段，是生态中唯一明显商业化路线 |
| **Moltis** | iOS 端能力对齐（订阅制会员 + 任意 ACP 编码智能体）+ 跨助手导入 | HTTP/API 与订阅混合用户 | Rust 构建链；发布链路与 CI 冷构建耗时（3h53m）为当前工程瓶颈 |
| **CoPaw** | 结构化输出鲁棒性 + 会话 steering/执行控制 | 长时间交接型会话、重载 token 预算用户 | qwenpaw-creator 插件与 JSON Pointer/结构化解码共性模块；2.3.x 稳定期修复窗口 |
| **ZeroClaw** | 安全与隔离（DPoP/OAuth、紧急停止、shell 沙箱）、多 agent 并发 | 多渠道客服协作、多 agent 定时任务、私有 CA 内网部署 | Rust；cron/store/tools 正在抽为独立 crate（#13488）；RFC 驱动安全模型演进 |
| **ZeptoClaw** | 飞书长连接 + 子进程隔离 worker | 中国内陆渠道（Lark/飞书）用户 | 明确选择"子进程隔离运行时不嵌入主进程"，以降低主进程风险 |

**架构分歧的三个关键点**：① **运行时形态**——重型长寿命 isolate（OpenClaw）vs 受监督子进程 worker（ZeptoClaw、NanoClaw 容器化）vs 纯进程内（NanoBot）；② **语言与构建链**——Rust 系（Moltis、ZeroClaw、PicoClaw 的 Go 系并存）在 panic/abort 与 release 语义上有独特取舍（ZeroClaw #13299 的 panic 直接终止进程）；③ **商业与生态姿态**——LobsterAI 走商业订阅，Moltis/ZeroClaw 走标准与 RFC 协同，IronClaw/Moltis 走"宿主托管凭证"的企业侧设计。

---

## 6. 社区热度与成熟度

**第一层：平台化规模（OpenClaw）**
唯一具备多贡献者共创（88 contributors/版）、结构化标签体系与产品化工具链的项目。但社区热度与维护能力严重错配——最高评论 Issue（#50093，24 评论）挂 9 个月，说明**讨论热度不等于产出效率**。处于"功能领先、质量追赶"阶段。

**第二层：快速迭代期（NanoBot、NanoClaw、LobsterAI、Moltis）**
- 特征：单日 13–104 条 PR 合并，Bug 当日闭环（NanoBot 4/4、LobsterAI 9 项全闭环、NanoClaw 4 条存量 Issue 关闭）。
- 但社区参与薄弱（评论普遍 0–1 条、👍 全为 0），外部 PR 响应慢（NanoClaw #4263 挂 7 周、Moltis #1358 挂 11 天、PicoClaw 修复 PR 已 stale）。
- 共同风险：**推进速度快于发布速度**（NanoBot 104 条合并 0 发布、LobsterAI 13 条合并 0 发布），用户无法受惠。

**第三层：质量巩固期（CoPaw、ZeroClaw、Hermes Agent、PicoClaw）**
- 特征：无新版本、重心在巩固。CoPaw 明确处于 2.3.x 稳定期修复窗口，21 条 PR 集中清理结构化解析与 JSON Pointer 欠账；ZeroClaw 关闭 28 条 PR 中安全/运行时类占多数，主线是把 cron/store 抽为独立 crate 并收敛 RFC；Hermes 以 canary 通道迭代，小步修复为主。
- 风险：阻断级缺陷与安全项停摆——CoPaw #9295 上下文无界增长、ZeroClaw #9647 知识图谱无 per-agent 归属（S0，跨 5 个月）、PicoClaw CVE-2026-36045 修复 PR 已 stale。

**第四层：静默 / 低频期（NullClaw、IronClaw、ZeptoClaw、TinyClaw）**
- 零 Issue 或零 PR，今日无合并。NullClaw 与 IronClaw 仍能接收贡献者主动提案（均涉及 Context.dev），说明代码库有吸引力；但 Issues 零流量意味着**用户反馈渠道实际关闭**，项目健康度不可见。ZeptoClaw 的 #546 关闭无关联 PR，归档可追溯性不足。TinyClaw 无任何活动。

**成熟度结论**：全生态无一项目同时具备"高吞吐 + 高社区参与 + 高质量闭环 + 稳定发布"。分层的关键不是活跃度高低，而是**是否已建立"信息不丢 + 失败可见 + 可自愈"的基础可靠性契约**——目前仅 NanoBot 与 LobsterAI 在单日维度上做到了高闭环率，但两者的社区讨论深度均不足。

---

## 7. 值得关注的趋势信号

**① 可靠性契约取代功能列表成为竞争门槛。** 八家活跃项目在同一天报告了同一类问题：消息在重连/超时/竞态窗口被静默丢弃或标记为终态（OpenClaw #50093、NanoBot #7493、NanoClaw #4717/#4720、ZeroClaw #10863、PicoClaw #3497）。**给开发者的启示**：`unknown` 类终态必须有重试与人工兜底入口；投递状态必须提供 CLI/API 可检视面（OpenClaw #183048 明确要求这一点），否则自动化用户无法运维。

**② "配置存在但被静默忽略"是最高频的信任杀手。** ZeroClaw #12492（Dashboard 忽略 thinking 设置）、#11058（`allowed_commands` 豁免高危拦截）、#11208（未知 backend 静默降级）、OpenClaw #192088（`config.patch` 触发自我重启不作提示）、PicoClaw #3480（护栏只挡一条路由）。**启示**：安全与配置语义必须 fail-loud，跨路由一致；日志中应有 reason code（OpenClaw #127195 16 处字节级相同错误串是反面教材）。

**③ 上下文经济学正在成为一等公民。** CoPaw 以 349 万 tokens / 262K 窗口的实测数据推翻旧结论；CoPaw #9323 反映 89 个技能目录的固定开销超过全部工作区提示词；OpenClaw #198634 指出请求数组非 append-only 破坏 25–38% 的 prompt cache；ZeroClaw 新增大额 token/成本记账（#11670）；Hermes 关注 `auxiliary.review.reasoning_effort`。**启示**：compact 触发判据与回收机制需解耦；技能/工具目录应支持预算统计、lint 与按需加载；缓存命中率对订阅制 provider 用户是直接成本。

**④ 多 agent 并发与共享资源冲突已进入生产。** NanoBot #7389 的用户原话是"两个 worker 争抢同一个浏览器实例"，诉求是跨重启持久状态 + 依赖排序 + 独占锁；OpenClaw #159858 的 11–12 个 worker isolate 常驻 650 MB 仅靠重启释放；ZeroClaw #10969 要求 cron 抖动窗口。**启示**：agent 编排的下一个必需组件是**分布式锁 + 资源配额 + 可预测调度**，而非更多工具。

**⑤ 智能体身份与最小权限正在从"会话级"下沉到"凭据级"。** ZeroClaw 的 29 评论 RFC #12422（凭据可用但不可见）是本期社区参与度最高的设计议题；同时 ZeroClaw #13480 已合入 RFC 9449 DPoP + JWK thumbprint；OpenClaw 正在落地身份 v2（推送通知绑定、设备批准、recovery kit 可读化）；IronClaw/Moltis 请求宿主统一托管 API key 与审批。**启示**：agent 身份需要支持设备级审批、可读凭证、以及面向具体服务的凭据作用域；"把 key 交给 agent"正在被"由宿主代理并授权"取代。

**⑥ 移动端与远程访问已成为独立瓶颈。** CoPaw #9362/#9366 两条独立链路同时失败（403 origin + Relay WSS 503）；Hermes 出现推送配对失败、`/api/sessions` 被内部 source 污染、Android 控件点击无效；LobsterAI 移动端已进入支付与试用页商业化；Moltis #1416 让 iOS 支持订阅制会员与任意 ACP 智能体。**启示**：移动端不是桌面端的简化版，而是需要独立的状态同步、推送与权限模型；远程网关（Hermes #172094 "仅客户端安装"）是明确的下一形态。

**⑦ 本地化范围从"页面"扩展到"原生平台界面"。** NanoBot 的拉脱维亚语/瑞典语请求覆盖 Telegram/Discord 原生命令菜单、通道配置表单、启动闪屏与回合失败提示；Moltis 的瑞典语 PR 达到 1682/1682 keys 100%。**启示**：多语言是用户准入问题而非打磨项，且必须覆盖平台原生菜单。

**⑧ 第三方 provider 接入正在成为一层新的治理问题。** Context.dev 在同日出现于 PicoClaw、NullClaw、IronClaw、Moltis、CoPaw 五个项目，诉求高度一致（opt-in、默认链不变、宿主注入 key）。同时 PicoClaw #3484 的供应商自助式推销占用 issue 区。**启示**：需要明确的 provider 准入/自建配置文档来分流，否则生态接入需求会与缺陷报告争夺注意力。

**⑨ 升级路径是当前最被低估的质量风险面。** CoPaw 两天内出现两起"升级即坏"（#9336 exFAT 只读数据库、#9319 plugin_runtime 被清致 PawApp 集体 failed）；OpenClaw 更新器识别不了 prepared-release 布局、升级耗时 5409 s 且 DB 被复制 5 次；Hermes 无 AVX CPU 上桌面构建 SIGILL；NullClaw 的 Alpine 升级 PR 挂 7 天。**启示**：升级流程需要保留/迁移插件与运行时目录、可配置超时、以及原子回滚；跨大版本依赖升级（LobsterAI trufflehog 3.88.30→3.100.2）同样需 CI 行为验证。

**⑩ 生态准入与贡献者留存。** NanoBot 关闭 4.5 个月的 p1 PR #5234 与 3 个月的本地化 PR #5767 而无公开说明；PicoClaw 对 CVE 级修复 PR 打上 stale；NanoClaw 10–11 月 PR 评审周期约 2 1/2 个月。**启示**：`stale` 机制需区分"无人处理"与"等待合并"；对超期关闭的 p1 PR 与外部贡献给出公开处置说明，是低成本的高杠杆社区健康度操作。

---

**给技术决策者的三条可执行建议**
1. 选型时优先看**基础可靠性契约**（消息幂等与重试、失败可观测、跨路由一致的权限语义），而非功能清单——这是本期所有活跃项目的共同短板，也是长期运营成本的决定项。
2. 若采用自托管形态，重点关注**上下文治理与内存常驻**：OpenClaw 的 ~650 MB worker 堆与 CoPaw 的 349 万 tokens 是两个已复现的失效模式，需评估 compact 判据与 cache 命中率设计。
3. 若计划接入第三方模型/搜索 provider，**要求宿主侧凭证托管与审批链路**（ZeroClaw RFC #12422、IronClaw/Moltis 方向），并预留 provider 准入文档以分流外部接入请求。

*数据局限：TinyClaw 今日无活动；NullClaw、IronClaw、ZeptoClaw 的 Issues 侧样本为 0 或 1，相关章节无法形成用户声音；多个项目的 PR 评论/点赞字段为 `undefined`，OpenClaw 与 Hermes 的 release 说明及部分摘要存在截断，涉及处已标注不作推断。*

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报 · 2026-12-21

> 数据来源：HKUDS/nanobot GitHub 活动（过去 24 小时）

---

## 1. 今日速览

今日项目处于**高活跃度的集中清理期**：24 小时内 PR 更新 106 条，其中 104 条已合并/关闭、仅 2 条待合并，说明维护者（尤其 `chengyongru`）进行了一轮大规模合并与收敛。Issues 侧更新 10 条（5 条新开/活跃、5 条已关闭），闭环率高。**零新版本发布**，工作以 WebUI 国际化补齐、通道 Bug 修复、Agent 执行边界收紧为主，属于"稳定性与本地化"主题日。整体健康度良好，但少量长期存在的高龄 PR（如 #5767、#5234）在同一天被关闭而非合并，需留意是否存在重复工作或方案被放弃的情况。

---

## 2. 版本发布

无。过去 24 小时未发布任何新版本，无破坏性变更与迁移事项。

---

## 3. 项目进展

今日关闭/合并的 PR 主要推进四条主线：

**① WebUI 国际化落地**
- PR #7500（CLOSED）[feat(i18n): add Swedish, Latvian and Polish to the WebUI and chat commands](https://github.com/HKUDS/nanobot/pull/7500) — 一次补齐瑞典语、拉脱维亚语、波兰语三种语言进入 WebUI 与聊天命令菜单。
- 配套 Issue #7390（Latvian）与 #7497（Swedish）均于今日关闭，形成 "Issue→PR→关闭" 完整闭环；但两 Issue 评论均为 0，且长期悬置的 POLISH PR #5767 同日被关闭，推测被 #7500 吸收替代。

**② 通道（Channel）Bug 修复**
- PR #7498（CLOSED）[fix(telegram): keep streamed replies separate across topics](https://github.com/HKUDS/nanobot/pull/7498) — 修复同一 Telegram 聊天内两个 topic 同时流式回复时缓冲区互相覆盖、首条消息丢失的问题。
- PR #7499（CLOSED）[fix(wecom): stop tool hints and progress messages from spinning after replies](https://github.com/HKUDS/nanobot/pull/7499) — WeCom 工具提示气泡在最终答案后仍持续加载的问题。

**③ Agent 工具链与子任务治理**
- PR #7489（CLOSED）[fix(agent): restore private messaging between parents and background subtasks](https://github.com/HKUDS/nanobot/pull/7489) — 恢复 #7306 之后丢失的父子任务私有通信能力（父任务可指示子任务跳过报告或返回已有图片）。
- PR #7490（CLOSED）[fix(agent): limit execution guidance to the requested work](https://github.com/HKUDS/nanobot/pull/7490) — 收紧默认 tool notes，避免把"如何验证"这类咨询性提问误读为执行授权。

**④ WebUI 性能与渲染细节**
- PR #7491（CLOSED）[perf(webui): reduce shader, streaming markdown, render and reflow overhead](https://github.com/HKUDS/nanobot/pull/7491) — 标称"零视觉变化"的性能优化。
- PR #7487（CLOSED）[fix(webui): reserve video space and reuse cached byte ranges](https://github.com/HKUDS/nanobot/pull/7487) — 修复重新打开含 640×360 视频的会话时后续消息被下推 138px 的布局抖动。
- PR #7486（CLOSED）[fix(webui): center the chat composer...](https://github.com/HKUDS/nanobot/pull/7486)、PR #7488（CLOSED）[fix(webui): prevent clipping in collapsed subagent status labels](https://github.com/HKUDS/nanobot/pull/7488) — 分别为输入框居中断点与 11px 标签底部被裁切。
- PR #7496（CLOSED）[fix(webui): align turn-sync TLA+ models and replay ClientRunLedger states](https://github.com/HKUDS/nanobot/pull/7496) — 形式化模型与实际 turn-sync 行为对齐。

**⑤ 文档**
- PR #7495（CLOSED）[docs: show the Sunset WebUI demo in the README](https://github.com/HKUDS/nanobot/pull/7495) — README 增加四窗格撰写发布说明、`@mention` 引入其他会话、Markdown 预览的演示。

**净推进评估**：104 条合并/关闭中，绝大多数为 `priority: p2` 的 WebUI/通道细节修复，属渐进改善；无重大架构变更落地。结构性贡献集中在 #7500（多语言）与 #7489（多任务通信恢复）两项。

---

## 4. 社区热点

> 说明：本次数据中 PR 评论数字段缺失（`undefined`），Issues 普遍仅 1 条评论、赞数均为 0，因此"讨论热度"整体偏低，以下按**议题关注度与设计张力**排序而非评论绝对值。

**热点 1｜Issue #7389 [OPEN] — SQLite WAL Kanban 看板、异步全 MCP worker 调度器与 WebUI 标签页**
作者 Mr-Coquin | 创建 2026-12-16 | 更新 2026-12-21 | 1 评论 | 👍 0
链接：https://github.com/HKUDS/nanobot/issues/7389
诉求：长时/多步后台任务目前缺少**跨重启的持久状态、依赖排序、独占资源锁**（例如防止两个 worker 争抢同一浏览器实例）。这是本批 Issue 中**架构野心最大**的一条，直接指向后台任务的可靠性基础设施。结合今日 PR #7489 恢复父子任务私有通信，可见"后台任务治理"是当前社区与维护者的共同焦点；此 Issue 与 PR 中的"task board / background agent"表述高度呼应。

**热点 2｜Issue #7475 [OPEN] — Telegram：为自动话题标题选择模型 preset**
作者 rybkin-me | 创建 2026-12-20 | 更新 2026-12-21 | 1 评论 | 👍 0
链接：https://github.com/HKUDS/nanobot/issues/7475
诉求：`generate_topic_title` 复用当前轮活跃模型（`runtime.provider` / `runtime.model`）做一次简单摘要，**既浪费算力，又在 thinking 模型上表现脆弱**。用户希望为这一轻量任务配置独立的模型 preset。这是典型的"成本 + 稳定性"双诉求，改动面小、收益明确。

**热点 3｜Issue #7432 [OPEN] — 可选的 Hindsight 记忆后端**
作者 benfrank241（Hindsight 项目维护者）| 创建 2026-12-17 | 更新 2026-12-21 | 1 评论 | 👍 0
链接：https://github.com/HKUDS/nanobot/issues/7432
诉求：nanobot 目前为**基于文件的记忆**（配合 Dream 机制），希望增加可选接入开源 MIT 记忆系统 Hindsight（支持自托管与云端）。属于第三方主动生态接入，与今日 OPEN 中的 PR #7444（插件支持交互页面与需审批的后台任务）方向一致，生态扩展窗口正在打开。

---

## 5. Bug 与稳定性

按影响面排序：

| 严重度 | 问题 | 状态 | Fix PR |
|---|---|---|---|
| **高** | Telegram 同聊多 topic 并发流式回复时，第二条回复覆盖第一条的缓冲区，**首条草稿可无声消失、无最终消息**（可复现在 fake Telegram bot 上）。属**用户可见的消息丢失**。 | Issue #7494 已 CLOSED | ✅ 已有 PR #7498（已关闭/合并），发送侧改为保持 topic 隔离 |
| **中** | WeCom 每个工具提示（如 `cron("add")`）独立成气泡并持续显示加载动画，回合结束后**永不停止**（因每条消息有独立 stream ID，最终答案完成未结束早期气泡）。 | Issue #7470 已 CLOSED | ✅ 已有 PR #7499（已关闭/合并），改为对每条独立回复 `finish=True` |
| **中（回归）** | #7306 之后后台会话失去公开句柄、普通会话消息受限，**父任务无法向运行中的子任务发送指令**（如"跳过报告、直接返回已有图片"），子任务也无法发送预览更新。 | — | ✅ PR #7489 已修复（CLOSED） |
| **中（回归）** | 近期 main 分支 GPU shader、流式 Markdown、React 渲染抖动、布局 reflow 与状态开销回归。 | — | ✅ PR #7491 已做零视觉变化性能收敛（CLOSED） |
| **中** | 定时发送在**任意异常**下都被标记为终态 `unknown`，导致未确认的定时消息被丢弃、无法重试。作者称**已有 patch**。 | Issue #7493 **OPEN** | ⏳ 无独立 fix PR（作者提供 patch） |
| **低** | 重开会话时视频未预留空间，后续消息被下推 138px；选中缓存也未复用字节范围。 | — | ✅ PR #7487（CLOSED） |
| **低** | 折叠态子 agent 状态标签裁切 "Running" 中 `g` 的底部（11px 单行 + 省略号 rule）。 | — | ✅ PR #7488（CLOSED） |
| **低** | 输入框在 Topics 与对话间切换时未居中、抽屉/分栏过渡不稳定。 | — | ✅ PR #7486（CLOSED） |
| **低** | turn-sync 的 TLA+ 模型与当前 WebUI 行为不一致（未命名运行态等）。 | — | ✅ PR #7496（CLOSED） |

**稳定性结论**：今日 5 条被关闭的 Issue 中，**4 条为 Bug 且全部当天有对应 fix PR 并已落地**，修复周转时间为同一日，属优秀水平。唯一遗留的稳定性隐患是 **Issue #7493（静默丢失定时发送）仍 OPEN**，且 `unknown` 为终态意味着**无重试路径**，建议优先处理。

---

## 6. 功能请求与路线图信号

| 请求 | 关联现有信号 | 纳入下一版本的可能性判断 |
|---|---|---|
| **#7389** 持久化 Kanban 看板 + 异步 MCP worker 调度器 + WebUI 标签页 | PR #7444（OPEN）明确以"任务看板需要自己的页面、后端，以及在后台 agent 启动前征询用户"为动机；PR #7489 已恢复父子任务私有通信；PR #7501（OPEN）在合并并行子 agent | **中高**。相关前置能力正在分步落地（#7444 待合并、#7501 待合并），但 #7389 完整形态跨 SQLite 存储与资源锁，更可能是多版本渐进式。 |
| **#7475** Telegram 话题标题使用独立模型 preset | 诉求小、边界清晰，属配置级改动 | **中高**，实现成本低，适合作为独立小 PR 合入。 |
| **#7432** 可选 Hindsight 记忆后端 | PR #7444 主打插件在回复前召回、回合后仅存变更——与外部记忆系统诉求同构 | **中**。可接入，但需插件/记忆抽象稳定后再谈。 |
| **#7483** 新增 keyless streamableHttp MCP preset（Health Vietnam） | `webui/mcp_presets.json` 与 `docs/mcp-presets.md` 已有 Firecrawl / Parallel Search / Exa / Microsoft Learn 同类预设，路径成熟 | **高**，模式已定型，属低摩擦增量（Issue 已 CLOSED，疑按预设清单规则处理）。 |
| **#7492** 定时任务"静默输出"的可选工具证据守卫 | 设计提案，作者自述无 patch，"需要维护者对 job schema 先做决定" | **低-中**。依赖 job schema 决策，建议维护者先表态以避免 #7493 类问题重演。 |
| **#7390 / #7497** 拉脱维亚语、瑞典语本地化 | 同日被 PR #7500 一并覆盖 | ✅ **已纳入**（连带波兰语）。 |

**值得注意的路线图信号**：PR #7501（OPEN）[feat(agent): complete atomic `apply_patch` lifecycle and coalesce parallel subagents](https://github.com/HKUDS/nanobot/pull/7501) 指出 Python gateway 的 agent 工具链存在两大摩擦——不完整的 `apply_patch` 生命周期与裸 mismatch 错误导致**可避免的工具失败、shell 兜底与冗余 LLM 回合**；同时并行子 agent 需要合并。该 PR 与 #7489 同属"工具链效率"叙事，若合并将显著降低失败率。

---

## 7. 用户反馈摘要

从 Issues 正文提炼的真实痛点：

**不满意 / 痛点**
1. **消息无声丢失**（#7494）：并发场景下的可靠性是 Telegram 用户的头号不满，用户的复现路径明确（fake Telegram bot），说明测试基础设施已能被社区复用，值得鼓励。
2. **UI 状态撒谎**（#7470）：WeCom 的加载动画在回合结束后仍在转，用户直接描述"`cron("add")` 气泡还在加载"——**视觉反馈与实际完成状态不一致**，比不显示更伤害信任。
3. **非英语用户被迫用英文**（#7390、#7497）：拉脱维亚语与瑞典语用户在 WebUI、通道配置表单、组件画廊、启动闪屏、回合失败提示以及 Telegram/Discord **原生命令菜单**中均只能看到英文。痛点范围比"页面翻译"更广，涵盖原生平台菜单。
4. **定时任务不可靠**（#7493）：`unknown` 终态导致未确认消息被丢弃且无法重试，是"静默失败"型问题，对自动化场景最致命。
5. **过度执行/越权**（#7490）：用户抱怨默认 tool notes 把任何明确请求都视作"允许执行并验证"，并强制等待工具结果才作答——作者举例"只问如何验证实验，不应授权重跑"。这是**控制权与可预测性**问题，而非功能缺失。
6. **后台任务失控感**（#7389）：用户明确提出"长时或多步后台任务跨重启缺少持久状态、依赖排序与独占资源锁"，并举例"两个 worker 争抢同一个浏览器"——反映用户已在真实生产中遇到**并发资源冲突**。
7. **无谓的模型开销**（#7475）：话题标题这种琐碎摘要却跑在聊天主模型上，在 thinking 模型上还"脆弱"。用户对**成本与延迟敏感**。

**满意 / 积极信号**
- Hindsight 维护者主动提出集成（#7432），说明 nanobot 在开源 Agent 记忆生态中已被视为**有价值的接入目标**。
- 用户提供可直接套用的复现（#7494）与现成 patch（#7493），工程质量意识强。

**总体情绪**：无强烈不满或抱怨式表达，反馈以精准的技术描述为主，且多数今日已被修复，说明用户与维护者之间的响应链条健康。

---

## 8. 待处理积压

**① 长期老 PR 今日被关闭——需确认是否重复/放弃**
- PR #5767（CLOSED）[feat(webui): add Polish localization](https://github.com/HKUDS/nanobot/pull/5767) — 作者 szymongalka，创建于 **2026-09-14**，存续约 3 个月，完成 1,536 条通用消息与 17 个内置通道配置面板的 497 条消息翻译，标签含 `conflict`。今日被关闭，而 PR #7500 同日合入波兰语。**建议向原作者致谢并说明被替代关系**，避免贡献者流失。
- PR #5234（CLOSED）[feat(agent): integrate mst-python as a metasearch provider](https://github.com/HKUDS/nanobot/pull/5234) — 作者 goodtiding5，创建于 **2026-08-03**，存续约 4.5 个月，标签 `priority: p1`、`new-provider`，为高优先级的新搜索 provider 提案（聚合 DuckDuckGo/Google/Brave/Bing，用 RRF 合并结果）。**p1 标签的 PR 被关闭而无公开说明，是今日最需维护者解释的事项**。

**② 仍 OPEN 且值得优先响应的 Issue**
- **#7493** [fix(channels): unconfirmed scheduled sends are dropped as 'unknown' (patch available)](https://github.com/HKUDS/nanobot/issues/7493) — 0 评论、patch 已就绪，属静默丢消息型 Bug，等待 review。
- **#7492** [Feature request: opt-in tool-evidence guard for silent scheduled jobs](https://github.com/HKUDS/nanobot/issues/7492) — 明确需要维护者对 **job schema** 做决策，作者主动标注无 patch，属"等待维护者表态"型阻塞。
- **#7389** [SQLite WAL Kanban / 异步 MCP worker 调度器](https://github.com/HKUDS/nanobot/issues/7389) — 创建 12-16，规模最大、涉及架构决策，需明确 roadmap 归属。
- **#7432** [Optional Hindsight memory backend](https://github.com/HKUDS/nanobot/issues/7432) — 创建 12-17，第三方生态接入请求，需回应插件/记忆扩展接口方向。
- **#7475** [Telegram 模型 preset for auto topic titles](https://github.com/HKUDS/nanobot/issues/7475) — 低风险小需求，可快速定性。

**③ 待合并 PR（2 条）**
- **PR #7501**（OPEN）[complete atomic apply_patch lifecycle and coalesce parallel subagents](https://github.com/HKUDS/nanobot/pull/7501) — `performance, feature, priority: p2`，影响 agent 工具链成功率，建议尽快 review。
- **PR #7444**（OPEN）[feat(plugins): support interactive pages and approved background tasks in the gateway](https://github.com/HKUDS/nanobot/pull/7444) — 创建 2026-12-18，已是**插件扩展的关键使能项**（记忆插件、任务看板均依赖它），且是 #7389 的前置条件。**积压时间虽短但依赖度高，应优先排期**。

---

## 项目健康度小结

| 指标 | 现状 | 评价 |
|---|---|---|
| Issue 闭环率 | 10 条更新中 5 条关闭，且有 4 条当天修复 PR | 优秀 |
| PR 吞吐 | 106 更新 / 104 落地 | 极高 |
| 修复时效 | 多数 Bug 当日 Issue→PR→关闭 | 优秀 |
| 讨论深度 | 评论普遍 0-1 条、👍 全为 0 | 偏弱，社区讨论声量不足 |
| 长期积压 | #5234（p1，4.5 个月）、#5767（3 个月）今日关闭而非合并 | 需维护者公开说明，保护贡献者 |
| 发布节奏 | 24h 无新版本，累积大量已合并修复 | 建议尽快打包，以免用户无法受惠于 104 条改动 |

**一句话建议**：修复与合并效率非常健康，下一步应（1）把今日 104 条改动打包发版，（2）review 两个 OPEN PR（#7501、#7444）以解锁后台任务与插件路线，（3）对 #5234/#5767 的关闭给出公开说明，（4）尽快处理带现成 patch 的 #7493。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报 — 2026-12-21

## 1. 今日速览

- **活跃度极高**：过去 24 小时 50 条 Issue 更新（45 新开/活跃、5 关闭）、50 条 PR 更新（40 待合并、10 已合并/关闭），并发布 1 个 canary 版本，属高强度开发日。
- **合并侧以小步修复为主**：今日关闭的 10 个 PR 集中在会话状态、语音模型、computer-use 交互与格式自动化，无重大架构变更。
- **风险信号集中在桌面端与网关**：`profile_mismatch`、会话列表被内部 source 污染、"Kanban notifier 唤醒重试活锁" 等 P2 问题持续挂起，且多为多配置/多 profile 场景。
- **社区讨论仍由老 Issue 驱动**：评论最多的是已挂起 4 个多月的桌面 Markdown 代码块渲染问题（#77253，17 条评论），说明长期缺陷的累积效应正在放大。
- **维护者响应尚可但积压明显**：多个 8–10 月创建的 Issue 在今日仍有更新，但 40 个待合并 PR 的队列长度显示评审带宽是当前瓶颈。

---

## 2. 版本发布

**canary.20261221T065238Z-v1.0.8**（Release Date: 2026-12-21）

- 标题：`Hermes Agent v1.0.8+canary.20261221T065238Z`
- 性质：**canary 预发布通道**，非稳定版。
- 可用内容：发布说明中包含构建表占位（`HERMES_BUILDS_TABLE`）与下载区，已列出 **Hermes Desktop / macOS / Apple Silicon (M-series) / DMG** 下载项。
- 来源材料未提供正文级更新内容、破坏性变更或迁移注意事项，因此**无法确认**本版是否含 breaking change。
- **建议**：生产环境暂观望；可在非关键 profile 上先行验证桌面端与网关交互，并关注下一个稳定版再决定升级。

---

## 3. 项目进展（今日合并/关闭的重要 PR）

| PR | 状态 | 内容 | 意义 |
|---|---|---|---|
| [#174158](https://github.com/NousResearch/hermes-agent/pull/174158) | CLOSED | P2 / sessions + compression：手动压缩（`compression.in_place: false`）新建会话时，goal / loop / heartbeat 会滞留在已关闭的旧会话上，暂停的 goal 会从 Desktop 消失 | 修复共享网关多会话场景下的**任务状态丢失**，对自动化和长任务编排用户价值较高 |
| [#173902](https://github.com/NousResearch/hermes-agent/pull/173902) | CLOSED | feat(voice)：Nous credits 下的语音通话切换至 OpenAI `gpt-live-1.2`，音频同价；Desktop 设置新增 "GPT-Live Model" 选择字段 | 语音链路升级 + 用户侧可配置，涉及 provider/openai、area/billing、i18n |
| [#173893](https://github.com/NousResearch/hermes-agent/pull/173893) | CLOSED | feat(computer-use)：支持等待延迟加载的控件、按窗口内指定 label 等待，并在继续前检查新鲜控件；选后台窗口时跳过重复窗口读取 | 提升 computer-use 在慢加载桌面程序上的**可靠性**与效率 |
| [#174259](https://github.com/NousResearch/hermes-agent/pull/174259) | CLOSED | P2 / tool/file：不再缓存裸 `rg` 解析结果，仅缓存路径 | 修复"启用 ripgrep 后再次搜索退出码 127 失败"的回退问题——关闭 rg 后可回落到 grep |
| [#174210](https://github.com/NousResearch/hermes-agent/pull/174210) | CLOSED | bot 自动 `pnpm run fix` 格式修复（CI 通过后 squash 自动合并，CI 失败或 main 前进则自动关闭并删分支） | 工程卫生自动化持续生效 |

**整体推进幅度评估**：今日闭合并项以"可靠性修补 + 体验打磨"为主，核心架构无跃迁。值得标注的是 #174158 与 #173902——前者收敛了一类多会话状态一致性缺陷，后者是**用户可感知的语音能力升级**。

---

## 4. 社区热点

**讨论最活跃 Issues（按评论数）**

1. [#77253](https://github.com/NousResearch/hermes-agent/issues/77253) — OPEN · P3 · desktop — 无语言标记 / `text` / `yaml` 的 fenced code block 被 `isLikelyProseFence`、`isLikelyProseCodeBlock` 误判为正文而不渲染 · **17 评论 · 👍5**
2. [#133946](https://github.com/NousResearch/hermes-agent/issues/133946) — OPEN · P3 · tools — 插件 `pre_tool_call` 钩子升级的 `approve` 请求永远到不了操作者选定的审批通道（`_ACTION_GATE transport=False`） · 7 评论
3. [#172287](https://github.com/NousResearch/hermes-agent/issues/172287) — OPEN · P3 · gateway/sessions — `GET /api/sessions` 列出内部 source（oneshot/kanban/tool），移动端被 "Untitled" 行塞满 · 6 评论
4. [#151133](https://github.com/NousResearch/hermes-agent/issues/151133) — OPEN · **P2** · desktop/profiles/sessions/connection — 第二个本地 profile 聊天失败：`JsonRpcGatewayError: profile_mismatch` · 6 评论
5. [#173914](https://github.com/NousResearch/hermes-agent/issues/173914) — CLOSED · P2 · desktop — 异步 `delegate_task` 批次完成触发新 agent turn 时，用户未发送的 composer 草稿被清空 · 5 评论
6. [#149586](https://github.com/NousResearch/hermes-agent/issues/149586) — OPEN · P3 · security/CLI — NixOS 模块创建 group-writable `hermesHome`（2770），而 CLI 发现逻辑拒绝它（`unsafe_control_permissions`），每次 rebuild switch 后复现 · 5 评论 · 👍1

**讨论热点 PR**（评论数未返回，按内容重要度）

- [#172094](https://github.com/NousResearch/hermes-agent/pull/172094) — feat(desktop)：让 **Hermes Light** 无需本地 runtime 即可连接远程网关（"Install: Client only"，远程专用构建 + opt-in 设备访问）
- [#174235](https://github.com/NousResearch/hermes-agent/pull/174235) — perf(tests)：跨并发 Python 测试运行共享**机器级 worker 预算**（原为每会话最多 8 个 pytest worker，N 并发即 8N 进程）

**诉求分析**：热点集中在三条线——（a）**渲染/UI 正确性**，#77253 的长尾讨论说明桌面端 Markdown 归类逻辑存在结构性问题而非个案；（b）**多 profile / 多端一致性**，#151133、#172287、#146439 同源；（c）**自动化与审批可信度**，#133946 与 #169556 指向事件/审批链路的健壮性。第（c）类对把 Hermes 用于无人值守流程的用户影响最大。

---

## 5. Bug 与稳定性

### P2（高优先级）

| Issue | 领域 | 现象 | 是否已有 fix PR |
|---|---|---|---|
| [#151133](https://github.com/NousResearch/hermes-agent/issues/151133) | desktop / profiles | 第二个本地 profile 聊天报 `profile_mismatch`，消息无应答；默认 profile 正常 | 有相关方向 PR：[#173001](https://github.com/NousResearch/hermes-agent/pull/173001)（transient lookup 重试退避 + 无行消息 id 去重），但**非直接修复** |
| [#146439](https://github.com/NousResearch/hermes-agent/issues/146439) | desktop / profiles | 多路复用主机上 `gateway.standalone: true` 的命名 profile 报 "Could not check `<bot>`'s Bot Chat registry"（票据签在 multiplexer socket 上） | 未见直接 PR；与 #151133 同属 profile/socket 路由问题族 |
| [#169556](https://github.com/NousResearch/hermes-agent/issues/169556) | gateway / sessions | **Kanban notifier 唤醒重试活锁**：无法产生本地回执的 notify+wake 订阅每 5 秒回退事件游标，永不终止 | 未见 |
| [#170560](https://github.com/NousResearch/hermes-agent/issues/170560) | agent / compression | 上下文溢出恢复在截断超大工具结果后仍发起模型压缩调用，而非立即重试 | 未见 |
| [#163834](https://github.com/NousResearch/hermes-agent/issues/163834) | agent / config | 命名自定义 endpoint 忽略磁盘上已有的精确 models.dev 条目：`qwen4-max` 落到 "qwen" 兜底项（131,072 而非 1,000,000） | 未见 |
| [#174125](https://github.com/NousResearch/hermes-agent/issues/174125) | desktop / install-update（cause/upstream） | `hermes update` 在**无 AVX 的 x86-64 CPU** 上桌面构建 SIGILL：`@electron-internal/extract-zip` ≥1.0.9 预编译绑定执行 VEX 指令 | 未见；上游原因，需回退或改选择逻辑 |
| [#171196](https://github.com/NousResearch/hermes-agent/issues/171196) | tui-gateway / mobile | Android 应用内 `::preview` 控件渲染正常，但点击 `data-hermes-send` / `window.hermes.send` 无任何反应 | 未见 |

### P3（中低优先级）

- [#77253](https://github.com/NousResearch/hermes-agent/issues/77253) — Desktop 代码块误判为正文（讨论最热，17 评论，👍5）
- [#133946](https://github.com/NousResearch/hermes-agent/issues/133946) — `pre_tool_call` 审批升级无法到达所选 transport
- [#172287](https://github.com/NousResearch/hermes-agent/issues/172287) — `/api/sessions` 暴露内部 source，移动端出现大量 Untitled 行
- [#149586](https://github.com/NousResearch/hermes-agent/issues/149586) — NixOS 模块与 CLI 权限检查相互冲突，每次 rebuild switch 复现 `unsafe_control_permissions`
- [#173161](https://github.com/NousResearch/hermes-agent/issues/173161) — Android 1.0.0 推送配对失败："Couldn't pair this instance"，PLUGIN Unknown / SERVER PLATFORM Not verified（自托管网关可连接可聊天）
- [#147612](https://github.com/NousResearch/hermes-agent/issues/147612) — TrueNAS SCALE Docker 中 `browser_exec` 无法启动本地 Chromium（手动启动正常）
- [#146586](https://github.com/NousResearch/hermes-agent/issues/146586) — `is_runaway_repetition()` 对"不换行的循环"漏检（当此前已有 ≥5 行不同内容）
- [#146956](https://github.com/NousResearch/hermes-agent/issues/146956) — `EMAIL_AUTHSERV_ID` 过于严格，多台 MX 主机场景无法预先指定
- [#156240](https://github.com/NousResearch/hermes-agent/issues/156240) — hermes-mobile-push 1.10.0：iOS 应用图标角标不显示未读数（👍2）

### 今日已关闭（回归修复类）

- [#173914](https://github.com/NousResearch/hermes-agent/issues/173914) — CLOSED（创建与关闭均为 2026-12-21）：桌面草稿被异步委派通知清空，**当日即修当日即闭**，响应速度良好。
- [#94793](https://github.com/NousResearch/hermes-agent/issues/94793) — CLOSED：`/review` 命令支持 `auxiliary.review.reasoning_effort`，补齐 reviewer 子代理的专用推理级别配置（swifter: risk-compatibility 标签）。

### 平台专项风险：Windows

三个待合并 PR 集中修 Windows 竞态与兼容：

- [#173031](https://github.com/NousResearch/hermes-agent/pull/173031) — photon 插件读 `auth.json` 遇到 `os.replace` 造成的共享冲突时重试
- [#173028](https://github.com/NousResearch/hermes-agent/pull/173028) — disk-cleanup 的 `tracked.json` 读-改-写加锁 + 唯一临时文件名（原固定 `tracked.json.tmp`，WinError 13/2 竞态）
- [#126196](https://github.com/NousResearch/hermes-agent/pull/126196) — Windows Desktop 将 venv 展开到 uv 基础 Python 时 `pywin32.pth` 被跳过，`import pywintypes` 失败（**自 2026-09-28 挂起至今**）

---

## 6. 功能请求与路线图信号

| 需求 | 来源 | 相关 PR / 判断 |
|---|---|---|
| **配额耗尽时可选回落（fallback）**：Z.ai GLM coding plan 周/月额度用完后返回 HTTP 429（code 1310），希望改为自动切换 provider 而非等到重置 | [#166022](https://github.com/NousResearch/hermes-agent/issues/166022)（P2，area/billing，4 评论） | 高价值、跨 provider 通用；与 #173902 的 billing/voice 工作方向相邻。**纳入下一版本的可能性中高**，但需跨 provider 抽象，工作量不小 |
| **轻量桌面客户端（Hermes Light）连接远程网关，无需本地 runtime** | [#172094](https://github.com/NousResearch/hermes-agent/pull/172094)（OPEN，2026-12-17） | 已有 PR 在推进，含"远程专用构建 + 设备访问 opt-in"设计，是**本次路线图中最明确的方向性信号**；评审未完成前保持观望 |
| **移动端单 agent 时跳过 agent 选择弹层** | [#168264](https://github.com/NousResearch/hermes-agent/issues/168264)（👍3，需求呼声较高） | 低风险 UX 优化，进入下一版可能性高 |
| **iOS 应用图标角标显示未读数** | [#156240](https://github.com/NousResearch/hermes-agent/issues/156240)（👍2） | 插件侧（hermes-mobile-push）功能，取决于插件维护者 |
| **`/review` 独立推理级别** | [#94793](https://github.com/NousResearch/hermes-agent/issues/94793) | **已关闭**，功能落地 |
| **adversarial-review 可选技能** | [#174265](https://github.com/NousResearch/hermes-agent/pull/174265)（OPEN，2026-12-21） | 实现 `ADVERSARIAL_REVIEW.md` 开放标准 v1.1.x（MIT），把代码评审从"当 linter"改为"当对手"；属可选技能生态扩张 |
| **工具集成健壮性**：shell-less argv 展开 `~`/`$VAR`、超时提示、`--max-age` 别名 | [#163568](https://github.com/NousResearch/hermes-agent/pull/163568)（OPEN，2026-12-03） | 代码执行工具的易用性小修，等待评审已久 |

---

## 7. 用户反馈摘要

**使用场景分布**

- **自托管网关 + 移动端**是高频组合：用户跑自托管 gateway，配 Android 1.0.0 / iOS（经 relay 配对）。该组合已出现三类断层——推送配对失败（#173161）、`/api/sessions` 列表污染（#172287）、移动端控件交互失效（#171196）。
- **多 profile / 多 bot 运营**：用户在同一主机上跑多个本地 profile、多个命名 profile、独立 profile 与多路复用并存；这是 #151133、#146439、#172287 的共同背景。
- **无人值守编排**：goal / loop / heartbeat、Kanban notifier、异步 `delegate_task` 批次、插件 `pre_tool_call` 审批钩子——用户确实在把 agent 当长期后台任务跑。
- **企业/特殊部署**：TrueNAS SCALE 官方应用、NixOS 模块、Windows 桌面、多 MX 主机邮件环境——说明部署面已足够分散，平台兼容债在累积。
- **订阅制模型供应商**：以订阅 coding plan（如 Z.ai GLM）作为主 provider，遇到配额语义而非普通速率限制。

**满意之处（间接信号）**

- 语音与 computer-use 仍在快速获得新能力（#173902、#173893），桌面端设置项随之增加，用户侧可配置性提升。
- 自托管网关"能连能聊"——移动端基础链路是通的，问题集中在推送与增量 UI。
- 桌面草稿丢失问题当日修复（#173914），说明热门路径缺陷能获得快速响应。

**不满意之处**

- **"永远只能用一个 profile"**：第二个本地 profile 直接不可用，且多路复用主机上的 standalone profile 报 bot registry 错误，属于**阻断级**体验问题。
- **权限检查与打包方打架**：NixOS 模块 provision 的权限被 CLI 自己拒绝，且每次 rebuild switch 复现，维护成本高。
- **移动端可用性碎片化**：通知配对失败、预览控件按钮无效、内部会话行填满列表。
- **静默失败**：审批升级"永远到不了"所选 transport（#133946）—— 在安全相关路径上，静默丢弃比报错更危险。
- **降级不可预测**：#174259 修复前，关掉 ripgrep 会让后续搜索直接失败（exit 127），用户对工具链降级的预期未被满足。

---

## 8. 待处理积压（建议维护者优先关注）

**长期挂起的 Issue（按挂起时长）**

| Issue | 创建 | 挂起天数 | 影响 |
|---|---|---|---|
| [#77253](https://github.com/NousResearch/hermes-agent/issues/77253) | 2026-08-03 | ~140 天 | 讨论最热（17 评论、👍5）却仍是 P3 OPEN——**优先级与社区关注度明显不匹配**，建议重新定级或明确设计决策 |
| [#94793](https://github.com/NousResearch/hermes-agent/issues/94793) | 2026-08-25 | 已关闭 | `auxiliary.review.reasoning_effort` 已落地 |
| [#146586](https://github.com/NousResearch/hermes-agent/issues/146586) | 2026-10-29 | ~53 天 | 重复循环检测漏检，涉及 runaway 保护 |
| [#146439](https://github.com/NousResearch/hermes-agent/issues/146439) | 2026-10-29 | ~53 天 | P2，standalone profile 崩坏，无 fix PR |
| [#146956](https://github.com/NousResearch/hermes-agent/issues/146956) | 2026-10-30 | ~52 天 | 多 MX 主机邮件认证 |
| [#147612](https://github.com/NousResearch/hermes-agent/issues/147612) | 2026-11-01 | ~50 天 | TrueNAS Docker 浏览器启动 |
| [#149586](https://github.com/NousResearch/hermes-agent/issues/149586) | 2026-11-05 | ~46 天 | NixOS 权限冲突，每次 rebuild 复现 |
| [#133946](https://github.com/NousResearch/hermes-agent/issues/133946) | 2026-10-06 | ~76 天 | 审批通道静默失败（安全路径） |
| [#151133](https://github.com/NousResearch/hermes-agent/issues/151133) | 2026-11-08 | ~43 天 | **P2，第二 profile 不可用，阻断级** |
| [#156240](https://github.com/NousResearch/hermes-agent/issues/156240) | 2026-11-15 | ~36 天 | iOS 角标（👍2） |

**长期未合并的重要 PR**

| PR | 创建 | 挂起天数 | 说明 |
|---|---|---|---|
| [#126196](https://github.com/NousResearch/hermes-agent/pull/126196) | 2026-09-28 | ~84 天 | P2 Windows `pywin32` 引导修复，`sweeper:risk-platform-windows`；已完成度较高的明确 bugfix，长期滞留易引发 rebase 冲突 |
| [#163568](https://github.com/NousResearch/hermes-agent/pull/163568) | 2026-12-03 | ~18 天 | 三处独立的代码执行工具小修 |
| [#172094](https://github.com/NousResearch/hermes-agent/pull/172094) | 2026-12-17 | ~4 天 | Hermes Light 远程网关支持——**战略方向性 PR，建议优先排入评审** |

**结构性提醒**

- **40 个待合并 PR** 与 **45 个新开/活跃 Issue** 的比值显示：产出速度 > 消化速度，评审带宽是当前健康度的主要约束。
- **P2 队列中 7 项无对应 fix PR**（#151133、#146439、#169556、#170560、#163834、#174125、#171196），其中三项属 profile/socket 路由问题族，宜作为一个**合并主题**统一排查，而非逐条修补。

---

*数据来源：GitHub — NousResearch/hermes-agent，统计窗口 2026-12-21（过去 24 小时）。发布说明正文未在材料中提供，故版本变更细节不予推断。*

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报（2026-12-21）

数据来源：github.com/sipeed/picoclaw | 统计窗口：过去 24 小时

---

## 1. 今日速览

- 过去 24 小时共 10 条 Issue 更新（新开/活跃 8，已关闭 2）、2 条 PR 更新（均待合并，无合并/关闭）、0 个新版本发布。
- 当日新开仅 1 条（#3506），其余均为既有 Issue 的评论/状态刷新，且 9 条带有 `stale` 标记，说明今日讨论主要来自顶起旧议题而非新的问题报告。
- 活动重心高度集中在**安全与沙箱绕过**类缺陷（exec 内联代码执行、PTY 会话越权、工作区/路径逃逸、MCP 工具未受工作区限制等），可见社区正在系统性地对该项目做安全审计。
- 唯一见关闭记录的是 #3487 WhatsApp Business Cloud API 频道请求与 #3494（ExecTool PTY 动作绕过 `allowRemote`/`guardCommand`），后者与 #3505 fix PR 形成呼应，安全修复链条正在收敛。
- 总体健康度：**活跃但偏积压驱动**。无发布、无 PR 合入，安全类 issue 数量偏多且有两条针对性修复 PR 已挂起多日未合，是本周期最需关注的风险信号。

---

## 2. 版本发布

无新版本发布（Releases 为空）。

---

## 3. 项目进展

今日 **无 PR 合并、无 PR 关闭**，因此可用“已推进”指标仅为**关闭 2 条 Issue** 这一负向清理：

| 条目 | 状态 | 说明 | 链接 |
|---|---|---|---|
| #3487 [stale] [Feature] WhatsApp Business Cloud API (official Meta) channel | CLOSED | 指出当前 WhatsApp 仅支持两条非官方路径（`pkg/channels/whatsapp` 通用 WebSocket 桥、`pkg/channels/whatsapp_native` 基于 whatsmeow 的个人号扫码），均未走官方 Meta 云 API | [Issue #3487](https://github.com/sipeed/picoclaw/issues/3487) |
| #3494 tools-shell: `ExecTool` PTY 动作（`list`/`write`/`send-keys`/`read`/`kill`）跳过 `allowRemote` 与 `guardCommand` 检查 | CLOSED | 关闭时间 2026-12-20，0 评论；与同期 #3505 修复 PR 同问题域 | [Issue #3494](https://github.com/sipeed/picoclaw/issues/3494) |

**结论**：本周期项目供不应求地产生了安全修复请求（#3500、#3505），但代码侧没有实际合入动作，向前推进幅度接近 0。

---

## 4. 社区热点

按评论数排序（👍 均为 0，无反应类热点）：

1. **#3484 [OPEN] [stale] [Feature] Add AI/ML API as a named OpenAI-compatible provider** — 4 评论，今日最活跃
   作者：Lookoff-AIMLAPI（创建 2026-12-02，今日更新）
   提出方为 aimlapi.com 团队，诉求是把 AI/ML API 作为一个**具名 OpenAI 兼容 provider** 内建，其卖点为单一 API 聚合“10,000+ 模型与 MCP 工具”，并声称现有 400k+ 用户。
   [Issue #3484](https://github.com/sipeed/picoclaw/issues/3484)
   **诉求分析**：典型的供应商自助式集成请求。讨论能撑到 4 条评论，说明社区对“聚合型 provider”的接入路径有兴趣，但同时也暴露了**渠道方推销请求占用 issue 区**的治理问题——需要一条明确的第三方 provider 准入/自建配置说明来分流。

2. **#3480 [OPEN] [stale] [BUG] Guards cover less than the docs suggest** — 3 评论
   **#3479 [OPEN] [stale] [BUG] Workspace and path checks can be left** — 3 评论
   两条均由 Android-Login-Analysis 提交（创建 2026-11-29），今日同时被顶起。
   [Issue #3480](https://github.com/sipeed/picoclaw/issues/3480) · [Issue #3479](https://github.com/sipeed/picoclaw/issues/3479)
   **诉求分析**：同一位研究者持续提交**“文档承诺 vs 实际生效”的差异化报告**，并希望维护者把沙箱语义统一到所有路由（文件工具、MCP 工具、子进程、exec）。3 评论说明维护者已有回应但尚未收敛。

其余 Issue（#3499、#3497、#3496、#3492）均只有 1 条评论，未形成热点。

---

## 5. Bug 与稳定性

按严重程度排列（均标注是否存在 fix PR）：

### 高 — 安全边界绕过 / 可导致任意代码执行

| Issue | 摘要 | Fix PR 状态 | 链接 |
|---|---|---|---|
| #3480 | 三类护栏“只挡一条路径”：工作区限制**不适用于 MCP 工具**；子进程隔离不适用于 `edit_file`/`append_file`；exec deny 模式遇引号即失效 | 无直接 fix PR（与 #3500 部分相关） | [Issue #3480](https://github.com/sipeed/picoclaw/issues/3480) |
| #3482 → #3479 | `restrict_to_workspace: true` 下仍可逃逸：allow-path 同层兄弟目录、符号链接目录、进 shell 前替换路径、`.git` 指针 | 无直接 fix PR | [Issue #3479](https://github.com/sipeed/picoclaw/issues/3479) |
| #3494（已关闭） | PTY 动作 `list`/`write`/`send-keys`/`read`/`kill` 绕过 `allowRemote` 与 `guardCommand` | **有**：#3505 fix(exec) 强制 PTY 会话归属与护栏（待合并） | [Issue #3494](https://github.com/sipeed/picoclaw/issues/3494) |
| #3492 | “六个不成立的设置”（v0.3.1 版本）：上下文文件可经外部链接越界读取、`web_fetch` 的私网过滤不覆盖 exec、`before_tool` hook 超时即放行、配置热重载会执行某类任务等 | 无 fix PR | [Issue #3492](https://github.com/sipeed/picoclaw/issues/3492) |

### 中 — 并发与服务稳定性（消息面）

| Issue | 摘要 | Fix PR 状态 | 链接 |
|---|---|---|---|
| #3497 | `channels/manager` 入队非“退役感知”：`UnregisterChannel`（`manager.go:2028`）与 `StopAll`（`:1393`）关闭 worker 队列时，发送方可能向已关闭的 channel 发送 → **panic + 消息丢失** | 无 fix PR | [Issue #3497](https://github.com/sipeed/picoclaw/issues/3497) |
| #3496 | 出站 worker 排空无上限且**在持有全局 manager 锁时阻塞**（等待 `<-w.done` / `<-w.mediaDone`）→ 慢通道可拖垮全部通道 | 无 fix PR | [Issue #3496](https://github.com/sipeed/picoclaw/issues/3496) |
| #3499 | `gateway.go` 每次 reload 都新建 `FileMediaStore`（`:445` 启动、`:693` 重启/reload），导致在途 job 持有的引用成为孤儿、磁盘文件残留 | 无 fix PR | [Issue #3499](https://github.com/sipeed/picoclaw/issues/3499) |

**关键观察**：#3496 / #3497 / #3499 三条来自同一作者（LeonardoDiasRR）、同一代码区域（gateway + channels/manager 生命周期），构成一个清晰的**重载/注销生命周期健壮性主题**，但目前没有任何 PR 承接。这是当前积压中修复性价比最高的一块。

---

## 6. 功能请求与路线图信号

| Issue | 内容 | 纳入下一版本的可能性评估 | 链接 |
|---|---|---|---|
| #3506 [OPEN]（今日新开） | 将 **Context.dev** 作为**可选的 web search provider**：拥有 API key 的用户可指定该服务查资料，并能看到查询被发往哪个服务；移除 key 后显式选择即停止外发查询 | 中等。诉求与已有 provider/工具插件式设计契合，实现面较小；但今日 0 评论、0 赞，尚无维护者表态 | [Issue #3506](https://github.com/sipeed/picoclaw/issues/3506) |
| #3484 [OPEN] [stale] | 内置 AI/ML API 为具名 OpenAI 兼容 provider（聚合 10,000+ 模型与 MCP 工具） | 偏低。已 stale 且带 4 条评论仍未推进；更可能的结果是维护者引导用户用现有 OpenAI 兼容配置自建 | [Issue #3484](https://github.com/sipeed/picoclaw/issues/3484) |
| #3487 [CLOSED] [stale] | 官方 Meta **WhatsApp Business Cloud API** 频道（相对现有非官方的 WebSocket 桥与 whatsmeow 个人号扫码路径） | 已关闭，本周期不进入路线图；反映的是“官方渠道偏好”这一需求被记录但未接纳 | [Issue #3487](https://github.com/sipeed/picoclaw/issues/3487) |

**信号小结**：本周期功能侧诉求集中在 **provider/渠道可插拔**（AI/ML API、Context.dev、WhatsApp Cloud），全部属于“外部服务方或特定用户自述驱动”，缺少维护者回应。相比之下，安全类诉求数量与紧迫度都更高，下一版本的注意力更可能被 #3500/#3505 这类修复占据。

---

## 7. 用户反馈摘要

从 Issue 正文与评论（数据中可见的评论数：4/3/3/2/1/1/1/1/0/0，评论正文未提供，以下仅基于 issue 描述与互动热度提炼）：

- **痛点一：文档承诺与实际护栏不一致。** 用户反复指出 `restrict_to_workspace: true`（默认开启）只是“看起来生效”——文件工具会拒绝 `path escapes workspace: ...`，exec 会以 `Command blocked by safety guard (path outside wo...` 拦截，但换一条路由（MCP 工具、`edit_file`/`append_file`、带引号的 exec 命令、PTY 动作）就能绕过。这是一种**信任层面的不满**，比普通 bug 更伤。
- **痛点二：安全修复停在 PR 阶段。** #3500 描述的问题非常具体且可复现：`bash -c 'id'`、`sh -c 'id'`、`echo id | /bin/sh`、`curl … | /bin/sh`、`python...` 等在当前 `main` 上都能通过 `guardCommand`；该 PR 标注 **CVE-2026-36045**，但至今待合并（创建 2026-12-14，已 stale）。用户侧观感是“已知 CVE 级问题无人合”。
- **痛点三：多通道部署下的并发可靠性。** 三条并发 issue 共同指向：热重载会替换 media store 并遗留文件、未注册通道的队列关闭时机不对会 panic、持锁排空会拖死所有通道。对同时接 Telegram 等多通道的部署者而言这是直接的中断风险。
- **使用场景线索：** （a）以 API key 直连第三方模型聚合服务；（b）用 PTY 后台会话驱动交互式 shell（因此 PTY 越权尤其敏感）；（c）在多通道 + 热重载条件下长期运行 gateway。
- **满意度侧：** 本期数据中没有正面反馈条目；#3484 的提交方以“400k+ 用户在用”为背书做了少量项目价值背书，但未见社区点赞（👍 全为 0）。

---

## 8. 待处理积压（提醒维护者关注）

按“stale + 严重度 + 无承接 PR”排序：

| 优先级 | 条目 | 积压时长 | 状态与提醒 | 链接 |
|---|---|---|---|---|
| P0 | **PR #3500** fix(tools): block inline-code execution in exec guard（**CVE-2026-36045**） | 创建 2026-12-14，已 7 天、`stale`、待合并 | 声明为 CVE 级安全修复，影响 `bash -c` / `sh -c` / 管道到 shell / python 等路径，**建议优先 review 合入**；否则每次发布都延续已知漏洞 | [PR #3500](https://github.com/sipeed/picoclaw/pulls/3500) |
| P0 | **PR #3505** fix(exec): enforce PTY session ownership and guards | 创建 2026-12-20，待合并（评论数未记录） | 与已关闭的 #3494 直接对应，补上 PTY 动作的 channel/chat 上下文归属，防止远程通道 list 内部会话并用 write/send-keys 越权。**建议与 #3500 一并处理**；同时需注意其覆盖范围是否也解决 #3480 中提到的路由不一致 | [PR #3505](https://github.com/sipeed/picoclaw/pulls/3505) |
| P1 | **#3480** 三类护栏路由不一致 | 创建 2026-11-29，**22 天**，`stale` | 仅 3 评论无修复 PR，属安全一致性欠债；建议合并到统一的 guard 设计任务或明确标注为已知限制 | [Issue #3480](https://github.com/sipeed/picoclaw/issues/3480) |
| P1 | **#3479** 工作区/路径检查可被绕过（同层目录、符号链接、shell 前换路径、`.git` 指针） | 创建 2026-11-29，**22 天**，`stale` | 与 #3480/#3492 同一攻击面，建议一次性给出沙箱语义白皮书或统一修复计划 | [Issue #3479](https://github.com/sipeed/picoclaw/issues/3479) |
| P1 | **#3496** 持全局 manager 锁无限期排空出站队列 | 创建 2026-12-14，**7 天**，`stale` | 可导致全通道停滞的单点问题，无 PR；建议至少加超时/异步排空 | [Issue #3496](https://github.com/sipeed/picoclaw/issues/3496) |
| P1 | **#3497** 入队与 worker 队列关闭竞态（panic + 消息丢失） | 创建 2026-12-14，**7 天**，`stale` | 与 #3496 同文件（`manager.go` 的 `UnregisterChannel` / `StopAll` 路径），建议合并为一个生命周期重构 PR | [Issue #3497](https://github.com/sipeed/picoclaw/issues/3497) |
| P2 | **#3492** v0.3.1 六项设置不成立 | 创建 2026-12-13，**8 天**，`stale` | 具体到版本号 v0.3.1，涉及 hook 超时放行、热重载行为等；作为版本级质量清单应被逐条结案 | [Issue #3492](https://github.com/sipeed/picoclaw/issues/3492) |
| P2 | **#3499** reload 替换 media store 致孤儿引用与文件残留 | 创建 2026-12-14，**7 天**，`stale` | 资源泄漏 + 在途任务失败，优先级低于并发阻塞类 | [Issue #3499](https://github.com/sipeed/picoclaw/issues/3499) |
| P3 | **#3484** AI/ML API 具名 provider | 创建 2026-12-02，**19 天**，`stale`，4 评论 | 建议给出明确结论（接受 / 引导自建配置），避免长期悬空占据讨论资源 | [Issue #3484](https://github.com/sipeed/picoclaw/issues/3484) |

**整体健康度提示**：本周期 `stale` 命中 9/10 条 Issue 与 1/2 条 PR，说明自动 stale 机制正在大量标记**尚未真正解决**的问题——尤其是一条 CVE 级修复 PR 也带上了 `stale`。建议维护者区分“无人处理”与“等待合并”，对后者移除 stale 标签并给出 review 排期，以降低外部审计者“项目无响应”的观感。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报（2026-12-21）

> 数据源：github.com/qwibitai/nanoclaw（镜像仓库 nanocoai/nanoclaw）
> 统计窗口：过去 24 小时

---

## 1. 今日速览

过去 24 小时项目保持高强度推进：Issues 更新 8 条（新开/活跃 4 条、已关闭 4 条），PR 更新 44 条（待合并 9 条、已合并/关闭 35 条），无新版本发布。今日合并的主力是一批长期挂起的 agent-runner / providers 缺陷修复（#4159、#4568、#4572、#4166、#4289、#4165），直接关闭了 4 条 11 月下旬及 10 月的存量 Issue，说明维护者在集中清理 runner 层的“消息丢失 / 会话错位”类问题。与此同时，同一作者 glifocat 当天新开 3 条 runner 逻辑 Bug（#4719、#4720、#4721），其中 #4719 明确标注为对 #4572 的审查发现——修复引入了新的边界竞态。整体活跃度高、闭环速度快，但 runner 层的投递时序仍是缺陷高发区，健康度上呈现“修复与回归并行”的特征。

---

## 2. 版本发布

今日无新版本发布，无 Releases 记录。

---

## 3. 项目进展

今日 35 条 PR 被合并/关闭，核心集中在对 agent-runner 与 Codex 集成的修复：

| PR | 状态 | 进展 |
|---|---|---|
| [#4159](https://github.com/nanocoai/nanoclaw/pull/4159) | CLOSED | 修复 `/clear` 后以及“答复期间新消息到达”时，线程化聊天中的回复错位到上一个线程的问题 |
| [#4568](https://github.com/nanocoai/nanoclaw/pull/4568) | CLOSED | 无答复结束的轮次（`processQuery` 空结果）现在会给一次 nudge，而非静默“done”；关闭 Issue #4564 |
| [#4572](https://github.com/nanocoai/nanoclaw/pull/4572) | CLOSED | 修复消息恰好在空闲容器被停止时到达导致静默丢失；关闭 Issue #4558 |
| [#4166](https://github.com/nanocoai/nanoclaw/pull/4166) | CLOSED | Codex 收到 `error` 且 `willRetry: true` 时不再失败回复，短暂模型抖动可自愈；关闭 Issue #4530 |
| [#4289](https://github.com/nanocoai/nanoclaw/pull/4289) | CLOSED | 存储的上下文不再仅因与 runner 命令（`/clear`、`/upload-trace`）同批而启动一个轮次 |
| [#4165](https://github.com/nanocoai/nanoclaw/pull/4165) | CLOSED | Codex 子智能体线程事件不再结束/填充/重定向父轮次；关闭 Issue #4528 |

另有一批 `nanoclaw-image-refresh[bot]` 的 hardened image 更新 PR 被关闭（#4611、#4615、#4622、#4624、#4629 等），属常规镜像追赶，非功能性变更。

**推进幅度**：4 条存量 Bug Issue 关闭、6 项 runner/provider 层修复落地，覆盖“消息丢失”“空答复”“子智能体串扰”“codex 重试误判”四类高频稳定性问题，一次性收口了持续近两个月的回传链路债。

---

## 4. 社区热点

今日数据中所有 Issues/PRs 的评论数与 👍 数均为 0 或未统计，**无实质讨论互动**。从参与度维度看：

- 最活跃作者为 glifocat：8 条 Issue 中 7 条、15 条展示 PR 中 8 条均由其提交，属于核心贡献者驱动的“自报自修”闭环。
- 唯一外部贡献者 hadarbas 贡献 Issue [#4717](https://github.com/nanocoai/nanoclaw/issues/4717) 与 PR [#4718](https://github.com/nanocoai/nanoclaw/pull/4718)，均源自小规格云主机（2 vCPU）/Docker 生产环境的真实痛点，指向“低资源宿主下的 spawn 突发”这一被忽视场景。
- 唯一待审的社区 PR 为 drsmk238 的 [#4263](https://github.com/nanocoai/nanoclaw/pull/4263)（OneCLI 健康探测连续 3 次失败才结束会话），已挂起约 7 周。

**诉求分析**：社区的实际关注点高度收敛在“静默失败”——信息不丢、不卡、可自愈，而非新功能；缺乏评论互动意味着问题多由单点报告直接进入修复流程，协作讨论氛围偏弱。

---

## 5. Bug 与稳定性

### 严重（消息/任务丢失，静默失败）

1. **[#4717](https://github.com/nanocoai/nanoclaw/issues/4717) [OPEN] 调度任务运行在 provider 于答复前失败时被静默丢弃** — 生产环境（Linux 小云主机、Docker）实测，fork 上同一 poll-loop 路径复现。无 fix PR。
2. **[#4719](https://github.com/nanocoai/nanoclaw/issues/4719) [OPEN] 携旧平台时间戳延迟送达的消息，仍会触发即将答复它的容器的 idle stop** — 明确为 #4572（合并于今日）的审查回归，标注“未在实际使用中见到”。无 fix PR。
3. **[#4721](https://github.com/nanocoai/nanoclaw/issues/4721) [OPEN] 调度任务旁的存储消息即使被脚本跳过，仍会启动一个轮次** — 涉及 `ignored_message_poli…` 策略与 runner 批处理边界。无 fix PR。
4. **[#4720](https://github.com/nanocoai/nanoclaw/issues/4720) [OPEN] 智能体答复期间到达的消息，在答复以 safeguard 拒绝结束时被丢弃** — 与 #4568 落的“空答复 nudge”语义相邻，同源于 runner 的 pending 队列处理。无 fix PR。

> 上述 4 条均为 2026-12-21 新建，作者为 glifocat / hadarbas，尚无 fix PR，属今日新增风险面。前三者共同特征是**消息投递与容器生命周期/批处理边界的竞态**，建议一并纳入 runner 状态机重构。

### 中低（今日已闭环）

| Issue | 状态 | 严重度 | 对应 PR |
|---|---|---|---|
| [#4558](https://github.com/nanocoai/nanoclaw/issues/4558) 刚好越过 30 分钟 idle 上限的消息无回复却被标记 completed | CLOSED | 中（消息丢失） | [#4572](https://github.com/nanocoai/nanoclaw/pull/4572) |
| [#4564](https://github.com/nanocoai/nanoclaw/issues/4564) 无答复结束的轮次静默：无回复也无 nudge | CLOSED | 中（体验静默） | [#4568](https://github.com/nanocoai/nanoclaw/pull/4568) |
| [#4530](https://github.com/nanocoai/nanoclaw/issues/4530) Codex 短暂断连导致回复失败（Codex 本会重试恢复） | CLOSED | 中低 | [#4166](https://github.com/nanocoai/nanoclaw/pull/4166) |
| [#4528](https://github.com/nanocoai/nanoclaw/issues/4528) Codex 子智能体完成导致主智能体轮次提前结束 | CLOSED | 中低 | [#4165](https://github.com/nanocoai/nanoclaw/pull/4165) |

---

## 6. 功能请求与路线图信号

今日无显式功能请求（feature request）类 Issue，全部为 `kind/bug`。但已有 PR 透露的下一版本方向信号：

- **稳定性 / 自愈优先**：#4166（可重试错误不失败回复）、#4263（健康探测需 3 次连续失败才结束会话）共同指向“降低瞬态故障的破坏半径”这一主题，预计会持续强化。
- **低资源宿主适配**：[#4718](https://github.com/nanocoai/nanoclaw/pull/4718) 将 OpenCode server 启动等待从 10 秒放宽至 45 秒以适配 spawn 突发；若合并，将明确小规格 VM 为官方支持场景。
- **Codex 集成成熟化**：今日关闭的 #4165/#4166 与开着的 [#4723](https://github.com/nanocoai/nanoclaw/pull/4723)（add-codex 清理旧登录目录的竞态）显示 Codex 路径正从“可用”走向“去抖动”，可能成为下一版本的主推方向。
- **镜像更新自动化**：[#4722](https://github.com/nanocoai/nanoclaw/pull/4722)（agent-images → `v2026.11.0-20261221T1213`）为今日唯一新开常规 PR，表明 hardened image 保持每日刷新节奏。

---

## 7. 用户反馈摘要

今日 Issues 评论数为 0，故从 Issue 正文与作者描述提炼真实痛点：

- **静默丢失是头号不满**：#4558（越界后无回复却被标记 completed）、#4564（无答复无提示）、#4717（调度任务运行凭空消失）三条独立描述指向同一体验：用户无法感知失败，只会看到“什么事都没发生”。
- **典型使用场景**：长期运行的聊天会话 + 定时的调度任务 + 多轮消息交错到达；生产部署于小型 Linux 云主机（2 vCPU）与 Docker，macOS 为开发环境。此类环境对超时与并发突发极度敏感。
- **Codex 集成是主要不满来源**：Codex 0.169.0 下，模型连接短暂断连即导致回复失败（#4530）、子智能体事件串扰主轮次（#4528）——用户认为 Codex 自身已能重试恢复，NanoClaw 不应先一步判死。
- **无明确满意/正向反馈记录**：今日数据中不存在赞赏、感谢或功能好评类内容，反馈样本全部为缺陷报告。

---

## 8. 待处理积压

长期未响应的重要项（按停留时长排序）：

1. **[PR #4263](https://github.com/nanocoai/nanoclaw/pull/4263) [OPEN]（drsmk238，2026-11-04，约 7 周）** — `add-onecli` 在首次 `/v1/health`（5 秒超时）失败即判定网关不可用，导致容器运行中的全部会话被结束；PR 改为连续 3 次探测失败才结束。唯一来自外部贡献者的待合并修复，建议优先评审。
2. **[PR #4159](https://github.com/nanocoai/nanoclaw/pull/4159)（2026-10-20 创建，今日关闭）** — 停留约 2 个月才落地，反映 core-team 标签的 runner 类 PR 评审周期偏长，可能导致同类问题积压。
3. **[PR #4166](https://github.com/nanocoai/nanoclaw/pull/4166) / [#4165](https://github.com/nanocoai/nanoclaw/pull/4165)（2026-10-21 创建，今日关闭）** — 同上，均挂起 2 个月。虽已闭环，但存在“修复滞后于报告”的系统性节奏问题。
4. **今日新开的 3 条 runner Bug（#4719/#4720/#4721）** — 尚无 fix PR；其中 #4719 是对今日合并的 #4572 的回归审查发现，若不在下一周期处理，可能演变为新的长期积压。
5. **[PR #4718](https://github.com/nanocoai/nanoclaw/pull/4718) [OPEN]** — 首次参与的外部贡献，建议尽早给出评审反馈以保留贡献意愿。

---

**健康度小结**：合并吞吐强（35 条 PR 闭环）、有明确核心维护者持续投入，稳定性债正在被系统清理；风险点在于 runner 层的投递时序缺陷呈“修一个、冒三个”的态势，且 10 月/11 月的 PR 评审周期长达 2 个月，外部贡献者 PR 响应偏慢。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# NullClaw 项目动态日报
**日期：2026-12-21**

---

## 1. 今日速览

今日 NullClaw 仓库无任何 Issues 活动（新开/活跃 0，已关闭 0），也无新版本发布，社区讨论面处于静默状态。活跃度主要来自 Pull Request 侧：2 条待合并 PR 中有更新，其中 1 条为当日新提交的功能性改动（Context.dev Web 搜索提供方），1 条为 Dependabot 维护性依赖升级。总体评估：**低活跃、无风险**——代码库健康度稳定，没有 Bug 报告或回归问题；但 Issues 侧连续零流量意味着用户反馈渠道今日无新增输入，项目驱动力目前主要依赖贡献者主动提交。

---

## 2. 版本发布

今日无新版本发布，无破坏性变更或迁移注意事项需要说明。

---

## 3. 项目进展

今日**无已合并/已关闭的 PR**，项目功能面未发生实质性推进。两条 PR 均处于 `OPEN` 状态：

- **PR #1106** — *Add opt-in Context.dev web search provider*（作者 Atharvsinh-codez，创建/更新均为 2026-12-21）
  https://github.com/nullclaw/nullclaw/pull/1106
  新增可选的 Context.dev 网页搜索提供方，用户无需 API Key 或自建搜索实例即可启用。配置方式为将 `http_request.search_provider` 设为 `contextdev`；默认的 `auto` 搜索链保持不变。该 PR 使用 NullClaw 既有机制实现（摘要在此处截断）。这是今日唯一具备产品意义的新增功能提案，属于**扩展搜索后端的可选项**，未改变默认行为，因此兼容性风险低。

- **PR #1099** — *ci(deps): bump alpine from 3.24 to 3.25 in the docker-images group*（作者 dependabot[bot]，创建 2026-12-14，更新 2026-12-21）
  https://github.com/nullclaw/nullclaw/pull/1099
  Docker 镜像组中的 `alpine` 基础镜像由 3.24 升级至 3.25。属于自动化依赖维护，更新于今日发生，已悬挂 7 天仍待合并。

**净推进量：0（无合并）。** 今日项目向前迈进的幅度取决于上述两条 PR 后续是否被审阅与合并；若 PR #1106 落地，将直接拓宽用户无密钥使用 Web 搜索的路径。

---

## 4. 社区热点

今日 Issues 数量为 0，无评论类热点可分析。PR 侧的评论数与点赞数据均无有效记录（评论字段为 `undefined`，👍 均为 0），因此**不存在可量化的社区热度条目**。

从内容性质看，最值得关注的是 PR #1106（https://github.com/nullclaw/nullclaw/pull/1106）。其背后的诉求可读为：**降低自托管与搜索接入的门槛**——免除 API Key 申请与自建搜索实例的运维成本，同时通过"opt-in + 默认 `auto` 链不变"的设计，把选择权留给用户而非强加默认变更。这是维护者审阅时应重点评估的方向性信号，但需注意该推断来自 PR 摘要而非用户讨论，缺乏评论数据支撑。

---

## 5. Bug 与稳定性

今日**无 Bug、崩溃或回归问题报告**（Issues 更新 0 条，无相关 PR 摘要）。按严重程度排列：无条目可列。

稳定性相关的唯一间接信息是 PR #1099 的 Alpine 基础镜像升级（https://github.com/nullclaw/nullclaw/pull/1099）。该变更属于运行时依赖更新，理论上可能影响 Docker 镜像构建与运行时兼容性；PR 摘要中包含 Dependabot compatibility score 徽章引用，但具体分值在提供的数据中已被截断，无法确认兼容性评级。建议合并前完成 CI 验证。

---

## 6. 功能请求与路线图信号

今日 Issues 侧无用户提出的功能需求（0 条）。唯一的路线图信号来自贡献者自发提交的 PR：

- **Context.dev Web 搜索提供方（PR #1106）** — https://github.com/nullclaw/nullclaw/pull/1106
  若被合并，将作为 Web 搜索任务的可选后端进入下一版本，与现有提供方并列，通过 `http_request.search_provider=contextdev` 显式开启。由于其默认路径未变，纳入下一版本的技术阻力较小，主要取决于维护者的提供方准入策略（无密钥第三方搜索服务的依赖与质量取舍）。

除此之外，数据中不存在其他可判断为"可能纳入下一版本"的需求项。

---

## 7. 用户反馈摘要

今日 Issues 评论为 0，**无可提炼的真实用户痛点、使用场景、满意或不满意反馈**。

需明确说明：本轮数据中不存在任何用户评论样本，因此本节无法提供反馈归纳。若需跟踪用户满意度，建议在后续日报中提供 Issues 评论正文或新增 Issue 的完整描述；仅凭当前数据不足以推断用户声音。

---

## 8. 待处理积压

基于所提供数据，可识别的等待审阅条目如下（均为 OPEN 状态、无合并动作）：

- **PR #1099** — Alpine 3.24 → 3.25 依赖升级（dependabot）
  https://github.com/nullclaw/nullclaw/pull/1099
  创建于 2026-12-14，至 2026-12-21 已悬挂**7 天**仍待合并。这是最明确的积压信号：自动化依赖 PR 长期未处理会累积镜像安全与维护债务。建议维护者优先排期，核验 CI 与兼容性评分后合并或关闭。

- **PR #1106** — Context.dev 搜索提供方
  https://github.com/nullclaw/nullclaw/pull/1106
  创建与更新均为 2026-12-21，**尚未构成积压**，属于当日新提交，处于正常待审阅周期内。建议安排设计评审并请求完整 PR 描述（现有摘要存在截断）。

其余长期未响应的重要 Issue：**数据中无记录**（今日 Issues 总数为 0，且未提供历史未关闭 Issue 列表），无法识别。为保持项目健康度可见性，建议后续数据中补充长期 OPEN 的 Issue 清单。

---

### 数据局限提示

本期日报中 PR 评论数、点赞数、兼容性评分等字段在源数据中为 `undefined`/截断状态；Issues 总数为 0 意味着第 4、5、6、7、8 节中涉及用户侧的分析均无样本支撑。以上结论严格限定于所提供的 2 条 PR 摘要内，未做外部补充。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw 项目动态日报（2026-12-21）

## 1. 今日速览

今日 IronClaw 项目整体处于**低活跃状态**：过去 24 小时内仅新增 1 条 Issue（#8182），**无任何 PR 更新、无新版本发布**。项目今日的所有活动都集中于一条面向扩展系统的功能请求，且尚无评论或表态。从社区互动角度看，该 Issue 暂未形成讨论热度。项目健康度方面，无新增 Bug 或回归报告，稳定性信号良好，但当日缺少代码侧推进与版本交付。

---

## 2. 版本发布

今日无新版本发布，无 Releases 记录。

---

## 3. 项目进展

今日无 PR 更新（无待合并、无合并/关闭），项目代码侧今日**无可见推进**。

> 说明：本日数据中 PR 维度为空，无法评估功能迭代或缺陷修复的进展量。

---

## 4. 社区热点

今日唯一活跃条目即为社区热点：

- **[#8182] feat(extensions): add optional native Context.dev search with a user-provided API key**
  - 作者：MENGUEDAVIS ｜ 创建/更新：2026-12-21 ｜ 评论：0 ｜ 👍：0
  - 链接：nearai/ironclaw Issue #8182
  - 状态：OPEN

**背后的诉求分析（基于摘要内容）：**
- 当前已有 Context.dev 账户的用户**只能通过单独的 MCP server** 来使用相关能力。
- 请求方希望增加一个**原生（native）搜索工具**，使宿主（host）能够统一处理**审批（approval）与密钥注入（key injection）**。
- 明确限定场景：针对**只需要公开网页搜索**的团队。
- 同时要求**保持现有 Exa 能力不变**（"keeping Exa available as it is today"）。

即：诉求核心是**降低集成成本 + 由宿主统一托管凭证**，而非替代现有搜索后端。

> 注：该 Issue 评论数与 👍 数均为 0，尚未形成社区共识或讨论。

---

## 5. Bug 与稳定性

今日**无 Bug、崩溃或回归问题报告**。无相关 fix PR。

（本条为基于当日数据的事实陈述，不代表项目整体不存在历史遗留缺陷。）

---

## 6. 功能请求与路线图信号

今日唯一功能请求：

- **[#8182] 原生 Context.dev 搜索工具（可选、用户自带 API key）**

**纳入下一版本的可能性评估（仅基于当日可见数据）：**
- 该请求被提交为 `feat(extensions)` 范围，属于扩展系统能力，与现有 MCP server 路径形成互补而非冲突。
- 摘要中体现出较强的**向后兼容设计意图**（保留 Exa 现有行为），这类设计通常降低合入阻力。
- **但风险信号明确**：当日**无任何关联 PR**，Issue 评论数 0、👍 0，未见维护者响应或社区附议。因此目前**缺乏可判断纳入版本的具体证据**，仅可作为路线图候选需求记录。

---

## 7. 用户反馈摘要

今日 Issue 列表共 1 条，**评论数为 0**，因此无来自评论区的真实用户反馈可提炼。

从该 Issue 正文摘要中可间接识别的使用场景与诉求（作者陈述，非多人反馈）：
- **痛点**：已有 Context.dev 账户却必须额外部署独立 MCP server，集成路径偏重。
- **场景**：团队仅需要公开网页搜索能力，不希望引入完整 MCP 依赖。
- **期望**：由 IronClaw 宿主侧统一承担审批与密钥注入，用户仅提供 API key。
- **隐含的满意项**：明确要求"Exa 保持现状"，反映出对现有 Exa 集成体验的保留意愿。

> 今日无用户不满意或抱怨类反馈记录。

---

## 8. 待处理积压

今日数据中**无长期未响应的重要 Issue 或 PR**记录（唯一可见条目 #8182 为当日新建，尚不构成积压）。

**提醒维护者关注**：
- Issue #8182（nearai/ironclaw Issue #8182）创建于当日且评论为 0，尚无维护者回应。若认可该需求方向，建议尽早给出初步反馈以确认扩展 API 设计口径。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报（2026-12-21）

## 1. 今日速览

今天项目出现了很高的合并活跃度：过去 24 小时内共有 14 条 PR 更新，其中 13 条已合并或关闭，仅 1 条仍待合并（#3492 为依赖升级）。相比之下，Issues 侧只有 1 条关闭记录（#3419），且没有新开的 Issue，整体呈现“代码侧集中推进、社区侧偏静默”的态势。合并内容高度集中在 DSH 会话稳定性（#3483、#3487、#3490、#3493、#3484）、远程同步与轮询调度（#3482、#3495）以及移动端（#3494、#3491、#3485、#3489），说明团队本轮的工作重点是在会话状态一致性和多端体验上做加固。综合活跃度评估：**高**，但 PR 作者高度集中于少数几位维护者（fisherdaddy 独占 8 条），社区的参与和外部贡献仍然偏低。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日 13 条 PR 已合并或关闭，可以归纳为四条主线：

**（1）DSH 桌面会话的恢复能力（核心工作线，5 条）**
- [#3483](https://github.com/netease-youdao/LobsterAI/pull/3483) — 把“卡住的桌面 steer（用户引导指令）”恢复成可编辑的未发送草稿：当 DSH turn 失败或中断、队列中仍有 `next-step` steer 时，这些内容此前可能让会话滞留，或在空闲 Host 释放 inbox 时丢失。
- [#3487](https://github.com/netease-youdao/LobsterAI/pull/3487) — 修复停止时回退的未消费输入的问题：`returnClaims()` 将未消费的 `next-turn` claim 插回 inbox 后仍标记 `hasActiveRun: true`，从而阻止了后续流程。
- [#3490](https://github.com/netease-youdao/LobsterAI/pull/3490) — 收到延迟的子任务回复后，桌面会话长期停在“执行结果尚待确认”；升级后，它会复用现有 SQLite 记录，并在 Host 就绪时自动核对；对于无法确定归属的情况，则按已中断处理，以避免误删会话。
- [#3493](https://github.com/netease-youdao/LobsterAI/pull/3493) — 在 `cordis.patch.yml` 中为两条 compaction 服务行显式设置 `maxTokens: 65536` 和 `headroomTokens: 8192`，防止 DSH 从压缩预留量误推出 8K 的摘要输出上限。
- [#3484](https://github.com/netease-youdao/LobsterAI/pull/3484) — 把 plan 路由下 DeepSeek Flash（`deepseek-flash`、`deepseek-flash-youdaoinner`、`deepseek-v4-flash`）的图片 resize 边长上限设为 4096px。

**（2）远程与实时通道（2 条）**
- [#3495](https://github.com/netease-youdao/LobsterAI/pull/3495) — 优化可用性调度：在 control、live、history 三条通道之间共享协作式让出预算（yield budget）和只读候选页，按 live 提示优先调度会话，并跳过没有变化的空间空闲扫描与会话清理。
- [#3482](https://github.com/netease-youdao/LobsterAI/pull/3482) — 修复服务端返回 `409 / 47003 / LIVE_RUN_FACT_REQUIRED` 时，实时消息无法投递的问题：发布器已重新入队，但 `facts()` 命中同一缓存哈希，判断没有变化，导致所需事实未被重新发布。

**（3）移动端（3 条）**
- [#3494](https://github.com/netease-youdao/LobsterAI/pull/3494) — 在 iOS 与 Android 上新增原生推广位、独立试用页与账号级周期价格展示，并让 StoreKit 结账以 offer 资格为前置条件；常规付费方案选择器与试用保持分离。
- [#3491](https://github.com/netease-youdao/LobsterAI/pull/3491) — 改善鸿蒙的会话滚动、进度状态、生成图片展示、附件预览、深色模式图标与遮罩对比度，并增加联想 Android 分发路由、移除 Apple 发票指引。
- [#3485](https://github.com/netease-youdao/LobsterAI/pull/3485) — 同步 iOS Xcode 工程引用与公共构建设置，使其与公共 CocoaPods workspace 对齐。
- [#3489](https://github.com/netease-youdao/LobsterAI/pull/3489) — 已关闭，但 PR 摘要仍为模板占位内容，无法判断实际改动。

**（4）工作区与模型选择器（2 条）**
- [#3486](https://github.com/netease-youdao/LobsterAI/pull/3486) — 在 `artifactWorkspace.ts` 中按 scope 严格解析 IPC 目标：Home scope 下发显式 `cwd`（剥离 `__home__` UI 作用域），并拒绝空工作目录；同时本地化目录错误提示。
- [#3488](https://github.com/netease-youdao/LobsterAI/pull/3488) — `ModelSelector` 按 provider 对自定义模型与插件模型分组，提供吸顶可折叠分组头、provider 图标、模型数量徽标与每个自定义槽位确定性的强调色，并通过 `providerHost` 消歧同名模型。

**整体推进程度**：本轮没有新增用户可见的顶层功能，主要是**会话状态一致性修复和移动端商业化与体验优化**。其中 DSH 侧 5 个修复相互关联，指向同一类问题——桌面会话在中断、失败或空闲回收时，输入和回执归属不确定，导致会话长时间无法恢复或内容丢失。这条主线今日基本收尾。

## 4. 社区热点

今日的社区互动很少，没有讨论活跃的话题：

- [Issue #3419 “不支持opencode”](https://github.com/netease-youdao/LobsterAI/issues/3419)（已关闭，2 条评论，0 个赞，创建于 2026-12-15，更新于 2026-12-21）——这是今日唯一产生评论的条目，也是唯一有社区发声的入口。用户报告无法连接 opencode，并明确对比“dsh 官方可以”。这条 Issue 从创建到关闭历时 6 天，用户诉求很明确：**客户端对同类工具的接入兼容性不如官方入口**。由于该 Issue 已关闭，维护者应确认它是因为“不支持”被判定为非缺陷，还是已经另有实现路径。
- 今日所有 PR 的评论数与点赞数均为 0（数据中评论字段为 `undefined`），说明代码变更基本由内部闭环完成，外部没有参与评审讨论。

## 5. Bug 与稳定性

按影响范围从高到低排列，今日报告的稳定性问题如下，且**全部已有 fix PR 并已合并或关闭**：

| 严重度 | 问题 | 修复 |
|---|---|---|
| 高 | 桌面会话收到延迟子任务回复后，长期停留在“原任务执行结果尚待确认” | [#3490](https://github.com/netease-youdao/LobsterAI/pull/3490) 已关闭；通过复用 SQLite 记录，在 Host 就绪时自动核对；归属不确定时按已中断处理，并为活跃任务、待审批、证据不足场景保留保护 |
| 高 | DSH turn 失败或中断时，队列中的 `next-step` steer 可能滞留会话，或在空闲 Host 释放 inbox 时丢失 | [#3483](https://github.com/netease-youdao/LobsterAI/pull/3483) 已关闭；已证明未被消费的桌面 steer 会恢复为可编辑草稿 |
| 高 | 实时消息无法投递：服务端回报 `409 / 47003 / LIVE_RUN_FACT_REQUIRED`，但桌面端认为该 run 已同步 | [#3482](https://github.com/netease-youdao/LobsterAI/pull/3482) 已关闭；修复根因是 `facts()` 命中缓存哈希后判为无变化 |
| 中 | 停止运行时，回退的未消费输入使 turn 仍上报 `hasActiveRun: true`，从而阻止后续流程 | [#3487](https://github.com/netease-youdao/LobsterAI/pull/3487) 已关闭 |
| 中 | compaction 摘要被误推导出 8K 输出上限（源于压力预留量），导致摘要被截断 | [#3493](https://github.com/netease-youdao/LobsterAI/pull/3493) 已关闭；现在显式声明 `maxTokens: 65536` |
| 中 | 实时通道轮询效率：空闲扫描与无变化会话清理重复执行，调度未按 live 提示优先 | [#3495](https://github.com/netease-youdao/LobsterAI/pull/3495) 已关闭；属于性能优化 |
| 中 | 工作区 IPC 目标未严格按 scope 解析，`__home__` UI 作用域可能透传，空工作目录未被拒绝 | [#3486](https://github.com/netease-youdao/LobsterAI/pull/3486) 已关闭 |
| 低 | plan 路由 DeepSeek Flash 图片尺寸上限未受控 | [#3484](https://github.com/netease-youdao/LobsterAI/pull/3484) 已关闭；上限为 4096px |
| 低 | 鸿蒙会话滚动、进度状态、附件预览、深色模式图标与遮罩对比度异常；iOS Xcode 工程设置与公共 workspace 不一致 | [#3491](https://github.com/netease-youdao/LobsterAI/pull/3491)、[#3485](https://github.com/netease-youdao/LobsterAI/pull/3485) 均已关闭 |

值得注意的是，DSH 的三个高危修复（#3483、#3487、#3490）都属于“会话在网络或进程中途中断后无法自愈”这一类问题，说明这条恢复路径此前缺少系统校验；修复后，三者共享“核实归属后才清理，否则保守保留”的策略。建议后续为这条路径补回归测试。

## 6. 功能请求与路线图信号

今日没有新开的 Issue 功能请求，唯一可见的用户侧信号来自 Issue #3419：

- **工具连接兼容性（opencode）**：用户明确要求支持 opencode 连接，并以“dsh 官方可以”作为参照。[#3419](https://github.com/netease-youdao/LobsterAI/issues/3419) 已 CLOSED，但数据中没有 closure reason 或评论内容；结合当天多条 `fix(dsh)` 合并，这个需求可能与 DSH 接入层相关。若维护者判断它属于可排期范围，这是本期最可能被纳入后续版本的用户侧需求。
- 从已合并 PR 反推的路线图走向：**移动端商业化与支付已经落地，包括试用页、推广位、周期价格和 StoreKit 资格校验**（[#3494](https://github.com/netease-youdao/LobsterAI/pull/3494)）；**模型选择器的 provider 分组与同名消歧**（[#3488](https://github.com/netease-youdao/LobsterAI/pull/3488)）指向自定义和插件模型数量增长后的可用性需求，暗示后续会继续扩展自定义模型生态；**iOS 定时任务分支**（[#3489](https://github.com/netease-youdao/LobsterAI/pull/3489) 标题含 `Feat/ios cron`）虽然已关闭，但分支命名显示 iOS 端 cron 能力正在推进，其摘要为模板占位，具体状态无法确认。

## 7. 用户反馈摘要

今日可提炼的真实用户反馈非常有限（仅 1 条 Issue、2 条评论），因此不做过度推断：

- **痛点**：外部工具接入不兼容。用户 transtone 反馈 LobsterAI 无法连接 opencode，具体表现为“不支持 opencode 连接”，但它同时具备可对照的同类实现（dsh 官方可用）。这类反馈的典型模式是：用户已经形成既有工作流，迁移到本项目时卡在接入层，与核心功能是否好用无关。
- **使用场景**：用户有接入第三方工具或 agent 运行时的需求，并期望客户端的接入覆盖面至少与同类产品持平。
- **满意或不满**：该 Issue 仅 0 个赞、2 条评论，说明约束它的主要是单个用户的阻塞问题，并未形成群体性抱怨。今日没有从评论区提炼出关于性能、界面、价格或订阅的正面或负面评价。

## 8. 待处理积压

- **[PR #3492](https://github.com/netease-youdao/LobsterAI/pull/3492)（OPEN，作者 dependabot[bot]）** — `ci: bump trufflesecurity/trufflehog from 3.88.30 to 3.100.2`，这是今日唯一仍待合并的 PR。这是一次**跨度较大的依赖升级，从 3.88.30 到 3.100.2**，release notes 内容较长，属于安全扫描类 CI 工具。建议维护者尽快评审：既避免长期挂起形成依赖债，也要确认版本跨越没有破坏 CI 检测行为。
- **[Issue #3419](https://github.com/netease-youdao/LobsterAI/issues/3419)** — 该 Issue 从 2026-12-15 创建到 2026-12-21 关闭，历时 6 天，无赞。若关闭原因是“不支持”，建议维护者确认：是否已在文档或 FAQ 中说明 opencode 的支持边界，避免后续重复提问；如果它实际具备可支持性，则应转为功能请求并跟踪。
- **[PR #3489](https://github.com/netease-youdao/LobsterAI/pull/3489)** — 已关闭但摘要完全为模板占位（作者 liugang519）。建议补全该分支（`Feat/ios cron`）的最终处置说明，否则这条 iOS 定时任务能力的进展将对后续查看仓库的人不可见。
- 长期未响应的重要 Issue/PR：今日数据中未提供创建时间较久的未关闭条目，**无法从现有材料判断**是否存在此类积压；维持者需另行核对仓库的 open 列表。

**健康度小结**：合并量高、高危缺陷全部当日闭环，健康度良好；需要关注的三点是 PR 作者集中度过高、社区外部参与近乎为零（今日 Issues 新开 0 条、外部评论 0 条），以及 1 条跨大版本的依赖升级 PR 等待处理。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报（2026-12-21）

## 1. 今日速览

- 今日无新版本发布；Issues 更新 3 条（2 新开/活跃，1 关闭），PR 更新 9 条（6 待合并，3 已合并/关闭），项目活跃度中等偏高，主要集中在功能开发与 Bug 修复两条线。
- 研发推进明显：3 个 PR 合并/关闭，包括多平台会员与 ACP 编码智能体支持（#1416）、iOS 端 DigitalOcean 引导流程修复（#1412）以及聊天输入框附件预览渲染修复（#1419）。
- 继续在途的功能开发涵盖工具上下文隔离（#1417）、文件权限保留（#1415）、对话/记忆导入（#1418）、瑞典语本地化（#1421）和 CI 构建缓存（#1422）。
- 社区关注点转向安全议题：一条指向“占位型 PyPI 包名”的 Issue 被重复提交（#1413 仍开放，#1414 已关闭），需维护者统一处理与沟通。
- 整体健康度良好：修复 PR 响应及时，但 6 个待合并 PR 积压，且当日 Issues 与 PR 评论数普遍为 0，社区互动偏弱。

## 2. 版本发布

今日无新版本发布，无发布说明、破坏性变更或迁移注意事项可报告。

## 3. 项目进展（今日合并/关闭的 PR）

| PR | 状态 | 内容摘要 | 链接 |
|---|---|---|---|
| #1416 | CLOSED | 让 iPhone 端使用 **memberships**（ChatGPT、Claude、Copilot、Gemini 订阅）以及**任意 ACP 编码智能体**；此前 iOS Model Providers 仅是 4 个 API-key 提供者的硬编码选择器 | [PR #1416](https://github.com/moltis-org/moltis/pull/1416) |
| #1412 | CLOSED | 将 iOS 端 DigitalOcean 引导保留在应用内，并在配对/恢复部署后自动打开 Security & Passkey；新建 droplet 上提供专用 WebAuthn 页面；同时修复中断保存的恢复 | [PR #1412](https://github.com/moltis-org/moltis/pull/1412) |
| #1419 | CLOSED | 将待发送附件的预览条（`.media-preview-strip`）从聊天网格中的整行横条改为插入 `.chat-composer` 内部，并调整其 CSS | [PR #1419](https://github.com/moltis-org/moltis/pull/1419) |

推进总结：本日合并/关闭工作集中在 **客户端覆盖面**（iOS 端从 API-key 提供者扩展到订阅制会员与 ACP 智能体）、**移动端上手体验与安全性**（DigitalOcean 引导 + WebAuthn）以及**聊天输入体验**（附件预览位置修正）。这三项均为用户可感知的体验提升，属于产品向前迈进的实质进展，而非纯内部重构。

## 4. 社区热点

- 数据说明：本日 3 条 Issues 与 9 条 PR 的评论数均为 0（PR 评论字段显示 undefined），👍 数均为 0，**不存在严格意义上的高互动讨论**。以下为按提交密度与议题重要度推荐的关注焦点：
  - **安全类议题（两条重复提交）**：[Issue #1413](https://github.com/moltis-org/moltis/issues/1413)（OPEN）、[Issue #1414](https://github.com/moltis-org/moltis/issues/1414)（CLOSED），作者均为 sga95。内容指向内置 skills 中一行 `pip install <name>`，其 PyPI 名称并不属于该工具，被描述为“隔离的占位包名”，并提示在 2026-06-24 至 2026-07-24 期间存在相关异常（摘要截断）。诉求：删除或修正该安装指引，避免用户安装到不属于该工具名的包。
  - **平台能力扩展 PR**：[PR #1416](https://github.com/moltis-org/moltis/pull/1416) 虽已关闭，但其“iPhone 支持订阅制会员与任意 ACP 智能体”的定位是当日影响面最大的变更，代表 iOS 端能力对齐桌面端的方向。
  - **大范围跨端的导入能力**：[PR #1418](https://github.com/moltis-org/moltis/pull/1418) 将 Codex、Claude Code、Hermes、OpenClaw 的会话导入常规 session 列表，并支持 gateway 上的标准化 JSONL 导出；这是“降低迁移成本”的高价值提案，值得优先评审。

## 5. Bug 与稳定性

按严重程度排列：

1. **高 — 安装指引指向非自有 PyPI 包名（潜在供应链风险）**
   - [Issue #1413](https://github.com/moltis-org/moltis/issues/1413)（OPEN）与 [Issue #1414](https://github.com/moltis-org/moltis/issues/1414)（CLOSED）：内置 skills 中的 `pip install <name>` 与实际工具不匹配，报告者明确建议“请勿运行”。
   - 状态：**尚无对应 fix PR**。建议维护者确认重复提交的关系，并评估是否为文档/技能内容修正即可解决。

2. **中 — 运行时 `tool_context` 元数据泄漏至模型可见参数**
   - [PR #1417](https://github.com/moltis-org/moltis/pull/1417)（OPEN，作者 kodespire）修复 **#1410**：将运行时注入的 `tool_context` 元数据（`_accept_language`、`_channel`、`_conn_id`、`_session_key`、`_trace_correlation_key`、`_working_dir`、`_spawn_depth`）从模型可见的工具参数、runner 事件与历史中隔离。
   - 状态：**已有 fix PR，待合并**。属于信息隔离与调用历史清洁性问题。

3. **中 — 文件编辑静默降级权限**
   - [PR #1415](https://github.com/moltis-org/moltis/pull/1415)（OPEN，作者 kodespire）修复 **#1395**：`Edit`、`MultiEdit`、`Write` 及沙箱写入路径会将既有 普通文件权限（如 `0644`、`0755`、`0640`）静默降为 `0600`。
   - 状态：**已有 fix PR，待合并**。影响可执行脚本与共享文件的可用性。

4. **中 — CI 冷构建拖慢主分支到 beta 的发布链路**
   - [PR #1422](https://github.com/moltis-org/moltis/pull/1422)（OPEN，作者 penso）：一次 main 推送从 commit 到 beta 耗时约 **3 小时 53 分钟**（run 50751323613）。原因是 `Rust CI (Clippy)` 与 `Rust CI (Test)` 从自托管迁移后失去 warm `target/`，以及 beta 打包启动过晚。
   - 状态：**已有 fix PR，待合并**。属工程效率/发布及时性问题，非用户面 Bug。

5. **低 — 附件预览渲染位置问题**
   - [PR #1419](https://github.com/moltis-org/moltis/pull/1419)（已关闭）修正附件预览条位于输入框之外的布局问题，属 UI 缺陷，已处理。

## 6. 功能请求与路线图信号

- **会话时间线细分（新 Feature Issue）**：[Issue #1420](https://github.com/moltis-org/moltis/issues/1420)（OPEN，作者 madiajijah11）请求为会话时间线详情按类别分组，并支持聊天活动折叠。提案者已通过 enhancement 标签检索确认此前无同类请求。该需求与当前 web/桌面 UI 演进方向一致，但**尚无对应 PR**，短期内更可能进入待排期队列而非下一版本。
- **可选 Context 网页搜索提供者**：[PR #1358](https://github.com/moltis-org/moltis/pull/1358)（OPEN，作者 mrmps，创建 2026-12-10，今日仍有更新）为现有 `web_search` 增加可选 `provider = "context"`，采用与查询相关的 Highlights 并复用既有结果结构；Brave 仍为默认，不新增依赖；使用 `CONTEXT_DEV_API_KEY`（后续细节截断）。**纳入下一版本可能性较高**，因改动可选、零新依赖。
- **跨助手会话与可选记忆导入**：[PR #1418](https://github.com/moltis-org/moltis/pull/1418)（OPEN，作者 penso）支持从 web setup、Settings、本地桌面 setup 或 iOS Home 导入 Codex、Claude Code、Hermes、OpenClaw 对话，并支持 gateway 上的标准化 JSONL 导出。该能力是“降低切换成本”的关键，**是下一版本最具战略价值的候选之一**。
- **国际化扩展**：[PR #1421](https://github.com/moltis-org/moltis/pull/1421)（OPEN，作者 0xNorin）为 Web UI 与 macOS 应用新增完整瑞典语（`sv`）本地化，沿用 PR #339（`zh-TW`）的结构，Web UI 覆盖 **1,682 / 1,682 keys（100%）**。属于低风险扩展，评审通过后可随任一版本发布。
- **已关闭但方向性明确的平台能力**：参见上文 #1416，iOS 端订阅制会员 + ACP 智能体支持代表了客户端能力对齐的整体方向。

## 7. 用户反馈摘要

- 本日 Issues 评论数为 0，**无法从评论中提炼用户痛点**，仅能从 Issue 正文获得两点由 contributor 直接提出的关切：
  1. **对安装指引的信任危机（sga95）**：贡献者以“感谢这个项目”开头，随即警告内置 skills 的 `pip install` 一行指向不匹配的包名，并明确“请勿运行”。这反映出用户对**文档/技能示例的可信度**高度敏感，尤其是涉及第三方包安装的部分。
  2. **对聊天活动可视化的组织需求（madiajijah11）**：用户希望会话时间线按类别分组并可折叠，暗示当前长会话的活动详情信息密度过高、难以浏览。
- 未出现明确的不满表达或满意的正面反馈内容。建议维护者主动在两条安全 Issue 下回复处置结论，以弥补当前零互动的沟通缺口。

## 8. 待处理积压（建议维护者关注）

- **[PR #1358](https://github.com/moltis-org/moltis/pull/1358)**（OPEN，作者 mrmps）：创建于 **2026-12-10**，距今已 11 天，今日仍有更新，为今日最“老化”的开放 PR。内容为可选 web search provider，评审阻力应较低，建议尽快给出 review 结论，避免贡献者流失。
- **[Issue #1413](https://github.com/moltis-org/moltis/issues/1413) / [Issue #1414](https://github.com/moltis-org/moltis/issues/1414)**：同一问题被重复提交且一开一关、均无评论。建议维护者公开回应处理决定（是否已修正、是否接受该修复语义），否则重复提交可能继续。
- **两条同日 issue 引用但当日无对应 PR 的缺陷**：#1410（`tool_context` 隔离，已由 #1417 承接，#1417 待合并）与 #1395（权限降级，已由 #1415 承接，#1415 待合并）。两者 fix PR 均处于 OPEN 状态，是当前待合并积压中优先级最高的部分。
- **6 个待合并 PR 中，有 4 个创建于 2026-12-20/21**（#1415、#1417、#1418、#1421、#1422），另有 #1358 属较长期未决。建议按“安全性 > 数据完整性 > 体验 > 工程效率”的顺序安排评审。

---

**数据说明**：本报告全部信息来源于提供的 Moltis（github.com/moltis-org/moltis）GitHub 数据；PR 评论字段显示为 `undefined`，故未作评论量推断。Issue/PR 摘要多处被原始数据截断，涉及截断处的结论均以“待确认/摘要未给出”方式表述。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报 · 2026-12-21

## 1. 今日速览

过去 24 小时项目保持高强度活跃：Issue 更新 31 条（新开/活跃 27、关闭 4），PR 更新 50 条（待合并 29、已合并/关闭 21），无新版本发布。当前无新 release，说明团队仍处于 2.3.x 的稳定期修复窗口，重心从"发新功能"转向"收敛缺陷与打磨体验"。关单节奏集中于历史积压的 `video_memory` / `json_pointer` / 结构化解码类小 PR（全部来自同一贡献者的 8 个 size/XS–S 修复），显示维护者正在批量清理长期挂起的修补。活跃度评估：**高**（近 3 倍于日常水平的 PR 流动 + 关键长线 Issue 持续有评论），但**风险集中**——上下文无界增长、MCP 连接自愈、远程访问/移动端 Relay 三类基础设施级缺陷均处于 OPEN 且无对应 fix PR，是当前健康度的主要隐患。

## 2. 版本发布

今日无新版本发布，无破坏性变更与迁移注意事项需要披露。

## 3. 项目进展

今日已合并/关闭的 PR 共 21 条，可辨识的主要内容如下（多为修复类小改动，无大型功能落地）：

- **结构化输出 / JSON 解析鲁棒性批量修复（已关闭，来自贡献者 passionworkeer 的系列）**
  - PR #8905：JSON Pointer 严格按 RFC 6901 校验数组下标 token，防止写入错误元素
  - PR #8907：`_first_text_in_list` 跳过空文本块，避免结构化响应取到空串
  - PR #8909：`as_list` 丢弃 null 项而非字符串化为 `'None"`
  - PR #8911：`_schema_permits_string` 补齐 `allOf` 分支
  - PR #8915：`_find_balanced_json` 校验候选 JSON 平衡与有效性
  - PR #8917：`extract_json` 扫描最长有效 JSON 片段
  - PR #8932：`plan_segments` 折叠短尾段时遵守 `max_scene_sec`
  - PR #8933：`merged_graph_payload` 主题强制转 str 并防 null
  这些改动集中在 `qwenpaw-creator` 插件与 `tool_call_coerce` / `model_response` 等共性模块，整体提升"LLM 输出脏数据"场景下的稳定性，属于质变式加固而非单点修补。
- **Issue 关闭（可作为已修复信号）**
  - #9219（CLOSED）：SDK channel WebSocket 升级时 worker 与 Uvicorn 同时返回 `Date` 头导致 HTTP 500——双工作区 SDK 测试在 WebSocket 升级环节的阻塞已解除。
  - #9102（CLOSED）：`runner_process` 插件 worker 无可用日志、stderr 非 ASCII 文本转发出错——通道插件排障能力恢复。
  - #9336（CLOSED）：2.3.1 在 macOS exFAT 外置盘上报 `attempt to write a readonly database` 导致工作区无法启动的回归问题已关闭。

**前进幅度评估**：今日以"清理历史欠账 + 加固解析管线"为主，未推进主线特性；#9286（统一会话消息/steering/执行控制，size/XXXL）仍在 WIP 状态，是唯一显著的功能性推进，但尚未合并。

## 4. 社区热点

按评论数与反应数排序：

1. **Issue #9295**（9 条评论，讨论最活跃）— Compact 触发在 CJK 密集上下文中计数偏低，叠加三个上下文记账缺陷，官方部署实测 42 条消息累积 **349 万 prompt tokens**（当时模型窗口 262K 的 13 倍），连续 68 次请求失败、首 token 120s 超时。作者明确指出 v2.3.0.post1 已含 #7965 媒体回收修复但仍无界增长。**诉求**：compact 触发判据必须对不同语言/字符集成本有正确估计，且回收逻辑不能完全依赖触发判据。
2. **Issue #9328**（3 条评论）— ChatGPT 订阅 provider 每次请求 `cached_tokens = 0`，即便请求体逐字节一致；原因是未发送稳定 `session-id` header。**诉求**：缓存命中率是订阅用户最直接的体感成本，属于"低级但高价值"的接入层缺陷。
3. **Issue #9319 / #9310 / #9323**（各 3 条评论）— 分别为：升级 runtime 镜像重建 `workspace/plugin_runtime` 导致已装 PawApp 全部 `status=failed`；MCP stdio 驱动首连超时后永久失效、无自愈；技能目录（level-1 元数据）每轮全量注入、89 个技能约 22.6k 字符已超过全部工作区提示词之和。
4. **Issue #9362**（2 条评论，**👍 3，今日反应最高**）与 **#9366**（👍 1）— "添加到手机"移动 Web App 流程在两处独立失败：Platform 内嵌 Console 下 `_same_origin` 返回 403 "Invalid request origin"，以及 Relay WSS 握手认证通过后持续 503 UNAVAILABLE、Console 显示"本地节点离线"。**诉求**：远程访问是当前最阻碍用户上手的路径。
5. **PR #9286**（size/XXXL，WIP）— 统一 Console/通道/后台任务的会话消息、steering 与执行控制；为"agent 忙碌时新任务如何处置"提供单一决策点。这是今天体量最大、方向最主干的一笔推进。

## 5. Bug 与稳定性

按严重程度排列（均标注是否有 fix PR）：

**严重（数据/可用性阻断、无 fix PR）**
- **#9295** 上下文无界增长导致长会话完全不可用（349 万 tokens、68 次连续失败）。核心缺陷目前仅能通过 #7965 的媒体回收缓解，触发判据本身未修。**无 fix PR。**
- **#9362 / #9366** 移动端与远程访问双路失败（403 origin 校验 + Relay WSS 503）。考虑到 #9295 作者与多名用户都在 2.3.1 上复现，属于版本级阻断。**无 fix PR。**
- **#9319** runtime 镜像升级后 `workspace/plugin_runtime` 被重建，已安装 PawApp 因缺依赖批量 `status=failed`——升级路径的静默破坏，需要在升级流程中加入保留/迁移。**无 fix PR。**
- **#9310** MCP stdio 首连超时后永久禁用客户端，每次会话启动都有"上轮可用、本轮不注入"的随机缺工具。**有 fix PR：#9360**（保留 deadline，后台重试初始连接）。

**中（特定平台/环境，部分有 fix PR）**
- **#9368** 微信通道插件 0.1.2 遇 `errcode=-14` 会话超时后进入约 25 req/s 的轮询紧循环，刷爆日志且永不触发二维码重新认证。**无 fix PR。**
- **#9410** 创建 MCP 服务连接 GitHub 仓库全部报错：`503: MCP client 'GitHub' is saved but not active yet (status=inactive)`（今日新开）。**无 fix PR。**
- **#9335** Windows 上创建会话（含插件通过 `ChatManager.get_or_create_chat()` 派生子会话）概率性 `PermissionError(13)`；根因为工作区聊天元数据集中存单个 `chats.json`、写路径使用裸 `os.replace`。**无 fix PR。**
- **#9329** ChatGPT 订阅额度用尽时不触发模型 fallback，即使已启用且存在可用备选 provider。**无 fix PR。**
- **#9302** 旧数据迁移把保留期前的历史追加在近期轮次之后，控制台看似停在数周前（无数据丢失，属展示/排序错误）。**无 fix PR。**

**低（展示/体验，有 fix PR）**
- **#9321**（有 fix PR）：agent 从 `edit_file` 切换到 `run_tool_batch` 后文件卡从下一轮回复中消失；PR #9321 匹配批量步骤与内联动作并引导 shell 交付。
- **#9292**（有 fix PR）：备份列表显示 2 个 agent 但恢复只给 1 个；PR #9292 仅统计已归档工作区。

**已关闭（今日确认修复）**：#9219、#9102、#9336。

## 6. 功能请求与路线图信号

| 需求 | Issue / PR | 判断 |
|---|---|---|
| Context.dev 作为 `web_search` 可选 provider，按 agent 配置独立 API key | Issue #9408 + **PR #9409**（first-time-contributor, size/M，今日提交） | **最可能入选下一版本**：需求与实现同日出现，改动隔离（opt-in，默认仍用 AnySearch），风险低。 |
| 技能目录（level-1 元数据）预算统计与诊断、描述长度 lint、可选分级/按需加载（默认行为不变） | Issue #9323 | 信号强但无 PR。与 #9295 的上下文成本问题同源，若团队处理上下文治理，该 issue 很可能被一起拉入。 |
| 定时任务「目标会话 ID」下拉显示对话名称，并让真正的 `session_id` 可查看可复制 | Issue #9085 | 尚未实现，且与桌面端体验连贯性相关，属下一轮 UX 打磨候选。 |
| 为 shell 子进程注入每轮上下文环境变量（agent/session/user/channel） | Issue #9341 | 尚无 PR，更可能进入 #9286 的统一会话/执行控制主线。 |
| 节流 checkpoint 的 `git gc --auto`，避免大型 shadow 仓库打满主机 | Issue #9411（今日新开） | 性能防护类，成本低，入版概率中等。 |

## 7. 用户反馈摘要

- **长会话是最大痛点**：#9295 以详实的部署数据指出「compact 形同虚设」，用户并非要求删除早期消息，而是要求**触发判据与回收机制解耦**；中文/CJK 密集场景下计数偏差让整套防线失效。使用场景是交接型长会话（42 条消息即失控）。
- **升级体验不受信任**：从 #9336（2.3.1 在 exFAT 盘上从 2.3.0.post1 升级后全部工作区启动失败）到 #9319（镜像升级清掉 plugin_runtime、PawApp 集体 failed），两天内出现两起"升级即坏"的反馈，用户对发版稳定性表达明显不满，且都是升级前正常、升级后异常。
- **"能用但随机不可靠"的挫败感**：MCP 工具"上次会话有、这次没注入"（#9310）与 Windows 建会话概率性 PermissionError（#9335，"同样代码重试就成功"）说明用户在重复遇到非确定性故障，缺乏自愈能力。
- **成本与上下文纪律意识增强**：89 个启用技能、22.6k 字符目录超过全部工作区提示词之和（#9323），以及 ChatGPT 订阅 0% 缓存命中（#9328），反映重载用户开始逐项核算固定 token 开销——这部分用户往往是传播者，反馈质量最高。
- **移动端/远程访问期待落空**：#9362 与 #9366 显示认证能过、握手被拒，用户能拿到清晰的错误但无自助修复手段，Console 仅显示"本地节点离线"。建议在失败时给出可操作的诊断信息。
- **满意之处**：多个历史解析类缺陷（JSON/结构化输出/备份计数）在今日集中关闭，长期关注这些问题的贡献者（如 passionworkeer）反馈得到响应。

## 8. 待处理积压

- **Issue #9295**（创建 2026-12-15，持续 6 天，已明确推翻 5–7× 的旧结论）— 上下文记账三缺陷尚无任何 fix PR，是当前最高优先级的悬置项，建议指定 owner 并拆分三个子问题。
- **Issue #9267**（创建 2026-12-14）— harness 型 agent（Codex 后端）的模型为 agent 级配置，改一次影响所有会话；用户要求按 session 选择模型。已挂 7 天无实现。
- **Issue #9362 / #9366**（创建 2026-12-18 / 19）— 远程访问与移动端为两条独立链路同时受阻，涉及 origin 校验与 Relay 服务侧，可能需要 Platform 侧协同，建议明确归属方。
- **Issue #9267 之外的长期项**：Issue #9085（创建 12-06，定时任务目标会话 ID）已挂 15 天，改动面小、诉求明确，属低风险可快赢项。
- **PR #8434**（创建 2026-10-26，Fixes #4036，"Quick Add Model"按钮，Under Review, size/M）— 已接近两个月仍在 review 中，是队列里等待最久的用户可见功能；建议给出结论或明确阻塞原因。
- **PR #8804**（创建 2026-11-18，size/L，启动首回复性能优化：惰性导入 Anthropic/Gemini/Playwright 等）— 已悬置 33 天。该改动与 #9295 的长会话响应问题不同源但同属性能方向，建议评估是否与当前稳定性窗口合并推进。
- **PR #9286**（size/XXXL，WIP）— 涉及统一消息/steering/执行控制的超大重构，与 #9341 等需求直接相关；建议尽快拆分或给出合入计划，避免长期占用主干设计注意力。

---
*数据来源：CoPaw（github.com/agentscope-ai/CoPaw）过去 24 小时 GitHub Issue/PR 活动；Issue 与 PR 链接均取自供应数据中的编号与仓库路径。*

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

# ZeptoClaw 项目动态日报 — 2026-12-21

## 1. 今日速览

过去24小时内，ZeptoClaw 仓库仅记录到 1 条 Issue 更新事件（Issue #546 被关闭），PR 更新数为 0，新版本发布为 0。今日没有代码合入或功能推进，仓库表面活跃度处于极低水平。唯一事件来自一条跨度约 8 个月的历史 Issue #546 的关闭动作，属于收尾性清理而非新增推进。整体健康度信号：稳定但处于静默期，建议关注积压事项而非当日流量。

## 2. 版本发布

今日无新版本发布，无 Releases 记录。

## 3. 项目进展

今日**无合并/关闭的 PR**，代码层面前进量为零。

值得记录的是 Issue #546 的状态变更：
- **[CLOSED] #546 — feat(channels): native Feishu long-connection to Nanodio subprocess worker**
  作者：CangWolf17 ｜ 创建：2026-04-24 ｜ 更新：2026-12-21 ｜ 评论：0
  链接：https://github.com/qhkm/zeptoclaw/issues/546

该 Issue 描述的是在 ZeptoClaw 内实现 Nanodio 的 V1 本地宿主机路径：通过原生 Lark 渠道（`feishu=true`）接收入站消息，并将其转发给受监督的本地子进程 worker，而非将 Nanodio 嵌入进程内。Issue 已关闭，但**今日并无任何关联 PR 的合并记录**，因此无法从现有数据判定它是通过何种路径落地（独立实现、延期关闭或范围变更）。这属于一个应当在下次同步中核实的信号。

## 4. 社区热点

今日无高讨论度条目。唯一有更新的 Issue #546 评论数为 0、👍 为 0，不存在讨论热度。

从内容看，其背后的诉求清晰且具方向性：**长连接式外部渠道（飞书/Lark）与本地子进程隔离执行**的组合架构——用渠道适配器做消息入口，用子进程隔离运行时以降低主进程风险并便于监督重启。这是典型的"生产可用性优先"需求，而非新能力探索。

链接：https://github.com/qhkm/zeptoclaw/issues/546

## 5. Bug 与稳定性

今日无新报告的 Bug、崩溃或回归问题。Issue #546 为功能类（`feat(channels)`）而非缺陷修复类。

## 6. 功能请求与路线图信号

今日唯一线索为 Issue #546 的飞书长连接 + Nanodio 子进程 worker 路径（V1 本地宿主机方案）。由于该 Issue 已处于 CLOSED 状态且无配套 PR 记录，**不构成明确的下一版本纳入信号**；更稳妥的判断是等待下一次提交记录或变更日志确认。

链接：https://github.com/qhkm/zeptoclaw/issues/546

## 7. 用户反馈摘要

今日 Issues 评论数为 0，**无真实用户反馈可提炼**。无法从现有数据中归纳用户痛点、使用场景或满意度评价。

## 8. 待处理积压

基于今日数据无法识别长期未响应的 Issue 或 PR：过去24小时 PR 更新为 0，Issues 更新为 1 且已关闭。

需要提醒维护者跟进的一项核实事项：
- **Issue #546 的关闭依据待确认**（创建于 2026-04-24，关闭于 2026-12-21，跨期约 8 个月，0 评论）。该 Issue 描述了具体的技术方案，但今日无对应 PR 合入记录，建议补充关闭说明或关联实现链接，以保证归档可追溯性。
  链接：https://github.com/qhkm/zeptoclaw/issues/546

*说明：本报告仅基于所提供的 GitHub 数据生成，未引入外部信息；部分分析（如 #546 落地路径的判断）已明确标注为基于现有数据的推断。*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报 · 2026-12-21

> 数据来源：zeroclaw-labs/zeroclaw GitHub 仓库（仅基于所提供数据）

## 1. 今日速览

今日项目维持**高位活跃**：过去 24 小时共 37 条 Issue 更新（新开/活跃 17、关闭 20）与 50 条 PR 更新（待合并 22、已合并/关闭 28），无新版本发布。关闭量（Issue 20 / PR 28）略高于或接近新增量，说明维护吞吐能力尚可，但**22 条待合并 PR 中多条处于 XL 规模且带 `needs-maintainer-review` / `needs-author-action` 标签**，合并队列存在明显压力。安全与隔离相关议题（记忆按 agent 归属、WebUI 认证、紧急停止开关、shell 沙箱）构成今日主线，多个 S0/S1 级问题处于 in-progress 或已关闭状态。热点集中在 RFC #12422（29 条评论），反映社区对"操作者托管凭据的作用域化"有强烈诉求。

## 2. 版本发布

暂无新版本发布，无 Release 数据。

## 3. 项目进展（今日合并/关闭的重要 PR）

今日关闭的 PR 涵盖认证、插件、渠道、运行时稳定性四条线：

- **PR #13480 [CLOSED] feat(auth): add RFC 9449 DPoP and Gemini personal OAuth（per_user_quota）** — 引入 RFC 9449 Demonstrating Proof-of-Possession（ES256/P-256）密钥管理、RFC 7638 JWK thumbprint（`dpop_jkt`）计算与 proof JWT 签名，并新增 Gemini personal OAuth 与 per-user 配额。标签 `domain:security`、`risk:high`、`size:XL`。
  https://github.com/zeroclaw-labs/zeroclaw/pull/13480
- **PR #12216 [CLOSED] feat(plugins): support multiple plugin registry origins** — 支持多个插件 registry 源；维护者 Audacity88 整合了 resolved-origin 下载与 Quickstart registry 错误恢复逻辑。
  https://github.com/zeroclaw-labs/zeroclaw/pull/12216
- **PR #12369 [CLOSED] feat(providers): add shared generation attempt budgets** — 新增可选启用的 `ModelProvider::chat_with_attempt_budget` 入口与调用方持有的 `GenerationAttemptBudget`，一份额度覆盖多次调用与适配器恢复。
  https://github.com/zeroclaw-labs/zeroclaw/pull/12369
- **PR #13398 [CLOSED] feat(wechat): add opt-in native text formatting for iLink** — 为个人微信 iLink 增加按别名启用的原生文本格式化，避免出站 Markdown 被转成纯文本后丢失格式标记与链接地址。
  https://github.com/zeroclaw-labs/zeroclaw/pull/13398
- **PR #13299 [CLOSED] fix(runtime): deny string_slice and fix a skill-scan boundary panic** — 修复 `&text[a..b]` 在多字节字符边界触发 panic 的问题；因 release profile 设置 `panic = "abort"`，该 panic 在发布构建中会直接导致进程终止（skill 扫描边界场景）。
  https://github.com/zeroclaw-labs/zeroclaw/pull/13299
- **PR #12977 [CLOSED] docs(runtime): propose the emergency-stop authority row for #9390（#12797）** — 为紧急停止（emergency stop）设计补充权威表文档，配套 #12797 phase 1。
  https://github.com/zeroclaw-labs/zeroclaw/pull/12977

**整体判断**：今日推进集中在"认证与凭据安全""运行时稳定性""插件生态可扩展性"三个方向；关闭的 PR 中安全/运行时类占多数，项目向前迈进的净量主要来自安全加固而非新功能扩张。

## 4. 社区热点

| 序号 | 条目 | 评论 | 关键诉求 |
|---|---|---|---|
| 1 | **[OPEN] #12422 RFC: Scoped use of operator-managed outbound credentials** | 29 | 触发 RFC 的安全条款：操作者需授权 agent 对某服务执行任务，但不披露底层凭据。诉求是"凭据可用但不可见"的最小权限模型。标签 `needs-maintainer-review`、`topic:identity-access`。https://github.com/zeroclaw-labs/zeroclaw/issues/12422 |
| 2 | **[CLOSED] #11553 [Feature]: Merge split inbound messages reliably（per-channel debounce 与附件保留批次）** | 7 | Signal 会把转发文件与附加评论拆成两条消息；全局 debounce 默认关闭且按到达时间衡量。诉求是按渠道的可配置合并策略并保留附件。https://github.com/zeroclaw-labs/zeroclaw/issues/11553 |
| 3 | **[OPEN] #3672 [Feature]: Workspace file and memory change history** | 6 | 官方模板鼓励 agent 自我修改（"This file is yours to evolve"、`AGENTS.md` 指令），但缺少变更历史。诉求是可审计、可回滚的自我演化记录；`risk:high`。https://github.com/zeroclaw-labs/zeroclaw/issues/3672 |
| 4 | **[OPEN] #10969 [Feature]: cron/heartbeat 调度抖动窗口** | 6 | cron 表达式集中在整点，同表达式 agent 会同时触发。诉求是引入可配置 jitter 窗口。https://github.com/zeroclaw-labs/zeroclaw/issues/10969 |
| 5 | **[OPEN] #12181 [Feature]: Web managed document upload** | 6 | dashboard web chat 附件上传，作为 #9488 Phase 2 首个 Web 切片；文件存于 `<data_dir>/attachments`，以不透明 `FileId` 经 `RuntimeIngress` 引用，默认关闭。https://github.com/zeroclaw-labs/zeroclaw/issues/12181 |

**分析**：热点高度集中于**安全边界**（#12422、#3672、#9647）与**多渠道/多 agent 并发下的行为可预测性**（#11553、#10969）。29 条评论的 RFC 表明社区希望参与安全模型的共同设计，而非被动接受；维护者需尽快给出 RFC 处置结论以避免长期悬置。

## 5. Bug 与稳定性

按严重程度排列：

**S0 — 数据丢失 / 安全风险**
- **#9647 [OPEN]** 知识图谱无 per-agent 归属：`knowledge` 工具对每个 agent 暴露**全局共享**知识图谱，无归属与所有权作用域，任一 agent 可读取/写入另一 agent 的知识。`status:in-progress`、`topic:identity-access`、`risk:high`。
  https://github.com/zeroclaw-labs/zeroclaw/issues/9647
- **#11058 [CLOSED]** `allowed_commands` 中字面列出高危命令名会豁免 `block_high_risk_commands`，导致该命令无审批、无日志地直接运行。
  https://github.com/zeroclaw-labs/zeroclaw/issues/11058
- **#13308 [OPEN]** SQLite 后端下两个 agent 可存同名 key，`zeroclaw memory clear` 仅按 key 删除，会误删另一 agent 的记忆行。（尚未见对应 fix PR）
  https://github.com/zeroclaw-labs/zeroclaw/issues/13308

**S1 — 工作流阻塞**
- **#10863 [CLOSED]** Telegram 对持续被拒的 voice update 无限重试，导致 long polling 阻塞、后续消息无法投递；报告中提及生产事故。
  https://github.com/zeroclaw-labs/zeroclaw/issues/10863

**S2 — 行为降级**
- **#13379 [CLOSED]** `memory clear` 清空 SQLite 记忆后，`memory reindex` 会从旧快照恢复已清除条目（`snapshot_enabled`、`snapshot_on_hygiene`、`auto_hydrate` 默认开启），导致清除失效。
  https://github.com/zeroclaw-labs/zeroclaw/issues/13379
- **#12492 [OPEN]** Dashboard 聊天忽略 runtime profile 的 thinking 设置，`native_thinking = true`、`default_level = "high"` 均不生效，从不发送原生 thinking 配置。
  https://github.com/zeroclaw-labs/zeroclaw/issues/12492
- **#12924 [CLOSED]** Telegram 审批卡片将工具参数值硬截断到 80 字符（`summarize_args()`），无配置开关，影响 supervised `file_write` 的审批可见性。
  https://github.com/zeroclaw-labs/zeroclaw/issues/12924
- **#11208 [CLOSED]** 无法识别的 `memory.backend` 名称不报错，仅打一条 WARN 就把持久状态写入 Markdown 后端，配置错误被静默吞掉。
  https://github.com/zeroclaw-labs/zeroclaw/issues/11208
- **#13472 [OPEN]** `PiperTtsProvider` 使用 OpenAI 语音协议向 `/v1/audio/speech` 发请求，无法与 Piper 自己的 HTTP server 通信。
  https://github.com/zeroclaw-labs/zeroclaw/issues/13472

**低严重 / 定时风险**
- **#13132 [OPEN]** OpenAI TTS 默认回退到 `tts-1`，OpenAI 将于 **2027-01-06** 关停该模型；TTS 默认关闭，届时对已启用配置构成硬失败。
  https://github.com/zeroclaw-labs/zeroclaw/issues/13132

**相关修复 PR**
- PR #13299（已关闭）修复 skill 扫描的 release 构建 panic。https://github.com/zeroclaw-labs/zeroclaw/pull/13299
- PR #12797（OPEN，`needs-maintainer-review`）让 `zeroclaw estop` 真正被 daemon 读取执行——此前它写出的状态文件无人读取，且 #12491 令该命令各形态直接拒绝运行。https://github.com/zeroclaw-labs/zeroclaw/pull/12797
- PR #12714（OPEN）超时/取消时移除 `zeroclaw-shell-<uuid>` 对应的 Docker 容器。https://github.com/zeroclaw-labs/zeroclaw/pull/12714
- PR #12634（OPEN，`needs-author-action`）浏览器识别结束后静默定时器仍在触发，会发送编辑后的草稿内容，需在草稿编辑时取消自动发送。https://github.com/zeroclaw-labs/zeroclaw/pull/12634

## 6. 功能请求与路线图信号

**较可能被纳入下一版本（已有 accepted 或配套 PR）**
- **#11553**（已关闭）按渠道可靠合并入站消息 → 已落地。
- **#10969** 为 cron/heartbeat 调度加 jitter 窗口：`status:accepted`，标签横跨 `cron/daemon/runtime/docs/config`，与正在进行的 scheduler 重构方向一致。
- **#12181** Web 托管文档上传（#9488 Phase 2 首个 Web 切片）：与 #12821 的 `FileId`、`RuntimeIngress` 设计绑定，默认关闭，风险可控。
- **#11138**（已关闭）bounded delegation 中调用方工具级审批的继承语义：与权限模型主线合流。

**需要更多设计讨论（RFC / operator UX）**
- **#12422** RFC：操作者托管出站凭据的作用域化使用，29 条评论、`needs-maintainer-review`，属安全模型实质变更，预计随认证体系（DPoP/OAuth）一并推进。
- **#13418** 简化版 agent-first WebUI 工作区：面向以聊天为主的用户，需直接切换 agent、恢复工作、查看指令；属 #13413 系列、可独立开始。
- **#3672** 工作区文件与记忆变更历史：与 agent 自我修改设计直接相关，`risk:high`。

**具体渠道/工具增量（accepted，`risk:medium`）**
- **#11753** 可配置的确认表情符（in-progress / done / error），支持"撤回 ack 且不加任何反应"模式。
- **#10932** 语音转写回显（STT echo），按渠道 opt-in，让识别错误可见。
- **#11751** 邮件渠道信任额外 CA（`tls_ca_cert_path`），支持私有 CA 签发的 IMAP/SMTP。
- **PR #12844 [OPEN]** 为 web search 增加 opt-in Codex 后端；其日志前置 #13002 已合入 master。
- **PR #13488 [OPEN]** 将 cron 调度、store、tools 与 plugin outbox 抽到 `zeroclaw-cron`，保留 `zeroclaw_runtime::cron` 兼容重导出，并新增 precondition gates（`needs-author-action`）。

## 7. 用户反馈摘要

**痛点（真实使用场景）**
- **凭据披露与授权粒度**：操作者想让 agent 完成任务，却不愿把底层凭据交给 agent（#12422）；知识图谱与记忆缺少 agent 级隔离（#9647、#13308）——安全与多租户隔离是最集中的不满。
- **记忆语义不可靠**：清除后能被快照 reindex 复活（#13379）、按 key 清除会波及他人（#13308）、未知 backend 静默降级为 Markdown（#11208）。用户对"持久化行为不可预测"容忍度低。
- **渠道消息被切碎与阻塞**：Signal 拆分转发文件与评论（#11553）；Telegram 被拒 voice update 无限重试导致后续消息全部卡住（#10863，生产事故）；审批卡片参数被截断到 80 字符，审批时看不清内容（#12924）。
- **配置被静默忽略**：Dashboard 聊天不带 thinking 设置（#12492）、`allowed_commands` 豁免高危命令拦截（#11058）、`estop` 状态文件无人读取（PR #12797 背景）——用户抱怨"设了没用、也没有提示"。
- **第三方后端兼容**：Piper TTS 协议不匹配（#13472）、`tts-1` 即将停用（#13132）。

**使用场景**：多渠道客服/协作（Signal、Telegram、邮件、微信 iLink）、多 agent 并行定时任务（同一 cron 表达式）、agent 自我修改工作区文件、语音输入的移动端对话、私有 CA 内网部署、Web dashboard 文档上传。

**满意/不满意分布**：数据中所有展示条目 👍 均为 0，点赞信号缺失，无法从反应量判断满意度；从评论量看，社区对 RFC 与多 agent 并发类议题参与度最高。

## 8. 待处理积压（提醒维护者关注）

**长期未处置的高优先 Issue**
- **#3672** 创建于 2026-03-16，更新至 2026-12-21，仅 6 条评论；`status:accepted` 但已积压约 9 个月，`risk:high`。
  https://github.com/zeroclaw-labs/zeroclaw/issues/3672
- **#9647** 创建于 2026-08-01，S0 级、`status:in-progress`、`status:no-stale`，跨 5 个月仍未关闭，是当前最严重的开放安全缺陷。
  https://github.com/zeroclaw-labs/zeroclaw/issues/9647
- **#10969** 创建于 2026-09-19，`status:accepted`、`risk:medium`，已 3 个月未落地。
  https://github.com/zeroclaw-labs/zeroclaw/issues/10969
- **#13308**（S0，2026-12-13）与 **#13472** 暂无可见修复 PR 关联，需确认归属。
- **#12422** RFC 有 29 条评论、`needs-maintainer-review`，是今日唯一处于"高讨论、待裁定"状态的 RFC，建议明确决议时限。

**待合并 PR 队列**
- **PR #12438**（2026-11-14，`needs-maintainer-review`，`risk:high`，`size:XL`）用默认关闭的原生 Rust task broker 替换 opt-in Python SSH helper，范围限 Linux + operator 控制的主机配置。
  https://github.com/zeroclaw-labs/zeroclaw/pull/12438
- **PR #12797**（2026-11-29，`needs-maintainer-review`，`risk:high`，`size:XL`）在 daemon 中强制执行紧急停止（#9390 phase 1）。
  https://github.com/zeroclaw-labs/zeroclaw/pull/12797
- **PR #11670**（2026-10-12，`size:L`）保留 provider total 与 reasoning 令牌计数，新增 `reasoning_tokens`、`provider_total_tokens`、`provider_cost_usd` 到共享 `TokenUsage` 与成本账本行——已开 2 月余未合入。
  https://github.com/zeroclaw-labs/zeroclaw/pull/11670
- **PR #12083**（2026-10-28，`needs-author-action`，`size:XL`）写入前按 Draft 2020-12 schema 校验记忆抽取输出。
  https://github.com/zeroclaw-labs/zeroclaw/pull/12083
- **PR #12796**（2026-11-29，`size:XL`）日志写入器启动时清扫滞留的 trim/migration 临时文件。
  https://github.com/zeroclaw-labs/zeroclaw/pull/12796

**健康度提示**：今日 PR 关闭 28 条 vs 待合并 22 条，队列未膨胀；但 22 条中多条 XL + `needs-maintainer-review` / `needs-author-action` 长期停滞（最长自 10 月 12 日），建议对 `needs-author-action` 类做一次超期清理，并优先裁定 3 个安全相关 RFC/PR（#12422、#12438、#12797），以消除 S0/S1 级风险暴露面。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*