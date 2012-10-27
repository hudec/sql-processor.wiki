##Introduction
The new features of the SQL Processor Eclipse plugin (**SQLEP**) version 1.1.0 are

* POJO modelling and source code generation
* POJO model generation based on DB model

The best approach is to put all new control directives into a separate file `pojo.qry`. It has to be located alongside the `statements.qry` (contains the runtime SQLP artifacts) and `definitions.qry` (contains the control artifacts described in the tutorial [[Eclipse plugin tutorial]]):

[[plugin11-pojo.png]]

This tutorial is based on the sample project [[https://github.com/hudec/sql-processor/tree/master/sql-samples/simple-jdbc-pojo]].

##POJO modelling and source code generation
The SQLEP enables POJO definition using the Xtext grammar, like in the following snippets from the `pojo.qry`:

    package org.sqlproc.sample.simple.model {

      pojo Library serializable 1  {
        id : java.lang.Long primaryKey
        name : java.lang.String required
        equals ::: id
        hashCode ::: id
        toString ::: id name
      }
    }

After saving the `pojo.qry` - the POJO `Library.java` is automatically generated in the directory `src-gen/org/sqlproc/sample/simple/model`:

    package org.sqlproc.sample.simple.model;
    import java.io.Serializable;

    public class Library implements Serializable {
      private static final long serialVersionUID = 1L;
	
      public Library() {
      }
      public Library(String name) {
        this.name = name;
      }
  
      private Long id;
      public Long getId() {
        return id;
      }
      public void setId(Long id) {
        this.id = id;
      }
      // other getters and setters
    }

To force this feature in the IDE, the project has to be imported with the following snippet in the `pom.xml`:

    <build>
        <plugins>
            <plugin>
                <groupId>org.codehaus.mojo</groupId>
                <artifactId>build-helper-maven-plugin</artifactId>
                <version>1.7</version>
                <executions>
                    <execution>
                        <id>add-source</id>
                        <phase>generate-sources</phase>
                        <goals>
                            <goal>add-source</goal>
                        </goals>
                        <configuration>
                            <sources>
                                <source>src-gen</source>
                            </sources>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
            ....
    </build>

The top level element in the POJO modelling is the package:

    package org.sqlproc.sample.simple.model {
      ...
    }
 
Inside the package there are pojos' definitions

      pojo Library {
        ...
      }

POJO can be accompanied with the modifiers

* prefix `abstract` - the result Java class is abstract
* prefix `final` - the POJO definition won't be overwritten in the case the pojos are generated from DB model
* postfix `extends AnotherPojo` - the result Java class extends AnotherPojo class
* postfix `discriminator someValue` - used in special cases of inheritance [[More-inheritance-tutorial]]
* postfix `serializable someNumber` - the result Java class is serializable with the specific value of serialVersionUID

Inside the POJO there are attributes' definitions. The attribute can be native

    id _int

or it can be another Java class type

    id : java.lang.Integer

or it can be reference to another POJO

##POJO model generation based on DB model
TODO
