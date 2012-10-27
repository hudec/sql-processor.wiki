##POJO model generation based on DB model

The next new feature of SQLEP is the ability to generate the POJOs model based on DB layout. It can significantly help to improve coding efficiency. 

It's usage is rather simple. Let's have the following control directives in the `definitions.qry`, as is described in [[Eclipse plugin tutorial]]:

    database-is-online;
    database-jdbc-driver oracle.jdbc.OracleDriver;
    database-has-url jdbc:oracle:thin:@127.0.0.1:1521:xe;
    database-login-username sqlsample;
    database-login-password sqlsample;
    database-active-schema SQLSAMPLE;

Next in `pojo.qry` lets model package

    package org.sqlproc.sample.simple.model {
    
    }

Set cursor inside the  