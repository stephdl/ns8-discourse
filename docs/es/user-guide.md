# Guía del usuario

[English](../user-guide.md) · [Français](../fr/user-guide.md) · **Español** · [Italiano](../it/user-guide.md) · [Deutsch](../de/user-guide.md)

Esta guía es para los miembros del foro. Su administrador le da la dirección, como
`https://forum.example.org/`, y le explica cómo iniciar sesión.

## Registro o inicio de sesión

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

**Con su cuenta de empresa.** Cuando su administrador lo ha activado, la página de inicio de
sesión muestra un botón para ello. Haga clic en él y después inicie sesión en la página de su
empresa. Su cuenta del foro se crea en su primer inicio de sesión, con el nombre y el correo de
su cuenta de empresa. No necesita confirmar nada.

**Con una cuenta del foro.** Haga clic en **Registrarse** e indique su correo, un nombre de
usuario y una contraseña. El foro le envía un correo: haga clic en su enlace para activar la
cuenta. Su administrador también puede invitarle, o aprobar su cuenta antes de que pueda
publicar.

¿Ha olvidado su contraseña del foro? Haga clic en **Iniciar sesión** y después en **Olvidé mi
contraseña**. El foro le envía un enlace por correo. Con una cuenta de empresa, cambie la
contraseña en su empresa.

## Su perfil

Haga clic en su avatar, arriba a la derecha, y después en **Preferencias**. Ahí define su
nombre, su avatar, el idioma del foro y la frecuencia con la que recibe correos.

Con una cuenta de empresa, su nombre y su correo proceden de su empresa.

## Temas y respuestas

Un tema es una conversación. Pertenece a una categoría.

- Para abrir uno, haga clic en **Nuevo tema**, póngale un título y una categoría, y después
  escriba y publique.
- Para contestar, haga clic en **Responder** bajo una publicación. Use **Citar** para citar una
  parte de ella.
- Para seguir un tema o una categoría, use el botón de la campana. **Vigilar** le envía cada
  publicación nueva, **Seguir** las cuenta, **Silenciado** las oculta.

Puede adjuntar imágenes y archivos arrastrándolos al editor. Su administrador define qué tipos
de archivo y qué tamaño acepta el foro.

## Notificaciones y correo

La campana de su avatar muestra sus notificaciones: respuestas a sus mensajes, menciones con
`@your-name`, "me gusta" y mensajes privados.

El foro le envía un correo cuando no está conectado y alguien le responde, le menciona o le envía
un mensaje. También puede enviarle un resumen de los temas populares. Cambie ambas cosas en
**Preferencias > Correos electrónicos**.

Los correos proceden de la dirección de remitente elegida por su administrador, como
`noreply@forum.example.org`. No responda a ellos: conteste en el foro. La respuesta por correo no
está configurada en este foro.

## Idioma

El foro se abre en el idioma elegido por su administrador. Cámbielo en **Preferencias >
Interfaz**.
