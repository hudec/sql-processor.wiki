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
    * Columns positive selection
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-POJO-generation#columns-selection]]
* pojogen-create-many-to-one TABLE_NAME [COLUMN_NAME->PRIMARY_TABLE_NAME->PRIMARY_COLUMN_NAME]+;
    * Handling many-to-one association
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-POJO-generation#handling-many-to-one]]
* pojogen-create-one-to-many TABLE_NAME [COLUMN_NAME->FOREIGN_TABLE_NAME->FOREIGN_COLUMN_NAME]+;
    * Handling one-to-many association
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-POJO-generation#handling-one-to-many]]
* pojogen-debug-level [OFF | FATAL | ERROR | WANR | INFO | DEBUG | TRACE];
    * SQLEP can produce debug info on the console
* pojogen-extends-class JAVA_TYPE;
    * Parent POJO
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-POJO-generation#parent-pojo]]
* pojogen-generate-methods [toString | hashCode | equals | isDef | enumDef | toInit | index= | enumInit]+;
    * POJO added methods
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-POJO-generation#methods]]
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.2.x-Changes-Tutorial#pojo-methods-enuminit-and-toinit]]
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.2.x-Changes-Tutorial#pojo-methods-enumdef-and-isdef]]
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.2.x-Changes-Tutorial#pojo-generation]]
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.2.x-META-SQL-generation#ordering-in-select]]
* pojogen-generate-operators [OPERATOR_NAME]?;
    * Dynamic/Static SQL operators
    * [[https://github.com/hudec/sql-processor/wiki/SQLP-2.2.0-and-SQLEP-1.6-Tutorial#dynamicstatic-sql-operators]]
* pojogen-generate-wrappers;
    * Generate wrapper atrtributes in POJO
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.2.x-Changes-Tutorial#pojo-generation]]
* pojogen-ignore-columns TABLE_NAME [COLUMN_NAME]+;
    * Columns negative selection
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-POJO-generation#columns-selection]]
* pojogen-ignore-many-to-one TABLE_NAME [COLUMN_NAME->PRIMARY_TABLE_NAME-?PRIMARY_COLUMN_NAME]+;
    * Handling many-to-one association
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-POJO-generation#handling-many-to-one]]
* pojogen-ignore-one-to-many TABLE_NAME [COLUMN_NAME->FOREIGN_TABLE_NAME->FOREIGN_COLUMN_NAME]+;
    * Handling one-to-many association
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-POJO-generation#handling-one-to-many]]
* pojogen-ignore-tables [TABLE_NAME]+;
    * Tables negative selection
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-POJO-generation#tables-selection]]
* pojogen-implementation-package PACKAGE;
    * Not used
* pojogen-implements-interfaces [JAVA_TYPE]+;
    * POJO interfaces
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-POJO-generation#interfaces]]
* pojogen-inherit-discriminator TABLE_NAME COLUMN_NAME [DISCRIMINATOR->TABLE_NAME[->COLUMN_NAME]+]+;
    * Handling inheritance
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-POJO-generation#handling-inheritance]]
* pojogen-inherit-many-to-one TABLE_NAME [COLUMN_NAME->PRIMARY_TABLE_NAME->PRIMARY_COLUMN_NAME]+;
    * Handling inheritance
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-POJO-generation#handling-inheritance]]
* pojogen-join-tables [TABLE_NAME[->TABLE_NAME]+]+;
    * Handling SELECT join
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-POJO-generation#handling-select-join]]
* pojogen-make-it-final;
    * Do not overwritte in generation
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.2.x-Changes-Tutorial#pojo-generation]]
* pojogen-not-abstract-tables [TABLE_NAME]+;
    * Suppress POJO to be abstract 
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.2.x-Changes-Tutorial#pojo-generation]]
* pojogen-not-required-columns TABLE_NAME [COLUMN_NAME]+;
    * Requirements modification
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-POJO-generation#requirements-modification]]
* pojogen-only-tables [TABLE_NAME]+;
    * Tables positive selection
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-POJO-generation#tables-selection]]
* pojogen-preserve-foreign-keys [TABLE_NAME]*;
    * The foreign keys in POJO
    * [[https://github.com/hudec/sql-processor/wiki/SQLP-2.2.1-and-SQLEP-1.7-Tutorial#the-foreign-key-in-pojo]]
* pojogen-rename-columns TABLE_NAME [COLUMN_NAME->NEW_COLUMN_NAME]+;
    * Columns name modification
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-POJO-generation#names-modification]]
* pojogen-rename-tables [TABLE_NAME->NEW_ TABLE_NAME]+;
    * Tables name modification
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-POJO-generation#names-modification]]
* pojogen-required-columns TABLE_NAME [COLUMN_NAME]+;
    * Requirements modification
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-POJO-generation#requirements-modification]]
* pojogen-show-type-for-column TABLE_NAME COLUMN_NAME->GENERATED_JAVA_TYPE;
    * Asking for database column type, generated value
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-POJO-generation#types-modification]]
* pojogen-table-many-to-many TABLE_NAME [PRIMARY_COLUMN_NAME->PRIMARY_ TABLE_NAME[->FOREIGN_COLUMN_NAME]?]+;
    * Handling many-to-many association
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-POJO-generation#handling-many-to-many]]
* pojogen-types-for-columns TABLE_NAME [COLUMN_NAME->TYPE]+;
    * Columns global type modification
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-POJO-generation#types-modification]]
* pojogen-types-in-table TABLE_NAME [TYPE[(SIZE)]?->JAVA_TYPE]+;
    * Columns type modification in table
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-POJO-generation#types-modification]]
* pojogen-types-sqltypes [TYPE_NAME[(SIZE)]?->JAVA_TYPE]+;
    * Types modification
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.1.x-POJO-generation#types-modification]]
* pojogen-version-column VERSION_COLUMN_NAME [TABLE_NAME]*;
    * Optimistic locking
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.2.x-META-SQL-generation#optimistic-locking]]

###META SQL generation directives
* metagen-column-meta-type TABLE_NAME [COLUMN_NAME->META_TYPE_NAME[->EXTENSION_VALUE]]+;
    * Meta types
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.2.x-META-SQL-generation#meta-types]]
* metagen-debug-level [OFF | FATAL | ERROR | WANR | INFO | DEBUG | TRACE];
    * SQLEP can produce debug info on the console
* metagen-function-result-set FUNCTION_NAME TABLE_NAME;
    * Procedures and functions handling
    * [[https://github.com/hudec/sql-processor/wiki/SQLP-2.1.1-and-SQLEP-1.5-Tutorial#procedures-and-functions]]
* metagen-function-result FUNCTION_NAME TYPE_NAME;
    * Procedures and functions handling
    * [[https://github.com/hudec/sql-processor/wiki/SQLP-2.1.1-and-SQLEP-1.5-Tutorial#procedures-and-functions]]
* metagen-generate-identities;
    * Improved identities statements generation
    * [[https://github.com/hudec/sql-processor/wiki/SQLP-2.1-and-SQLEP-1.4-Tutorial#improved-sequences-and-identities-statements-generation]]
* metagen-generate-operators;
    * Dynamic/Static SQL operators
    * [[https://github.com/hudec/sql-processor/wiki/SQLP-2.2.0-and-SQLEP-1.6-Tutorial#dynamicstatic-sql-operators]]
* metagen-generate-sequences;
    * Improved sequences statements generation
    * [[https://github.com/hudec/sql-processor/wiki/SQLP-2.1-and-SQLEP-1.4-Tutorial#improved-sequences-and-identities-statements-generation]]
* metagen-global-identity IDENTITY_NAME [TYPE_NAME]?;
    * Identities
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.2.x-META-SQL-generation#identities]]
* metagen-global-sequence SEQUENCE_NAME [TYPE_NAME]?;
    * Sequences
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.2.x-META-SQL-generation#sequences]]
* metagen-like-columns TABLE_NAME [COLUMN_NAME]+;
    * SELECT like handling
    * [[https://github.com/hudec/sql-processor/wiki/SQLP-2.1-and-SQLEP-1.4-Tutorial#improved-meta-sql-generation]]
* metagen-make-it-final;
    * Do not overwritte in generation
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.2.x-META-SQL-generation#final-statements]]
* metagen-not-like-columns TABLE_NAME [COLUMN_NAME]+;
    * SELECT like handling
    * [[https://github.com/hudec/sql-processor/wiki/SQLP-2.1-and-SQLEP-1.4-Tutorial#improved-meta-sql-generation]]
* metagen-optimize-insert [TABLE_NAME]*;
    * Not yet implemented
    * [[https://github.com/hudec/sql-processor/wiki/SQLP-2.2.2-and-SQLEP-1.7.1-Tutorial]]
* metagen-optional-features STATEMENT_NAME [OPTIONAL_FEATURE]+;
    * Put optional features into generated META SQL
    * [[https://github.com/hudec/sql-processor/wiki/SQLP-2.2.2-and-SQLEP-1.7.1-Tutorial]]
* metagen-procedure-result-set PROCEDURE_NAME TABLE_NAME;
    * Procedures and functions
    * [[https://github.com/hudec/sql-processor/wiki/SQLP-2.1.1-and-SQLEP-1.5-Tutorial#procedures-and-functions]]
* metagen-statement-meta-type STATEMENT_NAME [COLUMN_NAME->META_TYPE_NAME[->EXTENSION_VALUE]]+;
    * META types
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.2.x-META-SQL-generation#meta-types]]
* metagen-table-identity TABLE_NAME IDENTITY_NAME [TYPE_NAME]?;
    * Table identities
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.2.x-META-SQL-generation#identities]]
* metagen-table-sequence TABLE_NAME SEQUENCE_NAME [TYPE_NAME]?;
    * Table sequences
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.2.x-META-SQL-generation#sequences]]

###DAO generation directives
* daogen-debug-level [OFF | FATAL | ERROR | WANR | INFO | DEBUG | TRACE];
    * SQLEP can produce debug info on the console
* daogen-extends-class JAVA_TYPE;
    * Parent DAO
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.2.x-DAO-generation#parent-dao]]
* daogen-function-result FUNCTION_NAME JAVA_TYPE;
    * Not used
* daogen-ignore-tables [TABLE_NAME]+;
    * Tables/POJOs negative selection
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.2.x-DAO-generation#tablespojos-selection]]
* daogen-implementation-package PACKAGE;
    * Implementation separated from interface
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.2.x-DAO-generation#implementation-separated-from-interface]]
* daogen-implements-interfaces [JAVA_TYPE]+;
    * DAO interfaces
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.2.x-DAO-generation#interfaces]]
* daogen-make-it-final;
    * Do not overwritte in generation
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.2.x-DAO-generation#final-daos]]
* daogen-only-tables [TABLE_NAME]*;
    * Tables/POJOs positive selection
    * [[https://github.com/hudec/sql-processor/wiki/SQLEP-1.2.x-DAO-generation#tablespojos-selection]]
