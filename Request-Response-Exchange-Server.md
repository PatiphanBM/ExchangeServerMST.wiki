### Request/Response Exchange Server
There are message request, so exchange server will send response back suddenly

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
   "MessageID":"41a45a6a-64ff-4a84-b065-bb408d1c97ba",
   "MessageType":"PortfolioEquityResponse",
   "AccountID":"85000421",
   "Portfolio":[]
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
Message [DealsResponse](https://github.com/PatiphanBM/ExchangeServerMST/wiki/Realtime-Event-Exchange-Server/_edit#dealsresponse)