# AGENTS.md

PHP SDK for the Simpro API, built on Saloon. Namespace is `Simpro\PhpSdk\Simpro\` (note the doubled `Simpro` — don't shorten it).

## Commands

```bash
composer install        # required first; no vendor/ in repo, composer.lock is gitignored
composer review         # format -> analyse -> test (runs Pint first, which rewrites files)
composer test           # pest -p (parallel)
composer analyse        # PHPStan level 5, uses phpstan-baseline.neon
composer baseline       # regenerate PHPStan baseline
./vendor/bin/pest tests/Requests/Companies/ListCompaniesRequestTest.php   # single file
./vendor/bin/pest --filter "sends list companies request"                 # single test
```

There is no CI config in this repo — `composer review` locally is the verification gate.

## Authoritative references

- `CLAUDE.md` — architecture layers and the recipe for adding a new API resource. Read it before touching `src/`.
- `ENDPOINTS.md` — implementation progress tracker; single source of truth for which endpoints are done. Update it when adding endpoints.
- `VERIFICATION_TASKS.md` — workflow for verifying DTOs/Requests against the swagger spec, including the `listDetailed()` pattern.
- `docs/*.md` — per-resource docs; expected to stay in sync with resources.
- `swagger 2.json` (repo root, ~24MB, gitignored) — the full Simpro API spec used for verification. Present locally but not in git.

## Gotchas

- composer.json requires `saloonphp/saloon: ^4.0`, but `CLAUDE.md` and `README.md` say "Saloon v3". Trust composer.json; check current Saloon docs before assuming v3 APIs.
- Pint enforces `declare(strict_types=1)` and `final class` everywhere except `src/Exceptions` (excluded in pint.json). New classes must be `final`.
- Tests use Saloon's `MockClient::global()` with JSON fixtures in `tests/Fixtures/Saloon/`. `tests/TestCase.php` provides a pre-configured `$this->sdk` connector and resets the mock client per test — extend it, don't build your own connector.
- Run `composer format` (or `review`) before finishing; Pint will rewrite style violations and leave a dirty diff otherwise.
