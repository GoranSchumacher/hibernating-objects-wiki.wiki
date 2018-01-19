Scala supports multiple inheritance in the form of trait.

Publish/Subscribe is encapsulated in a trait and uses a child actor to do the actual notifications.

To subscribe to messages from another actor,
you send the `subscribe` message passing parameters to which actor to send it and which messages you want to subscribe.

When you want to notify subscribers, you simply call `notifySubscribers` with the subscription and message.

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

  //TODO Encapsulate fromRouter & fromName as this references the sender
  //def subscribe(fromRouter: ActorRef, fromName: String, toRouter: ActorRef, toName: String, subscription: Subscription): Unit = {
  def subscribe(toRouter: ActorRef, toName: String, subscription: Subscription): Unit = {
    toRouter ! Subscribe(EntityRef(fromRouter, fromName), EntityRef(toRouter, toName), subscription) //TODO Add Sender() to message
    log.debug(s"TRYING TO SEND Subscribe to ${toRouter}")
  }

  def notifySubscribers(subscription: Subscription, message: Any) = {
    pubSubChild ! NotifySubscribers(subscription, message)
  }
```

Other features can be implemented the same way as PubSub, among those I could mention;
* At-Least-once delivery
* 


[Next: PubSubPersistentActor](https://github.com/GoranSchumacher/hibernating-objects-wiki/wiki/PubSubPersistentActor)