---
layout: home
title: About
permalink: /
---

## About

I am an incoming Master's student at Peking University, advised by [Prof. Daquan Zhou](https://zhoudaquan.github.io/homepage.io/index.html). I am currently a member of [DAGroup](https://github.com/DAGroup-PKU).

Previously, I worked on LLM post-training with [Prof. Ning Ding](https://www.stingning.cn/) at Tsinghua University, audio-visual generation and editing with [Prof. Di Hu](https://dtaoo.github.io/) at Renmin University of China, and the economics of generative models with [Prof. Tonghan Wang](https://tonghanwang.github.io/) at Tsinghua University.

My journey in computer science began with competitive programming, which gave me a strong algorithmic foundation that has naturally carried over into my research. My current research focuses on **agents** and **robotics**.

<div class="home-notice">
  I am always happy to meet new friends and collaborators. Feel free to reach out via email at <a href="mailto:ruiyangsi0329@gmail.com">ruiyangsi0329@gmail.com</a> or add me on <a href="#" class="wechat-open">WeChat</a>.
</div>

## News

<ul class="home-news">
  <li>
    <span class="home-news-date">2026-12</span>
    <span>Released <strong>PyRUA-Coder 1.0</strong>, an open 27B robot-use agent trained only in simulation that beats GPT-6 Astra on LIBERO and RoboDojo in real time (~1 s per turn) and runs zero-shot on an unseen dual-arm robot. Featured by <a href="https://mp.weixin.qq.com/s/5k6B1vtuELwMsdtP31m1IA" target="_blank" rel="noopener noreferrer">机器之心</a>.
      <a href="https://arxiv.org/abs/2612.17172" target="_blank" rel="noopener noreferrer">[paper]</a>
      <a href="https://dagroup-pku.github.io/PyRUA-Lean/coder/" target="_blank" rel="noopener noreferrer">[project]</a>
      <a href="https://github.com/DAGroup-PKU/PyRUA-Lean/tree/Coder" target="_blank" rel="noopener noreferrer">[code]</a>
    </span>
  </li>
  <li>
    <span class="home-news-date">2026-10</span>
    <span>Released <strong>PyRUA-Lean</strong>, a token-efficient robot-use agent harness with higher success and stronger generalization, ranked #1 on both the <a href="https://robodojo-benchmark.com/leaderboard" target="_blank" rel="noopener noreferrer">RoboDojo</a> and <a href="https://robocoliseum.ai/leaderboard" target="_blank" rel="noopener noreferrer">RoboColiseum</a> leaderboards.
      <a href="https://arxiv.org/abs/2610.01939" target="_blank" rel="noopener noreferrer">[paper]</a>
      <a href="https://dagroup-pku.github.io/PyRUA-Lean/" target="_blank" rel="noopener noreferrer">[project]</a>
      <a href="https://github.com/DAGroup-PKU/PyRUA-Lean" target="_blank" rel="noopener noreferrer">[code]</a>
    </span>
  </li>
  <li>
    <span class="home-news-date">2026-06</span>
    <span>Received the <strong>SenseTime Scholarship</strong>, awarded to up to 30 undergraduates nationwide in AI.</span>
  </li>
</ul>

<h2 class="home-h2-row">Selected Publications <a class="home-viewall" href="{{ '/publications/' | relative_url }}">View all →</a></h2>

<p class="home-pub-note">* Equal contribution &nbsp;&nbsp;† Corresponding author</p>

<div class="home-pubs">
{% for s in site.data.series %}{% include pub_series.liquid series=s %}{% endfor %}
{% for pub in site.data.publications %}{% if pub.selected %}{% unless pub.series %}{% include pub_card.liquid pub=pub %}{% endunless %}{% endif %}{% endfor %}
</div>

## Open-Source Projects

<div class="home-pubs">
{% for project in site.data.projects %}{% include project_card.liquid project=project %}{% endfor %}
</div>

## Education

<div class="home-list">
  <div class="home-item">
    <div class="home-item-head">
      <strong>Peking University</strong>
      <span class="home-date">Incoming</span>
    </div>
    <div>Master's student, advised by <a href="https://zhoudaquan.github.io/homepage.io/index.html" target="_blank" rel="noopener noreferrer">Prof. Daquan Zhou</a></div>
  </div>
  <div class="home-item">
    <div class="home-item-head">
      <strong>Beijing University of Posts and Telecommunications</strong>
      <span class="home-date">2023 – 2027 (expected)</span>
    </div>
    <div>B.S. in Computer Science and Technology · Rank 1/376</div>
  </div>
</div>

## Honors & Awards

<h3 class="home-subhead">Scholarships</h3>

<ul class="home-awards">
  <li><span class="home-award-date">2026.10</span><span><strong>National Scholarship</strong>, Ministry of Education of China</span></li>
  <li><span class="home-award-date">2026.06</span><span><strong>SenseTime Scholarship</strong> (up to 30 undergraduates nationwide in AI)</span></li>
  <li><span class="home-award-date">2025.10</span><span><strong>CCF Elite Collegiate Award</strong>, China Computer Federation (99 undergraduates nationwide)</span></li>
  <li><span class="home-award-date">2025.10</span><span><strong>National Scholarship</strong>, Ministry of Education of China</span></li>
  <li><span class="home-award-date">2024.10</span><span><strong>National Scholarship</strong>, Ministry of Education of China</span></li>
</ul>

<h3 class="home-subhead">Competitions</h3>

<ul class="home-awards">
  <li><span class="home-award-date">2024.10</span><span><strong>Gold Medal</strong>, The 2024 ICPC Asia Regional Contest</span></li>
  <li><span class="home-award-date">2024.10</span><span><strong>Gold Medal</strong>, The 10th China Collegiate Programming Contest (CCPC)</span></li>
  <li><span class="home-award-date">2024.10</span><span><strong>Gold Medal</strong>, CCF Collegiate Computer Systems &amp; Programming Contest (CCSP)</span></li>
  <li><span class="home-award-date">2021.07</span><span><strong>Silver Medal</strong>, The 38th National Olympiad in Informatics (NOI 2021)</span></li>
</ul>
