# Yiran Refractories — Bilingual Website (EN / RU)

Static marketing website for **Luoyang Yiran Refractory Materials Co., Ltd.**
(洛阳逸然耐火材料有限公司), Luoyang, Henan, China.

- English: `/index.html`, `/products.html`, `/about.html`, `/contact.html`
- Русский: `/ru/index.html`, `/ru/products.html`, `/ru/about.html`, `/ru/contact.html`
- Shared assets: `/assets/css/style.css`, `/assets/js/main.js`

No build step, no dependencies, no backend. Pure HTML + CSS + vanilla JS.
Hosted with GitHub Pages.

## Local preview

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8080
# http://localhost:8080/
```

## Before going live — please confirm / replace

| Item | Current state | Action |
|---|---|---|
| English company name | `Yiran Refractories Co., Ltd.` (from 逸然 = Yiran) | confirm spelling (e.g. "Riyran") |
| Email address | `sales@yiranrefractories.com` (used by the form and footer) | confirm the real mailbox |
| Street address | city-level only ("Luoyang, Henan, China") | add street address if you want it public |
| Product photos | CSS-rendered visuals, no photos | drop real images into `assets/img/` and replace `.visual` blocks with `<img>` |
| Certificates / ISO, plant capacity, founding year | intentionally not claimed | add only if the certificates exist |
| Domain | `grainzdi.github.io/yiran-refractories/` | point a custom domain later via `CNAME` |

## Editing content

- All copy lives directly in the HTML files — no CMS, no JSON.
- The `<link rel="canonical">` and `hreflang` block in every page head must be
  updated if the domain changes.
- Brand colours and spacing are CSS variables at the top of `assets/css/style.css`
  (`--ember`, `--ink`, `--radius` …).

## Structure conventions

- Language switch is in the header (`.lang`), cross-linked both ways.
- Every page carries EN/RU `hreflang` alternates plus `x-default`.
- The inquiry form builds a `mailto:` link — nothing is stored server-side.

© Luoyang Yiran Refractory Materials Co., Ltd.
