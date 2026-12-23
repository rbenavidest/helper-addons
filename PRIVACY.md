# Política de privacidad de Helper Synchronizer

[English version below](#helper-synchronizer-privacy-policy)

Última actualización: 23 de diciembre de 2026

Helper Synchronizer es un programa gratuito para Windows y Linux que copia los
datos guardados de los addons Helper de WoW Forever entre los equipos de una
misma persona, a través de su propio Google Drive.

**No hay ningún servidor intermedio.** Los datos van directamente de tu equipo
a tu Google Drive. El autor del programa no los recibe ni puede verlos.

## A qué datos de Google accede

- **Los archivos que el propio programa crea en tu Google Drive** (permiso
  `drive.file`). No puede ver ni abrir el resto de tus archivos.
- **La dirección de correo de tu cuenta de Google**, solo para mostrarte con qué
  cuenta estás conectado.

## Para qué los usa

Solo para comparar, subir y bajar los datos guardados de los addons (ajustes y
progreso en el juego) cuando tú lo pides. No se usan para publicidad, para
estadísticas ni para entrenar modelos de inteligencia artificial.

## Dónde se guardan

- **En tu Google Drive**, en la carpeta «Helper Synchronizer»: los archivos de
  datos de los addons. Sus carpetas llevan los nombres de las carpetas de tu
  cuenta y de tus personajes en el juego.
- **En tu equipo**, en la carpeta de configuración del programa: la sesión de
  Google, tu dirección de correo, la carpeta del juego, una huella (SHA-256) de
  cada archivo sincronizado y copias de los últimos archivos sustituidos.

La comunicación con Google va cifrada (HTTPS). El programa no ve tu contraseña:
la escribes en la página de Google, en tu navegador.

## Con quién se comparten

Con nadie. El programa solo se conecta a Google, para lo descrito arriba, y a
GitHub, para saber qué addons hay publicados y descargar sus propias
actualizaciones. A GitHub no se le envían tus archivos ni datos de tu cuenta de
Google; como en cualquier conexión, GitHub ve tu dirección IP.

## Cuánto tiempo se conservan y cómo borrarlos

Se conservan hasta que tú los borres:

- **Datos en Drive**: borra la carpeta «Helper Synchronizer».
- **Sesión en un equipo**: pulsa `d` en el programa.
- **Todo lo guardado en un equipo**: borra `%APPDATA%\helper-synchronizer` en
  Windows o `~/.config/helper-synchronizer` en Linux.
- **Permiso del programa**: retíralo en
  [tu cuenta de Google](https://myaccount.google.com/connections).

## Uso de los datos de Google

El uso de la información recibida de las API de Google cumple la
[Política de Datos de Usuario de los Servicios de las API de Google](https://developers.google.com/terms/api-services-user-data-policy),
incluidos los requisitos de uso limitado.

## Cambios y contacto

Los cambios de esta política se publican en esta página. Para cualquier duda,
abre una [incidencia](https://github.com/rbenavidest/helper-addons/issues). Es
pública: no incluyas datos personales.

---

# Helper Synchronizer privacy policy

Last updated: December 23, 2026

Helper Synchronizer is a free program for Windows and Linux that copies the
saved data of the Helper addons for WoW Forever between the devices of one
person, through their own Google Drive.

**There is no server in between.** The data goes directly from your device to
your Google Drive. The author of the program does not receive it and cannot see
it.

## Google data it accesses

- **The files that the program itself creates in your Google Drive** (the
  `drive.file` permission). It cannot see or open the rest of your files.
- **The email address of your Google account**, only to show you which account
  is connected.

## What it is used for

Only to compare, upload and download the saved data of the addons (settings and
in-game progress) when you ask for it. It is not used for advertising, analytics
or training artificial intelligence models.

## Where it is stored

- **In your Google Drive**, in the "Helper Synchronizer" folder: the data files
  of the addons. Its folders have the names of the folders of your game account
  and characters.
- **On your device**, in the configuration folder of the program: the Google
  session, your email address, the game folder, a SHA-256 hash of each
  synchronized file and copies of the last replaced files.

The connection with Google is encrypted (HTTPS). The program never sees your
password: you type it on Google's page, in your browser.

## Who it is shared with

Nobody. The program only connects to Google, for what is described above, and to
GitHub, to know which addons are published and to download its own updates. Your
files and your Google account data are not sent to GitHub; as in any connection,
GitHub sees your IP address.

## How long it is kept and how to delete it

It is kept until you delete it:

- **Data on Drive**: delete the "Helper Synchronizer" folder.
- **Session on a device**: press `d` in the program.
- **Everything stored on a device**: delete `%APPDATA%\helper-synchronizer` on
  Windows or `~/.config/helper-synchronizer` on Linux.
- **The program's permission**: remove it in
  [your Google Account](https://myaccount.google.com/connections).

## Use of Google data

The use of information received from Google APIs adheres to the
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy),
including the Limited Use requirements.

## Changes and contact

Changes to this policy are published on this page. If you have any questions,
open an [issue](https://github.com/rbenavidest/helper-addons/issues). It is
public: do not include personal data.
