---
name: flutter-add-flavor
description: Add a new build flavor / environment (e.g. staging, uat, demo) to a Nextline PGI Flutter project (UNITED, FinsofApp and their variants) — FlavorConfig enum, flavor config map, API base URL (env/<flavor>.json with --dart-define-from-file, or the .env key in projects that still use flutter_dotenv), VS Code launch config, main_<project>_<flavor>.dart entrypoint, Android productFlavors, iOS schemes and build configurations, Firebase project and per-flavor theme. Use this whenever the user asks to add, create, or configure a new flavor, ambiente, entorno, environment, variante, or "un nuevo sabor", or asks why a new flavor fails to build on iOS or Android.
---

# Flutter add flavor

A flavor touches Dart, Android, iOS and Firebase. Missing any one of them produces a build that compiles on one platform and fails on the other, so go through every section and report each one.

Naming convention (shared with `flutter-build-release`, which discovers flavors by globbing entrypoints):
- Entrypoint: `lib/main_<project>_<flavor>.dart` → `lib/main_united_staging.dart`
- Flavor id: `<project><Flavor>` → `unitedStaging`
- API base URL, depending on the project's env mode (Step 0):
  - **dart-define:** `env/<flavor>.json` → `env/staging.json` with key `BASE_URL`
  - **dotenv:** `.env` key `BASE_URL_<PROJECT>_<FLAVOR>` → `BASE_URL_UNITED_STAGING`

## Step 0 — Resolve and pick a template flavor

```bash
ls lib/main_*_*.dart                              # project prefix + existing flavors
grep -rn "enum" lib/flavors/flavor_init.dart      # flavor enum
cat lib/flavors/config/flavor_config.dart         # flavor map + how BASE_URL is read
ls env/*.json 2>/dev/null; grep -nE '^\s*-\s*\.env\s*$' pubspec.yaml   # env mode
ls android/app/build.gradle* ; ls ios/Flutter/*.xcconfig
ls ios/Runner.xcodeproj/xcshareddata/xcschemes/
```

**Env mode** — detect it, don't assume. It decides how the new flavor gets its URL:

| Mode | Signal | Where the URL lives |
|---|---|---|
| dart-define (e.g. UNITED) | `env/<flavor>.json` exists, or `flavor_config.dart` reads `String.fromEnvironment('BASE_URL')` | `env/<flavor>.json` (gitignored; template `env/example.json`), passed with `--dart-define-from-file=env/<flavor>.json` on every run/build/test |
| dotenv (e.g. FinsofApp) | `.env` under `assets:` in `pubspec.yaml`, `dotenv.env[...]` in `flavor_config.dart` | `.env` key `BASE_URL_<envPrefix>`, loaded with `flutter_dotenv` |

If both signals appear, the project is mid-migration: use dart-define and tell the user.

Use the **closest existing flavor** as the template (usually `qa` for a pre-prod environment). Every step below is "copy the template's block and change only the flavor name and its values".

Ask the user for anything you can't infer: the API base URL, Android applicationId / iOS bundle id for the new flavor, app display name, and which Firebase project to use. Never point a non-prod flavor at the prod Firebase project or prod URL by default.

## 1. Dart

### Flavor enum — `lib/flavors/flavor_init.dart`

Add the value to the `Flavor` enum, keeping the `<project><Flavor>` naming. `FlavorConfig` itself needs no change: it is a singleton that receives the flavor and a display name.

```dart
enum Flavor {
  unitedDev,
  unitedQa,
  unitedStaging,
  unitedProd,
}

class FlavorConfig {
  static FlavorConfig? _instance;
  final Flavor flavor;
  final String name;

  static FlavorConfig get instance => _instance!;

  FlavorConfig._({
    required this.flavor,
    required this.name,
  });

  factory FlavorConfig({
    required Flavor flavor,
    required String name,
  }) {
    return _instance ??= FlavorConfig._(
      flavor: flavor,
      name: name,
    );
  }
}
```

Then search for every `switch` / `case` on `Flavor` and add the new value — a non-exhaustive switch is a compile error in Dart 3, which is useful: `flutter analyze` lists each place to update.

```bash
grep -rn "Flavor\.unitedQa" lib/
```

### Flavor values — `lib/flavors/config/flavor_config.dart`

`FlavorConfigure.configure()` reads the flavor's values from `_getFlavorConfig()`:

| Key | Mode | Used for |
|---|---|---|
| `envPrefix` | dotenv only | Builds the `.env` key `BASE_URL_<envPrefix>` → `AppConfig.apiUrl` |
| `pathName` | both | `AppImages.pathName` — the flavor's image asset folder |
| `appName` | both | `AppConfig.appName` and `AppConstants.appFlavorName` |

In **dart-define** mode the map has no `envPrefix`: the URL is the compile-time `String.fromEnvironment('BASE_URL')`, validated at startup ("Falta BASE_URL…" if it is empty or not https), so the case only carries `pathName` and `appName`.

Add a case to the switch, copying the template flavor's map and changing only `envPrefix` in dotenv mode (and `pathName` / `appName` if the user says this flavor has its own assets or branding). Dotenv example:

```dart
static Map<String, String> _getFlavorConfig() {
  switch (FlavorConfig.instance.flavor) {
    case Flavor.unitedDev:
      return {
        'envPrefix': 'UNITED_DEV',
        'pathName': 'united',
        'appName': 'UNITED',
      };
    case Flavor.unitedQa:
      return {
        'envPrefix': 'UNITED_QA',
        'pathName': 'united',
        'appName': 'UNITED',
      };
    case Flavor.unitedStaging:
      return {
        'envPrefix': 'UNITED_STAGING',
        'pathName': 'united',
        'appName': 'UNITED',
      };
    case Flavor.unitedProd:
      return {
        'envPrefix': 'UNITED_PROD',
        'pathName': 'united',
        'appName': 'UNITED',
      };
  }
}
```

Dart-define example (same switch, no `envPrefix`):

```dart
    case Flavor.unitedStaging:
      return {
        'pathName': 'united',
        'appName': 'UNITED',
      };
```

The switch has no `default`, so after adding the enum value `flutter analyze` reports it as non-exhaustive until this case exists. Never add a `default` to silence it.

If `pathName` changes, the asset folder for that name must exist with the same file names as the template's folder (check `AppImages` and the `assets:` section of `pubspec.yaml`).

### Entrypoint — `lib/main_united_staging.dart`

Copy the template flavor's entrypoint and change only the enum value and the display name. **Keep the argument passed to `mainCommon` exactly as the template has it** unless the user says this flavor needs a different value.

```dart
import 'package:united/flavors/main_common.dart';

import 'flavors/flavor_init.dart';

void main() {
  FlavorConfig(
    flavor: Flavor.unitedStaging,
    name: 'UNITED Staging',
  );
  mainCommon(2000);
}
```

`name` is the flavor's display name inside the app; the launcher name on the device is set per platform (Android `resValue`, iOS display name) in the next sections.

### API base URL (env file)

The URL comes from the user (Step 0). Never invent it or reuse the prod URL.

**dart-define mode** — create `env/staging.json` locally with every key the template's file has (today only `BASE_URL`, https):

```json
{
  "BASE_URL": "https://staging-api.example.com/"
}
```

- It is gitignored like the other `env/*.json`: don't commit it, and check `git status` doesn't list it. Tell the user each dev (and CI, if it builds this flavor) needs their own copy.
- If the new flavor needs a key that `env/example.json` doesn't have, add it there with a placeholder value (that file is versioned, so no real URLs).
- Add a configuration to `.vscode/launch.json` copying the template's entry:

  ```json
  {
      "name": "united_staging",
      "request": "launch",
      "type": "dart",
      "program": "lib/main_united_staging.dart",
      "args": [
          "--flavor",
          "unitedStaging",
          "--dart-define-from-file=env/staging.json"
      ]
  }
  ```

**dotenv mode** — add every key the template flavor has to `.env`, with this flavor's values:

```
BASE_URL_UNITED_STAGING=https://staging-api.example.com
```

If `.vscode/launch.json` exists in dotenv mode, add the configuration the same way without the `--dart-define-from-file` arg.

### Theme

If `lib/flavors/theme/theme_flavors.dart` switches on the flavor, add a case (reusing the template's colors is fine unless the user says otherwise).

## 2. Android

Groovy (`android/app/build.gradle`):
```groovy
productFlavors {
    unitedStaging {
        dimension "app"                       // mirror
        applicationId "com.nextline.united.staging"
        resValue "string", "app_name", "UNITED Staging"
    }
}
```

Kotlin DSL (`build.gradle.kts`):
```kotlin
create("unitedStaging") {
    dimension = "app"
    applicationId = "com.nextline.united.staging"
    resValue("string", "app_name", "UNITED Staging")
}
```

Firebase: place this flavor's `google-services.json` at `android/app/src/unitedStaging/google-services.json` (mirror where the template flavor keeps its file).

## 3. iOS

Flutter maps `--flavor unitedStaging` to the Xcode **scheme** `unitedStaging` and to build configurations named `Debug-unitedStaging`, `Release-unitedStaging`, `Profile-unitedStaging`. All four must exist with those exact names.

1. In Xcode → Runner project → Info → Configurations: duplicate the template's three configurations and rename them with the new flavor suffix.
2. Create `ios/Flutter/` xcconfig files for them if the template has per-flavor xcconfigs (copy and rename).
3. Product → Scheme → Manage Schemes: duplicate the template scheme, rename to `unitedStaging`, mark **Shared**, and point each action (Run/Test/Profile/Analyze/Archive) to the matching new configuration.
4. Set `PRODUCT_BUNDLE_IDENTIFIER` and display name for the new configurations.
5. Firebase: add this flavor's `GoogleService-Info.plist` the same way the template does (per-config copy script or per-flavor folder).

## 4. Firebase options

If the project uses `lib/firebase_options.dart` per flavor (FlutterFire CLI), run `flutterfire configure` for the new Firebase project with the new bundle/application ids and wire it in `lib/flavors/config/firebase_config.dart` the way the template flavor is wired.

## 5. Verify

```bash
# dart-define mode (drop --dart-define-from-file in dotenv mode)
flutter run -t lib/main_united_staging.dart --flavor unitedStaging --dart-define-from-file=env/staging.json   # Android device
flutter run -t lib/main_united_staging.dart --flavor unitedStaging --dart-define-from-file=env/staging.json   # iOS simulator
flutter analyze
```

Then update the repo's `CLAUDE.md`: the **Project variables** table (flavors, entrypoints, and the env keys row: `env/{dev,qa,staging,prod}.json` in dart-define mode) and the `flutter run` / `flutter build` commands, adding the new flavor's line with its `--dart-define-from-file=env/<flavor>.json` in dart-define mode.

## Anti-patterns

| ❌ Don't | ✅ Do | Why |
|---|---|---|
| Change the `mainCommon(...)` argument while copying the entrypoint | Keep the template's value | It is shared bootstrap configuration; changing it silently alters app behavior for that flavor |
| Create only the Dart entrypoint | Dart + Android + iOS + Firebase + env file (`.env` or `env/<flavor>.json`) | The build fails on whichever platform was skipped |
| iOS scheme named `staging` or `UnitedStaging` | Exactly `unitedStaging`, configs `Release-unitedStaging` etc. | Flutter looks up the names literally |
| Scheme not marked Shared | Mark it Shared | Unshared schemes live in xcuserdata and disappear on other machines / CI |
| Reuse the prod `google-services.json` / `GoogleService-Info.plist` | Separate Firebase app (or the one the user specifies) | Push tokens and analytics would mix with production |
| Same applicationId / bundle id as another flavor | Unique id per flavor | Installing one flavor overwrites the other on the device |
| Hardcode the base URL in Dart | `env/<flavor>.json` (dart-define) or `.env` key `BASE_URL_<envPrefix>` (dotenv) | Every flavor resolves its URL the same way |
| dart-define: commit `env/staging.json`, or fill it by copying `env/example.json` | Local gitignored file with the URL the user gave; only placeholders in `example.json` | Real URLs stay out of git; a placeholder URL builds fine and fails on every request |
| dart-define: launch config or `CLAUDE.md` command without `--dart-define-from-file=env/<flavor>.json` | Add it to every run/build/test command of the flavor | The app closes at startup with "Falta BASE_URL…" |
| dotenv: `.env` key missing or misspelled (`BASE_URL_UNITED_STG` vs `envPrefix: 'UNITED_STAGING'`) | Key name = `BASE_URL_` + the exact `envPrefix` | `configure()` falls back to `''` — the app starts but every request fails, with no error at startup |
| Add `default:` to the `_getFlavorConfig()` switch | One explicit `case` per flavor | `default` hides a missing flavor and silently gives it another flavor's URL |
| New `pathName` without its asset folder | Reuse the template's `pathName` or create the folder with the same files | Images fail to load only at runtime |

## Finish

Report a checklist with each area (Dart, env file (`.env` or `env/<flavor>.json`), VS Code launch config, Android, iOS configs, iOS scheme, Firebase, CLAUDE.md) marked done or pending, and list anything that must be done manually in Xcode or the Firebase console.
