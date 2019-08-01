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
### PortfolioResponse (send all list)
event update PortfolioResponse (auto send from exchange server and resend again if client request)
### PortfolioEquityResponse (send all list)
event update PortfolioEquityResponse (auto send from exchange server and resend again if client request)
### PortfolioEquityCreditBalanceResponse (send all list)
event update PortfolioEquityCreditBalanceResponse (auto send from exchange server and resend again if client request)
### PortfolioStatusResponse
event update balance info (auto send from exchange server and resend again if client request)
### DealsResponse (send all list deals )
event update DealsResponse (auto send from exchange server and resend again if client request)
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
