---
name: 2nd-level-nav
description: Implement findFor2ndLevelNav methods in ComponentInterfaces with filter, pagination, and tests.
---

# 2nd Level Navigation Methods

Methods that return paginated collections of objects related to a principal object.

## Interface (api)

- `List<BO> findFor2ndLevelNav(filter, range)`
- `long findFor2ndLevelNavCount(filter)`

## Filter Class

- Named `<PrincipalObject>2ndLevelFilter`.
- Located in the same package as the interface.
- Uses Lombok `@Data` + `@Accessors(chain = true)` + `@ComplexType`.
- Contains filter fields matching the query criteria.

## BO (Business Object)

- The principal object of the interface.
- Already exists, normally in `server/services/api/src/main/java/com/cgm/storm/model`.

## Pagination

- Uses `com.cg.helix.datasource.Range`.
- Some methods may have an extra parameter for result ordering.

## Implementation (impl)

- Private `build(filter)` method constructs Jooq `Condition`s.
- `findFor2ndLevelNav`: `jooq.select` + condition + `JooqLimit.of(range)`.
- `findFor2ndLevelNavCount`: `jooq.fetchCount_`.
- **JooqFilters**: Use `JooqFilters.eq(field, value)` (and `ne`, `le`, `ge`, `contains`, `in`, etc.) instead of `field.eq(value)` when the filter fields can be `null` (user Input). `JooqFilters` methods return `DSL.noCondition()` for null values, making them safe to chain in `DSL.and(...)` without null checks.


## Tests

- Typical test methods:
  - `shouldFindFor2ndLevelNav`
  - `shouldFindFor2ndLevelNavWithRange`
  - `shouldFindFor2ndLevelNavCount`
  - `shouldFindFor2ndLevelNavSorted`
  - `shouldFindFor2ndLevelNavExcludeDeleted`
