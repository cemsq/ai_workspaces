---
name: parameterized-test-builder
description: Build TestNG DataProviders with the ParameterizedTestBuilder helper.
---

# ParameterizedTestBuilder for DataProviders

Use this skill when building TestNG `@DataProvider` methods with multiple test cases, especially iterative or dynamic ones.

## Location

`utils/common/src/main/java/com/cgm/storm/utils/testing/ParameterizedTestBuilder.java`

## API

- `new ParameterizedTestBuilder()` — create a builder.
- `.addTest(Object ...args)` — adds a single test case.
- `.addNull()` — adds a null test case.
- `.addEachAsTest(Object[] array)` — adds each element of the array as a separate single-argument test case.
- `.buildAsMatrix()` — returns `Object[][]` for the DataProvider.

## Usage

```java
@DataProvider(name = "testCases")
public Object[][] testCases() {
    return new ParameterizedTestBuilder()
            .addTest("case1", 1, true)
            .addTest("case2", 2, false)
            .addNull()
            .addEachAsTest(new String[] {"a", "b", "c"})
            .buildAsMatrix();
}
```

## When to Use

Prefer `ParameterizedTestBuilder` over manual `ArrayList<Object[]>` to keep DataProvider construction readable and maintainable.
