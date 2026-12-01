# Changelog

All notable changes to this package will be documented in this file.

## [1.0.6] - 2026-12-01
### Fixed
- In a player build the whole `Unity.AppsFlyer` assembly was removed by managed code stripping, so on a device the AppsFlyer provider never registered and the AppsFlyer SDK was never started. Nothing references the assembly (the provider registers itself with `[RuntimeInitializeOnLoadMethod]`), and Unity does not read the `link.xml` shipped inside a package. The assembly is now marked `[assembly: AlwaysLinkAssembly]`.

## [1.0.5] - 2026-11-30
### Changed
- `author.name` is now `SE7EN` (was `joukyuu`), so Unity Package Manager lists the package under "Packages - SE7EN".

## [1.0.4] - 2026-11-30
### Changed
- Updated the bundled AppsFlyer Unity plugin from 6.16.21 to 6.17.1 (native Android SDK 6.17.0, iOS SDK 6.17.1). See the [AppsFlyer changelog](https://github.com/AppsFlyerSDK/appsflyer-unity-plugin/blob/master/CHANGELOG.md).
- The plugin now includes the AppsFlyer Purchase Connector (`AppsFlyerPurchaseConnector`), and its dependencies (`com.appsflyer:purchase-connector:2.1.0` on Android, the `PurchaseConnector` pod on iOS) are resolved by EDM4U.

### Fixed
- `SDK/AppsFlyer/package.json` reported the plugin as 6.16.2 although the code was 6.16.21; it now matches the bundled plugin.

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
