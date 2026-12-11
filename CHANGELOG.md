# Changelog

Verzije prate [semver](https://semver.org/lang/hr/): u `1.x` se javni API ne lomi, nove mogućnosti dolaze u minor verzijama.

## 1.0.0 (2026-12-11)

Prvo izdanje. Sadrži:

- HTTP: `Request`/`Response`, router (grupe, `resource`, model binding), middleware (CSRF, throttle, CORS, auth, API tokeni), `FormRequest`, upload fajlova (`UploadedFile`, `Response::file`).
- Baza: QueryBuilder, Model (relacije, eager loading, `withCount`, `has/whereHas`, soft deletes, `isDirty`), Schema, migracije, seederi, factories (`Factory`, `HasFactory`, `Faker`).
- Validacija (uključujući `file/image/mimes`, `date_format`, `after/before`, wildcard `docs.*`).
- Auth: sesije, API tokeni, reset lozinke, `Gate` i policies (`can`, `authorize`, `@can`).
- Queue (sync/database driver, retry/backoff, failed jobs), eventi, mail (SMTP, `Mailable`), cache, sesije, logger, Storage (`local`/`public` diskovi).
- Scheduler (`schedule:run`, `schedule:list`, `routes/console.php`).
- Blade-lite view-ovi (`@forelse`, `@isset`, `@unless`, `@can`...).
- Craft komande i generatori (`make:*`), `tinker`.
- Test helperi: `TestCase`, `TestResponse`, `Upload`, `FakeMailer`, `FakeQueue`, `FakeDispatcher`, `Storage::fake()`.
