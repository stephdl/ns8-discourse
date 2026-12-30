# Arquitectura

[English](../architecture.md) · [Français](../fr/architecture.md) · **Español** · [Italiano](../it/architecture.md) · [Deutsch](../de/architecture.md)

Cómo funciona ns8-discourse por dentro. Para el uso diario del módulo, consulte la
[guía del administrador](admin-guide.md).

## Red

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

El core asigna un puerto TCP. Con él, el pod publica nginx en `127.0.0.1` del nodo, detrás de
Traefik. No hay nada más abierto. nginx escucha solo en IPv4, ya que la red del pod no tiene
IPv6.

nginx confía en la cabecera `X-Forwarded-For` de Traefik. Sin ella, los límites de peticiones
por dirección de Discourse contarían a todos los miembros como un solo cliente.

El pod usa slirp4netns con `allow_host_loopback`: el loopback del nodo es `10.0.2.2` dentro del
pod. A un smarthost en `127.0.0.1` o `localhost` del nodo se accede por ahí, sin comprobar el
certificado.

## Componentes

| Contenedor | Imagen | Función |
| --- | --- | --- |
| `discourse-app` | `docker.io/discourse/discourse`, línea ESR | nginx, Rails, tareas de Sidekiq |
| `postgresql-app` | `docker.io/discourse/postgres` | base de datos `discourse`, con las extensiones que Discourse necesita |
| `redis-app` | `docker.io/redis` | caché y colas de tareas, guardadas cada minuto en su volumen |

### Unidades de systemd

`discourse.service` crea el pod e inicia `postgresql-app.service` y `redis-app.service`, que
esperan hasta que su servidor responde, y después `discourse-app.service`.

Antes de que arranque `discourse-app`, `discourse-config` escribe `discourse.env` a partir de los
ajustes del módulo y del smarthost del clúster, y el documento de descubrimiento de OpenID
Connect en caché se elimina de Redis. Discourse solo lee sus ajustes al arrancar.

### Volúmenes y archivos

| Volumen o archivo | Contiene | Copia de seguridad |
| --- | --- | --- |
| `discourse-shared` | archivos subidos | sí |
| `postgres-data` | datos de PostgreSQL | mediante un volcado |
| `redis-data` | datos de Redis | no |
| `secrets/postgres.env` | contraseñas de la base de datos | sí |
| `secrets/discourse.env` | contraseña de la base de datos, clave secreta de Rails | sí |
| `secrets/oidc.env` | secreto de cliente de OpenID Connect | sí |
| `discourse.env` | ajustes, contraseña del smarthost | no, se vuelve a escribir en cada arranque |

`create-module` genera las contraseñas de la base de datos y una clave secreta de Rails de 128
caracteres hexadecimales. Con otra longitud, Discourse conservaría su propia clave en Redis, que
no se incluye en la copia de seguridad.

## Ajustes

`discourse-config` convierte los ajustes del módulo en variables `DISCOURSE_*`:

| Variable | Valor |
| --- | --- |
| `DISCOURSE_HOSTNAME`, `DISCOURSE_FORCE_HTTPS` | el host, `true` |
| `DISCOURSE_NOTIFICATION_EMAIL` | el remitente, o `noreply@<host>` |
| `DISCOURSE_DEFAULT_LOCALE` | el idioma |
| `DISCOURSE_AUTOMATIC_BACKUPS_ENABLED` | `false` |
| `DISCOURSE_OPENID_CONNECT_*` | URL de descubrimiento, ID de cliente, ámbito `openid profile email` |
| `DISCOURSE_AUTH_SKIP_CREATE_CONFIRM` | `true` con OpenID Connect |
| `DISCOURSE_ALLOWED_INTERNAL_HOSTS` | host de la URL de descubrimiento |
| `DISCOURSE_SMTP_*` | el smarthost del clúster, cuando está configurado |

Un ajuste definido de esta forma queda bloqueado en la página de administración de Discourse.

## Cuenta de administrador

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

La contraseña nunca pasa por el entorno del módulo. `configure-module` la escribe en
`secrets/admin_password`. `discourse-apply-admin` la pasa a Rails en un archivo de entorno
privado y lo elimina cuando Discourse lo confirma. Si Discourse no está en ejecución, el archivo
espera al siguiente guardado o a la siguiente actualización.

Antes de guardar nada, un paso de validación pregunta a PostgreSQL si otra cuenta ya tiene el
nombre de usuario o el correo.

## Copia de seguridad y restauración

```mermaid
flowchart LR
    P[("postgresql-app")] -- "pg_dump, custom format" --> F["state/discourse.pg_dump"]
    F --> R[("Restic backup")]
    S["secrets"] --> R
    V[("discourse-shared")] --> R
```

Antes de la copia de seguridad, `module-dump-state` vuelca la base de datos. Hace fallar la copia
cuando la base de datos no responde: una copia sin el volcado no se podría restaurar.
`module-cleanup-state` elimina el volcado después.

`restore-module` vuelve a copiar los ajustes. Restaura el volcado en un contenedor temporal de
PostgreSQL sin red: la imagen crea el rol y las extensiones, y después `pg_restore` carga el
resto con el rol `discourse`. A continuación ejecuta `configure-module` con Let's Encrypt
desactivado. Si otra aplicación usa el nombre de host, inicia el pod sin ruta.

`clone-module` sin `replace` se detiene ahí: el clon no tiene ruta hasta que recibe un nuevo
nombre de host. Con `replace`, un traslado, ejecuta `configure-module` con el mismo host y Let's
Encrypt desactivado.

## Eventos y actualización

`smarthost-changed` reinicia `discourse-app`, para que lea los nuevos ajustes de correo.

`update-module.d/20restart` reinicia el pod con las nuevas imágenes. La imagen de Discourse
ejecuta sus migraciones al arrancar. Después aplica la contraseña de administrador pendiente, si
la hay.

## Acciones

| Acción | Hace |
| --- | --- |
| `create-module` | contraseñas de la base de datos, clave secreta de Rails |
| `configure-module` | valida, define la ruta, el entorno y los secretos, inicia los servicios, aplica la cuenta de administrador |
| `get-configuration` | lee los ajustes, la URI de redirección y el estado del smarthost, nunca los secretos |
| `clone-module`, `restore-module` | copia y restauración |
| `destroy-module` | nada más, el core elimina la ruta |
