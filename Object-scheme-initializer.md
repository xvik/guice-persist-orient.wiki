**DEPRECATED** Documentation was moved into new [docuemntation site](http://xvik.github.io/guice-persist-orient/)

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

Most useful are id and version mapping:

```java
@Id
private String id;
@Version
private Long version;
```

Version property is required for optimistic transactions (enabled by default).

### Graph types

Graph types are usual types with just one difference: its root class must extend V or E (for vertex or edge).
You may register scheme class (even with default orient mapper) and later make it as `extends V` and it will be valid vertex type, usable for graph api. Extended annotations support this case (@EdgeType, @VertexType).

### Extended mapper

Extended mapper provides additional annotations:

Class:
* [@EdgeType](#edgetype) - register class as edge type
* [@VertexType](#vertextype) - register class as vertex type
* [@RenameFrom](#renamefrom) - renames existing scheme class before class registration
* [@Recreate](#recreate) - drop and create fresh scheme on each start
* [@CompositeIndex](#compositeindex) - creates composite index for class (index span multiple properties)
* [@CompositeLuceneIndex](#compositeluceneindex) - creates composite lucene index for class (index span multiple properties)
* [@DropIndexes](#dropindexes) - drops existing indexes on start

Field:
* [@RenamePropertyFrom](#renamepropertyfrom) - renames existing scheme property before class registration
* [@Index](#index) - creates index for annotated field
* [@FulltextIndex](#fulltextindex) - creates fulltext index for annotated field
* [@LuceneIndex](#luceneindex) - creates lucene index for annotated field
* [@Readonly](#readonly) - marks property as readonly
* [@ONotNull](#onotnull) - marks property as not null
* [@Mandatory](#mandatory) - marks property as mandatory
* [@CaseInsensitive](#caseinsensitive) - marks property as case insensitive

New annotations could be implemented easily as plugins.

All annotations are safe: they may remain in model even after performing required action (they will just do nothing). This makes possible to use them as simple migration mechanism (but its better to use something stronger for production).

Remember that scheme created from objects maintain same hierarchy as your objects. E.g. if you use provided `VersionedEntity` class as base class for entities, it will be also registered in scheme (nothing bad, you may not notice it).
But for graphs hierarchies its more important: both vertex and edge objects can't extend same class (root class in hierarchy must extend V or E).
So if you use `@VertexType` or `@EdgeType` annotations make sure their hierarchy not intersect.

See documentation:
* [Classes](http://www.orientechnologies.com/docs/last/orientdb.wiki/SQL-Alter-Class.html)
* [Properties](http://www.orientechnologies.com/docs/last/orientdb.wiki/SQL-Alter-Property.html)
* [Indexes](http://www.orientechnologies.com/docs/last/orientdb.wiki/Indexes.html) ([create index](http://www.orientechnologies.com/docs/last/orientdb.wiki/SQL-Create-Index.html))

#### @EdgeType
Register class as edge type. On scheme level it means root class must extend E

So in simple case `YourModel extends E`, in hierarchy case `YourModel extends YourBaseModel extends E`

Defined on model type:

```java
@EdgeType
public class MyModel {...}
```

If class already registered and its root type does not have assigned superclass, it would be changed to edge type, otherwise error thrown.

NOTE: since v3.2.0 (orient 2.1) multiple inheritance is available and annotation will assign superclass *directly for current class*. If any class in hierarchy already extends E then nothing will be done. If any class in hierarchy extends V exception will be thrown (class can't be edge and vertex at the same time)

#### @VertexType
Register class as vertex type. On scheme level it means root class must extend V

So in simple case `YourModel extends V`, in hierarchy case `YourModel extends YourBaseModel extends V`

Defined on model type:

```java
@VertexType
public class MyModel {...}
```

If class already registered and its root type does not have assigned superclass, it would be changed to vertex type, otherwise error thrown.

NOTE: since v3.2.0 (orient 2.1) multiple inheritance is available and annotation will assign superclass *directly for current class*. If any class in hierarchy already extends V then nothing will be done. If any class in hierarchy extends E exception will be thrown (class can't be edge and vertex at the same time)

#### @RenameFrom 
Renames existing scheme class before class registration.
This is important when you rename class to preserve all data under new class name.

Note, that orient ignores package, so changing model package doesn't need rename.

Suppose your class was named `MyModel` and you rename it to `MyCoolModel`.
To properly migrate data:

```java
@RenameFrom("MyModel")
public class MyCoolModel {...}
```

If MyModel doesn't exist in scheme, no action will be performed. If both classes exist in scheme, error will be thrown.

#### @Recreate
Drop annotated class scheme definition before class registration (ofc, data also dropped).

```java
@Recreate
public class MyCoolModel {...}
```

May be used for one-time run in development environment to cleanup model scheme.

#### @CompositeIndex 
Creates composite index (index span multiple properties).

```java
@CompositeIndex(name = "test", type = OClass.INDEX_TYPE.NOTUNIQUE, fields = ["foo", "bar"])
public class MyModel {...}
```

For multiple indexes creation use wrapper:
```java
@CompositeIndex.List({
   @CompositeIndex(name = "test", type = OClass.INDEX_TYPE.NOTUNIQUE, fields = ["foo", "bar"])
   @CompositeIndex(name = "test2", type = OClass.INDEX_TYPE.DICTIONARY, fields = ["foo", "bar"])
})
public class MyModel {...}
```

Note that index names are global in orient, so define unique names.

If index with specified name is registered, and index type is the same nothing will be done.
If existing index type is different - it will be recreated with required type.

If existing index build with different fields, error will be thrown.

#### @CompositeLuceneIndex

Creates composite [lucene fulltext index](http://orientdb.com/docs/last/orientdb-lucene.wiki/Full-Text-Index.html) (index span multiple properties).

[Orient-lucene](https://github.com/orientechnologies/orientdb-lucene/wiki) dependency must be installed to use lucne index.

```java
@CompositeLuceneIndex(name = "test", fields = ["foo", "bar"], analyzer = EnglishAnalyzer)
public class MyModel {...}
```

For multiple indexes creation use wrapper:
```java
@CompositeIndex.List({
   @CompositeLuceneIndex(name = "test", fields = ["foo", "bar"])
   @CompositeLuceneIndex(name = "test2", fields = ["foo", "bar"], analyzer = EnglishAnalyzer)
})
public class MyModel {...}
```

Note that index names are global in orient, so define unique names.

If index with specified name is registered, and index type is the same nothing will be done.
If existing index created with different analyzer - it will be recreated with required analyzer.

If existing index build with different fields or it's not lucene index, error will be thrown.

#### @DropIndexes
Drops existing indexes.

```java
@DropIndexes({"test1", "test2"})
public class MyModel {...}
```

Index drop executed before registration and index creation annotations register indexes after class registration, so drop may be used to re-build index.

#### @RenamePropertyFrom
Renames existing scheme property before class registration.
If you rename property, orient scheme mapper simply creates new property, so if you have data
in db it will not be visible for new property.

```java
public class MyModel {
   @RenamePropertyFrom("foo")
   private String bar;
}
```

If specified old property does not exist, no action will be performed.

If both properties exist error will be thrown.

#### @Index
Creates [index](http://orientdb.com/docs/last/orientdb.wiki/Indexes.html) for annotated field.

```java
public class MyModel {
   @Index(OClass.INDEX_TYPE.NOTUNIQUE)
   private String foo;
}
```

If index name not defined it will be created by convention: <class name>.<field name>.
For example above it will be "MyModel.foo"

For multiple indexes creation use wrapper:
```java
public class MyModel {
   @Index.List([
            @Index(value = OClass.INDEX_TYPE.NOTUNIQUE, name = "test1"),
            @Index(value = OClass.INDEX_TYPE.FULLTEXT, name = "test2")
    ])
   private String bar;
}
```

In this case name is required (only one index may use default name).

Note that index names are global in orient, so define unique names.

If index with specified name is registered, and index type is the same nothing will be done.
If existing index type is different - it will be recreated with required type.

If existing index build with different fields, error will be thrown.

Use [@CaseInsensitive](#caseinsensitive) on properties to make index case-insensitive.

#### @FulltextIndex

Creates [fulltext index](http://orientdb.com/docs/last/orientdb.wiki/FullTextIndex.html) for annotated field.
Fulltext index may be created with `@Index` annotation too, but this one allows to override default parameters.

```java
public class MyModel {
   @FulltextIndex(
            indexRadix = false,
            ignoreChars = "'",
            separatorChars = "!?",
            minWordLength = 5,
            stopWords = ["of", "the"])
   private String foo;
}
```

When no annotation parameters specified - default values will be used (default in annotation are the same as orient defaults).

If index name not defined it will be created by convention: <class name>.<field name>.
For example above it will be "MyModel.foo"

If index with specified name is registered, and index type and parameters are the same then nothing will be done.
If existing index type is different or parameters are different - it will be recreated with required type or parameters.

If existing index build with different fields or type different from FULLTEXT or FULLTEXT_HASH_INDEX, error will be thrown.  

#### @LuceneIndex

Creates [lucene fulltext index](http://orientdb.com/docs/last/orientdb-lucene.wiki/Full-Text-Index.html) for annotated field.

[Orient-lucene](https://github.com/orientechnologies/orientdb-lucene/wiki) dependency must be installed to use lucene index.

```java
public class MyModel {
    @LuceneIndex(EnglishAnalyzer)
   private String foo;
}
```

When analyzer is not specified default StandardAnalyzer will be used

If index name not defined it will be created by convention: <class name>.<field name>.
For example above it will be "MyModel.foo"

If index with specified name is registered, and index type is the same then nothing will be done.
If existing index type is lucene with different analyzer - it will be recreated with required analyzer.

If existing index build with different fields or its not lucene index then error will be thrown.  

#### @Readonly
Marks property as readonly (orient scheme marker)

```java
public class MyModel {
    @Readonly
    private String foo;
}
```

May be used to unset readonly marker:

```java
public class MyModel {
    @Readonly(false)
    private String foo;
}
```

#### @ONotNull
Marks property as not null (orient scmeme marker)

```java
public class MyModel {
    @ONotNull
    private String foo;
}
```

May be used to unset not null marker:

```java
public class MyModel {
    @ONotNull(false)
    private String foo;
}
```
Annotation prefixed to avoid conflicts with javax validation NotNull.

#### @Mandatory
Marks property as mandatory (orient scmeme marker)

```java
public class MyModel {
    @Mandatory
    private String foo;
}
```

May be used to unset mandatory marker:

```java
public class MyModel {
    @Mandatory(false)
    private String foo;
}
```

#### @CaseInsensitive

Marks property as case insensitive. Case insensitive properties (collate ci) are matched in case insensitive way:

```sql
select from MyModel where name = 'Test'
```

If property `name` is case insesnsitive then record with name `test` (for example) will be matched.

```java
public class MyModel {
    @CaseInsensitive
    private String foo;
}
```

May be used to unset ci marker:

```java
public class MyModel {
    @CaseInsensitive(false)
    private String foo;
}
```

Marking property ci also affects indexes, created on this property - they are also become ci.
In orient ci marker for index and property are different, but if property is ci - index become ci and if index marked as ci then quite possible it will be used when you query by this property - so it may seem that property is ci too. Always marking property as ci (with annotation) removes confusion and grants more consistent behaviour.

So when you need case-insensitive index use both annotations:

```java
public class MyModel {
    @CaseInsensitive
    @Index(...)
    private String foo;
}
```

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