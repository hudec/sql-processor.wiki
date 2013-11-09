###The tutorial is updated for SQLEP 1.7.4+

###Introduction
The new features of the the SQL Processor Eclipse Plugin (SQLEP) version 1.7.4 are

* new control directive database-take-comments
* default DAO constructor
* new control directive pojogen-generate-validation-annotations
* extended POJO grammar - implements directive with exceptPojos and onlyPojos
* extended DAO grammar - implements directive with exceptDaos and onlyDaos

### Tables and columns comments
It's possible to take comments in DB into generated `pojo.qry` using the new control directive

    database-take-comments;

In can be seen in the HSQLDB based sample [https://github.com/hudec/sql-processor/blob/master/simple-samples/simple-hsqldb/src/main/resources/pojo.qry]

### Validation annotations
It's possible to generated some validation annotations in `pojo.qry` using the new control directive

    pojogen-generate-validation-annotations;

For the NOT NULL database columns (=required attributes) the annotation `javax.validation.constraints.NotNull` is taken. For the VARCHAR database columns the annotation `javax.validation.constraints.Size` with the max length is taken. In can be seen in the HSQLDB based sample [https://github.com/hudec/sql-processor/blob/master/simple-samples/simple-hsqldb/src/main/resources/pojo.qry]

The generated annotations can help in the process of dynamic input form validations - the new SQLP 2.2.5 experimental feature.




