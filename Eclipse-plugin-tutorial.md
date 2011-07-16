##Introduction
SQL Processor plugin enables smart edition of the SQL Processor artifacts (the META SQL statements and so on). It works in a very simple fashion. After the installation (please see [[Coding-Standards]]) every file with the extension `qry` is associated with this smart editor. The basic picture of this editor activated in STS is the next one:

![Basic plugin](plugin-001.png)

It is based on the Xtext and offers all its advanced features, like syntax coloring, code completion, outline, validation and so on. <br>
The Xtext based grammar is more advanced compared to the ANTLR based grammar used in the runtime. To prevent the runtime errors due to this restriction, the rule of thumb is to put all advanced directives into a separate file. For example, we can use the next two files 

* `statements.qry` contains the standard SQL Processor artifacts, as they are described in [[Meta SQL Statements]]. This file is used in the runtime, as it's described in [[Simple Tutorial]] for example.
* `definitions.qry` contains only directives, which are used by the SQL Processor plugin itself.

## Instalation
Installation instructions are detailed described in [[Coding-Standards]]

## Configuration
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

Here is a simple example – we have a database table `PERSON` with the (ORACLE) layout.
```sql
CREATE TABLE PERSON (
  ID BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
  BIRTHDATE DATE NOT NULL,
  LASTUPDATED TIMESTAMP DEFAULT 0,
  LASTUPDATEDBY VARCHAR(50),
  CREATEDDATE TIMESTAMP DEFAULT 0,
  CREATEDBY VARCHAR(50),
  VERSION BIGINT NOT NULL,
  NAME_FIRST VARCHAR(100) NOT NULL,
  NAME_LAST VARCHAR(100) NOT NULL,
);
```

The related model is the Java class `Person`, which can be also used as a search form:
```java
package org.sqlproc.engine.model;

import java.math.BigInteger;
import java.util.Date;

public class Person {

    private Long id;
    private java.sql.Date birthDate;
    private Date createdDate;
    private String createdBy;
    private Date lastUpdated;
    private String lastUpdatedBy;
    private Long version;
    private String first;
    private String last;

    public Person() {
    }

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        if ((this.id != null) && !this.id.equals(id)) {
            throw new IllegalArgumentException("Not allowed to change the id property.");
        }

        this.id = id;
    }

    // workaround for HSQLDB, sequences return Integer
    public void setId(BigInteger id) {
        if ((this.id != null) && !this.id.equals(id)) {
            throw new IllegalArgumentException("Not allowed to change the id property.");
        }

        this.id = id.longValue();
    }

    public java.sql.Date getBirthDate() {
        return birthDate;
    }

    public void setBirthDate(java.sql.Date birthDate) {
        this.birthDate = birthDate;
    }

    public Date getCreatedDate() {
        return createdDate;
    }

    public void setCreatedDate(Date createdDate) {
        this.createdDate = createdDate;
    }

    public String getCreatedBy() {
        return createdBy;
    }

    public void setCreatedBy(String createdBy) {
        this.createdBy = createdBy;
    }

    public Date getLastUpdated() {
        return lastUpdated;
    }

    public void setLastUpdated(Date lastUpdated) {
        this.lastUpdated = lastUpdated;
    }

    public String getLastUpdatedBy() {
        return lastUpdatedBy;
    }

    public void setLastUpdatedBy(String lastUpdatedBy) {
        this.lastUpdatedBy = lastUpdatedBy;
    }

    public Long getVersion() {
        return version;
    }

    public void setVersion(Long version) {
        this.version = version;
    }

    public String getFirst() {
        return first;
    }

    public void setFirst(String first) {
        this.first = first;
    }

    public String getLast() {
        return last;
    }

    public void setLast(String last) {
        this.last = last;
    }

    @Override
    public String toString() {
        return "Person [id=" + id + ", first=" + first + ", last=" + last + "]";
    }
}
```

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
