###Introduction
The new features of the SQL Processor (SQLP) version **2.3.3** are

* [dynamic META SQL statements (redefinition of static ones in the runtime)](#dynamic-meta-sql)<br>
* [simple JMX interface for new dynamic behaviour in the runtime](#simple-jmx-api)<br>


<a name="dynamic-meta-sql"/> 
###Dynamic META SQL statements
All META SQL statements in `statements.qry` or other META statements files are loaded into SQLP during the application start-up. These statements are static ones. In the runtime they can't be changed. The part of their initialization is the parsing process (using the ANTLR grammar) and instances of the [SQL Engines](https://github.com/hudec/sql-processor/blob/master/sql-processor/src/main/java/org/sqlproc/engine/SqlEngine.java) establishment. The responsible class for this is the [SQL Engine Factory](https://github.com/hudec/sql-processor/blob/master/sql-processor/src/main/java/org/sqlproc/engine/SqlEngineFactory.java), mainly the methods

    SqlQueryEngine getQueryEngine(String name)
    SqlCrudEngine getCrudEngine(String name)
    SqlProcedureEngine getProcedureEngine(String name)

To enable a more dynamic behaviour of the SQLP in the runtime, the new API has been introduced in the [SQL Engine Factory](https://github.com/hudec/sql-processor/blob/master/sql-processor/src/main/java/org/sqlproc/engine/SqlEngineFactory.java)

    SqlQueryEngine getDynamicQueryEngine(String name, String sqlStatement)
    SqlCrudEngine getDynamicCrudEngine(String name, String sqlStatement)
    SqlProcedureEngine getDynamicProcedureEngine(String name, String sqlStatement)

The first parameter is the name of the META SQL statement and the second parameter is the new redefined META SQL statement itself. Only the existing statements can be redefined in this way. After the method invocation 

* the original related static META statement is suppressed
* a new META SQL statement is parsed and a new instance of the [SQL Engines](https://github.com/hudec/sql-processor/blob/master/sql-processor/src/main/java/org/sqlproc/engine/SqlEngine.java) is established

To revert this change, the new API can be used

    SqlQueryEngine getStaticQueryEngine(String name)
    SqlCrudEngine getStaticCrudEngine(String name)
    SqlProcedureEngine getStaticProcedureEngine(String name)

It can be seen in the [Simple Sample based on HSQLDB](https://github.com/hudec/sql-processor/blob/master/simple-samples/simple-hsqldb/src/main/java/org/sample/Main.java).

Here the method 

    public void modifyPersonUpdate(boolean dynamic)

is used to redefine the META SQL statement `SQL_UPDATE_PERSON`. In this redefined statement the birth day is set to NULL.

<a name="simple-jmx-api"/> 
###Simple JMX interface
TODO
