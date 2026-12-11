# Queue

```php
class SendInvoice extends Job
{
    public int $tries = 5;
    public array $backoff = [10, 60, 300];      // sekundi između pokušaja

    public function __construct(private Invoice $invoice) {}   // modeli se u redu čuvaju kao id
    public function handle(Mailer $mailer): void { /* ... */ } // zavisnosti se ubacuju
}

SendInvoice::dispatch($invoice);
dispatch((new SendInvoice($invoice))->onQueue('mail')->delay(60));
```

`QUEUE_CONNECTION=sync` izvršava odmah (default), `database` upisuje u tabelu `jobs`. Worker: `php craft queue:work --queue=high,default`.
Listener koji implementira `ShouldQueue` ide u red umjesto da se izvrši u requestu.
