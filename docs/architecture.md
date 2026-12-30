# Architecture

**English** · [Français](fr/architecture.md) · [Español](es/architecture.md) · [Italiano](it/architecture.md) · [Deutsch](de/architecture.md)

How ns8-discourse works inside. For the daily use of the module, see the
[admin guide](admin-guide.md).

## Network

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

The core gives one TCP port. The pod publishes nginx on `127.0.0.1` of the node with it, behind
Traefik. Nothing else is open. nginx listens on IPv4 only, since the pod network has no IPv6.

nginx trusts the `X-Forwarded-For` header of Traefik. Without it, the per address rate limits of
Discourse would count every member as one client.

The pod uses slirp4netns with `allow_host_loopback`: the node loopback is `10.0.2.2` inside the
pod. A smarthost on `127.0.0.1` or `localhost` of the node is reached there, without certificate
check.

## Components

| Container | Image | Role |
| --- | --- | --- |
| `discourse-app` | `docker.io/discourse/discourse`, ESR line | nginx, Rails, Sidekiq jobs |
| `postgresql-app` | `docker.io/discourse/postgres` | database `discourse`, with the extensions Discourse needs |
| `redis-app` | `docker.io/redis` | cache and job queues, saved every minute in its volume |

### Systemd units

`discourse.service` creates the pod and starts `postgresql-app.service` and `redis-app.service`,
which wait until their server answers, then `discourse-app.service`.

Before `discourse-app` starts, `discourse-config` writes `discourse.env` from the module
settings and the cluster smarthost, and the cached OpenID Connect discovery document is removed
from Redis. Discourse reads its settings only at start.

### Volumes and files

| Volume or file | Holds | Backup |
| --- | --- | --- |
| `discourse-shared` | uploads | yes |
| `postgres-data` | PostgreSQL data | through a dump |
| `redis-data` | Redis data | no |
| `secrets/postgres.env` | database passwords | yes |
| `secrets/discourse.env` | database password, Rails secret key | yes |
| `secrets/oidc.env` | OpenID Connect client secret | yes |
| `discourse.env` | settings, smarthost password | no, written again at each start |

`create-module` makes the database passwords and a Rails secret key of 128 hex characters. With
another length Discourse would keep its own key in Redis, which is not backed up.

## Settings

`discourse-config` turns the module settings into `DISCOURSE_*` variables:

| Variable | Value |
| --- | --- |
| `DISCOURSE_HOSTNAME`, `DISCOURSE_FORCE_HTTPS` | the host, `true` |
| `DISCOURSE_NOTIFICATION_EMAIL` | the sender, or `noreply@<host>` |
| `DISCOURSE_DEFAULT_LOCALE` | the language |
| `DISCOURSE_AUTOMATIC_BACKUPS_ENABLED` | `false` |
| `DISCOURSE_OPENID_CONNECT_*` | discovery URL, client ID, scope `openid profile email` |
| `DISCOURSE_AUTH_SKIP_CREATE_CONFIRM` | `true` with OpenID Connect |
| `DISCOURSE_ALLOWED_INTERNAL_HOSTS` | host of the discovery URL |
| `DISCOURSE_SMTP_*` | the cluster smarthost, when it is set |

A setting given this way is locked in the Discourse admin page.

## Administrator account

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

The password never goes through the module environment. `configure-module` writes it to
`secrets/admin_password`. `discourse-apply-admin` passes it to Rails in a private env file, then
deletes it once Discourse confirms. If Discourse is not running, the file waits for the next save
or the next update.

Before anything is saved, a validation step asks PostgreSQL whether another account already has
the user name or the email.

## Backup and restore

```mermaid
flowchart LR
    P[("postgresql-app")] -- "pg_dump, custom format" --> F["state/discourse.pg_dump"]
    F --> R[("Restic backup")]
    S["secrets"] --> R
    V[("discourse-shared")] --> R
```

Before the backup, `module-dump-state` dumps the database. It fails the backup when the database
does not answer: a backup without the dump could not be restored. `module-cleanup-state` deletes
the dump after.

`restore-module` copies the settings back. It restores the dump in a temporary PostgreSQL
container with no network: the image creates the role and the extensions, then `pg_restore` loads
the rest as the `discourse` role. Then it runs `configure-module` with Let's Encrypt off. If
another application uses the host name, it starts the pod without a route.

`clone-module` without `replace` stops there: the clone has no route until it gets a new host
name. With `replace`, a move, it runs `configure-module` with the same host and Let's Encrypt off.

## Events and update

`smarthost-changed` restarts `discourse-app`, so it reads the new mail settings.

`update-module.d/20restart` restarts the pod on the new images. The Discourse image runs its
migrations at start. Then it applies a waiting administrator password, if any.

## Actions

| Action | Does |
| --- | --- |
| `create-module` | database passwords, Rails secret key |
| `configure-module` | validates, sets the route, the environment, the secrets, starts the services, applies the admin account |
| `get-configuration` | reads the settings, the redirect URI and the smarthost state, never the secrets |
| `clone-module`, `restore-module` | copy and restore |
| `destroy-module` | nothing more, the core removes the route |
