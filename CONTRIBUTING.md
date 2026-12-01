# Contributing

Open a pull request against `main` with a description of the change and relevant tests.
Install dependencies and run the test suite before submitting:

```bash
composer install
composer test
```

PHP 8.1 or later and `ext-intl` are required. Preserve compatibility with the
PHP versions in the CI matrix. Pull requests are merged using squash merge.

Contributions are licensed under the [GNU General Public License v3.0 or later](LICENSE)
(GPL-3.0-or-later).
