# Two Roots — International Advisory, Coordination & Exclusive Experiences

Independent travel, destination, business and aviation advisory platform connecting **Georgia**, **East Africa**, and **the Middle East**, with dedicated sections for **Exclusive Experiences & Special Access** (helicopter flights, private yachts, nature expeditions, and sport fishing).

- **Live Site (GitHub Pages):** `https://chargalilegacy.github.io/Two-Roots-Travel-Georgia/`
- **Languages:** Georgian (`KA`), English (`EN`), Russian (`RU`)
- **Contact Email:** `tworoots.travel.georgia@gmail.com`
- **WhatsApp / Phone:** `+995 599 42 67 82`

---

## Key Sections & Features

- **Advisory Pillars (`01–07`):** Destination Advisory, Business Travel Advisory, Corporate & MICE Advisory, International Partner Network, Private Aviation Advisory, Culture & Heritage Insights, and Exclusive Experiences & Special Access.
- **Georgia Overview (`#tours`):** Chargali & Vazha-Pshavela, Kazbegi & Mountain Regions, Traditional Supra, plus third-party activity notes.
- **International Destinations (`#outbound`):** Kenya, Uganda, Tanzania, Egypt, Dubai / UAE, and Jordan.
- **Private Aviation Advisory (`#charter`):** Informational overview and preliminary enquiry assistance (non-operator disclaimer).
- **Exclusive Experiences (`#exclusive-experiences`):**
  - `01` Helicopter Experiences
  - `02` Private Yacht & Marine Experiences (`file_1798916646999.jpg`)
  - `03` Exclusive Nature & Adventure
  - `04` Sport Fishing — Indian Ocean & Lake Victoria (`file_1798916517835.jpg`) with dynamic fishing parameters inside the consultation form.
- **Editorial Selection (`#news`):** Links to `great-experience-east-africa.html`.
- **Consultation Form (`#booking`):** Supports client-side validation, honeypot trap, optional Cloudflare Worker endpoint (`ECOSYSTEM_INTEGRATION.contactEndpoint`), WhatsApp deep-link, and `mailto:` fallback.

---

## Repository Media Assets (Referenced in `index.html`)

| Asset File | Usage |
| :--- | :--- |
| `Screenshot_20261130_091925_ChatGPT.jpg` | Header & Ecosystem logo |
| `Screenshot_20261209_000414_ChatGPT.jpg` | Hero banner, Charter hero & Contact video poster |
| `file_1798916646999.jpg` | `02` Private Yacht & Marine Experiences |
| `file_1798916517835.jpg` | `04` Sport Fishing (Indian Ocean & Lake Victoria) |
| `Greattimes-Travel_20261222_3.mp4` | East Africa / Kenya destination video |

---

## Configuration

Update `ECOSYSTEM_INTEGRATION.contactEndpoint` inside `<script>` in `index.html` when wiring the form to a Cloudflare Worker:

```javascript
const ECOSYSTEM_INTEGRATION = {
  contactEndpoint: "[https://your-worker.workers.dev/contact](https://your-worker.workers.dev/contact)",
  directionRouting: {
    "Destination Research": "advisory-destination",
    "Business Travel Advisory": "advisory-business",
    "Corporate & MICE Advisory": "advisory-mice",
    "Private Aviation Advisory": "advisory-aviation",
    "Helicopter Experiences": "advisory-helicopter",
    "Private Yacht & Marine Experiences": "advisory-yacht-marine",
    "Exclusive Nature & Adventure": "advisory-nature-adventure",
    "Sport Fishing & Fishing Expeditions": "advisory-sport-fishing",
    "Cultural & Heritage Insights": "advisory-culture",
    "Regional Business Connections": "advisory-connections"
  }
};
