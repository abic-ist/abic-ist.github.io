---
layout: page
title: "Eventos"
description: "Calendário de atividades, debates e encontros organizados pelo Núcleo IST."
lang: pt
ref: events
permalink: /events/
section: events
---

{% assign lang = page.lang %}
{% assign translations = site.data.translations[lang] %}
{% assign now = site.time | date: '%s' %}
{% assign events = site.events | where: "lang", lang | sort: "event_date" %}
{% assign upcoming = "" | split: "" %}
{% assign past = "" | split: "" %}
{% for event in events %}
  {% assign event_ts = event.event_date | date: '%s' %}
  {% if event_ts >= now %}
    {% assign upcoming = upcoming | push: event %}
  {% else %}
    {% assign past = past | push: event %}
  {% endif %}
{% endfor %}

### Próximos eventos

{% if upcoming.size > 0 %}
<div class="cards-grid">
  {% for event in upcoming %}
    {% include event-card.html event=event lang=lang %}
  {% endfor %}
</div>
{% else %}
<p>{{ translations.homepage.events_empty }}</p>
{% endif %}

### Arquivo completo

{% if past.size > 0 %}
<div class="cards-grid">
  {% for event in past reversed %}
    {% include event-card.html event=event lang=lang %}
  {% endfor %}
</div>
{% else %}
<p>Ainda não existem eventos passados registados.</p>
{% endif %}
