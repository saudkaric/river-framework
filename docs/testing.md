# Testovi

```
vendor/bin/phpunit
```

Testovi koriste bazu čije ime završava na `_test` (`river_test`) i odbijaju da rade nad drugom. Pomoćnici (`River\Core\Testing\TestCase`, naslijeđeni kroz `tests/TestCase.php` aplikacije):
`get/post/put/delete`, `loginAs`, `actingAs`, `fakeMail()`, `fakeEvents()`, `fakeQueue()`.

Test helperi: `TestCase`, `TestResponse`, `FakeMailer`, `FakeQueue`, `FakeDispatcher`, `Upload`. Aplikacija ima tanak `tests/TestCase.php` koji nasljeđuje `River\Core\Testing\TestCase` (po potrebi preklopi `$host` i `$userModel`).
