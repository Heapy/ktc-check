# Changelog

## 1.1.3

- Exercise JVM platform selection and passing and failing JUnit reports with Kotlin Toolchain 0.15.0.

## 1.1.2

- Update the bundled JUnit report parser, fast-xml-parser, to 5.12.1 and actions/upload-artifact to 7.0.2.
- Verify the action against the Kotlin Toolchain 0.14.1 JVM fixture.

## 1.1.1

- Add `command-timeout-minutes` to configure the timeout for each CLI command,
  including separate build and test invocations. The default remains 20 minutes.

## 1.1.0

- Add a `platforms` input for host-specific builds and tests, preserving module and
  check selection and running plugin checks without repeating built-in tests.
- Document all Kotlin Toolchain 0.13.0 target names and runner limitations.

## 1.0.0

Initial release under Apache-2.0.
