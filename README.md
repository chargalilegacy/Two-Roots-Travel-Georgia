# Two Roots International Advisory & Coordination

სტატიკური საერთაშორისო საკონსულტაციო და კოორდინაციის ვებპლატფორმა, რომელიც აერთიანებს მიმართულებების კვლევას, ბიზნეს- და ავიაციის კონსულტაციასა და რეგიონულ ინფორმაციას **საქართველოში, აღმოსავლეთ აფრიკასა და ახლო აღმოსავლეთში**.

- **Live URL (GitHub Pages):** `https://chargalilegacy.github.io/Two-Roots-Travel-Georgia/`
- **Secondary Portal:** `https://two-roots-mtskheta.github.io/two-roots-natakhtari-intl/`
- **East Africa Page:** `great-experience-east-africa.html`

---

## ძირითადი მიმართულებები (`#home`)

1. **Destination Advisory** — რეგიონული კვლევა და დაგეგმვის კონსულტაცია.
2. **Business Travel Advisory** — საქმიანი ვიზიტებისა და რეგიონული კონტექსტის კონსულტაცია.
3. **Corporate & MICE Advisory** — კვლევა და წინასწარი კოორდინაცია.
4. **International Partner Network** — ინფორმაცია დამოუკიდებელ ადგილობრივ მომწოდებლებზე.
5. **Private Aviation Advisory (`#charter`)** — ინფორმაცია, მოთხოვნებში დახმარება და კოორდინაცია დამოუკიდებელ ოპერატორებთან.
6. **Culture & Heritage Insights (`#tours`)** — საქართველოს კულტურული, ისტორიული და ლიტერატურული კონტექსტი (ჩარგალი, ყაზბეგი, სუფრა).
7. **Exclusive Experiences & Special Access (`#exclusive-experiences`)** — ინდივიდუალური კვლევა და წინასწარი კოორდინაცია უფლებამოსილ ადგილობრივ ოპერატორებთან:
   - ვერტმფრენით ფრენა და საჰაერო გამოცდილებები
   - კერძო იახტა და საზღვაო გამოცდილებები (ინდოეთის ოკეანე, ხმელთაშუა ზღვა)
   - განსაკუთრებული ბუნებრივი თავგადასავლები
   - სპორტული თევზაობა (ინდოეთის ოკეანე: კენია, ტანზანია, ზანზიბარი; ვიქტორიას ტბა: კენია, უგანდა, ტანზანია)

---

## ტექნიკური სტრუქტურა

- **ფორმატი:** Single-file სტატიკური `index.html` (CSS + Vanilla JS, სერვერული ბაზის გარეშე).
- **ენები:** `KA` (ნაგულისხმევი), `EN`, `RU` — დინამიკური გადართვით (`UI_STRINGS`, `hreflang`, `alt` და `meta` ტეგების განახლებით).
- **მოთხოვნების მარშრუტიზაცია (`#booking`):**
  - დინამიკური დამატებითი ველები `Sport Fishing & Fishing Expeditions` არჩევისას.
  - `ECOSYSTEM_INTEGRATION.contactEndpoint` (Cloudflare Worker — საჭიროებისამებრ ჩასასმელი URL).
  - სარეზერვო არხები: **WhatsApp** (`+995 599 42 67 82`) და **Email** (`mailto:tworoots.travel.georgia@gmail.com`).

---

## რეპოზიტორიის ფაილები (მოლოდინი)

```text
├── index.html
├── great-experience-east-africa.html
├── README.md
├── Screenshot_20261130_091925_ChatGPT.jpg
├── Screenshot_20261209_000414_ChatGPT.jpg
├── Screenshot_20261211_005721_Chrome.jpg
├── Greattimes-Travel_20261222_3.mp4
└── file_*.png / Screenshot_*.jpg   # სექციების ვიზუალური აქტივები
