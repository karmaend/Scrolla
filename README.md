# Scrolla

Scrolla is a swipe-first reader that turns books into a smooth, full-screen reading feed.

## Features
- Material 3-inspired interface with light, dark, sepia and automatic themes.
- Smooth vertical page snapping with a reading progress bar and page counter.
- EPUB, TXT and PDF support.
- Text-based PDFs are extracted and reflowed into comfortable reading screens.
- Scanned PDFs are rendered as original page images, one PDF page per swipe. Mixed PDFs are handled page by page.
- Local library and reading preferences stored in this browser/device.
- Installable PWA; no account or backend required.

## Run locally
Serve this folder over localhost, for example with VS Code Live Server. Opening `index.html` directly with `file://` may prevent PWA features from working.

## Publish on GitHub Pages
1. Create a public GitHub repository.
2. Upload `index.html`, `manifest.webmanifest`, `sw.js`, and `icon.svg` to the repository root.
3. In **Settings → Pages**, deploy from the `main` branch and `/ (root)`.
4. Open the generated HTTPS URL on Android Chrome and choose **Install app** or **Add to Home screen**.

## Notes
- Files are processed locally in your browser and are not uploaded to your website or a server.
- Saved book files live in this browser's IndexedDB. They do not sync between devices.
- PDF.js, JSZip and the web font load from CDNs, so first-time use of those features needs an internet connection.
- PDF text extraction is not OCR. Scanned pages without a text layer remain page images.
- Browser storage may be cleared or limited by the device. Keep original copies of important books.
