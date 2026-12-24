# chromium-android-extension (Chromium 158+)

Modular Android extension compatibility patchset designed to layer cleanly on top of [`NICKZZIN/ungoogled-chromium-android`](https://github.com/NICKZZIN/ungoogled-chromium-android) (`158.0.8127.88-1` and newer) while preserving full de-googling.

> **Legacy Chromium 88 patches:** The original 14 patches from `88.0.4324.182` are preserved untouched on the `legacy-chromium-88` branch.

## Patch Modules (`patches/series`)

| Module | File | Purpose |
| :--- | :--- | :--- |
| **M1** | `Extensions/compat-01-phone-toolbar-and-popups.patch` | Draws `extensions_toolbar_container` in `ToolbarPhone`, adds fallback popup anchor for unpinned extensions (preventing `contents.destroy()`), preserves popups during Android `SelectFileDialog`, scales wide desktop popups to mobile screens, and exposes installed extension actions in the 3-dot app menu. |
| **M2** | `Extensions/compat-02-extension-process-lifecycle.patch` | Keeps `--extension-process` at `ChildProcessImportance.IMPORTANT` to resist Android LMK kills and safely auto-reloads terminated extensions after 3 seconds (with a 30s anti-crash-loop guard). |
| **M3** | `Extensions/compat-03-crx-and-stores-install.patch` | Disables `FILTER_TOUCH_FOR_SECURITY` on the install confirmation modal (unblocking taps under overlays/night filters), makes CRX/`Cr24` install prompts default on Android (keeping `download-as-regular-file` as opt-out), and defaults Desktop UA on Chrome Web Store and Edge Add-ons without reverting `domain_sub_2.list`. |
| **M4** | `Extensions/compat-04-manifest-v2-full.patch` | Returns `MV2DeprecationStatus::kNone` and enables `SharedArrayBuffer` for Android extensions under `ENABLE_EXTENSIONS_CORE`. |
| **M5** | `Extensions/compat-05-saf-unpacked-locales.patch` | Adds a fast-path URI resolver in `VirtualDocumentPath` for external storage SAF trees and fixes `content://` `_locales` validation for **Load unpacked**. |
| **M6** | `Extensions/compat-06-ntp-and-settings-overrides.patch` | Enables `chrome_settings_overrides` on `desktop_android` and lets extension New Tab Page overrides render cleanly on startup and tab restore. |
| **M7** | `Extensions/compat-07-incognito-extensions.patch` | Fixes `tabs_api.cc` null-`tab_list` loop abort, allows OTR `ProcessManager` startup background hosts, and guards `ProfileDestroyer` against destroying OTR profiles with live extension `WebContents`. |
| **M8** | `Extensions/compat-08-webui-mobile.patch` | Responsive toolbar search width and `touch-action: pan-y` in `chrome://extensions` for smooth touch scrolling. |
| **M9** | `Extensions/compat-09-devtools-mobile.patch` | Isolated module enabling `kAndroidDevToolsFrontend` on smartphones (comment out in `patches/series` to disable independently). |

## Usage with `ungoogled-chromium-android`

`build.sh` automatically clones this repository and applies `patches/series` right after `ungoogled-chromium-android/patches`.

To test local edits without pushing first:

```bash
EXT_PATCHES_DIR=/path/to/chromium-android-extension/patches ./build.sh -a arm64 -t chrome_modern_target -p
```
