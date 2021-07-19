## **GET Official Receipt Data**

Using CURL in terminal console to retrieve the Official Receipt data. (* If there is no data in the data column, user may direct remove the column from the get data array.)

```
curl --header "Content-Type: application/x-www-form-urlencoded" \
--request POST \
--data '
{
	"action":"getOfficialReceiptData",
	"module":"accounting",
	"token":"simit_5d6c867398a91-75539",
	"uid":"admin",
	"org":"INTEC",
	"branch":"HQ",
	"data":
	{
		"document_id":"",
		"document_no":"DCR19010637",
		"bpartner_id":"",
		"bpartner_no":"",
		"date_from":"",
		"date_to":""
	}
}
' \
https://simbiz_system_url/simbiz/api.php
```

The available field for retrieve Official Receipt Data

| Required field for calling API       |                               |                    |          |                                                                                                                                          |
|--------------------------------------|-------------------------------|--------------------|----------|------------------------------------------------------------------------------------------------------------------------------------------|
| No | Field Name                 | Data Type (Size)   | Required | Description                                           |
|----|----------------------------|--------------------|----------|-------------------------------------------------------|
|  1 | document_no                | varchar(255)       | Y        | Office Receipt document number                        |
|  2 | document_refno             | varchar(255)       |          | Office Receipt reference number                       |
|  3 | document_date              | date               |          | Office Receipt document date                          |
|  4 | document_status            | varchar(30)        |          | Office Receipt document status                        |
|  5 | document_prepareby         | varchar(50)        |          | Preparer of the document                              |
|  6 | document_desc              | text               |          | Office Receipt description                            |
|  7 | document_note              | text               |          | Office Receipt document note                          |
|  8 | document_reason            | varchar(255)       |          | Office Receipt Void reason                            |
|  9 | document_glmemo            | varchar(255)       |          | Office Receipt document GL memo                       |
| 10 | accounts_code              | varchar(50)        | Y        | Office Receipt Account Code                           |
| 11 | bpartner_no                | varchar(50)        |          | Office Receipt business partner number                |
| 12 | bpartner_name              | varchar(255)       |          | Office Receipt business partner name                  |
| 13 | billcontacts_name          | varchar(255)       |          | Office Receipt Bill Contact Name                      |
| 14 | billcontacts_hp            | varchar(255)       |          | Office Receipt bill contact handphone number          |
| 15 | billaddress_street1        | varchar(255)       |          | Office Receipt bill address street 1                  |
| 16 | billaddress_street2        | varchar(255)       |          | Office Receipt bill address street 2                  |
| 17 | billaddress_street3        | varchar(255)       |          | Office Receipt bill address street 3                  |
| 18 | billaddress_street4        | varchar(255)       |          | Office Receipt bill address street 4                  |
| 19 | billaddress_postcode       | varchar(50)        |          | Office Receipt bill address postcode                  |
| 20 | billaddress_city           | varchar(50)        |          | Office Receipt bill address city                      |
| 21 | billaddress_area           | varchar(50)        |          | Office Receipt bill address area                      |
| 22 | billaddress_country        | varchar(50)        |          | Office Receipt bill address country                   |
| 23 | shipaddress_street1        | varchar(255)       |          | Office Receipt ship address street 1                  |
| 24 | shipaddress_street2        | varchar(255)       |          | Office Receipt ship address street 2                  |
| 25 | shipaddress_street3        | varchar(255)       |          | Office Receipt ship address street 3                  |
| 26 | shipaddress_street4        | varchar(255)       |          | Office Receipt ship address street 4                  |
| 27 | shipaddress_postcode       | varchar(50)        |          | Office Receipt ship address postcode                  |
| 28 | shipaddress_city           | varchar(50)        |          | Office Receipt ship address city                      |
| 29 | shipaddress_area           | varchar(50)        |          | Office Receipt ship address area                      |
| 30 | shipaddress_country        | varchar(50)        |          | Office Receipt ship address country                   |
| 31 | shippinginfo               | varchar(255)       |          | Office Receipt shipping info                          |
| 32 | shipcontacts_name          | varchar(255)       |          | Office Receipt shipping contact name                  |
| 33 | shipcontacts_hp            | varchar(50)        |          | Office Receipt shipping contact handphone             |
| 34 | totalamt                   | decimal(22,2)      |          | Office Receipt total amount                           |
| 35 | totalamt_local             | decimal(22,2)      |          | Office Receipt total amount in local currency         |
| 36 | totaltaxamt                | decimal(22,2)      |          | Office Receipt total tax amount                       |
| 37 | totaltaxamt_local          | decimal(22,2)      |          | Office Receipt total tax amount in local currency     |
| 38 | totalnetamt                | decimal(22,2)      |          | Office Receipt total net amount (amt + tax)           |
| 39 | totalnetamt_local          | decimal(22,2)      |          | Office Receipt total net amount in local currency     |
| 40 | salesagent_name            | varchar(255)       |          | Office Receipt sales agent                            |
| 41 | terms_name                 | varchar(255)       |          | Office Receipt term name                              |
| 42 | terms_day                  | int(11)            |          | Office Receipt term day                               |
| 43 | currency_code              | varchar(255)       |          | Office Receipt currency code                          |
| 44 | currency_rate              | decimal(14,8) NULL |          | Office Receipt currency rate                          |
| 45 | document_trackdate         | date [1970-01-01]  |          | Office Receipt track date                             |
| 46 | document_tracktype         | varchar(100)       |          | Office Receipt track type                             |
| 47 | document_trackremark       | text               |          | Office Receipt track remark                           |
| 48 | document_trackupdated      | datetime           |          | Office Receipt track last update date time            |
| 49 | document_trackupdatedby    | varchar(50)        |          | Office Receipt track last update by                   |
| 50 | track1_code                | varchar(255)       |          | Office Receipt track 1 code                           |
| 51 | track2_code                | varchar(255)       |          | Office Receipt track 2 code                           |
| 52 | track3_code                | varchar(255)       |          | Office Receipt track 3 code                           |
| 53 | track4_code                | varchar(255)       |          | Office Receipt track 4 code                           |
| 54 | track5_code                | varchar(255)       |          | Office Receipt track 5 code                           |
| 55 | isprinted                  | smallint(1)        |          | Office Receipt is allow print out in the print format |
| 56 | isop                       | smallint(1) [0]    |          |                                                       |
| 57 | isimport                   | smallint(1)        |          |                                                       |
| 58 | filling_date               | date               |          | Office Receipt filling Date                           |
| 59 | filingdatelastchangebyuser | varchar(50)        |          | Office Receipt filling Date last updated user         |
| 60 | created                    | datetime           |          | Office Receipt created date in the system             |
| 61 | createdby                  | varchar(50)        |          | Office Receipt creator                                |
| 62 | updated                    | datetime           |          | Office Receipt last updated date                      |
| 63 | updatedby                  | varchar(50)        |          | Office Receipt last updated user                      |
| 64 | organization_code          | varchar(10)        |          | Office Receipt was created under which organization   |
| 65 | branch_code                | varchar(40)        |          | Office Receipt was created under which branch         |
| 66 | process_auto_knockoff      | smallint(1)        |          | Option to procress auto knockoff with FIFO method     |

| Official Receipt line data           |                               |                    |          |                                                                                                                                          |
| No                                   | Field Name                    | Data Type (Size)   | Required | Description                                                                                                                              |
| 1                                    | DocumentLine ID               | varchar(50)        | Y        | Official Receipt's document line ID                                                                                                      |
| 2                                    | Documentline Seq              | smallint(6)        |          | Official Receipt's document line sequence number                                                                                         |
| 3                                    | Description                   | text               |          | Official Receipt's document line description                                                                                             |
| 4                                    | Credit Reason                 | text               |          |                                                                                                                                          |
| 5                                    | Item Id                       | varchar(50)        |          | document line item ID                                                                                                                    |
| 6                                    | Item Code                     | varchar(255)       |          | document line item code                                                                                                                  |
| 7                                    | Item Name                     | varchar(255)       |          | document line item name                                                                                                                  |
| 8                                    | Quantity                      | decimal(28,8)      |          | document line item quantity                                                                                                              |
| 9                                    | Base Quantity                 | decimal(28,8)      |          | document line item base quantity                                                                                                         |
| 10                                   | Unit Price                    | decimal(24,4)      |          | document line item unit price                                                                                                            |
| 11                                   | Unit Price Local              | decimal(24,4)      |          | document line item unit price in local currency                                                                                          |
| 12                                   | Discount                      | varchar(255)       |          | document line item discount rate                                                                                                         |
| 13                                   | Discount Amount               | decimal(24,2)      |          | document line item discount amount                                                                                                       |
| 14                                   | Amount Sub                    | decimal(22,2)      |          | document line sub amount                                                                                                                 |
| 15                                   | Amount Sub Local              | decimal(22,2)      |          | document line sub amount in local currency                                                                                               |
| 16                                   | Amount Tax                    | decimal(22,2)      |          | document line tax amount                                                                                                                 |
| 17                                   | Amount Tax Local              | decimal(22,2)      |          | document line tax amount in local currency                                                                                               |
| 18                                   | Amount Netttotal              | decimal(22,2)      |          | document line net total amount                                                                                                           |
| 19                                   | Amount Netttotal Local        | decimal(22,2)      |          | document line net total amount in local currency                                                                                         |
| 20                                   | Is Inclusive                  | int(1)             |          | is the item inclusive tax (yes[1]/no[0])                                                                                                 |
| 21                                   | Tax ID                        | varchar(50)        |          | document line item tax ID                                                                                                                |
| 22                                   | Tax Name                      | varchar(255)       |          | document line item tax name                                                                                                              |
| 23                                   | Tax Rate                      | decimal(10,4)      |          | document line item tax rate                                                                                                              |
| 24                                   | Tax Acc ID                    | varchar(50)        |          | document line item tax account Id                                                                                                        |
| 25                                   | Tax Acc Code                  | varchar(100)       |          | document line item tax code                                                                                                              |
| 26                                   | Tax Acc Name                  | varchar(50)        |          | document line item tax name                                                                                                              |
| 27                                   | Msic ID                       | varchar(50)        |          | document line item MSIC ID                                                                                                               |
| 28                                   | Msic Code                     | varchar(30)        |          | document line item MSIC code                                                                                                             |
| 29                                   | Serial No                     | text               |          | document line item serial number                                                                                                         |
| 30                                   | Batch No                      | varchar(255)       |          | document line item batch number                                                                                                          |
| 31                                   | Lot No                        | varchar(255)       |          | document line item lot number                                                                                                            |
| 32                                   | Location ID                   | varchar(50)        |          | document line item location ID                                                                                                           |
| 33                                   | Acc ID                        | varchar(50) [0]    |          | document line item account ID                                                                                                            |
| 34                                   | Acc Code                      | varchar(100)       |          | document line item account code                                                                                                          |
| 35                                   | Acc Name                      | varchar(50)        |          | document line item account name                                                                                                          |
| 36                                   | Bpartner ID                   | varchar(50) [0]    |          | document line business partner ID                                                                                                        |
| 37                                   | Track1                        | varchar(50)        |          | document line track 1                                                                                                                    |
| 38                                   | Track2                        | varchar(50)        |          | document line track 2                                                                                                                    |
| 39                                   | Track3                        | varchar(50)        |          | document line track 3                                                                                                                    |
| 40                                   | Track4                        | varchar(50)        |          | document line track 4                                                                                                                    |
| 41                                   | Track5                        | varchar(50)        |          | document line track 5                                                                                                                    |
| 42                                   | Customfield1                  | varchar(255)       |          | document line custom field 1                                                                                                             |
| 43                                   | Customfield2                  | varchar(255)       |          | document line custom field 2                                                                                                             |
| 44                                   | Customfield3                  | varchar(255)       |          | document line custom field 3                                                                                                             |
| 45                                   | Created                       | datetime           |          | document line created date in the system                                                                                                 |
| 46                                   | Created By                    | varchar(50)        |          | document line creator                                                                                                                    |
| 47                                   | Updated                       | datetime           |          | document line last updated date                                                                                                          |
| 48                                   | Updated By                    | varchar(50)        |          | document line last updated user                                                                                                          |
| 49                                   | Invoice ID                    | varchar(50)        |          | document line from invoice ID                                                                                                            |
| 50                                   | Order ID                      | varchar(50)        |          | document line from order ID                                                                                                              |
| 51                                   | BpartnerAccounts ID           | varchar(50)        |          | document line business partner account ID                                                                                                |
| 52                                   | Product ID                    | varchar(50)        |          | document line product ID                                                                                                                 |
| 53                                   | Trans ID                      | varchar(50)        |          | document line transaction ID                                                                                                             |
| 54                                   | RejectInvoiceline ID          | varchar(50)        |          | Rejected Invoice line ID                                                                                                                 |
| 55                                   | RejectOrderline ID            | varchar(50)        |          | Rejected Order line ID                                                                                                                   |
| 56                                   | HeadPaymentLine ID            | varchar(50)        |          | Rejected payment line ID                                                                                                                 |
| 57                                   | Invoice NO                    | varchar(50)        |          | document line invoice number                                                                                                             |
| 58                                   | From Oppo Doc Line            | varchar(50)        |          | document line from opening ID                                                                                                            |
| 59                                   | Remark                        | int(11)            |          | document line remark                                                                                                                     |
| 60                                   | Syscalgstamt                  | decimal(22,2)      |          | System calculate's GST amount                                                                                                            |
| 61                                   | From Order ID                 | varchar(255)       |          | document line from order ID                                                                                                              |
| 62                                   | From Order Line ID            | varchar(255)       |          | document line from order line ID                                                                                                         |
| 63                                   | Taxable Amount                | decimal(22,2)      |          | document line taxable amount                                                                                                             |
| 64                                   | Tax Updated By                | varchar(50)        |          | document line tax last update by                                                                                                         |
| 65                                   | Inventory Debit Acc ID        | varchar(50)        |          | document line inventory debit account ID                                                                                                 |
| 66                                   | Inventory Credit Acc ID       | varchar(50)        |          | document line inventory credit account ID                                                                                                |
| 67                                   | Inventory Cost                | decimal(14,2) NULL |          | document line inventory cost                                                                                                             |
| 68                                   | From Staff Claim ID           | varchar(50)        |          | document line generate from which staff claim ID                                                                                         |
| 69                                   | From Staff Claim Line ID      | varchar(50)        |          | document line generate from which staff claim line ID                                                                                    |
| 70                                   | From Branch ID                | int(11)            |          | document line generate from which branch                                                                                                 |
| 71                                   | HS Code ID                    | varchar(50)        |          | document line item HS code ID                                                                                                            |
| 72                                   | HS Code Code                  | varchar(50)        |          | document line item HS code Code                                                                                                          |
| 73                                   | Promotion ID                  | varchar(50)        |          | document line promotion ID (POS)                                                                                                         |
| 74                                   | Is Promotion Line             | smallint(1)        |          | is the document line for promotion? (yes[1]/no[0]) (POS)                                                                                 |
|                                      |                               |                    |          |                                                                                                                                          |
| Official Receipt line knock off data |                               |                    |          |                                                                                                                                          |
| No                                   | Field Name                    | Data Type (Size)   | Required | Description                                                                                                                              |
| 1                                    | Paymentline Knockoff ID       | varchar(255)       |          | Payment Knockoff document ID                                                                                                             |
| 2                                    | Paymentline ID                | varchar(255)       |          | Knock off to payment's line ID                                                                                                           |
| 3                                    | Knock Doc Type                | varchar(255)       |          | Knock off to which document type                                                                                                         |
| 4                                    | Knock Doc ID                  | varchar(255)       |          | Knock off to which document ID                                                                                                           |
| 5                                    | Knock Doc No                  | varchar(50)        |          | Knock off to which document Number                                                                                                       |
| 6                                    | Knock Amt                     | decimal(14,2)      |          | Knock off's amount                                                                                                                       |
| 7                                    | Knock Amt Local               | decimal(14,2)      |          | Knock off's amount in local currency                                                                                                     |
| 8                                    | Description                   | text               |          | Knock offs' description                                                                                                                  |
| 9                                    | Created                       | datetime           |          | Knock off's created date in the system                                                                                                   |
| 10                                   | Created By                    | varchar(255)       |          | Knock off's creator                                                                                                                      |
| 11                                   | Updated                       | datetime           |          | Knock off's last updated date                                                                                                            |
| 12                                   | Updated By                    | varchar(255)       |          | Knock off's last updated user                                                                                                            |
| 13                                   | Exchange Gain Loss Amount     | decimal(22,2)      |          | Knock off's exchange gain loss amount                                                                                                    |
| 14                                   | Track1                        | varchar(50) NULL   |          | Knock off's Track 1 ID                                                                                                                   |
| 15                                   | Track1 Value                  | varchar(200)       |          | Knock off's Track 1 Name                                                                                                                 |
| 16                                   | Track2                        | varchar(50) NULL   |          | Knock off's Track 2 ID                                                                                                                   |
| 17                                   | Track2 Value                  | varchar(200)       |          | Knock off's Track 2 Name                                                                                                                 |
| 18                                   | Track3                        | varchar(50) NULL   |          | Knock off's Track 3 ID                                                                                                                   |
| 19                                   | Track3 Value                  | varchar(200)       |          | Knock off's Track 3 Name                                                                                                                 |
| 20                                   | Track4                        | varchar(50) NULL   |          | Knock off's Track 4 ID                                                                                                                   |
| 21                                   | Track4 Value                  | varchar(200)       |          | Knock off's Track 4 Name                                                                                                                 |
| 22                                   | Track5                        | varchar(50) NULL   |          | Knock off's Track 5 ID                                                                                                                   |
| 23                                   | Track5 Value                  | varchar(200)       |          | Knock off's Track 5 Name                                                                                                                 |
### **Sample Data**
```
"status": "OK",
"msg": "OK",
"data": [
       {
            "Header": {
                "Document No": "RC-001",
                "Document Type": "RC",
                "Document Reference No": "",
                "Document Date": "2019-01-31",
                "Document Status": "CO",
                "Document PreparedBy": "admin",
                "Document Description": "",
                "Document Note": "",
                "Document Reason": "",
                "Document GLMemo": "",
                "Cheque No": "",
                "Payment Method": "IBG",
                "Cheque Collected Date": "0000-00-00",
                "BPartner Name": "SIMIT SDN BHD",
                "Payee Type": "bpartner",
                "Paid From To": "",
                "Accounts ID": "1-1-443",
                "Accounts Code": "3005-002",
                "Accounts Name": "RHB BANK-03584",
                "Bill Contacts Name": "",
                "Bill Contacts HP": "",
                "Bill Address": "",
                "Ship Address": "",
                "Ship Contacts Name": "",
                "Ship Contacts HP": "",
                "Total Amount": "360.00",
                "Total Amount Local": "360.00",
                "Total Tax Amount": "0.00",
                "Total Tax Amount Local": "0.00",
                "Total Nett Amount": "360.00",
                "Total Nett Amount Local": "360.00",
                "Sales Agent": "",
                "Currency Code": "MYR",
                "Currency Rate": "1.00000000",
                "Track1": "",
                "Track1 Value": "005",
                "Track2": "",
                "Track2 Value": "",
                "Track3": "",
                "Track3 Value": "",
                "Track4": "",
                "Track4 Value": "",
                "Track5": "",
                "Track5 Value": "",
                "Draw ID": "",
                "Track Date": "0000-00-00",
                "Track Type": "",
                "Track Remark": "",
                "Track Updated": "0000-00-00 00:00:00",
                "Track Updated_By": "",
                "Is Print": "0",
                "Is OP": "0",
                "Is Deposit": "0",
                "Is Refund": "0",
                "Is Knock_Off": "0",
                "Knock Off ID": "",
                "Revision From": "",
                "From Opportunity": null,
                "From Invoice": null,
                "Duty Daily Rate": "0.0000",
                "Filling Date": "0.0000",
                "Filling Date Last Change": "",
                "Created": "2019-05-15 14:20:20",
                "Created By": "admin",
                "Updated": "2019-05-30 12:50:37",
                "Updated By": "admin",
                "Organization": "SIMIT SDN BHD",
                "Branch": null,
                "isautoexchangegainloss": null,
                "Exchange Gain Loss Account ID": "",
                "Exchange Gain Loss Tax ID": "",
                "BPartner Debtor Account": "DEBTOR ACCOUNT",
                "Rounding Account ID": "",
                "Rounding Amount": "0.00",
                "Is Show All Tax": "0",
                "Document Tracking Sent Date": null,
                "Document Tracking Type": null,
                "Document Tracking Remark": null,
                "Document Tracking Updated": null,
                "Document Tracking Updated By": null,
                "Table No": "",
                "From Branch": null,
                "Discount": "0",
                "Overall Discount": "0.00",
                "Bounce Cheque JE ID": "",
                "Discount Accounts ID": ""
            },
            "LineDetail": [
                {
                    "DocumentLine ID": "1-1-7824-1557901220408",
                    "Documentline Seq": "0",
                    "Description": "",
                    "Credit Reason": "",
                    "Item Id": "1-1-208",
                    "Item Code": "A0001",
                    "Item Name": "ITEM A",
                    "Quantity": "1.00000000",
                    "Base Quantity": "1.00000000",
                    "Unit Price": "360.0000",
                    "Unit Price Local": "360.0000",
                    "Discount": "0",
                    "Discount Amount": "0.00",
                    "Amount Sub": "360.00",
                    "Amount Sub Local": "360.00",
                    "Amount Tax": "0.00",
                    "Amount Tax Local": "0.00",
                    "Amount Netttotal": "360.00",
                    "Amount Netttotal Local": "360.00",
                    "Is Inclusive": "0",
                    "Tax ID": "",
                    "Tax Name": "",
                    "Tax Rate": "0.0000",
                    "Tax Acc ID": "",
                    "Tax Acc Code": null,
                    "Tax Acc Name": null,
                    "Msic ID": "",
                    "Msic Code": "",
                    "Serial No": "",
                    "Batch No": "",
                    "Lot No": "",
                    "Location ID": "0-0-0",
                    "Acc ID": "1-1-529",
                    "Acc Code": "7006\/005",
                    "Acc Name": "ACCOUNT A",
                    "Bpartner ID": "",
                    "Track1": "1-1-10",
                    "Track2": "",
                    "Track3": "",
                    "Track4": "",
                    "Track5": "",
                    "Customfield1": "",
                    "Customfield2": "",
                    "Customfield3": "",
                    "Created": "2019-05-15 14:20:20",
                    "Created By": "admin",
                    "Updated": "2019-05-30 12:50:37",
                    "Updated By": "admin",
                    "Invoice ID": "",
                    "Order ID": "",
                    "BpartnerAccounts ID": "",
                    "Product ID": "",
                    "Trans ID": "",
                    "RejectInvoiceline ID": "",
                    "RejectOrderline ID": "",
                    "HeadPaymentLine ID": "",
                    "Invoice NO": "",
                    "From Oppo Doc Line": "",
                    "Remark": "0",
                    "Syscalgstamt": "0.00",
                    "From Order ID": "",
                    "From Order Line ID": "",
                    "Taxable Amount": "0.00",
                    "Tax Updated By": "",
                    "Inventory Debit Acc ID": "",
                    "Inventory Credit Acc ID": "",
                    "Inventory Cost": "0.00",
                    "From Staff Claim ID": "",
                    "From Staff Claim Line ID": "",
                    "From Branch ID": "",
                    "HS Code ID": "",
                    "HS Code Code": "",
                    "Promotion ID": "",
                    "Is Promotion Line": "0"
                }
            ],
            "KnockOffDetails": []
        }
    ]
}
```

Office Receipt Header Data              
|No  |Field Name  |Data Type (Size)    |Required    |Description|
| --- | --- | --- | --- | --- |
|1   |document_no| varchar(255)|    Y   |Office Receipt document number|
|2   |document_refno|  varchar(255)|        |Office Receipt reference number|
|3   |document_date|   date|        |Office Receipt document date|
|4   |document_status| varchar(30)|     |Office Receipt document status|
|5   |document_prepareby|  varchar(50)|     |Preparer of the document|
|6   |document_desc|   text|        |Office Receipt description|
|7   |document_note|   text|        |Office Receipt document note|
|8   |document_reason| varchar(255)|        |Office Receipt Void reason|
|9   |document_glmemo| varchar(255)|        |Office Receipt document GL memo|