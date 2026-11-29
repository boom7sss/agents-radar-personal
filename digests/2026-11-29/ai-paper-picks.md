# 超声课题精读 · 2026-11-29

> 从近几年已发表的期刊和会议论文中择优，重点关注超声去噪、去散斑和去噪质评。

1. **Breast ultrasound image despeckling using multi-filtering DFrFT and adaptive fast BM3D.** · `Computer methods and programs in biomedicine · 2024`
   **做什么：** 用多滤波DFrFT预处理乳腺超声，再以自适应快速BM3D协同去斑；验证为公开乳腺超声数据上的指标对比，含合成与真实噪声需区分。
   **为什么读：** 值得看其频域子带滤波与BM3D协同的对照设计及参数自适应；关键局限是仅有图像指标，无医生评分或下游诊断验证。
   [阅读论文](https://doi.org/10.1016/j.cmpb.2024.108042)

2. **Scalable Diffusion Models with Transformers** · `ICCV · 2023 · 方法借鉴（未在超声验证）`
   **做什么：** DiT以潜空间patch transformer在ImageNet类别生成上做缩放实验，比较不同规模与结构变体。
   **为什么读：** 可迁移假设：将结构/噪声分为独立token流并控制容量对比，用于超声去斑的结构保真评估；原论文未做此分离，属推测，前提是具备配对干净图像。
   [阅读论文](https://openaccess.thecvf.com/content/ICCV2023/html/Peebles_Scalable_Diffusion_Models_with_Transformers_ICCV_2023_paper.html)
