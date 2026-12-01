# Marketday Frontend

Static frontend for Marketday. This repository is designed for GitHub Pages and connects to the separate Node.js API hosted on Render.

## Structure

- `index.html` — application entry point
- `css/styles.css` — all visual styling
- `js/app.js` — application interface and client-side behaviour
- `js/config.js` — API address for the backend
- `assets/images/` — place for future local image assets

## Connect to the backend

Open `js/config.js` and set `MARKETDAY_API_BASE` to your deployed Render API address, including `/api`.

Example:

```js
window.MARKETDAY_API_BASE = 'https://YOUR-RENDER-SERVICE.onrender.com/api';
```

Do not add a trailing slash after `api`.

For local development, the default is `http://localhost:10000/api`.

## Preview locally

Start the backend and database first (see the backend README). Then, from this folder, run:

```bash
python3 -m http.server 5500
```

Open `http://localhost:5500`.

## Publish with GitHub Pages

1. Create a public GitHub repository named `marketday-frontend`.
2. Upload the contents of this folder to the repository root (the `index.html` file must be at the root).
3. In GitHub, open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. After GitHub Pages publishes the site, copy its origin (for example, `https://YOUR-USERNAME.github.io`) into the backend's `FRONTEND_URL` environment variable on Render.

GitHub Pages serves the frontend only. It does not run the API or store marketplace data.
