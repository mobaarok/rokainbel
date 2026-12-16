# Rokainbel Agency

We find local businesses in Riyadh that have no website, build a free demo website for each one, and pitch it to the owner.

Owner: Mobarok Hossain (مبارك حسين). Public contact on the site: WhatsApp +966 56 750 6579, email mobarok.rubel.h@gmail.com. His startup Lahjio (https://lahjio.com, a web app teaching Saudi Arabic to expats) is shown as portfolio work.

## Repo layout

- `index.html`: the Rokainbel homepage and portfolio (English and Arabic, modern white and cobalt design). Its job is to win clients: every new demo or project gets a case card in its "Work" section.
- `demos/<business-slug>/index.html`: one demo per business, as a single self-contained HTML file with no build step.
- `README.md`: the public list of demos. Add a row for every new demo.
- `assets/brand/`: the Rokainbel logo (SVG and PNG): cobalt #1f3dff tile, white R, coral #ff5a36 dot; wordmark in Space Grotesk Bold, outlined. Use these files, never redraw the logo.
- `CNAME`: holds `rokainbel.tech`. Don't delete it, or the custom domain disconnects.
- GitHub Pages serves `main` (root) at https://rokainbel.tech, so a demo lives at
  `https://rokainbel.tech/demos/<business-slug>/`. Domain registered at get.tech; DNS points to GitHub Pages (A records 185.199.108.153, .109.153, .110.153, .111.153; `www` CNAME to mobaarok.github.io).

## Finding leads

- The lead list is `private/riyadh-leads-no-website.csv`. It lists businesses and their phone numbers. It is committed, so it is public on GitHub and on rokainbel.tech.
- Columns: Priority (A best, B, C; W = only a social or booking link), Category, Business Name, Phone, Area, Google Rating, Reviews, Web Presence, Google Maps link, Status (empty until contacted; "Done: ..." once messaged), Demo (live demo link, if built), Contacted ("No", or "Yes (date)" once messaged).
- Don't save the lead list from Excel: Excel drops the leading 0 from phone numbers and turns ratings like 5.0 into 5. View it in Excel if you like, but close it without saving, and edit it as text.
- How to check a business: open its Google Maps place page (`https://www.google.com/maps/place/?q=place_id:<ID>&hl=en`). The website link is the element `a[data-item-id="authority"]`. Search result cards don't show it, so each listing has to be opened.
- Categories that usually have no website: AC technicians, small restaurants, small car rental offices, upholstery shops.
- **Skip tailors, barbershops, laundries and photo studios.** Don't add them to the lead list and don't build demos for them. Tailors, barbershops and laundries were removed from the list on 2026-12-10, photo studios on 2026-12-12.
- Categories that usually do: dental clinics, ladies' salons, cleaning companies, bakeries. Pitch these a redesign, not a first website.

## Rules for every demo

- Arabic and English, with a language toggle. **Arabic is the default**: the page loads in Arabic, right to left (`<html lang="ar" dir="rtl">`, `let L='ar'`), and the toggle switches to English.
- Use only real facts from the business's Google Maps listing: name, address, phone, hours, rating, review count, and the review topics Google counts.
- Photos: use the business's own photos from its Google Maps listing (hotlink the `lh3.googleusercontent.com` URL) and credit the uploader under each one. Google refuses some size suffixes for some photos (small originals) and throttles rapid requests (HTTP 429), so load photos through a fallback list of suffixes, as `demos/janadriah-workshop/` does with `SIZES` and `photo()`. Copying the photos into the repo would be more reliable. Instagram image links expire, so don't hotlink them.
- Never invent testimonials, awards or results. Don't copy review text.
- Prices are samples unless the owner gave them. Keep the banner at the top saying so.
- Booking goes to WhatsApp: a form that builds a `https://wa.me/966<number>?text=...` link. Show phone numbers as text too.
- Mobile first: the site must work at 360–400px wide.
- Each demo gets its own look, taken from the business's world (the Muskan salon uses rani pink, saffron and a henna mandala).

## Two copies of each demo

- **GitHub Pages copy** (this repo): can use a live Google Maps `<iframe>` and `tel:` links.
- **claude.ai private artifact copy**: the artifact sandbox blocks iframes and `window.open`, so that copy uses a drawn map card and a plain `<a href>` for the WhatsApp button. No local copy of the artifact version is kept; the copy in `demos/` is the only one in this repo.

## Demos so far

In the lead list (`private/riyadh-leads-no-website.csv`), the **Demo** column holds the live demo link for every business that has one. Fill it in for every new demo.

| Business | Folder | Status |
|---|---|---|
| Muskan Beauty Salon, Al Wizarat (ladies' salon, 053 986 8999) | `demos/muskan-beauty-salon/` | Live at https://rokainbel.tech/demos/muskan-beauty-salon/ and as a private artifact at https://claude.ai/artifact/8ZNgRc5vnAHDrCxRR3BB2R; messaged on WhatsApp, they do not need a website (2026-12-10) |
| Noble Smile Dental Clinic, Al Wurud (dental clinic, 011 249 4703 / 050 665 2425) | `demos/noble-smile-dental-clinic/` | Built 2026-12-10. Messaged on WhatsApp 2026-12-16, waiting for a reply. Pitch in `private/pitches/noble-smile-dental-clinic.md`. **If they decline, delete the demo** (folder, README row, homepage card) as the pitch file describes. Uses real photos hotlinked from the Google Maps listing (credited on the page). Instagram @noblesmile.0 lists WhatsApp as 050 655 2425, which differs from Google and the clinic sign (050 665 2425); the demo uses 050 665 2425. No artifact copy yet |
| Dr. Abdullah Sham Dental Clinic, Al Olaya (consultant dentist, 055 448 3895) | `demos/dr-abdullah-sham-dental-clinic/` | Built 2026-12-12. Messaged on WhatsApp 2026-12-16, waiting for a reply. Pitch in `private/pitches/dr-abdullah-sham-dental-clinic.md`. **If they decline, delete the demo** (folder, README row, homepage card and its `eTitle`/`eDesc`/`e3`/`e4` strings). Google lists the clinic as open 24 hours every day; the page says "as listed on Google Maps", so confirm with the doctor. Uses his own watermarked case photos from the Google Maps listing. A possible Instagram, @abdullahsham2026, is unconfirmed and not linked |
| Janadriah's Workshop (ورشة بصمة الجنادرية), Al Sina'iyah (automatic gearbox garage, 056 616 6944) | `demos/janadriah-workshop/` | Built 2026-12-12. Messaged on WhatsApp 2026-12-16, waiting for a reply. Pitch in `private/pitches/janadriah-workshop.md`. **If they decline, delete the demo** (folder, README row, homepage card, the `.shot.j` style and its `jTitle`/`jDesc`/`j3`/`j4` strings). The shop sign shows a second phone number that is cut off in the photo; the demo uses only the Google number |
| Golden Network Car Rental (الشبكة الذهبية لتأجير السيارات), Ad Dhubbat (car rental, 058 092 0404) | `demos/golden-network-car-rental/` | Built 2026-12-12, not yet shown to the owner. Pitch in `private/pitches/golden-network-car-rental.md`. **If they decline, delete the demo** (folder, README row, homepage card, the `.shot.g` style and its `gnTitle`/`gnDesc`/`gn3` strings). The Google listing is unclaimed, so every photo is from customers (credited). Several recent reviews complain about damage charges at return, so the page avoids claims about honesty |
| Prime Fitness Center, Al Murabba (gym, 055 512 3560) | `demos/prime-fitness-center/` | Built 2026-12-12, not yet shown to the owner. Pitch in `private/pitches/prime-fitness-center.md`. **If they decline, delete the demo** (folder, README row, homepage card, the `.shot.f` style and its `pfTitle`/`pfDesc`/`pf3`/`pf4` strings). The Google listing is unclaimed and has no hours or street address, so the page asks visitors to message for hours. Most photos are from the gym's own account, PRIME RIYADH. The Arabic name (برايم فتنس سنتر) is a transliteration, not from the listing |

## Next leads to build (priority A, no website)

Mashwi Singary restaurant, Kingdom Corner upholstery. Details are in the lead CSV.

## Pitches and pricing (in `private/`, but public)

Pitches and prices live in the `private/` folder. The folder is committed, so despite its name it is public on GitHub and on rokainbel.tech:

- `private/pitches/<business-slug>.md`: the WhatsApp pitch for each demo, in English and Arabic, signed Mobarok Hossain (مبارك حسين).
- `private/pricing.md`: standard prices and offers. Read it before writing a pitch.
