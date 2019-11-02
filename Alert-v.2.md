[OrderType]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Login#ordertype


![Alert Tabs V.2 (update)](https://www.missionsoftwarethailand.com/files/alert3-4.png)

## SaveAlertRequest
message to save alert infomation to server.

|  Field | Type |Description|
|:-|:-|:-|
|  MagicNumber | int | uniq ID for identify alert |
| AlertName | string |  |
| Symbol| string |  |
| Periodicity | string | i.e. Minute , Hour , ... |
| Interval| int|  |
| BarsCount| int|  |
| BuyScript | string |  |
| SellScript | string |  |
| ExitLongScript | string |  |
| ExitShortScript | string |  |
| EnableOrder| bool| 1 = true(checked) , 0 = false(unchecked) |
| TradeSymbol | string |  |
| Quantity| int|  |
| OrderType   |_[OrderType][OrderType]_|Order Type|Type|
| LimitPrice| decimal |  |
| AccountTrade | string |  |
| TakeprofitPrice | decimal  |  |
| StoplossPrice | decimal |  |
| BreakEven | decimal |  |
| TrailingStep | decimal  |  |
| MsgType |String | Identify type of message |

**Example request**

```json5
{
   "MagicNumber":12345678,
   "AlertName":"Alert Name Test",
   "Symbol":"S50Z19",
   "Periodicity":"Minute",
   "Interval":300,
   "BarsCount":200,
   "BuyScript":"Close > open",
   "SellScript":"Close < open",
   "ExitLongScript":"",
   "ExitShortScript":"",
   "EnableOrder":true,
   "TradeSymbol":"S50Z19",
   "Quantity":800,
   "OrderType":1,
   "LimitPrice":1050.0,
   "AccountTrade":"85000420",
   "TakeprofitPrice":1080.0,
   "StoplossPrice":1020.0,
   "BreakEven":10.0,
   "TrailingStep":5.0,
   "MsgType":"SaveAlertRequest"
}
```

**Example response**

```json5
{
   "MagicNumber":0,
   "Error":"",
   "MsgType":"SaveAlertResponse"
}
```

## LoadAlertRequest
message to get alert infomation from server.

**Example request**

```json5
{
   "MsgType":"LoadAlertRequest"
}
```

**LoadAlertResponse**

|  Field | Type |Description|
|:-|:-|:-|
|  Error | string | if string emply = complete |
| Alerts | List of AlertInfo |  |
| Periodicity | string |  |
| MsgType |String | Identify type of message |

**Example response**
```json5
{
   "Alerts":[
      {
         "MagicNumber":12345678,
         "AlertName":"Alert Name Test",
         "Symbol":"S50Z19",
         "Periodicity":"Minute",
         "Interval":300,
         "BarsCount":200,
         "BuyScript":"Close > open",
         "SellScript":"Close < open",
         "ExitLongScript":"",
         "ExitShortScript":"",
         "EnableOrder":true,
         "TradeSymbol":"S50Z19",
         "Quantity":800,
         "OrderType":1,
         "LimitPrice":1050.00000000,
         "AccountTrade":"85000420",
         "TakeprofitPrice":1080.00000000,
         "StoplossPrice":1020.00000000,
         "BreakEven":10.00000000,
         "TrailingStep":5.00000000
      }
   ],
   "Error":"",
   "MsgType":"LoadAlertResponse"
}
```

## Delete Alert
message to delete alert infomation.

|  Field | Type |Description|
|:-|:-|:-|
|  MagicNumber | int | uniq ID for identify alert |
| MsgType |String | Identify type of message |

**Example request**

```json5
{
   "MagicNumber":12345678,
   "MsgType":"DeleteAlertRequest"
}
```

**Example response**

```json5
{
   "Error":"",
   "MsgType":"DeleteAlertResponse"
}
```



## Save Alert Tab
function for save alert tab to server


**object AlertTab**

|  Field | Type |Description|
|:-|:-|:-|
|  MagicNumber | int | uniq ID for identify alert |
|  AlertName | string |  |
| MsgType |String | Identify type of message |


**message SaveAlertTabRequest**

|  Field | Type |Description|
|:-|:-|:-|
|  Tabs | Lists of AlertTab | |
| MsgType |String | Identify type of message |

**Example request**

```json5
{
   "Tabs":[
      {
         "MagicNumber":12345678,
         "AlertName":"Alert Name Test"
      }
   ],
   "MsgType":"SaveAlertTabRequest"
}
```

**SaveAlertTabResponse**

|  Field | Type |Description|
|:-|:-|:-|
|  Error | string | if string emply = complete |
| MsgType |String | Identify type of message |


```json5
{
   "Error":"",
   "MsgType":"SaveAlertTabResponse"
}
```


## Load Alert Tab
function for load alert tab fromserver

**message LoadAlertTabRequest**

**Example request**

```json5
{
   "MsgType":"LoadAlertTabRequest"
}
```

**LoadAlertTabResponse**

|  Field | Type |Description|
|:-|:-|:-|
|  Tabs | Lists of AlertTab | |
|  Error | string | if string emply = complete |
| MsgType |String | Identify type of message |


```json5
{
   "Tabs":[
      {
         "MagicNumber":12345678,
         "AlertName":"Alert Name Test"
      }
   ],
   "Error":"",
   "MsgType":"LoadAlertTabResponse"
}
```
