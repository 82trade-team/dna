# 82TRADE Trader DNA Stable QR Entry

Canonical printed QR entry:

`https://82trade-team.github.io/dna/`

This URL is the permanent unified entry for printed/physical QR codes. The QR itself must not change between visual releases.

Current target:

`https://82trade-team.github.io/dna/app/`

`app/` holds the nine runtime files of the frozen 2026-10-03 event release (`82trade-team/trader-dna` commit `08176aa55ae3a50f3e747892b00a2890be480f26`, assessment `standard-v1-2026-09`), copied unchanged. The service worker (`sw.js`) of that release is not included, so the page does not work offline.

History: until 2026-12-01 the target was `https://zhuo74451-art.github.io/trader-dna-site/scan01-authority-preview.html` (a personal GitHub Pages site). That page started returning 404, so the target was moved into this repository. The share preview image lived on the same personal site and was removed from the gateway for the same reason.

The gateway preserves incoming query parameters and fragments. To move Trader DNA later, update only the target URL in `index.html`; previously printed QR codes remain valid.

Do not replace this repository, rename the Pages path, or repurpose `/dna/` for another product.
