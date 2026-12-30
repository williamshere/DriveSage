# DriveSage — Storage Health & Cleanup Studio

Local-first Windows desktop app. Real drive data via PowerShell/WMI.
Drive, SMART, and scanner reads are read-only; cleanup deletion is the
one exception and is described under "Cleanup deletion" below.
Nothing leaves the machine: no accounts, no telemetry, no network calls.

## Run it (pick one)

### A. Desktop app (full features) — recommended

Double-click:

```text
DriveSage.lnk
```

or run:

```powershell
cd "<project-folder>"
.\src-tauri\target\release\drivesage.exe
```

Optional installers (same app, system-wide install):

```text
src-tauri\target\release\bundle\nsis\DriveSage_0.1.0_x64-setup.exe
src-tauri\target\release\bundle\msi\DriveSage_0.1.0_x64_en-US.msi
```

Only the desktop app can read real drives, SMART data, and scan the disk.
Run as Administrator for SMART temperature/wear readings —
without it those fields show "unavailable" (by design, never a crash).

### B. Browser preview (UI only, demo data)

```powershell
cd "<project-folder>"
npm run dev
```

Then open <http://localhost:1420>. Drive scanning and cleanup preview
need the desktop app; the browser shows clearly labelled demo data.

## Rebuild after changing code

```powershell
npm test                              # frontend tests (node --test)
npm run build                         # frontend bundle -> dist/
cargo test --manifest-path src-tauri\Cargo.toml   # Rust tests
cargo tauri build                     # full desktop .exe + installers
```

## Notes

- `DriveSage.exe` in this folder is a leftover 46 KB stub — ignore it.
  The real app is `src-tauri\target\release\drivesage.exe`
  (launched via `DriveSage.lnk`).
- Cleanup: see "Cleanup deletion" below. The Cleanup screen itself only
  builds a read-only preview, but the desktop backend also registers a
  deletion command, so this app is not accurately described as
  "never deletes."

## Cleanup deletion

What the code does today (verified against `src-tauri/src/main.rs`,
`src/lib/tauri.js`, `src/pages/Cleanup.jsx`, and `src/App.jsx`):

- **The UI does not expose deletion.** The Cleanup screen only measures
  and lists files ("Build preview"); no screen or button calls the
  deletion command. The frontend helper `executeCleanup()` in
  `src/lib/tauri.js` exists but nothing in the UI invokes it.
- **The backend can delete.** The Tauri command `execute_cleanup_command`
  is registered in the app's invoke handler. If it is called with
  `confirmed: true`, it deletes each file it is given, subject to the
  allow-list below. Without `confirmed: true` it refuses. (Note:
  `executeCleanup()` hardcodes `confirmed: true`, so that flag is a
  caller-side gate, not a user confirmation prompt by itself.)
- **Allow-list.** Each file must be tagged with one of five categories,
  and its path must pass a case-insensitive textual prefix check against that
  category's root; paths are not canonicalized before deletion, so `..` and
  reparse points are not safely contained by this check (unknown categories
  are rejected):
  - `winTemp` — under `%WINDIR%\Temp`
  - `userTemp` — under `%TEMP%`
  - `recycleBin` — any path containing a `\$Recycle.Bin\` component
  - `thumbCache` — under `%LOCALAPPDATA%\Microsoft\Windows\Explorer`
    (the preview only lists `thumbcache*.db` files there, but the
    deletion allow-list covers the whole folder)
  - `deliveryOpt` — under
    `%WINDIR%\ServiceProfiles\NetworkService\AppData\Local\DeliveryOptimization`
  Files outside their category root are not deleted; they are reported
  back as failures and processing continues with the rest.
- **Recycle Bin vs permanent.** The caller picks the mode; the default
  when no mode is passed is `recycle`.
  - `recycle` sends each file to the Recycle Bin
    (`Microsoft.VisualBasic.FileIO.FileSystem.DeleteFile` with
    `SendToRecycleBin`), so it can be restored from there.
  - `permanent` deletes immediately and irreversibly
    (`Remove-Item -Force`); those files do not go to the Recycle Bin.
  Any other mode value is rejected.
- **Record keeping.** Executions that reach the persistence step write a row to the local
  `cleanup_actions` table with the timestamp, mode, deleted count, total bytes,
  the deleted files, and any failures. A missing or non-string `path` aborts
  processing before that row is written.

Until deletion is wired into the UI with an explicit confirmation step,
treat the preview as the supported way to see what could be reclaimed,
and use Windows Disk Cleanup / Storage Sense to actually reclaim space.

## License

Copyright (c) 2026 Erik Williams. All rights reserved. Proprietary — see [LICENSE](LICENSE) for details.

## Code signing policy

Free code signing provided by [SignPath.io](https://signpath.io/), certificate by [SignPath Foundation](https://signpath.org/).

- Committers and reviewers: [@williamshere](https://github.com/williamshere)
- Approvers: [@williamshere](https://github.com/williamshere)

This program will not transfer any information to other networked systems unless specifically requested by the user or the person installing or operating it.
