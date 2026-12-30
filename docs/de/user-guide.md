# Benutzerhandbuch

[English](../user-guide.md) · [Français](../fr/user-guide.md) · [Español](../es/user-guide.md) · [Italiano](../it/user-guide.md) · **Deutsch**

Dieses Handbuch ist für die Mitglieder des Forums. Ihr Administrator gibt Ihnen die Adresse,
etwa `https://forum.example.org/`, und sagt Ihnen, wie Sie sich anmelden.

## Registrieren oder anmelden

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

**Mit Ihrem Firmenkonto.** Wenn Ihr Administrator es eingeschaltet hat, zeigt die Anmeldeseite
eine Schaltfläche dafür. Klicken Sie darauf und melden Sie sich dann auf der Seite Ihrer Firma
an. Ihr Forumskonto wird bei der ersten Anmeldung erstellt, mit dem Namen und der
E-Mail-Adresse Ihres Firmenkontos. Sie müssen nichts bestätigen.

**Mit einem Forumskonto.** Klicken Sie auf **Registrieren** und geben Sie dann Ihre
E-Mail-Adresse, einen Benutzernamen und ein Passwort an. Das Forum sendet Ihnen eine E-Mail:
klicken Sie auf den Link darin, um das Konto zu aktivieren. Ihr Administrator kann Sie auch
einladen, oder Ihr Konto genehmigen, bevor Sie Beiträge schreiben können.

Forumspasswort vergessen? Klicken Sie auf **Anmelden** und dann auf **Ich habe mein Passwort
vergessen**. Das Forum sendet Ihnen einen Link per E-Mail. Bei einem Firmenkonto ändern Sie das
Passwort stattdessen bei Ihrer Firma.

## Ihr Profil

Klicken Sie oben rechts auf Ihr Profilbild, dann auf **Einstellungen**. Dort legen Sie Ihren
Namen, Ihr Profilbild, die Sprache des Forums und die Häufigkeit der E-Mails fest.

Bei einem Firmenkonto stammen Ihr Name und Ihre E-Mail-Adresse von Ihrer Firma.

## Themen und Antworten

Ein Thema ist eine Unterhaltung. Es gehört zu einer Kategorie.

- Um eines zu eröffnen, klicken Sie auf **Neues Thema**, geben ihm einen Titel und eine
  Kategorie, schreiben Ihren Text und veröffentlichen ihn.
- Um zu antworten, klicken Sie unter einem Beitrag auf **Antworten**. Mit **Zitieren** führen
  Sie einen Teil davon an.
- Um einem Thema oder einer Kategorie zu folgen, verwenden Sie die Glocken-Schaltfläche.
  **Beobachten** meldet Ihnen jeden neuen Beitrag, **Verfolgen** zählt die neuen Beiträge,
  **Stummgeschaltet** blendet sie aus.

Sie können Bilder und Dateien anhängen, indem Sie sie in den Editor ziehen. Ihr Administrator
legt fest, welche Dateitypen und welche Größe das Forum annimmt.

## Benachrichtigungen und E-Mail

Die Glocke an Ihrem Profilbild zeigt Ihre Benachrichtigungen: Antworten an Sie, Erwähnungen mit
`@your-name`, Likes und private Nachrichten.

Das Forum sendet Ihnen eine E-Mail, wenn Sie abwesend sind und jemand Ihnen antwortet, Sie
erwähnt oder Ihnen eine Nachricht schickt. Es kann auch eine Zusammenfassung der beliebten
Themen senden. Beides ändern Sie unter **Einstellungen > E-Mails**.

Die E-Mails kommen von der Absenderadresse, die Ihr Administrator gewählt hat, etwa
`noreply@forum.example.org`. Antworten Sie nicht darauf: antworten Sie im Forum. Das Antworten
per E-Mail ist in diesem Forum nicht eingerichtet.

## Sprache

Das Forum öffnet sich in der Sprache, die Ihr Administrator gewählt hat. Ändern Sie sie unter
**Einstellungen > Oberfläche**.
