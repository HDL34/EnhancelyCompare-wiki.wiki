<h1 align="center"><b>EnhancelyCompare - Manual de usuario</b></h1>

**Compare dos imágenes con un control deslizante antes/después, acerque hasta el píxel y comparta el resultado con un simple enlace.**

Aplicación en línea: <https://enhancelycompare.pages.dev>

- Autor: Harald de Luca

EnhancelyCompare es una herramienta web ligera e intuitiva para comparar dos imágenes lado a lado. Permite un análisis visual preciso mediante zoom, ofrece temas claro y oscuro y funciona tanto en PC como en smartphone y tableta. La desarrollé con la ayuda de Google Gemini y luego con Claude Sonnet.

---

## Índice

1. [Primeros pasos en 1 minuto](#1-primeros-pasos-en-1-minuto)
2. [Descubrir la pantalla](#2-descubrir-la-pantalla)
3. [Añadir sus dos imágenes](#3-añadir-sus-dos-imágenes)
4. [Asignar un título (traducido automáticamente)](#4-asignar-un-título-traducido-automáticamente)
5. [Mostrar la comparación](#5-mostrar-la-comparación)
6. [Acercar y desplazarse](#6-acercar-y-desplazarse)
7. [El panel de ajuste de la imagen ANTES](#7-el-panel-de-ajuste-de-la-imagen-antes)
8. [Pantalla completa](#8-pantalla-completa)
9. [Compartir su comparación](#9-compartir-su-comparación)
10. [El historial (barra lateral)](#10-el-historial-barra-lateral)
11. [Guardar y restaurar su historial](#11-guardar-y-restaurar-su-historial)
12. [Idioma y tema](#12-idioma-y-tema)
13. [Preguntas frecuentes y solución de problemas](#13-preguntas-frecuentes-y-solución-de-problemas)
14. [Guía rápida de gestos](#14-guía-rápida-de-gestos)

---

# ✨ **Funcionalidades**

## 1. Primeros pasos en 1 minuto

1. Abra la aplicación en su navegador (PC, smartphone o tableta).

<img src="https://github.com/user-attachments/assets/109175e7-8503-4242-91d7-51d139714634" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/17ae11c4-3b28-49d7-b0c0-09644841b858" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/b45d3502-36ee-4561-acbe-ca4ff2684837" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/2bf45a76-9dec-4fe8-aa4e-3359c3a51886" alt="image" style="max-width: 100%; height: auto;">

2. Haga clic en **Examinar (ANTES)** y elija su primera imagen, luego en **Examinar (DESPUÉS)** para la segunda.
3. Haga clic en **Confirmar subida**.
4. Arrastre el control deslizante blanco en el centro de la imagen para comparar.
5. Haga clic en **Copiar enlace para compartir** para enviar la comparación a alguien.

Eso es todo. El resto de este manual detalla cada función.

> Vídeo: un tutorial muestra cómo obtener enlaces directos desde alojamientos de imágenes: <https://www.youtube.com/watch?v=KWQblJgHV18>

[↑ Volver al índice](#índice)

---

## 2. Descubrir la pantalla

| Zona | Función |
| --- | --- |
| **Encabezado** (arriba) | Nombre de la aplicación (clic = volver al inicio), enlace de donación de PayPal, selector de idioma, cambio de tema claro/oscuro |
| **Barra lateral** (a la izquierda, plegada) | Su historial de comparaciones. Ábrala con la flecha en el centro del borde izquierdo |
| **Panel de creación** (arriba en la página) | Títulos, selección del modo de importación, campos ANTES/DESPUÉS, botones de generación y compartición |
| **Área de comparación** (en el centro) | Ambas imágenes, el control deslizante, botones de zoom y pantalla completa |
| **Pie de página** | Enlace al wiki de GitHub, créditos, contador de visitas |

> Cuando abra un **enlace compartido**, solo se muestra la comparación: la barra lateral, el panel de creación y el panel de ajuste permanecen ocultos.

[↑ Volver al índice](#índice)

---

## 3. Añadir sus dos imágenes

El menú **Modo** del panel de creación ofrece dos formas de añadir sus imágenes.

### Modo 1 - Subir un archivo (por defecto)

1. Haga clic en **Examinar (ANTES)** o **arrastre y suelte** un archivo sobre el botón.

<img src="https://github.com/user-attachments/assets/d4d06638-8237-49a8-b606-e1ef097c45e5" alt="image" style="max-width: 100%; height: auto;">

2. Haga lo mismo para **DESPUÉS**.

<img src="https://github.com/user-attachments/assets/3e451073-06f6-4a64-973a-c5e78b9409b5" alt="image" style="max-width: 100%; height: auto;">

3. El nombre del archivo aparece en una insignia. La **x** roja cancela la selección. Si el nombre es demasiado largo, se corta con «...»: pase el cursor por encima (ratón) o tóquelo (pantalla táctil) para leerlo completo.

<img src="https://github.com/user-attachments/assets/3303ec3d-eeb1-42fc-8f23-bc72188dd0b33" alt="image" style="max-width: 100%; height: auto;">

4. Haga clic en **Confirmar subida**. La imagen se comprime en WebP y luego se envía al alojamiento ImgBB. Se muestra una barra de progreso durante la compresión y durante el envío al alojamiento.

A tener en cuenta:

- Formatos aceptados: JPEG, PNG, WebP, GIF, AVIF.
- Tamaño máximo por archivo: **60 MB**. La imagen se comprime antes de enviarse, haciendo que un PNG pesado sea mucho más ligero.
- Los dos archivos no son obligatorios al mismo tiempo: puede enviar solo uno de los dos y conservar el enlace existente del otro.
- Si la vista previa de comparación no se muestra, no hace falta volver a enviar los archivos. Los enlaces ya están creados. Basta con pasar al Modo 2 - Pegar enlaces (URL). Verá los enlaces directos. Entonces solo tiene que hacer clic en **Generar vista** para que aparezca la comparación.

### Modo 2 - Pegar enlaces (URL)

Si sus imágenes ya están en línea, cambie el menú a **Pegar enlaces URL** y luego pegue un enlace en cada campo.

- Utilice **enlaces directos**, es decir, que terminen con la extensión de la imagen (`.png`, `.jpg`, `.jpeg`, `.webp`...).
- Los alojamientos recomendados se muestran en forma de logotipos (Zupimages, Freeimage, Goopics, Imgur, Postimages, ImgBB). Haga clic en un logotipo para abrir el sitio, suba allí su imagen y luego copie el enlace directo.
- Los enlaces de **Google Drive** (uso compartido público) y las páginas de **Imgur** también se reconocen y convierten automáticamente. Sin un enlace directo, la comparación no puede generarse.

Conviene saber:

Puede combinar el Modo 1 y el Modo 2. Por ejemplo, si ya tiene una imagen en formato WebP (volver a enviarla en WebP puede degradar un poco la calidad porque ya está comprimida, y recomprimirla daña la imagen como cualquier formato con pérdida), cree un enlace desde su alojamiento y péguelo en el campo de enlace del Modo 2; luego vuelva al Modo 1 y suba su 2.ª imagen. Después confirme la transferencia. A la inversa también funciona, ya que cada subida realizada desde el Modo 1 genera el enlace de la imagen en el Modo 2.

### Invertir ANTES y DESPUÉS

El botón de doble flecha entre los dos campos intercambia ambas imágenes con un clic.

No hace falta rehacer nada si el orden es incorrecto: la comparación se actualiza automáticamente.

<img src="https://github.com/user-attachments/assets/09d90bf0-a8df-40c8-9ac6-f16722e7d51e" alt="image" style="max-width: 100%; height: auto;">

<br>

La comparación vuelve a estar en el sentido correcto.

<img src="https://github.com/user-attachments/assets/d59dfeca-e221-4a1f-8e17-5a6c3419738d" alt="image" style="max-width: 100%; height: auto;">

[↑ Volver al índice](#índice)

---

## 4. Asignar un título (traducido automáticamente)

Existen cinco campos de título: francés, inglés, alemán, italiano y español.

- Escriba su título en **un solo** campo: en menos de un segundo, los otros cuatro se **traducen automáticamente** (traducción DeepL).
- Cada persona ve el título en **su** idioma.
- Atención: si edita un campo más adelante, los otros cuatro se **sobrescriben** con la nueva traducción, incluso si los había personalizado.
- Una palabra suelta a veces se traduce mal: prefiera una frase corta.
- Sin título, se muestra un título predeterminado («Comparación de imágenes»).

[↑ Volver al índice](#índice)

---

## 5. Mostrar la comparación

Haga clic en **Generar vista** (o **Confirmar subida** en el modo de archivo). Aparece un indicador de carga, luego se muestra la comparación y se añade una nueva entrada al historial.

En el área de comparación:

- La etiqueta **Antes** está a la izquierda y **Después** a la derecha.
- **Arrastre el círculo blanco** (el control deslizante) hacia la izquierda o hacia la derecha para revelar una u otra imagen.
- Puede sujetarlo en cualquier punto de su barra vertical, tanto con el ratón como de forma táctil.

Conviene saber: la imagen ANTES se muestra **píxel por píxel** (útil para evaluar la baja resolución), mientras que la imagen DESPUÉS se **suaviza** para ofrecer un aspecto nítido incluso con mucho zoom.

[↑ Volver al índice](#índice)

---

## 6. Acercar y desplazarse

El zoom se aplica a **ambas imágenes a la vez**, para comparar exactamente la misma zona. Va de 1x a **40x**.

| Acción | PC (ratón) | Smartphone / tableta |
| --- | --- | --- |
| Acercar / alejar | Rueda o botones **+** y **-** | Pellizcar con dos dedos o botones **+** y **-** |
| Zoom continuo | Mantener pulsado un botón **+** o **-** | Mantener pulsado un botón **+** o **-** |
| Desplazarse | Arrastrar con el botón izquierdo | Arrastrar con un dedo |
| Zoom 10x rápido | Doble clic en un punto (otro doble clic = volver a 1x) | Doble toque en un punto (otro doble toque = volver a 1x) |
| Restablecer todo | Botón **Restablecer vista** (aparece al acercar o desplazar) | ídem |

- Un solo clic en **+** o **-** acerca o aleja un 50%. Si se mantiene pulsado más de un cuarto de segundo, el zoom se vuelve continuo y fluido.

[zoom continu.webm](https://github.com/user-attachments/assets/3b0a320a-1d8d-4643-a0cc-fe3cca1ba2c1)

- Zoom 10x rápido

<img src="https://github.com/user-attachments/assets/9507cf4b-9e5f-46a6-a0ee-09e0a2566ff1"
     alt="image"
     width="100%"
     height="auto">

[↑ Volver al índice](#índice)

---

## 7. Panel de ajuste de la imagen ANTES:

Cuando sus dos imágenes no están perfectamente superpuestas (encuadre o tamaño ligeramente distintos), este panel permite **alinear la imagen ANTES** con la imagen DESPUÉS.

**Abrir**: haga clic en el **icono de engranaje** a la derecha del área de comparación.

<img src="https://github.com/user-attachments/assets/6cee4325-2708-4a17-8c88-6601c87c85a0" alt="image" style="max-width: 100%; height: auto;">

<br>
<br>

<img src="https://github.com/user-attachments/assets/d607ded3-a647-4a6b-9ba6-04680740235d" alt="image" style="max-width: 100%; height: auto;">

<br>
<br>

Vuelva a hacer clic en él (o en otra parte de la página) para cerrarlo.

**¿Para qué sirve?** Es el modo «Agnóstico al formato (Omni-formato o Poli-formato)»: permite comparar imágenes con **proporciones diferentes**, por ejemplo una fotografía original y una versión ampliada con más contenido generado por una IA, o un reencuadre distinto. Cuatro controles deslizantes ajustan la imagen de la izquierda respecto a la de la derecha.

### Los cuatro ajustes

| Ajuste | Efecto | Rango |
| --- | --- | --- |
| **Zoom** | Amplía o reduce la imagen ANTES | -100 a +100 |
| **Opacidad** | Hace transparente la imagen ANTES (útil para superponer) | 0 a 100 |
| **Horizontal** | Desplaza la imagen ANTES a la izquierda/derecha | -100 a +100 |
| **Vertical** | Desplaza la imagen ANTES hacia arriba/abajo | -100 a +100 |

- Mueva el **control deslizante** de cada ajuste o **haga clic en el número** para escribir un valor preciso. En este campo, las pequeñas flechas arriba/abajo ajustan a la centésima; manténgalas pulsadas para un desplazamiento rápido.

<img src="https://github.com/user-attachments/assets/581a8eb8-765b-4f58-bf9b-6417481e3ae9" alt="image" style="max-width: 100%; height: auto;">

- La flecha circular ↺ a la derecha de un ajuste lo restablece a cero. **Restablecer todos los valores** restablece todo a cero.
- **Consejo de precisión**: arrastre el **borde izquierdo** del panel para ampliarlo. Cuanto más largo sea el control deslizante, más fino será el ajuste. En un smartphone en orientación vertical, las etiquetas reaparecen en cuanto el panel es lo suficientemente ancho.

<img src="https://github.com/user-attachments/assets/da4f7eb8-61bb-434d-ade0-7a8a980fdb40"
     alt="image"
     width="55%"
     height="auto">

- Sus ajustes se **guardan automáticamente** en la entrada del historial y **se incluyen en el enlace para compartir**.
- Las flechas del teclado permiten un ajuste más preciso.

Puedes establecer los valores desde ventana

<img src="https://github.com/user-attachments/assets/a33b7d37-4837-4190-b7e5-5f0fc50b7147" alt="image" style="max-width: 100%; height: auto;">

Ya sea desde la pantalla completa

<img src="https://github.com/user-attachments/assets/0de9b1c6-aed7-47fd-a29d-e3d54cb6b2be" alt="image" style="max-width: 100%; height: auto;">

Dependiendo de la imagen, los valores se actualizarán entre pantalla completa y ventana. Lógico porque en pantalla completa estamos en 16:9 y en ventana es según la proporción final de la imagen de la derecha.

También funciona en smartphones y tabletas con soporte para la rotación de pantalla (incluyendo pantalla completa).

### Ajuste directo (con ratón o táctil)

Justo debajo del título del panel hay un pequeño **bloqueo** (un interruptor deslizante). Por defecto está **bloqueado**. Cuando lo **desbloquea** (interruptor hacia la izquierda), puede ajustar la imagen ANTES directamente, **únicamente en la zona a la izquierda del control deslizante**:

<img src="https://github.com/user-attachments/assets/133852c8-fb9f-42a9-a425-700509f5c515" alt="image" style="max-width: 100%; height: auto;">

<br>
<br>

| Gesto | Efecto |
| --- | --- |
| Arrastrar | Mueve la imagen ANTES |
| Rueda | Hace zoom en la imagen ANTES, centrado en el puntero |
| Clic derecho mantenido + movimiento vertical (PC) | Zoom fino: hacia arriba = acercar, hacia abajo = alejar |
| Pellizcar con dos dedos (táctil) | Hace zoom y mueve la imagen ANTES |

A la derecha del control deslizante, el zoom y el desplazamiento siguen siendo los de la comparación completa. El bloqueo **vuelve automáticamente a «bloqueado»** al cerrar el panel, para evitar desplazamientos accidentales si olvida volver a bloquearlo. Pase el cursor sobre el bloqueo para leer su estado.

[Prueba del nuevo botón de bloqueo.webm](https://github.com/user-attachments/assets/431b4fac-840f-4514-8499-1cd606ab0891)

Método recomendado: haga un ajuste aproximado con el ajuste directo y luego afine con los controles deslizantes y los valores introducidos.

[↑ Volver al índice](#índice)

---

## 8. Pantalla completa

<img src="https://github.com/user-attachments/assets/c2f70539-6400-4a7e-864a-57ac4ac5a578" alt="image" style="max-width: 100%; height: auto;">

El botón cuadrado en la esquina inferior derecha del área de comparación activa (y desactiva) la **pantalla completa**. También puede salir con la tecla **Esc**.

- El zoom y la posición se conservan durante la transición.
- Sus ajustes se convierten automáticamente para mantener la alineación entre los modos de ventana y pantalla completa, incluso si las relaciones de aspecto de la pantalla difieren.
- En un smartphone, puede girar la pantalla: la zona ampliada permanece en su sitio.
- Si un panel de ajuste abierto cubre el botón, este pasa a la esquina inferior izquierda.

<img src="https://github.com/user-attachments/assets/b2d2bc9b-d45a-48b1-9837-4362d2255c1f"
     alt="image"
     width="50%"
     height="auto">

[↑ Volver al índice](#índice)

---

## 9. Compartir su comparación

1. Compruebe que los campos ANTES y DESPUÉS estén rellenados (enlaces o archivos ya subidos).
2. Haga clic en **Copiar enlace para compartir**. El mensaje «¡Enlace copiado!» confirma la copia.
3. Pegue el enlace en un mensaje, un correo electrónico, una red social...

El enlace obtenido es **corto** (con el formato `.../s/abcd1234`) y abre directamente la comparación. Incluye sus imágenes, sus títulos en los 5 idiomas y sus ajustes. Las vistas previas (Discord, redes sociales...) muestran la miniatura de la aplicación.

Sus destinatarios:

- ven la comparación con el control deslizante, el zoom y la pantalla completa, en su propio idioma;
- no tienen acceso ni a su historial ni a sus ajustes de creación.

> Las imágenes deben permanecer en línea en su dirección: si el proveedor de alojamiento las elimina, el enlace ya no las mostrará.

[↑ Volver al índice](#índice)

---

## 10. El historial (barra lateral)

Abra la barra lateral con la flecha en el borde izquierdo. Cada comparación generada se guarda allí **automáticamente**, **únicamente en su navegador**.

<img src="https://github.com/user-attachments/assets/33ed03fd-9de1-4e8e-8da2-7802ed67d7ae" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/76192820-12b4-4649-94eb-15b251c5efdc" alt="image" style="max-width: 100%; height: auto;">

<br>

### Qué muestra cada tarjeta

Miniatura, título (en su idioma), fecha de captura de la foto (si figura en sus metadatos EXIF), resolución, formato y peso de cada imagen, fecha de creación (con la mención «modificada» si la ha editado).

### Acciones

| Acción | Cómo |
| --- | --- |
| **Abrir** una comparación | Hacer clic en la tarjeta |
| **Fijar** (permanece arriba en la lista) | Pasar el cursor sobre la tarjeta y hacer clic en la chincheta |
| **Duplicar** | Icono de copia: crea una copia justo debajo del original |
| **Eliminar** | Icono de papelera |
| **Eliminar todo** | Botón rojo en la parte superior de la barra (con confirmación) |

<img src="https://github.com/user-attachments/assets/2338ce78-b91e-4cce-81c6-8499542ce770" alt="image" style="max-width: 100%; height: auto;">

<br>

Cuando haga clic en el botón de copia, la tarjeta copiada tendrá la mención «(copia)» para diferenciarla de la original.

<img src="https://github.com/user-attachments/assets/30a75b5e-03ad-41aa-ad41-e5bf9edee1aa" alt="image" style="max-width: 100%; height: auto;">

### Modo edición

Abrir una tarjeta le coloca en **modo edición**: cualquier cambio de título, enlace o ajuste se guarda directamente en esa entrada. El botón verde **Salir del modo edición** le devuelve a lo que tenía antes, sin modificar la entrada.

<img src="https://github.com/user-attachments/assets/4850a981-c020-4606-b866-d34d136494d4" alt="image" style="max-width: 100%; height: auto;">

* En este modo, puede editar los títulos, intercambiar las 2 imágenes y editar los enlaces. Ya sea desde el Modo 1 o desde el Modo 2.

### Selección múltiple y reorganización

- **Pulsación larga** (unos 2 segundos) en una tarjeta: activa la selección múltiple. Aparecen casillas de verificación.

<img src="https://github.com/user-attachments/assets/0f3f5e7d-1e5d-4b40-bf1e-ebbe8b5a48cd" alt="image" style="max-width: 100%; height: auto;">

- Seleccione después una o más entradas para exportar o eliminar. Ejemplo:

<img src="https://github.com/user-attachments/assets/dade1c77-89ec-4eac-834a-655c96e1d372" alt="image" style="max-width: 100%; height: auto;">

- Una pequeña barra ofrece: **seleccionar todo**, **eliminar selección**, **cancelar**. El botón **Exportar** exporta entonces solo la selección.

<img src="https://github.com/user-attachments/assets/ff6967c0-674e-4fa6-9844-87f6e7194fad" alt="image" style="max-width: 100%; height: auto;">

- **Seleccionar todo** marca todas las entradas de un clic (práctico para desmarcar luego algunas).

<img src="https://github.com/user-attachments/assets/f62fdfb7-c8d7-4930-8ce1-665f94c2d448" alt="image" style="max-width: 100%; height: auto;">

- El tercer botón simplemente sale del modo de selección.

<img src="https://github.com/user-attachments/assets/db88bf78-06e3-4bc4-94ed-0734cf577646" alt="image" style="max-width: 100%; height: auto;">

### Reorganización de las entradas del historial

En el modo de selección, **arrastre y suelte** una tarjeta (o todo un grupo seleccionado) para moverla en la lista. Un marco discontinuo muestra dónde caerá, y la lista se desplaza sola cerca de los bordes.

<img src="https://github.com/user-attachments/assets/37475502-839d-4a54-ba74-9b46888ea14d"
     alt="image"
     width="36%"
     height="auto">

[↑ Volver al índice](#índice)

---

## 11. Guardar y restaurar su historial

Su historial se almacena **en su navegador**. Desaparece si borra los datos del sitio o cambia de dispositivo. **Expórtelo con regularidad.**

- **Exportar**: descarga un archivo `enhancely-history-AAAA-MM-DD.json` que contiene todo el historial.
- **Importar**: seleccione uno o varios archivos `.json` exportados. Las nuevas entradas se añaden a continuación.
- Si ya existe una entrada (mismas imágenes ANTES/DESPUÉS), una ventana ofrece:
  - **Reemplazar**: la importación sobrescribe la entrada existente;
  - **Añadir una copia**: conserva ambas, y la copia se coloca debajo del original;
  - **Cancelar** (o la cruz): detiene toda la importación.
- El interruptor **«Aplicar a todo el lote»** convierte los botones en **Reemplazar todo** / **Cancelar todo** para no volver a preguntar.

<img src="https://github.com/user-attachments/assets/df99ccc2-c7ec-4c37-96b4-1ab00e8c47bc" alt="image" style="max-width: 100%; height: auto;">
<img src="https://github.com/user-attachments/assets/82e546b0-b98c-46a5-a660-5a6100de2932" alt="image" alt="image" style="max-width: 100%; height: auto;">

Consejo: exportar/importar también sirve para transferir su historial de un PC a un smartphone.

[↑ Volver al índice](#índice)

---

## 12. Idioma y tema

- **Idioma**: menú de banderas en el encabezado (francés, inglés, alemán, italiano, español). Al principio se elige el idioma de su navegador. Desplazar la rueda del ratón sobre el botón recorre los idiomas.

- **Tema**: botón **Modo claro / Modo oscuro** (sol o luna en pantallas pequeñas). Su elección queda guardada. En la primera visita, el tema sigue al de su navegador o sistema, y el idioma de la interfaz sigue al de su navegador (inglés si no está disponible).

### Otros elementos gráficos

  - Contador de visitas en la parte inferior de la página, a la derecha de los créditos (no visible si hay un bloqueador de anuncios activado).
  - Enlace de GitHub a la documentación del comparador de imágenes, a la izquierda de los créditos.

[↑ Volver al índice](#índice)

---

## 13. 🛠️ Preguntas frecuentes y solución de problemas

**«Error: enlace no válido o imagen pesada»**
El enlace no es directo, la imagen ya no existe o el alojamiento la bloquea. Abra el enlace en una pestaña nueva: debe ver solo la imagen, sin página alrededor.

**La subida de un archivo falla**
Compruebe el formato (JPEG, PNG, WebP, GIF, AVIF) y el tamaño (60 MB como máximo). Inténtelo de nuevo o suba usted mismo la imagen a un alojamiento y luego utilice el modo URL.

**«Demasiadas solicitudes, inténtelo de nuevo en unos minutos»**
Un límite protege el servicio (unas 150 solicitudes cada 10 minutos por conexión). Espere unos minutos.

**Mi historial ha desaparecido**
El historial depende de su navegador (datos del sitio borrados, navegación privada, otro navegador). Importe su última copia de seguridad `.json`.

**Las dos imágenes no se superponen bien**
Utilice el panel de ajuste (sección 7).

**El enlace compartido ya no muestra las imágenes**
Probablemente el alojamiento las haya eliminado. Vuelva a subirlas y genere un nuevo enlace.

**Una imagen muy pesada (más de 100 millones de píxeles) se ve menos nítida en mi teléfono**
Algunos dispositivos limitan la memoria gráfica: la imagen se reduce automáticamente. En PC y tabletas recientes se conserva la resolución completa.

**¿Son privadas mis imágenes?**
Están alojadas públicamente en el alojamiento (ImgBB) o en el que usted elija: cualquier persona con el enlace puede verlas. No envíe imágenes confidenciales. La aplicación no utiliza cookies.

---

## 📺 Videotutorial

Un vídeo muestra la herramienta paso a paso: obtener **enlaces directos** en alojamientos compatibles (Zupimages, Freeimage.host, ImgBB, Postimages, Imgur), editar los títulos en los cinco idiomas, usar la pantalla completa y generar un enlace para compartir:

![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)

<p align="center">

<a href="https://www.youtube.com/watch?v=KWQblJgHV18">

<img src="https://img.youtube.com/vi/KWQblJgHV18/maxresdefault.jpg" alt="Tutorial Comparador de imágenes" width="100%">

[↑ Volver al índice](#índice)

---

## 14. Guía rápida de gestos

| Quiero... | PC | Móvil |
| --- | --- | --- |
| Comparar | Arrastrar el control deslizante blanco | Arrastrar el control deslizante blanco |
| Acercar / alejar | Rueda o **+** / **-** | Pellizcar o **+** / **-** |
| Acercar rápido a un punto | Doble clic | Doble toque |
| Desplazarme (con zoom) | Arrastrar | Arrastrar |
| Realinear la imagen ANTES | Rueda dentada > desbloquear > arrastrar / rueda / clic derecho | Rueda dentada > desbloquear > arrastrar / pellizcar |
| Pantalla completa | Botón cuadrado o **Esc** para salir | Botón cuadrado |
| Compartir | **Copiar enlace para compartir** | ídem |
| Selección múltiple | Pulsación larga en una tarjeta | Pulsación larga en una tarjeta |

[↑ Volver al índice](#índice)

---

*EnhancelyCompare - Creado por Harald de Luca. Apoyar el proyecto: <https://paypal.me/HaraldDL>*