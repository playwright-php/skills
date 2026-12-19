---
name: playwright-php
description: 'Playwright PHP (playwright-php/playwright): Chromium, Firefox and WebKit from PHP with auto-waiting locators and expect(). Use for Playwright::chromium(), pages, getByRole, forms, screenshots, storage state, PlaywrightTestCaseTrait, or choosing a Playwright PHP package.'
license: MIT
metadata:
  author: Simon André
  url: https://smnandre.dev
---

# Playwright PHP

Playwright PHP drives Chromium, Firefox and WebKit from PHP. It is a native PHP implementation of the Playwright API: every call blocks until the browser answers, and a bundled Node.js server talks to the browsers.

The mental model: a browser context holds pages, a page creates locators, and every locator action or `expect()` assertion waits until the element is ready. Write PHP, never translated JavaScript: there is no `await`, options are PHP arrays or typed option objects, and tests are PHPUnit test methods.

## Check the project

Before recommending an API, check the installed version with `composer show --locked playwright-php/playwright`. These skills follow Playwright PHP 1.7. On another minor version, check the APIs you use against the installed source in `vendor/playwright-php/playwright/src`.

The library needs PHP 8.2+, Node.js 20+ and downloaded browsers:

```bash
composer require --dev playwright-php/playwright
vendor/bin/playwright-install chromium
```

## Choose a package

| Need | Package |
|------|---------|
| Scripts, scraping, screenshots, PDF, PHPUnit tests on any site | `playwright-php/playwright` (this skill) |
| Symfony tests with the kernel in the same process, `loginUser()`, profiler access | `playwright-php/playwright-symfony` (**playwright-php-symfony** skill) |
| Behat scenarios in a real browser | [`playwright-php/playwright-behat`](https://github.com/playwright-php/playwright-behat) |
| An existing Mink suite, swapping the driver only | [`playwright-php/playwright-mink`](https://github.com/playwright-php/playwright-mink) |
| axe-core accessibility audits | [`playwright-php/accessibility`](https://github.com/playwright-php/accessibility) |
| Core Web Vitals and performance budgets | [`playwright-php/performance`](https://github.com/playwright-php/performance) |
| Device descriptors for mobile emulation | `playwright-php/devices` (see [Emulate a device](references/patterns.md#emulate-a-device)) |

Every package builds on `playwright-php/playwright`, so the API below applies to all of them. For a package without a skill, read its README on GitHub before writing code.

## Quick Reference

```php
use Playwright\Playwright;

$context = Playwright::chromium();                     // also firefox(), webkit()
$page = $context->newPage();
$page->goto('https://example.com/login');

$page->getByLabel('Email')->fill('alice@example.com');
$page->getByRole('button', ['name' => 'Sign in'])->click();
$page->waitForURL('**/dashboard');

$page->screenshot(__DIR__.'/dashboard.png');
$context->close();                                     // the browser closes with the script
```

`Playwright::chromium()` accepts only `headless`, `slowMo`, `args` and `context` (options for the new browser context, such as `baseURL`, `viewport`, `locale` or `storageState`). Any other key throws `InvalidArgumentException`: use `PlaywrightFactory::create()` with a `PlaywrightConfig` for the rest, see [the configuration reference](references/api.md#configuration).

## Locators

Prefer locators that read like the page a user sees. They wait automatically and are strict: an action on a locator that matches several elements throws.

```php
$page->getByRole('button', ['name' => 'Save']);
$page->getByLabel('Password');
$page->getByPlaceholder('name@example.com');
$page->getByText('Welcome back');
$page->getByTestId('cart-total');                      // when nothing visible identifies it
$page->locator('.product-card');                       // CSS as a last resort
```

Narrow a list instead of picking by index:

```php
$page->getByRole('row')
    ->filter(['hasText' => 'alice@example.com'])
    ->getByRole('button', ['name' => 'Delete'])
    ->click();
```

`Page::getBy*()` accept a string or a `Playwright\Regex` such as `new Regex('/sign in/i')`. The same methods on a `Locator` accept strings only. Full list: [references/api.md](references/api.md#locators).

## Assertions

`expect()` polls until the condition holds or 5 seconds pass, so it replaces every `sleep()` and every manual check of `isVisible()`.

```php
use function Playwright\Testing\expect;

expect($page->getByRole('alert'))->toHaveText('Saved');
expect($page->getByRole('button', ['name' => 'Save']))->toBeEnabled();
expect($page->locator('.spinner'))->toBeHidden();
expect($page)->toHaveURL('https://example.com/dashboard');
expect($page->getByRole('listitem'))->not()->toHaveCount(0);
expect($page->getByText('Report ready'))->withTimeout(15000)->toBeVisible();
```

`toHaveText()` matches the whole text with whitespace normalized: use `toContainText()` for a part of it, `toHaveExactText()` to keep the whitespace. Both `toHaveText()` and `toHaveURL()` also take a `Playwright\Regex`, and `toHaveURL()` resolves a relative path against the context's `baseURL`. See [the gotchas](references/gotchas.md#assertions).

## PHPUnit Tests

Extend `PlaywrightTestCase` for a fresh context and page per test, on a Chromium browser shared by the test run:

```php
use App\Controller\LoginController;
use PHPUnit\Framework\Attributes\CoversClass;
use PHPUnit\Framework\Attributes\Group;
use Playwright\Testing\PlaywrightTestCase;

#[CoversClass(LoginController::class)]
#[Group('e2e')]
final class LoginTest extends PlaywrightTestCase
{
    public function testLoginRedirectsToTheDashboard(): void
    {
        $this->page->goto('http://localhost:8000/login');
        $this->page->getByLabel('Email')->fill('alice@example.com');
        $this->page->getByLabel('Password')->fill('secret');
        $this->page->getByRole('button', ['name' => 'Sign in'])->click();

        $this->expect($this->page)->toHaveURL('http://localhost:8000/dashboard');
    }
}
```

Inside a test, call `$this->expect()`: it counts as a PHPUnit assertion, records a trace group when tracing is on, and stores `toHaveScreenshot()` baselines next to the test file. The trait provides `$this->browser`, `$this->context` and `$this->page`; on failure it saves a screenshot to `test-failures/`, plus a trace when `PW_TRACE=1`. Use `PlaywrightTestCaseTrait` with your own `setUp()` when the test class needs another parent.

## Key Principles

**Locate like a user.** Roles, labels and visible text survive markup refactors; CSS classes and XPath break with them.

**Assert, never sleep.** A fixed pause is either too short on CI or wasted locally; `expect()` and `waitForURL()` wait exactly as long as the state takes.

**One context per test.** Contexts are isolated like incognito windows and cheap to create: never share a context, share the browser.

**Close what you open.** Close contexts when a script is done with them; in long-running processes, launch through `PlaywrightFactory` and close the browser too. In tests the trait closes everything for you.

## Related Skills

- **playwright-php-ci**: run browser tests in GitHub Actions or GitLab CI, with cached browsers and failure artifacts.
- **playwright-php-install**: install the package, its Node.js server and the browsers, and fix the first launch.
- **playwright-php-symfony**: Symfony browser tests with the kernel in the test process, `loginUser()` and the profiler.
- **playwright-php-testing**: turn a scenario into a reliable PHPUnit browser test, and fix failing or flaky ones.

## References

- [Playwright PHP website](https://playwright-php.dev) · [`playwright-php/playwright` on Packagist](https://packagist.org/packages/playwright-php/playwright) · [source and guides on GitHub](https://github.com/playwright-php/playwright/tree/main/docs/guide).
- **API** (browsers, contexts, pages, locators, assertions, configuration, environment variables): [references/api.md](references/api.md)
- **Patterns** (base URL, device emulation, saved sessions, network stubs, uploads, downloads, dialogs, frames, popups, screenshots, PDF, visual regression): [references/patterns.md](references/patterns.md)
- **Gotchas** (JavaScript habits, strict locators, URL and text matching, browser choice in tests, timeouts, long-running processes): [references/gotchas.md](references/gotchas.md)
