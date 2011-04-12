Queries and CRUD statements definition

All the SQL Processor artefacts are defined in one property file by default. The name of this property file is queries.properties by default. This strategy has several advantages:
all SQL statements are outside of any Java code, so they can be optimized without a need to rebuild/redeploy any application
it is possible to have one property file for every type of target database (Oracle, MySQL, ...), so SQL statements can be optimized for this database 
in the case this property file can be reloaded in the runtime, all SQL statements can also be changed/optimized in the runtime

There are three kinds of the SQL Processor artefacts
META SQL queries. The META SQL query has the name pattern of its property definition QRY_xxx. The name of this META SQL is "xxx".
META SQL CRUD statements. The META SQL CRUD statement has the name pattern of its property definition CRUD_xxx. The name of this META SQL is "xxx".
Explicit mapping rules. The mapping rule has the name pattern of its property definition OUT_xxx. The name of this mapping rule is "xxx".
Optional features. The optional feature has the name pattern of its property definition SET_xxx. The name of this optional feature is "xxx".

For every SQL query with the name "xxx" two artefacts have to be defined
a META SQL query
an explicit mapping rule
In the case of an embedded mapping rule, only one artefact has to be defined
a META SQL query
For every SQL CRUD statement with the name "xxx" one artefact has to be defined
a META SQL query

Mapping rules can use, in their property definition, a reference to another mapping rule using a special character – a number sign'#'.

This is presented in the next example
QRY_QUERY1= \
  select p.ID, p.SSN_NUMBER ssn, p.SSN_COUNTRY country, p.SEX \
  from PERSON p \
  {= where \
   {& p.SEX = :sex^estring} \
   {& p.COUNTRY = $ssn.country^estring} \
  } \
  {#1 order by id}
OUT_QUERY1=id$Long$id ssn$string$ssn.number country$estring$ssn.country sex$estring$sex

QRY_QUERY2= \
  select p.ID, p.SSN_NUMBER ssn, p.SSN_COUNTRY country, p.SEX \
  from PERSON p \
  {= where \
   {& p.SEX in $sexs^estring} \
   {& p.COUNTRY in $ssn.countries^estring} \
  } \
  {#1 order by id}
OUT_QUERY2=#OUT_QUERY1

Filters to support multiple databases
The SQL Processor artefacts in queries.properties can be filtered based on the prefix of the properties name. This can help you have one properties file for several databases at the same time. In the runtime, based on the prefix value, the correct subset of properties is selected.

This is presented in the following example
HSQLDB_SET_SEQ1=call NEXT VALUE FOR HIBERNATE_SEQUENCE
ORACLE_SET_SEQ1=select HIBERNATE_SEQUENCE.nextval from dual

CRUD_INSERT_PERSON= \
  insert into PERSON (id, name) \
  {= values (:id^long^seq=SEQ1, :name) }

In the case the next code is used to load the statements defintion

SqlPropertiesLoader loader = new SqlPropertiesLoader("queries.properties", this.getClass());
SqlEngineLoader sqlLoader = new SqlEngineLoader(loader.getProperties(), "HSQLDB");

the following artefacts are loaded
the standard artefacts (QRY_xxx, CRUD_xxx, OUT_xxx, SET_xxx)
the artefacts with prefix HSQLDB (HSQLDB_QRY_xxx, HSQLDB_CRUD_xxx, HSQLDB_OUT_xxx, HSQLDB_SET_xxx)

In the case the following code is used to load the statements defintion

SqlPropertiesLoader loader = new SqlPropertiesLoader("queries.properties", this.getClass());
SqlEngineLoader sqlLoader = new SqlEngineLoader(loader.getProperties(), "ORACLE");

the next artefacts are loaded
the standard artefacts (QRY_xxx, CRUD_xxx, OUT_xxx, SET_xxx)
the artefacts with prefix ORACLE (ORACLE_QRY_xxx, ORACLE_CRUD_xxx, ORACLE_OUT_xxx, ORACLE_SET_xxx)

So, we can pick up the correct sequence definition using the correct prefix based on the database in the runtime. This can also help to have HSQLDB for the Junit tests and Oracle for the runtime, for example.
