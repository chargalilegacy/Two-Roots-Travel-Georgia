# Two Roots Travel Georgia

ვებ-პლატფორმა **Two Roots Travel Georgia**-სთვის (`index.html`) და აღმოსავლეთ აფრიკის დამოუკიდებელი მარშრუტის გვერდი (`great-experience-east-africa.html`) — მოიცავს შემომყვან ტურიზმს საქართველოში (`#tours`), საერთაშორისო მიმართულებებს ახლო აღმოსავლეთსა და აფრიკაში (`#outbound`), აღმოსავლეთ აფრიკის სრულ პროგრამას (`great-experience-east-africa.html`), კერძო ავიაციას (`#charter`), ავტორისეული პოსტების სექციას (`#news`), მოთხოვნისა და დაჯავშნის ფორმას (`#booking`) და პირდაპირ კონტაქტს (`#contact`).

- **Live Site:** https://chargalilegacy.github.io/Two-Roots-Travel-Georgia/
- **East Africa Page:** https://chargalilegacy.github.io/Two-Roots-Travel-Georgia/great-experience-east-africa.html
- **Repository:** https://github.com/chargalilegacy/Two-Roots-Travel-Georgia

## ძირითადი გვერდები და ფუნქციონალი

- **ორენოვანი ინტერფეისი (`index.html` — KA / EN):** სრული გადართვა ქართულ და ინგლისურ ენებს შორის (`setLanguage()`), მათ შორის მთავარ ნავიგაციაზე, `#news` სექციასა და ბარათის ღილაკებზე.
- **საქართველო (`#tours`):** ინდივიდუალური მარშრუტების (ჩარგალი და ვაჟა-ფშაველა, ყაზბეგი და მთის ხედები, ტრადიციული სუფრა და კულტურა) და გამორჩეული აქტივობების (ცხენებით გასეირნება, ჯომარდობა და ხეობები, ინდივიდუალური მარშრუტები) ბარათები დაჯავშნის ფორმაში ავტომატური ჩასმით (`data-preset`).
- **საერთაშორისო მიმართულებები (`#outbound`):** 3 საყრდენი ბლოკი (საფარი და ბუნება, უდაბნო და თანამედროვეობა, ადგილობრივი მხარდაჭერა) და 6 მიმართულების ბარათი (კენია, უგანდა, ტანზანია, ეგვიპტე, დუბაი, იორდანია).
- **აღმოსავლეთ აფრიკა (`great-experience-east-africa.html`):**
  - დამოუკიდებელი ოთხენოვანი გვერდი (ქარ / EN / РУС / عربي RTL მხარდაჭერით).
  - სექციები: Hero, **Kenya** (10-დღიანი საორიენტაციო მარშრუტი), **Uganda**, **Tanzania**, **Zanzibar**, ადგილობრივი პარტნიორი (**Great Times Tours & Travel**), FAQ და მრავალეტაპიანი მოთხოვნის ფორმა WhatsApp/Email გაგზავნით.
  - პირდაპირი ბმული დამატებულია როგორც `index.html`-ის მთავარ მენიუში (`#mainNav`), ისე `#news` სექციის ბარათზე.
- **კერძო ავიაცია (`#charter`):** ჩარტერის კოორდინაცია, სახმელეთო ტრანსფერები და მრავალპუნქტიანი მარშრუტები პირდაპირი საკონტაქტო ბლოკით.
- **ავტორისეული პოსტები / Editor's Travel Selection (`#news`):**
  - რჩეული პუბლიკაცია: **აღმოსავლეთ აფრიკის დიდი თავგადასავალი (GREAT EXPERIENCE EAST AFRICA)** — კენია • უგანდა • ტანზანია • ზანზიბარი.
  - ბარათის ღილაკები (**„სრული ტექსტის წაკითხვა“** და **„გვერდზე გაშლა“**) პირდაპირ გადადიან `great-experience-east-africa.html`-ზე.
  - **„მარშრუტის დაჯავშნა“** ბმული ავტომატურად ავსებს მიმართულებას `#booking` ფორმაში (`applyPresetToBooking()`).
- **მოთხოვნა და დაჯავშნა (`#booking`):** Cloudflare Worker-ის (`ECOSYSTEM_INTEGRATION.contactEndpoint`), WhatsApp-ისა (`#btnWhatsapp`) და ელფოსტის (`#btnEmail`) ინტეგრაცია ანტი-სპამ honeypot ველით (`#websiteTrap`).
- **ეკოსისტემა და პარტნიორები:** ბმულები **Chargali Legacy**, **Two Roots Natakhtari**, **Chargali Select** და **Great Times Tours & Travel** (`https://greattimestravel.co.ke/`) გვერდებზე.

## ცვლილებების ისტორია

- `index.html`-ის მთავარ მენიუში (`#mainNav`) დაემატა **„აღმოსავლეთ აფრიკა“ / “East Africa”** ბმული, რომელიც გადადის `great-experience-east-africa.html`-ზე.
- `#news` (**Editor's Travel Selection**) სექციიდან ამოღებულია მოდალი (`#detailModal`) და გვერდზე გასაშლელი ბლოკი (`#eastAfricaArticleDrawer`); ბარათის **„სრული ტექსტის წაკითხვა“** და **„გვერდზე გაშლა“** ღილაკები გადაკეთდა პირდაპირ ბმულებად (`<a href="great-experience-east-africa.html">`).
- `UI_STRINGS`-ში (KA / EN) დაემატა `nav_ea` თარგმანი და `EDITORIAL_FEATURES`-ში მიეთითა `url: EAST_AFRICA_PAGE`.
