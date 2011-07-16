##Introduction
SQL Processor plugin enables smart edition of the SQL Processor artifacts (the META SQL statements and so on). It works in a very simple fashion. After the installation (please see [[Coding-Standards]]) every file with the extension `qry` is associated with this smart editor. The basic picture of this editor activated in STS is the next one:

[[plugin-001.png]]

It is based on the [Xtext](http://www.eclipse.org/Xtext/) and offers all its advanced features, like syntax coloring, code completion, outline, validation and so on. <br>
The Xtext based grammar is more advanced compared to the ANTLR based grammar used in the runtime. To prevent the runtime errors due to this restriction, the rule of thumb is to put all advanced artifacts into a separate file. For example, we can use the next two files 

* `statements.qry` contains the standard SQL Processor artifacts (**runtime artifacts**), as they are described in [[Meta SQL Statements]]. This file is used in the runtime, as it's described in [[Simple Tutorial]] for example.
* `definitions.qry` contains only artifacts (**control artifacts**), which are used by the SQL Processor plugin itself. In fact they are control directives, which help the Eclipse plugin to model the relationships between the runtime artifacts.

##The POJOs 
The POJO beans (input forms or result classes) used in the runtime artifacts can be processed in a couple of ways:

* the dynamic input values validation
* the dynamic input values code completion
* the static input values validation
* the static input values code completion
* the implicit output values validation
* the implicit output values code completion
* the explicit output values validation
* the explicit output values code completion

To enable these features, the following directive should be declared
```
resolve references ON;
```

Next, all input forms and result classes should be defined. For example, let's take the sample used in the Wiki tutorials ([[https://github.com/hudec/sql-processor/tree/master/sql-samples/simple-jdbc]]). The following snippet lists all POJO beans used in this sample:

```
pojo person org.sqlproc.sample.simple.model.Person;
pojo contact org.sqlproc.sample.simple.model.Contact;
pojo media org.sqlproc.sample.simple.model.Media;
...
```

These definitions contain 3 columns

* `pojo` is a keyword
* the symbolic name of the POJO used in the next definitions
* the full Java class name of the POJO. All the classes should be on the classpath of any project opened in the Eclipse/STS IDE.

Next, to enable the dynamic input values (=identifiers) processing, they should be defined, like in the following snippet:

```
ident ALL_PEOPLE person;
ident LIKE_PEOPLE person;
ident INSERT_PERSON person;
...
```

These definitions contain 3 columns

* `ident` is a keyword
* the name of the META SQL statement (the runtime artifact)
* the symbolic name of the POJO (previously defined)

As a result, the validation of all dynamic input values in the META SQL statements (`ALL_PEOPLE`, `LIKE_PEOPLE` and `INSERT_PERSON`) is activated. It can be seen in the following picture, where the dynamic input value `id1` is not a attribute in the POJO `org.sqlproc.sample.simple.model.Person`:

[[plugin-002.png]]

Similarly the code completion is activated. When we press a CTRL-Space after a `:` control character, a list of all attributes in the POJO `org.sqlproc.sample.simple.model.Person` is offered.














TODO

Revolving functions work only when POJO's and JDBC driver are into classpath actually workspace. JDBC driver can be added as `Classpath Variable` (Window - Preferences - Java - Build Path - Classpath Variables). In Eclipse project this variable can be used in classpath (Properties - Java Build Path - Libraries).

Syntax coloring should be changed in plugin properties (Properties - ProcessorDsl - Syntax Coloring).


## Definition file
Definition file contains several properties, which plugin needs for extention functions as validation, proposal, templates and resolving. It's defined several attributes: 

* Properties
* Pojos
* IdentifierUsages
* ConstantUsages
* ColumnUsages
* MappingUsages
* TableDefinitions
* TableUsages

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

### Directives
Plugin defines new directives, which can be used in SQL Processor files: 

* `%` - defined table (view) column (used only for statement file)
* `%%` - defined table (view) (used only for statement file)
* commentary - JAVA defined commentary (`//` or `/**/`), don't use into MetaStatement definition

## A simple usage
Before reading this article, install and configure plugin (see captions Installation and Configuration).

We'd like to have a list of people in this table. The result class is again the Java class `Person`. The META SQL query with the name `FIND_PEOPLE`. First we write empty statements in the meta statements file `statements.qry`:
```
FIND_PEOPLE(QRY)=
;

FIND_PEOPLE(OUT)=
  id birthDate createdDate createdBy lastUpdated lastUpdatedBy version first last
;
```

Now we define attributes in `definitions.qry` (attribute `database online` can be `OFF` before that all database attributes are set):

```
resolve references ON; 
database online ON;
database driver oracle.jdbc.OracleDriver;
database url jdbc:oracle:thin:@127.0.0.1:1521:xe;
database username sql;
database password sql;
//database schema sql;

pojo person org.sqlproc.engine.model.Person;

ident FIND_PEOPLE person;

col FIND_PEOPLE person;

out FIND_PEOPLE person;

table person PERSON;

dbcol FIND_PEOPLE person;
```

The definition file is actually finished, we can changed the meta statement file, we put cursor after term `FIND_PEOPLE(QRY)=` and press `Ctrl+Space`. We show same templates and we use select CRUD statement, the result is:

```
FIND_PEOPLE(QRY)=
    select ID @id, BIRTHDATE @birthdate, CREATEDDATE @createddate, CREATEDBY @createdby, LASTUPDATED @lastupdated, LASTUPDATEDBY @lastupdatedby, VERSION @version, NAME_FIRST @nameFirst, NAME_LAST @nameLast
    from PERSON
    {= where
  {& ID = :id}
  {& BIRTHDATE = :birthdate}
  {& CREATEDDATE = :createddate}
  {& CREATEDBY = :createdby}
  {& LASTUPDATED = :lastupdated}
  {& LASTUPDATEDBY = :lastupdatedby}
  {& VERSION = :version}
  {& NAME_FIRST = :nameFirst}
  {& NAME_LAST = :nameLast}
    }

FIND_PEOPLE(OUT)=
  id birthDate createdDate createdBy lastUpdated lastUpdatedBy version first last
;
```

Same fields can invalid, on there field plugin propose correct value. After fixing we can added table (view) and column validation and `statemets.qry` looks:

```
FIND_PEOPLE(QRY)=
    select %ID @id, %BIRTHDATE @birthDate, %CREATEDDATE @createdDate, %CREATEDBY @createdBy, %LASTUPDATED @lastUpdated, %LASTUPDATEDBY @lastUpdatedBy, %VERSION @version, %NAME_FIRST @first, %NAME_LAST @last
    from %%PERSON
    {= where
  {& %ID = :id}
  {& %BIRTHDATE = :birthDate}
  {& %CREATEDDATE = :createdDate}
  {& %CREATEDBY = :createdDy}
  {& %LASTUPDATED = :lastUpdated}
  {& %LASTUPDATEDBY = :lastUpdatedBy}
  {& %VERSION = :version}
  {& %NAME_FIRST = :first}
  {& %NAME_LAST = :last}
    }

FIND_PEOPLE(OUT)=
  id birthDate createdDate createdBy lastUpdated lastUpdatedBy version first last
;
``` 

In this way we may added and changed statements by tutorials [[Simple Tutorial]], [[CRUD Tutorial]] and more.

## Problems
**Remember - definitions and statements file must be in same directory.**

##### Plugin doesn't resolve POJO's.
* check Java class is in actually project or class is in dependency jar
* check `resolve references` attribute in definition file
* change `resolve references OFF` and back to `resolve references ON`

##### Plugin doesn't resolve DB usages.
* check DB is online and account isn't locked
* check JDBC driver (see caption Configuration)
* check database attributes are right in definition file
* check `database online` attribute in definition file
* change `database online OFF` and back to `database online ON`
