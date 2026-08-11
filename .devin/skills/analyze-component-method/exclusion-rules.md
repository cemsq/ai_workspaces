# Exclusion Rules for Component Method Analysis

## General: Discard false positives

When verifying matches in any step, **discard lines that are comments** (`//`, `/* */`, `<!-- -->`). A method name appearing only inside a comment is not a real usage. Also discard matches that are **local method/variable definitions** with the same name — e.g. a TS class defining its own `getStock(item)` method is not a call to the backend service. Always inspect matched lines with `MatchPerLine: true` to confirm the match is an actual invocation.

## Method name exclusions (Step 1)

Skip methods that match any of these criteria — they are not candidates for analysis:

- Inherited/overridden from `*BaseApi` (auto-generated)
- Annotated with `@Procedure(accessLevel = AccessLevel.INTERNAL)` (backend-only)
- Name contains `invalidate` or `clear` (cache operations potentially invoked manually from clients)

## Backend search (Step 2)

### Primary search directories

Search for method usages (as Java callers) in:

| Directory | Content |
|---|---|
| `server/services/impl/` | Backend implementation |
| `mobile/impl/` | Mobile backend |
| `storm-demo-database/` | Integration tests |

Use `grep_search` with `Includes: ["*.java"]`. Exclude the ComponentInterface file and its own implementation file — method definitions don't count as usages.

### Property & Parameter framework exclusions

If the method name appears as a **string literal** in any of these locations, discard it — it's used by the property/parameter framework:

| Location | Why |
|---|---|
| `utils/properties/src/main/java/com/cgm/storm/utils/properties/PropertyItem.java` | `setDataSource(DataSource)` references methods as endpoint strings |
| `utils/properties/src/main/java/com/cgm/storm/utils/properties/DataSource.java` | Builds endpoint paths: `DataSource.storm("/com/cgm/storm/Service", "method")` |
| `server/services/impl/src/main/java/com/cgm/storm/properties/DataSources.java` | Centralizes DataSource definitions: `DataSources.of("/com/cgm/storm/Service", "method")` |
| `server/services/api/src/main/java/com/cgm/storm/parameters/` | Parameter engine — PropertySet builders may reference component methods |

## Frontend search (Step 3)

### 3a — TypeScript service calls (non-generated)

Use `grep_search` with `Includes: ["*.ts"]` on `client/src/storm/`. **Discard** results from `client/src/storm/backend/generated/` — those are auto-generated proxies (`this.bs.$invoke('methodName', {...})`), not real usages.

### 3b — HTML endpoint declarations

Use `grep_search` with `Includes: ["*.html"]` on `client/src/storm/`. HTML files declare endpoints in `<hx-procedure-data-source>` attributes: `fetch-procedure`, `count-procedure`, `find-row-procedure`, `update-procedure`, `delete-procedure`, `create-procedure`, `filter-procedure`.

Example:
```html
<hx-procedure-data-source
    fetch-procedure="/com/cgm/storm/CupboardService.findFor2ndLevelNav">
```

### 3c — Direct `HxComponent.get` + `$invoke` calls

Some TS files bypass generated services and call endpoints directly:
```typescript
HxComponent.get('/com/cgm/storm/CupboardService')
    .$invoke('existsCupboardNumber', { ... })
```

Use `grep_search` with `Query: "HxComponent.get"`, `Includes: ["*.ts"]` on `client/src/storm/` (discard `backend/generated/`). Then search matched files for `$invoke('methodName'...)`.

### 3d — Bruno API collection

The directory `tools/Bruno/` contains `.bru` files that define API requests to backend endpoints. Each file typically references one endpoint path like `/com/cgm/storm/ServiceName/methodName`.

Use `grep_search` with `Includes: ["*.bru"]` on `tools/Bruno/` to search for the method name using the standard regex `methodName[^a-zA-Z0-9_]`. If the method appears in any `.bru` file, discard it — it is actively used for API testing.
