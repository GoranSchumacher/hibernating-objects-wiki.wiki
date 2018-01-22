Note! This PubSub function is not used in the given example.

Scala supports multiple inheritance in the form of trait.

Publish/Subscribe functionality is totally encapsulated in a trait and uses a child actor to do the actual notifications.

To subscribe to messages from another actor,
you send the `subscribe` message passing parameters to which actor to send it and which messages types you want to subscribe. That is all that has to be done from the actor instance.

```scala
trait PubSubTrait extends LeanPersistAndHibernateTrait with ActorLogging{

  def fromRouter: ActorRef
  def fromName: String

  lazy val pubSubChild = context.child("PubSubChildActor").getOrElse(context.actorOf(Props[PubSubPersistentActor], "PubSubChildActor"))


  override def receiveCommand = super.receiveCommand orElse pubSubReceiveCommand

  def pubSubReceiveCommand: Receive = {
    case s: Subscribe => pubSubChild forward s
    case s: Unsubscribe => pubSubChild forward s
  }

  def subscribe(toRouter: ActorRef, toName: String, subscription: Subscription): Unit = {
    toRouter ! Subscribe(EntityRef(fromRouter, fromName), EntityRef(toRouter, toName), subscription) //TODO Add Sender() to message
    log.debug(s"TRYING TO SEND Subscribe to ${toRouter}")
  }

  def notifySubscribers(subscription: Subscription, message: Any) = {
    pubSubChild ! NotifySubscribers(subscription, message)
  }
```

When you want to notify subscribers, you simply call `notifySubscribers` with the subscription type and message.
```scala
notifySubscribers(IncrementSubscription, increment)
```
And since `notifySubscribers`is sent through the Router, it does not matter if the receiving actor is hibernating.

Other features can be implemented the same way as PubSub, among those I could mention;
* At-Least-once delivery
* 


[Next: PubSubPersistentActor](https://github.com/GoranSchumacher/hibernating-objects-wiki/wiki/PubSubPersistentActor)