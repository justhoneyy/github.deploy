Zip to GitHub - installable app (PWA)

1. Put this folder online over HTTPS. Easiest: drag the whole folder onto vercel.com/new (no settings needed).
   For a quick local test instead: run "python3 -m http.server 8080" in this folder and open http://localhost:8080 in Chrome.
2. Open the site in Chrome. Click "Install app" on the page, or the install icon at the right end of the address bar.
3. It opens in its own window and has its own icon. It will not install when you open index.html directly from your files (file://).
