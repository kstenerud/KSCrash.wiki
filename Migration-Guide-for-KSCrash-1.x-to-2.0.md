This guide provides instructions for migrating from KSCrash 1.x to version 2.0.

## ⚠️ Support and Update Notice

Note that support for Android has been discontinued. Version 1.x will receive critical updates only until September 2025. New features will be exclusive to version 2.x.

## Major Changes Overview

1. **Modular Architecture**: KSCrash is now divided into distinct modules for better organization and flexibility
2. **Configuration-based Setup**: Replaced direct property manipulation with dedicated configuration objects
3. **Swift-First API Design**: Improved naming conventions and type safety throughout the API
4. **Report Store Extraction**: Report management functionality moved to a dedicated `KSCrashReportStore` class
5. **Type-Safe Reports**: Reports now use distinct types, making it easier to differentiate between `Data`, `String`, and `Dictionary`
6. **Installation API Changes**: Updated installation process with clearer error handling
7. **Optional Filters Separation**: Core filters like Doctor and Demangle have been moved to separate modules

## Modular Architecture

KSCrash has been reorganized into a modular structure for better separation of concerns:

### Core Modules

- **Recording** (`KSCrashRecording`): The core module that captures exceptions and errors. It provides the fundamental crash detection functionality.

- **Reporting**:
  - **Filters** (`KSCrashFilters`): Processes crash reports through filtering, combining, and transformation.
  - **Sinks** (`KSCrashSinks`): Handles the final destination of crash reports.
  - **Installations** (`KSCrashInstallations`): Provides pre-configured setups for the crash reporting system.

### Optional Modules

- **DiscSpaceMonitor** and **BootTimeMonitor**: Provide additional monitoring capabilities.
- **DemangleFilter** (`KSCrashDemangleFilter`): Provides demangling for C++ and Swift symbols, now as a separate module.

![Modules](https://github.com/user-attachments/assets/2e40c20e-8fa1-4aac-b3ac-18619ddba832)

### Import Changes

#### SPM Imports

Target names have been simplified for better compatibility:

**Old:**
```swift
import KSCrash_Recording
import KSCrash_Recording_Tools
```

**New:**
```swift
import KSCrashRecording
import KSCrashFilters
import KSCrashSinks
import KSCrashInstallations
import KSCrashDemangleFilter  // Only if needed
```

#### CocoaPods Imports

CocoaPods subspecs are now aligned with SPM targets. For most applications, your imports remain the same:

```swift
import KSCrash
```

## Configuration and Installation

### Singleton Access

KSCrash now operates exclusively as a singleton:

**Old:**
```swift
let ksCrash = KSCrash.sharedInstance()
// or
let ksCrash = KSCrash(basePath: "path")
```

**New:**
```swift
let ksCrash = KSCrash.shared
```

### Configuration

Configuration now uses dedicated objects instead of direct property manipulation:

**Old:**
```swift
if let handler = KSCrash.sharedInstance() {
    handler.monitoring = KSCrashMonitorType(
        KSCrashMonitorTypeMachException.rawValue |
        KSCrashMonitorTypeSignal.rawValue |
        KSCrashMonitorTypeCPPException.rawValue
    )
    handler.deadlockWatchdogInterval = 5.0
    handler.introspectMemory = true
    handler.maxReportCount = 10
}
```

**New:**
```swift
let config = KSCrashConfiguration()
config.monitors = .productionSafe
config.deadlockWatchdogInterval = 5.0
config.enableMemoryIntrospection = true

let storeConfig = CrashReportStoreConfiguration()
storeConfig.maxReportCount = 10
config.reportStoreConfiguration = storeConfig
```

### Installation

The installation process now returns an error instead of a boolean:

**Old:**
```swift
let success = KSCrash.sharedInstance().install()
```

**New:**
```swift
do {
    try KSCrash.shared.install(with: config)
} catch {
    print("Failed to install KSCrash: \(error)")
}
```

## Report Store and Management

### Accessing the Report Store

Report management has been moved to a dedicated `KSCrashReportStore` class:

```swift
let reportStore = KSCrash.shared.reportStore
```

### Managing Reports

**Old:**
```swift
guard let reportIDs = KSCrash.sharedInstance().reportIDs() as? [NSNumber] else { /* handle */ }
let report = KSCrash.sharedInstance().report(withID: reportIDs[0])
KSCrash.sharedInstance().deleteReport(withID: reportIDs[0])
```

**New:**
```swift
guard let reportStore = KSCrash.shared.reportStore else { /* handle */ }
let reportIDs = reportStore.reportIDs
let report = reportStore.report(for: reportIDs[0].int64Value)
reportStore.deleteReport(with: reportIDs[0].int64Value)
```

### Report Cleanup Policy

Configure how reports should be handled after processing:

```swift
reportStore.reportCleanupPolicy = .onSuccess
```

Options include:
- `.never`: Never delete reports automatically
- `.onSuccess`: Delete reports after successful transmission
- `.always`: Always delete reports after attempted transmission

### Sending Reports

The report sending API has been simplified:

**Old:**
```swift
KSCrash.sharedInstance().sendAllReports { reports, completed, error in
    if let error = error {
        print("Error: \(error)")
    } else if !completed {
        print("Sending was not completed")
    } else {
        print("Reports sent successfully")
    }
}
```

**New:**
```swift
reportStore.sendAllReports { reports, error in
    if let error = error {
        print("Error: \(error)")
    } else {
        print("Reports sent successfully")
    }
}
```

**New (Async/Await):**
```swift
do {
    let reports = try await reportStore.sendAllReports()
    print("Reports sent successfully")
} catch {
    print("Error: \(error)")
}
```

## Type-Safe Reports

Reports now use distinct types, making it easier to differentiate between `Data`, `String`, and `Dictionary`:

**Old:**
```swift
if let report = KSCrash.sharedInstance().report(withID: reportID),
   let systemInfo = report[KSCrashField_System] {
    print("System: \(systemInfo)")
}
```

**New:**
```swift
if let report = reportStore.report(for: reportID),
   let systemInfo = report.value[CrashField.system.rawValue] {
    print("System: \(systemInfo)")
}
```

The new API introduces strongly-typed report representations:
- `CrashReportDictionary`: Access structured crash data (`[String: Any]`)
- `CrashReportString`: Get formatted report as plain text (`String`)
- `CrashReportData`: Retrieve serialized crash data via (`Data`)

Each type implements the `CrashReport` protocol with an appropriate typed `.value` property, eliminating the need for casting while providing direct access to the underlying report data in your preferred format.

All implement the `CrashReport` protocol for flexibility.

## Filter Changes

### Key Filter Changes

**KSCrash 1.x** used a flag-based property on the main KSCrash instance to control symbol demangling:

```swift
KSCrash.sharedInstance().demangleLanguages = KSCrashDemangleLanguageAll
```

In **KSCrash 2.0**, two important filters have moved from the core to separate modules:

1. **KSCrashReportFilterDoctor**: Previously included in the core, now part of the `KSCrashFilters` module. This filter adds automated diagnostics to crash reports.
2. **KSCrashReportFilterDemangle**: Previously included in the core, now in its own dedicated module `KSCrashDemangleFilter`. This filter handles symbol demangling for both C++ and Swift.

### Migration to KSCrash 2.0

#### Using `CrashInstallation` (Recommended)

Starting with KSCrash 2.0, `CrashInstallation` automatically includes demangling and diagnostic filtering, making integration simpler:

```swift
// Both filters are enabled by default
installation.isDemangleEnabled = true  // Enable symbol demangling
installation.isDoctorEnabled = true    // Enable automated diagnostics
```

By using an installation class such as `CrashInstallationStandard`, `CrashInstallationEmail`, or `CrashInstallationConsole`, these filters are applied automatically. No manual setup is required, streamlining the process.

#### Using `KSCrash` Directly

For advanced users who need more control, filters must be manually configured when working directly with `KSCrash`:

```swift
import KSCrashDemangleFilter
import KSCrashFilters

// Configure the filter pipeline
let pipeline = CrashReportFilterPipeline(filters: [
    CrashReportFilterDemangle(),  // Handles symbol demangling
    CrashReportFilterDoctor(),    // Adds automated diagnostics
])

// Apply the configured pipeline to the report store
reportStore.sink = pipeline
```

This method provides flexibility while preserving the core functionality that was previously built into KSCrash 1.x.

## Exception Handling

The deprecated `currentSnapshotUserReportedExceptionHandler` has been replaced:

**Old:**
```swift
let handler = KSCrash.sharedInstance().currentSnapshotUserReportedExceptionHandler
```

**New:**
```swift
let exception: NSException = //...
KSCrash.shared.reportNSException(exception, logAllThreads: true)
```

## Removed Installations

The following installation types have been removed in 2.0:
- KSCrashInstallationQuincy
- KSCrashInstallationHockey
- KSCrashInstallationVictory

Use `CrashInstallationStandard` or a custom implementation instead.

## New Features

### Memory Monitoring

KSCrash 2.0 introduces advanced memory monitoring capabilities:

```swift
// In your configuration
config.enableMemoryTermination = true
```

The new `KSCrashAppMemory` class provides detailed memory tracking:
- Memory footprint
- Available memory
- Memory pressure detection
- Memory level states (normal, warning, critical, etc.)

### SIGTERM Monitoring

Optional detection of SIGTERM signals:

```swift
config.enableSigTermMonitoring = true
```

### App State Tracking

The new `KSCrashAppStateTracker` provides detailed application state transition tracking:

```swift
let stateTracker = AppStateTracker.shared
stateTracker.addObserver(self)
```

```swift
func appStateTracker(_ tracker: AppStateTracker, didTransitionTo state: AppTransitionState) {
    // Handle state
}
```

## Conclusion

KSCrash 2.0 represents a significant improvement in structure, type safety, and API design. The new modular architecture provides better separation of concerns, allowing you to include only the functionality you need. While the migration requires code changes, the new architecture provides a more maintainable and robust foundation for crash reporting in your applications.

For detailed API documentation, refer to the header files or the official KSCrash repository.