---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% assign download = site.data.resume.pdf | default: site.data.resume.download %}
{% if download %}<a href="{{ download | escape }}">Download CV</a>{% endif %}

<h2>Education</h2>
{{ site.data.resume.education | markdownify }}

<h2>Work experience</h2>
{{ site.data.resume.experience | markdownify }}

<h2>Publications</h2>
{% include paper-list.html mode="cv" %}
