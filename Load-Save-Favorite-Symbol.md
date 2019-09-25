[FavoriteSymbol]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Load-Save-Favorite-Symbol#favoritesymbol
[FavoriteSymbolItem]: https://github.com/PatiphanBM/ExchangeServerMST/wiki/Load-Save-Favorite-Symbol#favoritesymbolitem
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
|List	|List<_[FavoriteSymbol][FavoriteSymbol]_>||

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
|Username|String	||

**Example : SaveFavoriteSymbolsRequest**
```json5
{
 "Username":"Admin",
 "Lists":[
  {
   "Name":"FAV 1",
   "Symbols":[
    {
     "Symbol":"PTT",
     "Type":0
    },
    {
     "Symbol":"SCB",
     "Type":0
    },
    {
     "Symbol":"EA",
     "Type":0
    }
 ]},
  {
   "Name":"FAV 2_Test",
   "Symbols":[
    {
     "Symbol":"BBL",
     "Type":0
    },
    {
     "Symbol":"SCB",
     "Type":0
    },
    {
     "Symbol":"THAI",
     "Type":0
    },
    {
     "Symbol":"BANPU",
     "Type":0
    },
    {
     "Symbol":"S50U19",
     "Type":0
    }
 ]}],
 "MsgType":"SaveFavoriteSymbolsRequest"
}
```

### SaveFavoriteSymbolsResponse
|Field | Type | Description |
|:-|:-|:-|
|Complete|boolean	||
|Error	|String	||

**Example : SaveFavoriteSymbolsResponse**
```json5
{
 "Error":"",
 "Complete":true,
 "MsgType":"SaveFavoriteSymbolsResponse"
}
```

### FavoriteSymbol
|Properties | Type | Description |
|:-|:-|:-|
|Name	|String	||
|Symbols	|List<_[FavoriteSymbolItem][FavoriteSymbolItem]_>	||

### FavoriteSymbolItem
|Properties | Type | Description |
|:-|:-|:-|
|Symbol	|String	||
|Type	|Instrument	||