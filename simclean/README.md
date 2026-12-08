# maintenance-scripts

## simclean

iOS Simulator disk usage report and cleanup. Requires Xcode and `jq`
(`/usr/bin/jq` ships with macOS 15+).

```bash
$HOME/src/maintenance-scripts/simclean                 # read-only report
$HOME/src/maintenance-scripts/simclean -v              # also list never-booted devices
$HOME/src/maintenance-scripts/simclean clean leftovers duplicates --dry-run
$HOME/src/maintenance-scripts/simclean clean runtimes --days 30
```

The report covers:

- Disk usage of runtimes, devices, XCTest clones, dyld caches and logs, plus
  DerivedData for context.
- Installed runtimes with build, size, last use, device count, and whether the
  selected Xcode uses it.
- Devices sorted by size with last boot, and flags for duplicate, unavailable
  and unused.
- DeviceSupport folders checked against paired physical devices
  (`xcrun devicectl list devices`).
- Leftovers that `simctl` does not clean: orphaned device folders and logs,
  stopped XCTest clones, and dyld caches for removed runtimes or old macOS builds.

Clean targets:

| Target | Deletes |
|---|---|
| `leftovers` | Unavailable devices, stopped XCTest clones, orphaned device folders and logs, stale dyld caches (sudo) |
| `duplicates` | Extra devices with the same model and runtime; keeps the most recently used one |
| `devices` | Devices not booted in `--days` (default 90). Never-booted devices count from creation date |
| `runtimes` | Outdated runtimes, or ones unused for `--days`. Never the runtime the selected Xcode uses |
| `device-support` | Xcode DeviceSupport folders a paired physical device has updated past, plus folders for unpaired devices (or the old model-less format) untouched for `--days`. Never a version a paired device still runs |

`clean` prints the plan and asks before deleting. `--dry-run` stops after the
plan and `--yes` skips the prompt. Booted devices are never touched. Deleted
runtimes have to be downloaded again from Xcode > Settings > Components.
