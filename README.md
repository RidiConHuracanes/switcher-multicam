# Switcher multicámara

Un mini switcher de transmisión en vivo (estilo vMix/ATEM) que funciona en el navegador:
**los celulares son las cámaras** y **una computadora es el director**, que ve todas las
cámaras y elige cuál sale al aire. Es un solo `index.html` (HTML + CSS + JS vanilla) que usa
WebRTC a través de [PeerJS](https://peerjs.com/).

## 1. Publicarlo en GitHub Pages

La cámara del celular **solo funciona con HTTPS**, y GitHub Pages lo da gratis.

1. Crea un repositorio nuevo en GitHub (por ejemplo `switcher-multicam`), público.
2. Sube este proyecto:
   ```bash
   git remote add origin https://github.com/TU-USUARIO/switcher-multicam.git
   git branch -M main
   git push -u origin main
   ```
3. En GitHub entra a **Settings → Pages**.
4. En *Build and deployment* elige **Source: Deploy from a branch**, rama **main**, carpeta **/ (root)** y pulsa **Save**.
5. Espera 1–2 minutos. Tu app quedará en `https://TU-USUARIO.github.io/switcher-multicam/`.

## 2. Probarlo

1. Abre la URL en la **laptop** y pulsa **Soy el director** (o entra directo con `?rol=dir`).
   Arriba verás el código de sala (5 letras) y el estado **En línea**.
2. Pulsa **📲 Invitar cámaras**: aparece un QR y el enlace de cámara.
3. Con **2 o 3 celulares en la misma WiFi**, escanea el QR (o abre la URL, pulsa
   *Soy una cámara* y escribe el código).
4. En cada celular: ponle un nombre, elige lente trasera/frontal, decide si envía audio y pulsa **Iniciar**.
   Acepta los permisos de cámara y micrófono.
5. En la laptop: la primera cámara entra directo a **PROGRAMA** (rojo) y la segunda a **PREVIEW** (verde).

| Acción | Cómo |
| --- | --- |
| Mandar una cámara a preview | Clic en su tile o tecla **1–9** |
| Mandarla directo al aire | Doble clic en su tile |
| Corte (intercambia preview ↔ programa) | Botón **CORTE** o **Espacio** |
| Fundido a negro | Botón **FUNDIDO** o **F** |
| Ventana limpia (programa en ventana aparte) | Botón **🪟 Ventana limpia** |
| Pantalla limpia (en la misma ventana) | Botón **🖥 Pantalla limpia** o **L** (salir con **L** o **Esc**) |
| Cerrar el modal / la pantalla limpia | **Esc** |

Cada celular muestra su **tally**: borde rojo y `EN VIVO · CAM 2` cuando está al aire,
verde y `PREVIEW` cuando está en preview.

### Zoom

En cada celular hay una barra de zoom (y botones − / +):

- Si el navegador permite controlar el zoom de la cámara (Chrome en muchos Android), se usa
  el **zoom de la propia cámara**, con mejor calidad.
- Si no (por ejemplo en **iPhone/Safari**), se usa un **zoom digital de hasta 4×**: se recorta
  el centro de la imagen. Pierde algo de nitidez y gasta un poco más de batería.

### Cámaras congeladas (sobre todo iPhone)

iOS a veces "pausa" la cámara (notificaciones, Centro de control, una llamada, bloquear la
pantalla) y la imagen queda congelada. La app se recupera sola:

1. El celular vigila su cámara y, si iOS la corta o la deja pausada, la vuelve a abrir.
2. El director revisa que de cada cámara lleguen cuadros nuevos. Si una deja de mandarlos,
   la marca con **⚠ CONGELADA** y le pide que reabra la cámara y, si no basta, que rehaga la
   conexión de video. La cámara conserva su número y su lugar al aire.

Si aun así sigue congelada, revisa que el celular esté **desbloqueado y con la app en
pantalla**: ningún navegador puede seguir filmando con la pantalla apagada o en otra app.

> Para probar sin subirlo todavía puedes servirlo en la laptop (`npx serve` o
> `python -m http.server`) y abrir `http://localhost:...` como director. Los celulares, en
> cambio, necesitan HTTPS, así que para ellos usa la versión de GitHub Pages.

### Control remoto (segundo dispositivo)

Además de las cámaras, puedes manejar el switcher desde **un celular o tablet** (por ejemplo,
para dirigir desde el escenario mientras la laptop queda con OBS):

1. En el director pulsa **📲 Invitar cámaras** y elige la pestaña **🎛 Control remoto**.
2. Escanea ese QR con el dispositivo que va a dirigir.
3. Verás las cámaras en miniatura (se actualizan ~2 veces por segundo) y qué está en PVW/PGM.
   **Toca** una cámara para mandarla a preview, **doble toque** para mandarla directo al aire,
   y usa los botones **CORTE** y **FUNDIDO**.

El enlace del control lleva una **clave secreta** distinta del código de sala: quien solo tiene
el QR de cámara no puede tomar el control. Si cierras la pestaña del director y abres una nueva,
la clave cambia y hay que volver a escanear el QR del control. Se pueden conectar varios controles
a la vez; la laptop sigue siendo el director principal (y la que se captura en OBS).

## 3. Transmitir a YouTube / Facebook con OBS

1. En el director pulsa **🪟 Ventana limpia**. Se abre una **ventana emergente** aparte que
   muestra solo el programa (con los fundidos), mientras sigues usando el switcher en la
   ventana principal. La primera vez el navegador puede bloquearla: permite las ventanas
   emergentes para el sitio (icono en la barra de direcciones) y vuelve a pulsar.
2. En OBS: **Fuentes → + → Captura de ventana** y elige la ventana
   **"Salida limpia · CÓDIGO"**. (En Windows, si se ve negro, cambia el *Método de captura*
   a *Windows 10 (1903 y superior)*.)
3. Para el audio: activa **🔊 Sonido** en la ventana principal del director y en OBS agrega
   **Captura de audio de aplicación** (Windows) eligiendo el navegador, o usa el audio del escritorio.
4. En OBS: **Ajustes → Emisión**, elige YouTube o Facebook Live, pega tu clave de transmisión
   y pulsa **Iniciar transmisión**.

Consejos para la ventana limpia:

- **No la minimices** (OBS no puede capturar ventanas minimizadas). Lo ideal es ponerla en un
  segundo monitor, o dejarla visible al lado. Si Chrome la deja de pintar cuando queda tapada
  por completo, muévela para que se vea al menos una parte.
- **Doble clic** sobre ella = pantalla completa (para mandarla a un **proyector**: arrástrala a la
  segunda pantalla y haz doble clic).
- Con la ventana limpia enfocada, los atajos **1–9, Espacio y F** siguen funcionando.
- Si recargas el director, la ventana queda abierta mostrando "Director desconectado";
  pulsa otra vez **🪟 Ventana limpia** y vuelve a mostrar el programa (OBS no se entera).

Si solo tienes un monitor y no quieres otra ventana, usa **🖥 Pantalla limpia** (tecla **L**):
pone el programa a pantalla completa en la misma ventana, y diriges con los atajos de teclado.

## 4. Limitaciones

- **Cantidad de cámaras:** cada celular envía hasta ~2,5 Mbps (720p30). Una WiFi doméstica
  normal aguanta bien **3–4 cámaras**; con un buen router de 5 GHz, 5–6. Más allá, el video
  empieza a congelarse. Conviene que la laptop esté cerca del router (o por cable).
- **Misma red vs. datos móviles:** en la misma WiFi el video va directo entre dispositivos.
  Si las cámaras usan **datos móviles (4G/5G)** o redes con firewall estricto (universidades,
  hoteles), muchas veces la conexión directa no es posible y **hace falta un servidor TURN**,
  que retransmite el video. Hay uno comentado en la sección `ICE_SERVERS` de `index.html`
  (puedes usar coturn propio o un servicio como Metered o Twilio).
- **Señalización pública:** se usa el servidor gratuito de PeerJS. Solo sirve para que los
  dispositivos se encuentren (el video no pasa por ahí), pero puede estar caído o lento.
- **Celular con pantalla apagada:** la app pide *Wake Lock* para que no se apague, pero si
  cambias de app o bloqueas el teléfono el navegador corta la cámara. Déjalo en la app,
  en horizontal y cargando.
- **Un director por sala:** si abres el director dos veces con el mismo código, el segundo
  queda esperando ("Sala ocupada") hasta que el primero se cierre.
- **Sin grabación ni mezcla de audio:** el audio de programa es el de la cámara al aire; la
  grabación y la emisión las hace OBS.

## Estructura del código

Todo está en `index.html`, comentado por secciones:

1. Configuración (prefijo de sala, tiempos, servidores ICE/TURN)
2. Utilidades generales
3. Arranque (el rol se elige con `?rol=dir|cam|ctl&sala=CODIGO`)
4. Pantalla de inicio
5. Director (conexión, multiview, monitores, corte/fundido, tally, salida limpia, atajos, controles remotos)
6. Cámara (captura, conexión y reintentos, tally, cambio de cámara con `replaceTrack`)
7. Control remoto (miniaturas, estado PVW/PGM y comandos por canal de datos)
