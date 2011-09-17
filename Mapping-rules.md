The **mapping rules** are a prescription how to fill the instances of the result class with the output values from an SQL query execution. In fact, it's a list of database columns or aliases, values of which are seeded into the instances of the result class. The names of the result class attributes and the database columns/aliases don't have to be the same. The mapping rule can describe a mapping between them. Also the types of the result class attributes and the database columns/aliases don't have to be the same. The mapping rule can describe a translation between them.  For this purposes a mapping rule can be extended with the information about the type. The type defines a mapping from a JDBC datatype to a Java type and is known as a **META type**. 
The mapping rules can be defined explicitly or implicitly. The implicit mapping rules are embedded in the META SQL queries. The explicit mapping rules are defined separately using the SQL Processor artifact type `OUT`. 

###Explicit mapping rules
Let's look at an explicit mapping rule

    QUERY(OUT)=
      id$Long$id first$string$name.first last$string$name.last
      ssn$string$ssn.number
    ;

* the _SELECT_ result contains the columns (or aliases)  `id, first, last, ssn`
* the output value from the column `id` is seeded into the attribute `id` of type `Long`
* the output value from the column `first` is seeded into the embedded attribute `name.first` of type `String` 
* the output value from the column `last` is seeded into the embedded attribute `name.last` of type `String` 
* the output value from the column `ssn` is seeded into the embedded attribute `ssn.number` of type `String` 

The schema of an explicit mapping rule with a META type is shown here: 

[[mappingRules.jpg]]

Every partial mapping rule (for one output value) has the following schema:

[[mappingRule.jpg]]
 
* _IDENT_ is a name of a database column or alias
* _STRING_ is a dollar sign `$` - it's used as a separator
* _mappingType_ is a type conversion description (please see below). It can be omitted in the case the type translation is based on a Java type of a result class attribute. 
* _STRING_ is a dollar sign `$` - it's used as a separator
* _IDENT_ is a Java identifier. It's the name of the attribute in the result class. It can be omitted in the case it's the same as a name of a database column (or alias)
* _IDENT_DOT_ is a Java identifier followed by a colon. It's the name of the embedded attribute in a result class.  

A shortened explicit mapping rule can be

    QUERY(OUT)=
      id first$$name.first last$$name.last ssn$$ssn.number
    ;

Remark on mapping rules:
**The explicit mapping rules must describe exactly all output values from the final SQL query execution. There can't be missing output value mappings or more output value mappings in the explicit mapping rules.**

The next query can't be used

    QUERY(QRY)=
      select p.ID {? :cond1 | , p.NAME_FIRST first}
      {? :cond2 | , p.NAME_LAST last} { ,:ssn}
      from PERSON p
    ;

The related mapping rule must describe exactly all output values

    QUERY(OUT)=
      id$Long$id first$string$name.first last$string$name.last ssn$$ssn.number
    ;

So the query also must have all output columns regardless of the value of `condX` attributes

    QUERY(QRY)=
      select p.ID {? :cond1 | , p.NAME_FIRST first | , '' first}
      {? :cond2 | , p.NAME_LAST last| , '' last} {? :ssn | ,:ssn | ,'' ssn}
      from PERSON p
    ;

The solution to this problem is to use the implicit mapping rules.

###Implicit mapping rules
Let's look at a query with embedded mapping rules

    QUERY(QRY)=
      select p.ID @id^long {? :cond1 | , p.NAME_FIRST @name.first^string}
      {? :cond2 | , p.NAME_LAST @name.last^string} { ,:ssn @ssn.number^string}
      from PERSON p
    ;

* the _SELECT_ result contains the columns (or aliases)  `id, first, last, ssn`
* the output value from the column `id` is seeded into the attribute `id` of type `Long`
* the output value from the column `first` is seeded into the embedded attribute `name.first` of type `String` 
* the output value from the column `last` is seeded into the embedded attribute `name.last` of type `String` 
* the output value from the column `ssn` is seeded into the embedded attribute `ssn.number` of type `String` 

The schema of an implicit mapping rule (=column) with a META type is shown here: 

[[column.jpg]]

Special characters and tokens are shown here:

* _IDENT_ is a Java identifier. It's the name of the attribute in the result class.
* _IDENT_DOT_ is a Java identifier followed by a colon. It's the name of the embedded attribute in the result class.  
* _CARET_ is a character caret `^` - it is used to separate a mapping rule definition from a META type definition
* _IDENT_ after the _CARET_ is an identifier of a META type 

In the case of implicit mapping rules the list of all output values is dynamically generated based on the META SQL query. There's no restriction as for the explicit mapping rules.

The implicit and explicit mapping rules can be combined. In this case the list of all output values are dynamically generated based on the META SQL query. The META type definition is on the other side taken from the explicit mapping rules. The _IDENT_ of the implicit mapping rule must point to the explicit mapping rule, as in the next example

    QUERY(QRY)=
      select p.ID @id, p.NAME_FIRST @first, p.NAME_LAST @last, p.SSN_NUMBER @ssn,
      p.SSN_COUNTRY @country, p.BIRTHDATE @birthDate, p.SEX @sex,
      p.CREATEDDATE @createdDate, p.CREATEDBY @createdBy,
      p.LASTUPDATED @lastUpdated, p.LASTUPDATEDBY @lastUpdatedBy,
      p.VERSION @version
      from PERSON p
      order by id
    ;
    QUERY(OUT)=
      first$$name.first last$$name.last ssn$$ssn.number
      country$$ssn.country birthDate$date createdDate$date
      lastUpdated$date
    ;
