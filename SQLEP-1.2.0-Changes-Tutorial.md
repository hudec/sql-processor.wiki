###Samples

All new features are presented in the next samples

* [[https://github.com/hudec/sql-processor/tree/master/sql-samples/simple-jdbc-crud]] - the advanced JDBC based application with generated POJO, DAO, META SQL
* [[https://github.com/hudec/sql-processor/tree/master/sql-samples/simple-jdbc-dao]] - the advanced Spring based application with generated POJO, DAO, META SQL, DAO interface is separated from implementation

###Control directives
There's a new way how to write some control directives, namely

* **ident**, **identx** for dynamic input values identification (input forms)
* **col**, **colx**, **out**, **outx** for output values identification (result classes)
* **dbcol** for database tables/columns identification

The old way (still valid) is to have for example in `definitions.qry`:

    identx INSERT_PERSON Person;
    table person PERSON;
    dbcol INSERT_PERSON person;

and in `statements.qry`:

    INSERT_PERSON(CRUD)=
      insert into %%PERSON (%ID, %NAME)
      {= values (:id^long^seq=SEQ1, :name) }
    ;

The new way is to put these control directives alongside META SQL statements. This is the way, how the META SQL generator works. So in `definitions.qry` there's only:

    table person PERSON;

and in `statements.qry`:

    INSERT_PERSON(CRUD,final=,identx=Person,colx=Person,dbcol=person)=
      insert into %%PERSON (%ID, %FIRST_NAME, %LAST_NAME, %DATE_OF_BIRTH, %SSN, %VERSION)
      {= values (:id^^seq=SEQ1, :firstName, :lastName, :dateOfBirth, :ssn, :version) }
    ;

It this statement the control directives are placed in the META SQL header and have the following meaning

* `final=` is the indicator for the META SQL generator to not overwrite this statement (another tutorial)
* `identx=Person` - is a reference to POJO `Person`, in this case in `pojo.qry`
* `colx=Person` - is a reference to POJO `Person`, in this case in `pojo.qry`
* `dbcol=person` - is a reference to `person` in `statements.qry`, which is DB table `PERSON`

In the case there are several tables in META SQL statement, the prefix can be used as in `dbcol=person=p`:

    INSERT_PERSON(CRUD,final=,identx=Person,colx=Person,dbcol=person=p)=
      insert into %%p.PERSON (%ID, %FIRST_NAME, %LAST_NAME, %DATE_OF_BIRTH, %SSN, %VERSION)
      {= values (:id^^seq=SEQ1, :firstName, :lastName, :dateOfBirth, :ssn, :version) }
    ;

In the META SQL header can be placed also a filter, which is in this case related only to this statement, like in the following snippet:

    SELECT_PERSON(QRY,BOPT=SURROUND_QUERY_LIKE_PARTIAL=true,final=,identx=Person,colx=Person,dbcol=person=p,dbcol=personLibrary=p1,dbcol=media=m...
      select %p.ID @id^^id, %p.FIRST_NAME @firstName, %p.LAST_NAME @lastName, ...

In the case the Boolean named filter `SURROUND_QUERY_LIKE_PARTIAL` is set to `true`. For more info please see the new features in SQLP 1.9.0.

All these control directives in turn switch on the validation and content assist. The content assist can also help to establish the control directives itself (using `Ctrl+Space`).

###POJO modelling and generation
There are new methods in POJO models:

