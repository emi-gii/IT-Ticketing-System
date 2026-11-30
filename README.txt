# EMI-GII IT Ticketing — Installable Mobile App

## What this package does
This is an installable Progressive Web App (PWA) shell for mobile access to your existing Google Apps Script IT Ticketing System. It opens the existing deployed portal in a full-screen mobile frame.

- Existing Google Sheets remain the data store.
- Existing Code.gs functions, login roles, ticket assignment rules, and email workflows are not replaced.
- The existing Apps Script web app remains available for desktop use.
- The service worker caches only the mobile app shell. Ticket data and sign-in still require internet.

## Important hosting requirement
A PWA must be served from HTTPS on a stable website origin. Google Apps Script HtmlService does not provide a normal `/sw.js` static-file route for a service worker. Host these files on GitHub Pages, Cloudflare Pages, or another HTTPS static host.

## Deploy with GitHub Pages
1. Create a new GitHub repository, for example `emi-gii-it-mobile`.
2. Upload **all files and the `icons` folder** from this package to the repository root.
3. In GitHub, open **Settings → Pages**.
4. Under Build and deployment, select **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the site. Open the HTTPS Pages URL on your phone.

## Install
- **Android / Chrome:** open the published HTTPS URL, then choose Install App (or Chrome menu → Install app / Add to Home screen).
- **iPhone / Safari:** open the published HTTPS URL, tap Share → Add to Home Screen → Add.

## Backend
The wrapper currently opens the deployed Apps Script URL already present in your uploaded Code.gs:
https://script.google.com/macros/s/AKfycbxu-hTmSMGyaKxxvc42qRntK6NQ5uWxTJCdXTbYCYy264HlPyQJJxkPkNR5MTNHdbVJRg/exec

No changes to Code.gs are required for this wrapper. Keep your Apps Script web app deployment active and accessible to the intended users.

## Notes
- The mobile app wrapper is online-first. It does not cache private ticket data or login credentials.
- It is a web app installed on the phone, not a native App Store / Google Play binary.
- If you later change the Apps Script deployment URL, update the `src` URL in `index.html` and republish the static site.
