#### Table of Contents  
[Check your GPG public key is uploaded](#1)<br>
[Prepare the new release - archetypes and samples](#2)<br>
[Do the new release and prepare the next release - SQLP](#3)<br>
[Do Sonatype release](#4)<br>
[Check the central Maven repos](#5)<br>
[Prepare the next release - archetypes and samples](#6)<br>
[Make javadoc public](#7)<br>
[Announce it](#8)<br>
[Do the new release and prepare the next release - SQLEP](#9)<br>
[Make SQLEP public](#10)<br>

**How to release for example the version 1.9.1 and prepare 1.9.2-SNAPSHOT**

<a name="1"/>

### Check your GPG public key is uploaded
gpg --gen-key<br>
gpg --send-keys xxx<br>
gpg --output mykey.asc --export -a xxx<br>
make it public at http://pgp.mit.edu:11371/<br>

<a name="2"/>

### Prepare the new release - archetypes and samples
gedit ~/git/sql-processor/scripts/change-version-partial.xml<br>
1.9.1-SNAPSHOT to 1.9.1<br>
cd ~/git/sql-processor/scripts/<br>
ant -f change-version-partial.xml<br>
cd ~/git/sql-processor<br>
git add .<br>
git ci -m "[maven-release-plugin] prepare release"<br>
git push<br>

<a name="3"/>

### Do the new release and prepare the next release - SQLP
cd ~/git/sql-processor<br>
mvn release:clean<br>
mvn release:prepare<br>
mvn release:perform<br>

<a name="4"/>

### Do Sonatype release
go to https://oss.sonatype.org/index.html#welcome<br>
https://central.sonatype.com/<br>
user xxx<br>
go to the staging directories<br>
check the required artifact and control it<br>
close it<br>
release it<br>

<a name="5"/>

### Check the central Maven repos
at<br>
https://oss.sonatype.org/content/groups/public/org/sqlproc/<br>
after cca 8 hours check it at<br>
https://repo1.maven.org/maven2/org/sqlproc/<br>

<a name="6"/>

### Prepare the next release - archetypes and samples
gedit ~/git/sql-processor/scripts/change-version-partial.xml<br>
1.9.1 to 1.9.2-SNAPSHOT<br>
cd ~/git/sql-processor/scripts/<br>
ant -f change-version-partial.xml<br>
cd ~/git/sql-processor<br>
mvn clean install<br>
cd ~/git/sql-processor/sql-samples/<br>
mvn clean install<br>
cd ~/git/sql-processor/simple-samples/<br>
mvn clean install<br>
cd ~/git/sql-processor<br>
git add .<br>
git ci -m "[maven-release-plugin] prepare for next development iteration"<br>
git push<br>
mvn deploy<br>

<a name="7"/>

### Make javadoc public
cd ~/git/sql-processor<br>
git co sql-processor-parent-1.9.1<br>
mvn javadoc:javadoc<br>
mkdir -p ~/git/hudec.github.com/javadoc/1.9.1/core<br>
cp -r sql-processor/target/site/apidocs/* ~/git/hudec.github.com/javadoc/1.9.1/core<br>
mkdir -p ~/git/hudec.github.com/javadoc/1.9.1/hibernate<br>
cp -r sql-processor-hibernate/target/site/apidocs/* ~/git/hudec.github.com/javadoc/1.9.1/hibernate<br>
mkdir -p ~/git/hudec.github.com/javadoc/1.9.1/spring<br>
cp -r sql-processor-spring/target/site/apidocs/* ~/git/hudec.github.com/javadoc/1.9.1/spring<br>
mkdir -p ~/git/hudec.github.com/javadoc/1.9.1/beans<br>
cp -r sql-processor-beans/target/site/apidocs/* ~/git/hudec.github.com/javadoc/1.9.1/beans<br>
cd ~/git/hudec.github.com<br>
git add .<br>
git ci -m "Javadoc 1.9.1"<br>
git push<br>
edit https://github.com/hudec/sql-processor/wiki - update Javadoc reference<br>
cd ~/git/sql-processor<br>
git co master<br>
git st<br>

<a name="8"/>

### Announce it
edit https://github.com/hudec/sql-processor/wiki - update News<br>
cd ~/git/sql-processor.wiki/<br>
git pull<br>

<a name="9"/>

### Do the new release and prepare the next release - SQLEP
cd ~/git/sql-processor-eclipse<br>
mvn org.eclipse.tycho:tycho-versions-plugin:set-version -DnewVersion=1.9.4<br>
sed -i  's/.qualifier//g' org.sqlproc.dsl.site/feature.xml<br>
mvn clean install<br>
git add .<br>
git ci -m "[maven-release-plugin] prepare release sql-processor-eclipse-1.9.4"<br>
git tag -a -m "[maven-release-plugin] prepare release sql-processor-eclipse-1.9.4" sql-processor-plugin-1.9.4<br>
git push<br>
git push --tags<br>
<br>
cd ~/git/sql-processor-eclipse<br>
mvn org.eclipse.tycho:tycho-versions-plugin:set-version -DnewVersion=1.9.5-SNAPSHOT<br>
sed -i 's/1.9.4/1.9.5\.qualifier/g' org.sqlproc.dsl.site/feature.xml<br>
mvn clean install<br>
git add .<br>
git ci -m "[maven-release-plugin] prepare for next development iteration"<br>
git push<br>

<a name="10"/>

### Make SQLEP public
cd ~/git/sql-processor-eclipse/<br>
git co sql-processor-plugin-1.9.4<br>
mvn clean install<br>
cp ./org.sqlproc.dsl/target/org.sqlproc.dsl-1.9.4.jar ~/git/hudec.github.com/plugins<br>
cp ./org.sqlproc.dsl.ui/target/org.sqlproc.dsl.ui-1.9.4.jar ~/git/hudec.github.com/plugins<br>
cd ~/git/hudec.github.com/plugins/releases/<br>
find . -name "*.jar" -exec git rm {} \;<br>
unzip ~/git/sql-processor-eclipse/org.sqlproc.dsl.site/target/org.sqlproc.dsl.site-1.9.4.zip<br>
cd ~/git/hudec.github.com<br>
git add .<br>
git ci -m "SQLEP 1.9.4"<br>
git push<br>
edit https://github.com/hudec/sql-processor-eclipse/wiki - update SQLEP reference<br>
cd ~/git/sql-processor-eclipse<br>
git co master<br>
git st<br>

<a name="11"/>

### settings.xml content - no more required for SQLP 2+
    <?xml version="1.0" encoding="UTF-8"?>
    <settings>
        <localRepository>/home/hudec/.m2/repository</localRepository>
        <profiles>
            <profile>
                <id>ext</id>
                <activation>
                    <activeByDefault>true</activeByDefault>
                </activation>
                <repositories>
                    <repository>
                        <id>central</id>
                        <url>http://repo1.maven.org/maven2</url>
                    </repository>
                    <repository>
                        <id>java.net</id>
                        <url>http://download.java.net/maven/2</url>
                    </repository>
                    <repository>
                        <id>maven2-repository.dev.java.net</id>
                        <url>http://download.java.net/maven/2/</url>
                    </repository>
                    <repository>
                        <id>Mirrors.ibiblio.org</id>
                        <url>http://mirrors.ibiblio.org/pub/mirrors/maven2/</url>
                    </repository>
                    <repository>
                        <id>mojo-executor-repository</id>
                        <url>http://mojo-executor.googlecode.com/svn/repo/</url>
                    </repository>
                    <repository>
                        <id>spring-maven-milestone</id>
                        <name>Springframework Maven Repository</name>
                        <url>http://maven.springframework.org/milestone</url>
                    </repository>
                </repositories>
                <pluginRepositories>
                    <pluginRepository>
                        <id>java.net</id>
                        <name>Java.net Repository for Maven2</name>
                        <url>http://download.java.net/maven/1/</url>
                        <layout>legacy</layout>
                    </pluginRepository>
                    <pluginRepository>
                        <id>eviwarePluginRepository</id>
                        <url>http://www.eviware.com/repository/maven2/</url>
                    </pluginRepository>
                </pluginRepositories>
            </profile>
        </profiles>
        <servers>
            <server>
              <id>sonatype-nexus-snapshots</id>
              <username>xxx</username>
              <password>xxx</password>
            </server>
            <server>
              <id>sonatype-nexus-staging</id>
              <username>xxx</username>
              <password>xxx</password>
            </server>
        </servers>
    </settings>

### The tutorial is updated for SQLP 2.2