###The tutorial is updated for SQLP 2.2.6+ and SQLEP 1.7.8+

###Introduction
The new features of the SQL Processor (SQLP) version 2.2.6 and the SQL Processor Eclipse Plugin (SQLEP) version 1.7.8 are

* references (REF) to another optional feature
* MAP based optional feature
* new REPLACE_LIKE_CHARS optional feature

All new features are presented on one sample. We want to search people utilizing the next SQL statement

    LIKE_BASIC_REPLACE_CHARS(QRY)=
      select p.ID @id, p.NAME_FIRST @name.first, p.NAME_LAST @name.last
      from PERSON p
      {= where
        {& p.id = :id}
        {& UPPER(p.NAME_FIRST) like :+name.first}
        {& UPPER(p.NAME_LAST) like :+name.last}
      }
    ;

So, for the names we can use the meta-characters `%` and `_`
