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

* `@Param` - named parameter
* `@ElVar` - query variable value (substituted in string before query execution)
* `@Var` - orient command variable ($var), may be used by query during execution
* `@Skip` and `@Limit` - orient pagination
* `@FetchPlan` - defines fetch plan for query
* `@Listen` - to provide query listener (required for async queries)
* `@DynamicParams` - map dynamic count of parameters from array/collection/map

#### @Param

Marks named parameter query parameter. Parameter may be of any type, supported by orient.
For example, if ODocument passed, orient will use it as @rid. 

```java
@Query("select from Model where name = :name")
List<Model> findByName(@Param("name") String name);
```

You are not restricted to use only this annotation: you may write your own extension annotation (e.g. to add some additional validations).

#### @ElVar

Marks parameter as el variable (variables are substituted in query before execution).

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
* `@LockStrategy` - defines query lock strategy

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

#### @LockStrategy

Sets locking strategy for command. 

```java
@Query("update Model set name = ?")
@LockStrategy(OStorage.LOCKING_STRATEGY.KEEP_EXCLUSIVE_LOCK)
List<Model> update(String name)
```

Supported strategies: NONE, DEFAULT, KEEP_SHARED_LOCK, KEEP_EXCLUSIVE_LOCK.
By default, it's NODE.

Internally strategy set using OCommandRequestAbstract.setLockStrategy() method.

## @Delegate method

Delegates execution to other guice bean method. 

```java
@Delegate(TargetBean.class)
List<Model> selectSomething();
```

On execution, delegating method will be found in TargetBean and executed. 
This allows writing queries using java api, but still use interface method to call it. So repository interface become single point for your entity's dao methods, whereas actual implementation could be decomposed by multiple beans.

May be declared directly on method or on class to apply for all methods. 

Delegate method implementation may be generic, using some information from calling repository in runtime (generic values, connection object selected for repository method or repository method itself to use other repository methods in bean logic).

As with other repository methods, delegate bean method execution result will be converted with default (or custom) converter.

Delegate annotation support returnAs and connection parameters, the same way as command annotations.

When writing mixin, prefer implementing mixin interface in delegate bean. This will make strong reference between them (easier to find). If extension annotations used, and you can't directly implement method, use abstract class (with @ProvidedBy(DynamicSingletonProvider.class)). This way you will keep connection between interface and implementation and be able to use extended method signatures.

#### Method lookup algorithm

`@Delegate` annotation allows you to define
* target implementation type with `value` attribute
* exact target method name with `method` attribute (this must be used as last resort, because it introduce weak contract and not refactor-friendly)

Method is searched through all target bean methods (including inherited methods). 

Algorithm:
* If method name set directly (annotation method attribute), look only methods with this name. If method name not set look all public methods.
* Check all methods for parameter compatibility. Target method must have compatible parameters
at the same order(!) Special parameters (extension annotations) may appear at any position (before/after/between).
* If more than one method found, repository method name used to reduce results (this should be the most useful hint)
* Method with special parameters (extension annotations) is prioritized. So if few methods found but only one use extensions - it will be chosen.
* Next, methods are filtered by most specific parameters (e.g. two methods with the same name but one declares
String parameter and other Object; first one will be chosen as more specific).
* If we still have more than one possibility, error will be thrown.
 
### Delegate parameter annotations

* `@Generic` - generic type value of caller repository (exact class could be specified where to search generic)
* `@Repository` - caller repository instance
* `@Connection` - db connection object, selected by repository method

#### @Generic

Used to reference caller repository method generic.

For example, we have mixin definition:

```java
public interface SomeMixin<T> {
   @Delegate(SomeMixinDelegate.class)
   List<T> findAll()
}

@ProvidedBy(DynamicSingletonProvider.class)
public abstract class SomeMixinDeleagate implements SomeMixin {
    public List<Model> findAll(@Generic("T") Class model) {
        ...
    }
}
```

Now when we use mixin in repository:

```java
@ProvidedBy(DynamicSingletonProvider.class)
public interface ModelRepository extends SomeMixin<Model> {}
```

When we call mixin method (findAll) on repository, it will delegate to bean method with Model.class as parameter (resolved generic).

By default, generic is resolved from mixin method definition class (SomeMixin in example above). In more complex cases you may need to know generic from some other type (and you sure this type is present in calling repository hierarchy). To do it specify type in annotation:

```java
List findAll(@Generic(value = "T", genericHolder = SomeOtherMixin.class) Class model) {...}
```

See `ObjectCrud` and `DocumentCrud` mixins for usage examples.

#### @Reository

Used to reference calling repository instance. 
For example, if you sure that calling repository will contain some mixin (e.g. base mixin used for all repositories) and you need to use its methods.

```java
void doSomething(@Repository ObjectCrud repository){...}
```

Good example is `Pagination` mixin (see how `PageSupportDelegate` reference `Pagination` mixin, which defines pagination queries and use them to compose page object).

#### @Connection

Used to reference connection object, selected for repository method. May be used to
avoid writing redundant providers injection and use direct connection from method argument.

```java
List doSomething(@Connection OObjectDatabaseTx db) {...}
```

Also, may be used for object/document mixins: object and document connections share common abstraction (ODatabaseInternal) which may be used to write generic logic for both connections.

```java
List doSomething(@Connection ODatabaseInternal db) {...}
```

Even Object may be used as type, to accept any connection type and, for example, branch logic inside method according to connection object type:

```java
List doSomething(@Connection Object db) {...}
```