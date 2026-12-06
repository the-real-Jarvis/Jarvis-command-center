J.A.R.V.I.S. Mobile PWA — Prototype package

Files:
- index.html: visual dashboard prototype
- manifest.webmanifest: installable web app metadata
- sw.js: offline cache for the visual shell
- icons/: app icons

To install on iPhone:
1. Publish the contents of this folder to an HTTPS website (for example, GitHub Pages).
2. Open that HTTPS website in Safari on the iPhone.
3. Tap Share -> Add to Home Screen -> Add.

Current limitations:
- This is still a visual prototype. AI chat, cloud hosting, remote Windows control,
  and real device actions are not connected.
- The service worker works on HTTPS hosting (or localhost), not by opening the HTML
  directly from Files.
- Never put private API keys in the website files.
