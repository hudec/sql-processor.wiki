A dynamic or static input value can be accompanied with  a list of modifiers enclosed in parenthesis. One type of the modifier is an information about the type. The type defines a mapping from a Java type to a JDBC datatype and is known as a **META type**. The transformation to a JDBC datatype is done in two steps

* in the **first step** a possible conversion of input value is done inside the SQL Processor engine
* in the **second step** there's invoked a standard mapping mechanism based on the stack devoted type and/or a Java type. The stack devoted type can be for example a JDBC type or a Hibernate type.

In most cases it's not necessary to define a META type. A Java type of an input value attribute (of a search form) is enough for this transformation. It's required only in special cases, like binary data.

The schema of a dynamic input value (=identifier) with a list of modifiers is shown here: 

[[identifier4.jpg]]

The schema of a static input value (=constant) with a list of modifiers is shown here: 

[[constant4.jpg]]

* _EQUALS_ is a character `=`, _LESS_THAN_ is a character `<`and _MORE_THAN_ is a character `>` - all of them are used in stored procedures handling. For more information please see [[Stored Procedures Tutorial]].
* _PLUS_ is a character `+`, _MINUS_ is a character `-` - all of them are used for uppercase/lowercase conversion of the input value
* _IDENT_ or _IDENT_DOT_ is Java identifier. There can be also a _NUMBER_, which can be used in stored procedures handling.
* _LPAREN_ is a character `(` - it is used to separate an input value definition from modifiers definition
* _IDENT_ after the _LPAREN_ is a modifier (for example a META type) 
* _NUMBER_ after the _LPAREN_ is a value modifier 
* _COMMA_ is a character `,` - it is used to separate multiple modifiers in parenthesis
* _RPAREN_ is a character `)` - it is used to separate an input value definition from modifiers definition

Modifiers can be attached also to a partial input value. In this case it's a partial modifier. The example of standard modifier is a META type `(type=date)`

    ANSI_BASIC_3(QRY)=
      select %p.ID @id, %p.NAME_FIRST @name.first, %p.BIRTHDATE @birthDate(type=date)
      from %%PERSON p
    ;

You can see, that the META type has to have a prefix `type`. The example of a partial modifier is a generic type `(gtype=movie)` used for example in inheritance 

    BASIC_2_LEFT_JOIN_2(QRY)=
      select l.ID @id(type=long,id), pm.ID @media.id(type=long,id), 
             m.TITLE @media.media(gtype=movie)title, m.ID @media.media.id(type=long,id)
      from LIBRARY l left join PHYSICALMEDIA pm on l.ID = pm.LIBRARY
      left join MEDIA_PHYSICALMEDIA mpm on mpm.PHYSICALMEDIA = pm.ID
      left join MEDIA m on m.ID = mpm.MEDIA
    ;


###JDBC META types
The SQL Processor has defined a list of already provided JDBC META types. These types are used in the case the SQL Processor works on top of the JDBC stack or the Spring DAO stack.

Every META type has the name(s) (=IDENT in the previous schema), the related Java type(s) and the JDBC type. These types are inside the package `org.sqlproc.engine.jdbc.type` and they have to implement the contracts `SqlProviderType` and `JdbcSqlType`. The repository of all JDBC META types is implemented in the class [[https://github.com/hudec/sql-processor/blob/master/sql-processor/src/main/java/org/sqlproc/engine/jdbc/type/JdbcTypeFactory.java]], where you can see the actual list of these types.

These types can be explicitly declared in the META SQL statements. **In the case the META types aren't defined explicitly in the META SQL statement, they are implicitly derived from the Java type of input values.**

Here is a simple example with the explicitly defined types of input values: 

    QUERY(QRY)=
      select t.t_int n_int, t.t_int, t.t_long n_long, t.t_long, t.t_byte n_byte, t.t_byte,
      t.t_short n_short, t.t_short, t.t_float n_float, t.t_float, t.t_double n_double, t.t_double,
      t.t_char n_char, t.t_char, t.t_string,
      t.t_time, t.t_date, t.t_datetime, t.t_timestamp,
      t.t_timestamp t_timestamp_as_date, t.t_timestamp t_timestamp_as_time, t.t_timestamp t_timestamp_as_datetime,
      t.t_boolean n_boolean, t.t_boolean,
      t.t_big_integer, t.t_big_decimal,
      t.a_byte an_byte, t.a_byte at_byte, t.a_text,
      t.a_blob, t.a_clob
      from TYPES t
      {= where
       {& t_int = :t_int(type=int)}
       {& t_long = :t_long(type=long)}
       {& t_byte = :t_byte(type=byte)}
       {& t_short = :t_short(type=short)}
       {& t_float = :t_float(type=float)}
       {& t_double = :t_double(type=double)}
       {& t_char = :t_char(type=char)}
       {& t_string = :t_string(type=string)}
       {& t_boolean = :t_boolean(type=boolean)}
       {& t_date = :t_date(type=date)}
       {& t_time = :t_time(type=time)}
       {& t_datetime = :t_datetime(type=datetime)}
       {& t_timestamp = :t_timestamp(type=timestamp)}
       {& t_date = :t_timestamp_as_date(type=date)}
       {& t_time = :t_timestamp_as_time(type=time)}
       {& t_datetime = :t_timestamp_as_datetime(type=datetime)}
      }
    ;

###Hibernate META types
The SQL Processor has defined a list of already provided Hibernate META types. These types are used in the case the SQL Processor works on top of the Hibernate stack.

Every META type has the name(s) (=IDENT in the previous schema), the related Java type(s) and the Hibernate type. These types are inside the package `org.sqlproc.engine.hibernate.type` and they have to implement the contract `SqlProviderType`. The repository of all Hibernate META types is implemented in the class [[https://github.com/hudec/sql-processor/blob/master/sql-processor-hibernate/src/main/java/org/sqlproc/engine/hibernate/type/HibernateTypeFactory.java]], where you can see the actual list of these types.

These types can be explicitly declared in the META SQL statements. **In the case the META types aren't defined explicitly in the META SQL statement, they are implicitly derived from the Java type of input values.**

Moreover, there's a special Hibernate type with the prefix `h_` in its _IDENT_ (name). This type is implemented in the class `HibernateType` and is in fact the direct extension of the Hibernate type (in package `org.hibernate.type`). The full name consists of the prefix `h_` and the upper case name of the required Hibernate type.

Here is another simple example with the explicitly defined Hibernate types of input values: 

    QUERY(QRY)=
     select t.t_int n_int, t.t_int, t.t_long n_long, t.t_long, t.t_byte n_byte, t.t_byte,
      t.t_short n_short, t.t_short, t.t_float n_float, t.t_float, t.t_double n_double, t.t_double,
      t.t_char n_char, t.t_char, t.t_string,
      t.t_time, t.t_date, t.t_datetime, t.t_timestamp,
      t.t_timestamp t_timestamp_as_date, t.t_timestamp t_timestamp_as_time, t.t_timestamp t_timestamp_as_datetime,
      t.t_boolean n_boolean, t.t_boolean,
      t.t_big_integer, t.t_big_decimal,
      t.a_byte an_byte, t.a_byte at_byte, t.a_text,
      t.a_blob, t.a_clob
      from TYPES t
      {= where
       {& t_int = :t_int^h_INTEGER)}
       {& t_long = :t_long(type=h_LONG)}
       {& t_byte = :t_byte(type=h_BYTE)}
       {& a_byte = :an_byte(type=h_BINARY)}
       {& t_short = :t_short(type=h_SHORT)}
       {& t_float = :t_float(type=h_FLOAT)}
       {& t_double = :t_double(type=h_DOUBLE)}
       {& t_char = :t_char(type=h_CHARACTER)}
       {& t_string = :t_string(type=h_STRING)}
       {& t_boolean = :t_boolean(type=h_BOOLEAN)}
       {& t_date = :t_date(type=h_DATE)}
       {& t_time = :t_time(type=h_TIME)}
       {& t_datetime = :t_datetime(type=datetime)}
       {& t_timestamp = :t_timestamp(type=h_TIMESTAMP)}
       {& t_date = :t_timestamp_as_date(type=h_DATE)}
       {& t_time = :t_timestamp_as_time(type=h_TIME)}
       {& t_datetime = :t_timestamp_as_datetime(type=datetime)}
      }
    ;

###META types extension
A META type definition can be extended with a supplementary information. The treatment of this supplementary information depends on the context in which it is used.

The schema of a dynamic input value (=identifier) with an extended META type is shown here: 

[[identifier3.jpg]]

The schema of a static input value (=constant) with an extended META type is shown here: 

[[constant3.jpg]]

* the second _CARET_ is a character caret `^` - it is used to separate a META type definition from a supplement information definition
* _IDENT_ or _NUMBER_ after the second CARET – any text or numeric value, which is used as a supplement information. In this version of the SQL Processor the next supplement keys are supported
    * **any** – to detect the _empty_ value and _true_ value, please see below
    * **null** – to detect the _empty_ value and _true_ value, please see below
    * **notnull** – to detect the _empty_ value and _true_ value, please see below
* in the case the supplement information is in form _IDENT EQUALS IDENT_, the first _IDENT_ is a key, and the second _IDENT_ is a value. In this version of the SQL Processor the next supplement keys are supported
    * **seq** – for a sequence usage inside an INSERT statement. For the usage please see the tutorial [[CRUD Tutorial]].
    * **idsel** – for a _SELECT_ query to obtain the value of the auto-generated identity. For the usage please see the tutorial [[CRUD Tutorial]].
    * any other value is the type of the embedded attribute in a search form. It's used mainly in the case the embedded attribute is a container.
    * any other value with a prefix `=` is the generic type of the embedded attribute in a search form. It's used mainly in the case the embedded attribute is of abstract type. For the usage please see the tutorial [[Inheritance Tutorial]].

The standard usage of this supplement information is in `isNotEmpty()` method to detect the “emptiness” of an input value:

* `:ident^metaType^any` or `$constant^metaType^any` is _non-empty_ for any input value. It's used to bind an input value to the final SQL query prepared statement without any restriction.
* `:ident^metaType^null` or `$constant^metaType^null` is _non-empty_ for null input value
* `:ident^metaType^notnull` or `$constant^metaType^notnull` is used to control the input values. In the case the input values is null, the `IllegalArgumentExcpetion` is thrown. 

Let's have a query

    QUERY(QRY)=
      select p.ID @id, p.NAME_FIRST @name.first, p.NAME_LAST @name.last
      from PERSON p
      {= where p.id = :id^long^any
      {& p.NAME_FIRST = :name.first^string^null}}
    ;

* in the case `:name.first` input value isn't null, the final SQL query will become `select p.ID id, p.NAME_FIRST first, p.NAME_LAST last from PERSON p where p.id = ?` 
* in the case `:name.first` input value is null, the final SQL query will become `select p.ID id, p.NAME_FIRST first, p.NAME_LAST last from PERSON p where p.id = ? AND  p.NAME_FIRST = ?` and null value is bounded to the condition `p.NAME_FIRST = ?`

Another standard usage of this supplement information is in `isTrue()` method to detect a boolean value in conditional query of type **IF**:

* `:ident^metaType^null` or `$constant^metaType^null` is true for null input value
* `:ident^metaType^someValue` or `$constant^metaType^someValue` is true for the case the input value is someValue

Let's have a query

    QUERY(QRY)=
      select p.ID @id, p.NAME_FIRST @name.first, p.NAME_LAST @name.last
      from PERSON p
      {= where
       {? :id^long^null | AND p.ID is null | AND p.ID = :id}
       {? :version^long^1 | AND (p.VERSION = 1 OR p.VERSION is null)}
      }
    ;

* in the case the input value `:id` is null, the condition `AND p.ID is null` will become a part of the final _WHERE_
* in the case the input value `:id` isn't null, the condition `AND p.ID = ?` will become a part of the final _WHERE_
* in the case the input value `:version` is `1`, the condition `AND (p.VERSION = 1 OR p.VERSION is null)` will become a part of the final _WHERE_

Mainly the supplement information **null** can help with databases, for which null value can't be bounded to the final SQL query prepared statement.

###Custom types
Sometimes the internal META types can't handle all types of possible transformations between the input/output values and database column types. For this case it's possible to register custom META types.

For the explanation and the usage example please see the tutorial [[Custom Types Tutorial]].
