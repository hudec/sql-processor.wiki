#### Table of Contents  
[Search based on text fragments](#search-based-on-text-fragments)<br>
[Optional features scope](#optional-features-scope)<br>
[Enumerations and database columns](#enumerations-and-database-columns)<br>
[More optional features](#more-optional-features)<br>
[](#)<br>

The **optional feature**s can alter the behaviour of the SQL Processor engine runtime.

<a name="search-based-on-text-fragments"/>

### Search based on text fragments
There are many supported optional features, which are used for the special searching feature based on text fragments, mainly

* `SURROUND_QUERY_LIKE_FULL(BOPT)=true` – this activates this feature (a full scan of the DB table), so every new instance of `SqlQueryEngine` supports this behaviour. The SQL Processor artifact of type `BOPT` means this is an optional feature with a boolean value.
* `SURROUND_QUERY_LIKE_PARTIAL(BOPT)=true` – this activates this feature (a search based on the index), so every new instance of `SqlQueryEngine` supports this behaviour. The SQL Processor artifact of type `BOPT` means this is an optional feature with a boolean value.
* `LIKE_STRING(OPT)=like` – in every SQL query with the keyword `like` the input values are treated in a special way. The SQL Processor artifact of type `OPT` means this is an optional feature with a String value.
* `SURROUND_QUERY_MIN_LEN(IOPT)=2` – the minimal length of the input values to participate in this special treatment. The SQL Processor artifact if type `IOPT` means this is an optional feature with an integer value.
* `WILDCARD_CHARACTER(OPT)=%` - the SQL query wild-card character. This character is added to the related input values as a prefix and/or suffix for all queries with the like command. The SQL Processor artifact of type `OPT` means this is an optional feature with a boolean value.
* `LOG_SQL_COMMAND_FOR_EXCEPTION` - in the case of any SQLP exception in the runtime the `SqlProcessorException` can contain the failed ANSI SQL command

For example, lets have a table `PERSON` with two columns - `ID` and `NAME`. 
In `statements.qry` there are the following definitions: 

    LIKE_STRING(OPT)=like;
    WILDCARD_CHARACTER(OPT)=%;
    SURROUND_QUERY_LIKE_FULL(BOPT)=true;
    //  or it can be SURROUND_QUERY_LIKE_PARTIAL(BOPT)=true;
    SURROUND_QUERY_MIN_LEN(IOPT)=2;
 
    QUERY(QRY)=
      select p.ID @id, p.NAME @name
      from PERSON p
      {= where
       {& id=:id}
       {& UPPER(name) like :+name}
      }
      {#1 order by ID}
      {#2 order by NAME}
    ;

The special searching capability is activated with the key `SURROUND_QUERY_LIKE_FULL(BOPT)=true` or `SURROUND_QUERY_LIKE_PARTIAL(BOPT)=true`. In this case every query with the `like` keyword (defined with the key `LIKE_STRING`) is identified and any dynamic input value, which belongs to this query condition, is handled in a special way.  The value for this input value is surrounded with wild-card character `%`. This character is defined with the key `WILDCARD_CHARACTER`. In the runtime to activate this feature, the input value has to have the minimal length = `2`. This minimal length is defined with the key `SURROUND_QUERY_MIN_LEN` 
In the case of SQL Processor initialization 

    JdbcEngineFactory factory = new JdbcEngineFactory();
    sqlFactory.setMetaFilesNames("statements.qry");
    SqlQueryEngine sqlEngine = sqlFactory.getQueryEngine("QUERY");

an instance of `SqlQueryEngine` with the name `QUERY` is created. 
Next there's an instance person of the class `Person` with the value `an` for the attribute name. The invocation 

    Person person = new Person();
    person.setName("jan");
    List<Person> list = sqlEngine.query(session, Person.class, person, SqlOrder.getDescOrder(2));

produces the following SQL execution 

    select p.ID id, p.NAME name from PERSON p where UPPER(name) like ? order by NAME DESC

In the result list there are all table rows with column `name`, which contains the text fragment `jan` (case insensitive) for the case of `SURROUND_QUERY_LIKE_FULL`. Behind is the full scan of the DB table (`SELECT ... WHERE :name LIKE '%PER%'`).

Or in the result list there are all table rows with column `name`, which begins with the text fragment `jan` (case insensitive) for the case of `SURROUND_QUERY_LIKE_PARTIAL`. Behind is the search based on the index (`SELECT ... WHERE :name LIKE 'PER%'`).
 
<a name="optional-features-scope"/>

### Optional features scope
Optional features can be defined in the global scope or in the statement scope. In the previous sample the optional features have been defined in the global scope (so they are valid for all META SQL statements). To define them in the statement scope, we can 

##### use the API, for example

    SqlQueryEngine sqlEnginePerson = sqlEngineFactory.getCheckedQueryEngine("SELECT_PERSON");
    sqlEnginePerson.setFeature("SURROUND_QUERY_LIKE_PARTIAL", Boolean.TRUE);

##### declare in the header of the META SQL statement, for example

    SELECT_PERSON(QRY,BOPT=SURROUND_QUERY_LIKE_PARTIAL=true,final=,inx=Person,outx=Person,...
      select %p.ID @id(id), %p.FIRST_NAME @firstName, %p.LAST_NAME @lastName, ...

Another possibility is to define the optional feature in the statement's execution (=runtime) scope, as in the following sample (new in prepared SQLP 2.2.2)

    SqlStandardControl sqlControl = new SqlStandardControl();
    sqlControl.setFeature(SqlFeature.SURROUND_QUERY_LIKE_FULL, Boolean.TRUE);
    PersonForm pf = new PersonForm();
    pf.setXXX...
    List<Person> list = sqlEngine.query(session, Person.class, pf, sqlControl);
 
<a name="enumerations-and-database-columns"/>

### Enumerations and database columns
In the case an input value is enumeration based, the relation between a database value and an input value needn't be straightforward, as is explained in [[Enumerations]]. The list of methods used in the conversion of enumeration based input values to database columns values can be configured using the optional feature `METHODS_ENUM_IN`. The standard value is `getCode`, `getValue`, `getName`, `name`.

In the case an output value is enumeration based, the relation between a database value and an output value needn't be straightforward, as is explained [[Enumerations]]. The list of methods used in the conversion of database columns values to enumeration based output values can be configured using the optional feature `METHODS_ENUM_OUT`. The standard value is `fromCode`, `fromValue`, `valueOf`.

<a name="more-optional-features"/>

### More optional features
All optional features are defined in [[https://github.com/hudec/sql-processor/blob/master/sql-processor/src/main/java/org/sqlproc/engine/SqlFeature.java]], where you can find their description. More detail description can be found throughout all tutorials.
Some advanced optional features are described at [[SQLP 2.2.6 and SQLEP 1.7.8 Tutorial]]. 

### The tutorial is updated for SQLP 2.2.6 
