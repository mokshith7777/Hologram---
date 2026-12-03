# Holo-Explorer

A browser-based hand-tracked hologram experience. The site is packaged as a static website inside `holo-explorer-main.zip`.

## GitHub Pages deployment

The repository includes a GitHub Actions workflow at `.github/workflows/deploy-pages.yml`. It extracts the ZIP, publishes the static site, and deploys it to GitHub Pages whenever the ZIP or workflow changes on `main`.

### One-time setup

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Open the **Actions** tab and run **Deploy Holo-Explorer to GitHub Pages** (or push a change to the ZIP/workflow).
4. When the deployment succeeds, the public site URL is:
   **https://mokshith7777.github.io/Hologram---/**

## Local use

Extract `holo-explorer-main.zip`, enter the `holo-explorer-main` directory, and serve it with a static HTTP server:

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000` in a recent browser.

## Notes

- Camera access requires HTTPS in production (localhost is allowed for local testing). Allow camera permission when prompted.
- The browser downloads hand-tracking model assets from the external URLs referenced by the app, so those services must be reachable.
- The camera feed and hand positions are processed in the browser according to the project's included privacy notice.
- The archive contains prebuilt static bundles rather than the original development source tree.
