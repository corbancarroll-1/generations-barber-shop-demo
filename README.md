# Generations Barber Shop: demo website

Concept site for **Generations Barber Shop**, 1500 S A.W. Grimes Blvd #100, Round Rock, TX 78664, (512) 238-1111.
Live: https://corbancarroll-1.github.io/generations-barber-shop-demo/

## The pitch
503 Google reviews (4.6★) and 231 five-star Booksy reviews, but no shop website: each barber has a separate Booksy page, so there's no single place for prices, the barber lineup and hours. This site is that place: lineup cards that link to each barber's booking, a services list, and a first-haircut keepsake idea for families.

## Real vs. guessed
| Item | Source |
|---|---|
| Name, address, phone, 4.6★ / 503 reviews, no website | Google Maps (lead research, Dec 2026) |
| 231 Booksy reviews, shop booking page | Booksy |
| Barber names, photos, specialties | **Demo placeholders** |
| Service prices | **Sample ranges** from nearby Round Rock shops |
| 7+ years, shop hours | **Confirm** |
| First Haircut certificate | **Idea** for the shop |
| Photos | **None yet** (Chrome was offline) |

Look: Antonio + Albert Sans, black / bone / brass with barber-pole red and blue.

## Stack & standards
- Plain HTML/CSS/JS, no build step. Preview with `python3 -m http.server` and open http://localhost:8000.
- Fonts self-hosted from Fontsource (SIL OFL, see `assets/fonts/OFL-LICENSE.txt`).
- Security: strict CSP (no inline JS/CSS, no third-party hosts), HSTS, nosniff, frame-deny, referrer and permissions policy in `_headers` and `vercel.json`. JSON data is validated before use and rendered with `textContent` only. Demo forms validate on the client, have a honeypot, and send nothing.
- Accessibility: semantic landmarks, skip link, visible focus, keyboard tabs and menu (Escape closes), labelled fields with inline errors, count-ups announce the final number only, pausable ticker, all motion off under `prefers-reduced-motion`. axe-core (WCAG 2.1 A/AA): 0 violations, desktop and 390px mobile, no horizontal scroll.
- Live open/closed status in Central Time from `data/hours.json` (where present): the owner edits one file.

## Before going live
- Confirm everything marked Confirm / Demo / Prices to add on the page.
- Swap Google Maps customer photos (or illustrations) for the business's own.
- Wire any form to a real endpoint and add its host to `connect-src` / `form-action`.

## Photos
Real photos pulled from the Google Maps listing (customer/owner uploads) on 2026-12-18. Swap for the owner's own shots once they send them.
