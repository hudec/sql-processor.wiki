###Introduction
The new features of the SQL Processor (SQLP) version2.0.0 and SQL Processor Eclipse Plugin (SQLEP) version 1.3.0 are

* the unified grammar
* the simplified terminology

Unfortunately, the side effect is the backward compatibility is broken.

###Control directives
The control directives for POJOs and DB tables identification have been renamed

* **ident**, **identx** for dynamic input values identification (input forms)
* **col**, **colx**, **out**, **outx** for output values identification (result classes)
* **dbcol** for database tables/columns identification
