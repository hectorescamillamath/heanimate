<p align="center"><img src="imagenes/logo.png" width="110" alt="Logo de HE Animate"></p>

<h1 align="center">Tutorial: crear personajes para animarlos con tu cuerpo</h1>

<p align="center">Con <b>HE Animate 0.2</b> armas el personaje y con <b>HE Character</b> lo mueves frente a la cámara.</p>

---

Este tutorial tiene dos caminos:

- **Parte A. Un personaje dibujado por piezas**, como el Profe Ranger: casco con el símbolo π, sin cara, con expresiones hechas con el símbolo. Se arma en **HE Animate**.
- **Parte B. Un personaje dibujado a mano en una plantilla**, pensado para niños: se dibuja en papel, se toma una foto y **HE Character** lo arma solo.

Los dos terminan igual: el personaje aparece en **HE Character**, en la pestaña *1 · Personaje*, listo para moverse en vivo o desde un video.

> **Privacidad.** Todo ocurre en tu computador. Los dibujos, las fotos de la plantilla y la imagen de la cámara no se suben a internet. Lo único que se descarga, una sola vez, son los modelos de reconocimiento de movimiento de HE Character.

## Contenido

- [Antes de empezar](#antes-de-empezar)
- [Parte A. Personaje por piezas (Profe Ranger)](#parte-a-personaje-por-piezas-profe-ranger)
  - [A1. Planear las piezas](#a1-planear-las-piezas)
  - [A2. Dibujar las piezas](#a2-dibujar-las-piezas)
  - [A3. Dibujar las expresiones del símbolo](#a3-dibujar-las-expresiones-del-símbolo)
  - [A4. Armar el personaje en HE Animate](#a4-armar-el-personaje-en-he-animate)
  - [A5. Agregar las expresiones](#a5-agregar-las-expresiones)
  - [A6. Guardarlo en la biblioteca](#a6-guardarlo-en-la-biblioteca)
  - [A7. Configurarlo en HE Character](#a7-configurarlo-en-he-character)
- [Parte B. Personajes de los niños con la plantilla](#parte-b-personajes-de-los-niños-con-la-plantilla)
- [Problemas frecuentes](#problemas-frecuentes)

## Antes de empezar

- Instala **HE Animate 0.2** y **HE Character** en la **misma carpeta**, una junto a la otra (por ejemplo `C:\APPS CLAUDE\EditorAnimacion` y `C:\APPS CLAUDE\HECharacter`). Así HE Character ve los personajes de la biblioteca de HE Animate sin copiar nada.
- Para dibujar por capas sirve cualquier programa gratuito que guarde PNG con transparencia, por ejemplo **Krita** o **GIMP**. También puedes dibujar en papel y usar el despiece de HE Animate (ver [A2](#a2-dibujar-las-piezas)).

---

## Parte A. Personaje por piezas (Profe Ranger)

### A1. Planear las piezas

HE Character mueve el personaje como un presentador de noticias: de la cintura hacia arriba, con movimientos contenidos. Por eso basta con **nueve piezas**:

![Plan de piezas del personaje](imagenes/tutorial/01_plan_piezas.png)

| Pieza | Qué es | Dónde gira (pivote) |
|---|---|---|
| **Torso** | El cuerpo con el saco y la corbata. Es la raíz: de él cuelga todo. | Abajo, al centro |
| **Casco** | La cabeza. | El cuello |
| **Símbolo pi** | La pieza de las expresiones. Va encima del visor. | Su centro |
| **Brazo izquierdo** y **Brazo derecho** | Del hombro al codo. | El hombro |
| **Antebrazo izquierdo** y **Antebrazo derecho** | Del codo a la muñeca. | El codo |
| **Mano izquierda** y **Mano derecha** | | La muñeca |

Tres consejos que hacen que el movimiento se vea bien:

1. **Dibuja los brazos relajados, colgando a los lados.** Esa es la pose de reposo; HE Character la usa como punto de partida.
2. **Deja un poco de material de más en cada articulación** (la parte de arriba del brazo, la base del cuello, el codo redondeado). Así, al girar, no aparecen huecos.
3. **Izquierdo y derecho** se refieren al lado de la pantalla en que se ven. HE Character reconoce cada brazo por su posición, así que no importa si te equivocas en el nombre.

### A2. Dibujar las piezas

Tienes dos formas de hacerlo. Elige la que te resulte más cómoda.

**Forma 1 · Por capas (recomendada).** En Krita o GIMP:

1. Crea un lienzo, por ejemplo de 1000 × 1100 px, con fondo transparente.
2. Dibuja **cada pieza en su propia capa** y ponle a la capa el nombre de la pieza: *Torso*, *Casco*, *Símbolo pi*, *Brazo izquierdo*…
3. Dibuja el personaje completo, con cada pieza en su lugar, como si fuera una sola ilustración.
4. Exporta **cada capa como un PNG del tamaño completo del lienzo**. En Krita lo hace el complemento *Export Layers*; si el programa ofrece recortar cada capa a su contenido, deja esa opción **desmarcada**. El nombre del archivo es el nombre de la pieza: `Brazo derecho.png`.

Que todos los PNG tengan el mismo tamaño es lo que le permite a HE Animate 0.2 poner cada pieza en su lugar.

**Forma 2 · Una sola ilustración.** Dibuja el personaje completo en una sola imagen y sepáralo en piezas con **Personajes → ✂ Personaje desde una ilustración (despiece)** de HE Animate. El [capítulo 4 del manual](https://github.com/hectorescamillamath/heanimate#4-crear-un-personaje-el-despiece) explica el despiece paso a paso. En ese caso, salta a [A3](#a3-dibujar-las-expresiones-del-símbolo) y luego continúa en el paso 3 de [A4](#a4-armar-el-personaje-en-he-animate).

### A3. Dibujar las expresiones del símbolo

El Profe Ranger no tiene cara: **sus emociones son deformaciones leves del símbolo π**, acompañadas por el movimiento del cuerpo. Dibuja una imagen por expresión, cada una en un PNG con fondo transparente:

![Variantes del símbolo π](imagenes/tutorial/02_expresiones_pi.png)

*De izquierda a derecha: base, feliz, sorpresa, pensando, enojado y triste.*

| Archivo | Idea para la forma del símbolo |
|---|---|
| `feliz.png` | La barra de arriba se curva hacia arriba en los extremos, como una sonrisa. |
| `sorpresa.png` | El símbolo se estira hacia arriba y las patas se separan un poco. |
| `pensando.png` | La barra se inclina hacia un lado. |
| `enojado.png` | La barra baja hacia el centro, como un ceño fruncido. |
| `triste.png` | La barra cae en los extremos y el símbolo se encoge un poco. |

Puedes cambiar estas formas por las tuyas. Lo importante es **el nombre del archivo**: HE Character usa esos nombres para proponer qué gesto de tu cara activa cada expresión (sonreír → *feliz*, cara de sorpresa → *sorpresa*, fruncir el ceño → *enojado*, bajar las comisuras → *triste*, mirar hacia arriba → *pensando*). Después puedes cambiar esas parejas.

Si quieres, haz lo mismo con las manos: `cerrada.png` (puño), `señalar.png` y `pulgar.png`. HE Character cambia la mano cuando haces ese gesto frente a la cámara.

### A4. Armar el personaje en HE Animate

1. **Personajes → 🧩 Personaje desde piezas PNG…** y selecciona **todos** los PNG de las piezas a la vez (no los de las expresiones). Escribe el nombre: *Profe Ranger*.
2. Como todos tienen el mismo tamaño, cada pieza queda en su lugar. El programa pasa al modo **🦴 Armar**.

   ![Las capas quedan en su lugar](imagenes/tutorial/03_capas_en_su_lugar.png)

3. **Arma la jerarquía** en el árbol de la derecha. Al principio todas las piezas cuelgan del torso; arrastra cada una sobre la pieza de la que debe colgar:
   - *Símbolo pi* sobre *Casco*.
   - *Mano izquierda* sobre *Antebrazo izquierdo*, y *Antebrazo izquierdo* sobre *Brazo izquierdo*.
   - Lo mismo con el lado derecho.
   - *Casco* y los dos *Brazos* se quedan colgando del *Torso*.
4. **Ubica los pivotes** con **◎ Pivote (P)**: arrastra el punto de giro de cada pieza a su articulación, según la tabla de [A1](#a1-planear-las-piezas). La pieza no se mueve al cambiar su pivote.
5. **Revisa el orden de dibujo.** HE Animate pone delante las piezas pequeñas (el símbolo sobre el casco, la mano sobre el antebrazo). Si algo queda tapado, usa *Traer adelante* o *Enviar atrás* en la pestaña *Pieza*.
6. **Prueba los giros** con ⟳ Rotar: el brazo debe girar en el hombro, el antebrazo en el codo y el casco en el cuello. Luego deshaz la prueba (Ctrl+Z) para dejar la pose de reposo.

### A5. Agregar las expresiones

1. Selecciona la pieza **Símbolo pi**.
2. En la pestaña *Pieza*, pulsa **➕ Agregar imagen…** y selecciona a la vez `feliz.png`, `sorpresa.png`, `pensando.png`, `enojado.png` y `triste.png`. Cada imagen toma el nombre de su archivo.
3. Si alguna expresión tiene otro tamaño que el símbolo base (por ejemplo, la sorpresa es más alta), el programa pregunta qué hacer. Elige **Tamaño real, centrada**: la expresión conserva su tamaño y el símbolo no se mueve de lugar.

   ![Elegir el tamaño real](imagenes/tutorial/04_tamano_real.png)

4. Para comprobarlas, elige cada una en **Imagen (expresión)**. Vuelve a dejar *base* al terminar.

Si dibujaste manos alternativas, repite estos pasos con cada mano.

### A6. Guardarlo en la biblioteca

Con el personaje seleccionado, elige **Personajes → Guardar personaje en mi biblioteca**. Queda guardado como `Profe Ranger.hepersonaje` dentro de la carpeta `biblioteca` de HE Animate. Guarda también el proyecto (Ctrl+S) por si quieres retocarlo después.

### A7. Configurarlo en HE Character

1. Abre **HE Character**. En la pestaña **1 · Personaje** aparece *Profe Ranger*, con la etiqueta *Biblioteca de HE Animate*. Si no aparece, pulsa **Actualizar la lista**.
2. Selecciónalo. El programa adivina qué pieza cumple cada papel. Revisa el grupo **Partes del personaje**: *Tronco* = Torso, *Cabeza o casco* = Casco, *Expresión* = Símbolo pi, y los tres tramos de cada brazo.

   ![El personaje en HE Character](imagenes/tutorial/05_hecharacter_personaje.png)

3. En **Expresiones** está la tabla *gesto de tu cara → variante del símbolo*. Puedes:
   - Cambiar la variante de cada gesto, o elegir *(ninguna)*.
   - **Agregar** otros gestos: subir las cejas, guiñar un ojo, girar la cabeza, mirar hacia abajo, hablar…
   - Ajustar la **Sensibilidad**: si la expresión salta sola, bájala; si cuesta activarla, súbela.
4. En **Manos**, asigna las manos alternativas a los gestos de tus manos, si las dibujaste.
5. Prueba con *Probar: Saludando* y con el selector *Expresión* debajo de la vista.
6. Pasa a **2 · En vivo con la cámara**, pulsa *Encender la cámara* y quédate quieto un momento en tu pose natural: el programa toma esa pose como punto de partida. Las teclas **1 a 9** ponen una expresión a mano y **0** vuelve a la automática.

Los cambios se guardan solos. El manual de HE Character explica el modo en vivo, la cámara virtual para OBS, Meet o Zoom, y el modo *Desde un video*.

---

## Parte B. Personajes de los niños con la plantilla

Esta parte no necesita HE Animate ni un programa de dibujo: solo papel, colores y la cámara del celular.

**1. Descarga la plantilla.** En HE Character, pestaña *1 · Personaje*, pulsa **Descargar la plantilla para dibujar…**. Guarda el PDF (para imprimir) y el PNG (para dibujar en una tableta).

![La plantilla](imagenes/tutorial/06_plantilla.png)

**2. Imprímela en horizontal**, en hoja carta o A4.

**3. Dibuja y colorea** cada parte dentro de su recuadro:

- **Cabeza, cuerpo, brazos, antebrazos y manos.** Los brazos y las manos van **colgando hacia abajo**.
- Pasa por encima de los **puntos grises**: marcan el cuello, los hombros, los codos y las muñecas, que es donde gira cada parte.
- **Caras:** abajo hay seis recuadros: normal, feliz, sorpresa, hablando, enojado y triste. Si se dibujan caras ahí, la cabeza va **sin ojos ni boca**, porque la cara se pone encima. Si un recuadro queda vacío, esa expresión simplemente no se usa.
- Colores fuertes y bordes repasados con marcador. **Lo blanco se vuelve transparente**, así que conviene rellenar bien las partes.
- No te salgas de los recuadros y **no tapes el marco negro**: el programa lo usa para enderezar la foto.

**4. Toma una foto** de la hoja completa, de frente y con buena luz, o escanéala. Si dibujaron en la tableta sobre el PNG, usa ese archivo directamente.

![Plantilla dibujada y fotografiada](imagenes/tutorial/07_plantilla_dibujada.jpg)

**5. Crea el personaje.** Pasa la foto al computador y, en HE Character, pulsa **Crear desde una plantilla dibujada…**. El programa endereza la hoja, recorta cada parte y arma el personaje. Antes de guardar muestra cómo queda quieto y saludando, y avisa si falta alguna parte.

![Vista previa del personaje armado](imagenes/tutorial/08_crear_desde_plantilla.png)

Escribe su nombre y pulsa **Guardar personaje**.

**6. A jugar.** El personaje aparece en la lista, con las caras ya asociadas a los gestos (sonreír → feliz, sorpresa, ceño fruncido → enojado, comisuras abajo → triste, hablar → hablando). Cada niño puede probarlo en **2 · En vivo con la cámara**.

![El personaje de la plantilla, listo](imagenes/tutorial/09_personaje_listo.png)

> **Retoques.** Cuando HE Animate está instalado al lado, el personaje se guarda en su biblioteca. Para mejorar algo, ábrelo en HE Animate con **Personajes → 📚 Insertar desde mi biblioteca…**, retócalo y guárdalo de nuevo con **Guardar personaje en mi biblioteca**, con el mismo nombre.

---

## Problemas frecuentes

| Problema | Qué hacer |
|---|---|
| Al importar las piezas PNG quedaron en fila, no en su lugar | Los PNG no tienen todos el mismo tamaño. Expórtalos de nuevo al tamaño del lienzo, sin recortar cada capa. |
| Un brazo gira desde un punto raro | Su pivote está mal ubicado o cuelga de la pieza equivocada. Revisa A4, pasos 3 y 4. |
| El símbolo queda detrás del casco | Selecciona *Símbolo pi* y pulsa *Traer adelante*. |
| La sorpresa (o otra expresión) salta de lugar | Al agregarla elegiste *Ajustar a la pieza*. Quítala con *Quitar* y vuelve a agregarla con *Tamaño real, centrada*. |
| El personaje no aparece en HE Character | Guárdalo en la biblioteca de HE Animate y revisa que las dos carpetas estén una junto a la otra. Luego pulsa *Actualizar la lista*. |
| La plantilla dice que no encuentra el marco | Toma la foto de nuevo con la hoja completa a la vista, de frente y sin sombras sobre el marco negro. |
| Una parte de la plantilla salió con manchas | Los bordes grises del papel o las sombras se toman como dibujo. Fotografía con más luz o escanea la hoja. |
| Una expresión se activa sola | Baja su *Sensibilidad* en la tabla de expresiones. |
