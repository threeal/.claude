---
name: tuist-facts
description: Tuist behaviors that are easy to miss or that fail silently or with an error pointing away from the fix, such as launching an app with `tuist run`, ignored Info.plist build settings, missing or partial coverage data, and failing archives. TRIGGER - telling the user how to open or run a Tuist-generated app, editing a `Project.swift`, `Tuist.swift`, or `Tuist/Package.swift`, running `tuist`, or running `xcodebuild` or `xccov` on a Tuist-generated project.
---

## Run an App With `tuist run`

`tuist run <scheme>` builds the scheme and launches its app, for macOS apps as well as iOS ones on a simulator. It generates the Xcode project only when the workspace is missing, so pass `--generate` after a manifest change or after adding or removing source files; otherwise it builds from the outdated project.

## Archive the App's Own Scheme

`xcodebuild archive` on the generated `<Name>-Workspace` scheme also archives the test targets, whose `@testable import` fails in the Release configuration. The error points at the test code, not the scheme, so archive the app target's own scheme instead.

## Enable Coverage Through `tuist test`

`codeCoverageEnabled` in `automaticSchemesOptions` doesn't reach the `<Name>-Workspace` scheme that `tuist test` runs, so `xccov` just reports "No coverage data". Pass it through to xcodebuild instead:

```
tuist test -- -enableCodeCoverage YES
```

## Selective Testing Skips Unchanged Targets

`tuist test` skips test targets it thinks haven't changed since their last successful run, and says so in only one line of its output. Coverage from such a run leaves out whatever the skipped targets cover, so changing only the UI tests can leave most of the framework reported as uncovered. Pass `--no-selective-testing` when the run's coverage is going to be read.

## Set Info.plist Keys on the Target

Tuist writes the Info.plist itself, so `INFOPLIST_KEY_*` build settings are silently ignored. Set keys through `infoPlist: .extendingDefault(with:)` on the target instead. A key that didn't land shows up only indirectly, like `xcodebuild archive`'s "No App Category is set" warning persisting after setting `INFOPLIST_KEY_LSApplicationCategoryType`.

## Disable the Generated Bundle Accessor

`resourceSynthesizers: []` stops the synthesized resource accessors, but Tuist still generates `TuistBundle+<Name>.swift` into `Derived/` for any target with resources. Stopping that takes the project option `disableBundleAccessors: true`.

Why it matters: `xccov` counts every compiled file, so the generated file shows up as uncovered code.
