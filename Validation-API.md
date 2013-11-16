#### Table of Contents
[Validation API](#validation-api)<br>
[Sample validator](#sample-validator)<br>

The new features of the SQL Processor (SQLP) version 2.2.5 is the API for the input form validation, devoted for the CRUD statements (INSERT ant UPDATE)

<a name="second-level-cache"/> 
###Validation API
The input data validation is the most common approach, how prevent DB from incorrect data seeding. There is lot of validation libraries, for example from Hibernate.

The SQLP doesn't have a goal to bring a new validator. Rather, using a smart API, it gives us a possibility to reuse any validation library. The SQLP knows, when the input value should be validated. On the other side, it delegates the validation process to the third library.

The validation API is
* [SqlValidator
](https://github.com/hudec/sql-processor/blob/master/sql-processor/src/main/java/org/sqlproc/engine/validation/SqlValidator.java) - the most important interface for the validation process invocation
* [SqlValidatorFactory](https://github.com/hudec/sql-processor/blob/master/sql-processor/src/main/java/org/sqlproc/engine/validation/SqlValidatorFactory.java) - the factory for `SqlValidator`. It can cooperate with the `SqlEngineFactory`
* [SqlValidationContext](https://github.com/hudec/sql-processor/blob/master/sql-processor/src/main/java/org/sqlproc/engine/validation/SqlValidationContext.java) - just a container for the interval validator representation
* [SqlValidationResult](https://github.com/hudec/sql-processor/blob/master/sql-processor/src/main/java/org/sqlproc/engine/validation/SqlValidationResult.java) - just a container for the internal validator result
* [SqlValidationException](https://github.com/hudec/sql-processor/blob/master/sql-processor/src/main/java/org/sqlproc/engine/validation/SqlValidationException.java) - this exception is raised in INSERT/UPDATE statements in the case of any incorrect input data

The complete Javadoc is [http://sql-processor.org/javadoc/2.2.5/core/org/sqlproc/engine/validation/package-summary.html]

<a name="sample-validator"/> 
###Sample validator
The sample presented this feature is the [Simple HSQLDB](https://github.com/hudec/sql-processor/tree/master/simple-samples/simple-hsqldb). We are going to use the library `hibernate-validator`, so the next fragment should be located in [pom.xml](https://github.com/hudec/sql-processor/blob/master/simple-samples/simple-hsqldb/pom.xml):

            <dependency>
                <groupId>javax.validation</groupId>
                <artifactId>validation-api</artifactId>
                <version>1.1.0.Final</version>
            </dependency>
            <dependency>
                <groupId>org.hibernate</groupId>
                <artifactId>hibernate-validator</artifactId>
                <version>4.3.1.Final</version>
            </dependency>
