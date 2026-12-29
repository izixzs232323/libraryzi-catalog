# Third-Party Licenses & Attributions — LibraryZi

LibraryZi incorporates or relies on the following open-source libraries, assets, and toolchains. All original copyrights and licenses remain with their respective authors.

---

## Toolchain & PS4 Runtime Libraries

- **OpenOrbis PS4 Toolchain** — MIT License  
  https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain  
  Used to compile and link PS4 ELF/FSELF binaries and generate `.gp4` metadata.

- **LibOrbisPkg (`PkgTool`)** — GNU GPLv3 / Upstream License  
  https://github.com/maxton/LibOrbisPkg  
  Used at build time to generate `param.sfo` and assemble fake `.pkg` archives.

- **ps4-libjbc** (`third_party/libjbc/`) — by sleirsgoevy  
  https://github.com/sleirsgoevy/ps4-libjbc  
  Fallback scoped credential elevation on firmwares where GoldHEN SDK syscall 500 is unavailable. (Upstream repository does not include a formal LICENSE file; credited here with respect to the author.)

- **GoldHEN Plugins SDK Interface (Syscall 500)** — by SiSTRo & GoldHEN contributors  
  https://github.com/GoldHEN/GoldHEN_Plugins_SDK  
  Used solely through runtime syscall 500 (`sys_sdk_cmd`) when GoldHEN is active.

---

## Embedded C/C++ Libraries

- **SQLite3** (`third_party/sqlite/`) — Public Domain  
  https://www.sqlite.org/  
  Used strictly in read-only in-memory mode (`sqlite3_deserialize`) to inspect `app.db` safely.

- **pl_mpeg.h** (`third_party/pl_mpeg.h`) — MIT License (Dominic Szablewski)  
  https://github.com/phoboslab/pl_mpeg  
  Single-header MPEG-1 video decoder for optional looping backdrop previews.

- **stb_image.h / stb_truetype.h** (`third_party/stb/`) — MIT License / Public Domain (Sean Barrett)  
  https://github.com/nothings/stb  
  PNG/JPEG decoding and TrueType font rasterization.

- **QR Code Generator (`qrcodegen`)** (`third_party/qrcodegen/`) — MIT License (Project Nayuki)  
  https://github.com/nayuki/QR-Code-generator  
  Crisp vector-to-integer-pixel QR code rendering for the optional Support & About screen.

- **libcurl** (`third_party/ps4_net/`, via PacBrew `ps4-openorbis-libcurl`) — curl License (MIT-like)  
  https://curl.se/

- **Mbed TLS** (`third_party/ps4_net/`, via PacBrew `ps4-openorbis-mbedtls`) — Apache License 2.0  
  https://github.com/Mbed-TLS/mbedtls

- **zlib** (`third_party/ps4_net/`, via PacBrew `ps4-openorbis-zlib`) — zlib License  
  https://www.zlib.net/

- **Mozilla Root CA Bundle (`cacert.pem`)** (`assets/certs/cacert.pem`) — MPL-2.0  
  https://curl.se/docs/caextract.html

---

## Typography, Icons & UI Design Inspirations

- **Readex Pro** (`assets/fonts/`) — SIL Open Font License 1.1 (`assets/fonts/OFL-ReadexPro.txt`)  
  https://fonts.google.com/specimen/Readex+Pro

- **Lucide Icons** — ISC License  
  https://lucide.dev/

- **Dinggao Optical Liquid Glass Physics** (`VaneAi888/dinggao-ui`) — MIT License  
  https://github.com/VaneAi888/dinggao-ui  
  Optical SDF refraction, bezel RGB dispersion, and spring physics ported natively to C++17 software rendering.

- **Community Inspirations**  
  Itemzflow (LightningMods), Apollo Save Tool & GoldHEN Cheats Manager (bucanero), Payload Guest, and LaunchBox GamesDB (metadata indexing).

---

## Trademark & Copyright Notice

LibraryZi is an independent, non-commercial community homebrew launcher. It contains **zero** copyrighted Sony SDK binaries, **zero** retail keys, **zero** pirated game assets, and **zero** PlayStation trademarks inside its bundled case templates. Game icons/backdrops displayed by the app are read locally from the user's own console installation (`/user/appmeta/`), and optional transparent logos fetched via the 1-click catalog are downloaded directly from public CDNs by the user's console.
