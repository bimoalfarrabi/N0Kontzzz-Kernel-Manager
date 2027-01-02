# Changelog

All notable changes to this project are documented in this file.
Versioning follows `versionName` in `app/build.gradle.kts` and release tags.

## [2.0.0] - 2027-01-02

First major release after 1.7.1, covering all changes since tag `1.7.1`.

### Features
- Added kernel support for `dead-butterflies`, `pitchkernel`, and `R12`.
- Expanded E404R kernel detection; string match only without host check.
- Added Rust native telemetry layer (JNI) with Kotlin fallback, plus prebuilt `libnkm_telemetry.so` for `arm64-v8a`.
- Added unit tests for `CompressionUtils`, `SysfsHelper`, `DexoptRepository`, `AppProfileEntity`, `CustomTunableRepository`, `KernelFeatureRepository`, and `KernelSupportConfig`.
- Expanded feature descriptions in `FeatureInfoDialog`.
- Added CI for signed debug and release APK builds, including GitHub Release publishing.

### Fixes
- Fixed background blocker list synchronization logic.
- Fixed CPU cluster labels, cluster loading race, and stale entries on dynamic topology.
- Persisted graph history across flow restarts.
- Replaced `collectAsState` with `collectAsStateWithLifecycle` in HomeScreen.
- Moved notification updates off the main thread in `BatteryMonitorService` and `AppMonitorService`.
- Removed force-unwraps and null assertions across the codebase.
- Enabled Room schema export without destructive migration.
- Fixed unit consistency, thread safety, and removed dead code.
- Fixed cluster card dialog wiring in TuningScreen.
- Removed host check for E404R kernel.
- Fixed `R12` support in the kernel signature list.

### Performance
- Stopped realtime polling when Activity is not `RESUMED`.
- Deduplicated JNI calls and removed `runBlocking` from memory polling.
- Reduced SELinux shell overhead and dropped full GPU re-fetch.
- Removed magic delays in `loadCpuData` and `loadRamData`.
- Eliminated periodic main-thread wakeups in `BatteryMonitorService`.

### Refactor
- Split large screens into extracted dialogs/cards and cleaned up UI structure.
- Organized `PreferenceManager` with domain section dividers.
- Extracted `KernelFeatureRepository`, `SysfsHelper`, `KernelInfoProvider`, and CPU/Battery/Memory monitors.
- Consolidated viewmodels and centralized dialog shapes (`NkmDialog`).

### Build & CI
- Enabled `isShrinkResources` for release builds.
- Raised `compileSdk` to 37 and `compileSdkMinor` to 2.
- Signed release APKs via `keystore.properties` / repository secrets.
- Added CI workflow to build debug + release APKs and publish GitHub Releases.
- Downgraded Kotlin to `2.4.21` for Hilt 2.61 compatibility (`kotlin-metadata-jvm` supports up to 2.4.0).
- Untracked `app/release` build artifacts and updated `.gitignore`.

### Dependencies
- Updated Compose BOM `2026.12.00`, Material3 `1.6.0-alpha03`, AGP `9.5.3`, Gradle `9.9.4`, Hilt `2.61`, KSP `2.3.16`, Room `2.8.5`, Robolectric `4.18.1`, Guava `33.8.0-android`, and other dependencies.
