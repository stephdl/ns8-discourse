# Architecture

[English](../architecture.md) · **Français** · [Español](../es/architecture.md) · [Italiano](../it/architecture.md) · [Deutsch](../de/architecture.md)

Le fonctionnement interne de ns8-discourse. Pour l'usage quotidien du module, consultez le
[guide de l'administrateur](admin-guide.md).

## Réseau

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

Le core attribue un port TCP. Le pod publie nginx avec ce port sur `127.0.0.1` du nœud, derrière
Traefik. Rien d'autre n'est ouvert. nginx écoute uniquement en IPv4, car le réseau du pod n'a
pas d'IPv6.

nginx fait confiance à l'en-tête `X-Forwarded-For` de Traefik. Sans cela, les limitations de
débit par adresse de Discourse compteraient tous les membres comme un seul client.

Le pod utilise slirp4netns avec `allow_host_loopback` : la boucle locale du nœud est `10.0.2.2`
dans le pod. Un smarthost sur `127.0.0.1` ou `localhost` du nœud est joint à cette adresse, sans
vérification du certificat.

## Composants

| Conteneur | Image | Rôle |
| --- | --- | --- |
| `discourse-app` | `docker.io/discourse/discourse`, branche ESR | nginx, Rails, tâches Sidekiq |
| `postgresql-app` | `docker.io/discourse/postgres` | base de données `discourse`, avec les extensions nécessaires à Discourse |
| `redis-app` | `docker.io/redis` | cache et files d'attente de tâches, enregistrés chaque minute dans son volume |

### Unités systemd

`discourse.service` crée le pod et démarre `postgresql-app.service` et `redis-app.service`, qui
attendent que leur serveur réponde, puis `discourse-app.service`.

Avant le démarrage de `discourse-app`, `discourse-config` écrit `discourse.env` à partir des
paramètres du module et du smarthost du cluster, et le document de découverte OpenID Connect en
cache est supprimé de Redis. Discourse ne lit ses paramètres qu'au démarrage.

### Volumes et fichiers

| Volume ou fichier | Contenu | Sauvegarde |
| --- | --- | --- |
| `discourse-shared` | fichiers envoyés | oui |
| `postgres-data` | données PostgreSQL | au moyen d'un export |
| `redis-data` | données Redis | non |
| `secrets/postgres.env` | mots de passe de la base de données | oui |
| `secrets/discourse.env` | mot de passe de la base de données, clé secrète Rails | oui |
| `secrets/oidc.env` | secret client OpenID Connect | oui |
| `discourse.env` | paramètres, mot de passe du smarthost | non, réécrit à chaque démarrage |

`create-module` génère les mots de passe de la base de données et une clé secrète Rails de 128
caractères hexadécimaux. Avec une autre longueur, Discourse garderait sa propre clé dans Redis,
qui n'est pas sauvegardé.

## Paramètres

`discourse-config` transforme les paramètres du module en variables `DISCOURSE_*` :

| Variable | Valeur |
| --- | --- |
| `DISCOURSE_HOSTNAME`, `DISCOURSE_FORCE_HTTPS` | le nom d'hôte, `true` |
| `DISCOURSE_NOTIFICATION_EMAIL` | l'expéditeur, ou `noreply@<host>` |
| `DISCOURSE_DEFAULT_LOCALE` | la langue |
| `DISCOURSE_AUTOMATIC_BACKUPS_ENABLED` | `false` |
| `DISCOURSE_OPENID_CONNECT_*` | URL de découverte, ID client, scope `openid profile email` |
| `DISCOURSE_AUTH_SKIP_CREATE_CONFIRM` | `true` avec OpenID Connect |
| `DISCOURSE_ALLOWED_INTERNAL_HOSTS` | hôte de l'URL de découverte |
| `DISCOURSE_SMTP_*` | le smarthost du cluster, quand il est défini |

Un réglage transmis de cette façon est verrouillé dans la page d'administration de Discourse.

## Compte administrateur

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

Le mot de passe ne passe jamais par l'environnement du module. `configure-module` l'écrit dans
`secrets/admin_password`. `discourse-apply-admin` le transmet à Rails dans un fichier
d'environnement privé, puis le supprime une fois que Discourse a confirmé. Si Discourse n'est
pas en cours d'exécution, le fichier attend l'enregistrement suivant ou la mise à jour suivante.

Avant tout enregistrement, une étape de validation demande à PostgreSQL si un autre compte
utilise déjà le nom d'utilisateur ou l'email.

## Sauvegarde et restauration

```mermaid
flowchart LR
    P[("postgresql-app")] -- "pg_dump, custom format" --> F["state/discourse.pg_dump"]
    F --> R[("Restic backup")]
    S["secrets"] --> R
    V[("discourse-shared")] --> R
```

Avant la sauvegarde, `module-dump-state` exporte la base de données. Il fait échouer la
sauvegarde quand la base de données ne répond pas, car une sauvegarde sans cet export ne
pourrait pas être restaurée. `module-cleanup-state` supprime ensuite l'export.

`restore-module` recopie les paramètres. Il restaure l'export dans un conteneur PostgreSQL
temporaire sans réseau : l'image crée le rôle et les extensions, puis `pg_restore` charge le
reste avec le rôle `discourse`. Il lance ensuite `configure-module` avec Let's Encrypt
désactivé. Si une autre application utilise le nom d'hôte, il démarre le pod sans route.

`clone-module` sans `replace` s'arrête là : le clone n'a pas de route tant qu'il n'a pas reçu un
nouveau nom d'hôte. Avec `replace`, c'est-à-dire un déplacement, il lance `configure-module`
avec le même nom d'hôte et Let's Encrypt désactivé.

## Événements et mise à jour

`smarthost-changed` redémarre `discourse-app`, qui lit ainsi les nouveaux paramètres de
messagerie.

`update-module.d/20restart` redémarre le pod sur les nouvelles images. L'image Discourse exécute
ses migrations au démarrage. Il applique ensuite le mot de passe administrateur en attente, s'il
y en a un.

## Actions

| Action | Effet |
| --- | --- |
| `create-module` | mots de passe de la base de données, clé secrète Rails |
| `configure-module` | valide, définit la route, l'environnement, les secrets, démarre les services, applique le compte administrateur |
| `get-configuration` | lit les paramètres, l'URI de redirection et l'état du smarthost, jamais les secrets |
| `clone-module`, `restore-module` | copie et restauration |
| `destroy-module` | rien de plus, le core supprime la route |
