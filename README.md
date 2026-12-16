# careos (site)

The careOS landing page: plain HTML and CSS, no build step, no tracking and no cookies. The only script is a short
inline one for the demo login form (it puts the visitor's facility, role and phone into a WhatsApp message or an email
to careOS; nothing is stored or sent elsewhere), plus a JSON-LD block of company details for search engines. Hosted on
GitHub Pages.

**Version 1.0.0** (stable), 16 December 2026. Live at https://careos.company

## Files

| File | What it is |
|---|---|
| `index.html` | The page |
| `lab-information-system.html` | Lab information system (LIS/LIMS) page |
| `clinic-management-software.html` | Clinic management software page |
| `sha-claims-software.html` | SHA claims and M-Pesa billing page |
| `googlec05de13d93398680.html` | Google Search Console verification; do not delete |
| `.well-known/security.txt` | Security contact; renew its expiry date before 27 Nov 2027 |
| `styles.css` | All styling (system fonts, no external requests) |
| `404.html` | "Page not found" page (GitHub Pages serves it automatically) |
| `favicon.svg` | Browser tab icon |
| `img/` | Demo screenshots (patient details blurred) |
| `og-image.png` | 1200×630 preview shown when the link is shared on WhatsApp, Facebook, LinkedIn or X |
| `og/og-image.html`, `og/render.ps1` | Source of the preview image; edit the HTML, then run `powershell -File og\render.ps1` |
| `CNAME` | The custom domain for GitHub Pages |
| `robots.txt`, `sitemap.xml` | For search engines |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Setup record

1. **Domain.** Done: `careos.company` (Name.com, free first year, renews 24 Nov 2027 at about $25).
2. **Demo address.** Done: `https://demo.careos.company` (named Cloudflare tunnel `careos-demo`, run by the demo service).
3. **WhatsApp number.** Done: 0707 270 029.
4. **Phone number.** Done: 0707 270 029.
5. **Email.** Done: `info@careos.company` (Cloudflare Email Routing forwards it to the owner's inbox; Gmail
   "Send mail as" sends from it). No personal address appears on the site.
   `support@`, `security@` and `privacy@` forward the same way; `security@` is also in `.well-known/security.txt`
   (renew its `Expires` date before 27 Nov 2027).
6. **Screenshots.** Done: `img/lab-report-qr.png` (released lab report with the QR code), `img/triage-critical.png`
   (triage danger-value flag), `img/patients.png`, `img/billing.png`. All from the demo, names and personal details
   blurred. To replace one, keep it under about 200 KB and blur anything that identifies a patient. Captions say the
   problem the screen solves, not the feature name.
7. **Main call to action.** "Request a demo login" everywhere (header, hero, demo form). "Open the demo" is a small
   link in the demo section only. Demo requests arrive on WhatsApp (0707 270 029) or at info@careos.company.

## Publish on GitHub Pages

1. On GitHub, create a public repository (done: `Taxman3/careos`).
2. In this folder:
   ```
   git remote add origin https://github.com/Taxman3/careos.git
   git push -u origin main
   ```
3. Repository **Settings → Pages**: Source **Deploy from a branch**, branch **main**, folder **/ (root)**. Save.
4. Same page, **Custom domain**: `careos.company`. Save. GitHub shows the DNS records it needs.
5. In **Cloudflare → DNS** (not at the registrar, because Cloudflare runs the domain), add the records, each set to
   **DNS only** (grey cloud):
   - four `A` records for `careos.company`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` `www` → `taxman3.github.io`
   Keep the `demo` record that the tunnel creates; it is separate.
6. Back in **Settings → Pages**, tick **Enforce HTTPS** once the domain check passes (minutes to a few hours).
7. Test the link preview by pasting `https://careos.company` into a WhatsApp chat with yourself.

## Rules for the content

- No real patient data, real hospital names or screenshots of real patients.
- No claims of certification or compliance: write "designed toward" or "in line with".
- No invented testimonials, statistics, customer logos or prices.

## Version history

- **1.0.0** (16 December 2026): first stable version. Homepage, lab, clinic and SHA claims pages, sitemap and Google Search Console verification.
