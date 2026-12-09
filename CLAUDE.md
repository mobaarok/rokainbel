# Rokainbel Agency

We find local businesses in Riyadh that have no website, build a free demo website for each one, and pitch it to the owner.

## Repo layout

- `demos/<business-slug>/index.html`: one demo per business, as a single self-contained HTML file with no build step.
- `README.md`: the public list of demos. Add a row for every new demo.
- The site is served by GitHub Pages from `main` (root), so a demo lives at
  `https://mobaarok.github.io/rokainbel-agency/demos/<business-slug>/`.

## Finding leads

- The lead list is `riyadh-leads-no-website.csv` in the parent folder (`../`), **outside this repo on purpose**. It lists businesses and their phone numbers: never commit it here.
- Columns: Priority (A best, B, C; W = only a social or booking link), Category, Business Name, Phone, Area, Google Rating, Reviews, Web Presence, Google Maps link.
- How to check a business: open its Google Maps place page (`https://www.google.com/maps/place/?q=place_id:<ID>&hl=en`). The website link is the element `a[data-item-id="authority"]`. Search result cards don't show it, so each listing has to be opened.
- Categories that usually have no website: tailors, barbershops, photo studios, AC technicians, small restaurants, small car rental offices, upholstery shops, small laundries.
- Categories that usually do: dental clinics, ladies' salons, cleaning companies, bakeries. Pitch these a redesign, not a first website.

## Rules for every demo

- English and Arabic, with a language toggle; Arabic switches the page to right-to-left (`dir="rtl"`).
- Use only real facts from the business's Google Maps listing: name, address, phone, hours, rating, review count, and the review topics Google counts.
- Never invent testimonials, awards or results. Don't copy review text.
- Prices are samples unless the owner gave them. Keep the banner at the top saying so.
- Booking goes to WhatsApp: a form that builds a `https://wa.me/966<number>?text=...` link. Show phone numbers as text too.
- Mobile first: the site must work at 360–400px wide.
- Each demo gets its own look, taken from the business's world (the Muskan salon uses rani pink, saffron and a henna mandala).

## Two copies of each demo

- **GitHub Pages copy** (this repo): can use a live Google Maps `<iframe>` and `tel:` links.
- **claude.ai private artifact copy**: the artifact sandbox blocks iframes and `window.open`, so that copy uses a drawn map card and a plain `<a href>` for the WhatsApp button. The working copy for the artifact is in `../demo-sites/<business-slug>/`.

## Demos so far

| Business | Folder | Status |
|---|---|---|
| Muskan Beauty Salon, Al Wizarat (ladies' salon, 053 986 8999) | `demos/muskan-beauty-salon/` | Live at https://mobaarok.github.io/rokainbel-agency/demos/muskan-beauty-salon/ and as a private artifact at https://claude.ai/artifact/8ZNgRc5vnAHDrCxRR3BB2R; not yet shown to the owner |

## Next leads to build (priority A, no website)

Trim It barbershop, Janadriah's Workshop (car gears), Lams Tailoring, Sahm Al Sura photo studio, Golden Network car rental, Studio Aziz, Mashwi Singary restaurant, Kingdom Corner upholstery. Details are in the lead CSV.

## Pitches

- `pitches/<business-slug>.md`: the WhatsApp pitch for each demo, in English and Arabic, signed Mobarok Hossain (مبارك حسين). First message has no price; the price goes in the follow-up after they reply.
- Standard pricing: SAR 1,500 setup + SAR 500/year (domain, hosting, small updates); first-client offer SAR 999 + SAR 399/year; or SAR 99/month for 12 months with about SAR 500 setup. Hosting is free on GitHub Pages; a .com domain costs about SAR 45–60/year.
