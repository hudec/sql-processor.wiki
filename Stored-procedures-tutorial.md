##Introduction

In the version 1.5 the SQL Processor engine can also handle the stored procedures invocation,
right now only for the JDBC or Spring stack. This example is based on the [[Simple Tutorial]] 
with the model established in that sample.

##Stored functions

The first possibility is to call the function, which returns a simple value. It means, this result value isn't a result set. 

Let's have a simple function, which subtracts one hour from the time passed on to this function as a parameter. For the MySQL it can be
```sql
CREATE FUNCTION an_hour_before(t TIMESTAMP) RETURNS TIMESTAMP
BEGIN
      RETURN SUBTIME(t, '1:00:00.000000');
END
```

For the Oracle it can be
```sql
CREATE OR REPLACE FUNCTION an_hour_before (t IN DATE)
RETURN DATE
AS 
BEGIN
   RETURN t - INTERVAL '1' HOUR;
END an_hour_before;
```

For the HSQLDB it can be
```sql
CREATE FUNCTION an_hour_before(t TIMESTAMP) \
  RETURNS TIMESTAMP \
  RETURN t - 1 HOUR
```

The META SQL statement with the name `CALL_SIMPLE_FUNCION` is defined in the queries file `queries.properties`:
```properties
CALL_SIMPLE_FUNCION= \
  call an_hour_before(:time)
OUT_SIMPLE_FUNCION=1$stamp
```

As you can see, the META SQL statement has a prefix `CALL_`, which identifies that the `CallableStatement` is used in the process of the stored procedures execution. In this statement:

* `:time` identify an input value, which is used as the stored procedure parameter of type `IN`. The other possibility is to use `:<time` to assign an input value, which is in fact the stored procedure parameter of type `OUT`. In this case the input form is used as the output result class. To combine both of approaches, we can have `:=time` as the stored procedure parameter of type `INOUT`.
* `1$stamp` identifies one output mapping item. The name of the (procedure) output column is `1`, which means that it's the first column in the result set (for the case of HSQLDB). Or it can be the first parameter of the `CallableStatement` of type `OUT`. The `stamp` is the standard META type, which means this is the timestamp.

***

The sample Simple is available in GIT [[https://github.com/hudec/sql-processor/tree/master/sql-samples/simple-jdbc]].