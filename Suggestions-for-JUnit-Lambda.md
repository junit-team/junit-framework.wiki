Let's collect suggestions for the upcoming JUnit Lambda here...

## Core principals

See the [Core Principals](Core-Principles) wiki.

## API / SPI for Running and Reporting Test Execution and Results

See [API for Running and Reporting Tests](API-for-Running-and-Reporting-Tests).

## Extending and Modifying  JUnit's standard behaviour

See [Extending-JUnit's-Standard-Behaviour](Extending-JUnit's-Standard-Behaviour).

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
- As author of [Degraph](http://schauder.github.io/degraph/) I think a cycle free design on package level is really helpful to create a clean structure. and of course I'd be glad to help creating that and verifying it using Degraph. - *@schauder*
- Question: Should JUnit include its own assertions, delegegate to a different library or now assertions at all?

## Components Design Sketch

- I vote for making this a new page. More generally, I think we should focus this wiki on high-level ideas and requirements, not on specific design proposals. Hopefully the team members will take advantage of the time together some prototyping (preferably using pair programming) and the design will come from there. - kcooney

From the requirements I try to come up with a rough class/component structure that might enable the requested features.

### TestSourceFinder

A TestSourceFinder finds TestSources. When JUnit gets invoked it can either use it's default implementations or get additional implementations provided. This would allow for completely different creation of tests, like tests based on story files, webpages and what not.

### DefaultTestSource

JUnit might/should provide default implementation (DefaultTestSource) that finds all TestSources in one or more directories, the current classpath or a filtered part of the classpath possibly filtered by some ANT-like expression (where '*' stands for anything but a '.' and '**' stands for anything). 

### TestSource

A TestSource upon invocation will register tests for executions. I'd expect the following implementations to be provided by JUnit:

* JUnit3TestSource which essentially wraps TestCase implementations. If the decision is not to support JUnit 3 this will not come into existence

* JUnit4TestSource wraps classes with @Test or @RunWith annotations

* JUnit5TestSource registers test by instantiating the new test classes, when the approach of test registration in initializer is used.

In order to allow execution of single tests, a test source should 

1. register itself, or a specification of itself together with the test

2. register the TestSourceFinder from which it was created

This is to allow IDEs and similar tools to reexecute tests or test sets efficiently even when they don't explicitly know from where these tests are coming.

Additionally the TestSource should be able to register tags and/or key-value pairs with each test, probably the information above should just be a special case of such tags or key-value pairs.

### Rules

Rules similar to what we have in JUnit4 should be applicable based on tags/key-value pairs and allow for execution of code before, after and instantiation of a test or a test set defined by a common tag/key-value pair.

Ideally Rules would be used to implement as much as possible of the core functionality. Especially parallel execution, ordering, setup/teardown and parameterized test should be handled by rules. This ensures that Rules are flexible enough to support a wide range of use cases.

- that's a lot of functionality for one concept. Some of these are vastly different responsibilities than are provided by `@Rule` and `@ClassRule `. What's the benefit to having this be one thing vs. 2 or 3? - kcooney

In order to handle arbitrary tags, it must be possible to register Rules independent from TestSources. 

### TestListener

A TestListener can get registered similar to Rules, but does not change the execution of tests. It just gets informed about events like:

* TestSourceFinder applied
* TestSource found
* Test registered
* Rule invoked
* Test invoked
* Test ignored
* Test succeeded/failed

