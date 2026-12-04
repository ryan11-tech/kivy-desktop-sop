# ZinmeAPP - Flutter + Backend API PRD

> **For:** what the Flutter staff app should do (product behaviour, roles, screens)
> **Status:** current
> **Last checked:** against `37b1d82` on 2026-12-01

A mobile-first Flutter app that uses the Zin Mae backend API for a tea /
milk-tea shop. Staff use it during shop operations to prepare drinks, foods,
bases, and other items from recipes, to follow opening, closing, and
operational SOPs, and to clock in and out. Admins create staff accounts and
maintain the content catalog.

This PRD is the source of truth for product behaviour. It does not depend on
the old Kivy codebase or JSON schema. How the app is built and which endpoints
it calls is in [ARCHITECTURE-flutter.md](ARCHITECTURE-flutter.md). Things still
open are in [docs/OPEN-ITEMS.md](docs/OPEN-ITEMS.md).

Implementation status: the app uses the Zin Mae backend API through Dio cookies
and Provider/ChangeNotifier controllers. Staff sign-in, shop selection, catalog
browsing, attendance, staff profile, local settings, local favorites, and local
PIN unlock work. Admin user access (feature 011) and basic recipe/SOP
management use the backend portal APIs. Image upload, recipe variant editing,
and category rename/reorder/delete are not in the app yet.

---

## 1. Goals

- Build a new Flutter app for Android and iOS, optimized for phone-sized and
  tablet portrait use.
- Store all app data in the Zin Mae backend: API auth, PostgreSQL data, and
  backend-managed media storage.
- Staff accounts are created by admins. There is no self sign-up. A new account
  gets a one-time password that must be changed at first sign-in.
- Let staff clock in and out for their shop, with the phone's location.
- Let each active user set their own personal app PIN for quick unlock on the
  same device.
- Keep favorites per user.
- Support draft/published content so admins can prepare changes before staff
  see them.
- Provide two main content types:
  - `recipe`: saved preparation instructions for drinks, foods, and other
    shop items.
  - `sop`: operational procedures such as opening, closing, cleaning, or
    end-of-day tasks.
- Let admins create and maintain categories, recipes, SOPs, images, and user
  access.
- Keep the current color identity while allowing a fully redesigned modern UI.

## 2. Non-goals

- No migration from the current Kivy JSON files. v1 starts from scratch.
- No SQLite or local database.
- No shared shop-wide staff PIN.
- No guest or anonymous mode.
- No offline mode in v1. If there is no connection, show a no-connection state.
- No POS integration, order tracking, sales analytics, printing, or PDF export.
- No web build in v1.
- No shift booking or scheduling in the app (removed in change-set 002).

Staff linked to more than one shop pick the active shop after sign-in. Staff
with one shop skip that step.

---

## 3. Visual direction

The Flutter UI does not need to copy the current Kivy screens. It should feel
modern, clean, fast, and easy to use during a real shop shift.

### 3.1 Color identity

Use the current app colors as the base palette:

| Token | Color | Source |
|-------|-------|--------|
| Primary | `#8B0000` | current active theme primary |
| Background | `#0A0A0A` | current active theme background |
| Surface / card | `#141414` | current active theme card |
| Default gold accent | `#C9A84C` | existing theme preset |
| Amber accent | `#E8A020` | existing theme preset |
| Silver accent | `#A8A8B0` | existing theme preset |
| Success | `#22B55A` | existing green preset |
| Info | `#2278E8` | existing blue preset |
| Hot marker | `#E65926` | current hot color approximation |
| Cold marker | `#3399F2` | current cold color approximation |
| Favorite | `#F2C733` | current favorite color approximation |

Dark mode is the default. Light mode may be supported, but the primary visual
identity is dark red + black + dark surfaces.

### 3.2 UX principles

- First screen after access should be the usable app, not a marketing page.
- Design for repeated use by busy staff: clear hierarchy, large tap targets,
  fast search, minimal typing, and no decorative clutter.
- Use Material 3 conventions where they fit.
- Use modern cards, bottom navigation, tabs, sheets, dialogs, and compact
  admin controls.
- Use icons for frequent actions: favorite, edit, delete, search, lock, add,
  image upload, and theme.
- The content view must make quantities and steps easy to scan.
- Admin controls must be visible only to admins.

---

## 4. Users, access, and roles

### 4.1 Roles

Each account has an **account role** (`accountRole`):

| Account role | Capabilities |
|--------------|--------------|
| `admin` | Everything staff can do, plus manage staff accounts (section 4.4) and basic SOP/recipe content and categories. Admin accounts have no shop list. |
| `staff` | Sign in, pick the active shop, read published content of that shop, search, scale recipe amounts, favorites, clock in/out, own profile, own local PIN. |

A `staff` account is linked to one or more shops, with a **shop role** for each:
`store_manager`, `assistant_manager`, `cashier`, `kitchen_staff`, `bar_staff`,
`content_editor` (`lib/core/api/admin_api_models.dart:3`). The backend decides
what each shop role may do.

An account is `active` or `suspended`. A suspended account cannot use the app.

There is no guest role and no self sign-up. Every user must sign in first.
(The old email-registration and bootstrap-admin plan is in
[docs/archive/2026-06-28-kivy-and-firebase-era.md](docs/archive/2026-06-28-kivy-and-firebase-era.md).)

### 4.2 Sign-in

- Staff sign in with email and password (`POST /staff/login`).
- If the backend says the password must change (`requiresPasswordChange`), the
  app shows the change-password screen before anything else. The user types
  the one-time password and a new one (`POST /staff/change-initial-password`).
- Then the app loads the user's shops. No shop: a "No shop assigned" screen
  with a "contact an administrator" message. More than one shop and none saved:
  a shop selection screen. One shop: straight to the app.
- The session cookie is kept on the device, so the user stays signed in after
  restarting the app.

### 4.3 First admin

The app cannot create the first admin. That is done on the backend side. How
production should do it is an open question in
[docs/OPEN-ITEMS.md](docs/OPEN-ITEMS.md).

### 4.4 Admin user access (feature 011)

Admins open **Settings -> User access**. Since PR #10 (2026-10-24) the screen
follows the `zin_mae` feature 011 account rules:

- List all staff accounts with their shops and roles. Search by email, role, or
  status.
- Create an account: name, email, account role (`staff` or `admin`), and for
  staff the shops with a shop role each. There is no password field: after
  saving, the server makes a **one-time password**. The app shows it once in a
  dialog with a Copy button and never stores it. The user must change it at
  first sign-in.
- Give a new one-time password ("New one-time password" key button). The admin
  confirms first. The server signs that person out on every device.
- Edit an account: name, email, role, shops. Suspend it: a reason of 5 to 500
  characters is required. Make it active again: only the status is sent.
- An admin's own account has no Active / Suspended switch.
- Delete an account, with a confirmation dialog.
- Server error messages are shown as they come.

### 4.5 Personal PIN

Each active user has an app PIN on each device.

PIN behavior:

- The PIN is per user and per device, and is exactly 4 digits.
- The default PIN is `2222`. The app sets it on the first unlock if the user
  has no PIN on the device. The user can change it in Settings (or reset it to
  the default). A per-user PIN issued by the server is planned later.
- It is used for quick unlock when the backend API session is still valid.
- It does not replace backend authentication.
- PIN unlock is not login. It cannot create a backend session, refresh expired
  credentials, or bypass server-side permission checks.
- If the user signs out, clears app data, changes device, or the backend
  session expires, they must sign in again with email/password.
- PIN storage should use secure local storage and never be stored in plaintext.
- Admins cannot see a user's PIN.
- A user can change their PIN, reset it to the default, or turn the PIN lock
  off in Settings.
- Manual Lock immediately returns to the PIN screen if a local PIN exists.
- The app locks when sent to background for more than 30 seconds.
- The app locks after 15 minutes of inactivity by default.
- After 5 failed PIN attempts, the app signs the user out. They must sign in
  again with email/password.
- Biometric unlock is not in v1. It may be added later as an optional shortcut
  after a user has configured a personal PIN.

Recommended dependency: `flutter_secure_storage`.

---

## 5. Domain model

### 5.1 Category

A category groups recipes and SOPs. Examples:

- Black Tea
- Milk Tea
- Opening SOP
- Closing SOP
- Cleaning

Fields:

- name
- icon
- manual order

### 5.2 Content item

The app has two main content item types.

| Type | Meaning | Main use |
|------|---------|----------|
| `recipe` | Preparation content | Drinks, foods, toppings, sauces, bases, and other shop items |
| `sop` | Standard operating procedure | Opening, closing, cleaning, prep, shutdown, maintenance, inventory |

The app uses `recipe` as the stable data enum and "Recipe" as the user-facing
label.

### 5.3 Parameter

A parameter is a quantity row:

```json
{ "name": "Black Tea", "amount": 150.0, "unit": "ml" }
```

Rules:

- `name` is required.
- `amount` is a number.
- `unit` is a short string such as `ml`, `g`, `pcs`, `spoon`, or `min`.
- For recipes, amounts are stored as the per-1-serving value.
- Recipe scaling is a view concern. The backend never stores scaled amounts.

### 5.4 Recipe

A recipe is saved preparation content for anything the shop makes or prepares.
Recipes are not limited to drinks.

Built-in recipe types:

- `drink`
- `food`
- `base`
- `topping`
- `sauce`
- `other`

Admins can add more recipe types later. Store recipe types as stable lowercase
keys so future custom types do not require a schema migration.

Requirements:

- A recipe has a required `recipeType`.
- A recipe may have base-level parameters and steps.
- A recipe may also have one or more named variants.
- Drink recipes default to two variants: `hot` and `cold`.
- Hot and Cold drink variants can have different parameters and different
  steps.
- Food and other recipes may use only base parameters/steps, or may define
  variants if needed.
- Each recipe must contain at least one parameter or one step across its base
  content or variants.
- Recipe quantities support a live servings multiplier from `x1` to `x99`.
- The multiplier applies to the visible recipe parameters for the selected
  base content or variant.

Recipe variant shape:

```jsonc
{
  "key": "hot",
  "name": "Hot",
  "parameters": [
    { "name": "Tea Base", "amount": 150, "unit": "ml" },
    { "name": "Milk", "amount": 40, "unit": "ml" }
  ],
  "steps": [
    "Warm the cup.",
    "Add tea base and milk.",
    "Stir until even."
  ]
}
```

Recipe shape:

```jsonc
{
  "contentType": "recipe",
  "status": "published",
  "name": "Classic Milk Tea",
  "categoryId": "milk_tea",
  "imageUrl": "https://...",
  "imagePath": "shops/main/items/abc.jpg",
  "notes": "",
  "recipe": {
    "recipeType": "drink",
    "parameters": [],
    "steps": [],
    "variants": [
      {
        "key": "hot",
        "name": "Hot",
        "parameters": [
          { "name": "Tea Base", "amount": 150, "unit": "ml" },
          { "name": "Milk", "amount": 40, "unit": "ml" }
        ],
        "steps": [
          "Warm the cup.",
          "Add tea base and milk.",
          "Stir until even."
        ]
      },
      {
        "key": "cold",
        "name": "Cold",
        "parameters": [
          { "name": "Tea Base", "amount": 180, "unit": "ml" },
          { "name": "Milk", "amount": 35, "unit": "ml" },
          { "name": "Ice", "amount": 1, "unit": "cup" }
        ],
        "steps": [
          "Fill shaker with ice.",
          "Add tea base and milk.",
          "Shake and serve."
        ]
      }
    ]
  }
}
```

### 5.5 SOP

An SOP is an operational procedure, not a drink variant.

Examples:

- Opening shop
- Closing shop
- Prepare black tea base
- Clean espresso machine
- End-of-day fridge check

Requirements:

- An SOP has a required `sopType` for filtering and grouping.
- An SOP has one parameter list.
- An SOP has one ordered step list.
- SOP parameters are fixed values by default.
- The servings multiplier does not apply to SOPs in v1.
- Each SOP must contain at least one parameter or one step.

Built-in SOP types:

- `opening`
- `closing`
- `cleaning`
- `prep`
- `maintenance`
- `inventory`
- `safety`
- `training`
- `other`

Admins can add more SOP types later. Store SOP types as stable lowercase keys
so future custom types do not require a schema migration.

SOP shape:

```jsonc
{
  "contentType": "sop",
  "status": "published",
  "name": "Closing SOP",
  "categoryId": "closing",
  "imageUrl": "",
  "imagePath": "",
  "notes": "",
  "sop": {
    "sopType": "closing",
    "parameters": [
      { "name": "Sanitizer", "amount": 20, "unit": "ml" },
      { "name": "Checklist Time", "amount": 10, "unit": "min" }
    ],
    "steps": [
      "Turn off non-essential machines.",
      "Clean counters and prep area.",
      "Check fridge temperature.",
      "Lock the front door."
    ]
  }
}
```

---

## 6. Functional requirements

### 6.1 Auth and access

- App opens to a splash screen while it checks the saved session.
- If not signed in, show the staff login screen (email + password). There is
  no register screen.
- If the backend asks for a password change, show the change-password screen
  first (section 4.2).
- Then the shop step: "No shop assigned" screen, shop selection, or straight on
  (section 4.2).
- If offline at start, show the offline screen.
- Then the PIN gate (section 4.5), then the main app.
- Drawer or settings must include Lock and Sign out.
- Sign out clears the session on the device and returns to login.

### 6.2 Blocked screens

- **No shop assigned:** the account is active but has no shop. Tell the user to
  contact an administrator. No shop content is loaded.
- **Offline:** no connection. No shop content is shown as current.

(The older "no access / pending" screen belongs to the archived registration
plan and is not used by the app.)

### 6.3 Home

Home is optimized for staff use.

Required UI:

- Top app bar with drawer/menu, title, search, and lock.
- Attendance card for the active shop (section 6.13).
- Segmented control for SOPs and Recipes.
- Bottom navigation: Home, Favorites, Settings.
- Search by content name, category name, and parameter name.
- Category sections or filter chips.
- Recent or frequently used content can be added later, but is not required
  for v1.
- Admin-only add button.

### 6.4 Search

Search is required on screens where users browse lists:

- Home.
- Category.
- Favorites.
- Admin content management.
- Admin user management.

Content search must support:

- content name
- category name
- content type: Recipe or SOP
- recipe type
- SOP type
- parameter name
- step text
- notes

Admin user search must support:

- email
- display name
- role
- status (active / suspended)

For v1, content search can be local in-memory search over the loaded shop
content. Staff search results must include only `published` content.

### 6.5 Category screen

- Shows category name, icon, and item count.
- Lists recipes and SOPs in manual order.
- Staff see only published items.
- Admins can filter by All / Draft / Published.
- Each row/card shows:
  - content type chip: Recipe or SOP
  - status chip for admins: Draft or Published
  - name
  - favorite star
  - short preview
  - optional image thumbnail
  - admin-only edit/delete actions
- Admins can add a new item in the category.

### 6.6 Recipe detail screen

- Shows category breadcrumb and recipe name.
- Shows recipe type.
- Shows image if available.
- If the recipe has variants, shows variant tabs. Drink recipes default to
  Hot/Cold tabs.
- Shows servings stepper from `x1` to `x99`, with reset to `x1`.
- Selected base content or variant shows:
  - parameter table with scaled quantities
  - ordered steps for that base content or variant
- Favorite toggle is available to staff and admins.
- Admin-only edit action.

### 6.7 SOP detail screen

- Shows category breadcrumb and SOP name.
- Shows SOP type.
- Shows image if available.
- Shows parameter table.
- Shows ordered steps.
- No servings multiplier in v1.
- Favorite toggle is available to staff and admins.
- Admin-only edit action.

### 6.8 Content form

Admin-only. One form can create or edit either content type.

Required fields:

- Type selector: Recipe or SOP.
- Name.
- Category.
- Optional image upload.
- Optional notes.
- Status: Draft or Published.

Recipe fields:

- Recipe type.
- Base parameters.
- Base steps.
- Variants. Drink recipes default to Hot and Cold variants.
- Variant parameters.
- Variant steps.

SOP fields:

- SOP type.
- Parameters.
- Steps.

Parameter input options:

- v1 may use structured rows with name/amount/unit fields.
- CSV paste/import can be added as a helper if useful.

Validation:

- Name is required.
- Category is required.
- Recipe type is required.
- Recipe must contain at least one parameter or one step across base content or
  variants.
- Drink recipes must include Hot and Cold variants.
- Each populated recipe variant must contain at least one parameter or one step.
- SOP must contain at least one parameter or one step.
- SOP type is required.
- Amounts must parse as numbers.
- Draft items are visible to admins only.
- Published items are visible to staff and admins.

Form actions:

- Save Draft.
- Publish.
- Cancel.
- Delete.

Today in the app (Settings -> Content management): admins list SOPs or
recipes, create and edit them (name, category, type, status, parameters, steps,
shops), publish, unpublish, and archive. Not built yet: image upload and a
Hot/Iced variant editor (existing variants are kept unchanged on save). See
[docs/OPEN-ITEMS.md](docs/OPEN-ITEMS.md).

### 6.9 Categories CRUD

Admin-only.

- Add category.
- Rename category.
- Change icon.
- Reorder categories.
- Delete category with confirmation.
- Deleting a category permanently deletes the category, its items, and their
  images. This action must use a strong confirmation dialog.

Today the app can only list and create categories. Rename, icon, reorder and
delete are not in the app (open item).

### 6.10 Favorites

- Favorites are per user and per active shop.
- Staff and admins can favorite recipes and SOPs.
- Favorites are stored by authenticated user id.
- Today favorites are saved only on the device (SharedPreferences). They do not
  follow the user to another device. Whether they should is an open item.
- If an item is deleted, it should disappear from favorites.
- Staff favorites show only published items.

### 6.11 Settings

Staff settings:

- Profile (section 6.14) and active shop.
- Theme mode (saved, not applied yet).
- Primary colour (applied).
- Font size (applied).
- Language (saved, not applied yet).
- PIN: on/off, change, reset to default.
- Sign out.

Admin settings:

- Everything staff can do.
- User access (section 4.4).
- Content management (section 6.8).

All settings are saved on the device per user.

### 6.12 Connectivity

v1 does not support offline use.

Requirements:

- Detect no connection.
- Show a clear no-connection screen or blocking banner.
- Do not promise stale cached content is valid.
- Writes require connection.
- Sign-in and session refresh require connection.

Recommended dependency: `connectivity_plus`.

### 6.13 Attendance

Staff clock in and out for the active shop. Built in PRs #3 and #5
(2026-05-31).

- The Home screen shows an attendance card with the current status for the
  active shop (`GET /staff/attendance/status`).
- Clock in / Clock out capture the phone's location with `geolocator`
  (latitude, longitude, accuracy, time) and send it with the shop id.
- The backend checks the location against the shop's place and radius and
  decides the session times. The app shows the backend's answer. If the
  backend rejects the location, or location permission is off, the app shows
  that; it never fakes a success.
- An attendance history screen lists the user's own past sessions with worked
  time (`GET /staff/attendance/my`, optional date range).
- No shift booking, "next shift" banner, or lateness note: those were removed
  with scheduling in change-set 002.

### 6.14 Staff profile

Built in PR #4 (2026-05-31).

- Staff open their profile from Settings (`GET /staff/profile`).
- They can edit the personal fields the backend allows (`PATCH /staff/profile`).
  The new name shows in the app right away.

---

## 7. Backend data model

The old Firestore-era data model was moved to
[docs/archive/2026-06-28-kivy-and-firebase-era.md](docs/archive/2026-06-28-kivy-and-firebase-era.md)
on 2026-12-01. The payloads the app reads today are in
[ARCHITECTURE-flutter.md](ARCHITECTURE-flutter.md).

---

## 8. Authorization requirements

The backend API must enforce access. The client UI is not trusted.

Rules:

- Signed-out users can only use public auth and health endpoints.
- A user who must change their one-time password can do only that first.
- Users without an active shop link cannot read that shop's SOPs, recipes, or
  attendance.
- Active staff can read published SOPs and recipes of their shops, and their own
  profile and attendance.
- Active staff can clock in/out only for their own shops.
- Active admins can manage staff accounts, SOPs, recipes, and categories.
- Suspended users lose access on their next API request.
- API responses must be filtered by role and status before data reaches the
  mobile app.

The app reloads the session and shop list at start, after sign-in, and after a
password change.

---

## 9. Backend API responsibilities

| Area | Purpose |
|------|---------|
| Auth | Staff sign in, first-time password change, current user (`/staff/me`). |
| Shops | The user's shops (`/staff/me/shops`); all shops for admins (`/portal/shops`). |
| Content | Published SOPs and recipes per shop for staff; list/create/edit/publish/archive for admins. |
| Categories | List and create categories for admins. |
| Attendance | Status, clock in/out with location check, own history. |
| Profile | Read and edit the user's own profile. |
| Staff accounts | Admin create, edit, suspend, delete, and one-time passwords (feature 011). |

The full endpoint list is in
[ARCHITECTURE-flutter.md](ARCHITECTURE-flutter.md#4-endpoints-the-app-calls).
Favorites, settings and the PIN stay on the device; there is no server
endpoint for them.

---

## 10. Tech stack

- Flutter stable channel.
- Dart 3.x.
- Backend API:
  - Zin Mae `zin_mae` backend
  - Hono API
  - PostgreSQL
  - Better Auth
  - backend-managed media storage
- HTTP API client: Dio with persisted backend cookies.
- State management: Provider and ChangeNotifier.
- Routing: Material routes plus a main shell for Home/Favorites/Settings.
- Models: hand-written serializers (no code generation).
- Session cookie: `cookie_jar` + `dio_cookie_manager`, saved in the app folder
  (`path_provider`).
- Local device settings and favorites: `shared_preferences`.
- Secure local storage (session data, PIN check value): `flutter_secure_storage`;
  PIN hash with `crypto`.
- Location for attendance: `geolocator`.
- Connectivity state: `connectivity_plus`.
- Lints: `flutter_lints`. Test mocks: `mocktail`.

Scheduling (shift booking, schedule alerts, next-shift banner) was removed from
the app in change-set 002; shift-session choice moved to the web recruitment
flow in `zin_mae`.

Do not migrate to Riverpod or go_router.

---

## 11. Client architecture

The folder tree and layer rules are kept in one place:
[AGENTS.md](AGENTS.md#4-architecture). The client parts and endpoints are in
[ARCHITECTURE-flutter.md](ARCHITECTURE-flutter.md).

---

## 12. Testing requirements

Minimum tests:

- Unit tests for content item serializers.
- Unit tests for recipe and SOP validation.
- Unit tests for amount scaling.
- Unit tests for draft/published visibility rules in repositories.
- Unit tests for search matching.
- Unit tests for the staff session (login, password change, shop selection).
- Unit tests for attendance flow and location handling.
- Unit tests for PIN credential store and preferences.
- Widget tests for recipe detail base/variant behavior.
- Widget tests for recipe type and SOP type filtering.
- Widget tests for SOP detail behavior.
- Widget tests for admin content form validation.
- Widget tests for admin user access (one-time password dialog, suspend
  reason).

Backend authorization tests (who may read or write what) live in the `zin_mae`
repo, not here.

---

## 13. Acceptance criteria for v1

- An admin can create a staff account and see its one-time password once.
- The new staff user signs in with it and must set a new password first.
- A staff user with no shop sees only the "No shop assigned" screen.
- A staff user with more than one shop picks the active shop.
- A staff user with access can sign in and see shop content.
- A staff user can clock in inside the shop radius, clock out, and see the
  session in history.
- A user can change their PIN, reset it to `2222`, or turn the PIN lock off.
- After 5 failed PIN attempts, the user is signed out.
- Favorites are stored per user and shop on the device.
- An admin can create a category.
- An admin can create a draft drink recipe with different Hot and Cold
  parameters and steps.
- An admin can create a food recipe with base parameters and steps.
- An admin can create an other-type recipe or custom recipe type.
- Draft content is visible to admins only.
- Published content is visible to staff.
- A staff user can open a drink recipe, switch Hot/Cold, and scale quantities
  to `x3`.
- A staff user can open a food recipe and scale quantities to `x3`.
- An admin can create an SOP with SOP type, parameters, and steps.
- A staff user can open an SOP and follow its steps.
- Search works on Home, Category, Favorites, admin content management, and
  admin user management screens.
- A user without active permission cannot read categories, items, favorites, or
  images.
- If there is no connection, the app shows a no-connection state.
- The app uses the current dark red / black / dark surface color identity while
  presenting a modern Flutter UI.

---

## 14. Open questions

Moved to [docs/OPEN-ITEMS.md](docs/OPEN-ITEMS.md) on 2026-12-01.
