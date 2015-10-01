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
    
    > I am confused by this... wouldn't the core API need to call into the runner API?

- Should we consider Jigsaw for modularization?
  - Jigsaw seems to be designed for the JDK itself, not third-party Libraries.
    - _Not quite. According to a talk by Brian Goetz at JAX this year, Jigsaw will bring a new modularization system for Java applications in general - maybe this helps [kmpukall]_
- Minimum things to keep from JUnit 4 (maybe only as alternatives to new approaches)
  - @Test
  - @Theory
  - Assert.nameYourFavouriteAssertionMethod
- As author of [Degraph](http://schauder.github.io/degraph/) I think a cycle free design on package level is really helpful to create a clean structure. and of course I'd be glad to help creating that and verifying it using Degraph. - *@schauder*
- Question: Should JUnit include its own assertions, delegegate to a different library or no assertions at all? *@schauder*
- Replace Categories that have to be classes with tags and/or key-value pairs *@schauder*

## Reporting / Listener API

There should be a separate API for informing interested parties (IDEs, CI-Server, Console ...) about what is going on inside JUnit

* start/end of JUnit
* start/end of setup/teardown of a test
* start/end of a test (including testresult)
* custom info events that can be used by a TestSource / TestEngine to further structure a test. Examples could be something like JBehave which might use
    * info: Scenario
    * info: Given
    * info: When
    * info: Then

## Design Ideas

- [Components Design Sketch](Components-Design-Sketch)
- [Possible Layers](Possible-Layers)