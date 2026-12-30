# Guide de l'administrateur

[English](../admin-guide.md) · **Français** · [Español](../es/admin-guide.md) · [Italiano](../it/admin-guide.md) · [Deutsch](../de/admin-guide.md)

Ce guide s'adresse à l'administrateur NS8 qui exploite le forum. Les membres du forum ont leur
propre [guide de l'utilisateur](user-guide.md). Le fonctionnement interne du module est décrit
dans la page [architecture](architecture.md).

Les exemples utilisent l'instance `discourse1`.

## Installation

```sh
add-module ghcr.io/stephdl/discourse:latest 1
```

La sortie de la commande renvoie le nom de l'instance, par exemple `discourse1`.

Le volume `discourse-shared` peut être placé sur un disque supplémentaire à l'installation. Il
contient les fichiers envoyés par les membres. Plusieurs instances peuvent fonctionner sur un
même nœud, chacune avec son propre nom d'hôte.

## Pages du module

**État** affiche les services, les images et les volumes, avec un bouton pour ouvrir le forum.

**Paramètres** regroupe le nom d'hôte, Let's Encrypt, le compte administrateur, la langue par
défaut, l'adresse d'expéditeur et la connexion OpenID Connect. La page indique aussi si le
smarthost du cluster est défini.

**À propos** affiche la version de Discourse à côté de la version du module.

## Paramètres

Remplissez la page Paramètres, ou lancez `configure-module` :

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

Lisez les paramètres avec `api-cli run module/discourse1/get-configuration`. La commande ne
renvoie jamais les mots de passe. Elle indique seulement s'ils sont définis. Elle donne aussi
l'URI de redirection pour OpenID Connect.

### Champs

`host`, `lets_encrypt`, `admin_username`, `admin_email`, `default_locale` et `oidc_enabled` sont
toujours obligatoires.

- `host` : nom d'hôte du forum, avec au moins un point. Il ne doit pas être utilisé par une
  autre route de Traefik. HTTP est toujours redirigé vers HTTPS.
- `lets_encrypt` : demander un certificat Let's Encrypt (true/false). Exige un nom public
  pointant vers le nœud.
- `admin_username` : nom d'utilisateur de l'administrateur local. 3 à 20 caractères : lettres,
  chiffres, point, tiret et tiret bas. Il doit se terminer par une lettre ou un chiffre.
- `admin_email` : email de l'administrateur local.
- `admin_password` : mot de passe de l'administrateur local. Obligatoire à la première
  configuration. Ensuite, ne le renseignez pas pour conserver le mot de passe actuel. Au moins
  15 caractères, avec une minuscule, une majuscule, un chiffre et un symbole. Ni retour à la
  ligne ni caractère de contrôle.
- `default_locale` : langue des pages et des emails du forum, par exemple `en`, `fr`, `it` ou
  `pt_BR`. Chaque membre peut la changer dans ses préférences.
- `notification_email` : adresse d'expéditeur des emails du forum. Vide signifie
  `noreply@<host>`.
- `oidc_enabled` : activer la connexion avec un fournisseur OpenID Connect (true/false).
- `oidc_discovery_url` : l'adresse `.well-known/openid-configuration` du fournisseur, en http ou
  https. Obligatoire avec OpenID Connect.
- `oidc_client_id` : l'ID client enregistré chez le fournisseur. Obligatoire avec OpenID
  Connect.
- `oidc_client_secret` : le secret client. Obligatoire à la première activation d'OpenID
  Connect. Ensuite, ne le renseignez pas pour conserver le secret actuel.

### Erreurs de validation

| Erreur | Signification |
| --- | --- |
| `domain_already_used_in_traefik` | une autre application utilise ce nom d'hôte |
| `admin_password_required` | première configuration sans mot de passe |
| `admin_password_weak` | mot de passe trop court ou un type de caractère manque |
| `admin_password_invalid_chars`, `oidc_client_secret_invalid_chars` | retour à la ligne ou caractère de contrôle |
| `admin_username_already_used`, `admin_email_already_used` | un autre compte Discourse l'utilise |
| `oidc_discovery_url_required`, `oidc_client_id_required`, `oidc_client_secret_required` | OpenID Connect est activé sans cette valeur |

### Effet de l'enregistrement

L'enregistrement redémarre Discourse s'il est en cours d'exécution, car il ne lit ses paramètres
qu'au démarrage. Le forum est indisponible pendant le redémarrage. Ensuite, le module crée ou
met à jour le compte administrateur.

Le compte administrateur est suivi par son ID. Un nouveau nom d'utilisateur ou un nouvel email
renomme le même compte. Il ne crée jamais un second administrateur. Si quelqu'un supprime ce
compte dans Discourse, l'enregistrement suivant échoue et la page Paramètres demande un nouveau
mot de passe. Le module recrée alors le compte.

Les paramètres définis depuis NS8 parviennent à Discourse sous forme de variables
`DISCOURSE_*`. Discourse les verrouille dans sa propre page d'administration. Modifiez-les
depuis la page Paramètres de NS8.

## Inscription et accès

Par défaut, Discourse permet à tout le monde de s'inscrire avec un compte Discourse, et le
module conserve ce réglage. Pour un forum privé, ouvrez l'administration de Discourse, puis les
réglages de connexion :

- **invite only** (sur invitation uniquement) : seules les personnes invitées peuvent
  rejoindre le forum.
- **must approve users** (approbation des utilisateurs) : un administrateur approuve chaque
  nouveau compte.
- **login required** (connexion obligatoire) : les visiteurs ne voient rien avant de se
  connecter.

Une inscription avec un compte Discourse nécessite un email de confirmation. Sans le smarthost
du cluster, personne ne peut s'inscrire de cette façon ni réinitialiser un mot de passe.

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

Déclarez Discourse chez le fournisseur comme client confidentiel, avec cette URI de
redirection :

```text
https://<host>/auth/oidc/callback
```

La page Paramètres affiche l'URI exacte. Activez ensuite OpenID Connect dans Paramètres avec
l'URL de découverte, l'ID client et le secret client.

Les membres obtiennent un compte Discourse à leur première connexion, avec le nom et l'email
fournis par le fournisseur. Discourse ne leur demande pas de les confirmer. Les comptes locaux
continuent de fonctionner. L'administrateur NS8 peut donc toujours se connecter, même quand le
fournisseur est indisponible.

Discourse refuse de récupérer des documents depuis des adresses privées. Le module autorise
l'hôte de l'URL de découverte. Un fournisseur sur le LAN fonctionne donc. Le document de
découverte est relu à chaque démarrage de Discourse.

## Email

Discourse envoie ses emails par le smarthost du cluster, quand il est défini : inscription,
réinitialisation du mot de passe, notifications et résumés. Un changement de smarthost redémarre
Discourse.

Un smarthost situé sur le nœud lui-même, `127.0.0.1` ou `localhost`, est joint depuis le pod
sans vérification du certificat, car le certificat ne peut pas correspondre à l'adresse interne.

## Sauvegarde, restauration, clonage et déplacement

La sauvegarde contient un export de la base de données, les secrets (mot de passe de la base de
données, clé secrète Rails, secret OpenID Connect) et le volume `discourse-shared`. Redis ne
contient que des caches et des files d'attente de tâches : il n'est pas sauvegardé.

Les sauvegardes automatiques de Discourse sont désactivées : la sauvegarde NS8 couvre déjà la
base de données et les fichiers envoyés.

Une restauration rétablit les paramètres, les messages, les fichiers envoyés et le mot de passe
de l'administrateur. Let's Encrypt est désactivé, car le nom d'hôte peut ne pas être résolu
publiquement sur le nouveau nœud. Réactivez-le dans Paramètres. Si une autre application utilise
encore le nom d'hôte, l'instance restaurée démarre sans route : définissez un nouveau nom d'hôte
dans Paramètres.

Un clone garde le nom d'hôte de sa source et n'obtient aucune route Traefik. Définissez un
nouveau nom d'hôte dans Paramètres pour le rendre accessible. Un déplacement conserve son nom
d'hôte, avec Let's Encrypt désactivé comme après une restauration.

## Mise à niveau

L'image Discourse exécute les migrations de la base de données au démarrage quand sa version
change. Sauvegardez l'instance avant de passer à une nouvelle série de Discourse.

Renovate ouvre les pull requests de mise à jour des images. Discourse reste sur sa branche ESR,
les tags `YYYY.M.P`, et une nouvelle série n'est jamais fusionnée automatiquement. Une nouvelle
version majeure de Redis est également examinée manuellement. La page À propos affiche la
version de Discourse.

Après une mise à jour, le module applique le mot de passe administrateur resté en attente après
un enregistrement effectué pendant que Discourse était arrêté.

## Désinstallation

```sh
remove-module --no-preserve discourse1
```

## Dépannage

Afficher l'environnement du module :

```sh
runagent -m discourse1 env
```

Afficher les paramètres transmis à Discourse, sans les secrets :

```sh
runagent -m discourse1 podman exec discourse-app env | grep ^DISCOURSE_ | grep -v 'PASSWORD\|SECRET'
```

Lancer une console Rails :

```sh
runagent -m discourse1 podman exec -ti -u discourse -w /var/www/discourse discourse-app bundle exec rails console
```

Lire le journal Rails :

```sh
runagent -m discourse1 podman exec discourse-app tail -f /shared/log/rails/production.log
```

Le premier démarrage exécute les migrations et construit les fichiers statiques. Le module
attend jusqu'à 15 minutes que Discourse réponde avant d'appliquer le compte administrateur.

Aucun email n'arrive : vérifiez le smarthost dans les paramètres du cluster. La page Paramètres
du module indique s'il est défini.

OpenID Connect échoue : vérifiez l'URI de redirection chez le fournisseur, et que le nœud
atteint l'URL de découverte.
