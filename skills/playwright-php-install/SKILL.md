---
name: playwright-php-install
description: 'Playwright PHP installation: composer require, playwright-install, browsers, Node.js 20+ and system dependencies. Use when setting up Playwright PHP, or when browsers are missing, Node.js is not found or the first launch fails on a new machine.'
license: MIT
metadata:
  author: Simon André
  url: https://smnandre.dev
---

# Playwright PHP Installation

Install Playwright PHP in a project, on a developer machine or in a container, and get the first browser launch working.

Installation has two parts, and both are needed: the Composer package (PHP code plus a small Node.js server in `vendor/`), then `vendor/bin/playwright-install`, which installs that server's npm dependencies and downloads the browsers.

## Check the project

Run `composer show --locked playwright-php/playwright` to see whether the package is already there and in which version. These skills follow 1.7. Check what the machine provides before installing:

```bash
php --version     # 8.2 or newer
node --version    # 20 or newer
npm --version     # or pnpm, or Yarn Classic 1.x
```

## Install

```bash
composer require --dev playwright-php/playwright
vendor/bin/playwright-install chromium
```

Install only the browsers the project uses: Chromium covers most suites. Then check the launch works:

```php
<?php // bin/playwright-check.php

declare(strict_types=1);

require dirname(__DIR__).'/vendor/autoload.php';

use Playwright\Playwright;

$context = Playwright::chromium();
$page = $context->newPage();
$page->setContent('<h1>Playwright PHP works</h1>');
echo $page->locator('h1')->textContent(), \PHP_EOL;
$context->close();
```

## What the installer does

| Step | Where it goes |
|---|---|
| Checks Node.js 20+ and a package manager | Fails early with the missing tool named |
| Installs the bundled server's npm dependencies | `vendor/playwright-php/playwright/bin/node_modules` |
| Downloads the requested browsers | The Playwright browser cache, or `PLAYWRIGHT_BROWSERS_PATH` |
| With `--with-deps`, installs the system libraries the browsers need | The operating system (Linux, needs root or `sudo`) |

Run without arguments, it installs the server dependencies only.

A `chromium` target downloads two builds: full Chromium for headed runs and the `chromium` channel, and Chromium's headless shell for the default headless launch. `--only-shell` and `--no-shell` keep one of them; they cannot be combined.

## Installer arguments

| Argument | Effect |
|---|---|
| `chromium`, `firefox`, `webkit` | Downloads these Playwright-managed browsers |
| `chrome`, `chrome-beta`, `msedge`, `msedge-beta` | Installs branded browsers in the system location (used with a `channel`) |
| `--browsers` | Downloads the default set: Chromium, Firefox and WebKit. Cannot be combined with named targets |
| `--with-deps` | Adds the system dependencies; alone, it implies the default browser set |
| `--only-shell` | Downloads Chromium's headless shell only, enough for headless runs |
| `--no-shell` | Skips the headless shell: launch headed, or with the `chromium` channel |
| `--package-manager-bin=PATH` | Uses this `npm`, `pnpm` or `yarn` executable |
| `--dry-run` | Prints the commands without running them |
| `-v`, `--verbose` | Shows the output of each step |

Common combinations:

```bash
vendor/bin/playwright-install chromium                  # developer machine
vendor/bin/playwright-install chromium --with-deps      # fresh Linux machine, CI, Docker
vendor/bin/playwright-install chromium firefox webkit   # cross-browser suite
vendor/bin/playwright-install chromium --only-shell     # headless runs only, such as CI
```

## Keep it installed

The server dependencies live in `vendor/`, so Composer removes them each time it reinstalls or updates the package. Rerun the installer after `composer install` and `composer update`. A named Composer script gives everyone the same command:

```json
{
    "scripts": {
        "playwright:install": "@php vendor/bin/playwright-install chromium"
    }
}
```

Run `composer playwright:install` after installing dependencies, locally and in CI. Hooking it to `post-install-cmd` breaks `composer install --no-dev`, where the dev-only installer is absent. The installer skips dependencies already up to date, so running it again stays fast. Browser revisions follow the bundled Playwright version: after a package update, run `vendor/bin/playwright-install chromium` again when a launch reports a missing browser.

## Browser cache

Browsers are shared by every project on the machine:

| System | Default cache |
|---|---|
| Linux | `~/.cache/ms-playwright` |
| macOS | `~/Library/Caches/ms-playwright` |
| Windows | `%USERPROFILE%\AppData\Local\ms-playwright` |

Set `PLAYWRIGHT_BROWSERS_PATH` to keep them elsewhere, for example inside the project for a CI cache. Set it for the installer and for the process that runs the tests: a different value at run time means "browser not found".

## Docker

Use a Debian or Ubuntu based PHP image, add Node.js 20+, then install the browser with its system dependencies at build time:

```dockerfile
FROM php:8.4-cli-bookworm

RUN apt-get update \
    && apt-get install -y --no-install-recommends git unzip \
    && rm -rf /var/lib/apt/lists/*

# Node.js 22 from the official image: Debian's own package is older than 20.
COPY --from=node:22-bookworm-slim /usr/local/bin/node /usr/local/bin/node
COPY --from=node:22-bookworm-slim /usr/local/lib/node_modules /usr/local/lib/node_modules
RUN ln -s /usr/local/lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm \
    && ln -s /usr/local/lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer
WORKDIR /app
COPY . .
RUN composer install --no-interaction \
    && vendor/bin/playwright-install chromium --with-deps
```

Alpine images are not supported by Playwright's browser builds: stay on a glibc distribution.

## Key Principles

**Two steps, always.** `composer require` alone leaves the server without its npm dependencies and the machine without browsers.

**Install what you run.** One browser downloads in seconds; three cost minutes on every fresh CI runner. A headless-only machine needs the headless shell alone.

**Same cache at install and run time.** Whatever `PLAYWRIGHT_BROWSERS_PATH` says during installation, it must say when tests run.

## References

- [Getting started](https://github.com/playwright-php/playwright/blob/main/docs/guide/getting-started.md) · [Browsers, browser types and channels](https://github.com/playwright-php/playwright/blob/main/docs/guide/browsers.md) · [`playwright-php/playwright` on Packagist](https://packagist.org/packages/playwright-php/playwright).
- **Troubleshooting** (error messages, Linux libraries, proxies, package managers): [references/troubleshooting.md](references/troubleshooting.md)

## See Also

- **playwright-php**: the API once the browser launches
- **playwright-php-ci**: the same installation in a pipeline, with a browser cache
