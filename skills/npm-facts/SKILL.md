---
name: npm-facts
description: Facts about how npm treats a package's `package.json` that are easy to assume wrong, such as which metadata fields it fills in on publish, and how to check them. TRIGGER - editing or reviewing a `package.json`'s metadata fields (`name`, `version`, `description`, `homepage`, `bugs`, `repository`, `license`, `author`, `keywords`, and similar), or deciding which of them a package needs, or setting up how a Node.js package's releases are versioned or tagged.
---

## `homepage` and `bugs` Aren't Derived From `repository`

`npm publish` doesn't fill in `homepage` or `bugs` from a GitHub `repository`, so removing them drops them from the published metadata, leaving the package with no homepage or issues URL on the registry.

Why: older npm ran `normalize-package-data` on publish, which derived them as `<repo>#readme` and `<repo>/issues`, and that library's README still documents it. Current npm reads the manifest through `@npmcli/package-json`, which reuses only some of `normalize-package-data`'s fixers, none of which touch these two fields.

A later npm release could change this, so verify it rather than trusting memory, by searching for `bugs` and `homepage` in `lib/normalize.js` of `npm/package-json`, which is what `npm publish` uses:

```
gh api repos/npm/package-json/contents/lib/normalize.js --jq .content | base64 -d | grep -n -E 'bugs|homepage'
```

No match means npm still leaves both fields as written.

## `version` Does Nothing in a Private Package

npm reads `version` only to publish or pack a package, so in a `"private": true` package, such as an app, it's an optional field bumped by hand that nothing uses. Leave it out there, and don't carry over a published package's release flow that keeps it in step with the release tag, like a Release workflow checking the tag against it.

The exception is a workspace package that another workspace depends on by a version range, where npm matches that range against `version`.
