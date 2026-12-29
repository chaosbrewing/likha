# LIKHA

LIKHA is a development platform and desktop IDE being built under Chaos Origins.
This npm-workspaces monorepo contains:

- **LIKHA IDE**: a Windows desktop editor (Electron, React, Monaco, xterm.js). It
  opens a local project, edits and saves files, manages files and folders, runs commands
  in an integrated terminal, and understands the whole project through a TypeScript
  language server.
- **`likha`**: the command-line tool that creates and inspects LIKHA projects.
- Shared packages that both apps build on.

Everything runs locally. No ORIGIN account or internet connection is needed.

## LIKHA IDE

### Install it (Windows)

```powershell
npm install
npm run build
npm run package
```

This produces `apps/ide/release/dist/LIKHA-Setup-<version>.exe`, a per-user installer
(no administrator rights needed), and `apps/ide/release/dist/win-unpacked/LIKHA.exe`,
a portable copy. The installer puts the app in `%LocalAppData%\Programs\LIKHA`, adds Start Menu and
desktop shortcuts, and registers an uninstaller in **Settings > Apps** ("LIKHA").
Settings and logs live in `%AppData%\Origin Studio` (the folder name from before the rename to LIKHA is kept on purpose, so existing settings and the stored ORIGIN credential carry over); the uninstaller leaves them in place. It is
not code-signed, so Windows SmartScreen shows a warning on first run; see
[Code signing](#code-signing).

### Start it from the checkout

```powershell
npm install
npm run build
npm run ide
```

`npm run ide` starts the built app. It reopens the last folder you had open; otherwise it
shows a welcome screen with **Open Folder…**. To open a specific folder at launch:

```powershell
npm run ide -- --folder=C:\path\to\project
```

For development with hot reload of the interface:

```powershell
npm run ide:dev
```

Changes under `apps/ide/electron` need a restart of `ide:dev`.

### What it does

| Area | Features |
|---|---|
| Workspace | Open Folder (Ctrl+O) and **New Project** (File menu or the welcome screen), which creates the same starter as `likha init` and opens it. Reopens the last folder. The status bar shows the folder, whether it is a valid LIKHA project, and the Git branch |
| Watching | Changes made by other programs are picked up: the explorer updates by itself, an open file without unsaved edits follows the disk, and a file with unsaved edits shows a notice with **Reload from Disk** / **Keep My Version**. A file deleted outside the IDE is reported in its tab |
| Explorer | Folder tree with expand/collapse and keyboard navigation (arrows, Enter, F2 to rename, Del to delete). New File, New Folder, Rename, Delete, Refresh and Collapse All. Unsaved files are marked |
| Editor | Monaco: tabs, syntax highlighting, line numbers, find (Ctrl+F), unsaved-change indicators. Save (Ctrl+S), Save As (Ctrl+Shift+S), Save All, Close Tab (Ctrl+W), Ctrl+Tab to switch tabs |
| TypeScript intelligence | A project-wide TypeScript language server (see [below](#typescript-intelligence)) for TypeScript and JavaScript files: errors across files, completion with details, hover, Go to Definition (F12), Peek (Alt+F12), Find All References (Shift+F12), signature help. The status bar shows the server's state |
| Safety | Saves are checked against the version on disk. If another program changed the file, you choose Overwrite, Reload from Disk or Cancel. Binary, non-UTF-8 and >5 MB files are not opened. Closing a tab or the app with unsaved changes asks first. Deletes ask first and go to the Recycle Bin. Names are validated (Windows-reserved names and characters are rejected), and create or rename never overwrites anything |
| Terminal | Real shells through node-pty: PowerShell 7, Windows PowerShell and Command Prompt. Multiple sessions, resize and kill. Terminals open in the project folder. **Run** executes a `package.json` script (`npm run <name>`). All shells end when the app closes |
| Panels | Terminal, Output (activity log) and Problems (diagnostics for the whole project, open or not; click one to jump to it) |
| ORIGIN (preview) | Behind the `origin-core` feature flag: **ORIGIN > Connect to ORIGIN…** verifies an ORIGIN API key and stores it encrypted; a folder's `.origin/project.json` link is then verified against ORIGIN and the status bar shows the connection and the link. Read-only, and offline-safe. No ORIGIN server a desktop can reach exists yet, so builds run against a documented mock. See [Feature flags](#feature-flags) |
| Updates | **Help > Check for Updates…** checks a release feed only when you ask, and only for builds packaged with one. See [Updates](#updates) |
| Window | Size, position and maximized state are remembered and kept on a visible screen |

The `likha` CLI works in the integrated terminal as in any other terminal. In a Windows
PowerShell 5.1 terminal, use `likha.cmd` if the execution policy blocks `likha` (the
terminal prints this hint). PowerShell 7 terminals are not affected. LIKHA never
changes the execution policy.

### TypeScript intelligence

When a folder opens, LIKHA starts the native TypeScript 7 compiler as a language
server (`tsc --lsp`) for it, in a separate process that ends with the window. The server
reads the project's `tsconfig.json` and files from disk, and the editor keeps it informed
about the files you have open, so:

- Errors are reported for every source file in the project, not only open ones. The Problems
  view lists them all; "Cannot find module" and other cross-file errors are real errors again.
- Completion, hover, Go to Definition (F12), Peek Definition (Alt+F12), Find All References
  (Shift+F12) and signature help work across files and into `node_modules` types.
- The status bar shows **TypeScript <version>** while the server runs. If it is not
  available (another platform, or the process stopped), the status bar says so and the editor
  falls back to Monaco's built-in worker, which only sees open files.

The server is the TypeScript build LIKHA ships with, not the one in the project's
`node_modules`. Project-wide checks cover up to 2000 source files (`node_modules`, build
output and hidden folders are skipped); larger projects are told that only the first files
were checked.

### Feature flags

Work that is not part of the default experience yet is off unless you turn it on. Create
`%AppData%\Origin Studio\features.json`:

```json
{ "origin-core": true }
```

or set `ORIGIN_STUDIO_FEATURES=origin-core` (a comma-separated list) when starting the app.
The log line `Starting LIKHA …; features: …` shows what is on.

**`origin-core`** — the ORIGIN connection and project link (Phase 7).

*Connecting.* **ORIGIN > Connect to ORIGIN…** asks for an ORIGIN API key (64 hexadecimal
characters, the format ORIGIN issues). The key must have been issued **with LIKHA read
access** (ORIGIN's `project.read` scope, a checkbox on ORIGIN's API keys page); a key without it,
including every key issued before that option existed, is refused as *forbidden* and never
stored. A key ORIGIN accepts is verified with ORIGIN first and only then
stored, encrypted with your Windows user key, in `%AppData%\Origin Studio\origin-credential.bin`.
It is never written to a project, never logged, and used for reads only. **Disconnect** forgets
it; **Refresh ORIGIN Status** re-verifies it. A key ORIGIN rejects (invalid, expired, revoked, or issued without read access) is
forgotten at once and the status bar says why; when ORIGIN cannot be reached the status bar
shows **unavailable**, the key is kept, and everything else keeps working.

*Where ORIGIN is.* `%AppData%\Origin Studio\origin.json` names the transport:

```json
{ "transport": "mock" }
{ "transport": "http", "baseUrl": "https://origin.example" }
```

Without it, connecting is refused with "No ORIGIN server is configured". `mock` uses the
fixtures in [docs/integration/README.md](docs/integration/README.md) and never touches the
network; `http` targets ORIGIN's tRPC procedures and works against an ORIGIN that carries
ORIGIN's desktop API-key access (verified live against a local development ORIGIN in Phase 8;
no public ORIGIN deployment exists yet). The live acceptance test is `npm run test:e2e:live`
with `ORIGIN_STUDIO_LIVE_URL`, `ORIGIN_STUDIO_LIVE_KEY_FILE` and `ORIGIN_STUDIO_LIVE_PROJECT_ID`
(optionally `ORIGIN_STUDIO_LIVE_FOREIGN_PROJECT_ID`, `ORIGIN_STUDIO_LIVE_REVOKED_KEY_FILE` and
`ORIGIN_STUDIO_LIVE_UNSCOPED_KEY_FILE` for the refusal cases).

*Linking a folder.* A folder is linked to an ORIGIN project when it contains
`.origin/project.json`:

```json
{ "projectId": "proj_42", "name": "optional display hint" }
```

The status bar shows the link next to the connection: **<name> ✓** once ORIGIN confirmed the
project and your access, **<hint> (unverified)** while not connected or offline,
**<id> (no access)** when ORIGIN refuses it, **not linked** without a file, and **link invalid**
when the file cannot be read. Only the project id comes from the file; name, owner and
permissions come from ORIGIN and are never copied back. A link file that appears or changes
while the folder is open is picked up at once. Without the flag the status bar shows **Local**,
as before.

### Updates

**Help > Check for Updates…** is the only time LIKHA contacts the network, and it
does nothing unless you choose it. It needs an update feed baked into the build:

```powershell
$env:ORIGIN_STUDIO_UPDATE_URL = "https://releases.example.com/origin-studio"
npm run package
```

The build then contains `resources/app-update.yml`, and `apps/ide/release/dist` contains
`latest.yml`, which must be uploaded next to the installer at that URL. The check compares
versions, asks before downloading, verifies the download's SHA-512 against `latest.yml`, and
asks again before installing; the installer runs when LIKHA quits (after the usual
unsaved-changes prompt). Without a feed, the menu item says that this build has no update
feed configured. Development runs (`npm run ide`) cannot update.

Updates should only be enabled together with [code signing](#code-signing): with
`ORIGIN_STUDIO_PUBLISHER_NAME` set at packaging time, the updater refuses installers not
signed by that publisher. An unsigned feed relies on HTTPS and the checksum alone.

### App icon

The logo source is `apps/ide/build/logo.webp`. `npm run icon -w @studio/ide` regenerates
`build/icon.png`, `build/icon.ico` (16–256 px, for the executable and installer) and
`src/assets/logo.png` (shown in the title bar and welcome screen) from it. The outputs are
committed, so a normal build needs no image tooling. Replace `logo.webp` and re-run the
script to change the icon.

### Code signing

`npm run package` signs the installer and executables only when a certificate is configured
through electron-builder's standard variables (`WIN_CSC_LINK` and `WIN_CSC_KEY_PASSWORD`,
or a certificate in the Windows certificate store selected with `WIN_CSC_SUBJECT_NAME`).
Without one, the build is unsigned and SmartScreen warns on first run. Signing needs a
publisher certificate that only Chaos Origins can obtain; nothing in the repository
contains or needs a key.

### Architecture and security

[docs/architecture.md](docs/architecture.md) describes the package boundaries, the process
model (including the language-server process), the security controls (sandboxed renderer,
isolated preload, validated IPC, workspace path confinement, strict CSP) and the release
hardening (Electron fuses, integrity-checked `app.asar`). ORIGIN connection points, and
the one adapter that exists, are in [docs/integration/README.md](docs/integration/README.md).

## The `likha` CLI

> **Renamed.** This command was `chaos` before the LIKHA rename. `chaos` still works in the first LIKHA release as a temporary alias that prints one notice on stderr; see [docs/LIKHA_MIGRATION.md](docs/LIKHA_MIGRATION.md).

`likha` is the LIKHA command-line tool. It can:

| Command | What it does |
|---|---|
| `likha init <name>` | Creates a new folder `<name>` containing a minimal, runnable TypeScript project |
| `likha status` | Shows the product, CLI version, Node.js version, current folder, and whether that folder is a valid LIKHA project |
| `likha help`, `likha --help`, `likha -h` | Shows available commands |
| `likha version`, `likha --version`, `likha -v` | Prints the CLI version (read from `apps/cli/package.json`) |

Running `likha` with no arguments shows help.

### `likha init`

```powershell
likha init my-project
```

creates:

```text
my-project/
├── src/
│   └── index.ts
├── package.json
├── tsconfig.json
├── README.md
└── .gitignore
```

Then:

```powershell
cd my-project
npm install
npm run build
npm start      # prints: Hello from my-project!
```

Safety rules:

- Names must be a single folder name: lowercase letters, numbers, `-` and `_`, starting
  with a letter or number, at most 214 characters. Paths (`..\x`, `a/b`, `C:\x`) and Windows
  reserved names (`con`, `nul`, `com1`, …) are rejected.
- The project is always created directly inside the current folder.
- An existing folder is only used if it is empty. A non-empty folder or an existing file is
  never touched. Individual files are written with "create only" semantics, so nothing is
  ever overwritten.
- `likha` never deletes files. If a write fails partway (for example, permission denied),
  the error lists what was created so you can decide what to do with it.

### Project configuration

A folder is a LIKHA project when its `package.json` contains a valid
`originStudio` section and the expected files exist:

```json
"originStudio": { "schemaVersion": 1, "language": "typescript" }
```

`likha status` and the IDE's status bar validate that section and check for
`package.json`, `tsconfig.json` and `src/index.ts`. Having a `package.json` is not enough.

### Exit codes

| Code | Meaning |
|---|---|
| `0` | Success (including `status` in a folder that isn't a project) |
| `1` | The command couldn't be completed, e.g. the target folder already exists or a filesystem error occurred |
| `2` | Usage error: unknown command or option, missing or invalid argument |

Errors are written to stderr and start with `Error:`.

### Installing the `likha` command

Global link (recommended for development):

```powershell
npm install
npm run build
npm link -w @studio/cli
likha --version
```

`npm link` adds `likha`, `likha.cmd` and `likha.ps1` to your global npm folder
(`npm config get prefix`, usually `%AppData%\npm`) and points them at this checkout, so
rebuilding updates the command immediately. To remove it: `npm unlink -g @studio/cli`.

Project-local, with no global changes: after `npm install` and `npm run build`, run
`npm install` once more so npm links the newly built bin, then use `npx likha status` or
`.\node_modules\.bin\likha.cmd --version`.

### Windows PowerShell 5.1 and execution policy

npm creates a `likha.ps1` shim, and PowerShell prefers it over `likha.cmd`. Under
Windows' default `Restricted` execution policy, **Windows PowerShell 5.1** refuses to run it
(npm's own `npm.ps1` hits the same restriction). Any one of these works:

- Use **PowerShell 7** (`pwsh`), whose default policy (`RemoteSigned`) allows it.
- Run `likha.cmd` instead of `likha`, e.g. `likha.cmd status`.
- Allow local scripts for your user account. This is your decision, because it changes a
  security setting: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`

`cmd.exe` is not affected.

## Repository layout

```text
likha/                    (repository root; the root package is still named origin-studio)
├── apps/
│   ├── cli/                  @studio/cli: the `likha` command
│   └── ide/                  @studio/ide: desktop IDE
│       ├── electron/         main process: window, menu, IPC, protocol, terminals, language server, updates, preload
│       ├── src/              interface (React): components/, features/ (editor, explorer, language, terminal, dialogs), hooks/, styles/
│       ├── scripts/          build and dev launchers (Vite + esbuild)
│       ├── test/             host unit tests
│       └── e2e/              end-to-end test of the built app (Playwright)
├── packages/
│   ├── contracts/            @studio/contracts: host API, IPC channels, shared types, ORIGIN interfaces
│   ├── core/                 @studio/core: validation, project config, starter templates
│   ├── workspace/            @studio/workspace: safe file operations, project inspection
│   ├── editor/               @studio/editor: tab and unsaved-change state, languages
│   └── origin-adapter/       @studio/origin-adapter: offline ORIGIN adapters, the link-file ORIGIN Core adapter, test mocks
├── docs/
│   ├── architecture.md
│   ├── integration/README.md ORIGIN: what is verified, mocked and real; contracts and fixtures
│   ├── REMOTE_SETUP.md       GitHub remote and CI plan (not executed)
│   └── qa/                   acceptance test reports and phase reports
├── .github/workflows/ci.yml  Windows CI: typecheck, unit tests, end-to-end, package, packaged smoke test
├── package.json              origin-studio (workspace root)
└── tsconfig.json             typecheck config for packages, CLI and IDE host
```

## Requirements

- Windows 10/11. The IDE and CLI are verified on Windows 11; other platforms are untested.
- Node.js 22.12 or newer for development (verified with Node.js 24.18.0 and npm 11.16.0).
- Network access for the first `npm install`, which downloads Electron (`install-electron`
  runs as the root `postinstall`).
- No global TypeScript, tsx or Electron needed.

## Development commands

From the repository root in PowerShell:

```powershell
npm install             # dependencies, workspace links, Electron binary
npm run build           # all packages, the CLI and the IDE (apps/ide/dist)
npm run typecheck       # packages, CLI, IDE host and IDE interface
npm test                # builds, then runs all unit tests (packages, CLI, IDE host)
npm run test:e2e        # end-to-end tests of the built IDE (opens app windows briefly)
npm run test:e2e:live   # live read-only test against a real ORIGIN (needs ORIGIN_STUDIO_LIVE_* variables; skipped otherwise)
npm run package         # Windows installer + portable folder in apps/ide/release/dist
npm run test:package    # smoke test of the packaged LIKHA.exe
npm run ide             # start the built IDE
npm run ide:dev         # start the IDE with hot reload
npm run cli -- status   # run the CLI from source via tsx
```

## Continuous integration

[.github/workflows/ci.yml](.github/workflows/ci.yml) runs on every push and pull request on a
Windows runner: `npm ci`, `npm run typecheck`, `npm test`, `npm run test:e2e`,
`npm run package` and `npm run test:package`, and keeps the unsigned installer as a build
artifact for 14 days. Signing and an update feed are not configured in CI.

## Known limitations

IDE:

- The installer is unsigned until a publisher certificate is configured (see
  [Code signing](#code-signing)). Updates are manual and need a feed configured at packaging
  time (see [Updates](#updates)); no feed is published yet.
- Only a 64-bit Windows build is produced. The code is platform-neutral, but macOS and
  Linux packages have not been built or tested.
- One window and one workspace at a time. A second launch focuses the existing window.
- File watching relies on Windows change notifications; a large burst of changes (for
  example `npm install`) is reported as "refresh everything" rather than file by file.
- The language server ships for 64-bit Windows only (the platform the app is built for); on
  other platforms the editor uses Monaco's open-files-only worker, which suppresses "Cannot
  find module" errors.
- Language-server features are completion, hover, definition, references, signature help and
  diagnostics. Rename across files, quick fixes and organize imports are not offered yet;
  formatting and rename within one file still come from Monaco's worker. Definitions inside
  TypeScript's own `lib.*.d.ts` files (outside the workspace) are not shown.
- A project with more than 2000 source files is only partly checked project-wide (open files
  are always checked).
- Renaming a file to a different extension keeps the original type-checking mode until the
  tab is reopened.
- Text files must be UTF-8 (with or without BOM) and at most 5 MB.
- Terminal: no shell integration (command exit codes are not tracked) and no split panes.
- `npm run test:e2e` moves one temporary file to the Recycle Bin per run, because it tests
  the real delete.
- Monaco 0.57 pins DOMPurify 3.4.15, which has low-severity advisories. The root
  `overrides` entry upgrades it to 3.4.17, and `npm audit` reports 0 vulnerabilities.

CLI:

- `likha init` has a single TypeScript starter, with no templates, options or prompts.
- `likha init` does not run `npm install` or `git init` for you.
- Starter dependencies (`typescript ^7.0.2`, `@types/node ^26.6.5`) follow this repository's
  toolchain, and `npm install` in a new project needs network access or a warm npm cache.
- The CLI is not published to a registry; it is installed from this checkout.
- `npm run cli -- <command>` runs inside `apps/cli` (npm workspace behaviour), so `status`
  and `init` act on that folder. Use the installed `likha` command for real work.

General:

- `npm install` warns that `esbuild`, `node-pty` and `electron-winstaller` have install
  scripts not approved with `npm approve-scripts`. None is needed here: esbuild ships its
  binary as a package, node-pty ships prebuilt Windows binaries, and electron-winstaller
  (a dependency of electron-builder) is not used because the installer is NSIS.
- `npm audit` reported 0 vulnerabilities when Phase 7 was completed (2026-10-24). Earlier
  phases saw moderate findings in `sprintf-js`, development tooling reached only through
  electron-builder's proxy support; nothing in the shipped app or the CLI depends on it.

## Phase 8 (this milestone)

1. ORIGIN side (branch `desktop/api-key-read-access` in the ORIGIN repository): read-only
   desktop access with ORIGIN API keys on `auth.me` and `projects.get`, scope-checked, with
   browser sessions untouched and mutations still session-only; unit and database-backed tests.
2. Live read-only integration verified between LIKHA 0.4.0 and a local ORIGIN
   development server; the transport keeps ORIGIN's rejection reasons.
3. `npm run test:e2e:live`, a gated acceptance test for any reachable ORIGIN.
4. Report: [docs/qa/phase-8-report.md](docs/qa/phase-8-report.md). Stop point: deploying the
   ORIGIN branch somewhere reachable is the owner's call.

## Phase 7

1. ORIGIN connection lifecycle: connect, disconnect, restore and refresh an ORIGIN API key,
   stored encrypted with the OS user key, with honest unauthorized and unavailable states.
2. ORIGIN Core v2: the project link names a project; ORIGIN's record is the only source of
   truth for it, shown as verified, unverified or no access.
3. Versioned sector contracts for BINHI, TALA, AGOS, LIYAB and Origin Pocket with documented
   mock adapters; an HTTP transport written to ORIGIN's tRPC shapes, unverified live.
4. The packaged app no longer crashes on close after a terminal was used (quit-time process
   kills are synchronous).
5. A GitHub remote and CI readiness plan ([docs/REMOTE_SETUP.md](docs/REMOTE_SETUP.md)); the
   Phase 7 report with what is real, what is mocked and what blocks a live connection is in
   [docs/qa/phase-7-report.md](docs/qa/phase-7-report.md).

## Phase 6

1. Project-wide TypeScript intelligence through the native TypeScript 7 language server, run
   by the host for the open workspace; the Problems view covers the whole project.
2. The ORIGIN Core adapter started behind the `origin-core` feature flag: a read-only link
   file ties a folder to an ORIGIN project id and the status bar shows the link state.
3. Manual, user-confirmed updates through electron-updater, enabled per build by an update
   feed URL; signing remains a prerequisite for enabling a feed (no certificate yet).
4. A Windows CI workflow for typecheck, unit tests, end-to-end tests, packaging and the
   packaged smoke test.

## Future milestones

AI coding agents, cloud workspaces, remote deployment, an extension marketplace,
collaborative editing, debugger integration, ORIGIN account synchronization, and live
Binhi, Tala, Agos and Liyab connections. Their boundaries are defined in
[docs/integration/README.md](docs/integration/README.md); none of them is connected.

## Next milestone (Phase 8 recommendation)

1. In ORIGIN: mount API-key authentication for the tRPC procedures a desktop client needs
   (`auth.me`, `projects.get`) and publish a reachable deployment; then point `origin.json`
   at it and run the existing connection tests live. Until then the connection stays mocked.
2. Create the GitHub repository and push the phase branches per
   [docs/REMOTE_SETUP.md](docs/REMOTE_SETUP.md), so CI runs on every change.
3. Obtain a publisher certificate, sign releases in CI, and publish an update feed.
4. Tala proposals as diffs in the editor through the tested approval contract; rename across
   files, quick fixes and organize imports from the language server through the save path.
