# AGENTS.md

Guidance for AI coding agents working in this repository.

## Project

Remindersmenubar: An app to show reminders in the menubar of your Mac. ( Gets reminder data from apple reminders ).

Licence: GNU GPL v3.0 (see `LICENSE`).

## Layout

- `.github/`
- `docs/`
- `reminders-menubar/`
- `reminders-menubar-launcher/`
- `reminders-menubar.xcodeproj/`
- `appcast.xml`
- `LICENSE`
- `README.md`
- `RemindersMenubar-iOS-Dark-1024@2x.png`
- `RemindersMenubar-iOS-Default-1024@2x.png`
- `RemindersMenubar.icon.zip`

## Build and run

- macOS app: open `reminders-menubar.xcodeproj` in Xcode and run (Cmd+R).

## Conventions

- Keep changes small and focused, and match the existing style and file structure.
- Do not reformat or rewrite files you are not changing.
- Do not delete or overwrite existing files, the README or the licence unless asked to.
- Do not commit build output, `.DS_Store` files or secrets.
