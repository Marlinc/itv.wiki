# mds.stb.itvonline.nl API reference

* IP address: 213.75.116.131

## Search

```
http://mds.stb.itvonline.nl/HESMetadataServer/CoDServlet?searchScope=title,actors,directors,longDescription&value=Dwdd&operation=CONTAINS&howMany=8&startIndex=0&sort=byDateTimeReverse&subtypesVOD=TVoY&unlockedPackages=406,1387,967,766,1689,2427,2007,986,1607,307,506,306,105,666,847,846,1462,1767,946,527,526,1987,1006,146,1111,125,1455,3,1,706&hdcapable=true&filterByRP=true
```

### Parameters
* `searchScope`: Scope to search in. Available scopes: `title`, `actors`, `directors` and `longDescription`
* `value`: Text to search on
* `operation`: Unknown?
* `howMany`: Maximum number of results?
* `startIndex`: Offset to start from?
* `sort`: Options for sorting results
* `subtypesVOD`: Unknown?
* `unlockedPackages`: Possibly subscribed packages?
* `hdcapable`: Whether the STB is HD capable?
* `filterByRP`: Unknown?