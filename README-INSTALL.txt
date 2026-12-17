STUDY BUDDY — PWA ADD-ON FILES

Upload these four files to the ROOT of your GitHub repository (the same folder as index.html):
- manifest.json
- service-worker.js
- icon-192.png
- icon-512.png

Then edit index.html. Inside <head>, add:
<link rel="manifest" href="./manifest.json">
<meta name="theme-color" content="#f7a8cf">
<link rel="apple-touch-icon" href="./icon-192.png">

Before </body>, add:
<script>
  if ("serviceWorker" in navigator) {
    window.addEventListener("load", () => {
      navigator.serviceWorker.register("./service-worker.js")
        .catch((error) => console.error("Service worker registration failed:", error));
    });
  }
</script>

IMPORTANT:
- Keep these files in the same repository folder as index.html.
- If your app loads separate CSS/JS files or other assets, add their paths to APP_SHELL in service-worker.js to cache them for offline use.
- After committing, wait for GitHub Pages to deploy, then open the site in Chrome and look for the install icon or use Chrome menu > Cast, save, and share > Install page as app (menu wording may vary).
- Offline support starts after the first successful online visit and service-worker installation.
