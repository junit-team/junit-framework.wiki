### Overview

Please note that there is considerable overlap between this page and [Extending JUnit's Standard Behaviour](Extending-JUnit's-Standard-Behaviour).

### Should support:
- Starting all tests in a given project / folder / class
  - I think allowing third parties to provide test discovery strategies could be an interesting solution to this - kcooney
- Starting a subset of tests given some filtering criteria
  - including subset of parameterized tests
- Watching the progress of running tests
- Collecting the result of tests run with all necessary details (eg Stack trace, source position)
  - capture stdout/stderr per test - @ttddyy
    - _given that a) tests can start threads and b) tests can run in parallel, doing this will be slow and inaccurate. Instead, we could provide a way for the code starting the test run to attach a listener and add additional data to the test run report, so third-party developers could add this_ - kcooney
- Navigation from test result to source (which might or might not be Java code)
- Controlling test execution from a different process or JVM
- Stopping test execution midway
- The registration of more than one SPI (test execution engine)

### Might Support

- Running tests in parallel (where possible)
  - _This sounds more important that some things on the "must support" list_ - kcooney (+1 @ttddyy)
  - configurable in many details (e.g.: `ParallelComputer` & `ParallelComputerBuilder` in surefire, not the one in `org.junit.experimental`) - @ttddyy
- Choose test order so that the latest changes will be tested first (like in JUnit max)
- Run test continuously (triggered by changes in production code or test code)
- Connect test run data with other data like coverage information
- Parameters for a test being determined during a test run (aka Data Providers)
- New tests being dynamically added during the test run (allowing tests to "queue up" new tests etc) - kcooney
  - _I'm sceptical about this one. I haven't seen the need to do this so far and it makes it impossible to have setup run before and after an arbitrary group of tests defined by some tag, because at any time a test with that tag might get added. Therefore I think registration of tests should be limited to a phase before tests get executed. Although I think it should be possible to start executing tests in a different thread while still working on the registration_ - *Jens Schauder*.
  - The main example of this I've seen is wanting to generate tests from rows in a data file or dynamically computed collection.  Current requirements mean that either the data file has to be opened before any tests run (holding on to resources much longer than necessary), or the whole data file has to be treated as a single test.  Jens, do you have an example of what "an arbitrary group of tests defined by some tag" means more specifically?  I think there may be a way to get both here.
  - What I mean by 'tag's is a generalization of JUnit4s categories. Tags could be things like `Needs-database` `uses-interface-y` and it should be able to wrap some kind of modifiers similar to Rules around tests with specific tags. Including, but not limited to running only tests with/without a tag. I think a way to solve the conflict would be to make the <test-discovery> - <test-registration> - <test-execution> like a pipeline, so that already registered tests can get executed, while still new tests are getting added. But code in the execution phase should not be able to add more tests. At least I'm still afraid that this would introduce problems later on. - schauder

- since jenkins is the major CI, it would be nice to have report generator in standard package - @ttddyy
- Allow multiple parameters(data providers) and consumer tests in single class. (e.g.: [junit-dataprovider](https://github.com/TNG/junit-dataprovider))  - @ttddyy
  - _I think we should design an extension mechanism that allows third-party libraries to design their own APIs for providing parameters (without defining a new runner). We can either provide our own implementation, or work with an existing open source project (like JUnit-params) to update their library to work without a custom runner (either via meta-annotations or an annotation like `@MethodParameterizer(JUnitParams.class)`)_ - @kcooney
  - _I agree with @kcooney that we need to provide generic support for method argument resolution via a new extension model. Extensions should be able to register themselves for both instance-level dependency injection and method-level dependency injection (i.e., by resolving method arguments from their own custom source, whether it be from a data set for parameterized tests, from a Spring `ApplicationContext`, etc.). This functionality is analogous to Spring MVC's generic support for `HandlerMethodArgumentResolver`._ - @sbrannen

## Reporting / Listener API

There should be a separate API for informing interested parties (IDEs, CI-Server, Console ...) about what is going on inside JUnit.

* start/end of JUnit
* start/end of setup/teardown of a test class
* start/end of setup/teardown of a test method
* start/end of a test method (including testresult)
* failed assert and maybe even successful assert - @jlink
* failed assumption at the test class level
* failed assumption at the test method level
* skipped/ignored test class
* skipped/ignored test method
* custom info events that can be used by a TestSource / TestEngine to further structure a test. Examples could be something like JBehave which might use _(Events like this are also generated by [Tumbler-Glass] (https://tumbler-glass.googlecode.com/hg/apidocs/tumbler/Tumbler.html); it would be really helpful to make event data available via standard reports, and integrated using tools such as annotations, lambdas and static injection. Easily-customizable reporting that can be integrated with CI /build tools is something that I think belongs on the "should support" list.)_ - mlschechter
    * info: Scenario
    * info: Given
    * info: When
    * info: Then

### Test Result Format

* The Exchange Format of the Test report (currently an XML Format) is also important.
 * _As far as I know, there is no easy API to handle the files and no specification (DTD, XSD..) for this XML format. The files are consumed by a lot of tools (IDEs or CI Tools like Jenkins). Merging multiple report files or producing a dashboard is also an important feature. I know only an Ant Task to achieve this._ - @jmini
  * _The XML format was created by the Apache Ant team, and is produced by various build tools, not JUnit. There is an [XSD specification](https://windyroad.com.au/dl/Open%20Source/JUnit.xsd). Most (if not all) IDEs use a custom format, because you cannot stream the XML report format during the test run, and IDE users want immediate feedback. We could provide a supported API for the XML format, but I think we should consider designing a streaming test result API (and possibility have a listener implementation that produced the Ant XML format from that API). I personally think we should leave building dashboards to other projects_ - @kcooney
 * _I agree with @kcooney that there are essentially two separate issues here: 1) report generation (after completion of an entire test run) which could be XML, JSON, etc. and 2) real-time updates on the status of the test run (likely best served via a streaming API or events, though potentially implemented via polling of the API)._ - @sbrannen