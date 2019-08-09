[Account]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#account
[Execution]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#execution
[LoginResult]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#loginresult
[NewOrderRequest]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#neworderrequest
[Symbol]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#symbol


[AccountType]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#accounttype 
[CreditType]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#credittype
[Deal]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#deal
[DealEquity]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#dealequity 
[Portfolio]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#portfolio 
[PortfolioEquity]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#portfolioequity 
[PortfolioEquityCreditBalance]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#portfolioequitycreditbalance 
[PortfolioStatus]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#portfoliostatus 
[PortfolioStatusEquity]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#portfoliostatusequity 
[PortfolioStatusEquityCreditBalance]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#portfoliostatusequitycreditbalance

[Status]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#status 

[OrderSystemType]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#ordersystemtype
[OrderType]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#ordertype
[Side]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#side
[TimeInForce]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#timeinforce

***
For login to Exchange Server

![login_diagram](https://imgbb.me/images/2019/07/19/Start_Programe.jpg)

## Message
Description : Header message for any request message/response message

|  Field | Type |Description|
|:-|:-|:-|
|  EndMessage | Boolean  | -|
|  MessageID | String | An unique identifier the client can generate to track the current request call |
|  MessageType |String | Identify type of message |

## LoginRequest


|  Field | Type |Description|
|:-|:-|:-|
| Password | String | Assigns "Password" |
| UserName | String | Assigns "Username" |

**Example : LoginRequest**
```json5
{
    "EndMessage": false,
    "MessageID": "7467c154-dd1f-47bb-a50c-eb9d65ab9d53",
    "MessageType": "LoginRequest",
    "Password": "xxxxxxx",
    "UserName": "8500042"
}
```
**File Example :** [LoginRequest.txt](http://www.missionsoftwarethailand.com/documents/msg/loginrequest.txt)

##  UserLoginResponse


|  Field | Type |Description|
|:-|:-|:-|
| AcceptAgreement|Boolean|Accept agreement client status |
|Accounts |List<_[Account][Account]_> |Accounts list of client|
|ActivateUser|Boolean|Active client status|
|ClientName|String|Acquire client full name|
|Currencies| List<_String_> |Not Use|
|DemoAccount|Boolean |Demo account status |
|Executions|List<_[Execution][Execution]_> | |
|LockPIN|Boolean | If true, Client can't place order|
|LoginResult |_[LoginResult][LoginResult]_| |
|MessageError |String | |
|Orders|List<_[NewOrderRequest][NewOrderRequest]_>|  |
|PIN  | String | Acquire client a secret PIN |
| ResetPassword | Boolean | Reset password status |
| Symbols |List<_[Symbol][Symbol]_>| List of symbol trade |

**Example : UserLoginResponse**
```json5
{
    "EndMessage": false,
    "MessageID": "7467c154-dd1f-47bb-a50c-eb9d65ab9d53",
    "MessageType": "UserLoginResponse",
    "AcceptAgreement": true,
    "Accounts": [3],
    "ActivateUser": true,
    "Authorization": null,
    "ClientName": "MR. X",
    "Currencies": [0],
    "DemoAccount": false,
    "Executions": [0],
    "LockPIN": false,
    "LockUser": false,
    "LoginResult": 0,
    "MessageError": null,
    "Orders": [0],
    "PIN": "111111",
    "ResetPassword": false,
    "Symbols": [3336]
}
```
**File Example :** [UserLoginResponse.txt](http://www.missionsoftwarethailand.com/documents/msg/UserLoginResponse.txt)

**JSON Viewer Online :** [UserLoginResponse](https://codebeautify.org/online-json-editor/cb61a7cc)

## Account
|  Field | Type |Description|
|:-|:-|:-|
| AccountType | _[AccountType][AccountType]_ |Identify for support market trade |
| Balance | decimal |Not use |
| CreditType | _[CreditType][CreditType]_ |Type of balance |
| Currency | String | Not use|
| Deals | List <_[Deal][Deal]_> | Report trade summary for Account derivative|
| DealsEquity |List <_[DealEquity][DealEquity]_> |Report trade summary for Account equity |
| DealsEquityCreditBalance | List <_[DealEquity][DealEquity]_>|Report trade summary for Account equity + credit balance|
| FullName | String | Description account type|
| Name | String | Account number|
| Portfolio |List <_[Portfolio][Portfolio]_>| Portfolio/Position for derivative|
| PortfolioEquity |List <_[PortfolioEquity][PortfolioEquity]_> | Portfolio/Position for equity|
| PortfolioEquityCreditBalance |List <_[PortfolioEquityCreditBalance][PortfolioEquityCreditBalance]_>|Portfolio/Position for equity + credit balance|
| PortfolioStatus |_[PortfolioStatus][PortfolioStatus]_ |Balance info for derivative |
| PortfolioStatusEquity |_[PortfolioStatusEquity][PortfolioStatusEquity]_ |Balance info for equity|
| PortfolioStatusEquityCreditBalance | _[PortfolioStatusEquityCreditBalance][PortfolioStatusEquityCreditBalance]_|Balance info for equity + credit balance |

**Example : Account Response**
```json5
{
 "Accounts": [
    {
      "EndMessage": false,
      "MessageID": "d550d84c-d8f4-4fb9-beca-3f786c518856",
      "MessageType": "Account",
      "AccountType": 0,
      "Balance": 0,
      "CreditType": 1,
      "Currency": "THB",
      "Deals": [0],
      "DealsEquity": null,
      "DealsEquityCreditBalance": null,
      "FullName": "Derivative",
      "Name": "85000420",
      "Portfolio": [0],
      "PortfolioEquity": null,
      "PortfolioEquityCreditBalance": null,
      "PortfolioStatus": {40},
      "PortfolioStatusEquity": null,
      "PortfolioStatusEquityCreditBalance": null
    }]
}
```
![get_Acc_info](https://imgbb.me/images/2019/07/19/Account-Diagram-1.jpg)

### AccountType
Identify for support market trade

| Enum| Value|Description |
|:- |:- |:-|
| Derivative|0 | |
|EquityCash|1 | |
|EquityCashBalance|2 | |
|EquityCreditBalance| 3| |

### CreditType
Type of balance

| Enum| Value|Description |
|:- |:- |:-|
| None | 0 |  |
| Premium | 1 |  |
| CreditBalance | 2 |  |

### Deal
Report trade summary for Account derivative

|Field | Type | Description |
|:-|:-|:-|
|AvgPrice| decimal| |
|CommByDeal| decimal| FeeComm |
|CommVatByDeal| decimal| Amount(Bath)|
|InstruSymbol| String| Symbol |
|MatchPrice| decimal| MatchPrice |
|MathQty| decimal| Volume |
|OpenCloseFlag| String| |
|OrderNo| decimal| |
|Side| String| Side |
|VatBydeal| decimal| VAT |

### DealEquity
Report trade summary for Account equity

|Field | Type | Description |
|:-|:-|:-|
|confirmno| String| |
|dealdate| String| |
|dealprice| decimal| MatchPrice |
|dealtime| String| |
|dealvolume| decimal| Volume |
|orderno| String| |
|RN| String| |
|SecSymbol| String| |
|sumclearingfee| decimal| |
|sumcomm| decimal| Fee |
|sumtradingfee| decimal| |
|sumvat| decimal| VAT |

### Portfolio
Portfolio/Position for derivative

|Field | Type | Description |
|:-|:-|:-|
|ActualAmount     | decimal| |
|ActualVolume     | decimal| |
|AmountSettle     | decimal| |
|AvailableVolume  | decimal| |
|AvgPrice         | decimal| |
|AvgPriceSettle   | decimal| |
|BuyAmount		  | decimal| |
|BuyAVG           | decimal| |
|BuyCancleVolume  | decimal| |
|BuyOrdVolume     | decimal| |
|BuyVolume        | decimal| |
|DailySettlementPrice| decimal| |
|InstrumentSymbol |String| |
|InstrumentType   |int| |
|LastSale         |decimal| |
|LastTradingData  |String| |
|LongActQty       |decimal| |
|Multiplier       |decimal| |
|Open 1           |decimal| |
|Open 2           |decimal| |
|OpenN            |decimal| |
|PrecentUnrealize |decimal| |
|Prevsettlementprice|decimal| |
|ProductGroup     |String| |
|ProjectOpenPriceday|decimal| |
|ProjectOpenPriceNight|decimal| |
|RealCostAmount   |decimal| |
|Realize          |decimal| |
|RealizeSettle    |decimal| |
|RN               |decimal| |
|SellAmount       |decimal| |
|SellAvg          |decimal| |
|SellCancle       |decimal| |
|SellOrdVolume    |decimal| |
|ShortActQty      |decimal| |
|StartAmount      |decimal| |
|StartPosition    |decimal| |
|StartPrice       |decimal| |
|UnmatchVolume    |decimal| |
|Unrealize        |decimal| |

### PortfolioEquity
Portfolio/Position for equity

|Field | Type | Description |
|:-|:-|:-|
|AccountNo|String|    |
|ActualVolume|decimal|    |
|Amount|decimal| |
|AvaiVolume|decimal|    |
|AvgPrice|decimal| |
|PercentUnrealize|decimal|    |
|RN|String|    |
|SecSymbol|String|    |
|StartPrice|decimal|    |
|StartVolume|decimal|    |
|Stock_Type|String|    |
|Stock_Type_Chart|String|    |
|TodayRealize|decimal|    |
|TrusteeId|String|    |
|Unrealize|decimal|    |

### PortfolioEquityCreditBalance
Portfolio/Position for equity + credit balance

|Field | Type | Description |
|:-|:-|:-|
|AccountNo|String|    |
|ActualVolume|decimal|    |
|AMOUNT|decimal|    |
|AvailVolume|decimal|    |
|AVG_COST|decimal|    |
|AVGPRICE|decimal|    |
|dealFlag|String|    |
|GRADE|String|    |
|LASTSALE|decimal|    |
|MKT_VALUE|decimal|    |
|MR|decimal|    |
|PercentUnrealize|decimal|    |
|RN|String|    |
|Secsymbol|String|    |
|StartClose|decimal|    |
|STARTPRICE|decimal|    |
|StartVolume|decimal|    |
|STOCK_TYPE|String|    |
|stock_type_char|String|    |
|TODAYMARGIN|decimal|    |
|TodayRealize|decimal|    |
|TrusteeID|String|    |
|Unrealize|decimal|    |
|updateFlag|String|    |

### PortfolioStatus
Balance info for derivative

|Field | Type | Description |
|:-|:-|:-|
|CallForce    |decimal  |Call Force|
|CallForceFlag|String|  |
|CallMargin   |decimal  |Call Margin|
|CallMarginMethod|String||
|CashBalance  |decimal  |Cash Balance|
|Collateral   |decimal  |Collateral|
|CommVat      |decimal  ||
|Confirmedcomm|decimal  |Comm+Vat|
|CreditAvai   |decimal  |Credit Availble, Line|
|CreditLimit  |decimal  |Credit Limit|
|CurEE        |decimal  |Excess Equity, EE|
|CurEquity    |decimal  |Equity|
|CurFM        |decimal  |FM|
|CurIM        |decimal  |IM|
|CurMM        |decimal  |MM|
|CurMTM       |decimal  |MTM|
|CurSuperFM   |decimal  ||
|CurSuperIM   |decimal  ||
|CurSuperMM   |decimal  ||
|Custid       |String   ||
|Deposit      |decimal  ||
|FC_Collateral|decimal  ||
|InitCashBalance|decimal|Initial Cash Balance|
|MTMFlag      |decimal  ||
|MarginCalculation|String||
|MinimumCash  |decimal  |Minimum Cash|
|MTMFlag      |String   ||
|NonCashCollateral|decimal|Non-Cash|
|PendingComm  |decimal  ||
|PreEE        |decimal  ||
|PreEquity    |decimal  ||
|PreFM        |decimal  ||
|PreIM        |decimal  ||
|PreMM        |decimal  ||
|PreMTM       |decimal  ||
|PreSuperFM   |decimal  ||
|PreSuperIM   |decimal  ||
|PreSuperMM   |decimal  ||
|Premium      |decimal  |Premium|
|ProfitLoss   |decimal  |Profit/Loss|
|Withdrawal   |decimal  ||

**Example : PortfolioStatus**

Derivative
![derivative_exaple](https://i.ibb.co/mSFDMh9/De.png)

PortfolioStatus Response

```json5
{
	"PortfolioStatus": {
        "CalMarginMethod": "N",
        "CallForce": 0,
        "CallForceFlag": "",
        "CallMargin": 0,
        "CashBalance": 18035.89,
        "Collateral": 0,
        "CommVat": 0,
        "Confirmedcomm": 0,
        "CreditAvai": 100000,
        "CreditLimit": 100000,
        "CurEE": 18035.89,
        "CurEquity": 18035.89,
        "CurFM": 0,
        "CurIM": 0,
        "CurMM": 0,
        "CurMTM": 0,
        "CurSuperFM": 0,
        "CurSuperIM": 0,
        "CurSuperMM": 0,
        "Custid": "85000420",
        "Deposit": 0,
        "FC_Collateral": 0,
        "InitCashBalance": 18035.89,
        "MTMFlag": "Y",
        "MarginCalculation": "FSM",
        "MinimumCash": 0,
        "NonCashCollateral": 0,
        "PendingComm": 0,
        "PreEE": 18035.89,
        "PreEquity": 18035.89,
        "PreFM": 0,
        "PreIM": 0,
        "PreMM": 0,
        "PreMTM": 0,
        "PreSuperFM": 0,
        "PreSuperIM": 0,
        "PreSuperMM": 0,
        "Premium": 0,
        "ProfitLoss": 0,
        "Withdrawal": 0
      }
}
```
### PortfolioStatusEquity
Balance info for equity

|Field | Type | Description |
|:-|:-|:-|
|AccountNo  |String| |
|AP|decimal | |
|AP_Trade   |decimal| |
|AR         |decimal| |
|AR_Trade   |decimal| |
|BuyCredit  |decimal|Line|
|CashBalance|decimal|Cash|
|Credit_Type|String | |
|CreditLimit|decimal|Credit|
|RN         |String | |
|TotalBuy_match|decimal| |
|TotalBuy_unmatch|decimal| |
|TraderId   |String| |

**Example : PortfolioStatusEquity**

EquityCash
![EquityCash_exaple](https://i.ibb.co/vcfLW4k/EqCa.png)
EquityCashBalance
![EquityCashBalance_exaple](https://i.ibb.co/4MTT2jz/EqCaBa.png)

### PortfolioStatusEquityCreditBalance
Balance info for equity + credit balance

|Field | Type | Description |
|:-|:-|:-|
|Action      |String ||
|AP          |decimal||
|AP_T1       |decimal||
|AP_T2       |decimal||
|AR          |decimal||
|AR_T1       |decimal||
|AR_T2       |decimal||
|Asset       |decimal|Assets|
|BMV         |decimal|BMV|
|BorrowMR    |decimal||
|brk_call_lmv|decimal||
|brk_call_smv|decimal||
|brk_sell_lmv|decimal||
|brk_sell_smv|decimal||
|BuyCredit   |decimal|Line|
|BuyMr       |decimal|BUY MR|
|BuyUnmatch  |decimal||
|Call_Force  |decimal||
|Call_Margin |decimal|Call Margin|
|CashBalance |decimal|Cash Balance, Cash|
|Collat      |decimal|Collateral|
|CreditLimit |decimal|Credit Limit, Credit|
|CUST_ID     |String ||
|Debt        |decimal|Debt|
|DelFlag     |String ||
|EE          |decimal|EE|
|EE_1        |decimal||
|EE_50       |decimal||
|EE_60       |decimal||
|EE_70       |decimal||
|EE_MTM      |decimal||
|EE_MTM50    |decimal||
|EE_MTM60    |decimal||
|EE_MTM70    |decimal||
|equity      |decimal|Equity|
|Equity_Haircut|decimal||
|Liability   |decimal|Liabilities|
|LMV         |decimal|LMV|
|LMV_Haircut |decimal|LMV-Haircut, |
|MR          |decimal|MR|
|PC          |String ||
|PP          |decimal|PP|
|RN          |String ||
|SellMr      |decimal|SELL MR|
|SellUnmatch |decimal||
|SMV         |decimal|SMV|
|TraderID    |String ||
|UpdateFlag  |String ||
|Withdrawal  |decimal||

**Example : PortfolioStatusEquityCreditBalance**

EquityCreditBalance
![EquityCreditBalance_exaple](https://i.ibb.co/hXvGYdV/EqCrBa.png)

## Currency (Not Use)
|Field | Type | Description |
|:-|:-|:-|
|Multiplier|decimal||
|Name|String||

## LoginResult
|Enum | Value | Description |
|:-|:-|:-|
|OK|0|Login complete|
|InvalidCredentials|1|Invalid user name or password|
|AlreadyLogged|2|User logged from another location, please try later|
|InternalError|3|Internal error in service, please try to login later|
|LockUser|4|User is locked, please contact support|
|UnactivateUser|5|User is not activated, please contact support|
|Unaffective|6|User is not affected, please contact support|

## NewOrderRequest
|Field | Type | Description |
|:-|:-|:-|
|ID|String|Uniq order ID|
|Account|String||
|BreakEven|decimal||
|ExpirationDate|DateTime||
|IceBerg|long||
|LimitPrice|decimal||
|MagicNumber|decimal||
|OrderIDFreewill|String|OrderNo|
|OrderSystemType|_[OrderSystemType][OrderSystemType]_||
|OrderType|_[OrderType][OrderType]_||
|Quantity|long||
|SessSubID|String||
|Side|_[Side][Side]_| Side|
|StopCondition|String||
|StoplossPrice|decimal||
|StopPrice|decimal||
|StopSymbol|String||
|Symbol|_[Symbol][Symbol]_||
|TakeProfitPrice|decimal||
|Time|DateTime| Time |
|TimeInForce|_[TimeInForce][TimeInForce]_||
|TrailingStep|decimal||
|TrustID|String||

## Execution
|Field | Type | Description |
|:-|:-|:-|
|AverrageFillPrice|decimal||
|CancelledQuantity|long||
|FilledQuantity|long|Filled quantity|
|LastOderID|String||
|LastPrice|decimal||
|LastQuantity|long||
|LeaveQuantity|long||
|Message|String| Text |
|OderID|String||
|Status|_[Status][Status]_|Status|
|Time|DateTime||
|TrustID|String||

### OrderSystemType
|Enum | Value | Description |
|:-|:-|:-|
|InternetTrade|0||
|ProgramTrade|1||

### OrderType
|Enum | Value | Description |
|:-|:-|:-|
|Market|0||
|Stop|1||
|Limit|2||
|StopLimit|3||
|MKT|4||
|MTL|5||
|ATO|6||
|ATC|7||

### Side
|Enum | Value | Description |
|:-|:-|:-|
|Buy|0||
|Sell|1||
|Long|2||
|Short|3||
|CloseLong|4||
|CloseShot|5||

### TimeInForce
|Enum | Value | Description |
|:-|:-|:-|
|DAY|0||
|GTC|1||
|GTD|2||
|FOK|3||
|AON|4 ||
|IOC|5||
|AUT|6||
|TIME|7||
|SESS|8||
|MP|9||
|ATO|10||
|ATC|11||
|NONE|12||

### Status
|Enum | Value | Description |
|:-|:-|:-|
|Opened|0||
|Activated|1||
|PartialFilled|2||
|Filled|3||
|Done|4||
|Rejected|5||
|Cancelled|6||
|Expiried|7||
|PendingCancelled|8||
|None|9||
|PendingReplace|10||

### Symbol
|Field | Type | Description |
|:-|:-|:-|
|Currency|String||
|Exchange|String||
|Name|String||

**Example : Symbol Response**
```json5
{
	"Symbols": [
    {
      "Currency": "THB",
      "Exchange": "EQUITY",
      "Name": "PTT"
    },
    {
      "Currency": "THB",
      "Exchange": "DERIVATIVE",
      "Name": "S50U19"
    },
    {
      "Currency": "THB",
      "Exchange": "EQUITY",
      "Name": "AOT-F"
    }]
}
```