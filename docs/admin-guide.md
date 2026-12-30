# Admin guide

**English** · [Français](fr/admin-guide.md) · [Español](es/admin-guide.md) · [Italiano](it/admin-guide.md) · [Deutsch](de/admin-guide.md)

This guide is for the NS8 administrator who runs the forum. The forum members have their own
[user guide](user-guide.md). How the module works inside is in [architecture](architecture.md).

The examples use the instance `discourse1`.

## Install

```sh
add-module ghcr.io/stephdl/discourse:latest 1
```

The output of the command returns the instance name, for example `discourse1`.

The `discourse-shared` volume can go on an additional disk at install. It holds the uploads of
the members. Several instances can run on one node, each with its own host name.

## Pages of the module

**Status** shows the services, the images and the volumes, with a button to open the forum.

**Settings** holds the host name, Let's Encrypt, the administrator account, the default language,
the sender address and the OpenID Connect login. It also shows whether the cluster smarthost is
set.

**About** shows the Discourse version next to the module version.

## Settings

Fill in the Settings page, or run `configure-module`:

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

Read the settings with `api-cli run module/discourse1/get-configuration`. It never returns the
passwords, only whether they are set. It also gives the redirect URI for OpenID Connect.

### Fields

`host`, `lets_encrypt`, `admin_username`, `admin_email`, `default_locale` and `oidc_enabled` are
always required.

- `host`: host name of the forum, with at least one dot. It must not be used by another route of
  Traefik. HTTP is always redirected to HTTPS.
- `lets_encrypt`: request a Let's Encrypt certificate (true/false). Needs a public name pointing
  to the node.
- `admin_username`: user name of the local administrator. 3 to 20 characters: letters, digits,
  dot, dash and underscore. It must end with a letter or a digit.
- `admin_email`: email of the local administrator.
- `admin_password`: password of the local administrator. Required at the first configuration.
  Leave it out later to keep the current one. At least 15 characters, with a lowercase letter, an
  uppercase letter, a digit and a symbol. No line breaks or control characters.
- `default_locale`: language of the forum pages and emails, like `en`, `fr`, `it` or `pt_BR`. Each
  member can change it in their preferences.
- `notification_email`: sender address of the forum emails. Empty means `noreply@<host>`.
- `oidc_enabled`: turn on the login with an OpenID Connect provider (true/false).
- `oidc_discovery_url`: the `.well-known/openid-configuration` address of the provider, in http or
  https. Required with OpenID Connect.
- `oidc_client_id`: the client ID registered in the provider. Required with OpenID Connect.
- `oidc_client_secret`: the client secret. Required the first time OpenID Connect is turned on.
  Leave it out later to keep the current one.

### Validation errors

| Error | Means |
| --- | --- |
| `domain_already_used_in_traefik` | another application uses this host name |
| `admin_password_required` | first configuration without password |
| `admin_password_weak` | password too short or missing a kind of character |
| `admin_password_invalid_chars`, `oidc_client_secret_invalid_chars` | line break or control character |
| `admin_username_already_used`, `admin_email_already_used` | another Discourse account has it |
| `oidc_discovery_url_required`, `oidc_client_id_required`, `oidc_client_secret_required` | OpenID Connect is on without it |

### What saving does

Saving restarts Discourse when it runs: it reads its settings only at start. The forum is down
while it starts again. Then the module creates or updates the administrator account.

The administrator account is followed by its ID. A new user name or email renames the same
account, it never creates a second administrator. If someone deletes this account in Discourse,
the next save fails and the Settings page asks for a new password: the module then creates the
account again.

The settings set from NS8 reach Discourse as `DISCOURSE_*` variables. Discourse locks them in its
own admin page. Change them from the NS8 Settings page.

## Sign up and access

Discourse lets anyone sign up with a Discourse account by default, and the module keeps this
default. For a private forum, open the Discourse admin, then the login settings:

- **invite only**: only invited people can join.
- **must approve users**: an administrator approves each new account.
- **login required**: visitors see nothing before they log in.

A sign up with a Discourse account needs an email to confirm it. Without the cluster smarthost,
nobody can sign up this way nor reset a password.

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

Register Discourse in the provider as a confidential client, with this redirect URI:

```text
https://<host>/auth/oidc/callback
```

The Settings page shows the exact URI. Then turn on OpenID Connect in Settings with the discovery
URL, the client ID and the client secret.

Members get a Discourse account at their first login, with the name and email given by the
provider. Discourse does not ask them to confirm these. Local accounts keep working, so the NS8
administrator can always log in, even when the provider is down.

Discourse refuses to fetch documents from private addresses. The module allows the host of the
discovery URL, so a provider on the LAN works. The discovery document is read again at each start
of Discourse.

## Email

Discourse sends its emails through the cluster smarthost, when it is set: sign up, password
reset, notifications and digests. A change of the smarthost restarts Discourse.

A smarthost on the node itself, `127.0.0.1` or `localhost`, is reached from the pod without
certificate check, since the certificate cannot match the internal address.

## Backup, restore, clone and move

The backup holds a dump of the database, the secrets (database password, Rails secret key, OpenID
Connect secret) and the `discourse-shared` volume. Redis holds only caches and job queues: it is
not backed up.

The Discourse automatic backups are off: the NS8 backup already covers the database and the
uploads.

A restore gives back the settings, the posts, the uploads and the administrator password. Let's
Encrypt is turned off, because the host may not resolve publicly on the new node. Turn it on
again in Settings. If another application still uses the host name, the restored instance starts
without a route: set a new host name in Settings.

A clone keeps the host name of its source and gets no Traefik route. Set a new host name in
Settings to make it reachable. A move keeps its host name, with Let's Encrypt off as after a
restore.

## Upgrade

The Discourse image runs the database migrations at startup when its version changes. Back up the
instance before an upgrade to a new Discourse series.

Renovate opens the image update pull requests. Discourse stays on its ESR line, the `YYYY.M.P`
tags, and a new series is never merged by itself. A new Redis major version is reviewed by hand
too. The About page shows the Discourse version.

After an update, the module applies an administrator password left waiting by a save that ran
while Discourse was down.

## Uninstall

```sh
remove-module --no-preserve discourse1
```

## Troubleshooting

Show the module environment:

```sh
runagent -m discourse1 env
```

Show the settings passed to Discourse, without the secrets:

```sh
runagent -m discourse1 podman exec discourse-app env | grep ^DISCOURSE_ | grep -v 'PASSWORD\|SECRET'
```

Run a Rails console:

```sh
runagent -m discourse1 podman exec -ti -u discourse -w /var/www/discourse discourse-app bundle exec rails console
```

Read the Rails log:

```sh
runagent -m discourse1 podman exec discourse-app tail -f /shared/log/rails/production.log
```

The first start runs the migrations and builds the assets. The module waits up to 15 minutes for
Discourse to answer before it applies the administrator account.

No email arrives: check the smarthost in the cluster settings. The Settings page of the module
says whether it is set.

OpenID Connect fails: check the redirect URI in the provider, and that the node reaches the
discovery URL.
