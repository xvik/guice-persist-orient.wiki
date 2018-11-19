**DEPRECATED** Documentation was moved into new [docuemntation site](http://xvik.github.io/guice-persist-orient/)

## @Delegate method

Delegate methods delegate execution to other guice bean method. 

```java
@Delegate(TargetBean.class)
List<Model> selectSomething();
```

On execution, delegating method will be found in TargetBean and executed. 
This allows writing custom logic using java api, but still use interface repostory method to call it. So repository interface become single point for all your entity's methods, whereas actual implementation could be decomposed by multiple beans.

@Delegate may be declared directly on method or on class to apply for all methods. 

Delegate method implementation may be generic, using some information from calling repository in runtime (generic values, connection object selected for repository method or repository instance itself to use its methods in bean logic).

As with other repository methods, delegate bean method execution result will be converted with default (or custom) converter.

Delegate annotation support returnAs and connection parameters, the same way as command annotations.

When writing mixin, prefer implementing mixin interface in delegate bean. This will make strong reference between them (easier to find). If extension annotations used, and you can't directly implement method, use abstract class (with @ProvidedBy(DynamicSingletonProvider.class)). This way you will keep connection between interface and implementation and be able to use extended method signature.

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

#### @Repository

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