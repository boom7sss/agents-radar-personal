# OpenClaw 生态日报 2026-12-15

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-15 10:58 UTC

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

# OpenClaw 项目动态日报（2026-12-15）

## 1. 今日速览

- 今日无新版本发布；仓库处于高强度维护状态：过去 24 小时 Issues 更新 500 条（新开/活跃 308，已关闭 192），PR 更新 500 条（待合并 335，已合并/关闭 165），关闭/合并比例约 32%，说明积压清理在持续进行但仍以存量为主。
- 讨论热度高度集中在**稳定性与资源占用**：Gateway 内存/CPU 占用、事件循环卡顿、上下文扫描性能占据评论数前 30 的 Issues 中的绝大多数，多为 P0/P1 崩溃循环与消息丢失类问题。
- 近期主线修复方向明确指向 **2026.10.x–2026.12.x 的回归问题**：SQLite 状态 schema 缺列、worker 主机替换、鉴权提供方拒绝调度等。
- 今日新提的 PR 集中在移动端（iOS/Android）交互与 Web UI 细节修复，属于小步迭代；大型安全敏感 PR（如 `/private` 直聊不入记忆）仍处于 needs proof / security-review 阶段。

---

## 2. 版本发布

无新版本发布。

---

## 3. 项目进展（今日关闭/合入的重点条目）

今日已关闭的 Issues 中以下条目信号价值最高：

- **#193736 [CLOSED] Gateway 启动时批量 Node FD 警告**（P2，UX friction）— 插件源码物化阶段的噪声警告问题已关闭。  
  https://github.com/openclaw/openclaw/issues/193736
- **#143752 [CLOSED] 中断的包激活会遗留无法恢复的 CLI（P0，crash-loop）** — 包激活顺序（先移走 incumbent 再发布 candidate）导致的崩溃循环问题已关闭，属关键可用性修复。  
  https://github.com/openclaw/openclaw/issues/143752
- **#147620 [CLOSED] Secret egress proxy 无法替换 HTTP Basic 凭据中的受保护哨兵（git-over-HTTPS 恒 401）** — 安全性/鉴权类问题已关闭。  
  https://github.com/openclaw/openclaw/issues/147620
- **#212259 [CLOSED] 多智能体 explicit ownership 下 Activity-recap 句柄高频抛 AgentSelectionRequiredError（约 60–400 次/天）** — 该条目带 `clawsweeper:fix-shape-clear` 与 `queueable-fix` 标签，属可排队修复项，已关闭。  
  https://github.com/openclaw/openclaw/issues/212259
- **#166769 [CLOSED] Code Mode JSON 空白循环耗尽输出上限并丢失参数诊断**（P2）  
  https://github.com/openclaw/openclaw/issues/166769
- **#188953 [CLOSED] `openclaw wiki` 忽略 agents.defaults.systemAgent，explicit ownership 下需 --agent**（P2）  
  https://github.com/openclaw/openclaw/issues/188953
- **#77886 [CLOSED] 受保护配置变更的 owner 审批流程**（安全/产品决策类，创建于 2026-05-05，属长期条目结案）  
  https://github.com/openclaw/openclaw/issues/77886
- **#222495 [CLOSED] `openclaw update` 经 Gateway update.run 分派时被记录为 trigger:"api" / channel:"webchat" 并多出 notice:ack 步骤（P3）**  
  https://github.com/openclaw/openclaw/issues/222495

**评估**：今日关闭条目的分量集中在 P0/P2 稳定性与安全边界，对项目健康度是实质正向进展；但未出现带明确“已合并”标记的大型功能 PR 记录，功能面推进有限。PR 侧共 165 条已合并/关闭，主要集中在 version/release 相关的 Gateway、CLI 与 Web UI 修复（见第 4 节部分条目）。

---

## 4. 社区热点（评论数最多的 Issues）

| 排名 | Issue | 状态/优先级 | 评论 | 链接 |
|---|---|---|---|---|
| 1 | 降低受限 ARM64 主机上 Gateway 启动内存占用（1 GiB cgroup 下就绪后 OOM） | OPEN / P2 / crash-loop | 32 | https://github.com/openclaw/openclaw/issues/192547 |
| 2 | 大会话上下文读取在应用模型上下文上限前扫描全量 transcript（231,865 事件 Telegram 会话，每次 19–25 s） | OPEN / P1 | 28 | https://github.com/openclaw/openclaw/issues/185111 |
| 3 | `gateway restart` 实际成功却报失败且退出码 0；60 s 就绪预算硬编码不可配 | OPEN / P2 / stale | 16 | https://github.com/openclaw/openclaw/issues/161158 |
| 4 | Matrix 账号启动期间 reload/stop 导致 E2EE crypto store 被拒，之后每次启动均失败 | OPEN / P1 / data-loss | 16（👍1） | https://github.com/openclaw/openclaw/issues/196512 |
| 5 | 提交后插件激活失败，使模型目录与回复分派不可用直到重启 | OPEN / P0 | 13 | https://github.com/openclaw/openclaw/issues/152275 |
| 6 | 单 CPU 主机上 2026.9.9/2026.10.1 内存约为 2026.9.4 的 2.5 倍，启动与首回复慢 3–5 倍 | OPEN / P1 | 13 | https://github.com/openclaw/openclaw/issues/169797 |

**热点 PR**（今日更新、评论数最多）：#219519 `feat(acpx): select Mistral Vibe models in chat`（已关闭，XL，带 merge-risk 兼容性/可用性标记）。  
https://github.com/openclaw/openclaw/pull/219519

**诉求分析**：热度榜与“资源占用、长会话性能、启动/重启可靠性”三条主线完全重合。用户群体明显偏向 **自托管、长期运行的 Gateway 部署者**（受限内存主机、Kubernetes StatefulSet、多智能体 + 大量 cron 作业），他们关注的不是新功能，而是“7×24 稳定运行不 OOM、不卡顿、不丢消息”。#192547 与 #169797 的假设相互印证，指向 worker isolate 数量与启动期内存峰值是同一根因面。

---

## 5. Bug 与稳定性（按严重程度）

### P0
- **#152275 提交后插件激活失败导致模型目录与回复分派不可用** — OPEN，无 fix PR，需重启恢复。  
  https://github.com/openclaw/openclaw/issues/152275

### P1（崩溃循环 / 消息丢失 / 数据丢失）
- **#185111 大会话上下文读取扫描全量 transcript** — OPEN，有 source-repro，无 fix PR；231k 事件会话 19–25 s/次。  
  https://github.com/openclaw/openclaw/issues/185111
- **#196512 Matrix E2EE crypto store 进入不安全终态** — OPEN，`impact:data-loss, impact:message-loss`，无 fix PR。  
  https://github.com/openclaw/openclaw/issues/196512
- **#169797 单 CPU 主机内存放大 2.5×，启动慢 3–5×** — OPEN，标记 `needs-info`，无 fix PR。  
  https://github.com/openclaw/openclaw/issues/169797
- **#212504（2026.12.1）channel-bound 会话中 `system event` 轮次丢失发送权限，被拒发送仍会投递（重复消息）** — OPEN，需安全评审 + needs-info，无 fix PR。  
  https://github.com/openclaw/openclaw/issues/212504
- **#192524 2026.10.10 起，`auth: "aws-sdk"`（Bedrock 实例角色）拒绝所有定时 agentTurn** — OPEN，**已有 linked PR**，需安全评审。  
  https://github.com/openclaw/openclaw/issues/192524
- **#135704 iMessage `reply_to_guid` 反射绕过 echo 缓存，被当作新入站文本** — OPEN，**已有 linked PR**。  
  https://github.com/openclaw/openclaw/issues/135704
- **#176067 Windows 2026.10.3 交互轮次事件循环停滞 76–163 s，“worker task timed out”，SqliteReclamationInputsChangedError** — OPEN，无 fix PR。  
  https://github.com/openclaw/openclaw/issues/176067
- **#217697 重复 models.list RPC 与会话行投影阻塞 Gateway 主线程（50 分钟采样）** — OPEN，无 fix PR。  
  https://github.com/openclaw/openclaw/issues/217697
- **#159373 2026.9.6 主线程堆以约 0.35 GiB/h 增长，需每 12–15 h 重启** — OPEN，标记 `fix-shape-clear`，需信息。  
  https://github.com/openclaw/openclaw/issues/159373
- **#152846 Windows 事件循环停滞 60–68 s，主线程阻塞于同步 FS 系统调用** — OPEN，无 fix PR。  
  https://github.com/openclaw/openclaw/issues/152846
- **#219387 2026.12.10 lean profile：每次后台 usage-refresh 失败都替换共享 worker 主机，导致无关轮次失败（数据库连接丢失）** — OPEN，回归，无 fix PR。  
  https://github.com/openclaw/openclaw/issues/219387

### P2（行为/体验类）
- **#161158 `gateway restart` 假失败、退出码 0、60 s 预算硬编码** — OPEN，stale，需产品决策与维护者评审。  
  https://github.com/openclaw/openclaw/issues/161158
- **#211218 升级至 2026.12.1 后 GitHub publication 失败：缺少 `verified_email_json` 列** — OPEN，source-repro，属升级兼容回归。  
  https://github.com/openclaw/openclaw/issues/211218
- **#192688 群组轮次空最终回复时向群发送 “OpenClaw couldn't finish this request” 而非静默** — OPEN，stale，needs-live-repro。  
  https://github.com/openclaw/openclaw/issues/192688
- **#168743 macOS Control UI 在原生鉴权被拒后每 12–16 s 重连且无上限（4008 关闭 14,243 次）** — OPEN，stale。  
  https://github.com/openclaw/openclaw/issues/168743
- **#165663 Gateway 派生的 worker 子进程（Codex app-server、MCP 服务组）未回收 → 高 CPU/RSS、SQLite 锁竞争** — OPEN，stale。  
  https://github.com/openclaw/openclaw/issues/165663
- **#51860 macOS 硬编码 `~/Library/LaunchAgents`，无法免登录开机自启** — OPEN，stale，安全评审待办。  
  https://github.com/openclaw/openclaw/issues/51860

**Fix PR 状态判断**：以上 P0/P1 中仅 **#192524、#135704** 明确带 linked PR；其余多为 `clawsweeper:no-new-fix-pr`。P2 层的 #193736、#143752、#147620、#212259、#166769、#188953、#222495 今日已关闭，属稳定性的正向结案。整体看，**P1 崩溃/性能类积压仍是最大风险面**。

---

## 6. 功能请求与路线图信号

| 需求 | 状态 | 关联 PR | 判断 |
|---|---|---|---|
| 允许沙箱化智能体使用 `skill_workshop`（新增 opt-in `skills.workshop.allowSandboxedAgents`，默认 false） | Issue OPEN，需安全评审与产品决策 | 无 | https://github.com/openclaw/openclaw/issues/91676 |
| 受保护配置变更的 owner 审批流程 | Issue 已关闭 | 无 | https://github.com/openclaw/openclaw/issues/77886 |
| DM 会话 `/private`：永不写入记忆的私密对话 | PR #218361 OPEN，XL，需 security-review | **有 PR** | https://github.com/openclaw/openclaw/pull/218361 |
| 在 chat 中选择 Mistral Vibe（ACP）模型 | PR #219519 已关闭 | 已关闭 | https://github.com/openclaw/openclaw/pull/219519 |
| iOS 区分模型/路由变更与聊天回复；任务进度 pill 隐藏/刷新 | PR #223120 / #223118（今日新提） | — | https://github.com/openclaw/openclaw/pull/223120 · https://github.com/openclaw/openclaw/pull/223118 |
| Android 助手手势启动 Talk | PR #223119（今日新提，取代旧 PR #165136） | — | https://github.com/openclaw/openclaw/pull/223119 · https://github.com/openclaw/openclaw/pull/165136 |
| 浏览器扩展：agent 在用户登录期间改在其他标签页工作 | PR #218594 OPEN，**作者标注“on hold, please don't merge”** | — | https://github.com/openclaw/openclaw/pull/218594 |
| 记忆：recall store 满后允许 dreaming 提升被召回记忆 | PR #210779 OPEN，待补证明 | — | https://github.com/openclaw/openclaw/pull/210779 |
| 从 CLI/gateway 轮次创建 standing intents（需 owner-principal 作用域） | Issue OPEN，maintainer 提出 | 无 | https://github.com/openclaw/openclaw/issues/124987 |

**纳入下一版本的候选判断**（基于可见证据，非预测承诺）：
- 证据较充分、可能在较近周期落地的是**已有 linked PR** 的修复型条目：#192524（Bedrock 定时调度鉴权）、#135704（iMessage 回显缓存）。
- 标有 `status: 👀 ready for maintainer look` 且 `proof: sufficient` 的 **#203513（Telegram 会话 key 存为 chat 导致 helper 回复失败）** 具备较快合入条件。  
  https://github.com/openclaw/openclaw/pull/203513
- **#218361（/private）** 功能诉求强、设计影响面大（memory-core/LanceDB/wiki/QA-lab 多扩展），但带 `security-review-required` 与 `needs proof`，短期内更可能停留在评审阶段。
- 移动端 iOS/Android 交互改进（#223119/#223120/#223118/#218167）今日集中提交，显示 **移动端为当前活跃迭代面**。

---

## 7. 用户反馈摘要

**真实痛点（按出现频度）**

1. **受限主机/自托管部署过重**：Gateway 在 1 GiB 内存限制下能就绪但首轮真实模型响应前即 OOM；单 CPU 主机内存为旧版 2.5 倍、启动与首回复慢 3–5 倍。用户名 `poison` 报告的回归对比（2026.9.4 vs 2026.9.9/10.1）是本日最具说服力的性能证据。  
   https://github.com/openclaw/openclaw/issues/192547 · https://github.com/openclaw/openclaw/issues/169797
2. **长会话与多智能体规模下性能坍塌**：23 万事件的 Telegram 会话每次上下文快照 19–25 s；约 30 个常驻角色智能体、10 个并行工作时主线程 50 分钟卡顿采样；13 个 agent + 111 个 cron 作业（约 190 次/小时）需每 12–15 h 重启。  
   https://github.com/openclaw/openclaw/issues/185111 · https://github.com/openclaw/openclaw/issues/217697 · https://github.com/openclaw/openclaw/issues/159373
3. **Windows 平台体验显著落后**：多条独立报告显示事件循环停滞 60–68 s / 76–163 s，回复超时且端口仍在监听。  
   https://github.com/openclaw/openclaw/issues/152846 · https://github.com/openclaw/openclaw/issues/176067
4. **升级兼容性摩擦**：从 2026.9.7 升级到 2026.12.1 后 SQLite 缺列导致 GitHub 发布失败；2026.12.10 lean profile 的 worker 主机替换引发数据库连接丢失；2026.10.10 起 Bedrock 实例角色调度被拒。  
   https://github.com/openclaw/openclaw/issues/211218 · https://github.com/openclaw/openclaw/issues/219387 · https://github.com/openclaw/openclaw/issues/192524
5. **消息正确性与重复投递**：iMessage 反射绕过 echo 缓存、被拒消息仍会投递造成重复、Matrix E2EE 状态不可恢复——用户对“静默正确性”的容忍度低。  
   https://github.com/openclaw/openclaw/issues/135704 · https://github.com/openclaw/openclaw/issues/212504 · https://github.com/openclaw/openclaw/issues/196512
6. **长期无人值守部署缺口**：macOS `~/Library/LaunchAgents` 需登录后加载，断电或重启后 Gateway 不自启，与“常开家庭服务器”场景冲突。  
   https://github.com/openclaw/openclaw/issues/51860

**满意度侧证据**：多个条目附有完整复现环境（Node 版本、commit、cgroup 配置、perf/native stack 证据），并出现 👍 表态（如 #196512、#91676、#77886、#51860、#192524 各 1–2 赞），说明**报告质量高、用户愿意投入调试成本**，维护流程中的 `source-repro` 与 `clawsweeper` 标签体系得到了实际利用。

**不满意侧**：`stale` 标签普遍出现在 P2/P1 条目上（如 #161158、#168743、#165663、#51860、#192688），其中部分带 `needs-product-decision` 或 `needs-security-review` 长期未推进；用户对“重启后状态异常”“退出码与实际结果不一致”这类**静默错误**的抱怨集中在自动化/CI 依赖场景。

---

## 8. 待处理积压（提醒维护者关注）

按创建时间排序，均为今日更新但仍 OPEN 的长期条目：

| 创建日期 | 编号 | 内容 | 阻塞原因 | 链接 |
|---|---|---|---|---|
| 2026-03-21 | #51860 | macOS LaunchAgents 硬编码，无法免登录自启 | stale / 需安全评审 + 产品决策 | https://github.com/openclaw/openclaw/issues/51860 |
| 2026-06-09 | #91676 | 沙箱智能体 `skill_workshop` opt-in | 需安全评审 + 产品决策（👍2） | https://github.com/openclaw/openclaw/issues/91676 |
| 2026-08-17 | #124987 | CLI/gateway 轮次创建 standing intents | maintainer 提出，需安全评审/产品决策 | https://github.com/openclaw/openclaw/issues/124987 |
| 2026-09-02 | #135704 | iMessage 反射绕过 echo 缓存 | P1，已有 linked PR 待推进 | https://github.com/openclaw/openclaw/issues/135704 |
| 2026-09-27 | #159373 | 主线程堆 0.35 GiB/h 增长，需每 12–15 h 重启 | P1，`fix-shape-clear` 但 needs-info | https://github.com/openclaw/openclaw/issues/159373 |
| 2026-09-29 | #161158 | `gateway restart` 假失败 + 退出码 0 + 60 s 硬编码 | P2，stale，需产品决策 | https://github.com/openclaw/openclaw/issues/161158 |
| 2026-10-04 | #165136 | Android 原生助手唤起启动 Talk | PR 已由 #223119 取代，需明确关闭/合并结论 | https://github.com/openclaw/openclaw/pull/165136 |
| 2026-10-05 | #165663 | worker 子进程未回收 → CPU/RSS、SQLite 锁竞争 | P2，stale，needs-info | https://github.com/openclaw/openclaw/issues/165663 |
| 2026-10-10 | #168743 | macOS Control UI 无限重连 | P2，stale，needs-live-repro | https://github.com/openclaw/openclaw/issues/168743 |
| 2026-10-12 | #169797 | 单 CPU 内存回归 2.5× / 启动慢 3–5× | P1，needs-info | https://github.com/openclaw/openclaw/issues/169797 |
| 2026-09-18 | #152275 | 插件激活失败后模型目录与回复分派不可用 | **P0**，无 fix PR，需优先分流 | https://github.com/openclaw/openclaw/issues/152275 |

**待决策 PR 提醒**：**#218594** 状态为 `P1`、`proof: sufficient`，但作者正文明确写明“On hold. Please don't merge.”，需维护者给出明确处置结论以免长期悬挂。  
https://github.com/openclaw/openclaw/pull/218594

**维护者行动建议（基于数据）**：
1. 将 P0 **#152275** 与一组 P1 资源/崩溃类条目（#192547、#169797、#185111、#196512、#217697、#159373）合并为一次“Gateway 稳定性专项”，因为它们的复现环境与假设高度重叠。
2. 对带 linked PR 的 P1（#192524、#135704）优先完成安全/产品评审，避免继续堆积在 `needs-security-review`。
3. 为 `stale` 的 P1/P2 条目建立明确的结案标准（接受/拒绝/转为文档），减少长期未响应占比。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比分析
**数据日期：2026-12-15 | 数据范围：13 个开源项目社区动态**

---

## 1. 生态全景

今日生态呈现明显的**"稳定性工程季"**而非功能扩张季：纵观 13 个项目，仅 2 个发布版本（NanoBot v0.5.1、CoPaw v2.3.1、Hermes Agent v1.0.4 线内构建），而 PR 待合并队列普遍高企（Hermes 47 待合并 vs 3 合并、ZeroClaw 45 vs 5、CoPaw 33 vs 15），合入吞吐成为全生态共同瓶颈。活动重心从"新能力"转向**资源占用、并发安全、数据一致性、静默失败**四类问题上——OpenClaw 的 Gateway OOM、PicoClaw 的 send-on-closed-channel 崩溃、ZeroClaw 的 S0 内存丢失、NanoClaw 的快照覆盖新数据，指向同一种成熟压力。治理层面出现分化信号：PicoClaw 已因维护缺席催生社区 fork（#3417 持续 10 周），而 CoPaw/ZeroClaw 则通过关闭长期积压（CoPaw #7888/#6831、ZeroClaw #11620）释放正向信号。生态进入**"能否 7×24 稳定自托管"**这一硬门槛的淘汰阶段。

---

## 2. 各项目活跃度对比

| 项目 | Issues（活跃/关闭） | PR（待合并/已合关） | Release | 社区互动 | 健康度评估 |
|---|---|---|---|---|---|
| **OpenClaw** | 500（308/192） | 500（335/165） | 无 | 高（最高 32 评论） | ⚠️ **高压运行**：积压清理中但 P1 崩溃／性能债最厚，P0 #152275 无 fix PR |
| **NanoBot** | 19（6/13） | 146（6/140） | v0.5.1 | 中（#4010 4👍） | ✅ **良好偏紧**：关闭率 95.9%，但修复多为"补近期重构的漏"，测试覆盖需加强 |
| **Hermes Agent** | 50（48/2） | 50（47/3） | v1.0.4 + 2 canary | 中高（最高 14 评论/11👍） | ⚠️ **堆积中**：Desktop 重设计回归 #163051 持续吸收，多项 P2 近两月无 fix，PR 队列 47:3 |
| **PicoClaw** | 5（4/1） | 7（1/6） | 无 | 低（#3417 累计 8 评论） | 🔴 **结构性风险**：#3417 维护缺席 10 周已致社区 fork；4 新 Bug 中 3 无修复，但 CVE fix PR 已就绪 |
| **NanoClaw** | 4（2/2） | 8（5/3） | 无 | 极低（全部 0–1 评论） | ✅ **中高、口径闭环**：3 修复均为数据安全级，呈现"自报告—自修复"良性循环；#2651 挂 6.5 个月未决 |
| **LobsterAI** | 2（1/1） | 19（3/16） | 无 | 极低 | 🟡 **内强外弱**：维护者单人主导 16 条合入，但外部 PR（#3091 挂 31 天）与社区互动严重不足 |
| **CoPaw** | 48（36/12） | 48（33/15） | v2.3.1 | 中（最高 5 评论） | 🟡 **稳态推进**：长期积压 #7888/#6831 收口，但 4 项高危完整性 Issue 全无 fix PR |
| **ZeroClaw** | 25（24/1） | 50（45/5） | 无 | 中高（#12697 7 评论） | ⚠️ **输入旺盛、吞吐偏低**：memory 子系统 S0 数据丢失集中，2 架构 tracker 长期未落地 |
| **Moltis** | 1（0/1） | 3（1/2） | 无 | 无 | 🟡 **低强度维护**：#1331 到期资产问题关闭无说明（ElevenLabs 音色 12-31 失效） |
| **ZeptoClaw** | 0 | 2（1/1） | 无 | 无 | 🟡 **近停滞**：仅 dependabot 依赖升级，对外可见活跃度完全由机器人贡献 |
| **NullClaw / IronClaw / TinyClaw** | 0 | 0 | 无 | 无 | ⚪ 过去 24 小时无活动 |

**汇总数据点**：今日全生态仅 3 个版本发布；Issues 总更新约 654 条（OpenClaw 占 76%）；PR 总更新约 785 条（OpenClaw 占 64%）；待合并总量约 434 条，合并/关闭约 350 条。

---

## 3. OpenClaw 在生态中的定位

**规模与量级差异**：OpenClaw 单日 Issues 更新 500 条，是第二名 Hermes Agent（50）的 **10 倍**、CoPaw（48）的 10 倍以上；PR 更新 500 条 vs Hermes 50。其社区与协作密度不属于同一切片——本报告中其他项目合计的 Issue 更新量不足 OpenClaw 的 1/3。这决定了 OpenClaw 的维护模式更接近"平台级开源基础设施"，而非单体助手项目。

**能力与生态层面的独特性**：
- **多通道接入广度**：Telegram、Matrix、iMessage、GitHub publication 等均有独立 Issue 与回归报告，是生态中通道覆盖最广的项目（NanoBot 有 Telegram，ZeroClaw 有 Forgejo/WeChat/SimpleX，PicoClaw 有多通道但正处并发重构）。
- **多智能体编排与 ownership 模型**：explicit ownership、`agents.defaults.systemAgent`、Activity-recap 句柄、cron 作业调度等独占概念（#212259、#188953、#159373 涉及 13 agent + 111 cron 的规模场景）。其他项目中仅 ZeroClaw 有 Goal Mode / cron 概念（#10341、#13383）且长期未落地。
- **安全边界体系独立成线**：Secret egress proxy（#147620）、owner 审批流程（#77886）、`/private` 直聊不入记忆（#218361）、沙箱化 `skill_workshop`（#91676）——多扩展点 × 多评审门槛的治理结构，在同生态中无对应物。

**技术路线差异**：
- OpenClaw 采用**Gateway 中心 + worker isolate 进程化**架构，代价是启动期内存峰值与 worker 回收问题（#192547、#169797、#165663），收益是会话持久化与多通道统一调度。对比 NanoBot 的 WebUI 客户端层重构（#7341/#7343/#7347 三连修）与 PicoClaw 的 `channels/manager` 全局锁模型，OpenClaw 的抽象层级更高，但故障放大面也更广（一个 worker 主机替换即导致无关轮次失败，见 #219387）。
- 桌面形态差异：Hermes Agent / LobsterAI / Moltis / CoPaw 主攻 Desktop 交互体验与计费可见性；OpenClaw 则明确面向 **自托管、常开 Gateway 部署者**（Kubernetes StatefulSet、1 GiB cgroup 主机），用户诉求是"7×24 不 OOM、不卡顿、不丢消息"（见热点榜 1/2/4/6 位）。

**社区成熟度对比**：OpenClaw 具备成形的**贡献基础设施**——`clawsweeper:fix-shape-clear`、`queueable-fix`、`source-repro`、`proof: sufficient`、`proof: insufficient` 等标签体系，配合可复现环境报告（perf/native stack 证据、Node 版本、commit、cgroup 配置），举报质量显著高于其余项目（多数仅 0–1 评论且无复现）。但代价是标签流程也在制造堆积：多条 `stale` + `needs-product-decision` 组合（#161158、#51860）跨越 9 个月未决。

**短板提示**：OpenClaw 功能面推进力最弱——今日无"已合并"标记的大型功能 PR，唯一 XL 级新能力 PR #218361（`/private`）停在 `security-review-required` + `needs proof`；对比 CoPaw 已启动 2.3.2b1 预发布（#9284）与 hermnes 的计费/额度 PR 群，OpenClaw 处于**"稳定性债优先、功能扩张滞后"**的相态。

---

## 4. 共同关注的技术方向

### 4.1 静默失败必须显式化（涉及 6+ 项目）
跨项目最高频的元诉求。各项目独立报出同一模式——**错误被当作成功或空值处理**：
- **OpenClaw**：`gateway restart` 实际成功却报失败、退出码 0（#161158）；被拒发送仍投递造成重复（#212504）
- **NanoBot**：`fallbackModels` 静默钳制上下文窗口、无警告无状态显示（#7313）；上下文超限只给 "internal error"（#7325）；MCP `structuredContent` 静默丢弃为 `(no output)`（#7314）
- **CoPaw**：#9172 QQ 通道下载失败静默吞掉、"机器人装死不回"、日志无 ERROR/WARNING；#9184 备份写失败仍报成功；#9156 读失败被当空可覆盖原内容
- **ZeroClaw**：Forgejo 通道 `mention_only` 场景静默丢弃 mention（#13305）
- **Hermes Agent**：新聊天首条消息静默丢失无报错（#152701）；`pm repair` 提示无文件名无 traceback（#147781）
- **NanoClaw**：Teams 审批报错信息（"Only an approver can answer this"）与真实原因（ID 缺 `teams:` 前缀）不符（#4681）

**共同诉求**：失败必须可归属、可定位、不可静默降级为成功；配置类失效必须可见（警告 + `status` 呈现）。

### 4.2 长会话 / 多智能体规模下的性能与资源
- **OpenClaw**：231,865 事件会话上下文快照 19–25 s/次（#185111）；30 个常驻角色 agent + 10 并行工作时主线程 50 分钟卡顿（#217697）；主线程堆 0.35 GiB/h 增长、13 agent + 111 cron 需每 12–15 h 重启（#159373）；1 GiB cgroup 下就绪后 OOM、单 CPU 内存放大 2.5×（#192547、#169797）
- **Hermes Agent**：大 `config.yaml` 下 REST 整体 30s 超时（#131658）；压缩对慢辅助模型无限重试无退避（#107516）
- **NanoBot**：v0.5.1 专门削减"长会话重复工作"并降低断线恢复 checkpoint 写入量

**共同诉求**：内存峰值、启动时间、长会话扫描开销与 worker 生命周期管理是同一根因面，需要统一的资源预算与隔离机制。

### 4.3 并发安全与数据一致性（memory / 会话 / 更新流程）
- **PicoClaw**：`channels/manager` 同根因簇——send-on-closed-channel panic + 消息丢失（#3497）、全局锁下无界排空卡死全通道（#3496）、单 dispatcher 慢目的地阻塞无关通道（#3498，已关闭）、reload 替换 media store 致孤儿引用与文件残留（#3499）
- **ZeroClaw**：Qdrant 更新先删旧再写新致丢数据（#13377，S0）；`memory clear` 跨 agent 误删（#13308，S0）；带点号 session_id 写成功读不回（#13395）；Markdown 后端读 `data_dir` 不显示工作区（#13390）；SQLite 静默覆盖已替代内存修复 PR（#13310）
- **NanoClaw**：重试 cutover 恢复旧快照覆盖新数据（#4605，高）；cutover 在停服杀 agent 之后才检查快照空间（#4478，已修）
- **CoPaw**：孤儿 transcript 行致整个工作区启动失败（#9215）；容器重建清空插件 pip 依赖（#9283）；inbox 读失败被当空覆盖原内容（#9156）
- **NanoBot**：#7311 `sessions.clear()` 后系统提示仍残留空闲压缩摘要（跨会话上下文污染，无 fix PR）

**共同诉求**：共享实例上多 agent、多 profile 运行已成为常态使用模式，要求原子写入语义与作用域隔离。

### 4.4 消息投递语义：区分"进度"与"答案"
- **NanoBot**：单轮多工具调用连发 Telegram 消息逐条触发提醒（#7289/#7292）；进度更新吞掉最终回复（#7278）；流式重复文本（#7315）；Telegram 引用上下文丢失（#7294）
- **OpenClaw**：被拒发送仍投递（#212504）；iMessage `reply_to_guid` 反射绕过 echo 缓存（#135704）
- **Hermes Agent**：ACP 把最终回复渲染两次（#141919）
- **PicoClaw**：出站慢目的地延迟无关通道（#3498）

**共同诉求**：投递语义需要显式分层（进度 / 最终答案 / 静默），并对重复投递做确定性去重。

### 4.5 模型/提供方配置的可信性
- **OpenClaw**：`auth: "aws-sdk"` Bedrock 实例角色拒绝所有定时 agentTurn（#192524，有 linked PR）
- **ZeroClaw**：`timeout_secs` 无法覆盖 300s 硬编码超时（#10884，p1 已接受但无 PR）；`PairingCodePolicy` 默认 32 位而 UI 限制 6 位（#12783）；自定义 URI 的 anthropic 族别名探测失败（#13361）；需 `reasoning_content` 的 provider 多轮失败（#12361）
- **CoPaw**：内置 provider 把 `api_key_prefix` 硬编码为 `sk-`，拒绝官方 `pk-` key（#9253）
- **Hermes Agent**：provider 兜底切换保留 Anthropic `speed` 参数致 OpenAI 兼容 provider 抛 `TypeError`（#122010）
- **LobsterAI**：模型网关瞬态 502 使任务 3.5 秒内耗尽重试（#3426 已修，改为步骤内最多 5 次）；opencode 无法连接而官方 DSH 可以（#3419）；MiniMax 默认模型加入 `DeepSeek-Flash`（#3393）

**共同诉求**：配置项存在则行为须匹配；提供方规则应由配置而非硬编码假设决定；瞬态故障应有可取消的退避重试。

### 4.6 可插拔能力与 MCP 生态
- **NanoBot**：当日 6 条新开/活跃 Issue 中 3 条为 MCP preset / 搜索后端请求（Spicrawl #7344、Treg #7352、OpenSERP #7338）；"Let nanobot use a browser"（#7339）当日关闭，暗示维护者倾向既有扩展路径
- **OpenClaw**：`skill_workshop` 沙箱 opt-in（#91676）、从 CLI/gateway 轮次创建 standing intents（#124987）
- **Hermes Agent**：`web_search` 可选 `objective` 参数（#168679 + PR #170396）
- **ZeroClaw**：WeChat iLink 格式化（#13398）、SimpleX 通道（#12316）、自定义图像生成 provider（#13396）、Hindsight 记忆后端（#13369）
- **CoPaw**：离线 `image-edit` 插件（#9236，隐私与离线可控）

**共同诉求**：用户希望以**配置而非代码**方式挂载外部能力，MCP preset 与"预设目录"可能取代核心代码扩张。

### 4.7 持久会话与跨设备连续性
- **ZeroClaw**：#13084（XL）持久历史跨 CLI/RPC/ACP/gateway/channel 激活、#12654 ACP 切换并导入旧 `gw_*` 会话
- **LobsterAI**：remote 三连修（#3425 存活探测与无人值守恢复、#3417 健康 worker 移出主线程、#3415 瞬态断连后恢复同步）、#3423 已投递文件证据持久化
- **OpenClaw**：#196512 Matrix E2EE crypto store 进入不安全终态、data-loss
- **Moltis**：#1374（唯一 OPEN）通过 Sheprd 中继验证配对/重连/流式聊天
- **Hermes Agent**：#28690 跨会话主动感知与协调（架构级，5 月提出至今无 PR）

---

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent | NanoBot | CoPaw | ZeroClaw | PicoClaw | LobsterAI | Moltis / NanoClaw / ZeptoClaw |
|---|---|---|---|---|---|---|---|---|
| **功能侧重** | 多通道 Gateway + 多智能体 ownership + 安全边界 | Desktop 生态 + 计费/额度可见性 + 浏览器能力 | WebUI 会话正确性 + Telegram 通道降噪 + 长会话压缩 | 移动 Web App + 云/本地工作区切换 + 多平台兼容 | 多 provider 契约 + memory 后端多样（SQLite/Qdrant/Markdown/Hindsight）+ Goal Mode | 多通道并发 + exec 工具安全守卫 | DSH 模型网关容错 + remote 无人值守同步 + PPT 曝光 | Moltis：桌面回复级操作；NanoClaw：更新流程原子性；ZeptoClaw：依赖维护 |
| **目标用户** | 自托管、长期运行、K8s/受限内存主机部署者 | Desktop 桌面用户 + 团队 fleet / 多 profile | 个人自托管 + Telegram 重度用户 | Docker/服务器 + 端口穿透部署者 + 移动端审批 | 多 agent 共享实例 + 企业自托管（rootless/远程容器） | 多目的地并行推送的自托管者 | "桌面算力主体、移动交互入口"的混合使用者 | Moltis：creative 技能用户；NanoClaw：WhatsApp/Teams 群聊中日常问答；ZeptoClaw：无社区可见 |
| **技术架构** | Gateway 中心 + worker isolate 进程化 | Desktop 重设计（#152168 后）+ cron/monitor 作业 + 插件钩子（`transform_llm_output`） | 客户端核心层（client core）+ 共享 chat outbox + Rich 标记 | 云工作区 + Relay + 通道 ingress + SDK 通道 | Rust CLI + RPC/ACP/gateway/channel 多入口 + `zeroclaw-runtime` 待拆 crate | Go channels/manager（全局锁 + 单 dispatcher） | Electron + DSH 内置（0.3.0-rc.2）+ worker_threads 监控器 | Moltis：桌面 Moonframe agent chat + GraphQL/WS 中继；NanoClaw：cutover 快照机制；ZeptoClaw：Rust 镜像依赖 |
| **强项** | 通道广度、多智能体规模、安全体系、贡献基建（标签/复现） | 计费透明度、浏览器下载审查、文档系统性修正 | 响应速度（24–48h 关闭）、关闭率 95.9%、扩展文档可发现性 | 移动端闭环（手机处理审批）、跨平台修复密度 | 讨论质量（架构 tracker）、provider 抽象推进 | CVE 响应（PR #3500 已就绪） | 维护者吞吐高、remote 稳定性投入明确 | NanoClaw：用户自提 PR 闭环、Issue 模板有效 |
| **弱项** | 功能面推进最弱、P1 崩溃债最厚、P0 无 fix PR | PR 队列 47:3、多项 P2 近两月无 fix、PR 自附"未验证/估算"免责 | 修复多为补重构漏、WebUI 系列收尾 PR #7350 未合并 | 4 项高危完整性 Issue 无 fix、XXXL PR 审查成本高 | 合并吞吐 5/50、memory 无原子写入语义、架构 tracker 长期停滞 | **维护缺席 10 周已致 fork**、并发根因簇未重组 | 外部 PR 分配低（#3091 挂 31 天）、社区互动弱 | Moltis：关闭无说明、Issue 零讨论；ZeptoClaw：活跃度完全由 bot 贡献 |

**关键架构分歧点**：OpenClaw 与 CoPaw/ZeroClaw 选择"**多入口 + 中心调度**"（Channel 统一在 gateway/relay 层收敛），代价是并发与资源管理复杂度；Hermes Agent / Moltis / LobsterAI 选择"**桌面优先 + 云同步补偿**"，代价是 Desktop 重设计回归与同步状态机边界；NanoBot / NanoClaw 选择"**通道内正确性优先**"，把复杂度下沉到消息投递与更新原子性，是当前单位投入产出比最高的一类。

---

## 6. 社区热度与成熟度分层

### 第一层：平台级高压运行（质量问题优先）
- **OpenClaw** — 单日 500 Issue / 500 PR 更新，讨论量最高（32 评论），但结构性问题最重：P0 #152275 无 fix PR；两个 P1 有 linked PR（#192524、#135704）卡在 `needs-security-review`；`stale` 标签出现在 P2/P1 上（#161158、#168743、#165663、#51860）。**阶段判断：质量巩固期 + 稳定性专项尚未立项**（建议合并 #152275/#192547/#169797/#185111/#196512/#217697/#159373 为一次专项）。
- **ZeroClaw** — 24 活跃 Issue / 45 待合并 PR，讨论质量高（架构 tracker 7 评论），但 5/50 的合并率与 memory 子系统 S0 集中是硬约束。

### 第二层：快速迭代但护栏不足
- **Hermes Agent** — 47 待合并 vs 3 合并，多项 PR 自述"依赖种子数据估算"（#170326）、"未走真实 HTTP 网关"（#170254）、"不可用于不可信 HTML"（#170361）。**阶段判断：功能面上稳步前进，稳定性债与验证缺口在累积**。
- **CoPaw** — 36 新开 Issue / 33 待合并 PR，2.3.2b1 预发布已启动（#9284），但 XXXL/L 级 PR（#9171/#9286/#8921/#9052）审查周期长，80 天积压的 #7888 今日才关（近 3 个月）。**阶段判断：稳态推进，但低风险小修复存在发现/排期瓶颈**（#6831 挂 4 个月，修复面 size/XS）。
- **LobsterAI** — 16/19 PR 由单一维护者当日合入，外部贡献低。**阶段判断：内强外弱，社区参与度是短板**。

### 第三层：质量巩固 + 时效性修复（收缩期）
- **NanoBot** — 关闭率 95.9%（140 合关 vs 6 待合并），v0.5.1 补丁聚焦长会话与恢复；但 8 条缺陷类 Issue 同日关闭、含 2 条 p1 回复交付失败 + 1 条前序修复引发平台回归（#7349），说明**近期 WebUI/通道层重构的测试覆盖需要加强**。**阶段判断：质量巩固期，修复密度高但产出偏"补漏"**。
- **NanoClaw** — 3 修复全为数据安全级，用户自提 PR 形成良性闭环；但 #2651（安全加固）挂 6.5 个月、镜像刷新 PR 重复提议（#4682/#4684 同 release 线双时间戳）。**阶段判断：小规模高质量维护，流程效率待优化**。

### 第四层：低强度 / 停滞
- **Moltis** — 2 合入 PR 均为聊天 UI 打磨；唯一能力型 PR #1374（中继/流式验证）未合并；#1331 关闭无说明，ElevenLabs 音色 12-31 到期风险未确认解决。
- **ZeptoClaw** — 仅 dependabot 动作，Issue 区 0 条，#728 积压 21 天后被 #730（1.98→1.100）取代；对外可见活跃度完全由 bot 贡献。
- **NullClaw / IronClaw / TinyClaw** — 24 小时无活动。

### 治理风险独立项
- **PicoClaw** — 唯一出现**生态分叉**的项目：#3417（Active Fork & Continued Maintenance，2026-10-06 创建，8 评论，今日仍更新）明确表述"该仓库当前看起来无人维护，社区仍有显著兴趣与需求"。6 条 PR 关闭全为历史积压（跨度 3 月至 11 月），**从创建到关闭等待期过长是协作流程的主要效率瓶颈**。这是本报告中唯一"不回应本身正在成为生态分叉直接原因"的案例。

**分层总结**：生态整体处于**"合入吞吐 < 输入速度 + 稳定性债集中暴露"**的相态。健康信号集中于 NanoClaw（闭环）、NanoBot（响应速度）、CoPaw（长期积压收口）；风险信号集中于 OpenClaw（P1 积压 + 功能滞后）、Hermes Agent（PR 堆积 + 自附验证免责）、PicoClaw（治理缺席）。

---

## 7. 值得关注的趋势信号

### 信号一：自托管部署门槛正在成为生态筛选器
OpenClaw 用户群体明确指向"受限内存主机、1 GiB cgroup、单 CPU、Kubernetes StatefulSet、13 agent + 111 cron"（#192547、#169797、#159373、#217697）；CoPaw 有 4 条高危来自容器场景（#9204 端口穿透、#9283 容器重建丢依赖、#7888 自建 Docker）；ZeroClaw 出现 Podman/rootless/远程容器需求（#13397）。**参考价值**：个人 AI 助手的真实生产形态是**长期运行的资源受限环境**，内存峰值、启动时间与资源预算隔离应作为架构第一约束，而非事后优化。

### 信号二："配置项存在但行为不符"是仅次于崩溃的用户摩擦源
ZeroClaw `timeout_secs` 不覆盖 300s 硬编码（#10884，p1 已接受但无 PR，状态标注与事实不符）、`PairingCodePolicy` 32 位而 UI 6 位（#12783）；CoPaw SiliconFlow `sk-` 硬编码拒绝官方 `pk-` key（#9253）；OpenClaw #161158 退出码与实际结果不一致；NanoBot #7313/#7325/#7314 三连静默失效。**参考价值**：配置系统应内置**生效性自检与状态呈现**（警告 + `status`/`/model` 展示），否则用户会把"配置存在"当作"已生效"。

### 信号三：消息投递语义分层成为硬性需求
"向当前会话发送内容" ≠ "已回答问题"——NanoBot #7328 的表述直接点破这一语义缺口（进度更新掩盖最终回复、流式图片说明重复、"same-chat message 抑制最终回复"#7278）。OpenClaw 侧则是"被拒消息仍投递"（#212504）与 iMessage 回显反射（#135704）。**参考价值**：Agent 框架应显式建模 `progress` / `final` / `silent` 三类投递意图，并保证最终答案的投递**不可被进度消息遮蔽**，同时具备确定性去重。

### 信号四：memory / 会话持久化是下一阶段架构竞争点
ZeroClaw 把 memory 做成多后端（SQLite/Qdrant/Markdown/Hindsight #13369）但暴露跨后端一致性缺陷（#13308/#13377/#13395/#13390）与"无原子写入语义"；OpenClaw 的 memory 扩展面（memory-core/LanceDB/wiki/QA-lab）使 `/private` PR 需多扩展联动评审（#218361）；NanoBot #7311 显示压缩摘要会跨会话污染；ZeroClaw #13084（XL）在做跨入口持久历史。**参考价值**：memory 正在从"功能"变为"需要原子性、作用域隔离与跨后端一致性的存储子系统"；多 agent 共享实例场景要求按 agent/namespace 隔离 key 语义。

### 信号五：静默失败治理将成为质量基线
六个项目独立报出同一模式（详见 4.1），且用户表述高度一致——CoPaw #9172 "没有任何相关 ERROR/WARNING，无从判断是权限、网络、代理还是载荷形状"；Hermes #152701 "无报错"；NanoClaw #4681 报错信息与真实原因不符。**参考价值**：请把"失败必须可归属"写进设计规范——错误需带上层失败点、被吞掉的异常需上抛或降级隔离，"写失败当成功/读失败当空"应被视作缺陷而非容错。

### 信号六：MCP 正在成为主要扩展面，preset 目录化趋势明确
NanoBot 当日 6 条 Issue 中 3 条为 MCP preset/搜索后端请求（#7344/#7352/#7338），且"浏览器能力"请求（#7339）当日被关闭，暗示维护者倾向既有扩展路径；ZeroClaw 同向（SimpleX 通道、自定义图像 provider、Hindsight 后端、web search Codex 后端 #12844）。**参考价值**：外部能力接入更可能以**可发现、可配置的预设目录**形式进入版本，而不是核心代码扩张；开发者应优先投资 MCP 适配与 preset 分发机制。

### 信号七：安全守卫模型从"禁词黑名单"转向"执行路径约束"
PicoClaw PR #3500（CVE-2026-36045）证明命令 denylist 可被 `bash -c`、`echo id | /bin/sh`、`curl … | /bin/sh`、`python…` 绕过；ZeroClaw PR #12937 用 `zsh -f -c` 避免读取 `$HOME/.zshenv` 等启动文件。**参考价值**：基于字符串黑名单的 exec 守卫已被实证不足；需要执行路径约束、子进程环境隔离与符号链接/启动文件防护；同时注意此类加固可能带来**行为面破坏性变更**（此前被允许的 `bash -c` 类调用会被拦截），合并前需评估合法脚本场景兼容性。

### 信号八：跨平台（Windows / macOS）落后是系统性而非偶发
OpenClaw 两条独立 Windows 事件循环停滞报告（#152846 60–68 s、#176067 76–163 s）、macOS LaunchAgents 硬编码 `~/Library/LaunchAgents` 无法免登录自启（#51860）、Control UI 无限重连（#168743）；Hermes Linux Desktop Read Aloud 杂音（#161007）、macOS LaunchAgent 未设 `ProcessType=Interactive` 已 5 个月（#72210）；CoPaw Windows 路径/版本识别/shell 差异（#9189/#9074/#9160）；PicoClaw 无；NanoBot 甚至出现"前序修复引发 Windows 图片回归"（#7349）。**参考价值**：跨平台不只是打包问题——事件循环阻塞、PATH 发现、版本检测、路径前缀（`\\?\C:\…`）都需独立测试；macOS 免登录自启与 Windows 事件循环应纳入发布准入项。

### 信号九：合入吞吐与验证门槛成为生态级瓶颈
Hermes 47 待合并 vs 3 合并、ZeroClaw 45 vs 5、CoPaw 33 vs 15、OpenClaw 335 vs 165——同时出现"`ci-reviewed` PR 自述未走真实 HTTP 网关/依赖种子数据估算/Windows 路径未验证"（Hermes）。**参考价值**：这里存在**验证不足与合入量不足的双重瓶颈**；建议明确合入准入门槛与 reviewer 排期，否则高价值修复（如 OpenClaw #192524/#135704 的 linked PR、PicoClaw #3500 的 CVE 修复、ZeroClaw #12937 的 `risk:high` 安全修复）会因等待评审而持续积压。

### 信号十：治理透明度正在成为项目选择因素
PicoClaw #3417（10 周未回应 → 社区 fork）、NanoBot #4010（7 个月、4👍、当日仍更新）/ #4231（半年、易实现）需路线图表态、Hermes #28690（5 月提出、架构级需求无 PR）、LobsterAI #3091（社区 PR 挂 31 天）、NanoClaw #2651（6.5 个月）、CoPaw #8921/#9052（L 级 PR 挂 20/12 天）。**参考价值**：对需要长期运行的个人助手，用户最在意的是**可持续性担保**而非单点功能；建议给出明确路线图结论（采纳/延期/社区 PR 实现）并引入分级响应 SLA（安全 < 72h、Bug < 7d、i18n/CI < 30d）。

### 信号十一：计费与额度透明化成为桌面端竞争差异点
Hermes Agent 集中投入：#169701 上下文弹窗新增"计划额度"（工具上下文接近满与套餐接近耗尽不再混淆）、#170326 routine 成本展示与 Usage 排行（自附"估算非真实扣费"警告）、#170330 浏览器下载保存前审查。LobsterAI 亦有模型默认项打磨（#3393）。**参考价值**：当 agent 成本从订阅转向按量时，**"额度/成本可见性"是与稳定性同级的信任要素**，但必须明确区分估算与真实计费。

### 信号十二：资产与外部依赖的时效性管理被忽视
Moltis #1331：`ascii-video` 技能资产硬编码 19 个 ElevenLabs 默认 voice ID，官方将于 2026-12-31 失效；Issue 已 CLOSED 但无评论、无修复说明。**参考价值**：技能/插件内置的大量第三方 ID、端点与凭据存在**可预期的外部漂移**，建议为资产建立到期校验与参数化替换流程，避免静默降级。

---

**数据说明与缺口**：本报告严格基于所提供各项目 2026-12-15 数据快照，未做推断性补全。已知数据缺口：Nano

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报（2026-12-15）

## 1. 今日速览

项目今日处于**高强度维护窗口**：过去 24 小时 Issues 更新 19 条（新开/活跃 6，已关闭 13），PR 更新 146 条（待合并 6，已合并/关闭 140），关闭率约 95.9%，属于典型的批量清理与回归修复日。核心主题集中在三处：WebUI 断线重连后的消息顺序与历史回放正确性、Telegram 通道的工具提示/进度消息降噪、以及 v0.5.1 之后的图像回复与上下文窗口回归修复。同时发布补丁版 v0.5.1，聚焦长会话重复工作削减与断线恢复。整体健康度**良好但偏紧**：待合并 PR 仅 6 条、积压清理彻底，但大量 p1/p2 回归在同一天集中关闭，说明近期重构引入了需要快速响应的稳定性缺口。社区侧仍有多条长期未响应的功能请求（#4010、#4231，均创建于 2026-05/06 且当日仍有评论），建议维护者给出路线图表态。

## 2. 版本发布

### v0.5.1（补丁版本）

来源：`v0.5.1: v0.5.1`（GitHub 数据未提供独立 release 链接）

**更新内容**
- **长会话重复工作削减**：`nanobot` 在工具调用之间复用稳定的 prompt 内容，减少重复计算。
- **恢复检查点写入量降低**：断线恢复时的 checkpoint 写入数据更少。
- **token 计数器增强**：新增 `cl100k_base` 词表支持（原文在此处截断）。

**破坏性变更**：所提供材料中未提及任何破坏性变更。

**迁移注意事项**：材料未给出升级步骤或配置变更要求。鉴于 v0.5.0 已存在 `fallbackModels` 上下文窗口截断、Rich 标记崩溃、MCP `structuredContent` 丢弃等已知问题（见第 5 节），若当前停留在 0.5.0，建议升级并重点验证长会话压缩与图像回复行为。

## 3. 项目进展

今日关闭 PR 中，WebUI 客户端核心层重构与通道层修复构成主线进展：

| PR | 状态 | 推进内容 |
|---|---|---|
| [#7328](https://github.com/HKUDS/nanobot/pull/7328) | CLOSED（p1，bug/channel） | 修复通道 Markdown 图片渲染，并在进度更新后保留最终回复。原问题：Telegram 开启流式时图片说明重复；关闭流式时进度消息可能完全掩盖最终报告；“向当前会话发送内容”不等于“已回答问题”。 |
| [#7342](https://github.com/HKUDS/nanobot/pull/7342) | CLOSED（p2，enhancement/channel） | Telegram 工具提示合并分组、进度消息静默发送、可选为私有话题自动命名。直接对应 Issue [#7289](https://github.com/HKUDS/nanobot/issues/7289)、[#7292](https://github.com/HKUDS/nanobot/issues/7292)、[#7291](https://github.com/HKUDS/nanobot/issues/7291)。 |
| [#7349](https://github.com/HKUDS/nanobot/pull/7349) | CLOSED（p2，regression） | 恢复 Windows 平台生成图片的回复显示。根因：#7328 之后 CommonMark 将实例目录前的 `\.` 视为转义点，网关拿到错误路径。 |
| [#7343](https://github.com/HKUDS/nanobot/pull/7343) | CLOSED（p2，bug/webui） | 同一 session ID 跨网关时隔离聊天历史与草稿，避免第二个网关先显示第一个网关的记录。 |
| [#7347](https://github.com/HKUDS/nanobot/pull/7347) | CLOSED（p2，bug/webui） | 共享 chat outbox，跨重连保持发送顺序；修复连接打开监听器抢先发送、可变选项污染已提交消息的问题。 |
| [#7341](https://github.com/HKUDS/nanobot/pull/7341) | CLOSED（p2，bug/webui） | 网关请求保留在 client core，重连时仅回放待处理工作；消除侧边栏更新重复发送。 |
| [#7345](https://github.com/HKUDS/nanobot/pull/7345) | CLOSED（p2，bug/webui） | 首次 prompt 使用常规发送动画，消除欢迎页临时气泡、重复草稿与再次跳转动画。 |
| [#6896](https://github.com/HKUDS/nanobot/pull/6896) | CLOSED | 窗口缩小时重新居中新建会话输入框（WebKit 下输入框停留在低位的问题）。 |
| [#6975](https://github.com/HKUDS/nanobot/pull/6975) | CLOSED | 托管桌面窗口内隐藏“Sign out”，因原生 App 自行提供登录凭据。 |
| [#6991](https://github.com/HKUDS/nanobot/pull/6991) | CLOSED | WebUI Chats 面板悬停展开并缩短标签。 |
| [#7000](https://github.com/HKUDS/nanobot/pull/7000) | CLOSED | 文档更新：README 最新版本链接与可读性改进。 |
| [#7348](https://github.com/HKUDS/nanobot/pull/7348) | CLOSED | 刷新 12 月 15 日微信群 2 邀请二维码（旧码 12 月 13 日过期，新码有效至 2026-12-22）。 |

**同时关闭的 Issues 对应的修复**：上下文窗口超限时从泛化“internal error”改为有意义的提示（[#7325](https://github.com/HKUDS/nanobot/issues/7325)）；MCP 仅返回 `structuredContent` 时不再输出 `(no output)`（[#7314](https://github.com/HKUDS/nanobot/issues/7314)）；`fallbackModels` 静默截断有效上下文窗口导致大会话无法压缩（[#7313](https://github.com/HKUDS/nanobot/issues/7313)）；CLI 因推理/工具提示含 `[/` 触发 `rich.errors.MarkupError`（[#7316](https://github.com/HKUDS/nanobot/issues/7316)）；代理配置与 `NO_PROXY` 相关缺陷（[#7296](https://github.com/HKUDS/nanobot/issues/7296)、[#7295](https://github.com/HKUDS/nanobot/issues/7295)）；Telegram 引用/回复上下文丢失（[#7294](https://github.com/HKUDS/nanobot/issues/7294)）。

**推进幅度评估**：基础设施与 UI 侧推进明显，但今日进展以“补救近期重构引入的问题”为主，而非新能力扩张。可明确归功的新增用户可见能力是 Telegram 通知降噪与话题自动命名。

## 4. 社区热点

按评论数与 👍 排序：

| 条目 | 互动 | 诉求分析 |
|---|---|---|
| [#4010](https://github.com/HKUDS/nanobot/issues/4010) `Feature proposal: text-to-speech / voice output support`（OPEN，创建 2026-05-26） | 4 评论，4 👍 | **社区热度最高的功能请求**。nanobot 已理解语音输入但回复恒为文本；在原生支持语音消息的通道上无法闭环。用户强调“以最小改动闭合对话回路”，语气务实而非激进。4 个 👍 表明这是跨用户共识。 |
| [#4231](https://github.com/HKUDS/nanobot/issues/4231) `feat: Add model parameter to spawn tool for subagent model override`（OPEN，创建 2026-06-07） | 4 评论，0 👍 | 子智能体的 `spawn` 工具仅接受 `task`、`label`、`temperature`，无法指定模型，只能继承主智能体。指向成本与能力分层诉求：便宜模型跑子任务、强模型跑主推理。 |
| [#7339](https://github.com/HKUDS/nanobot/issues/7339) `Add "Let nanobot use a browser"`（CLOSED，12-15） | 2 评论 | 用户以 HermesAgent 的 Chromium 能力为参照，提出 `nanobot + lightpanda` 组合，希望扩展网页读取能力。当日即关闭，说明现有扩展路径（MCP preset）或文档已能覆盖。 |
| [#7344](https://github.com/HKUDS/nanobot/issues/7344) `Add Spicrawl MCP preset`（OPEN，12-15） | 1 评论 | 需要整站爬取、仅浏览器渲染页、人工完成登录等场景；当前须自行组合多个服务与 preset。 |
| [#7311](https://github.com/HKUDS/nanobot/issues/7311) `bot.sessions.clear() 遗留 idle summary`（OPEN，12-14） | 1 评论 | 会话清空后系统提示仍带上一段对话的空闲压缩摘要，导致上下文污染。 |

**背后诉求归因**：热点集中在两类——**多模态回路闭合**（语音输出）与**成本/能力可控的智能体编排**（子智能体模型覆盖、浏览器/爬取能力按需挂载）。后者与今日多个 MCP preset 类 Issue 同源：用户希望以配置而非代码方式接入外部能力。

## 5. Bug 与稳定性

按严重程度排列：

**高（p1 级别，影响回复交付）**
- [#7278](https://github.com/HKUDS/nanobot/issues/7278) `Same-chat message 工具发送会抑制后续最终回复`（CLOSED，12-15）：用 `message` 工具发进度更新后，该次发送被当作本轮答案，完整最终回复虽生成保存但用户收不到。**已有 fix**：[#7328](https://github.com/HKUDS/nanobot/pull/7328)（p1）。
- [#7315](https://github.com/HKUDS/nanobot/issues/7315) `流式通道重复文本并触发额外 LLM 调用`（CLOSED，12-15，Telegram 开 streaming）：`message(content=..., media=[...])` 投递媒体后文本重复。**已有 fix**：[#7328](https://github.com/HKUDS/nanobot/pull/7328)。
- [#7349](https://github.com/HKUDS/nanobot/pull/7349) 为上述修复引入的**回归**：Windows 生成图片在最终回复中不显示（CommonMark 转义路径）。**已修复并关闭**。

**中（功能失效但可绕行）**
- [#7313](https://github.com/HKUDS/nanobot/issues/7313) `fallbackModels 静默钳制有效上下文窗口`（CLOSED）：无启动警告、`status`/`/model` 无提示，导致大会话无法压缩。**已关闭**。
- [#7314](https://github.com/HKUDS/nanobot/issues/7314) `MCP 仅返回 structuredContent 时数据被丢弃`（CLOSED）：模型收到 `(no output)`。**已关闭**。
- [#7325](https://github.com/HKUDS/nanobot/issues/7325) 上下文超限仅显示泛化 “internal error”（CLOSED，p2）。**已关闭**。
- [#7316](https://github.com/HKUDS/nanobot/issues/7316) `CLI 崩溃：rich.errors.MarkupError`（CLOSED，影响 0.5.0）：推理或工具提示含 `[/` 时，`nanobot/cli/terminal.py` 四处 print 处把原始文本直接插入 Rich 标记。**已关闭**。
- [#7296](https://github.com/HKUDS/nanobot/issues/7296) 代理环境变量未同步到 `network.proxy`（CLOSED，`useProxy: false` 部署下共享代理失效）。**已关闭**。
- [#7295](https://github.com/HKUDS/nanobot/issues/7295) `network.proxy` 配置后 `NO_PROXY` 被忽略（CLOSED）。**已关闭**。
- [#7294](https://github.com/HKUDS/nanobot/issues/7294) Telegram 引用/`external_reply` 上下文丢失（CLOSED，仅看 `reply_to_message`）。**已关闭**。
- [#7343](https://github.com/HKUDS/nanobot/pull/7343)、[#7347](https://github.com/HKUDS/nanobot/pull/7347)、[#7341](https://github.com/HKUDS/nanobot/pull/7341)：WebUI 跨网关历史串扰、重连乱序、待处理工作重复回放。**均已关闭**。

**仍开放（需关注）**
- [#7311](https://github.com/HKUDS/nanobot/issues/7311)（OPEN，12-14）：`bot.sessions.clear()` 后系统提示仍残留空闲压缩摘要。**未见对应 fix PR**，属上下文正确性问题，建议优先排期。
- [#7350](https://github.com/HKUDS/nanobot/pull/7350)（OPEN，p2）：客户端核心共享实时回复与历史回放，处理断线后累计前缀与历史页并发导致重复文本/工具事件丢失。**这是今日 WebUI 系列问题的收尾 PR**，尚未合并。

**稳定性判断**：今日关闭 13 条 Issue 中约 8 条为缺陷类，且其中 2 条属 p1 回复交付失败、1 条为前序修复引发的平台回归。项目当日净效果是“清空技术债”，但修复密度高说明近期 WebUI/通道层重构的测试覆盖需要加强。值得一提的是多项修复一并解决了长期存在的代理环境变量处理缺陷，对自托管用户是实质改善。

## 6. 功能请求与路线图信号

| 需求 | Issue | 状态 | 纳入下一版本的判断依据 |
|---|---|---|---|
| 语音输出 / TTS | [#4010](https://github.com/HKUDS/nanobot/issues/4010) | OPEN，4 👍、4 评论，跨 7 个月持续活跃 | 需求明确、已有语音输入基础、通道原生支持语音消息。材料中**未见对应 PR**，短期内概率偏低；但社区共识最高，适合作为下一版本的标志性能力。 |
| 子智能体模型覆盖（`spawn` 增加 `model`） | [#4231](https://github.com/HKUDS/nanobot/issues/4231) | OPEN，跨 6 个月 | 改动面小、纯参数扩展，与今日 `fallbackModels` 相关修复同属模型配置域，**较易落地**。 |
| 浏览器能力 / lightpanda 组合 | [#7339](https://github.com/HKUDS/nanobot/issues/7339) | CLOSED 当日 | 已被关闭，暗示维护者倾向通过既有“add one capability”扩展路径（MCP）解决。 |
| Spicrawl MCP preset（爬取/云浏览器/职位搜索） | [#7344](https://github.com/HKUDS/nanobot/issues/7344) | OPEN，当日新开 | 与 #7339 同源。若维护者接受 preset 化路线，此类请求可能以**预设目录**而非核心代码形式进入版本。 |
| Treg MCP preset（对比工具输入与价格） | [#7352](https://github.com/HKUDS/nanobot/issues/7352) | OPEN，当日新开 | 反映用户希望在授权付费调用前先比较输入要求与计费单位。与上月 MCP `structuredContent` 修复（#7314）同属“让 MCP 结果真正可用”的方向。 |
| OpenSERP 搜索后端 | [#7338](https://github.com/HKUDS/nanobot/issues/7338) | OPEN，当日新开 | 理由是 OpenSERP 用 Chromium 渲染搜索页、提取成功率更高。属于 web search 后端可插拔化的信号。 |

**综合信号**：今日 6 条新开/活跃 Issue 中有 3 条是 MCP preset / 搜索后端类可插拔能力请求（#7344、#7352、#7338），说明社区正把 MCP 当作 nanobot 的主要扩展面。结合当日 MCP 结果解析缺陷修复与 Telegram 通道增强，**下一版本的主线更可能是通道细节完善 + MCP 生态可发现性**，而不是语音这类需要新增架构的能力。

## 7. 用户反馈摘要

**场景侧**
- 社区中心用户用 nanobot 起草工作坊招募文案（[#7311](https://github.com/HKUDS/nanobot/issues/7311)）——反映长会话+压缩摘要在真实多轮任务中会造成串场，沙盒式“清空并重开”并不可靠。
- Telegram 论坛话题使用者在移动端难以找到默认命名的会话（[#7342](https://github.com/HKUDS/nanobot/pull/7342) 背景）——移动端可发现性是真实痛点。
- 需要整站抓取、仅浏览器渲染页、以及必须人工完成登录的场景（[#7344](https://github.com/HKUDS/nanobot/issues/7344)）——已有能力够用但配置成本高。

**不满意处**
- **静默失效**是反复出现的不满模式：`fallbackModels` 截断上下文窗口无任何警告与状态显示（[#7313](https://github.com/HKUDS/nanobot/issues/7313)）；上下文超限只给 “internal error” 而非可操作提示（[#7325](https://github.com/HKUDS/nanobot/issues/7325)）；`structuredContent` 被静默丢弃为 `(no output)`（[#7314](https://github.com/HKUDS/nanobot/issues/7314)）。用户要求的是**可诊断性**，而不仅是修复本身。
- **通知骚扰**：单轮多次工具调用会连发多条 Telegram 消息并逐条触发提醒（[#7292](https://github.com/HKUDS/nanobot/issues/7292)、[#7289](https://github.com/HKUDS/nanobot/issues/7289)），用户明确以 Discord 的同类 PR #6493 作为先例对照。
- **消息丢失与重复**：进度更新吞掉最终回复（[#7278](https://github.com/HKUDS/nanobot/issues/7278)）、流式重复文本（[#7315](https://github.com/HKUDS/nanobot/issues/7315)）——对“助手是否已回答”这一基本信任有直接影响。
- **上下文完整性**：Telegram 引用回复文本智能体看不到（[#7294](https://github.com/HKUDS/nanobot/issues/7294)），影响多轮指代消解。

**满意/肯定侧**
- 社区愿意主动为 nanobot 补能力，并引用上游文档路径（`docs/README.md#add-one-capability`）说明扩展方式（[#7339](https://github.com/HKUDS/nanobot/issues/7339)），说明扩展文档具备可发现性。
- 今日大量 Issue 在 24–48 小时内关闭，响应速度本身是正向反馈。

**维护者视角的启示**：用户反复提的两个元需求是(i) 配置类失效必须可见（警告 + `status` 呈现），(ii) 通知与消息投递语义需要明确区分“进度”与“答案”。这两项在今日 PR 中已被部分处理。

## 8. 待处理积压

**长期未响应的功能请求（建议维护者表态）**
- [#4010](https://github.com/HKUDS/nanobot/issues/4010) 语音输出：创建 2026-05-26，已近 7 个月，4 👍、4 评论。当日（12-15）仍有更新，说明讨论未死。建议给出“接受/延期/由社区 PR 实现”的明确结论，避免热度流失。
- [#4231](https://github.com/HKUDS/nanobot/issues/4231) `spawn` 模型参数：创建 2026-06-07，同样近半年，实现成本低，适合作为 good-first-issue 指派。

**开放中的正确性问题（优先级建议）**
- [#7311](https://github.com/HKUDS/nanobot/issues/7311) `sessions.clear` 遗留 idle summary：跨会话上下文污染，材料中无对应 fix PR，建议尽快排期。

**仍开放的 PR**
- [#7350](https://github.com/HKUDS/nanobot/pull/7350)（p2，OPEN）：WebUI 实时回复与历史回放共享。它是今日 #7341/#7343/#7347 系列重构的收尾，若不合并，断线重连的去重逻辑仍不完整。
- [#7351](https://github.com/HKUDS/nanobot/pull/7351)（OPEN）：将仓库根目录 tracked 条目从 31 降至 28（`ICONS.md` → `webui/src/icons/README.md` 等）。仓库卫生类改动，风险低。
- [#7346](https://github.com/HKUDS/nanobot/pull/7346)（OPEN）：WebUI 整条工具栏移到原生窗口控件之下，修复 Windows 上最小化/最大化/关闭按钮遮挡工具栏。属平台兼容类未完事项。

**数据缺口提示**：PR 列表中的评论数字段返回 `undefined`，无法按评论数对 PR 做真实排序；上文 PR 排序依据为状态与优先级标签。此外 v0.5.1 的 release 说明在 `cl100k_base` 处被截断，迁移注意事项需以完整 release 页面为准。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目日报 — 2026-12-15

## 1. 今日速览

项目今日维持高活跃度：过去 24 小时内有 50 条 Issue 更新（48 条新开或活跃、2 条关闭）和 50 条 PR 更新（47 条待合并、3 条已合并或关闭），另有 3 个新版本发布（v1.0.4 稳定版及两个 canary 构建）。工作重心明显集中在 **Desktop 重设计后的回归修复** 上：#163051 追踪器（14 条评论）持续吸收反馈，多条 P2 缺陷（#148846 排队提示失去编辑和导引能力、#152701 首条消息丢失、#168349 会话落到错误 profile）当日仍在更新。当日新提交的 PR 以 `teknium1` 的 Desktop 体验与计费可见性改进为主（上下文额度弹窗、routine 成本展示、浏览器下载审查），其中不少标注了“估算非真实扣费”或“尚未在真实 HTTP 网关验证”的前提。整体看，**功能面上稳步前进，但 Desktop 稳定性债与长期未修 P2 缺陷在累积**，建议关注 #163051 的收敛节奏。

---

## 2. 版本发布

### v1.0.4（稳定版，2026-12-13）
- 内容：补丁版本，将自 v1.0.3 以来合并的 **约 146 个 PR** 汇总为各发布渠道的稳定版本——包括桌面应用（macOS .dmg/.zip、Windows 安装包、Linux AppImage）、Microsoft Store 应用、CLI、Docker 及 Hermes Cloud。
- 摘要未列出具体的破坏性变更或迁移步骤。结合桌面重设计 Issue #163051 的持续活跃，建议从旧版升级的用户重点关注 Desktop 侧的回归问题。

### canary.20261214T150348Z-v1.0.4（2026-12-14）
- Hermes Desktop 的 canary 下载构建（macOS Apple Silicon DMG 等），基于 v1.0.4。

### canary.20261215T065603Z-v1.0.4（2026-12-15）
- 最新 canary 构建，同样提供 Hermes Desktop 下载，属于 **同一 v1.0.4 线上的持续构建**，并非新功能。

> 注：三个版本均为 v1.0.4 线内的稳定版和构建版本，未见新增破坏性变更说明。

---

## 3. 项目进展

今日合并或关闭的条目数量较少：PR 侧 3 条已合并或关闭，Issue 侧有 2 条已关闭。

- **PR 列表**：今日已合并或关闭的 3 条 PR 未在评论较多的 PR 展示样本中出现，无法确认其具体内容。
- **Issue 关闭**：**#164106 [CLOSED]** 是唯一可见的已关闭重要 Issue“Tracking: storage-area PR reviews and bug triage (Dec 2026)”（3 条评论，1 个赞）。该追踪器的范围已明确固定为 **存储栈重构 (#149567 / #149565) 引起的回归**，避免维护者在同一问题上重复工作。关闭它意味着本轮存储栈回归已处理完毕，可以视为一次阶段性收敛。

### 主要推进方向（待合并 PR，均为当日更新）
- **Desktop 计费与额度可见性**：#169701 在上下文弹窗中新增“计划额度”信息（工具上下文接近满与套餐接近耗尽不再混淆）；#170326 为 routine 展示检查预测、单次运行花费与 Usage 排行（**PR 自附警告：估算使用种子数据，不应用于消费限额**）。
- **Desktop 交互稳定性优化**：#170394 修复流式回复时阅读位置被顶走以及输入框展开会推动对话内容的问题；#169589 为侧边栏搜索增加逐消息命中并跳转到匹配处。
- **TUI / 会话正确的 profile 归属**：#170384 修正 `show_reasoning` 从会话自身 profile 的配置读取。
- **新能力**：#170361 允许将生成页面保存为“应用”并在 Library → Apps 重开（**PR 明确警告不适用于不可信 HTML 或重要数据**）；#170330 支持在 Desktop 浏览器中保存前审查下载的文件与来源；#170296 展示分支的 PR 堆栈；#170254 支持 `.worktreeinclude` 和按密钥文件逐一询问（**PR 自述 Windows 路径与硬链接未验证**）。
- **遥测与可选指标**：#170395 区分 Welcome 路由并归属重试；#170397 新增“首次得到回复”的设置里程碑（均为可选共享指标）。
- **文档与技术质量**：#170398 修正英文与简体中文指南中可复制命令与默认值描述；#170396 向 Keenable 发送 `objective` / session id / model；#170393 为自动格式化机器人 PR。

**净进展评估**：当日实际合并数量偏低（47 条待合并对 3 条合并），说明 PR 队列处于高堆积、低合入节奏；关键进展体现在 Desktop 稳定性修复与计费透明度准备上，但多项 PR 自附未验证或估算免责声明，交付信心仍需观察。

---

## 4. 社区热点

| 条目 | 评论/点赞 | 链接 |
|---|---|---|
| #163051 Tracker: Desktop redesign — bugs, UX problems and regressions since #152168 | 14 评论 / 👍4 | [Issue #163051](https://github.com/NousResearch/hermes-agent/issues/163051) |
| #140222 cron: agent jobs with a monitor create an empty session on every unchanged tick | 14 评论 | [Issue #140222](https://github.com/NousResearch/hermes-agent/issues/140222) |
| #141919 ACP re-emits the full transformed final response under the streamed message id | 11 评论 | [Issue #141919](https://github.com/NousResearch/hermes-agent/issues/141919) |
| #87473 功能请求：Desktop 通知音音量控制 | 10 评论 / 👍11（今日最高赞） | [Issue #87473](https://github.com/NousResearch/hermes-agent/issues/87473) |
| #148846 Desktop 排队提示失去 Edit / Steer | 9 评论 / 👍1 | [Issue #148846](https://github.com/NousResearch/hermes-agent/issues/148846) |
| #126305 压缩摘要被截断（DeepSeek） | 8 评论 | [Issue #126305](https://github.com/NousResearch/hermes-agent/issues/126305) |

**诉求分析**：
- **Desktop 重设计影响最大**：#163051 作为追踪器承载了最多的讨论，且触发的回归分散在 #148318、#166424、#152701、#168349 等多条独立 Issue。这说明用户在界面变化后仍在适应和确认旧行为，维护方已开始对每条逐项对照 `main` 核实。
- **通知音量无法独立调节**（#87473）获全场最高赞（11），是用户长期反复提出的体验空白：目前音量固定，无法与系统音量分离。
- **后台自动化任务的隐性副作用**：#140222 揭示带 `monitor` 的 cron 任务在输出未变化时仍每次写入空会话行；#107516 揭示压缩时对慢辅助模型无退避与放弃上限。两个问题都属于“看不见但会持续消耗资源”的后台行为，维护者长期的沉默可能加重用户对资源占用的担忧。

---

## 5. Bug 与稳定性

### P2（需优先处理）

| Issue | 问题 | Fix PR 状态 | 链接 |
|---|---|---|---|
| #163051 | Desktop 重设计回归追踪器（持续 14 评论） | 否（追踪器） | [链接](https://github.com/NousResearch/hermes-agent/issues/163051) |
| #140222 | cron 的 monitor 任务每次 tick 产生空会话（2026-10-17 报告，已近 2 个月） | 否 | [链接](https://github.com/NousResearch/hermes-agent/issues/140222) |
| #141919 | ACP 在 `transform_llm_output` 插件钩子下把回复渲染两次（2026-10-20） | 否 | [链接](https://github.com/NousResearch/hermes-agent/issues/141919) |
| #148846 | Desktop 排队提示缺少 Edit/Steer 控件，只能删除或等待 | 否 | [链接](https://github.com/NousResearch/hermes-agent/issues/148846) |
| #152701 | Desktop 切换会话时丢失新聊天的第一条消息，且无报错 | 否 | [链接](https://github.com/NousResearch/hermes-agent/issues/152701) |
| #168349 | 从具名 profile 侧栏 `+` 新建的会话落到默认 profile（state.db 写入 default） | 否 | [链接](https://github.com/NousResearch/hermes-agent/issues/168349) |
| #166424 | Desktop v1.0.0 高级模式下 “New chat” 替换主标签页，而非叠加新标签页（在 #165157 后仍复现） | 否 | [链接](https://github.com/NousResearch/hermes-agent/issues/166424) |
| #148318 | 单击会话替换 main 标签页，而非在当前聚焦标签页打开 | 否 | [链接](https://github.com/NousResearch/hermes-agent/issues/148318) |
| #161007 | Linux 上 Desktop Read Aloud 在流式 TTS 期间间歇出现嗡嗡声 | 否 | [链接](https://github.com/NousResearch/hermes-agent/issues/161007) |
| #122010 | 兜底切换 provider 时保留 Anthropic fast-mode 的 `speed` 参数，导致 OpenAI 兼容 provider 抛出 `TypeError` | 否 | [链接](https://github.com/NousResearch/hermes-agent/issues/122010) |
| #126305 | DeepSeek 上压缩摘要因输出预算低于目标被截断（Issue 内已撤回“8,192 默认值”说法，标注 `needs-repro`） | 否 | [链接](https://github.com/NousResearch/hermes-agent/issues/126305) |
| #107516 | 压缩对慢/繁忙辅助模型可无限重试，无退避与放弃上限（默认 300s 超时后反复重试） | 否 | [链接](https://github.com/NousResearch/hermes-agent/issues/107516) |
| #72210 | macOS LaunchAgent 未设置 `ProcessType=Interactive`，空闲时网关心跳可能被降优先级（`needs-repro`） | 否 | [链接](https://github.com/NousResearch/hermes-agent/issues/72210) |

**当日新开或在更新的修复类 PR 可用于部分问题的修复**：
- **#170394（P2，area/streaming）** [链接](https://github.com/NousResearch/hermes-agent/pulls) — 本次样例中与流式阅读位置相关，可直接缓解 Desktop 重设计下的对话滚动体验问题，是 #163051 族问题的实质修复。
- **#170384（P2）** [链接](https://github.com/NousResearch/hermes-agent/pull/170384) — 修复 `show_reasoning` 跨 profile 读取配置，与 #168349 的“profile 归属错误”同类根因，值得交叉验证。
- **#170395（P2）** [链接](https://github.com/NousResearch/hermes-agent/pull/170395) — 遥测路由与重试归属修复；#169589（P2）作为侧边栏搜索的改进。

### P3
- **#147781** `pm repair` 补救提示丢失异常上下文（无文件名、无 traceback），导致 worker 启动失败无法诊断 — [链接](https://github.com/NousResearch/hermes-agent/issues/147781)
- **#136392** Desktop 重命名本地 profile 时被错误提示 “is being deleted” — [链接](https://github.com/NousResearch/hermes-agent/issues/136392)
- **#131658** 大 `config.yaml` 下 Dashboard REST 连续 30s 超时（`/api/messaging/platforms` 在 `_SKILLS_PROFILE_LOCK` 下对每个平台重复加载配置）— [链接](https://github.com/NousResearch/hermes-agent/issues/131658)

**风险提示**：多数 P2 缺陷都没有关联的 fix PR，其中 #140222、#141919 已报告接近两个月；#131658 的性能问题可能在大配置用户群体中被低估，因为表现为“整体超时”而非单点错误。

---

## 6. 功能请求与路线图信号

| 需求 | 支持度依据 | 下一版本可能性 | 链接 |
|---|---|---|---|
| Desktop 通知音量独立控制 | 👍11、10 评论，当日最高赞 | 中。纯设置项，实现成本低 | [Issue #87473](https://github.com/NousResearch/hermes-agent/issues/87473) |
| 将生成页面保存为应用，并从 Library 重开 | 已有 PR #170361 待合并 | 高（但带“不可用于不可信 HTML”警告，可能先以受限期形式提供） | [PR #170361](https://github.com/NousResearch/hermes-agent/pull/170361) |
| 浏览器下载保存前审查 | 已有 PR #170330 | 高 | [PR #170330](https://github.com/NousResearch/hermes-agent/pull/170330) |
| 上下文弹窗显示计划额度 | 已有 PR #169701 | 高（区域：billing、i18n） | [PR #169701](https://github.com/NousResearch/hermes-agent/pull/169701) |
| routine 成本预测与 Usage 排行 | 已有 PR #170326（自述基于种子数据估算） | 中高，可能以带免责声明形式先行 | [PR #170326](https://github.com/NousResearch/hermes-agent/pull/170326) |
| `web_search` 可选 `objective` 参数 | Issue #168679 与 PR #170396 呼应（Keenable 接收 objective、session id、model；依赖 #167980 的 `resolve_search_options` 钩子） | 高，生态已具备 | [Issue #168679](https://github.com/NousResearch/hermes-agent/issues/168679) · [PR #170396](https://github.com/NousResearch/hermes-agent/pull/170396) |
| 会话间主动感知与协调（发现同用户/同 profile/同 fleet 的其他活跃会话） | 仅需求，4 评论，2026-05 提出 | 低至中；架构性需求，无对应 PR | [Issue #28690](https://github.com/NousResearch/hermes-agent/issues/28690) |
| 从隐私或权威性较强的仓库迁移策略；PR 堆栈可视化 | 已有 PR #170296 | 高 | [PR #170296](https://github.com/NousResearch/hermes-agent/pull/170296) |
| 设置里程碑遥测（首次得到回复） | PR #170397，命名于重设计的同意弹窗中 | 中（取决于用户对可选共享指标的接受度） | [PR #170397](https://github.com/NousResearch/hermes-agent/pull/170397) |

**判断**：下个补丁版本最可能落地的有 **Desktop 计费和用量可见性**、**浏览器下载审查**、**web_search objective 传递** 这三项——它们都有已就位的 PR，而且改动范围可控或可由文档支持。会话间协调与通知音量控制则缺少实现，短期内不太可能进入版本。

---

## 7. 用户反馈摘要

**真实痛点**
1. **桌面交互的可预期性下降**：用户密集报告“标签页行为与预期不符”（#148318、#166424）、排队提示只能删除不能改（#148846）、新聊天首条消息会静默丢失且没有报错（#152701）、新建会话被错误挂到 default profile（#168349）。核心不满是 **操作没有错误提示、状态也不会回滚**——失败看起来很安静。
2. **多 profile / 多连接场景出错**：在连接范围内重命名 profile 时会被误判为 “being deleted”（#136392），这暴露了 profile 状态机的边界条件问题。
3. **后台任务的隐蔽开销**：带 monitor 的 cron 任务会产生空会话（#140222）；压缩对慢速辅助模型无限重试（#107516）。用户关心的是“我没有操作，但系统在持续写入数据库或发起重试”。
4. **音频体验**：通知音量无法独立设置（#87473，11 赞）；Linux 流式 TTS 有杂音（#161007）。
5. **可诊断性不足**：worker 启动失败时，`pm repair` 提示不带文件名和 traceback（#147781），用户无法自行定位问题。

**满意/正在改善的方面**
- 计费与额度透明度明显改善：#169701 把“上下文快满”和“套餐将耗尽”区分开，直接回应了用户对两者难以分辨的困扰。
- 文档中可复制的示例失效、默认值未被正确解释（#170398），这类问题正被系统性地修正。
- 搜索体验从“跳到会话”升级为“跳到匹配处”（#169589），直接对应 #166424 等 Desktop 混乱状态的搜索补偿需要。

**使用场景线索**：用户配置规模差异大——#131658 提到“大 `config.yaml` 导致所有 REST 一起超时”；多 profile 和团队 fleet 共存（#28690、#168349）；本地或自托管共享辅助模型在负载下会超时（#107516）。这些场景共同指向：**需要更强的多租户和多 profile 隔离，以及明确的失败位置提示**。

---

## 8. 待处理积压

建议维护者优先关注以下问题，它们都是长期存在于队列、且影响面较大的问题：

1. **#140222**（2026-10-17 创建，14 评论，无 fix PR）— cron 空会话持续写入状态数据库，已近两个月未解决。属于后台资源泄漏型问题，优先级应高于当前的 P2 等级信号。[链接](https://github.com/NousResearch/hermes-agent/issues/140222)
2. **#141919**（2026-10-20，11 评论，无 fix PR）— ACP 在由插件触发时会重复全文输出，直接影响流式集成的正确性。[链接](https://github.com/NousResearch/hermes-agent/issues/141919)
3. **#107516**（2026-09-10，5 评论）— 压缩重试没有退避和上限，可能引发长时间自循环。[链接](https://github.com/NousResearch/hermes-agent/issues/107516)
4. **#122010**（2026-09-24，3 评论）— provider 兜底切换携带无效 `speed` 参数会直接抛出异常，跨 provider 组合时会触发崩溃。[链接](https://github.com/NousResearch/hermes-agent/issues/122010)
5. **#72210**（2026-07-26，`needs-repro`）— macOS LaunchAgent 没有交互式进程分类，可能被系统降低优先级，已近 5 个月。[链接](https://github.com/NousResearch/hermes-agent/issues/72210)
6. **#28690**（2026-05-19，4 评论）— 跨会话感知与协调，是创建时间最久的架构性需求之一，可考虑给出明确路线图结论（采纳或不做）。[链接](https://github.com/NousResearch/hermes-agent/issues/28690)
7. **#131658**（2026-10-02，3 评论）— Dashboard 锁竞争导致整体 30 秒超时；性能类问题容易使用户感到不满，但当用户配置较大时，反馈会被归为“整体不可用”。[链接](https://github.com/NousResearch/hermes-agent/issues/131658)

**队列健康度提醒**：今日有 **47 条 PR 待合并、3 条合并**，积压比例明显偏高；且多条 `ci-reviewed` PR 分别自述“依赖种子数据估算”“未走真实 HTTP 网关”“Windows 路径未验证”。这表示合入阶段存在**验证不足与合入量不足的双重瓶颈**，建议明确合入准入门槛与 reviewer 排期，避免高价值修复因等待合入而继续积压在队列中。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报 · 2026-12-15

**数据窗口**：过去 24 小时 | **Issues 更新**：5（新开/活跃 4，已关闭 1）| **PR 更新**：7（待合并 1，已合并/关闭 6）| **新版本**：0

---

## 1. 今日速览

- 今日无版本发布，但 Issue/PR 流转密度较高：单日 12 条记录更新，其中 4 条为 12-14 新提交的 Bug Issue，全部集中在 `channels/manager` 与 `gateway` 两个并发/生命周期模块。
- 唯一待合并 PR #3500 指向安全修复（CVE-2026-36045），是当前最高优先级项；其余 6 条关闭 PR 多为积压清理（3 月至 5 月创建的旧 PR、stale 标记项），说明维护者本周在进行仓库疏通而非功能推进。
- 活跃度评估：**中高**。代码变更产出偏低（无合并新功能），Issue 检出能力强但修复闭环滞后——4 个新 Bug 中仅 1 个当日关闭、3 个仍为 OPEN 且无 fix PR。
- 项目健康度提示：Issue #3417（长期维护声明 + 社区自建 fork）仍是最大结构性风险信号，已持续 10 周未获官方回应，今日仍有更新。
- 维护者模式观察：今日关闭 6 条 PR 全部为历史积压项，无一条为近期功能提交合并，表明当前 main 分支的前进主要依赖安全修复而非用户可见改进。

---

## 2. 版本发布

无新版本发布。

---

## 3. 项目进展

今日无功能性 PR 被合并入主线。7 条 PR 中 6 条已关闭，构成如下：

| PR | 作者 | 类型 | 说明 |
|---|---|---|---|
| [#3501](https://github.com/sipeed/picoclaw/pull/3501) | chinshr | 已关闭 | "Passive notice ingest"，描述栏基本为空白，创建与关闭同日（12-15），未见实质讨论 |
| [#3478](https://github.com/sipeed/picoclaw/pull/3478) | jepharaujo | 已关闭（stale） | 巴西葡萄牙语 Web UI 设备码文案本地化，修正 4 处英文残留 |
| [#2516](https://github.com/sipeed/picoclaw/pull/2516) | sushi30 | 已关闭 | CI：移除 sync-rebase 工作流的每日 `0 0 * * *` 定时触发，保留 `workflow_dispatch` 手动入口 |
| [#1555](https://github.com/sipeed/picoclaw/pull/1555) | xuwei-xy | 已关闭 | 聚合合并 PR #1390 #1389 #1383 #1381 |
| [#1551](https://github.com/sipeed/picoclaw/pull/1551) | xuwei-xy | 已关闭 | 聚合合并 PR #1428 #1422 #1417 |
| [#2810](https://github.com/sipeed/picoclaw/pull/2810) | nuestraai | 已关闭 | 同步 upstream/main 约 1095 commits + 迁移 6 条 magicform 定制提交到重构后目录结构（`agent_*.go`、工具重组） |

**解读**：
- #2810 是最有信息量的一条：曾包含 ~1095 个上游提交的同步，并记录了上游将 agent loop 拆分为 `agent_*.go`、工具层重构的现实，说明下游 fork 生态已深度依赖上游结构变更。该 PR 关闭需确认是合并还是放弃，否则下游同步成本会继续累积。
- #1555 / #1551 显示历史上存在多个并行修复 PR 长期未被逐条处理，最终以"聚合 PR"方式收口——这是积压的直接后果，也说明维护者今日在补课。
- 今日**项目整体向前迈进幅度有限**：无新功能、无 release、无主线修复落地；净收益主要是仓库表面清洁度（CI 噪音降低、旧 PR 清空）。

---

## 4. 社区热点

**#1 [OPEN] [Notice] Active Fork & Continued Maintenance: afjcjsbx/picoclaw**
- 作者 afjcjsbx | 创建 2026-10-06 | 更新 2026-12-14 | 评论 **8** | 👍 0
- 链接：https://github.com/sipeed/picoclaw/issues/3417
- 今日唯一有实质讨论的 Issue。发起人明确表述"该仓库当前看起来已无人维护，社区仍有显著兴趣与需求"，因此自建并积极维护 fork。

**背后的诉求**：8 条评论是其创建至今累计的讨论量，持续两个多月的更新说明社区在反复追问维护状况。核心诉求是**明确的所有权/维护承诺（a clear maintenance commitment）**——用户需要知道该向哪个仓库提 Bug、哪个仓库会接收修复、哪一个能进发行版。这是治理问题而非技术问题，且它是今日唯一有社区互动的线程。

**#2 PR #3500 [OPEN] fix(tools): block inline-code execution in exec guard (CVE-2026-36045)**
- 作者 vinq1911 | 创建/更新 2026-12-14
- 链接：https://github.com/sipeed/picoclaw/pull/3500
- 报告 exec 工具 denylist 未覆盖通过 shell/脚本解释器执行代码的路径，在当前 `main` 上 `bash -c 'id'`、`sh -c 'id'`、`echo id | /bin/sh`、`curl … | /bin/sh`、`python…` 均可绕过 `guardCommand`。这是今日关注度应最高的条目：它既是安全披露，也暴露了"命令黑名单"这一守卫模型的根本弱点。

> 其余条目今日无评论、无点赞（多条第 3 节 PR 评论数为 undefined，无法据实引用）。

---

## 5. Bug 与稳定性

今日新报 4 条 Bug，全部来自同一作者 LeonardoDiasRR，创建日期均为 2026-12-14，且**全部无 fix PR**。按严重程度排序：

### 🔴 高 · send-on-closed-channel 恐慌（稳定性/崩溃）
**#3497 [OPEN] channels/manager: enqueue races worker-queue closure**
- 链接：https://github.com/sipeed/picoclaw/issues/3497
- 向 channel worker 的入队不考虑退役状态，队列可能在被发送方即将写入时被关闭。队列在 `UnregisterChannel`（`manager.go:2028`）与 `StopAll` 路径（`:1393`）中被关闭。
- 影响：**send-on-closed-channel panic + 消息丢失**。属于可导致进程崩溃的并发缺陷，且丢失的是用户出站消息。**无 fix PR。**

### 🔴 高 · 安全绕过（相邻风险，见 PR #3500）
**CVE-2026-36045**：exec 工具命令守卫可通过 shell/解释器内联执行绕过（`bash -c`、管道到 `/bin/sh`、`python…`）。影响取决于 exec 工具的暴露范围，理论上触及 agent 执行任意指令的边界。**已有 fix PR #3500，待合并** —— 这是今日唯一"Bug 已确认 + 修复已就绪"的项，建议优先处理。
- 链接：https://github.com/sipeed/picoclaw/pull/3500

### 🟠 中 · 全局锁下的无界排空导致全通道卡死（性能/可用性）
**#3496 [OPEN] channels/manager: unbounded outbound drain under the manager lock stalls all channels**
- 链接：https://github.com/sipeed/picoclaw/issues/3496
- 出站 worker 排空无长度限制，且在持有全局 manager 锁时执行：`UnregisterChannel`（及 `StopAll`）关闭队列后阻塞等待 `<-w.done` / `<-w.mediaDone`，此期间锁不释放。
- 影响：**单个通道的关闭/停止会阻塞所有通道**。与 #3498 同源，属于把局部操作放大为全局故障的放大器。**无 fix PR。**

### 🟠 中 · 慢目的地阻塞无关通道（调度器串行化）
**#3498 [CLOSED] channels/manager: single dispatcher blocks inline on a slow destination**
- 链接：https://github.com/sipeed/picoclaw/issues/3498
- 每条出站流仅有一个 dispatcher goroutine，采用无 per-destination 超时、无背压的阻塞式 `select { case w.queue <- msg: case <-ctx.Done(): }`（`dispatchLoop`）。
- 影响：一个慢目的地会延迟所有无关通道。**今日已关闭（当日创建当日关闭），但关闭原因与对应修复未在数据中体现，需维护者确认。**

### 🟡 中 · 媒体存储每次 reload 被替换，留下孤儿引用与残留文件
**#3499 [OPEN] gateway: media store replaced on every reload orphans in-flight refs and leaves files behind**
- 链接：https://github.com/sipeed/picoclaw/issues/3499
- `gateway.go` 在启动时（`:445`）与重启/reload 时（`:693`）各构造一个全新的 `FileMediaStore`，使在途任务已捕获的引用成为孤儿，文件残留于磁盘。
- 影响：**磁盘泄漏 + 在途任务读取失效引用**，属渐进式资源损坏，非即时崩溃。**无 fix PR。**

**汇总**：4 个新 Bug 中 3 个仍 OPEN 且无修复；4 个中有 3 个（#3496/#3497/#3498）是同一根因簇——`channels/manager` 的并发模型（全局锁 + 单 dispatcher + 关闭竞态）。建议在 PR #3500 之后把该模块作为整体重构议题，而非逐条打补丁。

---

## 6. 功能请求与路线图信号

今日数据中**没有纯粹的功能请求 Issue**——5 条 Issue 中 4 条为 Bug、1 条为维护权声明。可识别的路线图信号来自 PR 侧：

- **安全守卫模型升级（较强信号）**：PR [#3500](https://github.com/sipeed/picoclaw/pull/3500) 直指命令黑名单不足以防护 shell 内联执行。若被合并，将改变 exec 工具的守卫行为（从"禁词黑名单"趋向"执行路径约束"），对正常使用者可能有**行为面破坏性变更**：此前被允许的 `bash -c` 类调用可能被拦截。建议在合并前评估合法脚本场景的兼容性，并补充迁移说明。
- **CI 调度策略收敛（较弱信号）**：PR [#2516](https://github.com/sipeed/picoclaw/pull/2516) 关闭了每日 sync-rebase 定时任务，仅保留手动触发。这降低了自动化负担，但也意味着**上游同步将更依赖人为驱动**——与 #2810 暴露的下游同步痛点叠加，可能加剧版本漂移。
- **国际化完善**：PR [#3478](https://github.com/sipeed/picoclaw/pull/3478) 修复巴西葡语 UI 文案残留，属低风险增量改进，已标 stale 关闭，不排除后续重提。

**下一版本纳入可能性判断**：PR #3500（唯一 OPEN 且带 CVE 编号）最可能进入下一版本；#3496/#3497/#3499 若无修复 PR 提交，短期内难有进展。功能类需求今日无新增输入。

---

## 7. 用户反馈摘要

数据中可提炼的真实反馈有限（今日仅 Issue #3417 有评论互动），因此以下均基于**摘要素材直接可证的事实**：

- **不满意 — 维护不透明度（最强、最持久的痛点）**：Issue [#3417](https://github.com/sipeed/picoclaw/issues/3417) 发起人的原话表述为"该仓库当前看起来无人维护，而社区仍有显著的兴趣与需求"。这是一条跨越 10 周、持续更新的线程，8 条评论集中在同一诉求：希望得到明确回应。对个人 AI 助手这类需要长期运行的组件而言，**用户最在意的是可持续性担保**，而不是单点功能。
- **使用场景信号 — 多通道并发接入**：#3496 / #3497 / #3498 三条 Bug 全部围绕"多个 channel 同时出站"的场景，说明用户的典型部署形态是**多目的地并行推送**，而当前的单 dispatcher、全局锁设计恰好在此场景下失效。慢目的地阻塞无关通道意味着真实用户会出现"某个下游慢 → 其他通道一起延迟"的现象级问题。
- **使用场景信号 — 长时运行与热重载**：#3499 的媒体存储孤儿问题只会在 **reload / restart 频繁**的部署（典型为长期运行、反复配置变更的自托管实例）中暴露，反映用户期望"在线改配置不丢状态"。
- **安全诉求**：CVE-2026-36045 提交者展示了多种真实绕过命令，说明有用户将 exec 工具用于实际环境并对其隔离边界有明确期待。
- **满意/正面反馈**：本日数据中无正面反馈条目可引用（无评论、无 👍 数据）。

---

## 8. 待处理积压

按"长期未决 + 影响面"排序，供维护者优先处理：

1. **[#3417] Active Fork & Continued Maintenance（OPEN，创建 2026-10-06，已 10 周）**
   https://github.com/sipeed/picoclaw/issues/3417
   最高治理优先级。8 条评论、今日仍更新，指向官方维护缺席并已催生独立 fork。**未回应本身正在成为生态分叉的直接原因**，且会连带影响 PR 贡献意愿（旧 PR 堆积可为佐证）。建议维护者给出明确状态声明或维护分工方案。

2. **[#3496] unbounded outbound drain under manager lock（OPEN）** 与 **[#3497] enqueue races worker-queue closure（OPEN）**
   https://github.com/sipeed/picoclaw/issues/3496 · https://github.com/sipeed/picoclaw/issues/3497
   均无 fix PR，且同为 `channels/manager` 并发根因。建议合并为一个重构任务跟踪，避免零散修复。 #3497 涉及崩溃与消息丢失，应在下一版本前处理。

3. **[#3499] media store replaced on every reload（OPEN，无 fix PR）**
   https://github.com/sipeed/picoclaw/issues/3499
   资源泄漏类问题，可延后但不应遗忘；修复点集中在 `gateway.go:445` / `:693`，改动面较小，适合作为入门级修复。

4. **[PR #2810] 关闭的 1095-commits 上游同步**
   https://github.com/sipeed/picoclaw/pull/2810
   需要确认关闭原因（已合并 / 已放弃 / 被更新 PR 取代）。若是后者，下游 fork 的同步债务会被继续推迟并放大。

5. **长期积压 PR 的模式性问题**：#1555（2026-03-14 创建）、#1551（2026-03-14）、#2516（2026-04-14）、#3478（2026-11-29）均在 12-14 被批量关闭，跨度达 9 个月，且 #3478 带 stale 标签、#3501 创建当日即关闭。**从创建到关闭的等待期过长是当前协作流程的主要效率瓶颈**——建议引入分级响应 SLA（安全类 < 72h，Bug 修复 < 7d，i18n/CI 类 < 30d），并以 #3417 的治理声明作为流程改善的起点。

---

**今日优先级建议**：① 合并 PR #3500（CVE-2026-36045）；② 对 #3417 作出公开维护状态回应；③ 为 #3497 提交修复（崩溃 + 消息丢失）；④ 就 `channels/manager` 的并发模型立项整体重构，覆盖 #3496 / #3497 / #3498。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报
**日期：2026-12-15**

---

## 1. 今日速览

今日 NanoClaw 无新版本发布，但社区维护节奏明显偏“收尾+修复”型：过去 24 小时共 4 条 Issue 更新（2 新开/活跃、2 已关闭）与 8 条 PR 更新（5 待合并、3 已合并/关闭）。核心焦点集中在 `update`/`cutover` 更新流程的安全性（快照回滚可能覆盖新数据），以及 Claude 会话在 safeguard 拒绝后的可恢复性——后者已由 PR #4660 关闭修复。同时新增一条 Microsoft Teams 审批卡片点击被拒的用户侧 Bug（#4681），与一条 `ask_user_question` 来源校验的安全加固 PR（#2651）仍待评审。整体活跃度**中等偏高**，维护者响应及时，但仍有 5 个 PR 待合并、部分 Issue 处于 `triage/unresolved` 状态。

---

## 2. 版本发布

无新版本发布。

---

## 3. 项目进展

今日合并/关闭的主要 PR 共 3 个，均属 Bug 修复，覆盖更新流程与会话稳定性两条主线：

**① PR #4484 [CLOSED] — `fix(update)`：在 cutover 停止服务前检查快照空间**
- 作者：glifocat | 创建 2026-11-19 | 更新 2026-12-14
- 解决的问题：cutover 此前是先停止服务、杀掉 agents 之后才检查快照磁盘空间，导致空间不足时服务已被破坏。
- 修复内容：将快照空闲空间检查前移至停止服务之前，并保证同一时间只运行一个 cutover。
- 对应 Issue：#4478（已同步关闭）。
- 链接：https://github.com/qwibitai/nanoclaw/pull/4484

**② PR #4660 [CLOSED] — `fix(agent-runner)`：safeguard 拒绝后恢复 Claude 会话**
- 作者：glifocat | 创建 2026-12-09 | 更新 2026-12-14
- 解决的问题：单次 safeguard 拒绝会让整个 Claude 对话持续不可用，直到手动发送 `/clear`；被拒绝的交互残留在 transcript 中，Claude Code 会将会话切换到 fallback。
- 对应 Issue：#4625（已关闭）。
- 链接：https://github.com/qwibitai/nanoclaw/pull/4660

**③ PR #4628 [CLOSED] — `fix(add-opencode)`：阻止启动期插件安装杀死首个回合**
- 作者：musashinm | 创建 2026-12-03 | 更新 2026-12-14
- 解决的问题：`opencode serve` 1.18.25 会向 `~/.config/opencode` 安装 `@opencode-ai/plugin`，其后台安装过程会打断新容器的首个 turn。
- 链接：https://github.com/qwibitai/nanoclaw/pull/4628

**推进度评估**：三条修复均属“可用性/数据安全”级别，非功能性新能力。项目在稳定性上明显向前一步，尤其是更新流程的原子性防护与本地会话的自我恢复能力。

---

## 4. 社区热点

今日整体讨论热度偏低，Issues **全部仅有 0–1 条评论**，所有 PR 的 👍 计数均为 0，无显著热议条目。以“更新截止期内的评论/反应”观察，相对最受关注的三项：

| 条目 | 类型 | 评论 | 状态 |
|---|---|---|---|
| [#4478](https://github.com/qwibitai/nanoclaw/issues/4478) update cutover 快照空间检查时机 | Issue | 1 | CLOSED |
| [#4605](https://github.com/qwibitai/nanoclaw/issues/4605) 重试的 cutover 可能恢复旧快照、丢失新数据 | Issue | 0 | OPEN |
| [#4681](https://github.com/qwibitai/nanoclaw/issues/4681) Teams 审批卡片点击被拒（缺 `teams:` 前缀） | Issue | 0 | OPEN |

**背后诉求分析**：热度虽低，但代码层面的一致性指向很清晰——用户最关心的是**“更新/重启不会丢我与 Agent 的数据与上下文”**。三条问题（#4478、#4605 及对应 PR #4683）由同一位报告者 glifocat 在 11 月连续提交，构成同一族问题的完整生命周期；这类“自问自答式”的深度报告虽不产生评论区互动，但信息密度高，是项目质量的重要输入。Teams 问题（#4681）则代表多渠道接入的可动性反馈——审批链路在不同平台上由不同作者提出，暗示多平台适配仍是长尾 Bug 主要来源。

---

## 5. Bug 与稳定性

按严重程度排列：

**🔴 高 — 数据丢失风险：重试的 cutover 可能恢复旧快照并覆盖新数据（#4605，OPEN）**
- 作者：glifocat | 创建 2026-11-30 | 更新 2026-12-14
- 现象：对同一更新的第二次 `cutover` 仍可能将旧快照覆盖到更新的数据之上。
- 影响范围：main 分支（该代码行自 `310f739b4` 起未变），以及 PR #4484 头部 `8e6ae21f8`；非平台特定。
- **已有 fix PR**：是 → [PR #4683](https://github.com/qwibitai/nanoclaw/pull/4683) `fix(update): never restore a snapshot the service has run since`（OPEN，仍未合并）。其描述场景：cutover 失败 → 回滚启动旧服务 → 健康检查失败，形成“服务跑过的数据不应被快照覆盖”的防护缺口。
- 链接：https://github.com/qwibitai/nanoclaw/issues/4605

**🟠 中 — Microsoft Teams 审批卡片点击被拒（#4681，OPEN，新建）**
- 作者：KoenWindey | 创建 2026-12-14 | 更新 2026-12-14 | 评论 0
- 现象：owner 点击自己的审批卡片时报错 “Only an approver can answer this”。点击者与存储的 approver 为同一人，但 click id 缺少 `teams:` 前缀，导致 ID 比对失败。
- 影响范围：仅在 Microsoft Teams 渠道。
- **已有 fix PR**：暂无。今日新建，尚无对应修复。
- 链接：https://github.com/qwibitai/nanoclaw/issues/4681

**🟢 低 — 已修复：update cutover 检查快照空间的时机过晚（#4478，CLOSED）**
- 作者：glifocat | 影响版本：v2026.11.0-rc.2 与 `upstream/main@0097da64`；Linux 平台。
- 现象：`/update-nanoclaw` 在服务已停止、agents 已被杀掉之后才检查快照磁盘空间。
- **已修复**：[PR #4484](https://github.com/qwibitai/nanoclaw/pull/4484) 已关闭。
- 链接：https://github.com/qwibitai/nanoclaw/issues/4478

**🟢 低 — 已修复：一次 safeguard 拒绝破坏 Claude 对话直到手动 `/clear`（#4625，CLOSED）**
- 作者：glifocat | 影响版本：v2026.11.0（在 `upstream/main 2867883a` 复核）；Linux 平台。
- 使用场景：WhatsApp 群中用户询问解锁一辆旧智能音箱，被 Opus 5.5 的 safeguard 拒绝；该次交互留在 transcript 中。
- **已修复**：[PR #4660](https://github.com/qwibitai/nanoclaw/pull/4660) 已关闭。
- 链接：https://github.com/qwibitai/nanoclaw/issues/4625

**标注待核查项**：#4478 与 #4625 仍带有 `triage/unresolved` 标签，尽管对应 Issue 已 CLOSED、修复 PR 已合并；建议维护者复核标签与状态的同步。

---

## 6. 功能请求与路线图信号

今日无明确的“新功能请求”类 Issue，但以下 PR 反映了能力演进方向：

**① OneCLI 升级路径 — [PR #4674](https://github.com/qwibitai/nanoclaw/pull/4674)（OPEN，作者 guyb1）**
- 将 `/add-onecli` 从 OneCLI gateway 1.45 升至当前版本（gateway 3.3.1），并为既有安装提供升级路径；作者明确声明“只做新 OneCLI 需要的事，不做重构”。
- 信号：外部 CLI/网关版本陈旧是现实的集成债务，且需要“升级路径”而非一次性替换——这更接近**维护性升级**而非新功能，但一旦合并会直接影响 `/add-onecli` 用户的可用性。

**② 安全加固 — [PR #2651](https://github.com/qwibitai/nanoclaw/pull/2651)（OPEN，作者 Hinotoi-agent，创建 2026-05-30）**
- 要求 `ask_user_question` 的回答必须来自问题投递时的同一聊天与线程；host 侧已持有该地址信息，此改动在认领问题前校验。
- 信号：**来源绑定/防交叉回答**是交互式工作流的加固方向，属 `kind/hardening` + `security`。

**③ 加固镜像自动刷新 — [PR #4684](https://github.com/qwibitai/nanoclaw/pull/4684) 与 [PR #4682](https://github.com/qwibitai/nanoclaw/pull/4682)（均 OPEN，由 `nanoclaw-image-refresh[bot]` 创建）**
- 两者均将 `v2026.11.0` 的 hardened image 指向更新的时间戳版本（`v2026.11.0-20261214T1527` 与 `v2026.11.0-20261214T1022`）。
- 信号：agent 镜像采用**按日期时间戳滚动**的加固发布机制，无需等待正式版本号即可下发 hardening。
- ⚠️ 注意：#4683、#4684、#4682 三条之间存在**同一 release 线被两个不同时间戳镜像并行提议**的情况，合并顺序需维护者裁定。

**纳入下一版本的判断依据**：PR #4683 直接对应高严重度 Issue #4605，是最可能优先进入下一版本的数据安全性修复；#4674 因涉及依赖大版本跨越（1.45 → 3.3.1）且需迁移路径，合并窗口更谨慎；#2651 已挂起逾 6 个月，需要重新评估收益与合并风险。

---

## 7. 用户反馈摘要

从今日 Issue 正文与评论区可提炼的真实痛点（无夸张推断）：

**不满 / 痛点**
- **更新过程不透明且具破坏性**：用户反复遭遇 `cutover` 在失败后留下的中间态——服务已停、agents 已杀、空间检查才做（#4478）；以及重试导致旧快照覆盖新数据（#4605）。报告者甚至分别给出了“main 分支自 commits 以来该行未变”的版本追溯，说明用户在做维护者级别的问题定位，但修复滞后。
- **一次拒绝即可锁死会话**：Claude 对话在被 safeguard 拒绝一次后即不可继续，需用户自行发现并发送 `/clear`，这对非技术场景（如 WhatsApp 群聊中的日常问答）尤其不便（#4625）。
- **跨渠道行为不一致**：Teams 上 owner 无法点击自己创建的审批卡片，报错信息（“Only an approver can answer this”）与真实原因（ID 前缀不匹配）不符，具有误导性（#4681）。
- **新容器首回合被打断**：OpenCode 后台插件安装会杀掉新容器的第一次 turn，属首次接触即受挫的体验问题（已由 #4628 修复）。

**满意 / 正向信号**
- 报告者愿意给出完整的环境矩阵（版本或 commit、Host platform、复现路径），如 #4478、#4625、#4605 均带结构化模板；说明**项目 Issue 模板有效**，且核心用户群具备较高的技术投入度。
- 多条用户报告自带对应 PR（glifocat 自提 #4484、#4683），社区呈现“**自报告—自修复**”的良性闭环，降低维护负载。

---

## 8. 待处理积压

以下是今日仍处于 OPEN 且值得维护者优先关注的项目：

**① [PR #2651](https://github.com/qwibitai/nanoclaw/pull/2651) — `fix(interactive): validate pending question response origin`**
- 创建于 **2026-05-30**，至今约 **6.5 个月**未合并，今日仍有更新（2026-12-15）。属 `kind/hardening` + `security` 的交互式来源校验。长期悬置可能带来审查折旧与冲突累积，建议给出明确的评审结论（合并/拆分/关闭）。

**② [Issue #4605](https://github.com/qwibitai/nanoclaw/issues/4605) — 重试 cutover 会恢复旧快照并丢新数据**
- 创建于 **2026-11-30**，今日仍无评论、仍带 `triage/unresolved`。虽已有 fix PR #4683，但该 PR 亦尚未合并；在合并前，用户侧数据丢失风险持续存在。建议：确认 #4683 与 #4484 的修复边界是否合并覆盖此问题，并同步 Issue 状态。

**③ [Issue #4681](https://github.com/qwibitai/nanoclaw/issues/4681) — Teams 审批卡片 ID 缺少 `teams:` 前缀**
- 今日新开，**尚无任何 PR**，且为跨渠道审批链路的功能性拒绝。此类“平台前缀不一致”通常是系统性问题，建议排查其他渠道是否同样缺少前缀规范化。

**④ 镜像刷新 PR 的重复提议 — [#4682](https://github.com/qwibitai/nanoclaw/pull/4682) / [#4684](https://github.com/qwibitai/nanoclaw/pull/4684)**
- 同一 `v2026.11.0` 的 hardened image 被两个不同时间戳并行提议（`20261214T1022` 与 `20261214T1527`）。若机器人按信号持续开新 PR，会造成待合并队列膨胀，建议维护者确认保留最新一条并关闭较早一条。

**⑤ 标签/状态同步清理**
- #4478、#4625 已 CLOSED 但保留 `triage/unresolved`；建议维护者统一处理，以保持 triage 视图可信。

---

*数据来源：NanoClaw（github.com/qwibitai/nanoclaw）2026-12-15 GitHub 数据快照；所有链接均沿用所提供材料。*

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报 · 2026-12-15

## 1. 今日速览

项目今日处于**高强度代码合入阶段**：过去 24 小时 PR 更新 19 条，其中 16 条已合并/关闭，3 条待合并，无新版本发布。合入主题高度集中在 **DSH 模型网关容错、远程连接（remote）稳定性、文件/消息投递可靠性** 三条主线，几乎全部由核心维护者 `fisherdaddy` 一人主导，呈现明显的"集中清扫稳定性缺陷"节奏。Issues 侧活跃度较低（2 条更新，1 新开 1 关闭），无新版本发布，社区讨论热度不高。整体判断：**维护者吞吐量充足、稳定性投入明确，但社区参与度偏弱，且存在多天未评审的社区 PR 积压**（如 #3091 已挂 31 天）。

## 2. 版本发布

今日无新版本发布（Releases 为空），无破坏性变更与迁移事项需要关注。

## 3. 项目进展

今日合入/关闭的 PR 按主题归并为三组：

**A. DSH / 模型网关容错（核心可用性）**
- [#3426](https://github.com/netease-youdao/LobsterAI/pull/3426) `fix(dsh): retry transient gateway failures and resume interrupted tasks` — 针对模型网关在工具调用后短暂返回 502 导致任务中断的问题，改为在当前步骤内重试模型请求，已产出的工具结果保留在会话中。仅对默认策略下明确的 HTTP 502/503/504 延长退避，最多 5 次，间隔约 1/2/4/8/16 秒并带抖动，可取消，保留显式供应商配置，混合故障共用重试计数，并提供重试进度与最终状态提示。
- [#3416](https://github.com/netease-youdao/LobsterAI/pull/3416) `fix(dsh): respect native output limits for plan DeepSeek models` — 修复推理过程耗尽输出预算、重试又消耗第二份预算却无可见产出的问题，对四个已验证的 plan DeepSeek 模型对齐 `max_tokens=256000` 默认值。
- [#3391](https://github.com/netease-youdao/LobsterAI/pull/3391) `feat(dsh): upgrade DeepSeek Harness to 0.3.0-rc.2` — 内置 DSH 由 `0.2.2-rc.5` 升级至 `0.3.0-rc.2`，Electron 同步至 `43.9.2`，开发环境要求 Node.js `>=24.22.3 <25`；迁移 23 个版本补丁，并合入 `release/2026.12.14` 的凭据锁恢复与只读复用补丁（#3412）。

**B. 远程连接与同步（Remote 可靠性）**
- [#3425](https://github.com/netease-youdao/LobsterAI/pull/3425) `fix(remote): supervise connection liveness and unattended recovery` — 改善无人值守桌面远程连接的存活探测与自动恢复，避免死连接一直挂到心跳超时，并防止同步回执积压饿死恢复流量。
- [#3417](https://github.com/netease-youdao/LobsterAI/pull/3417) `fix(remote): supervise display health worker off main thread and add hang diagnostics` — 将远程显示健康与所有权同步子进程的 `fork`/`kill` 操作从 Electron 主线程移入独立的 `worker_threads` 监控器，并补充卡死诊断。
- [#3415](https://github.com/netease-youdao/LobsterAI/pull/3415) `fix(remote): recover desktop sync after transient disconnects` — 修复"模糊 WebSocket 关闭 + 设备查询失败"导致桌面云同步无限期暂停的问题，客户端现会复核当前设备、遵循服务端重试提示并分散重试。
- [#3423](https://github.com/netease-youdao/LobsterAI/pull/3423) `fix(remote): persist delivered file evidence and coalesce large replies` — 修复移动端触发的任务完成后，桌面侧结果投递的两个问题（已投递文件的发现与持久化、大回复合并）。

**C. 会话、技能与内容交互**
- [#3422](https://github.com/netease-youdao/LobsterAI/pull/3422) `fix(cowork): deduplicate newer message pagination after session restore` — 抽出 `useNewerMessagePage`，按 `(sessionId, nextOffset)` 防止在途的新消息分页重复加载，并在 Redux 提交新页后立即释放旧 offset。
- [#3424](https://github.com/netease-youdao/LobsterAI/pull/3424) `feat(ppt): revamp home showcase, visual styles and inline metric updates` — 将 Slides（`pptx`）提升为首页首个主入口（数据分析退至 Explore More），移除 `HomeShowcaseHub` 的"浏览全部"弹窗，展示全部图片示例等。
- [#3418](https://github.com/netease-youdao/LobsterAI/pull/3418) `fix(mobile): improve spreadsheet readability and unify preview actions` — iPhone 上以可读比例展示本地 CSV/XLSX 附件，保留工作表导航、CSV 源码视图与 Quick Look 回退；Android 端将文件分享/保存/用其他应用打开归并到分享图标下。
- [#3393](https://github.com/netease-youdao/LobsterAI/pull/3393) `feat(providers): add DeepSeek-Flash to MiniMax defaults` — 将 `DeepSeek-Flash` 加入 MiniMax 默认模型列表，排在 `MiniMax-M3` 之后。
- [#2947](https://github.com/netease-youdao/LobsterAI/pull/2947) `fix(computer-use): reuse approvals for Windows process paths` — 同一可执行文件在启动时以路径传入、后续窗口操作以 `process:<path>` 传入时，复用 Windows Computer Use 会话授权（关联 #2895）。该 PR 自 10-27 挂起 48 天后关闭，标注 `stale`。

**整体推进度评估**：今日没有路线图级新功能，但完成了约 **5 条远程连接/同步类缺陷修复、3 条 DSH 网关与模型输出类修复、1 次内置 DSH 运行时升级**，属于典型的"可用性债清理日"，对无人值守远程使用场景的稳定性提升最明显。

## 4. 社区热点

今日所有 Issues/PR 的评论数与 👍 数据均极低（Issues 各 1 条评论、👍 均为 0；PR 评论数在数据中为 `undefined`），**没有形成真正的讨论热点**。相对最值得关注的两条：

- [#3419 不支持opencode](https://github.com/netease-youdao/LobsterAI/issues/3419)（作者 `transtone`，12-15 新开，1 条评论）— 用户报告无法通过 opencode 连接，但"dsh 官方可以"。诉求清晰：希望第三方 agent 客户端/协议（opencode）能够接入项目，属于**互操作性集成诉求**。
- [#2998 咕咕嘎嘎~](https://github.com/netease-youdao/LobsterAI/issues/2998)（作者 `qingshui8806`，创建于 11-05，今日关闭，1 条评论）— 无实质信息内容，挂起 40 天后关闭，对项目无技术价值。

分析：社区活跃度低，互动主要集中在维护者对 Issue 的回应，而非用户之间的讨论。PR 侧的高价值变更（如 #3426、#3425）采用"自提自合"模式，缺少外部评审讨论，建议引入更细的评审可见性以提升社区信任度。

## 5. Bug 与稳定性

按严重程度排列（均标注 fix 状态）：

**高严重度 — 会直接中断用户任务或导致功能长期不可用**
- **模型网关瞬态故障导致整个任务中断**：工具调用后 502 使默认策略在约 3.5 秒内耗尽重试。→ 已有 fix，[#3426](https://github.com/netease-youdao/LobsterAI/pull/3426) 已合并，改为步骤内重试（最多 5 次、最长约 31 秒退避）。
- **桌面云同步可能无限期暂停**：模糊 WebSocket 关闭叠加设备查询失败后同步陷入暂停。→ 已有 fix，[#3415](https://github.com/netease-youdao/LobsterAI/pull/3415) 已合并。
- **无人值守远程连接静默失效**：死 socket 会一直保留到心跳完全超时，且同步回执积压可能饿死恢复流量。→ 已有 fix，[#3425](https://github.com/netease-youdao/LobsterAI/pull/3425) 已合并。

**中严重度 — 数据正确性偏差**
- **"Add to chat" 包含被筛选掉的行**：示例订单表中选中 3 条待处理订单，却同时把 2 条已退款订单送给了模型，导致 3 个商品中有 2 个的数量被高估。→ 已有 fix，**但仍在待合并**：[#3420](https://github.com/netease-youdao/LobsterAI/pull/3420)（作者 `fc2050`）。这是今日最值得优先合入的数据正确性缺陷。
- **推理耗尽输出预算且重试无进展**：plan DeepSeek 模型第二轮重试消耗第二份预算、仍无可见答案。→ 已有 fix，[#3416](https://github.com/netease-youdao/LobsterAI/pull/3416) 已合并。

**低严重度 — 体验与显示问题**
- **会话恢复后新消息分页重复**：在途分页未按 offset 去重。→ 已有 fix，[#3422](https://github.com/netease-youdao/LobsterAI/pull/3422) 已合并。
- **移动端表格可读性与预览操作分散**（iPhone 附件比例过小、Android 操作入口割裂）。→ 已有 fix，[#3418](https://github.com/netease-youdao/LobsterAI/pull/3418) 已合并。
- **技能 watcher 停止后旧回调可能重新触发比较**（引用 #629）：`stopWatching()` 后已入队的回调仍可能调度比较，且因快照已清空而误判。→ 有 fix 但**待合并**：[#3421](https://github.com/netease-youdao/LobsterAI/pull/3421)（作者 `cowdedroyal`）。
- **Electron 主线程可能被远程显示子进程操作阻塞**（`fork`/`kill` 在主线程执行，且缺少卡死诊断）。→ 已有 fix，[#3417](https://github.com/netease-youdao/LobsterAI/pull/3417) 已合并。

## 6. 功能请求与路线图信号

- **opencode 连接支持**（[#3419](https://github.com/netease-youdao/LobsterAI/issues/3419)）：用户明确指出"Dsh 官方可以但本项目不行"，暗示协议/适配层存在缺口。当前**无对应 PR**；考虑到项目正大力投入 DSH（见 #3391、#3426），该诉求与主线方向一致，具备被采纳的可能性，但不宜过早判断纳入时间。
- **首页将 Slides/`pptx` 升为第一入口**（[#3424](https://github.com/netease-youdao/LobsterAI/pull/3424)）：这不是用户请求，而是维护者的产品取向选择——把演示文稿生成放到首页主推位置、压缩"浏览全部"弹窗路径。可作为下一发布周期的功能定位信号：**PPT 生成与图片示例展示是当前重点曝光方向**。
- **更多模型默认项扩展**（[#3393](https://github.com/netease-youdao/LobsterAI/pull/3393)）：将 `DeepSeek-Flash` 加入 MiniMax 默认模型，结合 plan DeepSeek 输出上限对齐（#3416），显示项目正在**扩大并打磨 DeepSeek 系列模型的默认体验**。

## 7. 用户反馈摘要

受限于今日仅 2 条 Issue 且评论内容不被提供，可提炼的真实反馈有限：

- **不满意**：`transtone` 反馈 opencode 无法连接（[#3419](https://github.com/netease-youdao/LobsterAI/issues/3419)），同时以"Dsh 官方可以"作为对照——属于对**兼容性和连接能力**的直接不满，是今日唯一有技术含量的用户痛点。
- **无效反馈**：[#2998](https://github.com/netease-youdao/LobsterAI/issues/2998) 正文仅为"咕咕嘎嘎~"，挂起 40 天后关闭，说明存在低质量/情绪性 Issue 需要治理。
- **使用场景侧证据（来自 PR 而非用户直述）**：移动端触发任务后由桌面端完成并回传结果的链路（#3423、#3425）、订单/表格数据筛选后送入模型（#3420）、iPhone/Android 附件浏览（#3418）——这些均指向**"桌面作为算力主体、移动作为交互入口"的混合使用场景**是主要使用形态，也是缺陷最集中的地方。

## 8. 待处理积压

需要维护者重点关注的长期挂起项：

| 项目 | 类型 | 挂起时长 | 说明 |
|---|---|---|---|
| [#3091](https://github.com/netease-youdao/LobsterAI/pull/3091) | OPEN, `stale` | 创建 2026-11-14，今日仍开放（31 天） | 字节级相同的本地技能 zip 应视为同一技能；当前重复导入会生成 `-1` 副本，因为去重只比对 `_meta.json` 的发布元数据，而本地 zip 通常没有该元数据。逻辑清晰、改动面小，属**易合入但久未评审**的社区贡献。 |
| [#3421](https://github.com/netease-youdao/LobsterAI/pull/3421) | OPEN | 当日新增 | 修复 #629 技能 watcher 旧代回调问题，社区提交，需尽快评审以免变成下一个积压项。 |
| [#3420](https://github.com/netease-youdao/LobsterAI/pull/3420) | OPEN | 当日新增 | 表格被筛掉的行被送入模型导致数量错误，**影响结果正确性**，建议优先级高于一般待合并项。 |
| [#2947](https://github.com/netease-youdao/LobsterAI/pull/2947) | CLOSED, `stale` | 创建 2026-10-27，48 天后关闭 | Windows Computer Use 授权复用修复已被关闭；若问题仍存在于主线，需确认是否由其他提交覆盖，避免静默回归。 |

**维护者建议**：今日 19 条 PR 中 16 条由内部快速合入，而社区 3 条待合并 PR（#3091/#3420/#3421）对应的问题均真实且描述充分，存在"内部吞吐高、外部分配低"的结构性问题。建议设立固定外部 PR 评审窗口，并清理 `stale` 标签导致的休眠项（特别是 #2947 关闭后的回归确认）。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报 · 2026-12-15

## 1. 今日速览

今日项目处于**低强度维护状态**：过去 24 小时无新版本发布，Issues 仅 1 条更新且为关闭（0 条新开/活跃），PR 更新 3 条（1 条待合并、2 条已合并/关闭）。活跃度主要集中在桌面端（desktop）聊天体验的增量打磨上，两次提交均聚焦于聊天回复操作与侧边栏新会话入口。唯一的 Issue 属于**时间炸弹型资产失效风险**（ElevenLabs 默认音色 ID 将于 2026-12-31 过期），虽已关闭但未附评论或修复说明，值得留意。整体健康度：**运行平稳、无突发故障，但社区互动热度极低**（全部条目评论数与 👍 均为 0 或未公开）。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日 2 条 PR 已合并/关闭，均是桌面端 Chat UI 的易用性增强：

- **PR #1393 [CLOSED] feat(desktop): 为聊天回复添加 重试 / 分叉 / 语音 / 反馈 操作**
  - 链接：moltis-org/moltis PR #1393
  - 内容：在已完成的桌面端回复旁（Copy 按钮之后）新增 Retry、Voice、Fork 以及反馈按钮；保留现有 Moonframe agent chat，并为每个回答隔离菜单与评分状态；摘要提到在重新…时保留 run ID 与存储索引。
  - 意义：把"重试、分支会话、语音朗读、结果评分"这些高频交互下沉到单条回复粒度，是对话式个人助手体验的关键补齐。
- **PR #1392 [CLOSED] feat(desktop): 在 Recents 旁新增新建聊天按钮**
  - 链接：moltis-org/moltis PR #1392
  - 内容：桌面侧边栏 Recents 标题旁新增 **+** 按钮，样式与 Projects 按钮一致，复用既有 New chat action；标题仍控制列表展开状态；桌面指南文档同步更新。
  - 意义：降低新会话入口的发现成本，属于纯增量改动，风险低。

**整体推进幅度评估**：两项合并均为"体验优化型"而非架构或能力型改动，项目向前迈进的幅度较小；核心能力类进展（如 PR #1374 的配对/重连/流式聊天验证）仍未合并。

## 4. 社区热点

今日**无实质性社区讨论**：所有列出的 Issue 与 PR 评论数均为 0 或未公开，👍 均为 0。按更新量看，唯一值得关注的是：

- **Issue #1331 [CLOSED]** —「ascii-video inputs.md 中 19 个 ElevenLabs 默认音色 ID 将于 2026-12-31 过期」
  - 链接：moltis-org/moltis Issue #1331
  - 作者 bilbop1，创建于 2026-11-29，2026-12-15 更新并关闭，0 评论。
  - **背后诉求**：`crates/skills/src/assets/creative/ascii-video/references/inputs.md`（第 339–358 行）内的 `VOICE_POOL` 硬编码了 19 个 ElevenLabs Default voice ID，官方将于 2026-12-31 使其失效。用户希望工具链中的静态资产不因外部 SaaS 变更而静默失效。这属于**可预期的外部依赖漂移**问题，而非项目自身缺陷。

## 5. Bug 与稳定性

今日无新增崩溃、回归或运行时报错型 Bug。按严重程度排列，唯一风险项为：

| 严重度 | 问题 | 状态 | Fix PR |
|---|---|---|---|
| 中等（未来失效，非即时故障） | Issue #1331：`ascii-video` 技能资产中 19 个 ElevenLabs 默认 voice ID 预计于 2026-12-31 过期，相关音色引用将失效 | CLOSED | 数据中未提供；Issue 已关闭且无评论，无法确认是否通过替换/参数化方式修复 |

链接：moltis-org/moltis Issue #1331

**提示**：该 Issue 的关闭缺少可见的修复说明，建议维护者补充变更记录或刷新 assets 校验流程，避免 12-31 到期后 ascii-video 相关能力出现静默降级。

## 6. 功能请求与路线图信号

今日数据中**无用户主动提出的功能请求**（唯一 Issue 为依赖失效提示）。可作为路线图信号的线索主要来自 PR 侧：

- **PR #1374 [OPEN] 通过 Sheprd 中继验证 Moltis 配对、重连与流式聊天**
  - 链接：moltis-org/moltis PR #1374
  - 摘要要点：使用真实 Moltis GraphQL session 查询与流式 WebSocket chat turn，经由 Sheprd 中继；探针使用上游 relay 与 tunnel 库、新的测试身份；gateway 与本地推理服务器运行在分离〔进程/环境〕中。
  - **判断**：这是今日唯一未合并的能力型 PR，指向**远程可达性 / 中继链路 + 流式对话稳定性**方向。若测试通过并合入，将显著扩展个人助手在跨设备、跨网络场景下的可用性，是最可能进入下一版本的重点方向之一。
- 桌面端 PR #1393 / #1392 显示的取向是**聊天工作流精细操作化**（重试、分叉、语音、反馈、快速新会话）。这两条已合并能力可作为下一版本 UI 层的默认基线，后续可能围绕"分叉会话管理""反馈数据落库与查看"继续补齐。

## 7. 用户反馈摘要

今日数据中**没有任何 Issue/PR 评论**，因此无第一手用户评价可提炼。可间接推断的诉求仅有一条：

- **使用场景**：用户正在把 Moltis 的 creative 技能（ascii-video）接入 ElevenLabs 语音能力，并对其中内置的 Default voice ID 做长期可用性核查。
- **痛点**：外部服务商（ElevenLabs）的账号/资产到期会导致技能内置资源失效，用户需要提前发现并处理，说明资产类配置的**可维护性与生命周期管理**是潜在摩擦点。
- **满意/不满意**：无表态数据（0 评论、0 👍），无法评估。

## 8. 待处理积压

- **PR #1374 [OPEN]**（作者 penso）— 创建于 2026-12-12，最后更新 2026-12-14，已停滞约 1 天，为当前唯一待合并项。
  - 链接：moltis-org/moltis PR #1374
  - **提醒**：该 PR 涉及真实中继环境的 GraphQL 会话查询与 WebSocket 流式聊天验证，属于基础设施级改动，建议优先安排评审或补充 CI/测试结果说明，避免长期挂起阻塞下一版本的远程通信能力。
- **Issue #1331**（已 CLOSED 但创建于 2026-11-29，历时约 16 天才关闭，期间 0 评论）— 虽已关闭，但缺乏公开的处理说明。
  - 链接：moltis-org/moltis Issue #1331
  - **提醒**：如尚未真正替换那 19 个将于 2026-12-31 过期的 voice ID，请补开跟踪项或留下变更链接，确保到期前完成资产更新。

---

**数据说明**：本日报仅基于提供的 Issues/PR/Release 元数据与摘要字段，评论数、反应数缺失处均标注为"未公开/0"，未做任何推断性补全。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报 · 2026-12-15

> 数据来源：CoPaw（github.com/agentscope-ai/CoPaw）GitHub 数据。文中 Issues/PR 链接均按源数据标注为 `agentscope-ai/QwenPaw` 仓库序号。

---

## 1. 今日速览

- 项目维持高强度活跃：过去 24 小时 48 条 Issue 更新（新开/活跃 36、关闭 12）、48 条 PR 更新（待合并 33、合并/关闭 15），并发布 1 个正式版本 v2.3.1。
- 开发重心明显偏向**稳定性与跨平台兼容**：今日关闭/合并的 PR 集中在 Windows 路径与测试兼容、macOS 桌面端 PATH/图标、插件错误日志、安全审批与视频提供方错误恢复。
- 质量治理信号积极：v2.3.1 仅新增移动 Web App，无破坏性变更；同时有 15 条 Issue 关闭（含长期挂起的 macOS Whisper 问题 #6831、React 前端崩溃 #7888）。
- 风险点在于**基础设施类问题仍有积压**：工作区启动失败（#9215）、容器重建丢依赖（#9283）、备份静默成功（#9184）等属于数据/环境完整性问题，均仍为 OPEN 且无关联 fix PR。
- 路线图信号出现两个大型 PR：#9286（跨 Console/通道/后台任务的统一会话消息与执行控制，XXXL）与 #9171（通道配置重载作用域修复，XXXL），预示下一阶段将围绕"消息/执行控制平面"收敛。

---

## 2. 版本发布

### v2.3.1

- **新增：Mobile Web App**
  - 新增 [Mobile Web App](https://platform.agentscope.io/m)，可在**云端工作区与已连接的本地工作区之间切换**、继续历史对话、并在**手机浏览器中处理审批**。
  - 前置条件：本地工作区需要一台**在线且已连接到 Plat…（源数据在此处截断）** 的 host。
- **破坏性变更**：源数据中未列出任何破坏性变更项。
- **迁移注意事项**：无官方迁移说明（源数据未提供）。使用移动端访问本地工作区的用户需先确认本地 host 在线并已完成平台侧连接；该版本仅描述为"新增"，未涉及配置格式变更。

---

## 3. 项目进展（今日合并/关闭的重要 PR）

| PR | 内容 | 意义 |
|---|---|---|
| [#9190](https://github.com/agentscope-ai/QwenPaw/pull/9190) `fix(security)` size/M | 修复出站（outbound）shell 脚本审批 | 安全相关，直接关系 agent 执行外部脚本的授权链路 |
| [#9198](https://github.com/agentscope-ai/QwenPaw/pull/9198) `fix(agents)` size/M | 从视频不可用错误中恢复（对应 #9183，提供方 403 `video_not_available` 导致后续请求全部失败） | 解除"单一视频错误拖垮整段会话"的会话级故障 |
| [#9212](https://github.com/agentscope-ai/QwenPaw/pull/9212) `fix(desktop)` size/XS | 发现不在启动器 PATH 中的本地工具（Finder 启动缺 Homebrew → Whisper 误报 FFmpeg 缺失） | 关闭长期问题 [#6831](https://github.com/agentscope-ai/QwenPaw/issues/6831)，改善 macOS 本地语音可用性 |
| [#9189](https://github.com/agentscope-ai/QwenPaw/pull/9189) `fix(console)` size/XS | 上传附件返回标准 Windows 路径（`\\?\C:\…` 插值进预览 URL 失败，关闭 #8967 Bug 2） | 修复 Windows 粘贴图片预览 |
| [#9074](https://github.com/agentscope-ai/QwenPaw/pull/9074) `test(shell)` | Windows 集成测试改用原生命令（原 POSIX `printf`/`true` 在 PowerShell 下误判） | 提升 Windows 贡献者/CI 测试可信度 |
| [#9251](https://github.com/agentscope-ai/QwenPaw/pull/9251) / [#9252](https://github.com/agentscope-ai/QwenPaw/pull/9252) `fix(plugins)` | 明确测试宿主通道注入错误；为 RPC 通知处理器错误添加日志 | 可观测性增强，减少静默失败 |
| [#9264](https://github.com/agentscope-ai/QwenPaw/pull/9264) `fix(desktop)` | macOS 应用图标在 1024×1024 画布中居中于 832×832 区域（留 96 边距） | 视觉一致性，低风险 |

**进展评估**：今日合并/关闭的 15 条 PR 中，至少 7 条可直接在源数据中确认为缺陷修复或测试/可观测性改进，整体属于"修旧账、稳平台"的一日，未见新功能合入（v2.3.1 的移动 Web App 贡献了当日最大的产品增量）。值得注意的是，仍有一条待合并的版本号提升 PR [#9284](https://github.com/agentscope-ai/QwenPaw/pull/9284)（`bump the version to 2.3.2b1`），说明 2.3.2 预发布序列已启动。

---

## 4. 社区热点（按评论数）

1. **[#7888](https://github.com/agentscope-ai/QwenPaw/issues/7888) CLOSED · 5 评论** — 聊天页卡在 "Something went wrong"；浏览器 UI 层在 React 管理的文本节点外注入 `<font>` 包装，触发 `insertBefore NotFoundError`（React `commitPlacement`）。环境：2.2.1 自建 Docker、Edge 153 on Win10 22H2；影响 `/#/chat` 与 `/#/chat/<session-id>`。**已关闭，是今日评论最多、也是落地最久的阻塞性前端问题。**
2. **[#9236](https://github.com/agentscope-ai/QwenPaw/issues/9236) OPEN · 3 评论** — 期望离线 `image-edit` 插件（缩放/裁剪/旋转/转换/压缩），**不调用任何外部图像 API**。诉求指向隐私与离线可控。
3. **[#9215](https://github.com/agentscope-ai/QwenPaw/issues/9215) OPEN · 3 评论** — `transcript_catalog.db` 中一行孤儿记录（对应 `transcripts/<storage_id>.db` 已丢失）导致**整个工作区启动失败**，该 agent 所有请求返回 `sqlite3.OperationalError: unable to open database file`。失效放大效应显著。
4. **[#9172](https://github.com/agentscope-ai/QwenPaw/issues/9172) OPEN · 3 评论** — QQ 通道入站附件下载失败被**静默吞掉**：图片未落盘、会话出现空正文用户消息、`qwenpaw.log` 无任何 ERROR/WARNING，用户侧表现为"机器人装死不回"。
5. **[#9160](https://github.com/agentscope-ai/QwenPaw/issues/9160) OPEN · 3 评论** — Windows 版本识别逻辑：Win11 沿用 NT 10.0，需按 build 号（`build >= 22000`）区分代际。
6. **[#9253](https://github.com/agentscope-ai/QwenPaw/issues/9253) OPEN · 3 评论** — SiliconFlow 内置 provider 把 `api_key_prefix` 硬编码为 `sk-`，导致官方 `pk-` 开头的 key 在配置表单中被拒绝（2.3.1b2 Desktop / Win11）。

**诉求分析**：社区热度最高的话题分两类——(a) **前端/会话可见性故障**（崩溃、空消息、静默失败，用户无法自诊断）；(b) **密钥/提供方配置的表单级硬约束**（内置 provider 假设与实际厂商规则不符）。二者共同指向"失败必须显式暴露、配置不应替用户做不正确假设"。

---

## 5. Bug 与稳定性（按严重程度）

### 高：数据与环境完整性 / 全量失效

| 问题 | 状态 | Fix PR |
|---|---|---|
| [#9215](https://github.com/agentscope-ai/QwenPaw/issues/9215) 单行孤儿 transcript 记录导致**整个工作区**无法启动 | OPEN | 未见 |
| [#9283](https://github.com/agentscope-ai/QwenPaw/issues/9283) 容器重建后 `/app/venv` 回到镜像状态，**qwenpaw-creator 插件 pip 依赖被清空**，插件永久 `failed`（12-15 新开） | OPEN | 未见 |
| [#9184](https://github.com/agentscope-ai/QwenPaw/issues/9184) 备份 staging worker 写失败仍报成功，归档在源文件缺失情况下继续创建 | OPEN | 未见 |
| [#9156](https://github.com/agentscope-ai/QwenPaw/issues/9156) inbox 更新把"历史不可读"当作空，**可覆盖原有内容**；mark-read 亦吞掉读取错误 | OPEN | 未见 |

### 中：服务启动与协议层

- [#9220](https://github.com/agentscope-ai/QwenPaw/issues/9220) `app --port 0` 时 Uvicorn 已分配端口，但启动期的两个消费者仍保留 port 0，Relay 目标与通道 ingress 无宿主端口 — OPEN，无 fix PR。
- [#9219](https://github.com/agentscope-ai/QwenPaw/issues/9219) SDK 通道 WebSocket 升级返回 HTTP 500（worker 与 Uvicorn 同时提供 `Date`）；现有双工作区 SDK 通道测试在此失败 — OPEN，无 fix PR。
- [#9222](https://github.com/agentscope-ai/QwenPaw/issues/9222) CLI 内联 `qwenpaw chats create` 因发送空 chat ID 返回 HTTP 422；用 `-f` 指定 `id` 则正常 — OPEN，无 fix PR。
- [#9204](https://github.com/agentscope-ai/QwenPaw/issues/9204) 2.2.2-post1 Docker 部署（宿主 8088 穿透）**频繁提示控制台启动失败** — OPEN，无 fix PR。
- [#9234](https://github.com/agentscope-ai/QwenPaw/issues/9234) AI Code Review 在新 push 与 PR 关闭后**遗留旧审批为 pending**，约 30 天后触发失败通知 — OPEN，无 fix PR。

### 中：前端交互与通道

- [#9169](https://github.com/agentscope-ai/QwenPaw/issues/9169) 长会话历史重载后折叠 reasoning block，**转录区自行跳动**（无动画、无用户滚动；v2.3.1-beta.2，出现于 #8901 之后）— OPEN，无 fix PR（回归嫌疑）。
- [#9172](https://github.com/agentscope-ai/QwenPaw/issues/9172) QQ 通道 `/qq/` `media.py` 下载失败静默吞掉 → 空消息、无日志 — OPEN，无 fix PR。

### 低：平台兼容与开发体验

- [#9160](https://github.com/agentscope-ai/QwenPaw/issues/9160) Windows 版本检测（build 号判定）— OPEN，无 fix PR。
- [#9279](https://github.com/agentscope-ai/QwenPaw/issues/9279) `main` @ `daf4fbcc` 上 `pre-commit run --all-files` 失败，`src/qwenpaw/cli/shutdown_cmd.py` 存在 mypy arg-type 错误（**pre-existing，非近期 PR 引入**）— OPEN，无 fix PR。
- [#9178](https://github.com/agentscope-ai/QwenPaw/issues/9178) 两个 app 单测在 Windows 需符号链接权限，fixture 阶段 `WinError 1314` — OPEN，无 fix PR。

### 今日已解决

- [#7888](https://github.com/agentscope-ai/QwenPaw/issues/7888) 聊天页 React `commitPlacement` 崩溃 — CLOSED。
- [#6831](https://github.com/agentscope-ai/QwenPaw/issues/6831) macOS 本地 Whisper 报 ffmpeg disabled — CLOSED，由 [#9212](https://github.com/agentscope-ai/QwenPaw/pull/9212) 修复。
- [#9188](https://github.com/agentscope-ai/QwenPaw/issues/9188) repeat-until 调度拒绝"UTC deadline + 本地 start"组合 — CLOSED。
- 视频 `video_not_available` 会话级连锁失败 — 由 [#9198](https://github.com/agentscope-ai/QwenPaw/pull/9198)（CLOSED）处理。

**健康度判断**：今日报告的高危项全部为**无关联 fix PR 的 OPEN 状态**，其中 #9215 / #9283 / #9184 / #9156 四者共同模式是"局部失败被当成成功或空值处理"，属于同一类设计缺陷（错误未上抛、未降级隔离），建议合并成一条工程主题集中治理。

---

## 6. 功能请求与路线图信号

- **[#9236](https://github.com/agentscope-ai/QwenPaw/issues/9236) 离线 `image-edit` 插件**（resize / crop / rotate / convert / compress，零外部图像 API）— OPEN。**纳入可能性中等**：与项目"本地工作区 + 离线能力"定位一致，且组件声明涉及 Core/Backend（app、agents、config）；但需要插件作者，暂无对应 PR。
- **[#9195](https://github.com/agentscope-ai/QwenPaw/issues/9195) IterationGate 达到迭代上限时绕过最终总结**（2.3.1-beta.2，agentscope 2.0.10，`max_iters=100`）：达到上限后仅输出 gate 自身文本，缺少收尾总结 — OPEN。属 agent 循环控制的产品行为修正，**有明确技术入口，纳入概率较高**。
- **[#9284](https://github.com/agentscope-ai/QwenPaw/pull/9284) 版本号升至 2.3.2b1** — 2.3.2 预发布已在门口，上述修复（安全审批、视频恢复、macOS PATH、Windows 路径、通道/插件日志）**大概率随 2.3.2 系列下行**。
- **大型待合并 PR 释放的路线图信号**：
  - [#9286](https://github.com/agentscope-ai/QwenPaw/pull/9286) `feat(runtime)` size/XXXL（WIP）：统一 session messaging / steering / execution control，覆盖 Console、原生消息通道与后台任务——"agent 忙碌时新任务如何处理"将由单点决策。**这是下一阶段最重要的架构性方向**，WIP 状态需持续跟踪。
  - [#9171](https://github.com/agentscope-ai/QwenPaw/pull/9171) `fix(channels)` size/XXXL（Fixes #9099）：通道配置保存成功但运行中通道仍用旧配置；涉及运行期 SHA 校验放宽。
  - [#8921](https://github.com/agentscope-ai/QwenPaw/pull/8921) `feat(memory)` size/L：结构化 503 + 标签索引损坏说明与重建入口（Windows 下标签面板为空，#8863）。
- **尚无权能对应的需求**：QQ 等通道的入站附件失败需显式化与可诊断（#9172）；内置 provider 的 key 前缀规则应可配置（#9253）。

---

## 7. 用户反馈摘要

- **"静默失败"是最强烈的痛点**：#9172 用户明确抱怨 `qwenpaw.log` 中"没有任何相关 ERROR/WARNING —— 无从判断是权限、网络、代理还是载荷形状问题"，最终呈现为"机器人装死不回"。#9156 描述读失败被当空、#9184 描述写失败仍算成功，与之同源。用户要的不是更多日志量，而是**失败必须可归属、可定位、不可静默降级为成功**。
- **部署形态以 Docker/服务器 + 端口穿透为主**：#9204（把容器 2.2.2-post1 的 8088 穿透到宿主机后经常报"控制台启动失败"）、#7888（2.2.1 自建 Docker 镜像）、#9283（容器重建即丢插件依赖）都来自容器场景——**容器重建/镜像状态与运行期安装物之间的边界**是现实使用中的反复踩坑点。
- **桌面端（Windows/macOS）是第二主战场**：#6831（macOS Finder 启动缺 Homebrew PATH）、#9189/#9074（Windows 路径与 shell 差异）、#9160（Win11 版本识别）。平台差异造成的"环境看起来正常但功能静默不可用"直接挫败本地能力（Local Whisper 等）。
- **配置表单替用户做主引发硬阻塞**：#9253 中 SiliconFlow 以 `sk-` 无差别校验，直接让官方 `pk-` key 无法保存；用户提供的是厂商官方规则，反馈语气属"内置配置与真实厂商不符"。
- **贡献者侧的负面体验**：Windows 贡献者被 `WinError 1314`（#9178）挡在测试 fixture 之外；`main` 上 `pre-commit run --all-files` 直接退出 1（#9279，且确认是存量问题）。这类问题不直接影响终端用户，但抬高贡献门槛。
- **正面信号**：今日 12 条 Issue 关闭、15 条 PR 合并/关闭；长期挂起的 #6831、#7888 得以收口，说明维护者在处理"陈旧但真实"的桌面/前端问题，而非只做新功能。

---

## 8. 待处理积压（建议维护者关注）

- **[#7888](https://github.com/agentscope-ai/QwenPaw/issues/7888)**（创建 2026-09-19，今日关闭）— 从 9 月挂到 12 月的聊天页崩溃，评论 5 条，历时近三个月；同类问题的响应周期值得复盘。
- **[#6831](https://github.com/agentscope-ai/QwenPaw/issues/6831)**（创建 2026-08-08，今日关闭）— 4 个月的 macOS PATH 问题，最终由 [#9212](https://github.com/agentscope-ai/QwenPaw/pull/9212) 修复，修复面极小（size/XS），提示**低风险小修复可能存在发现/排期瓶颈**。
- **[#8921](https://github.com/agentscope-ai/QwenPaw/pull/8921)**（创建 2026-11-25，Under Review, size/L）— 记忆标签索引健康度与重建入口，已"Under Review"跨 20 天，是当前排队最久的 L 级功能 PR。
- **[#9052](https://github.com/agentscope-ai/QwenPaw/pull/9052)**（创建 2026-12-03，Under Review, size/L）— 跨 delta 分片的流式 tool call 恢复解析（`_parse_stream_response` 逐 delta 解析、无跨 delta 记忆）。该缺陷会使拆分的 `<tool_call>` **永远无法解析**，属流式路径的高影响问题，等待审查已 12 天。
- **[#9171](https://github.com/agentscope-ai/QwenPaw/pull/9171)**（创建 2026-12-09，OPEN, size/XXXL）— 修复 #9099"配置已保存但运行通道仍用旧配置"，体积 XXXL 且涉及运行期 SHA 校验，**审查成本高、搁置风险大**，且用户侧表现为"改了配置没生效"，建议尽早明确评审路径。
- **[#9204](https://github.com/agentscope-ai/QwenPaw/issues/9204)**（创建 2026-12-11，OPEN）— 控制台启动失败缺少维护者结论，而报错上下文（`capturedAt`/`page` 快照）已提供；容器 + 端口穿透是高频部署路径，建议给出明确诊断指引或复现说明。
- **[#9160](https://github.com/agentscope-ai/QwenPaw/issues/9160)**（创建 2026-12-09，OPEN）— Windows 版本检测的判定依据（NT 10.0 + build 号）已由报告者给出，属"结论明确、待实施"类型，适合指派给初次贡献者。
- **待合并总量**：33 条 PR 待合并 + 36 条新开/活跃 Issue，与今日 15 条合并/关闭形成约 2:1 的流入流出比；积压以 XXXL/L 级 PR（#9171、#9286、#8921、#9052）与四个高危完整性 Issue（#9215、#9283、#9184、#9156）为关键增量，建议优先在这两组上分配审查与 triage 资源。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

# ZeptoClaw 项目动态日报 — 2026-12-15

## 1. 今日速览

今日项目活跃度**偏低**，全部动态集中在依赖维护层面：过去 24 小时无 Issues 更新、无新版本发布，仅 2 条 PR 有动作（1 条新开、1 条关闭），且均为 dependabot[bot] 提交的 Rust 基础镜像版本升级。最具实质意义的动作是 PR #728 的关闭，以及同日新开的 PR #730 —— 后者将 Rust 镜像目标从 1.98 直接提升至 1.100，实际上覆盖了 #728 的 1.99 目标。项目代码与功能路线图层面今日无任何推进，Issue 区持续静默，整体健康度表现为“例行维护正常、社区互动停滞”。

## 2. 版本发布

今日无新版本发布（0 个 Release），此部分省略。

## 3. 项目进展

今日唯一的已关闭 PR 属于基础设施依赖维护，而非功能或缺陷修复：

- **PR #728 [CLOSED]** `fix(deps): bump rust from 1.98-slim-trixie to 1.99-slim-trixie`
  作者：dependabot[bot]｜创建：2026-11-24｜更新/关闭：2026-12-15
  链接：https://github.com/qhkm/zeptoclaw/pull/728

  **解读**：该 Dependabot 自动化 PR 在积压约三周后于今日关闭。结合同日新开的 #730 目标版本（1.100），#728 的关闭更可能是被更高版本的升级 PR 取代（supersede），而非合并落地。需维护者确认关闭原因（合并、取代或弃用）。

**项目向前推进程度评估**：Docker 构建环境中的 Rust 基础镜像版本得到跟进（86 天窗口内从 1.98 推进至目标 1.100），属于构建链安全与兼容性维护；功能、性能、Bug 修复维度今日推进量为 **0**。

## 4. 社区热点

今日两条 PR 均无评论、无点赞（评论数 `undefined`，👍 0），**不存在讨论热点**。唯一的“活跃”信号来自 PR #730 的存量覆盖关系：

- **PR #730 [OPEN]** `fix(deps): bump rust from 1.98-slim-trixie to 1.100-slim-trixie`
  作者：dependabot[bot]｜创建并更新：2026-12-15
  链接：https://github.com/qhkm/zeptoclaw/pull/730

  摘要显示其附带 Dependabot 兼容性评分徽章（兼容性数据在源数据中被截断，不构成结论依据）。

**诉求分析**：社区侧无实质诉求表达；该 PR 反映的是上游 Rust 官方镜像发布节奏对项目 CI/构建的持续驱动。建议维护者在 #730 中统一处理两个版本跨度（1.98 → 1.100），并核对 `slim-trixie` 变体是否仍然存在、是否有需要同步调整的 Dockerfile 指令。

## 5. Bug 与稳定性

今日无新增 Bug、崩溃或回归问题报告（Issues 0 条，PR 中亦无 `fix` 类缺陷修复）。**风险提示**（基于推断，非已报故障）：#730 跨越 1.98 → 1.100 两个次版本升级 Rust 基础镜像，可能引入工具链行为差异，需留意构建失败或缓存失效；PR #728 的关闭原因若不明确，存在误关有效依赖更新的可能，建议复核。

## 6. 功能请求与路线图信号

今日无任何用户提出的功能需求，Issue 区 0 条新增或活跃。**路线图信号：无**。唯一可提取的间接信号是：项目对上游依赖的跟进采用 Dependabot 自动化，但 PR 长期滞留（#728 积压 21 天）说明评审通道存在延迟，可能影响后续依赖更新的及时性。

## 7. 用户反馈摘要

今日无 Issue 评论数据，**无法提炼用户痛点、使用场景或满意度反馈**。需说明的是，连续静默既可能代表项目稳定性良好、用户无阻塞，也可能反映用户沟通渠道冷清，建议结合历史期数据判断。

## 8. 待处理积压

| 项目 | 状态 | 滞留时长 | 关注点 | 链接 |
|---|---|---|---|---|
| PR #730 `bump rust 1.98 → 1.100` | OPEN | 0 天（今日新开） | 需评审合并，建议与 #728 关闭原因一并确认 | https://github.com/qhkm/zeptoclaw/pull/730 |
| PR #728 `bump rust 1.98 → 1.99` | CLOSED | 积压 21 天后关闭 | 关闭原因未在数据中说明，建议标注为“被 #730 取代” | https://github.com/qhkm/zeptoclaw/pull/728 |

**给维护者的提醒**：

1. 确认 #728 是否为取代性关闭，并在 PR 中留下说明，避免后续审计困惑。
2. 优先评审合并 #730，防止 Rust 镜像再次出现版本落后。
3. Issue 区连续 0 条更新，建议关注是否有未处理的既有积压 Issue（本日报数据未覆盖更早历史，无法量化）。
4. 当前项目对外可见的活跃度几乎完全由机器人贡献，若希望吸引贡献者，可考虑整理 good-first-issue 或路线图说明。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报 · 2026-12-15

## 1. 今日速览

ZeroClaw 在 2026-12-15 保持高活跃度但以“积压消化”为主：过去 24 小时 25 条 Issue 更新（24 条新开/活跃、仅 1 条关闭）、50 条 PR 更新，但其中 45 条仍待合并，仅 5 条合并/关闭，合并吞吐明显低于新增量。当日无新版本发布，版本线停滞，而 CI/发布相关 Bug（#13332、#13333）指向发布流程本身的可靠性风险。讨论焦点从“大功能”转向**数据安全与一致性**：多条 S0 级内存数据丢失问题（#13377、#13308）及 SQLite/Markdown 后端行为偏差（#13395、#13390）集中在 memory 模块，同时配套修复 PR 已出现（#13399、#13310、#13393），说明维护者已识别该领域的系统性问题。整体健康度评估：**社区输入旺盛、响应及时，但合并吞吐与发布节奏偏紧，架构类 tracker（运行时拆 crate、Goal Mode）长期未落地。**

## 2. 版本发布

今日无新版本发布。

> 需注意：#13332 报告稳定发布流水线在产品说明输出缺失时可能发布“仅验证用途”的构建（该问题已在 2026-12-13 记录，今日仍有讨论），无版本发布可能与此类发布流程问题相关。

## 3. 项目进展

今日合并/关闭 5 条 PR，其中 2 条为系列变更的收尾关闭：

- **#11076 [CLOSED] `feat(tools): add agy_cli coding-CLI tool for Antigravity CLI`** — 新增 `agy_cli` 编码 CLI 工具，面向终端 Gemini 使用转向 Antigravity CLI（`agy`）的场景。[链接](https://github.com/zeroclaw-labs/zeroclaw/pull/11076)
- **#12229 [CLOSED] `docs(runtime): propose a holding-crate exception for agy_cli registration`** — 与上条配套的脚手架说明文档关闭。[链接](https://github.com/zeroclaw-labs/zeroclaw/pull/12229)
- **#12444 [CLOSED] `refactor(providers): centralize capability contracts and implementations`** — 将 ASR/TTS、embedding 与 System One 实现迁入 providers 并在 API crate 暴露契约，属于 provider 能力收敛栈的第一层。[链接](https://github.com/zeroclaw-labs/zeroclaw/pull/12444)
- **Issue #11620 [CLOSED] [Feature] ZeroCode 会话记录显示消息时间** — 该 enhancement 已关闭（是否有对应 PR 未在数据中体现）。[链接](https://github.com/zeroclaw-labs/zeroclaw/issues/11620)

**整体推进度**：以重构型变更为主（provider 契约集中化、工具接入），未见核心用户功能合入；45 条待合并 PR 中有多条 `size:XL` 大改动（#13084 持久会话、#12654 ACP 切换、#12844 web search Codex 后端），说明主干处于“大改动堆积、等待合并窗口”的状态。

## 4. 社区热点

讨论活跃度最高的条目：

| 排名 | 条目 | 评论 | 要点 |
|---|---|---|---|
| 1 | [#12697 Tracker: 将 `zeroclaw-runtime` 拆分为更小 crate](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) | 7 👍1 | 架构拆分 tracker，持续更新自 2026-11-23 |
| 2 | [#10884 Bug: 流式客户端硬编码 300s 空闲超时，`timeout_secs` 无法提高](https://github.com/zeroclaw-labs/zeroclaw/issues/10884) | 3 | OpenAI 兼容/Responses/Codex 流式客户端 `read_timeout` 与可配置超时不一致 |
| 3 | [#10341 Tracker: Goal Mode 实现路线图](https://github.com/zeroclaw-labs/zeroclaw/issues/10341) | 3 | 协调 #8303、#9702、#9703 已接受的 V1/V2 决策 |
| 4 | [#13361 `models refresh` 无法探测带自定义 uri 的 anthropic 族别名](https://github.com/zeroclaw-labs/zeroclaw/issues/13361) | 2 | key-prefix 守卫触发，回退到 api.anthropic.com |
| 5 | [#13377 Qdrant 内存更新先删旧再写新，写入失败即丢数据](https://github.com/zeroclaw-labs/zeroclaw/issues/13377) | 2 | S0 数据丢失 |
| 6 | [#13305 Forgejo 通道在 PR 评论中静默丢弃 mention](https://github.com/zeroclaw-labs/zeroclaw/issues/13305) | 2 | 默认 30s 轮询下 `mention_only` 场景失效 |

**诉求分析**：热点集中在**架构可维护性（拆分 crate、Goal Mode 路线图）与企业级可靠性（长时间首 token 的流式超时、自定义 provider 别名探测）**。前者从 8-11 月延续至今，讨论周期长，反映贡献者对代码体量与项目方向的持续关注；后者是 10 月至今仍未合入的高优先级用户路径问题，说明**“配置项存在但不生效”是用户摩擦的主要来源**。

## 5. Bug 与稳定性

按严重程度排列：

**S0 — 数据丢失 / 安全风险**
- [#13377 Qdrant 内存更新先删旧后写新，写入失败则丢失原笔记](https://github.com/zeroclaw-labs/zeroclaw/issues/13377) — 评论区活跃。**相关修复 PR：#13310（防止 SQLite 静默覆盖已替代内存）、#13393（允许在类别/命名空间上限下就地更新）已在 today 更新。**
- [#13308 `memory clear` 会删除另一 agent 同名的内存](https://github.com/zeroclaw-labs/zeroclaw/issues/13308) — SQLite 后端按 key 删除导致跨 agent 误删。**无直接修复 PR。**

**S1 — 工作流阻塞**
- [#13333 跨平台构建重试会拒绝成功兄弟目标的归档](https://github.com/zeroclaw-labs/zeroclaw/issues/13333) — 重试单个目标导致无关目标的本地插件检查失败。**无修复 PR。**

**S2 — 行为降级**
- [#10884 流式客户端 300s 空闲超时不可通过 `timeout_secs` 提高，慢首 token 回合以 “provider timed out” 终止](https://github.com/zeroclaw-labs/zeroclaw/issues/10884) — `status:in-progress`、`priority:p1`、`status:accepted`。**无对应 PR 出现。**
- [#13332 稳定发布在说明输出缺失时可能发布仅验证用途的版本](https://github.com/zeroclaw-labs/zeroclaw/issues/13332) — 引用 Release Stable 运行记录。**无修复 PR。**
- [#13305 Forgejo 通道静默丢弃 PR 评论 mentions](https://github.com/zeroclaw-labs/zeroclaw/issues/13305)。
- [#13395 通过 RPC 以带点号 session_id 存储的内存，SQLite 重开后按该 ID 查不到](https://github.com/zeroclaw-labs/zeroclaw/issues/13395)。**相关：#13399 `fix(memory): prevent reindex from restoring cleared SQLite memories`（今日新 PR）。**
- [#13390 Markdown 内存后端下 `memory list` 读取 `data_dir`，不显示 agent 工作区内容](https://github.com/zeroclaw-labs/zeroclaw/issues/13390)。
- [#12361 需要 `reasoning_content` 的 provider 多轮对话失败（如 Reflection AI / Beam）](https://github.com/zeroclaw-labs/zeroclaw/issues/12361) — `ChatMessage` 无该字段。
- [#12783 `PairingDialog` 仍限制 6 位，而 `PairingCodePolicy` 默认 32 位（#11648 后续）](https://github.com/zeroclaw-labs/zeroclaw/issues/12783)。

**安全相关修复等待合并**
- [#12937 `fix(security): prevent shell startup-file execution`](https://github.com/zeroclaw-labs/zeroclaw/pull/12937) — 以 `zsh -f -c` 调用，避免 agent 生成的命令读取 `$HOME/.zshenv` 等启动文件。`risk:high`，待合并。

**稳定性判断**：memory 子系统是今日风险集中区（6 条相关 Issue/PR），呈现“跨后端一致性缺陷 + 缺少原子写入语义”的共同根因。

## 6. 功能请求与路线图信号

今日新增/活跃的功能请求：

- **[#13383 新增 `@reboot` cron 任务类型](https://github.com/zeroclaw-labs/zeroclaw/issues/13383)** — 服务启动时一次性执行，作者指出其他 agent harness 已有该选项。轻量、易实现，具备进入下一版本的可能。
- **[#13397 为 Docker 运行时支持 Podman 启动器](https://github.com/zeroclaw-labs/zeroclaw/issues/13397)** — 允许 `runtime.kind = "docker"` 启动 Podman，含 opt-in 远程 daemon、pod 及 `/workspace` 存储卷，服务 rootless/远程容器主机。
- **[#13314 删除未被调用的 `load_skills_with_open_skills_settings` 包装函数](https://github.com/zeroclaw-labs/zeroclaw/issues/13314)**、**[#13321 删除 `SessionStore::insert_for_prompt`](https://github.com/zeroclaw-labs/zeroclaw/issues/13321)**、**[#13372 删除 `SessionStore::history_slice_from`](https://github.com/zeroclaw-labs/zeroclaw/issues/13372)** — 同一作者连续提交的死代码清理任务，与 #12697 运行时拆 crate 的架构收紧方向一致。

**已有 PR 供给、可能进入下一版本的能力**：
- 通道扩展：[#13398 WeChat iLink 可选原生文本格式化](https://github.com/zeroclaw-labs/zeroclaw/pull/13398)、[#12316 SimpleX 通道（消息/语音/加密通话）](https://github.com/zeroclaw-labs/zeroclaw/pull/12316)。
- 会话与传输层重构：[#13084 持久历史跨 CLI/RPC/ACP/gateway/channel 激活](https://github.com/zeroclaw-labs/zeroclaw/pull/13084)（size:XL）、[#12654 gateway 启动时切换到 `/acp` 并导入旧 `gw_*` 会话](https://github.com/zeroclaw-labs/zeroclaw/pull/12654)。
- 工具与记忆：[#12844 opt-in Codex 后端用于 web search](https://github.com/zeroclaw-labs/zeroclaw/pull/12844)（依赖 #13002 先合并）、[#13396 支持命名 OpenAI 兼容/自托管图像生成 provider](https://github.com/zeroclaw-labs/zeroclaw/pull/13396)、[#13369 新增 Hindsight 记忆后端（独立、定时留存）](https://github.com/zeroclaw-labs/zeroclaw/pull/13369)。

**信号判读**：memory 与 session 持久化是下一版本的主线（#13084、#13369、#13310/#13393/#13399），而 #13383、#13397 这类轻量运行时扩展尚未见到对应 PR，属于“可低成本吸纳”的候选。

## 7. 用户反馈摘要

- **“配置项存在但行为不符”是最大不满**：`timeout_secs` 无法覆盖 300s 硬编码超时（#10884）、`PairingCodePolicy` 默认 32 位但 UI 仍限制 6 位（#12783）——用户对文档/策略与实际行为不一致高度敏感。
- **多 agent 场景下的数据隔离成为真实痛点**：SQLite 后端允许两 agent 使用同一 key，`memory clear` 却按 key 删除（#13308）；Qdrant 更新非原子导致丢数据（#13377）；带点号 `session_id` 写入成功但读不回（#13395）。用户正在**在共享实例上运行多个 agent 并依赖 memory 作为持久状态**，这一使用模式对原子性和作用域隔离有硬性要求。
- **企业/自托管部署需求明确**：自定义 URI 的 anthropic 族别名探测失败（#13361，且该别名在其他路径可用）、Podman/rootless 主机无法使用容器运行时（#13397）、`models refresh` 误报 `auth/access — API key prefix mismatch`。
- **第三方 provider 兼容性摩擦**：Reflection AI / Beam 要求 assistant 历史带 `reasoning_content`，而 `ChatMessage` 无该字段致多轮失败（#12361）。
- **可验证的满意点**：#11620（ZeroCode 会话消息时间显示）作为 enhancement 被关闭，说明该诉求已被响应，属正向反馈。
- **通道侧负面反馈**：Forgejo 用户在 `mention_only` + PR 评论场景下被静默忽略（#13305），属“静默失败”——比报错更难排查。

## 8. 待处理积压

**长期未合入的高风险 PR**
- **[#11999 dependabot 组升级（9 项，含 codeql-action 4.38.0 → 4.39.5）](https://github.com/zeroclaw-labs/zeroclaw/pull/11999)** — 自 2026-10-23 创建，标注 `needs-maintainer-review`、`risk:high`，近 2 个月未合，AI/CI 依赖持续落后。
- **[#12937 shell 启动文件执行防护](https://github.com/zeroclaw-labs/zeroclaw/pull/12937)** — 自 2026-12-02，`risk:high` 安全修复，待合并；建议优先处理。
- **[#12316 SimpleX 通道](https://github.com/zeroclaw-labs/zeroclaw/pull/12316)**（2026-11-09）、**[#12654 ACP webchat 切换](https://github.com/zeroclaw-labs/zeroclaw/pull/12654)**（2026-11-22）、**[#12844 web search Codex 后端](https://github.com/zeroclaw-labs/zeroclaw/pull/12844)**（2026-11-30）——均为 `size:XL`/`risk:high`，其中 #12844 明确声明依赖 #13002 需先合并，存在合并顺序阻塞。

**长期未关闭的 tracker / 重要 Issue**
- **[#10341 Goal Mode 实现路线图](https://github.com/zeroclaw-labs/zeroclaw/issues/10341)** — 自 2026-08-25，`risk:high`，讨论仅 3 条，作为已接受 V1/V2 决策的协调入口却推进缓慢。
- **[#12707 Daemon 持有 OIDC refresh grant（ADR-017）](https://github.com/zeroclaw-labs/zeroclaw/issues/12707)** — 自 2026-11-25，`risk:high`，仅 1 条评论。
- **[#12697 `zeroclaw-runtime` 拆 crate tracker](https://github.com/zeroclaw-labs/zeroclaw/issues/12697)** — 评论最多（7 条），但无对应 PR 出现，需明确拆分顺序与模块归属决策。
- **[#10884 流式客户端超时](https://github.com/zeroclaw-labs/zeroclaw/issues/10884)** — `priority:p1`、`status:accepted`、`status:in-progress`，自 2026-09-15 至今无 PR，与“已接受 + 进行中”的状态标注不匹配，建议核查是否需重新分派。

**维护者关注建议**：(1) 清理 memory 数据一致性系列（#13308 无修复 PR，#13377/#13395/#13390 有部分覆盖）；(2) 解除 #13002 → #12844 的合并顺序阻塞；(3) 为 #11999 dependabot `risk:high` 给出明确裁决（合并或拆分）。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*