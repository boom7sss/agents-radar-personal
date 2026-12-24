# OpenClaw 生态日报 2026-12-24

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-24 17:18 UTC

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

# OpenClaw 项目动态日报 · 2026-12-24

> 数据来源：github.com/openclaw/openclaw（统计窗口：过去 24 小时）

---

## 1. 今日速览

OpenClaw 今日保持高强度开发节奏：Issues 更新 500 条（新开/活跃 410、关闭 90），PR 更新 500 条（待合并 314、已合并/关闭 186），并连续发布 3 个版本（v2026.12.19 / v2026.12.20 / v2026.12.21-beta.3）。表面活跃度很高，但**缺陷积压明显集中在 Gateway 稳定性与资源占用上**：评论数最高的 30 条 Issue 全部为 OPEN，其中多条带 `impact:crash-loop`、`P1/P2` 标签，且相当比例的 Bug 源自 2026.9.x 以来的回归，至今未关闭。安全方向有实质进展（Shell 审批覆盖范围扩大、只读请求跨重启保持一致），社区侧则有多个 P1 修复 PR（#231613、#231596、#231597）在等待审阅或作者响应。整体健康度评估：**开发吞吐充足，但「主线程阻塞 / 内存压力 / 进程残留」三类问题已成为升级路径上的系统性风险，需要维护者集中排期。**

---

## 2. 版本发布

### v2026.12.21-beta.3（beta）— [release](https://github.com/openclaw/openclaw)

Highlights（据发布说明原文）：

- **Shell 审批与运行程序/脚本绑定**：审批现在也覆盖独立赋值语句与算术循环（#230695、#230699、#230900，致谢 @joshavant、@eleqtrizit）。可视为安全模型收紧，**依赖“审批后执行任意脚本”模式的自动化脚本可能需要同步调整**。
- **只读请求跨 Gateway 重启仍保持只读**（发布说明在“and work”处截断，后续内容未在数据中给出）。

### v2026.12.20（正式版）— [release](https://github.com/openclaw/openclaw)

171 commits · 156 pull requests · 67 contributors。

### v2026.12.19（正式版）— [release](https://github.com/openclaw/openclaw)

295 commits · 273 pull requests · 98 contributors。

发布说明完整内容见官方文档：`docs.openclaw.ai/releases/2026.12.20`（Release notes 与 Changelog 同源）。

**破坏性变更 / 迁移注意事项**：数据中仅明确给出 Shell 审批范围扩大这一项行为变化；v2026.12.20 与 v2026.12.19 的变更明细未在本次数据中提供，**升级前建议以官方 Release notes 为准**。相关文档补充 PR 已在排队：[#230878](https://github.com/openclaw/openclaw/pull/230878)（补充 2026.12.21 完整发布说明，说明“升级前应检查什么”）。

---

## 3. 项目进展（今日合并/关闭）

今日 PR 侧关闭/合并 186 条，数据中可见的两条已关闭 PR：

| PR | 内容 | 价值 |
|---|---|---|
| [#193239 CLOSED](https://github.com/openclaw/openclaw/pull/193239) | docs(plugins)：警告插件 discovery 实例会**重复投递诊断事件** | 直接指向插件作者的真实陷阱（在 `register()` 里订阅诊断事件会收到两次），补足了 SDK 文档空白 |
| [#231259 CLOSED](https://github.com/openclaw/openclaw/pull/231259) | fix(gateway/cli)：Linux 上 `gateway install` 提示“登出后服务可能停止” | 修复 VPS/Raspberry Pi 上“装好、能用、断开 SSH 后机器人莫名失联”的经典困惑 |

**推进程度评估**：这两条属于文档/UX 级修补，而非核心能力突破。真正影响项目向前的 P1 修复（见第 5 节）目前仍在 OPEN 状态——其中 [#231613](https://github.com/openclaw/openclaw/pull/231613) 的处理方式（卡死的文件读取拖垮整个 Gateway）具有高影响，但标记为 `merge-risk: 🚨 compatibility / availability` 且 `status: ⏳ waiting on author`。

---

## 4. 社区热点

按评论数排序的最活跃 Issue（全部 OPEN，均为旧问题今日继续发酵）：

| 排名 | Issue | 评论 | 标签要点 |
|---|---|---|---|
| 1 | [#160959 Gateway 捕获大型外部插件时阻塞数分钟（2026.9.6 回归）](https://github.com/openclaw/openclaw/issues/160959) | 94 | P0、impact:crash-loop、source-repro |
| 2 | [#150635 短时回忆保留每晚淘汰条目， dreaming 深阶段永不晋升](https://github.com/openclaw/openclaw/issues/150635) | 37 | P2、impact:data-loss、impact:session-state |
| 3 | [#181662 `openclaw update` 期间 Gateway 停摆约 19 分钟且逐版本恶化](https://github.com/openclaw/openclaw/issues/181662) | 29 | P2、impact:crash-loop |
| 4 | [#211588 agent 运行期间插件加载在主线程重拷贝依赖（2.5–11.7 s 停顿）](https://github.com/openclaw/openclaw/issues/211588) | 20 | P1、impact:crash-loop |
| 5 | [#143387 Android 通知 QoL：会话感知提醒、来源标签、跨设备抑制](https://github.com/openclaw/openclaw/issues/143387) | 19 | P2、needs-product-decision |

PR 侧评论数据本次为空（`评论: undefined`），但从标签可判断关注度较高的条目：#232168（Web UI Talk 字幕稳定，XL）、#207619（Mac Dock/主屏图标，XL，`status: ⏳ waiting on maintainer`）、#220035（把 Telegram 检查纳入 `openclaw security audit`，`security-review-required`）、#231650（知识库 Scribe 修正后淘汰过期事实）。

**背后的诉求**：

- 94 条评论集中在 #160959，说明**插件依赖规模与 Gateway 事件循环耦合**是社区最痛的点，且从 2026.9.6 起横跨近三个月未解。
- #181662 的评论明确指向一个更普遍的不满：**“更新”这一基本操作本身在制造停机时间，且逐版本变差**——这直接影响用户升级意愿，也解释了为何多个老版本回归问题长期滞留。
- #143387 的状态更新显示提案已被作者放弃实现（“no longer pursuing implementation or preparing a PR”），却仍有 19 条讨论，反映出产品决策侧缺乏明确出口（`needs-product-decision`）。

---

## 5. Bug 与稳定性

### P0 / 崩溃回路（最高优先级）

| Issue | 症状 | Fix PR 状态 |
|---|---|---|
| [#160959](https://github.com/openclaw/openclaw/issues/160959) | 大型外部/工作区插件导致 Gateway 事件循环阻塞数分钟，**启动时即触发**（2026.9.6 回归） | 标记 `clawsweeper:no-new-fix-pr`、`needs-maintainer-review` → **无 fix PR** |
| [#181120](https://github.com/openclaw/openclaw/issues/181120) | macOS Gateway 间歇性无响应，主线程阻塞在关闭 worker MessagePort | `fix-shape-clear` 但 `no-new-fix-pr`、`needs-info` → **无 fix PR** |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | agent 运行期插件加载在主线程同步拷贝并哈希全量依赖，2.5–11.7 s 停顿（2026.12.1） | `no-new-fix-pr` → **无 fix PR** |

🔴 **关联修复已提交，但阻塞在作者侧**：[PR #231613](https://github.com/openclaw/openclaw/pull/231613)（P1、`size: S`、`proof: sufficient`）——卡死的磁盘/网络盘读取会让整个 Gateway 宕机（报告中约 8.5 小时无关功能受影响）。标记 `merge-risk: 🚨 compatibility / availability`，`status: ⏳ waiting on author`。

### P2 / 数据与状态正确性

- [#150635](https://github.com/openclaw/openclaw/issues/150635) 记忆晋升逻辑失效，#512 上限后 dreaming 深阶段永不晋升（`impact:data-loss`）— `linked-pr-open`，有开放 PR 但未合并。
- [#159596](https://github.com/openclaw/openclaw/issues/159596) Gateway 内存锯齿：prepared-model-catalog worker 涨到堆上限，约 200 次/天 critical 内存压力事件（2026.9.6）— **无 fix PR**。
- [#165663](https://github.com/openclaw/openclaw/issues/165663) Gateway 派生的 worker（Codex app-server、MCP 服务组）在会话/诊断结束后未清理 → 高 CPU/RSS、SQLite 锁竞争、WhatsApp 待投递告警 — **无 fix PR**。
- [#156674](https://github.com/openclaw/openclaw/issues/156674) 2026.9.5 macOS：长生命周期 Codex worker 造成持续 CPU/内存压力，停 Gateway 才恢复 — **无 fix PR**。
- [#160494](https://github.com/openclaw/openclaw/issues/160494) 绑定持久会话的 cron 运行在会话轮转时被准入拒绝，调度器每次重试重复进入同一拒绝（`impact:message-loss`）— `needs-info`。
- [#198050](https://github.com/openclaw/openclaw/issues/198050) 已恢复的工具告警把成功的静默 cron 运行标记为失败并重复报告 — `needs-info`。
- [#210960](https://github.com/openclaw/openclaw/issues/210960) Active Memory 把 recall helper 的推理内容当记忆注入（回复以句末 NONE 结尾时判断失效）— `linked-pr-open`。
- [#208896](https://github.com/openclaw/openclaw/issues/208896) 3 GB 的 `openclaw-agent.sqlite` 在定时任务后出现 6–12 s 写持有（`database.domain.publish`）— `needs-info`。
- [#163107](https://github.com/openclaw/openclaw/issues/163107) `view_image` 处理无外部转换器的 HEIC 失败，每次尝试泄漏约 250–400 MB RSS — **无 fix PR**。

### CLI / 可用性缺陷（含“假成功”类）

- [#196210](https://github.com/openclaw/openclaw/issues/196210) `openclaw doctor --fix --non-interactive` 完成工作后报失败且**永不退出**（2026.11.2 从 2026.10.7 升级后出现）— `impact:crash-loop`，**无 fix PR**。
- [#161158](https://github.com/openclaw/openclaw/issues/161158) `gateway restart` 在成功重启时仍报失败并 exit 0，60 s 就绪预算硬编码不可配。
- [#101929](https://github.com/openclaw/openclaw/issues/101929) 上下文溢出预估器高估 2.3–2.6 倍（按 2 chars/token 计算未截断 transcript）；主分支修复已合并（PR #168338），问题仍未关闭。
- [#165208](https://github.com/openclaw/openclaw/issues/165208) 异步嵌入批次的持久化恢复（超时/重启后回收远端任务）。
- [#168743](https://github.com/openclaw/openclaw/issues/168743) macOS Control UI 在原生鉴权被拒后每 12–16 s 无限重连（4008 关闭累计 14,243 次，无重试上限）。
- [#231110](https://github.com/openclaw/openclaw/issues/231110)（**今日新建/活跃**）Android 保存的 Tailscale/Serve 入口在 Gateway 短暂重启后数小时断连，仅网络切换（飞行模式）可恢复。
- [#39476](https://github.com/openclaw/openclaw/issues/39476) A2A `sessions_send` 互相回调导致重复消息（自 2026-03 起）。
- [#154474](https://github.com/openclaw/openclaw/issues/154474) 完成批次被重复发布到顶层会话，循环中途的 operator stop 被丢弃。

### 今日相关修复 PR（均 OPEN，待合并）

| PR | 内容 | 状态 |
|---|---|---|
| [#231613](https://github.com/openclaw/openclaw/pull/231613) | 阻止卡死的文件读取冻结所有对话（P1） | ⏳ waiting on author |
| [#231912](https://github.com/openclaw/openclaw/pull/231912) | 停止发送同一 HTTP 请求的推理重试（XL，P2） | ⏳ waiting on author |
| [#210441](https://github.com/openclaw/openclaw/pull/210441) | 已完成后台命令不再重复发送答案（嵌入式运行时；Codex 侧重复仍在） | ⏳ waiting on author |
| [#231128](https://github.com/openclaw/openclaw/pull/231128) | Claude CLI 会话满时等待空闲而非直接失败（16 会话满场景） | ⏳ waiting on author |
| [#232163](https://github.com/openclaw/openclaw/pull/232163) | 更新后插件加载失败时明确告知（当前 `update` 报“成功”） | NEW |
| [#232165](https://github.com/openclaw/openclaw/pull/232165) | `approvals set --file` 缺文件时给出可读错误而非 `ENOENT` | NEW |
| [#232148](https://github.com/openclaw/openclaw/pull/232148) | 提供 v2 升级前先校验 OpenClaw ID 密钥 | NEW，security-sensitive |
| [#232146](https://github.com/openclaw/openclaw/pull/232146) | 修正两条恢复指引中的节点更新顺序 | NEW |

### 安全相关

- [#231596](https://github.com/openclaw/openclaw/pull/231596)（`impact:security`）阻止工作区设置改写 `PYTHONPLATLIBDIR`，避免 Python 平台库路径被劫持 — `waiting on author`。
- [#231597](https://github.com/openclaw/openclaw/pull/231597)（`impact:security`）保留运维 Docker 配置，拒绝工作区/逐命令覆盖 `DOCKER_CONFIG` — `ready for maintainer look`。
- [#220035](https://github.com/openclaw/openclaw/pull/220035) 将 Telegram 检查纳入 `openclaw security audit`（当前 CLI 会跳过无 `security` adapter 的渠道）— `security-review-required`。

---

## 6. 功能请求与路线图信号

| 需求 | Issue | 判断 |
|---|---|---|
| 前台 WebChat 长任务的**可强制检查点与有界让出**（静默时间/工具调用预算后必须发布状态） | [#138990](https://github.com/openclaw/openclaw/issues/138990) | `fix-shape-clear` 但 `needs-product-decision`；与今日多项“阻塞/停顿”问题同源，具备排期理由 |
| 允许**多个策略别名解析到同一模型** | [#140213](https://github.com/openclaw/openclaw/issues/140213) | 已有作者澄清与决策包，仍 `needs-product-decision` |
| 运营者可覆盖**模型请求失败的用户侧文案**（billing / rate_limit / auth / overloaded） | [#167341](https://github.com/openclaw/openclaw/issues/167341) | `source-repro` 完整，属国际化/部署友好度，改动面小 |
| Control UI 中浏览并**分叉 `/new` 之前的历史会话段** | [#158800](https://github.com/openclaw/openclaw/issues/158800) | 与 #204970（`sessions_search` 无法检索冷存储归档 transcript）互补，构成“历史可访问性”一组需求 |
| `sessions_search` 应能命中冷存储归档 | [#204970](https://github.com/openclaw/openclaw/issues/204970) | 描述指出该排除被三处机制强制，需架构决策 |
| 支持 `x-openclaw-agent-id` 时忽略 body 中的 `model` 字段 | [#30381](https://github.com/openclaw/openclaw/issues/30381) | 兼容 OpenAI 客户端生态的关键小改动，👍2 |
| 记忆/嵌入的持久化恢复 | [#165208](https://github.com/openclaw/openclaw/issues/165208) | 与 #150635（记忆晋升失效）共同构成**记忆可靠性**主题 |
| Android 通知质量：会话感知、来源标签、跨设备抑制 | [#143387](https://github.com/openclaw/openclaw/issues/143387) | 作者已声明**不再推进实现或 PR**，短期不会进入路线图 |

**可能进入下一版本的信号**：TTS/STT 提供商扩展已在推进——[#217855](https://github.com/openclaw/openclaw/pull/217855)（Plivo Koyal TTS 插件，`needs proof`）与 [#231437](https://github.com/openclaw/openclaw/pull/231437)（Plivo Mayna STT，新增 `@openclaw/plivo-stt`，支持 WAV/MP3 与 Twilio Media Streams 实时转写）。两项均来自同一作者（swapnil-plivo），但都标 `needs proof` 且带兼容性/可用性风险标签。可观测性方向有 [#231786](https://github.com/openclaw/openclaw/pull/231786)（把 Gateway 请求追踪到 PostgreSQL 语句；当前 PostgreSQL 存储上的数据库请求被错误标记为 SQLite）。

---

## 7. 用户反馈摘要

**真实痛点（按出现频次）**

1. **「更新即停机」** — #181662（npm 全局安装 + Ubuntu 24.04 + systemd 用户服务）显示 `openclaw update` 让 Gateway 停摆约 19 分钟，且逐版本变长；配套的 #161158 显示 `gateway restart` 在成功时误报失败还退出码 0。用户的核心诉求是**可预测、可配置的升级与重启语义**。
2. **单点慢 IO 拖垮全局** — #231613 的描述提到约 8.5 小时中无关功能受影响；#165663（Kubernetes StatefulSet 单 pod、长时间运行）出现子进程不回收、SQLite 锁竞争、WhatsApp 待投递告警。属自托管/常驻部署场景的普遍不满。
3. **主线程同步开销** — #211588 指出每次插件注册加载都把整个依赖闭包重新拷贝并哈希（同步、在主线程）；#160959 更进一步：大依赖树的插件直接阻塞事件循环数分钟。用户反复强调“这不是偶发，是启动即现”。
4. **内存与泄漏** — #159596（内存锯齿，约 200 次/天 critical 事件）、#163107（HEIC 失败每次泄漏 250–400 MB）、#156674（8 GiB macOS VM 上长期 Codex worker 压力）。
5. **静默失败 / 假成功** — #196210（doctor 报失败且不退出）、#198050（成功投递的 cron 被判失败并重复报告）、#232163 所述“更新后插件失效但 `update` 报成功”、#232165 所述原始 `ENOENT` 报错。用户要的是**明确的失败叙述**。
6. **移动端体验** — #231110（Android Tailscale 入口数小时不恢复，仅飞行模式可救）、#143387（通知抑制与来源标签）、#168743（macOS Control UI 无上限重连刷日志）。

**使用场景证据**：自托管 Gateway（Kubernetes StatefulSet、Ubuntu systemd 用户服务、8 GiB macOS VM、Linux arm64 官方容器镜像）、通过 exec host=node 驱动 Windows 节点、多 agent 配置（5 agents、Claude 订阅鉴权、Opus 5 1M）、Claude CLI 并发 16 会话、cron 静默任务投递到 Discord/WhatsApp、通过 SSH 在 VPS/Raspberry Pi 上部署。

**满意之处**：无直接正面评价数据；可间接观察到用户在多个 issue 中持续提供高质量复现（`clawsweeper:source-repro` 覆盖率高）、提供 PR、帮助补文档（#230878 为 2026.12.21 补齐发布说明），社区参与度健康。同时 `stale` 标签在 Top 30 中出现 12 次，说明**大量高价值讨论停滞在缺少产品决策或缺少维护者响应**，而非缺少用户投入。

---

## 8. 待处理积压（请维护者关注）

### 长期未决的重要 Issue

| Issue | 创建 | 阻塞原因 |
|---|---|---|
| [#39476](https://github.com/openclaw/openclaw/issues/39476) A2A `sessions_send` 互相回调导致重复消息 | 2026-03-08 | `needs-info`，已近 10 个月 |
| [#30381](https://github.com/openclaw/openclaw/issues/30381) 带 `x-openclaw-agent-id` 时忽略 body `model` | 2026-03-01 | `needs-product-decision` |
| [#101929](https://github.com/openclaw/openclaw/issues/101929) 上下文预估器高估 2.3–2.6 倍 | 2026-07-08 | 主分支修复已合并（PR #168338），**Issue 未关闭** |
| [#138990](https://github.com/openclaw/openclaw/issues/138990) 前台运行的可强制检查点 | 2026-09-05 | `needs-product-decision` |
| [#140213](https://github.com/openclaw/openclaw/issues/140213) 多策略别名指向同模型 | 2026-09-06 | `needs-product-decision` |
| [#143387](https://github.com/openclaw/openclaw/issues/143387) Android 通知 QoL | 2026-09-09 | 作者已放弃实现，需产品方决定去留 |
| [#150635](https://github.com/openclaw/openclaw/issues/150635) 记忆晋升失效（数据丢失） | 2026-09-17 | `linked-pr-open`，需推进合并 |
| [#159596](https://github.com/openclaw/openclaw/issues/159596) Gateway 内存锯齿 | 2026-09-27 | `no-new-fix-pr`，无修复路径 |
| [#160959](https://github.com/openclaw/openclaw/issues/160959) **P0** 插件捕获阻塞事件循环 | 2026-09-29 | 94 评论、`needs-maintainer-review`，无 fix PR |
| [#157531](https://github.com/openclaw/openclaw/issues/157531) 2026.9.7 Fixes Tracker | 2026-09-24 | `stale`，跟踪器本身悬置 |
| [#204970](https://github.com/openclaw/openclaw/issues/204970) 冷存储 transcript 不可检索 | 2026-11-24 | `needs-product-decision` |

### 卡在作者/审阅环节的重要 PR

- [#231613](https://github.com/openclaw/openclaw/pull/231613) — P1、`proof: sufficient`、`waiting on author`，**建议优先推动**（直接影响 Gateway 可用性）。
- [#231912](https://github.com/openclaw/openclaw/pull/231912) — 推理重试重复请求，XL 体量、`waiting on author`。
- [#220035](https://github.com/openclaw/openclaw/pull/220035) — Telegram 纳入安全审计，自 2026-12-13 起 `security-review-required`。
- [#207619](https://github.com/openclaw/openclaw/pull/207619) — Mac Dock/主屏图标，XL、自 2026-11-28 起 `waiting on maintainer`。
- [#217855](https://github.com/openclaw/openclaw/pull/217855) 与 [#231437](https://github.com/openclaw/openclaw/pull/231437) — Plivo TTS/STT 两个插件 PR 均 `needs proof`，与 `merge-risk: 🚨 auth-provider / security-boundary` 相关，需给出安全与兼容性结论。
- [#231650](https://github.com/openclaw/openclaw/pull/231650) — 知识库 Scribe 修正后淘汰过期事实，XL、`merge-risk: 🚨 session-state`。
- [#231786](https://github.com/openclaw/openclaw/pull/231786) — Gateway 请求追踪到 PostgreSQL 语句，XL、今日新建。

**积压结构性判断**：待合并 314 条中，`size: L/XL`、`status: ⏳ waiting on author` 与 `clawsweeper:needs-maintainer-review` 同时出现的情况较密集；同时 Top 30 Issue 中有 12 条带 `stale`。当前瓶颈更像**审阅与产品决策带宽**，而不是贡献量或复现质量。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比分析（2026-12-24）

## 1. 生态全景

今日生态呈现明显的“主干高热、长尾静默”分层：OpenClaw、Hermes Agent、ZeroClaw、CoPaw、LobsterAI 处于高吞吐维护期（单日 PR 更新 47–50 条），NanoBot、NanoClaw 保持中等健康节奏，PicoClaw、Moltis、NullClaw 仅有零星修复，IronClaw / TinyClaw / ZeptoClaw 当日零活动。整体演进重心已从功能扩张转向**可靠性收敛**：网关稳定性、会话/记忆持久化、沙箱与权限边界构成多个项目的共同痛点，而“升级即坏”“静默失败”是跨项目重复出现的信任损耗点。社区贡献质量普遍较高（大量完整复现与定量性能数据），瓶颈集中在**维护者评审带宽与产品决策**，而非贡献量：OpenClaw 待合并 314 条、CoPaw 32 条、ZeroClaw 32 条中多条 XL/高风险 PR 长期滞留。

## 2. 各项目活跃度对比

| 项目 | Issues（更新/关闭） | PR（更新/合并关闭/待合并） | Release | 健康度评估 |
|---|---|---|---|---|
| **OpenClaw** | 500 更新 / 90 关闭 | 500 更新 / 186 合并关闭 / 314 待合并 | 3 个（v2026.12.19、12.20、12.21-beta.3） | 吞吐极高，但 P0 阻塞类回归（#160959 等 94 评论）近 3 个月无 fix PR，系统性风险 |
| **Hermes Agent** | 50 更新 / 6 关闭 | 50 更新 / 14 合并关闭 / 36 待合并 | v1.1.0 正式版 + 2 个 canary | 发布健康，但 v1.1.0 Desktop 重设计带来密集回归，唯一 P1（#174894）无 fix PR |
| **LobsterAI** | 1 新开 / 0 关闭 | 50 更新 / 47 合并关闭 / 3 待合并 | 无 | PR 侧高活跃但全为 backport 与稳定性修复，无新增功能线；Issue 侧近乎静默 |
| **ZeroClaw** | 23 更新 / 8 关闭 | 50 更新 / 18 合并关闭 / 32 待合并 | 无（v0.9.1 门禁未决） | 节奏稳定，关闭项集中在可诊断性；2 条 S0 会话写入/委派权限问题待解 |
| **CoPaw** | 29 更新 / 15 关闭 | 50 更新 / 18 合并关闭 / 32 待合并 | 无 | Issue 流转健康，PR 吞吐偏紧；#7211 挂 4 个月已 ready-for-review |
| **NanoClaw** | 5 新开 / 0 关闭 | 16 更新 / 7 合并关闭 / 9 待合并 | 无 | 功能+安全双线推进；WhatsApp 渠道稳定性与 PR 长尾（5–6 个月）为风险 |
| **NanoBot** | 14 更新 / 7 关闭 | 17 更新 / 12 合并关闭 / 5 待合并 | 无 | 良好；桌面端整合与委派能力落地，P1 性能问题 #7578 待跟进 |
| **PicoClaw** | 1 更新 / 1 关闭 | 2 更新 / 1 关闭 / 1 待合并 | 无 | 低活跃；审核 4 Major + ~50 Minor 当日即关闭且零跟踪，唯一 PR 带 `[stale]` |
| **Moltis** | 0 / 0 | 2 更新 / 0 合并 / 2 待合并 | 无 | 低活跃静默修复期，评审为唯一瓶颈 |
| **NullClaw** | 0 / 0 | 1 更新 / 0 合并 / 1 待合并 | 无 | 低活跃；Gemini 默认模型已下线，PR #1108 当日零响应 |
| **IronClaw / TinyClaw / ZeptoClaw** | 0 | 0 | 无 | 过去 24 小时无活动 |

## 3. OpenClaw 在生态中的定位

- **规模优势显著**：单日 Issues 更新 500 条、PR 更新 500 条，是第二梯队（ZeroClaw/CoPaw/Hermes/LobsterAI，各约 50 条 PR 更新）的 10 倍量级；单版本 v2026.12.19 即含 295 commits、273 PR、98 contributors。社区规模（贡献者、Issue 评论热度、复现质量覆盖率）在同生态中处于绝对领先。
- **技术路线差异**：OpenClaw 采用 **Gateway 常驻进程 + 插件宿主（worker）+ 事件循环** 的重型架构，并已建成较完整的**安全与治理体系**——Shell 审批范围扩大至赋值语句/算术循环、只读请求跨重启语义一致、`openclaw security audit`、Docker/Python 路径劫持防护、审批文件化配置。这种“能力最全但耦合最深”的路线正是其稳定性问题的根源：插件依赖在主线程同步拷贝/哈希（#211588）、大型外部插件阻塞事件循环数分钟（#160959）。
- **相对不足**：相比 NanoClaw 的预防性安全加固（四组 `O_NOFOLLOW`/锚定目录补丁）与 CoPaw 的插件化路线图（#8808“更轻、更易扩展”），OpenClaw 的插件体系尚在消化耦合成本；相比 ZeroClaw 的 crate 化拆分（#12697/#13665），其单体内聚度更高。
- **社区规模对比**：OpenClaw 与 Hermes Agent（累计 ~9,880 commits、850+ 贡献者）是第一梯队；ZeroClaw/CoPaw 次之；其余项目多为小型或单人主导维护。

## 4. 共同关注的技术方向

| 方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **会话/记忆持久化可靠性** | OpenClaw、NanoBot、NanoClaw、Hermes、ZeroClaw、CoPaw | OpenClaw #150635 记忆晋升失效（数据丢失）、#210960 recall 推理内容被当记忆注入；NanoBot #7100/#7582 网关重启丢 Dream 历史；NanoClaw #4728 启动记忆被静默截断；ZeroClaw #13620 并发重写丢弃行；CoPaw #9302 历史迁移顺序错乱（无实际丢失） |
| **沙箱与权限边界最小化** | ZeroClaw、Hermes、OpenClaw、CoPaw、NanoClaw | ZeroClaw #5775 skill 级 `allow_scripts` 粒度、#12302 委派丢弃 `forbidden_paths`/OS 沙箱；Hermes #150793 A2A Agent Card 不签名不校验、#175829 插件单命令密钥注入；OpenClaw #231596/#231597 工作区设置劫持 PYTHONPATH/DOCKER_CONFIG；CoPaw #9453 技能伪装指令扫描；NanoClaw 四组预防性 hardening |
| **升级/重启语义可预测** | OpenClaw、Hermes、NanoClaw | OpenClaw #181662 更新致 Gateway 停摆 19 分钟且逐版本恶化、#161158 restart 成功却报失败；Hermes #174894/#175396/#166375 更新后 profile 502、插件启用态丢失；NanoClaw #4756 cron-parser 升级致任务自动暂停 |
| **静默失败→可诊断错误** | ZeroClaw、OpenClaw、NanoBot、CoPaw | “失败但报成功”类问题集中爆发：OpenClaw #196210/#232163、NanoBot #7579、ZeroClaw #9786/#9901（validate 报成功）、CoPaw #9447/#9215、Hermes #166358 |
| **多 profile / 多 agent 规模化运维** | Hermes、CoPaw、ZeroClaw | Hermes #142296 单 gateway 管 21 profile 冷启动超时、#166375 重启后本地 agent 消失；CoPaw #9401 多 agent 部署 21 问题汇总；ZeroClaw bounded delegate 跨 profile 策略继承 |
| **渠道接入完整性** | NanoClaw、ZeroClaw、CoPaw、OpenClaw、Hermes | WhatsApp（NanoClaw #4746 HD 图重复、#3113 媒体不可读；ZeroClaw #11764 语音静默丢弃）、微信（CoPaw #9368 轮询风暴、#8814 静默失效）、Lark 附件（ZeroClaw #13675）、Telegram（OpenClaw #220035）、cron 图片（Hermes #175766） |
| **MCP 与现代协议兼容** | CoPaw、Hermes、Hermes/OpenClaw | CoPaw #9410 激活失败 + #9440/#8445 MRTR 与 legacy Streamable HTTP；Hermes #175875 OAuth loopback 无法远程；Tencent/Plivo TTS-STT 等 provider 扩展（OpenClaw #217855/#231437） |
| **插件化与扩展点契约** | CoPaw、NanoClaw、OpenClaw、Hermes | CoPaw #8071 语义 token 覆盖层 + #9474、#8808“更轻更易扩展”；NanoClaw #4745 Agent Plugins 1.1.0 `$schema` 兼容；OpenClaw Shell 审批收紧对“审批后执行任意脚本”模式的影响；Hermes #174777 SDK 插件破坏 legacy wrappers 的回归 |

## 5. 差异化定位分析

- **OpenClaw**：功能最全、治理最完备的“平台型”网关助手，覆盖多 agent、cron、A2A、插件、安全审计、移动端。目标用户是重度自托管用户（Kubernetes、systemd、VPS/RPi、多 profile 多 agent）。代价是耦合度最高、稳定性风险最集中，升级路径需谨慎。
- **Hermes Agent**：以“大版本仪式 + 滚动 canary + Desktop 首屏体验”为特色的桌面优先项目，强调 SDK 插件互操作与自动化流水线（bot 自动格式化、CI 单红灯精确定位）。强项在桌面 UI 与治理纪律，短板是多 profile/多机规模化与长尾 provider。
- **ZeroClaw**：安全与架构边界优先——Seatbelt 沙箱、`SandboxPolicyConfig`、crate 化拆分、release-gate 门禁、最小权限 skill。面向重视权限模型与工程门禁的部署者；XL/高风险 PR 积压构成交付路径风险。
- **CoPaw**：插件化与多 agent 协作生态（Console/主题 token/技能安全扫描/MCP 双向协议），紧贴“更轻、更易扩展”战略，社区反馈结构化程度最高（#9401）。面向插件与多 agent 重度用户，MCP 与前端成熟度最低。
- **NanoClaw / NanoBot**：中小体量但健康度高。NanoClaw 在安全加固（预防性、成对 Issue+PR）与渠道可靠性上投入集中；NanoBot 侧重桌面原生宿主整合、委派能力与 WebUI 交互打磨，适合轻量部署与快速上手。
- **PicoClaw / Moltis / NullClaw**：小型维护期项目，关注点分别为代码质量收敛、运行时上下文卫生与上游模型退役兼容，社区互动接近于零。
- **LobsterAI**：以中文移动端（iOS/Android/鸿蒙）与 Office 文档安全为差异化，强调数据安全（原稿备份校验）与风控合规，采用“主干修复 → 发布分支回移”的批量发布模式。
- **IronClaw / TinyClaw / ZeptoClaw**：当日无活动，无法基于材料评估定位。

## 6. 社区热度与成熟度

**分层（按活跃度与阶段）：**

1. **高迭代期**：OpenClaw（发布密度最高、并行 3 个版本）、Hermes Agent（v1.1.0 大版本 + 双 canary，回归密集，功能与治理并进）。
2. **稳态功能 + 质量巩固期**：ZeroClaw、CoPaw、NanoClaw、NanoBot——单日关闭量健康（ZeroClaw 8 Issue/18 PR，CoPaw 15/18，NanoClaw 7 PR，NanoBot 12 PR），技术重心在会话一致性、权限边界、渠道可靠性，功能增量以小而正交的补丁为主（CoPaw 主题 token、NanoClaw 插件 1.1.0、NanoBot 桌面宿主）。
3. **稳定性打磨期**：LobsterAI（47 条合并全部为修复/backport，Office 原稿保护与移动端回归覆盖，如鸿蒙 1,085 项测试通过）。
4. **低活跃/静默期**：PicoClaw、Moltis、NullClaw（产出少、评审为唯一瓶颈、社区互动近零）。
5. **停滞观察期**：IronClaw、TinyClaw、ZeptoClaw（当日无活动，无法判断趋势）。

**成熟度指标**：OpenClaw、Hermes、ZeroClaw、CoPaw 已具备结构化标签体系、release-gate、安全评审流程与自动化维护，属成熟治理；NanoClaw、NanoBot、LobsterAI 有稳定 CI 与回归验证但规模较小；PicoClaw/Moltis/NullClaw 治理信号薄弱（审核发现零跟踪、PR 带 stale、PR 无人回应）。

## 7. 值得关注的趋势信号

1. **“可用性回归”成为升级路径的头号敌人**：多个项目的最高热度问题都是“更新后变坏”——OpenClaw #181662（停摆 19 分钟且逐版本恶化）、Hermes #174894（更新后次要 profile 全 502）、ZeroClaw #4756（依赖升级致 cron 自动暂停）。对开发者：**发布说明中的迁移指引与“升级前检查”必须是版本一等公民**（OpenClaw 已排队 #230878）。
2. **单点慢 IO / 主线程同步是自托管网关的系统性天花板**：OpenClaw #231613（卡死读盘拖垮整个 Gateway，约 8.5 小时受影响）、#211588（主线程 2.5–11.7 s 停顿）、#160959（大型插件阻塞事件循环数分钟）。需要**有界超时 + 隔离执行 + 事件循环保护**的架构级处理。
3. **会话与记忆的并发写入一致性被低估**：ZeroClaw 两条 S0（#13620 重写丢行、#12279 启动窗口丢消息）、OpenClaw 记忆晋升失效、NanoBot 重启清空历史，指向“全量快照重写”模式在长会话/多写者场景不可靠，**追加日志 + 事务归属**是方向性答案。
4. **权限模型从“全局开关”走向“按主体最小化”**：ZeroClaw #5775 skill 级 `allow_scripts`、#12302 委派继承、OpenClaw Shell 审批覆盖赋值/算术循环、NanoClaw 锚定目录与禁止 symlink 挂载。**插件/技能/委派都需要身份绑定的策略钉定与 dispatch 前复检**（ZeroClaw #13357/#13401）。
5. **“静默失败”是社区信任的最短路径裂纹**：validate 报成功（ZeroClaw #9786/#9901）、更新报成功插件却失效（OpenClaw #232163）、成功检查被判失败（NanoBot #7579）、渠道静默失效（CoPaw #8814）。**为用户侧提供可复制的运行 ID 与分诊断信息**（LobsterAI #3570）成为隐性标准。
6. **MCP 与协议兼容是新瓶颈**：CoPaw 新旧协议双向补齐（#9440/#8445）、Hermes OAuth loopback 远程不可用（#175875）、MCP 激活失败（#9410）。接入层已从“能连”转向“各种握手形态都稳”。
7. **插件生态契约正在收敛**：CoPaw 主题 token 扩展点（#8071/#9474）、NanoClaw 跟进 Agent Plugins 1.1.0、Hermes 修复 SDK 插件破坏 legacy wrappers、OpenClaw 收紧审批语义。**版本化 schema + 向后兼容的扩展点**是插件作者最需要的确定性。
8. **多 profile / 多 agent 的规模化运维是重度用户的下一战场**：Hermes 21 profile 单 gateway、CoPaw 多 agent 21 问题、ZeroClaw 跨 profile 委派。超时策略、就绪语义、路由与权限记忆需按“多实例一等公民”设计。
9. **治理侧：评审带宽 > 贡献量**：OpenClaw 314 待合并、CoPaw #7211 已 ready 却挂 4 个月、NanoClaw 5–6 个月长尾 PR、PicoClaw 唯一活跃 PR 带 stale。对开发者的启示是**小体量 XS/S 补丁优先清空、XL 高风险 PR 需明确分片与 owner**，否则交付路径被阻塞（ZeroClaw v0.9.2 live policy 依赖 #13357/#13401）。
10. **上游模型生命周期成为常规维护项**：NullClaw Gemini 默认模型已下线、CoPaw 移除退役模型并刷新目录（252 默认模型）、ZeroClaw/CoPaw 频繁的 provider 扩展与 404 目录修复。建议各项目内置**默认模型退役检测与可配置回退**，而非被动追补。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报（2026-12-24）

## 1. 今日速览

今日项目处于**高强度维护活跃期**：过去 24 小时共 14 条 Issue 更新（新开/活跃 7、关闭 7）与 17 条 PR 更新（待合并 5、合并/关闭 12），无新版本发布。WebUI 交互细节修复与测试基础设施清理构成主线，同时出现 1 个 P1 级性能问题（#7578，压缩流程 CPU 长时间占满单核）需重点关注。社区贡献呈现"外部用户报 Bug + 核心维护者快速跟进"的健康节奏，多个 good first issue 在当日即被关闭。整体健康度良好，但待合并 PR 与 P1 性能议题值得在下一周期优先消化。

## 2. 版本发布

今日无新版本发布（最新 Releases 为空）。

## 3. 项目进展

今日合并/关闭 12 个 PR，主要推进方向如下：

**桌面端整合（重要）**
- **PR #7550** [CLOSED] `feat(desktop): bring native macOS, Windows and Linux hosts into nanobot` — 将三个原生桌面宿主迁入本仓库，使 Windows 标题栏与 WebUI 工具栏的联动改动可在单个 PR 内构建、测试与评审。这是架构层面的实质性推进。（https://github.com/HKUDS/nanobot/pull/7550）

**Agent 能力增强**
- **PR #7577** [CLOSED, p1] `feat(agent): encourage follow-through within the authorized scope` — 调整共享提示，使助手在下一步已获授权时主动推进，同时明确"征求意见"不等于"授权行动"。（https://github.com/HKUDS/nanobot/pull/7577）
- **PR #7573** [CLOSED] `feat(agent): let delegated tasks wait for a user reply between runs` — 委派任务可在两次运行之间释放 worker 槽位并向用户提问（如预算超限场景），且"预算答复"不等于"购买授权"。（https://github.com/HKUDS/nanobot/pull/7573）

**稳定性修复**
- **PR #7582** [CLOSED, p0] `fix(cron): keep Dream run history across gateway restarts` — 修复每次网关启动重建 Dream 状态导致历史记录丢失的问题（作者部署中一次重启清除了 20 条 Dream 运行记录），对应 Issue #7100。（https://github.com/HKUDS/nanobot/pull/7582）
- **PR #7584** [CLOSED, security] `fix(exec): stop blocking PowerShell Format-Table and other display cmdlets` — 受限模式下 `format` 拒绝规则误伤 `Format-Table` 等显示类 cmdlet。（https://github.com/HKUDS/nanobot/pull/7584）

**WebUI 细节修复**
- **PR #7566** [CLOSED] 修复移动端 More 按钮高亮偏心与点击后残留（#7556）。（https://github.com/HKUDS/nanobot/pull/7566）
- **PR #7569** [CLOSED] 修复 Remote connections 视图下 More 菜单显示活跃圆点（#7568）。（https://github.com/HKUDS/nanobot/pull/7569）
- **PR #7576** [CLOSED] 将全宽搜索高亮轮廓收窄为消息列内指示器（#7564）。（https://github.com/HKUDS/nanobot/pull/7576）
- **PR #7583** [CLOSED] 重构组件画廊、清理过期预览并新增每日 Pages 部署。（https://github.com/HKUDS/nanobot/pull/7583）

**测试与 CI**
- **PR #7570** [CLOSED] 合并冗余测试以缩短 CI 墙钟时间，覆盖 Python/pytest、Vitest、Playwright、bun test 四套套件。（https://github.com/HKUDS/nanobot/pull/7570）
- **PR #7571** [CLOSED] 修复 WebUI 浏览器测试在 Markdown 渲染前的竞态失败。（https://github.com/HKUDS/nanobot/pull/7571）

**待合并中的重要 PR**
- **PR #7580** [OPEN] `fix(webui): render Markdown images with sandbox-prefixed paths` — 对应今日 Issue #7575，修复表格中图片渲染为空单元格。（https://github.com/HKUDS/nanobot/pull/7580）
- **PR #7508** [OPEN, 创建于 12-22] `feat(agents): delegate work to named agents across conversations` — 具名 agent 可拥有独立指令、项目、模型预设、记忆与工具限制，跨会话委派工作。（https://github.com/HKUDS/nanobot/pull/7508）

**整体前进幅度评估**：桌面端整合与 Agent 委派/追问能力为本周两次级别跨越；Dream 历史持久化属 P0 稳定性补丁。合并/关闭率（12/17）显示维护吞吐健康。

## 4. 社区热点

按评论数排序的讨论焦点：

1. **Issue #7556** [CLOSED] 移动端 More 按钮高亮偏心 — 5 条评论，good first issue，当日由 PR #7566 修复，贡献者 @ADAMAMZAR 参与定位额外间隙。（https://github.com/HKUDS/nanobot/issues/7556）
2. **Issue #7578** [OPEN, p1] 压缩流程二次方候选扫描 — 4 条评论，`_fitting_prefix` 在超预算会话中近乎不可成功且单核持续忙等。（https://github.com/HKUDS/nanobot/issues/7578）
3. **Issue #7567** [OPEN] 点击下箭头后平滑跟随流式回复 — 4 条评论；承接 Discussion #7193，特别提及"桌面端快速模型"场景。（https://github.com/HKUDS/nanobot/issues/7567）
4. **Issue #7100** [CLOSED] Dream/Heartbeat 重启后丢失运行历史 — 2 条评论，已由 PR #7582 修复。（https://github.com/HKUDS/nanobot/issues/7100）
5. **Issue #7572** [OPEN] 移除子代理面板标题旁重复加载动画 — 2 条评论。（https://github.com/HKUDS/nanobot/issues/7572）

**诉求分析**：热点集中在 **WebUI 交互打磨**（流式回复跟随、移动端触摸反馈、重复 spinner）与 **可观测性/性能诊断**（#7578 附带了 utime/stime、CPU 温度等完整现场数据）。流式回复跟随（#7567）本质是"用户阅读长回复时被自动滚动打断"的体验痛点，与 #7556/#7572/#7576 共同指向 WebUI 会话视图的细节成熟度，是当前社区投入最集中的战地。

## 5. Bug 与稳定性

按严重程度排列：

**P1 — 性能退化/资源耗尽（无 fix PR）**
- **Issue #7578** [OPEN] 压缩流程 `_fitting_prefix` 二次方候选扫描：0.5.1 版本下网关单个 worker 线程单核 100% 持续 25 分钟以上，观测两次（load 1.1–1.4，CPU 84 °C），utime 549s vs stime 20s，纯用户态、无 I/O。且报告指出在远超预算的会话中该路径"永远无法成功"。今日未见到关联 fix PR。（https://github.com/HKUDS/nanobot/issues/7578）

**Bug — 本地触发器误报模型失败（无 fix PR）**
- **Issue #7579** [OPEN] 成功的静默检查被报为失败：检查已完成并保存 `pending=false` 检查点，但 WebUI 显示 "No fi…" 错误。属信号语义错误，可能误导自动化流水线判断。（https://github.com/HKUDS/nanobot/issues/7579）

**Bug — 图片渲染丢失（有 fix PR #7580，待合并）**
- **Issue #7575** [OPEN] 模型在 Markdown 中写入 `sandbox:` 前缀时，WebUI 丢弃本地图片，表现为四个空表格单元格；文件实际存在且 `read_file` 返回绝对路径，仅移除前缀即可恢复。根因为网关在渲染前跳过该路径。（https://github.com/HKUDS/nanobot/issues/7575）→ **PR #7580**（https://github.com/HKUDS/nanobot/pull/7580）

**Bug — 已修复（今日关闭）**
- **Issue #7100** Dream/Heartbeat 网关重启后丢失运行历史、上次运行时间与状态（回归对比：普通定时任务在相同条件下保留历史）。→ **PR #7582**（p0）（https://github.com/HKUDS/nanobot/issues/7100）
- **Issue #7563** 浅色模式下顶栏连接圆点在已连接时仍为灰色（悬停显示 "Connected"），根因是 `ConnectionBadge` 在状态色之后应用调用方 `className`。（https://github.com/HKUDS/nanobot/issues/7563）
- **Issue #7564** Ctrl+K 搜索跳转后焦点轮廓横跨整个窗口。（https://github.com/HKUDS/nanobot/issues/7564）→ **PR #7576**
- **Issue #7568** Remote connections 页 More 按钮显示活跃圆点但菜单无勾选项，根因 `hasSurfaceBreadcrumb` 复用了 `remote` 视图。（https://github.com/HKUDS/nanobot/issues/7568）→ **PR #7569**
- **Issue #7555** `reasoningEffort: "none"` 在 Claude Opus 5.5/5.6 与 Sonnet 5.5/5.6 上每次请求均 400（同设置在其他型号可用）。（https://github.com/HKUDS/nanobot/issues/7555）
- **Issue #7556** 移动端 More 按钮高亮偏心并滞留。（https://github.com/HKUDS/nanobot/issues/7556）→ **PR #7566**

**稳定性净变化**：今日关闭 6 个 Bug 类 Issue，新开 2 个（#7578、#7579），其中 1 个为 P1 性能问题，需跟踪。

## 6. 功能请求与路线图信号

| 请求 | Issue | 状态与判断 |
|---|---|---|
| WebUI 流式回复平滑跟随（点击下箭头后） | [#7567](https://github.com/HKUDS/nanobot/issues/7567) | OPEN；承接 Discussion #7193，另有用户建议"在消息列内保留搜索命中指示器"。属会话阅读体验主线，**有望近期纳入**。 |
| 搜索跳转时高亮匹配文本 | [#7581](https://github.com/HKUDS/nanobot/issues/7581) | OPEN；明确标注为 #7576 的 follow-up，来自 @chengyongru 的评审建议，属 #7576 的自然下一步，**纳入概率较高**。 |
| 压缩算法候选扫描优化 | [#7578](https://github.com/HKUDS/nanobot/issues/7578) | OPEN, p1, good first issue；既是 Bug 也是算法改造请求，**建议优先排期**。 |
| 移除子代理面板重复 spinner | [#7572](https://github.com/HKUDS/nanobot/issues/7572) | OPEN, good first issue；纯 UI 清理。 |
| `sandbox:` 前缀图片渲染 | [#7575](https://github.com/HKUDS/nanobot/issues/7575) | OPEN；已有 **PR #7580** 待合并，**可随下一版本落地**。 |
| web_search 提供方选择器增加 Ateve 键控选项 | [#7554](https://github.com/HKUDS/nanobot/issues/7554) | OPEN；诉求是避免用户通过 MCP 暴露第二个搜索工具造成 prompt 内"两个竞争搜索工具"。属 provider 生态扩展，**需评估**。 |
| Protoface provider 配置与发现 | [#7574](https://github.com/HKUDS/nanobot/issues/7574) | CLOSED；OpenAI 兼容 API（`https://llm.protoface.com/v1`，`/models` 发现），请求作为具名 provider 提供默认值。 |
| 具名 agent 跨会话委派 | [PR #7508](https://github.com/HKUDS/nanobot/pull/7508) | OPEN（12-22 起）；与 #7573 的"委派任务暂停等用户回复"形成组合能力，是**多 agent 工作流方向上最值得关注的待合并特性**。 |

## 7. 用户反馈摘要

**真实使用场景**
- **移动端聊天**：用户在手机上打开会话后点击右上角 More，关注触摸高亮的视觉反馈（#7556）。
- **桌面端流式长回复**：阅读过程中被自动滚动打断，需要"回到底部"并继续跟随（#7567，关联 Discussion #7193 的快速模型示例）。
- **自动化文档巡检**：已有用户编写本地触发器，在分支变更后检查项目文档是否需要更新，无事发生时应保持静默（#7579）——说明"本地触发 + 静默成功"已是生产化用法。
- **图片交付**：助手在 Markdown 表格中以 `sandbox:/workspace/chart.png` 引用工作区截图，期望内联渲染（#7575）。
- **多网搜索工具冲突**：已有 Ateve 账户的用户不得不经 MCP 暴露第二个工具，导致 prompt 中出现两个竞争搜索工具（#7554）。
- **自建网关运维**：用户在重启网关后发现 20 条 Dream 运行记录被清除，并对比普通定时任务行为定位回归（#7100）。

**满意/肯定信号**
- 多个 good first issue 当日即被社区贡献者修复并关闭，说明入门友好度与响应速度获得正反馈；#7556 的修复 PR 公开致谢社区成员 @ADAMAMZAR 对触摸反馈的对比分析。

**不满意信号**
- P1 性能问题报告者提供了完整的 CPU/IO 现场数据并两次复现，暗示该路径长期阻塞且难以靠重试规避（#7578）。
- 静默检查被误报为模型失败，可能导致用户对自动化任务可信度产生疑虑（#7579）。
- 浅色模式连接状态圆点与远程连接页 More 按钮指示点存在"视觉状态与实际状态不一致"，属一类重复出现的前端状态表达缺陷（#7563、#7568）。

## 8. 待处理积压

**需维护者优先关注**

1. **Issue #7578** [OPEN, p1] 压缩 `_fitting_prefix` 二次方扫描 — 今日新开但定为 p1，描述完整（两次复现、负载与 CPU 数据），目前无 fix PR。建议在下一周期确认并指派。https://github.com/HKUDS/nanobot/issues/7578
2. **PR #7508** [OPEN] 具名 agent 跨会话委派 — 自 12-22 起处于待合并状态，改动面较大（指令、项目、模型预设、记忆、工具限制），建议明确评审结论或拆分策略。https://github.com/HKUDS/nanobot/pull/7508
3. **Issue #7567** [OPEN] 流式回复平滑跟随 — 4 条评论、与 Discussion #7193 关联，是当前讨论第二热的功能请求，尚无 PR。https://github.com/HKUDS/nanobot/issues/7567
4. **Issue #7554** [OPEN] web_search 增加 Ateve 键控选项 — 创建于 12-23，至今 0 评论，属外部集成方主动提交，建议至少给出可行性反馈。https://github.com/HKUDS/nanobot/issues/7554
5. **Issue #7579** [OPEN] 本地触发器静默检查误报 — 影响自动化场景可信度，尚无 fix PR。https://github.com/HKUDS/nanobot/issues/7579
6. **PR #7580** [OPEN] 当日后提交且同日有对应 Issue #7575，建议尽快合并以关闭该 Bug。https://github.com/HKUDS/nanobot/pull/7580

**待合并 PR 共 5 个**（含上述 #7580、#7508，另 #7585 品牌小写修正与 #7586 测试断言清理），整体积压量可控，未见长期僵尸 PR。

---
*说明：本日报仅基于所提供 GitHub 数据生成，未包含数据源之外的日期、指标或链接。部分条目（如 PR 评论数）在原始数据中为 `undefined`，故社区热度以 Issue 评论数为依据。*

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报（2026-12-24）

## 1. 今日速览

项目今日处于高强度活跃状态：过去 24 小时内 50 条 Issue 更新（44 条新开/活跃、6 条关闭）、50 条 PR 更新（36 条待合并、14 条已合并/关闭），并连续发布 3 个版本（含正式版 **v1.1.0 "The Marquee Release"** 与 2 个 canary 构建）。最突出的信号是 **v1.1.0 正式版落地**，其自 v1.0.0 以来累计约 9,880 commits、约 2,250 个合并 PR、~810 个 Issue 关闭、850+ 贡献者，规模增长显著。与此同时，今日新增/活跃问题高度集中在 **Desktop 客户端**（连接/会话/聊天输入）与 **多 profile 后端环境**，说明 v1.1.0 新 UI 与大版本改造正在带来一批回归与配置迁移问题。整体判断：**发布节奏健康、贡献度旺盛，但客户端稳定性与主版本回归是当前维护重点**。

---

## 2. 版本发布

### v1.1.0 — The Marquee Release（2026-12-23，正式版）
- 发布说明：`Hermes Agent v1.1.0 — The Marquee Release`，标注发布日期 2026-12-23。
- 自 v1.0.0 起累计：约 9,880 commits、约 2,250 merged PRs、约 12,850 files changed、约 993,000 insertions / 约 435,000 deletions、约 810 issues closed、850+ contributors。
- 说明文中将 v1.0 定位为 "put Hermes on Olympus" 的里程碑，v1.1.0 为其"Marquee"续作。
- **注意**：所给材料中未包含 v1.1.0 的逐条更新日志、破坏性变更清单或迁移注意事项，无法据此展开；但下文多个 Bug 报告直接指向「升级到新版 Desktop 重设计 UI 之后」出现的回归，可作为升级风险的间接证据，建议维护者在发布说明中显式补充迁移指引。

### canary.20261224T064601Z-v1.1.0（2026-12-24）
- 标题：`Hermes Agent v1.1.0+canary.20261224T064601Z`。
- 含 Downloads 章节：**Hermes Desktop / macOS / Apple Silicon (M-series) / DMG**（材料中链接被截断）。
- 其余构建矩阵（Windows/Linux 等）在所给材料中未展示。

### canary.20261223T203905Z-v1.1.0（2026-12-23）
- 标题：`Hermes Agent v1.1.0+canary.20261223T203905Z`，同日稍早的 canary 构建，同样含 Desktop macOS Apple Silicon DMG 下载。

**发布节奏评价**：正式版 + 双 canary 的滚动分发模式运行正常，日构建链路无明显中断。

---

## 3. 项目进展

今日已合并/关闭的 PR（CLOSED）共 14 条，从已披露的条目看，修复与性能优化占主导：

| PR | 主题 | 意义 |
|---|---|---|
| [#175756](https://github.com/NousResearch/hermes-agent/pull/175756) | `perf(checkpoints)`：移除 warm checkpoint 取点中的冗余 `git` 进程 | 4,000 文件项目上每次编辑回合从 13 个 `git` 子进程减少重复计算；对**编辑器回合延迟**和高频自动检查点场景收益直接 |
| [#175757](https://github.com/NousResearch/hermes-agent/pull/175757) | `perf(skills)`：`skill_view` 对已稳定 `SKILL.md` 做 stat 而非全量读取 | 修复"每次调用都遍历所有 skill root 打开并读取每个 `SKILL.md`"的浪费，**大技能库用户**受益明显（与仍开放的 #175908 属同一优化主题） |
| [#174777](https://github.com/NousResearch/hermes-agent/pull/174777) | `fix(sdk)`：保留 SDK 插件之外的 legacy hooks / wrappers 行为 | 修复 #173060 引入的兼容性回归：启用任一 SDK 插件会改变无关 legacy `tool_execution` wrapper 的 `next_call(modified_args)` 行为——**插件生态互操作性**关键修复 |
| [#175850](https://github.com/NousResearch/hermes-agent/pull/175850) | `fix(desktop)`：将文件预览中的 Cmd/Ctrl+A 限定为文件正文 | 解决只读 Markdown / Shiki 源码预览无焦点祖先导致全选错误的问题（对应 Issue #144813，参考旧 PR #144893） |
| [#175848](https://github.com/NousResearch/hermes-agent/pull/175848) | `fix(desktop)`：Ctrl+Tab 与 Cmd+1..9 覆盖所有可见 pane 区域 | 侧栏（Overview/Files/Review）与底部工具面板（Terminal/Logs）此前无法用键盘切换，属 **Desktop 键盘可达性**补齐（#175772 的姊妹修复） |
| [#175911](https://github.com/NousResearch/hermes-agent/pull/175911)、[#175687](https://github.com/NousResearch/hermes-agent/pull/175687) | `fmt(js)` 自动格式化（hermes-seaeye bot 自动生成，CI 通过后 squash 自动合并） | 表明**自动化维护流水线**运转正常，减少人工 lint 负担 |

**整体推进评估**：今日合并以"性能微调 + Desktop 交互回归修复 + 插件兼容性修复"三线并行，属维持性改进而非功能跨越；配合 v1.1.0 发布，项目功能性增量主要集中在正式版本身。另有 36 条 PR 待合并，含多条 P2 修复，合入速度将是本周健康度观察重点。

---

## 4. 社区热点

### 讨论最活跃的 Issues（按评论数）

1. **[#174894](https://github.com/NousResearch/hermes-agent/issues/174894)（OPEN, P1, bug, 9 评论, 👍1）** — 次要（非启动）profile 的插件宿主无法导入依赖：`PluginHost._env()` 丢弃了 PM runtime 的 site-packages，导致子进程 `PYTHONPATH` 缺失（`ModuleNotFoundError: ruamel` → HTTP 502）。报告者称在 macOS 上执行 `hermes update`（`v1.0.8+607.g7945d56` → `v1.0.8+1417.gc8a7fdd`）后，仪表盘对次要 profile 插件的每个请求都失败。**这是今日唯一 P1**，涉及多 profile 架构的环境隔离缺陷。

2. **[#142296](https://github.com/NousResearch/hermes-agent/issues/142296)（OPEN, P2, perf, 8 评论）** — Windows Desktop 放弃多路复用 gateway 冷启动：固定的 60 秒 `gateway ensure` 截止时间，而 READY 需等待所有串行连接的次要 profile。报告者在单 gateway 多路复用约 21 个 profile 的 Windows 主机上，每次冷启动都出现 `Gateway starting (deadline)` 并需要手动 Retry。**规模化管理多个 profile 的用户体验瓶颈**，且已挂起约两个月（创建于 2026-10-20）。

3. **[#166375](https://github.com/NousResearch/hermes-agent/issues/166375)（OPEN, P2, 6 评论, 👍1）** — Desktop 重启后显示 0 个本地 agent、不同安装显示 "Same backend"；设置中 "This device" 仍显示 Connected。Redesigned UI 更新 + PC 重启后本地 agent 从 Chats → Agents 消失。

4. **[#143643](https://github.com/NousResearch/hermes-agent/issues/143643)（OPEN, P2, 6 评论）** — MiniMax provider 的模型选择器永不显示实时模型目录：`models_url` 未设置、`/anthropic/models` 返回 404，始终只显示静态列表（`MiniMax-M3`, `M2.7`, `M2.5`, `M2.1`, `M2`），无法发现 `M3.1` 等新模型。**新模型上线即不可用**的 provider 集成问题（自 2026-10-23 起挂起）。

5. **[#175396](https://github.com/NousResearch/hermes-agent/issues/175396)（OPEN, P2, 6 评论）** — Desktop 在插件更新重新物化 desktop 半区后丢失用户显式启用决定（`hermes-genui` v0.4.1，pinned `4ef4780c`），需重新 toggle。**统一 agent+desktop 包的前提/配置持久化**问题。

### 讨论最活跃的 PR
所给数据中 PR 评论数均标注为 `undefined`，无法按评论量排序；从标签看，待评审焦点集中在 `#174918`（会话持久化损坏载荷）、`#175766`（cron 图片投递）、`#175523`（Windows Store 更新阻塞）、`#175910`（切换 agent 后恢复浏览器预览）。

### 诉求分析
热点呈现两条主线：**（1）多 profile / 多机器规模化使用下的配置一致性与启动可靠性**（#174894、#142296、#166375、#175396），用户已从单机单 profile 走向"一个 gateway 管 20+ profile、本地+远程并存"的重度用法，暴露了路径、超时、路由与权限记忆的边界假设；**（2）长尾 provider 与插件生态的集成完整性**（#143643、#174777、#150793）。反应数普遍偏低（最多 👍1），说明关注者集中的是小众但阻塞性的重度用户群。

---

## 5. Bug 与稳定性

按严重程度排列（含修复 PR 状态判断）：

### P1（最高优先级）
- **[#174894](https://github.com/NousResearch/hermes-agent/issues/174894)（OPEN, 9 评论）** — 次要 profile 插件宿主缺 `PYTHONPATH` → `ModuleNotFoundError: ruamel` → 502。**影响面**：所有使用多 profile 且依赖插件的用户，更新后即触发。**Fix PR**：今日披露的 PR 列表中未见对应修复，**尚无 fix PR**，建议最高优先处理。

### P2（重要）
- **[#175875](https://github.com/NousResearch/hermes-agent/issues/175875)（OPEN，今日新开）** — MCP 连接卡的 OAuth 登录把 `redirect_uri` 指向 Hermes 主机 loopback（`http://127.0.0.1:<port>/callback`），**远程客户端无法完成登录**。涉及 auth/webapp，**暂无 fix PR**。
- **[#175877](https://github.com/NousResearch/hermes-agent/issues/175877)（OPEN，今日新开, 3 评论）** — Desktop composer "Change working directory" 在既有 workspace 会话上失败（`not_found` → "Session revision unavailable"），无法把在默认工作目录启动的聊天迁移到项目。**暂无 fix PR**。
- **[#175890](https://github.com/NousResearch/hermes-agent/issues/175890)（OPEN，今日新开）** — **回归**：队列消息等待中，空输入框按第二次 Enter 又变成中断当前回合，而非将排队消息注入运行中的 turn（#129010，2026-09-30 合并，曾正确实现）。**暂无 fix PR**。
- **[#175888](https://github.com/NousResearch/hermes-agent/issues/175888)（OPEN，今日新开）** — Desktop：点击消息框中的 `@`/拖入文件 chip 的文字后，**此后所有输入丢失**（输入框仍可用但字符不显示）。数据丢失型交互 bug，**暂无 fix PR**。
- **[#175871](https://github.com/NousResearch/hermes-agent/issues/175871)（OPEN，今日新开）** — 命名 profile 误报 "Anthropic OAuth expired"：当 `CLAUDE_CODE_OAUTH_TOKEN` 仅存在于进程环境变量时；实际旧 turn 正常完成，提示需要不必要的登录。**暂无 fix PR**。
- **[#142296](https://github.com/NousResearch/hermes-agent/issues/142296)（OPEN, 8 评论，2026-10-20 起）** — 见上文 gateway 60s 冷启动截止。**积压最久的 P2 性能问题之一**，暂无 fix PR。
- **[#166375](https://github.com/NousResearch/hermes-agent/issues/166375)（OPEN, 6 评论，2026-12-08 起）** — 重启后本地 agent 消失、不同安装显示 "Same backend"。**暂无 fix PR**。
- **[#143643](https://github.com/NousResearch/hermes-agent/issues/143643)（OPEN, 6 评论，2026-10-23 起）** — MiniMax 静态模型列表、`/anthropic/models` 404。**暂无 fix PR**。
- **[#175396](https://github.com/NousResearch/hermes-agent/issues/175396)（OPEN, 6 评论，2026-12-23）** — 插件更新后丢失显式启用决定。**暂无 fix PR**。
- **[#152228](https://github.com/NousResearch/hermes-agent/issues/152228)（OPEN, 4 评论，2026-11-09 起）** — 将 This device 提升为 primary 后 Desktop 仍启动旧远程（stale v1 `connection.json` 路由），窗口同时声称 This device 是 primary。**暂无 fix PR**。
- **[#174227](https://github.com/NousResearch/hermes-agent/issues/174227)（OPEN, 3 评论，2026-12-21）** — prepared-submission journal 永不退役已被 gateway 接受并应答的发送条目（`prepared-submissions-<sha256(origin)>.json` 无过期、跨会话累积），导致已投递的图片消息长期残留为 "Restore image draft" 行，恢复时 404（New window 后最严重）。**暂无 fix PR**。
- **[#155986](https://github.com/NousResearch/hermes-agent/issues/155986)（OPEN, 2 评论，2026-11-15，v0.23.1 上报）** — Hosted Bot-Mode 房间永久静默：策略 transcript 剪枝掉了 token 仍被保留的 `turn.settled` 引用的 `message.user`（`member.unavailable` / `prepare_failed`："turn.settled references no matching user discussion"）。**暂无 fix PR**。

### P3 / 其他
- **[#150793](https://github.com/NousResearch/hermes-agent/issues/150793)（OPEN, needs-decision, 2026-11-07）** — **安全类**：A2A 插件既不签自己的 Agent Card 也不校验对端签名，伪造对端卡片被静默接受；引 A2A v1.0 §8.4（RFC 7515 JWS over RFC 8785 JCS-canonicalised card）。标记 `needs-decision`，**需项目方在安全策略上做决定**，暂无 fix PR。
- **[#166358](https://github.com/NousResearch/hermes-agent/issues/166358)（OPEN, 2 评论，2026-12-08）** — `apps/desktop/electron/updater/checkout-source.test.ts` 在干净 `main` 上确定性失败（fixture HEAD 已含 channel target，held=downgrade），是 5040 个测试中唯一红灯，**污染源码检出 CI 信号**。**暂无 fix PR**。

### 已有修复 PR 的（已合并/关闭或待合并）
- 会话删除遇畸形 `payload_json` 抛 `JSONDecodeError` → **fix PR [#174918](https://github.com/NousResearch/hermes-agent/pull/174918)（OPEN，待合并）**。
- 只读文件预览 Cmd/Ctrl+A 越界 → **[#175850](https://github.com/NousResearch/hermes-agent/pull/175850) 已合并**。
- 侧栏/底部工具面板键盘切换不可达 → **[#175848](https://github.com/NousResearch/hermes-agent/pull/175848) 已合并**。
- SDK 插件破坏 legacy wrappers → **[#174777](https://github.com/NousResearch/hermes-agent/pull/174777) 已合并**。
- Windows Microsoft Store 更新永远卡在 "Hermes is still finishing background work"（Desktop 的 ticket helper 进程不退出）→ **fix PR [#175523](https://github.com/NousResearch/hermes-agent/pull/175523)（OPEN，待合并）**。
- 切换 agent 后浏览器预览空白、刷新也无法恢复 → **fix PR [#175910](https://github.com/NousResearch/hermes-agent/pull/175910)（OPEN，待合并）**。
- 两个 `fmt(js)` 自动修复已合并（[#175911](https://github.com/NousResearch/hermes-agent/pull/175911)、[#175687](https://github.com/NousResearch/hermes-agent/pull/175687)）。

**稳定性结论**：今日新增 Bug 高度集中于 Desktop UI 交互（4 条）与客户端连接路由，且多为 P2；**14 条 P1/P2 开放问题中绝大多数尚无 fix PR**，#174894（P1）与安全类 #150793 应优先。

---

## 6. 功能请求与路线图信号

| 需求 | Issue/PR | 判断 |
|---|---|---|
| **插件向单条终端命令提供密钥**（Docker 沙箱优先） | [#175829](https://github.com/NousResearch/hermes-agent/issues/175829)（OPEN，今日新开，P3, security/gateway/auth；需求来自 `pjrobot/vw-exec`，用 Vaultwarden 运行单命令） | 已有明确外部用例，但需安全设计审议（`needs-decision` 类），**纳入近期版本概率中等偏低** |
| **Desktop/Webapp 状态栏显示会话花费** | [#175872](https://github.com/NousResearch/hermes-agent/issues/175872)（**已 CLOSED**，P3） | 状态栏已有 context、cache hit、tokens/s、turn/session timer，唯独缺美元成本，属低成本补齐；**已关闭，需确认关闭原因（重复/已实现/暂缓）** |
| **降低 Hermes Mobile iOS 部署目标**（当前需 iOS 26.0，Android `minSdk` 32） | [#171629](https://github.com/NousResearch/hermes-agent/issues/171629)（OPEN，4 评论，2026-12-17，P3） | iOS 17/18 设备连下载都做不到，属**覆盖面硬门槛**，有实际用户呼声，**值得纳入移动端下一里程碑** |
| **Webhook 投递恢复已关闭会话（`resume_session`）** | **[#175891](https://github.com/NousResearch/hermes-agent/pull/175891)（OPEN PR，今日新开）** | **最明确的路线图信号**：webhook 路由新增 `resume_session`（默认 `false`），解决"投递响应后会话即关闭、后续内部 turn 无处可去"的问题；**若合并，将进入下一版本** |
| **大技能库编辑后的刷新加速** | \[#175908\](https://github.com/NousResearch/hermes-agent/pull/175908)（OPEN PR，Hermes Evolution R&D Factory，P3） | 名称仅属于一个 skill 时不再走共享名称的同一比较路径；与已合并的 #175757 构成**技能系统性能续作** |
| **Kanban 完成判定：合并 PR 无必需检查** | [#175895](https://github.com/NousResearch/hermes-agent/pull/175895)（OPEN PR） | 修复"分支规则报告零必需检查时拒绝已合并 PR，CLI 只报未知 ID/终态"及**仓库改名导致 owner/repo 契约不匹配** |
| **Review-lane 再移交时携带 implementer 溯源** | [#175913](https://github.com/NousResearch/hermes-agent/pull/175913)（OPEN PR） | `request_review` 的 `review_requested` payload `implementer` 字段在 review profile 二次移交时被覆盖，属**多 agent 协作元数据完整性** |

**路线图信号小结**：#175891（webhook 会话恢复）与 #175829（插件级密钥注入）代表两个方向的演进——**事件驱动自动化**与**插件安全边界**；性能线（checkpoints、skills）持续由同一批贡献者（`kshitijk4poor`）与 "Hermes Evolution R&D Factory" 推进，呈稳定节律。

---

## 7. 用户反馈摘要

**真实痛点**
- **"更新即坏"的升级体验**（#174894、#175396、#166375）：多位用户描述在 `hermes update` 或 redesigned Desktop UI 更新后功能失效——次要 profile 全部 502、显式启用的插件退回 disabled、本地 agent 干脆消失。用户的核心不满不是功能缺失，而是**升级后既有配置与决策不被保留**。
- **规模化 profile 管理的静默失败**（#142296）：一位用户以约 21 个 profile 复用单 gateway，每次冷启动都要手动 Retry；"gateway 是健康的，只是 READY 发得太晚"——指向超时策略与就绪语义不匹配。
- **配置/路由的"幽灵状态"**（#152228、#175877、#175871）：窗口声称 This device 是 primary 而实际仍在用旧 remote；会话无法换工作目录；OAuth 提示已过期但 turn 正常跑完。用户反复描述的是一种**UI 声称与真实后端不一致**的信任损耗。
- **输入丢失与消息残留**（#175888、#175890、#174227）：点文件 chip 后打字无反应；第二次 Enter 变成中断；已发送图片长期显示为"恢复草稿"且恢复时 404。这些是**直接影响主对话流程的挫败点**。
- **provider 新模型不可用**（#143643）：MiniMax 用户只能从静态列表选型，`M3.1` 上线后无法被发现，`/anthropic/models` 404——集成是"半活的"。

**典型使用场景（来自 issue 描述）**
- 多 profile + 单 gateway 的 **Windows 桌面重度使用者**（21 profiles）；
- **macOS 桌面 + 仪表盘 + 插件开发**（`conduit_pu…` 插件、`hermes-genui` 桌面半区）；
- **cron 定时任务投递**：含 Markdown 图片（每日画作摘要、带图表的新闻简报）的定时任务当前以裸 Markdown 文本到达（#175766）；
- **远程客户端 + MCP/连接卡登录**（#175875，浏览器与 Hermes 不在同一台机器）；
- **插件开发者生态**：`pjrobot/vw-exec` 用 Vaultwarden 单命令注入密钥（#175829）；A2A 插件使用者关心对端卡片签名校验（#150793）；
- **Android/iOS 移动端尝试者**（#171629）。

**满意/正面信号**
- v1.1.0 的规模数据（850+ 贡献者、~810 issues closed）与自动化流水线（bot 自动格式化 PR 自动合并、单一红灯测试被精确定位为 5040 中的 1 个）显示项目治理与 CI 纪律良好。
- 性能类反馈以"具体数字 + 机制描述"呈现（13 个 `git` 进程/编辑回合、8 个 no-op 回合；每次 `skill_view` 全量读 `SKILL.md`），说明贡献者群体在**定量性能工程**上协作顺畅。

**不满意信号**
- 多条 P2 问题自 10 月/11 月起仍 OPEN 且无 fix PR（#142296、#143643、#152228、#150793），用户重复评论催促但无维护者回复的迹象；
- Desktop 回归密集出现在 v1.1.0 UI 改造之后，易形成"新 UI 不如旧 UI"的观感。

---

## 8. 待处理积压

### 长期未解决的 P1/P2（建议优先触碰）
| Issue | 创建日 | 挂起时长 | 说明 |
|---|---|---|---|
| [#142296](https://github.com/NousResearch/hermes-agent/issues/142296)（P2, perf） | 2026-10-20 | ~2 个月 | Windows 多 profile gateway 60s 冷启动截止，8 评论，无 fix PR |
| [#143643](https://github.com/NousResearch/hermes-agent/issues/143643)（P2） | 2026-10-23 | ~2 个月 | MiniMax 无实时模型目录，6 评论，无 fix PR |
| [#150793](https://github.com/NousResearch/hermes-agent/issues/150793)（P3, 安全, needs-decision） | 2026-11-07 | ~1.5 个月 | A2A Agent Card 不签名不校验，伪造卡片被静默接受；**需项目方安全决策** |
| [#152228](https://github.com/NousResearch/hermes-agent/issues/152228)（P2） | 2026-11-09 | ~1.5 个月 | 提升 This device 后仍启动旧远程（stale v1 connection.json） |
| [#155986](https://github.com/NousResearch/hermes-agent/issues/155986)（P2） | 2026-11-15 | ~1.3 个月 | Bot-Mode 房间因 transcript 剪枝引用断裂而永久静默（v0.23.1 上报，需确认 v1.1.0 是否仍复现） |
| [#166358](https://github.com/NousResearch/hermes-agent/issues/166358)（P2） | 2026-12-08 | ~2 周 | 唯一红灯测试阻塞干净 `main` 的源码检出 CI |
| [#166375](https://github.com/NousResearch/hermes-agent/issues/166375)（P2） | 2026-12-08 | ~2 周 | 重启后本地 agent 消失 / "Same backend" |
| [#28833](https://github.com/NousResearch/hermes-agent/issues/28833)（CLOSED） | 2026-05-19 | ~7 个月 | 已关闭，标签含 `sweeper:incoherent`，反映清理机制在处理陈旧/不连贯报告 |

### 待合并 PR 队列
今日 36 条 PR 待合并，其中多条为 P2 修复（#174918 会话删除、#175766 cron 图片、#175523 Windows Store 更新、#175910 agent 切换预览、#175895 Kanban 完成）。**建议关注：**
- **[#175523](https://github.com/NousResearch/hermes-agent/pull/175523)**（Windows Store 更新恒失败）与 **[#175910](https://github.com/NousResearch/hermes-agent/pull/175910)**（预览丢失）影响面广、修复已就绪，适合尽快合入下一个 patch/canary。
- **[#175913](https://github.com/NousResearch/hermes-agent/pull/175913)**、**[#175895](https://github.com/NousResearch/hermes-agent/pull/175895)** 涉及内部协作/看板契约，需评审确认无副作用。
- **[#175891](https://github.com/NousResearch/hermes-agent/pull/175891)**（webhook `resume_session`）为功能新增，需明确默认值与配置文档。

### 观察项
- **#174894（P1）无 fix PR**：今日唯一 P1，且影响所有多 profile + 插件用户，是当前最高风险项，建议立即指派。
- **#175829、#150793 相关安全设计待决**：插件向单条命令注入密钥、A2A 卡片签名校验均涉及安全边界，建议合并为一个"插件信任模型"讨论议题，避免逐个 case 处理。
- **#171629 iOS 部署目标**：移动端覆盖面硬门槛，需产品侧给出是否支持 iOS 17/18 的明确答复。


</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报（2026-12-24）

## 1. 今日速览

今日项目更新量极低：过去 24 小时仅 1 条 Issue 更新（已关闭）、2 条 PR 更新（1 关闭 / 1 待合并）、0 个新版本。唯一实质内容是一份当日提交的代码审核汇总（#3507），报告了 0 个 Critical、4 个 Major、约 50 个 Minor 发现，审核基线为 `main` 分支 HEAD `3c9556ef`，且 4 个 Major 中有 4 个被降级处理（M-4/M-5 为非问题，M-6/M-7 降为 Minor）。社区互动信号接近于零：所有条目评论数与点赞数均为 0（PR 评论数数据缺失）。整体活跃度评估：**低**，项目当日处于"审核产出、无新功能合并"的状态，健康度取决于后续对这些审核发现的修复跟进。

## 2. 版本发布

今日无新版本发布（Releases 列表为空）。

## 3. 项目进展

今日关闭的 PR 为 **#1544**（[fix: merge PR #1514 #1513 #1512 #1510 #1509](https://github.com/sipeed/picoclaw/pull/1544)），作者 xuwei-xy。

- 内容：将 5 个已打开的修复类 PR（#1514、#1513、#1512、#1510、#1509）合并为一个修复集合。
- 状态说明：该 PR 创建于 2026-03-14，更新于 2026-12-24，属于**长期挂起的批量合并 PR 于今日被处理（CLOSED）**。数据中未提供具体修复条目与合并方式，因此无法确认其中哪些修复实际进入主干。
- 推进幅度评估：本次关闭是积压清理性质，而非新功能推进；当日无任何功能类 PR 合并。

## 4. 社区热点

今日无真正意义上的讨论热点——所有条目的评论数为 0（或数据缺失）、点赞数为 0。以下为先列出，仅供参考：

| 条目 | 类型 | 状态 | 作者 | 链接 |
|------|------|------|------|------|
| #3507 代码审核汇总 | Issue | CLOSED | wenyinos | [Issue #3507](https://github.com/sipeed/picoclaw/issues/3507) |
| #3502 channels 队列关闭竞态修复 | PR | OPEN | abu-tahir-0 | [PR #3502](https://github.com/sipeed/picoclaw/pull/3502) |
| #1544 批量合并修复 PR | PR | CLOSED | xuwei-xy | [PR #1544](https://github.com/sipeed/picoclaw/pull/1544) |

诉求分析：#3507 的提交者是维护者/审核者视角的技术债务信号，而非外部用户需求；#3502 是开发者对并发稳定性的主动修复。两者都指向**代码质量与稳定性治理**，而非功能扩展。

## 5. Bug 与稳定性

按严重程度排列（数据仅来源于 #3507 汇总与该 PR）：

1. **Major（4 项）— 代码审核发现，无对应 fix PR 记录**
   - 来源：[Issue #3507](https://github.com/sipeed/picoclaw/issues/3507) 报告中列明 Critical 0 / Major 4 / Major 降级 4（M-4、M-5 判定为非问题，M-6、M-7 降级为 Minor），另含约 50 个 Minor 项。
   - 该 Issue 当日创建并当日关闭，评论数为 0，因此无法确认修复是否已落地。**风险提示：审核发现项的高量级与零跟进评论之间形成缺口。**
   - 审核方式为只读源码静态审核，采用 7 个并行子代理 + 跨领域扫描 + grilling 复核，基线 `main` HEAD `3c9556ef`。

2. **Medium / 并发竞态 — 已有关联 fix PR（待合并）**
   - [PR #3502](https://github.com/sipeed/picoclaw/pull/3502)（[stale] fix(channels): prevent enqueue race with worker queue closure），作者 abu-tahir-0，创建于 2026-12-16，更新于 2026-12-23，当前状态 **OPEN**，共 2 条 PR 更新区间。
   - 问题描述：channel worker 的退役与出站入队并发发生。`UnregisterChannel`（`pkg/channels/manager.go`）与 `StopAll` 关闭 `w.queue` 和 `w.mediaQueue` 时，三个发送点仍可能正在进行入队，从而产生竞态。
   - 严重性影响：可能引发 panic 或消息丢失；该 PR 标题带 `[stale]` 标记，结合 2026-12-16 创建至今仍未合并，存在被自动清理的风险，建议维护者优先 review。

## 6. 功能请求与路线图信号

今日数据中**未出现任何用户提出的功能请求**（无 feature request 类 Issue，无新功能 PR）。路线图信号仅间接体现为：

- 审核汇总（#3507）与小 bug 修复（#3502）主导今日内容，表明项目当前阶段重心在**质量收敛、技术债清理**，而非功能扩张。
- 结合 #3502 的 channels 并发问题，可预期下一版本若有改动，方向会落在 channel 管理器（`pkg/channels/manager.go`）的生命周期与关闭顺序上。

## 7. 用户反馈摘要

今日 Issues/PR 评论数据为空（0 评论或数据缺失），**无法提炼真实用户痛点、使用场景或满意度信息**。唯一可读的用户侧信号是 #3502 标题中的 `[stale]` 标记——它通常意味着提交者的 PR 长期无人响应，反映的是**贡献者体验层面的反馈**：外部贡献者的修复可能因 review 延迟而失效。

## 8. 待处理积压

| 条目 | 问题 | 建议 |
|------|------|------|
| [PR #3502](https://github.com/sipeed/picoclaw/pull/3502) | channels 队列关闭竞态修复，OPEN 且带 `[stale]` 标记，创建已逾一周，0 评论 | 优先 review 合并，避免并发稳定性补丁因 stale 失效 |
| [Issue #3507](https://github.com/sipeed/picoclaw/issues/3507) | 4 Major + ~50 Minor 审核发现当日即被关闭，0 评论，未见后续跟踪条 | 建议拆分为可执行子任务并建立跟踪 Issue，明确各项的责任与排期 |
| [PR #1544](https://github.com/sipeed/picoclaw/pull/1544) | 挂起约 9 个月（2026-03-14 → 2026-12-24）后关闭，聚合了 5 个修复 PR | 建议补充分类说明，确认 #1514/#1513/#1512/#1510/#1509 是否已全部落地或被覆盖 |

**维护者关注点**：当日所有条目的社区互动为零，若审核发现项缺少后续跟踪，#3507 的产出可能无法转化为实际修复；同时唯一活跃的修复类 PR 携带 stale 标记，存在质量工作被自动流程吞掉的风险。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报 · 2026-12-24

> 数据来源：qwibitai/nanoclaw GitHub 活动数据（过去 24 小时）
> 说明：全部 Issues（5/5）与大部分 PR 的评论数、👍 数均显示为 0 或未定义，因此"讨论活跃度"仅能依据更新量与关联关系判断。

---

## 1. 今日速览

- 项目今日处于**高活跃度维护状态**：24 小时内 5 条新 Issue、16 条 PR 更新，无新版本发布。
- 当日主线是**安全加固（hardening）**：同一贡献者 Zechariah-0703 一次性提交 4 条 hardening Issue 与 4 条对应修复 PR，覆盖 session SQLite 邮箱、provider 挂载、项目文档目录、审批卡片四类攻击面。
- 7 条 PR 在今日关闭/合并，其中包含 1.1.0 插件模板支持、时区解析钩子、Agent Runner 记忆中继等人气功能，代码库在功能面与安全面同步推进。
- 唯一非安全类新 Bug 是 WhatsApp HD 图片被 agent 收到两次（#4746），尚无对应 fix PR。
- 待合并队列 9 条，其中 4 条为今日新增安全补丁、1 条为镜像自动刷新机器人提交，**无阻塞性积压增长**。

---

## 2. 版本发布

今日无新版本发布。

---

## 3. 项目进展（今日已合并/关闭 PR）

| PR | 类型 | 推进内容 |
|---|---|---|
| [#4745](https://github.com/nanocoai/nanoclaw/pull/4745) | Feature（已关闭） | 模板/插件读取器在 1.0.0 之外新增 **Agent Plugins 1.1.0 `$schema`** 支持；此前所有 1.1.0 插件会被直接拒绝。 |
| [#4740](https://github.com/nanocoai/nanoclaw/pull/4740) | Feature（已关闭） | 新增**可插拔的 per-session 时区解析器钩子**、agent-runner 动态时钟更新，以及 per-task `--timezone`，解决多时区会话与定时任务的时间基准问题。 |
| [#4728](https://github.com/nanocoai/nanoclaw/pull/4728) | Fix（已关闭） | 修复启动记忆被静默截断：Claude Code 会丢弃超过 10,000 字符的 `SessionStart` hook 输出，PR 将其控制在各 CLI 上限内，并在后台任务中整理记忆。 |
| [#4756](https://github.com/nanocoai/nanoclaw/pull/4756) | Fix（已关闭） | 保持 legacy cron 表达式在 `cron-parser 5.10.7` 下沿用 `5.5.0` 的精确触发时间（重复 `0`/Sunday 值、前导 step 斜杠），避免既有定时任务在下一次触发时被自动暂停。 |
| [#4744](https://github.com/nanocoai/nanoclaw/pull/4744) | Fix（已关闭） | `ncl tasks create` 在 host note（如审批结果）之后创建任务时会丢失线程归属，现保持任务留在原线程。 |
| [#3113](https://github.com/nanocoai/nanoclaw/pull/3113) | Fix（已关闭） | WhatsApp 入站媒体改由适配器交给 host、再暂存到 session inbox，使容器可读；此前 `downloadInboundMedia` 写入 `DATA_DIR/attach...` 导致 agent 收不到媒体。 |
| [#2896](https://github.com/nanocoai/nanoclaw/pull/2896) | Follow-up Fix（已关闭） | 将 `appendMediaFailureNote` 的注入点前移到入站边界，修复 #2895 在审批回答路径上的回归。 |

**整体推进幅度评估**：三条横向能力（插件格式兼容、时区/时钟、记忆完整性）落地，两条渠道可靠性修复（WhatsApp 媒体、Cron 向后兼容）关闭，说明项目正在从"功能扩张"转向"行为可预期性"打磨。

---

## 4. 社区热点

⚠️ 今日所有 Issue/PR 的评论数与👍 均为 **0 / undefined**，无实质讨论串。以下按"议题聚集度"和"关联度"列出值得关注的热点：

- **安全加固系列（同一作者、同日、Issue + PR 成对）**：
  - [#4750](https://github.com/nanocoai/nanoclaw/issues/4750) ↔ [#4754](https://github.com/nanocoai/nanoclaw/pull/4754)：session SQLite 邮箱打开路径经 `AnchoredDir` 锚定，拒绝 symlink / hardlink / 非普通 DB 文件。
  - [#4749](https://github.com/nanocoai/nanoclaw/issues/4749) ↔ [#4753](https://github.com/nanocoai/nanoclaw/pull/4753)：provider-contract 状态卷与 skill backing 用 `O_DIRECTORY | O_NOFOLLOW` 解析，`buildMounts` 与 `docker-driver` 拒绝符号链接挂载源。
  - [#4748](https://github.com/nanocoai/nanoclaw/issues/4748) ↔ [#4752](https://github.com/nanocoai/nanoclaw/pull/4752)：`composeGroupProjectDoc()` 生成的组合文档（如 `CLAUDE.md`）及原子临时文件移出 agent 可写的 group 目录，放入未挂载的 host-only 目录。
  - [#4747](https://github.com/nanocoai/nanoclaw/issues/4747) ↔ [#4751](https://github.com/nanocoai/nanoclaw/pull/4751)：审批卡片与 agent 自建的 `ask_question` 共用一个渲染查询命名空间，导致 ID 可能碰撞；同时收紧容器对 pending approvals 的访问。
- **跨区域大范围改动 PR**：[#4740](https://github.com/nanocoai/nanoclaw/pull/4740) 打上 12 个 area 标签，是今日影响面最广的变更。

**诉求分析**：安全系列隐含的共同诉求是——**agent 可写的目录不应成为 host 侧可信文件的存放地**（TOCTOU / 符号链接穿越 / 挂载源污染）。作者在 4 条 Issue 中都明确标注"非可利用漏洞、可公开讨论"，说明这是一次**预防性、模式化的信任边界清理**，而非应急响应。

---

## 5. Bug 与稳定性

**中等严重（有明确用户可见症状，无 fix PR）**

- [#4746](https://github.com/nanocoai/nanoclaw/issues/4746) `[kind/bug, triage/unresolved]` **WhatsApp：HD 图片导致 agent 收到两条消息**
  - 环境：v2026.12.0-beta.1，WhatsApp 适配器来自 `channels`（d8521ab16），Linux。
  - 症状：用户发送 HD 照片后，agent 收到一条正常消息 + 一条重复消息。
  - 状态：**无 fix PR**；与今日关闭的 [#3113](https://github.com/nanocoai/nanoclaw/pull/3113)（入站媒体暂存）同属 WhatsApp 媒体路径，建议一并验证，或与该 PR 存在交互可能。

**已修复/已关闭（今日验证通过）**

- [#4728](https://github.com/nanocoai/nanoclaw/pull/4728) 启动记忆被静默截断（Claude Code >10,000 字符 hook 输出被替换）→ 已修。
- [#4756](https://github.com/nanocoai/nanoclaw/pull/4756) legacy cron 在 `cron-parser` 升级后可能被自动暂停 → 已修。
- [#4744](https://github.com/nanocoai/nanoclaw/pull/4744) host note 后创建任务丢失线程归属 → 已修。
- [#3113](https://github.com/nanocoai/nanoclaw/pull/3113) WhatsApp 入站媒体 agent 不可读 → 已修。
- [#2896](https://github.com/nanocoai/nanoclaw/pull/2896) 审批回答路径回归 → 已修。

**待观察（不构成崩溃，但为回归风险）**

- [#4757](https://github.com/nanocoai/nanoclaw/pull/4757)（OPEN）agent 会回答"并非发给它"的消息——当相邻定时任务被脚本跳过时。修复方向：跳过任务时保留上下文待定态。**OPEN，未合并。**
- [#4648](https://github.com/nanocoai/nanoclaw/pull/4648)（OPEN，自 2026-12-07）本地 iMessage 后端在 `@spectrum-ts/imessage-local` 上无法原生运行，部分联系人消息无法送达或退化为 SMS。**OPEN 已达 17 天。**

**安全加固类（4 条当日新开，均有配对 PR，待审）**：[#4750](https://github.com/nanocoai/nanoclaw/issues/4750)、[#4749](https://github.com/nanocoai/nanoclaw/issues/4749)、[#4748](https://github.com/nanocoai/nanoclaw/issues/4748)、[#4747](https://github.com/nanocoai/nanoclaw/issues/4747)。

---

## 6. 功能请求与路线图信号

- **Agent Plugins 1.1.0 兼容**（[#4745](https://github.com/nanocoai/nanoclaw/pull/4745)，已关闭）：生态互操作信号——NanoClaw 正紧跟 Agent Plugins 规范演进。下一版本值得关注是否同时对 1.1.0 的新特性（如 hook/capability 声明）做运行时映射。
- **多时区会话与 per-task 时区**（[#4740](https://github.com/nanocoai/nanoclaw/pull/4740)，已关闭）：面向跨国/分布式用户的调度需求，`--timezone` 显式参数 + per-session resolver hook 的组合，暗示后续可能扩展为完整的时区配置体系。
- **Linear Agents API 模式**（[#4650](https://github.com/nanocoai/nanoclaw/pull/4650)，OPEN）：通过 `LINEAR_MODE=agent-sessions` 使 OAuth app 可被 @-mention 或 assign，而非响应每条评论。若合入，将显著降低 Linear 渠道的噪声响应量。
- **iMessage 本地后端原生运行**（[#4648](https://github.com/nanocoai/nanoclaw/pull/4648)，OPEN）：社区对本地 macOS 渠道可靠性的持续诉求。
- **镜像硬化自动刷新**（[#4755](https://github.com/nanocoai/nanoclaw/pull/4755)，OPEN，bot）：`v2026.11.0` → `v2026.11.0-20261224T0905`，由 `nanoclaw-image-refresh[bot]` 提交，属常规供应链卫生，预计按惯例合入。

**路线图判断**：最可能进入下一版本的是 **4 条 hardening 补丁 + 镜像刷新 + #4757 上下文修复**（均为当日新增、作者活跃、改动正交）。#4650 / #4648 属跨周积压，属中等可能。

---

## 7. 用户反馈摘要

> 今日 Issues 均无评论，以下依据 Issue/PR 正文中的问题陈述提炼。

**真实痛点**

- **WhatsApp 渠道媒体链路脆弱**：#4746 的 HD 图片重复投递与 #3113 的入站媒体不可读，指向同一条路径连续出现"媒体逃逸/重复/丢字"问题；#2896 亦涉及 WhatsApp 审批回答路径的回归。**WhatsApp 是当前稳定性最不稳定的渠道。**
- **定时任务的行为可预期性**：#4757（回答非目标消息）、#4756（cron 升级导致任务自动暂停）、#4744（任务丢失线程归属）三条独立问题均围绕 scheduling，说明调度子系统在升级/边界条件下缺少一致性保障。
- **配置/记忆被静默截断**：#4728 指出 Claude Code 会**静默替换**超长 hook 输出——用户最反感的是"没有报错但内容丢了"。PR 的方案（限长 + 后台整理）属于对症。
- **本地/自托管渠道可靠性**：#4648 使用者反映消息"永远不到"或"退化成 SMS"，影响日常沟通可用性。

**使用场景信号**

- 多时区协作与定时任务（#4740）；Linear 中以"被指派/被 @ 才响应"的方式接入工作流（#4650）；自建模板与第三方插件分发（#4745）。
- 安全系列反映一类自托管运维场景：用户在 host 上自定义 provider contract、挂载卷与 skill 目录，而这些路径与 agent 可写区存在重叠。

**满意度**：可见的纠正性动作（7 条快速关闭的 fix、成对提交的 hardening PR）说明维护侧响应及时；未观察到用户对新增功能的不满反馈。

---

## 8. 待处理积压（需维护者关注）

| 项目 | 创建 | 状态 | 关注理由 |
|---|---|---|---|
| [#3113](https://github.com/nanocoai/nanoclaw/pull/3113) | 2026-07-21 | 今日已关闭 | 已在库中滞留 **5 个月**的 WhatsApp 媒体修复，虽今日关闭，建议回溯是否存在同源未修复路径（与 #4746 联动排查）。 |
| [#2896](https://github.com/nanocoai/nanoclaw/pull/2896) | 2026-06-30 | 今日已关闭 | 同样滞留近 **6 个月**，#2895 的 follow-up 才落地。 |
| [#4648](https://github.com/nanocoai/nanoclaw/pull/4648) | 2026-12-07 | **OPEN** | iMessage 本地后端不可用，用户可见影响大，已 17 天未合入。 |
| [#4650](https://github.com/nanocoai/nanoclaw/pull/4650) | 2026-12-08 | **OPEN** | Linear Agents API 模式 opt-in，功能面广（8 个 area 标签），已 16 天未推进。 |
| [#4757](https://github.com/nanocoai/nanoclaw/pull/4757) | 2026-12-24 | **OPEN** | 当日新开但为 bug fix，建议优先排入审阅队列。 |
| [#4754](https://github.com/nanocoai/nanoclaw/pull/4754) / [#4753](https://github.com/nanocoai/nanoclaw/pull/4753) / [#4752](https://github.com/nanocoai/nanoclaw/pull/4752) / [#4751](https://github.com/nanocoai/nanoclaw/pull/4751) | 2026-12-24 | **OPEN** | 4 条安全补丁应作为一个批次统一评审，避免只合部分导致信任边界不一致。 |

**结构性观察**：本日关闭的两条 PR 均来自 6–7 月，#4648/#4650 来自 12 月初——**PR 处理存在"长尾滞留 + 批量关闭"模式**。建议维护者对带 `follows-guidelines` + `core-team` 标签的 PR 设定更短的 SLA，并优先处理 `area/security` 批次。

---

**健康度小结**：功能与修复产出充分（7 条关闭），安全卫生意识强（4 组预防性补丁），但渠道稳定性（WhatsApp）、调度一致性（scheduled-tasks）与 PR 长尾处理效率是三项需持续观察的风险点。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# NullClaw 项目动态日报 — 2026-12-24

## 1. 今日速览

今日项目活跃度**偏低**：过去 24 小时内 Issues 更新 0 条，PR 更新仅 1 条，且无新版本发布。唯一的社区动作是 PR #1108（OPEN，待合并），由 aakash4dev 提交，修复 Gemini CLI 默认模型指向已下线模型 `gemini-2.0-flash` 的问题。该 PR 涉及多处默认配置，属于模型退役导致的兼容性修复，值得优先审阅。整体上项目今日无回归、无新问题上报，健康度平稳但推进节奏较慢。

## 2. 版本发布

无新版本发布。

## 3. 项目进展

今日**无合并或关闭的 PR**，项目主分支未引入新代码。

待合并的 PR #1108 尚未推进至合并阶段：该修复需要同时更新 Gemini CLI provider 的 `DEFAULT_MODEL`、gemini-cli 的 onboarding 默认值，以及摘要中提及的其他引用位置（摘要原文在此截断，后续引用点数量未给出）。若合并，将消除因上游模型下线导致的 Gemini CLI 开箱不可用风险。

- 链接：nullclaw/nullclaw PR #1108

## 4. 社区热点

今日唯一的热点即为 PR #1108。数据显示其评论数为 `undefined`（无评论记录），👍 反应数 0，因此**讨论活跃度为零**，仅有提交动作。

**背后诉求分析**：议题指向上游 Gemini API 已于 2026-06-01 停用 `gemini-2.0-flash`，官方给出的替代模型为 `gemini-3.6-flash`。贡献者要求同步更新 NewClaw 的默认配置，说明用户在使用 Gemini CLI provider 时默认模型已失效，属于典型的"上游依赖退役引发的被动修复"诉求。

- 链接：nullclaw/nullclaw PR #1108

## 5. Bug 与稳定性

今日无新报告的 Issue、崩溃或回归问题。

**严重程度评估（基于现有 PR）**：

| 级别 | 问题 | 状态 |
|---|---|---|
| 高（功能不可用） | Gemini CLI 默认模型 `gemini-2.0-flash` 已于 2026-06-01 被 Gemini API 下线，导致 Gemini CLI provider 及 gemini-cli onboarding 的默认模型不可用 | **已有 fix PR：#1108（OPEN，未合并）** |

注意：该问题并非今日首次发现，而是上游模型退役后遗留的存量兼容性问题；修复 PR 虽已提交但尚未合并，风险窗口仍在开放。

- 链接：nullclaw/nullclaw PR #1108

## 6. 功能请求与路线图信号

今日 Issues 区无新功能请求。

从 #1108 可推断一条隐性路线图信号：**项目需要建立"上游模型生命周期跟踪"机制**，即为各 provider 的默认模型增加退役监测与可配置回退。当前 PR 仅替换了默认值，材料中未显示是否加入废弃模型检测或告警逻辑，无法判断是否会被纳入下一版本。

- 链接：nullclaw/nullclaw PR #1108

## 7. 用户反馈摘要

今日**无 Issue 评论数据**（Issues 数量为 0，PR 评论数为 `undefined`），因此无可提炼的用户痛点、使用场景或满意度反馈。唯一可识别的事实性信号是：已有贡献者主动为模型下线问题提交修复，表明存在真实的 Gemini CLI 使用群体且反馈意愿正向。

## 8. 待处理积压

本次提供的数据窗口（过去 24 小时）内 Issues 为 0、PR 为 1，**未包含长期未响应条目**，无法识别积压 Item 的停留时长。

在可见范围内，唯一需要维护者关注的是 **PR #1108 已于 2026-12-24 创建但当日未获任何评论或审阅**，若后续持续无响应，将形成新的待处理积压。

- 链接：nullclaw/nullclaw PR #1108

---

**数据完整性说明**：本期数据源存在两处缺失——PR #1108 的摘要文本在"as the..."处截断（引用点未列举完整），以及 PR 评论数为 `undefined`。上述分析已据此限定范围，未做延伸推断。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报（2026-12-24）

## 1. 今日速览

- 今日 PR 活动量较大：过去 24 小时内 PR 更新 **50 条**，其中 **47 条已合并或关闭、3 条待合并**，没有新版本发布。
- Issues 侧几乎无讨论：仅 **1 条**新开且处于 OPEN 状态的用户申诉（#3582），无关闭项。
- 今日合并的内容以 **移动端（iOS、Android、鸿蒙）和 release/2026.12.23 分支的缺陷修复与回移** 为主，多数是从主干向发布分支的 backport（补丁回移），整体属于稳定性打磨阶段，而非新功能阶段。
- 活跃度评估：**PR 侧高活跃、Issue 侧低活跃**；代码产出集中且方向一致（云端会话体验、Office 文件安全写回、工作区索引恢复），未见版本发布或破坏性变更迹象。
- 风险点：账号封禁申诉（错误码 40302 / DISABLED）出现，涉及第三方客户端与本地代理调用模型，属于合规与风控类问题，可能影响部分高级用户。

---

## 2. 版本发布

今日无新版本发布（Releases 列表为空），故省略详细说明。

---

## 3. 项目进展

今日 47 个 PR 合并或关闭，主要集中在三条线索：

### 3.1 数据安全：Office 编辑器的原稿保护（#3584）

`fix(office): retain a verified original before the first save` — 已合并或关闭（CLOSED）
[PR #3584](https://github.com/netease-youdao/LobsterAI/pull/3584)

- Word、Excel、PowerPoint 编辑器在**每次会话首次写回文件前**，于应用私有恢复目录保存原稿，并进行逐字节校验；后续保存复用同一副本；新会话首次写回时用当时的原稿更新副本。
- **备份失败、丢失或内容发生变化时，停止覆盖源文件**，并保留可恢复的编辑草稿。
- 编辑器新增“在文件夹中显示”入口，并且在文件被 Excel 或 WPS 占用时，仍可定位到已核验的原稿。
- 同步更新三个 Office 技能与编辑工具说明，工具会分别报告保存结果与原稿备份状态。
- 意义：这是本批次中对用户数据安全影响最大的改动，降低了 AI 助手直接改写用户本地文档时的不可逆风险。

### 3.2 工程健壮性：工作区索引损坏恢复（#3581）

`fix(dsh): recover corrupted workspace index and add contextual engine recovery UI` — CLOSED
[PR #3581](https://github.com/netease-youdao/LobsterAI/pull/3581)

- 启动时检测 `@deepseek-ai/dsh-workspace` 的存储损坏或域不一致问题，对 `storages/workspace.json` 进行原子备份并隔离到 profile 恢复目录。
- 新增按上下文提示引擎恢复的 UI，避免用户面对静默失败。

### 3.3 移动端体验的系统性修复（回移到 release/2026.12.23）

以下 PR 均 CLOSED，多数是从主干 #3548–#3577 系列回移到发布分支，覆盖 iOS、Android 和鸿蒙三个平台：

| PR | 内容 |
|---|---|
| [#3583](https://github.com/netease-youdao/LobsterAI/pull/3583) | 顶部推广横幅仅在首页推荐中展示；打开云端或远程会话（包括收起键盘后）时隐藏 |
| [#3563](https://github.com/netease-youdao/LobsterAI/pull/3563) | 云端确认弹窗按 Markdown 渲染，选项保持可见，内容不被裁切 |
| [#3580](https://github.com/netease-youdao/LobsterAI/pull/3580) | 优先使用安全的 `originalFileName`；`previewMode=downloadOnly` 走保存或分享流程；兼容历史 `.download.txt` 后缀 |
| [#3575](https://github.com/netease-youdao/LobsterAI/pull/3575) | 简化输入框中的附件卡；文件名中部省略但保留扩展名；删除按钮点击区域为 44×44 |
| [#3578](https://github.com/netease-youdao/LobsterAI/pull/3578) | 云端会话展示图片缩略图与多图预览；移除用户气泡内的分享按钮 |
| [#3576](https://github.com/netease-youdao/LobsterAI/pull/3576) | 用户多图消息改用自适应网格布局（2 或 4 张排两列，3 或 5 张及以上排三列） |
| [#3577](https://github.com/netease-youdao/LobsterAI/pull/3577) | 消息气泡出现时立即从草稿移除已提交附件，失败时恢复，期间新增的内容保留 |
| [#3579](https://github.com/netease-youdao/LobsterAI/pull/3579) | 折叠连续的重复“模型思考”提示；工具调用、正文、真实思考或新任务重新分段 |
| [#3573](https://github.com/netease-youdao/LobsterAI/pull/3573) | 将云端过程的旁白收进“耗时”中折叠，仅为正式答复显示操作栏；分享时跳过过程文字 |
| [#3571](https://github.com/netease-youdao/LobsterAI/pull/3571) | 多列对话表格为长正文预留约 10 个汉字宽度，超屏可横向滑动 |
| [#3570](https://github.com/netease-youdao/LobsterAI/pull/3570) | 失败云端任务展示并可复制完整运行 ID 与诊断信息 |

### 3.4 iOS 与 Office 文档预览导出（#3565）

[PR #3565](https://github.com/netease-youdao/LobsterAI/pull/3565) — 将 #3561 移植到 `release/2026.12.23`，保留该分支原生分享面板：iOS 按纸张比例本地预览 DOCX，XLSX 支持横向滚动、合并单元格与多工作表切换；PDF 使用 PDFKit 连续阅读；Electron 主进程按服务端策略为复杂 Word 文档生成 PDF 预览副本；若服务端拒绝该副本，则在确认版本状态后重试上传原件。

**项目推进幅度评估**：今日没有新增功能线（feature work），全部产出属于体验瑕疵修复与数据安全加固。验证方面，多个 PR 自报鸿蒙测试通过（#3575 为全部 1,085 项、#3570 为 125 项云端测试、#3577 为 1,071 项、#3573 为 185 项相关测试），说明移动端回归覆盖较充分。

---

## 4. 社区热点

今日社区讨论整体冷清：**唯一有评论的条目为 1 条 Issue**；PR 侧的 `评论` 字段均为 `undefined`，👍 均为 0，因此无法据评论数或反应数排序。

### 热点条目
- [Issue #3582](https://github.com/netease-youdao/LobsterAI/issues/3582)「请求解封账号」— OPEN，1 条评论，作者 FANSHAOKUN，创建与更新均为 2026-12-24。

### 诉求分析
该 Issue 的核心诉求是**账号申诉与恢复访问**：用户以手机号登录时收到错误码 `40302`、状态 `DISABLED` 的提示（“账号已停止提供服务…如有异议，请联系客服”），说明恢复访问需要依赖官方客服渠道。值得注意的是，用户自述触发原因与**在第三方客户端及本地代理下转发 LobsterAI 模型调用、以规避手动切换账号与签到**有关。这反映出两类需求并存：

1. 合规侧：项目在限制非官方渠道调用其模型服务，风控可能导致账号被停用；
2. 产品侧：用户希望有**多账号切换、自动化签到、在本地工具或 IDE 中统一调用模型**的能力，说明官方客户端当前在这些场景上体验不足，进而促使借用第三方代理。

> 提示：该摘要中包含用户手机号等个人信息，对外传播时建议做脱敏处理。

---

## 5. Bug 与稳定性

今日未报告崩溃；以下按影响面排序，均为已由 PR 修复（CLOSED）的问题。

### 高：Office 文件写回有损坏或丢失原稿风险
- [PR #3584](https://github.com/netease-youdao/LobsterAI/pull/3584)：此前在首次写回时没有“已核验原稿”屏障，备份校验失败仍可能覆盖源文件。**已有 fix PR 并已合并**。

### 高：云端任务失败时无法诊断
- [PR #3570](https://github.com/netease-youdao/LobsterAI/pull/3570)：生成回复前失败时，运行 ID 仅能在长按提示中获取，用户无法复制上报。**已有 fix PR，已移植到 release 分支**。

### 中：工作区索引损坏导致会话服务异常
- [PR #3581](https://github.com/netease-youdao/LobsterAI/pull/3581)：`storages/workspace.json` 损坏或域不一致时启动异常。**已有 fix PR**。

### 中：云端产物被识别为文本，打开后显示乱码
- [PR #3580](https://github.com/netease-youdao/LobsterAI/pull/3580)：云端以 `static-website.zip.download.txt` 传输 ZIP，客户端按 `.txt` 选择阅读器，出现 PK 乱码。**已有 fix PR**。

### 中：云端对话操作栏错位、分享内容夹带过程文字
- [PR #3573](https://github.com/netease-youdao/LobsterAI/pull/3573)：过渡旁白与正式答复连续到达，导致时间、复制和分享操作栏出现在回复中间。**已有 fix PR**。

### 低：移动端 UI 与渲染瑕疵
- [#3563](https://github.com/netease-youdao/LobsterAI/pull/3563) 确认弹窗内容被裁切；[#3571](https://github.com/netease-youdao/LobsterAI/pull/3571) 手机宽屏下多列表格长中文每行仅三四个字；[#3575](https://github.com/netease-youdao/LobsterAI/pull/3575)、[#3578](https://github.com/netease-youdao/LobsterAI/pull/3578)、[#3576](https://github.com/netease-youdao/LobsterAI/pull/3576) 附件卡与图片布局；[#3577](https://github.com/netease-youdao/LobsterAI/pull/3577) 草稿附件滞留；[#3579](https://github.com/netease-youdao/LobsterAI/pull/3579) 重复思考提示刷屏。**均已有 fix PR**。

### 流程类：重复 PR
- [PR #3574](https://github.com/netease-youdao/LobsterAI/pull/3574) 已由 [#3573](https://github.com/netease-youdao/LobsterAI/pull/3573)（`release/2026.12.23` 提交 `443facaa5`）覆盖，确认三端修复与回归测试一致后按重复 PR 关闭。**无遗漏缺陷**，但从流程上看，同日存在大量“主干修复 + 逐条回移”的配对 PR，重复开单率偏高。

---

## 6. 功能请求与路线图信号

今日唯一的用户诉求来自 [Issue #3582](https://github.com/netease-youdao/LobsterAI/issues/3582)，严格来说属于账号申诉而非功能请求；但该诉求中隐含产品需求：

| 隐含需求 | 依据 | 纳入下一版本的可能性判断 |
|---|---|---|
| 多账号切换、自动签到或免签到 | 用户为“免去手动切换账号签到”而使用第三方客户端 | 需要产品策略决定，暂无对应 PR 或 Issue 可佐证，可能性低 |
| 本地工具或 IDE 统一调用模型服务 | 用户“在本人电脑上的其他客户端或本地工具里调用模型” | 与现有风控方向（限制非官方渠道）冲突，短期内更可能被收紧而非开放 |
| 官方账号申诉或状态自助查询入口 | 错误码 40302 只能“联系客服” | 客服流程类需求，实现成本低，可考虑在错误提示中附带申诉指引 |

**从已合并 PR 反推的近期方向（这些方向已有代码落地，可作为下一版本发布内容预期）**：
- Office 原稿备份与校验作为编辑器默认行为（#3584）；
- 云端产物的 `originalFileName` 与 `previewMode=downloadOnly` 语义成为三端统一约定（#3580）；
- 云端长任务的过程信息折叠为统一交互（#3573、#3579）；
- 工作区索引自愈与引擎恢复提示 UI（#3581）；
- iOS Office 文档原生预览与 PDF 连续阅读（#3565）。

---

## 7. 用户反馈摘要

从今日唯一可见的 Issue 评论语境（Issue #3582）提炼：

- **痛点**：账号被停用（错误码 40302 / DISABLED）后，用户完全失去访问路径，官方提示只给出“联系客服”这一条路径，自助恢复能力缺失。
- **使用场景**：在本人电脑上通过第三方客户端与本地代理转发模型调用，希望避免手动在多个账号之间切换、重复签到。
- **不满意点**：账号停用后没有自动恢复、申诉进度或清晰可操作的处理指引。
- **满意度数据**：👍 为 0，评论仅 1 条，样本量为 1，不足以代表整体用户满意度趋势。
- **正面信号**：移动端集中修复的发布说明显示大量回归测试通过（如鸿蒙 1,085 项测试全部通过），可推断对三端一致性与文件校验质量的投入在增加。

---

## 8. 待处理积压

### 需要明确关注的条目
- [Issue #3582](https://github.com/netease-youdao/LobsterAI/issues/3582)「请求解封账号」— 创建和更新均为 2026-12-24，当前 OPEN，仅 1 条评论。虽然今天才提出，不属于长期积压，但它是唯一未解决的 OPEN 项，且涉及用户账号被停用与风控政策，建议优先给出模板化回应与申诉渠道说明。**存量**：今日 Issues 列表中除该条外没有其他 OPEN 条目。

### 数据缺口说明（需维护者关注）
今日提供的 PR 数据中，**所有 PR 的评论数字段均为 `undefined`**，且 50 条 PR 中仅展示 15 条。因此无法确认以下偏长期内容：
- **3 条“待合并”PR** 的具体编号和停留时长未出现在展示列表中，建议维护者复核它们的 review 状态，避免长期挂起；
- 无法从评论活跃度识别出“长期未响应”的 Issue 或 PR；
- 建议后续日报采集时补全 `comments`、`createdAt` 与待合并队列明细，以便进行积压时长统计。

### 流程改进建议
- 今日“主干修复 → 逐条回移到 release/2026.12.23”的配对 PR 占比很高，并已出现重复 PR 关闭（#3574 → #3573）。可考虑合并批量 backport，以降低编号消耗和审计成本。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报 · 2026-12-24

> 数据来源：`github.com/moltis-org/moltis` 过去 24 小时（截至 2026-12-24）的 GitHub 活动。

## 1. 今日速览

- 过去 24 小时 Issue 面完全静默：0 条新开/活跃，0 条关闭，社区侧无新问题进入、也无问题被解决。
- PR 面保持低速推进：2 条 PR 处于 OPEN 状态（#1417、#1415），均在过去 24 小时有更新，但**今日 0 条合并/关闭**，代码落地进展为零。
- 无新版本发布。
- 整体活跃度评估：**低**。项目处于"修复类 PR 在队列中待评审"的静默期——2 条待合并 PR 全部来自同一作者（kodespire），维护者-side 的评审与合入是当前瓶颈。
- 值得注意的健康度信号：#1417 与 #1415 均关联既有问题（#1410、#1395），属于针对已报告缺陷的定向修复，方向明确、无争议性功能扩张，属于可以快速消化的积压。

## 2. 版本发布

今日无新版本发布（Releases 为空）。

## 3. 项目进展

今日**无合并或关闭的 PR**，项目功能与修复在本日窗口内未向前推进。两项在途修复的状态如下：

| PR | 状态 | 作者 | 创建 | 更新 | 主题 |
|---|---|---|---|---|---|
| [#1417](https://github.com/moltis-org/moltis/pull/1417) | OPEN | kodespire | 2026-12-21 | 2026-12-23 | 运行时 `tool_context` 与工具调用事件/历史隔离 |
| [#1415](https://github.com/moltis-org/moltis/pull/1415) | OPEN | kodespire | 2026-12-20 | 2026-12-23 | 编辑/写入路径保留文件权限 |

两条 PR 均已存在 3–4 天且持续有更新（说明作者在响应评审或自行迭代），处于"接近可合并"的候选状态。

## 4. 社区热点

- 今日无高互动讨论：Issues 为 0；两条 PR 的 👍 均为 0，评论数在数据中未记录（`undefined`），无可见的社区争论或反馈聚集。
- 从主题相关度看，本日唯一具备"关注价值"的讨论点是 [#1417](https://github.com/moltis-org/moltis/pull/1417)：它试图解决运行时注入的元数据（`_accept_language`、`_channel`、`_conn_id`、`_session_key`、`_trace_correlation_key`、`_working_dir`、`_spawn_depth`）泄漏进模型可见的工具参数与执行/历史记录的问题。诉求本质是**运行时上下文与模型上下文之间的边界卫生**——这类"元数据污染模型输入"的问题在 agent 运行时架构中影响面较广（可影响提示一致性、可复现性与调试可读性），建议维护者优先评审。
- [#1415](https://github.com/moltis-org/moltis/pull/1415) 的诉求更偏工程安全：编辑 `0644`/`0755`/`0640` 等文件时不再被静默降权为 `0600`。

（注：无评论数据可供提炼热度排序，排序基于摘要所述的缺陷影响面，非互动量。）

## 5. Bug 与稳定性

今日**无新报告的 Bug**（Issues 新增为 0）。但通过 PR 摘要可确认两项在途修复所对应的既有缺陷，按严重度估计排列：

1. **运行时 `tool_context` 泄漏至模型可见工具参数与历史** — 关联问题 #1410，修复 PR：[#1417](https://github.com/moltis-org/moltis/pull/1417)（OPEN，作者 kodespire）。
   - 影响：模型可见参数被运行时内部字段污染，涉及多通道（`_channel`、`_conn_id`）、会话（`_session_key`）、追踪（`_trace_correlation_key`）等字段，可能影响 agent 行为一致性与可观测性。**已有 fix PR，未合并。**
2. **文件写操作静默丢失权限位** — 关联问题 #1395，修复 PR：[#1415](https://github.com/moltis-org/moltis/pull/1415)（OPEN，作者 kodespire）。
   - 影响：`Edit`、`MultiEdit`、`Write` 及 sandbox 写入路径统一把已有常规文件权限降级为 `0600`，可能破坏脚本可执行性（`0755`）与协作用共享权限（`0640`）。**已有 fix PR，未合并。**

两项缺陷均"有修复但未落地"，属风险敞口尚未关闭；稳定性指标在今日为持平而非改善。

## 6. 功能请求与路线图信号

- 今日**无用户提出的新功能请求**（Issues 为 0）。
- 路线图信号弱，仅可从在途 PR 推断维护重心：**agent 运行时上下文管理**（#1417）与**文件/沙盒写入的正确性**（#1415）——两者都是质量与安全方向的加固，而非新能力扩张。
- 若两条 PR 在本周期内合入，最可能进入下一版本的即是上述两项修复；除此之外没有当日证据支持任何新特性进入后续版本。

## 7. 用户反馈摘要

今日无 Issue 评论数据，无法提炼真实用户的痛点表述或满意度调研。可间接观察到的"痛点代理信号"仅有两条：

- **不满意侧**：文件编辑会静默修改权限（#1415 摘要有明确表述：`0644`/`0755`/`0640` 被静默降级为 `0600`），对依赖权限位的用户而言属意外行为。
- **不满意侧**：模型可见的工具参数中出现内部运行时元数据（#1417 摘要），可能造成困惑与调试困难。

两条均为已知缺陷，且已有对应修复 PR，非新增反馈；样本量小（2 条），不足以做趋势判断。

## 8. 待处理积压

- 两条 PR 均已在 OPEN 状态滞留 3–4 天，且 24 小时内无合并动作，建议维护者视为**待评审积压**处理：
  - [#1417](https://github.com/moltis-org/moltis/pull/1417)（创建 2026-12-21，更新 2026-12-23，关联 #1410）
  - [#1415](https://github.com/moltis-org/moltis/pull/1415)（创建 2026-12-20，更新 2026-12-23，关联 #1395）
- 风险点：两条修复均由**同一作者 kodespire 单独贡献**，评审资源依赖外部/单一贡献者；若合入延迟，关联问题 #1410、#1395 将持续处于未修复状态。
- 关联 Issue（#1410、#1395）在当前数据中未提供详情，无法评估其等待时长；建议维护者核对这些 Issue 的开放时长与是否已挂接对应 PR 的里程碑。

---

**健康度小结**：Issue 与 Release 面零活动，PR 面仅低强度维护（2 条待合并、0 合并），社区互动不可见；项目今日处于静默修复期，短期健康度取决于这两条质量修复能否尽快合入并关闭对应缺陷。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报 · 2026-12-24

> 数据来源：CoPaw (github.com/agentscope-ai/CoPaw) GitHub 数据。注：原始数据中的 Issue/PR 链接指向 `agentscope-ai/QwenPaw` 仓库（与 CoPaw 为同一数据源/项目更名关系），下文链接按原始记录保留。以下内容全部基于所提供材料，未提供的细节不作推断。

---

## 1. 今日速览

今日 CoPaw 处于**高活跃维护状态**：过去 24 小时 Issues 更新 29 条（新开/活跃 14、关闭 15），PR 更新 50 条（待合并 32、已合并/关闭 18），无新版本发布。关闭量与新增量基本持平（15:14），说明维护团队清理积压的节奏跟得上新增报告节奏，但 **32 条待合并 PR** 表明合并/评审通道存在明显瓶颈，尤其是 Console 前端类小补丁长期排队。社区讨论集中在 **Console 前端体验、MCP 接入、插件体系（主题/技能/渠道）与多智能体部署稳定性**四条主线。整体健康度：Issue 流转健康，PR 吞吐偏紧，三大长期未合 PR（8–10 月创建）需重点关注。

---

## 2. 版本发布

无新版本发布。

---

## 3. 项目进展

今日已合并/关闭的重要 PR：

| PR | 内容 | 链接 |
|---|---|---|
| #9213 [CLOSED] docs(agents): guide parallel foreground delegation | 当请求包含多个可并行任务时，工具描述与中英文协作技能均引导模型在同一轮中为每个目标分别发出 `chat_with_agent` 调用，提升并行前台委派能力 | [链接](https://github.com/agentscope-ai/QwenPaw/pull/9213) |
| #9398 [CLOSED] fix(providers): refresh built-in model catalogs, remove retired models, and tighten official metadata | 刷新内置模型目录（`catalog_version: 2026.12.21.2`，31 个 provider 分片，252 个默认模型），移除已退役/不支持条目并更新版本元数据 | [链接](https://github.com/agentscope-ai/QwenPaw/pull/9398) |

**推进评估**：今日的合并量偏小（2 条展示 PR 中 1 条为文档、1 条为模型目录数据刷新），属"数据维护 + 协作文档"类增量；核心功能推进主要体现在待评审 PR（见第 6 节）。相较 50 条 PR 更新量，实际落地比例低，**项目整体向前推进幅度有限，重心在评审与问题清理**。

Issue 侧今日关闭 15 条，覆盖 MCP 页面 UI、Console 渲染重复、会话历史迁移顺序、ReMeLight 模型选择器轮询、微信渠道轮询风暴等多个用户可见缺陷，用户侧体验有明显收敛。

---

## 4. 社区热点

**最活跃讨论（按评论数）：**

1. **#8071 [OPEN] Plugin-facing theme extension point (semantic token override layer)** — 26 条评论，作者 BeiMu-new，创建 2026-10-01，持续近三个月 → [链接](https://github.com/agentscope-ai/QwenPaw/issues/8071)
   诉求：Console 主题系统已让用户可选配色，但插件侧仅有一个 `window.QwenPaw.chat.theme.set(...)` 开关，缺乏面向插件的语义 token 覆盖层。这是**插件生态扩展性**的长期讨论，且已有配套 PR #9474（见下）。
2. **#9401 [OPEN] Multi-agent deployment usage feedback — 21 platform issues + 5 documentation questions** — 8 条评论，作者 zsea2000 → [链接](https://github.com/agentscope-ai/QwenPaw/issues/9401)
   诉求：用户以多 agent 协作方式运行 QwenPaw 数月，系统整理 21 个平台问题 + 5 个文档疑问，请求团队分诊/拆分跟踪。这是**最具信号价值的社区反馈**，代表真实重度使用场景的集中痛点汇总。
3. **#2312 [CLOSED] [bug] 无法使用国家超算互联网的 API** — 8 条评论，创建 2026-03-26，今日关闭 → [链接](https://github.com/agentscope-ai/QwenPaw/issues/2312)
   诉求：用户配置该 API 后无法与模型对话。**历时近 9 个月才关闭**，反映出特定 provider 兼容问题响应周期较长，但最终已解决。
4. **#9410 [OPEN] [bug] 创建 MCP 服务连接 GitHub 仓库全都报错** — 7 条评论 → [链接](https://github.com/agentscope-ai/QwenPaw/issues/9410)
   现象：`503: MCP client 'GitHub' is saved but not active yet (status=inactive)`，即保存后未激活即被查询。
5. **#9283 [OPEN] Container rebuild wipes qwenpaw-creator plugin dependencies** — 6 条评论 → [链接](https://github.com/agentscope-ai/QwenPaw/issues/9283)
   容器重建后 `/app/venv` 回到镜像态，插件 pip 依赖被清空，插件永久处于 `failed`。

**反应最多（👍）：**

- **#8808 [OPEN] 📢 QwenPaw Is Getting Lighter and Easier to Extend** — 2 👍 → [链接](https://github.com/agentscope-ai/QwenPaw/issues/8808)
  官方路线图帖：自 v2.3.0 起将非核心功能逐步外移，走"更轻、更易扩展"方向。这是理解后续插件化解构的关键信号，虽仅 2 👍，但属官方定位声明，建议持续跟踪。

**分析**：热点呈现三个层次——（1）**插件化主题与扩展点**（#8071、#9474、#8808）构成中长期主线；（2）**多 agent 重度使用反馈**（#9401）暴露统计/上下文/媒体处理层面的系统性缺口；（3）**MCP 与渠道接入可靠性**（#9410、#9283、#9440）是当下最直接影响可用性的短板。

---

## 5. Bug 与稳定性

按严重程度排列（**高 → 低**），标注 fix PR 状态：

### 高（功能完全不可用 / 数据或服务级故障）

| Issue | 问题 | 状态 / Fix PR |
|---|---|---|
| [#9215](https://github.com/agentscope-ai/QwenPaw/issues/9215) | `transcript_catalog.db` 中一条孤儿行（per-session DB 文件缺失）导致**整个 workspace 启动失败**，所有该 agent 请求返回 `sqlite3.OperationalError: unable to open database file` | **已关闭**（今日），无可见 PR |
| [#9410](https://github.com/agentscope-ai/QwenPaw/issues/9410) | 创建 MCP 服务连接 GitHub 全部报错，`503: MCP client 'GitHub' is saved but not active yet` | OPEN，**无可见 fix PR** |
| [#9283](https://github.com/agentscope-ai/QwenPaw/issues/9283) | 容器重建清空 `/app/venv`，`qwenpaw-creator` 插件依赖丢失、永久 `failed` | OPEN，**无可见 fix PR** |
| [#8814](https://github.com/agentscope-ai/QwenPaw/issues/8814) | `RESPONSE_SCOPE_LIMIT`：活跃响应路由永不驱逐，渠道在 128 时**静默失效**；微信渠道双向无响应无错误提示 | OPEN，**无可见 fix PR** |
| [#9368](https://github.com/agentscope-ai/QwenPaw/issues/9368) | wechat 渠道插件 0.1.2：`getupdates errcode=-14 (session timeout)` 导致**轮询紧循环（约 25 req/s/实例）**、日志刷屏且永不触发二维码重新认证 | **已关闭**（今日） |

### 中（显著影响体验 / 存在 bug 但可绕过）

| Issue | 问题 | 状态 / Fix PR |
|---|---|---|
| [#9464](https://github.com/agentscope-ai/QwenPaw/issues/9464) | QwenPaw Desktop 在初次启动扫描后才加载的前端插件可能被遗漏；同一 `openui-lang` 响应在 Desktop 渲染为普通代码块，在浏览器端正常 | OPEN（今日新建），**无可见 fix PR** |
| [#9470](https://github.com/agentscope-ai/QwenPaw/issues/9470) | Console 已完成回复**渲染两次**：分页 `/messages` 快照的部分卡片与实时响应卡片共存 | **已关闭**（今日） |
| [#9169](https://github.com/agentscope-ai/QwenPaw/issues/9169) | 折叠推理块导致视图无故跳动（历史重载后，v2.3.1-beta.2，`after #8901`，**回归性**） | **已关闭**（今日） |
| [#9256](https://github.com/agentscope-ai/QwenPaw/issues/9256) | 记忆写入模型选择器（ReMeLight）每 ~100ms 循环请求 `/api/models` + `/api/models/active`，加载永不结束 | **已关闭**（今日） |
| [#9447](https://github.com/agentscope-ai/QwenPaw/issues/9447) | Console 定时提醒报 `delivery_status=success`，但**消息从未出现在聊天中**（仅写入 Inbox） | **已关闭**（今日） |
| [#9302](https://github.com/agentscope-ai/QwenPaw/issues/9302) | 旧版数据迁移把保留期之前的历史追加到近期对话之后，Console 聊天"看起来停在几周前"、近期内容疑似丢失（**无实际数据丢失**） | **已关闭**（今日） |
| [#2312](https://github.com/agentscope-ai/QwenPaw/issues/2312) | 国家超算互联网 API 配置后无法对话 | **已关闭**（今日） |

### 低（UI / 外观类）

| Issue | 问题 | 状态 |
|---|---|---|
| [#9426](https://github.com/agentscope-ai/QwenPaw/issues/9426) | MCP 界面显示原始图标 | **已关闭** |
| [#9332](https://github.com/agentscope-ai/QwenPaw/issues/9332) | MCP 标签页 UI 未完成/过时：按钮样式不统一，MCP 版本 1.0 的启用/禁用选项缺引导 | **已关闭** |
| [#9290](https://github.com/agentscope-ai/QwenPaw/issues/9290) | MCP 页头：「MCP 插件」管理条按钮为浏览器原生样式，版本行无样式且左边缘不齐 | **已关闭** |

**稳定性评估**：今日 15 条关闭中约 12 条为 Bug，**收敛效率良好**；但 **#9215（workspace 启动失败）、#8814（渠道静默失效）、#9283（插件依赖丢失）、#9410（MCP 无法激活）四个高危问题仍有 OPEN 状态且无可见 fix PR**，其中 #8814 与 #9283 已挂起 1 个月以上，是当前最大的稳定性风险敞口。

---

## 6. 功能请求与路线图信号

| 需求 | 来源 | 关联 PR | 纳入下一版本可能性判断 |
|---|---|---|---|
| **面向插件的主题扩展点**（语义 token 覆盖层：颜色、形状、深度、焦点） | [#8071](https://github.com/agentscope-ai/QwenPaw/issues/8071)（26 评论，9 月至今） | [#9474 feat(plugins): add shape, depth and focus theme tokens](https://github.com/agentscope-ai/QwenPaw/pull/9474)（OPEN，`size/XL`，今日新建，Refs #8071 Group 2，follows #8787）；摘要提到 #8787 已开放 `themeTokens` 能力下的 31 个语义颜色角色 | **高**。已有跨层 PR（后端 SDK 契约 + 前端 SDK 类型 + console 校验），迭代路径清晰，且与 #8808 插件化方向一致 |
| **MCP 现代 HTTP 客户端支持 2026-07-28 MRTR**（`input_required` / `inputResponses`） | [#9440](https://github.com/agentscope-ai/QwenPaw/issues/9440) | [#8445 fix(mcp): support explicit legacy Streamable HTTP mode](https://github.com/agentscope-ai/QwenPaw/pull/8445)（OPEN，同期解决 #8424 的握手期服务器兼容） | **中高**。MCP 兼容性成体系推进（新旧协议双向补齐），但 #8445 自 10-27 挂起未合 |
| **技能池大数据量列表排序按钮** | [#9373](https://github.com/agentscope-ai/QwenPaw/issues/9373)（OPEN，3 评论） | 无 | **中低**。需求明确、改动面小（Core+Console），但无对应 PR |
| **技能安全扫描增强**：识别零宽字符/形近字伪装指令、识别"下载并执行"脚本 | — | [#9453 feat(security): flag disguised text and remote payloads in skills](https://github.com/agentscope-ai/QwenPaw/pull/9453)（OPEN，Under Review，`size/M`） | **中高**。已有评审中 PR，属插件生态安全治理，配合插件化战略 |
| **模型目录与官方元数据清理**（退役模型移除） | — | [#9398](https://github.com/agentscope-ai/QwenPaw/pull/9398)（CLOSED） | **已落地** |
| **并行前台委派指引**（多任务同时 `chat_with_agent`） | — | [#9213](https://github.com/agentscope-ai/QwenPaw/pull/9213)（CLOSED） | **已落地** |
| **多 agent 部署系统性改进**（21 问题汇总） | [#9401](https://github.com/agentscope-ai/QwenPaw/issues/9401) | 无 | **待分诊**。体量大、跨模块，短期难以单版本吸收，需团队先拆分 |

**路线图信号总结**：#8808 明确"更轻、易扩展"战略后，**插件化为绝对主线**（主题 token 契约、插件 API、技能安全扫描）；同时 **MCP 协议兼容**是并行的第二条主线（现代 Streamable HTTP + MRTR，历史握手模式回归支持）。技能库/列表类小功能属长尾优化。

---

## 7. 用户反馈摘要

**真实痛点：**

- **上下文与媒体处理（来自 #9401 的重度多 agent 用户）**：#9401 明确指出"Inline base64 图片块永久……"并将媒体与上下文另列为首要类别，说明**内联图片/大媒体长期占用上下文**是长会话重度使用者的核心痛点；同期 #9295 涉及 token 估算与 compact 触发，二者构成同一问题域。
- **反馈质量高、结构化程度强**：#9401 作者自述"全部已脱敏"，并主动提供复现步骤/日志，还请求区分"已知问题 / 计划内 / 用法不对"——用户期望的是**权威分诊答复**，而不是逐条修补。这是社区成熟度高的表现。
- **插件与渠道的运维脆弱性**：#9283（容器重建丢依赖）、#9368（微信 session timeout 导致 25 req/s 轮询风暴且不触发重新认证）、#8814（渠道在 128 路由后静默失效且无错误提示），共同指向一个系统性不满：**故障静默、缺少可观测错误**。用户被迫从主机日志的 `-32603 internal error` 反推问题。
- **桌面端与浏览器端行为不一致**：#9464 指出同一会话在 Desktop 与浏览器渲染结果不同（`openui-lang` 在 Desktop 变普通代码块），反映 **Desktop 与 Web 两条前端的插件加载时序差异**造成体验分裂。
- **MCP 体验问题密集**：今日 5 条 MCP 相关 Issue（#9410 无法激活、#9426 原始图标、#9332/#9290 页头样式不统一），说明 **MCP 是当前 UI 与接入层成熟度最低的模块**，用户对"配置完就报错"与"界面像半成品"同时不满。

**满意/正面信号：**

- 用户愿意投入数月整理 26 条反馈并请求跟进（#9401），对项目方向有认同感；#8808 的"更轻更易扩展"官方表态属于正面预期管理。
- 多个长期问题今日被集中关闭（#2312、#9169、#9256、#9447、#9302 等），**问题收敛与用户信心修复的节奏是正面的**。

---

## 8. 待处理积压（请维护者关注）

**长期未合并 PR（按等待时长排序，含 review 状态）：**

| PR | 等待时长（创建→更新） | 规模 / 状态 | 说明 |
|---|---|---|---|
| [#7211 fix(runtime): prevent injected context from persisting](https://github.com/agentscope-ai/QwenPaw/pull/7211) | 2026-08-21 起（约 4 个月） | `size/L`，first-time-contributor，Under Review，ready-for-human-review | 修复 `HookContext.inject_context()` 注入的系统级提醒被写入持久化会话存储的上游行为。**已满足人工评审条件但仍未合**，是等待最久的可合 PR |
| [#8384 fix(hub): reach Docker runtimes when the Hub runs in a container](https://github.com/agentscope-ai/QwenPaw/pull/8384) | 2026-10-22 起（约 2 个月） | `size/XL` | 容器内 Hub 发布/探测 `127.0.0.1` 导致无法触达同宿主机 Docker runtime |
| [#8445 fix(mcp): support explicit legacy Streamable HTTP mode](https://github.com/agentscope-ai/QwenPaw/pull/8445) | 2026-10-27 起（约 2 个月） | `size/L` | 解决 #8424 等握手期 MCP 服务器（`server/discover` 返回 404/`-32601`）兼容问题；与 #9440 构成 MCP 兼容性成对工作 |
| [#8738 fix(console): keep conversation groups stable while dragging](https://github.com/agentscope-ai/QwenPaw/pull/8738) | 2026-11-14 起（约 6 周） | `size/M` | 长按会话会折叠全部分组并滚到顶部，导致松手时误投递 |
| [#8737 fix(console): align sidebar drag and dock hit targets](https://github.com/agentscope-ai/QwenPaw/pull/8737) | 2026-11-14 起（约 6 周） | `size/XS` | 触屏桌面下侧栏拖拽手柄 44px 落在 32px 行高内，柄与账户卡错位。**风险最低、收益直观的 XS 补丁，建议优先合入** |
| [#8964 fix(console): cancel chat before submission](https://github.com/agentscope-ai/QwenPaw/pull/8964) | 2026-11-28 起（约 4 周） | `size/S` | 会话模型仍在加载时按 Stop 会让输入区卡住 |
| [#8995 fix(install): bound the silent PyPI connectivity check](https://github.com/agentscope-ai/QwenPaw/pull/8995) | 2026-11-30 起（约 3.5 周） | `size/M`，Under Review | `choose_pypi_mirror` 在 `--help` 返回前就静默访问 PyPI，`curl --connect-timeout` 不限制传输时间，慢网络下安装卡死 |

**长期未关闭的重要 Issue：**

| Issue | 悬置时长 | 风险 |
|---|---|---|
| [#8814 RESPONSE_SCOPE_LIMIT: 渠道在 128 静默失效](https://github.com/agentscope-ai/QwenPaw/issues/8814) | 2026-11-19 起（约 5 周） | 长运行部署下微信渠道双向静默失效，无用户可见错误；**高危且无 fix PR** |
| [#9283 容器重建清空插件依赖](https://github.com/agentscope-ai/QwenPaw/issues/9283) | 2026-12-15 起（约 9 天，6 评论） | 插件永久 `failed`，与插件化战略直接冲突 |
| [#8071 插件主题扩展点](https://github.com/agentscope-ai/QwenPaw/issues/8071) | 2026-10-01 起（近 3 个月，26 评论） | 讨论极活跃且 PR #9474 已推进，建议给出明确的分组路线图与关闭条件 |
| [#9401 多 agent 部署反馈汇总](https://github.com/agentscope-ai/QwenPaw/issues/9401) | 2026-12-21 起，8 评论 | 需维护者完成分诊/拆分子 issue，否则 26 条真实反馈会沉没 |
| [#2312 超算互联网 API](https://github.com/agentscope-ai/QwenPaw/issues/2312) | 2026-03-26 创建，今日已关闭 | 已解决，但**历时约 9 个月**，反映特定 provider 兼容类 issue 响应周期过长，建议复盘 |

**给维护者的三条建议：**

1. **优先清空 XS/S 级前端补丁队列**（#8737、#8964、#9475、#9476）——改动小、风险低，可立即提升合并率与 32 条待合并 PR 的压力。
2. **[#7211](https://github.com/agentscope-ai/QwenPaw/pull/7211) 已标 `ready-for-human-review` 却挂 4 个月**，需明确负责人，否则首次贡献者流失风险高。
3. **为 #9410 / #9283 / #8814 三个高危 OPEN issue 指定 owner 或补充复现/标签**，并推动 #9401 的结构化分诊——这三类（MCP 激活、插件依赖持久化、渠道路由上限）是当前最影响可用性的未解问题。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报 · 2026-12-24

## 1. 今日速览

- 过去 24 小时 Issues 更新 23 条（新开/活跃 15，已关闭 8），PR 更新 50 条（待合并 32，已合并/关闭 18），无新版本发布。
- 活跃度评估：**高**。PR 吞吐量是 Issue 的两倍以上，且有 18 条 PR 已完成合并/关闭，说明维护节奏稳定；但待合并 PR 仍有 32 条，其中多条标注 `risk:high` / `size:XL`，评审带宽是主要瓶颈。
- 今日关闭的 Issue 集中在 **SOP 解析静默丢弃**、**邮件通道重复回复**、**macOS Seatbelt 沙箱转义错误**、**service logs 陈旧输出** 等诊断与安全类问题，质量收敛明显。
- 同时新增了两条 **S0（数据丢失/安全风险）** 级别的会话事务问题（#13620、#12302），以及一条新用户报告的 DM 被忽略问题（#13632），稳定性和安全性仍是当前最高优先级。
- 架构侧持续推动 `zeroclaw-runtime` 拆分（Tracker #12697，已出现 #13665 拆分 `zeroclaw-sop` 的 PR）。

## 2. 版本发布

无新版本发布（最新 Releases 为空）。相关版本信号：issue 标签中可见 `release:v0.9.1` 门禁议题 #11580，以及面向 `v0.9.2` 的功能请求 #13258。

## 3. 项目进展

今日已合并/关闭的重要 PR：

- **#12522 [CLOSED] docs(book): 修正 release 安装指引与生成的 CLI 链接** — 修正容器持久化示例（替换容器后保留 agent memory 与实例数据），并说明 v0.9.0 发布间的配对差异。属文档/易用性修正。
  https://github.com/zeroclaw-labs/zeroclaw/pull/12522
- **#12590 [CLOSED] fix(docker): 保留 Web 构建内嵌的安装脚本** — 在 `.dockerignore` 中重新包含 `scripts/install_windows_prebuilt.ps1`；因 `cargo web` 会编译 `xtask` 的 web-builder 阶段，此前会导致镜像构建失效。
  https://github.com/zeroclaw-labs/zeroclaw/pull/12590

推进中的关键 PR（尚未合并，反映前进方向）：

- **#13665 refactor(sop): 从 `zeroclaw-runtime` 抽出 `crates/zeroclaw-sop`** — 将 `sop/`（引擎、run store、审批、触发器、`sop_*` 工具）与 `calendar/` 迁出运行时，直接落实 #12697 的拆分决策。
  https://github.com/zeroclaw-labs/zeroclaw/pull/13665
- **#13627 fix(kernel): 跨 profile 的 bounded delegate 按目标策略执行工作区工具** — 直接对应 #12302/#9872 的安全缺口：此前委派会传递调用方的 `file_read`/`file_write`/`shell` 等实例及其能力。
  https://github.com/zeroclaw-labs/zeroclaw/pull/13627
- **#13670 fix(channels): 重放按轮次保存的 provider 前缀以保留 KV cache** — 性能/成本方向的通道改进。
  https://github.com/zeroclaw-labs/zeroclaw/pull/13670
- **#13672 fix(parser): 非工具调用的方括号后继续流式输出** — 修复 Markdown 链接、`- [ ]`、`[Name]`、含 `{` 的代码块导致流被卡到回复结束的问题。
  https://github.com/zeroclaw-labs/zeroclaw/pull/13672
- **#13675 fix(channels/lark): 下载 post 消息内嵌附件** — Lark/Feishu 富文本此前只有 caption 到达 agent，图片/文件丢失。
  https://github.com/zeroclaw-labs/zeroclaw/pull/13675
- **#13674 feat(config): 工具轮次进度状态可配置** — 新增 `channels.tool_status_mode`（`thinking` 默认 / `detailed` / `off`）。
  https://github.com/zeroclaw-labs/zeroclaw/pull/13674
- **#13676 fix(tools): `sessions_history` 解析 dashboard 会话 id** — 与 S0 问题 #13620 相关。
  https://github.com/zeroclaw-labs/zeroclaw/pull/13676

整体推进幅度估算：今日关闭的 8 条 Issue 中，多条集中在 SOP 校验与通道诊断的“静默错误 → 可诊断”收敛，是一次**质量与可观测性**的实质前进；架构拆分（crate 化）与沙箱策略统一（#7821、#13357、#13401、#13627）则仍处于大型 PR 阶段，尚未落地。

## 4. 社区热点

按评论数排序的高热议题：

1. **#12697 [OPEN] Tracker: 拆分 `zeroclaw-runtime` 为更小的 crate** — 9 条评论，1 👍，创建于 2026-11-23，是当前最活跃的讨论；聚焦“哪些模块应留在运行时”的开放决策与执行顺序。
   https://github.com/zeroclaw-labs/zeroclaw/issues/12697
2. **#11580 [OPEN] x86_64 Linux 发布二进制距 64 MiB 上限仅余约 0.7 MB** — 7 条评论，`priority:p1`、`release-gate`、`release:v0.9.1`；需决定下一次发布的体积门禁策略。
   https://github.com/zeroclaw-labs/zeroclaw/issues/11580
3. **#9872 [OPEN] bounded delegate 的目标文件系统解析到委派方工作区** — 6 条评论，S2，安全/沙箱相关，与 #12302、PR #13627 同一问题族。
   https://github.com/zeroclaw-labs/zeroclaw/issues/9872
4. **#9786 [CLOSED] 畸形 `SOP.toml` 被静默丢弃，`sop validate` 仍报告成功** — 6 条评论，已关闭。
   https://github.com/zeroclaw-labs/zeroclaw/issues/9786
5. **#5775 [OPEN] 按 skill 粒度的安全权限（scoped `allow_scripts` / `allowed_commands`）** — 5 条评论，创建于 2026-04-15，长期高关注。
   https://github.com/zeroclaw-labs/zeroclaw/issues/5775

诉求分析：热点的共同指向是 **架构边界与权限边界**——crate 拆分（可维护性）、沙箱/委派权限（安全性）、skill 级权限最小化（最小权限原则）、以及发布体积这类工程门禁。讨论集中在“如何限制能力范围”，而非新增功能面。

## 5. Bug 与稳定性

按严重程度排列：

**S0 — 数据丢失 / 安全风险**

- **#13620 [OPEN] 会话转录重写丢弃其他写者追加的行**（channel trim、WebSocket、RPC Chat 路径）：多个路径用内存快照整体重写 session transcript，期间其他写者新增的行会丢失。2026-12-23 创建，1 条评论。**相关 PR：#13676**（`sessions_history` 会话 id 解析），但 #13620 尚未见针对性 fix PR。
  https://github.com/zeroclaw-labs/zeroclaw/issues/13620
- **#12302 [OPEN] bounded 跨 profile 委派丢弃调用方 `forbidden_paths`、`allowed_roots`、`workspace_only` 与 OS 沙箱**（源自 PR #10391 的安全评审）。**已有 fix PR：#13627**。
  https://github.com/zeroclaw-labs/zeroclaw/issues/12302

**S1 — 工作流阻塞（今日已关闭）**

- **#12137 [CLOSED] Seatbelt profile 的 home dotfile 读取规则转义错误（`\\.`）**：导致 `~/.cargo`、`~/.nvm`、`~/.pyenv`、`~/.local` 下工具链在默认 macOS 沙箱下报 “Operation not permitted”；修复同时要求不得放开 `~/.ssh`。
  https://github.com/zeroclaw-labs/zeroclaw/issues/12137
- **#9901 [CLOSED] 未知 SOP step bullet 被静默当作正文，`validate` 仍报告有效**。
  https://github.com/zeroclaw-labs/zeroclaw/issues/9901

**S2 — 行为降级**

- **#13632 [OPEN] 开启 reply pacing（`reply_min_interval_secs`）后 bot 可能忽略私信** — 新用户报告，标注 `r:needs-repro`，2 条评论；尚无 fix PR。私信本应总有回复，属可靠性问题。
  https://github.com/zeroclaw-labs/zeroclaw/issues/13632
- **#12279 [OPEN] 通道启动时用较早读取的转录做 trim，覆盖其间追加的消息** — 与 #13620 同族（启动窗口内可能丢一条消息），3 条评论。
  https://github.com/zeroclaw-labs/zeroclaw/issues/12279
- **#9872 [OPEN] bounded delegate 工作区解析错误**（见上）。**相关 fix：#13627**。
  https://github.com/zeroclaw-labs/zeroclaw/issues/9872
- **#11760 [CLOSED] 邮件通道重启后重复回复同一封邮件**（active 模式从未设置 `\Seen`）。
  https://github.com/zeroclaw-labs/zeroclaw/issues/11760
- **#11764 [CLOSED] WhatsApp Web 静默丢弃无法转写的语音消息**，不告知发送方。
  https://github.com/zeroclaw-labs/zeroclaw/issues/11764
- **#10757 [CLOSED] 区分 `agent-browser` 可用性探测超时与 CLI 缺失错误** — 属 #9946/#10210 之后的诊断补全。
  https://github.com/zeroclaw-labs/zeroclaw/issues/10757
- **#10821 [CLOSED] `zeroclaw service logs` 显示陈旧 stderr 为当前输出**，service 安装的 daemon 无 `--verbose` 时不输出 tracing。
  https://github.com/zeroclaw-labs/zeroclaw/issues/10821
- **#9915 [CLOSED] 在调用前暴露不兼容的 coding CLI 沙箱选择**（#9607 评审后续）。
  https://github.com/zeroclaw-labs/zeroclaw/issues/9915

**观察**：今日 8 条关闭的 Issue 中，6 条为 S1/S2 级 bug 或诊断类问题，说明历史上标记 `status:no-stale` 的“沉默失败”类问题正在被系统清理；但未解决的 S0 均与**并发写入会话存**和**委派权限继承**有关，建议优先于功能类 PR。

## 6. 功能请求与路线图信号

- **#13258 [OPEN] 在 v0.9.2 支持运行时切换 agent 模型与实时更新设置（schema V4）** — 目标为 v0.9.2，不重启 daemon、不打断其他 agent，起点引用 #13336。配套 PR 线索：**#13357**（把收窄后的策略钉到 dispatch revision，分支 `fix/13258-live-policy`）与 **#13401**（分发前复检 native policy）。属于**下一版本最有把握落地**的功能。
  https://github.com/zeroclaw-labs/zeroclaw/issues/13258
- **#13558 [OPEN] web_search 增加 Exa 作为搜索 provider** — 现有 17 家 provider，用户指出 Exa 是 agent 常用 API，并提到早期尝试 PR #1975；1 条评论，创建 2026-12-21。属低风险增量接入。
  https://github.com/zeroclaw-labs/zeroclaw/issues/13558
- **#5775 [OPEN] skill 级安全权限** — 需求明确：`allow_scripts`/`allowed_commands` 目前是全局开关，为一个 Python skill 开启即对所有 skill 与 agent 生效（举例：安装一个投资组合分析 skill）。长期未落地，与 #7821（`SandboxPolicyConfig` 作为规范文件系统策略模型）路线一致，可借此收敛。
  https://github.com/zeroclaw-labs/zeroclaw/issues/5775
- **#11891 [OPEN] RFC: Inbound A2A 流式与任务生命周期** — 引用 A2A spec §3.1，属跨边界契约变更类 RFC，2 条评论，尚在讨论。
  https://github.com/zeroclaw-labs/zeroclaw/issues/11891
- 其他近期 PR 释放的功能信号：本地 Whisper 的可选音频归一化（`normalize_audio`，PR #13669，supersedes #13668）、通道工具状态文案可配置（#13674）、Lark 附件下载（#13675）。

判断：**v0.9.2 的核心叙事是“运行时设置与策略可热更新”**；沙箱策略统一的形状由 #7821 决定，#13258 依赖 #13357/#13401。Exa provider 与音频归一化属于可独立合入的小增量，更可能进入补丁版本或次版本。

## 7. 用户反馈摘要

- **私信可靠性是真实痛点**：新用户 shergin 报告“私信本应总有回复”，但开启 `reply_min_interval_secs` 后可能被忽略，并对比了群聊中先判断是否回复的行为差异（#13632）。同类诉求在 WhatsApp 语音（#11764）与邮件通道（#11760）也有体现——**用户对“静默丢弃/重复处理”特别敏感**。
- **最小权限的配置粒度不够**：skill 用户明确表示全局 `allow_scripts` 打开了所有已安装 skill 与 agent 的权限，无法为单个 skill 授权（#5775）。
- **遗漏 provider 的呼声**：用户主动列举当前 17 家 web_search provider 并指出缺少 Exa（#13558），说明 provider 覆盖面被当作可用性指标。
- **沙箱“能用但拦住正当工具链”**：macOS 用户因 Seatbelt 转义错误在 `~/.cargo`、`~/.nvm`、`~/.pyenv`、`~/.local` 下全面受阻（#12137），属高影响体验问题（已关闭）。
- **发布体积门禁引发担忧**：x86_64 Linux 二进制约 0.7 MB（约 1%）余量逼近 64 MiB 硬上限（#11580），社区在讨论下一版如何处理，反映对发布可持续性的关注。
- 满意信号：SOP 静默失败、service logs 陈旧输出、浏览器探测超时分类等诊断问题在今日集中关闭，说明维护组对可诊断性反馈响应积极（#9786、#9901、#10821、#10757）。

## 8. 待处理积压

- **#5775**（2026-04-15，5 条评论，`priority:p2`，无 PR）— skill 级安全权限，积压最长的高价值安全请求之一。
  https://github.com/zeroclaw-labs/zeroclaw/issues/5775
- **#8858**（2026-07-08，`status:parking-lot`，Tracker）— 代码库“drift surfaces”审计，处于停放状态，需维护者决定是否排期。
  https://github.com/zeroclaw-labs/zeroclaw/issues/8858
- **#12697**（2026-11-23，9 条评论）— 运行时拆分 Tracker，已有 #13665 作为首个拆分 PR，需明确剩余模块归属决策。
  https://github.com/zeroclaw-labs/zeroclaw/issues/12697
- **#11580**（2026-10-06，`release-gate`、`needs-maintainer-review`，`release:v0.9.1`）— 发布体积门禁决策，已跨版本（v0.9.1 → 后续）未决，需维护者裁决。
  https://github.com/zeroclaw-labs/zeroclaw/issues/11580
- **#9872**（2026-08-09，6 条评论）与 **#12302**（2026-11-09，S0）— 委派沙箱/工作区隔离问题族，虽有 #13627，但需确认是否覆盖三条路径的全部用例后一并关闭。
  https://github.com/zeroclaw-labs/zeroclaw/issues/9872 · https://github.com/zeroclaw-labs/zeroclaw/issues/12302
- **PR #7821**（2026-06-17，`size:XL`、`risk:high`、`needs-author-action`）— `sandbox_policy` 规范 schema，创建逾半年仍待作者响应，是 #5775 等多条安全请求的前置模型。
  https://github.com/zeroclaw-labs/zeroclaw/pull/7821
- **PR #9420**（2026-07-26，`size:XL`、`risk:high`、`trusted contributor`）— Anthropic 存储 OAuth profile 支持，长时间处于待合并。
  https://github.com/zeroclaw-labs/zeroclaw/pull/9420
- **PR #13060**（2026-12-04，`size:XL`）— 捕获 tool/model/context 生命周期的横切重构，需维护者确认可独立评审的分片方式。
  https://github.com/zeroclaw-labs/zeroclaw/pull/13060

提醒：今日 32 条待合并 PR 中多条为 `size:XL` + `risk:high`（#13060、#7821、#9420、#13627），建议维护组优先给出分片/评审计划，否则将阻塞 #13258 所指的 v0.9.2 交付路径。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*