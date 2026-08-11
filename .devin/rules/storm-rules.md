---
trigger: always_on
---

# Storm Rules

## General

- Follow the SOLID principles.
- Follow the DRY principle.
- Follow the KISS principle.
- Follow the YAGNI principle.
- Follow the Single Responsibility Principle.
- Follow the Open/Closed Principle.
- Follow the Liskov Substitution Principle.
- Follow the Interface Segregation Principle.
- Follow the Dependency Inversion Principle.
- comment code (and test code) only when explicitly requested.
- generate Javadocs only when explicitly requested.
- prefer java Stream over traditional loops.
- prefer StormLists, StormSets, MapUtils, com.cgm.storm.utils.collections.Streams over traditional collection libraries when possible; if the previous classes do not fit for the job, you can use traditional java collection framework.

## CRUD
- to save/delete data use: PersistenceHelper
- to retrieve data use: Jooq
- use MetaTables instead of Strings for table & field names
- for queries with jooq, prefer methods with "notDeleted"
- for queries with jooq with nested objects in result (classic ORM) use methods with "withAlias" and jooq.fetchList


## ComponentInterfaces
- ComponentInterfaces are annotated with com.cg.helix.mib.annotation.ComponentInterface
- its implementation is annotated with com.cg.helix.mib.server.annotation.Component
- generated methods are annotated as Procedure accessLevel = INTERNAL
- impl methods are annotated with com.cg.helix.persistence.transaction.annotation.Transactional for write operations
- impl methods are annotated with com.cg.helix.persistence.transaction.annotation.ReadOnly for read-only operations
- its test class has the same name as the interface, with Test as suffix. It extends from StormBaseIntegrationTest and is annotated with DatabaseTest and TestRuntime (testEnvironment PrivilegedLicensedTestEnvironment.class) 
- input/output collections are List

## 2nd Level Navigation Methods
Son métodos encargados de retornar colecciones de objetos relacionados a un objeto principal y con paginación. Tienen como entrada un objeto para filtrar y un objeto para paginar.
- se llaman findFor2ndLevelNav
- tiene un método "paralelo" findFor2ndLevelNavCount, retorna un long
- el parámetro de filtro es un objeto que contiene los campos para filtrar: <ObjetoPrincipal>2ndLevelFilter
- el parámetro de paginación es un objeto de tipo com.cg.helix.datasource.Range
- son definidos en interfaces que están anotadas con ComponentInterface y la implementación va en la clase derivada que está anotada con Component
- los tests se escriben en la clase de test de la implementación. Normalmente tiene el mismo nombre que la interface + Test
- algunos métodos pueden tener un parámetro adicional para especificar el orden de los resultados


## Testing
- use com.cgm.storm.utils.testing.Asserts when possible
### IntegrationTests 
- IntegrationTests extend from StormBaseIntegrationTest
- to create data prefer builders (instance variable) when possible. Ask for instructions if the needed builders are not available.