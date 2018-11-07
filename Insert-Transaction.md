This category of API impact data integrity, it require carefully evaluation.

## Generate Journal Entry
Beside submit standard uid, token, module,action, you required to submit additional json parameter __data__

`http(s)://simbiz_system_url/api.php?uid=__uid__&module=__accounting__&action=__postToJE__&token=__apitoken__&data=__jsondata__`

sample __jsondata__ as below:
```json
{
  "organization_code": "DEMO_ORG",
  "branch_code": "DEMO_BRANCH",
  "country_code": "MY",
  "headerarr":{
         "date":"2018-01-01",
         "document_prepareby": "user1",
         "title": "sample JE",
         "debitamt": 100.00,
         "creditamt": 100.00,
         "hyperlink": "you link"
     },
  "linearr":  [
         {"__line1arr__"},
         {"__line2arr__"}
      ]
}
```

Result as below:
```json
{
 "status": "OK",
  "document_id": "xxxx",
  "document_no" : "JE-xxxxx"
}
```
__line1arr__ and __line2arr__ we not provide at the moment due to some changes in api, this documentation will update after it finalize. 


## Generate AR Invoice
coming soon

## Generate AP Invoice
coming soon

## Generate PV
coming soon

## Generate Cash Sales
coming soon

## Generate Official Receipt (Knock Off Invoice)
coming soon

## Generate PV (Knock Off)
coming soon