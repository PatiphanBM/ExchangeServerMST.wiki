### Requirement
1. Display portfilio and balance info follow by account selected.
2. if available volume > 0, Show close position button.
  ![close button](http://www.missionsoftwarethailand.com/files/closebtn.png)
3. update portfilio and balance info realtime.
4. update unrealize and %unrealize realtime

Portfolio for derivative account

### Portfolio
Portfolio/Position for derivative

|Field | Type | Description |
|:-|:-|:-|
|ActualAmount     | decimal|Amount(Cost)|
|ActualVolume     | decimal|Actual Vol |
|AmountSettle     | decimal| |
|AvailableVolume  | decimal|Avail Vol|
|AvgPrice         | decimal|Average(Cost)|
|AvgPriceSettle   | decimal| |
|BuyAmount	  | decimal| |
|BuyAVG           | decimal| |
|BuyCancleVolume  | decimal| |
|BuyOrdVolume     | decimal| |
|BuyVolume        | decimal| |
|DailySettlementPrice| decimal| |
|InstrumentSymbol |String|Symbol|
|InstrumentType   |int|Side (if value 31 is long, 32 is short)|
|LastSale         |decimal|Mkt Price|
|LastTradingData  |String| |
|LongActQty       |decimal| |
|Multiplier       |decimal|Use for calculate Unrealized|
|Open 1           |decimal| |
|Open 2           |decimal| |
|OpenN            |decimal| |
|PrecentUnrealize |decimal|%Unrealized|
|Prevsettlementprice|decimal| |
|ProductGroup     |String| |
|ProjectOpenPriceday|decimal| |
|ProjectOpenPriceNight|decimal| |
|RealCostAmount   |decimal| |
|Realize          |decimal|Realized|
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
|Unrealize        |decimal|Unrealized|

- Balance info get from [PortfolioStatus](https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#portfoliostatus)

**Reference Image : Portfolio**

![port_tfex](https://imgbb.me/images/2019/07/23/portTFEX.png)

### PortfolioEquity
Portfolio/Position for equity

|Field | Type | Description |
|:-|:-|:-|
|AccountNo       |String ||
|ActualVolume    |decimal|Actual Vol|
|Amount          |decimal|Amount(Cost)|
|AvaiVolume      |decimal|Avail Vol|
|AvgPrice        |decimal|Average(Cost)|
|PercentUnrealize|decimal|%Unrealized|
|RN              |String ||
|SecSymbol       |String|Symbol|
|StartPrice      |decimal|Mkt Price|
|StartVolume     |decimal||
|Stock_Type      |String ||
|Stock_Type_Chart|String ||
|TodayRealize    |decimal|Realized|
|TrusteeId       |String ||
|Unrealize       |decimal|Unrealized|

- Balance info get from [PortfolioStatusEquity](https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#portfoliostatusequity)


### PortfolioEquityCreditBalance
Portfolio/Position for equity + credit balance

|Field | Type | Description |
|:-|:-|:-|
|AccountNo|String|    |
|ActualVolume|decimal|Actual Vol|
|AMOUNT|decimal|Amount(Cost)|
|AvailVolume|decimal|Avail Vol|
|AVG_COST|decimal|    |
|AVGPRICE|decimal|Average(Cost)|
|dealFlag|String|    |
|GRADE|String|    |
|LASTSALE|decimal|    |
|MKT_VALUE|decimal|    |
|MR|decimal|    |
|PercentUnrealize|decimal|%Unrealized|
|RN|String|    |
|Secsymbol|String|Symbol|
|StartClose|decimal|    |
|STARTPRICE|decimal|Mkt Price|
|StartVolume|decimal|    |
|STOCK_TYPE|String|    |
|stock_type_char|String|    |
|TODAYMARGIN|decimal|    |
|TodayRealize|decimal|Realized|
|TrusteeID|String|    |
|Unrealize|decimal|Unrealized|
|updateFlag|String|    |

- Balance info get from [PortfolioStatusEquityCreditBalance](https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#portfoliostatusequitycreditbalance)

**Reference Image : PortfolioEquity and PortfolioEquityCreditBalance**
![port_eq](https://i.ibb.co/gWk6ygG/portEq.png)
***

#### Flow : Portfolio

![Sub_real](https://i.ibb.co/5F4g7Fv/flow-subscribe-realtime.jpg)

![Proc_real](https://missionsoftwarethailand.com/files/flow_process_realtime.jpg)

#### How to calculate Unrealized

``` 
%Unrealized = ((Mkt Price - Average) x 100) / Average 
Unrealized case Equity : Unrealized = (Mkt Price - Average) * Actual Vol
Unrealized case Derivative : Unrealized = (Mkt Price - Average) * Actual Vol * Multiplier  

Market Value case Equity : Market Value = Market Price * Actual Vol
Market Value case Derivative : Market Value = Market Price * Actual Vol * Multiplier 
```

#### How to receive Portfolio and balanceinfo realtime
exchange server will sending message response to update automatically

#### Request for refresh / update 
MessageType : "PortfolioRequest"

|Field | Type | Description |
|:-|:-|:-|
|AccountID |String ||
|Page|int|Set to 0 = get all|
|AccountType    |[AccountType](https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#accounttype)||
|CreditType       |[CreditType](https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#credittype)||

#### Response message
MessageType : "PortfolioStatusResponse"<br />
- return single field only (PortfolioStatus or PortfolioStatusEquity or PortfolioStatusEquityCreditBalance) follow by request info

|Field | Type | Description |
|:-|:-|:-|
|AccountID |String ||
|PortfolioStatus|[PortfolioStatus](https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#PortfolioStatus)||
|PortfolioStatusEquity|[PortfolioStatusEquity](https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#PortfolioStatusEquity)||
|PortfolioStatusEquityCreditBalance|[PortfolioStatusEquityCreditBalance](https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#PortfolioStatusEquityCreditBalance)||

## Detail and Example  get portfolio
[request / response](https://github.com/PatiphanBM/ExchangeServerMST/wiki/Request-Response-Exchange-Server#request-for-getrefresh-portfolio)


### Close Position Portfolio
## Derivative 
send order market to clear position
1. check and get quantity from "Avail Volume"
2. create order type market
- Side  -->  if Portfolio Long , Side is "CloseShort" .  if Portfolio Short, Side is "CloseLong" 
- OrderType --> Market
- LimitPrice --> 0
- TimeInForce --> DAY
- Quantity --> get quantity from "Avail Volume"
- ExpirationDate --> UNIX timestamp start (0)
- Time --> UTC timestamp now

**Example send close position (CloseLong) to clear position Short from image below**
![close_pos1](https://www.missionsoftwarethailand.com/files/close_pos_1.jpg)

```JSON5
{
   "EndMessage":false,
   "MessageID":"c55ef2bc-2e35-4ea8-820e-9d2ca2042d0f",
   "MessageType":"NewOrderRequest",
   "Account":"85000420",
   "BreakEven":0,
   "ExpirationDate":"\/Date(0)\/",
   "ID":"90bb1870-ab7f-478d-b277-d1a3aec11a1f",
   "IceBerg":0,
   "LimitPrice":0,
   "MagicNumber":0,
   "OrderIDFreewill":null,
   "OrderSystemType":0,
   "OrderType":0,
   "Quantity":1,
   "SessSubID":null,
   "Side":4,
   "StopCondition":null,
   "StopPrice":0,
   "StopSymbol":null,
   "StoplossPrice":0,
   "Symbol":{
      "Currency":"THB",
      "Exchange":"DERIVATIVE",
      "Name":"S50U19"
   },
   "TakeprofitPrice":0,
   "Time":"\/Date(1566135821633+0700)\/",
   "TimeInForce":0,
   "TrailingStep":0,
   "TrustID":""
}

```

## Equity 
send order sell market to clear position 
1. check and get quantity from "Avail Volume"
2. create order type market
- Side  -->  Sell
- OrderType --> Market
- LimitPrice --> 0
- TimeInForce --> DAY
- Quantity --> get quantity from "Avail Volume"
- ExpirationDate --> UNIX timestamp start (0)
- Time --> UTC timestamp now

![close_pos1](https://www.missionsoftwarethailand.com/files/close_pos_2.jpg)

**Example send sell order type market**

```JSON5
{
   "EndMessage":false,
   "MessageID":"a1f257fb-c721-480b-919c-aa49c8ceb394",
   "MessageType":"NewOrderRequest",
   "Account":"85000420",
   "BreakEven":0,
   "ExpirationDate":"\/Date(0)\/",
   "ID":"db361e18-71a9-4c70-8f23-bc6c523363b8",
   "IceBerg":0,
   "LimitPrice":0,
   "MagicNumber":0,
   "OrderIDFreewill":null,
   "OrderSystemType":0,
   "OrderType":0,
   "Quantity":100,
   "SessSubID":"",
   "Side":3,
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
   "Time":"\/Date(1566136458901+0700)\/",
   "TimeInForce":0,
   "TrailingStep":0,
   "TrustID":""
}
```