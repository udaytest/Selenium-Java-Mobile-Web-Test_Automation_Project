# Selenium Java Web Automation Project

Automated web testing project for the Medicare application using Selenium WebDriver, Java, Maven, and TestNG.

## Project Overview

The project follows the Page Object Model (POM) pattern. Test classes interact with reusable page classes instead of embedding Selenium locators throughout the test methods.

### Test Coverage

- Home page and category navigation
- About and contact pages
- Product viewing, filtering, and category checks
- New user signup
- Existing user login
- Shopping cart and checkout flow
- Order confirmation
- Admin category and product management

## Technology Stack

| Technology | Purpose |
|---|---|
| Java 8 | Programming language |
| Selenium WebDriver 3.141.59 | Browser automation |
| TestNG 6.14.3 | Test execution and reporting |
| Apache Maven | Dependency management and build |
| Apache POI 4.1.2 | Excel-based test data |
| Google Chrome | Browser under test |
| ChromeDriver | Chrome/Selenium integration |
| PageFactory | Page Object element initialization |

## Project Structure

```text
.
|-- pom.xml                         Maven configuration
|-- testng.xml                      Alternative TestNG suite
|-- testwebng.xml                   Maven Surefire suite
|-- Utilities/
|   `-- chromedriver.exe            ChromeDriver executable
|-- src/test/java/med/
|   |-- webpages/                   Page Object classes
|   |-- webtest/                    TestNG test classes
|   |-- webtestdata/                TestNG data providers
|   |-- webutil/                    Excel and file utilities
|   `-- webproperties/              URLs and shared configuration
`-- src/test/resources/
    |-- MedicareTestData/           Excel test data
    `-- MedicareTestImages/         Product image fixtures
```

## Test Flow

```text
Maven/Surefire
      |
      v
testwebng.xml
      |
      v
TestNG Test Classes
      |
      +--> Before setup: create ChromeDriver and initialize page objects
      |
      +--> Data providers: load test values from Excel workbooks
      |
      +--> Page Object methods: interact with the Medicare application
      |
      +--> After setup: log out and close the browser
      |
      v
TestNG reports
```

The main regression suite is defined in `testwebng.xml` and runs:

1. Home page tests
2. About page tests
3. Contact page tests
4. Product view tests
5. Signup tests
6. Login tests
7. User and cart tests
8. Checkout tests
9. Admin tests

Test methods use `@BeforeMethod`, `@BeforeClass`, `@AfterMethod`, and `@AfterClass` hooks to set up the browser, initialize page objects, and clean up sessions.

## Prerequisites

Install the following before running the tests:

- JDK 8
- Apache Maven
- Google Chrome
- A running Medicare application
- ChromeDriver compatible with the installed Chrome version

The application URL is configured as:

```text
http://localhost:8087/medicare/
```

The ChromeDriver path is currently configured for Windows in `MedicarePropertyConfig`:

```text
Utilities\chromedriver.exe
```

For Linux or macOS, update `CHROMEDRIVERURI` in `MedicarePropertyConfig.java` or place the compatible executable in the project and update the value accordingly.

## Setup and Execution

1. Start the Medicare application on `localhost:8087`.

2. Open a terminal in the project root.

3. Run the complete Maven regression suite:

   ```bash
   mvn test
   ```

4. Run a specific TestNG suite:

   ```bash
   mvn test -Dsurefire.suiteXmlFiles=testng.xml
   ```

   or:

   ```bash
   mvn test -Dsurefire.suiteXmlFiles=testwebng.xml
   ```

## Reports

After execution, Maven and TestNG reports are available in:

- `target/surefire-reports/`
- `test-output/`

Open `test-output/index.html` in a browser to view the detailed TestNG report.

## Test Data

Excel files under `src/test/resources/MedicareTestData/` provide data for:

- Login and signup
- Home page categories
- Product views
- User account and cart actions
- Checkout
- Admin categories and products
- About and contact pages

`MedicareExcelUtil` reads values from these workbooks, while each `med.webtestdata.*` class supplies data to test methods through TestNG `@DataProvider` annotations.
