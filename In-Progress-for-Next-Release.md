# What's New Since 2.5.1

This document covers everything new since the 2.5.1 release.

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

## Monitor Sidecar Infrastructure

A file-based system for monitors to store auxiliary data alongside crash reports without modifying JSON during crash handling.

### Per-Report Sidecars

Each monitor gets a subdirectory under `<installPath>/Sidecars/<monitorId>/`. Sidecar files are named `<reportID>.ksscr`. Monitors receive a `getReportSidecarPath` callback during `init()` to request sidecar paths, and implement a `stitchReport` callback on `KSCrashMonitorAPI` to merge sidecar data into reports at delivery time (next app launch, safe context). The report store auto-cleans sidecars when reports are deleted.

This is critical for the watchdog monitor, which needs to update report metadata (end-timestamp, task role) while a hang is in progress. Doing ObjC JSON parsing during hang detection would risk deadlocking on the same runtime locks being monitored.

### Per-Run Sidecars

Monitors can also store data that applies to an entire process run rather than a single crash report. Per-run sidecars live at `<installPath>/RunSidecars/<runID>/<monitorId>.ksscr` — one file per process run per monitor.

Monitors receive `getRunSidecarPath` and `getRunSidecarPathForRunID` callbacks. The former provides a path for the current run (creates directories automatically). The latter looks up a previous run's sidecar by run ID (read-only, no directory creation). Run IDs are validated via `uuid_parse()` before path construction to prevent path traversal.

At report delivery time, run sidecars are stitched first, then per-report sidecars, so per-report data can override per-run data. Orphaned run sidecar directories (those with no matching reports) are cleaned up automatically during `kscrs_initialize`.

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

## System Monitor Sidecar

The system monitor (`KSCrashMonitor_System`) has been converted from writing system info inline into crash reports to storing it in an mmap'd run sidecar. System info (device model, OS version, CPU type, memory, disk space, bundle info, etc.) is collected once during install and written to a binary sidecar. At report delivery time, `KSCrashMonitor_SystemStitch` reads the sidecar and produces the `system` JSON section.

This removes a large block of data collection from the crash-time code path. Previously, system info was gathered fresh for every crash report. Now it's collected once at install time and stitched in later from the sidecar — faster, simpler, and safer.

**Key files:** `Sources/KSCrashRecording/Monitors/KSCrashMonitor_System.m`, `Sources/KSCrashRecording/Monitors/KSCrashMonitor_SystemStitch.m`

## Last Exception Backtrace

For NSException crashes, the report now includes a `last_exception_backtrace` section containing the exception's call stack as a proper backtrace with symbolicated frames, binary image references, and compact unwind data. Previously, the exception's stack was only available as raw addresses in the `nsexception` error section. The new backtrace is written in the same format as thread backtraces, so backends can symbolicate it with the same tooling.

**Key files:** `Sources/KSCrashRecording/KSCrashReportC.c`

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
| MetricKit | MetricKit | `true` | `false` | unchanged |
| Profiler | Profiler | `false` | - | unchanged |
| Recrash (crash-in-handler) | Monitor.c | `true` | `false` | `false` |
| Normal exit (UIKit terminating) | Lifecycle observer | - | - | `true` |

**Key rules:**
- When `isFatal = true`, `isCleanExit` must be explicitly set.
- When `isFatal = false`, `isCleanExit` is not set (zero-init, meaningless).
- `cleanShutdown` is only set to `true` by the Lifecycle observer on normal exit, or by the fatal event handler for clean-exit signals (SIGTERM). Dirty crash handlers explicitly set it to `false`. Events that don't interact with the lifecycle sidecar leave it unchanged.
- MetricKit reports crashes from a *previous* run, so it doesn't affect the current run's `cleanShutdown`. Its skeleton report uses `isFatal=0` to avoid mutating lifecycle state; `isFatal`/`isCleanExit` are set in post-processing on the final `CrashError`.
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

**Key files:** `Sources/Monitors/MetricKit/` — `MetricKitMonitor.swift`, `MetricKitMonitor+Subscriber.swift`, `MetricKitRunIdHandler.swift`; `Sources/KSCrashRecording/KSCrashThreadcrumb.h/.m`

## Compact Binary Image Reporting

Reduces crash report size by filtering the `binary_images` array to only include images actually referenced by backtrace frames (plus images carrying `crash_info` sections). Opt-in via `KSCrashConfiguration.enableCompactBinaryImages`.

Typical processes load 300-500 dylibs but a crash references only 10-30. The full `binary_images` array can represent 50-80% of a report. During backtrace writing, each frame's `object_addr` is collected in a `KSReferencedImageSet` (max 512 entries, ~4KB stack). When writing binary images, only referenced images are included. If the set overflows, all images are written as a safety fallback.

Every backtrace frame now includes both `object_addr` and `object_uuid` fields (regardless of compact mode). This enables UUID-based symbolication without consulting the `binary_images` array.

UUID extraction (from `LC_UUID` load command) happens once at image load time and is cached in `KSBinaryImageCache`. The main executable and dyld are pre-cached at init time. `ksbic_getDyldPath()` reads `dyld_all_image_infos->dyldPath` instead of hardcoding `"/usr/lib/dyld"`.

**Key files:** `Sources/KSCrashRecording/KSCrashReportC.c`, `Sources/KSCrashRecordingCore/KSBinaryImageCache.c/.h`

## Async-Safe Monitor Disable

Fixes a crash in the monitor disable path during crash handling. When `kscm_disableAllMonitors()` was called from a signal handler, it attempted to disable all monitors including non-async-safe ones (Memory, Deadlock, Watchdog) whose `setEnabled()` uses ObjC messaging. If the crash occurred while the ObjC runtime lock was held, this caused a recursive lock abort.

Introduces `kscmr_disableAsyncSafeMonitors()` which only disables monitors that declare `KSCrashMonitorFlagAsyncSafe`. Currently only Signal and MachException declare this flag — their `setEnabled()` directly manipulates signal handlers and Mach exception ports (pure C). Non-async-safe monitors are skipped since they don't need cleanup at crash time.

**Key files:** `Sources/KSCrashRecordingCore/KSCrashMonitorHelper.c/.h`, `Sources/KSCrashRecordingCore/KSCrashMonitor.c`

## Sampling Profiler

A lightweight continuous profiler that captures backtraces of a target thread at regular intervals.

Uses a `DispatchSourceTimer` on a high-priority queue. Default interval is 10ms (configurable, minimum 1ms). Samples are stored in a pre-allocated ring buffer sized for a configurable retention window (default 30 seconds). The buffer uses inline tuple storage (no heap allocation per sample) with five concrete sample types: `Sample32`, `Sample64`, `Sample128`, `Sample256`, `Sample512` — corresponding to max frame depth.

Supports concurrent profiling sessions via `beginProfile(named:)` / `endProfile(id:)`. When a session ends, it extracts the overlapping samples from the ring buffer based on monotonic timestamps. Truncated samples (stack deeper than buffer) are discarded.

Report output uses frame deduplication — all unique addresses are symbolicated once, then samples reference frame indices. Written as JSON compatible with KSCrash's report system.

Thread safety via `UnfairLock` (os_unfair_lock). Not async-signal-safe; only used for profiling outside crash handlers.

**Key files:** `Sources/KSCrashProfiler/` — `Profiler.swift`, `Profile.swift`, `Sample.swift`, `Private/Profile.Report.swift`

## Report Swift Target

A pure-Swift library for decoding KSCrash JSON crash reports into strongly-typed `Codable` structs. The top-level type is `CrashReport<UserData>` — generic over a user-provided data type (or `NoUserData` to ignore it). `BasicCrashReport` is a convenience alias for `CrashReport<NoUserData>`.

Covers the full report structure: binary images with UUIDs, crash error details (mach, signal, NSException, C++ exception, hang, deadlock, memory termination, profile), thread state with backtraces and registers, system info, process state, debug info, and recrash reports. `CrashError` includes `isFatal` and `isCleanExit` optional fields matching the report JSON semantics.

Handles version compatibility (v2.x dictionary format and v3.x+ semver strings), dual timestamp formats (microseconds since epoch and ISO 8601), and unknown enum values for forward compatibility. All types conform to `Sendable`.

**Key files:** `Sources/Report/CrashReport.swift`, `Sources/Report/Models/` (26 model files)

## Binary Image Cache and Symbolication Optimizations

A series of performance improvements to address lookup and symbol resolution:

- **Sorted binary search cache** — Address lookups went from O(N) linear scan to O(log N) binary search over a 2048-entry sorted cache. The cache uses lock-free atomic pointer swap for async-signal-safety. ~2.4x faster for typical crash symbolication.

- **Symbol cache** — 2048-entry cache for `Dl_info` results with hit-based eviction. ~250x faster for cached lookups.

- **Single-pass load command scanning** — Previously iterated load commands twice (once for ASLR slide, once for address range). Now computes slide, address bounds, and segment base in one pass. ~20% faster.

- **Early termination** — Symbol table scanning breaks immediately on exact match (distance = 0). ~10-12% faster for exact function address lookups.

- **Symbolication regression fix** (9f65ff3) — The initial optimization included `__PAGEZERO` (vmsize = 4GB, filesize = 0) in address range calculations, causing addresses from system frameworks to match the main executable. Also fixed dyld shared cache address overlaps by storing actual segment ranges instead of bounding boxes.

- **Memory leak fixes** (49df426) — Fixed NSException callstack leak (malloc'd array not returned to caller) and signal stack leak (`ss_sp` not freed on uninstall).

- **Unwind info caching** — `__unwind_info` and `__eh_frame` section pointers cached per image for the new compact unwind/DWARF unwinder.

**Key files:** `Sources/KSCrashRecordingCore/KSBinaryImageCache.c`, `Sources/KSCrashRecordingCore/KSDynamicLinker.c`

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

**Key files:** `Sources/KSCrashRecordingCore/KSCxaThrowSwapper.c`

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

**Key files:** `Sources/KSCrashRecordingCore/KSBacktrace.c`, `Sources/KSCrashRecording/KSCrash+Backtrace.h/.m`

## ARM64 Spurious Frame Fix

Fixed spurious frames after thread entry points (`thread_start`, `_pthread_start`) where compact unwind or DWARF returned stale data with invalid frame pointers. The fix tracks whether the frame pointer was actually restored from unwind info (`framePointerRestored` flag) — only treating FP==0 as end-of-stack when FP was genuinely restored, not when it was passed through unchanged by a frameless function.

## Simulator `os_version` Fix

Fixed `os_version` reporting the host macOS build number instead of the simulator runtime build number. Now correctly queries the simulated OS version when running in a simulator environment.

## visionOS Support

Added `.visionOS(.v1)` to the platform list in Package.swift.

## CI and Infrastructure

- Sanitizer CI (ASan, TSan, UBSan) integrated into PR checks
- Memory leak detection via `leaks` tool with CI workflow
- Clang static analyzer (Infer) analysis on PRs (non-blocking)
- BrowserStack integration for on-device benchmarks
- Namespace check workflow
- Updated CI runners from macos-13 to macos-14
- Security improvements for OpenSSF Scorecard
- Dependency review for license compliance

## Performance Benchmarks

Added `KSCrashBenchmarks` and `KSCrashBenchmarksCold` targets for measuring symbolication, cache lookup, and __cxa_throw installation performance. Results include standard deviation, percentiles (P50/P95/P99), and min/max. Integrated with BrowserStack for on-device runs.
