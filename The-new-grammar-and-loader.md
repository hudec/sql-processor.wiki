##Introduction

In the version 1.5 the SQL Processor has a new ANTLR grammar defined in `SqlProcessor.g`. This grammar is common for all the SQL Processor artifacts and is fully backward compatible. It's the first step towards the accompanying grammar based on Xtext, which is dedicated to the coming Eclipse plugin. The primary goal is enable smart SQL Processor artifacts creation and editing. <br>
All these artifacts can be persisted in any file and can be loaded with the new SQL Processor engine loader `SqlProcessorLoader`. Still all the artifacts can be persisted in the property file and can be loaded using the original lader `SqlEngineLoader`.

##The new grammar 

All the SQL Processor artifacts are defined in one file with the suffix `qry ` by default. In the case of necessity there can be a couple of these files. This strategy has several advantages:

* all SQL statements are outside of any Java code, so they can be optimized without a need to rebuild/redeploy any application
* it is possible to have one artifacts file for every type of target database (Oracle, MySQL, ...), so SQL statements can be optimized for this database 
* in the case this artifacts file can be reloaded in the runtime, all SQL statements can also be changed/optimized in the runtime

Every artifact is described in one of the the following way:

[[parse.jpg]]

* _IDENT_ is the name of the artifact
* _LPAREN_ is the left parenthesis
* _STATEMENT_ / _MAPPING_ / _OPTION_ is the indicator of the artifact type, which can be
    * _QRY_ for the META SQL query
    * _CRUD_ for the META SQL CRUD statement
    * _CALL_ for the META SQL CALL statement
    * _OUT_ for the Explicit mapping rule
    * _OPT_ for the Optional feature based on String
    * _LOPT_ for the Optional feature based on Long
    * _IOPT_ for the Optional feature based on Integer
    * _SOPT_ for the Optional feature based on Short
    * _BOPT_ for the Optional feature based on Boolean
* _COMMA IDENT_ is the optional sequence of filters
* _RPAREN_ is the right parenthesis
* meta / mapping / option is the artifact content itself
* _SEMICOLON_ is the character semicolon

For example the the META SQL query with the name `QUERY1` and the implicit (embedded) mapping rule can be
```
QUERY1(QRY)=
  select p.ID @id, p.SSN_NUMBER @ssn, p.SSN_COUNTRY @country, p.SEX @sex
  from PERSON p
  {= where
   {& p.SEX = :sex^estring}
   {& p.COUNTRY = $ssn.country^estring}
  }
  {#1 order by id}
;
```

The META SQL query with the name `QUERY2` and the explicit mapping rule with the same name can be
```
QUERY2(QRY)=
  select p.ID, p.SSN_NUMBER ssn, p.SSN_COUNTRY country, p.SEX
  from PERSON p
  {= where
   {& p.SEX = :sex^estring}
   {& p.COUNTRY = $ssn.country^estring}
  }
  {#1 order by id}
;

QUERY2(OUT)=id$Long$id ssn$string$ssn.number country$estring$ssn.country sex$estring$sex;
```

The optional feature describing the ORACLE sequence with the name `SEQ1`:
```
SEQ1(OPT)=select HIBERNATE_SEQUENCE.nextval from dual;
```
