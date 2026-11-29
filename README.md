# DriveSage — Storage Health & Cleanup Studio

Local-first Windows desktop app. Real drive data via PowerShell/WMI (read-only).
Nothing leaves the machine: no accounts, no telemetry, no network calls.

## Run it (pick one)

### A. Desktop app (full features) — recommended

Double-click:

```text
DriveSage.lnk
```

or run:

```powershell
cd C:\Users\willi\Documents\Projects\DriveSage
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
cd C:\Users\willi\Documents\Projects\DriveSage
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
- Cleanup is preview-only in this build: it measures and lists files,
  never deletes. Reclaim space with Windows Disk Cleanup / Storage Sense.
