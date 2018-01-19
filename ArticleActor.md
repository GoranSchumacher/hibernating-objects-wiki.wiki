```scala
class ArticlePersistentActor(myRouter: ActorRef) extends LeanPersistAndHibernateTrait with PubSubTrait with ActorLogging {

  // Abstract members from PubSubTrait
  def fromRouter = myRouter
  def fromName =  context.self.path.name
  
  // Abstract members from LeanPersistAndHibernateTrait
  override val hibernatingTimeout = 1 minute // 1 minute == Default value
  var state = OrderState(0, List.empty, List.empty)
  override def persistenceId = context.self.path.name // == Default value

  // Remember to call this, iff you want to hibernate
  context.setReceiveTimeout(hibernatingTimeout)

  override def receiveCommand = super.receiveCommand orElse articleReceiveCommand

  // Be aware that recover operations also is performed here
  // If your method has side-effects => Make shure these are not performed during recover using;
  // the method: recoveryRunning
  def articleReceiveCommand: Receive = {

    case wrapper@ EntityWrapper(id, mess@ GetStockPlan)=>
      sender() ! s"Article: $persistenceId, ${state.stockPerDate}"

    case wrapper: EntityWrapper => {
      if (!recoveryRunning) {
        persist(wrapper) {a=>
          state = state.handleWrapper(wrapper)
        }
      } else
        state = state.handleWrapper(wrapper)
    }

    case SubscriptionEventOccurred(_, subscription, mess) => log.debug(s"SubscriptionEventOccurred: $subscription $mess")

    case mess@ _ => log.debug(s"UNKNOWN MESSAGE: $mess")

  }

```

When the actor is idle for `hibernatingTimeout`, the LeanPersistAndHibernateTrait will make a snapshot of the actors state and terminate the actor.

When other actors sends messages to it through the Router actor, this actor will be awakened again.

[Next: Publish Subscribe trait](https://github.com/GoranSchumacher/hibernating-objects-wiki/wiki/Publish---Subscribe-trait)