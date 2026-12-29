---
layout: page
profile: true
description: Zhuoyu Wu — PhD student at Monash University researching efficient AI, hardware/software co-design, and medical vision.
---
# Zhuoyu Wu

<p class="profile-kicker">Reagan · 吴卓宇   /   PhD Student, Monash University</p>

<!-- <img src="https://github.com/ReaganWu/ReaganWu.github.io/blob/ReaganWu_HP/Image_3.jpg" class="floatpic" width="360" height="480"> -->

<img src="/Image_3.jpg" class="floatpic" width="355" height="360" alt="Portrait of Zhuoyu Wu">

<p class="research-statement">Efficient intelligence, from algorithms to hardware — and onto the device.</p>

I am a PhD student in the **CyPhi AI Lab at the Monash University**, supervised by **[Prof. Raphael Phan](https://www.monash.edu.my/it/staff/academic/prof-raphael-phan)**, and funded by Graduate Research Excellent Scholarship. Currently, I am also a visiting PhD student at **Peking University** under the guidance of **[Prof. Daquan Zhou](https://scholar.google.com/citations?user=DdCAbWwAAAAJ&hl=en)**.

Prior to Monash, I have worked on Efficient AI algorithm design as well as the SW/HW co-design under the guidance of **[Assoc. Prof. Dr. Zheng Wang](https://scholar.google.com/citations?user=j-zijKAAAAAJ&hl=en)** (now a Tenured Associate Professor at the [School of Integrated Circuits, Nanjing University](https://ic.nju.edu.cn/f1/ef/c56672a848367/page.htm)) and **[Dr. Wenqi Fang](https://scholar.google.com/citations?user=lqtpolwAAAAJ&hl=en)** at Shenzhen Institutes of Advanced Technology, Chinese Academy of Sciences([SIAT, CAS](https://www.siat.ac.cn/)). I had a wonderful time there, collaborating with a group of talented individuals to deliver several key projects.

I care about making research reproducible and practical to deploy. I open-source models and deployment pipelines wherever I can — DepthPolyp and RT-Focuser run in real time on mobile devices, and DepthPolyp ships with an [open-source iPhone demo](https://github.com/ReaganWu/DepthPolyp). As a member of [IAPR Technical Committee 22 on Reproducible Research in Pattern Recognition (TC22)](https://iapr-tc22.org/index.html), I welcome exchanges with researchers who share these interests and encourage interested colleagues to explore TC22’s activities.

If you are interested in any aspect of me, I am always open to discussions and academic collaborations. Feel free to reach out to me at — **zhuoyu.wu [at] monash.edu**

<ul class="affiliations" aria-label="Academic affiliations">
  <li>
    <a class="affiliation-logo" href="https://www.monash.edu.my/" aria-label="Monash University official website"><img src="/images/homepage/monash.svg" width="147" height="43" alt="Monash University logo"></a>
    <strong>Monash University</strong>
    <span>Current · PhD student</span>
  </li>
  <li>
    <a class="affiliation-logo" href="https://www.siat.ac.cn/" aria-label="SIAT, Chinese Academy of Sciences official website"><img src="/images/homepage/siat.png" width="330" height="329" alt="SIAT, Chinese Academy of Sciences logo"></a>
    <strong>SIAT, CAS</strong>
    <span>Previous · Research collaboration</span>
  </li>
  <li>
    <a class="affiliation-logo" href="https://www.pku.edu.cn/" aria-label="Peking University official website"><img src="/images/homepage/pku.png" width="360" height="360" alt="Peking University logo"></a>
    <strong>Peking University</strong>
    <span>Current · Visiting PhD student</span>
  </li>
</ul>

---

<nav class="section-nav" aria-label="On this page"><a href="#research-interests">Research</a><a href="#news-and-updates">News</a><a href="/publications/">Publications</a><a href="#academic-service">Service</a><a href="#selected-projects">Projects</a></nav>

## Research Interests

Three questions run through my work:

- **How small can a medical vision model get and still be trusted?** Lightweight segmentation and medical VQA built for real clinical hardware — [DepthPolyp](https://arxiv.org/abs/2605.16519), [Edge-Segstar](https://www.sciencedirect.com/science/article/pii/S1746809426013054), [TernScope](https://arxiv.org/abs/2610.29617), [RoiMAM](https://arxiv.org/abs/2605.15561).
- **What should hardware look like for emerging AI operators?** Accelerators for workloads that general-purpose hardware handles poorly — [PR-KAN](https://ieeexplore.ieee.org/document/11043217) (the first FPGA accelerator for KANs), [FLICKER](https://arxiv.org/abs/2603.01158) (3D Gaussian Splatting), [TMU](https://ieeexplore.ieee.org/document/11224010/), [AttenPU](https://dl.acm.org/doi/10.1145/3716368.3735201).
- **How do we make multimodal and embodied agents efficient?** Ultra-low-bit quantization and action understanding for agents — [AGQ](https://arxiv.org/abs/2610.33074) (vision-language-action), [GUI-Narrator](https://dl.acm.org/doi/10.1145/3746027.3755150).

---

## News and Updates

A compact research log: ⚙️ **efficient AI / hardware**, 🖥️ **GUI agents**, and 🎓 **personal milestones**.

<div class="news-panel" role="region" aria-label="News and updates" tabindex="0" markdown="1">

### 2026

- ⚙️ **Dec 2026**: **TouchOrPose**, our benchmark that tests whether vision-to-touch models see force or only hand pose, is now on arXiv, with code and a live demo. [[Paper](https://arxiv.org/abs/2612.44071)] [[Code](https://github.com/ReaganWu/TouchOrPose)] [[Project](https://reaganwu.github.io/TouchOrPose/)] [[Demo](https://huggingface.co/spaces/ReaganWZY/TouchOrPose-demo)]
- ⚙️ **Dec 2026**: **ESPA**, our on-device AI assistant that runs trillion-parameter LLMs locally on laptops and phones, is now open source. [[Paper](https://arxiv.org/abs/2612.29160)] [[Code](https://github.com/DAGroup-PKU/ESPA)] [[Project](https://dagroup-pku.github.io/ESPAxLUMI.github.io/)]
- ⚙️ **Oct 2026**: **TernScope: Model-Hardware Co-Design for Efficient Ternary Endoscopic Segmentation** is now available on arXiv, featuring W2A8 ternary quantization and an **88.46% reduction in compute-array area**. [[Preprint](https://arxiv.org/abs/2610.29617)] [[Code](https://github.com/ReaganWu/TernScope)]
- ⚙️ **Oct 2026**: **AGQ: Action-Guided Ultra-Low-Bit Quantization for Vision-Language-Action Models** is now available on arXiv, achieving **92.7% LIBERO success at W3** and up to **6.10× model compression**. [[Preprint](https://arxiv.org/abs/2610.33074)] [[Code](https://github.com/Qiuxu00/AGQ)]
- ⚙️ **Oct 2026**: Our paper, “**VAULT: A Secure FPGA Inference Accelerator for RRAM-Inspired Biomedical Edge Intelligence**,” has been accepted for an oral presentation at the IEEE International Conference on Microelectronics (**ICM 2026**). VAULT explores an RRAM-inspired approach to enhancing the security of FPGA-based biomedical image segmentation at the edge.
- ⚙️ **Aug 2026**: Two papers were accepted by **BMVC 2026**: **LiteUAV-DETR**, which studies scale-aware feature routing for real-time UAV detection, and **Motion-Equivariant Pseudo-Video Augmentation**, which targets video-style generalization from a single static polyp dataset. [[LiteUAV-DETR](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=iAdEypoAAAAJ&sortby=pubdate&citation_for_view=iAdEypoAAAAJ:4DMP91E08xMC)] [[Pseudo-Video Augmentation](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=iAdEypoAAAAJ&sortby=pubdate&citation_for_view=iAdEypoAAAAJ:aqlVkmm33-oC)]
- 🏅 **Aug 2026**: **DepthPolyp** received the **ICPR 2026 Reproducible Research in Pattern Recognition (RRPR) Badge**, following a separate positive peer-review evaluation of its reproducibility, transparency, code, and data availability. [[Badge Criteria](https://icpr2026.org/rrprBadges.html)] [[Paper](https://arxiv.org/abs/2605.16519)] [[Code](https://github.com/ReaganWu/DepthPolyp)]
- 🎓 **Aug 2026**: I was selected as a recipient of the **IEEE Computer Society WEIGD Student Support Fund**, as one of 502 selected applicants. [[Award](https://www.computer.org/volunteering/awards/scholarships/weigd-student-fund)]
- ⚙️ **Aug 2026**: **Lightweight Polyp Segmentation via a Gain-Aware Prediction-Space Recursive Controller** was accepted by **ICONIP 2026** as a **Poster** paper. The work introduces a compact, host-portable controller that recursively refines backbone logits with minimal deployment overhead. [[Preprint](https://arxiv.org/abs/2607.03062)] [[Code](https://github.com/tyui99/Gain-Aware-Prediction-Space-Recursive-Controller)]
- ⚙️ **Aug 2026**: **RoiMAM** was accepted by **APSIPA ASC 2026**. This work proposes a region-of-interest medical attention mechanism for efficient vision-language understanding, enabling compact yet effective medical visual question answering. [[Preprint](https://arxiv.org/abs/2605.15561)]
- ⚙️ **Aug 2026**: **RIGS-Refiner** was accepted by **APSIPA ASC 2026**. This work introduces a lightweight prediction-space refinement framework for robust colonoscopy polyp segmentation, improving segmentation quality with minimal computational overhead. [[Preprint](https://arxiv.org/abs/2607.03058)] [[Code](https://github.com/tyui99/RIGS-Refiner)]
- ⚙️ **Jul 2026**: **DepthPolyp in Practice** was accepted by the **Sixth Workshop on Reproducible Research in Pattern Recognition (RRPR 2026)**. This companion work expands the technical and reproducibility details of DepthPolyp and delivers a real-time iPhone inference and deployment framework. [[Program](https://tc22-team.github.io/rrpr2026/assets/files/draftProgramRRPR2026.pdf)]
- ⚙️ **Jun 2026**: **Edge-Segstar** was accepted by **Biomedical Signal Processing and Control (BSPC, Q1)**. This work explores bidirectional self-distillation to improve efficient medical segmentation models, aiming to better balance the trilemma among model size, accuracy, and inference speed. [[Paper](https://www.sciencedirect.com/science/article/pii/S1746809426013054?via%3Dihub)]
- ⚙️ **Apr 2026**: **DepthPolyp** was accepted by **ICPR 2026**. A pseudo-depth guided lightweight segmentation model for real-time colonoscopy, achieving **3.57M parameters**, **0.86 GMACs**, and over **180 FPS** on mobile devices. [[Paper](https://arxiv.org/abs/2605.16519)] [[Code](https://github.com/ReaganWu/DepthPolyp)] [[HF Model](https://huggingface.co/ReaganWZY/DepthPolyp)] [[HF Demo](https://huggingface.co/spaces/ReaganWZY/DepthPolyp-demo)]
- **⚙️ Jan 2026**: **EndoCaver** was accepted by **ICASSP 2026**. This work improves segmentation under fog, blur, and glare by connecting image restoration with the visual attention used for segmentation. [[Preprint](https://arxiv.org/abs/2601.22537)]

### 2025

- ⚙️ **Nov 2025**: **FLICKER** was accepted by **DATE 2026**. We reveal fine-grained sparsity in 3D Gaussian Splatting and design a contribution-aware reconfigurable accelerator for real-time 3DGS. [[Preprint](https://arxiv.org/abs/2603.01158)]
- ⚙️ **Oct 2025**: **TMU** was accepted by **IEEE TVLSI**. This work builds near-memory tensor manipulation capability for data-move-intensive, compute-light operators. [[Paper](https://ieeexplore.ieee.org/document/11224010/)]
- ⚙️ **Sep 2025**: **RT-Focuser** was accepted by **ICTA 2025** as an **Oral** paper. A lightweight real-time deblurring model for edge-side vision, exceeding **140 FPS** on mobile devices. [[Paper](https://arxiv.org/abs/2512.21975)] [[Code](https://github.com/ReaganWu/RT-Focuser)]
- 🎓 **Aug 2025**: I began my PhD journey at **Monash University**.
- 🖥️ **Jul 2025**: **GUI-Narrator** was accepted by **ACM MM 2025**. This work studies how to detect and caption computer GUI actions for multimodal agents. [[Paper](https://dl.acm.org/doi/10.1145/3746027.3755150)]
- ⚙️ **Apr 2025**: **AttenPU** was accepted by **GLSVLSI 2025**. An area-efficient attention processor with reconfigurable FP8 precision and bidirectional dataflow. [[Paper](https://dl.acm.org/doi/10.1145/3716368.3735201)]
- ⚙️ **Jan 2025**: **PR-KAN** was accepted by **ISCAS 2025** as an **Oral** paper. To the best of our knowledge, this is the first FPGA accelerator dedicated to **Kolmogorov-Arnold Networks (KANs)**. [[Paper](https://ieeexplore.ieee.org/document/11043217)]

### Earlier

- ⚙️ **Sep 2024**: **Fourier-LSTM** was accepted by **ICTA 2024**. We embed Fourier transforms into LSTM to improve DNA sequencing accuracy on portable devices. [[Paper](https://epapers2.org/icta2024/ESR/paper_details.php?paper_id=7110)]
- 🖥️ **May 2024**: **GUI Action Narrator** was publicly released. This work uses VLMs and pre-grounding to support GUI action understanding across platforms and applications. [[Paper](https://arxiv.org/abs/2406.13719)] [[Code](https://github.com/showlab/GUI-Narrator)]
- ⚙️ **Apr 2024**: **Harmonizing U-Nets** was accepted by ***Computers in Biology and Medicine*** (Q1, IF=7.7). A cascaded design with adaptive attention fusion for efficient low-quality OCT fluid segmentation. [[Paper](https://pubmed.ncbi.nlm.nih.gov/39368312/)]
- ⚙️ **Apr 2023**: **COMPACT** was presented at **DATE 2023**, focusing on precision-adjustable nonlinear activation acceleration. [[Paper](https://ieeexplore.ieee.org/document/10137019/)]

</div>

---

## Academic Service

### Technical Committee Member
IAPR TC22 · Reproducible Research in Pattern Recognition


### Reviewing & Programme Committees

- Journal:

  - Information Sciences (Q1) -- Reviewer
  - Biomedical Signal Processing and Control (Q1) -- Reviewer
  - MEDICAL & BIOLOGICAL ENGINEERING & COMPUTING (Q2) -- Reviewer
  - Frontiers in Digital Health (Q1) -- Reviewer
  - Frontiers in Cell and Developmental Biology (Q1) -- Reviewer
  - Applied Computational Intelligence and Soft Computing -- Reviewer
- Conference:

  - CVPR 2027 -- Reviewer
  - ISCAS 2027 -- Reviewer
  - ICASSP 2027 -- Reviewer
  - BMVC 2026 -- Reviewer
  - RRPR 2026 --Programme Committee
  - IJCNN 2027 -- Reviewer
  - ACMMM Dataset Track 2026 -- Programme Committee Member
  - ACMMM 2026 -- Reviewer
  - MICCAI 2026 -- Reviewer
  - WCCI 2026 -- Reviewer
  - ICASSP 2026 -- Reviewer
  - BMVC 2025 -- Reviewer
  - IJCNN 2025 -- Reviewer

---

## Selected Projects

Open-source projects in efficient models, practical deployment, and multimodal understanding — each with code you can run.

<div class="project-grid">
  <section class="project-card" aria-labelledby="project-ternscope">
    <a class="project-visual" href="/images/homepage/ternscope.png" aria-label="View TernScope architecture figure"><img src="/images/homepage/ternscope.png" width="2699" height="1290" alt="TernScope architecture showing SplitLK, branch reparameterization and ternary large kernels" loading="lazy"></a>
    <p class="project-caption">Architecture figure from the project repository</p>
    <p class="project-category">Model–hardware co-design</p>
    <h3 id="project-ternscope"><a href="https://github.com/ReaganWu/TernScope">TernScope</a></h3>
    <p>A ternary endoscopic segmentation model co-designed with an accelerator, connecting low-bit inference with efficient hardware.</p>
    <div class="project-links"><a href="https://github.com/ReaganWu/TernScope" aria-label="TernScope on GitHub">GitHub ↗</a><a class="project-paper" href="https://arxiv.org/abs/2610.29617" aria-label="TernScope paper">Paper ↗</a></div>
  </section>
  <section class="project-card" aria-labelledby="project-depthpolyp">
    <a class="project-visual" href="/images/homepage/depthpolyp.png" aria-label="View DepthPolyp demo still"><img src="/images/homepage/depthpolyp.png" width="672" height="224" alt="DepthPolyp demo showing a colonoscopy frame, segmentation overlay and pseudo-depth prediction" loading="lazy"></a>
    <p class="project-caption">Still from the repository segmentation demo</p>
    <p class="project-category">Medical vision & deployment</p>
    <h3 id="project-depthpolyp"><a href="https://github.com/ReaganWu/DepthPolyp">DepthPolyp</a></h3>
    <p>Lightweight colonoscopy segmentation with pseudo-depth guidance, including ONNX inference and an open-source iPhone Core ML demo.</p>
    <div class="project-links"><a href="https://huggingface.co/spaces/ReaganWZY/DepthPolyp-demo" aria-label="Try the DepthPolyp demo on Hugging Face">Try demo ↗</a><a href="https://github.com/ReaganWu/DepthPolyp" aria-label="DepthPolyp on GitHub">GitHub ↗</a><a class="project-paper" href="https://arxiv.org/abs/2605.16519" aria-label="DepthPolyp paper">Paper ↗</a></div>
  </section>
  <section class="project-card" aria-labelledby="project-rt-focuser">
    <a class="project-visual" href="/images/homepage/rt-focuser.png" aria-label="View RT-Focuser comparison still"><img src="/images/homepage/rt-focuser.png" width="1280" height="420" alt="RT-Focuser comparison showing blurry input alongside restored output" loading="lazy"></a>
    <p class="project-caption">Still from the repository deblurring demo</p>
    <p class="project-category">Real-time edge vision</p>
    <h3 id="project-rt-focuser"><a href="https://github.com/ReaganWu/RT-Focuser">RT-Focuser</a></h3>
    <p>A lightweight image deblurring model for real-time edge deployment, with training, inference, and mobile deployment resources.</p>
    <div class="project-links"><a href="https://github.com/ReaganWu/RT-Focuser" aria-label="RT-Focuser on GitHub">GitHub ↗</a><a class="project-paper" href="https://arxiv.org/abs/2512.21975" aria-label="RT-Focuser paper">Paper ↗</a></div>
  </section>
  <section class="project-card" aria-labelledby="project-gui-narrator">
    <a class="project-visual" href="/images/homepage/gui-narrator.png" aria-label="View GUI-Narrator pipeline figure"><img src="/images/homepage/gui-narrator.png" width="1167" height="1080" alt="GUI-Narrator pipeline with sampled GUI screenshots, visual prompts and action narration" loading="lazy"></a>
    <p class="project-caption">Pipeline figure from the project repository</p>
    <p class="project-category">Multimodal GUI understanding</p>
    <h3 id="project-gui-narrator"><a href="https://github.com/showlab/GUI-Narrator">GUI-Narrator</a></h3>
    <p>A GUI action captioning framework and the Act2Cap dataset, using cursor detection and keyframe extraction to interpret on-screen actions.</p>
    <div class="project-links"><a href="https://github.com/showlab/GUI-Narrator" aria-label="GUI-Narrator on GitHub">GitHub ↗</a><a class="project-paper" href="https://arxiv.org/abs/2406.13719" aria-label="GUI-Narrator paper">Paper ↗</a></div>
  </section>
</div>

---

<p class="personal-note">Away from research, I spend time on music, reading, and basketball. A line I keep coming back to: <em>“Do not go gentle into that good night.”</em> — Dylan Thomas</p>

<!--
<blockquote class="twitter-tweet"><p lang="en" dir="ltr">Thrilled to be an AAAI-UC Scholar at <a href="https://twitter.com/hashtag/AAAI24?src=hash&ref_src=twsrc%5Etfw">#AAAI24</a>, thanks to <a href="https://twitter.com/hashtag/AAAI?src=hash&ref_src=twsrc%5Etfw">#AAAI</a> & <a href="https://twitter.com/hashtag/GoogleExploreCSR?src=hash&ref_src=twsrc%5Etfw">#GoogleExploreCSR</a> for the sponsorship. Grateful for the knowledge gained and new friendships formed.<br><br>Wonderful trip in Vancouver. Looking forward to staying connected with all.<a href="https://twitter.com/hashtag/AAAI24?src=hash&ref_src=twsrc%5Etfw">#AAAI24</a> <a href="https://twitter.com/hashtag/Vancouver?src=hash&ref_src=twsrc%5Etfw">#Vancouver</a> <a href="https://twitter.com/hashtag/GoogleExploreCSR?src=hash&ref_src=twsrc%5Etfw">#GoogleExploreCSR</a> <a href="https://t.co/wUQUp8XlSM">pic.twitter.com/wUQUp8XlSM</a></p>— Hanlin CAI (seeking a PhD position 2025) (@lancecai2002) <a href="https://twitter.com/lancecai2002/status/1762210025173344260?ref_src=twsrc%5Etfw">February 26, 2024</a></blockquote> <script async src="https://platform.twitter.com/widgets.js" charset="utf-8"></script>
 -->

<!-- Statable visitor map -->

<div style="width:100%; max-width:640px; margin:0 auto;">
  <script src="https://statable.com/js/L8v1DAFFe4/t/mw.js" data-id="3264222" data-period="90d" data-theme="light" data-primary-color="#0099FF" data-ocean-color="#3B9CF61A" data-display-mode="cities"></script>
</div>
