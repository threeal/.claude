---
name: test-coverage-conventions
description: What a 100% test coverage threshold is for, which runs to judge coverage from, and when a file may be excluded from test coverage and how. TRIGGER - about to read a coverage report or judge whether code is covered, configure test coverage (a threshold, an include/exclude list, a coverage tool like Vitest's coverage, pytest-cov, tarpaulin, go-test-coverage, or `xccov`), add or remove a coverage exclusion, set up tests in a repo, or add code to a file whose tests are held to a coverage threshold.
---

## What 100% Is For

A 100% threshold exists to guard changes, not to certify that everything is tested. A file that has tests stays at 100%, so every new branch added to it comes with a test.

## Judging From a Full Run

Judge coverage only from a run of every test. A report from a partial run leaves out what the skipped tests cover, so read a shortfall there as a sign of the partial run, not of missing tests. A run is partial when:

- it was narrowed to check a change, like `vitest run <file>` or xcodebuild's `-only-testing`;
- a watch mode re-ran only what changed;
- the tool skipped tests on its own, like `tuist test`'s selective testing (see `tuist-facts`).

## Exclusions

Exclude only files without tests: code that can't be tested, or that's too hard to be worth testing, like a CLI or app entry point. Never exclude a file just to get a failing check to pass, and ask what an exclusion is for before adding one whose reason isn't one of these.

Exclude whole files, never lines or blocks. When part of a tested file turns out not to be worth testing, move that part into its own file and exclude that file.
Why: a line-level exclusion hides untested code inside a file the threshold is supposed to guard, and it outlives the code it was written for.

## What Each Tool Counts

Vitest and pytest count only files the tests import, so a file without tests is already left out, and these repos need no exclusion list.

tarpaulin, go-test-coverage, and `xccov` count every compiled file, so a repo using one needs an explicit file-exclusion list. That list is an opt-out for whatever the project chooses to leave untested, so reaching 100% is no sign it can be dropped.
