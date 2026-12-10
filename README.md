# morphe-youtube

Automated GitHub Actions builder for patched **YouTube** and **Gboard** (`arm64-v8a`) APKs using [Morphe CLI](https://github.com/MorpheApp/morphe-cli).

## Build Configuration

- **YouTube (`YouTube-Morphe`):** Official [MorpheApp/morphe-patches](https://github.com/MorpheApp/morphe-patches), non-root APK (`arm64-v8a` only, unused native ABIs stripped), exclusive mode with 47 selected patches (46 listed in `config.toml` plus automatic `GmsCore support`).
- **Gboard (`Gboard-Morphe`):** [jasonwu1994/Gboard-patches](https://github.com/jasonwu1994/Gboard-patches), `arm64-v8a` APK with 10 excluded patches (36 enabled patches, including `Package Rename` to `dev.jason.com.google.android.inputmethod.latin` / `GboardWu` so it installs alongside stock system Gboard).
- **Signing:** Both APKs are signed with a private `morphe.keystore` stored in GitHub Actions Secret `MORPHE_KEYSTORE_B64` (never committed to Git).
- **Schedule:** The `CI` workflow checks daily (`16:00 UTC` / `21:30 IST`) for new upstream patch releases per app and only builds and publishes whichever app(s) have an update.

## Obtainium Setup (Android)

Install **Obtainium**, grant **Install unknown apps**, and set battery usage to **Unrestricted**. Add the same repository URL (`https://github.com/Mr-T-443/morphe-youtube`) once per app:

### YouTube
- **Release options:** Keep **Fallback to older releases** **ON**.
- **Version detection:** Turn **Use release date as version string (pseudo-version)** **ON**.
- **APK selection → Filter links by regex:**
  ```
  youtube-morphe-.*arm64-v8a\.apk
  ```
- Install **MicroG-RE** (`https://github.com/MorpheApp/MicroG-RE`, filter `-icon-arm64-v8a\.apk$` or `-noicon-arm64-v8a\.apk$`) for non-root YouTube.

### Gboard
- **Release options:** Keep **Fallback to older releases** **ON** (important so YouTube-only releases do not break Gboard checks).
- **Version detection:** Turn **Use release date as version string (pseudo-version)** **ON**.
- **APK selection → Filter links by regex:**
  ```
  gboard-morphe-.*arm64-v8a\.apk
  ```

## Manual Trigger

- **Build only updated apps (daily check):** Open **Actions → CI → Run workflow**.
- **Force rebuild all apps:** Open **Actions → Build Modules → Run workflow**.
