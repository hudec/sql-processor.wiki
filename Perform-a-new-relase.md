**How to release for example the version 1.6.1 and prepare 1.7.0-SNAPSHOT**

### Check your GPG public key is uploaded
gpg --gen-key<br>
gpg --send-keys xxx<br>
gpg --output mykey.asc --export -a xxx<br>
make it public at http://pgp.mit.edu:11371/<br>

### Do the new local release and prepare the next release
in ~/git/sql-processor<br>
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
http://repo2.maven.org/maven2/org/sqlproc/<br>

### Do sample release
edit ~/git/sql-processor/scripts/change-version.xml<br>
1.6.1-SNAPSHOT to 1.6.1 <br>
and<br>
ant -f change-version.xml<br>
cd ~/git/sql-processor/sql-samples/<br>
mvn clean install<br>
cd ~/git/sql-processor<br>
git add .<br>
git ci -m "[maven-release-plugin] prepare release sql-processor-samples-1.6.1"<br>
git tag -a sql-processor-samples-1.6.1 -m "[maven-release-plugin] release sql-processor-samples-1.6.1"<br>
git push<br>
git push origin --tags<br>

### Prepare the next sample release
edit ~/git/sql-processor/scripts/change-version.xml<br>
1.6.1 to 1.7.0-SNAPSHOT<br>
cd ~/git/sql-processor<br>
mvn clean install<br>
cd ~/git/sql-processor/sql-samples/<br>
mvn clean install<br>
cd ~/git/sql-processor<br>
git add .<br>
git ci -m "[maven-release-plugin] prepare for next development iteration"<br>
git push<br>
mvn deploy<br>
~/git/hudec.github.com<br>

### Make javadoc public<br>
git co sql-processor-parent-1.6.1<br>
mvn javadoc:javadoc<br>
mkdir -p ~/git/hudec.github.com/javadoc/1.6.1/core<br>
cp -r sql-processor/target/site/apidocs/* ~/git/hudec.github.com/javadoc/1.6.1/core<br>
mkdir -p ~/git/hudec.github.com/javadoc/1.6.1/hibernate<br>
cp -r sql-processor-hibernate/target/site/apidocs/* ~/git/hudec.github.com/javadoc/1.6.1/hibernate<br>
mkdir -p ~/git/hudec.github.com/javadoc/1.6.1/spring<br>
cp -r sql-processor-spring/target/site/apidocs/* ~/git/hudec.github.com/javadoc/1.6.1/spring<br>
cd ~/git/hudec.github.com<br>
git add .<br>
git ci -m "Javadoc 1.6.1"<br>
git push<br>
edit https://github.com/hudec/sql-processor/wiki - update Javadoc reference<br>
cd ~/git/sql-processor<br>
git co master<br>
git st<br>

### Announce it
edit https://github.com/hudec/sql-processor/wiki - update News<br>



