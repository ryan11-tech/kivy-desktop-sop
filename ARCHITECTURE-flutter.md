# ZinmeAPP - Flutter + Zin Mae Backend API Architecture

Companion to [PRD-flutter.md](./PRD-flutter.md).

Current v1 implementation stack:

- Flutter Material app.
- Zin Mae backend API for auth, staff session refresh, shops, SOPs, and
  recipes, and admin CRUD.
- Dio with cookie persistence for backend API sessions.
- Provider / ChangeNotifier for app state.
- SharedPreferences for local user preferences and local favorites.
- FlutterSecureStorage for per-user/device PIN verifiers.

- No offline mode in v1.

Firebase, Riverpod, and go_router notes in older documents are historical or
future-only. Do not migrate to them in this pass.

---

## 1. High-level system

```mermaid
flowchart LR
    subgraph Devices["Shop devices"]
        Staff["Staff app - Flutter"]
    end

    subgraph App["Flutter app"]
        UI["Screens"]
        State["Provider / ChangeNotifier controllers"]
        Repo["Repositories"]
        Dio["Dio API client + cookie store"]
    end

    subgraph Backend["Zin Mae backend"]
        Auth["Better Auth session endpoints"]
        API["Staff, shop, recipe, and SOP APIs"]
        DB["Backend database"]
    end

    Staff --> UI
    UI --> State
    State --> Repo
    Repo --> Dio
    Dio --> Auth
    Dio --> API
    API --> DB
```

The Flutter app is staff-facing by default. Admin accounts can also manage
staff access and basic recipe/SOP content through the same backend portal APIs.
Server-side backend permissions determine which shops and content can be read or
mutated.

---

## 2. Client layers

```mermaid
flowchart TB
    UI["Screens and widgets"]
    State["Provider / ChangeNotifier controllers"]
    Repo["Repositories"]
    Models["Typed models and serializers"]
    API["Dio StaffApiClient"]
    Backend["Zin Mae backend API"]

    UI --> State
    State --> Repo
    Repo --> Models
    Repo --> API
    API --> Backend
```

Rule: screens never call Dio or backend APIs directly. They consume typed
models and state from repositories/controllers, or use the shared
`StaffApiClient` for admin portal operations.

```text
lib/
  main.dart
  app.dart
  theme/
  l10n/
  core/
    auth/
    firestore/
    models/
  features/
    auth/
    no_access/
    home/
    category/
    item_detail/
    item_form/
    favorites/
    settings/
    admin_users/
  widgets/
```

---

## Older sections (moved)

Section 2a (the removed scheduling feature) and sections 3-8, 10 and 11 (the
planned Firebase design) were moved to
[docs/archive/2026-06-28-kivy-and-firebase-era.md](docs/archive/2026-06-28-kivy-and-firebase-era.md)
on 2026-12-01. Their open questions are in [docs/OPEN-ITEMS.md](docs/OPEN-ITEMS.md).

---

## 9. Connectivity

v1 does not support offline mode.

```mermaid
flowchart LR
    App["Flutter app"] --> Conn["Connectivity monitor"]
    Conn --> Online["Online - normal Firebase reads/writes"]
    Conn --> Offline["Offline - show no connection state"]
```

When offline:

- block login/register/access refresh
- block writes
- show no-connection state or blocking banner
- do not promise cached content is current
