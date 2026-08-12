# ADST Agent Guide

This document contains project-specific conventions and architectural patterns for the ADST (Storm Helix) codebase.

## Multithreading with Helix Sessions

### Class Hierarchy

```
ThreadPool (interface, utils/common)
  └── ThreadPoolExtension (interface, api) extends ThreadPool
        └── ThreadPoolExtensionImpl (class, impl)

ThreadPoolProvider (interface, api) → factory
  └── ThreadPoolProviderImpl (class, impl) → creates ThreadPoolExtensionImpl
```

### ThreadPool — Base interface

**Location**: `utils/common/src/main/java/com/cgm/storm/utils/concurrent/ThreadPool.java`

API over `ScheduledExecutorService`:

- `scheduleOnce(Runnable)` / `scheduleOnce(Callable)` — immediate one-time execution.
- `scheduleOnce(Runnable, delay, unit)` — delayed one-time execution.
- `schedulePeriodic(Runnable, initialDelay, interval, unit)` — periodic execution.
- `schedulePeriodic(Runnable, LocalTime, intervalInSeconds)` — periodic execution at a fixed time.

Inner class `ScheduledPoolExecutor` wraps `ScheduledThreadPoolExecutor` with error logging.

### ThreadPoolExtension — Session-aware interface

**Location**: `server/services/api/src/main/java/com/cgm/storm/ThreadPoolExtension.java`

Extends `ThreadPool` and adds four methods to wrap tasks in Helix sessions:

| Method | Session | Notes |
|---|---|---|
| `wrapInDefaultSession()` | Pool "default" (mib-config) | Background tasks. |
| `wrapInPrivilegedSession()` | Pool "privileged" | Unrestricted access. |
| `wrapInCurrentSession()` | Caller's current session | Do not store as instance variable. |
| `wrapInSession(ClientSession)` | Explicit session | Do not store as instance variable. |

Each returns a new decorated `ThreadPool`.

### ThreadPoolProvider — Factory

**Location**: `server/services/api/src/main/java/com/cgm/storm/ThreadPoolProvider.java`

- `commonThreadPool()` — shared pool (default 8 cores, configurable via property).
- `newThreadPool(coreSize, name)` — dedicated pool (max 8 cores, unique name).

### Implementation Details

- `ThreadPoolProviderImpl`: `@ContextObject` + `@SingletonScope`, validates unique names, registers shutdown hooks via `ShutdownRunner`.
- `ThreadPoolExtensionImpl`: decorator pattern with abstract `TaskDecorator` class.
  - `ClientSessionDecorator` → `ContextManager.createAndExecuteInContext(session, task)`.
  - `PooledSessionDecorator` → acquires lease from `ParametrizedSessionPool`, executes in session, releases via try-with-resources.
- Session pool names are defined in `SessionPools`: `DEFAULT`, `PRIVILEGED`, `DATA_CHANNEL`, `JOB_SERVICE`.

### Usage Patterns

**Pattern 1: Common pool + default session (scheduled background tasks)**

```java
@Inject private ThreadPoolProvider poolProvider;
ThreadPool pool = poolProvider.commonThreadPool().wrapInDefaultSession();
pool.schedulePeriodic(task, initialDelay, interval, unit);
```

**Pattern 2: Common pool + privileged session (datachannel, notifications)**

```java
threadPool.wrapInPrivilegedSession()
        .scheduleOnce(() -> run(messageArchiveId, notifyType, xmlFormat));
```

**Pattern 3: Dedicated pool (caches, imports with specific thread count)**

```java
ThreadPoolExtension thread = threadPool.newThreadPool(THREAD_SIZE, "StockCache");
```

### Key Rule

Without `wrapIn*`, tasks have **no Helix context** (no DB access, no security, etc.). Always wrap in a session before scheduling tasks that need Helix services.

### Typical Flow

1. Inject `ThreadPoolProvider`.
2. Get pool: `commonThreadPool()` or `newThreadPool(n, "name")`.
3. Wrap in session: `.wrapInPrivilegedSession()` / `.wrapInDefaultSession()`.
4. Schedule task: `.scheduleOnce(...)` / `.schedulePeriodic(...)`.

## Event-Driven Architecture for ESL (Electronic Shelf Labels)

### Event Classes Pattern

Event classes are located in `server/services/api/src/main/java/com/cgm/storm/.../event/`.

- Define event type constants as `public static final String` inside the event class.
- Annotate with `@Event(durable = true, types = {...}, transactionMode = TransactionMode.USE_EXISTING)`.
- Use `@Element` for data fields and `@EventHeader(EventProperty.TYPE)` for the event type.
- Provide static factory methods for each event type (`onSave()`, `onDelete()`, `onDatachannelChange()`, etc.).
- Constructor is private.

Example:

```java
@Event(durable = true, types = {CupboardDataEslEvent.SAVED, CupboardDataEslEvent.DELETED, CupboardDataEslEvent.DATACHANNEL_CHANGE})
public class CupboardDataEslEvent {
    public static final String SAVED = Events.Type.SAVED;
    public static final String DELETED = Events.Type.DELETED;
    public static final String DATACHANNEL_CHANGE = "DATACHANNEL_CHANGE";

    @Element private CupboardData oldValue;
    @Element private CupboardData newValue;
    @Element private LocalDateTime since;

    public static CupboardDataEslEvent onDatachannelChange(LocalDateTime since) {
        return new CupboardDataEslEvent(null, null, since, DATACHANNEL_CHANGE);
    }
}
```

### Event Service Pattern

- Located in `server/services/impl/src/main/java/com/cgm/storm/.../`.
- `@ContextObject` + `@SingletonScope`.
- Inject `EventServiceExtension`.
- Public methods fire events: `eventService.fireEvent(EventClass.factoryMethod(...))`.
- Keep logic minimal — just event firing.

### Event Consumer Pattern

- Located in `server/services/impl/src/main/java/com/cgm/storm/.../event/`.
- Annotate the class with `@EventHandlerProvider`.
- Annotate handler methods with `@EventHandler(types = EventClass.CONSTANT)`.
- Order injections alphabetically (detectors/services).
- Wrap handler logic in `try-catch` to avoid blocking the event queue.
- Log errors but do not throw exceptions.

Example:

```java
@Slf4j
@EventHandlerProvider
public class CupboardDataEslEventConsumer {
    @Inject private EslDatachannelChangeDetector detector;
    @Inject private ElectronicShelfLabelsService eslService;

    @EventHandler(types = CupboardDataEslEvent.DATACHANNEL_CHANGE)
    public void onDatachannelChange(CupboardDataEslEvent event) {
        try {
            List<CupboardData> affected = detector.findAffectedCupboardData(event.getSince());
            eslService.save(affected);
        } catch (Exception e) {
            log.error("Cannot execute datachannel ESL change detection", e);
        }
    }
}
```

### Integration with Datachannel

- `NotificationConsumer` fires events after successful message processing.
- Capture `workerStarted` timestamp → process message → if success → fire event with timestamp.
- Events decouple detection logic from message processing.

### ESL Code Styling Specifics

- Test timestamp manipulation:
  ```java
  persistenceHelper.setFieldTo(obj, SystemProperty.AUDIT_LAST_MODIFIED_ON_NAME, timestamp);
  ```
- Use event constants in handlers:
  ```java
  @EventHandler(types = CupboardDataEslEvent.SAVED)
  ```
- Detector methods:
  - Public query methods annotated with `@ReadOnly`.
  - Return `List<CupboardData>` or similar DTOs.
  - Accept `LocalDateTime since` parameter.

### ESL Consumer Tests

- Use `assertThatMessages(list, true)` to verify `MessageArchive` creation.
- Format for `dataIds`: `cupboardDataId + "/" + eslLabelId`.
- Verify `MessageArchive` fields: `messageDirectionId`, `dataInterfaceId`, `notifyType`, `dataIds`.
- Helper methods: `findMessageArchives(esl)`, `createEslInterface()`, `enable(oue, esl)`.

## MFA Bypass Strategy for Background Jobs

### Purpose

Handle automatic/programmatic logins (background jobs, workers) that cannot provide MFA codes interactively.

### Implementation

#### MultiFactorBypass Cache

**Location**: `server/services/impl/src/main/java/com/cgm/storm/auth/mfa/MultiFactorBypass.java`

```java
@ContextObject
@SingletonScope
@HelixCacheConfigurator
public class MultiFactorBypass {
    private static final String CACHE_NAME = "MultiFactorBypass";
    private static final TimeValue TIME_TO_LIVE = ITimeValue.of(1, TimeUnit.MINUTES);

    private final Cache<String, Boolean> cache;

    public MultiFactorBypass(@Inject(id = CACHE_NAME) Cache<String, Boolean> cache) {
        this.cache = cache;
    }

    public void session(ClientSession session) {
        Preconditions.checkNotNull(session, "session");
        Preconditions.checkNotNull(session.getSessionId(), "session.id");
        cache.put(session.getSessionId(), true);
    }

    public boolean verifyAndRemove(ClientSession session) {
        Preconditions.checkNotNull(session, "session");
        String sessionId = session.getSessionId();
        Boolean bypassed = cache.get(sessionId);

        if (Boolean.TRUE.equals(bypassed)) {
            cache.remove(sessionId);
            return true;
        }
        return false;
    }

    @HelixCache(CACHE_NAME)
    public static void defineCache(CacheBuilder builder) {
        builder.configuration(CacheConfiguration.defaultConfig()
                .cacheSize(100)
                .timeToLive(TIME_TO_LIVE.getValue(), TIME_TO_LIVE.getUnit()));
    }
}
```

**Key characteristics**:

- Helix Cache with 1-minute TTL.
- Cache size: 100 concurrent sessions.
- One-time use: `verifyAndRemove()` removes the entry after verification.
- Uses Guava `Preconditions` for null checks.
- In-memory, not persistent.

#### Integration in AuthenticationProvider

**Location**: `server/services/impl/src/main/java/com/cgm/storm/security/AuthenticationProvider.java`

```java
@Inject
private MultiFactorBypass mfaBypass;

private void handleMultiFactor(ClientSession session, AuthenticationUserData data, ParameterMap loginParams) {
    if (mfaBypass.verifyAndRemove(session)) {
        return; // Skip MFA validation
    }

    if (!data.hasOneUser()) {
        return;
    }

    MultiFactorState state = mfaService.checkStateByUserId(data.getUserExtensionId());
    // ... rest of MFA logic
}
```

- First check in `handleMultiFactor()` is bypass verification.
- Early return if bypass is active.
- `session` parameter must be passed to `handleMultiFactor()`.

#### Usage Pattern in Background Jobs

Example: `SupplyAssistScanWorker`

```java
@InjectConstructor
public SupplyAssistScanWorker(..., MultiFactorBypass mfaBypass) {
    this.mfaBypass = mfaBypass;
}

private boolean login(ClientSession session, Integer providerId, String loginName) {
    String password = parameters.getImportPassword(providerId);
    if (StringUtils.isValid(password)) {
        try {
            mfaBypass.session(session); // Register bypass BEFORE login
            // ... perform login with session.login() or AutomaticUserLogin
            return true;
        } catch (Exception e) {
            log.info("login failed", e);
        }
    }
    return false;
}
```

**Pattern**:

1. Create worker session.
2. Call `mfaBypass.session(session)` to register bypass.
3. Perform login (triggers `AuthenticationProvider`).
4. Bypass is verified and consumed in `handleMultiFactor()`.
5. Login succeeds without MFA code.

### Testing Strategy

**Location**: `storm-demo-database/src/test/java/com/cgm/storm/security/AuthenticationProviderWithMultiFactorTest.java`

- `shouldLogin_whenMfaBypassIsUsed` — bypass allows login when MFA is required.
- `shouldFail_whenMfaBypassIsNotUsed` — without bypass, MFA is enforced normally.

Helper pattern:

```java
private void loginAndAssert(UserExtension user, BiConsumer<ClientSession, LoginParamsMap> customize) {
    grantLoginIfMissing(user);
    completeTestExecution();

    boolean failed = false;
    ClientSession session = createSession();
    LoginParamsMap params = LoginParamsMap.of(user);
    customize.accept(session, params);

    try {
        params.login(session);
        ContextManager.createAndExecuteInContext(session, () -> {
            String authUserId = securityComponent.getCurrentContext().getAuthUserId();
            Assert.assertEquals(authUserId, user.getAuthUserId(), "current authUserId");
        });
    } catch (Exception e) {
        failed = true;
        throw e;
    } finally {
        boolean authenticated = session.isAuthenticated();
        session.logoutIfAuthenticated();
        if (failed) {
            Assert.assertFalse(authenticated, "Authenticated session after exception");
        }
    }
}

private void loginWithBypassAndAssert(UserExtension user) {
    AtomicReference<ClientSession> ref = new AtomicReference<>();
    loginAndAssert(user, (session, params) -> {
        mfaBypass.session(session);
        ref.set(session);
    });

    ClientSession wrapped = ref.get();
    Assert.assertNotNull(wrapped, "wrapped session");
    Assert.assertFalse(mfaBypass.verifyAndRemove(wrapped), "session is still bypassed after usage");
}
```

- `BiConsumer<ClientSession, LoginParamsMap>` lets tests access the session before login.
- `AtomicReference` captures the session for post-login verification.
- Verify bypass is consumed after use (security check).

### Security Features

1. One-time use: bypass is removed from cache after first verification.
2. Time-limited: 1-minute TTL expires stale bypasses.
3. Limited scope: 100 concurrent bypass sessions.
4. Non-persistent: in-memory cache, lost on server restart.
5. Explicit registration: `mfaBypass.session()` must be called before login.
6. Thread-safe: Helix Cache handles concurrency.

### Use Cases

**Appropriate for**:

- Background workers (`SupplyAssistScanWorker`).
- Scheduled jobs.
- Internal service-to-service calls.
- Data import processes.

**Not appropriate for**:

- Interactive user logins.
- Mobile app logins.
- Web UI logins.
- External API calls with user context.

### Architecture Notes

- LoginToken-based logins already bypass MFA (`session.login(loginToken)`).
- `MultiFactorBypass` is for password-based programmatic logins.
- Bypass check happens **before** all MFA state checks.
- No changes to `MultiFactorService` or `MultiFactorComponent` are needed.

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
