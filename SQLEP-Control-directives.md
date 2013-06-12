###POJO directives
* resolve-pojo-off;
    * POJO validation inactive
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-Basic-Tutorial#pojos]]
* resolve-pojo-on;
    * POJO validation active
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-Basic-Tutorial#pojos]]

###Database directives
* database-active-schema SCHEMA_NAME;
    * Database avtive schema
    * [[https://github.com/hudec/sql-processor/wiki/SQLP-2.1-and-SQLEP-1.4-Tutorial#the-catalog-filter]]
* database-ddl-create DDL_SCRIPT_NAME;
    * DDL for on the fly database
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.2.x-Changes-Tutorial#on-the-fly-database]]
* database-ddl-drop DDL_SCRIPT_NAME;
    * DDL for on the fly database
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.2.x-Changes-Tutorial#on-the-fly-database]]
* database-debug-level [OFF | FATAL | ERROR | WANR | INFO | DEBUG | TRACE];
    * SQLEP can produce debug info on the console
* database-has-url URL_STRING;
    * Database URL to establish connection
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-Basic-Tutorial#database-objects]]
* database-in-catalog CATALOG_NAME;
    * Database avtive catalog
    * [[https://github.com/hudec/sql-processor/wiki/SQLP-2.1-and-SQLEP-1.4-Tutorial#the-catalog-filter]]
* database-index-types INDEX_TYPE_NUMBER+;
    * For DatabaseMetaData getIndexInfo method usage
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.3.1-Tutorial#indexes]]
* database-is-offline;
    * Tables / columns validation inactive
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-Basic-Tutorial#database-objects]]
* database-is-of-type [ORACLE | MY_SQL | HSQLDB | POSTGRESQL | INFORMIX | DB2 | MS_SQL];
    * One of supported database types, a generated info
    * [[https://github.com/hudec/sql-processor/wiki/SQLP-2.1-and-SQLEP-1.4-Tutorial#the-database-type]]
* database-is-online;
    * Tables / columns validation active
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-Basic-Tutorial#database-objects]]
* database-jdbc-driver [:JAVA_TYPE | DRIVER_STRING];
    * Database JDBC Driver to establish connection
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-Basic-Tutorial#database-objects]]
* database-login-password PASSWORD_STRING;
    * Database user password to establish connection
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-Basic-Tutorial#database-objects]]
* database-login-username USERNAME_STRING;
    * Database user login to establish connection
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-Basic-Tutorial#database-objects]]
* database-show-database-info GENERATED_STRING;
    * Database meta info, generated value
    * [[https://github.com/hudec/sql-processor/wiki/SQLP-2.1-and-SQLEP-1.4-Tutorial#the-database-meta-info]]
* database-show-driver-info GENERATED_STRING;
    * JDBC Driver info, generated value
    * [[https://github.com/hudec/sql-processor/wiki/SQLP-2.1-and-SQLEP-1.4-Tutorial#the-driver-meta-info]]
* database-show-driver-output [METHOD_NAME GENERATED_STRING]+;
    * DatabaseMetaData methods invocation output, generated values
    * [[https://github.com/hudec/sql-processor/wiki/SQLP-2.1-and-SQLEP-1.4-Tutorial#the-databasemetadata-methods-invocation]]
* database-skip-check-constraints;
    * Skip columns check constraints in the generated artefacts (no enumerations)
    * [[https://github.com/hudec/sql-processor/wiki/SQLP-2.2.0-and-SQLEP-1.6-Tutorial#enumerations-based-on-constraints]]
* database-skip-functions-procedures;
    * Skip functions and procedures in the generated artefacts
    * [[https://github.com/hudec/sql-processor/wiki/SQLP-2.1.1-and-SQLEP-1.5-Tutorial#procedures-and-functions]]
* database-skip-indexes;
    * Skip indexes in the generated POJOs and META SQL statements
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-Basic-Tutorial#database-objects]]

###POJO generation directives
* pojogen-create-columns TABLE_NAME [COLUMN_NAME->TYPE_NAME]+;
    * 
    * 
* pojogen-create-many-to-one TABLE_NAME [COLUMN_NAME->PRIMARY_TABLE_NAME->PRIMARY_COLUMN_NAME]+;
    * 
    * 
* pojogen-create-one-to-many TABLE_NAME [COLUMN_NAME->FOREIGN_TABLE_NAME->FOREIGN_COLUMN_NAME]+;
    * 
    * 
* pojogen-debug-level [OFF | FATAL | ERROR | WANR | INFO | DEBUG | TRACE];
    * SQLEP can produce debug info on the console
* pojogen-extends-class JAVA_TYPE;
    * 
    * 
* pojogen-generate-methods [toString | hashCode | equals | isDef | enumDef | toInit | index= | enumInit]+;
    * 
    * 
* pojogen-generate-operators [OPERATOR_NAME]?;
    * 
    * 
* pojogen-generate-wrappers;
    * 
    * 
* pojogen-ignore-columns TABLE_NAME [COLUMN_NAME]+;
    * 
    * 
* pojogen-ignore-many-to-one TABLE_NAME [COLUMN_NAME->PRIMARY_TABLE_NAME-?PRIMARY_COLUMN_NAME]+;
    * 
    * 
* pojogen-ignore-one-to-many TABLE_NAME [COLUMN_NAME->FOREIGN_TABLE_NAME->FOREIGN_COLUMN_NAME]+;
    * 
    * 
* pojogen-ignore-tables [TABLE_NAME]+;
    * 
    * 
* pojogen-implementation-package PACKAGE;
    * 
    * 
* pojogen-implements-interfaces [JAVA_TYPE]+;
    * 
    * 
* pojogen-inherit-discriminator TABLE_NAME COLUMN_NAME [DISCRIMINATOR->TABLE_NAME[->COLUMN_NAME]+]+;
    * 
    * 
* pojogen-inherit-many-to-one TABLE_NAME [COLUMN_NAME->PRIMARY_TABLE_NAME->PRIMARY_COLUMN_NAME]+;
    * 
    * 
* pojogen-join-tables [TABLE_NAME[->TABLE_NAME]+]+;
    * 
    * 
* pojogen-make-it-final;
    * 
    * 
* pojogen-not-abstract-tables [TABLE_NAME]+;
    * 
    * 
* pojogen-not-required-columns TABLE_NAME [COLUMN_NAME]+;
    * 
    * 
* pojogen-only-tables [TABLE_NAME]+;
    * 
    * 
* pojogen-preserve-foreign-keys [TABLE_NAME]*;
    * 
    * 
* pojogen-rename-columns TABLE_NAME [COLUMN_NAME->NEW_COLUMN_NAME]+;
    * 
    * 
* pojogen-rename-tables [TABLE_NAME->NEW_ TABLE_NAME]+;
    * 
    * 
* pojogen-required-columns TABLE_NAME [COLUMN_NAME]+;
    * 
    * 
* pojogen-show-type-for-column TABLE_NAME COLUMN_NAME->GENERATED_JAVA_TYPE;
    * 
    * 
* pojogen-table-many-to-many TABLE_NAME [PRIMARY_COLUMN_NAME->PRIMARY_ TABLE_NAME[->FOREIGN_COLUMN_NAME]?]+;
    * 
    * 
* pojogen-types-for-columns TABLE_NAME [COLUMN_NAME->TYPE]+;
    * 
    * 
* pojogen-types-in-table TABLE_NAME [TYPE[(SIZE)]?->JAVA_TYPE]+;
    * 
    * 
* pojogen-types-sqltypes [TYPE_NAME[(SIZE)]?->JAVA_TYPE]+;
    * 
    * 
* pojogen-version-column VERSION_COLUMN_NAME [TABLE_NAME]*;
    * 
    * 

###META SQL generation directives
* metagen-column-meta-type TABLE_NAME [COLUMN_NAME->META_TYPE_NAME[->EXTENSION_VALUE]]+;
    * 
    * 
* metagen-debug-level [OFF | FATAL | ERROR | WANR | INFO | DEBUG | TRACE];
    * SQLEP can produce debug info on the console
* metagen-function-result-set FUNCTION_NAME TABLE_NAME;
    * 
    * 
* metagen-function-result FUNCTION_NAME TYPE_NAME;
    * 
    * 
* metagen-generate-identities;
    * 
    * 
* metagen-generate-operators;
    * 
    * 
* metagen-generate-sequences;
    * 
    * 
* metagen-global-identity IDENTITY_NAME [TYPE_NAME]?;
    * 
    * 
* metagen-global-sequence SEQUENCE_NAME [TYPE_NAME]?;
    * 
    * 
* metagen-like-columns TABLE_NAME [COLUMN_NAME]+;
    * 
    * 
* metagen-make-it-final;
    * 
    * 
* metagen-not-like-columns TABLE_NAME [COLUMN_NAME]+;
    * 
    * 
* metagen-optimize-insert [TABLE_NAME]*;
    * 
    * 
* metagen-optional-features STATEMENT_NAME [OPTIONAL_FEATURE]+;
    * 
    * 
* metagen-procedure-result-set PROCEDURE_NAME TABLE_NAME;
    * 
    * 
* metagen-statement-meta-type STATEMENT_NAME [COLUMN_NAME->META_TYPE_NAME[->EXTENSION_VALUE]]+;
    * 
    * 
* metagen-table-identity TABLE_NAME IDENTITY_NAME [TYPE_NAME]?;
    * 
    * 
* metagen-table-sequence TABLE_NAME SEQUENCE_NAME [TYPE_NAME]?;
    * 
    * 

###DAO generation directives
* daogen-debug-level [OFF | FATAL | ERROR | WANR | INFO | DEBUG | TRACE];
    * SQLEP can produce debug info on the console
* daogen-extends-class JAVA_TYPE;
    * 
    * 
* daogen-function-result FUNCTION_NAME JAVA_TYPE;
    * 
    * 
* daogen-ignore-tables [TABLE_NAME]+;
    * 
    * 
* daogen-implementation-package PACKAGE;
    * 
    * 
* daogen-implements-interfaces [JAVA_TYPE]+;
    * 
    * 
* daogen-make-it-final;
    * 
    * 
* daogen-only-tables [TABLE_NAME]*;
    * 
    * 
