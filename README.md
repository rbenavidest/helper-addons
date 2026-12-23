# Helper addons

Addons para **WoW Forever** que añaden pequeñas mejoras a la interfaz del juego,
y su instalador. Aquí solo se publican las versiones listas para instalar.

## Instalar

1. Descarga el instalador para tu sistema:
   - **Windows**: [helper-installer.exe](https://github.com/rbenavidest/helper-addons/releases/latest/download/helper-installer.exe)
   - **Linux / Steam Deck**: [helper-installer](https://github.com/rbenavidest/helper-addons/releases/latest/download/helper-installer)
2. Guárdalo en una carpeta propia: junto a él se crea `helper-installer.json`,
   donde recuerda la carpeta del juego.
3. Ábrelo con doble clic:
   - **Windows**: si Windows SmartScreen avisa de que es una aplicación
     desconocida, pulsa «Más información» > «Ejecutar de todas formas».
   - **Linux / Steam Deck** (modo escritorio): pulsa «Lanzar»; se abre en una
     ventana de terminal. Si no se abre, dale permiso de ejecución (en Dolphin,
     clic derecho > Propiedades > Permisos > «Es ejecutable») y vuelve a probar.

## Uso

1. Escribe o pega la carpeta del juego: la de World of Warcraft, su `_forever_`
   o `_forever_/Interface/AddOns`. El instalador comprueba al momento que es
   WoW Forever y te dice dónde irán los addons.
2. Pulsa `tab` para pasar a la lista de addons. Cada uno muestra su descripción,
   la versión instalada y la publicada; los que ya tienes salen marcados.
   - `espacio` marca o desmarca un addon; `a` marca o desmarca todos.
   - Marcado y no instalado: se instala. Marcado con otra versión: se actualiza.
     Desmarcado e instalado: se desinstala.
3. Pulsa `intro`: verás un resumen de los cambios y, al confirmar, se aplican.
4. En el juego, `/reload` (o reinicia) para cargar los cambios.

Para actualizar los addons, vuelve a abrir el instalador y pulsa `intro`: los
que tengan una versión nueva ya salen marcados para actualizarse.

## Bueno saber

- El instalador solo toca los addons de esta lista: los demás addons que
  tengas no se modifican nunca.
- Al desinstalar un addon se conservan sus ajustes guardados.
- Si hay una versión nueva del instalador, te pedirá actualizarse antes de
  seguir; se actualiza solo y se vuelve a abrir.
- Necesita conexión a Internet para ver la lista de addons.

## Helper Synchronizer

Programa para Windows y Linux (Steam Deck) que lleva los ajustes y el progreso
guardado de los addons Helper de un equipo a otro, a través de tu propio Google
Drive. Tú inicias sesión con tu cuenta de Google, y los datos van directamente
de tu equipo a la carpeta «Helper Synchronizer» de tu Drive, donde puedes verlos
y descargarlos. El programa solo puede abrir los archivos que él mismo crea.

Descárgalo en las [releases del sincronizador](https://github.com/rbenavidest/helper-addons/releases?q=synchronizer),
en el apartado «Assets» de la más reciente:

- **Windows**: `helper-synchronizer.exe`
- **Linux / Steam Deck** (modo escritorio): `helper-synchronizer`

Úsalo con el juego cerrado: después de jugar en un equipo y antes de jugar en
otro, con la misma cuenta de Google en los dos.

[Política de privacidad / Privacy policy](PRIVACY.md)
