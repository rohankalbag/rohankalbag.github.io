---
layout: archive
title: Projects
permalink: /projects/
author_profile: true
---

{% for post in site.posts %}
{% unless post.categories contains 'blog' %}
  {% assign project_parts = post.content | split: '<em>' %}
  {% assign project_description = project_parts[1] | split: '</em>' | first | strip_html | strip %}
  <div class="list__item">
    <article class="archive__item">
      <h2 class="archive__item-title"><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
      <p class="page__date"><time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: '%B %Y' }}</time></p>
      {% if project_description != empty %}<p class="archive__item-excerpt">{{ project_description | truncatewords: 45 }}</p>{% endif %}
    </article>
  </div>
{% endunless %}
{% endfor %}
