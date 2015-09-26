Let's collect suggestions for the upcoming JUnit Lambda here...

## Code principals

I think listing some code principles of what JUnit should be and the focus of this project would be good - kcooney

- Prefer extension points over features
  - JUnit has never tried to be a swiss army knife 
  - Third party developers move more quickly than we do
  - Example: consider providing extension points to allow third-party developers to specify a strategy for parameterized tests
- it should be hard to write tests that behave differently based on how they are run
  - IDE vs build tool
  - All classes in a package vs a test suite vs a single class vs a single method
- it should be possible to understand how JUnit will treat a class based on reading the test class (and base class) and looking at the annotations
  - to quote David Saff' "I have sometimes been in the situation in which someone used a test framework in an extremely clever way that I couldn't find without serious digging. Because of this cleverness, tests failed in ways that looked like they were finding bugs in the production code, or (much worse!) tests passed that should have failed, because it wasn't clear that there was a convention that needed to be followed for the tests to have any meaning at all."

## API and SPI for Running and Reporting Tests

The API should support:
- Starting all tests in a given project / folder / class
  - I think allowing third parties to provide test discovery strategies could be an interesting solution to this - kcooney
- Starting a subset of tests given some filtering criteria
- Watching the progress of running tests
- Collecting the result of tests run with all necessary details (eg Stack trace, source position)
- Navigation from test result to source (which might or might not be Java code)
- Controlling test execution from a different process or JVM
- Stopping test execution midway
- The registration of more than one SPI (test execution engine)

The API might support:
- Running tests in parallel (where possible)
  - This sounds more important that some things on the "must support" list - kcooney
- Choose test order so that the latest changes will be tested first (like in JUnit max)
- Run test continuously (triggered by changes in production code or test code)
- Connect test run data with other data like coverage information
- New tests being dynamically added during the test run (data providers, allowing tests to "queue up" new tests etc) - kcooney

## Extending and Modifying  JUnit's standard behaviour

There are diverse aspects that could be extended or changed from JUnit's core behaviour:
- Wrapping single tests or groups of test with some set-up and/or tear-down, like the ExternalResource rule of JUnit 4
- Have a different way of collecting tests (like in ClasspathSuite)
- Parse a different file format to specify tests (eg. Fit tests, cucumber tests)
- Providing extension points that enable behavior that currently requires a runner - kcooney
  - parametrization
  - ordering/sorting
  - dependency injection
    - possibly support this simply with extension points that allow the extension to create the test class or do post-creational updates of the test class
  - rule-like objects that act on the class level and the method level
- life cycle events (ex: allowing an extension to have a long-lived service that stops when it is notified that the test run is ending)
- better support for integration tests - kcooney
  - possibly can be done by third parties if we added support for dependency injection and class/test-run life cycle events

## Use of Latest Java Langugage Features

- Use Lambdas to specify code that should fail with exceptions
- Use Lambdas to specify hierachies of tests 
- Use Lambdas to allow test creation on the fly
- Use Lambdas to allow the creation of expensive test reports only in case of a test failure
- Use interface default methods for ...
- Use inherited attributes for ...

## Diverse 

- Provide backwards compatibility to JUnit 4 or have a reasonable migration path?
  - Change base package to 4allow separation between JUnit <= 4 from 5?
- What JDK versions should be supported?
  - Max version for Android?
  - Could the Runner API require higher version than JUnit core?
    - *I am confused by this... wouldn't the core API need to call into the runner API?*
- Should we consider Jigsaw for modularization?
  - Jigsaw seems to be designed for the JDK itself, not third-party Libraries.
- Minimum things to keep from JUnit 4 (maybe only as alternatives to new approaches)
  - @Test
  - @Theory
  - Assert.nameYourFavouriteAssertionMethod