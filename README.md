# TURBOxENGINE PERFORMANCE

**Version:** 1.0.1
**Author:** CJ7xGAMING
**License:** GPL-3.0

---

## Overview

TURBOxENGINE PERFORMANCE is a production-quality Android performance optimization module that provides real, measurable, and fully reversible kernel-level optimizations with a premium Dark Purple Glass WebUI.

### Key Principles

- **Real telemetry only** — No fake benchmarks, no hardcoded specs
- **Hardware-aware** — Detects actual CPU/GPU/RAM/I/O capabilities before applying changes
- **Fully reversible** — Every optimization is backed up before modification
- **Safe by default** — Never disables thermal protection, never modifies voltage, never forces unsupported parameters
- **Bootloop prevention** — All sysfs writes are validated and wrapped in error handling

---

## Compatibility

| Feature | Support |
|---------|---------|
| Magisk Official | ✅ |
| KernelSU / KernelSU Next | ✅ |
| APatch | ✅ |
| ARM64 | ✅ |
| Android 12–17 | ✅ |
| AOSP, HyperOS, crDroid, etc. | ✅ |

---

## Module Structure

```
TURBOxENGINE_PERFORMANCE/
├── module.prop              # Module metadata
├── customize.sh             # Installation script
├── service.sh               # Boot service (applies optimizations)
├── post-fs-data.sh          # Early boot initialization
├── uninstall.sh             # Uninstall cleanup + restore
├── action.sh                # WebUI action trigger
├── common/
│   ├── functions.sh         # Core utility functions
│   ├── detection.sh         # Hardware & environment detection
│   ├── backup.sh            # System state backup
│   ├── restore.sh           # System state restore
│   └── logger.sh            # Structured logging
├── system/                  # System overlay (reserved)
├── webroot/
│   ├── index.html           # WebUI entry point
│   ├── style.css            # Dark Purple Glass theme
│   ├── app.js               # WebUI application logic
│   └── assets/              # Static assets
└── README.md
```

---

## Installation

### Prerequisites
- Rooted Android device (Magisk, KernelSU, or APatch)
- ARM64 architecture
- Android 12 or higher

### Steps

1. Download `TURBOxENGINE_PERFORMANCE-v1.0.1.zip`
2. Open your root manager (Magisk / KernelSU / APatch)
3. Go to Modules → Install from storage
4. Select the ZIP file
5. Wait for installation to complete
6. Reboot your device

### Post-Installation

After reboot:
- Open the root manager → Modules
- Tap on TURBOxENGINE PERFORMANCE
- Open WebUI to configure optimizations

---

## WebUI Screens

| Screen | Description |
|--------|-------------|
| **Dashboard** | Device info, CPU/GPU/RAM/Battery status, module status |
| **Performance Engine** | Configure and apply CPU/GPU/RAM/I/O optimizations |
| **Live Monitor** | Real-time CPU, RAM, battery, thermal, and system load monitoring |
| **Gaming Mode** | Gaming profiles, game detection, per-game configuration |
| **Thermal Guard** | Temperature monitoring, throttling detection (never disables protection) |
| **System Audit** | Full hardware/kernel/feature inventory |
| **Backup & Restore** | Create, restore, and manage system backups |
| **Settings** | Auto-start, boot profile, logging, debug, about |

---

## Engine Details

### CPU Engine
- Detects CPU topology, clusters, governors, EAS/UClamp support
- Applies only supported governors (schedutil preferred)
- Per-cluster frequency optimization
- Safe fallback to default if unsupported

### GPU Engine
- Detects GPU vendor (Qualcomm Adreno, ARM Mali, Imagination PowerVR)
- Reads available frequencies from devfreq
- Never forces unsupported GPU settings
- Preserves vendor-specific driver behavior

### RAM Engine
- Monitors memory usage and pressure (PSI)
- Detects ZRAM configuration
- Safe swappiness tuning
- KSM enablement when available
- Dirty page ratio optimization

### I/O Engine
- Detects storage type (UFS/eMMC)
- Reads available I/O schedulers
- Applies mq-deadline or bfq based on profile
- Read-ahead optimization

### System Engine
- Background process management
- System load monitoring
- Thermal status detection
- Refresh rate capability detection
- Battery and power monitoring

---

## Safety Guarantees

| Guarantee | Implementation |
|-----------|---------------|
| No thermal disable | Thermal zones are read-only monitored, never modified |
| No voltage changes | No voltage-related sysfs paths are touched |
| No fake values | All telemetry read from real sysfs/proc files |
| Reversible | Full backup before any modification |
| Bootloop prevention | All writes validated; service.sh has error handling |
| Idempotent | Scripts can run multiple times safely |
| Minimal battery | No persistent background services; boot-time only |

---

## Logging

Logs are stored at:
```
/data/adb/turboxengine/logs/turboxengine.log
```

Log rotation at 512KB. Debug logging can be enabled in Settings.

---

## Uninstall

To uninstall:
1. Open root manager → Modules
2. Remove TURBOxENGINE PERFORMANCE
3. The uninstall script automatically restores all backed-up system settings
4. Reboot

---

## Changelog

### v1.0.1 (2026-12-12)
 - Added a responsive Dashboard banner.
 - Added root manager update notifications through `update.json`.

### v1.0.0 (2026-01-01)
- Initial release
- Full hardware detection engine (CPU, GPU, RAM, I/O, Thermal, Battery)
- 8-screen Dark Purple Glass WebUI
- Boot-time optimization with 3 profiles (Performance, Balanced, Battery)
- Complete backup/restore system
- Magisk, KernelSU, APatch compatibility
- Android 12–17 support

---

## Author

**CJ7xGAMING**

Repository: [TURBOxENGINE-PERFORMANCE](https://github.com/CJ7xGAMING/TURBOxENGINE-PERFORMANCE)
