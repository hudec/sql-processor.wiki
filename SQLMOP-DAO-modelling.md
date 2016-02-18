###The tutorial is updated for SQLP 3.1 and SQLMOP 2.5

##Introduction
The SQL Processor Eclipse Model plugin (SQLMOP) enables

* DAO model generation based on DB model
* DAO modelling and source code generation

It works in a very simple fashion. After the installation every file with the extension `model` is associated with this smart editor. The basic picture of this editor activated in STS is the next one:

[[plugin12-dao.png]]

The best approach is to use the next files  

* `definitions.model` for SQLMOP contains only artifacts (**control artifacts**), which are used by the SQLMOP itself. In fact they are control directives, which help the Eclipse plugins to generate the POJO model from DB.
* `dao.model` contains the DAO model itself. It is based on the [Xtext](http://www.eclipse.org/Xtext/) and offers all its advanced features, like syntax colloring, code completion, outline, validation and so on. Based on this file the Java classes are generated.

##DAO modelling and source code generation
The SQLEP enables DAO definition using the Xtext grammar, like in the following snippet from the `dao.model`:

    package org.sqlproc.sample.simple.dao {

      #CRUD(org.sqlproc.sample.simple.model.Library) #Query(org.sqlproc.sample.simple.model.Library)
        #Dao LibraryDao {
      }
    }

After saving the `dao.model` - the DAO `LibraryDao.java` is automatically generated in the directory `src-gen/org/sqlproc/sample/simple/dao`:

package org.sqlproc.sample.simple.dao;

    import java.util.List;
    ...

    @SuppressWarnings("all")
    public class LibraryDao {
      protected final Logger logger = org.slf4j.LoggerFactory.getLogger(getClass());
  
      public LibraryDao() {
      }
  
      public LibraryDao(final SqlEngineFactory sqlEngineFactory) {
        this.sqlEngineFactory = sqlEngineFactory;
      }
  
      public LibraryDao(final SqlEngineFactory sqlEngineFactory, final SqlSessionFactory sqlSessionFactory) {
        this.sqlEngineFactory = sqlEngineFactory;
        this.sqlSessionFactory = sqlSessionFactory;
      }
  
      protected SqlEngineFactory sqlEngineFactory;
      protected SqlSessionFactory sqlSessionFactory;
  
      public Library insert(final SqlSession sqlSession, final Library library, SqlControl sqlControl) {
        if (logger.isTraceEnabled()) {
          logger.trace("sql insert library: " + library + " " + sqlControl);
        }
        org.sqlproc.engine.SqlCrudEngine sqlInsertLibrary = sqlEngineFactory.getCheckedCrudEngine("INSERT_LIBRARY");
        int count = sqlInsertLibrary.insert(sqlSession, library, sqlControl);
        if (logger.isTraceEnabled()) {
          logger.trace("sql insert library result: " + count + " " + library);
        }
        return (count > 0) ? library : null;
      }
      ...
    }

To force this feature in the IDE, the project has to be imported with the following snippet in the `pom.xml`:

    <build>
        <plugins>
            <plugin>
                <groupId>org.codehaus.mojo</groupId>
                <artifactId>build-helper-maven-plugin</artifactId>
                <version>1.7</version>
                <executions>
                    <execution>
                        <id>add-source</id>
                        <phase>generate-sources</phase>
                        <goals>
                            <goal>add-source</goal>
                        </goals>
                        <configuration>
                            <sources>
                                <source>src-gen</source>
                            </sources>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
            ....
    </build>

###Packages
The top level element in the DAO modelling is the package:

    package org.sqlproc.sample.simple.dao {
      ...
    }

There can be a couple of packages and any package can have a suffix

    package org.sqlproc.sample.simple.model {
      ...
    }

    package org.sqlproc.sample.simple.model.impl suffix Impl {
      ...
    }

In the previous example the package `org.sqlproc.sample.simple.model.impl` has a suffix `Impl`. The result effect is that every generated Java class has a name suffix of the same value.
 
###DAOs
Inside the package there are DAOs' definitions

      #Dao LibraryDao {
      }

      #Dao MovieDao {
      }

All keywords that start with `#` are META annotations. The `#Dao` is label for the DAO itself. DAO can be accompanied with the modifiers (another META annotations) or keywords 

* prefix `abstract` - the result Java class is abstract
* prefix `final` - the DAO definition won't be overwritten in the case the DAOs are generated from DB model
* postfix `extends AnotherDao` - the result Java class extends AnotherDao class

All the generated Java classes can be forced to implement required interfaces. It can be done as in the following example

    package org.sqlproc.sample.simple.dao {

      implements org.sqlproc.sample.simple.dao.BaseDao

      dao LibraryDao :: Library {
        ...
    }

All the generated Java classes can be forced to extend one Java class. It can be done as in the following example

    package org.sqlproc.sample.simple.dao {

      extends org.sqlproc.sample.simple.dao.impl.BaseDaoImpl

      #Dao LibraryDao {
      }
    }

###CRUD
The META annotation `#CRUD` is used to trigger the DAO CRUD methods generation. It parameter is a complete POJO name, like in the next code snippet

    #CRUD(org.sqlproc.sample.simple.model.Library)
    #Dao LibraryDao {
    }

The next CRUD methods are generated (there's only a list with most complex method parameters)

* public Pojo insert(SqlSession sqlSession, Pojo pojo, SqlControl sqlControl)
* public Pojo get(SqlSession sqlSession, Pojo pojo, SqlControl sqlControl)
* public int update(SqlSession sqlSession, Pojo pojo, SqlControl sqlControl)
* public int delete(SqlSession sqlSession, Pojo pojo, SqlControl sqlControl)

###SELECT
The META annotation `#Query` is used to trigger the DAO SELECT methods generation. It parameter is a complete POJO name, like in the next code snippet

    #Query(org.sqlproc.sample.simple.model.Library)
    #Dao LibraryDao {
    }

The next SELECT methods are generated (there's only a list with most complex method parameters)

* public List&lt;Pojo&gt; list(SqlSession sqlSession, Pojo pojo, SqlControl sqlControl)
* public int query(SqlSession sqlSession, Pojo pojo, SqlControl sqlControl, SqlRowProcessor&lt;Pojo&gt; sqlRowProcessor)
* public int count(SqlSession sqlSession, Pojo pojo, SqlControl sqlControl)

###Inheritance
In the case of any kind of supported POJO inheritance, there should be an indicator, which class have to be created as the result of the SQL statement execution. For the following snippet

    #InheritanceHandler(billingDetails,"BA"=org.sqlproc.sample.simple.model.BankAccount,"CC"=org.sqlproc.sample.simple.model.CreditCard) ...
    #Dao PaymentDao {
    }

the next code is created

    public List<Payment> list(SqlSession sqlSession, Payment payment, SqlControl sqlControl) {
      ...
      sqlControl = getMoreResultClasses(payment, sqlControl);
      List<Payment> paymentList = sqlEnginePayment.query(sqlSessionFactory.getSqlSession(), Payment.class, payment, sqlControl);
      ...
    }

    SqlControl getMoreResultClasses(Payment payment, SqlControl sqlControl) {
      ...
      if (payment != null && payment.toInit(Payment.Association.billingDetails.name())) {
        if (moreResultClasses == null)
          moreResultClasses = new HashMap<String, Class<?>>();
        moreResultClasses.put("BA", BankAccount.class);
        moreResultClasses.put("CC", CreditCard.class);
      }
      ...
    }

For more information regarding inheritance, please see the Tutorials [[Inheritance Tutorial]] and [[More Inheritance Tutorial]].

###Implementation separated from interface
The correct approach to DAO layer is to have the implementation separated from the interface. For example for the following snippet

    package org.sqlproc.sample.simple.dao {

      implementation-package impl

      ...
      final dao LibraryDao :: Library {
        scaffold
      }
      ...
    }

the DAO interface `LibraryDao.java` is automatically generated in the directory `src-gen/org/sqlproc/sample/simple/dao` and the DAO implementation `LibraryDaoImpl.java` is automatically generated in the directory `src-gen/org/sqlproc/sample/simple/dao/impl`. The implementation subdirectory is controlled by the control directive `implementation-package impl`.

###SqlSession as an optional parameter
All methods in created DAO classes have an alternative with `SqlSession` parameter. For example 
in `PersonDao` there is

    public List<Payment> list(Payment payment, SqlControl sqlControl)

and also

    public List<Payment> list(SqlSession sqlSession, Payment payment, SqlControl sqlControl)

It enables to share one session for all DAO invocations in one transaction.
 
##DAO generation based on DB model
Please see [[SQLEP 1.2.x DAO generation]]
