# Welcome to the hibernating-objects wiki!

This is a series of small articles describing how to create objects that live forever in an distributed actor system using Akka Sharding and Akka Peristence.

**Series Parts**;
1. [Introduction](https://github.com/GoranSchumacher/hibernating-objects-wiki/wiki/Introduction)
2. [Akka Sharding & Persistence](https://github.com/GoranSchumacher/hibernating-objects-wiki/wiki/Akka-Sharding-&-Persistence)
3. [Description of system](https://github.com/GoranSchumacher/hibernating-objects-wiki/wiki/Description-of-system)
4. [Messages](https://github.com/GoranSchumacher/hibernating-objects-wiki/wiki/Messages)
5. [Actor](https://github.com/GoranSchumacher/hibernating-objects-wiki/wiki/ArticleActor)
6. [Publish Subscribe trait](https://github.com/GoranSchumacher/hibernating-objects-wiki/wiki/Publish---Subscribe-trait)
7. [PubSubPersistentActor](https://github.com/GoranSchumacher/hibernating-objects-wiki/wiki/PubSubPersistentActor)


## In the beginning there was the Object
When starting learning development, we are thought object oriented development.
How you model objects in the world as objects in a computer system.
There objects communicate with each other by sending messages.

Then we learn about the limitations of computer software;
* There is finite amount of memory and you should 'store' your object in a database.

With databases comes new sets of limitations;
They are slow and can't handle too many users at once.
So we learn to deal with the limitations by;
* Implementing cashing
* Dividing the database into a write and one read instance.
* Deploy load balancers, etc.

## New Hardware means re-evaluate current way of building systems
For a long time a computers memory have been divided into execution memory (ram) that is fast but violative, that is, when you turn off the power, the memory is gone. The other memory is external and have consisted of slow hard drives but recently those have been replaced by solid state ssd's.

Now, new technology will change this. SSD's are becoming so fast so they will replace ram memory. So then we will have a computer that;
* Is very fast
* Only have one type of memory that is preserved between reboots and is very large.

How would a computer software then be built? 
Will we need a database per sé?

[3D Xpoint and related technology will change how computers work and how computer systems are built](https://en.wikipedia.org/wiki/3D_XPoint)




[Next:Akka Sharding & Persistence](https://github.com/GoranSchumacher/hibernating-objects-wiki/wiki/Akka-Sharding-&-Persistence)