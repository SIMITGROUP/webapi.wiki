Using CURL in terminal console to insert the Debtor Credit Note data.(* If there is no data in the data column, user may direct remove the column from the insert data array.)

```
curl --header "Content-Type: application/x-www-form-urlencoded" \
--request POST \
--data '
{
    "action": "createDebtorCreditNote",
    "module": "sales",
    "token": "simit_5d6ce44404688-30487",
    "uid": "admin",
    "org": "INTEC",
    "branch": "HQ",
    "data": {
        "headerarr": {
            "document_no": "API-ARCN-00001",
            "document_refno": "API_DOC_TEST",
            "document_date": "2019-09-02",
            "document_status": "D",
            "document_prepareby": "admin",
            "document_desc": "TEST DESCRIPTION",
            "document_note": "TEST NOTE",
            "document_reason": "TEST REASON",
            "document_glmemo": "TEST GLMEMO",
            "accounts_code": "11-1000",
            "bpartner_no": "1711171137",
            "bpartner_name": "",
            "billcontacts_name": "",
            "billcontacts_hp": "",
            "billaddress_street1": "",
            "billaddress_street2": "",
            "billaddress_street3": "",
            "billaddress_street4": "",
            "billaddress_postcode": "",
            "billaddress_city": "",
            "billaddress_area": "",
            "billaddress_country": "",
            "shipaddress_street1": "",
            "shipaddress_street2": "",
            "shipaddress_street3": "",
            "shipaddress_street4": "",
            "shipaddress_postcode": "",
            "shipaddress_city": "",
            "shipaddress_area": "",
            "shipaddress_country": "",
            "shippinginfo": "",
            "shipcontacts_name": "",
            "shipcontacts_hp": "",
            "totalamt": "478",
            "totalamt_local": "",
            "totaltaxamt": "",
            "totaltaxamt_local": "",
            "totalnetamt": "478",
            "totalnetamt_local": "",
            "salesagent_name": "",
            "terms_name": "",
            "terms_day": "",
            "currency_code": "MYR",
            "currency_rate": "1",
            "document_trackdate": "0000-00-00",
            "document_tracktype": "",
            "document_trackremark": "",
            "document_trackupdated": "0000-00-00 00:00:00",
            "document_trackupdatedby": "",
            "track1_code": "",
            "track2_code": "",
            "track3_code": "",
            "track4_code": "",
            "track5_code": "",
            "isprinted": "0",
            "isop": "0",
            "isimport": "0",
            "filling_date": "2019-08-06",
            "filingdatelastchangebyuser": "admin",
            "created": "2019-08-06 12:04:36",
            "createdby": "admin",
            "updated": "2019-08-06 12:04:36",
            "updatedby": "admin",
            "organization_code": "INTEC",
            "branch_code": "HQ",
            "rounding_amount": "0.00"
        },
        "linearr": [
            {
                "documentline_seq": "10",
                "documentline_desc": "",
                "documentline_promisedate": "0000-00-00",
                "item_code": "",
                "item_name": "TEST ITEM 1",
                "quantity": "1",
                "basequantity": "1",
                "uom_code": "",
                "baseuom_code": "",
                "unitprice": "239",
                "unitprice_local": "239",
                "discount": "",
                "discount_amt": "",
                "amount_sub": "239",
                "amount_sub_local": "239",
                "amount_tax": "",
                "amount_tax_local": "",
                "amount_netttotal": "239",
                "amount_netttotal_local": "239",
                "accounts_code": "11-1000",
                "isinclusive": "0",
                "tax_name": "",
                "tax_rate": "",
                "taxaccounts_id": "",
                "msic_code": "",
                "serialno": "",
                "batchno": "",
                "lotno": "",
                "track1_code": "",
                "track2_code": "",
                "track3_code": "",
                "track4_code": "",
                "track5_code": "",
                "customfield1": "",
                "customfield2": "",
                "customfield3": "",
                "created": "2019-08-06 12:04:36",
                "createdby": "admin",
                "updated": "2019-08-06 12:04:36",
                "updatedby": "admin",
                "isprint": "0",
                "isremark": "0",
                "linedocument_no": "",
                "inventorydebitacc_id": "",
                "inventorycreditacc_id": "",
                "syscalgstamt": "",
                "taxupdatedby": "",
                "inventorycost": "",
                "othercost": "",
                "hscode_code": ""
            },
            {
                "documentline_seq": "10",
                "documentline_desc": "",
                "documentline_promisedate": "0000-00-00",
                "item_code": "",
                "item_name": "TEST ITEM 1",
                "quantity": "1",
                "basequantity": "1",
                "uom_code": "",
                "baseuom_code": "",
                "unitprice": "239",
                "unitprice_local": "239",
                "discount": "",
                "discount_amt": "",
                "amount_sub": "239",
                "amount_sub_local": "239",
                "amount_tax": "",
                "amount_tax_local": "",
                "amount_netttotal": "239",
                "amount_netttotal_local": "239",
                "accounts_code": "11-1000",
                "isinclusive": "0",
                "tax_name": "",
                "tax_rate": "",
                "taxaccounts_id": "",
                "msic_code": "",
                "serialno": "",
                "batchno": "",
                "lotno": "",
                "track1_code": "",
                "track2_code": "",
                "track3_code": "",
                "track4_code": "",
                "track5_code": "",
                "customfield1": "",
                "customfield2": "",
                "customfield3": "",
                "created": "2019-08-06 12:04:36",
                "createdby": "admin",
                "updated": "2019-08-06 12:04:36",
                "updatedby": "admin",
                "isprint": "0",
                "isremark": "0",
                "linedocument_no": "",
                "inventorydebitacc_id": "",
                "inventorycreditacc_id": "",
                "syscalgstamt": "",
                "taxupdatedby": "",
                "inventorycost": "",
                "othercost": "",
                "hscode_code": ""
            }
        ]
    }
}
' \
https://simbiz_system_url/simbiz/api.php
```

The available field for insert Debtor Credit Note Data

Debtor Credit Note Header Data 
| No | Field Name                 | Data Type (Size)   | Required | Description                                               |
|----|----------------------------|--------------------|----------|-----------------------------------------------------------|
|  1 | document_no                | varchar(255)       | Y        | Debtor Credit Note document number                        |
|  2 | document_refno             | varchar(255)       |          | Debtor Credit Note reference number                       |
|  3 | document_date              | date               |          | Debtor Credit Note document date                          |
|  4 | document_status            | varchar(30)        |          | Debtor Credit Note document status                        |
|  5 | document_prepareby         | varchar(50)        |          | Preparer of the document                                  |
|  6 | document_desc              | text               |          | Debtor Credit Note description                            |
|  7 | document_note              | text               |          | Debtor Credit Note document note                          |
|  8 | document_reason            | varchar(255)       |          | Debtor Credit Note Void reason                            |
|  9 | document_glmemo            | varchar(255)       |          | Debtor Credit Note document GL memo                       |
| 10 | accounts_code              | varchar(50)        | Y        | Debtor Credit Note Account Code                           |
| 11 | bpartner_no                | varchar(50)        |          | Debtor Credit Note business partner number                |
| 12 | bpartner_name              | varchar(255)       |          | Debtor Credit Note business partner name                  |
| 13 | billcontacts_name          | varchar(255)       |          | Debtor Credit Note Bill Contact Name                      |
| 14 | billcontacts_hp            | varchar(255)       |          | Debtor Credit Note bill contact handphone number          |
| 15 | billaddress_street1        | varchar(255)       |          | Debtor Credit Note bill address street 1                  |
| 16 | billaddress_street2        | varchar(255)       |          | Debtor Credit Note bill address street 2                  |
| 17 | billaddress_street3        | varchar(255)       |          | Debtor Credit Note bill address street 3                  |
| 18 | billaddress_street4        | varchar(255)       |          | Debtor Credit Note bill address street 4                  |
| 19 | billaddress_postcode       | varchar(50)        |          | Debtor Credit Note bill address postcode                  |
| 20 | billaddress_city           | varchar(50)        |          | Debtor Credit Note bill address city                      |
| 21 | billaddress_area           | varchar(50)        |          | Debtor Credit Note bill address area                      |
| 22 | billaddress_country        | varchar(50)        |          | Debtor Credit Note bill address country                   |
| 23 | shipaddress_street1        | varchar(255)       |          | Debtor Credit Note ship address street 1                  |
| 24 | shipaddress_street2        | varchar(255)       |          | Debtor Credit Note ship address street 2                  |
| 25 | shipaddress_street3        | varchar(255)       |          | Debtor Credit Note ship address street 3                  |
| 26 | shipaddress_street4        | varchar(255)       |          | Debtor Credit Note ship address street 4                  |
| 27 | shipaddress_postcode       | varchar(50)        |          | Debtor Credit Note ship address postcode                  |
| 28 | shipaddress_city           | varchar(50)        |          | Debtor Credit Note ship address city                      |
| 29 | shipaddress_area           | varchar(50)        |          | Debtor Credit Note ship address area                      |
| 30 | shipaddress_country        | varchar(50)        |          | Debtor Credit Note ship address country                   |
| 31 | shippinginfo               | varchar(255)       |          | Debtor Credit Note shipping info                          |
| 32 | shipcontacts_name          | varchar(255)       |          | Debtor Credit Note shipping contact name                  |
| 33 | shipcontacts_hp            | varchar(50)        |          | Debtor Credit Note shipping contact handphone             |
| 34 | totalamt                   | decimal(22,2)      |          | Debtor Credit Note total amount                           |
| 35 | totalamt_local             | decimal(22,2)      |          | Debtor Credit Note total amount in local currency         |
| 36 | totaltaxamt                | decimal(22,2)      |          | Debtor Credit Note total tax amount                       |
| 37 | totaltaxamt_local          | decimal(22,2)      |          | Debtor Credit Note total tax amount in local currency     |
| 38 | totalnetamt                | decimal(22,2)      |          | Debtor Credit Note total net amount (amt + tax)           |
| 39 | totalnetamt_local          | decimal(22,2)      |          | Debtor Credit Note total net amount in local currency     |
| 40 | salesagent_name            | varchar(255)       |          | Debtor Credit Note sales agent                            |
| 41 | terms_name                 | varchar(255)       |          | Debtor Credit Note term name                              |
| 42 | terms_day                  | int(11)            |          | Debtor Credit Note term day                               |
| 43 | currency_code              | varchar(255)       |          | Debtor Credit Note currency code                          |
| 44 | currency_rate              | decimal(14,8) NULL |          | Debtor Credit Note currency rate                          |
| 45 | document_trackdate         | date [1970-01-01]  |          | Debtor Credit Note track date                             |
| 46 | document_tracktype         | varchar(100)       |          | Debtor Credit Note track type                             |
| 47 | document_trackremark       | text               |          | Debtor Credit Note track remark                           |
| 48 | document_trackupdated      | datetime           |          | Debtor Credit Note track last update date time            |
| 49 | document_trackupdatedby    | varchar(50)        |          | Debtor Credit Note track last update by                   |
| 50 | track1_code                | varchar(255)       |          | Debtor Credit Note track 1 code                           |
| 51 | track2_code                | varchar(255)       |          | Debtor Credit Note track 2 code                           |
| 52 | track3_code                | varchar(255)       |          | Debtor Credit Note track 3 code                           |
| 53 | track4_code                | varchar(255)       |          | Debtor Credit Note track 4 code                           |
| 54 | track5_code                | varchar(255)       |          | Debtor Credit Note track 5 code                           |
| 55 | isprinted                  | smallint(1)        |          | Debtor Credit Note is allow print out in the print format |
| 56 | isop                       | smallint(1) [0]    |          |                                                           |
| 57 | isimport                   | smallint(1)        |          |                                                           |
| 58 | filling_date               | date               |          | Debtor Credit Note filling Date                           |
| 59 | filingdatelastchangebyuser | varchar(50)        |          | Debtor Credit Note filling Date last updated user         |
| 60 | created                    | datetime           |          | Debtor Credit Note created date in the system             |
| 61 | createdby                  | varchar(50)        |          | Debtor Credit Note creator                                |
| 62 | updated                    | datetime           |          | Debtor Credit Note last updated date                      |
| 63 | updatedby                  | varchar(50)        |          | Debtor Credit Note last updated user                      |
| 64 | organization_code          | varchar(10)        |          | Debtor Credit Note was created under which organization   |
| 65 | branch_code                | varchar(40)        |          | Debtor Credit Note was created under which branch         |