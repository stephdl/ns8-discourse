# ns8-discourse

[English](README.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · **Deutsch**

[Discourse](https://www.discourse.org/)-Community-Forum für
[NethServer 8](https://github.com/NethServer/ns8-core). Mitglieder eröffnen Themen, antworten,
folgen Kategorien und werden per E-Mail benachrichtigt. Sie melden sich mit einem
Discourse-Konto an, oder mit dem Konto eines OpenID-Connect-Anbieters wie Keycloak.

```mermaid
flowchart LR
    B[Browser] -- "https://host/" --> T["Traefik :443<br/>HTTP redirected to HTTPS"]
    subgraph NS8["NS8 node"]
        T --> D
        subgraph Pod["rootless pod discourse"]
            D["discourse-app<br/>nginx, Rails"]
            P[("postgresql-app")]
            R[("redis-app<br/>cache, jobs")]
            D --- P
            D --- R
        end
        D --- V[("discourse-shared<br/>uploads")]
        D -- "mail" --> S["cluster smarthost"]
    end
    D -. "optional login" .-> O["OpenID Connect<br/>provider"]
```

Das Modul betreibt das offizielle Image `discourse/discourse`, mit PostgreSQL
(`discourse/postgres`) und Redis im selben rootless Pod. Traefik veröffentlicht es unter einem
eigenen Hostnamen.

NS8 legt ein lokales Administratorkonto an, zu dessen Aktivierung keine E-Mail nötig ist. Die
Sprache des Forums, die Absenderadresse, der Mailserver und die OpenID-Connect-Anmeldung werden
auf der NS8-Seite Einstellungen festgelegt. Discourse sperrt diese Einstellungen auf seiner
eigenen Administrationsseite.

## Dokumentation

- [Administrationshandbuch](docs/de/admin-guide.md): für den NS8-Administrator. Installation,
  Einstellungen, OpenID Connect, E-Mail, Registrierung, Backup und Wiederherstellung,
  Aktualisierung, Fehlerbehebung.
- [Benutzerhandbuch](docs/de/user-guide.md): für die Forumsmitglieder. Registrieren oder anmelden,
  Profil, Themen, Benachrichtigungen.
- [Architektur](docs/de/architecture.md): Container, Einstellungen, Administratorkonto, OpenID
  Connect, Backup und Aktionen.

## Schnellstart

```sh
add-module ghcr.io/stephdl/discourse:latest 1
```

Die Ausgabe des Befehls liefert den Namen der Instanz, zum Beispiel `discourse1`. Füllen Sie
dann die Seite Einstellungen aus, oder führen Sie aus:

```sh
api-cli run module/discourse1/configure-module --data '{"host": "forum.example.org", "lets_encrypt": false, "admin_username": "admin", "admin_email": "admin@example.org", "admin_password": "Very-l0ng-Passw0rd!", "default_locale": "en", "notification_email": "", "oidc_enabled": false}'
```

Let's Encrypt benötigt für `host` einen gültigen öffentlichen Domainnamen, der auf den Knoten
zeigt. Setzen Sie `lets_encrypt` nur dann auf `true`, sonst schlägt die Zertifikatsanforderung
fehl.

Der erste Start führt die Datenbankmigrationen aus und baut die Assets, das dauert ein bis zwei
Minuten. Öffnen Sie dann `https://forum.example.org/` und melden Sie sich mit dem
Administratorkonto an.

Konfigurieren Sie den Smarthost des Clusters, bevor Sie das Forum öffnen: ohne ihn kann sich
niemand mit einem Discourse-Konto registrieren oder ein Passwort zurücksetzen.

## Bekannte Einschränkungen

- Standardmäßig kann sich jeder registrieren. Schränken Sie das in der Discourse-Administration
  ein, wenn das Forum privat ist.
- Das Speichern der Einstellungen startet Discourse neu. Das Forum ist nicht erreichbar, während
  es erneut startet.
- Let's Encrypt wird nach einer Wiederherstellung oder einem Verschieben ausgeschaltet.
  Schalten Sie es in den Einstellungen wieder ein.
- Das Antworten per E-Mail wird vom Modul nicht eingerichtet.
- Die automatischen Backups von Discourse sind ausgeschaltet. Das NS8-Backup deckt das Forum ab.

## Tests

Die Robot-Framework-Tests in [tests/](tests/) laufen auf einem NS8-Knoten, in einem von zwei
Szenarien:

- `install` installiert das zu testende Image auf einem sauberen Knoten.
- `update` installiert das Release der stephdl-Forge und hebt es dann mit `update-module` auf das
  zu testende Image. Es prüft, dass Discourse antwortet und dass das Administratorkonto erhalten
  bleibt.

Beide prüfen die Passwortregeln, die Konfiguration, die Route durch Traefik, das
Administratorkonto und eine erneute Konfiguration ohne Passwort. Die CI führt beide Szenarien
aus. `test-module.sh` führt das Szenario `install` aus:

```sh
./test-module.sh <leader address> ghcr.io/stephdl/discourse:latest
```

## Übersetzungen

Die Oberfläche ist ins Englische, Französische, Italienische, Deutsche, Spanische,
Portugiesische, brasilianische Portugiesisch und Baskische übersetzt, in
`ui/public/i18n/<lang>/translation.json`. Diese README und die Seiten in `docs/` sind ins
Französische, Spanische, Italienische und Deutsche übersetzt, in `README.<lang>.md` und
`docs/<lang>/`.
