# Body Explorer VR

A WebXR human-anatomy game for elementary school kids. It works in the Meta Quest browser, on phones and on computers.

## Files

| File | What it is |
|---|---|
| `index.html` | The game |
| `manifest.webmanifest` | App name, colors and icons, so it can be installed like an app |
| `sw.js` | Keeps a copy of the game so it loads fast and works offline |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | App icons |

## Put it online with GitHub Pages (free)

1. Sign in at github.com and click **New repository**. Name it something like `body-explorer`, set it to **Public**, and click **Create repository**.
2. Click **uploading an existing file**, drag in **all** the files from this folder (not the folder itself), and click **Commit changes**.
3. Go to **Settings → Pages**. Under **Branch**, pick `main` and `/ (root)`, then click **Save**.
4. Wait a minute or two, then refresh. Your link will be:
   `https://YOUR-GITHUB-NAME.github.io/body-explorer/`

## Open it on your Meta Quest

**From your phone:** paste this into your phone's browser, with your link at the end:

```
https://www.oculus.com/open_url/?url=https://YOUR-GITHUB-NAME.github.io/body-explorer/
```

Sign in with the Meta account that's on your headset and choose your Quest. The page opens in the headset's browser.

**Or in the headset:** open the Browser app and type the link.

Then press **Enter VR**.
- Pull the **trigger** while pointing at a part to pick it.
- Push the **thumbstick** left or right to spin the body, or up and down to raise or lower it.
- Use the floating panel to switch between Explore and Quiz, turn the skin on or off, or turn on Read aloud.

Bookmark the page in the Quest browser so it's easy to find next time.

## Optional: make it an app in your Quest library

Once the site is live, Meta's Bubblewrap tool can turn it into an app package (APK):

1. Install Node.js 18 or newer, then run `npm install --global @meta-quest/bubblewrap-cli`.
2. Run `bubblewrap init --manifest=https://YOUR-GITHUB-NAME.github.io/body-explorer/manifest.webmanifest --metaquest`, then `bubblewrap build`.
3. Turn on Developer Mode for your headset in the Meta Horizon phone app (this needs a free Meta developer account). Then install the APK with Meta Quest Developer Hub.

Meta's guide: https://developers.meta.com/horizon/documentation/web/pwa-packaging/
