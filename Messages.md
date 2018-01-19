### Here are the messages the system can receive.

```scala
  case class EntityWrapper(name: String, message: Any)

  case class AddCustomerOrder(order: CustomerOrder)

  case class RemoveCustomerOrder(order: CustomerOrder)

  case class AddCustomerOrderFinal(order: CustomerOrder)

  case class AddPurchaseOrder(order: PurchaseOrder)

  case class AddPurchaseOrderFinal(order: PurchaseOrder)

  case class RemovePurchaseOrder(order: PurchaseOrder)

  case object GetStockPlan
```

### Other messages
```scala
  case class CustomerOrder(id: String, deliveryDate: JustDate, amount: Int) extends SortedAndStockChange {
    def sortField = deliveryDate.toString
    def amountChange = -amount
  }

  case class PurchaseOrder(id: String, deliveryDate: JustDate, amount: Int) extends SortedAndStockChange {
    def sortField = deliveryDate.toString
    def amountChange = amount
  }
```


### This is the the state object which will contain all data.
It as a case class containing an integer for current stock and one list for future customer and purchase orders.

Most functionality is encoded in the state object. This way the state object can be developed and tested separately. Testing actors are a little more complicated, since they have to be handled as a black box.


```scala
  case class OrderState(inStock: Int, customerOrders: List[CustomerOrder], purchaseOrders: List[PurchaseOrder]) {
    def stockPerDate: List[(String, JustDate, Int, Int)] = {
      val l = SortableList(customerOrders ::: purchaseOrders).sort
      l.foldLeft(List(("Balance", JustDate.now, inStock, inStock)))((list, el) =>
        (el.getClass.getSimpleName, el.deliveryDate, el.amountChange, list.head._4 + el.amountChange) :: list).reverse
    }

    def addOrderToCustomerOrders(o: CustomerOrder) = {
      this.copy(customerOrders = SortableList(customerOrders).add(o).asInstanceOf[List[CustomerOrder]])
    }

    def addOrderToPurchaseOrders(o: PurchaseOrder) = {
      this.copy(purchaseOrders = SortableList(purchaseOrders).add(o).asInstanceOf[List[PurchaseOrder]])
    }

    def removeIdFromCustomerOrders(id: String) = {
      this.copy(customerOrders = SortableList(customerOrders).removeId(id).asInstanceOf[List[CustomerOrder]])
    }

    def removeIdFromPurchaseOrders(id: String) = {
      this.copy(purchaseOrders = SortableList(purchaseOrders).removeId(id).asInstanceOf[List[PurchaseOrder]])
    }

    def addToStock(amount: Int) = {
      this.copy(inStock = inStock + amount)
    }

    def handleWrapper(wrapper: EntityWrapper):OrderState = {
      wrapper.message match {
        case AddCustomerOrder(o) =>
          addOrderToCustomerOrders(o)

        case AddCustomerOrderFinal(o) =>
          removeIdFromCustomerOrders(o.id)
          addToStock(-o.amount)

        case RemoveCustomerOrder(o) =>
          removeIdFromCustomerOrders(o.id)

        case AddPurchaseOrder(o) =>
          addOrderToPurchaseOrders(o)

        case AddPurchaseOrderFinal(o) =>
          removeIdFromPurchaseOrders(o.id).addToStock(o.amount)

        case RemovePurchaseOrder(o) =>
          removeIdFromPurchaseOrders(o.id)
      }

    }
  }
```

[Next: Actor](https://github.com/GoranSchumacher/hibernating-objects-wiki/wiki/ArticleActor)