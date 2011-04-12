Optional features

The optional features can alter the behaviour of the SQL Processor engine runtime.
Search based on text fragments
Right now there are 4 kinds of supported optional features, which are used for the special searching feature based on text fragments
'SET_SURROUND_QUERY_LIKE=true' – this activates a special searching feature, so every new instance of SqlQueryEngine supports this behaviour. The default value is 'false'.
'SET_LIKE_STRING=like' – in every SQL query with the keyword 'like' the input values are treated in a special way. The default value is 'like', but, for example, for Informix it can be  'matches'.
'SET_SURROUND_QUERY_MIN_LEN=3' – the minimal length of the input values to activate this special treatment. The default value is '2'.
'SET_WILDCARD_CHARACTER=%' - the SQL query wild-card character. This character is added to the input values as a prefix and/or suffix for all queries with the 'like' command. The default value is '%', but for example for Informix it can be  '*'.   

For example, lets have a table PERSON with two columns - ID and NAME. 
In queries.properties there are the following definitions: 
SET_LIKE_STRING=like
SET_WILDCARD_CHARACTER=%
SET_SURROUND_QUERY_LIKE=true
SET_SURROUND_QUERY_MIN_LEN=2
 
QRY_QUERY= \
  select p.ID id, p.NAME name \
  from PERSON p \
  {= where \
   {& id=:id} \
   {& UPPER(name) like :+name} \
  } \
  {#1 order by ID} \
  {#2 order by NAME}
OUT_QUERY=id name

The special searching capability is activated with the key 'SET_SURROUND_QUERY_LIKE'. In this case every query with the 'like' keyword (defined with the key 'SET_LIKE_STRING') is identified and any dynamic input value, which belongs to this query condition, is handled in a special way.  The value for this input value is surrounded with wild-card character '%'. This character is defined with the key 'SET_WILDCARD_CHARACTER'. In the runtime to activate this feature, the input value has to have the minimal length = '2'. This minimal length is defined with the key 'SET_SURROUND_QUERY_MIN_LEN' 
In the case of SQL Processor initialization 
SqlPropertiesLoader loader = new SqlPropertiesLoader("queries.properties", this.getClass());
SqlEngineLoader sqlLoader = new SqlEngineLoader(loader.getProperties());
SqlQueryEngine sqlEngine = sqlLoader.getQueryEngine("QUERY");

an instance of SqlQueryEngine with the name 'QUERY' is created. 
Next there's an instance person of the class Person with the value 'an' for the attribute name. The invocation 
List<Person> list = sqlEngine.query(session, Person.class, person, SqlOrder.getDescOrder(2));

produces the following SQL execution 
select p.ID id, p.NAME name from PERSON p where UPPER(name) like ? order by NAME DESC

In the result list there are all table rows with column name, which contains the text fragment 'an'. 
Enumerations and database columns
In the case an input value is enumeration based, the relation between a database value and an input value needn't be straightforward, as was explained in the previous chapter. The list of methods used in the conversion of enumeration based input values to database columns values can be configured using the optional feature METHODS_ENUM_IN. The standard value is "getCode", "getValue", "getName", "name".

In the case an output value is enumeration based, the relation between a database value and an output value needn't be straightforward, as was explained in the previous chapter. The list of methods used in the conversion of database columns values to enumeration based output values can be configured using the optional feature METHODS_ENUM_OUT. The standard value is "fromCode", "fromValue", "valueOf".

