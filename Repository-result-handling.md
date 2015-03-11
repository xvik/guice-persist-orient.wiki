## Connection type detection

It is very important to define complete return type, because connection type is detected from method return type. 
If you specify generic for returned collection (or iterator) or use typed array (not Object[]) or in case of single element, connection type will be detected like this:
* If returned class is registered with object entity manager, object connection will be used
* If `ODocument` class returned - document connection used 
* If `Vertex` or `Edge` classes returned - graph connection

Connection type directly affects produced objects: the same query will return different result objects, executed with different connections.

But, for example, even if you try to select not object itself, but fields you will get ODocument, even in object connection (kind of result set in jdbc). For such case document connection will be selected (according to return type).

## Return types

You can use: `Iterable`, `Collection`, `List`, `Set`, any collection implementation, array, single element or `Iterator` as return type.
Single elements (single object return) may be wrapped with `Optional` (guava (com.google.common.base.Optional) 
or jdk8 (java.util.Optional)). Collections should not be wrapped with optional, because repository method should never return null for collection or array. 

Query execution result will be converted in accordance with specified return type.

Note: examples below shows query usage, but conversion mechanism is applied to all kinds of methods (e.g. delegate).

For example: 
```java
@Query("select from Model")
Model selectAll()
```

Returns List<Model>, but converter will take just first element (or null if empty) and return just it.

Here first result of returned list is wrapped with optional by converter:

```java
@Query("select from Model")
Optional<Model> selectAll()
```

The same for array (returned list will be converted to array):

```java
@Query("select from Model")
Model[] selectAll()
```

Sometimes it may be desirable to change default returned collection implementation, e.g. to sort elements:

```java
@Query("select from Model", returnAs = TreeSet.class)
Set<Model> selectAll()
```

TreeSet collection will be returned. The same result will be if set method return type to TreeSet 
(but it's not best practice to define implementation as return type).

## Result projection

In orient, when you query for some aggregated function (like count) or selecting just one field, ODocument
or Vertex objects will be returned (for document/object and graph connections). This is usually not the desired behavior.

Projection is unwrapping from document or vertex if it contains just one property. Unwrapping is triggered by return type, e.g.

```java
@Query("select count(@rid) from Model")
int getCount();
```

Here return type is int, but actual query will return ODocument. Result converter will detect this, look that document contains just one field (count) and return just this field value. 
Note that actual field value could be long or double, conversion to int will also be performed automatically.
If return type would be ODocument - no conversion will occur.

When we need just one field from multiple rows:

```java
@Query("select name from Model")
String[] getNamesArray();
```

Query returns collection of ODocument, but result converter will look return type and unwrap documents returning simple array.

Automatic projection will work ONLY with array: if you try to set return type as List<String> you will actually get list of documents (due to type erasure this would be valid in runtime). Detection not implemented for collections because at least one element is required to check, but orient tends to return iterators (for graph connection), which mean entire iterator must be repackaged to a new one just for one check (probably redundant). To reduce this overhead, projection is triggered only by arrays (easy to check - no overhead).

For graph connection this will also work:

```java
@Query(value = "select name from Model", connection=DbType.GRAPH)
String[] getNamesArray();
```

This time orient will return Vertex instances and result converter will look if vertex contains just one property and unwrap single value.

Special case: by default, result converter took first collection element if single result required. So projection may be used like this:

```java
@Query("select name from Model")
String getNamesArray();
```

Here collection reduced to one element and single element projected to string value.

## Default converter override

Default converter logic may be overridden in guice module, by simply registering new implementation:

```java
bind(ResultConverter.class).to(CustomResultConverter.class)
```

## Result extensions

Out of the box two extensions provided:
* `@NoConversion` - disables any conversion
* `@DetachResult` - detaches objects (in object connection proxies will be returned, which will not work outside of transaction).

For example:

```java
@Query("select from Model")
@NoConversion
Model selectAll()
```

This query will fail to execute, because of class cast exception: returned List<Model> can't be catsted to Model.

### Detaching results

Results detaching may be used only with object connection (will be always the case when expected result is model class (or collection of model classes)).

```java
@Query("select from Model")
@DetachResult
List<Model> selectAll()
```

This may be important if you use small transaction scopes, e.g. if method above represent transaction scope,
then if we will call it without detach converter, then any attempt to access list object field will fail:
returned proxies doesn't work without transaction.

Note that used detach method will completely unproxy entire object tree. If for example, you use remote connection
with fetch plan, then detach will load entire graph during detaching.

In most cases detach shoud be not needed, because most likely entire business logic will be covered with transaction.

You can use this extension as reference to writing your own conversion extension.