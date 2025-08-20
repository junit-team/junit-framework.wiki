_This page provides guidance on upgrading from JUnit 5.x to 6.0._

This is currently a work in progress.

## Overview

Migrating from JUnit 5.x.y to 6.0.0 should not be as involved as migrating from 4.x to 5.x.
Only APIs that have been deprecated for more than X have been deleted.
All other APIs continue to be supported, making version 6.0.0 a drop-in replacement in most cases.

## Baseline Changes

JUnit 6.0.0 increases the following baselines:

- Java 17 (was 8)
- Kotlin 2.2 (was 1.6)

Therefore, if your project uses earlier versions of Java and/or Kotlin, you should first switch to Java 17 or later and/or Kotlin 2.2 or later.