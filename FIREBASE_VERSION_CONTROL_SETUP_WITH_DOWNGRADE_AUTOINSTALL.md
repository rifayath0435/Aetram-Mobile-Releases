# Flutter Firebase Version Control & APK Update Management

**Universal implementation guide for any Flutter project (Android + iOS)**

Uses **Firebase Realtime Database** for update configuration and **GitHub Releases** for Android APK hosting and a store/distribution link for iOS. Supports multiple environments, optional/mandatory updates, upgrades, and rollbacks, with no app-store release needed to change the update target.

> **How to reuse this file:** replace every `{PLACEHOLDER}` with your project's values (see [Section 1](#1-project-placeholders)). Everything else is project-agnostic.

---

## Table of Contents

1. [Project placeholders](#1-project-placeholders)
2. [Objective](#2-objective)
3. [Architecture](#3-architecture)
4. [Firebase setup](#4-firebase-setup)
5. [Firebase data structure](#5-firebase-data-structure)
6. [Field reference](#6-field-reference)
7. [Environment detection](#7-environment-detection)
8. [Version comparison](#8-version-comparison)
9. [Version key conversion & URL resolution](#9-version-key-conversion--url-resolution)
10. [Dart models](#10-dart-models)
11. [Service, state & gate](#11-service-state--gate)
12. [Update dialog behaviour](#12-update-dialog-behaviour)
13. [In-app Android install & iOS hand-off](#13-in-app-android-install--ios-hand-off)
14. [Android configuration](#14-android-configuration)
15. [Rollback & the `versionCode` limitation](#15-rollback--the-versioncode-limitation)
16. [GitHub Releases hosting](#16-github-releases-hosting)
17. [Firebase security rules](#17-firebase-security-rules)
18. [Error handling policy](#18-error-handling-policy)
19. [Testing matrix](#19-testing-matrix)
20. [Release management workflow](#20-release-management-workflow)
21. [Implementation phases](#21-implementation-phases)
22. [Final configuration checklist](#22-final-configuration-checklist)
23. [Production hardenings & extras (required for reuse)](#23-production-hardenings--extras-required-for-reuse)

---

## 1. Project placeholders

| Placeholder | Meaning | Example |
|---|---|---|
| `{APP_NAME}` | Human-readable app name | `Acme ERP` |
| `{APP_KEY}` | Root node key in Firebase (no spaces/dots) | `ACME_ERP` |
| `{FIREBASE_PROJECT}` | Firebase project name | `ACME-VERSION-CONTROL` |
| `{GH_ORG}` / `{GH_REPO}` | GitHub owner and repository | `acme` / `acme-app` |
| `{APK_PREFIX}` | APK file name prefix | `acme` |
| `{APPLICATION_ID}` | Android package ID | `com.acme.erp` |
| `{APP_STORE_ID}` | App Store path segment, e.g. `id1234567890` | `id1234567890` |
| `{TESTFLIGHT_CODE}` | TestFlight public-link code (Development/internal) | `AbCdEfGh` |

---

## 2. Objective

Provide a centralized version-control mechanism so administrators can decide which app version each environment (Production / Development) should run, **without publishing a new app build just to change update settings**.

The app must:

1. Identify its environment (Production or Development).
2. Fetch that environment's configuration from Firebase.
3. Compare the installed version against `targetVersion`.
4. Determine whether an **upgrade**, **downgrade (rollback)**, or **nothing** is required.
5. Resolve the **platform-specific URL** for the target version (`androidUrl` on Android, `iosUrl` on iOS), in both environments.
6. Show update information to the user.
7. Android: download the APK and start installation. iOS: open the store/distribution link.
8. Support **optional** and **mandatory** updates.
9. Keep developer documentation for every published version.

---

## 3. Architecture

A **single Firebase project** with separate environment nodes.

| Component | Responsibility |
|---|---|
| Flutter app | Detect environment, check version, start updates |
| Firebase Realtime Database | Stores environment-specific update config |
| GitHub Releases | Hosts version-specific APK files |
| `AppEnvironment` | Resolves Production vs Development |
| `VersionControlService` | Fetches and parses remote config |
| `VersionControlNotifier` | Holds version-check state |
| `VersionControlGate` | Guards app access based on update status |
| `AppUpdateDialog` | Displays update info and actions |
| `ApkDownloadService` | Android: downloads the APK inside the app with progress (no browser) |
| `PlatformUpdateInstaller` | Android: permission check, download, verify, launch installer. iOS: open `iosUrl` |
| Android Package Installer | Installs the APK after user confirmation |
| App Store / TestFlight | Delivers iOS updates (the app only opens `iosUrl`) |

### Flow

```
App launch
   │
   ▼
Read APP_ENV ──► Production ──► Firebase {APP_KEY}/Production ─┐
   │                                                            │
   └───────────► Development ─► Firebase {APP_KEY}/Development ─┤
                                                                ▼
                                                      Read targetVersion
                                                                │
                                                  Compare with installed version
                                                      ┌─────────┴─────────┐
                                                   Same               Different
                                                      │                   │
                                              Continue to app     Upgrade or Rollback?
                                                                          │
                                                  Resolve androidUrl / iosUrl for this platform
                                                                          │
                                                                Show update dialog
                                                                          │
                                                 Android: download APK | iOS: open link
                                                                          │
                                                  Android installer | App Store / TestFlight
```

---

## 4. Firebase setup

1. Create (or reuse) a Firebase project, e.g. `{FIREBASE_PROJECT}`.
2. Enable **Realtime Database**.
3. Create two independent nodes:
   - `{APP_KEY}/Production`
   - `{APP_KEY}/Development`
4. Apply read-only client rules ([Section 17](#17-firebase-security-rules)).
5. Add `google-services.json` to `android/app/` and initialize Firebase in `main()`.

Using one project with two nodes avoids maintaining separate Firebase projects per environment.

---

## 5. Firebase data structure

Each version is an **object** (`androidUrl` + `iosUrl` + `description`), not a bare URL string. The same shape is used in **both** Production and Development.

```json
{
  "{APP_KEY}": {
    "Production": {
      "targetVersion": "1.0.2",
      "isMandatoryUpdate": false,
      "title": "App Update Available",
      "releaseNotes": "Bug fixes and performance improvements.",
      "versions": {
        "v1_0_0": {
          "androidUrl": "https://github.com/{GH_ORG}/{GH_REPO}/releases/download/prod-v1.0.0/{APK_PREFIX}-prod-v1.0.0.apk",
          "iosUrl": "https://apps.apple.com/app/{APP_STORE_ID}",
          "description": "Initial production release."
        },
        "v1_0_1": {
          "androidUrl": "https://github.com/{GH_ORG}/{GH_REPO}/releases/download/prod-v1.0.1/{APK_PREFIX}-prod-v1.0.1.apk",
          "iosUrl": "https://apps.apple.com/app/{APP_STORE_ID}",
          "description": "Fixed login validation and minor UI defects."
        },
        "v1_0_2": {
          "androidUrl": "https://github.com/{GH_ORG}/{GH_REPO}/releases/download/prod-v1.0.2/{APK_PREFIX}-prod-v1.0.2.apk",
          "iosUrl": "https://apps.apple.com/app/{APP_STORE_ID}",
          "description": "Stable release: bug fixes and performance improvements."
        }
      }
    },
    "Development": {
      "targetVersion": "2.0.0",
      "isMandatoryUpdate": false,
      "title": "Development Build Available",
      "releaseNotes": "New features and testing improvements.",
      "versions": {
        "v1_0_0": {
          "androidUrl": "https://github.com/{GH_ORG}/{GH_REPO}/releases/download/dev-v1.0.0/{APK_PREFIX}-dev-v1.0.0.apk",
          "iosUrl": "https://testflight.apple.com/join/{TESTFLIGHT_CODE}",
          "description": "Initial development build for internal testing."
        },
        "v2_0_0": {
          "androidUrl": "https://github.com/{GH_ORG}/{GH_REPO}/releases/download/dev-v2.0.0/{APK_PREFIX}-dev-v2.0.0.apk",
          "iosUrl": "https://testflight.apple.com/join/{TESTFLIGHT_CODE}",
          "description": "Development build with new module functionality."
        }
      }
    }
  }
}
```

> All URLs and descriptions are illustrative. Replace them with real release data.

**About `androidUrl` and `iosUrl` (both environments):**

- `androidUrl`: direct APK download (GitHub Release asset).
- `iosUrl`: a link iOS knows how to open. iOS cannot install an app from a downloaded file the way Android installs an APK.

| iOS distribution | `iosUrl` format |
|---|---|
| App Store | `https://apps.apple.com/app/{APP_STORE_ID}` |
| TestFlight | `https://testflight.apple.com/join/{TESTFLIGHT_CODE}` |
| Enterprise / ad-hoc (OTA) | `itms-services://?action=download-manifest&url=https://your-host/manifest.plist` |

If a version has no build for a platform (e.g. Android-only project), leave that field as an empty string `""`. A missing `iosUrl` never blocks Android users, and vice versa.

---

## 6. Field reference

| Field | Purpose | Audience |
|---|---|---|
| `targetVersion` | Version this environment should run (`MAJOR.MINOR.PATCH`) | App |
| `isMandatoryUpdate` | If `true`, the user cannot skip the update | App |
| `title` | Update dialog heading | End user |
| `releaseNotes` | Short description shown in the dialog | End user |
| `versions` | Map of all available version entries | App |
| `versions.<key>.androidUrl` | Android APK download URL for that version | App |
| `versions.<key>.iosUrl` | iOS App Store / TestFlight / enterprise OTA link for that version | App |
| `versions.<key>.description` | Technical notes for that release | Developer |

### Two different descriptions: do not mix them

| | `releaseNotes` | `versions.<key>.description` |
|---|---|---|
| Audience | End user | Developer |
| Shown in UI | Yes | No (diagnostics only) |
| Example | "Bug fixes and performance improvements." | "Fixed attendance API mapping, corrected profile image loading, improved dashboard rendering." |

Developer descriptions may include: features added, bugs fixed, modules changed, API/database changes, testing purpose, known issues, stable-vs-testing status, and rollback/recovery notes.

---

## 7. Environment detection

Use a Dart build-time variable.

```bash
# Production
flutter build apk --release --dart-define=APP_ENV=production

# Development
flutter build apk --release --dart-define=APP_ENV=development
```

```dart
class AppEnvironment {
  static const String environment = String.fromEnvironment(
    'APP_ENV',
    defaultValue: 'development',
  );

  static bool get isProduction => environment.toLowerCase() == 'production';

  static String get firebaseEnvironment =>
      isProduction ? 'Production' : 'Development';

  static String get firebasePath =>
      '{APP_KEY}/$firebaseEnvironment';
}
```

A Production build reads **only** the Production node; a Development build reads **only** the Development node.

> ⚠️ `APP_ENV` is **not** a security boundary. Firebase rules must independently control access.

**Optional (recommended for side-by-side installs):** use Android product flavors with different `applicationIdSuffix` (e.g. `.dev`) so Production and Development can be installed on the same device. If you do, make sure each flavor's rollback/update APK matches **its own** application ID.

---

## 8. Version comparison

Get the installed version:

```dart
import 'package:package_info_plus/package_info_plus.dart';

final packageInfo = await PackageInfo.fromPlatform();
final installedVersion = packageInfo.version; // e.g. "1.0.1" (build number excluded)
```

Always use **semantic** comparison, never string comparison (`"1.0.10"` vs `"1.0.9"`).

```dart
import 'package:version/version.dart';

enum UpdateType { none, upgrade, downgrade }

UpdateType compareVersions(String installed, String target) {
  try {
    final current = Version.parse(installed);
    final latest = Version.parse(target);

    if (current == latest) return UpdateType.none;
    return current < latest ? UpdateType.upgrade : UpdateType.downgrade;
  } on FormatException {
    // Malformed remote or local version: fail safe, do not update.
    return UpdateType.none;
  }
}
```

| Installed | Target | Result |
|---|---|---|
| 1.0.0 | 1.0.2 | Upgrade |
| 1.0.1 | 1.0.2 | Upgrade |
| 1.0.2 | 1.0.2 | No update |
| 2.0.0 | 1.0.2 | Downgrade / rollback |
| 1.0.2 | 2.0.0 | Upgrade |

---

## 9. Version key conversion & URL resolution

Firebase Realtime Database keys **cannot contain `.`**, so versions are stored as `v1_0_2`.

```dart
String toFirebaseVersionKey(String version) =>
    'v${version.replaceAll('.', '_')}';

// toFirebaseVersionKey('1.0.2') -> 'v1_0_2'
```

Resolve the platform-specific URL:

```dart
final key = toFirebaseVersionKey(config.targetVersion);
final release = config.versions[key];

// androidUrl on Android, iosUrl on iOS (same in Production and Development).
final updateUrl = release?.platformUrl;
final developerNotes = release?.description;
```

**Validate before acting** (never proceed with an invalid URL):

1. `targetVersion` exists and is non-empty.
2. Convert it to a Firebase key.
3. The version entry exists.
4. The URL **for the current platform** is non-empty and uses an allowed scheme:
   - Android: `https`
   - iOS: `https` or `itms-services`
5. Android: the download succeeds. iOS: the link opens.
6. Show a clear error if config is incomplete.

---

## 10. Dart models

```dart
import 'package:flutter/foundation.dart'; // TargetPlatform, defaultTargetPlatform

class ReleaseInfo {
  /// Android APK URL (GitHub Release asset).
  final String androidUrl;

  /// iOS App Store / TestFlight / enterprise OTA link.
  final String iosUrl;

  /// Developer-facing notes. Never shown to normal users.
  final String description;

  const ReleaseInfo({
    this.androidUrl = '',
    this.iosUrl = '',
    required this.description,
  });

  factory ReleaseInfo.fromJson(Map<String, dynamic> json) => ReleaseInfo(
        androidUrl: (json['androidUrl'] ?? '').toString(),
        iosUrl: (json['iosUrl'] ?? '').toString(),
        description: (json['description'] ?? '').toString(),
      );

  /// URL for the platform the app is running on (both environments).
  String urlFor(TargetPlatform platform) {
    switch (platform) {
      case TargetPlatform.android:
        return androidUrl;
      case TargetPlatform.iOS:
        return iosUrl;
      default:
        return '';
    }
  }

  String get platformUrl => urlFor(defaultTargetPlatform);

  bool hasValidUrlFor(TargetPlatform platform) {
    final uri = Uri.tryParse(urlFor(platform));
    if (uri == null || !uri.hasScheme) return false;

    switch (platform) {
      case TargetPlatform.android:
        return uri.scheme == 'https';
      case TargetPlatform.iOS:
        return uri.scheme == 'https' || uri.scheme == 'itms-services';
      default:
        return false;
    }
  }
}

class VersionControlConfig {
  final String targetVersion;
  final bool isMandatoryUpdate;
  final String title;
  final String releaseNotes;
  final Map<String, ReleaseInfo> versions;

  const VersionControlConfig({
    required this.targetVersion,
    required this.isMandatoryUpdate,
    required this.title,
    required this.releaseNotes,
    required this.versions,
  });

  factory VersionControlConfig.fromJson(Map<String, dynamic> json) {
    final rawVersions = Map<String, dynamic>.from(
      (json['versions'] as Map?) ?? const {},
    );

    return VersionControlConfig(
      targetVersion: (json['targetVersion'] ?? '').toString(),
      isMandatoryUpdate: json['isMandatoryUpdate'] == true,
      title: (json['title'] ?? '').toString(),
      releaseNotes: (json['releaseNotes'] ?? '').toString(),
      versions: rawVersions.map(
        (k, v) => MapEntry(
          k,
          ReleaseInfo.fromJson(Map<String, dynamic>.from(v as Map)),
        ),
      ),
    );
  }

  /// Returns the release for [targetVersion], or null if missing.
  ReleaseInfo? get targetRelease =>
      versions[toFirebaseVersionKey(targetVersion)];

  /// Config is usable only if the target entry exists with a valid URL
  /// for the platform this app is running on.
  bool get isValid =>
      targetVersion.isNotEmpty &&
      (targetRelease?.hasValidUrlFor(defaultTargetPlatform) ?? false);
}
```

> Firebase `snapshot.value` returns `Map<Object?, Object?>`. Convert safely with `Map<String, dynamic>.from(...)` before calling `fromJson`.

---

## 11. Service, state & gate

### Service

```dart
import 'package:firebase_database/firebase_database.dart';

class VersionControlService {
  Future<VersionControlConfig?> fetchConfig() async {
    final snapshot = await FirebaseDatabase.instance
        .ref(AppEnvironment.firebasePath)
        .get()
        .timeout(const Duration(seconds: 8));

    if (!snapshot.exists || snapshot.value == null) return null;

    return VersionControlConfig.fromJson(
      Map<String, dynamic>.from(snapshot.value as Map),
    );
  }
}
```

### State (framework-agnostic `ChangeNotifier`; port to Riverpod/Bloc as needed)

```dart
enum VersionCheckStatus { idle, checking, upToDate, updateAvailable, error }

class VersionControlNotifier extends ChangeNotifier {
  VersionControlNotifier(this._service);
  final VersionControlService _service;

  VersionCheckStatus status = VersionCheckStatus.idle;
  UpdateType updateType = UpdateType.none;
  VersionControlConfig? config;
  String installedVersion = '';
  String? errorMessage;

  Future<void> check() async {
    status = VersionCheckStatus.checking;
    notifyListeners();

    try {
      installedVersion = (await PackageInfo.fromPlatform()).version;
      config = await _service.fetchConfig();

      if (config == null) {
        // Policy: fail open when config is unreachable/missing.
        status = VersionCheckStatus.upToDate;
      } else {
        updateType = compareVersions(installedVersion, config!.targetVersion);

        // iOS cannot downgrade via the App Store; ignore rollbacks there.
        if (updateType == UpdateType.downgrade &&
            defaultTargetPlatform == TargetPlatform.iOS) {
          updateType = UpdateType.none;
        }

        if (updateType == UpdateType.none) {
          status = VersionCheckStatus.upToDate;
        } else if (!config!.isValid) {
          status = VersionCheckStatus.error;
          errorMessage = 'Update configuration is incomplete.';
        } else {
          status = VersionCheckStatus.updateAvailable;
        }
      }
    } catch (e) {
      // Network/Firebase failure: do not block the user (see Section 18).
      status = VersionCheckStatus.upToDate;
      errorMessage = e.toString();
    }
    notifyListeners();
  }
}
```

### Gate (startup wrapper)

```dart
class VersionControlGate extends StatefulWidget {
  const VersionControlGate({super.key, required this.child});
  final Widget child;

  @override
  State<VersionControlGate> createState() => _VersionControlGateState();
}

class _VersionControlGateState extends State<VersionControlGate> {
  late final VersionControlNotifier notifier;

  @override
  void initState() {
    super.initState();
    notifier = VersionControlNotifier(VersionControlService())..check();
    notifier.addListener(_onChange);
  }

  void _onChange() {
    if (!mounted) return;
    if (notifier.status == VersionCheckStatus.updateAvailable) {
      showDialog(
        context: context,
        barrierDismissible: !notifier.config!.isMandatoryUpdate,
        builder: (_) => AppUpdateDialog(
          config: notifier.config!,
          installedVersion: notifier.installedVersion,
          updateType: notifier.updateType,
        ),
      );
    }
    setState(() {});
  }

  @override
  void dispose() {
    notifier.removeListener(_onChange);
    notifier.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    if (notifier.status == VersionCheckStatus.checking ||
        notifier.status == VersionCheckStatus.idle) {
      return const Scaffold(body: Center(child: CircularProgressIndicator()));
    }
    // For mandatory updates you may instead return a blocking screen here.
    return widget.child;
  }
}
```

---

## 12. Update dialog behaviour

The dialog uses `title`, `releaseNotes`, `targetVersion`, and the update type. The developer `description` is **not** shown to normal users.

**Optional upgrade**
```
App Update Available                [Optional]
A new version of {APP_NAME} is available.
New version: 1.0.2
Bug fixes and performance improvements.
              [ Later ]  [ Update Now ]
```

**Mandatory upgrade**
```
Mandatory App Update                [Required]
You must update to continue using {APP_NAME}.
New version: 1.0.2
              [ Update Application ]
(No "Later" or "Skip" action; dialog not dismissible)
```

**Rollback**
```
Application Rollback                [Rollback]
A previous stable version is being provided.
Current: 2.0.0  →  Target: 1.0.2
Release notes should explain why the rollback is needed.
              [ Install Previous Version ]
```

Dialog rules:
- Use `PopScope(canPop: false)` for mandatory dialogs to block the back button.
- **Android:** the whole update happens inside the app. The dialog moves through these states without ever opening a browser: *Ready* → *Waiting for install permission* → *Downloading (progress bar)* → *Verifying* → *Handing off to the Android installer* → (system "Install" screen). Show a Retry button on failure.
- **iOS:** there is no in-app download or install. The dialog explains the update, and its single button opens `iosUrl` (App Store / TestFlight / enterprise OTA). Rollback prompts are suppressed by default.
- Disable the action button while a download is running so the user cannot start it twice.
- Tint/label rollback dialogs distinctly so users understand the version is going *down*.

---

## 13. In-app Android install & iOS hand-off

### Design decision

| | Android | iOS |
|---|---|---|
| Field used | `androidUrl` | `iosUrl` |
| Browser involved | **No** | Opens the store / TestFlight / OTA link outside the app |
| Download inside the app | **Yes** (Dio, with progress) | No (not allowed by iOS) |
| Install | Android system installer, launched from the app | Handled by iOS / App Store |
| User confirmation | One tap on the system **Install** screen (cannot be skipped) | Standard store flow |
| Rollback | Supported (higher `versionCode`) | Not supported via App Store |

The same Firebase fields are used in **both** Production and Development.

> **Recommended policy (see [Section 23.2](#232-in-app-auto-install-development-only)):** run the full in-app APK download/install path **only in Development**. In Production, open `androidUrl` with `url_launcher` (same hand-off style as iOS). This avoids Play-policy risk and the “stuck Installing…” class of bugs on store builds.

### What the app can and cannot control on Android

- The app downloads the APK itself and shows its own progress UI.
- The user must allow **"Install unknown apps"** for your app once. The app requests it and sends the user to the correct Settings screen.
- The user must tap **Install** on Android's system screen. Silent installs are only possible on managed devices (device owner / MDM) or system apps.
- After install, Android restarts the app. On the next launch the app re-reads the installed version to confirm success.

### Packages

| Package | Purpose |
|---|---|
| `firebase_core`, `firebase_database` | Firebase integration |
| `package_info_plus` | Installed version |
| `version` | Semantic comparison |
| `dio` | In-app APK download with progress |
| `path_provider` | Download location |
| `permission_handler` | Check/request "Install unknown apps" (`Permission.requestInstallPackages`) |
| `open_filex` (or `ota_update`) | Launch the Android installer for the downloaded APK |
| `url_launcher` | iOS only: open `iosUrl` |

> `open_filex` and `ota_update` are examples. Check each plugin's current maintenance status and Android version support before choosing. `ota_update` bundles download, progress and install in one plugin; if you use it you can drop `ApkDownloadService`.

### Install state

```dart
enum InstallPhase {
  idle,
  needsPermission,   // waiting for "Install unknown apps"
  downloading,
  verifying,
  readyToInstall,    // system installer launched
  failed,
}
```

Expose the phase and download progress from `VersionControlNotifier` (or a dedicated `UpdateInstallNotifier`) so `AppUpdateDialog` can render each state.

### Unified installer

```dart
import 'package:flutter/foundation.dart';
import 'package:open_filex/open_filex.dart';
import 'package:permission_handler/permission_handler.dart';
import 'package:url_launcher/url_launcher.dart';

class PlatformUpdateInstaller {
  PlatformUpdateInstaller(this._downloader);
  final ApkDownloadService _downloader;

  Future<void> start(
    ReleaseInfo release, {
    required String targetVersion,
    required void Function(InstallPhase phase) onPhase,
    void Function(double progress)? onProgress,
    CancelToken? cancelToken,
  }) async {
    if (!release.hasValidUrlFor(defaultTargetPlatform)) {
      onPhase(InstallPhase.failed);
      throw StateError('No valid update URL for this platform.');
    }

    switch (defaultTargetPlatform) {
      case TargetPlatform.android:
        await _installOnAndroid(
          release, targetVersion, onPhase, onProgress, cancelToken);
        break;

      case TargetPlatform.iOS:
        // Hand-off only: iOS cannot download/install an update itself.
        final ok = await launchUrl(
          Uri.parse(release.iosUrl),
          mode: LaunchMode.externalApplication,
        );
        if (!ok) throw StateError('Could not open the iOS update link.');
        break;

      default:
        throw UnsupportedError('Updates are not supported on this platform.');
    }
  }

  Future<void> _installOnAndroid(
    ReleaseInfo release,
    String version,
    void Function(InstallPhase) onPhase,
    void Function(double)? onProgress,
    CancelToken? cancelToken,
  ) async {
    // 1. Permission: "Install unknown apps" for this app.
    if (!await Permission.requestInstallPackages.isGranted) {
      onPhase(InstallPhase.needsPermission);
      final status = await Permission.requestInstallPackages.request();
      if (!status.isGranted) {
        onPhase(InstallPhase.failed);
        throw StateError('Install permission was not granted.');
      }
    }

    // 2. Download inside the app (no browser).
    onPhase(InstallPhase.downloading);
    final path = await _downloader.download(
      release.androidUrl,
      fileName: '{APK_PREFIX}-$version.apk',
      onProgress: onProgress,
      cancelToken: cancelToken,
    );

    // 3. Verify the file before installing.
    onPhase(InstallPhase.verifying);
    final file = File(path);
    if (!await file.exists() || await file.length() == 0) {
      onPhase(InstallPhase.failed);
      throw StateError('Downloaded APK is missing or empty.');
    }
    // Optional hardening: compare a SHA-256 checksum (see note below).

    // 4. Launch the system installer (user taps "Install").
    final result = await OpenFilex.open(
      path,
      type: 'application/vnd.android.package-archive',
    );
    if (result.type != ResultType.done) {
      onPhase(InstallPhase.failed);
      throw StateError('Could not start installer: ${result.message}');
    }
    onPhase(InstallPhase.readyToInstall);
  }
}
```

### Download service

```dart
import 'dart:io';
import 'package:dio/dio.dart';
import 'package:path_provider/path_provider.dart';

class ApkDownloadService {
  final _dio = Dio();

  Future<String> download(
    String url, {
    required String fileName,
    void Function(double progress)? onProgress,
    CancelToken? cancelToken,
  }) async {
    final dir = await getExternalStorageDirectory() ??
        await getApplicationSupportDirectory();
    final path = '${dir.path}/$fileName';

    // Remove a stale partial file from a previous attempt.
    final existing = File(path);
    if (await existing.exists()) await existing.delete();

    await _dio.download(
      url,
      path,
      cancelToken: cancelToken,
      onReceiveProgress: (received, total) {
        if (total > 0) onProgress?.call(received / total);
      },
    );
    return path;
  }
}
```

### Behaviour details

- **Permission round-trip:** requesting "Install unknown apps" sends the user to Settings. When they return, re-check the permission (e.g. in `didChangeAppLifecycleState` → `resumed`) and continue the flow automatically.
- **Backgrounding:** if the app is backgrounded mid-download, either let the download continue and resume the UI on return, or cancel it with the `CancelToken` and restart on Retry.
- **Cleanup:** after a successful update, on the next launch delete old APK files from the download directory.
- **Optional hardening:** add an optional `sha256` field per version in Firebase (and `ReleaseInfo`) and compare it to the downloaded file's hash before installing.
- **Mandatory updates:** keep the dialog non-dismissible until the install screen has been launched; if the user cancels Android's installer, return to the dialog and offer **Install** again.
- **Debug vs release:** test on a release build and a real device; emulators and debug builds can behave differently with install permissions.

### iOS behaviour

The app only opens `iosUrl`; iOS (App Store, TestFlight, or the OTA installer) performs the update and the user confirms in the system UI. App Store links always point to the latest release, so per-version `iosUrl` values are identical for App Store distribution. Per-version links are meaningful only for TestFlight builds or enterprise OTA manifests.

If you prefer **no** update flow on iOS at all, skip the check when `defaultTargetPlatform != TargetPlatform.android` and rely on normal App Store updates.

---

## 14. Android configuration

**`android/app/src/main/AndroidManifest.xml`**

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.REQUEST_INSTALL_PACKAGES" />

<application ...>
  <provider
      android:name="androidx.core.content.FileProvider"
      android:authorities="${applicationId}.fileprovider"
      android:exported="false"
      android:grantUriPermissions="true">
    <meta-data
        android:name="android.support.FILE_PROVIDER_PATHS"
        android:resource="@xml/file_paths" />
  </provider>
</application>
```

**`android/app/src/main/res/xml/file_paths.xml`**

```xml
<?xml version="1.0" encoding="utf-8"?>
<paths>
  <external-files-path name="apk_downloads" path="." />
  <files-path name="internal_files" path="." />
</paths>
```

Some install plugins register their own provider; follow your chosen plugin's documentation and avoid duplicate authorities.

> Publishing to Google Play with self-updating APK installs may violate Play policy (apps distributed through Play are expected to update through Play). This approach is intended for **sideloaded / enterprise / internal** distribution.
>
> Google has announced developer-verification requirements for apps installed outside Play on certified Android devices, rolling out by region. Check the current rules and timeline before relying on self-installing APKs for a broad audience; they matter less for internal or MDM-managed distribution.

### iOS configuration

**`ios/Runner/Info.plist`**: allow the app to open the links used by `iosUrl`:

```xml
<key>LSApplicationQueriesSchemes</key>
<array>
  <string>itms-services</string>
  <string>https</string>
</array>
```

Every uploaded iOS build needs a higher build number (`CFBundleVersion`) than the previous one for the same version. Flutter sets this from `version: X.Y.Z+BUILD` in `pubspec.yaml`.

---

## 15. Rollback & the `versionCode` limitation

Android normally refuses to install an APK with a **lower `versionCode`** over an installed APK with a **higher** one.

| Property | Installed app | Rollback APK |
|---|---|---|
| `versionName` (user-facing) | 2.0.0 | 1.0.2 |
| `versionCode` | 20 | **21 (must be higher)** |

**To roll back in place:**

1. Check out the older source code (e.g. tag `prod-v1.0.2`).
2. Rebuild with the **same** user-facing version but a **higher** `versionCode`:
   ```bash
   flutter build apk --release \
     --build-name=1.0.2 \
     --build-number=21 \
     --dart-define=APP_ENV=production
   ```
3. Keep the **same application ID** and **same signing certificate**.
4. Make sure database/local-storage migrations are compatible with the older code.
5. Test with real application data before production rollout.

> `versionCode` lives in the **Android build configuration** (`pubspec.yaml` `version: 1.0.2+21` or `--build-number`), **not** in Firebase.

**Tip:** Use a monotonically increasing build number for *every* artifact you publish (including rollbacks). Never reuse or lower it.

**iOS (Production and Development):** in-place rollback is not supported through the App Store, which only serves the current release. Options: publish a new, higher-numbered build of the older code, use an earlier TestFlight build while it is still available (builds expire after 90 days), or point `iosUrl` at an older enterprise OTA manifest. The sample notifier ignores downgrades on iOS for this reason; adjust it if you use TestFlight or enterprise OTA rollbacks.

---

## 16. GitHub Releases hosting

Suggested naming (pick one convention and use it everywhere, including in Firebase URLs):

| Environment | Release tag | APK asset |
|---|---|---|
| Production | `prod-v1.0.0` | `{APK_PREFIX}-prod-v1.0.0.apk` |
| Production | `prod-v1.0.2` | `{APK_PREFIX}-prod-v1.0.2.apk` |
| Development | `dev-v1.0.0` | `{APK_PREFIX}-dev-v1.0.0.apk` |
| Development | `dev-v2.0.0` | `{APK_PREFIX}-dev-v2.0.0.apk` |

Rules:
- Every APK has a **unique, permanent** download URL.
- GitHub Releases host only **Android** APKs (`androidUrl`, both environments). `iosUrl` points to the App Store, TestFlight or your enterprise OTA host, not a GitHub asset.
- **Never overwrite** an existing version's APK with a different build. Publish a new version entry.
- For rollbacks, publish a **new** release/asset (rebuilt with higher `versionCode`).
- **Private repositories:** ordinary asset URLs require authentication. Use public assets or a proper authenticated distribution mechanism (e.g. signed URLs via a backend). **Never embed a GitHub personal access token in the app.**

---

## 17. Firebase security rules

The mobile app only needs **read** access.

```json
{
  "rules": {
    "{APP_KEY}": {
      ".read": true,
      ".write": false
    }
  }
}
```

- Appropriate only if update config is intentionally public.
- To restrict to signed-in users, use Firebase Authentication: `".read": "auth != null"`.
- Perform all writes through the **Firebase Console** or a **trusted backend** with admin credentials.
- Consider Firebase App Check to reduce abuse of the database endpoint.

---

## 18. Error handling policy

| Situation | Expected behaviour |
|---|---|
| Firebase unavailable / timeout | Apply defined policy (default: continue to app) |
| `targetVersion` missing | Report configuration error; do not update |
| Version entry missing | Do not start download |
| `androidUrl` empty/invalid (Android) | Show download error |
| `iosUrl` empty/invalid (iOS) | Show "update link unavailable" configuration error; do not open a link |
| iOS link cannot be opened | Show error with Retry / copy-link option |
| Downgrade detected on iOS | Ignore by default; no App Store rollback |
| Android download failed | Show error with **Retry** |
| Install-unknown-apps permission denied | Explain why it is needed; button to reopen Android settings |
| Download interrupted (network loss / app backgrounded) | Delete the partial file; offer **Retry** |
| Downloaded APK missing or empty | Delete it; show error with **Retry** |
| User cancels Android's install screen | Return to the dialog; offer **Install** again (mandatory: keep dialog open) |
| Insufficient storage | Inform the user |
| "Install unknown apps" disabled | Guide user to Android settings |
| Signature mismatch | Reject installation |
| Package ID mismatch | Reject installation |
| Rollback APK has lower `versionCode` | Install fails; publish correctly built APK |
| Installed == target | Continue normally |

> For **mandatory** updates, define the offline policy deliberately. Do not permanently lock users out because Firebase is temporarily unreachable unless that is an explicit business requirement. Consider caching the last known mandatory config.

---

## 19. Testing matrix

| # | Installed | Firebase target | Expected |
|---|---|---|---|
| 1 | 1.0.0 | 1.0.0 | No update |
| 2 | 1.0.0 | 1.0.1 | Upgrade |
| 3 | 1.0.1 | 1.0.2 | Upgrade |
| 4 | 2.0.0 | 1.0.2 | Rollback |
| 5 | 1.0.2 | 2.0.0 | Upgrade |
| 6 | 1.0.2 | 1.0.2 | No update |
| 7 | 1.0.0 | 1.0.2 (mandatory) | Mandatory dialog, no skip |
| 8 | 1.0.0 | 1.0.2 (optional) | Optional dialog with Later |
| 9 | 1.0.0 | 1.0.2, missing URL | Configuration error |
| 10 | Production build | Dev target differs | Reads **Production** only |
| 11 | Development build | Prod target differs | Reads **Development** only |
| 12 | 2.0.0 | 1.0.2 | Rollback APK: same package, same signature, higher `versionCode` |
| 13 | Any | Firebase offline | Follows defined offline policy |
| 14 | 1.0.9 | 1.0.10 | Upgrade (semantic, not string, comparison) |
| 15 | Production, Android, 1.0.0 | 1.0.2 | Uses `androidUrl` |
| 16 | Production, iOS, 1.0.0 | 1.0.2 | Opens `iosUrl`; no APK download |
| 17 | Production, Android | 1.0.2, missing `androidUrl` | Configuration error |
| 18 | Production, iOS | 1.0.2, missing `iosUrl` | Configuration error |
| 19 | Development, Android | 2.0.0 | Uses `androidUrl` from the Development node |
| 20 | Development, iOS | 2.0.0 | Opens `iosUrl` from the Development node |
| 21 | Development, iOS | 2.0.0, missing `iosUrl` | Configuration error; Android unaffected |
| 22 | Production, iOS, 2.0.0 | 1.0.2 | No rollback prompt (default policy) |
| 23 | Android, permission not yet granted | Upgrade available | Permission requested, then flow continues automatically on return |
| 24 | Android, permission denied | Upgrade available | Clear explanation and link to settings; no crash |
| 25 | Android | Network drops mid-download | Partial file removed; Retry works |
| 26 | Android | Upgrade completes | No browser opened at any point; progress shown in app |
| 27 | Android, mandatory | User cancels system installer | Dialog stays; Install can be tapped again |
| 28 | Android | After successful install | Next launch shows installed == target; old APK cleaned up |

Also verify that **existing user data is preserved** after upgrades and rollbacks.

---

## 20. Release management workflow

### Publishing a new version

1. Complete development and testing.
2. Bump version in `pubspec.yaml` (`version: X.Y.Z+BUILD`; BUILD must increase).
3. Build the Android APK and the iOS build for the target environment.
4. Publish the APK as a GitHub Release asset; publish the iOS build to App Store / TestFlight / your enterprise host.
5. Add the new version entry under the correct Firebase environment (`androidUrl` + `iosUrl` + `description`, in both environments).
6. Add the developer-facing `description`.
7. Update `targetVersion`.
8. Set `releaseNotes`, `title`, and `isMandatoryUpdate`.
9. Test the update from an installed older APK.

### Rolling back a release

1. Identify the previous stable version.
2. Rebuild its source with a **higher** `versionCode`.
3. Verify signing certificate and application ID.
4. Test database/data compatibility.
5. Publish the rollback APK as a **new** GitHub Release asset.
6. Ensure the Firebase version entry exists with the new URL.
7. Set `targetVersion` to the previous stable version.
8. Add the rollback reason to the developer `description`.
9. Update user-facing `releaseNotes`.
10. Test the rollback from the currently deployed APK.

---

## 21. Implementation phases

| Phase | Scope |
|---|---|
| **1. Firebase configuration** | Create DB, Production/Development nodes, add JSON, set rules |
| **2. Environment detection** | `APP_ENV`, build commands, verify path resolution |
| **3. Models & comparison** | `ReleaseInfo`, `VersionControlConfig`, key conversion, semver comparison |
| **4. In-app install (Android) & hand-off (iOS)** | Install-permission flow, in-app download with progress, file validation, system installer launch, cleanup; iOS `iosUrl` hand-off |
| **5. Update UI** | Optional, mandatory, rollback dialogs; separate user notes from developer notes |
| **6. Testing & deployment** | Test both environments, upgrade/rollback, mandatory/optional, data preservation |

---

## 22. Final configuration checklist

| Requirement | Decision |
|---|---|
| Firebase projects | One |
| Environment separation | `Production` and `Development` nodes |
| APK hosting | GitHub Releases |
| Environment detection | `APP_ENV` Dart define |
| Version comparison | Semantic versioning |
| Upgrade support | Yes |
| Downgrade / rollback | Yes (rebuild with higher `versionCode`) |
| Firebase `buildNumber` / `versionCode` | Not stored |
| Per-version Android URL | `androidUrl` (Production and Development) |
| Per-version iOS URL | `iosUrl` (Production and Development) |
| Single `url` field | Removed |
| Per-version developer description | Yes |
| User-facing release notes | Separate `releaseNotes` field |
| Mandatory / optional updates | Both supported |
| Android install method | **Development:** in-app download + system installer. **Production:** open `androidUrl` externally (no in-app auto-install) |
| iOS update method | Hand-off: open `iosUrl` (App Store / TestFlight / enterprise OTA) |
| Firebase client write access | Disabled |
| Incomplete Firebase config UX | Show dialog + clear error (do not fail silently) |
| Re-prompt on `targetVersion` change | Yes (reset session “Later” dismissal) |
| Legacy schema / string version entries | Parse safely (migration-friendly) |
| Installer hand-off stuck UI | Timeout + reset phase to idle after launch |

**Key distinction:** Firebase stores the user-facing `targetVersion`, `androidUrl` and `iosUrl`. Android's internal `versionCode` lives in the APK build configuration and must be managed independently.

---

## 23. Production hardenings & extras (required for reuse)

These items were added after the base guide was implemented. **Copy them into every new project** — they fix real bugs and define the recommended Production vs Development install policy.

### 23.1 Environment: dart-define + `.env` default

Prefer build-time `APP_ENV`, but allow a `.env` default for local/`flutter run`.

**Precedence**

1. `--dart-define=APP_ENV=production|development` (wins for release builds)
2. `.env` → `APP_ENV=development` (default for day-to-day runs)
3. Fallback → `development`

```env
# .env
APP_ENV=development
FIREBASE_VERSION_CONTROL_PATH={APP_KEY}
```

```dart
class AppEnvironment {
  static const String _fromDefine = String.fromEnvironment('APP_ENV');

  static String get environment {
    final defined = _fromDefine.trim();
    if (defined.isNotEmpty) return defined;
    final fromEnv = /* read APP_ENV from dotenv */ '';
    if (fromEnv.trim().isNotEmpty) return fromEnv.trim();
    return 'development';
  }

  static bool get isProduction =>
      environment.toLowerCase() == 'production';

  static bool get isDevelopment => !isProduction;

  /// In-app APK download + system installer is Development-only.
  static bool get useInAppApkInstall => isDevelopment;

  static String get firebaseEnvironment =>
      isProduction ? 'Production' : 'Development';

  static String firebasePath(String root) =>
      '${root.trim()}/$firebaseEnvironment';
}
```

> Production APKs **must** still be built with `--dart-define=APP_ENV=production` so they cannot accidentally read the Development node or enable in-app install.

### 23.2 In-app auto-install: Development only

| Environment | Android behaviour | iOS behaviour |
|---|---|---|
| **Development** | In-app Dio download → verify file → open system installer (`open_filex`) | Open `iosUrl` externally |
| **Production** | Open `androidUrl` externally (`url_launcher`) — **no** in-app APK download/install | Open `iosUrl` externally |

Rationale:

- Self-updating APKs are intended for **sideloaded / internal** Development builds.
- Production should hand off to the store / distribution URL (Play policy / simpler UX).
- Gate the installer with `AppEnvironment.useInAppApkInstall` before calling the download path.

```dart
final useInAppAndroid = AppEnvironment.useInAppApkInstall &&
    defaultTargetPlatform == TargetPlatform.android;

if (!useInAppAndroid) {
  await launchUrl(Uri.parse(release.platformUrl),
      mode: LaunchMode.externalApplication);
  return;
}
// else: permission → download → verify → OpenFilex.open(...)
```

Dialog CTA copy should reflect the mode (e.g. **Download & Install** in Development, **Update Now** in Production).

### 23.3 Do not hide the dialog when Firebase config is incomplete

**Bug:** changing only `targetVersion` (e.g. to `1.0.1`) without adding `versions.v1_0_1` made `isValid == false`, so the app set `isUpdateAvailable = false` and the user saw **nothing**.

**Required behaviour**

- If installed ≠ target → **show the dialog**.
- If the matching version entry / platform URL is missing or invalid → show a clear error inside the dialog and **disable** the primary action until Firebase is fixed.
- Validate Android URLs as real `https://…` links (placeholder strings like `dfdsfds` must fail validation).

```dart
final available = updateType != UpdateType.none;
final incomplete = available && !config.isValid;

state = state.copyWith(
  isUpdateAvailable: available, // still show UI
  error: incomplete
      ? 'Update configuration is incomplete. Add versions.'
          '${toFirebaseVersionKey(config.targetVersion)} with androidUrl/iosUrl.'
      : null,
);
// Primary button: enabled only when config.isValid
```

**Firebase rule of thumb:** every `targetVersion` you set must have a sibling object:

```json
"targetVersion": "1.0.1",
"versions": {
  "v1_0_1": {
    "androidUrl": "https://…/app-dev-v1.0.1.apk",
    "iosUrl": "https://testflight.apple.com/join/…",
    "description": "…"
  }
}
```

### 23.4 Re-prompt when `targetVersion` changes

If the user tapped **Remind Me Later**, a later Firebase change to a **new** `targetVersion` must clear session dismissal and show the dialog again.

```dart
final targetChanged = previousTarget != null &&
    previousTarget != config.targetVersion;

final dismiss = (config.isMandatoryUpdate && available) || targetChanged
    ? false
    : state.isDismissedForSession;
```

### 23.5 Safe parsing (legacy + bad RTDB shapes)

Firebase often still contains leftovers from older schemas. **Never crash the isolate** on parse.

Support all of:

| Shape | Handling |
|---|---|
| New object entry `{ androidUrl, iosUrl, description }` | Normal path |
| Legacy flat node `{ version, url, isMandatoryUpdate, … }` | Map into `VersionControlConfig` + synthetic `versions` entry |
| Legacy string entry `versions.v1_0_0: "https://…apk"` | Treat string as both `androidUrl` and `iosUrl` |
| Unexpected types | Skip entry / log; do not throw |

Wrap RTDB `onValue` and REST parse in `try/catch` and log failures.

```dart
Map<String, ReleaseInfo> parseVersionsMap(Object? raw) {
  if (raw is! Map) return const {};
  final out = <String, ReleaseInfo>{};
  raw.forEach((key, value) {
    final k = key.toString();
    if (value is Map) {
      out[k] = ReleaseInfo.fromJson(Map<String, dynamic>.from(value));
    } else if (value is String && value.trim().isNotEmpty) {
      final url = value.trim();
      out[k] = ReleaseInfo(androidUrl: url, iosUrl: url);
    }
  });
  return out;
}
```

### 23.6 Stuck “Installing…” after APK download

**Bug:** after a successful download, `OpenFilex.open` can hang or leave the UI on **Downloading / Installer Opened** forever while the system install sheet is (or isn’t) visible.

**Required behaviour**

1. After launching the system installer (or on timeout ~8s), set phase → `readyToInstall` then immediately back to **`idle`**.
2. Primary button returns to **Download & Install** so the user can retry if they cancelled the system prompt.
3. Ignore late Dio `onProgress` callbacks once the phase has left `downloading`.
4. On app resume, only auto-continue when waiting for **install-unknown-apps** permission — do **not** restart a full download just because the installer activity paused the app.

```dart
try {
  final result = await OpenFilex.open(
    path,
    type: 'application/vnd.android.package-archive',
  ).timeout(const Duration(seconds: 8));
  // handle result.type …
} on TimeoutException {
  // Installer may already be visible; unlock UI.
}
onPhase(InstallPhase.readyToInstall);
onPhase(InstallPhase.idle);
```

### 23.7 Installed version source & tests

- Prefer `PackageInfo.fromPlatform().version` at runtime.
- Keep a compile-time fallback constant (e.g. `AppConstants.appVersion`) for tests / failures.
- Skip `PackageInfo` / filesystem cleanup when `Platform.environment.containsKey('FLUTTER_TEST')` so widget tests do not hang on platform channels or pending timers.
- Prefer `pump()` over `pumpAndSettle()` in version-control widget tests if a periodic REST poller exists.

### 23.8 Optional: `.env` Firebase bootstrap + REST fallback

If the project avoids shipping `google-services.json` as the only config source:

- Initialize `Firebase.initializeApp(options: FirebaseOptions(...))` from `.env`.
- Prefer RTDB `onValue` for live updates.
- Fall back to REST `GET {databaseURL}/{path}.json` (with a slow poll) when native init fails.
- Path must still be `{APP_KEY}/{Production|Development}`.

### 23.9 Diagnostic logging (keep in debug builds)

Log every remote snapshot so Console testing is obvious:

```
✅ [VersionControlService] RTDB update: target=1.0.1 mandatory=false versions=v1_0_0,v1_0_1
ℹ️ [VersionControl] installed=1.0.0 target=1.0.1 type=UpdateType.upgrade valid=true incomplete=false key=v1_0_1
```

If `valid=false`, fix Firebase before expecting **Update** to enable.

### 23.10 Extras checklist (add to every port)

- [ ] `APP_ENV` in `.env` defaults to `development`; production builds pass `--dart-define=APP_ENV=production`
- [ ] `useInAppApkInstall` is **true only for Development**
- [ ] Incomplete `versions.<key>` / invalid URL still shows the dialog with an error
- [ ] Changing `targetVersion` in Firebase re-shows the dialog (clears “Later”)
- [ ] Legacy flat / string version entries parse without crashing
- [ ] RTDB listener + REST parse are wrapped in `try/catch`
- [ ] After installer hand-off (or timeout), UI phase returns to `idle`
- [ ] Late download progress cannot leave the button stuck on “Downloading…”
- [ ] Widget/unit tests skip `PackageInfo` / do not hang on timers
- [ ] Debug logs print `target`, `valid`, and version keys on each remote update

---

### Quick-start checklist for a new project

- [ ] Replace all `{PLACEHOLDERS}` in this file
- [ ] Create Firebase project + Realtime Database; add `{APP_KEY}` JSON (`Production` + `Development`)
- [ ] Apply read-only security rules
- [ ] Add `firebase_core`, `firebase_database`, `package_info_plus`, `dio`, `path_provider`, `permission_handler`, `open_filex`, `url_launcher` (+ `flutter_dotenv` if using `.env`)
- [ ] Add `AppEnvironment` (dart-define + `.env` precedence, `useInAppApkInstall`)
- [ ] Add models, service, notifier/gate/dialog **including Section 23 hardenings**
- [ ] Android: add manifest permission, `FileProvider`, `file_paths.xml`
- [ ] iOS: add `LSApplicationQueriesSchemes` to `Info.plist`; prepare App Store / TestFlight links
- [ ] Wrap root UI in `VersionControlGate`
- [ ] Build Development without define (or `APP_ENV=development`); Production with `--dart-define=APP_ENV=production`
- [ ] Run the full testing matrix + Section 23.10 extras checklist before release
