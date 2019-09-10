# Introduction
Welcome to the webapi wiki, you can find up to date web api for simbiz business management system here.
Below is some guide line for our API:

1. All API return result in JSON form. 
2. All API required parameter __module__ and __action__
3. To access sensitive data, you required to authenticate into specific organization, specific token will provide to you. All subsequent API you shall use supply __module__, __action__, __uid__,__token__ to access the resources.
4. Each token have expired date (refer [Login](./Login))

## System API (Before Authenticate)
1. [Check API Availability](./Check-API-Availability)
2. [Login](./Login)

## Retrieve Available Records
1. [Retrieve Master Data](./Retrieve-Master-Data)
2. [Insert Transaction](./Insert-Transaction)

## API Data Documentation
1. [Get Token](./Get-Token)
2. [Get Organization](./Get-Token)
3. [Get Data - Official Receipt](./Get-Data-Documentation---Official-Receipt)
4. [Get Data - Invoice](./Get-Data-Documentation---Invoice)
5. [Create Data - Invoice](./Create-Data-Documentation-Invoice)
6. [Get Data - Business Partner](./Get-Data-Documentation---Business-Partner)
7. [Create Data - Business Partner](./Create-Data-Documentation---Business-Partner)
8. [Update Data - Business Partner](./Update-Data-Documentation---Business-Partner)
9. [Get Data - Item](./Get-Data-Documentation---Item)
10. [Create Data - Item](./Create-Data-Documentation-Item)
11. [Update Data - Item](./Update-Data-Documentation---Item)