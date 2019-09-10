## **CREATE Item Data**

Using CURL in terminal console to create the Item data. (* If there is no data in the data column, user may direct remove the column from the create data array.)

```
curl --header "Content-Type: application/x-www-form-urlencoded" \
--request POST \
--data '
{
    "action": "createBpartner",
    "module": "bpartner",
    "token": null,
    "uid": "admin",
    "org": "INTEC",
    "branch": "HQ",
    "data": {
        "header": {
            "bpartner_no": "S_001",
            "bpartner_name": "Sean Sdn Bhd",
            "bpartner_url": "www.sean.com",
            "bankname": "Public Bank",
            "bankaccountno": "4-1023010-10",
            "bankaccountname": "Sean Koh",
            "alternatename": "Sean Koh",
            "companyno": "CC120213",
            "shortremarks": "",
            "description": "",
            "tooltips": "",
            "seqno": "10",
            "isactive": "1"
        },
        "line": {
            "currency_code": "MYR",
            "salesterms_code": "30D",
            "purchaseterms_code": "30D",
            "isdebtor": "1",
            "iscreditor": "1",
            "debtoraccounts_code": "3001\/000",
            "creditoraccounts_code": "4000\/001"
        },
        "address": [
            {
                "address_name": "HQ",
                "address_seq": "10",
                "address_street1": "No 100, Jalan Jalan Sekali",
                "address_street2": "Taman Jalan Sahaja",
                "address_street3": "",
                "address_street4": "",
                "address_postcode": "81100",
                "address_city": "Johor Bahru",
                "address_area": "Johor",
                "address_country": "Malaysia",
                "address_tel1": "01929891023",
                "isshipment": "1",
                "isinvoice": "1",
                "isactive": "1",
                "deliveryterm_id": ""
            }
        ],
        "contact": [
            {
                "contacts_code": "Sean",
                "contacts_name": "Sean Koh",
                "greeting": "Mr",
                "email": "sean@sean.com",
                "hpno": "0198291201",
                "gender": "m",
                "seqno": "10",
                "isactive": "1"
            }
        ]
    }
}
' \
https://simbiz_system_url/simbiz/api.php
```