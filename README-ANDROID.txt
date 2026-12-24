STUDYVAULT — ANDROID INSTALLATION PACKAGE (PWA SOURCE)

This folder makes the supplied index.html installable as an Android PWA.
It is not a compiled APK yet.

1. Upload ALL files/folders in this package to the root of a GitHub repository:
   index.html
   manifest.webmanifest
   sw.js
   icons/
2. In GitHub: Settings > Pages > Deploy from a branch > main > /(root) > Save.
3. Wait for GitHub Pages to publish, then open the published HTTPS URL in Chrome on Android.
4. Chrome menu (⋮) > Install app / Add to Home screen.

For a standalone APK:
5. Open https://www.pwabuilder.com/ and enter the published HTTPS URL.
6. Follow its Android package flow to generate an APK/AAB. Review signing/package options before distributing.

IMPORTANT DATA NOTE:
StudyVault stores PDFs and folders in browser IndexedDB on that device/browser profile.
The installed PWA should be used on the same origin consistently. Clearing Chrome/site data can erase saved PDFs.
This package caches the app shell for offline launch; PDF data remains in the app's IndexedDB.
