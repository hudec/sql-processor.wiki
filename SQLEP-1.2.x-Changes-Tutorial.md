###Notice - The tutorial is updated for SQLP 2 and SQLEP 1.3 / Back to [[Tutorials]]

###Introduction
The new features of the SQL Processor Eclipse Plugin (SQLEP) version 1.2.0 are

* on the fly database
* enhanced control directives
* POJO methods enumInit and toInit
* POJO methods enumDef and isDef
* indexes and sorting
* optimistic locking
* enhanced POJO generation

The new features of the SQL Processor Eclipse Plugin (SQLEP) version 1.2.1 is

* compound indexes

###Samples
All new features are presented in the samples [[Advances Samples]].

###On the fly database
Database can be created on the fly using the new control directive `database-ddl-create`, like in the following snippet in the `definitions.qry`:

    database-is-online;
    database-jdbc-driver org.hsqldb.jdbcDriver;
    database-has-url jdbc:hsqldb:mem:sqlproc;
    database-login-username sa;
    database-login-password "";
    database-ddl-create hsqldb.ddl; // should be located in the same directory as definitions.qry

After the IDE restart and opening `definitions.qry` (or writing `database-is-offline`, saving, `database-is-online` and again saving) the DDL script `hsqldb.ddl` is executed. In the case of HSQLDB the whole database is created on the fly in the memory before any further usage. Next the POJO modelling or any other DB usage can be utilized.

###Control directives
There's a new way how to write some control directives, namely

* **in**, **inx** for dynamic input values identification (input forms)
* **const**, **constx** for static input values identification (input forms)
* **out**, **outx** for output values identification (result classes)
* **tab** for database tables/columns identification

The old way (**no more valid**) is to have for example in `definitions.qry`:

    identx INSERT_PERSON Person;
    table person PERSON;
    dbcol INSERT_PERSON person;

and in `statements.qry`:

    INSERT_PERSON(CRUD)=
      insert into %%PERSON (%ID, %NAME)
      {= values (:id(type=long,seq=SEQ1), :name) }
    ;

The new way is to put these control directives alongside META SQL statements. This is the way, how the META SQL generator works. So in `definitions.qry` there's only:

    table person PERSON;

and in `statements.qry`:

    INSERT_PERSON(CRUD,final=,inx=Person,outx=Person,tab=person)=
      insert into %%PERSON (%ID, %FIRST_NAME, %LAST_NAME, %DATE_OF_BIRTH, %SSN, %VERSION)
      {= values (:id(seq=SEQ1), :firstName, :lastName, :dateOfBirth, :ssn, :version) }
    ;

It this statement the control directives are specified in the META SQL header and have the following meaning

* `final=` is the indicator for the META SQL generator to not overwrite this statement (another tutorial)
* `inx=Person` - is a reference to POJO entity `Person`, in this case in `pojo.qry`
* `outx=Person` - is a reference to POJO entity `Person`, in this case in `pojo.qry`
* `tab=person` - is a reference to `person` in `statements.qry`, which is DB table `PERSON`

In the case there are several tables in META SQL statement, the prefix can be used as in `tab=person=p`:

    INSERT_PERSON(CRUD,final=,inx=Person,outx=Person,tab=person=p)=
      insert into %%p.PERSON (%ID, %FIRST_NAME, %LAST_NAME, %DATE_OF_BIRTH, %SSN, %VERSION)
      {= values (:id(seq=SEQ1), :firstName, :lastName, :dateOfBirth, :ssn, :version) }
    ;

In the META SQL header can be specified also an optional feature, which is in this case related only to this statement, like in the following snippet:

    SELECT_PERSON(QRY,BOPT=SURROUND_QUERY_LIKE_PARTIAL=true,final=,inx=Person,outx=Person,tab=person=p,tab=personLibrary=p1,tab=media=m...
      select %p.ID @id(id), %p.FIRST_NAME @firstName, %p.LAST_NAME @lastName, ...

In this case the Boolean named optional feature `SURROUND_QUERY_LIKE_PARTIAL` is set to `true`. For more info please see the Tutorial [[SQLP 1.9.x Changes Tutorial]].

All these control directives in turn switch on the validation and content assist. The content assist can also help to establish the control directives itself (using `Ctrl+Space`).

###POJO methods enumInit and toInit
There is a new method `enumInit` in POJO models, like in the POJO `Person` in the following example:

    enumInit ::: library contacts

The related enum in the generated Java class is created:

    public enum Association {
      library, contacts
    }

The enum `Association` is automatically generated for all POJO associations (many-to-one and one-to-many) in the case the following is in the `definition.qry`:
  
    pojogen-generate-methods enumInit;
  
Another alternative is to have the method `toInit`, as can be seen in [[https://github.com/hudec/sql-processor/blob/master/sql-samples/simple-jdbc-crud/src/main/resources/pojo.qry]]:

    toInit ::: library contacts

The related methods and enum are generated, as can be seen in the [[https://github.com/hudec/sql-processor/blob/master/sql-samples/simple-jdbc-crud/src-gen/org/sqlproc/sample/simple/model/Person.java]].

The enum `Association` and methods `xxxInit` are automatically generated for all POJO associations (many-to-one and one-to-many) in the case the following is in the `definition.qry`:
  
    pojogen-generate-methods toInit;

The usage is the following - in the META SQL (which can be also generated) we can have

    GET_PERSON(CRUD,final=,inx=Person,outx=Person,tab=person=p,tab=personLibrary=p1,tab=media=m,...
      select %p.ID @id(id), %p.FIRST_NAME @firstName, %p.LAST_NAME @lastName, ...
         {? :library(call=toInit) | , %m1.MEDIA_ID @library==movie.id(id), ...}
         {? :contacts(call=toInit) | , %c.ID @contacts.id(id), ...}
      from %%PERSON p
      {? :library(call=toInit) | left join %%PERSON_LIBRARY p1 on %p.ID = %p1.PERSON_ID ...}
      {? :contacts(call=toInit) | left join %%CONTACT c on %p.ID = %c.PERSON_ID ...}
    ...

In the case the method `toInit` for value `library` returns `true`, the select of table `PERSON` is joined to the table `PERSON_LIBRARY`. In the case the method `toInit` for value `contacts` returns `true`, the select of table `PERSON` is joined to the table `CONTACT`.

It can be activated like in the following snippet

    Person person = new Person();
    person.setId(andrej.getId());
    person.setInit(Person.Association.contacts.name());
    person.setInit(Person.Association.library.name());
    Person p = personDao.get(person);

###POJO methods enumDef and isDef
There is a new method `enumDef` in POJO models, like in the POJO `Person` in the following example:

    enumDef ::: dateOfBirth ssn passport

The related enum in the generated Java class is created:

    public enum Attribute {
      dateOfBirth, ssn, passport
    }

The enum `Attribute` is automatically generated for all POJO attributes, which can have `NULL` value in DB (they are not required) in the case the following is in the `definition.qry`:
  
    pojogen-generate-methods enumDef;
  
Another alternative is to have the method `isDef`, as can be seen in [[https://github.com/hudec/sql-processor/blob/master/sql-samples/simple-jdbc-crud/src/main/resources/pojo.qry]]:

    isDef ::: dateOfBirth ssn passport

The related methods and enum are generated, as can be seen in the [[https://github.com/hudec/sql-processor/blob/master/sql-samples/simple-jdbc-crud/src-gen/org/sqlproc/sample/simple/model/Person.java]].

The enum `Attribute` and methods `xxxNull` are automatically generated for all POJO attributes, which can have `NULL` value in DB (the are not required) in the case the following is in the `definition.qry`:
  
    pojogen-generate-methods isDef;

The usage is the following - in the META SQL (which can be also generated) we can have

    UPDATE_PERSON(CRUD,final=,inx=Person,outx=Person,tab=person)=
      update %%PERSON
      {= set
      { ,%FIRST_NAME = :firstName(call=isDef) }
      { ,%LAST_NAME = :lastName(call=isDef) }
      { ,%DATE_OF_BIRTH = :dateOfBirth(call=isDef) }
      { ,%SSN = :ssn(call=isDef) }
      ...
    }

It the case the attribute `firstName` is `null` in the POJO `Person`

  * if the method `isDef` for value `firstName` returns `true`, the row in the table `PERSON` is updated with `NULL` value 
  * otherwise the SQLP ignores the update statement `{ ,%FIRST_NAME = :firstName(call=isDef) }`

The same is true for the attributes `lastName` and `dateOfBirth`. It can be activated like in the following snippet

    Person person = new Person();
    person.setId(1L);
    person.setFirstName("Andrioša");
    person.setNull(Person.Attribute.ssn);
    int count = personDao.update(person);

###Indexes
There's a new attribute postfix `index` like in the following POJO snippet

    final pojo Person serializable 1  {
      id : java.lang.Long primaryKey index 1
      firstName : java.lang.String required
      lastName : java.lang.String required index 2
      dateOfBirth : java.util.Date
      ...
    }

In this case the following constant values are created in the `Person` class

    public class Person extends BaseModelImpl implements Serializable {
      public static final int ORDER_BY_ID = 1;
      public static final int ORDER_BY_LAST_NAME = 2;
      ...
    }

This constant values can be in turn used to control the ordering of the SELECT output. To achieve this goal, the META SQL statement should contain the appropriate ordering directives. For more information please see the Tutorial [[SQLEP 1.2.x META SQL generation]]. In the case the POJOs are generated based on DB model, all attributes have assigned indexes based on DB indexes. 

###Optimistic locking
There's a new attribute postfix `optLock` like in the following POJO snippet

    final pojo Person serializable 1  {
      ...
       ssn : java.lang.String
       version : java.lang.Integer optLock
       passport : java.lang.String
      ...
    }

In this case the related generated UPDATE and DELETE META SQL statements are built in a special fashion. The DB column `VERSION` and the attribute `version` are used in the optimistic locking mechanism. For more information please see the Tutorial [[SQLEP 1.2.x META SQL generation]]. 

In the case in the `definitions.qry` there is a control directive 

    pojogen-version-column VERSION;

the generated POJOs attributes with the name `version` have assigned this postfix `optLock`. 

###POJO generation
As it can be seen from the previous samples, the control directive `pojogen-generate-methods` for methods generation can have now the next values

* toString
* equals
* hashCode
* isDef
* toInit
* enumDef
* enumInit

The next control directives related to POJO generation are new in this SQLEP release

* `pojogen-generate-wrappers` - all attributes of native types are generated as wrapper classes (`int` -> `Integer`, and so on)
* `make-it-final` - all POJOS are generated with the `final` modifier. In this case the next POJO generation skip these final POJOs
* `version-column` - assigns the name of DB column (= POJO attribute), which can be used for the optimistic locking. For more details please see the tutorial describing META SQL generation.
* `not-abstract-tables` - suppress POJO to be abstract (for example for any kind of inheritance)

###Compound indexes
There's a new method `index=NNN` like in the following POJO snippet

    final pojo Person serializable 1  {
      id : java.lang.Long primaryKey
      firstName : java.lang.String required
      lastName : java.lang.String required
      ...
      index=1 ::: id
      index=2 ::: lastName firstName
      index=3 ::: lastName
    }

As it can be seen, the second index is in fact a compound index on attributes `lastName` and `firstName`. In this case the following constant values are created in the `Person` class

    public class Person extends BaseModelImpl implements Serializable {
      public static final int ORDER_BY_ID = 1;
      public static final int ORDER_BY_LAST_NAME_FIRST_NAME = 2;
      public static final int ORDER_BY_LAST_NAME = 3;
      ...
    }

This constant values can be in turn used to control the ordering of the SELECT output. To achieve this goal, the META SQL statement should contain the appropriate ordering directives. For more information please see the Tutorial [[SQLEP 1.2.x META SQL generation]]. In the case the POJOs are generated based on DB model, all POJOs have assigned methods `index=NNN` based on DB indexes. 
