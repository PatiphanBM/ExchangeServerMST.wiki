## NewOrderRequest
#### Flow Display Derivative
![derivative_UI](https://missionsoftwarethailand.com/files/flow_inf_derivative_edit2.jpg)

#### Flow Display Equity
![equity_UI](https://missionsoftwarethailand.com/files/flow_inf_equity_edit.jpg)

#### Flow Display Validity
![validity_UI](https://missionsoftwarethailand.com/files/flow_inf_varidity_edit.jpg)

**Reference Image : Interface**
![equity_UI](https://missionsoftwarethailand.com/files/ui_bar.jpg)

### Check case before send New Order
|Check Case|Derivative|Equity|Warning Description |
|:-|:-:|:-:|:-|
|if limit enable, And limit price <= 0 |✓|✓| Invalid limit price |
|quantity <= 0         ||| Invalid quantity |
|Not found symbol in list |✓|✓| Invalid symbol |
|Account is Derivative and quantity > 500   |✓|| Volume can not over 500. |
|Account is Equity and quantity > 10,000,000  ||✓| Volume can not over 10,000,000 .|
|Account is Equity and quantity > boardlot <br/> and quantity mod boardlot > 0 ||✓| Invalid spread quantity |
|if limit enable <br/> and limit price > 500,000,000 ||✓| Value can not over 500,000,000 |
|Not stop condition <br/> and OrderType = "Stop" or "StopLimit" ||| Invalid Stop Condition|
|Order type is ATO and  ||| Cannot send order this type,because not in ATO state.|

Map Dropdown OrderType to enum 
[OrderType](https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#OrderType)

| Dropdown order type |Enum| Description |
|:-|:-|:-|
|MP|Market||
|Stop MKT|Stop||
|LIMIT|Limit||
|Stop LIMIT|StopLimit||
|MKT|MKT||
|MTL|MTL||
|ATO|ATO||
|ATC|ATC||

Map Dropdown Validity to enum
[TimeInForce](https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#timeinforce)

| Validity | Enum TimeInForce | Description |
|:-|:-|:-|
|DAY|DAY||
|EXP|GTC||
|DATE|GTD||
|FOK|FOK||
|AUC|AON ||
|IOC|IOC||
|AUT|AUT||
|TIME|TIME||
|SESS|SESS||
|MP|MP||
|ATO|ATO||
|ATC|ATC||
||NONE|validity is ''(blank)|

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
|OrderIDFreewill|String  |OrderNo from exchange|
|OrderSystemType|_[OrderSystemType][OrderSystemType]_||
|OrderType      |_[OrderType][OrderType]_||
|Quantity       |long    ||
|SessSubID      |String  |Text from session dropdown|
|Side           |_[Side][Side]_||
|StopCondition  |String  |Text from condition dropdown||
|StoplossPrice  |decimal ||
|StopPrice      |decimal ||
|StopSymbol     |String  ||
|Symbol         |_[Symbol][Symbol]_||
|TakeProfitPrice|decimal ||
|Time           |DateTime||
|TimeInForce    |_[TimeInForce][TimeInForce]_||
|TrailingStep   |decimal ||
|TrustID        |String  |if checked NVDR, Set value to "2"|

* if enable Stop Condition change OrderType like table below and set set fields NewOrderRequest below

| OrderType |new OrderType| Description |
|:-|:-|:-|
|Limit|StopLimit||
|MKT|Stop||

**StopCondition Dialog**

![StopCondition](https://missionsoftwarethailand.com/files/neworder_1.jpg)

StopCondition ->  Text from condition dropdown StopCondition dialog

StopSymbol -> Symbol from StopCondition dialog

StopPrice -> Price from StopCondition dialog

* **Session dropdown items list**

![Session ](https://missionsoftwarethailand.com/files/neworder_2.jpg)

