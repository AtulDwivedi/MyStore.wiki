# Tables
This section provides low level information of the application tables and their's relationship. In order to avoid any conflict with predefined keywords or similar tables we use table prefix as **STR_**. Hence all tables listed below will be prefixed with STR_ while creation and accessed accordingly.
## CUSTOMER   
|COLUMN NAME | DATA TYPE | NULLABLE | KEY |
|:-----------|:----------|:---------|:----|
|CUSTOMERID|VARCHAR2 (20)|NO|PK|
|CUSTOMERNAME|VARCHAR2 (50)|YES||
|GENDER|VARCHAR2(20)|YES||
|AGE|VARCHAR2(20)|YES||
|MOBILENUMBER|BIGINT|YES||
|EMAIL|VARCHAR2(50)|YES||
|ADDRESS|VARCHAR2(200)|YES||

## LOGIN
