# satyam-industries

Website for **Satyam Industries (సత్యం ఇండస్ట్రీస్)**, which sells clothes drying stands for terraces and homes around Vizianagaram, Bobbili, Salur and Parvathipuram in Andhra Pradesh.

It's a single static page, written Telugu-first in an Andhra village style (muggulu borders, mango-leaf thoranam, limewash and terracotta colours). Orders go through WhatsApp: the order form opens a pre-filled message to +91 90632 69790.

## Files

| Path | What it is |
|---|---|
| `index.html` | The whole page: HTML, CSS and JS, with no build step |
| `images/` | Compressed WebP product, hero and founder photos, plus `og.jpg` for link previews |
| `fonts/` | Self-hosted Telugu fonts: Ramabhadra for headings and Noto Sans Telugu for body text |

## Editing

- **Shop address, hours and map link:** fill in the `SHOP` object at the top of the `<script>` in `index.html`. They appear on the page only once filled in.
- **Models and prices:** edit the `items` list in the same script. Also update the prices in the `application/ld+json` block in `<head>`, so Google shows the right prices.
- **Delivery areas:** edit the `places` list.
- **Domain:** once the site has its own address, add a `<link rel="canonical">` tag and make `og:image` a full `https://` link. There's a comment in `<head>` showing where.

## Publishing

Any static host works: GitHub Pages, Netlify, Cloudflare Pages or ordinary web hosting. Upload `index.html` together with the `images/` and `fonts/` folders. For GitHub Pages, open Settings → Pages, choose to deploy from the `main` branch's root, and save.
