# Playwright PHP for Symfony Gotchas

Mistakes with `playwright-php/playwright-symfony` 0.13, with the fix for each.

## Contents

- [Two classes named `PlaywrightTestCase`](#two-classes-named-playwrighttestcase)
- [The `expect()` function instead of `$this->expect()`](#the-expect-function-instead-of-this-expect)
- [Page helpers that do not wait](#page-helpers-that-do-not-wait)
- [Routes go through `fallback()`](#routes-go-through-fallback)
- [Browser settings in YAML do not change the test browser](#browser-settings-in-yaml-do-not-change-the-test-browser)
- [Requests that never reach the kernel](#requests-that-never-reach-the-kernel)
- [A service replaced too late](#a-service-replaced-too-late)
- [Application exceptions become error pages](#application-exceptions-become-error-pages)
- [Snapshots with a request header](#snapshots-with-a-request-header)
- [Files uploaded with `fetch()`](#files-uploaded-with-fetch)
- [Assets missing in the browser](#assets-missing-in-the-browser)
- [Upgrading from 0.9 or earlier](#upgrading-from-09-or-earlier)

## Two classes named `PlaywrightTestCase`

```php
// WRONG for a Symfony app: the core class, no kernel, no loginUser(), needs a web server
use Playwright\Testing\PlaywrightTestCase;

// RIGHT: the bridge, kernel in process, WebTestCase assertions
use Playwright\Symfony\Test\PlaywrightTestCase;
```

The bridge has no `$this->page` property: use `$this->visit()` and `$this->getPage()`.

## The `expect()` function instead of `$this->expect()`

The `Playwright\Testing\expect()` function waits like the method, but it does not add to PHPUnit's assertion count: a test made only of such checks is reported as risky. It also skips the trace groups of the test.

```php
// WRONG: risky test, no trace group
use function Playwright\Testing\expect;

expect($page->getByRole('status'))->toHaveText('Saved');

// RIGHT
$this->expect($page->getByRole('status'))->toHaveText('Saved');
```

## Page helpers that do not wait

`assertPageContains()` and `assertPageNotContains()` read the page source once. Right after a click or a form submission handled by JavaScript, they check the page before it updates.

```php
// WRONG: the toast may not be rendered yet
$page->getByRole('button', ['name' => 'Save'])->click();
$this->assertPageContains('Saved');

// RIGHT: polls until the text appears
$page->getByRole('button', ['name' => 'Save'])->click();
$this->expect($page->getByRole('status'))->toHaveText('Saved');
```

`assertSelectorVisible()`, `assertSelectorHidden()` and Symfony's DOM assertions (`assertSelectorTextContains()`, `assertSelectorExists()`, `assertPageTitleSame()`...) retry until the condition holds, for up to `getDomAssertionTimeout()` milliseconds, 5000 by default. Override that static method to change the timeout for a test class.

## Routes go through `fallback()`

Test routes run before the kernel route. Inside a handler, `fallback()` hands the request to the next handler (the kernel for intercepted hosts); `continue()` sends it to the real network.

```php
// WRONG: the request leaves for the network and never reaches the kernel
$page->route('**/api/cart', static fn (RouteInterface $route) => $route->continue());

// RIGHT
$page->route('**/api/cart', static fn (RouteInterface $route) => $route->fallback());
```

## Browser settings in YAML do not change the test browser

`PlaywrightTestCase` launches its browser from `PLAYWRIGHT_BROWSER`, `PLAYWRIGHT_HEADLESS` and `PLAYWRIGHT_CHANNEL` unless `test_browser` names an entry of `browsers:`. Two settings, two uses:

| Setting | Selects |
|---|---|
| `test_browser` | The `browsers` entry `PlaywrightTestCase` launches, with the environment variables on top |
| `default_browser` | The browser context service exposed as `playwright.browser`, for application code |

```yaml
# config/packages/playwright.yaml
when@test:
    playwright:
        test_browser: default
        browsers:
            default:
                type: chromium
                headless: true
```

The bridge reads `PLAYWRIGHT_*` names. The core library's `PW_HEADLESS` or `PW_BROWSER` do not affect it; `PW_CHANNEL` and `PW_WS_ENDPOINT` serve as fallbacks.

## Requests that never reach the kernel

The application answers only for hosts in `intercepted_hosts`. A link or a `fetch()` to another host, such as `app.test` or a port-specific entry missing from the list, goes to the real network and fails or reaches another server. Add the host, with its port when the list should match only that port. `visit()` refuses an absolute URL whose host is not intercepted.

## A service replaced too late

Symfony refuses to replace a service that is already initialized. Replace it before the first `visit()`:

```php
// WRONG: the first visit already built the gateway
$this->visit('/checkout');
static::getContainer()->set(PaymentGateway::class, new FakePaymentGateway());

// RIGHT
$gateway = $this->replaceService(PaymentGateway::class, new FakePaymentGateway());
$this->visit('/checkout');
```

## Application exceptions become error pages

By default an exception in a controller becomes an error response, and the test fails later on a missing element. Call `static::getPlaywrightClient()->catchExceptions(false)` while investigating, to get the exception and its stack trace in the test output.

## Snapshots with a request header

In the `test` environment, every main response gets an `X-Playwright-Symfony-Request` header with a unique ID, in `WebTestCase` tests too. Leave it out of response snapshots, or they change on every run.

## Files uploaded with `fetch()`

A multipart upload sent by JavaScript (`fetch()` or an asynchronous `XMLHttpRequest`) to the base URL's origin can reach the application without its file content. Call `static::getPlaywrightClient()->enableUploadBuffering()` before visiting the page, and keep the fixtures small: the browser reads the whole body into memory. Native form submissions are outside its scope.

## Assets missing in the browser

A page without CSS or JavaScript points to the assets: AssetMapper works out of the box, Webpack Encore needs `npm run build` before the suite, and other static directories need an entry in `playwright.assets.prefixes`.

## Upgrading from 0.9 or earlier

0.10 removed the `$client`, `$browser`, `$baseUrl` and magic `$page` properties, moved the parent class from `KernelTestCase` to `WebTestCase`, dropped the `PLAYWRIGHT_E2E` flag and made popup following opt-in. Rewrite `$this->page` as `$this->getPage()` and select browser tests with a PHPUnit group.
