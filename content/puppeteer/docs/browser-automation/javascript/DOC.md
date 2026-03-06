---
name: browser-automation
description: "Puppeteer browser automation and testing for web applications - navigation, selectors, network interception, screenshots, PDF generation, and headless Chrome/Firefox control"
metadata:
  languages: "javascript"
  versions: "24.38.0"
  revision: 1
  updated-on: "2026-03-06"
  source: community
  tags: "puppeteer,testing,browser,automation,headless,chrome,scraping,web"
---

# Puppeteer JavaScript/TypeScript Browser Automation Guidelines

## Installation

```bash
npm install puppeteer            # downloads Chrome for Testing
npm install puppeteer-core       # no browser download (bring your own)
```

## Quick Start

```javascript
import puppeteer from 'puppeteer';

const browser = await puppeteer.launch();
const page = await browser.newPage();
await page.goto('https://example.com');
await page.screenshot({ path: 'screenshot.png' });
await browser.close();
```

## Launch Options

```javascript
const browser = await puppeteer.launch({
  headless: true,                          // false for visible browser
  slowMo: 50,                             // slow down actions by ms
  args: [
    '--no-sandbox',
    '--disable-setuid-sandbox',
    '--window-size=1280,720',
  ],
  defaultViewport: { width: 1280, height: 720 },
  timeout: 30000,
  devtools: false,                         // true opens DevTools
});

// Connect to existing browser
const browser = await puppeteer.connect({
  browserWSEndpoint: 'ws://localhost:9222/devtools/browser/...',
});
```

## Navigation

```javascript
await page.goto('https://example.com');
await page.goto('https://example.com', { waitUntil: 'networkidle0' });
// waitUntil options: 'load', 'domcontentloaded', 'networkidle0', 'networkidle2'

await page.goBack();
await page.goForward();
await page.reload();

const url = page.url();
const title = await page.title();

// Wait for navigation after click
await Promise.all([
  page.waitForNavigation(),
  page.click('a.next'),
]);
```

## Selectors

```javascript
// CSS selectors
const el = await page.$('button.submit');           // first match (ElementHandle | null)
const els = await page.$$('ul > li');               // all matches

// XPath
const [heading] = await page.$$('xpath/.//h1');

// Wait for selector to appear
await page.waitForSelector('.loaded', { visible: true, timeout: 5000 });
await page.waitForSelector('.spinner', { hidden: true });

// Text selectors
const el = await page.$('text/Sign In');            // by text content
const el = await page.$('aria/Submit button');      // by accessible name

// Pierce shadow DOM
const el = await page.$('pierce/.inner-element');
```

## Locator API (Recommended)

```javascript
// Locators auto-wait and auto-retry — preferred over page.$()
await page.locator('button.submit').click();
await page.locator('input#email').fill('user@test.com');

// Wait conditions
await page.locator('.item').setVisibility('visible').click();
await page.locator('button').setWaitForEnabled(true).click();
await page.locator('.result').wait();

// Filter and map
await page.locator('input').filter(el => el.id === 'email').fill('test@test.com');
await page.locator('.price').map(el => el.textContent).wait();

// Timeout override
await page.locator('button').setTimeout(10000).click();
```

## Actions

```javascript
// Click
await page.click('button.submit');
await page.click('button', { clickCount: 2 });          // double-click
await page.click('button', { button: 'right' });        // right-click
await page.click('button', { delay: 100 });             // hold before release

// Type
await page.type('#email', 'user@example.com');
await page.type('#search', 'query', { delay: 50 });     // simulate typing speed

// Clear and fill (using locator)
await page.locator('#email').fill('');                   // clear
await page.locator('#email').fill('new@example.com');

// Keyboard
await page.keyboard.press('Enter');
await page.keyboard.press('Tab');
await page.keyboard.down('Shift');
await page.keyboard.press('ArrowDown');
await page.keyboard.up('Shift');
await page.keyboard.type('Hello World');

// Select dropdown
await page.select('select#country', 'US');
await page.select('select#multi', 'opt1', 'opt2');      // multi-select

// Hover
await page.hover('.menu-item');

// Focus
await page.focus('#email');

// Tap (touch)
await page.tap('button.submit');
```

## Waiting

```javascript
// Wait for selector
await page.waitForSelector('.result');
await page.waitForSelector('.modal', { visible: true });
await page.waitForSelector('.spinner', { hidden: true });

// Wait for function (poll until truthy)
await page.waitForFunction('document.title === "Ready"');
await page.waitForFunction(
  (selector) => document.querySelector(selector)?.textContent.includes('Done'),
  {},
  '.status'
);

// Wait for navigation
await page.waitForNavigation({ waitUntil: 'networkidle0' });

// Wait for network idle
await page.waitForNetworkIdle({ idleTime: 500, timeout: 10000 });

// Wait for response
const response = await page.waitForResponse(
  (res) => res.url().includes('/api/data') && res.status() === 200
);

// Wait for request
const request = await page.waitForRequest((req) => req.url().includes('/api/submit'));

// Fixed delay (avoid in production tests)
await new Promise((r) => setTimeout(r, 1000));
```

## Assertions (with Test Runners)

```javascript
// Puppeteer doesn't have built-in assertions — pair with Jest, Mocha, or Node's assert
import assert from 'node:assert';

const title = await page.title();
assert.strictEqual(title, 'Dashboard');

const text = await page.$eval('.message', (el) => el.textContent);
assert.match(text, /welcome/i);

const count = await page.$$eval('.item', (els) => els.length);
assert.strictEqual(count, 5);

const isVisible = await page.$eval('.modal', (el) => {
  const style = window.getComputedStyle(el);
  return style.display !== 'none' && style.visibility !== 'hidden';
});
assert.ok(isVisible);
```

## Network Interception

```javascript
// Enable request interception
await page.setRequestInterception(true);

// Block images and stylesheets
page.on('request', (req) => {
  if (['image', 'stylesheet', 'font'].includes(req.resourceType())) {
    req.abort();
  } else {
    req.continue();
  }
});

// Mock API response
page.on('request', (req) => {
  if (req.url().includes('/api/users')) {
    req.respond({
      status: 200,
      contentType: 'application/json',
      body: JSON.stringify([{ name: 'Alice' }]),
    });
  } else {
    req.continue();
  }
});

// Modify request headers
page.on('request', (req) => {
  req.continue({
    headers: { ...req.headers(), Authorization: 'Bearer token' },
  });
});

// Listen to responses
page.on('response', async (res) => {
  if (res.url().includes('/api/data')) {
    const json = await res.json();
    console.log(json);
  }
});
```

## Evaluate JavaScript in Page

```javascript
// Execute in browser context
const title = await page.evaluate(() => document.title);

// Pass arguments
const text = await page.evaluate(
  (selector) => document.querySelector(selector).textContent,
  '.heading'
);

// Return complex data
const dims = await page.evaluate(() => ({
  width: document.documentElement.clientWidth,
  height: document.documentElement.clientHeight,
}));

// Modify the page
await page.evaluate(() => {
  localStorage.setItem('token', 'abc123');
  document.querySelector('.banner')?.remove();
});

// $eval / $$eval shortcuts
const href = await page.$eval('a.link', (el) => el.href);
const texts = await page.$$eval('.item', (els) => els.map((e) => e.textContent));
```

## Screenshots and PDF

```javascript
// Full page screenshot
await page.screenshot({ path: 'full.png', fullPage: true });

// Viewport-only screenshot
await page.screenshot({ path: 'viewport.png' });

// Element screenshot
const el = await page.$('.chart');
await el.screenshot({ path: 'chart.png' });

// Screenshot as buffer
const buffer = await page.screenshot({ encoding: 'binary' });

// PDF (Chromium only, requires headless)
await page.pdf({
  path: 'page.pdf',
  format: 'A4',
  printBackground: true,
  margin: { top: '1cm', right: '1cm', bottom: '1cm', left: '1cm' },
});
```

## Multiple Pages and Tabs

```javascript
// Open new page
const page2 = await browser.newPage();
await page2.goto('https://example.com');

// Handle popup / new tab
const [newPage] = await Promise.all([
  new Promise((resolve) => browser.once('targetcreated', async (target) => {
    resolve(await target.page());
  })),
  page.click('a[target="_blank"]'),
]);
await newPage.waitForNavigation();

// List all pages
const pages = await browser.pages();

// Close page
await page2.close();
```

## Frames

```javascript
// Get frame by name or URL
const frame = page.frames().find((f) => f.name() === 'my-frame');
const frame = page.frames().find((f) => f.url().includes('embed'));

// Interact within frame
const frame = await page.waitForFrame((f) => f.url().includes('iframe-content'));
await frame.click('button.submit');
const text = await frame.$eval('.title', (el) => el.textContent);

// Content frame from element handle
const handle = await page.$('iframe#widget');
const frame = await handle.contentFrame();
await frame.type('#input', 'hello');
```

## File Upload

```javascript
const fileInput = await page.$('input[type="file"]');
await fileInput.uploadFile('./test.pdf');
await fileInput.uploadFile('./file1.pdf', './file2.pdf');     // multiple files
```

## File Download

```javascript
import path from 'node:path';

const downloadPath = path.resolve('./downloads');
const cdp = await page.createCDPSession();
await cdp.send('Page.setDownloadBehavior', {
  behavior: 'allow',
  downloadPath,
});

await page.click('#download-btn');
// File lands in downloadPath
```

## Cookies and Storage

```javascript
// Set cookies
await page.setCookie({
  name: 'session',
  value: 'abc123',
  domain: 'example.com',
});

// Get cookies
const cookies = await page.cookies();

// Clear cookies
await page.deleteCookie({ name: 'session' });

// Local storage
await page.evaluate(() => localStorage.setItem('key', 'value'));
const val = await page.evaluate(() => localStorage.getItem('key'));
await page.evaluate(() => localStorage.clear());
```

## Dialogs (alert, confirm, prompt)

```javascript
page.on('dialog', async (dialog) => {
  console.log(dialog.type(), dialog.message());
  await dialog.accept('answer');        // or dialog.dismiss()
});

await page.click('#trigger-alert');
```

## Device Emulation

```javascript
import puppeteer, { KnownDevices } from 'puppeteer';

const iPhone = KnownDevices['iPhone 15 Pro'];
await page.emulate(iPhone);

// Manual viewport + user agent
await page.setViewport({ width: 375, height: 812, isMobile: true, hasTouch: true });
await page.setUserAgent('Mozilla/5.0 (iPhone; CPU iPhone OS 17_0 like Mac OS X)...');

// Geolocation
await page.setGeolocation({ latitude: 40.7128, longitude: -74.0060 });

// Permissions
const context = browser.defaultBrowserContext();
await context.overridePermissions('https://example.com', ['geolocation']);
```

## Browser Contexts (Incognito)

```javascript
const context = await browser.createBrowserContext();
const page = await context.newPage();
await page.goto('https://example.com');
// Isolated cookies, storage, cache
await context.close();
```

## Integration with Jest

```javascript
// jest.config.js — set longer timeout
// { testTimeout: 30000 }

import puppeteer from 'puppeteer';

describe('Login', () => {
  let browser, page;

  beforeAll(async () => {
    browser = await puppeteer.launch();
    page = await browser.newPage();
  });

  afterAll(async () => {
    await browser.close();
  });

  beforeEach(async () => {
    await page.goto('http://localhost:3000/login');
  });

  test('valid login redirects to dashboard', async () => {
    await page.type('#email', 'user@test.com');
    await page.type('#password', 'password');
    await Promise.all([
      page.waitForNavigation(),
      page.click('#submit'),
    ]);
    expect(page.url()).toContain('/dashboard');
  });

  test('invalid login shows error', async () => {
    await page.type('#email', 'bad@test.com');
    await page.type('#password', 'wrong');
    await page.click('#submit');
    await page.waitForSelector('.error');
    const msg = await page.$eval('.error', (el) => el.textContent);
    expect(msg).toMatch(/invalid/i);
  });
});
```

## Integration with Mocha

```javascript
import puppeteer from 'puppeteer';
import assert from 'node:assert';

describe('Homepage', function () {
  this.timeout(30000);
  let browser, page;

  before(async () => {
    browser = await puppeteer.launch();
    page = await browser.newPage();
  });

  after(async () => {
    await browser.close();
  });

  it('should have correct title', async () => {
    await page.goto('http://localhost:3000');
    const title = await page.title();
    assert.strictEqual(title, 'My App');
  });
});
```

## Common Patterns

### Wait for SPA navigation

```javascript
await Promise.all([
  page.waitForNavigation({ waitUntil: 'networkidle0' }),
  page.click('a.nav-link'),
]);
```

### Scroll to bottom (infinite scroll)

```javascript
await page.evaluate(async () => {
  await new Promise((resolve) => {
    let totalHeight = 0;
    const distance = 200;
    const timer = setInterval(() => {
      window.scrollBy(0, distance);
      totalHeight += distance;
      if (totalHeight >= document.body.scrollHeight) {
        clearInterval(timer);
        resolve();
      }
    }, 100);
  });
});
```

### Extract table data

```javascript
const rows = await page.$$eval('table tbody tr', (trs) =>
  trs.map((tr) =>
    [...tr.querySelectorAll('td')].map((td) => td.textContent.trim())
  )
);
```

### Retry on failure

```javascript
async function retry(fn, attempts = 3) {
  for (let i = 0; i < attempts; i++) {
    try { return await fn(); }
    catch (e) { if (i === attempts - 1) throw e; }
  }
}

await retry(async () => {
  await page.click('.flaky-button');
  await page.waitForSelector('.success', { timeout: 3000 });
});
```

## Running Headless in CI

```bash
# Docker / CI — use --no-sandbox
node -e "
  import puppeteer from 'puppeteer';
  const browser = await puppeteer.launch({ args: ['--no-sandbox', '--disable-setuid-sandbox'] });
  // ...
"
```

## Tips

- Use the Locator API (`page.locator()`) over `page.$()` — it auto-waits and retries
- Always `await browser.close()` in cleanup to avoid zombie Chrome processes
- Use `waitUntil: 'networkidle0'` for SPAs; `'domcontentloaded'` for server-rendered pages
- Wrap `page.click()` + `page.waitForNavigation()` in `Promise.all()` to avoid race conditions
- Use `page.setRequestInterception(true)` to block images/fonts for faster test runs
- Use browser contexts (`browser.createBrowserContext()`) for isolated parallel tests
- Set `defaultViewport: null` to use the full window size in headed mode
- In Docker/CI, always pass `--no-sandbox` and `--disable-setuid-sandbox` launch args
- Puppeteer downloads its own Chrome — use `puppeteer-core` if you want to control the browser binary
- Use `page.waitForNetworkIdle()` instead of fixed `setTimeout` for dynamic content
