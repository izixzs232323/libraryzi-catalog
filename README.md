# LibraryZi — Public Static Catalog, OTA Feed & Releases

Public static catalog metadata, release landing page, OTA update manifest, and compiled PS4 PKG releases for **LibraryZi** (`v2.4.7`).

> This repository hosts **public catalog metadata, documentation, and compiled PKG releases only**. Source code is kept private.

## Live Release Page & Direct Links

- **Release Page:** https://izixzs232323.github.io/libraryzi-catalog/
- **Latest PKG Download:** https://github.com/izixzs232323/libraryzi-catalog/releases/download/v2.4.7/LibraryZi_v2.4.7.pkg
- **All Releases:** https://github.com/izixzs232323/libraryzi-catalog/releases
- **Support Page:** https://izixzs232323.github.io/libraryzi-catalog/support.html

## Static Catalog & OTA Endpoints

| Endpoint | Description |
| :--- | :--- |
| https://izixzs232323.github.io/libraryzi-catalog/catalog_index.json | CUSA Title ID & canonical slug index mapping to public Steam Fastly CDN `logo_2x.png` URLs (`44` logos, `106` CUSA aliases). |
| https://izixzs232323.github.io/libraryzi-catalog/players_online.json | Compact player count, split-screen co-op, and online service metadata (`49` titles). |
| https://izixzs232323.github.io/libraryzi-catalog/version.json | OTA update manifest with version, direct GitHub Release URL, and SHA-256 checksum. |

## Current Release — `LibraryZi_v2.4.7.pkg`

- **Size:** `12,517,376` bytes (`11.94 MB`)
- **SHA-256:** `F2D7146038210C1F25C9B12BEC5DF92874B4C80486C8A067B439F48F09BDDD56`
- **Highlights:** Smooth 24 FPS gameplay video previews, silent background updates with one-click Restart & Update, refreshed 3-card liquid glass launch intro, cleaner Option A Update screen, and faster return to your running game when pressing the PS button.
- **Profile:** `TITLE_ID=LIBZ00001`, `CATEGORY=gde` MiniApp, FW `9.00–12.02` GoldHEN
- **Upgrade Note:** Users on `v1.6.1–v2.4.6` (`gde`) can install directly over their existing app. Users on `v1.5.x` or older (`gd`) must uninstall the old icon from PS4 Home (`Options -> Delete`) first before installing.

## Third-Party Licenses

See [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
