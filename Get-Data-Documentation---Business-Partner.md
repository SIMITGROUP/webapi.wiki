## **GET Business Partner Data**

| Required field for calling API |                           |                    |          |                                                                                                                                          |
|--------------------------------|---------------------------|--------------------|----------|------------------------------------------------------------------------------------------------------------------------------------------|
| No                             | Field Name                | Data Type (Size)   | Required | Description                                                                                                                              |
| 1                              | bpartner_id               | varchar (50)       | Y        | Backend ID for the business partner (* will pick either one between bpartner_id and bpartner_no, bpartner_id will be the first priority) |
| 2                              | bpartner_no               | varchar (50)       | Y        | Business Partner No (* will pick either one between bpartner_id and bpartner_no, bpartner_id will be the first priority)                 |
|                                |                           |                    |          |                                                                                                                                          |
| Business Partner Header Data   |                           |                    |          |                                                                                                                                          |
| No                             | Field Name                | Data Type (Size)   | Required | Description                                                                                                                              |
| 1                              | Business Partner ID       | varchar(50)        | Y        | Backend ID for the business partner (* will pick either one between bpartner_id and bpartner_no, bpartner_id will be the first priority) |
| 2                              | Business Partner No       | varchar(50)        | Y        | Business Partner No (* will pick either one between bpartner_id and bpartner_no, bpartner_id will be the first priority)                 |
| 3                              | Business Partner Name     | varchar(255)       |          | Business Partner's name (Personal/Company)                                                                                               |
| 4                              | URL                       | varchar(255)       |          | Business Partner's personal/company website's link                                                                                       |
| 5                              | Business Partner Group    | varchar(50)        |          | Business Partner's Group                                                                                                                 |
| 6                              | Industry                  | varchar(50)        |          | Business Partner's business industry                                                                                                     |
| 7                              | User Group                | varchar(50)        |          |                                                                                                                                          |
| 8                              | Bank                      | varchar(30)        |          | Business Partner's bank account name                                                                                                     |
| 9                              | Account No                | varchar(30)        |          | Business Partner's bank account number                                                                                                   |
| 10                             | Account Name              | varchar(50)        |          | Business Partner's bank account name                                                                                                     |
| 11                             | Alternate Name            | varchar(40)        |          | Business Partner's alternate name                                                                                                        |
| 12                             | Company No                | varchar(20)        |          | Business Partner's register number                                                                                                       |
| 13                             | Remarks                   | varchar(40)        |          | Business Partner's remark                                                                                                                |
| 14                             | Description               | text               |          | Business Partner's description                                                                                                           |
| 15                             | Tool Tips                 | varchar(255)       |          |                                                                                                                                          |
| 16                             | GST No                    | varchar(50)        |          | Business Partner's GST number                                                                                                            |
| 17                             | Total Number of Employee  | int(11)            |          | Number of employee in the company                                                                                                        |
| 18                             | Registered Date           | date               |          | The date of register in the system                                                                                                       |
| 19                             | Document Date             | date               |          |                                                                                                                                          |
| 20                             | Username                  | varchar(255)       |          |                                                                                                                                          |
| 21                             | Pass                      | varchar(255)       |          |                                                                                                                                          |
| 22                             | In Charge Person          | varchar(50)        |          | Business Partner's In charge person                                                                                                      |
| 23                             | Seq No                    | int(11)            |          | Sequence Number                                                                                                                          |
| 24                             | Is Active                 | smallint(1)        |          | Active/ Non Active                                                                                                                       |
| 25                             | Created                   | datetime           |          | Business Partner's created date in the system                                                                                            |
| 26                             | Created By                | varchar(50)        |          | Business Partner's creator                                                                                                               |
| 27                             | Updated                   | datetime           |          | Business Partner's last updated date                                                                                                     |
| 28                             | Updated By                | varchar(50)        |          | Business Partner's last updated user                                                                                                     |
| 29                             | Organization              | int(11)            |          | Business Partner was created under which organization                                                                                    |
| 30                             | Branch                    | int(11)            |          | Business Partner was created under which branch                                                                                          |
| 31                             | Business Partner Logo     | text               |          | Business Partner's logo                                                                                                                  |
| 32                             | Business Partner IC       | varchar(50)        |          | Business Partner's IC number                                                                                                             |
| 33                             | Member Group              | varchar(50)        |          | Business Partner's membership group (for membership function)                                                                            |
| 34                             | Giro Bank                 | varchar(100)       |          | Business Partner's GIRO bank's name                                                                                                      |
| 35                             | Giro Account No           | varchar(30)        |          | Business Partner's GIRO bank's account number                                                                                            |
|                                |                           |                    |          |                                                                                                                                          |
| Business Partner Line Data     |                           |                    |          |                                                                                                                                          |
| No                             | Field Name                | Data Type (Size)   | Required | Description                                                                                                                              |
| 1                              | Business Partner Line ID  | varchar(255)       | Y        | Business Partner's Line ID                                                                                                               |
| 2                              | Currency Code             | varchar(50)        |          | Business Partner's preferred transaction currency                                                                                        |
| 3                              | Delivery Term             | varchar(255)       |          | Business Partner's preferred delivery term                                                                                               |
| 4                              | Tax                       | varchar(255)       |          |                                                                                                                                          |
| 5                              | Sales Term                | varchar(255)       |          | Business Partner's preferred sales term                                                                                                  |
| 6                              | Purchase Term             | varchar(255)       |          | Business Partner's preferred purchase term                                                                                               |
| 7                              | Sales Price Tag           | varchar(255)       |          |                                                                                                                                          |
| 8                              | Purchase Price Tag        | varchar(255)       |          |                                                                                                                                          |
| 9                              | Is Debtor                 | varchar(255)       |          | Debtor / Non Debtor                                                                                                                      |
| 10                             | Outstanding_FromDebtor    |                    |          |                                                                                                                                          |
| 11                             | Is Creditor               | varchar(255)       |          | Creditor / Non Creditor                                                                                                                  |
| 12                             | Outstanding_FromCreditor  |                    |          |                                                                                                                                          |
| 13                             | Debtor Account            | varchar(255)       |          | Business Partner's Debtor account                                                                                                        |
| 14                             | Creditor Account          | varchar(255)       |          | Business Partner's Creditor account                                                                                                      |
| 15                             | Sales Agent               | varchar(255)       |          | Sales person who bring in the business partner                                                                                           |
| 16                             | Employee                  | varchar(255)       |          |                                                                                                                                          |
| 17                             | Is Transporter            | varchar(255)       |          |                                                                                                                                          |
| 18                             | Is Prospect               | varchar(255)       |          |                                                                                                                                          |
| 19                             | Is Dealer                 | varchar(255)       |          |                                                                                                                                          |
| 20                             | Term Control              | varchar(255)       |          | Business Partner's term control                                                                                                          |
| 21                             | Link Organization         | varchar(255)       |          | Link business partner to another organization (generate opposite function)                                                               |
| 22                             | Link Branch               | varchar(255)       |          | Link business partner to another organization's branch (generate opposite function)                                                      |
| 23                             | Created                   | datetime           |          | Business Partner's details created date in the system                                                                                    |
| 24                             | Created By                | varchar(255)       |          | Business Partner's details creator                                                                                                       |
| 25                             | Updated                   | varchar(255)       |          | Business Partner's details last updated date                                                                                             |
| 26                             | Updated By                | datetime           |          | Business Partner's details last updated user                                                                                             |
| 27                             | Organization              | int(11)            |          | Business Partner details was created under which organization                                                                            |
| 28                             | Branch                    | int(11)            |          | Business Partner details was created under which branch                                                                                  |
| 29                             | Sell Price List           | varchar(255)       |          | Sell price list that assign to the business partner                                                                                      |
| 30                             | Purchase Price List       | varchar(255)       |          | Purchase price list that assign to the business partner                                                                                  |
| 31                             | Purchase Limit            | decimal(12,2) NULL |          | Purchase limit set on the business partner                                                                                               |
| 32                             | Sales Limit               | decimal(12,2) NULL |          | Sales limit set on the business partner                                                                                                  |
| 33                             | Is Control Sales Limit    | smallint(1) NULL   |          | Yes / No                                                                                                                                 |
| 34                             | Is Control Sales Term     | smallint(1) NULL   |          | Yes / No                                                                                                                                 |
| 35                             | Is Control Purchase Limit | smallint(1) NULL   |          | Yes / No                                                                                                                                 |
| 36                             | Is Control Purchase Term  | smallint(1) NULL   |          | Yes / No                                                                                                                                 |
| 37                             | Current Sales Amount      | decimal(12,2) NULL |          | Business Partner's current sales amount                                                                                                  |
| 38                             | Current Purchase Amount   | decimal(12,2) NULL |          | Business Partner's current purchase amount                                                                                               |
|                                |                           |                    |          |                                                                                                                                          |
| Business Partner Address data  |                           |                    |          |                                                                                                                                          |
| No                             | Field Name                | Data Type (Size)   | Required | Description                                                                                                                              |
| 1                              | Address ID                | varchar(50)        | Y        | Business partner's address id                                                                                                            |
| 2                              | Address Name              | varchar(255)       | Y        | Business partner's address name                                                                                                          |
| 3                              | Seq No                    | varchar(255)       |          | Sequence number                                                                                                                          |
| 4                              | Address                   | varchar(255)       |          | Business partner's full address                                                                                                          |
| 5                              | Tel 1                     | varchar(255)       |          | Business partner's telephone number 1                                                                                                    |
| 6                              | Tel 2                     | varchar(255)       |          | Business partner's telephone number 2                                                                                                    |
| 7                              | Fax                       | varchar(255)       |          | Business partner's fax number                                                                                                            |
| 8                              | Description               | text               |          | Business partner's address's description                                                                                                 |
| 9                              | Sales Agent               | varchar(50)        |          | Sales person who bring in the business partner                                                                                           |
| 10                             | Is Shipment               | smallint(1)        |          | Business partner's address for shipment purpose                                                                                          |
| 11                             | Is Invoice                | smallint(1)        |          | Business partner's address is for invoice purpose                                                                                        |
| 12                             | Is Active                 | smallint(1)        |          | Active / Non Active                                                                                                                      |
| 13                             | Created                   | datetime           |          | Business Partner's details created date in the system                                                                                    |
| 14                             | Created By                | varchar(50)        |          | Business Partner's details creator                                                                                                       |
| 15                             | Updated                   | datetime           |          | Business Partner's details last updated date                                                                                             |
| 16                             | Updated By                | varchar(50)        |          | Business Partner's details last updated user                                                                                             |
| 17                             | Organization              | int(11)            |          | Business Partner details was created under which organization                                                                            |
| 18                             | Branch                    | int(11)            |          | Business Partner details was created under which branch                                                                                  |
| 19                             | Delivery Term             | varchar(50)        |          | Business Partner's preferred delivery term                                                                                               |
|                                |                           |                    |          |                                                                                                                                          |
| Business Partner Contacts data |                           |                    |          |                                                                                                                                          |
| No                             | Field Name                | Data Type (Size)   | Required | Description                                                                                                                              |
| 1                              | Contact ID                | varchar(50)        | Y        | Business Partner's contact person's ID                                                                                                   |
| 2                              | Contact Code              | varchar(20) NULL   | Y        | Business Partner's contact person's code                                                                                                 |
| 3                              | Contact Name              | varchar(60)        | Y        | Business Partner's contact person's name                                                                                                 |
| 4                              | Contact Group             | varchar(50)        |          |                                                                                                                                          |
| 5                              | Alternate Name            | varchar(60)        |          | Contact person's alternate name                                                                                                          |
| 6                              | Description               | varchar(255)       |          | Business Partner's contact person description                                                                                            |
| 7                              | Greeting                  | varchar(40)        |          | Business Partner's greeting (Mr/Mrs)                                                                                                     |
| 8                              | Email                     | varchar(60)        |          | Contact person's email address                                                                                                           |
| 9                              | HP No                     | varchar(20)        |          | Contact person's handphone number 1                                                                                                      |
| 10                             | HP No 2                   | varchar(50)        |          | Contact person's handphone number 2                                                                                                      |
| 11                             | Fax                       | varchar(20)        |          | Contact person's fax number                                                                                                              |
| 12                             | Position                  | varchar(30)        |          | Contact person's position in the company                                                                                                 |
| 13                             | Department                | varchar(30)        |          | Contact person's department in the company                                                                                               |
| 14                             | User ID                   | varchar(50)        |          |                                                                                                                                          |
| 15                             | Join Date                 | date NULL          |          |                                                                                                                                          |
| 16                             | Expired Date              | date NULL          |          |                                                                                                                                          |
| 17                             | IC No                     | varchar(50)        |          |                                                                                                                                          |
| 18                             | Race                      | varchar(50)        |          | Contact person's race                                                                                                                    |
| 19                             | City                      | varchar(200)       |          | Contact person's address city                                                                                                            |
| 20                             | Street                    | varchar(200)       |          | Contact person's address street                                                                                                          |
| 21                             | Post Code                 | int(50)            |          | Contact person's address postcode                                                                                                        |
| 22                             | Country                   | int(50)            |          | Contact person's address country                                                                                                         |
| 23                             | Gender                    | varchar(20)        |          | Contact person's gender                                                                                                                  |
| 24                             | Language                  | varchar(20)        |          | Contact person's preferred language                                                                                                      |
| 25                             | Date of Birth             | date               |          | Contact person's date of birth                                                                                                           |
| 26                             | Last Transaction Date     | date               |          | Contact person's last transaction date                                                                                                   |
| 27                             | Current Point             | int(11)            |          | Contact person's current available point (only in POS)                                                                                   |
| 28                             | Created                   | datetime           |          | Contact person's created date in the system                                                                                              |
| 29                             | Created By                | varchar(50)        |          | Contact person's creator                                                                                                                 |
| 30                             | Updated                   | datetime           |          | Contact person's last updated date                                                                                                       |
| 31                             | Updated By                | varchar(50)        |          | Contact person's last updated user                                                                                                       |
| 32                             | Organization              | int(11)            |          | Business Partner details was created under which organization                                                                            |
| 33                             | Branch                    | int(11)            |          | Business Partner details was created under which branch                                                                                  |
| 34                             | Seq No                    | smallint(6) [10]   |          | Sequence Number                                                                                                                          |
| 35                             | Is Active                 | smallint(6)        |          | Active / Non active                                                                                                                      |

### **Sample Data**

[getBpartnerData] => Array
        (
            [status] => OK
            [msg] => OK
            [data] => Array
                (
                    [Business Partner Profile] => Array
                        (
                            [Business Partner ID] => 1-1-2332
                            [Business Partner No] => 1711171137
                            [Business Partner Name] => SIMIT SDN BHD
                            [URL] => 
                            [Business Partner Group] => SYSTEM PROVIDER
                            [Industry] => 
                            [Bank] => 
                            [Account No] => 
                            [Account Name] => 
                            [Alternate Name] => 
                            [Company No] => 
                            [Remarks] => 
                            [Description] => 
                            [Tool Tips] => 
                            [GST No] => 
                            [Total Number of Employee] => 0
                            [Registered Date] => 0000-00-00
                            [Document Date] => 0000-00-00
                            [Username] => 
                            [Pass] => 
                            [In Charge Person] => 
                            [Seq No] => 0
                            [Is Active] => 1
                            [Created] => 2019-02-07 16:24:18
                            [Created By] => admin
                            [Updated] => 2019-04-26 11:50:05
                            [Updated By] => admin
                            [Business Partner Logo] => 
                            [Business Partner IC] => 
                            [Member Group] => 
                            [Giro Bank] => 
                            [Giro Account No] => 
                        )

                    [Business Partner Line Detail] => Array
                        (
                            [Business Partner Line ID] => 1-1-2332-1549527858715
                            [Currency Code] => MYR
                            [Delivery Term] => 
                            [Tax] => 
                            [Sales Term] => 
                            [Purchase Term] => 
                            [Sales Price Tag] => 
                            [Purchase Price Tag] => 
                            [Is Debtor] => 1
                            [Outstanding_FromDebtor] => 7822.50
                            [Is Creditor] => 1
                            [Outstanding_FromCreditor] => 0.00
                            [Debtor Account] => DEBTOR - PROVIDER
                            [Debtor Account ID] => 1-1-411
                            [Debtor Account Code] => 3000/P00
                            [Creditor Account] => CREDITOR - PROVIDER
                            [Creditor Account ID] => 1-1-1006
                            [Creditor Account Code] => 4000/002
                            [Sales Agent] => 
                            [Is Transporter] => 
                            [Is Prospect] => 
                            [Is Dealer] => 
                            [Term Control] => 
                            [Link Organization] => 
                            [Link Branch] => 
                            [Created] => 2019-02-07 16:24:18
                            [Created By] => admin
                            [Updated] => 2019-04-26 11:50:05
                            [Updated By] => admin
                            [Organization] => SIMIT SDN BHD
                            [Branch] => HQ
                            [Sell Price List] => 
                            [Purchase Price List] => 
                            [Purchase Limit] => 0.00
                            [Sales Limit] => 0.00
                            [Is Control Sales Limit] => 0
                            [Is Control Sales Term] => 0
                            [Is Control Purchase Limit] => 0
                            [Is Control Purchase Term] => 0
                        )

                    
[Business Partner Address] => Array
                        (
                            [0] => Array
                                (
                                    [Address ID] => 1-1-1
                                    [Address Name] => SIMIT HQ
                                    [Seq No] => 10
                                    [Address] => 20, Jalan Ekoperniagaan 2/5, Taman Ekoperniagaan, 81100 Johor Bahru, Johor
                                    [Tel 1] => 019-777 1234
                                    [Tel 2] => 
                                    [Fax] => 
                                    [Description] => IT PROVIDER
                                    [Sales Agent] => 
                                    [Is Shipment] => 
                                    [Is Invoice] => 
                                    [Is Active] => 1
                                    [Created] => 2019-02-07 16:24:18
                       [Created By] => admin
                       [Updated] => 2019-04-26 11:50:05
                       [Updated By] => admin

                                )

                        )

                    [Business Partner Contacts] => Array
                        (
                            [0] => Array
                                (
                                    [Contact ID] => 1-1-1
                                    [Contact Code] => SIMIT 
                                    [Contact Name] => SIMIT SUPPORT
                                    [Alternate Name] => 
                                    [Description] => SIMIT SUPPORT DEPARTMENT
                                    [Greeting] => 
                                    [Email] => 
                                    [HP No] => 019-777 1234
                                    [HP No 2] => 
                                    [Fax] => 
                                    [Position] => 
                                    [Department] => SUPPORT DEPARTMENT
                                    [User ID] => 
                                    [Join Date] => 
                                    [Expired Date] => 
                                    [IC No] => 
                                    [Race] => 
                                    [City] => JOHOR BAHRU
                                    [Street] => 
                                    [Post Code] => 81100
                                    [Country] => MALAYSIA
                                    [Gender] => 
                                    [Language] => 
                                    [Date of Birth] => 
                                    [Last Transaction Date] => 
                                    [Current Point] => 
                                    [Created] => 2019-02-07 16:24:18
                       [Created By] => admin
                       [Updated] => 2019-04-26 11:50:05
                       [Updated By] => admin
                                    [Seq No] => 10
                                    [Is Active] => 1
                                )

                        )

                )

        )
