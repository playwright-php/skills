# Playwright PHP Gotchas

Mistakes agents and developers make with Playwright PHP 1.7, with the fix for each.

## Contents

- [JavaScript habits](#javascript-habits)
- [Locators](#locators)
- [Assertions](#assertions)
- [Waiting](#waiting)
- [Browsers and configuration in tests](#browsers-and-configuration-in-tests)
- [Long-running processes](#long-running-processes)
- [Installation and environment](#installation-and-environment)

## JavaScript habits

Playwright PHP mirrors the Playwright API in PHP syntax. JavaScript translated line by line fails: write the PHP form from the start.

```php
// WRONG: JavaScript syntax and Node test runner habits
await page.goto('/login');
await page.getByRole('button', { name: 'Sign in' }).click();
test('login works', async ({ page }) => { /* ... */ });

// RIGHT: blocking PHP calls, array options, PHPUnit methods
$this->page->goto('http://localhost:8000/login');
$this->page->getByRole('button', ['name' => 'Sign in'])->click();
public function testLoginWorks(): void { /* ... */ }
```

```php
// WRONG: keyboard and mouse are not properties
$page->keyboard->press('Escape');

// RIGHT
$page->keyboard()->press('Escape');
```

There is no `playwright.config.ts`, no `npx playwright test` and no `@playwright/test` fixture in a PHP project: configuration lives in `PlaywrightConfig`, tests run with `vendor/bin/phpunit`.

## Locators

### Strict mode violation

An action on a locator that matches several elements throws instead of picking one.

```php
// WRONG: three "Edit" buttons on the page
$page->getByRole('button', ['name' => 'Edit'])->click();

// RIGHT: scope to the row first
$page->getByRole('row')->filter(['hasText' => 'Invoice 42'])
    ->getByRole('button', ['name' => 'Edit'])
    ->click();
```

Reach for `first()`, `last()` or `nth()` only when the order itself is what matters.

Assertions are strict too: `expect()` on a locator that matches several elements fails at once with the same violation, without waiting for the timeout. `toHaveCount()` and `toHaveText()` with a list of texts check every match by design.

### Fragile selectors

```php
// WRONG: breaks with the next CSS refactor
$page->locator('div.card > div:nth-child(2) .btn-primary')->click();

// RIGHT: what the user sees
$page->getByRole('button', ['name' => 'Add to cart'])->click();
```

When no role, label or text identifies the element, add a `data-testid` attribute and use `getByTestId()`.

### Partial text by default

`getByText('Save')` also matches "Save draft". Pass `['exact' => true]` for an exact match, or a `Playwright\Regex` on a page: `$page->getByText(new Regex('/^Save$/'))`. On a locator, `getBy*()` methods take strings only.

## Assertions

### `toHaveURL()` takes a URL, a path or a `Regex`, never a glob

A string is compared with the complete page URL. A relative path is resolved against the context's `baseURL` first, so it matches only when the context has one. For a pattern, pass a `Playwright\Regex`, which must match the full URL.

```php
use Playwright\Regex;

// WRONG: a glob is compared as a literal string
$this->expect($this->page)->toHaveURL('**/dashboard');

// WRONG without a baseURL on the context: nothing to resolve the path against
$this->expect($this->page)->toHaveURL('/dashboard');

// RIGHT: the complete URL, or a pattern on the full URL
$this->expect($this->page)->toHaveURL('http://localhost:8000/dashboard');
$this->expect($this->page)->toHaveURL(new Regex('/\/orders\/\d+$/'));
```

`waitForURL()` is the method that takes a glob (`'**/dashboard'`). `toHaveTitle()` compares the exact title.

### `toHaveText()` matches the whole text

`toHaveText('Saved')` fails for "Saved 3 items". Both texts are compared with whitespace normalized.

```php
// WRONG: the status reads "Order 42 confirmed"
$this->expect($status)->toHaveText('confirmed');

// RIGHT: a part of the text, the whole text, or a pattern
$this->expect($status)->toContainText('confirmed');
$this->expect($status)->toHaveText('Order 42 confirmed');
$this->expect($status)->toHaveText(new Regex('/^Order \d+ confirmed$/'));
```

`toHaveExactText()` compares the raw text, whitespace included. On a locator matching several elements, pass a list to `toHaveText()`, one string or `Regex` per element in order: `toHaveText(['Cart', new Regex('/^\d+ items$/')])`.

### Checking state without waiting

```php
// WRONG: reads the state once, fails while the element is still rendering
self::assertTrue($this->page->getByRole('alert')->isVisible());

// RIGHT: polls for up to 5 seconds
$this->expect($this->page->getByRole('alert'))->toBeVisible();
```

### The `expect()` function inside a test

The `Playwright\Testing\expect()` function works anywhere, but inside a `PlaywrightTestCase` it does not add to PHPUnit's assertion count, so a test made only of such checks can be reported as risky. It also skips trace groups and per-test screenshot baselines. Call `$this->expect()` in tests.

A failed assertion throws `Playwright\Assertions\Failure\AssertionException`, which PHPUnit lists as an error rather than a failure. Its message carries the expected and actual values.

## Waiting

### Fixed pauses

```php
// WRONG
$page->getByRole('button', ['name' => 'Search'])->click();
sleep(2);
self::assertSame(10, $page->getByRole('listitem')->count());

// RIGHT
$page->getByRole('button', ['name' => 'Search'])->click();
$this->expect($page->getByRole('listitem'))->toHaveCount(10);
```

### Waiting for an event that already happened

PHP runs one call at a time: `waitForResponse()` or `waitForRequest()` called after `click()` can miss a fast response and time out. Pass the trigger as their `action` option, see [Wait for a response](patterns.md#wait-for-a-response). `waitForPopup()` takes the triggering action as a callable for the same reason.

### Raising every timeout

Actions and navigations wait up to 30 seconds (`PlaywrightConfig::timeoutMs`), assertions 5 seconds. Raise one slow assertion with `withTimeout()`, or one page with `setDefaultTimeout()`, instead of the global value: a long global timeout turns every real failure into a slow one.

`waitForLoadState('networkidle')` waits for a quiet network, which polling, analytics and websockets can delay indefinitely. Wait for the element or the URL the test needs.

## Browsers and configuration in tests

### `PlaywrightTestCase` launches Chromium

The trait always launches Chromium, and its default configuration ignores `PW_*` environment variables. `withBrowser()` and `PW_BROWSER` are read into the configuration, yet the launched browser is always the one of the builder method called. To test Firefox or WebKit, launch the browser yourself:

```php
use Playwright\PlaywrightFactory;

$playwright = PlaywrightFactory::create();
$browser = $playwright->firefox()->launch();
```

### Watching a test run

`PlaywrightTestCase` calls `setUpPlaywright()` without arguments. To see the browser while debugging, use the trait directly and pass a configuration built from the environment:

```php
use PHPUnit\Framework\TestCase;
use Playwright\Configuration\PlaywrightConfigBuilder;
use Playwright\Testing\PlaywrightTestCaseTrait;

final class CheckoutTest extends TestCase
{
    use PlaywrightTestCaseTrait;

    protected function setUp(): void
    {
        parent::setUp();
        $this->setUpPlaywright(customConfig: PlaywrightConfigBuilder::fromEnv()->build());
    }

    protected function tearDown(): void
    {
        $this->tearDownPlaywright();
        parent::tearDown();
    }
}
```

Then run `PW_HEADLESS=false PW_SLOWMO_MS=250 vendor/bin/phpunit --filter testCheckout`. A custom configuration launches a browser per test: keep it for debugging sessions. For a failure in CI, set `PW_TRACE=1` and open `test-failures/<test>.zip` in the [Playwright Trace Viewer](https://trace.playwright.dev).

### Two classes named `PlaywrightTestCase`

`Playwright\Testing\PlaywrightTestCase` comes with the core library and opens any URL. `Playwright\Symfony\Test\PlaywrightTestCase` comes with `playwright-php/playwright-symfony` and runs the Symfony kernel in the test process. Check the `use` line before applying an example written for the other one.

### Relative storage state paths

`loadStorageState()` and `saveStorageState()` run in PHP, but the `storageState` context option is read by the Node.js server, whose working directory may differ. Pass absolute paths, built from `__DIR__` or `dirname()`.

## Long-running processes

`Playwright::chromium()` launches a new browser on every call and returns its context. `$context->close()` closes the context only: the browser stays open until the PHP process ends, when the shared client shuts down. A script that runs once does not notice. A Messenger worker, a daemon or a loop that calls the shortcut for each job piles up one browser per call.

```php
// WRONG in a worker: one more browser per message
public function __invoke(RenderInvoice $message): void
{
    $context = Playwright::chromium();
    // ...
    $context->close();
}

// RIGHT: one client and one browser for the process, one context per job
use Playwright\Browser\BrowserInterface;
use Playwright\PlaywrightFactory;

final class InvoiceRenderer
{
    private ?BrowserInterface $browser = null;

    public function render(string $html): string
    {
        $this->browser ??= PlaywrightFactory::create()->chromium()->launch();
        $context = $this->browser->newContext();

        try {
            $page = $context->newPage();
            $page->setContent($html);

            return $page->pdfContent(['format' => 'A4']);
        } finally {
            $context->close();
        }
    }
}
```

Close the browser with `$browser->close()` when the process stops.

## Installation and environment

| Symptom | Cause and fix |
|---|---|
| Every test is skipped with "Node.js executable not found" | The trait looks for `node` on the `PATH` and skips the test when it is missing. Install Node.js 20+ where the tests run; in CI, a green run made of skipped tests hides the problem. |
| `NodeVersionTooLowException` | Node.js is older than 20. Upgrade it. |
| "Executable doesn't exist" or `MissingDependencyException` at launch | Browsers are not downloaded: `vendor/bin/playwright-install chromium`, adding `--with-deps` on a fresh Linux machine. |
| Browsers download on every CI run | Cache `~/.cache/ms-playwright`, or set `PLAYWRIGHT_BROWSERS_PATH` to the same directory at install time and at run time. |
| `InvalidArgumentException: Unsupported launch option(s)` | `Playwright::chromium()` accepts only `headless`, `slowMo`, `args` and `context`. Build a `PlaywrightConfig` for anything else. |
