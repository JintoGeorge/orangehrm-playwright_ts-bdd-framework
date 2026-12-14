# orangehrm-playwright_ts-bdd-framework 

A Playwright UI automation framework for testing the [OrangeHRM demo application](https://opensource-demo.orangehrmlive.com/). The project uses TypeScript and the Page Object Model (POM) pattern, with test steps structured similarly to BDD scenarios.

This is an End-to End Enterprise UI automation framework

## Features

- Playwright Test with TypeScript
- Page Object Model for reusable application interactions
- Login automation
- PIM employee creation and search
- Employee contact-details updates
- Faker.js for generating random employee data
- Excel test-data support using `xlsx`
- Environment-specific QA and development URLs
- HTML reports, screenshots, videos, and retry traces
- Chromium, Firefox, and WebKit test projects

## Technology Stack

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| TypeScript | Test and framework language |
| Playwright Test | Browser automation and test runner |
| dotenv | Environment-variable configuration |
| Faker.js | Random test-data generation |
| xlsx | Reading Excel test-data files |

## Project Structure

```text
orangehrm-playwright_ts-bdd-framework/
├── src/
│   ├── pages/
│   │   ├── base-page/
│   │   │   └── BasePage.ts
│   │   ├── login-page/
│   │   │   └── LoginPage.ts
│   │   └── PIM/
│   │       ├── AddEmployee.ts
│   │       ├── EmployeeContacts.ts
│   │       └── EmployeeSearch.ts
│   ├── test-data/
│   │   └── qa/
│   │       ├── ExcelTestData.xlsx
│   │       └── images/
│   └── utils/
│       ├── ExcelHelper.ts
│       └── TestDataGenerator.ts
├── tests/
│   ├── login-module/
│   │   ├── login.spec.ts
│   │   └── loginTestStep.spec.ts
│   ├── PIM/
│   │   ├── addemployee.spec.ts
│   │   ├── employeeSearch.spec.ts
│   │   └── employeecontactdetails.spec.ts
│   └── example.spec.ts
├── .env
├── .gitignore
├── package-lock.json
├── package.json
├── playwright.config.ts
└── README.md
```

### Important Files

- `playwright.config.ts` - Configures test discovery, browsers, parallel execution, retries, screenshots, videos, and traces.
- `src/pages/base-page/BasePage.ts` - Contains shared browser actions such as click, fill, wait, select, hover, and verification.
- `src/pages/login-page/LoginPage.ts` - Handles OrangeHRM login actions and environment-based URLs.
- `src/pages/PIM/` - Contains page objects for PIM employee operations.
- `src/utils/ExcelHelper.ts` - Reads worksheet records from an Excel file.
- `src/utils/TestDataGenerator.ts` - Generates random employee names and usernames.
- `tests/` - Contains Playwright test specifications.

## Prerequisites

Install the following before running the project:

- [Node.js](https://nodejs.org/) version 18 or later
- npm
- Internet access to the OrangeHRM demo site

## Installation

1. Clone or download the repository.

2. Open a terminal in the project folder.

3. Install dependencies:

```bash
npm install
```

4. Install the Playwright browsers:

```bash
npx playwright install
```

## Environment Configuration

Create or update the `.env` file in the project root:

```env
TEST_EXECUTION_ENVIRONMENT=qa

BASE_URL_QA=https://opensource-demo.orangehrmlive.com/web/index.php/auth/login
BASE_URL_DEV=https://opensource-demo-dev.orangehrmlive.com/web/index.php/auth/login

LOGIN_USERNAME=Admin
PASSWORD=admin123
```

The `TEST_EXECUTION_ENVIRONMENT` value selects the application URL:

- `qa` - Uses `BASE_URL_QA`
- `dev` - Uses `BASE_URL_DEV`

> Do not commit real application credentials. The example values above are for the public OrangeHRM demo.

## Running Tests

Run the complete test suite:

```bash
npx playwright test
```

Run tests for a specific folder:

```bash
npx playwright test tests/login-module
npx playwright test tests/PIM
```

Run one test file:

```bash
npx playwright test tests/login-module/login.spec.ts
```

Run one browser project:

```bash
npx playwright test --project=chromium
npx playwright test --project=firefox
npx playwright test --project=webkit
```

Run tests in headed mode:

```bash
npx playwright test --headed
```

Run tests with a single worker:

```bash
npx playwright test --workers=1
```

## Test Reports

After execution, open the HTML report with:

```bash
npx playwright show-report
```

Generated output is stored in:

- `playwright-report/` - HTML test report
- `test-results/` - Failed-test data and Playwright snapshots

Playwright traces are configured to run on the first retry. Screenshots and videos are enabled for test execution in `playwright.config.ts`.

## Writing Tests

Tests use a Page Object to keep selectors separate from test logic:

```typescript
import { test } from '@playwright/test';
import { LoginPage } from '../../src/pages/login-page/LoginPage';

test('POM login test', async ({ page }) => {
  const loginPage = new LoginPage(page);

  await loginPage.navigateToLoginPage();
  await loginPage.enterUsername();
  await loginPage.enterPassword();
  await loginPage.clickLogin();
  await loginPage.validatePageTitle('OrangeHRM');
});
```

Tests can organize actions with `test.step()`:

```typescript
await test.step('Navigate to the login page', async () => {
  await loginPage.navigateToLoginPage();
});
```

## Test Data

### Faker Data

`TestDataGenerator.generateEmployeeData()` creates a first name, last name, username, and fixed password:

```typescript
const employeeData = TestDataGenerator.generateEmployeeData();
```

### Excel Data

`ExcelHelper` reads a named worksheet and maps each row to a TypeScript interface:

```typescript
const excelHelper = new ExcelHelper(
  'src/test-data/qa/ExcelTestData.xlsx'
);

const employeeIds = excelHelper.getSheetData<EmployeeSearchData>(
  'EmpSearch'
);
```

The first row of each worksheet is treated as the header row.

## Framework Configuration

The Playwright configuration currently provides:

- `testDir: './tests'`
- Fully parallel test execution
- CI retries and one CI worker
- HTML reporting
- Screenshots enabled
- Videos enabled
- Chromium, Firefox, and WebKit projects
- Trace collection on the first retry

## Troubleshooting

### Browsers Are Not Installed

```bash
npx playwright install
```

### Environment Values Are Not Loading

Verify that:

- `.env` is in the project root.
- No extra spaces surround the `=` character.
- `TEST_EXECUTION_ENVIRONMENT` is set to `qa` or `dev`.
- The terminal is launched from the project root.

### Browser Page Is Not Loading

Confirm that the selected URL is reachable and that the public OrangeHRM demo is currently available.

### Employee Search or PIM Tests Fail

The OrangeHRM demo environment may contain session, timing, or data-reset changes. Re-run the test, inspect screenshots or videos, and verify that demo data still exists.
