# Architettura

[English](../architecture.md) · [Français](../fr/architecture.md) · [Español](../es/architecture.md) · **Italiano** · [Deutsch](../de/architecture.md)

Come funziona ns8-discourse al suo interno. Per l'uso quotidiano del modulo, vedere la
[guida per l'amministratore](admin-guide.md).

## Rete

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

Il core assegna una porta TCP. Con essa il pod pubblica nginx su `127.0.0.1` del nodo, dietro
Traefik. Non è aperto nient'altro. nginx è in ascolto solo su IPv4, perché la rete del pod non
ha IPv6.

nginx si fida dell'header `X-Forwarded-For` di Traefik. Senza di esso, i limiti di frequenza
per indirizzo di Discourse considererebbero tutti i membri come un unico client.

Il pod usa slirp4netns con `allow_host_loopback`: il loopback del nodo è `10.0.2.2` dentro il
pod. Uno smarthost su `127.0.0.1` o `localhost` del nodo viene raggiunto a questo indirizzo,
senza verifica del certificato.

## Componenti

| Container | Immagine | Ruolo |
| --- | --- | --- |
| `discourse-app` | `docker.io/discourse/discourse`, linea ESR | nginx, Rails, job di Sidekiq |
| `postgresql-app` | `docker.io/discourse/postgres` | database `discourse`, con le estensioni richieste da Discourse |
| `redis-app` | `docker.io/redis` | cache e code di lavoro, salvate ogni minuto nel suo volume |

### Unità systemd

`discourse.service` crea il pod e avvia `postgresql-app.service` e `redis-app.service`, che
attendono la risposta del rispettivo server, poi `discourse-app.service`.

Prima dell'avvio di `discourse-app`, `discourse-config` scrive `discourse.env` a partire dalle
impostazioni del modulo e dallo smarthost del cluster, e il documento di discovery di OpenID
Connect in cache viene rimosso da Redis. Discourse legge le impostazioni solo all'avvio.

### Volumi e file

| Volume o file | Contenuto | Backup |
| --- | --- | --- |
| `discourse-shared` | file caricati | sì |
| `postgres-data` | dati di PostgreSQL | tramite un dump |
| `redis-data` | dati di Redis | no |
| `secrets/postgres.env` | password del database | sì |
| `secrets/discourse.env` | password del database, chiave segreta di Rails | sì |
| `secrets/oidc.env` | secret client di OpenID Connect | sì |
| `discourse.env` | impostazioni, password dello smarthost | no, riscritto a ogni avvio |

`create-module` genera le password del database e una chiave segreta di Rails di 128 caratteri
esadecimali. Con un'altra lunghezza Discourse conserverebbe la propria chiave in Redis, che non
è incluso nel backup.

## Impostazioni

`discourse-config` trasforma le impostazioni del modulo in variabili `DISCOURSE_*`:

| Variabile | Valore |
| --- | --- |
| `DISCOURSE_HOSTNAME`, `DISCOURSE_FORCE_HTTPS` | l'host, `true` |
| `DISCOURSE_NOTIFICATION_EMAIL` | il mittente, oppure `noreply@<host>` |
| `DISCOURSE_DEFAULT_LOCALE` | la lingua |
| `DISCOURSE_AUTOMATIC_BACKUPS_ENABLED` | `false` |
| `DISCOURSE_OPENID_CONNECT_*` | URL di discovery, ID client, scope `openid profile email` |
| `DISCOURSE_AUTH_SKIP_CREATE_CONFIRM` | `true` con OpenID Connect |
| `DISCOURSE_ALLOWED_INTERNAL_HOSTS` | host dell'URL di discovery |
| `DISCOURSE_SMTP_*` | lo smarthost del cluster, quando è configurato |

Un'impostazione fornita in questo modo è bloccata nella pagina di amministrazione di Discourse.

## Account amministratore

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

La password non passa mai dall'ambiente del modulo. `configure-module` la scrive in
`secrets/admin_password`. `discourse-apply-admin` la passa a Rails in un file env privato, poi
la elimina quando Discourse conferma. Se Discourse non è in esecuzione, il file attende il
salvataggio o l'aggiornamento successivo.

Prima di salvare qualsiasi cosa, un passo di validazione chiede a PostgreSQL se un altro
account ha già il nome utente o l'email.

## Backup e ripristino

```mermaid
flowchart LR
    P[("postgresql-app")] -- "pg_dump, custom format" --> F["state/discourse.pg_dump"]
    F --> R[("Restic backup")]
    S["secrets"] --> R
    V[("discourse-shared")] --> R
```

Prima del backup, `module-dump-state` esegue il dump del database. Fa fallire il backup se il
database non risponde: un backup senza il dump non potrebbe essere ripristinato.
`module-cleanup-state` elimina il dump al termine.

`restore-module` ricopia le impostazioni. Ripristina il dump in un container PostgreSQL
temporaneo senza rete: l'immagine crea il ruolo e le estensioni, poi `pg_restore` carica il
resto con il ruolo `discourse`. Quindi esegue `configure-module` con Let's Encrypt disattivato.
Se un'altra applicazione usa il nome host, avvia il pod senza route.

`clone-module` senza `replace` si ferma qui: il clone non ha una route finché non riceve un
nuovo nome host. Con `replace`, cioè uno spostamento, esegue `configure-module` con lo stesso
host e Let's Encrypt disattivato.

## Eventi e aggiornamento

`smarthost-changed` riavvia `discourse-app`, così legge le nuove impostazioni di posta.

`update-module.d/20restart` riavvia il pod sulle nuove immagini. L'immagine di Discourse esegue
le migrazioni all'avvio. Poi applica l'eventuale password dell'amministratore in attesa.

## Azioni

| Azione | Cosa fa |
| --- | --- |
| `create-module` | password del database, chiave segreta di Rails |
| `configure-module` | valida, imposta la route, l'ambiente, i segreti, avvia i servizi, applica l'account amministratore |
| `get-configuration` | legge le impostazioni, l'URI di reindirizzamento e lo stato dello smarthost, mai i segreti |
| `clone-module`, `restore-module` | copia e ripristino |
| `destroy-module` | nient'altro, è il core a rimuovere la route |
