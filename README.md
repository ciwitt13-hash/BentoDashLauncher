# BentoDash Launcher (AC8227L Edition)

Native Android launcher (Kotlin, `minSdk 26`, `targetSdk 29` / Android 10) bergaya **Bento Grid landscape** ala GoldenDash untuk head unit **AC8227L (RAM 2GB, ROM 16GB, firmware `ZXDZ_2021.06.09.18_1100`)**.

Dibangun menggunakan **Android Views + XML + ViewBinding + Canvas 2D ringan** (tanpa Jetpack Compose, tanpa real-time blur, tanpa OkHttp/Retrofit) agar ukuran APK kecil, cold-start cepat, dan hemat RAM 2GB di GPU Mali-450.

---

## Ringkasan Fitur

- **Scaling aman 1280×720 ↔ 1024×600** (160dpi / 213dpi / 240dpi) menggunakan proporsi `layout_weight` serta bucket dimensi `values/`, `values-h480dp/`, dan `values-h580dp/`.
- **3 Mode Tema (ganti instan tanpa restart)**:
  - **Terang**: krem/keemasan lembut dengan teks gelap hangat.
  - **Gelap**: biru-keunguan pekat dengan border tipis.
  - **Otomatis**: otomatis gelap pukul **18:00–05:59**, terang pukul **06:00–17:59** (`ACTION_TIME_TICK`).
- **Sidebar vertikal 5 ikon** (Home, Navigasi, Media, Semua Aplikasi, Pengaturan) dengan opsi posisi **Kiri / Kanan** instan + tombol cepat siklus tema.
- **Mode Pratinjau Layout (`PreviewActivity`)**: buka dari **Pengaturan → Buka Mode Pratinjau Layout** untuk memeriksa tema Terang/Gelap, sidebar Kiri/Kanan, speedometer On/Off, serta simulasi rasio **1280×720 vs 1024×600**.
- **9 Pintasan Utama Wajib** (+ fallback dialog pilih package bila nama package berbeda di firmware):
  1. Radio (FM bawaan)
  2. Music (USB)
  3. Video
  4. Bluetooth
  5. BT Music
  6. File Manager
  7. Maps
  8. Car Settings
  9. Settings
- **Halaman Home**:
  - Jam besar + detik + tanggal Indonesia (`DateIdFormatter` kebal locale ICU yang dipangkas firmware).
  - Cuaca & nama kota via **Open-Meteo** (tanpa API key) + fallback reverse geocoding (`Geocoder` → BigDataCloud) + cache offline + pilih kota manual.
  - **Speedometer GPS 0–140 km/j** (fallback otomatis ke `0` bila GPS hilang > 5 detik + toggle sembunyi/tampil).
  - Grid 3×3 pintasan (tekan lama atau tombol **Edit** untuk ganti package, tukar posisi, atau reset).
  - Kartu pemutar media (`MediaSessionManager` + `NotificationListenerService`, fallback ke `ACTION_MEDIA_BUTTON` standar & tombol cepat **USB** / **BT**).
  - Slider Volume (`AudioManager.STREAM_MUSIC` + Mute) dan Kecerahan (`Settings.System.SCREEN_BRIGHTNESS` / fallback kecerahan window) **tanpa hook khusus NWD**.
- **Halaman Semua Aplikasi**: pencarian, tab `Semua / Navigasi / Media / Sistem`, urut `A–Z / Sering Dibuka`, sembunyikan/tampilkan aplikasi, opsi tekan lama, dan mini-player bawah.
- **Halaman Pengaturan**: status izin live (`Lokasi`, `Notifikasi Media`, `Overlay`, `Kecerahan Sistem`), tombol `Pilih Home App`, tombol cepat `Settings Android` & `Car Settings`, kota cuaca, kelola 9 pintasan, dan tombol Mode Pratinjau Layout.
- **Intent Filter Launcher**: `ACTION_MAIN` + `CATEGORY_LAUNCHER` + `CATEGORY_HOME` + `CATEGORY_DEFAULT`.

---

## Struktur Proyek

```text
BentoDashLauncher/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── gradle/wrapper/gradle-wrapper.properties
├── README.md
└── app/
    ├── build.gradle.kts
    ├── proguard-rules.pro
    └── src/main/
        ├── AndroidManifest.xml
        ├── java/com/bentodash/launcher/
        │   ├── BentoDashApp.kt
        │   ├── data/
        │   │   ├── AppRepository.kt
        │   │   ├── PrefsManager.kt
        │   │   ├── ShortcutCatalog.kt
        │   │   └── WeatherClient.kt
        │   ├── service/
        │   │   └── MediaListenerService.kt
        │   ├── ui/
        │   │   ├── MainActivity.kt
        │   │   ├── PreviewActivity.kt
        │   │   ├── adapter/AppsAdapter.kt
        │   │   ├── dialog/PackagePickerDialog.kt
        │   │   ├── theme/
        │   │   │   ├── BentoThemeStyler.kt
        │   │   │   └── ThemePalette.kt
        │   │   └── view/SpeedometerView.kt
        │   └── util/
        │       ├── DateIdFormatter.kt
        │       └── PermissionHelper.kt
        └── res/
            ├── drawable/               (ikon vektor ringan & shape XML)
            ├── layout/
            │   ├── activity_main.xml
            │   ├── activity_preview.xml
            │   ├── view_page_home.xml
            │   ├── view_page_apps.xml
            │   ├── view_page_settings.xml
            │   ├── item_shortcut_tile.xml
            │   ├── item_app_grid.xml
            │   ├── dialog_package_picker.xml
            │   └── item_picker_app.xml
            ├── mipmap-anydpi-v26/
            ├── values/                 (baseline 1024x600 padat)
            ├── values-h480dp/          (1280x720 hdpi / 1024x600 tvdpi)
            └── values-h580dp/          (1024x600 / 1280x720 mdpi)
```

---

## Cara Build APK Debug & Release

> Catatan: Karena proyek ini menggunakan Android Gradle Plugin 8.2.2, pastikan Anda memiliki **Android Studio (Hedgehog atau lebih baru)** dengan **JDK 17** dan **Android SDK Platform 34**.

### A. Lewat Android Studio (Paling Mudah)
1. Buka **Android Studio → Open** lalu pilih folder `BentoDashLauncher`.
2. Tunggu Gradle Sync selesai (Android Studio akan otomatis membuat `gradlew` & `local.properties`).
3. **Pratinjau Layout sebelum build**:
   - Buka `res/layout/activity_main.xml` atau `view_page_home.xml` di tab **Split/Design**, pilih ukuran layar **1024×600** atau **1280×720** landscape.
   - Atau jalankan di emulator → **Pengaturan → Buka Mode Pratinjau Layout** untuk cek Terang/Gelap, Sidebar Kiri/Kanan, dan simulasi 1280×720 ↔ 1024×600.
4. **Build APK Debug**:
   - Menu **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
   - File hasil: `app/build/outputs/apk/debug/app-debug.apk`.
5. **Build APK Release (Signed)**:
   - Menu **Build → Generate Signed Bundle / APK... → APK**.
   - Buat keystore baru (mis. `bentodash-release.jks`), simpan password dengan aman.
   - Pilih Build Variant **release** → **Create**.
   - File hasil: `app/build/outputs/apk/release/app-release.apk`.

### B. Lewat Command Line (setelah Gradle Wrapper tersedia)
```powershell
# APK Debug
.\gradlew.bat assembleDebug

# APK Release (butuh signingConfigs di app/build.gradle.kts atau sign via apksigner)
.\gradlew.bat assembleRelease
```

---

## Pemasangan via Flashdisk FAT32 di Head Unit AC8227L

1. **Siapkan Flashdisk**:
   - Format flashdisk ke **FAT32** (cluster default).
   - Salin file APK (`app-debug.apk` atau `app-release.apk`) ke root flashdisk (misal `BentoDash-1.0.0.apk`).
2. **Instal di Head Unit (`ZXDZ_2021.06.09.18_1100`)**:
   - Colok flashdisk ke port USB HU.
   - Buka **File Manager** bawaan → pilih USB → ketuk file `BentoDash-1.0.0.apk`.
   - Jika diminta izin *"Sumber tidak dikenal"* / *"Install unknown apps"*, aktifkan untuk File Manager.
   - Tekan **Install → Open**.
3. **Konfigurasi Awal (Penting)**:
   - Di halaman **Pengaturan** BentoDash:
     1. Aktifkan **Izin Lokasi (GPS)** untuk speedometer & cuaca lokal.
     2. Aktifkan **Akses Notifikasi Media** untuk sinkronisasi judul/artist/cover MediaSession.
     3. *(Opsional)* Aktifkan **Overlay** & **Kecerahan Sistem** (agar slider kecerahan mengatur brightness global HU).
   - Coba ketuk 9 pintasan utama di **Home**. Bila ada yang belum otomatis cocok dengan package firmware `ZXDZ_2021.06.09.18_1100`, dialog fallback **Pilih Aplikasi** akan otomatis muncul.
4. **Jadikan Launcher Utama (Default Home)**:
   - Setelah semua pintasan dan tampilan cocok, tekan **Pengaturan → Pilih Home App** → pilih **BentoDash → Selalu (Always)**.
   - **Cara rollback aman**: kapan saja ingin kembali ke launcher bawaan HU, buka **Pengaturan → Pilih Home App** (atau Settings Android → Apps → Default apps → Home app) lalu pilih launcher asli.
