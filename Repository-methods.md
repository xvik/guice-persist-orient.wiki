Repository methods:
* `@Query`  - select/update/insert query
* `@Function` - function call
* `@Script` - script call (sql, js etc)
* `@AsyncQuery` - async query call
* `@Delegate` - delegate call to other bean method

## Command methods

@Query, @Function, @Script and @AsyncQuery use orient commands for execution and referenced below as command methods.

### Common command options

All command methods annotations has two options:
* returnAs - defines required collection implementation
* connection - defines required connection

Most of the time they are not needed.

ReturnAs example:

```java
@Query(value = "select from Model", returnAs = TreeSet.class)
Set<Model> select()
```

Method will return TreeSet as result (for example, we want sorted results).

Connection example:

```java
@Query(value = "select from Model", connection = DbType.OBJECT)
List select()
```

Result is not generified, so without hint document connection would be selected for method and result will be
List<ODocument>. With connection hint actual result will be List<Model>.

Another case, when it might be useful is custom converter. For example, you want to convert results to some DTO object, but your converter converts model objects. If you will not use hint:

```java
@Query("select from Model")
@ModelDTOConverter
List<ModelDTO> select()
```
This will not work, because document connection will be selected and converter expects objects. 
When we set connection hint (`connection = DbType.OBJECT`), everything will work as planned.

NOTE: @ModelDTOConverter does not exist, it's just hypothetical result converter extension you could write, using extension api.

### Parameters

Commands support positional and named parameters:

```java
@Query("select from Model where name = ?")
List<Model> positional(String name)

@Query("select from Model where name = :name")
List<Model> named(@Param("name") String name)
```

Positional may be used as named too:
```java
@Query("select from Model where name = :0")
List<Model> positional(String name)
```

For example, script will not work with '?' positional but works which ':0' named-positional.

### El variables

All commands support el variables.

For example:

```java
@Query("select from ${type}")
List selectAll(@ElVar("type") String type);
```

Such variables are inserted into query string before actual execution.
In theory may be used even to provide sql parts, but be careful with it.

By default you can use generics as el variables:

```
select from ${T}
```

where T is generic of query method declaring class (read more about hierarchies below).

### @Query

Query methods used for queries (select/update/insert).

Select query:

```java
@Query("select from Model where name=?")
List<Model> select(String name)
```

Update query:

```java
@Query("update Model set name = ? where name = ?")
int update(String to, String from)
```
Update query return type could be `void`, `int`, `long`, `Integer` and `Long`.

Insert query:

```java
@Query("insert into Model (name) values (?)")
Model insert(String name)
``
Internally OSQLSynchQuery used for selects and OCommandSQL for updates and inserts.

Documentation links:
* [SQL](http://www.orientechnologies.com/docs/last/orientdb.wiki/SQL.html)
* [functions](http://www.orientechnologies.com/docs/last/orientdb.wiki/SQL-Functions.html)
* [methods](http://www.orientechnologies.com/docs/last/orientdb.wiki/SQL-Methods.html)
* [fields](http://www.orientechnologies.com/docs/last/orientdb.wiki/Document-Field-Part.html)
* [attributes](http://www.orientechnologies.com/docs/last/orientdb.wiki/SQL-Where.html#record-attributes)
* [default variables](http://www.orientechnologies.com/docs/last/orientdb.wiki/SQL-Where.html#variables)
* [traverse](http://www.orientechnologies.com/docs/last/orientdb.wiki/SQL-Traverse.html)
* [query indexes](http://www.orientechnologies.com/docs/last/orientdb.wiki/SQL.html#automatic-usage-of-indexes)

### @Function

Function methods execute [function](http://www.orientechnologies.com/docs/last/orientdb.wiki/Functions.html).

For example, suppose we create a function like this:

```sql
CREATE FUNCTION function1 "select from Model" LANGUAGE SQL
```

Now we can call it like this:

```java
@Function("function1")
List<Model> select(String name)
```

Internally OCommandFunction used.

### @Script

Allows you to write small scripts in [sql](http://www.orientechnologies.com/docs/last/orientdb.wiki/SQL-batch.html), [javascript](http://www.orientechnologies.com/docs/last/orientdb.wiki/Javascript-Command.html) or any other scripting language.

For example:

```java
@Script("begin" +
  "let account = create vertex Account set name = :name" +
  "let city = select from City where name = :city" +
  "let edge = create edge Lives from $account to $city" +
  "commit retry 100" +
  "return $edge")
Edge linkCity(@Param("name") String name, @Param("city") String city)
```

By default SQL language used for commands.

Example of javascript command:

```java
@Script(language = "javascript", value =
 "for( i = 0; i < 1000; i++ ){" +
     "db.command('insert into Model(name) values (\"test'+i+'\")');" +
 "}")
void jsScript()
```

Note that in some cases script allows you to avoid OConcurrentModificationException:

```java
@Script("begin" +
  "update Model set name = :0" +
  "commit")
void update(String name)
```

This may be not the best way in all cases, but it works (due to implementation specifics simple query will fail in concurrent cases).
Also, note as positional parameter used as named. Script doesn't work with positional parameters, but it works like this.

Internally OCommandScript used.

### @AsyncQuery

Executes query [asynchronously](http://www.orientechnologies.com/docs/last/orientdb.wiki/Document-Database.html#asynchronous-query). 
Note that asynchronous execution works only with remote connection. In local connection it will be executed synchronously.

Example: 

```java
@AsyncQuery("select from Model")
void select(@Listen OCommandResultListener listener)
```

Returned result will be passed to provided listener (always as ODocument).

Internally OSQLAsynchQuery used.

### Command parameter annotations

* `@Param` - named parameter
* `@ElVar` - query variable value (substituted in string before query execution)
* `@Var` - orient command variable ($var), may be used by query during execution
* `@Skip` and `@Limit` - orient pagination
* `@FetchPlan` - defines fetch plan for query
* `@Listen` - to provide query listener (required for async queries)
* `@DynamicParams` - map dynamic count of parameters from array/collection/map

### Command amend annotations

* `@Timeout` - defines query timeout and timeout strategy
* `@LockStrategy` - defines query lock strategy

## Delegate method

### Delegate parameter annotations

* `@Generic` - generic type value of caller repository (now exact class could be specified where to search generic)
* `@Repository` - caller repository instance
* `@Connection` - db connection object, selected by repository method