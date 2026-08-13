# Release notes — 3.7.0

Released 13 August 2026.

## FastHUD reliability

3.7.0 hardens the Fast-Fold HUD lifecycle:

- one renderer owns a table at a time;
- duplicate HUD processes and windows are refused through cross-platform
  interlocks;
- stale or unowned overlays are removed instead of remaining on screen;
- first-hand statistics and seat rotation are deterministic;
- diagnostics identify the process that currently owns the HUD lock.

The macOS and Windows paths are exercised by deterministic replay and platform
contract tests. CI holds the FastHUD modules at 100% statement and branch
coverage.

## macOS permissions and packaging

The HUD can request or diagnose the permissions it needs from **macOS
Permissions…**:

- **Screen Recording** lets Quartz read poker-table window titles and geometry;
- **Accessibility** lets FPDB inspect seats and position HUD overlays;
- **Automation** allows the System Events fallback to query windows.

Grant the missing permissions in **System Settings → Privacy & Security**, then
restart FPDB. Release builds are Developer ID signed and notarized only when
the repository signing secrets are configured. Otherwise the workflow publishes
an explicit ad-hoc fallback; its privacy grants do not persist reliably across
updates. See [[macOS permissions and Gatekeeper|macOS-permissions-and-Gatekeeper]].

## Privacy-safe issue reports

Every bug report and feature request must state the FPDB version concerned.
Use **Help → About** or provide the exact release tag/commit. Do not attach raw
captures, hand histories, logs or screenshots containing player names, account
identifiers, tokens or local paths.

For a visual issue, prefer the deterministic demo screenshots. If a real table
image is necessary, use the repository's `tools/anonymize_screenshot.py` tool:

```bash
uv run python tools/anonymize_screenshot.py table.png \
  --output table-anon.png \
  --box 120,340,180,22 \
  --box 410,190,180,22
```

The default fill mode permanently removes selected regions and strips image
metadata. It does not find names automatically: inspect the output before
uploading. For captures, publish only the smallest reviewed normalized or
summary output; a capture-only diagnostic is not automatically safe to share.

See the repository's [[privacy-safe issue reporting|https://github.com/jejellyroll-fr/fpdb-3/blob/development/docs/ISSUE_REPORTING.md]].

## Upgrade

No database migration is required from 3.6.x. Back up the database before
upgrading as usual. Windows users should use the PyInstaller directory build;
PyOxidizer is not a supported Windows build path. Source installations require
Python 3.11 or newer. PyOxidizer bundles embed their own CPython 3.10.14.
