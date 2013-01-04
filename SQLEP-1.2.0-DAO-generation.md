###Samples
All new features are presented in the next samples

* [[https://github.com/hudec/sql-processor/tree/master/sql-samples/simple-jdbc-crud]] - the advanced JDBC based application with generated POJO, DAO, META SQL
* [[https://github.com/hudec/sql-processor/tree/master/sql-samples/simple-jdbc-dao]] - the advanced Spring based application with generated POJO, DAO, META SQL, DAO interface is separated from implementation

###Important
**All generated artefacts (POJO, META SQL, DAO) are created in a compatible fashion. For any generator to produce correct code, first the file `definitions.qry` should be opened in IDE.**

##DAO layer generation based on DB model
The next new feature of the SQLEP is the ability to generate the DAO layer based on DB layout. It can significantly help to improve coding efficiency. The generated code can be taken as the first step in a new project, mainly for CRUD statements. Later the generated classes can be manually overwritten and improved.

The usage is rather simple. Let's have the following control directives in the `definitions.qry`, as is described in [[SQLEP 1.2.0 Changes Tutorial]], to establish connection to the target database:

    database-is-online;
    database-jdbc-driver org.hsqldb.jdbcDriver;
    database-has-url jdbc:hsqldb:mem:sqlproc;
    database-login-username sa;
    database-login-password "";
    database-ddl-create hsqldb.ddl; // should be located in the same directory as definitions.qry

Next the template `tables` should be used to generate the following snippet in `definitions.qry` (it's described in [[SQLEP 1.1.0 Basic Tutorial]]):

    table person PERSON;
    table personLibrary PERSON_LIBRARY;
    ...

As a further step the POJOs should be generated. The steps are described in [[SQLEP 1.1.0 POJO generation]].

As a next step the META SQL statements should be generated. The steps are described in [[SQLEP 1.2.0 META SQL generation]].

As a final step the DAO layer can be generated. There are several control directives `daogen-...`, which are devoted to this process. The initial content of the `dao.qry` can be for example

    package org.sqlproc.sample.simple.dao {

    }

Put the cursor inside the curly brackets and press a Ctrl-Space. A content assist is activated and in the popup menu a couple of templates is offered. Select the new advanced template **daogen - DAO generator**. A block of model code is generated based on the DB layout. For every database table (and so for every POJO) one DAO class is created. For every basic META SQL statement (INSERT, GET, UPDATE, DELETE, SELECT) a couple of methods are created.

The samples of generated META SQL statements can be seen in the [[https://github.com/hudec/sql-processor/tree/master/sql-samples/simple-jdbc-crud/src-gen/org/sqlproc/sample/simple/dao]].

The process of the DAO layer generation is controlled by the control directives

* pojogen-*
* daogen-*

### ignore-tables

### only-tables

### implementation-package

### implements-interfaces

### extends-class

### make-it-final

