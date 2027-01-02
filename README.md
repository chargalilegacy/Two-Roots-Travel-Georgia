# Two Roots — International Advisory & Coordination

Lightweight static web landing page for **Two Roots**, an independent travel, business, destination consultancy, and coordination platform connecting **Georgia**, **East Africa**, and the **Middle East**.

> **Scope & Disclaimer:** Two Roots operates as an independent advisory and coordination platform. Third-party providers (aviation, maritime, sport fishing, hospitality, ground transport, and regional tour operators) operate independently and contract/settle directly with clients.

---

## Key Features

- **Multilingual UI (`KA` / `EN` / `RU`):** Instant client-side switching with localized titles, meta tags, alt texts, placeholders, and editorial cards.
- **Advisory Pillars & Sections:**
  - **Georgia Destination Insights:** Chargali & Vazha-Pshavela, Kazbegi & Highlands, Traditional Supra, and third-party activity notes.
  - **International Destinations:** Kenya, Uganda, Tanzania, Egypt, Dubai / UAE, and Jordan.
  - **Private Aviation Advisory:** Charter information, ground mobility context, and route research (`file_1798919164824.jpg` on the `01 · Charter Information` card).
  - **Exclusive Experiences & Special Access:** Helicopter experiences, private yachts, nature expeditions, and sport fishing (Indian Ocean & Lake Victoria) with dynamic extra fields in the inquiry form.
  - **Editorial Selection (`#news`):** Regional overview linking to `great-experience-east-africa.html`.
- **Inquiry Workflows:**
  - Optional Cloudflare Worker endpoint (`ECOSYSTEM_INTEGRATION.contactEndpoint`) with honeypot spam check.
  - Direct **WhatsApp** (`+995 599 42 67 82`) and **Email** (`tworoots.travel.georgia@gmail.com`) pre-filled inquiry generators.

---

## Repository Structure

```text
.
├── index.html                              # Main multilingual landing page
├── great-experience-east-africa.html       # East Africa editorial overview page
├── file_1798919164824.jpg                  # Charter Information card media
├── Screenshot_20261130_091925_ChatGPT.jpg    # Brand logo
├── Screenshot_20261209_000414_ChatGPT.jpg    # Hero & aviation advisory banner
├── Greattimes-Travel_20261222_3.mp4        # Regional highlights media
└── README.md
