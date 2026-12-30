# ns8-discourse

[English](README.md) · [Français](README.fr.md) · [Español](README.es.md) · **Italiano** · [Deutsch](README.de.md)

Forum di comunità [Discourse](https://www.discourse.org/) per
[NethServer 8](https://github.com/NethServer/ns8-core). I membri aprono argomenti, rispondono,
seguono le categorie e ricevono notifiche via email. Accedono con un account Discourse, oppure
con l'account di un provider OpenID Connect come Keycloak.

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

Il modulo esegue l'immagine ufficiale `discourse/discourse`, con PostgreSQL
(`discourse/postgres`) e Redis nello stesso pod rootless. Traefik lo pubblica sul suo nome host.

NS8 crea un account amministratore locale, che non richiede email di attivazione. La lingua del
forum, l'indirizzo mittente, il server di posta e l'accesso con OpenID Connect si impostano
dalla pagina Impostazioni di NS8. Discourse blocca queste impostazioni nella propria pagina di
amministrazione.

## Documentazione

- [Guida per l'amministratore](docs/it/admin-guide.md): per l'amministratore NS8. Installazione,
  impostazioni, OpenID Connect, email, iscrizione, backup e ripristino, aggiornamento,
  risoluzione dei problemi.
- [Guida utente](docs/it/user-guide.md): per i membri del forum. Iscrizione o accesso, profilo,
  argomenti, notifiche.
- [Architettura](docs/it/architecture.md): container, impostazioni, account amministratore, OpenID
  Connect, backup e azioni.

## Avvio rapido

```sh
add-module ghcr.io/stephdl/discourse:latest 1
```

L'output del comando restituisce il nome dell'istanza, per esempio `discourse1`. Compilare poi
la pagina Impostazioni, oppure:

```sh
api-cli run module/discourse1/configure-module --data '{"host": "forum.example.org", "lets_encrypt": false, "admin_username": "admin", "admin_email": "admin@example.org", "admin_password": "Very-l0ng-Passw0rd!", "default_locale": "en", "notification_email": "", "oidc_enabled": false}'
```

Let's Encrypt richiede per `host` un nome di dominio pubblico valido, che punti al nodo.
Impostare `lets_encrypt` a `true` solo in questo caso, altrimenti la richiesta del certificato
fallisce.

Il primo avvio esegue le migrazioni del database e compila gli asset, e richiede uno o due
minuti. Aprire poi `https://forum.example.org/` e accedere con l'account amministratore.

Configurare lo smarthost del cluster prima di aprire il forum: senza di esso, nessuno può
iscriversi con un account Discourse né reimpostare una password.

## Limiti noti

- Per impostazione predefinita chiunque può iscriversi. Limitare l'iscrizione
  nell'amministrazione di Discourse se il forum è privato.
- Il salvataggio delle impostazioni riavvia Discourse. Il forum non è disponibile mentre si
  riavvia.
- Let's Encrypt viene disattivato dopo un ripristino o uno spostamento. Riattivarlo nelle
  Impostazioni.
- La risposta via email non è configurata dal modulo.
- I backup automatici di Discourse sono disattivati. Il backup di NS8 copre il forum.

## Test

I test Robot Framework in [tests/](tests/) girano su un nodo NS8, in uno di due scenari:

- `install` installa l'immagine da testare su un nodo pulito.
- `update` installa la release della forge di stephdl, poi la porta all'immagine da testare con
  `update-module`. Verifica che Discourse risponda e che l'account amministratore resti.

Entrambi verificano le regole sulle password, la configurazione, la route attraverso Traefik,
l'account amministratore e una riconfigurazione senza password. La CI esegue entrambi gli
scenari. `test-module.sh` esegue lo scenario `install`:

```sh
./test-module.sh <leader address> ghcr.io/stephdl/discourse:latest
```

## Traduzioni

L'interfaccia è tradotta in inglese, francese, italiano, tedesco, spagnolo, portoghese,
portoghese brasiliano e basco, in `ui/public/i18n/<lang>/translation.json`. Questo README e le
pagine di `docs/` sono tradotti in francese, spagnolo, italiano e tedesco, in
`README.<lang>.md` e `docs/<lang>/`.
