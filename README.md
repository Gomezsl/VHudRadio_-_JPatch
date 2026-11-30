# VHud Radio Wheel 2.0.8-beta — variante JPatch (Mixtape)

Rueda de radio estilo GTA V para GTA SA Android 2.10 (AML .so).

**Esta es una variante SEPARADA de la original (v1).** La original (1.9.x) trae su propio reproductor de User Tracks integrado. Esta variante **no** lo trae: la emisora 12 (User Tracks / Mixtape) suena con **JPatch 1.11.0 (RusJJ)**, de forma nativa. **No instales las dos variantes juntas** (las dos se llaman `libVHudRadio64.so`: una pisa a la otra).

**JPatch es OPCIONAL, no obliga a activarlo:** sin JPatch, la rueda funciona igual para las emisoras 1–11; solo la 12 (User Tracks) no tendrá música. Si quieres tu música en la 12, instala JPatch y pon las canciones en una carpeta Mixtape (ver Requisitos).

## Qué cambió en 2.0 (respecto a la original v1)

- **La 12 suena con JPatch Mixtape (nativo).** El reproductor propio se quitó del todo: sin OpenSL propio, sin decodificadores (minimp3/dr_wav/dr_flac/stb_vorbis/BASS), sin escaneo de `GTAVRadioMusic`, sin hilo decodificador.
- **Radio por la tabla del juego, no por listas.** El mod lee la tabla oficial del juego (gVehicleAudioSettings): el Hunter (425) sí tiene radio; las patrullas y las bicis sin radio quedan bloqueadas como las lee el juego. Es instantáneo al entrar en el vehículo.
- **El cambio de emisora se verifica y se reintenta.** Si al cambiar de emisora el audio no cambia, el mod lo reintenta solo una vez por la vía del juego (RetuneRadio).
- **Botón de la rueda siempre disponible.** Si SAUtils no está o no puede crear el botón nativo, el mod dibuja su propio botón flotante para que la rueda siempre se pueda abrir.
- **La detección de radio se recalcula cada cuadro.** Al reanudar una partida guardada en una patrulla, el botón ya no se queda oculto en el siguiente auto normal.
- **Opacidad del engranaje.** El engranaje de ajustes (sale al ocultar el botón flotante) tiene su propio deslizador de opacidad (10–100%) en el panel.

## Lo que ya NO hay en esta variante (lo tenía la original v1)

- El reproductor propio de User Tracks (la música de la 12 la pone JPatch).
- Nombre de la canción en el centro de la rueda y en el botón flotante.
- Botones de siguiente/anterior canción y lista de canciones.
- Volumen propio de User Tracks (`volUT`): manda el slider RADIO del juego.
- Pausa de User Tracks al arrestarte o morir (busted/wasted): manda el juego, como en las demás emisoras.
- La carpeta `GTAVRadioMusic` ya no se escanea para música. Solo sigue valiendo `GTAVRadioMusic/boton/` para el icono propio del botón de la rueda.

## Qué hace (igual que la original)

- Rueda de radio táctil de 13 segmentos (11 emisoras + User Tracks + Radio Off), como en GTA V.
- Botón flotante: 1 toque cambia a la siguiente emisora, 2 toques abren la rueda. La rueda también se abre con doble toque al claxon.
- Panel de personalización: colores, tamaño, opacidad, cámara lenta al abrir la rueda, iconos a color, y los interruptores: mostrar género, ocultar ventana de emisora, fondo de color de los iconos, animación al abrir, blur de fondo gaussiano (con barra), bloquear el juego con la rueda abierta, y modoCambio (forma de llamar a StartRadio: 0 normal, 1 aplazado 3 cuadros, 2 por CAudioEngine).
- Los iconos van INCRUSTADOS en el .so (no hace falta ninguna carpeta): los 28 PNG (14 normales + 14 a color) están dentro del .so y se cargan de memoria al arrancar. La carpeta `VHudRadio/radio/` (y `VHudRadio/radio_color/` para los de color) es opcional: solo sirve para reemplazar un icono por uno propio.
- Aviso de emisora al cambiar (icono + nombre), con su tamaño e interruptores en el panel. Compatible con AdvancedSettings.
- El radar, la vida y el dinero se ocultan mientras la rueda o el panel están abiertos.

## Requisitos

- GTA San Andreas 2.10 de 64 bits (Android).
- AML 1.4.1 o superior.
- **JPatch 1.11.0 o superior** (RusJJ): `libJPatch64.so` en la carpeta de mods de AML. **Opcional:** sin JPatch la rueda funciona para las emisoras 1–11; solo la 12 no suena.
- Las canciones de la 12 van en una carpeta **Mixtape** (`Android/media/com.rockstargames.gtasa/Mixtape`, `Media/Mixtape` o `Music/Mixtape`). Formatos que lee JPatch: MP3, OGG, WAV, FLAC, M4A.
- SAUtils 1.6 o superior (recomendado): sin él, el botón de la rueda es el botón flotante del mod.

## Instalación

1. Copia `libVHudRadio64.so` a la carpeta de mods de AML.
2. **Solo si quieres música en la 12:** copia `libJPatch64.so` (JPatch 1.11.0+) a la carpeta de mods y pon tus canciones en una carpeta `Mixtape` (ver arriba). **No** en `GTAVRadioMusic`: esa carpeta ya no se escanea para música.
3. **No instales esta variante junto con la original v1 (1.9.x):** elige una de las dos.
4. Si tenías SAUserTracks instalado, quita su `libSAUserTrack64.so`.
5. Los ajustes se guardan en `data/configs/VHudRadio.ini` y el registro en `VHudRadioLog.txt` (en la carpeta data del juego).

## Créditos

- Rueda e iconos basados en V-HUD de Armando Gennari (MIT). Licencia original incluida en los paquetes de distribución.
- VHudRadio por Hunter09.
- JPatch y Mixtape por RusJJ.

## Compilación

GitHub Actions compila el proyecto con el NDK (`Android.mk` / `Application.mk`) y publica el artefacto `VHudRadio` con el `.so` para arm64-v8a.
