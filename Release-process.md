## With Maven and Maven central

### Prerequisites

* Permissions to the org.sqldroid:sqldroid project in Maven Central (can be set up by submitting a support ticket to [Sonatype JIRA](https://issues.sonatype.org/)
* PGP key used to sign the Jar file [(long explanation)](https://central.sonatype.org/pages/working-with-pgp-signatures.html)
  * Install PGP from http://www.gnupg.org/download/
  * `gpg --gen-key`
  * Find your key ID in `gpg2 --list-keys`
  * Upload the key to the public key server `gpg2 --keyserver hkp://pool.sks-keyservers.net --send-key <key id>`
  * The `maven-gpg-plugin` configured in `pom.xml` should now ensure that the release gets signed
* Make sure `${ANDROID_HOME}/platforms/android-${android.platform}/android.jar` is available. Currently, `android.platform` is 21.

### Performing a release

1. `mvn -Prelease release:prepare` runs the test and tags the next version (the `-P` flag activates the `release` profile in `pom.xml` which is necessary to tag correctly)
2. `mvn -Prelease release:perform` checks out the tag, runs the tests again and deploys jar, source-jar and javadoc-jar to Maven Central

## With Rubygems

### Adjust the version 
Bump the version in ```lib/sqldroid/version.rb```.  Use a ```.dev``` suffix for development versions and ```.rc.0```for release candidates, counting upwards.

### Review TODO and FIXME markers

### Check the fork queue and pull requests

### Check open issues

### Run the tests
TODO!  No tests, yet.

### Build the packages
```rake release```  This will build the jars and the gem, and upload the gem to **rubygems.org**.

We should upload the jars to a maven repository, I think.  Can anybody help us with this?

### Upload the jars to GitHub
Upload the jars to https://github.com/SQLDroid/SQLDroid/downloads

### Announce the release
* Post a message on the mailing list at http://groups.google.com/group/sqldroid
* Twitter?
* Reddit?

Use the README as a template for the announcements.

### Anything else we should do for a release?
