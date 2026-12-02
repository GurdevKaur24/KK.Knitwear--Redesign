# K.K Knitwear Club — Website Redesign

A single-page redesign of the homepage for **K.K Knitwear Club**, a Ludhiana-based
B2B manufacturer of polyester and knitted fabrics, established 1990.

**Live:** https://kk-knitwear-redesign.vercel.app/

The site is positioned for its actual audience — garment manufacturers, apparel
brands, wholesalers and export houses sourcing fabric in bulk — rather than as a
consumer storefront.

## Contents

| Path | Purpose |
|---|---|
| `index.html` | The entire site: markup, CSS and JS in one file (~1,800 lines) |
| `assets/` | 18 company photographs — fabrics, production floor, storage, packing |

## Running it

No build step, no dependencies to install. Either open `index.html` directly in a
browser, or serve the folder:

```bash
python -m http.server 5510
# → http://localhost:5510
```

Serving is only needed if your browser restricts `file://` requests; the image paths
are relative, so **keep `index.html` beside `assets/`**.

## Design constraints

These are deliberate. Please preserve them.

- **One file.** All CSS and JS is embedded in `index.html`. No frameworks, no build
  tools, no bundler, no backend.
- **External resources are limited to** Google Fonts (Fraunces, Sora, Inter) and
  Font Awesome 6.5.2, both over CDN.
- **Fabric, not garments.** The site sells fabric. Product copy describes the material
  and its applications ("suitable for manufacturers producing activewear…"), never a
  finished garment for sale.

## Content policy

Every company claim on the page is drawn from the firm's own published business
record — year of establishment, GST registration, legal status, team size, turnover
range and the product range itself.

**The site contains no invented testimonials, customer reviews, certifications or
capability claims.** An earlier draft had placeholder testimonials; they were removed
rather than dressed up. If you add trust content, it must be verifiable.

## Features

- Responsive single-page layout with a sticky header and scroll-spy navigation
- 15 fabric cards with category filtering
- Scroll-reveal animations, eased stat counters, gallery lightbox
- Full `prefers-reduced-motion` support — every animated element has a static path
- Clicking "Enquire Now" on a fabric card pre-selects that fabric in the enquiry form

## Known placeholders

Still to be replaced with real values:

- **Proprietor photo** — `index.html` uses a stock image; no photo was supplied.
  Add `assets/avnish-jain.jpg` and swap the one `src`.
- **Enquiry email** — the form opens a `mailto:` to a placeholder address.
- **WhatsApp number** — placeholder; the published phone number is a virtual line.

Two source images are below the resolution the layout renders them at and look soft:
`sportswear-fabric.webp` (148×180) and `knitted-fabric.webp` (343×180, and it carries
a visible text watermark). Replacing them under the same filenames needs no code change.

## Enquiry form

The form has no backend. On submit it composes a `mailto:` link with the enquiry
details and hands off to the visitor's mail client. A real inbox or form service
would need to replace that handler.
