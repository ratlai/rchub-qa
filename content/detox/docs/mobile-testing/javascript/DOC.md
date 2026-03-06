---
name: mobile-testing
description: "Detox gray-box E2E testing for React Native apps - matchers, actions, expectations, device control, synchronization, and CI integration"
metadata:
  languages: "javascript"
  versions: "20.47.0"
  revision: 1
  updated-on: "2026-03-06"
  source: community
  tags: "detox,testing,react-native,mobile,e2e,ios,android,automation"
---

# Detox React Native Mobile Testing Guidelines

## Installation

```bash
npm install -D detox
npm install -g detox-cli            # global CLI (optional)

# iOS: install applesimutils
brew tap wix/brew
brew install applesimutils
```

## Quick Start

```bash
detox init                           # creates .detoxrc.js and e2e/ folder
detox build --configuration ios.sim.debug
detox test --configuration ios.sim.debug
```

```javascript
// e2e/login.test.js
describe('Login', () => {
  beforeAll(async () => {
    await device.launchApp();
  });

  beforeEach(async () => {
    await device.reloadReactNative();
  });

  it('should login successfully', async () => {
    await element(by.id('email-input')).typeText('user@test.com');
    await element(by.id('password-input')).typeText('password');
    await element(by.id('login-button')).tap();
    await expect(element(by.id('dashboard-screen'))).toBeVisible();
  });
});
```

## Configuration (.detoxrc.js)

```javascript
/** @type {import('detox').DetoxConfig} */
module.exports = {
  testRunner: {
    args: {
      $0: 'jest',
      config: 'e2e/jest.config.js',
    },
    jest: {
      setupTimeout: 120000,
    },
  },

  apps: {
    'ios.debug': {
      type: 'ios.app',
      binaryPath: 'ios/build/Build/Products/Debug-iphonesimulator/MyApp.app',
      build: 'xcodebuild -workspace ios/MyApp.xcworkspace -scheme MyApp -configuration Debug -sdk iphonesimulator -derivedDataPath ios/build',
    },
    'ios.release': {
      type: 'ios.app',
      binaryPath: 'ios/build/Build/Products/Release-iphonesimulator/MyApp.app',
      build: 'xcodebuild -workspace ios/MyApp.xcworkspace -scheme MyApp -configuration Release -sdk iphonesimulator -derivedDataPath ios/build',
    },
    'android.debug': {
      type: 'android.apk',
      binaryPath: 'android/app/build/outputs/apk/debug/app-debug.apk',
      build: 'cd android && ./gradlew assembleDebug assembleAndroidTest -DtestBuildType=debug',
      reversePorts: [8081],
    },
    'android.release': {
      type: 'android.apk',
      binaryPath: 'android/app/build/outputs/apk/release/app-release.apk',
      build: 'cd android && ./gradlew assembleRelease assembleAndroidTest -DtestBuildType=release',
    },
  },

  devices: {
    simulator: {
      type: 'ios.simulator',
      device: { type: 'iPhone 16' },
    },
    emulator: {
      type: 'android.emulator',
      device: { avdName: 'Pixel_7_API_34' },
    },
  },

  configurations: {
    'ios.sim.debug': {
      device: 'simulator',
      app: 'ios.debug',
    },
    'ios.sim.release': {
      device: 'simulator',
      app: 'ios.release',
    },
    'android.emu.debug': {
      device: 'emulator',
      app: 'android.debug',
    },
    'android.emu.release': {
      device: 'emulator',
      app: 'android.release',
    },
  },
};
```

## Jest Config (e2e/jest.config.js)

```javascript
/** @type {import('@jest/types').Config.InitialOptions} */
module.exports = {
  rootDir: '..',
  testMatch: ['<rootDir>/e2e/**/*.test.js'],
  testTimeout: 120000,
  maxWorkers: 1,
  globalSetup: 'detox/runners/jest/globalSetup',
  globalTeardown: 'detox/runners/jest/globalTeardown',
  reporters: ['detox/runners/jest/reporter'],
  testEnvironment: 'detox/runners/jest/testEnvironment',
  verbose: true,
};
```

## Matchers (Selecting Elements)

```javascript
// By testID (preferred — set via testID prop in React Native)
element(by.id('submit-button'));

// By text
element(by.text('Sign In'));
element(by.text('Sign In').withAncestor(by.id('login-form')));
element(by.text('Sign In').withDescendant(by.id('icon')));

// By label (accessibility label)
element(by.label('Submit order'));

// By type (native view type)
element(by.type('RCTTextInput'));               // iOS
element(by.type('android.widget.EditText'));    // Android

// By traits (iOS accessibility traits)
element(by.traits(['button']));

// Combining matchers
element(by.id('item').and(by.text('Apple')));

// Index (when multiple matches)
element(by.id('item')).atIndex(0);
element(by.id('item')).atIndex(2);
```

## Actions

```javascript
const el = element(by.id('my-element'));

// Tap
await el.tap();
await el.tap({ x: 10, y: 20 });                // tap at point
await el.longPress();
await el.longPress(2000);                       // duration in ms
await el.multiTap(3);                           // triple tap
await el.tapBackspaceKey();
await el.tapReturnKey();

// Text input
await el.typeText('Hello World');
await el.replaceText('New Text');               // replaces without typing animation
await el.clearText();

// Scroll
await el.scroll(200, 'down');                   // pixels, direction
await el.scroll(100, 'up');
await el.scroll(150, 'right');
await el.scrollTo('bottom');
await el.scrollTo('top');
await el.scrollTo('left');
await el.scrollTo('right');

// Swipe
await el.swipe('left');
await el.swipe('right', 'fast');
await el.swipe('up', 'slow', 0.75);            // direction, speed, normalizedOffset

// Pinch (iOS)
await el.pinch(1.5, 'slow', 0);                // scale, speed, angle
await el.pinch(0.5, 'fast', 0);                // pinch out

// Adjust slider
await element(by.id('slider')).adjustSliderToPosition(0.75);

// Set date picker (iOS)
await element(by.id('date-picker')).setDatePickerDate('2026-03-06', 'yyyy-MM-dd');

// Set column value (picker)
await element(by.id('picker')).setColumnToValue(0, 'Option A');

// Get attributes
const attrs = await el.getAttributes();
// attrs.text, attrs.label, attrs.value, attrs.visible, attrs.enabled, etc.
```

## Expectations (Assertions)

```javascript
// Visibility
await expect(element(by.id('welcome'))).toBeVisible();
await expect(element(by.id('spinner'))).not.toBeVisible();
await expect(element(by.id('welcome'))).toBeVisible(75);   // at least 75% visible

// Existence (in view hierarchy, even if offscreen)
await expect(element(by.id('item'))).toExist();
await expect(element(by.id('deleted-item'))).not.toExist();

// Text
await expect(element(by.id('title'))).toHaveText('Welcome');
await expect(element(by.id('title'))).not.toHaveText('Goodbye');

// Label (accessibility)
await expect(element(by.id('icon'))).toHaveLabel('Settings');

// ID
await expect(element(by.text('Submit'))).toHaveId('submit-btn');

// Value (sliders, inputs)
await expect(element(by.id('slider'))).toHaveValue('0.5');

// Toggle
await expect(element(by.id('switch'))).toHaveToggleValue(true);

// Focused
await expect(element(by.id('email-input'))).toBeFocused();
```

## Device API

```javascript
// Launch and lifecycle
await device.launchApp();
await device.launchApp({ newInstance: true });
await device.launchApp({ delete: true });           // fresh install
await device.launchApp({
  permissions: { notifications: 'YES', camera: 'YES', photos: 'YES' },
});
await device.launchApp({ url: 'myapp://dashboard' });  // deep link
await device.launchApp({
  userNotification: {
    trigger: { type: 'push' },
    title: 'New message',
    body: 'Hello!',
    payload: { screen: 'chat' },
  },
});

await device.reloadReactNative();
await device.terminateApp();
await device.installApp();
await device.uninstallApp();

// Device actions
await device.sendToHome();
await device.pressBack();                            // Android back button

// Biometrics (iOS)
await device.setBiometricEnrollment(true);
await device.matchFace();                            // Face ID success
await device.unmatchFace();                          // Face ID failure
await device.matchFinger();                          // Touch ID success
await device.unmatchFinger();                        // Touch ID failure

// Orientation
await device.setOrientation('landscape');
await device.setOrientation('portrait');

// Location
await device.setLocation(40.7128, -74.0060);

// URL scheme / deep links
await device.openURL({ url: 'myapp://profile/123' });

// Shake
await device.shake();

// Status bar (iOS)
await device.setStatusBar({ time: '9:41', batteryLevel: '100' });

// Get device info
const name = device.name;
const id = device.id;
const platform = device.getPlatform();               // 'ios' | 'android'
```

## Synchronization

Detox automatically synchronizes with the app — it waits for animations, network requests, and timers to complete before proceeding. Override when needed:

```javascript
// Disable sync (for long animations, looping timers, etc.)
await device.disableSynchronization();
await element(by.id('animated-item')).tap();
await device.enableSynchronization();

// Wait for element with timeout
await waitFor(element(by.id('loaded')))
  .toBeVisible()
  .withTimeout(10000);

// Wait while scrolling
await waitFor(element(by.id('item-42')))
  .toBeVisible()
  .whileElement(by.id('scroll-view'))
  .scroll(100, 'down');

// Wait for not visible
await waitFor(element(by.id('splash')))
  .not.toBeVisible()
  .withTimeout(5000);

// Wait for existence
await waitFor(element(by.text('Success')))
  .toExist()
  .withTimeout(10000);
```

## Screenshots and Artifacts

```javascript
// Take screenshot
await device.takeScreenshot('after-login');

// Artifacts are saved automatically on failure when configured:
// detox test --artifacts-location ./e2e/artifacts --record-logs all --take-screenshots failing
```

```bash
detox test --artifacts-location ./artifacts \
  --record-logs all \
  --take-screenshots failing \
  --record-videos failing
```

## Common Patterns

### Login flow with testIDs

```jsx
// React Native component — add testID props
<TextInput testID="email-input" placeholder="Email" />
<TextInput testID="password-input" placeholder="Password" secureTextEntry />
<TouchableOpacity testID="login-button">
  <Text>Sign In</Text>
</TouchableOpacity>
```

```javascript
// e2e/login.test.js
describe('Login', () => {
  beforeAll(async () => {
    await device.launchApp({ newInstance: true });
  });

  it('should login and see dashboard', async () => {
    await element(by.id('email-input')).typeText('user@test.com');
    await element(by.id('password-input')).typeText('password');
    await element(by.id('login-button')).tap();
    await waitFor(element(by.id('dashboard-screen')))
      .toBeVisible()
      .withTimeout(5000);
  });
});
```

### Scroll to find element in FlatList

```javascript
await waitFor(element(by.id('item-50')))
  .toBeVisible()
  .whileElement(by.id('flat-list'))
  .scroll(200, 'down');
```

### Pull to refresh

```javascript
await element(by.id('scroll-view')).swipe('down', 'fast', 0.5, 0.5, 0.2);
await waitFor(element(by.id('refreshed-content')))
  .toBeVisible()
  .withTimeout(5000);
```

### Navigate tabs

```javascript
await element(by.id('tab-profile')).tap();
await expect(element(by.id('profile-screen'))).toBeVisible();

await element(by.id('tab-settings')).tap();
await expect(element(by.id('settings-screen'))).toBeVisible();
```

### Handle system dialogs (permissions)

```javascript
// Grant at launch
await device.launchApp({
  permissions: { notifications: 'YES', location: 'always', camera: 'YES' },
});

// Or handle via system dialog API (iOS)
await systemDialog.accept();       // tap "Allow"
await systemDialog.deny();         // tap "Don't Allow"
```

### Test deep links

```javascript
it('should open profile via deep link', async () => {
  await device.launchApp({
    newInstance: true,
    url: 'myapp://profile/42',
  });
  await expect(element(by.id('profile-screen'))).toBeVisible();
  await expect(element(by.id('user-id'))).toHaveText('42');
});
```

### Dismiss keyboard

```javascript
await element(by.id('email-input')).typeText('user@test.com\n');
// Or tap outside
await element(by.id('container')).tap();
```

## Running Tests

```bash
# Build
detox build --configuration ios.sim.debug
detox build --configuration android.emu.debug

# Run all
detox test --configuration ios.sim.debug

# Run specific file
detox test --configuration ios.sim.debug e2e/login.test.js

# Run with Jest grep
detox test --configuration ios.sim.debug --grep "login"

# Headless (CI)
detox test --configuration ios.sim.release --headless

# Retry failures
detox test --configuration ios.sim.debug --retries 2

# Cleanup (reset simulators)
detox reset-lock-file
```

## CI Integration

```yaml
# GitHub Actions example
- name: Install macOS dependencies
  run: |
    brew tap wix/brew
    brew install applesimutils

- name: Build for Detox
  run: detox build --configuration ios.sim.release

- name: Run Detox tests
  run: detox test --configuration ios.sim.release --headless --retries 2 --artifacts-location ./artifacts --record-logs failing --take-screenshots failing
```

## Tips

- Always use `testID` props on React Native components — it's the most reliable matcher
- Use `replaceText()` over `typeText()` when the typing animation is not needed — it's faster
- Use `waitFor(...).toBeVisible().withTimeout()` instead of hardcoded delays
- Use `device.launchApp({ delete: true })` for a clean-state test when testing onboarding
- Disable synchronization only for long-running animations or looping timers — re-enable immediately after
- Use `whileElement().scroll()` to find items in long FlatLists — avoids manual scroll loops
- Use `device.reloadReactNative()` in `beforeEach` to reset JS state between tests
- Grant permissions at launch via `device.launchApp({ permissions: {...} })` rather than handling system dialogs
- Build the release configuration for CI — debug builds include the React Native dev menu which can interfere with tests
- Use `--retries 2` in CI to handle occasional simulator flakiness
