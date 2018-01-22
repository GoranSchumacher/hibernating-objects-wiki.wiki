### What is Akka and what are the parts doing?

[Akka](https://akka.io/docs/) consist of a rather large set of sub modules.
The purpose is to build reactive systems with scala or java which are the supported languages.

## [Akka Actors](https://doc.akka.io/docs/akka/current/index-actors.html?language=scala)
Actors are small instances that live in an actor system arranged in an uri hierarchy, they receive and send messages. Actors can also set up scheduled messages that arrive at a given interval.

An actor that creates another actor becomes it's parent, by default.
An actor uses about 700 byte of memory over-head. That means that you should not create too small actors, on the other hand, this over-head is small enough for you to have a couple of concurrent million actors running in an ordinary laptop.

Instead of throwing exceptions when something unexpected happens, actors have a supervision hierarchy. By default it follows the creation order. So when an actor has an exception, it is propagated to the actors supervisor, which by default is it's parent.

Actors live in a actor system. This system can be hosted on one or several servers. Servers can be added or removed from a running akka actor system.

## [Akka Persistence](http://doc.akka.io/docs/akka/current/scala/persistence.html)
Normally actors live in primary memory. A module called Akka Persistence saves all messages sent to an actor. When the actor is restarted, the messages are replayed, so that the actor get's back to it's old state.

Optionally, to speed up this process, the actor can choose to make a snapshot. That is a serialised data of the full state of the actor. Now when the actor restarts, it will read it's last snapshot and then add all messages that came after that snapshot was created.

There are many Persistence modules to Akka, among them MongoDB and Cassandra.

## [Akka Sharding](http://doc.akka.io/docs/akka/current/scala/cluster-sharding.html)
Sharding is one of the more recent modules, it's purpose is to distribute a large number of actor instances among many servers. Sharded actors consist of a router actor instance and a actor class.
Each instance of an actor has a name (id). You set up the system with a number of shards, let's say 100. These shards are distributed among the currently available servers. The name of an actor is used by the router actor too calculate which shard the actor belongs too. In this shard the actor will be instantiated.


[Next: Description of Example system](https://github.com/GoranSchumacher/hibernating-objects-wiki/wiki/Description-of-example-system)