---
layout: academic
title: Publications
permalink: /publications/
summary: "Working papers, peer-reviewed research, and doctoral thesis of Xixi Li, with code and preprint links."
---

<p class="introline">See also <a href="{{ site.author.googlescholar }}">Google Scholar</a> and <a href="/software/">research software</a>.</p>
{% assign papers = site.publications | sort: "rank" %}
{% assign types = "Working papers|Journal articles|Conference papers|Doctoral thesis" | split: "|" %}
{% for category in types %}
<section>
  <h2>{{ category }}</h2>
  {% for item in papers %}
    {% if item.group == category %}
{% include academic-paper.html %}
    {% endif %}
  {% endfor %}
</section>
{% endfor %}
