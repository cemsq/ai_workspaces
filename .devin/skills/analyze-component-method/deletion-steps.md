# Deletion Steps for Component Methods

Shared deletion procedure used by both `analyze-component-method` and `remove-unused-component-methods`.

## Step D1 — Check Internal Dependencies

Before deleting, open the implementation class and check if the method is called by another method in the impl. For example, method `A` (to be deleted) might be called internally by method `B` (not being deleted).

If the method is called by a non-deleted method:

- **Remove** from interface, TS client, and TS definitions — same as a normal deletion.
- **Convert** the impl method to `private` instead of deleting it (remove `@Override`, `@ReadOnly`/`@Transactional`).

Present these conversions to the user before proceeding.

## Step D2 — Delete

For each method to delete (that has no internal dependents from D1), remove from:

- **D2a** — Java interface (`@ComponentInterface` file): method signature + annotations + Javadoc
- **D2b** — Java implementation (`@Component` class): full method body + annotations
- **D2c** — Generated TS client (`client/src/storm/backend/generated/ts/`): the `$invoke` wrapper
- **D2d** — Generated TS definitions (`client/src/storm/backend/generated/dts/`): interface declaration

For methods converted to `private` (D1), only delete from interface (D2a), TS client (D2c), and TS definitions (D2d).

After all deletions, review the interface and implementation files for **unused imports** left behind (e.g. `@Input`, `@ReadOnly`, model classes only used by deleted methods). Remove them.

## Step D3 — Detect Dead Code

After deletion, check the implementation class for **orphaned private methods** that were only called by deleted methods. Present them to the user and ask:

- **Delete** — remove the dead method
- **Keep** — leave it
- **Investigate** — might be called via reflection/events

## Step D4 — Verify Compilation

Run in terminal:

```
mvn compile -pl server/services/api,server/services/impl -am
```

If it fails, a deleted method was actually used. Revert and re-check.
