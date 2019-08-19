## Alert Page (********** Part request to "DataServer" *****************)

![design alert](https://www.missionsoftwarethailand.com/files/alert_0001.jpg)

**Requirement**
1. Click "Run Alert" sending "AlertSubscribeRequest" message to DataServer for register alert.
2. Click "Stop Alert" sending "AlertUnsubscribeRequest" message to DataServer for unregister alert.
3. Receive alert signal from "AlertSubscribeResponse" and display message to alert log + popup notify.

![example](https://www.missionsoftwarethailand.com/files/alert_0003.jpg)

4. if checked "Enable alert line", sending message to line.
5. "Line Setting" available to use same design.


### AlertSubscribeRequest Message
 Message for send trade script to running on DataServer site, So 1 message support 1 trade script. 
 * From design have script to Buy and script Sell, necessary to send "AlertSubscribeRequest" 2 message.

![flow](https://www.missionsoftwarethailand.com/files/AlertSubscribeRequest_flow2.jpg)

**Design standby alert**
![alert_d1](http://www.missionsoftwarethailand.com/files/alert_d_1.png)

**Design running alert**
![alert_d1](http://www.missionsoftwarethailand.com/files/alert_d_2.png)


|  Field | Type |Description|
|:-|:-|:-|
|  AlertName | String  |  |
|  Id | String  | unique id (*require)|
|  Name | String  | text send back with "AlertSubscribeResponse_Flow", Use to identify signal (Example : set to "Buy" for buy script and set to "Sell" for sell script) |
|  Script | String  | code trade script |
| Symbol| SymbolItem |  |
| Periodicity| int |  |
| Interval| int |  |
| BarsCount| int |  |
| CalculationType| int | default to 0 (0 = run script by tick, 1 = run by barclose)  |
| MsgType |String | Identify type of message |

**Example Send Buy Script**
```json5
{
   "Id":"XMXHPI59PWEHY8SYP5CNS8M463WKERRD",
   "AlertName":"alert1",
   "Name":"Buy",
   "Script":"CLOSE > SMA(CLOSE, 14)",
   "Symbol":{
      "DataFeed":"MST",
      "Exchange":"MST",
      "Symbol":"PTT",
      "Company":"PTT PUBLIC COMPANY LIMITED",
      "Type":1
   },
   "Periodicity":1,
   "Interval":5,
   "BarsCount":100,
   "CalculationType":0,
   "MsgType":"AlertSubscribeRequest"
}
```

### AlertUnsubscribeRequest Message
Message for unregister alert. 

![flow](https://www.missionsoftwarethailand.com/files/AlertUnsubscribeRequest_flow.jpg)

|  Field | Type |Description|
|:-|:-|:-|
|  Id | String  | id from "AlertSubscribeRequest" |
| Symbol| SymbolItem |  |
| MsgType |String | Identify type of message |

**Example**
```json5
{
   "Id":"XMXHPI59PWEHY8SYP5CNS8M463WKERRD",
   "Symbol":{
      "DataFeed":"MST",
      "Exchange":"MST",
      "Symbol":"PTT",
      "Company":"PTT PUBLIC COMPANY LIMITED",
      "Type":1
   },
   "MsgType":"AlertUnsubscribeRequest"
}
```
### AlertSubscribeResponse Message
Message signal realtime from DataServer

![flow](https://www.missionsoftwarethailand.com/files/AlertSubscribeResponse_Flow.jpg)

|  Field | Type |Description|
|:-|:-|:-|
|  AlertName | String  | AlertName from "AlertSubscribeRequest" |
|  Id | String  | id from "AlertSubscribeRequest" |
|  Error | String  | if error ,this field is not null |
| Alert| Alert| object alert info |
| MsgType |String | Identify type of message |

**Class Alert**

|  Field | Type |Description|
|:-|:-|:-|
|  Name| String  | "Name" from "AlertSubscribeRequest" |
| Symbol| SymbolItem |  |
| Timestamp| int| time signal occur (unixtimestamp) |
| Price| double| last price at signal |

**Example**
```json5
{
   "AlertName":"alert3",
   "Id":"ICLGP978UNQK3H6KNJ5DQ51TI92KL4R8",
   "Error":null,
   "Alert":{
      "Name":"Buy",
      "Symbol":{
         "DataFeed":"Simulation DataFeed",
         "Exchange":"Simulation",
         "Symbol":"AAPL",
         "Company":null,
         "Type":1         
      },
      "Timestamp":1564588413767,
      "Price":120.50
   },
   "MsgType":"AlertSubscribeResponse"
}
```

### Line Setting
![alert line setting](https://www.missionsoftwarethailand.com/files/alert_0004.jpg)
1. Popup new page direct to https://notify-bot.line.me/th/
2. test send message with token line(use rest api), URL : https://notify-api.line.me/api/notify

**Example send line message by c# code**

```c#
string msg = "System alert by https://www.missionsoftwarethailand.com \n" + "Test sending message.";
var request = (System.Net.HttpWebRequest) System.Net.WebRequest.Create("https://notify-api.line.me/api/notify");
var postData = string.Format("message={0}", "\n" + msg);
var data = System.Text.Encoding.UTF8.GetBytes(postData);
request.Method = "POST";
request.ContentType = "application/x-www-form-urlencoded";
request.ContentLength = data.Length;
request.Headers.Add("Authorization", "Bearer " + txttoken.Text);

using(var stream = request.GetRequestStream()) {
    stream.Write(data, 0, data.Length);
}

try {
    var response = (System.Net.HttpWebResponse) request.GetResponse();
    var responseString = new System.IO.StreamReader(response.GetResponseStream()).ReadToEnd();
    CMessageBox.Show("Send complete");
} catch (Exception) {
    CMessageBox.Show("Invalid Line Token");
}


```
