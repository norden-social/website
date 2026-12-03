---
title: Finanzielles
permalink: /finanzielles/
---

Diese Instanz zu betreiben kostet Geld. Unsere Admins und Moderator:innen erhalten zwar keine Vergütung, wir freuen uns aber dennoch über Unterstützung, um alles weitere wie Domain und Hosting bezahlen zu können.
Wofür wir Geld ausgeben:
- Serverkosten: ~170€ im Monat
- Postfachmiete: ~95€ im Monat
- DeepL: ~65€ im Monat
- Mailjet: ~32€ im Monat
- Kontoführung und Bankbeiträge: ~22€ im Monat
- Mastodon Patron: ~26€ im Monat
- Matrix Patron: ~13€ im Monat
- mailbox.org: ~3€ im Monat

Unsere regulären monatlichen Ausgaben belaufen sich also auf rund ~425€.

## Unser Topf im Internet:
    norden.social e.V.
    DE04430609671335766600
    GENODEM1GLS
    GLS Gemeinschaftsbank eG
    
![QR-Code-Vereinsüberweisung](../assets/img/qr-verein.png)

…und natürlich auch über [Paypal](https://paypal.me/nordensocial)

## Alle Posts über unsere Finanzen
Hier findest eine Liste von Posts, wo wir über unsere Finanzen, oder einfach nur den Monatsbericht schreiben.

{% for post in site.categories.finanzen %}
 <li><span>{{ post.date | date_to_string }}</span> &nbsp; <a href="{{ post.url }}">{{ post.title }}</a></li>
{% endfor %}
