---
permalink: /
title: ""
excerpt: ""
description: "Haoran Wang is a final-year Computer Science Ph.D. candidate at Emory University (advised by Kai Shu), researching trustworthy foundation models, large language models, and the factuality, safety, and privacy of AI systems."
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "<https://cdn.jsdelivr.net/gh/>" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "<https://raw.githubusercontent.com/>" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

Haoran Wang is a final-year Ph.D. candidate at Emory University advised by Dr. [Kai Shu](https://www.cs.emory.edu/~kshu5/). He received his M.S. degree in computer science from University of Oregon in 2021 (advised by Dr. [Thien Nguyen](https://ix.cs.uoregon.edu/~thien/)), and his B.S. degree in computer science from Purdue University in 2019 (working with Dr. [Yung-Hsiang Lu](https://yhlu.net/)). He is a recipient of the **2026 IEEE BigData Rising Star Award** and the **2026 Emory Excellence in Research Award**. Previously, he worked as an applied scientist intern at Amazon AGI.

<div class="job-market">
📢 <strong>On the 2026–2027 Job Market.</strong>
I am actively seeking tenure-track Assistant Professor and Research/Applied Scientist positions. I welcome conversations and would greatly appreciate any introductions, collaborations, or opportunities.
</div>

# Research Interests

My research focuses on building **trustworthy foundation models**, with an emphasis on improving **factuality, safety, and privacy through inference-time control**. I develop methods to understand and control model behavior at inference time, including **representation steering** and **decoding methods**, to improve reliability and interpretability without retraining. More broadly, I extend these foundations to high-impact applications, including *automated fact-checking, trustworthy agentic systems, and AI for science*.

<p align="center"><img src="images/research-overview.png" alt="Research overview: Trustworthy Foundation Models" width="60%"></p>

- **Inference-Time Control**: [CIKM 2024](https://dl.acm.org/doi/pdf/10.1145/3627673.3679821), [KDD2026](https://dl.acm.org/doi/epdf/10.1145/3770855.3817665), [COLM 2026](https://arxiv.org/pdf/2604.00209)
- **Trustworthiness Evaluation**: [ICML 2024](https://openreview.net/pdf?id=bWUU0LwwMp), [ICLR2026](https://openreview.net/pdf?id=Fcf5fLmaeG)
- **AI for Social & Scientific Impact**: [WWW 2023](https://dl.acm.org/doi/pdf/10.1145/3543507.3583868), [EMNLP 2023](https://aclanthology.org/2023.findings-emnlp.416.pdf)

<div class="demo-cards">
<div class="demo-card">
  <img class="demo-card__thumb" src="images/steering-demo.png" alt="Screenshot of the demo: model and prompt controls beside a steering-strength slider, the unsteered response and its next-token probability bars" width="220" height="114">
  <div class="demo-card__body">
    <p class="demo-card__title"><a href="https://huggingface.co/spaces/wang2226/steering-showcase">Representation Steering Demo</a></p>
    <span class="demo-card__cta" aria-hidden="true">Open &rarr;</span>
  </div>
</div>
<div class="demo-card">
  <img class="demo-card__thumb" src="images/decoding-demo.png" alt="Screenshot of the demo: diagrams of contrastive, guided and parallel decoding above a model picker" width="220" height="112">
  <div class="demo-card__body">
    <p class="demo-card__title"><a href="https://huggingface.co/spaces/wang2226/beyond-tokens-decoding">Beyond Tokens: Decoding Playground</a></p>
    <span class="demo-card__cta" aria-hidden="true">Open &rarr;</span>
  </div>
</div>
</div>

# News
{: .no-rule}

<div class="news-scroll" role="region" aria-label="News" tabindex="0" markdown="1">

- [2026/12] Invited as PC for KDD 2027.
- [2026/11] Honored to receive the 🏆 **2026 IEEE BigData Rising Star** designation!
- [2026/11] Invited as PC for IJCAI 2027.
- [2026/10] Invited as PC for ICLR 2027.
- [2026/09] One paper accepted by NeurIPS 2026!
- [2026/09] Check out our interactive demos on <a href="https://huggingface.co/spaces/wang2226/steering-showcase">representation steering</a> and <a href="https://huggingface.co/spaces/wang2226/beyond-tokens-decoding">decoding methods</a>!
- [2026/09] Invited as PC for WWW 2027.
- [2026/07] CI-Steering has been accepted by <a href="https://arxiv.org/abs/2604.00209">COLM 2026</a>. See you in San Francisco!
- [2026/06] GCP Credits has been awarded. Thanks Google!
- [2026/05] One paper accepted by <a href="https://arxiv.org/abs/2508.03098">KDD 2026</a>!
- [2026/05] Honored to receive the 🏆 **2026 Excellence in Research Award** from the department!
- [2026/04] Invited to serve as Area Chair for the NeurIPS 2026 Position Track
- [2026/04] Successfully Passed Dissertation Prospectus!
- [2026/02] Our survey on decoding methods in LLMs is accepted at <a href="https://dl.acm.org/doi/pdf/10.1145/3820356.3820357">SIGKDD Explorations</a>!
- [2026/01] TrustGen accepted by ICLR 2026. Congratulations to <a href="https://howiehwong.github.io/">Yue</a>!
- [2026/01] One paper accepted by WWW 2026. Congratulations to <a href="https://xiongxiaoxu.github.io/">Xiongxiao</a>!
- [2025/11] Two papers accepted by AAAI 2026. Congratulations to <a href="https://baixianghuang.github.io/">Baixiang</a> and <a href="https://yueqingliang1.github.io/">Yueqing</a>!
- [2025/10] One paper accepted by IJCNLP-AACL 2025.
- [2025/08] Completed my internship as an Applied Scientist at Amazon AGI!
- [2025/07] Invited to serve as Program Committee member for AAAI 2026.
- [2025/02] Excited to join Amazon AGI as an Applied Scientist Intern for Summer 2025 in Bellevue, WA.
- [2025/01] Invited to serve as Area Chair for the NeurIPS Position Track.
- [2025/01] Research Access Program has been awarded. Thanks OpenAI!
- [2025/01] Fin-Fact has been accepted by <a href="https://arxiv.org/abs/2309.08793">WWW 2025</a>. Congratulations <a href="https://amanrangapur.com/">Aman</a>!
- [2024/12] Invited as PC for ICML 2025 Position Track.
- [2024/11] MMCV has been accepted by <a href="https://arxiv.org/abs/2411.09547">COLING 2025</a>.
- [2024/08] Our Fin-Fact dataset has been used for shared task for <a href="https://coling2025fmd.thefin.ai/">FinNLP@COLING2025</a>
- [2024/07] TA2 has been accepted by <a href="https://arxiv.org/abs/2311.09433">CIKM 2024</a>.
- [2024/05] TrustLLM has been accepted by <a href="https://arxiv.org/pdf/2401.05561">ICML 2024</a>. Congratulations <a href="https://howiehwong.github.io/">Yue</a>!
- [2024/02] Successfully Passed Ph.D. Qualifying Exam!
- [2023/10] FOLK has been accepted by <a href="https://arxiv.org/abs/2310.05253">EMNLP 2023</a>.
- [2023/02] MARL has been accepted by <a href="https://arxiv.org/abs/2302.07363">WWW 2023</a>.

</div>

# Selected Publications

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">COLM 2026</div><img src='images/colm26.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">

[Do LLMs Know What Is Private Internally? Probing and Steering Contextual Privacy Norms in Large Language Model Representations](https://arxiv.org/abs/2604.00209)

**Haoran Wang**, Li Xiong, Kai Shu

_Proceedings of the Third Conference on Language Modeling_

[![git](https://img.shields.io/github/stars/wang2226/CI-Steering)](https://github.com/wang2226/CI-Steering)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">KDD 2026</div><img src='images/kdd26.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">

[Privacy-Aware Decoding: Mitigating Privacy Leakage of Large Language Models in Retrieval-Augmented Generation](https://dl.acm.org/doi/10.1145/3770855.3817665)

**Haoran Wang**, Xiongxiao Xu, Baixiang Huang, Kai Shu

_Proceedings of the 32nd ACM SIGKDD Conference on Knowledge Discovery and Data Mining_

[![git](https://img.shields.io/github/stars/wang2226/PAD)](https://github.com/wang2226/PAD)

</div>
</div>

<!-- <div class='paper-box'><div class='paper-box-image'><div><div class="badge">COLING 2025</div><img src='images/coling25.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">

[Piecing It All Together: Verifying Multi-Hop Multimodal Claims](https://aclanthology.org/2025.coling-main.498/)

**Haoran Wang**, Aman Rangapur, Xiongxiao Xu, Yueqing Liang, Haroon Gharwi, Carl Yang, Kai Shu

_Proceedings of the 31st International Conference on Computational Linguistics_

[![git](https://img.shields.io/github/stars/mmcv-dataset/MMCV)](https://github.com/mmcv-dataset/MMCV)
[![Leaderboard](https://img.shields.io/badge/Leaderboard-%F0%9F%9A%80-brightgreen)](https://mmcv-dataset.github.io/)

</div>
</div> -->

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CIKM 2024</div><img src='images/cikm24.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">

[Trojan Activation Attack: Red-Teaming Large Language Models using Steering Vectors for Safety-Alignment](https://dl.acm.org/doi/10.1145/3627673.3679821)

**Haoran Wang**, Kai Shu

_Proceedings of the 33rd ACM International Conference on Information and Knowledge Management_

[![git](https://img.shields.io/github/stars/wang2226/Trojan-Activation-Attack)](https://github.com/wang2226/Trojan-Activation-Attack) [![Security](https://img.shields.io/badge/Included%20By-LLM%20Security%20Database-brown)](https://www.promptfoo.dev/lm-security-db/vuln/activation-steering-llm-trojan-b0a6da1c)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICML 2024</div><img src='images/icml24.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">

[TrustLLM: Trustworthiness in Large Language Models](https://proceedings.mlr.press/v235/huang24x.html)

Yue Huang\*, Lichao Sun\*, **Haoran Wang\***, Siyuan Wu\*, Qihui Zhang\*, Chujie Gao\*, Yixin Huang\*, Wenhan Lyu\*, Yixuan Zhang\*, Xiner Li\*, Zhengliang Liu\*, Yixin Liu\*, Yijue Wang\*, Zhikun Zhang\*, Bhavya Kailkhura, Caiming Xiong, et al. (\*: major contribution).

_Proceedings of the Forty-first International Conference on Machine Learning_

[![git](https://img.shields.io/github/stars/HowieHwong/TrustLLM)](https://github.com/HowieHwong/TrustLLM)
[![hf](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Daily%20Paper-gold)](https://huggingface.co/papers/2401.05561)
[![Website](https://img.shields.io/badge/Website-%F0%9F%8C%8D-blue)](https://trustllmbenchmark.github.io/TrustLLM-Website/)
[![Dataset](https://img.shields.io/badge/Dataset-%F0%9F%92%BE-green)](https://huggingface.co/datasets/TrustLLM/TrustLLM-dataset)
[![Leaderboard](https://img.shields.io/badge/Leaderboard-%F0%9F%9A%80-brightgreen)](https://trustllmbenchmark.github.io/TrustLLM-Website/leaderboard.html)
[![Toolkit Document](https://img.shields.io/badge/Toolkit%20Document-%F0%9F%93%9A-blueviolet)](https://howiehwong.github.io/TrustLLM/)
[![Downloads](https://static.pepy.tech/badge/trustllm)](https://pepy.tech/project/trustllm)
[![Metioned](https://img.shields.io/badge/Metioned%20By-DHS-red)](https://www.hsgac.senate.gov/wp-content/uploads/2024.06.11-Hedge-Fund-Use-of-AI-Report.pdf)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">EMNLP 2023</div><img src='images/emnlp23.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">

[Explainable Claim Verification via Knowledge-Grounded Reasoning with Large Language Models](https://aclanthology.org/2023.findings-emnlp.416/)

**Haoran Wang**, Kai Shu

_Findings of the Association for Computational Linguistics: EMNLP 2023_

[![git](https://img.shields.io/github/stars/wang2226/FOLK)](https://github.com/wang2226/FOLK)
[![appear](https://img.shields.io/badge/NILLI_Workshop-@EMNLP23-brown)](https://www.cs.mcgill.ca/~pparth2/nilli_workshop_2023/)
[![cisco](https://img.shields.io/badge/Mentioned%20By-Cisco%20Research-blue)](https://players.brightcove.net/1384193102001/vxm2GzY3qq_default/index.html?socialshare=vjs_video_3&videoId=6346009466112&autoplay=1&auto_play=true)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">WWW 2023</div><img src='images/www23.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">

[Attacking Fake News Detectors via Manipulating News Social Engagement](https://dl.acm.org/doi/10.1145/3543507.3583868)

**Haoran Wang**, Yingtong Dou, Canyu Chen, Lichao Sun, Philip S. Yu, Kai Shu

_Proceedings of the ACM Web Conference 2023_

[![git](https://img.shields.io/github/stars/hwang219/AttackFakeNews)](https://github.com/hwang219/AttackFakeNews)
[![video](https://img.shields.io/badge/Video-8A2BE2)](https://vimeo.com/817846141?share=copy)
[![report](https://img.shields.io/badge/Reported%20By-MAIEI-teal)](https://montrealethics.ai/attacking-fake-news-detectors-via-manipulating-news-social-engagement/)

</div>
</div>

# Research Experience

- _Jan 2025 -- Present_, Graduate Research Assistant. Emory University.
- _Sep 2026 -- Dec 2026_, Applied Scientist Intern. Amazon AGI.
- _May 2025 -- Aug 2025_, Applied Scientist Intern. Amazon AGI.
- _Aug 2018 -- May 2019_, Undergraduate Research Assistant. Purdue CAM2 Group.

# Education

- _2022 - Now_, Ph.D., Computer Science. Emory University.
- _2021_, M.S., Computer Science. University of Oregon.
- _2019_, B.S., Computer Science. Purdue University.

---

<div class="page-coda">
  <p class="page-coda__updated">Last updated on Oct 3, 2026.</p>
  <div class="visitor-globe">
    <script type="text/javascript" id="mmvst_globe" src="https://mapmyvisitors.com/globe.js?d=SDWOZvjcEGQvmbkHt5vCf__HQwaniKPTjud79Y2vHsE&amp;w=240&amp;t=tt&amp;cl=ffffff&amp;cmo=3acc3a&amp;cmn=ff5353"></script>
    <script>
      /* the widget injects a link with no text, so name it once it shows up */
      (function () {
        var tries = 0;
        var timer = setInterval(function () {
          var link = document.getElementById('mmvst_a');
          if (link) link.setAttribute('aria-label', 'Visitor map');
          if (link || ++tries > 50) clearInterval(timer);
        }, 200);
      })();
    </script>
  </div>
</div>
