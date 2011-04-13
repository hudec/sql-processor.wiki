###Queries
The primary SQL Processor class for the META SQL query execution is `SqlQueryEngine`. The instance of this class holds one META SQL query, one optional explicit mapping rule and possibly a set of optional features. This class can be created using an instance of `SqlEngineFactory' (or more low level `SqlEngineLoader`). 
The class `SqlQueryEngine` has a couple of overridden methods for

* a query execution to obtain a list of result classes based on input values
* * `query()`

* a query execution to obtain a number of database rows based on input values
* * `queryCount()`

* a META SQL query processing to obtain the final ANSI SQL query based on input values
* * `getSql()`

The primary and the most complex SQL Processor engine execution method is the next one

public <E> List<E> query(
    final Session session, 
    final Class<E> resultClass, 
    final Object dynamicInputValues,
    final Object staticInputValues, 
    final SqlOrder order, 
    final int maxTimeout, 
    final int maxResults,
    final int firstResult) 
  throws HibernateException;

Here are the next parameters
1. session – a Hibernate session, the first level cache and the SQL query execution context
2. resultClass -  the class used for the return values, the SQL query execution output. This class is also named as an output class or a transport class, In fact it's a standard POJO class, which must include all the attributes described in the mapping rule prescription. This class itself and all its subclasses must have public constructors without any parameters. All the attributes used in the mapping rule statement must be accessible using public getters and setters. The instances of this class are created on the fly in the query execution using the reflection API.
3. dynamicInputValues -  the object used for the SQL prepared statement dynamic parameters. The class of this object is also named as the input class or the dynamic input values class. The exact class type isn't important, all the parameters substituted into the Hibernate SQL prepared statement are picked up using the reflection API.
4. staticInputValues - the object used for the SQL query static parameters. The class of this object is also named as the input class or the static input values class. The exact class type isn't important, all the parameters embedded into the SQL query command are picked up using the reflection API. Compared to dynamicInputValues input parameters, parameters in this class should't be produced by the end user to prevent an SQL injection threat!
5. order - the ordering directive list. Using the class SqlOrder the ordering rules can be chained. Every ordering rule in this chain should correspond to one META SQL Ordering statement.
6. maxTimeout - the max SQL execution time. This parameter can help to protect production system against ineffective SQL query commands. The value is in milliseconds.
7. maxResults - the max number of SQL execution output rows, which can be returned in the result list. The primary usage is to support the pagination.
8. firstResult - the first SQL execution output row to be returned in the case we need to skip some rows in the result set. The primary usage is to support the pagination. 

This method returns the list of the resultClass instances. In the case of any problem the exception  HibernateException can be thrown. The method execution is thread safe. The execution context is inside an instance of SqlContext and in an Hibernate session.

Similarly to count the rows the primary and the most complex SQL Processor execution method is shown here

public int queryCount(
    final Session session, 
    final Object dynamicInputValues, 
    final Object staticInputValues,
    final SqlOrder order, 
    final int maxTimeout) 
  throws HibernateException;

The last principal method to obtain the final ANSI SQL query (for example to log it) is shown here

public String getSql(
    final Object dynamicInputValues, 
    final Object staticInputValues, 
    final SqlOrder order)
  throws HibernateException;


There are also the ordering directives as convenient constants

public static final SqlOrder NO_ORDER = SqlOrder.getOrder();
public static final SqlOrder ASC_ORDER = SqlOrder.getAscOrder(1);
public static final SqlOrder DESC_ORDER = SqlOrder.getDescOrder(1);

For more information please see Javadoc at http://sql-processor.googlecode.com/svn/trunk/sql-processor/javadoc/index.html or the source code.

###CRUD statements
The primary SQL Processor class for the META SQL CRUD statement execution is  SqlCrudEngine. The instance of this class holds one META SQL statement and possibly a set of optional features.  This class can be created using an instance of SqlEngineLoader, please see above. 
The class SqlCrudEngine has a couple of overridden methods for
an insert statement
query()
a query execution to obtain an unique result
get()
an update statement
update()
a delete statement
delete()
a META SQL statement processing to obtain the final ANSI SQL statement based on input values
getInsertSql()
getGetSql()
getUpdateSql()
getDeleteSql()

The primary and the most complex SQL Processor engine execution methods are shown here

public int insert(
    final Session session, 
    final Object dynamicInputValues, 
    final Object staticInputValues,
    final int maxTimeout) 
  throws HibernateException

public <E> E get(
    final Session session, 
    final Class<E> resultClass, 
    final Object dynamicInputValues,
    final Object staticInputValues, 
    final int maxTimeout) 
  throws HibernateException

public int update(
    final Session session, 
    final Object dynamicInputValues, 
    final Object staticInputValues,
    final int maxTimeout) 
  throws HibernateException

public int delete(
    final Session session, 
    final Object dynamicInputValues, 
    final Object staticInputValues,
    final int maxTimeout) 
  throws HibernateException

The insert/update/delete methods return the number of affected rows in the target database. In the case of any problem the exception  HibernateException can be thrown. The method execution is thread safe. The execution context is inside an instance of SqlContext and in a Hibernate session.
