---
permalink: /
title: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{{ site.data.profile.intro | markdownify }}

{% if site.data.news.items.size > 0 %}
<h1>What’s new</h1>
<ol>
{% for item in site.data.news.items %}
  <li>{{ item.message | escape }} {% if item.url and item.url != empty %}<a href="{{ item.url | escape }}">{{ item.title | escape }}</a>{% else %}{{ item.title | escape }}{% endif %}</li>
{% endfor %}
</ol>
{% endif %}
