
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
**File Example :**[ UserLoginResponse.txt](http://www.missionsoftwarethailand.com/documents/msg/UserLoginResponse.txt)