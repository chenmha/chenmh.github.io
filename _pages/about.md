---
layout: home
permalink: /
title: "Home"
redirect_from:
  - /about/
  - /about.html
---

{% include ordered-papers.html %}
{% assign announcements = papers | where: "announce", true %}
{% if announcements.size > 0 or site.data.news.items.size > 0 %}
<section class="news">
  <h2>What’s new</h2>
  <ul>
  {% for paper in announcements %}
    <li>
      <div class="news-note">{% include paper-status.html entry=paper %}</div>
      <a href="{{ paper.url | relative_url }}"><span>{{ paper.title | escape }}</span> {% include arrow.html %}</a>
    </li>
  {% endfor %}
  {% for item in site.data.news.items %}
    {% if item.grant_number and item.grant_number != empty %}
      {% assign grant = site.data.awards.items | where: "number", item.grant_number | first %}
      {% if grant %}
        <li>
          <div class="news-note">{{ item.message | escape }}{% if grant.period and grant.period != empty %} · {{ grant.period | replace: " - ", "–" | escape }}{% endif %}</div>
          <a href="/awards/#grant-{{ grant.number | slugify }}">
            <span>{% if grant.short_title and grant.short_title != empty %}{{ grant.short_title | escape }} <span class="grant-id">(Grant No. {{ grant.number | escape }})</span>{% else %}{% include award-title.html award=grant %}{% endif %}</span>
            {% include arrow.html %}
          </a>
        </li>
      {% endif %}
      {% continue %}
    {% endif %}
    {% if item.url and item.url != empty %}
      {% assign duplicate = announcements | where: "paperurl", item.url %}
      {% if duplicate.size > 0 %}{% continue %}{% endif %}
    {% endif %}
    <li>
      {% if item.title and item.title != empty %}
        <div class="news-note">{% assign tail = item.message | slice: -1 %}{% if tail == ":" %}{% assign length = item.message | size | minus: 1 %}{{ item.message | slice: 0, length | escape }}{% else %}{{ item.message | escape }}{% endif %}</div>
        {% if item.url and item.url != empty %}<a href="{{ item.url | escape }}"><span>{{ item.title | escape }}</span> {% include arrow.html %}</a>{% else %}<span>{{ item.title | escape }}</span>{% endif %}
      {% else %}{% if item.url %}<a href="{{ item.url | escape }}"><span>{{ item.message | escape }}</span> {% include arrow.html %}</a>{% else %}<span>{{ item.message | escape }}</span>{% endif %}{% endif %}
    </li>
  {% endfor %}
  </ul>
</section>
{% endif %}
