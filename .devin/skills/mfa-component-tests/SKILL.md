---
name: mfa-component-tests
description: Write clean integration tests for MFA components following Storm test patterns.
---

# MFA Component Tests — Clean Code Patterns

Use this skill when writing or reviewing integration tests for `MultiFactorComponent` or related MFA features in the ADST Storm codebase.

## Test Class Structure

```java
@DatabaseTest
@TestRuntime(testEnvironment = PrivilegedLicensedTestEnvironment.class)
public class MultiFactorComponentTest extends StormBaseIntegrationTest {
    private static final int USER_ID = 3;
    private static final String LOGIN_NAME = "simone";

    @Inject private MultiFactorComponent mfaComponent;
    @Inject private MultiFactorTestSupport support;
    @Inject private MultiFactorService mfaService;
}
```

## DRY — Helper Methods for Common Patterns

Extract helpers for setup, execution, and assertions:

```java
private void setWithSecret(TwoFactorStateEnum state) {
    support.set(state);
    support.set(USER_ID, "any");
}

private String getSecret() {
    return mfaService.temporalSecrets().get(USER_ID);
}

private MultiFactorSetup checkAndAssert(MultiFactorState expected) {
    MultiFactorSetup result = mfaComponent.checkSetupByLoginName(LOGIN_NAME);

    var assertion = Asserts.assertThat(result).isEqual("state", expected);
    if (expected.isSetupNeeded()) {
        assertion.isNotNull("uri").isNotNull("qrCode");
    } else {
        assertion.isNull("uri").isNull("qrCode");
    }

    return assertion.check();
}

private void assertUri(MultiFactorSetup result) {
    String secret = getSecret();
    String CGM_MUSE = "CGM%20MUSE";
    String colon = "%3A";
    String expected = "otpauth://totp/" + CGM_MUSE + colon + LOGIN_NAME +
            "?secret=" + secret +
            "&issuer=" + CGM_MUSE +
            "&algorithm=SHA1" +
            "&digits=6" +
            "&period=30";
    Assert.assertEquals(result.getUri(), expected, "uri");
}
```

## Test Naming Convention

Pattern: `should[Action]_[ExpectedResult]_When[Condition]`.

Examples:

- `shouldCheckSetupByLoginName_Disabled_WhenMfaGloballyDisabled`
- `shouldCheckSetupByLoginName_NeedAuthCode_WhenUserHasTotpSecret`
- `shouldCheckSetupByLoginName_SetupOptional_WhenMfaOptionalAndUserNotConfigured`
- `shouldCheckSetupByLoginName_SetupMandatory_WhenMfaRequiredAndUserNotConfigured`
- `shouldCheckSetupByLoginName_FailWhenUserNotFound`

## Conditional Assertions

Use business logic methods (like `isSetupNeeded()`) to drive assertion logic:

```java
if (expected.isSetupNeeded()) {
    assertion.isNotNull("uri").isNotNull("qrCode");
} else {
    assertion.isNull("uri").isNull("qrCode");
}
```

## Testing Patterns

### Access Internal State for Validation

```java
String cachedSecret = mfaService.temporalSecrets().get(USER_ID);
Assert.assertNotNull(cachedSecret, "Secret should be cached");
```

### Complete Value Assertion (Not Partial)

Build the complete expected value including cached secrets:

```java
String expected = "otpauth://totp/CGM%20MUSE%3Asimone?secret=" + secret + "...";
Assert.assertEquals(result.getUri(), expected, "uri");
```

### Fluent Assertions

```java
Asserts.assertThat(result)
        .isEqual("state", expected)
        .isNull("uri")
        .isNull("qrCode")
        .check();
```

### Exception Testing

```java
executeFailing()
        .with(BackendRuntimeException.class)
        .execute(() -> mfaComponent.checkSetupByLoginName("nonexistent"));
```

### Test Support Helpers

- Use injected test support services for common setup.
- `support.set(TwoFactorStateEnum)` for global config.
- `support.set(userId, secret)` for user-specific setup.

## Architecture & Design Notes

- Integration tests validate the complete component flow: loginName resolution → service delegation → cache management → response building.
- Do not mock internal dependencies (service, cache) — test real integration.
- Separate concerns in helpers:
  - `setWithSecret()`: test setup.
  - `checkAndAssert()`: common execution + basic assertions.
  - `assertUri()`: specialized URI validation.
  - `getSecret()`: access to internal state.
