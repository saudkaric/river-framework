# Fajlovi i upload

```php
// forma: enctype="multipart/form-data"
$data = $request->validate([
    'avatar' => 'required|image|max:2048',          // KB; image = jpg/png/gif/webp (SVG ne)
    'docs'   => 'array|max:5',
    'docs.*' => 'file|mimes:pdf,txt|max:5120',      // mimes se provjerava po SADRŽAJU, ne po imenu
]);

$path = $request->file('avatar')->store('avatars', 'public');   // "avatars/<random>.png"
```

- Diskovi su u `config/filesystems.php`: `local` (`storage/app`, privatno) i `public` (`storage/app/public`, URL `/storage`). Za javni disk jednom pokreni `php craft storage:link`.
- `Storage::put/get/exists/delete`, `Storage::disk('public')->url($path)`; putanje ne mogu izaći iz diska (`..` baca izuzetak).
- `UploadedFile` nikad ne vjeruje klijentu: tip i ekstenzija dolaze iz sadržaja, ime je slučajno (`hashName()`), originalno ime je samo za prikaz (`clientName()`).
- Privatne fajlove vrati kroz kontroler koji provjeri vlasnika: `Response::file($disk->path($p), $name, $mime, inline: false)` (šalje `nosniff`; cijeli fajl ide u memoriju, pa je za fajlove do nekoliko MB).
- Zahtjev veći od `post_max_size` daje 413. `upload_max_filesize` / `post_max_size` u PHP-u i `client_max_body_size` u nginxu moraju biti veći od tvog limita.
- Testovi: `Storage::fake('public')` (privremeni folder, čisti se sam) i `Upload::image('a.png')`, `Upload::pdf()`, `Upload::text()` iz `River\Core\Testing\Upload`; `$this->post('/x', ['avatar' => Upload::image()])` šalje pravi multipart.
