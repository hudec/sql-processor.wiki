###Introduction
The new features of the SQL Processor (SQLP) version 1.9.0 are

* optional features within the statement scope
* extended SELECT statement LIKE support
* extended API 
    * compound parameters in `SqlControl`
    * new SQL session factory `SqlSessionFactory`
    * extended engine factory `SqlEngineFactory`
    * extended plugins `IsEmptyPlugin` and `IsTruePlugin`
    * new DDL loader `DDLLoader`

###Statement optional features
Optional features are described in [[Optional features]]. Up to the previous release of the SQLP, there was only possibility to specify these values within the global scope. Now it's possible to specify then in the statement (instance of the `SqlEngine`) scope.

TODO

###Extended API
The basic API is described in [[Using the API]]. All principal methods have an alternative with compound parameter in `SqlControl` ([[https://github.com/hudec/sql-processor/blob/master/sql-processor/src/main/java/org/sqlproc/engine/SqlControl.java]]). This class includes the following parameters

* `staticInputValues`
* `maxTimeout`
* `maxResults`
* `firstResult`
* `order`
* `moreResultClasses`

This is used primarily in generated DAO classes ([[
SQLEP 1.2.0 DAO modelling]]).

###Session factory
Alongside the SQL Engine factory (described in [[Stacks Tutorial]]), there's a new SQL Session factory `SqlSessionFactory` ([[https://github.com/hudec/sql-processor/blob/master/sql-processor/src/main/java/org/sqlproc/engine/SqlSessionFactory.java]]). For every stack there's a special implementation

* JDBC - `JdbcSessionFactory`
* Spring - `SpringSessionFactory`
* Hibernate - `HibernateSessionFactory`

The primary goal is to simplify the API, main for generated DAO layer. Every DAO instance in fact requires two principal attributes

* SQL Engine Factory
* SQL Session Factory

The usage can be seen in the sample [[https://github.com/hudec/sql-processor/blob/master/sql-samples/simple-jdbc-crud/src/main/java/org/sqlproc/sample/simple/Main.java]].


 