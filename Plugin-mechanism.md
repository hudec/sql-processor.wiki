The **plugins** are used to alter the behavior of the SQL Processor. They are defined for the most volatile behavior of the SQL Processor runtime. Every database has a specific features and sometimes it's not possible to find a unique common sollution for all of them. The plugins can be taken as an extension of the SQL Processor optional features. 

The next plugins' contracts are defined:

* **IsEmptyPlugin** to alter the behavior of the **isEmpty** function. This function is described in [[Basic META SQL]].
* **IsTruePlugin** to alter the behavior of the **isTrue** function. This function is described in [[Basic META SQL]].
* **IsEmptyPlugin** for the COUNT SQL construction. It is based on the transformation from the SELECT command. 
* **SqlFromToPlugin** for the FROM-TO SQL construction. It is based on the database specific transformation using the SQL Processor optional features. 
* **SqlIdentityPlugin** for the identity SELECT SQL construction. It is based on the database specific transformation using the SQL Processor optional features. 
* **SqlSequencePlugin** for the sequence SELECT SQL construction. It is based on the database specific transformation using the SQL Processor optional features. 

For more information regarding these plugins please see the Javadoc. The standard implemetation of the SQL Processor plugins is in `DefaultSqlPlugins`. This implementation can be overriden partially for any plugin using the factory mechanism.
