## Command methods

Toc
* General info
  * [common command options](#common-command-options)
  * [parameters processing](#parameters)
  * [el variables](#command-amend-annotations)
* [supported parameter annotations](#command-methods-parameter-annotations)
* [supported amend annotations](#command-methods-parameter-annotations)

The following methods are using orient commands for execution and called command methods.
* [@Query](#query)  - select/update/insert query
* [@Function](#function) - function call
* [@Script](#script) - script call (sql, js etc)
* [@AsyncQuery](#asyncquery) - async query call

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

Another example is oauth providers connection: suppose you have multiple auth providers and user object has property for each provider id. To avoid writing multiple queries for searching user by provider id, we can do like this:

```java
@Query("select from User where ${provider} = ?")
Optional<User> findByProvider(@ElVar("provider") AuthProvider provider, String providerId);
```

Where AuthProvider is enum:

```java
public enum AuthProvider {
   google, facebook, twitter
}
```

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
```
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

### Command methods parameter annotations

* [@Param](#param) - named parameter
* [@ElVar](#elvar) - query variable value (substituted in string before query execution)
* [@RidElVar](#ridelvar) - extract rid from provided object, document, vertex, string orid and insert into query
* [@Var](#var) - orient command variable ($var), may be used by query during execution
* [@Skip and @Limit](#skip-and-limit) - orient pagination
* [@FetchPlan](#fetchplan) - defines fetch plan for query
* [@Listen](#listen) - to provide query listener (required for async queries)
* [@DynamicParams](#dynamicparams) - map dynamic count of parameters from array/collection/map

#### @Param

Marks named parameter query parameter. Parameter may be of any type, supported by orient.
For example, if ODocument passed, orient will use it as @rid. 

```java
@Query("select from Model where name = :name")
List<Model> findByName(@Param("name") String name);
```

You are not restricted to use only this annotation: you may write your own extension annotation (e.g. to add some additional validations).

#### @ElVar

Marks parameter as [el variable](#el-variables) (variables are substituted in query before execution).

```java
@Query("select from Model where ${prop} = ?")
List<Model> findBy(@ElVar("prop") String prop, String value);
```

Any type could be used for variable. Value is converted to string using object.toString.
Null value converted to empty string ("").

If Class used as variable then only class name will be used, for example:

```java
@Query("select from ${model}")
List<Model> findAll(@ElVar("model") Class model);
```

It is safe to use Class, Enum, Number (int, long etc), Character types, because they not allow sql injection.
But when string or raw object used as value, you can define a list of allowed values to avoid injection:

```java
@Query("select from Model where ${prop} = ?")
List<Model> findAll(@ElVar(value = "prop", allowedValues = {"name", "nick"}) String prop, String value);
```

Now if provided value is not "name" or "nick" exception will be thrown.

If you use String variable without list of allowed values, warning will be shown in log (possible injection).
If you 100% sure that it's safe, you can disable warning:

```java
@Query("select from Model where ${cond}")
List<Model> findWhen(@ElVar(value = "cond", safe = true) String cond);
...
repository.findWhen("name='luke' and nick='light'")
```

Also, safe marker documents method safety (kind of "yes, I'm sure").

#### @RidElVar

A special [el variable](#elvar) to extract rid from provided object, document, vertex, ORID (object or string) and set as el variable.

It is implemented as el variable and not as parameter because current orient sql parser works not so well in some cases. For example, query like `create edge from ? to ?` will not work with parameters (named too) and the only way to make it work is to embed rids directly into query `create edge from #12:1 to #12:10`.

```java
@Query('select from (traverse out from ${id})')
List<Model> string(@RidElVar("id") String id)

@Query('create edge MyEdge from ${from} to ${to}')
void createEdge(@RidElVar("from") Object from, @RidElVar("to") Object to)
```

NOTE: from the first example it looks like `@RidElVar` could be replaced with simple `@ElVar`, but it's not: `@ElVar` will complain on string parameter because it's not safe for injection. @RidElVar always validate that provided string is valid rid (e.g. #12:11) and fail if string is not (guards from injection).

You may use any supported type as variable type: ODocument, object model type, ORID, String, Vertex, Edge. By using exact type you can restrict method contract. Or use `Object` to accept all possible values (simplify usage when multiple apis used).

Also, may be used for collections, arrays (or varargs). Such types will be inserted as "[rid1, rid2, rid3]" into query.

```java
@Query("select from (traverse out from ${ids})")
public List doSmth(@RidElVar("ids") List<ODocument> ids)

@Query("select from (traverse out from ${ids})")
public List doSmth(@RidElVar("ids") Vertex... ids)
```

Objects inside collection may be of any supported type (even different objects).

#### @Var

Marks parameter as [command variable](http://www.orientechnologies.com/docs/last/orientdb.wiki/SQL-Query.html#let-block).

In contrast to el vars, these variables are used during query execution:

For example,

```java
@Query('select name from Model where name in $tst')
String[] findByName(@Var("tst") List tst);
```

Not the best example (could be easily rewritten with sql parameter), but it just demonstrates usage.

#### @Skip and @Limit 

Annotates [pagination](http://www.orientechnologies.com/docs/last/orientdb.wiki/Pagination.html) parameters (of course, may be used separately). 

```java
@Query("select from Model")
List<Model> getAll(@Skip int skip, @Limit int limit);
```

Parameter type may be any Number type (Integer, Long etc)

See bundled `Pagination` mixin as usage example.

#### @FetchPlan

Annotates parameter as [fetch plan](http://www.orientechnologies.com/docs/last/orientdb.wiki/Fetching-Strategies.html) value. 
This is useful for universal queries to use different fetch plans with different calls.

```java
@Query("select from Model")
List<Model> selectAll(@FetchPlan String plan);
```

Only String parameter type may be used. 
Default fetch plan may be specified:

```java
@Query("select from Model")
List<Model> selectAll(@FetchPlan("*:0") String plan);
```

If null value provided as fetch plan and no default set, then no fetch plan will be set.

#### @Listen

Marks parameter as command listener. May be applied only to `OCommandResultListener` parameter.
Listener is mostly useful together with @AsyncQuery.

Method with @Listen parameter must be void, because in asynchronous case it will never return anything and with synchronous query (@Query) it will always return empty list.

Listener always receives ODocument instances (even with object connection). On each received object listener may return false to stop results receiving. This makes listener useful for processing huge results.

Example usage with query:

```java
@Query("select from Model")
void select(@Listen OCommandResultListener listener)
```

#### @DynamicParams

Marks parameter as dynamic command parameters provider.

For positional parameters, parameter type must be List, array or vararg.

```java
@Query("select from Model where name=? and nick=?")
List<ODocument> positionalList(@DynamicParams List<String> params)
```

For named parameters use Map.

```java
@Query("select from Model where name=:name and nick=:nick")
List<ODocument> namedMap(@DynamicParams Map<String, String> params);
```

Dynamic parameters may be used with static definitions

```java
@Query("select from Model where name=? and nick=?")
List<ODocument> mixPositional(String name, @DynamicParams String... params);
```

Dynamic parameters may be used when it's more comfortable (for any reason) to provide prepared parameters object instead of static parameters binding in method. 
And, of course, when number of parameters is not strict.

```java
@Query('select from Model where ${cond}')
List<ODocument> findWhere(@ElVar("cond") String cond, @DynamicParams Object... params);
```

### Command amend annotations

* `@Timeout` - defines query timeout and timeout strategy

Amend annotations may be used directly on method, on class (to apply for all methods) or on root repository type (to apply to all inherited mixins).
Command amend methods doesn't affect delegate methods (only if you define command amend annotation directly on delegate method it will cause error, because obviously it's impropriate usage)

#### @Timeout

Sets command execution timeout and timeout strategy (throw exception or return empty result).

```java
@Query("select from Model")
@Timeout(200)
List<Model> all()
```

If query will not execute in 200 milliseconds, exception will be thrown (by default exception timeout startegy used).

```java
@Query("select from Model")
@Timeout(value = 200, strategy = OCommandContext.TIMEOUT_STRATEGY.RETURN)
List<Model> all()
```

Will return empty (or incomplete) result if query executes longer than 200 milliseconds.

Internally timeout set using OCommandRequest.setTimeout() method.