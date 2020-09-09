# The concept

Channel is a core abstraction in Tecture. It is a defined as a marker interface and will never be instantiated. Its primary purpose is to enable type based validation in compile time.

The meaning of channels can be understood as *reference to external system*. Logic in Tecture is separated to [[commands]] and [[queries]], but they all have to be addressed to some channel. E.g.: `Db` channel will be used to address relational database for query or command purposes. 

# Defining channel

Basically, channel is an interface:

```csharp
public interface Db : { }
```

Do not start its name from letter `I`, cause channel is non-common usage of interfaces and they are bit off conventions.

The behavior of a channel is being defined by its [[aspects]] set. Every assembly with Tecture aspect supplies necessary `Command` and `Query` parts of aspect. So in order to declare channel that supports O/RM aspect (means: allows to work with it following O/RM approaches and practices) you have to extend your channel with `CommandQueryChannel<,>` interface, supplying both `Command` and `Query` classes as its type parameters:

```csharp
public interface Db :
        CommandQueryChannel<Reinforced.Tecture.Aspects.Orm.Command, Reinforced.Tecture.Aspects.Orm.Query>
    { }
```

Also you can use `Command` and `Query` channel capabilities separately. E.g. channel below supports command capabilities of O/RM aspect and query capablities of DirectSql one:

```csharp
public interface Db :
        CommandChannel<Reinforced.Tecture.Aspects.Orm.Command>,
        QueryChannel<Reinforced.Tecture.Aspects.DirectSql.Query>
    { }
```

Practically it means that you will have `Db` channel that you can Add/Remove/Update entities using O/RM but query only using direct SQL.

# Channel usage

Channels are being used from [[services]]. There are protected `From<>` and `To<>` methods in service:
- `From<>` gives you *reading* capabilities of the channel (aka "read end of channel")
- `To<>` gives you *writing* capabilities of the channel (aka "write end of channel")

Both of these methods consume channel as type parameter. Consider following example. Channel `Db` supports ORM aspect. Here it is being used to add `Order` and `Product` within service that actually does not support addition of `Orders`:

```csharp
public class SeriousService : TectureService<Adds<Product>,Deletes<Order>>
{
	private SeriousService() { }

	public void DoBusinessLogic()
	{
		// reading
		var order = From<Db>().Get<Order>().ById(10);

		// writing
		To<Db>().Add(new Product() {Name = "New one"});
	}
}
```

Read usage of the channel can be used directly. `From<>` method is available on `ITecture` inteface. See [[Tecture and Ioc|Ioc]].

# Compile-time checks on channels and aspects

Aspects are trying to provide basic correctness checks. They are trying to be designed in a way to control your basic logic consistensy during compile time. Also they ensure predefined coding practices to be followed by providing [[toolings for services|services]].

For example: ORM aspect has ability to add entities and, finally insert them into database. But it will not work until you specify addition tooling for service that uses this functionality. So aspect interfaces implemented by channel ensure that you will not insert entity into message queue or email (common system logic integrity). But service toolings ensure that you will not add `Products` from service that is working with `Orders`.

Consider this example:

```csharp
public class OrdersService : TectureService<Adds<Product>,Deletes<Order>>, INoContext
{
	private SeriousService() { }

	public void DoBusinessLogic()
	{
		// reading is possible from everywhere without restrictions
		var order = From<Db>().Get<Order>().ById(10);

		// that one is also possible but only because
		// we have specified in our service that it Adds<Product>
		To<Db>().Add(new Product() {Name = "New one"});

	
		// and here we will get compile-time error
		To<Db>().Add(new Order() {Name = "New one"});
					// ^-- will not compile because service must parametrize Adds<Product,Order> or Modifies<Product,Order>

		// and this is fine because service Deletes<Order>
		To<Db>().Delete(order);
	}
}
```

By creating your own aspects you can control strictness of such checks and balance between coding speed and safety. Read more in [[services]] section.