### LoadFavoriteSymbolsRequest
|Field | Type | Description |
|:-|:-|:-|
|Username	|String	||

**Example : LoadFavoriteSymbolsRequest**
```json5
{
  "Username":"Admin",
  "MsgType":"LoadFavoriteSymbolsRequest"
}
```

### LoadFavoriteSymbolsResponse
|Field | Type | Description |
|:-|:-|:-|
|List	|List<_FavoriteSymbol_>	||

**Example : LoadFavoriteSymbolsResponse**
```json5
{
 "Lists":[
   {
     "Name":"FAV 1",
     "Symbols":[
       {
         "Symbol":"PTT",
         "Type":1
       },
       {
         "Symbol":"SCB",
         "Type":1
       },
       {
         "Symbol":"EA",
         "Type":1
       }
  ]},
   {
    "Name":"FAV 2_Test",
    "Symbols":[
      {
        "Symbol":"BBL",
        "Type":1
      },
      {
        "Symbol":"SCB",
        "Type":1
      },
      {
        "Symbol":"THAI",
        "Type":1
      },
      {
        "Symbol":"BANPU",
        "Type":1
      },
      {
        "Symbol":"S50U19",
        "Type":4
      }
   ]}
 ],
"MsgType":"LoadFavoriteSymbolsResponse"}
```

### SaveFavoriteSymbolsRequest
|Field | Type | Description |
|:-|:-|:-|
|Username	|String	||

### SaveFavoriteSymbolsResponse
|Field | Type | Description |
|:-|:-|:-|
|Complete	|boolean	||
|Error	|String	||

### FavoriteSymbol
|Properties | Type | Description |
|:-|:-|:-|
|Name	|String	||
|Symbols	|List<_FavoriteSymbolItem_>	||

### FavoriteSymbolItem
|Properties | Type | Description |
|:-|:-|:-|
|Symbol	|String	||
|Type	|Instrument	||