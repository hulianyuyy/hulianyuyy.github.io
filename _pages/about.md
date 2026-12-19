---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

Lianyu Hu is a Research Fellow at the College of Computing and Data Science of Nanyang Technological University, working with Prof [Yang Liu](https://dr.ntu.edu.sg/entities/person/Liu-Yang). Previously, he obtained his PhD degree from Tianjin University, China, in 2025.06, supervised by Prof [Wei Feng](https://scholar.google.com/citations?user=7ory1i8AAAAJ&hl=zh-CN&oi=ao). During his graduate student period, he worked closely with Prof [Shenglan Liu](https://scholar.google.com/citations?hl=zh-CN&user=MtbsE3YAAAAJ). His research interest includes Multimodal Learning, Embodied Intelligence and Video Understanding. 

# 🔥 News
- We release [**TennisExpert**](https://arxiv.org/abs/2603.13397), which aims to provide high-quality commentaries in real time for tennis matches. It first provides a large-scale, fine-grained and diverse tennis dataset, termed TennisVL to aim MLLMs to understand tennis. A expert model termed as TennisExpert is them trained with superior performance than Gemini-3.0-pro and GPT-5.2.

- We release [**LightVLM**](https://arxiv.org/pdf/2509.00419), an highly efficient method for large vision language models with a two-stage design. It improves model efficiency by first conducting visual token merging in the encoding stage and then adopt KV Cache compression in the decoding stage. It could achieve about **2×** throughput across diffferent benchmarks and **3.21×** throughput boost when outputting longer sequences.

## 🖊️ Selected Publications ($\dagger$ denotes Corresponding Author)
## 📖 Technical Report
- **Lianyu Hu**, Wei Feng, Liqing Gao, Zekang Liu, Liang Wan. [CorrNet+: Sign Language Recognition and Translation via Spatial-Temporal Correlation](https://arxiv.org/pdf/2404.11111.pdf), 2024.04. [[code](https://github.com/hulianyuyy/CorrNet_Plus)].
  
- **Lianyu Hu**, Tongkai Shi, Liqing Gao, Zekang Liu, Wei Feng.  [Improving Continuous Sign Language Recognition with Adapted Image Models](https://arxiv.org/pdf/2404.08226.pdf), 2024.04. [[code](https://github.com/hulianyuyy/AdaptSign)].
  
## 📖 PrePrint
- Banghai Zhang, Borui Xu, Wenyuan Shao, Xiaoyu Ma, Hantao Mei<sup>$\dagger$</sup>, **Lianyu Hu<sup>$\dagger$</sup>**, Zhanxi Wang<sup>$\dagger$</sup>, Yang Liu. [SpecMotion: Toward Open-Ended Robot Motion Control](https://arxiv.org/pdf/2612.06860). 2026.12.
- Xiaoyu Ma, **Lianyu Hu<sup>$\dagger$</sup>**, Zixuan Hu, Zhizhen Wu, Zeqin Liao, Shengqian Qin, Yang Liu. [VTree: Question-Driven Growth of Hierarchical Memory for Agentic Long-Video Understanding](https://arxiv.org/abs/2611.28093). 2026.11.
- Liqi Pan, Hongyu Gong, Hsiao-Tong Hsu, Shuai Guo, Tong Lei, Yangyang Hu, Zeqin Liao, **Lianyu Hu**, Yang Liu, Zibin Zheng. [From Plan Generation to Reliable Execution: An Architecture-Centric Survey of Embodied Long-Horizon LLM Agents](https://www.preprints.org/manuscript/202610.2483). 2026.10.
- Qiankun Li, Junyuan Mao, Jinyue Li,..., **Lianyu Hu**, Liang Lin, Hao Wu, Yiqi Zhao, Huahui Yi, Qingbo Kang, Aiping Liu, Junxin Chen, Bo Fang, Yue Huang, Zhou Wang, Vivek Mohan, Viktor Schlegel, Kun Wang, Zengxiang Li, Yueming Jin, Weidong Cai, Xun Chen, Zhigang Zeng, Yang Liu, Nan Liu. [Trustworthy Medical Multimodal Large Language Models: Taxonomy, Evaluation, and Benchmarks](https://www.preprints.org/manuscript/202609.0962). 2026.09.
- Zeqin Liao, Yuhong Nan, Henglong Liang, Zixu Gao, **Lianyu Hu<sup>$\dagger$</sup>**, Yuqiang Sun, Zhijie Zhong, Xiaoyu Ma, Zibin Zheng, Yang Liu. [SmartMemory: Detecting On-chain-off-chain Communication Inconsistency for Smart Contract via Memory-based Agent](https://arxiv.org/abs/2609.34983). 2026.09.
- Kailin Lyu, Zhiqiang Yuan, Jianwei He, Qiwei Yan, Xuanbo Su, Nanxing Hu, Yang Liu, Ce Hao, Shengqian Qin, **Lianyu Hu<sup>$\dagger$</sup>**, Jinchao Zhang<sup>$\dagger$</sup>, Jie Zhou. [PhotoCraft: Agentic Reasoning with Hierarchical Self-Evolving Memory for Deep Image Search](https://arxiv.org/abs/2606.03099). 2026.06.
- Zeqin Liao, Peifan Ren, Zixu Gao, Hongyu Gong, **Lianyu Hu<sup>$\dagger$</sup>**, Wenbing Tang, Yuhong Nan, Zibin Zheng, Yang Liu. [VLAMotor: Test-Guided Enhancement of Vision-Language-Action Models via Agent-BasedData Synthesis](https://arxiv.org/abs/2606.00053). 2026.06.
- Xiaoyu Ma, **Lianyu Hu<sup>$\dagger$</sup>**, Wenbing Tang<sup>$\dagger$</sup>, Zixuan Hu, Zeqin Liao, Zhizhen Wu, Yang Liu. [BrainMem: Brain-Inspired Evolving Memory for Embodied Agent Task Planning](https://arxiv.org/abs/2604.16331). 2026.04.
- Zhaoyu Liu, Xi Weng, **Lianyu Hu<sup>$\dagger$</sup>**, Zhe Hou, Kan Jiang, Jin Song Dong, Yang Liu.  [TennisExpert: Towards Expert-Level Analytical Sports Video Understanding](https://arxiv.org/abs/2603.13397). 2026.03. [[code](https://github.com/LZYAndy/TennisExpert)].
  
- Kailin Lyu, Kangyi Wu, Pengna Li, Xiuyu Hu, Qingyi Si, Cui Miao, Ning Yang, Zihang Wang, Long Xiao, **Lianyu Hu<sup>$\dagger$</sup>**, Jingyuan Sun<sup>$\dagger$</sup>, Ce Hao. [HiMemVLN: Enhancing Reliability of Open-Source Zero-Shot Vision-and-Language Navigation with Hierarchical Memory System](https://arxiv.org/abs/2603.14807). 2026.03. [[code](https://github.com/lvkailin0118/HiMemVLN)].
  
- **Lianyu Hu**, Fanhua Shang, Liang Wan, Wei Feng. [LightVLM: Acceleraing Large Multimodal Models with Pyramid Token Merging and KV Cache Compression](https://arxiv.org/pdf/2509.00419). 2025.09. 

## 📖 Accepted Publications
### 📕 2026
- Jiayao Tan, Zheng Lu, **Lianyu Hu<sup>$\dagger$</sup>**, Fuyuan Hu, Wei Feng, Liang Wan. CIRCE: Counterfactually Informed Reliable Component Evidence for Continual Phrase-to-Patch Alignment. **<i>ICLR 2027</i>**.
- Wenyuan Wang, **Lianyu Hu<sup>$\dagger$</sup>**, Hao Wang, Yang Liu. [PhysMRV: Physical Memory Retrieval and Verification for Physics Plausibility Reasoning](https://arxiv.org/pdf/2607.10190). **<i>ICLR 2027</i>**.
- Kailin Lyu, Di Wu, Jianwei He, Pengwei Zhang, Yongen Zhao, Zhiqiang Yuan, Long Xiao, Jianing Zeng, Kangyi Wu, Pengna Li, Lin Shu, **Lianyu Hu**, Xiaobin Hu, Jie Hao, Ce Hao. TouchAgent: Benchmarking and Advancing Real-World Tactile Intelligence。 **<i>ICLR 2027</i>**.
- Kailin Lyu ,Kangyi Wu, Pengna Li, Wenxuan Song, ..., Ce Hao<sup>$\dagger$</sup>, **Lianyu Hu<sup>$\dagger$</sup>**, Dongrui Liu, Chuang Zhu, Yonggang Qi, Xingjun Ma, Hao Chen, Qing Guo, Weinan Zhang, Qi Li, Shanghang Zhang, Zhigang Zeng, Chunhua Shen, Yu-Gang Jiang, Tieniu Tan, Yang Liu. [From Instruction Following to Cognitive Navigation: A Survey on the Evolution of Vision-and-Language Navigation](https://www.preprints.org/manuscript/202606.2231). **<i>Machine Intelligence Research (MIR), 2026</i>**.
- Xukai Ding, **Lianyu Hu<sup>$\dagger$</sup>**, Shengqian Qin, Wei Feng. HiCoP: Hierarchical Complementary Prompting with Cross-Layer Evidence for Robust Missing-Modality Learning. **<i>AAAI 2027</i>**.
- **Lianyu Hu**, Hongwei Zeng, Xiaoyu Ma, Minghui Xue, Zonghao Ying, Zhaolu Kang, Qing Guo, Jie Zhang, Yang Liu. [MemoryVLN: Memory-Augmented Vision-Language Navigation](https://openreview.net/forum?id=vHb61DlKTh). **<i>Transactions on Machine Learning Research (TMLR), 2026</i>**.
- Peidong Liu, **Lianyu Hu<sup>$\dagger$</sup>**, Wei Feng. [FiMA: Fine-grained Multimodal Alignment for Gloss-Free Sign Language Translation](https://aclanthology.org/2026.emnlp-main.2253/). **<i>EMNLP 2026</i>**.
- Kailin Lyu, Di Wu, Pengwei Zhang, Yuhang Zheng, Yingxin Lai, Long Xiao, Kangyi Wu, Pengna Li, Chen Gao, **Lianyu Hu**, Xiaobin Hu, Jie Hao, Ce Hao, Weihao Yuan, Shuicheng Yan. TouchThinker: Scaling Tactile Commonsense Reasoning to the Open World with Large-scale Data and Action-aware Representation. **<i>EMNLP 2026</i>**.
- Xi Weng, Zhaoyu Liu, **Lianyu Hu**, Jin Song Dong. The Locality Trade-off in Masked Patch Self-Distillation. **<i>NeurIPS, 2026</i>**.
- Zonghao Ying, Haowen Dai, **Lianyu Hu**, Zonglei Jing, Quanchen Zou, Yaodong Yang, Aishan Liu, Xianglong Liu. Reading Between the Pixels: An Inscriptive Jailbreak Attack on Text-to-Image Models. **<i>ACM MultiMedia 2026</i>**.
- Chenghua Zhu, Zhaolu Kang, Qifan Shi, Siyan Wu, Kehan Jiang, Lei Wei, **Lianyu Hu**, Guangyuan Dong, Mingbo Yang, Rui Lu, Guibo Luo. COMET: Contrastive Motion-Enhanced Temporal Reasoning for Video Multimodal Large Language Models. **<i>ACM MultiMedia 2026</i>**.
- **Lianyu Hu**, Shengqian Qin, Zeqin Liao, Qing Guo, Liang Wan, Wei Feng, Yang Liu. [CoLT: Teaching Multi-Modal Models to Think with Chain of Latent Thoughts](https://arxiv.org/pdf/2606.31986v1). **<i>ECCV 2026</i>**. [[code](https://github.com/hulianyuyy/CoLT)].
  
- **Lianyu Hu**, Xiaoyu Ma, Zeqin Liao, Yang Liu. [TVI-CoT: Text-Visual Interleaved Chain-of-Thought Reasoning for Multimodal Understanding](https://arxiv.org/pdf/2606.08464v1). **<i>ICML 2026</i>**.
  
- **Lianyu Hu**, Liqing Gao, Fanhua Shang, Liang Wan, Wei Feng. [iLLaVA: An Image is Worth Fewer Than 1/3 Input Tokens in Large Multimodal Models](https://arxiv.org/pdf/2412.06263), **<i>ICLR 2026</i>**. [[code](https://github.com/hulianyuyy/iLLaVA)].

### 📕 2025 and Before
- Tongkai Shi, **Lianyu Hu<sup>$\dagger$</sup>**, Fanhua Shang, Liqing Gao, Wei Feng. [GReg: Geometry-Aware Region Refinement for Sign Language Video Generation](https://openaccess.thecvf.com/content/ICCV2025/papers/Shi_GReg_Geometry-Aware_Region_Refinement_for_Sign_Language_Video_Generation_ICCV_2025_paper.pdf). **<i>ICCV 2025</i>**.

- **Lianyu Hu**, Tongkai Shi, Wei Feng, Fanhua Shang, Liang Wan. [Deep Correlated Prompting for Visual Recognition with Missing Modalities](https://arxiv.org/abs/2410.06558). **<i>NeurIPS 2024</i>**. [[code](https://github.com/hulianyuyy/Deep_Correlated_Prompting)].
  
- Tongkai Shi, **Lianyu Hu**, Fanhua Shang, Jichao Feng, Peidong Liu, Wei Feng. [Pose-Guided Fine-Grained Sign Language Video Generation](https://arxiv.org/abs/2409.16709). **<i>ECCV 2024</i>**. [[code](https://github.com/shitongkai/PGMM)].
  
- **Lianyu Hu**, Liqing Gao, Zekang Liu, Wei Feng. [Spatial Temporal Aggregation for Efficient Continuous Sign Language Recognition](https://ieeexplore.ieee.org/document/10488467). **<i>IEEE Transactions on Emerging Topics in Computational Intelligence (TETCI), 2024</i>**.

- **Lianyu Hu**, Liqing Gao, Zekang Liu, Wei Feng. [Dynamic Spatial-Temporal Aggregation for Skeleton-Aware Sign Language Recognition](https://arxiv.org/pdf/2403.12519.pdf). **<i>COLING 2024</i>**. [[code](https://github.com/hulianyuyy/DSTA-SLR)]. 

- **Lianyu Hu**, Liqing Gao, Zekang Liu, Chi-Man Pun, Wei Feng. [COMMA: Co-Articulated Multi-Modal Learning](https://arxiv.org/pdf/2401.00268.pdf). **<i>AAAI 2024</i>**. [[code](https://github.com/hulianyuyy/COMMA)].

- **Lianyu Hu**, Liqing Gao, Zekang Liu, Wei Feng. [Scalable Frame Resolution for Efficient Continuous Sign Language Recognition](https://www.sciencedirect.com/science/article/pii/S0031320323006015). **<i>Pattern Recognition (PR), 2024</i>**.

- **Lianyu Hu**, Liqing Gao, Zekang Liu, Chi-Man Pun, Wei Feng. [AdaBrowse: Adaptive Video Browser for Efficient Continuous Sign Language Recognition](https://arxiv.org/pdf/2308.08327.pdf). **<i>ACMMM 2023 (Oral)</i>**. [[code](https://github.com/hulianyuyy/AdaBrowse)].

- **Lianyu Hu**, Shenglan Liu, Wei Feng. [Skeleton-Based Action Recognition with Local Dynamic Spatial-Temporal Aggregation](https://www.sciencedirect.com/science/article/abs/pii/S0957417423011855). **<i>Expert Systems with Applications (ESWA), 2023</i>**. [[code](https://github.com/hulianyuyy/STGAT)]. (Previous name: Spatial Temporal Graph Attention Network for Skeleton-Based Action Recognition)

- **Lianyu Hu**, Liqing Gao, Zekang Liu, Wei Feng. [Continuous Sign Language Recognition with Correlation Network](https://arxiv.org/pdf/2303.03202.pdf). **<i>CVPR 2023</i>**. [[code](https://github.com/hulianyuyy/CorrNet)].

- **Lianyu Hu**, Liqing Gao, Zekang Liu, Wei Feng.  [Self-Emphasizing Network for Continuous Sign Language Recognition](https://arxiv.org/pdf/2211.17081.pdf). **<i>AAAI 2023 (Oral)</i>**. [[code](https://github.com/hulianyuyy/SEN_CSLR)].

- **Lianyu Hu**, Liqing Gao, Zekang Liu, Wei Feng. [Temporal Lift Pooling for Continuous Sign Language Recognition](https://arxiv.org/abs/2207.08734). **<i>ECCV 2022</i>**. [[code](https://github.com/hulianyuyy/Temporal-Lift-Pooling)].

- **Lianyu Hu**, Liqing Gao, Zekang Liu, Wei Feng. [HFNet: A Novel Model for Human Focused Sports Action Recognition](https://dl.acm.org/doi/pdf/10.1145/3422844.3423052). **<i>ACMMM 2020 Workshop</i>**.

# 🎖 Honors and Awards
- 2025.06, Outstanding Graduate
- 2024.12, 优秀学生标兵（ten per year）
- 2024.10, National Scholarship
- 2023.10, National Scholarship

# 📖 Educations
- *2021-2025*, PhD in Computer Science and Technology, Tianjin Univerisity
- *2018-2021*, MEng in Computer Science and Technology, Dalian University of Technology
- *2014-2018*, BSc in Electronics and Information Engineering, Dalian University of Technology




<!--
## 🖊️ Selected Publications ($\dagger$ denotes Corresponding Author)
## 📖 Technical Report
- [CorrNet+: Sign Language Recognition and Translation via Spatial-Temporal Correlation](https://arxiv.org/pdf/2404.11111.pdf), **Lianyu Hu**, Wei Feng, Liqing Gao, Zekang Liu, Liang Wan. 2024.04. [[code](https://github.com/hulianyuyy/CorrNet_Plus)].
  
- [Improving Continuous Sign Language Recognition with Adapted Image Models](https://arxiv.org/pdf/2404.08226.pdf), **Lianyu Hu**, Tongkai Shi, Liqing Gao, Zekang Liu, Wei Feng. 2024.04. [[code](https://github.com/hulianyuyy/AdaptSign)].
## 📖 PrePrint

- [TennisExpert: Towards Expert-Level Analytical Sports Video Understanding](https://arxiv.org/abs/2603.13397), Zhaoyu Liu, Xi Weng, **Lianyu Hu<sup>$\dagger$</sup>**, Zhe Hou, Kan Jiang, Jin Song Dong, Yang Liu. [[code](https://github.com/LZYAndy/TennisExpert)].
  
- [HiMemVLN: Enhancing Reliability of Open-Source Zero-Shot Vision-and-Language Navigation with Hierarchical Memory System](https://arxiv.org/abs/2603.14807), Kailin Lyu, Kangyi Wu, Pengna Li, Xiuyu Hu, Qingyi Si, Cui Miao, Ning Yang, Zihang Wang, Long Xiao, **Lianyu Hu<sup>$\dagger$</sup>**, Jingyuan Sun<sup>$\dagger$</sup>, Ce Hao. [[code](https://github.com/lvkailin0118/HiMemVLN)].
  
- [LightVLM: Acceleraing Large Multimodal Models with Pyramid Token Merging and KV Cache Compression](https://arxiv.org/pdf/2509.00419), **Lianyu Hu**, Fanhua Shang, Liang Wan, Wei Feng. 2025.09. 

## Accepted Publications
- [iLLaVA: An Image is Worth Fewer Than 1/3 Input Tokens in Large Multimodal Models](https://arxiv.org/pdf/2412.06263), **Lianyu Hu**, Liqing Gao, Fanhua Shang, Liang Wan, Wei Feng. **<i>ICLR2026</i>**. [[code](https://github.com/hulianyuyy/iLLaVA)]. (To be modified)
  
- [GReg: Geometry-Aware Region Refinement for Sign Language Video Generation](https://openaccess.thecvf.com/content/ICCV2025/papers/Shi_GReg_Geometry-Aware_Region_Refinement_for_Sign_Language_Video_Generation_ICCV_2025_paper.pdf). Tongkai Shi, **Lianyu Hu<sup>$\dagger$</sup>**, Fanhua Shang, Liqing Gao, Wei Feng. **<i>ICCV 2025</i>**.

- [Deep Correlated Prompting for Visual Recognition with Missing Modalities](https://arxiv.org/abs/2410.06558). **Lianyu Hu**, Tongkai Shi, Wei Feng, Fanhua Shang, Liang Wan. **<i>NeurIPS 2024</i>**. [[code](https://github.com/hulianyuyy/Deep_Correlated_Prompting)].
  
- [Pose-Guided Fine-Grained Sign Language Video Generation](https://arxiv.org/abs/2409.16709). Tongkai Shi, **Lianyu Hu**, Fanhua Shang, Jichao Feng, Peidong Liu, Wei Feng. **<i>ECCV 2024</i>**. [[code](https://github.com/shitongkai/PGMM)].
  
- [Spatial Temporal Aggregation for Efficient Continuous Sign Language Recognition](https://ieeexplore.ieee.org/document/10488467). **Lianyu Hu**, Liqing Gao, Zekang Liu, Wei Feng. **<i>IEEE Transactions on Emerging Topics in Computational Intelligence</i>**.

- [Dynamic Spatial-Temporal Aggregation for Skeleton-Aware Sign Language Recognition](https://arxiv.org/pdf/2403.12519.pdf). **Lianyu Hu**, Liqing Gao, Zekang Liu, Wei Feng. **<i>COLING 2024</i>**. [[code](https://github.com/hulianyuyy/DSTA-SLR)]. 

- [COMMA: Co-Articulated Multi-Modal Learning](https://arxiv.org/pdf/2401.00268.pdf). **Lianyu Hu**, Liqing Gao, Zekang Liu, Chi-Man Pun, Wei Feng. **<i>AAAI 2024</i>**. [[code](https://github.com/hulianyuyy/COMMA)].

- [Scalable Frame Resolution for Efficient Continuous Sign Language Recognition](https://www.sciencedirect.com/science/article/pii/S0031320323006015). **Lianyu Hu**, Liqing Gao, Zekang Liu, Wei Feng. **<i>Pattern Recognition</i>**.

- [AdaBrowse: Adaptive Video Browser for Efficient Continuous Sign Language Recognition](https://arxiv.org/pdf/2308.08327.pdf). **Lianyu Hu**, Liqing Gao, Zekang Liu, Chi-Man Pun, Wei Feng. **<i>ACMMM 2023 (Oral)</i>**. [[code](https://github.com/hulianyuyy/AdaBrowse)].

- [Skeleton-Based Action Recognition with Local Dynamic Spatial-Temporal Aggregation](https://www.sciencedirect.com/science/article/abs/pii/S0957417423011855). **Lianyu Hu**, Shenglan Liu, Wei Feng. **<i>Expert Systems with Applications</i>**. [[code](https://github.com/hulianyuyy/STGAT)]. (Previous name: Spatial Temporal Graph Attention Network for Skeleton-Based Action Recognition)

- [Continuous Sign Language Recognition with Correlation Network](https://arxiv.org/pdf/2303.03202.pdf). **Lianyu Hu**, Liqing Gao, Zekang Liu, Wei Feng. **<i>CVPR 2023</i>**. [[code](https://github.com/hulianyuyy/CorrNet)].

- [Self-Emphasizing Network for Continuous Sign Language Recognition](https://arxiv.org/pdf/2211.17081.pdf). **Lianyu Hu**, Liqing Gao, Zekang Liu, Wei Feng. **<i>AAAI 2023 (Oral)</i>**. [[code](https://github.com/hulianyuyy/SEN_CSLR)].

- [Temporal Lift Pooling for Continuous Sign Language Recognition](https://arxiv.org/abs/2207.08734).**Lianyu Hu**, Liqing Gao, Zekang Liu, Wei Feng. **<i>ECCV 2022</i>**. [[code](https://github.com/hulianyuyy/Temporal-Lift-Pooling)].

- [HFNet: A Novel Model for Human Focused Sports Action Recognition](https://dl.acm.org/doi/pdf/10.1145/3422844.3423052).**Lianyu Hu**, Liqing Gao, Zekang Liu, Wei Feng. **<i>ACMMM 2020 Workshop</i>**.
-->








<!--

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CCOLING 2024</div><img src='images/500x300.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Dynamic Spatial-Temporal Aggregation for Skeleton-Aware Sign Language Recognition](https://arxiv.org/pdf/2403.12519.pdf)
[<img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" />](https://github.com/hulianyuyy/DSTA-SLR)

**Lianyu Hu**, Liqing Gao, Zekang Liu, Wei Feng
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2024</div><img src='images/500x300.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[COMMA: Co-Articulated Multi-Modal Learning](https://arxiv.org/pdf/2401.00268.pdf)
[<img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" />](https://github.com/hulianyuyy/COMMA)

**Lianyu Hu**, Liqing Gao, Zekang Liu, Chi-Man Pun, Wei Feng

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Pattern Recognition</div><img src='images/500x300.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Scalable Frame Resolution for Efficient Continuous Sign Language Recognition](https://www.sciencedirect.com/science/article/pii/S0031320323006015)

**Lianyu Hu**, Liqing Gao, Zekang Liu, Wei Feng
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ACMMM 2023 (Oral)</div><img src='images/500x300.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[AdaBrowse: Adaptive Video Browser for Efficient Continuous Sign Language Recognition](https://arxiv.org/pdf/2308.08327.pdf)
[<img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" />](https://github.com/hulianyuyy/AdaBrowse)

**Lianyu Hu**, Liqing Gao, Zekang Liu, Chi-Man Pun, Wei Feng

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Expert Systems with Applications</div><img src='images/500x300.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Skeleton-Based Action Recognition with Local Dynamic Spatial-Temporal Aggregation](https://www.sciencedirect.com/science/article/abs/pii/S0957417423011855)
[<img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" />](https://github.com/hulianyuyy/STGAT)

**Lianyu Hu**, Shenglan Liu, Wei Feng
- Previous name: Spatial Temporal Graph Attention Network for Skeleton-Based Action Recognition

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2023</div><img src='images/500x300.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Continuous Sign Language Recognition with Correlation Network](https://arxiv.org/pdf/2303.03202.pdf)
[<img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" />](https://github.com/hulianyuyy/CorrNet)

**Lianyu Hu**, Liqing Gao, Zekang Liu, Wei Feng

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2023 (Oral)</div><img src='images/500x300.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Self-Emphasizing Network for Continuous Sign Language Recognition](https://arxiv.org/pdf/2211.17081.pdf)
[<img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" />](https://github.com/hulianyuyy/SEN_CSLR)

**Lianyu Hu**, Liqing Gao, Zekang Liu, Wei Feng

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ECCV 2022</div><img src='images/500x300.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Temporal Lift Pooling for Continuous Sign Language Recognition](https://arxiv.org/abs/2207.08734)
[<img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" />](https://github.com/hulianyuyy/Temporal-Lift-Pooling)

**Lianyu Hu**, Liqing Gao, Zekang Liu, Wei Feng

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ACMMM 2020 Workshop</div><img src='images/500x300.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[HFNet: A Novel Model for Human Focused Sports Action Recognition](https://dl.acm.org/doi/pdf/10.1145/3422844.3423052)

**Lianyu Hu**, Liqing Gao, Zekang Liu, Wei Feng
</div>
</div>

-->


