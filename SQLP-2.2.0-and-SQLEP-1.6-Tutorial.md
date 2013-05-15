###Notice - The tutorial is updated for SQLP 2.2.0+ and SQLEP 1.6+ / Back to [[Tutorials]]

###Introduction
The new features of the SQL Processor (SQLP) version 2.2.0 and the SQL Processor Eclipse Plugin (SQLEP) version 1.6.0 are

* a new dynamic SQL operator `::=` in the runtime
* a new static SQL operator `$$=` in the runtime
* the pojogen generates POJO attributes to control dynamic SQL operators
* extended POJO grammar for enums
* the pojogen generates enums based on DB column constrains
* extended POJO grammar for annotations
* the pojogen preserves POJO annotations 
* updated simple samples for dynamic SQL operator usage
* updated simple samples for enumerations usage

###Dynamic/Static SQL operators
The WHERE part of the META SQL query can be written in the next fashion

    {= where
      {& %c.ID ::= :id }
      {& %c.PERSON_ID ::= :person.id }
      {& %c.TYPE $$= :type }
      {& UPPER(%c.ADDRESS) like :+address }
      {& %c.PHONE_NUMBER ::= :phoneNumber }
    }

The SQLP generates the final ANSI SQL query based on dynamic or static input values. The operators

* `::=` - dynamic SQL  operator
* `$$=` - static SQL  operator

are evaluated to value `=` by default. It can be changed in the case the POJO for dynamic/static input values has special attributes. 

Every SQL operator is evaluated in the context of the related dynamic/static input attribute. So in the SQL fragment

      {& %c.ID ::= :id }

the dynamic SQL operator is related to the dynamic input attribute `:id`. In the case there's a dynamic input attribute `idOp`, which is not null, it's value is used for this operator. In the SQL fragment

      {& %c.TYPE $$= :type }

the static SQL operator is related to the dynamic input attribute `:type`. In the case there's a static input attribute `typeOp`, which is not null, it's value is used for this operator. The advanced SQL operator notation can be

      {& %c.ID ::Op1 :id }
 
The `Op1` can be in fact any identifier. In this case the value of the input attribute `idOp1` is taken.

We can force the SQLEP to generate SQL operators in `SELECT` queries using the next control directive 

    metagen-generate-operators;

At the same time we can force the SQLEP to generate special attributes in POJOs for SQL operators using the next control directive

    pojogen-generate-operators Op;

After POJOs generation we can see in `pojo.qry` that new modifier `operators` is used with the value `Op`

    pojo Contact serializable 1 operators Op {
      id : java.lang.Long primaryKey index 1
      person :: Person required index 2
      phoneNumber : java.lang.String
    ...

In the generated JAVA source file we can see, that for every attribute `id`, `firstName` (,...) there are also STRING attributes `idOp`, `firstNameOp`, and so on. The usage in the runtime is rather straightforward

    Contact contact = new Contact();
    contact.setPhoneNumber("444-555-6666");
    contact.setPhoneNumberOp("<>");

In this case the WHERE fragment

    {& %c.PHONE_NUMBER ::= :phoneNumber }

is evaluated in the runtime to

    AND c.PHONE_NUMBER <> ?

In the case the attribute `phoneNumberOp` is null, the SQL fragment in the runtime is

    AND c.PHONE_NUMBER = ?

We can assign one special value to the operator

    contact.setPhoneNumberOp("is null");
     
In this case the value of the attribute `phoneNumber` is ignored and the SQL fragment in the runtime is

    AND c.PHONE_NUMBER is null

###SQL operators and Maps
To prevent bloating POJOs with lot of attributes, special Map based attribute can be utilized. For this case we can use the next control directive

    pojogen-generate-operators;

After POJOs generation we can see in `pojo.qry` that new modifier `operators` is used 

    pojo Contact serializable 1 operators {
      id : java.lang.Long primaryKey index 1
      person :: Person required index 2
      phoneNumber : java.lang.String
    ...

In the generated JAVA source file we can see the new enumeration `OpAttribute`, which defines values for every attribute

    public enum OpAttribute {
      id, person, type, address, phoneNumber
    }

and finally the map with a couple of methods

    private Map<String, String> operators;

In the case in the runtime the SQLP doesn't find the attributes `xxxOp`, it tries this map to get values for the SQL operators. The usage is again rather straightforward

    Contact contact = new Contact();
    contact.setPhoneNumber("444-555-6666");
    contact.setOp("<>", Contact.OpAttribute.phoneNumber);

In this case the WHERE fragment

    {& %c.PHONE_NUMBER ::= :phoneNumber }

is evaluated in the runtime to

    AND c.PHONE_NUMBER <> ?

In the case there is no value for `Contact.OpAttribute.phoneNumber`, the SQL fragment in the runtime is

    AND c.PHONE_NUMBER = ?

We can assign one special value to the operator

    contact.setNullOp(Contact.OpAttribute.phoneNumber);
     
In this case the value of the attribute `phoneNumber` is ignored and the SQL fragment in the runtime is

    AND c.PHONE_NUMBER is null

For more usage please see the sample [[https://github.com/hudec/sql-processor/blob/master/simple-samples/simple-hsqldb/src/main/java/org/sample/Main.java]].

###Enumerations
The Xtext grammar has been extended to enable enumerations modelling. The Enum definition is simple

    enum ContactType serializable 1  {
      value : java.lang.Integer
      HOME ::: 0
      BUSSINESS ::: 1
      ABROAD ::: 2
    }

    enum PersonGender serializable 1  {
      value : java.lang.String
      MALE ::: "M"
      FEMALE ::: "F"
      UNKNOWN ::: "0"
    }

So inside the package there are enums' definitions

      enum PersonGender {
        ...
      }

Enum can be accompanied with the modifiers

* prefix `final` - the Enum definition won't be overwritten in the case the pojos are generated from DB model
* postfix `extends AnotherPojo` - the result Java class extends AnotherPojo class
* postfix `serializable someNumber` - the result Java class is serializable with the specific value of serialVersionUID

Inside the Enum there are attribute and values definitions. The attribute can be of type `String` or `Integer`

    value : java.lang.String

The values follow one of the next patterns

      SYMBOLIC_NAME ::: "String value"
      SYMBOLIC_NAME ::: IntegerValue

For every modelled Enum the SQLEP generates one Java source file. In the runtime the SQLP automatically recognise the enumerations. More info can be found at [[Enumerations]].

###Enumerations based on constraints
Let say we have the next (HSQLDB) DDL

    CREATE TABLE PERSON
    ...
    ALTER TABLE PERSON ADD CONSTRAINT CHECK_PERSON_GENDER
      CHECK (GENDER IN ('M', 'F', '0'))
    ;
    CREATE TABLE CONTACT
    ALTER TABLE CONTACT ADD CONSTRAINT FK_CONTACT_PERSON
      FOREIGN KEY (PERSON_ID) REFERENCES PERSON (ID) ON DELETE CASCADE
    ;
The complete DDL can be seen at [[https://github.com/hudec/sql-processor/blob/master/simple-samples/simple-hsqldb/src/main/resources/hsqldb.ddl]].

The SQLEP automatically recognise these column check constraints. For every such constraint it generates one Enum definition in `pojo.qry`. The name of this enumeration is composed of the table name and the column name. We have only to assign the symbolic name for every enumeration value. This can be done in the following way

    pojogen-rename-columns CONTACT_TYPE I0->HOME I1->BUSSINESS I2->ABROAD; 
    pojogen-rename-columns PERSON_GENDER M->MALE F->FEMALE I0->UNKNOWN; 

We can utilize of course the content assist using the Ctrl-SPACE.

For the presented DDL the enumeration are generated as it can be seen in the previous paragraph. The POJOs have the enumeration based attributes

    pojo Contact serializable 1 operators {
      id : java.lang.Long primaryKey index 1
      type :: ContactType required
      ...
    }

    pojo Person serializable 1 operators {
      id : java.lang.Long primaryKey index 1
      gender :: PersonGender required
      ...
    }

This feature is available for the next databases

* DB2
* HSQLDB
* Informix
* MySQL
* Oracle
* PostgreSQL

In the case of any problem this behaviour can be disabled using the control directive

    pojogen-skip-check-constraints;

###Annotations
To enable modelling POJOs, which can be used for example in JPA based frameworks, the Xtext grammar has been extended. This is rather experimental feature. The best approach is to see an example

    package org.sqlproc.sample.catalog.model {

      import javax.persistence.Entity
      import javax.persistence.Table
      ...

      @Entity
      @Table ::: name "ITEM"
      @SequenceGenerator ::: name "seq_item", sequenceName "ITEM_SEQ", initialValue 100
      pojo Item serializable 1 {
        @Id
        @GeneratedValue ::: strategy :GenerationType AUTO, generator "seq_item"
        @Column ::: name "ITEMID"
        itemid : java.lang.Long primaryKey index 1
        ...

The full sample can be seen at [[https://github.com/hudec/sql-processor/blob/master/sql-samples/catalog-jpa/business/src/main/resources/pojo.qry]].

For every **POJO** there can be a couple of annotations using the prefix `@`. For every POJO attribute there can be a couple of annotations using the prefix `@`. For every POJO **getter** there can be a couple of annotations using the prefix `@@`. Finally for every POJO **setter** there can be a couple of annotations using the prefix `@@@`. Of course these annotations are going to be in the generated Java source files. 

Neither SQLP nor SQLEP internally works with annotations. So their definition is rather orthogonal for them. To preserve their definitions in `pojo.qry` in the case the POJOs are generated from DB, the next approach is recommended

* do not make POJOs definitions final (so delete this modifier in the case it's used)
* generate POJOs based on DB using the template pojogen. All annotations already defined for the generated POJOs are automatically taken into new POJOs definitions.
* delete old POJOs definitions