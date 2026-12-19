# Symfony Test Patterns

Recipes for `playwright-php/playwright-symfony` 0.13. They run inside a class extending `Playwright\Symfony\Test\PlaywrightTestCase`.

## Contents

- [Database isolation](#database-isolation)
- [Stub external services](#stub-external-services)
- [Several users at once](#several-users-at-once)
- [Assets](#assets)
- [Mobile viewports](#mobile-viewports)
- [Assert the final URL](#assert-the-final-url)
- [Coming from Panther](#coming-from-panther)

## Database isolation

The browser's requests are handled by the test kernel in the PHPUnit process. Data the test writes through the container is visible to the application, and a transaction opened around each test also wraps the browser's requests, as with `WebTestCase`:

```php
$em = static::getContainer()->get(EntityManagerInterface::class);
$em->persist(new Product('Blue mug', 1200));
$em->flush();

$page = $this->visit('/products');
$this->expect($page->getByRole('link', ['name' => 'Blue mug']))->toBeVisible();
```

A per-test transaction bundle such as `dama/doctrine-test-bundle` keeps tests independent, with fixtures loaded once.

## Stub external services

Only intercepted hosts reach the kernel; everything else goes to the network. Route third parties before the first visit. A test route that wants the kernel to answer must call `fallback()`:

```php
use Playwright\Network\RouteInterface;

$page = $this->getPage();

$page->route('**/api.stripe.com/**', static function (RouteInterface $route): void {
    $route->fulfill(['status' => 200, 'contentType' => 'application/json', 'body' => '{"id":"pi_test"}']);
});

$page->route('**/api/recommendations', static function (RouteInterface $route): void {
    $route->fallback();   // let the Symfony kernel answer this one
});

$this->visit('/checkout');
```

`$route->continue()` sends the request to the real network, bypassing the kernel.

## Several users at once

Each client owns an isolated browser context (cookies, storage) and shares the browser and the kernel:

```php
$alice = static::getPlaywrightClient();
$alice->loginUser($aliceUser);
$bob = static::createPlaywrightClient();
$bob->loginUser($bobUser);

$alicePage = $alice->visit('/chat/42');
$bobPage = $bob->visit('/chat/42');

$alicePage->getByLabel('Message')->fill('Hello Bob');
$alicePage->getByRole('button', ['name' => 'Send'])->click();

$this->expect($bobPage->getByText('Hello Bob'))->toBeVisible();
```

## Assets

Requests under `/assets`, `/build` and `/_framework/ux` are served straight from AssetMapper or `public/`, bypassing the kernel. AssetMapper works as is; with Webpack Encore, build the assets before the suite (`npm run build`). Add other static prefixes to `playwright.assets.prefixes`.

## Mobile viewports

```php
$this->getPage()->setViewportSize(390, 844);
$page = $this->visit('/');

$this->expect($page->getByRole('button', ['name' => 'Menu']))->toBeVisible();
```

## Assert the final URL

`toHaveURL()` compares the complete URL: the browser context has no `baseURL` to resolve a path against. Build it from the base URL:

```php
$page->getByRole('button', ['name' => 'Sign in'])->click();
$this->expect($page)->toHaveURL($this->getBaseUrl().'/dashboard');
```

Or check the route the kernel matched last: `self::assertRouteSame('app_dashboard')`.

## Coming from Panther

| Panther | Playwright PHP for Symfony |
|---|---|
| `PantherTestCase`, `static::createPantherClient()` | `PlaywrightTestCase`, `$this->visit()` |
| A web server started for the tests | No server: requests go to the test kernel |
| `$client->waitFor('.result')` | `$this->expect($page->locator('.result'))->toBeVisible()` |
| `$crawler->filter('h1')->text()` | `$page->getByRole('heading', ['level' => 1])->textContent()` |
| `$client->takeScreenshot($path)` | `$page->screenshot($path)` |
| ChromeDriver and geckodriver | `vendor/bin/playwright-install chromium` |

For a DomCrawler-style suite on any URL, `Playwright\Symfony\BrowserKit\PlaywrightClient::fromContext($context)` returns a BrowserKit client backed by a Playwright context.
