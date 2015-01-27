###The tutorial is updated for SQLP 2.4.1+ and SQLEP 2.0.0+

###Introduction
**SQLEP grammar syntax have been completely rewritten. The POJO and DAO modeling syntax is not compatible with the previous versions. The primary goal of this change is to model APP layer. This grammar redefinition is one of more steps toward this goal.** 

To move grammar closer to Java syntax, we have a new set of Meta Control Directives instead of special syntax used in previous SQLEP versions. The Meta Control Directive start with a character `#`, similar to Java annotations approach (`@`). Every Meta Control Directive is used in context of some modeling element. So, based on target context, we have

###Package directives
* `#Suffix`
* `#Implementation`

###Annotation directives
* `#Conflict`
* `#Static`
* `#Constructor`
* `#Standard`
* `#Setter`
* `#Getter`
* `#Attribute`

###Implements directives
* `#Generics`

###POJO directives
* `#ToString`
* `#Index`
* `#Operators`
* `#Serializable`
* `#InheritanceChild`
* `#Equals`
* `#HashCode`

###POJO attributes directives
* `#Required`
* `#PrimaryKey`
* `#InheritanceDiscriminator`
* `#Index`
* `#Version`
* `#UpdateCol`
* `#CreateCol`
* `#ToInit`
* `#EnumInit`
* `#IsDef`
* `#EnumDef`

###Enum attributes directives
* `#Values`

###DAO directives
* `#Serializable`
* `#InheritanceHandler`
* `#CRUD`
* `#Query`
* `#FunctionCallQuery`
* `#ProcedureCallQuery`
* `#FunctionCall`
* `#ProcedureUpdate`
* `#FunctionQuery`

The sample code can be seen at
* [https://github.com/hudec/sql-processor/blob/master/simple-samples/simple-hsqldb/src/main/resources/pojo.qry](https://github.com/hudec/sql-processor/blob/master/simple-samples/simple-hsqldb/src/main/resources/pojo.qry)
* [https://github.com/hudec/sql-processor/blob/master/simple-samples/simple-hsqldb/src/main/resources/dao.qry](https://github.com/hudec/sql-processor/blob/master/simple-samples/simple-hsqldb/src/main/resources/dao.qry)

TODO