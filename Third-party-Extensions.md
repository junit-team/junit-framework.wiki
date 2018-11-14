On this page, the JUnit community collects a list of third-party test engines and extensions.

Feel free to add your own!

## JUnit Platform Test Engines

- [Specsy](http://specsy.org/)
- [Spek](https://github.com/JetBrains/spek)
- [KotlinTest](https://github.com/kotlintest/kotlintest)
- [Cucumber](https://github.com/signed/junit-cucumber-engine)
- [Drools Scenario](https://github.com/tisoft/junit-drools-testscenario-engine)
- [jqwik](http://jqwik.net/)
- [Brahms Maingine](https://github.com/sormuras/brahms#-brahms-maingine)
- [Brahms Sifisoco](https://github.com/sormuras/brahms#-brahms-single-file-source-code-testengine)

Engine authors may also add a minimal working example to the [junit5-multiple-engines](https://github.com/junit-team/junit5-samples/tree/master/junit5-multiple-engines) project.

## JUnit Platform Build Support

- [Junit-Reporter](https://github.com/kncept/junit-reporter): HTML report plugin for Gradle or CLI.
- [Android JUnit 5](https://github.com/mannodermaus/android-junit5): Unit Testing with JUnit 5 for Android

## JUnit Jupiter Extensions

- `SpringExtension` for JUnit Jupiter support in the _Spring TestContext Framework_
  - Official [SpringExtension](https://docs.spring.io/spring/docs/current/spring-framework-reference/testing.html#testcontext-junit-jupiter-extension) in Spring Framework 5.0
  - Unofficial [SpringExtension](https://github.com/sbrannen/spring-test-junit5) for use with Spring Framework 4.3.x
- [MockitoExtension](https://github.com/mockito/mockito/blob/release/2.x/subprojects/junit-jupiter/src/main/java/org/mockito/junit/jupiter/MockitoExtension.java): Extension that initializes mocks and handles strict stubbings. This extension is the JUnit Jupiter equivalent of Mockito's `MockitoJUnitRunner` for JUnit 4.
  - Available in the `mockito-junit-jupiter` artifact.
- [MockKExtension](https://github.com/mockk/mockk#junit5): JUnit Jupiter extension for the _Mock K_ mocking library for Kotlin
- [Docker](https://faustxvi.github.io/junit5-docker/)
- [upREST](https://github.com/selesy/uprest)
- [JGiven](https://github.com/TNG/JGiven/tree/master/jgiven-junit5)
- [SBT Jupiter Interface](https://github.com/maichler/sbt-jupiter-interface): Implementation of SBT's test interface for JUnit Jupiter
- [CDI Test](https://github.com/guhilling/cdi-test): Testing CDI Beans with JUnit 5.
- [JPA Unit](https://github.com/dadrus/jpa-unit): Enables easy testing of JPA entities with an arbitrary JPA provider
- [selenium-jupiter](https://bonigarcia.github.io/selenium-jupiter/): Extension for Selenium `WebDriver` (also compatible with Appium)
- [jFairy](https://github.com/rweisleder/jfairy-junit-extension)
- [Togglz](https://github.com/togglz/togglz)
- [Database Rider](https://github.com/database-rider/database-rider#junit-5): Adds support for [DbUnit](http://dbunit.sourceforge.net/) in JUnit Jupiter tests 
- [Rerunner-Jupiter](https://github.com/artsok/rerunner-jupiter/): Re-run failed JUnit-Jupiter tests immediately 
- [Wiremock](https://github.com/lanwen/wiremock-junit5): Inject ready-to-use wiremock server in test methods
- [wiremock-extension](https://github.com/JensPiegsa/wiremock-extension): use WireMock in JUnit 5 by annotating test classes and fields (also supports mocking multiple servers and custom configuration)
- [mockito-rest-spring](https://github.com/skjolber/mockito-rest-spring) Mocking external services defined using Swagger/OpenAPI
- [Kafka JUnit](https://github.com/charithe/kafka-junit): For testing with a Kafka broker
- [Kafka JUnit](https://github.com/salesforce/kafka-junit): Another library for testing with a Kafka broker
- [JUnit Extensions](https://glytching.github.io/junit-extensions/): JUnit Jupiter equivalents of some of the common JUnit 4 rules: `ExpectedException`, `TemporaryFolder`, etc.
- [JUnit Pioneer](http://junit-pioneer.org/): JUnit 5 extension pack, pushing the frontiers on Jupiter.
- [Jersey JUnit](https://github.com/hanleyt/jersey-junit) for testing JAX-RS and Jersey-based applications using the Jersey test framework
- [Unroll Extension for Kotlin](https://github.com/blindpirate/junit5-unroll-extension): provide Spock-like `where` and `@Unroll` support for Kotlin
- [GreenMail](https://github.com/rosolko/greenmail-junit5): JUnit Jupiter support for [GreenMail](http://www.icegreen.com/greenmail/)
- [S3Mock](https://github.com/adobe/S3Mock): JUnit Jupiter Extension for running Adobes S3Mock from Unit Tests.
- [Citrus Framework](http://www.citrusframework.org/reference/html/index.html#run-with-junit5): Enable Citrus related dependency injection and parameter resolving
- [XWiki Component Mocking](http://dev.xwiki.org/xwiki/bin/view/Community/Testing#HJavaUnitTesting): JUnit Jupiter extension to automatically inject mock components for @Inject fields, and more. See also the [source code](https://github.com/xwiki/xwiki-commons/blob/master/xwiki-commons-tools/xwiki-commons-tool-test/xwiki-commons-tool-test-component/src/main/java/org/xwiki/test/junit5/mockito/MockitoComponentManagerExtension.java).
- [Pact extension](https://github.com/DiUS/pact-jvm/tree/master/pact-jvm-provider-junit5): JUnit Jupiter extension for consumer driven contract testing using [Pact](https://docs.pact.io/)
- [Samebug](https://github.com/igorstojanovski/SamebugExtension):  JUnit Jupiter extension for [Samebug](https://samebug.io/)
- [DbSetup annotations](https://github.com/isengrim613/junit5-dbsetup-annotations): JUnit Jupiter extension for [DbSetup](http://dbsetup.ninja-squad.com/)
- [minutest](https://github.com/dmcg/minutest): A Spek-like Kotlin library that separates tests from fixtures and allows both to be defined and manipulated as data.
- [InlineGherkin](https://github.com/mibutec/InlineGherkinExtension): JUnit Jupiter extension to write gherkin like specification tests in JUnit test methods.