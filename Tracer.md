# Tracer - plotting test run to disk

Goal: use existing tools and systems to persist the result of a test run for later consumption.

## "Use the file system, Luke"

A (JUnit Platform) test run can be rendered as a tree on the console.

```
.
+-- JUnit Jupiter [OK]
| +-- SharedResourcesDemo [OK]
| | +-- canSetCustomPropertyToBanana() [OK]
| | +-- customPropertyIsNotSetByDefault() [OK]
| | '-- canSetCustomPropertyToApple() [OK]
| +-- DynamicTestsDemo [OK]
| | +-- dynamicTestsWithContainers() [OK]
...
|
'-- JUnit Vintage [OK]
  '-- JUnit4Tests [OK]
    '-- standardJUnit4Test [OK]
```

The idea is to map this rendering onto the default file system.

```
Z:\JUNIT-TRACER-8522361051863520261
│   test.plan.execution.begin.txt
│   test.plan.execution.end.txt
│
├───[engine~junit-jupiter]
│   │   test.execution.begin.txt
│   │   test.execution.end.txt
│   │   test.status.SUCCESSFUL.txt
│   │
│   ├───[class~example.AssertionsDemo]
│   │   │   test.execution.begin.txt
│   │   │   test.execution.end.txt
│   │   │   test.status.SUCCESSFUL.txt
│   │   │
│   │   ├───[method~dependentAssertions()]
│   │   │       test.execution.begin.txt
│   │   │       test.execution.end.txt
│   │   │       test.status.SUCCESSFUL.txt
...
│
└───[engine~junit-vintage]
    │   test.execution.begin.txt
    │   test.execution.end.txt
    │   test.status.SUCCESSFUL.txt
    │
    └───[runner~example.JUnit4Tests]
        │   test.execution.begin.txt
        │   test.execution.end.txt
        │   test.status.SUCCESSFUL.txt
        │
        └───[test~standardJUnit4Test(example.JUnit4Tests)]
                test.execution.begin.txt
                test.execution.end.txt
                test.status.SUCCESSFUL.txt
```

## Misc

* default or in-memory file system
* os services may watch the fs natively (streaming)
* or on Java-side: nio `FileSystem` and `WatchService`
* store arbitrary files (via `TestReporter.publishFile(String filename, byte[] bytes)`)
* easy way to archive the run via "zipping the root"