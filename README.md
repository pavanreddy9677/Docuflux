# DocuFlux — Cloudflare-ready release

## Important: Cloudflare dashboard upload error
If Cloudflare says:

> This uploader does not yet support projects that require a build process. It looks like you're trying to upload a project with a wrangler config file. Please use `wrangler deploy` instead.

that happens because a `wrangler.toml`/Worker project was being uploaded through the static dashboard uploader.

### Option A — easiest: Cloudflare Pages Direct Upload
Upload **the contents of `dist/` only**. Do NOT upload `worker/`, `wrangler.toml`, or `package.json` to the static uploader.

For the ZIP supplied with this release, use:

`docuflux-pages-upload.zip`

It contains only static site assets and is suitable for a Pages/static upload workflow.

### Option B — full Worker deployment
Use the `worker/` directory with Wrangler:

```bash
cd worker
npm install
npx wrangler deploy
```

The Worker serves the same `dist/` assets and exposes `/api/health`.

## QA status
- Static HTML/CSS/JS structure: PASS
- Custom DocuFlux logo/favicon: PASS
- Responsive UI: PASS by code-level viewport checks
- 404 page: PASS
- Drag/drop UI: PASS by code inspection
- Local PDF merge/split/rotate/image-to-PDF/text-to-PDF: implemented
- PDF text extraction/rendering: implemented through PDF.js CDN
- Receipt PDF text → CSV: implemented
- DOC/DOCX → PDF: NOT enabled in static-only release; requires a real conversion engine
- PDF → high-fidelity DOCX: NOT enabled; static release only offers text-first export
- Password PDF encryption/decryption: NOT enabled; requires secure crypto/conversion backend

This release deliberately does not fake unsupported conversions.
