##Introduction

The SQL Processor works with a set of artifacts:

* the Meta SQL statements
* the explicit mapping rules
* the optional features

The syntax and semantics of these artifacts are defined in a grammar. In the version 1.5 the SQL Processor has a new ANTLR grammar defined in `SqlProcessor.g`. This grammar is used in the runtime and is fully backward compatible. In the version 1.6 the SQL Processor has a new Xtext grammar defined in `ProcessorDsl.xtext`. This grammar offers a little bit more features and it's used for editing purposes (please see the [[Eclipse plugin tutorial]]).

All the SQL Processor artifacts can be persisted in the meta statements file.  This strategy has several advantages:

* all SQL statements are outside of any Java code, so they can be optimized without a need to rebuild/redeploy any application
* it is possible to have one meta statements file for every type of target database (Oracle, MySQL, ...), so SQL statements can be optimized for this database 
* in the case this meta statements file can be reloaded in the runtime, all SQL statements can also be changed/optimized in the runtime

There are two loaders. which can read and process (= pre-compile) these artifacts:

* `SqlProcessorLoader` is a new loader. It supports the new style of the SQL Processor artifacts definition.
* `SqlEngineLoader` is an old loader. It reads the SQL Processor artifacts from the property file. This loader is going to be deprecated.

##The new style of meta statements definition

All the SQL Processor artifacts are defined in one file with the suffix `qry ` by default.

Every artifact is described in one of the the following way:

[[parse.jpg]]

* _IDENT_ is the name of the artifact
* _LPAREN_ is the left parenthesis
* _STATEMENT_ / _MAPPING_ / _OPTION_ is the indicator of the artifact type, which can be
    * _QRY_ for the META SQL query
    * _CRUD_ for the META SQL CRUD statement
    * _CALL_ for the META SQL CALL statement
    * _OUT_ for the Explicit mapping rule
    * _OPT_ for the Optional feature based on String
    * _LOPT_ for the Optional feature based on Long
    * _IOPT_ for the Optional feature based on Integer
    * _SOPT_ for the Optional feature based on Short
    * _BOPT_ for the Optional feature based on Boolean
* _COMMA IDENT_ is the optional sequence of filters
* _RPAREN_ is the right parenthesis
* meta / mapping / option is the artifact content itself
* _SEMICOLON_ is the character semicolon

For example the the META SQL query with the name `QUERY1` and the implicit (embedded) mapping rule can be

    QUERY1(QRY)=
      select p.ID @id, p.SSN_NUMBER @ssn, p.SSN_COUNTRY @country, p.SEX @sex
      from PERSON p
      {= where
       {& p.SEX = :sex^estring}
       {& p.COUNTRY = $ssn.country^estring}
      }
      {#1 order by id}
    ;

The META SQL query with the name `QUERY2` and the explicit mapping rule with the same name can be

    QUERY2(QRY)=
      select p.ID, p.SSN_NUMBER ssn, p.SSN_COUNTRY country, p.SEX
      from PERSON p
      {= where
       {& p.SEX = :sex^estring}
       {& p.COUNTRY = $ssn.country^estring}
      }
      {#1 order by id}
    ;

    QUERY2(OUT)=id$Long$id ssn$string$ssn.number country$estring$ssn.country sex$estring$sex;

The optional feature describing the ORACLE sequence with the name `SEQ1`:

    SEQ1(OPT)=select HIBERNATE_SEQUENCE.nextval from dual;

###Filters to support multiple databases


The SQL Processor artifacts in the meta statements file can be filtered based on the prefix of the properties name. This can help to have one property file for several databases at the same time. In the runtime, based on the prefix value, the correct subset of properties is selected.

This is presented in the following example using the meta statements file `statements.qry`:

    SEQ1(OPT,HSQLDB)=call NEXT VALUE FOR HIBERNATE_SEQUENCE;
    SEQ1(OPT,ORACLE)=select HIBERNATE_SEQUENCE.nextval from dual;

    INSERT_PERSON(CRUD)=
      insert into PERSON (id, name)
      {= values (:id^long^seq=SEQ1, :name) }
    ;

In the case the next code is used to load the statements definition

    JdbcEngineFactory factory = new JdbcEngineFactory();
    sqlFactory.setMetaFilesNames("statements.qry");
    factory.setFilter("HSQLDB");
    SqlQueryEngine sqlEngine = sqlFactory.getQueryEngine("xxx");

the following artifacts are loaded

* the standard artifacts (`QRY_xxx`, `CRUD_xxx`, `OUT_xxx`, `SET_xxx`)
* the artifacts with the prefix HSQLDB (`HSQLDB_QRY_xxx`, `HSQLDB_CRUD_xxx`, `HSQLDB_OUT_xxx`, `HSQLDB_SET_xxx`)

In the case the following code is used to load the statements definition


    JdbcEngineFactory factory = new JdbcEngineFactory();
    sqlFactory.setMetaFilesNames("statements.qry");
    factory.setFilter("ORACLE");
    SqlQueryEngine sqlEngine = sqlFactory.getQueryEngine("xxx");

the next artifacts are loaded

* the standard artifacts (`QRY_xxx`, `CRUD_xxx`, `OUT_xxx`, `SET_xxx`)
* the artifacts with the prefix ORACLE (`ORACLE_QRY_xxx`, `ORACLE_CRUD_xxx`, `ORACLE_OUT_xxx`, `ORACLE_SET_xxx`)

So, we can pick up for example the correct sequence definition using the correct prefix based on the database in the runtime. This can also help to have HSQLDB for the Junit tests and Oracle for the runtime, for example.

##The old style of meta statements definition

All the SQL Processor artifacts are defined in one property file by default. The name of this property file is `queries.properties` by default. 

Every artifact is described in one of the the following way:

* **META SQL queries**. The META SQL query has the name pattern of its property definition `QRY_xxx`. The name of this META SQL query is `xxx`.
* **META SQL CRUD statements**. The META SQL CRUD statement has the name pattern of its property definition `CRUD_xxx`. The name of this META SQL statement is `xxx`.
* **META SQL CALL statements**. The META SQL CALL statement has the name pattern of its property definition `CALL_xxx`. The name of this META SQL statement is `xxx`. They are used to call the stored procedures.
* **Explicit mapping rules**. The mapping rule has the name pattern of its property definition `OUT_xxx`. The name of this mapping rule is `xxx`.
* **Optional features**. The optional feature has the name pattern of its property definition `SET_xxx`. The name of this optional feature is `xxx`.

For every SQL query/statement with the name `xxx` two artifacts have to be defined

* a META SQL query/statement
* an explicit mapping rule

In the case of an embedded mapping rule, only one artifact has to be defined

* a META SQL query/statement

For example the the META SQL query with the name `QUERY1` and the implicit (embedded) mapping rule can be

    QRY_QUERY1= \
      select p.ID @id, p.SSN_NUMBER @ssn.number, p.SSN_COUNTRY @ssn.country, p.SEX @sex \
      from PERSON p \
      {= where \
       {& p.SEX = :sex^estring} \
       {& p.COUNTRY = $ssn.country^estring} \
      } \
      {#1 order by id}

The META SQL query with the name `QUERY2` and the explicit mapping rule with the same name can be

    QRY_QUERY2= \
      select p.ID, p.SSN_NUMBER ssn, p.SSN_COUNTRY country, p.SEX \
      from PERSON p \
      {= where \
       {& p.SEX = :sex^estring} \
       {& p.COUNTRY = $ssn.country^estring} \
      } \
      {#1 order by id}
    OUT_QUERY2=id$Long$id ssn$string$ssn.number country$estring$ssn.country sex$estring$sex

The optional feature describing the ORACLE sequence with the name `SEQ1`:

    SET_SEQ1=select HIBERNATE_SEQUENCE.nextval from dual

###Filters to support multiple databases

The SQL Processor artifacts in `queries.properties` can be filtered based on the prefix of the properties name. This can help to have one property file for several databases at the same time. In the runtime, based on the prefix value, the correct subset of properties is selected.

This is presented in the following example

    HSQLDB_SET_SEQ1=call NEXT VALUE FOR HIBERNATE_SEQUENCE
    ORACLE_SET_SEQ1=select HIBERNATE_SEQUENCE.nextval from dual

    CRUD_INSERT_PERSON= \
      insert into PERSON (id, name) \
      {= values (:id^long^seq=SEQ1, :name) }

In the case the next code is used to load the statements definition

    JdbcEngineFactory factory = new JdbcEngineFactory();
    factory.setFilter("HSQLDB");
    SqlQueryEngine sqlEngine = sqlFactory.getQueryEngine("xxx");

the following artifacts are loaded

* the standard artifacts (`QRY_xxx`, `CRUD_xxx`, `OUT_xxx`, `SET_xxx`)
* the artifacts with the prefix HSQLDB (`HSQLDB_QRY_xxx`, `HSQLDB_CRUD_xxx`, `HSQLDB_OUT_xxx`, `HSQLDB_SET_xxx`)

In the case the following code is used to load the statements definition

    JdbcEngineFactory factory = new JdbcEngineFactory();
    factory.setFilter("ORACLE");
    SqlQueryEngine sqlEngine = sqlFactory.getQueryEngine("xxx");

the next artifacts are loaded

* the standard artifacts (`QRY_xxx`, `CRUD_xxx`, `OUT_xxx`, `SET_xxx`)
* the artifacts with the prefix ORACLE (`ORACLE_QRY_xxx`, `ORACLE_CRUD_xxx`, `ORACLE_OUT_xxx`, `ORACLE_SET_xxx`)

So, we can pick up for example the correct sequence definition using the correct prefix based on the database in the runtime. This can also help to have HSQLDB for the Junit tests and Oracle for the runtime, for example.
