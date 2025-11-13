---
layout: page
title: "Contact & participation"
description: "Reach out, share your ideas, and join the ABIC IST working groups."
lang: en
ref: contact
permalink: /en/contact/
section: contact
---

{% assign lang = page.lang | default: site.default_lang %}
{% assign translations = site.data.translations[lang] %}

> **Want to participate in the ABIC IST chapter? Reach out and join the team!**

- 📧 Email: [nucleo.ist@abic-online.org](mailto:nucleo.ist@abic-online.org)
- 💬 WhatsApp group: request access by emailing us your name, contact info, and program.
- 📱 Social media: follow us on [Facebook](https://www.facebook.com/abic.online) and [Instagram](https://www.instagram.com/abic.abic/).

You are also welcome at our open meetings (check the [Meetings]({{ '/en/meetings/' | relative_url }}) section) and can use the form below to receive agendas and calls to action.

<div class="newsletter-card contact-newsletter">
  <div>
    <p class="eyebrow">{{ translations.homepage.newsletter_title }}</p>
    <h2>{{ translations.newsletter.title }}</h2>
    <p>{{ translations.newsletter.description }}</p>
  </div>
  {% include newsletter-form.html lang=lang %}
</div>
