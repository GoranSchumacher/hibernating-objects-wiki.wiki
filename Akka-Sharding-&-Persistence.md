### What is Akka and what are we doing the parts?

[Akka](https://akka.io/docs/)consist of a rather large set of sub modules.
The purpose is to build reactive systems with scala or java which are the supported languages.

## [Akka Actors](https://doc.akka.io/docs/akka/current/index-actors.html?language=scala)
Actors are small instances that live in an uri hierarchy, they receive and send messages. Actors can also set up scheduled messages that arrive at a given interval.

An actor that creates another actor becomes it's parent, by default.
An actor uses about 700 byte of memory over-head. That means that you should not create too small actors, on the other hand, this over-head is small enough for you to have a couple of million actors running in an ordinary laptop.

Instead of throwing exceptions when something unexpected happens, actors have a supervision hierarchy. By default it follows the creation order. So when an actor has an exception, it is propagated to the actors supervisor, which by default is it's parent.

[Akka Persistence](http://doc.akka.io/docs/akka/current/scala/persistence.html)


[Akka Sharding](http://doc.akka.io/docs/akka/current/scala/cluster-sharding.html)