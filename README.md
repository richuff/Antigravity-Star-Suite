English | [简体中文](README.zh-CN.md)

> **Fork notice:** this repository is a fork of [Monokumakuki/Antigravity-Star-Suite](https://github.com/Monokumakuki/Antigravity-Star-Suite).

# Star Suite · Antigravity Star Suite

Add a touch of blue-purple starlight to Antigravity: a Gemini cat-girl desktop pet, plus a desktop skin that can be reverted at any time.

**The two plugins start and are configured independently. Local Windows x64 project, not an official Google product.**

<p align="center"><img src="Antigravity-Cat-Widget/assets/character-packs/gemini-star-v1/frames/idle.png" width="260" alt="Star Suite Gemini cat-girl desktop pet"></p>

## Cat Widget (喵言喵语)

<p align="center"><img src="docs/images/widget-quota.png" width="300" alt="Desktop pet quota bubble with manual demo data"></p>

The 14% / 68% values in the image are manually entered demo data from an isolated test, not a real account quota.

- Half-body cat-girl with press-and-spring bounce, dragging, snapping to the bottom-left/bottom-right corners and turning around; supports sizes from 140 to 360 pixels.
- The quota bubble shows two bars: **Gemini Models 5-hour / 1-week quotas**. Values at or below 30% turn amber; at or below 10% turn rose red.
- The bubble is collapsed by default and expands on click; it collapses after about 6.5 seconds idle and pauses while hovered. Four pages: Gemini Models, Cat Widget chatter, Today's usage, Recent steps. Click the character on the chatter page to change the line.
- 50 tsundere Chinese lines, optional proud/aggrieved easter eggs, breathing and flowing-light effects; reduced-motion settings disable animations.
- Desktop mode and "only show over the Antigravity window" mode, with always-on-top, mouse pass-through, tray recall, widget restart and settings rollback.
- Paired press/release sound effects; the public version includes **four sets, eight clips** with clearly recorded licenses, muted by default.
- Reads numeric metadata from local logs, deduplicates by session and model step, and keeps a rolling 90-day ledger without storing chat content.
- Handles recovery for host minimize/restore, sleep/resume, helper process disconnects, renderer crashes and blank screens.

### How quota is read

Each time the widget starts it immediately queries the **Gemini Models 5-hour / 1-week remaining percentages** through the logged-in Antigravity host's own background quota service, without opening Settings → Models automatically. The "Read host quota" action in settings uses the same background path. After success it polls every 30 seconds; if the connection fails on startup or is not yet initialized, it retries with 3, 6, 12, 24 and 30 second backoff. Concurrent requests are deduplicated, and stale responses arriving after stop cannot overwrite newer state.

The background query uses an **undocumented internal host service**, located through local CDP and the React service structure. It does not read or export API keys, login tokens or chat content, and does not modify host installation files. It is not a stable public API promised by Google; host upgrades may break compatibility. Old cached values are used only as a compatible fallback and are not live quota.

If a query fails, the last value read in this run is kept and marked as stale; with no value it shows unknown. Switching the host target clears the cache; after restart, account quota is not restored from files. **Local observation time is not the server update time.** After switching accounts within the same host, the old value may linger briefly until the next query completes.

### Using on other computers and troubleshooting

- Windows 10/11 x64, Node.js 22+, with dependencies installed and the native helper compiled as described below.
- Antigravity is running and logged in, and provides an existing localhost CDP debugging port. Source runs without a port simply wait; the installer provides a Start Menu "one-click connect Antigravity" action that configures a localhost-only connection; when a restart is required, the user saves work and confirms.
- The settings page shows waiting for connection, query failed, host initializing or incompatible interface; these states do not mean quota is zero. Click "Read host quota" to retry in the background.
- This verification was based on the current host on the development machine; it has not yet been verified on a second computer or across all host versions, multi-monitor/DPI environments. Try it first. For feedback, include the OS/host version and the states above; do not submit tokens or raw session logs.

You can also enter the two period percentages manually; these are clearly marked as manual records. Tokens are not used to estimate account balance or money.

## Dream Skin

<p align="center"><img src="Antigravity-Dream-Skin/assets/wallpapers/gemini-character-sheet-v1/wallpaper.png" width="900" alt="Gemini blue-purple character sheet wallpaper"></p>

- Blue-purple character-sheet wallpaper and full-window color scheme covering the main content, sidebar, titles and controls.
- Adjustable wallpaper visibility, mask, position and 100%–200% scaling, with drag-to-position preview, fit-to-window and cropped display.
- Chat body text can be transparent or segmented glass; the input area uses rounded translucent glass. Text colors are preserved, while the real code editor and terminal keep protected backgrounds.
- Automatic reconnection; turning the switch off or exiting from the tray removes its own nodes and styles. Supports undoing the current adjustment, centered reset and restore defaults.
- Applies in-page styles through the host's existing localhost CDP debugging port, without modifying the installation directory or app.asar.

## Windows one-click install (recommended)

Download from the [v0.2.13 release page](https://github.com/Monokumakuki/Antigravity-Star-Suite/releases/tag/v0.2.13):

- `StarWidget-Setup-0.2.13-x64.exe`: the Star Widget desktop pet.
- `DreamSkin-Setup-0.2.13-x64.exe`: the Dream Skin wallpaper theme.

Double-click, keep "automatically configure Antigravity connection after install (recommended)", optionally check "launch together when Antigravity opens", then click one-click install. If the first run says a restart is needed, save host tasks first and agree to the normal restart; it never force-kills. Afterwards open the host from the desktop **Antigravity (Star connection)** shortcut — no port or command is needed. Each installer bundles Electron independently; Node.js, npm or build tools are not required. Requires Windows 10/11 x64 and the system .NET Framework 4.x; macOS/Linux and native Windows ARM64 installers are not supported. Programs install into the current user directory and need no administrator rights.

Both installer options are optional and off by default:

- **Start automatically after login**: launches the plugin in the background through the current user's Windows logon startup entry.
- **Launch together when Antigravity opens**: after login, a background monitor checks the same Windows session for Antigravity every 2 seconds. When the host goes from not running to running, it starts the plugin in the background; wallpaper mode enables the skin automatically. Enabling the feature while the host is already running triggers it once. Process linkage is independent of the host install path; the recommended connection config additionally backs up and modifies recognized current-user startup shortcuts without touching host installation files.

The two options can be checked independently. Start Menu → Antigravity Star Suite → the plugin's **Launch settings** can turn them off at any time. With only auto-start enabled, the helper starts the plugin and exits; with linkage enabled it keeps checking at low frequency. It does not automatically close an already running plugin and will not repeatedly relaunch after the user manually exits the plugin; the next trigger happens only after closing and reopening the host.

Uninstall each from Windows Settings → Apps, or from the Start Menu uninstall entry. Uninstall removes startup entries and its own shortcuts while keeping user settings/ledger. The installers are currently **unsigned**, so Windows may show an unknown publisher warning; verify the release source and the bundled `SHA256SUMS.txt`, and do not disable system security globally.

The installer adds "one-click connect": it locates the host automatically and configures localhost-only CDP with a dynamically allocated port; for recognized desktop/Start Menu/taskbar shortcuts it backs up the original files and configures launch arguments, and creates a dedicated desktop entry that is guaranteed to work. System-level or locked shortcuts may not be modifiable; use the new entry instead. "Restore original launch method" is available in "Connection & startup settings"; shortcuts you later modify manually are kept. Connection config is shared by both plugins, so restoring affects both. After a host update or re-pinned icon, click "one-click connect / repair" again. Internal host structure upgrades may still affect quota/skin; compatibility with arbitrary versions is not guaranteed. Acceptance on a second computer, all DPI settings and multi-monitor environments is not complete.

See the [installation guide](docs/INSTALLERS.md) for build and uninstall boundaries.

## Run from source

Requires Windows 10/11 x64, Node.js 22 or newer, and Antigravity installed and running. The native helper uses the C# compiler bundled with Windows .NET Framework. Current real-machine adaptation is based on **Antigravity 2.28.0**; host updates may change page structure and cache fields.

```powershell
git clone https://github.com/Monokumakuki/Antigravity-Star-Suite.git
cd Antigravity-Star-Suite
npm ci
npm run build:native
npm run start:widget
npm run start:skin
```

`npm ci` downloads the pinned Electron runtime. If the npm environment blocks install scripts, install Electron manually; do not run `npm ci --ignore-scripts` and then launch directly.

In the skin panel, enable "Apply to Antigravity". If the host has no available local debugging port, the panel shows waiting for connection. The installer can click "one-click connect Antigravity" to repair it; source runs must prepare the host connection by themselves. The installer does not force-kill tasks or modify host installation files. The two programs can be used independently.

Shortcuts: `Ctrl+Alt+G` recalls the widget; `Ctrl+Alt+Shift+G` toggles mouse pass-through. Right-click the character or use the system tray to open settings. Closing the skin control panel keeps an enabled skin in the tray; choose "Exit and restore original" to quit completely.

The source repository does not include runtimes or EXEs; Releases provide two standalone installers that bundle the runtime. Source users still need Node.js and must compile the native helper.

## Configuration, privacy and rollback

| Data | Location |
| --- | --- |
| Widget settings and numeric ledger | `%USERPROFILE%/.antigravity-cat-widget/` |
| Skin settings | `%USERPROFILE%/.antigravity-dream-skin/` |
| Local raw logs (read-only) | `%USERPROFILE%/.gemini/antigravity/brain/` |

The project does not upload session content externally and does not store API keys or login tokens. The numeric ledger, launch/recovery logs and Electron's own cache stay local. Automated acceptance output goes to `evidence/` and is not committed to Git.

Before uninstalling, exit from both trays; a normal skin exit restores the page. If a forced quit leaves temporary styles behind, refresh or reopen the host to clear them. Delete the project directory to remove the programs; keep or back up the user directories above to keep settings. Source runs do not register startup entries by default. The installer registers login startup entries only when the user checks the option, and they can be turned off in launch settings.

## Development and verification

```powershell
npm test
npm run verify:runtime
```

Unit tests cover quota caching, dedupe and incremental logs, abnormal values, state machines, configuration, host geometry and connection lifecycle. Runtime checks require local Microsoft Edge and launch isolated Electron test windows and a controlled browser; no model requests are sent. Runtime checks are not the same validation scope as real desktop composition or long-running cross-monitor stability.

```text
Antigravity-Cat-Widget/   Desktop pet, bubble, quota and numeric log adapters
Antigravity-Dream-Skin/   Control panel, wallpaper and reverting host styles
shared/                   Local CDP, persistence and third-party ws
tools/                    Launch, native build and isolated verification
```

Known boundaries: background quota uses an undocumented internal interface that may break with version updates; there is no cloud billing; full codex-maid chat, long-term memory, multi-account, prediction and management features are not implemented. Windows native window following has been verified on the development machine; all DPI, multi-monitor, virtual desktop and multi-hour stability need more feedback. Issues with version, reproduction steps and redacted screenshots are welcome.

## Credits and license

Original software is licensed under [MIT](LICENSE). **MIT does not cover characters, artwork, brand marks or third-party audio.** See [ASSETS.md](ASSETS.md) for art sources and scope, and [NOTICE.md](NOTICE.md) for dependencies and sound effects.

The character design credits **ZipZipPipe** as recorded by the provider; character and character-sheet images are AI-assisted generations with prompts retained, and no official Google authorization or relicensing of the original design is claimed. The public release does not include the original author's reference images, private screenshots, or DSH duck audio without confirmed redistribution permission.

Interaction and product inspiration come from [codex-maid-widget](https://github.com/Feeesack/codex-maid-widget) and [DeepSeek-Balance-Whale-Widget](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget). Thanks for their public implementations and sound-source records.

## 0.2.14 window behavior update

In window mode, the widget stays above Antigravity and moves with it; other windows cover both normally, and switching apps does not actively hide or temporarily pin it. It hides when the host is hidden, minimized, closed or has insufficient space. Drag-follow is smoother and delayed position write-back is removed. Independent installation and one-click connection remain.
