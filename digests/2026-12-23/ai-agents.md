# OpenClaw 生态日报 2026-12-23

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-23 17:23 UTC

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

# OpenClaw 项目动态日报 · 2026-12-23

## 1. 今日速览

OpenClaw 今日处于**高度活跃但积压严重**的状态：过去 24 小时 Issues 更新 500 条（新开/活跃 418、关闭 82），PR 更新 500 条（待合并 324、合并/关闭 176），并发布 2 个版本。合并/关闭比为 176/500，待合并队列（324）远高于已处理数，说明维护侧吞吐压力明显。社区讨论集中在**选择性稳定性与性能**（Gateway 内存、提示缓存前缀、会话上下文读取）以及**安装/升级流程的破坏性风险**。多个 P1/P0 级 issue 仍处于 OPEN 状态，且大量条目被标记 `stale` 与 `clawsweeper:needs-maintainer-review`，反映积压的老化问题开始在活跃期被持续放大。

## 2. 版本发布

**共 2 个新版本**，但两处发布说明在提供的数据中均被截断，以下仅列出可见内容。

### v2026.12.21-beta.2
- **亮点（可见部分）**：
  - 失败升级回滚的会话保护：若升级失败并在导入旧会话后回滚，用户仍可在旧版本中读取这些会话，并在重试升级时保留它们（关联 #230341，致谢 @daniel-lxs 与 @RomneyDa）。
  - "Automatic update cleanup" 与 `openclaw update cleanup` 的行为调整（说明文本在数据中截断，无法确认具体保留/清理规则）。
- **破坏性变更 / 迁移注意事项**：数据未提供完整说明，无法判断。**建议维护者补全该 release note 的 cleanup 段落**，因为自动清理类变更直接影响用户磁盘与会话留存，属于高风险信息缺口。
- 链接：openclaw/openclaw Release v2026.12.21-beta.2

### v2026.12.18
- 官方标注为稳定的 12.18 正式线，附带**发布公告与 changelog 双格式文档**。
- 规模指标：**3,088 个 commit · 2,221 个 pull request · 210 位贡献者**。
- Release notes 与 changelog 内容一致，发布说明中提供指向 docs.openclaw.ai 的 release notes 链接。数据中未列出具体条目，无法评估破坏性变更。
- 链接：openclaw/openclaw Release v2026.12.18

**健康度提示**：12.18 以 210 位贡献者、2,221 个 PR 的体量落地，而 12.21-beta.2 的说明主体缺失，beta 线文档完整性弱于正式线。

## 3. 项目进展

今日合并/关闭合计数为 176 条 PR，但**数据的 PR 列表仅给出仍为 OPEN 的条目**，无法逐条确认今日实际落地内容。以下为状态已变为 CLOSED 的关键条目：

- **PR #189559（CLOSED）** `fix(plugins): valid community ClawHub installs report provenance-invalid` — 关闭 #164811，修复社区 ClawHub 插件被误报 `provenance-invalid` 的问题。注意该修复**未在数据中被标记为已合并**（有 "needs proof" 状态历史），相关 issue #164811 也已 CLOSED，修复最终以何种形式落地需二次确认。链接：openclaw/openclaw PR #189559
- **关联关闭的 Issue**：#185578（P1，Gateway 堆内存地板只升不降，约 25 MiB/h 增长直至 V8 上限）、#138260（P2，`openclaw doctor --json` 在 Windows 上 `runtime-tool-schemas` 自检失败）、#164811、#217125（OpenAI 模型发现误用 audio-only key 配置）、#229150（Antigravity 拒答时不检查备份模型）均转为 CLOSED。链接：Issue #185578 / #138260 / #164811 / #217125 / #229150

**整体推进评估**：项目同时推进了插件供应链校验、Doctor 自检、内存增长与模型回退四大类问题；其中 #185578 的关闭对长期稳定性意义最大（P1 级内存泄漏症状）。

## 4. 社区热点

按评论数排序的讨论焦点：

| Issue | 状态 | 评论 | 主题 |
|---|---|---|---|
| [#185111](openclaw/openclaw Issue #185111) | OPEN P1 | 37 | 大会话上下文读取先扫全量 transcript 再套模型上下文限制 |
| [#192547](openclaw/openclaw Issue #192547) | OPEN P2 | 36 | ARM64 受限主机上 Gateway 启动内存过高 |
| [#143017](openclaw/openclaw Issue #143017) | OPEN P2 | 29 | 持久会话前缀改写导致提示缓存失效（实测 21.3M cache-write tokens） |
| [#185578](openclaw/openclaw Issue #185578) | CLOSED P1 | 14 | Gateway 堆内存地板只升不降 |
| [#138260](openclaw/openclaw Issue #138260) | CLOSED P2 | 12 | Doctor 运行时 schema 自检失败 |

**诉求分析**：
- **超长会话的可扩展性**（#185111、#143017）是持续最久的热点。用户报告在 231,865 事件的 Telegram 会话上 `session context snapshot read` 反复耗时 19–25 秒；另一用户用生产流量（949 次 `POST /v1/messages` 抓包）量化出前缀缓存被五种路径改写，浪费 21.3M cache-write token。**诉求已是可量化的成本问题，而非体感抱怨**。
- **低资源主机与边缘部署**（#192547、#208245）：1 GiB 内存限制下 Gateway 能启动但在首个模型响应前 OOM；另有 CLI 实时会话内存地板与上限硬编码且忽略 swap。
- **讨论质量**：多条 issue 具备 `source-repro`、`clawsweeper:needs-live-repro` 等自动化标注，社区提供的复现证据较为扎实，但 P1 级 #185111 从 2026-10-26 至今仍 OPEN，**从证据到修复的转化链路明显滞后**。

PR 侧今日评论数据为 `undefined`（采集缺失），热点以 issue 为准。

## 5. Bug 与稳定性

### P0 / 发布阻断
- **Issue #229458 [OPEN, P0]** `[fw10] Onboarding`：全新安装时在 Google AI Ultra 浏览器登录步骤无法回退，按 Esc 直接取消整个 setup；取消后留下半成品配置，且重跑安装程序不会再提供 onboarding。标注 `impact:ux-release-blocker`。**无 fix PR 被关联**（`no-new-fix-pr`、待维护者评审、待产品决策）。这是今日最应优先处理的条目：新用户首次体验的致命路径。链接：Issue #229458

### P1
- **Issue #185111 [OPEN, P1]** 大会话上下文读取性能。有 `source-repro`，无 fix PR。链接：Issue #185111
- **Issue #185578 [CLOSED, P1]** Gateway 堆地板增长 ~25 MiB/h 至 V8 上限中止，已关闭（未注明落地方式）。链接：Issue #185578
- **PR #231261 [OPEN, P1]** `fix: stop extended-stable updates from recommending an install that breaks the Gateway` — 旧版本缺少 update 支持与数据库版本信息时，更新器反而建议用户手动安装该包，照做会破坏 Gateway。**今日最关键的修复型 PR**，直接对应升级安全。链接：PR #231261

### P2 崩溃/状态类（按影响排序）
- **Issue #203897 [OPEN, stale]** 运行中执行 `npm i -g openclaw@latest`，Gateway 检测到 `installation_replaced` 后在 npm 写完包树前重启，落在半写目录（`ERR_MODULE_NOT_FOUND` ×5，重启交接写入失败）。`impact:crash-loop`。链接：Issue #203897
- **Issue #192547 [OPEN]** ARM64 启动内存（36 评论，见热点）。链接：Issue #192547
- **Issue #208896 [OPEN]** 3 GB agent 数据库上，定时任务后 `database.domain.publish` 写锁持有 6–12 秒。链接：Issue #208896
- **Issue #215528 [OPEN, stale]** 回归：transcript worker 通道空闲 90 秒即退休，下一轮在模型调用前多花约 3.6 秒（`agent.startup` 到首个 provider 请求 3.9–4.2 秒）。链接：Issue #215528
- **Issue #216473 [OPEN, stale]** 同理，每轮都等待的两个 worker 池（workspace 文件系统与 prompt 准备）在 30–60 秒空闲后退休 sole worker。**已关联待合并 PR**（`linked-pr-open`）。链接：Issue #216473
- **Issue #231425 [OPEN, P2, PR]** `fix(gateway): keep queued messages when another restart prevents admission` — 流式回复期间排队的后续消息，可能因另一次重启而在运行前被取消，`impact:message-loss`。链接：PR #231425
- **Issue #231430 [OPEN, P2, PR]** Claude CLI 槽位全忙时，后台命令完成后会话收不到结果；释放槽位不会重启对话。`impact:message-loss`，**有 fix PR**。链接：PR #231430
- **Issue #215125 [OPEN, stale]** `exec` 工具派生的守护进程（`dbus-daemon --fork --session`）使会话永久显示 "Background work running"，且无法从 OpenClaw 停止。链接：Issue #215125
- **Issue #199411 [OPEN, stale]** Telegram 私聊中一轮已正常完成并经 `message` 工具投递，约 3 秒后仍弹出通用失败提示，且无原因日志。链接：Issue #199411
- **Issue #219491 [OPEN, stale]** PWA 详细通知在超时后反复降级为通用文案。链接：Issue #219491

### 已关闭的 P2（今日收敛）
#138260、#164811、#217125、#229150（Antigravity 拒答时不检查备份模型，导致空回复）。

**判定**：今日新报告的 Bug 中 **P0 一条、P1 一条，均无 fix PR**；性能/回归类 P2 大量带 `linked-pr-open`，说明修复在管道中但评审积压。

## 6. 功能请求与路线图信号

结合已有 PR 判断落地可能性：

**较可能进入下一版本（已有明确 PR 或标注 ready for maintainer look）**
- **CLI 状态卸载保留 CLI 本体**：#231336 与 #231338 两个 PR 同时关闭 #231315（`openclaw uninstall --state` 误删 CLI wrapper、私有 Node 与 npm 包）。#231338 标注 `proof: sufficient`、`ready for maintainer look`，且注明 #231336 为同一生产变更、回归覆盖不同。**这是今日最接近合并的修复之一**。链接：PR #231336 / PR #231338
- **Gateway 服务迁移到新 Node 的指引**：#230921，`proof: sufficient` + ready for maintainer look，解决 nvm 用户升级 Node 后仍收到警告的问题。链接：PR #230921
- **`/usage cost` 部分结果收敛**：#217078 对应 #217068，有界重试；`needs proof`，`merge-risk: message-delivery`。链接：PR #217078
- **`web_search` 输出预算可配置**：#222070，把 20,000 字符硬上限变为配置项（小上下文窗口用户受益最直接）。链接：PR #222070
- **切换模型/账号时保留推理偏好**：#231334（XL，`security-sensitive-changed`），对应 #197354 的重放推理丢失问题。链接：PR #231334

**有需求但仍在决策阶段**
- **`web_fetch` 接入 Tavily 凭据**：#230966，提供第二家抓取回退 provider（当前仅 Firecrawl）。标注 `waiting on author` 与兼容性风险。链接：PR #230966
- **MiniMax-M4 模型支持**：#211479，官方团队提交，1M 上下文、自适应思考五档；XL、兼容性风险、`needs proof`。链接：PR #211479
- **A2A 出站消息需回传对端答复**：#216628，当前只返回 task id，对端回复never回到发送会话——影响跨 Gateway 多 agent 协作，标记 `needs-product-decision` + `needs-security-review`。链接：Issue #216628
- **浏览器接管请求工作流**：#202488，agent 遇登录/CAPTCHA/2FA 时在会话内请求人工接管并在释放后恢复。链接：Issue #202488
- **owner 委派权限在多轮后保留**：#216517，用户指出 agent 的后续 follow-up 轮次丢失 owner 委派授权，导致项目型长任务卡死。链接：Issue #216517
- **记忆检索近期性衰减可配置**：#216343，当前 30 天半衰期硬编码且基于文件名衰减。链接：Issue #216343
- **超时归因可辨识**：#215404，本地 OpenAI 兼容模型约 5 分钟后失败时无法区分是自身首事件/空闲截止、传输超时还是中继报错。链接：Issue #215404
- **owner 审批窗口延长至 30 分钟**：#231340（PR 已存在），当前 2 分钟对真人操作过短。链接：PR #231340

**信号**：路线图重心明显偏向**运维可靠性（升级/卸载/Node 迁移）与多模型/多 provider 兼容**，而非新交互能力；#216517 与 #216628 揭示了"多轮项目型 agent"这一使用模式与当前 turn-based 授权模型的冲突，值得产品层关注。

## 7. 用户反馈摘要

**真实痛点（按出现频次）**
1. **升级是最脆弱的环节**：运行中 `npm i -g` 导致半写包树崩溃（#203897）；extended-stable 更新器推荐会破坏 Gateway 的安装（#231261）；失败回滚后的会话留存需专门修复（12.21-beta.2 亮点）；`--state` 卸载误删 CLI（#231315）。**用户对"更新会不会把我弄坏"的担忧高于对功能缺失的担忧**。
2. **长会话与低成本部署被双重挤压**：231,865 事件的 Telegram 会话 19–25 秒快照读取；1 GiB cgroup、无 swap、单核 ARM64 下启动即 OOM；提示缓存被五种路径改写。
3. **静默失败与不可诊断最伤信任**：无原因的通用失败提示（#199411）、无日志的原因缺失、`process` 用人类可读 slug 查会话得到误导性 "no longer tracked / Gateway restarts" 错误（#205410）、超时归因不明（#215404）、`mcp logout` 后无法重新授权（#217620，CLI "could not be started"、Control UI "unexpected"）。
4. **产品化体验细节**：iPad/iPhone 上插件看板固定高度砍掉卡片且底部四分之一留空、标题栏写着无意义的 "Plugin"（#231112）；Android 把 Active Memory 临时助手显示为 "New chat"（#231319）；图像缩放提示以纯文本混入助手回复（#217604）。

**满意/正面信号**
- 12.18 版本以 210 位贡献者、3,088 commits 的规模落地，说明贡献者生态健康、迭代仍在加速。
- 多个 issue 由用户自行抓包、给出可复现环境（Node 24.22.1 / v26.12.1、具体内存参数、具体版本 commit），社区具备较强的自证复现能力，对维护者是高质量的输入。

**不满意信号**
- 大量 OPEN issue 被标 `stale` 且 `needs-maintainer-review`：用户提供了足够证据却等不到评审，长期会抑制后续高质量报告意愿。#185111（P1）自 10 月起 37 条评论仍 OPEN 是最典型的例证。
- 同一问题被多个用户从不同角度重复提出（#216473 与 #215528 都是 worker 池空闲退休导致每轮启动延迟），说明缺少统一的性能治理项。

## 8. 待处理积压

**最需优先关注（严重度 × 停留时长）**
- **Issue #229458 [P0, OPEN]** Onboarding 不可回退 + 取消后不再提供引导，2026-12-21 创建，`impact:ux-release-blocker`，**无 fix PR**，卡在维护者评审与产品决策。链接：Issue #229458
- **Issue #185111 [P1, OPEN]** 大会话上下文读取性能，2026-10-26 创建（**58 天**），37 评论，`source-repro` 但 `no-new-fix-pr`。链接：Issue #185111
- **Issue #143017 [P2, OPEN]** 提示缓存前缀改写，2026-09-09 创建（**105 天**），29 评论，量化到 21.3M cache-write token。最老的高热度性能债。链接：Issue #143017
- **Issue #192547 [P2, OPEN]** ARM64 启动内存，2026-11-04 创建，36 评论，已注明 11 月 30 日的 ARM64 复现环境（Node 24.22.1、1 CPU、无 swap、1 GiB cgroup），缺 fix PR。链接：Issue #192547
- **Issue #203897 [OPEN, stale]** npm 全局升级与 Gateway 重启竞态，2026-11-23 创建，结论明确（半写包树）但无 fix PR。链接：Issue #203897

**带 fix PR 但停滞待评审（可以低成本收割）**
- #197354 / #231334（推理偏好保留）、#216473（worker 池退休）、#205410（process slug 查找）、#228194（worktree 恢复指引被截断）、#231359（上箭头历史消息在刷新期间失效）、#228194 等均标 `linked-pr-open` 或已有对应 PR，缺的是评审而不是代码。链接：PR #231334 / Issue #216473 / Issue #205410 / PR #228194 / PR #231359
- **PR #231112 [waiting on author]** 插件看板填满会话仪表盘，等待作者回应。链接：PR #231112
- **PR #230966 [waiting on author]** Tavily 抓取回退，等待作者回应 + 兼容性评估。链接：PR #230966
- **PR #211479 [stale, needs proof]** MiniMax-M4，自 2026-12-03 起停滞，XL 规模与兼容性风险是评审门槛。链接：PR #211479
- **PR #189559 [CLOSED, needs proof]** 修复未确认落地，建议维护者核对 #164811 的最终修复形态。链接：PR #189559

**结构性提醒**
- 待合并 PR 324 条 vs 今日合入/关闭 176 条，若按此速率净增约 148 条/日，评审带宽已成为项目最主要的瓶颈；同时 `clawsweeper:no-new-fix-pr` 在 P1/P2 issue 中普遍出现，建议对 `source-repro` 已完备的条目设优先分诊队列。
- 自动化标记体系（`issue-rating`、`impact:*`、`clawsweeper:*`）已相当成熟，但评分与实际行动的解耦是当前最大落差——例如 diamond lobster 级条目仍长期 OPEN。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比分析
**采样日：2026-12-23｜覆盖 12 个项目**

---

## 1. 生态全景

生态已明显分化为三个阶层：**头部（OpenClaw、Hermes Agent、ZeroClaw、CoPaw）** 日均 PR 更新 48–500 条、单人级讨论动辄 30+ 评论；**中部（NanoBot、NanoClaw、LobsterAI）** 以 10–39 条 PR、明确功能主线稳步迭代；**尾部（PicoClaw、NullClaw、Moltis、ZeptoClaw、IronClaw、TinyClaw）** 处于零 PR、单作者推送或长期静默。值得注意的是，头部项目的共同瓶颈已从"有没有功能"转为**"评审带宽"**——OpenClaw（324 待合并）、Hermes（46/50 待合并）、ZeroClaw（45/50）三者均呈现"提交远快于合并"的形态。与此同时，尾部项目出现了维护者缺位信号：PicoClaw 社区已自建持续维护的 fork，ZeptoClaw/Moltis 仅有维护者单向推送、外部参与近乎为零。生态的重心正从"个人助手交互"迁移到**运维可靠性、供应链安全与成本可控性**这三类工程议题。

---

## 2. 各项目活跃度对比

| 项目 | Issue 更新（新开/活跃·关闭） | PR 更新（待合并·已合并/关闭） | Release | 健康度评估 |
|---|---|---|---|---|
| **OpenClaw** | 500（418·82） | 500（324·176） | **2**（v2026.12.18 正式 / 12.21-beta.2） | 高度活跃但**积压严重**；净增 ~148 PR/日，评审带宽为最大瓶颈；P0 发布阻断项无 fix PR |
| **Hermes Agent** | 50（46·4） | 50（46·4） | 无 | 高强度开发但**合并吞吐低（4/50）**；4 条 `ci-reviewed` 压缩类 PR 待合；2 个月老 RFC 悬置 |
| **ZeroClaw** | 25（23·2） | 50（45·5） | 无 | 中等偏上；吞吐充足但 `risk:high` 开放项占比高；依赖顾问 3 天由 3→9 条 |
| **CoPaw** | 22（16·6） | 48（30·18） | 无 | **良好**；多项硬故障当日闭环，关单比接近 1:3 |
| **LobsterAI** | 2（2·0） | 12（0·12） | 无 | **良好但社区冷**；12 PR 全部合并、0 积压；底层变更（IPC/DSH）尚无版本承载 |
| **NanoClaw** | 4（4·0） | 39（31·8） | **1**（v2026.12.0-beta.1） | 中等偏活跃；beta 已发但**升级路径被 package.json 冲突阻断**；贡献者集中度高 |
| **NanoBot** | 8（6·2） | 10（2·8） | 无 | **健康**；当日止血级修复（全模型 400）、CI 解锁；安全类 issue 静默关闭待复核 |
| **NullClaw** | 0 | 2（1·1） | 无 | 低活跃、稳步收尾；免 Key 搜索后端合并（滞留 7 周），沙箱旁路修复待审 |
| **Moltis** | 0 | 3（0·3） | 无 | 低活跃；3 PR 全出自同一作者，**外部协作度为 0**；安全 scope 加固落地 |
| **ZeptoClaw** | 1（1·0） | 0 | 无 | **偏低，维护者响应静默**；唯一动态为厂商接入提案（13 天仅 1 评论） |
| **PicoClaw** | 2（2·0） | **0（0·0）** | 无 | **风险信号**；代码侧完全静止，社区已发"active fork"维护公告（悬置 ~2.5 个月） |
| **IronClaw / TinyClaw** | — | — | — | **过去 24 小时无活动** |

---

## 3. OpenClaw 在生态中的定位

**规模断层**：OpenClaw 单日 issue 更新 500 条，是第二名 Hermes（50）的 10 倍、中部项目（NanoClaw 39、CoPaw 48）的 10–12 倍，尾部项目则为 0–2 条。v2026.12.18 以 **3,088 commits / 2,221 PR / 210 贡献者**落地，是本次采样中唯一具备"多人协作、跨版本规模化发布"证据的项目；其余项目均未给出同量级的发布规模指标。

**优势**
- 贡献者生态健康：210 位贡献者、正式线具备双格式发布文档（release notes + changelog），而 12.21-beta.2 的说明主体已被截断，**正式线文档完整性优于 beta 线**，是项目成熟度的直接证据。
- 自动化治理体系最成熟：`issue-rating`、`impact:*`、`clawsweeper:*`、`source-repro` 等标注已成体系，社区复现证据（抓包 949 次 `POST /v1/messages`、量化 21.3M cache-write token、具体 Node 版本与 cgroup 参数）质量显著高于同类。

**劣势与差异**
- **积压是其独有形态**：324 待合并 vs 176 已处理，日净增约 148 条；同一问题被多个用户从不同角度重复提出（#216473 与 #215528 均为 worker 池空闲退休），说明缺乏统一的性能治理项。其他头部项目（Hermes 46、ZeroClaw 45）虽同样饱和，但绝对量级不在同一数量级。
- **技术路线差异**：OpenClaw 的问题密度集中于**平台级运行时**（Gateway 进程模型、V8 堆内存地板、session context snapshot、提示缓存前缀、Doctor 自检、update cleanup），说明其定位更接近"可长期运行的本地 Agent 运行时/平台"；而 Hermes 侧重上下文压缩与技能供应链、CoPaw 侧重 Hub↔runtime 混版与插件边界、ZeroClaw 侧重 RPC 与协议边界重构——三者均在各自子系统层面深化，OpenClaw 的广度最高但深度被评审批量稀释。
- **最典型的落差**：P1 级 #185111（大会话上下文读取）自 2026-10-26 起 37 评论仍 OPEN；#143017 提示缓存前缀改写已存 105 天。**评分体系与实际行动的解耦，是 OpenClaw 与其他项目最本质的差别**——其他项目多为"没有机制"，OpenClaw 是"机制成熟但没有带宽"。

---

## 4. 共同关注的技术方向

**① 升级 / 迁移路径是最脆弱的环节（跨 5 项目）**
- OpenClaw：运行中 `npm i -g` 落在半写包树崩溃（#203897）；extended-stable 更新器推荐破坏 Gateway 的安装（#231261，今日最关键的修复型 PR）；`--state` 卸载误删 CLI（#231315）
- NanoClaw：v2026.11.0 → main 停在 `phase: conflict`（#4731，beta 推广的最大单点阻塞）；仓库跟踪 lock 文件导致 `/update-nanoclaw` 拒跑（#4666 已有 PR）
- NanoBot：CI 严格类型检查死锁（#7558 已解）
- Hermes：Desktop 设备命令取消时因网关配置不可读无法终止（#175285 已收口）
- CoPaw：单条孤儿数据库行导致整个工作区无法启动（#9215，PR #9450 待合）

**共同诉求**：升级必须是可回滚、可诊断、不破坏既有配置与数据的原子操作。OpenClaw 12.21-beta.2 的"失败升级回滚会话保护"正是这一诉求的官方回应。

**② 静默失败 / 成功信号与实际结果脱节（跨 4 项目，情绪强度最高）**
- CoPaw：备份上报成功但文件缺失（#9184）、cron 上报 success 但消息不落聊天（#9447）、MCP 保存即 inactive 导致查询全失败（#9410）
- ZeroClaw：畸形 `SOP.toml` 被静默丢弃且 `sop validate` 报成功（#9786，p1/risk:high，已 accepted 近 5 个月未修）；陈旧 stderr 显示为当前日志（#10821）
- Hermes：Desktop 未读取 `archived_truncated: true` 标记导致最旧消息静默丢失（#175033）；webhook/长消息被固定小尺寸静默截断（#175152）
- OpenClaw：一轮已正常完成投递后约 3 秒仍弹通用失败提示且无原因日志（#199411）；超时归因不可辨识（#215404）；`mcp logout` 后无法重新授权（#217620）
- NanoClaw：记忆 hook 超 10k 字符被替换为 2KB 预览（#4728）

**共同诉求**：数据在容量压力下被丢弃时必须显式告知；错误必须按层级分类（客户端策略 / 传输超时 / provider 报错）。

**③ 上下文压缩与长会话数据完整性（Hermes 为主，跨多项目）**
Hermes 已形成一个完整的问题族：#143379（152 评论 RFC，要求持久化记录在压缩后保留 provenance）、#175033（丢最旧消息）、#175326（归档副本挤占搜索）、#175327（重读被守卫替换）、#175152（静默截断）、#175108（消除静默丢弃）。同类信号亦见于 OpenClaw #185111（231,865 事件会话快照读取 19–25 秒）、#143017（五种路径改写前缀缓存，浪费 21.3M cache-write token）、ZeroClaw #13549（`[turn-context]` 未持久化致前缀缓存从首条用户消息分叉）。

**共同诉求**：压缩/归档必须可解释、可恢复、可量化成本；这已从"体感抱怨"升级为**可计量的 token 与延迟成本问题**。

**④ 联网工具后端被用户当作可插拔槽位（跨 4 项目，含外部厂商主动接入）**
- NanoBot：#6802（Lexmount Web Fetch 作为 `web_fetch` reader，对标 Jina Reader + 本地回退）、#7554（Ateve 进 `web_search` provider picker，痛点是"MCP 暴露第二个搜索工具导致 prompt 出现两个竞争性工具"）
- PicoClaw：#3484（AI/ML API 作为具名 OpenAI 兼容 provider）
- ZeptoClaw：#729（AI/ML API 同时要求 provider 与 `web_search` 后端）
- NullClaw：#1091 已合并 Keenable 免 API Key 公共搜索端点
- 参照：OpenClaw #230966（`web_fetch` 接入 Tavily 作为第二家回退，当前仅 Firecrawl）

**共同诉求**：provider 化 + 回退策略 + 密钥无关/低成本选项，已是明确的产品竞争力维度。

**⑤ 供应链安全与权限边界一致性（跨 5 项目，安全议题普遍长期积压）**
- Hermes：技能吊销清单（PR #175314）+ 停用 skills.sh/ClawHub（PR #175162）构成技能供应链治理；受保护指令文件（AGENTS.md/SOUL.md/CLAUDE.md/.cursorrules）审批门可被 terminal/execute_code 绕过（#143266，已开放约 2 个月，P3）
- OpenClaw：社区 ClawHub 插件被误报 `provenance-invalid`（#164811 / PR #189559）
- NanoBot：cron 重放从 `cron/jobs.json` 读取 `access_mode` 而非继承受限会话权限，绕过 `restrictToWorkspace: true`（#7551，0.4.2 / commit `a46217fb`）
- NullClaw：子代理 `ShellTool` 漏传 `sandbox_backend`，`security.sandbox.backend` 对子代理不生效（PR #1107）
- CoPaw：Skill 扫描器需识别零宽/形近字符伪装的提示注入、覆盖"下载并执行远端载荷"（#9179 + PR #9453）；自动记忆召回两字确认词即注入约 1.4 万字符、无 token 预算，用户明确点出"每轮扩大提示注入面"（#9361）
- ZeroClaw：gateway 配对 token 绑定名册的 PR #11286 滞留近 3 个月未合

**共同诉求**：安全配置必须**向下继承、全入口一致**；外部内容进入上下文前需要门槛与预算。

**⑥ 成本与预算护栏（跨 4 项目）**
NanoClaw #4696（非 Claude provider 下单轮 Tavily 调用次数与返回文本量均无上限，"无人值守运行缺少护栏"）；CoPaw #9361（记忆注入无 token 预算）；OpenClaw #222070（`web_search` 20,000 字符硬上限改为配置项）；CoPaw #4901 + PR #9454（按任务选模型：便宜模型做 grep/读文件）+ PR #9420（`skill_models` 绑定单 skill 模型）。

**⑦ 定时任务与时间语义（NanoClaw、Hermes、OpenClaw）**
NanoClaw：`--process-after` 在 DST 附近偏移一小时或毫秒被重复计入（#4736）；Teams 线程删除后定时消息（文本+附件）丢失（#4742）→ PR #4740 提供 per-session 时区解析 hook + `--timezone`。Hermes：托管实例上相隔 20–60 分钟的 weekday cron 任务在同一时间戳触发，单任务延迟最高约 1h45m（#174988）。OpenClaw：3 GB agent 数据库上定时任务后 `database.domain.publish` 写锁持有 6–12 秒（#208896）。

**共同诉求**：无人值守任务的失败是静默的，需要显式状态与本地时间语义。

**⑧ 多模型代际兼容性（NanoBot、ZeroClaw、OpenClaw、CoPaw）**
NanoBot #7555 是全量不可用级别：`reasoningEffort: "none"` 下 Anthropic provider 对所有模型发送 `disabled`，Claude 5.5/5.6 四个模型组合全部 400，属回归（当日 PR #7557 修复）；ZeroClaw #10617（`thinking.display="updates"` 在 Claude Fable 5.1 返回 400，因 Anthropic beta 枚举收窄为 `summarized`/`omitted`，p1/risk:high）；OpenClaw #229150（Antigravity 拒答时不检查备份模型，已闭）；CoPaw PR #9158（内置 DashScope catalog 缺 `qwen4-max`）。

**共同诉求**：客户端对 provider beta 协议演进耦合过紧；配置在同代际模型间行为漂移，用户需人工记住"哪些模型接受哪个参数"。

---

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent | ZeroClaw | CoPaw | NanoBot | NanoClaw | LobsterAI | PicoClaw / ZeptoClaw / Moltis / NullClaw |
|---|---|---|---|---|---|---|---|---|
| **功能侧重** | 平台级运行时：Gateway 进程、Doctor 自检、update cleanup、session snapshot | 上下文压缩/归档一致性 + 技能供应链 + Desktop 重设计 | SOP 引擎、pre-turn 路由决策、RPC、协议边界结构化重构 | 插件生态 + Hub 管多 Agent + 长会话 Scroll + 定时/频道 | WebUI 交互 + provider 兼容 + 桌面/移动原生客户端 | 研究助手 + 多通道（Teams/Linear/iMessage）+ agent group 容器化 | 桌面协作 + 多端（macOS/Win/Linux/iOS/Android/鸿蒙）+ PDF 工具链 + BYOK | 单一能力扩展或维护停滞 |
| **目标用户** | 规模化自建者、需长期运行的本地 Agent 平台用户 | 重度长会话、注重数据完整性与隐私可控、本地模型（Ollama/16GB MacBook）用户 | 运维/生产化调度用户（SOP、cron、通道审批） | 本地长期服务 + 插件开发者 + Windows 桌面为主 | 个人 + 运营者级生产使用（预设 Anthropic preset、远端实例切换） | 定时研究助手、多时区团队协作 | 桌面办公场景，重文档处理与思考深度可控 | 用户量小；PicoClaw 社区已分流至 fork |
| **技术架构关键差异** | 单人运行时 + 强自动化标注/分诊体系（已成熟但带宽不足） | turn-based 授权模型 vs "多轮项目型 agent" 冲突（#216517 owner 委派在多轮后丢失）；A2A 出站只返回 task id（#216628） | 堆叠式 PR 链（如 #13150 依赖 #12612）；多后端记忆（PostgreSQL FTS-only、Turso draft） | Hub ↔ runtime 双层 + 官方频道插件（wechat/qq/local-llamacpp）+ Docker runtime | 可插拔 reader/provider 抽象被外部厂商主动对接 | 安装流程会向 `package.json` 注入依赖 → 自定义与可升级性存在结构张力 | 原生 IPC（Named Pipe/UDS）替代 TCP loopback + 30 个版本化运行时补丁 | 单体、依赖策略严格（Turso PR 因 stock engine pin 不符被拒） |
| **社区表达特征** | 可量化复现（抓包、cgroup 参数、token 计数） | 152 评论架构 RFC + 高赞单点诉求（10 👍） | 书面论证为主，全项目 0 赞 | 量化实测（1.4 万字符记忆注入） | 全 0 赞，靠评论数 | 评论量近乎为 0 | 0 赞、评论 0–1 | 0 赞 / 无互动 |

**结构性差异**：OpenClaw 与 Hermes 是"广度 vs 深度"的分叉——OpenClaw 覆盖运维、性能、供应链、onboarding 全链路；Hermes 把资源压在压缩/归档这一个高价值子系统的彻底收敛上。CoPaw 与 ZeroClaw 都出现了**"能力已存在但默认行为不可控/状态不可见"**的边界契约问题，且都把"按任务/按 effort 选模型"作为成本收敛主线。LobsterAI 是唯一跨六端（含鸿蒙）并把"思考深度可配置"做成一等公民的项目。

---

## 6. 社区热度与成熟度

**第一层 · 快速迭代 + 质量巩固并行（OpenClaw、Hermes、ZeroClaw、CoPaw）**
- OpenClaw：吞吐最高但净增 148 PR/日，**评审带宽已成主瓶颈**；同时 12.18 正式线以 210 贡献者落地，说明工程能力充沛。属于"迭代速度与治理能力不同步"的典型。
- Hermes：46/50 待合并，合并吞吐是当前最大瓶颈；4 条 `ci-reviewed` 压缩类 PR 越晚合入越易冲突。已进入**必须先消化再前进**的状态。
- ZeroClaw：5 条合并、45 条待合并，多条 XL 且互为堆叠（#13046/#12999 跨 25+ 组件标签、接近 20 天未合；PR #11286 安全语义重要已滞留近 3 个月）。同属"评审积压型"。
- CoPaw：**本层中健康度最好**，30 待合并 / 18 已合，四个硬故障（IPv6、STRATA 上下文溢出、备份完整性、Desktop 白屏）当日闭环；但 #8071（插件主题 token，24 评论）自 2026-10-01 悬置约 12 周仍未定调。

**第二层 · 稳步迭代、主线明确（NanoBot、NanoClaw、LobsterAI）**
- NanoBot：当日 8/10 PR 关闭、0 堆积，模型全量不可用级别故障当日止血，是**响应速度最优**的项目；隐忧是作者集中度（单人贡献 5 PR + 1 Issue）与安全类 issue 静默关闭无溯源。
- NanoClaw：beta 已发（v2026.12.0-beta.1）但升级路径与渠道同步是明确阻塞；贡献者集中度更突出，且其自身会触及新规的 10 PR 配额。
- LobsterAI：12 PR 全部合并、0 积压，但 Issues 侧仅 2 条账号申诉、全 0 赞，**社区反馈通道极弱**；IPC 与 DSH rc.5 属有升级风险的底层变更且尚无版本承载。

**第三层 · 低频或停摆（NullClaw、Moltis、ZeptoClaw、PicoClaw、IronClaw、TinyClaw）**
- NullClaw：唯一亮点是免 Key 搜索后端；但该 PR 在库中滞留约 7 周才合入，反映"功能就绪、等待合并"的循环。
- Moltis / ZeptoClaw：外部协作度为 0——Moltis 3 条 PR 全出自同一作者、ZeptoClaw 唯一 issue 为厂商单向触达且 13 天仅 1 评论。
- PicoClaw：**最需警报**——PR 更新 0、合并 0，社区以 Issue #3417 宣布上游"appears to be unmaintained"并自行维护 fork，该讨论已从 2026-10-06 悬置至 12-22 无官方回应。
- IronClaw / TinyClaw：无活动。

---

## 7. 值得关注的趋势信号

**① 授权模型与使用模式的冲突，是 2027 年的主要产品难题**
OpenClaw #216517（owner 委派权限在多轮 follow-up 后丢失，导致项目型长任务卡死）与 Hermes #143266（受保护指令文件审批门不覆盖 terminal/execute_code）共同揭示：**现有 turn-based 授权模型无法承载"多轮、长时、项目型 agent"**。同时 OpenClaw #216628（A2A 出站只返回 task id，对端答复never回到发送会话）与 ZeroClaw PR #12258/#12259（agent 间同步/异步会话通信，默认关闭的 per-agent 授权）表明多 agent 协作正在被需求，但授权语义尚未设计。**对开发者的含义**：在 turn 边界之上设计一个"任务/会话级"的授权与 provenance 层，可能是下一轮架构分水岭。

**② 安全从"边界"转为"传播"**
本次采样中六条安全线（技能吊销、审批门绕过、沙箱向下继承、提示注入伪装、记忆注入预算、配对 token 绑定）指向同一结论：**安全配置必须向下继承且全入口一致**。NullClaw 子代理绕沙箱、NanoBot cron 绕 `restrictToWorkspace`、Hermes 审批门绕 terminal、CoPaw Skill 扫描需覆盖零宽字符——都是"主路径安全、旁路失效"的同一模式。**建议**：把"每个新入口/新子代理/新重放路径是否继承父级安全策略"做成架构级的可检查断言。

**③ 静默失败已成为最强烈的用户情绪来源**
跨 4 个项目、十余条 issue 反复出现"成功信号 ≠ 实际结果"。这不再是体验细节，而是**生产化使用的前置条件**（无人值守运行、cron、后台任务、记忆写入）。CoPaw #9184 的修法（staging 写入失败即中止，"成功但缺文件"不可接受）可作为跨项目可复用模式。

**④ 升级可回滚性成为竞争力，而非附属功能**
三处独立证据：OpenClaw 12.21-beta.2 将"失败升级回滚的会话保护"作为首条亮点；NanoClaw #4731 因 `package.json` 注入依赖导致所有存量用户升级受阻（beta 推广最大单点阻塞）；OpenClaw #231261 修复"更新器推荐会破坏 Gateway 的安装"被标注为当日最关键修复型 PR。**含义**：任何向用户可写目录注入内容的安装机制，都应在设计阶段配套迁移与冲突解决策略，否则版本推进会被自身安装流程反噬。

**⑤ 成本已进入可计量阶段，"每轮上下文预算"需要显式设计**
CoPaw #9361 的量化（两字确认词 → 约 1.4 万字符记忆注入、链接默认每方向 10 条、无 token 预算）、OpenClaw #143017 的量化（五个路径改写前缀缓存 → 21.3M cache-write token 浪费）、NanoClaw #4696（单轮搜索调用与返回量无上限）共同把"上下文"变成可审计的成本项。同时出现两条收敛路径：**注入侧的预算与门槛**（min_score/expand_links、web_search 字符预算可配置）与**选型侧的按任务分配**（CoPaw PR #9454 子代理选便宜模型、PR #9420 按 skill 绑模型、ZeroClaw #7951 按 effort 路由本地/云）。

**⑥ 上下文压缩正在成为独立子系统，而非会话功能**
Hermes 有 152 评论的架构 RFC + 4 条 `ci-reviewed` 压缩 PR 处于同一队列；OpenClaw 有 105 天未解的提示缓存前缀问题；ZeroClaw 有 `[turn-context]` 未持久化致缓存分叉。三者都在为"压缩后如何保持 provenance、顺序、去重与成本一致性"付费。**建议**：把压缩/归档当作有独立数据契约（顺序、去重、provenance、截断显式化）的子系统来设计，而不是在会话层打补丁。

**⑦ 自动化分诊成熟 ≠ 推进加速：治理带宽是新时代的稀缺资源**
OpenClaw 的标注体系（`issue-rating`、`impact:*`、`clawsweeper:*`、`source-repro`）已高度成熟，但 P1 #185111 有 `source-repro`、37 评论、58 天无 fix PR。#185578 已被关闭是重要正收益，但整体呈现"评分与行动解耦"。与此同时，CoPaw 的 #4901 在 2026-06-02 提出、今日才出现实现 PR #9454（间隔 29 周），说明长期未响应需求一旦出现实现，应优先恢复其可见度而非重新排队。**对维护者的直接建议**：对 `source-repro` 完备的条目设独立优先分诊队列；对 XL 且互为堆叠的 PR 按**堆叠链**排期而非按单点。

**⑧ 社区规模差异导致反馈形态差异，不可用同一指标衡量**
头部项目以可量化复现与抓包证据表达诉求；中尾部项目评论数近乎为 0、全项目 0 赞（ZeroClaw 全部 issue/PR 均 0 赞、NanoBot 8 条 issue 全部 0 赞、LobsterAI 全部 0 赞），依赖标题与摘要表达。这意味着**用 👍 或评论数做跨项目横向打分会产生系统性偏差**：Moltis/ZeptoClaw 的"0 互动"可能是维护者单人节奏所致，而非需求为零；PicoClaw 的"2 条 issue 更新"中，一条就是维护者缺位公告。评估此类项目应转向**响应时长、外部协作者占比、PR 滞留时长**等指标。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报 · 2026-12-23

## 1. 今日速览

今日项目活跃度**中高**：Issues 更新 8 条（新开/活跃 6，关闭 2），PR 更新 10 条（待合并 2，已合并/关闭 8），无新版本发布。工作重心明显集中在 **WebUI 交互修复**、**Provider 兼容性修复** 以及 **桌面端/移动端客户端建设** 三条线上。两个高优先级 Bug（cron 权限提升 #7551、Claude 推理参数 400 错误 #7555）当日均获得修复 PR，响应速度良好。同时，社区连续提出两项第三方服务集成请求（Lexmount Web Fetch、Ateve 搜索），显示 `web_fetch` / `web_search` 的可插拔扩展能力已成为外部关注点。项目当前处于 0.4.2 版本之后的持续迭代期，客户端生态扩展与 CI 治理为主旋律。

## 2. 版本发布

今日无新版本发布（最新引用版本为 `pyproject.toml` 中的 0.4.2）。

## 3. 项目进展

今日关闭/合并的 8 条 PR 中，以下为实质推进：

| PR | 内容 | 影响 |
|---|---|---|
| [#7557](https://github.com/HKUDS/nanobot/pull/7557) | 修复 Anthropic provider 在 `reasoningEffort: "none"` 下对所有模型发送 `disabled` 导致 Claude 5.5/5.6 全量 400 | **止血级修复**，解除 4 个模型组合的完全不可用状态 |
| [#7559](https://github.com/HKUDS/nanobot/pull/7559) | 修复 WebUI 后台会话缓冲回复后无法回滚到首个提问的滚动问题 | 长会话可用性 |
| [#7558](https://github.com/HKUDS/nanobot/pull/7558) | 修补 `main` 分支严格类型检查失败，为数值 JSON Schema 类型检查器补充说明 | **恢复 CI 绿灯**，解除 #7550/#7557 的阻塞 |
| [#7553](https://github.com/HKUDS/nanobot/pull/7553) | 微信 QR 码改由 preview 分支提供（7 天过期不再需 PR 到 main） | 降低维护噪音 |
| [#7552](https://github.com/HKUDS/nanobot/pull/7552) | 刷新 12/23 微信 2 群邀请码及中英双语 caption/alt | 社区运营 |
| [#7547](https://github.com/HKUDS/nanobot/pull/7547) | 上下文图谱键盘控件改为跨帧挂载，缓解 500 节点场景下 170ms 主线程长任务 | 性能优化 |
| [#7548](https://github.com/HKUDS/nanobot/pull/7548) | 图谱节点详情不再脱离视口；修复 Enter 后立刻 Esc 误关闭侧栏 | 键盘可访问性 |
| [#7561](https://github.com/HKUDS/nanobot/pull/7561) | CI 强制候选维护者最多同时开启 10 个 PR；下线 release 后 TUI 上传流程 | 维护者准入与流程治理 |

**整体前进幅度**：由一个「全模型不可用」级别的 provider 故障被发现并当日修复，CI 死锁解除，WebUI 性能与可访问性各推进一格，治理层面补齐了对候选维护者的 PR 配额约束。核心 Agent 推理能力无新增，主要是稳定性与工程基础设施。

## 4. 社区热点

按讨论活跃度排序：

1. **[#7365](https://github.com/HKUDS/nanobot/issues/7365) — 5 条评论**（最热）
   OpenAI 兼容 Chat Completions adapter 将 `read_file` 返回的图片以 `image_url` 形式塞进 `role: "tool"` 消息。作者描述在一次实测中 API 接受了请求但行为可疑。**诉求**：tool 消息中的多模态内容需要按 OpenAI 规范做降级或转换，这是跨 provider 兼容性的经典坑，且涉及 Agent 多模态文件读取链路。已存活 8 天，评论 5 条但无 fix PR，是该议题中最需要跟进的一条。

2. **[#6802](https://github.com/HKUDS/nanobot/issues/6802) — 3 条评论**（长期项）
   Lexmount DevRel 提议将 Lexmount Web Fetch 作为 `web_fetch` 的可选 reader（对标 Jina Reader + 本地提取回退）。作者明确自述其厂商身份。**诉求**：`web_fetch` 的 reader 应做成可插拔后端，而非硬编码。

3. **[#7549](https://github.com/HKUDS/nanobot/issues/7549) — 3 条评论**
   iPhone Safari 深色模式下 WebUI 玻璃拟态背景出现竖直分界缝、底层文字局部透出，附完整复现步骤（含右上角「更多」菜单定位到具体像素区域）。**诉求**：移动端 Safari 的 `backdrop-filter` 兼容与降级策略。

4. **[#7551](https://github.com/HKUDS/nanobot/issues/7551) — 安全类，当日关闭**
   权限提权 Bug，详见下节。

5. **零 👍 现象**：今日 8 条 Issue 赞同数全部为 0，说明社区规模仍偏小或用户以「报障/提需求」为主而非投票驱动。讨论热度靠评论数而非反应数体现。

## 5. Bug 与稳定性

按严重程度排列：

### 🔴 高 — 安全 / 权限提升
**[#7551](https://github.com/HKUDS/nanobot/issues/7551)（已关闭）**：`nanobot gateway` 重放 cron 任务时从 `cron/jobs.json` 读取 `access_mode`，而非继承受限会话自身的权限，导致启用了 `tools.restrictToWorkspace: true` 的受限会话在 cron 重放时获得完整文件访问权限。影响版本 0.4.2（commit `a46217fb`）。**状态**：今日已 CLOSED，但数据中未见明确对应的 fix PR —— 维护者应确认是否为「错误报告驳回」或已由其他 PR 覆盖，**此项务必复核**。

### 🟠 高 — 模型全量不可用
**[#7555](https://github.com/HKUDS/nanobot/issues/7555)**：`reasoningEffort: "none"` 下 Anthropic provider 对所有模型发送 `disabled`，Claude Opus 5.5/5.6、Sonnet 5.5/5.6 全部返回 400（Opus 5 / Sonnet 5 / Haiku 5.5 正常），属**回归**（从可用 preset 切换模型即刻失败）。**已有 fix PR：[#7557](https://github.com/HKUDS/nanobot/pull/7557)**（已关闭，含 NAN-983 追踪）。0 条评论。

### 🟡 中 — 适配器兼容性
**[#7365](https://github.com/HKUDS/nanobot/issues/7365)**（OPEN，5 评论，存活 8 天）：OpenAI 兼容 adapter 在 tool 消息里发送 `image_url` block。**无 fix PR**，为当前最滞后的技术债。

### 🟡 中 — 客户端阻塞
**[#7560](https://github.com/HKUDS/nanobot/issues/7560)（OPEN）**：macOS 桌面端无法加载远端实例视图——iframe 被 WKWebView 导航策略拦截，表象为选中远端实例后转圈 60 秒并弹出 `view_load_failed` 横幅「服务器界面加载较慢，请重试」。**关键诊断信息：后端连接健康**，问题纯在 WebView 侧策略。与正在推进的 [PR #7550](https://github.com/HKUDS/nanobot/pull/7550)（原生桌面 host 并入仓库）直接相关，应并入该 PR 一并处理。

### 🟢 低 — 视觉 / 交互
- **[#7549](https://github.com/HKUDS/nanobot/issues/7549)（OPEN）**：iPhone Safari 玻璃背景竖缝。**无 fix PR**。
- **[#7556](https://github.com/HKUDS/nanobot/issues/7556)（OPEN，标记 good first issue）**：移动端 WebUI 点击「更多」后圆形高亮在按钮内偏心，且菜单保持打开时持续可见。适合新人认领。

**小结**：4 个 Bug 中 2 个当日有 PR（#7555 → #7557；#7551 状态待确认），1 个有明确技术定位但需并入桌面端 PR（#7560），1 个纯视觉无跟进（#7549）。多模态 tool 消息问题最久未解。

## 6. 功能请求与路线图信号

### 强信号（已有在推 PR，可预期纳入近期）
- **原生 Android 客户端**：[#7562](https://github.com/HKUDS/nanobot/pull/7562)（OPEN，Draft/WIP）——新增 Kotlin + Jetpack Compose 客户端，**stacked on #7463 `feat/mobile-lan-pairing`**。明确标注为 work-in-progress 以安全保存进度。信号：移动端原生体验是当前主线，依赖 LAN 配对能力先落地。
- **原生桌面 host 合仓**：[#7550](https://github.com/HKUDS/nanobot/pull/7550)（OPEN）——将 macOS / Windows / Linux 原生 host 移入 `desktop/`，理由是「Windows 标题栏修复同时涉及原生窗口与 WebUI 工具栏」，需要跨层更改。信号：桌面端从外部仓库回收，为后续跨层修复（如 #7560 的 WKWebView 策略）铺路。前一日因严格类型检查失败被阻塞，已由 #7558 解锁。

### 中等信号（有提案、无 PR，需评估）
- **web_fetch 可插拔 reader**：[#6802](https://github.com/HKUDS/nanobot/issues/6802)——对标现有 Jina Reader + 本地回退的模式，引入 Lexmount 作为第三后端。动机合理但属厂商带入，需评估维护成本与外部依赖稳定性。
- **web_search provider picker 支持 Ateve keyed entry**：[#7554](https://github.com/HKUDS/nanobot/issues/7554)——明确痛点描述：「已使用 Ateve 的运营者不得不通过 MCP 暴露第二个搜索工具，导致 prompt 里出现两个竞争性搜索工具」。这是**清晰的架构性诉求**：内置 provider picker 的 keyed entry 机制可减少 MCP 重复工具占用上下文。若 `web_search` 已支持 keyed provider 模式，此改动可能较小。

**趋判**：#7554 的技术论证最具体且改动面可能最小，最有可能被优先吸收；#6802 与 #7554 共同指向同一结论——**联网能力（web_fetch / web_search）的后端正在被用户当作可插拔槽位来要求，而非内建功能**，这是路线图上值得明确表态的一点。

## 7. 用户反馈摘要

**真实痛点**

- **权限边界被 cron 绕过**（#7551）：用户的明确预期是「`restrictToWorkspace: true` 应把文件工具限制在工作区内（非默认值）」，但 gateway 的 cron 重放路径读的是 `cron/jobs.json` 而非会话权限。用户侧表述克制但问题是**安全断言失效**，且用户主动做了版本与 commit 定位（0.4.2 / `a46217fb`），是高质量报障。
- **跨模型切换的脆弱性**（#7555）：用户在 Opus 5 上的可用 preset，仅把模型换成 Opus 5.5 就第一次请求即失败。痛点不是功能缺失，而是**同一配置在不同模型代际间行为漂移**，用户需要人工记住「哪些模型接受 `disabled`」。
- **MCP 造成 prompt 工具竞争**（#7554）：运营者被迫用 MCP 接入已拥有的搜索服务，代价是 prompt 中出现两个语义重叠的搜索工具。这是**上下文预算焦虑**的具体表现，也是接入便利性与推理质量冲突的典型例子。
- **移动端 Safari 渲染质量**（#7549 / #7556）：两条均属移动 WebUI 的视觉瑕疵，其中 #7556 被标 `good first issue`，说明维护者认可其为低门槛贡献入口——同时也暗示移动端视觉细节尚未被系统化审查。
- **远端实例不可用且诊断信息误导**（#7560）：后端健康、前端超时，用户看到的却是「服务器界面加载较慢，请重试」，把**客户端策略拦截**误报为**服务端性能问题**。这既延长了用户自我排查，也说明错误文案未区分失败层级。

**使用场景线索**

- cron 定时任务 + 受限工作区并存用于 gateway 部署（#7551）。
- 多人/运营者级使用：已有用户把 nanobot 当生产工具并预设 Anthropic 模型 preset（#7555）、在多台远端实例间切换的桌面端用户（#7560）。
- `read_file` 返回图片 → 经工具结果回灌给模型（#7365），说明 Agent 主动读文件的多模态链路已被实际使用。
- 上下文图谱在 500 节点规模下使用（#7547 的 500-node 检查），说明有重度长会话用户。

**满意 / 不满意**

- 满意面体现在**可插拔机制被认可到被外部厂商主动对接**（#6802 引用「已有 Jina Reader + 本地回退」作为可借鉴范式；#7554 引用已有 provider picker），说明扩展点设计被外部注意到了。
- 不满意集中在：模型代际兼容性、权限策略一致性、移动端渲染、以及错误信息对失败层级的表达。

## 8. 待处理积压

| 项 | 状态 | 说明 |
|---|---|---|
| [#6802](https://github.com/HKUDS/nanobot/issues/6802) Lexmount Web Fetch | OPEN，自 **2026-11-25**，已约 4 周 | 今日仅更新 3 条评论，无定论。属厂商带入的功能请求，建议维护者**给出明确的「接受 / 暂缓 / 需满足何种条件」结论**，避免长期悬而未决消耗外部贡献者意愿，也避免留下未表态的集成暗示。 |
| [#7365](https://github.com/HKUDS/nanobot/issues/7365) tool 消息 image_url | OPEN，自 **2026-12-15**，8 天，5 评论 | **今日最热的 Issue 却无 fix PR**，讨论热度与推进进度不匹配。涉及 OpenAI 兼容层与多模态工具结果的标准合规问题，跨 provider 调用方可能受同一限制，建议指派负责人或拆分 issue。 |
| [#7551](https://github.com/HKUDS/nanobot/issues/7551) cron 权限提升 | 已关闭，**fix PR 未见** | 关闭结论需复核并在 Issue 中说明依据（若为已修，请指向对应 commit/PR）。安全类问题若静默关闭、且无修复溯源，会削弱后续报障者的信任。 |
| [#7562](https://github.com/HKUDS/nanobot/pull/7562) Android 客户端 | OPEN Draft，stacked on **#7463** | 依赖的 #7463 未在今日 10 条 PR 列表中出现。建议确认 `feat/mobile-lan-pairing` 的进度，否则 Draft PR 会持续挂起、且其自身也会计入 #7561 新规则下的 10 个 PR 配额（作者 chengyongru 今日贡献了 5 条 PR）。 |
| [#7560](https://github.com/HKUDS/nanobot/issues/7560) macOS 远端实例 iframe | OPEN，今日新开 | 新开但已有全部定位信息（WKWebView 导航策略 + 后端健康），建议直接关联至 [#7550](https://github.com/HKUDS/nanobot/pull/7550) 的收尾清单，而非留在 Issue 区等待。 |

**健康度观察**：今日 10 条 PR 中 8 条当日关闭、2 条待合并，Issue 中 2 条当日关闭，**吞吐正常、无 PR 堆积**。唯一结构性隐忧是作者集中度——chengyongru 一人贡献 5 条 PR 与 1 条 Issue，Re-bin 贡献 2 条 PR。在 #7561 刚引入「候选维护者最多同时 10 个 PR」约束的背景下，这种集中度值得关注。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目日报 — 2026-12-23

## 1. 今日速览

项目今日维持高强度开发节奏：过去 24 小时共 50 条 Issue 更新（新开/活跃 46、关闭 4）与 50 条 PR 更新（待合并 46、已合并/关闭 4），无新版本发布。讨论重心集中在 **上下文压缩（compression）与长会话数据完整性**——多条今日新开 Issue 与 PR 围绕"压缩后旧消息丢失、归档去重、注入内容静默截断"展开，其中 #175108 单日即获 8 条评论。安全面出现两条值得关注的信号：受保护指令文件（AGENTS.md/SOUL.md/CLAUDE.md/.cursorrules）审批门仅覆盖文件工具（#143266），以及技能吊销清单机制正在引入（PR #175314）。整体活跃度**高**，但 PR 侧几乎全部待合并（46/50），合并吞吐偏低，积压风险上升；此外多条 2026 年 6–7 月创建的老 Issue 今日仍有更新，说明长期未结项较多。

## 2. 版本发布

无新版本发布。

## 3. 项目进展

今日合并/关闭数量有限（PR 侧 4 条，Issue 侧 4 条），可见的关闭中包含 PR #175285（`fix(desktop): stop a device command when saved gateways can't be read`，状态 CLOSED），作者 BearHuddleston，解决 Desktop 中设备命令取消时因网关配置不可读而无法终止、权限无法归还的问题：取消与释放路径跳过列表检查。其余 3 条合并/关闭项未在本次数据中列出详情。

今日大量"接近就绪"的修复已在队列中，但尚未合入，需要维护者确认合并节奏：

- [#175327](https://github.com/NousResearch/hermes-agent/pull/175327) `[ci-reviewed]` 压缩移除早期工具结果后，重复结果守卫导致文件重读无法返回完整内容（teknium1）
- [#175326](https://github.com/NousResearch/hermes-agent/pull/175326) `[ci-reviewed]` 防止重复的归档副本挤掉不同的会话搜索结果
- [#175317](https://github.com/NousResearch/hermes-agent/pull/175317) `[ci-reviewed]` 修复压缩后旧消息排到新消息下方的 Desktop 显示错序
- [#175152](https://github.com/NousResearch/hermes-agent/pull/175152) `[ci-reviewed]` 长消息、webhook、任务输出不再被固定小尺寸静默截断，改为完整投递或明确告知已裁剪
- [#175162](https://github.com/NousResearch/hermes-agent/pull/175162) `[ci-reviewed]` 停止从 skills.sh 与 ClawHub 获取技能，改为 Hermes Market / Desktop 预览
- [#175314](https://github.com/NousResearch/hermes-agent/pull/175314) 引入吊销技能清单，在安装、更新、加载三个环节拒绝已吊销技能
- [#173533](https://github.com/NousResearch/hermes-agent/pull/173533) / [#173532](https://github.com/NousResearch/hermes-agent/pull/173532) 基于 v1.0.7 只读审计的 tui-gateway 与 desktop-electron 各 13 项修复（含 sandbox 保留、窗口生命周期、退出守卫）

判断：本日进展**方向明确但合入量低**。压缩/归档一致性是当前主线，若上述 4 条 `ci-reviewed` 压缩相关 PR 进入合并，会话数据可靠性将有实质提升。

## 4. 社区热点

| 排名 | 条目 | 状态 | 评论 | 👍 |
|---|---|---|---|---|
| 1 | [#143379](https://github.com/NousResearch/hermes-agent/issues/143379) RFC：DOC-CHAIN SUBSTRATE'S NETWORK — the read, the governance, the compaction | OPEN | 152 | 0 |
| 2 | [#53347](https://github.com/NousResearch/hermes-agent/issues/53347) 允许 `context_length` 低于 64K，改为警告而非硬失败 | OPEN | 17 | 10 |
| 3 | [#62418](https://github.com/NousResearch/hermes-agent/issues/62418) Kanban dispatcher 的 `active_pr` 重生守卫在 unblock 后永久阻塞返工 | OPEN | 10 | 1 |
| 4 | [#175108](https://github.com/NousResearch/hermes-agent/issues/175108) Master：统一并按上下文缩放非工具注入与截断上限，消除静默丢弃 | OPEN | 8 | 0 |
| 5 | [#143266](https://github.com/NousResearch/hermes-agent/issues/143266) 受保护指令文件审批门仅覆盖文件工具 | OPEN | 6 | 0 |

诉求分析：

- **#143379（152 条评论，跨 2026-10-23 至今日，标签 type/security, P4, area/compression）**：要求"持久化记录在会话压缩后仍保有 provenance，智能体应重读记录而不是让用户重复输入"。讨论量远超其他条目，但 P4 优先级与 0 个赞形成反差，反映这是**架构级长线 RFC**而非短期缺陷——已被长期讨论、尚未收敛为决策。
- **#53347（10 个赞，本日最高）**：社区支持度最高的具体请求，指向 16GB MacBook 跑 Ollama 的轻量部署被 64,000 token 硬下限挡死。诉求清晰、收益明确，属"低成本高收益"候选。
- **#62418**：Kanban 自动化工作流使用者反馈 `check_respawn_guard()` 的 `active_pr` 检查在任务 unblock 后永久阻止 worker 重生，只能手工 claim+spawn 绕过——自动化流水线的可用性痛点。
- **#175108**：今日新开的"Master"汇总 Issue，作者自述初版扫描基于落后约 1,780 个提交的本地检出，已据 `origin/main @ e4ff9836cc` 修正两项（terminal 50K 等已修复条目已划除）。显示社区在做系统性容量治理，也提示维护者需明确"已在 main 修复"的沟通机制。

同时值得一提的今日新开 PR 相关的方向性变化：[#175314](https://github.com/NousResearch/hermes-agent/pull/175314)（技能吊销）与 [#175162](https://github.com/NousResearch/hermes-agent/pull/175162)（移除 skill 外部源）构成一组**技能供应链安全**动作，与 #143266 的文件保护门属同一主题带。

## 5. Bug 与稳定性

按严重程度排列（P2 优先）。**"fix PR"列仅依据本次数据中同时出现的 PR，可能存在未列出的关联修复。**

| 严重度 | Issue | 问题 | 是否已有 fix PR |
|---|---|---|---|
| P2 | [#168515](https://github.com/NousResearch/hermes-agent/issues/168515) | Gateway `/context` 显示会话模型正确，但在无 resident agent 时按默认 provider 查窗口，导致跨 provider `/model` 切换后误报 100% 占用、零余量 | 未见于本次 PR 数据 |
| P2 | [#174988](https://github.com/NousResearch/hermes-agent/issues/174988) | 托管实例（portal.nousresearch.com）上相隔 20–60 分钟的 weekday cron 任务在同一时间戳触发，单任务延迟最高约 1h45m | 未见于本次 PR 数据 |
| P2 | [#175033](https://github.com/NousResearch/hermes-agent/issues/175033) | Desktop 重新打开长压缩会话时，归档超出 resume 字节预算，服务端省略最旧行并标记 `archived_truncated: true`，Desktop 未读取该标记 → 最旧消息静默丢失 | 相关修复在途：[#175317](https://github.com/NousResearch/hermes-agent/pull/175317)（压缩后消息错序） |
| P2 | [#167847](https://github.com/NousResearch/hermes-agent/issues/167847) | `hermes-mobile-push`（connector 2.0.3）对 `source=tool` 会话与 `deliver=local` 的 cron 任务仍发手机通知，且无设置可静音 | 未见于本次 PR 数据 |
| P2 | [#175218](https://github.com/NousResearch/hermes-agent/issues/175218) | `tools/schemas.py` vault 提示中的 "or code" 阻断一次性邮箱/短信验证码；`browser_vault enter_code` 在 Telegram/headless 无可用回退 | 未见于本次 PR 数据 |
| P2 | [#161539](https://github.com/NousResearch/hermes-agent/issues/161539) | Hermes home 迁移到新主机后，迁移前会话对 owner 自身 Desktop/Webapp 全部返回 403 permission_denied（owner stamp 仍为旧主机 `uid:<n>`） | 未见于本次 PR 数据 |
| P2 | [#166895](https://github.com/NousResearch/hermes-agent/issues/166895) | `pm repair` 记录无 member 的 venv stamp，带 workspace-member 插件的安装永远显示 "install out of sync"（Windows 11 x64、7 个插件成员） | 未见于本次 PR 数据 |
| P3 | [#143266](https://github.com/NousResearch/hermes-agent/issues/143266) | 受保护指令文件审批门不覆盖 terminal / execute_code，AGENTS.md、SOUL.md、CLAUDE.md、.cursorrules 可被静默覆盖（安全） | 未见于本次 PR 数据 |
| P3 | [#174953](https://github.com/NousResearch/hermes-agent/issues/174953) | A2A external drain 未 fence 新任务创建与 SessionAuthority 准入：状态报 `draining`，但入站 `SendMessage`/`SendStreamingMessage` 仍被处理 | 未见于本次 PR 数据 |
| P3 | [#68944](https://github.com/NousResearch/hermes-agent/issues/68944) | `hermes mcp add NAME --command CMD --args -y pkg --env KEY=VALUE` 不报错，但 `--env` 被贪婪 `--args` 吞为位置参数 | 未见于本次 PR 数据 |
| P3 | [#127976](https://github.com/NousResearch/hermes-agent/issues/127976) | 与核心斜杠命令冲突的内置技能（如 `plan`）在每次加载技能时重复输出 WARNING，而非仅在注册时一次 | 未见于本次 PR 数据 |
| P3 | [#133539](https://github.com/NousResearch/hermes-agent/issues/133539) `needs-repro` | `tools/mcp_tool_loop.py:169-171` 对系统中断（终端批量超时、watchdog、租约丢失）也抛 `InterruptedError("User sent a new message")` | 未见于本次 PR 数据 |

另有 PR 侧修复在途（均 OPEN）：[#175313](https://github.com/NousResearch/hermes-agent/pull/175313) 将损坏的 `policy.editor_mcp_json` 转为 `AuthorityRefusal`（`gateway/session_local_mcp.py` 多处裸 `json.loads`）；[#175321](https://github.com/NousResearch/hermes-agent/pull/175321) Nix Desktop 构建缺少 `pm/lock.json` 导致打包中断；[#175325](https://github.com/NousResearch/hermes-agent/pull/175325) Desktop 让每个打开的会话使用自己的 Browser 页面；[#162492](https://github.com/NousResearch/hermes-agent/pull/162492) 独立网关托管第二个 profile 后 `get_secret` 丢失 `.env`-only 平台。

稳定性判断：**高优先级 P2 缺陷当日 8 条活跃、其中今日新开 2 条（#174988、#175033），且多数无对应 fix PR**；两条最严重的用户可见数据/时间正确性问题（压缩丢消息、cron 齐发）均与核心能力相关，建议优先排期。

## 6. 功能请求与路线图信号

- **放宽 `context_length` 下限**（[#53347](https://github.com/NousResearch/hermes-agent/issues/53347)，P2，`area/local-models`、`provider/ollama`，10 👍）：改为警告而非硬失败。**纳入可能性高**——诉求明确、社区支持度最高、实现面窄（配置校验降级为日志），但需注意 `sweeper:risk-compatibility` 类标签所隐含的兼容性顾虑。
- **技能供应链治理**（[#175314](https://github.com/NousResearch/hermes-agent/pull/175314) 吊销清单 + [#175162](https://github.com/NousResearch/hermes-agent/pull/175162) 停用 skills.sh/ClawHub）：两个 PR 已同向提交，若合并将直接改变技能分发路径，用户下次更新后技能来源会随之变化——值得提前在 release note 说明。
- **统一非工具注入/截断上限**（[#175108](https://github.com/NousResearch/hermes-agent/issues/175108)，P2，`area/compression`）：与在途 PR [#175152](https://github.com/NousResearch/hermes-agent/pull/175152)（webhook/长消息不再静默截断）指向同一问题，**信号强**。
- **插件 OAuth 设备码登录**（[#152050](https://github.com/NousResearch/hermes-agent/issues/152050)，P2，`area/auth`）：目前插件 `oauth:` 客户端只能在 Hermes 主机终端执行 `hermes auth add <plugin>:<id>`，`plugin_oauth._cli_add` 拒绝 agent 会话，网关侧不可用；请求支持从已配对 DM 用 `/login` 启动。属中长期体验改进。
- **技能目录瘦身**（[#142192](https://github.com/NousResearch/hermes-agent/issues/142192)，P3）：Desktop Skills 目录为 211 个官方技能下载 63 MB 的 `skills.json` 全量快照并在浏览器端过滤，建议默认加载一方技能、迁移离开 repo-hosted JSON。与 #175162 的"去外部源"方向部分重合。
- **桌面端体验**：[#167334](https://github.com/NousResearch/hermes-agent/issues/167334) 新增扁平"Recent chats" 视图 / Group by 选项（用户明确表示重设计界面美观、仅此侧栏缺口使其考虑回退 Classic）；对应在途改进 [#167262](https://github.com/NousResearch/hermes-agent/pull/167262)（点击侧栏搜索结果后自动高亮搜索词）。
- **移动端会话列表净化**（[#148148](https://github.com/NousResearch/hermes-agent/issues/148148)，P2）：定时脚本调用 Hermes 做小任务产生的背景会话淹没主列表，建议与 #167847 一并考虑"内部会话"标识/过滤的统一方案。

## 7. 用户反馈摘要

满意与正面：

- Desktop 重设计获得明确好评——#167334 作者称"Redesigned interface is beautiful — I really love it and want to keep using it"，仅希望补上"Recent chats"视图这一侧栏缺口。

核心痛点（按场景）：

- **资源受限的本地部署受挫**：#53347 反映 16GB MacBook 跑 Ollama 被 64K 硬下限阻断，许多模型在该规模下实际可用。用户不是在质疑阈值本身，而是质疑"硬失败"而非"警告"的设计。
- **压缩/归档不透明带来数据担忧**：#175033 的"静默丢最旧消息"、#143379 的 152 条讨论、#175108 的"eliminate silent drops"，共同指向同一不满——**系统在容量压力下悄悄丢数据，用户和智能体都不知道**。这是当前最强的用户情绪来源。
- **隐私与通知可控性**：#167847 指出工具会话和 `deliver=local` cron 仍推送手机通知，"no setting can silence"；用户无法区分内部会话与真实回复。
- **登录/验证流程摩擦**：#175218 中，vault 提示把 "code" 一并禁止，导致邮箱/短信一次性验证码无法填写，而 Telegram/headless 下 `enter_code` 无回退——属自动化登录链路上的硬阻塞。
- **主机迁移即失权**：#161539 中用户迁移 Hermes home 后，自己所有旧会话变只读（pin/unpin/archive/rename 全 403），可见的心理冲击较大（"owner's own Desktop/Webapp" 被拒）。
- **自动化流水线可信度**：#62418（Kanban 返工被永久阻塞，只能手工绕过）、#174988（托管实例 cron 齐发且延迟近 2 小时），影响的是把 Hermes 用于生产化调度的用户信任。
- **小摩擦的长期存在**：#127976（每次加载技能都刷 WARNING）、#68944（`--env` 被静默吞掉不报错）——不致命但持续侵蚀 CLI 可预期性，且都已挂起数月。

沟通层面反馈：#175108 作者自行发现初版扫描基于落后约 1,780 个提交的本地检出并公开更正——反映用户在系统扫描类工作中难以确认"当前 main 是否已修"，也间接说明缺乏"修复已落地"的公开追踪。

## 8. 待处理积压

以下为长期未结、但仍具影响力的条目（按停留时长与权重排序）：

| 停留时长 | 条目 | 说明 |
|---|---|---|
| ~2 个月（2026-10-23 起） | [#143379](https://github.com/NousResearch/hermes-agent/issues/143379) | 152 条评论的架构 RFC，标签含 P4 / type/security / area/compression。讨论规模远超其他条目却仍处于开放且未决策状态。**最需要维护者给出明确的接受/拒绝/拆分结论**，否则社区会在同一议题上持续消耗。 |
| ~2 个月（2026-10-22 起） | [#143266](https://github.com/NousResearch/hermes-agent/issues/143266) | 指令文件审批门可通过 terminal / execute_code 绕过，属安全缺口，且作者明确指出与 #120000 是"distinct gap"。security 类问题开放两个月，建议给出修复计划或风险说明。 |
| ~6 个月（2026-06-27 起） | [#53347](https://github.com/NousResearch/hermes-agent/issues/53347) | 10 个赞、17 条评论，社区支持度最高，已挂 `needs-decision` 与 `sweeper:risk-compatibility`，**等待的是一个决策而非更多信息**。 |
| ~5.5 个月（2026-07-11 起） | [#62418](https://github.com/NousResearch/hermes-agent/issues/62418) | `active_pr` 重生守卫阻塞合法返工，影响 Kanban 自动化可用性，需人工 claim+spawn 绕过。 |
| ~5 个月（2026-07-21 起） | [#68944](https://github.com/NousResearch/hermes-agent/issues/68944) | `hermes mcp add` 静默吞掉 `--env`，属可复现的 CLI 解析缺陷，修复面小。 |
| ~2.5 个月（2026-10-05 起） | [#133539](https://github.com/NousResearch/hermes-agent/issues/133539) | 带 `needs-repro` 标签，系统中断被误报为用户新消息；若缺少复现信息，建议主动询问以推动闭环。 |
| ~2 个月（2026-10-20 起） | [#142192](https://github.com/NousResearch/hermes-agent/issues/142192) | Skills 目录 63 MB 冗余下载，可与 PR #175162 的技能源迁移一并评估。 |

**维护者关注建议**

1. **合并吞吐是当前最大瓶颈**：PR 待合并 46 / 已合并关闭 4，且已有 4 条带 `ci-reviewed` 的压缩相关 PR 在列（#175152、#175317、#175326、#175327）。这些相互关联、越晚合入越易产生冲突。
2. **给 #143379 一个公开结论**：152 条评论的 RFC 长期开放会持续吸引讨论资源；建议明确拆分出可落地的子项（如 provenance 保留、压缩后重读）。
3. **统一"压缩期数据完整性"叙事**：#175033（丢最旧消息）、#175326（归档副本挤占搜索）、#175327（重读被守卫替换）、#175152（静默截断）、#175108（消除静默丢弃）本质同源，建议作为一个 epic 统一跟踪与发布说明。
4. **P2 队列当日净增高**：今日新开 #174988、#175033 均无 fix PR，另有多条 11 月创建的 P2（#167847、#161539）持续开放，建议按用户可见影响重新排序而非仅按标签。

---

*数据来源：Hermes Agent (github.com/nousresearch/hermes-agent) Issues 与 Pull Requests 数据，采样日 2026-12-23。本报告仅反映所提供样本（Issues 前 20 条、PR 前 15 条）与概览统计，未列出的 30 条 Issue 与 35 条 PR 详情未纳入分析。所有链接均取自所提供数据。*

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报（2026-12-23）

## 1. 今日速览

过去 24 小时内，PicoClaw 仓库无新版本发布，也没有任何 PR 更新，合并、关闭、待合并的数量均为 0，开发侧活动处于完全静止状态。活跃度全部集中在 Issue 讨论区：共有 2 条 Issue 有更新，而且都属于新开或活跃类型，关闭数量为 0。值得注意的是，其中最受关注的一条（Issue #3417，共有 9 条评论）是社区成员发布的“活跃分支与持续维护”公告。这条公告指出，上游仓库“目前看起来处于无人维护状态”。另一条 Issue 则由 AI/ML API 团队提出，希望将该服务作为 OpenAI 兼容的 Provider 加入。整体活跃度评估为低，并且项目健康状况存在信号风险：代码侧零推进，社区侧对维护持续性提出质疑。

## 2. 项目进展

今日没有合并或关闭的 PR，因此没有功能推进或缺陷修复落地。该项目在今日没有向前推进。

## 3. 社区热点

- **Issue #3417 — [Notice] Active Fork & Continued Maintenance: afjcjsbx/picoclaw**（9 条评论，讨论最活跃）
  作者为 afjcjsbx，创建于 2026-10-06，更新于 2026-12-22。
  链接：sipeed/picoclaw Issue #3417
  诉求分析：该话题的提出原因是，上游仓库在社区看来 “appears to be unmaintained”；提出者表示社区仍有 “significant interest and demand”，因此自行建立并主动维护一个 fork，以维持项目继续前行。该话题从 10 月持续讨论至 12 月，累计 9 条评论，是当前项目最主要的社区关切点；从中可以看出，社区对维护者响应速度、版本迭代节奏以及路线图透明度存在明显焦虑，同时也表明项目需求侧并未萎缩。

- **Issue #3484 — [Feature] Add AI/ML API as a named OpenAI-compatible provider**（5 条评论）
  作者为 Lookoff-AIMLAPI，创建于 2026-12-02，更新于 2026-12-22。
  链接：sipeed/picoclaw Issue #3484
  诉求分析：发帖方是 aimlapi.com 团队，他们自述该服务为 AI 聚合平台，在一个 API 中提供 10,000+ 模型与 MCP 工具，并称已有 400k+ 用户在使用。他们希望 PicoClaw 支持配置 AI/ML API key 的用户将该服务作为具名 OpenAI 兼容 Provider 接入。这反映出外部厂商将 PicoClaw 视为值得集成的分发渠道，也说明社区对“多模型聚合、自定义 OpenAI 兼容端点”的扩展能力有真实需求。

## 4. Bug 与稳定性

今日没有报告任何 Bug、崩溃或回归类 Issue，也没有相关的修复 PR。在稳定性方面，今日没有相关内容。

## 5. 功能请求与路线图信号

- **新增具名 OpenAI 兼容 Provider：AI/ML API**（Issue #3484，Open，5 条评论，更新于 2026-12-22）
  该 Issue 请求将 AI/ML API 作为具名的 OpenAI 兼容 Provider 纳入支持范围
  链接：sipeed/picoclaw Issue #3484
  纳入判断：该项请求是纯配置或接入类扩展，实现成本相对可控，并且发帖方是服务提供方，本身有动力配合，因此具备推进条件。但今日仓库 PR 数量为 0，未见任何社区或维护者提交的实现 PR，因此目前**尚无证据**表明它会被纳入下一版本；其优先级取决于维护者是否恢复活跃。

## 6. 用户反馈摘要

- 社区侧最主要的不满意之处是**维护停滞**：Issue #3417 明确指出上游仓库“appears to be unmaintained”，这一判断促成了第三方 fork 的持续维护（afjcjsbx/picoclaw），该讨论从 10 月延续至 12 月。
- 需求侧仍保持热度：提出 fork 的用户强调社区仍有 “significant interest and demand”，这说明用户并未放弃该项目的使用场景。
- 生态侧有正向信号：第三方 AI 聚合服务商主动接洽，希望以具名 Provider 的形式集成，间接印证 PicoClaw 在个人 AI 助手/智能体客户端方向仍具备被第三方看重的位置。
- 说明：以上摘要基于 Issue 标题与摘要文本提炼，未逐条核对全部评论内容；关于满意度的进一步量化判断需要更多评论数据支撑。

## 7. 待处理积压

- **Issue #3417**（创建于 2026-10-06，已挂起约两个半月，9 条评论，仍为 OPEN）
  链接：sipeed/picoclaw Issue #3417
  提醒：这是关于项目维护归属与项目存续的元级议题，既不是普通功能需求，也不是缺陷报告。它直接影响贡献者与使用者的信心：维持 fork 的公告已经持续近三个月仍未获得明确的官方回应。建议维护者优先就以下三项给出公开表态：维护计划、维护者是否更替、fork 与上游的关系，以避免贡献者继续分流，并以最小成本安抚社区。

- **Issue #3484**（创建于 2026-12-02，超过 20 天未有合并动作，仍为 OPEN，5 条评论）
  链接：sipeed/picoclaw Issue #3484
  提醒：这是一个低成本、有外部配合方的高价值集成请求，但至今没有对应的 PR，推进状态不明，建议明确“接受、拒绝或暂缓”三选一。

## 项目健康度小结

| 维度 | 今日数据 | 判断 |
|---|---|---|
| 版本发布 | 0 | 停滞 |
| PR 更新、合并 | 0 / 0 | 停滞 |
| Issue 更新 | 2（新开或活跃）；0 关闭 | 低度活跃 |
| 主导话题 | 第三方 fork 维护公告 | 需要关注的风险信号 |
| 生态活跃度 | 第三方主动请求集成 | 积极 |

结论：项目的代码开发与社区维护两方面同时出现停滞信号，社区关注点已转为“由谁维护”的问题，而非具体功能诉求；建议运维/维护者尽快就 Issue #3417 发布明确的维护状态声明，并对外部 Provider 集成类请求给出可预期的时间表或明确答复。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报（2026-12-23）

## 1. 今日速览

- 项目进入 2026.12.0 测试周期：首个 beta（v2026.12.0-beta.1）已发布，`stable` 通道仍停留在 2026.11.0。
- 过去 24 小时 PR 活跃度显著偏高：39 条更新（31 条待合并、8 条已合并/关闭），Issues 4 条全部为开放状态、无关闭，属于高频迭代但审阅/合并速度落后于提交速度的状态。
- 今日新开 3 条 Issue 中 2 条为 Bug（Teams 定时消息丢失、`--process-after` 时区偏移），另 1 条为升级阻塞问题，升级路径稳定性成为当前核心风险点。
- 整体健康度评估：**中等偏活跃**。代码贡献与 beta 迭代积极，但升级链路（package.json 冲突、渠道同步）与 beta 版本的回归问题需要优先处理，否则会拖慢 beta → stable 的转换。

## 2. 版本发布

**v2026.12.0-beta.1**（首个 2026.12.0 测试版本）
链接：https://github.com/qwibitai/nanoclaw/releases

- 性质：早期测试构建，官方明确提示会有粗糙之处（expect rough edges）。
- 分发通道：`beta` 通道可获取；`stable` 通道仍保持 2026.11.0。
- 切换方式：`/update-nanoclaw` 支持切换通道，其内部执行 `set-channel --channel beta`。
- 相对 2026.11.0 的变更：摘要中关于"a message to a..."的内容在提供的数据中被截断，具体变更清单无法核实。
- 破坏性变更 / 迁移注意事项：所提供材料未说明；但结合今日 Issue #4731，从 v2026.11.0 升级到 `main` 会在 `package.json` 的 `prepare` 阶段停在 `phase: conflict`，升级前建议关注该问题的修复进展。

## 3. 项目进展

- **#4601 [CLOSED] chore: sync main into channels (2026.12.0-beta.1)** — 作者 glifocat，创建于 2026-11-30，今日更新并关闭
  https://github.com/qwibitai/nanoclaw/pull/4601
  将 `channels` 分支同步到 `main` 的 `e501c28f8`（即 v2026.12.0-beta.1），此前 `main` 领先 57 个 commit。维护者特别注明需使用 "Create a merge commit"，禁止 squash（此前 #4155 的 squash 曾切断 `main` 历史）。这是今日释放 beta 的关键合入动作，也说明项目对分支历史完整性有明确纪律。

- 其余 7 条已合并/关闭的 PR 在所提供数据（仅展示评论数最多的 15 条）中未列出标题与摘要，无法逐条核实其内容。

- 推进幅度小结：版本线前进一个 beta 里程碑；功能侧仍以未合并 PR 形式积累（时区解析、Agents API 模式、技能扩展等），合并节奏明显滞后于提交节奏——31 条待合并 vs. 8 条已合入，是当前最需要关注的流程指标。

## 4. 社区热点

说明：所提供数据中所有展示的 Issues/PRs 评论数与 👍 计数均为 0 或 `undefined`，**今日没有高讨论量或高反应量的帖子**。以下按"更新时间 + 关联度"列出值得关注的活跃条目：

- **#4696 [OPEN] [capability] Tavily 研究成本护栏**（唯一有评论的 Issue，1 条评论，创建 2026-12-17，更新 2026-12-23）
  https://github.com/qwibitai/nanoclaw/issues/4696
  诉求：在非 Claude 提供方（OpenCode on Gemini）上，单轮研究没有任何限制——既不限 Tavily 调用次数，也不限单次返回文本量。这是**成本控制 / 可观测性**导向的诉求，反映用户在把 NanoClaw 交给外部模型运行时缺乏预算边界。

- **#4728 [OPEN] fix(agent-runner): 记忆 hook 控制在 10k 上限并增加上下文体积监控**（core-team，更新 2026-12-23）
  https://github.com/qwibitai/nanoclaw/pull/4728
  背景：Claude Code 对 `SessionStart` hook 输出上限为 10,000 字符，超限会被替换成 `<persisted-output>` 指针加 2KB 预览；而 `renderMemorySection()` 原按 16,000 字符预算。诉求是**记忆注入静默截断**问题。

- **#4740 [OPEN] feat(timezone): 每会话时区解析 hook + 每任务 `--timezone`**（更新 2026-12-23）
  https://github.com/qwibitai/nanoclaw/pull/4740
  反映多时区用户对定时任务本地时间语义的明确需求，与今日 Bug #4736 属同一问题域。

## 5. Bug 与稳定性

按严重程度排列：

**高 — #4731 [OPEN] `/update-nanoclaw` 从 v2026.11.0 升级时因 `package.json` 冲突中止**
作者 glifocat，创建/更新 2026-12-22
https://github.com/qwibitai/nanoclaw/issues/4731
- 现象：升级到当前 `main` 时停在 `prepare` 阶段的 `phase: conflict`。
- 原因：安装流程会向 `package.json` 写入依赖（每次默认安装的 `@onecli-sh/sdk`、一个渠道适配器、`container/agent-runner` 中的 `@cursor/sdk` 等）。
- 影响：**所有 v2026.11.0 存量用户升级到 2026.12.0-beta 的路径受阻**，直接压低 beta 采纳率。今日数据中未见对应 fix PR。
- 关联风险：#4666 指出仓库中跟踪了 `.claude/scheduled_tasks.lock`，在检出目录中使用 Claude Code 调度器会导致 `/update-nanoclaw` 拒绝运行——属同一"升级被阻塞"类别，但该问题**已有 fix PR #4666**（待合并）。
  https://github.com/qwibitai/nanoclaw/pull/4666

**中 — #4742 [OPEN] [kind/bug, triage/unresolved] Teams：线程被删除后，带文本+附件的定时消息丢失**
作者 glifocat，创建/更新 2026-12-23，无评论
https://github.com/qwibitai/nanoclaw/issues/4742
- 影响版本：v2026.12.0-beta.1（`e501c28f8`）。
- 场景：定时任务在其线程中回复，但该线程已被删除时，包含文本与文件的消息丢失。作者在 macOS 上通过读码与测试复现，并说明平台无关。**尚无 fix PR**，状态为 `triage/unresolved`。

**中 — #4736 [OPEN] [bug] 本地 `--process-after` 时间在 DST 切换附近偏移一小时，或毫秒被重复计入**
作者 xuexiaowengh，创建/更新 2026-12-23，无评论
https://github.com/qwibitai/nanoclaw/issues/4736
- 影响接口：`ncl tasks create/update --process-after`；环境 Linux x86_64 / Node.js 26.15.1 / Vitest 5.1.0，基于 `main` 的 `b0137b463349acad0c51bcc3d1013f0aa6fee645`。
- 潜在 fix：#4740（per-task `--timezone` 与时区解析 hook）可能覆盖其部分根因，但**尚无针对该 Bug 的专用修复**。

**低 — PR 中待合并的修复类条目（均为 OPEN，尚未落地）**
- #4663 fix(claude): 被拒绝的回合应干净结束；回合中发送走 `send_message` — `stop_reason: "refusal"` 曾把空/部分文本当正常结果返回（无回退或回退也被拒时）
  https://github.com/qwibitai/nanoclaw/pull/4663
- #4648 fix(imessage): 本地后端原生运行于 `@spectrum-ts/imessage-local` — 消息发给部分联系人不到达，或以 SMS 而非 iMessage 到达
  https://github.com/qwibitai/nanoclaw/pull/4648
- #4741 fix(add-onecli): 在 openSUSE/SLES 主机上找到 CA bundle — `combinedCaBundle` 仅检查 macOS/Alpine、Debian 等路径，导致非 Node 客户端无法通过 TLS 访问 OneCLI 网关
  https://github.com/qwibitai/nanoclaw/pull/4741
- #4637 fix(add-opencode): 限制 `spawnOpencodeServer` 保留的启动输出 — 原实现会累积服务器整个生命周期的 stdout/stderr（长期运行的资源泄漏）
  https://github.com/qwibitai/nanoclaw/pull/4637
- #4669 fix(container): 分组镜像构建透传主机代理设置 — 仅有出站代理的主机上 `docker build` 无法联网
  https://github.com/qwibitai/nanoclaw/pull/4669
- #4627 fix(log): 每条日志加日期 — 日志仅含时分秒（如 `[14:19:03.120]`），跨周日志易把旧错误误读为当前错误
  https://github.com/qwibitai/nanoclaw/pull/4627
- #4638 fix(hooks): 仅格式化已暂存的 TypeScript 文件 — `.husky/pre-commit` 原先无条件跑 `pnpm run format:fix`

## 6. 功能请求与路线图信号

- **研究成本护栏（#4696）** — 明确的需求：为 Tavily 增加小结果集模式与"每轮研究预算"。目前**无对应 feature PR**，若要在 2026.12.0 落地需尽快排期。
  https://github.com/qwibitai/nanoclaw/issues/4696

- **每任务/每会话时区（#4740，PR 已开）** — 可插拔 per-session 时区解析 hook、agent-runner 时钟动态更新、显式 `--timezone`。达核心团队 + 多 area 标签，且能缓解 #4736，**纳入 2026.12.x 的可能性较高**。
  https://github.com/qwibitai/nanoclaw/pull/4740

- **密钥无关的远程 MCP 技能 `/add-spork-tool`（#4714）** — 仿 `/add-tavily-tool`，为 agent group 提供 Spork 托管远程 MCP 沙盒的无密钥访问（`https://mcp.spork.run/try`，每周 10 个免费额度），并以 OneCLI vault 升级到完整版。
  https://github.com/qwibitai/nanoclaw/pull/4714

- **Linear 渠道 Agents API 模式（#4650）** — 通过 `LINEAR_MODE=agent-sessions` 走 Linear Agents API（`mode: 'agent-sessions'`），使 OAuth 应用可被 @ 提及或指派，而不是回应每条评论。**显式 opt-in，风险可控**。
  https://github.com/qwibitai/nanoclaw/pull/4650

- **OneCLI 升级（#4674）** — `/add-onecli` 从网关 1.45 升到 3.3.1，含存量安装升级路径，明确"只做新 OneCLI 必需改动、不做重构"。
  https://github.com/qwibitai/nanoclaw/pull/4674

- **iMessage 本地后端安装与迁移（#4649，依赖 #4648）** — 更新 `/add-imessage` 并迁移既有本地安装，避免适配器变更后失效。
  https://github.com/qwibitai/nanoclaw/pull/4649

## 7. 用户反馈摘要

说明：今日 Issues 评论总量为 1（#4696），以下提炼自 Issue/PR 描述中的用户陈述，而非讨论串：

- **不满意：外部模型提供方下成本不可控。** 用户 hadarbas 在使用 OpenCode on Gemini 跑定时研究助手时，单轮内 Tavily 调用次数与返回文本量均无上限（#4696）。核心痛点是**无人值守运行缺少护栏**，不只是省费用。
- **不满意：升级路径脆弱。** 两条独立反馈指向同一模式：安装过程向 `package.json` 注入依赖导致升级冲突（#4731）；仓库跟踪了 Claude Code 的 lock 文件导致 `/update-nanoclaw` 拒绝运行（#4666）。用户对"自定义安装 vs. 可升级性"之间的抵触点敏感。
- **不满意：定时/多时区任务的时间语义不可靠。** `--process-after` 在 DST 附近漂移、毫秒被计算两次（#4736）；定时消息在线程被删时静默丢失（#4742）。共同特征是**无人值守任务的失败是静默的**。
- **不满意：消息通道可达性与平台差异。** iMessage 本地后端下部分联系人消息不到达或降级为 SMS（#4648）；openSUSE/SLES 主机上非 Node 客户端无法通过 TLS 访问 OneCLI 网关（#4741）；仅代理主机上分组镜像构建无法联网（#4669）。
- **使用场景画像：** 定时研究助手、多时区团队协作、Teams/Linear/iMessage 多通道接入、基于 agent group 的容器化运行。
- **满意/正向信号：** 数据中无明确正面反馈条目。可间接观察到的正面信号是维护者对 beta 通道、分支历史与 core-team 标签的规范运作（#4601、#4728、#4740）。

## 8. 待处理积压

今日"更新"的 PR 多数创建于 11 月底至 12 月中旬，已滞留 10–23 天，且全部为 OPEN。按滞留时间与影响排序：

- **#4601**（2026-11-30 创建，今日已关闭）— 已完成，但目前未见后续 `channels` 同步节奏说明，需关注 2026.12.0 后续 beta 是否重复类似同步成本。
  https://github.com/qwibitai/nanoclaw/pull/4601

- **#4627**（2026-12-03 创建，滞留 20 天）fix(log): 每条日志加日期 — 改动小、收益明确（避免误读旧错误），建议优先合并。
  https://github.com/qwibitai/nanoclaw/pull/4627

- **#4637**（2026-12-05，滞留 18 天）fix(add-opencode): 限制 OpenCode 服务器输出缓冲 — 长期运行场景的内存增长隐患。
  https://github.com/qwibitai/nanoclaw/pull/4637

- **#4638**（2026-12-05，滞留 18 天）fix(hooks): 仅格式化已暂存 TS 文件 — 提交体验与 CI 噪声问题。
  https://github.com/qwibitai/nanoclaw/pull/4638

- **#4648 / #4649**（2026-12-07，滞留 16 天）iMessage 本地后端修复与安装迁移 — **两者存在依赖关系**，需一起审阅；涉及消息不可达，属用户可见功能故障。
  https://github.com/qwibitai/nanoclaw/pull/4648 · https://github.com/qwibitai/nanoclaw/pull/4649

- **#4663**（2026-12-10，滞留 13 天）fix(claude): refusal 回合干净结束 + 回合中发送路由 — 影响 Claude 提供方在无回退配置下的输出质量。
  https://github.com/qwibitai/nanoclaw/pull/4663

- **#4666**（2026-12-11，滞留 12 天）fix: 停止跟踪 `scheduled_tasks.lock` — 与 #4731 同属升级阻塞，**建议与 #4731 一并处理**。
  https://github.com/qwibitai/nanoclaw/pull/4666

- **#4669**（2026-12-11，滞留 12 2 天）fix(container): 分组镜像构建透传代理 — 企业/受限网络环境阻塞项。
  https://github.com/qwibitai/nanoclaw/pull/4669

- **#4674**（2026-12-13，滞留 10 天）feat(add-onecli): 升级到 OneCLI 3.3.1 — 跨度大（1.45 → 3.3.1）需实机验证，是当前滞留最久的功能型 PR。
  https://github.com/qwibitai/nanoclaw/pull/4674

- **#4728**（2026-12-22，标记 core-team）记忆 hook 10k 上限与上下文体积监控 — 属静默功能损坏（记忆被截断后仅剩 2KB 预览），建议提升优先级。
  https://github.com/qwibitai/nanoclaw/pull/4728

- **#4696**（2026-12-17 创建，至今仅 1 条评论）研究成本护栏 — **唯一有讨论但无实现**的功能请求，且未纳入任何 PR，需维护者明确表态是否排入 2026.12.0。
  https://github.com/qwibitai/nanoclaw/issues/4696

- **#4731**（2026-12-22）升级冲突 — 今日无 fix PR，是当前 beta 推广的最大单点阻塞。
  https://github.com/qwibitai/nanoclaw/issues/4731

---

*数据来源：GitHub 上 `qwibitai/nanoclaw`（Issue/PR 链接显示为 `nanocoai/nanoclaw`）在 2026-12-23 的抓取快照。所提供材料仅包含 15 条 PR 与 4 条 Issue 的摘要，其余 24 条 PR 与摘要被截断部分无法核实。*

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# NullClaw 项目动态日报
**日期：2026-12-23** | 数据来源：NullClaw GitHub 仓库（github.com/nullclaw/nullclaw）

---

## 1. 今日速览

今日仓库活跃度**低**：唯一的事件是 2 条 PR 更新，无新 issue 汇报，也无新版本发布。PR #1091（Keenable 网络搜索 provider）已于 2026-12-22 关闭并并入主干，为 `web_search` 增加了一个免 API Key 的搜索后端；PR #1107（子代理沙箱修复）于今日新开、尚未合并，属于安全相关的回退修复。整体看，项目今日处于"稳步收尾、低频提交"的状态：一条功能通道已打通，一条安全缺口正在被修补，但社区讨论面基本静默，需要留意维护者响应节奏与积压 PR。

---

## 2. 版本发布

今日无新版本发布（无 Releases 数据），本节省略。

---

## 3. 项目进展

**已合并/关闭（1 条）**

- **PR #1091 `feat(web_search): add Keenable provider (no API key required)`** — 作者 KGKallasmaa，创建 2026-11-03，更新 2026-12-22，状态 **CLOSED**。
  链接：https://github.com/nullclaw/nullclaw/pull/1091
  该 PR 新增 `src/tools/web_search_providers/keenable.zig`，将 **Keenable** 接入为 `web_search` 的可用 provider；关键卖点是**无需 API Key**——无 Key 时调用公共服务端点 `POST https://api.keenable.ai/v1/search/public`。这条改动补齐了"零配置即可用搜索"的能力，降低了新用户上手门槛，也让 `web_search` 的 provider 层从多选项走向可替换的标准插件形态。**推进程度**：功能性增量，单体中等规模；值得注意的是该 PR 在仓库中停留约 7 周后才落地，属于典型的"功能已就绪、等待合并"循环。

**待处理（1 条）**

- **PR #1107 `fix(subagent): run subagent shell commands in the configured sandbox`** — 作者 RamiNoodle733，创建/更新均为 2026-12-23，状态 **OPEN**。
  链接：https://github.com/nullclaw/nullclaw/pull/1107
  摘要显示：由 `spawn` 派生的子代理执行 shell 命令时**跳过了配置的沙箱**，根因是 `subagentTools` 构造 `ShellTool` 时未传入 `sandbox_backend`；补丁将 `security.sandbox.backend` 与启用标志从 `SubagentManager` 向下传递。**推进程度**：修复类、安全相关，合并后能统一主代理与子代理的隔离级别，属于项目安全模型一致性的关键一环。

---

## 4. 社区热点

今日**无实质社区讨论热点**：数据中 2 条 PR 的评论数均未采集到有效值（`undefined`），点赞均为 0，Issues 区 0 条。

如需关注，可优先看这两条（讨论度虽低，但技术含量高）：

| PR | 状态 | 链接 | 关注理由 |
|---|---|---|---|
| #1107 | OPEN | https://github.com/nullclaw/nullclaw/pull/1107 | 子代理沙箱旁路——安全模型一致性 |
| #1091 | CLOSED | https://github.com/nullclaw/nullclaw/pull/1091 | 免 Key 搜索接入——零配置体验 |

**诉求分析**：#1107 背后是"多代理架构下安全配置必须向下继承"的工程诉求；#1091 背后是"降低使用门槛、避免强依赖付费/登录型 API 密钥"的产品诉求。两条 PR 指向同一方向——**让 NullClaw 在开箱即用与可控隔离之间保持平衡**。

---

## 5. Bug 与稳定性

按严重程度排列（今日仅 1 条，且有 fix PR）：

- **【高｜安全隔离】子代理 shell 命令未走配置沙箱**
  PR #1107（OPEN，需合并）——`spawn` 出来的子代理调用 `ShellTool` 时缺少 `sandbox_backend`，导致 `security.sandbox.backend` 配置对子代理**不生效**。这意味着即使主代理已开启沙箱，子代理仍可能在宿主环境以更低约束执行命令，属于策略绕过而非崩溃。
  → **已有 fix PR：是**（https://github.com/nullclaw/nullclaw/pull/1107），建议优先评审合并，并核查是否存在其他 `*Tool` 构造路径同样漏传 `sandbox_backend`。
- 今日**无**崩溃、回归或新报 Bug（Issues 更新 0 条）。

---

## 6. 功能请求与路线图信号

今日无新 users' issues，功能信号只能从 PR 层反推：

1. **可插拔 `web_search` provider 生态**（PR #1091 已关闭合并）：
   `src/tools/web_search_providers/` 目录下的 provider 抽象已被验证，Keenable 以"无 API Key + 公共端点"模式接入。**判断**：`web_search` 后续很可能继续沿 provider 化扩展，下个版本的看点会从"是否支持某家搜索"转向"provider 配置与回退策略（公共端点限流时的 fallback）"。
2. **子代理沙箱策略继承**（PR #1107 待合并）：
   一旦落地，`SubagentManager` → `ShellTool` 的配置传递链路就成型，可作为后续子代理权限模型（网络、文件系统、超时）扩展的基线。**判断**：较可能被纳入下一版本，建议与沙箱相关文档同步更新。

---

## 7. 用户反馈摘要

今日 Issues 更新为 0 条，**无 Issues 评论可供提炼**，无法给出真实用户痛点、使用场景或满意度样本。当前可用信号仅来自 PR 作者描述：

- 可感知的痛点方向（据 PR #1107）：用户/维护者期望 `security.sandbox.backend` 这类安全配置**全局一致生效**，而不是在主代理生效、子代理失效。
- 可感知的价值方向（据 PR #1091）：对"无 API Key 即可用的公共搜索端点"有明确需求，说明部分用户不愿或无法配置外部付费凭证。

⚠️ 提醒：基于单日 0 issue 的数据，本节结论不具备统计代表性，建议结合周维度累积数据复核。

---

## 8. 待处理积压

- **PR #1107**【OPEN，当日新开，尚不构成积压，但优先级高】：https://github.com/nullclaw/nullclaw/pull/1107
  安全类回退修复，建议缩短评审窗口，避免沙箱旁路在主干上存续过久。
- **PR #1091**【CLOSED，曾长期开放】：https://github.com/nullclaw/nullclaw/pull/1091
  自 2026-11-03 创建到 2026-12-22 更新，跨约 7 周。**流程建议**：对"零依赖、无 API Key"类低风险功能 PR 设定更短的首次响应 SLA，避免作者流失与功能陈旧（长时间开放期间主干可能已重构，合并时需重新 rebase 验证）。
- Issues 侧**无积压记录**（今日 0 条，无法识别长期未响应项）；建议维护者从仓库全量 issue 列表中单独核查"超期无标签/无响应"条目，本日报数据未覆盖该维度。

---

### 项目健康度评估（基于今日数据）

- 提交/合并节奏：低（1 支撑合并、1 支撑在途）
- 社区互动度：低（0 issue、评论数缺失、0 反应）
- 安全类事项：中等偏关注（1 条沙箱隔离缺陷待合并）
- 数据完整度：**偏低**——评论数为 `undefined`、链接为文本标识而非完整 URL，建议在数据采集侧补齐 `comments`、`reactions`、`merged_at`、`labels` 字段，以便后续计算响应时长与社区热度。


</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报（2026-12-23）

> 数据来源：netease-youdao/LobsterAI · 统计窗口：过去 24 小时

---

## 1. 今日速览

项目今日处于**高吞吐的维护迭代状态**：24 小时内 12 条 PR 全部处于已合并/关闭状态（待合并 0 条），无新版本发布，Issues 侧仅有 2 条新开账号申诉，无已关闭 Issue。

工程重心明显集中在**多端稳定性与基础设施重构**：Host IPC 从内部 TCP loopback 迁移至系统原生通道、DeepSeek Harness 升级至 0.3.0-rc.5 并附带 30 个版本化运行时补丁、PDF 能力接入 Darkline 工具链，是今日三条主线推进。

社区侧信号偏负面但集中在单一主题——两条 Issue 均为**账号被停用/临时限制的解封申诉**，其中一条披露了"接入第三方应用 magpie 做反向代理"的使用方式，提示封禁策略（禁止第三方反向代理/插件转接）已在实际执行，可能成为后续用户沟通与文档的痛点。今日无评论激增或高反应条目（所有条目 👍 均为 0，评论数 0–1），**社区互动强度低、合入节奏高**，整体健康度良好但用户侧信任风险需关注。

---

## 2. 版本发布

今日无新版本发布（0 个 Release）。

---

## 3. 项目进展

今日 12 条 PR 全部已合并/关闭，无待合并积压，按推进方向分类如下：

**基础设施重构（影响面最大）**
- **PR #3528 — refactor(ipc): 以原生 Host IPC 替换内部 loopback 代理**（fisherdaddy）
  用统一的 `LobsterHostIpcServer` 取代 main ↔ DSH 之间的 TCP loopback 服务，改为单一 OS 原生通道（Windows Named Pipe / macOS·Linux Unix Domain Socket）HTTP 服务，并使用临时凭据鉴权。
  https://github.com/netease-youdao/LobsterAI/pull/3528
- **PR #3529 — feat(dsh): DeepSeek Harness 升级至 0.3.0-rc.5**（fisherdaddy）
  `package.json` 中 `dsh.version` 由 `0.3.0-rc.4` 升至 `0.3.0-rc.5`，并新增对应版本化运行时补丁目录（30 个 `.cjs` 补丁 + 2 个 `.mjs` helper），适配 `11-bind-pwsh-approval.cjs` 等。
  https://github.com/netease-youdao/LobsterAI/pull/3529

**新能力**
- **PR #3517 — feat(pdf): 集成 Darkline 阅读器与 PDF 工具**（liuzhq1986）
  在 artifact 与资料库预览中加入 Darkline PDF 能力：打开阅读器、搜索与文本提取、OCR、文件比对、导出与页面重排；通过 preload 与 DSH 暴露 PDF 操作。
  https://github.com/netease-youdao/LobsterAI/pull/3517
- **PR #3525 — feat(providers): 支持自定义模型思考深度与目录元数据**（fisherdaddy）
  为自定义/BYOK 模型增加 per-model `thinkingLevelMap`，可在模型编辑器中配置可选思考深度及 API 参数传值，并在聊天模型选择器中切换。
  https://github.com/netease-youdao/LobsterAI/pull/3525

**稳定性与体验修复**
- **PR #3527 — fix(media): 展示图片/视频生成的积分差额**（Mind-Hand）
  生成返回 `40204` 时不再误导用户等待周期重置，改为展示 `requiredCredits` / `availableCredits` / `shortfallCredits`（最多 6 位小数）并说明未扣费；旧服务端缺明细时降级提示。
  https://github.com/netease-youdao/LobsterAI/pull/3527
- **PR #3524 — fix(remote): 修复超时与重连后移动端问题处理**（liuzhq1986）
  iOS / Android / 鸿蒙在问题卡片顶部展示超时、离线、同步、仅限电脑回答等状态；重连后保留选择并重新开放提交；Electron 主进程对临时断线的 DSH 问题保留原截止时间并在重连时校验内容、归属与轮次；三端真机验证。
  https://github.com/netease-youdao/LobsterAI/pull/3524
- **PR #3522 — fix(cowork): 保留预设上下文并停止提醒**（liuzhq1986）
  虚拟模型解析后保留包的模型上下文窗口元数据；将当前与历史 DSH 进度提醒视为被动上下文，使桌面端停止请求可被确认；补充回归覆盖。
  https://github.com/netease-youdao/LobsterAI/pull/3522
- **PR #3521 — fix(git): 避免 macOS 钥匙串重置弹窗**（liuzhq1986）
  为 LobsterAI 启动的 Git 子进程提供只读 `osxkeychain` 助手，转发 get、忽略 store/erase，保留其他凭据助手调用顺序；覆盖 DSH、插件与技能安装、工作区状态与差异查询等场景。
  https://github.com/netease-youdao/LobsterAI/pull/3521
- **PR #3520 — fix(cowork): 工作目录不可用时保留草稿与权限**（liuzhq1986）
  修复"发送首条消息前移动所选文件夹"导致进入临时会话、以及未保存 ID 查权限时回退到工作区默认值（即使默认是全量访问）的问题。
  https://github.com/netease-youdao/LobsterAI/pull/3520
- **PR #3519 — fix(im): 引导定时任务使用内置群聊投递**（liuzhq1986）
  补充 #3502 的群聊投递提示，创建/执行定时任务时明确由 LobsterAI 回推结果，避免模型另写脚本重复发群；补充飞书、钉钉普通群回归用例（原群 ID、机器人实例、投递渠道）。验证：相关 130 项测试 + 主进程编译 + ESLint 通过，加装 xlsx 补丁后定时任务与 Excel 预览 141 项测试通过；**尚未实测真实群聊推送**。
  https://github.com/netease-youdao/LobsterAI/pull/3519
- **PR #3518 — fix(companion): macOS 面板从 Dock/窗口菜单/调度中心隐藏**（fisherdaddy）
  桌面伴侣 `BrowserWindow` 面板设置 `hiddenInMissionControl: true` 与 `excludedFromShownWindowsMenu = true`，避免出现在 App Exposé、窗口菜单与 Dock 右键窗口列表。
  https://github.com/netease-youdao/LobsterAI/pull/3518
- **PR #3516 — fix(renderer): 显示平台快捷键并修复资料库 Word 预览**（liuzhq1986）
  Markdown 编辑器工具栏复用快捷键格式化逻辑（macOS 显示 ⌘，Windows/Linux 显示 Ctrl）并同步辅助功能标签；资料库 Word 预览取消弹窗底部圆角以修复卡在加载状态。验证：ESLint、`npx tsc` 及 24 项相关测试通过。
  https://github.com/netease-youdao/LobsterAI/pull/3516

**进展评估**：今日合入以修复为主（9 条 fix/refactor），新功能 2 条（PDF 工具链、模型思考级别），且覆盖 macOS / Windows / Linux / iOS / Android / 鸿蒙多端，跨端一致性投入显著。IPC 与 DSH 升级属于有升级风险的底层变更，需关注后续版本验证。

---

## 4. 社区热点

今日讨论量整体偏低，两条活跃 Issue 均为账号申诉，评论各 1 条、👍 均为 0：

1. **Issue #3526 [OPEN] 申诉，账号被封，恳请解封**（rizxfrog，2026-12-23 创建）
   服务端返回 `code: 40302`，`accountAccess.state = "DISABLED"`，提示"账号已停止提供服务。请通过官方渠道使用有道龙虾；如有异议，请联系客服。"（serverTime `2026-12-23T08:08:07Z`）
   https://github.com/netease-youdao/LobsterAI/issues/3526

2. **Issue #3523 [OPEN] 申诉：账号被临时限制至 12-24**（cqcslsy，2026-12-23 创建）
   手机号 176****2237，提示"账号暂时无法使用相关服务，预计于 2026-12-24 11:06:28 (UTC+08:00) 恢复"；标准套餐与账内积分 3977.04 均于 2026-12-23 到期（积分系单独付费购买）。用户自述将 LobsterAI 接入第三方应用 **magpie** 做反向代理/插件转接，违反了"请通过有道龙虾官方客户端或官网使用服务，勿通过第三方反向代理或插件"的规定，已停止该用法并请求提前解封。
   https://github.com/netease-youdao/LobsterAI/issues/3523

**诉求分析**：
- 申诉集中在**账号封禁/限制的处置与解封流程**，#3523 还叠加了**付费积分到期与限时限制冲突**的时效性压力（限制 12-24 恢复，积分 12-23 到期），用户对"封禁期间无法消耗已付费额度"高度敏感。
- 两条申诉都引用了"请通过官方渠道使用"的服务条款，说明该规则已进入执行期，但用户对该规则的**可见性与第三方客户端（magpie 类反向代理、插件转接）的合规边界**认知不足。
- 建议：除人工客服响应外，可考虑在客户端内提供更显式的合规提示与状态可视化（剩余限制时间、到期资产说明），减少此类高情绪 Issue 的直接涌入。

---

## 5. Bug 与稳定性

今日 Issues 侧**无新增 Bug/崩溃/回归报告**，修复全部来自已合入 PR。按严重程度排列如下（均已修复）：

| 级别 | 问题 | 修复 PR |
|---|---|---|
| 高（可用性中断） | 超时/离线/重连后移动端无法回答问题、无法在原会话继续对话（iOS / Android / 鸿蒙 / Electron 主进程链路） | 已修复 [#3524](https://github.com/netease-youdao/LobsterAI/pull/3524) |
| 高（平台弹窗干扰） | macOS 保存 Git 凭据时弹出"找不到钥匙串/还原为默认"，DSH 沙箱下写入失败报 100001 | 已修复 [#3521](https://github.com/netease-youdao/LobsterAI/pull/3521) |
| 中（数据/权限） | 发送首条消息前移动工作目录会落入临时会话；未保存 ID 的权限查询回退到工作区默认值，即使默认是全量访问 | 已修复 [#3520](https://github.com/netease-youdao/LobsterAI/pull/3520) |
| 中（功能卡死） | 资料库 Word 预览停留在加载状态（弹窗底部圆角遮挡命中测试） | 已修复 [#3516](https://github.com/netease-youdao/LobsterAI/pull/3516) |
| 中（误导性提示） | 图片/视频生成 `40204` 时让有余额用户误等待周期重置，未展示所需/可用/差额 | 已修复 [#3527](https://github.com/netease-youdao/LobsterAI/pull/3527) |
| 低（流程冗余） | 定时任务可能由模型另写脚本重复向群聊推送结果 | 已修复 [#3519](https://github.com/netease-youdao/LobsterAI/pull/3519)（未实测真实群聊推送） |
| 低（界面噪音） | macOS 桌面伴侣面板出现在 Dock 右键列表、窗口菜单与调度中心 | 已修复 [#3518](https://github.com/netease-youdao/LobsterAI/pull/3518) |
| 低（协作细节） | 虚拟模型解析后丢失模型上下文窗口元数据；DSH 进度提醒未被视作被动上下文，导致桌面端停止请求无法确认 | 已修复 [#3522](https://github.com/netease-youdao/LobsterAI/pull/3522) |

**风险提示**：PR #3528（IPC 通道从 TCP loopback 迁移到 Named Pipe/UDS）与 PR #3529（DSH rc.4 → rc.5，含 30 个运行时补丁）属于底层架构变更，虽为已关闭状态但尚无新 Release 承载，建议在下一个版本中重点回归验证。

---

## 6. 功能请求与路线图信号

今日 Issues 中**无明确的功能请求**。路线图信号主要来自已合入 PR 的技术路线取向：

- **BYOK 与模型能力自定义深化**（[#3525](https://github.com/netease-youdao/LobsterAI/pull/3525)）：`thinkingLevelMap` + 目录元数据说明项目正在向"可配置多模型提供方"方向扩展，自定义模型的可控性（思考深度、参数传值）成为一等公民。
- **文档/资料处理能力下沉到本地工具链**（[#3517](https://github.com/netease-youdao/LobsterAI/pull/3517)）：PDF 阅读、OCR、比对、导出重排接入 artifact 与资料库预览，并同时暴露给 DSH，表明"Agent 可调用的文档工具"是重点投入方向。
- **跨端远程协作的健壮性**（[#3524](https://github.com/netease-youdao/LobsterAI/pull/3524)、[#3520](https://github.com/netease-youdao/LobsterAI/pull/3520)）："仅限电脑回答"、"问题归属与轮次校验"等状态机细化，说明移动端/远程场景从"能用"推进到"状态一致"。
- **IM 群聊投递由平台托管而非模型脚本**（[#3519](https://github.com/netease-youdao/LobsterAI/pull/3519)）：持续收敛模型自写脚本的副作用，与 #3502 一脉相承。
- **凭据与安全边界加固**（[#3521](https://github.com/netease-youdao/LobsterAI/pull/3521)、[#3528](https://github.com/netease-youdao/LobsterAI/pull/3528)）：只读凭据助手、临时令牌鉴权的原生 IPC，安全与沙箱合规是持续主线。

若合并节奏延续，上述能力预计随下一个正式版本一同对外发布；但今日**无 Release**，具体定版时间在给定数据中不可判断。

---

## 7. 用户反馈摘要

来源：Issue #3523、#3526 两条申诉（每条 1 条评论，👍 均为 0）。

**真实痛点**
- **合规边界不清**：用户把客户端接到第三方反向代理/插件（magpie）以做转接，被判定违反服务条款；用户是在被封后才知道边界，事后主动"已停止第三方代理并整改"。
- **封禁影响付费资产**：#3523 明确指出标准套餐与 3977.04 积分均在 2026-12-23 到期，而账号限制至 2026-12-24 11:06:28，形成"解封即过期"的时间落差。
- **申诉通道未知**：#3526 收到的系统提示仅指向"联系客服"，用户转而以 GitHub Issue 方式申诉，反映**正式申诉入口与响应时效对用户不透明**。

**使用场景**
- 通过第三方工具链扩展 LobsterAI 自身能力（反向代理/插件转接），属本地集成而非商业滥用用途，用户期望得到一次性整改机会。

**不满意之处**
- 限制期与已付费额度到期时间重叠，用户请求"今日提前解封"未获明确回应路径；两条申诉均仅 1 条评论、无点赞，未见维护者在 Issue 中给出可预期的时间线与结论。

**满意之处**：今日数据中无正面反馈内容。

---

## 8. 待处理积压

今日数据中**未出现长期未响应的重要 Issue 或 PR**，且 PR 侧待合并数为 0，无过夜积压。以下为需要留意的事项：

1. **Issue #3526**（[链接](https://github.com/netease-youdao/LobsterAI/issues/3526)）与 **Issue #3523**（[链接](https://github.com/netease-youdao/LobsterAI/issues/3523)）：均为 OPEN 状态，创建与最后更新均为 2026-12-23，各仅 1 条评论。虽非长期积压，但因涉及**付费资产与限时解封**，建议当日给出明确处置结论与时限，避免升级为舆情。
2. **PR #3519**（[链接](https://github.com/netease-youdao/LobsterAI/pull/3519)）：作者自述"尚未实测真实群聊推送"，飞书/钉钉线上链路验证待补，建议在发布前完成端到端验证。
3. **底层变更的发布前回归**：PR #3528（IPC 原生通道）与 PR #3529（DSH rc.5 + 30 个运行时补丁）已关闭但无对应 Release，需安排版本承载与回归计划。
4. **流程建议**：账号申诉属客服范畴，建议在仓库侧提供 Issue 模板引导至官方申诉渠道，降低工程侧噪音并提升用户响应体验。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报（2026-12-23）

**仓库**: [moltis-org/moltis](https://github.com/moltis-org/moltis)

---

## 1. 今日速览

今日项目无新增 Issue（新开 0、关闭 0）、无新版本发布，社区讨论与反馈处于静默状态。PR 侧有 3 条更新且全部为关闭/合并状态，均出自作者 `penso`，集中在安全授权、iOS 设计系统重构与官网社交卡片样式三个方向。其中最值得关注的是安全类 PR #1343，将 API-key scope 校验扩展到 auth、REST、GraphQL 与终端路由，属于面向多入口一致性的加固。整体看，这是一个以维护者单人推进为主、当日无外部输入的低互动工作日，项目健康度平稳但社区参与度偏低。

---

## 2. 版本发布

今日无新版本发布，无 Releases 数据。

---

## 3. 项目进展

今日 3 条 PR 全部关闭，按价值排序：

1. **[PR #1343](https://github.com/moltis-org/moltis/pull/1343) `fix(security)`: 在 auth、REST、GraphQL 与终端路由中强制执行 API-key scope**（作者 penso，创建 2026-12-07，更新 2026-12-23）
   - 摘要显示：将 API-key scope 授权一致地覆盖到 credential/vault 管理、配置、备份导出/导入、host terminal 的 HTTP/WebSocket、GraphQL 的 query/mutation/subscription、headless `/api/rpc` 以及同类路由。
   - 意义：这是一次跨入口的授权面收敛，直接作用于多入口暴露的权限一致性，是今日技术权重最高的改动。该 PR 从创建到关闭历时约 16 天，说明涉及面较广、评审周期较长。
   - _注：摘要原文在此处被截断（"and sibling R..."），后续覆盖范围无法确认。_

2. **[PR #1406](https://github.com/moltis-org/moltis/pull/1406) `refactor(ios)`: 共享设置行并记录 gateway 设计系统**（作者 penso，创建 2026-12-19，更新 2026-12-23）
   - 摘要显示：新增含 11 个 iPhone 原型图的视觉指南，将全部 33 个 web 设置目标映射到 6 个 gateway 分类；并抽离共享组件（"Extract sha..."，此处摘要截断）。
   - 意义：iOS 端设置项与 Web 端 IM 配置体系开始对齐，属于结构性整理，降低后续双端设置项分叉的成本。

3. **[PR #1408](https://github.com/moltis-org/moltis/pull/1408) `style(website)`: 刷新 OpenGraph 与 Twitter 社交预览卡片**（作者 penso，创建 2026-12-20，更新 2026-12-23）
   - 摘要显示：以暖色编辑风 C1 版式刷新 `website/og-card.html` 与 `website/twitter-card.html`，改用新的 3D macOS/iOS Moltis 应用图标（`apps/desktop/app/icon.png`），并替换旧的 18-tag 墙。
   - 意义：面向对外传播与分享链路的品牌一致性，非功能性改动。

**整体推进评估**：今日净推进为「1 项安全加固 + 1 项 iOS/Web 设置体系对齐 + 1 项品牌样式刷新」，功能增量有限，质量与一致性收益为主。

---

## 4. 社区热点

今日无活跃讨论。3 条 PR 的 `评论` 字段均为 `undefined`（数据未提供），👍 均为 0，无 Issue 参与，因此不存在可分析的讨论热点或反应集中点。

**诉求解读**：唯一可观察的信号是——3 条 PR 全部由同一作者 `penso` 提交，且无外部评论与点赞，反映当前项目的外部协作与评审参与度较低，讨论几乎完全在维护者内部完成。

---

## 5. Bug 与稳定性

- 今日无新报告的 Bug、崩溃或回归 Issue（Issues 更新 0 条），因此无可按严重程度排序的问题清单。
- 需注意：[PR #1343](https://github.com/moltis-org/moltis/pull/1343) 为安全类修复（`fix(security)`），虽非用户报告的线上故障，但属于已由 PR 完成处置的授权一致性问题——其影响面覆盖 vault、备份导出/导入、终端 WebSocket 与 GraphQL 订阅等敏感路径，今日已关闭。未发现遗留未修复的已知稳定性问题。

---

## 6. 功能请求与路线图信号

今日无用户提出的新功能请求（Issues 0 条）。

从已关闭 PR 中可提取的**内部路线图信号**：

- **安全模型向「全入口一致授权」收敛** —— 见 [PR #1343](https://github.com/moltis-org/moltis/pull/1343)，覆盖 vault、配置、备份、终端、GraphQL、headless RPC。该方向若继续推进，下一版本可能补充剩余入口的 scope 校验与相应测试/文档。
- **iOS 与 Web 设置项的统一映射** —— 见 [PR #1406](https://github.com/moltis-org/moltis/pull/1406)，已完成 33 个 web 设置目标到 6 个 gateway 分类的映射并抽离共享行组件，预示着后续设置项新增将走统一设计系统，而非双端各写一套。
- **对外品牌与传播资产标准化** —— 见 [PR #1408](https://github.com/moltis-org/moltis/pull/1408)，新的 3D 应用图标已进入官网社交卡片，暗示图标/品牌更新为正在进行中的主题。

以上均基于今日 PR 内容推断，无用户侧需求数据支撑。

---

## 7. 用户反馈摘要

今日无 Issue 评论可供提炼，无法形成用户痛点、使用场景或满意度结论。

现有数据仅能间接说明：3 条 PR 的互动指标（👍 0、评论未提供）为零或缺失，缺少来自用户侧的反馈信号，建议后续补充用户反馈渠道或对已关闭 PR 的关注度进行回访。

---

## 8. 待处理积压

- **待合并 PR**：0 条，无积压。
- **长期未响应的重要 Issue**：今日 Issues 数据为 0 条，数据中不存在可识别的长期停滞项。

**维护者需关注的一点**（基于时间跨度，非积压告警）：[PR #1343](https://github.com/moltis-org/moltis/pull/1343) 自 2026-12-07 创建至 2026-12-23 关闭，历时约 16 天，是今日 3 条 PR 中周期最长的一条，且为安全类改动。若项目中仍有同类跨入口授权改造待推进，建议评估是否需要拆分或并行评审以缩短安全修复的落地周期。

---

**数据完整性说明**：本报告中所有事实均来自所提供的 GitHub 数据。3 条 PR 的摘要文本在数据源处被截断（#1343 结尾为 "and sibling R..."，#1406 结尾为 "Extract sha..."），相应覆盖范围的完整描述无法确认，本报告未作补全。3 条 PR 的评论数在数据中标记为 `undefined`，故不参与活跃度排序。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报 · 2026-12-23

> 数据来源：CoPaw (github.com/agentscope-ai/CoPaw) GitHub 动态
> 说明：本期 Issues/PR 链接在源数据中统一指向 `agentscope-ai/QwenPaw` 仓库。

---

## 1. 今日速览

今日无新版本发布，但社区活跃度处于高位：24 小时内 Issues 更新 22 条（新开/活跃 16、已关闭 6），PR 更新 48 条（待合并 30、合并/关闭 18），关单与合入比例接近 1:3，项目修复节奏良好。讨论热度集中在**插件/主题扩展机制**（#8071，24 条评论）与**MCP 连接失败**（#9410，6 条评论）两个话题。多个长期挂起的稳定性问题在今日闭环——IPv6 主机 URL 拼接（#9218）、STRATA 上下文溢出识别（#9209）、备份写入静默成功（#9184）、Desktop 启动白屏（#7841）均已关闭。另一方面，MCP 未激活状态、微信频道轮询死循环、transcript 孤儿行导致工作区无法启动等 Bug 仍在开放，说明**连接类与启动健壮性**是当前稳定性的主要薄弱面。整体评估：**开发侧修复推进明显（健康），但用户侧集成类问题仍有明显压力**。

---

## 2. 版本发布

今日无新版本发布。

---

## 3. 项目进展

今日合并/关闭的 18 条 PR 中，多条直接对应已关闭 Issue，形成"报障—修复—关闭"闭环：

| PR / 对应 Issue | 内容 | 价值 |
|---|---|---|
| [#9224](https://github.com/agentscope-ai/QwenPaw/pull/9224) → [#9218](https://github.com/agentscope-ai/QwenPaw/issues/9218) | 为 Agent API base URL 中的 IPv6 主机加方括号，修复 standalone 以 `::1` 绑定时的非法 authority | 修复本地 standalone 工具调用完全失效 |
| [#9210](https://github.com/agentscope-ai/QwenPaw/pull/9210) → [#9209](https://github.com/agentscope-ai/QwenPaw/issues/9209) | 将 STRATA 的 "prompt leaves no room to answer" 400 归类为上下文溢出，使 Scroll 恢复流程能触发 | 长会话可用性 |
| [#9278](https://github.com/agentscope-ai/QwenPaw/pull/9278) → [#9184](https://github.com/agentscope-ai/QwenPaw/issues/9184) | staging 写入失败时中止备份，不再"成功但缺文件" | 数据安全（静默数据丢失风险） |
| [#9305](https://github.com/agentscope-ai/QwenPaw/pull/9305) → [#7841](https://github.com/agentscope-ai/QwenPaw/issues/7841) | Console 在插件就绪过程中增量加载，修复启动后模型列表/插件面板空白 | 首次启动体验（Windows） |
| [#9415](https://github.com/agentscope-ai/QwenPaw/pull/9415) | Goal 模式下 `update_goal(status="complete")` 后仅写 Scroll 标题被误判为空回答 | 修复 Goal 模式假失败 |
| [#9325](https://github.com/agentscope-ai/QwenPaw/pull/9325) | `show_thinking=false` 时不再把推理文本下发到非流式原始通道 | 隐私/展示策略一致性 |
| — | Issue [#9163](https://github.com/agentscope-ai/QwenPaw/issues/9163) 关闭：CJK 强调符号归一化会改写引用块内的代码 | Markdown 渲染正确性 |
| — | Issue [#9362](https://github.com/agentscope-ai/QwenPaw/issues/9362) 关闭（👍3）：远程访问 Relay WSS 握手 503 UNAVAILABLE | 手机端接入 |

**整体推进度**：今日以**稳定性修复为主**，无新功能合入主干；四个用户可感知的"硬故障"（IPv6、上下文溢出恢复、备份完整性、启动白屏）已修，属于对产品可用性影响较大的净收益。

**仍待合入的重要 PR**（30 条待合并）：
- [#9451](https://github.com/agentscope-ai/QwenPaw/pull/9451) `size/XXXL`：翻页历史记录时保持阅读位置与消息完整性（体量大，需评审资源）
- [#9272](https://github.com/agentscope-ai/QwenPaw/pull/9272) `size/XL`：Windows 桌面插件启动卡顿与初始工作区请求恢复
- [#9450](https://github.com/agentscope-ai/QwenPaw/pull/9450)：transcript 数据库缺失时保留 catalog 绑定（对应 #9215）
- [#9421](https://github.com/agentscope-ai/QwenPaw/pull/9421)：`/history compact` 解释 Scroll 压缩决策（关联 #9401）
- [#9452](https://github.com/agentscope-ai/QwenPaw/pull/9452)：插件版本号 bump（local-llamacpp 1.1.1、QQ 0.1.5）
- [#9158](https://github.com/agentscope-ai/QwenPaw/pull/9158)：向内置 DashScope catalog 加入 `qwen4-max`

---

## 4. 社区热点

**① [#8071](https://github.com/agentscope-ai/QwenPaw/issues/8071) — Plugin-facing theme extension point（24 条评论，2026-10-01 创建，持续活跃近三个月）**
诉求：Console 主题系统（#7741）已让**用户**可选 6 套内置配色并自定义 accent/hover/background/radius，但**插件**侧只有 `window.QwenPaw.chat.theme.set(...)` 一个入口，缺乏语义 token 覆盖层。这是**插件生态成熟度**的信号：第三方开发者希望在宿主 UI 上拥有一致且可控的定制能力，而非单点 API。

**② [#9410](https://github.com/agentscope-ai/QwenPaw/issues/9410) — 创建 MCP 服务连接 GitHub 仓库全部报错（6 条评论）**
错误信息：`503: MCP client 'GitHub' is saved but not active yet (status=inactive)`。用户侧表现为"配置已保存但工具查询必然失败"，属于**状态机与提示语缺失**问题——保存与激活之间的中间态没有向用户暴露。

**③ [#9361](https://github.com/agentscope-ai/QwenPaw/issues/9361) — 为自动记忆召回加门槛与预算（5 条评论）**
实测数据极具说服力：开启 `auto_memory_search` 后**两字确认词即可注入约 1.4 万字符**记忆内容，且链接默认展开（每方向 10 条）、无 token 预算。三项诉求：触发门槛、注入预算、暴露 `min_score`/`expand_links`。

**④ [#9362](https://github.com/agentscope-ai/QwenPaw/issues/9362)（👍3，已关闭）** — 认证通过但 WSS 握手 503，手机端显示"平台暂时无法完成连接请求"。是今日**唯一获得多个点赞**的 Issue，已闭环。

**议题结构分析**：今日热度榜前四中有三条指向同一主题——**"宿主与插件 / 外部系统之间的边界契约"**（主题 token、MCP 生命周期、记忆召回注入量）。这类问题共同特征是：功能已存在，但默认行为不可控、状态不可见。

---

## 5. Bug 与稳定性

**严重（功能完全不可用 / 启动失败）**

1. **[#9215](https://github.com/agentscope-ai/QwenPaw/issues/9215)（OPEN，3 评论）** — `transcript_catalog.db` 中一条孤儿行（对应 `transcripts/<storage_id>.db` 已不存在）导致**整个工作区无法启动**，所有请求返回 `sqlite3.OperationalError: unable to open database file`。单行坏数据放大为全局故障，缺容错边界。
   → **有 fix PR**：[#9450](https://github.com/agentscope-ai/QwenPaw/pull/9450)（以只读方式打开并在恢复时保留 catalog 绑定），待合入。

2. **[#9410](https://github.com/agentscope-ai/QwenPaw/issues/9410)（OPEN，6 评论）** — MCP 客户端保存后停留 `inactive`，外部工具查询 503 全失败。
   → **无 fix PR**。建议：提供激活入口/自动激活，或至少把状态与失败原因直接呈现在 UI。

3. **[#9368](https://github.com/agentscope-ai/QwenPaw/issues/9368)（OPEN，👍1）** — 微信频道插件 0.1.2：`getupdates errcode=-14`（session timeout）触发**紧循环约 25 req/s/实例**，日志被刷爆，且**从不触发二维码重新认证**。既是资源浪费，也可能造成账号风险。
   → **无 fix PR**。需退避（backoff）+ 超时后引导重新扫码。

**中等（核心路径异常 / 数据一致性）**

4. **[#9412](https://github.com/agentscope-ai/QwenPaw/issues/9412)（OPEN，3 评论，`main@07d2d45`）** — 后台任务完成通知可能**发往错误会话、新建聊天，并强制关闭审批**。涉及权限与上下文安全，优先级应提高。
   → **无 fix PR**。

5. **[#9447](https://github.com/agentscope-ai/QwenPaw/issues/9447)（OPEN，今日新建）** — 一次性 cron 提醒发往 Console 聊天时上报 `delivery_status=success`，但消息既不落聊天也不进会话记录，只写入 Inbox。
   → **无 fix PR**。属"成功信号与实际结果不一致"，与 #9184 同类问题模式。

6. **[#9256](https://github.com/agentscope-ai/QwenPaw/issues/9256)（OPEN，3 评论，2.3.1b3 / Docker，master 未修）** — ReMeLight 记忆写入模型选择器每 ~100ms 轮询 `/api/models` 与 `/api/models/active`，永不加载完成。
   → **无 fix PR**。前端无限请求，影响设置页可用性与后端负载。

7. **[#9316](https://github.com/agentscope-ai/QwenPaw/issues/9316)（OPEN，2 评论）** — Hub 2.3.0 console 调用 `/api/agents/backends`，旧运行时（2.2.2.post1）返回 `Agent 'backends' not found in config`。
   → **无 fix PR**。**版本兼容性矩阵缺失**：Hub 与 runtime 混版部署。

**较轻 / 体验类**

8. **[#9317](https://github.com/agentscope-ai/QwenPaw/issues/9317)（OPEN）** — PawApp loader 在 `window.QwenPaw` 宿主 API 就绪前导入插件，随后报 "did not register its app route"（`qwenpaw-creator` 2.0.9/2.1.0）。与已修的 #7841 同源——**启动时序**问题在 PawApp 侧仍存在。
9. **[#9435](https://github.com/agentscope-ai/QwenPaw/issues/9435)（OPEN，今日新建）** — 标题与正文为空，草稿中标注为"**安全**"类别（QwenPaw 2.3.1 / Windows 11 / Creator 插件）。正文信息不足，**需维护者追问补全**，但"安全"标签值得关注。
10. **[#9374](https://github.com/agentscope-ai/QwenPaw/issues/9374)（OPEN）** — Console 流式回复以模型 chunk 为单位成块出现（常一次 1-2 行），观感跳跃，请求可选的平滑（逐字符）呈现。
11. **[#9163](https://github.com/agentscope-ai/QwenPaw/issues/9163)（CLOSED）** — 已修复：CJK 强调归一化改写引用块 tilde 围栏内的代码。

**今日已闭环的稳定性项**：#9218（IPv6）、#9209（STRATA 上下文溢出）、#9184（备份）、#7841（Desktop 启动）、#9362（Relay WSS）。

---

## 6. 功能请求与路线图信号

| Issue | 需求 | 相关 PR | 落地判断 |
|---|---|---|---|
| [#9215](https://github.com/agentscope-ai/QwenPaw/issues/9215) | transcript 缺库不应阻断启动 | [#9450](https://github.com/agentscope-ai/QwenPaw/pull/9450) 待合 | **高**，下一个补丁版即可入 |
| [#4901](https://github.com/agentscope-ai/QwenPaw/issues/4901) | `spawn_subagent` 支持子任务按模型选型（便宜模型做 grep/读文件，主模型做推理），灵感来自 Claude Code Haiku/Opus 搭配 | [#9454](https://github.com/agentscope-ai/QwenPaw/pull/9454) 今日新建、`size/M`；#9454 保留 `subagent_model` 默认行为 | **高**，需求与实现同日出现，成本优化动机明确 |
| [#9179](https://github.com/agentscope-ai/QwenPaw/issues/9179) | Skill 扫描器加固：识别零宽/形近字符伪装的提示注入短语、覆盖"下载并执行远端载荷"的脚本 | [#9453](https://github.com/agentscope-ai/QwenPaw/pull/9453) 今日新建、`size/M` | **高**，安全问题 + 已有 PR |
| —（PR [#9420](https://github.com/agentscope-ai/QwenPaw/pull/9420)，关联 #1129） | 用 `skill_models` 为单个显式 skill 命令绑定模型（一次一换，不影响全局） | [#9420](https://github.com/agentscope-ai/QwenPaw/pull/9420) | **高**，与 #9454 构成"按任务选模型"能力组合 |
| [#9361](https://github.com/agentscope-ai/QwenPaw/issues/9361) | 自动记忆召回门槛 + 注入预算 + 暴露 `min_score`/`expand_links` | 暂无 PR | **中高**，直接影响提示注入面与上下文成本 |
| [#8071](https://github.com/agentscope-ai/QwenPaw/issues/8071) | 面向插件的主题语义 token 覆盖层 | 暂无 PR | **中**，讨论充分（24 评论）但实现需宿主设计，短期难入 |
| [#9374](https://github.com/agentscope-ai/QwenPaw/issues/9374) | 可选平滑流式文本呈现 | 暂无 PR | **中低**，纯体验，可作为设置项 |
| —（PR [#9158](https://github.com/agentscope-ai/QwenPaw/pull/9158)） | 内置 DashScope catalog 增加 `qwen4-max`（含 thinking-intensity 控制） | [#9158](https://github.com/agentscope-ai/QwenPaw/pull/9158) 待合 | **中**，模型上新滞后于内建目录 |
| —（PR [#9421](https://github.com/agentscope-ai/QwenPaw/pull/9421)） | `/history compact` 解释 Scroll 压缩决策 | [#9421](https://github.com/agentscope-ai/QwenPaw/pull/9421) | **中**，长会话可观测性（关联 #9401 item 11） |

**信号总结**：路线图上浮现两条清晰主线——(1) **成本与安全收敛**：按任务/按 skill 选模型 + 记忆召回预算 + skill 扫描加固，三者在同一周内都有 Issue/PR 出现；(2) **长会话可观测性**：Scroll 压缩解释、上下文溢出的正确识别。插件主题扩展则更像中长期社区呼声。

---

## 7. 用户反馈摘要

**痛点（抱怨集中）**
- **默认行为"太主动"**：自动记忆检索对每条消息无条件触发，两字确认词也能塞入约 1.4 万字符无关内容（[#9361](https://github.com/agentscope-ai/QwenPaw/issues/9361)）。用户不仅嫌"吵"，更明确点出这会**每轮扩大提示注入面**。
- **状态不可见导致排查困难**：MCP 客户端"已保存但未激活"（#9410）、cron 上报 `success` 却无消息（#9447）、备份 worker 报成功但文件缺失（#9184）、后台通知发到错误会话（#9412）——同一模式反复出现：**成功信号与实际结果脱节**，用户无法自助定位。
- **单点故障放大**：一条孤儿数据库行导致整个工作区起不来（#9215）；一个设置页轮询失控（#9256）会拖慢整页。
- **安装/启动摩擦**：Desktop 启动时 Console 先于后端加载导致面板空白（#7841，已修）；PawApp 插件在宿主 API 就绪前导入（#9317，未修）。多插件、多 Agent 环境下 Windows 启动卡顿（PR [#9272](https://github.com/agentscope-ai/QwenPaw/pull/9272) 在修）。
- **混版部署**：Hub 2.3.0 与新 runtime 正常、与 2.2.2.post1 报 `backends not found`（#9316）。

**使用场景（从报障细节可见）**
- Windows 桌面 + pip 安装为主流环境（多个 Issue 标注 Windows 10/11、Python 3.12/3.13）；Docker 用于服务端/运行时（2.3.1b3、`runtime.provisioner: docker`）。
- 典型插件组合：`chrome`、`computer-use`、`longtext-input`、`prompt-optimizer-plus`、`qwenpaw-plugin-file-tools`、`qwenpaw-plugin-process-tools`（#7841）；官方频道插件 `wechat`、`qq`、`local-llamacpp`。
- 用户把 CoPaw 当作**长期运行的本地服务**（standalone `qwenpaw app --host ::1`、远程 Relay 接入手机、cron 定时提醒、Hub 管多 Agent），因此注册/寻址/数据库这类"底座"问题杀伤面最大。

**满意点**
- 修复响应快：#9362 获得 3 个 👍 并当日关闭；#9184、#9218、#9209 从报障到 PR/关单响应均在数日内。
- 用户愿意提供精确复现信息（commit hash、镜像 tag、请求码、日志），说明版本可追溯性较好；#9361 甚至给出了量化实测数据。

**不满点**
- 报障模板与字段质量参差（#9435 标题/正文为空，需追问），增加维护者成本。

---

## 8. 待处理积压

**长期开放、影响面大且无 fix PR 的 Issue**

| Issue | 创建日期 | 已挂起 | 说明 |
|---|---|---|---|
| [#8071](https://github.com/agentscope-ai/QwenPaw/issues/8071) 插件主题 token 覆盖层 | 2026-10-01 | ~12 周 | 今日仍在更新，24 条评论；需给出"接受/拒绝/排期"明确回应 |
| [#4901](https://github.com/agentscope-ai/QwenPaw/issues/4901) `spawn_subagent` 按任务选模型 | 2026-06-02 | ~29 周 | **今日出现实现 PR [#9454](https://github.com/agentscope-ai/QwenPaw/pull/9454)**，建议维护者优先评审并正式恢复该 Issue 的可见度 |
| [#9179](https://github.com/agentscope-ai/QwenPaw/issues/9179) Skill 扫描器加固 | 2026-12-09 | ~2 周 | 已有 PR [#9453](https://github.com/agentscope-ai/QwenPaw/pull/9453)，属安全类，建议加速 |
| [#9215](https://github.com/agentscope-ai/QwenPaw/issues/9215) 孤儿行瘫痪工作区 | 2026-12-12 | ~11 天 | PR [#9450](https://github.com/agentscope-ai/QwenPaw/pull/9450) 待合，严重度高 |
| [#9256](https://github.com/agentscope-ai/QwenPaw/issues/9256) 模型选择器 100ms 轮询 | 2026-12-14 | ~9 天 | 无 PR；明确定性明确、疑似小改动，适合作为入门任务 |
| [#9316](https://github.com/agentscope-ai/QwenPaw/issues/9316) Hub/旧运行时 `backends` 兼容 | 2026-12-16 | ~7 天 | 无 PR；建议补充版本兼容说明或降级提示 |
| [#9317](https://github.com/agentscope-ai/QwenPaw/issues/9317) PawApp 加载时序 | 2026-12-16 | ~7 天 | 与 #7841 同源，可合并处理 |
| [#9368](https://github.com/agentscope-ai/QwenPaw/issues/9368) 微信频道紧循环 + 无重扫 | 2026-12-19 | ~4 天 | 无 PR；25 req/s 属资源与账号风险，建议升级处理 |

**待评审的大体量 PR（可能阻塞发布节奏）**
- [#9451](https://github.com/agentscope-ai/QwenPaw/pull/9451) `size/XXXL`（历史翻页阅读位置）— 体量最大，评审带宽是瓶颈。
- [#9272](https://github.com/agentscope-ai/QwenPaw/pull/9272) `size/XL`（Windows 桌面启动卡顿）— 自 2026-12-15 起待合，直接对应多个 Windows 体验反馈。
- [#9158](https://github.com/agentscope-ai/QwenPaw/pull/9158)（`qwen4-max` 内置）— 自 2026-12-09 起待合，用户可感知的模型上新延迟。

**给维护者的三条建议**
1. 统一"成功信号≠实际结果"这一类问题的修法：#9184 已修，可复用其模式检查 #9447、#9415（已修）等路径。
2. 为 Hub ↔ runtime 建立最低版本兼容检查，从根上解决 #9316 类混版报障。
3. #9435 信息不足且自称"安全"类，建议 24 小时内追问补全，避免安全议题因信息缺失而沉底。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

# ZeptoClaw 项目日报 · 2026-12-23

## 1. 今日速览

项目今日处于**低活跃度、维护者响应静默**状态：过去 24 小时仅 1 条 Issue 更新（新开/活跃 1 条，关闭 0 条），无 PR 活动，无新版本发布。唯一动态是 Issue #729（"Add AI/ML API as a provider and a web_search backend"）的更新，该 Issue 于 2026-12-10 创建，今日更新后仍为 OPEN，累计仅 1 条评论、0 个 👍。整体看，代码推进量为零，社区侧只有第三方厂商的单向触达，缺少维护者可见的响应信号。健康度评估：**活跃度偏低，需关注维护者响应节奏**。

## 2. 版本发布

今日无新版本发布，无 Releases 记录，故省略。

## 3. 项目进展

今日无合并或关闭的 PR（PR 更新 0 条，待合并 0 条，已合并/关闭 0 条），项目功能推进量为 0。

## 4. 社区热点

今日唯一热点为：

- **Issue #729 [OPEN] Add AI/ML API as a provider and a web_search backend**
  作者 Lookoff-AIMLAPI｜创建 2026-12-10｜更新 2026-12-23｜评论 1｜👍 0
  链接：qhkm/zeptoclaw Issue #729

诉求分析：这是来自 AI/ML API（aimlapi.com）团队的一条**厂商侧接入请求**，其自述为 AI 聚合平台，声称提供 10,000+ 模型与 MCP 工具的单一 API 入口，并称已有 400k+ 用户在使用。其请求是将该平台接入为 ZeptoClaw 的 provider，并作为 `web_search` 的后端。该 Issue 已开放 13 天、仅 1 条评论，属于典型的"生态方主动提案、维护者尚未明确定调"状态。

## 5. Bug 与稳定性

今日无 Bug、崩溃或回归问题报告，无相关修复 PR。

## 6. 功能请求与路线图信号

今日新增功能需求 1 项（与社区热点同源）：

| 需求 | 类型 | 现状 | 纳入下一版本的可能性 |
|---|---|---|---|
| 新增 AI/ML API 作为 LLM provider | 生态/Provider 扩展 | Issue #729，OPEN，1 条评论 | 待维护者表态，短期难判断 |
| 将 AI/ML API 作为 `web_search` 后端 | 工具/检索能力扩展 | 同上 | 同上 |

判断依据与限制：Issue #729 同时涉及 **provider 抽象层**与 **`web_search` 工具层**两处改动，属于跨模块功能请求；由于其提案方为第三方商业平台，且当前无任何关联 PR 或维护者公开路线图信号，无法据此判断是否会被纳入下一版本。建议维护者对该 Issue 给出明确的三态回复（接受 / 需先讨论 / 暂不纳入），以避免生态方长时间悬置。

## 7. 用户反馈摘要

- **提案方诉求**：明确希望以"聚合型 API（10,000+ 模型 + MCP 工具）"方式替代用户分别配置多家 provider 与检索后端的成本，切入点选在 `web_search` 这一具体工具，说明其认为 ZeptoClaw 用户在检索能力上存在配置负担。
- **痛点提炼**：Issue 摘要显示其叙事起点是"当 ZeptoClaw 用户想要使用……"，即以用户接入多供应商的摩擦为出发点；但完整场景描述在提供的材料中被截断，无法进一步确认具体使用场景。
- **反馈量级**：该 Issue 仅 1 条评论、0 个 👍，尚不足以构成社区共识性反馈；目前更接近**单向厂商触达**而非用户驱动的需求信号。

## 8. 待处理积压

- **Issue #729**（qhkm/zeptoclaw Issue #729）：创建于 2026-12-10，至今已开放 13 天，评论仅 1 条、0 个 👍，属于**待维护者明确定调**的生态接入提案。提醒维护者关注：这是当前唯一可见的社区/生态进展，若长期无回应，可能抑制其他第三方 provider 的接入提案意愿。
- 其余积压：今日无长期沉默的重要 PR（PR 总数为 0）。

---

**数据口径说明**：以上全部内容均基于所提供数据；Issue 摘要原文在"**What problem does this solve?** … A ZeptoClaw user who wants to u…"处被截断，相关完整诉求与 1 条评论的具体内容未在材料中出现，故未作推断。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报 — 2026-12-23

## 1. 今日速览

ZeroClaw 今日保持高强度活跃：24 小时内 25 条 Issue 更新（23 新开/活跃，2 关闭）、50 条 PR 更新（45 待合并，5 已合并/关闭），无新版本发布。讨论重心集中在**模型路由与编排**（#7431、#7951、#13577）、**SOP 引擎与校验静默失败**（#9786、#9687）以及**通道层数据丢失与记忆召回问题**（#12279、#12607、#13549）。安全侧出现两起 CI 依赖顾问扫描失败（#13509、#13586），且 12-22 的扫描新增了 RUSTSEC-2026-0699 至 0704 六条顾问。社区端声音集中在“配置/元数据退化为静默失败”和“跨轮上下文与缓存一致性”两类结构性问题上。整体健康度中等偏上：处理吞吐充足，但高风险（risk:high）的开放项在议题池中占比偏高。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日 5 条 PR 已合并/关闭，其中可识别的有：

- **PR #13563（CLOSED）** feat(channels/whatsapp-web): 下载入站文档并转写音视频媒体（risk:high, size:XL）— [链接](https://github.com/zeroclaw-labs/zeroclaw/pull/13563)。WhatsApp Web 通道从纯文本向多模态入站收口，是本日体量最大的收口项。
- 其余 4 条合并/关闭 PR 未在本次数据中展开。

处于“即将落地”状态的候选 PR（已标注 v0.9.2 候选或堆叠关系）：

- **PR #13336（OPEN）** fix(rpc): 在轮次间切换 V4 agent 模型，摘要明确标注为 “v0.9.2 candidate”，属运维可操作性修复 — [链接](https://github.com/zeroclaw-labs/zeroclaw/pull/13336)
- **PR #13150（OPEN）** refactor(providers): 仅在设置 vision 时包装 factory 构建的 provider，堆叠在 #12612 之上 — [链接](https://github.com/zeroclaw-labs/zeroclaw/pull/13150)

项目整体推进方向清晰：**通道多模态入站 + 协议边界结构化消息重构（#13046、#12999）+ 记忆后端**三条主线并行。45 条待合并 PR 的宽度说明代码供给充足，但也提示评审带宽是当前瓶颈（多条 XL 级 PR 跨 10+ 组件标签）。

## 4. 社区热点

按评论数排序（本日无任何 👍，社区以书面论证为主）：

1. **Issue #7431**（7 条评论）[Feature]: 为自然语言路由请求增加 pre-turn 工具引导提示 — [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/7431)。诉求：`send_via` 路由需在主 LLM 调用前完成意图抽取，否则自然语言路由请求无法生效。这是本日评论最多的议题。
2. **Issue #9786**（6 条评论）SOP: 畸形 `SOP.toml` 被静默丢弃 — [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/9786)。诉求核心是**可诊断性**：`sop list` 不显示、`sop validate` 报成功，用户无法区分“文件不存在”和“文件加载失败”。
3. **Issue #10757**（4 条评论）区分 agent-browser 可用性探测超时与 CLI 缺失错误 — [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/10757)，明确为 #9946 的后续、liveness 已由 #10210 修复。
4. **Issue #7951**（3 条评论）[Feature]: 基于 effort 的本地/云模型路由 — [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/7951)
5. **Issue #10634**（3 条评论）[Feature]: 在不重放副作用的前提下恢复网络中断的 provider 轮次 — [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/10634)
6. **Issue #10617**（3 条评论）Bug: `thinking.display = "updates"` 在 Claude Fable 5.1 上返回 400（p1, risk:high）— [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/10617)
7. **Issue #9687**（3 条评论）[Feature]: SOP 引擎按操作员指令暂停运行中的 SOP 并持久化挂起 — [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/9687)

**诉求分析**：高评论议题高度同源于“路由/编排前置决策”与“错误不可见”两个母题。前者由 #7431、#7951、#10634、#13577 四条独立讨论汇聚；后者由 #9786、#10757 代表。这说明社区并非在提零散功能，而是在系统性地要求 ZeroClaw 补上**决策层（pre-turn）**与**诊断层（错误分类可见）**两块基础设施。

## 5. Bug 与稳定性

按本日报对严重程度的判断排序（严重级别取自 Issue 自身标注）：

| 严重度 | 议题 | 状态 | 摘要 |
|---|---|---|---|
| S0（数据丢失/安全，作者自评偏高） | **#12922** [Bug] Slack/Discord/Lark 等通道的审批提示将模型生成的参数按标记渲染 — [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/12922) | OPEN，2 评论 | 模型写入的参数被当作 markup 渲染；作者注明利用前提是模型已读取相关内容，认为 S0 标签偏重 |
| p1 / risk:high | **#10617** `thinking.display="updates"` 在 Claude Fable 5.1 返回 400 — [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/10617) | OPEN，3 评论 | Anthropic beta 的 display 枚举已收窄为 `summarized`/`omitted`；需更新 wire 映射 |
| p1 / risk:high | **#9786** 畸形 `SOP.toml` 静默丢弃，`sop validate` 报成功 — [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/9786) | OPEN（已 accepted），6 评论 | 未知字段在加载期被丢弃且全程无诊断 |
| S2（数据丢失） | **#12279** [Bug] 通道启动时对早期读取的长 transcript 做截断，覆盖期间追加的消息 — [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/12279) | OPEN，2 评论 | 作者建议 triage 可考虑 S0；窗口仅限启动瞬间 |
| S2 | **#13549** [Bug] 通道轮次每条消息重发全量前缀：`[turn-context]` 未持久化，导致前缀缓存从首条用户消息处分叉 — [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/13549) | OPEN，1 评论 | Mattermost/Telegram 等走 `process_channel_message` 的通道全部受影响 |
| 未标级 | **#12607** 记忆召回漏掉已存事实、存下错误答案、更正后两份版本并存 — [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/12607) | OPEN，1 评论 | 来自 Telegram 对话的真实时间线复现 |
| S2 | **#10821** [Bug] `zeroclaw service logs` 将陈旧 stderr 显示为当前；service 化 daemon 在无 `--verbose` 时不写 tracing — [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/10821) | OPEN，2 评论 | 可观测性劣化 |

**已完成修复 / 已关闭**：**#11749** [Bug] Email 通道会回复自动邮件（自动回复、退信、邮件列表），存在邮件回环风险 — [CLOSED](https://github.com/zeroclaw-labs/zeroclaw/issues/11749)；**#9946** 的 liveness 部分已由 **#10210** 修复（#10757 承接剩余诊断工作）。

**安全/依赖**：**#13509**（12-19 扫描失败，RUSTSEC-2026-0691/0692/0693）与 **#13586**（12-22 扫描失败，含 -0691 至 -0704 共 9 条）均 OPEN，[#13509](https://github.com/zeroclaw-labs/zeroclaw/issues/13509) / [#13586](https://github.com/zeroclaw-labs/zeroclaw/issues/13586)。顾问条目在 3 天内从 3 条增至 9 条，属本日最需优先响应的趋势性风险。

**是否已有 fix PR**：除 #9946→#10210 外，上述各 Bug 在本次数据中均未显示对应 fix PR。

## 6. 功能请求与路线图信号

**可能纳入下一版本（已有对应 PR 或已标注 accepted/in-progress）**：

- **ZeroCode 会话重命名** — Issue **#10285**（[链接](https://github.com/zeroclaw-labs/zeroclaw/issues/10285)）已有同日 PR **#13615** `/rename-session`（[链接](https://github.com/zeroclaw-labs/zeroclaw/pull/13615)）。这是本日唯一“需求—实现同日配对”的条目，落地概率最高。
- **在构建注册表时跳过不兼容的 coding CLI** — Issue **#9915**（[链接](https://github.com/zeroclaw-labs/zeroclaw/issues/9915)）对应 PR **#13614**（[链接](https://github.com/zeroclaw-labs/zeroclaw/pull/13614)），在注册前复用执行器的解析后沙箱。
- **pre-turn 决策/路由模型层** — 两条并行路径：**#7431**（增强现有 `send_via` Layer 3，in-progress/accepted，[链接](https://github.com/zeroclaw-labs/zeroclaw/issues/7431)）与 **#13577**（opt-in 前轮决策模型，创建于 12-22，[链接](https://github.com/zeroclaw-labs/zeroclaw/issues/13577)）。两者存在设计重叠，需先收敛。
- **基于 effort 的本地/云路由** — **#7951**（accepted，但带 `status:parking-lot`，[链接](https://github.com/zeroclaw-labs/zeroclaw/issues/7951)），与上条属同一决策层，短期更可能被降级为 pre-turn 层的实现细节。

**中长期信号**：

- **SOP 引擎操作员介入能力** — **#9687** 运行中 SOP 的暂停/挂起/恢复（accepted，[链接](https://github.com/zeroclaw-labs/zeroclaw/issues/9687)），是 SOP 从“单向执行”走向“可操控”的关键一步。
- **PostgreSQL 记忆后端的真实向量/混合召回** — **#13585**，目前仅创建了未使用的 `embedding` 列，`recall` 仍是 FTS-only（[链接](https://github.com/zeroclaw-labs/zeroclaw/issues/13585)）。
- **本地 Turso 记忆后端** — PR **#12784** 明确标注为 design-feedback draft，非合并请求，且 stock engine pin 不满足仓库依赖策略（[链接](https://github.com/zeroclaw-labs/zeroclaw/pull/12784)）。
- **Agent 间会话通信** — PR **#12258**（同步 `sessions_prompt`）与 **#12259**（异步 `sessions_message`，32 KiB 上限，默认关闭的 per-agent 授权），均为 XL 且带 `needs-author-action`（[#12258](https://github.com/zeroclaw-labs/zeroclaw/pull/12258) / [#12259](https://github.com/zeroclaw-labs/zeroclaw/pull/12259)）。
- **会话回退与从消息分叉** — **#9020**（[链接](https://github.com/zeroclaw-labs/zeroclaw/issues/9020)），针对 provider/附件/工具/畸形轮次失败后的恢复工作流，与 #10634 的“安全继续/重试”路径互为配套。

## 7. 用户反馈摘要

- **“静默失败”是最高频不满**：#9786 的措辞直接指出三种 CLI 输出（列表缺失、校验成功、找不到名称）“无法与实际不存在的文件区分”；#10821 是同一模式的运行时版本——陈旧 stderr 被呈现为当前日志。用户的核心诉求不是功能，而是**失败必须可见、且错误必须分类**（#10757 正是要求区分“探测超时”与“CLI 缺失”）。
- **配置漂移与版本跟进成本**：#10617 显示 provider 侧 wire 枚举收窄后，客户端仍发送 `updates`，用户直接收到 400。暴露的是客户端对 beta 协议演进的耦合过紧。
- **多会话场景下的元数据缺失**：#10285 用户明确描述“可以创建、恢复、切换多个会话，但无法给它们命名”，导致面向会话的 UI 无法一致呈现。
- **恢复语义比恢复能力更重要**：#10634 与 #9020 的措辞都强调“不要盲目重放工具副作用”“回退到合法的更早轮次边界”——用户在一次失败后更关心状态是否可预测，而非能否自动重试。
- **真实使用场景证据**：#12607 提供 Telegram 对话的完整时间线（漏召回 → 存错答案 → 更正后双版本并存）；#13549 点名 Mattermost 与 Telegram。记忆与通道问题是**已在生产对话中触发的**，而非理论缺陷。
- **正面信号**：#12607 作者开篇致谢（“感谢你们的工作”）；#11749 邮件回环 Bug 已关闭，说明高危通道问题响应有效。
- **数据说明**：本日所有展示的 Issue 与 PR 的 👍 数均为 0，社区表达完全以书面论证为主，无点赞驱动的热度聚集。

## 8. 待处理积压

**长期开放且持续活跃（超 3 个月仍无收口）**：

- **#7431**（创建 2026-06-09，已 6 个月+，in-progress/accepted/risk:high，7 评论）— 本日评论最多的议题，却仍未落地；与 #13577 重叠，建议维护者明确二选一 — [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/7431)
- **#7951**（创建 2026-06-19，带 `status:parking-lot`）— 已 accepted 但被停放，需给出恢复条件 — [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/7951)
- **#9786**（创建 2026-08-06，p1/risk:high，已 accepted 近 5 个月未修）— 静默数据丢失类缺陷，优先级与滞留时长不匹配 — [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/9786)
- **#9687**（创建 2026-08-02，accepted/risk:high，3 评论）— SOP 暂停能力 — [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/9687)
- **#10634**（创建 2026-09-05，accepted/risk:high）与 **#10617**（创建 2026-09-04，p1/risk:high）— 同批 provider 可靠性议题 — [#10634](https://github.com/zeroclaw-labs/zeroclaw/issues/10634) / [#10617](https://github.com/zeroclaw-labs/zeroclaw/issues/10617)
- **#9915**（创建 2026-08-11）— 已有 PR #13614 可推进，建议加速评审 — [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/9915)

**长期未合并的 PR**：

- **#11286**（创建 2026-09-30，近 3 个月未合并，XL/risk:high/security:pairing，topic:identity-access）— 将 gateway 配对 token 绑定到 `[users.<name>]` 名册，设备以 `user:<id>` 认证。安全语义重要且已堆积过久 — [链接](https://github.com/zeroclaw-labs/zeroclaw/pull/11286)
- **#12258 / #12259**（创建 2026-11-06，均带 `needs-author-action`）— agent 间会话通信，卡在作者侧；建议明确是否需要拆分或关闭 — [#12258](https://github.com/zeroclaw-labs/zeroclaw/pull/12258) / [#12259](https://github.com/zeroclaw-labs/zeroclaw/pull/12259)
- **#13046 / #12999**（创建 2026-12-04，XL，跨 25+ 组件标签）— 结构化工具/媒体传至协议边界、保留结构化模型输出与失败分类。两条体量极大，是本轮重构的核心，评审积压风险最高 — [#13046](https://github.com/zeroclaw-labs/zeroclaw/pull/13046) / [#12999](https://github.com/zeroclaw-labs/zeroclaw/pull/12999)
- **#12784**（创建 2026-11-28，draft）— 作者自述非合并请求，需维护者在依赖策略上给出明确答复（stock engine pin 不满足仓库政策）— [链接](https://github.com/zeroclaw-labs/zeroclaw/pull/12784)

**提示**：45 条待合并 PR 中多条为 size:XL 且互为堆叠（如 #13150 依赖 #12612），建议以堆叠链为单位排期评审，否则单点合并会持续阻塞后续分支。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*