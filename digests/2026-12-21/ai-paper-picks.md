# 超声课题精读 · 2026-12-21

> 从近几年已发表的期刊和会议论文中择优，重点关注超声去噪、去散斑和去噪质评。

1. **RFDNet: Robust Frequency-Based Denoising Network for 3D Ultrasound Vascular Imaging Using a Row-Column Addressed Array.** · `Ultrasonic imaging · 2025`
   **做什么：** 在编码器内嵌可自适应滤波的频率模块做去噪，针对行列寻址阵列PSF各向异性造成的斜坡状噪声，并处理2D切片训练的层间强度不一致。
   **为什么读：** 面向3D超声的频域自适应滤波+域偏移鲁棒性值得借鉴；摘要未给出真实采集与体模对比数据，需核实验证对象。
   [阅读论文](https://doi.org/10.1177/01617346251398442)
