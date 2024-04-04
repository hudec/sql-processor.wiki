#### Table of Contents  
[Basic usage](#basic-usage)<br>
[SNAPSHOT usage](#snapshot-usage)<br>

<a name="basic-usage"/>

### Basic usage
#### To create a simple JDBC application
mvn archetype:generate -DarchetypeGroupId=org.sqlproc -DarchetypeArtifactId=sqlproc-archetype-simple-jdbc -DgroupId=org.sample -DartifactId=simple -Dversion=1.0-SNAPSHOT -Dpackage=org.sample -DarchetypeVersion=3.6.0

As the central Maven repository doesn't refresh it's archetype catalogue so often, the next alternative can be used

mvn archetype:generate -DarchetypeGroupId=org.sqlproc -DarchetypeArtifactId=sqlproc-archetype-simple-jdbc -DgroupId=org.sample -DartifactId=simple -Dversion=1.0-SNAPSHOT -Dpackage=org.sample -DarchetypeVersion=3.6.0 -DarchetypeCatalog=https://oss.sonatype.org/content/groups/public

#### To create a simple Spring application
mvn archetype:generate -DarchetypeGroupId=org.sqlproc -DarchetypeArtifactId=sqlproc-archetype-simple-spring -DgroupId=org.sample -DartifactId=simple2 -Dversion=1.0-SNAPSHOT -Dpackage=org.sample -DarchetypeVersion=3.6.0

As the central Maven repository doesn't refresh it's archetype catalogue so often, the next alternative can be used

mvn archetype:generate -DarchetypeGroupId=org.sqlproc -DarchetypeArtifactId=sqlproc-archetype-simple-spring -DgroupId=org.sample -DartifactId=simple2 -Dversion=1.0-SNAPSHOT -Dpackage=org.sample -DarchetypeVersion=3.6.0 -DarchetypeCatalog=https://oss.sonatype.org/content/groups/public

<a name="snapshot-usage"/>

### SNAPSHOT usage
It requires the SQLP to be installed in the local M2 repository.

#### To create a simple JDBC application
mvn archetype:generate -DarchetypeGroupId=org.sqlproc -DarchetypeArtifactId=sqlproc-archetype-simple-jdbc -DgroupId=org.sample -DartifactId=simple -Dversion=1.0-SNAPSHOT -Dpackage=org.sample -DarchetypeVersion=3.6.0-SNAPSHOT -DarchetypeCatalog=localhost

#### To create a simple Spring application
mvn archetype:generate -DarchetypeGroupId=org.sqlproc -DarchetypeArtifactId=sqlproc-archetype-simple-spring -DgroupId=org.sample -DartifactId=simple2 -Dversion=1.0-SNAPSHOT -Dpackage=org.sample -DarchetypeVersion=3.6.0-SNAPSHOT -DarchetypeCatalog=localhost

### The tutorial is updated for SQLP 3.6.0