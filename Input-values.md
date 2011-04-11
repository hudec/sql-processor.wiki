A dynamic or static input value definition in META SQL can be extended with the information about the type. The type defines a mapping from a Java type to a JDBC datatype and is known as a **META type**. The transformation to a JDBC datatype is done in two steps

* in the **first step** a possible conversion of input value is done inside the SQL Processor engine
* in the **second step** there's invoked standard mapping mechanism based on the stack devoted type and/or a Java type. The stack devoted type can be for example a JDBC type or a Hibernate type.

In most cases it's not necessary to define a META type. A Java type of an input value attribute (of a search form) is enough for this transformation. It's required only in special cases, like binary data.

The schema of a dynamic input value (=identifier) with a META type is shown here: 

[[identifier2.jpg]]

The schema of a static input value (=constant) with a META type is shown here: 

[[constant2.jpg]]

* _CARET_ is a character caret `^` - it is used to separate an input value definition from a META type definition
* _IDENT_ after the _CARET_ is an identifier of a META type or an Hibernate type

###META types
The SQL Processor has defined a list of already provided META types on top of the JDBC stack. Every META type has the name(s) (=IDENT in the previous schema), the related Java type(s) and a JDBC type. These types are inside the package `org.sqlproc.engine.jdbc.type` and they have to implements the contracta `SqlProviderType` and `JdbcSqlType`.

**In the case the META type isn't defined explicitly in the META SQL statement, it's implicitly derived from a Java type of input value.**

The META types enumeration 

1. INT
* IDENT: 'int', 'integer'
* Java type:  Integer.class, int.class
* JDBC type: Types.INTEGER
2. LONG
* IDENT: 'long'
* Java type:  Long.class, long.class
3. BYTE
* IDENT: 'byte'
* Java type:  Byte.class, byte.class
4. BYTE_ARRAY
* IDENT: 'bytearr', 'bytearray', 'bytes'
* Java type:  byte[].class, Byte[].class
5. SHORT
* IDENT: 'short'
* Java type:  Short.class, short.class
6. STRING
* IDENT: 'string', 'str'
* Java type: String.class
7. CHAR
* IDENT: 'character', 'char'
* Java type:  Character.class, char.class
8. DATE
* IDENT: 'date'
* Java type: java.util.Date.class or any other type, which can be used as a parameter to the constructor of  org.joda.time.DateTime
* step 1: from the input value the time information is cut
* step 2: org.hibernate.Query.setTimestamp is invoked
9. FROMDATE
* IDENT: 'fromdate'
* Java type: java.util.Date.class or any other type, which can be used as a parameter to the constructor of  org.joda.time.DateTime
* step 1: the input value is rounded to the midnight before
* step 2: org.hibernate.Query.setTimestamp is invoked
10. TODATE
* IDENT: 'todate'
* Java type: java.util.Date.class or any other type, which can be used as a parameter to the constructor of  org.joda.time.DateTime
* step 1: the input value is rounded to the midnight after
* step 2: org.hibernate.Query.setTimestamp is invoked
11. TIME
* IDENT: 'time'
* Java type: java.util.Date.class or any other type, which can be used as a parameter to the constructor of  org.joda.time.DateTime
* step 1: from the input value the date information is cut
* step 2: org.hibernate.Query.setTimestamp is invoked
12. DATETIME
* IDENT: 'datetime'
* Java type: java.util.Date.class or any other type, which can be used as a parameter to the constructor of  org.joda.time.DateTime
* step 1: from the input value milliseconds are cut
* step 2: org.hibernate.Query.setTimestamp is invoked
13. TIMESTAMP 
* IDENT: 'timestamp', 'stamp'
* Java type: java.sql.Timestamp.class, java.util.Date.class
14. BOOLEAN
* IDENT: 'boolean', 'bool'
* Java type:  Boolean.class, boolean.class
15. FLOAT
* IDENT: 'float'
* Java type: Float.class, float.class
16. DOUBLE
* IDENT: 'double'
* Java type: Double.class, double.class
17. BIG_INTEGER
* IDENT: 'bigint', 'biginteger'
* Java type: BigInteger.class
18. BIG_DECIMAL
* IDENT: 'bigdec', 'bigdecimal'
* Java type: BigDecimal.class
19. ENUM_STRING
* IDENT: 'enumstring', 'estring'
* Java type: any String based enumeration value or any collection of String based enumeration values
20. ENUM_INT
* IDENT: 'einteger', 'eint'
* Java type: any Integer based enumeration value or any collection of Integer based enumeration values
21. HIBERNATE
* IDENT: 'h_' plus the name of the  Hibernate type
* Java type: any 
* step 1/2: based on the Hibernate type, org.hibernate.Query.setParameter is invoked
22. DEFAULT
* IDENT: -
* Java type: any 
* step 1/2: based on the Java type, the internal META type is derived. The next transformation is done based on this derived META type.

So, if the META type isn't defined explicitly, the META type DEFAULT is used, and the transformation is based on a Java type of an input value.

Here is a simple example with explicitly defined types of input values (META types): 
QRY_QUERY= \
  select t.t_int n_int, t.t_int, t.t_long n_long, t.t_long, t.t_byte n_byte, t.t_byte, \
  t.t_short n_short, t.t_short, t.t_float n_float, t.t_float, t.t_double n_double, t.t_double, \
  t.t_char n_char, t.t_char, t.t_string, \
  t.t_time, t.t_date, t.t_datetime, t.t_timestamp, \
  t.t_timestamp t_timestamp_as_date, t.t_timestamp t_timestamp_as_time, t.t_timestamp t_timestamp_as_datetime, \
  t.t_boolean n_boolean, t.t_boolean, \
  t.t_big_integer, t.t_big_decimal, \
  t.a_byte an_byte, t.a_byte at_byte, t.a_text, \
  t.a_blob, t.a_clob \
  from TYPES t \
  {= where \
   {& t_int = :t_int^int} \
   {& t_long = :t_long^long} \
   {& t_byte = :t_byte^byte} \
   {& t_short = :t_short^short} \
   {& t_float = :t_float^float} \
   {& t_double = :t_double^double} \
   {& t_char = :t_char^char} \
   {& t_string = :t_string^string} \
   {& t_boolean = :t_boolean^boolean} \
   {& t_date = :t_date^date} \
   {& t_time = :t_time^time} \
   {& t_datetime = :t_datetime^datetime} \
   {& t_timestamp = :t_timestamp^timestamp} \
   {& t_date = :t_timestamp_as_date^date} \
   {& t_time = :t_timestamp_as_time^time} \
   {& t_datetime = :t_timestamp_as_datetime^datetime} \
  }


Here is another simple example with explicitly defined types of input values (Hibernate types): 
QRY_QUERY= \
 select t.t_int n_int, t.t_int, t.t_long n_long, t.t_long, t.t_byte n_byte, t.t_byte, \
  t.t_short n_short, t.t_short, t.t_float n_float, t.t_float, t.t_double n_double, t.t_double, \
  t.t_char n_char, t.t_char, t.t_string, \
  t.t_time, t.t_date, t.t_datetime, t.t_timestamp, \
  t.t_timestamp t_timestamp_as_date, t.t_timestamp t_timestamp_as_time, t.t_timestamp t_timestamp_as_datetime, \
  t.t_boolean n_boolean, t.t_boolean, \
  t.t_big_integer, t.t_big_decimal, \
  t.a_byte an_byte, t.a_byte at_byte, t.a_text, \
  t.a_blob, t.a_clob \
  from TYPES t \
  {= where \
   {& t_int = :t_int^h_INTEGER} \
   {& t_long = :t_long^h_LONG} \
   {& t_byte = :t_byte^h_BYTE} \
   {& a_byte = :an_byte^h_BINARY} \
   {& t_short = :t_short^h_SHORT} \
   {& t_float = :t_float^h_FLOAT} \
   {& t_double = :t_double^h_DOUBLE} \
   {& t_char = :t_char^h_CHARACTER} \
   {& t_string = :t_string^h_STRING} \
   {& t_boolean = :t_boolean^h_BOOLEAN} \
   {& t_date = :t_date^h_DATE} \
   {& t_time = :t_time^h_TIME} \
   {& t_datetime = :t_datetime^datetime} \
   {& t_timestamp = :t_timestamp^h_TIMESTAMP} \
   {& t_date = :t_timestamp_as_date^h_DATE} \
   {& t_time = :t_timestamp_as_time^h_TIME} \
   {& t_datetime = :t_timestamp_as_datetime^datetime} \
  }

META types extension
A META type definition can be extended with a supplementary information. The treatment of this supplementary information depends on the context in which it is used.

The schema of a dynamic input value (=identifier) with an extended META type is shown here: 


The schema of a static input value (=constant) with an extended META type is shown here: 


the second CARET is a character caret '^' - it is used to separate a META type definition from a supplement information definition
IDENT  or NUMBER after the second CARET – any text or numeric value, which is used as a supplement information
in the case the supplement information is in form IDENT EQUALS IDENT, the first IDENT is a key, and the second IDENT is a value. In this version of SQL Processor the next supplement keys are supported
seq – for a sequence usage inside an insert statement. For the usage please see the examples at the beginning of this Guide.

The standard usage of this supplement information is in isEmpty() method to detect the “emptiness” of an input value:
:ident^metaType^any or $constant^metaType^any is non-empty for any input value. It's used to bind an input value to the final SQL query prepared statement without any restriction.
:ident^metaType^null or $constant^metaType^null is non-empty for null input value
:ident^metaType^notnull or $constant^metaType^ notnull is used to control the input values. In the case the input values is null, the IllegalArgumentExcpetion is thrown. 

Let's have a query
QRY_QUERY= \
  select p.ID @id, p.NAME_FIRST @name.first, p.NAME_LAST @name.last \
  from PERSON p \
  {= where p.id = :id^long^any \
  {& p.NAME_FIRST = :name.first^string^null}}
  
in the case ':name.first' input value isn't null, the final SQL query will become 'select p.ID id, p.NAME_FIRST first, p.NAME_LAST last from PERSON p where p.id = ?' 
in the case ':name.first' input value is null, the final SQL query will become 'select p.ID id, p.NAME_FIRST first, p.NAME_LAST last from PERSON p where p.id = ? AND  p.NAME_FIRST = ?' and null value is bounded to the condition 'p.NAME_FIRST = ?'

Another standard usage of this supplement information is in isTrue() method to detect a boolean value in conditional query of type IF:
:ident^metaType^null or $constant^metaType^null is true for null input value
:ident^metaType^someValue or $constant^metaType^ someValue is true for the case the input value is someValue

Let's have a query
QRY_QUERY= \
  select p.ID @id, p.NAME_FIRST @name.first, p.NAME_LAST @name.last \
  from PERSON p \
  {= where \
   {? :id^long^null | AND p.ID is null | AND p.ID = :id} \
   {? :version^long^1 | AND (p.VERSION = 1 OR p.VERSION is null)} \
  }
  
in the case the input value ':id' is null, the condition 'AND p.ID is null' will become a part of the final WHERE
in the case the input value ':id' isn't null, the condition 'AND p.ID = ?' will become a part of the final WHERE
in the case the input value ':version' is “1”, the condition 'AND (p.VERSION = 1 OR p.VERSION is null)' will become a part of the final WHERE

Mainly the supplement information null can help with databases, for which null value can't be bounded to the final SQL query prepared statement.
