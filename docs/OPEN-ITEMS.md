# Open items

> **For:** one list of things that are still open in this app or its docs
> **Status:** current
> **Last checked:** against `37b1d82` on 2026-12-01

Who: **owner** = a product or repo decision; **dev** = code work. A line like `CLAUDE.md:55 @37b1d82` points
at that file as it was at commit `37b1d82` (before the docs tidy moved or rewrote the text). When an item is
done, delete its row and say where it was fixed in the commit message.

| Item | Date | Source | Who |
|------|------|--------|-----|
| Settings saves theme mode (dark/light) and language, but the app does not use them yet. Primary colour and font size do apply (since PR #2). Wiring the rest needs screens to use `Theme` instead of `AppColors.*`, plus `flutter_localizations` for language. | 2026-05-30 | `CLAUDE.md:55 @37b1d82`; `lib/features/settings/settings_screen.dart:563`; `lib/app.dart:75` | dev |
| PIN is 4 digits with the shared default `2222`, kept per user on each device. A per-user PIN issued by the server is still to come. | 2026-05-30 | `lib/core/auth/pin_lock_service.dart:10` | owner + dev |
| Should Google sign-in be added, or is email + password enough? | 2026-05-04 | `PRD-flutter.md:1039 @37b1d82`; `ARCHITECTURE-flutter.md:396 @37b1d82` | owner |
| Should SOPs ever support a servings multiplier, or are SOP amounts always fixed? | 2026-05-04 | `PRD-flutter.md:1040 @37b1d82` | owner |
| How does production create the first admin, now that the temporary bootstrap endpoint is gone? (The old idea of keeping a bootstrap admin email in Cloud Function config is Firebase-era and no longer applies.) | 2026-05-30 | `PRD-flutter.md:1041 @37b1d82`; `ARCHITECTURE-flutter.md:397 @37b1d82` | owner |
| The old Kivy Python app is still tracked at the repo root: `main.py`, `screens/`, `services/`, `lang.py`, `theme.py`, `utils.py`, `fix_icons.py`, `data/` (a frozen copy also lives in `legacy/kivy_desktop_sop/`). Keep, move into `legacy/`, or delete? Code not touched by the docs tidy. | 2026-12-01 | `git ls-files` @37b1d82 | owner |
| `specs/000-baseline/spec.md` is stale: it lists `schedule` (removed in PR #8, 2026-06-29) and `search` (no such folder in `lib/features/`) as feature folders. The spec is frozen, so it is listed here and not edited. | 2026-06-29 | `specs/000-baseline/spec.md:24` | owner |
| Favorites are saved only on the device (per user and shop, in SharedPreferences). The PRD said favorites follow the user across devices through the backend. Decide if that is still wanted. | 2026-12-01 | `lib/main.dart:45`; `lib/core/firestore/favorites_repository.dart:25`; `PRD-flutter.md` §6.10 | owner |
| The content form cannot edit recipe Hot/Iced variants yet; it keeps the existing ones unchanged when saving. | 2026-05-30 | `lib/features/item_form/content_form_screen.dart:716` | dev |
| Admin content in the app has no image upload and no category rename, reorder or delete (only list and create). Decide if the app needs these or if the web portal is enough. | 2026-12-01 | `lib/core/api/staff_api_client.dart:315`; `PRD-flutter.md` §6.8, §6.9 | owner |
| Sign out only clears the cookie and session on the device. The app does not call a server sign-out, so the server session stays valid until it ends. Check if `zin_mae` has a staff sign-out route to call. | 2026-12-01 | `lib/core/staff/staff_session_controller.dart:99` | dev |
| Firebase-era code that the app no longer uses: `lib/features/auth/auth_gate.dart`, `lib/features/no_access/no_access_screen.dart` (only its test uses it), `lib/core/auth/auth_controller.dart`, `lib/core/auth/access_controller.dart`, `lib/core/firestore/member_repository.dart`. The folder name `lib/core/firestore/` is also misleading (no Firebase in `pubspec.yaml`). Remove or rename? Code not touched. | 2026-12-01 | imports checked with grep @37b1d82 | owner + dev |
| Mock SOP has id `closing_checklist` but is the opening checklist. Do not copy this into seed data. | 2026-05-22 | `lib/core/firestore/mock_catalog_repository.dart:92`; `docs/archive/2026-05-26-sop-structure.md:148` | dev |
| The constitution still points at `docs/CODE_CONVENTIONS.md`, `docs/AI_CODING_RULES.md` and `docs/FIREBASE_SETUP.md`. These now point to `AGENTS.md` / are history. Amend the constitution (with a version bump) when it is next opened. | 2026-12-01 | `.specify/memory/constitution.md:68`, `:88` | owner |
| The Spec Kit agent-context tool writes its managed section into `CLAUDE.md`, which is now only a pointer. Point it at `AGENTS.md` instead? | 2026-12-01 | `.specify/extensions/agent-context/agent-context-config.yml:1` | owner |
| `legacy/kivy_desktop_sop/.claude/settings.local.json` is tracked in git. Local settings files are usually not committed. Untrack it? | 2026-12-01 | `git ls-files legacy` @37b1d82 | owner |
| The app's `MaterialApp` title is `Kitchen Guide`, while the login screen uses the ZINMÉ brand (PR #9). Pick one name. | 2026-12-01 | `lib/app.dart:85` | owner |
