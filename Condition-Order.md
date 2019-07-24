[OrderSystemType]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#ordersystemtype
[OrderType]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#ordertype
[Side]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#side
[TimeInForce]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#timeinforce
[Symbol]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#symbol
[Statuscondition]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Condition-Order#statuscondition
[Symbol]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#symbol

#### Flow : Conditional Diagram
<ins>**Request**

![new-cond](https://i.ibb.co/7Kp37G9/flow-New-Condition-1.jpg)

<ins>**Response**

![Res-cond](https://i.ibb.co/7ScfJFw/flow-Condition-Response.jpg)

## NewOrderCondition

|Field | Type | Description |
|:-|:-|:-|
|ID          |String|Uniq order ID|
|Account     |String ||
|BreakEven   |double ||
|CostPrice   |decimal||
|ExecMessage |String ||
|ExecStatus  |_[StatusCondition][Statuscondition]_||
|ExecTime    |DateTime||
|ExpirationDate|DateTime||
|LastPrice   |decimal||
|LimitPrice  |decimal||
|OrderType   |_[OrderType][OrderType]_||
|Quantity    |long   ||
|RefMagicNumber|decimal||
|side        |Side   ||
|StoplossPrice|decimal||
|Symbol      |[Symbol][Symbol] ||
|TakeprofitPrice|decimal||
|Time        |DateTime||
|TrailingStep|double ||
|TiggerPrice |decimal||
| TrustID    |String ||

**Reference Image : New Order Condition**

![ref](https://i.ibb.co/PQhsfNS/message-Image-1563960589646.jpg)

## ModifyOrderConditional
|Field | Type | Description |
|:-|:-|:-|
|ID             |String ||
|Account        |String ||
|CostPrice      |decimal||
|ExpirationDate |DateTime||
|LastPrice      |decimal||
|LimitPrice     |decimal||
|OrderType |_[OrderType][OrderType]_||
|Quantity       |long   ||
|StoplostPrice  |decimal||
|TakeprofitPrice|decimal||
|TrailingStep   |double ||
|TriggerPrice   |decimal||

## CancleOrderConditional
|Field | Type | Description |
|:-|:-|:-|
|ID|String||

### StatusCondition
|Enum | Value | Description |
|:-|:-|:-|
|Opened    | 0 ||
|Activated | 1 ||
|Done      | 2 ||
|Rejected  | 3 ||
|Cancelled | 4 ||
|Expiried  | 5 ||