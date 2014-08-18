SQLEP standalone is a clone of SQL Processor Eclipse Plugin, which can be used outside of the IDE. 

### Basic command line usage
Two modes are supported.
**Mode 1**: POJO & DAO Java source files generation using model files:

    java -jar sqlep.jar -models modelsFile1,modelsFile2... [-source sourceDir] [-target targetDir] [-verify]

For example:

    java -jar sqlep.jar -models pojo.qry,dao.qry -target src-gen

**Mode 2**: POJO, DAO and META SQL models generation using control directives:

    java -jar sqlep.jar -control controlDirectivesFile -pojo pojoModelsFile -dao daoModelsFile -sql metaSqlsFile [-ddl ddlsFile] [-source sourceDir] [-target targetDir] [-nomerge]

For example:

    java -jar sqlep.jar -control definitions.qry -pojo pojo.qry -dao dao.qry -sql statements.qry

**Arguments**:
* `-models filename[.filename]` - comma separated list of model files names (eg. pojo.qry,dao.qry)
* `-target dirname` - a target directory (eg. src-gen)
* `-source dirname` - a source directory (eg. src/main/resources)
* `-control filename` - a control directives file name
* `-pojo filename` - a POJO models file name
* `-dao filename` - a DAO models file name
* `-sql filename` - a META SQLs file name
* `-ddl filename` - a DDLs file name
* `-nomerge` - do not merge generated artefacts with existing ones
* `-verify` - do not generate Java source files, only verify models files
  

### Extended command line usage
For the most cases the JDBC driver or Validator should be on the CLASSPATH. In this case the better approach is to use the next command line invocation (the net snippet is for sample [Simple HSQLDB](https://github.com/hudec/sql-processor/tree/master/simple-samples/simple-hsqldb)):
 
    java -cp sqlep.jar:hsqldb-2.3.2.jar:validation-api-1.1.0.Final.jar org.eclipse.jdt.internal.jarinjarloader.JarRsrcLoader -control definitions.qry -pojo pojo.qry -dao dao.qry -sql statements.qry -ddl hsqldb.ddl -nomerge -source src/main/resources -target src/main/resources

and

    java -cp sqlep.jar:hsqldb-2.3.2.jar:validation-api-1.1.0.Final.jar org.eclipse.jdt.internal.jarinjarloader.JarRsrcLoader -models pojo.qry,dao.qry -source src/main/resources -target src-gen

### Maven usage

TODO