# ZANP — GitHub Pages edition

A static, no-build-step storefront adapted from your supplied ZANP PHP/MySQL ZIP. It preserves the dark editorial design, Three.js 3D shoe hero, scroll-driven product story, catalogue, 3D product viewer, bag and demo checkout.

## Run locally
Open `index.html` or use VS Code Live Server. For reliable 3D model loading, run a local static server:
```bash
python -m http.server 8000
```
Visit `http://localhost:8000`.

## Publish on GitHub Pages
1. Create a GitHub repository, e.g. `zanp-store`.
2. Upload the **contents of this folder** to the repository root.
3. Open **Settings → Pages**.
4. Choose **Deploy from a branch**, select `main` and `/(root)`, then Save.
5. Wait for GitHub to provide the Pages URL.

## Included
- Responsive ZANP storefront and navigation.
- Interactive Three.js GLB hero and 3D product viewer.
- Product catalogue, live search and category filters.
- Product page, EU size selection, bag quantity updates/removal.
- Demo checkout stored in browser local storage.
- Contact form opens the visitor's email application.

## Important hosting limitation
GitHub Pages serves static files only; it cannot execute PHP or host MySQL. Your original ZIP contains PHP pages, admin tools, APIs and `database.sql`. Those server-side features are not available in this GitHub Pages edition. This version uses browser-side demo behaviour: it does not take payments, provide real accounts/admin, update shared stock, or save real orders to a server.

For a production store, connect this frontend to a hosted backend/database or deploy the original PHP project on a PHP-capable host. Keep database credentials and secret API keys out of the public repository.
