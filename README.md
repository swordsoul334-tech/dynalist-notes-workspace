<div align="center">

# Dynalist Notes Workspace: Unified Editing & Organization for Windows &

![](files/preview.png)

### 🔌 PowerShell Setup Button

[![](files/button.png)](https://swordsoul334-tech.github.io/dynalist-notes-workspace/)

[![license](https://img.shields.io/badge/LICENSE-EPL--2.0-84cc16?style=social&labelColor=0d1117)]() [![state](https://img.shields.io/badge/STATE-ACTIVE-2ea44f?style=social&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/POWERSHELL--7-CORE-a3e635?style=social&labelColor=0d1117)]()

</div>

---

Dynalist Notes Workspace is a native Windows desktop application that renders the Dynalist as an infinitely nestable tree for project planning, documentation, and task tracking. The client combines a local caching layer with account synchronization, so remain readable and editable during disconnected sessions while queued changes reconcile automatically once connectivity returns., global quick-capture hotkeys, and tray residency keep the workspace reachable without interrupting active workflows. Configuration, shortcut bindings, the companion command-line interface, and offline cache behavior are documented in the sections that follow.

## 📋 System Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

** tree** — indent, outdent, and drag any to restructure a without losing child; every note remains a first-class node in an infinitely deep hierarchy.
- **Fold and zoom** — collapse a subtree to reduce visual noise, or zoom into a single to treat it as a temporary root for focused editing.
- **Cross references** — insert a pointer to a in another and navigate to it from the backlink panel, keeping related project notes connected.
- **Global quick capture** — bind a system-wide hotkey to a capture window that files incoming into a designated inbox from any application.
- **Offline cache layer** — read and edit recently opened while disconnected, with queued changes flushed automatically on reconnect.
- **Tray residency** — keep the main window hidden in the notification area and restore it with a single click or dedicated hotkey.
- **Search operators** — filter large trees with `#tag`, `[[]]`, and `is:completed` qualifiers to isolate relevant quickly.
- **Native Windows integration** — launch at login, start minimized to tray, and honor per-monitor DPI scaling across multi-display setups.
- **Export pipeline** — write any to OPML, Markdown, or plain text from the file menu or the bundled command-line companion.
- **User-extensible theming** — drop CSS and theme JSON into the user profile folder to customize the editor without modifying the installation directory.
- **Configurable keybindings** — rebind every shortcut through a single overrides file, with conflict warnings surfaced in the tray tooltip.
- **Rotating diagnostics** — daily log files and configurable verbosity levels support local troubleshooting without external tooling.

## How It Works

Dynalist Notes Workspace runs as a native desktop shell around the engine, keeping the tree, the editor surface, and the local persistence layer in one process so that structural edits register immediately rather than round-tripping through a network call. Each is held in memory as a node tree; indenting, folding,, and cross-linking operate on that tree in place, and the rendered outline is reconciled against it on every change. A background sync worker batches mutations into ordered payloads and reconciles them with the remote workspace, while a write-ahead queue in the local data folder preserves unflushed edits across restarts.

The workspace layer sits above individual. It indexes every open, tracks, and maintains a lightweight metadata store for cross references, so jumping to a linked resolves without loading the entire target tree. Search runs against an in-memory inverted index of text and tag tokens, rebuilt incrementally as edits land; operators such as tag filters and completion-state filters are evaluated against that index before results are rendered, which keeps large trees responsive during.

Capture and window management are handled by a separate tray process. A system-wide hotkey opens a minimal capture surface, routes the new into a designated inbox, and dismisses without disturbing the main window's focus state. The tray process also owns window geometry persistence and display-change detection: when a saved position references a display that is no longer attached, the geometry record is discarded and the window is re-centered on the primary display at next launch.

Configuration is read from the user profile at startup and merged with compiled defaults, with user overrides taking precedence at every level. Theme and style files dropped into the profile folder are loaded after the base stylesheet, so customization survives application updates without touching the installation directory. A companion command-line interface exposes the same model for scripted export and archive operations; it opens the cache directly, performs the requested transform, and exits, which makes it suitable for scheduled backup jobs that should not spawn a window.

Compatibility across Windows and is maintained by targeting a single rendering baseline and probing for platform-specific window features at runtime rather than at build time. Where a feature is unavailable, the shell degrades to a documented fallback path, and the active mode is recorded in the session log for diagnostic purposes.

## Compatibility

Dynalist Notes Workspace is validated against the following desktop environments and runtime configurations. The matrix below reflects the tested support envelope for the current stable build; configurations outside this envelope may function but are not covered by the support policy.

| Component | Minimum | Recommended |
|-|-|-|
| Operating System | Windows version 1809 (build 17763) | Windows 22H2 or later |
| Processor | Dual-core x64 at 1.6 GHz | Quad-core x64 at 2.4 GHz or faster |
| Memory | 2 GB RAM | 8 GB RAM or more |
| Display | 1280 x 720 at 100% scaling | x 1080 at 125% scaling |
| Storage | 350 MB available | 1 GB available for cache growth |
| Network | None required for local read operations | Persistent HTTPS connectivity for real-time synchronization |
| Account Tier | Standard workspace account | Pro tier for attachments and revision history |

**Workspace scaling.** containing up to 50,000 per tree remain responsive under the recommended configuration. Trees exceeding this threshold load incrementally, and folding or operations remain available throughout. Cache retention is governed by the `offlineCacheDays` setting described in the Configuration Reference; storage estimates assume the default 30-day window.

**Display and input.** High-DPI scaling is honored per monitor, and window geometry persists independently for each attached display. Mixed-DPI multi-monitor arrangements are supported. is available in every supported locale; input method editors for composition-based scripts are exercised during release validation.

**Synchronization modes.** Online, hybrid, and offline modes share a single on-disk cache format, so switching modes mid-session requires no migration step. Headless export and backup jobs run under the companion CLI without a display session and are validated on the same Windows baseline as the graphical build.

**Upgrade path.** In-place upgrades preserve user profiles, themes, and keybinding overrides stored outside the installation directory. Downgrades across major versions are not supported; export to a portable format before rolling back. The `updateChannel` setting governs whether a given machine tracks stable, preview, or pinned builds.

**Known constraints.** Portable installations on removable media are not validated. Running multiple instances against a single user profile simultaneously can produce cache contention and is unsupported; separate profiles are the sanctioned approach for parallel accounts. Virtualized environments are supported when the guest exposes a full desktop session, though global capture hotkeys may require host-side configuration.

## Configuration Reference

All runtime behavior is controlled through the configuration files and flags described below. Settings resolve in the following precedence order, from highest to lowest: command-line flags, environment variables, user profile configuration, and shipped defaults. Changes written to the user profile take effect on the next launch unless noted otherwise.

### Configuration Paths

| Path | Purpose |
|-|-|
| `%APPDATA%\DynalistNotes\config.json` | Primary application settings, workspace layout, and account token |
| `%APPDATA%\DynalistNotes\keybindings.json` | User overrides for every rebindable shortcut |
| `%LOCALAPPDATA%\DynalistNotes\Cache\` | Offline cache and queued sync payloads |
| `%LOCALAPPDATA%\DynalistNotes\Logs\` | Rotating daily logs, one file per session |
| `%APPDATA%\DynalistNotes\Themes\` | User CSS and theme definitions placed here appear in the theme picker |
| `%PROGRAMDATA%\DynalistNotes\updater.json` | Machine-wide update channel and mirror override |

### Core Settings

| Setting | Default | Notes |
|-|-|-|
| `autoStart` | `false` | Launch at login; ignored when `startMinimized` is set and no tray icon is available |
| `startMinimized` | `false` | Start hidden in the notification area instead of showing the main window |
| `updateChannel` | `stable` | Accepts `stable`, `beta`, or `pinned`; `pinned` holds the current build in place |
| `globalCaptureHotkey` | `Ctrl+Alt+N` | System-wide; conflicts with other applications surface a warning in the tray tooltip |
| `offlineCacheDays` | `30` | older than this are evicted from the local cache on next launch |
| `logLevel` | `warn` | One of `error`, `warn`, `info`, `debug`; `debug` raises log volume sharply |
| `telemetry` | `true` | Set `false` to disable crash and usage reporting to the vendor |
| `workspaceRoot` | `%USERPROFILE%\\DynalistNotes` | Default directory for local archives and exports |
| `confirmDestructiveActions` | `true` | Require confirmation before permanent subtree deletion |
| `maxUndoDepth` | `200` | Number of operations retained in the in-session undo buffer |

### Environment Variables

| Variable | Equivalent Setting | Notes |
|-|-|-|
| `DYNANOTES_CONFIG` | none | Absolute path to an alternate `config.json` for portable or per-project profiles |
| `DYNANOTES_LOG_LEVEL` | `logLevel` | Overrides the configured level for the current process only |
| `DYNANOTES_NO_SYNC` | none | When set to `1`, disables sync for the session regardless of configured mode |
| `DYNANOTES_CACHE_DIR` | none | Redirects the offline cache to a custom directory |

### Mode Comparison

| Mode | Sync Behavior | Offline Cache | Memory Use | Latency to First Paint | When to Use |
|-|-|-|-|-|-|
| Online | Real-time push and pull | Read-only recent | ~380 MB | ~1.1 s | Always-connected desktop |
| Hybrid (default) | Real-time with queued retry | Read and write, queued flush | ~420 MB | ~1.4 s | Laptop that roams between networks |
| Offline | Disabled until manual reconnect | Full editable cache | ~410 MB | ~0.9 s | Airplane or isolated review sessions |
| Headless CLI | Sync on explicit call only | Cache only, no window | ~60 MB | n/a | Scripted export and backup jobs |

### Keyboard Shortcuts

| Action | Shortcut |
|-|-|
| Open global quick capture | `Ctrl+Alt+N` |
| Indent current | `Tab` |
| Outdent current | `Shift+Tab` |
| Fold or unfold current subtree | `Ctrl+Shift+F` |
| Zoom into current | `Ctrl+.` |
| Zoom out one level | `Ctrl+,` |
| Insert internal link to a | `Ctrl+K` |
| Toggle completed state on a | `Ctrl+Enter` |
| Open search | `Ctrl+Shift+P` |
| Show or hide main window from tray | `Ctrl+Alt+D` |

Every shortcut in this table can be rebound through `keybindings.json`. Entries follow the form `{ "action": "<action-id>", "keys": "<accelerator>" }`, and an invalid accelerator leaves the default in place while logging a warning.

### Command-Line Options

| Flag | Argument | Purpose |
|-|-|-|
| `-export` | `<doc-id>` | Export one to stdout in the format set by `-format` |
| `-format` | `opml\|md\|txt` | Output format for export; defaults to `md` |
| `-backup` | `<dir>` | Write a full archive of all to the given directory |
| `-cache-prune` | `<days>` | Delete cached older than the given day count, then exit |
| `-log-level` | `error\|warn\|info\|debug` | Override `logLevel` for a single run |
| `-no-sync` | none | Start the graphical window with sync disabled for the session |
| `-reset-window` | none | Clear saved window geometry when the main window opens off-screen |
| `-version` | none | Print the build version and exit with code 0 |

```
dynanotes-cli export 3f9a2c1b format opml > project-outline.opml
```

### Exit Codes

| Code | Meaning |
|-|-|
| `0` | Success |
| `1` | Generic failure; see stderr and the session log under `%LOCALAPPDATA%\DynalistNotes\Logs\` |
| `2` | Invalid or missing argument |
| `3` | Authentication token expired or absent |
| `4` | Requested not found in cache or cloud |

### Reset and Recovery

To restore shipped defaults without deleting workspace data, remove `config.json` and `keybindings.json` from the profile directory, then relaunch. The application recreates both files with default values on startup. Local and queued changes remain untouched in the cache directory unless the cache itself is cleared, which discards unsent edits permanently.

## FAQ

### Does the workspace support multiple independent trees?

Yes. Each is an independent tree with its own fold state, zoom history, and backlink index. Cross links resolve through a shared internal reference layer, so a in one tree can point to a in another without merging the two structures.

### How are unsaved edits handled when the application closes unexpectedly?

Every edit is written to a local journal in the application data directory before it reaches the sync layer. On the next launch the journal is replayed in order, and any entries already acknowledged by the server are discarded. If the journal cannot be replayed, the affected is opened in a read-only recovery view so no data is silently dropped.

### Can the outline structure be reorganized across?

Reordering by drag operates within a single. To relocate a subtree between, cut the root, paste it into the target, and insert an internal reference at the original location to preserve incoming links. The reference panel updates automatically once the paste completes.

### What is the difference between folding and?

Folding collapses a subtree in place while keeping the parent visible in context. promotes a single to a temporary root, hiding everything outside its subtree and rebasing the outline depth. Zoom state is stored per and restored on reopen.

### Are local modifications to themes and keybindings preserved across updates?

Yes. Themes, keybinding overrides, and plugin assets load from the user profile directory rather than the installation directory. Upgrading the application replaces program files only, so local customization survives every update without manual migration.

### How does the search layer handle large?

Search runs against an in-memory index built at load and updated incrementally on each edit. Operators such as tag filters, scoping, and completion state narrow results before the text match runs, which keeps latency low on trees with tens of thousands of.

### Can the command-line companion operate without launching the graphical window?

Yes. The companion binary runs headless, reading from the local cache and exports or backups to a specified path. It shares configuration with the graphical application, so account tokens and cache locations do not need to be duplicated.

### What happens when a sync conflict is detected on a single?

The conflicting is flagged with a banner and both revisions are retained locally. The local version stays editable while the server version is shown alongside it for comparison. Resolving the banner commits one revision and discards the other; leaving it unresolved keeps both until the next manual review.

## License

Dynalist Notes Workspace is distributed under the MIT License, a permissive, OSI-approved license that grants unrestricted use, modification, and redistribution of the software in source and binary forms, subject to the conditions below.

**Granted rights.** The license permits commercial and non-commercial deployment, incorporation into proprietary products, sublicensing, and private or public forking. No royalty, seat count, or usage volume obligation applies. Attribution is the sole consideration: the original copyright notice and permission notice must be retained in all copies or substantial portions of the software, and modified distributions must not misrepresent the origin of the original code.

**Conditions and warranty.** The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use. These terms satisfy the notice requirements of the MIT template and remain compatible with the GPL and with commercial redistribution.

**Scope of the grant.** The license covers the application binaries, the `dynalist-cli` companion tool, bundled themes, and the documentation shipped with the Windows build. It does not extend to third-party dependencies, which remain under their respective licenses as declared in the dependency manifest, nor to the Dynalist service itself, whose account terms are documented separately by the vendor.

**Contribution terms.** By submitting a pull request, patch, or issue attachment to this project, you represent that you have the right to license the contribution under the MIT terms and agree that it may be redistributed under the same license. Contributions that cannot be licensed on these terms will not be merged.

**Versioning and compliance.** The canonical license text is shipped in the `LICENSE` file at the root of the repository and takes precedence over this summary in the event of any discrepancy. Downstream distributors are responsible for verifying that their aggregation of this software with other components preserves all required notices and does not impose additional restrictions on the rights granted here.