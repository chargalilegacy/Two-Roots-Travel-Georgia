# Two Roots Travel Georgia — East Africa & Kenya 10-Day Tour

**Project Website:** https://chargalilegacy.github.io/Two-Roots-Travel-Georgia/  
**Regional Page:** https://chargalilegacy.github.io/Two-Roots-Travel-Georgia/great-experience-east-africa.html  
**Dedicated Kenya Page:** https://chargalilegacy.github.io/Two-Roots-Travel-Georgia/kenya-10-days.html

---

## Architecture Overview

The East Africa offering is organized as two interconnected static HTML pages on GitHub Pages while preserving existing regional sections and localization:

| File | Role | Status |
|---|---|---|
| `great-experience-east-africa.html` | Regional hub covering Kenya, Uganda, Tanzania, Zanzibar, partner details, FAQ, and the 4-step inquiry wizard | Preserved + Kenya 10-day CTA card in `SECTION 02` |
| `kenya-10-days.html` | Dedicated 10-day / 9-night Kenya Safari & Ocean Experience page (`KA`, `EN`, `RU`, `AR` with RTL support for Arabic) | Added |

---

## Navigation & Integration

- **`great-experience-east-africa.html` (`SECTION 02`)** → links to `kenya-10-days.html` via **EXPLORE THE COMPLETE 10-DAY KENYA TOUR →**.
- **`kenya-10-days.html` (Header & Footer)** → returns to `great-experience-east-africa.html` via **← DISCOVER THE GREATER EAST AFRICA EXPERIENCE**.

---

## Package Categories & Pricing Disclaimer

- **COMFORT:** Indicative working range **USD 2,700–3,500** per person.
- **SIGNATURE:** Indicative working range **USD 4,500–6,000** per person.

All figures are preliminary planning ranges — **not** confirmed supplier quotations or guaranteed offers:

- Based on two people sharing accommodation.
- International flights are excluded.
- Final pricing depends on season, accommodation, permits/transfers, and confirmed local operator quotation.

---

## Local Operating Partner

- **Great Times Tours & Travel:** https://greattimestravel.co.ke/
- Acts as the local operating partner in East Africa (independent commercial partnership; **not** the owner of Two Roots Travel Georgia).
- Transfers, domestic flights, gorilla permits, and optional excursions require operator confirmation.

---

## Inquiry & Contact

- **WhatsApp:** `+995 599 42 67 82`
- **Email:** `tworoots.travel.georgia@gmail.com`

Submitting an inquiry via WhatsApp or email does **not** confirm a booking.

---

## Post-Deploy Verification Checklist

1. Confirm both `great-experience-east-africa.html` and `kenya-10-days.html` are in the same directory level.
2. Verify bidirectional links between both pages and existing navigation anchors (`#kenya`, `#uganda`, `#tanzania`, `#zanzibar`, `#partner`, `#faq`, `#inquiry`).
3. Test `KA`, `EN`, `RU`, and `AR` language switchers (including RTL layout on Arabic).
4. Replace any placeholder media paths on `kenya-10-days.html` with authorized local Great Times Tours & Travel assets.
5. Verify mobile responsiveness and confirm Uganda, Tanzania, Zanzibar, FAQ, and the 4-step form remain intact.
