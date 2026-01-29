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


