---
layout: page
title: "Reuniões"
description: "Atas e pontos-chave das reuniões do Núcleo IST."
lang: pt
ref: meetings
permalink: /meetings/
section: meetings
---

Aqui encontras resumos das reuniões periódicas do Núcleo IST, decisões tomadas e próximos passos acordados.

{% assign meetings = site.meetings | where: "lang", page.lang | sort: "meeting_date" | reverse %}

{% if meetings.size > 0 %}
<div class="cards-grid">
  {% for meeting in meetings %}
    {% include meeting-card.html meeting=meeting lang=page.lang %}
  {% endfor %}
</div>
{% else %}
<p>Ainda não existem atas publicadas.</p>
{% endif %}
