##Introduction

###STS
The best IDE for the SQL Processor development is **STS**, this time in version **2.7.0.RELEASE**.  For the SQL Processor Eclipse plugin usage or development (as it is based on **Xtext 2.0**), the next installation is also required: 

* Ecore Tools SDK	1.0.0
* EMF - Eclipse Modeling Framework SDK	2.7.0
* MWE 2 language SDK	2.0.0
* MWE 2 runtime SDK	2.0.0
* Xpand SDK	1.1.0
* Xtext SDK	2.0.0

###Eclipse
Another possibility is to use the **Eclipse 3.7 (Indigo)**. For the SQL Processor Eclipse plugin usage or development (as it is based on **Xtext 2.0**), the next installation is recommended:

* eclipse-SDK-3.7-linux-gtk.tar.gz

and the plugins:

* Eclipse SDK	3.7.0
* Ecore Tools SDK	1.0.0
* EMF - Eclipse Modeling Framework SDK	2.7.0
* m2e - Maven Integration for Eclipse	1.0.0
* m2e - slf4j over logback logging (Optional)	1.0.0
* MWE 2 language SDK	2.0.0
* MWE 2 runtime SDK	2.0.0
* Xpand SDK	1.1.0
* Xtext SDK	2.0.0

##Details of settings
* General/Workspace

* * Text File Encoding = UTF-8
* * Text File Line Delimiter = Unix 
* Java/Editor/Save Actions

* * Perform the selected actions on save = true
* * Format Source Code = true (format all lines) 
* Java/Code Style/Formatter

* * New active profile sql
* * Indentation - Tab policy = Spaces only
* * Indent a Tab size = 4
* * Line Wrapping - max. line length = 120
* * Comments/Line width = 120 
* XML/XML Files/Editor

* * Line width = 120
* * Ident using spaces
* * Indentation size=4 
* Java/Code Style/Code Templates

* * Automatically add comments=true
* * Comments/File - is empty
* * Comments/Types
```java
            /**
             * @author Complete Name
             *
             * ${tags}
             */
```

##Build
All the SQL Processor projects are based on the Maven. So the import of type "Existing Maven Projects" into the STS/Eclipse has to be used. Of course, also the standard command line build can be used.