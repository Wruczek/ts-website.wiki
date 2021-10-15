**Jest to krótka instrukcja instalacji TS-website 2.0**

### Wymagania
<details><summary>Pokaż / ukryj</summary>

#### Ogólne:
- Hosting www, VPS lub serwer dedykowany z zainstalowanym Apache lub nginx
- Dostęp do serwera (za pośrednictwem SSH lub FTP)
- Klient FTP (niepotrzebne, jeśli używasz metody dla „baławnów”)

#### Minimalne:
- PHP w wersji 7.2 - 7.4 (PHP 8 nie jest jeszcze wspierane)
- Serwer TeamSpeak 3.10.0 (build `1564054246`) lub nowszy
- Włączone rozszerzenia: `mbstring`, `json`, `pdo_mysql`, `curl`

#### Zalecana konfiguracja
- Ubuntu 18.04+, PHP 7.2+, nginx
</details>

---

### Jak zainstalować stronę TS-website 2 - w skrócie
<details><summary>Pokaż / ukryj</summary>

1. Pobierz najnowszą wersję z [releases page](https://github.com/Wruczek/ts-website/releases)
2. Rozpakuj
3. Przenieś go do katalogu WWW
4. Otwórz przeglądarkę i przejdź do TS-website, kontynuuj instalację
</details>

---

### Wersja dla bałwanów - krok po kroku z komendami
<details><summary>Pokaż / ukryj</summary>

Jest to prosty samouczek z pokazanymi komendami dla bałwanów.

Czego będziesz potrzebować:
- Czysty serwer VPS z systemem Ubuntu 18.04 lub nowszym (im nowsza wersja tym lepiej)
- Dostęp do SSH ("putty")

#### Przygotowanie systemu
Zaktualizuj apt i uzyskaj niezbędne pakiety
```
sudo apt-get update
sudo apt-get install unzip
```

#### Instalowanie serwera WWW, PHP i bazy danych
Podążaj za tutorialem od DigitalOcean.
- [Tutorial for Ubuntu 18.04](https://www.digitalocean.com/community/tutorials/how-to-install-linux-nginx-mysql-php-lemp-stack-ubuntu-18-04)
- [Tutorial for Ubuntu 20.04](https://www.digitalocean.com/community/tutorials/how-to-install-linux-nginx-mysql-php-lemp-stack-on-ubuntu-20-04)

**Następnie:**

Sprawdź wersję PHP:
```
php -v
```
Musisz posiadać PHP w wersji 7.2 lub nowszej.

Zainstaluj dodatkowe pakiety PHP:
```
sudo apt-get install php-mbstring php-curl
```
Wejdź w MySQL: `sudo mysql` lub `sudo mysql -u root -p`, podaj hasło.

Stwórz bazę danych i wyjdź z MySQL:
```
CREATE DATABASE tswebsite;
exit
```

#### Instalacja TS-website

1. Udaj się do [releases page](https://github.com/Wruczek/ts-website/releases) i skopiuj link do najnowszego wydania zip ([tak jak tutaj](https://i.imgur.com/vEnVn1s.png))
2. Wybierz, w jaki sposób chcesz zainstalować TS-website:

#### W folderze głównym (na przykład https://wruczek.tech)
```
cd /var/www/html
sudo wget wklej_link_do_release_tutaj
sudo unzip ts-website-*.zip
sudo rm ts-website-*.zip
sudo mv -v ts-website/* .
sudo rmdir ts-website
sudo chown www-data:www-data -R .
```

#### W podkatalogu (na przykład https://wruczek.tech/ts-website)
```
cd /var/www/html
sudo wget wklej_link_do_release_tutaj
sudo unzip ts-website-*.zip
sudo rm ts-website-*.zip
sudo chown www-data:www-data -R ts-website
```

#### Gotowe!
Ponownie odwiedź swoją stronę w przeglądarce internetowej, aby rozpocząć proces instalacji.<br>
Jeśli zainstalowałeś TS-website w podkatalogu, odwiedź `http://twoj-serwer/ts-website`

Baw się dobrze!

</details>

---

### Konfiguracja statusu administracji
<details><summary>Pokaż / ukryj</summary>

W konfiguracji, po prostu dodaj identyfikatory grup pod nazwą `adminstatus_groups`. Dodaj TYLKO przecinki między identyfikatorami (jest to JSON)
Przykład:
```json
[6,59,23,40]
```
</details>

---

### Szablon konfiguracji Assignera
<details><summary>Pokaż / ukryj</summary>

Do momentu wypuszczenia panelu administracyjnego użyj tego szablonu jako przykład konfiguracji assignera.<br>
Skopiuj i wklej to do tabeli config, w `assignerConfig`.

```json
[
    {
        "name": "Country",
        "icon": "fas fa-globe",
        "max": 1,
        "groups": [
            6,
            59,
            12,
            11,
            388
        ]
    },
    {
        "name": "4 fun",
        "icon": "fas fa-gamepad",
        "max": 3,
        "groups": [
            14,
            15,
            620,
            61,
            625,
            18
        ]
    }
]
```
</details>

---

### Hosting the font-end libraries yourself (no external dependencies)
<details><summary>Show / hide</summary>

You will need to find, download, and host the files yourself.

Rough explanation can be found [here](https://github.com/Wruczek/ts-website/issues/185).
</details>

##### Przetłumaczona instrukcja z [angielskiej](https://github.com/Wruczek/ts-website/wiki/%5BEN%5D-Website-Installation) na polski przez [toster234](https://github.com/toster234)