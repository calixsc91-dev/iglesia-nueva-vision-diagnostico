# IGLESIA NUEVA VISIÓN — DIAGNÓSTICO TÉCNICO INTEGRAL

Fecha: 17 de diciembre de 2026. Alcance: solo lectura. No se modificó código, no se desplegó, no se reinició ningún servicio, no se cambió configuración y no se tocó producción ni Preview. Evidencia tomada del código real: bot en la Dell por SSH de lectura, `iglesia3d.html` local y servido, y estado de procesos/conexiones en la Dell.

## Veredicto en una frase

Las repeticiones no nacen en la pantalla: nacen en el bot. `await client.start()` de TikTokLive 7.0.1 no bloquea, así que el bot crea un cliente nuevo completo cada ~5 segundos durante el LIVE sin desconectar el anterior, y cada comentario, regalo y follow se entrega N veces. A eso se suma que toda racha de regalo se emite dos veces por el barrendero de rachas, y que la página re-encola la bienvenida completa ante comentarios normales con palabras gatillo. Los dedupes v17/v17c/v24 protegen voz, moneda, campana y regalo por separado, pero ninguno puede contra eventos que llegan multiplicados desde el origen ni protege el job de presentación una vez terminado el anterior.

## A. Arquitectura real encontrada

- **Pantalla**: una sola página `iglesia3d.html` (3.444 líneas, 194.017 bytes) con Three.js, servida desde Cloudflare Pages preview. Se carga en la fuente Link de TikTok LIVE Studio en la Dell.
- **Bot**: Python 3.11.9 en la Dell (`C:\Users\calix\ArenaDeLocos\bot.py`, 700 líneas), TikTokLive 7.0.1, websockets 17.4. Tarea programada `ArenaDeLocosBot` (Running, reinicio 999 veces cada 1 min) más watchdog `ArenaDeLocosBotWatchdog` cada 5 min.
- **Puente**: WebSocket `ws://127.0.0.1:8765` solo loopback. El bot emite eventos `comment/gift/follow/like/join/status/hello`; la página es cliente.
- **Voz**: la página hace POST a un Worker propio (`leon-cerebro…/leon/voz`) que devuelve audio; el nombre Aura-2 no aparece en el HTML, lo decide el servidor.
- **Música**: 22 alabanzas cantadas MP3 en la misma página, dos decks de audio reusados con crossfade.
- **Divergencia Dell vs local**: no son el mismo `bot.py`. La Dell va adelante en alias `doughnut→donut` y en `_close_client()`; la copia local no tiene ninguno de los dos. La config también difiere: en la Dell la clave de firma está presente y la URL de firma ausente; en local al revés. Valores no se reproducen.
- **Estado en el snapshot (~16:56 ET)**: un solo proceso python (PID 20948 desde 14:13), puerto 8765 en Listen solo en 127.0.0.1, ningún cliente WebSocket conectado, CloseWait 0, cero conexiones externas: en ese momento no estaba conectado a TikTok. Los logs del proceso actual no se persisten (`bot.log` es del 14-dic; la tarea no redirige stdout).

## B. Archivos involucrados

- Dell: `C:\Users\calix\ArenaDeLocos\bot.py`, `config.json`, tarea `ArenaDeLocosBot`, `watchdog-bot.ps1`, `bot.log` (viejo).
- Local: `~/workspace/tiktok-live-arena/bot.py` (683 líneas, atrasado respecto a la Dell), `requirements.txt`.
- Página: `~/workspace/calixconnect-rediseno/iglesia3d/iglesia3d.html`, `three.min.js`, carpetas `himnos/`, `musica-pixabay/`, `sfx/`, caras del altar.
- Librería: TikTokLive 7.0.1 (`client/client.py`, `proto_events.py`) instalada en la Dell.

## C. Diagrama del flujo de comentarios

```
TikTok LIVE
→ cliente(s) TikTokLive en la Dell  [BUG: se acumulan, ver G1]
→ listener CommentEvent (bot.py:360)  sin dedupe, sin id
→ cola de prioridad Python (prioridad 0, sin límite)
→ worker único → broadcast WS 127.0.0.1:8765  sin ack ni replay
→ connect/onmessage (iglesia3d.html:3162)  try/catch silencioso
→ isDuplicate:2751  [comentario sin event_id NO se deduplica]
→ ensureUser:1962  identidad = id||handle||name  [identidad partida, G5]
→ preproceso: instrumento/categoría/comando/canción (:3120-3128)
→ decisión entrada (:3129-3131)  [palabra gatillo re-encola bienvenida, G4]
→ avatar+silla instantáneos (ensureInside:2019) + cola presentación
→ presentación uno por uno (pumpQueue:2087): moneda → ujier → frente → pantalla/versículo → regreso
→ en paralelo: voz (enqueueSpeech:2542, dedupe v24 600 s) y comando libre (enqueueMove:2825)
```

## D. Diagrama del flujo de bienvenidas

```
Comentario o follow o perfume
→ enqueueEntry:2045  (fusiona si ya hay job; excepción fase return)
→ ensureInside: campana join una vez por objeto-usuario, feed «entró»
→ cola (máx 240, descarte silencioso sin reintento)
→ pumpQueue capacidad 1 (2-3 ujieres de preparación con cola grande)
→ triggerCoin:1667 moneda dorada + bigbell (dedupe persona+subtítulo 60 s)
→ ujier busca a la persona → camina al frente
→ startScreenIfReady:2143 pantalla: prioridad→versículo / primera vez→oración de recibimiento / ya recibido→versículo
→ regreso a la silla, received=true
```

La bienvenida se repite a alguien ya dentro por: palabra gatillo en comentario normal, identidad partida, reciclaje al llegar a 56 avatares, `received` aún falso, perfume por diseño, fase `return`, poda de usuarios >240 y follow tras desalojo. Detalle en G4-G6.

## E. Diagrama del flujo de regalos

```
TikTok LIVE
→ GiftEvent (bot.py:369): gift_id, repeat_count, combo_count (capturado y tirado),
  streaking, repeat_end, diamonds unitarios
→ gift_event (bot.py:225): racha intermedia actualiza slot; final encola total
  [BUG: el slot no se borra y el barrendero re-emite a los ~3 s, G2]
→ cola prioridad 0 → broadcast WS sin id
→ onEvent:3146 normaliza gift/count/diamonds/power (power nunca se usa; streak no se lee)
→ giftKind:2718 identifica por substring del nombre; si no, por diamantes; si no, dance
→ onGift:2985 cooldown v17 persona+kind (14 s grandes, 5 s resto)
→ celebración inmediata: flotación, prop visible, banner, flash/moneda, cámara
→ acción: enqueueMove / instrumento / testimonio / perfume→prioridad / galaxia-león-ballena al escenario
→ movePlan:2765 ruta y duración → arriveMove efectos → finishMove regreso
```

Tabla de correspondencias real (`giftKind:2722-2745`, gana el alias evaluado antes): whale/ballena→sermón 600 s; universe/universo→universo; galaxy/galaxia→cantar en escenario; lion/leon→altar con melena; castle/castillo y crown/corona→altar arrodillado; microphone→canta en silla; hat/cap/gorra→salto en silla; star/estrella→testimonio LED; perfume→prioridad al frente con versículo; doughnut/donut/dona/rosquilla→altar; heart/corazon→instrumento (el escrito antes o piano por defecto); tiktok→lucecita; rose/rosa→danza en pasillo con rosa en mano. Sin alias: por diamantes (≥5000 universo, ≥1000 galaxia, ≥500 castillo, ≥200 corona, ≥100 micrófono, ≥50 estrella, ≥30 dona, ≥10 sombrero, ≥5 lucecita) y si no, danza disfrazada de rosa. No hay alias de regalo para piano/guitarra/batería: un regalo «Piano» cae por diamantes o en danza.

## F. Diagrama del flujo de audio

```
CARGA: startAudio → playHymnDeck → ¿autoplay bloqueado? botón «Activar alabanzas» grande
       watchdog cada 1 s reintenta a los 3 s; pista atascada 7 s → siguiente
MÚSICA: 2 decks reusados, crossfade; volumen = 0.468 × duck (0.18 voz / 0.45 suave / 1)
VOZ: comentario → enqueueSpeech (dedupe 600 s, cola ≤8, caduca 40 s)
     → pumpSpeech 1 a la vez → POST Worker voz → Audio único, loop=false
     → onplaying baja música al 18% → al terminar vuelve en 0,3 s
EFECTOS: sfx por llamada, máx 3, familia campanas cooldown global 5 s, watchdog corta >7 s
NOTAS: instrumento, máx 4 rastreadas
```

Sin AudioContext ni speechSynthesis: todo es HTMLAudioElement. Cuatro sitios de creación de Audio en total.

## G. Causas raíz confirmadas

**G1. Clientes TikTok acumulados (la causa madre de las repeticiones).** `run_live_forever` (bot.py:408-491) crea un cliente nuevo por iteración y hace `await client.start()` (L462) creyendo que bloquea hasta desconectar. En TikTokLive 7.0.1 `start()` crea la tarea WebSocket y devuelve enseguida; el método bloqueante es `connect()`, que el bot no usa. El bot duerme 5 s y crea otro cliente completo con sus 8 listeners mientras el anterior sigue conectado emitiendo al mismo hub. En un LIVE se acumula un cliente cada ~5 s más latencia, y cada evento se entrega N veces, creciendo. `_close_client` no lo salva: `client.close()` cierra el pool httpx (por eso desaparecieron los CLOSE_WAIT) pero el cierre del WebSocket lanza `RuntimeError: event loop already running` y se traga con `except: pass`; el WS de TikTok nunca se desconecta. Sin guarda de cliente único ni token de generación, los eventos de clientes viejos se aceptan para siempre. Cada cliente nuevo además procesa los eventos iniciales de la sala. Esto explica voz repetida, bienvenidas repetidas, ciclos sin eventos nuevos y regalos inconsistentes: todo llega multiplicado y los dedupes de la página absorben solo parte.

**G2. Toda racha de regalo se emite dos veces.** En la librería real `streaking` y `repeat_end` son excluyentes, así que la rama de cierre dentro de `gift_event` (bot.py:238-246) es código muerto. El evento final encola el total una vez, pero nadie borra el slot de la racha y el `streak_sweeper` lo re-emite ~3 s después. Si la racha se pausa >3 s a mitad: parcial + total. El selftest enmascara el bug porque simula `streaking=True` y `repeat_end=1` a la vez, combinación imposible desde la librería.

**G3. Sin identificadores de evento en ningún tramo.** El bot descarta id de mensaje, order_id, group_id y timestamps que GiftEvent sí trae, y no genera id propio. Sin id no hay dedupe posible ni en el bot ni en la pantalla: un duplicado es indistinguible de un evento nuevo legítimo. En la página, `isDuplicate` solo actúa con `event_id` o huella de gift sin id de 1,2 s; comentario sin id pasa siempre.

**G4. Bienvenida re-encolada por palabras gatillo.** Estando dentro y ya recibido, cualquier comentario con categoría (fe/fuerza/paz/amor/sanidad/esperanza) o substring `versiculo|palabra|otra|bendicion|amen|frente` re-encola la presentación completa (onEvent:3130-3131). Sin límites de palabra: «feliz» matchea fe, «amanece» matchea amor, «otra vez» y «al frente» disparan. Un comentario normal puede re-bienvenir.

**G5. Identidad de una sola clave en la página.** `ensureUser` clavea por `id||handle||name` sin cruce. Si el bot manda una vez id numérico y otra sec_uid, nace un usuario nuevo: avatar nuevo, silla nueva, oración de recibimiento otra vez. La voz v24 sí cruza identidades; la entrada no. En el bot, `norm_user` manda id o sec_uid o «anon» compartido por todos los anónimos.

**G6. Reciclaje y poda fuerzan re-entrada.** Con 56 avatares se desaloja al sentado más viejo; al comentar de nuevo entra presentación completa. Con >240 usuarios se podan los no-inside perdiendo flags: bienvenida de primera vez otra vez, con oración y campana.

**G7. Regalos identificados por substring con falsos positivos en español.** Sin límites de palabra: «donación» y «doña»→dona, «rosario»→rosa, «camaleón»→león, «million»→león, «capital»→sombrero, «cosmic»→micrófono. Colisiones por orden: «TikTok Rose»→lucecita, «Rose Heart»→corazón. El nombre manda sobre los diamantes: una rosa de 1000 diamantes es danza tamaño 1. Desconocido de <5 diamantes se anuncia como rosa sin dejar rastro; no hay log de desconocidos. El streak en la página no existe: count creciente pasa el dedupe de 1,2 s y lo bloquea el cooldown sin sumar cantidad ni duración.

**G8. WebSocket sin ack, sin replay, sin identidad de cliente.** Si no hay pantalla conectada, el evento se pierde para siempre aunque el worker lo saque de la cola. Al reconectar solo llega `hello`, sin estado de LIVE ni historial. Dos pestañas o un socket zombie reciben todo duplicado. Entrada `inject` sin autenticación en loopback: cualquier proceso local puede inyectar eventos, incluidos regalos.

**G9. Cola Python sin límite y con inanición.** Prioridad estricta: con flujo continuo de comentarios/regalos, joins y likes pueden esperar indefinidamente. Nada caduca: un comentario viejo se entrega tarde igual. Un cliente WS lento bloquea al único worker sin timeout. Likes con cola >60 se descartan en silencio. La fiebre se emite saltándose la cola.

**G10. Audio: tres grietas v25 confirmadas en código.** (a) El duck se pone en `onloadedmetadata` antes de confirmar que la voz suena: duck sin voz acotado ~1,5 s si autoplay bloquea. (b) Instrumentos bajan la música 24 s truncados a 10 y luego vuelve a pleno aunque el acto sigue; escritores de duck sobreescriben en vez de tomar el máximo, pueden acortar. (c) Callar la voz no corta el duck ni cierra el globo; Silencio no para la voz en curso. Además: precarga del siguiente himno corta el crossfade a mitad; dos pedidos «ahora» voltean el deck dos veces; errores de pista encolan avances que saltan himnos; tras 3 errores el watchdog reintenta el mismo deck roto para siempre; notas de instrumento >4 s siguen sonando fuera del tope; campana bloqueada por autoplay consume su cooldown igual.

**G11. Voz: huella marcada al encolar.** Si el job caduca en cola (>40 s) o se descarta por no estar dentro, ese mensaje no se puede repetir en 10 min aunque nunca se leyó. Dos personas con el mismo nombre visible y mismo texto se bloquean entre sí. Si entra sin audio, el globo sale sin voz y no se reintenta al activar audio a mitad de globo.

**G12. Página: fugas y huecos menores confirmados.** Sin timeout de conexión WS: socket colgado en CONNECTING no reconecta nunca. Recuperación de contexto WebGL deja el renderer viejo sin dispose: recuperaciones repetidas pueden agotar contextos. Reciclaje de avatar no excluye a quien está hablando ni con movimientos pendientes. Silla asignada por módulo aunque esté ocupada si no hay libre. Excepción en un evento se traga en silencio sin log.

## H. Problemas sospechosos que necesitan pruebas

- Cuántos clientes acumulados había realmente en los LIVE malos: no hay logs persistidos en la Dell para probarlo a posteriori; se infiere del código y del crecimiento de repeticiones durante el LIVE.
- Si TikTok/Euler aplicó rate-limit de firma por el martilleo de `is_live`+firma cada ~5 s: plausible, sin evidencia registrada.
- Si alguna vez hubo dos fuentes Link/pestañas en LIVE Studio recibiendo duplicado: el snapshot no lo muestra; la página no puede distinguirlo.
- Que el Worker de voz sea Aura-2 y su latencia real: no verificable desde el HTML.
- three.min.js y MP3 servidos: solo se verificó el HTML byte a byte.

## I. Correcciones recomendadas (no ejecutadas)

1. Bot: un solo cliente TikTok. Usar `await client.connect()` o esperar la tarea que devuelve `start()`; desconexión explícita con `await client.disconnect(close_client=True)` en vez de `close()`; guarda de generación para ignorar eventos de clientes viejos; backoff con jitter; distinguir error de red de «en vivo» antes de `start()`.
2. Bot: cerrar la racha en el evento final borrando el slot; barrendero solo como rescate; corregir el selftest con la combinación real de la librería.
3. Bot y página: id de evento de principio a fin (id de mensaje de TikTok o seq propio) con dedupe en ambos lados y replay corto al reconectar pantalla; ack o al menos seq para detectar huecos.
4. Página: identidad cruzada id/handle/nombre también para entrada, como ya hace la voz; bienvenida completa una sola vez por persona y sesión salvo perfume o pedido explícito con límites de palabra; gatillos con `\b`.
5. Regalos: tabla por gift_id oficial con alias exactos, no substring; log de desconocidos; sumar streak en vez de descartarlo; diamantes totales = unitario × count donde se acumulen.
6. Audio: duck solo en `onplaying`; cortar duck y voz al callar/silenciar; escritores de duck con máximo; nota pausada en su timeout; cooldown de campana solo si el play tuvo éxito; guarda de deck en errores de himno.
7. Observabilidad: persistir logs del bot en la Dell con rotación; contador de clientes TikTok activos y de eventos duplicados bloqueados visible en consola.

## J. Riesgos de modificar cada componente

- Bot: es el cambio de mayor impacto y mayor riesgo si se hace en caliente; un cliente único mal cerrado deja el LIVE sin eventos. Hacerlo fuera de LIVE y probar con LIVE de prueba.
- Dedupe con id: si el id de TikTok no es estable entre reconexiones, un dedupe agresivo puede comer regalos legítimos; ventana corta y clave compuesta.
- Bienvenida una sola vez: puede sentirse fría si alguien vuelve tras horas; decidir ventana por sesión.
- Tabla gift_id: ids pueden variar por región/cuenta; mantener alias exactos como respaldo.
- Audio: tocar ducking sin banco de ráfaga repite el fallo v24→v25; verificar con mensajes seguidos y sin gesto.

## K. Pruebas necesarias

- Banco bot: simular LIVE con un solo cliente y contar callbacks por evento; racha streakable completa y con pausa >3 s, una sola emisión con total correcto.
- Banco página ×2: mismo comentario ×20 con variantes = 1 bienvenida, 1 voz; comentario con «amén/feliz/otra vez» ya dentro = sin re-bienvenida; identidad id↔sec_uid = mismo avatar; 56+ personas sin duplicar silla; regalos rosa/Doughnut/perfume/corazón-instrumento/galaxia/león/ballena y desconocidos con log.
- Audio ×2: sin gesto, con gesto, ráfaga de mensajes, callar a mitad, pista rota.
- LIVE real de prueba corto con conteo: comentarios y regalos conocidos desde otra cuenta, verificar una sola reacción por evento y clientes TikTok activos = 1 en la Dell.

## L. Estado de v25 y producción

- v25 servido byte a byte igual al local: md5 `1c111754…`, 194.017 bytes, HTTP 200 en el link preview `v=20261217-25`. Watchdog de música, ducking 18% con tope y botón Activar están integrados, con las grietas G10.
- Producción calixconnect.com no fue tocada en esta auditoría ni por v25; el juego vive en preview.
- Bot Dell corriendo en snapshot, sin cliente de pantalla conectado y sin conexión a TikTok en ese momento; watchdog OK, CloseWait 0.

## M. Evidencias

- Dell por SSH de lectura: `bot.py` 29.693 B/700 líneas modificado 16-dic 01:38, tarea Running desde 17-dic 14:13, PID 20948, 8765 Listen loopback, CloseWait 0, TikTokLive 7.0.1, websockets 17.4, Python 3.11.9, config con clave presente (valor no reproducido), `bot.log` del 14-dic.
- Página: 3.444 líneas; funciones y líneas citadas en cada hallazgo; md5 local = servido.
- Librería: `start()` no bloqueante y `streaking`/`repeat_end` excluyentes verificados en el código instalado de TikTokLive 7.0.1.

## Cierre

Diagnóstico entregado sin modificar nada. Se detiene aquí en espera de revisión de ChatGPT antes de ejecutar cambios.
