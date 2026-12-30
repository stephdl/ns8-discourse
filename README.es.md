# ns8-discourse

[English](README.md) · [Français](README.fr.md) · **Español** · [Italiano](README.it.md) · [Deutsch](README.de.md)

Foro comunitario [Discourse](https://www.discourse.org/) para [NethServer 8](https://github.com/NethServer/ns8-core).
Los miembros abren temas, responden, siguen categorías y reciben avisos por correo. Inician
sesión con una cuenta de Discourse o con la cuenta de un proveedor OpenID Connect, como
Keycloak.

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

El módulo ejecuta la imagen oficial `discourse/discourse`, con PostgreSQL (`discourse/postgres`)
y Redis en el mismo pod rootless. Traefik publica el foro en su propio nombre de host.

NS8 crea una cuenta de administrador local, que no necesita ningún correo para activarse. El
idioma del foro, la dirección del remitente, el servidor de correo y el inicio de sesión con
OpenID Connect se definen en la página Configuración de NS8. Discourse bloquea esos ajustes en
su propia página de administración.

## Documentación

- [Guía del administrador](docs/es/admin-guide.md): para el administrador de NS8. Instalación,
  ajustes, OpenID Connect, correo, registro, copia de seguridad y restauración, actualización,
  resolución de problemas.
- [Guía del usuario](docs/es/user-guide.md): para los miembros del foro. Registro o inicio de
  sesión, perfil, temas, notificaciones.
- [Arquitectura](docs/es/architecture.md): contenedores, ajustes, cuenta de administrador, OpenID
  Connect, copia de seguridad y acciones.

## Inicio rápido

```sh
add-module ghcr.io/stephdl/discourse:latest 1
```

La salida del comando devuelve el nombre de la instancia, por ejemplo `discourse1`. Después,
rellene la página Configuración, o bien:

```sh
api-cli run module/discourse1/configure-module --data '{"host": "forum.example.org", "lets_encrypt": false, "admin_username": "admin", "admin_email": "admin@example.org", "admin_password": "Very-l0ng-Passw0rd!", "default_locale": "en", "notification_email": "", "oidc_enabled": false}'
```

Let's Encrypt necesita que `host` sea un nombre de dominio público válido que apunte al nodo.
Ponga `lets_encrypt` a `true` solo en ese caso, o la solicitud del certificado fallará.

El primer arranque ejecuta las migraciones de la base de datos y compila los recursos. Tarda
entre uno y dos minutos. Después, abra `https://forum.example.org/` e inicie sesión con la
cuenta de administrador.

Configure el smarthost del clúster antes de abrir el foro: sin él, nadie puede registrarse con
una cuenta de Discourse ni restablecer una contraseña.

## Limitaciones conocidas

- De forma predeterminada, cualquiera puede registrarse. Restrínjalo en la administración de
  Discourse si el foro es privado.
- Guardar los ajustes reinicia Discourse. El foro no está disponible mientras vuelve a
  arrancar.
- Let's Encrypt se desactiva tras una restauración o un traslado. Vuelva a activarlo en
  Configuración.
- El módulo no configura la respuesta por correo.
- Las copias de seguridad automáticas de Discourse están desactivadas. La copia de seguridad de
  NS8 cubre el foro.

## Pruebas

Las pruebas de Robot Framework de [tests/](tests/) se ejecutan en un nodo NS8, en uno de dos
escenarios:

- `install` instala la imagen que se prueba en un nodo limpio.
- `update` instala la versión publicada de la forja de stephdl y después la pasa a la imagen que
  se prueba con `update-module`. Comprueba que Discourse responde y que la cuenta de
  administrador se conserva.

Ambos comprueban las reglas de contraseña, la configuración, la ruta a través de Traefik, la
cuenta de administrador y una reconfiguración sin contraseña. La CI ejecuta los dos escenarios.
`test-module.sh` ejecuta el escenario `install`:

```sh
./test-module.sh <leader address> ghcr.io/stephdl/discourse:latest
```

## Traducciones

La interfaz está traducida al inglés, francés, italiano, alemán, español, portugués, portugués
de Brasil y euskera, en `ui/public/i18n/<lang>/translation.json`. Este README y las páginas de
`docs/` están traducidos al francés, español, italiano y alemán, en `README.<lang>.md` y
`docs/<lang>/`.
