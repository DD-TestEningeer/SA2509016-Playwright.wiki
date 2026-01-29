Welcome to the SA2509016-Playwright wiki!

<html>
<body>
<!--StartFragment--><html><head></head><body><hr><h2>1. Introduction to QA Automation</h2><p>Software testing is the process of checking whether an application works as expected.<br>Traditionally, testing was done manually, but manual testing becomes difficult when applications grow large and releases happen frequently.</p><h3>What is QA Automation?</h3><p>QA Automation is the process of using <strong>automation tools and scripts</strong> to execute test cases automatically instead of performing them manually every time.</p><p>Automation testing is mainly used for:</p><ul><li><p>Regression testing</p></li><li><p>Smoke testing</p></li><li><p>Repetitive test scenarios</p></li><li><p>Stable application features</p></li></ul><hr><h2>2. Why Automation Testing is Required</h2><p>Manual testing has several limitations:</p><ul><li><p>Repetitive tasks are time-consuming</p></li><li><p>High chances of human error</p></li><li><p>Not suitable for frequent releases</p></li><li><p>Difficult to execute large test suites repeatedly</p></li></ul><h3>Advantages of Automation Testing</h3><ul><li><p>Faster execution</p></li><li><p>Accurate and consistent results</p></li><li><p>Saves time and effort</p></li><li><p>Reusable test scripts</p></li><li><p>Supports CI/CD pipelines</p></li></ul><hr><h2>3. Manual Testing vs Automation Testing</h2>
Manual Testing | Automation Testing
-- | --
Executed by humans | Executed by scripts
Slow | Fast
Error-prone | Reliable
Not reusable | Reusable
Best for exploratory testing | Best for regression testing

<hr><h2>7. Playwright Prerequisites</h2><p>Before using Playwright, the following are required:</p><ul><li><p>Node.js installed on the system</p></li><li><p>Code editor (VS Code recommended)</p></li><li><p>Basic understanding of JavaScript (helpful but not mandatory)</p></li></ul><hr><h2>8. Installing Playwright</h2><p>Playwright installation is simple and requires a single command.</p><pre><code class="language-bash">npm init playwright@latest
</code></pre><h3>What This Command Does</h3><ul><li><p>Creates a Playwright project</p></li><li><p>Installs Playwright dependencies</p></li><li><p>Downloads required browsers</p></li><li><p>Creates sample test files</p></li><li><p>Adds configuration files</p></li></ul><p>During installation, choose:</p><ul><li><p>JavaScript</p></li><li><p>Default folder structure</p></li><li><p>Browser installation (Yes)</p></li></ul><hr><h2>9. Playwright Project Structure</h2><p>After installation, the project structure looks like this:</p><pre><code>project/
│
├── tests/
│   └── example.spec.js
├── playwright.config.js
├── package.json
└── test-results/
</code></pre><h3>Folder Explanation</h3><ul><li><p><strong>tests/</strong><br>Contains all Playwright test scripts</p></li><li><p><strong>playwright.config.js</strong><br>Configuration file for browser settings, timeouts, and reports</p></li><li><p><strong>package.json</strong><br>Contains project dependencies and scripts</p></li><li><p><strong>test-results/</strong><br>Stores execution results, reports, screenshots, and videos</p></li></ul><hr><h2>10. Playwright Architecture</h2><p>Playwright follows a <strong>simple and modern architecture</strong>.</p><h3>Architecture Flow</h3><pre><code>Browser → Browser Context → Page
</code></pre><h3>Component Explanation</h3><p><strong>Browser</strong></p><ul><li><p>Represents the actual browser (Chrome, Firefox, Safari)</p></li></ul><p><strong>Browser Context</strong></p><ul><li><p>Isolated browser session</p></li><li><p>Similar to an incognito window</p></li><li><p>Each test runs in a fresh context</p></li></ul><p><strong>Page</strong></p><ul><li><p>Represents a browser tab</p></li><li><p>All user actions and validations happen on the page</p></li></ul><h3>Benefits of This Architecture</h3><ul><li><p>Test isolation</p></li><li><p>Faster execution</p></li><li><p>Reduced flakiness</p></li><li><p>Parallel test execution</p></li></ul><hr><h2>11. First Test in Playwright</h2><p>Playwright provides a built-in test runner to write and execute tests easily.</p><h3>Sample Test</h3><pre><code class="language-javascript">import { test, expect } from '@playwright/test';

test('Open Google Home Page', async ({ page }) =&gt; {
  await page.goto('https://www.google.com');
  await expect(page).toHaveTitle(/Google/);
});
</code></pre><hr><h2>12. Understanding the Test Code</h2><pre><code class="language-javascript">import { test, expect } from '@playwright/test';
</code></pre><ul><li><p><code inline="">test</code> is used to define a test case</p></li><li><p><code inline="">expect</code> is used for assertions</p></li></ul><pre><code class="language-javascript">test('Open Google Home Page', async ({ page }) =&gt; {
</code></pre><ul><li><p>Test name describes the test purpose</p></li><li><p><code inline="">async</code> allows asynchronous execution</p></li><li><p><code inline="">page</code> represents a browser tab</p></li></ul><pre><code class="language-javascript">await page.goto('https://www.google.com');
</code></pre><ul><li><p>Opens the given URL in the browser</p></li></ul><pre><code class="language-javascript">await expect(page).toHaveTitle(/Google/);
</code></pre><ul><li><p>Verifies that the page title contains “Google”</p></li></ul><hr><h2>13. Executing the Test</h2><p>To run the test, use the following command:</p><pre><code class="language-bash">npx playwright test
</code></pre><h3>What Happens During Execution</h3><ul><li><p>Playwright launches the browser</p></li><li><p>Executes the test steps</p></li><li><p>Validates expected results</p></li><li><p>Displays pass/fail status</p></li><li><p>Stores results in the test-results folder</p></li></ul><hr>
</body>
</html>
