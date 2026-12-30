# ns8-discourse

[English](README.md) · **Français** · [Español](README.es.md) · [Italiano](README.it.md) · [Deutsch](README.de.md)

Le forum communautaire [Discourse](https://www.discourse.org/) pour [NethServer 8](https://github.com/NethServer/ns8-core).
Les membres ouvrent des sujets, répondent, suivent des catégories et sont prévenus par email.
Ils se connectent avec un compte Discourse, ou avec le compte d'un fournisseur OpenID Connect
comme Keycloak.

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

Le module exécute l'image officielle `discourse/discourse`, avec PostgreSQL
(`discourse/postgres`) et Redis dans le même pod rootless. Traefik le publie sur son propre nom
d'hôte.

NS8 crée un compte administrateur local, sans email nécessaire pour l'activer. La langue du
forum, l'adresse d'expéditeur, le serveur de messagerie et la connexion OpenID Connect se
définissent depuis la page Paramètres de NS8. Discourse verrouille ces réglages dans sa propre
page d'administration.

## Documentation

- [Guide de l'administrateur](docs/fr/admin-guide.md) : pour l'administrateur NS8. Installation,
  paramètres, OpenID Connect, email, inscription, sauvegarde et restauration, mise à niveau,
  dépannage.
- [Guide de l'utilisateur](docs/fr/user-guide.md) : pour les membres du forum. Inscription ou
  connexion, profil, sujets, notifications.
- [Architecture](docs/fr/architecture.md) : conteneurs, paramètres, compte administrateur, OpenID
  Connect, sauvegarde et actions.

## Démarrage rapide

```sh
add-module ghcr.io/stephdl/discourse:latest 1
```

La sortie de la commande renvoie le nom de l'instance, par exemple `discourse1`. Remplissez
ensuite la page Paramètres, ou exécutez :

```sh
api-cli run module/discourse1/configure-module --data '{"host": "forum.example.org", "lets_encrypt": false, "admin_username": "admin", "admin_email": "admin@example.org", "admin_password": "Very-l0ng-Passw0rd!", "default_locale": "en", "notification_email": "", "oidc_enabled": false}'
```

Let's Encrypt exige pour `host` un nom de domaine public valide, qui pointe vers le nœud. Ne
mettez `lets_encrypt` à `true` que dans ce cas. Sinon, la demande de certificat échoue.

Le premier démarrage exécute les migrations de la base de données et construit les fichiers
statiques. Cela prend une à deux minutes. Ouvrez ensuite `https://forum.example.org/` et
connectez-vous avec le compte administrateur.

Configurez le smarthost du cluster avant d'ouvrir le forum. Sans lui, personne ne peut
s'inscrire avec un compte Discourse ni réinitialiser un mot de passe.

## Limites connues

- Par défaut, tout le monde peut s'inscrire. Restreignez l'inscription dans l'administration de
  Discourse si le forum est privé.
- L'enregistrement des paramètres redémarre Discourse. Le forum est indisponible pendant le
  redémarrage.
- Let's Encrypt est désactivé après une restauration ou un déplacement. Réactivez-le dans
  Paramètres.
- La réponse par email n'est pas mise en place par le module.
- Les sauvegardes automatiques de Discourse sont désactivées. La sauvegarde NS8 couvre le forum.

## Tests

Les tests Robot Framework de [tests/](tests/) s'exécutent sur un nœud NS8, selon l'un de deux
scénarios :

- `install` installe l'image testée sur un nœud vierge.
- `update` installe la version publiée sur la forge stephdl, puis la fait passer à l'image
  testée avec `update-module`. Il vérifie que Discourse répond et que le compte administrateur
  est conservé.

Les deux vérifient les règles de mot de passe, la configuration, la route à travers Traefik, le
compte administrateur et une reconfiguration sans mot de passe. La CI exécute les deux
scénarios. `test-module.sh` exécute le scénario `install` :

```sh
./test-module.sh <leader address> ghcr.io/stephdl/discourse:latest
```

## Traductions

L'interface est traduite en anglais, français, italien, allemand, espagnol, portugais,
portugais du Brésil et basque, dans `ui/public/i18n/<lang>/translation.json`. Ce README et les
pages de `docs/` sont traduits en français, espagnol, italien et allemand, dans
`README.<lang>.md` et `docs/<lang>/`.
