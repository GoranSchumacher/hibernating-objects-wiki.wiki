
```scala
    val articleId = "1"
    articlesRouter ! EntityWrapper(articleId, AddPurchaseOrder(PurchaseOrder("1001", new JustDate(2018, 1, 20), 100)))
    articlesRouter ! EntityWrapper(articleId, AddCustomerOrder(CustomerOrder("2001", new JustDate(2018, 1, 25), 5)))
    articlesRouter ! EntityWrapper(articleId, AddPurchaseOrder(PurchaseOrder("1002", new JustDate(2018, 2, 1), 15)))
    articlesRouter ! EntityWrapper(articleId, AddPurchaseOrder(PurchaseOrder("1003", new JustDate(2018, 2, 20), 25)))
    articlesRouter ! EntityWrapper(articleId, AddCustomerOrder(CustomerOrder("2002", new JustDate(2018, 2, 25), 8)))
    (articlesRouter ? EntityWrapper(articleId, GetStockPlan)).map{a=>println("Result:1" + a)}
```

Gives result;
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
(CustomerOrder,2018-01-25,-5,80), 
(PurchaseOrder,2018-02-01,15,95), 
(PurchaseOrder,2018-02-20,25,120), 
(CustomerOrder,2018-02-25,-8,112))
```

[Next: Messages](https://github.com/GoranSchumacher/hibernating-objects-wiki/wiki/Messages)