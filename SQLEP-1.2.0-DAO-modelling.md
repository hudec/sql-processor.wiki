###Samples
All new features are presented in the next samples

* [[https://github.com/hudec/sql-processor/tree/master/sql-samples/simple-jdbc-crud]] - the advanced JDBC based application with generated POJO, DAO, META SQL
* [[https://github.com/hudec/sql-processor/tree/master/sql-samples/simple-jdbc-dao]] - the advanced Spring based application with generated POJO, DAO, META SQL, DAO interface is separated from implementation

##Introduction

The new features of the SQL Processor Eclipse plugin (SQLEP) version 1.2.0 are

    DAO modelling and source code generation
    DAO layer generation based on DB model

The best approach is to put all new control directives into a separate file dao.qry. It has to be located alongside the statements.qry (contains the runtime SQLP artifacts), definitions.qry (contains the control artifacts described in the tutorial SQLEP 1.1.0 Basic Tutorial) and pojo.qry (contains the POJO model described in the tutorial [[SQLEP 1.1.0 POJO modelling]]):

[[plugin12-dao.png]]
