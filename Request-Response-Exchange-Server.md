### Request/Response Exchange Server
There are message request, so exchange server will send response come back suddenly

### Request for Get/refresh Order + Excution

* Example Request

```JSON5
{
   "EndMessage":false,
   "MessageID":"fc9b2751-cbd2-43e6-a8ff-eb9a60f95cb7",
   "MessageType":"ActiveOrderRequest",
   "Username":"8500042"
}
```
### Response message "ActiveOrderResponse"
event response from request , update any orders and execution (can replace)

|  Field | Type |Description|
|:-|:-|:-|
| Executions|List<_[Execution][Execution]_>||
|Orders|List<_[Order][Order]_> ||

* Example Request

```JSON5
{
"EndMessage":false,
"MessageID":"4427ec39-2df2-4834-9d4a-599a3aa4803e",
"MessageType":"ActiveOrderResponse",
"Executions":[],
"Orders":[]
}
```

### Request for Get/refresh Portfolio
Message request "PortfolioRequest"

|  Field | Type |Description|
|:-|:-|:-|
| AccountID|String||
|AccountType|AccountType ||
| CreditType|CreditType ||
|Page|Int| 0 = get all|

* Example Request

```JSON5
{
   "EndMessage":false,
   "MessageID":"bbd60eae-e366-4aeb-86ac-035d013ff243",
   "MessageType":"PortfolioRequest",
   "AccountID":"85000420",
   "AccountType":0,
   "CreditType":1,
   "Page":0
}
```
### Response message portfolio
response have 3 message response follow by request AccountType and CreditType type

1. **PortfolioResponse**

|  Field | Type |Description|
|:-|:-|:-|
| AccountID|String||
|Portfolio|List[[Portfolio](https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#portfolio)]||

```JSON5
{
   "EndMessage":false,
   "MessageID":"164cbed8-5993-42df-aeb1-a7ce2a80ff51",
   "MessageType":"PortfolioResponse",
   "AccountID":"85000420",
   "Portfolio":[]
}
```
2. **PortfolioEquityResponse**

|  Field | Type |Description|
|:-|:-|:-|
| AccountID|String||
|Portfolio|List[[PortfolioEquity](https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#PortfolioEquity)]||

```JSON5
{
   "EndMessage":false,
   "MessageID":"58fb1f23-67b7-4648-b8f6-c5fae28a49a8",
   "MessageType":"PortfolioEquityResponse",
   "AccountID":"85000421",
   "Portfolio":[
      {
         "AccountNo":"85000421",
         "ActualVolume":200,
         "Amount":9560.94,
         "AvaiVolume":200.00,
         "AvgPrice":47.804700,
         "RN":"3",
         "SecSymbol":"PTT",
         "StartPrice":0.00,
         "StartVolume":0,
         "Stock_Type":"2",
         "Stock_Type_Char":"",
         "TodayRealize":0.00,
         "TrusteeId":""
      }
   ]
}
```
3. **PortfolioEquityCreditBalanceResponse**

|  Field | Type |Description|
|:-|:-|:-|
| AccountID|String||
|Portfolio|List[[PortfolioEquityCreditBalance](https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#PortfolioEquityCreditBalance)]||

```JSON5
{
   "EndMessage":false,
   "MessageID":"164cbed8-5993-42df-aeb1-a7ce2a80ff51",
   "MessageType":"PortfolioEquityCreditBalanceResponse",
   "AccountID":"85000420",
   "Portfolio":[]
}
```

### Request for Get/refresh Deals summary
Message request "DealsRequest"

|  Field | Type |Description|
|:-|:-|:-|
| AccountID|String||
|Page|Int| 0 = get all|

* Example Request

```JSON5
{
   "EndMessage":false,
   "MessageID":"ff47746f-aaf7-46a5-ac07-b9ed2b4268b2",
   "MessageType":"DealsRequest",
   "AccountID":"85000421",
   "Page":0
}
```
### Response message "DealsResponse"
Message [DealsResponse](https://github.com/PatiphanBM/ExchangeServerMST/wiki/Realtime-Event-Exchange-Server#dealsresponse)

## How to get side deal equity
get side from request [ActiveOrderRequest](https://github.com/PatiphanBM/ExchangeServerMST/wiki/Request-Response-Exchange-Server?fbclid=IwAR3VR800VXA_iuJvypFEEgxbh93iHwqLj1-GbPn-lIxw5ltHsdBLW5Bpfqs#response-message-activeorderresponse)

**Example deal response**

```JSON5
{
   "EndMessage":false,
   "MessageID":"7c1a1890-45b3-4c00-bab4-a9e7689847a0",
   "MessageType":"DealsResponse",
   "AccountID":"85000421",
   "Deals":null,
   "DealsEquity":[
      {
         "RN":"1",
         "SecSymbol":"CKP",
         "confirmno":"3712",
         "dealdate":"20191025",
         "dealprice":6.450000,
         "dealtime":"104805",
         "dealvolume":3000,
         "orderno":"4741",
         "side":null,
         "sumclearingfee":0.19,
         "sumcomm":19.35,
         "sumtradingfee":1.16,
         "sumvat":1.45
      },
      {
         "RN":"1",
         "SecSymbol":"CKP",
         "confirmno":"8651",
         "dealdate":"20191025",
         "dealprice":6.200000,
         "dealtime":"150152",
         "dealvolume":2000,
         "orderno":"7743",
         "side":null,
         "sumclearingfee":0.13,
         "sumcomm":12.40,
         "sumtradingfee":0.75,
         "sumvat":0.93
      }
   ],
   "DealsEquityCreditBalance":null
}
```

**Example Response message "ActiveOrderResponse"**
```json5
{
   "EndMessage":false,
   "MessageID":"a26bb0ae-6d0f-41c8-990d-b927c97dd06d",
   "MessageType":"ActiveOrderResponse",
   "Executions":[
      {
         "EndMessage":false,
         "MessageID":"fc5f6c86-0502-4922-9f66-4278abd9039d",
         "MessageType":"Execution",
         "AverrageFillPrice":6.20000000,
         "CancelledQuantity":0,
         "FilledQuantity":2000,
         "LastOrderID":"46bf034a-79b2-4347-9c80-fb1c3f47eb18",
         "LastPrice":6.20000000,
         "LastQuantity":2000,
         "LeaveQuantity":0,
         "Message":"",
         "OrderID":"46bf034a-79b2-4347-9c80-fb1c3f47eb18",
         "Status":3,
         "Time":"\/Date(1571990512000)\/",
         "TrustID":null
      },
      {
         "EndMessage":false,
         "MessageID":"dd16e5a0-0f9c-4c34-910f-3e0f93a49535",
         "MessageType":"Execution",
         "AverrageFillPrice":6.45000000,
         "CancelledQuantity":0,
         "FilledQuantity":3000,
         "LastOrderID":"7c8d44dc-0ea1-4354-afcd-2e49ac649566",
         "LastPrice":6.45000000,
         "LastQuantity":3000,
         "LeaveQuantity":0,
         "Message":"",
         "OrderID":"7c8d44dc-0ea1-4354-afcd-2e49ac649566",
         "Status":3,
         "Time":"\/Date(1571975285000)\/",
         "TrustID":null
      },
      {
         "EndMessage":false,
         "MessageID":"d792e4a8-6eb6-4b2c-857a-d17e1d1bbe16",
         "MessageType":"Execution",
         "AverrageFillPrice":0.00000000,
         "CancelledQuantity":4000,
         "FilledQuantity":0,
         "LastOrderID":"99ce8f50-95cc-483e-af93-5e3bf81b9459",
         "LastPrice":0.00000000,
         "LastQuantity":0,
         "LeaveQuantity":0,
         "Message":"",
         "OrderID":"fbbd5940-ac1a-4424-85a0-7e3145c1e8b2",
         "Status":6,
         "Time":"\/Date(1571993910000)\/",
         "TrustID":null
      }
   ],
   "Orders":[
      {
         "EndMessage":false,
         "MessageID":"5bfeba61-6bba-46dd-8c99-5a6d8c94fb55",
         "MessageType":"NewOrderRequest",
         "Account":"85000421",
         "BreakEven":0,
         "ExpirationDate":"\/Date(0)\/",
         "ID":"46bf034a-79b2-4347-9c80-fb1c3f47eb18",
         "IceBerg":0,
         "LimitPrice":6.20000000,
         "MagicNumber":0,
         "OrderIDFreewill":"7743",
         "OrderSystemType":0,
         "OrderType":2,
         "Quantity":2000,
         "SessSubID":null,
         "Side":1,
         "StopCondition":null,
         "StopPrice":0.00000000,
         "StopSymbol":null,
         "StoplossPrice":0,
         "Symbol":{
            "Currency":"THB",
            "Exchange":"EQUITY",
            "Name":"CKP"
         },
         "TakeprofitPrice":0,
         "Time":"\/Date(1571990355000)\/",
         "TimeInForce":12,
         "TrailingStep":0,
         "TrustID":""
      },
      {
         "EndMessage":false,
         "MessageID":"6ec2c943-c10a-428d-8d86-7a637029ea17",
         "MessageType":"NewOrderRequest",
         "Account":"85000421",
         "BreakEven":0,
         "ExpirationDate":"\/Date(0)\/",
         "ID":"7c8d44dc-0ea1-4354-afcd-2e49ac649566",
         "IceBerg":0,
         "LimitPrice":6.45000000,
         "MagicNumber":0,
         "OrderIDFreewill":"4741",
         "OrderSystemType":0,
         "OrderType":2,
         "Quantity":3000,
         "SessSubID":null,
         "Side":1,
         "StopCondition":null,
         "StopPrice":0.00000000,
         "StopSymbol":null,
         "StoplossPrice":0,
         "Symbol":{
            "Currency":"THB",
            "Exchange":"EQUITY",
            "Name":"CKP"
         },
         "TakeprofitPrice":0,
         "Time":"\/Date(1571975282000)\/",
         "TimeInForce":12,
         "TrailingStep":0,
         "TrustID":""
      },
      {
         "EndMessage":false,
         "MessageID":"7e7b39bd-1abf-4c21-acc1-87a3128cd553",
         "MessageType":"NewOrderRequest",
         "Account":"85000421",
         "BreakEven":0,
         "ExpirationDate":"\/Date(0)\/",
         "ID":"fbbd5940-ac1a-4424-85a0-7e3145c1e8b2",
         "IceBerg":0,
         "LimitPrice":6.20000000,
         "MagicNumber":0,
         "OrderIDFreewill":"8446",
         "OrderSystemType":0,
         "OrderType":2,
         "Quantity":4000,
         "SessSubID":null,
         "Side":0,
         "StopCondition":null,
         "StopPrice":0.00000000,
         "StopSymbol":null,
         "StoplossPrice":0,
         "Symbol":{
            "Currency":"THB",
            "Exchange":"EQUITY",
            "Name":"CKP"
         },
         "TakeprofitPrice":0,
         "Time":"\/Date(1571991920000)\/",
         "TimeInForce":12,
         "TrailingStep":0,
         "TrustID":""
      }
   ]
}
```

![flow map](https://www.missionsoftwarethailand.com/files/2019-10-25_1859572.png)
