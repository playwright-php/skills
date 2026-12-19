# Playwright PHP for Symfony API

Signatures from `playwright-php/playwright-symfony` 0.13. The page returned by `visit()` and `getPage()` is the core `Playwright\Page\PageInterface`: see the **playwright-php** skill for its methods.

## Contents

- [Test case helpers](#test-case-helpers)
- [Kernel client](#kernel-client)
- [Request journal](#request-journal)
- [Configuration](#configuration)
- [Environment variables](#environment-variables)

## Test case helpers

`Playwright\Symfony\Test\PlaywrightTestCase` extends `Symfony\Bundle\FrameworkBundle\Test\WebTestCase`, so Symfony's response, route, session and crawler assertions are available on the last response handled by the kernel.

| Area | Methods |
|---|---|
| Navigation | `visit(string $pathOrUrl): PageInterface` (a path, or an absolute URL on an intercepted host), `getPage(): PageInterface`, `getBaseUrl(): string` |
| Assertions | `expect(LocatorInterface\|PageInterface $subject): ExpectInterface`, the core matchers, counted by PHPUnit and traced |
| Clients | `static::getPlaywrightClient()` (the primary client of the test), `static::createPlaywrightClient()` (a new isolated context sharing the browser and the kernel) |
| Services | `replaceService(string $id, object $service): object`, before the first visit; returns the service |
| Security | `loginUser(object $user, string $firewallContext = 'main', array $tokenAttributes = []): static`, `logout(string $firewallContext = 'main'): static` |
| Cookies | `setCookie($name, $value, $options)`, `getCookie($name, ?$url)`, `clearCookie($name, ?$domain, $path)`, `clearCookies()` |
| Kernel | `getLastRequest(): ?Request`, `getLastResponse(): ?Response`, `static::getContainer()` |
| Hooks | `beforeRequest(Request $request)`, `afterResponse(Response $response)`, overridable, run around every intercepted request |
| Page shortcuts | `click($css)`, `fill($css, $value)`, `select($css, $value)`, `check($css)`, `uncheck($css)`, `waitForSelector($css)`, `screenshot($path)` |
| Page assertions | `assertPageContains($text)`, `assertPageNotContains($text)` (read once, no waiting), `assertSelectorVisible($css)`, `assertSelectorHidden($css)` (retry) |
| DOM assertions | Every `WebTestCase` DOM assertion (`assertSelectorTextContains()`, `assertSelectorCount()`, `assertInputValueSame()`...) on the live page, retried for `static::getDomAssertionTimeout()` ms, 5000 by default |
| Response assertions | `assertResponseStatusCode($code)`, `assertResponseIsRedirect()`, plus every `WebTestCase` assertion such as `self::assertResponseIsSuccessful()` |

The page shortcuts take CSS selectors. Prefer the page's own locators (`getByRole()`, `getByLabel()`) and `$this->expect()`.

`authenticate($identifier, $context)` only sets an `AUTH` cookie for applications that read it; real Symfony security goes through `loginUser()`.

## Kernel client

`static::getPlaywrightClient()` returns a `Playwright\Symfony\Client\PlaywrightKernelClient`, a BrowserKit `AbstractBrowser` backed by the browser:

| Method | Effect |
|---|---|
| `visit($pathOrUrl)`, `getPage()`, `context()` | Navigation, the page and its browser context |
| `catchExceptions(bool)` | `false` lets application exceptions fail the test instead of becoming error responses |
| `enableProfiler()`, then `getProfile()` | Collects the profiler data of the next request only |
| `followRedirects(false)`, `followRedirect()` | Stops on a redirect response, then follows it one hop at a time |
| `enableUploadBuffering()` | Keeps the file content of same-origin `fetch()` and asynchronous `XMLHttpRequest` uploads, on later page loads |
| `getSession()`, `getContainer()` | The Symfony session and the test container |
| `setInterceptedHosts(array)`, `getInterceptedHosts()` | Changes which hosts go to the kernel for this client |

## Request journal

In the `test` environment, `Playwright\Symfony\Diagnostics\RequestJournal` records every main request the kernel handles, and the bundle adds its ID to the response in the `X-Playwright-Symfony-Request` header (`RequestJournal::RESPONSE_HEADER`).

```php
use Playwright\Symfony\Diagnostics\RequestJournal;

$page = $this->visit('/login');
$journal = static::getContainer()->get(RequestJournal::class);
$offset = $journal->count();

$response = $page->goto($this->getBaseUrl().'/profile');
$id = $response?->headerValue(RequestJournal::RESPONSE_HEADER);
self::assertNotNull($id);

$record = $journal->match($id, $response->status(), $offset);
self::assertNull($record->exception);
```

`since($offset)` lists the requests completed after an offset; `documentId($page)` gives the ID of the document shown after `visit()` or `followRedirect()`.

## Configuration

```yaml
# config/packages/playwright.yaml
when@test:
    playwright:
        base_url: 'http://localhost'            # default: PLAYWRIGHT_BASE_URL, then http://localhost
        intercepted_hosts:                      # default: localhost, 127.0.0.1, testapp.local
            - 'localhost'
            - '127.0.0.1'
            - 'localhost:8080'                  # with a port: only that port
        test_browser: default                   # the entry PlaywrightTestCase launches
        browsers:
            default:
                type: chromium                  # chromium, firefox, webkit
                headless: true
                screenshot_dir: '%kernel.project_dir%/var/e2e'
                tracing: { enabled: true }
        assets:
            prefixes: ['/assets', '/build', '/_framework/ux']   # served without the kernel
            public_roots: ['%kernel.project_dir%/public']
            disable_cache: true
```

A host without a port matches every port. Requests to other hosts go to the real network.

A `browsers` entry takes `type`, `headless`, `timeout_ms`, `slowmo_ms`, `args`, `env`, `node_path`, `channel`, `ws_endpoint` (a remote browser), `screenshot_dir`, `downloads_dir`, `videos_dir`, `tracing` (`enabled`, `dir`, `screenshots`, `snapshots`) and `proxy`. Each entry is also a `Playwright\Browser\BrowserContextInterface` service, `playwright.browser.<name>`; `default_browser` picks the one aliased as `playwright.browser`.

`test_browser` names the entry `PlaywrightTestCase` launches, with the environment variables below on top. With it, a failed test keeps a screenshot in `screenshot_dir` and, with `tracing.enabled`, its trace in `tracing.dir` or the screenshot directory; `videos_dir` records every test. Without it, the test case reads the environment variables only.

## Environment variables

| Variable | Values | Default |
|---|---|---|
| `PLAYWRIGHT_BROWSER` | `chromium`, `firefox`, `webkit` | `chromium` |
| `PLAYWRIGHT_HEADLESS` | `false` shows the browser | headless |
| `PLAYWRIGHT_CHANNEL` (falls back to `PW_CHANNEL`) | `chrome`, `msedge`, `chrome-beta`... | none |
| `PLAYWRIGHT_WS_ENDPOINT` (falls back to `PW_WS_ENDPOINT`) | WebSocket endpoint of a remote browser | none |
| `PLAYWRIGHT_REUSE_BROWSER` | `false` starts one browser per test class | one browser for the PHP process |
| `PLAYWRIGHT_BASE_URL` | Base URL for `visit()` | `http://localhost` |

The bundle reads `PLAYWRIGHT_*` names, unlike the core library's `PW_*` configuration variables. Each test gets fresh browser contexts whatever `PLAYWRIGHT_REUSE_BROWSER` says.
