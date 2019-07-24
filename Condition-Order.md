[OrderSystemType]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#ordersystemtype
[OrderType]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#ordertype
[Side]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#side
[TimeInForce]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#timeinforce
[Symbol]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#symbol

## NewOrderCondition

|Field | Type | Description |
|:-|:-|:-|
|ID|String|Uniq order ID|
|Account|String||
|ActivationTime|DateTime||
|BreakEven|decimal||
|ExpirationDate|DateTime||
|IceBerg|long||
|LimitPrice|decimal||
|MagicNumber|decimal||
|OrderIDFreewill|String||
|OrderSystemType|_[OrderSystemType][OrderSystemType]_||
|OrderType|_[OrderType][OrderType]_||
|Quantity|long||
|SessSubID|String||
|Side|_[Side][Side]_||
|StopCondition|String||
|StoplossPrice|decimal||
|StopPrice|decimal||
|StopSymbol|String||
|Symbol|_[Symbol][Symbol]_||
|TakeProfitPrice|decimal||
|Time|DateTime||
|TimeInForce|_[TimeInForce][TimeInForce]_||
|TrailingStep|decimal||
|TrustID|String||

## ModifyOrderConditional
|Field | Type | Description |
|:-|:-|:-|
|ID|String||
|Account|String||
|CostPrice|decimal||
|ExpirationDate|DateTime||
|LastPrice|decimal||
|LimitPrice|decimal||
|OrderType|_[OrderType][OrderType]_||
|Quantity|long||
|StoplostPrice|decimal||
|TakeprofitPrice|decimal||
|TrailingStep|double||
|TriggerPrice|decimal||

## CancleOrderConditional
|Field | Type | Description |
|:-|:-|:-|
|ID|String||

## StatusCondition
|Enum | Value | Description |
|:-|:-|:-|
|Opened    | 0 ||
|Activated | 1 ||
|Done      | 2 ||
|Rejected  | 3 ||
|Cancelled | 4 ||
|Expiried  | 5 ||