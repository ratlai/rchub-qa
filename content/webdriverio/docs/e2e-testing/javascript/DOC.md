---
name: e2e-testing
description: "WebdriverIO browser and mobile automation test framework - selectors, actions, assertions, network mocking, Page Objects, and cross-browser testing"
metadata:
  languages: "javascript"
  versions: "9.24.0"
  revision: 1
  updated-on: "2026-03-06"
  source: community
  tags: "webdriverio,wdio,testing,browser,automation,e2e,web,mobile,selenium"
---

# WebdriverIO JavaScript/TypeScript E2E Testing Guidelines

## Installation

```bash
npm init wdio@latest ./           # interactive setup wizard
# Or manual:
npm install -D webdriverio @wdio/cli @wdio/local-runner @wdio/mocha-framework @wdio/spec-reporter
```

## Quick Start

```javascript
// test/specs/example.spec.js
describe('Homepage', () => {
  it('should have correct title', async () => {
    await browser.url('https://example.com');
    await expect(browser).toHaveTitle('Example Domain');
  });
});
```

```bash
npx wdio run wdio.conf.js
npx wdio run wdio.conf.js --spec test/specs/login.spec.js   # single file
```

## Configuration (wdio.conf.js)

```javascript
export const config = {
  runner: 'local',
  specs: ['./test/specs/**/*.spec.js'],
  exclude: [],

  maxInstances: 5,
  capabilities: [{
    browserName: 'chrome',
    'goog:chromeOptions': {
      args: ['--headless', '--disable-gpu'],
    },
  }],

  logLevel: 'warn',                    // trace | debug | info | warn | error | silent
  bail: 0,                             // 0 = don't bail, 1+ = stop after N failures
  baseUrl: 'http://localhost:3000',
  waitforTimeout: 10000,
  connectionRetryTimeout: 120000,
  connectionRetryCount: 3,

  framework: 'mocha',                  // mocha | jasmine | cucumber
  mochaOpts: { ui: 'bdd', timeout: 60000 },

  reporters: ['spec'],                 // spec | dot | allure | junit

  // Hooks
  beforeSession: () => {},
  before: () => {},
  beforeTest: () => {},
  afterTest: () => {},
  after: () => {},
  afterSession: () => {},
};
```

## Multi-Browser Configuration

```javascript
capabilities: [
  { browserName: 'chrome' },
  { browserName: 'firefox' },
  {
    browserName: 'chrome',
    'goog:chromeOptions': {
      mobileEmulation: { deviceName: 'iPhone 12 Pro' },
    },
  },
],
```

## Navigation

```javascript
await browser.url('/');
await browser.url('https://example.com');
await browser.url('/dashboard');                    // uses baseUrl

await browser.back();
await browser.forward();
await browser.refresh();

const url = await browser.getUrl();
const title = await browser.getTitle();
```

## Selectors

```javascript
// CSS (default)
const btn = await $('button.submit');
const items = await $$('ul > li');                  // $$ = all matches

// By ID
const el = await $('#email');

// By data attribute
const card = await $('[data-testid="card"]');

// By link text
const link = await $('=Sign In');                   // exact link text
const link = await $('*=Sign');                     // partial link text

// By tag + text (deep selectors)
const heading = await $('h1=Welcome');

// Accessibility selectors
const btn = await $('aria/Submit');                 // by accessible name
const input = await $('aria/Email address');

// XPath
const el = await $('//button[@type="submit"]');

// Chaining
const modal = await $('.modal');
const btn = await modal.$('button.close');
const links = await modal.$$('a');

// Custom strategy with JS
const el = await browser.custom$('myStrategy', 'arg');
```

## Element State Checks

```javascript
const el = await $('button.submit');

await el.isDisplayed();
await el.isExisting();
await el.isEnabled();
await el.isSelected();                              // checkbox/radio
await el.isClickable();
await el.isFocused();
```

## Actions

```javascript
// Click
await $('button.submit').click();
await $('button').doubleClick();
await $('button').click({ button: 'right' });

// Input text
await $('#email').setValue('user@example.com');       // clears first, then types
await $('#email').addValue(' extra');                 // appends
await $('#email').clearValue();

// Keys
await browser.keys('Enter');
await browser.keys(['Shift', 'Tab']);
await browser.keys(['Control', 'a']);

// Select dropdown
const select = await $('select#country');
await select.selectByVisibleText('United States');
await select.selectByAttribute('value', 'US');
await select.selectByIndex(2);

// Checkbox / radio
await $('[type="checkbox"]').click();

// Hover
await $('.menu-trigger').moveTo();

// Drag and drop
await $('#source').dragAndDrop(await $('#target'));
await $('#source').dragAndDrop({ x: 100, y: 200 });

// Scroll
await $('footer').scrollIntoView();
await browser.scroll(0, 500);

// Focus
await $('input').click();                           // also focuses
```

## Waiting

```javascript
// Wait for element
await $('button.submit').waitForDisplayed({ timeout: 5000 });
await $('button.submit').waitForExist({ timeout: 5000 });
await $('button.submit').waitForEnabled({ timeout: 5000 });
await $('button.submit').waitForClickable({ timeout: 5000 });
await $('.spinner').waitForDisplayed({ reverse: true });    // wait to disappear

// Wait until custom condition
await browser.waitUntil(
  async () => (await browser.getTitle()) === 'Dashboard',
  { timeout: 10000, timeoutMsg: 'Title did not match', interval: 500 }
);

// Pause (avoid in production tests)
await browser.pause(1000);
```

## Assertions (expect-webdriverio)

```javascript
// Browser assertions
await expect(browser).toHaveUrl('https://example.com/dashboard');
await expect(browser).toHaveUrlContaining('/dashboard');
await expect(browser).toHaveTitle('Dashboard');
await expect(browser).toHaveTitleContaining('Dash');

// Element assertions
const btn = await $('button.submit');
await expect(btn).toBeDisplayed();
await expect(btn).toBeEnabled();
await expect(btn).toBeDisabled();
await expect(btn).toExist();
await expect(btn).toBeClickable();
await expect(btn).toBeFocused();
await expect(btn).toHaveText('Submit');
await expect(btn).toHaveTextContaining('Sub');
await expect(btn).toHaveAttribute('type', 'submit');
await expect(btn).toHaveAttrContaining('class', 'primary');
await expect(btn).toHaveElementClass('btn-primary');
await expect(btn).toHaveElementClassContaining('primary');

// Input assertions
await expect($('#email')).toHaveValue('user@test.com');
await expect($('#email')).toHaveValueContaining('test');

// Checkbox
await expect($('[type="checkbox"]')).toBeSelected();

// List assertions
await expect($$('.item')).toBeElementsArrayOfSize(5);
await expect($$('.item')).toBeElementsArrayOfSize({ gte: 3 });

// Negation
await expect($('.modal')).not.toBeDisplayed();

// Custom timeout
await expect($('.loaded')).toBeDisplayed({ wait: 10000 });
```

## Network Mocking

```javascript
// Mock API response
const mock = await browser.mock('**/api/users', { method: 'get' });
mock.respond([{ name: 'Alice' }, { name: 'Bob' }], {
  statusCode: 200,
  headers: { 'Content-Type': 'application/json' },
});

// Mock with fixture file
const mock = await browser.mock('**/api/data');
mock.respond('./fixtures/data.json');

// Mock error
const mock = await browser.mock('**/api/users');
mock.abort('Failed');
// Or respond with error status
mock.respond({ error: 'Not Found' }, { statusCode: 404 });

// Conditional mocking
const mock = await browser.mock('**/api/**');
mock.respondOnce({ first: true });                   // only first request
mock.respond({ default: true });                     // all subsequent

// Spy on requests (no stubbing)
const mock = await browser.mock('**/api/submit', { method: 'post' });
await $('button.submit').click();
expect(mock.calls.length).toBe(1);
expect(mock.calls[0].body).toEqual({ email: 'user@test.com' });

// Restore
mock.restore();

// Block resources
const mock = await browser.mock('**/*.{png,jpg,gif}');
mock.abort('BlockedByClient');
```

## Execute JavaScript

```javascript
// Execute in browser context
const title = await browser.execute(() => document.title);

// With arguments
const text = await browser.execute(
  (selector) => document.querySelector(selector).textContent,
  '.heading'
);

// Async execute
const data = await browser.executeAsync((url, done) => {
  fetch(url)
    .then((r) => r.json())
    .then((d) => done(d));
}, '/api/data');
```

## Screenshots

```javascript
// Full page
await browser.saveScreenshot('./screenshot.png');

// Element only
await $('chart').saveScreenshot('./chart.png');

// In memory
const png = await browser.takeScreenshot();          // base64 string
```

## File Upload

```javascript
const input = await $('input[type="file"]');
await input.setValue('/absolute/path/to/file.pdf');

// Remote file upload (grid environments)
const filePath = await browser.uploadFile('./local/file.pdf');
await $('input[type="file"]').setValue(filePath);
```

## Frames and Windows

```javascript
// Switch to iframe
const frame = await $('iframe#widget');
await browser.switchToFrame(frame);
await $('button').click();                           // inside frame
await browser.switchToParentFrame();                 // back to parent
await browser.switchToFrame(null);                   // back to top

// Windows / tabs
const handle = await browser.getWindowHandle();
const handles = await browser.getWindowHandles();
await browser.switchToWindow(handles[1]);
await browser.closeWindow();
await browser.switchToWindow(handle);                // back to original

// Create new window
await browser.newWindow('https://example.com');
await browser.newWindow('https://example.com', { type: 'tab' });
```

## Cookies and Storage

```javascript
// Cookies
await browser.setCookies({ name: 'session', value: 'abc123' });
const cookies = await browser.getCookies();
const cookie = await browser.getCookies(['session']);
await browser.deleteCookies(['session']);
await browser.deleteAllCookies();

// Local storage (via execute)
await browser.execute(() => localStorage.setItem('key', 'value'));
const val = await browser.execute(() => localStorage.getItem('key'));
```

## Dialogs (Alerts)

```javascript
// Auto-accept
await browser.acceptAlert();

// Auto-dismiss
await browser.dismissAlert();

// Get text
const text = await browser.getAlertText();

// Send text to prompt
await browser.sendAlertText('my answer');
```

## Page Object Model

```javascript
// test/pageobjects/login.page.js
class LoginPage {
  get inputEmail() { return $('#email'); }
  get inputPassword() { return $('#password'); }
  get btnSubmit() { return $('button[type="submit"]'); }

  async open() {
    await browser.url('/login');
  }

  async login(email, password) {
    await this.inputEmail.setValue(email);
    await this.inputPassword.setValue(password);
    await this.btnSubmit.click();
  }
}

export default new LoginPage();
```

```javascript
// test/specs/login.spec.js
import LoginPage from '../pageobjects/login.page.js';

describe('Login', () => {
  it('should login successfully', async () => {
    await LoginPage.open();
    await LoginPage.login('user@test.com', 'password');
    await expect(browser).toHaveUrlContaining('/dashboard');
  });
});
```

## Test Hooks

```javascript
describe('Suite', () => {
  before(async () => {
    // runs once before all tests
  });

  beforeEach(async () => {
    await browser.url('/');
  });

  afterEach(async () => {
    // runs after each test
  });

  after(async () => {
    // runs once after all tests
  });

  it('test case', async () => {
    // ...
  });

  // Pending / skip
  it.skip('skipped test', async () => {});
  xit('also skipped', async () => {});
});
```

## Cucumber Integration

```javascript
// wdio.conf.js
export const config = {
  framework: 'cucumber',
  cucumberOpts: {
    require: ['./test/steps/**/*.js'],
    tags: '@smoke',
  },
  specs: ['./test/features/**/*.feature'],
};
```

```gherkin
# test/features/login.feature
Feature: Login
  @smoke
  Scenario: Valid login
    Given I am on the login page
    When I enter "user@test.com" and "password"
    Then I should see the dashboard
```

```javascript
// test/steps/login.steps.js
import { Given, When, Then } from '@wdio/cucumber-framework';

Given('I am on the login page', async () => {
  await browser.url('/login');
});

When('I enter {string} and {string}', async (email, password) => {
  await $('#email').setValue(email);
  await $('#password').setValue(password);
  await $('button[type="submit"]').click();
});

Then('I should see the dashboard', async () => {
  await expect(browser).toHaveUrlContaining('/dashboard');
});
```

## Common Patterns

### API-based login (bypass UI)

```javascript
before(async () => {
  const response = await browser.execute(async (url) => {
    const res = await fetch(url, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ email: 'user@test.com', password: 'pass' }),
    });
    return res.json();
  }, `${browser.options.baseUrl}/api/login`);

  await browser.setCookies({ name: 'session', value: response.sessionId });
  await browser.url('/dashboard');
});
```

### Retry flaky selectors

```javascript
await browser.waitUntil(
  async () => {
    const items = await $$('.item');
    return items.length >= 3;
  },
  { timeout: 10000, interval: 500 }
);
```

### Extract table data

```javascript
const rows = await $$('table tbody tr');
const data = await Promise.all(
  rows.map(async (row) => {
    const cells = await row.$$('td');
    return Promise.all(cells.map((cell) => cell.getText()));
  })
);
```

### Visual regression (with service)

```bash
npm install -D wdio-image-comparison-service
```

```javascript
// wdio.conf.js
services: [['image-comparison', { baselineFolder: './baselines' }]],

// In test
await browser.saveFullPageScreen('homepage');
await expect(browser.checkFullPageScreen('homepage')).toEqual(0);
```

## Running Tests

```bash
npx wdio run wdio.conf.js                                     # all tests
npx wdio run wdio.conf.js --spec test/specs/login.spec.js     # single file
npx wdio run wdio.conf.js --suite smoke                       # named suite
npx wdio run wdio.conf.js --mochaOpts.grep "login"            # grep
npx wdio run wdio.conf.js --capabilities.browserName=firefox  # override browser
npx wdio run wdio.conf.js --logLevel=debug                    # verbose logs
```

## Tips

- Use `$` and `$$` as shorthand for `browser.findElement` / `browser.findElements`
- Prefer accessibility selectors (`aria/Submit`) over CSS for resilient tests
- All `$()` commands auto-wait for the element — no need for explicit `waitForExist` before interactions
- Use `browser.mock()` to intercept network requests — faster and more deterministic than real APIs
- Use the Page Object pattern — keeps specs clean and selectors maintainable
- Set `waitforTimeout` in config rather than adding timeouts to every command
- Use `maxInstances` to run tests in parallel across multiple browser instances
- Use `browser.waitUntil()` for complex conditions instead of `browser.pause()`
- Chain element lookups (`$('.parent').$('.child')`) instead of complex CSS selectors
- Use `--spec` flag during development to run a single test file quickly
