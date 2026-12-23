# AI 开源趋势日报 2026-12-23

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-23 17:23 UTC

---

# AI 开源趋势日报 · 2026-12-23

> 数据来源：GitHub Trending 实时榜（19 个仓库）+ GitHub 主题搜索（36 个仓库，llm/ml/rag/ai-agent/llm-model）。Trending 榜项目未提供累计 stars，仅标注今日新增。

---

## 1. 今日速览

今日热榜几乎被「Agent 的周边设施」占满：Agent Skill（技能包）、Agent Harness（执行外壳）、Agent 记忆与上下文压缩三条线同时冲高，说明社区注意力已从「模型能不能做」转向「如何让 Agent 稳定、省钱、可复用地做事」。大厂同步出手——NVIDIA 的计算机使用 Agent（NOCA）、Google 的 Agent Skills 与具身/人体建模项目、阿里开源的代码审查工具均当天登榜，Agent 的工程化标准正在被供应商争夺。同时出现的还有安全双线：NVIDIA 的 LLM 漏洞扫描器与开源渗透测试 Harness，提示 Agent 权限与攻防已成为独立议题。主题搜索侧，RAG 依然是长期高热度，但新项目普遍强调「不用向量库」「压缩上下文」，RAG 正在向上下文基础设施演进。

---

## 2. 各维度热门项目

### 🔧 AI 基础工具

| 项目 | Stars | 说明 |
|---|---|---|
| [NVIDIA/garak](https://github.com/NVIDIA/garak) | 今日 +508 | LLM 漏洞扫描器，是 LLM 安全测试的事实标准工具之一，随 Agent 大规模落地而重新走热。 |
| [earendil-works/pi](https://github.com/earendil-works/pi) | 今日 +534 | AI Agent 工具箱：统一 LLM API + Agent 循环 + TUI + 编码 Agent CLI，一次性提供 Agent 运行时底座。 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 今日 +269 | Rust 编写的高性能编码 Agent Harness，面向重型多 Agent 开发工作流，押注性能与并发。 |
| [google/skills](https://github.com/google/skills) | 今日 +430 | Google 官方发布的 Agent Skills 集合，覆盖其产品与技术栈——厂商开始以「技能包」形式沉淀 Agent 能力。 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 今日 +419 | 确定性流水线 + LLM Agent 的混合架构代码审查工具，带多语言规则集（NPE、线程安全、XSS、SQL 注入），兼容 OpenAI/Anthropic。 |
| [openhackai/OpenHack](https://github.com/openhackai/OpenHack) | 今日 +821 | 自称开源渗透测试 Harness，把 Agent 用于攻击性安全测试，当天冲上热榜。 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | ⭐128,415 | 编码 Agent 的本地代理与技能：压缩回答与工具输出以省 token，且原文可恢复。 |
| [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | 今日 +648 | 本地优先的 AI 会议笔记（本地 SQLite、BYOK、Rust/GPUI），是 Granola 的开源替代。 |

### 🤖 AI 智能体/工作流

| 项目 | Stars | 说明 |
|---|---|---|
| [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | 今日 +2,976 | 今日榜首。NVIDIA 开源的计算机使用 Agent + CLI，可在隔离的目标机器上操作桌面、浏览器与终端，是大厂对「电脑操作 Agent」的正面押注。 |
| [google-research/harness2](https://github.com/google-research/harness2) | 今日 +839 | Google Research 的 Agent Harness 项目，数据未附描述，但同日与 google/skills 一同登榜，指向 Agent 执行框架层面的布局。 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | ⭐327,336 | Agent Harness 性能优化系统：技能、本能、记忆、安全与研究工作流，兼容 Claude Code、Codex、Cursor 等多家客户端。 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | ⭐275,696 | Nous Research 的「随你成长」的 Agent，定位为长期伴随式智能体。 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | ⭐123,944 | 跨会话持久上下文：记录 Agent 会话过程、用 AI 压缩后回注，兼容 Claude Code、Codex、Gemini、Copilot 等。 |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | ⭐124,197 | AI Agent 的浏览器基础设施，官方数据称在 Stealth Bench V2 以 90.5% 通过反爬/机器人墙，居 7 个方案之首。 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | ⭐123,172 | 一个 CLI 让 Agent 读取并搜索 Twitter、Reddit、YouTube、GitHub、B站、小红书等内容源，宣称零 API 费用。 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 今日 +744 | 港大 HKUDS 的个人交易 Agent，是今天「Agent + 垂直场景」的代表项目。 |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | ⭐127,156 | 面向 Agentic 金融研究的多智能体框架，与今日 Vibe-Trading 构成金融 Agent 双向验证。 |

### 📦 AI 应用

| 项目 | Stars | 说明 |
|---|---|---|
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 今日 +1,255 | 今日新增第二高的项目：一个提供跨平台专业 UI/UX 设计智能的 AI Skill，把「设计能力」做成可配送的 Agent 插件。 |
| [MengTo/Skills](https://github.com/MengTo/Skills) | 今日 +571 | DesignCode 作者为 Codex、Claude、Cursor 等编码 Agent 提供的设计与开发技能包，与上者共同验证「设计与前端是 Skills 的第一战场」。 |
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | 今日 +1,287 | 由编码 Agent 执导，用代码生成电影级发布影片与动效，Agent 生成媒体资产赛道的黑马。 |
| [hkudbs/DeepTutor](https://github.com/HKUDS/DeepTutor) | ⭐68,909 | 港大 HKUDS 的终身个性化辅导 Agent，教育场景代表。 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | ⭐90,246 | 开源 AI 求职 Agent：跨公司共享招聘地图、按 CV 1-5 分打分、定制简历与面试准备，本地运行于各类 AI CLI。 |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | ⭐86,514 | 将文档或主题转为原生 PowerPoint（原生形状、转场、图表、旁白），支持自有 .pptx 模板。 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | ⭐78,628 | LLM 驱动多市场股票分析系统，多源行情 + 决策看板 + 自动推送，支持零成本定时运行。 |
| [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) | 今日 +858 | 单张图片即可实时换脸与一键视频深伪，长期在榜，同时是 AIGC 滥用风险的持续提示。 |

### 🧠 大模型/训练

| 项目 | Stars | 说明 |
|---|---|---|
| [ollama/ollama](https://github.com/ollama/ollama) | ⭐191,184 | 本地模型运行入口，当前支持 Inkling、Kimi、GLM、MiniMax、DeepSeek、gpt-oss、Qwen、Gemma 等，是本地 Agent 生态的默认后端。 |
| [huggingface/transformers](https://github.com/huggingface/transformers) | ⭐170,200 | 文本、视觉、音频、多模态模型的统一定义框架，训练与推理通用底座。 |
| [pytorch/pytorch](https://github.com/pytorch/pytorch) | ⭐106,293 | GPU 加速的张量与动态神经网络框架，训练侧事实标准。 |
| [tensorflow/tensorflow](https://github.com/tensorflow/tensorflow) | ⭐200,336 | 面向所有人的开源机器学习框架，长期基础盘。 |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | ⭐77,751 | 两小时从 0 训练一个 64M 大模型，是极低成本练手/教学路径的持续热门。 |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | ⭐110,427 | 用 PyTorch 一步步实现类 ChatGPT 的大模型，系统化学习 LLM 的首选教材仓库。 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | ⭐83,985 | AI 工程化学习仓库（Learn it / Build it / Ship it），与前者共同构成「从零到大模型工程」课程矩阵。 |
| [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) | 今日 +494 | 高性能分布式文件系统，针对 AI 训练与推理负载设计，属于训练基础设施侧少见的今日热榜项目。 |

### 🔍 RAG/知识库

| 项目 | Stars | 说明 |
|---|---|---|
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | ⭐164,301 | 把代码库连同文档、SQL schema、配置与 PDF 变成可查询知识图；本地确定性 AST 解析、每条边可解释、**不依赖向量库**，是 RAG 路线分化标志。 |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | ⭐95,829 | 自称「Agent 原生的数据库」，从 RAG 引擎演进为上下文基础设施。 |
| [langgenius/dify](https://github.com/langgenius/dify) | ⭐163,594 | 同一工作台内构建 Agentic 工作流与 RAG 流水线，支持云、VPC 与自托管。 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | ⭐151,138 | 定位已转为「Agent 工程平台」，是 RAG 到 Agent 的连续体。 |
| [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | ⭐89,347 | 面向 AI Agent 的托管抓取/抽取/搜索 API，仓库本身是 Apache-2.0 开源爬虫并可自托管。 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | ⭐82,506 | 在进入 LLM 前压缩工具输出、日志、文件与 RAG chunk，官方称编码 Agent 省 20% token、JSON 省 60-95%。 |
| [Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm) | ⭐69,546 | 本地优先的私有化 Agent 与知识库体验，强调「自有智能」。 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | ⭐161,847 | 亲和的 AI 界面层，兼容 Ollama 与 OpenAI API 等。 |

---

## 3. 趋势信号分析

**爆发点集中在 Agent 的非模型层。** 今日新增前列是 NVIDIA/NOCA（+2,976）、ui-ux-pro-max-skill（+1,255）、cinetic（+1,287）、google-research/harness2（+839）、OpenHack（+821），几乎全是 Harness、Skill、执行环境与 Agent 产出物，而非模型本身。**「Agent Skill」是今日首次形成明显群体的技术形态**：Google 官方 skills、MengTo/Skills、ui-ux-pro-max-skill、transitions.dev 同日出现，技能包正在变成跨客户端（Claude Code / Codex / Cursor）的可分发资产标准，vendors 之间开始争夺这一分发位。**第二条新线索是 token 经济学**：caveman 与 headroom 分别从回答压缩与输入压缩切入，cadence 与 claude-mem 则做跨会话记忆——都是为 Agent 长期运行降本。**关联性推断**：NVIDIA NOCA、Google harness2、阿里代码审查、华为之外的多方同日入场，加上 NVIDIA garak 与 OpenHack 一防一攻，显示随着模型能力趋同，竞争焦点已转移到「Agent 如何安全、可控、低成本地在真实环境执行」，与近期厂商密集发布计算机使用/编码 Agent 的方向一致；RAG 侧则同步出现「弃用向量库、改用确定性知识图」的路线之争。

---

## 4. 社区关注热点

- **[NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)** — 今日唯一近 3,000 新增的项目，且是 NVIDIA 官方发布；如果你在做浏览器/桌面自动化，这是需要第一时间评估的对手与可复用基线。
- **Agent Skills 分发标准（[google/skills](https://github.com/google/skills)、[nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)、[MengTo/Skills](https://github.com/MengTo/Skills)）** — 大厂与个人开发者同一天填同一格，技能包很可能是接下来半年最容易被复用的开源资产形式，值得先看懂格式与调用约定。
- **上下文与 token 压缩层（[headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)、[JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)、[thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)）** — 三个项目分别从输入、输出、跨会话记忆压缩成本，对长跑 Agent 的账单影响直接，适合作为低成本改造项试点。
- **Agent 安全与攻防（[NVIDIA/garak](https://github.com/NVIDIA/garak)、[openhackai/OpenHack](https://github.com/openhackai/OpenHack)）** — 从漏洞扫描到渗透测试 Harness 同日登榜，说明 Agent 授权执行已带来可量化的安全需求，安全团队应尽早纳入流水线。
- **RAG 的无向量化分支（[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)）** — 以 AST 确定性解析 + 可解释边替代向量检索、覆盖代码与 schema，对代码库问答场景是一个值得对比测试的替代路线。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*