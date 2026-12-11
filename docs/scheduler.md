# Scheduler

Zakazani poslovi se definišu u `routes/console.php`:

    $schedule->command('tasks:remind')->dailyAt('08:00')->timezone('Europe/Sarajevo')->withoutOverlapping();
    $schedule->call(fn() => cleanup())->hourly();
    $schedule->job(App\Jobs\SendDigest::class)->mondays()->at('07:00');

Na serveru je dovoljan jedan cron red: `* * * * * php /putanja/craft schedule:run`.
Frekvencije: `everyMinute/FiveMinutes/...`, `hourly`, `hourlyAt`, `daily`, `dailyAt`, `twiceDaily`, `weekly`, `weeklyOn`, `monthly`, `monthlyOn`, `cron('...')`;
dani: `weekdays`, `weekends`, `mondays`...`sundays`, `days(1, 3)`; uslovi: `when`, `skip`, `environments`, `timezone`.
`php craft schedule:list` pokaže raspored i sljedeće pokretanje, a `schedule:run --at="2026-12-11 08:00"` simulira vrijeme.
