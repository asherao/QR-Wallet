# QR-Wallet

A minimal, dark-mode, offline wallet for QR codes, library card barcodes and store barcodes. Runs in the browser, installs on Android as an app, and keeps everything on your device.

## Features

- **Add codes** by camera scan, image import, typing or pasting a value, or restoring a backup file.
- **Display** codes full screen on a white panel, with the screen kept awake.
- **Organize** with categories, favorites (starred codes sort first), search, and A-Z or newest sorting.
- **Edit or delete** any code, with a live preview.
- **Back up and restore** from the menu (top right) as a JSON file.
- **Works offline** after the first load. No accounts, no tracking, no network requests.

## Supported types

| Type | Add by typing | Notes |
|------|---------------|-------|
| QR code | Yes | Up to about 210 characters |
| Code 128 | Yes | Digits or standard ASCII |
| Code 39 | Yes | Letters, digits and `- . $ / + %` and space |
| EAN-13, EAN-8, UPC-A | Yes | Check digit is added or verified |
| Aztec, Data Matrix, PDF417, others | No | Saved as a cropped image from a scan or imported photo |

## Files

| File | Purpose |
|------|---------|
| `index.html` | The whole app |
| `manifest.webmanifest` | Install details (name, icons, colors) |
| `sw.js` | Service worker for offline use |
| `icon-192.png`, `icon-512.png` | App icons |

## Publish on GitHub Pages

1. Create a public repository.
2. Upload all files to the top level of the repo.
3. Go to **Settings > Pages**, choose branch `main` and folder `/ (root)`, then **Save**.
4. Open `https://YOURNAME.github.io/REPONAME/` after a minute.

## Install on Android

Open the published link in Chrome, tap the menu, then **Install app** (or **Add to Home screen**). If the option is missing, reload once and check again.

## Make an APK (optional)

Paste the published link into [pwabuilder.com](https://www.pwabuilder.com), choose **Android**, and download the package.

## Notes

- **Camera scanning** needs HTTPS (GitHub Pages provides this) and a browser that supports the Barcode Detection API, such as Chrome on Android. If live scanning is unavailable, use **From image** instead.
- **Brightness:** the **Full bright** button on the code display screen turns the whole screen white and keeps it awake, which is the most a web page can do. For more, raise the system brightness too.
- **Data storage:** codes are stored in your browser's local storage on this device. Clearing site data erases them, and the installed app and the browser tab may not share the same storage, so export a backup before switching.
- **Updating the app:** after changing files, edit the version in `sw.js` (`qr-wallet-v1` to `qr-wallet-v2`) so installed copies refresh.
- **Verification:** the QR generator was checked by decoding test codes. The 1D barcode generators were checked structurally only, so test a scan of each type you rely on.
