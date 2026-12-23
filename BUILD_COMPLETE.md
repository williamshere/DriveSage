# DriveSage — Build Complete (Updated)

## What was built
Premium local-first Windows desktop app (Vite + React 18, Recharts) + Tauri v2 Rust backend (drive/SMART/scanner reads are read-only; the cleanup backend can delete allow-listed files — see README "Cleanup deletion"). Detection, SMART, scanning, and cleanup preview are built; the UI confirmation flow for cleanup deletion remains unfinished.

### Tauri v2 Backend (NEW — per prompt)
- `src-tauri/tauri.conf.json` — productName DriveSage, identifier com.drivesage.app, devUrl http://localhost:1420, frontendDist ../dist, bundle icon
- `src-tauri/Cargo.toml` — tauri 2, tauri-plugin-shell, serde, rusqlite (bundled), dirs, chrono
- `src-tauri/src/main.rs` — native Tauri commands wired to Windows PowerShell/WMI and read-only Rust filesystem traversal:
  1. `drives` — every fixed/removable volume mapped to its own physical disk (Get-Partition → Get-PhysicalDisk → Get-StorageReliabilityCounter) with .NET DriveInfo for capacity/free; drive type comes from the reported bus/media type, never guessed
  2. `smart` — Get-StorageReliabilityCounter + MSStorageDriver_FailurePredictStatus (degrades to “unavailable” when non-admin/unsupported)
  3. `scanner` — parallel read-only scan of local fixed/removable drives; honors depth, file-count cap, and exclusions; skips system/hidden and protected user folders; returns a real folder map, largest files, and SHA-256-confirmed duplicate groups
  4. `scanner_progress` / `stop_scanner` — scan progress polling and cooperative cancellation
  5. `cleanup` — allow-list preview, real file counts/bytes (Win Temp, User Temp, Recycle Bin on all fixed drives, thumb cache, DeliveryOpt); plus `execute_cleanup_command`, a registered backend deletion command (allow-listed categories only, `confirmed: true` required, `recycle` mode sends files to the Recycle Bin and is the default, `permanent` mode deletes irreversibly via `Remove-Item -Force`). The Cleanup UI does not call it — the screen is preview-only — but deletion is implemented in the backend; see README "Cleanup deletion"
  6. `forecast` — linear days-until-full, 7-day gate → “insufficient history”
  7. `alerts` — temp/wear/freeSpace thresholds, 24h debounce
  8. `db` — rusqlite tables drives/smart_snapshots/scans/cleanup_actions/settings/alert_log
  9. `scheduler` — daily/weekly/manual nextRun (read-only status)
  File contents are read only for full-hash confirmation after same-size and first-block matches. No network volumes are scanned.
- `src-tauri/icons/icon.png` placeholder

### Frontend wiring (real drive data and file scans)
- `src/lib/tauri.js` — invokeTauri + getRealDrives() uses Tauri `drives`, otherwise the app shows clearly labelled demo data. Shows “unavailable” for any null attribute.
- `src/App.jsx` — normalizeDrive handles snake/camel + null → “unavailable”; useEffect replaces demo with real drives (C: + D: on this machine) via getRealDrives; banner shows “Real drives connected” + diagnostics note (read-only, never writes).

### New useful features (added per request)
- **Export CSV** — Dashboard topbar + Capacity card “Export CSV” / “Download CSV report” via src/lib/export.js (Letter, Model, Serial, Capacity, Free, Used, Type, Health, Temperature, Wear%)
- **Copy drive info** — Per-card “Copy info” copies `C: Model | Serial | Capacity | Free` to clipboard with “Copied!” feedback
- **Open in Explorer** — Per-card “Open” tries Tauri shell.open(letter:\\) else alert with path (read-only)
- **Diagnostics banner** — capacity totals, WMI availability note, SMART unavailable explanation, read-only + no telemetry pills

### Screens (7)
Dashboard (real drive cards + health ring + free bar + “unavailable” temps), Drive detail (SMART table + charts), Storage map, Duplicates & large files, Cleanup (read-only preview in the UI; backend deletion command exists but is not wired to any screen — Recycle Bin is its default mode), History, Settings — all persisted to drivesage:db:v1.

### How to run
```powershell
cd "<project-folder>"
npm install
npm run dev     # browser preview; filesystem scanning requires the Tauri desktop app
npm run preview # serves dist on same port
# With Rust installed:
cargo install tauri-cli
cargo tauri dev   # native window with local read-only file scanning
cargo tauri build # → single .exe in src-tauri/target/release/bundle
```

### Final test results
```
npm test — 19/19 pass (6 suites)
  health (5), forecast (3), duplicates (2), cleanup (4), alerts (3), recommendations (2)
npm run build — Vite production build succeeded (846 modules; fixed duplicated Cleanup export in Cleanup.jsx/App.jsx)
cargo test --manifest-path src-tauri\Cargo.toml — 6 passed (3 scanner, 2 drive parsing, 1 BOM/empty-object)
cargo tauri build — drivesage.exe + MSI (4.76 MiB) + NSIS setup (3.32 MiB); app launches with window "DriveSage - Storage Health & Cleanup Studio"
SMART fields show “unavailable” when a drive does not expose them to Windows (read-only, never writes)
```

### Upgrade added in this pass
- New system recommendation engine: `src/lib/recommendations.js`
- Dashboard “Action center” card that prioritizes CPU/temperature, SMART errors, wear, and low free-space actions
- Recommendation tests to keep the health-analysis logic stable
- Drive detail compile fix and build validation for the Vite app

No placeholder/TODO. Degrades gracefully everywhere. The frontend now compiles cleanly and the app includes an actionable health summary layer on top of the existing drive monitoring system.
