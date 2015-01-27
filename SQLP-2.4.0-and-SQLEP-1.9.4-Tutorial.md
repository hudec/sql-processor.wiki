###The tutorial is updated for SQLP 2.4.0+ and SQLEP 1.9.4+

###Introduction
The new feature of the SQL Processor Eclipse Plugin (SQLEP) version **1.9.4** is the new control directive `enum-for-check-constraints`. It can help to reduce number of generated enumerations. The enumerations are generated based on DB column constraints. The usage is described in [SQLP 2.2.0 and SQLEP 1.6 Tut.](https://github.com/hudec/sql-processor/wiki/SQLP-2.2.0-and-SQLEP-1.6-Tutorial).

It can be, the DB column constraints are the same with the exception they are defined on different tables and/or columns. For example we have HSQLDB layout

    CREATE TABLE PERSON
    (
    ....
    GENDER VARCHAR(1) NOT NULL
    ....
    );

    ALTER TABLE PERSON ADD CONSTRAINT CHECK_PERSON_GENDER
        CHECK (GENDER IN ('M', 'F', '0'))
    ;

    CREATE TABLE CONTACT
    (
    ... 
    GENDER2 VARCHAR(1)
    ...
    );
    ALTER TABLE CONTACT ADD CONSTRAINT CHECK_CONTACT_GENDER2
        CHECK (GENDER2 IN ('M', 'F', '0'))
    ;
