# Administrationshandbuch

[English](../admin-guide.md) · [Français](../fr/admin-guide.md) · [Español](../es/admin-guide.md) · [Italiano](../it/admin-guide.md) · **Deutsch**

Dieses Handbuch ist für den NS8-Administrator, der das Forum betreibt. Die Forumsmitglieder
haben ein eigenes [Benutzerhandbuch](user-guide.md). Wie das Modul intern funktioniert, steht in
der [Architektur](architecture.md).

Die Beispiele verwenden die Instanz `discourse1`.

## Installation

```sh
add-module ghcr.io/stephdl/discourse:latest 1
```

Die Ausgabe des Befehls liefert den Namen der Instanz, zum Beispiel `discourse1`.

Das Volume `discourse-shared` kann bei der Installation auf eine zusätzliche Festplatte gelegt
werden. Es enthält die Uploads der Mitglieder. Mehrere Instanzen können auf einem Knoten laufen,
jede mit eigenem Hostnamen.

## Seiten des Moduls

**Status** zeigt die Dienste, die Images und die Volumes, mit einer Schaltfläche zum Öffnen des
Forums.

**Einstellungen** enthält den Hostnamen, Let's Encrypt, das Administratorkonto, die
Standardsprache, die Absenderadresse und die OpenID-Connect-Anmeldung. Die Seite zeigt auch, ob
der Smarthost des Clusters eingerichtet ist.

**Über** zeigt die Discourse-Version neben der Modulversion.

## Einstellungen

Füllen Sie die Seite Einstellungen aus, oder führen Sie `configure-module` aus:

```sh
api-cli run module/discourse1/configure-module --data - <<EOF
{
  "host": "forum.example.org",
  "lets_encrypt": true,
  "admin_username": "admin",
  "admin_email": "admin@example.org",
  "admin_password": "Very-l0ng-Passw0rd!",
  "default_locale": "en",
  "notification_email": "",
  "oidc_enabled": false
}
EOF
```

Lesen Sie die Einstellungen mit `api-cli run module/discourse1/get-configuration`. Der Befehl
gibt niemals die Passwörter zurück, sondern nur, ob sie gesetzt sind. Er liefert auch die
Weiterleitungs-URI für OpenID Connect.

### Felder

`host`, `lets_encrypt`, `admin_username`, `admin_email`, `default_locale` und `oidc_enabled` sind
immer erforderlich.

- `host`: Hostname des Forums, mit mindestens einem Punkt. Er darf nicht von einer anderen Route
  in Traefik verwendet werden. HTTP wird immer auf HTTPS umgeleitet.
- `lets_encrypt`: ein Let's-Encrypt-Zertifikat anfordern (true/false). Benötigt einen
  öffentlichen Namen, der auf den Knoten zeigt.
- `admin_username`: Benutzername des lokalen Administrators. 3 bis 20 Zeichen: Buchstaben,
  Ziffern, Punkt, Bindestrich und Unterstrich. Er muss mit einem Buchstaben oder einer Ziffer
  enden.
- `admin_email`: E-Mail-Adresse des lokalen Administrators.
- `admin_password`: Passwort des lokalen Administrators. Bei der ersten Konfiguration
  erforderlich. Lassen Sie es später weg, um das aktuelle zu behalten. Mindestens 15 Zeichen,
  mit einem Kleinbuchstaben, einem Großbuchstaben, einer Ziffer und einem Symbol. Keine
  Zeilenumbrüche oder Steuerzeichen.
- `default_locale`: Sprache der Forumsseiten und E-Mails, wie `en`, `fr`, `it` oder `pt_BR`.
  Jedes Mitglied kann sie in seinen Einstellungen ändern.
- `notification_email`: Absenderadresse der Forums-E-Mails. Leer bedeutet `noreply@<host>`.
- `oidc_enabled`: die Anmeldung über einen OpenID-Connect-Anbieter einschalten (true/false).
- `oidc_discovery_url`: die `.well-known/openid-configuration`-Adresse des Anbieters, in http
  oder https. Mit OpenID Connect erforderlich.
- `oidc_client_id`: die beim Anbieter registrierte Client-ID. Mit OpenID Connect erforderlich.
- `oidc_client_secret`: das Client-Secret. Beim ersten Einschalten von OpenID Connect
  erforderlich. Lassen Sie es später weg, um das aktuelle zu behalten.

### Validierungsfehler

| Fehler | Bedeutung |
| --- | --- |
| `domain_already_used_in_traefik` | eine andere Anwendung verwendet diesen Hostnamen |
| `admin_password_required` | erste Konfiguration ohne Passwort |
| `admin_password_weak` | Passwort zu kurz, oder eine Zeichenart fehlt |
| `admin_password_invalid_chars`, `oidc_client_secret_invalid_chars` | Zeilenumbruch oder Steuerzeichen |
| `admin_username_already_used`, `admin_email_already_used` | ein anderes Discourse-Konto hat den Wert bereits |
| `oidc_discovery_url_required`, `oidc_client_id_required`, `oidc_client_secret_required` | OpenID Connect ist ohne diesen Wert eingeschaltet |

### Was beim Speichern passiert

Das Speichern startet Discourse neu, wenn es läuft: es liest seine Einstellungen nur beim Start.
Das Forum ist nicht erreichbar, während es erneut startet. Danach erstellt oder aktualisiert das
Modul das Administratorkonto.

Das Administratorkonto wird über seine ID nachverfolgt. Ein neuer Benutzername oder eine neue
E-Mail-Adresse benennt dasselbe Konto um, es entsteht niemals ein zweiter Administrator. Wenn
jemand dieses Konto in Discourse löscht, schlägt das nächste Speichern fehl und die Seite
Einstellungen verlangt ein neues Passwort: das Modul legt das Konto dann erneut an.

Die in NS8 festgelegten Einstellungen erreichen Discourse als `DISCOURSE_*`-Variablen. Discourse
sperrt sie auf seiner eigenen Administrationsseite. Ändern Sie sie auf der NS8-Seite
Einstellungen.

## Registrierung und Zugriff

Standardmäßig lässt Discourse jeden ein Discourse-Konto registrieren, und das Modul behält diese
Voreinstellung bei. Für ein privates Forum öffnen Sie die Discourse-Administration und dort die
Anmeldeeinstellungen:

- **invite only** (nur auf Einladung): nur eingeladene Personen können beitreten.
- **must approve users** (Benutzer müssen genehmigt werden): ein Administrator genehmigt jedes
  neue Konto.
- **login required** (Anmeldung erforderlich): Besucher sehen nichts, bevor sie sich anmelden.

Die Registrierung mit einem Discourse-Konto muss per E-Mail bestätigt werden. Ohne den Smarthost
des Clusters kann sich niemand auf diesem Weg registrieren oder ein Passwort zurücksetzen.

## OpenID Connect

```mermaid
sequenceDiagram
    participant U as Member
    participant D as Discourse
    participant P as OpenID Connect provider
    U->>D: Log in with OpenID Connect
    D->>P: redirect, scope openid profile email
    U->>P: user name and password
    P-->>D: /auth/oidc/callback with a code
    D->>P: code and client secret
    P-->>D: name and email
    D-->>U: logged in, account created at the first login
```

Registrieren Sie Discourse beim Anbieter als vertraulichen Client, mit dieser
Weiterleitungs-URI:

```text
https://<host>/auth/oidc/callback
```

Die Seite Einstellungen zeigt die genaue URI. Schalten Sie dann OpenID Connect in den
Einstellungen ein, mit der URL des Discovery-Dokuments, der Client-ID und dem Client-Secret.

Mitglieder erhalten bei ihrer ersten Anmeldung ein Discourse-Konto, mit dem Namen und der
E-Mail-Adresse, die der Anbieter liefert. Discourse verlangt keine Bestätigung dieser Angaben.
Lokale Konten funktionieren weiterhin, so kann sich der NS8-Administrator immer anmelden, auch
wenn der Anbieter nicht erreichbar ist.

Discourse ruft keine Dokumente von privaten Adressen ab. Das Modul erlaubt den Host der
Discovery-URL, sodass ein Anbieter im LAN funktioniert. Das Discovery-Dokument wird bei jedem
Start von Discourse erneut gelesen.

## E-Mail

Discourse sendet seine E-Mails über den Smarthost des Clusters, wenn dieser eingerichtet ist:
Registrierung, Zurücksetzen des Passworts, Benachrichtigungen und Zusammenfassungen. Eine
Änderung des Smarthosts startet Discourse neu.

Ein Smarthost auf dem Knoten selbst, `127.0.0.1` oder `localhost`, wird aus dem Pod ohne
Zertifikatsprüfung erreicht, da das Zertifikat nicht zur internen Adresse passen kann.

## Backup, Wiederherstellung, Klonen und Verschieben

Das Backup enthält einen Dump der Datenbank, die Geheimnisse (Datenbankpasswort, geheimer
Rails-Schlüssel, OpenID-Connect-Secret) und das Volume `discourse-shared`. Redis enthält nur
Caches und Job-Warteschlangen: es wird nicht gesichert.

Die automatischen Backups von Discourse sind ausgeschaltet: das NS8-Backup deckt bereits die
Datenbank und die Uploads ab.

Eine Wiederherstellung bringt die Einstellungen, die Beiträge, die Uploads und das
Administratorpasswort zurück. Let's Encrypt wird ausgeschaltet, weil der Host auf dem neuen
Knoten möglicherweise nicht öffentlich auflösbar ist. Schalten Sie es in den Einstellungen
wieder ein. Wenn eine andere Anwendung den Hostnamen noch verwendet, startet die
wiederhergestellte Instanz ohne Route: legen Sie in den Einstellungen einen neuen Hostnamen fest.

Ein Klon behält den Hostnamen seiner Quelle und erhält keine Traefik-Route. Legen Sie in den
Einstellungen einen neuen Hostnamen fest, um ihn erreichbar zu machen. Beim Verschieben bleibt
der Hostname erhalten, Let's Encrypt ist wie nach einer Wiederherstellung ausgeschaltet.

## Aktualisierung

Das Discourse-Image führt beim Start die Datenbankmigrationen aus, wenn sich seine Version
ändert. Sichern Sie die Instanz vor der Aktualisierung auf eine neue Discourse-Serie.

Renovate öffnet die Pull Requests für die Image-Aktualisierungen. Discourse bleibt auf seiner
ESR-Linie, den Tags `YYYY.M.P`, und eine neue Serie wird niemals automatisch gemergt. Auch eine
neue Redis-Hauptversion wird von Hand geprüft. Die Seite Über zeigt die Discourse-Version.

Nach einer Aktualisierung wendet das Modul ein Administratorpasswort an, das noch aussteht, weil
beim Speichern Discourse nicht lief.

## Deinstallation

```sh
remove-module --no-preserve discourse1
```

## Fehlerbehebung

Die Umgebung des Moduls anzeigen:

```sh
runagent -m discourse1 env
```

Die an Discourse übergebenen Einstellungen anzeigen, ohne die Geheimnisse:

```sh
runagent -m discourse1 podman exec discourse-app env | grep ^DISCOURSE_ | grep -v 'PASSWORD\|SECRET'
```

Eine Rails-Konsole starten:

```sh
runagent -m discourse1 podman exec -ti -u discourse -w /var/www/discourse discourse-app bundle exec rails console
```

Das Rails-Log lesen:

```sh
runagent -m discourse1 podman exec discourse-app tail -f /shared/log/rails/production.log
```

Der erste Start führt die Migrationen aus und baut die Assets. Das Modul wartet bis zu 15
Minuten darauf, dass Discourse antwortet, bevor es das Administratorkonto anwendet.

Es kommt keine E-Mail an: prüfen Sie den Smarthost in den Cluster-Einstellungen. Die Seite
Einstellungen des Moduls zeigt an, ob er eingerichtet ist.

OpenID Connect schlägt fehl: prüfen Sie die Weiterleitungs-URI beim Anbieter und ob der Knoten
die Discovery-URL erreicht.
