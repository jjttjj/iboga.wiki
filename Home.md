## Messages
All messages sent to and received from IB will be a map which has an `::ib/op` key which corresponds to the name of the EClient/EWrapper method names. It will also contain an unqualified keyword+value pair for each parameter, with the keyword corresponding to the name used in the Java Client source. See [EWrapper](http://interactivebrokers.github.io/tws-api/interfaceIBApi_1_1EWrapper.html) for received messages and [EClient](http://interactivebrokers.github.io/tws-api/classIBApi_1_1EClient.html) for send messages.
You can use `ib/req->params` and `ib/recv->params` to look up parameter names for a given method.

```clojure
(ib/req->params :reqHistoricalData)
;;=>
[:tickerId
 :contract
 :endDateTime
 :durationStr
 :barSizeSetting
 :whatToShow
 :useRTH
 :formatDate
 :keepUpToDate
 :chartOptions]
```

## Data Types

IB data types such as `Contract` and `Order` can be specified as maps with keywords which correspond to getters and setters, which additionall need an `::ib/type` key with a value corresponding to the non-qualified class name, such as :Contract or :Order.

```clojure
{:symbol      sym
 :secType     "STK"
 :localSymbol "SPY"
 :currency    "USD"
 :exchange    "SMART"
 ::ib/type    :Contract}
```
