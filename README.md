# morphe-youtube

Automated GitHub Actions builder for patched **YouTube** (`arm64-v8a`) APKs using official [Morphe Patches](https://github.com/MorpheApp/morphe-patches) and [Morphe CLI](https://github.com/MorpheApp/morphe-cli).

## Build Configuration

- **App:** YouTube (non-root APK, `arm64-v8a` only — unused native ABIs stripped for smaller downloads)
- **Patches:** Exclusive mode with 47 selected patches (46 listed in `config.toml` plus `GmsCore support`, which is injected automatically in APK mode)
- **Signing:** Signed with a private `morphe.keystore` stored in GitHub Actions Secret `MORPHE_KEYSTORE_B64` (never committed to Git)
- **Schedule:** Checks daily for upstream Morphe patch or supported YouTube updates and only publishes a new GitHub Release when an update is available

## Obtainium Setup (Android)

1. Install **Obtainium** and grant it **Install unknown apps** permission (disable battery optimization for background checks).
2. Tap **Add App** and paste:
   ```
   https://github.com/Mr-T-443/morphe-youtube
   ```
3. Under **Filter APKs by regular expression**, enter:
   ```
   youtube-morphe-.*arm64-v8a\.apk
   ```
4. Enable **Fallback to older releases** (helpful if more apps are added later).
5. Tap **Add**, then **Install**. Make sure **MicroG** is installed on your phone for non-root YouTube.

## Manual Trigger

To rebuild on demand without waiting for the daily schedule, open **Actions → Build Modules → Run workflow**.
