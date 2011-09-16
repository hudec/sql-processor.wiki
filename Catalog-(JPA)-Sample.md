This simple web application is used to present the very basic features of the SQL Processor.

**Catalog** itself is based on _Wicket+Spring+Hibernate+Maven+Jetty_. In this version there's used Oracle or HSQLDB as a database. It's a simple web application, which enable you to do all CRUD operations on the database table `ITEM` using the JPA Hibernate. At he same time the SQL Processor is used for all queries execution. It produces a list of pets based on a search criteria.
So this version of the Catalog sample presents **the coexistence of the Hibernate ORM and the SQL Processor**.

###To run this sample on HSQLDB

1. checkout the code

    `git clone https://github.com/hudec/sql-processor.git`

    `cd sql-processor/sql-samples`

    `git checkout sql-processor-samples-1.6.0`

2. compile the SQL Processor samples

    `mvn clean install`

3. run web application

    `cd catalog-jpa/web`

    `mvn jetty:run-war`

4. access the web application on the URL [[http://localhost:8080/catalog]]

###To run this sample on Oracle

1. checkout the code

    `git clone https://github.com/hudec/sql-processor.git`

    `cd sql-processor/sql-samples`

    `git checkout sql-processor-samples-1.6.0`

2. install Oracle XE, a good tutorial for Ubuntu you can find at [[http://mediakey.dk/~cc/ubuntu-howto-install-oracle/]]

3. create the user _catalog_/_catalog123_ with the appropriate privileges using Oracle XE admin web pages

4. install into the Maven repository Oracle JDBC driver. You can find this driver at [[http://www.oracle.com/technetwork/database/features/jdbc/index-091264.html]]. In this case the driver `ojdbc14-10.2.0.4.jar` is used. To install this driver into the Maven repository you can use

    `mvn install:install-file -DgroupId=com.oracle -DartifactId=ojdbc14 -Dversion=10.2.0.4 -Dpackaging=jar -Dfile=ojdbc14-10.2.0.4.jar`

5. create and seed the table `ITEM`

    `cd catalog-jpa`

you can use the SQL Developer from [[http://www.oracle.com/technetwork/developer-tools/sql-developer/downloads/index.html]]. Load the next SQL script `database/catalog.sql`

6. use the Groovy script `database/img2db.groovy` to import the images into db. The images are located in directory `business/src/main/resources/images`

7. compile the Catalog Sample with the profile Oracle

    `mvn clean install -P oracle`

8. run web application

    `cd web`

    `mvn jetty:run-war`

9. access web application on the URL [[http://localhost:8080/catalog]]

###The SQL Processor usage

The Meta SQL query is defined in the meta statements file `statements.qry`:

    LIKE_STRING(OPT)=like;
    WILDCARD_CHARACTER(OPT)=%;
    SURROUND_QUERY_LIKE(BOPT)=true;
    SURROUND_QUERY_MIN_LEN(IOPT)=2;

    ITEMS(QRY)=
      select @itemid, @productid, @name, @description, @imageurl, @imagethumburl,
             @image, @imagethumb, @price
      from item it
      {= where
       {& it.itemid=:itemid}
       {& UPPER(it.name) like :+name}
       {& UPPER(it.description) like :+description}
       {& it.price >= :priceFrom}
       {& it.price <= :priceTo}
      }
      {#1 order by name}
      {#2 order by price}
    ;

The search form `ItemForm.java` is used to transport the search criteria into the SQL Processor. It's a simple Java bean with the next attributes and setters/getters:

    public class ItemForm implements Serializable {
        private Long itemid;
        private String name;
        private String description;
        private BigDecimal priceFrom;
        private BigDecimal priceTo;

        // the next attributes are used to support the pagination and sorting
        int first;
        int count;
        int order;

        public ItemForm() {
        }
    ...
    }

The data transport object (DTO) `ItemTO.java` is used to transport the query result data from the SQL Processor. It's a simple Java bean with the next attributes and setters/getters:

    public class ItemTO implements Serializable {

        private Long itemid;
        private String productid;
        private String name;
        private String description;
        private String imageurl;
        private String imagethumburl;
        private byte[] image;
        private byte[] imagethumb;
        private BigDecimal price;

        public ItemTO() {
        }
    ...
    }

The persistence layer contains DAO class `ItemDao.java` with the next code:

    public class ItemDao extends HibernateDaoSupport {
    ...
        protected SqlEngineFactory sqlFactory;

        public List<ItemTO> find(ItemForm criteria) {
            SqlSession session = new HibernateSimpleSession(getSession());
            return getQueryEngine("ITEMS").query(session, ItemTO.class, criteria, null,
                    SqlOrder.getOrder(criteria.getOrder()), 0, criteria.getCount(), criteria.getFirst());
        }

        public int findCount(ItemForm criteria) {
            SqlSession session = new HibernateSimpleSession(getSession());
            return getQueryEngine("ITEMS").queryCount(session, criteria);
        }

        public SqlQueryEngine getQueryEngine(String name) {
            SqlQueryEngine queryEngine = sqlFactory.getQueryEngine(name);
            if (queryEngine == null)
                throw new RuntimeException("Missing SqlQueryEngine " + name);
            return queryEngine;
        }

        public void setSqlFactory(SqlEngineFactory sqlFactory) {
            this.sqlFactory = sqlFactory;
        }
    ...
    }

The `sqlFactory` is injected into this DAO using the Spring DI in `applicationContext-business.xml`:

    ...
        <bean id="dao" autowire="byType" abstract="true">
            <property name="sessionFactory" ref="sessionFactory" />
            <property name="sqlFactory" ref="sqlFactory" />
        </bean>

        <bean id="itemDao" class="org.sqlproc.sample.catalog.dao.ItemDao" parent="dao" />

        <bean id="sqlFactory" class="org.sqlproc.engine.hibernate.HibernateEngineFactory">
            <property name="metaFilesNames">
                <list>
                    <value>statements.qry</value>
                </list>
            </property>
        </bean>
    ...

That's it. No plumbing code to build SQL query, to put data into the SQL prepared statement or to get the data from the query result set. Based on data in a search form the query can be

    select
            it.itemid,
            it.productid,
            it.name,
            it.description,
            it.imageurl,
            it.imagethumburl,
            it.image,
            it.imagethumb,
            it.price 
        from
            item it 
        where
            UPPER(it.name) like ?     
        order by
            name ASC

in the case you put `cat` into the attribute `name`. Or it can be

    select
            it.itemid,
            it.productid,
            it.name,
            it.description,
            it.imageurl,
            it.imagethumburl,
            it.image,
            it.imagethumb,
            it.price 
        from
            item it 
        where
            UPPER(it.description) like ? 
            AND  it.price >= ?   
        order by
            name ASC

in the case you put `cat` into the attribute `description` and `100` into the attribute `priceFrom`.

