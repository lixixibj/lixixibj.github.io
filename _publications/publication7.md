---
layout: academic
title: 'DeepVARwT: deep learning for a VAR model with trend'
number: 7
permalink: /publications/publication7/
rank: 2
pub_year: 2026
group: Journal articles
authors: Xixi Li, Jingsong Yuan
venue: Journal of Applied Statistics
label: Journal article
paperurl: https://doi.org/10.1080/02664763.2025.2577657
details: ', 53(10), 1889–1915'
preprint: https://arxiv.org/abs/2209.10587
code: https://github.com/lixixibj/DeepVARwT-data-code
tool: DeepVARwT
language: Python
software_info: Estimate a multivariate time series model with a nonlinear trend. The repository includes simulation studies and applications to macroeconomic and climate data.
featured: true
brief: We estimate a nonlinear trend together with the relationships between multiple time series.
shortvenue: Journal of Applied Statistics
---

<div class="detail">
<p>{{ page.authors | escape }}</p>
<p><em>{{ page.venue }}</em>{{ page.details }} · {{ page.pub_year }}</p>
{% if page.note %}<p class="meta">{{ page.note }}</p>{% endif %}
<p class="links"><a href="{{ page.paperurl }}">{{ page.label }}</a>{% if page.preprint %}<a href="{{ page.preprint }}">Preprint</a>{% endif %}{% if page.pdf %}<a href="{{ page.pdf }}">PDF</a>{% endif %}{% if page.code %}<a href="{{ page.code }}">Code</a>{% endif %}</p>
<p><a href="/publications/">← All publications</a></p>
</div>
