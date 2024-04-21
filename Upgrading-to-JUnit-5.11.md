_This page provides guidance on upgrading to JUnit 5.11._

Field and method search algorithms now adhere to standard Java semantics regarding whether a given field or method is visible or overridden according to the rules of the Java language. See [#3553](https://github.com/junit-team/junit5/issues/3553) for details.

This addresses several bugs and results in the following changes in behavior.

* Fields no longer hide fields from super types.
  * This applies to non-static as well as static fields (`@TempDir`, `@RegisterExtension`, etc.).
* Methods no longer hide methods from super types unless a given method literally _overrides_ the other method.
  * This applies to non-static as well as static methods (`@BeforeAll`, `@BeforeEach`, `@Test`, etc.).
* Extensions and `TestEngine`s may have to revise their search algorithms for fields and methods.
  * See case study in [#3774](https://github.com/junit-team/junit5/issues/3774) for an example.

Although the JUnit team recommends the use of the standard search semantics, developers may optionally revert to the legacy semantics via the `junit.platform.reflection.search.useLegacySemantics` JVM system property.

See the new [Field and Method Search Semantics](https://junit.org/junit5/docs/snapshot/user-guide/index.html#extensions-supported-utilities-search-semantics) section of the User Guide for details.
