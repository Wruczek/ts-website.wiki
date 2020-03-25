**Jest to krótka instrukcja instalacji TS-website 2.0**

### Wymagania
<details><summary>Pokaż / ukryj</summary>

#### Ogólne:
- Hosting www, VPS lub serwer dedykowany z zainstalowanym Apache lub nginx
- Dostęp do serwera (za pośrednictwem SSH lub FTP)
- Klient FTP (niepotrzebne, jeśli używasz metody dla „baławnów”)

#### Minimalne:
- Wersja PHP 5.5 lub nowsza (Niedługo minimalną wersją będzie 7.0)
- Włączone rozszerzenia: `mbstring`, `json`, `pdo_mysql`, `curl`

#### Zalecana konfiguracja
- Ubuntu 16.04+, PHP 7.0+, nginx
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
- Czysty serwer VPS z systemem Ubuntu 16.04 lub nowszym
- Dostęp SSH do serwera ("putty")

#### Przygotowanie systemu
Zaktualizuj apt i uzyskaj niezbędne pakiety
```
sudo apt-get update
sudo apt-get install unzip
```

#### Instalowanie serwera WWW, PHP i bazy danych
Podążaj za tutorialem od DigitalOcean.
- [Tutorial dla Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/how-to-install-linux-nginx-mysql-php-lemp-stack-in-ubuntu-16-04)
- [Tutorial dla Ubuntu 18.04](https://www.digitalocean.com/community/tutorials/how-to-install-linux-nginx-mysql-php-lemp-stack-ubuntu-18-04)

**Następnie:**
Zainstaluj kilka dodatkowych pakietów PHP:
```
sudo apt-get install php-mbstring php-curl
```
Get into MySQL: `sudo mysql` or `sudo mysql -u root -p`, provide your password.

Create the database and quit MySQL:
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
Do momentu wypuszczenia panelu administracyjnego użyj tego szablonu jako przykład konfiguracji assignera:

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

##### Przetłumaczona instrukcja z [angielskiej](https://github.com/Wruczek/ts-website/wiki/%5BEN%5D-Website-Installation) na polski przez [toster234](https://github.com/toster234)