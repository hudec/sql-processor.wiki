##Introduction
The new features of the SQL Processor Eclipse plugin (**SQLEP**) version 1.1.0 are

* POJO modelling and source code generation
* POJO model generation based on DB model

The best approach is to put all new control directives into a separate file `pojo.qry`. It has to be located alongside the `statements.qry` (contains the runtime SQLP artifacts) and `definitions.qry` (contains control artifacts described in the tutorial [[Eclipse plugin tutorial]]):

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

After the `pojo.qry` saving - the POJO `Library.java` is automatically generated in the directory `src-gen/org/sqlproc/sample/simple/model`:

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

To force this feature in the IDE, the project has to be imported with the following snippets in the `pom.xml`:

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

TODO

##POJO model generation based on DB model
TODO
