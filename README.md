# Slow Pour

A two-minute pour-over ritual. Weigh, grind, bloom, pour and breathe, then leave a cup on your shelf.

This folder is the standalone version of the app, ready for Vercel. Once it's deployed, you can add it to a phone's home screen. It then opens full-screen like an app and keeps working offline after the first visit.

## What's inside

| File | What it does |
|---|---|
| `index.html` | The whole app: art, sound, brewing steps, shelf and journal |
| `manifest.webmanifest` | App name, colours and icons for "Add to Home Screen" |
| `sw.js` | Service worker that caches the app so it works offline |
| `vercel.json` | Headers so the service worker always updates |
| `icons/` | App icons: 192, 512, maskable 512, Apple touch icon and favicon |
| `og.png` | The preview image shown when the link is shared (1200 × 630) |

There's no build step and no dependencies. It's a static site.

## Deploy with GitHub and Vercel

1. Create a new GitHub repository, for example `slow-pour`.
2. Upload the contents of this folder to the root of the repo, so `index.html` sits at the top level.
3. In Vercel, choose **Add New → Project**, import the repo, and keep these settings:
   - Framework preset: **Other**
   - Build command: leave empty
   - Output directory: leave empty, or set it to `.`
4. Click **Deploy**. Every push to `main` redeploys it.

## Add to your phone

- **iPhone (Safari):** open the site, tap **Share**, then **Add to Home Screen**.
- **Android (Chrome):** open the site, tap **⋮**, then **Install app** (or **Add to Home screen**).

## Link preview

`index.html` points to the preview image as `/og.png`. Some apps (LINE, Facebook, Slack) only show the image when it's a full web address. After deploying, change the two image tags in `index.html` to your real address, for example:

```html
<meta property="og:image" content="https://slow-pour.vercel.app/og.png">
<meta name="twitter:image" content="https://slow-pour.vercel.app/og.png">
```

## Good to know

- **Where cups are saved:** in the browser of each device (localStorage). Cups don't sync between devices. Use **Export journal** and **Import a backup** at the bottom of the journal to move or back up cups, including ones from the Claude version.
- **iPhone storage:** Safari can clear a website's data after about a week without a visit, unless the site was added to the home screen. Adding it to the home screen, or exporting a backup, keeps cups safe.
- **Vibration:** works on Android only. iPhone browsers don't allow websites to vibrate.
- **Offline:** after the first visit the app and its fonts are cached. To push an update to everyone's cache, change `VERSION` in `sw.js` (for example to `slow-pour-v2`).
- **Sound:** starts after the first tap, because browsers block audio until then. On iPhone it plays even with the silent switch on and follows the volume buttons, like music. The speaker button in the app mutes it.
