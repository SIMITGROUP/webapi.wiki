After you login the api, you can use the api token to fetch master list from simbiz. The sample nvp (name-value pair) api url as below:

http(s)://simbiz_system_url/office6/simit/simbiz/api.php?uid=__uid__&module=accounting&action=getcurrencies&token=__simittokenstring__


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