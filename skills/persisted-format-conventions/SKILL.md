---
name: persisted-format-conventions
description: Language/framework-agnostic conventions for the formats a program saves and reads back later — config, settings, user records, info files, file names, folder layouts — such as when old data deserves backward compatibility, how to version a format, and how to write a parser that expects future versions. TRIGGER - about to design, change, or version anything a program persists (a config file, schema, saved state, database, data file, file naming scheme, or folder layout), write or modify code that loads, parses, or migrates it, or add a fallback for old, missing, or unreadable saved data. SKIP - validating values against business rules unrelated to which version wrote them.
---

## Support Only Released Formats, and Only When Asked

Never write compatibility code for a format no release ever wrote:

- Before the first release, read only the format the code currently writes. If files from earlier builds are worth keeping, convert them outside the app with a one-off script.
- Between releases, a format that existed only during development is never supported. If release 1 writes A, and development changes it to B and then C before release 2, release 2 reads C, and A if the user chose to support it, but never B.

Compatibility code is anything that exists only to accept data the current code wouldn't write: a case for an old version, a value guessed from a file's name or date because its info file is missing, a fallback for a name that doesn't match the current scheme.

Even for a released format, whether to keep it working is the user's call. Point out that a change breaks it, but add compatibility code only when the user asks for it.
Why: files from intermediate builds exist only on a developer's machine, while the code that accepts them stays, and every later feature reading those files has to carry it along.

## Suggest Versioning When Designing a Format

When designing a format that will outlive a release, suggest an explicit version marker, such as a `version` field. Offer it; whether to adopt it is the user's call, not a mandate.
Why: a marker present from the first release lets a later release know which format it's holding, instead of guessing from which fields happen to be present. It keeps support for old data possible without committing to it.

## Bump the Version Between Releases, Not Between Changes

A version marks a format that shipped in a release. Changes made between releases go into the next unreleased version in place, however many there are; decide whether that version differs from the last released one only when the next release goes out. Before the first release, everything stays in the first version.

## Never Parse Versions With a Static Equality Check

Even when only one version exists, write the loader as an open dispatch over version, not an assertion against a single supported value.
Why: this encodes that future versions are expected, so supporting another one means adding a case rather than editing a condition.

Incorrect:

```
if data.version != CURRENT_VERSION:
    raise Error("unsupported version")
parse_current(data)
```

Correct:

```
match data.version:
    case "1":
        parse_v1(data)
    case _:
        raise Error(f"unsupported version: {data.version}")
```

Add a case for an older version only when it's one the user chose to support; any other falls through to the error.

## Handle Missing Data Per Field, Not All-or-Nothing

This applies only to a released version the user chose to support, whose data may not carry everything the current code expects. When its parser hits data it can't get, resolve it per field, in rough order of preference:

- fall back to a sensible default
- derive it from other values that are present
- refuse — only when the data is genuinely required and unrecoverable

Incompatibility is usually partial: one field may block one piece of data while the rest stays perfectly usable. Whether that surfaces as a warning, an error, a log line, or is absorbed silently depends on how critical that field is — decide per field rather than failing the whole parse over one of them.
