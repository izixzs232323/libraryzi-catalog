# LibraryZi — Public Static Catalog, OTA Feed & Releases

Public static catalog metadata, release landing page, OTA update manifest, and compiled PS4 PKG releases for **LibraryZi** (2.4.0-rc1).

> This repository hosts **public catalog metadata, documentation, and compiled PKG releases only**. Source code is kept private.

## Live Release Page & Direct Links

- **Release Page:** https://izixzs232323.github.io/libraryzi-catalog/
- **Latest PKG Download:** https://github.com/izixzs232323/libraryzi-catalog/releases/download/v2.4.0-rc1/LibraryZi_v2.4.0-rc1.pkg
- **All Releases:** https://github.com/izixzs232323/libraryzi-catalog/releases
- **Support Page:** https://izixzs232323.github.io/libraryzi-catalog/support.html

## Static Catalog & OTA Endpoints

| Endpoint | Description |
| :--- | :--- |
| https://izixzs232323.github.io/libraryzi-catalog/catalog_index.json | CUSA Title ID & canonical slug index mapping to public Steam Fastly CDN logo_2x.png URLs (44 logos, 106 CUSA aliases). |
| https://izixzs232323.github.io/libraryzi-catalog/players_online.json | Compact player count, split-screen co-op, and online service metadata (49 titles). |
| https://izixzs232323.github.io/libraryzi-catalog/version.json | OTA update manifest with version, direct GitHub Release URL, and SHA-256 checksum. |

## Current Release — LibraryZi_v2.4.0-rc1.pkg

- **Size:** 12,386,304 bytes (11.81 MB)
- **SHA-256:** 3F76AA48AE94426330DD858839C16AB89D53AEB5C0427AD4E144F521BCA267DB
- **Profile:** TITLE_ID=LIBZ00001, CATEGORY=gde MiniApp, FW 9.00–12.02 GoldHEN
- **Upgrade Note:** Users on 1.6.1–v2.3.6 (gde) can install directly over their existing app. Users on 1.5.x or older (gd) must uninstall the old icon from PS4 Home (Options -> Delete) first before installing.

## Third-Party Licenses

See [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
