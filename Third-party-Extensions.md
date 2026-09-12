On this page, the JUnit community collects a list of third-party test engines and extensions.

To add your own, please [raise an issue](https://github.com/junit-team/junit-framework/issues/new/choose).

## JUnit Platform Test Engines

- [Bnd JUnit Platform Tester/Bundle Engine](https://bnd.bndtools.org/chapters/310-testing.html): running JUnit Platform tests in an OSGi environment
- [Cucumber](https://github.com/cucumber/cucumber-jvm/tree/main/cucumber-junit-platform-engine): Use the JUnit Platform to execute Cucumber scenarios.
- [Drools Scenario](https://github.com/tisoft/junit-drools-testscenario-engine): A JUnit5 test engine capable of running Drools test scenarios.
- [jqwik](http://jqwik.net/): brings Property-Based Testing to the JVM. 
- [jovial - Clojure JUnit TestEngine](https://git.sr.ht/~ajoberstar/jovial): JUnit Platform engines for Clojure test frameworks.
- [Kotest](https://github.com/kotest/kotest): test framework for Kotlin with assertions, property testing and data driven tests.
- [Mainrunner](https://github.com/sormuras/mainrunner): JUnit Platform Test Engine launching Java programs.
- [ScalaTest](https://github.com/helmethair-co/scalatest-junit-runner): JUnit Platform engine for ScalaTest tests.
- [Specsy](http://specsy.org/): Specsy is a BDD-style unit-level testing framework for Scala, Groovy, Java.
- [Spek](https://github.com/JetBrains/spek): A Test Framework for Kotlin.
- [Spock](https://spockframework.org/): a testing, specification, and mocking framework for JVM developers.
- [TestNG](https://github.com/junit-team/testng-engine): Allows executing TestNG tests on the JUnit Platform.
- [Verifyica](https://github.com/verifyica-team/verifyica): parameterized class / scenario / integration testing test engine.
- [Vintage Timeout](https://github.com/snazy/junitvintagetimeout): run JUnit Vintage (JUnit 4) with per-test-class timeouts.

Engine authors may also add a minimal working example to the [junit-multiple-engines](https://github.com/junit-team/junit5-samples/tree/main/junit-multiple-engines) project.

## JUnit Platform Build Support

- [Android JUnit 5](https://github.com/mannodermaus/android-junit5): Unit Testing with JUnit 5 for Android
- [Junit-Reporter](https://github.com/kncept/junit-reporter): HTML report plugin for Gradle or CLI.

## JUnit Jupiter Extensions

- [ActiveMQ Artemis](https://activemq.apache.org/components/artemis/documentation/latest/unit-testing.html) extensions for JUnit Jupiter which create an embedded ActiveMQ Artemis server, etc.
- [AEM JUnit Jupiter](http://wcm.io/testing/aem-mock/junit5/apidocs/): JUnit Jupiter extension for [Adobe Experience Manager](https://helpx.adobe.com/experience-manager/using/creating-cq-web-application-uses.html) that allows one to inject `AemContext` parameters in test methods and ensures that the context is set up and torn down properly.
- [Apache OpenWebBeans CDI 2 Test Support](http://openwebbeans.apache.org/openwebbeans-junit5.html): use CDI SE API with JUnit Jupiter.
- [Apache Meecrowave Test Support](http://openwebbeans.apache.org/meecrowave/testing/index.html): test your CDI/JAX-RS/JSON-P/JSON-B/Microprofile application very easily.
- [AWS JUnit Jupiter](https://github.com/madhead/aws-junit5): JUnit Jupiter extensions that allow to inject AWS SDK clients in test classes.
- [Azure CosmosDB](https://github.com/okohub/azure-cosmosdb-junit-extension) : A modifiable extension that prepares Azure Java client and enables Spring's Sql annotation style testing. It also has [Testcontainers](https://github.com/testcontainers/testcontainers-java) support that mocks Azure CosmosDB with an emulator. 
- [BDD JUnit Jupiter](https://github.com/udaychandra/bdd): JUnit Jupiter extension to create and run stories and behaviors a.k.a BDD specification tests.
- [CDI Test](https://github.com/guhilling/cdi-test): Testing CDI Beans with JUnit Jupiter.
- [Capture System.out and System.err](https://github.com/blindpirate/junit5-capture-system-output-extension): Capture System.out and System.err outputs in tests.
- [Citrus Framework](http://www.citrusframework.org/reference/html/index.html#run-with-junit5): Enable Citrus related dependency injection and parameter resolving
- [classpath-junit-extension](https://github.com/fridujo/classpath-junit-extension): Run tests with a modified classpath
- [coroutines-test](https://github.com/asarkar/coroutines-test): Includes a JUnit Jupiter extension that can dump coroutines on timeout.
- [Database Rider](https://github.com/database-rider/database-rider#junit-5): Adds support for [DbUnit](http://dbunit.sourceforge.net/) in JUnit Jupiter tests 
- [DbRaccoon](https://github.com/yuizho/db-raccoon): A JUnit Jupiter extension to make the test data setup easier.
- [DbSetup annotations](https://github.com/isengrim613/junit5-dbsetup-annotations): JUnit Jupiter extension for [DbSetup](http://dbsetup.ninja-squad.com/)
- [Docker](https://faustxvi.github.io/junit5-docker/): start docker containers before running tests and stop them afterwards
- [docker-junit-extension](https://gitlab.com/ongresinc/docker-junit-extension): allow start / stop docker containers before / after a test or reusing them between test executions; support mount resources inside docker containers; allow to run commands inside containers and / or to run containers from inside tests (requires JDK 8+).
- [Elementary](https://github.com/Pante/elementary): A suite of JUnit Jupiter extensions that provides a real annotation processing environment during testing.
- [Fakegen](https://github.com/DennisRippinger/fakegen): A test library to fill an object graph with random data
- [GreenMail](https://github.com/rosolko/greenmail-junit5): JUnit Jupiter support for [GreenMail](http://www.icegreen.com/greenmail/)
- [grpc-test](https://github.com/asarkar/grpc-test): Includes a JUnit Jupiter extension that can automatically release gRPC resources at the end of the test.
- [InlineGherkin](https://github.com/mibutec/InlineGherkinExtension): JUnit Jupiter extension to write gherkin like specification tests in JUnit test methods.
- [instancio-junit](https://www.instancio.org/user-guide/#junit-jupiter-integration): an extension for working with the [Instancio](https://github.com/instancio/instancio) library
- [Jersey JUnit](https://github.com/hanleyt/jersey-junit) for testing JAX-RS and Jersey-based applications using the Jersey test framework
- [Jexter](https://github.com/thundra-io/jexter): A collection of reusable JUnit Jupiter extensions to improve the quality of your tests
- [jFairy](https://github.com/rweisleder/jfairy-junit-extension): Extension for JUnit which provides injection of random data
- [JGiven](https://github.com/TNG/JGiven/tree/master/jgiven-junit5): Behavior-Driven Development in plain Java
- [Jimfs JUnit Jupiter](https://github.com/scordio/jimfs-junit-jupiter): A JUnit Jupiter `@TempDir` extension based on the in-memory file system [Jimfs](https://github.com/google/jimfs)
- [JPA Unit](https://github.com/dadrus/jpa-unit): Enables easy testing of JPA entities with an arbitrary JPA provider
- [json-snapshot](https://json-snapshot.github.io/): A way to implement snapshot testing for POJOs in a similar way to Jest, but compatible with JUnit.
- [JUnit Converters](https://github.com/scordio/junit-converters): Collection of argument converters for JUnit parameterized testing
- [JUnit Extensions](https://glytching.github.io/junit-extensions/): JUnit Jupiter equivalents of some of the common JUnit 4 rules: `ExpectedException`, `TemporaryFolder`, etc.
- [junit-json-params](http://www.joshka.net/junit-json-params/): Use JSON as a source in parameterized tests
system for performance-testing.
- [JUnit Pioneer](http://junit-pioneer.org/): JUnit Jupiter extension pack, pushing the frontiers on Jupiter.
- [Jupiter Parallel Load Extension](https://github.com/authorjapps/zerocode/wiki/JUnit5-Jupiter-Parallel-Load-Extension) - Run JUnit5/Jupiter tests in parallel. This is particularly useful for automated load/stress testing 
- [Kafka JUnit](https://github.com/charithe/kafka-junit): For testing with a Kafka broker
- [Kafka JUnit](https://github.com/salesforce/kafka-junit): Another library for testing with a Kafka broker
- [LazyParams](https://github.com/lazyparams/lazyparams): Parameterization solution that enables a regular JUnit test to make itself parameterized by introducing parameters in midair during the test execution
- [Log Spy Kt](https://github.com/buchner/log-spy-kt-extension): A Kotlin-centric, Java-friendly library for unit testing logging in the JVM. 
- [LogUnit](https://github.com/netmikey/logunit): A Java library for unit-testing logging.
- [MicroShed Testing](https://microshed.org/microshed-testing/): For writing true-to-production integration tests for Java EE and MicroProfile applications
- [minutest](https://github.com/dmcg/minutest): A Spek-like Kotlin library that separates tests from fixtures and allows both to be defined and manipulated as data.
- [MockitoExtension](https://github.com/mockito/mockito/blob/release/2.x/subprojects/junit-jupiter/src/main/java/org/mockito/junit/jupiter/MockitoExtension.java): Extension that initializes mocks and handles strict stubbings. This extension is the JUnit Jupiter equivalent of Mockito's `MockitoJUnitRunner` for JUnit 4.
  - Available in the `mockito-junit-jupiter` artifact.
- [mockito-rest-spring](https://github.com/skjolber/mockito-rest-spring) Mocking external services defined using Swagger/OpenAPI
- [MockKExtension](https://github.com/mockk/mockk#junit5): JUnit Jupiter extension for the _Mock K_ mocking library for Kotlin
- [osgi-test](https://github.com/osgi/osgi-test): A suite of test utilities for testing code inside an OSGi framework, including a number of [Jupiter extensions](https://github.com/osgi/osgi-test/tree/main/org.osgi.test.junit5):
   - BundleContextExtension - for automatically rolling back changes to the `BundleContext` made within the test scope;
   - ServiceExtension - for automatically injecting references to services and releasing them at the end of the test scope.
   - ConfigurationExtension - for automatically setting up configurations for a test and for obtaining references to configurations from within a test.
- [Pact extension](https://github.com/DiUS/pact-jvm/tree/master/pact-jvm-provider-junit5): JUnit Jupiter extension for consumer driven contract testing using [Pact](https://docs.pact.io/)
- [QuickPerf](https://github.com/quick-perf/quickperf/): quickly evaluate some performance properties
- [Rerunner-Jupiter](https://github.com/artsok/rerunner-jupiter/): Re-run failed JUnit Jupiter tests immediately 
- [rest-assured-extension](https://github.com/JensPiegsa/rest-assured-extension): use REST-assured in JUnit Jupiter test cases with simple configuration to test your server APIs
- [resteasy-junit-extension](https://github.com/resteasy/resteasy-junit-extension): An extension for using the Jakarta REST (JAX-RS) `SeBootstrap` for testing REST endpoints.
- [S3Mock](https://github.com/adobe/S3Mock): JUnit Jupiter Extension for running Adobes S3Mock from Unit Tests.
- [Samebug](https://github.com/igorstojanovski/SamebugExtension):  JUnit Jupiter extension for [Samebug](https://samebug.io/)
- [SBT Jupiter Interface](https://github.com/maichler/sbt-jupiter-interface): Implementation of SBT's test interface for JUnit Jupiter
- [Scoped System Properties](https://github.com/bmuskalla/scoped-system-properties): Easy to use and lock-free way to scope system properties and avoid changing global state
- [selenium-jupiter](https://bonigarcia.github.io/selenium-jupiter/): Extension for Selenium `WebDriver` (also compatible with Appium)
- `SpringExtension` for JUnit Jupiter support in the [Spring Framework](https://spring.io/projects/spring-framework)
  - Official [SpringExtension](https://docs.spring.io/spring/docs/current/spring-framework-reference/testing.html#testcontext-junit-jupiter-extension) in Spring Framework 5.x
  - Unofficial [SpringExtension](https://github.com/sbrannen/spring-test-junit5) for use with Spring Framework 4.3.x
- [Stdin/Stdout Helper](https://github.com/drop-project-edu/stdin-stdout-junit-helper): Helper for testing stdin/stdout interactions
- [System.exit()](https://github.com/tginsberg/junit5-system-exit): Test code that calls `System.exit()`
- [TableTest](https://github.com/nchaugen/tabletest): Data-driven testing with the TableTest format
- [Talend Component Kit](https://talend.github.io/component-runtime/main/1.1.13/index-testing-components.html): test your Studio or Pipeline Designer components/connectors with JUnit Jupiter
- [Togglz](https://github.com/togglz/togglz): Feature Flags for the Java platform
- [Unroll Extension for Kotlin](https://github.com/blindpirate/junit5-unroll-extension): provide Spock-like `where` and `@Unroll` support for Kotlin
- [upREST](https://github.com/selesy/uprest): Verify your REST services
- [Variist](https://github.com/tegonal/variist): Kotlin library that helps in setting up data-driven tests (for parameterized or dynamic tests)
- [Wiremock](https://github.com/lanwen/wiremock-junit5): Inject ready-to-use WireMock server in test methods
- [wiremock-extension](https://github.com/JensPiegsa/wiremock-extension): use WireMock in JUnit Jupiter by annotating test classes and fields (also supports mocking multiple servers and custom configuration)
- [wiremock-junit-jupiter](https://github.com/sparkmuse/wiremock-junit-jupiter): JUnit Jupiter minimalistic extension to automatically start and inject WireMock servers with a single annotation `@Wiremock`
- [XWiki Component Mocking](http://dev.xwiki.org/xwiki/bin/view/Community/Testing#HJavaUnitTesting): JUnit Jupiter extension to automatically inject mock components for `@Inject` fields, and more. See also the [source code](https://github.com/xwiki/xwiki-commons/blob/master/xwiki-commons-tools/xwiki-commons-tool-test/xwiki-commons-tool-test-component/src/main/java/org/xwiki/test/junit5/mockito/MockitoComponentManagerExtension.java).
