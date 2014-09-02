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

<a name="simple-jmx-api"/> 
###Simple JMX interface
TODO
