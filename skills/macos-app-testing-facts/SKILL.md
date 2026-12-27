---
name: macos-app-testing-facts
description: Facts about testing SwiftUI and AppKit apps on macOS that are easy to assume wrong, such as what hosting a view in a unit test runs, why its accessibility tree reads empty, how xccov counts closures, and what XCUITest costs. TRIGGER - writing or editing tests for a SwiftUI or AppKit app: Swift Testing or XCTest unit tests that host views, or XCUITest UI tests.
---

What each kind of test is for, and where the real checks belong, come from `testing-conventions`.

## Drawing Views in Unit Tests

Hosting a SwiftUI view in an off-screen `NSWindow` from a unit test runs its body, `.task`, `onAppear`, and `onGeometryChange`, and the content of an alert or confirmation dialog. A presented alert shows up as `window.attachedSheet`. That covers everything that runs while drawing, one test per state, without launching the app.

Button actions, gestures, and keyboard shortcuts don't run this way.

## Nothing to Read Back

SwiftUI leaves a view's accessibility tree empty when it's read from within its own process, so a unit test hosting a view can't check its labels or values. Check those in the model's tests instead.

## Handlers No Test Runs

`xccov` counts a line as uncovered when any closure on it never ran, even though `xccov view --archive` shows that line with a nonzero count. Pass a handler as a method reference (`action: model.toggleRecording`) instead of a closure, so drawing the view covers its line.

## XCUITest Costs

Each UI test relaunches the app, taking about 3 s before it does anything, so cover several steps in one test.

Clicking a button that opens another app, like "Open System Settings", takes focus away from the app under test. Call `app.activate()` to bring it back before the next step.
