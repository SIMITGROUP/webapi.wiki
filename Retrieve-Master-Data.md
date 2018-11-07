After you login the api, you can use the api token to fetch master list from simbiz. The sample nvp (name-value pair) api url as below:

http(s)://simbiz_system_url/office6/simit/simbiz/api.php?uid=__uid__&module=__accounting__&action=__getcurrencies__&token=__apitoken__


The sample result as below:
```json
{
    "status":"OK",
    "msg":"",
    "data":
    {
	    "GBP":{"currency_code":"GBP"},
	    "MYR":{"currency_code":"MYR"},
	    "SGD":{"currency_code":"SGD"},
	    "TWD":{"currency_code":"TWD"},
	    "USD":{"currency_code":"USD"}
    }
}
```

To retrieve others info, we can substitute module and action to others parameter as below table:

|module|action|description|
|---|---|---|
|accounting|getcountries|Get list of countries|