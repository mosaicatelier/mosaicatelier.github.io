# mosaicatelier.github.io

The Mosaic Atelier hub page — one page that introduces the studio, links every channel, and
shows the current collection from `products.json`.

Live at **https://mosaicatelier.github.io/**

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The page: brand header, channel links, showcase grid, footer with GA4 (`G-LKSRYRY6L3`). |
| `products.json` | The collection. The grid is rendered from this file — no HTML edit needed. |
| `assets/thumbs/` | 600px-wide JPEG thumbnails, one per product (`p01`…`p36`). |
| `assets/arch-emblem.png` | The arch emblem used in the header, footer and as the placeholder art — cropped from Sangho's original artwork, navy background removed, `MA` monogram set into the sage disc. |
| `assets/arch-emblem.svg` | The earlier, hand-built arch emblem — no longer used by the page, kept for reference. |
| `assets/favicon.svg` | Favicon. |

## Adding a product (the Mon / Wed / Fri release routine)

1. Save the cover at 600px wide, JPEG, quality ~82 → `assets/thumbs/p21.jpg`, `p22.jpg`, …
2. Add one entry to the **top** of `products` in `products.json` (newest first):

```json
{
  "id": "unique-slug",
  "title": "Product name",
  "category": "Planners & Notion",
  "price": "US$7.90",
  "priceValue": 7.9,
  "meta": "PDF · A4 & US Letter",
  "desc": "One or two sentences in British English.",
  "thumbnail": "assets/thumbs/p21.jpg",
  "links": [
    { "label": "Payhip", "url": "https://payhip.com/b/xxxxx" },
    { "label": "Etsy", "url": "https://www.etsy.com/listing/xxxxxxx" }
  ]
}
```

Categories in use: `Planners & Notion`, `PPT & Brand Kits`, `Stickers & Cards`, `Wall Art & Prints`, `Freebies`.
Filter counts are calculated from the file, so no other change is needed.
For a free product use `"price": "Free"` and `"priceValue": 0`; set `"thumbnail": null` to show the
arch placeholder.

3. Update `"updated": "YYYY-MM-DD"` at the top of the file.
4. Commit and push to `main`. GitHub Pages (branch `main`, folder `/`) rebuilds in about two
   minutes; check with `gh api repos/mosaicatelier/mosaicatelier.github.io/pages --jq .status`.

## Notes

- Prices shown are Payhip list prices in USD. Etsy shows a different amount in Korea (VAT added),
  so products whose two prices differ use a `from US$…` badge.
- Only links that actually exist are listed for a product; do not add a channel button without a
  verified URL.
- British spelling throughout (`colours`, `organising`, `colour`).
