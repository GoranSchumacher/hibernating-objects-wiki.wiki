This article describes a small article system with customer and purchase orders.
Each article is an actor stored in an actor system.
Since the actor system is sharded, different instances can be stored on different servers.

For each entity in your system, in our case the article entity, you create an articleRouter instance and an articleActor class.

You send messages containing the id of the article to the router.
The router decides which shard the id belongs to and thereafter forwards the message to the node that hosts that shard.

When article actors has not been used for a predefined time, they will hibernate and thus freeing up the system for memory.

```scala
val articleId = "1"
articlesRouter ! EntityWrapper(articleId, AddPurchaseOrder(PurchaseOrder("1001", new JustDate(2018, 1, 20), 100)))
articlesRouter ! EntityWrapper(articleId, AddCustomerOrder(CustomerOrder("2001", new JustDate(2018, 1, 25), 5)))
articlesRouter ! EntityWrapper(articleId, AddPurchaseOrder(PurchaseOrder("1002", new JustDate(2018, 2, 1), 15)))
articlesRouter ! EntityWrapper(articleId, AddPurchaseOrder(PurchaseOrder("1003", new JustDate(2018, 2, 20), 25)))
articlesRouter ! EntityWrapper(articleId, AddCustomerOrder(CustomerOrder("2002", new JustDate(2018, 2, 25), 8)))
(articlesRouter ? EntityWrapper(articleId, GetStockPlan)).map{a=>println("Result:1" + a)}
```

`!` or `tell` sends a message to an actor. 
`?` or `ask` sends a message and then waits for an answer. If the sender is an actor, the response will be handled in the `receive` method that handles all received method calls. In our example, the sender is a main method and then the response comes in the form of a future. 

The above `ask` method, gives the result;
```scala
Result1: Article: 1, List((Balance,18-01-19,0,0), 
(PurchaseOrder,2018-01-20,100,100), 
(CustomerOrder,2018-01-25,-5,95), 
(PurchaseOrder,2018-02-01,15,110), 
(PurchaseOrder,2018-02-20,25,135), 
(CustomerOrder,2018-02-25,-8,127))
```

```scala
val articleId = "1"
articlesRouter ! EntityWrapper(articleId, AddPurchaseOrderFinal(PurchaseOrder("1001", new JustDate(2018, 1, 20), 90)))
articlesRouter ! EntityWrapper(articleId, AddCustomerOrderFinal(CustomerOrder("2001", new JustDate(2018, 1, 25), 5)))
(articlesRouter ? EntityWrapper(articleId, GetStockPlan)).map{a=>println("Result:2" + a)}
```

Gives result;
```scala
Result2: Article: 1, List((Balance,18-01-19,85,85),
(PurchaseOrder,2018-02-01,15,95), 
(PurchaseOrder,2018-02-20,25,120), 
(CustomerOrder,2018-02-25,-8,112))
```

In some the test code I generated articleId's between 1 and 1.000.000 and achieved 400 sequences as below per second.
Since there are two operations in the sequence, this gives 800 'transactions' per second on an ordinary developer machine. If I remove the `Persist`command for saving incoming messages, it increases to 2.000 transactions. Probably the singe mongod process was the limiting factor.

```scala  
def randomArticle = random.nextInt(1000000).toString
val articleId = randomArticle
articlesRouter ! EntityWrapper(articleId, AddCustomerOrder(CustomerOrder("2002", new JustDate(2018, 2, 25), 8)))
(articlesRouter ? EntityWrapper(articleId, GetStockPlan)).map{a=>println("Result:1" + a)}
```

[Next: Messages](https://github.com/GoranSchumacher/hibernating-objects-wiki/wiki/Messages)