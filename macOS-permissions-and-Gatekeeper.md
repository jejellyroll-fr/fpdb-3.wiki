# macOS permissions and Gatekeeper

The published macOS application is the PyOxidizer Apple Silicon bundle. FPDB
uses macOS privacy APIs to discover poker-table windows and, for Fast-Fold
tables, to read the players drawn at each seat.

## Permissions

Grant permissions in **System Settings → Privacy & Security**:

| Permission | Used for |
|---|---|
| Screen Recording | Reading poker-table window titles, visibility and geometry through Quartz |
| Accessibility | Reading table contents and seats, and positioning HUD windows |
| Automation | Allowing FPDB to query System Events when the AppleScript fallback is needed |

FPDB does not request microphone access and does not record audio. The **macOS
Permissions…** action in the HUD checks the current state and opens the relevant
settings pane for missing grants. Restart FPDB after changing Accessibility or
Automation; macOS does not apply those grants to an already-running process.

## Signed and ad-hoc builds

When the release secrets are configured, a GitHub Release macOS build is signed
with a stable Developer ID identity, hardened, notarized and stapled. The release
workflow also has an explicit ad-hoc fallback when `MACOS_SIGNING_IDENTITY` is
not provisioned. That fallback is suitable for testing one exact build, but its
privacy identity changes between builds and it may be quarantined by Gatekeeper.

Move the application to `/Applications` before first launch. For an ad-hoc or
non-notarized download, clear quarantine after moving it:

```bash
mv ~/Downloads/fpdb.app /Applications/
xattr -dr com.apple.quarantine /Applications/fpdb.app
```

Do not repeat `tccutil reset All org.fpdb.fpdb3` for normal upgrades of a stable
Developer ID build. Use the reset only when migrating from old ad-hoc builds or
when stale permissions must deliberately be cleared.

See the full repository guide at
[`docs/macos-gatekeeper.md`](https://github.com/jejellyroll-fr/fpdb-3/blob/development/docs/macos-gatekeeper.md).
