<h1 align="center">
  <img src="./playwright-php-skills.webp" alt="Playwright PHP Agent Skills (by smnandre)">
</h1>

Agent skills by [smnandre](https://smnandre.dev) for writing browser automation and end-to-end tests in PHP with [Playwright PHP](https://playwright-php.dev).

Each skill gives your coding agent package-specific guidance, examples and references, loaded only when a request needs them ([Agent Skills](https://agentskills.io/specification) standard).

Versions follow the minor releases of Playwright PHP. These skills target **Playwright PHP 1.7**.

## Skills

Start with [`playwright-php`](skills/playwright-php/) for the API and for choosing a package. The other skills cover one task each, from installation to CI.

| Skill | Use it for | Packagist |
|---|---|---|
| [`playwright-php`](skills/playwright-php/) | Browsers, pages, locators, `expect()` assertions, device emulation, and choosing a Playwright PHP package | [`playwright-php/playwright`](https://packagist.org/packages/playwright-php/playwright) |
| [`playwright-php-ci`](skills/playwright-php-ci/) | Browser tests in GitHub Actions and GitLab CI: browser cache, failure artifacts, setup-playwright | [`playwright-php/setup-playwright`](https://github.com/playwright-php/setup-playwright) |
| [`playwright-php-install`](skills/playwright-php-install/) | Installing the package, Node.js server and browsers, on a machine, in CI or in Docker | [`playwright-php/playwright`](https://packagist.org/packages/playwright-php/playwright) |
| [`playwright-php-symfony`](skills/playwright-php-symfony/) | Symfony browser tests without a web server: kernel in process, `loginUser()`, profiler, test container | [`playwright-php/playwright-symfony`](https://packagist.org/packages/playwright-php/playwright-symfony) |
| [`playwright-php-testing`](skills/playwright-php-testing/) | Writing reliable PHPUnit browser tests, sessions, test data, page objects, and fixing flaky ones | [`playwright-php/playwright`](https://packagist.org/packages/playwright-php/playwright) |

## Installation

### Claude Code

```bash
claude plugin marketplace add playwright-php/skills
claude plugin install playwright-php@playwright-php
```

### Codex

```bash
codex plugin marketplace add playwright-php/skills
codex plugin add playwright-php@playwright-php
```

### Gemini CLI

```bash
gemini extensions install https://github.com/playwright-php/skills
```

### Other agents

```bash
npx skills add playwright-php/skills
```

<details>
<summary>From a local checkout</summary>

```bash
# Claude Code: load the plugin from the checkout
claude --plugin-dir /path/to/skills

# Or copy the skills into your project
mkdir -p .claude/skills && cp -r skills/* .claude/skills/      # Claude Code
mkdir -p .agents/skills && cp -r skills/* .agents/skills/      # Codex
mkdir -p ~/.gemini/skills && cp -r skills/* ~/.gemini/skills/  # Gemini CLI
```

</details>

## Contributing

Contributions are welcome. Before submitting a pull request, validate the skills
the way CI does:

```bash
python -m pip install skills-ref==0.1.1
for dir in skills/*/; do agentskills validate "$dir"; done
```

Check every API a skill mentions against the source of the targeted Playwright PHP
release, and keep examples runnable.

## License

These skills are released by the [Playwright PHP](https://playwright-php.dev)
project under the MIT License. See the [LICENSE](LICENSE) file for details, the
[NOTICE](NOTICE) file for the Playwright credits and trademarks, and
[PRIVACY.md](https://github.com/playwright-php/skills/blob/main/PRIVACY.md) for the privacy policy.
