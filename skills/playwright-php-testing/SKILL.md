---
name: playwright-php-testing
description: 'Playwright PHP end-to-end tests: turns a scenario into a reliable browser test with PHPUnit, and fixes failing ones. Use for writing E2E tests, page objects, login reuse, assertions that wait, timeouts, flaky runs and strict mode violations.'
license: MIT
metadata:
  author: Simon André
  url: https://smnandre.dev
---

# Playwright PHP Testing

Turn a user scenario into a browser test that passes for the right reason, every time, then find out why a test fails. This skill holds the method; the **playwright-php** skill holds the API, load it for any signature or option.

A good end-to-end test reads like the scenario it checks: open a page, act like a user, assert what the user sees. Everything else (sessions, data, URLs) is prepared outside the test method.

## Procedure

1. **Check the setup.** `composer show --locked playwright-php/playwright` for the version, a downloaded browser (`vendor/bin/playwright-install chromium`), and an application reachable over HTTP where the tests run. In a Symfony application that uses `playwright-php/playwright-symfony`, its own `PlaywrightTestCase` replaces the core one: load the **playwright-php-symfony** skill.
2. **Write the scenario in three lines** before any code: where the user starts, what they do, what they see at the end. One scenario per test method.
3. **Create or reuse the test class.** Extend `Playwright\Testing\PlaywrightTestCase`, keep the base URL in one helper, mark the class `#[Group('e2e')]`. See [the test class template](references/patterns.md#test-class-template).
4. **Prepare the state outside the test.** A saved session for signed-in scenarios, data created through the application or fixtures, routes for third-party calls. See [references/patterns.md](references/patterns.md).
5. **Act with user-facing locators.** Roles, labels and visible text first, `getByTestId()` when nothing visible identifies the element, CSS last.
6. **Assert the outcome the user sees** with `$this->expect()`: a message, a URL, a row in a table. One or two assertions on the final state beat ten on intermediate steps.
7. **Run it, then break it.** Run the test, then change the expected value once and watch it fail with a readable message: only a test that can fail checks something.
8. **Go through [the checklist](references/checklist.md)** before handing the test over.

## Example

Scenario: a signed-in customer adds a product to the cart, then sees it in the cart with the right total.

```php
namespace App\Tests\E2E;

use App\Controller\CartController;
use PHPUnit\Framework\Attributes\CoversClass;
use PHPUnit\Framework\Attributes\Group;

#[CoversClass(CartController::class)]
#[Group('e2e')]
final class AddToCartTest extends AuthenticatedTestCase
{
    public function testAddedProductAppearsInTheCart(): void
    {
        $this->page->goto(self::url('/products/blue-mug'));
        $this->page->getByRole('button', ['name' => 'Add to cart'])->click();

        $this->expect($this->page->getByRole('status'))->toHaveText('Added to your cart');

        $this->page->getByRole('link', ['name' => 'Cart'])->click();

        $row = $this->page->getByRole('row')->filter(['hasText' => 'Blue mug']);
        $this->expect($row)->toHaveCount(1);
        $this->expect($this->page->getByTestId('cart-total'))->toHaveExactText('12.00 EUR');
    }
}
```

`AuthenticatedTestCase` and `self::url()` come from [the patterns](references/patterns.md).

## When a test fails

Read the failure before changing anything: the message, the screenshot in `test-failures/`, and a trace for whatever the screenshot leaves open. Then match the symptom:

| Symptom | Start with |
|---|---|
| `TimeoutException` on an action | [The element never became actionable](references/failures.md#timeouts) |
| "strict mode violation" | [The locator matches several elements](references/failures.md#strict-mode-violations) |
| An assertion fails, the screenshot looks right | [Complete URL or whole text comparison](references/failures.md#assertion-fails-but-the-page-looks-right) |
| Passes alone, fails in the suite or now and then | [Flaky tests](references/failures.md#flaky-tests) |
| Every test skipped | [Node.js missing](references/failures.md#every-test-is-skipped) |

Fix the cause, never the symptom: a longer timeout or a `sleep()` hides a race that comes back on the next slow CI runner.

## Key Principles

**One scenario, one test.** A test named after the behavior it checks fails with a name that explains itself.

**State through the back door, behavior through the front.** Sessions, data and stubs are prepared without the UI; only the behavior under test goes through the page.

**Assert outcomes, not steps.** Check the confirmation and the resulting page; skip assertions on every click along the way.

**No retries.** A test that needs a retry has a race in it: find it with [the flaky test guide](references/failures.md#flaky-tests).

## References

- Writing tests in the official guide: [Testing with PHPUnit](https://github.com/playwright-php/playwright/blob/main/docs/guide/testing-with-phpunit.md) · [Handling authentication](https://github.com/playwright-php/playwright/blob/main/docs/guide/handling-authentication.md).
- **Patterns** (test class template, sessions, test data, page objects, stubs, running the suite): [references/patterns.md](references/patterns.md)
- **Failures** (timeouts, strict mode, assertion mismatches, flaky tests, traces, headed runs): [references/failures.md](references/failures.md)
- **Checklist** before handing a test over: [references/checklist.md](references/checklist.md)

## See Also

- **playwright-php**: the full API, configuration and library gotchas
- **playwright-php-symfony**: the same method with the Symfony kernel in the test process
- **playwright-php-install**: when the first launch fails
- **playwright-php-ci**: running the suite in a pipeline
