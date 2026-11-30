# Changelog

All notable changes to this package will be documented in this file.

## [1.0.3] - 2026-11-30
### Fixed
- Removed the orphan `SDK/AppsFlyer/Windows/AppsFlyerLib.pdb.meta` (the `.pdb` is excluded by `.gitignore`), which made Unity warn "A meta data file (.meta) exists but its asset ... can't be found".

## [1.0.2] - 2026-11-30
### Fixed
- Removed `Lib~.meta`: Unity ignores folders ending in `~`, so their `.meta` caused a warning on install.

## [1.0.1] - 2026-11-30
### Changed
- Package renamed from `com.unity.appsflyer` to `com.se7en.appsflyer` and now depends on `com.se7en.core`. The GitHub repository was renamed to `thoxuong92/com.se7en.appsflyer`. First published under the new name as 1.0.0 on 2026-11-30.
- Published to the SE7EN UPM registry `https://upm.se7engames.com`. The `Publish UPM` workflow publishes every new version pushed to `main`.

### Fixed
- Added the missing `LICENSE.meta`; Unity ignored the file when the package was installed.

## [1.0.0] - 2026-08-25
### Added
- Standardized package structure for Unity Package Manager (UPM).
- Integrated `AppsFlyerTrackingProvider` implementing `Unity.Core.Services.Tracking.ITrackingProvider` & `Unity.Core.Services.Analytics.IAnalyticsProvider`.
- Added Impression-Level Ad Revenue logging support via `AppsFlyer.logAdRevenue`.
- Added `AppsFlyerEditorWindow` for configuration management.
- Included official AppsFlyer Unity Plugin v6.16.2.
- Added `link.xml` for IL2CPP stripping safety.
