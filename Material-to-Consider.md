Let's add existing stuff (like JUnit 4 extensions) that might be valuable input for JUnit Lambda...

## External Material
- [Quo Vadis JUnit](https://github.com/junit-team/junit/wiki/Quo-Vadis-JUnit)
  - Started by an open-space session during XP-Days Germany in October 2014
- [LambdaSpec](https://github.com/ktoso/lambda-spec): RSpec like testing with Java lambdas.
  - [Article on the topic](http://www.blog.project13.pl/index.php/coding/1830/proof-of-concept-lambdaspec-how-testing-will-look-with-java8/)
- [Jumi](http://jumi.fi/): Parallel test execution by default. Backwards compatible to JUnit.
- [Hierarchical Context Runner](https://github.com/bechte/junit-hierarchicalcontextrunner): Runner for JUnit by Stefan Bechtold.
  - [Hierarchical testing with @Context](https://github.com/bechte/JUT/blob/master/src/test/java/de/bechte/jut/core/TestResultTest.java): Also from Stefan.
- [Exception testing with Lambdas - 1](http://www.codeaffine.com/2014/07/28/clean-junit-throwable-tests-with-java-8-lambdas/)
- [Exception testing with Lambdas - 2](http://blog.jooq.org/2014/05/23/java-8-friday-better-exceptions/)
- [Combining matchers, streams and lambdas](http://blog.jooq.org/2014/05/30/java-8-friday-most-internal-dsls-are-outdated/)
- [JUnit Java8 Runner](https://github.com/motlin/JUnit-Java-8-Runner): Allowing test methods in interfaces.
- [JUnit Quickcheck](https://github.com/pholser/junit-quickcheck): A quickcheck reimplementation in Java building on JUnit theories
- [Better Category Support](https://groups.yahoo.com/neo/groups/junit/conversations/topics/24177): Category support in JUnit 4.x lags behind NUnit. Specifically the need to use @SuiteClasses() puts categories back in the world of JUnit 3 where we had to predefine the suite before run time. - Mark Levison @mlevison
- Parameterization
  - [junit-dataprovider](https://github.com/TNG/junit-dataprovider)
  - [junitparams](https://github.com/Pragmatists/junitparams)
  - [lambda-parameterized](https://github.com/buchner/lambda-parameterized): Proof of concept for type safe parameterized JUnit 4 tests with the help of  lambda expressions.
  - [Parameterized Tests based on JUnit Rules](http://blog.schauderhaft.de/2012/12/16/writing-parameterized-tests-with-junit-rules/) The reason why I think this is interesting, because it proves that you don't need any special test discovery mechanism to support parameterized tests. No annotations, no special add on, just a rule.
- A little repository where I play around with my ideas, how JUnit Lambda might look like: https://github.com/schauder/junit-lambda-spike
- _[Tumbler-Glass](https://tumbler-glass.googlecode.com/hg/apidocs/tumbler/Tumbler.html), a metadata injection and reporting tool_ - mlschechter
- [Some Java8 experiments](https://github.com/bechte/JUT)
- [Lambda-Behave](https://github.com/RichardWarburton/lambda-behave): A test framework for Java 8 based on lambdas. 
- [lambspec](https://github.com/pholser/lambspec), an RSpec-like assertion library for Java >= 8.


## Early proposals from JUnit team

###Proposal 1 : Using initialization blocks and lambdas to define tests

- [Examples](https://github.com/junit-team/junit-lambda/tree/proposals/src/test/java/org/junit/lambda/proposal01)
 
###Proposal 2 : Using different kinds of decorators, categories and other ideas

- [Examples](https://github.com/junit-team/junit-lambda/tree/proposals/src/test/java/org/junit/lambda/proposal02/examples)