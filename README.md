# PDF to Clean Text

Turns invoice and delivery-order PDFs into tidy CSV / TXT / Markdown / Excel, or plain text that keeps the page layout.

- Single static page (`index.html`), no server, no database.
- PDFs are processed in your browser; nothing is uploaded.
- Works on digital PDFs (selectable text). Scanned PDFs need OCR (not supported yet).

## Deploy on GitHub Pages

1. Push this folder to a GitHub repository.
2. Repo → **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main`, folder `/ (root)` → Save.
3. After a minute the site is live at `https://<username>.github.io/<repo-name>/`.
