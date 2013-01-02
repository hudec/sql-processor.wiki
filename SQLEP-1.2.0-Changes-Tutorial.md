There's a new way how to write some control directives, namely

* **ident**, **identx** for dynamic input values identification (input forms)
* **col**, **colx** for output values identification (result classes)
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

The new way is to put these control directives alongside META SQL statements. This is the way, how the code generator works. So in `definitions.qry` there's only:

    table person PERSON;

and in `statements.qry`:

    INSERT_PERSON(CRUD,final=,identx=Person,colx=Person,dbcol=person)=
      insert into %%PERSON (%FIRST_NAME, %LAST_NAME, %DATE_OF_BIRTH, %SSN, %VERSION)
      {= values (:id^^idsel=SEL1, :firstName, :lastName, :dateOfBirth, :ssn, :version) }
    ;

