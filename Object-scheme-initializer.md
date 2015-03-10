Because default object mapping is limited in some cases, custom mapper implementation provided (extending default mapper).

Note: this is development time solution to quickly update scheme. Its usage in production is obviously limited.

### Default object scheme mapping

See [orient object mapping documentation](http://www.orientechnologies.com/docs/last/orientdb.wiki/Object-2-Record-Java-Binding.html) for object mapping
 ([and general object database page](http://www.orientechnologies.com/docs/last/orientdb.wiki/Object-Database.html)).

* Orient ignore package, so class may be moved between packages
* If model class extends some other class it will be also registered as separate scheme class.
* When entity field removed, orient will hold all data already stored in records of that field
* When entity field type changes, orient WILL NOT migrate automatically (you need to handle it manually, using custom scheme initializer or through
[orient studio](http://www.orientechnologies.com/docs/last/orientdb-studio.wiki/Home-page.html)).
* When class renamed orient will register it as new entity and you will have to manually migrate all data
(it's possible to use sql commands to rename entity in scheme)
* To use entity within optimistic transaction, it must have version field (annotated with @Version). You should add field manually or extend all entities from provided base class: `VersionedEntity`
* JPA annotations can be used to [define cascades](http://www.orientechnologies.com/docs/last/orientdb.wiki/Object-Database.html#cascade-deleting)
* JPA @Id annotation may be used to bind object id (String or Object to bind as RID)

### Graph types

Graph types are usual types with just one difference: its root class must extend V or E (for vertex or edge).
You may register scheme class (even with default orient mapper) and later make it as `extends V` and it will be valid vertex type, usable for graph api. Extended annotations support this case (@EdgeType, @VertexType).

### Extended mapper

Extended mapper provides additional annotations:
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

New annotations could be implemented easily as plugins.

Remember that scheme created from objects maintain same hierarchy as your objects. E.g. if you use provided `VersionedEntity` class as base class for entities, it will be also registered in scheme (nothing bad, you may not notice it).
But for graphs hierarchies its more important: both vertex and edge objects can't extend same class (root class in hierarchy must extend V or E).
So if you use `@VertexType` or `@EdgeType` annotations make sure their hierarchy not intersect.

### Usage

Mapper may be used directly: `ObjectSchemeInitializer`.

Two scheme initializer implementations provided:
* `PackageSchemeInitializer` - use all classes in package to init or update scheme (package should be specified as module constructor argument).
* `AutoScanSchemeInitializer` - search classpath for entities annotated with `@Persistent` annotation and use them to create/update scheme.

They can be enabled by `PackageSchemeModule` and `AutoScanSchemeModule` modules. 
Note: modules must be registered together with main `OrientModule`.

For example:

```java
install(new AutoScanSchemeModule("my.model.root.package"));
```

### How it works

Suppose we have model: 

```java
class Model extends BaseModel
```

When model class is registered (note that this will be performed by scheme module automatically)

```java
objectSchemeInitializer.register(Model.class);
```

Its hierarchy parsed and first BaseModel class registered and then Model class.

During registration initializer lookups all type and field extensions and execute them before and after orient registration.

To avoid registration of same base classes many times, registered classes are cached and not processed next time.
Usually, scheme initialization is performed on application startup so you should not notice cache presence.
But if you need to register class one more time, you may clear cache manually:

```java
objectSchemeInitializer.clearModelCache();
```

### Extensions

Two types of extensions supported: type and field extensions.
Extensions are resolved from annotations: extension annotation must be annotated with one of @SchemeTypeInit or @SchemeFieldInit. This annotation contains extension class, which is instantiated by guice.
No explicit registration required for extension: it's always resolved from found annotation.

Both type and field extension interfaces (`TypeExtension`, `FieldExtension`) contains before and after methods.
Before called before registering class with orient default mechanism and after - after registration.

Extensions are ordered according to @Order annotation on extension class.

Consider using singleton scope extensions. If you will choose prototype scope, then single extension instance will be used for both before and after calls. But different instance will be used for different model classes.

`SchemeDescriptor` object is passed to all extension methods and contains some basic context info. Extension may need to modify descriptor state: e.g. if extension drops existing class in before method, it must set descriptor.initialRegistartion = true.

All provided annotations are extensions. Use them as examples.

`AbstractObjectInitializer` may be used as base class for custom classpath scan model resolution strategy.