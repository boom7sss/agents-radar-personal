# 超声课题精读 · 2026-12-22

> 从近几年已发表的期刊和会议论文中择优，重点关注超声去噪、去散斑和去噪质评。

1. **Application of a denoising Doppler algorithm in adnexal mass ultrasound: impact on color score assignment and perceived image quality.** · `Ultraschall in der Medizin (Stuttgart, Germany : 1980) · 2026`
   **做什么：** 前瞻多中心100例附件肿块彩色多普勒视频，13名评估者盲前盲后评分，OvAi去噪评估IOTA色评分与图像质量。
   **为什么读：** 真实采集+医生评分+观察者一致性（κ未变）的负结果，可作为去噪前后质评设计与“平滑≠临床获益”的对照。
   [阅读论文](https://doi.org/10.1055/a-2716-6560)

2. **Novel Clinical Hybrid Deep Framework for Denoising and Anatomical Segmentation in Challenging Ultrasound Conditions.** · `Ultrasonic imaging · 2025`
   **做什么：** 安全增强框架（自适应分数阶卷积与梯度细化）联合超像素超图/NODE分割，并在四名放射科医生定性评估。
   **为什么读：** 去散斑同时做分割并引入多名医生评分，可直接借鉴其“保结构+下游分割+临床打分”验证组合；条件与样本细节需精读确认。
   [阅读论文](https://doi.org/10.1177/01617346251384596)
