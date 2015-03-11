v3 brings orient 2 compatibility and contains many breaking changes.

## Breaking changes

### Core

##### Pools

Pools no more maintain different connections for different connection type (document, object, graph).
Now all changes inside transaction are visible between all connections. 
If your logic relies on separate transactions in different connections, you would have to either rewrite it or write custom pool implementations.

Also, connection check on start is now pool responsibility (was `DatabaseManager`).

OPartitionedDatabasePool now used instead of deprecated ODatabaseDocumentPool

##### Core api

If you're using `Provider` for connections or `TxTemplate` or `SpecificTxTemplate`, consider now using `PersistentContext`, which combines features of connection provider and template classes (low level classes may be still used). TxTemplates now wraps checked exceptions into runtime, so no try catch required anymore.

##### Shortcut modules

If used `AutoScanSchemeOrientModule` or `PackageSchemeOrientModule`, then they are renamed now into `AutoScanSchemeModule` and `PackageSchemeModule`. Both classes now should be used **together** with `OrientModule`.

Graph and edge types registration was refactored to more generic extension for orient class registration mechanism (see below). 

Option schemeMappingPackage was removed from `OrientModule`. It was moved to shortcut modules.

##### Exceptions

All specific exceptions now organized into the hierarchy.

### Finders

Finders now renamed to repository, following spring-data like repository pattern. As before, its not limited to repositories and may be used for simple daos or as supplement methods for dao classes.

FinderModule renamed to RepositoryModule.

##### Deprecated api

Deprecated methods in FinderModule (to register finder interfaces directly in module and classpath scan ability to automatically register finder beans) now removed.

Now either directly register beans in guice:

```java
bind(MyInterfaceDao.class).to(DynamicClassGenerator.generate(MyInterfaceDao.class)).in(Singleton.class)
```  

or use `ProvidedBy` annotation:

```java
@ProvidedBy(DynamicSingletonProvider.class)
public interface MyInterfaceDao
```

##### Usage changes

Finders internals was completely re-written to plugin architecture. Also, external (not owned) annotations are not used anymore. Many new features was added (see below).

Replacements:
* @Finder --> `@Query` and `@Function`.
* @Placeholder --> `@ElVar` (@PlaceholderValues annotation was removed and its logic is merged inside @ElVar; placeholder now can be any type)
* @Named --> `@Param` (named parameter binding)
* @FirstResult --> `@Skip`
* @MaxResults --> `@Limit`
* @FinderDelegate --> `@Delegate` (also removed restriction for top level methods only)
* @FinderGeneric --> `@Generic`
* @FinderInstance --> `@Repository`
* @FinderDb --> `@Connection`
* @Use annotation removed, now repository annotations contains optional connection type attribute

##### Finders cache

`FinderDescriptorFactory` renamed to `MethodDescriptorFactory`. So cache now may be disabled like this:

```java
MethodDescriptorFactory.disableCache();
```

Or with property

```
ru.vyarus.guice.persist.orient.repository.core.MethodDescriptorFactory.cache=false
```

##### Mixins

Default mixins renamed:

* ObjectCrudMixin -> `ObjectCrud`
* DocumentCrudMixin -> `DocumentCrud`
* PaginationMixin -> `PageSupport`

`ObjectCrud` now have methods to detach objects (unproxy), because orient 2 denies using proxies outside of transactions (new finder annotation @DetachResult could automatically detach objects).

`DocumentCrud` now has create() method to crete document inside transacion, because orient 2 doesn't allow to create documents in transaction.

## New features

### Core

`PersistentContext` introduced as universal access point for most core api classes (merges `Provider`, `TxTemplate`, `SpecificTxTemplate` abilities).

##### Scheme object mapping

Extension to orient class scheme mapping mechanism introduced: `ObjectSchemeInitializer`.
Additional scheme annotations:
* `@EdgeType` - register class as edge type
* `@VertexType` - register class as vertex type
* `@RenameFrom` - renames existing scheme class before class registration
* `@Recreate` - drop and create fresh scheme on each start
* `@CompositeIndex` - creates composite index for class (index span multiple properties)
* `@DropIndexes` - drops existing indexes on start
* `@RenamePropertyFrom` - renames existing scheme property before class registration
* `@Index` - creates index for annotated field
* `@Readonly` - marks property as readonly
* `@ONotNull` - marks property as not null
* `@Mandatory` - marks property as mandatory

Extensions supported and new annotations could be added easily.

`AbstractObjectInitializer` may be used as base class for custom model classpath scan resolver (default resolves allows map all classes in package and all classes annotated with `@Persistent`)

##### Retry

`@Retry` annotation added to catch `ONeedRetryException`s (e.g. ConcurrentModificationException) and retry method.
Must be used outside of transaction (but possible on the same method with `@Transactional`), because exception is thrown only on commit and it doesn't make sense to use it inside transaction (error thrown on impropriate usage).

##### Tx user change

`UserManager` now able to change user inside transaction (before it was able to change user only outside tx).
May be also called from `PersistentContext`.
This may be very handy if orient security model is used: changing tx user will let orient track security rules.

### Repository

Finders was completely rewritten to plugin architecture. Many plugins added.

Repository methods:
* `@Query`  - select/update/insert query
* `@Function` - function call
* `@Script` - script call (sql, js etc)
* `@AsyncQuery` - async query call
* `@Delegate` - delegate call to other bean method

@Query, @Function, @Script and @AsyncQuery use orient commands for execution and referenced below as command methods.

Command methods parameters annotations:
* `@Param` - named parameter
* `@ElVar` - query variable value (substituted in string before query execution)
* `@Var` - orient command variable ($var), may be used by query during execution
* `@Skip` and `@Limit` - orient pagination
* `@FetchPlan` - defines fetch plan for query
* `@Listen` - to provide query listener (required for async queries)
* `@DynamicParams` - map dynamic count of parameters from array/collection/map

Delegate method parameters annotations:
* `@Generic` - generic type value of caller repository (now exact class could be specified where to search generic)
* `@Repository` - caller repository instance
* `@Connection` - db connection object, selected by repository method

Command methods amend annotations:
* `@Timeout` - defines query timeout and timeout strategy
* `@LockStrategy` - defines query lock strategy

Result annotations:
* `@NoConversion` - disable default result conversion logic
* `@DetachResult` - detaches result objects (list or simple object): returned result will contain simple objects instead of proxies

Custom extensions could be written: custom methods, custom parameters, amend and result conversion extensions.

Global amend extensions could be registered using `AmendExtensionsService` (e.g. to add some modication for all executed commands).