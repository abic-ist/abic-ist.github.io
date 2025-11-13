---
layout: page
title: "Notícias"
description: "Atualizações sobre reuniões, campanhas e alertas úteis para bolseiros do IST."
lang: pt
ref: news
permalink: /news/
section: news
---

Mantemos a comunidade informada sobre convocatórias, negociações com o IST e iniciativas nacionais da ABIC. Descobre abaixo as últimas publicações do Núcleo.

{% assign posts = site.posts | where: "lang", page.lang | sort: "date" | reverse %}

{% if posts.size > 0 %}
<div class="cards-grid">
  {% for post in posts %}
    {% include post-card.html post=post %}
  {% endfor %}
</div>
{% else %}
<p>{{ site.data.translations.pt.homepage.news_empty }}</p>
{% endif %}
