The SQL Processor (SQLP) is the runtime engine processing the META SQL statements. The SQL Processor Eclipse Plugin (SQLEP) enables smart edition of the SQLP artifacts including the META SQL statements. Next you can find a tutorial, how to setup a simple JDBC application using SQLP and SQLEP in a couple of minutes. 

###1. IDE Setup
How to setup the IDE can be found at [[IDE Setup and Coding Standards]].

###2. Project creation
There are two Maven archetypes, we can use to establish the basic application infrastructure - one for JDBC stack and one for Spring stack (for more info please see [[Stacks Tutorial]]). Next we are going to create the simple JDBC application:

    mvn archetype:generate -DarchetypeGroupId=org.sqlproc -DarchetypeArtifactId=sqlproc-archetype-simple-jdbc -DgroupId=org.sample -DartifactId=simple -Dversion=1.0-SNAPSHOT -Dpackage=org.sample -DarchetypeVersion=1.9.1

Of course, the supplied values can be changed based on the target application. For more info regarding the Maven archetypes, please see [[http://maven.apache.org/archetype/maven-archetype-plugin/]].

###3. IDE usage
Next we should import the created **simple** application as a Maven Project into IDE (STS). The basic layout is the next one

[[10min-1.png]]

The key resources are

* `definitions.qry` - control directives
* `pojo.qry` - POJO model generated from DB layout
* `dao.qry` - DAO model generated from DB layout
* `statements.qry` - META SQL statements generated from DB layout

Because this application is running on top of the HSQLDB database, the DB layout is established using the DDL script `hsqldb.ddl`.

