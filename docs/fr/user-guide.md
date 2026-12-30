# Guide de l'utilisateur

[English](../user-guide.md) · **Français** · [Español](../es/user-guide.md) · [Italiano](../it/user-guide.md) · [Deutsch](../de/user-guide.md)

Ce guide s'adresse aux membres du forum. Votre administrateur vous donne l'adresse, par exemple
`https://forum.example.org/`, et vous indique comment vous connecter.

## S'inscrire ou se connecter

```mermaid
flowchart TD
    A["Open the forum"] --> B{"How do you log in?"}
    B -- "company account" --> C["Log in with OpenID Connect<br/>or the name your administrator gave it"]
    C --> D["Your provider asks your password"]
    D --> E["Back on the forum, account ready"]
    B -- "forum account" --> F["Sign Up: name, email, password"]
    F --> G["Click the link in the email"]
    G --> E
```

**Avec votre compte d'entreprise.** Si votre administrateur a activé cette possibilité, la page
de connexion affiche un bouton prévu pour cela. Cliquez dessus, puis connectez-vous sur la page
de votre entreprise. Votre compte sur le forum est créé à votre première connexion, avec le nom
et l'email de votre compte d'entreprise. Vous n'avez rien à confirmer.

**Avec un compte du forum.** Cliquez sur **S'inscrire**, puis indiquez votre email, un nom
d'utilisateur et un mot de passe. Le forum vous envoie un email : cliquez sur son lien pour
activer le compte. Votre administrateur peut aussi vous inviter, ou devoir approuver votre
compte avant que vous puissiez publier.

Mot de passe du forum oublié ? Cliquez sur **Se connecter**, puis sur **J'ai oublié mon mot de
passe**. Le forum vous envoie un lien par email. Avec un compte d'entreprise, changez plutôt le
mot de passe auprès de votre entreprise.

## Votre profil

Cliquez sur votre avatar en haut à droite, puis sur **Préférences**. Vous y définissez votre
nom, votre avatar, la langue du forum et la fréquence des emails que vous recevez.

Avec un compte d'entreprise, votre nom et votre email viennent de votre entreprise.

## Sujets et réponses

Un sujet est une conversation. Il appartient à une catégorie.

- Pour en commencer un, cliquez sur **Créer un sujet**, donnez-lui un titre et une catégorie,
  puis rédigez et publiez.
- Pour répondre, cliquez sur **Répondre** sous un message. Utilisez **Citer** pour en reprendre
  une partie.
- Pour suivre un sujet ou une catégorie, utilisez le bouton en forme de cloche. **Surveiller**
  vous envoie chaque nouveau message ; **Suivre** les compte ; **En sourdine** les masque.

Vous pouvez joindre des images et des fichiers en les faisant glisser dans l'éditeur. Votre
administrateur définit les types et la taille des fichiers que le forum accepte.

## Notifications et email

La cloche sur votre avatar affiche vos notifications : les réponses qui vous sont adressées, les
mentions avec `@your-name`, les « j'aime » et les messages privés.

Le forum vous envoie un email quand vous êtes absent et que quelqu'un vous répond, vous
mentionne ou vous envoie un message. Il peut aussi envoyer un résumé des sujets populaires.
Réglez ces deux options dans **Préférences > E-mails**.

Les emails proviennent de l'adresse d'expéditeur choisie par votre administrateur, par exemple
`noreply@forum.example.org`. N'y répondez pas : répondez sur le forum. La réponse par email
n'est pas mise en place sur ce forum.

## Langue

Le forum s'ouvre dans la langue choisie par votre administrateur. Changez-la dans
**Préférences > Interface**.
