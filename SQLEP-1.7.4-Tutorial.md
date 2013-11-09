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

### Tables and columns comments


