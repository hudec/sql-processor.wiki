#### The tutorial is updated for SQLP 3.1, SQLMEP/SQLMOP 2.6
**The next control directives have been changed: `pojo` to `is-pojo`, `table` to `is-table`, `procedure` to `is-procedure`, `function` to `is-function`.**

#### Table of Contents
[Introduction](#introduction)<br>
[Stored functions](#stored-functions)<br>
[Simple stored procedures](#simple-stored-functions)<br>
[Advanced stored procedures](#advanced-stored-functions)<br>

<a name="introduction"/> 

## Introduction

In the version 1.5 the SQL Processor engine can also handle the stored procedures invocation,
right now only for the JDBC or Spring stack. This example is based on the [[Simple Tutorial]] 
with the model established in that sample.

<a name="stored-functions"/> 

## Stored functions

The first possibility is to call the function, which returns a simple value. It means, this result value isn't a result set. 

Let's have a simple function, which subtracts one hour from the time passed on to this function as a parameter. For the MySQL it can be

    CREATE FUNCTION AN_HOUR_BEFORE(t TIMESTAMP) RETURNS TIMESTAMP
    BEGIN
      RETURN SUBTIME(t, '1:00:00.000000');
    END

For the Oracle it can be

    CREATE OR REPLACE FUNCTION an_hour_before (t IN DATE)
    RETURN DATE
    AS 
    BEGIN
       RETURN t - INTERVAL '1' HOUR;
    END an_hour_before;

The META SQL statement with the name `FUN_AN_HOUR_BEFORE` is defined in the meta statements file `statements.meta`:

    FUN_AN_HOUR_BEFORE(CALL,in=AnHourBefore)=
      :<1(type=stamp) = call AN_HOUR_BEFORE(:time)
    ;

This META SQL statement definition begins with it's name (`FUN_AN_HOUR_BEFORE`) followed by the left and right parenthesis. Next is the equals sign and the META statement definition itself. Inside the parenthesis there's a type `(CALL)` of the SQL Processor artifact. In this case it's a META SQL callable statement (which identifies that the `CallableStatement` is used in the process of the stored procedures execution). At the end of the definition there's a semicolon.

In this statement:

* `:time` identifies an input value, which is used as the stored procedure parameter of type `IN`. The other possibility is to use `:<time` to assign an input value, which is in fact the stored procedure parameter of type `OUT`. In this case the input form is used as the output result class. To combine the both of approaches, we can have `:=time` as the stored procedure parameter of type `INOUT`.
* `:<1(type=stamp)` identifies an input value, which is used as the stored procedure parameter of type `OUT`. The name of the (procedure) parameter is `1`, which means this is the first parameter of the `CallableStatement` of type `OUT`. The `stamp` is the standard META type, which means this is the timestamp.


For the HSQLDB it's another story, as this function returns in fact a result set with one column

    CREATE FUNCTION an_hour_before(t TIMESTAMP)
      RETURNS TIMESTAMP
      RETURN t - 1 HOUR

For this case the META SQL statement with the name `SIMPLE_FUNCTION` is defined in the meta statements file `statements.meta`:

    FUN_AN_HOUR_BEFORE(CALL,in=AnHourBefore)=
      call AN_HOUR_BEFORE(:time)
    ;
    FUN_AN_HOUR_BEFORE(OUT)=
      1$1(type=stamp)
    ;

In this statement:

* `:time` identify an input value, which is used as the stored procedure parameter of type `IN`. The other possibility is to use `:<time` to assign an input value, which is in fact the stored procedure parameter of type `OUT`. In this case the input form is used as the output result class. To combine both of approaches, we can have `:=time` as the stored procedure parameter of type `INOUT`.
* `1$1(type=stamp)` identifies one output mapping item. The name of the (procedure) output column is `1`, which means that it's the first column in the result set (for the case of HSQLDB). The `stamp` is the standard META type, which means this is the timestamp.

**In fact, as the functions and procedures support in JDBC driver is not unified, for every database type it can be different. The SQLMEP/SQLMOP Eclipse plugins can help with this, as they are able to generate all the SQLP artifacts from the database schema (for more info please see the SQLMEP/SQLMOP tutorials).**

Let's have an input form

    public class FormSimpleFunction {
        private java.sql.Timestamp time;
        private java.sql.Timestamp time2;
        // getters and setters
    }

The runtime usage is the next one (for the case the SQL Processor runs on top of the JDBC stack): 

    JdbcEngineFactory sqlFactory = new JdbcEngineFactory();
    sqlFactory.setMetaFilesNames("statements.meta");
    sqlFactory.setFilter(SqlFeature.HSQLDB); // the optional database type to improve the SQLP behaviour
    SqlProcedureEngine sqlEngine = sqlFactory.getProcedureEngine("FUN_AN_HOUR_BEFORE");

    Connection connection = DriverManager.getConnection("jdbc:hsqldb:mem:sqlproc", "sa", "");
    SqlSessionFactory sessionFactory = new JdbcSessionFactory(connection);
    SqlSession session = sessionFactory.getSqlSession();

    FormSimpleFunction f = new FormSimpleFunction();
    f.setTime(new java.sql.Timestamp(new Date().getTime()));
    java.sql.Timestamp result = (java.sql.Timestamp) sqlEngine.callFunction(session, f);

As you can see, the primary class `SqlProcedureEngine` is used for the stored procedure invocation. The main method to call the functions is `callFunction()`.

For the MySQL and Oracle, which return the function result in the stored procedure parameter of type `OUT`, also the next META SQL statement can be used:

    SIMPLE_FUNCTION(CALL)=
      :<time2 = call an_hour_before(:time)
    ;

In this case the function result is settled into the attribute `time2` of the input form. So in this case **the input form is used as the result class at the same time!**. In the runtime

    FormSimpleFunction f = new FormSimpleFunction();
    f.setTime(new java.sql.Timestamp(new Date().getTime()));
    sqlEngine.callFunction(session, f);

and the result value is in the attribute `time2` of the input form instance `f`.

<a name="simple-stored-functions"/> 

## Simple stored procedures

The second possibility is to call the procedure, which doesn't return a result set in any form. 

Let's have a simple procedure, which creates a new row in the table `PERSON` based on the input values and returns as an `OUT` parameter the new identity of this row. For the MySQL it can be

    CREATE PROCEDURE new_person(OUT newid INTEGER, IN name VARCHAR(100))
      BEGIN
        INSERT INTO PERSON (NAME) 
        VALUES (name);
        SELECT last_insert_id() INTO newid;
      END

For the Oracle it can be

    CREATE OR REPLACE PROCEDURE new_person (newid OUT NUMBER, name IN VARCHAR2)
    IS
    BEGIN
        SELECT sqlproc_sequence.nextval INTO newid FROM dual;
        INSERT INTO PERSON (ID, NAME) 
        VALUES (newid, name);
    END;

And for HSQLDB it can be

    CREATE PROCEDURE new_person(OUT newid INT, IN name VARCHAR(100))
      MODIFIES SQL DATA
      BEGIN ATOMIC
        INSERT INTO PERSON VALUES (DEFAULT, name);
        SET newid = IDENTITY();
      END

The META SQL statement with the name `INSERT_PERSON` is defined in the meta statements file `statements.meta`:

    INSERT_PERSON(CALL)=
      call new_person(:<id, :name)
    ;

As you can see, the META SQL statement has again the type `CALL`, which identifies that the `CallableStatement` is used in the process of the stored procedures execution. In this statement:

* `:name` identifies an input value, which is used as the stored procedure parameter of type `IN`. The other possibility is to use `:<name` to assign an input value, which is in fact the stored procedure parameter of type `OUT`. In this case the input form is used as the output result class. To combine the both of approaches, we can have `:=name` as the stored procedure parameter of type `INOUT`.
* `:<id` identifies an input value, which is used as the stored procedure parameter of type `OUT`. The name of the (procedure) parameter is `id`, which means that the result will be settled in the attribute of the same name in the input form.

The runtime usage is the next one (for the case the SQL Processor runs on top of the JDBC stack): 

    JdbcEngineFactory sqlFactory = new JdbcEngineFactory();
    sqlFactory.setMetaFilesNames("statements.meta");
    sqlFactory.setFilter(SqlFeature.HSQLDB); // the optional database type to improve the SQLP behaviour
    SqlProcedureEngine sqlEngine = sqlFactory.getProcedureEngine("INSERT_PERSON");

    Connection connection = DriverManager.getConnection("jdbc:hsqldb:mem:sqlproc", "sa", "");
    SqlSessionFactory sessionFactory = new JdbcSessionFactory(connection);
    SqlSession session = sessionFactory.getSqlSession();

    Person p = new Person("Katka");
    sqlEngine.callUpdate(session, p);

As you can see, the primary class `SqlProcedureEngine` is used for the stored procedure invocation. The main method to call the procedure is `callUpdate()`.

In this case the result identity of the new row is in the attribute `id` of the input form instance `p`.

<a name="advanced-stored-functions"/> 

## Advanced stored procedures

The third possibility is to call the procedure, which returns a result set in some form.

Let's have a procedure, which creates a new row in the table `PERSON` based on the input values and returns this row as a result set. For the MySQL it can be

    CREATE PROCEDURE new_person_ret(IN name VARCHAR(100))
      BEGIN
        DECLARE temp_id INTEGER;
        INSERT INTO PERSON (NAME) 
        VALUES (name);
        SELECT last_insert_id() INTO temp_id;
        SELECT * FROM PERSON WHERE ID = temp_id;
      END

For the HSQLDB it can be

    CREATE PROCEDURE new_person_ret(IN name VARCHAR(100))
      MODIFIES SQL DATA DYNAMIC RESULT SETS 1
      BEGIN ATOMIC
        DECLARE result CURSOR FOR SELECT * FROM PERSON WHERE ID = IDENTITY();
        INSERT INTO PERSON VALUES (DEFAULT, name);
        OPEN result;
      END

The META SQL statement with the name `INSERT_PERSON` is defined in the meta statements file `statements.meta`:

    INSERT_PERSON(CALL)=
      call new_person_ret(:name)
    ;
    INSERT_PERSON(OUT)=
      id name
    ;

As you can see, the META SQL statement has again the type `CALL`, which identifies that the `CallableStatement` is used in the process of the stored procedures execution. In this statement:

* `:name` identifies an input value, which is used as the stored procedure parameter of type `IN`. The other possibility is to use `:<name` to assign an input value, which is in fact the stored procedure parameter of type `OUT`. In this case the input form is used as the output result class. To combine the both of approaches, we can have `:=name` as the stored procedure parameter of type `INOUT`.
* `id name` is a standard mapping rule.

For the Oracle it can be

    CREATE OR REPLACE FUNCTION new_person_ret (name IN VARCHAR2)
    RETURN SYS_REFCURSOR
    AS 
      result_cur SYS_REFCURSOR;
    BEGIN
       DECLARE
         newid NUMBER(19);
       BEGIN
          SELECT sqlproc_sequence.nextval INTO newid FROM dual;
          INSERT INTO PERSON (ID, NAME) 
          VALUES (newid, name);

          OPEN result_cur FOR SELECT * FROM PERSON WHERE ID = newid;
          RETURN result_cur;
       END;
    END new_person_ret;

The META SQL statement with the name `INSERT_PERSON` is defined in the meta statements file `statements.meta`:

    INSERT_PERSON(CALL)=
      :<1(type=oracle_cursor) = call new_person_ret(:name)
    ;
    INSERT_PERSON(OUT)=
      id name
    ;

As you can see, the META SQL statement has again the type `CALL`, which identifies that the `CallableStatement` is used in the process of the stored procedures execution. In this statement:

* `:name` identifies an input value, which is used as the stored procedure parameter of type `IN`. The other possibility is to use `:<name` to assign an input value, which is in fact the stored procedure parameter of type `OUT`. In this case the input form is used as the output result class. To combine the both of approaches, we can have `:=name` as the stored procedure parameter of type `INOUT`.
* `<1(type=oracle_cursor)`  identifies an input value, which is used as the stored procedure parameter of type `OUT`. The name of the (procedure) parameter is `1`, which means this is the first parameter of the `CallableStatement` of type `OUT`. The `oracle_cursor` is the special META type, which is an Oracle extension type dedicated to CURSOR.
* `id name` is a standard mapping rule.

The runtime usage is the next one (for the case the SQL Processor runs on top of the JDBC stack): 

    JdbcEngineFactory sqlFactory = new JdbcEngineFactory();
    sqlFactory.setMetaFilesNames("statements.meta");
    sqlFactory.setFilter(SqlFeature.HSQLDB); // the optional database type to improve the SQLP behaviour
    SqlProcedureEngine sqlEngine = sqlFactory.getProcedureEngine("INSERT_PERSON");

    Connection connection = DriverManager.getConnection("jdbc:hsqldb:mem:sqlproc", "sa", "");
    SqlSessionFactory sessionFactory = new JdbcSessionFactory(connection);
    SqlSession session = sessionFactory.getSqlSession();

    Person p = new Person("Katka");
    List<Person> list = callableEngine.callQuery(session, Person.class, p);

For the Oracle there's also another possibility to return the result set as a column:

    CREATE OR REPLACE PROCEDURE new_person_ret_proc (result_cur IN OUT SYS_REFCURSOR, name IN VARCHAR2)
    AS 
    BEGIN
       DECLARE
         newid NUMBER(19);
       BEGIN
          SELECT sqlproc_sequence.nextval INTO newid FROM dual;
          INSERT INTO PERSON (ID, NAME) 
          VALUES (newid, name);

          OPEN result_cur FOR SELECT * FROM PERSON WHERE ID = newid;
       END;
    END new_person_ret_proc;

and the appropriate META SQL statement is:

    INSERT_PERSON(CALL)=
      call new_person_ret_proc(:<1(type=oracle_cursor), :name)
    ;
    INSERT_PERSON(OUT)=
      id name
    ;

***

The sample Simple is available in GIT [[https://github.com/hudec/sql-processor/tree/master/sql-samples/simple-jdbc]].
