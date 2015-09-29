Let's collect suggestions for the upcoming JUnit Lambda here...

## Core principals

See the [Core Principals](Core-Principles) wiki.

[API for Running and Reporting Tests](API-for-Running-and-Reporting-Tests)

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
- Support Assert.xyz methods in asynchronous flows / threads. - hoegertn

## Use of Latest Java Language Features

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

