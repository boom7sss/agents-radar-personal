# OpenClaw 生态日报 2026-12-08

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-08 10:56 UTC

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

# OpenClaw 项目日报 · 2026-12-08

## 1. 今日速览

项目保持高强度迭代：过去 24 小时 Issues 更新 500 条（新开/活跃 285，关闭 215），PR 更新 500 条（待合并 247，已合并/关闭 253），并发布 3 个新版本（v2026.12.5 正式版 + 两个 beta）。今日主线仍集中在**会话可靠性与崩溃恢复**（官方 Highlights 与多条高优 PR 均指向此方向），同时 P0/P1 稳定性问题（SQLite WAL 损坏、内存占用、升级阻断）仍有一定积压。社区讨论集中在内存/资源约束、升级迁移失败、子代理消息投递三类长期痛点，维护者响应活跃但部分问题标签仍为 `needs-maintainer-review`。整体健康度：**活跃度高、发布节奏稳定，但稳定性债务（尤其 ARM64/小内存主机与升级路径）需持续关注。**

## 2. 版本发布

今日共 3 个版本：

**v2026.12.5（正式版）**
- **Gateway 证书续期不断连**：当替换证书链尚未生效、已过期或不适用于服务器认证时，Gateway 继续使用最后一份可用证书对外服务（#212733、#212837、#212941、#213287、#213851、#213953）。
- 破坏性变更/迁移注意事项：发布说明中未提及。
- 链接：[v2026.12.5](https://github.com/openclaw/openclaw/releases)

**v2026.12.6-beta.2**
- **重启后保持聊天连续**：保留已确认的后续消息与子代理结果，恢复的工作仍限定在原请求者的访问权限内（#211352、#212145、#212137；相关 #211337）。致谢 @daniel-lxs、@RomneyDa、@joshavant。
- 链接：[v2026.12.6-beta.2](https://github.com/openclaw/openclaw/releases)

**v2026.12.6-beta.3**
- **会话更可靠**：新云会话保留首个排队的 turn；请求者结束后的子等待保持关闭；大会话列表返回完整分页（#214186、#213880、#212095）。作者 @steipete，致谢 @daniel-lxs、@vincent。
- 链接：[v2026.12.6-beta.3](https://github.com/openclaw/openclaw/releases)

> 注意：两个 beta 均围绕会话一致性，属于渐进修复而非架构性变更；发布说明未声明破坏性变更。

## 3. 项目进展

今日展示的 PR 中无合并/关闭记录（仅 #215592 状态为 CLOSED），因此无法基于样本量化合并成果。但待合并队列（247 条）中有多条高价值 PR 接近可合入：

- **#215650（P1，data-loss 修复）**：修复 Git 升级在 Doctor 阶段卡住的问题，关闭 #215620，与 @daniel-lxs 共同署名。→ 直接改善升级路径体验。
- **#215700（P1）**：在老版本 Node 上保留更新恢复能力，关闭 #215667、#215668。→ 缓解升级自锁。
- **#214987（P2，agents）**：压缩重试后保留任务与已完成的工具结果，关闭 #214847。→ 提升长会话上下文完整性。
- **#215381（XL 重构）**：从 stock OpenClaw 中移除 Dreaming 背景综合/调度/命令与界面（保留普通记忆）。→ 显著瘦身，但标记 `merge-risk: 🚨 automation` 与 `compatibility`，需谨慎评估。
- **#215345（P1，security）**：用已有 GitHub Token 连接 My GitHub，从 #210138 拆分而来。
- **#215717**：删除已配对设备时同步吊销 bootstrap bearer token，修复设备可通过残留 token 重新配对的问题。
- **#215380**：Windows 重装时保留被禁用的 Gateway 计划任务。

**整体推进评估**：队列明显向"升级可靠性 + 会话/内存状态保持"收敛，说明团队正在为 12.6 稳定版清障。

## 4. 社区热点

按评论数排序的讨论焦点：

1. **#192547（32 条评论，P2，crash-loop）** 受限 ARM64 主机上的 Gateway 启动内存问题——在 1 GiB cgroup 下可就绪却在首次真实模型响应前 OOM。[链接](https://github.com/openclaw/openclaw/issues/192547)
2. **#207162（26 条，P0，data-loss / crash-loop）** Linux ext4 上 `openclaw.sqlite-wal` sidecar 的 inode 在活跃 Gateway 下被替换，导致 B-tree 损坏与 SIGKILL。[链接](https://github.com/openclaw/openclaw/issues/207162)
3. **#200224（20 条，P0，ux-release-blocker）** 2026.11.5 beta 拒绝已停用的 `agents.defaults.heartbeat`，但在稳定版上移除它又会重新启用心跳——升级陷入两难。[链接](https://github.com/openclaw/openclaw/issues/200224)
4. **#181432（18 条，P1）** Linux ARM64 上升级后基线 RSS 从约 300 MB 涨至 1.89 GB，并伴随 SQLite 事务超时。[链接](https://github.com/openclaw/openclaw/issues/181432)
5. **#155119（17 条，P2）** 子代理完成时最终回答因 retention 截断丢失，settle 事件重复，`deliveryStatus` 卡在 pending。[链接](https://github.com/openclaw/openclaw/issues/155119)

**诉求分析**：热点高度集中于**资源受限部署**与**状态/数据可靠性**。前者反映 OpenClaw 被大量用于自托管小主机；后者反映子代理与会话状态机制存在边界缺陷。这些都是"可用性"而非"功能"问题，对项目口碑影响最大。

## 5. Bug 与稳定性

按严重程度排列（是否已有 fix PR 依据现有标签/数据判断，未标注者视为未见）：

**P0**
- **#207162** — SQLite WAL inode 被替换导致 B-tree 损坏与 SIGKILL（data-loss、crash-loop）。标签含 `clawsweeper:no-new-fix-pr`，**暂无 fix PR**。[链接](https://github.com/openclaw/openclaw/issues/207162)
- **#200224** — heartbeat 配置升级阻断（ux-release-blocker）。**暂无 fix PR**。[链接](https://github.com/openclaw/openclaw/issues/200224)

**P1**
- **#181432** — ARM64 基线 RSS ~1.9 GB + SQLite 事务超时。**暂无 fix PR**。[链接](https://github.com/openclaw/openclaw/issues/181432)
- **#185111** — 大会话上下文读取先全量扫描 transcript，单次 19–25 秒。[链接](https://github.com/openclaw/openclaw/issues/185111)
- **#101793** — Signal 渠道同 turn 中工具调用前的文本被静默丢弃。[链接](https://github.com/openclaw/openclaw/issues/101793)
- **#196512** — Matrix E2EE 账户启动中重载/停止导致加密存储进入不安全状态。[链接](https://github.com/openclaw/openclaw/issues/196512)
- **#133296** — `secrets configure` 将共享 auth-profile 引用路由到 agent store（security）。[链接](https://github.com/openclaw/openclaw/issues/133296)
- **#159858** — 小主机上 11–12 个常驻 worker isolate 占用约 650 MB 堆，仅重启可释放。[链接](https://github.com/openclaw/openclaw/issues/159858)
- **#142116** — 重启恢复失败卡死 Telegram lane 入站（300s claim→adoption 停滞）。[链接](https://github.com/openclaw/openclaw/issues/142116)

**部分已有修复方向**
- 升级相关：#215650、#215700 待合并，对应升级卡死/恢复问题（#215620、#215667、#215668）。
- 会话上下文：#214987 修复压缩重试丢失工具结果。
- 子代理完成/背景任务相关：#190... 暂无；#215694（iOS 断连后重复后台刷新）待合并。

**值得注意的已关闭/回归项**：#211931（P0，Control UI 更新报 no-target）已关闭；#171831 报告 Windows 上 2026.10.2 相较 2026.9.4 启动 320s vs 55s 的性能回归，仍为 OPEN。

## 6. 功能请求与路线图信号

- **#138990** — 为前台 WebChat 长任务引入可强制的检查点与有界让步（silent-time / 工具调用预算后发布状态并让出）。标记 `needs-product-decision`，尚无对应 PR，短期入版概率低。
- **#209164** — 记忆溯源应隔离变更而非整文件剔除（当前一次 untrusted 写入会移除整个 `USER.md`/`MEMORY.md`）。涉及 `needs-security-review`，需产品+安全双重决策。
- **#141295** — 为中断/取消的 pending 输入增加 TTL 或手动清除，避免陈旧上下文污染模型。[链接](https://github.com/openclaw/openclaw/issues/141295)
- **#159858** — 允许空闲 worker isolate 主动释放内存（小主机优化），与今日内存类热点高度契合，具备进入路线图的现实需求。

**入版判断**：与已存在 PR 直接对应的（如升级恢复、压缩语义）更可能在 12.6 落地；产品决策类（#138990、#209164）预计需更长周期。今日 PR 队列未见针对 #138990 的检查点策略实现。

## 7. 用户反馈摘要

- **小内存/ARM64 是真实主战场**：用户反复报告在 1 GiB cgroup、无 swap 的 ARM64 主机上 Gateway OOM（#192547），以及 2026.9.4→2026.10.5 后 RSS 暴涨（#181432）。用户期待"能跑起来"而非更多功能。
- **升级路径脆弱**：从 Control UI 更新报 no-target（#211931，已关闭）到 Doctor 迁移读取 legacy session store 失败（#205202），再到 heartbeat 配置升级两难（#200224）。用户核心诉求是**升级可回退、可诊断**。
- **子代理与后台任务的"静默丢失"最伤信任**：最终回答被截断、`deliveryStatus` 卡 pending、请求者权限撤销后投递永久失败且不记录原因（#166964，已关闭）。用户多次强调"失败看起来像成功"。
- **大会话性能**：231,865 事件的 Telegram 会话每次快照读取 19–25 秒（#185111），以及 sqlite-vec KNN 重复计算距离（#182143），反映重度用户的长会话体验瓶颈。
- **满意度信号**：对官方以"会话可靠性"为主线发布（12.6 beta 系列）方向认可；对 Gateway 证书不断连（12.5）这类"无感修复"评价正面。

## 8. 待处理积压

以下 Issue/PR 长期未获明确 fix 或决策，建议维护者优先关注：

- **#207162（P0，2026-11-28 创建）** — SQLite WAL 损坏，10 天未出 fix PR，属数据安全级问题。[链接](https://github.com/openclaw/openclaw/issues/207162)
- **#181432（P1，2026-10-23）** — 内存回归，标记 stale 但影响面广。[链接](https://github.com/openclaw/openclaw/issues/181432)
- **#160494（P2，stale，2026-09-28）** — cron 会话轮换时 admission 拒绝且重试循环。报告者明确指出无法从安装中识别 admission guard，需维护者协助。[链接](https://github.com/openclaw/openclaw/issues/160494)
- **#142116（P1，stale，2026-09-08）** — Telegram lane 重启恢复卡死，已 3 个月无推进。[链接](https://github.com/openclaw/openclaw/issues/142116)
- **#138528（P2，stale，已关闭）** — 记录在案供回归跟踪：stuck-session watchdog 丢弃 `blocked_tool_call` 分类。
- **#215381（XL 重构，merge-risk: 🚨 automation / compatibility）** — Dreaming 移除类大改，虽为新 PR，但风险标签需维护者尽早定夺合入窗口，避免长期悬置。

**维护者提醒**：`clawsweeper:needs-maintainer-review` 标签在今日高频 Issue 中反复出现，说明分类已自动化但人工裁决成为瓶颈；建议对 P0/P1 队列设定明确的响应 SLA。

---
*数据来源：OpenClaw（github.com/openclaw/openclaw）GitHub 数据，统计截至 2026-12-08。所有链接均来自所提供材料。*

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向分析报告
**数据基准：2026-12-08（各项目当日 GitHub 活动）**

---

## 1. 生态全景

当前生态已从“功能军备竞赛”转入**可靠性与运维化阶段**：多个头部项目（OpenClaw、Hermes Agent、Moltis、ZeroClaw）当日工作重心是崩溃恢复、升级路径、上下文与内存治理，而非新能力铺开。第二个显著共性是**“静默失败”成为最集中的用户抱怨**——配置项写了不生效、消息投递失败无信号、操作显示成功但实际无效，在多项目反馈中被反复点名。存储与会话层正在经历架构性收敛（NanoBot 转向 SQLite-only、Hermes 讨论可插拔 SessionDB、ZeroClaw 重建上下文压缩体系），同时小型项目（PicoClaw、NanoClaw、IronClaw）暴露的存量缺陷提示生态尾部维护带宽严重不足。

---

## 2. 各项目活跃度对比

| 项目 | Issues 更新（新开/活跃·关闭） | PR 更新（待合并·合并/关闭） | Release | 健康度评估 |
|---|---|---|---|---|
| **OpenClaw** | 500（285·215） | 500（247·253） | 3 个（v2026.12.5 + 2 beta） | 高活跃、发布稳定；稳定性债（ARM64/小内存、升级路径）待偿 |
| **Hermes Agent** | 50（31·19） | 50（37·13） | 无 | 高活跃；canary 10 job 红灯，待合并占 74%，评审带宽为瓶颈 |
| **LobsterAI** | 0 | 21（1·20） | 无 | 高吞吐但 Issues 通道静默，社区反馈信号缺失 |
| **ZeroClaw** | 13（12·1） | 50（47·3） | 无 | 高活跃、合并吞吐低；47 条待合并积压，含 S1 阻断缺陷 |
| **CoPaw** | 30（22·8） | 47（34·13） | 无 | 高活跃；单日 6 条并发/取消类 bug 集中暴露+跟进修 |
| **NanoBot** | 4 | 19（5·14） | v0.5.0 | 良好；架构演进进入落地，需关注 0.5.1 破坏性迁移窗口 |
| **Moltis** | 21（0·21） | 15（0·15） | 无 | 维护侧高强度、社区侧低活跃；存量消化日，关闭质量存疑 |
| **NanoClaw** | 3（3·0） | 4（4·0） | 无 | 中低活跃；零合并产出，iMessage 链路成组问题有修复链但未落地 |
| **IronClaw** | 1（1·0） | 0 | 无 | 低活跃；零代码合入，单一安全边界 Bug 待定性 |
| **PicoClaw** | 1（0·1） | 6（2·4） | 无 | 低活跃；处置存量、少有增量，批量合并 PR 以关闭收场 |
| **NullClaw / TinyClaw / ZeptoClaw** | 无活动 | 无活动 | 无 | 静默 |

> 注：Hermes、ZeroClaw、CoPaw、NanoBot、NanoClaw、PicoClaw、IronClaw 的 PR 评论数在原始数据中为 `undefined`，未作互动量排序。

---

## 3. OpenClaw 在生态中的定位

**规模层面**：OpenClaw 是唯一单日 Issues/PR 更新均达 500 条量级的项目，其他项目最高为 Hermes/ZeroClaw 的 50 条，差距约一个数量级。它是生态的**事实参照系**——LobsterAI（#3330 直接对比压缩后 token 基线）、NanoBot、ZeroClaw 等项目在设计与成本讨论中都以 OpenClaw 为基准。

**优势**：
- **发布节奏最稳定**：当日 3 个版本（1 正式 + 2 beta），且 12.6 beta 系列以“会话可靠性”为明确主线，方向感清晰（#211352、#213880 等）。
- **修复纵深最大**：升级卡死、压缩重试丢工具结果等 P1 级问题均有署名 PR 接近合入（#215650、#215700、#214987）。
- **安全细节处理领先**：设备删除时同步吊销 bootstrap bearer token（#215717）等边界修复，其他项目少见同类。

**技术路线差异**：
- OpenClaw 走**单体高集成 + 快速迭代**路线，代价是稳定性债集中在资源受限部署（1 GiB cgroup OOM #192547、ARM64 RSS 300 MB→1.89 GB #181432）与升级自锁（heartbeat 配置两难 #200224）。
- 对比之下，NanoBot 选择**架构性收敛**（0.5.1 起 SQLite-only，停止扫描 JSONL），Hermes 在讨论**可插拔 SessionDB**（#23717），ZeroClaw 正**重建上下文压缩体系**（#10780 + PR #13123）。OpenClaw 则在既有架构上做渐进修复，未见对等的存储/会话层重构信号。
- 值得注意的是，OpenClaw 仍在做**减法**（#215381 移除 Dreaming 背景综合），说明大项目已开始清理历史功能带。

**判断**：OpenClaw 是生态中社区规模与服务面最广的项目，短期领先地位稳固；但其稳定性债与小内存部署体验，正是新项目（NanoBot、ZeroClaw 的上下文治理）试图切入的差异化空间。

---

## 4. 共同关注的技术方向

以下需求在**多个项目独立涌现**，是生态级共识信号：

**① 上下文压缩与 token 预算治理（最广泛）**
- OpenClaw：#214987 压缩重试后保留任务与工具结果
- ZeroClaw：#10780 恢复主动 token 预算压缩、#10114 工具结果硬截断 50K 与窗口脱节、PR #13123/13124/13125
- CoPaw：#9061 transcript store 使历史膨胀约 30 倍（203 MB→6.0 GB）
- LobsterAI：#3330 压缩后保留预算校准（DSH ~94.7K vs OpenClaw 43.5K–50.7K tokens）
- NanoBot：#7063/#7066 压缩失败与归档检查点、#7062 长会话 RSS 线性增长

**② “静默失败”与可观测性**
- Hermes #96715 config set 误报、#146059 env key 重存后仍被抑制、#127468 ESTOP 被多数派发路径忽略
- CoPaw #9107 希望有在线/下线提醒、#9113 CLI 参数被静默丢弃
- NanoClaw #2088 iMessage 出站静默失败、#4647 消息误发 SMS
- IronClaw #8175 shell 与 write_file 工作区边界不一致且文档缺位
- ZeroClaw #10781 惰性配置键写了不生效

**③ 会话/状态一致性与升级安全**
- OpenClaw：12.6 beta 全系列围绕重启后聊天连续、子代理结果保留
- Hermes #23717 提出“热更新死亡螺旋”（运行中升级导致会话状态问题）
- NanoBot #7053 message id 格式变更破坏存量 subagent 重载
- CoPaw #9135–#9140 六条并发取消路径 bug 同源

**④ 子代理/子智能体调度**
- OpenClaw #155119 子代理最终回答被 retention 截断、#214987 工具结果保留
- LobsterAI #3334 统一 DSH 子智能体委派
- Moltis #1277 `active_tools: []` 被视为空白名单、#949 sub-agent provider failover
- ZeroClaw #12409 子代理忽略调用方 `always_ask`

**⑤ 资源受限 / 非容器部署**
- OpenClaw #192547（1 GiB cgroup）、#159858（11–12 个 worker isolate 占 650 MB 堆）
- Moltis #815/#816/#818（Landlock FS 隔离、严格 allowlist）
- CoPaw #8359 容器内 Hub readiness 探测硬编码 127.0.0.1

**⑥ 思考等级 / 推理强度可配置**
- ZeroClaw #12054、PR #13124（thinking.auto）、#13125（reasoning effort 传给 OpenAI 风格 provider）
- Moltis #1286 DeepSeek-V4.1-Flash 未识别为推理模型、#1322 推理强度被当成独立模型

**⑦ 第三方 OpenAI 兼容 provider 生态**
- PicoClaw #3470 内置 `llmtr` provider
- CoPaw PR #9141 新增 Desearch 搜索 provider、PR #8974 补 `max_input_tokens`
- ZeroClaw #13134 自定义 provider 因缺 `index` 字段阻断

---

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构关键差异 |
|---|---|---|---|
| **OpenClaw** | 通用个人助手 + 多渠道路由，功能面最广 | 自托管重度用户、小主机部署者 | 单体高集成、快速迭代；证书续期不断连、Gateway 计划任务等运维细节成熟 |
| **Hermes Agent** | 多 IM 网关（QQ/DingTalk/Feishu/Discord/Teams）+ profile 隔离 + cron | 生产化部署、多平台运营者 | 讨论可插拔 SessionDB（PostgreSQL/MySQL），向“可运维性”倾斜；插件目录化扩展 |
| **LobsterAI** | 商业化产品 + 桌面形象 + 决策模型可插拔 | 付费/C 端用户（一分钱试用、积分） | 明确的商业化路径（Portal 订阅、积分体系）；桌面 companion、DSH 子智能体 |
| **ZeroClaw** | 上下文治理 + thinking level + A2A 协议 | 成本敏感、需精细 token 控制的开发者 | A2A 协议核心独立成 crate（#11712）；provider thinking level 贯通 |
| **Moltis** | 安全加固 + 沙箱 + 心跳调度 | 无容器/受限主机运维方、企业内网 | 单日安全 PR 占比近半；Landlock、restricted-host 沙箱、SSRF/XFF 防护 |
| **NanoBot** | 存储架构收敛 + ACP 本地驱动 | 重视架构整洁的开发者 | 0.5.1 起 SQLite-only（破坏性）；ACP 本地子进程驱动，无需网关 |
| **NanoClaw** | iMessage 本地后端 | macOS/Mac mini 用户 | 本地适配器（@spectrum-ts/imessage-local），出站权限/服务类型是核心难题 |
| **CoPaw** | 跨 IM 常驻 agent + 远程工具执行架构 | 企业版用户、飞书等 IM 重度用户 | 企业版能力上游化（#9143 Runtime 远程工具执行）；QwenPaw→CoPaw 品牌遗留 |
| **IronClaw** | 内置工具沙箱边界 | QA/安全关注者 | 本条数据仅见工具权限一致性议题，架构信息有限 |
| **PicoClaw** | 轻量 + provider 目录 + 本地化 | 嵌入式/低资源用户（Sipeed 系） | 走批量清理路线，功能增量少 |

**归纳**：生态已分化为三条路线——**广度集成型**（OpenClaw、Hermes：渠道多、功能全）、**架构收敛型**（NanoBot、ZeroClaw：存储/上下文重构为先）、**垂直场景型**（NanoClaw 的 iMessage、LobsterAI 的商业化、Moltis 的沙箱安全）。

---

## 6. 社区热度与成熟度

**第一层 · 快速迭代 + 大体量（OpenClaw）**
单日 500+ Issues/PR、3 个版本，是唯一具备“持续发版 + 大规模社区”双特征的项目。处于**边迭代边偿债**阶段。

**第二层 · 高活跃快速迭代（Hermes、CoPaw、ZeroClaw、LobsterAI、NanoBot）**
- Hermes/ZeroClaw/CoPaw：单日 30–50 条 PR 量级，但有明显**审阅瓶颈**（Hermes 待合并占 74%、ZeroClaw 积压 47 条、CoPaw 多条小 PR 挂起 12 天）。
- NanoBot：维护者单人高效合并（14 条/日），响应快但呈“打地鼠”式修复循环（#7062 直指 #7065/#7067 同一路径）。
- LobsterAI：20 条合并/关闭、零 Issue，是**发布前收敛**（release/2026.12.4），非社区驱动。

**第三层 · 质量巩固/存量消化（Moltis、NanoClaw）**
- Moltis：单日关闭 21 Issue/15 PR，但**关闭质量存疑**——#815/#816/#818 等 Feature 类关闭无可见实现 PR，用户易误读为“已实现”。
- NanoClaw：零合并产出，成组问题（iMessage 链）已有修复方案但卡在待合并（#4648 依赖 #4649 顺序）。

**第四层 · 低活跃 / 静默（PicoClaw、IronClaw、NullClaw、TinyClaw、ZeptoClaw）**
PicoClaw 呈“处置存量、少有增量”，且批量合并 PR（#1546、#1559）以关闭收场，原修复项去向不明；IronClaw 单日仅 1 条 Issue、零 PR；三个 Claw 项目完全静默。**尾部项目维护带宽是最薄弱的生态环节。**

---

## 7. 值得关注的趋势信号

**① “能跑起来”已压倒“功能更多”**
OpenClaw 用户明确期待在 1 GiB cgroup 上不 OOM 而非新功能（#192547、#181432）；Moltis 用户在容器外部署场景反复提安全隔离（#815/#816/#818）。**对开发者的含义：资源占用与启动可靠性是当前最强的用户留存变量，优先级应高于特性扩展。**

**② 配置项“写了但不生效”是信任头号杀手**
ZeroClaw #10780/#10781、Moltis #1205/#1223/#1279、Hermes #96715、CoPaw #9113 五项目独立出现同一模式。**含义：配置系统的“读—校验—实际调用”闭环必须可测、可断言，文档承诺需与实现强绑定。**

**③ 静默失败优于显性报错的旧设计观被彻底否定**
用户跨项目表达“宁可见错，不愿静默”（Hermes）、希望有在线/下线可见信号（CoPaw #9107）。**含义：Agent 类产品需要为“失败”设计一等公民 UI——投递状态、暂停语义、权限缺失都应显性暴露。**

**④ 升级/迁移是 beta 阶段的最大隐性成本**
NanoBot 0.5.1 起 SQLite-only（破坏性）、Hermes 的“热更新死亡螺旋”、CoPaw #9061 升级后 30 倍膨胀、OpenClaw heartbeat 升级两难（#200224）。**含义：数据格式与存储后端的变更必须配套迁移工具与回退路径，否则 beta 用户会因迁移成本流失。**

**⑤ 上下文治理正从“按条数”转向“按 token 预算”**
ZeroClaw 明确指出当前唯一主动裁剪基于消息条数、缺乏 token 预算驱动（#10780、#10114）；LobsterAI 以 OpenClaw 为基准精确对比压缩后 token（#3330）。**含义：token 预算驱动的压缩将成为下一轮竞争基线。**

**⑥ 模型能力识别需要摆脱硬编码启发式**
Moltis #1286/#1322（硬编码 model-ID 判断推理支持，新模型开箱即用差）、ZeroClaw #12054（需按 agent 选 reasoning 强度）。**含义：模型能力应走声明式/配置化而非硬编码，以跟上旗舰模型更新节奏。**

**⑦ AI 代报 Issue 成为常态，需配套治理**
NanoBot #7062/#7068 由自动化 agent 撰写并主动披露身份，#7068 被快速关闭、#7062 获 6 条评论。**含义：维护者需区分“高质量 AI 报障”与噪声，内容质量而非作者身份应成为接受标准。**

**⑧ 维护者带宽而非开发速度是生态主要瓶颈**
Hermes 待合并 74%、ZeroClaw 47 条积压（含 10 月创建的 risk:high PR #11712/#11990/#11999）、CoPaw 首次贡献者 PR #8961 挂起、OpenClaw `needs-maintainer-review` 高频出现。**含义：对项目决策者，建立 P0/P1 响应 SLA、对同源 Issue/PR 批量审阅、对长期 risk:high PR 定期分流，是当前投入产出比最高的治理动作。**

---

*说明：本报告严格基于所提供 2026-12-08 各项目 GitHub 动态材料；未提供评论正文、点赞明细的项目未作互动量推断；NullClaw、TinyClaw、ZeptoClaw 当日无活动，仅计入活跃度对比。*

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目日报 · 2026-12-08

## 1. 今日速览

项目今日处于高强度迭代期：24 小时内 PR 更新 19 条（14 条合并/关闭、5 条待合并），Issues 更新 4 条，并发布 v0.5.0。工作重心明显集中在两处——会话/存储性能与一致性（transcript 加载、压缩失败恢复、JSONL 退场），以及 WebUI 体验打磨。维护者 chengyongru 单日撑起绝大多数合并 PR，响应速度快，但修复与回归呈"打地鼠"式循环（#7062 直指 #7065/#7067 同一 transcript 路径）。整体健康度良好，架构演进（SQLite-only、ACP 本地驱动）已进入落地阶段，需关注 0.5.1 的破坏性迁移窗口。

## 2. 版本发布

**v0.5.0 — "Brand New Day"**（发布说明：https://github.com/HKUDS/nanobot/releases/tag/v0.5.0）

- 主题围绕**多会话并行**：可在 Chats 中同时推进评审与发布规划两条对话，互不迁移。
- README 已同步更新版本号与发布链接（PR #7059: https://github.com/HKUDS/nanobot/pull/7059）。
- **迁移注意**：PR #7052（https://github.com/HKUDS/nanobot/pull/7052）注明 0.5.0 恢复了 #6573 引入的历史与代理迁移；**自 0.5.1 起模型与 WebUI 会话仅使用 SQLite**，启动时不再扫描、移动或删除 JSONL 历史。该 PR 标注为破坏性变更（`refactor(storage)!`），计划用户应提前确认数据路径。

## 3. 项目进展

今日合并/关闭的重要 PR：

- **#7050 ACP 本地驱动**（https://github.com/HKUDS/nanobot/pull/7050）：本地 ACP 客户端可通过 `nanobot acp --workspace <project>` 以子进程方式发起会话、流式接收回答与工具状态、中途取消并续接，无需网关或网络监听。这是对外集成的结构性扩展。
- **#7044 持久化会话全文搜索**（https://github.com/HKUDS/nanobot/pull/7044）：Ctrl+K 现在能检索已保存但未打开的会话中的原文并跳转到匹配消息，修复了重载后旧回答"搜不到"的缺口。
- **#7063 记忆归档长度截断恢复**（https://github.com/HKUDS/nanobot/pull/7063，p1）：修复推理模型在 compaction 时收到 `finish_reason="length"` 导致归档检查点损坏的问题。
- **#7066 压缩进度保留**（https://github.com/HKUDS/nanobot/pull/7066，仍 OPEN）：解决"压缩报告成功、后续归档失败、续聊重放已摘要历史"以及运行结束后编辑仍报 busy 的问题。
- **#7069 转写默认模型迁移**（https://github.com/HKUDS/nanobot/pull/7069）：OpenAI 转写默认由 `whisper-1` 改为 `gpt-transcribe`。
- **#7065 / #7067 WebUI 与性能细节**（https://github.com/HKUDS/nanobot/pull/7065、https://github.com/HKUDS/nanobot/pull/7067）：停止回答时显示"Response stopped"分隔线；排队轮次不再重复生成四份完整 transcript 草稿。
- **#7060 贡献者墙更新**（https://github.com/HKUDS/nanobot/pull/7060）：独立账号由 392 增至 481，新增 43 位贡献者、47 位 co-author。

整体看，项目在"会话层可靠性 + 存储架构收敛 + 外部集成"三条线上同步推进。

## 4. 社区热点

- **#7062 [OPEN] perf(session): 长会话加载物化完整 transcript**（https://github.com/HKUDS/nanobot/issues/7062）——6 条评论，今日讨论最热。指出网关 RSS 随历史长度增长而非缓存条目数增长。值得注意的是该报告由 AI 助手代运营者提交并主动声明身份，也折射出 AI 辅助报障正在成为常态。
- **#7058 [OPEN] exec 默认等待时间可配置**（https://github.com/HKUDS/nanobot/issues/7058）——1 条评论。用户认可 #6385 引入的 1000ms 上限设计动机，但希望 `yield_time_ms` 默认值可配置，属于"理解设计但需要旋钮"的典型诉求。
- **#5234 [OPEN] mst-python 元搜索 provider**（https://github.com/HKUDS/nanobot/pull/5234）——自 2026-08-03 起挂起至今仍 OPEN，是当前积压最久的活跃 PR。

## 5. Bug 与稳定性

按严重程度排列：

1. **P1 · 长度截断导致归档检查点丢失**——PR #7063 已合并修复；后续 #7064（https://github.com/HKUDS/nanobot/pull/7064，OPEN，p1）继续加固 `AgentRunner.run` 在 reasoning 耗尽与工具调用截断下的四种失败模式，**尚无合并**。
2. **回归 · 整数 message id 破坏 subagent 重载**——#7053（https://github.com/HKUDS/nanobot/issues/7053，OPEN）。#6882 让 Telegram 改为文本 id，但核心 `agent/loop.py#L706` 仍原样透传 `message_id`，导致 #6882 之前保存的 NapCat 与 cron 任务加载失败。**暂无 fix PR**。
3. **性能 · 长会话 RSS 随历史线性增长**——#7062（OPEN），与 #7067 同属 transcript 路径，但 #7067 只消除了重复草稿，未解决内存随历史规模扩张的根本问题。**无专门 fix PR**。
4. **兼容性 · `whisper-1` 将于 2027-02-26 下线**——#7068（已 CLOSED），已由 PR #7069 改为默认 `gpt-transcribe` 闭环。
5. **WebUI · 压缩后上下文估算未刷新**——#7056 已关闭修复（https://github.com/HKUDS/nanobot/pull/7056）。

## 6. 功能请求与路线图信号

- **exec 等待时间可配置**（#7058）：改动面小、指向明确，且有既有配置体系可挂载，**较可能进入下一版本**；目前尚无对应 PR。
- **subagent 重载兼容**（#7053）：本质是数据迁移/向后兼容问题，与 #7052 的存储重构方向一致，宜与 0.5.1 迁移窗口一并处理。
- **元搜索 provider**（#5234）：功能完整但积压近四个月，反映 provider 扩展的评审带宽有限。
- **WebUI 分组与筛选工具栏**（#7061，已关闭）：WebUI 正在向 Linear 式信息密度演进，与 #7044、#7056 构成同一波体验升级。

## 7. 用户反馈摘要

- **性能感知真实**：长会话用户直接以 RSS 指标报障，说明重度长期使用场景已出现，会话内存模型需要重新设计，而非逐点修补。
- **对设计决策有理解力**：#7058 用户明确认可 exec 不应卡死在永不结束的工具调用中，诉求是"可配置"而非"回退"，是高质量反馈。
- **AI 代报 Issue 的双向张力**：#7062 与 #7068 均由自动化 agent 撰写并主动披露。#7068 已被关闭，说明此类报告可能被快速处理；#7062 获得 6 条评论，说明内容质量仍是接受度的关键。
- **升级摩擦**：#7053 暴露版本间数据格式变更（#6882）对存量用户的割裂，提示需要更明确的迁移说明。

## 8. 待处理积压

- **#5234 mst-python 元搜索 provider**（https://github.com/HKUDS/nanobot/pull/5234）：2026-08-03 创建，标记 p1、含测试，已积压约四个月，建议明确取舍或拆分合入。
- **#6714 WebUI 从 Overview 续接渠道会话**（https://github.com/HKUDS/nanobot/pull/6714）：2026-11-18 创建，关联 NAN-463，跨越三个版本仍未合并，与 #7050 ACP 方向相关，值得同步评估。
- **#7053 整数 message id 回归**（https://github.com/HKUDS/nanobot/issues/7053）：为 #6879 的 follow-up，存量数据受影响且暂无 fix PR，建议优先排期。

---
*说明：PR 评论数字段在原始数据中均显示为 undefined，故未作评论量排序依据；日报仅基于所给数据，未补充外部信息。*

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目日报 · 2026-12-08

## 1. 今日速览

项目今日维持高强度活跃：24 小时内 50 条 Issue 更新（新开/活跃 31、关闭 19）、50 条 PR 更新（待合并 37、合并/关闭 13），无新版本发布。当前最紧迫信号是 canary 发布流水线告警（Issue #163973，10 个失败 job、46 条评论），说明主干稳定性正处于被持续追踪状态。合并侧以修复类 PR 为主（凭据抑制、SSE 错误识别、Discord 状态刷新、Windows kanban 死锁），功能推进节奏相对保守。在 50 条 PR 中待合并占 74%，评审队列压力偏高，叠加多个长期未决的 RFC/架构类 Issue，需关注维护者带宽分配。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日合并/关闭的 13 条 PR 以稳定性与细节修复为主：

- **#157529**（已关闭）修复 `/steer` 在轮次首次 API 调用时被注入到上一轮工具行的问题 — https://github.com/NousResearch/hermes-agent/pull/157529
- **#26859**（已关闭）修复 gateway/Discord 运行时状态徽章在重连与重启后失真 — https://github.com/NousResearch/hermes-agent/pull/26859
- **#139881**（已关闭）在 HTTP-200 SSE 响应内识别被撤销的 OAuth access token 并走认证恢复/回落路径，涉及 Anthropic provider — https://github.com/NousResearch/hermes-agent/pull/139881
- **#144287**（已关闭）修复 Windows 原生导入导致 kanban worker 控制帧读取死锁（原报告称 Windows 看板所有卡片均静默失败并泄漏进程） — https://github.com/NousResearch/hermes-agent/pull/144287
- **#152590**、**#146961**（已关闭）cron 任务级模型/供应商钉选、`channel_overrides` 按渠道配置 `fallback_providers` — https://github.com/NousResearch/hermes-agent/pull/152590 · https://github.com/NousResearch/hermes-agent/pull/146961
- **#164648**（已关闭）插件目录 `hermes-lang-no` 由 0.1.0 升至 0.3.0 — https://github.com/NousResearch/hermes-agent/pull/164648

整体看，今日进展集中在"修漏补缺"而非新能力铺开；平台适配层（Discord、DingTalk、Feishu、QQ Bot）的关闭类 Issue 也较多，说明多平台桥接的存量缺陷在系统性收敛。

## 4. 社区热点

- **#163973 [OPEN] Canary 构建红灯**（46 条评论，10 个失败 job，comp/desktop、area/install-update，标记 install-e2e-red）— 由机器人自动重写维护，热度来自持续失败而非人工讨论。反映桌面端安装/升级端到端链路是当前最脆弱环节。 https://github.com/NousResearch/hermes-agent/issues/163973
- **#23717 [OPEN] RFC：可插拔 SessionDB Provider（PostgreSQL、MySQL 及更多）**（30 条评论，11 👍，标记 needs-decision 与兼容性/会话状态风险）— 提出"热更新死亡螺旋"（运行中同时 `git pull`/升级导致会话状态问题），是今日社区认可度最高的架构议题。 https://github.com/NousResearch/hermes-agent/issues/23717
- **#155595 [OPEN] Profile 创建与生命周期追踪**（24 条评论）— 汇总式 tracker，覆盖 gateway 归属/恢复、共享凭据下发、模型继承、克隆安全、Honcho 抽离等。 https://github.com/NousResearch/hermes-agent/issues/155595
- **#163051 [OPEN] 桌面端改版回归追踪**（6 条评论）— 针对 #152168 合并（2026-12-02）后新界面成为默认所引入的 bug/UX 问题。 https://github.com/NousResearch/hermes-agent/issues/163051

诉求分析：社区关注点已从"加功能"转向**可运维性与状态一致性**——数据库后端可插拔、升级期间会话安全、profile 生命周期治理，均指向生产化部署场景。

## 5. Bug 与稳定性

按严重程度排列：

| 级别 | Issue | 状态 | 是否有 fix PR |
|---|---|---|---|
| P2 / CI 红灯 | #163973 Canary 发布 10 个 job 失败 | OPEN | 未在数据中体现 |
| P2 / 回归 | #163051 桌面改版后 bug 与 UX 回归追踪 | OPEN | 未在数据中体现 |
| P3 / 行为缺陷 | #127468 `hermes pause` 不停派发：6 个 `dispatch_once` 调用方中 5 个忽略 ESTOP 哨兵 | OPEN | 无 |
| P2 | #157341 cron worker 遇单次 gateway WS 瞬时失败即退出并留下未验证准入的暂停任务 | OPEN | 无 |
| P2 / 兼容性 | #96715 `hermes config set` 对 242 条运行时读取路径误报"未识别配置键"（校验器仅遍历 DEFAULT_CONFIG） | OPEN | 无 |
| P2 | #144616 Nix 构建版本报 0.0.0，导致 homeassistant 插件因版本门槛被跳过（3 👍） | OPEN | 无 |
| P3 | #109664 provider 在 `reasoning_content` 与 `content` 返回相同文本时被当作有效最终答案流式输出并持久化 | OPEN | 无 |
| P2 | #146059 重新保存已删除的编号 env key（`<VAR>_2`）后仍被抑制，密钥静默不生效 | OPEN | **有：#166119**（今日提交） https://github.com/NousResearch/hermes-agent/pull/166119 |
| P3 | #144701 `session.control.read` 可能因同一 WebSocket 上的慢请求排队而错过 30 秒超时 | OPEN | **有：#144701 自身即修复 PR，待合并** |
| 已修复 | #19821 QQ Bot WS 僵尸连接（挂死 18+ 小时）、#144992 DingTalk 无超时同步握手引发 watchdog 重启风暴、#78597 DingTalk 导入竞态、#160384 Feishu 卡片按钮丢失、#118061 桌面侧栏"session not found" | CLOSED | 已随关闭处理 |

注意：**#127468（pause 不生效）** 与 **#157341（cron 失败即暂停）** 均直接影响"让 Agent 停下来"这一安全语义，虽为 P3/P2，实际风险应上调评估。

## 6. 功能请求与路线图信号

- **SessionDB 可插拔（#23717）**：30 条评论、11 👍、标记 needs-decision，且触达会话状态与兼容性风险。虽为架构级改动，社区共识度高，是最可能被纳入中长期路线图的议题。
- **`browser_vault_*` 支持 1Password 信用卡（#122547）**：工具描述已宣称支持支付卡，但实际无法列出，属"承诺与实现不一致"，修复成本低，纳入可能性较高。 https://github.com/NousResearch/hermes-agent/issues/122547
- **插件生态扩展**：今日多条 catalog PR——AIMLAPI 1.1.1（#166123）、EXAONE 0.2.0（#166120）、Gadget 0.7.0（#166100）、AIVideoWatch 新增（#165087）。社区正以"插件目录比版本号"的方式低摩擦贡献，维护者应关注评审吞吐。 https://github.com/NousResearch/hermes-agent/pull/166100
- **cron 任务级模型钉选（#152590）与按渠道 fallback（#146961）已关闭合并**，说明"成本可控的按会话/按任务模型路由"方向已落地，可作为下一版本的用户可见卖点。

## 7. 用户反馈摘要

- **升级与安装是最大痛点**：Nix 用户因版本被识别为 0.0.0 而反复无法加载插件（#144616）；canary 安装 E2E 连续红灯（#163973）。用户在多环境下（Nix、macOS、Windows）都遇到了分发层的版本/构建一致性问题。
- **静默失败最招致不满**：多条 Issue 的共同模式是"操作显示成功但实际无效"——config set 误报未识别（#96715）、env key 重存后仍被抑制（#146059）、Teams 会议流水线写入 Notion/Linear 显示成功但无写入（#126446）、kanban 卡片静默失败。用户明确表达了"宁可见错，不愿静默"的期望。
- **"停止"与"暂停"的语义受质疑**：ESTOP 哨兵被多数派发路径忽略（#127468），对在意可控性的自动化用户是信任级问题。
- **使用场景画像**：多 IM 平台接入（QQ、DingTalk、Feishu、Discord、Teams）、个人 profile 隔离、cron 定时任务、浏览器自动化与支付填单，体现"个人 AI 助手 + 多端网关"的核心定位。
- 正面信号：桌面端 UI 改版虽带来回归，但社区仍积极提交主题恢复（#160350 One Dark Pro）等体验向 PR，说明仍有用户愿意为前端投入。

## 8. 待处理积压

长期未响应、但具高影响力的条目：

- **#23717**（创建 2026-05-11，已 7 个月，30 评论，11 👍，needs-decision）— 长期挂起，社区已投入大量讨论，建议明确裁决或拆分阶段落地。 https://github.com/NousResearch/hermes-agent/issues/23717
- **#127468**（创建 2026-09-29，8 评论，无 fix PR）— ESTOP 语义缺陷悬置约 2 个月。 https://github.com/NousResearch/hermes-agent/issues/127468
- **#96715**（创建 2026-08-27，7 评论）— 配置校验器覆盖面问题，影响面达 242 条运行时路径。 https://github.com/NousResearch/hermes-agent/issues/96715
- **#144616**（创建 2026-10-25，3 👍）— Nix 用户被长期阻断。 https://github.com/NousResearch/hermes-agent/issues/144616
- **#122547**（创建 2026-09-25，needs-decision）— 支付卡支持待决策，涉及安全边界 sweeper 标记。 https://github.com/NousResearch/hermes-agent/issues/122547
- **#158706 [OPEN]**（创建 2026-11-21）— 与已关闭的 #157529 描述同一 `/steer` 缺陷的修复 PR，疑似重复，建议尽快判重并关闭以减轻待合并队列。 https://github.com/NousResearch/hermes-agent/pull/158706

**健康度提示**：待合并 PR 占今日 PR 更新 74%，叠加多条 needs-decision 议题与 7 个月未决 RFC，评审带宽而非开发速度是当前主要瓶颈。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目日报（2026-12-08）

## 1. 今日速览

过去 24 小时项目无新版本发布，活跃度偏低：Issues 仅 1 条关闭（0 条新开/活跃），PR 更新 6 条（2 条待合并，4 条已合并/关闭）。值得注意的是，今日所有更新的 Issues 和 PR 均带有 `[stale]` 标记或为积压已久的合并清理（部分 PR 创建于 2026-03/04/05 月），说明维护者正在处理历史遗留队列，而非推进新功能。两条待合并 PR 均处于 stale 状态，存在维护响应滞后的信号。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日关闭/合并的 4 条 PR 主要为积压清理，而非新功能推进：

- **#1546 [CLOSED]** fix: merge PR #1480 #1479 #1478 #1473 #1467 — 批量合并 5 个修复 PR，由 xuwei-xy 提交（创建于 2026-03-14）。[链接](https://github.com/sipeed/picoclaw/pull/1546)
- **#1559 [CLOSED]** fix: merge PR #1327 #1319 #1318 #1313 — 批量合并 4 个修复 PR，同一作者（创建于 2026-03-14）。[链接](https://github.com/sipeed/picoclaw/pull/1559)
- **#2810 [CLOSED]** Sync with upstream/main（约 1095 个 commit）+ 前向移植 magicform 定制提交，来自 nuestraai（创建于 2026-05-07）。[链接](https://github.com/sipeed/picoclaw/pull/2810)
- **#2379 [CLOSED]** Feature/telegram codex orchestrator，作者 Skezza（创建于 2026-04-06）。[链接](https://github.com/sipeed/picoclaw/pull/2379)

整体判断：今日项目在“清理技术债务”方向上有推进，但主线功能没有可见增量；批量合并类 PR 的关闭（而非合并）也意味着这些修复并未真正进入代码库，实际前进幅度有限。

## 4. 社区热点

今日无高讨论度条目：

- 评论最多的是 Issue **#3470**（3 条评论），其余 PR 评论数未提供。
- 所有条目 👍 反应均为 0。

Issue #3470（见下节）是唯一有实质性用户讨论的条目，反映的是模型接入生态的扩展诉求。

## 5. Bug 与稳定性

今日关闭的 PR #3482 涉及两类稳定性问题（该 PR 状态为待合并，尚未修复上线）：

- **PR #3482 [OPEN] [stale]** fix(telegram): stop orphaned feedback and honor flood cooldowns — 修复两个 Telegram 相关问题：①已完成轮次的工具反馈动画仍持续编辑 Telegram 消息（孤立反馈）；②独立的发送方忽略 Telegram 的 flood-control 截止时间。摘要提到“已完成的定时轮次”复发场景。**已有 fix PR，但尚未合并**。[链接](https://github.com/sipeed/picoclaw/pull/3482)

严重程度：中等（涉及 Telegram 渠道的用户可见异常与限流遵从），无崩溃类报告。

## 6. 功能请求与路线图信号

- **Issue #3470 [CLOSED] [stale] [Feature] Add LLMTR as an OpenAI-compatible provider**：用户请求在模型目录中内置名为 `llmtr` 的 provider，接入 https://llmtr.com/v1 这一 OpenAI 兼容网关（一个 key 访问其目录内模型）。作者 knowhycodata，创建于 2026-11-14，已因 stale 关闭。该诉求与 PicoClaw 现有“OpenAI 兼容 provider 目录”机制高度契合，属于低实现成本的接入类需求；但已被 stale 关闭，短期内纳入下一版本的可能性不高。[链接](https://github.com/sipeed/picoclaw/issues/3470)

- **PR #3478 [OPEN] [stale]** fix(i18n): 将巴西葡萄牙语 Web UI 中 OpenAI 登录相关的设备码标签统一为 “código do dispositivo”，修复 4 处部分或全部为英文的文案（含操作与对话框标签）。属本地化完善，非功能变更。[链接](https://github.com/sipeed/picoclaw/pull/3478)

## 7. 用户反馈摘要

基于现有材料可提炼的有限信号：

- **使用场景**：用户希望以更低的接入成本使用第三方 OpenAI 兼容网关（#3470），说明存在“自定义/聚合模型网关”类需求，且用户倾向“内置命名 provider”而非手动配置。用户提到“I can already...”的表述暗示其已能通过现有方式接入，期望的是产品化内置体验。
- **本地化痛点**：巴西葡语用户在 Web UI 登录流程中遇到英文/葡语混杂的标签（#3478）。
- **渠道稳定性**：Telegram 渠道存在消息重复编辑与限流未遵从问题（#3482）。

满意度方面，材料中无正面反馈数据可引用，不做推断。

## 8. 待处理积压

以下条目均为 `[stale]` 且仍处于待处理状态，建议维护者优先关注：

- **PR #3482 [OPEN] [stale]**（创建于 2026-11-30，约 8 天未合并）：Telegram 渠道 bug 修复，涉及用户可见异常。[链接](https://github.com/sipeed/picoclaw/pull/3482)
- **PR #3478 [OPEN] [stale]**（创建于 2026-11-29）：i18n 修复，改动小、风险低。[链接](https://github.com/sipeed/picoclaw/pull/3478)
- **Issue #3470 [CLOSED] [stale]**：可考虑重新开启并作为“provider 目录扩展”模板处理，成本低、用户诉求明确。[链接](https://github.com/sipeed/picoclaw/issues/3470)

另需注意：#1546、#1559 这类“批量合并他人 PR”的做法最终以关闭（而非合并）收场，若原修复 PR #1480/#1479/#1478/#1473/#1467/#1327/#1319/#1318/#1313 仍未合入，相关修复可能仍处于悬空状态，建议维护者核查。

---

**项目健康度小结**：今日数据呈现“处置存量、少有增量”的状态，活跃度低；无新版本、无热门讨论、无正面反馈数据。建议关注两条 stale 待合并 PR 的落地，以及对批量合并类 PR 关闭后原修复项去向的追溯。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目日报 · 2026-12-08

## 1. 今日速览

过去 24 小时项目保持中低强度活跃：3 条 Issue 有更新（全部仍处于开启状态，0 条关闭），4 条 PR 有更新（全部待合并，0 条合并/关闭），无新版本发布。今日活跃度几乎全部集中在 **iMessage 本地后端** 这条线上——1 条相关 Issue 新开、1 条相关 Issue 被推进、3 条相关 PR 同日更新，显示出该模块存在成组的稳定性问题，并已有配套修复方案正在推进。另有一条独立的功能缺口（OneCLI 网关版本固定）与一条机器人自动生成的镜像刷新 PR。整体看，项目今日没有合并产出，健康度信号偏中性，但问题定位较清晰、修复链路正在成形。

## 2. 版本发布

无新版本发布。

## 3. 项目进展

今日**无任何 PR 被合并或关闭**，项目主干在功能维度上未向前推进。值得关注的待合并链：

- **iMessage 本地后端修复链**（作者 amarcin-ai，同日提交）：
  - #4648 [OPEN] 将本地后端改为原生运行于 `@spectrum-ts/imessage-local` — https://github.com/nanocoai/nanoclaw/pull/4648
  - #4649 [OPEN] 更新 `/add-imessage` 安装流程并迁移已有本地安装（明确声明**依赖 #4648**） — https://github.com/nanocoai/nanoclaw/pull/4649
  - 该链直接回应今日新开的 Issue #4647，属于“问题—修复”同日闭环，但两 PR 均未合入，且存在前置依赖顺序，短期内难以落地。
- **入站附件修复** #3109 [OPEN]：本地模式下读取入站附件字节（HEIC→JPEG），自 2026-07-20 创建至今约 5 个月仍在待合并状态 — https://github.com/nanocoai/nanoclaw/pull/3109
- **镜像刷新** #4646 [OPEN]：由 `nanoclaw-image-refresh[bot]` 生成，为 `v2026.11.0` 登记加固镜像 `v2026.11.0-20261207T0638`（sha256 摘要），属自动化维护性变更 — https://github.com/nanocoai/nanoclaw/pull/4646

## 4. 社区热点

今日整体讨论量很低，无高反应内容（所有条目 👍 均为 0）：

- **Issue #4068**（2 条评论，今日更新）— 讨论度最高 — https://github.com/nanocoai/nanoclaw/issues/4068
  OneCLI 网关被固定在 1.42.0，导致 Google Docs 连接仅申请 `drive.file` 类范围，无法满足编辑权限需求。诉求本质是**依赖版本策略与 OAuth 权限范围的耦合**，用户希望升级到 OneCLI 2.x。
- **Issue #2088**（1 条评论，今日更新）— https://github.com/nanocoai/nanoclaw/issues/2088
  launchd 托管的 node 进程无法获得 macOS Automation 权限，导致 iMessage 出站静默失败。
- **Issue #4647**（今日新开，0 评论）— https://github.com/nanocoai/nanoclaw/issues/4647
  `chat-adapter-imessage@0.1.1` 通过 bare buddy 发送（服务类型错误）且无升级路径。

共性诉求：iMessage 相关链条上的**可观测性差**（“静默失败”、“消息不到达”），以及**适配器缺少升级/迁移机制**。

## 5. Bug 与稳定性

按影响程度排列：

1. **[高] iMessage 本地模式出站静默失败** — Issue #2088（macOS Tahoe 26.3 / Apple Silicon M4 / v2）
   入站消息可正常接收并路由至容器，但回复从不到达 iPhone，且无错误暴露。根因为 launchd 管理的进程拿不到 Automation 权限。**暂无明确对应的 fix PR**；#4648 的重写路径可能间接缓解，但摘要未声明针对权限问题。
   https://github.com/nanocoai/nanoclaw/issues/2088
2. **[高] 本地 iMessage 后端消息发错人/发错服务类型** — Issue #4647（v2026.11.0，commit 7189cc58）
   `chat-adapter-imessage@0.1.1` 使用 bare buddy 发送，导致部分联系人收不到消息，或本应走 iMessage 却以 SMS 到达；且缺少升级路径。**已有 fix PR：#4648（后端重写）+ #4649（安装与迁移）**，但均未合并。
   https://github.com/nanocoai/nanoclaw/issues/4647
3. **[中] 入站附件无法读取** — PR #3109 所描述问题
   适配器仅返回文件名、无 `fetchData`，字节实际存于宿主机 Messages 附件库，导致附件暂存失败。**已有 fix PR：#3109（已在待合并队列停留约 5 个月）**。
   https://github.com/nanocoai/nanoclaw/pull/3109

## 6. 功能请求与路线图信号

- **升级 OneCLI 网关至 2.x 以支持 Google Docs 编辑范围**（Issue #4068）
  当前网关固定于 1.42.0，且摘要明确指出该固定在 `main` 上仍然存在。**今日无对应 PR**，属于尚未被实现的依赖升级需求；由于涉及版本 pin 变更与 OAuth 范围调整，具备一定破坏性，短期纳入下一版本的可能性取决于维护者对网关升级的排期，数据中无相关信号。
- **适配器升级/迁移机制**（Issue #4647 提出的“no upgrade path”）
  #4649 已声明包含“迁移已有本地安装”，是今日唯一有 PR 支撑的路线图信号；若 #4648/#4649 合入，将成为下一个版本中 iMessage 本地后端的主要变更点。

## 7. 用户反馈摘要

- **使用场景**：Mac mini（macOS Tahoe 26.3、Apple Silicon M4）上以本地模式运行 NanoClaw v2，通过 iMessage 接收消息并交由助手容器处理，用于对外回复联系人/他人——即“代发消息”是核心使用方式。
- **不满意点**：
  - 出站路径**静默失败**，无报错、无日志线索（#2088），用户只能从“iPhone 上收不到回复”反推故障。
  - 消息**误发为 SMS 或发不到**部分联系人，属于对第三方产生实际影响的高风险缺陷（#4647）。
  - 适配器版本 `0.1.1` 缺少升级路径，老安装升级即可能中断（#4647、#4649）。
  - Google Docs 仅能申请受限范围，无法编辑文档（#4068）。
- **满意/正面信号**：入站消息接收与容器路由工作正常（#2088 中明确认可），说明架构主干可用，问题集中在出站与权限层。
- 今日无新增评论内容可供进一步提炼。

## 8. 待处理积压

- **PR #3109**（创建 2026-07-20，今日仍有更新，已积压约 5 个月）— 入站附件 HEIC→JPEG 修复，长期未合并。建议维护者明确评审结论或说明阻塞原因。
  https://github.com/nanocoai/nanoclaw/pull/3109
- **Issue #2088**（创建 2026-04-29，积压约 7 个月，仅 1 条评论）— 高严重度的出站静默失败，至今无明确修复 PR。
  https://github.com/nanocoai/nanoclaw/issues/2088
- **Issue #4068**（创建 2026-10-09，积压约 2 个月，今日有更新）— 网关版本固定问题，仍无对应实现 PR。
  https://github.com/nanocoai/nanoclaw/issues/4068
- **PR #4646**（机器人生成）— 镜像刷新需人工合并，否则加固镜像不会生效于 `v2026.11.0`。
  https://github.com/nanocoai/nanoclaw/pull/4646

---
*说明：以上内容严格限于所提供的 GitHub 数据；未提供的评论正文、标签细节与评审状态不作推断。*

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw 项目日报 · 2026-12-08

> 数据窗口：过去 24 小时 | 来源：nearai/ironclaw GitHub 活动

## 1. 今日速览

IronClaw 今日处于**低活跃维护状态**：过去 24 小时无新版本发布、无 PR 更新（0 待合并、0 合并/关闭），仅 1 条 Issue 被更新。唯一活跃项为 QA 类 Bug 报告 Issue #8175，由社区贡献者提出、已有 1 条评论，处于开放待处理状态。项目今日无代码合入，前进动量为零，健康度主要取决于维护者对该安全/一致性类 Bug 的响应速度。

## 2. 版本发布

今日无新版本发布。当前线上版本为 `ironclaw-v1.4.1`（提交 `b011eb3`），Issue #8175 即基于该版本复现。

## 3. 项目进展

今日无合并或关闭的 PR，项目代码库无任何向前推进。所有功能与修复进度均为零，下一版本（若为 1.4.2 或 1.5.x）的实质内容尚无法从今日数据推断。

## 4. 社区热点

今日唯一讨论条目即 #8175，评论数 1、👍 0，热度绝对值低，但为当日全部社区信号来源。

- **[#8175 [OPEN] [qa-bug] Shell tool writes outside the workspace where write_file refuses](https://github.com/nearai/ironclaw/issues/8175)** — 创建于 2026-11-29，最近更新 2026-12-07，评论 1。
- **背后诉求**：报告指出内置工具行为不一致——`builtin__write_file`（文件工具）会拒绝越出工作区的写入，而 `builtin__shell` 却可在工作区外写入，且**文档未说明该限制仅适用于文件工具**。这反映出用户对"工具安全边界是否统一、文档是否与实现一致"的关注，属于典型的可信度/可预期性问题，而非单纯功能缺失。

## 5. Bug 与稳定性

| 严重程度 | 问题 | 状态 | 是否有 Fix PR |
|---|---|---|---|
| 中-高（安全边界 / 行为不一致） | #8175：`builtin__shell` 可在工作区外写入，而 `builtin__write_file` 拒绝，且文档未声明限制仅限文件工具 | OPEN，已复现（本地克隆，commit `b011eb3` / v1.4.1） | 无 |

- 链接：https://github.com/nearai/ironclaw/issues/8175
- 说明：该问题不属于崩溃或回归，但涉及沙箱/工作区写入边界的一致性，可能影响用户对 agent 权限隔离的信任，值得优先定性（是预期设计还是缺陷）并补充文档。今日未见相关 fix PR。

## 6. 功能请求与路线图信号

今日无显式功能请求。从 #8175 可推导的潜在改进方向（**推断，非已排期事项**）：

- 统一 `builtin__shell` 与文件工具的工作区写入约束，或在文档中明确二者边界差异；
- 文档补充"工作区限制仅适用于文件工具"的说明。
- 由于今日无任何 PR，无法判断上述方向是否会被纳入下一版本。

## 7. 用户反馈摘要

- **使用场景**：本地克隆 IronClaw，基于 1.4.1 release binary 进行 QA 测试（QA 测试日期 2026-11-26），聚焦内置工具 `builtin__write_file` 与 `builtin__shell` 的对比行为。
- **痛点**：文件工具与 shell 工具在工作区写入上的安全策略不一致，且文档缺位，导致用户难以预判 agent 的写入范围。
- **满意度信号**：报告描述具体、附环境与提交号，属建设性反馈；但因评论仅 1 条、无点赞，尚无法判断社区共鸣程度。

## 8. 待处理积压

- **#8175**：创建于 2026-11-29，至 2026-12-07 仍有更新但未关闭，开放已逾一周，且今日无对应 PR。建议维护者尽快确认其为设计预期还是缺陷，并给出文档修正或代码修复计划。链接：https://github.com/nearai/ironclaw/issues/8175
- 今日数据未提供其他长期未响应的 Issue/PR，暂无可报告的额外积压项。

---

**健康度小结**：今日零发布、零 PR、单一开放 Bug，活跃度偏低；#8175 属可低成本澄清的文档/一致性问题，及时响应可避免其演变为沙箱信任类长期积压。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目日报 · 2026-12-08

## 1. 今日速览

今日项目呈现「高吞吐、零对话」的状态：24 小时内 Issues 更新为 0，PR 更新达 21 条，其中 20 条已合并/关闭、1 条仍开放（#3312）。合并内容集中在 DSH 子智能体委派统一（#3334）、模型选择与上下文压缩加固（#3333）、压缩后 Token 预算校准（#3330）三条主线，说明团队正处于 `release/2026.12.4` 发布前的集中收敛期。商业化与体验侧同时推进：移除了新用户自动弹窗（#3331），并把一分钱活动入口改为菜单跳转订阅页（#3335）。整体活跃度高，但 Issues 通道完全静默，社区反馈信号缺失，健康度评估需谨慎。

## 2. 版本发布

无新版本发布，本节省略。

## 3. 项目进展

今日 20 条 PR 合并/关闭，推进方向可归为四类：

**核心智能体能力（权重最高）**
- [#3334](https://github.com/netease-youdao/LobsterAI/pull/3334) `feat(dsh)`：统一 DSH 子智能体委派，省略内置 `@deepseek-ai/dsh-tool-subagent`，把同智能体（self）与专业智能体委派统一走 `lobster-agent-d...` 路径，并锚定常驻规则、暴露文件同步问题。
- [#3333](https://github.com/netease-youdao/LobsterAI/pull/3333) `fix(dsh)`：模型选择持久化与并发保护，将旧模型预设偏好的清理原子化并入主进程 DB 事务（替代独立 renderer IPC 调用），并广播模型变更。

**成本与上下文治理**
- [#3330](https://github.com/netease-youdao/LobsterAI/pull/3330) `fix(compaction)`：限制默认保留预算并校准 CJK 尾部计价。摘要明确指向 DSH 相对 OpenClaw 的压缩后积分开销问题——400K `deepseek...` 窗口下 DSH 保留约 94.7K tokens，而 OpenClaw 为 43.5K–50.7K。

**模型接入扩展**
- [#3287](https://github.com/netease-youdao/LobsterAI/pull/3287)（12-03 创建）与 [#3329](https://github.com/netease-youdao/LobsterAI/pull/3329)：决策模型 ID 可配置，支持 Clef 等兼容模型的拉取与测试；#3329 在 #3287 基础上补充 per-provider `model`/`modelIds` 持久化与模型发现 UI，目标分支为 `release/2026.12.4`。

**IM / 协作与同步**
- [#3326](https://github.com/netease-youdao/LobsterAI/pull/3326)：会话重置（含 `/new`）后恢复图片生成与投递，绑定登录账号的媒体偏好。
- [#3324](https://github.com/netease-youdao/LobsterAI/pull/3324)：恢复飞书历史消息范围读取与引用链接，富文本链接目标带入模型。
- [#3327](https://github.com/netease-youdao/LobsterAI/pull/3327)：cowork 后续消息投递乐观状态、确定性请求 ID（`desktop-<uuid>`）、历史预取与同步稳定性。
- [#3323](https://github.com/netease-youdao/LobsterAI/pull/3323)：旧版批量同步区分「可同步 / 仅本地拥有 / 不合格」记录，细化跳过原因（`running`、`waiting_approval`、`active_command`）。

**商业化与界面**
- [#3335](https://github.com/netease-youdao/LobsterAI/pull/3335)：「0.01 解锁 1000 积分」改为打开 Portal 订阅页并选中活动横幅，查询参数与 hash 路由均保留 `keyfrom=client_menu`，测试环境沿用测试域名。
- [#3331](https://github.com/netease-youdao/LobsterAI/pull/3331)：移除新用户 ¥0.01 自动弹窗及其频控、文案、点击埋点；侧栏与账号菜单入口保留。
- [#3328](https://github.com/netease-youdao/LobsterAI/pull/3328)：artifacts 部署按钮图标与文字居中。

另有 [#3332](https://github.com/netease-youdao/LobsterAI/pull/3332)、[#3325](https://github.com/netease-youdao/LobsterAI/pull/3325)（作者 liuzhq1986，标题 `Liuzhq/2026.12.4`）无摘要，内容不可核实。

**推进幅度判断**：本日主体是发布分支的缺陷收敛与体验打磨，属于「稳发布」而非「开新面」。唯一的净新增能力在 #3312（自建动画桌面形象），尚未合并。

## 4. 社区热点

需说明：数据中所有 PR 的评论数均为 `undefined`、👍 均为 0，Issues 为 0，因此**无法基于互动量识别真实热点**。以下仅按「改动影响面」排序：

- [#3312](https://github.com/netease-youdao/LobsterAI/pull/3312) `[OPEN] feat(companion): add custom animated desktop companions`（作者 btc69m979y-dotcom，12-07 创建，12-08 更新）：唯一开放 PR。从悬浮球设置或套件市场进入形象设计，先确认角色设定图，再生成三张动作图，产出待机、挥手、奔跑、任务反馈共九组动画；右键菜单展示前三个官方与前三个自建形象，其余走「更多」子菜单；Electron 本地保存角色与动画图集，校验动作帧并处理透明/不透明背景；素材按会话、套件、用途登记，双选套件时按用户意图分流。背后诉求是把桌面宠物从固定形象扩展到可定制的形象生产管线，属于个性化与情感化定位方向。
- [#3334](https://github.com/netease-youdao/LobsterAI/pull/3334)：触及子智能体调度架构，是今日技术权重最高的合并。
- [#3330](https://github.com/netease-youdao/LobsterAI/pull/3330)：直接关联积分消耗，属于用户可感知的成本问题。

## 5. Bug 与稳定性

按影响面排序（今日无 Issues 报告，以下均为 PR 内自述的修复项）：

| 级别 | 问题 | 修复 PR | 状态 |
|---|---|---|---|
| 高（成本影响） | DSH 压缩后上下文基线约为 OpenClaw 的 2 倍（400K 窗口下 ~94.7K vs 43.5K–50.7K tokens），导致压缩后积分消耗偏高 | [#3330](https://github.com/netease-youdao/LobsterAI/pull/3330) | 已合并/关闭 |
| 高（功能中断） | IM 会话重置（含 `/new`）后图片生成与投递失效 | [#3326](https://github.com/netease-youdao/LobsterAI/pull/3326) | 已合并/关闭 |
| 中高 | 飞书历史消息读取范围丢失、引用链接目标丢失 | [#3324](https://github.com/netease-youdao/LobsterAI/pull/3324) | 已合并/关闭 |
| 中 | 模型选择偏好未持久化 / 并发竞态 | [#3333](https://github.com/netease-youdao/LobsterAI/pull/3333) | 已合并/关闭 |
| 中 | 旧版批量同步对可同步/仅本地/不合格记录区分不清，跳过原因不可见 | [#3323](https://github.com/netease-youdao/LobsterAI/pull/3323) | 已合并/关闭 |
| 低 | cowork 后续消息投递状态不确定、历史预取不稳定 | [#3327](https://github.com/netease-youdao/LobsterAI/pull/3327) | 已合并/关闭 |
| 低（UI） | artifacts 部署按钮图标与文字未居中 | [#3328](https://github.com/netease-youdao/LobsterAI/pull/3328) | 已合并/关闭 |

**遗留质量信号**：#3335、#3331 的验证说明中提到，全量 lint 在其他文件中报告 **42 个导入/导出排序错误和 1 个未使用变量警告**，仅改动文件检查通过。这属于跨 PR 反复出现的同一条基线噪声，建议单独开一条清理 PR，否则会持续干扰每个 PR 的验证结论。

## 6. 功能请求与路线图信号

今日无 Issues，因此无用户侧功能请求可提炼；以下为代码侧已出现的路线信号：

- **可定制桌面形象（#3312）**：唯一开放 PR，功能完整度高（形象设计入口、动画生成、本地图集、右键菜单分层、素材登记）。但创建于 12-07、12-08 仍在更新且未合并，若质量达标，是下一版本最可能的「新面孔」候选；若时间窗不足，则更可能落在地后续版本。
- **决策模型可插拔（#3287 → #3329）**：已明确指向 `release/2026.12.4`，说明「多供应商兼容模型」已进入本期范围，下一版本的模型接入面会扩大。
- **商业化路径趋于「常驻入口、弱打扰」**：#3331 移除自动弹窗 + #3335 改菜单跳转订阅页，两条 PR 同日合并，方向一致——放弃强制曝光，转向菜单与侧栏的常驻入口。这是可观察到的产品策略信号，而非用户请求。

## 7. 用户反馈摘要

本次数据中 **Issues 为 0 条，PR 评论数为 `undefined`**，无任何用户原始评论、痛点陈述或场景描述可供提炼。任何「用户满意度」结论都会超出所给材料。唯一可间接观察到的用户可感知变化是积分消耗（#3330）与试用活动入口位置（#3331、#3335），但材料未提供用户侧反应。

## 8. 待处理积压

- [#3312](https://github.com/netease-youdao/LobsterAI/pull/3312)（OPEN，作者 btc69m979y-dotcom）：今日唯一未合并 PR，跨日更新仍在进行。功能涉及生图、Electron 本地存储与素材登记，验证成本高，建议明确其目标版本，避免长期悬置。
- [#3287](https://github.com/netease-youdao/LobsterAI/pull/3287)（CLOSED，作者 CyrilPeng，创建 2026-12-03，更新 2026-12-08）：从创建到关闭历经 5 天，最终由 #3329 在其基础上续做。跨作者接力虽已闭环，但反映出决策模型改造路径曾有一次返工，值得在发布前确认 #3329 是否完整覆盖 #3287 的全部意图。
- **无摘要 PR**：[#3332](https://github.com/netease-youdao/LobsterAI/pull/3332)、[#3325](https://github.com/netease-youdao/LobsterAI/pull/3325)（标题均为 `Liuzhq/2026.12.4`，[#3328](https://github.com/netease-youdao/LobsterAI/pull/3328) 亦无摘要）已直接关闭。建议维护者补记变更意图，否则发布后无法回溯这些提交的实际影响。
- **流程性积压**：上述 42 个 lint 排序错误 + 1 个未使用变量警告长期存在，跨多个 PR 反复被提及，属于应当被显式跟踪的技术债。

---

**数据缺口提示**：本日 Issues 通道为 0、PR 评论数与点赞数缺失，因此第 4、7 部分无法按「评论最多/反应最多」的标准排序，也无法提供真实用户反馈。若需评估社区健康度，建议补充 Issues 与评论数据。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目日报 · 2026-12-08

## 1. 今日速览

今日是 Moltis 典型的"集中清理日"：24 小时内关闭 21 个 Issue、合并/关闭 15 个 PR，且**全部 PR 均为 CLOSED 状态、无待合并项、无新版本发布**。关闭内容覆盖安全加固、沙箱执行、心跳调度、打包部署四大方向，其中多个 PR 由维护者 penso 集中提交（12 月 7 日创建、12 月 8 日关闭），呈现批量落地特征。值得注意的是，今日 Issue 侧"新开/活跃"为 0，说明社区输入较少，主要动能来自维护者内部推账。整体活跃度评估：**维护侧高强度、社区侧低活跃**，项目处于积压消化阶段而非功能扩张阶段。

## 2. 版本发布

无新版本发布，本节省略。

## 3. 项目进展

今日合并/关闭的 PR 可归为五个集群，推进幅度较大：

**安全加固集群**
- PR #1355（fix(security): harden local-LLM templates, webhooks, and container-less exec）：加固本地 LLM 聊天模板边界、未认证 webhook 入口、无容器环境下的 exec/restricted-host 沙箱执行。链接：moltis-org/moltis PR #1355
- PR #1342（SSRF 防护、restricted-host 沙箱、SVG 媒体、代理 XFF 解析）：覆盖六个网络/沙箱/Web 投递安全边界。链接：moltis-org/moltis PR #1342
- PR #1353（修复开放 CodeQL 告警，涉及路径处理、DOM 渲染、子进程参数构造、webhook 反序列化、加密随机数初始化、凭据传输）。链接：moltis-org/moltis PR #1353
- PR #1071（自 5 月挂起的 CodeQL 告警清理，终于关闭）。链接：moltis-org/moltis PR #1071
- PR #1346（依赖升级 zip 9.9，清除遗留 rustls 0.22 / rustls-webpki 0.102，修复 Cargo.lock 上 11 个 Dependabot 告警中的 10 个）。链接：moltis-org/moltis PR #1346

**调度与心跳集群**
- PR #1352（同时关闭 #1205、#1223、#1279）：在 CronService 中真正执行 `[heartbeat.active_hours]`，并接线 `tool_controls`。链接：moltis-org/moltis PR #1352
- PR #1208（单独修复 active hours 调度时被忽略）。链接：moltis-org/moltis PR #1208
- PR #1262（修复 `end="24:00"` 被 chrono `%H` 解析失败导致 fail-open 的问题）。链接：moltis-org/moltis PR #1262

**运行时与工具集群**
- PR #1350（一次落地四项：运行时时日期注入、web_fetch 补 User-Agent、skill YAML 引号化、生命周期 hook 派发）。链接：moltis-org/moltis PR #1350
- PR #1267（派发 AgentEnd / MessageSending / MessageSent 生命周期事件）。链接：moltis-org/moltis PR #1267
- PR #1349（`active_tools: []` 视为无覆盖 + spawn_agent 增加 provider 故障转移，同时关闭 #1277、#949）。链接：moltis-org/moltis PR #1349
- PR #1347（沙箱会话中支持 PDF 文本读取）。链接：moltis-org/moltis PR #1347
- PR #1351（对齐 paired-node exec 语义、DeepSeek Flash 推理识别、桌面端模型选择器重复项）。链接：moltis-org/moltis PR #1351

**打包与部署集群**
- PR #1354（Nix flake 构建、Docker 更新横幅、Windows hooks、Apple Container 代理/DNS 四项打包问题）。链接：moltis-org/moltis PR #1354

**内容维护**
- PR #1348（替换 19 个将于 2026-12-31 到期的 ElevenLabs Default voice ID，改为官方不过期的 Infinity voice）。链接：moltis-org/moltis PR #1348

**评价**：今日推进度可评为"高"。安全类 PR 占比接近半数，且多条有长期挂起记录（#1071 自 5 月起）终于闭合；#1352 一口气关闭三个心跳相关 Issue，属于根因收敛而非只修表象，项目健康度有明显改善。

## 4. 社区热点

今日评论区整体冷清，最多仅 1 条评论，无高反应内容。相对值得关注的两处：

- **Issue #1205**（[Bug]: Heartbeat ignores configured active hours and runs continuously，作者 IlyaBizyaev，1 条评论，1 👍 关联的 #818）：由 8 月挂到 12 月才关闭，说明心跳配置类问题长期存在但反馈量小。链接：moltis-org/moltis Issue #1205
- **Issue #818**（Add optional Landlock FS isolation to restricted-host sandbox backend，作者 dmitriikeler，1 👍）：今日唯一有点赞的 Issue，反映运维方对"无容器部署下文件系统隔离"的真实诉求。链接：moltis-org/moltis Issue #818

**诉求分析**：今日评论量低不代表需求弱——dmitriikeler 在 4 月 21 日一次性提出 #815、#816、#818 三条安全隔离相关 Feature（严格 allowlist、argv 路径拒绝、Landlock FS 隔离），三条今日被集中关闭，但均无可见的对应实现 PR 说明，维护者宜在 Issue 中补一句关闭理由，避免用户误读为"已实现"。

## 5. Bug 与稳定性

按严重程度排列（均为今日关闭，需注意"关闭"不等于"已修复"，部分可能以无效/重复关闭）：

**高**
- Issue #1205 心跳忽略 active hours 持续运行（有 fix PR #1208、#1352）链接：moltis-org/moltis Issue #1205
- Issue #1223 默认配置下 heartbeat active_hours 完全无效（有 fix PR #1352/#1262）链接：moltis-org/moltis Issue #1223
- Issue #1279 heartbeat 注册硬编码 `Default::default()`，无法设置 tool_controls（有 fix PR #1352）链接：moltis-org/moltis Issue #1279
- Issue #1277 `spawn_agent` 将 `active_tools: []` 当作空白名单，子智能体零工具（有 fix PR #1349）链接：moltis-org/moltis Issue #1277
- Issue #1255 AgentEnd / MessageSending / MessageSent hook 声明但从未派发（有 fix PR #1267）链接：moltis-org/moltis Issue #1255
- Issue #1299 运行时日期时间从未注入，`time=None`，智能体无法回答当前时间（有 fix PR #1350）链接：moltis-org/moltis Issue #1299
- Issue #1292 create_skill 写入未加引号的 YAML frontmatter 且谎报成功（有 fix PR #1350）链接：moltis-org/moltis Issue #1292
- Issue #1305 web_fetch 缺少 User-Agent 导致 GitHub REST API 返回 403（有 fix PR #1350）链接：moltis-org/moltis Issue #1305

**中**
- Issue #1328 沙箱会话中智能体无法读取 PDF 文本（有 fix PR #1347）链接：moltis-org/moltis Issue #1328
- Issue #1286 DeepSeek-V4.1-Flash 未被识别为推理模型，缺少 Reasoning Effort 开关（有 fix PR #1351）链接：moltis-org/moltis Issue #1286
- Issue #1322 桌面端模型选择器把每个推理强度列为独立模型（有 fix PR #1351）链接：moltis-org/moltis Issue #1322
- Issue #1324 exec 工具 `command` 参数描述为"shell command"但 paired-node 不走 shell（有 fix PR #1351）链接：moltis-org/moltis Issue #1324

**低/部署类**
- Issue #1086 Apple Containers 后端在 Zscaler 企业代理后 DNS 失败，镜像构建不通过（有 fix PR #1354）
- Issue #1273 tag 20260913.02 的 Nix flake 因缺失 vendored crate 哈希与 web 资源无法构建（有 fix PR #1354）
- Issue #457 Windows 安装器 handler.sh 未找到（未见明确 fix PR 关联）
- Issue #1109 更新横幅未考虑 Docker 安装方式（有 fix PR #1354）

## 6. 功能请求与路线图信号

- **Issue #949**（sub-agent provider failover）：已由 PR #1349 落地，说明多 provider 容错正从主智能体延伸到 preset 子智能体。链接：moltis-org/moltis Issue #949
- **Issue #815 / #816 / #818**（严格 allowlist 门控 SAFE_BINS、`tools.exec.fs_deny_paths`、可选 Landlock FS 隔离）：三条今日被关闭，但今日没有对应的独立实现 PR。这三条实际上是"无容器部署"场景的完整安全叙事，建议维护者明确它们是已被 #1355/#1342 覆盖，还是被判定为不做——这直接影响下一版本是否应把 restricted-host 沙箱列为稳定特性。
- **PR #1348** 替换 19 个到期 ElevenLabs voice ID：属于合规性维护，到期日为 2026-12-31，时间敏感，需确保随下一个版本发布，否则语音功能将于月底退化。

**判断**：下一版本可能的主题是"安全 + 沙箱能力收敛"，而非新增功能；功能请求侧今日没有新输入。

## 7. 用户反馈摘要

- **配置项"存在但不生效"是最集中的痛点**：#1205、#1223、#1279 三条独立 Issue 均指向 heartbeat 配置被写入、被文档化、被测试，却没有被调用方使用。用户对此的表述是"never had any effect"，属于典型的"文档承诺与实际行为背离"，对信任伤害较大。
- **无容器/受限主机部署是真实主流场景**：dmitriikeler 连续提出 #815/#816/#818，明确提到 MOLTIS 在容器外运行的运维需求；#1086 中 karlmdavis 报告企业 HTTPS 代理（Zscaler）下的 DNS 问题，反映企业内网部署是实际使用环境。
- **沙箱能力边界让用户困惑**：#1328 中 Read 工具返回 `unsupported_in_sandbox` 并附带固定文案，用户 clement-songis 的诉求是"沙箱里也应该能读 PDF"，而非认为这是设计取舍。
- **模型能力识别依赖硬编码启发式**：#1286 指出 `model_capabilities.rs` 使用硬编码 model-ID 判断推理支持，导致新旗舰模型开箱即用性差；#1322 则暴露同一问题在桌面端的另一种表现（推理强度被当成独立模型）。用户对"新模型支持滞后"的不满较明确。
- **时间上下文缺失影响基础可用性**：#1299 用户 texxronn 的描述"the agent can't answer 'what's the date/time?'"是今日最基础的功能性抱怨。
- 今日未见正面评价类反馈，暂无满意度信号可引用。

## 8. 待处理积压

- **Issue #457**（Windows 安装器 handler.sh 未找到，2026-03-20 创建，挂起约 8.6 个月后今日关闭）：今日 PR 集群中仅有 #1354 提到 "Windows hooks"，与该安装器问题是否同一回事不明确，建议在 Issue 中留下指向链接。链接：moltis-org/moltis Issue #457
- **Issue #818**（Landlock FS 隔离，2026-04-21 → 2026-12-08，约 7.5 个月）与 **#816 / #815** 同日创建、同日关闭，需补充关闭理由与后续状态说明。链接：moltis-org/moltis Issue #818
- **Issue #1086**（Apple Containers 代理 DNS，2026-05-29 → 2026-12-08，约 6 个月）已由 #1354 处理，但企业代理环境通常需要用户侧复验，建议明确要求原报告者验证后关闭。链接：moltis-org/moltis Issue #1086
- **PR #1071**（2026-05-25 创建，约 6.5 个月）今日才关闭，提示安全类 PR 存在长期挂起路径；若后续同类 PR 仍走同一流程，建议设置超时提醒。
- **PR #1262 / #1208**（分别 2026-09-07、2026-08-17 创建）与 #1352 处理同一组心跳问题，存在并行修复后统一收敛的情况，说明此前缺少对重复修复的早期合并判断，易造成维护成本浪费。

---

**健康度小结**：单日关闭 21 Issue / 15 PR、无新增活跃 Issue，属于"存量消化型"一天，方向正确。主要风险不在活跃度，而在**关闭质量**——多条长期 Issue（尤其 Feature 类 #815/#816/#818 与 #457）缺少可见的实现或解释，建议维护者在关闭时补一行结论，否则积压数字会下降但用户信任不会同步上升。另外 #1348 的 voice ID 到期（2026-12-31）是唯一有明确时间压力的待发布项。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目日报（2026-12-08）

## 1. 今日速览

过去 24 小时项目保持高活跃：30 条 Issue 更新（22 新开/活跃、8 关闭）、47 条 PR 更新（34 待合并、13 合并/关闭），无新版本发布。核心动向是**稳定性债集中清理**——贡献者 0204zll 针对 2.3.1b3（commit `5d3cb182`）一次性提交了 6 个并发/取消路径 bug（#9135–#9140），并已跟进出修复 PR #9142。功能侧出现两个明确方向：**QwenPaw→CoPaw 品牌更名遗留的识别问题**与**远程工具执行架构拆分**（#9143，由 #8959 企业版提案衍生）。团队响应速度良好，有争议的 Issue 当天即被判定关闭（#9126、#9127 标为 invalid），但 Windows 侧 mypy 门槛问题（#9044→PR #9049）值得注意：Linux CI 全绿而 Windows 本地失败，影响贡献者体验。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

- **PR #9049（已关闭）** [fix(sandbox): type the subprocess options dict as Any for the Windows stubs]（链接: agentscope-ai/QwenPaw PR #9049）—— 关闭 #9044，修复 Windows 上 `pre-commit run mypy` 在 `local_sandbox.py:232` 的 10 个 `arg-type` 错误，恢复文档所述的 Windows 本地质量门禁。
- **PR #8061（已关闭）** [feat(providers): let custom gateways declare OpenAI prompt cache params]（链接: agentscope-ai/QwenPaw PR #8061）—— 关闭 #8058，允许自定义 OpenAI 兼容网关声明 `prompt_cache_key` / `prompt_cache_retention` 等缓存参数，修复自 #7899 引入的 `ValueError: Unsupported cache control` 回归。该 PR 自 2026-09-30 挂起约两个月后落地，属于积压清理的重要一笔。
- **Issue #8893（已关闭）** 控制台模型配置缺少 agent 维度的问题结案（链接: agentscope-ai/QwenPaw Issue #8893）。
- **Issue #8867（已关闭）** 记忆后端启动竞态静默回退 ReMeLight 且不自愈的问题结案（链接: agentscope-ai/QwenPaw Issue #8867）。
- **Issue #8991（已关闭）** 飞书长连接轮换后彻底失联的问题结案；对应功能性 PR #9022（`fix(feishu): ignore @all group messages and restore config reload`）仍处 Under Review 待合并（链接: agentscope-ai/QwenPaw PR #9022）。

整体推进幅度：完成一次跨平台的开发体验修复、一次 provider 缓存参数回归修复，并清理了两个长周期后端问题（模型作用域、记忆后端竞态）。

## 4. 社区热点

1. **#9107 [Feature] 频道上下线提醒做成可开关的内置功能**（4 条评论，今日最高）（链接: agentscope-ai/QwenPaw Issue #9107）
   诉求高度具体且贴合真实运维：用户希望在频道连上/掉线时收到「QwenPaw已在线✅ / 已下线❌」，以区分「agent 在忙」和「agent 根本没在跑」，避免消息石沉大海被误认为卡死。同时摘要中可见项目正以 **QwenPaw** 名称出现在用户界面与链接中，而数据源标题为 CoPaw，命名一致性值得维护者统一口径。
2. **#8359 [Bug] Hub 在容器内时 Docker readiness 探测硬编码 127.0.0.1（Errno 111）**（3 条评论，创建于 2026-10-21，今日仍在更新）（链接: agentscope-ai/QwenPaw Issue #8359）
   属于长期未解的部署级问题，且指向维护者在 #8256 中推荐过的容器化部署方式，社区关注度高。
3. **#9113 [Bug] `qwenpaw task --model` 被静默忽略**（3 条评论）（链接: agentscope-ai/QwenPaw Issue #9113）
   CLI 覆盖参数被 builder 重载 agent 配置后丢弃，属于「静默失败」类问题，对自动化脚本用户伤害大。
4. **#9061 [Bug] Transcript store 使历史膨胀约 30 倍**（3 条评论）（链接: agentscope-ai/QwenPaw Issue #9061）
   203 MB `history.db` 升级 2.3.1b2 后变为 6.0 GB（单聊天 5.7 GB），是今日数据面最严重的风险点。
5. **#9143 [Proposal] 为 Runtime 提供通用远程工具执行能力**（链接: agentscope-ai/QwenPaw Issue #9143）
   从企业版 #8959 拆分，呼应维护团队「优先推进 Agent Runtime 与工具执行环境分离」的建议，企业版已实际运行该架构，具备向上游贡献的现实基础。

## 5. Bug 与稳定性

按严重程度排列：

| 严重度 | Issue | 描述 | 是否有 fix PR |
|---|---|---|---|
| 高 | #9061（链接: agentscope-ai/QwenPaw Issue #9061） | 2.3.1b2 起 per-chat transcript store 使历史膨胀 ~30×，单会话 5.7 GB，存在磁盘耗尽风险 | 未见 |
| 高 | #8359（链接: agentscope-ai/QwenPaw Issue #8359） | 容器内 Hub 的 readiness 探测硬编码 127.0.0.1 导致 Docker 运行时启动失败（创建于 10-21，长期未解） | 未见 |
| 高 | #8991（链接: agentscope-ai/QwenPaw Issue #8991） | 飞书长连接轮换后 14 分钟无重连，全部回复 `CHANNEL_NOT_CONNECTED`；已关闭 | PR #9022 待合并 |
| 中 | #9113（链接: agentscope-ai/QwenPaw Issue #9113） | `qwenpaw task --model` 被静默忽略 | 未见 |
| 中 | #9140（链接: agentscope-ai/QwenPaw Issue #9140） | 派发前取消的调用仍消耗模型每分钟配额 | 未见 |
| 中 | #9139（链接: agentscope-ai/QwenPaw Issue #9139） | 关机时一次临时读错误可清空已保存的 token 用量历史 | 未见 |
| 中 | #9138（链接: agentscope-ai/QwenPaw Issue #9138） | 取消的后端操作阻塞后续 auto-memory 写入 | 未见 |
| 中 | #9137（链接: agentscope-ai/QwenPaw Issue #9137） | 一次投递失败丢弃同会话后续已出队请求 | 未见 |
| 中 | #9136（链接: agentscope-ai/QwenPaw Issue #9136） | 孤立回合恢复失败遗留 transcript SQLite 连接未关闭 | **PR #9142**（链接: agentscope-ai/QwenPaw PR #9142） |
| 中 | #9135（链接: agentscope-ai/QwenPaw Issue #9135） | 取消 cron 注册导致调度器与 `jobs.json` 不一致 | 未见 |
| 低 | #9076（链接: agentscope-ai/QwenPaw Issue #9076） | Linux 默认浏览器探测误判非浏览器程序为 Chromium，browser 工具不可用；已关闭 | 未见（已结案） |

说明：#9135–#9140 六条均出自同一贡献者、同一 commit（2.3.1b3 / `5d3cb182`），呈系统性特征，推测为并发取消路径的集中排查，建议维护者作为一个批次统一审阅。另有 #9126、#9127 被标为 invalid 关闭，属 steer 迭代预算与消息队列行为争议（链接: agentscope-ai/QwenPaw Issue #9126、#9127）。

## 6. 功能请求与路线图信号

- **频道上下线可开关通知（#9107）**：实现成本低、用户感知强，是最可能快速进入下一版本的诉求（链接: agentscope-ai/QwenPaw Issue #9107）。
- **远程工具执行能力（#9143）**：企业版已有可运行实现，且与维护团队既定的 Runtime / 工具执行环境分离方向一致，具备中长期的路线图价值，值得建立正式设计讨论（链接: agentscope-ai/QwenPaw Issue #9143）。
- **多 Chat Agent 并行调用（#9134）**：用户希望单个请求内并行多次调用 `chat_agents` 工具而不串行等待；涉及核心调度，属于模型能力释放类需求，短期落地难度较高（链接: agentscope-ai/QwenPaw Issue #9134）。
- **新增 Desearch 搜索 provider（PR #9141）**：首次贡献者提交，允许在 Agent → Tools → Web Search 中选择 Desearch 并填写 API key，复用 per-agent 凭据存储；若合并，搜索生态将从单一 provider 走向可插拔（链接: agentscope-ai/QwenPaw PR #9141）。
- **OpenAI 兼容模型发现识别 `max_input_tokens`（PR #8974）**：与 `anthropic_provider.py` 对齐，修复 #8890，属易合入的小改动，可预期进入近期版本（链接: agentscope-ai/QwenPaw PR #8974）。

## 7. 用户反馈摘要

- **「静默失败」是最大的不满来源**：#9107（消息发出无回应，误以为卡死）、#9113（CLI 参数被静默丢弃）、#8867（记忆后端静默回退且不自愈）共同指向同一体验缺陷——系统出错时不给用户任何信号。
- **本地部署与跨平台体验仍脆弱**：#8359（容器内 Hub 探测失败）、#9044（Windows 本地 mypy 门禁失败）说明官方推荐部署方式与本地开发路径存在缺口。
- **升级风险被真实放大**：#9061 的 30 倍膨胀说明长生命周期实例在 beta 升级时会直面数据规模问题，用户对 beta 的迁移成本敏感。
- **渠道接入是高频使用场景**：飞书（#8991、#9022 的 @all 群消息误触发与配置重载）、频道上下线（#9107）等诉求表明用户大量依赖 CoPaw 作为跨 IM 的常驻 agent，而非一次性 CLI 工具。
- **用户愿意深度投入**：#9135–#9140 由同一用户以 commit 级定位、可复现步骤提交，属高质量报告，是项目健康度的正向信号。

## 8. 待处理积压

- **#8359**（创建 2026-10-21，已 48 天）（链接: agentscope-ai/QwenPaw Issue #8359）：容器化部署的关键路径问题，长期无修复 PR，建议优先排期。
- **PR #8961**（创建 2026-11-27，first-time-contributor，Under Review）（链接: agentscope-ai/QwenPaw PR #8961）：修复 Web Console 单波浪号被误解析为删除线，影响 `600~1500 t/s` 等数值区间显示；小改动长时间待审，易挫伤首次贡献者积极性。
- **PR #8974**（创建 2026-11-29）（链接: agentscope-ai/QwenPaw PR #8974）：OpenAI 兼容模型发现补 `max_input_tokens`，改动小、收益明确，适合尽快处理。
- **贡献者 passionworkeer 的 6 个待合并 PR**（#8905、#8907、#8909、#8911、#8915、#8917、#8932、#8933，均创建于 2026-11-25～26，size/S 与 size/XS）（示例链接: agentscope-ai/QwenPaw PR #8917、#8915、#8933）：集中在 `video_memory` / `creator` / `utils` 的 JSON 解析与 schema 健壮性，已挂起约 12 天。建议合并审阅为单一批次，否则同一作者的连续小修复易在队列中失焦。
- **PR #9022**（创建 2026-12-02，size/L，Under Review）（链接: agentscope-ai/QwenPaw PR #9022）：对应已关闭的 #8991，涉及飞书 @all 过滤与配置重载，属大改动，需在对应 Issue 关闭后明确合并意向，避免用户误以为问题已彻底解决。
- **#9143**（链接: agentscope-ai/QwenPaw Issue #9143）：架构级提案，建议由维护者给出是否设立正式设计文档（design doc）的明确回应，以引导企业版能力上游化。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目日报 · 2026-12-08

## 1. 今日速览

项目保持高强度活跃：过去 24 小时 Issue 更新 13 条（12 条新开/活跃、1 条关闭），PR 更新 50 条（47 条待合并、仅 3 条合并/关闭），无新版本发布。今日工作量明显集中在**上下文管理、思考等级（thinking level）与工具/搜索行为**三条线上，与 Issue #10780/#10781（惰性上下文配置键）形成呼应。需关注的风险信号有两条：CI 依赖告警扫描失败（RUSTSEC-2026-0649，#13122）与两个 S1/S2 级 provider/channel 缺陷。总体健康度：**高活跃、合并吞吐偏低**，待合并 PR 积压已达 47 条，存在审阅瓶颈。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日仅 3 条 PR 关闭，其中一条为实质性重构：

- **#12940 [CLOSED] refactor(gateway)!: retire the unused voice duplex protocol and VAD trait** — 删除 `gateway-voice-duplex` 特性、`VoiceEvent` 协议、`Vad` trait 与 `[channels.voice_duplex]` 配置段（带 `!` 破坏性标记）。该能力自 2026-04 引入后，本应使用它的后续工作（#5974、#5…）未落地，属于清理技术债。对应 Issue #12939 同步关闭。
  链接：https://github.com/zeroclaw-labs/zeroclaw/pull/12940

- **#13139 [OPEN] test(gateway): re-record ACP golden fixture for usage _meta** — 修复 #12651 引入 `_meta.zeroclaw` 用量/计费块后未重录的金标准测试夹具，属测试正确性修补。
  链接：https://github.com/zeroclaw-labs/zeroclaw/pull/13139

整体推进幅度有限：清理类改动已落地，但功能类改动仍停留在待合并队列。

## 4. 社区热点

今日数据中未提供各条 Issue/PR 的评论数与点赞明细（PR 评论数为 `undefined`，Issue 👍 均为 0），故仅按 Issue 评论数排序：

- **#10781** Remove or implement inert context/history config keys（6 条评论，P2，status:accepted）
  https://github.com/zeroclaw-labs/zeroclaw/issues/10781
- **#10780** Restore proactive token-budget context compaction（5 条评论，P1，status:in-progress，risk:high）
  https://github.com/zeroclaw-labs/zeroclaw/issues/10780
- **#10114** `max_tool_result_chars` 固定 50,000 默认值，与模型上下文窗口无关（3 条评论，P1，risk:high）
  https://github.com/zeroclaw-labs/zeroclaw/issues/10114
- **#12054** 为 OpenAI 遵循 runtime-profile 的 thinking level（3 条评论，status:in-progress）
  https://github.com/zeroclaw-labs/zeroclaw/issues/12054

**诉求分析**：热点高度收敛于“配置项写了但不生效”这一问题。用户在 v0.8.5 中设置了 `context_compression.*`、`history_pruning.keep_recent` 等键期待控制 token 消耗，实际却无效果；同时工具结果被硬编码截断在 50K 字符，与模型真实上下文窗口脱节。这说明用户正在做**成本与上下文的精细治理**，而当前实现不足以支撑。相关修复方向已由 PR #13123、#13124、#13125 覆盖。

## 5. Bug 与稳定性

按严重程度排列（是否已有对应 fix PR 依据所提供材料判断）：

| 严重度 | Issue | 问题 | Fix PR |
|---|---|---|---|
| **S1** | [#13134](https://github.com/zeroclaw-labs/zeroclaw/issues/13134) | 自定义 OpenAI 兼容 provider 在工具调用返回缺少 `index` 字段时报 "invalid semantic completion"，工具调用链完全阻断（workflow blocked） | 材料中未见 |
| **S2** | [#13133](https://github.com/zeroclaw-labs/zeroclaw/issues/13133) | Slack Socket Mode 无客户端存活检测，连接静默失效后读循环永久挂起（实测 28 小时静默中断），v0.9.0 与 `main`（47967f1）均存在 | 材料中未见 |
| **S2** | [#10114](https://github.com/zeroclaw-labs/zeroclaw/issues/10114) | 工具结果被固定 50,000 字符截断，与上下文窗口无关 | 材料中未见 |
| **S2** | [#13130](https://github.com/zeroclaw-labs/zeroclaw/issues/13130) | channel turn 在 `max_tool_iterations` 处停止时，残留 `[turn-context]` 前导与重复 user 行 | 材料中未见 |
| **S2** | [#13119](https://github.com/zeroclaw-labs/zeroclaw/issues/13119) | channel breadcrumb 记录在首个 history 行不再是 trim marker 后仍保持 `true` | 材料中未见 |
| **security / high** | [#13122](https://github.com/zeroclaw-labs/zeroclaw/issues/13122) | CI 告警扫描失败，涉及 RUSTSEC-2026-0649 | 有：[#13126](https://github.com/zeroclaw-labs/zeroclaw/pull/13126)（已提升根 `Cargo.lock` 的 serde_json 至 1.0.157）；配套 [#13127](https://github.com/zeroclaw-labs/zeroclaw/issues/13127) 指出两个 firmware lockfile 仍锁定旧版本 |
| 低（未来硬失败） | [#13132](https://github.com/zeroclaw-labs/zeroclaw/issues/13132) | OpenAI TTS 回退到 `tts-1`，OpenAI 将于 2027-01-06 关停该模型；当前 TTS 默认关闭，影响有限 | 材料中未见 |

**评估**：#13134 属新报告的阻断级问题且尚无修复，应优先分流；安全告警已有部分修复（根 lockfile），但 firmware 侧修复尚未提交代码。

## 6. 功能请求与路线图信号

- **上下文压缩体系重建（高概率纳入）** — Issue #10780（P1、in-progress、accepted）已有 PR #13123「turn-end summary compaction」对应：当输入达到 `context_compression.threshold_ratio` 触发摘要压缩。Issue #10781 与该 PR 相互印证，清理/实现惰性配置键已进入实质开发。
  https://github.com/zeroclaw-labs/zeroclaw/pull/13123
- **思考等级（thinking level）贯通（高概率）** — PR #13124 新增 `thinking.auto` 按请求难度自动选择等级；PR #13125 将思考等级作为 reasoning effort 发送给 OpenAI 风格 provider。二者共同回应 Issue #12054。
  https://github.com/zeroclaw-labs/zeroclaw/pull/13124 · https://github.com/zeroclaw-labs/zeroclaw/pull/13125
- **出站媒体 caption（不确定）** — Issue #12214：文本 + 媒体标记总是拆成两条消息，无法发送带说明的单一媒体消息。材料中未见对应 PR。
  https://github.com/zeroclaw-labs/zeroclaw/issues/12214
- **A2A 协议核心独立成 crate（待定）** — PR #11712 将 A2A 协议核心从 `zeroclaw-api`/`zeroclaw-tools`/`zeroclaw-gateway` 抽出为 `zeroclaw-a2a`，标记 risk:high、size:XL，自 2026-10-13 起待合并。
  https://github.com/zeroclaw-labs/zeroclaw/pull/11712

## 7. 用户反馈摘要

- **“配置项形同虚设”**（#10781、#10780）：用户按文档设置压缩与历史裁剪参数以降低 token 消耗，实际不生效或行为与名称不符，直接损害信任。
- **上下文治理缺乏主动手段**（#10780、#10114）：当前唯一的主动裁剪基于消息条数，缺乏 token 预算驱动；工具结果硬截断 50K 与模型窗口无关。
- **多智能体差异化推理需求**（#12054）：共享同一 OpenAI provider 的两个 agent 无法各自选择原生 reasoning 强度。
- **长连接可靠性**（#13133）：NAT 后的 Slack Socket Mode 用户遭遇长达 28 小时的静默中断，且无客户端侧检测机制。
- **兼容性摩擦**（#13134、#13132）：自定义 OpenAI 兼容端点严格要求 `index` 字段导致不可用；TTS 默认模型面临下架。
- 数据中未提供正面反馈或明确满意表达，故不作推断。

## 8. 待处理积压

- **#11712**（2026-10-13 创建，risk:high，size:XL）A2A crate 拆分，积压近两个月。
  https://github.com/zeroclaw-labs/zeroclaw/pull/11712
- **#11999**（2026-10-23）dependabot 批量升级 9 个 actions，含 codeql-action 4.38.0→4.39.5、rust-cache 等，risk:high。
  https://github.com/zeroclaw-labs/zeroclaw/pull/11999
- **#11990**（2026-10-22）修复 channel 实例级 `excluded_tools` 未生效，涉及 security 标签、risk:high。
  https://github.com/zeroclaw-labs/zeroclaw/pull/11990
- **#11428**（2026-10-02）canvas 帧在重启后丢失（`CanvasStore` 仅内存存储），最早的一批待合并 PR。
  https://github.com/zeroclaw-labs/zeroclaw/pull/11428
- **#12241**（2026-11-05）延迟激活工具会改变会话中的系统提示词，已提出稳定化方案。
  https://github.com/zeroclaw-labs/zeroclaw/pull/12241
- **#12409**（2026-11-13）有界 agentic 子代理忽略调用方显式 `always_ask`，risk:high、domain:security，属安全相关语义缺陷。
  https://github.com/zeroclaw-labs/zeroclaw/pull/12409
- **#10114**（2026-08-19 创建，已接近 4 个月）`max_tool_result_chars` 固定默认值问题持续待解。
  https://github.com/zeroclaw-labs/zeroclaw/issues/10114
- **#13127**（2026-12-07）firmware lockfile 的 serde_json 尚未升级，安全修复未闭环。
  https://github.com/zeroclaw-labs/zeroclaw/issues/13127

**维护者建议**：优先处理 S1 的 #13134 与安全闭环的 #13127；同时对 47 条待合并 PR 进行分流，尤其是 10 月创建、标记 risk:high 的 #11712/#11990/#11999，避免长期挂起。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*