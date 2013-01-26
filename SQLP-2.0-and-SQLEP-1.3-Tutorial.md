###Introduction
The new features of the SQL Processor (SQLP) version 2.0.0 and the SQL Processor Eclipse Plugin (SQLEP) version 1.3.0 are

* the unified grammar
* the simplified terminology

Unfortunately, the side effect is that the backward compatibility is broken.

###Control directives
The control directives for POJOs and DB tables identification have been renamed

* **in** for dynamic input values identification - it references POJO class
* **inx** for dynamic input values identification - it references POJO entity
* **out** for output values identification - it references POJO class
* **outx** for output values identification - it references POJO entity
* **col** for database tables/columns identification
