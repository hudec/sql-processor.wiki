###Usage examples

mvn archetype:generate -DarchetypeGroupId=org.sqlproc -DarchetypeArtifactId=sqlproc-archetype-simple-jdbc -DgroupId=org.sample -DartifactId=simple -Dversion=1.0-SNAPSHOT -Dpackage=org.sample -DinteractiveMode=false

mvn archetype:generate -DarchetypeGroupId=org.sqlproc -DarchetypeArtifactId=sqlproc-archetype-simple-spring -DgroupId=org.sample -DartifactId=simple2 -Dversion=1.0-SNAPSHOT -Dpackage=org.sample -DinteractiveMode=false

###SNAPSHOT usage

mvn archetype:generate -DarchetypeGroupId=org.sqlproc -DarchetypeArtifactId=sqlproc-archetype-simple-jdbc -DgroupId=org.sample -DartifactId=simple -Dversion=1.0-SNAPSHOT -Dpackage=org.sample -DarchetypeVersion=1.9.1-SNAPSHOT -DarchetypeCatalog=localhost

mvn archetype:generate -DarchetypeGroupId=org.sqlproc -DarchetypeArtifactId=sqlproc-archetype-simple-spring -DgroupId=org.sample -DartifactId=simple2 -Dversion=1.0-SNAPSHOT -Dpackage=org.sample -DarchetypeVersion=1.9.1-SNAPSHOT -DarchetypeCatalog=localhost
 
TODO