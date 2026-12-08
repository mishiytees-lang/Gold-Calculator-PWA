GOLD CALCULATOR - PWA MVP

FILES
- index.html: application
- manifest.webmanifest: install metadata
- sw.js: offline cache
- icon-192.png and icon-512.png: app icons

IMPORTANT
1. Host the contents of this folder on an HTTPS static host (for example GitHub Pages, Netlify, or another HTTPS web host).
2. Open the HTTPS address in Safari on iPhone, tap Share, then Add to Home Screen.
3. On Android, open the HTTPS address in Chrome and choose Install app / Add to Home screen.
4. Data is stored locally in browser storage. Export a JSON backup regularly before changing phone, clearing site data, or reinstalling.

LIMITATIONS IN THIS MVP
- Automatic Tael API integration is not enabled; the endpoint/field has not been independently verified. Enter Tael Sell manually.
- OCR is experimental for image files and needs internet to load Tesseract.js. Verify every extracted value manually. PDF OCR is not implemented; manual entry remains available.
- PDF sharing is provided through browser print/save as PDF. Image export is implemented for the customer price list. WhatsApp sharing uses the native share sheet when supported; otherwise the price text is copied.
- This is an initial working prototype, not a production-audited financial system. Verify formulas and sample transactions before relying on it for live deals.
