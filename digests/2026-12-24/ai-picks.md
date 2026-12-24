# 今日 AI 必看 · 2026-12-24

1. **Anthropic 公布 OSS Scanner 上线两个月后的首批数据：594 个项目参与，已修补 21,337 个报告问题**
   首次用修补率、误报率、成本等硬指标，量化评估 AI 找漏洞的价值
   [来源：Anthropic](https://www.anthropic.com/research/oss-scanner-dec-2026)

2. **Anthropic 与数学教授 David Jordan 合作，把量子拓扑的证明形式化进 Lean，形成首个大规模语料库**
   把 Claude 定位为形式化数学的基础设施，AI 生成的内容以可机器检验为终点
   [来源：Anthropic](https://www.anthropic.com/research/tools-for-building-a-golden-library)

3. **anthropics/sandbox-runtime 发布当天获得 429 个星标，提供操作系统级文件系统与网络限制沙箱**
   无需容器即可约束任意进程，是让 Agent 执行不可信代码的轻量路径
   [来源：AI 开源趋势日报](https://github.com/anthropics/sandbox-runtime)

4. **METR 发布对 Anthropic 模型最坏情况失准的独立评估**
   第三方对前沿模型失准风险的原始技术评估，是相关报道的一手来源
   [来源：Hacker News](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/)

5. **降低权重精度可减少 LLM 微调中的技能遗忘**
   为端侧微调提供了一条低成本替代路径，以缓冲 LoRA 学不动与蒸馏开销
   [来源：ArXiv AI 研究日报](http://arxiv.org/abs/2612.39602v1)

6. **准确率稳定但答案不稳定：质疑 LLM 单一 accuracy 打分评估惯例**
   在 6 个模型、5 个基准上重复采样，直接冲击下游评估方法论
   [来源：ArXiv AI 研究日报](http://arxiv.org/abs/2612.39664v1)

7. **pydantic/monty 获得 124 个星标：用 Rust 编写的 Python 安全沙箱**
   与 sandbox-runtime 构成进程级和语言级的双层隔离
   [来源：AI 开源趋势日报](https://github.com/pydantic/monty)

8. **OpenClaw v2026.12.21-beta.3 收紧 Shell 审批范围，覆盖赋值语句与算术循环**
   安全模型收紧，依赖“审批后执行任意脚本”的自动化脚本需同步调整
   [来源：OpenClaw 项目日报](https://github.com/openclaw/openclaw)
