Es ist wichtig das Verzeichnis `/private/` vor Aufrufen abzusichern. Im nachfolgenden wird dir erklärt wie.

## Apache
<details><summary>Zeigen / Verbergen</summary>

Als erstes wenn du eine `.htaccess` Datei im /private/ Verzeichnis hast ist dieses Wahrscheinlich schon gesperrt. [Teste es](#test-it) um es herrauszufinden.

Wenn nicht, befolge bitte diese Anleitung. Bitte bedenke diese Anleitung wurde unter Ubuntu ausprobiert, bei anderen System können die Pfade abweichen.

#### 1. Bearbeite deine Seiten Datei
Du hast eine `.conf` Datei in deinem `/etc/apache2/sites-available/` Ordner. (meine hieß `000-default.conf`). Öffne sie in deinem Editor.

#### 2. Sperre das private Verzeichnis
Füge folgenden Code in den `<VirtualHost>` Block. Bedenke den absoluten Pfad auf deinen anzupassen!

```
<Directory /var/www/html/private>
   Order Deny,allow
   Deny from all
</Directory>
```

Speichere deine Änderungen und beende deinen Editor.

#### 3. Apache neustarten

In Ubuntu musst du zum Neustarten `sudo service apache2 restart` eingeben. Wenn du irgendwelche Fehler erhälst hast du wahrscheinlich noch was anderes geändert.<br>
Nun [teste](#teste-es) ob alles funktioniert.

</details>

## Nginx
<details><summary>Anzeigen / Verstecken</summary>

#### 1. Bearbeite deine Seiten Datei
Finde deine Seiten Datei, Standardmäßig ist es die `/etc/nginx/sites-available/default`. Öffne sie in deinem Editor.

#### 2. Sperre das private Verzeichnis
Füge folgenden Code in den `server` Block. Bedenke den absoluten Pfad auf deinen anzupassen!

```
location /private {
  deny all;
}
```
Speichere deine Änderungen, und schließe deinen Editor.

#### 3. Reload Nginx

In Ubuntu musst du zum Neustarten `sudo service nginx restart` eingeben. Wenn du irgendwelche Fehler erhälst hast du wahrscheinlich noch was anderes geändert.<br>
Nun [teste](#teste-es) ob alles funktioniert.

</details>

## Andere Webserver
<details><summary>Anzeigen / Verstecken</summary>

Benutze Google.

</details>

## Teste es
<details><summary>Anzeigen / Verstecken</summary>

Sofern du folgende URLs aufrufst dürfest du eine Fehlermeldung erhalten.<br>
(Verändere example.com mit der URL zu deiner TS-Website Installation.)

- `example.com/private/` (Stammverzeichnis von /private/)
- `example.com/private/dbconfig.php` (Datei)
- `example.com/private/php` (Verzeichnis)
- `example.com/private/php/load.php` (Datei in einem Verzeichnis)

</details>

