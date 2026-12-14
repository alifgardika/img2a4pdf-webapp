# img2a4pdf-webapp

Client-side web app that converts images into optimized A4 PDFs under 5 MB.
No uploads: images never leave your browser.

Live demo: https://pdf.claude-wrote-all-of-these.codes/

## Features

- Drag and drop, file picker, or paste images with Ctrl+V
- JPG, PNG, WebP, and other browser-supported image formats
- Target sizes: strictly under 5 MB, strictly under 2 MB, balanced, compact, or high quality
- Automatic resolution and JPEG quality budgeting per page
- Reorder pages, rotate pages, or remove pages before export
- Portrait and landscape A4 pages are chosen automatically per image
- Custom PDF filename
- Dark mode follows your system setting
- Single `index.html`, no backend, no database, no build step

## Privacy

Images are read locally, drawn to an off-screen canvas, and assembled into a
PDF in memory with jsPDF. There is no upload path in the page. The generated
PDF is downloaded through a temporary `blob:` URL that is revoked after use.

The only network request is the jsPDF CDN script. To run fully offline,
download jsPDF and point the `<script src="...">` tag in `index.html` to your
local copy.

## Run locally

```bash
python3 -m http.server 8000
# open http://127.0.0.1:8000/
```

Opening `index.html` directly also works in most browsers.

## Deploy

Drop `index.html` on any static host: GitHub Pages, Cloudflare Pages, Netlify,
Vercel, or your own nginx. A generic nginx example is in `nginx/example.conf`.
