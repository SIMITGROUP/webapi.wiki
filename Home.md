# Introduction
Welcome to the webapi wiki, you can find up to date web api for simbiz business management system here.
Below is some guide line for our API:

1. All API return result in JSON form. 
2. All API required parameter __module__ and __action__
3. To access sensitive data, you required to authenticate into specific organization, specific token will provide to you. All subsequent API you shall use supply __module__, __action__, __uid__,__token__ to access the resources.
4. Each token have expired date (refer [Login](./Login))

## System API (Before Authenticate)
1. [Check API Availability](./Check-API-Availability)
2. [Login/Obtain Token](./Login-Obtain-Token)

## Retrieve Available Records
1. [Retrieve Master Data](./Retrieve-Master-Data)
2. [Insert Transaction](./Insert-Transaction)https://github.com/SIMITGROUP/webapi/wiki/_new
3. [Get Available Stocks](./Get-Data-Documentation-Stock-Quantity-By-Location)

## API Data Documentation
1. [Get Data - Official Receipt](./Get-Data-Documentation---Official-Receipt)
2. [Create Data - Official Receipt](./Create-Official-Receipt)
3. [Get Data - Sales Invoice](./Get-Data-Documentation---Invoice)
4. [Create Data - Sales Invoice](./Create-Data-Documentation-Sales-Invoice)
5. [Create Data - Purchase Invoice](./Create-Data-Documentation-Purchase-Invoice)
6. [Get Data - Business Partner](./Get-Data-Documentation---Business-Partner)
7. [Create Data - Business Partner](./Create-Data-Documentation---Business-Partner)
8. [Update Data - Business Partner](./Update-Data-Documentation---Business-Partner)
9. [Get Data - Item](./Get-Data-Documentation---Item)
10. [Create Data - Item](./Create-Data-Documentation-Item)
11. [Update Data - Item](./Update-Data-Documentation---Item)
12. [Get Data - Debtor Debit Note](./Get-Debtor-Debit-Note-Data)
13. [Create Data - Debtor Debit Note](./Create-Debtor-Debit-Note)
14. [Get Data - Debtor Credit Note](./Get-Debtor-Credit-Note-Data)
15. [Create Data - Debtor Credit Note](./Create-Debtor-Credit-Note)
16. [Get Debtors Aging Detail](./Get-Debtors-Aging-Detail)
17. [Get Creditors Aging Detail](./Get-Creditors-Aging-Detail)
18. [Create Data - Journal Entry](./Create-Journal-Entry)
19. [Create Data - Payment Voucher](./Create-Payment-Voucher)
20. [Get Data - Payment Voucher](./Get-Data-Documentation---Payment-Voucher)
20. [Create Data - Sales Order](./Create-Sales-Order)
21. [Get Data - Sales Order](./Get-Data-Documentation---Sales-Order)