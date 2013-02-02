###Notice - The tutorial is updated for SQLP 2 and SQLEP 1.3 / Back to [[Tutorials]]

The **plugins** are used to alter the behaviour of the SQL Processor. They are defined for the most volatile behaviour of the SQL Processor runtime. Every database has a specific features and sometimes it's not possible to find a unique common solution for all of them. The plugins can be taken as an extension of the SQL Processor optional features. 

The next plugins' contracts are defined:

* **IsEmptyPlugin** to alter the behaviour of the **isNotEmpty** function. This function is described in [[Basic META SQL]]. The interface definition can be seen at [[https://github.com/hudec/sql-processor/blob/master/sql-processor/src/main/java/org/sqlproc/engine/plugin/IsEmptyPlugin.java]].
* **IsTruePlugin** to alter the behavior of the **isTrue** function. This function is described in [[Basic META SQL]]. The interface definition can be seen at [[https://github.com/hudec/sql-processor/blob/master/sql-processor/src/main/java/org/sqlproc/engine/plugin/IsTruePlugin.java]].
* **SqlCountPlugin** for the COUNT SQL construction. It is based on the transformation from the SELECT command. The interface definition can be seen at [[https://github.com/hudec/sql-processor/blob/master/sql-processor/src/main/java/org/sqlproc/engine/plugin/SqlCountPlugin.java]].
* **SqlFromToPlugin** for the FROM-TO SQL construction. It is based on the database specific transformation using the SQL Processor optional features. The interface definition can be seen at [[https://github.com/hudec/sql-processor/blob/master/sql-processor/src/main/java/org/sqlproc/engine/plugin/SqlFromToPlugin.java]].
* **SqlIdentityPlugin** for the identity SELECT SQL construction. It is based on the database specific transformation using the SQL Processor optional features. The interface definition can be seen at [[https://github.com/hudec/sql-processor/blob/master/sql-processor/src/main/java/org/sqlproc/engine/plugin/SqlIdentityPlugin.java]].
* **SqlSequencePlugin** for the sequence SELECT SQL construction. It is based on the database specific transformation using the SQL Processor optional features. The interface definition can be seen at [[https://github.com/hudec/sql-processor/blob/master/sql-processor/src/main/java/org/sqlproc/engine/plugin/SqlSequencePlugin.java]].

The standard implementation of the SQL Processor plugins is [[https://github.com/hudec/sql-processor/blob/master/sql-processor/src/main/java/org/sqlproc/engine/plugin/DefaultSqlPlugins.java]]. This implementation can be overridden partially for any plugin using the factory mechanism.

###Simple usage

Let's have a table `PERSON` and a POJO `Person` as in the [[Simple Tutorial]]. We'd like to have a list of all people in this table, which were created by some end user. We want to ignore all records, which we created by `SYSTEM`. The META SQL query can be for example:

    ALL_PEOPLE_CREATED_BY(QRY)=
      select ID @id, NAME @name
      from PERSON
      {= where
       {? :createdBy^string^creator | AND p.CREATED_BY = :createdBy}
      }
      {#1 order by ID}
      {#2 order by NAME}
    ;

There's a new META Type extension **creator**. The goal is to change the **isTrue** function implementation for the case the input value is accompanied with this META type extension. For the case the input value is `String` and has a value other than `SYSTEM`, it's true and the SQL fragment `AND p.CREATED_BY = :createdBy` will become a part of the final ANSI SQL statement. The implementation can be a slight modification of the standard implementation:

    public class CustomizedIsTruePlugin implements IsTruePlugin {

        /**
         * The supplement value used to detect the empty value and true value. For the usage please see the Wiki Tutorials.
         */
        public static final String SUPPVAL_NOTNULL = "notnull";
        /**
         * The supplement value used to detect the empty value and true value. For the usage please see the Wiki Tutorials.
         */
        public static final String SUPPVAL_ANY = "any";
        /**
         * The supplement value used to detect the empty value and true value. For the usage please see the Wiki Tutorials.
         */
        public static final String SUPPVAL_NULL = "null";
        /**
         * The test supplement value used to detect the record creator.
         */
        private static final String SUPPVAL_CREATOR = "creator";

        /**
         * {@inheritDoc}
         */
        @Override
        public boolean isTrue(Object obj, SqlMetaType sqlMetaType, String sqlMetaTypeExt) {
            if (SUPPVAL_CREATOR.equalsIgnoreCase(sqlMetaTypeExt)) {
                if (obj != null) {
                    if (obj instanceof String) {
                        final String str = ((String) obj).trim();
                        return (str.length() > 0 && !str.equalsIgnoreCase("SYSTEM"));
                    }
                } else {
                    throw new IllegalArgumentException("obj with sqlMetaTypeExt '" + SUPPVAL_CREATOR
                            + "' should not be null");
                }
            }
            if (sqlMetaTypeExt == null) {
                if (obj != null) {
                    if (obj instanceof Boolean) {
                        return ((Boolean) obj).booleanValue();
                    } else if (obj instanceof String) {
                        String str = ((String) obj).trim();
                        return (str.length() > 0 && !str.equalsIgnoreCase("false"));
                    } else if (obj instanceof Number) {
                        return ((Number) obj).longValue() > 0;
                    } else if (obj.getClass().isEnum()) {
                        return true;
                    } else {
                        return true; // not null
                    }
                }
                return false;
            } else {
                if (obj == null) {
                    if (sqlMetaTypeExt.toLowerCase().equalsIgnoreCase(SUPPVAL_NULL))
                        return true;
                    else
                        return false;
                } else {
                    if (obj.getClass().isEnum()) {
                        if (obj.toString().equals(sqlMetaTypeExt)) {
                            return true;
                        } else if (sqlMetaType == SqlProcessContext.getTypeFactory().getEnumStringType()) {
                            return sqlMetaTypeExt.equals(SqlUtils.getEnumToValue(obj));
                        } else if (sqlMetaType == SqlProcessContext.getTypeFactory().getEnumIntegerType()) {
                            return sqlMetaTypeExt.equals(SqlUtils.getEnumToValue(obj).toString());
                        } else {
                            Object enumVal = SqlUtils.getEnumToValue(obj);
                            if (enumVal.toString().equals(sqlMetaTypeExt))
                                return true;
                            return false;
                        }
                    } else {
                        if (obj.toString().equals(sqlMetaTypeExt))
                            return true;
                        else
                            return false;
                    }
                }
            }
        }

    }

To activate this plugin, the `SimpleSqlPluginFactory` can be utilized:

    <beans ...>
       ...
       <bean id="customizedIsTruePlugin" class="mypackage.CustomizedIsTruePlugin" />
 
       <bean id="pluginFactory" class="org.sqlproc.engine.plugin.SimpleSqlPluginFactory" factory-method="getInstance" >
         <property name="isTruePlugin" ref="customizedIsTruePlugin" />
       </bean>
 
       <bean id="sqlFactory" class="org.sqlproc.engine.jdbc.JdbcEngineFactory" init-method="init">
         <property name="metaFilesNames">
           <list>
             <value>statements.qry</value>
           </list>
         </property>
         <property name="pluginFactory" ref="pluginFactory" />
       </bean>
     </beans>

Without the Spring DI it can be:

    JdbcEngineFactory factory = new JdbcEngineFactory();
    factory.setMetaFilesNames("statements.qry");
    SimpleSqlPluginFactory pluginFactory = SimpleSqlPluginFactory.getInstance();
    pluginFactory.setIsTruePlugin(new CustomizedIsTruePlugin());
    factory.setPluginFactory(pluginFactory);
    SqlQueryEngine sqlEngine = sqlFactory.getQueryEngine("ALL_PEOPLE_CREATED_BY");

The rest is simple:

    Connection connection = DriverManager.getConnection("jdbc:hsqldb:mem:sqlproc", "sa", "");
    SqlSession session = new JdbcSimpleSession(connection);
    Person person = new Person();
    person.setCreatedBy("Jan");
    List<Person> list = sqlEngine.query(session, Person.class, person, SqlQueryEngine.ASC_ORDER);
