# KSCrash API Changes

The following table outlines the key API changes between the old and new versions of KSCrash. Use this as a reference when updating your code.

| Old API | New API | Notes |
|---------|---------|-------|
| `KSCrash.sharedInstance()` | `KSCrash.shared` | Singleton access |
| `KSCrash(basePath:)` | N/A | Removed. Use `KSCrash.shared` instead |
| `var userInfo: [AnyHashable: Any]!` | `var userInfo: [String: Any]?` | Type change |
| `var deleteBehaviorAfterSendAll: KSCDeleteBehavior` | `var reportCleanupPolicy: CrashReportCleanupPolicy` | Moved to `CrashReportStore` |
| `var monitoring: Int32` | `var monitors: MonitorType` | Moved to `KSCrashConfiguration` |
| `var deadlockWatchdogInterval: Double` | `var deadlockWatchdogInterval: Double` | Moved to `KSCrashConfiguration` |
| `var searchQueueNames: Bool` | `var enableQueueNameSearch: Bool` | Moved to `KSCrashConfiguration` |
| `var introspectMemory: Bool` | `var enableMemoryIntrospection: Bool` | Moved to `KSCrashConfiguration` |
| `var catchZombies: Bool` | N/A | Removed. Use `monitors` instead |
| `var doNotIntrospectClasses: [Any]!` | `var doNotIntrospectClasses: [String]?` | Moved to `KSCrashConfiguration` |
| `var maxReportCount: Int32` | `var maxReportCount: Int` | Moved to `KSCrashReportStoreConfiguration` |
| `var sink: Any!` | `var sink: (any CrashReportFilter)?` | Moved to `CrashReportStore` |
| `var onCrash: KSReportWriteCallback!` | `var crashNotifyCallback: ((UnsafePointer<ReportWriter>) -> Void)?` | Moved to `KSCrashConfiguration` |
| `var addConsoleLogToReport: Bool` | `var addConsoleLogToReport: Bool` | Moved to `KSCrashConfiguration` |
| `var printPreviousLog: Bool` | `var printPreviousLogOnStartup: Bool` | Moved to `KSCrashConfiguration` |
| `var demangleLanguages: KSCrashDemangleLanguage` | N/A | Removed |
| `var systemInfo: [AnyHashable: Any]! { get }` | `var systemInfo: [String: Any] { get }` | Type change |
| `func install() -> Bool` | `func install(with configuration: KSCrashConfiguration) throws` | Now throws errors |
| `func sendAllReports(withCompletion:)` | `func sendAllReports(completion:)` or `func sendAllReports() async throws` | Moved to `CrashReportStore` |
| `func reportIDs() -> [Any]!` | `var reportIDs: [NSNumber] { get }` | Moved to `CrashReportStore` |
| `func report(withID:) -> [AnyHashable: Any]!` | `func report(for:) -> KSCrashReportDictionary?` | Moved to `CrashReportStore` |
| `func deleteAllReports()` | `func deleteAllReports()` | Moved to `CrashReportStore` |
| `func deleteReport(withID:)` | `func deleteReport(with:)` | Moved to `CrashReportStore` |
| `func enableSwapOfCxaThrow()` | `var enableSwapCxaThrow: Bool` | Moved to `KSCrashConfiguration` |

Note: Many properties and methods have been moved to separate configuration objects (`KSCrashConfiguration`, `KSCrashReportStoreConfiguration`) or to the `CrashReportStore` class. Make sure to update your code accordingly.

## New Classes and Structures

- `KSCrashConfiguration`: Used for configuring KSCrash behavior
- `KSCrashReportStoreConfiguration`: Used for configuring report store behavior
- `CrashReportStore`: Handles report storage and management

Be sure to review the documentation for these new classes to understand their full capabilities and how to use them in your updated KSCrash integration.