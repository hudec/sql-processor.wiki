##The tutorial is updated for SQLEP 1.7.5+

###Introduction
The new features of the the SQL Processor Eclipse Plugin (SQLEP) version 1.7.5 is the possibility to restrict the tables list for the next control directives
* pojogen-implements-interfaces
* pojogen-extends-class
* pojogen-version-column
* metagen-global-sequence
* metagen-global-identity
* daogen-implements-interfaces
* daogen-extends-class

For example to force the generated POJO in `pojo.qry` to implement `java.io.Serializable` only for tables PERSON and CONTACT, we can use

    pojogen-implements-interfaces java.io.Serializable + PERSON CONTACT; 

Next code

    pojogen-version-column VERSION - CONTACT;

can be used to force in generated META SQL statements (in `statements.qry`) for all tables with the exception of the table `CONTACT` to generate special UPDATE statements (for optimistic locking).

As it can be seen in the presented samples, for a positive restricted list the prefix `+` is used. For a negative restricted list the prefix `-` is used.  