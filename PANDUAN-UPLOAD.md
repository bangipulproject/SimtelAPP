# Upload ke GitHub — bangipulproject/SimtelAPP

## Cara cepat (langsung work, tanpa GitHub Release)
Upload **dua file ini ke root branch `main`** repositori `bangipulproject/SimtelAPP`:

1. `update.json`
2. `SimtelPortalTiket-v1.0.2.apk`

Setelah itu aplikasi akan membaca:
`https://raw.githubusercontent.com/bangipulproject/SimtelAPP/main/update.json`

 dan mengunduh APK dari `apkUrl` di dalam JSON tersebut.

## Cara rilis berikutnya (force update)
1. Di `app/build.gradle`, naikkan `versionCode` dan `versionName` (mis. `4` / `1.0.3`).
2. Build release, lalu salin APK ke `github-release/SimtelPortalTiket-v1.0.3.apk`.
3. Ubah `update.json`:
   - `"version": "1.0.3"`
   - `"versionCode": 4`
   - `"minSupportedVersion": "1.0.3"`
   - `"apk": "SimtelPortalTiket-v1.0.3.apk"`
   - `"apkUrl": "https://raw.githubusercontent.com/bangipulproject/SimtelAPP/main/SimtelPortalTiket-v1.0.3.apk"`
   - `"releaseNotes": "..."`
4. Upload APK + `update.json` (commit/override di branch `main`), atau buat GitHub Release dengan tag `v1.0.3` dan lampirkan APK.

Aplikasi versi lama akan **diblokir tidak bisa dibuka** selama versinya lebih rendah dari
`version` / `minSupportedVersion` / `versionCode` di `update.json`, dengan tombol
**Cek Release Terbaru** dan **Unduh & Pasang Update**. Blokiran tetap berlaku walau
internet terputus, dan otomatis hilang setelah APK baru terpasang.

Catatan: bila `update.json` belum ada, aplikasi fallback ke GitHub Releases API
(`https://api.github.com/repos/bangipulproject/SimtelAPP/releases/latest`).
