---
name: playwright-php-ci
description: 'Playwright PHP in continuous integration: GitHub Actions with setup-playwright, browser cache, headless runs and artifacts on failure. Use when adding browser tests to a pipeline, or when tests pass locally and fail only in CI.'
license: MIT
metadata:
  author: Simon André
  url: https://smnandre.dev
---

# Playwright PHP in CI

Run Playwright PHP browser tests in a pipeline the way they run locally: same installer, same browser, cached downloads, and the screenshot and trace of every failure kept as artifacts.

The job needs four things before PHPUnit starts: PHP, Node.js 20+, the bundled server's npm dependencies with the browser, and, for the core test case, the application listening on `APP_URL`.

## Check the project

Run `composer show --locked playwright-php/playwright` and, for Symfony, `composer show --locked playwright-php/playwright-symfony`. These skills follow core 1.7. Check how the project runs browser tests locally (group, suite, base URL, server) and reproduce exactly that in the job.

## GitHub Actions

The recommended job installs browsers with the same command as on a developer machine, so the browser always matches the Playwright version bundled with the installed core:

```yaml
# .github/workflows/e2e.yml
name: E2E

on: [push, pull_request]

jobs:
  e2e:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: shivammathur/setup-php@v2
        with:
          php-version: '8.4'
          coverage: none

      - uses: actions/setup-node@v4
        with:
          node-version: '22'

      - uses: ramsey/composer-install@v4

      - uses: actions/cache@v4
        with:
          path: ~/.cache/ms-playwright
          key: ms-playwright-${{ runner.os }}-${{ hashFiles('composer.lock') }}
          restore-keys: ms-playwright-${{ runner.os }}-

      - run: vendor/bin/playwright-install chromium --with-deps

      - name: Start the application
        run: |
          APP_ENV=test php -S 127.0.0.1:8000 -t public > /dev/null 2>&1 &
          timeout 30 bash -c 'until curl -sf http://127.0.0.1:8000 > /dev/null; do sleep 1; done'

      - run: vendor/bin/phpunit --group e2e --fail-on-skipped
        env:
          APP_URL: http://127.0.0.1:8000
          PW_TRACE: 1

      - uses: actions/upload-artifact@v7
        if: failure()
        with:
          name: playwright-failures
          path: test-failures/
          retention-days: 7
```

What each step is for:

- **`setup-node`** pins Node.js 20+: the installer and the bundled server both need it.
- **`--with-deps`** adds the system libraries. A suite that only runs headless can add `--only-shell` to download Chromium's headless shell alone.
- **The cache** keeps the browser downloads between runs. Keyed on `composer.lock`, it is refreshed when the core, and so its Playwright version, changes. `--with-deps` still installs the system libraries on each run: they are not cached.
- **The server** serves the application for the core `PlaywrightTestCase`, which visits real URLs. A Symfony suite on `playwright-php/playwright-symfony` skips this step: the kernel answers in the PHPUnit process.
- **`--fail-on-skipped`** turns a missing Node.js into a red job. The core test case skips every test when it cannot find `node`, which would otherwise pass silently.
- **`PW_TRACE` and the artifact** keep `test-failures/`: the screenshot and the trace of each failing test, ready for the [Playwright Trace Viewer](https://trace.playwright.dev).

## The setup-playwright action

`playwright-php/setup-playwright@v1` installs the `playwright` npm package globally and downloads browsers with it. The bundled server then loads that global package through `NODE_PATH`. Two settings keep it consistent with the core:

```yaml
- uses: playwright-php/setup-playwright@v1
  with:
    browsers: chromium              # the default, chrome, installs Google Chrome instead
    playwright-version: '1.62.1'    # within the range in vendor/playwright-php/playwright/bin/package.json
```

- Set `browsers: chromium`: Playwright PHP launches Playwright's Chromium build, and the action's default installs the branded Chrome channel.
- Pin `playwright-version`: the default, `latest`, follows upstream releases and can move ahead of what the core supports.
- Use the action or `vendor/bin/playwright-install`, never both: two Playwright copies mean browsers downloaded for one version and launched by the other.

## Key Principles

**Same installer, same browser.** The command that works locally is the one CI runs: differences between the two hide in versions.

**Install one browser.** Each extra browser adds a download and a system dependency set to every cold run.

**Keep the evidence.** A red browser test without its screenshot and trace means rerunning it blind.

**Make skips fail.** A browser suite that silently skips is worse than a red one.

## References

- [setup-playwright action](https://github.com/playwright-php/setup-playwright) · [`playwright-php/playwright` on Packagist](https://packagist.org/packages/playwright-php/playwright) · [playwright-symfony CI guide](https://github.com/playwright-php/playwright-symfony/blob/main/docs/ci.md).
- **GitHub Actions details** (Symfony job, browser matrix, parallel runs, GitLab CI, failures seen only in CI): [references/github-actions.md](references/github-actions.md)

## See Also

- **playwright-php-install**: installer arguments, browser cache and Docker images
- **playwright-php-testing**: fixing the failures CI reveals
- **playwright-php-symfony**: the in-process kernel, which needs no server in the job
