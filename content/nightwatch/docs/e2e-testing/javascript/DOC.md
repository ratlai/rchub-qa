---
name: e2e-testing
description: "Nightwatch.js end-to-end testing framework - selectors, assertions, Page Objects, component testing, API testing, and cross-browser automation"
metadata:
  languages: "javascript"
  versions: "3.15.0"
  revision: 1
  updated-on: "2026-03-06"
  source: community
  tags: "nightwatch,testing,e2e,browser,automation,web,selenium,component"
---

# Nightwatch.js E2E Testing Guidelines

## Installation

```bash
npm install -D nightwatch
npx nightwatch --init                # interactive setup wizard
# Drivers are auto-managed — no separate install needed
```

## Quick Start

```javascript
// test/e2e/homepage.js
describe('Homepage', function () {
  it('should have correct title', function (browser) {
    browser
      .navigateTo('https://example.com')
      .assert.titleEquals('Example Domain')
      .end();
  });
});
```

```bash
npx nightwatch
npx nightwatch test/e2e/homepage.js          # single file
npx nightwatch --headless                    # headless mode
```

## Configuration (nightwatch.conf.js)

```javascript
module.exports = {
  src_folders: ['test/e2e'],
  page_objects_path: ['test/pages'],
  custom_commands_path: ['test/commands'],
  custom_assertions_path: ['test/assertions'],

  webdriver: {},
  test_settings: {
    default: {
      desiredCapabilities: {
        browserName: 'chrome',
      },
      launch_url: 'http://localhost:3000',
      screenshots: {
        enabled: true,
        on_failure: true,
        on_error: true,
        path: './screenshots',
      },
      globals: {
        waitForConditionTimeout: 10000,
      },
    },

    chrome: {
      desiredCapabilities: {
        browserName: 'chrome',
        'goog:chromeOptions': {
          args: ['--headless', '--no-sandbox', '--disable-gpu'],
        },
      },
    },

    firefox: {
      desiredCapabilities: {
        browserName: 'firefox',
        'moz:firefoxOptions': {
          args: ['--headless'],
        },
      },
    },

    safari: {
      desiredCapabilities: {
        browserName: 'safari',
      },
    },
  },
};
```

## Navigation

```javascript
browser.navigateTo('https://example.com');
browser.navigateTo('/dashboard');                   // uses launch_url
browser.back();
browser.forward();
browser.refresh();

browser.url(function (result) {
  console.log(result.value);                        // current URL
});

browser.title(function (result) {
  console.log(result.value);                        // page title
});
```

## Selectors

```javascript
// CSS (default)
browser.click('button.submit');
browser.click('#login-btn');
browser.click('[data-testid="card"]');

// By role (accessibility — recommended)
browser.click('role=button[name="Submit"]');

// By text
browser.click('text=Sign In');

// By placeholder
browser.click('placeholder=Enter email');

// By alt text
browser.click('alt=Company Logo');

// XPath
browser.click({ selector: '//button[@type="submit"]', locateStrategy: 'xpath' });

// Nested / scoped
browser.findElement('.modal', function (modal) {
  modal.click('button.close');
});
```

## Actions

```javascript
// Click
browser.click('button.submit');
browser.doubleClick('.item');
browser.rightClick('.context-menu');

// Type / input
browser.setValue('#email', 'user@example.com');
browser.sendKeys('#email', browser.Keys.ENTER);
browser.clearValue('#email');
browser.updateValue('#email', 'new@example.com');   // clear + set

// Keys
browser.keys(browser.Keys.ESCAPE);
browser.keys([browser.Keys.CONTROL, 'a']);

// Hover
browser.moveToElement('.dropdown-trigger', 10, 10);

// Drag and drop
browser.perform(function () {
  const actions = this.actions({ async: true });
  return actions
    .move({ origin: this.element.findElement('#source') })
    .press()
    .move({ origin: this.element.findElement('#target') })
    .release();
});

// Scroll
browser.execute('window.scrollTo(0, document.body.scrollHeight)');
browser.moveTo(null, 0, 500);

// File upload
browser.uploadFile('#file-input', require('path').resolve('./test.pdf'));

// Focus
browser.execute('document.querySelector("#email").focus()');
```

## Assertions (assert & verify)

```javascript
// assert — stops test on failure
// verify — logs failure, continues test

// Title and URL
browser.assert.titleEquals('Dashboard');
browser.assert.titleContains('Dash');
browser.assert.urlEquals('http://localhost:3000/dashboard');
browser.assert.urlContains('/dashboard');

// Element visibility and existence
browser.assert.visible('.welcome');
browser.assert.not.visible('.spinner');
browser.assert.elementPresent('#main');
browser.assert.not.elementPresent('.deleted');

// Text content
browser.assert.textEquals('.heading', 'Welcome');
browser.assert.textContains('.heading', 'Welc');

// Value (inputs)
browser.assert.valueEquals('#email', 'user@test.com');
browser.assert.valueContains('#email', 'test');

// Attribute
browser.assert.attributeEquals('button', 'type', 'submit');
browser.assert.attributeContains('a.link', 'href', '/about');
browser.assert.hasAttribute('button', 'disabled');

// CSS
browser.assert.cssProperty('.btn', 'background-color', 'rgba(0, 123, 255, 1)');
browser.assert.hasClass('.card', 'active');

// Count
browser.assert.elementsCount('.item', 5);
browser.assert.elementsCount('.item', { operator: '>=', value: 3 });

// Enabled / selected
browser.assert.enabled('button.submit');
browser.assert.not.enabled('button.disabled');
browser.assert.selected('[type="checkbox"]');

// DOM property
browser.assert.domPropertyEquals('#toggle', 'checked', true);
```

## Expect Assertions (BDD Style)

```javascript
browser.expect.element('.title').to.be.visible;
browser.expect.element('.title').text.to.equal('Welcome');
browser.expect.element('.title').text.to.contain('Welc');
browser.expect.element('.title').text.to.match(/^Welcome/);
browser.expect.element('button').to.be.enabled;
browser.expect.element('.item').to.be.present;
browser.expect.element('.item').to.not.be.present;
browser.expect.element('input').to.have.value.that.equals('hello');
browser.expect.element('a').to.have.attribute('href').which.contains('/about');
browser.expect.element('.card').to.have.css('display').which.equals('flex');
browser.expect.elements('.item').count.to.equal(5);

// With timeout
browser.expect.element('.loaded').to.be.visible.before(10000);

// Title and URL
browser.expect.title().to.equal('Dashboard');
browser.expect.url().to.contain('/dashboard');
```

## Waiting

```javascript
// Wait for element
browser.waitForElementVisible('.loaded', 10000);
browser.waitForElementNotVisible('.spinner', 10000);
browser.waitForElementPresent('#container', 5000);
browser.waitForElementNotPresent('.removed', 5000);

// globals.waitForConditionTimeout sets default timeout in config

// Custom wait
browser.perform(function (done) {
  const check = setInterval(async () => {
    const result = await browser.execute('return document.readyState');
    if (result === 'complete') {
      clearInterval(check);
      done();
    }
  }, 500);
});

// Pause (avoid in production tests)
browser.pause(1000);
```

## Page Objects

```javascript
// test/pages/loginPage.js
module.exports = {
  url: '/login',
  elements: {
    emailInput: '#email',
    passwordInput: '#password',
    submitButton: 'button[type="submit"]',
    errorMessage: '.error-message',
  },
  commands: [{
    login(email, password) {
      return this
        .setValue('@emailInput', email)
        .setValue('@passwordInput', password)
        .click('@submitButton');
    },
    assertErrorVisible() {
      return this.assert.visible('@errorMessage');
    },
  }],
};
```

```javascript
// test/e2e/login.js
describe('Login', function () {
  const loginPage = browser.page.loginPage();

  before(function () {
    loginPage.navigate();
  });

  it('should login successfully', function () {
    loginPage.login('user@test.com', 'password');
    browser.assert.urlContains('/dashboard');
  });

  it('should show error for invalid login', function () {
    loginPage.login('bad@test.com', 'wrong');
    loginPage.assertErrorVisible();
  });
});
```

## Page Object Sections

```javascript
// test/pages/dashboardPage.js
module.exports = {
  url: '/dashboard',
  sections: {
    header: {
      selector: 'header',
      elements: {
        logo: '.logo',
        userMenu: '#user-menu',
        logoutButton: '[data-testid="logout"]',
      },
      commands: [{
        logout() {
          return this
            .click('@userMenu')
            .click('@logoutButton');
        },
      }],
    },
    sidebar: {
      selector: 'nav.sidebar',
      elements: {
        homeLink: 'a[href="/"]',
        settingsLink: 'a[href="/settings"]',
      },
    },
  },
};
```

```javascript
// Usage
const dashboard = browser.page.dashboardPage();
dashboard.navigate();
dashboard.section.header.logout();
dashboard.section.sidebar.click('@settingsLink');
```

## Custom Commands

```javascript
// test/commands/loginViaApi.js
module.exports = {
  command: async function (email, password) {
    const response = await this.execute(function (url, creds) {
      return fetch(url + '/api/login', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(creds),
      }).then((r) => r.json());
    }, [this.launch_url, { email, password }]);

    await this.setCookie({ name: 'session', value: response.token });
    return this;
  },
};
```

```javascript
// Usage in test
browser.loginViaApi('user@test.com', 'password');
browser.navigateTo('/dashboard');
```

## Component Testing

```bash
npm install -D @nightwatch/react   # or @nightwatch/vue
```

```javascript
// nightwatch.conf.js
module.exports = {
  plugins: ['@nightwatch/react'],
  // ...
};
```

```jsx
// test/component/Button.spec.jsx
import Button from '../../src/components/Button';

describe('Button component', function () {
  it('should render with label', async function (browser) {
    const { component } = await browser.mountComponent(
      <Button label="Click me" />
    );
    browser.expect.element('button').text.to.equal('Click me');
  });

  it('should call onClick', async function (browser) {
    const onClick = sinon.spy();
    await browser.mountComponent(<Button label="Click" onClick={onClick} />);
    browser.click('button');
    browser.verify.ok(onClick.calledOnce);
  });
});
```

```bash
npx nightwatch --component
```

## API Testing

```javascript
describe('API tests', function () {
  it('should get users', async function ({ supertest }) {
    await supertest
      .request('https://api.example.com')
      .get('/api/users')
      .expect(200)
      .expect('Content-Type', /json/)
      .then((res) => {
        browser.assert.ok(res.body.length > 0);
      });
  });

  it('should create a user', async function ({ supertest }) {
    await supertest
      .request('https://api.example.com')
      .post('/api/users')
      .send({ name: 'Alice', email: 'alice@test.com' })
      .expect(201);
  });
});
```

## Cookies, Storage, Alerts

```javascript
// Cookies
browser.setCookie({ name: 'session', value: 'abc123', path: '/' });
browser.getCookie('session', function (result) {
  console.log(result.value);
});
browser.deleteCookie('session');
browser.deleteAllCookies();

// Local storage (via execute)
browser.execute('localStorage.setItem("key", "value")');
browser.execute('return localStorage.getItem("key")', [], function (result) {
  console.log(result.value);
});

// Alerts
browser.acceptAlert();
browser.dismissAlert();
browser.getAlertText(function (result) {
  console.log(result.value);
});
browser.setAlertText('answer');
```

## Frames and Windows

```javascript
// Frames
browser.frame('iframe-name');                        // by name or ID
browser.frame(0);                                    // by index
browser.frameParent();                               // back to parent

// Windows
browser.windowHandles(function (result) {
  browser.switchWindow(result.value[1]);
});
browser.closeWindow();
browser.openNewWindow('tab');                        // 'tab' or 'window'
```

## Screenshots

```javascript
browser.saveScreenshot('./screenshot.png');

// Element screenshot
browser.findElement('.chart', function (el) {
  browser.elementIdScreenshot(el.value, function (data) {
    require('fs').writeFileSync('./chart.png', data.value, 'base64');
  });
});

// Automatic on failure via config: screenshots.on_failure = true
```

## Common Patterns

### Async/await syntax

```javascript
describe('Modern syntax', function () {
  it('login flow', async function (browser) {
    await browser.navigateTo('/login');
    await browser.setValue('#email', 'user@test.com');
    await browser.setValue('#password', 'password');
    await browser.click('button[type="submit"]');
    await browser.assert.urlContains('/dashboard');
  });
});
```

### Data-driven tests

```javascript
const credentials = [
  { email: 'admin@test.com', role: 'admin' },
  { email: 'user@test.com', role: 'user' },
];

describe('Role-based access', function () {
  credentials.forEach(({ email, role }) => {
    it(`should show ${role} dashboard for ${email}`, async function (browser) {
      await browser.navigateTo('/login');
      await browser.setValue('#email', email);
      await browser.setValue('#password', 'password');
      await browser.click('#submit');
      await browser.assert.visible(`#${role}-panel`);
    });
  });
});
```

### Test tags and filtering

```javascript
// Add tags to tests
describe('Checkout @smoke @critical', function () {
  it('should complete purchase', function (browser) {
    // ...
  });
});
```

```bash
npx nightwatch --tag smoke
npx nightwatch --skiptags slow
```

## Running Tests

```bash
npx nightwatch                                        # all tests
npx nightwatch test/e2e/login.js                      # single file
npx nightwatch --env chrome                           # specific browser
npx nightwatch --env chrome,firefox                   # multiple browsers
npx nightwatch --headless                             # headless mode
npx nightwatch --tag smoke                            # filter by tag
npx nightwatch --skiptags slow                        # exclude by tag
npx nightwatch --grep "login"                         # grep test names
npx nightwatch --workers 4                            # parallel
npx nightwatch --retries 2                            # retry failures
npx nightwatch --component                            # component tests
npx nightwatch --reporter junit --output ./reports    # JUnit output
```

## Tips

- Use `role=` selectors (`role=button[name="Submit"]`) for accessibility-first, resilient tests
- Use Page Objects — they centralize selectors and make tests readable
- Prefer `assert` for critical checks (stops on failure) and `verify` for non-critical (continues)
- Use `expect` style for BDD readability with `.before(timeout)` for auto-waiting
- Set `globals.waitForConditionTimeout` in config to avoid passing timeouts on every wait call
- Use `--workers` flag to run tests in parallel across browser instances
- Use custom commands for reusable flows like login — keeps test specs clean
- Use `--tag` and `--skiptags` to organize smoke, regression, and slow test suites
- Use async/await syntax — it's cleaner than chaining and supported natively in Nightwatch 3
- Use `--headless` in CI and rely on screenshots-on-failure for debugging
