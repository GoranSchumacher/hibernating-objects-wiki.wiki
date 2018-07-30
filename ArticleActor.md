```scala
class ArticlePersistentActor(myRouter: ActorRef) extends PersistentActor with LeanPersistAndHibernateTrait with PubSubTrait with ActorLogging {

  // Abstract members from PubSubTrait
  def fromRouter = myRouter
  def fromName =  context.self.path.name
  
  // Abstract members from LeanPersistAndHibernateTrait
  override val hibernatingTimeout = 1 minute // 1 minute == Default value
  var state = OrderState(0, List.empty, List.empty)
  override def persistenceId = context.self.path.name // == Default value
  override def purgeLogs: Boolean = true // When making snapshot it will purge logs from older entries preserving only the most recent snapshot and logs

  // Remember to call this, iff you want to hibernate
  context.setReceiveTimeout(hibernatingTimeout)

  override def receiveCommand = super[PubSubTrait].receiveCommand orElse super[LeanPersistAndHibernateTrait].receiveCommand orElse articleReceiveCommand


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

Note hiw the receive method passes the handling of messages down the multiple inheritance chain. 

### Persistence & Recovery
The method `persist` above saves the message in the log.
When the actor hibernates, a snapshot of the actors complete state is saved.

Then when the actor awakes from hibernation, the method `receiveRecover`described below, will read in the last snapshot and all messages that came after the last snapshot.

Note that in this implementation, the recovery of single messages are performed by the method `articleReceiveCommand`, which is shared between the message handling and recovery. Then to see if we are in recovery mode you can use the method `recoveryRunning`, this way you can avoid calling side-effect when in recovery.

```scala
  def receiveRecover: Receive = receiveRecoverLocal orElse articleReceiveCommand

  val receiveRecoverLocal: Receive = {
    case SnapshotOffer(_, snapshot: OrderState) => {
      println(s"Snapshot received, persistenceId: ${persistenceId}, data: ${snapshot}")
      state = snapshot
    }
  }
````

[Next: Publish Subscribe trait](https://github.com/GoranSchumacher/hibernating-objects-wiki/wiki/Publish---Subscribe-trait)