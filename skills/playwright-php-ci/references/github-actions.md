# CI Details

Variations on the job in `SKILL.md`, for Playwright PHP 1.7 and `playwright-php/playwright-symfony` 0.13.

## Contents

- [Symfony job](#symfony-job)
- [Several browsers](#several-browsers)
- [Parallel runs](#parallel-runs)
- [GitLab CI](#gitlab-ci)
- [Failures seen only in CI](#failures-seen-only-in-ci)

## Symfony job

With `playwright-php/playwright-symfony`, requests go to the test kernel in the PHPUnit process: drop the server step, keep the database the test environment expects.

```yaml
      - run: vendor/bin/playwright-install chromium --with-deps

      - run: php bin/console doctrine:database:create --env=test --if-not-exists
      - run: php bin/console doctrine:schema:create --env=test

      - run: vendor/bin/phpunit --group e2e --fail-on-skipped
        env:
          PLAYWRIGHT_HEADLESS: 'true'
```

Failure artifacts come from the browser named by `test_browser` in the bundle configuration: a failed test keeps a screenshot in its `screenshot_dir` and, with `tracing.enabled`, a trace. Without `test_browser`, `PlaywrightTestCase` keeps neither. Upload the directory with `if: failure()`:

```yaml
# config/packages/playwright.yaml
when@test:
    playwright:
        test_browser: default
        browsers:
            default:
                screenshot_dir: '%kernel.project_dir%/var/e2e'
                tracing: { enabled: true }
```

```yaml
      - uses: actions/upload-artifact@v7
        if: failure()
        with:
          name: playwright-failures
          path: var/e2e/
```

## Several browsers

The core `PlaywrightTestCase` launches Chromium only, so a browser matrix needs tests that launch their browser through `PlaywrightFactory`. The Symfony bundle reads `PLAYWRIGHT_BROWSER`:

```yaml
jobs:
  e2e:
    strategy:
      fail-fast: false
      matrix:
        browser: [chromium, firefox, webkit]
    steps:
      # ...
      - run: vendor/bin/playwright-install ${{ matrix.browser }} --with-deps
      - run: vendor/bin/phpunit --group e2e
        env:
          PLAYWRIGHT_BROWSER: ${{ matrix.browser }}
```

Add `${{ matrix.browser }}` to the cache key so each job keeps its own download. Run the full matrix on the main branch or nightly, and Chromium alone on pull requests, when the matrix slows reviews down.

## Parallel runs

`brianium/paratest` runs test classes in parallel processes, each with its own browser. Give each process its own data:

- With the core test case and a web server, every process hits the same application: create the data each test needs with unique values.
- With the Symfony bundle, each process boots its own kernel: suffix the test database per process with `TEST_TOKEN`, for example `dbname_suffix: '_test%env(default::TEST_TOKEN)%'` in Doctrine's test configuration.

```bash
vendor/bin/paratest --processes=4 --group e2e
```

## GitLab CI

Start from an image with PHP and Node.js 20+, then use the same commands:

```yaml
e2e:
  image: php:8.4-cli-bookworm   # with Node.js 20+ added, see the playwright-php-install skill
  cache:
    key:
      files: [composer.lock]
    paths:
      - .cache/ms-playwright
  variables:
    PLAYWRIGHT_BROWSERS_PATH: "$CI_PROJECT_DIR/.cache/ms-playwright"
  script:
    - composer install --no-interaction
    - vendor/bin/playwright-install chromium --with-deps
    - vendor/bin/phpunit --group e2e --fail-on-skipped
  artifacts:
    when: on_failure
    paths:
      - test-failures/
    expire_in: 1 week
```

GitLab caches only paths inside the project, hence `PLAYWRIGHT_BROWSERS_PATH`. It must be set for both the installer and PHPUnit, as the job-level `variables` does.

## Failures seen only in CI

| Symptom | Cause | Fix |
|---|---|---|
| Every browser test skipped, job green | `node` missing from the job's `PATH` | `actions/setup-node`, and `--fail-on-skipped` |
| `The requested browser is not installed.` | Cache restored for another Playwright version, or `PLAYWRIGHT_BROWSERS_PATH` differs between steps | Run the installer after the cache restore on every run; set the variable at job level |
| `The host is missing system libraries the browsers need.` | `--with-deps` left out, or a container without root | Add `--with-deps`; in a container, install the libraries in the image |
| Timeouts on `goto()` | The application is not up yet, or listens on another address | Wait for the server before PHPUnit; use the same host in `APP_URL` and in `php -S` |
| A button is missing or hidden | The runner's default viewport triggers a responsive layout | Set `viewport` in the context options so local and CI runs match |
| Visual tests fail on every run | Baselines recorded on another operating system | Record CI baselines on the CI image, kept per platform |
| Random failures under load | A race the slower runner exposes | Fix the test with the **playwright-php-testing** skill; retries only hide it |
