---
title: "Why Statistical Judgment Matters in the Age of Generative AI"
title_zh: "答案越容易生成，统计判断越有价值"
collection: talks
type: "Undergraduate talk"
talk_type: "Undergraduate talk"
venue: "School of Economics and Management, Beihang University"
location: "Beijing, China"
date: 2026-12-30
permalink: /talks/2026-12-30-beihang-ai/
slides: /ai.html
slides_alt: /ai-lite.html
slides_label: "Interactive slides (in Chinese)"
excerpt: "An interactive talk for undergraduates on how statistics helps us train, evaluate and use generative AI."
share: false
comments: false
---

{% assign deck = site.static_files | where: "path", page.slides | first %}
{% unless deck %}
  {% assign deck = site.static_files | where: "path", page.slides_alt | first %}
{% endunless %}
{% assign slides_url = deck.path | default: page.slides | relative_url %}

<p lang="zh-CN">{{ page.title_zh }}</p>

How can we learn what people prefer from a vote? When can we stop an AI evaluation early? How can we tell whether an AI-generated design changes what people choose? This talk explores these questions through three interactive examples.

<a class="btn" href="{{ slides_url }}" target="_blank" rel="noopener">{{ page.slides_label }} <i class="fa fa-external-link" aria-hidden="true"></i></a>
