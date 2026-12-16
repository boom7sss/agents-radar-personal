# OpenClaw 生态日报 2026-12-16

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-16 11:44 UTC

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

# OpenClaw 项目动态日报 · 2026-12-16

> 数据口径：过去 24 小时 GitHub Issues 更新 500 条（新开/活跃 263，已关闭 237）；PR 更新 500 条（待合并 255，已合并/关闭 245）；新版本 4 个。

---

## 1. 今日速览

- 项目处于**高活跃、高强度维护窗口**：单日 500 条 Issue 与 500 条 PR 流动，关闭率接近 47%–49%，说明积压在被实际消化而非单纯堆积。
- 当日发布 4 个版本（2 个稳定版 + 2 个 beta），节奏密集；稳定版 2026.12.12 统计包含 2,017 commits、1,278 PR、200 contributors，属于大体量发布。
- 讨论重心集中在**会话状态持久化、消息丢失、Gateway 内存/进程稳定性**三类问题上，其中 P0/P1 级 open Issue 仍有多条未闭环。
- 当日新开 PR 以 vincentkoc 的文档/配置重构与测试补充为主（doctor 迁移说明、模型 profile 单一来源），**合并/关闭 PR 的具体列表未在本次数据中出现**，见下方说明。
- 整体健康度评估：**贡献活跃度优秀，稳定性治理压力偏大**——存在多条长期挂起的 P0/P1 缺陷与安全相关功能请求。

---

## 2. 版本发布

### v2026.12.15-beta.2（beta）
- **交付确认重试去重**：当 delivery check 仍在重试时，OpenClaw 等待结果，而不是向用户重复发送一份回复。([#201525](https://github.com/openclaw/openclaw/pull/201525)，致谢 @etzelm)
- **命名会话定时任务回传**：在命名会话中运行的 scheduled jobs，现在会把执行结果与失败告警发回到创建该任务的聊天中。

### v2026.12.15-beta.1（beta）
- **iPhone Side Chat**：可从已保存的聊天中打开 Side Chat 就不打断 agent 工作的前提下提问。([#220405](https://github.com/openclaw/openclaw/pull/220405)，关联 [#220404](https://github.com/openclaw/openclaw/pull/220404)，致谢 @vyctorbrzezowski)
- **ACP 运行中纠偏**：在 ACP agent 工作期间发送 correction，可在任务中途被采纳执行。

### v2026.12.13（稳定）
- **自定义日志脱敏与内置凭据掩码并存**：自定义 log redaction patterns 现在与内置凭据掩码协同生效，而非替换后者。([#218066](https://github.com/openclaw/openclaw/issues/218066)，相关 [#218030](https://github.com/openclaw/openclaw/issues/218030)，致谢 @anmol0b 与 @jesse-merhi)
- **主会话提醒归属保持**：即使有另一个被允许的发送者发起私聊，main-session reminders 仍归 owner。

### v2026.12.12（稳定，发布说明原文被截断）
- 发布规模：**2,017 commits · 1,278 PRs · 200 contributors**。
- 发布说明与 changelog 内容相同、以两种格式提供，链接指向 docs.openclaw.ai 版本说明页（原始材料中 URL 不完整）。

**破坏性变更 / 迁移注意事项**：今日所列 release notes 摘录中未明确标注破坏性变更。可观测的迁移信号来自同期文档类 PR：#224744（doctor 说明 sender policy key 迁移，指出旧写入器接受不带前缀的 sender ID）、#224741（说明旧音频命令如何被保留）、#224740（区分插件 DM 修复与已退役设置）。升级前建议同步阅读对应 doctor 迁移文档。

---

## 3. 项目进展

> ⚠️ **数据缺口**：本次提供的 PR 列表仅包含 **20 条评论数最多的 OPEN 状态 PR**，未包含当日已合并/已关闭 PR 的明细，因此无法逐条点名今日合并的重要改动。以下为当日活跃 PR 中推进方向明确、接近可合入状态者。

| PR | 状态标签 | 推进内容 |
|---|---|---|
| [#224739](https://github.com/openclaw/openclaw/pull/224739) `fix(plugins): never delete extensions root during uninstall` | 关闭 #224738 | **高危修复**：`plugins uninstall <id>` 在插件安装路径记录异常时会递归删除整个 `<stateDir>/extensions` 目录，连带清除其他已安装插件 |
| [#224722](https://github.com/openclaw/openclaw/pull/224722) `fix: keep failed first saves from leaving partial files` | P2 · impact:data-loss | 卷空间不足时 `write` / `apply_patch` 报错却留下前 16 KiB 残文件，污染后续重试 |
| [#223597](https://github.com/openclaw/openclaw/pull/223597) `improve: keep trajectory capture from blocking other sessions' saves` | P2 · proof: sufficient · XL | 把 trajectory 采集从共享 SQLite 写入器迁到 per-session 私有日志，解除跨会话写阻塞 |
| [#222652](https://github.com/openclaw/openclaw/pull/222652) `fix: stop Matrix history reads from repeating the first page` | P2 · diamond lobster | Matrix 历史读取忽略 `pageToken` 导致重复首页（关闭 #222642） |
| [#224737](https://github.com/openclaw/openclaw/pull/224737) `perf(gateway): reuse resolved credentials and plugins for model streaming edits` | gateway | 切换流式开关时重复解析凭据、按 workspace 重复加载插件（7 workspace = 7 次插件加载） |
| [#224714](https://github.com/openclaw/openclaw/pull/224714) `load shared chat attachments when someone opens the page` | 关联 #192547 | 延迟初始化 public chat attachment 代码，降低 Gateway 启动内存 |
| [#211192](https://github.com/openclaw/openclaw/pull/211192) `fix: ship license files and notices in npm plugin packages` | P2 · 超宽标签 | 104 个已发布插件包中 103 个缺少许可证声明与许可文本 |
| [#224710](https://github.com/openclaw/openclaw/pull/224710) / [#224709](https://github.com/openclaw/openclaw/pull/224709) / [#224734](https://github.com/openclaw/openclaw/pull/224734) | P3 / P3 / P2 | 将 Mistral Small 4、Tencent TokenHub HY4、Moonshot Kimi K3.1 Pro 的推理默认值收敛到 embedded chat profile 单一来源 |
| [#224742](https://github.com/openclaw/openclaw/pull/224742) | — | cache trace 在关闭 message/prompt/system 采集后仍记录完整 tool arguments，改为省略内部参数 |

**整体向前幅度判断**：当日 PR 以「小型修复 + 测试/文档补强」为主（多数 size XS/S），方向集中在**数据安全（卸载误删、残文件、许可证）、写入路径隔离、启动内存与凭据解析性能**三条线，属于稳定性收敛期而非功能扩张期。

---

## 4. 社区热点

| 排名 | Issue | 状态 | 评论 | 👍 | 链接 |
|---|---|---|---|---|---|
| 1 | OpenClaw 2026.9.5 把稳定环境变成 8 小时故障恢复 | CLOSED | 43 | 1 | [#153257](https://github.com/openclaw/openclaw/issues/153257) |
| 2 | 短期回忆条目夜间被驱逐，dreaming 深阶段永不晋升 | OPEN | 36 | 0 | [#150635](https://github.com/openclaw/openclaw/issues/150635) |
| 3 | 受限 ARM64 主机上降低 Gateway 启动内存 | OPEN | 32 | 0 | [#192547](https://github.com/openclaw/openclaw/issues/192547) |
| 4 | 大会话上下文读取在应用模型上下文限制前扫描完整 transcript | OPEN P1 | 29 | 0 | [#185111](https://github.com/openclaw/openclaw/issues/185111) |
| 5 | Prompt cache：持久会话重写前缀的五种方式（实测 21.3M cache-write tokens） | OPEN | 25 | 0 | [#143017](https://github.com/openclaw/openclaw/issues/143017) |
| 6 | 显式多 agent 归属下 AgentSelectionRequiredError 刷屏日志 | OPEN | 24 | 0 | [#126360](https://github.com/openclaw/openclaw/issues/126360) |
| 7 | 卡死的 agent-DB 资源使所有 agent 回复失败，需重启 gateway | OPEN **P0** | 21 | 0 | [#157325](https://github.com/openclaw/openclaw/issues/157325) |
| 8 | Write 工具缺少 append 模式——隔离 cron 会话摧毁共享文件 | OPEN | 20 | 1 | [#40001](https://github.com/openclaw/openclaw/issues/40001) |

**诉求分析**
- **#153257 的高评论量（43）与已关闭状态**：一次升级引发的长时间故障恢复，评论热度反映了版本升级风险沟通的用户情绪，而非技术讨论深度。
- **#192547 与 #224714 形成闭环迹象**：ARM64 内存议题（32 评论）已有对应 PR 落地延迟初始化路径，属于热点被有效承接的正面案例。
- **#143017 / #126360 / #127195 均来自同一批深度用户**（@abacha、@ctbritt），特征是可复现、带生产数据证据的报告，但长期停留在 `clawsweeper:no-new-fix-pr`，说明**高质量复现报告缺少接手的实现者**是当前瓶颈。
- **#40001（2026-03 创建，仍 OPEN）**：`write` 工具无 append 模式导致 cron 覆盖共享 `memory/YYYY-MM-DD.md`，是持续伤害数据的老问题。

**PR 讨论度**：PR 列表的评论字段全部为 `undefined`，无法按评论数排序；按标签宽度看，[#211192](https://github.com/openclaw/openclaw/pull/211192) 标签覆盖 16 个 channel 与 40+ extension，是当日影响面最广的 PR。

---

## 5. Bug 与稳定性

### P0 — 全局阻断
| Issue | 摘要 | Fix PR |
|---|---|---|
| [#157325](https://github.com/openclaw/openclaw/issues/157325) | 卡死的 agent-DB 资源使**所有** agent 回复失败并退化为通用失败文案，直到 Gateway 重启（Windows Server，2026.9.6 eb377ac） | 未见 |
| [#152275](https://github.com/openclaw/openclaw/issues/152275) | 插件替换 commit 成功但 channel 激活失败后，Gateway 停止提供模型目录与回复分发，需重启 | 未见 |

### P1 — 严重性能 / 数据风险
| Issue | 摘要 | Fix PR |
|---|---|---|
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | 保留 231,865 事件的 Telegram 会话反复触发 19–25 秒 `session context snapshot read`（2026.9.9） | 未见 |
| [#182369](https://github.com/openclaw/openclaw/issues/182369) | Gateway RSS 以约 0.1 GiB/h 速度 off-heap 增长，内部 `rss_threshold` 监控从不触发（2026.9.8 与 2026.10.6） | 未见 |

### P2 — 行为缺陷（含部分已关闭）
| Issue | 摘要 | Fix / 状态 |
|---|---|---|
| [#150635](https://github.com/openclaw/openclaw/issues/150635) | 512 条上限导致 nightly 驱逐已召回条目，dreaming deep phase 从不晋升 | `linked-pr-open` |
| [#155119](https://github.com/openclaw/openclaw/issues/155119) | subagent 完成时最终答案丢失（`truncated-by-retention` stub）、重复 settle 事件、`deliveryStatus` 卡 pending | 未见 |
| [#112638](https://github.com/openclaw/openclaw/issues/112638) | `session.maintenance` enforce 模式下 thread/channel/topic 条目不受回收，`maxEntries`/`maxDiskBytes` 被静默突破 | 未见 |
| [#141172](https://github.com/openclaw/openclaw/issues/141172) | run 在首次 session commit 前死亡会永久泄漏 `agent.run.started`，trajectory flush 外键失败 | 未见 |
| [#160494](https://github.com/openclaw/openclaw/issues/160494) | 绑定持久会话的 cron run 在会话轮换时被准入拒绝，scheduler 每次重试重复同一拒绝 | 未见 |
| [#161158](https://github.com/openclaw/openclaw/issues/161158) | `gateway restart` 实际成功却报硬失败且退出码 0；60s readiness 预算硬编码不可配置 | 未见 |
| [#171831](https://github.com/openclaw/openclaw/issues/171831) | **Windows 回归**：2026.10.2 vs 2026.9.4 启动 320s vs 55s，单轮事件循环阻塞 112s，`pluginState.register` 事务 173s | 未见 |
| [#74586](https://github.com/openclaw/openclaw/issues/74586) | AM embedded run 中止 `memory_search` 调用，误判为 timeout | 未见 |
| [#192688](https://github.com/openclaw/openclaw/issues/192688) | Telegram 群组中空 final 会把 "OpenClaw couldn't finish this request" 发到群里而非保持静默 | 未见 |
| [#138990](https://github.com/openclaw/openclaw/issues/138990) | 前台 WebChat 长任务缺少运行时强制 checkpoint 与有界 yield | 产品决策待定 |
| [#126360](https://github.com/openclaw/openclaw/issues/126360) | `agents.ownership: "explicit"` 下 logbook 插件 / Control UI 全局 RPC / system-agent turn 无 agentId 目标，日志被 `AgentSelectionRequiredError` 淹没 | 未见 |
| [#143017](https://github.com/openclaw/openclaw/issues/143017) | 持久会话前缀重写导致 21.3M cache-write tokens；`not-repro-on-main` | 未见 |
| [#127195](https://github.com/openclaw/openclaw/issues/127195) | 11 个文件 16 处抛出字节完全相同的 `Session "<key>" changed while starting work. Retry.`，无 reason code | `linked-pr-open` |

### P3 / 已关闭
- [#130247](https://github.com/openclaw/openclaw/issues/130247)：cron 任务无 `--until` / `--max-runs`，job state 无累计运行计数器。
- [#140213](https://github.com/openclaw/openclaw/issues/140213)：允许多个 policy alias 解析到同一配置模型（提案待产品决策）。
- [#143375](https://github.com/openclaw/openclaw/issues/143375) **[CLOSED]**：`pdf` 工具在打开文档前被 vision model 门控，扫描版 PDF 在无模型时不可达。
- [#136271](https://github.com/openclaw/openclaw/issues/136271) **[CLOSED]**：msteams 频道文件上传需动态解析团队 SharePoint site，而非硬编码 `sharePointSiteId`。
- [#130257](https://github.com/openclaw/openclaw/issues/130257)：Tasks ledger 不记录委派 ACP run 的 token/cost（父轮 $0.04 vs 子 $14.14），子任务花费不可归因。

**可同日关联的修复 PR**：[#224739](https://github.com/openclaw/openclaw/pull/224739)（卸载误删，与安全/数据损失相关，建议优先评审）、[#224722](https://github.com/openclaw/openclaw/pull/224722)（残文件）、[#222652](https://github.com/openclaw/openclaw/pull/222652)（Matrix 分页）、[#223597](https://github.com/openclaw/openclaw/pull/223597)（trajectory 写阻塞）。

---

## 6. 功能请求与路线图信号

| 需求 | Issue | 判断 |
|---|---|---|
| **exec-approvals 支持 denylist**（allow-all-except-X 策略） | [#6615](https://github.com/openclaw/openclaw/issues/6615) 👍8 — **CLOSED**，标签含 `needs-security-review` | 安全策略方向的高票请求；关闭但未在本期数据中显示实现 PR，建议核对其最终处置方式 |
| **文件系统沙箱配置 `tools.fileAccess`** | [#7722](https://github.com/openclaw/openclaw/issues/7722) 👍4 — **CLOSED** | 与 #6615 同属权限边界诉求；`allowedPaths` 配置示例已给出，属可预期落地项 |
| **Active Memory 委托升级决策给 plugin provider** | [#151178](https://github.com/openclaw/openclaw/issues/151178) — `linked-pr-open` | 已有 PR 关联，**较可能进入下一版本** |
| **集中化 chat-session 命名 + 定义 subagent 会话生命周期与跨频道持久化** | [#103067](https://github.com/openclaw/openclaw/issues/103067) 👍1 | 与 ACP/subagent 命名混乱问题绑定，属架构级需求，需产品决策 |
| **Android 通知 QoL**（会话感知告警、来源标签、跨设备抑制） | [#143387](https://github.com/openclaw/openclaw/issues/143387) | **提案已被作者明确放弃**（2026-11-16 更新：不再推进实现或 PR），不建议排期 |
| **cron 生命周期控制**（`--until` / `--max-runs` / 累计计数） | [#130247](https://github.com/openclaw/openclaw/issues/130247) | 与 #160494（cron 会话轮换被拒）叠加，暴露 scheduler 缺少成熟的生命周期模型，宜合并设计 |
| **大任务有界执行**（checkpoint + clean yield） | [#138990](https://github.com/openclaw/openclaw/issues/138990) | 与 #185111 超时会话读取问题同源，均指向长任务缺少运行时护栏 |
| **write 工具 append 模式** | [#40001](https://github.com/openclaw/openclaw/issues/40001) | 数据损失类需求 + 已有 20 条评论，成本低、收益直接，值得优先纳入 |
| **委派 ACP run 的成本归因** | [#130257](https://github.com/openclaw/openclaw/issues/130257) | 子任务花费从 $0.04 到 $14.14 不可归因，对多 agent 用量治理是硬需求 |

**下一版本纳入可能性排序（基于已有 PR 关联度）**：链路已打通或已有实现者 > 单一模块小改动（#40001、#130257、#130247）> 需产品决策（#103067、#138990、#112638 语义）> 已放弃（#143387）。

---

## 7. 用户反馈摘要

**真实痛点**
1. **升级风险与回退能力**：用户明确表示"后悔升级到 2026.9.5"，一次升级演变为 8 小时故障恢复（[#153257](https://github.com/openclaw/openclaw/issues/153257)）；结合 Windows 上 320s vs 55s 启动回归（[#171831](https://github.com/openclaw/openclaw/issues/171831)），跨版本稳定性是用户信心的主要消耗点。
2. **静默数据损坏**：cron/隔离会话覆盖共享 `memory/YYYY-MM-DD.md`（[#40001](https://github.com/openclaw/openclaw/issues/40001)）、失败保存留下 16 KiB 残文件（[#224722](https://github.com/openclaw/openclaw/pull/224722)）、卸载插件误删整个 extensions 目录（[#224739](https://github.com/openclaw/openclaw/pull/224739)）——三者共同特征是**报错但不保护数据**。
3. **可观测性不足**：16 处调用点抛出完全相同的报错字符串（[#127195](https://github.com/openclaw/openclaw/issues/127195)）、内部内存监控在 off-heap 泄漏时不触发（[#182369](https://github.com/openclaw/openclaw/issues/182369)）、`gateway restart` 报失败却退出 0（[#161158](https://github.com/openclaw/openclaw/issues/161158)）。用户反复卡在"生产输出无法定位原因"。
4. **成本不可见**：单轮 token 缓存写入实测 21.3M，委派子 run 花费不可归因（[#130257](https://github.com/openclaw/openclaw/issues/130257)）。

**典型使用场景**
- 自托管 Gateway 作为 systemd / LaunchAgent / Windows Scheduled Task 服务，单用户部署，接 Discord、Telegram、Mattermost 等频道，运行约 50 个 cron job，其中大量派生隔离 agent 会话（[#182369](https://github.com/openclaw/openclaw/issues/182369)）。
- 受限硬件：1 GiB / 768 MiB cgroup、单核无 swap 的 ARM64 主机（[#192547](https://github.com/openclaw/openclaw/issues/192547)）；OL9 ARM64 + rootful Podman Quadlets（[#130247](https://github.com/openclaw/openclaw/issues/130247)）。
- 多 agent 显式归属配置：`agents.ownership: "explicit"`，6 个 agent（[#126360](https://github.com/openclaw/openclaw/issues/126360)）。

**用户态度**
- **满意**：记忆召回 store、dreaming 多阶段架构、Active Memory 双通道设计均有用户评价为"sound"，用户愿意在其上做进一步提案而非抱怨。
- **不满意**：`.clawsweeper` 流程要求 live repro 而用户无法从 release 安装提供（[#160494](https://github.com/openclaw/openclaw/issues/160494)、[#141172](https://github.com/openclaw/openclaw/issues/141172)），用户明确表示"不会猜测 guard 名称"——**问题定位与责任边界的摩擦**正在成为新的用户挫败来源。
- 积极信号：当日发布的 Side Chat（iPhone）、ACP 中途纠偏、reminder 归属保持、日志自定义脱敏并存等改进，直接对应用户高频使用场景（移动端不打断工作、长时间 agent 运行的干预）。

---

## 8. 待处理积压

**长期未闭环的高优先级 Issue**

| Issue | 创建 | 停留 | 严重度 | 卡点 |
|---|---|---|---|---|
| [#40001](https://github.com/openclaw/openclaw/issues/40001) `write` 无 append 模式摧毁共享文件 | 2026-03-08 | ~9 个月 | P2 · data-loss | `stale`、`needs-maintainer-review`、`no-new-fix-pr` |
| [#74586](https://github.com/openclaw/openclaw/issues/74586) memory_search 被中止误判 timeout | 2026-04-29 | ~7.5 个月 | P2 | `needs-info`（版本停留在 2026.4.26） |
| [#112638](https://github.com/openclaw/openclaw/issues/112638) maintenance 上限被静默突破 | 2026-07-22 | ~5 个月 | P2 · session-state | `needs-maintainer-review` + `needs-product-decision` |
| [#103067](https://github.com/openclaw/openclaw/issues/103067) 会话命名与 subagent 生命周期定义 | 2026-07-09 | ~5 个月 | P2 · session-state | 需产品决策 |
| [#126360](https://github.com/openclaw/openclaw/issues/126360) 多 agent 下 Error 刷屏 | 2026-08-19 | ~4 个月 | P2 · diamond lobster | `source-repro` 已具备，缺实现者 |
| [#127195](https://github.com/openclaw/openclaw/issues/127195) 16 处同构错误无 reason code | 2026-08-21 | ~4 个月 | P2 · diamond lobster | 已有 `linked-pr-open`，需推动评审 |
| [#130247](https://github.com/openclaw/openclaw/issues/130247) cron 无结束条件 | 2026-08-26 | 近 4 个月 | P3 | 需产品决策 |
| [#130257](https://github.com/openclaw/openclaw/issues/130257) 委派 run 成本不可归因 | 2026-08-26 | 近 4 个月 | P2 · lobseter | `fix-shape-clear`、无 PR |
| [#141172](https://github.com/openclaw/openclaw/issues/141172) `agent.run.started` 泄漏 | 2026-09-07 | ~3 个月 | P2 · session-state | 需要在 main 上追 source |
| [#150635](https://github.com/openclaw/openclaw/issues/150635) dreaming deep phase 永不晋升 | 2026-09-17 | ~3 个月 | P2 · data-loss | `linked-pr-open`，36 评论 |
| [#157325](https://github.com/openclaw/openclaw/issues/157325) **P0** agent-DB 卡死全军覆没 | 2026-09-24 | 近 3 个月 | **P0 · message-loss** | `impact:ux-release-blocker`，无 fix PR |
| [#160494](https://github.com/openclaw/openclaw/issues/160494) cron 会话轮换准入拒绝循环 | 2026-09-28 | 近 3 个月 | P2 · message-loss | `needs-info` |
| [#182369](https://github.com/openclaw/openclaw/issues/182369) **P1** Gateway RSS 持续泄漏 | 2026-10-24 | ~2 个月 | **P1 · crash-loop** | 无 fix PR，监控失效 |
| [#185111](https://github.com/openclaw/openclaw/issues/185111) **P1** 大会话读取 19–25s | 2026-10-26 | ~2 个月 | **P1 · ux-friction** | `source-repro` 已具备 |
| [#192547](https://github.com/openclaw/openclaw/issues/192547) ARM64 Gateway 启动内存 | 2026-11-04 | ~6 周 | P2 · crash-loop | 已有 [#224714](https://github.com/openclaw/openclaw/pull/224714) 部分缓解 |

**待评审 PR（`status: 👀 ready for maintainer look`）**
- [#211192](https://github.com/openclaw/openclaw/pull/211192) 插件 npm 包补发许可证（2026-12-03 创建，已 13 天，影响 103/104 个已发布插件，P2）
- [#223597](https://github.com/openclaw/openclaw/pull/223597) trajectory 采集写入隔离（2026-12-15，XL 体积）
- [#222652](https://github.com/openclaw/openclaw/pull/222652) Matrix 分页（2026-12-14，XS 体积，修复明确）
- [#224710](https://github.com/openclaw/openclaw/pull/224710)、[#224709](https://github.com/openclaw/openclaw/pull/224709) 模型 reasoning 默认值收敛（同批 P3，可打包评审）

**给维护者的排序建议**
1. **最紧急**：[#157325](https://github.com/openclaw/openclaw/issues/157325)（P0，已近 3 个月，标记为 release blocker 但无 fix PR）与 [#182369](https://github.com/openclaw/openclaw/issues/182369)（P1，内存泄漏且监控失效）。
2. **最高性价比**：[#224739](https://github.com/openclaw/openclaw/pull/224739)（卸载误删整目录）、[#211192](https://github.com/openclaw/openclaw/pull/211192)（合规缺口，包已发布 13 天）。
3. **最高杠杆**：[#40001](https://github.com/openclaw/openclaw/issues/40001) —— 9 个月的 data-loss 老账，append 模式改动面小。
4. **流程改进**：多条带 `source-repro` 的 diamond/platinum 级报告因"要求 live repro 但用户无法从 release 提供"而停滞（[#160494](https://github.com/openclaw/openclaw/issues/160494)、[#141172](https://github.com/openclaw/openclaw/issues/141172)、[#143017](https://github.com/openclaw/openclaw/issues/143017)），建议给出可由外部用户配合完成的复现协议。

---

*本报告仅基于所提供的 GitHub 数据生成；PR 评论数、已合并 PR 明细及部分 release note 正文在原始材料中缺失或被截断，相关结论已按可得信息给出并标注。*

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比报告（2026-12-16）

> 数据口径：仅基于本次提供的 12 个项目过去 24 小时 GitHub 动态摘要。部分项目的 PR 评论数、已合并 PR 明细在原始材料中缺失，相关结论已按可得信息给出。

---

## 1. 生态全景

个人 AI 助手与自主智能体生态呈现明显的**梯队分层**：OpenClaw、Hermes Agent、CoPaw、ZeroClaw 形成高吞吐的第一梯队（单日 Issue+PR 流动量各在 70–1000 条量级），NanoBot、NanoClaw、LobsterAI 处于中高活跃的第二梯队，PicoClaw、Moltis 进入低活跃维护期，NullClaw、IronClaw、TinyClaw、ZeptoClaw 今日完全静默。**整体重心已从功能扩张转向稳定性收敛**——高活跃项目的当日议题几乎全部围绕数据完整性、会话状态持久化、渠道错误可诊断性与安全护栏生效性，而非新能力交付。**合并吞吐普遍是瓶颈**：ZeroClaw 待合并 49 条对当日合并 1 条、Hermes Agent 待合并 45 条对合并 5 条、OpenClaw 多条 P0/P1 挂起近 3 个月无 fix PR。跨项目最突出的共性风险是**「静默失败」**——报错但不保护数据、失败但无 reason code、监控不触发，这已成为用户信任的主要消耗点。

---

## 2. 各项目活跃度对比

| 项目 | Issues 更新 | PR 更新 | 待合并 / 已合并·关闭 | Release | 健康度评估 |
|---|---|---|---|---|---|
| **OpenClaw** | 500（新开/活跃 263，关闭 237） | 500（待合并 255，合并/关闭 245） | 255 / 245 | 4（2 稳定 + 2 beta） | **活跃度优秀，稳定性治理压力大**：多条 P0/P1 长期无 fix PR |
| **ZeroClaw** | 50（48 新开/活跃，2 关闭） | 50（49 待合并，1 合并/关闭） | 49 / 1 | 0 | **高提交、低吞吐**：S0 安全契约缺口积压数月，通道类 XL PR 排队 |
| **Hermes Agent** | 50（48 新开/活跃，2 关闭） | 50（45 待合并，5 合并/关闭） | 45 / 5 | 1 canary | **活跃度高，合并吞吐不足**：Desktop 重设计回归为主线，无 P0/P1 |
| **CoPaw** | 37（22 新开/活跃，15 关闭） | 43（23 待合并，20 合并/关闭） | 23 / 20 | 0 | **吞吐均衡，风险面未闭环**：安全治理 (#9243/#9244) 与上下文失控 (#9295) OPEN |
| **LobsterAI** | 1 新开 | 23（6 待合并，17 关闭/合并） | 6 / 17 | 0 | **高频提交、快速收敛**：6 条待合并全为安全加固，需优先评审 |
| **NanoBot** | 17（15 新开/活跃，2 关闭） | 15（4 待合并，11 合并/关闭） | 4 / 11 | 0 | **反馈闭环快**：当日提出当日修复（#7370→#7371），渠道缺陷反复出现 |
| **NanoClaw** | 5（3 新开/活跃，2 关闭） | 13（8 待合并，5 合并/关闭） | 8 / 5 | 0 | **防守性工程推进明显**：数据丢失修复已闭环，#2651 已挂 200 天 |
| **PicoClaw** | 0 | 3（1 待合并，2 关闭） | 1 / 2 | 0 | **低活跃、审阅容量不足**：#3502 竞态修复无人审阅，#1550 悬置 9 个月关闭 |
| **Moltis** | 1 新开 | 1（关闭） | 0 / 1 | 0 | **低活跃、安全债清理**：CodeQL 告警批次已关闭，#1395 无 fix PR |
| **NullClaw / IronClaw / TinyClaw / ZeptoClaw** | 0 | 0 | — | 0 | 过去 24 小时无活动 |

**关键读数**：OpenClaw 单日流动量（Issue 500 + PR 500）约为第二梯队（ZeroClaw / Hermes 各 100）的 **10 倍**，约为 CoPaw（80）的 **12 倍**；其当日关闭/合并合计量（约 482）也约为 Hermes（7）的 **69 倍**、ZeroClaw（3）的 **160 倍**，显示合并吞吐的绝对规模差异远超活跃量差异。

---

## 3. OpenClaw 在生态中的定位

**优势**
- **规模与吞吐的绝对领先**：单版本发布（v2026.12.12）包含 2,017 commits、1,278 PR、200 contributors，是本次数据中唯一具备"大体量发布"特征的项目；单日 4 个 release（2 稳定 + 2 beta）的发布节奏也独此一家。
- **关闭率实质健康**：Issue 关闭率约 47%、PR 合并/关闭率约 49%，说明积压在真实消化，而非单纯堆积——这在本次对比的 12 个项目中是唯一能给出"高吞吐 + 高消化率"双指标的项目。
- **contributor 与版本覆盖面**：插件生态规模可由 #211192 侧面印证——**104 个已发布插件包**（其中 103 个缺许可证声明），这是当前生态中唯一披露插件包体量的项目。

**技术路线差异**
- **以 Gateway 为中心的多通道运行时**：自托管 Gateway 作为 systemd / LaunchAgent / Windows Scheduled Task 服务，接 Discord / Telegram / Mattermost 等频道，典型部署规模为约 50 个 cron job + 多派生隔离 agent 会话（#182369）。
- **记忆与 dreaming 多阶段架构 + Active Memory 双通道设计**（#150635、#151178），并获得用户正面评价，是与 Hermes（delegation/Kanban）、CoPaw（QwenPaw 本地模型 + 插件）明显不同的记忆观。
- **ACP 深度集成**：ACP 运行中纠偏（beta.1）、ACP 中途转向，是路线图中对 agent 可干预性的投入方向。
- **移动端延伸**：iPhone Side Chat（beta.1）对应"不打断 agent 工作的前提下提问"，是本次对比中唯一在移动端做侧问交互的项目。

**社区规模对比**
- 单条 Issue 最高评论数 43（#153257），最高 👍 仅 1—8 条量级（#6615 为 👍8），而 Hermes 最高 18 评论 / 5 👍、ZeroClaw 最高 19 评论、NanoBot 最高 6 评论 / 4 👍。**三者处于同一互动量级**，说明 OpenClaw 的领先体现在**提交吞吐与贡献者数量**，而非单条议题的讨论深度。个人贡献者以 vincentkoc（文档/配置重构）、@etzelm、@vyctorbrzezowski、@anmol0b、@jesse-merhi 为代表；反馈主力是 @abacha、@ctbritt 等带生产数据证据的深度用户。

**短板**：P0 #157325（agent-DB 卡死致所有 agent 回复失败，近 3 个月无 fix PR）与 P1 #182369（Gateway RSS 泄漏且内部监控不触发）仍开放，是健康度上最薄弱的一环。

---

## 4. 共同关注的技术方向

### 4.1 静默失败与错误可诊断性（涉及最多项目）
| 项目 | 具体诉求 |
|---|---|
| OpenClaw | #127195：11 个文件 16 处抛出字节完全相同的 `Session "<key>" changed while starting work. Retry.`，无 reason code；#161158：`gateway restart` 成功却报硬失败且退出码 0；#182369：内部 `rss_threshold` 监控从不触发 |
| CoPaw | #9172：QQ 入站附件下载失败静默吞掉，日志无任何 ERROR/WARNING；#8092：`data_inspection_failed` 被归类为 bad_request，导致无重试无 fallback；#9303：raw `no_active_turn` toast 无回退 |
| ZeroClaw | #9421：不完整终止响应被报告为成功；#11572：plan 持久化失败被伪装成空计划；#9333：ACP 失败回合切换会话后消失 |
| NanoClaw | #4588：`--name=value` 后全部内容被当作 key，可选 flag 静默丢失、无错误提示 |
| Hermes Agent | #144385：Desktop「Update backend」误报失败（6 分钟 UI 截止 vs 30 分钟 drain）；#170860：已渲染消息在后台 review 中断后静默消失 |
| PicoClaw | #3502：send-on-closed-channel 竞态导致 teardown/重启期间 panic 或消息丢失 |

### 4.2 数据完整性：附件同名覆盖、写路径不保护数据
- **NanoBot 三通道同源缺陷**：WeCom #7374、QQ #7373（并发共用 `.part` 临时文件）、飞书 #7372（post 富文本同名附件同路径）均因附件落盘未做唯一化命名，导致第一条消息拿到第二个文件或文件丢失。
- **OpenClaw 三条同源**：#40001 `write` 工具缺 append 模式导致 cron 覆盖共享 `memory/YYYY-MM-DD.md`（挂起 ~9 个月）；#224722 卷空间不足时留下 16 KiB 残文件污染重试；#224739 `plugins uninstall` 递归删除整个 `<stateDir>/extensions` 目录。共同特征是"报错但不保护数据"。
- **NanoClaw #4605**：更新失败重试 cutover 可能恢复旧快照并丢失新消息（已有修复 #4683 并关闭）。
- **Moltis #1395**：编辑配置值使文件权限从 644 变 600，破坏多用户/服务账户共享配置的部署。

### 4.3 长会话上下文完整性
- **OpenClaw** #185111（231,865 事件的 Telegram 会话反复触发 19–25 秒 snapshot read，P1）、#143017（21.3M cache-write tokens）、#138990（长任务缺运行时 checkpoint 与有界 yield）。
- **CoPaw** #9295：Compact 对中文密集上下文低估 5–7 倍，42 条消息累积 349 万 prompt tokens（模型窗口 262K 的 13 倍），连续 68 次请求失败、首 token 120s 超时，媒体回收挂在不准的 compact 判据之后。
- **Hermes Agent** #170984（compaction 误报终端调用已运行 exit 126）、#169910（execute_code 遇 `cd` 丢 Python 状态）、#170965（子任务 compact 后丢技能）、#157309（watch-pattern 回合运行并持久化但从不渲染）。
- **NanoClaw** #4384：两个宿主轮询每次全量重读会话历史（session DB 无裁剪），1s 交付轮询尤甚。

### 4.4 安全护栏"写了等于没写"
- **CoPaw** 最严重：#9243 四项安全设置完全无效（cron 绕过治理、`denied_tools` 不生效、`agent.json` 的 `security` 无效、`policy.yaml` 损坏）；#9244 Tool Guard 与治理规则失效（HIGH 级发现被覆盖、自定义规则漏 `append_file`、保存的规则路径漂移）——**均无关联 PR**。
- **ZeroClaw**：#9390 紧急停止仅写入 CLI 状态文件、运行时任何路径都不读取；#8279 `delegate` 绕过父工具白名单；#9647 知识图谱无按 agent 归属隔离；#9816 anthropic provider 记录 `cost_usd: 0.0` 使日/月预算上限永不触发。
- **OpenClaw** #6615 exec-approvals 支持 denylist（👍8，已关闭但未显示实现 PR）、#7722 `tools.fileAccess` 文件系统沙箱。
- **LobsterAI** 六条待合并 PR 全为防御性输入校验：#3443 URL 内嵌凭据入配置与日志（`https://user:secret@host/mcp` 原样写入）、#3446 NIM 二维码登录对象型 token 变 `[object Object]` 被当有效凭据、#3445 浏览器批注字段无长度截断进入 prompt、#3444 工具过滤 `{}` 变 `[object Object]` 被保留为工具名。
- **NanoClaw** #4686 集成技能 `SKILL.md` 要求把 service account JSON 直接粘贴进对话提示（add-gchat 第 91–96 行）。

### 4.5 凭据与配置可预测性
- **Hermes Agent** #60313：Hermes Studio 读 AppData、CLI 读 `~/.hermes`，两处 `config.yaml` 来源导致 MCP OAuth 配置被静默忽略；#59773 浏览器引擎不继承全局 `proxy`（而 `web_search`/`web_extract`/`curl` 已正确继承）。
- **CoPaw** #9253：SiliconFlow 内置 provider 硬编码 `api_key_prefix="sk-"` 拒绝官方 `pk-` 密钥。
- **NanoBot** #7380：`config.json` 带 UTF-8 BOM 被拒绝（Windows 编辑器场景易触发）。
- **OpenClaw** #218066：自定义 log redaction patterns 与内置凭据掩码协同生效（稳定版已交付）；#224742 cache trace 在关闭 message/prompt/system 采集后仍记录完整 tool arguments。

### 4.6 渠道状态上报与协议能力矩阵
- **NanoBot**：#7378 Matrix 密码登录失败后状态仍显示 "running" 但无同步任务；#7379 Mattermost 有历史回复的线程中首次 `@bot /trigger` 被当普通聊天；#7376 Email `postAction: "move"` 且 mailbox 为空时 setup 误报可启用；#7354 Bedrock 将失败 tool call 以 `status: "success"` 回传模型；#7358 同轮复用 tool call ID 致工具结果被丢弃；#7365/#6584 图片在 `role: "tool"` 消息中的合规性不一致（DeepSeek 仅允许 `user` 携带图片）。分析结论：需要"provider 能力矩阵 + 消息重写"抽象层。
- **PicoClaw** #3482（stale 关闭）：Telegram tool-feedback 动画在已完成轮次后继续编辑消息、独立 sender 忽略 flood-control deadline。

### 4.7 可观测性与取证
- **ZeroClaw** #7462（19 评论，最高）：Windows 下 74 个测试失败——Unix 专用命令、路径语义、GBK 936 控制台编码，CI 未覆盖 Windows 是长期缺口。
- **NanoClaw** #4687：agent 容器 ID 从不记录，overlay rootfs 路径无法回溯到会话，主机 EDR/AV 告警无法映射回会话；#4692：openSUSE/SLES 主机无合并 CA bundle，Node 走 `NODE_EXTRA_CA_CERTS` 正常但 curl/git over HTTPS/Python 经 OneCLI 网关全部 TLS 失败。
- **OpenClaw** #130257：委派 ACP run 的 token/cost 不记录（父轮 $0.04 vs 子 $14.14），子任务花费不可归因。

---

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent | CoPaw | ZeroClaw | NanoBot | NanoClaw | LobsterAI | PicoClaw / Moltis |
|---|---|---|---|---|---|---|---|---|
| **功能侧重** | Gateway 多通道运行时 + 记忆/dreaming + ACP | Desktop 客户端（重设计）+ 多 profile 工作流 + 本地模型运行时 | 桌面端 + 本地模型（Flash/Piccolo）+ 多 provider 回退链 + 插件体系 | 自托管 runtime/daemon + OIDC 认证 + 通道扩展 | WebUI 打磨 + 多聊天渠道（Telegram/Matrix/Mattermost/Email/飞书/QQ/WeCom） | 容器化 agent + 技能文档 + CLI（`ncl`） | Cowork 会话 + 远程会话跨端 + HarmonyOS/iOS/Android/桌面多形态 | 极简维护：channel 生命周期、Telegram 健壮性 |
| **目标用户** | 单用户自托管、重度 cron 自动化（约 50 job） | 多 profile（约 7 个）+ 多项目（6 个）的重度桌面用户 | 个人开发者/重度自建，重度参与 beta 通道 + 容器部署 | 运维方视角：需要可验证的强制约束 | 团队共用单个 bot 的部署方 + 桌面/WebUI 用户 | 企业主机（EDR/AV/文件完整性监控）接入场景 | 家庭/熟人圈层真实使用 + 多端形态 | 少量定时/自动化任务 + 多通道优雅关闭 |
| **技术架构关键差异** | Gateway 为中心；共享 SQLite 写入器（trajectory 采集正迁 per-session 私有日志） | `hermes-serve` 与 dashboard 动作同 cgroup；本地模型运行时 window-pin/spill/多 GPU 预算 | QwenPaw 插件 manifest + provider 目录与能力基线；llama.cpp 共享运行时（升 v1.1.1） | 49 条待合并含 SimpleX/Zulip/webapp 多条 XL 通道 PR；OIDC 栈已在 v0.9.0 合并 | 客户端核心统一停止协调与序列逻辑；provider 适配器层 | derived-image reconcile + sandbox 镜像（v2026.11.0 hardened） | DSH profile 配置文件 + `@xterm/xterm` 终端控制器 | `pkg/channels/manager.go` 入队/关闭竞态 |
| **社区规模（可得指标）** | 200 contributors/版本；104 插件包；最高 43 评论 | 最高 18 评论、👍5；多条个人贡献者自有场景 PR | 最高 7 评论；12 模型回退链配置 | 最高 19 评论；S0 积压数月 | 最高 6 评论、👍4；团队级部署反馈 | 全部条目 0 评论、0 👍 | 最高 1 评论、👍0 | 全部 0 评论 |
| **成熟度特征** | 高吞吐 + 高消化率，但 P0 未闭环 | 迭代快但合并吞吐不足，canary 自动化发布 | 存量收敛为主，安全面未进合并通道 | 高提交低吞吐，安全契约缺口最突出 | 反馈闭环最快（当日提出当日修复） | 防御性工程推进，安全类 PR 长悬 | 提交快、安全 PR 待评审，无 tag | 审阅容量不足，外部贡献流失 |

---

## 6. 社区热度与成熟度分层

**第一层 · 快速迭代（高流动 + 合并吞吐不足）**
- **OpenClaw**：唯一消除"吞吐瓶颈"的项目（251 Issue + 245 PR 已关闭/合并），但仍有未闭环 P0/P1。核心挑战是稳定性治理而非活跃度。
- **Hermes Agent**：Desktop 重设计（2026-12-02 合并 `b62d59b`）后的回归治理阶段，社区以 #163051 为统一 tracker 协作（18 评论），待合并 45 条 + 无 P0/P1。
- **CoPaw**：进入存量收敛轮次（多个 2026-05–10 老 Issue 今日集中关闭），但 XL 队列（#9052/#9306/#9309/#9197/#9187 同时 OPEN）+ #5417 滞留近 6 个月暴露审阅吞吐问题。
- **ZeroClaw**：待合并 49 对合并 1，建议"先冻结新通道类大 PR，集中清理 #8279/#9647/#9390"。同时有明确的 v0.9.1 内核（OIDC 收尾 + Lucid 记忆后端退役迁 SQLite + 紧急停止契约）。
- **LobsterAI**：23 PR 更新 / 17 关闭，是密度最高的收敛节奏，且已落 stage 级能力（HarmonyOS 端、交互式终端）。

**第二层 · 质量巩固（活跃但以质量债偿还为主）**
- **NanoBot**：本日为"质量债 + 桌面/WebUI 打磨"，死代码清理 PR #7383 覆盖 77 文件 +178/-641；无新能力版本。
- **NanoClaw**：CI 门禁闭环（ESLint 实际执行 + 类型检查扩展至 `setup/` 与 `scripts/`）；数据丢失与安装缺陷已闭环。
- 二者共同特征：**无新能力版本、无功能 Issue，防御性工程推进明确**，是典型的巩固期。

**第三层 · 低活跃维护（审阅容量、贡献流失）**
- **PicoClaw**：Issues 0；#3502 竞态修复新建零互动；#1550 悬置 9 个月后关闭（聚合 4 个旧 PR #1442/#1435/#1434/#1430 状态不明）；#3482 以 stale 关闭。
- **Moltis**：1 Issue 1 PR；PR #1353 处理 CodeQL 全量告警但状态为 CLOSED 而非 MERGED，落地情况待确认。

**第四层 · 静默**
- **NullClaw、IronClaw、TinyClaw、ZeptoClaw**：过去 24 小时无活动。

---

## 7. 值得关注的趋势信号

**1. "错误分类驱动重试/降级"正在从体验问题升级为可用性硬需求**
CoPaw #8092（`data_inspection_failed` 被归类 bad_request 致 12 模型回退链完全不生效）、ZeroClaw #9421（不完整响应被标成功）、Hermes #170984（compaction 误报终端调用已运行）、OpenClaw #127195（16 处同构报错无 reason code）指向同一结论：**智能体失败后的策略消费能力取决于错误语义的粒度**。当前多数项目把错误当字符串而非结构化契约，导致重试、回退、降级全部失效。建议开发者在 provider/adapter 边界上定义 error taxonomy，而不是在调用点抛裸字符串。

**2. 安全开关的"可验证生效"比"存在"更重要**
CoPaw #9243/#9244 显示四项安全设置完全无效、Tool Guard 规则漂移、HIGH 级发现被覆盖；ZeroClaw #9390 紧急停止仅写 CLI 状态文件而运行时从不读取、#9816 预算上限永不触发；OpenClaw #6615（denylist）虽 👍8 但已关闭且未显示实现 PR。**这些不是发现漏洞的故事，而是"护栏没有验收测试"的故事**。对决策者的启示：安全策略的交付标准应包含"生效性测试"（例如 deny 路径必须有一条断言其被拒绝的回归测试），恰如 NanoClaw #4689 让已配置为 `error` 的 ESLint 规则真正在 CI 执行一样。

**3. 多模态不是"支持了"，而是"协议能力矩阵"问题**
NanoBot 三条高互动议题全部指向此根因：用户指出能听懂语音但不会说话（#4010，7 个月、6 评论、4 👍）；DeepSeek 仅允许 `user` 消息携带图片而 OpenAI 兼容路径出现 `role: "tool"` 带 `image_url`（#6584 已关闭 / #7365 同族仍开放）。**下一阶段可能需要"provider 能力矩阵 + 消息重写"抽象层**——把能力声明与消息构造分离，而非在适配器里散落条件判断。

**4. 长任务的运行时护栏仍是空白**
OpenClaw #138990（前台 WebChat 长任务缺运行时强制 checkpoint 与有界 yield）+ #185111（19–25 秒 snapshot read）+ CoPaw #9295（Compact 判据失准致 349 万 token 无界）+ Hermes #170965（compact 后子任务丢技能）。这四个项目都在"长时、多步任务"上暴露出同构缺口：**上下文记账与回收判据不精确，且缺少执行期的强制边界**。对开发者的参考价值：上下文计量（尤其 CJK 字符的 token 估算）、回收判据、有界执行三者应作为一组协同设计，而非分别修补。

**5. 命名/路径唯一化是跨项目的同源低成本修复**
NanoBot 三渠道（WeCom/QQ/飞书）附件同名覆盖 + OpenClaw #224722 残文件 + #224739 卸载误删整目录。共性都是"落盘前未做唯一化/隔离"。**这类改动面小、收益直接、可高频复用**（OpenClaw #40001 的 append 模式同样归属此类），对中小项目的性价比尤其高。

**6. 贡献者侧的新挫败源：复现协议与责任边界**
OpenClaw 的 `.clawsweeper` 要求 live repro，但用户无法从 release 安装配合（#160494、#141172、#143017），用户明确表示"不会猜测 guard 名称"；PicoClaw 贡献者以批量合并 PR（#1550）试图分担维护负担，最终以 9 个月后关闭收场；NanoClaw #2651 挂 200 天、#4384 挂 31 天仍待合并。**"高质量复现报告缺少接手实现者"以及"要求贡献者提供自身无法获取的证据"正在成为社区效率的实质瓶颈**。可操作建议：给出可由外部用户配合完成的复现协议，并把已具备 `source-repro` 的报告与实现者做显式匹配。

**7. 企业化/多租户接入暴露了既有测试与运维盲区**
ZeroClaw #7462（19 评论，Windows GBK 控制台 74 测试失败，CI 未覆盖）、Hermes #161495（Windows Store MSIX 跨包进程 git `EPERM`）、NanoBot #7380（UTF-8 BOM 被拒）、NanoClaw #4692（openSUSE/SLES 无合并 CA bundle）与 #4687（容器 ID 不记录致 EDR 告警无法归因）。**平台差异与取证能力正在成为"能跑起来"和"能运维"之间的分水岭**，且这类问题往往在 CI 覆盖之外潜伏最久。

**8. 工作流形态信号：多 profile / 多端一致性是主流而非边缘**
Hermes #167238（约 7 个 agent profile、6 个项目，侧栏做待办分诊）、#146237（Kanban 跨 profile 403）、#166712（重设计把 Discord 会话混排进侧栏根节点，👍5 为当日最高反应）、#153927（CLI 附加到平台会话后 slash 命令一律 `permission_denied`）；OpenClaw #126360（`agents.ownership: "explicit"` 下 6 个 agent）；LobsterAI #3448（桌面/iOS/Android 已读状态同步，避免旧回执清除新消息未读标记）。**用户期待的是一套跨端一致、跨 profile 有效的会话语义**，而多数项目的会话模型仍以"单机单会话"为默认假设。

**9. 成本可见性与计量可信度仍是硬需求**
OpenClaw #143017（实测单轮 21.3M cache-write tokens）+ #130257（委派子 run 花费 \$0.04 vs \$14.14 不可归因）；ZeroClaw #9816（`cost_usd: 0.0` 使预算上限永不触发）。**多 agent 用量治理的前提是子任务可归因与缓存写入可计量**，当前状态使预算控制形同装饰。

**10. 发布节奏与升级风险的信心成本**
OpenClaw #153257（"后悔升级到 2026.9.5"，一次升级演变为 8 小时故障恢复，43 评论/已关闭）+ #171831（Windows 启动 320s vs 55s 回归）+ 稳定版 2026.12.12 处于"2,017 commits 大体量发布"量级。同时，多个项目在关闭修复时 **0 评论**（NanoClaw #4683、#4589；CoPaw #8115/#4678/#9095）且 release note 未明确标注破坏性变更。**建议：在下一版本说明中显式标注数据安全性修复与建议升级路径**，并给出可回退版本链——这对自托管用户尤其重要。

---

### 附：给技术决策者的三条快速判断

1. **选型视角**：如果需求是"单用户自托管 + 大量 cron + 多频道"，OpenClaw 的吞吐与消化率独占；如果是"多端形态 + 工作流协作"（桌面/Cowork/远程同步），LobsterAI 与 Hermes 更贴近；如果是"多聊天渠道协议覆盖"，NanoBot 的渠道广度最广但附件与协议兼容缺陷密度最高；如果是"运维护栏与可验证强制约束"，ZeroClaw 的路线图最清晰但落地最慢。
2. **风险共性**：本次对比中没有任何项目已具备"生效性测试覆盖的安全策略"、"结构化的 error taxonomy"、"精确的 CJK 上下文计量"或"跨 profile/跨端一致的会话语义"。这四项是生态级的空白，也是差异化机会。
3. **投入杠杆最高处**：附件/路径唯一化与数据保护的原子写（改动面小、多个项目同源缺陷）、已具备 `source-repro` 报告的贡献者-实现者匹配流程（消除社区效率瓶颈）、以及明确 release 中的破坏性变更与升级路径（直接恢复用户信心）。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目日报 · 2026-12-16

> 数据来源：GitHub（HKUDS/nanobot）过去 24 小时 Issues / PR 更新快照

## 1. 今日速览

项目今日处于**高活跃、以质量收敛为主**的状态：24 小时内 Issues 更新 17 条（15 条新开/活跃、2 条关闭）、PR 更新 15 条（11 条已合并/关闭、4 条待合并），无新版本发布。PR 侧以 WebUI 体验修缮、客户端核心重构和死代码清理为主，Issue 侧则集中出现**渠道/配置类 bug 批次**（由 yakumo-hx 单日提交 8 条），显示维护者正在系统性扫除边缘场景缺陷。社区需求集中在语音输出（#4010，6 条评论、4 个 👍，为今日最高互动）与 Telegram 命令语言统一。整体健康度良好：issue 周转速度快、反馈闭环明确（如 #7370 当日提出、当日由 #7371 关闭），但渠道异常处理与附件同名覆盖类问题反复出现，值得作为稳定性主题专项处理。

## 2. 版本发布

无新版本发布。

## 3. 项目进展

今日 11 个 PR 已合并/关闭，推进方向可归为四条线：

**WebUI 体验修缮（占多数）**
- PR #7384（已关闭）：窄屏下 Overview 批量操作按钮溢出浮动栏的问题修复
  https://github.com/HKUDS/nanobot/pull/7384
- PR #7382（已关闭）：深色 Liquid Glass 与媒体蒙版改用 `plus-lighter` 混合提升通透度
  https://github.com/HKUDS/nanobot/pull/7382
- PR #7369（已关闭）：修复聊天输入框与模型选择器中 provider 图标硬编码白底、透明 SVG 显示异常
  https://github.com/HKUDS/nanobot/pull/7369
- PR #7368（已关闭）：「Show more」折叠页签悬停阴影断裂修复
  https://github.com/HKUDS/nanobot/pull/7368
- PR #7346（已关闭）：Windows 原生窗口控制按钮不再遮挡 WebUI 工具栏，整个工具栏下移
  https://github.com/HKUDS/nanobot/pull/7346
- PR #7363（已关闭）：桌面端可直接打开本地项目生成的文档，无需再下载副本
  https://github.com/HKUDS/nanobot/pull/7363

**客户端核心一致性**
- PR #7364（已关闭）：停止请求与等待提示在客户端核心中统一协调，修复"请求停止后切换会话再返回、重挂载 hook 重复发起停止"的问题
  https://github.com/HKUDS/nanobot/pull/7364
- PR #7350（已关闭）：实时回复与历史回放共享同一套序列逻辑，避免断连后累计前缀重复或工具事件被误删
  https://github.com/HKUDS/nanobot/pull/7350

**渠道功能**
- PR #7371（已关闭）：Telegram 支持运营方统一指定命令语言，关闭 #7370
  https://github.com/HKUDS/nanobot/pull/7371

**工程/CI 与代码卫生**
- PR #7383（已关闭）：清理死代码、未使用导出与遗留兼容垫片，77 个文件、+178 / -641
  https://github.com/HKUDS/nanobot/pull/7383
- PR #7366（已关闭）：CI 并发组重构，新推送可取消被取代的检查，同时避免重试时打断更新版本
  https://github.com/HKUDS/nanobot/pull/7366

**整体推进幅度**：本日无新能力引入版本，进展主要体现在「质量债偿还 + 桌面/WebUI 打磨」，可视为一次纯粹的稳定性与体验收敛日。

## 4. 社区热点

| 议题 | 互动 | 链接 |
|---|---|---|
| #4010 Feature proposal: text-to-speech / voice output support | 6 评论、4 👍，自 2026-05-26 持续活跃至今 | https://github.com/HKUDS/nanobot/issues/4010 |
| #7365 OpenAI 兼容 Chat Completions 适配器在 tool 消息中发送 image_url | 4 评论 | https://github.com/HKUDS/nanobot/issues/7365 |
| #6584 DeepSeek：图片工具结果以不支持的 message role 发送（已关闭） | 3 评论 | https://github.com/HKUDS/nanobot/issues/6584 |
| #7370 Telegram 支持配置机器人界面语言（已关闭，当日被 #7371 解决） | 2 评论 | https://github.com/HKUDS/nanobot/issues/7370 |

**诉求分析**：三个高互动议题指向同一根痛点——**多模态能力与实际协议能力之间存在缺口**。用户指出 nanobot 已能"听懂语音"却无法"说话"，在原生支持语音消息的渠道上对话闭环被迫中断；而图片相关的两个 issue 表明，工具返回的图片在不同 provider 的消息角色约束下落地不一致（DeepSeek 仅允许 `user` 消息携带图片，OpenAI 兼容路径则出现 `role: "tool"` 带 `image_url`）。这提示下一阶段可能需要一层「provider 能力矩阵 + 消息重写」的抽象。#7370 的快速闭环则说明渠道侧的配置型需求响应链路顺畅。

## 5. Bug 与稳定性

今日新报告缺陷密集（多为 yakumo-hx 提交），按影响面排序，**均暂无已关联的 fix PR**（#6584 已关闭但同族问题 #7365 仍开放）：

**高（协议/数据正确性，可能导致静默失败或数据丢失）**
- #7354 Bedrock 原生 provider 将失败的 tool call 以 `status: "success"` 回传模型，导致模型误判工具执行成功
  https://github.com/HKUDS/nanobot/issues/7354
- #7358 provider 在同一轮响应中复用 tool call ID 时，工具结果被丢弃
  https://github.com/HKUDS/nanobot/issues/7358
- #7365 OpenAI 兼容适配器在 `role: "tool"` 消息中发送 `image_url`（实测部分 API 接受、行为不确定）
  https://github.com/HKUDS/nanobot/issues/7365
- #7374 WeCom：同名入站文件后者覆盖前者，两条消息指向同一本地路径
  https://github.com/HKUDS/nanobot/issues/7374
- #7373 QQ：同名附件并发下载共用 `.part` 临时文件，第一条消息拿到第二个文件、第二条为空
  https://github.com/HKUDS/nanobot/issues/7373
- #7372 飞书富文本（post）中同名附件保存到同一路径，第一个文件丢失
  https://github.com/HKUDS/nanobot/issues/7372
- #7375 Email：post-action 批处理中首个 MOVE 失败后，该批其余邮件永不被移动（`_deferred_post_actions` 已提前移除）
  https://github.com/HKUDS/nanobot/issues/7375
- #7377 本地触发器：一次认领最多 20 条投递，网关重复重启后从未启动的认领被标记失败
  https://github.com/HKUDS/nanobot/issues/7377

**中（渠道启动/状态异常）**
- #7378 Matrix：密码登录失败后渠道状态仍显示 "running"，但无同步任务、bot 收不到任何消息
  https://github.com/HKUDS/nanobot/issues/7378
- #7376 Email：`postAction: "move"` 且 `postActionMoveMailbox` 为空时，setup 检查误报可启用，启用后渠道无法启动
  https://github.com/HKUDS/nanobot/issues/7376
- #7379 Mattermost：有历史回复的线程中首次 `@bot /trigger ...` 被当作普通聊天，重复发送才生效
  https://github.com/HKUDS/nanobot/issues/7379

**中低（配置兼容）**
- #7380 `config.json` 带 UTF-8 BOM 时被拒绝，报 "Unexpected UTF-8 BOM"；Windows 编辑器场景易触发
  https://github.com/HKUDS/nanobot/issues/7380

**观察**：三个渠道（WeCom / QQ / 飞书）出现**同源缺陷**——附件落盘未做唯一化命名，建议合并为一次统一的附件路径去重修复。

## 6. 功能请求与路线图信号

- **语音输出（TTS）** — #4010 提出已近七个月，仍为最受关注功能请求。项目目前能力为「语音输入 → 文本输出」，补齐语音输出即可在原生支持语音消息的渠道完成闭环。**纳入可能性：中高**，但需依赖外部 TTS 供应商，尚无相关 PR。
  https://github.com/HKUDS/nanobot/issues/4010
- **Telegram 界面语言统一配置** — #7370 提出、PR #7371 当日实现并关闭，新增 `channels.telegram.language`，命令菜单、`/help`、`/start` 与命令回执均跟随该配置。**已成为最新主线代码的一部分**，是当前最新的可预期变更。
  https://github.com/HKUDS/nanobot/issues/7370 · https://github.com/HKUDS/nanobot/pull/7371
- **WebUI 侧边栏固定外部 Web 应用** — #7362 希望把 Grafana、内部看板、runbook 等钉在对话旁，减少窗口切换。**纳入可能性：中**，与今日 WebUI 打磨方向一致，但涉及安全/沙箱边界。
  https://github.com/HKUDS/nanobot/issues/7362
- **clawhub 安装安全加固** — #7361 建议固定包版本并推荐运行前审阅 `npx` 安装脚本，当前文档直接 `npx --yes clawhub@latest`。**纳入可能性：高**（纯文档改动、安全收益明确）。
  https://github.com/HKUDS/nanobot/issues/7361
- **桌面端/打包结构演进信号** — PR #7367（开放）隔离桌面输入与核心打包/PyPI 发布，PR #7351（开放）把 Docker 构建输入迁至 `deploy/`（仓库根目录从 31 项减至 29 项），配合已合并的 #7363，显示**桌面端独立化为明确的中期方向**。
  https://github.com/HKUDS/nanobot/pull/7367 · https://github.com/HKUDS/nanobot/pull/7351

## 7. 用户反馈摘要

- **能力缺口感强**：用户明确指出 nanobot "能听懂语音但不会说话"，在支持语音消息的渠道上回复始终是文本，对话闭环不完整 —— 这是最集中的体验不满。
- **多模态协议兼容摩擦**：使用 DeepSeek 等 provider 的用户遇到图片在工具结果中的消息角色不合规；OpenAI 兼容路径下同一问题表现为"API 有时接受、有时不知如何表现"，稳定性依赖运气。
- **部署方统一性诉求**：团队共用单个 Telegram bot 时，成员 Telegram 客户端语言各异导致命令菜单不统一，部署方缺少强制统一语言的配置项 —— 当日已解决，属正面反馈。
- **Windows 平台体验**：原生窗口按钮遮挡 WebUI 工具栏已通过 #7346 改善；`config.json` 带 BOM 被拒绝则暴露 Windows 编辑器保存习惯未被兼容。
- **附件同名场景真实存在**：用户会上传同一文件的两个版本（如新旧 `report.csv`）做对比，目前 WeCom/QQ/飞书三条渠道都会造成文件覆盖或上下文错指，影响可复现的实际工作流。
- **WebUI 审阅效率需求**：工作流需要把内部看板、Grafana、runbook 常驻在对话旁边，现状被迫切换窗口或另开浏览器。

## 8. 待处理积压

- **#4010 语音输出**：创建于 2026-05-26，至今 6 评论、4 👍、仍在讨论，是**跨度过长的 P1 级功能请求**，建议标记路线图归属或给出明确不做/延后结论。
  https://github.com/HKUDS/nanobot/issues/4010
- **PR #6688 "fix(goal): block goals after terminal execution failures"**：创建于 2026-11-17，近一个月仍为 OPEN，且**自身带有 `conflict` 标签**，涉及目标在输出上限恢复、连续空响应后仍被标记成功等正确性问题，建议优先解冲突或给出处理意见。
  https://github.com/HKUDS/nanobot/pull/6688
- **PR #7351**：`deploy/` 目录与仓库根目录整理，2026-12-15 后无进一步活动，需维护者确认是否纳入。
  https://github.com/HKUDS/nanobot/pull/7351
- **批次性 bug 待分诊**：yahumo-hx 于 12-15/12-16 提交的 #7354、#7358、#7372–#7379 共 8 条，多数为 0 评论、无标签、未关联 PR；建议批量分诊、按主题（附件同名 / 渠道状态上报 / 触发器队列）合并跟踪，避免长尾积压。
- **#6584 已关闭但 #7365 同族仍未关闭**：图片消息角色问题在两个 provider 路径上并存，建议维护者确认修复范围是否覆盖 OpenAI 兼容路径。
  https://github.com/HKUDS/nanobot/issues/6584 · https://github.com/HKUDS/nanobot/issues/7365

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报 — 2026-12-16

## 1. 今日速览

- 过去 24 小时共 50 条 Issue 更新（48 新开/活跃、2 关闭）与 50 条 PR 更新（45 待合并、5 已合并/关闭），并发布 1 个 canary 版本，项目处于**高活跃度**运行状态。
- 讨论重心明显集中在 **Desktop 重设计（#152168 之后）的回归问题与 UX 体验**，以及 **gateway / 会话生命周期**相关稳定性问题。
- 关闭/合并量（合计 7 条）远低于流入量，待合并 PR 积压 45 条，合并吞吐是当前主要瓶颈；其中多条 P2 修复已在队列中等待评审。
- 新增 Bug 以 P2 为主，未见 P0/崩溃级阻断问题；本地模型运行时、Email 通道、Windows Store 构建是今日分散出现的问题面。

## 2. 版本发布

**canary.20261216T064443Z-v1.0.4**（发布日期：2026-12-16）

- 类型：**canary（预发布）**，标题为 `Hermes Agent v1.0.4+canary.20261216T064443Z`，属于 v1.0.4 线上的自动化构建。
- 供给内容：发布说明中包含构建下载表占位与 **Hermes Desktop 客户端下载**（macOS / Apple Silicon (M-series) / DMG，托管于 hermes-assets）。
- 破坏性变更 / 迁移注意事项：**发布说明中未列出**任何破坏性变更或迁移说明；作为 canary 版本，不建议直接用于生产环境。
- 链接：该 release 未提供独立 GitHub 链接（数据源仅给出 release 名称与摘要）。

## 3. 项目进展

> 说明：数据概览显示 5 条 PR 为已合并/关闭，但未提供具体 PR 列表；以下为已确认关闭的 Issue 与处于队列中的高价值 PR。

**已关闭 Issue**

- **#141967** [CLOSED][P2, comp/gateway, area/sessions] `fix(gateway): recover_local_sessions` 在启动时恢复所有本地 receipt，导致已结束和从未使用的会话永久驻留为 live。→ 修复方向已闭环。
  https://github.com/NousResearch/hermes-agent/issues/141967
- **#170826** [CLOSED][P2, comp/gateway] Gateway 启动时未发现插件：`_start_impl()` 未被调用，`discover_plugins()` 从未执行，用户插件未加载。→ 影响插件生态可用性，今日闭环。
  https://github.com/NousResearch/hermes-agent/issues/170826

**队列中的关键修复 PR（推进方向）**

- **#169910** [P2, ci-reviewed] `fix(execute-code): Python state survives a terminal cd` — 修复 agent 在终端 `cd` 后丢失 `execute_code` Python 会话状态（`NameError` 或静默重载）。
  https://github.com/NousResearch/hermes-agent/pull/169910
- **#170984** [P2, ci-reviewed] compaction 后不再误报被拒绝的终端调用“已运行（exit 126）”，避免模型基于错误摘要继续推理。
  https://github.com/NousResearch/hermes-agent/pull/170984
- **#171012** Email 回复把正文与附件合并为单封邮件（修 #74321，当前会拆成两封、附件邮件 body 为空）。
  https://github.com/NousResearch/hermes-agent/pull/171012
- **#171025** Desktop 附件预览改为路由到所属 gateway（修复多 gateway 场景下 PDF 卡片「Open preview」查询本地 Electron 进程失败）。
  https://github.com/NousResearch/hermes-agent/pull/171025
- **#168604** [P2] 自定义 OpenAI 兼容 provider 未配置 `context_length` pin 时，改从 endpoint 通告的上下文窗口解析，避免返回 `None`。
  https://github.com/NousResearch/hermes-agent/pull/168604
- **#169229** [P2] `pre_verify` 拦截后向模型补充投递提醒，并前传 MEDIA 标签。
  https://github.com/NousResearch/hermes-agent/pull/169229
- **#169152** [P2] Desktop/TUI gateway：过期 slash-status 行自动失效 + 路径补全跳过 Windows 保留设备名条目。
  https://github.com/NousResearch/hermes-agent/pull/169152
- **#165059** [P2] 本地模型运行时 5 项独立修复：window-pin clamp、增长 spill 保护、多 GPU 预算、catalog 持久化、Windows 控制台隐藏。
  https://github.com/NousResearch/hermes-agent/pull/165059

**整体推进度评估**：今日进展集中在“**正确性与稳定性补丁**”而非大特性落地；compaction 摘要准确性、execute_code 状态连续性、Email/附件通道完整性三条主线都有修复在队，若评审加速，可显著改善长会话与多通道可靠性。

## 4. 社区热点

按评论数排序（含反应数）：

| 排名 | 条目 | 评论 | 👍 | 诉求分析 |
|---|---|---|---|---|
| 1 | **#163051** Tracker: Desktop redesign — bugs, UX problems and regressions since #152168（P2） | 18 | 4 | 重设计成为默认界面（2026-12-02 合并 `b62d59b`）后的**统一回归追踪器**，已形成社区协作入口，说明重设计迁移代价仍在释放。 |
| 2 | **#167238** Desktop 按 Agents/Sessions/Projects 分组 + 全局状态排序，让 “Needs input” 会话前置（P3 特性） | 7 | 0 | 多 profile/多项目重度用户的**待办分诊（triage）需求**；用户自述约 7 个 agent profile、6 个项目，侧栏是主要工作入口。 |
| 3 | **#153927** CLI 附加到消息平台会话后，转发的 slash 命令全部 `permission_denied`（P3） | 6 | 2 | 跨端（Telegram ↔ CLI）会话的 **slash.exec 权限边界**设计问题。 |
| 4 | **#166712** Desktop 重设计把 Discord 等消息平台会话混排到侧栏根节点（P2，回归） | 6 | 5 | 信息架构回归：经典版的**按平台分区**丢失；是本日反应数最高的 Issue。 |
| 5 | **#146237** Desktop Kanban 卡跨 profile 改派报 403 `profile_scope_mismatch`（P2） | 6 | 0 | 多 profile 协作场景下**权限域限制过严**，Kanban 插件实际不可跨 profile 使用。 |
| 6 | **#141967**（已关闭）gateway `recover_local_sessions` 行为（P2） | 5 | 0 | 会话生命周期恢复策略。 |
| 7 | **#60313** 两处 `config.yaml` 来源导致 MCP OAuth 行为困惑（P2） | 5 | 0 | Hermes Studio 读 AppData、CLI 读 `~/.hermes`，**配置双源静默失效**，属于高迷惑度问题。 |

热点共性：**Desktop 重设计的导航/分组/权限模型**是今日绝对主线，且多为“多 profile + 多项目 + 消息平台混合”的重度用户提出。

## 5. Bug 与稳定性

按严重程度排列（数据中未见 P0/P1）：

**P2（高优先级）**

- **#166712** Desktop 重设计将 Discord 等消息平台对话列在聊天侧栏根目录，与本地桌面聊天交错并按最后活跃排序 → **回归 vs 经典按平台分区**。今日 👍5，无 fix PR 关联记录。
  https://github.com/NousResearch/hermes-agent/issues/166712
- **#170860**（2026-12-16 新报）已渲染的聊天消息在后台 review 中断或 WS 重连后**静默消失**，仅重启应用可恢复（comp/desktop, area/streaming, desktop/connection）。属数据可见性风险，尚未见 fix PR。
  https://github.com/NousResearch/hermes-agent/issues/170860
- **#163051** Desktop 重设计回归追踪器（P2）。
  https://github.com/NousResearch/hermes-agent/issues/163051
- **#170378**（2026-12-15）Desktop 右键“Open in new tab”后约 1 秒焦点自动跳回最左侧第一个标签页。无 fix PR。
  https://github.com/NousResearch/hermes-agent/issues/170378
- **#146237** Kanban 跨 profile 改派 403 `profile_scope_mismatch`（v0.22.5 / macOS 27）。
  https://github.com/NousResearch/hermes-agent/issues/146237
- **#144385** Desktop「Update backend」在自身重启中自杀，报“Backend update failed”：dashboard 动作与 `hermes-serve` 同 cgroup，6 分钟 UI 截止时间 vs 30 分钟 drain。实际后端可能已更新成功，属**误报**。
  https://github.com/NousResearch/hermes-agent/issues/144385
- **#60313** 双 `config.yaml` 来源致 MCP OAuth 配置被静默忽略（Windows，Studio vs CLI）。
  https://github.com/NousResearch/hermes-agent/issues/60313
- **#161495** Windows Store (MSIX) 构建：`execute_code` 将打包工具置于 PATH 前端，但跨包进程无法启动（git `EPERM`）。
  https://github.com/NousResearch/hermes-agent/issues/161495
- **#83092** Gateway 资源泄漏：19 小时运行后 16 个 SQLite 文件描述符 + 5 个 zombie socket，需周期性重启；标记 `needs-repro`。
  https://github.com/NousResearch/hermes-agent/issues/83092
- **#159631** Windows 重启后 Desktop 启动失败「Gateway inaccessible (runtime_exited)」：陈旧 `gateway.pid` + PID 回收导致 preflight 拒绝启动（v0.23.1）。
  https://github.com/NousResearch/hermes-agent/issues/159631
- **#157309** TUI 查看的会话中，watch-pattern 触发的 agent 回合实际运行并持久化，但**从不渲染**到已附加客户端（v0.23.2）。
  https://github.com/NousResearch/hermes-agent/issues/157309
- **#80845** Signal「Note to Self」回复经普通 recipient 路径发出，被 `signal-cli` 同步为自发消息（P2，`sweeper:risk-message-delivery`）。
  https://github.com/NousResearch/hermes-agent/issues/80845
- **#24922** Email 音频附件（mp3/wav/m4a/flac/ogg/opus）静默发送失败，`EmailAdapter` 缺少 `send_voice()`；日志 `[Email] Failed to send media (.mp3): None`。
  https://github.com/NousResearch/hermes-agent/issues/24922

**P3**

- **#153927** CLI 附加到消息平台会话，转发的 slash 命令一律 `permission_denied`（`slash.exec` 拒绝非本地会话源）。
  https://github.com/NousResearch/hermes-agent/issues/153927

**已有 fix PR 支撑的稳定性项**（见第 3 节）：#169910（execute_code 状态）、#170984（compaction 误报）、#171012（Email 附件合并）、#171025（附件预览路由）、#168604（自定义 provider 上下文窗口）、#169229（pre_verify 拦截）、#169152（Desktop 斜杠状态/路径补全）、#165059（本地运行时 5 项修复）、#168025（相对图片路径锚定到会话工作目录）。

## 6. 功能请求与路线图信号

| 请求 | 优先级 | 相关进展 | 纳入下一版本可能性 |
|---|---|---|---|
| **#167238** Desktop 侧栏按 Agents/Sessions/Projects 分组 + 全局状态排序，使“Needs input”前置 | P3 特性 | 与 #163051 回归追踪器同源（重设计 UX）；无对应 PR | 中：与重设计迭代节奏一致，需求明确、用户基数来自重度多 profile 用户 |
| **#98733** Desktop 应用内 toast 无法关闭、每次 agent 动作都弹、不可点击跳转会话 | P3 特性 | 无 PR | 中：与重设计 UX 治理同类，实现成本低 |
| **#57848** Desktop 自定义背景图/壁纸（现有仅主题/换肤） | P3 特性 | 无 PR | 低-中：纯外观增强 |
| **#59773** 浏览器引擎继承全局 `proxy` 配置（或支持 `browser.proxy`） | P3 特性 | 无 PR（`web_search`/`web_extract`/`curl` 已正确继承） | 中：属配置一致性缺陷式需求，影响私有网络/代理环境用户 |
| **#146237** Kanban 跨 profile 指派（需求侧诉求） | P2 bug | 无 fix PR | 需先解决权限域模型 |

**已有 PR 信号（更可能先落地）**

- **#170980** ACP 会话“转向/steering”协商协议（`_session/steering`）：`initialize()` 通告 `_meta: {"steering": {"supported": true}}`，允许 ACP 客户端对**正在运行**的回合直接转向而非排队 second prompt。 http://github.com/NousResearch/hermes-agent/pull/170980
- **#168658** Desktop 系统资源状态栏**分 GPU 显示**（原为聚合单值）。 https://github.com/NousResearch/hermes-agent/pull/168658
- **#168685** 本地运行时 **KV cache dtype 单一真源**（launch flags 与内存计价共用，移除两份可能漂移的硬编码）。 https://github.com/NousResearch/hermes-agent/pull/168685
- **#171020** 插件可让技能编辑**不进自动后台 review**（避免小号 aux 模型改写技能）。 https://github.com/NousResearch/hermes-agent/pull/171020
- **#170965** delegation 子任务 compact 后保持必需技能可用，否则报告无法继续（当前标记 `hold`）。 https://github.com/NousResearch/hermes-agent/pull/170965

## 7. 用户反馈摘要

**真实痛点**

- **配置可预测性**：Studio 与 CLI 读取不同 `config.yaml`，用户改 `~/.hermes/config.yaml` 后被静默忽略（#60313）；同理 browser 不继承 `proxy`（#59773）。这是“改了半天没生效”的典型困惑。
- **跨端会话归属**：消息平台（Discord/Signal/Telegram）会话在 Desktop 侧栏中丢失平台分区、被混排（#166712）；CLI 附加到平台会话后 slash 命令被拒（#153927）；Signal「Note to Self」回复被标记为自发（#80845）。用户期待**跨端一致的会话语义**。
- **Desktop 更新与启动可靠性**：后端更新“假失败”（#144385）、Windows 重启后 PID 回收导致启动被拒（#159631）。对桌面端信任度影响大。
- **长会话可靠性与可见性**：消息静默消失需重启（#170860）、Compaction 后摘要失真（#170984）、子任务压缩丢技能（#170965）、execute_code 遇 `cd` 丢状态（#169910）——共同指向“**长时间、多步任务中上下文完整性**”。
- **多 profile 工作流是主流场景而非边缘用法**：#167238 用户使用约 7 个 agent profile、6 个项目，用侧栏做待办分诊；#146237 的 Kanban 跨 profile 403 也因此成为阻塞。

**满意度侧（隐含信号）**

- 重设计被广泛使用后有活跃的社区 co-tracking（#163051 18 条评论、多张截图/逐行核对 `main`），说明用户愿意参与回归治理，而非直接弃用。
- 多条用户 PR（#168025、#169229、#169152、#171025、#171012）由个人贡献者提交自有场景修复，反映本地模型运行时、Windows、本地后端是其主战场。

## 8. 待处理积压

> 以“创建时间早、今日仍活跃/无明确归属、且影响面较大”为标准（数据未提供 assignee 与首响时间，以下为工期维度的提醒）：

- **#24922**（创建 2026-05-13，**已挂 7 个月**）Email 音频附件静默失败 / `EmailAdapter` 缺 `send_voice()`，P2。长期未修且为静默失败，建议优先处理。
  https://github.com/NousResearch/hermes-agent/issues/24922
- **#60313**（创建 2026-07-07）双 `config.yaml` + MCP OAuth 困惑，P2，评论 5。跨 Studio/CLI 的 Windows 用户高频困惑源。
  https://github.com/NousResearch/hermes-agent/issues/60313
- **#57848**（创建 2026-07-03）Desktop 自定义背景图，P3，7 个月未推进。
  https://github.com/NousResearch/hermes-agent/issues/57848
- **#59773**（创建 2026-07-06）浏览器 proxy 继承，P3，7 个月未推进。
  https://github.com/NousResearch/hermes-agent/issues/59773
- **#80845**（创建 2026-08-07，4 个月）Signal Note-to-Self 回复被同步为自发消息，P2 且带 `sweeper:risk-message-delivery` 风险标签。
  https://github.com/NousResearch/hermes-agent/issues/80845
- **#83092**（创建 2026-08-10，4 个月）Gateway FD/socket 泄漏，P2 但标记 `needs-repro` → 建议维护者协助补采复现证据（长时运行 fd 增长曲线已在 issue 中）。
  https://github.com/NousResearch/hermes-agent/issues/83092
- **#98733**（创建 2026-08-30）toast 不可关闭，P3，3.5 个月未推进。
  https://github.com/NousResearch/hermes-agent/issues/98733
- **#146237**（创建 2026-10-28）Kanban 跨 profile 403，P2，2 个月未修。
  https://github.com/NousResearch/hermes-agent/issues/146237
- **#144385**（创建 2026-10-25）Desktop 后端更新假失败（cgroup + 6min/30min 超时错配），P2，有明确根因描述但无 fix PR。
  https://github.com/NousResearch/hermes-agent/issues/144385
- **#159631**（创建 2026-11-24）Windows 重启后陈旧 `gateway.pid` + PID 回收致启动被拒，P2。
  https://github.com/NousResearch/hermes-agent/issues/159631

**PR 队列提醒**：待合并 PR 达 45 条，其中 `ci-reviewed` 标记的 P2 修复（#169910、#170984、#169229、#169152、#165059）建议集中评审以避免 fix 与 issue 长期并存；#170965 处于 `hold` 状态，需明确解除条件。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目日报 · 2026-12-16

## 1. 今日速览

PicoClaw 今日处于**低活跃度维护状态**：过去 24 小时无 Issues 新开或活跃，无新版本发布，仅 3 条 PR 有动态（1 条待合并、2 条已关闭）。今日唯一实质推进是新提交的并发竞态修复 PR #3502（channel worker 入队与队列关闭竞态），该问题被描述为真实可触发的稳定性缺陷。与此同时，两条 PR 被关闭：#1550（跨 4 个旧 PR 的批量合并，悬置 9 个月后关闭）和 #3482（被标记为 stale 的 Telegram 修复），显示社区侧存量提交正在被清理而非纳入。总体看，项目代码库活跃度偏低，但主线维护者仍在处理底层稳定性问题；社区侧缺乏 Issues 讨论，反馈渠道今日静默。

## 2. 版本发布

今日无新版本发布，跳过。

## 3. 项目进展

今日无已合并 PR，进展主要体现在 PR 状态变更：

| PR | 状态 | 说明 |
|---|---|---|
| [#1550](https://github.com/sipeed/picoclaw/pull/1550) | CLOSED | 作者 xuwei-xy，目标是聚合合并 4 个开放 PR（#1442、#1435、#1434、#1430）的修复。创建于 2026-03-14，悬置约 9 个月后于今日关闭。该 PR 未进入主干，意味着这 4 个修复的最终落地情况需要维护者另行确认。 |
| [#3482](https://github.com/sipeed/picoclaw/pull/3482) | CLOSED（`[stale]`） | 作者 alanbulan，修复两类 Telegram 问题：已完成轮次的 tool-feedback 动画继续编辑消息，以及独立 sender 忽略 Telegram flood-control deadline。创建于 2026-11-30，更新于 2026-12-15，随后以 stale 状态关闭。摘要中提到的触发场景是"已完成的 scheduled turn"——提示该问题在多轮/定时任务场景下可复现。 |

**整体推进评估**：净进展有限。#1550 的关闭提升了主干整洁度，但也可能意味着 4 个相关修复被放弃或被拆散重做；#3482 以 stale 关闭，Telegram 通道的这两个缺陷仍处于开放状态（除非维护者已在别处修复，当前数据无法确认）。

## 4. 社区热点

今日无 Issues 讨论，三条 PR 的评论数均为 `undefined`、👍 均为 0，**不存在有实质讨论热度的条目**。值得关注的是被关闭的归档型 PR，而非互动型热点：

- [#3502](https://github.com/sipeed/picoclaw/pull/3502)（OPEN，今日新建）——唯一活跃的开放 PR，也是今日提交者最值得跟踪的对象。
- [#1550](https://github.com/sipeed/picoclaw/pull/1550)（CLOSED）——长期悬置的批量合并尝试，反映出社区贡献者与维护者之间的合入门槛或响应节奏问题。
- [#3482](https://github.com/sipeed/picoclaw/pull/3482)（CLOSED, stale）——以 stale 自动/人工关闭，指向项目对长期未响应 PR 的处理策略。

**背后诉求**：从 #1550 的"批量合并多个开放 PR"做法看，社区贡献者试图分担维护负担、推动积压修复落地；从 #3482 被 stale 关闭看，社区贡献者提交的真实缺陷修复缺乏及时审阅路径。二者共同指向**PR 审阅吞吐量**是当前项目的主要瓶颈。

## 5. Bug 与稳定性

今日无新开 Issue 报告 Bug，所有缺陷信息来自 PR 描述。

**高严重度**

- **Channel 入队与 worker 队列关闭竞态（并发崩溃风险）** — [PR #3502](https://github.com/sipeed/picoclaw/pull/3502)（OPEN，**已有 fix PR**）
  问题：`UnregisterChannel`（`pkg/channels/manager.go`）与 `StopAll` 会并发地关闭 `w.queue` 与 `w.mediaQueue`，而当时仍有三个发送点可能向这些队列入队。这是典型的 send-on-closed-channel 型竞态，后果是 channel teardown / 服务重启期间的 panic 或消息丢失。
  状态：修复 PR 已开，尚未合并。**建议优先审阅**——它触及生命周期管理的核心路径，影响所有 channel 类型。

**中严重度**

- **Telegram tool-feedback 动画在轮次结束后仍继续编辑消息** — [PR #3482](https://github.com/sipeed/picoclaw/pull/3482)（CLOSED/stale，**修复未落地**）
  问题：一个已完成的轮次，其 tool-feedback 动画会继续对 Telegram 消息执行编辑操作，造成残留的无效编辑请求。触发场景被明确指出包含"已完成的 scheduled turn"，说明定时/后台任务路径上的清理逻辑不完整。

- **Telegram 独立 sender 忽略 flood-control deadline** — [PR #3482](https://github.com/sipeed/picoclaw/pull/3482)（CLOSED/stale，**修复未落地**）
  问题：不受统一速率控制约束的发送方无视 Telegram 返回的 flood-control 截止时间，可能触发限流惩罚或消息被丢弃。属于外部集成的健壮性问题。

**低严重度 / 状态不明**

- [PR #1550](https://github.com/sipeed/picoclaw/pull/1550) 聚合的 4 个修复（#1442、#1435、#1434、#1430）在关闭后未见替代 PR，其对应的缺陷状态无法从当前数据判定，需求维护者确认是否已被遗漏。

## 6. 功能请求与路线图信号

今日无任何 Issues，**无用户提出新功能需求**，数据中也没有任何 PR 携带功能类标记（全部为 `fix(...)` 或 `fix:` 前缀）。因此今日不存在可判断的路线图信号。

仅有的间接信号：三条 PR 分别指向 channel 生命周期管理、Telegram 通道健壮性、跨 PR 合并治理——三者均属**稳定性与维护性**范畴，说明当前提交重心在"降低故障率与积压"而非"扩展功能"，这也与项目缺少 Issues 讨论的静默状态一致。

## 7. 用户反馈摘要

今日 Issues 评论区为空，**无法从用户侧提炼痛点、使用场景或满意度**。可间接推断的开发者侧信号（来自 PR 描述，非普通用户反馈）：

- **不满意点**：Telegram 通道存在可见的体验缺陷——tool-feedback 动画在轮次结束后仍反复编辑消息（PR #3482 描述）。这是用户能直接感知的界面层瑕疵。
- **使用场景线索**：PR #3482 特别提到 "scheduled turn"（定时轮次），说明项目存在被用于定时/自动化任务的用法；PR #3502 提到的 channel 注销/`StopAll` 路径，说明存在 channel 动态增删与整体停止的使用场景（多通道部署、优雅关闭）。
- **流程侧诉求**：PR #1550 的聚合合并行为显示，贡献者希望维护者更快消化开放 PR。

> 说明：以上均为从 PR 文本中提取的开发者表述，不构成真实用户反馈汇总。建议项目方补充 Issue 模板或反馈渠道以恢复用户声量。

## 8. 待处理积压

**需今日立即关注**

- [PR #3502](https://github.com/sipeed/picoclaw/pull/3502) — 今日新建且为唯一 OPEN 的修复，涉及竞态与 panic 风险。属于"越早合并越安全"的改动，当前无一条评论，存在无人审阅风险。

**长期积压 / 需维护者澄清**

- [PR #3482](https://github.com/sipeed/picoclaw/pull/3482) — 从 2026-11-30 创建到 2026-12-15 更新，约 15 天后以 `stale` 关闭。其修复的两个 Telegram 缺陷仍开放，且代码路径（scheduled turn、独立 sender）分别涉及后台任务与限流两类基础设施，建议维护者明确评价：这些问题是否仍存在？如存在，是否已由其他 PR 覆盖？直接关闭会让贡献者与用户误以为缺陷已解决。
- [PR #1550](https://github.com/sipeed/picoclaw/pull/1550) — 悬置约 9 个月（2026-03-14 → 2026-12-16）后关闭。其引用的 [PR #1442](https://github.com/sipeed/picoclaw/pull/1442)、[PR #1435](https://github.com/sipeed/picoclaw/pull/1435)、[PR #1434](https://github.com/sipeed/picoclaw/pull/1434)、[PR #1430](https://github.com/sipeed/picoclaw/pull/1430) 需逐一确认最终状态（已合并 / 已废弃 / 仍开放）。若这 4 个修复均未落地，则存在一批已被搁置的修复，应以新 PR 重新提交或明确关闭理由。

**健康度提示**

过去 24 小时 Issues 更新为 0，而 3 条 PR 中有 2 条被关闭、1 条新建且零互动。结合 #1550（9 个月悬置）和 #3482（15 天 stale），项目呈现出**审阅容量不足、外部贡献流失**的迹象。可优先动作：为 #3502 指派审阅人；对待关闭 PR 给出关闭理由并明确是否另建跟踪 Issue；建立 Issue/PR 分类与响应时限，避免修复以 stale 形式静默流失。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报 · 2026-12-16

> 数据来源：NanoClaw (github.com/qwibitai/nanoclaw) GitHub 事件流。统计窗口：过去 24 小时。过去 24 小时内 Issues 更新 5 条（新开/活跃 3，已关闭 2），PR 更新 13 条（待合并 8，已合并/关闭 5），新版本发布 0 个。

---

## 1. 今日速览

- **活跃度：中高。** 今日以工程质量与安全加固为主线——CI 增加了 `setup/` 与 `scripts/` 的 TypeScript 类型检查、OpenCode provider 测试的 umask 假设修复、`ncl` 参数解析修复均已处理；同时 3 个安全/健壮性议题（CA 证书束缺失、容器 ID 不可追溯、技能文档泄露凭据）处于开放状态。
- **两个长期开放的高价值修复今天被推进**：mailbox 全量历史重读（#4384）与 ask_user_question 来源校验（#2651）均有更新，但仍在待合并状态。
- **两个严重数据丢失/安装缺陷已关闭**：#4605「重试更新 cutover 可能恢复旧快照丢数据」与其修复 PR #4683 均已 CLOSED；#4345 缺失 `await` 的安装步骤缺陷也已随 PR #4589 关闭。
- **依赖与镜像清淤仍在排队**：8 条待合并 PR 中有 4 条为 dependabot 依赖升级或镜像 SHA 刷新，占待合并队列的 50%，是当前合入吞吐的主要积压来源。
- **版本发布空窗**：连续无新 release，但有两个 hardened agent 镜像刷新 PR（#4685、#4691）待合入，说明容器镜像侧在迭代、发布节奏在等合并。

---

## 2. 版本发布

过去 24 小时内无新版本发布（Releases 为空）。当前加固镜像指向 `v2026.11.0` 系列，若无新版本依赖部署，可通过下方两个待合并镜像 PR 跟进。

---

## 3. 项目进展

今日关闭/合入的 PR 共 5 条，净推进集中在「CI 覆盖补强」与「关键缺陷修复」两个方向。

| PR | 状态 | 推进内容 | 影响 |
|---|---|---|---|
| [#4589](https://github.com/nanocoai/nanoclaw/pull/4589) `fix(setup): await the derived-image reconcile in the container step` | CLOSED | 为 setup 容器步骤补上 `reconcileDerivedImages()` 的 `await`，成功拉取镜像后不再误报错误。根因是 #3334 将其改为 async 后调用方未跟随 | 关闭 Issue [#4345](https://github.com/nanocoai/nanoclaw/issues/4345)，消除自 v2.3.0 起的安装误报 |
| [#4683](https://github.com/nanocoai/nanoclaw/pull/4683) `fix(update): never restore a snapshot the service has run since` | CLOSED | 更新失败重试时不再回滚到服务已运行过的快照 | 关闭 Issue [#4605](https://github.com/nanocoai/nanoclaw/issues/4605)，直接防止更新重试导致新消息丢失，属数据安全级修复 |
| [#4588](https://github.com/nanocoai/nanoclaw/pull/4588) `fix(cli): read --name=value the same as --name value` | CLOSED | `parseArgv` 不再把 `--name=value` 后的全部内容当作 key，可选 flag 不会被静默丢弃 | 修复 `ncl` CLI 参数解析缺陷，改善交互体验 |
| [#4689](https://github.com/nanocoai/nanoclaw/pull/4689) `ci: run ESLint in the checks job` | CLOSED | 在 CI 中实际执行 `pnpm run lint`，使已配置为 `error` 的规则（未 await 的 Promise 等）能够拦截 PR | 补齐「规则存在但不执行」的盲区，与 #4589 的漏 await 问题同类，形成前瞻性防护 |
| [#4688](https://github.com/nanocoai/nanoclaw/pull/4688) `test(add-opencode): don't assume umask 022 in the config-folder test` | CLOSED | 修正 #4628 引入的测试对默认目录权限的假设 | 使 OpenCode provider 在 umask 非 022 的机器上可正常安装 |

**推进评估：** 本轮关闭项质量高于数量——一条数据丢失修复、一条安装崩溃/误报修复、一条 CLI 解析修复、一条测试可移植性修复，加一条 CI 门禁补齐。项目在「防御性工程」维度前进明显；功能性新特性在本窗口内推进量为 0。

**待合并中值得关注的进展项：**
- [#4690](https://github.com/nanocoai/nanoclaw/pull/4690) `ci: type-check setup/ and scripts/`（OPEN，12-15 创建）：CI 目前只检查 `src/` 与容器，此 PR 将类型检查扩展到 `setup/` 与 `scripts/`，并修复检查出的错误。与 #4689 构成完整的静态门禁闭环，建议优先合入。
- [#4691](https://github.com/nanocoai/nanoclaw/pull/4691) / [#4685](https://github.com/nanocoai/nanoclaw/pull/4685) agent-images 刷新：将 `v2026.11.0` 指向 hardened 时间戳镜像（分别对应 `-20261215T0957` 与 `-20261215T0249`）。两者为同一目标的迭代，后者较新，需确认是否关闭旧者。

---

## 4. 社区热点

**结构性说明：** 过去 24 小时所有被统计的 Issue 与 PR 评论数均为 0、👍 均为 0（PR 侧评论字段为 `undefined`）。本窗口不存在典型意义上的「讨论热点」，社区处于"低互动、高提交"状态。以下按议题重要性而非互动量排列。

1. **[#4692](https://github.com/nanocoai/nanoclaw/issues/4692) OneCLI: no combined CA bundle on openSUSE/SLES hosts**（OPEN，12-16，`ncl-simonc6372-v2[bot]`）
   背后的诉求：企业/自建 Linux 发行版场景下，主机未提供合并后的 CA bundle，导致 agent 容器缺 `SSL_CERT_FILE`；Node 因走 `NODE_EXTRA_CA_CERTS` 正常，但 curl、git over HTTPS、Python 等所有非 Node 客户端经 OneCLI 网关时 TLS 失败。这暴露了「证书信任配置仅覆盖 Node 运行时」的设计不完整。
2. **[#4687](https://github.com/nanocoai/nanoclaw/issues/4687) Agent container IDs are never recorded，overlay rootfs 路径无法回溯到会话**（OPEN，hardening，12-15，`simonc6372`）
   诉求：当主机 EDR、文件完整性监控或 AV 告警某个文件时，报告的是主机路径，而容器 ID 未被记录，运维无法把告警映射回具体会话。这是可观测性与安全取证能力的缺口，作者已明确声明不属可利用漏洞、可公开讨论。
3. **[#4686](https://github.com/nanocoai/nanoclaw/issues/4686) 避免在聊天提示与 CLI 示例中粘贴原始凭据**（OPEN，12-15，`Dimooyoyo`）
   诉求：多个集成技能的 `SKILL.md` 指导用户把 service account JSON 直接粘贴进对话提示（如 add-gchat 第 91–96 行），与凭据最小暴露原则冲突。属文档层面的安全债，改动成本低、收益明确。

---

## 5. Bug 与稳定性

按严重程度排序。

**高（数据完整性）— 已关闭，有 fix**
- **[#4605](https://github.com/nanocoai/nanoclaw/issues/4605)** 对同一次更新二次执行 `cutover` 时，可能恢复旧快照并丢失更新后产生的新数据。影响范围：`dcca092c0`（该代码行自 `310f739b4` 未变），亦影响 #4484 头部 `8e6ae21f8`；非平台特定（Linux 报告）。**对应 fix PR [#4683](https://github.com/nanocoai/nanoclaw/pull/4683) 已关闭。** 值得注意：关闭时 0 评论，建议维护者确认修复是否在下次 release 中被明确标注。

**中（安装链路）— 已关闭，有 fix**
- **[#4345](https://github.com/nanocoai/nanoclaw/issues/4345)** setup 的容器步骤缺少 `await`，不等待 derived-image reconcile 完成，成功拉取后仍打印错误。影响自 v2.3.0 起所有 release 至 `v2026.11.0-beta.2`；报告平台 macOS，但明确"非 macOS 特有"，凡拉取沙箱镜像的安装均受影响。**对应 fix PR [#4589](https://github.com/nanocoai/nanoclaw/pull/4589) 已关闭。**

**中（功能不可用，平台相关）— 开放，无 fix PR**
- **[#4692](https://github.com/nanocoai/nanoclaw/issues/4692)** openSUSE/SLES 主机上 agent 容器缺 `SSL_CERT_FILE`，非 Node 客户端（curl、git over HTTPS、Python 等）经 OneCLI 网关全部 TLS 失败。是迄今唯一在本窗口新开的、会导致功能直接不可用的问题，建议尽快给出发行版无关的 CA bundle 注入策略。

**已修复的测试/安装边界问题（低）**
- **[#4688](https://github.com/nanocoai/nanoclaw/pull/4688)**：#4628 新增的 `opencode.config.test.ts` 用例假设默认目录权限为 umask 022，导致 umask 非 022 的机器上 OpenCode provider 无法安装。已关闭。

**静默退化风险（PR 长期开放，非新 Bug）**
- **[#4384](https://github.com/nanocoai/nanoclaw/pull/4384)**：两个宿主轮询每次都全量重读会话消息历史（session DB 无裁剪），其中 1s 交付轮询尤甚。属性能/扩展性缺陷，修复 PR 自 2026-11-15 开放至今未合入，今日有更新。

---

## 6. 功能请求与路线图信号

本窗口没有纯粹的功能型 Issue；以下信号均属"安全与可运维性加固"，且都已有或接近有配套 PR，是下一版本最可能纳入的范围。

| 议题 | 性质 | 是否已有 PR | 纳入下一版本的判断 |
|---|---|---|---|
| [#4686](https://github.com/nanocoai/nanoclaw/issues/4686) 技能文档去除凭据粘贴指引 | 文档/安全 | 无 | **高概率**——纯 Markdown 改动，覆盖 add-gchat、add-github 等技能，风险极低 |
| [#4687](https://github.com/nanocoai/nanoclaw/issues/4687) 记录容器 ID 以回溯 overlay rootfs | hardening / 可观测性 | 无 | **中等概率**——需要落盘容器 ID 并在告警路径上暴露映射，涉及容器运行时改动，工期不确定 |
| [#4692](https://github.com/nanocoai/nanoclaw/issues/4692) 统一 CA bundle 注入 | 兼容性缺陷 | 无 | **中等概率**——企业 Linux 发行版支持是刚需，但需要设计通用路径，本窗口尚无实现 |
| [PR #2651](https://github.com/nanocoai/nanoclaw/pull/2651) 校验 ask_user_question 响应来源 | 安全 | 已有（待合并） | **中等概率**——自 2026-05-30 开放至今近 7 个月，标记为 hardening/security，建议维护者给出明确取舍 |
| [PR #4384](https://github.com/nanocoai/nanoclaw/pull/4384) 停止 mailbox 全量历史重读 | 性能 | 已有（待合并） | **高概率**——与 #3334 之后的异步化改造同源，属性能债，改动面在核心 mailbox |

---

## 7. 用户反馈摘要

**数据可用性说明：** 本窗口内置的 5 条 Issue 与 13 条 PR 的全部评论计数均为 0，无用户评论可供提炼满意度评价。以下内容提取自 Issue 正文与 PR 摘要中的表述，不含满意度判断。

**痛点 1：发行版差异未被覆盖的 TLS 信任链（#4692）**
用户场景是 openSUSE/SLES 主机自建部署。痛点本质不是某个库坏了，而是「Node 有 `NODE_EXTRA_CA_CERTS` 兜底，但在容器里跑的其他工具链没有同等兜底」——即 agent 沙箱中运行的不是单一运行时，信任配置必须跨语言栈一致。

**痛点 2：故障无法归因（#4687）**
用户场景是把 NanoClaw 放进有 EDR/AV/文件完整性监控的企业主机。当主机安全工具报出路径时，运维拿不到容器 ID → 对应不到会话。这是「企业接入后可运维性」的典型诉求：能跑起来，但出事定位不了。

**痛点 3：引导式文档反向诱导不安全行为（#4686）**
用户明确指出 add-gchat 的 `SKILL.md` 第 91–96 行要求把 service account JSON 直接粘贴到提示里。这反映出技能文档在「让集成尽量简单」和「别把凭据送进对话」之间失衡，属于用户对自身安全的主动反馈。

**痛点 4：升级重试丢数据（#4605）**
用户在更新失败后重试 cutover，结果可能回到更新前快照，丢失期间的新消息。这是最受伤害的一类反馈——用户按直觉操作（重试），反而造成数据损失。

**痛点 5：CLI 参数被静默吞掉（#4588）**
`--name=value` 与 `--name value` 语义不一致，可选 flag 无声丢失、不报错。用户抱怨的是"没有错误提示"而非功能缺失，指向错误可诊断性的普遍诉求。

---

## 8. 待处理积压

长期开放且今日有更新的重要项，按等待时长排序。

| 项目 | 类型 | 开放天数（至 2026-12-16） | 状态与建议 |
|---|---|---|---|
| [PR #2651](https://github.com/nanocoai/nanoclaw/pull/2651) `fix(interactive): validate pending question response origin`（`kind/hardening`, `[security]`，Hinotoi-agent） | 安全修复 | 约 200 天（自 2026-05-30） | **最长积压**。修复 `ask_user_question` 答案可能被来自非提问聊天/线程的响应冒领的问题。今日有更新但仍在 OPEN，建议维护者给出合入或关闭的明确决议。 |
| [PR #4384](https://github.com/nanocoai/nanoclaw/pull/4384) `fix(mailbox): stop host polls re-reading all session history`（`area/core`，IamAdamJowett） | 性能修复 | 约 31 天（自 2026-11-15） | 涉及核心 mailbox，1s 交付轮询全量扫描历史在多会话下随 DB 增长而劣化。今日有更新，建议优先合入。 |
| [PR #4279](https://github.com/nanocoai/nanoclaw/pull/4279) bump `aws-actions/configure-aws-credentials` 4.3.1 → 6.3.0 | 依赖 | 约 40 天（自 2026-11-06） | 跨两个大版本，含 `area/containers`，可能影响镜像发布流水线。今日有更新。 |
| [PR #4306](https://github.com/nanocoai/nanoclaw/pull/4306) bump `actions/github-script` 7.0.1 → 9.0.0 | 依赖 | 约 37 天（自 2026-11-09） | 大版本跨度，需评估 CI 脚本兼容性。今日有更新。 |
| [PR #4307](https://github.com/nanocoai/nanoclaw/pull/4307) bump `actions/labeler` 5.0.0 → 7.0.0 | 依赖 | 约 37 天（自 2026-11-09） | 三条 dependabot PR 同类，建议批量评审以减少队列噪声。 |

**维护者需注意的三点：**
1. **镜像刷新 PR 存在重叠**（[#4685](https://github.com/nanocoai/nanoclaw/pull/4685) 与 [#4691](https://github.com/nanocoai/nanoclaw/pull/4691) 均为 `v2026.11.0` 的 hardened 镜像刷新，时间戳分别为 `20261215T0249` 与 `20261215T0957`）。若机器人持续产出，需建立"新代旧"自动关闭策略，否则待合并队列会持续被镜像 SHA 刷新占据。
2. **dependabot 占待合并队列 3/8**，而真正有技术含量的 #4690（类型检查扩展）与 #4384（mailbox 性能）排在队列中。建议把 CI 门禁类 PR 的评审优先级置于依赖升级之上。
3. **两条已关闭的修复（#4683、#4589）关闭时均为 0 评论**，缺少面向用户的说明。由于 #4605 涉及数据丢失且影响范围横跨多个 release，建议在下一个 release 中标明该修复与建议的升级路径。

---

### 附：本窗口新建条目的完整清单（便于追踪）

| 编号 | 类型 | 状态 | 标题（节选） |
|---|---|---|---|
| [#4692](https://github.com/nanocoai/nanoclaw/issues/4692) | Issue | OPEN | OneCLI: no combined CA bundle on openSUSE/SLES hosts |
| [#4687](https://github.com/nanocoai/nanoclaw/issues/4687) | Issue | OPEN | Agent container IDs are never recorded |
| [#4686](https://github.com/nanocoai/nanoclaw/issues/4686) | Issue | OPEN | Avoid pasting raw credentials into chat prompts |
| [#4690](https://github.com/nanocoai/nanoclaw/pull/4690) | PR | OPEN | ci: type-check `setup/` and `scripts/` |
| [#4691](https://github.com/nanocoai/nanoclaw/pull/4691) | PR | OPEN | agent-images: v2026.11.0 → …20261215T0957 |
| [#4685](https://github.com/nanocoai/nanoclaw/pull/4685) | PR | OPEN | agent-images: v2026.11.0 → …20261215T0249 |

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

# LobsterAI 项目动态日报 · 2026-12-16

## 1. 今日速览

- **活跃度：高。** 过去 24 小时 PR 更新 23 条（关闭/合并 17、待合并 6），Issues 仅 1 条新开，无新版本发布，整体呈"高频提交、快速收敛"状态。
- 今日主线围绕 `release/2026.12.14` 分支的多端体验修复（Cowork 会话恢复、远程会话跨设备已读同步、Markdown 渲染）以及一批输入校验类安全加固 PR。
- 6 条待合并 PR 全部集中在同一作者手上，均为防御性输入校验修复（NIM 二维码凭据、MCP URL 内嵌凭据、工具过滤项、浏览器批注字段等），是今日最值得关注的评审队列。
- 唯一 Issue 为账号封禁申诉，反映内置模型接口被第三方签到插件调用触发的风控痛点，暂无 fix PR。

## 2. 版本发布

无新版本发布。

## 3. 项目进展

今日关闭/合并的 17 条 PR 中，以下为重要推进（PR 均标注 CLOSED，未区分合并/关闭状态）：

**多端能力扩展**
- [#3454](https://github.com/netease-youdao/LobsterAI/pull/3454) `feat(harmony)`：新增 HarmonyOS 伴侣应用于 `apps/harmony`，支持手机与平板、API 20；公共构建使用示例 bundle ID、关闭遥测，账号与支付集成独立（实时远程会话需额外条件）。这是今日唯一的全新平台形态。
- [#3450](https://github.com/netease-youdao/LobsterAI/pull/3450) `feat(mobile)`：iOS/Android「关于」页加入仓库与 MIT 许可链接（Star / Fork 跳转），并缩短中文同步提示；同时调整间距、支持更大字号。
- [#3447](https://github.com/netease-youdao/LobsterAI/pull/3447) `feat(terminal)`：在 Cowork 产物侧边栏为本地 DSH 绑定的会话新增交互式用户终端标签页（第一阶段），基于 `@xterm/xterm` 与 DSH 终端控制器，以用户系统权限运行。

**稳定性与跨端一致性**
- [#3449](https://github.com/netease-youdao/LobsterAI/pull/3449) `fix(cowork)`：加固停止恢复、会话视图加载与 PPT 封面；引入 per-session 停止阶段追踪（`requesting`/`unconfirmed`）与 steer guard，CUA/PTC 被动上下文恢复（承接 #3434）。
- [#3448](https://github.com/netease-youdao/LobsterAI/pull/3448) `fix(remote)`：桌面端、iOS、Android 间同步远程会话已读状态，避免旧回执清除新消息未读标记；移动端上传附件失败时保留草稿文件供重试；桌面端 173 项 Vitest 通过。
- [#3439](https://github.com/netease-youdao/LobsterAI/pull/3439) `fix(dsh)`：启动时安全恢复损坏的 DSH profile 配置文件（`profiles/lobsterai/package.json`、`cordis.patch.yml` 等），并提供隔离的 base-mode 回退。
- [#3453](https://github.com/netease-youdao/LobsterAI/pull/3453) `feat(renderer)`：遥测信息移至会话页脚并紧凑化输入区，渲染 PPT 模板封面。
- [#3451](https://github.com/netease-youdao/LobsterAI/pull/3451) `fix(ios)`：iOS 更新弹窗文案移除 App Store 引用，与 Android 对齐，同时影响 profile 无障碍标签。

**整体判断：** 项目今日向前推进的实质内容是"多端形态扩张 + 桌面会话可靠性 + 启动容错"，Release 分支修复密集落地，但尚未打 tag。

## 4. 社区热点

> 说明：所提供数据中所有 Issue/PR 的 👍 均为 0，PR 评论数缺失（`undefined`），Issue #3441 仅 1 条评论。因此"最活跃"只能按事件密集度判断。

1. **[Issue #3441 账号被禁用，申请解封](https://github.com/netease-youdao/LobsterAI/issues/3441)** — sunsgrace，2026-12-16 创建，1 条评论。今日唯一 Issue，也是唯一有讨论的条目。
2. **PR #3442–#3446 系列（作者 shengzhaowei）** — 同日连推 5 条同类输入校验修复，构成本日最大单点贡献簇。
3. **PR #3449 / #3453（作者 fisherdaddy）** — 针对 `release/2026.12.14` 的批量修复与渲染器更新。

**背后诉求：** 用户侧真正关心的是"账号能否正常使用"——申诉者明确承认使用第三方 DSH 签到插件来自动调用内置模型接口，希望获得误封豁免；提交侧则高度集中于"外部输入不可信"的边界加固，二者共同指向同一个隐含主题：**LobsterAI 的内置模型接口与 MCP/远程凭据面正在被非官方方式调用，安全与风控边界需要更清晰的规则与提示。**

## 5. Bug 与稳定性

数据中今日无崩溃/回归事件报告（Issues 中 0 条 bug 报告）；以下为 PR 中已给出修复方案的缺陷，按影响面排序，**均已有 fix PR**：

| 严重度 | 问题 | 状态 |
|---|---|---|
| **高（凭据泄露面）** | [#3443](https://github.com/netease-youdao/LobsterAI/pull/3443)：`parseHttpUrl` 接受 `https://user:secret@host/mcp` 形式 URL，内嵌凭据会被原样写入配置与日志。修复为 username/password 非空时返回 `null`。 | PR OPEN，待评审 |
| **高（鉴权绕过）** | [#3446](https://github.com/netease-youdao/LobsterAI/pull/3446)：NIM 二维码登录中 `normalizeBindResult` 仅做真值判断后 `String()`，对象型 token 变成 `[object Object]` 并被当作有效凭据；修复为仅接受 string 或有限数字。 | PR OPEN，待评审 |
| **中（提示词注入/长度绕过）** | [#3445](https://github.com/netease-youdao/LobsterAI/pull/3445)：浏览器批注锚点字段 `selectedText`/`name`/`role`/`tagName` 未做长度截断，超长页面文本可绕过限制进入 prompt。 | PR OPEN，待评审 |
| **中（工具过滤失效）** | [#3444](https://github.com/netease-youdao/LobsterAI/pull/3444)：`clean()` 对非字符串项执行 `String()`，`{}` 变成 `[object Object]` 并被保留为工具名；修复为仅保留字符串条目。 | PR OPEN，待评审 |
| **中（数据脏写）** | [#3442](https://github.com/netease-youdao/LobsterAI/pull/3442)：`normalizeCoworkSelectedTextSnippets` 仅按 `sourceType+sourceId+text` 判重，允许同 `id` 不同文本的片段；且未拒绝 `startOffset > endOffset` 的反向偏移。 | PR OPEN，待评审 |
| **中（渲染撕裂）** | [#3440](https://github.com/netease-youdao/LobsterAI/pull/3440)：超过 80 KiB 的 Markdown 预览会做第二遍 32 KiB/8 KiB 拆分，但该过程把列表与缩进代码当纯文本处理，可能把嵌套代码围栏与闭合标记拆开。 | PR OPEN，待评审 |
| **低（弹窗文案不一致）** | [#3451](https://github.com/netease-youdao/LobsterAI/pull/3451)：iOS 更新弹窗中英双语文案含 App Store 引用，与 Android 不一致。 | 已 CLOSED |

**值得注意：** 高严重度两项（#3443、#3446）均为 OPEN 状态，尚未进入合并流程，建议优先排期。

## 6. 功能请求与路线图信号

今日 Issues 中无显式功能请求；需求侧信号来自用户行为与已合入 PR：

- **终端能力（已落地阶段一）** — [#3447](https://github.com/netease-youdao/LobsterAI/pull/3447) 为本地 DSH 绑定会话提供交互式终端标签页，可能为后续多标签、远程终端铺路。
- **HarmonyOS 端（新增形态）** — [#3454](https://github.com/netease-youdao/LobsterAI/pull/3454) 引入原生 HarmonyOS 伴侣应用；公共构建禁用遥测、账号/支付解耦，信号是"开源版本与商业集成分离"的持续策略。
- **幂等的跨设备会话状态** — [#3448](https://github.com/netease-youdao/LobsterAI/pull/3448) 的已读状态同步与断线重连处理，可能是远程会话体验继续加码的前置工作。
- **PPT 模板封面渲染** — [#3453](https://github.com/netease-youdao/LobsterAI/pull/3453) 显示产物侧（演示文稿）继续投入。
- **由申诉反推的潜在需求** — Issue #3441 说明存在第三方签到插件调用内置模型接口的用法。这属于合规/限流层面的产品需求（自用场景的接口调用政策、风控触发条件的可见告警），暂无对应 PR。

## 7. 用户反馈摘要

来源：仅 [Issue #3441](https://github.com/netease-youdao/LobsterAI/issues/3441)（1 条评论，👍 0）。

- **痛点：** 2026-12-16 11:35 左右使用手机号 `138****2847` 登录时提示「账号已被禁用」，用户称无预警、无申诉入口提示，只能通过 GitHub Issue 申请解封。
- **自述触发原因：** (1) 介绍家人注册，可能被判定为恶意注册获取积分；(2) 曾用第三方 **DSH 签到插件**自动调用 LobsterAI 内置模型接口完成签到，推测触发风控。
- **使用场景：** 家庭/熟人圈层内的真实使用需求；插件仅用于签到管理便利，用户强调"无恶意行为、未商业化、未对外提供服务"。
- **态度：** 愿意整改（申诉中提及"已完成的整改…"，原文在此处截断），希望获得解封而非永久封禁。
- **不满意点：** 封禁判定缺乏事前告知与解释；正常用户因便利性工具被误伤，且缺少站内申诉通道。

## 8. 待处理积压

> 数据仅覆盖过去 24 小时，且所有条目均为 2026-12-15/16 新建，**不存在长期未响应的历史积压证据**。以下为当前需维护者跟进的最旧/最开放项：

1. **[#3441](https://github.com/netease-youdao/LobsterAI/issues/3441)** — 唯一 OPEN Issue，账号申诉有时效性，1 条评论需确认是否已由运营侧接管；同时建议沉淀"接口滥用政策 + 风控误判申诉路径"为文档。
2. **[#3446](https://github.com/netease-youdao/LobsterAI/pull/3446)** — 凭据校验绕过，OPEN，安全类，应最高优先评审。
3. **[#3443](https://github.com/netease-youdao/LobsterAI/pull/3443)** — URL 内嵌凭据入配置/日志，OPEN，安全类。
4. **[#3445](https://github.com/netease-youdao/LobsterAI/pull/3445)** / **[#3444](https://github.com/netease-youdao/LobsterAI/pull/3444)** / **[#3442](https://github.com/netease-youdao/LobsterAI/pull/3442)** — 同一作者的输入规范化修复，OPEN，为保持评审一致性建议打包处理。
5. **[#3440](https://github.com/netease-youdao/LobsterAI/pull/3440)** — Markdown 大文档拆分缺陷，OPEN，影响桌面渲染质量。
6. **[#3452](https://github.com/netease-youdao/LobsterAI/pull/3452) `Liuzhq/dev`** — 已 CLOSED 且无描述，为 dev 分支合并型 PR；建议后续避免此类无说明 PR 进入主仓库历史，降低可追溯性损耗。

**数据缺口提醒：** 本次数据中 PR 的评论数与合并/关闭状态未区分（全部标为 CLOSED），👍 全为 0，无法评估社区参与度与真实合并比例；建议在数据源侧补齐 `merged` 标记与 `comments` 字段，以便日报能给出准确的吞吐与互动指标。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报（2026-12-16）

## 1. 今日速览

过去 24 小时 Moltis 仓库活跃度偏低但质量导向明显：仅 1 条新 Issue 与 1 条 PR 状态更新。值得关注的是 PR #1353 已完成关闭，集中处理了一批 CodeQL 安全扫描告警，属于安全债清理动作。新开 Issue #1395 报告了配置文件编辑导致权限从 644 变为 600 的 Bug，目前尚无修复 PR。无新版本发布，社区互动（评论、点赞）均为 0，整体处于低讨论、重维护的平稳状态。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

- **PR #1353 [CLOSED] fix(security): resolve open CodeQL security scanning alerts**（作者 penso，创建 12-07，更新 12-16）
  链接：moltis-org/moltis PR #1353
  该 PR 旨在解决 CodeQL 代码扫描中所有可操作的告警，覆盖面较广：路径处理（path handling）、DOM 渲染、子进程参数构造、webhook 载荷反序列化、加密 nonce 初始化以及凭据传输。这是一次跨多个安全面的系统性加固，对项目安全基线有实质推进。注意该 PR 状态为 CLOSED 而非 MERGED，摘要被截断，无法确认是否已合并；建议维护者在后续站会确认其落地情况。

## 4. 社区热点

今日无高讨论度条目：Issue #1395 与 PR #1353 的评论数与点赞数均为 0/未提供。唯一可视为关注点是新开 Bug #1395，其诉求指向"用户仅编辑配置值却意外改变文件权限"，反映用户对配置文件权限被静默修改的敏感与不满。
链接：moltis-org/moltis Issue #1395

## 5. Bug 与稳定性

- **[OPEN] Issue #1395 — [Bug]: Editing a configuration value unexpectedly changes file permissions from 644 to 600**（作者 YaoAnthony，创建/更新 2026-12-15，0 评论，0 👍）
  链接：moltis-org/moltis Issue #1395
  严重程度：**中**。配置值编辑过程中文件权限被从 644 收紧为 600，属于静默副作用。虽然 600 更严格，但会破坏依赖组/其他用户读取配置的部署场景，且用户未预期到该变化。当前**无 fix PR**，修复需在配置写入路径上保留原有权限位。

## 6. 功能请求与路线图信号

今日无新增功能请求类 Issue。基于现有 PR #1353 的方向，可推断近期路线图侧重于**安全加固与代码扫描告警清零**，而非新功能扩展。Issue #1395 指向的配置写入权限保持问题，具备被纳入下一补丁版本的合理性，但尚无对应 PR 佐证。

## 7. 用户反馈摘要

- 真实痛点：Issue #1395 用户报告编辑配置后权限被意外改动，属于可复现的体验问题（作者已勾选"已搜索现有 Issue"与"使用最新版本"两个预检项）。
- 使用场景信号：存在以 644 权限共享配置文件的部署方式，说明 Moltis 在多用户/服务账户环境中被使用。
- 满意/不满意：今日数据中无正面反馈；不满意点集中在配置编辑的副作用与可预测性不足。
- 注：两条条目评论数均为 0，无法提炼更多用户声音。

## 8. 待处理积压

- **Issue #1395**：创建次日仍无评论与 fix PR，建议维护者尽快确认复现路径并标注优先级，避免沉淀为长期未响应 Issue。
  链接：moltis-org/moltis Issue #1395
- **PR #1353**：跨 9 天生命周期（12-07 创建、12-16 更新）后状态为 CLOSED，建议明确其是否已合并，若被关闭需说明原因或后续替代 PR。
  链接：moltis-org/moltis PR #1353

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报（2026-12-16）

> 数据来源：CoPaw (github.com/agentscope-ai/CoPaw) GitHub 公开数据；Issue/PR 链接标题在各条目中按原始数据保留。

---

## 1. 今日速览

过去 24 小时共 37 条 Issue 更新（新开/活跃 22、关闭 15）、43 条 PR 更新（待合并 23、合并/关闭 20），无新版本发布，活跃度处于高位。关闭量（15 Issues + 20 PRs）与新增量基本持平，说明积压处理节奏与社区上报节奏同步。今日议题集中在**桌面端启动/卡顿、渠道（QQ）附件与服务端安全治理失效、上下文记账与长会话膨胀、迁移顺序错乱**四条主线。值得注意的是，多个 2026 年 5–10 月的老 Issue 今日被集中关闭（如 #4678、#8115、#9095），配合 PR #8398 的关闭，显示维护者正在做一轮存量收敛。风险信号同样明显：安全相关的 #9244、#9243 仍为 OPEN 且无关联 PR，属于当前健康度上最薄弱的一环。

---

## 2. 版本发布

无新版本发布（过去 24 小时 Releases 为 0）。社区反馈仍大量基于 **v2.3.1 / v2.3.1-beta.3 / v2.3.0.post1** 版本，说明上述版本的存量缺陷是当前讨论主体。

---

## 3. 项目进展

今日合并/关闭的 PR（20 条中代表性项）：

- **PR #8398 [CLOSED] fix(desktop): speed up cold start and recover frozen WebView** — [了解详情](https://github.com/agentscope-ai/QwenPaw/pull/8398)
  针对 #8115 的桌面端冷启动阻塞（session-sync 卡住启动）、降级视图、WebView 冻结问题给出修复，同批导致 **Issue #8115 [CLOSED]**。这是今日对用户体感改善最大的一笔合并（`desktop.log` 轮转问题另开 PR 处理）。
- **PR #7794 [CLOSED] feat(providers): add DeepSeek V4 Flash capabilities** — [了解详情](https://github.com/agentscope-ai/QwenPaw/pull/7794)
  将 DeepSeek V4 Flash 的文档化能力写入内置 provider 目录与能力基线（图像输入、1,000,000 token 输入窗口、reasoning effort 取值），属于模型能力覆盖面的扩充。
- **PR #9266 [CLOSED] fix(plugins): keep register() from changing the parsed plugin manifest** — [了解详情](https://github.com/agentscope-ai/QwenPaw/pull/9266)
  修复 `_manifest_as_dict()` 以引用方式把 `manifest.meta` 传给 `register()` 导致的卸载/更新时报 `DEPENDENCY_ORIGIN_INVALID`（工具声明 `config_fields` 时触发）。
- **PR #8687 [CLOSED] docs(plugins): keep mutable plugin state in plugin-data, not the install directory** — [了解详情](https://github.com/agentscope-ai/QwenPaw/pull/8687)
  补齐插件存储文档，明确安装目录由 QwenPaw 管理、可能在更新时被替换。与 #9283（容器重建清空插件依赖）形成呼应，属于插件生态可维护性的基础补课。
- **PR #5417 [CLOSED] fix(server): patch uvicorn get_remote_addr/get_local_addr for Windows ProactorEventLoop** — [了解详情](https://github.com/agentscope-ai/QwenPaw/pull/5417)
  修复 Windows + Python 3.12+ 下 uvicorn 因 `peername` 端口字段为 bytes 导致每个 HTTP 请求 500 的问题。该 PR 自 2026-06-23 提交，历时近半年关闭。
- **PR #7795 [CLOSED] fix(skills): expand multi-agent collaboration trigger keywords** — [了解详情](https://github.com/agentscope-ai/QwenPaw/pull/7795)
  扩充多智能体协作技能的触发词，让首轮即可命中技能选择，而非依赖后续轮次。

同时今日关闭的相关 Issue 还包括 **#9095 [CLOSED]**（`pull_request_target` 工作流全员 `startup_failure`，0 jobs）、**#9279 [CLOSED]**（`pre-commit run --all-files` 在 main 上 mypy `arg-type` 报错）、**#4678 [CLOSED]**（800MB+ 数据下 full-backup 过慢）、**#9270 [CLOSED]**（任务名称右键重命名点击后被自动取消）。基础设施与流程类问题的清理比例明显偏高。

**整体评价**：本轮推进以「存量收敛 + 桌面端体验 + 插件正确性」为主，缺乏面向新功能的能力交付；风险面（安全治理、长会话上下文）尚未进入合并通道。

---

## 4. 社区热点

按今日评论数排序的焦点：

1. **Issue #7363 [CLOSED] 同步调用阻塞事件循环且 timeout 失效**（7 条评论）— [了解详情](https://github.com/agentscope-ai/QwenPaw/issues/7363)
   自 2026-08-27 报出，Windows 桌面端无响应 118–135 秒。跨三个多月最终关闭，是全榜评论最多项，反映**同步 IO 阻塞事件循环**是长期结构性痛点。
2. **Issue #9172 [CLOSED] QQ 通道入站附件下载失败被静默吞掉**（4 条评论）— [了解详情](https://github.com/agentscope-ai/QwenPaw/issues/9172)
   用户发图后机器人收到空消息、图片未落盘、日志无任何 ERROR/WARNING。诉求非常明确：**渠道层错误必须可见**，静默失败让用户只能看到"机器人装死"。
3. **Issue #9259 [OPEN] v2.3.1-beta.3 desktop composer 发送后文本残留（回归）**（4 条评论）— [了解详情](https://github.com/agentscope-ai/QwenPaw/issues/9259)
   会话路由切换到新 session 后文本从 localStorage 被恢复回输入框。属于近期版本引入的回归，用户对 beta 通道回归的容忍度正在下降。
4. **Issue #8092 [OPEN] 阿里系网关内容审查误报 `data_inspection_failed` 被归类为 bad_request**（3 条评论）— [了解详情](https://github.com/agentscope-ai/QwenPaw/issues/8092)
   用户配置 12 模型回退链却因错误分类错误而无重试、无 fallback，单轮对话直接被杀掉。核心诉求是**错误分类驱动重试/回退策略**。
5. **Issue #9253 [OPEN] SiliconFlow 内置 provider 硬编码 `api_key_prefix="sk-"` 拒绝官方 `pk-` 密钥**（3 条评论）— [了解详情](https://github.com/agentscope-ai/QwenPaw/issues/9253)
   配置表单直接拒绝合法密钥，属低修复成本、高阻塞感的体验缺陷。
6. **Issue #9285 [OPEN] 同一文件多次更新后不再显示文件链接**（3 条评论）— [了解详情](https://github.com/agentscope-ai/QwenPaw/issues/9285)
   用户需上翻历史才能找回被修改的 spec/design 文件，诉求是**会话内产物可追溯**。

**背后共性**：高频诉求集中在三处——(a) 失败要显式、可诊断；(b) 错误要能被策略层消费（重试/回退/降级）；(c) 长会话与多轮迭代中的可追溯性。这三者都是"智能体可用性"而非功能新颖性问题。

---

## 5. Bug 与稳定性（按严重程度）

### P0 — 安全治理失效（无 fix PR，OPEN）
- **Issue #9243 [OPEN] 四项安全设置完全无效**：cron 任务绕过治理、`denied_tools` 不生效、`agent.json` 的 `security` 无效、`policy.yaml` 损坏 — [了解详情](https://github.com/agentscope-ai/QwenPaw/issues/9243)
  影响版本 2.3.0.post1；数据中明确标注 items 1–3 会让相关防护不生效。
- **Issue #9244 [OPEN] Tool Guard 与治理规则失效**：HIGH 级别发现被覆盖、自定义规则漏掉 `append_file`、保存的规则路径漂移 — [了解详情](https://github.com/agentscope-ai/QwenPaw/issues/9244)
  **两项均无关联 PR**，且已连续活跃 3 天。这是今日最需要维护者响应的风险面。

### P1 — 会话/数据完整性、上下文失控（无 fix PR）
- **Issue #9302 [OPEN] 旧数据迁移把保留窗口前的历史追加到最近轮次之后** — [了解详情](https://github.com/agentscope-ai/QwenPaw/issues/9302)
  控制台会话看似"停在几周前"，近期内容像丢失（实际无数据丢失）。同源问题已有 **PR #9308 [OPEN] fix(chats): preserve legacy transcript migration order**（`size/S`，今日提交）— [了解详情](https://github.com/agentscope-ai/QwenPaw/pull/9308)，修复路径清晰。
- **Issue #9295 [OPEN] Compact 触发对中文密集上下文低估 5–7 倍，使 #7965 媒体回收失效** — [了解详情](https://github.com/agentscope-ai/QwenPaw/issues/9295)
  实测 42 条消息会话累积 **349 万 prompt tokens**（模型窗口 262K 的 13 倍），导致连续 68 次请求失败（首 token 120s 超时）。v2.3.0.post1 已含媒体回收修复，但回收挂在 compact 触发之后，判据失准使增长无界。**本项目前最严重的线上稳定性问题**，建议提级跟踪。

### P1 — 崩溃 / 白屏（无 fix PR）
- **Issue #9249 [OPEN] 同一 chunk 被两种 URL 加载时打开历史会话整页崩溃（Cannot destructure property 'v'）** — [了解详情](https://github.com/agentscope-ai/QwenPaw/issues/9249)
  托管 console 入口（`platform.agentscope.io`）打开任意历史会话即白屏；同一构建经 web app 入口正常，指向构建产物双路径加载问题。
- **Issue #9256 [OPEN] ReMeLight 记忆模型选择器每 ~100ms 轮询 `/api/models` 与 `/api/models/active`，永不结束** — [了解详情](https://github.com/agentscope-ai/QwenPaw/issues/9256)
  置于 2.3.1b3；代码路径在 main 未变，预计同样影响 main。既是 UI bug 也是无效请求放大。
- **Issue #9266（已由 PR #9266 关闭）**：插件重装/更新 `DEPENDENCY_ORIGIN_INVALID` — 已有 fix 并已合并。

### P2 — 体验回归与启动时序
- **Issue #9259 [OPEN] 桌面端 composer 发送后文本残留（回归）** — [了解详情](https://github.com/agentscope-ai/QwenPaw/issues/9259)（无 fix PR）
- **Issue #9303 [OPEN] turn 启动窗口内发消息被 raw `no_active_turn` toast 拒绝，steer 通道无回退到普通发送** — [了解详情](https://github.com/agentscope-ai/QwenPaw/issues/9303)（今日新开）
- **Issue #7841 [OPEN] 控制台在后端就绪前加载，模型列表与插件面板空白需手动刷新** — [了解详情](https://github.com/agentscope-ai/QwenPaw/issues/7841)
  今日已有 **PR #9305 [OPEN] fix(console): load plugins as they become ready during startup**（`size/M`）— [了解详情](https://github.com/agentscope-ai/QwenPaw/pull/9305)，且 **PR #9272 [OPEN] fix(desktop): reduce plugin startup stalls and recover initial workspace requests on Windows**（`size/XL`，2026-12-15）— [了解详情](https://github.com/agentscope-ai/QwenPaw/pull/9272) 覆盖 Windows 插件启动卡顿。
- **Issue #9283 [OPEN] 容器重建清空 `qwenpaw-creator` 插件依赖，插件永久 `failed`** — [了解详情](https://github.com/agentscope-ai/QwenPaw/issues/9283)（无 fix PR；与已合并的 #8687 文档说明互补）
- **Issue #9270 / #9095 / #9279 / #4678 / #8115 / #9172**：均已 CLOSED，见「项目进展」。

**已有关联 fix PR 的 Bug**：#9302→#9308、#7841→#9305、#8115→#8398(已合并)、#9216(渠道错误分类)→#9306。**无 fix PR 的严重项**：#9243、#9244、#9295、#9249、#9256、#9253、#9259、#9283。

---

## 6. 功能请求与路线图信号

结合今日 PR 走向判断，下一版本最可能纳入的是**启动/加载时序修复族**：#9305（插件就绪即加载，`size/M`）+ #9272（Windows 插件启动卡顿，`size/XL`）+ #8398（已合并冷启动优化）构成一条完整主线，直接对应 #7841 与 #8115 两类高频抱怨，落地概率高。

其余信号与判断：

- **渠道可重放投递与错误分类**：**PR #9309 [OPEN] fix(channels): return replayable outbound targets and add prepare_replay**（`size/L`）— [了解详情](https://github.com/agentscope-ai/QwenPaw/pull/9309) 与 **PR #9306 [OPEN] fix(channels): classify outbound target and closed response handle errors across RPC**（`size/XL`）— [了解详情](https://github.com/agentscope-ai/QwenPaw/pull/9306) 为 #9216 的两部分，今日同时活跃。这条线与 #9172（QQ 附件静默失败）、#8092（错误分类影响回退）指向同一诉求：**外发/入站错误需要分类且可重放**，是当前最成体系的路线图信号。
- **本地模型运行时升级**：**PR #9307 [OPEN] feat(local-models): upgrade llama.cpp to v1.1.1 for Flash and Piccolo**（`size/S`，今日）— [了解详情](https://github.com/agentscope-ai/QwenPaw/pull/9307)，把共享 llama.cpp 运行时从 `0.7.0-dev` 升到 v1.1.1。小改动、方向明确，易入下一版。
- **流式工具调用恢复**：**PR #9052 [OPEN] fix(providers): recover streamed tool calls split across deltas**（`size/XL`，Under Review，自 12-03）— [了解详情](https://github.com/agentscope-ai/QwenPaw/pull/9052)。`_parse_stream_response` 逐 delta 解析且无跨 delta 记忆，导致跨 delta 拆分的 `<tool_call>` 永远解析不出。属于流式解析的根因修复，价值高但审阅周期已两周。
- **Windows 文件投递与历史回放**：**PR #9197 [OPEN] fix(media): handle Windows verbatim paths, special filenames, and legacy history URLs**（`size/XL`）— [了解详情](https://github.com/agentscope-ai/QwenPaw/pull/9197)，覆盖 `\\?\` 前缀、URI 双重编解码不匹配、旧外发 staging 目录 URL。
- **消息导航与 steer 时间戳**：**PR #9187 [OPEN] fix(chat): stabilize message navigation and steer timestamps**（`size/XL`）— [了解详情](https://github.com/agentscope-ai/QwenPaw/pull/9187)，与今日新开的 #9303（steer 无回退）同域。
- **用户侧新需求（尚无 PR）**：#9285（多次更新文件后应保留文件链接，便于评审 spec/design）是明确的体验增强诉求；#9253（放开 provider 的 `api_key_prefix` 硬编码）属配置灵活性修复，成本低、收益直接，建议优先纳入。

---

## 7. 用户反馈摘要

**真实痛点（按出现频次）**

- **静默失败破坏信任**：#9172 用户发图后"机器人装死不回"，而 `qwenpaw.log` 无任何 ERROR/WARNING，用户无法区分权限、网络、代理还是载荷形状问题。同类问题在 #8092（审查误报导致 turn 被杀）与 #9303（raw `no_active_turn` toast）中反复出现——**失败诊断能力已成为智能体可信度的瓶颈**。
- **目录/配置硬编码阻挡合法用法**：#9253 中 SiliconFlow 官方 `pk-` 密钥被 `api_key_prefix="sk-"` 表单拒绝，用户形容为配置层直接不可用。
- **多轮迭代的可追溯性不足**：#9285 用户明确说"当文件被多次更新后 QwenPaw 就不再显示它"，导致评审 spec/design 必须手工上翻，工作流被打断。
- **长会话不可用**：#9295 使用方给出可复现量化证据——42 条消息、349 万 token、连续 68 次请求失败、首 token 120s 超时。这是**用生产数据提出的质量问题**，说服力最强。
- **启动期不可操作**：#7841、#9272 描述桌面端在后端/工作区未就绪时 UI 已可见但面板空白、Windows 上插件多时启动暂时无响应。多插件 + 多 agent 是其典型使用规模。

**使用场景画像**

Windows 11 桌面端（WebView2）+ Docker/容器部署双通道并存；插件组合较重（chrome、computer-use、longtext-input、prompt-optimizer-plus、file-tools、process-tools）；多 provider 回退链（如 12 模型跨 4 provider）与本地模型（Flash / Piccolo）并行；渠道以 QQ、Telegram、Web console 与 AgentScope 托管入口为主。用户角色偏向**个人开发者/重度自建用户**，对版本 beta 通道参与度高（反馈多来自 2.3.1b2/b3、2.3.0.post1、main）。

**满意/不满意**

- 不满集中于：beta 回归（#9259）、错误不可诊断（#9172、#8092）、安全开关"写了等于没写"（#9243、#9244）、上下文管理形同虚设（#9295）。
- 认可点可从关闭项侧面读出：桌面冷启动与 WebView 冻结（#8115/#8398）、备份性能（#4678）、CI 与仓库工程性（#9095、#9279）、插件安装正确性（#9266）均已得到处理，说明维护者对**工程基础设施类抱怨响应及时**；但对**安全治理与上下文记账**这两类影响生产可用性的问题响应偏慢（#9243/#9244 已活跃 3 天无 PR，#9295 亦无）。

---

## 8. 待处理积压（需维护者关注）

**超长期未收敛 Issue**

- **Issue #4678 [CLOSED 今日]** full-backup 在 800MB+ 数据下耗时数分钟 — [了解详情](https://github.com/agentscope-ai/QwenPaw/issues/4678)。自 2026-05-26 起挂起近 7 个月才关闭。
- **Issue #7363 [CLOSED 今日]** 同步调用阻塞事件循环 — [了解详情](https://github.com/agentscope-ai/QwenPaw/issues/7363)。自 2026-08-27，历时约 3.5 个月。
- **Issue #7841 [OPEN]** 控制台后端未就绪即加载（2026-09-17 起，已 3 个月）— 今日已有 **PR #9305** 对应，建议推动审阅闭环。
- **Issue #8092 [OPEN]** `data_inspection_failed` 错误分类错误（2026-10-03 起，已 2.5 个月）— [了解详情](https://github.com/agentscope-ai/QwenPaw/issues/8092)。与 #9216/#9306 的错误分类主线同源，建议纳入同一路线图批次而非继续单点挂起。
- **Issue #8115** 已于今日随 PR #8398 关闭；其"`desktop.log` 轮转"子项仍需单独 PR 跟进（数据中明确提及该子项另开 PR）。

**长期未合并 PR**

- **PR #9052 [OPEN, Under Review, size/XL]** 跨 delta 工具调用恢复（2026-12-03 起，已 13 天）— [了解详情](https://github.com/agentscope-ai/QwenPaw/pull/9052)。XL 体积 + 流式解析根因修复，建议分配明确审阅人，避免长期悬置。
- **PR #5417 [CLOSED 今日]** 自 2026-06-23 起滞留近 6 个月才关闭（Windows ProactorEventLoop 端口字段问题）— [了解详情](https://github.com/agentscope-ai/QwenPaw/pull/5417)。已关闭，但该滞留时长暴露 XL/平台兼容类 PR 的审阅吞吐问题，建议对 `size/XL` 队列做一次专项盘点（当前同时 OPEN 的 XL 有 #9052、#9306、#9309、#9197、#9187 等），这是下一周期合并吞吐的主要风险。

**待响应安全项（最高优先级）**：#9243、#9244 均 OPEN、无 fix PR、无关联 PR 记录（数据中标注 `Related PR(s): none`）。建议在下一份日报前至少给出确认或分诊结论。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报 · 2026-12-16

> 数据来源：ZeroClaw (github.com/zeroclaw-labs/zeroclaw) GitHub 过去 24 小时活动。链接均指向对应 Issue/PR 页面。

---

## 1. 今日速览

- 过去 24 小时 Issues 更新 **50 条**（新开/活跃 48，已关闭 2），PR 更新 **50 条**（待合并 49，已合并/关闭 1），**无新版本发布**。
- 工作流高度活跃但合并吞吐极低（合并 1 / 关闭 2），积压持续扩大：待合并 PR 达 49 条，其中包含多条 XL 级通道功能 PR。
- 讨论重心集中在 **安全与稳定性**（权限绕过、紧急停机、知识图谱隔离、成本计量失效）与 **runtime/daemon 可靠性**（超时、锁、RSS 增长），高危（risk:high）标签密度很高。
- 多条 P1/S0 安全类 Issue 仍处于 open/in-progress 状态，维护者审查带宽是当前最主要的瓶颈。

---

## 2. 版本发布

今日无新版本发布。

---

## 3. 项目进展

**今日唯一关闭的 PR：**

- [#11646](https://github.com/zeroclaw-labs/zeroclaw/pull/11646) `[CLOSED]` test(config): isolate null spelling aliases on macOS（risk:low, type:test）— 将 Unix foreign-null-spelling 策略测试改为在每组断言后清理符号链接，避免路径残留导致的互相干扰。属测试基础设施清理，不涉及运行时行为。

**推进中的关键 PR（尚未合并）：**

- [#12714](https://github.com/zeroclaw-labs/zeroclaw/pull/12714) fix(runtime): remove docker shell containers on timeout — 为每次 Docker shell 调用生成唯一容器名，超时/取消后精确移除，防止容器泄漏。
- [#13450](https://github.com/zeroclaw-labs/zeroclaw/pull/13450) fix(mcp): skip JSON-RPC notifications when reading HTTP responses — 修复 MCP Streamable HTTP/SSE 在服务器先发通知、后发响应时响应被错误反序列化的问题。
- [#13449](https://github.com/zeroclaw-labs/zeroclaw/pull/13449) fix(memory): read only the requested Markdown category when listing — 避免因单个 UTF-16LE 日志文件损坏而导致整个 Markdown 记忆列表不可用。
- [#13376](https://github.com/zeroclaw-labs/zeroclaw/pull/13376) fix(memory): merge consolidated updates only into owned entries — 与记忆归属隔离问题（见 #9647）方向一致。
- [#13451](https://github.com/zeroclaw-labs/zeroclaw/pull/13451) fix(cron): count Sunday once when a stepped weekday range wraps — 修复跨周六换行（如 `5-1`）时星期日重复计数的 cron 解析缺陷。

**整体判断：** 今日无里程碑级功能落地，进展主要体现在小而精准的缺陷修复上；通道类大 PR 仍在等待审查，项目向前推进幅度有限。

---

## 4. 社区热点

按评论数排序的讨论焦点：

| 排名 | 条目 | 评论 | 诉求 |
|---|---|---|---|
| 1 | [#7462](https://github.com/zeroclaw-labs/zeroclaw/issues/7462) | 19 | Windows 下 74 个测试失败——Unix 专用命令、路径语义、控制台编码（GBK 936）问题。CI 未覆盖 Windows 是长期缺口 |
| 2 | [#7432](https://github.com/zeroclaw-labs/zeroclaw/issues/7432) | 17 | 运行时/仪表盘登录/网关投递的路线图 tracker，绑定 **release:v0.9.1** |
| 3 | [#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) | 9 | 网页仪表盘中途停止 agent 会丢弃工具调用与思考过程（S1） |
| 4 | [#8519](https://github.com/zeroclaw-labs/zeroclaw/issues/8519) | 7 | cargo-audit 与 cargo-deny 忽略清单漂移，wasmtime-wasi CVE 待修复 |
| 5 | [#9390](https://github.com/zeroclaw-labs/zeroclaw/issues/9390) | 7 | 紧急停止仅写入 CLI 状态文件，运行时任何路径都不读取 |
| 6 | [#9284](https://github.com/zeroclaw-labs/zeroclaw/issues/9284) | 7 | 配置 flush 可覆盖并发写入 |

**趋势分析：** 讨论集中在两类——平台兼容性（Windows/CI 缺口）与**安全契约不闭环**（紧急停止、审计基线），说明用户已进入"生产化审视"阶段，关注的不再是功能有无，而是护栏是否真的生效。

---

## 5. Bug 与稳定性

按严重程度排列（均未有已合并 fix PR）：

**S0 — 数据丢失 / 安全风险**
- [#8279](https://github.com/zeroclaw-labs/zeroclaw/issues/8279) `delegate` 绕过父工具白名单，子 agent 可调用被策略排除的工具（P1，5 评论）。**尚无 fix PR。**
- [#9647](https://github.com/zeroclaw-labs/zeroclaw/issues/9647) 知识图谱无按 agent 归属隔离，任一 agent 可读写其他 agent 的知识（P1，status:in-progress，5 评论）。相关方向 PR [#13376](https://github.com/zeroclaw-labs/zeroclaw/pull/13376)。

**S1 — 工作流阻塞**
- [#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) 仪表盘停止 agent 丢失上下文（9 评论）。
- [#9333](https://github.com/zeroclaw-labs/zeroclaw/issues/9333) ACP 失败回合在切换会话后消失（status:in-progress）。相关 PR [#11572](https://github.com/zeroclaw-labs/zeroclaw/pull/11572) 暴露 plan 持久化失败。
- [#9191](https://github.com/zeroclaw-labs/zeroclaw/issues/9191) cron agent 任务无墙钟超时，in-flight 锁仅在进程启动时清理（cursor[bot] 提交）。
- [#9421](https://github.com/zeroclaw-labs/zeroclaw/issues/9421) 不完整的终止响应可能被报告为成功（provider:anthropic/compatible）。

**S2 — 行为降级**
- [#7462](https://github.com/zeroclaw-labs/zeroclaw/issues/7462) Windows 74 个测试失败。
- [#9284](https://github.com/zeroclaw-labs/zeroclaw/issues/9284) config flush 覆盖并发写入。
- [#9816](https://github.com/zeroclaw-labs/zeroclaw/issues/9816) anthropic provider 记录 `cost_usd: 0.0`，日/月预算上限永不触发（P1，status:in-progress）——**成本护栏实质失效**。
- [#8642](https://github.com/zeroclaw-labs/zeroclaw/issues/8642) MCP/工具 schema 克隆导致 agent 循环 RSS 无界增长（由 #5542 拆分）。
- [#6916](https://github.com/zeroclaw-labs/zeroclaw/issues/6916) shell/skill_tool 子进程无内存限制，可致容器 OOM。

**依赖安全**
- [#8519](https://github.com/zeroclaw-labs/zeroclaw/issues/8519) audit.toml/deny.toml 漂移 + wasmtime-wasi CVE。
- [#5869](https://github.com/zeroclaw-labs/zeroclaw/issues/5869) rumqttc v0.25.1 传递依赖 RUSTSEC 顾问群（status:blocked）。

---

## 6. 功能请求与路线图信号

**明确指向 v0.9.1（release:v0.9.1 标签）：**
- [#7432](https://github.com/zeroclaw-labs/zeroclaw/issues/7432) Runtime / 仪表盘登录 / 网关投递 tracker
- [#8289](https://github.com/zeroclaw-labs/zeroclaw/issues/8289) OIDC 里程碑：规范主体与入站认证。摘要显示核心 OIDC 栈与仪表盘登录已在 **v0.9.0（2026-11-12）** 合并发布，此条为收尾 tracker
- [#9644](https://github.com/zeroclaw-labs/zeroclaw/issues/9644) 在 v0.9.1 退役 Lucid 记忆后端，配置迁移到 SQLite（status:in-progress）

**安全增强类（P1）**
- [#9802](https://github.com/zeroclaw-labs/zeroclaw/issues/9802) RFC：为 in-flight 与网络操作补齐紧急停止契约（PR #9440 为第一步）
- [#3767](https://github.com/zeroclaw-labs/zeroclaw/issues/3767) 跨通道关键工具审批要求 TOTP（Telegram/Discord/Matrix 等），新增 `gated_commands` 配置
- [#9464](https://github.com/zeroclaw-labs/zeroclaw/issues/9464) Anthropic stored-profile OAuth 别名契约（由 PR #9420 实现，归属 #9496）

**通道扩展（PR 侧，规模大、未合并）**
- [#12316](https://github.com/zeroclaw-labs/zeroclaw/pull/12316) SimpleX 消息、语音笔记、加密通话（XL）
- [#12230](https://github.com/zeroclaw-labs/zeroclaw/pull/12230) 原生 Zulip 通道（XL，needs-author-action）
- [#13313](https://github.com/zeroclaw-labs/zeroclaw/pull/13313) / [#13330](https://github.com/zeroclaw-labs/zeroclaw/pull/13330) / [#13315](https://github.com/zeroclaw-labs/zeroclaw/pull/13315) / [#13316](https://github.com/zeroclaw-labs/zeroclaw/pull/13316) 私有 webapp 聊天通道系列：MVP、PWA、Markdown 渲染、历史保留窗口
- [#13272](https://github.com/zeroclaw-labs/zeroclaw/pull/13272) AI/ML API provider 与 web 搜索后端

**判断：** v0.9.1 的内核很可能是"OIDC 收尾 + Lucid 退役 + 紧急停止契约闭环"，通道扩展（SimpleX/Zulip/webapp）虽然推进积极但需大改，不太可能在同一次发布中全部着陆。

---

## 7. 用户反馈摘要

- **生产环境真实事故驱动修复：** #6916 明确提到是在生产中 LLM 退回 shell 命令时观察到容器 OOM 后提出的；#8642 源于 WSL2 上连续 OOM（#5542）的独立根因拆分。用户场景是**长驻 agent + 工具调用**。
- **失败模式可见性诉求：** #9333（ACP 失败回合消失）、#9421（不完整响应被标为成功）、#11572（plan 持久化失败被伪装成空计划）——用户反复表达"静默失败比报错更糟"。
- **护栏可信度不满：** #9390（紧急停止无运行时生效）、#9816（预算上限永不触发）、#3767（关键命令需 2FA）反映出运维方需要的是可验证的强制约束，而非仅在 CLI 层记录状态。
- **平台体验短板：** #7462 的 19 条评论是今日最高讨论量，Windows 用户在中文 GBK 控制台环境下的测试与使用体验仍未被 CI 覆盖。
- **自托管偏好：** #13313 的动机是"不再依赖第三方消息平台"，可由本机网页与 agent 对话——反映了对数据自持的需求。

---

## 8. 待处理积压

**长期未响应的 P1/高危 Issue（创建至今逾 5 个月，仍 open）：**
- [#5869](https://github.com/zeroclaw-labs/zeroclaw/issues/5869)（2026-04-18 创建，status:blocked）rumqttc 传递依赖 RUSTSEC 集群，被阻塞 8 个月。
- [#6916](https://github.com/zeroclaw-labs/zeroclaw/issues/6916)（2026-05-25）shell 子进程内存限制，仍 in-progress。
- [#3767](https://github.com/zeroclaw-labs/zeroclaw/issues/3767)（2026-03-17）跨通道 TOTP 审批——全列表最老的 P1 需求。
- [#7462](https://github.com/zeroclaw-labs/zeroclaw/issues/7462)（2026-06-10）Windows 测试套件，评论最多但无 fix PR。
- [#8279](https://github.com/zeroclaw-labs/zeroclaw/issues/8279)、[#9647](https://github.com/zeroclaw-labs/zeroclaw/issues/9647) 两个 S0 级权限隔离问题均无对应合并修复。

**待合并 PR 积压（需维护者审查）：**
- [#11999](https://github.com/zeroclaw-labs/zeroclaw/pull/11999)（2026-10-23 创建）dependabot actions 组 9 项升级，`needs-maintainer-review`，已待审近两个月。
- [#11572](https://github.com/zeroclaw-labs/zeroclaw/pull/11572)（2026-10-06）ACP plan 持久化失败暴露，待审 2 个月+。
- [#12230](https://github.com/zeroclaw-labs/zeroclaw/pull/12230) 标记 `needs-author-action`，XL 规模可能长期停在审查队列。
- [#12316](https://github.com/zeroclaw-labs/zeroclaw/pull/12316)、[#12714](https://github.com/zeroclaw-labs/zeroclaw/pull/12714) 均为 XL/高影响 PR，需优先分配审查资源。

**维护者关注建议：** 当前 49 条待合并 PR 对 1 条今日合并的吞吐比，是项目健康度的主要风险点；同时 S0 安全类 Issue 已积压数月，建议先冻结新通道类大 PR，集中清理 #8279、#9647、#9390 三条安全契约缺口。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*