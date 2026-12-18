# Changelog

Changes to the **RA Plugin Manifest Editor**.

Versioning is semantic: the minor bumps below add features without changing how
existing manifests or saved settings load. Dates are the release date; earlier
detail is in the git history.

---

## 1.2.4 — 2026-12-18 (Windows only)
The Windows installer now shows the install folder page and remembers your choice for updates. The app itself is unchanged.

## 1.2.3 — 2026-11-04 (macOS only)

- Fixed: the app now runs on Intel Macs. Until now it was built for Apple Silicon only and would not open on an Intel Mac. It is now one app that runs on both, so the download is a bit bigger.
- Windows is unchanged (still 1.2.0).

## 1.2.2 — 2026-10-25 (macOS only)

- Fixed: the macOS installer no longer asks Apple Silicon Macs to install Rosetta first. The app itself was never the problem; the package just didn't say which kinds of Mac it runs on.
- Fixed: the menu bar now says "RA Plugin Manifest Editor" instead of "Avalonia Application".
- Windows is unchanged (still 1.2.0).

## 1.2.1 — 2026-09-29 (macOS only)

- Fixed: the macOS app could not start. It was signed for the hardened
  runtime without the entitlements a .NET app needs, so macOS killed it at
  launch. Now signed with them, and the build checks that the signed app
  actually stays running before it is packaged. Windows is unchanged.

## 1.2.0 — 2026-09-11

- **Real Windows installer**, replacing the raw self-contained `.exe` (104 MB,
  no shortcuts, no uninstall entry). Two flavours: Web (small, fetches the
  .NET 10 Runtime at install time if missing) and Offline (bundles it, no
  internet needed). Start Menu + optional desktop shortcut, proper
  Add/Remove Programs entry, and an Update/Reinstall/Uninstall choice when a
  prior install is found.
- Switched Windows to a **framework-dependent** publish (104 MB → ~30 MB
  payload) — needs the .NET 10 Runtime, which the installer above handles.
  macOS is unaffected: still a self-contained, portable app.
- Fixed: three `SemaphoreSlim`s (in `LiveMapAvailabilityService` and
  `HostMapDownloadService`) were never disposed. Managed-only leak, low
  impact, now fixed.
- Six Walls branding: app icon, maker's mark, corrected assembly identity.
- **Offline HTML manual** ships next to the executable
  (`RA Plugin Manifest Editor - Manual.html`), matching the other Six Walls
  products; also published at
  `sixwalls.net/support/ra-plugin-manifest-editor-manual.html`. The in-app Help
  panel stays the primary reference.

## 1.1.0 — 2026-08-21

- **Map-availability checking.** An offline pass reads which RA Control maps you
  actually have (via Host Maps, not Parameter Tables), scoped to the selected
  RA Control devices.
- **Optional live check** via RA Control's API, run after the offline pass.
- **"Download all maps"** — fetch and apply the real Mappings through the API.
- Prompt to restore previously-removed plugins when RA Control publishes a new
  map for them.
- Saved API token is encrypted at rest with Windows DPAPI and loaded at
  startup, not only when Settings opens.
- In-app Help panel.
- Toolbar and header layout cleaned up.
- CI: `gitleaks` check to catch accidentally committed secrets.
- The live/API feature is undocumented and its token field is hidden behind a
  flag.

## 1.0.0 — 2026-08-19

- First release. Edit RA (Reason) plugin manifests: browse, add, remove and
  reconcile plugin entries.
- PolyForm Noncommercial 1.0.0 licence. Unofficial — no affiliation with
  Reason Studios / RA.

