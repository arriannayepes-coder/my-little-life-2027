MY LITTLE LIFE PLANNER · 2027

FILES
- index.html: planner app
- manifest.webmanifest + icon.svg: Home Screen app metadata/icon
- sw.js: offline app shell cache

IMPORTANT STORAGE NOTE
Planner entries are stored in localStorage in the browser on this iPhone. They are not uploaded to a server. They will normally remain in that browser, but can be lost if website data is cleared, the browser is reset, or the app is removed. This first version has no cloud sync and no export/backup yet. Do not use it as the only copy of important financial records.

HOW TO INSTALL
A Home Screen web app requires an HTTPS website. Opening index.html directly from Files is useful for previewing but will not reliably provide the installable app experience.
1. Put the contents of this folder on a static HTTPS host (for example, a GitHub Pages site). The files must be at the site root together.
2. Open the published HTTPS site in Safari on your iPhone.
3. Tap Share, scroll, then tap Add to Home Screen.
4. Turn on Open as Web App if that option appears, then tap Add.
5. Launch it from the new Home Screen icon.

PRIVACY
The app itself has no analytics, ads, login, external font calls, or network data submission. The hosting provider can still receive ordinary website access logs. Local planner data remains in the browser storage on the device.

This is a starter build: Home, Money Tracker, and Reptile Tracker are included. Health, Hobbies, and Calendar are intentionally placeholders for later stages.
