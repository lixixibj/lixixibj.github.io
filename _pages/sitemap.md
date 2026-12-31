---
layout: academic
title: Sitemap
permalink: /sitemap/
---

<ul class="sitemap">
<li><a href="/">Home</a></li>
{% for entry in site.data.navigation.main %}<li><a href="{{ entry.url }}">{{ entry.title | escape }}</a></li>{% endfor %}
</ul>
