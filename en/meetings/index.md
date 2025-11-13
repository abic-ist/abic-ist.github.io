---
layout: page
title: "Meetings"
description: "Summaries and next steps from the IST chapter meetings."
lang: en
ref: meetings
permalink: /en/meetings/
section: meetings
---

Browse the minutes from our working sessions, including key decisions, attendees, and follow-up actions.

{% assign meetings = site.meetings | where: "lang", page.lang | sort: "meeting_date" | reverse %}

{% if meetings.size > 0 %}
<div class="cards-grid">
  {% for meeting in meetings %}
    {% include meeting-card.html meeting=meeting lang=page.lang %}
  {% endfor %}
</div>
{% else %}
<p>No meeting summaries are available yet.</p>
{% endif %}
