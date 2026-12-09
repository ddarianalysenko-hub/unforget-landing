# Unforget landing page

The marketing site for Unforget: the science of learning, built into every course.

## What's here

| Path | What it is |
| --- | --- |
| `docs/index.html` | Entry page. Sends phones (under 768px wide) to `mobile.html` and everything else to `desktop.html`, keeping any `#section` in the link. |
| `docs/desktop.html` | Desktop and tablet layout. |
| `docs/mobile.html` | Phone layout. |
| `DESIGN.md` | Design rules: colours, type (Instrument Sans only), spacing, components. |
| `PRODUCT.md` | Product and audience notes the copy is based on. |

Each page is a single self-contained HTML file. There is no build step: open a file in a browser, or serve the folder:

```bash
python3 -m http.server 8000 --directory docs
```

then go to http://localhost:8000.

## Publishing on GitHub Pages

Live at https://unforget.it.com (domain registered at Namecheap).

GitHub Pages serves the site from branch `main`, folder `/docs`. Every push to `main` republishes it within a minute or two.
`docs/CNAME` holds the custom domain. At Namecheap, the DNS has four A records for `@` (185.199.108.153, .109.153, .110.153, .111.153) and a CNAME record for `www` pointing to `ddarianalysenko-hub.github.io`.

## Pilot form and booking

The form in the Pilot section checks the name and email, then shows the Calendly booking (`BOOKING_URL` near the top of the script in each page) embedded on the page, with the name and email filled in. If the embed can't load within 6 seconds, it shows a "Book an intro call" button instead.

`PILOT_ENDPOINT` is the Formspree form (`https://formspree.io/f/xgayokga`). Every submission (name, email, university, role) is emailed to the Formspree account owner, then the visitor goes on to the Calendly booking. If Formspree fails, the visitor still gets the booking.

## Still to fill in

- Update the controller in `docs/privacy.html` (now Dariana Lysenko as a private person) once a company is registered.
- A LinkedIn link in the footer, if wanted.
- Sources for the 61% vs 40% (Recall) and +16.5% (Spacing) figures (`SOURCE PENDING` comments).
- A share image (`og:image`) for link previews.
- The site loads Instrument Sans from Google Fonts; the privacy policy mentions it. Self-hosting the font would remove Google from the policy.
