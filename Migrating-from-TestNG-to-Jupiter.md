# Migrating from TestNG to Jupiter

- BeforeClass/AfterClass changed to static BeforeAll/AfterAll methods
- Tests using data providers are changed to parameterized tests
- The order of the parameters to assertEquals are swapped so that the expected result is the first parameter
- Usages of expectThrows are changed to assertThrows
- Tests that threw SkipException are changed to the Assumptions API

## Sample Migrations

- https://github.com/openjdk/jdk/pull/12426 - 8301767: Convert virtual thread tests to JUnit