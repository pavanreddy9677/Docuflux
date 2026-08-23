# DocuFlux QA checklist

## Packaging
- [x] Static Pages package contains no wrangler config.
- [x] Worker package contains wrangler config.
- [x] 404 page included.
- [x] SVG logo included.

## UI
- [x] Desktop layout
- [x] Mobile responsive layout
- [x] Searchable tool grid
- [x] Dark mode
- [x] Drag and drop
- [x] Modal workflow
- [x] Empty/error states

## Functional code paths
- [x] PDF merge
- [x] PDF split
- [x] PDF rotate
- [x] Images to PDF
- [x] Text to PDF
- [x] PDF text extraction
- [x] PDF page rendering to JPG
- [x] Watermark
- [x] Page numbers
- [x] PDF receipt text to CSV
- [ ] High-fidelity PDF → DOCX
- [ ] DOC/DOCX → PDF
- [ ] PDF encryption/decryption

## Release rule
Do not advertise unchecked items as production-ready. They require a document engine/backend and additional E2E tests.
