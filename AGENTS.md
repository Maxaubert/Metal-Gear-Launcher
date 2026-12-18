# Metal Gear Launcher

## Build, test, release
- Typecheck/lint: `npm run typecheck` and `npm run lint`
- Unit: `npm test`
- E2E (headless): `npm run e2e`    Run when: UI or Electron app-shell changes
- Dev: `npm run dev` (fullscreen; set `HUB_WINDOWED=1` to run windowed)
- Build / package: `npm run dist` (runs `npm run fetch-tools` automatically)   Artifact: `dist\MetalGearLauncher-Setup-x64-<version>.exe`. Music comes from local game installations or user files, never the installer.
- First dist on a machine: `npm run fetch-tools`
- Known failures to tolerate: none
- Version source: `package.json`   Release: release.yml on push to main
- Routine local installs: `pwsh -File scripts/install.ps1` after packaging (or run `dist\MetalGearLauncher-Setup-x64-<version>.exe`); confirm ProductVersion (or hub footer / Windows Apps & features). Preserve settings, personal books, music and all extraction caches so upgrades reuse prepared content.
- Use `scripts/install-clean.ps1` only when Max explicitly requests a clean/first-run test. Never reset launcher data during routine installs, or Steam/game settings and saves at any time.
- Install helpers dispatch outside packaged terminals to avoid MSIX AppData virtualization. Verify installed-app files from that ordinary user context, not only the terminal's AppData view.
- Leave the final local installation unlaunched after verification, unless Max asks otherwise.
- Deploy: installer via GitHub Releases
- Signing: unsigned until the repo is enrolled with SignPath

Keep app ID `com.maxaubert.mgsmasterhub` and `%LOCALAPPDATA%\MGSMasterHub\` stable for upgrades.
No Konami assets are committed. Extraction writes only to the hub data folder and its temporary folder.
Validate IPC input with zod and return `{ ok: true, value }` or `{ ok: false, error }`.
Code changes go through a PR; pure docs (`*.md`, `*.txt`, `*.rst`, `*.log`, `docs/`, `LICENSE`) may go straight to `main`. Never merge without explicit user approval.
