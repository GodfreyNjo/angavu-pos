# Angavu POS — installable app (PWA wrapper)

These 6 files turn your Apps Script POS into a real installable
app with its own icon, splash screen and full-screen window.

## ONE change in Apps Script first (required)
In Code.gs, find the doGet function and make it:

    function doGet() {
      return HtmlService.createHtmlOutputFromFile('Index')
        .setTitle('Angavu POS')
        .addMetaTag('viewport', 'width=device-width, initial-scale=1')
        .setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL);
    }

(The new line allows the POS to display inside the app shell.)
Then: Deploy -> Manage deployments -> pencil -> New version -> Deploy.

## Host the app free on GitHub Pages (15 minutes, once)
1. Create a free account at github.com
2. Click "+" -> New repository -> name: angavu-pos -> Public -> Create
3. "uploading an existing file" -> drag ALL 6 files in this folder
   (index.html, manifest.json, sw.js, icon-192.png, icon-512.png,
   icon-512-maskable.png) -> Commit changes
4. Settings -> Pages -> Source: "Deploy from a branch" ->
   Branch: main, folder: / (root) -> Save
5. Wait ~2 minutes. Your app URL appears at the top:
   https://YOURNAME.github.io/angavu-pos/

## Install on sellers' phones
- Android (Chrome): open the URL -> Chrome shows "Install app"
  (or menu -> "Install app") -> Angavu POS icon appears with
  its own splash screen and no browser bar.
- iPhone (Safari): open the URL -> Share -> "Add to Home Screen".

First time only: if the screen stays blank after the splash,
tap the gold "Blank screen? Tap to sign in" button, sign in to
Google once, then reopen the app. After that it loads directly.

## Updating the POS later
Nothing to do here — the app shell always loads the live POS
from your /exec URL. Only edit index.html if the /exec URL
itself ever changes (i.e., if you create a brand-new deployment
instead of updating the existing one — avoid that).

Share with sellers: "Install Angavu POS: https://YOURNAME.github.io/angavu-pos/"
