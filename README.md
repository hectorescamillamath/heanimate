<p align="center"><img src="imagenes/logo.png" width="150" alt="Logo de HE Animate"></p>

<h1 align="center">HE Animate — Manual de uso</h1>

<p align="center">Animación de personajes por piezas para Windows · versión 0.2</p>

<p align="center"><img src="imagenes/demo.gif" alt="Animación de ejemplo hecha con HE Animate"></p>

---

<p align="center"><a href="https://github.com/hectorescamillamath/heanimate/raw/main/descargas/HE-Animate-0.2.zip"><b>⬇ Descargar HE Animate 0.2 para Windows (.zip)</b></a></p>

<p align="center">Gratis · Windows 10 u 11 · requiere Python 3.10 o superior · ver <a href="#1-instalación">instalación</a></p>

<p align="center">¿Primera vez creando un personaje? Sigue el <a href="https://github.com/hectorescamillamath/heanimate/blob/main/TUTORIAL-PERSONAJES.md"><b>tutorial paso a paso</b></a> (sirve también para animarlo con tu cuerpo en HE Character).</p>

---

HE Animate convierte ilustraciones en **marionetas digitales**: separas el personaje en piezas (cabeza, brazos, manos…), defines dónde gira cada una y lo animas con **fotogramas clave**, **poses** y **movimientos automáticos**. También anima objetos, textos y la **cámara**, y reacciona a tu **voz**, ideal para personajes sin boca. Exporta a **MP4**, a **video con fondo verde** para el croma de HE Video, a **video con transparencia** (MOV o WEBM), a **secuencia PNG** y a **GIF**.

![Interfaz de HE Animate](imagenes/interfaz.png)

## Contenido

1. [Instalación](#1-instalación)
2. [Ideas clave](#2-ideas-clave)
3. [La pantalla de trabajo](#3-la-pantalla-de-trabajo)
4. [Crear un personaje: el despiece](#4-crear-un-personaje-el-despiece)
5. [Armar el personaje (modo Armar)](#5-armar-el-personaje-modo-armar)
6. [Animar (modo Animar)](#6-animar-modo-animar)
7. [La línea de tiempo](#7-la-línea-de-tiempo)
8. [Expresiones e imágenes intercambiables](#8-expresiones-e-imágenes-intercambiables)
9. [Poses](#9-poses)
10. [Movimiento automático y reacción a la voz](#10-movimiento-automático-y-reacción-a-la-voz)
11. [Objetos, textos, fondo y cámara](#11-objetos-textos-fondo-y-cámara)
12. [Audio](#12-audio)
13. [Biblioteca de personajes](#13-biblioteca-de-personajes)
14. [Exportar](#14-exportar)
15. [Atajos de teclado](#15-atajos-de-teclado)
16. [Solución de problemas](#16-solución-de-problemas)
17. [Historial de versiones](#17-historial-de-versiones)

---

## 1. Instalación

Estos pasos sirven para cualquier persona que quiera instalar HE Animate en su propio computador.

**Requisitos**
- Windows 10 u 11.
- **Python 3.10 o superior**: descárgalo de <https://www.python.org/downloads/> y, en el instalador, marca la casilla **«Add python.exe to PATH»**.
- **FFmpeg**, para exportar video (lo instala `instalar.bat` si falta; también sirve si ya existe en `C:\ffmpeg`).
- Conexión a internet durante la instalación.

**Pasos**
1. **Descarga** el archivo [HE-Animate-0.2.zip](https://github.com/hectorescamillamath/heanimate/raw/main/descargas/HE-Animate-0.2.zip).
2. **Desbloquéalo** antes de descomprimirlo: clic derecho sobre el archivo → *Propiedades* → marca **«Desbloquear»** → *Aceptar*. Así Windows no bloqueará los archivos del programa.
3. **Descomprímelo** en una carpeta fija, por ejemplo `C:\Programas` o `Documentos` (no lo dejes dentro del .zip). Queda la carpeta **`EditorAnimacion`**.
4. Entra en esa carpeta y haz doble clic en **`instalar.bat`**. Este archivo instala las librerías que necesita el programa, revisa FFmpeg y crea el acceso directo **HE Animate** en el escritorio y en el menú Inicio. Si Windows muestra «Windows protegió su PC», pulsa *Más información* → *Ejecutar de todas formas*.
5. Abre el programa desde el ícono del escritorio.

**Modelo de IA para quitar fondos** (dentro del despiece): se descarga solo la primera vez (≈ 179 MB). Si **HE Imagen** está instalado en la misma carpeta que HE Animate (las dos carpetas una junto a la otra), se reutiliza su modelo y no se descarga de nuevo.

**Actualizar a una versión nueva:** descarga el .zip nuevo y descomprímelo **encima** de la carpeta anterior, reemplazando los archivos. Tus proyectos no se pierden, porque están guardados donde tú los dejaste. Luego vuelve a ejecutar `instalar.bat`.

> Si en algún momento borras el acceso directo, vuelve a crearlo con `crear_acceso_directo.bat`. Si el programa no abre, ejecuta `iniciar.bat` para ver el mensaje de error.

## 2. Ideas clave

| Concepto | Qué significa |
|---|---|
| **Pieza** | Una parte del personaje con su propia imagen: cabeza, brazo, mano, visor… |
| **Pivote** | El punto alrededor del cual gira una pieza: hombro, codo, cuello. |
| **Jerarquía** | Las piezas cuelgan unas de otras: si mueves el brazo, el antebrazo y la mano lo siguen. |
| **Personaje** | El conjunto de piezas. También puede ser un objeto (una sola pieza) o un texto. |
| **Clave** (◆) | Guarda cómo está una pieza en un instante. Entre dos claves, el programa crea el movimiento. |
| **Modo Armar** 🦴 | Para construir el personaje: pivotes, jerarquía y pose base. No crea claves. |
| **Modo Animar** ● | Para animar: cada cambio crea o actualiza una clave en el instante del cabezal. |

## 3. La pantalla de trabajo

| Zona | Para qué sirve |
|---|---|
| **Barra superior** | Archivo, deshacer y rehacer, los botones **🦴 Armar** y **● Animar**, **🧅 Papel cebolla**, **🎥 Ver por la cámara** y *Ajustar vista*. |
| **Herramientas** (izquierda) | ⟳ Rotar · ✥ Mover · ⤢ Escalar · ◎ Pivote · 🦾 Cadena (IK) · 🧍 Personaje · 🎥 Cámara · ✋ Mano. |
| **Lienzo** (centro) | La escena. Lo que queda fuera del cuadro se ve oscurecido. **Rueda del ratón** = zoom; **botón central** = desplazar. |
| **Controles de reproducción** | Ir al inicio, clave anterior, cuadro anterior, reproducir, cuadro siguiente, clave siguiente, ir al final, *Repetir*, **◆ Clave**, **◇ Quitar clave** y **◆◆ Clave de todo**. |
| **Línea de tiempo** (abajo) | Las claves de la cámara, de cada personaje y de cada pieza, y las pistas de audio. |
| **Escena** (derecha arriba) | Árbol de personajes y piezas. Aquí se arma la jerarquía arrastrando. |
| **Pestañas** (derecha abajo) | **Pieza**, **Personaje**, **Automático**, **Poses** y **Escena**. |

## 4. Crear un personaje: el despiece

![Despiece de un personaje](imagenes/despiece.png)

**Personajes → ✂ Personaje desde una ilustración** (Ctrl+D). También puedes arrastrar una imagen a la ventana y elegir *Despiezar como personaje*.

1. **Abre la ilustración.** Si tiene fondo, pulsa **✨ Quitar fondo (IA)**.
2. **Selecciona una parte** con alguna de estas herramientas:
   - ⬠ **Lazo poligonal (P):** clic en cada esquina; doble clic o Enter para cerrar. Clic derecho borra el último punto.
   - ➰ **Lazo libre (L):** arrastra rodeando la parte.
   - ▭ **Rectángulo (R).**
   - 🪄 **Varita (W):** clic sobre un color para seleccionar la zona parecida y conectada. La *Tolerancia* define qué tan parecido debe ser el color.
   - 🖌+ / 🖌− **(B / E):** pinta para sumar o quitar zonas de la selección.

   Con **Shift** sumas a la selección actual; con **Alt** restas de ella.
3. **✂ Crear pieza con la selección** (Enter) y ponle un nombre: *Mano derecha*, *Antebrazo derecho*…
   - **Borde de solape:** la pieza toma unos píxeles de más alrededor de la articulación, para que no se vea un hueco al girarla. Con 6–12 px suele bastar.
   - **Quitar la parte de la imagen base** y **Rellenar el hueco que deja:** el cuerpo que queda debajo se completa con los colores vecinos, para que al mover el brazo no aparezca un agujero.
4. Repite la selección para cada parte. **Orden recomendado:** primero lo que va delante (manos → antebrazos → brazos → cabeza o casco → piernas) y al final **Crear pieza con lo que queda** (el torso).
5. **✔ Crear personaje.** La pieza más grande queda como raíz (normalmente el torso). Las demás cuelgan de ella, con un pivote automático en el punto donde tocan al torso.

*Guardar PNG…* exporta las piezas por separado, por si quieres retocarlas en **HE Imagen**.

¿Ya tienes las piezas en archivos separados? Usa **Personajes → 🧩 Personaje desde piezas PNG…** y selecciónalas todas a la vez.

- Si todos los PNG tienen **el mismo tamaño** (por ejemplo, capas exportadas de un mismo lienzo en Krita, GIMP o Photopea), cada pieza **queda en su lugar** y recibe un pivote automático, como en el despiece. Solo falta ajustar la jerarquía y los pivotes en el modo Armar.
- Si tienen tamaños distintos, quedan en fila para que las ubiques con ✥ Mover.

El nombre de cada archivo es el nombre de la pieza: `Brazo derecho.png` crea la pieza *Brazo derecho*. El [tutorial de personajes](https://github.com/hectorescamillamath/heanimate/blob/main/TUTORIAL-PERSONAJES.md) explica este camino completo.

## 5. Armar el personaje (modo Armar)

Al crear un personaje, el programa pasa solo al modo **🦴 Armar** (también puedes cambiar de modo con **Tab**).

1. **Jerarquía:** en el árbol de *Escena*, arrastra cada pieza sobre la pieza de la que debe colgar: la mano sobre el antebrazo, el antebrazo sobre el brazo, el brazo sobre el torso. También se puede hacer en la pestaña *Pieza → Cuelga de*.
2. **Pivotes:** con **◎ Pivote (P)**, arrastra el punto de giro de cada pieza hasta su articulación (hombro, codo, muñeca, cuello). La pieza no se mueve de lugar al cambiar el pivote.
3. **Orden de dibujo:** *Traer adelante* y *Enviar atrás* (pestaña *Pieza* o botones ⬆ ⬇) deciden qué pieza tapa a cuál.
4. **Pose base:** la postura «de reposo». Ajústala con ⟳ Rotar, ✥ Mover y ⤢ Escalar.
5. Prueba los giros. Cuando todo quede bien, pasa al modo **● Animar**.

> En el modo Armar no se ven las claves ni los movimientos automáticos: se ve el personaje en su pose base.

## 6. Animar (modo Animar)

1. Ubica el **cabezal** (la línea roja) en el instante que quieras: clic en la regla de la línea de tiempo, o las teclas ← → para avanzar cuadro por cuadro.
2. Mueve las piezas con las herramientas:
   - **⟳ Rotar (R):** clic sobre la pieza y arrastra para girarla sobre su pivote. Con **Shift**, el giro avanza de 15° en 15°.
   - **✥ Mover (M)** y **⤢ Escalar (E).**
   - **🦾 Cadena (I):** arrastra una mano o un pie y el brazo o la pierna se acomodan solos (cinemática inversa).
   - **🧍 Personaje (A):** mueve el personaje completo; la rueda del ratón cambia su tamaño.
3. Cada cambio crea o actualiza una **clave ◆** en ese instante. La primera vez también se crea una clave en el segundo 0 con la pose base, para que el movimiento tenga un punto de partida.
4. Avanza el cabezal, cambia la pose y el programa crea el movimiento intermedio.
5. **Espacio** reproduce. Activa **🧅 Papel cebolla** para ver en transparencia la pose un poco antes (rojo) y un poco después (azul).

También puedes escribir valores exactos en la pestaña **Pieza** (posición, giro, tamaño, opacidad, visible) o **Personaje**, y usar *⇋ Voltear* para que mire al otro lado.

## 7. La línea de tiempo

- Cada rombo **◆** es una clave. Su color indica el tipo de movimiento hacia la clave siguiente: 🟡 suave · 🟢 lineal · 🟠 acelerar · 🔵 frenar · 🩷 rebote · 🟣 elástico · ⚪ constante (salto).
- **Arrastrar un rombo** lo mueve en el tiempo. **Shift + clic** agrega claves a la selección. **Arrastrar en un espacio vacío** selecciona varias claves con un recuadro.
- **Clic derecho sobre una clave:** cambiar el tipo de movimiento, copiar, pegar o eliminar.
- **Ctrl+C / Ctrl+V:** copia las claves y las pega en el cabezal, conservando la distancia entre ellas. Sirve para repetir un gesto.
- **Supr:** elimina las claves seleccionadas.
- **◆◀ / ▶◆** (Shift+← / Shift+→) saltan a la clave anterior o siguiente.
- El triángulo junto a cada personaje pliega o despliega sus piezas. **⟳** indica que la pieza tiene un movimiento automático.
- **Ctrl + rueda** cambia el zoom de la línea de tiempo.

## 8. Expresiones e imágenes intercambiables

Una pieza puede tener **varias imágenes**: el visor con distintas expresiones, la mano abierta o cerrada, los ojos abiertos o cerrados.

1. Selecciona la pieza y pulsa **➕ Agregar imagen…** en la pestaña *Pieza*. Puedes elegir varias imágenes a la vez; cada una toma el nombre de su archivo (`feliz.png` → *feliz*). Si alguna tiene otro tamaño que la pieza, el programa pregunta:
   - **Tamaño real, centrada:** la imagen conserva su tamaño y la pieza no se mueve de lugar. Útil para expresiones que crecen, como un símbolo más alto en la sorpresa.
   - **Ajustar a la pieza:** la imagen se encoge para caber en la pieza.
2. En el modo Animar, elige la imagen en **Imagen (expresión)**: el cambio queda como una clave y ocurre de golpe en ese instante.

El robot de ejemplo trae un visor con cuatro expresiones: *base*, *feliz*, *sorpresa* y *pensando*.

## 9. Poses

Pestaña **Poses**: guarda posturas completas del personaje (saludar, señalar, pensar, celebrar).

- **Guardar la pose actual…** guarda la posición de todas sus piezas.
- **Aplicar en el cabezal** (o doble clic sobre la pose) crea las claves de todas las piezas en ese instante.

Así se arma una animación muy rápido: pose A en el segundo 0, pose B en el segundo 1, pose A en el segundo 2…

## 10. Movimiento automático y reacción a la voz

Pestaña **Automático**: movimientos que se repiten solos y se suman a las claves. Se pueden aplicar a una pieza o al personaje completo.

| Movimiento | Efecto |
|---|---|
| **Respirar** | Crece y se encoge suavemente. |
| **Flotar** | Sube y baja. |
| **Balanceo** | Se mece de lado a lado. |
| **Pulso de brillo** | Se ilumina y se apaga, como una luz. |
| **Aparecer y desaparecer** | Su opacidad sube y baja. |
| **Temblor** | Vibra (nervios, frío, impacto). |
| **Voz: asentir** | Gira según la intensidad de la voz. |
| **Voz: rebotar** | Salta al ritmo de la voz. |
| **Voz: crecer** | Se agranda al hablar. |
| **Voz: brillar** | Se ilumina al hablar. |

Cada movimiento tiene **intensidad**, **ciclo** (cuánto dura una repetición) y **desfase** (para que dos piezas no se muevan al mismo tiempo).

![Voz: brillar — sin voz y con voz](imagenes/brillo_voz.png)

**Para personajes sin boca** (por ejemplo, con casco): agrega tu narración (sección 12). Luego pon *Voz: asentir* en el casco y *Voz: brillar* en el visor. Mientras hablas, el casco asiente y el visor se ilumina al ritmo de tu voz.

## 11. Objetos, textos, fondo y cámara

- **Objetos:** *Personajes → 🖼 Objeto (imagen)…* (pizarra, flechas, números, figuras). Se animan igual que un personaje.
- **Textos:** *Personajes → 🔤 Texto*. En la pestaña *Personaje* cambias el contenido, el tamaño, el color y el contorno.
- **Fondo:** pestaña **Escena**: color de fondo o imagen de fondo. También puedes arrastrar una imagen a la ventana y elegir *Usar como fondo*.
- **Tamaño del video:** pestaña *Escena* (16:9, 9:16 vertical, 1:1, 1280×720, 4:3), con la fluidez (de 12 a 60 cuadros/s) y la duración.
- **Cámara 🎥 (C):** arrastra para encuadrar y usa la rueda para acercar o alejar. En el modo Animar se crean claves de cámara: paneos y acercamientos. El recuadro amarillo punteado muestra lo que ve la cámara. **🎥 Ver por la cámara** muestra el resultado final. *Restablecer cámara* borra sus claves.

## 12. Audio

Pestaña **Escena → 🎙 Agregar audio en el cabezal…** (MP3, WAV, M4A, OGG, FLAC…).

- El programa pregunta si es **voz**: si respondes que sí, mueve los movimientos de *Voz*. Si no (música o efectos), solo suena.
- El audio aparece en la línea de tiempo con su forma de onda. **Arrástralo** para moverlo.
- **Clic derecho sobre el audio:** marcar o desmarcar como voz, volumen, mover al cabezal o quitar.
- Si el audio dura más que la animación, el programa ofrece alargarla.

> El proyecto guarda la **ruta** del audio, no lo copia. Si mueves el archivo, vuelve a agregarlo.

## 13. Biblioteca de personajes

- **📚 Guardar en mi biblioteca** (pestaña *Personaje* o clic derecho sobre el personaje): guarda el personaje con sus piezas, imágenes, poses y movimientos automáticos.
- **Personajes → 📚 Insertar desde mi biblioteca…** (Ctrl+B): lo trae a cualquier proyecto, sin claves, listo para animar.
- **Exportar personaje (.hepersonaje)** lo guarda en otra carpeta, para compartirlo o hacer copia de seguridad. También puedes arrastrar un `.hepersonaje` a la ventana.
- Los proyectos completos se guardan como **`.heanim`** (Ctrl+S): incluyen personajes, claves, cámara, fondo y la referencia al audio.

## 14. Exportar

**Archivo → Exportar** (Ctrl+E):

| Formato | Uso |
|---|---|
| **Video MP4** | Con el fondo de la escena y el audio. Para publicar directamente. |
| **MP4 con fondo verde** | Para poner el personaje sobre tus clases con el **croma de HE Video**. |
| **MOV con transparencia** (ProRes 4444) | Máxima calidad con fondo transparente, para editores profesionales. |
| **WEBM con transparencia** (VP9) | Fondo transparente en un archivo liviano; sirve también para páginas web. |
| **Secuencia PNG** | Una imagen por cuadro con transparencia, por ejemplo para **Manim**. |
| **GIF animado** | Para presentaciones y mensajes (hasta 15 cuadros por segundo). |

![Video con transparencia y video con fondo verde](imagenes/transparencia.png)

También puedes elegir el **tamaño** (el del proyecto, la mitad o el doble), el **tramo** (desde y hasta), si se **incluye el fondo** y si se **incluye el audio**.

## 15. Atajos de teclado

| Tecla | Acción |
|---|---|
| Espacio | Reproducir / pausar |
| ← / → | Cuadro anterior / siguiente |
| Shift+← / Shift+→ | Clave anterior / siguiente |
| Inicio / Fin | Ir al inicio / al final |
| Tab | Cambiar entre modo Armar y Animar |
| K / Shift+K | Clave de la selección / de todo el personaje |
| Shift+Supr | Quitar la clave de la selección en el cabezal |
| Supr | Eliminar las claves seleccionadas (o la pieza o el personaje) |
| Ctrl+C / Ctrl+V | Copiar claves / pegarlas en el cabezal |
| Ctrl+Z / Ctrl+Y | Deshacer / rehacer |
| R M E P I A C H | Rotar, mover, escalar, pivote, cadena IK, personaje, cámara, mano |
| Shift al rotar | Giro de 15° en 15° |
| Ctrl+D | Despiece de una ilustración |
| Ctrl+B | Insertar desde la biblioteca |
| Ctrl+N / Ctrl+O / Ctrl+S | Nuevo / abrir / guardar proyecto |
| Ctrl+E | Exportar |
| F1 | Abrir este manual |

**En el despiece:** P, L, R, W, B, E, H (herramientas) · Enter (cerrar el polígono o crear la pieza) · Esc (deseleccionar) · Ctrl+Z.

## 16. Solución de problemas

| Problema | Solución |
|---|---|
| Al girar una pieza aparece un hueco en la articulación | Vuelve a recortarla con más *Borde de solape*, o activa *Rellenar el hueco que deja*. |
| La pieza gira alrededor del punto equivocado | En el modo Armar, mueve su pivote con ◎ (P). |
| Al mover el brazo, la mano se queda quieta | La mano no cuelga del antebrazo: arrástrala sobre él en el árbol de *Escena*. |
| Una pieza tapa a otra que debería ir delante | Usa *Traer adelante* o *Enviar atrás*. |
| Mis cambios no crean claves | Estás en el modo Armar: pasa a ● Animar (Tab). |
| Los movimientos de voz no hacen nada | Agrega el audio y marca que es voz (clic derecho sobre él). |
| No aparecen los formatos de video al exportar | Falta FFmpeg: vuelve a ejecutar `instalar.bat` (lo instala si falta); mientras tanto, usa la secuencia PNG. |

## 17. Historial de versiones

### 0.2 — 15 de diciembre de 2026
- *Personaje desde piezas PNG*: si los archivos tienen el mismo tamaño (capas de un mismo lienzo), cada pieza queda en su lugar con un pivote automático.
- *Agregar imagen*: con imágenes de otro tamaño, ahora se puede conservar su tamaño real, centradas, sin que la pieza se mueva.
- Nuevo [tutorial para crear personajes](https://github.com/hectorescamillamath/heanimate/blob/main/TUTORIAL-PERSONAJES.md).

### 0.1 — 11 de diciembre de 2026
- Paquete descargable para instalarlo en cualquier equipo con Windows.
- Primera versión.
- Despiece de ilustraciones: quitar fondo con IA, lazo poligonal y libre, rectángulo, varita, pincel de selección, borde de solape y relleno de huecos.
- Pivotes automáticos y armado de personajes.
- Jerarquía de piezas con pivotes editables, sin que la pieza salte de lugar.
- Modos Armar y Animar con clave automática; siete tipos de movimiento entre claves.
- Línea de tiempo: arrastrar, copiar, pegar y seleccionar varias claves.
- Herramientas rotar, mover, escalar, pivote, cadena (IK), personaje y cámara; papel cebolla.
- Imágenes intercambiables por pieza (expresiones), poses guardables y movimientos automáticos, incluida la reacción a la voz para personajes sin boca.
- Objetos, textos, fondo, cámara animada y audio con forma de onda.
- Biblioteca de personajes (`.hepersonaje`) y proyectos (`.heanim`).
- Exportación a MP4, MP4 con fondo verde, MOV y WEBM con transparencia, secuencia PNG y GIF.
- Robot de ejemplo incluido.
