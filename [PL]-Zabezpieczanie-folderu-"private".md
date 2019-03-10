Bardzo ważne jest, aby odizolować folder `private` od odwiedzających. W tym poradniku możesz dowiedzieć się, jak to zrobić.

## Apache
<details><summary>Pokaż / ukryj</summary>

Po pierwsze, jeśli masz `.htaccess` włączone, prywatny katalog może być już zablokowany. [Sprawdź to](#test-it) aby dowiedzieć się.

Jeśli nie, postępuj zgodnie z tymi instrukcjami. Zauważ, że zostały stworzone dla Ubuntu, lokalizacje plików mogą się różnić w innych systemach.

#### 1. Edytuj plik strony
Powinieneś mieć `.conf` plik w folderze `/etc/apache2/sites-available/`. (mój nazywał się `000-default.conf`). Otwórz go w swoim ulubionym edytorze.

#### 2. Zablokuj prywatny katalog
Dodaj następujący kod w bloku`<VirtualHost>`. Pamiętaj, aby w razie potrzeby dostosować bezwzględną ścieżkę!
```
<Directory /var/www/html/private>
   Order Deny,allow
   Deny from all
</Directory>
```

Zapisz i wyjdź.

#### 3. Załaduj ponownie Apache

W Ubuntu możesz uruchomić `sudo service apache2 restart`. Jeśli masz jakieś błędy, prawdopodobnie przekręciłeś plik konfiguracyjny.<br>
Teraz [sprawdź](#test-it) czy wszystko działa.

</details>

## Nginx
<details><summary>Pokaż / ukryj</summary>

#### 1. Edytuj plik strony
Znajdź swój plik strony. Domyślnie jest `/etc/nginx/sites-available/default`. Otwórz go w swoim ulubionym edytorze.

#### 2. Zablokuj prywatny katalog
Dodaj następujący kod w bloku `server`. Pamiętaj, aby w razie potrzeby dostosować względną ścieżkę!

```
location /private {
  deny all;
}
```

Zapisz i wyjdź.

#### 3. Załaduj ponownie Nginx

W Ubuntu możesz uruchomić `sudo service nginx restart`. Jeśli masz jakieś błędy, prawdopodobnie przekręciłeś plik konfiguracyjny.<br>
Teraz [sprawdź](#test-it) czy wszystko działa.

</details>

## Inne serwery
<details><summary>Pokaż / ukryj</summary>

Użyj Google

</details>

## Sprawdź to
<details><summary>Pokaż / ukryj</summary>

Nie powinno być możliwości dostępu do tych adresów URL i wyświetlenia strony błędu<br>
(Zastąp example.com twoim adresem do TS-website)

- `example.com/private/` (główny katalog private)
- `example.com/private/dbconfig.php` (plik)
- `example.com/private/php` (katalog)
- `example.com/private/php/load.php` (plik wewnątrz katalogu)

</details>

##### Przetłumaczona instrukcja z [angielskiej](https://github.com/Wruczek/ts-website/wiki/%5BEN%5D-Securing-private-directory) na polski przez [toster234](https://github.com/toster234)