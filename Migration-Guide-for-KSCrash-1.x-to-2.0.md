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

- For Podfiles with non-modular headers, nothing changed:

  ```swift
  import KSCrash
  ```

- For modular headers (using `use_modular_headers!`) or frameworks:

  ```swift
  import KSCrashRecording
  import KSCrashInstallations
  ```

## KSCrash Class API

### Initialization and Configuration

- Direct property configurations in `KSCrash` have been deprecated. Instead, use `KSCrashConfiguration` for all configurations.
- **Initialization**:
  - Old: `KSCrash.sharedInstance()` or `KSCrash(basePath: "path")`
  - New: `KSCrash.shared`

Example:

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
```

### Report Store Configuration

- `KSCrashReportStoreConfiguration` for report storage settings:
  - `reportsPath`
  - `appName`
  - `maxReportCount`

### Installation

- **Old API**: `kscrash.install()`
- **New API**: Use the `installWithConfiguration:error:` method to install `KSCrash` with the new configuration object.
  ```swift
  try kscrash.install(with: config)
  ```

### Report Store

- Access the report store via `kscrash.reportStore`
- Configure report cleanup policy:
  ```swift
  kscrash.reportStore?.reportCleanupPolicy = .onSuccess
  ```

### Sending Reports

- **Old API**: `kscrash.sendAllReports(withCompletion:)`
- **New API**: `kscrash.reportStore?.sendAllReports(completion:)` or `try await kscrash.reportStore?.sendAllReports()`
