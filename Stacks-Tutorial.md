## Introduction

In the version 1.4 the SQL Processor can cooperate with several persistence related technology:

* the JDBC stack
* the Hibernate stack
* the Spring DAO stack 

##Maven dependencies
###JDBC stack

In the SQL Processor core package the JDBC API is used to provide all database related operations. To run the SQL Processor on top of the JDBC stack, the following configuration snippet should be used in the Maven pom.xml
```xml
        <dependency>
            <groupId>org.sqlproc</groupId>
            <artifactId>sql-processor</artifactId>
            <version>1.5.0</version>
        </dependency>
```

###Hibernate stack

Another possibility is to use the SQL Processor alongside the Hibernate ORM. There are several ways, how to split the job between them:

* all CRUD operations can be done using the Hibernate JPA and all the queries can be done using the SQL Processor
* the SQL Processor can handle all database related operations, the usage of the Hibernate is restricted to the first or second level cache, the advanced data transformation and so on 

To run the SQL Processor on top of the Hibernate stack, the following configuration snippet should be used in the Maven pom.xml
```xml
        <dependency>
            <groupId>org.sqlproc</groupId>
            <artifactId>sql-processor</artifactId>
            <version>1.5.0</version>
        </dependency>
        <dependency>
            <groupId>org.sqlproc</groupId>
            <artifactId>sql-processor-hibernate</artifactId>
            <version>1.5.0</version>
        </dependency>
```

###Spring DAO stack

The last possibility is to use the SQL Processor alongside the Spring DAO. This offers a couple of benefits, mainly in the case of the web applications.
To run the SQL Processor on top of the Spring DAO stack, the following configuration snippet should be used in the Maven pom.xml
```xml
        <dependency>
            <groupId>org.sqlproc</groupId>
            <artifactId>sql-processor</artifactId>
            <version>1.5.0</version>
        </dependency>
        <dependency>
            <groupId>org.sqlproc</groupId>
            <artifactId>sql-processor-spring</artifactId>
            <version>1.5.0</version>
        </dependency>
```

##Engine factories
###JDBC stack

The basic factory is the `JdbcEngineFactory`. In the process of the factory initialization the next is done:

* the META type factory `JdbcTypeFactory` is instantiated
* the optional features SET_JDBC is set to true
* the meta statements file is read and all META statements are pre-compiled 

Using the setters a lot of factory attributes can be set before the initialization is done. The typical usage is very simple:
```java
JdbcEngineFactory sqlFactory = new JdbcEngineFactory();
sqlFactory.setMetaFilesNames("statements.qry");
SqlQueryEngine sqlEngine = sqlFactory.getQueryEngine("QUERY_NAME");
```

For this case the sample Simple is available in GIT [[https://github.com/hudec/sql-processor/tree/master/sql-samples/simple-jdbc/]].

###Hibernate stack

The basic factory is the `HibernateEngineFactory`. In the process of the factory initialization the next is done:

* the META type factory `HibernateTypeFactory` is instantiated
* the optional features SET_JDBC is set to false
* the meta statements file is read and all META statements are pre-compiled 

Using the setters a lot of factory attributes can be set before the initialization is done. The typical usage is very simple:
```java
HibernateEngineFactory sqlFactory = new HibernateEngineFactory();
sqlFactory.setMetaFilesNames("statements.qry");
SqlQueryEngine sqlEngine = sqlFactory.getQueryEngine("QUERY_NAME");
```

For this case the sample Simple is available in GIT [[https://github.com/hudec/sql-processor/tree/master/sql-samples/simple-hibernate/]].

###Spring DAO stack

The basic factory is the `JdbcEngineFactory`. In the process of the factory initialization the next is done:

* the META type factory `JdbcTypeFactory` is instantiated
* the optional features SET_JDBC is set to true
* the meta statements file is read and all META statements are pre-compiled 

Using the setters a lot of factory attributes can be set before the initialization is done. The typical usage is very simple:
```java
JdbcEngineFactory sqlFactory = new JdbcEngineFactory();
sqlFactory.setMetaFilesNames("statements.qry");
SqlQueryEngine sqlEngine = sqlFactory.getQueryEngine("QUERY_NAME");
```

Another possibility is to use the Spring DI:
```java
ApplicationContext context = new ClassPathXmlApplicationContext("applicationContext.xml");
SqlEngineFactory sqlFactory = context.getBean("sqlFactory", SqlEngineFactory.class);
```

with the following snippet in the applicationContext.xml:
```xml
    <bean id="sqlQueries" class="org.springframework.beans.factory.config.PropertiesFactoryBean">
        <property name="location">
            <value>classpath:queries.properties</value>
        </property>
    </bean>
    
    <bean id="sqlFactory" class="org.sqlproc.engine.jdbc.JdbcEngineFactory" init-method="init">
        <property name="metaProps" ref="sqlQueries" />
        <property name="customTypes">
            <list>
                <bean class="org.sqlproc.sample.simple.type.PhoneNumberType"></bean>
            </list>
        </property>
    </bean>
```

In the previous configuration also the custom META type `PhoneNumberType` was injected into the engine factory.
For this case the sample Simple is available in GIT [[https://github.com/hudec/sql-processor/tree/master/sql-samples/simple-spring/]].

##Runtime API
###JDBC stack

To call any method of the SQL Processor engine the instance of the `SqlSession` has to be establish. There are several ways, like the next one:
```java
DriverManager.registerDriver(new org.hsqldb.jdbcDriver());
Connection connection = DriverManager.getConnection("jdbc:hsqldb:mem:sqlproc", "sa", "");
SqlSession session = new JdbcSimpleSession(connection);
```

The `JdbcSimpleSession` is a simple wrapper around the JDBC Connection. Another possibility is to use a dynamic proxy `JdbcSession` for the JDBC Connection:
```java
DriverManager.registerDriver(new org.hsqldb.jdbcDriver());
Connection connection = DriverManager.getConnection("jdbc:hsqldb:mem:sqlproc", "sa", "");
SqlSession session = JdbcSession.generateProxy(connection);
```

In both cases the database connection should be open.

###Hibernate stack

To call any method of the SQL Processor engine the instance of the `SqlSession` has to be establish. There are several ways, like the next one:
```java
Configuration configuration = new Configuration().configure("hibernate.cfg.xml");
SqlEngineFactory sessionFactory = configuration.buildSessionFactory();
SqlSession session = HibernateSession.generateProxy(sessionFactory.openSession());
```

with the following snippet in the `hibernate.cfg.xml`:
```xml
<hibernate-configuration>
  <session-factory>
    <property name="hibernate.dialect">org.hibernate.dialect.HSQLDialect</property>
    <property name="hibernate.connection.driver_class">org.hsqldb.jdbcDriver</property>
    <property name="hibernate.connection.url">jdbc:hsqldb:mem:sqlproc</property>
    <property name="hibernate.connection.username">sa</property>
    <property name="hibernate.connection.password"></property>
    <!-- Use the Hibernate built-in pool for tests. -->
    <property name="hibernate.connection.pool_size">1</property>
    <property name="hibernate.connection.autocommit">true</property>
</hibernate-configuration>
```

The `HibernateSession` is a dynamic proxy for the Hibernate Session. Another possibility is to use a simple wrapper `HibernateSimpleSession` around the Hibernate Session

###Spring DAO stack

To call any method of the SQL Processor engine the instance of the `SqlSession` has to be establish. There are several ways, like the next one:
```java
JdbcTemplate jdbcTemplate = context.getBean("jdbcTemplate", JdbcTemplate.class);
SqlSession session = new SpringSimpleSession(jdbcTemplate);
```

with the following snippet in the `applicationContext.xml`:
```xml
    <bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource" destroy-method="close">
        <property name="driverClassName" value="org.hsqldb.jdbcDriver" />
        <property name="url" value="jdbc:hsqldb:mem:sqlproc" />
        <property name="username" value="sa" />
        <property name="password" value="" />
        <property name="defaultAutoCommit" value="true" />
    </bean>

    <bean id="jdbcTemplate" class="org.springframework.jdbc.core.JdbcTemplate">
        <property name="dataSource" ref="dataSource" />
    </bean>
```

The `SpringSimpleSession` is a simple wrapper around the Spring `JdbcTemplate`. 