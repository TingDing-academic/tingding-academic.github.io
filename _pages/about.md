---
permalink: /
title: ""
excerpt: ""
author_profile: true
body_class: homepage-cards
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

<div style="width: 100%; margin-bottom: 40px;">
  <img src="{{ '/images/Vision4.png' | relative_url }}"
       alt="Research Vision"
       style="display: block; width: 100%; height: auto;">
</div>



<section class="content-card" markdown="1" aria-labelledby="about-me">

# About Me
I am a PhD candidate in Electrical Engineering at Wuhan University, China. Aiming to improve the **efficiency, flexibility, and coordination** of power systems through **intelligent decision-making**, my research focuses on **demand-side energy management**, including multi-energy coordination, demand response, energy sharing, and peer-to-peer energy trading.

</section>

# Research Overview

<div class="research-overview-grid">
  <div class="research-overview-image">
    <img src="{{ '/images/ResearchO.png' | relative_url }}"
         alt="Research overview: prosumer integrated energy systems, multi-energy coordination, demand response, energy sharing, and energy trading">
  </div>
  <div class="research-overview-topics" aria-label="Research topics">
    <a class="research-topic-card" href="{{ '/research/' | relative_url }}" target="_self"><strong>Multi-Energy Coordinated Planning of Prosumer Integrated Energy Systems Considering Source-Load Uncertainties</strong></a>
    <a class="research-topic-card" href="{{ '/research/' | relative_url }}" target="_self"><strong>Multi-Time-Scale Coordinated Scheduling of Prosumer Integrated Energy Systems Considering Multi-Energy Demand Response</strong></a>
    <a class="research-topic-card" href="{{ '/research/' | relative_url }}" target="_self"><strong>Risk-Averse Cooperative Operation Strategy for Prosumer Shared Energy Storage Systems Based on Asymmetric Nash Bargaining</strong></a>
    <a class="research-topic-card" href="{{ '/research/' | relative_url }}" target="_self"><strong>P2P Energy Trading Strategy for Prosumer Clusters Based on Multi-Agent Deep Reinforcement Learning</strong></a>
  </div>
</div>

<section class="content-card" markdown="1" aria-labelledby="news">

# News

- **Nov. 24, 2026** - I successfully defended my Ph.D. thesis, “<strong class="news-award">Energy System Optimization and Interaction Strategies for Demand-Side Prosumers</strong>”!

- **Jun. 2026** - Our paper “<a class="news-paper-link" href="https://doi.org/10.13336/j.1003-6520.hve.20260199">Asymmetric Nash Bargaining-based Cooperative Operation Strategy for Shared Energy Storage Systems</a>” was published online ahead of print in **High Voltage Engineering**.

- **Feb. 2026** - Our paper “<a class="news-paper-link" href="https://doi.org/10.1016/j.renene.2026.125485">Optimal configuration and operation of multi-energy commercial buildings considering source-load uncertainties and battery degradation in different climatic conditions</a>” has been accepted for publication in **Renewable Energy**.

- **Jun. 2023** - Received the <strong class="news-award">Best Paper Award</strong> at the IEEE International Conference on Predictive Control of Electrical Drives and Power Electronics (PRECEDE 2023).
{: .news-list tabindex="0" aria-labelledby="news"}

</section>

<section class="content-card" markdown="1" aria-labelledby="education">

# Education
- 2021 - now, Ph.D., Wuhan University,  Electrical Engineering
- 2023 - 2024, Joint Ph.D., UniversitatPolitècnicade Catalunya (UPC),  Electrical Engineering
- 2017 - 2019, M.Sc., Huazhong University of Science and Technology,  Electrical Engineering
- 2012 - 2016, B.Sc., Huazhong University of Science and Technology,  Electrical Engineering and Automation

</section>

# Publications


<div class='paper-box'>
  <div class='paper-box-image'>
    <div>
      <img
        src="images/multi-energy-system.png"
        alt="Schematic of the multi-energy system"
        width="100%">
    </div>
  </div>

  <div class='paper-box-text' markdown="1">

[Optimal configuration and operation of multi-energy commercial buildings considering source-load uncertainties and battery degradation in different climatic conditions](https://doi.org/10.1016/j.renene.2026.125485)

**Ting Ding**, Jianwei Shao, Junhua Wang, Jose Matas, Yang Si, Josep M. Guerrero

*Renewable Energy*, 2026.

[**Paper**](https://doi.org/10.1016/j.renene.2026.125485)

  </div>
</div>


<div class='paper-box'>
  <div class='paper-box-image'>
    <div>
      <img
        src="images/shared energy storage.png"
        alt="Cooperative operation of shared energy storage systems"
        width="100%">
    </div>
  </div>

  <div class='paper-box-text' markdown="1">

[Asymmetric Nash Bargaining-based Cooperative Operation Strategy for Shared Energy Storage Systems](https://doi.org/10.13336/j.1003-6520.hve.20260199)

**Ting Ding**, Junhua Wang, Tian Yuan, Fan Zhang, Jianwei Shao

*High Voltage Engineering*, Early Access, pp. 1-17. (In Chinese; EI Compendex; CSEE T1)

[**Paper**](https://doi.org/10.13336/j.1003-6520.hve.20260199)

  </div>
</div>


<div class='paper-box'>
  <div class='paper-box-image'>
    <div>
      <img
        src="images/multitime.png"
        alt="Multi-time scale energy management for 5G base stations"
        width="100%">
    </div>
  </div>

  <div class='paper-box-text' markdown="1">

[Multi-Time Scale Energy Management Strategy based on MPC for 5G Base Stations Considering Backup Energy Storage and Air Conditioning](https://doi.org/10.1109/PRECEDE57319.2023.10174449)

**Ting Ding**, Junhua Wang, Jose Matas, Josep M. Guerrero, Ruixun Qiao, Chenlu Wang

*2023 IEEE International Conference on Predictive Control of Electrical Drives and Power Electronics (PRECEDE)*, 2023.

[**Paper**](https://doi.org/10.1109/PRECEDE57319.2023.10174449)

  </div>
</div>


<div class='paper-box'>

  <div class='paper-box-image'>
    <div>
      <img src="{{ '/images/UPFC.png' | relative_url }}"
           alt="MMC-UPFC"
           width="100%">
    </div>
  </div>

  <div class='paper-box-text'>
    <strong>Model predictive control of MMC-UPFC under unbalanced grid conditions</strong>
    <p style="margin: 8px 0;">
      Qiufan Yang, <strong>Ting Ding</strong>, Hengxin He, Xia Chen, Fengbo Tao,
      Zhicheng Zhou, Yang Xu, and Shu Chen
    </p>
    <p style="margin: 8px 0;">
      <em>International Journal of Electrical Power &amp; Energy Systems</em>,
      vol. 117, Art. no. 105637, 2020.
    </p>
    <a href="https://doi.org/10.1016/j.ijepes.2019.105637"
       target="_blank" rel="noopener noreferrer">
      <strong>Paper</strong>
    </a>
  </div>

</div>


