---
layout: page
title: "News"
description: "Updates on assemblies, advocacy, and useful resources for IST researchers."
lang: en
ref: news
permalink: /en/news/
section: news
---

We share highlights from meetings, policy proposals, and ABIC-wide actions. Browse the latest updates from the IST chapter below.

{% assign posts = site.posts | where: "lang", page.lang | sort: "date" | reverse %}

{% if posts.size > 0 %}
<div class="cards-grid">
  {% for post in posts %}
    {% include post-card.html post=post %}
  {% endfor %}
</div>
{% else %}
<p>{{ site.data.translations.en.homepage.news_empty }}</p>
{% endif %}
