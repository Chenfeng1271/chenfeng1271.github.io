---
permalink: /
title: "About Me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<style>
.research-keyword {
  color: #2f8fb3;
  font-style: italic;
}

.recruiting-note {
  color: #c62828;
  font-weight: 700;
}

.recruiting-note a {
  color: inherit;
}

.author-me {
  text-decoration: underline;
  text-underline-offset: 0.18em;
}
</style>

**I am actively looking for industry and postdoctoral positions in MLLM pretraining, VLA, World Model, and related areas. Feel free to reach out via [email](mailto:chenfeng1271@gmail.com) if you are interested!**

Hi 👋, I am a final-year Ph.D. candidate  at the University of Adelaide, supervised by
[A/Prof. Bohan Zhuang](https://ziplab.co/people/). My research focuses on developing **efficient and scalable AI algorithms** for multimodal understanding and image generation. Previously, I have worked on the following topics:

- **Long Context Prefilling Efficiency of MLLMs** covering inference, pretraining, post-training, and test-time scaling, including  [ZipVL](https://arxiv.org/abs/2410.08584), [OmniSparse](https://arxiv.org/abs/2511.12201), [Sparsity Forcing](https://arxiv.org/abs/2504.18579), and [EviSelect](https://zhangbo135.github.io/EviSelect/).

- **Long Context Decoding Efficiency of Visual Generation** with speculative decoding, parallel pretraining and post-training distillation, including [ZipAR](https://arxiv.org/abs/2412.04062), [NAR](https://yuanyu0.github.io/nar/) and [FlashAR](https://lxazjk.github.io/FlashAR/).

Currently, my research focuses on **embodied learning**, with two main directions:

- **Long-horizon Decision Efficiency of VLA/WAM/Agent**: improving <span class="research-keyword">policy efficiency</span> and <span class="research-keyword">computation efficiency</span> of VLA/WAM/Agent models to complete tasks with fewer action steps and over longer horizons, reducing redundant inference cost while maintaining robust task performance.

- **World State in World Models**: studying world models through a progressive pipeline from <span class="research-keyword">physical video generation</span> and <span class="research-keyword">physical system modeling</span> to <span class="research-keyword">world state evolution</span> and <span class="research-keyword">next-state prediction</span>, aiming to model physical and causal world states for more faithful world simulation.

<span class="recruiting-note">We are looking for highly self-motivated Master, PhD students and interns. If you are interested in joining our <a href="https://ziplab.co/people/">ZipLab</a> team, please feel free to contact us with your CV as the <a href="https://ziplab.co/uploads/zip-lab-poster-full.html">post</a>!</span>


News
------
- **[2026.012]** 🎉 3 paper accepted to **AAAI 2027**.
- **[2026.11]** I joined **Canva** as a Research Scientist Intern. Sydney, I'm back! 🥳
- **[2026.10]** Our new work, [**History Forcing**](https://ziplab.co/History-Forcing-Project-Page/), is now available!
- **[2026.08]** I joined **Tencent Hunyuan**, focusing on long-horizon agent RL.
- **[2026.07]** 🎉 Our **FlashAR** is adopted by [Xiaomi-Robotics-U0](https://arxiv.org/pdf/2607.11643), achieving an 83x speedup.
- **[2026.06]** 🎉 4 papers accepted to **ECCV 2026**.
- **[2026.04]** 🎉 1 paper accepted to **IEEE TAFFC**.
- **[2026.04]** 🎉 2 papers accepted to **ACL 2026**.
- **[2026.03]** 🎉 4 papers accepted to **CVPR 2026**.



Work Experience
------
- **Research Scientist Intern**, Canva, Sydeny (Nov 2026 – )
- **Research Intern**, Tencent Hunyuan, Shenzhen (Aug 2026 – Nov 2026)
- **Research Intern**, TikTok, Sydney (Oct 2024 – Apr 2025)
- **Research Intern**, Ant Group, Hangzhou (Sep 2022 – Apr 2024)


Preprint
------

<p><sup>*</sup> Equal contribution. <sup>&dagger;</sup> Project lead. <sup>&ddagger;</sup> Corresponding author.</p>

<div class="publication-list__item">
  <div class="publication-list__venue">arXiv</div>
  <div class="publication-list__body">
    <strong>History Forcing: Distilling History-Dependent Continuations for Long-Horizon Video World Models</strong><br>
    Hangyi Kuang<sup>*</sup>, Chengzhi Wang<sup>*</sup>, Yefei He, Weijie Wang, Yuke Zhao, Zhuokun Chen, Zisu Huang, Yifan Yang, Xiaoxuan He<sup>&ddagger;</sup>, <span class="author-me">Feng Chen</span><sup>&ddagger;</sup>, Bohan Zhuang<br>
    <em>arXiv preprint, 2026</em><br>
    [<a href="https://arxiv.org/abs/2611.02782">Paper</a>] [<a href="https://ziplab.co/History-Forcing-Project-Page/">Project</a>] [<a href="https://github.com/xzxxntxdy/History-Forcing">Code</a>] [<a href="https://huggingface.co/papers/2611.02782">Hugging Face</a>]
  </div>
</div>



<div class="publication-list__item">
  <div class="publication-list__venue">arXiv</div>
  <div class="publication-list__body">
    <strong>MixTok: Adaptive Visual Tokenization with Global 1D Tokens and Sparse 2D Refinement</strong><br>
    Chenge Li<sup>*</sup>, Yefei He<sup>*&ddagger;</sup>, Xinyu Liu, <span class="author-me">Feng Chen</span><sup>&ddagger;</sup>, Hong Zhou, Bohan Zhuang<br>
    <em>arXiv preprint, 2026</em><br>
    [<a href="https://arxiv.org/pdf/2610.13181">Paper</a>] [<a href="https://lcglichenge.github.io/MixTok-page/">Project</a>] [<a href="https://github.com/LCGLiChenge/MixTok">Code</a>]
  </div>
</div>

<div class="publication-list__item">
  <div class="publication-list__venue">arXiv</div>
  <div class="publication-list__body">
    <strong>Self-Confirming Superposition Traps in Reinforcement Learning</strong><br>
    Dai Shi, Andi Han, <span class="author-me">Feng Chen</span>, Yiqun Duan, Junbin Gao, Jos&eacute; Miguel Hern&aacute;ndez-Lobato<br>
    <em>arXiv preprint, 2026</em><br>
    [<a href="https://arxiv.org/pdf/2609.32966">Paper</a>] [<a href="https://anonymous.4open.science/r/self-confirming-superposition-traps-SCST/README.md">Code</a>]
  </div>
</div>

<!--
<div class="publication-list__item">
  <div class="publication-list__venue">Preprint</div>
  <div class="publication-list__body">
    <strong>ActCache: Action-Guided Cross-Chunk KV Cache Reuse for Interactive World Models</strong><br>
    Yuanyu He<sup>*</sup>, <span class="author-me">Feng Chen</span><sup>*</sup>, Shaoxuan He, Weijie Wang, Jiasheng Tang, Fan Wang, Yefei He
  </div>
</div>
-->



<div class="publication-list__item">
  <div class="publication-list__venue">arXiv</div>
  <div class="publication-list__body">
    <strong>Physically Plausible Video Generation via Visual-Semantic Chain-of-Events Conditioning</strong><br>
    Zixuan Wang, Yixin Hu, Wen Li, <span class="author-me">Feng Chen</span>, Yan Liu, Duo Peng, Yinjie Lei<br>
    <em>arXiv preprint, 2026</em><br>
    [<a href="https://arxiv.org/pdf/2609.00656">Paper</a>]
  </div>
</div>



<div class="publication-list__item">
  <div class="publication-list__venue">arXiv</div>
  <div class="publication-list__body">
    <strong>Block3D: Efficient Text-to-3D Generation via Block-wise Diffusion</strong><br>
    Bowen Cui, Weijie Wang, Zeyu Zhang, Yefei He, Mingda Lin, Haoyu Zhao, Yuanyu He, Donny Y. Chen, <span class="author-me">Feng Chen</span><sup>&ddagger;</sup>, Bohan Zhuang<br>
    <em>arXiv preprint, 2026</em><br>
    [<a href="https://arxiv.org/pdf/2608.19567">Paper</a>] [<a href="https://alexandertsui.github.io/block3d/">Project</a>] [<a href="https://github.com/ziplab/Block3D">Code</a>] [<a href="https://huggingface.co/papers/2608.19567">Hugging Face</a>]
  </div>
</div>

<div class="publication-list__item">
  <div class="publication-list__venue">arXiv</div>
  <div class="publication-list__body">
    <strong>Evidence-Driven Dynamic Visual Selector for Efficient Long Video Understanding</strong><br>
    Bo Zhang<sup>*</sup>, Wenxin Wang<sup>*</sup>, <span class="author-me">Feng Chen</span><sup>&dagger;</sup>, Zhihao Zhang, Zixuan Wang, Changsheng Li, Yinjie Lei<br>
    <em>arXiv preprint, 2026</em><br>
    [<a href="https://arxiv.org/pdf/2608.05780">Paper</a>] [<a href="https://zhangbo135.github.io/EviSelect/">Project</a>] [<a href="https://zhangbo135.github.io/EviSelect/">Code</a>]
  </div>
</div>




<div class="publication-list__item">
  <div class="publication-list__venue">arXiv</div>
  <div class="publication-list__body">
    <strong>FlashAR: Efficient Post-Training Acceleration for Autoregressive Image Generation</strong><br>
    Junkang Zhou<sup>*</sup>, Yefei He<sup>*&dagger;</sup>, <span class="author-me">Feng Chen</span><sup>*&dagger;</sup>, Weijie Wang, Bohan Zhuang &nbsp;<br>
    <em>arXiv preprint, 2026</em><br>
    [<a href="https://arxiv.org/pdf/2605.09430">Paper</a>] [<a href="https://lxazjk.github.io/FlashAR/">Project</a>] [<a href="https://github.com/lxazjk/LlamaGen-FlashAR">Code</a>]
  </div>
</div>

<div class="publication-list__item">
  <div class="publication-list__venue">arXiv</div>
  <div class="publication-list__body">
    <strong>Dynamic Execution Commitment of Vision-Language-Action Models  </strong><br>
    <span class="author-me">Feng Chen</span>, Xianghui Wang, Yuxuan Chen, Boying Li, Yefei He, Zeyu Zhang, Yicheng Wu &nbsp;<br>
    <em>arXiv preprint, 2026</em><br>
    [<a href="https://arxiv.org/pdf/2605.11567">Paper</a>] [<a href="https://inceptionwang.github.io/A3/">Project</a>] [<a href="https://github.com/INCEPTIONwang/A3">Code</a>]
  </div>
</div>

<div class="publication-list__item">
  <div class="publication-list__venue">arXiv</div>
  <div class="publication-list__body">
    <strong>Recent Advances in Multi-modal 3D Scene Understanding: A Comprehensive Survey and Evaluation</strong><br>
    Yinjie Lei, Zixuan Wang, <span class="author-me">Feng Chen</span>, Guoqing Wang, Peng Wang, Yang Yang<br>
    <em>arXiv preprint, 2023</em><br>
    [<a href="https://arxiv.org/pdf/2310.15676">Paper</a>]
  </div>
</div>

Selected Publications
------



**Efficient MLLM/VLA/Agent**

<!-- <div class="publication-list__item">
  <div class="publication-list__venue">AAAI</div>
  <div class="publication-list__body">
    <strong>GEC: Graph-Guided Evidence Chain for Zero-Shot 3D Understanding</strong><br>
    Jiale He, Jiawang Yang, <span class="author-me">Feng Chen</span><sup>&dagger;</sup>, Ziqin Zhou, Mingkui Tan, Jinli Yang, Yinjie Lei<br>
    <em>AAAI, 2027</em>
  </div>
</div> -->

<div class="publication-list__item">
  <div class="publication-list__venue">AAAI</div>
  <div class="publication-list__body">
    <strong>Dynamic Execution Commitment of Vision-Language-Action Models  </strong><br>
    <span class="author-me">Feng Chen</span>, Xianghui Wang, Yuxuan Chen, Boying Li, Yefei He, Zeyu Zhang, Yicheng Wu &nbsp;<br>
    <em>AAAI, 2027</em><br>
    [<a href="https://arxiv.org/pdf/2605.11567">Paper</a>] [<a href="https://inceptionwang.github.io/A3/">Project</a>] [<a href="https://github.com/INCEPTIONwang/A3">Code</a>]
  </div>
</div>

<div class="publication-list__item">
  <div class="publication-list__venue">ECCV</div>
  <div class="publication-list__body">
    <strong>PolicyTrim: Boosting Intrinsic Policy Efficiency of Vision-Language-Action Models</strong><br>
    Xianghui Wang<sup>*</sup>, <span class="author-me">Feng Chen</span><sup>*</sup>, Wenbo Zhang, Hua Yan, Zixuan Wang, Changsheng Li, Yinjie Lei<br>
    <em>ECCV, 2026</em><br>
    [<a href="https://arxiv.org/pdf/2606.22540">Paper</a>] [<a href="https://inceptionwang.github.io/PolicyTrim/">Project</a>] [<a href="https://github.com/INCEPTIONwang/PolicyTrim">Code</a>] [<a href="https://mp.weixin.qq.com/s/GEfYXLA8S0BDNTaM7QrONA">Post</a>]
  </div>
</div>

<div class="publication-list__item">
  <div class="publication-list__venue">ECCV</div>
  <div class="publication-list__body">
    <strong>Agentic Collaborative Cognition for Zero-Shot 3D Understanding</strong><br>
    Wenxin Wang<sup>*</sup>, Bo Zhang<sup>*</sup>, <span class="author-me">Feng Chen</span><sup>&dagger;</sup>, Zixuan Wang, Wen Li, Changsheng Li, Yinjie Lei<br>
    <em>ECCV, 2026</em><br>
    [<a href="https://arxiv.org/pdf/2606.24649">Paper</a>] [<a href="https://zhangbo135.github.io/agentic-collaborative-cognition/">Project</a>]
  </div>
</div>

<div class="publication-list__item">
  <div class="publication-list__venue">CVPR</div>
  <div class="publication-list__body">
    <strong>Beyond Accuracy: An Empirical Study of Perception Stability in Multimodal Large Language Models</strong><br>
    <span class="author-me">Feng Chen</span>, Chenhui Gou, Yefei He, Yang Yang, Bohan Zhuang, Qi Wu<br>
    <em>CVPR Findings, 2026</em><br>
    [<a href="https://openaccess.thecvf.com/content/CVPR2026F/papers/Chen_Beyond_Accuracy_An_Empirical_Study_of_Perception_Stability_in_Multimodal_CVPRF_2026_paper.pdf">Paper</a>] [<a href="https://github.com/Chenfeng1271/AbilityLens">Code</a>]
  </div>
</div>

<div class="publication-list__item">
  <div class="publication-list__venue">ICLR</div>
  <div class="publication-list__body">
    <strong>Sparsity Forcing: Reinforcing Token Sparsity of MLLMs</strong><br>
    <span class="author-me">Feng Chen</span>, Yefei He, Lequan Lin, Chenhui Gou, Jing Liu, Bohan Zhuang, Qi Wu<br>
    <em>ICLR, 2026</em><br>
    [<a href="https://arxiv.org/abs/2504.18579">Paper</a>]
  </div>
</div>

<div class="publication-list__item">
  <div class="publication-list__venue">AAAI</div>
  <div class="publication-list__body">
    <strong>OmniSparse: Training-Aware Fine-Grained Sparse Attention for Long-Video MLLMs</strong><br>
    <span class="author-me">Feng Chen</span>, Yefei He, Shaoxuan He, Yuanyu He, Jing Liu, Lequan Lin, Akide Liu, Zhaoyang Li, Jiyuan Zhang, Zhenbang Sun, Bohan Zhuang, Qi Wu<br>
    <em>AAAI, 2026</em><br>
    [<a href="https://arxiv.org/abs/2511.12201">Paper</a>]
  </div>
</div>

<div class="publication-list__item">
  <div class="publication-list__venue">ICCV</div>
  <div class="publication-list__body">
    <strong>ZipVL: Efficient Large Vision-Language Models with Dynamic Token Sparsification</strong><br>
    Yefei He, <span class="author-me">Feng Chen</span>, Jing Liu, Wenqi Shao, Hong Zhou, Kaipeng Zhang, Bohan Zhuang<br>
    <em>ICCV, 2025</em><br>
    [<a href="https://arxiv.org/abs/2410.08584">Paper</a>]
  </div>
</div>

<div class="publication-list__item">
  <div class="publication-list__venue">ACL</div>
  <div class="publication-list__body">
    <strong>Less is More: Improving LLM Reasoning with Minimal Test-Time Intervention</strong><br>
    Zhen Yang, Mingyang Zhang, <span class="author-me">Feng Chen</span>, Ganggui Ding, Liang Hou, Xin Tao, Ying-Cong Chen<br>
    <em>ACL, 2026</em><br>
    [<a href="https://arxiv.org/abs/2510.13940">Paper</a>] [<a href="https://github.com/EnVision-Research/MTI">Code</a>]
  </div>
</div>

<div class="publication-list__item">
  <div class="publication-list__venue">NeurIPS</div>
  <div class="publication-list__body">
    <strong>ACT as Human: Multimodal Large Language Model Data Annotation with Critical Thinking</strong><br>
    Lequan Lin, Dai Shi, Andi Han, <span class="author-me">Feng Chen</span>, Qiuzheng Chen, Jiawen Li, Zhaoyang Li, Jiyuan Li, Zhenbang Sun, Junbin Gao<br>
    <em>NeurIPS, 2025</em><br>
    [<a href="https://arxiv.org/abs/2511.09833">Paper</a>]
  </div>
</div>

**Efficient and Controllable World Model**

<div class="publication-list__item">
  <div class="publication-list__venue">ICLR</div>
  <div class="publication-list__body">
    <strong>Gen-RSI: Recursive Self-Improvement of Physical Video Generation through World Proxies</strong><br>
    Akide Liu, Jinbo Xing<sup>&ddagger;</sup>, Chaojie Mao, Ye Li, Mingda Lin, Quanhao Li, Jialong Zuo, Ziyun Dai, Yubo Zhu, Kaixun Jiang, Xiaoxuan He, Zeyu Zhang, Weijie Wang, Kai Zhu, <span class="author-me">Feng Chen</span><sup>&ddagger;</sup>, Yu Liu, Gholamreza Haffari, Bohan Zhuang<br>
    <em>ICLR, 2027</em>
  </div>
</div>

<div class="publication-list__item">
  <div class="publication-list__venue">AAAI</div>
  <div class="publication-list__body">
    <strong>ZipTok3D: High-Fidelity 3D Tokenization with Compact Token Prefixes</strong><br>
    Mingda Lin, Weijie Wang, Zeyu Zhang, Bowen Cui, Yefei He, Haoyu Zhao, Yuanyu He, Donny Y. Chen, <span class="author-me">Feng Chen</span><sup>&ddagger;</sup>, Bohan Zhuang<br>
    <em>AAAI, 2027</em><br>
    [<a href="https://arxiv.org/abs/2609.01740">Paper</a>] [<a href="https://forthloth.github.io/ziptok3d/">Project</a>] [<a href="https://github.com/ziplab/ZipTok3D">Code</a>] [<a href="https://huggingface.co/papers/2609.01740">Hugging Face</a>]
  </div>
</div>

<div class="publication-list__item">
  <div class="publication-list__venue">ICLR</div>
  <div class="publication-list__body">
    <strong>Latent Spatial Memory for Video World Models</strong><br>
    Weijie Wang, Haoyu Zhao, Yifan Yang, <span class="author-me">Feng Chen</span>, Zeyu Zhang, Yefei He, Zicheng Duan, Donny Y. Chen, Yuqing Yang, Bohan Zhuang<br>
    <em> ICLR, 2027</em><br>
    [<a href="https://arxiv.org/abs/2606.09828">Paper</a>] [<a href="https://aka.ms/latent-spatial-memory">Project</a>] [<a href="https://github.com/microsoft/LatentSpatialMemory">Code</a>] [<a href="https://huggingface.co/papers/2606.09828">Hugging Face</a>]
  </div>
</div>



<div class="publication-list__item">
  <div class="publication-list__venue">ICLR</div>
  <div class="publication-list__body">
    <strong>HLA-WM: Hybrid Linear Attention for Long-Horizon Video World Models</strong><br>
    Zhuokun Chen, <span class="author-me">Feng Chen</span>, Xi Lin, Xiyu Wu, Jiahao He, Jianfei Cai, Bohan Zhuang<br>
    <em>ICLR, 2027</em><br>
    [<a href="https://arxiv.org/pdf/2610.05739v1">Paper</a>] [<a href="https://caesarhhh.github.io/hla-wm/">Project</a>] [<a href="https://github.com/Caesarhhh/HLA_">Code</a>] [<a href="https://huggingface.co/papers/2610.05739">Hugging Face</a>]
  </div>
</div>

<div class="publication-list__item">
  <div class="publication-list__venue">ICLR</div>
  <div class="publication-list__body">
    <strong>Any Time, Any Space: A World-State-Centric Framework for Agentic Video Generation</strong><br>
    Weijie Wang<sup>*</sup>, Haomin Zhang<sup>*</sup>, Ye Li<sup>*</sup>, Akide Liu, Zeyu Zhang, Haoyu Zhao, Yefei He, Donny Y. Chen, <span class="author-me">Feng Chen</span>, Bohan Zhuang<br>
    <em>ICLR, 2027</em><br>
    [<a href="https://arxiv.org/abs/2610.20571">Paper</a>] [<a href="https://lhmd.top/atas/">Project &amp; Demo</a>] [<a href="https://github.com/ziplab/ATAS">Code</a>] [<a href="https://huggingface.co/papers/2610.20571">Hugging Face</a>]
  </div>
</div>



<div class="publication-list__item">
  <div class="publication-list__venue">ECCV</div>
  <div class="publication-list__body">
    <strong>LiveWorld: Simulating Out-of-Sight Dynamics in Generative Video World Models</strong><br>
    Zicheng Duan, Jiatong Xia, Zeyu Zhang, Wenbo Zhang, Gengze Zhou, Chenhui Gou, Yefei He, <span class="author-me">Feng Chen</span><sup>&dagger;</sup>, Xinyu Zhang, Lingqiao Liu<br>
    <em>ECCV, 2026</em><br>
    [<a href="https://arxiv.org/abs/2603.07145">Paper</a>] [<a href="https://zichengduan.github.io/pages/LiveWorld/index.html">Project</a>] [<a href="https://github.com/ZichengDuan/LiveWorld">Code</a>] [<a href="https://mp.weixin.qq.com/s/IBAIk3TPzS_UExnHCtNUwg">Post</a>]
  </div>
</div>

<div class="publication-list__item">
  <div class="publication-list__venue">CVPR</div>
  <div class="publication-list__body">
    <strong>Chain of Event-Centric Causal Thought for Physically Plausible Video Generation</strong><br>
    Zixuan Wang<sup>*</sup>, Yixin Hu<sup>*</sup>, Haolan Wang, <span class="author-me">Feng Chen</span><sup>*</sup>, Yan Liu, Wen Li, Yinjie Lei &nbsp;<br>
    <em>CVPR, 2026</em><br>
    [<a href="https://arxiv.org/abs/2603.09094">Paper</a>] [<a href="https://github.com/ZixuanWang0525/CoECT">Code</a>]
  </div>
</div>

<div class="publication-list__item">
  <div class="publication-list__venue">ICCV</div>
  <div class="publication-list__body">
    <strong>Neighboring Autoregressive Modeling for Efficient Visual Generation</strong><br>
    Yefei He<sup>*</sup>, Yuanyu He<sup>*</sup>, Shaoxuan He<sup>*</sup>, <span class="author-me">Feng Chen</span><sup>*</sup>, Hong Zhou, Kaipeng Zhang, Bohan Zhuang &nbsp;<br>
    <em>ICCV, 2025</em><br>
    [<a href="https://arxiv.org/abs/2503.10696">Paper</a>] [<a href="https://yuanyu0.github.io/nar/">Project</a>] [<a href="https://github.com/ThisisBillhe/NAR/tree/main">Code</a>]
  </div>
</div>

<div class="publication-list__item">
  <div class="publication-list__venue">ICML</div>
  <div class="publication-list__body">
    <strong>ZipAR: Accelerating Auto-Regressive Image Generation through Spatial Locality</strong><br>
    Yefei He, <span class="author-me">Feng Chen</span>, Yuanyu He, Shaoxuan He, Hong Zhou, Kaipeng Zhang, Bohan Zhuang<br>
    <em>ICML, 2025</em><br>
    [<a href="https://arxiv.org/abs/2412.04062">Paper</a>] [<a href="https://github.com/thisisbillhe/zipar">Code</a>]
  </div>
</div>

<div class="publication-list__item">
  <div class="publication-list__venue">CVPR</div>
  <div class="publication-list__body">
    <strong>Training-free Dense-Aligned Diffusion Guidance for Modular Conditional Image Synthesis</strong><br>
    Zixuan Wang, Duo Peng, <span class="author-me">Feng Chen</span>, Yuwei Yang, Yinjie Lei<br>
    <em>CVPR, 2025</em><br>
    [<a href="https://openaccess.thecvf.com/content/CVPR2025/papers/Wang_Training-free_Dense-Aligned_Diffusion_Guidance_for_Modular_Conditional_Image_Synthesis_CVPR_2025_paper.pdf">Paper</a>] [<a href="https://github.com/ZixuanWang0525/DADG">Code</a>]
  </div>
</div>

<div class="publication-list__item">
  <div class="publication-list__venue">CVPR</div>
  <div class="publication-list__body">
    <strong>Training-free Motion Factorization for Compositional Video Generation</strong><br>
    Zixuan Wang, Ziqin Zhou, <span class="author-me">Feng Chen</span>, Duo Peng, Yixin Hu, Changsheng Li, Yinjie Lei<br>
    <em>CVPR, 2026</em><br>
    [<a href="https://arxiv.org/abs/2603.09104">Paper</a>]
  </div>
</div>

**Others**

<div class="publication-list__item">
  <div class="publication-list__venue">IEEE TAFFC</div>
  <div class="publication-list__body">
    <strong>UGPT: Uncertain Graph Prompt Tuning for Micro-expression Recognition</strong><br>
    Jiateng Liu, Hengcan Shi, <span class="author-me">Feng Chen</span>, Min Liu, Yaonan Wang, Wenming Zheng<br>
    <em>IEEE Transactions on Affective Computing, 2026</em><br>
    [<a href="https://www.computer.org/csdl/journal/ta/5555/01/11592488/2hLQuGoLGta">Paper</a>]
  </div>
</div>

<div class="publication-list__item">
  <div class="publication-list__venue">Information Fusion</div>
  <div class="publication-list__body">
    <strong>Balanced Cross-modal Prompt Learning and Fusion Network for Multi-modal Fake News Detection</strong><br>
    Fei Wu, Hao Jin, <span class="author-me">Feng Chen</span>, Yimu Ji, Xiao-Yuan Jing, Guo-Ping Jiang<br>
    <em>Information Fusion, 2025</em><br>
    [<a href="https://doi.org/10.1016/j.inffus.2025.103196">Paper</a>]
  </div>
</div>

<div class="publication-list__item">
  <div class="publication-list__venue">Pattern Recognition</div>
  <div class="publication-list__body">
    <strong>Learning Multi-granularity Representation with Transformer for Visible-Infrared Person Re-identification</strong><br>
    Yujian Feng<sup>*</sup>, <span class="author-me">Feng Chen</span><sup>*</sup>, Guozi Sun, Fei Wu, Yimu Ji, Tianliang Liu, Shangdong Liu, Xiao-Yuan Jing, Jiebo Luo<br>
    <em>Pattern Recognition, 2025</em><br>
    [<a href="https://doi.org/10.1016/j.patcog.2025.111510">Paper</a>]
  </div>
</div>

<div class="publication-list__item">
  <div class="publication-list__venue">Pattern Recognition</div>
  <div class="publication-list__body">
    <strong>Homogeneous and Heterogeneous Relational Graph for Visible-Infrared Person Re-Identification</strong><br>
    Yujian Feng<sup>*</sup>, <span class="author-me">Feng Chen</span><sup>*</sup>, Jian Yu, Yimu Ji, Fei Wu, Shangdong Liu, Xiao-Yuan Jing<br>
    <em>Pattern Recognition, 2025</em><br>
    [<a href="https://doi.org/10.1016/j.patcog.2024.110981">Paper</a>] [<a href="https://github.com/fegnyujian/Homogeneous-and-Heterogeneous-Relational-Graph">Code</a>]
  </div>
</div>

<div class="publication-list__item">
  <div class="publication-list__venue">IEEE TMM</div>
  <div class="publication-list__body">
    <strong>Cross-Modality Spatial-Temporal Transformer for Video-Based Visible-Infrared Person Re-Identification</strong><br>
    Yujian Feng<sup>*</sup>, <span class="author-me">Feng Chen</span><sup>*</sup>, Jian Yu, Yimu Ji, Fei Wu, Tianliang Liu, Shangdong Liu, Xiao-Yuan Jing, Jiebo Luo<br>
    <em>IEEE Transactions on Multimedia, 2024</em><br>
    [<a href="https://doi.org/10.1109/TMM.2024.3354575">Paper</a>]
  </div>
</div>

<div class="publication-list__item">
  <div class="publication-list__venue">IEEE TMM</div>
  <div class="publication-list__body">
    <strong>Visible-Infrared Person Re-Identification via Cross-Modality Interaction Transformer</strong><br>
    Yujian Feng, Jian Yu, <span class="author-me">Feng Chen</span>, Yimu Ji, Fei Wu, Shangdong Liu, Xiao-Yuan Jing<br>
    <em>IEEE Transactions on Multimedia, 2023</em><br>
    [<a href="https://doi.org/10.1109/TMM.2022.3224663">Paper</a>]
  </div>
</div>

<div class="publication-list__item">
  <div class="publication-list__venue">SDM</div>
  <div class="publication-list__body">
    <strong>Coarse-to-Fine Open Information Extraction via Relation Oriented Reading Comprehension</strong><br>
    Tingxin Li, Rui Meng, <span class="author-me">Feng Chen</span>, Jianming Wu<br>
    <em>SDM, 2023</em><br>
    [<a href="https://doi.org/10.1137/1.9781611977653.ch103">Paper</a>]
  </div>
</div>

<div class="publication-list__item">
  <div class="publication-list__venue">ICCV</div>
  <div class="publication-list__body">
    <strong>Uncertainty-guided Learning for Improving Image Manipulation Detection</strong><br>
    Kaixiang Ji, <span class="author-me">Feng Chen</span>, Xin Guo, Yadong Xu, Jian Wang, Jingdong Chen<br>
    <em>ICCV, 2023</em><br>
    [<a href="https://openaccess.thecvf.com/content/ICCV2023/papers/Ji_Uncertainty-guided_Learning_for_Improving_Image_Manipulation_Detection_ICCV_2023_paper.pdf">Paper</a>]
  </div>
</div>



<div class="publication-list__item">
  <div class="publication-list__venue">ACM MM</div>
  <div class="publication-list__body">
    <strong>Learning Implicit Entity-object Relations by Bidirectional Generative Alignment for Multimodal NER</strong><br>
    <span class="author-me">Feng Chen</span>, Jiajia Liu, Kaixiang Ji, Wang Ren, Jian Wang, Jingdong Wang<br>
    <em>ACM MM, 2023</em><br>
    [<a href="https://arxiv.org/abs/2308.02570">Paper</a>]
  </div>
</div>

<div class="publication-list__item">
  <div class="publication-list__venue">Pattern Recognition</div>
  <div class="publication-list__body">
    <strong>JSPNet: Learning Joint Semantic & Instance Segmentation of Point Clouds via Feature Self-Similarity and Cross-Task Probability</strong><br>
    <span class="author-me">Feng Chen</span>, Fei Wu, Guangwei Gao, Yimu Ji, Jing Xu, Guo-Ping Jiang, Xiao-Yuan Jing<br>
    <em>Pattern Recognition, 2022</em><br>
    [<a href="https://doi.org/10.1016/j.patcog.2021.108250">Paper</a>] [<a href="https://github.com/Chenfeng1271/JSPNet">Code</a>]
  </div>
</div>

Professional Activities
------
- **Reviewer**: CVPR, ICCV, ECCV, NeurIPS, ICML, ICLR, IJCV
- **Area Chair**: NeurIPS


Awards
------

- **Jiangsu Province Outstanding Graduate**, 2021
- **Jiangsu Province Outstanding Master Thesis Award**, 2021
