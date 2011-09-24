How to release for example 1.6.1 and prepare 1.7.0-SNAPSHOT
-----------------------------------------------------------
### check your GPG public key is uploaded

### do local release and prepare next release
in ~/git/sql-processor
mvn release:clean
mvn release:prepare
mvn release:perform

### do Sonatype release
go to https://oss.sonatype.org/index.html#welcome
user xxx
go to staging directories
check reuired artifact and control it
close it
release it

### check it at
https://oss.sonatype.org/content/groups/public/org/sqlproc/
http://repo2.maven.org/maven2/org/sqlproc/

### do sample release
edit ~/git/sql-processor/scripts/change-version.xml
1.6.1-SNAPSHOT to 1.6.1 
and
ant -f change-version.xml
cd ~/git/sql-processor/sql-samples/
mvn clean install
cd ~/git/sql-processor
git add .
git ci -m "[maven-release-plugin] prepare release sql-processor-samples-1.6.1"
git tag -a sql-processor-samples-1.6.1 -m "[maven-release-plugin] release sql-processor-samples-1.6.1"
git push
git push origin --tags

### prepare next sample release
edit ~/git/sql-processor/scripts/change-version.xml
1.6.1 to 1.7.0-SNAPSHOT
cd ~/git/sql-processor
mvn clean install
cd ~/git/sql-processor/sql-samples/
mvn clean install
cd ~/git/sql-processor
git add .
git ci -m "[maven-release-plugin] prepare for next development iteration"
git push
mvn deploy
~/git/hudec.github.com

### make javadoc public
git co sql-processor-parent-1.6.1
mvn javadoc:javadoc
mkdir -p ~/git/hudec.github.com/javadoc/1.6.1/core
cp -r sql-processor/target/site/apidocs/* ~/git/hudec.github.com/javadoc/1.6.1/core
mkdir -p ~/git/hudec.github.com/javadoc/1.6.1/hibernate
cp -r sql-processor-hibernate/target/site/apidocs/* ~/git/hudec.github.com/javadoc/1.6.1/hibernate
mkdir -p ~/git/hudec.github.com/javadoc/1.6.1/spring
cp -r sql-processor-spring/target/site/apidocs/* ~/git/hudec.github.com/javadoc/1.6.1/spring
cd ~/git/hudec.github.com
git add .
git ci -m "Javadoc 1.6.1"
git push
edit https://github.com/hudec/sql-processor/wiki - update Javadoc reference
cd ~/git/sql-processor
git co master
git st

### announce it
edit https://github.com/hudec/sql-processor/wiki - update News


