# Contributing

Thank you for helping improve **fresh/datetime**. 🎉

This guide covers how to set up the project, which checks your change must pass, and how to submit a pull request.

## Ways to contribute

- **Report a bug.** [Open an issue](https://github.com/fre5h/datetime-php/issues) with your PHP version, the library version, a minimal code sample and the expected versus actual result.
- **Suggest a feature.** Open an issue first so we can agree on the API before you write code.
- **Send a pull request.** Fixes, new helpers, tests and documentation improvements are all welcome.

## Requirements

- PHP 8.4 or newer
- [Composer](https://getcomposer.org/) 2

You can also use the provided Docker setup instead of a local PHP installation (see below).

## Getting started

```bash
git clone https://github.com/<your-username>/datetime-php.git
cd datetime-php
composer install
```

### With Docker

```bash
docker compose up -d --build
docker compose exec datetime_php composer install
```

Run any of the commands below inside the container with `docker compose exec datetime_php <command>`.

## Quality checks

The [CI workflow](workflows/ci.yaml) runs the following checks on every pull request. Run them locally before you push.

| Check | Command |
| --- | --- |
| Validate `composer.json` | `composer validate --strict --no-check-lock` |
| Coding standard ([PHP_CodeSniffer](https://github.com/PHPCSStandards/PHP_CodeSniffer)) | `vendor/bin/phpcs --standard=phpcs.xml` |
| Static analysis ([PHPStan](https://phpstan.org/), level 10) | `vendor/bin/phpstan analyse -c phpstan.neon` |
| Tests ([PHPUnit](https://phpunit.de/)) | `vendor/bin/phpunit -c phpunit.xml.dist` |

To fix most coding-style issues automatically, run `vendor/bin/phpcbf --standard=phpcs.xml`.

## Coding guidelines

- Follow [PSR-4](https://www.php-fig.org/psr/psr-4/) autoloading and the coding standard in `phpcs.xml`.
- Use `declare(strict_types=1);`, native types and precise PHPDoc types where native types are not enough.
- Keep the public API backward compatible. If a breaking change is unavoidable, explain it in the pull request.
- Add or update unit tests for every change in behavior, and don't lower code coverage.
- Update `README.md` when you add or change a public method.

## Pull requests

1. Create a branch from `main` with a descriptive name, such as `fix/timezone-offset` or `feat/add-week-helpers`.
2. Keep each pull request focused on one change.
3. Write clear commit messages. We prefer [Conventional Commits](https://www.conventionalcommits.org/), for example `feat: add DateTimeHelper::getCurrentWeek()`.
4. Rebase on the latest `main` before you open the pull request, and make sure all CI checks pass.
5. Describe what the change does and why, and link the related issue (for example, `Closes #42`).

Maintainers may ask you to squash commits such as `fix tests` or `fix 2` before merging.

## License

By contributing, you agree that your contributions will be licensed under the project's [MIT License](../LICENSE).

Thank you! 💙💛
