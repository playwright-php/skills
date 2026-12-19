# Installation Troubleshooting

Messages from Playwright PHP 1.7, at install time and at the first launch, with the fix for each.

## Contents

- [Installer errors](#installer-errors)
- [Launch errors](#launch-errors)
- [Linux system libraries](#linux-system-libraries)
- [Networks and proxies](#networks-and-proxies)
- [Package managers](#package-managers)

## Installer errors

| Message | Fix |
|---|---|
| `Node.js is required but not found in PATH.` | Install Node.js 20 or newer, and open a new shell so the `PATH` includes it. |
| `Node.js 20.0.0+ is required, found version v18...` | Upgrade Node.js. With nvm: `nvm install 22 && nvm use 22`. |
| `npm is required but not found in PATH.` (or `pnpm`, `yarn`) | Install that package manager, or point at another with `--package-manager-bin=/path/to/npm`. |
| `Unknown browser target: safari.` | Use `webkit`: Playwright drives its own WebKit build, never the installed Safari. |
| `The --browsers option cannot be combined with explicit browser targets.` | Pick one form: `--browsers` for the default set, or named targets such as `chromium`. |
| `The --no-shell and --only-shell options cannot be used together.` | Keep one: `--only-shell` for headless runs only, `--no-shell` for headed runs or the `chromium` channel. |
| `Unknown option: --foo` | Run `vendor/bin/playwright-install --help` for the options of the installed version. |

Add `--verbose` to see the output of the failing step, and `--dry-run` to print the commands without running them.

## Launch errors

A launch that fails for a missing piece throws `Playwright\Exception\MissingDependencyException` with the command to run:

| Message starts with | Cause | Fix |
|---|---|---|
| `The Playwright server is not installed.` | The npm dependencies in `vendor/` are missing, usually after `composer install` or `composer update` | `vendor/bin/playwright-install` |
| `The requested browser is not installed.` | This browser was never downloaded, or another `PLAYWRIGHT_BROWSERS_PATH` is set at run time | `vendor/bin/playwright-install chromium` (or the browser launched), with the same `PLAYWRIGHT_BROWSERS_PATH` |
| `The host is missing system libraries the browsers need.` | Linux machine without the browser's shared libraries | `vendor/bin/playwright-install chromium --with-deps`, see below |

Other launch problems:

- **A headless launch reports a missing browser after `--no-shell`**: the default headless launch uses Chromium's headless shell, which `--no-shell` skipped. Install without the option, or launch with `channel: 'chromium'`.
- **`NodeVersionTooLowException`**: the Node.js found at run time is older than 20, even if the installer used a newer one. Check `which node` in the environment that runs PHP (web server, IDE, cron).
- **Every PHPUnit test skipped with "Node.js executable not found"**: `node` is missing from the `PATH` of the test process. Common in IDEs and CI jobs that set their own `PATH`.
- **`Playwright::chromium()` throws `Unsupported launch option(s)`**: the shortcut accepts only `headless`, `slowMo`, `args` and `context`. Build a `PlaywrightConfig` for the rest.
- **A branded channel (`chrome`, `msedge`) fails to launch**: install it with `vendor/bin/playwright-install chrome`. It goes to the system location and may need administrator rights.

## Linux system libraries

Browsers need shared libraries (NSS, GTK, fonts, codecs) that minimal servers and containers lack. `--with-deps` installs them through the system package manager:

```bash
vendor/bin/playwright-install chromium --with-deps     # as root, or with sudo available
```

- It supports Debian and Ubuntu based systems. Alpine (musl) is not supported by the browser builds.
- In Docker, run it at build time, as root, before switching to an unprivileged user.
- Without root access, ask an administrator to run the installer once with `--with-deps`; later runs without it reuse the installed libraries.

## Networks and proxies

Browser downloads come from Playwright's CDN and npm packages from the npm registry.

- Behind a corporate proxy, export `HTTPS_PROXY` (and `NO_PROXY` for internal hosts) before running the installer.
- With an internal mirror of the browser downloads, set `PLAYWRIGHT_DOWNLOAD_HOST` to its URL.
- For offline machines, install once on a connected machine with `PLAYWRIGHT_BROWSERS_PATH` pointing at a directory, copy that directory, and set the same variable on the target.

## Package managers

The installer picks the package manager declared in the project's `package.json` `packageManager` field, then falls back to lockfiles and available executables.

- Supported: npm 7+, pnpm, and Yarn Classic 1.x. Yarn 2+ (Berry) is not supported: pass `--package-manager-bin` with npm.
- In a pnpm workspace, the installer keeps the bundled server's dependencies isolated from the workspace.
- `--package-manager-bin` accepts a relative path, resolved from the current directory; quote paths with spaces.
