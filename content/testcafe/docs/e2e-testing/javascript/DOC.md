---
name: e2e-testing
description: "TestCafe end-to-end testing framework - selectors, actions, assertions, Roles authentication, request mocking, and cross-browser testing without WebDriver"
metadata:
  languages: "javascript"
  versions: "3.7.4"
  revision: 1
  updated-on: "2026-03-06"
  source: community
  tags: "testcafe,testing,e2e,browser,automation,web,cross-browser"
---

# TestCafe E2E Testing Guidelines

## Installation

```bash
npm install -D testcafe
```

## Quick Start

```javascript
// tests/homepage.test.js
import { Selector } from 'testcafe';

fixture('Homepage')
  .page('https://example.com');

test('should have correct title', async (t) => {
  const title = Selector('h1');
  await t.expect(title.innerText).eql('Example Domain');
});
```

```bash
npx testcafe chrome tests/
npx testcafe chrome:headless tests/    # headless
npx testcafe all tests/                # all installed browsers
```

## Configuration (.testcaferc.json)

```json
{
  "src": "tests/**/*.test.{js,ts}",
  "browsers": ["chrome:headless"],
  "baseUrl": "http://localhost:3000",
  "concurrency": 3,
  "selectorTimeout": 10000,
  "assertionTimeout": 5000,
  "pageLoadTimeout": 30000,
  "speed": 1,
  "screenshots": {
    "path": "./screenshots",
    "takeOnFails": true,
    "fullPage": true
  },
  "video": {
    "path": "./videos",
    "failedOnly": true
  },
  "quarantineMode": {
    "successThreshold": 1,
    "attemptLimit": 3
  },
  "reporter": [
    { "name": "spec" },
    { "name": "xunit", "output": "reports/results.xml" }
  ]
}
```

## Test Structure

```javascript
import { Selector } from 'testcafe';

fixture('Login')
  .page('/login')                                    // uses baseUrl
  .beforeEach(async (t) => {
    // runs before each test in fixture
  })
  .afterEach(async (t) => {
    // runs after each test in fixture
  })
  .before(async (ctx) => {
    // runs once before fixture
  })
  .after(async (ctx) => {
    // runs once after fixture
  });

test('valid login', async (t) => {
  await t
    .typeText('#email', 'user@test.com')
    .typeText('#password', 'password')
    .click('#submit')
    .expect(Selector('#dashboard').exists).ok();
});

test('invalid login shows error', async (t) => {
  await t
    .typeText('#email', 'bad@test.com')
    .typeText('#password', 'wrong')
    .click('#submit')
    .expect(Selector('.error').visible).ok();
});

// Skip / only
test.skip('skipped test', async (t) => {});
test.only('run only this', async (t) => {});

// Meta tags for filtering
test.meta({ priority: 'high', suite: 'smoke' })('critical test', async (t) => {});
```

## Selectors

```javascript
import { Selector } from 'testcafe';

// CSS
const btn = Selector('button.submit');
const card = Selector('#card');
const item = Selector('[data-testid="item"]');

// By text content
const link = Selector('a').withText('Sign In');
const exact = Selector('button').withExactText('Submit');

// By attribute
const input = Selector('input').withAttribute('type', 'email');

// Filtering
const active = Selector('.item').filter('.active');
const visible = Selector('.item').filterVisible();
const hidden = Selector('.item').filterHidden();

// Index
const first = Selector('.item').nth(0);
const last = Selector('.item').nth(-1);

// Child / parent / sibling
const child = Selector('.parent').child('span');
const parent = Selector('.child').parent('.wrapper');
const sibling = Selector('.item').sibling('.adjacent');
const next = Selector('.item').nextSibling();
const prev = Selector('.item').prevSibling();

// Find within
const modal = Selector('.modal');
const modalBtn = modal.find('button.close');

// Count
const count = await Selector('.item').count;

// Properties (await required)
const text = await Selector('.title').innerText;
const value = await Selector('#email').value;
const exists = await Selector('.modal').exists;
const visible_ = await Selector('.modal').visible;
const tagName = await Selector('.item').tagName;
const classList = await Selector('.item').classNames;
const attrVal = await Selector('a').getAttribute('href');
const style = await Selector('.box').getStyleProperty('display');
const bounds = await Selector('.box').boundingClientRect;
```

## Actions

```javascript
// Click
await t.click('#submit');
await t.click(Selector('button').withText('OK'));
await t.doubleClick('.item');
await t.rightClick('.context-menu');
await t.click('#btn', { offsetX: 10, offsetY: 5 });

// Type
await t.typeText('#email', 'user@example.com');
await t.typeText('#email', 'user@example.com', { replace: true });   // clear first
await t.typeText('#search', 'query', { speed: 0.5 });               // slower typing
await t.typeText('#field', 'append', { paste: true });               // instant paste

// Clear
await t.selectText('#email').pressKey('delete');

// Keys
await t.pressKey('enter');
await t.pressKey('tab');
await t.pressKey('escape');
await t.pressKey('ctrl+a');
await t.pressKey('shift+tab');
await t.pressKey('backspace');

// Select dropdown (native)
await t.click('#country-select');
await t.click(Selector('option').withText('United States'));

// Checkbox / radio
await t.click('#agree-checkbox');

// Hover
await t.hover('.dropdown-trigger');

// Drag and drop
await t.dragToElement('#source', '#target');
await t.drag('#slider', 200, 0);                                    // offset x, y

// Scroll
await t.scroll(0, 500);
await t.scroll(Selector('.container'), 0, 300);
await t.scrollIntoView(Selector('#footer'));

// File upload
await t.setFilesToUpload('#file-input', ['./test.pdf']);
await t.clearUpload('#file-input');

// Resize window
await t.resizeWindow(1280, 720);
await t.maximizeWindow();
```

## Assertions

```javascript
import { Selector } from 'testcafe';

const heading = Selector('.heading');
const items = Selector('.item');
const input = Selector('#email');

// Equality
await t.expect(heading.innerText).eql('Welcome');
await t.expect(heading.innerText).notEql('Goodbye');

// Contains
await t.expect(heading.innerText).contains('Welc');
await t.expect(heading.innerText).notContains('Error');

// Match (regex)
await t.expect(heading.innerText).match(/^Welcome/);
await t.expect(heading.innerText).notMatch(/error/i);

// Boolean
await t.expect(Selector('#dashboard').exists).ok();
await t.expect(Selector('.deleted').exists).notOk();
await t.expect(Selector('.modal').visible).ok();
await t.expect(Selector('.spinner').visible).notOk();

// Count
await t.expect(items.count).eql(5);
await t.expect(items.count).gte(3);
await t.expect(items.count).gt(0);
await t.expect(items.count).lte(10);

// Value
await t.expect(input.value).eql('user@test.com');
await t.expect(input.value).contains('test');

// Attribute
await t.expect(Selector('button').getAttribute('disabled')).eql('');
await t.expect(Selector('a').getAttribute('href')).contains('/about');

// CSS
await t.expect(Selector('.box').getStyleProperty('display')).eql('flex');

// Custom message on failure
await t.expect(items.count).eql(5, 'Expected 5 items on the page');

// Custom timeout for a single assertion
await t.expect(Selector('.loaded').visible).ok({ timeout: 15000 });

// Type checks
await t.expect(typeof await Selector('#count').innerText).eql('string');
```

## Roles (Authentication)

```javascript
import { Role, Selector } from 'testcafe';

const adminRole = Role('http://localhost:3000/login', async (t) => {
  await t
    .typeText('#email', 'admin@test.com')
    .typeText('#password', 'adminpass')
    .click('#submit');
}, { preserveUrl: true });

const userRole = Role('http://localhost:3000/login', async (t) => {
  await t
    .typeText('#email', 'user@test.com')
    .typeText('#password', 'userpass')
    .click('#submit');
}, { preserveUrl: true });

// Anonymous role (clears auth)
const anonymous = Role.anonymous();

fixture('Dashboard')
  .page('/dashboard');

test('admin sees admin panel', async (t) => {
  await t
    .useRole(adminRole)
    .expect(Selector('#admin-panel').visible).ok();
});

test('regular user does not see admin panel', async (t) => {
  await t
    .useRole(userRole)
    .expect(Selector('#admin-panel').exists).notOk();
});

test('switch roles mid-test', async (t) => {
  await t
    .useRole(adminRole)
    .expect(Selector('#admin-panel').visible).ok()
    .useRole(anonymous)
    .expect(Selector('#login-form').visible).ok();
});
```

## Request Mocking

```javascript
import { RequestMock, RequestLogger } from 'testcafe';

// Mock API response
const mock = RequestMock()
  .onRequestTo('http://localhost:3000/api/users')
  .respond([{ name: 'Alice' }, { name: 'Bob' }], 200, {
    'content-type': 'application/json',
  })
  .onRequestTo(/api\/error/)
  .respond(null, 500);

fixture('API mocking')
  .page('/users')
  .requestHooks(mock);

test('shows mocked users', async (t) => {
  await t
    .expect(Selector('.user').count).eql(2)
    .expect(Selector('.user').nth(0).innerText).contains('Alice');
});
```

## Request Logger

```javascript
import { RequestLogger } from 'testcafe';

const logger = RequestLogger(/api\/submit/, {
  logRequestBody: true,
  logResponseBody: true,
  stringifyResponseBody: true,
});

fixture('Form submission')
  .page('/form')
  .requestHooks(logger);

test('submits correct data', async (t) => {
  await t
    .typeText('#name', 'Alice')
    .click('#submit')
    .expect(logger.contains((r) => r.response.statusCode === 200)).ok();

  const req = logger.requests[0];
  await t.expect(req.request.body).contains('Alice');
});
```

## Client Functions

```javascript
import { ClientFunction } from 'testcafe';

const getUrl = ClientFunction(() => window.location.href);
const getLocalStorage = ClientFunction((key) => localStorage.getItem(key));
const setLocalStorage = ClientFunction((key, val) => localStorage.setItem(key, val));
const scrollToBottom = ClientFunction(() => window.scrollTo(0, document.body.scrollHeight));

fixture('Client functions')
  .page('/');

test('check URL and storage', async (t) => {
  await setLocalStorage('token', 'abc123');
  const token = await getLocalStorage('token');
  await t.expect(token).eql('abc123');

  const url = await getUrl();
  await t.expect(url).contains('localhost');

  await scrollToBottom();
});
```

## iframes

```javascript
import { Selector } from 'testcafe';

test('interact with iframe', async (t) => {
  await t
    .switchToIframe('#my-iframe')
    .typeText('#input-inside-iframe', 'hello')
    .click('#btn-inside-iframe')
    .switchToMainWindow();
});
```

## Page Model

```javascript
// pages/LoginPage.js
import { Selector, t } from 'testcafe';

class LoginPage {
  constructor() {
    this.emailInput = Selector('#email');
    this.passwordInput = Selector('#password');
    this.submitButton = Selector('#submit');
    this.errorMessage = Selector('.error');
  }

  async login(email, password) {
    await t
      .typeText(this.emailInput, email, { replace: true })
      .typeText(this.passwordInput, password, { replace: true })
      .click(this.submitButton);
  }
}

export default new LoginPage();
```

```javascript
// tests/login.test.js
import LoginPage from '../pages/LoginPage';

fixture('Login')
  .page('/login');

test('valid login', async (t) => {
  await LoginPage.login('user@test.com', 'password');
  await t.expect(Selector('#dashboard').exists).ok();
});

test('invalid login shows error', async (t) => {
  await LoginPage.login('bad@test.com', 'wrong');
  await t.expect(LoginPage.errorMessage.visible).ok();
});
```

## Screenshots and Video

```javascript
// Manual screenshot
await t.takeScreenshot();
await t.takeScreenshot({ path: 'screenshots/login.png', fullPage: true });

// Element screenshot
await t.takeElementScreenshot(Selector('.chart'), 'chart.png');

// Automatic: screenshots.takeOnFails = true in .testcaferc.json
// Video: video.path in .testcaferc.json (video.failedOnly for CI)
```

## Common Patterns

### Reusable test data

```javascript
const users = {
  admin: { email: 'admin@test.com', password: 'adminpass' },
  user: { email: 'user@test.com', password: 'userpass' },
};

test('admin login', async (t) => {
  await t
    .typeText('#email', users.admin.email)
    .typeText('#password', users.admin.password)
    .click('#submit');
});
```

### Wait for API response before asserting

```javascript
import { RequestLogger } from 'testcafe';

const apiLogger = RequestLogger(/api\/data/);

fixture('Data page')
  .page('/data')
  .requestHooks(apiLogger);

test('waits for data to load', async (t) => {
  await t
    .expect(apiLogger.contains((r) => r.response.statusCode === 200)).ok({ timeout: 15000 })
    .expect(Selector('.data-row').count).gt(0);
});
```

### Cookie management

```javascript
import { ClientFunction } from 'testcafe';

const getCookie = ClientFunction((name) => {
  const match = document.cookie.match(new RegExp('(^| )' + name + '=([^;]+)'));
  return match ? match[2] : null;
});

const setCookie = ClientFunction((name, value) => {
  document.cookie = `${name}=${value}; path=/`;
});

test('manage cookies', async (t) => {
  await setCookie('session', 'abc123');
  const session = await getCookie('session');
  await t.expect(session).eql('abc123');
});
```

## Running Tests

```bash
npx testcafe chrome tests/                              # Chrome
npx testcafe firefox tests/                             # Firefox
npx testcafe chrome:headless tests/                     # headless
npx testcafe "chrome,firefox" tests/                    # multiple browsers
npx testcafe chrome tests/login.test.js                 # single file
npx testcafe chrome tests/ -c 4                         # 4 concurrent instances
npx testcafe chrome tests/ --test "valid login"         # by test name
npx testcafe chrome tests/ --fixture "Login"            # by fixture name
npx testcafe chrome tests/ --test-grep "login|signup"   # regex grep
npx testcafe chrome tests/ --test-meta priority=high    # by meta tag
npx testcafe chrome tests/ --speed 0.5                  # slow down (0.01–1)
npx testcafe chrome tests/ --stop-on-first-fail         # bail on first failure
npx testcafe chrome tests/ -r xunit:report.xml          # custom reporter
npx testcafe chrome tests/ --quarantine-mode             # retry flaky tests
npx testcafe remote tests/                              # test on remote device via URL
```

## Tips

- TestCafe auto-waits for elements and assertions — no explicit waits needed for most cases
- Use Roles for authentication — they cache auth state and reuse it across tests, much faster than logging in every test
- Use `.withText()` and `.withAttribute()` for readable, resilient selectors over brittle CSS paths
- Use `RequestMock` to stub APIs for fast, deterministic tests — avoids flaky real API calls
- Use `RequestLogger` to assert on network requests without stubbing them
- Use `{ replace: true }` in `typeText` when re-entering values — otherwise it appends
- Use `ClientFunction` to access browser APIs (localStorage, cookies, scroll) that TestCafe doesn't expose directly
- Use `test.meta()` to tag tests and filter with `--test-meta` in CI for smoke/regression suites
- Use `--quarantine-mode` in CI to auto-retry flaky tests and reduce false failures
- Use `--speed 0.5` during debugging to visually follow test execution in the browser
