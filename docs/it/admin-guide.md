# Guida per l'amministratore

[English](../admin-guide.md) · [Français](../fr/admin-guide.md) · [Español](../es/admin-guide.md) · **Italiano** · [Deutsch](../de/admin-guide.md)

Questa guida è per l'amministratore NS8 che gestisce il forum. I membri del forum hanno la loro
[guida utente](user-guide.md). Il funzionamento interno del modulo è descritto in
[architettura](architecture.md).

Gli esempi usano l'istanza `discourse1`.

## Installazione

```sh
add-module ghcr.io/stephdl/discourse:latest 1
```

L'output del comando restituisce il nome dell'istanza, per esempio `discourse1`.

Al momento dell'installazione, il volume `discourse-shared` può essere collocato su un disco
aggiuntivo. Contiene i file caricati dai membri. Su un nodo possono girare più istanze,
ciascuna con il proprio nome host.

## Pagine del modulo

**Stato** mostra i servizi, le immagini e i volumi, con un pulsante per aprire il forum.

**Impostazioni** contiene il nome host, Let's Encrypt, l'account amministratore, la lingua
predefinita, l'indirizzo mittente e l'accesso con OpenID Connect. Mostra inoltre se lo
smarthost del cluster è configurato.

**Informazioni** mostra la versione di Discourse accanto alla versione del modulo.

## Impostazioni

Compilare la pagina Impostazioni, oppure eseguire `configure-module`:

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

Leggere le impostazioni con `api-cli run module/discourse1/get-configuration`. Il comando non
restituisce mai le password, indica solo se sono impostate. Fornisce anche l'URI di
reindirizzamento per OpenID Connect.

### Campi

`host`, `lets_encrypt`, `admin_username`, `admin_email`, `default_locale` e `oidc_enabled` sono
sempre obbligatori.

- `host`: nome host del forum, con almeno un punto. Non deve essere usato da un'altra route di
  Traefik. HTTP viene sempre reindirizzato a HTTPS.
- `lets_encrypt`: richiede un certificato Let's Encrypt (true/false). Serve un nome pubblico che
  punti al nodo.
- `admin_username`: nome utente dell'amministratore locale. Da 3 a 20 caratteri: lettere, cifre,
  punto, trattino e trattino basso. Deve terminare con una lettera o una cifra.
- `admin_email`: email dell'amministratore locale.
- `admin_password`: password dell'amministratore locale. Obbligatoria alla prima
  configurazione. In seguito, ometterla per mantenere quella attuale. Almeno 15 caratteri, con
  una lettera minuscola, una maiuscola, una cifra e un simbolo. Senza a capo né caratteri di
  controllo.
- `default_locale`: lingua delle pagine e delle email del forum, come `en`, `fr`, `it` o
  `pt_BR`. Ogni membro può cambiarla nelle proprie preferenze.
- `notification_email`: indirizzo mittente delle email del forum. Vuoto significa
  `noreply@<host>`.
- `oidc_enabled`: attiva l'accesso con un provider OpenID Connect (true/false).
- `oidc_discovery_url`: indirizzo `.well-known/openid-configuration` del provider, in http o
  https. Obbligatorio con OpenID Connect.
- `oidc_client_id`: ID client registrato nel provider. Obbligatorio con OpenID Connect.
- `oidc_client_secret`: secret client. Obbligatorio la prima volta che si attiva OpenID Connect.
  In seguito, ometterlo per mantenere quello attuale.

### Errori di validazione

| Errore | Significato |
| --- | --- |
| `domain_already_used_in_traefik` | un'altra applicazione usa questo nome host |
| `admin_password_required` | prima configurazione senza password |
| `admin_password_weak` | password troppo corta o priva di un tipo di carattere |
| `admin_password_invalid_chars`, `oidc_client_secret_invalid_chars` | a capo o carattere di controllo |
| `admin_username_already_used`, `admin_email_already_used` | un altro account Discourse ha questo valore |
| `oidc_discovery_url_required`, `oidc_client_id_required`, `oidc_client_secret_required` | OpenID Connect è attivo senza questo valore |

### Cosa fa il salvataggio

Il salvataggio riavvia Discourse se è in esecuzione: Discourse legge le impostazioni solo
all'avvio. Il forum non è disponibile mentre si riavvia. Poi il modulo crea o aggiorna
l'account amministratore.

L'account amministratore è identificato dal suo ID. Un nuovo nome utente o una nuova email
rinominano lo stesso account, non creano mai un secondo amministratore. Se qualcuno elimina
questo account in Discourse, il salvataggio successivo fallisce e la pagina Impostazioni chiede
una nuova password: il modulo crea quindi di nuovo l'account.

Le impostazioni definite da NS8 arrivano a Discourse come variabili `DISCOURSE_*`. Discourse le
blocca nella propria pagina di amministrazione. Modificarle dalla pagina Impostazioni di NS8.

## Iscrizione e accesso

Per impostazione predefinita Discourse consente a chiunque di iscriversi con un account
Discourse, e il modulo mantiene questo comportamento. Per un forum privato, aprire
l'amministrazione di Discourse, poi le impostazioni di accesso:

- **invite only** (solo su invito): possono entrare solo le persone invitate.
- **must approve users** (approvazione degli utenti obbligatoria): un amministratore approva
  ogni nuovo account.
- **login required** (accesso obbligatorio): i visitatori non vedono nulla prima di accedere.

L'iscrizione con un account Discourse richiede un'email di conferma. Senza lo smarthost del
cluster, nessuno può iscriversi in questo modo né reimpostare una password.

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

Registrare Discourse nel provider come client confidenziale, con questo URI di
reindirizzamento:

```text
https://<host>/auth/oidc/callback
```

La pagina Impostazioni mostra l'URI esatto. Attivare poi OpenID Connect nelle Impostazioni con
l'URL di discovery, l'ID client e il secret client.

I membri ottengono un account Discourse al primo accesso, con il nome e l'email forniti dal
provider. Discourse non chiede di confermarli. Gli account locali continuano a funzionare,
quindi l'amministratore NS8 può sempre accedere, anche quando il provider non è disponibile.

Discourse rifiuta di scaricare documenti da indirizzi privati. Il modulo autorizza l'host
dell'URL di discovery, quindi un provider nella LAN funziona. Il documento di discovery viene
riletto a ogni avvio di Discourse.

## Email

Discourse invia le email tramite lo smarthost del cluster, quando è configurato: iscrizione,
reimpostazione della password, notifiche e riepiloghi. Una modifica dello smarthost riavvia
Discourse.

Uno smarthost sul nodo stesso, `127.0.0.1` o `localhost`, viene raggiunto dal pod senza
verifica del certificato, perché il certificato non può corrispondere all'indirizzo interno.

## Backup, ripristino, clonazione e spostamento

Il backup contiene un dump del database, i segreti (password del database, chiave segreta di
Rails, secret di OpenID Connect) e il volume `discourse-shared`. Redis contiene solo cache e
code di lavoro: non viene incluso nel backup.

I backup automatici di Discourse sono disattivati: il backup di NS8 copre già il database e i
file caricati.

Un ripristino restituisce le impostazioni, i messaggi, i file caricati e la password
dell'amministratore. Let's Encrypt viene disattivato, perché l'host potrebbe non risolversi
pubblicamente sul nuovo nodo. Riattivarlo nelle Impostazioni. Se un'altra applicazione usa
ancora il nome host, l'istanza ripristinata si avvia senza route: impostare un nuovo nome host
nelle Impostazioni.

Un clone mantiene il nome host della sorgente e non ottiene alcuna route Traefik. Impostare un
nuovo nome host nelle Impostazioni per renderlo raggiungibile. Uno spostamento mantiene il suo
nome host, con Let's Encrypt disattivato come dopo un ripristino.

## Aggiornamento

L'immagine di Discourse esegue le migrazioni del database all'avvio quando cambia versione.
Fare un backup dell'istanza prima di un aggiornamento a una nuova serie di Discourse.

Renovate apre le pull request di aggiornamento delle immagini. Discourse resta sulla sua linea
ESR, i tag `YYYY.M.P`, e una nuova serie non viene mai integrata automaticamente. Anche una
nuova versione major di Redis viene revisionata manualmente. La pagina Informazioni mostra la
versione di Discourse.

Dopo un aggiornamento, il modulo applica la password dell'amministratore rimasta in attesa da
un salvataggio eseguito mentre Discourse era fermo.

## Disinstallazione

```sh
remove-module --no-preserve discourse1
```

## Risoluzione dei problemi

Mostrare l'ambiente del modulo:

```sh
runagent -m discourse1 env
```

Mostrare le impostazioni passate a Discourse, senza i segreti:

```sh
runagent -m discourse1 podman exec discourse-app env | grep ^DISCOURSE_ | grep -v 'PASSWORD\|SECRET'
```

Eseguire una console Rails:

```sh
runagent -m discourse1 podman exec -ti -u discourse -w /var/www/discourse discourse-app bundle exec rails console
```

Leggere il log di Rails:

```sh
runagent -m discourse1 podman exec discourse-app tail -f /shared/log/rails/production.log
```

Il primo avvio esegue le migrazioni e compila gli asset. Il modulo attende fino a 15 minuti che
Discourse risponda prima di applicare l'account amministratore.

Non arriva nessuna email: controllare lo smarthost nelle impostazioni del cluster. La pagina
Impostazioni del modulo indica se è configurato.

OpenID Connect non funziona: controllare l'URI di reindirizzamento nel provider, e che il nodo
raggiunga l'URL di discovery.
