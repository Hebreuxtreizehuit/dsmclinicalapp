DSM Clinical Learning – Installable PWA

How to get the real app icon:
1. Do not open index.html directly from the file system.
2. Run with VS Code Live Server or deploy to Netlify.
3. Open the site in Chrome/Edge on phone or desktop.
4. Tap the in-app Install button or use the browser install prompt.

Why it showed a Google/browser icon before:
- The app likely was not being served as a full PWA with a recognized manifest/service worker/icon set.
- Browsers often fall back to a generic icon when install requirements are not met.

This version includes:
- Proper manifest
- 192px and 512px icons
- Maskable icon
- Service worker
- In-app Install button
