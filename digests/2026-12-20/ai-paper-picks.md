# 超声课题精读 · 2026-12-20

> 从近几年已发表的期刊和会议论文中择优，重点关注超声去噪、去散斑和去噪质评。

1. **Dual-TranSpeckle: Dual-pathway transformer based encoder-decoder network for medical ultrasound image despeckling.** · `Computers in biology and medicine · 2024`
   **做什么：** 双路径Transformer去散斑，语义路径与像素路径并行融合，医学超声去噪
   **为什么读：** 可借鉴语义/像素解耦设计；需对照像素路径并核实验证集为真实采集/合成噪声
   [阅读论文](https://doi.org/10.1016/j.compbiomed.2024.108313)

2. **Despeckling of Ultrasound Images Using Block Matching and SVD in Sparse Representation.** · `Sensors (Basel, Switzerland) · 2022`
   **做什么：** 超像素分割+LBP块匹配构建3D组，SVD稀疏表示去散斑
   **为什么读：** 互信息分组、组张量SVD可作非深度学习基线；仅客观指标、缺医生质评
   [阅读论文](https://doi.org/10.3390/s22145113)
