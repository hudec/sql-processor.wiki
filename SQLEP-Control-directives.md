###General directives
*  resolve-pojo-on;
*  resolve-pojo-off;
*  replace-all-regex replaceId toReplaceRegex;
*  replace-all-replacement replaceId replacementText;
*  replace-text toReplaceRegex replacementText;
*  validate-resources + resourceToValidate - resourceToNotValidate
*  compress-meta-directives;
*  generate-from-to;
*  case-format-library caseFormatLibrary;
*  new-pojo-validator;
*  old-pojo-validator;

###Database directives
*  database-is-online;
*  database-is-offline;
*  database-has-url dbUrl;
*  database-login-username dbUsername;
*  database-login-password dbPassword;
*  database-in-catalog dbCatalog;
*  database-active-schema dbSchema;
*  database-jdbc-driver dbDriver;
*  database-ddl-create ddlFileName;
*  database-ddl-drop ddlFileName;
*  database-index-types dbIndexTypes;
*  database-skip-indexes;
*  database-skip-functions-procedures;
*  database-skip-check-constraints;
*  database-is-of-type dbType;
*  database-show-database-info dbMetaInfo;
*  database-show-driver-info dbDriverInfo;
*  database-show-driver-output dbDriverOutput;
*  database-debug-level (OFF | FATAL | ERROR | WANR | INFO | DEBUG | TRACE);
*  database-take-comments;
*  database-lowercase-names;
*  database-uppercase-names;

###POJO directives
*  pojogen-types-sqltypes (sqlTypes+=SqlTypeAssignement)+
*  pojogen-types-in-table dbTable (sqlTypes+=SqlTypeAssignement)+
*  pojogen-types-for-columns dbTable (columnTypes+=ColumnTypeAssignement)+
*  pojogen-types-for-procedure dbProcedure (columnTypes+=ColumnTypeAssignement)+
*  pojogen-types-for-function dbFunction (columnTypes+=ColumnTypeAssignement)+
*  pojogen-show-type-for-column dbTable columnType=ShowColumnTypeAssignement
*  pojogen-show-type-for-procedure dbProcedure columnType=ShowColumnTypeAssignement
*  pojogen-show-type-for-function dbFunction columnType=ShowColumnTypeAssignement
*  pojogen-ignore-tables (dbTables+)+
*  pojogen-only-tables (dbTables+)+
*  pojogen-not-abstract-tables (dbTables+)+
*  pojogen-create-tables (dbTables+)+
*  pojogen-join-tables (joinTables+=JoinTableAssignement)+
*  pojogen-ignore-columns dbTable (dbColumns+)+
*  pojogen-required-columns dbTable (dbColumns+)+
*  pojogen-not-required-columns dbTable (dbColumns+)+
*  pojogen-create-columns dbTable (columnTypes+=ColumnTypeAssignement)+
*  pojogen-rename-tables (tables+=TableAssignement)+
*  pojogen-rename-columns dbTable (columns+=ColumnAssignement)+
*  pojogen-ignore-one-to-many dbTable (exports+=ExportAssignement)+ // exports
*  pojogen-ignore-many-to-one dbTable (imports+=ImportAssignement)+ // imports
*  pojogen-inherit-many-to-one dbTable (imports+=ImportAssignement)+ // imports
*  pojogen-create-one-to-many dbTable (exports+=ExportAssignement)+ // exports
*  pojogen-create-many-to-one dbTable (imports+=ImportAssignement)+ // imports
*  pojogen-association-one-to-one dbTable (imports+=ImportAssignement)+ // imports
*  pojogen-table-many-to-many dbTable (many2s+=ManyToManyAssignement)+
*  pojogen-inherit-discriminator dbTable dbColumn (inheritance+=InheritanceAssignement)+
*  pojogen-generate-methods (methods+)+
*  pojogen-generate-operators (operatorsSuffix)?
*  pojogen-implements-interfaces toImplements=ImplementsAssignement 
*  pojogen-extends-class toExtends=ExtendsAssignement
*  pojogen-implements-interfaces-generics toImplementsGenerics=ImplementsAssignementGenerics 
*  pojogen-extends-class-generics toExtendsGenerics=ExtendsAssignementGenerics
*  pojogen-generate-wrappers;
*  pojogen-generate-validation-annotations;
*  pojogen-preserve-foreign-keys (dbTables+)*
*  pojogen-make-it-final;
*  pojogen-version-column version (PLUS (dbTables+)+)? (MINUS (dbNotTables+)+)?
*  pojogen-debug-level (OFF | FATAL | ERROR | WANR | INFO | DEBUG | TRACE);
*  pojogen-pojos-for-procedures (procPojos+=ProcedurePojoAssignement)+
*  pojogen-pojos-for-functions (funPojos+=FunctionPojoAssignement)+
*  pojogen-active-filter activeFilter
*  pojogen-package packageQualifiedName;
*  pojogen-enum-for-check-constraints enumName (dbCheckConstraints+)+
*  pojogen-column-annotations dbColumn annotations (+ dbTables)? (- dbTables)?;
*  pojogen-getter-annotations dbColumn annotations (+ dbTables)? (- dbTables)?;
*  pojogen-setter-annotations dbColumn annotations (+ dbTables)? (- dbTables)?;
*  pojogen-conflict-annotations annotations (+ dbTables)? (- dbTables)?;
*  pojogen-static-annotations annotations (+ dbTables)? (- dbTables)?;
*  pojogen-constructor-annotations annotations (+ dbTables)? (- dbTables)?;
*  pojogen-pojo-annotations annotations (+ dbTables)? (- dbTables)?;

###META SQL directives
*  metagen-global-sequence dbSequence metaType? (+ dbTables)? (- dbTables)?;
*  metagen-table-sequence dbTable dbSequence metaType?;
*  metagen-global-identity dbIdentity metaType? (+ dbTables)? (- dbTables)?;
*  metagen-table-identity dbTable dbIdentity metaType;
*  metagen-sqltype-meta-type (sqlType->metaType(->extType)?)+;
*  metagen-column-meta-type dbTable (sqlType->metaType(->extType)?)+;
*  metagen-statement-meta-type dbStatement (sqlType->metaType(->extType)?)+;
*  metagen-make-it-final;
*  metagen-like-columns (dbTable dbColumns)?;
*  metagen-not-like-columns (dbTable dbColumns)?;
*  metagen-generate-sequences;
*  metagen-generate-identities;
*  metagen-generate-idgenerators;
*  metagen-generate-default-idgenerators;
*  metagen-function-result dbFunction type
*  metagen-function-result-set dbFunction dbTableName
*  metagen-procedure-result-set dbProcedure dbTableName
*  metagen-debug-level (OFF | FATAL | ERROR | WANR | INFO | DEBUG | TRACE);
*  metagen-generate-operators;
*  metagen-optimize-insert (dbTables+)?;
*  metagen-optional-features dbStatement (optionalFeatures+)+
*  metagen-active-filter activeFilter
*  metagen-insert-skip-default-values (PLUS (dbTables+)+)? (MINUS (dbNotTables+)+)?

###DAO directives
*  daogen-ignore-tables dbTablesNames;
*  daogen-only-tables dbTablesNames;
*  daogen-implements-interfaces toImplements=ImplementsAssignement
*  daogen-extends-class toExtends=ExtendsAssignement
*  daogen-implements-interfaces-generics toImplementsGenerics=ImplementsAssignementGenerics 
*  daogen-extends-class-generics toExtendsGenerics=ExtendsAssignementGenerics
*  daogen-make-it-final;
*  daogen-function-result dbFunction resultType=PojoType
*  daogen-debug-level (OFF | FATAL | ERROR | WANR | INFO | DEBUG | TRACE);
*  daogen-active-filter activeFilter
*  daogen-package packageQualifiedName;
*  daogen-implementation-package packageQualifiedName;

###Primary objects' symbolic names
*  is-pojo pojo (: classSimpleName | classQualifiedName);
*  is-annotation annotation (: classSimpleName | classQualifiedName);
*  is-table table dbTable;
*  is-procedure procedure dbProcedure;
*  is-function function dbFunction;
