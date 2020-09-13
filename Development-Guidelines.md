Any pull request that contains integration tests to demonstrate the change and unit tests that test the code changes in isolation **will receive preferred treatment**. If no test cases or integration tests are included, pull request may sit dormant for a longer time.

### Building

**Starting with 1.5.x**, building the plugin requires a JDK9+ (JDK11 or a newer LTS version is strongly preferred) installed. It will build using the Java 8 release profile to ensure that the resulting code will execute on any JDK8 or better.

The source code contains a maven wrapper which will download and use the right version of maven to build. 

```
Install snapshot locally:
% ./mvnw clean install

Deploy snapshot to OSS:
% ./mvnw clean deploy

Release new version:
% ./mvnw clean release:clean release:prepare release:perform
```

The last two actions require admin access to the org.basepom repository on oss.sonatype.org.

#### Building older versions:

* _Before plugin version 1.3.0_ An environment variable `JAVA7_HOME` must be set before running the build which points at the JDK7 installation. If this variable is not set, the build will fail.
* _Plugin version 1.3.x and 1.4.x_ The [Maven toolchains plugin](https://maven.apache.org/plugins/maven-toolchains-plugin/) is used. A `~/.m2/toolchains.xml` file must exist on the local system (as described in the [Guide to using toolchains](https://maven.apache.org/guides/mini/guide-using-toolchains.html)).

### Developing code and sending pull requests

* Use spaces to indent, not hard tab characters. The code base uses four space indents, please respect this.
* Use the US-ASCII charset. If unicode characters are necessary (e.g. for a test case), please use the `\uxxxx` escape syntax.
* Do not reformat an existing file or imports. If an existing file is changed, please format the code similar to the rest of the file.

### Integration test suite

The duplicate finder plugin contains a comprehensive [integration test suite](Writing Integration Tests) to ensure its behavior and catch possible regressions. Any significant code change, feature addition or fix **must** come with a test that fails before the change is applied and passes afterwards.

#### Running integration tests

For JDK 8, JDK 11 and JDK 14, specific integration test profiles exist. Note that the code base must still be compiled with JDK9+, the test suites should be run on JDK 8, 11 or 14 respectively:

```
JDK 8: 
% ./mvnw -Pit-jdk8 invoker:integration-test invoker:verify

JDK 11: 
% ./mvnw -Pit-jdk11 invoker:integration-test invoker:verify

JDK 14: 
% ./mvnw -Pit-jdk14 invoker:integration-test invoker:verify
```
