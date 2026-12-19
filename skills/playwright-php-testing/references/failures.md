# Fixing Failing Tests

Read the failure, find the cause, fix the cause. Raising a timeout is never one of the fixes: every section ends with the fix that holds.

## Contents

- [Gather the evidence](#gather-the-evidence)
- [Timeouts](#timeouts)
- [Strict mode violations](#strict-mode-violations)
- [Assertion fails but the page looks right](#assertion-fails-but-the-page-looks-right)
- [Flaky tests](#flaky-tests)
- [Passes locally, fails in CI](#passes-locally-fails-in-ci)
- [Every test is skipped](#every-test-is-skipped)

## Gather the evidence

1. **The message.** Playwright errors name the locator, the expected state and what it found.
2. **The screenshot.** `PlaywrightTestCase` saves `test-failures/<test>.png` when a test fails or errors.
3. **The trace**, when the screenshot is not enough: rerun with `PW_TRACE=1 vendor/bin/phpunit --filter <test>` and open `test-failures/<test>.zip` in the [Playwright Trace Viewer](https://trace.playwright.dev). It shows every action, the DOM before and after it, network calls and console messages.
4. **A visible run**, to watch it happen: use the trait directly with `PlaywrightConfigBuilder::fromEnv()` (see the **playwright-php** gotchas, "Watching a test run"), then `PW_HEADLESS=false PW_SLOWMO_MS=250`. `PWDEBUG=1` opens the Playwright Inspector, and `$this->page->pause()` stops the test where you call it.

## Timeouts

`TimeoutException` on an action means the timeout ran out before the element became actionable. In the screenshot or the trace, look for which of these applies:

| What you see | Cause | Fix |
|---|---|---|
| The element is absent | Wrong locator, or the page is not the one you think | Check the URL in the trace; fix the locator against the real markup |
| The element is there but disabled | The form waits for a valid field or a server response | Fill what enables it, or assert the enabled state first to make the dependency explicit |
| A modal, cookie banner or overlay covers it | Something intercepts the click | Close or accept the overlay in `setUp()`, or set the consent cookie through `addCookies()` |
| The element is outside a scrolled container | The container never scrolls it into view | `scrollIntoViewIfNeeded()` on the container content, or fix the layout |
| The action happened on the previous page | The navigation had not finished | Wait for the destination: `waitForURL()` or an assertion on an element of the new page |

A timeout on `goto()` points at the application or the network: check the server is running at `APP_URL`, and stub slow third-party resources.

## Strict mode violations

"strict mode violation: ... resolved to N elements" means the locator matches several elements and Playwright refuses to guess.

```php
// WRONG: hides the ambiguity, breaks when the order changes
$this->page->getByRole('button', ['name' => 'Remove'])->first()->click();

// RIGHT: say which one, the way a user would
$this->page->getByRole('listitem')
    ->filter(['hasText' => 'Blue mug'])
    ->getByRole('button', ['name' => 'Remove'])
    ->click();
```

Hidden duplicates (a desktop and a mobile menu) count too. Scope to the visible region (`getByRole('navigation', ['name' => 'Main'])`) instead of reaching for `nth()`.

## Assertion fails but the page looks right

The screenshot shows the expected state, yet the assertion failed. Check how it compares:

- **`toHaveURL()` compares the complete URL.** A relative path only works when the context has a `baseURL`, which the test case's context does not; a missing trailing slash or a query string makes it fail. Build URLs with the suite's `url()` helper, match a pattern with `new Regex('/\/orders\/\d+$/')`, or wait with a glob: `$this->page->waitForURL('**/orders/*')`.
- **`toHaveTitle()` compares the exact title**, including the site name suffix.
- **`toHaveText()` matches the whole text**, with whitespace normalized: a label inside the element, a counter or a hidden child makes it fail. Use `toContainText()` for a part of the text, or narrow the locator to the element holding it. `toHaveExactText()` also compares the whitespace.
- **The screenshot is taken after the assertion gave up.** The state may have arrived after 5 seconds: if the application is legitimately slow there, raise that one assertion with `withTimeout()`.

## Flaky tests

A test that passes alone and fails in the suite, or fails one run in ten, has a race or shared state. Common causes, most frequent first:

1. **Reading state instead of waiting for it.** `isVisible()`, `count()` or `textContent()` answer immediately. Replace each check with an `expect()` assertion.
2. **Acting before the page is ready.** Nothing happens when a click lands before JavaScript attached its handler. Assert a sign of readiness first (a heading, an enabled button), then act.
3. **Waiting for an event after triggering it.** `waitForResponse()` after `click()` can miss a fast response. Use the `action` option, or assert the visible result instead.
4. **Shared data.** Two tests edit the same record, or one test expects a list another one changed. Give each test its own data with unique values.
5. **Order dependency.** A test relies on a session or data left by a previous one. Run it alone with `--filter`: a failure there shows it depends on another test.
6. **Time.** Dates, "5 minutes ago" labels and timezones change between runs. Freeze the clock with `$this->page->clock()->setFixedTime(...)` or assert a pattern of the text that stays stable.
7. **Animations and transitions.** An element moves while being clicked. Prefer `prefers-reduced-motion` in the application (`emulateMedia(['reducedMotion' => 'reduce'])`), or assert the end state before acting.

Reproduce before fixing: run the test in a loop (`for i in $(seq 20); do vendor/bin/phpunit --filter <test> || break; done`) until it fails, with `PW_TRACE=1` to capture the failing run.

## Passes locally, fails in CI

- **Browsers missing** on the runner: install them in the job (`vendor/bin/playwright-install chromium --with-deps`) and cache them.
- **Headless and viewport differences**: a responsive layout hides a button below some width. Set the viewport explicitly in the context options so local and CI runs match.
- **Slower machines** expose the races listed above: fix them rather than raising timeouts.
- **Visual baselines** recorded on another system: record them on the CI system or in its Docker image.
- **Skipped tests counted as green**: check the PHPUnit summary for skipped tests, see below.

## Every test is skipped

`PlaywrightTestCase` marks tests as skipped when it cannot find `node` on the `PATH`. Install Node.js 20 or newer where the tests run. In CI, make the job fail when browser tests are skipped (`--fail-on-skipped`, or `failOnSkipped="true"` in `phpunit.xml`), or a missing Node.js passes silently.
