# OpenClaw 生态日报 2026-12-09

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-09 11:23 UTC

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

# OpenClaw 项目日报 · 2026-12-09

## 1. 今日速览

项目维持**高活跃度**：过去 24 小时 500 条 Issues 更新（新开/活跃 289、关闭 211）、500 条 PR 更新（待合并 247、合并/关闭 253），并发布 1 个新版本 v2026.12.6。整体节奏健康，但**升级/更新链路相关的高优先级 Bug 集中出现**——Doctor、WAL 校验、SQLite 状态库等问题占据 P0/P1 榜单前列，构成当前最主要的稳定性风险面。有 3 个 P0 级别的升级阻塞类 Issue 仍处于 OPEN 状态，建议维护者优先收敛。

## 2. 版本发布

**v2026.12.6（openclaw 2026.12.6）** 已发布。数据中标注该版本累计 5,134 commits、3,422 PRs、217 位贡献者；发布说明与 changelog 内容相同、以两种格式呈现。

⚠️ 注意：提供的材料中未包含该版本的具体变更条目、破坏性变更与迁移说明，此处不作推断。建议维护者在日报中补充实际 changelog 摘要。

发布后即出现相关反馈：
- Issue #216827（2026.12.6 上 Control UI 会话面板报 "unknown session catalog: pi"）：openclaw/openclaw Issue #216827
- Issue #215330（2026.12.3 → 2026.12.4 升级时释放校验因 SQLite 检查副本超时失败，P0 升级阻塞）：openclaw/openclaw Issue #215330

## 3. 项目进展

今日 PR 侧以**功能修复与小粒度体验打磨**为主，覆盖 Web UI、iOS、Linux 桌面、Telegram/WhatsApp 通道多个面：

- **Linux 桌面稳定性**：PR #216837 修复 NVIDIA GPU 下 OpenClaw Desktop 崩溃；PR #216850 增加 Linux WebKit 渲染进程崩溃后的恢复机制（均为 crash-loop 相关）。链接：openclaw/openclaw PR #216837、openclaw/openclaw PR #216850
- **Telegram 安全与配置**：PR #216855 让 Doctor 接受静态 `accessGroup` 白名单并在安全审计中报告 DM 冲突（安全敏感变更）。链接：openclaw/openclaw PR #216855
- **知识库/记忆**：PR #215320 支持导入所选 Agent 的 LanceDB 记忆及 `MEMORY.md`（XL 规模、标注兼容性风险）。链接：openclaw/openclaw PR #215320
- **协议工程化**：PR #216008 将生成的协议校验器移出源码 diff，降低大型确定性 diff 的评审噪声。链接：openclaw/openclaw PR #216008
- **Web UI 可达性/交互**：PR #216849（移动端长仓库名换行）、#216846（历史重试后保持键盘焦点）、#216844（知识页返回焦点）、#216856（触摸滚动终端输出）。链接：openclaw/openclaw PR #216849、openclaw/openclaw PR #216846

**整体判断**：PR 流量大（253 条合并/关闭）但多为 P2/P3 体验类修补，未见单一大型功能落地；项目处于"稳定期维护 + 细节偿还"阶段。

## 4. 社区热点

评论区最集中的是**升级与状态库可靠性**主题：

1. **#197083**（42 评论，P0，ux-release-blocker）— 2026.11.1→2026.11.3 安装后 Doctor 的 WAL 发布校验失败，更新器以 `state-migrated-no-rollback` 拒绝回滚。链接：openclaw/openclaw Issue #197083
2. **#207162**（26 评论，P0，data-loss/crash-loop）— Linux ext4 上活跃 Gateway 的 `openclaw.sqlite-wal` inode 被替换导致 B-tree 损坏与 SIGKILL。链接：openclaw/openclaw Issue #207162
3. **#200224**（21 评论，P0）— 2026.11.5 beta 拒绝已退役的 `agents.defaults.heartbeat`，而在稳定版删除该配置又会重新启用心跳，形成两难。链接：openclaw/openclaw Issue #200224
4. **#181662**（16 评论，P2）— npm 全局更新时 Gateway 停机约 19 分钟，且随版本增长。链接：openclaw/openclaw Issue #181662

**诉求分析**：用户核心关切已从"功能是否好用"转向"**升级是否安全、数据是否完好、停机是否可接受**"。多条高赞讨论指向同一根因域——SQLite 状态库 + 更新器事务语义，建议作为下一个版本的关键工程专题。

## 5. Bug 与稳定性

按严重程度排列（标注 fix PR 状态；材料中未列为 fix PR 的记为"未见"）：

**P0（升级/数据/崩溃阻塞，OPEN）**
- #197083 WAL 发布校验失败致更新半完成（ux-release-blocker）— 未见 fix PR。链接：openclaw/openclaw Issue #197083
- #207162 WAL sidecar inode 替换 → B-tree 损坏 + SIGKILL（data-loss/crash-loop）— 材料标注 `no-new-fix-pr`。链接：openclaw/openclaw Issue #207162
- #200224 heartbeat 配置升级两难 — `no-new-fix-pr`，需维护者评审。链接：openclaw/openclaw Issue #200224
- #215330 SQLite 检查副本超 180s 硬超时致升级失败 — `no-new-fix-pr`。链接：openclaw/openclaw Issue #215330
- #216472 Doctor 对 FTS5 隐藏列误判 SqliteSchemaMismatchError（crash-loop，材料标注 not-repro-on-main）— 未见 fix PR。链接：openclaw/openclaw Issue #216472
- #214065 Control UI 连接模型/服务时无法选用已保存密钥（auth-provider，ux-release-blocker）— `linked-pr-open`（已有 PR 关联）。链接：openclaw/openclaw Issue #214065

**P1（会话状态/消息丢失）**
- #101793 Signal 通道上工具调用前的助手文本被静默丢弃（message-loss）— `no-new-fix-pr`（自 2026-07 长期未决）。链接：openclaw/openclaw Issue #101793
- #194024 `sessions_spawn` 子代理完成后父会话未恢复（message-loss）— 未见 fix PR。链接：openclaw/openclaw Issue #194024
- #203979 Telegram DM 通道被阻塞最长 24h（幂等键冲突）— `no-new-fix-pr`。链接：openclaw/openclaw Issue #203979

**P2（可复现回归/体验）**
- #205202 2026.11.9→11.10 升级因 legacy session store 迁移失败被阻塞 — 未见 fix PR。链接：openclaw/openclaw Issue #205202
- #179698 cron 历史无法被 `maxDiskBytes` 回收（自 2026.10.1 回归）— `no-new-fix-pr`。链接：openclaw/openclaw Issue #179698
- #216203 CLI 在缺少 `~/.openclaw/.env` 时忽略 `gateway.env`（auth-provider）— `linked-pr-open`。链接：openclaw/openclaw Issue #216203
- #216656 iOS 聊天偶发显示 Mermaid 源码 — **已有 PR #216853**（保留诊断信息）。链接：openclaw/openclaw Issue #216656、openclaw/openclaw PR #216853
- #213419 Android 未配置 OpenAI provider 的刷新横幅无操作按钮 — `linked-pr-open`。链接：openclaw/openclaw Issue #213419

**今日关闭/修复**
- #210736（memory-provenance 信任状态无法恢复，CLOSED）；#215021（首轮 `--thinking low` 被拒，CLOSED）；#215546（Android 状态库锁不释放，CLOSED）。链接：openclaw/openclaw Issue #210736

## 6. 功能请求与路线图信号

结合已有 PR 判断：

- **密钥复用**（#214065，P0，auth-provider）在 Control UI 连接服务时选用已保存 secret——已有关联 PR，**较可能纳入下一版本**。链接：openclaw/openclaw Issue #214065
- **非 owner 通道请求的调用方级调度**（#187264，安全相关，`needs-security-review`）——安全审查中，短期落地不确定。链接：openclaw/openclaw Issue #187264
- **Codex 原生重放的图像预算保护**（#187972，`needs-product-decision`）——需产品决策，**下版本概率中等偏低**。链接：openclaw/openclaw Issue #187972
- **WhatsApp 阻断 DM 固定回复**（#216535，`waiting on maintainer`）— 已有 PR 但关闭/待定，属产品取舍范畴。链接：openclaw/openclaw PR #216535
- **Android 原生助手调用启动 Talk**（#165136，XL，`needs proof`）——自 2026-10 起的长期 PR，仍待补证。链接：openclaw/openclaw PR #165136

**信号提示**：功能请求热度明显低于稳定性议题，说明当前阶段用户更期待"把现有能力做稳"而非新增能力。

## 7. 用户反馈摘要

- **满意/正向**：发布节奏快、贡献者规模大（217 位）、修复响应活跃；多条体验类小问题（焦点、移动端布局、图表渲染）在报告后短时间内即有 PR 跟进。
- **不满意/痛点集中区**：
  1. **升级不确定性**——多条 Issue 描述"更新半途失败、拒绝回滚、停机 19 分钟"，用户对 managed update 的信任度受损（#197083、#181662、#205202、#215330）。
  2. **可观测性不足**——#213874 反映 root `MEMORY.md` 被排除在 bootstrap 外时几乎无法察觉（无 `/context` 字段、无 doctor 发现）；#205501 反映 deep_research 引擎吞掉真实错误、替换为泛化文案；#199411 反映出现通用失败提示但不记录原因。链接：openclaw/openclaw Issue #213874、openclaw/openclaw Issue #205501
  3. **真实部署场景多样**——生产 incident、Termux/Android、Synology 老内核（#199613 `waitid __WALL` 不支持）、Windows 计划任务权限（#207674），说明长尾环境适配仍是痛点。链接：openclaw/openclaw Issue #199613、openclaw/openclaw Issue #207674
  4. **本地模型兼容**——#211199 反映会话观察者提示词是裸 JSON，对本地模型不友好。链接：openclaw/openclaw Issue #211199

## 8. 待处理积压

提醒维护者重点关注：

- **#101793**（2026-07-07 起，P1，Signal 文本丢失，`no-new-fix-pr`）——跨 5 个月、13 条评论仍无修复 PR，属长期会话状态类缺陷。链接：openclaw/openclaw Issue #101793
- **#187264**（2026-10-29 起，安全相关，`needs-security-review` + `needs-product-decision`）——双评审阻塞。链接：openclaw/openclaw Issue #187264
- **#199411**（2026-11-15，`stale`，失败提示无根因日志）——已被标记 stale 但影响用户对故障的可解释性。链接：openclaw/openclaw Issue #199411
- **#187355**（`stale`，`message send` 即使 `--dry-run` 也需 ~17s 且交付后仍可能运行数分钟）——CLI 性能与语义异常，长期未收敛。链接：openclaw/openclaw Issue #187355
- **PR #165136**（2026-10-04 起，XL，`needs proof`）——Android Talk 原生调用，规模大且停滞，需明确推进或关闭决策。链接：openclaw/openclaw PR #165136
- **#207162**（P0 数据损坏，`needs-maintainer-review`，用户称"尚未隔离最小复现"）——建议指定专人跟进复现。链接：openclaw/openclaw Issue #207162

---

**健康度小结**：活跃度与响应速度良好；**主要风险集中于升级事务与 SQLite 状态库可靠性**，且多个 P0 尚无 fix PR。建议下一版本以"安全升级"为主线收敛相关Issue，并补充 v2026.12.6 的实际变更说明。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向分析 · 2026-12-09

## 1. 生态全景

整体呈现"**头部高强度迭代、长尾静默**"的显著分化：11 个跟踪项目中 5 个当日零活动（NullClaw、IronClaw、TinyClaw、Moltis、ZeptoClaw），而 OpenClaw、NanoBot、Hermes Agent 等头部项目单日 Issues+PR 更新量达百条量级。生态已跨过"功能扩张"期，进入**稳定性与升级可靠性为王的收敛期**——多个项目的高优先级议题都指向状态库、迁移、会话隔离等"底座"问题，而非新能力。同时，跨项目协作信号增强：ZeroClaw 出现 `migrate openclaw` 命令，PicoClaw 下游 fork 同步上游约 1095 个提交，说明生态开始形成明确的参照中心与迁移链路。

## 2. 各项目活跃度对比

| 项目 | Issues 更新（活/关） | PR 更新（待/合并关闭） | Release | 健康度评估 |
|---|---|---|---|---|
| OpenClaw | 500（289/211） | 500（247/253） | v2026.12.6 | 活跃高；P0 升级阻塞类多项 OPEN 无 fix PR |
| NanoBot | 12（4/8） | 54（7/47） | 无 | 活跃高；v0.5.0 三项回归 OPEN 无 fix PR |
| Hermes Agent | 50（47/3） | 50（38/12） | v1.0.0 + canary | 活跃高；v1.0.0 豁免 e2e 发布、canary 9 job 红灯 |
| CoPaw | 23（9/14） | 50（33/17） | 无 | 活跃高；beta 系列连续高严重度回归，净消化为正 |
| ZeroClaw | 34（22/12） | 50（34/16） | 无 | 活跃中高；S2 缺陷累积，安全类 #11823 无 fix PR |
| LobsterAI | 1 新开 | 14（0/14） | 无 | 代码健康；社区互动极低 |
| NanoClaw | 0 | 11（7/4） | 无 | 中低；无合并动作，超长生命周期 PR 积压 |
| PicoClaw | 0 | 9（0/9） | 无 | 低；积压清理日，评论数据缺失 |
| NullClaw / IronClaw / TinyClaw / Moltis / ZeptoClaw | 0 | 0 | 无 | 静默 |

> 说明：数据严格取自各项目日报；PicoClaw、NanoClaw 评论数与 👍 未提供。

## 3. OpenClaw 在生态中的定位

- **规模断层领先**：单日 500 Issues + 500 PR 更新、217 位贡献者、v2026.12.6 累计 5,134 commits，量级远超同生态其他项目（NanoBot 54 PR、CoPaw 50 PR、Hermes 50 PR），是与其余项目差一到两个数量级的核心节点。
- **技术路线差异**：OpenClaw 显式构建了**多通道（Telegram/WhatsApp/Signal/iOS/Android/Linux 桌面）+ 多代理 + SQLite 状态库 + managed updater** 的完整栈，问题面也最广；其独有痛点（WAL 校验、`state-migrated-no-rollback`、inode 替换致 B-tree 损坏）源于"自带更新器 + 本地状态库"的重工程化取舍，而 CoPaw、NanoBot 等更偏应用层。
- **生态参照中心**：ZeroClaw 提供 `zeroclaw migrate openclaw` 迁移命令（虽存在作用域缺陷 #13172），PicoClaw 下游 fork 同步上游重构——OpenClaw 已成为其他项目对接/迁移的基准，其配置与架构决定外溢影响。
- **社区规模的双刃**：体量大意味着反馈充分（体验类小问题报告后当日即有 PR），但也意味着升级事务与状态库可靠性的任何缺陷都会放大为高赞 P0 议题（#197083 42 评论、#207162 26 评论）。

## 4. 共同关注的技术方向

1. **升级 / 迁移可靠性**：OpenClaw（#197083 WAL 校验、#215330 SQLite 超时、#205202 legacy session 迁移）、NanoBot（v0.5.0 三项回归）、Hermes（v1.0.0 豁免 e2e）、CoPaw（#9061 转录库膨胀 30 倍阻断升级）、ZeroClaw（#13172 迁移数据归属错误）。诉求统一为"**升级可回滚、迁移不丢数据**"。
2. **会话隔离与上下文正确性**：NanoBot #7084（跨会话上下文泄漏）、NanoClaw #4653（`platformMessageId` 缺失）、OpenClaw #194024（父会话未恢复）。多房间/多租户部署下的隔离语义成为硬需求。
3. **配置即契约（死配置/静默回退）**：ZeroClaw #10781 + #12396（配置键无运行时读取者）、#13108（未识别 `runtime.kind` 改为报错）、NanoBot #6878（默认收紧工作区）、Hermes #148812（config 不可读即放行禁用技能）。用户要求"失败即安全、无效即报错"。
4. **内存 / 资源随规模劣化**：NanoBot #7062（transcript 全量物化）、Hermes #156339（空闲 1.2 核）+ #163457（多 profile 全量重读）、CoPaw #9061（库膨胀 30 倍）。
5. **渠道适配一致性**：OpenClaw Telegram/Signal 消息丢失、NanoBot QQ/NapCat 与 MCP、CoPaw QQ 静默丢消息、NanoClaw Signal/iMessage 送达不可靠——多渠道是共同战场，行为一致性与可观测性为共性短板。
6. **权限安全默认值**：NanoBot PR #5405（技能仅手动调用）、#6878、Hermes #166760（agent 身份隔离）、ZeroClaw #11823（heredoc 绕过沙箱）、OpenClaw #187264（调用方级调度需安全审查）。

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent | CoPaw | ZeroClaw | NanoBot | NanoClaw / LobsterAI | PicoClaw |
|---|---|---|---|---|---|---|---|
| 功能侧重 | 全栈多通道个人助手 | 平台化多 profile/插件/嵌入钩子 | 多渠道中文场景 + 供应商目录 | Rust 工程化 + 安全策略/SOP | Desktop + WebUI + MCP | 消息渠道适配 | 轻量 + Docker/Cron |
| 目标用户 | 广谱个人用户 | 平台集成者/嵌入式开发者 | 重度中文个人用户/Windows | 企业部署/运维 | 企业内工具、多渠道 | 单渠道可靠性优先 | 部署轻量化 |
| 架构特征 | 自研更新器 + SQLite 状态库 | profile 生命周期 + 插件 catalog | beta 快速迭代 + 前端 | Rust crate 分层 + lint 收口 | Python SDK 双路径统一 | 渠道本地后端 | 上游大规模重构（agent 循环拆分） |
| 差异化信号 | 生态参照中心 | 平台化嵌入（#136880） | CJK/渠道本地化 | 安全模型 RFC（#12422） | AI Issue 治理规范形成 | 供应链镜像刷新 | 下游同步成本 |

## 6. 社区热度与成熟度分层

- **快速迭代 / 高吞吐层**：OpenClaw、NanoBot、Hermes、CoPaw、ZeroClaw。共同特征是日更百级事件流、密集 PR 合并，但**回归与新缺陷同速涌出**，典型如 CoPaw beta 系列"关一条开一条"、NanoBot v0.5.0 三项回归无 fix PR。
- **质量巩固层**：LobsterAI（14/14 PR 全关、零待合并，远程与子代理稳定性加固）、NanoClaw（修复类 PR 为主但缺合并动作）。以偿技术债、加固一致性为核心，新增能力少。
- **清理 / 静默层**：PicoClaw（积压清理日，平均滞留 7–10 个月批量关闭）、5 个零活动项目。需警惕 PicoClaw 汇总型 PR 关闭可能掩盖子 PR 未落地。
- **成熟度警示**：高热度 ≠ 高成熟。Hermes v1.0.0 在 e2e 红灯下发布、同日 canary 9 job 失败（#163973，46 评论），是"版本语义与验证缺口"的典型风险样本。

## 7. 值得关注的趋势信号

1. **"升级工程"成为独立竞争力**：多项目 P0 集中在更新器事务语义、迁移、回滚。对开发者的启示：**状态库 schema 演进 + 原子回滚 + 可观测迁移**应作为一级架构能力，而非发布后补丁。
2. **多租户/多 profile 是默认部署形态**：Hermes 多 profile 线性放大开销、NanoBot 跨会话泄漏，说明单机多 agent 已是常态，**隔离与资源核算需前置设计**。
3. **配置治理从"能配"到"可验证"**：死配置、静默回退、无文档键被反复点名，趋势是**配置即契约 + 失败显式化 + 错误可解释**。
4. **AI 参与贡献流的规范化正在形成**：NanoBot #7062 作者主动声明 AI 代提交、PicoClaw #2363 标注 "mostly AI-generated, human verified"、LobsterAI #3345 用户用插件调用内置接口触发风控。行业需要**AI 生成 Issue/PR 的披露与审阅政策**，以及**内置接口对自动化的调用边界**。
5. **安全沙箱"存在感不足"**：ZeroClaw 策略拒绝不说明命中规则、NanoBot 技能权限收紧——安全能力正从"有"转向"可解释、可运营"。
6. **生态互操作与迁移链路萌芽**：`migrate openclaw`、下游 fork 同步上游约 1095 提交，暗示未来可能出现**跨项目配置/记忆/技能的迁移标准**，对开发者意味着接口设计需考虑可迁移性。

**对决策者的行动建议**：优先将资源投向升级回滚、状态库一致性与多租户隔离三项"底座"；对高吞吐项目建立"回归先行"的补丁节奏；对 AI 辅助贡献与第三方自动化调用尽早出台明确政策，以降低合规与信任风险。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目日报 · 2026-12-09

## 1. 今日速览

项目今日维持高强度迭代：24 小时内 54 条 PR 更新（47 条合并/关闭，7 条待合并），Issues 12 条更新（8 条关闭、4 条活跃），但无新版本发布。合并内容以 WebUI 体验修复、渠道消息 ID 归一化、配置安全默认值为主，多为小颗粒度收尾。值得警惕的是 v0.5.0 升级后集中出现三类问题：跨会话上下文泄漏（#7084）、MCP 工具不调用（#7077）、跨提供方 reasoning_content 兼容失败（#7019），均仍处于 OPEN。整体活跃度高，但稳定性信号偏负面，建议下一补丁版本优先处理 v0.5.0 回归。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日合并/关闭的重要 PR：

- **#7096 fix(bus): 子代理创建前归一化入站消息 ID** — 关闭 #7053。解决 NapCat 与 cron 任务保存整数 message_id 导致子代理无法重载的问题，是渠道健壮性链条上的最后一块拼图。[link](https://github.com/HKUDS/nanobot/pull/7096)
- **#7098 fix(agent): 保留推理预算与最终工具发现结果** — 修复 Claude 手动 thinking 预算下 `xhigh`/`max` 反而不如 `high` 的配置回归。[link](https://github.com/HKUDS/nanobot/pull/7098)
- **#6832 fix(chat): 保留粘贴附件的行内引用** — 修复多文件粘贴后文件名从指令中丢失的问题（#6827）。[link](https://github.com/HKUDS/nanobot/pull/6832)
- **#6878 fix(config): 新 profile 默认限制在工作区** — 新 Desktop/独立 profile 不再默认 Full Access，改为工作区受限，属安全默认值收紧。[link](https://github.com/HKUDS/nanobot/pull/6878)
- **#6836 fix(update): 保护应用自带的捆绑运行时** — 避免更新破坏 macOS 签名与 Windows 安装器私有环境。[link](https://github.com/HKUDS/nanobot/pull/6836)
- **WebUI 细节批次**：#7101 内置渠道图标、#7090 中文输入法回车误发送、#6887 未配置模型时发送键禁用、#6909 工作区选择器显示主机位置、#7097 QR 扫码测试稳定性。[#7101](https://github.com/HKUDS/nanobot/pull/7101) [#7090](https://github.com/HKUDS/nanobot/pull/7090)
- **#6789 refactor(sdk): 统一直调与流式执行路径** — 降低 Python SDK 双路径维护成本。[link](https://github.com/HKUDS/nanobot/pull/6789)

推进评估：今日吞吐主要来自积压 PR 的集中清理（多条 PR 创建于 11 月下旬至 12 月初），净新增能力有限；合并重心在 WebUI 与配置安全，未见针对 v0.5.0 核心回归的修复落地。

## 4. 社区热点

- **#7084 [OPEN] v0.5.0 起房间/渠道/会话间显著上下文泄漏**（6 条评论，今日仍在更新）— 用户从 0.4.2 升级后，一个渠道的回复会携带其他会话的主题与决策。这是对多租户/多房间部署最敏感的问题，诉求是会话隔离的可验证性，而非单点修补。[link](https://github.com/HKUDS/nanobot/issues/7084)
- **#7062 [CLOSED] 长会话加载时物化整段 transcript，RSS 随历史规模增长**（9 条评论，今日讨论最热）— 由 AI 助手代为提交并主动披露，讨论集中在 RSS 随历史而非缓存数增长的内存模型缺陷；已关闭，但摘要未体现修复方式，建议补一条变更说明。[link](https://github.com/HKUDS/nanobot/issues/7062)
- **#7077 [OPEN] 内部 MCP Server 工具在 0.5.0 中不被调用**（3 条评论）— 企业内工具集成场景直接受阻。[link](https://github.com/HKUDS/nanobot/issues/7077)
- **PR #5405 [OPEN] skills 支持仅手动调用**（2026-08-16 创建，今日仍更新）— 涉及部署、发布等有副作用技能需要显式用户触发，长期挂起但持续受关注。[link](https://github.com/HKUDS/nanobot/pull/5405)
- **PR #7102 [OPEN][Draft] WebUI Reasoning Shell 改为 Git-History 轨迹视图** — 含多语言与完整测试，标注 Draft 待视觉打磨。[link](https://github.com/HKUDS/nanobot/pull/7102)

## 5. Bug 与稳定性

按严重程度排列：

| 严重度 | 问题 | 状态 | Fix PR |
|---|---|---|---|
| 高 | **#7084 跨会话上下文泄漏**（v0.5.0 回归），多房间部署下存在信息混淆风险 | OPEN | 无 |
| 高 | **#7077 内部 MCP 工具在 0.5.0 不被调用**，企业工具链中断 | OPEN | 无 |
| 中 | **#7019 Groq 拒绝含其他提供方 reasoning_content 的历史**，fallback_models 与 `/model` 切换场景失败 | OPEN | 无 |
| 中 | **#7100 网关重启后 Dream 与 Heartbeat 丢失运行历史/最后状态**，而普通定时任务不受影响 | OPEN | 无 |
| 中 | #7053 整数 message_id 破坏子代理重载 | CLOSED（今日） | #7096 已合并 |
| 低 | #7079 流式输出中 reasoning 晚于答案文本到达 | CLOSED | — |
| 低 | #6652 QQ 渠道约 2MB 以上附件随机上传失败（botpy 默认 5s 超时、无重试） | CLOSED | — |
| 低 | #7073 Windows 服务账户下安装锁 PermissionError | CLOSED | — |

要点：v0.5.0 的三个高/中问题（#7084、#7077、#7019）均无关联 fix PR，构成本轮升级的主要稳定性缺口。已关闭项中 #7062、#6652 摘要未披露修复细节，建议在 release 说明中补充。

## 6. 功能请求与路线图信号

- **WebUI 展示渠道来源会话**（#7082，已关闭）— 请求 `GET /api/sessions` 返回非 websocket 命名空间会话，用于排查渠道消息处理过程；需求明确且实现面小，具备进入下一版本的条件。[link](https://github.com/HKUDS/nanobot/issues/7082)
- **exec 默认等待时间可配置**（#7058，已关闭）— 围绕 #6385 引入的 1000ms yield 行为，用户希望调整默认值。[link](https://github.com/HKUDS/nanobot/issues/7058)
- **附件上传前弹窗预览**（#7099，已关闭）— WebUI 队列中图片不可点击查看。[link](https://github.com/HKUDS/nanobot/issues/7099)
- **技能仅手动调用模式**（PR #5405，OPEN）— 与"有副作用技能需显式授权"的安全方向一致，与 #6878 收紧默认权限的取向相呼应，是较可能被纳入的路线图候选，但已挂起近四个月，需维护者表态。[link](https://github.com/HKUDS/nanobot/pull/5405)
- **推理过程可视化重构**（PR #7102，Draft）— 若合入将显著改变 WebUI 的调试体验。[link](https://github.com/HKUDS/nanobot/pull/7102)

## 7. 用户反馈摘要

- **升级体验不佳**：多条 v0.5.0 相关 Issue 均以"从 0.4.2 升级后"开头，用户对回归的容忍度正在下降；#7084 描述"会话感觉在互相记忆"，反映出对隔离语义的信任受损。
- **企业/内部集成是主战场**：MCP 内部工具（#7077）、Groq 作为 fallback（#7019）、Windows 服务部署（#7073）、NapCat/QQ 渠道（#7053、#6652）——真实使用集中在多渠道、多提供方、生产化部署场景。
- **WebUI 中文用户反馈活跃**：#7090 输入法回车误发送、#7082 渠道会话不可见，均为中文用户提出，说明中文输入法与渠道运维是高频痛点；相关修复已当日合并。
- **AI 提交 Issue 的规范在形成**：#7062 作者主动声明"由 AI 助手代运营者提交"并给出关闭选项，社区对此类报告的接受度尚未明确，建议维护者给出明确政策。
- **对 AI 自动化的期待与戒备并存**：Dream/Heartbeat 这类自主调度功能被实际使用（#7100），但其状态持久性尚不可靠。

## 8. 待处理积压

- **PR #5405（OPEN，2026-08-16 创建，约 4 个月）** — skills 仅手动调用，涉及安全语义，长期未决。[link](https://github.com/HKUDS/nanobot/pull/5405)
- **#7019（OPEN，2026-12-06）** — Groq 与 reasoning_content 兼容问题已跨 3 天未获 fix PR，影响多提供方回退链路。[link](https://github.com/HKUDS/nanobot/issues/7019)
- **#7077、#7084（OPEN，2026-12-08）** — v0.5.0 两大回归尚无修复方案，建议维护者明确优先级与预计修复版本。
- **#7100（OPEN，今日新建）** — 自主任务状态持久化缺陷，尚无评论，需尽早确认复现路径。
- **PR #7102（Draft）** — 体积较大的 WebUI 重构，需评审资源投入，建议明确其与 v0.5.x 修复的关系，避免并行拖慢回归处理。

---

*数据来源：HKUDS/nanobot GitHub Issues 与 Pull Requests（2026-12-08 至 2026-12-09）。PR 评论数在数据源中未提供，热点排序以 Issue 评论数与更新时间为依据。*

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目日报 — 2026-12-09

## 今日速览

项目今日进入 v1.0.0「Olympus Release」正式发布节点，同时推送了对应 canary 构建，版本节奏明显加快。过去 24 小时 Issues 更新 50 条（新开/活跃 47、关闭 3），PR 更新 50 条（待合并 38、已合并/关闭 12），开发吞吐维持高位。但 canary 发布本身以 9 个 job 失败收场（#163973），叠加 v1.0.0 发布说明中明确豁免了 e2e 测试，说明 1.0 交付存在已知的验证缺口。整体活跃度高，稳定性需重点关注。

## 版本发布

**v1.0.0 — The Olympus Release**（正式版）
- **重要提示（发布方自述）**：本版本以豁免测试方式发布，`Full CI pipeline / Python tests / e2e` 为红；发布说明称产品路径已验证，并给出三项归因：核心 Gemini e2e 期望的 provider 已迁移至 google plugin（在 #166103 中移除）；meta-ai 目录刷新存在一次性出网抖动（#166114）；Windows x64 应用内更新成功性相关项。**迁移/使用前建议自行核验相关路径。**
- 发布内容中未提供破坏性变更与迁移步骤的明确说明，数据源中无法进一步确认。

**canary.20261209T065445Z-v1.0.0**（金丝雀）
- 于 2026-12-09T06:54:52Z 启动的构建以 **failure** 结束，**9 个 job 为红**，已由机器人自动生成 Issue 跟踪：#163973。
- 该 canary 与正式版同日出现，提示 1.0 线仍在修复收尾中。

## 项目进展

今日合并/关闭的 PR 主要集中于**配置与 profile 生命周期**这一长期战役（跟踪 Issue #155595）：

- **[CLOSED] fix(profiles)：克隆 profile 的登录警告改为指明其保留的凭据** — #166747。修正了克隆场景下警告文案错误指向默认 profile 登录的问题。
- **[CLOSED] fix(profiles)：`profile show` 与 alias 正确标识未完成的删除** — #166746。此前列表显示"delete incomplete"但 `show`/`alias` 仍报 profile 不存在，现已统一。
- **[CLOSED] refactor(config)：启动与路由 profile 共用同一 .env 解析模块（CFG-06）** — #166437，修复 #166432。解决 `.env` 变量引用（如 `${MY_TOKEN}`、`${MISSING:-fallback}`）解析不一致问题，属配置正确性改进。
- **[CLOSED] fix(cli/gateway)：`--provider` 不带 `-m` 时使用所选 provider 的默认模型（salvage #143072）** — #161736，P1。修复了 provider 被静默忽略、回退到 profile 默认模型的行为，与 Issue #150748 所述问题直接对应。

**推进程度评估**：4 个关闭 PR 均属"正确性与一致性"类修复，未引入新功能面；profile/配置战役按跟踪清单逐步落地，属于稳步收敛而非跃迁。

## 社区热点

1. **#163973 — Canary 发布红灯（9 个 job）** — 评论 **46** 条，今日最高。机器人自动重写的跟踪 Issue，讨论密度反映 canary 健康度是当前团队核心关注点。链接：https://github.com/NousResearch/hermes-agent/issues/163973
2. **#155595 — Profile 创建与生命周期跟踪** — 评论 **25** 条。集中了 provisioning、Honcho 清理、克隆安全等剩余工作，是理解 profile 战役全貌的入口。链接：https://github.com/NousResearch/hermes-agent/issues/155595
3. **#127942 — MCP `lazy: true` 从未生效** — 评论 **13** 条。SDK 默认 `ttlMs=0` 导致 schema 缓存立即过期，stdio server 仍在每次启动时被 eager 拉起，违背懒加载设计初衷。诉求：真正的按需连接。链接：https://github.com/NousResearch/hermes-agent/issues/127942
4. **#102811 — Skills prompt 强制过度加载技能（RFC）** — 评论 **11** 条。`prompt_builder.py` 中"即使部分相关也必须加载"的指令被指引发过度技能加载，涉及 token 成本与行为可预期性，带 `needs-decision` 标签。链接：https://github.com/NousResearch/hermes-agent/issues/102811
5. **#143313 — Python 3.14 下 `pip install -e .` 不可解** — 评论 **11** 条。`Pillow==13.0.0` 与 browser-harness 的 `pillow==12.3.0` 条件钉版本互相冲突。链接：https://github.com/NousResearch/hermes-agent/issues/143313

**背后诉求**：讨论集中在"资源消耗与行为可控性"（lazy MCP、技能加载、gateway 空闲 CPU）与"安装可复现性"两条主线。

## Bug 与稳定性

**P1 / 发布级**
- **Canary 构建 9 job 红灯** — #163973（OPEN，机器人跟踪）。链接：https://github.com/NousResearch/hermes-agent/issues/163973
- **`--provider` 被忽略** — #150748（OPEN，P2 标签但已有 P1 修复 PR #161736 关闭）。今日已修复，可关注是否随版本落地。链接：https://github.com/NousResearch/hermes-agent/issues/150748

**P2 严重**
- **Gateway 空闲烧 ~0.5–1.2 核** — #156339。6 核主机、12 个 profile home，四个休眠轮询器按 profile 数量缩放做文件/SQLite 工作。**无 fix PR**。链接：https://github.com/NousResearch/hermes-agent/issues/156339
- **Desktop 每次启动清空捆绑 tools-Python 的 site-packages** — #138689。第三方插件依赖静默丢失。**无 fix PR**。链接：https://github.com/NousResearch/hermes-agent/issues/138689
- **会话冻结配置 scope 不匹配后无法继续发消息，且 `/model` 无法重建** — #140290。**无 fix PR**。链接：https://github.com/NousResearch/hermes-agent/issues/140290
- **Desktop 切换到长会话阻塞数秒才首绘，随运行时长劣化** — #127684。**无 fix PR**。链接：https://github.com/NousResearch/hermes-agent/issues/127684
- **Desktop Kanban 跨 profile 指派返回 403 profile_scope_mismatch** — #146237。**无 fix PR**。链接：https://github.com/NousResearch/hermes-agent/issues/146237
- **config.yaml 不可读时所有被禁用技能被重新启用** — #148812（`_load_raw_config` 返回 `{}`）。**无 fix PR**。链接：https://github.com/NousResearch/hermes-agent/issues/148812
- **Python 3.14 安装冲突** — #143313（上游原因，`cause/upstream`）。**无 fix PR**。链接：https://github.com/NousResearch/hermes-agent/issues/143313

**P3 / 性能与体验**
- **Prompt cache 对 DirectSDK `process://` 路由无过期估算** — #163323。链接：https://github.com/NousResearch/hermes-agent/issues/163323
- **`default-plugins.settled` 只匹配单一 profile 目录副本，其余 profile 每次启动全量重读** — #163457（`cause/fallout`，v0.23.5 之后出现）。链接：https://github.com/NousResearch/hermes-agent/issues/163457
- **后台空闲压缩后，下一轮又触发一次同步空闲压缩** — #161519。链接：https://github.com/NousResearch/hermes-agent/issues/161519
- **Cron fire-claim 竞争中落败不应记为失败执行** — #100946。链接：https://github.com/NousResearch/hermes-agent/issues/100946

**已有修复待评审（Desktop）**
- **reduced-motion 误开启全局 `transition: all`（标签切换提速 3–5 倍）** — PR #146392（OPEN）。链接：https://github.com/NousResearch/hermes-agent/pull/146392
- **设备请求与设置保持各 agent 自身身份** — PR #166760（OPEN，security）。链接：https://github.com/NousResearch/hermes-agent/pull/166760

## 功能请求与路线图信号

- **带宿主管控策略的嵌入钩子（#136880）** — 用户 Silas 在 worker 进程中嵌入 Hermes，需要自有审批、沙箱与支出上限；已在用 `pre_tool_call`、`transform_tool_result` 等钩子，希望扩展。属平台化诉求，P3 `needs-decision`。链接：https://github.com/NousResearch/hermes-agent/issues/136880
- **账号感知与批量分诊（PR #165747）** — 监视账号变更、批量分诊、在每日预算内唤醒 agent。直接针对"MCP Events 每事件一次完整 agent run 会烧穿预算"的痛点，已 `ci-reviewed`，是较可能进入后续版本的候选。链接：https://github.com/NousResearch/hermes-agent/pull/165747
- **长读专用读连接池（PR #166703）** — 每 profile 8 读连接耗尽时第 9 次读会落到单写连接上冻结活跃聊天，新增 `open_long_read` 旁路读。属 #166139 Step 4A。链接：https://github.com/NousResearch/hermes-agent/pull/166703
- **Slack 斜杠命令命名空间前缀（PR #66163）** — 解决同工作区多 gateway 应用命令冲突（`/model`、`/new`、`/help` 撞名），`needs-decision`。链接：https://github.com/NousResearch/hermes-agent/pull/66163
- **Profile 间会话拖拽（#73778，已 CLOSED）** — 桌面侧栏拖动会话到既有 Project 的请求今日关闭。链接：https://github.com/NousResearch/hermes-agent/issues/73778
- **Plugin catalog 扩容** — Taskade 插件（PR #166711，作者为插件仓库维护者并已披露）、mapa-agentes 编排地图（PR #164984）。链接：https://github.com/NousResearch/hermes-agent/pull/166711 、https://github.com/NousResearch/hermes-agent/pull/164984

## 用户反馈摘要

- **资源占用是最大不满点**：Gateway 空闲 1.21 核（#156339）、Desktop 长会话切换卡顿随运行时长劣化（#127684）、多 profile 每次启动全量重读目录（#163457）——用户在同一台机器上跑多 profile 的场景已相当普遍，当前架构按 profile 数量线性放大开销。
- **安装体验脆弱**：Python 3.14 下依赖钉版本互斥（#143313），且 **Desktop 每次启动清空捆绑 Python 的 site-packages**（#138689），导致第三方插件依赖"静默消失"，属于信任损耗型问题。
- **配置解析的隐性失败**：config.yaml 一旦不可读，所有被禁用技能被重新启用（#148812）；`.env` 变量引用解析不一致（已由 #166437 修复）——用户期待"失败即安全"而非"失败即放行"。
- **桌面端交互细节**：`clarify` 选择卡在默认 90 秒超时后关闭，而真实使用中用户常离开数分钟（#155718）；SSH 远程 gateway 下 agent 只显示 profile id 与生成光球、不显示名称与头像（#163026，相关 PR #92836 仍 OPEN）。
- **本地化不完整**：多个 PR（#166759、#166761、#166762）在修主题描述、卸载指引、消息标签在切换语言后仍显示英文。
- **正向信号**：社区持续提交 RFC 级改进（#102811 技能加载策略、#136880 嵌入钩子）与显式披露来源的插件 PR，说明开发者生态参与意愿较强。

## 待处理积压

- **PR #66163（Slack 命名空间前缀）** — 创建于 **2026-07-17**，近 5 个月未决，`needs-decision`。多应用同工作区冲突是明确痛点。链接：https://github.com/NousResearch/hermes-agent/pull/66163
- **PR #92836（远程 profile 头像 presence）** — 创建于 **2026-08-23**，与今日仍活跃的 #163026 是同一问题链，建议一并裁决。链接：https://github.com/NousResearch/hermes-agent/pull/92836
- **Issue #102811（Skills prompt 过度加载 RFC）** — 创建于 **2026-09-04**，11 条评论后仍 `needs-decision`，涉及每次会话的 token 成本，影响面广。链接：https://github.com/NousResearch/hermes-agent/issues/102811
- **Issue #100946（Cron 竞争落败记为失败）** — 创建于 **2026-09-02**，P2 `sweeper:risk-automation`，会污染执行统计与告警。链接：https://github.com/NousResearch/hermes-agent/issues/100946
- **Issue #127942（MCP `lazy` 失效）** — 创建于 **2026-09-29**，13 条评论，同时影响启动开销与 MCP 设计承诺，建议在 1.0 后续版本优先定位。链接：https://github.com/NousResearch/hermes-agent/issues/127942
- **Issue #136880（嵌入钩子扩展）** — 创建于 **2026-10-12**，关系第三方平台集成方向，`needs-decision`。链接：https://github.com/NousResearch/hermes-agent/issues/136880

**健康度小结**：吞吐与社区参与度健康，但 v1.0.0 在豁免 e2e 的情况下发布、且同日 canary 9 job 红灯，是当前最需向用户透明沟通的风险点；建议维护者优先给 #163973 与 #156339/#138689 两项高影响稳定性问题排出明确处理计划。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报（2026-12-09）

## 1. 今日速览

过去24小时项目**零 Issue 活动、零新版本**，但 PR 队列出现集中清理：9 条 PR 全部关闭，无待合并项。关停的 9 条中，5 条为 `xuwei-xy` 于 2026-03-14 创建的批量合并型 PR（跨多个历史 PR 汇总修复），2 条为渠道/构建类修复（WebSocket 鉴权、UPX 压缩），1 条为下游分支大规模同步（nuestraai/magicform 合入 ~1095 个上游提交），1 条为合并 PR #1428/#1422/#1417。整体看，今日属于**积压清理日**而非功能推进日：关闭动作集中，但无新讨论、无新发布，Issue 通道完全静默，社区互动指标极低。

## 2. 版本发布

今日无新版本发布，省略。

## 3. 项目进展

今日关闭的 PR 多为此前长期滞留的历史条目（最早创建于 2026-02，多数创建于 2026-03）。

- **PR #2810** [CLOSED] Sync with upstream/main (1095 commits) + forward-port magicform customizations（nuestraai）
  链接: sipeed/picoclaw PR #2810
  下游 fork（magicform）将上游 ~1095 个提交合入，并把自身 6 个定制提交前向移植到上游重构后的目录结构（agent 循环拆分为 `agent_*.go`、工具重新组织）。该 PR 的关闭若已合并，意味**外部下游已适配上游的大规模架构重构**，是项目结构演进的一个旁证信号。
- **PR #1551 / #1546 / #1543 / #1558 / #1555 / #1559** [CLOSED]（xuwei-xy）
  均为“merge PR #xxxx #xxxx...”批量汇总型 PR，分别汇总 #1428/#1422/#1417、#1480/#1479/#1478/#1473/#1467、#1520/#1519/#1518/#1515/#1517、#1344/#1342/#1341/#1331、#1390/#1389/#1383/#1381、#1327/#1319/#1318/#1313。其中 #1543 摘要明确了子 PR 主题：Launcher dockerfile、配置文档、Cron 服务、Cron 命令、Steering spec。**观察点**：此类“打包合并”PR 大量堆积约 9 个月后被集中关闭，说明此前的汇总合并流程未能有效落地，需关注其子 PR 是否被单独合入，否则相关修复可能实际未进入主线。
- **PR #2363** [CLOSED] [type: bug, domain: channel] Fix WebSocket authentication and standardize header casing（nglmercer）
  链接: sipeed/picoclaw PR #2363
  修复 WebSocket 鉴权并统一 header 大小写，自述为“大部分由 AI 生成、人工验证/修改”。
- **PR #257** [CLOSED] build: temporary disable UPX compression（imguoguo）
  链接: sipeed/picoclaw PR #257
  UPX 压缩导致内存占用翻倍，暂行禁用，等待更优方案。

整体推进量：以关闭条数计为 9 条，但其中 6 条为汇总型容器 PR，**实际独立修复/功能的净增量难以从关闭动作中直接确认**，建议维护者核对子 PR 落地情况。

## 4. 社区热点

今日 **Issues 与 PR 的评论数均未提供（标注 undefined），全部 👍 为 0**，无实质社区讨论热度。相对而言，以下两条在“覆盖范围”上最值得关注：

- PR #2810（上游 1095 提交同步）：链接 sipeed/picoclaw PR #2810 —— 反映下游部署方对上游重构节奏的跟进压力。
- PR #1543（汇总 5 个子 PR，涉及 Launcher/Docker、配置文档、Cron 服务与命令、Steering spec）：链接 sipeed/picoclaw PR #1543 —— 聚集了运维与调度方向的多个诉求。

**诉求分析**：从可读摘要看，社区侧的关注点集中在 ①上游频繁重构带来的下游同步成本，②部署与配置体验（Dockerfile、配置文档），③定时任务（Cron）能力，④渠道层鉴权稳定性。但今日无用户评论数据，无法进一步推断真实声音。

## 5. Bug 与稳定性

按严重程度排列（依据 PR 标题与摘要自述，非外部验证）：

1. **中高 — WebSocket 鉴权缺陷**（domain: channel）
   PR #2363 修复 WebSocket 鉴权并统一 header 大小写。鉴权类问题通常影响所有接入该渠道的用户；已有 fix PR（已关闭，若已合入则风险解除，否则需确认）。
   链接: sipeed/picoclaw PR #2363
2. **中 — 构建产物内存占用翻倍**
   PR #257 指出 UPX 压缩使内存消耗翻倍，通过临时禁用规避。属于性能回归规避而非根因修复，**遗留问题**：更优压缩方案仍待解决。
   链接: sipeed/picoclaw PR #257

今日无新报告的 Issue，无崩溃/回归的新增记录。

## 6. 功能请求与路线图信号

今日无新 Issue，无法从用户侧获取新需求。仅从已关闭 PR 的摘要可提取潜在路线图线索：

- **Cron 服务与 Cron 命令**（见 PR #1543 子项 #1518、#1515）：定时任务能力，契合个人 AI 助手的主动触发场景，属高价值方向。链接: sipeed/picoclaw PR #1543
- **Launcher Dockerfile + 配置文档**（子项 #1520、#1519）：降低部署门槛。链接: sipeed/picoclaw PR #1543
- **Steering spec**（子项 #1517）：可能涉及 Agent 行为引导/规范，具体内容摘要未展开，暂无法判断是否进入下一版本。链接: sipeed/picoclaw PR #1543

判断：以上均为历史 PR 的子项，且其容器 PR 今日才关闭，**是否纳入下一版本无法从现有数据确认**，需维护者核对各子 PR 状态。

## 7. 用户反馈摘要

本次数据中 **Issues 数量为 0，PR 评论数为 undefined**，无用户评论可供提炼。唯一可视为“用户侧声音”的是贡献者自述：

- 下游使用者（nuestraai）明确表达了跟随上游大规模重构（agent 循环拆分、工具重组）的迁移成本（PR #2810）。
- 构建侧反馈 UPX 压缩带来的内存代价不可接受（PR #257）。
- PR #2363 标注为“mostly AI-generated, human verified”，反映当前贡献流中 AI 辅助编码已成常态。

无满意度/不满意度的定量数据。

## 8. 待处理积压

- **待合并 PR 为 0**，Issue 通道为空，短期内无显性积压。
- **需关注的隐性积压**：
  1. PR #257 遗留的“更优 UPX 替代方案”尚未见后续 PR，建议立项跟踪。链接: sipeed/picoclaw PR #257
  2. PR #1543/#1546/#1551/#1555/#1558/#1559 所汇总的约 27 个子 PR（#1313–#1520 区间）若未单独合入，其修复与功能可能仍处于未落地状态，建议逐一核验。链接: sipeed/picoclaw PR #1543
  3. PR #2810 的合并结果（是否已进入 main）需确认，以判断上游重构的下游兼容性。链接: sipeed/picoclaw PR #2810
- 另需注意多条 PR 创建于 2026-02 至 2026-05，**平均滞留约 7–10 个月**才被关闭，生命周期管理效率偏低，建议优化 PR 评审与合并节奏。

---

**健康度小结**：今日数据呈“静默 + 清理”特征——Issue 通道零活动、社区互动指标缺失，活跃度评估为**低**；积极面是 PR 队列清空至 0 待合并，历史积压得到一次性处理；风险面是汇总型 PR 的关闭可能掩盖子 PR 未落地的问题，且无新版本与新讨论支撑项目动能。建议后续日报关注 Issue 通道恢复情况及上述三项隐性积压的核验结果。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目日报 · 2026-12-09

> 数据来源：github.com/qwibitai/nanoclaw 当日 GitHub 快照。PR 链接中标注为 `nanocoai/nanoclaw`，沿用原始数据。

---

## 1. 今日速览

- **Issue 侧完全静默**：过去 24 小时 Issues 新开、活跃、关闭均为 0，用户侧无新反馈流入。
- **PR 侧维持中量节奏**：11 条 PR 有更新，其中 7 条待合并、4 条已关闭，无合并动作记录。
- **无新版本发布**，Release 区为空。
- **今日主要活动集中在修复类 PR**：Signal 适配器、iMessage 本地后端、会话上下文、权限与路由器等多处修复推进，其中 4 条由同一作者提交的修复已于 12-08 关闭。
- **活跃度评估：中低**。项目处于修复与维护状态，社区参与度偏弱（Issues 为零、PR 评论数据缺失），健康度尚可但外部互动不足。

---

## 2. 版本发布

今日无新版本发布，省略。

---

## 3. 项目进展

今日无合并动作，但 4 条 PR 已关闭（CLOSED）：

| PR | 内容 | 状态 |
|---|---|---|
| [#4652](nanocoai/nanoclaw PR #4652) fix(permissions) | 名称提示拦截器在无提示匹配时跳过用户 upsert，避免对每条入站消息都执行 `extractAndUpsertUser` | 已关闭 |
| [#4653](nanocoai/nanoclaw PR #4653) fix(cross-session-context) | 为实时同源回显补上 `platformMessageId` 标记，与 backfill 路径对齐 | 已关闭 |
| [#4654](nanocoai/nanoclaw PR #4654) feat(router) | 新增 restrict-only 的按接线启用闸门，为 per-wiring 限流、循环计数提供扩展点 | 已关闭 |
| [#4655](nanocoai/nanoclaw PR #4655) fix(router) | 在非唤醒路径下静默丢弃被拒的管理员斜杠命令 | 已关闭 |

**解读**：这 4 条均与路由/权限/上下文的边缘路径相关，方向是从「多路径行为不一致」走向统一。由于是关闭而非合并，无法确认是否已进入主干，需维护者说明关闭原因（合入替代 PR、方案调整或放弃）。

---

## 4. 社区热点

今日 **Issues 评论、👍 数据均无记录**（PR 字段为 `undefined`），不存在可量化的讨论热点。可关注的相对焦点：

- [#3837](nanocoai/nanoclaw PR #3837) Signal 适配器综合修复（seefood）——由两条陈旧 PR 合并而来，创建于 2026-09-16，更新于今日，属**超长生命周期 PR**。
- [#3838](nanocoai/nanoclaw PR #3838) `/add-signal` 文档与排障同步更新（seefood）——与 #3837 配套。

**背后诉求**：频道适配层（Signal、iMessage）的附件处理、DM 路由、出站队列长期存在不一致行为，贡献者不得不多次重提补丁。这提示维护者的审阅吞吐是当前瓶颈，而非缺少修复方案。

---

## 5. Bug 与稳定性

按影响程度排序（均以 PR 描述为依据，无独立 Issue 报告）：

1. **【高】iMessage 本地后端消息不可靠送达** — [#4648](nanocoai/nanoclaw PR #4648)：部分联系人消息收不到，或本应为 iMessage 却降级为 SMS。**已有 fix PR**（待合并）。
2. **【中】Signal 附件与 DM 路由缺陷** — [#3837](nanocoai/nanoclaw PR #3837)：各类附件需统一落盘并走同一挂载入站路径。**已有 fix PR**（待合并，创建逾 3 个月）。
3. **【中】跨会话上下文缺少 `platformMessageId`** — [#4653](nanocoai/nanoclaw PR #4653)：实时回显行无法让唤醒上下文提供方判断会话已持有哪些平台消息。**fix PR 已关闭**，落地状态待确认。
4. **【低】权限拦截器冗余写入** — [#4652](nanocoai/nanoclaw PR #4652)：每条入站消息均触发用户 upsert，属性能与一致性隐患。**fix PR 已关闭**。
5. **【低】非唤醒路径管理员命令处理不静默** — [#4655](nanocoai/nanoclaw PR #4655)。**fix PR 已关闭**。

---

## 6. 功能请求与路线图信号

- **Linear Agents API 模式** — [#4650](nanocoai/nanoclaw PR #4650)：通过 `LINEAR_MODE=agent-sessions` 让 Linear 频道走 Agents API，使 OAuth 应用可被 @ 提及或指派，而非逐条评论应答。设计为 opt-in，破坏性风险低，**具备纳入下一版本的可行性**。
- **按接线路由策略扩展点** — [#4654](nanocoai/nanoclaw PR #4654)：为 per-agent 限流、hop 计数等提供干净扩展位。虽已关闭，但其需求（`slack-a2a-rooms` 中的宿主侧限流）真实存在，可能以其他形式回归。
- **硬化镜像持续刷新** — [#4651](nanocoai/nanoclaw PR #4651)、[#4656](nanocoai/nanoclaw PR #4656)、[#4657](nanocoai/nanoclaw PR #4657)：bot 自动将 `v2026.11.0` 指向新的 hardened 镜像 SHA，属常规供应链维护，不构成功能变更。

---

## 7. 用户反馈摘要

今日 **无 Issue，故无用户评论可提炼**。可从 PR 描述间接推断的真实痛点：

- **消息送达不可靠**是最直接的用户体感问题（#4648：消息不到、iMessage 降级为 SMS）。
- **多平台适配一致性**：Signal 的附件、DM 路由、出站队列需一次性收敛（#3837），说明用户在不同频道获得的行为不一致。
- **平台 ID 语义混乱**：`/add-signal` 文档中 DM 的 `platform_id`（owner Note to Self、第三方）表述需修正（#3838），反映配置体验存在歧义。
- 满意度/不满意的显式表达：无数据。

---

## 8. 待处理积压

| 项目 | 积压时长 | 说明 |
|---|---|---|
| [#3837](nanocoai/nanoclaw PR #3837) Signal 综合修复 | 创建 2026-09-16，约 12 周 | 高价值、覆盖面广，长期待合并 |
| [#3838](nanocoai/nanoclaw PR #3838) `/add-signal` 文档修复 | 创建 2026-09-16，约 12 周 | 与 #3837 配套，宜同批处理 |
| [#4648](nanocoai/nanoclaw PR #4648) iMessage 本地后端 | 创建 2026-12-07 | 影响用户可达性，优先级应高 |
| [#4650](nanocoai/nanoclaw PR #4650) Linear Agents API | 创建 2026-12-08 | 新功能，等待审阅 |
| [#4651](nanocoai/nanoclaw PR #4651)、[#4656](nanocoai/nanoclaw PR #4656)、[#4657](nanocoai/nanoclaw PR #4657) 镜像刷新 | 12-08 至 12-09 | 多条镜像刷新 PR 并存，建议合并为单一批次以减少噪声 |

**维护者关注建议**：优先清理 #3837/#3838 这对逾 3 个月的积压（作者已在描述中主动合并陈旧 PR，显示配合意愿）；同时明确 4 条已关闭修复 PR 的最终去向，避免贡献者重复提交。

---

*说明：本日报严格基于所给快照生成。PR 评论区数量、反应数为空，故「社区热点」与「用户反馈」两节无法给出量化结论；#3837/#3838 等链接中的仓库路径沿用原始数据。*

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

# LobsterAI 项目动态日报
**日期：2026-12-09**

---

## 1. 今日速览

今日项目处于**高强度合并、低社区互动**的开发节奏：24 小时内 14 个 PR 全部关闭/合并，无待合并积压，但仅 1 条新增 Issue，社区讨论热度偏低。合并内容高度集中于 `remote`（远程同步）、`cowork`（会话协作）与 `dsh`（DSH 引擎）三大模块的稳定性与性能加固，显示维护团队正集中偿还前期功能落地的技术债。账号风控问题首次以用户申诉形式暴露（#3345），提示内置接口的使用边界需在产品侧明确。整体看，**代码侧健康度良好、交付密度高，但社区活跃度与反馈闭环仍需关注**。

---

## 2. 版本发布

无新版本发布。

---

## 3. 项目进展

今日 14 个 PR 全部为已合并/关闭状态，无待合并项，交付密度显著。按主题归纳：

**远程同步（remote）加固 —— 今日主线**
- #3338 `feat(remote)`: 新增 WebSocket 连接诊断（白名单化的 `RemoteSocketStage`、关闭原因与诊断码）及 agent-only 批量同步，提升远程链路可观测性。
- #3346 `fix(remote,ownership)`: 新增 `legacyRunEvidence.ts` 分类持久化的 `gatewayRun:<sessionId>` 绑定，处理历史 reconciling runs，并加固同步/预览生命周期。
- #3340 `fix(remote,cowork)`: 新增 `RemoteOwnershipClaimProbe`，将归属声明能力探测与本地云同步解耦。
- #3347 `perf(remote)`: 限制 MCP 重连次数并复用 projection worker，降低重连风暴风险。
- #3339 `fix(remote)`: 修复下一轮对话中链接的演示文稿同步问题。

**会话与子代理生命周期（dsh / cowork）**
- #3349 `fix(dsh,remote)`: 保护活跃子代理父级不被 `session-reaper` 回收，多深度遍历祖先链，并结算停滞轮次。
- #3343 `fix(dsh,cowork)`: 提取 DSH 轮次失败格式化与 `llm/retry` 传输事件解析，加固失败/重连处理与插件面板分类。
- #3342 `perf(dsh)`: 关闭未使用的 workspace-changes 并让出远程扫描。
- #3344 `fix(cowork,remote)`: 追踪 `completedBilled` / `unbilledFailed` 修正计费准确性，刷新远程设置横幅。
- #3350 `fix(cowork,media,remote)`: fork 会话 UX、标题保留、媒体引用归一化与侧边聊天提升。
- #3341 `fix(cowork)`: 自动滚动重挂前要求向下滚动位移，修复触控板微小上滑误触发。

**交互与准入**
- #3348 `fix(im)`: 仅对符合条件的请求提供会话审批。
- #3337 / #3336：常规分支合并（无摘要）。

**整体推进度**：远程同步从「可用」向「可观测、可恢复、计费准确」迈进一层；子代理与 fork 会话的生命周期治理明显成熟。属**质量巩固型推进**，而非新能力扩张。

---

## 4. 社区热点

今日社区互动极低，唯一有讨论的条目为：

- **Issue #3345 [OPEN] 账号被禁用，申请解封** — 1 条评论
  链接: netease-youdao/LobsterAI Issue #3345
  诉求：用户通过 DSH 签到插件调用内置模型接口自动签到，被风控判定禁用账号，请求解封并已做本地整改。反映两类潜在诉求：① 内置模型接口的自动化调用边界不清晰；② 风控触发后缺少自助申诉/解封的产品化通道。今日 PR 无直接关联此问题。

其余 14 个 PR 均无评论与点赞数据，公共讨论热度不足以形成「热点」。

---

## 5. Bug 与稳定性

按信息来源区分：

**今日合并的修复类 PR（已在代码侧修复）**
- 严重（会话/远程数据一致性）：#3349 子代理父级被误回收、停滞轮次未结算；#3346 历史 reconciling runs 分类错误；#3344 计费快照陈旧与轮次用量对账。均已合并。
- 中等（连接与传输）：#3343 DSH 轮次失败持久化与重连追踪；#3347 MCP 重连无上限；#3339 演示文稿跨轮同步。均已合并。
- 轻微（UX）：#3341 自动滚动误重挂；#3350 fork 标题冲突与媒体引用。均已合并。

**今日新报告问题**
- #3345 账号被禁用（用户侧使用与风控冲突）。**无对应 fix PR**，属运营/风控策略问题而非代码缺陷，建议转由账号团队处理。

未发现今日新报告的崩溃或回归问题。

---

## 6. 功能请求与路线图信号

今日无明确的功能请求型 Issue。从合并 PR 可推断下一版本的潜在方向：

- **远程链路可观测性**：#3338 新增的 WebSocket 诊断体系若在后续版本中暴露为用户可见的诊断入口，可能成为正式功能。
- **归属与批量同步**：#3338 的 agent-only 批量同步 + #3340/#3346 的归属探测，暗示「多 agent / 多设备远程协作」是持续投入的主线。
- **计费透明度**：#3344 的 `completedBilled`/`unbilledFailed` 追踪可能演进为面向用户的用量明细。

以上均为从代码推断，**尚无用户需求直接驱动**，纳入下一版本的确定性需结合后续 Issue 验证。

---

## 7. 用户反馈摘要

- **痛点**：唯一用户反馈来自 #3345——内置模型接口被 DSH 签到插件调用后触发风控，导致账号禁用，且用户表示「无法进入应用」，说明**封禁后的错误提示与恢复路径不友好**（欢迎页登录跳转直接报错）。
- **使用场景**：个人用户借助插件对内置模型接口做自动签到，属轻量自动化诉求；用户强调「无恶意、未商业化、未对外提供服务」，反映其对该行为合规边界缺乏认知。
- **满意度**：今日无正面反馈数据可提炼。
- **建议关注点**：产品文档中应明确内置模型接口对第三方插件自动化调用的限制，并在风控命中时提供可操作的申诉入口。

---

## 8. 待处理积压

- **Issue #3345**：今日新建、尚 OPEN，评论区仅 1 条，需确认是否已由账号/运营团队接手。虽非代码问题，但影响用户可用性，建议设立标准响应 SLA。
  链接: netease-youdao/LobsterAI Issue #3345
- PR 侧无积压（待合并为 0），#3337/#3336 等无摘要 PR 建议补充说明以便追溯。
- 数据中未提供长期未响应的历史 Issue/PR，无法据此评估存量积压，建议维护者导出「超过 30 天未更新」清单另行核查。

---

> **健康度小结**：代码交付侧表现优秀（14/14 PR 关闭、零待合并），远程与子代理稳定性显著加固；社区侧活跃度偏低，反馈闭环与风控申诉流程是当前最薄弱环节。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目日报 · 2026-12-09

> 数据来源：github.com/agentscope-ai/CoPaw 当日 Issue / PR 快照。注：Issue 链接原文标注为 `agentscope-ai/QwenPaw`，PR 标注为 `agentscope-ai/QwenPaw`；下文链接沿用所提供数据中的原始标注。

## 1. 今日速览

过去 24 小时项目保持高活跃：23 条 Issue 更新中 14 条关闭、9 条新开/活跃，50 条 PR 更新中 17 条已合并或关闭、33 条待合并，维护与提交两端都很繁忙。今日无新版本发布，工作重心集中在 2.3.1-beta 系列引入的回归修复（会话历史存储膨胀、历史游标分页、UI 跳动）与渠道（QQ）稳定性。已关闭 Issue 中有多条属于"有明确根因、有对应 PR"的收敛型问题，说明修复闭环效率尚可。但同一批 beta 版本仍持续暴露新缺陷，且部分修复 PR 体量达 XXL、长时间未合并，提示版本稳定性与评审吞吐仍是当前主要风险。

## 2. 版本发布

无新版本发布（过去 24 小时 Releases 数量为 0）。

## 3. 项目进展

今日合并/关闭的 PR 覆盖测试、MCP 工具命名、供应商目录与前端容错四条线：

- **#9161** fix(providers): 为智谱 GLM-5.3/5.4 及旧版 coding-plan 分片补充内置上下文窗口，避免回落到 128k 默认值 —— 直接影响模型配置正确性。[链接](https://github.com/agentscope-ai/QwenPaw/pull/9161)
- **#8992** fix(mcp): 对重名暴露的 MCP/driver 工具做消歧，修复后注册工具被静默覆盖、调用命中错误实现的问题（对应 Issue #8981）。[链接](https://github.com/agentscope-ai/QwenPaw/pull/8992)
- **#9068** test(plugins): 放宽 Windows 下 legacy 插件生命周期探针的子进程超时（对应 Issue #8993）。[链接](https://github.com/agentscope-ai/QwenPaw/pull/9068)
- **#9131** fix(ci): 处理 Nightly 203 回归。[链接](https://github.com/agentscope-ai/QwenPaw/pull/9131)
- **#9166** fix(console): 访问已删除/不存在的会话 URL 时恢复为新任务，修复侧边栏"新任务"事件无响应。[链接](https://github.com/agentscope-ai/QwenPaw/pull/9166)

整体看，今日推进以**缺陷收敛与工程健康**为主，没有新功能落地；MCP 工具命名与模型目录两项属于对用户可感知的正确性改进。

## 4. 社区热点

- **#7850 驱动卡策略丢失更新**（6 评论，OPEN，自 2026-09-18 起持续）—— `DriverManager.reload_driver()` 的读-改-写与并发策略写入竞争，属并发正确性类核心缺陷，讨论热度最高。[链接](https://github.com/agentscope-ai/QwenPaw/issues/7850)
- **#9061 转录存储膨胀约 30 倍**（4 评论，CLOSED）—— 升级 2.3.1-beta.2 后 203 MB 历史库变为 6.0 GB 分库，单一会话 5.7 GB。这是最直接的**升级阻断型**反馈，已关闭说明有处理结论。[链接](https://github.com/agentscope-ai/QwenPaw/issues/9061)
- **#8288 会话切换整页重渲染卡顿**（4 评论，CLOSED）—— 作者在后续更新中把"长冻结"归因为确定性产品缺陷，而非数据量问题。[链接](https://github.com/agentscope-ai/QwenPaw/issues/8288)
- **#8629 超大历史图片每次模型调用重发**（4 评论，CLOSED）—— 涉请求级媒体拒绝与误导性提示文案。[链接](https://github.com/agentscope-ai/QwenPaw/issues/8629)
- **#9160 Windows 版本检测逻辑**（3 评论，OPEN，当日新开）—— Windows 11 沿用 NT 10.0、需按 build ≥ 22000 判别。[链接](https://github.com/agentscope-ai/QwenPaw/issues/9160)

诉求分析：最活跃话题集中在**数据安全（历史不丢、库不膨胀）**与**桌面端交互流畅度**，而非新能力，反映用户群已进入长期重度使用阶段。

## 5. Bug 与稳定性

按严重程度排列：

**高（数据丢失 / 升级阻断）**
- #9061 转录存储膨胀约 30 倍，单会话 5.7 GB —— 已关闭。[链接](https://github.com/agentscope-ai/QwenPaw/issues/9061)
- #9156 收件箱更新在临时读取失败后可能覆盖既有历史 —— **OPEN，未见对应 fix PR**。[链接](https://github.com/agentscope-ai/QwenPaw/issues/9156)
- #7850 reload_driver 覆盖并发策略写入 —— **OPEN，长期未收敛**。[链接](https://github.com/agentscope-ai/QwenPaw/issues/7850)
- #9136 孤立轮次恢复失败后遗留转录 SQLite 连接 —— 已关闭。[链接](https://github.com/agentscope-ai/QwenPaw/issues/9136)

**中（功能失效 / 渠道不可用）**
- #9099 修改 agent.json 渠道配置后热重载失败（SOURCE_REVISION_MISMATCH / CHANNEL_DRAIN_TIMEOUT），需重启 —— OPEN；**已有 PR #9171** 尝试修复（放宽运行时 SHA 校验、限定渠道配置重载范围），但该 PR 为 size/XXL 且当日新开。[链接](https://github.com/agentscope-ai/QwenPaw/issues/9099) · [PR #9171](https://github.com/agentscope-ai/QwenPaw/pull/9171)
- #9098 渠道投递失败会取消整个 agent 回合（CHANNEL_NOT_CONNECTED / MEDIA_FILE_NOT_FOUND）—— 已关闭。[链接](https://github.com/agentscope-ai/QwenPaw/issues/9098)
- #9101 QQ 渠道在 require_mention=true 时静默丢弃全部群消息 —— 已关闭。[链接](https://github.com/agentscope-ai/QwenPaw/issues/9101)
- #8962 QQ 重连监督器在 websocket 清理报错后永久退出 —— 已关闭，最小修复在 PR #8963。[链接](https://github.com/agentscope-ai/QwenPaw/issues/8962)
- #8579 禁用 provider 后 agent 运行配置保留旧模型，渠道侧仅显示"Internal error" —— 已关闭。[链接](https://github.com/agentscope-ai/QwenPaw/issues/8579)
- #8981 MCP driver display_name 命名冲突导致工具被静默覆盖、告警不进主日志 —— 已关闭，PR #8992 已合并。[链接](https://github.com/agentscope-ai/QwenPaw/issues/8981)

**低（体验 / 边界）**
- #8288 会话切换长冻结；#9063 工具卡片行高跳动；#9169 折叠 reasoning 块后视图自跳（OPEN）；#9163 CJK 强调规范化改写围栏代码块内的 Python 字符串（OPEN）；#8696 工作区路径含 `#` 时附件无法解析；#9071 / #9060 历史游标 400 与前端无限重试（均已关闭）；#9160 操作系统版本检测（OPEN）。

小结：全部 23 条 Issue 中仅 9 条仍开放，且高严重度开放项（#9156、#7850）暂无明确 fix PR，是稳定性上的主要缺口。

## 6. 功能请求与路线图信号

今日数据以缺陷报告为主，未见成规模的新功能提案。可识别的方向性信号：

- **上下文窗口元数据标准化**：#8974（OPEN，size/S）为 OpenAI 兼容模型发现补充识别 `max_input_tokens`，与 #9161 的静态窗口目录形成互补，**较可能进入下一版供应商层**。[链接](https://github.com/agentscope-ai/QwenPaw/pull/8974)
- **渠道热重载自愈**：#8962 中作者明确指出完整自愈设计仅作为上游评估建议、本次只落最小修复，说明该方向仍在待评估队列。[链接](https://github.com/agentscope-ai/QwenPaw/issues/8962)
- **媒体请求级拒绝的处理策略**：#8629 暴露的重发与提示文案问题已关闭，但其"按请求裁剪而非丢弃"的语义是否固化为特性尚不明确。
- 其余待合并 PR（如 video_memory 分段上限、JSON 提取健壮性等系列）属于 creator 插件侧的小型加固，非路线图级能力。

## 7. 用户反馈摘要

- **升级风险敏感度高**：多位用户以「长期运行实例升级到 2.3.1-beta.2」为背景报障（#9061、#9071、#9060），关注点直接是磁盘占用与移动端会话加载失败，beta 验证的迁移路径是核心痛点。
- **Windows 桌面是主战场**：多条报告明确标注 Windows 桌面版及具体安装路径、build 号（#9098、#9099、#8696、#8993），跨平台细节（路径含 `#`、子进程超时、OS 版本判别）反复出问题。
- **渠道接入是真实使用场景**：QQ、飞书、钉钉、企微、微信被明确提及（#9101、#8962、#8579），用户期望渠道故障可降级、可自愈，而非静默丢消息或整轮取消。
- **错误信息不可用引发不满**：#8579 中飞书侧仅回「Internal error」、无降级；#8981 中覆盖告警不进主日志 —— 可观测性不足是被反复点名的体验短板。
- **界面稳定性影响观感**：#9063、#9169、#8288 集中反映滚动跳动、冻结等"看着难受"的问题，属高频日常摩擦。

## 8. 待处理积压

- **#7850**（2026-09-18 开，6 评论，OPEN）—— 近三个月未收敛的并发数据竞争，讨论最热。[链接](https://github.com/agentscope-ai/QwenPaw/issues/7850)
- **#8974**（2026-11-29 开，OPEN）预算上下文窗口字段识别，体量小、语义清晰，适合优先评审合并。[链接](https://github.com/agentscope-ai/QwenPaw/pull/8974)
- **passionworkeer 的系列小 PR**（#8933、#8932、#8911、#8909、#8905、#8917、#8915、#8907，均 2026-11-25/26 开，多数 size/XS–S）—— 已挂起约两周且全部 OPEN，涉及空值、JSON 指针 RFC 6901、结构化输出解析等基础健壮性，建议批量评审以减少积压。[#8907 示例](https://github.com/agentscope-ai/QwenPaw/pull/8907)
- **#9171**（size/XXL，OPEN）与 **#9156**、**#9163**、**#9160**、**#9169** 为当日新增开放项，其中 #9171 是解开 #9099 的关键路径，体量大需尽早分配评审资源。[链接](https://github.com/agentscope-ai/QwenPaw/pull/9171)

---
**健康度判断**：关闭/合并吞吐（14 Issue + 17 PR）高于新开量，积压净消化为正；但 beta 系列连续暴露高严重度回归、核心并发缺陷长期悬置、以及 8 个小型 PR 停滞两周，是当前最值得投入的三处改进点。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目日报 — 2026-12-09

## 1. 今日速览

项目今日保持高强度活跃：24 小时内 34 条 Issue 更新（22 条新开/活跃、12 条关闭）与 50 条 PR 更新（34 条待合并、16 条已合并/关闭），但**无新版本发布**。合并侧以配置清理（`runtime.kind = "cloudflare"` 退役）、插件子系统修复为主，主线仍在为下一版本做"减债"准备。Issue 侧最值得注意的是安全扫描器缺陷 #11823（shell 命令替换绕过）与迁移导入缺陷 #13172，两者均属数据/安全可信度范畴。RFC #12422（操作员托管的服务凭证作用域化使用）累计 19 条评论，为当前讨论最深的议题。整体健康度：活跃但积压较重，S2 级未修复缺陷仍在累积。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日关闭/合并的 PR 中，最有实质影响的是配置契约收紧：

- **PR #13108**（已关闭，对应 Issue #13107）：移除从未实现的 `runtime.kind = "cloudflare"`，并将未识别的 `runtime.kind` 从"静默回退 `native`"改为配置错误。标签含 `breaking-change`，会影响依赖静默回退行为的旧配置。
  https://github.com/zeroclaw-labs/zeroclaw/pull/13108
- **PR #13155**（已关闭）：在 `zeroclaw-memory` crate 内强制要求带回溯理由的 `#[expect]`，属于 lint 规则渐进收口。
  https://github.com/zeroclaw-labs/zeroclaw/pull/13155

同日关闭的相关 Issue：**#11358**（`plugin migrate` 未持包锁、可能与期间新建的目标目录合并）、**#11817**（`signature_mode = strict` 下 CLI 将未签名已安装插件误报为未安装）、**#13166/#13168/#13170**（SOP 审批超时被记为完成、paced 频道超时后仍处于 in-flight、`sop_workshop` 的 reject/quarantine 可覆盖已应用的提案）。这批关闭集中在插件与 SOP 子系统的边界行为，项目在"状态机与持久化一致性"方向向前推进了一步，但同日又有新的同类问题被打开（见第 5 节）。

**风险提示**：PR #12979 描述"每轮终止状态的写入被 `let _ =` 丢弃"，若成立，说明会话状态持久化存在系统性弱化，建议优先评审。
https://github.com/zeroclaw-labs/zeroclaw/pull/12979

## 4. 社区热点

| 条目 | 类型 | 评论 | 链接 |
|---|---|---|---|
| #12422 RFC: Scoped use of operator-managed service credentials | RFC / identity-access | 19 | https://github.com/zeroclaw-labs/zeroclaw/issues/12422 |
| #10781 移除或实现惰性的 context/history 配置键 | enhancement / docs / config | 7 | https://github.com/zeroclaw-labs/zeroclaw/issues/10781 |
| #9644 v0.9.1 退役 Lucid 记忆后端 | enhancement / memory / risk:high | 6 | https://github.com/zeroclaw-labs/zeroclaw/issues/9644 |
| #10976 WhatsApp Web 双向 @提及失效 | bug / channel | 5 | https://github.com/zeroclaw-labs/zeroclaw/issues/10976 |
| #7762 Cron 文档缺失、无法为 cron 任务指定模型 | enhancement / docs / cron | 5 | https://github.com/zeroclaw-labs/zeroclaw/issues/7762 |

**诉求分析**：#12422 触及核心安全模型——如何在不向 agent 暴露底层凭证的前提下授权其访问外部服务，属于平台级能力，讨论深度显著高于其他条目。#10781 与 #12396 指向同一根因（#8196 移除旧 history pruner 后残留死配置），反映出**配置模式与运行时读取路径脱节**的治理问题。#9644 提议退役 Lucid 后端（其在每次存取时额外运行外部组件），若落地属高风险变更但可降低运行时开销。#10976 与 #7762 属于渠道与文档可用性层面的长期欠账。

## 5. Bug 与稳定性

按严重程度排列：

**S2 — degraded behavior**
- **#11823** shell 扫描器跳过无引号定界符 heredoc 体内的命令替换（`split_unquoted_segments`, `crates/zeroclaw-config/src/policy.rs`）。属**沙箱策略绕过**，安全影响最需关注。未见对应 fix PR。
  https://github.com/zeroclaw-labs/zeroclaw/issues/11823
- **#13172** `zeroclaw migrate openclaw` 通过无作用域 memory handle 导入，全部数据归属别名 `default` 的 agent，用户实际 agent 读不到。**已有对应修复 PR #13183（待合并）**。
  https://github.com/zeroclaw-labs/zeroclaw/issues/13172 ｜ https://github.com/zeroclaw-labs/zeroclaw/pull/13183
- **#13119** 频道历史 breadcrumb 在首个历史行不再是 trim marker 后仍保持 `true`。未见 fix PR。
  https://github.com/zeroclaw-labs/zeroclaw/issues/13119
- **#9902**（priority:p1）`sop.max_concurrent_total` 默认 4 会静默覆盖每个 SOP 的 `max_concurrent`，文档中完全未记载，且容量拒绝错误信息不指出该键。未见 fix PR。
  https://github.com/zeroclaw-labs/zeroclaw/issues/9902

**S3 — minor / 已关闭**
- **#13168** reply pacing 开启时，通知发送超时后频道仍处于 in-flight —— 已关闭。
- **#13166** SOP 审批超时取消被上报为"已完成"的运行动作 —— 已关闭。
- **#13170** `sop_workshop` 的 reject/quarantine 可覆盖已应用的 SOP 提案 —— 已关闭。
- **#11358**、**#11817** 插件子系统问题 —— 已关闭（见第 3 节）。

**死配置类缺陷**：#12396 指出 `history_pruning.keep_recent`、`collapse_tool_results` 自 #8196 起无任何运行时读取者，与 #10781 互为佐证。
https://github.com/zeroclaw-labs/zeroclaw/issues/12396

## 6. 功能请求与路线图信号

- **#12422（RFC，19 评论）**：操作员托管服务凭证的作用域化使用。属安全模型变更，需 RFC 流程推进，短期内不太可能进下一版本。
- **#9644**：明确标注目标版本 **v0.9.1** 退役 Lucid 后端，配置迁移至 SQLite（其记忆已存于 SQLite）。这是本次数据中**唯一带明确版本锚点**的路线图信号，且已有高复杂度/高风险标签，建议提前准备迁移说明。
  https://github.com/zeroclaw-labs/zeroclaw/issues/9644
- **#7342**：Azure OpenAI 基于身份的认证（部分订阅策略禁止 API Key）。企业部署场景强需求，状态 `status:accepted`。
  https://github.com/zeroclaw-labs/zeroclaw/issues/7342
- **#12968**：会话选择器中为每个会话生成短主题标签，改善多会话可辨识度。
- **#11799**：shell 策略拒绝时应说明触发的具体规则，并支持操作员自定义提示语——与 #11823 同属 shell 策略可见性议题。
- **#6810**：面向用户的特性与支持矩阵（跨运行时、部署、渠道、工具）。

**已有对应 PR 的候选**：Discord 斜杠命令（#12771）、Discord `thread_mode`（#12762）、WhatsApp 出站 `mentionedJid`（#13185）、频道文本合入媒体 caption（#13121）、`/ws/chat` 支持 `ask_user` 与 `escalate_to_human`（#12886）。这组渠道类 PR 成熟度较高，是本周期最可能落地的功能批次。

## 7. 用户反馈摘要

- **配置承诺与实际行为不符**（#10781、#12396）：用户设置了 context 压缩 / 历史裁剪相关键，期望降低 token 消耗，但这些键在 v0.8.5 中无效果或名不副实。这是对"配置即契约"的信任损耗，且已存在两处独立报告。
- **迁移路径会丢数据可见性**（#13172）：从 OpenClaw 迁移的用户发现记忆写入了错误的 agent 作用域，属首次上手体验中的挫败点。
- **企业网络策略约束**（#7342）：Azure 订阅禁止 API Key 认证，用户无法使用该 provider。
- **安全沙箱的存在感不足**（#11799、#9902）：策略拒绝时不告知哪条规则命中、容量上限键既无文档也不在错误中出现，运维排查成本高。
- **文档缺位**（#7762、#6810）：Cron 文档在文档站完全缺失，且无法为 cron 任务指定模型；用户难以判断哪些渠道/运行时特性受支持。
- **渠道细节缺失**（#10976、#12968）：WhatsApp 提及双向失效、会话列表无法快速辨识会话主题。

## 8. 待处理积压

以下条目创建时间久、状态停滞，建议维护者优先分诊：

| 条目 | 创建 | 已挂起 | 备注 |
|---|---|---|---|
| #6810 特性与支持矩阵 | 2026-05-20 | 约 6.5 个月 | priority:p3, risk:low，低成本高收益，且被 #3839 引用为需求来源 |
| #7342 Azure OpenAI 身份认证 | 2026-06-07 | 约 6 个月 | status:accepted 但无 PR |
| #7762 Cron 文档与指定模型 | 2026-06-16 | 约 5.8 个月 | 标签含 `status:icebox`，已明确搁置 |
| #9644 退役 Lucid 后端 | 2026-08-01 | 约 4.3 个月 | risk:high，需为 v0.9.1 预留迁移窗口 |
| #9902 `sop.max_concurrent_total` 静默覆盖 | 2026-08-10 | 约 4 个月 | **priority:p1** 却无 fix PR，与其余 S2 缺陷同批 |
| #10781 惰性配置键 | 2026-09-11 | 约 3 个月 | 与 #12396 合并处理可一次性关闭两条 |
| #11823 heredoc 命令替换绕过 | 2026-10-17 | 约 1.8 个月 | 安全类，优先级应高于其陈旧时长 |

**PR 侧积压**：依赖类 PR **#11999**（actions-all 组 9 项升级，含 `github/codeql-action` 4.38.0 → 4.39.5、`Swatinem/rust-cache`）自 2026-10-23 起待合并，标签 `risk:high`，需人工评审后才能推进。另外 **#12083**（记忆整合输出在存储前按 Draft 2020-12 schema 校验）与 **#12369**（共享生成尝试预算）均为 `size:XL`、跨多 provider 的大改动，自 10 月底待合并至今，是当前待合并队列中体量最大的两项，合入节奏将直接影响下一版本范围。
https://github.com/zeroclaw-labs/zeroclaw/pull/11999 ｜ https://github.com/zeroclaw-labs/zeroclaw/pull/12083 ｜ https://github.com/zeroclaw-labs/zeroclaw/pull/12369

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*