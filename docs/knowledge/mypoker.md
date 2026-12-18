# Mypoker: სესიის შეჯამება
(handover, დაწერილია 2026-12-18 git ისტორიიდან და README-დან. წყარო: `/opt/projects/knowledge/_src/Mypoker`.)

## 0. პროექტის ბარათი
- **Repo:** `easyvibesuxui-sketch/Mypoker`. ბრენჩები `claude/lucid-ride-ki96s1` და `main` ერთსა და იმავე commit-ზე დგას (HEAD `7565fa8`). განსხვავება 0 commit-ია. სხვა ბრენჩი არ არის.
- **ისტორია:** 19 commit, `0ca782b` (2026-10-13) → `7565fa8` (2026-12-08). ძირითადი სამუშაო 13 და 18 ოქტომბერს გაკეთდა.
- **PR:** არ არის (`refs/pull/*` ცარიელია, merge commit-ები არ ჩანს).
- **Live:** https://easyvibesuxui-sketch.github.io/Mypoker/ (GitHub Pages, `.github/workflows/pages.yml`; `curl` → 200, `catalog.html`-იც 200).
- **Stack:** სტატიკური HTML + CSS + vanilla JS, build არ აქვს. ანიმაცია: GSAP, ScrollTrigger, Flip, Lenis (ლოკალურად, `assets/vendor/`). ფონტები Google Fonts-იდან: Archivo, IBM Plex Mono, Noto Sans Georgian. სურათები და ვიდეო Kling AI-თაა გაკეთებული.
- **გაშვება:** build არ სჭირდება. ნებისმიერი სტატიკური სერვერი, მაგ. `python3 -m http.server 8000`. Deploy ავტომატურია: push `main`-ზე ან `claude/lucid-ride-ki96s1`-ზე. ავტომატური ტესტები არ არის.
- **დიზაინის ასლი:** `/opt/projects/knowledge/artifacts/` ქვეშ Mypoker-ის ცალკე ასლი არ არის.

## 1. მიზანი
უცნობია; კოდიდან ჩანს, რომ ეს არის mypoker.ge-ს (პოკერის აღჭურვილობის და სამაგიდო თამაშების ქართული მაღაზია) რედიზაინი. README-ს სათაურია „mypoker.ge — redesign“. Commit-ებში წერია, რომ სტილი აღებულია „reference video“-დან და ძველი გვერდის screenshot-იდან. რა ვიდეო იყო და ვინ მისცა, უცნობია. შეკვეთა კლიენტისგან იყო თუ პირადი კონცეპტი, უცნობია.

## 2. რა გაკეთდა
ორი გვერდი:
- `index.html` (მთავარი): texture-grid hero (15 მაკრო ტექსტურა 5×3 ბადეში, hover-ზე ფერადდება და პროდუქტზე გადადის; wordmark „MyPoker.ge / მაიპოკერი“ glitch ეფექტით) · draggable „LOG“ ველი · Game Night Chain (particle dissolve) · lime-smoke Effects ვიდეო · All-in parallax კოლაჟი ვერტიკალური ვიდეოთი · Setup Archives · Table Kit ლეიბლები · flashlight Game Procedures.
- `catalog.html` (კატალოგი): sticky ფილტრის ზოლი (კატეგორიის ტაბები აიკონებით, Filters დიალოგი: ფასი, შეთავაზებები, დალაგება; სწრაფი ფილტრები: ფასდაკლება, უფასო მიტანა, ბესტსელერი, ახალი; ძებნა), Flip ანიმაციით ბადე, quick view, კალათა და შეკვეთის ფორმა.
- 17 პროდუქტი, 2 მთავარი კატეგორია (პოკერი; სამაგიდო თამაშები) ქვეკატეგორიებით. ფასები ლარში.
- ორი ენა: ქართული (ნაგულისხმევი) და ინგლისური.
- Footer-ში ლინკი „Designed & built by Nodari Khomeriki“ (`7565fa8`).

ფაილები: `index.html`, `catalog.html`, `css/base.css` (tokens, HUD, კალათა), `css/home.css`, `css/catalog.css`, `js/products.js` (კატეგორიები და პროდუქტები; ფასი და სახელი აქ იცვლება), `js/common.js` (ენა, კალათა, Lenis + ScrollTrigger), `js/home.js`, `js/catalog.js`, `assets/img/*` (webp), `assets/video/*` (3 mp4 + poster, ~2 MB). `assets/` სულ ~4 MB.

ძირითადი commit-ები: `0ca782b` პირველი რედიზაინი (ნათელი lime) · `224c195` mypoker.ge-ს მაღაზიის გვერდი reference ვიდეოს სტილში, Kling ფოტოები, Pages workflow · `78fee42` მთავარი და კატალოგი სცენა-სცენა ვიდეოს მიხედვით, კატალოგი ცალკე გვერდზე · `b045542` texture-grid hero · `32bf8b6` ნომრების ნაცვლად სახელები, lime → ზეთისხილისფერი · `cbdca78` sage პალიტრა · `ff351a3` კატალოგი e-commerce pattern-ებზე · `7394c8b`, `3ebcb48` Airbnb-ს სტილის ბარათები და ფილტრები · `5b4c0da` CSS/JS ვერსიონირება deploy-ზე · `588ac8f` Tabler Icons · `cd1df5c`, `6f38caf` მობილურის გასწორებები.

## 3. გადაწყვეტილებები
- სტილი reference ვიდეოს მიჰყვება: შავი/თეთრი/lime, condensed grotesk სათაურები, mono ლეიბლები, hairline ხაზები (`css/base.css`-ის კომენტარი).
- ნეონის lime შეიცვალა მუქი ზეთისხილისფრით (`32bf8b6`), მერე უფრო მშვიდი sage-ით (`cbdca78`). სუფთა შავის ნაცვლად რბილი ink, თბილი „bone“ ფონი.
- საიტზე ციფრული მარკერები (01/02, FIG., STEP) ამოიღეს, მათ ნაცვლად სახელები და კატეგორიებია (`32bf8b6`).
- ლოგო, ენის გადამრთველი და კალათა ფონის გარეშეა. ფერს (მუქს ან თეთრს) იმის მიხედვით ირჩევს, რა ზედაპირზეა.
- კატალოგი გადაკეთდა ცნობილ e-commerce pattern-ებზე: Airbnb-ს სტილის ბარათები (კალათის ღილაკი სურათზე), ერთი Filters ღილაკი დიალოგით, ტელეფონზე bottom sheet.
- ხელით დახატული SVG აიკონები ცუდად ჩანდა, შეიცვალა Tabler Icons-ით (MIT, inline).
- ბარათის თეგები სპეციფიკაციის ნაცვლად თამაშის სიტყვებია (poker, joker, nardi, gift...), ძებნაც მათზე მუშაობს (`7258073`).
- „/“ ძებნის მალსახმობი მუშაობს, მაგრამ მინიშნება ამოიღეს, რადგან მყიდველისთვის ზედმეტი იყო (`6de1d32`).
- Pages ასეტებს 10 წუთით ქეშავს. ამიტომ deploy-ისას ყველა ლოკალურ CSS/JS ლინკს ემატება `?v=<commit>` (`5b4c0da`).
- ბიბლიოთეკები ლოკალურადაა, CDN-ის გარეშე.
- რატომ ეს მაღაზია და რა ბრენდის წესები აქვს, უცნობია.

## 4. ტექნიკური დეტალები
- Tokens (`css/base.css`): `--ink #151714`, `--bone #fafaf7`, `--paper #efefeb`, `--lime #aab47e` (სახელი lime-ია, ფერი sage), `--olive #6b7549`, `--red #c4303b` (ზარის CTA), `--grey #878b83`; ფონტები `--f-display` Archivo (font-stretch 68%, 800), `--f-mono` IBM Plex Mono, `--f-text` Noto Sans Georgian; `--g clamp(12px,1.4vw,22px)`; ანიმაციის ხანგრძლივობა 100–300ms, `--ease-out cubic-bezier(.16,1,.3,1)`.
- Breakpoint-ები: 1100, 900, 760px. `prefers-reduced-motion` მხარდაჭერილია, `:focus-visible` outline და skip-link არის.
- `window.MP` (`js/common.js`): ენა და კალათა `localStorage`-შია (`mp-lang`, `mp-cart`). თარგმანი `data-t` ატრიბუტებით.
- კატალოგი: `?p=<id>` პირდაპირ ხსნის პროდუქტის quick view-ს. Escape ხურავს დიალოგებს.
- შეკვეთა: ფორმა ამოწმებს სახელს, ტელეფონს (მინ. 9 ციფრი) და მისამართს, აჩვენებს დადასტურებას და ასუფთავებს კალათას. მონაცემი არსად იგზავნება.
- Pages workflow: ფაილებს `_site`-ში აკოპირებს (`index.html catalog.html css js assets`), ამატებს `.nojekyll`-ს, `sed`-ით სვამს `?v=` ვერსიას. ფაილი თუ აკლია, job ვარდება (`b577f4a`).
- Backend არ არის.

## 5. რა დარჩა
- შეკვეთა არსად იგზავნება. საჭიროა email-ზე, CRM-ზე ან მაღაზიის backend-ზე მიერთება (README, „Not wired yet“).
- ძველი გვერდის screenshot-ზე რაც არ ჩანდა, ის პროდუქტები placeholder-ია (README). რომელია რეალური, უცნობია.
- ზარის ღილაკის ტელეფონის ნომერი კოდშია; რეალურია თუ არა, უცნობია.
- რეალურ mypoker.ge-ზე გადატანა, დომენი და კლიენტის დასტური: უცნობია.
- `js/products.js`-ის კომენტარი წერს `assets/img/products/`-ს, სურათები კი `assets/img/p/`-შია.

## 6. ტერმინები
HUD — ზედა ფიქსირებული ზოლი (ლოგო, კატალოგი, ენა, კალათა, ზარი). Quick view — პროდუქტის სწრაფი ფანჯარა კატალოგიდან გაუსვლელად. Bottom sheet — ქვემოდან ამოსული ფანჯარა ტელეფონზე. Flip — GSAP-ის ანიმაცია, ბადის ელემენტები ახალ ადგილზე გლუვად გადადის. Lenis — გლუვი სქროლის ბიბლიოთეკა. ScrollTrigger — GSAP-ის სქროლზე მიბმული ანიმაცია. Toast — მოკლე შეტყობინება („კალათაშია“). Sage — მომწვანო-ნაცრისფერი ტონი. ნარდი — backgammon. ლარი (GEL, ₾) — ფასის ვალუტა.
