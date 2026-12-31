---
layout: academic
title: Forecasting with time series imaging
number: 2
permalink: /publications/publication2/
rank: 8
pub_year: 2020
group: Journal articles
authors: Xixi Li, Yanfei Kang, Feng Li
venue: Expert Systems with Applications
label: Journal article
paperurl: https://doi.org/10.1016/j.eswa.2020.113680
details: ', 160, 113680'
preprint: https://arxiv.org/abs/1904.08064
code: https://github.com/lixixibj/forecasting-with-time-series-imaging
note: Xixi Li and Yanfei Kang contributed equally.
tool: Forecasting with time series imaging
language: Python and R
software_info: Encode time series as recurrence plots, extract image features and use them to combine forecasts.
---

<div class="detail">
<p>{{ page.authors | escape }}</p>
<p><em>{{ page.venue }}</em>{{ page.details }} · {{ page.pub_year }}</p>
{% if page.note %}<p class="meta">{{ page.note }}</p>{% endif %}
<p class="links"><a href="{{ page.paperurl }}">{{ page.label }}</a>{% if page.preprint %}<a href="{{ page.preprint }}">Preprint</a>{% endif %}{% if page.pdf %}<a href="{{ page.pdf }}">PDF</a>{% endif %}{% if page.code %}<a href="{{ page.code }}">Code</a>{% endif %}</p>
<p><a href="/publications/">← All publications</a></p>
</div>
