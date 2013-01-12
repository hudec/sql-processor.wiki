## SQL Processor - Data Driven Queries

The **SQL Processor (SQLP)** is an engine producing the ANSI SQL statements and providing their execution without the necessity to write Java plumbing code related to the ORM or JDBC API. The input to the SQL Processor is

* a **search form** (or a question form or the **input values**), which is just a POJO. Typically this form is seeded by an end user in a presentation layer of a web application.
* a **META SQL** query or statement, which is an enhanced ANSI SQL statement. This enhancement is defined in ANTLR based grammar. All the META SQL statements are defined in the meta statements file.
* an **output mapping rule**, which is a mapping prescription from an SQL query result to the Java output classes values. This prescription syntax is again defined in ANTLR based grammar. All the mapping rules are also defined in the meta statements file. 

Based on the inputs the final SQL query/statement is generated. The parameters are bounded and finally this query/statement is executed. This process is known as a **Data Driven Query**. The binding of the input values is done using the Reflection API, without any Java plumbing code. The output of the SQL Processor is

* a list of **result class** instances (or data transfer objects or the **output values**). Each result class instance is created using the Reflection API, again without any Java plumbing code. 

The **SQL Processor Eclipse Plugin (SQLEP)** enables smart edition of the SQL Processor (SQLP) artifacts, POJO and DAO modelling and SQLP artifacts generation based on DB model (including all META SQL statements, POJO and DAO Java code).

###Available resources
The SQL Processor is available from the next Maven repos:

* [[https://oss.sonatype.org/content/groups/public/org/sqlproc/]]
* [[http://repo2.maven.org/maven2/org/sqlproc/]]

The SQL Processor Javadoc is available at

* [[http://sql-processor.org/javadoc/1.9.1/core/index.html]]
* [[http://sql-processor.org/javadoc/1.9.1/hibernate/index.html]]
* [[http://sql-processor.org/javadoc/1.9.1/spring/index.html]]

The SQL Processor Eclipse Plugin is available from the next P2 repos:
* [[http://sql-processor.org/plugins/milestones/]]
* [[http://sql-processor.org/plugins/releases/]] - available soon

###[[Tutorials]]
* [[10 minutes Tutorial]] - new SQLP 1.9.0 smart features
* [[Simple Tutorial]] - an introduction to the SQL Processor and a simple usage demo
* [[CRUD Tutorial]] - a simple CRUD usage demo
* [[Associations Tutorial]] - a simple associations usage demo
* [[Inheritance Tutorial]] - a simple inheritance (table per subclass) usage demo
* [[More Inheritance Tutorial]] - a simple inheritance (table per class hierarchy) usage demo
* [[Custom Types Tutorial]] - a simple custom types usage demo
* [[Stored Procedures Tutorial]] - a simple stored procedures usage demo
* [[Coding Standards]] - coding standards for Eclipse IDE
* [[Catalog (JPA) Sample]] - a simple web application on top of JPA and Hibernate ORM
* [[Catalog (Hibernate) Sample]] - a simple web application on top of Hibernate ORM
* [[Catalog (Spring) Sample]] - a simple web application on top of Spring DAO
* [[Advanced Catalog (Spring) Sample]] - a simple web application presents the second level cache usage and the SQL Processor execution statistics 

###The Reference Guide

* [[Stacks Tutorial]] - overview of the SQL Processor collaborators (JDBC, Hibernate, Spring)
* [[Basic META SQL]] -  the META SQL grammar and its usage
* [[Advanced META SQL]] - more advanced META SQL usage
* [[Input values]] - the dynamic/static input values and their META types
* [[Mapping rules]] - the mapping rules grammar and its usage
* [[Output values]] - the output values and their META types
* [[Enumerations]] - the enumeration based input/output values
* [[Optional features]] - the optional features
* [[Plugin mechanism]] - the plugins to alter the implementation
* [[Meta SQL Statements]] - the artifacts definition in the meta statements file
* [[Using the API]] - the primary SQL Processor contracts
* [[Perform a new release]] - HOWTO perform a new SQL Processor release
* [[SQLP 1.9.0 Changes Tutorial]] - changes and improvements in SQLP version 1.9.0
* [[SQLP Archetypes]] - Maven archetypes to speed up development

###The Eclipse Plugin (SQLEP) Tutorials

* [[SQLEP 1.1.0 Basic Tutorial]] - it enables smart artifacts definition/writing
* [[SQLEP 1.1.0 POJO modelling]] - POJO modelling and source code generation
* [[SQLEP 1.1.0 POJO generation]] - POJO model generation based on DB model
* [[SQLEP 1.2.0 Changes Tutorial]] - changes and improvements in SQLEP version 1.2.0
* [[SQLEP 1.2.0 META SQL generation]] - META SQL statements generation based on DB model
* [[SQLEP 1.2.0 DAO modelling]] - DAO modelling and source code generation
* [[SQLEP 1.2.0 DAO generation]] - DAO model generation based on DB model

## News

### January 11th, 2013 - Version 1.9.1

The SQLP version 1.9.1 is ready and released. At the same time the SQLEP version 1.2.1 is ready and released. The plugin can be downloaded from 

* [[http://sql-processor.org/plugins/org.sqlproc.dsl-1.2.1.jar]]
* [[http://sql-processor.org/plugins/org.sqlproc.dsl.ui-1.2.1.jar]]

This is primarily a fix release. Minor changes are going to be described in upcoming tutorials.

### January 5th, 2013 - new Tutorials

* [[SQLEP 1.2.0 Changes Tutorial]] - changes and improvements in SQLEP version 1.2.0
* [[SQLEP 1.2.0 META SQL generation]] - META SQL statements generation based on DB model
* [[SQLEP 1.2.0 DAO modelling]] - DAO modelling and source code generation
* [[SQLEP 1.2.0 DAO generation]] - DAO model generation based on DB model
* [[SQLP 1.9.0 Changes Tutorial]] - changes and improvements in SQLP version 1.9.0

### January 1st, 2013 - Version 1.9.0

The SQLP version 1.9.0 is ready and released. At the same time the SQLEP version 1.2.0 is ready and released. The plugin can be downloaded from 

* [[http://sql-processor.org/plugins/org.sqlproc.dsl-1.2.0.jar]]
* [[http://sql-processor.org/plugins/org.sqlproc.dsl.ui-1.2.0.jar]]

The key new features are

* META SQL generation based on DB model
* DAO modelling and source code generation based on DB model
* Maven Archetypes for simple applications (JDBC and Spring stack)
* the improved way, how to write META SQL control directives 
* much more new features are going to be described in upcoming tutorials

The advanced samples present most new features 

* [[https://github.com/hudec/sql-processor/tree/master/sql-samples/simple-jdbc-crud]]
* [[https://github.com/hudec/sql-processor/tree/master/sql-samples/simple-jdbc-dao]]

### November 30th, 2012 - new SQLEP and SQLP snapshots

The new features can be seen in the sample [[https://github.com/hudec/sql-processor/blob/master/sql-samples/simple-jdbc-crud/src/main/resources/statements.qry]]

* control directives can be defined directly in the statement context
    * ident, identx, const, constx, col, colx, out, outx, dbcol
* optional features can be defined directly in the statement context
* SQL statement like "xx%" support
* improved advanced CRUD templates

### November 19th, 2012 - Eclipse plugin 1.2.0

The upcoming SQL Processor Eclipse plugin 1.2.0 can be downloaded as binaries from

* [[http://sql-processor.org/plugins/org.sqlproc.dsl-1.2.0-SNAPSHOT.jar]]
* [[http://sql-processor.org/plugins/org.sqlproc.dsl.ui-1.2.0-SNAPSHOT.jar]]

This new plugin is going to be released as the SQL Processor 1.8.1. The new features are:

* DB can be created on the fly for the modelling purpose, control directives
    * database-ddl-create
    * database-ddl-drop
    * pojogen-generate-wrappers
* updated samples
    * [[https://github.com/hudec/sql-processor/tree/master/sql-samples/simple-jdbc-pojo]]
    * [[https://github.com/hudec/sql-processor/tree/master/sql-samples/simple-spring-pojo]]

### October 28th, 2012

There are new and upgraded tutorials describing the SQL Processor Eclipse plugin (SQLEP) 1.1.0

* [[Coding Standards]] - how to set up the IDE
* [[SQLEP 1.1.0 Basic Tutorial]] - it enables smart artifacts definition/writing
* [[SQLEP 1.1.0 POJO modelling]] - POJO modelling and source code generation
* [[SQLEP 1.1.0 POJO generation]] - POJO model generation based on DB model

### October 21th, 2012 - Version 1.8.0

The version 1.8.0 is ready and released. The reasons to release it:

* compatibility with the Eclipse plugin 1.1.0
* Maven 3
* Libraries upgrade 
    * Hibernate 4.1.x (not compatible with Hibernate 3!)
    * Spring 3.1.x
    * Wicket 1.5.x (samples)
    * STS 3.0.x (dev)

### October 12th, 2012 - Eclipse plugin 1.1.0

The new SQL Processor Eclipse plugin 1.1.0 can be downloaded as binaries from

* [[http://sql-processor.org/plugins/org.sqlproc.dsl-1.1.0.jar]]
* [[http://sql-processor.org/plugins/org.sqlproc.dsl.ui-1.1.0.jar]]

For the new features please see [[SQLEP 1.1.0 POJO modelling]]

### September 12th, 2012 - Eclipse plugin 1.1.0

The upcoming SQL Processor Eclipse plugin 1.1.0 can be downloaded as binaries from

* [[http://sql-processor.org/plugins/org.sqlproc.dsl-1.1.0-SNAPSHOT.jar]]
* [[http://sql-processor.org/plugins/org.sqlproc.dsl.ui-1.1.0-SNAPSHOT.jar]]

For it's requirements please see [[Coding Standards]]. This new plugin is going to be released as the SQL Processor 1.8.0. The new features are:

* POJO modelling and source code generation
* POJO model generation based on DB model

The working sample is [[https://github.com/hudec/sql-processor/tree/master/sql-samples/simple-jdbc-pojo]].

### March 1st, 2012 - Version 1.7.1

The version 1.7.1 is ready and released. The new features are:

* DB2 is the 6th directly supported database
* MSSQL is the 7th directly supported database
* New tutorial [[Advanced Catalog (Spring) Sample]] for 

* * the second level cache usage
* * the SQL Processor (statements execution) statistics

### February 6th, 2012 - Version 1.7.0

The version 1.7.0 is ready and released. The new features are:

* Informix is the 5th directly supported database
* Plugin mechanism to enable more intrusive change of the SQL Processor behavior 
* Enable SQL hints like /*+ append */
* Improved Spring Catalog sample to demonstrate the second level cache usage
* Improved Spring Catalog sample to demonstrate the Javasimon statistics utilization
* Enable META type extensions like personId^^id

### February 5th, 2012 - Eclipse plugin 1.0.0

The SQL Processor Eclipse plugin 1.0.0 can be downloaded as binaries from

* [[http://sql-processor.org/plugins/org.sqlproc.dsl.grammar-1.0.0.jar]]
* [[http://sql-processor.org/plugins/org.sqlproc.dsl.ui-1.0.0.jar]]

The new features are:

* new **pojos**, **tables** and **upd-opt** templates

### The older news can be found at [[News]]
