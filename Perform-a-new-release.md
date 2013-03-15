###Notice - The tutorial is updated for SQLP 2 and SQLEP 1.3 / Back to [[Tutorials]]

**How to release for example the version 1.9.1 and prepare 1.9.2-SNAPSHOT**

### Check your GPG public key is uploaded
gpg --gen-key<br>
gpg --send-keys xxx<br>
gpg --output mykey.asc --export -a xxx<br>
make it public at http://pgp.mit.edu:11371/<br>

### Prepare the new release - SQLEP, archetypes and samples
gedit ~/git/sql-processor/scripts/change-version-partial.xml<br>
1.9.1-SNAPSHOT to 1.9.1<br>
1.2.1-SNAPSHOT to 1.2.1<br>
1.2.1.qualifier to 1.2.1<br>
and<br>
cd ~/git/sql-processor/scripts/<br>
ant -f change-version-partial.xml<br>
cd ~/git/sql-processor<br>
git add .<br>
git ci -m "[maven-release-plugin] prepare release"<br>
git push<br>

### Do the new release and prepare the next release - SQLP
cd ~/git/sql-processor<br>
mvn release:clean<br>
mvn release:prepare<br>
mvn release:perform<br>

### Do Sonatype release
go to https://oss.sonatype.org/index.html#welcome<br>
user xxx<br>
go to the staging directories<br>
check the required artifact and control it<br>
close it<br>
release it<br>

### Check it at
https://oss.sonatype.org/content/groups/public/org/sqlproc/<br>
### After cca 8 hours check it at
http://repo2.maven.org/maven2/org/sqlproc/<br>

### Prepare the next release - SQLEP, archetypes and samples
gedit ~/git/sql-processor/scripts/change-version-partial.xml<br>
1.9.1 to 1.9.2-SNAPSHOT<br>
1.2.1 to 1.2.2-SNAPSHOT<br>
1.2.1 to 1.2.2.qualifier<br>
and<br>
cd ~/git/sql-processor/scripts/<br>
ant -f change-version-partial.xml<br>
cd ~/git/sql-processor<br>
mvn clean install<br>
cd ~/git/sql-processor/sql-samples/<br>
mvn clean install<br>
cd ~/git/sql-processor/sql-processor-eclipse/org.sqlproc.dsl.parent/<br>
mvn clean install<br>
cd ~/git/sql-processor<br>
git add .<br>
git ci -m "[maven-release-plugin] prepare for next development iteration"<br>
git push<br>
mvn deploy<br>

### Make javadoc public<br>
git co sql-processor-parent-1.9.1<br>
mvn javadoc:javadoc<br>
mkdir -p ~/git/hudec.github.com/javadoc/1.9.1/core<br>
cp -r sql-processor/target/site/apidocs/* ~/git/hudec.github.com/javadoc/1.9.1/core<br>
mkdir -p ~/git/hudec.github.com/javadoc/1.9.1/hibernate<br>
cp -r sql-processor-hibernate/target/site/apidocs/* ~/git/hudec.github.com/javadoc/1.9.1/hibernate<br>
mkdir -p ~/git/hudec.github.com/javadoc/1.9.1/spring<br>
cp -r sql-processor-spring/target/site/apidocs/* ~/git/hudec.github.com/javadoc/1.9.1/spring<br>
cd ~/git/hudec.github.com<br>
git add .<br>
git ci -m "Javadoc 1.9.1"<br>
git push<br>
edit https://github.com/hudec/sql-processor/wiki - update Javadoc reference<br>
cd ~/git/sql-processor<br>
git co master<br>
git st<br>

### Make SQLEP public<br>
cd ~/git/sql-processor/sql-processor-eclipse/<br>
git co sql-processor-parent-1.9.1<br>
cd ~/git/sql-processor/sql-processor-eclipse/org.sqlproc.dsl.parent/<br>
mvn clean install<br>
cd ~/git/sql-processor/sql-processor-eclipse/<br>
cp ./org.sqlproc.dsl/target/org.sqlproc.dsl-1.2.1.jar ~/git/hudec.github.com/plugins<br>
cp ./org.sqlproc.dsl.ui/target/org.sqlproc.dsl.ui-1.2.1.jar ~/git/hudec.github.com/plugins<br>
cd ~/git/hudec.github.com/plugins/releases/<br>
find . -name "*.jar" -exec git rm {} \;<br>
unzip ~/git/sql-processor/sql-processor-eclipse/org.sqlproc.dsl.updatesite/target/org.sqlproc.dsl.updatesite-1.2.1.zip<br>
cd ~/git/hudec.github.com<br>
git add .<br>
git ci -m "SQLEP 1.2.1"<br>
git push<br>
edit https://github.com/hudec/sql-processor/wiki - update SQLEP reference<br>
cd ~/git/sql-processor<br>
git co master<br>
git st<br>

### Announce it
edit https://github.com/hudec/sql-processor/wiki - update News<br>
cd ~/git/sql-processor.wiki/<br>
git pull<br>

### Do the new release and prepare the next release - only SQLEP
cd ~/git/sql-processor/sql-processor-eclipse/org.sqlproc.dsl.parent<br>
mvn org.eclipse.tycho:tycho-versions-plugin:set-version -DnewVersion=1.2.2<br>
sed -i  's/.qualifier//g' ../org.sqlproc.dsl.updatesite/category.xml<br>
mvn clean install<br>
cd ~/git/hudec.github.com/plugins/releases/<br>
find . -name "*.jar" -exec git rm {} \;<br>
unzip ~/git/sql-processor/sql-processor-eclipse/org.sqlproc.dsl.updatesite/target/org.sqlproc.dsl.updatesite-1.2.2.zip<br>
git add .<br>
git ci -m "SQLEP 1.2.2"<br>
git push<br>
cd ~/git/sql-processor/sql-processor-eclipse/<br>
git add .<br>
git ci -m "[maven-release-plugin] prepare release sql-processor-eclipse-1.2.2"<br>
git tag -a -m "[maven-release-plugin] prepare release sql-processor-eclipse-1.2.2" sql-processor-plugin-1.2.2<br>
git push<br>
git push --tags<br>
<br>
cd ~/git/sql-processor/sql-processor-eclipse/org.sqlproc.dsl.parent<br>
mvn org.eclipse.tycho:tycho-versions-plugin:set-version -DnewVersion=1.2.3-SNAPSHOT<br>
sed -i 's/1.2.2/1.2.3\.qualifier/g' ../org.sqlproc.dsl.updatesite/category.xml<br>
mvn clean install<br>
cd ~/git/sql-processor/sql-processor-eclipse/<br>
git add .<br>
git ci -m "[maven-release-plugin] prepare for next development iteration"<br>
git push<br>

### settings.xml content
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

