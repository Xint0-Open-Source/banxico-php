# Project instructions

## Project conventions

- This is the `xint0/banxico-php` PHP client library for the Banco de Mexico SIE REST API.
- Production code belongs under `src/`; PHPUnit tests belong under `tests/`.
- Follow the PHP constraint and dependency definitions in `composer.json`.
- The current release line requires PHP 8.3 or newer. Preserve strict types and PSR-12 style.
- Follow `/.phpcs.xml.dist` for coding standards and `phpstan.neon.dist` for static-analysis expectations.
- Keep changes focused and preserve public API compatibility unless the requested change explicitly alters it.
- Keep HTTP transport concerns under `src/Factories/`; response shape and data transformation belong in `ResponseParser`.
- Use PSR-18/PSR-17 abstractions and HTTPlug discovery patterns already used by the library. Do not replace them with direct `curl` or a framework-specific client.
- Preserve date handling conventions: API date arguments use `YYYY-MM-DD`, and response dates are normalized to `Y-m-d`.
- Preserve the existing series constants and result shapes: a latest/single-date query returns a value, while a range returns a date-keyed array.
- Do not add real Banxico credentials or tokens to source, tests, fixtures, logs, or command output.

## Tooling and workflow

- Run commands from the repository root.
- Install Composer dependencies with `composer install --no-interaction --prefer-dist --no-progress` before validation.
- PHIVE tools are configured in `.phive/phars.xml`; install or update them through the configured PHIVE setup rather than assuming host binaries exist.
- Support PHP releases while upstream provides active or security-only support; exclude end-of-life PHP versions from CI.
- The 4.x GitHub Actions matrix currently covers PHP 8.3 through 8.6. Keep it aligned with upstream PHP support status.
- Prefer PhpStorm project functionality and existing run configurations when available. Use external shell commands when project tools cannot perform the operation.
- Preserve unrelated working-tree changes. Inspect the implementation and related tests before editing, then review the diff for unintended changes.

## Validation

- PHPUnit: `composer test` or `./tools/phpunit`.
- Focused tests: `./tools/phpunit tests/SieClientTest.php` and `./tools/phpunit tests/ResponseParserTest.php`.
- PHPCS: `./tools/phpcs src tests`.
- PHPCBF: `./tools/phpcbf src tests` (this modifies files; review the resulting diff).
- PHPStan: `phpstan analyse` with the repository configuration, or `docker compose run --rm phpstan analyse` if the Docker fallback is needed.
- Docker PHPUnit fallback: `docker compose run --rm php ./tools/phpunit`.
- Run focused PHPUnit tests for changed behavior and the full suite for broader changes.
- Do not claim a check passed unless it was actually run. Report unavailable tools or dependencies explicitly.

## Testing conventions

- Use PHPUnit 10 conventions already present in the suite, including data providers and mock HTTP responses.
- Extend existing tests for new branches or public behavior rather than duplicating setup.
- Keep HTTP tests independent of the live Banxico API. Use `Http\Mock\Client`, PSR response interfaces, and fixture JSON under `tests/data/`.
- Verify request method, URI, series ID, date range, and relevant headers when changing `RequestFactory` or `SieClient`.
- Verify HTTP status handling, stream failures, malformed JSON, and output transformations when changing `ResponseParser`.
- Keep exception behavior and exception codes consistent with the existing `SieClientException` implementation.

## AIR and agent compatibility

- These instructions apply to every configured agent working in AIR, regardless of provider or IDE integration.
- Prefer the project's PhpStorm run configurations and repository-native tools. Use external shell commands only for operations unavailable through the configured agent tools.
- Use a shared project instruction rather than agent-specific assumptions: do not require GitHub Copilot, Junie, or another agent to be uniquely installed or authenticated.
- Where tool availability differs, use the most capable repository-native MCP or project integration available. Fall back to a documented CLI only when it is installed and authenticated.
- Never claim a validation or external operation succeeded unless the configured agent actually ran it.

## Git and GitHub workflow

- Do not commit unless explicitly requested.
- When committing as Copilot, include the required Copilot co-author trailer:
  `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>`
- Do not amend, rebase, reset, clean, or discard existing commits or working-tree changes unless explicitly requested.
- For issues, pull requests, workflows, and releases, use GitHub MCP tools when available and capable. Otherwise use `gh` only if installed and authenticated.
- Inspect the target branch and relevant workflow or pull request before acting. Do not push, merge, close, or publish releases unless explicitly requested.
