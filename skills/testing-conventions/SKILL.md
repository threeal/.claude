---
name: testing-conventions
description: Language-agnostic conventions for tests, such as which kind of test a case belongs in, where to put decisions so a unit test reaches them, and how to keep slow tests few. TRIGGER - writing, adding, or editing tests in any language, or choosing which kind of test (unit, integration, UI, end-to-end) a case needs.
---

## Language-Specific Conventions

Load these alongside this skill when the tests match:

- Tests for a SwiftUI or AppKit app on macOS: `macos-app-testing-facts`.
- A Vitest test file: `vitest-conventions`.

## What Each Kind of Test Is For

Cover logic and decisions with unit tests. Give an end-to-end or UI test only what nothing but the running app does: real keys, clicks, and drags, how the parts connect, and system behavior like closing or quitting. Don't add an end-to-end test for a case a unit test already covers.
Why: an end-to-end test costs far more to run, so adding one with every change slows the suite without catching more. One macOS app's UI tests had grown to 16, taking about 208 s of a 5.5-minute CI run, mostly checking what a unit test could, like picking an input or how a state looks; 2 tests kept the same 100% line coverage in about 27 s.

## Keeping Decisions Testable

Put decisions in code a unit test reaches, like a model, so the view or handler layer stays too thin to need checks of its own.

Example: a recording app deciding whether to start, whether to ask for camera access, whether to confirm before leaving while recording, and whether a pointer movement was a click or a drag.

- Incorrect: each decision lives in the view that handles the event, so only a UI test can check it.
- Correct: each decision lives in the model, unit-tested, and the view only forwards events to it.

## Code a Test Can't Inspect

When a layer can't be inspected, like views whose contents a test can't read, a test that only runs it is fine for coverage. Keep the real checks in the logic's tests. For when such a layer may be excluded from coverage instead, see `test-coverage-conventions`.

## Slow Tests

When launching costs more than most steps, have a test go through as much as it can in one launch, and add new steps to an existing test instead of starting a new one.

Never have a test wait out a real timer. Have the app use a delay the test sets instead.
