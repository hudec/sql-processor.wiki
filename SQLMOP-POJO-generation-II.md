### The tutorial is updated for SQLP 3.1 and SQLMOP 2.6
**The next control directives have been changed: `pojo` to `is-pojo`, `table` to `is-table`, `procedure` to `is-procedure`, `function` to `is-function`.**

### Introduction
The more advanced feature of the SQLMOP are 

* On the fly database
* META SQL control directives
* META annotations #EnumInit and #ToInit
* META annotations #EnumDef and #IsDef
* META annotations #Index and #EnumIndex
* Compound indexes
* META annotation #Version
* Enhanced POJO generation
* Foreign keys preservation in POJO

### Samples
All new features are presented in the samples [[Advances Samples]].

###On the fly database
Database can be created on the fly using the new control directive `database-ddl-create`, like in the following snippet in the `definitions.qry`:

    database-is-online;
    database-jdbc-driver org.hsqldb.jdbcDriver;
    database-has-url jdbc:hsqldb:mem:sqlproc;
    database-login-username sa;
    database-login-password "";
    database-ddl-create hsqldb.ddl; // should be located in the same directory as definitions.qry

After the IDE restart and opening `definitions.model` and/or `definitions.meta` (or writing `database-is-offline`, saving, `database-is-online` and again saving) the DDL script `hsqldb.ddl` is executed. In the case of HSQLDB the whole database is created on the fly in the memory before any further usage. Next the POJO modelling or any other DB usage can be utilized.

### META SQL control directives
There's a new way how to write some control directives, namely

* **in** for dynamic input values identification (input forms)
* **const** for static input values identification (input forms)
* **out** for output values identification (result classes)
* **tab** for database tables/columns identification
* **ix** for order identification

These control directives have to be written alongside META SQL statements. This is the way, how the META SQL generator works. So in `definitions.meta` there's only:

    is-table person PERSON;
    is-pojo Person org.sqlproc.sample.simple.model.Person;

and in `statements.meta`:

    INSERT_PERSON(CRUD,final=,in=Person,out=Person,tab=person)=
      insert into %%PERSON (%ID, %FIRST_NAME, %LAST_NAME, %DATE_OF_BIRTH, %SSN, %VERSION)
      {= values (:id(seq=SEQ1), :firstName, :lastName, :dateOfBirth, :ssn, :version) }
    ;

It this statement the control directives are specified in the META SQL header and have the following meaning

* `final=` is the indicator for the META SQL generator to not overwrite this statement (another tutorial)
* `in=Person` - is a reference to POJO entity `Person` in `defintions.meta` (POJO itself is in pojo.model)
* `out=Person` - is a reference to POJO entity `Person` in `defintions.meta` (POJO itself is in pojo.model)
* `tab=person` - is a reference to `person` in `defintions.meta`, which is DB table `PERSON`

In the case there are several tables in META SQL statement, the prefix can be used as in `tab=person=p`:

    INSERT_PERSON(CRUD,final=,in=Person,out=Person,tab=person=p)=
      insert into %%p.PERSON (%ID, %FIRST_NAME, %LAST_NAME, %DATE_OF_BIRTH, %SSN, %VERSION)
      {= values (:id(seq=SEQ1), :firstName, :lastName, :dateOfBirth, :ssn, :version) }
    ;

There are also new META SQL prefixes
* for DB columns `%` like `%ID`
* for DB tables `%%` like `%%PERSON`

These prefixes help SQLMEP to identify DB artifacts. 

All these new control directives in turn switch on the validation and content assist. The content assist can also help to establish the control directives itself (using `Ctrl+Space`).

In the META SQL header there can be specified also an optional feature, which is in this case related only to this statement, like in the following snippet:

    SELECT_PERSON(QRY,BOPT=SURROUND_QUERY_LIKE_PARTIAL=true,final=,in=Person,out=Person,tab=person=p,tab=personLibrary=p1,tab=media=m...
      select %p.ID @id(id), %p.FIRST_NAME @firstName, %p.LAST_NAME @lastName, ...

In this case the Boolean named optional feature `SURROUND_QUERY_LIKE_PARTIAL` is set to `true`. For more info please see the Tutorial [[SQLP 1.9.x Changes Tutorial]].

### META annotations #EnumInit and #ToInit
There is a new attribute META annotation `#EnumInit` in POJO models, like in the POJO `Person` in the following example:

    #EnumInit
    #Attr java.util.List <Contact> contacts
    #EnumInit
    #Attr java.util.List <Media> library

The related enum in the generated Java class is created:

    public enum Association {
      library, contacts
    }

The enum `Association` is automatically generated for all POJO associations (many-to-one and one-to-many) in the case the following is in the `definition.model`:
  
    pojogen-generate-methods enumInit;
  
Another alternative is to have the attribute META annotation `#ToInit`, as can be seen in [[https://github.com/hudec/sql-processor/blob/master/sql-samples/simple-jdbc-crud/src/main/resources/pojo.model]]:

    #ToInit
    #Attr java.util.List <Contact> contacts
    #ToInit
    #Attr java.util.List <Media> library

The related methods and enum are generated, as can be seen in the [[https://github.com/hudec/sql-processor/blob/master/sql-samples/simple-jdbc-crud/src-gen/org/sqlproc/sample/simple/model/Person.java]].

The enum `Association` and methods `xxxInit()` are automatically generated for all POJO associations (many-to-one and one-to-many) in the case the following is in the `definition.model`:
  
    pojogen-generate-methods toInit;

The usage is the following - in the META SQL (which can be also generated) we can have

    GET_PERSON(CRUD,final=,in=Person,out=Person,tab=person=p,tab=personLibrary=p1,tab=media=m,...
      select %p.ID @id(id), %p.FIRST_NAME @firstName, %p.LAST_NAME @lastName, ...
         {? :library(call=toInit) | , %m1.MEDIA_ID @library==movie.id(id), ...}
         {? :contacts(call=toInit) | , %c.ID @contacts.id(id), ...}
      from %%PERSON p
      {? :library(call=toInit) | left join %%PERSON_LIBRARY p1 on %p.ID = %p1.PERSON_ID ...}
      {? :contacts(call=toInit) | left join %%CONTACT c on %p.ID = %c.PERSON_ID ...}
    ...

In the case the method `toInit()` for value `library` returns `true`, the select of table `PERSON` is joined to the table `PERSON_LIBRARY`. In the case the method `toInit()` for value `contacts` returns `true`, the select of table `PERSON` is joined to the table `CONTACT`.

It can be activated like in the following snippet

    Person person = new Person();
    person.setId(andrej.getId());
    person.setInit(Person.Association.contacts.name());
    person.setInit(Person.Association.library.name());
    Person p = personDao.get(person);

### META annotations #EnumDef and #IsDef
There is a new attribute META annotation `#EnumDef` in POJO models, like in the POJO `Person` in the following example:

    #EnumDef
    #Attr java.util.Date dateOfBirth
    #EnumDef
    #Attr String ssn
    #EnumDef
    #Attr String passport

The related enum in the generated Java class is created:

    public enum Attribute {
      dateOfBirth, ssn, passport
    }

The enum `Attribute` is automatically generated for all POJO attributes, which can have `NULL` value in DB (they are not required) in the case the following is in the `definition.model`:
  
    pojogen-generate-methods enumDef;
  
Another alternative is to have the attribute META annotation `#IsDef`, as can be seen in [[https://github.com/hudec/sql-processor/blob/master/sql-samples/simple-jdbc-crud/src/main/resources/pojo.model]]:

    #IsDef
    #Attr java.util.Date dateOfBirth
    #IsDef
    #Attr String ssn
    #IsDef
    #Attr String passport

The related methods and enum are generated, as can be seen in the [[https://github.com/hudec/sql-processor/blob/master/sql-samples/simple-jdbc-crud/src-gen/org/sqlproc/sample/simple/model/Person.java]].

The enum `Attribute` and methods `xxxNull()` are automatically generated for all POJO attributes, which can have `NULL` value in DB (the are not required) in the case the following is in the `definition.model`:
  
    pojogen-generate-methods isDef;

The usage is the following - in the META SQL (which can be also generated) we can have

    UPDATE_PERSON(CRUD,final=,in=Person,out=Person,tab=person)=
      update %%PERSON
      {= set
      { ,%FIRST_NAME = :firstName(call=isDef) }
      { ,%LAST_NAME = :lastName(call=isDef) }
      { ,%DATE_OF_BIRTH = :dateOfBirth(call=isDef) }
      { ,%SSN = :ssn(call=isDef) }
      ...
    }

It the case the attribute `firstName` is `null` in the POJO `Person`

  * if the method `isDef()` for value `firstName` returns `true`, the row in the table `PERSON` is updated with `NULL` value 
  * otherwise the SQLP ignores the update statement `{ ,%FIRST_NAME = :firstName(call=isDef) }`

The same is true for the attributes `lastName` and `dateOfBirth`. It can be activated like in the following snippet

    Person person = new Person();
    person.setId(1L);
    person.setFirstName("Andrioša");
    person.setNull(Person.Attribute.ssn);
    int count = personDao.update(person);

### META annotations #Index and #EnumIndex
There's a new attribute META annotation `#Index` like in the following POJO snippet

    #Pojo Person {
      #PrimaryKey #Index
      #Attr Long id
      #Required
      #Attr String firstName
      #Required #Index
      #Attr String lastName
      #IsDef
      #Attr java.util.Date dateOfBirth
      ...
    }

In this case the following constant values are created in the `Person` class

    public class Person extends BaseModelImpl implements Serializable {
      public final static String ORDER_BY_ID = "ID";
      public final static String ORDER_BY_LAST_NAME = "LAST_NAME";
      ...
    }

This META annotation is generated by default unless there the next control directive in `definitions.model`

    database-skip-indexes;

In the case there's a control directive in `definitions.model`

pojogen-generate-methods index;

the META annotation `#Index` is generated at the POJO level

    #Index(id) #Index(lastName) ...
    #Pojo Person {
      #PrimaryKey
      #Attr Long id
      ...
    }

This form is required in the case there are compound indexes in DB.

Another alternative is to have the attribute META annotation `#EnumIndex`, as can be seen in [[https://github.com/hudec/sql-processor/blob/master/sql-samples/simple-jdbc-crud/src/main/resources/pojo.model]]:

    #Pojo Person {
      #PrimaryKey #EnumIndex
      #Attr Long id
      #Required
      #Attr String firstName
      #Required #EnumIndex
      #Attr String lastName
      #IsDef
      #Attr java.util.Date dateOfBirth
      ...
    }

In this case the following enumeration `Order` is created in the `Person` class

    public enum Order {
      ID,
      LAST_NAME;
    }

The enum `Order` is automatically generated for all POJO attributes, which are indexes in DB in the case the following is in the `definition.model`:
  
    pojogen-generate-methods enumIndex;

These constant values or enumeration can be in turn used to control the ordering of the SELECT output. To achieve this goal, the META SQL statement should contain the appropriate ordering directives. For more information please see the Tutorial [[SQLMEP META SQL generation]]. In the case the POJOs are generated based on DB model, all attributes have assigned indexes based on DB indexes. 

### Compound indexes
In the case are compound indexes in DB, the next control directive in `definitions.model` is required to correctly handle them

pojogen-generate-methods index;

For example we have a compound index on top of column FIRST_NAME and LAST_NAME. In this case the model generated is the next one

    #Index(id) #Index(lastName)  #Index(firstName,lastName) ...
    #Pojo Person {
      #PrimaryKey
      #Attr Long id
      ...
    }

### META annotation #Version
There's a new attribute META annotation `#Version` like in the following POJO snippet

    #Pojo Person {
        ...
        #IsDef
        #Attr String ssn
        #Version
        #Attr Integer version
        #IsDef
        #Attr String passport
        ...
    }

In this case the related generated UPDATE and DELETE META SQL statements are built in a special fashion. The DB column `VERSION` and the attribute `version` are used in the optimistic locking mechanism. For more information please see the Tutorial [[SQLMEP META SQL generation]]. 

In the case in the `definitions.model` there is a control directive 

    pojogen-version-column VERSION;

the generated POJOs attributes with the name `version` have assigned this META annotation `#Version`. 

### Enhanced POJO generation
As it can be seen from the previous samples, the control directive `pojogen-generate-methods` for methods generation can have now the next values

* toString
* hashCode
* equals
* isDef
* enumDef
* toInit
* index
* enumInit
* enumIndex
* procId (will be described in more specific tutorial)

The next control directives related to POJO generation can also be utilized

* `pojogen-generate-wrappers` - all attributes of native types are generated as wrapper classes (`int` -> `Integer`, and so on)
* `make-it-final` - all POJOS are generated with the `final` modifier. In this case the next POJO generation skip these final POJOs
* `version-column` - assigns the name of DB column (= POJO attribute), which can be used for the optimistic locking. For more details please see the tutorial describing META SQL generation.
* `not-abstract-tables` - suppress POJO to be abstract (for example for any kind of inheritance)
* `database-index-types num1,num2,...` - in this case in the generated POJOs and META SQL statements (based on DB) there are indexes related artifacts of types num1,num2,.... For more information please see [[http://docs.oracle.com/javase/6/docs/api/java/sql/DatabaseMetaData.html#getIndexInfo%28java.lang.String,%20java.lang.String,%20java.lang.String,%20boolean,%20boolean%29]]. The standard processed types are 1 and 3.

### The foreign keys preservation in POJO
For the association **many-to-one** in the POJO the attribute is of related class type. In some cases we want to establish also the attribute, which is in fact the foreign key. For example in the `definitions.model` we have

    pojogen-preserve-foreign-keys CONTACT;

In the generated `pojo.mode` we have 

    #Pojo Contact {
      ...
      #ToInit #Required #Index #IsPojo #UpdateCol(id,personId)
      #Attr Person person
      ...
      #CreateCol(person,id)
      #Attr Long personId
    }

And in the generated Java class we have the following code

    private Person person;
  
    public Person getPerson() {
      return person;
    }
  
    public void setPerson(Person person) {
      this.person = person;
      if (this.person != null)
        this.personId = this.person.getId();
    }
  
    public Contact _setPerson(Person person) {
      this.person = person;
      if (this.person != null)
        this.personId = this.person.getId();
      return this;
    }

    private Long personId;
  
    public Long getPersonId() {
      return personId;
    }
  
    public void setPersonId(Long personId) {
      this.personId = personId;
      if (this.person == null)
          this.person = new Person();
      this.person.setId(personId);
    }
  
    public Contact _setPersonId(Long personId) {
      this.personId = personId;
      if (this.person == null)
          this.person = new Person();
      this.person.setId(personId);
      return this;
    }
