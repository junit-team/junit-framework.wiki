## Overview

The OpenJDK team has asked the JUnit team to test with JDK 9 Early Access builds and report any showstopper issues to them.

This wiki page therefore serves to publicly track our ongoing progress.

## Resources

- [JUnit 5 Issue #296](https://github.com/junit-team/junit5/issues/296)
- [JUnit 5 Issue #425](https://github.com/junit-team/junit5/issues/425)
- [JUnit 5 Issue #775](https://github.com/junit-team/junit5/issues/775)
- [JDK 9 early access builds](https://jdk9.java.net/download/)
- [Project Jigsaw: Module System Quick-Start Guide](http://openjdk.java.net/projects/jigsaw/quick-start)
- [Gradle 3.0 nightly builds](http://gradle.org/gradle-nightly-build/)
  - [nightly release notes](https://docs.gradle.org/nightly/release-notes)
- [Gradle JDK 9 Support](https://github.com/gradle/gradle/blob/master/design-docs/jdk9-support.md) wiki page
- [Travis CI JDK 9 Support](https://github.com/travis-ci/travis-ci/issues/5520)

## Manual Test Results

The following are the results of manual JUnit 5 builds using Gradle 3.0 with JDK 8 and JDK 9.

Note: `gct` is an alias for `gradlew clean test`.

### August 20, 2016

- ✅ `gct` with **Gradle 3.0** and **JDK 1.8.0_112-ea-b04**
- ✅ `gct` with **Gradle 3.0** and **JDK 9-ea+131**
- ✅ `gct` with **Gradle 3.0** and **JDK 9-ea+131-jigsaw-nightly-h5400-20160818**

### July 23, 2016

- ✅ `gct` with **Gradle 3.0-milestone-2** and **JDK 1.8.0_112-ea-b03**
- ✅ `gct` with **Gradle 3.0-milestone-2** and **JDK 9-ea+128**
- ✅ `gct` with **Gradle 3.0-milestone-2** and **JDK 9-ea+127-jigsaw-nightly-h5308-20160721** (_1st tests against Jigsaw_)

### July 2, 2016

- ✅ `gct` with **Gradle 3.0-20160702000020+0000** and **JDK 1.8.0_92-b14**
- ✅ `gct` with **Gradle 3.0-20160702000020+0000** and **JDK 9-ea+124**

### June 27, 2016

- ✅ `gct` with **Gradle 3.0-20160627000036+0000** and **JDK 1.8.0_92-b14**
- ✅ `gct` with **Gradle 3.0-20160627000036+0000** and **JDK 9-ea+124**

### June 15, 2016

- ✅ `gct` with **Gradle 3.0-20160615000025+0000** and **JDK 1.8.0_92-b14**
- ✅ `gct` with **Gradle 3.0-20160615000025+0000** and **JDK 9-ea+122**
