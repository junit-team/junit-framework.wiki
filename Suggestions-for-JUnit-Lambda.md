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

## Contexts as an abstraction over Class/Testbased setup and teardown

See [Contexts as an abstraction over Class/Testbased setup and teardown](Contexts as an abstraction over Class/Testbased setup and teardown)
 
## Diverse 

- Provide backwards compatibility to JUnit 4 or have a reasonable migration path?
  - Change base package to 4allow separation between JUnit <= 4 from 5?
- What JDK versions should be supported?
  - Max version for Android?
    - _I strongly feel that the core JUnit library would work on Android. If we need to use language features not supported by Android (lambdas, default methods etc) we should do that in an extension library. We could use APIs not supported by Android by checking the SDK version._ - kcooney
  - Could the Runner API require higher version than JUnit core?
    - _I am confused by this... wouldn't the core API need to call into the runner API? - kcooney_

- Should we consider Jigsaw for modularization?
  - _Jigsaw seems to be designed for the JDK itself, not third-party Libraries. - kcooney_
    - _Not quite. According to a talk by Brian Goetz at JAX this year, Jigsaw will bring a new modularization system for Java applications in general - maybe this helps [kmpukall]_
    - _Either way, thus requiring Jigsaw in the core code would mean JUnit wouldn't work on Android - kcooney_
- Minimum things to keep from JUnit 4 (maybe only as alternatives to new approaches)
  - @Test
  - @Theory
  - Assert.nameYourFavouriteAssertionMethod
- As author of [Degraph](http://schauder.github.io/degraph/) I think a cycle free design on package level is really helpful to create a clean structure. and of course I'd be glad to help creating that and verifying it using Degraph. - *@schauder*
- Question: Should JUnit include its own assertions, delegegate to a different library or no assertions at all? *@schauder*
  - discussion on this page: [Assertion API](Assertion-API)
- Replace Categories that have to be classes with tags and/or key-value pairs *@schauder*


## Design Ideas

- [Components Design Sketch](Components-Design-Sketch)
- [Possible Layers](Possible-Layers)