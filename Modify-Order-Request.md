## Modify Order Request

### Condition to enable modify order and show icon modify order
* case derivative 

```C#
(order.OrderType == OrderType.Limit || order.OrderType == OrderType.ATO || order.OrderType == OrderType.ATC) && (order.TimeInForce == TimeInForce.DAY || order.TimeInForce == TimeInForce.GTC || order.TimeInForce == TimeInForce.AUT || order.TimeInForce == TimeInForce.NONE)   &&    (execution.Status == CommonExchange.Status.Opened || execution.Status == CommonExchange.Status.PartialFilled || execution.Status == CommonExchange.Status.Activated)
```

* case equity
```C#
(order.OrderType == OrderType.Limit || order.OrderType == OrderType.ATO || order.OrderType == OrderType.ATC || order.OrderType == OrderType.Market || order.OrderType == OrderType.MKT || order.OrderType == OrderType.MTL) 
                                && (order.TimeInForce == TimeInForce.DAY || order.TimeInForce == TimeInForce.GTC || order.TimeInForce == TimeInForce.AUT || order.TimeInForce == TimeInForce.ATO || order.TimeInForce == TimeInForce.ATC || order.TimeInForce == TimeInForce.NONE || order.TimeInForce == TimeInForce.MP)
                                && (execution.Status == CommonExchange.Status.Opened || execution.Status == CommonExchange.Status.PartialFilled || execution.Status == CommonExchange.Status.Activated || execution.Status == CommonExchange.Status.Filled)
```

|Field | Type | Description |
|:-|:-|:-|
|ID|String|ID of order to modify|
|RequestID|String|new unique ID |
|ExpirationDate|DateTime||
|IceBerg|long||
|LimitPrice|decimal||
|StopPrice|decimal||
|Filled|Boolean|if Execution staus = Fill , Set true|
|OrderType|_[OrderType][OrderType]_||
|Quantity|long||
|TimeInForce|_[TimeInForce][TimeInForce]_||
|TrustID|String|if checked ,set value = "2"|

**Example**

```JSON5
{
   "EndMessage":false,
   "MessageID":"0d1d6b27-e745-4bad-ac96-87602034efb0",
   "MessageType":"ModifyOrderRequest",
   "ExpirationDate":"\/Date(0)\/",
   "Filled":false,
   "ID":"e48ced37-b304-4cf1-adc0-296ca65756c3",
   "IceBerg":0,
   "LimitPrice":50.50,
   "OrderType":2,
   "Quantity":100,
   "RequestID":"6c406398-ee8e-44be-ba35-08e336a264cd",
   "StopPrice":0,
   "TimeInForce":12,
   "TrustID":""
}
```