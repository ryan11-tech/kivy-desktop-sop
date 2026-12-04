# Kivy and Firebase era notes

> **For:** old guidance for the Kivy desktop app and the planned Firebase design, moved out of the current docs
> **Status:** archived
> **Last checked:** against `37b1d82` on 2026-12-01

Kept as history; not guidance.

The current guide is [AGENTS.md](../../AGENTS.md). The text below was moved here on 2026-12-01 from
`AGENTS.md`, `ARCHITECTURE-flutter.md` and `PRD-flutter.md`, with headings one level lower. The
date in the file name (2026-06-28) is the last time this text was edited before the move. PIN
values that used to be written here were removed; the old Kivy app reads them from `data/pin.json`.

## Part 1 — Kivy desktop app guide (from AGENTS.md)

A Kivy desktop app that displays Standard Operating Procedure cards for tea / milk-tea preparation. Phone-shaped window (400×700), single-user, kiosk-style. Used by staff in a shop.

### Stack

- **Python 3.10+**, **Kivy 2.3.x** for UI.
- **JSON files on disk** as the data store (`data/*.json`). No database, no network, no async.
- Single process. Single user. No auth beyond a shared PIN.

Run: `python main.py`. Install: `pip install kivy`.

### Architecture (target)

Three layers. Keep them separate.

```
main.py              entry, ScreenManager wiring only
screens/             pure UI. No JSON. No file IO. No business logic.
services/            all data IO, validation, migrations, domain rules
data/                JSON files (recipes, pin, theme, lang)
assets/              fonts, images
theme.py / lang.py   read-only globals (TH, L) loaded once via services
utils.py             Kivy widget helpers only (buttons, labels, draw)
```

Rule: **screens never touch JSON**. They call `services.recipes.list()`, `services.recipes.update(...)`, etc. If a screen imports `json`, that's a bug.

### Data schema

`data/recipes.json` is versioned. The first key is always `schema_version`. Migrations live in `services/storage.py`.

```json
{
  "schema_version": 2,
  "categories": [
    {
      "id": "black_tea_base",
      "name": "Black Tea Base",
      "icon": "",
      "recipes": [
        {
          "id": "base_001",
          "name": "Black Tea Concentrate",
          "type": "sop" | "drink" | "steps",
          "favorite": false,
          "notes": "",
          "image": "assets/recipes/black_tea.jpg",
          "updated_at": "2026-05-03T10:00:00Z",

          "parameters": [{"name": "...", "amount": 1.0, "unit": "g"}],
          "steps":      ["..."],
          "variants":   [{"type": "Hot"|"Iced", "ingredients": [{"name":"...","amount":1.0,"unit":"ml"}]}]
        }
      ]
    }
  ]
}
```

#### Recipe types

- `sop`     — `parameters[]` + `steps[]` (e.g. brewing a base).
- `drink`   — `variants[]` with Hot / Iced ingredient lists.
- `steps`   — `steps[]` only (procedure with no quantities).

Always read the `type` field. Do not infer the shape from which keys are present.

#### IDs

- IDs are stable. Renaming a category or recipe must **not** change its `id`.
- New IDs are generated as `slugify(name) + short_random_suffix` to avoid collisions.
- Lookup is always by `id`, never by `name`.

#### Images

- Stored as **paths relative to project root** (e.g. `assets/recipes/foo.jpg`).
- Absolute paths from another machine (`C:/Users/.../`) are stripped on migration.

### `data/pin.json`

```json
{ "pin": "<staff pin>", "admin_pin": "<admin pin>", "enabled": true, "mode": "Staff" }
```

- `mode`: "Staff" or "Admin". Admin sees edit/delete/add buttons, Staff doesn't.
- `mode` resets to "Staff" on every app start (see `splash_screen.go_next`).
- PIN is plaintext. This is a kiosk app on a trusted device. Don't add hashing without a real threat model.

### Conventions

#### Code

- **No business logic in screens.** Screen methods set up widgets and bind callbacks. Callbacks call services.
- **No bare `except:`.** Catch the specific exception you can handle. Let the rest crash — `main.py` has a top-level handler.
- **Atomic writes.** Use `services.storage.write_json` (write to `*.tmp`, `os.replace`). Never write directly with `open(path,"w")`.
- **No comments explaining what code does.** Comment only non-obvious *why* (a constraint, a workaround, a Kivy quirk).
- **No emojis** in code, comments, or commit messages.
- **Imports**: stdlib, third-party, local — three blocks, alphabetised inside each.

#### Kivy

- Each screen has one `build_ui()` (or `_build()`) that builds from scratch on `on_enter`. That's the rebuild model. Keep it.
- For canvas drawing, define one local `def draw(w, *_):` and `bind(pos=draw, size=draw)`. Don't redefine the same draw closure five times in one method — extract a helper to `utils.py`.
- Tkinter is **lazy-imported** inside the function that needs the file picker. Never at module top level — it pulls in `tkinter` for users who never open the dialog.
- Use `Clock.schedule_once` for navigation that must happen after the current frame. Never use `time.sleep` on the main thread.

#### Schema changes

When you change the recipe schema:

1. Bump `SCHEMA_VERSION` in `services/storage.py`.
2. Add a migration function `_migrate_v{N-1}_to_v{N}(data)`.
3. Append it to the `MIGRATIONS` list.
4. Update this file's "Data schema" section.

Migrations run on load. They are pure functions over the dict. Never break old files.

### Things we don't do

- Don't add a real database (SQLite, etc.) until the recipe count needs it. ~1000 recipes still fits JSON fine.
- Don't add async / threads. Kivy main loop + small JSON files = fast enough.
- Don't introduce a new dependency without removing one. Keep the install one-liner.
- Don't build a "framework" inside the app. No event bus, no DI, no plugin system. This is a 6-screen app.
- Don't add unit tests for trivial Kivy widget code. Test the services layer only (data shape, migration, parsing).
- Don't auto-generate IDs from user-typed names without a uniqueness check.

### Workflow

- Edit. Run `python main.py`. Click through the affected screen. That's the test loop.
- Default PINs: see `data/pin.json`. The admin button in the drawer prompts for the admin PIN.
- To reset everything: delete `data/theme.json` and `data/pin.json`. They regenerate.

### Known debt (track here)

- `home_screen.py` is 800 lines. The drawer should move to its own file when next touched.
- `lang.py` hardcodes three languages in one Python dict. If a fourth language is added, move strings to `data/lang.json`.
- No undo for delete operations. Categories and recipes are gone on save.

### Firebase boundaries (from AGENTS.md)

When Firebase is added:

- Add `firebase_options.dart` through FlutterFire CLI, do not hand-write config.
- Put Firestore reads/writes in `core/firestore/*_repository.dart`.
- Put Auth session and custom-claim refresh logic in `core/auth`.
- Put Cloud Functions calls behind repository/controller methods.
- Security rules are the source of truth. UI hiding is not authorization.

## Part 2 — Old architecture sections (from ARCHITECTURE-flutter.md)

### 2a. Scheduling / booking architecture (historical — removed in change-set 002)

> **Scheduling removed from mobile (change-set 002 — done).**
> The layers described below used to exist in the codebase and were deleted in
> recruitment scheduling redesign change-set 002. Shift booking was replaced by
> applicant session-template selection during the careers registration flow (web
> only). The Flutter app keeps SOP content, attendance (clock in/out), and all
> other tabs. Do NOT implement new work against these layers; this section is
> retained only as a record of what was removed.

#### What existed (pre-removal, as-built)

The Flutter app previously included a full self-service shift-booking feature
backed by seven `/api/staff/scheduling/*` endpoints:

| StaffApiClient call | Endpoint |
|---|---|
| `listOpenSlots` | `GET /staff/scheduling/shift-slots` |
| `getSlot` | `GET /staff/scheduling/shift-slots/:id` |
| `createBooking` | `POST /staff/scheduling/bookings` |
| `listMyBookings` | `GET /staff/scheduling/bookings/my` |
| `cancelBooking` | `DELETE /staff/scheduling/bookings/:id` |
| `listScheduleAlerts` | `GET /staff/scheduling/alerts` |
| `markAlertRead` | `POST /staff/scheduling/alerts/:id/read` |

The client architecture for this feature spans:

- `lib/features/schedule/` — Schedule tab screen, booking detail screens, and
  the AlertsScreen (schedule-change notifications).
- `lib/core/booking/` — `BookingRepository` (abstract + `RemoteBookingRepository`
  implementation), `BookingController` (ChangeNotifier), and `booking_models.dart`
  (`OpenSlot`, `MyBooking`, `ScheduleAlert`).
- `lib/features/home/home_screen.dart` — Schedule nav-tab wire-up, `BookingController`
  instantiation, the alerts-bell `AppBar` action, and the `_nextShift` /
  `_todayShiftStart` computed getters that feed the `AttendanceCard`.
- `lib/features/home/attendance_card.dart` — `nextShift` parameter (displays
  the staff member's nearest upcoming booked shift) and `_latenessNote` /
  `_nextShiftRow` widgets (lateness relative to `todayShiftStart`).
- `app.dart` — `BookingRepository` DI registration in the Provider tree.
- `test/features/schedule/` — widget and unit tests for the schedule feature.

#### What was removed (change-set 002)

The following files and layers were deleted:

- `lib/features/schedule/` (entire directory — Schedule tab, booking screens,
  AlertsScreen).
- `lib/core/booking/` (entire directory — `BookingRepository`, `BookingController`,
  `booking_models.dart`).
- The 7 `/staff/scheduling/*` `StaffApiClient` call methods.
- `BookingRepository` DI registration in `app.dart`.
- `AttendanceCard` `nextShift` parameter, `_nextShiftRow()` widget, and
  `_latenessNote()` widget (booking tie-ins only; clock-in/out core is kept).
- Schedule-tab nav entry and `BookingController` lifecycle in `home_screen.dart`.
- `test/features/schedule/` booking tests.

The backend `/api/staff/scheduling/*` staff self-booking routes + handlers and the
`schedule.book` permission are removed too (change-set 002); the portal operational
scheduling endpoints remain server-side.


### 3. Historical Firebase target, not current v1

The remaining Firebase-oriented flow is retained as historical planning context
only. Current implementation uses the Zin Mae backend API stack described
above.

#### Registration and access flow

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant A as Flutter app
    participant Auth as Firebase Auth
    participant CF as Cloud Functions
    participant FS as Firestore

    U->>A: Register with Gmail/email + password
    A->>Auth: createUserWithEmailAndPassword
    Auth-->>CF: onAuthUserCreate trigger
    CF->>FS: create /users/{uid}
    CF->>FS: check bootstrap admin list and memberGrants
    alt email is bootstrap admin
        CF->>FS: create shops/{shopId}/members/{uid} role=admin active
        CF->>Auth: set custom claims admin
    else email has active grant
        CF->>FS: create shops/{shopId}/members/{uid} granted role active
        CF->>Auth: set custom claims role
    else no grant
        CF->>FS: create pending profile only
        CF->>Auth: set claims role=none pending
    end
    A->>Auth: force refresh token
    alt active role
        A->>U: Main app
    else no permission
        A->>U: No access screen
    end
```

No shop content is read until the refreshed token has an active `staff` or
`admin` claim for the configured shop.

---

### 4. Admin grants access by Gmail/email

```mermaid
sequenceDiagram
    autonumber
    participant Admin as Admin app
    participant CF as assignMemberByEmail
    participant Auth as Firebase Auth
    participant FS as Firestore

    Admin->>CF: {email, role}
    CF->>Auth: verify caller has admin claim
    CF->>FS: write shops/{shopId}/memberGrants/{emailKey}
    opt user already exists
        CF->>FS: write shops/{shopId}/members/{uid}
        CF->>Auth: set custom claims {shopId, role, active}
    end
    CF-->>Admin: success
```

If the user registers later, `onAuthUserCreate` picks up the existing grant and
activates the user.

---

### 5. Local PIN unlock

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant A as Flutter app
    participant Secure as Secure local storage
    participant Auth as Firebase Auth

    A->>U: First active login asks change default PIN 2222 or keep for now
    U->>A: Set or keep personal PIN
    A->>Secure: store salted PIN verifier for current uid/device
    A->>A: Lock on manual lock, background >30s, or 15m inactivity
    U->>A: Enter PIN
    A->>Secure: verify PIN for current uid
    A->>Auth: confirm Firebase session still exists
    alt valid session and PIN
        A->>U: Unlock app
    else 5 failed PIN attempts
        A->>U: Require email/password login
    else signed out or expired
        A->>U: Require email/password login
    end
```

The PIN is not a Firebase credential and does not grant server access by
itself. Biometric unlock is outside v1 and may be added later as an optional
shortcut after a personal PIN exists.

---

### 6. Content write path

```mermaid
sequenceDiagram
    autonumber
    participant Admin as Admin app
    participant Storage as Firebase Storage
    participant FS as Firestore
    participant Rules as Security Rules
    participant Staff as Staff app

    Admin->>Admin: Fill Recipe or SOP form and choose draft/published
    opt image selected
        Admin->>Storage: upload shops/{shopId}/items/{itemId}.jpg
        Storage-->>Admin: imageUrl and imagePath
    end
    Admin->>FS: set shops/{shopId}/items/{itemId}
    FS->>Rules: require role=admin and active
    Rules-->>FS: allow
    FS-->>Admin: ack
    opt status is published
        FS-->>Staff: listener update
    end
```

`contentType` determines whether the UI reads the `recipe` or `sop` section.
Staff listeners only receive published items. Admin listeners can include draft
and published items

Within those sections, `recipe.recipeType` and `sop.sopType` drive filtering,
form behavior, and detail-screen layout. Staff listeners only receive
published items. Admin listeners can include draft and published items.

---

### 7. Firestore data tree

```mermaid
flowchart TB
    root["Firestore root"]
    users["/users/{uid}"]
    shops["/shops/{shopId}"]
    members["/shops/{shopId}/members/{uid}"]
    grants["/shops/{shopId}/memberGrants/{emailKey}"]
    cats["/shops/{shopId}/categories/{categoryId}"]
    items["/shops/{shopId}/items/{itemId}"]
    favs["/shops/{shopId}/favorites/{uid}"]
    cfg["/shops/{shopId}/appConfig/global"]

    root --> users
    root --> shops
    shops --> members
    shops --> grants
    shops --> cats
    shops --> items
    shops --> favs
    shops --> cfg
```

`items` stores both recipes and SOPs. This keeps favorites, search, and
cross-category lists simple. Items use `status = draft | published`; deleted
items are permanently removed.

---

### 8. Security model

Custom claims:

```json
{
  "shopId": "main",
  "role": "staff",
  "accessStatus": "active"
}
```

Required enforcement:

- No auth: no access.
- `role=none` or `accessStatus=pending`: own profile/no-access state only.
- `staff active`: read categories/config, read published items, and write own
  favorites.
- `admin active`: manage content, categories, settings, and users.
- Storage item images: read active members only, write admins only.

The app may hide admin UI, but security rules and callable functions are the
source of truth.

---

### 10. Environments

```mermaid
flowchart LR
    Local["Local Flutter app"] --> Emulators["Firebase Emulator Suite"]
    Staging["Staging build"] --> StagingFB["Firebase staging project"]
    Prod["Production build"] --> ProdFB["Firebase production project"]
```

Use emulators for security-rules tests and access-flow tests.

---

### 11. Open architecture questions

- Should Google Sign-In be added, or is email/password enough?
- Should the bootstrap admin email live in Cloud Function config instead of
  client code before the first internal test?

## Part 3 — Old product sections (from PRD-flutter.md)

#### 4.2 Registration

- Users register with a Gmail/email address and password through the backend
  auth API.
- After registration, the backend creates or updates a user profile.
- New users default to `role = none` and `accessStatus = pending`.
- A pending user sees only a no-access screen:
  - no categories
  - no recipes
  - no SOPs
  - no favorites
  - no cached shop content
- Admins can grant access by Gmail/email address from the admin user-management
  screen.

#### 4.3 Admin bootstrap

For the first prototype, one or more admin Gmail/email addresses may be
hard-coded in app/backend configuration.

Important rule: client-side hardcoding is only for routing and prototype
convenience. Real authorization must still come from the backend session,
database permissions, and server-side route checks.

Bootstrap behavior:

- If a registered user's normalized email matches the bootstrap admin list, a
  backend bootstrap flow or admin seed script grants `role = admin`.
- After bootstrap, that admin can assign `staff` or `admin` access to other
  Gmail/email accounts.
- Before production, move bootstrap admin emails to environment configuration
  or a secure deployment setting.

#### 4.4 User access assignment

Admins can assign access by Gmail/email address.

Required admin actions:

- Add user by email.
- Set role: `staff` or `admin`.
- Disable access.
- Re-enable access.
- Remove access from the shop.
- View pending registered users.

Email matching uses a normalized email key:

- trim whitespace
- lowercase


### 7. Backend data model

Use a fresh backend schema. Do not migrate the Kivy JSON structure.

The schema should include shops from the start even though v1 only uses one
shop. This avoids a painful migration later. The backend is the source of
truth, and the mobile app reads and writes through authenticated API requests.

#### 7.1 Backend resources

```text
users
profiles
shops
shop_members
member_grants
categories
items
favorites
app_config
media_assets
```

The exact physical schema may be normalized for PostgreSQL, but API responses
should keep stable mobile-friendly shapes so the Flutter app can use typed
models.

#### 7.2 User profile

Global auth profile.

```jsonc
{
  "id": "userId",
  "email": "staff@gmail.com",
  "normalizedEmail": "staff@gmail.com",
  "displayName": "Staff Name",
  "createdAt": "<ISO timestamp>",
  "lastSeenAt": "<ISO timestamp>"
}
```

#### 7.3 Shop member

Shop-specific permission.

```jsonc
{
  "id": "memberId",
  "shopId": "main",
  "userId": "userId",
  "email": "staff@gmail.com",
  "normalizedEmail": "staff@gmail.com",
  "role": "staff",
  "accessStatus": "active",
  "createdAt": "<ISO timestamp>",
  "updatedAt": "<ISO timestamp>",
  "createdBy": "adminUserId",
  "updatedBy": "adminUserId"
}
```

Allowed roles:

- `admin`
- `staff`
- `none`

Allowed access statuses:

- `pending`
- `active`
- `disabled`

#### 7.4 Member grant

Admin-created access by Gmail/email address. This allows admins to grant access
before or after the user registers.

```jsonc
{
  "id": "grantId",
  "shopId": "main",
  "email": "staff@gmail.com",
  "normalizedEmail": "staff@gmail.com",
  "emailKey": "staff@gmail.com",
  "role": "staff",
  "accessStatus": "active",
  "createdAt": "<ISO timestamp>",
  "updatedAt": "<ISO timestamp>",
  "createdBy": "adminUserId",
  "updatedBy": "adminUserId"
}
```

`emailKey` is a safe deterministic key based on the normalized email. Use a
hash if needed to keep keys short and stable.

#### 7.5 Category

```jsonc
{
  "id": "milk_tea",
  "shopId": "main",
  "name": "Milk Tea",
  "icon": "T",
  "order": 10,
  "createdAt": "<ISO timestamp>",
  "updatedAt": "<ISO timestamp>",
  "createdBy": "adminUserId",
  "updatedBy": "adminUserId"
}
```

#### 7.6 Content item

One backend resource stores both recipes and SOPs.

```jsonc
{
  "id": "itemId",
  "shopId": "main",
  "contentType": "recipe",
  "status": "published",
  "categoryId": "milk_tea",
  "name": "Classic Milk Tea",
  "searchKeywords": ["classic", "milk", "tea"],
  "imageUrl": "https://...",
  "imagePath": "shops/main/items/itemId.jpg",
  "notes": "",
  "recipe": {
    "recipeType": "drink",
    "parameters": [],
    "steps": [],
    "variants": [
      {
        "key": "hot",
        "name": "Hot",
        "parameters": [],
        "steps": []
      },
      {
        "key": "cold",
        "name": "Cold",
        "parameters": [],
        "steps": []
      }
    ]
  },
  "sop": {
    "sopType": "other",
    "parameters": [],
    "steps": []
  },
  "order": 0,
  "publishedAt": "<ISO timestamp>",
  "publishedBy": "adminUserId",
  "createdAt": "<ISO timestamp>",
  "updatedAt": "<ISO timestamp>",
  "createdBy": "adminUserId",
  "updatedBy": "adminUserId"
}
```

Shape rules:

- `contentType` is the discriminator. UI must read it.
- `recipe` and `sop` objects are always present for schema stability.
- `status` is `draft` or `published`.
- Staff API responses include only published items.
- Admin API responses can include draft and published items.
- For `recipe`, use `recipe.recipeType`, `recipe.parameters`,
  `recipe.steps`, and `recipe.variants`.
- For `sop`, use `sop.parameters` and `sop.steps`.
- For `sop`, use `sop.sopType` for filtering.
- Built-in and custom recipe/SOP type keys are stored as lowercase stable
  strings.
- Unused sections are stored as empty arrays.
- `amount` is a double.
- Render amounts as integers when possible.

#### 7.7 Favorites

```jsonc
{
  "userId": "userId",
  "shopId": "main",
  "itemIds": ["itemId1", "itemId2"],
  "updatedAt": "<ISO timestamp>"
}
```

#### 7.8 App config

```jsonc
{
  "shopId": "main",
  "schemaVersion": 1,
  "defaultThemeMode": "dark",
  "primaryColor": "#8B0000",
  "backgroundColor": "#0A0A0A",
  "surfaceColor": "#141414",
  "languages": ["English", "Myanmar"],
  "recipeTypes": ["drink", "food", "base", "topping", "sauce", "other"],
  "sopTypes": ["opening", "closing", "cleaning", "prep", "maintenance", "inventory", "safety", "training", "other"]
}
```

---
