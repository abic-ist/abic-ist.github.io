---
layout: page
title: "Contacto e participação"
description: "Fala connosco, partilha ideias e envolve-te no Núcleo IST."
lang: pt
ref: contact
permalink: /contact/
section: contact
---

{% assign lang = page.lang | default: site.default_lang %}
{% assign translations = site.data.translations[lang] %}

> **Queres participar no Núcleo IST da ABIC? Contacta-nos e junta-te à equipa!**

- 📧 Email: [nucleo.ist@abic-online.org](mailto:nucleo.ist@abic-online.org)
- 💬 Grupo de WhatsApp: solicita acesso enviando-nos um email com o teu nome, contacto e curso.
- 📱 Redes sociais: acompanha as novidades no [Facebook](https://www.facebook.com/abic.online) e no [Instagram](https://www.instagram.com/abic.abic/).

Também podes aparecer nas nossas reuniões abertas (ver a secção [Reuniões]({{ '/meetings/' | relative_url }})) ou preencher o formulário abaixo para receber convites e ordens de trabalhos.

<div class="newsletter-card contact-newsletter">
  <div>
    <p class="eyebrow">{{ translations.homepage.newsletter_title }}</p>
    <h2>{{ translations.newsletter.title }}</h2>
    <p>{{ translations.newsletter.description }}</p>
  </div>
  {% include newsletter-form.html lang=lang %}
</div>
