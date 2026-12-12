# 超声课题精读 · 2026-12-12

> 从近几年已发表的期刊和会议论文中择优，重点关注超声去噪、去散斑和去噪质评。

1. **Adversarial robustness of deep learning-based thyroid nodule segmentation in ultrasound.** · `PLOS digital health · 2026`
   **做什么：** 在192例甲状腺结节B-mode视频上构建斑点放大与频域相位扰动攻击，并比较三种推理期去噪/集成防御。
   **为什么读：** 用斑点与傅里叶相位扰动攻击评估去噪对分割鲁棒性影响；限于分割任务与仿真扰动，非真实噪声去噪质评。
   [阅读论文](https://doi.org/10.1371/journal.pdig.0001797)

2. **Computer-Aided Diagnosis System for Sow Pregnancy Using Low-Frequency Portable Ultrasound Videos with Preprocessing and Augmentation Techniques.** · `Animals : an open access journal from MDPI · 2026`
   **做什么：** 1895头母猪低频便携超声视频，对比小波去噪加CLAHE与Mixup，按母猪级重复划分评估妊娠分类。
   **为什么读：** 下游分类验证去噪预处理；仅分类增益且多重比较未校正，不能当作图像质量或临床收益证据。
   [阅读论文](https://doi.org/10.3390/ani16213470)
