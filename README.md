# Chargali Legacy — ჩარგალი ლეგასი (`chargali-legacy-`)

ვებ-პლატფორმა **Chargali Legacy**-ისთვის (`https://chargalilegacy.github.io/chargali-legacy-/`) — დამოუკიდებელი კერძო განვითარების ინიციატივა ფშავში, სოფელ ჩარგალში (დუშეთის მუნიციპალიტეტი, მცხეთა-მთიანეთი, საქართველო; კოორდინატები: `42.3295032, 44.9232883`), რომელიც მოიცავს საკოტეჯე/საინვესტიციო შეთავაზებას, გრძელვადიან ხედვას, რაზიკაშვილების საგვარეულო არქივს, ლიტერატურულ ინიციატივას და 6-საათიანი სინქრონიზაციის სიახლეების მოდელს[span_1](start_span)[span_1](end_span).

## ძირითადი სექციები და ფუნქციონალი

* **ორენოვანი ინტერფეისი (`ქართული` / `English`):** სრული გადართვა ქართულ (`#lang-ka`) და ინგლისურ (`#lang-en`) ვერსიებს შორის (`setLang('ka' | 'en')`)[span_2](start_span)[span_2](end_span).
* **ჰერო სექცია:** ლოგო (`1.png`), პროექტის აღწერა და 3 ძირითადი მაჩვენებელი (`~1 200 მ / m` ზღვის დონიდან, `~80 კმ / km` თბილისიდან, `~200 მ² / m²` საკოტეჯე ნაკვეთები — I ეტაპი)[span_3](start_span)[span_3](end_span).
* **01 • პროექტის შესახებ / ABOUT THE PROJECT:** ჩარგლის ლოკაცია, მდინარე ჩარგალულა (ჩარგლულა), ბუნებრივი გარემო, კოორდინატები და ხედვის სამი მიმართულება[span_4](start_span)[span_4](end_span).
* **02 • პირველი ეტაპი / PHASE I:** ~200 მ² საკოტეჯე საინვესტიციო შეთავაზების პირობები და ბანერი (`2.jpg`)[span_5](start_span)[span_5](end_span).
* **03 • გრძელვადიანი ხედვა და სტრატეგია / LONG-TERM VISION:** 6 მიმართულების ბარათი (`.grid-2` / `.mini-card`), მათ შორის განთავსება და მთის სტუმართმოყვარეობა, ბუნებაზე დაფუძნებული ტურიზმი და რეკრეაცია, ოჯახური ისტორია და ლიტერატურა, ადგილობრივი პროდუქტები, პარტნიორობა და ინვესტიცია, ასევე ბოწახის მიმართულება[span_6](start_span)[span_6](end_span).
* **04 • ისტორია და საგვარეულო მეხსიერება / HERITAGE & FAMILY MEMORY:** რაზიკაშვილების საგვარეულო არქივი, გენეალოგიური ხაზი (`IMEDA` → `BERO` → `NADIRA'S BRANCH` → `NADIRA` → `GRIGOL` → `TAMARA “KRAZANA”` → `DIANA`) და საარქივო სურათები (`file_000000003ed08246a7b71a0e8b4e0c7c.png`, `IMG-20260524-WA0040.jpg`)[span_7](start_span)[span_7](end_span).
* **05 • ჩარგლის პანორამა და ბუნება / CHARGALI PANORAMA & NATURE:** ფოტოები ჩარგლიდან და ფშავის მთებიდან (`3.jpg`, `4.jpg`)[span_8](start_span)[span_8](end_span).
* **06 • ლიტერატურული ინიციატივა / LITERARY INITIATIVE:** ვახტანგ იმერლიშვილის ნარატიული ადაპტაციები ვაჟა-ფშაველას ნაწარმოებების მიხედვით — *„სტუმარ-მასპინძელი“ / „Host and Guest“* და *„შვლის ნუკრის ნაამბობი“ / „The Fawn’s Tale“* ქართულ, ინგლისურ და არაბულ გამოცემებზე ბმულებით[span_9](start_span)[span_9](end_span).
* **07 • სიახლეები / NEWS:**
  * `.feed-cycle-box`: `Unified Feed Stand-By · 6h Cycle` ბეიჯი, `ბოლო სინქრონიზაცია` / `შემდეგი 6h ციკლი` დროის მაჩვენებელი (12-საათიანი ფორმატით) და `განახლება (6h Sync)` ღილაკი (`triggerSixHourSync(true)`), 6-საათიანი (`6 * 60 * 60 * 1000` ms) ციკლით (`chargaliLegacySubFeedCycle_6h_v2`)[span_10](start_span)[span_10](end_span).
  * `.feed-standby-card`: სტატუსის ბლოკი დამტკიცებული ჩანაწერების ლოდინის შესახებ (წყაროები: UN Tourism, World Bank, AfDB, UNCTAD, UN, ITC და ოფიციალური ტურიზმის უწყებები; კატეგორიები A/B/C)[span_11](start_span)[span_11](end_span).
  * სიახლეების ფორმები (`#newsForm-ka`, `#newsForm-en`), წაშლის ღილაკი და ლოკალური შენახვა `localStorage`-ში (`chargaliLegacyNews_v2`)[span_12](start_span)[span_12](end_span).
* **კონტაქტი და ოფიციალური არხები:** ლოკაცია, კოორდინატები (`42.3295032, 44.9232883`), ტელეფონი/WhatsApp (`+995 599 42 67 82`), Google Maps, ელფოსტა (`chargalilegacy@gmail.com`), Official Blog (`https://chargali-legacy.blogspot.com/`), Chargali Legacy Hub (`https://chargalilegacy.github.io/`) და Chargali Select (`https://chargalilegacy.github.io/chargali-select/`)[span_13](start_span)[span_13](end_span).

## ფაილები და აქტივები

პროექტი იყენებს `index.html` ფაილს და იმავე დირექტორიაში განთავსებულ აქტივებს[span_14](start_span)[span_14](end_span):
* `1.png` — Chargali Legacy-ის ლოგო
* `2.jpg` — Investment & Partnership ბანერი
* `file_000000003ed08246a7b71a0e8b4e0c7c.png` — The Razikashvili Family Archive & Genealogy
* `IMG-20260524-WA0040.jpg` — საგვარეულო ფოტოარქივი
* `3.jpg` — სოფელი ჩარგალი — ვაჟაობა
* `4.jpg` — ჩარგლის მთის ფერდობები და ბუნება

## გაშვება და გამოქვეყნება

1. განათავსეთ `index.html` და ზემოთ ჩამოთვლილი სურათები ერთ საქაღალდეში[span_15](start_span)[span_15](end_span).
2. გამოაქვეყნეთ **GitHub Pages**-ის საშუალებით (`Settings → Pages → Deploy from a branch`)[span_16](start_span)[span_16](end_span).

## კონტაქტი

* **ლოკაცია:** სოფელი ჩარგალი, ფშავი, დუშეთის მუნიციპალიტეტი, მცხეთა-მთიანეთი, საქართველო (`42.3295032, 44.9232883`)[span_17](start_span)[span_17](end_span)
* **ტელეფონი / WhatsApp:** `+995 599 42 67 82`[span_18](start_span)[span_18](end_span)
* **ელფოსტა:** `chargalilegacy@gmail.com`[span_19](start_span)[span_19](end_span)
* **ოფიციალური ბლოგი:** `https://chargali-legacy.blogspot.com/`[span_20](start_span)[span_20](end_span)
