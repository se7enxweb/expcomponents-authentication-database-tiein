# expcomponents-authentication-database-tiein

The purpose of the Authentication component is to provide support for different means of identification and authentication of users using different providers and protocols.

This is the Exponential Components fork of [zetacomponents/AuthenticationDatabaseTiein](https://github.com/zetacomponents/AuthenticationDatabaseTiein),
maintained by 7x (se7en.x) and the Exponential Foundation for Exponential and anyone else
who uses the Zeta Components Authentication Database Tiein component on current PHP versions. All credit for the
component goes to the Zeta Components authors listed in `composer.json` and `CREDITS`;
the upstream copyright notices (`NOTICE`) and the Apache License 2.0 (`LICENSE.txt`)
are kept unchanged.

## What is different from upstream

- The package is `se7enxweb/expcomponents-authentication-database-tiein` and replaces `zetacomponents/authentication-database-tiein`,
  so a project that requires the upstream package gets this one in its place.
- It requires the Exponential forks of the components it builds on (`se7enxweb/expcomponents-authentication`, `se7enxweb/expcomponents-database`),
  which replace their upstream packages in the same way.
- The class names (`ezc*`) and the API are unchanged.
- Changes made in this fork are listed in `ChangeLog`.

## Installation

```bash
composer require se7enxweb/expcomponents-authentication-database-tiein
```

## Tests

```bash
composer update
vendor/bin/phpunit
```

The suite runs on every push for PHP 7.4, 8.0, 8.1, 8.2, 8.3, 8.4, 8.5 and 8.6.

## PHP 8.6 compatibility

The component runs on PHP 8.6. What was checked:

- The test suite (35 tests) on PHP 8.6 and 8.5 with `error_reporting=-1`
  and PHPUnit's `convertDeprecationsToExceptions`, so that any deprecation
  raised by the component fails the run.
- `php -l` of every file in `src/` and `tests/` on PHP 7.4 (the oldest
  version the suite runs on), 8.0 and 8.6.
- The workflow in `.github/workflows` runs the suite on PHP 7.4 to 8.6
  (on SQLite). It also runs the suite against MySQL 8.4, MariaDB LTS,
  PostgreSQL 18 and Oracle Database 23 Free, started as service containers,
  on PHP 8.0 and 8.6.

The repository configures no static analysis (PHPStan, PHPCompatibility).

What changed for 8.6:

- `ezcAuthenticationDatabaseFilter::__construct()` and
  `ezcAuthenticationOpenidDbStore::__construct()` declared `$options` as
  implicitly nullable (`Type $options = null`), deprecated since PHP 8.4.
  They now declare it as `?Type $options = null`, which PHP 7.1 and later
  accept. Callers are not affected.
- The tests declared no `$db`, `$origGet` and `$origServer` properties
  and created them dynamically (deprecated since 8.2); with deprecations
  as errors that skipped or failed all 35 tests. They are declared now.

PHP 8.5 and 8.6 changes relevant to this component:

- Implicitly nullable parameter types (deprecated since 8.4).
- Dynamic properties (deprecated since 8.2).
- The component builds on PDO through `se7enxweb/expcomponents-database`;
  its PDO notes apply here too.

Where problems could still come up:

- The suite reads its database from `ZETA_TESTSUITE_DSN` (default
  `sqlite://:memory:`); set it to test against your own server. Database
  server versions other than the ones the workflow runs, and MSSQL, are not
  covered.
- Code paths without tests and the dependencies
  `se7enxweb/expcomponents-authentication` and
  `se7enxweb/expcomponents-database`.

To find them in your own installation, run with all errors shown, including
deprecations (`error_reporting=E_ALL`, `display_errors=1` or a log you
read), and run the component's tests on your PHP version:

```bash
composer update
php -d error_reporting=-1 -d display_errors=1 vendor/bin/phpunit
```

Report problems as an issue on
[se7enxweb/expcomponents-authentication-database-tiein](https://github.com/se7enxweb/expcomponents-authentication-database-tiein/issues), with the
PHP version, the message and the code that triggers it.

## License

Apache License 2.0, see `LICENSE.txt` and `NOTICE`.
