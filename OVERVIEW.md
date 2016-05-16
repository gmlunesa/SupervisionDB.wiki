# SupervisionDB
A database for a printing shop,
a requirement for CMSC 127

--------

## INSTALLATION OF DATABASE
- Please read database/INSTALLATION.txt

-----------

## FLOW OF PAGES

![alt text](https://raw.githubusercontent.com/gmlunesa/SupervisionDB/master/pageFlow.png "Logo Title Text 1")

-----------

## PAGE DESC

**main.php**
- presents four choices, Add, Update, Delete, View

**customer.php**
- customer details

**addCustomerDB.php**
- add information gathered from customer.php and puts it in database
- presents user with product choices
- redirects to corresponding order_(product).php pages

**order_(product).php (example: order_bagtag.php)**
- product details

**(product)_php.php (example: bagtag_php.php)**
- add information gathered from order_(product).php and puts it in database
- presents user with two choices, finish the order or add another one

**order_info.php**
- presents user with product choices, similar with addCustomerDB.php menu

*to be updated*
