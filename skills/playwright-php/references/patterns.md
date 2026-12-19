# Playwright PHP Patterns

Working recipes for Playwright PHP 1.7. Script examples start from `Playwright::chromium()`. Test examples run in a class extending the base test case of the **playwright-php-testing** skill, which provides the `self::url()` helper.

## Contents

- [Base URL](#base-url)
- [Emulate a device](#emulate-a-device)
- [Save and reuse a session](#save-and-reuse-a-session)
- [Stub or block network requests](#stub-or-block-network-requests)
- [Wait for a response](#wait-for-a-response)
- [Upload files](#upload-files)
- [Download files](#download-files)
- [Handle dialogs](#handle-dialogs)
- [Work inside an iframe](#work-inside-an-iframe)
- [Follow a popup or a new tab](#follow-a-popup-or-a-new-tab)
- [Screenshots and PDF](#screenshots-and-pdf)
- [Visual regression](#visual-regression)
- [Fail on JavaScript errors](#fail-on-javascript-errors)

## Base URL

In a script, the `baseURL` context option makes relative navigation work:

```php
$context = Playwright::chromium(['context' => ['baseURL' => 'http://localhost:8000']]);
$page = $context->newPage();
$page->goto('/cart');
```

With a `baseURL`, `toHaveURL()` resolves a relative path too: `expect($page)->toHaveURL('/cart')`. To give every context the same defaults, set them once on the configuration:

```php
use Playwright\Configuration\PlaywrightConfigBuilder;
use Playwright\PlaywrightFactory;

$playwright = PlaywrightFactory::create(
    PlaywrightConfigBuilder::create()
        ->withContextOptions(['baseURL' => 'http://localhost:8000', 'locale' => 'en-US'])
        ->build(),
);
```

The context of `PlaywrightTestCase` has no `baseURL`: in PHPUnit tests, keep the base URL in one `url()` helper on a base test class, as the **playwright-php-testing** skill shows.

## Emulate a device

`playwright-php/devices` ships the Playwright device descriptors (107 in 1.2, from Playwright 1.63). Install it next to the core package:

```bash
composer require --dev playwright-php/devices
```

Load a descriptor by its upstream name, then pass its values as context options. Some descriptors have no `screen` (46 of them, older iPhones and most iPads included) and Playwright rejects `'screen' => null`, so drop the null values:

```php
use Playwright\Device\DeviceRegistry;
use Playwright\Playwright;

$device = (new DeviceRegistry())->get('Pixel 7');

$options = array_filter([
    'userAgent' => $device->getUserAgent(),
    'viewport' => $device->getViewport(),
    'screen' => $device->getScreen(),
    'deviceScaleFactor' => $device->getDeviceScaleFactor(),
    'isMobile' => $device->isMobile(),
    'hasTouch' => $device->hasTouch(),
], static fn (mixed $value): bool => null !== $value);

$context = match ($device->getDefaultBrowserType()) {
    'webkit' => Playwright::webkit(['context' => $options]),
    'firefox' => Playwright::firefox(['context' => $options]),
    default => Playwright::chromium(['context' => $options]),
};
```

- Names are the Playwright ones and case-sensitive (`'iPhone 15 Pro'`, `'Desktop Chrome'`). `get()` throws `InvalidArgumentException` for an unknown name; check with `has()`, list with `all()`.
- A descriptor without landscape data throws on `landscape()`; the others return a rotated copy, and the original stays as it was.
- `getDefaultBrowserType()` gives the engine Playwright JS would launch: iPhones and iPads run on WebKit.

In a PHPUnit test, the trait browser is Chromium. Open a second context on it with the same options and close it in the test:

```php
$context = $this->browser->newContext($options);
$page = $context->newPage();
$page->goto(self::url('/'));
$this->expect($page->getByRole('button', ['name' => 'Menu']))->toBeVisible();
$context->close();
```

This emulates the viewport, user agent and touch on Chromium. For WebKit rendering, launch `Playwright::webkit()` as in the script above.

## Save and reuse a session

Log in through the form once, save cookies and storage, then start later runs already signed in:

```php
// bin/save-session.php
use Playwright\Playwright;

$context = Playwright::chromium();
$page = $context->newPage();
$page->goto('http://localhost:8000/login');
$page->getByLabel('Email')->fill('alice@example.com');
$page->getByLabel('Password')->fill('secret');
$page->getByRole('button', ['name' => 'Sign in'])->click();
$page->waitForURL('**/dashboard');

$context->saveStorageState(dirname(__DIR__).'/var/session.json');
$context->close();
```

```php
// Any later script starts signed in
$context = Playwright::chromium(['context' => ['storageState' => dirname(__DIR__).'/var/session.json']]);
```

Pass absolute paths: the `storageState` option is read by the Node.js server, whose working directory may differ. The file holds a live session: keep it out of version control. For PHPUnit suites, the **playwright-php-testing** skill creates and reuses the session from a base test class.

## Stub or block network requests

Route handlers receive a `Playwright\Network\RouteInterface` and must call `fulfill()`, `abort()`, `continue()` or `fallback()`.

```php
use Playwright\Network\RouteInterface;

$this->page->route('**/api/users/me', static function (RouteInterface $route): void {
    $route->fulfill([
        'status' => 200,
        'contentType' => 'application/json',
        'body' => json_encode(['name' => 'Mock User'], \JSON_THROW_ON_ERROR),
    ]);
});

$this->page->route('**/*.{png,jpg,webp}', static fn (RouteInterface $route) => $route->abort());

$this->page->goto(self::url('/profile'));
$this->expect($this->page->getByTestId('user-name'))->toHaveText('Mock User');
```

Register routes before the navigation that triggers the requests. `$context->route()` applies to every page of the context.

## Wait for a response

PHP calls run one after another, so a response can arrive between `click()` and a later `waitForResponse()`, which then times out. Pass the trigger as the `action` option instead: a JavaScript expression evaluated in the page while the wait is already listening.

```php
// WRONG: the response may already be gone when the wait starts
$this->page->getByRole('button', ['name' => 'Export'])->click();
$response = $this->page->waitForResponse('**/api/export');

// RIGHT: the wait listens before the click happens
$response = $this->page->waitForResponse('**/api/export', [
    'action' => "document.querySelector('[data-testid=export]').click()",
]);

self::assertSame(200, $response->status());
```

`waitForRequest()` takes the same `action` option. Most tests need neither: assert what the user sees after the click, and keep response waits for tests about the request itself.

## Upload files

```php
$this->page->getByLabel('Avatar')->setInputFiles(__DIR__.'/fixtures/avatar.png');
$this->page->getByLabel('Attachments')->setInputFiles([
    __DIR__.'/fixtures/invoice.pdf',
    __DIR__.'/fixtures/receipt.pdf',
]);
```

## Download files

Pass the action that starts the download: the wait listens before the click happens.

```php
$download = $this->page->waitForDownload(
    fn () => $this->page->getByRole('link', ['name' => 'Export CSV'])->click(),
);

self::assertSame('orders.csv', $download->suggestedFilename());
$download->saveAs(sys_get_temp_dir().'/orders.csv');
```

The site chooses `suggestedFilename()`: pick the destination of `saveAs()` yourself. Save or read the file before the context closes. To record every download of a page, register `$page->events()->onDownload()` before the first action.

## Handle dialogs

Register the handler before the action that opens the dialog:

```php
use Playwright\Dialog\DialogInterface;

$this->page->events()->onDialog(function (DialogInterface $dialog): void {
    self::assertSame('Delete this item?', $dialog->message());
    $dialog->accept();
});

$this->page->getByRole('button', ['name' => 'Delete'])->click();
```

## Work inside an iframe

```php
$payment = $this->page->frameLocator('iframe[title="Payment"]');
$payment->getByLabel('Card number')->fill('4242424242424242');
$payment->getByRole('button', ['name' => 'Pay'])->click();
```

## Follow a popup or a new tab

Pass the action that opens it; the method returns the new page:

```php
$popup = $this->page->waitForPopup(
    fn () => $this->page->getByRole('link', ['name' => 'Terms of service'])->click(),
);

$this->expect($popup)->toHaveTitle('Terms of service');
```

## Screenshots and PDF

```php
$page->screenshot(__DIR__.'/home.png', ['fullPage' => true]);
$page->getByTestId('chart')->screenshot(__DIR__.'/chart.png');
$page->screenshot(__DIR__.'/home.webp', ['type' => 'webp', 'style' => '.clock, .ad { visibility: hidden }']);

$page->emulateMedia(['media' => 'print']);
$page->pdf(__DIR__.'/invoice.pdf', ['format' => 'A4', 'printBackground' => true]);
$bytes = $page->pdfContent(['format' => 'A4']);   // keep the PDF in memory
```

`type` accepts `png`, `jpeg` and `webp`. `style` is CSS applied while the screenshot is taken, to hide or freeze moving parts; it reaches iframes and the Shadow DOM. PDF generation works in Chromium only.

## Visual regression

`toHaveScreenshot()` compares a page or an element with a baseline stored in `<TestFile>.php-snapshots/`:

```php
public function testCardLooksTheSame(): void
{
    $this->page->goto(self::url('/design-system/card'));

    $this->expect($this->page->getByTestId('preview'))->toHaveScreenshot('card.webp');
}
```

- The first run writes the baseline and fails; the second run compares. Review new baselines, then commit them.
- Baseline names carry the browser and the platform (`card-chromium-linux.webp`): record the CI baselines on the CI system or in its Docker image.
- `PLAYWRIGHT_UPDATE_SNAPSHOTS` controls updates: `missing` (default), `changed`, `all` or `none`.
- On a mismatch, expected, actual and diff images land in `test-failures/<Class>-<test>-<browser>/`.

Keep visual tests to the surfaces whose appearance is part of the contract: a component gallery, the login page, checkout.

## Fail on JavaScript errors

`pageErrors()` returns the uncaught errors recorded by the page:

```php
use Playwright\PageError\PageErrorInterface;

$this->page->goto(self::url('/'));
$this->expect($this->page->getByRole('main'))->toBeVisible();

self::assertSame([], array_map(
    static fn (PageErrorInterface $error): string => $error->message(),
    $this->page->pageErrors(),
));
```

Messages written with `console.error()` are in `consoleMessages()` instead.
