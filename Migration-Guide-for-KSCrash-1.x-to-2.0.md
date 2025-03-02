# Migration Guide for KSCrash 1.x to 2.0

This guide provides instructions for migrating from KSCrash 1.x to version 2.0.

## Support and Update Notice

Note that support for Android has been discontinued. Version 1.x will receive critical updates only until September 2025. New features will be exclusive to version 2.x.

## Modules

KSCrash is now divided into several public API modules:

- **Recording** (`KSCrashRecording`): This is a core module for crash reporting that captures all exceptions and errors. It can be used on its own.

  - **Optional modules: DiscSpaceMonitor** and **BootTimeMonitor** can be included for extended functionality. These modules are separated from `KSCrashRecording` because they need to capture total disk space or boot time in the crash report, which involves privacy-concerning APIs that Apple might not favor. All you need to do is import these modules via SPM or CocoaPods, and they will work automatically.

- **Reporting**:

  - **Filters** (`KSCrashFilters`): Responsible for processing crash reports, including combining, filtering, and transforming crash report data into different formats for analysis and storage.
    - **Demangling** (`KSCrashDemangleFilter`): Provides demangling for both C++ and Swift symbols.
  - **Sinks** (`KSCrashSinks`): Responsible for handling the final destination of crash reports, including sending reports to servers, logging them to the console, or using any other custom sink implementation.
  - **Installations** (`KSCrashInstallations`): Responsible for setting up and configuring the crash reporting system, including setting up necessary crash report filters and sinks. This is basically how you want to use KSCrash if you don't need custom logic, which can only be implemented at the Recording module level.

![Modules](https://github.com/user-attachments/assets/2e40c20e-8fa1-4aac-b3ac-18619ddba832)

### SPM Imports

Targets have been modularized with simplified names, removing slash symbols to improve compatibility with various build systems. These changes necessitated an update of the imports in the source code:

- **Old Imports**:

  ```swift
  import KSCrash_Recording
  import KSCrash_Recording_Tools
  ```

- **New Imports**: Import the appropriate modules based on the specific targets defined in SPM, such as:

  ```swift
  import KSCrashRecording
  import KSCrashInstallations
  ```

### CocoaPods Imports

CocoaPods subspecs are now aligned 1-to-1 with SPM targets for consistency.

- Nothing has changed for importing KSCrash. Whether you're using non-modular headers, modular headers (`use_modular_headers!`), or frameworks, simply:

  ```swift
  import KSCrash
  ```

## KSCrash Class API

### Overview

`KSCrash` has undergone significant changes to improve its configuration and management. Direct property settings on `KSCrash` have been deprecated in favor of using configuration classes, making initialization and setup more straightforward. Instead of configuring properties directly, use `KSCrashConfiguration` and `CrashReportStoreConfiguration` to manage all related settings.

### Initialization and Configuration

KSCrash now operates as a singleton; multiple instances are not supported, as they are unnecessary. The `basePath` property has been renamed to `installPath` and moved to `KSCrashConfiguration`.

- **Old API**:
  ```swift
  let ksCrash = KSCrash.sharedInstance()
  ```
  or
  ```swift
  let ksCrash = KSCrash(basePath: "path")
  ```

- **New API**:
  ```swift
  let ksCrash = KSCrash.shared
  ```

**Example Configuration**:

Below is an example of configuring `KSCrash` using the new configuration classes:

```swift
let config = KSCrashConfiguration()
config.monitors = .productionSafeMinimal
config.deadlockWatchdogInterval = 5.0
config.enableQueueNameSearch = true
config.enableMemoryIntrospection = true
config.doNotIntrospectClasses = ["SensitiveClass"]
config.addConsoleLogToReport = true
config.printPreviousLogOnStartup = true
config.enableSwapCxaThrow = true

let storeConfig = CrashReportStoreConfiguration()
storeConfig.reportsPath = "/path/to/reports"
storeConfig.appName = "MyApp"
storeConfig.maxReportCount = 10

// Set the report store configuration to the KSCrash configuration
config.reportStoreConfiguration = storeConfig
```

### Installation

To install `KSCrash`, use the updated method:

- **Old API**:
  ```swift
  KSCrash.sharedInstance().install()
  ```
- **New API**: Use `install(with:config)` method to install `KSCrash` with the new configuration object.
  ```swift
  try KSCrash.shared.install(with: config)
  ```

### Report Store and Sending Reports

To manage crash reports, access and configure the report store through `kscrash.reportStore`.

**Accessing the Report Store**:

```swift
let reportStore = KSCrash.shared.reportStore
```

**Configuring Report Cleanup Policy**:

Define how crash reports should be handled after being processed:

```swift
reportStore?.reportCleanupPolicy = .onSuccess
```

**Sending Crash Reports**:

Previously, the crash report sending process used a callback that included a `completed` flag, which could be false without an error. This ambiguity could occur due to non-erroneous conditions such as user cancellation, making it unclear whether the operation had truly failed. The updated API simplifies this by either providing reports or returning an error, leading to clearer code flow and allowing for new, modern syntax.

**Sending Crash Reports**:

- **Old API**:
  ```swift
  KSCrash.sharedInstance().sendAllReports { reports, isCompleted, error in
      // Handle completion
  }
  ```
- **New API**:
  ```swift
  reportStore?.sendAllReports(completion: { success, error in
      // Handle completion
  })
  ```

  Or use the async approach:

  ```swift
  try await reportStore?.sendAllReports()
  ```

### Report Representation Changes

**Old Usage**: Previously, reports were represented as dictionaries in the `KSCrash` class.

```swift
if let report = KSCrash.sharedInstance().report(withID: 12345) {
    // Access report data from dictionary
    if let reportData = report[KSCrashField_System] {
        print("Crash report data: \(reportData)")
    }
}
```

**New Usage**: Now, reports are represented using more explicit types, specifically `CrashReportDictionary` in the `CrashReportStore` class.

```swift
if let report = reportStore?.report(for: 12345) {
    // Access the dictionary value of the report
    if let reportData = report.value[CrashField.system.rawValue] {
        print("Crash report data: \(reportData)")
    }
}
```

This new approach provides structured access to crash data with different `CrashReport` types, making it easier to work with crash reports and reducing the risk of runtime errors:

- **CrashReportDictionary**: Represents a structured dictionary version of the crash report.
- **CrashReportString**: Represents a serialized string version of the crash report.
- **CrashReportData**: Represents a serialized data version of the crash report.

To access the value of a specific crash report, you can use the `value` property of a concrete type like `CrashReportDictionary`, or use the `untypedValue` property if accessing through the `CrashReport` protocol.

## User Reporting and Exception Handling

### User-Reported Exceptions

The API for reporting user exceptions has been updated for clarity and consistency:

- **Old API**:
  ```swift
  KSCrash.sharedInstance().reportUserException(
      "ExceptionName",
      reason: "Something went wrong",
      language: "swift",
      lineOfCode: "let x = y / 0",
      stackTrace: stackTrace,
      logAllThreads: true,
      terminateProgram: false
  )
  ```

- **New API**:
  ```swift
  KSCrash.shared.reportUserException(
      "ExceptionName",
      reason: "Something went wrong",
      language: "swift",
      lineOfCode: "let x = y / 0",
      stackTrace: stackTrace,
      logAllThreads: true,
      terminateProgram: false
  )
  ```

### NSException Reporting

A new API for reporting NSExceptions has been added:

```swift
KSCrash.shared.reportNSException(exception, logAllThreads: true)
```

This method allows for more detailed reporting of NSExceptions, particularly useful when integrating with existing exception handling systems.

## Error Handling and Diagnostics

### Error Domain and Codes

KSCrash 2.0 introduces a formal error domain and structured error codes:

```swift
let error = NSError(domain: KSCrashErrorDomain, code: KSCrashInstallErrorCode.alreadyInstalled.rawValue, userInfo: nil)
```

Common error codes include:
- `KSCrashInstallErrorNone`: No error occurred
- `KSCrashInstallErrorAlreadyInstalled`: KSCrash is already installed
- `KSCrashInstallErrorInvalidParameter`: Invalid parameters were provided
- `KSCrashInstallErrorPathTooLong`: Path exceeds maximum allowed length
- `KSCrashInstallErrorCouldNotCreatePath`: Failed to create necessary directories
- `KSCrashInstallErrorCouldNotInitializeStore`: Failed to initialize report store

### Improved Diagnostics

KSCrash 2.0 includes enhanced diagnostic capabilities:

- **Automated Analysis**: The new `KSCrashReportFilterDoctor` can automatically analyze crash reports to identify common issues and suggest potential solutions.

- **Demangling Support**: The `KSCrashReportFilterDemangle` provides comprehensive demangling for both C++ and Swift symbols, making crash reports more readable.

```swift
// Adding a demangling filter to your pipeline
let demanglingFilter = KSCrashReportFilterDemangle()
let pipeline = KSCrashReportFilterPipeline(filters: [demanglingFilter, /* other filters */])
```

## Installation System Updates

### Using Installations

The installations system has been redesigned to be more consistent and configurable:

- **Old API**:
  ```swift
  let installation = KSCrashInstallationStandard.sharedInstance()
  installation.url = URL(string: "https://your-server.com/crash_report")
  installation.install()
  installation.sendAllReportsWithCompletion { reports, completed, error in
      // Handle completion
  }
  ```

- **New API**:
  ```swift
  let installation = KSCrashInstallationStandard.shared
  installation.url = URL(string: "https://your-server.com/crash_report")

  // Create a configuration
  let config = KSCrashConfiguration()
  // Configure as needed...

  // Install KSCrash with this configuration
  try installation.install(with: config)

  // Send reports
  installation.sendAllReports { reports, error in
      // Handle completion
  }
  ```

### Email Installation

Email installation has been improved with better configuration options:

```swift
let emailInstallation = KSCrashInstallationEmail.shared
emailInstallation.recipients = ["support@example.com"]
emailInstallation.subject = "Crash Report"
emailInstallation.message = "Please find the crash report attached."
emailInstallation.filenameFmt = "crash-report-%d.txt"
emailInstallation.reportStyle = .json

// Install and configure
try emailInstallation.install(with: config)
```

## Advanced Features

### Memory Monitoring

KSCrash 2.0 introduces comprehensive memory monitoring capabilities:

```swift
// Get current memory information
let appMemory = KSCrash.shared.currentAppMemory
print("Memory footprint: \(appMemory.footprint)")
print("Memory remaining: \(appMemory.remaining)")
print("Memory limit: \(appMemory.limit)")
print("Memory pressure: \(appMemory.pressure)")
```

### App State Tracking

The new app state tracking provides detailed information about application lifecycle states:

```swift
// Track app state changes
let stateTracker = KSCrashAppStateTracker.shared
stateTracker.addObserver(with: { state in
    print("App transitioned to state: \(state)")
})
```

## C API Changes

For users working with the C API, several changes have been made:

- **Configuration Structure**: The `KSCrashCConfiguration` structure replaces direct function calls for configuration.

- **Installation**:
  ```c
  // Old API
  kscrash_install("AppName", "/path/to/install");

  // New API
  KSCrashCConfiguration config = KSCrashCConfiguration_Default();
  config.monitors = KSCrashMonitorTypeProductionSafeMinimal;
  // Configure other properties...

  kscrash_install("AppName", "/path/to/install", &config);
  ```

- **Report Store Configuration**:
  ```c
  KSCrashReportStoreCConfiguration storeConfig = KSCrashReportStoreCConfiguration_Default();
  storeConfig.appName = "AppName";
  storeConfig.reportsPath = "/path/to/reports";
  storeConfig.maxReportCount = 10;

  config.reportStoreConfiguration = storeConfig;
  ```

## Conclusion

KSCrash 2.0 represents a significant evolution in the library's architecture and API design. The migration to the new version involves adapting to a more structured configuration approach, updated report handling, and utilizing the new modular system. These changes provide greater flexibility, improved error handling, and enhanced diagnostics capabilities.

By following this migration guide, you should be able to successfully transition your existing KSCrash 1.x implementation to version 2.0, taking advantage of all the improvements and new features available in this major update.
