## SQL Processor - Data Driven Queries / [[Tutorials]]

The **SQL Processor (SQLP)** is an engine producing the ANSI SQL statements and providing their execution without the necessity to write Java plumbing code related to the ORM or JDBC API. The input to the SQL Processor is

* a **search form** (or a question form or the **input values**), which is just a POJO. Typically this form is seeded by an end user in a presentation layer of a web application.
* a **META SQL** query or statement, which is an enhanced ANSI SQL statement. This enhancement is defined in ANTLR based grammar. All the META SQL statements are defined in the meta statements file.
* an **output mapping rule**, which is a mapping prescription from an SQL query result to the Java output classes values. This prescription syntax is again defined in ANTLR based grammar. All the mapping rules are also defined in the meta statements file. 

Based on the inputs the final SQL query/statement is generated. The parameters are bounded and finally this query/statement is executed. This process is known as a **Data Driven Query**. The binding of the input values is done using the Reflection API, without any Java plumbing code. The output of the SQL Processor is

* a list of **result class** instances (or data transfer objects or the **output values**). Each result class instance is created using the Reflection API, again without any Java plumbing code. 

The **SQL Processor Eclipse Plugin (SQLEP)** enables smart edition of the SQL Processor (SQLP) artifacts, POJO and DAO modelling and SQLP artifacts generation based on DB model (including all META SQL statements, POJO and DAO Java code).

**This site is primarily dedicated to the SQLP. The SQLEP can found at https://github.com/hudec/sql-processor-eclipse/wiki.**

###Available resources
The SQL Processor is available from the next Maven repos:

* [[https://oss.sonatype.org/content/groups/public/org/sqlproc/]]
* [[http://repo2.maven.org/maven2/org/sqlproc/]]

The SQL Processor Javadoc is available at

* [[http://sql-processor.org/javadoc/2.2.1/core/index.html]]
* [[http://sql-processor.org/javadoc/2.2.1/hibernate/index.html]]
* [[http://sql-processor.org/javadoc/2.2.1/spring/index.html]]

###More resources
* The primary SQL Processor site can be found at [[http://sql-processor.org/]]
* All the Tutorials and the Reference Guide can be found at [[Tutorials]]
* Continuous integration at [[https://buildhive.cloudbees.com/job/hudec/job/sql-processor/]]

## News

### June 3rd, 2013 (Updated)

The new tutorial [[SQLP 2.2.1 and SQLEP 1.7 Tutorial]] is ready.

### May 31th, 2013 - Version 2.2.1

The SQLP version 2.2.1 is ready and released. More details can be found in the upcoming [[SQLP 2.2.1 and SQLEP 1.7 Tutorial]].

### May 15th, 2013 (Updated)

The new tutorial [[SQLP 2.2.0 and SQLEP 1.6 Tutorial]] is ready.

### May 10th, 2013 - Version 2.2.0

The SQLP version 2.2.0 is ready and released. The main goals are

* new SQL operators `::=` and `$$=`. For more info please see [[https://github.com/hudec/sql-processor/blob/master/sql-processor/src/test/java/org/sqlproc/engine/impl/TestOperators.java]].
* updated simple samples for dynamic SQL operator usage
* updated simple samples for enumerations usage (generated based on check column constraints using SQLEP 1.6.0)

More details can be found in the upcoming [[SQLP 2.2.0 and SQLEP 1.6 Tutorial]].

### April 13th, 2013

The new tutorial [[SQLP 2.1.1 and SQLEP 1.5 Tutorial]] is ready.

### April 10th, 2013

The SQLP and SQLEP code and sites have been split 
* SQLP [[https://github.com/hudec/sql-processor]]
* SQLEP [[https://github.com/hudec/sql-processor-eclipse]]

### April 9th, 2013 - Version 2.1.1

The SQLP version 2.1.1 is ready and released. This version is primarily devoted to the SQLEP 1.5.0. More details can be found in the upcoming [[SQLP 2.1.1 and SQLEP 1.5 Tutorial]].

### March 21th, 2013

The tutorial [[SQLP 2.1 and SQLEP 1.4 Tutorial]] is ready.

### March 16th, 2013 - Version 2.1.0

The SQLP 2.1.0 and SQLEP 1.4.0 are ready. More details can be found in the upcoming [[SQLP 2.1 and SQLEP 1.4 Tutorial]]. 

The SQLEP can be downloaded from P2 repository or directly from 

* [[http://sql-processor.org/plugins/org.sqlproc.dsl-1.4.0.jar]]
* [[http://sql-processor.org/plugins/org.sqlproc.dsl.ui-1.4.0.jar]]

### February 16th, 2013 - new SQLEP 1.3.1

The SQLEP 1.3.1 is ready. More details can be found in [[SQLEP 1.3.1 Tutorial]]. The SQLEP can be downloaded from P2 repository or directly from 

* [[http://sql-processor.org/plugins/org.sqlproc.dsl-1.3.1.jar]]
* [[http://sql-processor.org/plugins/org.sqlproc.dsl.ui-1.3.1.jar]]

### February 3rd, 2013 - Version 2.0.0

The SQLP 2.0.0 and SQLEP 1.3.0 are ready. This version is not backward compatible. All tutorials have been rewritten. More details can be found in [[SQLP 2.0 and SQLEP 1.3 Tutorial]]. 

The SQLEP can be downloaded from P2 repository or directly from 

* [[http://sql-processor.org/plugins/org.sqlproc.dsl-1.3.0.jar]]
* [[http://sql-processor.org/plugins/org.sqlproc.dsl.ui-1.3.0.jar]]

### January 26th, 2013 - new SQLEP and SQLP snapshots

The SQLP 2.0.0 and SQLEP 1.3.0 snapshots are ready. This version is not backward compatible. The main goals are

* the unified grammar
* the simplified terminology

The SQLEP can be downloaded directly from 

* [[http://sql-processor.org/plugins/org.sqlproc.dsl-1.3.0-SNAPSHOT.jar]]
* [[http://sql-processor.org/plugins/org.sqlproc.dsl.ui-1.3.0-SNAPSHOT.jar]]

More details can be found in [[SQLP 2.0 and SQLEP 1.3 Tutorial]]. 

### January 14th, 2013 - updated Tutorials

* [[SQLEP 1.2.x Changes Tutorial]] - changes and improvements in SQLEP version 1.2.0
* [[SQLEP 1.2.x META SQL generation]] - META SQL statements generation based on DB model
* [[SQLEP 1.2.x DAO modelling]] - DAO modelling and source code generation
* [[SQLP 1.9.x Changes Tutorial]] - changes and improvements in SQLP version 1.9.0

The SQLEP version 1.2.2 is ready and can be for **the first time installed from P2 repository** [[http://sql-processor.org/plugins/releases/]].

### January 11th, 2013 - Version 1.9.1

The SQLP version 1.9.1 is ready and released. At the same time the SQLEP version 1.2.1 is ready and released. The plugin can be downloaded from 

* [[http://sql-processor.org/plugins/org.sqlproc.dsl-1.2.1.jar]]
* [[http://sql-processor.org/plugins/org.sqlproc.dsl.ui-1.2.1.jar]]

New features

* simple batch support
* compound indexes
* SqlSession as an optional parameter in DAO

This is primarily a fix release. Minor changes are going to be described in upcoming tutorials.

### January 5th, 2013 - new Tutorials

* [[SQLEP 1.2.x Changes Tutorial]] - changes and improvements in SQLEP version 1.2.0
* [[SQLEP 1.2.x META SQL generation]] - META SQL statements generation based on DB model
* [[SQLEP 1.2.x DAO modelling]] - DAO modelling and source code generation
* [[SQLEP 1.2.x DAO generation]] - DAO model generation based on DB model
* [[SQLP 1.9.x Changes Tutorial]] - changes and improvements in SQLP version 1.9.0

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

### The older news can be found at [[Older News]]
