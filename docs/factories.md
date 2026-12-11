# Factories

```php
// database/factories/NoteFactory.php  (php craft make:factory NoteFactory)
class NoteFactory extends Factory
{
    public function definition(): array
    {
        return ['user_id' => UserFactory::new(), 'title' => $this->fake()->sentence(3), 'body' => $this->fake()->paragraph()];
    }
}

// model: use HasFactory;
Note::factory()->create();                                  // sa novim korisnikom
Note::factory()->for($user)->count(5)->create();            // niz od 5 za postojećeg korisnika
Note::factory()->make();                                    // bez baze
Note::factory()->state(['pinned' => true])->create(['title' => 'Fiksno']);
Task::factory()->sequence(['priority' => 'low'], ['priority' => 'high'])->count(4)->create();
```

Factory zaobilazi `$fillable`. `fake()` ima `name/email/sentence/paragraph/words/numberBetween/boolean/randomElement/date/slug/uuid`. Nakon dodavanja `Database\Factories\` u composer.json pokreni `composer dump-autoload`.
