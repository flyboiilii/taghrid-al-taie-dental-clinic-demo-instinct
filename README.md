# Dr. Taghrid Al-Taie Dental Clinic - unofficial website preview

A bilingual preview site for Dr. Taghrid Al-Taie Dental Clinic (عيادة د. تغريد الطائي لطب الأسنان), Sharjah, Al Majaz 1, United Arab Emirates. English at `/`, Arabic at `/ar`. Made for the clinic's review only. Not the clinic's official site, and not indexed.

Every page carries `noindex, nofollow, nocache` and a visible bilingual line saying it is an unofficial preview made for the clinic's review and not the clinic's official site. The footer credits the page to Hady Ashraf.

## Facts and sources (checked 17 December 2026)

| Fact on the site | Value used | Source |
| --- | --- | --- |
| Clinic name | Dr. Taghrid Al-Taie Dental Clinic (عيادة د. تغريد الطائي لطب الأسنان) | The clinic's public Google listing |
| Area | Sharjah, Al Majaz 1, United Arab Emirates | Google listing |
| Address | 504 Corniche Plaza 2, Buhaira Corniche Street, Al Majaz 1, Sharjah. | Google listing address field |
| Phone | +971 50 787 1951 (mobile, the phone field on the listing). Landline +971 6 559 2425 from her own WordPress page. | Google listing |
| WhatsApp | +971 50 787 1951 (wa.me/971507871951) | Opening wa.me on this number shows no WhatsApp Business name, only the bare number (checked 17 December 2026). It is the mobile on her Google listing, so the button ships, but the number is unconfirmed. |
| Google rating | 4.9 from 399 reviews | Google listing, read 17 December 2026 |
| Opening hours | Saturday, Sunday, Tuesday and Thursday 9:00 to 17:00; Monday and Wednesday 12:00 to 20:00; closed Friday | Google listing hours panel, read 17 December 2026 |
| Treatments | Fillings, root canal treatment and whitening, the three services listed on her own site (altaiedental.wordpress.com). Her About page adds bridges and crowns among the procedures she practises. Neither her site nor her listing publishes prices. | Her own WordPress site and her Google listing, read 17 December 2026 |
| Photographs | Listing photographs only | The hero photograph and the two room photographs are the clinic's own photographs from its public Google listing, captioned on the page as exactly that. |
| Review quote | One review, Arabic as written plus our English translation | Sabah Mechti, 5 stars, a month before 17 December 2026, about a root canal filling. Arabic as written on the listing, with our English translation labelled as ours. |
| Review topics | clean clinic 18, Dr. Taghreed 15, experienced doctor 12, wisdom tooth extraction 10 | The grouped topics on the clinic's Google reviews panel, read in the English listing on 17 December 2026. Only the topics shown on the panel are used; the labels are the listing's own. |
| Owner posts | None on the listing | The listing's place panel carries no owner posts, updates or offers section (checked 17 December 2026). |
| Arabic numerals | Arabic-Indic throughout, unbreakable | Every Arabic-Indic numeral run is wrapped in a span with class nw at render, and a build gate fails if any bare run survives in the body. Phone numbers, plus codes and unit numbers stay in Latin digits. |

## Deliberately left out

- No price, no warranty, no certification, no doctor invented. Nothing on the page claims a result.
- No stock photography, no illustration captioned as the clinic.
- No before/after pairs presented as this clinic's cases. The pairs on the page are generated illustrations and are captioned as illustrations.

## What changed in this upgrade

- The hours section used to say the listing and her own site disagreed and printed no hours. The listing now carries a full week, so the page shows that table with its check date.
- Typography brought to the current template and the font files re-pointed inside this repository instead of the earlier build's folder.
- One review added in the patient's own Arabic with our English translation marked as ours.
- Arabic route: Arabic disclaimer first, hours ranges no longer broken by bidi, one numeral system for the rating row, letter-spacing removed from Arabic text, and the hours summary under the rating enlarged on phones.

## Build

Single-page static export of the `drahmedelhoshy` dental template (Next.js, `output: "export"`), served from this repository on GitHub Pages with `basePath` set to `/taghrid-al-taie-dental-clinic-demo-instinct`. Typography follows the current template: Hanken Grotesk for Latin body, IBM Plex Sans Arabic for Arabic body, Amiri for Arabic display, Instrument Serif for Latin display. Fonts are self-hosted in `fonts/`.
