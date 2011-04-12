A mapping rule can be extended with the information about the type. This type defines a mapping from a JDBC datatype to a Java type (known as a **META type**) and is described in a composed type conversion prescription. 
The transformation from an JDBC datatype is done in two steps

* in the first step there's invoked a standard mapping mechanism based on the stack devoted type and/or a Java type. The stack devoted type can be for example a JDBC type or a Hibernate type.
* in the optional second step a possible conversion of an output value is done inside the SQL Processor engine

In most cases it's not necessary to define a META type. A Java type of an output value attribute (of a result class) is enough for this transformation. It's required only in special cases, like binary data, enumeration based output values and so on.

The schema of a composed type conversion prescription for the explicit mapping rule is shown here: 

[[mappingType.jpg]]

The schema of a composed type conversion prescription for the implicit mapping rule is shown here: 

[[column.jpg]]

IDENT is an identifier of a META type or a Hibernate type

META types
The SQL Processor has defined an enumeration of META types. Every META type has the name(s) (=IDENT in the previous schema), the related Java type(s) and the related Hibernate type. In the case the META type isn't defined explicitly, it's implicitly derived from a Java type.

The META types enumeration 
1. INT
IDENT: 'int', 'integer'
Hibernate type: Hibernate.INTEGER
Java type:  Integer.class, int.class
2. LONG
IDENT: 'long'
Hibernate type: Hibernate.LONG
Java type:  Long.class, long.class
3. BYTE
IDENT: 'byte'
Hibernate type: Hibernate.BYTE
Java type:  Byte.class, byte.class
4. BYTE_ARRAY
IDENT: 'bytearr', 'bytearray', 'bytes'
Hibernate type: Hibernate.BINARY
Java type:  byte[].class, Byte[].class
5. SHORT
IDENT: 'short'
Hibernate type: Hibernate.SHORT
Java type:  Short.class, short.class
6. STRING
IDENT: 'string', 'str'
Hibernate type: Hibernate.STRING
Java type: String.class
7. CHAR
IDENT: 'character', 'char'
Hibernate type: Hibernate.CHARACTER
Java type:  Character.class, char.class
8. DATE
IDENT: 'date'
Hibernate type: Hibernate.DATE
Java type: java.util.Date.class or org.joda.time.LocalDate
9. FROMDATE
it's not used for the output values
10. TODATE
it's not used for the output values
11. TIME
IDENT: 'time'
Hibernate type: Hibernate.TIME
Java type: java.util.Date.class or org.joda.time.LocalTime
12. DATETIME
IDENT: 'datetime'
Hibernate type: Hibernate.TIMESTAMP
Java type: java.sql.Timestamp.class,  java.util.Date.class or org.joda.time.LocalDateTime
13. TIMESTAMP 
IDENT: 'timestamp', 'stamp'
Hibernate type: Hibernate.TIMESTAMP
Java type: java.sql.Timestamp.class, java.util.Date.class
14. BOOLEAN
IDENT: 'boolean', 'bool'
Hibernate type: Hibernate.BOOLEAN
Java type:  Boolean.class, boolean.class
15. FLOAT
IDENT: 'float'
Hibernate type: Hibernate.FLOAT
Java type: Float.class, float.class
16. DOUBLE
IDENT: 'double'
Hibernate type: Hibernate.DOUBLE
Java type: Double.class, double.class
17. BIG_INTEGER
IDENT: 'bigint', 'biginteger'
Hibernate type: Hibernate.BIG_INTEGER
Java type: BigInteger.class
18. BIG_DECIMAL
IDENT: 'bigdec', 'bigdecimal'
Hibernate type: Hibernate.BIG_DECIMAL
Java type: BigDecimal.class
19. ENUM_STRING
IDENT: 'enumstring', 'estring'
Hibernate type: Hibernate.STRING
Java type: any String based enumeration value or any collection of String based enumeration values
20. ENUM_INT
IDENT: 'einteger', 'eint'
Hibernate type: Hibernate.INTEGER
Java type: any Integer based enumeration value or any collection of Integer based enumeration values
21. HIBERNATE
IDENT: 'h_' plus the name of the  Hibernate type
Hibernate type: it's explicitly defined
Java type: any 
22. DEFAULT
IDENT: -
Hibernate type: -
Java type: any 
step 1/2: based on the Java type the Hibernate type is derived. The next transformation is done based on this derived Hibernate type.

A type conversion prescription is evaluated in the following way
if a META type and also an Hibernate type aren't defined explicitly, the META type DEFAULT is used, and the transformation is based on a Java type of an output value
if a META type is defined explicitly, it's character representation must be based on the already defined enumeration
if a HIBERNATE type is defined explicitly, it's META type is HIBERNATE 

The example with a mapping rule based on META types 
QRY_QUERY= \
  select t.t_int n_int, t.t_int, t.t_long n_long, t.t_long, t.t_byte n_byte, t.t_byte, \
  t.t_short n_short, t.t_short, t.t_float n_float, t.t_float, t.t_double n_double, t.t_double, \
  t.t_char n_char, t.t_char, t.t_string, \
  t.t_time, t.t_date, t.t_datetime, t.t_timestamp, \
  t.t_timestamp t_timestamp_as_date, t.t_timestamp t_timestamp_as_time, t.t_timestamp t_timestamp_as_datetime, \
  t.t_boolean n_boolean, t.t_boolean \
  from TYPES t \
  where id=1
QRY_QUERY=n_int$int t_int$int \
  n_long$long t_long$long \
  n_byte$byte t_byte$byte \
  n_short$short t_short$short \
  n_float$float t_float$float \
  n_double$double t_double$double \
  n_char$char t_char$char \
  t_string$string \
  t_time$time t_date$date t_datetime$datetime t_timestamp$timestamp \
  t_timestamp_as_date$date t_timestamp_as_time$time t_timestamp_as_datetime$datetime \
  n_boolean$boolean t_boolean$boolean

The example with a mapping rule based mainly on Hibernate types 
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
  where id=1
OUT_QUERY=n_int$h_INTEGER t_int$h_INTEGER \
  n_long$h_LONG t_long$h_LONG \
  n_byte$h_BYTE t_byte$h_BYTE \
  n_short$h_SHORT t_short$h_SHORT \
  n_float$h_FLOAT t_float$h_FLOAT \
  n_double$h_DOUBLE t_double$h_DOUBLE \
  n_char$h_CHARACTER t_char$h_CHARACTER \
  t_string$h_STRING \
  t_time$h_TIME t_date$h_DATE t_datetime$h_TIMESTAMP t_timestamp$h_TIMESTAMP \
  t_timestamp_as_date$h_DATE t_timestamp_as_time$h_TIME t_timestamp_as_datetime$h_TIMESTAMP \
  n_boolean$h_BOOLEAN t_boolean$h_BOOLEAN \
  t_big_integer$h_BIG_INTEGER t_big_decimal$h_BIG_DECIMAL \
  an_byte$h_BINARY at_byte$h_WRAPPER_BINARY a_text$h_TEXT \
  a_blob$h_BLOB a_clob$h_CLOB

For more detailed definitions of the related db table structure and the related result class definition for this example please see Junit tests for the SQL Processor.

