---
layout: academic
title: "Xixi Li"
permalink: /
summary: "Xixi Li studies forecast combination, forecast evaluation, and causal inference at Beihang University, with a focus on combining forecasts to support decision making."
redirect_from:
  - /about/
  - /about.html
---

<section class="intro">
  <div class="portrait"><img src="/images/xixi-li.jpg" alt="Xixi Li on the Tsinghua University campus" width="810" height="1440"></div>
  <div class="bio">
    <h1>Xixi Li <span lang="zh-CN">李茜茜</span></h1>
    <p class="position">Tenure-track Associate Professor</p>
    <p class="affiliation">Department of Quantitative Economics and Business Statistics<br>School of Economics and Management, <a href="{{ site.author.uri }}">Beihang University</a></p>
    <p>My research focuses on <strong>forecast combination, forecast evaluation, and causal inference</strong>. I am particularly interested in developing statistically principled methods for combining forecasts to better support decision making.</p>
    <p>I earned my PhD in Statistics at The University of Manchester and was a Shuimu postdoctoral fellow at Tsinghua University.</p>
    <div class="contact"><a href="mailto:{{ site.author.email }}">{{ site.author.email }}</a><a href="{{ site.author.googlescholar }}">Google Scholar</a><a href="https://github.com/{{ site.author.github }}">GitHub</a><a href="{{ site.author.orcid }}">ORCID</a></div>
  </div>
</section>
<div class="homegrid">
  <section>
    <div class="sectiontop"><h2>Selected research</h2><a href="/publications/">All publications <span aria-hidden="true">→</span></a></div>
{% assign featured = site.publications | where: "featured", true | sort: "rank" %}
{% for item in featured %}
<article class="feature">
  <p class="eyeline">{{ item.shortvenue }} · {{ item.pub_year }}</p>
  <h3><a href="{{ item.paperurl }}">{{ item.title }}</a></h3>
  <p>{{ item.brief }}</p>
  {% if item.code %}<a class="minor" href="{{ item.code }}">View code <span aria-hidden="true">↗︎</span></a>{% endif %}
</article>
{% endfor %}
  </section>
  <section>
<div class="sectiontop"><h2>Recent news</h2></div>
<ul class="news">
  <li><time datetime="2026-12">Dec 2026</time><div>I gave a <a href="/talks/#beihang-ai">talk for undergraduates</a> at Beihang on statistical judgment in the age of generative AI.</div></li>
  <li><time datetime="2026-11">Nov 2026</time><div>I work on dynamic forecasting and simulation modelling for an <a href="/grants/#nsfc-major">NSFC Major Program subproject</a> led by Xiaojie Mao at Tsinghua University.</div></li>
  <li><time datetime="2026-08">Aug 2026</time><div>I received a <a href="/grants/#nsfc">Young Scientists Fund (Category C) grant</a> from the National Natural Science Foundation of China.</div></li>
  <li><time datetime="2026-07">Jul 2026</time><div>I joined <a href="{{ site.author.uri }}">Beihang University</a> as a tenure-track associate professor.</div></li>
  <li><time datetime="2025-11">Nov 2025</time><div>I received a <a href="/grants/#postdoc">China Postdoctoral Science Foundation grant</a> for research on time-varying VAR models.</div></li>
</ul>
<a class="minor" href="/cv/">Education and appointments <span aria-hidden="true">→</span></a>
  </section>
</div>
