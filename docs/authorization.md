# Autorizacija (Gate i policies)

```php
gate()->define('admin', fn($user) => $user->role === 'admin');
gate()->before(fn($user, $ability) => $user?->role === 'admin' ? true : null);   // admin sve smije

// App\Policies\NotePolicy se pronalazi sam za App\Models\Note (ili config/auth.php: 'policies' => [Note::class => NotePolicy::class])
class NotePolicy { public function update(User $user, Note $note): bool { return $user->id === $note->user_id; } }

authorize('update', $note);          // 403 ako ne smije (u kontroleru)
can('create', Note::class);          // bool; metoda create($user), klasa nije argument
$user->can('update', $note);         // trait River\Core\Auth\Authorizable na User modelu
```

```
@can('update', $note) <a href="...">Edit</a> @endcan
@cannot('delete', $note) ... @endcannot
```

Gost je odbijen osim ako prvi parametar prima null (`?User $user`). Nepoznata sposobnost ili nepostojeća metoda u policyju = zabranjeno. Metoda `before($user, $ability)` u policyju može odlučiti sve (true/false) ili vratiti null.
