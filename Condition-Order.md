[OrderSystemType]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#ordersystemtype
[OrderType]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#ordertype
[Side]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#side
[TimeInForce]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#timeinforce
[Symbol]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#symbol
[Statuscondition]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Condition-Order#statuscondition
[Symbol]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#symbol

#### Flow : Conditional Diagram
<ins>**Request**

![new-cond](https://missionsoftwarethailand.com/files/flow_newcondition_req.jpg)

<ins>**Response**

![Res-cond](https://missionsoftwarethailand.com/files/flow_condition_response.jpg)

## Case condition to enable modify, cancel and show modify ,cancel icon

![cond](http://www.missionsoftwarethailand.com/files/cond_5.png)

```C#
order.ExecStatus == StatusCondition.Activated || order.ExecStatus == StatusCondition.Opened
```

## NewOrderCondition

|Field | Type | Description | Column Display |
|:-|:-|:-|:-|
|ID          |String|Uniq order ID|Uniq order|
|Account     |String |Account||
|BreakEven   |double |Break Even||
|CostPrice   |decimal|Cost Price||
|ExecMessage |String ||Text(Error case)|
|ExecStatus  |_[StatusCondition][Statuscondition]_||Status|
|ExecTime    |DateTime|||
|ExpirationDate|DateTime|Expiration Date|Expiration date|
|[LastPrice](https://www.missionsoftwarethailand.com/exchangews_test/serviceapi.aspx?cmd=GET_LAST_PRICE&param=PTT)   |decimal|||
|LimitPrice  |decimal|Limit price|Limit Price|
|OrderType   |_[OrderType][OrderType]_|Order Type|Type|
|Quantity    |long   |Quantity|Qty|
|RefMagicNumber|decimal|||
|Side        |Side   ||Side|
|StoplossPrice|decimal|StopLoss price|StopLoss|
|Symbol      |[Symbol][Symbol] ||Symbol|
|TakeprofitPrice|decimal|Takeprofit Price|Takeprofit|
|Time        |DateTime||Time|
|TrailingStep|double |Trailing Step|TS|
|TrendLinePrice |decimal|Trendline Price|Trendline|
|TrustID     |String |NVDR|TTF|

**Reference Image : Condition Request**

![ref](https://i.ibb.co/QCvM1TH/nvdr.jpg)

**Reference Image : Condition Response**

![res](https://i.ibb.co/y8qHxs2/con-res.png)

**Example : NewOrderCondition Request**
```json5
{
   "EndMessage":false,
   "MessageID":"1c1108f9-7e50-4bf7-8fa0-1e79e9650406",
   "MessageType":"NewOrderCondition",
   "Account":"85000371",
   "BreakEvent":0,
   "CostPrice":0,
   "ExecTime":"\/Date(1563964221936)\/",
   "ExpirationDate":"\/Date(0)\/",
   "ID":"8ad3cb4a-715f-47fd-9916-ece7e3858317",
   "LastPrice":4.86,
   "LimitPrice":0,
   "OrderType":0,
   "Quantity":100,
   "RefMagicNumber":0,
   "Side":0,
   "StoplossPrice":0,
   "Symbol":{
      "Currency":"THB",
      "Exchange":"EQUITY",
      "Name":"AAV"
   },
   "TakeprofitPrice":0,
   "Time":"\/Date(1563964221936)\/",
   "TrailingStep":0,
   "TrendLinePrice":3.59,
   "TrustID":null
}
```

**Example : NewOrderCondition Response**
```json5
{  
   "EndMessage":false,
   "MessageID":"161e188f-c014-46ec-a863-a615ccf50fda",
   "MessageType":"NewOrderCondition",
   "Account":"85000371",
   "BreakEvent":0,
   "CostPrice":0,
   "ExecMessage":null,
   "ExecStatus":0,
   "ExecTime":"\/Date(1563964871543)\/",
   "ExpirationDate":"\/Date(0)\/",
   "ID":"abe5790f-a0fa-478d-bd0c-5b20f1556ed6",
   "LastPrice":4.86,
   "LimitPrice":0,
   "OrderType":0,
   "Quantity":100,
   "RefMagicNumber":0,
   "Side":0,
   "StoplossPrice":0,
   "Symbol":{  
      "Currency":"THB",
      "Exchange":"EQUITY",
      "Name":"AAV"
   },
   "TakeprofitPrice":0,
   "Time":"\/Date(1563964863111)\/",
   "TrailingStep":0,
   "TrendLinePrice":3.28,
   "TrustID":null
}
```


## ModifyOrderConditional

* case symbol tfex

![cond_mo1](http://www.missionsoftwarethailand.com/files/cond_mo1.jpg)

* case symbol equity

![cond_mo1](http://www.missionsoftwarethailand.com/files/cond_mo2.jpg)

|Field | Type | Description |
|:-|:-|:-|
|ID             |String |Uniq order ID|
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
|TrendLinePrice   |decimal||
|TrustID     |String | if Checked , Set value = "2" |

**Example : ModifyOrderConditional Request**
```json5
{
   "EndMessage":false,
   "MessageID":"ca2b16b4-d031-4cbe-89ed-ac0258995978",
   "MessageType":"ModifyOrderCondition",
   "Account":"85000111",
   "BreakEvent":0,
   "CostPrice":0,
   "ExpirationDate":"\/Date(0)\/",
   "ID":"20fb6825-40f7-4d45-b331-eab976b4aa32",
   "LastPrice":4.02,
   "OrderType":0,
   "Quantity":100,
   "StoplossPrice":0.00,
   "TakeprofitPrice":0.00,
   "TrailingStep":0,
   "TrendLinePrice":4.02,
   "TriggerPrice":0,
   "TrustID":""
}
```
**Example : ModifyOrderConditional Response**
```json5
{
   "EndMessage":false,
   "MessageID":"6f250390-3207-4d42-919f-cf85166307bf",
   "MessageType":"NewOrderCondition",
   "Account":"85000111",
   "BreakEvent":0,
   "CostPrice":0,
   "ExecMessage":null,
   "ExecStatus":0,
   "ExecTime":"\/Date(1564026069181)\/",
   "ExpirationDate":"\/Date(0)\/",
   "ID":"20fb6825-40f7-4d45-b331-eab976b4aa32",
   "LastPrice":4.02,
   "LimitPrice":0,
   "OrderType":0,
   "Quantity":100,
   "RefMagicNumber":0,
   "Side":0,
   "StoplossPrice":0.00,
   "Symbol":{
      "Currency":"THB",
      "Exchange":"EQUITY",
      "Name":"AAV"
   },
   "TakeprofitPrice":0.00,
   "Time":"\/Date(1564025713773)\/",
   "TrailingStep":0,
   "TrendLinePrice":4.02,
   "TrustID":""
}
```

## CancleOrderConditional
|Field | Type | Description |
|:-|:-|:-|
|ID|String|Uniq order ID|

**Example : CancleOrderConditional Request**
```json5
{  
   "EndMessage":false,
   "MessageID":"ec1ff0b2-e8ae-406f-be92-00ba1215d233",
   "MessageType":"CancelOrderCondition",
   "ID":"20fb6825-40f7-4d45-b331-eab976b4aa32"
}
```

**Example : CancleOrderConditional Response**
```json5
{
   "EndMessage":false,
   "MessageID":"6f250390-3207-4d42-919f-cf85166307bf",
   "MessageType":"NewOrderCondition",
   "Account":"85000111",
   "BreakEvent":0,
   "CostPrice":0,
   "ExecMessage":null,
   "ExecStatus":4,
   "ExecTime":"\/Date(1564027398174)\/",
   "ExpirationDate":"\/Date(0)\/",
   "ID":"20fb6825-40f7-4d45-b331-eab976b4aa32",
   "LastPrice":4.02,
   "LimitPrice":0,
   "OrderType":0,
   "Quantity":100,
   "RefMagicNumber":0,
   "Side":0,
   "StoplossPrice":0.00,
   "Symbol":{
      "Currency":"THB",
      "Exchange":"EQUITY",
      "Name":"AAV"
   },
   "TakeprofitPrice":0.00,
   "Time":"\/Date(1564025713773)\/",
   "TrailingStep":0,
   "TrendLinePrice":4.02,
   "TrustID":"2"
}
```

### StatusCondition
|Enum | Value | Description |
|:-|:-|:-|
|Opened    | 0 ||
|Activated | 1 ||
|Done      | 2 ||
|Rejected  | 3 ||
|Cancelled | 4 ||
|Expiried  | 5 ||

#### Flow : NewConditionOrder Interface
![con-inf](https://missionsoftwarethailand.com/files/flow_inf_newconditionorder.jpg)

### Check case before send Condition
|Check Case|Warning Description |
|:-|:-|
|initial price <= 0|Invalid initial price|
|trendline pric <= 0|Invalid trendline price|
|limit price <= 0|Invalid limit price|
|trigger price <= 0|Invalid trigger price|
|cost price < 0|Invalid cost price|
|stoploss price < 0|Invalid stoploss price|
|Break Even value <= 0|Invalid Break Even value|
|iTrailing Step value <= 0|Invalid Trailing Step value|
|takeprofit price < 0|Invalid takeprofit price|
|quantity <= 0|Invalid quantity|
|if allow key expire date, Check value is future mor than current day|Invalid expire date|
|trendline price equal last price|Invalid stoploss, can not set equal lastprice|
|takeprofit price equal last price|Invalid takeprofit, can not set equal lastprice|
|PIN invalid|Invalid PIN|
|symbol invalid|Can not trading symbol|
|Check spread quantity|Invalid spread quantity|
|Check size limit price|Invalid limit price, tick size allow at ...|
|account equity and select NVDR , if order side is buy but symbol support NVDR sell only |allow trade NVDR sell order only.|
|account equity and select NVDR but symbol not support trade NVDR|not allow trade NVDR.|

#### Flow : Send Conditional Order
![send-cond](https://missionsoftwarethailand.com/files/flow_sendconditionorder2.jpg)

**Examplel : Get Last Price Symbol**

URL Request : https://www.missionsoftwarethailand.com/exchangews_test/serviceapi.aspx?cmd=GET_LAST_PRICE&param= **XX**

**XX** = Symbol