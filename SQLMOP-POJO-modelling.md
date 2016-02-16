###The tutorial is updated for SQLP 3.1 and SQLMOP 2.5

##Introduction
The SQL Processor Eclipse Model plugin (SQLMOP) enables

* POJO model generation based on DB model
* POJO modelling and source code generation

It works in a very simple fashion. After the installation every file with the extension `model` is associated with this smart editor. The basic picture of this editor activated in STS is the next one:

[[plugin11-pojo.png]]

The best approach is to use the next files  

* `definitions.model` for SQLMOP contains only artifacts (**control artifacts**), which are used by the SQLMOP itself. In fact they are control directives, which help the Eclipse plugins to generate the POJO model from DB.
* `pojo.model` contains the POJO model itself. It is based on the [Xtext](http://www.eclipse.org/Xtext/) and offers all its advanced features, like syntax colloring, code completion, outline, validation and so on. Based on this file the Java classes are generated.

##Installation
The simplest way to install the SQL Processor plugin is to copy the following jars into dropins directory:

* [[http://sql-processor.org/plugins/model-releases/plugins/org.sqlproc.model_2.5.0.jar]]
* [[http://sql-processor.org/plugins/model-releases/plugins/org.sqlproc.model.ui_2.5.0.jar]]
* [[http://sql-processor.org/plugins/model-releases/plugins/org.sqlproc.plugin.lib_2.5.0.jar]]

The dropins directory is located in the STS/Eclipse main directory. For example it can be `~/sts-bundle/sts-3.7.2.RELEASE/dropins/` for STS. After that, it's necessary to restart the IDE. (Also the modelling plugins like Xtext should be installed, please see [[IDE Setup and Coding Standards]]).

This tutorial is based on the sample project [[https://github.com/hudec/sql-processor/tree/master/sql-samples/simple-jdbc-pojo]].

##POJO modelling and source code generation
The SQLMOP enables POJO definition using the Xtext grammar, like in the following snippet from the `pojo.model`:

    package org.sqlproc.sample.simple.model {

      #Serializable(1) #Equals(id) #HashCode(id) #ToString(id,name)
      #Pojo Library {
        #PrimaryKey #Index
        #Attr Long id
        #Required
        #Attr String name
        #Attr java.util.List <Subscriber> subscribers
      }
    }

After saving the `pojo.model` - the POJO `Library.java` is automatically generated in the directory `src-gen/org/sqlproc/sample/simple/model`:

    package org.sqlproc.sample.simple.model;

    import ...

    @Pojo
    @SuppressWarnings("all")
    public class Library implements Serializable {
      private final static long serialVersionUID = 1L;
  
      public final static String ORDER_BY_ID = "ID";
  
      public Library() {
      }
  
      public Library(final String name) {
        super();
        setName(name);
      }
  
      private Long id;
  
      public Long getId() {
        return this.id;
      }
  
      public void setId(final Long id) {
        this.id = id;
      }
  
      public Library _setId(final Long id) {
        this.id = id;
        return this;
      }
      ....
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

###Packages
The top level element in the POJO modelling is the package:

    package org.sqlproc.sample.simple.model {
      ...
    }

There can be a couple of packages 


    package org.sqlproc.sample.simple.model {
      ...
    }

    package org.sqlproc.sample.model.impl {
      ...
    }

###POJOs
Inside the package there are POJOs' definitions

      #Pojo Library {
        ...
      }

All keywords that start with `#` are META annotations. The `#Pojo` is label for the POJO itself. POJO can be accompanied with the modifiers (another META annotations) or keywords 

* prefix `abstract` - the result Java class is abstract
* prefix `final` - the POJO definition won't be overwritten in the case the POJOs are generated from DB model
* postfix `extends AnotherPojo` - the result Java class extends AnotherPojo class
* `#Serializable(1)` - the result Java class is serializable with the specific value of serialVersionUID
* `#Equals(id)` - in the result class the `equals()` method is generated. In the parentheses there is a list of relevant attributes. 
* `#HashCode(id)` - in the result class the `hashCode()` method is generated. In the parentheses there is a list of relevant attributes.
* `#ToString(id,name)` - in the result class the `toString()` method is generated. In the parentheses there is a list of relevant attributes.

There are much more META annotations, which can be used. They are described in more specific tutorials.

All the generated Java classes can be forced to implement required interfaces. It can be done as in the following example

    package org.sqlproc.sample.simple.model {

      implements java.io.Reader
      implements java.io.Serializable

      pojo Library  {
        #PrimaryKey #Index
        #Attr Long id
      ...
    }

All the generated Java classes can be forced to extend one Java class. It can be done as in the following example

    package org.sqlproc.sample.simple.model {

      extends org.sqlproc.sample.simple.model.BasePojo

      pojo Library  {
        #PrimaryKey #Index
        #Attr Long id
      ...
    }

###Attributes
Inside the POJO there are attributes' definitions. The label for them is `#Attr`. The attribute can be native

    #Attr int id

or it can be another of Java class type

    #Attr Long id

or it can be a reference to another POJO

    #Attr Subscriber subscriber

In all cases the content assist can help. For example when you press a Ctrl-Space after `#Attr `, a list of all Java classes on the classpath is offered.

More, the attributes can be of generic type

    #Attr java.util.List <Media> library

or array

    #Attr Subscriber[] subscribers

Attributes can be accompanied with the modifiers (another META annotations)

* `required` - in the case the related column in DB table is NOT NULL. This attribute becomes a parameter in the Java class constructor.
* `discriminator` - the related column in DB table is discriminator
* `primaryKey` - the related column in DB table is primary key

For every attribute one getter and 2 setters are generated. For example for the attribute `id` in the POJO `Library`

      pojo Library serializable 1  {
        id : java.lang.Long primaryKey
        ...

the following code is generated

    private Long id;
    public Long getId() {
      return id;
    }
    public void setId(Long id) {
      this.id = id;
    }
    public Library _setId(Long id) {
      this.id = id;
      return this;
    }

The setter `_setId` can be used in the Dutch style code

    Library library = new Library()._setId(1L)._setName("Mestska knihovna");

###Methods
Inside the POJO there can be also the next methods' definitions

    equals ::: id
    hashCode ::: id
    toString ::: id name

The related methods in the generated Java class are created. After the control characters `:::` there's a list of all attributes, which are utilized inside the method body. For example for the previous model snippet the following code is generated for the POJO `Library`

    @Override
    public boolean equals(Object obj) {
      if (this == obj)
        return true;
      if (obj == null)
        return false;
      if (getClass() != obj.getClass())
        return false;
      Library other = (Library) obj;
      if (id != other.id)
        return false;
      return true;
    }  
  
    @Override
    public int hashCode() {
      final int prime = 31;
      int result = 1;
      result = prime * result + (int) (id ^ (id >>> 32));
      return result;
    }  
  
    @Override
    public String toString() {
      return "Library [id=" + id + ", name=" + name + "]";
    }
  
    public String toStringFull() {
      return "Library [id=" + id + ", name=" + name + "]";
    }

The difference between `toString` and `toStringFull` is that in the `toString` no referenced attributes are used. This is to prevent the circular references.

##POJO model generation based on DB model
Please see [[SQLEP 1.1.x POJO generation]]
