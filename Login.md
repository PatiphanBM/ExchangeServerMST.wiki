[]
***
for login to DataServer

## Message
|  Field | Type |Description|
|:-|:-|:-|
|  EndMessage | Boolean  | -|
|  MessageID | String | An unique identifier the client can generate to track the current request call |
|  MessageType |  String | A message to classify current request call / response |

## LoginRequest
|  Field | Type |Description|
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

##  UserLoginResponse
|  Field | Type |Description|
|:-|:-|:-|
| AcceptAgreement|Boolean|Accept agreement client status |
|Accounts |List<[Account](Account)> |Accounts list of client|
|ActivateUser|Boolean|Active client status|
|Authorization|String| |
|ClientName|String|Acquire client full name|
|Currencies|List<[String](#)> |Not Use|
|DemoAccount|Boolean |Demo account status |
|Executions|List<[Execution](Execution)> | |
|LockPIN|Boolean | |
|LockUser |Boolean | |
|LoginResult |[LoginResult](LoginResult)| |
|MessageError |String | |
|Orders|List<[NewOrderRequest](NewOrderRequest)>|  |
|PIN  | String | Acquire client a secret PIN |
| ResetPassword | Boolean | Reset password status |
| Symbols |List<[Symbol](Symbol)>|  |

**Example :**
```json5
{
    "EndMessage": false,
    "MessageID": "7467c154-dd1f-47bb-a50c-eb9d65ab9d53",
    "MessageType": "UserLoginResponse",
    "AcceptAgreement": true,
    "Accounts": [3],
    "ActivateUser": true,
    "Authorization": null,
    "ClientName": "MR. CHANIN TORUT",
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
**File Example :** [UserLoginResponse.txt](#)

## Account
|  Field | Type |Description|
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
