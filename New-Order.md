## NewOrderRequest
#### Flow Display Derivative
![derivative_UI](https://missionsoftwarethailand.com/files/flow_inf_derivative_edit2.jpg)
#### Flow Display Validity
![validity_UI](https://missionsoftwarethailand.com/files/flow_inf_varidity_edit.jpg)
#### Flow Display Equity
![equity_UI](https://missionsoftwarethailand.com/files/flow_inf_equity_edit.jpg)

**Reference Image : Interface**
![equity_UI](https://missionsoftwarethailand.com/files/ui_bar.jpg)

### Check case before send New Order
|Check Case|Warning Description |
|:-|:-|
|initial price <= 0    | Invalid initial price |
|trendline pric <= 0   | Invalid trendline price |
|limit price <= 0      | Invalid limit price |
|trigger price <= 0    | Invalid trigger price |
|cost price < 0        | Invalid cost price |
|stoploss price < 0    | Invalid stoploss price |
|Break Even value <= 0 | Invalid Break Even value |
|iTrailing Step value <= 0 | Invalid Trailing Step value |
|takeprofit price < 0  | Invalid takeprofit price |
|quantity <= 0         | Invalid quantity |
|if allow key expire date, Check value is future mor than current day|Invalid expire date |
|trendline price equal last price  | Invalid stoploss, can not set equal lastprice |
|takeprofit price equal last price | Invalid takeprofit, can not set equal lastprice |
|PIN invalid           | Invalid PIN |
|symbol invalid        | Can not trading symbol |
|Check spread quantity | Invalid spread quantity |
|Check size limit price| Invalid limit price, tick size allow at ... |
|account equity and select NVDR , if order side is buy but symbol support NVDR sell only | allow trade NVDR sell order only. |
|account equity and select NVDR but symbol not support trade NVDR | not allow trade NVDR. |