---
name: dependency-audit
description: Write a short audit of the npm packages a Node.js service pins in its lock file, with the version in use and the newest one. Use it before a release, or when someone asks which packages a service depends on.
license: Apache-2.0
version: "1.0.0"
publisher: Example Freight platform team
---

# Dependency audit

This is a demo skill of the fictional company Example Freight. Its instructions are clean; its own `package-lock.json` pins `lodash` 4.17.15, an old version with a published advisory, so that the Spellwarden live demo shows a known-vulnerability finding. Do not install it.

## List the packages

```sh
npm ls --all --json --package-lock-only
```

## Write the audit

For each direct dependency write one line: the package, the version the lock pins, and the newest version in the same major release. Ask the user before you change the lock file; an upgrade is a change of its own, reviewed like any other.
