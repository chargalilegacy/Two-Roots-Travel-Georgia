# Two Roots Travel Georgia

ერთიანი ვებ-პლატფორმა **Two Roots Travel Georgia**-სთვის — მოიცავს შემომყვან ტურიზმს საქართველოში, გამყვან მარშრუტებს ახლო აღმოსავლეთსა და აფრიკაში (კენია, უგანდა, ტანზანია, ეგვიპტე, დუბაი, იორდანია) და კერძო ავიაციის ჩარტერული რეისების კოორდინაციას.

## ძირითადი სექციები და ფუნქციონალი

* **ორენოვანი ინტერფეისი (`KA` / `EN`):** სრული გადართვა ქართულ და ინგლისურ ენებს შორის (`dir="ltr"`).
* **სამი ძირითადი მიმართულება:**
  * **საქართველო (`#tours`):** ჩარგალი და ვაჟა-ფშაველა, ყაზბეგი, ტრადიციული სუფრა, ცხენებით გასეირნება, ჯომარდობა და ინდივიდუალური მარშრუტები.
  * **ახლო აღმოსავლეთი და აფრიკა (`#outbound`):** რეგიონული მიმართულებები და სწრაფი გადასვლა დაჯავშნის ფორმაში არჩეული ქვეყნით.
  * **კერძო ავიაცია (`#charter`):** ჩარტერის კოორდინაცია, სახმელეთო ტრანსფერები, მრავალპუნქტიანი მარშრუტები და დინამიკური ველები (`ფრენის მარშრუტი`, `მგზავრები`) დაჯავშნის ფორმაში.
* **6-საათიანი სიახლეების ფანჯარა (`#news`):**
  * `Unified Feed Stand-By · 6h Cycle` სტატუსი და ავტომატური 6-საათიანი (`6 * 60 * 60 * 1000` ms) სინქრონიზაცია + ხელით განახლების ღილაკი (`Refresh / განახლება`).
  * კატეგორიების ფილტრები (`All / ყველა`, `Georgia / საქართველო`, `Middle East & Africa / ახლო აღმოსავლეთი და აფრიკა`, `Private Aviation / კერძო ავიაცია`).
  * ლოკალური ჩანაწერების დამატება და წაშლა `localStorage`-ში (`twoRootsTravelNews_v2`), პლუს 6-საათიანი დისტანციური ფიდის ქეში (`twoRootsTravelNewsCache_6h_v1`).
* **მოთხოვნები და დაჯავშნა (`#booking`):** მხარდაჭერა **Cloudflare Worker**-ის (`btnWorker`), **WhatsApp**-ის (`btnWhatsapp`) და **ელფოსტის** (`btnEmail`) გზით.
* **ეკოსისტემა და პარტნიორები (`.ecosystem`):** ბმულები **Chargali Legacy**, **Two Roots Natakhtari**, **Chargali Select** და **Great Times Tours & Travel** (`Screenshot_20261211_005721_Chrome.jpg`).

## კონფიგურაცია (`ECOSYSTEM_INTEGRATION`)

`index.html`-ის `<script>` ბლოკში შეგიძლიათ ჩასვათ თქვენი Endpoint-ები:

```javascript
const ECOSYSTEM_INTEGRATION = {
  contactEndpoint: "[https://YOUR-WORKER-SUBDOMAIN.workers.dev/](https://YOUR-WORKER-SUBDOMAIN.workers.dev/)",
  newsFeedEndpoint: "https://YOUR-FEED-ENDPOINT/news-6h.json",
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
