# Changelog

## v1.0.1 — Banner and Update Notifications (2026-12-12)

- Added a responsive banner to the Dashboard.
- Added `update.json` metadata and connected `module.prop` to the GitHub raw URL for root manager update checks.

## v1.0.0 — Initial Release

### Added
- **Hardware Detection Engine** — Full detection of CPU topology, clusters, governors, EAS/UClamp, GPU vendor/frequencies, RAM/ZRAM, I/O schedulers, storage type, thermal zones, battery status, display refresh rate, and system load
- **CPU Engine** — Safe governor application (schedutil preferred), per-cluster frequency management, EAS/UClamp detection with fallback
- **GPU Engine** — GPU vendor detection (Adreno, Mali, PowerVR), devfreq frequency reading, safe governor application
- **RAM Engine** — Memory pressure monitoring (PSI), ZRAM detection, safe swappiness tuning, KSM enablement, dirty page optimization
- **I/O Engine** — Storage type detection (UFS/eMMC), I/O scheduler detection and application, read-ahead optimization
- **System Engine** — Background process optimization, system load monitoring, thermal status detection, refresh rate detection, battery monitoring
- **Backup & Restore** — Complete sysfs value backup before any modification, one-click restore, full uninstall cleanup
- **Boot Profiles** — Performance, Balanced, and Battery profiles applied at boot via service.sh
- **Dark Purple Glass WebUI** — 8 screens: Dashboard, Performance Engine, Live Monitor, Gaming Mode, Thermal Guard, System Audit, Backup & Restore, Settings
- **Structured Logging** — Log rotation, severity levels (INFO/WARNING/ERROR/DEBUG/SUCCESS), debug mode toggle
- **Multi-Root Support** — Automatic detection of Magisk, KernelSU, KernelSU Next, and APatch
- **Bootloop Prevention** — All sysfs writes validated for existence and writability, error handling throughout

### Safety
- Never disables thermal protection
- Never modifies voltage
- Never forces unsupported kernel parameters
- Never uses fake performance values
- Every optimization is backed up and reversible
