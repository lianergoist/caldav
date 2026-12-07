# Kalenderportal til Radicale (caldav.rpix.dk)

[English](README.md) | **Dansk**

Lille PHP-app der lader folk oprette en Radicale-konto med e-mailbekræftelse,
nulstille glemt adgangskode og slette konto + data. Brugerne skrives til Radicales htpasswd-fil (bcrypt).

Krav: PHP 8.1+, `php-sqlite3`, `php-curl`, og `mail()` der kan sende (postfix på samme server).

## Mappestruktur

```
/var/www/rpix.dk/caldav/
├── config.php        (kopi af config.sample.php, tilpasset)
├── lib.php
├── lang.php          (oversættelser da/en; dansk er standard, valget gemmes i en cookie)
├── home_layout.php   (fælles top/sidefod til informationssiderne index.php og davnotes.php)
├── data/             (SQLite + lock-fil, uden for webroden)
└── public/           (DocumentRoot: index.php og davnotes.php (information, home.css),
                       register.php, verify.php, login.php, logout.php, account.php,
                       reset.php, privacy.php, terms.php (konto, style.css))
```

## 1. Rettigheder til htpasswd

PHP (www-data) skal kunne skrive filen, Radicale skal kunne læse den. Appen skriver atomisk via en
temp-fil i samme mappe, så **mappen** skal være skrivbar for www-data. Brug en dedikeret mappe med
setgid, så nye filer arves til Radicales gruppe:

```bash
sudo mkdir -p /etc/radicale/users
sudo cp <din-nuværende-htpasswd> /etc/radicale/users/users
sudo chown -R www-data:radicale /etc/radicale/users      # ret "radicale" til Radicales gruppe
sudo chmod 2775 /etc/radicale/users
sudo chmod 640 /etc/radicale/users/users

sudo mkdir -p /var/www/rpix.dk/caldav/data
sudo chown www-data:www-data /var/www/rpix.dk/caldav/data
sudo chmod 750 /var/www/rpix.dk/caldav/data
```

Bemærk: appen omskriver filen ved hver ændring og fjerner derfor evt. kommentarlinjer.
Eksisterende brugere med andre hashformater end bcrypt (`$2y$`) virker stadig i Radicale, men kan ikke
logge ind i portalen. Lav dem om med `htpasswd -B`.

## 2. Radicale (`config`)

```ini
[auth]
type = htpasswd
htpasswd_filename = /etc/radicale/users/users
htpasswd_encryption = bcrypt
delay = 1

[rights]
type = owner_only
```

Radicale kræver `passlib` og `bcrypt` til bcrypt (`pip install passlib bcrypt` i Radicales miljø).
Genstart Radicale én gang efter ændringen. Herefter genindlæses htpasswd løbende.

## 3. Portalens config

```bash
cp config.sample.php config.php
```

Ret `from_email`, `max_users` m.m. `radicale_url` er den adresse, brugerne får vist som server
(`https://caldav.rpix.dk/dav`, se `/dav/` i vhosten nedenfor). `radicale_internal_url` kan sættes til
`http://127.0.0.1:5232`, hvis Radicale lytter lokalt (så sletning ikke går ud over nettet).

## 4. Apache-vhost

Sådan ser `/etc/apache2/sites-available/caldav.rpix.dk-le-ssl.conf` ud på serveren. Http-udgaven
(`caldav.rpix.dk.conf`) sender bare alt videre til https.

```apache
<IfModule mod_ssl.c>
<VirtualHost *:443>
    ServerName caldav.rpix.dk
    DocumentRoot /var/www/rpix.dk/caldav/public

    ErrorLog  ${APACHE_LOG_DIR}/caldav.rpix.dk.error.log
    CustomLog ${APACHE_LOG_DIR}/caldav.rpix.dk.access.log combined

    <Directory /var/www/rpix.dk/caldav/public>
        Require all granted
        Options -Indexes
    </Directory>

    Header always set Strict-Transport-Security "max-age=31536000"

    # WebNotes (webklient til VJOURNAL) på /notes/. Den taler med Radicale via /dav/ nedenfor.
    # Gammel adresse: /noter/ sender videre til /notes/
    RedirectMatch 301 ^/noter(/.*)?$ /notes$1
    Alias /notes /var/www/rpix.dk/notes
    <Directory /var/www/rpix.dk/notes>
        Require all granted
        Options -Indexes
    </Directory>
    <Location /notes>
        Header always set Content-Security-Policy "default-src 'self'; frame-ancestors 'none'; base-uri 'none'; form-action 'none'"
        Header always set X-Content-Type-Options "nosniff"
        Header always set Referrer-Policy "no-referrer"
    </Location>

    # Autodiscovery (RFC 6764): programmer, der kun får "caldav.rpix.dk", finder selv Radicale
    RedirectMatch 301 ^/\.well-known/(caldav|carddav)/?$ /dav/

    # DAV-klienter (fx DavNotes), der får https://caldav.rpix.dk, spørger med PROPFIND på /.
    # Uden dette svarer portalen 200 med HTML. Browsere (GET) får stadig portalen.
    RewriteEngine On
    RewriteCond %{REQUEST_METHOD} ^(PROPFIND|REPORT)$
    RewriteRule ^/?$ /dav/ [R=301,L]

    # Radicale under /dav/ (portalen ligger på /). X-Script-Name får Radicale til at sætte /dav
    # foran sine adresser, så https://caldav.rpix.dk/dav/ kan bruges i kalenderprogrammer.
    RedirectMatch 301 ^/dav$ /dav/
    ProxyPass /dav/ http://localhost:5232/ retry=0
    ProxyPassReverse /dav/ http://localhost:5232/
    <Location /dav/>
        RequestHeader set X-Script-Name /dav
        RequestHeader set X-Forwarded-Port "%{SERVER_PORT}s"
        RequestHeader set X-Forwarded-Proto expr=%{REQUEST_SCHEME}
    </Location>

    # fælles certbot-certifikat for rpix.dk (dækker også caldav.rpix.dk)
    Include /etc/letsencrypt/options-ssl-apache.conf
    SSLCertificateFile /etc/letsencrypt/live/rpix.dk/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/rpix.dk/privkey.pem
</VirtualHost>
</IfModule>
```

`config.php`, `lib.php` og `data/` ligger uden for DocumentRoot og kan ikke hentes udefra.

Kræver `mod_alias`, `mod_rewrite`, `mod_proxy`, `mod_proxy_http` og `mod_headers`. Om WebNotes: se README i `/var/www/rpix.dk/notes`.

## 5. Mail

Bekræftelses- og nulstillingsmails sendes med `mail()` fra `noreply@rpix.dk`. Sørg for SPF og DKIM på
rpix.dk, ellers havner de nemt i spam hos Gmail/Outlook.

## 6. Test før du åbner for andre

1. Opret en testkonto, bekræft via mailen, log ind i en kalenderklient.
2. Opret en kalender i klienten, og slet så kontoen i portalen. Tjek at mappen under
   `collection-root/<bruger>` er væk.
   Sletningen sker med HTTP `DELETE` på `/<bruger>/` med brugerens eget login. Hvis Radicale afviser det
   hos dig, bliver kontoen ikke slettet, og brugeren får en fejl, så der ikke efterlades forældreløse data.
3. Prøv "glemt adgangskode".
4. Overvej fail2ban på Radicales logfil (mislykkede logins) ud over portalens indbyggede forsøgsgrænser.

## Sikkerhed i korthed

- Adgangskoder gemmes kun som bcrypt-hash (også i ventende tilmeldinger); tokens gemmes som SHA-256.
- Bekræftelse og nulstilling kræver en POST (mailscannere kan ikke "bruge" linket ved at hente det).
- CSRF-token på alle formularer, sessionscookie med Secure/HttpOnly/SameSite, CSP-header.
- Forsøgsgrænser pr. IP, pr. konto og pr. mailadresse; honeypot-felt mod simple bots.
- Svar afslører ikke, om en e-mailadresse allerede har en konto.
- Sletning af konto kræver nuværende adgangskode.

## Privatlivspolitik og brugsvilkår

`public/privacy.php` og `public/terms.php` viser teksterne fra `legal.php` (da/en). Navn, kontaktmail,
hostingfirma og opbevaringstider står i `config.php` (`controller_name`, `contact_email`,
`hosting_provider`, `web_log_days`, `server_log_days`, `inactive_days`, `legal_updated`).
Ved tilmelding skal brugeren sætte kryds ved vilkårene. Afsnittet om sletning af inaktive konti vises kun,
når `inactive_days` er over 0. Ret `legal_updated` og giv brugerne besked ved væsentlige ændringer.

`server_log_days` skal passe med journald, f.eks. `/etc/systemd/journald.conf.d/retention.conf`:
`[Journal]` / `MaxRetentionSec=3month`, og derefter `systemctl restart systemd-journald`.

## Venteliste

Der er plads til `max_users` brugere (inkl. admin). Når der er fuldt, viser `register.php` i stedet en
venteliste. Man skal bekræfte sin adresse via et link i en mail (`waitlist.php`), før man kommer på listen.

- Bliver en plads ledig, får den første på listen en mail med et personligt link, der holder pladsen i
  `waitlist_invite_days` dage. Med linket oprettes kontoen direkte. Bruges det ikke, går pladsen videre.
- Pladser, der er lovet væk til ventelisten, kan ikke tages af almindelige tilmeldinger.
- Alle mails fra ventelisten har et afmeldingslink.
- Invitationer sendes, når nogen kommer på listen, sletter deres konto, og hver nat fra `bin/inactive.php`.
  Hvis invitationer skal sendes hurtigere, fx når en invitation udløber, eller når `max_users` sættes op,
  så kør `bin/waitlist.php` hver time som www-data, f.eks. i `/etc/cron.d/caldav-waitlist`:

  ```
  23 * * * * www-data /usr/bin/php /var/www/rpix.dk/caldav/bin/waitlist.php 2>&1 | /usr/bin/logger -t caldav-waitlist
  ```

## Statistik

`php bin/stats.php` viser antal brugere i forhold til `max_users`, ledige pladser, ventelisten og hvor
mange der har været aktive de sidste 7, 30 og 90 dage. Den viser kun tal, ingen adresser, og ændrer
ikke noget. Aktiviteten opdateres hver nat af `bin/inactive.php`.

## Sletning af inaktive konti

`bin/inactive.php` køres hver nat kl. 4.17 som root fra `/etc/cron.d/caldav-inactive`. Loggen ses med
`journalctl -t caldav-inactive`.

- Aktivitet = et vellykket login i Radicale (alle synkroniseringer) eller et login i portalen.
- Advarsel på mail `inactive_warn_days` før sletning. Der slettes tidligst `inactive_warn_days` efter advarslen.
- Ved sletning fjernes brugeren fra htpasswd, og data flyttes til `/var/lib/radicale/deleted/`, hvor de
  ligger i `inactive_keep_days` dage. Fortryd: flyt mappen tilbage til `collection-root/<bruger>` og opret
  brugeren igen.
- `inactive_exempt` slettes aldrig. Konti, hvis navn ikke er en mailadresse, slettes heller ikke automatisk.
- Nødstop (mail til `contact_email`): hvis journalen ikke kan læses, hvis der ikke er set et login i 3
  døgn, eller hvis mere end 20 % (mindst 3) af konti ville blive slettet på én gang.
- `inactive_dry_run => true` skriver kun i loggen, hvad der ville ske. `--dry-run` og `--live` på
  kommandolinjen overstyrer det.

## Radicale i et virtualenv, og opgradering

Ubuntus pakke med Radicale halter efter og ligger i universe, hvor sikkerhedsrettelser ikke er garanteret.
Derfor kører Radicale fra et virtualenv med en fast version, f.eks. `/opt/radicale-3.9.3`, og
`/opt/radicale` er et symlink til den version, der er i brug. Systemd-tjenesten
(`/etc/systemd/system/radicale.service`) har `ExecStart=/opt/radicale/bin/python -m radicale`.

```
python3 -m venv /opt/radicale-3.9.3
/opt/radicale-3.9.3/bin/pip install "radicale[bcrypt]==3.9.3"
ln -sfn radicale-3.9.3 /opt/radicale
```

`bin/radicale-check.php` tjekker hver uge, om der er en ny version på PyPI, og kører
[pip-audit](https://pypi.org/project/pip-audit/) (installeret i `/opt/pip-audit`) mod Radicales pakker.
Den sender en mail til `contact_email`, men opgraderer ikke selv, for selv små versioner af Radicale kan
ændre config eller adfærd. Cron, f.eks. `/etc/cron.d/caldav-radicale-check`:

```
41 6 * * 1 www-data /usr/bin/php /var/www/rpix.dk/caldav/bin/radicale-check.php 2>&1 | /usr/bin/logger -t caldav-radicale-check
```

### Opgradering af Radicale

1. Læs [CHANGELOG](https://github.com/Kozea/Radicale/blob/master/CHANGELOG.md) for alle versioner siden
   den installerede. Kig især efter "Breaking", config-ændringer, regler for brugernavne og ændringer i
   htpasswd/bcrypt og i loglinjen `Successful login: '<bruger>' (`, som `bin/inactive.php` læser.
2. Byg den nye version ved siden af: `python3 -m venv /opt/radicale-X.Y.Z` og
   `/opt/radicale-X.Y.Z/bin/pip install "radicale[bcrypt]==X.Y.Z"`.
3. Test på en kopi af data: kopiér `/var/lib/radicale/collections` til en midlertidig mappe og kør
   `runuser -u radicale -- /opt/radicale-X.Y.Z/bin/python -m radicale --config /etc/radicale/config --storage-filesystem-folder <kopi> --verify-storage`.
   Start eventuelt en testserver med `--server-hosts 127.0.0.1:5299` og en test-htpasswd
   (`--auth-htpasswd-filename`), og prøv login, oprettelse af en samling og sletning af en bruger.
   Slet kopien bagefter, for den indeholder brugernes data.
4. `systemctl stop radicale`, tag en backup
   (`(umask 077; tar -czpf /root/radicale-backup-<dato>.tar.gz /var/lib/radicale /etc/radicale /etc/systemd/system/radicale.service)`,
   så kun root kan læse den, for den indeholder brugernes data og htpasswd),
   skift symlinket med `ln -sfn radicale-X.Y.Z /opt/radicale`, og `systemctl start radicale`.
5. Tjek `journalctl -u radicale` for fejl og for `Successful login` fra rigtige brugere. Fra 3.9.3 advarer
   Radicale ved opstart om, at den indbyggede server kun er til lokal test. Den kan ignoreres her, fordi
   Radicale kun lytter på 127.0.0.1 bag Apache.
6. Fortryd: `ln -sfn radicale-<gammel version> /opt/radicale` og `systemctl restart radicale`. Er data
   blevet ødelagt, så pak også backuppen ud. Den gamle mappe kan slettes, når den nye har kørt et stykke tid.

## Licens

MIT, se [LICENSE](LICENSE).
