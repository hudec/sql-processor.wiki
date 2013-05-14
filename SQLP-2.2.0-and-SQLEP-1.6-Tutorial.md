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

###Dynamic SQL operator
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

the dynamic SQL operator is related to the dynamic input attribute `:id`. In the SQL fragment

      {& %c.TYPE $$= :type }

the static SQL operator is related to the dynamic input attribute `:type`.



TODO