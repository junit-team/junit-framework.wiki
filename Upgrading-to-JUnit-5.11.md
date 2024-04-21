_This page provides guidance on upgrading to JUnit 5.11._

Field and method search algorithms now adhere to standard Java semantics regarding whether a given field or method is visible or overridden according to the rules of the Java language. See the new [Field and Method Search Semantics](https://junit.org/junit5/docs/snapshot/user-guide/index.html#extensions-supported-utilities-search-semantics) section of the User Guide for details.

This results in the following change in behavior.

* Fields no longer hide fields from super types.
  * This applies to non-static as well as static fields (`@TempDir`, `@RegisterExtension`, etc.).
* Methods no longer hide methods from super types unless a given method literally _overrides_ the other method.
  * This applies to non-static as well as static methods (`@BeforeAll`, `@BeforeEach`, `@Test`, etc.).
* Extensions may have to revise their search algorithms for fields and methods.
  * See case study in https://github.com/junit-team/junit5/issues/3774) for an example.

