# Performance Analysis: `getActiveOUTreeStructureForViaTree`

Analysis of performance bottlenecks in `UserPermissionProviderImpl.getActiveOUTreeStructureForViaTree`.

## Call Chain

```
getActiveOUTreeStructureForViaTree(permObject, att)
├── currentOrgUnit.getId()
├── getOrgUnitsFlatArray(permObject, att)
│   ├── getLoginTree()
│   │   ├── securityComponent.getOrgUnitBasIdsDefinedFor(...)
│   │   ├── employeeSaleWardFilter()                          ← ⚠️ Bottleneck 1
│   │   │   ├── employeeSaleDataProvider.getAllEmployeeSaleWardIds()  ← ⚠️ Bottleneck 2
│   │   │   ├── employeeSaleDataProvider.getProviderClinicIdsOfLinkedEmployees()
│   │   │   └── [predicate] per ward:
│   │   │       ├── employeeSaleWardIds.contains(id)          ← ⚠️ Bottleneck 3
│   │   │       └── getLinkedProviderClinicIds(id)            ← ⚠️ Bottleneck 4
│   │   └── orgUnitCache.getOrLoadTree().lookUpAndDown(...)
│   ├── orgUnitFetchApplier.apply(orgUnits, fetch)            ← ⚠️ Bottleneck 5
│   │   ├── setTypeAndParentIds(...)
│   │   ├── requisitionInfoCountSetter(...)
│   │   │   ├── requisitionSupport.countRequisitionBasketGroupByWardId(ids)
│   │   │   │   └── employeeSaleDataProvider.getAllEmployeeSaleWardIds()  ← ⚠️ DUPLICATED
│   │   │   ├── requisitionSupport.countApprovalPositionsGroupByOuId(...)
│   │   │   └── requisitionSupport.countDocumentationsToApprove(...)
│   │   └── employeeSaleDataProvider.getAllEmployeeSaleWardIds()  ← ⚠️ DUPLICATED
│   ├── discardAddresses(orgUnits)
│   ├── verifyPermission(orgUnits, permObject, att)
│   └── verifyWardActiveParameter(orgUnits)                   ← ⚠️ Bottleneck 6
└── createViaTreeStructure(orgUnits, currentOrgUnitId)
```

## Identified Bottlenecks

### 1. `verifyWardActiveParameter` — N+1 parameter queries
**File**: `UserPermissionProviderImpl.java:234-239`

For **each** ward/providedWard that is permitted, calls `parameterEngine.get(oue, Parameters.WardActive)` individually. Inside `ParameterEngine.internalGet()`, this triggers `entryService.findByNameAndOueId()` which calls the Helix resolution service per OUE. With dozens/hundreds of wards, this is an **N+1** problem — one DB/cache roundtrip per ward.

### 2. `getAllEmployeeSaleWardIds` — called **3 times** in the same request
**Called from**:
1. `employeeSaleWardFilter()` in `UserPermissionProviderImpl` (line 264)
2. `requisitionSupport.countRequisitionBasketGroupByWardId()` in `RequisitionSupport` (line 136)
3. `requisitionInfoCountSetter()` in `OrgUnitFetchApplier` (line 256)

Each call streams **all clinics** from the tree and calls `parameterEngine.get(clinicId, Parameters.EmployeeSaleWard)` for each clinic — another N+1 inside a method that's already called 3 times. **Total: 3 × (number of clinics) parameter lookups**.

### 3. `employeeSaleWardIds.contains(id)` — O(n) lookup on a `List`
**File**: `UserPermissionProviderImpl.java:266`

`getAllEmployeeSaleWardIds()` returns a `List<Integer>`. The predicate uses `.contains(id)` which is O(n). This is called for **each ward** in the login tree, making it O(n × m). Should be a `Set<Integer>`.

### 4. `getLinkedProviderClinicIds(id)` — called per ward inside the filter predicate
**File**: `UserPermissionProviderImpl.java:267, 281-290`

For each ward that is an employee-sale ward, this method:
- Calls `orgUnitCache.getOrLoadTree().getLinkedProviderIds(wardId)` 
- Then for each linked provider, calls `orgUnitCache.getOrLoadTree().getProviderClinic(wardId, providerId)`

This is nested iteration inside a per-ward predicate — O(wards × providers).

### 5. `orgUnitFetchApplier.apply()` with `withRequisitionCountInfo(true)` — 3 heavy DB queries
**File**: `OrgUnitFetchApplier.java:245-266`

When `permObject == null || permObject.equals(PERM_LOGIN)`, the fetch applier executes:
- `requisitionSupport.countRequisitionBasketGroupByWardId(ids)` — DB query + internal `getAllEmployeeSaleWardIds()`
- `requisitionSupport.countApprovalPositionsGroupByOuId(ids)` — DB query
- `requisitionSupport.countDocumentationsToApprove(ids)` — DB query

These 3 DB queries run for ALL wards and are **necessary** — `OrgUnitViaTreeNode` extends `OrgUnitDialogEntry` which carries `requisitionInfo` to the frontend. The main issue here is that `countRequisitionBasketGroupByWardId` internally calls `getAllEmployeeSaleWardIds()` again (see bottleneck 2), adding redundant parameter lookups on top of the DB queries.

### 6. `employeeSaleWardIds.contains(id)` inside `RequisitionSupport`
**File**: `RequisitionSupport.java:137`

Same O(n) list-contains problem as bottleneck 3: `StormLists.filter(wardIs, id -> !employeeSaleWardIds.contains(id))`.

## Summary of Root Causes

| # | Issue | Impact | Type |
|---|-------|--------|------|
| 1 | `verifyWardActiveParameter` N+1 | High | N+1 queries |
| 2 | `getAllEmployeeSaleWardIds` called 3× | High | Duplicated expensive work |
| 3 | `List.contains()` instead of `Set` | Medium | O(n) vs O(1) |
| 4 | `getLinkedProviderClinicIds` per ward | Medium | Nested iteration |
| 5 | 3 heavy requisition DB queries | Medium | Batch DB queries (hard to avoid) |
| 6 | `List.contains()` in RequisitionSupport | Low | O(n) vs O(1) |

## Possible Improvements

1. **Cache/batch `WardActive` parameter lookups** — bulk-load the parameter for all wards in one call instead of N individual calls.
2. **Cache `getAllEmployeeSaleWardIds()` result** — compute once and reuse across the request (e.g., pass as parameter or use request-scoped cache).
3. **Use `Set<Integer>` for `employeeSaleWardIds`** — convert the list to a `HashSet` at point of use.
4. **Pre-compute `getLinkedProviderClinicIds`** — batch-load all linked provider clinic IDs for all candidate wards at once rather than per-ward.
5. **Eliminate redundant `getAllEmployeeSaleWardIds()` calls** — pass the result through the call chain or compute it once in `getOrgUnitsFlatArray`.

## Time Estimation

### Improvement 1: Batch `WardActive` parameter lookups

| | Sin AI | Con AI |
|---|--------|--------|
| **Análisis & diseño** | 2h | 0.5h |
| **Implementación** | 4-6h | 1-2h |
| **Tests** | 3-4h | 1h |
| **Total** | **9-12h** | **2.5-3.5h** |

- **Complejidad**: Alta — requiere crear un método batch en `ParameterEngine` o `ParameterEntryService` (e.g. `findByNameAndOueIds(name, List<Integer>)`), lo que toca Helix resolution internals.
- **Archivos afectados**: `ParameterEntryServiceImpl`, `ParameterEngine`, `UserPermissionProviderImpl`
- **Tests afectados**: `UserPermissionProviderTest` (ya tiene `shouldGetActiveOrgUnitTree_disableConsideringWardActiveParameter`), posible test nuevo en `ParameterEntryServiceTest`
- **Riesgo**: Medio-alto — el resolution service de Helix puede no soportar batch nativo; alternativa: pre-fetch con query directa.

### Improvement 2+5: Cache `getAllEmployeeSaleWardIds()` (eliminar 3 llamadas duplicadas)

| | Sin AI | Con AI |
|---|--------|--------|
| **Análisis & diseño** | 1.5h | 0.5h |
| **Implementación** | 3-4h | 1-1.5h |
| **Tests** | 2-3h | 0.5-1h |
| **Total** | **6.5-8.5h** | **2-3h** |

- **Complejidad**: Media — requiere propagar el resultado cacheado a través del call chain (`UserPermissionProviderImpl` → `OrgUnitFetchApplier` → `RequisitionSupport`).
- **Archivos afectados**: `EmployeeSaleDataProvider`, `UserPermissionProviderImpl`, `OrgUnitFetchApplier`, `RequisitionSupport`
- **Tests afectados**: `UserPermissionProviderTest`, `OrgUnitExtensionFetchTest`, `RequisitionSupportTest`, `EmployeeSaleDataProviderTest`
- **Riesgo**: Medio — cambiar signatures de métodos públicos podría romper otros callers. Alternativa: cache en `EmployeeSaleDataProvider` con invalidación por request.

### Improvement 3+6: `List.contains()` → `Set.contains()`

| | Sin AI | Con AI |
|---|--------|--------|
| **Análisis & diseño** | 0.25h | 0.1h |
| **Implementación** | 0.5h | 0.1h |
| **Tests** | 0h | 0h |
| **Total** | **0.75h** | **0.2h** |

- **Complejidad**: Muy baja — cambio mecánico: `new HashSet<>(list)` en 2 lugares.
- **Archivos afectados**: `UserPermissionProviderImpl` (L264), `RequisitionSupport` (L137)
- **Tests**: Los tests existentes ya cubren esto. No se requieren tests nuevos.
- **Riesgo**: Nulo.

### Improvement 4: Pre-compute `getLinkedProviderClinicIds` en batch

| | Sin AI | Con AI |
|---|--------|--------|
| **Análisis & diseño** | 1h | 0.25h |
| **Implementación** | 2-3h | 0.5-1h |
| **Tests** | 1-2h | 0.5h |
| **Total** | **4-6h** | **1.25-1.75h** |

- **Complejidad**: Media — pre-computar un `Map<Integer, Set<Integer>>` wardId→providerClinicIds para todos los employeeSaleWards de una vez usando `orgUnitCache.getOrLoadTree()`.
- **Archivos afectados**: `UserPermissionProviderImpl` (`employeeSaleWardFilter`, `getLinkedProviderClinicIds`)
- **Tests afectados**: `UserPermissionProviderTest` (tests de employeeSale ya existentes cubren la lógica)
- **Riesgo**: Bajo — operación puramente en cache (OrgUnitTree), sin DB queries adicionales.

### Resumen Total

| Mejora | Sin AI | Con AI | Reducción |
|--------|--------|--------|-----------|
| 1. Batch WardActive | 9-12h | 2.5-3.5h | ~70% |
| 2+5. Cache getAllEmployeeSaleWardIds | 6.5-8.5h | 2-3h | ~65% |
| 3+6. List→Set | 0.75h | 0.2h | ~75% |
| 4. Batch providerClinicIds | 4-6h | 1.25-1.75h | ~70% |
| **TOTAL** | **20-27h** | **6-8.5h** | **~68%** |

### Notas

- **Quick wins**: Mejoras 3+6 (List→Set) se pueden hacer inmediatamente sin riesgo.
- **Mayor impacto**: Mejoras 1 y 2+5 combinadas eliminan la mayoría de queries redundantes.
- **Tests existentes**: `UserPermissionProviderTest` tiene 726 líneas con ~12 tests que cubren bien el flujo completo, incluyendo employeeSale, WardActive, y viaTree. La mayoría de cambios se validan con tests existentes.
- Los tiempos "Con AI" asumen pair-programming con asistente AI que conoce el codebase. Sin AI asume un dev que conoce el proyecto pero necesita trazar el código.
