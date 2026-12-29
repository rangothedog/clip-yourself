# Clip Yourself

A Windows clipboard manager that lives in a sidebar (WPF). Every copy — from any app, browsers included — becomes a "clip" row with a live preview (text, images, audio with a tiny waveform player). Clips are grouped into **drawers**: each session starts a fresh drawer, and you can create, rename, clear, and delete drawers for projects or categories. Click any clip to put it back on your clipboard. Hosted home: clipyourself.com.

## Repository layout

| Path | What it is |
|---|---|
| `ClipYourself.slnx` | Visual Studio solution (`.slnx` needs VS 2022 17.13+; any VS whose .NET SDK is 10 or newer builds it) |
| `src/ClipYourself.Core` | .NET 10 class library (net10.0) — models, dedup, drawer limits, JSON + blob persistence |
| `src/ClipYourself.Desktop` | WPF sidebar app (net10.0-windows, NAudio for waveforms) |
| `website/` | clipyourself.com landing site — React + TypeScript + Vite, static output |
| `installer/` | WiX v5 MSI installer (self-contained x64, no .NET needed on target) |
| `scripts/` | `build-installer.ps1` — the one-shot release build (app, MSI, portable zip, checksums, site package) |
| `nuget.config` | Pins package restore to nuget.org (see [Building on a new machine](#building-on-a-new-machine)) |
| `docs/` | Research notes (DAW clipboard interop) |
| `extension/` | Parked Chrome side-panel prototype — kept for reference, not part of the solution or product |

## Desktop app (Windows)

Run from Visual Studio (set **ClipYourself.Desktop** as startup project) or:

```powershell
dotnet run --project src/ClipYourself.Desktop
```

- Docks to the right edge as a dark sidebar. By default it's a true Windows **AppBar** that reserves desktop space — other apps (even maximized ones) tile beside it, not underneath. Settings → "Reserve desktop space (dock)" turns this off to float on top instead; when floating, drag the header to move it and 📌 toggles always-on-top.
- **Ctrl+Alt+V** shows/hides the sidebar from anywhere — configurable in Settings (click the hotkey box, press a new combo). Closing/hiding keeps it running; quit from Settings.
- **DAW Bridge**: in Settings, watch the folders your DAW exports to; new audio files are clipped automatically once the DAW finishes writing them (works with Audacity, REAPER, Pro Tools "Export Clips as Files", and anything else that saves to disk).
- Captures clipboard changes automatically: text, images (screenshots or copied image files), copied audio files (with waveform + play/pause + click-to-seek), video files (inline first-frame preview + play), and generic file lists.
- Drag an image out of a browser onto the sidebar and it's **fetched** and stored as a real image (on the clipboard, not just a link). Drag a video in and it's clipped with an inline preview; the file reference copies/drags back out.
- Duplicate copies aren't shown twice — the existing clip just jumps back to the top.
- **Ctrl+V** (or the 📋 button) pastes the clipboard into the current drawer — click a clip in one drawer to copy it, open another, and paste it in.
- ➕ Drawer starts a new drawer and opens its "movie reel" view; while a drawer is open, new copies land in it. Rename by clicking any drawer/session name. Per-drawer max clips / max MB are enforced by evicting the oldest clips.
- 📌 Pin a clip to keep it at the top of its drawer, exempt from auto-eviction.
- 🔍 Search matches text, previews, and file names across every drawer at once; results show which drawer each clip lives in.
- Drag & drop: drop files or text from anywhere onto the sidebar to clip them without copying; drag a clip card onto a drawer row (or the session header) to file it there.
- 🎯 **Type into any field**: drag the 🎯 button (top of the sidebar, or of an open drawer) onto a text box in any app. A focus reticle ("⌨ Type here") wraps the field under the cursor; releasing types the selected text clips (or the clipboard text) as keystrokes — not a paste, so it works in no-paste fields and leaves the clipboard alone. Esc stops a long run.
- **Drag a text clip onto any app's field**: the field lights up with "📋 Paste here" and the drop pastes it (the clip becomes the clipboard, like any paste). Hold **Shift** to switch to "⌨ Type here" and type it instead. Drops elsewhere (Explorer, the desktop) still save the clip as a file.
- Settings → "Save clips between sessions" opts into persistence (JSON + content-addressed blobs under `%LOCALAPPDATA%\ClipYourself`). Turning it off deletes what was saved.

## Building on a new machine

- **SDK**: the projects target .NET 10 (`net10.0` / `net10.0-windows`). Any .NET SDK 10 or newer builds them — an SDK 11 machine works fine and does **not** need the .NET 10 SDK installed. If Visual Studio offers to "upgrade" the projects to a newer framework, decline (or `git checkout` the `.csproj` files): the code and NAudio are only tested on net10.0.
- **WiX installer project**: Visual Studio needs the free [HeatWave](https://www.firegiant.com/products/heatwave/) extension to load `installer/ClipYourself.Installer.wixproj`. Without it the project just shows as unloaded; the app still builds, and `scripts/build-installer.ps1` builds the MSI without Visual Studio.
- **NuGet**: the only external packages are NAudio 2.3.0 (`NAudio` plus `NAudio.Asio`, `.Core`, `.Midi`, `.Wasapi`, `.WinForms`, `.WinMM`) and, for the installer, `WixToolset.UI.wixext` 5.0.2. The repo's `nuget.config` clears machine-level feeds and package-source mappings so restore uses nuget.org only.

### Restore troubleshooting (corporate networks)

- **Feed order doesn't matter.** NuGet queries every configured source in parallel, so one failing feed fails the whole restore — reordering sources won't help. That's why `nuget.config` uses `<clear />`.
- **NU1100 "Unable to resolve 'NAudio (>= 2.3.0)'"** with nuget.org configured usually means a machine-level *package source mapping* routes every package (`*`) to a corporate feed. `nuget.config` resets the mappings too; `dotnet restore -v n` shows which source each package was looked up in.
- **Restore hangs, or fails on download URLs that open fine in a browser.** The network is redirecting nuget.org traffic to an authenticated corporate mirror (download URLs that point at something like `ms-feed-…` rather than `api.nuget.org`). The browser signs in to it automatically; NuGet can't without a credential provider. Fix:
  1. Install the [Azure Artifacts Credential Provider](https://github.com/microsoft/artifacts-credprovider) (its README has the one-line installer and the .NET-tool option).
  2. Run `dotnet restore --interactive` once from the repo root and sign in with your work account when prompted. Later restores — including Visual Studio's — reuse the cached token.
- **Manual fallback (no network access for NuGet at all).** Download the `.nupkg` files in a browser into a folder, e.g. `C:\LocalNuGet`:
  ```
  https://api.nuget.org/v3-flatcontainer/naudio/2.3.0/naudio.2.3.0.nupkg
  https://api.nuget.org/v3-flatcontainer/naudio.asio/2.3.0/naudio.asio.2.3.0.nupkg
  https://api.nuget.org/v3-flatcontainer/naudio.core/2.3.0/naudio.core.2.3.0.nupkg
  https://api.nuget.org/v3-flatcontainer/naudio.midi/2.3.0/naudio.midi.2.3.0.nupkg
  https://api.nuget.org/v3-flatcontainer/naudio.wasapi/2.3.0/naudio.wasapi.2.3.0.nupkg
  https://api.nuget.org/v3-flatcontainer/naudio.winforms/2.3.0/naudio.winforms.2.3.0.nupkg
  https://api.nuget.org/v3-flatcontainer/naudio.winmm/2.3.0/naudio.winmm.2.3.0.nupkg
  https://api.nuget.org/v3-flatcontainer/wixtoolset.ui.wixext/5.0.2/wixtoolset.ui.wixext.5.0.2.nupkg   (installer only)
  ```
  then restore from it once: `dotnet restore src\ClipYourself.Desktop --source C:\LocalNuGet`. That fills the local NuGet cache (`%USERPROFILE%\.nuget\packages`), after which Visual Studio builds offline. (Alternatively, copy those package folders from another machine's `%USERPROFILE%\.nuget\packages`.)

## Windows installer (MSI)

```powershell
.\scripts\build-installer.ps1
```

Publishes the desktop app self-contained (win-x64) and builds `installer/bin/Release/ClipYourself-1.0.7-win-x64.msi` via WiX v5 (restored from NuGet — nothing to install). The MSI installs to Program Files with a Start Menu shortcut, supports major upgrades, and is copied into `website/public/downloads/` for the site's download link. The installer project is in the solution but excluded from normal builds; in Visual Studio it loads with the [HeatWave](https://www.firegiant.com/products/heatwave/) extension.

The same script also writes a portable ZIP and `checksums.txt` (SHA-256) next to the MSI, prunes older-version artifacts, and — when npm is on PATH — builds the site and packages it as `clip-yourself.zip` at the repo root (site + `downloads/`), ready to copy to the web server.

### Releasing a new version

1. Bump the version everywhere it appears: `Version`/`AssemblyVersion`/`FileVersion` in both `.csproj` files, `installer/Package.wxs`, `installer/ClipYourself.Installer.wixproj` (`OutputName`), `website/package.json` (+ lock file), the download names/links in `website/src/components/Download.tsx` and `Hero.tsx`, and this README. `git grep -n "<old version>"` finds them all.
2. Commit, tag `vX.Y.Z`, push — then run `build-installer.ps1` **after** committing, so the exe's version string (`X.Y.Z+<commit>`) names the release commit.
3. Create the GitHub release for the tag by hand (or with `gh` if installed) and attach the MSI, portable ZIP and `checksums.txt` — the site's download section links to it.
4. Deploy `clip-yourself.zip` to the web server.

## Website (clipyourself.com)

```powershell
cd website
npm install
npm run dev     # local preview
npm run build   # static site in website/dist — host anywhere
```

## Status / known limitations

This is a working prototype:

- Waveform decoding covers common formats (mp3/wav/etc. via NAudio); unsupported codecs fall back gracefully.
- A Chrome side-panel extension was prototyped and parked: browsers can't observe the OS clipboard, so it could only capture page-scoped copy events — the desktop app already captures browser copies via the Windows clipboard, making the extension redundant. The code stays in `extension/` for reference.
