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

# 👋 Welcome
I am a third-year PhD student at the University of Science and Technology Beijing advised by <a href="https://scholar.google.com/citations?user=32hwVLEAAAAJ&hl=zh-CN">Prof. Huimin Ma</a>.

My research focuses on 3D Reconstruction (Multi-View Stereo, Gaussian Splatting) and World Model.

Feel free to contact me via Email if you are interested in discussing or collaborating with me.

# 🔥 News
- *2026.10*: &nbsp;🎉🎉 I received the National Scholarship for Doctoral Students.
- *2026.09*: &nbsp;🎉🎉 BridgeMVS has been accepted by NeurIPS 2026.
- *2025.09*: &nbsp;🎉🎉 MVSMamba has been accepted by NeurIPS 2025.
- *2025.09*: &nbsp;🎉🎉 DI-MVS++ has been accepted by Pattern Recognition.
- *2025.06*: &nbsp;🎉🎉 MonoMVSNet has been accepted by ICCV 2025.
- *2024.12*: &nbsp;🎉🎉 RRT-MVS has been accepted by AAAI 2025.

# 📝 Publications 

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2026</div><img src='images/bridgemvs.png' alt="BridgeMVS architecture" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[BridgeMVS: Bridging Multi-View Stereo and Monodepth via Bidirectional Dynamic Fusion](https://openreview.net/pdf?id=Z1iGG61Tr4)

**Jianfei Jiang**\*, Haochen Yu\*, Qiankun Liu, Rui Yang, Hongyuan Liu, Xianglong Meng, Jiansheng Chen, Huimin Ma

\* Equal contribution.

[**arXiv**](https://arxiv.org/abs/2611.30787) / [**Github**](https://github.com/JianfeiJ/BridgeMVS)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2025</div><img src='images/mvsmamba.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[MVSMamba: Multi-View Stereo with State Space Model](https://openreview.net/pdf?id=DLVn11YIHx)

**Jianfei Jiang**, Qiankun Liu, Hongyuan Liu, Haochen Yu, Liyong Wang, Jiansheng Chen, Huimin Ma

[**Arxiv**](https://arxiv.org/abs/2511.01315) / [**Github**](https://github.com/JianfeiJ/MVSMamba)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICCV 2025</div><img src='images/monomvsnet.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[MonoMVSNet: Monocular Priors Guided Multi-View Stereo Network](https://openaccess.thecvf.com/content/ICCV2025/html/Jiang_MonoMVSNet_Monocular_Priors_Guided_Multi-View_Stereo_Network_ICCV_2025_paper.html)

**Jianfei Jiang**, Qiankun Liu, Haochen Yu, Hongyuan Liu, Liyong Wang, Jiansheng Chen, Huimin Ma

[**Arxiv**](https://arxiv.org/abs/2507.11333) / [**Github**](https://github.com/JianfeiJ/MonoMVSNet)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2025</div><img src='images/rrtmvs.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[RRT-MVS: Recurrent Regularization Transformer for Multi-View Stereo](https://ojs.aaai.org/index.php/AAAI/article/view/32418)

**Jianfei Jiang**, Liyong Wang, Haochen Yu, Tianyu Hu, Jiansheng Chen, Huimin Ma


[**Paper**](https://ojs.aaai.org/index.php/AAAI/article/download/32418/34573) / [**Github**](https://github.com/JianfeiJ/RRT-MVS)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Pattern Recognition</div><img src='images/dimvs.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Efficient Multi-View Stereo with Depth-Aware Iterations and Hybrid Loss Strategy](https://www.sciencedirect.com/science/article/abs/pii/S003132032501163X)

**Jianfei Jiang**, Huimin Ma

[**Paper**](https://www.sciencedirect.com/science/article/pii/S003132032501163X/pdfft?isDTMRedir=true&download=true) / [**Github**](https://github.com/JianfeiJ/DI-MVS)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICASSP 2024</div><img src='images/di-mvs-icassp.png' alt="DI-MVS framework architecture" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[DI-MVS: Learning Efficient Multi-View Stereo With Depth-Aware Iterations](https://ieeexplore.ieee.org/document/10446533)

**Jianfei Jiang**, Mingwei Cao, Jun Yi, Chenglong Li

[**Paper**](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10446533) / [**Github**](https://github.com/JianfeiJ/DI-MVS)

</div>
</div>

# 📝 Preprints

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Arxiv 2025</div><img src='images/xyzcylinder.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[XYZCylinder: Feedforward Reconstruction for Driving Scenes Based on A Unified Cylinder Lifting Method](https://arxiv.org/abs/2510.07856)

Haochen Yu, Qiankun Liu, Hongyuan Liu, **Jianfei Jiang**, Juntao Lyu, Jiansheng Chen, Huimin Ma

[**Project**](https://yuyuyu223.github.io/XYZCYlinder-projectpage/) / [**Github**](https://github.com/yuyuyu223/XYZCylinder) 

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Arxiv 2025</div><img src='images/instdrive.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[InstDrive: Instance-Aware 3D Gaussian Splatting for Driving Scenes](https://arxiv.org/abs/2508.12015)

Hongyuan Liu, Haochen Yu, Bochao Zou, **Jianfei Jiang**, Qiankun Liu, Jiansheng Chen, Huimin Ma

</div>
</div>

# 🎖 Honors and Awards
- Doctoral Student Program of Young S&T Talent Cultivation Project, CAST (中国科协青年科技人才培育工程博士生专项计划)
- National Scholarship for Doctoral Students (博士生国家奖学金)
- **Top Reviewer**, NeurIPS 2026.

# 📖 Educations
- *2024.09 - present*, Ph.D. student in Computer Science and Technology, University of Science and Technology Beijing
- *2021.09 - 2024.06*, M.E. in Artificial Intelligence, Anhui University
- *2017.09 - 2021.06*, B.E. in Network Engineering, Jiangxi Normal University

# 💬 Academic Services
- Conference Reviewer: AAAI 2026, CVPR 2026, ECCV 2026, NeurIPS 2026, AAAI 2027, CVPR 2027, ICML 2027, ACM MM 2027.
- Journal Reviewer: International Journal of Computer Vision (IJCV), IEEE Transactions on Multimedia (TMM).
