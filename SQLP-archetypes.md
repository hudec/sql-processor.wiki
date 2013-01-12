###Basic usage

mvn archetype:generate -DarchetypeGroupId=org.sqlproc -DarchetypeArtifactId=sqlproc-archetype-simple-jdbc -DgroupId=org.sample -DartifactId=simple -Dversion=1.0-SNAPSHOT -Dpackage=org.sample -DarchetypeVersion=1.9.1 -DinteractiveMode=false -DarchetypeCatalog=https://oss.sonatype.org/content/groups/public

mvn archetype:generate -DarchetypeGroupId=org.sqlproc -DarchetypeArtifactId=sqlproc-archetype-simple-spring -DgroupId=org.sample -DartifactId=simple2 -Dversion=1.0-SNAPSHOT -Dpackage=org.sample -DarchetypeVersion=1.9.1 -DinteractiveMode=false -DarchetypeCatalog=https://oss.sonatype.org/content/groups/public

###SNAPSHOT usage
It requires the SQLP to be installed in the local M2 repository.

mvn archetype:generate -DarchetypeGroupId=org.sqlproc -DarchetypeArtifactId=sqlproc-archetype-simple-jdbc -DgroupId=org.sample -DartifactId=simple -Dversion=1.0-SNAPSHOT -Dpackage=org.sample -DarchetypeVersion=1.9.1-SNAPSHOT -DarchetypeCatalog=localhost

mvn archetype:generate -DarchetypeGroupId=org.sqlproc -DarchetypeArtifactId=sqlproc-archetype-simple-spring -DgroupId=org.sample -DartifactId=simple2 -Dversion=1.0-SNAPSHOT -Dpackage=org.sample -DarchetypeVersion=1.9.1-SNAPSHOT -DarchetypeCatalog=localhost
