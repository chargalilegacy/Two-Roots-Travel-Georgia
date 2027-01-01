# Two Roots — International Advisory & Coordination

**Georgia · East Africa · Middle East**  
*Connecting Places, People & Opportunities*

GitHub Pages: `https://chargalilegacy.github.io/Two-Roots-Travel-Georgia/`

---

## Overview

**Two Roots International Advisory & Coordination** is an independent consultancy, research, and coordination platform connecting clients with independent third-party service providers across **Georgia**, **East Africa**, and the **Middle East**.

This repository contains the updated `index.html` transformation from the previous *Two Roots Travel Georgia* tourism-sales positioning to an independent advisory and coordination model.

---

## Scope of Services

1. **Destination Advisory** — Destination information, regional research, travel planning consultancy, and tailored insights.
2. **Business Travel Advisory** — Consultancy for business visits, regional business travel research, and coordination.
3. **Corporate & MICE Advisory** — Research and preliminary coordination for corporate meetings, events, and engagements.
4. **International Partner Network** — Information about independent local service providers and regional partners.
5. **Private Aviation Advisory** — Independent consultancy, enquiry assistance, route research, and preliminary coordination with independent aviation operators.
6. **Culture & Heritage Insights** — Cultural information, historical context, literary destinations (including Chargali & Vazha-Pshavela), and heritage research.

---

## Business & Payment Model Clarity

- **Separate Consultancy Scope:** Two Roots provides its own consultancy, research, and coordination services under separate client arrangements.
- **Independent Providers:** Third-party service providers (accommodation, transport, guides, activity operators, aviation operators) operate independently and contract directly with clients.
- **Direct Settlement:** Clients pay third-party providers directly for services purchased from them. No third-party tourism, activity, or aviation payments are collected through this website's enquiry form.
- **No Operational or Regulatory Claims:** Two Roots does not operate tours, packages, safety supervision, or aircraft, and does not claim legal exemptions, licences, or regulatory approvals.

---

## Key Sections & Features in `index.html`

- **SEO & Metadata:** Updated `<title>`, meta description, and Open Graph tags (`og:title`, `og:description`, `og:type`, `og:url`).
- **Bilingual Support (`KA` / `EN`):** Preserves Georgian (`ka`) and English (`en`) UI switching without altering layout or typography.
- **Georgia Section (`#tours`):** Retains Chargali & Vazha-Pshavela, Kazbegi, Supra & Culture, and neutral third-party informational references for horseback riding and river rafting.
- **International Destinations (`#outbound`):** Covers Kenya, Uganda, Tanzania, Egypt, Dubai / UAE, and Jordan as regional information and independent partner networks.
- **Private Aviation Advisory (`#charter`):** Informational subsections for Charter Information, Flight Enquiry Assistance, Route Research, and Ground Mobility Information.
- **Advisory Consultation Request (`#booking`):** Replaces booking/charter-manifest fields with:
  - Full Name
  - Email / WhatsApp
  - Area of Interest
  - Country or Region
  - Your Enquiry
- **Integrations:** Preserves honeypot spam protection, Cloudflare Worker `contactEndpoint` routing (`ECOSYSTEM_INTEGRATION`), WhatsApp (`wa.me/995599426782`), and `mailto:` (`tworoots.travel.georgia@gmail.com`).
- **Regional Partner Reference:** Preserves **Great Times Tours & Travel** (`https://greattimestravel.co.ke/`) as *Independent Regional Partner — East Africa*.

---

## Recent Updates

- Updated the header partner badge text from **„პარტნიორი ნატახტარი“** to **„პარტნიორი Two Roots“** (English: `PARTNER` / `TWO ROOTS`).
- Refined the **Direct Settlement** wording in both Georgian and English to clearly state that third-party service fees are paid directly to providers and not collected by Two Roots.
- Updated the **Dubai / UAE** card image to `Screenshot_20270101_170217_Gallery.jpg` and the **Middle East** pillar image to `Screenshot_20270101_170157_Gallery.jpg`[span_0](start_span)[span_0](end_span)[span_1](start_span)[span_1](end_span).
- Removed the outbound feature banner (`file_00000000f1a08211803ee8b1c248bcfe.png`) below the *International Destinations* section heading.
- Removed all references to `file_00000000e4b482119c3bd53e837c4a6c.png` (and updated the Jordan image fallback to `Screenshot_20261209_000150_ChatGPT.jpg`).

---

## Deployment & Configuration

1. Replace the existing `index.html` in the repository root (`chargalilegacy/Two-Roots-Travel-Georgia`).
2. Upload the referenced media assets (including `Screenshot_20270101_170217_Gallery.jpg` and `Screenshot_20270101_170157_Gallery.jpg`) to the repository root[span_2](start_span)[span_2](end_span)[span_3](start_span)[span_3](end_span).
3. *(Optional)* Set `ECOSYSTEM_INTEGRATION.contactEndpoint` inside the `<script>` block to enable direct Cloudflare Worker JSON submissions.
4. Verify `great-experience-east-africa.html` and all active media assets remain present in the repository root.
