## Realtime Event Exchange Server

![flow_event](https://www.missionsoftwarethailand.com/files/EventUpdate_1.jpg)

### Execution
event update order and match quantity
Message [Execution](https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#execution)

### Account
event update full info account
Message [Account](https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#account)

### ServerInfoMessage
event warning message from exchang server, warning Popup message dialog with OK button

|Field | Type | Description |
|:-|:-|:-|
|Info|String|  Message warning  |
|Exit|Boolean|  after click ok dialog warning if value "true" Force logout web |

### MessageResponse
event return result request success or not, for response result ModifyOrderRequset and warning message normally
### PortfolioResponse
event update PortfolioResponse, update all list (auto send from exchange server and resend again if client request)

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
### PortfolioEquityResponse
event update PortfolioEquityResponse, update all (auto send from exchange server and resend again if client request)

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

### PortfolioEquityCreditBalanceResponse
event update PortfolioEquityCreditBalanceResponse, update all (auto send from exchange server and resend again if client request)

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

### PortfolioStatusResponse
event update balance info (auto send from exchange server and resend again if client request)
### DealsResponse
event update deals summary , update all list so 1 response update 1 field only "Deals" or "DealsEquity" or "DealsEquityCreditBalance" (auto send from exchange server and resend again if client request)

|  Field | Type |Description|
|:-|:-|:-|
| AccountID|String||
|Deals|[Deal](https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#deal)||
|DealsEquity|[DealEquity](https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#DealEquity)||
|DealsEquityCreditBalance|[DealEquity](https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#DealEquity)||



* Example Get Deal Equity account
```JSON5
{
   "EndMessage":false,
   "MessageID":"01ca52e7-7c14-4439-8cd0-463b62ebe191",
   "MessageType":"DealsResponse",
   "AccountID":"85000421",
   "Deals":null,
   "DealsEquity":[
      {
         "RN":"1",
         "SecSymbol":"PTT",
         "confirmno":"18",
         "dealdate":"20190802",
         "dealprice":50.500000,
         "dealtime":"121637",
         "dealvolume":100,
         "orderno":"26",
         "sumclearingfee":0.05,
         "sumcomm":5.05,
         "sumtradingfee":0.30,
         "sumvat":0.38
      },
      {
         "RN":"1",
         "SecSymbol":"PTT",
         "confirmno":"22",
         "dealdate":"20190802",
         "dealprice":45.000000,
         "dealtime":"150003",
         "dealvolume":100,
         "orderno":"29",
         "sumclearingfee":0.05,
         "sumcomm":4.50,
         "sumtradingfee":0.27,
         "sumvat":0.34
      }
   ],
   "DealsEquityCreditBalance":null
}
```

### EditUserPasswordResponse
response from request to change password login
### EditUserPinResponse
response from request to change PIN Trade
### OrderUpdate
event update order, Message data is [NewOrderRequest](https://github.com/PatiphanBM/ExchangeServerMST/wiki/New-Order#neworderrequest-1), So update value below
* Quantity
* OrderType
* LimitPrice
* StopPrice
* TimeInForce
* ExpirationDate
* OrderIDFreewill
* IceBerg
* TrustID

### NewOrderCondition
event update condition order, update any info [NewOrderCondition](https://github.com/PatiphanBM/ExchangeServerMST/wiki/Condition-Order#newordercondition)
