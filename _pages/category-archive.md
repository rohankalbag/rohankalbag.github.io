---
layout: archive
title: Categories
permalink: /categories/
author_profile: true
---

{% for category in site.categories %}
  <h2 id="{{ category[0] | slugify }}">{{ category[0] }}</h2>
  {% for post in category[1] %}{% include archive-single.html %}{% endfor %}
{% endfor %}
