---
name: analyze-component-method
description: Analyze a single ComponentInterface method to find all usages across backend, frontend, mobile, tests, and framework. Reports where it's used and asks what to do.
---

# Analyze Single Component Method

Analyze a single method from a `@ComponentInterface` to find all its usages. Self-contained: search, report, and optionally delete.

Shared rules: [exclusion-rules.md](exclusion-rules.md) · [deletion-steps.md](deletion-steps.md)

> **Search rule:** Always use regex `methodName[^a-zA-Z0-9_]` to avoid substring false positives (e.g., `findBy` matching `findByName`). This ensures the name is followed by a non-identifier character (`(`, `'`, `"`, `,`, etc.).

## Input

- A `@ComponentInterface` Java file (in `server/services/api/`).
- The method name to analyze.

## Step 1 — Validate

Open the interface file and confirm:

- The method **exists** in the interface body.
- The method is **not excluded** per [exclusion-rules.md](exclusion-rules.md) § Method name exclusions.

If excluded, inform the user why and stop.

## Step 2 — Search Backend

Search for usages following [exclusion-rules.md](exclusion-rules.md) § Backend search:

- `server/services/impl/`, `mobile/impl/`, `storm-demo-database/` (exclude the interface and its impl file)
- Property/parameter framework locations

Use `MatchPerLine: true` to inspect each match and discard false positives (see § General: Discard false positives).

## Step 3 — Search Frontend

Search the 4 frontend patterns following [exclusion-rules.md](exclusion-rules.md) § Frontend search:

- **3a** — TS service calls in `client/src/storm/` (exclude `backend/generated/`)
- **3b** — HTML `<hx-procedure-data-source>` endpoint declarations
- **3c** — Direct `HxComponent.get` + `$invoke` calls in non-generated TS files
- **3d** — Bruno API collection (`tools/Bruno/*.bru`)

## Step 4 — Report

Present a summary table with all usages found:

| Location | File | Line | Type |
|---|---|---|---|
| Backend impl | `SomeClass.java` | 42 | Java call |
| Tests | `SomeTest.java` | 100 | Java call |
| Frontend TS | `Some.controller.ts` | 55 | TS service call |
| Frontend HTML | `some.html` | 12 | procedure endpoint |
| Bruno | `method.bru` | 3 | API test |

If **zero usages** across all locations, report: _"No usages found — method is unused."_

## Step 5 — Ask

Ask the user what to do:

- **Delete** — proceed with [deletion-steps.md](deletion-steps.md) (D1–D4: check internal deps, delete from Java + TS, detect dead code, verify compilation).
- **Keep** — do nothing.
- **Investigate further** — user will provide guidance.
