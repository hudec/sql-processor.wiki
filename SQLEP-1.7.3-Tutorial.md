###The tutorial is updated for SQLP 2.2.3+ and SQLEP 1.7.3+

###Introduction
The new features of the the SQL Processor Eclipse Plugin (SQLEP) version 1.7.3 are

* types conversions for procedures and functions
* POJO assignment to procedures and functions
* new control directives for general string substitutions

### Types modification
As is true for POJOs types modification presented in [POJOs types modification](https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-POJO-generation#types-modification), the same can be done for procedures and functions using the directives `pojogen-types-for-procedure` and `pojogen-types-for-function`. In the next sample we'd like to change the default type for input parameter `T` from `java.sql.Timestamp` to `java.util.Date`

    pojogen-types-for-procedure AN_HOUR_BEFORE T->:java.util.Date;

TODO
