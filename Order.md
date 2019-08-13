[Symbol]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#symbol
[OrderSystemType]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#ordersystemtype
[OrderType]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#ordertype
[Side]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#side
[TimeInForce]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#timeinforce

## NewOrderRequest
#### Flow Display Derivative
![derivative_UI](https://missionsoftwarethailand.com/files/flow_inf_derivative_edit2.jpg)

#### Flow Display Equity
![equity_UI](https://missionsoftwarethailand.com/files/flow_inf_equity_edit.jpg)

#### Flow Display Validity
![validity_UI](https://missionsoftwarethailand.com/files/flow_inf_varidity_edit.jpg)

**Reference Image : Interface**
![equity_UI](https://missionsoftwarethailand.com/files/ui_bar.jpg)

**Flow event NewOrder Request**
![NewOrderRequest_flow](https://www.missionsoftwarethailand.com/files/NewOrderRequest_flow.jpg)

### Check case before send New Order
|Check Case|Derivative|Equity|Warning Description |
|:-|:-:|:-:|:-|
|if limit enable<br>And limit price <= 0 |✓|✓| Invalid limit price |
|quantity <= 0         |✓|✓| Invalid quantity |
|Not found symbol in list |✓|✓| Invalid symbol |
|Account is Derivative and quantity > 500   |✓|| Volume can not over 500. |
|Account is Equity and quantity > 10,000,000  ||✓| Volume can not over 10,000,000 .|
|Account is Equity and quantity > boardlot <br/> and quantity mod boardlot > 0 ||✓| Invalid spread quantity |
|if limit enable <br/> and limit price > 500,000,000 ||✓| Value can not over 500,000,000 |
|Not stop condition <br/> and OrderType = "Stop" or "StopLimit" |✓|✓| Invalid Stop Condition|
|Order type is ATO <br>and Market is not session open|✓|✓| Cannot send order this type,because not in ATO state.|
|Order type is ATC <br>and Market is not session close |✓|✓| Cannot send order this type,because not in ATC state.| 
|limit is enable<br/>and have symbol in list<br/>and limit price > Ceiling |✓|✓|Price can not over ceiling price.|
|limit is enable <br/>and have symbol in list <br/>and limit price < Floor |✓|✓|Price can not lower floor price.|
|limit is enable <br>and and symbol type is equity<br>and Spread Price != 0||✓| Invalid limit price, tick size allow at ...|
|symbol type is equity <br>and Iceberg > 0 <br>and (Iceber > quantity or Iceberg < Boardlot or Iceberg < (quantity / 100) or Quantity % Iceberg > 0) |✓|✓|Invalid iceberg volume|
|Account is Equity <br> and Quantity < Boardlot <br> and Order type is not limit ||✓| oddlot order allow place order limit only.|
|Account is Equity<br>and Quantity < Boardlot <br>and Market is not session open||✓| Can not send oddlot order in this state.|
|Account is Equity<br>and Quantity < Boardlot <br>and TimeInForce not "NONE" ||✓|Can not send oddlot order with TIF|
|Account is Equity<br>and Quantity < Boardlot <br>and IceBerg > 0 ||✓| Can not send oddlot order with iceberg.|
|Account is Equity<br>and Order type is Limit<br>and IceBerg > 0<br>and Market is not Session Open ||✓| Can not send iceberg in this state.|
|OrderType is ATO<br>OrderType is not ATC and Limit<br>and Market is not Session Open |✓|✓| Can not send order in this state.|
|Account is Equity<br>and OderType is Limit<br>and TimeInForce not "NONE"<br>and Market is not Session Open |✓|✓|Can not send limit order with TIF in this state.|
|if Account is Equity<br>and NVDR is checked<br>and symbol can't send NVDR<br>if Symbol can sell order only |✓|✓|symbol allow trade NVDR sell order only |
|Symbol can't trade in NVDR ||✓| symbol not allow trade NVDR.|
|Account is Equity<br>and Market session is close<br>and and OderType is not ATC & Limit||✓| Can not send order in this state.|
|Account is Equity and Market session is close ||✓| Can not send order in this state.|
|Invalid pin |✓|✓| pintext, "Error"|

**How to check symbol available to send NVDR flag**

Get field "NVDR" in symbol list form datafeed, Compare with Order [Side](https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#side)

|Type|Value|
|:-|:-|
|ALL|0|
|SELL_ONLY|1|
|NONE|2|

Example : Symbol "XYZ" NVDR value is 1, Order side is buy this symbol can't  send because this symbol support sell only

Map Dropdown OrderType to enum 
[OrderType](https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#OrderType)

| Dropdown order type |Enum OrderType| Description |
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
|SessSubID      |String  |index from session dropdown|
|Side           |_[Side][Side]_||
|StopCondition  |String  |index from condition dropdown||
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

StopCondition ->  index from condition dropdown StopCondition dialog

StopSymbol -> Symbol from StopCondition dialog

StopPrice -> Price from StopCondition dialog

* **Session dropdown items list**

![Session ](https://missionsoftwarethailand.com/files/neworder_2.jpg)

### Example Message NewOrderRequest (Buy - LIMIT )
``` JSON5

{
   "EndMessage":false,
   "MessageID":"519ac5b9-d0e1-4431-ad2e-e83402d1e7cc",
   "MessageType":"NewOrderRequest",
   "Account":"85000428",
   "BreakEven":0,
   "ExpirationDate":"\/Date(0)\/",
   "ID":"931351c3-a8bf-4128-b926-d29b52f94314",
   "IceBerg":0,
   "LimitPrice":45.00,
   "MagicNumber":0,
   "OrderIDFreewill":null,
   "OrderSystemType":0,
   "OrderType":2,
   "Quantity":100,
   "SessSubID":"",
   "Side":0,
   "StopCondition":null,
   "StopPrice":0,
   "StopSymbol":null,
   "StoplossPrice":0,
   "Symbol":{
      "Currency":"THB",
      "Exchange":"EQUITY",
      "Name":"PTT"
   },
   "TakeprofitPrice":0,
   "Time":"\/Date(1564675974177+0700)\/",
   "TimeInForce":12,
   "TrailingStep":0,
   "TrustID":""
}

```

### Example Message NewOrderRequest (Sell - MP)
``` JSON5

{
   "EndMessage":false,
   "MessageID":"8164089e-a001-46cc-887b-8e391c9138cb",
   "MessageType":"NewOrderRequest",
   "Account":"85000421",
   "BreakEven":0,
   "ExpirationDate":"\/Date(0)\/",
   "ID":"79648d74-3fed-4776-9163-42a0a44ddfb1",
   "IceBerg":0,
   "LimitPrice":0,
   "MagicNumber":0,
   "OrderIDFreewill":null,
   "OrderSystemType":0,
   "OrderType":0,
   "Quantity":500,
   "SessSubID":"",
   "Side":1,
   "StopCondition":null,
   "StopPrice":0,
   "StopSymbol":null,
   "StoplossPrice":0,
   "Symbol":{
      "Currency":"THB",
      "Exchange":"EQUITY",
      "Name":"BBL"
   },
   "TakeprofitPrice":0,
   "Time":"\/Date(1564676675034+0700)\/",
   "TimeInForce":9,
   "TrailingStep":0,
   "TrustID":""
}

```

### Example Message NewOrderRequest (Buy - LIMIT - StopCondition(S50U19 Bid <= 1080 )  )
``` JSON5

{
   "EndMessage":false,
   "MessageID":"4efd7966-ab05-4cca-b3f5-e28307bfddaa",
   "MessageType":"NewOrderRequest",
   "Account":"85000420",
   "BreakEven":0,
   "ExpirationDate":"\/Date(0)\/",
   "ID":"9be03707-91fa-4e06-b70a-91c5309eab82",
   "IceBerg":0,
   "LimitPrice":1100.00,
   "MagicNumber":0,
   "OrderIDFreewill":null,
   "OrderSystemType":0,
   "OrderType":3,
   "Quantity":1,
   "SessSubID":"",
   "Side":2,
   "StopCondition":"2",
   "StopPrice":1080.00,
   "StopSymbol":"S50U19",
   "StoplossPrice":0,
   "Symbol":{
      "Currency":"THB",
      "Exchange":"DERIVATIVE",
      "Name":"S50U19"
   },
   "TakeprofitPrice":0,
   "Time":"\/Date(1564676872000+0700)\/",
   "TimeInForce":0,
   "TrailingStep":0,
   "TrustID":""
}

```

### Example Message NewOrderRequest (GOZ19 OPEN Long Limit )
``` JSON5

{
   "EndMessage":false,
   "MessageID":"b15d5083-4126-4b07-a6b6-102bab4f277e",
   "MessageType":"NewOrderRequest",
   "Account":"85000110",
   "BreakEven":0,
   "ExpirationDate":"\/Date(0)\/",
   "ID":"467301a6-c017-40a6-95ef-e15b075b8755",
   "IceBerg":0,
   "LimitPrice":1300.00,
   "MagicNumber":0,
   "OrderIDFreewill":null,
   "OrderSystemType":0,
   "OrderType":2,
   "Quantity":1,
   "SessSubID":"",
   "Side":2,
   "StopCondition":null,
   "StopPrice":0,
   "StopSymbol":null,
   "StoplossPrice":0,
   "Symbol":{
      "Currency":"THB",
      "Exchange":"DERIVATIVE",
      "Name":"GOZ19"
   },
   "TakeprofitPrice":0,
   "Time":"\/Date(1565697085717+0700)\/",
   "TimeInForce":0,
   "TrailingStep":0,
   "TrustID":""
}

```

### Example Message NewOrderRequest (GOZ19 OPEN Long MP)
``` JSON5

{
   "EndMessage":false,
   "MessageID":"eb3a70e0-9834-4acf-b234-ff2ce06e0d04",
   "MessageType":"NewOrderRequest",
   "Account":"85000110",
   "BreakEven":0,
   "ExpirationDate":"\/Date(0)\/",
   "ID":"7d080e36-77ae-4194-b9d9-4e6ef7805bf5",
   "IceBerg":0,
   "LimitPrice":0,
   "MagicNumber":0,
   "OrderIDFreewill":null,
   "OrderSystemType":0,
   "OrderType":0,
   "Quantity":1,
   "SessSubID":"",
   "Side":2,
   "StopCondition":null,
   "StopPrice":0,
   "StopSymbol":null,
   "StoplossPrice":0,
   "Symbol":{
      "Currency":"THB",
      "Exchange":"DERIVATIVE",
      "Name":"GOZ19"
   },
   "TakeprofitPrice":0,
   "Time":"\/Date(1565697637509+0700)\/",
   "TimeInForce":0,
   "TrailingStep":0,
   "TrustID":""
}

```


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

### Flow event Modify Order
![flow modify]( https://www.missionsoftwarethailand.com/files/modifyOrder_flow.jpg)

### Model dialog modify
![model_modify](https://www.missionsoftwarethailand.com/files/model_modify.jpg)

**Condition visible / hide each panel modify**
1. hide at Execution->"Status" is Filled 
2. always hide at Execution->"Status" is Filled . and visible at "OrderType" is **Limit** or **StopLimit** or **Market** or **ATO** or **ATC** or **MKT** or **MTL**
     - **Input LimitPrice** enable at "OrderType" is **Limit** or **StopLimit**   
3. always hide at Execution->"Status" is Filled or account type is **Derivative** or "OrderType" is **ATO** or "OrderType" is **ATC** or MarketStatus is PreOpen or MarketStatus is PreClose
4. always hide at account type is **Derivative**.

**DropdownItems OrderType(1) Modify Dialog**
- if MarketStatus is **PreOpen** --> "Limit" , "ATO"
- if MarketStatus is **PreClose** --> "Limit" , "ATC"
- Other case  --> "Limit" , "ATC" , "MKT" , "MTL"

|Field | Type | Description |
|:-|:-|:-|
|ID|String|ID of order to modify|
|RequestID|String|new unique ID |
|ExpirationDate|DateTime||
|IceBerg|long||
|LimitPrice|decimal||
|StopPrice|decimal||
|Filled|Boolean|if Execution staus = Filled , Set true|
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
### MessageResponse
event return result request success or not, for response result ModifyOrderRequset and warning message normally

if Value "Result" is not empty, Popup dialog warning with message "Result" 
``` JSON5
{
   "EndMessage":false,
   "MessageID":"6c406398-ee8e-44be-ba35-08e336a264cd", // Request ID from Modify
   "MessageType":"MessageResponse",
   "Result":""
}
```
### Flow Modify Process

![news_reader](https://missionsoftwarethailand.com/files/modify_process.jpg)

## Cancle Order Request
|Field|Type|Description|
|:-|:-|:-|
|ID |String |ID of order to Cancle|
|OrderSystemType |OrderSystemType ||
|RequestID |String|New unique ID|

**Example : Cancle Order**
```json5
{
   "EndMessage":false,
   "MessageID":"418e39b9-70e1-47f2-bb77-e4faff7475aa",
   "MessageType":"CancelOrderRequest",
   "ID":"12793bf1-acb6-49dd-8644-9112f3813ed0",
   "OrderSystemType":0,
   "RequestID":"99836b6d-1112-4082-9fa1-e372c60c55b4"
}
```