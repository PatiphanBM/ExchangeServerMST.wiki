## Alert Page

![design alert](https://www.missionsoftwarethailand.com/files/alert_0001.jpg)

**Requirement**
1. Click "Run Alert" sending "AlertSubscribeRequest" message to DataServer for register alert.
2. Click "Stop Alert" sending "AlertUnsubscribeRequest" message to DataServer for unregister alert.
3. Receive alert signal from "AlertSubscribeResponse" and display message to alert log + popup notify.

![example](https://www.missionsoftwarethailand.com/files/alert_0002.jpg)

4. if checked "Enable alert line", sending message to line.
5. "Line Setting" available to use same design.


### AlertSubscribeRequest Message
 Message for send trade script to running on DataServer site, So 1 message support 1 trade script. 
 * From design have script to Buy and script Sell, necessary to send "AlertSubscribeRequest" 2 message.
![flow](https://www.missionsoftwarethailand.com/files/AlertSubscribeRequest_flow.jpg)

|  Field | Type |Description|
|:-|:-|:-|
|  Id | String  | -|
|  Id | String  | -|
|  Id | String  | -|
|  MessageID | String | An unique identifier the client can generate to track the current request call |
|  MessageType |String | Identify type of message |

### Example

