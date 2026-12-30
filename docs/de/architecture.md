# Architektur

[English](../architecture.md) · [Français](../fr/architecture.md) · [Español](../es/architecture.md) · [Italiano](../it/architecture.md) · **Deutsch**

Wie ns8-discourse intern funktioniert. Zur täglichen Nutzung des Moduls siehe das
[Administrationshandbuch](admin-guide.md).

## Netzwerk

```mermaid
flowchart LR
    B[Browser]
    O["OpenID Connect provider"]
    subgraph NS8["NS8 node"]
        T["Traefik :443"]
        SH["smarthost<br/>on the node or remote"]
        subgraph Pod["rootless pod discourse, slirp4netns"]
            D["discourse-app<br/>nginx :80, Rails"]
            P["postgresql-app<br/>127.0.0.1:5432"]
            R["redis-app<br/>127.0.0.1:6379"]
        end
    end
    B -- "https://host/" --> T -- "127.0.0.1:TCP_PORT" --> D
    D --> P
    D --> R
    D -- "SMTP" --> SH
    D -- "discovery, token" --> O
```

Der Core vergibt einen TCP-Port. Der Pod veröffentlicht nginx damit auf `127.0.0.1` des Knotens,
hinter Traefik. Sonst ist nichts offen. nginx lauscht nur auf IPv4, da das Pod-Netzwerk kein
IPv6 hat.

nginx vertraut dem Header `X-Forwarded-For` von Traefik. Ohne ihn würden die Ratenbegrenzungen
pro Adresse in Discourse alle Mitglieder als einen einzigen Client zählen.

Der Pod verwendet slirp4netns mit `allow_host_loopback`: das Loopback des Knotens ist im Pod
`10.0.2.2`. Ein Smarthost auf `127.0.0.1` oder `localhost` des Knotens wird dort erreicht, ohne
Zertifikatsprüfung.

## Komponenten

| Container | Image | Rolle |
| --- | --- | --- |
| `discourse-app` | `docker.io/discourse/discourse`, ESR-Linie | nginx, Rails, Sidekiq-Jobs |
| `postgresql-app` | `docker.io/discourse/postgres` | Datenbank `discourse`, mit den Erweiterungen, die Discourse benötigt |
| `redis-app` | `docker.io/redis` | Cache und Job-Warteschlangen, jede Minute in seinem Volume gespeichert |

### Systemd-Units

`discourse.service` erstellt den Pod und startet `postgresql-app.service` und
`redis-app.service`, die warten, bis ihr Server antwortet, danach `discourse-app.service`.

Bevor `discourse-app` startet, schreibt `discourse-config` die Datei `discourse.env` aus den
Moduleinstellungen und dem Smarthost des Clusters, und das zwischengespeicherte
OpenID-Connect-Discovery-Dokument wird aus Redis entfernt. Discourse liest seine Einstellungen
nur beim Start.

### Volumes und Dateien

| Volume oder Datei | Inhalt | Backup |
| --- | --- | --- |
| `discourse-shared` | Uploads | ja |
| `postgres-data` | PostgreSQL-Daten | über einen Dump |
| `redis-data` | Redis-Daten | nein |
| `secrets/postgres.env` | Datenbankpasswörter | ja |
| `secrets/discourse.env` | Datenbankpasswort, geheimer Rails-Schlüssel | ja |
| `secrets/oidc.env` | OpenID-Connect-Client-Secret | ja |
| `discourse.env` | Einstellungen, Smarthost-Passwort | nein, wird bei jedem Start neu geschrieben |

`create-module` erzeugt die Datenbankpasswörter und einen geheimen Rails-Schlüssel aus 128
Hexadezimalzeichen. Bei einer anderen Länge würde Discourse einen eigenen Schlüssel in Redis
behalten, das nicht gesichert wird.

## Einstellungen

`discourse-config` wandelt die Moduleinstellungen in `DISCOURSE_*`-Variablen um:

| Variable | Wert |
| --- | --- |
| `DISCOURSE_HOSTNAME`, `DISCOURSE_FORCE_HTTPS` | der Host, `true` |
| `DISCOURSE_NOTIFICATION_EMAIL` | der Absender, oder `noreply@<host>` |
| `DISCOURSE_DEFAULT_LOCALE` | die Sprache |
| `DISCOURSE_AUTOMATIC_BACKUPS_ENABLED` | `false` |
| `DISCOURSE_OPENID_CONNECT_*` | Discovery-URL, Client-ID, Scope `openid profile email` |
| `DISCOURSE_AUTH_SKIP_CREATE_CONFIRM` | `true` mit OpenID Connect |
| `DISCOURSE_ALLOWED_INTERNAL_HOSTS` | Host der Discovery-URL |
| `DISCOURSE_SMTP_*` | der Smarthost des Clusters, wenn er eingerichtet ist |

Eine auf diese Weise gesetzte Einstellung ist auf der Administrationsseite von Discourse
gesperrt.

## Administratorkonto

```mermaid
flowchart TD
    A["configure-module"] --> B["password in secrets/admin_password"]
    B --> C["restart discourse-app"]
    C --> D["discourse-apply-admin<br/>waits for /srv/status, up to 15 minutes"]
    D --> E["apply-admin.rb in rails runner"]
    E --> F{"account found<br/>by ID or email?"}
    F -- yes --> G["update name, email, password"]
    F -- "no, with password" --> H["create it"]
    F -- "no, without password" --> I["ask a new password in Settings"]
    G --> J["active, approved, admin,<br/>email confirmed"]
    H --> J
    J --> K["store ADMIN_ID, delete the password file"]
```

Das Passwort läuft niemals durch die Umgebung des Moduls. `configure-module` schreibt es nach
`secrets/admin_password`. `discourse-apply-admin` übergibt es in einer privaten env-Datei an
Rails und löscht es, sobald Discourse bestätigt. Wenn Discourse nicht läuft, wartet die Datei
auf das nächste Speichern oder die nächste Aktualisierung.

Bevor etwas gespeichert wird, fragt ein Validierungsschritt bei PostgreSQL ab, ob ein anderes
Konto den Benutzernamen oder die E-Mail-Adresse bereits hat.

## Backup und Wiederherstellung

```mermaid
flowchart LR
    P[("postgresql-app")] -- "pg_dump, custom format" --> F["state/discourse.pg_dump"]
    F --> R[("Restic backup")]
    S["secrets"] --> R
    V[("discourse-shared")] --> R
```

Vor dem Backup erstellt `module-dump-state` einen Dump der Datenbank. Es lässt das Backup
fehlschlagen, wenn die Datenbank nicht antwortet: ein Backup ohne den Dump ließe sich nicht
wiederherstellen. `module-cleanup-state` löscht den Dump danach.

`restore-module` kopiert die Einstellungen zurück. Es spielt den Dump in einem temporären
PostgreSQL-Container ohne Netzwerk ein: das Image erstellt die Rolle und die Erweiterungen, dann
lädt `pg_restore` den Rest als Rolle `discourse`. Danach führt es `configure-module` mit
ausgeschaltetem Let's Encrypt aus. Wenn eine andere Anwendung den Hostnamen verwendet, startet
es den Pod ohne Route.

`clone-module` ohne `replace` hört dort auf: der Klon hat keine Route, bis er einen neuen
Hostnamen erhält. Mit `replace`, also beim Verschieben, führt es `configure-module` mit
demselben Host und ausgeschaltetem Let's Encrypt aus.

## Events und Aktualisierung

`smarthost-changed` startet `discourse-app` neu, damit es die neuen Mail-Einstellungen liest.

`update-module.d/20restart` startet den Pod mit den neuen Images neu. Das Discourse-Image führt
seine Migrationen beim Start aus. Danach wendet es ein ausstehendes Administratorpasswort an,
falls vorhanden.

## Aktionen

| Aktion | Funktion |
| --- | --- |
| `create-module` | Datenbankpasswörter, geheimer Rails-Schlüssel |
| `configure-module` | validiert, setzt die Route, die Umgebung und die Geheimnisse, startet die Dienste, wendet das Administratorkonto an |
| `get-configuration` | liest die Einstellungen, die Weiterleitungs-URI und den Zustand des Smarthosts, niemals die Geheimnisse |
| `clone-module`, `restore-module` | Kopie und Wiederherstellung |
| `destroy-module` | nichts weiter, der Core entfernt die Route |
