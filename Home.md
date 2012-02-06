## SQL Processor - Data Driven Queries

The **SQL Processor** is an engine producing the ANSI SQL statements and providing their execution without the necessity to write Java plumbing code related to the ORM or JDBC API. The input to the SQL Processor is

* a **search form** (or a question form or the **input values**), which is just a POJO. Typically this form is seeded by an end user in a presentation layer of a web application.
* a **META SQL** query or statement, which is an enhanced ANSI SQL statement. This enhancement is defined in ANTLR based grammar. All the META SQL statements are defined in the meta statements file.
* an **output mapping rule**, which is a mapping prescription from an SQL query result to the Java output classes values. This prescription syntax is again defined in ANTLR based grammar. All the mapping rules are also defined in the meta statements file. 

Based on the inputs the final SQL query/statement is generated. The parameters are bounded and finally this query/statement is executed. This process is known as a **Data Driven Query**. The binding of the input values is done using the Reflection API, without any Java plumbing code. The output of the SQL Processor is

* a list of **result class** instances (or data transfer objects or the **output values**). Each result class instance is created using the Reflection API, again without any Java plumbing code. 

###Available resources
The SQL Processor is available from the next Maven repos:

* [[https://oss.sonatype.org/content/groups/public/org/sqlproc/]]
* [[http://repo2.maven.org/maven2/org/sqlproc/]]

The SQL Processor Javadoc is available at

* [[http://hudec.github.com/javadoc/1.7.0/core/index.html]]
* [[http://hudec.github.com/javadoc/1.7.0/hibernate/index.html]]
* [[http://hudec.github.com/javadoc/1.7.0/spring/index.html]]

###Tutorials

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

###The Reference Guide

* [[Stacks Tutorial]] - overview of the SQL Processor collaborators (JDBC, Hibernate, Spring)
* [[Basic META SQL]] -  the META SQL grammar and its usage
* [[Advanced META SQL]] - more advanced META SQL usage
* [[Input values]] - the dynamic/static input values and their META types
* [[Mapping rules]] - the mapping rules grammar and its usage
* [[Output values]] - the output values and their META types
* [[Enumerations]] - the enumeration based input/output values
* [[Optional features]] - the optional features
* [[Meta SQL Statements]] - the artifacts definition in the meta statements file
* [[Using the API]] - the primary SQL Processor contracts
* [[Eclipse plugin tutorial]] - it enables smart artifacts definition/writing
* [[Perform a new relase]] - HOWTO perfom a new SQL Processor release

## News

**Next couple of months I'm working on rather a big project. So the current issues are going to be postponed.**


### February 5th, 2012 - Eclipse plugin 1.0.0

The SQL Processor Eclipse plugin 1.0.0 can be downloaded as binaries from

* [[http://sql-processor.org/plugins/org.sqlproc.dsl.grammar-1.0.0.jar]]
* [[http://sql-processor.org/plugins/org.sqlproc.dsl.ui-1.0.0.jar]]

### October 22th, 2011 - Version 1.6.2

The version 1.6.2 is ready and released. The new features are:

* PostgreSQL is the 4th directly supported database
* SqlPropertiesLoader is going to be deprecated
* the minor fixes

### September 24th, 2011 - Version 1.6.1

The version 1.6.1 is ready and released. The new features are:

* improved one-to-many and many-to-many left joins handling
* enabled * in SELECT - please see [[https://github.com/hudec/sql-processor/issues/46]]

### August 5th, 2011 - Eclipse plugin BETA-2

The SQL Processor Eclipse plugin BETA-2 can be downloaded as binaries from

* [[http://sql-processor.org/plugins/org.sqlproc.dsl.grammar-0.9.2-SNAPSHOT.jar]]
* [[http://sql-processor.org/plugins/org.sqlproc.dsl.ui-0.9.2-SNAPSHOT.jar]]

### July 13th, 2011 - Eclipse plugin BETA-1

The SQL Processor Eclipse plugin BETA-1 can be downloaded as binaries from

* [[http://sql-processor.org/plugins/org.sqlproc.dsl.grammar-0.9.1-SNAPSHOT.jar]]
* [[http://sql-processor.org/plugins/org.sqlproc.dsl.ui-0.9.1-SNAPSHOT.jar]]

Regarding the tutorial please see [[Eclipse plugin tutorial]].

### July 7th, 2011 - Version 1.6.0

The version 1.6.0 is ready and released. The new features are:

* **Due to a new style of the SQL Processor artifacts (Meta SQL statements and so on) definition, all Wiki tutorials have been rewritten**.
* new ANTLR grammar common for the SQL Processor artifacts (used in the runtime) aligned with new Xtext grammar used for their smart edition (used by the Eclipse plugin), please see the tutorial [[Meta SQL Statements]]
* new SQL Processor Eclipse plugin in Beta version (requires Xtext 2.0), please see the tutorial [[Eclipse plugin tutorial]]
* minor fixes, please see the issues for the Milestone 1.6

### May 28th, 2011 - Version 1.5.0

The version 1.5.0 is ready and released. The new features are:

* the possibility to call the stored procedures, please see the tutorial [[Stored Procedures Tutorial]]
* new ANTLR grammar common for the META SQL statements, the mapping rules and the optional features (=the SQL Processor artifacts)
* new SQL Processor artifacts loader based on the new grammar, please see the tutorial [[Meta SQL Statements]]

### April 13th, 2011 - Migration to GitHub

The migration of the SQL Processor from [[http://code.google.com/p/sql-processor/]] has been finished.

### April 10th, 2011 - Version 1.4.2

The version 1.4.2 is ready and released. The only new feature is that it's released from the GIT repo.
