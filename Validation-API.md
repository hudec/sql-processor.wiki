#### Table of Contents
[Validation API](#validation-api)<br>
[Sample validator](#sample-validator)<br>

The new features of the SQL Processor (SQLP) version 2.2.5 is the API for the input form validation, devoted for the CRUD statements (INSERT ant UPDATE)

<a name="second-level-cache"/> 
###Validation API
The input data validation is the most common approach, how prevent DB from incorrect data seeding. There is lot of validation libraries, for example from Hibernate.

The SQLP doesn't have a goal to bring a new validator. Rather, using a smart API, it gives us a possibility to reuse any validation library. The SQLP knows, when the input value should be validated. On the other side, it delegates the validation process to the third library.

<a name="sample-validator"/> 
###Sample validator

xxx