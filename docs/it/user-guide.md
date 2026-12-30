# Guida utente

[English](../user-guide.md) · [Français](../fr/user-guide.md) · [Español](../es/user-guide.md) · **Italiano** · [Deutsch](../de/user-guide.md)

Questa guida è per i membri del forum. L'amministratore fornisce l'indirizzo, come
`https://forum.example.org/`, e spiega come accedere.

## Iscriversi o accedere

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

**Con l'account aziendale.** Quando l'amministratore ha attivato questa opzione, la pagina di
accesso mostra un pulsante apposito. Fare clic sul pulsante, poi accedere dalla pagina della
propria azienda. L'account del forum viene creato al primo accesso, con il nome e l'email
dell'account aziendale. Non occorre confermare nulla.

**Con un account del forum.** Fare clic su **Iscriviti**, poi indicare email, nome utente e
password. Il forum invia un'email: fare clic sul link che contiene per attivare l'account.
L'amministratore può anche inviare un invito, oppure approvare l'account prima che sia
possibile pubblicare.

Password del forum dimenticata? Fare clic su **Accedi**, poi su **Ho dimenticato la password**.
Il forum invia un link via email. Con un account aziendale, cambiare invece la password presso
l'azienda.

## Il profilo

Fare clic sull'avatar in alto a destra, poi su **Preferenze**. Qui si impostano il nome,
l'avatar, la lingua del forum e la frequenza delle email.

Con un account aziendale, il nome e l'email provengono dall'azienda.

## Argomenti e risposte

Un argomento è una conversazione. Appartiene a una categoria.

- Per aprirne uno, fare clic su **Nuovo Argomento**, assegnare un titolo e una categoria, poi
  scrivere e pubblicare.
- Per rispondere, fare clic su **Rispondi** sotto un messaggio. Usare **Cita** per citarne una
  parte.
- Per seguire un argomento o una categoria, usare il pulsante con la campanella.
  **In osservazione** invia ogni nuovo messaggio, **Seguito** li conta, **Silenziato** li
  nasconde.

È possibile allegare immagini e file trascinandoli nell'editor. L'amministratore stabilisce
quali tipi di file e quali dimensioni il forum accetta.

## Notifiche ed email

La campanella sull'avatar mostra le notifiche: risposte ricevute, menzioni con `@your-name`,
"Mi piace" e messaggi privati.

Il forum invia un'email quando si è assenti e si riceve una risposta, una menzione o un messaggio.
Può anche inviare un riepilogo degli argomenti più popolari. Entrambe le opzioni si modificano
in **Preferenze > Email**.

Le email partono dall'indirizzo mittente scelto dall'amministratore, come
`noreply@forum.example.org`. Non rispondere a queste email: rispondere sul forum. La risposta
via email non è configurata su questo forum.

## Lingua

Il forum si apre nella lingua scelta dall'amministratore. Si cambia in
**Preferenze > Interfaccia**.
