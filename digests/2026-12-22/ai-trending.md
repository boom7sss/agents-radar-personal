# AI 开源趋势日报 2026-12-22

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-22 17:35 UTC

---

# AI 开源趋势日报｜2026-12-22

---

## 1. 今日速览

今日热榜的最大信号是 **Agent 工具链周围的配套基础设施正在全面爆发**：从 NVIDIA 开源的桌面操作 Agent（NOCA，+2494 today）到 OpenHack 渗透测试 Harness（+1088）、jcode 的 Rust 多智能体框架（+336），再到各类 "Agent Skills" 仓库（google/skills、actionable-awesome-skills、MengTo/Skills、ui-ux-pro-max-skill）集体上榜，说明社区注意力已从“模型能力”转向“Agent 怎么干好活”。同时，**LLM 安全与成本优化成为新的独立赛道**——NVIDIA/garak（LLM 漏洞扫描，+1024）登上热榜，而主题榜中的 caveman（token 压缩代理）与 headroom（压缩工具输出）印证了推理成本焦虑正在催生一类新工具。基础设施层面，DeepSeek 开源分布式文件系统 3FS（+568）与性能优化的 Rust 编码 Agent 说明“AI 原生系统工程”正被认真投入。闭源厂商的开放动作值得注意：Google 一次性放出 GNM 参数化人体模型生态（+2300）与 Agent Skills 规范，NVIDIA 双项目上榜，形成今日热榜的头部供给。

---

## 2. 各维度热门项目

### 🔧 AI 基础工具（框架 / SDK / 推理引擎 / 开发工具 / CLI）

| 项目 | Stars | 说明 |
|---|---|---|
| [NVIDIA/garak](https://github.com/NVIDIA/garak) | ⭐0 (+1024 today) | LLM 漏洞扫描器，今日热度翻倍类项目。随着 Agent 接入外部工具与文件系统，提示注入、越狱与数据外泄的自动化红队测试从“可选项”变成上生产前的刚需。 |
| [earendil-works/pi](https://github.com/earendil-works/pi) | ⭐0 (+310 today) | 一揽子 Agent 工具包：统一 LLM API + agent loop + TUI + 编码 Agent CLI，属于今日典型的“小丽思型”脚手架，适合想自建 Agent 而不想被单一厂商 CLI 绑定的团队。 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | ⭐0 (+336 today) | 用 Rust 写的高性能编码 Agent Harness，面向重载多智能体开发流程——今日“多 Agent 编排”方向里少数在性能层面动刀的项目。 |
| [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | ⭐0 (+457 today) | 把任意网站逆向成带类型定义的 API 客户端，直接适配 Claude Code / Codex / Cursor / OpenCode。今日“给 Agent 造数据入口”这一小赛道的代表。 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | ⭐128,223 [topic:llm] | 面向编码 Agent 的 Skill + 本地代理：用更少的 token 说同样的话，且原始内容可恢复。在长会话 Agent 场景下直接对应账单与上下文窗口压力。 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | ⭐82,458 [topic:rag] | 在工具输出、日志、文件、RAG chunk 进入 LLM 前做压缩，宣称 JSON 场景可省 60–95% token。以 library / proxy / MCP server 三种形态交付，接入成本低。 |
| [ollama/ollama](https://github.com/ollama/ollama) | ⭐191,066 [topic:llm] | 本地模型运行的事实标准入口，已覆盖 Kimi、GLM、MiniMax、DeepSeek、gpt-oss、Qwen、Gemma 等。仍是本地推理生态的“默认底座”。 |

### 🤖 AI 智能体 / 工作流

| 项目 | Stars | 说明 |
|---|---|---|
| [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | ⭐0 (+2494 today) | 今日热榜第一。NVIDIA 开源计算机使用 Agent 与 CLI，可在隔离目标机上操作桌面、浏览器与终端——企业级 computer-use 从论文走向可部署工具的重要信号。 |
| [google/skills](https://github.com/google/skills) | ⭐0 (+109 today) | Google 官方为自家产品与技术栈提供的 Agent Skills。由超大型厂商发布“官方 Skill 包”，意味着 Agent Skills 正在被当作一种类 MCP 的接口标准来推进。 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | ⭐0 (+826 today) | 收录 3,899+ 可复用 Agent Skills，覆盖 Claude Code、Codex、Cursor、Gemini CLI；AAS Core 提供本地目录发现、Agent 自主选择与 plan 预览，并支持 CLI/MCP/插件。 |
| [MengTo/Skills](https://github.com/MengTo/Skills) | ⭐0 (+918 today) | 面向设计师与独立开发者的 Agent skills 集，由 DesignCode 出品。印证“设计/前端知识 → 可调用 Skill”这一新形态正在被创作者经济化。 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | ⭐326,689 [topic:llm] | 主题榜第一。Agent Harness 性能优化系统：Skills、Instincts、Memory、Security 一整套，跨 Claude Code / Codex / Opencode / Cursor。“Harness 优化”成为独立品类。 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | ⭐275,432 [topic:ai-agent] | “随你成长的 Agent”，主题榜 star 数最高的 Agent 框架之一，背靠 Nous Research 的开放模型生态。 |
| [jcode](https://github.com/1jehuang/jcode) / [MengTo/Skills](https://github.com/MengTo/Skills) | 见上 | — |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | ⭐0 (+336 today) | （见 AI 基础工具，同类跨归）— |
| [langgenius/dify](https://github.com/langgenius/dify) | ⭐163,550 [topic:llm] | Agentic 工作流 + RAG 流水线的一体化协作工作台，支持云端 / VPC / 自托管，是从原型到生产的常用落地路径。 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | ⭐151,099 [topic:rag] | 自我定位已升级为“Agent 工程平台”，反映生态重心从链式调用转向 Agent 运行时。 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | ⭐0 (+336 today) | — |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | ⭐123,721 [topic:llm] | 开源的工作场景 Agent 管理应用，主打团队内“管理 Agent”的协作界面。 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | ⭐122,934 [topic:ai-agent] | 一个 CLI 让 Agent 读/搜 Twitter、Reddit、YouTube、GitHub、Bilibili、小红书，零 API 费用——为 Agent 补齐多平台信息获取能力的代表作。 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | ⭐90,064 [topic:ai-agent] | 求职 Agent：共享招聘地图 + 简历打分（1–5）+ ATS 友好简历与求职信定制 + 面试准备，本地运行于 Claude Code / Codex 等 CLI。 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | ⭐70,172 [topic:ai-agent] | Dart 实现，把 DeepSeek Harness / Claude Code / Codex 等 Agent 装进手机本机运行，并支持遥控电脑——“移动端 Agent 宿主”方向值得观察。 |

### 📦 AI 应用（垂直场景解决方案）

| 项目 | Stars | 说明 |
|---|---|---|
| [openhackai/OpenHack](https://github.com/openhackai/OpenHack) | ⭐0 (+1088 today) | 开源渗透测试 Harness（TypeScript），今日热榜上少见的明确安全攻防场景 Agent 应用，与 garak 形成“攻防双端”呼应。 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | ⭐0 (+829 today) | 港大数据智能实验室出品的“个人交易 Agent”，今日金融交易类 Agent 的代表。 |
| [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | ⭐0 (+803 today) | 本地优先的开源 AI 会议笔记本：无机器人参会、本地 SQLite、BYOK，Rust/GPUI 原生实现，对标 Granola。 |
| [hk 金融类对照] [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | ⭐78,531 [topic:ai-agent] | LLM 驱动的多市场股票智能分析：多源行情、实时新闻、决策看板、自动推送，支持零成本定时运行。与 Vibe-Trading 共同说明金融 Agent 正在从“玩”走向“能跑”。 |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | ⭐86,275 [topic:ai-agent] | 把文档或主题转成原生 PowerPoint：原生形状、切换动画、数据图表、讲稿旁白、支持自带 .pptx 模板。办公文档场景里交付质量较完整的一个。 |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | ⭐150,321 [topic:llm] | 主题/关键词一键生成高清短视频的自动化 AI 工作流，国内长期高星的典型内容生成应用。 |
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | ⭐0 (+1932 today) | 今日热榜第二。用代码生成电影级发布影片与动态设计，由你的编码 Agent 执导——把“Agent + 动效代码生成”做成产品化管线的样本。 |
| [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) | ⭐0 (+412 today) | 单图实时换脸与一键视频深伪。技术上成熟、应用上仍有争议；在生成式内容合规讨论升温的当下，此类项目热度本身即是一种治理信号。 |

### 🧠 大模型 / 训练

| 项目 | Stars | 说明 |
|---|---|---|
| [google/GNM](https://github.com/google/GNM) | ⭐0 (+2300 today) | 今日热榜靠前。Google 开源的参数化人体模型与感知栈生态，首发 GNM Head。非语言模型方向的开放动作，显示 Google 在三维人体感知领域仍在持续开放基础设施。 |
| [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) | ⭐0 (+568 today) | 高性能分布式文件系统（C++），专为 AI 训练与推理负载设计。DeepSeek 把训练基础设施开源，对自建训练集群的团队参考价值高。 |
| [huggingface/transformers](https://github.com/huggingface/transformers) | ⭐170,154 [topic:ml] | 文本/视觉/音频/多模态模型的模型定义框架，兼具推理与训练能力，仍是生态参考实现的事实标准。 |
| [pytorch/pytorch](https://github.com/pytorch/pytorch) | ⭐106,258 [topic:ml] | 动态神经网络与 GPU 加速的底座，未变。 |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | ⭐77,700 [topic:llm-model] | “两小时从 0 训出 64M 大模型”。低成本端到端训练教程，是教学 → 实践通道里最能跑的入口之一。 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | ⭐163,899 [topic:rag] | 注：技术路线为知识图谱，归入 RAG/知识库，详见下节。 |
| [tensorflow/tensorflow](https://github.com/tensorflow/tensorflow) | ⭐200,307 [topic:ml] | 保持头部存量盘。 |

### 🔍 RAG / 知识库

| 项目 | Stars | 说明 |
|---|---|---|
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | ⭐163,899 [topic:rag] | 把任意代码库（含文档、SQL schema、配置、PDF）转成可查询知识图谱；本地确定性 AST 解析、每条边可解释、**不使用向量库**。是“图谱 RAG 挑战向量 RAG”最鲜明的旗帜项目。 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | ⭐123,836 [topic:rag] | 跨会话持久上下文：捕获 Agent 会话行为，用 AI 压缩，再把相关上下文注入未来会话；兼容 Claude Code、Codex、Gemini、Copilot、OpenCode 等。 |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | ⭐95,793 [topic:rag] | 自我定位已从 RAG 引擎升级为“Agent 原生数据库 / 上下文基础设施”，反映 RAG 与 Agent 运行时边界在合并。 |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | ⭐223,005 [topic:llm] | “让 Agent 更聪明的知识基础设施”：把 Agent 连到 Web 与 Alexandria 知识库。数据供给端仍是 RAG 链条最值钱的位置。 |
| [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | ⭐89,305 [topic:rag] | Apache-2.0 的爬虫本体 + 托管提取/搜索 API（每月 1,000 credits），可自托管。 |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | ⭐70,837 [topic:rag] | Agent 的 drop-in 记忆层，主打生产可用与上下文持久化。与 claude-mem、ECC 的 Memory 模块共同构成“记忆”这一独立赛道。 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | ⭐161,740 [topic:rag] | 用户友好的 AI 界面，支持 Ollama / OpenAI API 等后端，是自托管场景的默认前端。 |

---

## 3. 趋势信号分析

**第一，Agent Skills 从“个人小工具”升级为“厂商级接口”**。今日热榜上同时出现 Google 官方 Skills、3,899+ 条目的 Skills 集合、设计师 Skills、UI/UX Skills——同一形态在一天内从多个来源涌入，说明 Skill 正在取代 prompt 模板，成为 Agent 与领域知识之间的标准契约层；开放厂商的加入意味着它会走向事实标准之争，而非零散脚本。

**第二，Agent 的“物理层”首次集中登榜**：computer-use（NOCA）、手机端宿主（dsh-Go）、多平台信息读取（Agent-Reach）说明 Agent 的能力瓶颈已从推理转向“能否真正操作环境”。

**第三，成本与安全成为独立赛道**。caveman、headroom 面向 token 压缩，garak 与 OpenHack 面向攻防；这通常出现在**长会话 Agent 成为日常生产力**之后，可视为 Agent 进入生产期的标志。

**第四，AI 原生系统工程被认真投入**：Rust 编码 Agent、DeepSeek 3FS 分布式文件系统齐齐上榜，指向“为 AI 负载重写底层”的工程趋势。

---

## 4. 社区关注热点

- **[NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)（+2494 today）** — 首个大规模厂商级开源 computer-use Agent + 隔离目标机 CLI。若你正在评估“Agent 操作真实环境”方案，这是今日最该看的一份代码；同时也是理解企业如何在安全边界内落地 computer-use 的参考。
- **[google/skills](https://github.com/google/skills) + [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)（+109 / +826 today）** — 官方 Skill 规范与大规模 Skill 目录同日上榜。建议你现在就选定一个目录结构（目录发现 + 自主选择 + plan 预览），否则未来跨 CLI 迁移 Skill 的成本会很高。
- **[NVIDIA/garak](https://github.com/NVIDIA/garak)（+1024 today）** — Agent 接入文件系统与网络后，提示注入与越狱是真实攻击面。把 LLM 漏洞扫描纳入 CI，比事后修补成本低一个量级。
- **[JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) + [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)** — 压上下文、压工具输出，直接对应长会话 Agent 的账单与窗口长度。接入方式是本地代理 / MCP server，改造范围小、收益可度量。
- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) vs [infiniflow/ragflow](https://github.com/infiniflow/ragflow) + [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)** — “知识图谱 RAG（无向量库）”与“Agent 原生 RAG + 跨会话记忆”两条路线正面对撞，代码库级问答场景值得两条都做小规模对比实验。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*