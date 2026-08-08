# What's New Since 2.5.1

This document covers everything new since the 2.5.1 release.

**Current state:** `2.6.0` (released). [Release notes](https://github.com/kstenerud/KSCrash/releases/tag/2.6.0) · [full diff: `2.5.1...2.6.0`](https://github.com/kstenerud/KSCrash/compare/2.5.1...2.6.0)

## Compact Unwind and DWARF CFI Stack Unwinding

Previously KSCrash relied exclusively on frame pointer (FP) walking to unwind the stack. This fails when code is compiled with `-fomit-frame-pointer`, which is standard for optimized builds and the default in Swift. The result was truncated stack traces that cut off at any frameless function.

KSCrash now implements a three-method fallback chain:

1. **Compact Unwind** — Apple's space-efficient format stored in the `__unwind_info` section of Mach-O binaries. Each function gets a 32-bit encoding that describes how to recover the caller's registers. Uses a hierarchical binary search (first-level page index, then per-page entries) for O(log N) lookup. ARM64 supports FRAME mode (FP/LR pair on stack) and FRAMELESS mode (stack size encoded directly). About 100-200 cycles per frame.

2. **DWARF CFI** — Standard Call Frame Information from `.eh_frame`. Used for complex functions that don't fit compact unwind's encoding. Evaluates CFI instructions to build register recovery rules for each PC address. Supports expressions, state save/restore, and all standard DWARF operations. About 1000+ cycles per frame, but still much better than an incomplete trace.

3. **Frame Pointer** — Traditional FP chain walking as the final fallback.

The unwind info sections are cached by `KSBinaryImageCache` at image load time and accessed atomically during crash handling. All code is async-signal-safe: no allocation, no locks, no ObjC. Safe memory reads via `ksmem_copySafely()` handle access violations gracefully.

Additional robustness improvements:
- NULL page validation rejects addresses <= PAGE_SIZE (catches corrupted return addresses at thread boundaries)
- PC-1 for return address lookups ensures correct unwind encoding
- Frame pointer restoration tracking distinguishes frame-based vs frameless functions
- Stack direction validation detects corrupted frame chains
- Iteration limits (10000) on CFI and expression evaluation as defense against malformed data

Correctness fixes landed during the beta:
- **Link register preserved across fallbacks** — `advanceCursor` emits LR as a frame and then clears `ctx->lr` so a frameless-leaf encoding cannot hand the same value back and duplicate frame [1]. The fallbacks that ran afterwards still set PC from the now-zeroed `ctx->lr`, so a frame whose compact and DWARF lookups both missed continued from address 0, found no image, and degraded to raw frame-pointer walking. The consumed value is now kept in a local.
- **Compact unwind fails at the index sentinel** — the first-level index ends with a sentinel whose `functionOffset` is the end of the last function, so landing on it means the address is past everything the section describes (a `__stubs` address, say). The search clamped to the last real page instead, and the second-level search then returned an entry belonging to an unrelated function.
- **Bounded `eh_frame` reads** — `DW_CFA_def_cfa_expression`, `DW_CFA_expression` and `DW_CFA_val_expression` read an expression length as ULEB128 without checking it against what remains of the section, so an implausible length sent the opcode loop off the end. `ksdwarf_findFDE` had the same shape twice, around the CIE pointer and the CIE length field.
- **Unwind info out-param always written** — `ksbic_getUnwindInfoForAddress` folded "image found" and "room to cache it" into one condition, so once the cache filled it skipped writing `*outInfo` while still returning true. Callers key off the return value alone, so `tryCompactUnwindForPC` read an uninitialized `hasCompactUnwind` off the stack and could pass a garbage section pointer and size to the decoder.

All crash monitors now use `kssc_initWithUnwind()`: Signal, MachException, Deadlock, Watchdog, Memory, and the Backtrace API.

**Key files:** `Sources/KSCrashRecordingCore/Unwind/` — `KSStackCursor_Unwind.c`, `KSCompactUnwind.c`, `KSCompactUnwind_arm64.c`, `KSDwarfUnwind.c`

## Watchdog Monitor

Detects main thread hangs and captures crash reports for watchdog terminations (the `0x8badf00d` kills from the OS).

A high-priority background thread (`QOS_CLASS_USER_INTERACTIVE`) runs a timer every 250ms — matching Apple's hang threshold. When the timer fires, it checks how long the main run loop has been blocked. If the main thread is unresponsive beyond the threshold, it captures a full crash report (all threads, registers, stack traces) and writes it to disk. If the app recovers, the report is deleted. If the OS kills the app, the report survives for the next launch.

The report mimics a SIGKILL with `EXC_CRASH` and exit reason `0x8badf00d`. It includes hang start/end timestamps (monotonic nanoseconds) and the app's task role (foreground/background) at both points.

The monitor was rewritten from ObjC to pure C. Communication uses atomic `enterTime` and `os_unfair_lock` instead of ObjC properties. Instead of rewriting JSON to update hang duration, the watchdog timer writes a 24-byte `KSHangSidecar` struct to a sidecar file on each fire. At next launch, `stitchReport` merges this data into the JSON report.

Key safety properties:
- `enterTime` is `_Atomic uint64_t` loaded exactly once per timer fire
- Sidecar read via `open(O_RDONLY)` (avoids truncation from `mmap`)
- Timer context stored directly on monitor struct (no heap allocation, no UAF)
- `addContextualInfoToEvent` deletes incomplete hang report+sidecar on fatal crash
- Watchdog thread created detached to avoid TSan false positives
- `selfFreeOnExit` read before signaling `threadExitSemaphore` to avoid use-after-free on rapid enable/disable cycles

**Key files:** `Sources/KSCrashRecording/Monitors/KSCrashMonitor_Watchdog.c/.h`, `Sources/KSCrashRecording/Monitors/KSCrashMonitor_WatchdogSidecar.h`, `Sources/KSCrashRecording/Monitors/KSCrashMonitor_WatchdogStitch.m`

## Startup Hang Suppression and Transition State

Extends the Watchdog monitor with app transition state tracking and suppresses non-fatal hang reports that occur during app launch.

### App Transition State

`KSCrashAppTransitionState` defines nine lifecycle states: `Startup`, `StartupPrewarm`, `Launching`, `Foregrounding`, `Active`, `Deactivating`, `Background`, `Terminating`, `Exiting`. The state is tracked by `KSCrashAppStateTracker` via UIKit lifecycle notifications and accessible at any time via `kslifecycle_currentTransitionState()` (atomic load, thread-safe).

### Transition State in Hang Reports

The Watchdog sidecar now stores transition state alongside task role at both hang start and end:

- `startTransitionState` — app lifecycle phase when hang was first detected
- `endTransitionState` — app lifecycle phase when hang ended (or process died)
- `startRole` / `endRole` — Mach task role at each point

These are stitched into reports under the `hang` section as human-readable strings (e.g., `"Launching"`, `"Active"`).

### Suppression Logic

When a hang resolves, `finalizeResolvedHang()` checks whether the hang started during a launch phase:

```c
bool startedDuringStartup = hang.transitionState <= KSCrashAppTransitionStateLaunching;
```

If `startedDuringStartup` is true, the report and sidecar are deleted instead of finalized. This covers three states: `Startup`, `StartupPrewarm`, and `Launching`.

Hangs that start after the app becomes Active (or during Foregrounding, Deactivating, Background) are kept and finalized normally, since those represent genuine responsiveness issues.

If the OS kills the app during a startup hang (before it resolves), the report survives and is stitched as a fatal watchdog termination on next launch. Suppression only applies to recovered hangs.

**Key files:** `Sources/KSCrashRecording/Monitors/KSCrashMonitor_Watchdog.c`, `Sources/KSCrashRecording/Monitors/KSCrashMonitor_WatchdogStitch.m`, `Sources/KSCrashRecording/include/KSCrashAppTransitionState.h`

## Monitor Sidecar Infrastructure

A file-based system for monitors to store auxiliary data alongside crash reports without modifying JSON during crash handling.

### Per-Report Sidecars

Each monitor gets a subdirectory under `<installPath>/Sidecars/<monitorId>/`. Sidecar files are named `<reportID>.ksscr`. Monitors receive a `getReportSidecarPath` callback during `init()` to request sidecar paths, and implement a `stitchReport` callback on `KSCrashMonitorAPI` to merge sidecar data into reports at delivery time (next app launch, safe context). The report store auto-cleans sidecars when reports are deleted.

This is critical for the watchdog monitor, which needs to update report metadata (end-timestamp, task role) while a hang is in progress. Doing ObjC JSON parsing during hang detection would risk deadlocking on the same runtime locks being monitored.

### Per-Run Sidecars

Monitors can also store data that applies to an entire process run rather than a single crash report. Per-run sidecars live at `<installPath>/RunSidecars/<runID>/<monitorId>.ksscr` — one file per process run per monitor.

Monitors receive `getRunSidecarPath` and `getRunSidecarPathForRunID` callbacks. The former provides a path for the current run (creates directories automatically). The latter looks up a previous run's sidecar by run ID (read-only, no directory creation). Run IDs are validated via `uuid_parse()` before path construction to prevent path traversal.

At report delivery time, run sidecars are stitched first, then per-report sidecars, so per-report data can override per-run data. Orphaned run sidecar directories (those with no matching reports) are cleaned up automatically during `kscrs_initialize`.

That cleanup enumerated report IDs into a fixed 512-entry stack buffer, so once more than 512 reports were present the ones past the cap were never scanned, their run IDs were missing from the active set, and their still-referenced sidecars were deleted as orphans. The buffer is now sized to the actual report count. The default `maxReportCount` is 5, so this only bit apps that raised the limit above 512, but when it did the result was silent loss of sidecar data needed to stitch later reports.

### Directory Layout

```
<installPath>/
├── Reports/
│   └── myapp-report-00789abc00000001.json
├── Sidecars/                                          (per-report)
│   ├── Watchdog/
│   │   └── 00789abc00000001.ksscr
│   └── AnotherMonitor/
│       └── 00789abc00000001.ksscr
└── RunSidecars/                                       (per-run)
    └── a1b2c3d4-e5f6-7890-abcd-ef1234567890/
        ├── Lifecycle.ksscr
        ├── System.ksscr
        └── Watchdog.ksscr
```

**Key files:** `Sources/KSCrashRecordingCore/KSCrashReportStoreC.c`, `Sources/KSCrashRecording/KSCrashC.c`, `Sources/KSCrashRecordingCore/include/KSCrashMonitorContext.h`, `Sources/KSCrashRecordingCore/include/KSCrashMonitorAPI.h`

## Per-Process Run ID

A UUID generated once during `kscrash_install()`, stored in a read-only buffer, and included in all crash reports under `report.run_id`. `kscrash_getRunID()` is async-signal-safe (returns pointer to static buffer). The report store skips sending reports whose `run_id` matches the current process — they may still be updated by monitors like the watchdog.

### Run ID Rotation

`kscrash_install()` now persists the run ID to `Data/last_run_id` and reads the previous run's ID on next launch. This lets monitors (Lifecycle, System) find the previous run's sidecar to determine `crashedLastLaunch` and carry forward cumulative counters. `kscrash_getLastRunID()` returns the previous run's UUID or NULL on first launch. UUID validation when reading `last_run_id` from disk prevents path traversal.

**Key files:** `Sources/KSCrashRecording/KSCrashC.c/.h`, `Sources/KSCrashRecording/KSCrashReportC.c`, `Sources/KSCrashRecording/KSCrashReportStore.m`

## Lifecycle Monitor

Replaces the old `KSCrashMonitor_AppState` (which used JSON-based `CrashState.json`) with a new `KSCrashMonitor_Lifecycle` that stores lifecycle data in an mmap'd binary struct via the run sidecar system.

`KSCrash_LifecycleData` is a fixed-layout struct mmap'd to a run sidecar file. The kernel flushes it to disk automatically, so no explicit writes are needed during state transitions. The monitor subscribes to `KSCrashAppStateTracker` to track app lifecycle events (active, background, foreground, terminate).

`cleanShutdown` defaults to `false`; clean exit paths (`willTerminate`, `exiting`) and clean-exit fatal signals (SIGTERM) set it to `true`. Dirty crash handlers (SIGSEGV, SIGABRT, etc.) explicitly set it to `false`. On next launch, `cleanShutdown == false` means the previous run ended abnormally — this is how `crashedLastLaunch` is determined.

At report delivery time, `KSCrashMonitor_LifecycleStitch` reads the binary sidecar and produces the `application_stats` JSON section via the existing `stitchReport` callback.

### What was removed
- `KSCrashMonitor_AppState.c/.h` — the JSON-based state file, its notification-driven updates, and `kscrashstate_notifyAppCrash()`
- The `AppState` struct from `KSCrash_MonitorContext` — lifecycle data is no longer written inline into crash reports
- UIKit notification observers and `+load`/`+initialize` hooks from `KSCrash.m` — the Lifecycle monitor subscribes to `KSCrashAppStateTracker` directly

**Key files:** `Sources/KSCrashRecording/Monitors/KSCrashMonitor_Lifecycle.h/.m`, `Sources/KSCrashRecording/Monitors/KSCrashMonitor_LifecycleStitch.m`

## Task Role Tracking

The Lifecycle monitor now tracks the Mach kernel's `task_role_t` for the process, providing more precise foreground/background classification than UIKit lifecycle events alone.

`kstaskrole_current()` queries the kernel for the current task role (e.g., `TASK_FOREGROUND_APPLICATION`, `TASK_BACKGROUND_APPLICATION`). `kstaskrole_toString()` converts it to a human-readable string for reports.

The task role is updated in two places: (1) on every app state transition observed by the Lifecycle monitor, and (2) by a 1-second heartbeat timer on a `QOS_CLASS_UTILITY` dispatch queue that catches role changes not tied to UIKit notifications. The heartbeat uses `KSSpinLock` to guard the mmap'd sidecar write.

The `taskRole` field in `KSCrash_LifecycleData` is stitched into reports at delivery time, allowing backends to correlate crashes with the kernel-level foreground/background state rather than relying solely on UIKit state which can lag.

**Key files:** `Sources/KSCrashRecording/Monitors/KSCrashMonitor_Lifecycle.h/.m`, `Sources/KSCrashRecording/include/KSTaskRole.h`

## System Monitor Sidecar

The system monitor (`KSCrashMonitor_System`) has been converted from writing system info inline into crash reports to storing it in an mmap'd run sidecar. System info (device model, OS version, CPU type, memory, disk space, bundle info, etc.) is collected once during install and written to a binary sidecar. At report delivery time, `KSCrashMonitor_SystemStitch` reads the sidecar and produces the `system` JSON section.

This removes a large block of data collection from the crash-time code path. Previously, system info was gathered fresh for every crash report. Now it's collected once at install time and stitched in later from the sidecar — faster, simpler, and safer.

**Key files:** `Sources/KSCrashRecording/Monitors/KSCrashMonitor_System.m`, `Sources/KSCrashRecording/Monitors/KSCrashMonitor_SystemStitch.m`

## Resource Monitor

Continuously tracks CPU, memory, thermal state, battery, thread count, and data protection status across the entire process lifetime. All data is stored in a 112-byte mmap'd run sidecar (`KSCrash_ResourceData`) that the kernel flushes automatically, so no explicit I/O happens during normal operation.

Data sources are polled or observed independently:

- **Memory** — `KSCrashAppMemoryTracker` observer. Tracks footprint (bytes used), remaining (bytes until limit), and limit. Classifies pressure and level into four states: Normal, Warn, Urgent, Critical.
- **CPU** — `KSCrashCPUTracker` polls `proc_pidinfo(PROC_PIDTASKINFO)` every 5 seconds. Stores instantaneous user/system permil and a sliding-window average (see CPU State Tracking below). Core count is set once at enable time.
- **Thermal** — `NSProcessInfoThermalStateDidChangeNotification`. Four states: nominal, fair, serious, critical.
- **Battery** (iOS only) — `UIDeviceBatteryLevelDidChangeNotification` and `UIDeviceBatteryStateDidChangeNotification`. Level is 0–100; 255 means unavailable (macOS, simulator, tvOS, watchOS).
- **Low Power Mode** — `NSProcessInfoPowerStateDidChangeNotification`.
- **Data Protection** — `UIApplicationProtectedDataDidBecomeAvailable` / `WillBecomeUnavailable`.
- **Thread count** — read from `proc_pidinfo` alongside CPU data.

Each metric stores a monotonic nanosecond timestamp of its last update (`memoryUpdatedAtNs`, `cpuUpdatedAtNs`, etc.). RunContext uses these to determine which resource area changed most recently before a termination.

All updates go through a `resourceUpdate()` block that holds `os_unfair_lock` for the duration of the write. The sidecar is validated on read by a magic field (`0x6b737273` / `'ksrs'`) and a version byte (currently 1).

At report delivery time, `KSCrashMonitor_ResourceStitch` reads the sidecar and merges resource data into the `report.system` section: memory footprint/remaining/limit, CPU usage and state, battery level and state, thermal state, thread count, and low power mode.

**Key files:** `Sources/KSCrashRecording/Monitors/KSCrashMonitor_Resource.h/.m`, `Sources/KSCrashRecording/Monitors/KSCrashMonitor_ResourceStitch.m`

## CPU State Tracking

Adds sliding-window CPU usage monitoring with three classification states that feed into both non-fatal exception reports and termination detection.

`KSCrashCPUTracker` is an Objective-C singleton that polls `proc_pidinfo(PROC_PIDTASKINFO)` every 5 seconds on a `QOS_CLASS_UTILITY` dispatch queue. Cumulative user/system CPU times (Mach ticks converted to nanoseconds) are stored in a 48-entry ring buffer, providing ~235 seconds of history.

### State Classification

For each poll, the tracker computes the average CPU usage fraction over a sliding window:

- **Normal** — below thresholds
- **Warning** — average usage >= 50% of total CPU capacity sustained over 180 seconds
- **Critical** — average usage >= 80% of total CPU capacity sustained over 60 seconds

The thresholds are derived from Apple's MetricKit CPU exception diagnostics. Classification requires the ring buffer to span the full window duration before triggering (incomplete windows are ignored).

### Resource Sidecar Integration

On each poll, the Resource monitor's CPU observer writes the latest snapshot to the mmap'd sidecar: instantaneous user/system permil, sliding-window average, core count, state, thread count, and (when state > Normal) the CPU time and wall time accumulated in the active window. The `cpuUpdatedAtNs` timestamp lets RunContext determine if CPU was the most recent area of concern before a termination.

### Non-Fatal CPU Exception Reports

When `KSCrashConfiguration.reportsCPUExceptions` is enabled, upward state transitions (normal->warning, warning->critical) emit a non-fatal `EXC_RESOURCE` report. The Mach exception code encodes the resource type (`RESOURCE_TYPE_CPU`), flavor (`FLAVOR_CPU_MONITOR`), observation window, limit percentage, and observed percentage. The main thread is used as the offending thread (CPU pressure is process-wide). All threads are captured for diagnosis.

### Observer System

Block-based observers receive notifications on each poll with a change type bitmask (`State` and/or `Usage`). Observers are stored as weak references to prevent retention cycles.

**Key files:** `Sources/KSCrashRecording/include/KSCrashCPUTracker.h`, `Sources/KSCrashRecording/KSCrashCPUTracker.m`, `Sources/KSCrashRecording/Monitors/KSCrashMonitor_Resource.h/.m`

## RunContext and Termination Detection

RunContext is a shared state aggregator that reads the previous run's sidecars (Lifecycle, Resource, System) and classifies how the process ended. The Termination monitor then uses that classification to inject retroactive crash reports for kills the OS didn't explicitly signal.

### Decision Algorithm

`ksruncontext_init()` runs during startup, after all monitors are enabled and current-run sidecars are populated. It reads the last run ID from `kscrash_getLastRunID()`, loads the three sidecars for that run, and applies a priority-based classification:

1. **No previous run** -> `FirstLaunch` (no report)
2. **Lifecycle definitive flags** (checked first, never overridden):
   - `cleanShutdown == true` -> `Clean` (no report)
   - `fatalReported == true` -> `Crash` (report already exists)
   - `hangInProgress == true` -> `Hang` (report already exists)
3. **System changes** (explain unclean exit without a crash):
   - OS version mismatch -> `OSUpgrade` (no report)
   - App bundle version mismatch -> `AppUpgrade` (no report)
   - Boot timestamp delta > 30 seconds -> `Reboot` (no report)
4. **Resource heuristics** (last observed snapshot before death):
   - `memoryLevel >= Critical` -> `MemoryLimit`
   - `memoryPressure >= Critical` -> `MemoryPressure`
   - `cpuState >= Critical` -> `CPU`
   - `thermalState >= Critical (3)` -> `Thermal`
   - `batteryLevel <= 1%` AND unplugged -> `LowBattery`
5. **Default** -> `Unexplained`

Resource heuristics, `Hang`, and `Unexplained` all produce retroactive reports.

### Report Injection

The Termination monitor's `notifyPostSystemEnable` callback reads `ksruncontext_previousRunContext()` and, for reasons that produce reports, injects a synthetic crash report via `kscrash_addUserReport()`. The report includes:

- Error type `"Termination"` with the reason string
- `isFatal = true`, `isCleanExit = false`
- Synthetic SIGKILL signal for backward compatibility with backends
- Timestamp converted from the most recent resource update (monotonic -> wall clock using the Lifecycle monitor's reference pair)
- The previous run's ID, so the report is associated with the correct session

### Startup Order

The initialization sequence is load-bearing:

1. `kscm_enableMonitors()` — install handlers, create current-run sidecars
2. `kscm_notifyPostMonitorsEnabled()` — populate current-run sidecar data
3. `ksruncontext_init()` — read *previous* run's sidecars, classify termination
4. `kscm_notifyPostSystemEnable()` — Termination monitor injects reports based on RunContext

**Key files:** `Sources/KSCrashRecording/KSCrashRunContext.h/.m`, `Sources/KSCrashRecording/Monitors/KSCrashMonitor_Termination.m`, `Sources/KSCrashRecording/include/KSTerminationReason.h/.c`

## UserInfo Monitor and KSKeyValueStore

A typed key-value store backed by an mmap'd append-only log file, designed for zero-cost crash-time persistence of user-supplied metadata.

### KSKeyValueStore

The storage engine uses a 12-byte file header (magic `0x6b736b76` / `'kskv'`, version, write offset) followed by variable-length records. Each record has a 5-byte header (key length, type byte, value length) followed by key and value bytes. Supported types: String (UTF-8), Int64, UInt64, Double, Bool, Date (nanoseconds since epoch), and Removed (tombstone).

Records are append-only with last-write-wins semantics. Writing a key that already exists appends a new record; the old one becomes dead. Iteration resolves duplicates by scanning forward for superseding records and only invoking callbacks for the final value of each key. Removal writes a tombstone record that overrides any prior value.

When the buffer fills, compaction runs in-place: a temporary buffer is allocated, live records are copied (skipping superseded ones), and the result is written back. If compaction doesn't free enough space, the file is grown via `ftruncate()` + `mmap()` (doubling capacity each time). Both operations run under the caller's lock but never in a crash handler, so `malloc` is safe.

Keys are truncated at 256 bytes and string values at 1024 bytes, both with UTF-8-safe boundary detection via `utf8SafeTruncate()`.

### UserInfo Monitor

The monitor wraps `KSKeyValueStore` with `os_unfair_lock` synchronization. It creates an mmap'd store at `RunSidecars/<runID>/UserInfo.ksscr` during `setEnabled(true)` with a 4KB initial capacity.

Public API is exposed at two layers:

- **C** — `kscrash_setUserInfoString()`, `kscrash_setUserInfoInt()`, `kscrash_setUserInfoDouble()`, `kscrash_setUserInfoBool()`, `kscrash_setUserInfoDate()`, `kscrash_removeUserInfoValue()`
- **Objective-C** — `KSCrash+UserInfo` category with `NSString`/`NSInteger`/`NSDate` wrappers

All setters are no-ops before `kscrash_install()` (store is NULL).

At report delivery time, `KSCrashMonitor_UserInfoStitch` opens the sidecar in read-only mode (heap copy, no mmap), iterates with last-write-wins resolution, and merges the results into the report's `user` section. Tombstones delete keys from the existing user section. If nothing changed, the original report dictionary is returned (no copy).

**Key files:** `Sources/KSCrashRecordingCore/KSKeyValueStore.c/.h`, `Sources/KSCrashRecording/Monitors/KSCrashMonitor_UserInfo.c/.h`, `Sources/KSCrashRecording/Monitors/KSCrashMonitor_UserInfoStitch.m`, `Sources/KSCrashRecording/KSCrash+UserInfo.h/.m`

## Last Exception Backtrace

For NSException crashes, the report now includes a `last_exception_backtrace` section containing the exception's call stack as a proper backtrace with symbolicated frames, binary image references, and compact unwind data. Previously, the exception's stack was only available as raw addresses in the `nsexception` error section. The new backtrace is written in the same format as thread backtraces, so backends can symbolicate it with the same tooling.

An arbitrary Objective-C object throw (`@throw @"..."`) reaches `terminate` through `objc_exception_throw` inside libobjc, a path the `__cxa_throw` interception never sees, so the cached throw-site cursor was never captured for it and could still hold a stale value from an earlier C++ throw on the same thread. That case now recomputes the cursor at terminate time instead of reusing the stale one. The same applies to foreign C++ throws whose `__cxa_throw` was not intercepted.

**Key files:** `Sources/KSCrashRecording/KSCrashReportC.c`, `Sources/KSCrashRecording/Monitors/KSCrashMonitor_CPPException.cpp`

## `is_fatal` / `is_clean_exit` / `cleanShutdown` Semantics

Three fields work together to classify how a process ended. They live at different layers and serve different purposes:

- **`isFatal`** (report field: `is_fatal`) — whether this event killed (or will kill) the process. Fatal events produce crash reports; non-fatal events are informational (user reports, profiler snapshots, standalone hang breadcrumbs).
- **`isCleanExit`** (report field: `is_clean_exit`) — only meaningful when `isFatal = true`. Distinguishes a *clean* process exit (e.g., SIGTERM from the OS during normal app termination) from a *dirty* crash (SIGSEGV, SIGABRT, watchdog kill, etc.). Backends can use this to avoid counting clean exits as crashes. Only written to the report JSON when `isFatal` is true.
- **`cleanShutdown`** (lifecycle sidecar field) — per-run flag that starts `false` and is set to `true` by two paths: (1) the Lifecycle observer when the app reaches a normal exit (`willTerminate` / `exiting`), and (2) the fatal event handler for clean-exit crashes like SIGTERM (via `isCleanExit`). Crash handlers for dirty crashes (SIGSEGV, SIGABRT, etc.) explicitly set it to `false`. On the next launch, `cleanShutdown == false` means the previous run ended abnormally — this is how `crashedLastLaunch` is determined.

### Monitor Event Matrix

The `-` entries mean the field is not set by that event. `unchanged` means the event does not modify `cleanShutdown` — it retains whatever value the lifecycle sidecar already has (defaults to `false`).

| Event | Monitor | `isFatal` | `isCleanExit` | `cleanShutdown` |
|---|---|---|---|---|
| Signal (SIGABRT, SIGSEGV, etc.) | Signal | `true` | `false` | `false` |
| SIGTERM | Signal | `true` | `true` | `true` |
| Mach exception | MachException | `true` | `false` | `false` |
| C++ exception | CPPException | `true` | `false` | `false` |
| NSException (real crash) | NSException | `true` | `false` | `false` |
| NSException (user-reported) | NSException | `false` | - | unchanged |
| Deadlock | Deadlock | `true` | `false` | `false` |
| Watchdog (standalone hang, written) | Watchdog | `false` | - | unchanged |
| Watchdog (unrecovered, SIGKILL) | WatchdogStitch | `true` | `false` | `false` (never set) |
| Watchdog (recovered, stitched) | WatchdogStitch | `false` | - | unchanged |
| User report (terminate) | User | `true` | `false` | `false` |
| User report (non-fatal) | User | `false` | - | unchanged |
| Memory (breadcrumb, current run) | Memory | `false` | - | unchanged |
| Memory (OOM confirmed, stitched) | Memory | `true` | `false` | `false` (never set) |
| Termination (retroactive) | Termination | `true` | `false` | unchanged (never set) |
| CPU exception (non-fatal) | Resource | `false` | - | unchanged |
| MetricKit | MetricKit | `true` | `false` | unchanged |
| Profiler | Profiler | `false` | - | unchanged |
| Recrash (crash-in-handler) | Monitor.c | `true` | `false` | `false` |
| Normal exit (UIKit terminating) | Lifecycle observer | - | - | `true` |

**Key rules:**
- When `isFatal = true`, `isCleanExit` must be explicitly set.
- When `isFatal = false`, `isCleanExit` is not set (zero-init, meaningless).
- `cleanShutdown` is only set to `true` by the Lifecycle observer on normal exit, or by the fatal event handler for clean-exit signals (SIGTERM). Dirty crash handlers explicitly set it to `false`. Events that don't interact with the lifecycle sidecar leave it unchanged.
- MetricKit reports crashes from a *previous* run, so it doesn't affect the current run's `cleanShutdown`. Its skeleton report uses `isFatal=0` to avoid mutating lifecycle state; `isFatal`/`isCleanExit` are set in post-processing on the final `CrashError`.
- Termination monitor injects retroactive reports for the *previous* run, so it doesn't touch the current run's `cleanShutdown`.
- SIGKILL (watchdog timeout) can't be caught, so `cleanShutdown` stays `false` by default — the process never got a chance to set it.

**Key files:** `Sources/KSCrashRecordingCore/include/KSCrashExceptionHandlingRequirements.h`, `Sources/KSCrashRecording/KSCrashReportC.c`, `Sources/KSCrashRecording/Monitors/KSCrashMonitor_Lifecycle.m`, `Sources/KSCrashRecording/Monitors/KSCrashMonitor_WatchdogStitch.m`

## MetricKit Monitor

Integrates Apple's MetricKit framework with KSCrash to receive and process crash diagnostics delivered asynchronously by the OS (hours/days after the crash).

An external monitor plugin (`MetricKitMonitor`) subscribes to `MXMetricManagerSubscriber`, receives `MXDiagnosticPayload` crashes, converts them to KSCrash's report format, and injects them into the report store. Processing flow: receive payload, write skeleton report via C callback, post-process by extracting call stacks, binary images, error info (signal, mach exception, NSException), OS version, and exit codes, attempt run ID decode from threadcrumb, build `BasicCrashReport`, add to report store via `kscrash_addUserReport`.

### Threadcrumb Run ID Correlation

Threadcrumb encodes the KSCrash run ID into a parked thread's call stack so it can be recovered from MetricKit crash reports via symbolication. Each of the 32 hex digits of the run ID maps to a unique function symbol (`__kscrash__A__`, `__kscrash__B__`, etc.). These functions are chained recursively to build a stack that mirrors the message, then the thread parks. The threadcrumb thread runs at `QOS_CLASS_USER_INTERACTIVE` to ensure it appears in MetricKit diagnostic payloads.

On decode, the monitor looks for a thread with exactly 39 frames, extracts the 32 data frames (positions 4-35), computes an XOR-with-rotation hash from the addresses, and looks up a sidecar file (`MetricKit/<hash>.stacksym`) containing the original run ID.

### Plugin Architecture

`KSCrashMonitorAPI` now accepts a `void *context` parameter on every callback. Built-in C monitors pass NULL. External plugins (like MetricKitMonitor) set `context = Unmanaged.passUnretained(self).toOpaque()` to bridge their Swift instance to C callbacks. `KSCrashMonitorPlugin` is a protocol that plugins conform to; apps register plugins via `KSCrashConfiguration.plugins`.

**Key files:** `Sources/KSCrashMonitors/MetricKit/` — `MetricKitMonitor.swift`, `MetricKitMonitor+Subscriber.swift`, `MetricKitRunIdHandler.swift`; `Sources/KSCrashRecording/KSCrashThreadcrumb.h/.m`

## Compact Binary Image Reporting

Reduces crash report size by filtering the `binary_images` array to only include images actually referenced by backtrace frames (plus images carrying `crash_info` sections). Opt-in via `KSCrashConfiguration.enableCompactBinaryImages`.

Typical processes load 300-500 dylibs but a crash references only 10-30. The full `binary_images` array can represent 50-80% of a report. During backtrace writing, each frame's `object_addr` is collected in a `KSReferencedImageSet` (max 512 entries, ~4KB stack). When writing binary images, only referenced images are included. If the set overflows, all images are written as a safety fallback.

Every backtrace frame now includes both `object_addr` and `object_uuid` fields (regardless of compact mode). This enables UUID-based symbolication without consulting the `binary_images` array.

UUID extraction (from `LC_UUID` load command) happens once at image load time and is cached in `KSBinaryImageCache`. The main executable and dyld are pre-cached at init time. `ksbic_getDyldPath()` reads `dyld_all_image_infos->dyldPath` instead of hardcoding `"/usr/lib/dyld"`.

**Key files:** `Sources/KSCrashRecording/KSCrashReportC.c`, `Sources/KSCrashRecordingCore/KSBinaryImageCache.c/.h`

## Stitch Pipeline Refactor

Report delivery was refactored from a multi-pass JSON round-trip to a single decode-encode pass.

### Old Approach

Each stitch callback received a JSON string, decoded it to a dictionary, mutated it, and re-encoded it back to JSON. With fixup + run sidecars + per-report sidecars, a single report read involved ~6 full JSON encode/decode cycles.

### New Approach

1. **Decode once** — raw JSON bytes -> `NSDictionary` at the top
2. **Fixup** — timestamp conversion in-place on the dictionary
3. **Stitch all** — each monitor's callback receives the dictionary, mutates it, and returns a new dictionary (CF Create Rule: +1 retained, caller releases)
4. **Encode once** — final dictionary -> JSON at the bottom

The stitch callback signature changed from `char* stitchReport(const char *json, ...)` to `CFDictionaryRef createStitchedReport(CFDictionaryRef dict, ...)`. Callbacks that make no changes `CFRetain` the input and return it. `NULL` return signals failure.

Finalized reports (those with `report.finalized = true`) skip stitching entirely and return the raw bytes as-is.

The report store file was renamed from `.c` to `.m` to enable ARC for dictionary lifetime management.

**Key files:** `Sources/KSCrashRecording/KSCrashReportStoreC.m`, `Sources/KSCrashRecordingCore/include/KSCrashMonitorAPI.h`

## Non-Fatal Report Finalization

Non-fatal reports (recovered hangs, user reports, CPU exception reports) can now be finalized immediately with live system data instead of waiting until next app launch when the data would be stale.

### Mechanism

`handleException()` in `KSCrashMonitor.c` accepts a `finalize` parameter. When `finalize = true` and `isFatal = false`, after threads are resumed and the exception slot is freed, it calls `kscrs_finalizeReport()`. This runs the full stitch pipeline (fixup -> run sidecars -> per-report sidecars) in normal app context (not signal handler), sets `report.finalized = true`, and writes the result back to disk via atomic rename (write to `.tmp`, then `rename()`).

On the next app launch, the finalized flag tells the report store to skip stitching and return the report as-is. Sidecars are left on disk (inert) and cleaned up when the report is deleted after consumption.

If any stitch callback returns `NULL` during finalization, the operation is aborted and the report is left unfinalized for retry on next launch.

### Recovered Hang Finalization

The Watchdog monitor manages its own finalization path. When the main thread resumes and the hang resolves, `finalizeResolvedHang()` marks the sidecar as recovered (`sidecar->recovered = true`), then calls `kscrs_finalizeReport()` synchronously in the main run loop's `kCFRunLoopBeforeWaiting` observer. The stitch callback transforms the report from crash-style indicators (SIGKILL, EXC_CRASH, 0x8badf00d) to a hang report (`error.type = "hang"`, `isFatal = false`), removing signal/mach/exitReason fields. The run sidecar is then deleted to prevent stale hang data from contaminating later reports in the same process.

### Who Uses Finalization

- **User monitor** — non-fatal user reports (`finalize = true`)
- **NSException monitor** — user-reported exceptions (`finalize = true`)
- **Resource monitor** — CPU state transition reports (`finalize = true`)
- **Watchdog** — manages its own path via `finalizeResolvedHang()` (`finalize = false` to the generic handler)

**Key files:** `Sources/KSCrashRecordingCore/KSCrashMonitor.c`, `Sources/KSCrashRecording/KSCrashReportStoreC.m`, `Sources/KSCrashRecording/Monitors/KSCrashMonitor_WatchdogStitch.m`

## Infrastructure Monitor Classification

Monitors are now classified as either **infrastructure** (always enabled) or **crash detectors** (user-configurable).

### Infrastructure Monitors

Four monitors provide context that every report depends on, regardless of which crash detectors are active:

- **System** — device model, OS version, CPU type, memory
- **Lifecycle** — clean shutdown tracking, app state, task role
- **UserInfo** — user-supplied metadata
- **Resource** — CPU, memory, thermal, battery snapshots

These are force-enabled via a `KSCrashMonitorTypeRequired` mask that is OR'd into the user's monitor selection in `setMonitors()`. Users cannot disable them.

### Crash Detectors

The remaining monitors detect specific crash types and are fully configurable: MachException, Signal, CPPException, NSException, MainThreadDeadlock, UserReported, Zombie, Termination, Watchdog.

### 2.5.1 Compatibility Mask

`KSCrashMonitorTypeCompatible251` provides a convenience mask for users upgrading from 2.5.1 who want the same set of crash detectors without opting into new monitors (Termination, Watchdog). Infrastructure monitors are still force-enabled on top of this mask.

That force-enabling did not actually work until late in the beta. `setMonitors` computed the effective mask (`monitorTypes | KSCrashMonitorTypeRequired`) and stored it, but the registration loop still tested the raw `monitorTypes`, so the infrastructure monitors were only registered when the caller happened to request them explicitly. The loop now tests the effective mask.

**Key files:** `Sources/KSCrashRecording/include/KSCrashMonitorType.h`, `Sources/KSCrashRecording/KSCrashC.c`

## Async-Safe Monitor Disable

Fixes a crash in the monitor disable path during crash handling. When `kscm_disableAllMonitors()` was called from a signal handler, it attempted to disable all monitors including non-async-safe ones (Memory, Deadlock, Watchdog) whose `setEnabled()` uses ObjC messaging. If the crash occurred while the ObjC runtime lock was held, this caused a recursive lock abort.

Introduces `kscmr_disableAsyncSafeMonitors()` which only disables monitors that declare `KSCrashMonitorFlagAsyncSafe`. Currently only Signal and MachException declare this flag — their `setEnabled()` directly manipulates signal handlers and Mach exception ports (pure C). Non-async-safe monitors are skipped since they don't need cleanup at crash time.

**Key files:** `Sources/KSCrashRecordingCore/KSCrashMonitorHelper.c/.h`, `Sources/KSCrashRecordingCore/KSCrashMonitor.c`

## SIGTERM Graceful Handling

SIGTERM is now treated as a fatal but clean exit. In the signal handler, when `sigNum == SIGTERM`:

- `isFatal = true` — monitors are notified and async-safe monitors are disabled
- `isCleanExit = true` — the Lifecycle monitor sets `cleanShutdown = true`
- `shouldRecordAllThreads = false` — no thread suspension
- `shouldWriteReport = false` — no report is written to disk

This means SIGTERM updates the lifecycle sidecar for proper `crashedLastLaunch` accounting (clean shutdown) without producing a crash report or incurring the overhead of suspending threads. On next launch, RunContext sees `cleanShutdown = true` and classifies the previous run as `Clean`.

### Pre-existing `SIG_IGN` Is Honored

The signal monitor no longer replaces a handler that was explicitly set to `SIG_IGN` before KSCrash installed. Previously an app or runtime that deliberately ignores a signal such as `SIGPIPE` would keep running, but KSCrash would intercept the signal and still record a fatal crash report for it. The ignored disposition is now detected up front and left untouched: KSCrash skips installing its handler for that signal.

**Key files:** `Sources/KSCrashRecording/Monitors/KSCrashMonitor_Signal.c`

## Async-Signal-Safe String Conversion

Replaced `snprintf()` in crash-time code paths with two new async-signal-safe functions. `snprintf` acquires locale locks internally (`FLOCKFILE`/`__current_locale()` in Apple's libc), which can deadlock if the crash interrupted a locale operation.

- **`ksstring_uint64ToHex()`** — converts `uint64_t` to hex string with configurable minimum digits and uppercase flag. Builds right-to-left in a 16-byte stack buffer, then copies to output.
- **`ksstring_intToDecimal()`** — converts `int` to decimal string, handling negative numbers via `INT_MIN`-safe conversion. Uses a 12-byte stack buffer.

No allocation, no locks, no libc formatting functions. Both return the number of characters written.

**Key files:** `Sources/KSCrashRecordingCore/KSString.c/.h`, `Sources/KSCrashRecording/KSCrashReportC.c`

## Zombie Monitor Fix

Fixed two issues: an infinite loop in ObjC introspection and improper disable behavior.

`ksobjc_ivarNamed()`, `ksobjc_ivarList()`, and `ksobjc_ivarValue()` could loop forever when encountering classes with NULL `ivars` pointer or zero `entsizeAndFlags`. The fix adds a guard that returns early when either condition is true.

The disable mechanism was also broken: `setEnabled(false)` forced `g_isEnabled` back to `true`. The fix NULLs out `g_zombieCache` instead. The swizzled `dealloc` remains in place permanently (unswizzling is inherently complex and error-prone) but checks for a NULL cache pointer and becomes a no-op. On re-enable, the same cache buffer is reused.

`g_zombieCache` is `_Atomic(Zombie *)` with release on install/disable and acquire on the swizzled `dealloc` reader. The previous `volatile` declaration gave the install handoff no happens-before edge over the dealloc reader path, and a `NULL` store on disable wasn't guaranteed to propagate promptly. Signal-safe because C11 atomics on pointer-sized values are lock-free on the platforms KSCrash targets.

**Key files:** `Sources/KSCrashRecording/Monitors/KSCrashMonitor_Zombie.c`, `Sources/KSCrashRecordingCore/KSObjC.c`

## Sampling Profiler

A lightweight continuous profiler that captures backtraces of a target thread at regular intervals.

`Profiler` and `Profile` are public protocols describing the begin/end/write contract. `TimeProfiler` is the concrete time-sampling implementation, producing `TimeProfile` snapshots. Naming follows Apple Instruments (Time Profiler, Allocations), so a future `AllocationProfiler` slots in next to `TimeProfiler` without reshaping the public surface. `TimeProfileMetrics` (per-sample capture latency percentiles) is carried alongside `TimeProfile` since those numbers only make sense for time sampling.

Uses a `DispatchSourceTimer` on a high-priority queue. Default interval is 10ms (configurable, minimum 1ms). Samples are stored in a pre-allocated ring buffer sized for a configurable retention window (default 30 seconds). Storage is a single concrete `Sample` struct plus a flat `addressPool` of size `capacity * maxFrames`, allocated once in `init`. `maxFrames` is a runtime init parameter (default 128, hard-capped at `KSSC_MAX_STACK_DEPTH`). With defaults this drops ring storage from ~12 MB (the old five-tuple `Sample32`–`Sample512` generic approach) to ~1.5 MB and removes per-sample existential boxing in `TimeProfile.samples`.

Supports concurrent profiling sessions via `beginProfile(named:)` / `endProfile(id:)`. When a session ends, it extracts the overlapping samples from the ring buffer. The window-start lookup binary-searches the ring (logical-index order matches chronological order) in O(log N) rather than scanning the whole prefix, so a 1s profile inside a 30s ring no longer walks 29s of stale slots. The membership rule is "sample's unwind began inside `[startNs, endNs]`": captures whose unwind began before the window opened are excluded even if their end timestamp crosses into it, which also prevents an in-flight capture that publishes after a new profile starts from being attributed to that new profile. Truncated samples (stack deeper than `maxFrames`) are counted separately and discarded.

Per-sample capture path: the sampling queue unwinds into a per-profiler scratch buffer lock-free, then takes the publish lock briefly to `memcpy` into the ring slot and bump indices. Lock hold time per sample drops ~100x versus holding the lock across the full ~100-300µs unwind. Unwind defaults to `KSBacktraceUnwindMethods.fast` (compact unwind + frame pointer fallback, skipping DWARF), which is as accurate as the full chain for Apple-toolchain code at lower per-sample cost. Callers can pass `.full` (compact + DWARF + frame pointer) via the `unwindMethods` init parameter. Timer leeway is `intervalNs / 10` clamped to [10µs, 5ms] rather than a fixed 1ms, so the kernel doesn't coalesce wake-ups at high sampling frequency.

Report output uses frame deduplication — all unique addresses are symbolicated once, then samples reference frame indices. Written as JSON compatible with KSCrash's report system.

Thread safety via `UnfairLock` (os_unfair_lock). Not async-signal-safe; only used for profiling outside crash handlers.

**Key files:** `Sources/KSCrashProfiler/` — `Profiler.swift`, `Profile.swift`, `TimeProfiler.swift`, `TimeProfile.swift`, `Sample.swift`, `Private/TimeProfile.Report.swift`, `Private/TimeProfileMetrics.swift`

## Report Swift Target

A pure-Swift library for decoding KSCrash JSON crash reports into strongly-typed `Codable` structs. The top-level type is `CrashReport<UserData>` — generic over a user-provided data type (or `NoUserData` to ignore it). `BasicCrashReport` is a convenience alias for `CrashReport<NoUserData>`.

Covers the full report structure: binary images with UUIDs, crash error details (mach, signal, NSException, C++ exception, hang, deadlock, memory termination, profile), thread state with backtraces and registers, system info, process state, debug info, and recrash reports. `CrashError` includes `isFatal` and `isCleanExit` optional fields matching the report JSON semantics.

Handles version compatibility (v2.x dictionary format and v3.x+ semver strings), dual timestamp formats (microseconds since epoch and ISO 8601), and unknown enum values for forward compatibility. All types conform to `Sendable`.

The C/ObjC and Swift enum surfaces are kept in lockstep. `KSCrashExcType_Profile` is now defined as a public ObjC constant so consumers using the typed `ExceptionType` enum can reference profile reports, matching the existing `CrashErrorType.profile` mirror. `AppMemoryInfo.memoryLevel` and `memoryPressure` are typed as a new `MemoryState` enum mirroring `KSCrashAppMemoryState` (normal/warn/urgent/critical/terminal) instead of `String?`, and `appTransitionState` is typed as `AppTransitionState` to match the sibling field on `ApplicationStats`. All three follow the same `RawRepresentable` plus `unknown(String)` pattern used elsewhere in the module.

**Key files:** `Sources/KSCrashReportModel/CrashReport.swift`, `Sources/KSCrashReportModel/Models/` (26 model files)

## Binary Image Cache and Symbolication Optimizations

A series of performance improvements to address lookup and symbol resolution:

- **Sorted binary search cache** — Address lookups went from O(N) linear scan to O(log N) binary search over a 2048-entry sorted cache. The cache uses lock-free atomic pointer swap for async-signal-safety. ~2.4x faster for typical crash symbolication.

- **Symbol cache** — 2048-entry cache for `Dl_info` results with hit-based eviction. ~250x faster for cached lookups.

- **Single-pass load command scanning** — Previously iterated load commands twice (once for ASLR slide, once for address range). Now computes slide, address bounds, and segment base in one pass. ~20% faster.

- **Early termination** — Symbol table scanning breaks immediately on exact match (distance = 0). ~10-12% faster for exact function address lookups.

- **Symbolication regression fix** (9f65ff3) — The initial optimization included `__PAGEZERO` (vmsize = 4GB, filesize = 0) in address range calculations, causing addresses from system frameworks to match the main executable. Also fixed dyld shared cache address overlaps by storing actual segment ranges instead of bounding boxes.

- **Memory leak fixes** (49df426) — Fixed NSException callstack leak (malloc'd array not returned to caller) and signal stack leak (`ss_sp` not freed on uninstall).

- **Unwind info caching** — `__unwind_info` and `__eh_frame` section pointers cached per image for the new compact unwind/DWARF unwinder.

- **System monitor reads the cache, not dyld** — `KSDynamicLinker`/`KSBinaryImageCache` are initialized before monitors are enabled during `kscrash_install()`, so the system monitor now collects binary CPU type/subtype/architecture via `ksbic_getAppHeader()` instead of a direct `_dyld_get_image_header(0)` lookup. If the cached app header is unavailable the fields are left unset rather than falling back to dyld.

**Key files:** `Sources/KSCrashRecordingCore/KSBinaryImageCache.c`, `Sources/KSCrashRecordingCore/KSDynamicLinker.c`, `Sources/KSCrashRecording/Monitors/KSCrashMonitor_System.m`

## Lock-Free Atomic userInfoJSON

Replaced the previous thread-unsafe access pattern for `userInfoJSON` with a `KSSpinLock` using Test-and-Test-and-Set (TTAS) with acquire/release memory ordering. Normal threads use unbounded spin with `usleep` for efficiency. The crash handler uses bounded spin (50K iterations max) to avoid indefinite blocking if the lock holder was suspended during the crash.

**Key files:** `Sources/KSCrashRecordingCore/KSSpinLock.c/.h`

## __cxa_throw Swapper Upgrades

Major refactoring of C++ exception interception:

- Thread safety via C11 atomics and a pre-allocated 2048-slot array (replacing dynamic realloc)
- Lock-free dyld access via `ksbic_getImages()` instead of `_dyld_image_count()` (which holds dyld's internal locks)
- Hooks into `dyld_all_image_infos` notification instead of deprecated `_dyld_register_func_for_add_image`
- Single-pass Mach-O iteration, deferred `mprotect` (per-page), cached page size via `pthread_once`
- Fallback `__cxa_throw` pointer for concurrent reset scenarios
- Cold path 2-4x faster (1.2ms to 0.55ms)

The C++ monitor now discriminates on NSException *and its subclasses* rather than NSException alone. Those are left to flow through `objc_terminate()` / `NSSetUncaughtExceptionHandler` so the NSException monitor reports them; arbitrary Objective-C object throws are not handled by `NSSetUncaughtExceptionHandler`, so the C++ monitor still reports those itself.

**Key files:** `Sources/KSCrashRecordingCore/KSCxaThrowSwapper.c`, `Sources/KSCrashRecording/Monitors/KSCrashMonitor_CPPException.cpp`

## PAC Handling

Replaced hardcoded PAC stripping mask (`0x0000000fffffffff`) with `ptrauth_strip()` from `<ptrauth.h>`. Future-proof against Apple changing the Pointer Authentication Code format.

Additionally, when an arm64 binary runs on arm64e hardware and calls arm64e libraries, return addresses contain PAC bits but `ptrauth_strip` is a no-op on arm64 builds. Added manual stripping using a 47-bit mask for this case.

## KSCrashReportFixer Conversion

Converted symbol fixing logic from 315 lines of C to 185 lines of Objective-C using Foundation. Better detection of redacted symbols (`_mh_execute_header` placeholders), correct leading underscore stripping, and cleaner JSON handling via `KSJSONCodec`.

**Key files:** `Sources/KSCrashRecording/KSCrashReportFixer.m`

## OOM Handling and Memory Monitor Safety

- Replaced `os_unfair_lock` with `KSSpinLock` for crash handler contexts
- Bounded locking via `_ks_memory_update_with_bounded()` to avoid spinning forever if lock holder was suspended
- Proactive OOM detection: writes breadcrumb when memory reaches urgent level (rate-limited to every 5 seconds), survives process termination and gets promoted to crash report on next launch
- Memory pressure dispatch source moved to heartbeat queue (not main queue)

**Key files:** `Sources/KSCrashRecording/Monitors/KSCrashMonitor_Memory.m`

## Backtrace Truncation Detection

Added `WithTruncation` variants of backtrace capture that set a bool output indicating if the stack was deeper than the buffer. New `KSCrash+Backtrace` Objective-C category exposes backtrace capture and symbolication as instance methods on `KSCrash.shared`. The profiler uses this to discard truncated samples.

**Key files:** `Sources/KSCrashRecordingCore/KSBacktrace.c`, `Sources/KSCrashRecording/include/KSCrash+Backtrace.h`, `Sources/KSCrashRecording/KSCrash+Backtrace.m`

## Stack Overflow Detection on the Cursor

`crash.threads[].stack.overflow` is consumed as "the stack overflowed", but it was written from the stack cursor's give-up flag, which only says the walk hit its configured depth limit. That limit varied by path: 512 for the crashed thread of a signal or Mach crash, 150 everywhere else, so the same stack answered differently depending on which code path produced the cursor. The verdict now lives on the cursor itself, set when the walk crosses the 150-frame threshold regardless of the configured limit, so every path agrees and the stack-overflow diagnosis can actually fire for crashed threads. The unused per-context precomputation (`KSMachineContext.isStackOverflow` and `ksmc_getContextForThreadCheckingStackOverflow`) is removed.

**Key files:** `Sources/KSCrashRecordingCore/KSStackCursor_Backtrace.c`, `Sources/KSCrashRecordingCore/Unwind/KSStackCursor_Unwind.c`, `Sources/KSCrashRecording/KSCrashReportC.c`

## Swift Async Stack Traces

Opt-in `enableSwiftAsyncStackTraces` switches current-thread capture paths (C++ throw-site and handler cursors, user-reported fallbacks, current-thread `captureBacktrace` calls) to `backtrace_async()`, which stitches Swift async continuation frames into the backtrace. When `backtrace_async()` is unavailable at build or run time, capture falls back to `backtrace()`.

**Key files:** `Sources/KSCrashRecordingCore/KSStackCursor_SelfThread.c`, `Sources/KSCrashRecording/include/KSCrashConfiguration.h`

## ARM64 Spurious Frame Fix

Fixed spurious frames after thread entry points (`thread_start`, `_pthread_start`) where compact unwind or DWARF returned stale data with invalid frame pointers. The fix tracks whether the frame pointer was actually restored from unwind info (`framePointerRestored` flag) — only treating FP==0 as end-of-stack when FP was genuinely restored, not when it was passed through unchanged by a frameless function.

## ARM64 Async Continuation Symbolication Fix

`backtrace_async()` reports Swift async continuation addresses biased by +1, so the conventional step back to the call instruction lands inside the continuation funclet. The arm64 detag macro masked the low bits off before subtracting 1, applying the step back twice, so every async caller frame symbolicated to the symbol preceding its funclet with a large bogus offset. The redundant mask is removed (tag and PAC bits are already stripped by `kscpu_normaliseInstructionPointer`), and the logic is folded into `kssymbolicator_callInstructionAddress()` so production and tests exercise the same path.

**Key files:** `Sources/KSCrashRecordingCore/KSSymbolicator.c`

## Simulator `os_version` Fix

Fixed `os_version` reporting the host macOS build number instead of the simulator runtime build number. Now correctly queries the simulated OS version when running in a simulator environment.

## visionOS Support

Added `.visionOS(.v1)` to the platform list in Package.swift.

## Nonatomic-Property Race Diagnosis

Apple's Objective-C runtime in Xcode 26 has synthesized nonatomic setters briefly store the sentinel `0x400000000000bad0` (`0xbad0` on 32-bit watchOS) while swapping the ivar, so a thread reading the property without synchronization can fault on it. A bad-access crash at that address is a strong signal of a thread-safety bug on a nonatomic property, so KSCrashDoctor now recognizes the sentinel and says so specifically instead of reporting a generic garbage pointer.

**Key files:** `Sources/KSCrashFilters/KSCrashDoctor.m`

## Queue Name Buffer Guard

`ksthread_getQueueName` narrowed its length with `MIN(length, bufLength - 1)` and then cast to `size_t`, so a `bufLength` of 0 underflowed to `SIZE_MAX`: the copy ran unbounded past the caller's buffer and the terminator was written at `buffer[-1]`. Not reachable from the in-tree caller, which passes `sizeof(buffer)`, but the function is public in `KSThread.h` with no documented minimum. Non-positive lengths are now rejected up front.

**Key files:** `Sources/KSCrashRecordingCore/KSThread.c`

## CI and Infrastructure

- Sanitizer CI (ASan, TSan, UBSan) integrated into PR checks
- Memory leak detection via `leaks` tool with CI workflow
- Clang static analyzer (Infer) analysis on PRs (non-blocking)
- BrowserStack integration for on-device benchmarks
- Namespace check workflow
- Updated CI runners from macos-13 to macos-14
- Security improvements for OpenSSF Scorecard
- Dependency review for license compliance
- Public-API breaking-change gate via `swift-api-digester`: PR CI diffs each public Swift module's API against the base branch and fails the run on a hard break (removed declaration, narrowed signature, etc.), so source-breaking changes can't land into a minor release without being explicit. The gate runs only against stable bases (`master` and `release/*`), since the integration branch is where deliberate breaking work lands

## Performance Benchmarks

Added `KSCrashBenchmarks` and `KSCrashBenchmarksCold` targets for measuring symbolication, cache lookup, and __cxa_throw installation performance. Results include standard deviation, percentiles (P50/P95/P99), and min/max. Integrated with BrowserStack for on-device runs.

Sampling-profiler benchmarks publish per-sample capture latency through a custom `XCTMetric` (`kscrash.profiler.persample_avg`) sourced from `TimeProfileMetrics`, so the measure block can `Thread.sleep` long enough for the sampler to fire without wall-clock time being dominated by the sleep. On real iOS/tvOS devices the suite asserts that at least one sample was captured per iteration, so a sampler regression fails loud instead of rendering as a tiny wall-clock value.
