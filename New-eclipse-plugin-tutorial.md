##Introduction
The new features of the SQL Processor Eclipse plugin (**SQLEP**) version 1.1.0 are

* POJO modelling and source code generation
* POJO model generation based on DB model

The best approach is to put all new control directives into a separate file `pojo.qry`. It has to be located alongside the `statements.qry` (contains the runtime SQLP artifacts) and `definitions.qry` (contains control artifacts described in the tutorial [[Eclipse plugin tutorial]]):

[[plugin11-pojo.png]]

This tutorial is based on the sample project [[https://github.com/hudec/sql-processor/tree/master/sql-samples/simple-jdbc-pojo]].