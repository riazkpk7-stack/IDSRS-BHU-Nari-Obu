IDSRS BHU Nari Obu — GitHub Pages deployment

FILES
- index.html
- manifest.json
- sw.js
- icon-192.png
- icon-512.png
- .nojekyll

PUBLISH
1. Sign in to https://github.com/ and create a new PUBLIC repository, for example: idsrs-bhu-nari-obu
2. Upload all files from this folder to the repository root (not inside another folder).
3. Open repository Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select branch main and folder /(root), then Save.
6. Wait for GitHub Pages to publish. The website URL will look like:
   https://YOUR-GITHUB-USERNAME.github.io/idsrs-bhu-nari-obu/
   Replace the example with your exact username/repository URL shown by GitHub.
7. Open that HTTPS URL in Chrome on Android. Use menu (three dots) > Install app or Add to Home screen.

IMPORTANT
- Do not open index.html from Downloads or a file:// address when installing. It must be opened from the published HTTPS website.
- Keep index.html, manifest.json, sw.js, and both icon files together in the repository root.
- The app's service worker provides basic offline caching after the first successful online visit.
- I have prepared the files for deployment, but have not published them to a GitHub account. Publishing requires signing in and uploading them to your repository.
