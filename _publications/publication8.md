---
layout: academic
title: 'DeepTVAR: Deep learning for a time-varying VAR model with extension to integrated VAR'
number: 8
permalink: /publications/publication8/
rank: 3
pub_year: 2024
group: Journal articles
authors: Xixi Li, Jingsong Yuan
venue: International Journal of Forecasting
label: Journal article
paperurl: https://doi.org/10.1016/j.ijforecast.2023.10.001
details: ', 40(3), 1123–1133'
code: https://github.com/lixixibj/DeepTVAR-data-code
tool: DeepTVAR
language: Python
software_info: Estimate time-varying vector autoregressions and compare forecasts with benchmark models using energy prices.
featured: true
brief: We use a neural network to estimate how the relationships among several time series change over time.
shortvenue: International Journal of Forecasting
---

<div class="detail">
<p>{{ page.authors | escape }}</p>
<p><em>{{ page.venue }}</em>{{ page.details }} · {{ page.pub_year }}</p>
{% if page.note %}<p class="meta">{{ page.note }}</p>{% endif %}
<p class="links"><a href="{{ page.paperurl }}">{{ page.label }}</a>{% if page.preprint %}<a href="{{ page.preprint }}">Preprint</a>{% endif %}{% if page.pdf %}<a href="{{ page.pdf }}">PDF</a>{% endif %}{% if page.code %}<a href="{{ page.code }}">Code</a>{% endif %}</p>
<p><a href="/publications/">← All publications</a></p>
</div>
