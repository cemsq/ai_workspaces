---
trigger: always_on
---

# Storm Rules

## General

- Write code and comments in English. No exception.
- Follow clean code principles: SOLID, DRY, KISS, YAGNI.
- Prefer Java Streams over traditional loops for most cases. Use loop when it is cleaner to understand.
- Write code for the next developer, not for the compiler.
- Prefer `StormLists`, `StormSets`, `MapUtils`, `com.cgm.storm.utils.collections.Streams` over traditional collection libraries when possible; if the previous classes do not fit for the job, you can use the traditional Java collection framework.
- Comment code (and test code) only when explicitly requested.
- Generate Javadocs only when explicitly requested.
- Avoid German words in code, comments, and Javadocs unless explicitly requested.
- Extract private helper methods to eliminate duplicated query/logic patterns.
- Methods: instance (not static) for private helpers in service classes.
- Formatting: align parameters vertically when multi-line.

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
- **MetaTables**: Use `MetaTables.xxx()` for table references, not string literals. Variable naming: uppercase short aliases (e.g. `CD`, `I`, `IU`, `P`, `PRICE`, `DESC`, `SUPPLIER`, `IDENT`, `OUE`).
- Use `@SuppressWarnings("java:S117") // name convention for MetaTables` for MetaTable uppercase variable naming convention.
- **Queries with NotDeleted**: Always prefer methods ending in `NotDeleted` (e.g. `getByConditionNotDeleted`, `selectFrom_WhereNotDeleted`).
- **Soft delete**: Tables extend `MetaTableDeleteLogical` and have `Sys_Deleted`, `Sys_DeletedOn`, `Sys_DeletedBy` fields.
- **Change detection**: Tables have a `Sys_LastModifiedOn` field (from `MetaTable`).

## Jooq Patterns

- Simple correlated exists:
  ```java
  exists(selectOne().from(table).where(fk.eq(parentFk).and(table.Sys_LastModifiedOn.greaterOrEqual(since))))
  ```
- Extract helper methods when repeated patterns emerge (e.g. `changedSince(MetaTable, Field, Field, LocalDateTime)`).
- For joined exists: group related tables in a single EXISTS with LEFT JOINs and `DSL.or` on timestamps.
- Use `DSL.and(...)` / `DSL.or(...)` for combining multiple conditions cleanly.

## Clean Code Style

- Follow SOLID, DRY, KISS, YAGNI.
- Prefer Java Streams over loops.
- Prefer `StormLists`, `StormSets`, `MapUtils`, `Streams` over standard collection utils.
- No comments/Javadocs unless explicitly requested.
- Extract private helper methods to eliminate duplicated query/logic patterns.
- Methods: instance (not static) for private helpers in service classes.
- Formatting: align parameters vertically when multi-line.

## 2nd Level Navigation Methods

- Methods are named `findFor2ndLevelNav` and return collections of objects related to a principal object, with pagination.
- Parallel count method: `long findFor2ndLevelNavCount(filter)`.
- Filter parameter is an object named `<Object>2ndLevelFilter` containing the filter fields.
- Pagination parameter is `com.cg.helix.datasource.Range`.
- Filter classes use Lombok `@Data` + `@Accessors(chain = true)` + `@ComplexType`.
- Filter and interface live in the same package/folder.
- BO (principal object) already exists, normally in `server/services/api/src/main/java/com/cgm/storm/model`.
- Implementation uses Jooq (not PersistenceHelper) for reading.
- `findFor2ndLevelNav`: `jooq.selectFrom_WhereNotDeleted` + condition + `JooqLimit.of(range)`.
- `findFor2ndLevelNavCount`: `jooq.fetchCount_WhereNotDeleted`.
- Private `build(filter)` method constructs Jooq `Condition`s.
- Tests live in `storm-demo-database/src/test/java/com/cgm/storm` + the interface package.
- Typical tests: `shouldFindFor2ndLevelNav`, `shouldFindFor2ndLevelNavWithRange`, `shouldFindFor2ndLevelNavCount`, `shouldFindFor2ndLevelNavSorted`, `shouldFindFor2ndLevelNavExcludeDeleted`.
- `JooqFilters.eq` never returns `null`; it returns `DSL.noCondition()` when the value is `null`.
- Some methods may have an extra parameter for result ordering.

## Code Strategies

### Generic Batch Loading with Function Extractors

Accept a generic `List<T>` with `Function<T, Integer>` extractors instead of pre-processing lists of IDs. This keeps the API flexible and avoids forcing callers to transform data.

```java
@SuppressWarnings("java:S4276") // specialized function to primitive not possible due to NPE
public <T> void loadRequisitionUnits(List<T> input,
                                     Function<T, Integer> itemIdGetter,
                                     Function<T, Integer> providerIdGetter) {
```

Caller usage:

```java
dataProvider.loadRequisitionUnits(items, Item::getId, i -> providerId);
```

### Cache-Miss Detection Before Batch DB Query

When batch-loading into a cache, first check which keys are already cached. Only query the DB for the missing ones. Collect missing keys and unique IDs in a single pass:

```java
Set<Integer> itemIds = Sets.newHashSet();
List<Integer> providerIds = Lists.newArrayList();
List<IntPair> missing = Lists.newArrayList();
for (T t : input) {
    var key = IntPair.create(itemIdGetter.apply(t), providerIdGetter.apply(t));
    if (requisitionUnitCache.get(key) == null) {
        missing.add(key);
        itemIds.add(itemId);
        providerIds.add(providerId);
    }
}
RequisitionUnits units = itemUnitSupport.getRequisitionUnits(itemIds, providerIds);
for (IntPair key : missing) { ... }
```

### Integration Test Pattern: mockService.create + mockService.spy

To test a real component while verifying internal dependency calls:

- `mockService.create(Class)` creates the real component (not a mock).
- `mockService.spy(component, DependencyClass)` wraps an internal dependency with a Mockito spy.

```java
dataProvider = mockService.create(ItemStockDataProvider.class);
itemUnitSupport = mockService.spy(dataProvider, ItemUnitSupport.class);
```

Then use `verify()` to assert:

- Batch method called with expected args: `verify(spy, times(1)).batchMethod(expectedIds, expectedProviderIds)`.
- Individual loader NOT called: `verify(spy, times(0)).individualMethod(any(), any())`.
- Individual loader called exactly N times for specific args.

### Test Helper Methods for Readability

Extract private helpers wrapping SUT calls to eliminate boilerplate:

```java
private void loadRequisitionUnits(Item ...items) {
    dataProvider.loadRequisitionUnits(Arrays.asList(items), Item::getId, i -> providerId);
}
private Double getFactor(Item item) {
    return dataProvider.getFactor(item.getId(), providerId);
}
private void verifyBatchLoading(Item... items) {
    Set<Integer> itemIds = StormSets.toSet(Arrays.asList(items), Item::getId);
    verify(itemUnitSupport, times(1)).getRequisitionUnits(itemIds, Collections.singletonList(providerId));
}
```

### SuppressWarnings for Sonar Rules

Use `@SuppressWarnings("java:S4276")` when `Function<T, Integer>` cannot be replaced by `ToIntFunction<T>` due to potential `NullPointerException` (nullable Integer values).

## Testing

- Use `com.cgm.storm.utils.testing.Asserts` when possible.
- Integration tests extend `StormBaseIntegrationTest`.
- Annotate integration tests with `@DatabaseTest` + `@TestRuntime(testEnvironment = PrivilegedLicensedTestEnvironment.class)`.
- Use TestNG, not JUnit (`@Test`, `@DataProvider` from `org.testng.annotations`).
- Use `builders` (instance variable from base class) when possible.
- Use `orgUnitCreator`, `itemCreator`, `cupboardCreator` helpers.
- Use `persistenceHelper` for direct DB manipulation (`setFieldTo`, `delete`).
- When building DataProviders with multiple test cases, prefer `com.cgm.storm.utils.testing.ParameterizedTestBuilder` over manual `ArrayList<Object[]>`.

## Test Class Organization

Keep test classes organized from top to bottom:

1. Injected dependencies (`@Inject`).
2. Test methods (`@Test`).
3. Helper/assertion methods.
4. Data creation methods (e.g. `createTestDataWithDuplicates()`, `createRole()`).
5. Inner data classes (e.g. `TestData`, `Context`).

```java
@DatabaseTest
public class MyTest extends StormBaseIntegrationTest {
    @Inject private MyService service;

    @Test
    public void shouldDoSomething() { ... }

    private void assertSomething() { ... }

    private TestData createTestData() { ... }

    private static class TestData {
        // fields
    }
}
```
