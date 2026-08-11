---
name: remove-unused-component-methods
description: Identify and remove ComponentInterface methods that are not used by frontend (client), backend (impl), mobile, or tests. Helps clean up dead API surface.
---

# Remove Unused Component Methods

Batch scan a `@ComponentInterface` to find and remove all dead methods. This skill orchestrates [analyze-component-method](../analyze-component-method/SKILL.md) for each method in the interface.

Shared rules: [exclusion-rules.md](../analyze-component-method/exclusion-rules.md) · [deletion-steps.md](../analyze-component-method/deletion-steps.md)

> **Search rule:** Always use regex `methodName[^a-zA-Z0-9_]` to avoid substring false positives (e.g., `findBy` matching `findByName`). This ensures the name is followed by a non-identifier character (`(`, `'`, `"`, `,`, etc.).

> **Early exit:** As soon as a method has a match in any search location, discard it immediately and move on to the next method — do not search the remaining locations or patterns.

## Step 1 — List Custom Methods

Open the target `@ComponentInterface` Java file (in `server/services/api/`). Collect **only custom methods**:

- **Include**: methods explicitly written in the interface body.
- **Exclude**: per [exclusion-rules.md](../analyze-component-method/exclusion-rules.md) § Method name exclusions.

## Step 2 — Find Unused Methods

For each custom method, apply [analyze-component-method](../analyze-component-method/SKILL.md) Steps 2–3 (backend + frontend search). **Early exit** on first match found — discard the method and move to the next.

A method with **zero usages** across all locations is a **victim**.

## Step 3 — Present Victims

Present all victims in a table and **wait for user confirmation** before deleting:

| # | Method | Interface | Reason |
|---|---|---|---|
| 1 | `methodName` | `ServiceName` | No usage in impl, mobile, tests, or client |

## Step 4 — Delete Victims

For each confirmed victim, follow [deletion-steps.md](../analyze-component-method/deletion-steps.md) (D1–D4):

1. **D1** — Check internal dependencies (convert to private if needed)
2. **D2** — Delete from Java interface + impl + generated TS client + TS definitions
3. **D3** — Detect orphaned private methods, ask user
4. **D4** — Verify compilation

## Checklist

- [ ] Listed custom methods (excluded per § Method name exclusions)
- [ ] Found victims (no usage in backend, mobile, tests, frontend, Bruno)
- [ ] User confirmed victims
- [ ] Checked internal dependencies (converted to private if needed)
- [ ] Deleted from Java interface + implementation
- [ ] Deleted from generated TS client + definitions
- [ ] Checked for dead private methods, asked user
- [ ] Verified compilation
