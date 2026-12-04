# ZinmeApp - Project Guide

> **For:** the one main guide for working on the Flutter staff app in this repo
> **Status:** current
> **Last checked:** against `37b1d82` on 2026-12-01

This is the canonical guide. `CLAUDE.md` only points here. If another doc in this repo disagrees with
this file, this file wins (except `.specify/memory/constitution.md`: there the stricter rule wins).

## 1. What this app is

`ZinmeApp` (Dart package `zinme_app`) is the Flutter staff app for the Zin Mae tea shop. It runs on
Android and iOS phones and tablets. The folder name `kivy-desktop-sop` is history: the old Python/Kivy
app is frozen under `legacy/kivy_desktop_sop/`. Do not edit it unless the owner asks.

What staff can do today:

- Sign in with email + password (accounts are made by an admin; there is no self sign-up). On first
  sign-in they must change the one-time password.
- Pick the active shop (staff with one shop skip this step).
- Read published SOPs and recipes for the active shop. Scale recipe amounts.
- Clock in and clock out with the phone's location, and see their attendance history.
- See and edit their own profile.
- Keep favorites and local settings on the device. A 4-digit PIN locks the app on the device.

What admins can also do (account role `admin`):

- Manage staff accounts: create, edit shops and roles, suspend with a reason, give a new one-time
  password, delete (feature 011, PR #10, 2026-10-24).
- Basic SOP and recipe content: list, create, edit, publish, unpublish, archive; list and create
  categories.

The backend is the Zin Mae API in the separate `zin_mae` repo. It decides all access.

Scheduling (shift booking) was removed from the app in change-set 002 (PR #8, 2026-06-29). Do not add
code that calls `/staff/scheduling/*`; those routes are gone.

## 2. Commands

```sh
flutter pub get
dart format .
flutter analyze
flutter test
flutter run
```

Run `dart format .`, `flutter analyze` and `flutter test` before every commit. If one cannot run (no
network, missing SDK), say so in your final report.

Compile-time settings (`--dart-define`):

| Name | Default | What it does | Where |
|------|---------|--------------|-------|
| `ZINME_API_BASE` | `https://zinmeteahouse.com/api` | Base URL of the Zin Mae API. | `lib/core/api/staff_api_client.dart:44` |
| `ZINME_USE_MOCK_SOPS` | `false` | If the SOP call fails, show bundled mock SOPs. Dev only. | `lib/core/config/app_config.dart:8` |
| `ZINME_USE_MOCK_RECIPES` | `false` | If the recipe call fails, show bundled mock recipes. Dev only. | `lib/core/config/app_config.dart:16` |

Example for a local backend on the Android emulator (debug builds allow plain HTTP to `10.0.2.2`,
`localhost` and `127.0.0.1`, see `android/app/src/debug/res/xml/network_security_config.xml`):

```sh
flutter run --dart-define=ZINME_API_BASE=http://10.0.2.2:<port>/api
```

There are no secrets in the app and no `.env` file. Never put a secret in code or docs.

## 3. Stack

- Flutter stable (3.41.6 with Dart 3.11.4 at last check; `pubspec.yaml` needs Dart `^3.7.2`).
- Material 3.
- State: Provider + `ChangeNotifier` controllers.
- Routing: Material routes plus a main shell with Home / Favorites / Settings tabs.
- HTTP: Dio. The Better Auth session cookie is kept in a `PersistCookieJar` in the app documents folder,
  so the user stays signed in after a restart.
- No local database. Device state uses SharedPreferences and secure storage.
- Not used: Firebase, Riverpod, `go_router`, BLoC, GetX. Do not add them unless the owner asks for a
  migration.

Dependencies in `pubspec.yaml` and what each one is for:

| Package | Used for |
|---------|----------|
| `dio`, `dio_cookie_manager`, `cookie_jar` | API calls and the persisted session cookie |
| `path_provider` | folder for the cookie jar |
| `provider` | app state |
| `shared_preferences` | local settings and favorites |
| `flutter_secure_storage` | session data and PIN check values |
| `crypto` | salted hash of the PIN |
| `connectivity_plus` | online / offline check |
| `geolocator` | location for clock in / clock out |
| `flutter_lints` (dev) | lint rules |
| `mocktail` (dev) | test mocks |
| `flutter_test` (dev) | tests |

Add a new package only when the feature you are building needs it now. Say why in the PR.

## 4. Architecture

Layers, from top to bottom:

```text
screens / widgets  (lib/features, lib/widgets)
      |
controllers / providers  (ChangeNotifier in lib/core/**)
      |
repositories  (lib/core/sops, recipes, attendance, ...)
      |
StaffApiClient + models  (lib/core/api, lib/core/models, ...)
      |
Zin Mae API
```

Layer rules (the only copy of them):

- Screens and widgets never create an HTTP client and never import Dio.
- Only repositories and `StaffApiClient` know backend paths. Admin screens may call the shared
  `StaffApiClient` from Provider.
- Controllers/providers own app state and workflow decisions.
- Models own JSON parsing, validation and small domain helpers.
- Always read `contentType`. Never guess recipe vs SOP from which fields are filled.
- Who may see or do something is a permission rule that can be tested outside widgets. Hiding a button
  is not security; the backend decides.
- Do not keep shop content in local JSON or SQLite.
- Keep IDs stable. Do not make a new ID when a name changes.

Folder tree (`lib/` today):

```text
lib/
  main.dart                 builds the API client, repositories, controllers; runs the app
  app.dart                  Provider tree, theme, PIN lock gate (background 30 s, idle 15 min)
  theme/                    app_colors.dart, app_theme.dart
  core/
    api/                    StaffApiClient, cookie store, admin API models, API exceptions
    attendance/             attendance controller, models, repository, location service
    auth/                   PIN lock service, PIN credential store (+ older auth/access controllers)
    config/                 app_config.dart (--dart-define flags)
    firestore/              local repositories: favorites, mock catalog (name is history; no Firebase)
    models/                 ContentItem, Category, Parameter, RecipeVariant, Member
    preferences/            user preferences model, repository, controller
    recipes/                remote + fallback repositories, catalog controller, category mapper
    search/                 content_search.dart
    security/               privacy_screen_guard.dart
    sops/                   remote + fallback repositories, catalog controller, category mapper
    staff/                  session controller/state, secure session store, shop, staff user,
                            staff profile + controller, connectivity probe
  features/
    admin_users/            user access screen (admins)
    attendance/             attendance history screen
    auth/                   older auth gate (not used by the app today)
    category/               category screen
    favorites/              favorites screen
    home/                   home shell, attendance card
    item_detail/            recipe / SOP detail
    item_form/              content management form (admins)
    no_access/              older no-access screen (not used by the app today)
    pin/                    PIN screen
    settings/               settings screen
    staff_auth/             login, change password, shop selection, auth router
    staff_profile/          profile view and edit
  widgets/                  content_chips.dart
```

Flow at start: `StaffAuthRouter` (`lib/features/staff_auth/staff_auth_router.dart`) shows splash ->
login -> change password -> shop selection -> "no shop" or "offline" screens as needed -> the PIN gate
-> the home shell.

## 5. API the app calls

All calls go through `StaffApiClient` (`lib/core/api/staff_api_client.dart`). Staff routes:
`/staff/login`, `/staff/change-initial-password`, `/staff/me`, `/staff/me/shops`, `/staff/profile`,
`/staff/shops/:shopId/sops`, `/staff/shops/:shopId/recipes`, `/staff/attendance/*`. Admin routes:
`/portal/shops`, `/portal/staff/*` (including `one-time-password`), `/portal/sops/*`,
`/portal/recipes/*`. The full list with methods and line numbers is in
[ARCHITECTURE-flutter.md](ARCHITECTURE-flutter.md#4-endpoints-the-app-calls).

If you change a request or response shape, change it together with the `zin_mae` repo.

## 6. Testing

Tests live in `test/`, in the same folders as `lib/` (`test/core/...`, `test/features/...`). Use
`mocktail` and fakes only for outside boundaries (API, storage, location).

Add or update tests when you change:

- model parsing and validation;
- recipe and SOP visibility rules;
- amount scaling;
- search matching;
- attendance flow and location handling;
- preferences, PIN credential store, staff session and profile;
- admin user rules (one-time password, suspend reason);
- any main screen flow you touch (widget test).

Every meaningful change has a unit test, a widget test, or, if it truly cannot be automated yet, a
short note on how you checked it by hand.

Lints (`analysis_options.yaml`): `flutter_lints` plus strict casts, strict inference, strict raw types,
`directives_ordering`, `prefer_single_quotes`, `prefer_final_locals`, `prefer_const_constructors`,
`sort_constructors_first`, `always_declare_return_types`, `avoid_print`. `legacy/**` is excluded.

## 7. AI coding rules

Before editing:

- Read this file, then [PRD-flutter.md](PRD-flutter.md) and
  [ARCHITECTURE-flutter.md](ARCHITECTURE-flutter.md) for the area you change.
- Look at the existing code before you pick a pattern. Reuse what is there.
- Keep changes small enough to check.
- Do not edit `legacy/kivy_desktop_sop/` unless the task is about the old Kivy app.

While editing:

- Follow the layer rules in section 4.
- Keep permission decisions testable outside widgets.
- Prefer typed helpers over string parsing by hand.
- Do not log tokens, cookies, PINs or personal data.

After editing:

- Run the three checks in section 2.
- If you find something still open, add it to [docs/OPEN-ITEMS.md](docs/OPEN-ITEMS.md) with a date and a
  source.

## 8. Code conventions

Dart and Flutter:

- Widgets do layout, interaction and view formatting only. Domain decisions live in models,
  repositories, controllers or providers.
- Prefer small typed classes and immutable models with clear constructors.
- Use `Map<String, Object?>` at JSON boundaries. Avoid `dynamic` outside small parser code.
- Repositories return `Future`/`Stream` of app models, not SDK objects.
- Prefer composition over inheritance. Keep feature folders shallow.
- Prefer `const` widgets.
- Imports in three groups: Dart SDK, packages, local. Sorted inside each group.
- Catch only the exception you can handle. No broad `catch`.
- Comments explain a non-obvious *why* (a limit, a workaround). Do not repeat what the code says.
- No emojis in code, rule docs, or commit messages.

Names and values:

- Package `zinme_app`. Brand on screen: ZINMÉ.
- Enum values match the strings the backend API sends: `ContentType` = `recipe`, `sop`;
  `ContentStatus` = `draft`, `published` (the admin portal API also uses `archived`).
- `MemberRole` (`admin`, `staff`, `none`) and `AccessStatus` (`pending`, `active`, `disabled`) in
  `lib/core/models/member.dart` are older app-side enums used for the visibility rule. The signed-in
  user's admin flag comes from `accountRole` (`lib/core/staff/staff_user.dart:67`).

State and routing:

- Provider + `ChangeNotifier` only. Do not mix in Riverpod. No event bus, DI container or plugin system.
- Material routes plus the main shell. No `go_router`.

UI:

- Material 3. The look is dark red, black, dark surfaces and gold.
- Staff screens are for busy shifts: easy to scan, big tap targets, little typing.
- Use icons for frequent actions (add, edit, delete, favorite, search, lock, settings).
- Keep admin controls clearly apart from staff actions.
- No marketing or landing pages inside the app.

Errors:

- Messages to users are plain and say what to do next. Show the server's message when it has one.
- When offline, never claim cached shop content is current.
- Repository errors keep enough detail for logs and tests.

## 9. Known limits

See [docs/OPEN-ITEMS.md](docs/OPEN-ITEMS.md). The main ones: theme mode and language settings are saved
but not applied; the PIN is a shared 4-digit default per device until a server-issued PIN exists.

## 10. Read next

- [ARCHITECTURE-flutter.md](ARCHITECTURE-flutter.md) - client architecture and the full endpoint list.
- [PRD-flutter.md](PRD-flutter.md) - product behaviour, roles, screens.
- [docs/README.md](docs/README.md) - index of all docs.
- [docs/OPEN-ITEMS.md](docs/OPEN-ITEMS.md) - what is still open.
- [specs/README.md](specs/README.md) - feature specs index.
- `.specify/memory/constitution.md` - the durable principles for changes (Spec Kit).
