## Modules

KSCrash is now divided into several public API modules:

- **Recording** (`KSCrashRecording`): Handles crash event recording.
- **Reporting**:
  - **Filters** (`KSCrashFilters`): Processes crash reports.
  - **Sinks** (`KSCrashSinks`): Manages report destinations.
  - **Installations** (`KSCrashInstallations`): Provides setups for different reporting scenarios.
- Optional modules like `DiscSpaceMonitor`, `BootTimeMonitor`, and `DemangleFilter` can be included for extended functionality.

### SPM Imports
- Old:
  ```swift
  import KSCrash_Recording
  import KSCrash_Recording_Tools
  ```
- New: Import the appropriate modules based on the specific targets defined in SPM, such as:
  ```swift
  import KSCrashRecording
  import KSCrashInstallations
  ```

### CocoaPods Import
- Unchanged:
  ```swift
  import KSCrash
  ```

## KSCrash

1. **Initialization**
   - Old: `KSCrash.sharedInstance()`
   - New: `KSCrash.shared`

2. **Configuration**
   - Create a `KSCrashConfiguration` object instead of setting properties directly on `KSCrash`
   - Example:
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

3. **Installation**
   - Old: `kscrash.install()`
   - New: `try kscrash.install(with: config)`

4. **Report Store**
   - Access the report store via `kscrash.reportStore`
   - Configure report cleanup policy:
     ```swift
     kscrash.reportStore?.reportCleanupPolicy = .onSuccess
     ```

5. **Sending Reports**
   - Old: `kscrash.sendAllReports(withCompletion:)`
   - New: `kscrash.reportStore?.sendAllReports(completion:)` or `try await kscrash.reportStore?.sendAllReports()`

6. **Report Management**
   - Use `kscrash.reportStore` for operations like getting report IDs, deleting reports, etc.

7. **User Info**
   - Update type: `[String: Any]?` instead of `[AnyHashable: Any]!`

8. **System Info**
   - Update type: `[String: Any]` instead of `[AnyHashable: Any]!`

9. **Exception Reporting**
   - No changes to `reportUserException(_:reason:language:lineOfCode:stackTrace:logAllThreads:terminateProgram:)`

Remember to import the necessary modules and handle errors appropriately when using throwing functions.