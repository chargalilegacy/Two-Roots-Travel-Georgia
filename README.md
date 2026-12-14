# Two Roots Travel Georgia

Web application for **Two Roots Travel Georgia**, bringing together three core directions under one brand:

1. **Georgia (Inbound):** Curated journeys across Georgia (Chargali & Vazha-Pshavela, Kazbegi & Mountain Vistas, Traditional Supra & Culture) plus signature activities (Mountain Horseback Rides, River & Gorge Adventures, Custom Multi-Day Routes).
2. **International (Outbound):** Tailored itineraries across the Middle East and Africa (Kenya, Uganda, Tanzania, Egypt, Dubai, Jordan) with local support or an accompanying representative.
3. **Private Aviation:** Charter coordination, ground transfers, and multi-stop itineraries.

---

## Key Features

* **Bilingual Interface (`KA` / `EN`):** Switch between Georgian (`ka`) and English (`en`) in `dir="ltr"` mode without RTL layout shifts.
* **News Window (`#news`):** Supports adding and deleting local announcements (`localStorage` key: `twoRootsTravelNews_v2`) as well as loading remote items from a configured JSON endpoint (`newsFeedEndpoint`).
* **Inquiry & Booking Form (`#booking`):**
  * Conditional fields for **Private Aviation Charter** (`f_route`, `f_pax`).
  * Required field validation (`Name`, `Contact`, `Direction`) and honeypot anti-spam field (`websiteTrap`).
  * Three submission options: **Cloudflare Worker** (`btnWorker`), **WhatsApp** (`btnWhatsapp`), and **Email** (`btnEmail`).

---

## Project Structure & Media Assets

Place `index.html` and the image files in the same directory when hosting on GitHub Pages or any static server:

* `Screenshot_20261130_091925_ChatGPT.jpg` — Brand & ecosystem logo
* `Screenshot_20261209_000414_ChatGPT.jpg` — Hero & Private Aviation banner
* `Screenshot_20261201_192622_Gallery.jpg` — Chargali & Vazha-Pshavela
* `Screenshot_20261106_164300_ChatGPT.jpg` — Kazbegi & Mountain Vistas
* `file_00000000d518820e9dc464b24bda4ee4.png` — Traditional Supra & Culture
* `file_0000000063d4821195e5cd40c747a1d5.png` — Mountain Horseback Rides
* `file_0000000014408211b33bac4432c295f6.png` — River & Gorge Adventures
* `Screenshot_20261204_224628_Facebook.jpg` — Custom Multi-Day Routes
* `file_00000000f1a08211803ee8b1c248bcfe.png` — International / Outbound banner
* `file_0000000077b482118434acc202ad1e5d.png` — Safari & Nature / Kenya
* `file_00000000311482119bb9a60fa70fd6ab.png` — Uganda (with fallback to Kenya image)
* `file_000000009090821195a8fd0b1d17a9ba.png` — Tanzania
* `file_0000000052b48211a97b172d076c2c96.png` — Egypt
* `file_00000000e4b482119c3bd53e837c4a6c.png` — Desert & Modernity / Dubai
* `file_00000000a33c8211894fcb81bf6c32e8.png` — Jordan (with fallback to Dubai image)
* `file_000000001e6c821185f5e20e6c84b855.png` — Charter Coordination
* `Screenshot_20261209_000150_ChatGPT.jpg` — Local Support & Ground Transfers
* `file_00000000280c8211b8f37d230afa1ca9.png` — Multi-Stop Itineraries
* `file_000000000f1082119dbb6fe2ac5ca8ed.png` — Personal Planning
* `file_000000002440821182a57a0f5cd3e01b.png` — Trusted Network
* `file_0000000029c08211a896d6181f64331f.png` — Booking section visual

---

## Configuration (`ECOSYSTEM_INTEGRATION`)

In `index.html`, update the `ECOSYSTEM_INTEGRATION` object inside `<script>`:

```javascript
const ECOSYSTEM_INTEGRATION = {
  contactEndpoint: "[https://ecosystem-contact.your-subdomain.workers.dev](https://ecosystem-contact.your-subdomain.workers.dev)",
  newsFeedEndpoint: "",
  directionRouting: {
    "Georgia — Inbound": "two-roots-georgia",
    "Middle East & Africa — Outbound": "two-roots-outbound",
    "Kenya": "two-roots-kenya",
    "Uganda": "two-roots-uganda",
    "Tanzania": "two-roots-tanzania",
    "Egypt": "two-roots-egypt",
    "Dubai": "two-roots-dubai",
    "Jordan": "two-roots-jordan",
    "Private Aviation Charter": "private-aviation"
  }
};
