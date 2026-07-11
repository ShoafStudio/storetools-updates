# Store Tools — Releases

Download page for Store Tools installers. Each release contains:

- `StoreToolsSetup_x.y.z.exe` — the Windows installer
- `latest.json` — the update manifest installed apps poll

Installed copies of Store Tools check
`https://github.com/ShoafStudio/storetools-updates/releases/latest/download/latest.json`
and update themselves automatically (SHA-256 verified).

Source code lives in the private `store-tools` repository; releases are
published here automatically by its CI on every `v*` tag.
