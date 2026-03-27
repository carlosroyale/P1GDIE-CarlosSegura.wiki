# Reproductor Mallorquinista

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Estado](https://img.shields.io/badge/Estado-Completado-success?style=for-the-badge)

Reproductor Mallorquinista se trata de un reproductor multimedia interactivo construido desde cero, desacoplando la 
interfaz de usuario de la lógica interna para no depender de los controles nativos del navegador. En cuanto a la 
reproducción se nos ofrece un vídeo que reúne todos los goles del RCD Mallorca en la primera vuelta de la temporada 
2025/26 de la liga española de fútbol. A nivel de entrega de contenido, el proyecto implementa una canalización manual 
mediante **Media Source Extensions (MSE)** para gestionar el búfer y reproducir vídeo fragmentado (fMP4), integrando 
además soporte adaptativo mediante librerías HLS y DASH. Su principal característica es un motor semántico basado en 
**WebVTT** que procesa esquemas JSON sincronizados con el tiempo de presentación. Esto permite ejecutar acciones 
deterministas durante la reproducción, como la renderización de overlays inmersivos y la generación dinámica de menús de 
navegación, todo ello respaldado por una gestión robusta de estados internos (buffering, saltos milimétricos, 
recuperación de errores y cambios de resolución en caliente). Cabe destacar que para esta práctica se ha tomado la
decisión de generar los fragmentos de vídeo de 6 segundos cada uno. 

---

## 1. Previsualización e interfaz

A continuación, se detalla el aspecto visual y los componentes interactivos del reproductor multimedia desarrollado.

### 1.1 Interfaz principal del reproductor
![Interfaz del Reproductor](https://github.com/carlosroyale/P1GDIE-CarlosSegura/blob/main/assetsReadme/interfaz.png)

#### 1.1.1 Composición del reproductor personalizado

![Controles del Reproductor](https://github.com/carlosroyale/P1GDIE-CarlosSegura/blob/main/assetsReadme/controles.png)

El proyecto presenta un menú de controles construido íntegramente a medida. Esto garantiza una 
independencia total de los controles nativos del navegador.

Los componentes principales integrados en el reproductor incluyen:
* **Navegación temporal:** Barra de progreso interactiva y visualización dinámica del tiempo (modo transcurrido o 
restante).
* **Gestión multimedia:** Controles precisos de reproducción, ajuste de volumen interactivo y un interruptor para la 
activación/desactivación de subtítulos (`WebVTT`).
* **Selectores avanzados:** Menús desplegables integrados en la barra inferior para el ajuste de la calidad del vídeo y 
el despliegue del menú de goles.

#### 1.1.2 Accesibilidad y atajos de teclado
Para maximizar la usabilidad y lograr una navegación más fluida e intuitiva, se ha implementado un sistema de 
*listeners* globales que otorgan al usuario control total mediante el teclado:

* <kbd>K</kbd> / <kbd>Espacio</kbd>: Reproducir o pausar el vídeo.
* <kbd>M</kbd>: Silenciar o restaurar el audio.
* <kbd>F</kbd>: Entrar o salir del modo de pantalla completa.
* <kbd>C</kbd>: Mostrar u ocultar la pista de subtítulos.
* <kbd>↑</kbd> / <kbd>↓</kbd> (Flechas verticales): Aumentar o disminuir el volumen.
* <kbd>←</kbd> / <kbd>→</kbd> (Flechas laterales): Rebobinar o adelantar la reproducción en bloques de 5 segundos.


#### 1.1.3 Composición del overlay semántico
![Overlay del Reproductor](https://github.com/carlosroyale/P1GDIE-CarlosSegura/blob/main/assetsReadme/overlay.png)

El reproductor incluye un sistema de gráficos superpuestos, diseñados al estilo de una retransmisión televisiva. Toda la información mostrada es inyectada dinámicamente en tiempo real a partir del `payload` (JSON) alojado en la pista de metadatos WebVTT.

Al dispararse un evento de gol, el reproductor reorganiza el espacio visual y despliega los siguientes componentes informativos:

* **Minuto de juego:** Indicador temporal exacto en el que sucede la anotación.
* **Información del equipo local:** Escudo oficial, nombre del club y su posición exacta en la clasificación durante esa jornada específica.
* **Marcador actualizado:** Resultado global del encuentro reflejando de manera inmediata el gol recién anotado.
* **Información del equipo visitante:** Misma estructura de datos que el equipo local (escudo, posición en la tabla y nombre).
* **Ficha técnica del goleador:** Información detallada del autor del tanto, que incluye su fotografía, nombre, nacionalidad, la jornada en curso y su registro total de goles en la competición (actualizado tras esa anotación).
* **Mapa de tiro (Zona de gol):** Representación visual mediante un gráfico de la portería que indica, mediante un indicador rojo, la zona exacta por donde entró el balón.


### 1.2 Selector de calidad y streaming adaptativo
![Menú de calidades de vídeo](https://github.com/carlosroyale/P1GDIE-CarlosSegura/blob/main/assetsReadme/menuCalidades.png)

Como hemos mencionado anteriormente nuestro reproductor tiene un menú desplegable que permite al usuario forzar una 
resolución específica (1080p, 720p, 540p) gestionada mediante nuestro motor manual MSE, o delegar el control a las 
tecnologías de streaming adaptativo (Auto HLS o Auto DASH).

### 1.3 Navegación semántica (menú de goles)
![Menú de selección de goles](https://github.com/carlosroyale/P1GDIE-CarlosSegura/blob/main/assetsReadme/menuGoles.png)

Finalmente como también hemos mencionado previamente nuestro reproductor también dispone de un menú interactivo generado 
dinámicamente a partir de la pista de metadatos (WebVTT + JSON). Permite una navegación no lineal, saltando de forma 
instantánea al timestamp exacto donde ocurre cada evento semántico destacado (goles).

---

## 2.Trazabilidad y logs del sistema

Para garantizar la correcta ejecución y facilitar la depuración del ciclo de vida del reproductor, se ha implementado un sistema de instrumentación por consola. A continuación, se explican los eventos registrados en una sesión típica de uso:

![Logs en consola](https://github.com/carlosroyale/P1GDIE-CarlosSegura/blob/main/assetsReadme/logs.png)

* **`[DEBUG-MSE] El vídeo se ha detenido por falta de datos (Buffering)`**: Este evento se dispara (a través de los estados `waiting` o `loadstart`) cuando la aguja de reproducción alcanza el final del búfer disponible en memoria. Es la señal que activa visualmente el indicador giratorio (spinner) de carga en la interfaz mientras se descargan nuevos segmentos.
* **`Segmento inyectado. Tenemos vídeo desde el segundo X hasta el Y`**: Confirma que un archivo fragmentado (`.m4s`) ha sido descargado, inyectado correctamente en el `SourceBuffer` (evento `updateend`) y que el navegador ya lo ha asimilado en su memoria RAM, indicando el rango temporal exacto disponible.
* **`[HLS] Cargado correctamente` / `[DASH] Cargado correctamente`**: Indica que el usuario ha solicitado un cambio al modo de streaming adaptativo. Confirma que la librería correspondiente (`hls.js` o `dash.js`) ha inicializado el reproductor y ha parseado exitosamente el archivo manifiesto (`.m3u8` o `.mpd`).
* **`[Limpieza] HLS destruido` / `[Limpieza] DASH destruido`**: Evento crítico de gestión de memoria. Ocurre cuando el usuario cambia de una calidad adaptativa a otra, o vuelve a resoluciones fijas. Asegura que la instancia anterior de la librería es destruida completamente (`.destroy()` o `.reset()`) antes de arrancar la nueva, previniendo fugas de memoria o solapamientos de audio.

---

## 3. Generación de semántica con IA offline

Para la creación del documento `subtitulos.vtt`, el cual almacena todos los comentarios hechos por los comentaristas en
cada gol, se empleó un asistente de Inteligencia Artificial ejecutado en entorno local (**offline**), así como lo dice 
el enunciado.

**Herramienta utilizada:**
>MacWhisper

### 3.1 Proceso de trabajo

1. Uso del modelo local para obtener los subtítulos del vídeo entero.
2. Ajuste fino manual de los timestamps (inicio y fin) y del texto obtenido para asegurar una sincronización precisa 
y una visualización correcta de lo que mencionan los comentaristas..

---

## 4. Pruebas y compatibilidad

Se ha ejecutado un plan de pruebas para garantizar la robustez del reproductor en diferentes navegadores y escenarios:

### 4.1 Compatibilidad por navegador


| Navegador     | Versión        | Funcionamiento |
|:--------------|:---------------|:--------------:|
| Google Chrome | 146.0.7680.80  |    Correcto    |
| Firefox       | 148.0.2        |    Correcto    |
| Safari        | 26.3           |    Correcto    |
| Brave Browser | 1.88.127       |    Correcto    |

### 4.2 Plan de pruebas y casos superados

Para validar la solidez del reproductor, se ha ejecutado un plan de pruebas exhaustivo cubriendo los cinco ejes 
fundamentales de la arquitectura:

**1. Carga inicial y metadatos**
* ✅ **Inicialización:** El evento `loadedmetadata` se dispara de manera consistente al cargar cualquier origen de 
vídeo.
* ✅ **Lectura de propiedades:** La duración total y las dimensiones del vídeo se calculan y renderizan correctamente en 
la UI desde el primer fotograma.

**2. Controles y navegación intensiva**
* ✅ **Estabilidad play/pause:** Transiciones limpias sin desincronizar la interfaz gráfica de usuario.
* ✅ **Saltos en el tiempo (seeking):** Navegación hacia adelante y atrás con reanudación correcta.
  * *Mitigación técnica:* Se solucionaron problemas de desincronización de la barra de progreso aislando los eventos 
  `timeupdate` y controlando estrictamente el estado de arrastre (`arrastrando = true/false`) del usuario.

**3. Pistas (tracks) y motor semántico**
* ✅ **Accesibilidad:** Los subtítulos (captions) son activables y desactivables en tiempo real mediante el botón de la 
UI y el atajo de teclado (`C`).
* ✅ **Ejecución semántica:** La pista de `metadata` lee correctamente el esquema JSON y es capaz de generar múltiples 
eventos visuales (overlays de goles) a lo largo del vídeo.
  * *Limpieza de estado:* Se ha garantizado que el overlay semántico se elimina de la pantalla inmediatamente al pausar
  o al finalizar la reproducción.

**4. Motor MSE y gestión de memoria**
* ✅ **Estabilidad del búfer:** La reproducción continúa sin interrupciones ni errores tras realizar múltiples 
inyecciones (`appends`) de fragmentos `.m4s`.
* ✅ **Crecimiento coherente:** El atributo `buffered` crece de forma secuencial y lógica.
  * *Mitigación técnica:* Se implementó un algoritmo de supervisión que evalúa el colchón de segundos disponibles antes 
  de solicitar el siguiente segmento, evitando peticiones de red redundantes y colapsos de memoria.

  *(Ver imagen de trazabilidad en la sección 3, donde se evidencia la inyección secuencial de segmentos en el 
   SourceBuffer sin redundancias).*

**5. Tolerancia a fallos y errores inducidos**
Se comprobó la resiliencia del sistema forzando fallos críticos:

* ✅ **MIME/Formato Incorrecto en Pistas de Texto (VTT):** Para simular un archivo corrupto o un servidor enviando un 
tipo MIME erróneo, se eliminó intencionadamente la cabecera obligatoria `WEBVTT` de los archivos físicos. El sistema 
detecta la anomalía, rechaza las pistas por seguridad y registra la advertencia en consola. Gracias al 
desacoplamiento, **el reproductor falla en silencio**: el vídeo principal sigue reproduciéndose con total normalidad 
sin congelar la pantalla.
  ![Bloqueo de pista de subtítulos por formato incorrecto](https://github.com/carlosroyale/P1GDIE-CarlosSegura/blob/main/assetsReadme/errorSubtitulos.png)
  ![Bloqueo de pista de metadatos por formato incorrecto](https://github.com/carlosroyale/P1GDIE-CarlosSegura/blob/main/assetsReadme/errorMetadata.png)

* ✅ **MIME/Códec de Vídeo No Soportado (MSE):** Se forzó un error crítico a nivel central inyectando un códec inválido 
durante la creación del `SourceBuffer` (simulando un formato de vídeo incompatible con el navegador del usuario). En 
lugar de generar un cuelgue silencioso, el sistema intercepta el rechazo del navegador, aborta la tubería de carga con 
seguridad y **despliega un panel de error amigable en la interfaz**.
  ![Pantalla de error por códec MIME de vídeo no soportado](https://github.com/carlosroyale/P1GDIE-CarlosSegura/blob/main/assetsReadme/errorMime.png)

* ✅ **Ruta inválida de segmento (404):** Al alterar la ruta de un fragmento de vídeo, el `SourceBuffer` se detiene con 
seguridad, el reproductor entra en estado de `ERROR` y se notifica al usuario bloqueando la pantalla con un mensaje 
visible en la interfaz.
  ![Pantalla de error gestionado](https://github.com/carlosroyale/P1GDIE-CarlosSegura/blob/main/assetsReadme/error_404.png)
  

## 5. Incidencias y mitigaciones

El desarrollo de un reproductor personalizado interactuando directamente con las APIs nativas de vídeo 
(`HTMLMediaElement`), WebVTT y Media Source Extensions presenta desafíos significativos de compatibilidad cruzada. 
A continuación, se documentan los principales bloqueos técnicos encontrados durante el desarrollo y las soluciones de 
ingeniería aplicadas:

### 5.1 Retención visual de subtítulos en Google Chrome
* **Incidencia:** Al cambiar de resolución (flujo HLS) en el instante exacto en que un subtítulo estaba activo en 
pantalla, el motor de Chromium no limpiaba el búfer de renderizado. Esto provocaba que el texto antiguo se quedara 
"congelado" y se superpusiera con los nuevos subtítulos de la nueva calidad.
* **Mitigación:** Se modificó el ciclo de vida de la destrucción de pistas. Antes de eliminar físicamente la etiqueta 
`<track>` del DOM (`removeChild`), el código fuerza explícitamente el estado `pista.track.mode = 'hidden'`. Esto 
obliga a Chrome a borrar el lienzo de renderizado antes de inyectar la nueva pista limpia.

### 5.2 Bloqueo de descarga VTT en Firefox
* **Incidencia:** Firefox presentaba problemas de sincronización al usar la librería `hls.js`, ya que no procesaba 
correctamente los subtítulos.
* **Mitigación:** Se implementó un identificador único estricto (`id="pista-subtitulos"`) para controlar la pista 
exacta. Además, en lugar de esperar de forma pasiva al evento asíncrono `load`, el código fuerza el cambio de estado 
eliminando la propiedad `disabled` inmediatamente. Esta acción coacciona al motor de Firefox a ejecutar la petición de 
red (descarga del archivo `.vtt`) en ese exacto milisegundo, garantizando la sincronización.

### 5.3 Ignorancia de pistas dinámicas en Safari
* **Incidencia:** Al delegar el streaming adaptativo al reproductor nativo de Safari, el motor de WebKit ignoraba por 
completo las pistas de subtítulos, dejándolas inservibles.
* **Mitigación:** Se implementó un flujo de manejo estrictamente asíncrono. El código ahora se suscribe al evento nativo 
`load` de la nueva pista, garantizando que el archivo `.vtt` esté completamente cargado en memoria antes de iterar 
sobre la API de `textTracks` para aplicar el modo (`showing` o `hidden`). Adicionalmente, como *fallback* de seguridad 
específico para iOS, se programó una re-evaluación del estado de los subtítulos atada al evento `playing` (configurada 
para ejecutarse una única vez mediante `{ once: true }`). Esto asegura que las preferencias del usuario prevalezcan 
incluso después de que el sistema operativo asuma el control del reproductor.

### 5.4 Desactivación forzada del motor semántico por librerías adaptativas (HLS/DASH)
* **Incidencia:** Al inicializar o transicionar entre calidades utilizando los modos de streaming adaptativo (`hls.js` o
`dash.js`), el overlay semántico desaparecía por completo de la pantalla. Esto sucedía porque estos motores de terceros, 
al reestructurar internamente el reproductor, forzaban nativamente la pista de metadatos (`WebVTT`) al estado 
`disabled`. Al desactivarse la pista, el navegador dejaba de leer el JSON temporal y los eventos `cuechange` dejaban 
de dispararse.
* **Mitigación:** Se diseñó un "escudo protector" vinculado al evento `timeupdate`. Este mecanismo evalúa varias 
veces por segundo el estado de la pista de metadatos. Si detecta que el motor de streaming la ha deshabilitado sin 
permiso (`mode === 'disabled'`), revierte inmediatamente su estado a `hidden`. Esto garantiza que la pista permanezca 
constantemente activa en la memoria del navegador, procesando los datos semánticos en segundo plano sin verse 
interrumpida por la lógica de las librerías externas.

## 6. Preguntas frecuentes
### 6.1 ¿Cual ha sido el comando que he usado para generar los videos de HLS y DASH y por qué he usado este?

Para la generación de los fragmentos y los archivos manifiesto de streaming adaptativo, se ha ejecutado la siguiente 
instrucción mediante la herramienta ffmpeg:

```
ffmpeg   -i video1080.mp4   -i video720.mp4   -i video540.mp4   -map 0:v -map 1:v -map 2:v -map 0:a -c copy
-use_timeline 1 -use_template 1 -window_size 0   -seg_duration 6   -adaptation_sets "id=0,streams=v id=1,streams=a" 
-hls_playlist 1   -f dash   hls-dash/master.mpd
```

Se ha optado por este comando específico porque permite unificar la creación del empaquetado DASH (`.mpd`) y HLS (`.m3u8`) 
en una única pasada. Al utilizar el parámetro -c copy, se evita una costosa recodificación, agilizando el proceso. 
Además, la instrucción mapea correctamente las tres resoluciones de vídeo junto con una única pista de audio compartida 
(`adaptation_sets`), garantizando que cuando el reproductor realice un salto de calidad visual, el audio se mantenga 
continuo y sin cortes. Después de revisar y probar varios comandos y el resultado de estos he decidido utilizar este.

### 6.2 ¿Por qué he elegido fragmentar el video en fragmentos de 6 segundos?
La decisión de empaquetar el contenido en fragmentos de 6 segundos (`-seg_duration 6`) se debe a la búsqueda de un 
equilibrio entre el rendimiento de red y el consumo de recursos:

* **Mitigación del overhead (sobrecarga HTTP):** Tamaños más pequeños (por ejemplo, 2 o 4 segundos) multiplicarían 
drásticamente el volumen de peticiones al servidor. Esto incrementaría la latencia de red y exigiría al motor del 
navegador un esfuerzo continuo para descargar, parsear e inyectar fragmentos, aumentando la probabilidad de problemas 
de rendimiento y cortes.

* **Agilidad en el cambio de bitrate:** Por el contrario, segmentos demasiado largos (ej. 10 segundos) provocarían que 
el reproductor tardase mucho en reaccionar ante una caída en el ancho de banda del usuario. La ventana de 6 segundos 
me permite transiciones de calidad ágiles manteniendo un búfer estable y un coste computacional bajo.

### 6.3 ¿Por qué he 1080p 720p 540p como resoluciones para el streaming http?
La elección de este escalonado de resoluciones deriva directamente del origen del material y del flujo de postproducción:

* **Material base:** Los recursos de vídeo recopilados originalmente (los highlights de los goles) contaban con una 
resolución nativa máxima de 1080p, este es debido a que los obtuve de youtube.

* **Postproducción:** Durante la fase de edición para unificar todos los clips en un solo vídeo continuo, el 
software utilizado permitía exportar el vídeo final de forma eficiente en estos tres peldaños exactos (alta definición 
a 1080p, estándar a 720p y baja definición a 540p).

* **Escalabilidad y pruebas:** Este rango de resoluciones cubre a la perfección los tres escenarios principales de 
que se nos pide; ancho de banda alto, medio y limitado. Proporciona un abanico más que suficiente para poner a 
prueba y demostrar el correcto funcionamiento de los algoritmos de las librerías hls.js y dash.js.

## 7. Autor
**Carlos Antonio Segura Hernando**