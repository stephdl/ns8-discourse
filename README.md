# ns8-discourse

**English** · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Deutsch](README.de.md)

[Discourse](https://www.discourse.org/) community forum for [NethServer 8](https://github.com/NethServer/ns8-core).
Members open topics, reply, follow categories and get notified by email. They log in with a
Discourse account, or with the account of an OpenID Connect provider such as Keycloak.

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

The module runs the official `discourse/discourse` image, with PostgreSQL (`discourse/postgres`)
and Redis in the same rootless pod. Traefik publishes it on its own host name.

NS8 creates a local administrator account, with no email needed to activate it. The forum
language, the sender address, the mail server and the OpenID Connect login are set from the NS8
Settings page. Discourse locks those settings in its own admin page.

## Documentation

- [Admin guide](docs/admin-guide.md): for the NS8 administrator. Install, settings, OpenID
  Connect, email, sign up, backup and restore, upgrade, troubleshooting.
- [User guide](docs/user-guide.md): for the forum members. Sign up or log in, profile, topics,
  notifications.
- [Architecture](docs/architecture.md): containers, settings, admin account, OpenID Connect,
  backup and actions.

## Quick start

```sh
add-module ghcr.io/stephdl/discourse:latest 1
```

The output of the command returns the instance name, for example `discourse1`. Then fill in the
Settings page, or:

```sh
api-cli run module/discourse1/configure-module --data '{"host": "forum.example.org", "lets_encrypt": false, "admin_username": "admin", "admin_email": "admin@example.org", "admin_password": "Very-l0ng-Passw0rd!", "default_locale": "en", "notification_email": "", "oidc_enabled": false}'
```

Let's Encrypt needs a valid public domain name for `host`, pointing to the node. Set
`lets_encrypt` to `true` only then, or the certificate request fails.

The first start runs the database migrations and builds the assets, it takes one to two minutes.
Then open `https://forum.example.org/` and log in with the administrator account.

Configure the cluster smarthost before you open the forum: without it, nobody can sign up with a
Discourse account nor reset a password.

## Known limits

- Anyone can sign up by default. Restrict it in the Discourse admin if the forum is private.
- Saving the settings restarts Discourse. The forum is down while it starts again.
- Let's Encrypt is turned off after a restore or a move. Turn it on again in Settings.
- Reply by email is not set up by the module.
- The Discourse automatic backups are off. The NS8 backup covers the forum.

## Testing

The Robot Framework tests in [tests/](tests/) run on an NS8 node, in one of two scenarios:

- `install` installs the image under test on a clean node.
- `update` installs the release of the stephdl forge, then moves it to the image under test with
  `update-module`. It checks that Discourse answers and that the admin account survives.

Both check the password rules, the configuration, the route through Traefik, the admin account
and a reconfigure without password. The CI runs both scenarios. `test-module.sh` runs the
`install` scenario:

```sh
./test-module.sh <leader address> ghcr.io/stephdl/discourse:latest
```

## Translations

The UI is translated into English, French, Italian, German, Spanish, Portuguese, Brazilian
Portuguese and Basque, in `ui/public/i18n/<lang>/translation.json`. This README and the pages
of `docs/` are translated into French, Spanish, Italian and German, in `README.<lang>.md` and
`docs/<lang>/`.
