###Notice - The tutorial is updated for SQLP 2.2 and SQLEP 1.6 / Back to [[Tutorials]]

###Basic usage

####To create a simple JDBC application
mvn archetype:generate -DarchetypeGroupId=org.sqlproc -DarchetypeArtifactId=sqlproc-archetype-simple-jdbc -DgroupId=org.sample -DartifactId=simple -Dversion=1.0-SNAPSHOT -Dpackage=org.sample -DarchetypeVersion=2.2.0

As the central Maven repository doesn't refresh it's archetype catalogue so often, the next alternative can be used

mvn archetype:generate -DarchetypeGroupId=org.sqlproc -DarchetypeArtifactId=sqlproc-archetype-simple-jdbc -DgroupId=org.sample -DartifactId=simple -Dversion=1.0-SNAPSHOT -Dpackage=org.sample -DarchetypeVersion=2.2.0 -DarchetypeCatalog=https://oss.sonatype.org/content/groups/public

####To create a simple Spring application
mvn archetype:generate -DarchetypeGroupId=org.sqlproc -DarchetypeArtifactId=sqlproc-archetype-simple-spring -DgroupId=org.sample -DartifactId=simple2 -Dversion=1.0-SNAPSHOT -Dpackage=org.sample -DarchetypeVersion=2.2.0

As the central Maven repository doesn't refresh it's archetype catalogue so often, the next alternative can be used

mvn archetype:generate -DarchetypeGroupId=org.sqlproc -DarchetypeArtifactId=sqlproc-archetype-simple-spring -DgroupId=org.sample -DartifactId=simple2 -Dversion=1.0-SNAPSHOT -Dpackage=org.sample -DarchetypeVersion=2.2.0 -DarchetypeCatalog=https://oss.sonatype.org/content/groups/public

###SNAPSHOT usage
It requires the SQLP to be installed in the local M2 repository.

####To create a simple JDBC application
mvn archetype:generate -DarchetypeGroupId=org.sqlproc -DarchetypeArtifactId=sqlproc-archetype-simple-jdbc -DgroupId=org.sample -DartifactId=simple -Dversion=1.0-SNAPSHOT -Dpackage=org.sample -DarchetypeVersion=2.2.1-SNAPSHOT -DarchetypeCatalog=localhost

####To create a simple Spring application
mvn archetype:generate -DarchetypeGroupId=org.sqlproc -DarchetypeArtifactId=sqlproc-archetype-simple-spring -DgroupId=org.sample -DartifactId=simple2 -Dversion=1.0-SNAPSHOT -Dpackage=org.sample -DarchetypeVersion=2.2.1-SNAPSHOT -DarchetypeCatalog=localhost
