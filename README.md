# Two Roots — International Advisory & Coordination

Independent travel, destination, business and aviation consultancy platform connecting **Georgia**, **East Africa** and the **Middle East**.

- **Live GitHub Pages:** `https://chargalilegacy.github.io/Two-Roots-Travel-Georgia/`
- **Partner Portal:** `https://two-roots-mtskheta.github.io/two-roots-natakhtari-intl/`
- **Regional Partner (East Africa):** [Great Times Tours & Travel](https://greattimestravel.co.ke/)

## Overview

**Two Roots** operates as an independent advisory and coordination hub rather than a direct tour operator, airline, yacht owner or booking engine. The site maintains clear separation between:
- **Advisory & Coordination** (research, planning guidance, preliminary introductions)
- **Independent Third-Party Providers** (direct contracting and settlement with licensed local operators)

## Key Sections & Features

- **Multilingual UI (`KA` / `EN` / `RU`):** Client-side language switcher updating metadata, labels, placeholders, image `alt` attributes and editorial cards.
- **Georgia Destination Insights:** Chargali & Vazha-Pshavela, Kazbegi & Highlands, Traditional Supra, plus third-party activity notes.
- **International Destinations:** Kenya, Uganda, Tanzania, Egypt, Dubai / UAE and Jordan (including `Jordan%20.png` asset handling).
- **Private Aviation Advisory:** Charter information, ground mobility notes and route research disclosures.
- **Exclusive Experiences & Special Access (07):**
  - Helicopter experiences
  - Private yacht & marine experiences
  - Exclusive nature & adventure
  - Sport fishing (Indian Ocean & Lake Victoria) with dynamic form fields in `#bookingForm`
- **Editorial Selection (`#news`):** Links to `great-experience-east-africa.html`.
- **Advisory Consultation Request (`#booking`):** Client-side validation, honeypot field, optional Cloudflare Worker endpoint (`ECOSYSTEM_INTEGRATION.contactEndpoint`), plus **WhatsApp** and **Email** fallback dispatch.

## Repository Structure

```text
.
├── index.html
├── great-experience-east-africa.html
├── README.md
├── Jordan .png                 # Note: prefer renaming to Jordan.png to avoid URL spaces
├── Ugandaa.png
├── Greattimes-Travel_20261222_3.mp4
└── *.jpg / *.png               # Visual assets & editorial imagery
