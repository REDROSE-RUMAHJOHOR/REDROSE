# REDROSE — Listings website

Static site for GitHub Pages. No build step.

- `index.html` — the page (search, filters, gallery). A listing opens at `#<id>`, e.g. `#jalan-kancil`.
- `listings.json` — all listings, newest first. Each entry: id, driveFolderId, tag, harga, nilaiPasaran, jenis, jalan, taman, kawasan, bilik, bilikAir, kp, tanah, pegangan, lot, nota (optional), photos[{src, caption}].
- `images/<id>/NN.jpg` — photos per listing. `01.jpg` is always the best-looking photo (the cover).
- `assets/` — Redrose logo, social preview image (`og.jpg`), icons.

To add a listing: put its photos in `images/<id>/` in display order (best first), add its entry at the top of `listings.json`, commit and push.
