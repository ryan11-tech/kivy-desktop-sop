# ZinmeApp - Flutter Client Architecture

> **For:** how the Flutter app is built today and every backend endpoint it calls
> **Status:** current
> **Last checked:** against `37b1d82` on 2026-12-01

Companion to [PRD-flutter.md](PRD-flutter.md). The layer rules and folder tree are in
[AGENTS.md](AGENTS.md#4-architecture); this file does not repeat them. Older sections (the removed
scheduling feature and the planned Firebase design) are in
[docs/archive/2026-06-28-kivy-and-firebase-era.md](docs/archive/2026-06-28-kivy-and-firebase-era.md).

---

## 1. System overview

```mermaid
flowchart LR
    subgraph App["Flutter app (shop devices)"]
        UI["Screens - lib/features"]
        State["Provider / ChangeNotifier controllers"]
        Repo["Repositories"]
        Client["StaffApiClient (Dio + cookie jar)"]
    end

    subgraph Backend["Zin Mae API (zin_mae repo)"]
        Auth["Better Auth session"]
        Staff["/api/staff/*"]
        Portal["/api/portal/*"]
        DB["PostgreSQL"]
    end

    UI --> State
    State --> Repo
    Repo --> Client
    Client --> Auth
    Client --> Staff
    Client --> Portal
    Staff --> DB
    Portal --> DB
```

The backend decides every permission. The app only hides things for a cleaner screen.

---

## 2. Client parts

How `lib/main.dart` wires the app:

| Part | Class | What it does |
|------|-------|--------------|
| Cookie store | `CookieStore` (`lib/core/api/cookie_store.dart`) | `PersistCookieJar` in the app documents folder (`path_provider`). Keeps the Better Auth session cookie after a restart. |
| API client | `StaffApiClient` (`lib/core/api/staff_api_client.dart`) | One Dio client. Base URL from `ZINME_API_BASE`. Timeouts 10 s connect, 15 s send/receive. Turns every non-2xx answer into a typed error from `api_exceptions.dart` (`NetworkException`, `UnauthorizedException`, `ClientApiException`, `ServerApiException`). |
| Session | `StaffSessionController` + `SecureSessionStore` (`lib/core/staff/`) | Start-up, login, password change, shop list, active shop. Caches the user and shop list in `flutter_secure_storage`. |
| SOPs / recipes | `FallbackSopRepository(RemoteSopRepository)`, `FallbackRecipeRepository(RemoteRecipeRepository)` | Load published content for the active shop. Fall back to bundled mock data only when `ZINME_USE_MOCK_SOPS` / `ZINME_USE_MOCK_RECIPES` is `true`. |
| Attendance | `RemoteAttendanceRepository`, `AttendanceController`, location service (`lib/core/attendance/`) | Status, clock in/out with location, history. |
| Favorites | `SharedPreferencesFavoritesRepository` (`lib/core/firestore/favorites_repository.dart`) | Favorite item ids per user and shop, on the device only. |
| Preferences | `UserPreferencesController` (`lib/core/preferences/`) | Theme mode, primary colour, font size, language, PIN on/off, in SharedPreferences. |
| PIN | `SecurePinCredentialStore`, `PinLockService` (`lib/core/auth/`) | Salted PIN check value and failed-attempt count per user, in secure storage. |
| Provider tree | `ZinmeApp` (`lib/app.dart`) | Gives all of the above to the screens. Rebuilds `MaterialApp` when preferences change. |

Admin screens (`admin_users`, `item_form`) read `StaffApiClient` from Provider and call the `/portal/*`
methods directly. Staff screens go through repositories and controllers.

---

## 3. Sign-in and session

```mermaid
sequenceDiagram
    autonumber
    participant U as Staff
    participant A as App
    participant API as Zin Mae API

    A->>A: bootstrap() - online check
    alt offline
        A->>U: Offline screen
    end
    U->>A: email + password
    A->>API: POST /staff/login
    API-->>A: session cookie + requiresPasswordChange
    A->>API: GET /staff/me
    alt requiresPasswordChange
        A->>U: Change password screen
        U->>A: one-time password + new password
        A->>API: POST /staff/change-initial-password
    end
    A->>API: GET /staff/me/shops
    alt no shops
        A->>U: No shop assigned screen
    else more than one shop and none saved
        A->>U: Shop selection
    end
    A->>U: PIN gate, then the home shell
```

- There is no self sign-up. Admins create accounts (section 4, `/portal/staff`) and give a one-time
  password.
- The screen shown at each step comes from `StaffSessionStatus`
  (`lib/core/staff/staff_session_state.dart`) and `StaffAuthRouter`
  (`lib/features/staff_auth/staff_auth_router.dart`).
- Sign out clears the cookie jar and the secure session store on the device. It does not call the
  server (see [docs/OPEN-ITEMS.md](docs/OPEN-ITEMS.md)).
- The signed-in user is an admin when `accountRole == 'admin'` (`lib/core/staff/staff_user.dart:67`).

---

## 4. Endpoints the app calls

All paths are relative to `ZINME_API_BASE` (default `https://zinmeteahouse.com/api`). Line numbers are
in `lib/core/api/staff_api_client.dart` at `37b1d82`.

Staff endpoints:

| Method | Path | `StaffApiClient` method | Line |
|--------|------|-------------------------|------|
| POST | `/staff/login` | `login` | 66 |
| POST | `/staff/change-initial-password` | `changeInitialPassword` | 88 |
| GET | `/staff/me` | `me` | 98 |
| GET | `/staff/me/shops` | `myShops` | 105 |
| GET | `/staff/profile` | `getStaffProfile` | 118 |
| PATCH | `/staff/profile` | `updateStaffProfile` | 127 |
| GET | `/staff/shops/:shopId/sops` | `listShopSops` | 140 |
| GET | `/staff/shops/:shopId/recipes` | `listShopRecipes` | 156 |
| GET | `/staff/attendance/status?shopId=` | `getAttendanceStatus` | 170 |
| POST | `/staff/attendance/clock-in` | `clockInAttendance` | 187 |
| POST | `/staff/attendance/clock-out` | `clockOutAttendance` | 210 |
| GET | `/staff/attendance/my?from=&to=` | `listMyAttendance` | 230 |

Admin (portal) endpoints:

| Method | Path | `StaffApiClient` method | Line |
|--------|------|-------------------------|------|
| GET | `/portal/shops` | `listPortalShops` | 250 |
| GET | `/portal/staff` | `listPortalStaffAccounts` | 261 |
| POST | `/portal/staff` | `createPortalStaffAccount` | 276 |
| PATCH | `/portal/staff/:staffProfileId` | `updatePortalStaffAccount` | 289 |
| POST | `/portal/staff/:staffProfileId/one-time-password` | `issuePortalStaffOneTimePassword` | 303 |
| DELETE | `/portal/staff/:staffProfileId` | `deletePortalStaffAccount` | 311 |
| GET | `/portal/sops/categories`, `/portal/recipes/categories` | `listPortalCategories` | 320 |
| POST | `/portal/sops/categories`, `/portal/recipes/categories` | `createPortalCategory` | 342 |
| GET | `/portal/sops`, `/portal/recipes` | `listPortalContent` | 364 |
| GET | `/portal/sops/:id`, `/portal/recipes/:id` | `getPortalContent` | 384 |
| POST | `/portal/sops`, `/portal/recipes` | `createPortalContent` | 399 |
| PATCH | `/portal/sops/:id`, `/portal/recipes/:id` | `updatePortalContent` | 417 |
| DELETE | `/portal/sops/:id`, `/portal/recipes/:id` | `archivePortalContent` | 446 |
| POST | `/portal/sops/:id/publish` and `/unpublish` (same for `/portal/recipes/:id`) | `publishPortalContent`, `unpublishPortalContent` | 460 |

Notes:

- Staff content lists return only published items. Each item has its stable `publicId` under the `id`
  key, which becomes `ContentItem.id`. The app reads `contentType` to tell recipe from SOP.
- Clock in / clock out send `shopId` and, when captured, latitude, longitude, accuracy (metres) and the
  capture time. The backend checks the location against the shop and decides the session times.
- Creating a staff account returns a one-time password once. The app shows it in one dialog and never
  stores it. Issuing a new one signs that person out on every device. Suspending needs a reason of 5 to
  500 characters (`lib/core/api/admin_api_models.dart:169`). An admin's own account has no
  Active / Suspended switch.
- The app calls no `/staff/scheduling/*` routes; scheduling was removed in change-set 002.

---

## 5. PIN unlock

```mermaid
sequenceDiagram
    autonumber
    participant U as Staff
    participant A as App
    participant S as Secure storage

    A->>A: Lock on start, on manual Lock, after 30 s in background, or after 15 min idle
    U->>A: Enter 4-digit PIN
    A->>S: Compare salted SHA-256 of the PIN for this user
    alt match
        A->>U: Unlock
    else 5 wrong PINs
        A->>A: Sign out and reset the count
        A->>U: Login screen
    end
```

- Code: `_AppGate` in `lib/app.dart`, `PinLockService` and `SecurePinCredentialStore` in
  `lib/core/auth/`.
- The PIN is per user and per device. The default is `2222` until the user changes it in Settings.
  The PIN is always 4 digits.
- The PIN only unlocks the screen. It is not a server credential and cannot renew a session.
- The PIN lock can be turned off in Settings (`pinEnabled`).
- `PrivacyScreenGuard` (`lib/core/security/privacy_screen_guard.dart`) covers the app content when the
  app is not in front or the screen is being captured.

---

## 6. Data kept on the device

| Data | Where |
|------|-------|
| Session cookie | cookie jar files in the app documents folder |
| Signed-in user, shop list, active shop | `flutter_secure_storage` (`SecureSessionStore`) |
| PIN check value, failed attempts | `flutter_secure_storage` (`SecurePinCredentialStore`) |
| Favorites | SharedPreferences, per user and shop |
| Settings (theme mode, colour, font size, language, PIN on/off) | SharedPreferences |

There is no local database and no offline copy of shop content.

---

## 7. Connectivity

There is no offline mode.

```mermaid
flowchart LR
    App["App start / refresh"] --> Probe["ConnectivityProbe (connectivity_plus)"]
    Probe --> Online["Online - normal API calls"]
    Probe --> Offline["Offline - offline screen"]
```

When offline:

- sign-in and session refresh are blocked;
- writes are blocked;
- the app shows an offline screen or a clear error;
- the app never claims cached content is current.
