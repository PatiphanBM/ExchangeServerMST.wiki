## Realtime Event Exchange Server

![flow_event](https://www.missionsoftwarethailand.com/files/EventUpdate_1.jpg)

### Execution
event update order and match quantity
Message [Execution](https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#execution)

```JSON5
{
   "EndMessage":false,
   "MessageID":"8f0ecb52-f865-427c-a2ce-42174b46992d",
   "MessageType":"Execution",
   "AverrageFillPrice":0,
   "CancelledQuantity":0,
   "FilledQuantity":0,
   "LastOrderID":"fe865476-f2f4-4d7a-a2a9-9e4737538376",
   "LastPrice":0,
   "LastQuantity":0,
   "LeaveQuantity":100,
   "Message":"",
   "OrderID":"fe865476-f2f4-4d7a-a2a9-9e4737538376",
   "Status":0,
   "Time":"\/Date(1564739961740)\/",
   "TrustID":null
}
```

### Account
event update full info account
Message [Account](https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#account)

**Example update Account 85000421**
``` JSON5
{
   "EndMessage":false,
   "MessageID":"8caab946-e139-4416-8ddf-84c20ce6f81a",
   "MessageType":"Account",
   "AccountType":1,
   "Balance":0.00000000,
   "CreditType":1,
   "Currency":"THB",
   "Deals":[

   ],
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
   "DealsEquityCreditBalance":[

   ],
   "FullName":"EquityCash",
   "Name":"85000421",
   "Portfolio":[

   ],
   "PortfolioEquity":[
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
   ],
   "PortfolioEquityCreditBalance":[

   ],
   "PortfolioStatus":{
      "CalMarginMethod":null,
      "CallForce":0,
      "CallForceFlag":null,
      "CallMargin":0,
      "CashBalance":0,
      "Collateral":0,
      "CommVat":0,
      "Confirmedcomm":0,
      "CreditAvai":0,
      "CreditLimit":0,
      "CurEE":0,
      "CurEquity":0,
      "CurFM":0,
      "CurIM":0,
      "CurMM":0,
      "CurMTM":0,
      "CurSuperFM":0,
      "CurSuperIM":0,
      "CurSuperMM":0,
      "Custid":null,
      "Deposit":0,
      "FC_Collateral":0,
      "InitCashBalance":0,
      "MTMFlag":null,
      "MarginCalculation":null,
      "MinimumCash":0,
      "NonCashCollateral":0,
      "PendingComm":0,
      "PreEE":0,
      "PreEquity":0,
      "PreFM":0,
      "PreIM":0,
      "PreMM":0,
      "PreMTM":0,
      "PreSuperFM":0,
      "PreSuperIM":0,
      "PreSuperMM":0,
      "Premium":0,
      "ProfitLoss":0,
      "Withdrawal":0
   },
   "PortfolioStatusEquity":{
      "AP":0.00,
      "AP_Trade":0,
      "AR":9560.94,
      "AR_Trade":0,
      "AccountNo":"85000421",
      "BuyCredit":40577.71,
      "CashBalance":10027.73,
      "CreditLimit":150000.00,
      "Credit_Type":"1",
      "RN":"1",
      "TotalBuy_match":9560.94,
      "TotalBuy_unmatch":0.00,
      "TraderId":"0175"
   },
   "PortfolioStatusEquityCreditBalance":{
      "AP":0,
      "AP_T1":0,
      "AP_T2":0,
      "AR":0,
      "AR_T1":0,
      "AR_T2":0,
      "Action":null,
      "Asset":0,
      "BMV":0,
      "BorrowMR":0,
      "BuyCredit":0,
      "BuyMr":0,
      "BuyUnmatch":0,
      "CUST_ID":null,
      "Call_Force":0,
      "Call_Margin":0,
      "CashBalance":0,
      "Collat":0,
      "CreditLimit":0,
      "Debt":0,
      "DelFlag":null,
      "EE":0,
      "EE_1":0,
      "EE_50":0,
      "EE_60":0,
      "EE_70":0,
      "EE_MTM":0,
      "EE_MTM50":0,
      "EE_MTM60":0,
      "EE_MTM70":0,
      "Equity_Haircut":0,
      "LMV":0,
      "LMV_Haircut":0,
      "Liability":0,
      "MR":0,
      "PC":null,
      "PP":0,
      "RN":null,
      "SMV":0,
      "SellMr":0,
      "SellUnmatch":0,
      "TraderID":null,
      "UpdateFlag":null,
      "Withdrawal":0,
      "brk_call_lmv":0,
      "brk_call_smv":0,
      "brk_sell_lmv":0,
      "brk_sell_smv":0,
      "equity":0
   }
}
```

### ServerInfoMessage
event warning message from exchang server, warning Popup message dialog with OK button

|Field | Type | Description |
|:-|:-|:-|
|Info|String|  Message warning  |
|Exit|Boolean|  after click ok dialog warning if value "true" Force logout web |

```JSON5
{
   "EndMessage":false,
   "MessageID":"bfd5b4f1-0594-46a7-99f0-df33ae082533",
   "MessageType":"ServerInfoMessage",
   "Exit":true,
   "Info":"Another user logged in with the same credentials"
}
```

### MessageResponse
event return result request success or not, for response result ModifyOrderRequset and warning message normally

if Value "Result" is not empty, Popup dialog warning with message "Result" 
``` JSON5
{
   "EndMessage":false,
   "MessageID":"fbab0376-1388-46c4-b667-9bc66784aa0f",
   "MessageType":"MessageResponse",
   "Result":""
}
```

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



* Example Response Deal Equity account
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

``` JSON5

{
   "EndMessage":false,
   "MessageID":"4dc2c9d0-1db6-479e-8663-08fae3a7ef23",
   "MessageType":"OrderUpdate",
   "Account":"85000421",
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

### NewOrderCondition
event update condition order, Message data is [NewOrderCondition](https://github.com/PatiphanBM/ExchangeServerMST/wiki/Condition-Order#newordercondition) , update any info.
