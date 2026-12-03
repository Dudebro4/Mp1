MP1 RACING — PUBLISHING KIT

CONTENTS
- index.html — your MP1 Racing website
- manifest.webmanifest and icons/ — installable PWA details
- service-worker.js — basic offline caching for the site shell

PUBLISH USING GITHUB PAGES
1. Open your mp1-racing repository on GitHub.
2. Choose Add file → Upload files.
3. Upload index.html, manifest.webmanifest, service-worker.js, and the entire icons folder.
   Make sure index.html is at the top level of the repository, not inside another folder.
4. Commit the files to the main branch.
5. Open Settings → Pages.
6. Under Build and deployment, choose Deploy from a branch.
7. Select Branch: main and Folder: /(root), then Save.
8. Wait for GitHub Pages to finish. The public website address will appear in Settings → Pages.
9. Open the address on a phone. Use the browser's Install app / Add to Home Screen option to install MP1 Racing.

IMPORTANT BEFORE INVITING THE PUBLIC
This is a static site/PWA, not a full multi-user community platform.
- Stories saved in a visitor's browser are not shared with other visitors.
- The browser-side profanity filter is not secure moderation and cannot reliably remove users or prevent all inappropriate content.
- There is no shared user account system or secure public upload service.
- Any external live-news feed may be unavailable; use the official F1 link when it does not load.

A parent/guardian should help manage the GitHub account and review the public site before sharing it. Never publish private contact details.
