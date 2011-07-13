##Introduction
SQL Processor plugin serves to making MetaStatements given to SQL Processor. For this purpose plugin has disposal extensive validations and support for word proposal and templates. Plugin offers significant benefit of online validation againt POJO classes and DB tables (views). This combination brings to quick work and check statements without runtime validation on SQL Processor. Mistakes have been better finded and fixed. Plugin associates file with `qry` extentions.

Plugin needs for correct working 2 types of files - definition file (`definitions.qry`) and statement file (`statements.qry'). Both files must be placed in same directory in Eclipse project (see picture).

![Basic plugin](plugin-001.png)

* Definition file (in this case `defx.qry`) is determinate only for SQL Processor plugin. Here are put basic settings for validation and proposal.
* Statements file (in this case `tests.qry`) is describe definitions for SQL statements. This file will be executed by SQL Processor.

## Instalation
Installation instructions are detailed described in [[Coding-Standards]]

## Configuration
Revolving functions work only when POJO's and JDBC driver are into classpath actually workspace. JDBC driver can be added as `Classpath Variable` (Window - Preferences - Java - Build Path - Classpath Variables). In Eclipse project this variable can be used in classpath (Properties - Java Build Path - Libraries).

Syntax coloring should be changed in plugin properties (Properties - ProcessorDsl - Syntax Coloring).


## Using
Plugin is associated with `.qry` extention files. It works with 2 specific files - definitions.qry (def.qry) and statements.qry. Both files must be into same directory into Eclipse project. Into definition file are specified:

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

### Pojos
Pojo defines POJO class on classpath, example:

```
pojo person org.sqlproc.engine.model.Person;
pojo person_form org.sqlproc.engine.form.PersonForm;
```

### IdentifierUsages
IdentifierUsage defines identifier pojo dependency in MetaStatement (dynamic input values usage), example:

```
ident FORM_BASIC person;
```

### ConstantUsages
ConstantUsage defines constant pojo dependency in MetaStatement (static imput values usage), example:

```
const SQL_EXT_BASIC person_form;
```

### ColumnUsages
ColumnUsage defines mapping rule pojo dependency in MetaStatement (implicit mapping rules), example:

```
col BASIC person;
```

### MappingUsages
MappingUsage defines mapping rule pojo dependency in MetaStatement (explicit mapping rules), example:

```
out SQL_EXT_BASIC person;
```

### TableDefinitions
TableDefinition defines DB table (view), example:

```
table person PERSON;
```

### TableUsages
TableUsage defines dependency between MetaStatement and TableDefinition, example:

```
dbcol ANSI_BASIC person prefix p;
dbcol SQL_EXT_BASIC person;
```

Prefix is necessary parameter.

## MetaStatements
MetaStatements are defined in statement file. Plugin needs definition file for validation and prososal MetaStatements. There are specified same directives:

* `%` - defined table (view) column
* `%%` - defined table (view)
* commentary - JAVA defined commentary (`//` or `/**/`), don't use into MetaStatement definition

```
// META SQL query
SQL_EXT_BASIC(QRY)=
  select %ID, $-name.first first, :+name.last last
  from %%PERSON
  where 1=1
  order by %ID
;

/*
 * META SQL query with prefix
 */
ANSI_BASIC(QRY)=
  select %p.ID, %p.NAME_FIRST first, %p.NAME_LAST last, %p.SSN_NUMBER ssn, %p.SSN_COUNTRY country,
  %p.BIRTHDATE, %p.SEX, p.CREATEDDATE, %p.CREATEDBY, %p.LASTUPDATED, %p.LASTUPDATEDBY, %p.VERSION
  from %%PERSON p
  order by %p.ID
;
```
