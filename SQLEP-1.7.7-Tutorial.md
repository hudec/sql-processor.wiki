##The tutorial is updated for SQLEP 1.7.7+

###Introduction
The new features of the SQL Processor Eclipse Plugin (SQLEP) version 1.7.5 are the next control directives
* database-lowercase-names
* database-uppercase-names
* pojogen-active-filter
* metagen-active-filter
* daogen--active-filter

###Database based artifacts's name conversion
Using the control directive `database-lowercase-names` we can force all POJO names to be lowercase regardless the database based artifacts' names case. Using the control directive `database-uppercase-names` we can force all POJO names to be uppercase regardless the database based artifacts' names case. 

###Restrict the set of generated artifacts
We can restrict the set of generated artifacts in a couple of ways. For example to generate only the INSERT META SQL statements, we can use

    metagen-active-filter "only-insert"

The valid keywords for this control directives are

* only-delete
* only-update
* only-insert
* only-get
* only-select
* only-call
 