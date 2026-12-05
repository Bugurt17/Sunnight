# Sunnight

**English** | [Русский](README.ru.md)

An offline-first calendar and task manager for Android, built with Flutter.

> 🚧 **Status:** in active development. Nothing is released yet.

## Features (planned)

- **Calendar** with Day, Week, Month and Year views
- **Task manager** with subtasks, priorities and deadlines
- **Multiple calendars** with quick switching and visibility toggles
- **Countdowns** for events and tasks
- **Class schedule** (including even/odd weeks)
- **Color customization** for events, tasks and calendars
- **App themes**: light, dark and accent color selection
- **Home screen widgets**
- **Advanced notifications**: multiple reminders, actions, full-screen alerts on the lock screen, quiet hours
- **Fully offline**: no account, no internet required
- **Backup**: export/import (JSON, .ics)

## Tech stack

| Area | Tool |
|---|---|
| Framework | Flutter (Dart) |
| Platform | Android only |
| State management | Riverpod |
| Local database | Drift (SQLite) |
| Navigation | go_router |
| CI | GitHub Actions |

## Getting started

Requirements: [Flutter SDK](https://docs.flutter.dev/get-started/install) (stable channel), Android Studio or Android SDK, and a device or emulator.

```bash
git clone https://github.com/Bugurt17/Sunnight.git
cd Sunnight
flutter pub get
flutter run
```

Before committing:

```bash
flutter analyze
flutter test
```

## Roadmap

Development is planned in 2-week sprints, tracked in the repository's **Projects** board and **Milestones**:

| Milestone | Goal | Target |
|---|---|---|
| M1: Foundation | Setup, architecture, database | Dec 2026 |
| M2: Core Calendar | Themes, events, all views, multiple calendars | Feb 2027 |
| M3: Tasks & Customization | Tasks, colors, countdowns | Mar 2027 |
| M4: Schedule & Notifications | Schedule, notifications | Apr 2027 |
| M5: Widgets & Polish | Widgets, search, backup | May 2027 |
| M6: Release 1.0 | Testing and Google Play release | Jun 2027 |

Cloud sync and accounts are possible future additions; the database is designed with that in mind (UUIDs, soft deletion, UTC timestamps).

## Contributing

This is a personal project, but issues and suggestions are welcome. Please use feature branches (`feature/...`, `fix/...`) and open a pull request.

## License

Not chosen yet.
