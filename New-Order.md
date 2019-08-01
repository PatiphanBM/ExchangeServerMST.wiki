## NewOrderRequest
#### Flow Display Derivative
![derivative_UI](https://missionsoftwarethailand.com/files/flow_inf_derivative_edit2.jpg)

#### Flow Display Equity
![equity_UI](https://missionsoftwarethailand.com/files/flow_inf_equity_edit.jpg)

#### Flow Display Validity
![validity_UI](https://missionsoftwarethailand.com/files/flow_inf_varidity_edit.jpg)

**Reference Image : Interface**
![equity_UI](https://missionsoftwarethailand.com/files/ui_bar.jpg)

## NewOrderRequest
|Field | Type | Description |
|:-|:-|:-|
|ID             |String  |Uniq order ID|
|Account        |String  ||
|BreakEven      |decimal ||
|ExpirationDate |DateTime||
|IceBerg        |long    ||
|LimitPrice     |decimal ||
|MagicNumber    |decimal ||
|OrderIDFreewill|String  ||
|OrderSystemType|_[OrderSystemType][OrderSystemType]_||
|OrderType      |_[OrderType][OrderType]_||
|Quantity       |long    ||
|SessSubID      |String  ||
|Side           |_[Side][Side]_||
|StopCondition  |String  ||
|StoplossPrice  |decimal ||
|StopPrice      |decimal ||
|StopSymbol     |String  ||
|Symbol         |_[Symbol][Symbol]_||
|TakeProfitPrice|decimal ||
|Time           |DateTime||
|TimeInForce    |_[TimeInForce][TimeInForce]_||
|TrailingStep   |decimal ||
|TrustID        |String  ||

### Check case before send New Order
|Check Case|Derivative|Equity|Warning Description |
|:-|:-:|:-:|:-|
|   |✓|✓| Invalid limit price |
|quantity <= 0         ||| Invalid quantity |
|Not found symbol in list ||| Invalid symbol |
|trendline pric <= 0   ||| Invalid trendline price |
|limit price <= 0      ||| Invalid limit price |
|trigger price <= 0    ||| Invalid trigger price |
|cost price < 0        ||| Invalid cost price |
|stoploss price < 0    ||| Invalid stoploss price |
|Break Even value <= 0 ||| Invalid Break Even value |
|iTrailing Step value <= 0 ||| Invalid Trailing Step value |
|takeprofit price < 0  ||| Invalid takeprofit price |
|if allow key expire date, Check value is future mor than current day ||| Invalid expire date |
|trendline price equal last price  ||| Invalid stoploss, can not set equal lastprice |
|takeprofit price equal last price ||| Invalid takeprofit, can not set equal lastprice |
|PIN invalid           ||| Invalid PIN |
|symbol invalid        ||| Can not trading symbol |
|Check spread quantity ||| Invalid spread quantity |
|Check size limit price||| Invalid limit price, tick size allow at ... |
|account equity and select NVDR , if order side is buy but symbol support NVDR sell only ||| allow trade NVDR sell order only. |
|account equity and select NVDR but symbol not support trade NVDR ||| not allow trade NVDR. |