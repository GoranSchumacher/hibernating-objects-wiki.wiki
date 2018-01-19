# Welcome to the hibernating-objects wiki!

This is a series of small articles describing how to create objects that live forever in an distributed actor system using Akka Sharding and Akka Peristence.

Series Parts;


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