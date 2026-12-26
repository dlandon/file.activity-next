# Changelog

The **Next** series continues development of the plugin by the original author and focuses on ongoing maintenance, reliability improvements, and compatibility with current Unraid releases.

Development of the plugin will continue with ongoing fixes, enhancements, and maintenance improvements.

## 2026.12.26

### Fixes

- Prevent pressing Enter in Settings from inadvertently restoring defaults.
- Restore activity log downloads on Unraid versions with restricted WebGUI download permissions.
- Correct activity event classification for filenames containing event keywords.
- Correct Recycle Bin event detection for similarly named directories.
- Prevent cleared log entries from reappearing during log trimming.
- Prevent pending reloads from waiting indefinitely when the reload timestamp is removed.
- Prevent overlapping service operations during inotify watch setup.

### Improvements

- Display download progress and report activity log download failures.
- Temporarily disable Start/Stop controls during watch setup and automatically restore them when setup completes.
- Improve service startup, shutdown, and automatic recovery.
- Validate process ownership before signaling or terminating inotify processes.
- Improve error detection and reporting for PID files, locking, and log processing.
- Clean up orphaned inotify processes and temporary log files.
- Simplify Start/Stop button state management while preserving settings dependencies.
- Standardize script formatting and comments.
- Update Help to explain temporary Start/Stop restrictions.


## 2026.12.16

### Fixes and Improvements

- Automatically update service status, inotify watch setup progress, and controls across all tabs.
- Improve share exclusion handling, preserve unavailable share exclusions, and warn when no shares are excluded.
- Correct default settings initialization on fresh installations.
- Improve activity log filtering and reduce duplicate processing.
- Correct the display of filenames containing HTML special characters.
- Add a Refresh button to the Settings page.
- Update Help text and improve UI consistency across all tabs.

## 2026.11.24

### Fixes

- Suppress routine inotify watch messages while preserving watch setup status and errors.
- Wait for the array to be ready before starting File Activity at boot. Continue to restart automatically after plugin updates when the array is running.
- Skip excluded share directories during recursive watch setup to reduce startup time and disk I/O.
- Fix the Exclude Shares dropdown becoming unresponsive after refreshing a log tab and returning to Settings.

## 2026.11.20

### Improved
- Replace the Exclude Shares text field with a checklist of current Unraid shares. Preselect saved exclusions and warn when all shares are excluded.
- Show "Setting up watches…" while inotify initializes and report completion in syslog.
- Create the activity log at startup if it is missing.
- Improve share exclusions so they continue to apply as shares expand to other monitored disks and pools.

### Fixed
- Prevent stale watch status after restarting or stopping inotify.
- Handle unexpected inotify termination so File Activity does not report a stopped watcher as running.
- Match excluded share paths at directory boundaries so similarly named shares remain monitored.

## 2026.11.03

### Improved
- Improve installation validation, extraction failure handling, and bundle cleanup.
- Improve startup and shutdown coordination, preventing installation, updates, or removal after a failed shutdown.
- Replace `at` scheduling with direct delayed startup.

## 2026.10.25

### Improved
- Retry File Activity inotify after a failed configuration reload.

## 2026.09.08

- This release fixes inotify start up issues with delayed start due to inotify watches limit calculations.

### Fixes
- Removed automatic adjustment of the system inotify watch limit. File Activity now uses the system-configured limit and reports when insufficient watches are available so the user can adjust the setting as needed.
- Improved detection and reporting of inotify startup and runtime failures, including inotify watch limit exhaustion.
- Added controlled recovery when the inotify process terminates unexpectedly, while preventing repeated restart attempts when the underlying failure persists.

## 2026.09.01

This release fixes a File Activity inotify restart race condition.

### Fixes
- Improved File Activity process management to prevent the inotify process from failing to restart after configuration changes or rapid stop/start operations.
- The shutdown process now waits for the existing inotify manager to terminate and confirms that its instance lock has been released before starting a new instance. Startup is also verified to ensure the inotify manager has successfully initialized before reporting a successful start.

## 2026.08.05

This release improves support for **Unassigned Devices**, making them integrate more naturally throughout the plugin.

### Improved
- Improved how Unassigned Devices are organized and displayed in the user interface.
- Added full support for Unassigned Device mount points that contain spaces.
- Improved detection and presentation of Unassigned Device shares throughout the plugin for a more consistent experience.

## 2026.07.24

### New Feature
- Added a powerful log filter to both **Share Activity** and **Disk/Pool Activity** logs.
  - Filter using one or more comma-separated search terms.
  - Prefix a term with `!` to exclude matching entries.
  - Supports `*` and `?` wildcards.
  - Filter settings are remembered between sessions.

### Improved
- Refined the activity log interface for a cleaner, more consistent layout.
- Improved filter controls and help text for easier log searching.
- Enhanced responsive layout and alignment across the activity pages.
- Reduced unnecessary page reloads by improving internal update handling.

### Fixes
- Fixed several UI alignment and display issues.
- Improved compatibility across different Next plugins.
- Various code cleanup and internal optimizations for improved reliability and maintainability.

## 2026.06.21

### Fixes
- File Activity inotify would on occasion fail because a folder to be monitored would go unavailable from a lot of UD unmount activity.

## 2026.06.06

### Fixes
- Changed File Activity configuration updates from a full restart to a reload operation.
- Reload requests are now queued and consolidated, with a single reload performed after 10 seconds of inactivity. This prevents excessive reload activity when plugins such as Unassigned Devices generate multiple mount and unmount events in rapid succession.

### Enhancements
- Added a 30-second startup delay during system boot and plugin updates to allow the server and storage configuration to stabilize before File Activity begins monitoring file system activity.

## 2026.05.10

### Fixes
- Conflicts starting File Activity on boot.

## 2026.05.02

### Fixes
- Inotify starting issues on server boot.

## 2026.04.23

### Fixes
- Prevent the file var.ini missing from generating a script error email.
- Delay the start of file activity when booting up.

## 2026.04.06

### Fixes
- Improved overall reliability of File Activity monitoring by addressing logging interruptions and enhancing runtime status visibility

### Notes
- Detailed technical changes are documented in the GitHub release notes
