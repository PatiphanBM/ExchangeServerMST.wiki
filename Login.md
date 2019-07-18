[]
***
for login to DataServer

## Message
|  field | type |Description|
|:-|:-|:-|
|  EndMessage | Boolean  | -|
|  MessageID | String | An unique identifier the client can generate to track the current request call |
|  MessageType |  String | A message to classify current request call / response |

## LoginRequest
|  field | type |Description|
|:-|:-|:-|
| Password | String | Assigns "Password" |
| UserName | String | Assigns "Username" |

**Exaple :**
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
## Account
|  field | type |Description|
|:-|:-|:-|
| AccountType | AccountType | |
| Balance | decimal | |
| CreditType | CreditType | |
| Currency | String | |
| Deals | List <[Deal](#)> | |
| DealsEquity |List < DealEquity > | |
| DealsEquityCreditBalance | List < DealEquity >|
| FullName | String | |
| Name | String | |
| Portfolio |List < Portfolio >| |
| PortfolioEquity |List < PortfolioEquity > | |
| PortfolioEquityCreditBalance |List < PortfolioEquityCreditBalance >
 | |
| PortfolioStatus |PortfolioStatus | |
| PortfolioStatusEquity |PortfolioStatusEquity |
| PortfolioStatusEquityCreditBalance | PortfolioStatusEquityCreditBalance	| |

**Exaple :**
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
