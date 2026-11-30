# Browns Plains Physiotherapy & Rehabilitation — Redesign Concept

**This is an unsolicited redesign concept by [MoinWeb](https://moinweb.info). It is NOT the official website of Browns Plains Physiotherapy and Rehabilitation Centre, and it is not affiliated with or endorsed by the clinic.**

## What this is

A modern, mobile-responsive 3-page demo (Home, About & Team, Contact) built to show the clinic how its website could look and work:

- Clean, calm medical design — teal/green + white, Tailwind CSS via CDN
- Clear services, first-visit guide, real FAQs, opening hours and contact details on every page
- Booking-request form that opens the visitor's own email app (mailto) — it does not submit or store anything
- No photos taken from the clinic's site — CSS/SVG/gradient visuals only (0 `<img>` tags)

## Verified facts used (sources)

| Fact | Source |
|---|---|
| Name: Browns Plains Physiotherapy and Rehabilitation Centre; established November 1994 | http://brownsplainsphysio.com.au/ and https://brownsplainsphysio.com.au/about-us-new/ |
| Address: Unit 3, 28 Browns Plains Road, Browns Plains QLD 4118 | http://brownsplainsphysio.com.au/ (footer) |
| Phone (07) 3809 3535 · Fax (07) 3806 7441 | http://brownsplainsphysio.com.au/ ; healthdirect listing |
| Email brownsplains@sportsphysio.net.au | Queensland Health QFinder listing: https://qfinder2.health.qld.gov.au/HealthServiceProvider/Index/59543bdb-7637-e611-80d2-00505601056f |
| Hours: Mon–Fri 8am–7pm, Sat 8am–12pm, Sun closed | QFinder listing; whereis.com; site data |
| Team: David Chiang, James Chiang, Kevin Hung, Janelle Hamleton, Josh Cheng, Jacob Cheng (+ qualifications & specialties) | https://brownsplainsphysio.com.au/our-team-2/ and homepage |
| FAQs (referral, first visit, health fund/HICAPS, Medicare EPC, walk-ins) | http://brownsplainsphysio.com.au/ (FAQ section) |
| Online booking via PracSuite | Footer link on http://brownsplainsphysio.com.au/ → brownsplainsphysiotherapy.bookings.pracsuite.com |
| Services: sports injuries, spinal/back/neck pain, shoulder & knee rehab, post-surgery rehab, workplace injuries, dry needling, hydrotherapy, gym programs, remedial massage, telehealth | Clinic site + QFinder + Park Ridge Medical Centre allied-professionals page |

## Issues found on the current site (shown in the demo pitch)

- **No SSL** — the site is served over `http://` only.
- **Staff photos from 2017** — image files dated June 2017 (`/wp-content/uploads/2017/06/`).
- **Outdated / inconsistent bios** — James Chiang's joining year is 2015 on one page and 2016 on another; "years of experience" figures have not been updated; Janelle's surname appears as both "Hamleton" and "Hambleton". This demo therefore lists names, qualifications and specialties only — no experience-year claims.
- **Spelling errors in the FAQ** — e.g. "your health find" (fund), "injuried worker", "your only the gap amount to may". All FAQ copy was rewritten fresh in this demo.
- **No email address on the homepage** — the email only appears in the Queensland Health directory listing.

## Deliberately left out / unverified

- **No testimonials.** No usable real patient reviews were found — only a single 5.0 Google rating with 1 review (no review text) and 0 reviews on Doctify/Birdeye. No reviews were invented.
- **No staff photos.** The clinic's photos were not reused; the team is shown with initials avatars only.
- **Address discrepancy (unresolved):** the clinic's own site says "Unit 3, 28 Browns Plains Road"; healthdirect lists "Plains Junction Shopping Centre, Unit 12, 28-34 Browns Plains Road". The demo uses the clinic's own address. Confirm with the clinic before showing the demo.
- **Experience years omitted** (see above) — to be confirmed with the clinic.

## Deploy

Static site — publish the folder as-is. `netlify.toml` sets `publish = "."`.

© 2026 MoinWeb — https://moinweb.info
