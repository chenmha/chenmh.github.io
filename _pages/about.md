---
permalink: /
title: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{{ site.data.profile.intro | markdownify }}

{% assign announcements = site.papers | where: "announce", true | sort: "position" %}
{% if announcements.size > 0 or site.data.news.items.size > 0 %}
<h1>What’s new</h1>
<ol>
{% for paper in announcements %}
  <li>{{ site.data.paper_status[paper.status] | escape }} &middot; <a href="{{ paper.url | relative_url }}">{{ paper.title | escape }}</a>{% if paper.venue and paper.venue != empty %}, <i>{{ paper.venue | escape }}</i>{% endif %}</li>
{% endfor %}
{% for item in site.data.news.items %}
  {% if item.url and item.url != empty %}
    {% assign duplicate = announcements | where: "paperurl", item.url %}
    {% if duplicate.size > 0 %}{% continue %}{% endif %}
  {% endif %}
  <li>{{ item.message | escape }} {% if item.url and item.url != empty %}<a href="{{ item.url | escape }}">{{ item.title | escape }}</a>{% else %}{{ item.title | escape }}{% endif %}</li>
{% endfor %}
</ol>
{% endif %}
