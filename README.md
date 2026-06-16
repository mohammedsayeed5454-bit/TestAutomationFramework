# Test Automation Framework

A Java-based UI test automation framework for Selenium WebDriver projects. It is built with Maven, TestNG, the Page Object Model, and Allure reporting.

## What This Framework Covers

This project provides automated UI coverage for the following applications:

- [The Internet](https://the-internet.herokuapp.com)
- [Automation Exercise](https://automationexercise.com)

The framework is designed to support reusable and maintainable test automation. It includes browser setup, page objects, TestNG listeners, validation helpers, screenshots, screen recording, logging, data readers for JSON and properties files, and Allure report generation.

## Technology Stack

- Java 17
- Maven
- Selenium WebDriver
- TestNG
- Allure TestNG
- Log4j2
- Rest Assured
- JSONPath / json-simple

## Project Layout

```text
src/main/java/driver                  Browser driver factory and options
src/main/java/pages                   Page objects and page components
src/main/java/utils                   Framework utilities and helpers
src/main/java/customlisteners         TestNG execution listeners
src/main/resources                    Framework configuration files
src/test/java                         Test suites
src/test/resources/test-data          Test data files
Flows                                 Framework flow diagrams
```

## Configuration

The main browser and execution settings are managed in:

```text
src/main/resources/webApp.properties
```

Supported browser options:

```properties
browserType=chrome
browserType=edge
```

Supported execution modes:

```properties
executionType=local
executionType=localHeadless
executionType=remote
```

Additional framework behavior is controlled through the property files inside `src/main/resources`. These files include settings for waits, reporting, video recording, environment data, and logging.

## Requirements

Before running the tests, make sure the following tools are available:

- Java 17 or later
- Maven
- Chrome or Edge browser
- Allure command line, if you want to generate or open Allure reports locally

## Running Tests

Run the full TestNG suite:

```bash
mvn clean test
```

Run a specific test class:

```bash
mvn -Dtest=LoginTests test
```

## Reports And Generated Output

After execution, generated files are created in:

```text
test-outputs/
allure-results/
allure-report/
```

These directories are ignored by git because they are generated during test execution.

## Implementation Notes

- `DriverFactory` uses `ThreadLocal<WebDriver>` to keep browser sessions isolated.
- `TestNGListeners` manages execution setup, screenshots, logs, recordings, and Allure report generation.
- Page objects are organized by application under `pages/internet` and `pages/com/automationexercices`.
