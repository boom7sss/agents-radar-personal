# OpenClaw 生态日报 2026-12-07

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-07 23:50 UTC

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

# OpenClaw 项目日报 · 2026-12-07

> 数据来源：openclaw/openclaw GitHub 活动（过去 24 小时）。本报告仅基于所提供材料，部分字段（如 PR 评论数）在原始数据中未给出，已如实标注。

---

## 1. 今日速览

- 项目维持**极高活跃度**：24 小时内 Issues 更新 500 条（新开/活跃 308，已关闭 192），PR 更新 500 条（待合并 272，已合并/关闭 228），关闭率约 38%（Issues）与 46%（PR），属于“高吞吐、队列仍在累积”的状态。
- 发布 1 个新版本 **v2026.12.4**，主线聚焦**共享会话的安全恢复**与**模型权限外延**。
- 热点集中在**资源占用与性能回归**（ARM64/Windows 启动缓慢、内存飙升、Context 读取慢）以及**会话状态与消息丢失**类问题，多个 P0/P1 项仍处于 OPEN。
- 尚未合并的 PR 中有多个由机器人（roboclaw-bot）提交的安全与稳定性修复，安全边界（security-boundary）相关改动占比明显。

**活跃度评估：很高；健康度：活跃但稳定性压力偏大（多个 P0/P1 长期未闭合）。**

---

## 2. 版本发布

### v2026.12.4
- **Safer restart recovery in shared chats（共享聊天中更安全的重启恢复）**：若原始请求者未被保存、且已有其他成员加入会话，被中断的工作不再以“会话所有者”的权限继续执行。 (#212137，致谢 @joshavant)
- **Model permissions apply beyond chat（模型权限扩展到聊天之外）**：v2026.12.4 说明中该条描述被截断（“Tal...”），无法确认完整范围，本报告不做推断。

**破坏性变更 / 迁移注意事项**：所提供材料仅列出上述 Highlights，未包含破坏性变更或迁移说明，建议维护者核对完整 Release Notes 后再对外通告。

---

## 3. 项目进展

> 说明：材料中 PR 列表为“评论数最多”的 20 条，且均为 **OPEN** 状态，未提供今日具体合并/关闭的 PR 明细。因此本节仅能基于总体计数与待合并 PR 的推进方向描述。

- 计数层面：24 小时内 **228 条 PR** 已合并/关闭，**272 条**待合并，合并吞吐较高，但积压仍大于当日消化量。
- 若干修复型 PR 正处于“ready for maintainer look / waiting on author”阶段，方向包括：
  - 模型选择与备份回退重试：`#215248`（idle 模型选择后重试 backup）— https://github.com/openclaw/openclaw/pull/215248
  - 插件审批尊重显式 Full access：`#215255`（安全敏感）— https://github.com/openclaw/openclaw/pull/215255
  - WhatsApp 群组审批尊重发送者限制：`#215131`（P1，安全边界）— https://github.com/openclaw/openclaw/pull/215131
  - 生成式安全审计报告委派管理权限：`#214872` — https://github.com/openclaw/openclaw/pull/214872
  - Windows 卸载失败时保留 Startup 项：`#215151` — https://github.com/openclaw/openclaw/pull/215151
- **整体判断**：项目在“安全边界收紧”和“会话/审批一致性”两条线上持续推进；但因缺少合并明细，无法量化今日具体前进幅度。

---

## 4. 社区热点（按评论数）

| 类型 | 标题 | 标签/优先级 | 评论 | 链接 |
|---|---|---|---|---|
| Issue | Reduce Gateway startup memory on constrained ARM64 hosts | P2, crash-loop | 32 | https://github.com/openclaw/openclaw/issues/192547 |
| Issue | Startup regression 2026.10.1（Windows，启动 1030s vs 410s） | P2, 回归 | 24 | https://github.com/openclaw/openclaw/issues/168955 |
| Issue | Dated TODO sweep（机器人） | P3 | 21 | https://github.com/openclaw/openclaw/issues/114414 |
| Issue | 基线 RSS ~1.9 GB + SQLite 事务超时 | P1, message-loss, crash-loop | 18 | https://github.com/openclaw/openclaw/issues/181432 |
| Issue | Subagent 完成最终答案丢失 + 重复 settle 事件 | P2, session-state | 17 | https://github.com/openclaw/openclaw/issues/155119 |
| Issue | 大会话 Context 读取扫描全量 transcript | P1, ux-friction | 16 | https://github.com/openclaw/openclaw/issues/185111 |

- 讨论最热的是 **#192547（32 评论）** 与 **#168955（24 评论）**，均为**启动性能/资源**问题，反映受限硬件与 Windows 用户的真实摩擦。
- **#181432（P1，18 评论）** 从 ~300 MB 升至 ~1.89 GB RSS，是最受关注的稳定性回归之一。
- PR 侧材料未提供评论数（显示为 undefined），无法排名，但 `#159478`（选择性群聊参与）为 XL 且“ready for maintainer look”，值得关注：https://github.com/openclaw/openclaw/pull/159478

**背后诉求**：用户核心关切从“能用”转向“在资源受限/多平台（ARM64、Windows、macOS）下稳定且可预期”。

---

## 5. Bug 与稳定性（按严重程度排序）

**P0**
- **#194664** Control UI 中 Codex 受保护续跑阻塞所有后续消息，而 Stop 显示无活动运行（2026.11.1）。标签含 `linked-pr-open`。 https://github.com/openclaw/openclaw/issues/194664
- **#211931**（**CLOSED**）Control-UI 触发更新在 npm 安装上报 `no-target`；CLI 路径正常。已关闭。 https://github.com/openclaw/openclaw/issues/211931

**P1**
- **#181432** 基线 RSS ~1.9 GB + SQLite 事务超时（2026.10.5）— 无 fix PR 标签。 https://github.com/openclaw/openclaw/issues/181432
- **#185111** 大会话 Context 读取先扫全量 transcript（231,865 事件，19–25s 快照）— `source-repro`，无 fix PR。 https://github.com/openclaw/openclaw/issues/185111
- **#206032** 无效的后台结果放置标记阻断已有会话回复。 https://github.com/openclaw/openclaw/issues/206032
- **#196820** Control UI 在 `Element.getAnimations()` 循环中 ~100% CPU（2026.11.2，回归）。 https://github.com/openclaw/openclaw/issues/196820
- **#196512** Matrix E2EE 账户启动期间 reload/stop 导致 crypto store 进入不安全终态。 https://github.com/openclaw/openclaw/issues/196512
- **#133296** `secrets configure` 将共享 auth-profile 引用路由到 agent store（安全）。 https://github.com/openclaw/openclaw/issues/133296

**P2（精选）**
- **#168955** Windows 启动回归（已列热点）。
- **#155119** Subagent 最终答案丢失 + deliveryStatus 卡 pending。
- **#205202** 2026.11.9→11.10 更新被 Doctor legacy-main 迁移阻断（`fix-shape-clear`、`queueable-fix`），**有较明确修复路径**。 https://github.com/openclaw/openclaw/issues/205202
- **#196505** memory index 报 `worker task capacity reached` 而非重试（~864 MiB 语料无法完成）。

**已关闭**：#128140、#124306、#164972、#163139、#157614、#114067、#166583 等。

**小结**：多数 P0/P1 项**尚无已合并的 fix PR**（多为 `clawsweeper:no-new-fix-pr`），稳定性修复供给落后于问题发现速度。

---

## 6. 功能请求与路线图信号

| 需求 | 说明 | 相关 PR / 信号 | 纳入下一版本可能性 |
|---|---|---|---|
| 前台 WebChat 可强制检查点与受限让出 | #138990，长任务运行需状态更新与干净让出 | 需 product-decision | 中（需产品决策） |
| 非所有者渠道请求的调用者作用域调度 | #187264，`needs-security-review` | 安全评审依赖 | 中低 |
| 沙箱 agent 可选使用 `skill_workshop` | #91676，opt-in，默认 false | PR `#215245` 改进了技能指令匹配 | 中（有相关性 PR） |
| 独立进度流命令文本长度限制 | #157614（**CLOSED**） | — | 已关闭 |
| 选择性参与群聊 | PR `#159478`（XL，ready for maintainer look） | 直接对应功能 PR | 中高（若维护者通过） |

**判断**：与已有开放 PR 直接对应的需求（群聊参与、技能指令匹配）更可能近期落地；涉及安全评审的请求（#187264）节奏将受安全流程制约。

---

## 7. 用户反馈摘要

**痛点**
- **资源与性能**：受限 ARM64 主机 1 GiB 限制下 Gateway 就绪后仍 OOM（#192547）；Windows 启动从 ~410s 恶化到 ~1030s（#168955）；RSS 从 ~300 MB 飙至 ~1.9 GB（#181432）；`openclaw --help` 在含 `plugins` 键时慢约 35 倍（#114067，已关闭）。
- **消息与会话可靠性**：多起 **message-loss / session-state** 类问题（#155119、#206032、#166583），用户反馈“失败看起来像成功”，缺乏可诊断性。
- **可观测性不足**：cron 因 exec-approval 中断却不报原因（#138528）；archive 返回泛化错误、无法定位阻塞（PR #215256）。
- **可复现性诉求**：多名报告者（如 #160494）明确表示“不会猜测”，强调凭据/回执信息不足，反映诊断工具欠缺。

**使用场景**：Telegram 长会话、Slack 共享 builder、WhatsApp 群组审批、Matrix E2EE、Wear OS/Android 通知回复、oMLX/Ollama/llama-cpp 本地模型。

**满意/不满意**：材料以缺陷报告为主，未见明确正向反馈条目；从“CLOSED”数量看部分问题已被响应关闭。

---

## 8. 待处理积压（提醒维护者关注）

- **#114414** Dated TODO sweep（2026-07-27 起，21 评论，仍 OPEN）：机器人持续生成的过期 TODO 清单，建议维护者批量清理以降低噪音。 https://github.com/openclaw/openclaw/issues/114414
- **#91676**（2026-06-09 起，仍 OPEN，`needs-security-review` + `needs-product-decision`）：跨越多轮仍无结论，需明确取舍。
- **#114067** 与 **#163139** 已关闭，但同类“CLI 性能 / Windows 插件 reload EPERM”根因问题仍可能出现，建议跟进回归监控。
- **#160494**（`stale` 标签，15 评论）：cron 会话轮换准入拒绝问题，fix-shape 已清晰但缺维护者评审。
- **PR**：`#159478`（XL，2026-09-27 创建，ready for maintainer look）等待已久，涉及群聊核心行为，建议优先安排维护者评审。

---

*注：本报告严格依据所提供的 OpenClaw GitHub 数据生成；PR 评论数、完整 Release Notes 与今日合并明细在原始材料中未提供，相关处已作说明，未作推断补充。*

---

## 横向生态对比

# 个人 AI 助手 / 智能体开源生态横向对比报告（2026-12-07）

> 本报告严格基于所提供各项目日报生成；活跃度数字均取自各报告"今日速览"与统计口径（Issues/PR 更新条数）。原始材料中缺失的字段（如多数 PR 评论数）不作推断。

---

## 1. 生态全景

个人 AI 助手与自主智能体开源生态正处在"**功能铺开期收尾、稳定性与安全债集中偿还**"的阶段：头部项目（OpenClaw）维持 500 量级的 Issues/PR 日吞吐，而多数中小项目进入 bug 收敛与积压清理节奏。安全边界（审批、沙箱、凭据、文件写入越界）是当日最普遍的共性主题，Hermes Agent、Moltis、ZeroClaw、OpenClaw 均有相关高危条目。与此同时，**"静默失败"**——配置或操作不报错却无效（投递丢弃、审批绕过、降级无告警）——成为跨项目最高频的用户痛点。本地集成（编辑器 ACP、iMessage 本地后端、本地模型）与渠道可靠性是第二条主线。整体看，行业关注点正从"能否跑起来"转向"**多平台、资源受限、多 profile 下是否稳定且可预期**"。

---

## 2. 各项目活跃度对比

| 项目 | Issues 更新（新开/活跃 · 关闭） | PR 更新（待合并 · 合并/关闭） | Release | 健康度评估 |
|---|---|---|---|---|
| **OpenClaw** | 500（308 · 192） | 500（272 · 228） | **v2026.12.4** | 极活跃；稳定性压力大，多个 P0/P1 长期未闭合，fix PR 供给落后 |
| **NanoBot** | 5（2 · 3） | 50（8 · 42） | **v0.5.0「Brand New Day」** | 良好；处于大版本落地期，存储层破坏性变更需关注升级兼容 |
| **Hermes Agent** | 50（42 · 8） | 50（42 · 8） | 无 | 高强度但合并率低（约 16%），安全债集中暴露 |
| **PicoClaw** | 1 关闭 | 7（2 · 5） | 无 | 中低活跃，以清理 2026-03 遗留积压为主，社区互动信号偏弱 |
| **NanoClaw** | 2（2 · 0） | 11（8 · 3） | 无 | 偏高但重心单一；iMessage 本地渠道出站可靠性长期未闭环 |
| **NullClaw** | 0 | 1（1 · 0） | 无 | 低活跃，稳态积压 |
| **IronClaw** | 1（活跃） | 12（0 · 12） | 无（1.4.1-rc.2 PR 已关闭但无对应 Release） | 高合并、低新增，集中消化长期挂起 XL 改动；单人贡献全部关闭 PR |
| **LobsterAI** | 1 | 12（2 · 10） | 无 | PR 吞吐健康；维护重心转向稳定性收敛 |
| **TinyClaw** | — | — | — | 过去 24 小时**无活动** |
| **Moltis** | 25（17 · 8） | 24（12 · 12） | 无 | 高维护强度，Issue→PR 闭环快；但单人维护 + 修复 PR 排队待合并 |
| **CoPaw** | 20（19 · 1） | 44（40 · 4） | 无 | 输入远大于输出；CI 全量故障（#9095）为潜在根因 |
| **ZeptoClaw** | — | — | — | 过去 24 小时**无活动** |
| **ZeroClaw** | 16（16 · 0） | 50（50 · 0） | 无 | **高活跃、零交付**；含 1 条 S0 审批绕过，评审通道为瓶颈 |

> 口径说明：OpenClaw 计数为 500 条上限截断值；各项目 PR 评论数普遍缺失，热度判断依据评论数、优先级标签与更新频率。

---

## 3. OpenClaw 在生态中的定位

- **规模量级独一档**：日 Issues/PR 各 500 条，远超次高的 Hermes Agent、ZeroClaw、NanoBot（50 量级）一个数量级，社区规模、贡献者密度与问题暴露面均居首位。
- **技术路线差异**：作为核心参照，其发布节奏最规律（当日唯一双 Release 之一，与 NanoBot 并列），主线明确聚焦"**共享会话的安全恢复**"与"**模型权限外延**"——即多成员会话下的权限降级与模型权限边界，这与多数同类聚焦单一用户/单渠道的模式不同。
- **安全边界处理最系统化**：有专门的 security-boundary 标签体系与机器人（roboclaw-bot）驱动的安全修复 PR，审批一致性与会话一致性是持续主线，比 Hermes Agent（安全条目多为用户上报、无 fix PR）、ZeroClaw（S0 审批绕过无 fix）更成体系。
- **代价是稳定性债务**：多个 P0/P1（RSS 从 ~300 MB 涨至 ~1.9 GB、ARM64 OOM、Windows 启动 410s→1030s）长期未闭合，且多为 `no-new-fix-pr`，说明"高吞吐发现问题"快于"修复供给"，与中小项目"修复快但输入少"形成对比。
- **平台覆盖最广**：Telegram、Slack、WhatsApp、Matrix E2EE、Wear OS/Android、oMLX/Ollama/llama-cpp 本地模型，渠道与硬件矩阵远超其他项目。

---

## 4. 共同关注的技术方向

| 方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **安全边界一致性与审批可靠性** | OpenClaw、Hermes、Moltis、ZeroClaw、IronClaw | OpenClaw：插件审批尊重显式 Full access、WhatsApp 群审批尊重发送者限制；Hermes：递归删除绕过写保护、密钥泄露子进程；Moltis：Landlock/argv 路径拒绝/SAFE_BINS 白名单；ZeroClaw：S0 审批绕过、glob_search 沙箱可见性；IronClaw：`shell` 越界写 vs `write_file` 拒绝且文档未声明 |
| **"静默失败"治理（可观测性）** | OpenClaw、NanoBot、Hermes、NanoClaw、Moltis、CoPaw、ZeroClaw | 投递静默丢弃（Hermes SimpleX/cron、NanoClaw iMessage、CoPaw 频道投递）、降级无告警（CoPaw #8867 记忆后端、Moltis heartbeat 忽略 active_hours）、配置被忽略（CoPaw `--model`、ZeroClaw 未知 runtime.kind 静默回退） |
| **资源与性能回归** | OpenClaw、Hermes、LobsterAI | OpenClaw：ARM64/Windows 启动、RSS、Context 全量扫描；Hermes：change-watcher 占 1.5 核；LobsterAI：长会话内存回收（#3319） |
| **多会话 / 多 profile 隔离** | OpenClaw、NanoBot、Hermes | OpenClaw：共享会话重启恢复；NanoBot v0.5.0：多会话互不干扰；Hermes：单网关承载 7 profile 的密钥/结果串用 |
| **本地优先 / 编辑器集成** | NanoBot、NanoClaw、OpenClaw | NanoBot：ACP 编辑器 stdio 驱动（#7050）；NanoClaw：iMessage 原生本地后端；OpenClaw：本地模型 oMLX/Ollama/llama-cpp |
| **上下文与内存预算效率** | OpenClaw、NanoBot、IronClaw | OpenClaw：大会话 Context 读取慢；NanoBot：闲置压缩复用模型输入（#7057）、MCP 工具说明按需返回（#7051）；IronClaw：主动压缩阈值由模型窗口推导 |
| **模型供应商可扩展性** | PicoClaw、CoPaw、Moltis、ZeroClaw | PicoClaw：LLMTR 作为 OpenAI 兼容 provider；CoPaw：接入国产决策模型 zleap；Moltis：provider failover；ZeroClaw：Perplexity/TrustedRouter/LowRefusal |
| **CI / 供应链安全** | CoPaw、ZeroClaw、Hermes、Moltis | CoPaw：`pull_request_target` 全量 startup_failure 阻断 40 条 PR；ZeroClaw：RUSTSEC-2026-0649；Hermes：npm 19 个 CVE；Moltis：Dependabot 安全告警清理 |

---

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构关键差异 |
|---|---|---|---|
| **OpenClaw** | 全功能个人助手 + 共享会话 + 多渠道 | 广泛终端用户 / 多成员协作 | 权限/会话模型最复杂；多渠道 + 多硬件；有独立安全边界体系 |
| **NanoBot** | 多会话并行 + WebUI + ACP 编辑器 | 开发者 / 桌面重度用户 | Rust 生态（.go 循环、MCP、存储层重构）；强调桌面端细节打磨 |
| **Hermes Agent** | 多 profile 单网关 + 多渠道投递 | 多账号运营者 / 桌面自动化 | Python 3.14/PM 安装等环境敏感；SimpleX/cron 等渠道多样性 |
| **PicoClaw** | 轻量嵌入（Sipeed）+ provider 目录 | 嵌入式 / 硬件爱好者 | Go；agent loop 拆分为 `agent_*.go`，上游重构快、下游 fork 适配成本高 |
| **NanoClaw** | iMessage 本地后端 + Apple Container | macOS 本地优先用户 | 依赖 `@spectrum-ts/imessage-local` 原生后端；launchd 权限模型受限 |
| **NullClaw** | 精简 `web_search` 工具链 | 轻量工具使用者 | Zig；无 API key 公共端点检索 |
| **IronClaw** | 沙箱默认化 + 可插拔内存 + 学习机制 | 追求安全隔离的开发者 | Rust + wasmtime；Pi 沙箱设为启动默认；MCP 绑定内存后端 |
| **LobsterAI** | 多平台 IM（8 渠道）+ 桌面伴侣 | 中文 IM 用户 / 拟人化助手 | 统一 IM 斜杠命令子系统；DSH/Cowork 会话生命周期治理 |
| **TinyClaw / ZeptoClaw** | — | — | 当日无活动，无法评估 |
| **Moltis** | 安全加固（SSRF/webhook/scope）+ 多渠道 | 企业内网 / 代理环境部署 | HTTP/REST/GraphQL/终端统一 API-key scope；MCP 协议协商 |
| **CoPaw** | 国产化平台 + 频道层 + Console | 信创/国产软硬件用户 | `agentscope` 系；ARM64/UOS/麒麟实测场景；`agent2api` 兼容层 |
| **ZeroClaw** | 策略治理（supervised SOP）+ 沙箱 | 安全敏感 / 合规场景 | Rust；S0–S2 分级；provider 生态扩张中；v1.0.0 路线图（#12712） |

---

## 6. 社区热度与成熟度

**第一梯队（超大规模，高吞吐）**
- **OpenClaw**：社区最大、问题最多，处于"规模领先但稳定性追赶"阶段。

**第二梯队（50 量级，快速迭代）**
- **NanoBot**（v0.5.0 刚落地，破坏性变更窗口）、**Hermes Agent**（安全集中爆发，合并率低）、**CoPaw**（输入 20:输出 1，CI 阻断）、**ZeroClaw**（16 Issue / 50 PR 零合并，冲 v1.0.0）。

**第三梯队（10–25 量级，质量巩固 / 清理）**
- **Moltis**（安全清扫 + 单个维护者瓶颈）、**IronClaw**（12 PR 全关闭，消化积压）、**LobsterAI**（10 PR 关闭，稳定性收敛）、**NanoClaw**（iMessage 单一痛点收敛）。

**第四梯队（个位数，低活跃 / 积压）**
- **PicoClaw**（清 2026-03 遗留）、**NullClaw**（1 条 PR 积压一月）；**TinyClaw / ZeptoClaw 当日无活动**。

**成熟度判断**：只有 OpenClaw 与 NanoBot 具备规律发布能力；多数项目处于"问题发现快于修复合并"的中间态（Hermes、CoPaw、ZeroClaw 待合并 PR 分别为 42/40/50 条）。

---

## 7. 值得关注的趋势信号

1. **"审批可信度"成为安全新前线**：ZeroClaw 的 S0（审批被绕过）、OpenClaw 的插件审批/群审批、Moltis 的 setup code 与 scope 统一、Hermes 的 denial breaker 未记录，均指向同一命题——**策略声明必须与执行一致且可见**。开发者应把审批链视为一级安全资产而非 UI 附属。

2. **静默失败 = 信任损耗**：跨 6 个项目高频出现（投递丢弃、降级无告警、配置被忽略、"失败看起来像成功"）。行业趋势是从"能跑"转向"**失败要显性、可诊断、可自愈**"。建议优先建设错误可观测性与降级告警。

3. **资源受限与跨平台是真实战场**：ARM64 OOM、Windows 启动回归、macOS Python 3.14、麒麟/UOS、企业代理后的 DNS 失败——非主流环境缺乏回归覆盖是共性缺陷。**主流路径之外的回归测试**是高价值缺口。

4. **本地优先与编辑器集成回暖**：NanoBot ACP、NanoClaw iMessage 原生后端、OpenClaw 本地模型，显示用户偏好"数据不出本机 + 工具嵌入现有工作流"。

5. **上下文/内存预算工程化**：NanoBot、IronClaw、OpenClaw 均在压缩阈值、MCP 工具说明、摘要上界上做精细化，说明**长会话成本与稳定性**是下一阶段核心工程问题。

6. **国产化与 provider 生态扩张**：CoPaw 的 zleap/信创栈、PicoClaw 的 LLMTR、ZeroClaw 的多 provider 接入，反映**模型供应商可插拔**从"加分项"变为"标配"。

7. **维护带宽是普遍瓶颈**：Moltis（单人 12+ PR）、IronClaw（单人 12 条关闭 PR）、CoPaw/ZeroClaw（待合并 40/50 条），提示社区项目应尽早设计**评审冗余与 PR 合并 SLA**，否则积压会从 Issue 转移到 PR。

8. **CI / 供应链安全需前置**：CoPaw 的 `pull_request_target` 全量故障直接冻结 40 条 PR，ZeroClaw 的 RUSTSEC 告警、Hermes 的 npm CVE 表明——**CI 可靠性与依赖安全是交付能力的隐性基础设施**。

---

*注：本报告仅基于 2026-12-07 各项目日报数据；OpenClaw 计数为 500 条上限截断值，PR 评论数在多数项目材料中缺失，热度排序以评论数可用者为据。*

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报（2026-12-07）

## 1. 今日速览

今日项目活跃度处于**高位**：过去 24 小时 50 条 PR 更新（8 条待合并、42 条已合并/关闭），主要围绕 **v0.5.0「Brand New Day」** 的发布与收尾展开。新版本正式发布，配套的安全/存储重构 PR 与大量 WebUI 打磨 PR 同步合入。Issues 侧共 5 条更新，3 条已关闭、2 条仍开启，均为 bug 或增强类，其中消息 ID 类型回归问题（#7053）值得关注。整体看，项目正处于一次较大版本迭代的落地阶段，健康状况良好，但 0.5.0 引入的破坏性变更需关注升级兼容性。

## 2. 版本发布

**v0.5.0: nanobot 0.5.0: Brand New Day**（对应发布 PR #7055，已关闭）
https://github.com/HKUDS/nanobot/releases

- **核心亮点**：强化多会话（Chats）体验——用户可"同时推进多个对话"，当后台任务（如补丁审查）完成时，返回对应会话即可看到回复，且各会话上下文互不干扰（"neither conversation has moved"）。发布说明以真实使用场景叙述，强调"接着上次的话题继续"的连续性。
- **破坏性变更（需重点注意）**：随版本合入的 **#7052 refactor(storage)!** 退役了旧版历史与代理迁移（retire legacy history and proxy migrations）。0.4.x 是兼容窗口，该 PR 为 0.5.0 带来了存储层的不兼容调整。
- **迁移注意事项**：使用旧 JSONL 历史或"按功能代理 URL"配置的用户需在升级前完成迁移；相关转换器此前已由 #6518 退役，升级后不再自动兼容。

## 3. 项目进展

今日合入/关闭的 PR 主要覆盖以下方向（多数为 `priority: p2`）：

- **版本与存储**：#7055 发布 PR（CLOSED），#7052 存储层重构（OPEN，非破坏性不合并的收尾性质，上文已述）。
- **WebUI 打磨（多 PR 集中合入）**：#7048 重构 MCP 管理对话框 Tools 页签；#7049 修复上下文环在输入框内的布局；#7047 修复相邻按钮 tooltip 宽容区遮挡问题（呼应 Issue #7030）；#7042 新增从设置页关闭（Shutdown）后台实例的功能；#7043 修复子代理抽屉的背景模糊失效。
- **频道修复**：#7046 修复 Slack 线程在"从头处理"时的冗余历史注入（直接对应 Issue #7037）。
- **其他**：#7045 移除会话标题人工验证清单（仅文档删除，行为与测试不变）。

**推进程度评估**：v0.5.0 发布完成是今日最大里程碑；WebUI 与 Slack 频道的一批小修复显著提升了桌面端交互质量。开放式 PR 侧仍有若干实质性能力在评审中（见下节），预计将进入后续小版本。

## 4. 社区热点

今日数据中评论数字段多处缺失（`undefined`），热度信号主要来自 PR 标题的优先级标签与新版本受关注度。几个值得关注的开放 PR：

- **#7050 feat(acp): 让本地编辑器通过 stdio 驱动 nanobot**（OPEN）
  https://github.com/HKUDS/nanobot/pull/7050
  允许 ACP 编辑器以本地子进程方式启动 `nanobot acp --workspace`，支持发送提示、流式回答与工具状态、中途取消并继续同一对话，无需网关或网络监听。契合"本地优先/编辑器集成"诉求。
- **#7057 fix(memory): 为闲置压缩复用已验证的模型输入**（OPEN）
  https://github.com/HKUDS/nanobot/pull/7057
  解决闲置会话在到达模型前因本地估算超预算而无法摘要的问题。
- **#7051 perf(mcp): 工具搜索命中时一并返回服务器指令**（OPEN）
  https://github.com/HKUDS/nanobot/pull/7051
  减少初始系统提示中无关服务器的使用说明，降低上下文开销。
- **#7044 feat(webui): 搜索已持久化的对话文本并跳转到匹配消息**（OPEN）
  https://github.com/HKUDS/nanobot/pull/7044
  扩展 Ctrl+K 搜索到历史会话正文，解决重载后旧回答搜不到的问题。
- **#6499 feat(web): 新增 google-browser-scraper 作为 web_search 提供方**（OPEN，创建于 2026-10-27）
  https://github.com/HKUDS/nanobot/pull/6499

**背后诉求**：社区明显关注 **编辑器/本地集成（ACP）**、**上下文与内存预算效率**、**WebUI 搜索与可管理性** 三大方向。

## 5. Bug 与稳定性

按严重程度排列：

1. **【高｜回归｜无 fix PR】** #7053 整数消息 ID 仍导致子代理重载失败：NapCat 与 cron 任务在 #6882 前保存的记录受影响
   https://github.com/HKUDS/nanobot/issues/7053
   #6882 已让 Telegram 输出文本 ID，但核心仍原样透传 `message_id`（`agent/loop.py#L706`），导致旧数据触发问题。属 #6879 的后续回归，建议优先处理——涉及数据兼容与后台任务恢复。
2. **【中｜已关闭】** #7033 模型 @ 自己并与自己对话，多轮后仍未察觉
   https://github.com/HKUDS/nanobot/issues/7033
   已关闭，但数据中未见对应 fix PR 编号，建议在发布说明中标注根因。
3. **【低｜已关闭】** #7030 WebUI 顶栏 tooltip 在悬停相邻按钮时显示上一个动作
   https://github.com/HKUDS/nanobot/issues/7030
   已由 #7047 修复（悬停宽容区让位相邻触发器）。
4. **【低｜已关闭】** #7037 Slack 线程上下文注入冗余触发（机器人见证线程诞生、无提及策略场景）
   https://github.com/HKUDS/nanobot/issues/7037
   已由 #7046 修复（从头处理线程后记住该线程，避免重复拉取历史）。
5. **【低】** 附带观察：#7043（子代理抽屉背景模糊因父级 `clip-path` 生成 backdrop root 失效）与 #7049（上下文环布局）均为 WebUI 视觉/体验回归，均已闭环。

## 6. 功能请求与路线图信号

- **#7058 [enhancement] 让默认 exec 等待时间（yield_time_ms）可配置**（OPEN，0 评论）
  https://github.com/HKUDS/nanobot/issues/7058
  背景：#6385 后 `exec` 省略 `yield_time_ms` 时最多等待 1000ms，未完成的命令以会话形式交回。用户认可"agent 不应卡死在永不返回的工具调用中"的初衷，但希望等待时长可配置。**纳入下一版本的可能性较高**——改动局部、与现有会话机制一致。
- **ACP 编辑器集成（#7050）**：若合入，将显著扩展"本地编辑器驱动 nanobot"的使用场景，是路线图上较强信号。
- **WebUI 搜索持久化（#7044）** 与 **MCP 工具说明暴露（#7048，已合）** 显示 WebUI 正从"能用"走向"好用"。
- **web_search 新提供方（#6499）**：引入真实浏览器抓取型提供商，反映对搜索结果质量/代理控制的诉求。

## 7. 用户反馈摘要

- **真实痛点**：后台任务（cron、NapCat）在升级后因消息 ID 类型变更而重载失败（#7053），影响长时间运行的自动化场景；模型自问自答（#7033）暴露多轮自我指涉的可靠性缺口；exec 默认超时不可调（#7058）对需要较长命令的用户造成频繁的会话交接。
- **使用场景**：多会话并行推进（发布规划 + 代码审查）、Slack 频道无提及策略下的线程跟进、通过编辑器以子进程方式集成。
- **满意点**：v0.5.0 强调的"多会话互不干扰、随时接回话题"直接回应了实际工作流；WebUI 一批交互修复（tooltip、模糊、上下文环、Shutdown）体现出对桌面端细节的持续投入。
- **不满意点**：升级兼容性（旧数据/旧配置）仍是主要顾虑；部分已关闭 Issue（如 #7033）缺乏可见的修复关联，用户难以追踪。

## 8. 待处理积压

- **#6499**（创建于 2026-10-27，至今 OPEN）：google-browser-scraper 作为 web_search 提供方，跨月未合，涉及外部依赖与安全边界，建议维护者明确取舍。
- **#7052** 存储重构（OPEN）：作为 0.5.0 破坏性变更的一部分，应尽快合入或给出最终状态，避免发布后配置漂移。
- **#7053** 消息 ID 回归（OPEN，无 fix PR）：涉及历史数据兼容，建议列为下一次补丁的首要项。
- 说明：本次数据未提供评论数与 👍 的完整数值（PR 评论数均为 `undefined`，Issues 👍 均为 0），故无法据此精确排序"最热"讨论；以上热度判断基于优先级标签、更新频率与议题性质。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目日报（2026-12-07）

> 数据来源：Hermes Agent (github.com/nousresearch/hermes-agent) GitHub 数据快照。今日无新版本发布；Issues/PR 各更新 50 条，以下内容严格基于所提供条目。

---

## 1. 今日速览

今日项目维持高强度运转：过去 24 小时 Issues 更新 50 条（42 新开/活跃、8 关闭），PR 更新 50 条（42 待合并、8 已合并/关闭），但**无新版本发布**。安全类问题集中爆发，至少有 10 条 `type/security` 相关条目涉及文件写入越界、密钥泄露与依赖漏洞，构成本期最突出主题。性能侧出现两条已关闭的同类问题（change-watcher 持续占满 CPU），显示已有处置动作。整体看：**讨论与修复并行、合并吞吐偏低（8/50）、安全债集中暴露**，项目健康度呈现“活跃但需清理技术债”的态势。

---

## 2. 版本发布

无新版本发布。今日数据中未提供版本更新、破坏性变更或迁移信息。

---

## 3. 项目进展

今日合并/关闭 8 条 PR、8 条 Issues，主要集中在以下方向：

- **桌面端连接恢复**：[PR #165797](https://github.com/NousResearch/hermes-agent/pull/165797)（CLOSED）修复本地 canonical gateway 重启后的端口轮换与 1005 中途重连问题，对应 [Issue #162473](https://github.com/NousResearch/hermes-agent/issues/162473)。该 Issue 已关闭，说明桌面端“lost connection 直到重启应用”的问题已得到处理。
- **网关闲置 CPU 异常**：[Issue #163930](https://github.com/NousResearch/hermes-agent/issues/163930)、[Issue #165447](https://github.com/NousResearch/hermes-agent/issues/165447) 均标记 CLOSED，二者均指向 `hermes-change-watcher` 反复遍历约 1.1 万个技能文件、持续占用约 1.5 核 CPU 的问题，问题面已被确认并关闭。
- **Webapp 拒绝服务回归**：[Issue #158262](https://github.com/NousResearch/hermes-agent/issues/158262)（CLOSED）涉及 `HERMES_SERVE_HEADLESS=1` 被继承导致 Webapp 全部页面拒绝。
- **SimpleX 附件投递**：[Issue #55180](https://github.com/NousResearch/hermes-agent/issues/55180)（CLOSED）修复适配器仅投递音频附件、图片/PDF 被静默丢弃的问题。

**评估**：推进以上以稳定性修复为主，安全与多 profile 隔离方向仍待合并；当日 PR 合并率约 16%，积压显著。

---

## 4. 社区热点

评论最多、关注度最高的条目：

| 条目 | 评论 | 主题 |
|---|---|---|
| [Issue #55180](https://github.com/NousResearch/hermes-agent/issues/55180) | 7 | SimpleX 适配器丢弃图片/PDF 等附件（已关闭） |
| [Issue #148450](https://github.com/NousResearch/hermes-agent/issues/148450) | 4 | 会话租约未释放，Desktop 恢复/分支报错 |
| [Issue #161729](https://github.com/NousResearch/hermes-agent/issues/161729) | 4 | 递归删除可绕过写保护 |
| [Issue #161494](https://github.com/NousResearch/hermes-agent/issues/161494) | 4 | `av==18.1.0` 在 Python 3.14 上导致网关崩溃 |
| [Issue #141890](https://github.com/NousResearch/hermes-agent/issues/141890) | 3 | Cron 投递瞬态拒绝被当作终态 |
| [Issue #161565](https://github.com/NousResearch/hermes-agent/issues/161565) | 3 | 托管 Node 内置 npm 存 19 个 CVE |

**诉求分析**：
- **多设备/多 profile 场景的会话与隔离**反复出现（#148450、#161409、#162197），指向同一根因族：单网关承载多 profile 时状态未正确隔离。
- **投递可靠性**（#55180、#136221、#141890、PR #165845）显示用户对“静默丢消息”零容忍，尤其 SimpleX 与 cron 路径。
- **供应链安全**（#161565）与文件系统越界（#161729、#161145、#161149）反映用户对本地数据边界的强关注。

---

## 5. Bug 与稳定性

按严重程度排列：

**高危 / 安全类（建议优先）**
- [Issue #161729](https://github.com/NousResearch/hermes-agent/issues/161729) — 递归删除/移动受保护目录可绕过写守卫，带走凭据文件。**无 fix PR 列出**。
- [Issue #161145](https://github.com/NousResearch/hermes-agent/issues/161145) — Dashboard 递归删除可移除 `.env`/`config.yaml` 等敏感文件。**无 fix PR 列出**。
- [Issue #161149](https://github.com/NousResearch/hermes-agent/issues/161149) — 悬空符号链接写入越出锁定根目录；返回 403 但文件已创建。**无 fix PR 列出**。
- [Issue #161494](https://github.com/NousResearch/hermes-agent/issues/161494) — `av==18.1.0` 在 macOS + Python 3.14 上导致网关原生崩溃（wheel 已被 yank，double-free）。**无 fix PR 列出**。
- [Issue #161034](https://github.com/NousResearch/hermes-agent/issues/161034) — 插件密钥引导 token 未被剥离至子进程。
- [Issue #161565](https://github.com/NousResearch/hermes-agent/issues/161565) — npm 11.20.0 存 19 个已知 CVE（6 高危），另需升级 ffmpeg 9.0.1。
- [PR #165808](https://github.com/NousResearch/hermes-agent/pull/165808) — Slack 仅文件路由携带 bot token（**已有 fix PR**）。
- [PR #165757](https://github.com/NousResearch/hermes-agent/pull/165757) — 前台终端命令剥离插件声明凭据键（**已有 fix PR**）。

**中危 / 功能缺陷**
- [Issue #148450](https://github.com/NousResearch/hermes-agent/issues/148450) — 活跃会话租约不释放，Desktop 恢复/分支失败。
- [Issue #161409](https://github.com/NousResearch/hermes-agent/issues/161409) — 网关以错误的 `terminal.docker_volumes` 创建 profile 的 Docker 沙箱。
- [Issue #162235](https://github.com/NousResearch/hermes-agent/issues/162235) — 无人值守拒绝不记录 denial breaker，可无限重试。**已有 fix PR [#162236](https://github.com/NousResearch/hermes-agent/pull/162236)**。
- [Issue #141890](https://github.com/NousResearch/hermes-agent/issues/141890) — Cron 投递瞬态拒绝被标为终态，队列可能停放一天。**相关 fix PR [#165845](https://github.com/NousResearch/hermes-agent/pull/165845)**。
- [Issue #162096](https://github.com/NousResearch/hermes-agent/issues/162096) — 插件发现读错误导致 auth gate 以 exit 78 停放网关。
- [Issue #161043](https://github.com/NousResearch/hermes-agent/issues/161043) — 压缩将工具结果中引用的 steer marker 提升为最新用户请求（安全/语义风险）。

**低危 / 已处置**
- [Issue #165447](https://github.com/NousResearch/hermes-agent/issues/165447)、[Issue #163930](https://github.com/NousResearch/hermes-agent/issues/163930)、[Issue #158262](https://github.com/NousResearch/hermes-agent/issues/158262)、[Issue #162473](https://github.com/NousResearch/hermes-agent/issues/162473) 均为 CLOSED。

---

## 6. 功能请求与路线图信号

- **账户变化感知（Awareness）**：[PR #165747](https://github.com/NousResearch/hermes-agent/pull/165747) 提出“监视账户、批量分诊变化、在每日预算内唤醒 agent”，并解决 MCP Events “一个事件一次完整运行”的预算问题。属较大特性，值得关注。
- **消息渠道披露完整性**：[PR #161970](https://github.com/NousResearch/hermes-agent/pull/161970) 在消息设置中展示 Feishu 的完整披露（本地 webhook 监听与文件下载），反映“隐私披露透明度”诉求。
- **危险命令审批可读性**：[PR #162213](https://github.com/NousResearch/hermes-agent/pull/162213) 让“Show full command”真正展示完整命令与描述，回应安全审批体验。
- **会话标题生成健壮性**：[PR #165843](https://github.com/NousResearch/hermes-agent/pull/165843) 处理辅助模型返回结构化内容块导致标题生成失败。

**纳入下一版本的可能性判断**：多 profile 密钥/结果隔离（#162197、#162171、#162168）与审批/ breaker 相关修复（#162236、#162207）为高优先级 bug fix，落地概率高；Awareness（#165747）为特性型 PR，可能延后。

---

## 7. 用户反馈摘要

- **多 profile 单网关是高频真实场景**：[Issue #161409](https://github.com/NousResearch/hermes-agent/issues/161409) 用户明确描述“一个网关承载 7 个 profile”，围绕“升级到 v0.23.5 后出现”的回归；[PR #162197](https://github.com/NousResearch/hermes-agent/pull/162197) 指出搜索结果被跨 profile 串用——“没 key 的 profile 拿到了别人的结果”。
- **静默失败最伤信任**：SimpleX 附件被静默丢弃（#55180 / #136221 提及“可永久不投递”）、cron 投递被静默丢弃（#141890）、Desktop 一直“lost connection”（#162473），用户反复强调“以为成功其实没到”。
- **安全边界敏感**：多条 `type/security` 问题由用户主动上报，且用户能给出复现（`get_write_denied_error`、`Path.exists()` 对悬空链接为 False 等），显示用户群体技术能力强、对本地数据保护期望高。
- **环境兼容痛点**：macOS + Python 3.14（#161494）、Windows + `hermes serve`（#158262）、PM 安装下 `hermes doctor` 永久报错（#124050）。
- **满意/正面**：未见明确正面评价条目；#55180、#163930、#165447、#162473 等关闭可视为问题闭环的积极信号。

---

## 8. 待处理积压

- [Issue #124050](https://github.com/NousResearch/hermes-agent/issues/124050) — 创建于 2026-09-26，`hermes doctor` 在 PM 安装下永久报“entry point not found”，用户侧无法修复；标记 `sweeper:risk-compatibility`，已积压约 2.5 个月。
- [Issue #136221](https://github.com/NousResearch/hermes-agent/issues/136221) — 创建于 2026-10-10，SimpleX 缺文件完成看门狗，文件可永久不投递；与今日关闭的 #55180 同属 SimpleX 投递族，建议合并审视。
- [Issue #141890](https://github.com/NousResearch/hermes-agent/issues/141890) — 创建于 2026-10-20，cron 投递瞬态拒绝终态化，虽已有 PR #165845，但 Issue 仍未关闭。
- [Issue #148450](https://github.com/NousResearch/hermes-agent/issues/148450) — 创建于 2026-11-03，会话租约不释放影响 Desktop 核心流程，4 条评论但无对应 fix PR 列出。
- **PR 侧积压**：`ci-reviewed` 类多为 `salvage` 系列（[#162197](https://github.com/NousResearch/hermes-agent/pull/162197)、[#162173](https://github.com/NousResearch/hermes-agent/pull/162173)、[#162171](https://github.com/NousResearch/hermes-agent/pull/162171)、[#162168](https://github.com/NousResearch/hermes-agent/pull/162168)、[#165759](https://github.com/NousResearch/hermes-agent/pull/165759)、[#165757](https://github.com/NousResearch/hermes-agent/pull/165757)），由 teknium1、c2h5oh 承接他人提交，**待合并 42 条**，建议维护者优先推进安全类与隔离类合并，避免修复长期滞留。

---

*说明：本报告仅基于所提供的数据快照生成，未包含未在数据中出现的版本号、日期、指标或链接；部分 Issue/PR 是否已有 fix PR 以数据中显式出现者为准。*

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目日报（2026-12-07）

## 1. 今日速览

今日 PicoClaw 无新版本发布，项目处于**中低活跃度、以积压清理为主**的状态。过去 24 小时共 8 条 Issues/PRs 发生更新：1 条 Issue 关闭、7 条 PR 变动（2 条待合并、5 条已合并/关闭）。关闭的 PR 中有 3 条是 2026 年 3 月创建的批量合并型 PR（#1546、#1559、#1543），属于长期挂起的清账动作，而非新功能推进。2 条仍开放的 PR（#3482、#3478）均带 `stale` 标记，反映维护者响应节奏偏慢。整体看，今日以存量收敛为主，无突破性进展，项目健康度平稳但社区互动信号偏弱（所有条目 👍 均为 0，多数字段评论数缺失）。

## 2. 版本发布

无（过去 24 小时无新 Release）。

## 3. 项目进展

今日合并/关闭的 PR 共 5 条，主要分两类：

- **批量修复合并（2026-03 遗留）**
  - [#1546](https://github.com/sipeed/picoclaw/pull/1546) — 合并 #1480 #1479 #1478 #1473 #1467 的修复
  - [#1559](https://github.com/sipeed/picoclaw/pull/1559) — 合并 #1327 #1319 #1318 #1313 的修复
  - [#1543](https://github.com/sipeed/picoclaw/pull/1543) — 合并 #1520（Launcher Dockerfile）、#1519（配置文档）、#1518（Cron 服务）、#1515（Cron 命令）、#1517（Steering 规范）
  这三条由同一作者（xuwei-xy）于 2026-03-14 创建、今日关闭，属于对早期积压修复的收口，具体是否全部落地需以合并状态为准（数据未区分 merged 与 closed）。

- **上游同步 + 下游定制迁移**
  - [#2810](https://github.com/sipeed/picoclaw/pull/2810)（nuestraai）— 从 `upstream/main` 同步约 1095 个提交（自 `7ea7bb0` 起），并将 6 个 magicform 定制提交前移到上游重构后的目录结构（agent loop 拆分为 `agent_*.go`、工具重组）。这反映下游 fork 正面临上游快速重构带来的适配成本。

- **其他**
  - [#2379](https://github.com/sipeed/picoclaw/pull/2379)（Skezza）— Telegram codex orchestrator 功能 PR 关闭，描述字段基本为空，无法判断完成度。

**评估**：今日进展以"清欠账"为主，未见明确的新功能合入主线；#2810 的关闭提示上游重构（agent loop 拆分）对下游生态有实际影响。

## 4. 社区热点

今日整体讨论热度极低，唯一定量可参考的是：

- [#3470](https://github.com/sipeed/picoclaw/issues/3470)（`CLOSED`，`stale`）— **唯一有评论互动（3 条）** 的条目。诉求为在模型目录中内置名为 `llmtr` 的 provider，LLMTR（llmtr.com）是 OpenAI 兼容网关（`/v1`），一把 key 即可访问其目录模型。用户表示"目前已能……"（原文截断），暗示存在可行的手动配置路径，但期望官方原生集成。
  - 背后诉求：**模型 provider 的可扩展性与目录化治理**——用户希望减少手动配置、通过官方目录发现第三方兼容网关。

其余 PR 评论数缺失、👍 全为 0，无反应热点可言。社区互动信号整体偏弱，值得维护者关注。

## 5. Bug 与稳定性

今日开放的 Bug 修复类 PR 2 条，均标记 `stale`，且均未合并，属**中等严重度**：

- **Telegram 消息与限流稳定性** — [#3482](https://github.com/sipeed/picoclaw/pull/3482)（alanbulan，创建 2026-11-30）
  - 问题：已完成的轮次的工具反馈动画继续编辑 Telegram 消息；独立发送方忽略 Telegram 的 flood-control 期限。摘要提到"已完成的定时轮次……"（原文截断），指向定时任务场景下的残余消息编辑。
  - 影响：消息侧副作用与限流违规，可能触发 Telegram 封控。
  - Fix 状态：**已提供 fix PR，待合并**。

- **i18n 巴西葡萄牙语缺失** — [#3478](https://github.com/sipeed/picoclaw/pull/3478)（jepharaujo，创建 2026-11-29）
  - 问题：OpenAI 登录相关 Web UI 有 4 处值（含操作与对话框标签）部分或全部为英文，未使用"código do dispositivo"。
  - 严重度：**低**（文案一致性，非功能缺陷）。
  - Fix 状态：**已提供 fix PR，待合并**。

今日无崩溃、回归类新报告。

## 6. 功能请求与路线图信号

- **LLMTR 作为 OpenAI 兼容 provider** — [#3470](https://github.com/sipeed/picoclaw/issues/3470)
  - 状态：已作为 `stale` 关闭，未见对应实现 PR。
  - 判断：**短期内纳入下一版本的可能性较低**。该类请求本质是扩展模型目录，若项目已有通用 OpenAI 兼容 provider 配置能力，官方可能倾向不逐一内置。若要推进，需要维护者明确 provider 目录的准入标准。

- **下游定制与上游同步的可持续性** — [#2810](https://github.com/sipeed/picoclaw/pull/2810)
  - 虽然已关闭，但暴露出上游 `agent_*.go` 拆分、工具重组带来的**下游适配负担**。这是路线图层面的结构性信号：上游重构越激进，fork 生态维护成本越高。

除上述外，今日数据中无其他功能性需求提出。

## 7. 用户反馈摘要

受限于数据（多数字段评论数缺失、仅 1 条 Issue 有 3 条评论且内容截断），可提炼的真实反馈有限：

- **使用场景**：#3470 用户希望以单一 key 接入聚合网关，覆盖其目录内多家模型——典型的多 provider 统一入口需求。
- **不满意点**：需要手动配置而非官方目录内置，体验不够开箱即用。
- **满意/可行点**：用户自述"已能……"在现有机制下可用，说明当前配置路径本身是通的，诉求偏向便利性而非阻断性缺陷。
- **其他**：#3478 反映非英语用户在登录流程中遇到英文残留，属本地化体验细节；#3482 反映定时任务场景下的消息残留与限流问题，偏向实际运行中的边缘故障。

> 说明：受数据所限，无法归纳更广的用户满意度趋势。

## 8. 待处理积压

需维护者优先关注的长期/停滞条目：

| 条目 | 类型 | 创建时间 | 停滞时长（截至 2026-12-07） | 备注 |
|---|---|---|---|---|
| [#3482](https://github.com/sipeed/picoclaw/pull/3482) | PR（fix） | 2026-11-30 | 约 7 天，`stale` | Telegram 稳定性修复，影响实际运行，建议优先 review |
| [#3478](https://github.com/sipeed/picoclaw/pull/3478) | PR（i18n） | 2026-11-29 | 约 8 天，`stale` | 低风险文案修复，可快速合入 |
| [#3470](https://github.com/sipeed/picoclaw/issues/3470) | Issue（Feature） | 2026-11-14 | 已因 `stale` 关闭 | 建议给出 provider 目录准入的明确答复，避免同类请求反复提交 |

**结构性提醒**：今日 5 条关闭 PR 中有 3 条来自 2026-03 的批量合并请求（#1543、#1546、#1559），单条承载 4–5 个子 PR，说明历史上存在**修复滞留、靠批量 PR 集中收割**的模式；叠加当前两条新 PR 快速进入 `stale`，建议维护者评估 review 吞吐能力，避免积压循环重现。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目日报 · 2026-12-07

## 1. 今日速览

今日项目活跃度**偏高**，但重心集中在 iMessage 本地后端的问题修复上。过去 24 小时共 2 条 Issue 更新（均新开/活跃）、11 条 PR 更新（8 条待合并、3 条已合并/关闭），无新版本发布。当日新增 PR 中，围绕 iMessage 本地后端的“迁移到原生后端 + 安装脚本适配”两项修复（#4648、#4649）是唯一成体系的功能性推进；其余多为依赖升级和自动化镜像刷新。值得注意的是，两条活跃 Issue（#2088、#4647）与相关修复 PR 共同指向同一主题：iMessage 本地模式的出站发送可靠性问题，说明该渠道当前是本项目的主要稳定性痛点。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日合并/关闭 3 条 PR，均为维护性质，未见功能性推进：

- **#4606 [CLOSED]** — 依赖维护：在 `/container/agent-runner` 中把 `@types/bun` 从 1.4.4 升至 1.4.5。https://github.com/nanocoai/nanoclaw/pull/4606
- **#4609 [CLOSED]** — 依赖维护：开发依赖组小幅更新（`typescript-eslint`、`vitest`）。https://github.com/nanocoai/nanoclaw/pull/4609
- **#24 [CLOSED]** — 较早提出的“在 Apple Container 之外支持 Linux + Docker 运行时”。作者提到后续将用 docker-compose 替代 systemd，并强调 Linux 不应被当作“三等公民”。该 PR 关闭不代表需求消失。https://github.com/nanocoai/nanoclaw/pull/24

**整体判断**：今日合并项全部为依赖与基础设施清理，项目向前推进幅度有限。真正的进展尚在待合并队列中（iMessage 原生本地后端三件套 #4648 → #4649，以及附件处理 #3109），一旦合入将是 iMessage 渠道的一次实质性修复。

## 4. 社区热点

今日讨论热度整体偏低，评论数与点赞数均很少，未见高互动帖子：

- **Issue #2088**（1 条评论，👍0）— iMessage 本地模式下出站静默失败。https://github.com/nanocoai/nanoclaw/issues/2088
- **Issue #4647**（0 条评论，👍0）— 今日新开，指出 `chat-adapter-imessage@0.1.1` 通过裸 buddy 发送导致服务类型错误、且缺少升级路径。https://github.com/nanocoai/nanoclaw/issues/4647

**诉求分析**：尽管单帖互动低，两条 Issue 与 PR #4648、#4649、#3109 形成了一条清晰的“问题—修复”链，反映出社区正在自下而上推动 iMessage 本地后端从旧的 `chat-adapter-imessage` 适配器迁移到原生 `@spectrum-ts/imessage-local` 后端。核心诉求是：**出站消息必须可靠送达正确的人、走正确的 iMessage 服务（而非退化为 SMS），并且已有安装需要平滑升级。**

## 5. Bug 与稳定性

按严重程度排列：

1. **【高】出站消息静默失败** — Issue #2088：v2 本地模式下，iMessage 入站正常并路由到助手容器，但回复始终无法到达 iPhone，且无报错。环境为 Mac mini（macOS Tahoe 26.3，Apple Silicon M4）。作者判断与 launchd 托管的 node 进程无法获得 Automation 权限有关。
   - 是否有 fix PR：**未见针对权限问题的直接修复 PR**；相关的原生后端替换（#4648）可能从架构上规避该适配器层问题。
   - https://github.com/nanocoai/nanoclaw/issues/2088

2. **【高】发错服务 / 消息不达** — Issue #4647（今日新开）：v2026.11.0 上，`chat-adapter-imessage@0.1.1` 通过裸 buddy 发送，导致指向错误服务；部分联系人消息永远收不到，或退化为 SMS 而非 iMessage；同时缺少升级路径。
   - 是否有 fix PR：**有**。#4648（迁移到原生后端）、#4649（安装脚本 + 旧安装迁移）均为 OPEN，尚未合并。
   - https://github.com/nanocoai/nanoclaw/issues/4647

3. **【中】入站附件无法读取** — PR #3109：本地模式下入站 iMessage 附件以“裸文件名”形式到达，背后没有 `fetchData`/URL，字节实际存放在宿主机的 Messages 附件库中，导致桥接层无法正确暂存附件。该 PR 旨在读取本地附件字节并完成 HEIC→JPEG 转换。
   - 是否有 fix PR：**有**（#3109 本身为 OPEN 修复 PR）。
   - https://github.com/nanocoai/nanoclaw/pull/3109

## 6. 功能请求与路线图信号

- **iMessage 原生本地后端迁移（强信号）**：#4648 将本地后端运行在 `@spectrum-ts/imessage-local` 上；#4649 更新 `/add-imessage` 并迁移已有本地安装，且明确依赖 #4648。二者同日由同一作者提交，构成一条完整迁移路径，**很可能被优先纳入下一版本**。https://github.com/nanocoai/nanoclaw/pull/4648 https://github.com/nanocoai/nanoclaw/pull/4649
- **本地附件处理（中信号）**：#3109 补全本地模式下入站附件的字节读取与格式转换。https://github.com/nanocoai/nanoclaw/pull/3109
- **Linux + Docker 运行时（弱信号/观望）**：#24 已关闭，但作者表述暗示会以 docker-compose 方案继续推进。建议维护者明确该方向是否在路线图内。https://github.com/nanocoai/nanoclaw/pull/24

## 7. 用户反馈摘要

- **使用场景**：用户在 Mac mini（Apple Silicon、macOS Tahoe）上以本地模式运行 NanoClaw v2，接入 iMessage 渠道。
- **满意点**：入站链路工作正常——iMessage 消息能被正确接收并路由到助手容器，说明接收方向与容器编排基本可用。
- **痛点**：
  - 出站链路不可靠是最集中的抱怨：回复“静默失败”，无错误提示，用户难以自行诊断（#2088）。
  - 发送走错服务，导致消息不达或降级为 SMS（#4647）。
  - 升级路径缺失：旧安装在新适配器变更后可能直接不可用，且没有迁移指引（#4647、#4649 的动机）。
  - 权限模型问题：launchd 托管的进程无法获得 macOS Automation 权限，属于 macOS 平台约束下的部署难题（#2088）。
- **可信度说明**：今日 Issue 的评论数与点赞数均极低（0–1），以上反馈来自帖子正文而非社区共识，样本有限。

## 8. 待处理积压

- **PR #3109**（创建于 2026-07-20，至今仍 OPEN）— iMessage 本地模式入站附件 HEIC→JPEG 修复，已积压约 4.5 个月，建议优先 review。https://github.com/nanocoai/nanoclaw/pull/3109
- **Issue #2088**（创建于 2026-04-29，最后更新 2026-12-07）— 权限导致的出站静默失败，长期未闭环；建议至少给出临时规避方案或明确其是否被 #4648 覆盖。https://github.com/nanocoai/nanoclaw/issues/2088
- **PR #4595**（创建于 2026-11-30，仍 OPEN）— GitHub Actions 依赖升组（`actions/setup-go`、`actions/create-github-app-token`），属常规维护，可尽快合入。https://github.com/nanocoai/nanoclaw/pull/4595
- **PR #4645 / #4644 / #4643 / #4646** — 今日新增的依赖升级与镜像刷新，均在等待处理。https://github.com/nanocoai/nanoclaw/pull/4645 https://github.com/nanocoai/nanoclaw/pull/4644 https://github.com/nanocoai/nanoclaw/pull/4643 https://github.com/nanocoai/nanoclaw/pull/4646

**健康度小结**：依赖与自动化流水线运转正常，但 iMessage 本地渠道的出站可靠性问题自 4 月起长期未闭环，且今日仍在新开同主题 Issue，说明该渠道的修复节奏落后于用户暴露问题的速度。建议将 #4648/#4649 作为下一版本的核心事项加速合入。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# NullClaw 项目日报 · 2026-12-07

## 1. 今日速览
过去24小时项目活跃度处于低位：无新版本发布，Issues 更新 0 条，仅 1 条待合并 PR（#1091）有更新。该 PR 提出为 `web_search` 增加免 API key 的 Keenable 提供方。今日没有合并/关闭记录，代码主线未推进。整体判断：**低活跃、稳态积压**，项目健康度无异常信号，但缺乏推进动作。

## 2. 版本发布
无。

## 3. 项目进展
今日无合并或关闭的 PR，项目功能与修复均无实质性向前推进。

- 待合并：#1091 [OPEN] feat(web_search): add Keenable provider (no API key required)，作者 KGKallasmaa，创建于 2026-11-03，最后更新 2026-12-07。链接：nullclaw/nullclaw PR #1091

## 4. 社区热点
今日唯一有更新的条目为 PR #1091，也是今日社区唯一可见动态（评论数据未提供，无法量化讨论热度）。链接：nullclaw/nullclaw PR #1091

诉求分析：该 PR 主打“免 API key”，反映了降低 `web_search` 使用门槛、减少用户配置成本与密钥管理负担的需求。

## 5. Bug 与稳定性
今日无 Bug、崩溃或回归问题报告。

## 6. 功能请求与路线图信号
- 可能纳入后续版本：PR #1091 新增 Keenable `web_search` 提供方，实现文件 `src/tools/web_search_providers/keenable.zig`，无 API key 时调用免费公共端点 `POST https://api.keenable.ai/v1/search/public`。该 PR 已开放超一个月且今日仍有更新，具备进入下一版本候选的迹象，但是否纳入尚无官方结论。链接：nullclaw/nullclaw PR #1091

## 7. 用户反馈摘要
今日无 Issues 评论可供提炼，无用户痛点、使用场景或满意度数据。（PR #1091 评论数数据缺失，不可引用。）

## 8. 待处理积压
- PR #1091 [OPEN]：自 2026-11-03 创建至 2026-12-07 仍未合并，已积压约一个月，建议维护者给出评审结论或明确阻塞原因。链接：nullclaw/nullclaw PR #1091

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw 项目日报 · 2026-12-07

## 1. 今日速览

今日 IronClaw 呈现"高合并、低新增"的典型清理节奏：12 条 PR 全部关闭/合并，仅 1 条 Issue 处于活跃状态，无新版本发布。值得关注的是，这批关闭的 PR 多为 8 月至 9 月创建、长期挂起的 XL 级改动，今日集中落地或关闭，说明维护者正在系统性清理积压分支。新增 Bug（#8175）直指核心工具安全边界不一致——`shell` 可越出工作区写入而 `write_file` 拒绝，且文档未声明该限制仅适用于文件工具，属于需优先处理的信任与文档问题。整体活跃度中等偏高，但增量输入极低，项目当日以"消化存量"为主。

## 2. 版本发布

无新版本发布。相关背景：PR #8110（`chore(release): cut 1.4.1-rc.2`）今日关闭，其内容为将发布分支从 `1.4.1-rc.1` 推进至 `1.4.1-rc.2`，RC2 范围与 RC1 一致（Google 扩展 OAuth 就绪性修复），并刷新锁文件至修补版 `wasmtime 47.0.4` 与 `rustls`。该 PR 已关闭但无对应 Release 产出，建议维护者确认是否已另行打标。

## 3. 项目进展

今日关闭的 12 条 PR 覆盖渠道、CLI、运行时、内存、学习与压缩六大方向，整体向前推进明显，集中体现"可插拔化 + 沙箱默认化"两条主线：

- **渠道层**：#7396 `feat(channels)` 新增 Slack 与 Telegram 的通用渐进式预览契约，采用可编辑的 `chat.postMessage`/`chat.update` 预览，最终消息投递仍为唯一权威路径。链接：nearai/ironclaw PR #7396
- **CLI 修复**：#7455 修复 `repl`/`run`/`serve` 在 cwd 与 skill 根目录重叠时的工作区挂载问题，回退至默认工作区（closes #7431）。链接：nearai/ironclaw PR #7455
- **运行时归档**：#7648 `[experimental] feat(runtime)` 新增 ACP harness executor，以 per-run-profile 路由器包裹 `Arc<dyn TurnRunExecutor>`；#7908 将 canonical executor 试点运行于持久化用户沙箱；#8075 把嵌入式 Pi 沙箱循环设为新启动默认（基于 #7908 堆叠）。链接：PR #7648、PR #7908、PR #8075
- **内存可插拔**：#7661 `feat(memory)` 引入 MCP 支撑的内存提供者，以配置绑定后端取代编译期工厂分支。链接：nearai/ironclaw PR #7661
- **学习机制**：#7958 新增共享 review 路由，替换隐藏的 `IRONCLAW_SKILL_LEARNING_MODEL` 安装器，默认关闭、provider 中立，支持有界内存提案与 `skip`/`distill` 技能决策。链接：nearai/ironclaw PR #7958
- **上下文与压缩硬化**：#7975 加固超大轮次裁剪边界；#7976 由所选模型上下文窗口推导主动压缩阈值（16k 预留，保留约 20k 近期 token）；#7978 为累积摘要器输入增加上界；#7974 安全投影无标签 legacy observation。链接：PR #7975、PR #7976、PR #7978、PR #7974

**健康度提示**：多数改动标记 `risk: low`，但 #7648 为 `risk: medium`，且该批 PR 均为长期挂起后集中关闭，建议在下一版本前补充回归验证说明。

## 4. 社区热点

今日讨论热度整体偏低：唯一 Issue 仅 1 条评论，PR 评论数多为 undefined，点赞均为 0。

- **Issue #8175（1 条评论）**：`[qa-bug]` 指 `shell` 工具可越出工作区写文件，而 `write_file` 拒绝，文档未说明限制仅适用于文件工具。链接：nearai/ironclaw Issue #8175
- **PR 层面的"隐性热点"**：serrrfirat 一人贡献全部 12 条关闭 PR，且多为 XL 级、跨 sandbox/docs/dependencies 多 scope，反映维护力量高度集中，评审带宽可能是瓶颈。

**诉求分析**：真实需求集中在"安全边界行为一致且可预期"与"文档须准确描述限制范围"，而非新功能。

## 5. Bug 与稳定性

| 严重度 | 问题 | 状态 | Fix PR |
|---|---|---|---|
| 中高 | #8175 `shell` 可越出工作区写入，与 `write_file` 策略不一致，且文档未标注限制仅限文件工具；影响版本 b011eb3（ironclaw-v1.4.1 发布二进制），QA 测试日 2026-11-26 | OPEN | 未见对应 fix PR |
| 低 | #7455 所述 cwd 与 skill 根重叠导致工作区挂载异常（#7431） | 已通过 PR 关闭 | PR #7455 |
| 低 | #7974 legacy observation 缺少 `kind` 标签导致投影风险 | 已通过 PR 关闭 | PR #7974 |

未见崩溃或回归类报告。**建议**：#8175 涉及工具信任边界，应优先确认是策略缺陷还是文档缺陷，并在 Issue 中明确修复路径。

## 6. 功能请求与路线图信号

今日无新功能请求 Issue。结合已关闭 PR 可判断下一版本的潜在方向：

- **沙箱默认化**：#8075 已将 Pi 沙箱循环设为新启动默认，#7908 的 canonical executor 沙箱试点为其基础，沙箱路线大概率进入主线。
- **可插拔内存**：#7661 为"MCP 绑定内存后端"的第一半，暗示后续将有 MCP 内存生态支持。
- **渠道预览**：#7396 的渐进式预览契约可能扩展至更多渠道。
- **上下文管理**：#7975/#7976/#7978 三连压缩硬化，表明长会话稳定性是近期重点。

以上均为已合并 PR 的延续信号，非用户明示需求，纳入版本与否需维护者确认。

## 7. 用户反馈摘要

基于 #8175 的 Issue 文本（评论内容未提供，无法提炼评论观点）：

- **使用场景**：本地克隆 ironclaw，使用 1.4.1 发布二进制进行 QA 测试，涉及内置工具 `builtin__write_file` 与 `builtin__shell`。
- **不满意点**：两个工具对工作区写入的约束不一致，且文档未说明"限制仅适用于文件工具"，用户无法从文档预期 `shell` 的行为。
- **满意度**：无正面反馈数据。

其余 Issues 无评论内容可供提炼。

## 8. 待处理积压

- **Issue #8175**：创建于 2026-11-29，更新于 2026-12-07，至今 8 天仍 OPEN 且无 fix PR，属安全边界类问题，建议优先排期。链接：nearai/ironclaw Issue #8175
- **#8110 与 Release 对齐**：1.4.1-rc.2 的发布 PR 已关闭但无对应 Release，需确认发布流程是否断链。链接：nearai/ironclaw PR #8110
- **评审集中度**：12 条关闭 PR 全部出自同一贡献者，长期积压后集中关闭，建议关注是否有未覆盖的回归验证。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目日报 · 2026-12-07

## 1. 今日速览

今日项目活跃度较高，以 PR 流转为主：24 小时内 12 条 PR 更新，其中 10 条已合并/关闭、2 条仍待合并；Issues 仅 1 条更新。合并重点集中在 DSH 会话生命周期治理、长会话内存回收、压缩中断恢复和跨平台 IM 斜杠命令统一化，属于稳定性与体验打磨型迭代。无新版本发布。唯一的新 Issue 为账号禁用申诉，反映风控与内置模型接口滥用之间的边界问题。

## 2. 版本发布

今日无新版本发布，故略。

## 3. 项目进展

今日共 10 条 PR 合并/关闭（部分标题为空，内容无法确认），可识别的推进方向如下：

- **跨平台 IM 斜杠命令**：[#3313](https://github.com/netease-youdao/LobsterAI/pull/3313)（已关闭）将仅限微信的硬编码斜杠命令替换为统一子系统，覆盖飞书、微信、钉钉、企业微信、QQ、Telegram、Discord、POPO 共 8 个平台，新增 `ImCommandParser` 解析与路由。这是今日覆盖面最大的能力扩展。
- **协作会话内联审批**：[#3316](https://github.com/netease-youdao/LobsterAI/pull/3316)（已关闭）新增可折叠的内联审批 Dock（`ApprovalDock`/`ApprovalCard`/`approvalDockModel`），仅将 Dock 无法承载的请求保留在模态框中，并同步恢复 UI 与 DSH 清理。
- **DSH 删除链路收敛**：[#3317](https://github.com/netease-youdao/LobsterAI/pull/3317)（已关闭）作为 #3316 的后续，消除 rebase 后产生的重复删除/排除清理路径，统一为单一 Cowork 删除回执账本。
- **专家资源贡献**：[#2938](https://github.com/netease-youdao/LobsterAI/pull/2938)（已关闭，创建于 2026-10-24，标记 docs/stale）提交 Lynxce（灵策智算）专家资源：43 个桌面预设、53 个专家团队（328 个成员/负责人角色）、783 个 WorkBuddy 专家。
- **其他修复**：#3311（分离日志不再重现为空会话）、#3310（从已保存分块恢复被中断的摘要压缩）、#3308（暂停无进展的重复编辑），详见第 5 节。

整体看，项目向前迈进的幅度中等偏上，主要价值在"多平台一致性"与"长会话资源治理"两条主线，而非新用户可见的大功能。

## 4. 社区热点

- **Issue [#3314](https://github.com/netease-youdao/LobsterAI/issues/3314)**：账号禁用申诉，1 条评论，是今日唯一 Issue，也是唯一有讨论的条目。诉求并非功能，而是风控误伤/处罚边界的沟通渠道缺失——用户希望有明确申诉与解封路径。
- **PR [#2938](https://github.com/netease-youdao/LobsterAI/pull/2938)**：虽无评论数据，但作为积压近一个半月的规模化资源贡献（数百个专家预设），今日被关闭，值得维护者在合并说明中给出明确结论，避免贡献者体验受损。

## 5. Bug 与稳定性

按影响面排序（均为今日关闭的修复 PR，无新增崩溃报告）：

1. **中高 — 长会话内存膨胀**：[#3319](https://github.com/netease-youdao/LobsterAI/pull/3319)（仍 OPEN，待合并）桌面客户端长时间使用后，切换历史会话反复预读文件，已离开的浏览器页面与 DSH 会话持续占用内存。修复方案：历史文件按需读取、产物缓存最多保留 4 个会话、非当前会话内容上限 16 MiB、空闲 DSH 会话按活跃顺序回收、Electron 释放后台页面 WebContents。**尚未合并，是本日最值得关注的待落地修复。**
2. **中 — 会话记录污染**：[#3311](https://github.com/netease-youdao/LobsterAI/pull/3311)（已关闭）分离的旧日志被重新发现为空 Cowork 会话，产生重复聊天；已通过镜像 DSH 消息 ID 识别并清除空外部投影。
3. **中 — 压缩中断导致摘要丢失**：[#3310](https://github.com/netease-youdao/LobsterAI/pull/3310)（已关闭）从已保存分块恢复被中断的摘要压缩。
4. **低中 — 无效编辑循环消耗模型调用**：[#3308](https://github.com/netease-youdao/LobsterAI/pull/3308)（已关闭）目标文本变化后字面编辑持续重试，或每次成功却反复撤销前次修改，两种情况都会空耗模型调用；已加入无进展暂停。

## 6. 功能请求与路线图信号

- **自定义动画桌面伴侣**：[#3312](https://github.com/netease-youdao/LobsterAI/pull/3312)（OPEN）支持从悬浮球设置或套件市场进入形象设计，生成待机、挥手、奔跑、任务反馈等九组动画，本地保存角色与动画图集并校验帧；悬浮球右键菜单区分官方与自建形象。这是今日最具产品差异化信号的功能，若合入将显著强化"个人 AI 助手"的拟人化定位。
- **内联审批 Dock**（#3316，已关闭）：反映社区对"减少模态打断、审批就地完成"的交互诉求，可能成为后续协作会话的标准交互模式。
- **跨平台 IM 命令统一**（#3313，已关闭）：为 8 平台一致体验打底，后续可承载更多命令扩展。

## 7. 用户反馈摘要

来自 Issue #3314 的真实痛点：

- **场景**：用户使用手机号登录桌面客户端，为免切换账号签到，将 LobsterAI 内置模型接口通过 DSH 签到插件做一键签到。
- **结果**：触发风控，账号被禁用，欢迎页登录跳转后直接报错，无法进入应用。
- **态度**：用户自述为"偷懒"行为，无恶意、未商业化、未对外提供服务，并称已完成整改，请求解封。
- **启示**：内置模型接口与第三方插件的组合存在滥用面，但当前缺少清晰的规则说明与自助申诉入口，导致误伤成本直接落在终端用户身上。

## 8. 待处理积压

- **[#3319](https://github.com/netease-youdao/LobsterAI/pull/3319)**（OPEN，2026-12-07）：长会话内存与资源回收修复，涉及 Electron 与 DSH 多处改动，建议优先评审合入。
- **[#3312](https://github.com/netease-youdao/LobsterAI/pull/3312)**（OPEN，2026-12-07）：桌面伴侣功能，体量较大，需评估生图工具复用与素材登记的影响面。
- **[#3314](https://github.com/netease-youdao/LobsterAI/issues/3314)**（OPEN，2026-12-07）：账号申诉，建议尽快给出处理结论或补充申诉流程说明。
- **[#2938](https://github.com/netease-youdao/LobsterAI/pull/2938)**：创建于 2026-10-24，经历约 6 周积压后今日关闭，建议在贡献指南中明确大体量资源提交的评审时限，避免同类贡献再次长期挂起。

---

**健康度小结**：PR 吞吐量健康（10 条关闭/日），修复集中在会话生命周期与资源管理这类"隐性质量"问题上，说明维护重心正从功能铺开转向稳定性收敛；风险点在于唯一 Issue 暴露的风控沟通缺口，以及两项 OPEN PR 均出自同一贡献者，评审负载集中。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目日报 — 2026-12-07

## 1. 今日速览

项目今日处于高强度维护节奏：24 小时内 Issues 更新 25 条（17 新开/活跃、8 关闭），PR 更新 24 条（12 待合并、12 已合并/关闭），无新版本发布。维护者 penso 单人提交了 12+ 个 PR，集中处理安全加固（SSRF、webhook 鉴权、API-key scope、exec 沙箱）、打包部署缺陷和多项运行时 Bug，呈现明显的"集中清扫积压"特征。已关闭的 8 个 Issue 均有对应 fix PR 落地或并入合并分支，Issue→PR 闭环率高，项目健康度良好。但待合并 PR 数量（12）与长期开放 Issue 积累（部分可追溯至 2026 年 3–4 月）同时偏高，说明维护带宽仍是主要瓶颈。

## 2. 版本发布

无新版本发布。

## 3. 项目进展

今日合并/关闭 12 个 PR，修复覆盖面较广：

- **#1351 [CLOSED]** 修复 paired-node exec 语义、DeepSeek-V4.1-Flash 推理能力识别、桌面端模型选择器重复列出 reasoning effort 三项问题（Fixes #1324 / #1286 / #1322）。[链接](https://github.com/moltis-org/moltis/pull/1351)
- **#1348 [CLOSED]** 替换 19 个将于 2026-12-31 过期的 ElevenLabs Default 语音 ID，改为官方非过期 Infinity voice。属时效性修复，避免了到期后的功能失效。[链接](https://github.com/moltis-org/moltis/pull/1348)
- **#1340 [CLOSED]** 在非 gateway 的渠道绑定轮次上强制聊天访问策略，并保留 Matrix 1:1 DM 分类（Fixes #1303 / #1333）。[链接](https://github.com/moltis-org/moltis/pull/1340)
- **#1337 [CLOSED]** MCP 协议版本协商改为支持 `2025-11-25` 及有序回退（Fixes #1326 / #1271），改善远程 MCP 启动与会话恢复。[链接](https://github.com/moltis-org/moltis/pull/1337)
- **#1343 [CLOSED]** 在 auth、REST、GraphQL、终端路由间统一执行 API-key scope 授权。[链接](https://github.com/moltis-org/moltis/pull/1343)
- **#1339 [CLOSED]** 加固远程 setup code 生命周期：认证重置与重启后必须重新出示有效 setup code。[链接](https://github.com/moltis-org/moltis/pull/1339)

整体评价：今日进展以"安全边界收紧 + 部署/兼容性修复"为主，未见新功能模块；项目在稳定性与安全性维度明显前进，功能演进维度持平。

## 4. 社区热点

今日评论数普遍偏低（最高 2 条），无强讨论热点，以下为相对受关注项：

- **#245 [CLOSED]** TLS 下 ALPN 优先声明 `h2` 导致新浏览器连接 WebSocket 升级返回 405（评论 2）。[链接](https://github.com/moltis-org/moltis/issues/245) — 典型"已有连接正常、新连接失败"的隐蔽故障，影响面大但复现门槛高。
- **#1205 [OPEN]** Heartbeat 忽略配置的 active_hours 并持续运行（评论 1）。[链接](https://github.com/moltis-org/moltis/issues/1205)
- **#1332 [CLOSED]** openai-codex provider 未发送 `prompt_cache_key`，gpt-6.2 上 prompt 缓存几乎不命中（评论 1）。[链接](https://github.com/moltis-org/moltis/issues/1332) — 直接关系到 API 成本，属于用户可感知的经济性痛点。
- **#818 [OPEN]** 为 restricted-host 沙箱后端增加可选 Landlock 文件系统隔离，获 1 个 👍。[链接](https://github.com/moltis-org/moltis/issues/818)

诉求分析：热点分散，未形成集中声量；核心诉求集中在**安全隔离深度**（Landlock、fs_deny_paths、allowlist）与**运行成本/可预期性**（缓存命中、心跳调度、模型能力识别）。

## 5. Bug 与稳定性

按严重程度排列：

**高**
- **#1255 [OPEN] 生命周期钩子声明但从未派发**：`AgentEnd`、`MessageSending`、`MessageSent` 声明后不触发，直接影响扩展与集成可靠性。已有 fix PR **#1350**（附 #1299 / #1305 / #1292 一并修复）。[Issue](https://github.com/moltis-org/moltis/issues/1255) / [PR](https://github.com/moltis-org/moltis/pull/1350)
- **#1205 [OPEN] Heartbeat 不受 active_hours 约束持续运行**，叠加 **#1223 [OPEN]**（默认 `end: "24:00"` 窗口永不抑制）与 **#1279 [OPEN]**（heartbeat 硬编码 `Default::default()` 导致 tool_controls 无法配置）。三项由同一 PR **#1352** 统一修复，尚待合并。[#1352](https://github.com/moltis-org/moltis/pull/1352)
- **#1303 / #1333 渠道轮次未执行聊天访问策略**：已由 #1340 关闭修复。

**中**
- **#1299 [OPEN]** 运行时 datetime 从未注入（host context `time=None`），Agent 无法回答日期时间问题 → PR #1350。
- **#1292 [OPEN]** `create_skill` 写入未加引号的 YAML frontmatter 却报告成功，导致技能无法被发现 → PR #1350。
- **#1322 / #1286 / #1324** 已由 #1351 关闭。
- **#457 [OPEN]** Windows 安装器 `handler.sh` 未找到（自 2026-03-20）→ PR #1354 覆盖 Windows hooks 相关修复。[链接](https://github.com/moltis-org/moltis/issues/457)

**低 / 环境相关**
- **#1305 [OPEN]** `web_fetch` 未发送 User-Agent，GitHub REST API 返回 403 → PR #1350。
- **#1086 [OPEN]** Apple Containers 后端在企业 HTTPS 代理（Zscaler）后 DNS 失败 → PR #1354。
- **#1109 [OPEN]** 更新横幅未考虑 Docker 安装 → PR #1354。
- **#1273 [OPEN]** Nix flake 无法构建已发布 tag（缺 vendored crate hash 与 web assets）→ PR #1354。
- **#245 [CLOSED]** 已修复。

**结论**：今日 8 个关闭 Issue 中多数有明确 fix；但大量 fix 仍停留在 OPEN PR（#1350、#1352、#1354），合并进度决定实际稳定性改善时间。

## 6. 功能请求与路线图信号

- **沙箱与执行安全（#818 / #816 / #815，作者 dmitriikeler，均创建于 2026-04-21，仍 OPEN）**：分别请求 Landlock FS 隔离、argv 路径拒绝（`tools.exec.fs_deny_paths`）、SAFE_BINS 严格白名单模式。今日 **#1355 / #1342** 在 hardened 方向推进（webhook 鉴权、container-less exec、SSRF IPv6 转换地址），与该组请求方向一致，但三个 Issue 尚未被直接关闭——**有较高概率部分需求被下一版本吸收**。
- **prompt 缓存命中（#1332，已关闭）**：属修复而非新功能，但反映对成本敏感的 provider 优化诉求。
- **MCP 现代协议支持**：已通过 #1337 落地，无需再列入路线图。
- **#1349 [OPEN]** 为 `spawn_agent` 增加 provider failover 并忽略空 `active_tools`（Fixes #1277，Closes #949），是 Agent 编排健壮性方向的增量能力，建议纳入下一版本。

## 7. 用户反馈摘要

- **痛点一：行为的"静默失效"**。多处 Bug 表现为不报错但不生效——heartbeat 忽略 active_hours（#1205 / #1223）、datetime 不注入（#1299）、钩子不派发（#1255）、`create_skill` 报成功但无法解析（#1292）。用户对"配置了却无效"的容忍度低，且排查成本高。
- **痛点二：跨平台与部署形态覆盖不足**。Windows 安装器（#457）、Nix flake（#1273）、Docker 更新横幅（#1109）、Apple Containers 企业代理（#1086）均显示非主流安装路径缺乏回归覆盖。
- **痛点三：成本与模型适配**。prompt 缓存不命中（#1332）、推理能力靠硬编码 model-ID 判断（#1286）导致新模型支持滞后。
- **使用场景**：企业内网/代理环境部署、容器化与无容器受限主机部署、桌面端接本地 daemon、多渠道（Matrix/Discord）接入。
- **满意信号**：Issue 模板规范、预检查清单执行力高；Issue→PR 闭环迅速，多数 Bug 在数日内获得修复 PR。**不满意信号**：修复 PR 长期停留 OPEN 状态，用户无法确认何时可用。

## 8. 待处理积压

需维护者关注的高龄/高价值项：

- **#815 / #816 / #818**（2026-04-21 起，dmitriikeler）：三条安全类功能请求已开放约 7.5 个月，无维护者回复。建议至少给出路线图表态。[#818](https://github.com/moltis-org/moltis/issues/818) / [#816](https://github.com/moltis-org/moltis/issues/816) / [#815](https://github.com/moltis-org/moltis/issues/815)
- **#457**（2026-03-20）：Windows 安装器缺陷，为当前最老开放 Bug。[链接](https://github.com/moltis-org/moltis/issues/457)
- **#1086**（2026-05-29）：企业代理下 Apple Containers 构建失败，环境特殊但影响企业采用。[链接](https://github.com/moltis-org/moltis/issues/1086)
- **#1109**（2026-06-05）：Docker 更新横幅误报。[链接](https://github.com/moltis-org/moltis/issues/1109)
- **#1273 / #1279 / #1292 / #1299 / #1305 / #1255**：均有对应 OPEN PR（#1350、#1352、#1354），**建议优先评审合并**，否则积压将从 Issue 转移为 PR 积压。
- **PR #1346**（依赖升级，清除 10/11 个 Dependabot 安全告警）与 **#1353**（CodeQL 告警）属安全债清理，建议尽早合入以降低暴露窗口。[#1346](https://github.com/moltis-org/moltis/pull/1346) / [#1353](https://github.com/moltis-org/moltis/pull/1353)

**健康度小结**：响应速度与修复产出优秀，风险点集中在"单一维护者承担绝大多数 PR"与"修复排队未合并"，建议增加评审冗余并设定 PR 合并 SLA。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目日报（2026-12-07）

> 说明：以下内容仅基于提供的 GitHub 数据生成。范围内 Issue/PR 的仓库链接均指向 `agentscope-ai/QwenPaw`，未核实其他仓库地址，故保留原始链接形式。

## 1. 今日速览

- 过去 24 小时 Issue 更新 20 条（新开/活跃 19、关闭 1），PR 更新 44 条（待合并 40、合并/关闭 4），无新版本发布。活跃度评估：**高**，以缺陷反馈为主。
- 缺陷集中在频道投递（QQ/频道层）、Windows 路径处理、配置热重载与会话历史游标等运行时链路，多数为 2.3.0.post1 / 2.3.1b2 上复现。
- 值得注意的横向风险有两条：#9095 全部 `pull_request_target` 工作流自 2026-12-02 起 `startup_failure`；#8867 记忆后端启动竞态导致静默降级且不自治愈。
- 40 条 PR 待合并、仅 4 条关闭，评审吞吐明显落后于提交速度；多位同类小修复来自同一贡献者（passionworkeer），存在批量评审机会。
- 功能侧信号集中在国产模型接入（#9019）、Responses API 续传（#9117）与频道上下线提醒（#9107）。

## 2. 版本发布

无新版本发布（今日 Releases 为空）。

## 3. 项目进展

今日合并/关闭 4 条（含关闭 Issue 1 条），推进幅度有限：

- **已关闭 PR #9114** `fix(chats): normalize legacy naive timestamps at read time`（size/M，状态 Close-and-review-later）
  https://github.com/agentscope-ai/QwenPaw/pull/9114
  → 对应 #9024 的老格式时间戳问题：旧版本写入的 `updated_at/created_at/last_finished_at` 缺少时区偏移，与带时区 datetime 比较会抛 TypeError。**需注意：该 PR 被关闭而非合并，问题是否回到开放状态需维护者确认。**
- **已关闭 Issue #9103** 控制台宽 markdown 表格右侧被裁切（表格覆盖样式丢失 `display:block`，导致 `overflow-x` 不生效）
  https://github.com/agentscope-ai/QwenPaw/issues/9103
  → 前端渲染类缺陷，用户侧影响面较小，属清理项。
- 其余 40 条 PR 处于待合并/评审中，包括 #9090（针对 #9071 的游标与重连重试修复）、#8974（OpenAI 兼容模型发现识别 `max_input_tokens`）等，尚未落地。

## 4. 社区热点

按评论数排序（数据中部分 PR 评论数字段为 `undefined`，不作推断）：

1. **#9019** [enhancement][Feature] 接入国产决策模型 zleap — 4 评论，创建于 2026-12-02、今日仍在活跃
   https://github.com/agentscope-ai/QwenPaw/issues/9019
   → 诉求：模型供应商可扩展性，国产模型生态接入优先级上升。
2. **#9107** 频道上下线提醒做成可开关内置功能（「QwenPaw已在线✅ / 已下线❌」）— 3 评论，今日新开
   https://github.com/agentscope-ai/QwenPaw/issues/9107
   → 诉求：可观测性。用户需要区分「agent 在忙」与「agent 没在跑」，避免消息石沉大海被误认为卡死。
3. **#8867** [Bug] 记忆后端在启动竞态下静默回退到 ReMeLight — 3 评论，创建于 2026-11-23，跨两周仍活跃
   https://github.com/agentscope-ai/QwenPaw/issues/8867
   → 诉求：插件就绪时序与降级须显式告警并可自愈，而非静默跑在错误后端上整个进程生命周期。
4. **#9077** 模型轮次在 usage 字段为 null 时抛 ValidationError — 2 评论
   https://github.com/agentscope-ai/QwenPaw/issues/9077
5. **#9071** [2.3.1b2] `400 Invalid history cursor` 叠加前端无上限重试，间歇性空白聊天面板 — 2 评论
   https://github.com/agentscope-ai/QwenPaw/issues/9071

## 5. Bug 与稳定性

按影响面与严重程度排序（均有链接，fix PR 情况据数据标注）：

**严重**

- **#9095** 全部 `pull_request_target` 工作流自 2026-12-02 17:10 UTC 起 `startup_failure`、0 job（main @ 09b2bb7，fork PR head 亦复现）
  https://github.com/agentscope-ai/QwenPaw/issues/9095
  → **CI 基础设施级故障，直接影响所有 PR（含今日 40 条待合并）的入库能力。** 无 fix PR。
- **#9086** 无上限 `full_history=true` 打满后端，大型 QQ 会话无法通过 `/new` 恢复（2.3.1-beta.2，`app/chats/api.py` 与 main@09b2bb7 字节一致）
  https://github.com/agentscope-ai/QwenPaw/issues/9086
  → 可导致会话不可用。无 fix PR。
- **#8867** 记忆后端启动竞态静默降级、不自治愈（2.3.0.post1 + memory-openviking 1.0.0）
  https://github.com/agentscope-ai/QwenPaw/issues/8867
  → 静默错误，排查成本高。无 fix PR。

**中高（频道层，多来自同一报告者 leemwood，均指向 2.3.0.post1 Windows）**

- **#9101** QQ 频道 `require_mention=true` 时群消息全部静默丢弃（无 `bot_mentioned`，`GROUP_MESSAGE_CREATE` 不支持）
  https://github.com/agentscope-ai/QwenPaw/issues/9101
- **#9100** `send_file_to_user` 在 Windows 失败：`\\?\` 前缀被破坏为 `/?/`，且传的是暂存目录而非文件；错误被作为成功上报给模型并终止该轮
  https://github.com/agentscope-ai/QwenPaw/issues/9100
- **#9098** 频道投递错误（`CHANNEL_NOT_CONNECTED` / `MEDIA_FILE_NOT_FOUND`）取消整个 agent 轮次，已生成内容丢失
  https://github.com/agentscope-ai/QwenPaw/issues/9098
- **#9099** 修改 `agent.json` 频道配置后的优雅重载失败（`SOURCE_REVISION_MISMATCH` / `CHANNEL_DRAIN_TIMEOUT`），需重启
  https://github.com/agentscope-ai/QwenPaw/issues/9099
- **#9102** `runner_process` 插件 worker 无可用日志，stderr 转发破坏 UTF-8 非 ASCII 文本
  https://github.com/agentscope-ai/QwenPaw/issues/9102

**中**

- **#9077** API 经 `agent2api` 提供（如 `agent2api:deepseek-web`）时每轮都因 usage 字段为 null 抛 ValidationError（2.3.0.post1 / agentscope 2.0.10）
  https://github.com/agentscope-ai/QwenPaw/issues/9077
- **#9071** `400 Invalid history cursor` + 前端无上限重试 → 聊天面板间歇空白（2.3.1b2）— **已有 fix PR #9090**（前端乐观游标守卫 + 限制 resume 重试）
  https://github.com/agentscope-ai/QwenPaw/issues/9071 ｜ https://github.com/agentscope-ai/QwenPaw/pull/9090
- **#9113** `qwenpaw task --model` 被静默忽略，builder 重载 agent 配置时丢弃覆盖值（2.3.0.post1，macOS 26 / Apple Silicon）
  https://github.com/agentscope-ai/QwenPaw/issues/9113
- **#9116** ARM64 + UOS 20（Kirin 990 / Kirin 9000C）上 Chrome 访问 Console 极度卡顿（2.3.0.post1）
  https://github.com/agentscope-ai/QwenPaw/issues/9116
- **#9076** Linux 默认浏览器探测把非浏览器程序误判为 Chromium，browser 工具完全不可用（Debian 13 trixie / KDE Plasma / Python 3.13）
  https://github.com/agentscope-ai/QwenPaw/issues/9076

**低 / 回归**

- **#9096** 浏览器标签页 favicon 的「运行中」指示器被 #8829 移除后的回归（最后可用 v2.3.0.post1，现 2.3.1-beta.2）
  https://github.com/agentscope-ai/QwenPaw/issues/9096
- **#9024** 旧版 `chats.json` 中无时区偏移的时间戳破坏会话查找与 completion — **对应 PR #9114 已被关闭**，状态待确认
  https://github.com/agentscope-ai/QwenPaw/issues/9024

## 6. 功能请求与路线图信号

- **#9019 接入国产决策模型 zleap**（4 评论，讨论最热）
  https://github.com/agentscope-ai/QwenPaw/issues/9019
  → 与 #8974（OpenAI 兼容模型发现识别 `max_input_tokens`，已开 PR）方向一致，指向「模型供应商接入与元数据兼容」这条持续主线，具备纳入条件。
- **#9117 放开 Responses API 服务端续传（`previous_response_id` + `store`）**
  https://github.com/agentscope-ai/QwenPaw/issues/9117
  → 场景具体（传大量图片后多轮修正，当前每轮重发 base64），收益明确为带宽。属协议层改动，**当前无对应 PR**，需评估 provider 侧改造量。
- **#9107 频道上下线提醒（可开关）**
  https://github.com/agentscope-ai/QwenPaw/issues/9107
  → 实现成本低、可观测性收益直接，来自今日新开且已有 3 条讨论，短期入库可能性较高。
- 已开 PR 中可视为准功能项：**#8611** Console 模型管理删除模式（暴露已有移除 API，size/S）、**#8472** 重排器模型中心 + 多查询精度历史 + 自动校验（size/XXXL）。
  https://github.com/agentscope-ai/QwenPaw/pull/8611 ｜ https://github.com/agentscope-ai/QwenPaw/pull/8472

## 7. 用户反馈摘要

- **可观测性缺失是核心痛点**：#9107 与 #9102 均指向同一问题——用户无法判断 agent 是否在运行、插件为何失败。前者希望有上下线提示，后者反映插件 worker 日志不可用且 UTF-8 乱码。
- **静默失败比报错更伤**：#9019/#8867 中记忆后端降级无告警；#9100 中投递失败被当作成功回传模型；#9101 中群消息静默丢弃；#9113 中 `--model` 被静默忽略。用户反复强调「silently / no warning」。
- **国产化与信创环境是真实使用场景**：#9116（ARM64 + UOS 20 + 麒麟 990/9000C）、#9076（Debian/KDE）、#9019（国产决策模型）显示用户已在非主流桌面与国产软硬件栈上实际部署。
- **Windows 桌面端质量偏弱**：#9100、#9101、#9102、#9098、#9099 均出自 Windows 2.3.0.post1，且多与路径、编码、进程管理相关。
- **版本回落风险**：#9096 标注为回归，用户明确指出该能力「最后可用版本为 v2.3.0.post1」，对升级信心有影响。
- **对未完成特性的困惑**：#9108 询问云端 2.3.1b2 中「添加到手机 → 授权」报 `unauthorized: invalid or missing access token` 是 Bug 还是未完成特性——说明 beta 能力边界对用户不清晰。
  https://github.com/agentscope-ai/QwenPaw/issues/9108

## 8. 待处理积压

- **PR #8472**（创建 2026-10-28，size/XXXL，重排器模型中心）— **积压约 40 天**，体量大，需明确评审排期或拆分。
  https://github.com/agentscope-ai/QwenPaw/pull/8472
- **PR #8611**（创建 2026-11-06，size/S，Console 模型删除模式）— 积压约 1 个月，改动小，属易推进项。
  https://github.com/agentscope-ai/QwenPaw/pull/8611
- **#8867**（创建 2026-11-23，3 评论，记忆后端静默降级）— 高影响、跨两周无 fix PR，建议优先定级。
  https://github.com/agentscope-ai/QwenPaw/issues/8867
- **passionworkeer 的一组小修复**（#8933、#8932、#8917、#8915、#8911、#8909、#8907、#8905，均创建于 2026-11-25/26，size/XS–S）— 单个文件级健壮性修复，可集中批量评审以清理队列。
  https://github.com/agentscope-ai/QwenPaw/pull/8933 ｜ https://github.com/agentscope-ai/QwenPaw/pull/8932 ｜ https://github.com/agentscope-ai/QwenPaw/pull/8917 ｜ https://github.com/agentscope-ai/QwenPaw/pull/8915 ｜ https://github.com/agentscope-ai/QwenPaw/pull/8911 ｜ https://github.com/agentscope-ai/QwenPaw/pull/8909 ｜ https://github.com/agentscope-ai/QwenPaw/pull/8907 ｜ https://github.com/agentscope-ai/QwenPaw/pull/8905
- **#9095**（`pull_request_target` 全量故障，自 2026-12-02 起）— 严格说不是积压，但它是上述 40 条 PR 无法推进的潜在根因之一，建议列为今日第一优先。
  https://github.com/agentscope-ai/QwenPaw/issues/9095

---

**健康度提示**：今日数据呈现「输入远大于输出」——19 条新开/活跃 Issue 对 1 条关闭 Issue、40 条待合并 PR 对 4 条合并/关闭，且缺陷集中在频道投递与 Windows 桌面链路。建议维护者优先处理 #9095（CI 阻断）与 #8867/#9086（静默或不可恢复故障），并对 passionworkeer 的 XS/S 级修复做批量收敛，以缓解队列压力。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目日报 — 2026-12-07

## 1. 今日速览

项目今日处于高活跃但零交付状态：16 条 Issue 全部新开或活跃，50 条 PR 全部等待合并，合并/关闭数为 0，说明评审与合并通道是当前主要瓶颈。Issue 侧集中暴露了安全与正确性问题，包括 1 条 S0 级审批绕过（#12514）、多条 S2 级沙箱可见性缺陷（#12043、#13116、#13119、#13130），以及 RUSTSEC-2026-0649 触发的 CI 告警扫描失败（#13122）。依赖安全方面已有动作：PR #13126 修复根 `Cargo.lock` 中的 serde_json 漏洞，但两份固件 lockfile 仍待跟进（#13127）。整体看，项目在向 v1.0.0 路线图（#12712）推进的过程中，安全债和 PR 积压是两个需要优先关注的风险点。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日无 PR 被合并或关闭，项目代码层面“零前进”。但多条 PR 处于活跃更新状态，可视为在途推进：

- **#13131**（fix/channels）：将 max-iteration 合成摘要提示排除出频道对话记录，直接对应今日新报的 #13130。
- **#12241**（fix/tools）：保持延迟工具列表在激活前后稳定，避免会话中途系统提示变化。
- **#12409**（fix/runtime，risk:high）：让受限 agentic 子代理尊重调用方的 `always_ask`，修补委派场景下的审批绕过。
- **#12764**（fix/cli）：修正 `models set` 沿用上一个模型上下文窗口的问题。
- **#12771、#12762**（feat/discord）：内置聊天命令以斜杠命令形式暴露、新增 `thread_mode`。
- **#12714**（fix/runtime）：超时后按唯一容器名清理 Docker shell 容器；配套文档 PR #13128。

## 4. 社区热点

- **#12712 [Tracker]: Roadmap to v1.0.0**（7 评论，1 👍）— zeroclaw-labs/zeroclaw Issue #12712
  当前评论数最高的条目，替代 FND-001 §6 的版本计划，是整个社区对齐发布节奏的锚点。
- **#10932 STT 转写回显**（3 评论）— zeroclaw-labs/zeroclaw Issue #10932
  已在 `status:accepted`、priority:p2 状态，用户希望语音识别错误可见而非静默影响回复。
- **#11358 `plugin migrate` 缺包锁**（3 评论，risk:high）— zeroclaw-labs/zeroclaw Issue #11358
- **#11817 strict 模式下未签名插件被误报为未安装**（3 评论）— zeroclaw-labs/zeroclaw Issue #11817
- **#12924 Telegram 审批卡参数截断至 80 字符**（3 评论）— zeroclaw-labs/zeroclaw Issue #12924
  诉求核心是“可运维性可见”：审批界面信息不足会削弱人工把关的价值，与 #10932 属同一类反馈。

## 5. Bug 与稳定性

按严重程度排列：

| 级别 | Issue | 摘要 | Fix PR |
|---|---|---|---|
| **S0** | #12514 | supervised SOP 第一步 `decide` 回答“否”后不再请求审批 | 未标注 |
| **S2** | #13130 | max_tool_iterations 截断的频道轮次持久化 `[turn-context]` 前导和重复 user 行 | #13131 |
| **S2** | #12924 | Telegram 审批卡参数硬截断 80 字符，无配置项 | 未见 |
| **S2** | #12043 | `glob_search` 静默丢弃工作区外已授权匹配，并拒绝只读根下的绝对模式 | 未见 |
| **S2** | #13116 | `glob_search` 对 `~/…` 和盘符路径跳过绝对模式判断 | 未见 |
| **S2** | #13119 | 首条历史行不再为 trim 标记后，频道 breadcrumb 仍保持 `true` | 未见 |
| **p3/risk:high** | #11358 | `plugin migrate` 不带走包锁，可能合并进期间新建的目标目录 | 未见 |
| **p3** | #11817 | strict 签名模式下 plugin 命令误报未安装 | 未见 |
| **定时故障** | #13132 | OpenAI TTS 回退到 `tts-1`，该服务将于 2027-01-06 关停 | 未见 |
| **CI** | #13122 | 告警扫描失败：RUSTSEC-2026-0649 | #13126（已覆盖根 lock） |

#12514 提升至 S0 是今日最需要立即响应的一条：审批缺失意味着策略层承诺与实际执行不一致。`glob_search` 三个缺陷（#12043、#13116、#13119）共同指向沙箱可见性语义，建议合并审查以免修复方向冲突。

## 6. 功能请求与路线图信号

- **#13107 退役 `runtime.kind = "cloudflare"`**：该 kind 从未实现，且未知值会静默回退到 `native`——从“静默”改为“配置报错”属健壮性改进，改动面小，容易纳入。
- **#10932 STT 回显**：已 accepted、p2，属于渐进式可观测性功能，候选下一版本。
- **#12924 审批卡截断配置项**：与 #10932 同属“让人工监督看得见”，建议与 #12514 一并作为“审批可信度”主题处理。
- **#12518 退役 Python SSH helper**：状态 `blocked`，等待 #12438 原生 broker 达到对等能力，短期不进入路线图。
- **PR 侧新增 provider**：#13061 Perplexity（作者为公司方）、#13057 TrustedRouter、#13129 LowRefusal，显示 provider 生态仍在扩张。

## 7. 用户反馈摘要

- **可观测性优先于智能**：多名用户（#10932、#12924）反映系统在“静默地做决定”——转写错误不提示、审批参数被截断，用户希望看到系统依据而非只看到结果。
- **沙箱语义不可预期**：`glob_search` 两个方向的错误（#12043）让工具“误报自己能看到什么”，对以安全为卖点的项目是关键信任问题。
- **配置默认值应诚实**：#13107 指出的“未知 kind 静默回退”与 #11358 的“迁移不带走包锁”，反映用户对隐式行为的不满。
- **平台差异化需求**：Discord 相关 PR（#12762、#12771）与 Telegram 反馈（#10932、#12924）表明频道层是用户主要接触面，频道体验的粗糙度直接影响感知质量。

## 8. 待处理积压

- **#10932**（创建 2026-09-17，accepted，至今 81 天）— 长期停留在 accepted 状态，建议明确排期或降级。
- **#11358**（创建 2026-10-01，risk:high，66 天）— 高风险但仅 p3，评级与风险不匹配。
- **#11817**（创建 2026-10-17，51 天）— strict 模式下误报会直接影响安全配置的可用性。
- **#12043**（创建 2026-10-26，42 天）— S2 沙箱缺陷，久无 fix PR。
- **#12241 / #12409 / #12266**（PR，创建于 11 月初，risk 分别 medium/high/low）— 均已长期 open 且今日仍有更新，其中 #12266 在正文中自报维护状态快照，提示作者主动维护但缺评审。
- **PR 通道整体**：50 条待合并、0 条合并，建议维护者优先消化 risk:high 的 #12409、#12940 与 #12714，避免安全类修复在队列中滞留。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*