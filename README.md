# ZinmeApp

> **For:** a short start page for the Flutter staff app
> **Status:** current
> **Last checked:** against `37b1d82` on 2026-12-01

Flutter staff app for the Zin Mae tea shop (Android and iOS). Staff sign in, pick their shop, read
published SOPs and recipes, clock in and out, and keep favorites. Admins also manage staff accounts and
basic content. The backend is the Zin Mae API (`zin_mae` repo).

The old Kivy desktop app is frozen under `legacy/kivy_desktop_sop/` and is not developed any more.

## Run

```sh
flutter pub get
flutter run
```

To use another backend: `flutter run --dart-define=ZINME_API_BASE=<url>/api`. All settings are listed
in [AGENTS.md](AGENTS.md#2-commands).

## Check before a commit

```sh
dart format .
flutter analyze
flutter test
```

## Docs

- [AGENTS.md](AGENTS.md) - the main guide: commands, architecture rules, folder tree, testing,
  conventions. Start here.
- [ARCHITECTURE-flutter.md](ARCHITECTURE-flutter.md) - client architecture and the endpoints the app
  calls.
- [PRD-flutter.md](PRD-flutter.md) - product behaviour.
- [docs/README.md](docs/README.md) - index of all docs.
- [docs/OPEN-ITEMS.md](docs/OPEN-ITEMS.md) - what is still open.
- [specs/README.md](specs/README.md) - feature specs.
