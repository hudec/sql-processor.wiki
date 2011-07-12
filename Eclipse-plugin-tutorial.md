##Introduction
Plugin is supported for making SQL Processor statements. Fundamental properties are:

* proposal worlds
* validation
* highlighting
* templates
* outline
* resolving POJO's
* resolving DB usages (tables, views)

## Instalation
For correct function SQL Processor Plugin needs `Eclipse 3.7 (INDIGO)` and `Xtext SDK 2.0.0` plugin. SQL Processor Plugin (files `org.sqlproc.dsl.grammar-x.x.x-SNAPSHOT.jar` and `org.sqlproc.dsl.ui-x.x.x-SNAPSHOT.jar`) could be copy into `dropin` addressary.

## Configuration
Revolving functions work only when POJO's and JDBC driver are into classpath actually workspace. JDBC driver can be added as `Classpath Variable` (Window - Preferences - Java - Build Path - Classpath Variables). In Eclipse project this variable can be used in classpath (Properties - Java Build Path - Libraries).

## Using
Plugin is associated with `.qry` extention files. It works with 2 specific files - definition.qry (def.qry) and statements.qry. Both files must be into same addresary into Eclipse project. Into definition file are defined:

* Properties
* Pojos
* IdentifierUsages
* ConstantUsages
* ColumnUsages
* MappingUsages
* TableDefinitions
* TableUsages

SQL Processor core isn't requried definition file, this is necessary only for plugin.
 
Into statements file is defined MetaStatements.

### Properties
Properties describe plugin resolving configuration, here is example:
```
resolve references ON;
database online ON;
database driver oracle.jdbc.OracleDriver;
database url jdbc:oracle:thin:@127.0.0.1:1521:xe;
database username sql;
database password sql;
database schema sql;
```

* resolve references ON | OFF - resolving POJO's (when it's not defined, value is OFF)
* database online ON | OFF - resolving DB usages (when it's not defined, value is OFF)
* database schema - necessary parameter

There properties are suitable set on starting editation definition file. When all DB properties aren't setted, should be database offline (`database online OFF;`).   

TODO ;)