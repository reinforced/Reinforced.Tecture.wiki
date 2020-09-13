# The concept

Aspects define [[channel's|channels]] contract that Tecture forces you to conform with. They do declare *possible channel capabilities*. Technically they define what methods are available after calling `From<Channel>` and `To<Channel>`. Features are pure abstract. Ideal feature does not declare any executable code. But it is still good place to perform syntax sugar around channel's read and write ends (inputs and outputs). Features are delivered as separate NuGet packages and created from scratch. Usually system architect creates new features.

Currently there are 2 aspects available for Tecture: [ORM](https://github.com/reinforced/Reinforced.Tecture/tree/master/Aspects/Reinforced.Tecture.Aspects.Orm) and [DirectSql](https://github.com/reinforced/Reinforced.Tecture/tree/master/Aspects/Reinforced.Tecture.Aspects.DirectSql).

# Using aspects with channels

Aspects do supply `Command` and `Query` classes from their root. These classes are intended to implement common aspect's functionality that is usually hidden from aspect users by `protected` and `internal` interfaces. See [example of aspect code](https://github.com/reinforced/Reinforced.Tecture/tree/master/Aspects/Reinforced.Tecture.Aspects.Orm) (O/RM aspect). If you act as aspect consumer (means: you want to just use aspect) then *you don't have* to care about aspect internals. Just connect it to your channel by extending channel's interface with either:
- `CommandChannel<_Command_>` - where `_Command_` is a aspect of `Command` class. This allows you to use *write* capabilities of the channel
- `QueryChannel<_Query_>` - where `_Query_` is  a aspect `Query` class. This allows you to use *read* capabilities of the channel
- `CommandQueryChannel<_Command_,_Query_>` - just both of above combined

You can connect as much aspects to your channel as you want. Examples:

```csharp

// Database supporting reading and writing through ORM
public interface Db1 :
        CommandQueryChannel<Reinforced.Tecture.Aspects.Orm.Command, Reinforced.Tecture.Aspects.Orm.Query>
    { }

// Database supporting writing by ORM but querying by direct SQL
public interface Db2 :
        CommandChannel<Reinforced.Tecture.Aspects.Orm.Command>,
        QueryChannel<Reinforced.Tecture.Aspects.DirectSql.Query>
    { }

// Database that is impossible to write to - only query by SQL or ORM
public interface Db3 :
        QueryChannel<Reinforced.Tecture.Aspects.Orm.Command>,
        QueryChannel<Reinforced.Tecture.Aspects.DirectSql.Query>
    { }

// Database supporting everything
public interface Db4 :
        CommandQueryChannel<Reinforced.Tecture.Aspects.Orm.Command, Reinforced.Tecture.Aspects.Orm.Query>,
        CommandQueryChannel<Reinforced.Tecture.Aspects.DirectSql.Command, Reinforced.Tecture.Aspects.DirectSql.Query>
    { }
```

Notice `Db3` channel. Comment says "it is impossible to write to it". It means that you *technically* will not have tools to write into this DB. If you try - you will get *compile-time* error.

# Aspects in [[services]]

Aspects define set of [[commands]] available for particular channel. Moreover, it defines *service toolings* that can restrict aspect functionality available inside of particular service *in compile-time*. 

**Example:** [ORM aspect](https://github.com/reinforced/Reinforced.Tecture/tree/master/Aspects/Reinforced.Tecture.Aspects.Orm) provides toolings `Adds<>`, `Deletes<>`, `Updates<>`. They are used to restrict corresponding write operations within particular service:

```csharp
public class SomeService : TectureService< Adds<Product, OrderLine>, Updates<Order> >
{                                               ^
    public void CreateOrder()                   |
    {                                           |
        To<Db>().Add(new Gizmo() { ... });  // Gizmo is not mentioned here
                                            // so this line will produce
                                            // compile-time error
    }
}
```

Service toolings mechanism is actually meta-object protocol provided by aspect that helps you to organize and control write operations across your application's code in compile-time.