---
trigger: always_on
---

# Storm Rules

## General

- Write code, Javadocs and comments in English. No exception.
- Generate Javadocs (and comments) only when explicitly requested.
- Follow clean code principles: SOLID, DRY, KISS, YAGNI.
- Prefer Java Streams over traditional loops for most cases. Use loop when it is cleaner to understand.
- Write code for the next developer, not for the compiler.
- Prefer `StormLists`, `StormSets`, `MapUtils`, `com.cgm.storm.utils.collections.Streams` over traditional collection libraries when possible; if the previous classes do not fit for the job, you can use the traditional Java collection framework.
- Extract helper methods when repeated patterns emerge.
- Formatting: align parameters vertically when multi-line.
- Use `@SuppressWarnings("java:S4276") // specialized function to primitive is not possible because a potential NullPointerException` when compiler suggest convert a functional interface to its primitive version `A` (like `Function<T, Integer>` to `ToIntFunction<T>`), because the function could return a null value, and it triggers a NullPointerException in the primitive version of the method.

## Architecture

- Services/Components use `@ContextObject` + `@SingletonScope` (Helix framework, not Spring).
- Dependencies injected via `@Inject` (`com.cg.helix.context.annotation.Inject`).
- ComponentInterfaces are annotated with `com.cg.helix.mib.annotation.ComponentInterface`.
- Component implementations are annotated with `com.cg.helix.mib.server.annotation.Component`.
- Generated methods are annotated as `Procedure accessLevel = INTERNAL`.
- Implementation write operations are annotated with `com.cg.helix.persistence.transaction.annotation.Transactional`.
- Implementation read-only operations are annotated with `com.cg.helix.persistence.transaction.annotation.ReadOnly`.
- Test classes for ComponentInterfaces have the same name as the interface with `Test` as suffix, extend `StormBaseIntegrationTest`, and are annotated with `@DatabaseTest` and `@TestRuntime(testEnvironment = PrivilegedLicensedTestEnvironment.class)`.
- Input/output collections are `List`.

## Data Access

- **Read**: Use `Jooq` (custom wrapper over jOOQ).
- **Write**: Use `PersistenceHelper` for save/delete operations.
- **MetaTables**: Use `MetaTables.xxx()` for table/field references when working with `jooq`, not string literals. Variable naming: uppercase short aliases (e.g. `CD`, `I`, `IU`, `P`, `PRICE`, `DESC`, `SUPPLIER`, `IDENT`, `OUE`).
- Use `@SuppressWarnings("java:S117") // name convention for MetaTables` when using MetaTables in the generated method.
- **Queries with NotDeleted**: Always prefer methods ending in `NotDeleted` (e.g. `getByConditionNotDeleted`, `selectFrom_WhereNotDeleted`).
- **Soft delete**: Tables extend `MetaTableDeleteLogical` and have `Sys_Deleted`, `Sys_DeletedOn`, `Sys_DeletedBy` fields.
- **Change detection**: Tables have a `Sys_LastModifiedOn` field (from `MetaTable`).

## Jooq Patterns

- Use `DSL.and(...)` / `DSL.or(...)` for combining multiple conditions cleanly.
- Simple correlated exists: `exists(selectOne().from(table).where(fk.eq(parentFk).and(...)))`.

## Testing

- Use `com.cgm.storm.utils.testing.Asserts` when possible.
- Use TestNG (`@Test`, `@DataProvider` from `org.testng.annotations`).
- When creating DataProviders that need iteration to build multiple test cases, prefer `com.cgm.storm.utils.testing.ParameterizedTestBuilder` over manual `ArrayList<Object[]>`.

### Integration tests

- location: `storm-demo-database/src/test/java/com/cgm/storm` + the interface package.
- Integration tests extend `StormBaseIntegrationTest`.
- Annotate integration tests with `@DatabaseTest` + `@TestRuntime(testEnvironment = PrivilegedLicensedTestEnvironment.class)`.
- Use `builders` (instance variable from base class) when possible.
- Use `orgUnitCreator`, `itemCreator`, `cupboardCreator` helpers.
- Use `persistenceHelper` for direct DB manipulation (`setFieldTo`, `delete`) when the test requires such changes.

### Test Class Code Organization

Keep test classes organized from top to bottom:

1. Injected dependencies (`@Inject`).
2. Test methods (`@Test`).
3. Helper/assertion methods.
4. Data creation methods (e.g. `createTestDataWithDuplicates()`, `createRole()`).
5. Inner data classes (e.g. `TestData`, `Context`).
