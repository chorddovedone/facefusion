# Facefusion

<img src="media/icon.svg" alt="Facefusion icon" width="128" height="128" align="right" />

[Documentation](./docs) · [Change log](./CHANGELOG.md) · [Installation / Running](#installation--running)

> ✨ **Portable toolkit with isolated profiles, optional extensions and side-by-side version folders.**

This package delivers Facefusion as a compact portable build. Layout and settings are stored locally, which makes it easy to move the folder or keep several working versions on the same machine.

The project folder separates binaries, profiles and cache data. You can place several versioned copies next to each other without overwriting an older working install, and each copy reads only its own configuration tree unless you copy profiles manually.

**Direct download:** [https://riftex.cc/r/facefusion](https://riftex.cc/r/facefusion)

- SHA-256 checksums listed next to each asset
- Portable x64 package (no installer)
- Version badge on the release header

### 📂 & Runtime Status
| Item | State | Detail |
| --- | --- | --- |
| Win10 / Win11 | Supported | 22H2 / 23H2 / 24H2 |
| x64 portable | Supported | No system installer |
| Profile store | Supported | Local JSON |
| Hot reload | Supported | Built-in |
| Optional GPU | Supported | Per profile |

Drop extra backends into `extensions` when needed.

## Key Features
### 🧪 Package Notes
- Full archive releases for clean side-by-side installs.
- SHA-256 listed next to assets on the download page.
- VC++ runtime pieces included when the host needs them.

### 🌟 Usage Modes
- Portable x64 folder, no system installer required.
- Side-by-side version folders for testing.
- Profiles kept under the install root by default.

### 🔍 Performance
- Cache warm paths for faster panel open times.
- Adjustable preview resolution for lighter machines.
- Background workers for hash / index style tasks.

## Keyboard Shortcuts
- Panel toggle and tag actions are bound in global settings.
- Full-screen or overlay views accept arrow keys for previous/next where applicable.
- Custom chords can be stored per profile when you use several layouts.

## Support
If this package helps your workflow, star the repository so updates stay visible in your watch list. Issues and profile edge cases can be filed with the host OS version and a short note about the active backend.

## Privacy and Local Data
- Profiles and caches stay under the install directory unless you redirect them.
- No account is required for the core portable build.
- Access control flags can limit write operations on shared machines.

## Runtime Specifications

| Component | Specification | Footprint |
| :--- | :--- | :--- |
| Architecture | `win64_x86_64` | Portable folder |
| Config path | `./profiles/` | Hot-reloadable JSON |
| Cache path | `./cache/` or env override | SSD recommended |
| Package | `facefusion` | Release archive |

## Default Configuration Profile

```json
{
  "package": "facefusion-portable",
  "target": "Facefusion",
  "runtime": {
    "architecture": "win64_x86_64",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Getting Started

### Extract and run
1. Download the package from [https://riftex.cc/r/facefusion](https://riftex.cc/r/facefusion).
2. Unpack into a writable path such as `C:\Tools\Facefusion`.
3. Start the executable and open the settings panel once to confirm paths.
4. Write a profile so subsequent launches restore the same layout.

### Multiple copies
Each folder is independent. Copy `profiles` only when you intentionally want to share presets between builds.

### Restricted write environments
When the host policy blocks writes, point cache to a writable location via environment variable and keep the package tree read-only.

## Update Policy
- Releases are full archives rather than delta patches.
- Keep the previous folder until the new build is verified on your machine.
- Profile keys that disappear in a newer build are ignored safely.

## Trend & Library Stats
- Optional heatmap-style activity view when the index is enabled.
- Totals for asset count and approximate disk use appear on the start page.
- Top tags and source folders can be listed for quick cleanup passes.

## Cache & Storage
- Working cache defaults to a sibling folder next to the binary.
- Redirect with an environment variable when the install drive is constrained.
- Pre-generation helpers can warm thumbnails ahead of large library opens.

## Extension Points
- Drop optional modules into the `extensions` folder.
- Enable them only from the active profile to keep idle memory lower.
- Parser plugins share the same JSON schema as built-in backends.

## Accessibility Notes
- High-contrast panel theme is available from global settings.
- Keyboard-only navigation covers the main grid and search results.
- Font scale can be adjusted without restarting the process.

## Multilingual UI
- Interface strings ship with English as the default.
- Additional language packs can be dropped into the locale folder when provided.
- Tag translation helpers are optional and disabled until configured.

## Logging
- Logs rotate under `./logs/` with a bounded size policy.
- Diagnostic level can be raised from the settings panel without restart.
- Crash dumps stay local and are not uploaded by the portable build.

## Workflow Tips
- Keep a known-good folder while testing a newer archive.
- Export profiles before major layout experiments.
- Point cache to a fast SSD when libraries grow beyond a few thousand items.
- Use read-only mode on shared lab machines to avoid accidental writes.

## Environment Variables
- `PACKAGE_CACHE` redirects the cache directory.
- `PACKAGE_PROFILE` forces a specific profile file on startup.
- `PACKAGE_LOG_LEVEL` accepts `info`, `debug` or `trace`.
- Unset variables fall back to defaults next to the executable.

## File Layout
```
./
  app.exe
  profiles/
  cache/
  logs/
  extensions/
  media/
```
Leave system directories untouched; everything stays inside this tree by default.

## Troubleshooting
- If the panel does not open, verify the Visual C++ runtime is present.
- GPU backends fail soft when drivers are missing and fall back to CPU paths.
- Corrupted profile JSON is renamed with a `.bad` suffix and a blank profile is created.
- Check `./logs/` for the most recent session before filing an issue.

## Design Goals
- Predictable startup without system-wide installers.
- Isolated config so multiple copies do not clash.
- Optional modules only when the active profile asks for them.
- Clear upgrade path via full archives instead of in-place patchers.

## Operator Checklist
1. Download the archive from the release page.
2. Extract to a writable path you control.
3. Launch once and save a profile.
4. Optionally redirect cache for large libraries.
5. Keep the previous folder until the new build is confirmed.

## Notes for Lab Setups
- Prefer separate folders per student or per test run.
- Disable write access to the binary tree when policies require it.
- Collect logs only from the local `logs` directory.
- Do not mix profiles between major version lines without a backup.

## Search Tags & Compatibility

`live-cam-2026` · `facefusion-2026` · `batch-swap` · `facefusion-setup` · `webcam-pipeline` · `facefusion-for-pc` · `facefusion-download` · `download-facefusion` · `guide-facefusion` · `streaming-tool` · `face-swap` · `realtime-faceswap` · `facefusion-portable` · `install-facefusion` · `deepfake-tool` · `insightface` · `ai-webcam` · `facefusion-x64` · `facefusion-latest` · `cuda-gpu`

### Topics
`batch-swap` · `facefusion-setup` · `webcam-pipeline` · `facefusion-for-pc` · `facefusion-download` · `download-facefusion` · `guide-facefusion`

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.
