###Notice - The tutorial is updated for SQLP 2 and SQLEP 1.3 / Back to [[Tutorials]]
###Notice - The presented sample requires at least SQLP 2.0.0 and SQLEP 1.3.1

The SQL Processor (SQLP) is the runtime engine processing the META SQL statements. The SQL Processor Eclipse Plugin (SQLEP) enables smart edition of the SQLP artifacts including the META SQL statements. Next you can find a tutorial, how to setup a simple JDBC application using SQLP and SQLEP in a couple of minutes. 

###1. IDE Setup
How to setup the IDE can be found at [[IDE Setup and Coding Standards]].

###2. Project creation
There are two Maven archetypes, we can use to establish the basic application infrastructure - one for JDBC stack and one for Spring stack (for more info please see [[Stacks Tutorial]]). Next we are going to create the simple JDBC application:

    mvn archetype:generate -DarchetypeGroupId=org.sqlproc -DarchetypeArtifactId=sqlproc-archetype-simple-jdbc -DgroupId=org.sample -DartifactId=simple -Dversion=1.0-SNAPSHOT -Dpackage=org.sample -DarchetypeVersion=2.1.0 -DarchetypeCatalog=https://oss.sonatype.org/content/groups/public

Of course, the supplied values can be changed based on the target application. For more info regarding the Maven archetypes, please see [[http://maven.apache.org/archetype/maven-archetype-plugin/]].

###3. IDE usage
Next we should import the created **simple** application as a Maven Project into IDE (STS). The basic layout is the next one

[[10min-1b.png]]

The key resources are

* `definitions.qry` - control directives
* `hsqldb.ddl` - the DDL script used to establish the DB layout 

The rest artifacts are generated from this DB model

* `pojo.qry` - POJO model and the related Java classes in src-gen: `Contact`, `Person`
* `dao.qry` - DAO model and the related Java classes in src-gen: `ContactDao`, `PersonDao`
* `statements.qry` - META SQL statements - CRUD and SELECT commands

So the only manually written code is Java class `Main`. All artifacts are described in the Wiki Tutorials located at [[Tutorials]].

###4. Change database type
We'd like to use the same simple DB layout, but this time in Oracle. The DDL script `oracle.ddl` should be located in the same directory, as `definitions.qry`:

    DROP SEQUENCE SIMPLE_SEQUENCE
    DROP TABLE CONTACT CASCADE CONSTRAINTS
    DROP TABLE PERSON CASCADE CONSTRAINTS

    CREATE SEQUENCE SIMPLE_SEQUENCE INCREMENT BY 1 START WITH 100

    CREATE TABLE PERSON (
      ID NUMBER(19) NOT NULL,
      FIRST_NAME VARCHAR2(100) NOT NULL,
      LAST_NAME VARCHAR2(100) NOT NULL,
      DATE_OF_BIRTH DATE,
      SSN VARCHAR2(100)
    )
    
    ALTER TABLE PERSON ADD CONSTRAINT PK_PERSON
      PRIMARY KEY (ID)
    CREATE INDEX IX_PERSON_LAST_NAME ON PERSON (LAST_NAME)

    CREATE TABLE CONTACT (
      ID NUMBER(19) NOT NULL,
      PERSON_ID NUMBER(19) NOT NULL,
      ADDRESS VARCHAR2(100),
      PHONE_NUMBER VARCHAR2(100)
    )

    ALTER TABLE CONTACT ADD CONSTRAINT PK_CONTACT
      PRIMARY KEY (ID)
    ALTER TABLE CONTACT ADD CONSTRAINT FK_CONTACT_PERSON
      FOREIGN KEY (PERSON_ID) REFERENCES PERSON (ID) ON DELETE CASCADE

We can use for example local Oracle XE (or any other Oracle instance), as it's described at [[Catalog (Spring) Sample]]. The same is true regarding Oracle JDBC driver, which should be installed in local Maven repository.

Next we have to add Oracle JDCB driver to the sample `pom.xml`:

    <properties>
        ...
        <version.oracle>11.2.0.3</version.oracle>
    </properties>

    <dependencies>
        ...
        <dependency>
            <groupId>com.oracle</groupId>
            <artifactId>ojdbc6</artifactId>
            <version>${version.oracle}</version>
        </dependency>
        ...
    </dependencies>

and we have to modify the `definitions.qry` to create a link from SQLEP to Oracle instance:

    resolve-pojo-on;
    database-is-online;
    database-jdbc-driver oracle.jdbc.OracleDriver;
    database-has-url jdbc:oracle:thin:@127.0.0.1:1521:xe;
    database-login-username simple;
    database-login-password simple;
    database-active-schema SIMPLE;
    database-ddl-create oracle.ddl; // should be located in the same directory as definitions.qry

The username/password/schema can be modified to reflect the real values in your Oracle instance. Also, in the case the DB layout is created manually, we can comment the control directive `database-ddl-create`.

After all these changes the best approach is to restart the IDE. The basic layout is the next one

[[10min-2.png]]

The next step is to replace the identity `SEL1` (used in HSQLDB) with the sequence `SIMPLE_SEQUENCE`. In the `definitions.qry` replace 

    metagen-global-identity SEL1;

with

    metagen-global-sequence SEQ1;

and in `statements.qry`

    SEL1(OPT)=call identity(); 

with

    SEQ1(OPT)=select SIMPLE_SEQUENCE.nextval from dual;

Just to verify the DB layout is established, delete the next two rows from `definitions.qry`

    table contact CONTACT;
    table person PERSON;

and press CRTL-SPACE and use the template **tables** to recreate both lines. 

Next delete in `pojo.qry` everything between `package org.sample.model {` and the final `}`, put the cursor before the final `}`, press CRTL-SPACE and use the template **pojogen** to recreate POJOs. All related Java classes in `src-gen` are recreated.

Similarly delete in `dao.qry` everything between `package org.sample.dao {` and the final `}`, put the cursor before the final `}`, press CRTL-SPACE and use the template **daogen** to recreate POJOs.  All related Java classes in `src-gen` are recreated.

Finally delete in `statements.qry` everything after `SEQ1(OPT)=select SIMPLE_SEQUENCE.nextval from dual;` put the cursor after this line, press CRTL-SPACE and use the template **metagen** to recreate POJOs. 

The next step is to replace in `Main` Java class the line (required only for advanced features)

    factory.setFilter(SqlFeature.HSQLDB);

with

    factory.setFilter(SqlFeature.ORACLE);

next

    DriverManager.registerDriver(new org.hsqldb.jdbcDriver());

with

    DriverManager.registerDriver(new oracle.jdbc.OracleDriver());

and

    connection = DriverManager.getConnection("jdbc:hsqldb:mem:sqlproc", "sa", "");

with
    
    connection = DriverManager.getConnection("jdbc:oracle:thin:@127.0.0.1:1521:xe", "simple", "simple");

The username/password/schema can be modified to reflect the real values in your Oracle instance.

###Notice
Oracle XE doesn't return in `DatabaseMetaData.getIndexInfo()` index type 3, but 1. This is the reason the SQLEP 1.3.1 should be used.

###Notice
To prevent DB recreation on every `Main` execution, replace

    sqlSession.executeBatch(ddls.toArray(new String[0]));

with

    sqlSession.executeBatch(new String[] { "delete from contact", "delete from person" });
