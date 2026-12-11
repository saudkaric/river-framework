# River framework

Mali PHP framework po uzoru na Laravel i Slim. Namespace `River\Core\`, PHP 8.3+, bez vanjskih zavisnosti (samo ekstenzije `pdo`, `mbstring`, `fileinfo`, `ctype`, `json`).

## Instalacija

Početna aplikacija je [`../river`](../river). U `composer.json` aplikacije:

```json
"repositories": [{ "type": "path", "url": "../framework" }],
"require": { "river/framework": "@dev" }
```

Kad se framework objavi na GitHubu i označi tagom (`v1.0.0`), path repozitorij se zamijeni sa `{ "type": "vcs", "url": "https://github.com/<ti>/river-framework" }` i `"river/framework": "^1.0"`.

## Šta ima

| | |
|---|---|
| Routing | grupe, `resource`, imenovane rute, route parametri, model binding |
| Middleware | CSRF, throttle, CORS, auth (sesija i API token) |
| Validacija | `$request->validate([...])`, `FormRequest`, pravila za fajlove, wildcard `docs.*` |
| Baza | QueryBuilder, Model (relacije, eager loading, `withCount`, `has/whereHas`), soft deletes, Schema, migracije, seederi, factories |
| Auth | sesije, API tokeni, reset lozinke, `Gate` i policies |
| Queue | `Job`, `dispatch()`, `database` driver, retry/backoff, failed jobs |
| Scheduler | `schedule:run`, `routes/console.php` |
| Fajlovi | `UploadedFile`, `Storage` (diskovi `local` i `public`), `Response::file` |
| Mail | SMTP, `Mailable` |
| Ostalo | eventi, sesije, cache, logger, Blade-lite view-ovi, `tinker` |

## Dokumentacija

- [Queue](docs/queue.md)
- [Scheduler](docs/scheduler.md)
- [Fajlovi i upload](docs/filesystem.md)
- [Autorizacija (Gate i policies)](docs/authorization.md)
- [Factories](docs/factories.md)
- [Testiranje](docs/testing.md)

Craft komande: `php craft list` u aplikaciji. Promjene po verzijama: [CHANGELOG](CHANGELOG.md).

## Razvoj i testovi

Testovi frameworka žive u skeletonu ([`../river/tests`](../river/tests)) jer provjeravaju framework kroz pravu aplikaciju (baza, HTTP, craft komande):

```
cd ../river
composer update river/framework
php vendor/bin/phpunit
```

CI (`.github/workflows/ci.yml`) radi isto: provjeri `composer validate`, sintaksu na PHP 8.3 i 8.4, pa pokrene testove skeletona na MySQL-u protiv ovog koda.

## Izdanje nove verzije

1. Dopiši promjene u `CHANGELOG.md`.
2. `git tag -a v1.0.1 -m "1.0.1" && git push --tags`.
3. Aplikacije podižu verziju sa `composer update river/framework`.
