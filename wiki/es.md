[English](https://github.com/fibo3090-code/uni-tf3/wiki/en) · [Français](https://github.com/fibo3090-code/uni-tf3/wiki/fr) · [Deutsch](https://github.com/fibo3090-code/uni-tf3/wiki/de) · **Español** · [Italiano](https://github.com/fibo3090-code/uni-tf3/wiki/it) · [Nederlands](https://github.com/fibo3090-code/uni-tf3/wiki/nl) · [Polski](https://github.com/fibo3090-code/uni-tf3/wiki/pl) · [Português (Brasil)](https://github.com/fibo3090-code/uni-tf3/wiki/pt-br) · [Русский](https://github.com/fibo3090-code/uni-tf3/wiki/ru) · [日本語](https://github.com/fibo3090-code/uni-tf3/wiki/ja) · [한국어](https://github.com/fibo3090-code/uni-tf3/wiki/ko) · [简体中文](https://github.com/fibo3090-code/uni-tf3/wiki/zh-cn) · [繁體中文](https://github.com/fibo3090-code/uni-tf3/wiki/zh-tw)

# Uni: ayuda y solución de problemas

**[Informar de un problema](https://github.com/fibo3090-code/uni-tf3/issues/new?template=es.yml)**

Uni todavía no ha salido: esta guía describe la primera versión. Los nombres en *cursiva* son los del juego en inglés.

## El juego se cierra o se congela

1. Vuelve a abrir el juego y carga una partida guardada **antes** del problema. Para los guardados automáticos: *Load Game* y luego el icono de ajustes en la tarjeta de tu partida.
2. Si vuelve a pasar en el mismo momento, [busca el mod culpable](#fault).
3. En ambos casos, [envía un informe](#report) con los [archivos del fallo](#files). Después de un cierre, Uni pone un punto en su botón y te ofrece ayuda.

## El juego no arranca

1. **Comprueba los archivos del juego.** Steam: clic derecho en el juego, *Properties*, y la opción que verifica los archivos. Epic: los tres puntos junto al juego, *Verify*. GOG Galaxy: *Manage Installation*, *Verify / Repair*.
2. **Actualiza el controlador** de tu tarjeta gráfica.
3. **Con el juego cerrado, borra la carpeta `shader_cache`.** Está junto a [`crash_dump`](#files) y el juego la vuelve a crear. No borres nada más ahí: tus partidas están en el mismo sitio.

## Una partida no se carga

- **El botón *Load Game* está gris:** seguramente falta un mod. Haz clic en el icono de ajustes de la tarjeta de la partida, mira su lista de mods y vuelve a suscribirte al que falta.
- **El juego se cierra al cargar:** desactiva todos los mods para esta carga, cierra la sesión del *Mod Hub* y vuelve a abrir el juego. Es solo una prueba: **no guardes encima de tu partida**, sin sus mods puede dañarse.

## Uni no aparece

- **Suscribirse no basta:** un mod se activa en cada partida. Partida nueva: la pestaña *Add Mods* y luego *Activate*. Partida existente: el icono de ajustes de su tarjeta y luego la lista de mods.
- **Activa también Uni: Core.** Todos los demás mods de Uni lo necesitan.
- **La descarga falla (error 20997):** en el *Mod Hub*, haz clic en tu nombre, cierra la sesión y vuelve a iniciarla.

<a name="fault"></a>

## Encontrar el mod culpable

1. Empieza una **partida nueva** solo con los mods de Uni. Si el problema está ahí, viene de Uni: envía un informe.
2. Si no, vuelve a activar tus otros mods por mitades hasta que vuelva. El culpable está en la última mitad: divídela otra vez.
3. Nombra ese mod en tu informe, aunque no sea Uni: dos mods pueden estorbarse. Esto también sirve cuando el juego va lento.

<a name="files"></a>

## Encontrar los archivos del fallo

En la ventana de informe de Uni, **Abrir la carpeta de fallos**. Sin Uni: *Settings* del juego, *Advanced*, *Open User Data Folder*, y luego la carpeta `crash_dump`. Si el juego no se abre, busca aquí:

| | |
|---|---|
| Steam, Windows | `C:\Program Files (x86)\Steam\userdata\<number>\3493540\local\crash_dump` |
| Steam, Linux | `~/.local/share/Steam/userdata/<number>/3493540/local/crash_dump` |
| Steam, macOS | `~/Library/Application Support/Steam/userdata/<number>/3493540/local/crash_dump` |
| GOG / Epic, Windows | `%APPDATA%\Transport Fever 3\crash_dump` |
| GOG, Linux | `~/.local/share/Transport Fever 3/crash_dump` |
| GOG / Epic, macOS | `~/Library/Application Support/Transport Fever 3/crash_dump` |

Toma el archivo `.json` más reciente y el `.txt` de la misma hora. Hazlo antes de volver a abrir el juego si quieres `stdout.txt`: se reescribe en cada arranque.

**Estos archivos pueden contener el nombre de tu cuenta de Windows.** Búscalo y quítalo antes de enviarlos, porque los informes son públicos.

## Quitar Uni de una partida

1. Abre **Ajustes de Uni**, la pestaña **Quitar Uni**, y luego **Preparar la retirada**. Deja correr el juego hasta que Uni diga que todo está listo.
2. Guarda, sal y desactiva los mods de Uni para esta partida. El juego dirá que faltan mods: es normal.

<a name="report"></a>

## Informar de un problema

1. En el juego, abre **Ajustes de Uni** y luego **Informar de un problema**, abajo. Este botón llega con la primera versión.
2. Di qué ha fallado. El juego te da entonces una sola dirección: cópiala.
3. Ábrela en tu navegador. El formulario aparece en español y ya relleno: pulsa **Create**.

**¿El formulario está vacío?** En el juego, pulsa **Guardar el informe completo**, abre `uni_report.lua` con el Bloc de notas y pega su texto en la primera casilla.

**En consola, o si el juego no se abre:** [abre el formulario](https://github.com/fibo3090-code/uni-tf3/issues/new?template=es.yml) directamente. Añade una foto de la tarjeta del informe o escribe «ninguno» en la primera casilla.

**Esta página es pública.** Todo el mundo puede leer lo que envías.

### Qué contiene el informe

La versión del juego, el idioma, los mods de Uni y su versión, otros mods detectados, el número de líneas y vehículos, el tiempo jugado, los ajustes cambiados y los errores que Uni ha detectado. El juego te lo muestra todo antes de copiarlo. No contiene nombre, empresa ni partida guardada.

---

¿El problema también ocurre sin ningún mod? Entonces viene del juego: [ayuda de Urban Games](https://www.transportfever3.com/support/).
