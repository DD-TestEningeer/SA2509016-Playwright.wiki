# Welcome to the SA2509016-Playwright Wiki

---

## 1. Introduction to QA Automation

Software testing is the process of checking whether an application works as expected.  
Traditionally, testing was done manually, but manual testing becomes difficult when applications grow large and releases happen frequently.

### What is QA Automation?

QA Automation is the process of using **automation tools and scripts** to execute test cases automatically instead of performing them manually every time.

Automation testing is mainly used for:
- Regression testing  
- Smoke testing  
- Repetitive test scenarios  
- Stable application features  

---

## 2. Why Automation Testing is Required

Manual testing has several limitations:
- Repetitive tasks are time-consuming  
- High chances of human error  
- Not suitable for frequent releases  
- Difficult to execute large test suites repeatedly  

### Advantages of Automation Testing
- Faster execution  
- Accurate and consistent results  
- Saves time and effort  
- Reusable test scripts  
- Supports CI/CD pipelines  

---

## 3. Manual Testing vs Automation Testing

| Manual Testing | Automation Testing |
|---------------|-------------------|
| Executed by humans | Executed by scripts |
| Slow | Fast |
| Error-prone | Reliable |
| Not reusable | Reusable |
| Best for exploratory testing | Best for regression testing |

---

## 7. Playwright Prerequisites

Before using Playwright, the following are required:
- Node.js installed on the system  
- Code editor (VS Code recommended)  
- Basic understanding of JavaScript (helpful but not mandatory)  

---

## 8. Installing Playwright

Playwright installation is simple and requires a single command:

```bash
npm init playwright@latest
````

### What This Command Does

* Creates a Playwright project
* Installs Playwright dependencies
* Downloads required browsers
* Creates sample test files
* Adds configuration files

During installation, choose:

* JavaScript
* Default folder structure
* Browser installation (Yes)

---

## 9. Playwright Project Structure

After installation, the project structure looks like this:

```
project/
│
├── tests/
│   └── example.spec.js
├── playwright.config.js
├── package.json
└── test-results/
```

### Folder Explanation

* **tests/**
  Contains all Playwright test scripts

* **playwright.config.js**
  Configuration file for browser settings, timeouts, and reports

* **package.json**
  Contains project dependencies and scripts

* **test-results/**
  Stores execution results, reports, screenshots, and videos

---

## 10. Playwright Architecture

Playwright follows a simple and modern architecture.

### Architecture Flow

```
Browser → Browser Context → Page
```

### Component Explanation

**Browser**

* Represents the actual browser (Chrome, Firefox, Safari)

**Browser Context**

* Isolated browser session
* Similar to an incognito window
* Each test runs in a fresh context

**Page**

* Represents a browser tab
* All user actions and validations happen on the page

### Benefits of This Architecture

* Test isolation
* Faster execution
* Reduced flakiness
* Parallel test execution

---

## 11. First Test in Playwright

Playwright provides a built-in test runner to write and execute tests easily.

### Sample Test

```javascript
import { test, expect } from '@playwright/test';

test('Open Google Home Page', async ({ page }) => {
  await page.goto('https://www.google.com');
  await expect(page).toHaveTitle(/Google/);
});
```

---

## 12. Understanding the Test Code

```javascript
import { test, expect } from '@playwright/test';
```

* `test` is used to define a test case
* `expect` is used for assertions

```javascript
test('Open Google Home Page', async ({ page }) => {
```

* Test name describes the test purpose
* `async` allows asynchronous execution
* `page` represents a browser tab

```javascript
await page.goto('https://www.google.com');
```

* Opens the given URL in the browser

```javascript
await expect(page).toHaveTitle(/Google/);
```

* Verifies that the page title contains “Google”

---

## 13. Executing the Test

To run the test, use the following command:

```bash
npx playwright test
```

### What Happens During Execution

* Playwright launches the browser
* Executes the test steps
* Validates expected results
* Displays pass/fail status
* Stores results in the `test-results` folder

---

## 14. Playwright Test Runner Basics

Playwright comes with an in-built test runner that provides structure, reporting, and parallel execution.

### Key Features
- Built-in assertions
- Parallel execution
- Automatic waiting
- HTML reports
- Screenshot and video support

---

## 15. Test File Naming Convention

Playwright identifies test files using:
- `.spec.js`
- `.test.js`

Example:
```

login.spec.js
dashboard.test.js

````

---

## 16. Writing Multiple Test Cases

Multiple test cases can be written in a single file.

```javascript
import { test, expect } from '@playwright/test';

test('Test Case 1', async ({ page }) => {
  await page.goto('https://example.com');
});

test('Test Case 2', async ({ page }) => {
  await page.goto('https://example.com/login');
});
````

---

## 17. Playwright Locators

Locators are used to identify elements on a web page.

### Common Locator Types

* Text
* CSS selector
* XPath
* Role-based
* Test ID

---

## 18. Locator Examples

```javascript
await page.locator('#username').fill('admin');
await page.locator('.login-btn').click();
await page.locator('text=Login').click();
```

---

## 19. Recommended Locator Strategy

Best practices for stable tests:

1. `getByRole`
2. `getByTestId`
3. `getByText`
4. CSS selectors
5. XPath (last option)

Example:

```javascript
await page.getByRole('button', { name: 'Login' }).click();
```

---

## 20. Performing User Actions

Playwright supports all common user actions.

### Common Actions

```javascript
await page.click('#submit');
await page.fill('#email', 'test@example.com');
await page.type('#password', 'password123');
await page.check('#rememberMe');
await page.selectOption('#country', 'India');
```

---

## 21. Handling Keyboard and Mouse Actions

```javascript
await page.keyboard.press('Enter');
await page.mouse.move(100, 200);
await page.mouse.click(100, 200);
```

---

## 22. Assertions in Playwright

Assertions are used to validate expected behavior.

### Common Assertions

```javascript
await expect(page).toHaveURL(/dashboard/);
await expect(page.locator('#logout')).toBeVisible();
await expect(page.locator('.error')).toHaveText('Invalid credentials');
```

---

## 23. Auto-Waiting in Playwright

Playwright automatically waits for:

* Elements to be visible
* Elements to be enabled
* Navigation to complete

This reduces flaky tests and removes the need for explicit waits in most cases.

---

## 24. Handling Waits Explicitly

When required, explicit waits can be used.

```javascript
await page.waitForTimeout(3000);
await page.waitForSelector('#profile');
```

---

## 25. Test Hooks

Hooks are used for setup and cleanup activities.

### Available Hooks

* `beforeAll`
* `beforeEach`
* `afterEach`
* `afterAll`

```javascript
test.beforeEach(async ({ page }) => {
  await page.goto('https://example.com');
});
```

---



