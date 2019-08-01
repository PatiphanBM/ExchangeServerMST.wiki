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
### PortfolioEquityResponse
event update PortfolioEquityResponse, update all (auto send from exchange server and resend again if client request)
### PortfolioEquityCreditBalanceResponse
event update PortfolioEquityCreditBalanceResponse, update all (auto send from exchange server and resend again if client request)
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



* Example
```JSON5
{
   "EndMessage":false,
   "MessageID":"ff47746f-aaf7-46a5-ac07-b9ed2b4268b2",
   "MessageType":"DealsResponse",
   "AccountID":"85000428",
   "Deals":null,
   "DealsEquity":[
   ],
   "DealsEquityCreditBalance":null
}
```

### EditUserPasswordResponse
response from request to change password login
### EditUserPinResponse
response from request to change PIN Trade
### OrderUpdate
event update NewOrderRequest, So update value below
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
