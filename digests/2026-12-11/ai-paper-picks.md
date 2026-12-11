# 超声课题精读 · 2026-12-11

> 从近几年已发表的期刊和会议论文中择优，重点关注超声去噪、去散斑和去噪质评。

1. **Self-supervised Deep Learning for Denoising in Ultrasound Microvascular Imaging.** · `Biomedical signal processing and control · 2026`
   **做什么：** 用波束形成RF血流数据的互补角度子集构造自监督训练对，血管信号一致而噪声变化；在体无造影猪肾训练，跨受试猪肾、人肾和人肝的造影/无造影数据测试。
   **为什么读：** 真实采集的体内自监督去噪，训练/测试受试分离，贴近超声盲去噪设定；值得对照其角度子集构造与跨器官泛化，但需核查噪声独立性与下游血管量化验证。
   [阅读论文](https://doi.org/10.1016/j.bspc.2026.110368)

2. **Denoising Echocardiography with an Improved Diffusion Model.** · `Annual International Conference of the IEEE Engineering in Medicine and Biology Society. IEEE Engineering in Medicine and Biology Society. Annual International Conference · 2024`
   **做什么：** 扩散模型加插值技术，在每个扩散步将初始无噪图与对应噪图插值生成中间图，以简单U-Net在无监督方式下处理超声噪声。
   **为什么读：** 可迁移的是扩散步插值构造监督信号的模块，需在体模与真实采集上验证；其无监督假设与去噪后结构保真、无参考质评的衔接是主要待检验点。
   [阅读论文](https://doi.org/10.1109/embc53108.2024.10782561)
