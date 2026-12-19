# Test Patterns

Building blocks for Playwright PHP end-to-end suites. API details live in the **playwright-php** skill.

## Contents

- [Test class template](#test-class-template)
- [Signed-in tests](#signed-in-tests)
- [Test data](#test-data)
- [Page objects](#page-objects)
- [Third-party services](#third-party-services)
- [Run the suite](#run-the-suite)

## Test class template

One abstract base class keeps the base URL in a single place. The test case's context has no `baseURL`, so `toHaveURL()` needs complete URLs: every URL in the suite goes through `url()`.

```php
namespace App\Tests\E2E;

use Playwright\Testing\PlaywrightTestCase;

abstract class E2ETestCase extends PlaywrightTestCase
{
    protected static function url(string $path = '/'): string
    {
        return rtrim($_SERVER['APP_URL'] ?? 'http://localhost:8000', '/').$path;
    }
}
```

Each test class extends it, is `final`, carries `#[Group('e2e')]` and names its methods after the behavior: `testExpiredCouponShowsAnError()`.

## Signed-in tests

Log in through the form once, save the session, and load it in every later test. The login page keeps its own test that goes through the form.

```php
namespace App\Tests\E2E;

abstract class AuthenticatedTestCase extends E2ETestCase
{
    private const string STATE_FILE = __DIR__.'/../../var/e2e/session.json';

    protected function setUp(): void
    {
        parent::setUp();

        if (is_file(self::STATE_FILE)) {
            $this->context->loadStorageState(self::STATE_FILE);

            return;
        }

        $this->page->goto(self::url('/login'));
        $this->page->getByLabel('Email')->fill('alice@example.com');
        $this->page->getByLabel('Password')->fill('secret');
        $this->page->getByRole('button', ['name' => 'Sign in'])->click();
        $this->page->waitForURL('**/dashboard');

        if (!is_dir(dirname(self::STATE_FILE))) {
            mkdir(dirname(self::STATE_FILE), 0777, true);
        }
        $this->context->saveStorageState(self::STATE_FILE);
    }
}
```

- The file holds a live session: keep `var/e2e/` out of version control.
- Delete it when the session lifetime is shorter than a test run, and at the start of each CI job.
- Use one file per role (`session-admin.json`, `session-customer.json`) when scenarios need several users.

## Test data

The browser talks to the application over HTTP, in another process: the application never sees a database transaction opened by the test. Prepare data so that tests stay independent of each other and of their order.

- Load a known dataset once before the suite (fixtures, a database snapshot, a reset command).
- Give data created by a test unique values, so reruns and other tests never collide:

  ```php
  $email = sprintf('buyer-%s@example.com', bin2hex(random_bytes(4)));
  ```

- Create data through the application's own entry points (an API call with `$this->context->request()`, a console command run before the suite) rather than by clicking through admin screens in every test.
- Never let a test depend on what a previous test left behind.

## Page objects

Extract a page object when three or more tests drive the same page. Keep it thin: it names locators and user actions, and the tests keep the assertions.

```php
namespace App\Tests\E2E\Page;

use Playwright\Locator\LocatorInterface;
use Playwright\Page\PageInterface;

final readonly class CheckoutPage
{
    public function __construct(
        private PageInterface $page,
    ) {
    }

    public function applyCoupon(string $code): void
    {
        $this->page->getByLabel('Coupon code')->fill($code);
        $this->page->getByRole('button', ['name' => 'Apply'])->click();
    }

    public function total(): LocatorInterface
    {
        return $this->page->getByTestId('order-total');
    }
}
```

```php
$checkout = new CheckoutPage($this->page);
$checkout->applyCoupon('WELCOME10');

$this->expect($checkout->total())->toHaveExactText('45.00 EUR');
```

Return locators from page objects, never booleans or texts read once: the test then asserts with `expect()`, which waits.

## Third-party services

Payment providers, analytics and maps make tests slow and flaky. Stub them at the context level, before the first navigation:

```php
use Playwright\Network\RouteInterface;

protected function setUp(): void
{
    parent::setUp();

    $this->context->route('**/js.stripe.com/**', static fn (RouteInterface $route) => $route->abort());
    $this->context->route('**/api/shipping/rates', static function (RouteInterface $route): void {
        $route->fulfill([
            'status' => 200,
            'contentType' => 'application/json',
            'body' => json_encode([['carrier' => 'Post', 'price' => 490]], \JSON_THROW_ON_ERROR),
        ]);
    });
}
```

Keep at least one test against the real integration in a separate group if the integration matters.

## Run the suite

Keep browser tests out of the default run and point them at the application:

```xml
<!-- phpunit.dist.xml -->
<php>
    <server name="APP_URL" value="http://127.0.0.1:8000"/>
</php>
<groups>
    <exclude>
        <group>e2e</group>
    </exclude>
</groups>
```

```bash
php -S 127.0.0.1:8000 -t public &           # or symfony server:start -d
vendor/bin/phpunit --group e2e
vendor/bin/phpunit --group e2e --filter testAddedProductAppearsInTheCart
```

Never point the suite at a shared development database: the application runs on a dedicated database, in the `test` environment, with the data the tests expect.
