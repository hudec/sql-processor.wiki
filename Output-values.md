###Notice - The tutorial is updated for SQLP 2 and SQLEP 1.3 / Back to [[Tutorials]]

An output value can be accompanied with  a list of **modifiers** enclosed in parenthesis. The schema of an output value in implicit mapping rule (=column) with a list of modifiers is shown here: 

[[column3.png]]
[[column4.png]]

The schema of an output value in expliicit mapping rule (=mappingItem) with a list of modifiers is shown here: 

[[mappingItem3.png]]
[[mappingItem4.png]]

* _IDENT_ or _IDENT_DOT_ is a Java identifier. There can be also a _NUMBER_, which can be used in stored procedures handling.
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

A mapping rule can be extended with the information about the type. This type defines a mapping from a JDBC datatype to a Java type (known as a **META type**) and is described in a composed type conversion prescription. 
The transformation from an JDBC datatype is done in two steps

* in the first step there's invoked a standard mapping mechanism based on the stack devoted type and/or a Java type. The stack devoted type can be for example a JDBC type or a Hibernate type.
* in the optional second step a possible conversion of an output value is done inside the SQL Processor engine

In most cases it's not necessary to define a META type. A Java type of an output value attribute (of a result class) is enough for this transformation. It's required only in special cases, like binary data, enumeration based output values and so on.

The schema of an explicit mapping rule with a META type is shown here: 

[[mappingType.jpg]]

The schema of an implicit mapping rule with a META type is shown here: 

[[column.jpg]]

* the last _IDENT_ is an identifier of a META type

###JDBC META types
The SQL Processor has defined a list of already provided JDBC META types. These types are used in the case the SQL Processor works on top of the JDBC stack or the Spring DAO stack.

Every META type has the name(s) (=IDENT in the previous schema), the related Java type(s) and the JDBC type. These types are inside the package `org.sqlproc.engine.jdbc.type` and they have to implement the contracts `SqlProviderType` and `JdbcSqlType`. The repository of all JDBC META types is implemented in the class [[https://github.com/hudec/sql-processor/blob/master/sql-processor/src/main/java/org/sqlproc/engine/jdbc/type/JdbcTypeFactory.java]], where you can see the actual list of these types.

These types can be explicitly declared in the META SQL statements. **In the case the META types aren't defined explicitly in the META SQL statement, they are implicitly derived from the Java type of input values.**

The example with a mapping rule based on the explicitly defined META types 

    QUERY(QRY)=
      select t.t_int n_int, t.t_int, t.t_long n_long, t.t_long, t.t_byte n_byte, t.t_byte,
      t.t_short n_short, t.t_short, t.t_float n_float, t.t_float, t.t_double n_double, t.t_double,
      t.t_char n_char, t.t_char, t.t_string,
      t.t_time, t.t_date, t.t_datetime, t.t_timestamp,
      t.t_timestamp t_timestamp_as_date, t.t_timestamp t_timestamp_as_time, t.t_timestamp t_timestamp_as_datetime,
      t.t_boolean n_boolean, t.t_boolean
      from TYPES t
      where id=1
    ;
    QUERY(OUT)=
      n_int$int t_int$int
      n_long$long t_long$long
      n_byte$byte t_byte$byte
      n_short$short t_short$short
      n_float$float t_float$float
      n_double$double t_double$double
      n_char$char t_char$char
      t_string$string
      t_time$time t_date$date t_datetime$datetime t_timestamp$timestamp
      t_timestamp_as_date$date t_timestamp_as_time$time t_timestamp_as_datetime$datetime
      n_boolean$boolean t_boolean$boolean
    ;

###Hibernate META types
The SQL Processor has defined a list of already provided Hibernate META types. These types are used in the case the SQL Processor works on top of the Hibernate stack.

Every META type has the name(s) (=IDENT in the previous schema), the related Java type(s) and the Hibernate type. These types are inside the package `org.sqlproc.engine.hibernate.type` and they have to implement the contract `SqlProviderType`. The repository of all Hibernate META types is implemented in the class [[https://github.com/hudec/sql-processor/blob/master/sql-processor-hibernate/src/main/java/org/sqlproc/engine/hibernate/type/HibernateTypeFactory.java]], where you can see the actual list of these types.

These types can be explicitly declared in the META SQL statements. **In the case the META types aren't defined explicitly in the META SQL statement, they are implicitly derived from the Java type of input values.**

Moreover, there's a special Hibernate type with the prefix `h_` in its _IDENT_ (name). This type is implemented in the class `HibernateType` and is in fact the direct extension of the Hibernate type (in package `org.hibernate.type`). The full name consists of the prefix `h_` and the upper case name of the required Hibernate type.

The example with a mapping rule based mainly on explicitly defined Hibernate types 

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
      where id=1
    ;
    QUERY(OUT)=
      n_int$h_INTEGER t_int$h_INTEGER
      n_long$h_LONG t_long$h_LONG
      n_byte$h_BYTE t_byte$h_BYTE
      n_short$h_SHORT t_short$h_SHORT
      n_float$h_FLOAT t_float$h_FLOAT
      n_double$h_DOUBLE t_double$h_DOUBLE
      n_char$h_CHARACTER t_char$h_CHARACTER
      t_string$h_STRING
      t_time$h_TIME t_date$h_DATE t_datetime$h_TIMESTAMP t_timestamp$h_TIMESTAMP
      t_timestamp_as_date$h_DATE t_timestamp_as_time$h_TIME t_timestamp_as_datetime$h_TIMESTAMP
      n_boolean$h_BOOLEAN t_boolean$h_BOOLEAN
      t_big_integer$h_BIG_INTEGER t_big_decimal$h_BIG_DECIMAL
      an_byte$h_BINARY at_byte$h_WRAPPER_BINARY a_text$h_TEXT
      a_blob$h_BLOB a_clob$h_CLOB
    ;

For more detailed definitions of the related db table structure and the related result class definition for this example please see Junit tests for the SQL Processor.


###META types extension
A META type definition can be extended with a supplementary information. The treatment of this supplementary information depends on the context in which it is used.

The schema of an explicit mapping rule with an extended META type is shown here: 

[[mappingValues.jpg]]

The schema of an implicit mapping rule with an extended META type is shown here: 

[[column2.jpg]]

* the second _CARET_ is a character caret `^` - it is used to separate a META type definition from a supplement information definition
* _IDENT_ or _NUMBER_ after the second CARET – any text or numeric value, which is used as a supplement information. In this version of the SQL Processor the next supplement keys are supported
    * **id** – to identify the identity column. For the usage please see the tutorial [[Associations Tutorial]] or [[Inheritance Tutorial]].
* in the case the supplement information is in form _IDENT EQUALS IDENT_, the first _IDENT_ is a key, and the second _IDENT_ is a value. In this version of the SQL Processor the next supplement keys are supported
    * **type** is the type of the embedded attribute in a search form. It's used mainly in the case the embedded attribute is a container. For the usage please see the tutorial [[Associations Tutorial]].
    * **gtype** is the generic type of the embedded attribute in a search form. It's used mainly in the case the embedded attribute is of abstract type. For the usage please see the tutorial [[Inheritance Tutorial]].

###Custom types
Sometimes the internal META types can't handle all types of possible transformations between the input/output values and database column types. For this case it's possible to register custom META types.

For the explanation and the usage example please see the tutorial [[Custom Types Tutorial]].
