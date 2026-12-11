# TURBOxENGINE PERFORMANCE

**TURBOxENGINE PERFORMANCE 1.0.0** is a capability checked Android root module by **CJ7xGAMING**. It provides live hardware and system telemetry, reversible storage read-ahead tuning, and opt-in Android GameManager profiles.

The default install is read-only. CPU, GPU, RAM, thermal, battery, display, and I/O information is detected where the kernel and ROM expose it. The module does not force CPU or GPU clocks, voltages, thermal limits, scheduler values, memory policies, or refresh rates. It does not kill background processes.

`config.json` supplies the safe defaults for module switches. `turboxengine.conf` is copied once to `/data/adb/turboxengine_performance/turboxengine.conf` and holds optional per-device overrides for the allowlisted I/O target and game-monitor interval. Edits to that persistent file survive module updates. The module keeps user switches separately in `settings.conf`.

## Compatibility

- ARM64 devices running Android 12 through Android 17 (API 31–37)
- Magisk module installer format, KernelSU, KernelSU Next, and APatch module environments
- AOSP, HyperOS, crDroid, and other ROMs, subject to the kernel and ROM interfaces they expose
- Universal kernel support means capability detection and safe skipping; it does not mean every tuning interface exists on every kernel

The installer requires ARM64 and Android API 31 or later. Newer Android API levels are allowed with a compatibility warning and the same runtime capability checks.

### Root manager interface

KernelSU and APatch can open `webroot/index.html` through their module WebUI bridge. Magisk does not provide a native module WebUI bridge, so the included `action.sh` provides a status/action fallback. The WebUI also reports when it is opened outside a supported root manager instead of inventing device readings.

### Update notifications

`module.prop` points root managers that support module update metadata to the public manifest at `https://raw.githubusercontent.com/Hafiezanarman/TURBOxENGINE_PERFORMANCE/main/update.json`. For each release, update both `version` and the increasing `versionCode` in `update.json`, attach the matching ZIP at its `zipUrl`, and publish the source manifest and changelog to the repository. Existing installations made from an earlier ZIP without `updateJson` need one manual update/reinstall before they can use this update feed. The repository must contain the files and the matching GitHub Release before managers can fetch updates.

## What can change

### Storage read-ahead

The **Apply supported I/O profile** control considers `/sys/block/*/queue/read_ahead_kb`. Its packaged policy is in `system/etc/turboxengine/tweaks.conf`; the allowlisted target values are 32, 64, 96, and 128 KB, with 128 KB as the default. The engine skips device mapper, loop, RAM, and ZRAM devices; skips rotational storage; and only changes writable values below the selected target. It backs up the first value before writing, and restore returns that original value. This is a conservative policy choice, not a guaranteed speedup; workload and storage driver behavior vary.

### Android GameManager

Users add installed package names explicitly. A performance mode is requested only when `cmd game list-modes` lists it and the current mode can be recognized and saved. Restore returns the saved mode. Foreground game detection is disabled by default, checks only the explicit package list, and polls every 15 seconds by default when both **Auto-start** and **Enable foreground game detection** are on. `GAME_MONITOR_INTERVAL_SEC` in `system/etc/turboxengine/tweaks.conf` accepts 15, 30, or 60 seconds; longer intervals reduce polling frequency and delay game detection.

The daemon entry point is packaged at `system/bin/turboxengine-daemon` and is started through the module engine only when those settings are enabled and the package list is nonempty. It stops when either setting is disabled or the module is disabled; no always-on polling service is installed. `common/monitor.sh` remains as a compatibility launcher for the system daemon.

## Screens

1. **Dashboard** — device and manager information, CPU, GPU, memory, battery, and engine state.
2. **Performance Engine** — CPU/GPU/RAM/I/O capability state and the supported storage action.
3. **Live Monitor** — sampled CPU use, available memory, battery, thermal readings, load averages, and battery current/power when exposed.
4. **Gaming Mode** — explicit package list, supported GameManager mode, optional foreground detection, apply and restore controls.
5. **Thermal Guard** — exposed thermal zones, Android thermal service status, and cumulative CPU throttle counters when available. Android thermal protection stays enabled.
6. **System Audit** — kernel, Android, root manager, CPU topology/governors, GPU details, and kernel feature presence.
7. **Backup & Restore** — active saved values and restoration controls.
8. **Settings** — startup, boot I/O profile, logging, debug, game detection, and module information.

“Not exposed” means the device did not provide a readable interface for that field. CPU load and sensor readings are live device data; the module has no benchmark score feature.

## Install

1. Download `TURBOxENGINE_PERFORMANCE-v1.0.0.zip` from Releases or build it from this repository.
2. Install the ZIP from the root manager’s module installer.
3. Reboot once after installation.
4. Open the module card in KernelSU or APatch. In Magisk, use the module Action button or a root shell.
5. The module starts with all optional tuning and background monitoring disabled.

For a Magisk root shell:

```sh
su -c 'sh /data/adb/modules/turboxengine_performance/action.sh status'
su -c 'sh /data/adb/modules/turboxengine_performance/action.sh audit'
su -c 'sh /data/adb/modules/turboxengine_performance/action.sh apply'
su -c 'sh /data/adb/modules/turboxengine_performance/action.sh restore'
```

If the root manager uses a different module directory while an update is pending, use the installed module path shown by that manager.

## Restore and recovery

- Use **Restore** in Performance Engine or **Restore all settings** in Backup & Restore.
- `action.sh restore` stops the optional monitor and attempts to restore backed up values.
- The boot service waits for Android startup, restores stale state from an interrupted session, and only reapplies I/O if both boot optimization and I/O tuning were explicitly enabled.
- Uninstall calls restore before removing the module state directory.
- Backups and settings live at `/data/adb/turboxengine_performance/`; logs default to `/data/local/tmp/turboxengine_performance.log`.
- If a kernel removes or makes a node read-only, the module logs the restore failure and retains that backup for review.

Do not remove the state directory manually while an override is active. Use Restore first.

## Build from source

On Linux with `sh`, `zip`, and `unzip` installed:

```sh
cd TURBOxENGINE_PERFORMANCE
sh build.sh
```

The archive places `module.prop`, installer scripts, `common/`, and `webroot/` at the ZIP root for module-manager installation.

## Project layout

```text
TURBOxENGINE_PERFORMANCE/
├── module.prop
├── update.json
├── customize.sh
├── post-fs-data.sh
├── service.sh
├── uninstall.sh
├── action.sh
├── common/
│   ├── functions.sh
│   ├── detection.sh
│   ├── backup.sh
│   ├── restore.sh
│   ├── engine.sh
│   ├── monitor.sh (compatibility launcher)
│   ├── logger.sh
│   └── api.sh
├── system/
│   ├── bin/turboxengine-daemon (opt-in foreground game monitor)
│   └── etc/turboxengine/tweaks.conf (allowlisted I/O target and daemon interval)
├── webroot/
│   ├── index.html
│   ├── style.css
│   ├── app.js
│   └── assets/ (banner.png, engine-mark.svg)
├── config.json
├── turboxengine.conf
├── README.md
├── INSTALL.md
├── CHANGELOG.md
├── LICENSE
└── build.sh
```

## Repository description

> Capability checked Android root performance module with real device telemetry, reversible storage tuning, Android GameManager profiles, and a dark purple glass WebUI. ARM64 / Android 12–17. By CJ7xGAMING.

## License

MIT. See [LICENSE](LICENSE).
