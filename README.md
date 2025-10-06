# Weather-App

A small static weather app project (single-page) containing an `index.html` file.

## Overview
This repository contains a lightweight front-end weather app. Open `index.html` in a browser to view the app.

## Files
- `index.html` — main static page for the app.

## Run locally
The easiest way is to open `index.html` directly in your browser. For a local server (recommended to avoid CORS or fetch restrictions):

PowerShell (from the project folder):

```powershell
# serve the current folder on port 3000 (requires Python 3)
python -m http.server 3000
# then open http://localhost:3000 in your browser
Start-Process "http://localhost:3000"
```

Or with Node (if you have http-server installed):

```powershell
npx http-server -p 3000
Start-Process "http://localhost:3000"
```

## Deploy (GitHub Pages)
To publish the static site from this repo:
1. In the repository settings on GitHub, go to Pages.
2. Set the source to the `main` branch and `/ (root)` folder.
3. Save — the site will be available at `https://<username>.github.io/Weather-App/`.

## Contributing
If you'd like to expand the project (add CSS, JavaScript, API integration), feel free to open a PR or create a branch.

## License
MIT — see the LICENSE file (not included). By contributing, you agree to license your contributions under the same terms.

## Author
Created and pushed from local workspace by the repository owner.
