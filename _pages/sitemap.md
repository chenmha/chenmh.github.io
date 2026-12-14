---
layout: research
title: Sitemap
permalink: /sitemap/
---

<section class="directory">
  <ul>
    <li><a href="/">Home</a></li>
    {% for link in site.data.navigation.main %}<li><a href="{{ link.url | escape }}">{{ link.title | escape }}</a></li>{% endfor %}
  </ul>
  <h2>Research</h2>
  <ul>
    {% include ordered-papers.html %}
    {% for paper in papers %}<li><a href="{{ paper.url | relative_url }}">{{ paper.title | escape }}</a></li>{% endfor %}
  </ul>
  <a href="/sitemap.xml">XML sitemap</a>
</section>
