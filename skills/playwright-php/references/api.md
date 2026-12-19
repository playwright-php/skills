# Playwright PHP API

Signatures from Playwright PHP 1.7. Every option argument accepts a PHP array or the matching typed options object, for example `['timeout' => 5000]` or `new ClickOptions(timeout: 5000)`.

## Contents

- [Launch a browser](#launch-a-browser)
- [Configuration](#configuration)
- [Browser and context](#browser-and-context)
- [Page](#page)
- [Locators](#locators)
- [Assertions](#assertions)
- [PHPUnit trait](#phpunit-trait)
- [Exceptions](#exceptions)

## Launch a browser

Two entry points, both returning objects that must be closed.

```php
use Playwright\Playwright;

// Static shortcut: one shared client, returns a BrowserContextInterface.
$context = Playwright::chromium([
    'headless' => false,
    'slowMo' => 200,
    'args' => ['--disable-gpu'],
    'context' => ['viewport' => ['width' => 1280, 'height' => 720], 'locale' => 'fr-FR'],
]);
```

`Playwright::firefox()`, `Playwright::webkit()` and its alias `Playwright::safari()` take the same four keys. The WebKit alias never drives the installed Safari: it drives Playwright's WebKit build.

```php
use Playwright\Configuration\PlaywrightConfigBuilder;
use Playwright\PlaywrightFactory;

// Full control: a client, a browser builder, then a browser.
$playwright = PlaywrightFactory::create(PlaywrightConfigBuilder::fromEnv()->build());
$browser = $playwright->firefox()
    ->withHeadless(false)
    ->withSlowMo(100)
    ->launch();

$context = $browser->newContext(['baseURL' => 'http://localhost:8000']);
// ...
$browser->close();
$playwright->close();
```

`BrowserBuilder` methods: `withHeadless()`, `withSlowMo()`, `withChannel()`, `withExecutablePath()`, `withProxy()`, `withDownloadsPath()`, `withArgs()`, `withInspector()`, then `launch()`, `connect($wsEndpoint)` or `connectOverCDP($endpointUrl)`. `launch()` also takes launch options, as an array or a `LaunchOptions` object.

## Configuration

`PlaywrightConfigBuilder::create()` starts from defaults; `PlaywrightConfigBuilder::fromEnv()` starts from environment variables. Both end with `build()`.

| Builder method | Environment variable | Default |
|---|---|---|
| `withHeadless(bool)` | `PW_HEADLESS` | `true` |
| `withTimeoutMs(int)` | `PW_TIMEOUT_MS` | `30000` |
| `withSlowMoMs(int)` | `PW_SLOWMO_MS` | `0` |
| `withChannel(?string)` | `PW_CHANNEL` | none |
| `withExecutablePath(?string)` | `PW_EXECUTABLE_PATH` | none |
| `withWsEndpoint(?string)` | `PW_WS_ENDPOINT`, `PLAYWRIGHT_WS_ENDPOINT` | none |
| `withTracing(bool, ?string $traceDir)` | `PW_TRACE`, `PW_TRACE_DIR` | off |
| `withDownloadsDir(?string)` | `PW_DOWNLOADS_DIR` | none |
| `withVideosDir(?string)` | `PW_VIDEOS_DIR` | none |
| `withProxy(?string $server, ...)` | `PW_PROXY_SERVER`, `PW_PROXY_USERNAME`, `PW_PROXY_PASSWORD`, `PW_PROXY_BYPASS` | none |
| `withNodePath(?string)` | `PLAYWRIGHT_NODE_PATH` | `node` on the `PATH` |
| `withMinNodeVersion(string)` | `PLAYWRIGHT_NODE_MIN_VERSION` | `20.0.0` |
| `withContextOptions(array)` | none | none: defaults for every new context, such as `baseURL`, `locale` or `viewport`; options passed to `newContext()` win |
| `withEnv(array)` | `PLAYWRIGHT_BROWSERS_PATH` is forwarded | none |
| `withLogger(?LoggerInterface)` | none | none |

Environment variables apply only when the configuration comes from `fromEnv()`. The browser type comes from the method you call (`chromium()`, `firefox()`, `webkit()`): `withBrowser()` and `PW_BROWSER` are read but do not select the launched browser in 1.7.

## Browser and context

`BrowserInterface`: `newContext(array $options)`, `newPage()`, `context()` (the default context), `contexts()`, `browserType()`, `version()`, `isConnected()`, `close()`.

`newContext()` options are forwarded to Playwright: `baseURL`, `viewport`, `locale`, `timezoneId`, `colorScheme`, `storageState` (an absolute path or an array), `permissions`, `geolocation`, `httpCredentials`, `userAgent`, `recordVideo`.

`BrowserContextInterface`:

| Area | Methods |
|---|---|
| Pages | `newPage()`, `pages()`, `waitForPopup(callable $action)`, `browser()` |
| Session | `saveStorageState($path)`, `loadStorageState($path)`, `storageState(?$path)`, `cookies()`, `addCookies()`, `clearCookies()`, `deleteCookie($name)` |
| Environment | `grantPermissions()`, `clearPermissions()`, `setGeolocation()`, `setOffline()`, `setExtraHTTPHeaders()`, `addInitScript()` |
| Network | `route($url, $handler)`, `unroute()`, `unrouteAll()`, `request()` (API requests sharing the cookies) |
| Timeouts | `setDefaultTimeout($ms)`, `setDefaultNavigationTimeout($ms)` |
| Debugging | `tracing()`, `startTracing($page, $options)`, `stopTracing($page, $path)` |
| Lifecycle | `close()`, `isClosed()` |

## Page

| Area | Methods |
|---|---|
| Navigation | `goto($url, ['waitUntil' => 'load'])`, `reload()`, `goBack()`, `goForward()`, `url()`, `title()`, `content()`, `setContent($html)` |
| Waits | `waitForURL($urlOrGlob)`, `waitForLoadState('load')`, `waitForResponse($url)`, `waitForRequest($url)`, `waitForFunction($js)`, `waitForPopup(callable $action)`, `waitForDownload(callable $action)` |
| Locators | `locator($css)`, `getByRole()`, `getByLabel()`, `getByPlaceholder()`, `getByText()`, `getByAltText()`, `getByTitle()`, `getByTestId()`, `frameLocator($css)` |
| Output | `screenshot(?$path, ['fullPage' => true, 'type' => 'webp', 'style' => $css])`, `pdf(?$path, ['format' => 'A4'])`, `pdfContent()`, `ariaSnapshot()` |
| Input | `keyboard()`, `mouse()`, `touchscreen()`, `setInputFiles($selector, $files)` |
| Scripts | `evaluate($js, $arg)`, `addInitScript($js)`, `addScriptTag()`, `addStyleTag()` |
| Network | `route($url, $handler)`, `unroute()`, `requests()`, `setExtraHTTPHeaders()` |
| Diagnostics | `consoleMessages()`, `pageErrors()`, `events()->onDialog()`, `events()->onConsole()`, `events()->onDownload()` |
| Viewport | `setViewportSize($width, $height)`, `viewportSize()`, `emulateMedia(['colorScheme' => 'dark'])` |
| Timeouts | `setDefaultTimeout($ms)`, `setDefaultNavigationTimeout($ms)` |

`keyboard()`, `mouse()` and `touchscreen()` are methods: `$page->keyboard()->press('Escape')`.

`waitForURL()` accepts a glob (`'**/dashboard'`), unlike the `toHaveURL()` assertion.

`waitForDownload()` returns a `Playwright\Download\DownloadInterface`: `suggestedFilename()`, `url()`, `saveAs($path)`, `path()`, `failure()`, `delete()`.

## Locators

Creation on a page: `getByRole(string $role, ['name' => string|Regex, 'exact' => bool, 'checked', 'disabled', 'expanded', 'level', 'pressed', 'selected', 'includeHidden'])`, `getByLabel()`, `getByPlaceholder()`, `getByText()`, `getByAltText()`, `getByTitle()` (each `string|Regex`, with `['exact' => true]`), `getByTestId(string)`, `locator(string $css)`.

The same `getBy*()` methods exist on a locator to search inside it, with string arguments only.

| Purpose | Methods |
|---|---|
| Narrow | `filter(['hasText' => ..., 'hasNotText' => ..., 'has' => $locator, 'hasNot' => $locator])`, `first()`, `last()`, `nth($i)`, `and($locator)`, `or($locator)`, `locator($css)` |
| Act | `click()`, `dblclick()`, `fill($value)`, `clear()`, `press('Enter')`, `pressSequentially($text)`, `check()`, `uncheck()`, `setChecked(bool)`, `selectOption($values)`, `setInputFiles($files)`, `hover()`, `focus()`, `dragTo($target)`, `tap()` |
| Read | `textContent()`, `innerText()`, `inputValue()`, `getAttribute($name)`, `count()`, `all()`, `allTextContents()`, `boundingBox()` |
| State | `isVisible()`, `isHidden()`, `isEnabled()`, `isDisabled()`, `isChecked()`, `isEditable()`, `isAttached()` |
| Wait | `waitFor(['state' => 'visible'])` (`attached`, `detached`, `visible`, `hidden`) |
| Output | `screenshot(?$path)`, `ariaSnapshot()` |

Read and state methods answer immediately. Use them to branch in a script; use `expect()` to check a state in a test.

## Assertions

`expect()` from `Playwright\Testing` takes a locator or a page:

| Subject | Matchers |
|---|---|
| Locator | `toBeVisible()`, `toBeHidden()`, `toBeAttached()`, `toBeEnabled()`, `toBeDisabled()`, `toBeChecked()`, `toBeEmpty()`, `toBeFocused()`, `toHaveText($text)` (the whole text, whitespace normalized; a string, a `Regex`, or a list with one entry per element), `toContainText($text)`, `toHaveExactText($text)` (whitespace kept), `toHaveValue($value)`, `toHaveAttribute($name, $value)`, `toHaveCSS($name, $value)`, `toHaveId($id)`, `toHaveClass($class)`, `toHaveCount($n)`, `toHaveScreenshot($name)` |
| Page | `toHaveURL($url)` (a complete URL, a path resolved against the context's `baseURL`, or a `Regex`), `toHaveTitle($title)`, `toHaveScreenshot($name)` |
| Modifiers | `not()`, `withTimeout($ms)` (default 5000), `withPollInterval($ms)` (default 100) |

`Playwright\Assertions\Expect::locator($locator)` and `Expect::page($page)` expose more matchers, each taking an optional `AssertionOptions`: `toBeEditable()`, `toBeInViewport()`, `toHaveValues()`, `toHaveRole()`, `toContainClass()`, `toHaveJSProperty()`, `toHaveAccessibleName()`, `toHaveAccessibleDescription()`, `toHaveAccessibleErrorMessage()`, `toMatchAriaSnapshot()`. `Expect::response($apiResponse)` checks API responses.

## PHPUnit trait

`Playwright\Testing\PlaywrightTestCase` extends PHPUnit's `TestCase` and uses `PlaywrightTestCaseTrait`, which provides:

- `$this->playwright`, `$this->browser`, `$this->context`, `$this->page`: a new context and page for each test, on one Chromium browser shared by the test run;
- `setUpPlaywright(?LoggerInterface $logger, ?PlaywrightConfig $customConfig)` and `tearDownPlaywright()`, to call from your own `setUp()` and `tearDown()` when you use the trait directly;
- `$this->expect($subject)`, which adds to the assertion count, records trace groups and resolves screenshot baselines;
- `snapshotDirectory()` (default: `<TestFile>.php-snapshots/`) and `testOutputDirectory()` (default: `test-failures/<Class>-<test>/`), both overridable;
- on failure, `test-failures/<test>.png`, plus `test-failures/<test>.zip` when `PW_TRACE` is set.

Passing a custom `PlaywrightConfig` gives the test its own client and browser instead of the shared one, which costs a browser launch per test.

## Exceptions

All library exceptions implement `Playwright\Exception\PlaywrightExceptionInterface`. The ones to catch: `TimeoutException` (an action or a wait ran out of time), `ProcessLaunchException` and `MissingDependencyException` (Node.js or browsers missing), `DisconnectedException`, `NetworkException`. A failed `expect()` throws `Playwright\Assertions\Failure\AssertionException`.
