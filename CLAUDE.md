# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project

CodeIgniter 4 application ("Property Text Tools") that generates, rewrites and translates property texts and image alt texts with the Anthropic Claude API. The app lives in `public_html/`; run all commands from there.

- PHP 8.2+ (live server and deploy build: 8.4, local is newer), extensions: intl, mbstring, curl, mysqli
- The framework comes from Composer: `vendor/codeigniter4/framework` (see `app/Config/Paths.php`). Never edit `vendor/`.

## Local development site

- URL: http://text-tools.local/login (served by the local web server, not `php spark serve`)
- `/` redirects to `/login`; the tools require a logged-in user (filters `auth` and `tenant`)
- Local config is in `public_html/.env` (copy from `env`); it holds the database credentials and `ANTHROPIC_API_KEY`
- Errors are logged to `public_html/writable/logs/log-YYYY-MM-DD.log`

To check a change, open the page on http://text-tools.local and check the log. `php spark routes` lists all routes with their filters.

## Testing

PHPUnit is not installed (`composer.json` has no `require-dev`), and `tests/` holds only the CodeIgniter example tests. `composer test` picks up an outdated global PHPUnit from XAMPP and fails. To add real tests, first run `composer require --dev phpunit/phpunit`.

## Common commands

```bash
cd public_html
php spark routes            # routes and their filters
php spark migrate           # run pending migrations
php spark migrate:status
php spark cache:clear
composer update codeigniter4/framework   # framework update; then compare app/Config with vendor/codeigniter4/framework/app
```

## Code layout

- `app/Controllers/` (tools in `app/Controllers/Tools/`), `app/Models/`, `app/Views/`
- `app/Services/`: service classes (e.g. `PasswordResetService`)
- `app/Filters/`: auth, tenant, admin, superadmin; registered in `app/Config/Filters.php`
- `app/Database/Migrations/`: schema (projects, users, password resets, activity logs, towns, subscriptions)
- Routes: `app/Config/Routes.php`

## Deployment

Pushing to `main` deploys to the live server: `.github/workflows/deploy.yml` runs `composer install --no-dev`, uploads `app/`, `vendor/`, `public/` and the root files with rsync over SSH, then runs `spark migrate --all` on the server. `.env` and `writable/` exist only on the server and are never touched. Work happens on `develop`; `vendor/` is not in git, so a dependency change only needs the updated `composer.lock`.
