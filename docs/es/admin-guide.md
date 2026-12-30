# Guía del administrador

[English](../admin-guide.md) · [Français](../fr/admin-guide.md) · **Español** · [Italiano](../it/admin-guide.md) · [Deutsch](../de/admin-guide.md)

Esta guía es para el administrador de NS8 que gestiona el foro. Los miembros del foro tienen su
propia [guía del usuario](user-guide.md). El funcionamiento interno del módulo se explica en
[arquitectura](architecture.md).

Los ejemplos usan la instancia `discourse1`.

## Instalación

```sh
add-module ghcr.io/stephdl/discourse:latest 1
```

La salida del comando devuelve el nombre de la instancia, por ejemplo `discourse1`.

El volumen `discourse-shared` se puede colocar en un disco adicional durante la instalación.
Contiene los archivos subidos por los miembros. En un mismo nodo pueden funcionar varias
instancias, cada una con su propio nombre de host.

## Páginas del módulo

**Estado** muestra los servicios, las imágenes y los volúmenes, con un botón para abrir el foro.

**Configuración** contiene el nombre de host, Let's Encrypt, la cuenta de administrador, el
idioma predeterminado, la dirección del remitente y el inicio de sesión con OpenID Connect.
También indica si el smarthost del clúster está configurado.

**Acerca de** muestra la versión de Discourse junto a la versión del módulo.

## Ajustes

Rellene la página Configuración, o ejecute `configure-module`:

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

Consulte los ajustes con `api-cli run module/discourse1/get-configuration`. Nunca devuelve las
contraseñas, solo si están definidas. También proporciona la URI de redirección para OpenID
Connect.

### Campos

`host`, `lets_encrypt`, `admin_username`, `admin_email`, `default_locale` y `oidc_enabled` son
siempre obligatorios.

- `host`: nombre de host del foro, con al menos un punto. No debe estar en uso por otra ruta de
  Traefik. HTTP siempre se redirige a HTTPS.
- `lets_encrypt`: solicitar un certificado Let's Encrypt (true/false). Necesita un nombre
  público que apunte al nodo.
- `admin_username`: nombre de usuario del administrador local. De 3 a 20 caracteres: letras,
  dígitos, punto, guion y guion bajo. Debe terminar con una letra o un dígito.
- `admin_email`: correo del administrador local.
- `admin_password`: contraseña del administrador local. Obligatoria en la primera
  configuración. Omítala después para conservar la actual. Al menos 15 caracteres, con una letra
  minúscula, una letra mayúscula, un dígito y un símbolo. Sin saltos de línea ni caracteres de
  control.
- `default_locale`: idioma de las páginas y correos del foro, como `en`, `fr`, `it` o `pt_BR`.
  Cada miembro puede cambiarlo en sus preferencias.
- `notification_email`: dirección del remitente de los correos del foro. Vacío significa
  `noreply@<host>`.
- `oidc_enabled`: activar el inicio de sesión con un proveedor OpenID Connect (true/false).
- `oidc_discovery_url`: la dirección `.well-known/openid-configuration` del proveedor, en http o
  https. Obligatoria con OpenID Connect.
- `oidc_client_id`: el ID de cliente registrado en el proveedor. Obligatorio con OpenID Connect.
- `oidc_client_secret`: el secreto de cliente. Obligatorio la primera vez que se activa OpenID
  Connect. Omítalo después para conservar el actual.

### Errores de validación

| Error | Significado |
| --- | --- |
| `domain_already_used_in_traefik` | otra aplicación usa este nombre de host |
| `admin_password_required` | primera configuración sin contraseña |
| `admin_password_weak` | contraseña demasiado corta o sin algún tipo de carácter |
| `admin_password_invalid_chars`, `oidc_client_secret_invalid_chars` | salto de línea o carácter de control |
| `admin_username_already_used`, `admin_email_already_used` | lo tiene otra cuenta de Discourse |
| `oidc_discovery_url_required`, `oidc_client_id_required`, `oidc_client_secret_required` | OpenID Connect está activado sin este dato |

### Qué hace al guardar

Al guardar, Discourse se reinicia si está en ejecución: solo lee sus ajustes al arrancar. El
foro no está disponible mientras vuelve a arrancar. Después, el módulo crea o actualiza la
cuenta de administrador.

La cuenta de administrador se identifica por su ID. Un nuevo nombre de usuario o correo cambia
el nombre de la misma cuenta, nunca crea un segundo administrador. Si alguien elimina esta
cuenta en Discourse, el siguiente guardado falla y la página Configuración pide una nueva
contraseña: entonces el módulo vuelve a crear la cuenta.

Los ajustes definidos desde NS8 llegan a Discourse como variables `DISCOURSE_*`. Discourse los
bloquea en su propia página de administración. Cámbielos desde la página Configuración de NS8.

## Registro y acceso

De forma predeterminada, Discourse permite que cualquiera se registre con una cuenta de
Discourse, y el módulo mantiene este comportamiento. Para un foro privado, abra la
administración de Discourse y después los ajustes de inicio de sesión:

- **invite only** (solo por invitación): solo pueden unirse las personas invitadas.
- **must approve users** (aprobar usuarios): un administrador aprueba cada cuenta nueva.
- **login required** (inicio de sesión obligatorio): los visitantes no ven nada antes de iniciar
  sesión.

Un registro con una cuenta de Discourse necesita un correo para confirmarse. Sin el smarthost
del clúster, nadie puede registrarse de esta forma ni restablecer una contraseña.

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

Registre Discourse en el proveedor como cliente confidencial, con esta URI de redirección:

```text
https://<host>/auth/oidc/callback
```

La página Configuración muestra la URI exacta. Después, active OpenID Connect en Configuración
con la URL de descubrimiento, el ID de cliente y el secreto de cliente.

Los miembros obtienen una cuenta de Discourse en su primer inicio de sesión, con el nombre y el
correo que facilita el proveedor. Discourse no les pide que los confirmen. Las cuentas locales
siguen funcionando, así que el administrador de NS8 siempre puede iniciar sesión, incluso cuando
el proveedor está caído.

Discourse se niega a descargar documentos de direcciones privadas. El módulo autoriza el host de
la URL de descubrimiento, así que un proveedor en la LAN funciona. El documento de
descubrimiento se vuelve a leer en cada arranque de Discourse.

## Correo

Discourse envía sus correos a través del smarthost del clúster, cuando está configurado:
registro, restablecimiento de contraseña, notificaciones y resúmenes. Un cambio del smarthost
reinicia Discourse.

A un smarthost en el propio nodo, `127.0.0.1` o `localhost`, se accede desde el pod sin
comprobar el certificado, ya que el certificado no puede coincidir con la dirección interna.

## Copia de seguridad, restauración, clonación y traslado

La copia de seguridad contiene un volcado de la base de datos, los secretos (contraseña de la
base de datos, clave secreta de Rails, secreto de OpenID Connect) y el volumen
`discourse-shared`. Redis solo guarda cachés y colas de tareas: no se incluye en la copia.

Las copias de seguridad automáticas de Discourse están desactivadas: la copia de seguridad de
NS8 ya cubre la base de datos y los archivos subidos.

Una restauración recupera los ajustes, las publicaciones, los archivos subidos y la contraseña
del administrador. Let's Encrypt se desactiva, porque es posible que el host no se resuelva
públicamente en el nuevo nodo. Vuelva a activarlo en Configuración. Si otra aplicación sigue
usando el nombre de host, la instancia restaurada arranca sin ruta: indique un nuevo nombre de
host en Configuración.

Un clon conserva el nombre de host de su origen y no recibe ninguna ruta de Traefik. Indique un
nuevo nombre de host en Configuración para que sea accesible. Un traslado conserva su nombre de
host, con Let's Encrypt desactivado como tras una restauración.

## Actualización

La imagen de Discourse ejecuta las migraciones de la base de datos al arrancar cuando cambia su
versión. Haga una copia de seguridad de la instancia antes de actualizar a una nueva serie de
Discourse.

Renovate abre las pull requests de actualización de imágenes. Discourse se mantiene en su línea
ESR, las etiquetas `YYYY.M.P`, y una nueva serie nunca se fusiona de forma automática. Una nueva
versión mayor de Redis también se revisa a mano. La página Acerca de muestra la versión de
Discourse.

Tras una actualización, el módulo aplica una contraseña de administrador que haya quedado
pendiente de un guardado realizado mientras Discourse estaba parado.

## Desinstalación

```sh
remove-module --no-preserve discourse1
```

## Resolución de problemas

Mostrar el entorno del módulo:

```sh
runagent -m discourse1 env
```

Mostrar los ajustes que se pasan a Discourse, sin los secretos:

```sh
runagent -m discourse1 podman exec discourse-app env | grep ^DISCOURSE_ | grep -v 'PASSWORD\|SECRET'
```

Ejecutar una consola de Rails:

```sh
runagent -m discourse1 podman exec -ti -u discourse -w /var/www/discourse discourse-app bundle exec rails console
```

Leer el registro de Rails:

```sh
runagent -m discourse1 podman exec discourse-app tail -f /shared/log/rails/production.log
```

El primer arranque ejecuta las migraciones y compila los recursos. El módulo espera hasta 15
minutos a que Discourse responda antes de aplicar la cuenta de administrador.

No llega ningún correo: compruebe el smarthost en los ajustes del clúster. La página
Configuración del módulo indica si está definido.

OpenID Connect falla: compruebe la URI de redirección en el proveedor y que el nodo alcanza la
URL de descubrimiento.
