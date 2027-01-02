# Changelog

Semua perubahan penting proyek ini didokumentasikan di file ini.
Format versi mengikuti versionName di `app/build.gradle.kts` dan tag rilis.

## [2.0.0] - 2027-01-02

Rilis mayor pertama setelah 1.7.1, mencakup seluruh perubahan sejak tag `1.7.1`.

### Features
- Menambahkan dukungan kernel `dead-butterflies`, `pitchkernel`, dan `R12`.
- Memperluas deteksi kernel E404R; pencocokan berbasis string tanpa host check.
- Menambahkan layer telemetry native Rust (JNI) dengan fallback Kotlin, beserta prebuilt `libnkm_telemetry.so` untuk `arm64-v8a`.
- Menambahkan unit test untuk `CompressionUtils`, `SysfsHelper`, `DexoptRepository`, `AppProfileEntity`, `CustomTunableRepository`, `KernelFeatureRepository`, dan `KernelSupportConfig`.
- Memperluas deskripsi fitur di `FeatureInfoDialog`.
- Menambahkan CI build APK debug dan release bertanda tangan, beserta publikasi GitHub Release.

### Fixes
- Memperbaiki sinkronisasi background blocker list.
- Memperbaiki label CPU cluster, race saat loading cluster, dan stale entry pada dynamic topology.
- Menyimpan riwayat grafik saat flow restart.
- Mengganti `collectAsState` dengan `collectAsStateWithLifecycle` di HomeScreen.
- Memindahkan update notifikasi `BatteryMonitorService` dan `AppMonitorService` dari main thread.
- Menghapus force-unwrap dan null assertion di seluruh codebase.
- Mengaktifkan Room schema export tanpa destructive migration.
- Memperbaiki konsistensi satuan, thread safety, dan menghapus dead code.
- Memperbaiki wiring dialog cluster card di TuningScreen.
- Menghapus host check untuk kernel E404R.
- Memperbaiki dukungan `R12` pada daftar signature kernel.

### Performance
- Menghentikan polling realtime saat Activity tidak `RESUMED`.
- Deduplikasi panggilan JNI dan menghapus `runBlocking` dari polling memory.
- Mengurangi overhead shell SELinux dan full re-fetch GPU.
- Menghapus magic delay di `loadCpuData` dan `loadRamData`.
- Menghilangkan periodic main-thread wakeup di `BatteryMonitorService`.

### Refactor
- Memecah screen besar menjadi dialog/card terpisah dan merapikan struktur UI.
- Menata `PreferenceManager` dengan pemisah domain.
- Mengekstrak `KernelFeatureRepository`, `SysfsHelper`, `KernelInfoProvider`, dan monitor CPU/Battery/Memory.
- Konsolidasi viewmodel dan sentralisasi shape dialog (`NkmDialog`).

### Build & CI
- Mengaktifkan `isShrinkResources` untuk build release.
- Menaikkan `compileSdk` ke 37 dan `compileSdkMinor` ke 2.
- Menandatangani APK release melalui `keystore.properties` / repository secrets.
- Menambahkan workflow CI untuk build APK debug + release dan GitHub Release.
- Menurunkan Kotlin ke `2.4.21` agar kompatibel dengan Hilt 2.61 (`kotlin-metadata-jvm` maksimal 2.4.0).
- Untrack artifact build `app/release` dan memperbarui `.gitignore`.

### Dependencies
- Memperbarui Compose BOM `2026.12.00`, Material3 `1.6.0-alpha03`, AGP `9.5.3`, Gradle `9.9.4`, Hilt `2.61`, KSP `2.3.16`, Room `2.8.5`, Robolectric `4.18.1`, Guava `33.8.0-android`, dan dependensi lainnya.
