---
name: playwright-php-symfony
description: 'Playwright PHP for Symfony (playwright-php/playwright-symfony): real-browser tests with the kernel in the same process. Use for PlaywrightTestCase, visit(), $this->expect(), loginUser(), intercepted hosts, the profiler in browser tests and PLAYWRIGHT_BROWSER.'
license: MIT
metadata:
  author: Simon André
  url: https://smnandre.dev
---

# Playwright PHP for Symfony

`playwright-php/playwright-symfony` runs Symfony end-to-end tests in a real browser, served straight from the test kernel. The browser's requests to intercepted hosts are converted into Symfony requests and handled by the test kernel, in the PHPUnit process; JavaScript, CSS, cookies and storage stay in the browser.

The result reads like a `WebTestCase` with a real browser: `self::assertResponseIsSuccessful()`, the test container and the profiler work, and the page is the regular Playwright PHP page (load the **playwright-php** skill for its API).

## Check the project

Run `composer show --locked playwright-php/playwright-symfony`. These skills follow 0.13, which requires Playwright PHP 1.6+, Symfony 6.4, 7.x or 8.x, PHP 8.2+ and Node.js 20+. The package is before 1.0 and its API changes between minor versions: on another version, check the APIs you use against `vendor/playwright-php/playwright-symfony/src`.

## Install

```bash
composer require --dev playwright-php/playwright-symfony
vendor/bin/playwright-install chromium
```

```php
// config/bundles.php
return [
    // ...
    Playwright\Symfony\PlaywrightSymfonyBundle::class => ['test' => true],
];
```

The bundle works without configuration: it intercepts `localhost`, `127.0.0.1` and `testapp.local`, and `visit()` resolves paths against `http://localhost`. See [the configuration reference](references/api.md#configuration) to change them.

## Write a test

```php
namespace App\Tests\E2E;

use App\Controller\CartController;
use PHPUnit\Framework\Attributes\CoversClass;
use PHPUnit\Framework\Attributes\Group;
use Playwright\Symfony\Test\PlaywrightTestCase;

#[CoversClass(CartController::class)]
#[Group('e2e')]
final class CartTest extends PlaywrightTestCase
{
    public function testAddedProductAppearsInTheCart(): void
    {
        $page = $this->visit('/products/blue-mug');
        self::assertResponseIsSuccessful();

        $page->getByRole('button', ['name' => 'Add to cart'])->click();
        $this->expect($page->getByRole('status'))->toHaveText('Added to your cart');

        $page->getByRole('link', ['name' => 'Cart'])->click();
        $this->expect($page->getByTestId('cart-total'))->toHaveText('12.00 EUR');
    }
}
```

- Extend `Playwright\Symfony\Test\PlaywrightTestCase`, which extends Symfony's `WebTestCase`. It is a different class from the core `Playwright\Testing\PlaywrightTestCase`.
- `visit('/path')` navigates and returns the page; `getPage()` returns it later in the test. `visit()` also takes an absolute URL on an intercepted host.
- Assert the page with `$this->expect()`: it waits, counts as a PHPUnit assertion and records a trace group when tracing is on. Symfony's response assertions check the last response handled by the kernel; its DOM assertions, such as `assertSelectorTextContains()`, read the browser page and retry for up to 5 seconds.
- The kernel and the browser start on first use (`visit()`, `getPage()` or `getPlaywrightClient()`), so a test can register routes before its first visit. Each test gets a fresh browser context; one browser serves the whole PHPUnit process.

## Sign in

When the login itself is not under test, sign in through the firewall like `KernelBrowser::loginUser()`:

```php
$user = static::getContainer()->get(UserRepository::class)->findOneBy(['email' => 'alice@example.com']);

$this->loginUser($user);              // firewall "main" by default
$page = $this->visit('/account');
$this->expect($page->getByRole('heading', ['level' => 1]))->toHaveText('Your account');
```

`logout('main')` signs out. Keep one test that goes through the login form.

## Inspect the application

Because requests run in the test process, a test can read what the application did:

```php
$this->visit('/checkout');

$response = $this->getLastResponse();                       // Symfony Response
$mailer = static::getContainer()->get(OrderMailer::class);  // test container

$client = static::getPlaywrightClient();
$client->enableProfiler();                                  // next request only
$this->visit('/orders');
$profile = $client->getProfile();
```

To swap a service for a test double, call `$this->replaceService(PaymentGateway::class, $fake)` before the first visit: Symfony refuses to replace a service once it is initialized. The `RequestJournal` service matches a browser response to the kernel request that produced it, see [the API reference](references/api.md#request-journal).

Exceptions thrown by the application are converted to error responses by default. Call `static::getPlaywrightClient()->catchExceptions(false)` to let them fail the test with their own stack trace.

## Run the browser

By default, the browser launched by `PlaywrightTestCase` comes from environment variables:

```bash
vendor/bin/phpunit --group e2e                                   # headless Chromium
PLAYWRIGHT_HEADLESS=false vendor/bin/phpunit --filter testCart   # watch it
PLAYWRIGHT_BROWSER=firefox vendor/bin/phpunit --group e2e        # chromium, firefox or webkit
PLAYWRIGHT_CHANNEL=chrome vendor/bin/phpunit --group e2e         # branded Chrome
```

No web server to start: requests to intercepted hosts stay in the PHPUnit process.

To launch a browser described in `playwright.yaml` instead, name it with `test_browser`; the variables above still override it. That browser can also keep a screenshot and a trace of each failed test, or connect to a remote browser through `ws_endpoint`. See [the configuration reference](references/api.md#configuration).

## Key Principles

**Prefer `$this->expect()` with locators.** It waits, counts as an assertion and reads like the page. `assertPageContains()` reads the page once and does not wait: after a click, it races the browser.

**Sign in through the firewall, test the form once.** `loginUser()` makes most tests start where they matter.

**Stub the outside world.** Hosts outside `intercepted_hosts` go to the real network: route them in the test.

**Keep browser tests in their own group.** They are slower than `WebTestCase` tests: run them with `--group e2e`.

## References

- [`playwright-php/playwright-symfony` on GitHub](https://github.com/playwright-php/playwright-symfony) · [documentation](https://github.com/playwright-php/playwright-symfony/tree/main/docs) · [Packagist](https://packagist.org/packages/playwright-php/playwright-symfony).
- **API** (test case helpers, kernel client, request journal, configuration, environment variables): [references/api.md](references/api.md)
- **Patterns** (database isolation, routes and third parties, several users, assets, mobile viewports, BrowserKit bridge): [references/patterns.md](references/patterns.md)
- **Gotchas** (two test case classes, `expect()` and `$this->expect()`, non-waiting helpers, `fallback()` in routes, browser configuration, service replacement, response headers): [references/gotchas.md](references/gotchas.md)

## See Also

- **playwright-php**: the page, locator and `expect()` API used inside these tests
- **playwright-php-testing**: how to turn a scenario into a reliable test and fix failing ones
