# sunrise — Decisiones y lo aprendido

Este archivo guarda **por qué** las cosas son como son, cuando el motivo no cabe
en el código ni en una invariante. [SPECS.md](SPECS.md) dice qué existe y cómo
funciona; acá está lo que se descartó, lo que se midió y lo que se pagó caro.

Está organizado **por tema y no por ítem**, porque nadie busca una decisión por su
número. Salió de podar `ROADMAP.md`, que llegó a tener 2600 líneas de las cuales
2560 describían trabajo terminado. Ese archivo ya no existe (§12); **el relato
completo de cada ítem `Mej.N`, con su commit, sigue en
`git log -p -- docs/ROADMAP.md`**.

Una advertencia de lectura: varias de estas decisiones se tomaron **después** de
que la alternativa obvia fallara. Si algo acá se ve retorcido, lo más probable es
que la versión derecha esté descrita justo al lado, con el motivo por el que no
sirvió.

---

## 1. Tiempo: cómo se atribuye y por qué duele

**El tiempo se atribuye por `started_at`, y mover una tarea de semana no cambia
sus horas.** Son dos preguntas distintas —cuándo lo planificaste y cuándo lo
trabajaste— y la asimetría es correcta, no un bug.

**Cruzar la frontera del día se hace en un solo lugar, y los tres casos importan.**
`repo::local_midnight` es el único que convierte una medianoche local a UTC, y
existe porque cada copia de ese cálculo se olvidaba de un caso distinto:

| Caso | Cuándo | `single()` | `earliest()` |
|---|---|---|---|
| `Single` | el 99% de los días | ✅ | ✅ |
| `Ambiguous` | salto de **otoño**: la medianoche ocurre dos veces (Santiago 2026-04-05, 2027-04-04) | ❌ `None` | ✅ la primera |
| `None` | la medianoche **no existe** (Africa/Cairo, America/Asuncion…) | ❌ | ❌ |

**`earliest()` no rescata el caso `None`**, y creer que sí es el error que estaba
escrito en un comentario del código: sobre `None` no hay ninguna candidata que
ordenar. `start_of_today` y `utc_range_of_day` usaban `.single()` pelado, y el día
del salto de otoño la primera caía a `Utc::now()` —"hoy empezó ahora", el taxímetro
en cero todo el día— y la segunda devolvía un rango vacío, con el rail en blanco.
Medido sobre el código original: `utc_range_of_day("2026-04-05")` devolvía `("", "")`.

Y una trampa aparte que salió al arreglarlo: **el cierre del rango es la medianoche
del día siguiente, no `inicio + 24 h`.** Un día local con salto dura 23 o 25 horas.

**Las dos fuentes de tzdata no coinciden, y eso importa al elegir el lente.** La del
sistema (vía `chrono::Local`) y la que trae `chrono_tz` **discrepan sobre Chile, en
los dos saltos y en direcciones opuestas**: para el sistema la medianoche del
2026-04-05 es ambigua y la del 2026-09-06 es única; para `chrono_tz` es al revés.
O sea que pasar de `Local` a `chrono_tz::Tz` cambia cuál es la autoritativa, y el
caso `None` pasó de imposible a alcanzable. Es la razón por la que el helper cubre
los tres casos y no solo los dos que hoy se ven en Santiago.

**Un ajuste manual se acredita al día de la tarea, no al día en que lo escribes.**
Si el lunes corriges las horas de una reunión del sábado, ese tiempo es del
sábado. Tres decisiones adentro:

- **Con la hora de la tarea si la tiene, mediodía si no.** Lo primero es por el
  caso que lo motiva —una reunión—: así el bloque cae en el rail donde ocurrió. Y
  **mediodía y no medianoche** porque la medianoche es justo la hora que los saltos
  de horario ensucian: en Santiago la del salto de otoño ocurre **dos veces**, y en
  otras zonas —alcanzables desde que la zona es un ajuste— directamente **no
  existe**. El mediodía existe una sola vez todos los días del año.

  *(Este bullet decía "en el salto de primavera la medianoche local no existe" a
  secas, y medido resultó falso para Santiago: su salto de primavera ocurre
  exactamente **a** las 00:00, así que 00:00:00 existe —es el instante del salto— y
  lo que no existe es de 00:00:01 a 00:59:59. La elección del mediodía era correcta;
  el motivo escrito, no.)*
- **El mediodía sirve para contar el día, no para dibujar una hora**, y confundir
  las dos cosas costó un rail ilegible: cinco tareas corregidas el mismo día
  salían apiladas a las 12:00 en carriles de treinta píxeles, y una trabajada a
  las 15:41 y corregida después se dibujaba a las 12:00 porque el sello es más
  temprano que la corrida. La salida **no** fue cambiar el sello —eso rompe la
  atribución del día, que es justo lo que Mej.14 vino a arreglar— sino que
  `day_work` distinga: `tracked_at` mira solo las corridas del taxímetro y viene
  `null` si el día fue solo ajustes. Se descartó dibujarlos igual con otro estilo
  ("trabajado, sin hora"): sigue ocupando una hora que no ocurrió, que era el
  problema. El total nunca estuvo en juego, porque el cierre y el rollup agrupan
  por día.
- **Una tarea futura se acredita a hoy.** Mañana no se trabajó, y fechar ahí
  dejaría horas "trabajadas" adelante del reloj sumando en un rollup futuro.
- **La consecuencia se aceptó en vez de esquivarla**: un ajuste fechado en otro
  día **sale del contador del taxímetro**, que mide solo hoy. Es lo correcto —ese
  contador es la sesión de hoy— pero antes aparecía ahí, así que hay un test que
  lo fija para que nadie lo "arregle" de vuelta.

**Un recorte de tiempo se reparte entre los días trabajados, no se descuenta de
uno solo.** El caso que lo destapó: un timer olvidado que cruzó la medianoche
dejó 14h el domingo y 10h el lunes; al bajar el total a 3 horas, la única fila de
−21h fechada el domingo dejaba ese día en −7h y el lunes seguía mostrando 10h. La
semana decía 15h 15m con una tarea de 3 horas adentro.

Lo peor no era el número: **nada fallaba**. El total de la tarea cuadraba, ningún
test estaba rojo, y el piso en 0 del lector dibujaba barras correctas mientras
escondía que el reparto estaba roto. **Un piso que corrige el síntoma en el lector
es un lugar cómodo para que se esconda un error de escritura.**

El orden del reparto no está en los datos —un timer olvidado no deja evidencia de
qué horas fueron reales—, así que se eligió con los números de las dos
alternativas a la vista: primero el día de la tarea (coherente con la regla de
arriba, deja la card y el rollup diciendo lo mismo), después del más reciente al
más viejo. Drenar al revés dejaba las 3 horas de la tarea en el día *anterior*,
con la card mostrando un tiempo que su propio día no reconocía.

**El sobrante se descarta.** Si el recorte supera todo lo repartido, escribirlo
igual "para que la suma cierre" es literalmente el bug de nuevo: una fila negativa
que ningún día puede respaldar.

**No hay migración para el historial ya torcido**, ni acá ni en el ajuste manual.
Se podría deducir qué filas viejas son ajustes (`started_at = ended_at`), pero
reescribir historial sobre una deducción es justo lo que se equivoca en silencio, y
el dato correcto —a qué día quisiste acreditarlo— no está en ninguna parte.

**I4 dejó de ser "un solo timer" y pasó a ser "un timer abierto por tarea"
(#18).** La regla vieja era cómoda —un solo número en el taxímetro, una sola
campana, un `LIMIT 1`— y no se cambió por elegancia: con agentes trabajando en
paralelo en proyectos distintos, cada tarea tiene que acumular **su** tiempo
completo, y con un solo timer había que elegir a cuál mentirle. Partir el reloj
entre las que corren (cada una se lleva una fracción) se descartó por lo mismo:
el número que importa es cuánto estuvo corriendo cada una, y el paralelismo se
mide aparte (#22: tiempo en tareas ÷ jornada), no restándoselo a las tareas.

Lo que se conservó, a propósito:

- **El play de siempre sigue pausando todo.** Es el gesto de "entro a una
  reunión", y el que lo usa no tiene por qué saber que existe el paralelo. El
  paralelo es un botón aparte (#20), nunca el default.
- **La regla vive en la base, no en `start_timer`.** Un índice único parcial
  (`time_entries(task_id) WHERE ended_at IS NULL`) impide dos abiertas en la misma
  tarea. Con un solo escritor el chequeo en Rust alcanzaba; el MCP (#23) es otro
  proceso, y `INSERT OR IGNORE` contra el índice es lo único que no tiene carrera.
- **I1, I3 e I5 no cambian, y viven en un solo lugar.** Cerrar una entrada
  —acumular y partir por día— pasó a `close_entry`, que comparten `stop_timer` y
  `stop_all_timers`. Completar sigue deteniendo el timer, pero solo el de esa
  tarea.
- **`active` y `elapsed` siguen en el store como el primero de la lista.** Las
  vistas que muestran un solo timer no cambiaron, y por eso el orden de
  `get_active_timers` (del más antiguo al más nuevo) es contrato.

**La migración 18 borra las filas abiertas de más.** Con la regla vieja no debería
haber ninguna, pero `get_active_timer` miraba solo la última, así que una de más
era invisible. El índice habría abortado la migración —y la app no arrancaba—, y la
lista nueva las habría mostrado corriendo con semanas encima. Se borran sin tocar
`actual_seconds`: nunca se contaron ni se vieron. Cerrarlas con su duración
inventaría horas, y cerrarlas en cero —la primera versión— tampoco es neutro: una
fila con `started_at = ended_at` es la forma de un ajuste manual, y aparece como un
día en 0:00, como una fila del rollup y, en una reunión de calendario, le quita su
duración de evento (Regla 3).

**La corrida en curso pasó a ser por tarea en todas partes, no solo en el store.**
El rail y el Shutdown recibían un número —la corrida del único timer— y se lo
sumaban a la fila `running`. Con dos timers, la segunda tarea crecía con la corrida
de la primera y el día sumaba una sola. Ahora reciben `RunningSeconds`: un número
sigue valiendo (un timer, tests puros), y `useDayWork` pasa `runTotalOf`.

**Las escrituras del timer son atómicas, y con `BEGIN IMMEDIATE`.** Con un timer
eran dos escrituras seguidas; el play clásico ahora encadena un cierre por timer
abierto (tres escrituras cada uno) más la reapertura y el alta, y el MCP va a
llamarlo desde otro proceso. La primera versión usó solo `SAVEPOINT`, y fuera de una
transacción eso abre una **diferida**: lee, y al escribir falla con
`SQLITE_BUSY_SNAPSHOT` si el otro proceso confirmó en el medio —un error que el
`busy_timeout` no reintenta—. `IMMEDIATE` toma el lock antes de leer, y la espera
vuelve a caer en el `busy_timeout`. Dentro de una transacción ajena sigue siendo
`SAVEPOINT`, que anida (`set_task_status` → `stop_timer`).

**Dos campanas en el mismo instante suenan una vez.** Cada tarea anota su promesa
(`bell_rung_for`) y la notificación sale por tarea, pero la campanada es una: dos
superpuestas se oyen como un solo sonido reventado, igual que la campana con su
propio aviso.

**El play en paralelo es un botón partido, no un menú ni un modificador (#20).**
`PlayControls` dibuja el play de siempre y, pegado a su derecha, un `ListPlus` del
mismo alto con el borde compartido. Un menú escondería el gesto detrás de un click
de más, y una tecla modificadora (⌥-click) no se descubre nunca; el botón partido
deja el clásico intacto —sigue siendo el de la izquierda, del mismo tamaño— y el
paralelo a la vista, pero como el secundario: un poco más angosto. **Si la tarea
corre, solo se ve la pausa**: los dos plays no harían nada sobre ella (`start_timer`
es no-op si ya corre), y dos botones muertos al lado de la pausa la esconderían. El
componente es **uno solo** en la card, Today y el detalle (y Focus, #21), y lee el
timer él mismo: con cada vista armando su play, dos vistas podían discrepar sobre si
una tarea corre.

**Desde el detalle, el paralelo no lleva a Focus.** El play clásico cierra el modal
y navega, porque es "paso a trabajar en esto". El paralelo se queda en el detalle
(que pasa a mostrar la pausa): Focus muestra la más antigua de las que corren, y un
play en paralelo no la mueve, así que navegar llevaba a **otra** tarea. Con
Focus en columnas (#21) navegar ya llevaría a la correcta, pero **se mantiene**:
el paralelo es "sumar esto sin dejar lo que estoy haciendo", y llevarte a Focus
sería justamente dejarlo. El clásico sí navega.

### Jornada y paralelismo (#22)

Con timers en paralelo, "trabajado" deja de ser horas de reloj: dos agentes
corriendo de 9 a 12 suman seis horas en tareas en una mañana de tres. Se decidió
que **cada tarea cuente su tiempo completo** —es lo que se le dedicó a cada una— y
agregar dos números al lado en vez de cambiar ése: la **jornada** (las horas de
reloj con al menos un timer o una reunión, uniendo lo que se solapa) y el
**paralelismo**.

**La jornada no cuenta los ajustes manuales.** Un ajuste es una fila con
`ended_at = started_at`, sellada al mediodía del día de la tarea: atribuye el día,
pero no dice a qué hora se trabajó, así que no tiene reloj que unir. Es el mismo
corte que `day_work.tracked_at` (Mej.29). Contarlo de alguna forma —como un tramo
inventado al mediodía, o sumándolo a la jornada— inventaría horas de reloj, y un
tramo inventado encima de una corrida real inventaría además paralelismo.

**Por eso el paralelismo es reloj sumado ÷ jornada, y no tiempo en tareas ÷
jornada** como lo decía la issue. El tiempo en tareas incluye los ajustes: un día
con una hora de timer y tres de ajuste daría "×4" sin que nada haya corrido a la
vez, y un día solo con ajustes dividiría por cero. Los dos lados de la razón salen
de los mismos tramos (`clocked_seconds` y `span_seconds`), y el número que se
muestra como "en tareas" sigue siendo el de siempre. Consecuencia aceptada: con
ajustes, "en tareas ÷ jornada" no da el "×" que se ve, y está bien — responden
preguntas distintas.

**Sale solo si hay paralelismo de verdad** (desde ×1,05, que ya se lee "×1,1").
Sin eso, ni la jornada ni el "×" aparecen y las vistas se ven como antes: un par de
minutos de solape al cambiar de tarea no es trabajar en paralelo, y la jornada sin
paralelismo es el mismo número que "trabajado" con otro nombre.

**Campos y no comando.** La jornada viaja en `LogDay`, `RollupDay` y
`WeeklyRollup`, y se calcula en la **misma pasada** de `work_by_day`: un comando
aparte habría sido una segunda consulta del trabajo, y la Regla 3 ya estaba escrita
dos veces (el respaldo de las reuniones).

**La jornada se recorta al día; el tiempo en tareas se atribuye por el inicio.**
Son reloj y contabilidad: un timer que quedó abierto desde anoche ocupa las horas
de hoy aunque su fila sea de ayer (Regla 2). Para traer esas corridas, la consulta
de `work_by_day` se ensanchó a las abiertas de antes del rango, y la de reuniones a
las que empezaron antes y lo cruzan: entran al reloj pero no a las filas. Sin eso el
mismo día tenía dos jornadas —la del shutdown, que pide un día, y la de la
bitácora, que pide treinta—. Borde aceptado: un timer olvidado abierto hace días
llena de 24 h la jornada de cada día hasta que se pare; es reloj de verdad, y lo
que corrige el dato es pararlo, no esconderlo. Y **recortarlo a mano no achica la
jornada**: el recorte es un ajuste, sin hora, y la corrida sigue entera en el reloj.
Descontarlo obligaría a inventarle una hora al recorte; queda como borde conocido. **Una reunión en curso cuenta entera** en la jornada, igual
que en tareas: la Regla 3 le acredita la duración completa apenas empieza, y
cortarla en `now` dejaba un paralelismo que no hubo.

**Hoy, la jornada avanza con el taxímetro** (`liveClock`): Rust la calcula hasta
la consulta y el tiempo en tareas sigue subiendo. Se avanzan **los dos** lados —un
segundo de jornada y un segundo por timer abierto de reloj—, porque mover uno solo
hacía crecer el "×" con el tiempo sin que nada cambiara. Borde aceptado: durante
una reunión en curso con un timer se suma de más el rato solapado, hasta la
siguiente recarga.

---

### Focus en columnas: se mira qué corre, no qué botón se apretó (#21)

Con varios timers, Focus muestra una columna por tarea. La primera idea fue
decidir las columnas por botón: la pausa de una columna la "fija" y el play
clásico de una columna limpia las demás. Se descartó porque **hay más de un
lugar que pausa o arranca**: el taxímetro, la card de la semana, el play
compartido de #20. Con esa idea, cada uno tendría que avisarle a Focus, y el que
no avisa deja columnas fantasma. La regla quedó en `nextColumns`, que solo mira
el estado: **si arrancó una y no sigue ninguna de las que corrían, fue un play
clásico y queda esa; en cualquier otro caso se conservan todas.** La primera
versión reiniciaba con "no sigue ninguna" a secas, y completar la única que
corría se llevaba las columnas en pausa.

Lo que la regla no puede ver: **con todas las columnas en pausa, un play en
paralelo y uno clásico se ven iguales** (arranca una, no sigue ninguna).
Distinguirlos desde el store pediría exponer el modo del último play solo para
esto. Se resolvió en la vista: el click en el play en paralelo de Focus se anota
en fase de captura, antes de que el store cambie. El `onStart` de `PlayControls`
no sirve, porque llega tarde. Desde otra vista, el caso sigue dejando solo esa.

Esa regla trae una consecuencia buscada: **se cuentan columnas, no timers**. Con
dos columnas y una en pausa corre un solo timer, y Focus sigue en columnas.
Volver a una tarea apenas pausas haría desaparecer la columna bajo el cursor.

**La trampa que lo costó:** el efecto guardaba "lo que corría antes" en una
ref, la actualizaba y después llamaba `setColumns(prev => …)` leyéndola adentro.
Pero el updater corre en el render siguiente, cuando la ref ya apunta a lo de
ahora, así que todo parecía "seguir corriendo" y el play clásico dejaba todas
las columnas. Lo detectó el test RTL del play clásico, no el unitario de
`nextColumns`. Hay que leer la ref antes de llamar al `set`.

## 2. Lo que depende del reloj va en Rust

Es la invariante I6, y se aprendió dos veces con el mismo síntoma.

**La campana del estimado no sonaba con la ventana tapada.** La decisión vivía en
el `tick` de un webview, y **un webview que no se ve no corre sus timers**: macOS
los estrangula. Peor: la ventana con permiso para sonar era justamente la que se
tapa, y la que estaba a la vista contando bien era la que no podía.

Y los cinco minutos de retraso que reportó el dev tampoco eran casualidad: su feed
de calendario tiene `poll_minutes = 5`, y cada pulso el poller emite un evento
**desde afuera** del webview que despierta la página y deja correr el tick
congelado. La campana no esperó cinco minutos: esperó a que algo despertara la
ventana.

**El respaldo automático repitió el caso** —programado a las 00:22, el zip salió a
las 00:27— y fue el que dejó de convertir I6 en una anécdota. Con dos casos
medidos, lo que queda en el front por "necesita una ventana" hay que justificarlo,
no heredarlo.

Dos matices del arreglo que valen:

- **La campana duerme hasta el momento calculado, pero el momento no es la
  decisión.** Cada vuelta relee la base. Un `sleep` de una sola vez habría que
  invalidarlo al editar el estimado, al ajustar tiempo a mano, al pausar, al
  cambiar de tarea y al despertar la máquina — y olvidarse de uno deja la campana
  muda sin síntoma, o sea el mismo bug otra vez.
- **El respaldo usa pulso fijo de 60 s y no un sueño calculado.** Apunta a una hora
  de pared una vez al día y se pone al día por construcción; la precisión nunca fue
  el problema. Lo único que se compró fue que corra tapado.

**La llave de "ya sonó" es el par (entrada, estimado), no la entrada sola.** Salió
de un reporte: sonó a la hora, el dev le subió el tiempo, y no volvió a sonar. La
campana no promete "te avisé una vez por esta tarea" sino "te avisé que alcanzaste
**este** tiempo".

**Una hora se compara en minutos, no como texto.** El respaldo lo hacía
lexicográficamente y `hour()` acepta una hora de un dígito: con `9:05`,
`"9:05" >= "20:00"` es falso todo el día y el respaldo **no corría nunca**. Bug
latente que nadie había pisado.

---

## 3. Calendario (ICS): cuatro interpretaciones que definen la feature

1. **Las series se expanden**, en una ventana que va de **hoy a tres semanas**
   (`ics::DIAS_ATRAS = 0`, `DIAS_ADELANTE = 21`), con **una clave por instancia**
   (`UID#<instante>`). Sin expandir, un standup semanal se importa una sola vez y
   la feature queda inútil para el contenido más común de un calendario de
   trabajo; sin clave por instancia, el `UNIQUE` colapsa el mes entero en una
   fila. **Y nada del pasado**, que dejó de ser un detalle: la ventana arranca hoy,
   así que cada mañana las reuniones de ayer dejan de venir en el feed, y es
   justamente eso lo que obliga al filtro `scheduled_date >= hoy` del reconciler
   (más abajo). Tres semanas adelante alcanzan para planificar navegando un par de
   semanas sin arrastrar series enteras a meses de distancia.
2. **Los eventos de día completo entran sin reloj**: sin hora, sin estimado. Un
   feriado no son 24 horas trabajadas.
3. **`STATUS:CANCELLED` y `PARTSTAT=DECLINED` se descartan los dos.** Lo segundo
   parecía necesitar un ajuste con tu email, y no: Google emite `X-WR-CALNAME` con
   la dirección del calendario, así que quién eres sale del propio feed y no hay
   nada que configurar. Se midió sobre un feed real de 2.591 eventos: 1.585 te
   listan como invitado (1.405 aceptados, 127 sin responder, 48 rechazados, 5
   quizás) y 1.006 no traen invitados —son tus propios bloques—. Y **no hay lista
   negra**: la respuesta viene en cada pasada, así que el feed ya es la fuente de
   verdad y una lista nuestra sería una segunda copia capaz de desincronizarse;
   volver a aceptar la reimporta, y el reconciler ya sabía qué hacer con algo que
   dejó de venir. Lo que sí hace falta es **fallar hacia importar**: `X-WR-CALNAME`
   es el nombre del calendario y en uno secundario puede ser "Cumpleaños", así que
   si no parece un correo no se filtra nada — identificar mal al dueño borraría
   reuniones de verdad en silencio.
4. **Un feed con `import_as_tasks = 0` igual se baja, pero no escribe.** Así una
   URL revocada se sigue viendo como error en vez de quedar muda.

**Google parte series, y eso se veía como un borrado.** Editar una recurrente con
"este evento y los siguientes" no cambia el evento: la serie vieja recibe un
`UNTIL` antes del corte y nace un UID nuevo, el mismo con un `_R<instante>` metido
antes del `@`. La app leía eso como una serie nueva, así que la clave de cada
repetición futura cambiaba: el reconciler borraba las tareas viejas y el import
creaba otras. **Borrar e insertar no es actualizar**: se perdía lo tocado a mano y,
si alguna instancia tenía tiempo trackeado, se soltaba del feed *y* volvía a entrar
con el UID nuevo, dejando la misma reunión dos veces en el tablero. Se arregló
normalizando el UID al interpretar el feed, no en el reconciler: la clave tiene que
ser estable **antes** de que nadie compare nada.

**Y por eso el log del reconciler dice nombres.** Dos números no se pueden
reconstruir después —las filas ya no existen—, y lo que desaparece de un feed casi
nunca es un evento borrado. El caso que lo pidió: un "3 borradas" que en realidad
era una serie partida, imposible de confirmar media hora más tarde porque las dos
bases ya habían convergido.

**El borrado es no destructivo, y solo se borran las futuras.** Esa condición no
estaba en el plan y resultó crítica: la ventana de import arranca hoy, así que
cada mañana las reuniones de ayer dejan de venir en el feed. Sin el filtro, la
primera sincronización del día habría borrado toda la historia de reuniones.

**`ORPHANED` significa "nunca se trabajó", y nada más.** Una reunión trabajada y
completada desaparecía del tablero al día siguiente por lo mismo de arriba. De las
tres salidas ganó reservar el estado: con tiempo o `DONE` la tarea **se libera del
feed** (`feed_id = NULL`) y sigue activa —dejó de ser del calendario y pasó a ser
tuya, con precedente en el borrado de un feed entero—; sin trabajar, sigue
`ORPHANED`, porque soltarla la haría reaparecer para siempre en su día.

**Tiempo real no es una opción, y se midió antes de descartarlo.** Un feed ICS es
solo polling: el formato no tiene push. Y contra el endpoint de Google no hay
margen para abaratarlo —no emite `ETag` ni `Last-Modified`, ignora un
`If-Modified-Since`, y no manda cabeceras de rate limit—, así que las peticiones
condicionales nunca fueron viables. La única palanca real era gzip (120 KB → 12
KB) y ya estaba puesta. Tiempo real de verdad necesita la API de Google con
webhooks, o sea un endpoint HTTPS público: un servidor, que este proyecto no tiene
ni quiere.

**El freno al sincronizar al volver a la ventana tiene tres reglas**: el botón no
lo mira (pedirla a mano es pedirla ahora), el reloj es el sello que escribe Rust en
el feed y no un contador de sesión (así el freno sobrevive a recargar y cuenta
también el botón), y **una marca ilegible o en el futuro no frena nada** — con
`NaN` toda comparación da false, y un freno que se equivoca al revés deja el
calendario mudo para siempre sin ningún síntoma.

**El link de la reunión va en columna propia, no en `notes`.** Las notas son del
usuario y la sync las pisaría cada 15 minutos. Y la lista de hosts de videollamada
conocidos existe porque la descripción de Google trae también links de ayuda y de
adjuntos: sin filtrar, el botón abriría cualquiera.

**El rail lee `scheduled_time`, no `event_start`.** Los timestamps del import están
en UTC: sacarles la hora movería de bloque una reunión de la tarde.

**La proyección del rail no escribe `scheduled_time`.** Esa columna la escribe el
import y ordena la cola de Focus; si el rail metiera ahí una hora inventada,
después no habría cómo distinguir la que pusiste tú de la que adivinamos. Se
calcula al dibujar y muere ahí.

**Una tarea partida alrededor de una reunión salta el hueco, nunca se achica.** Los
tramos siempre suman el estimado. Un hueco menor a 15 minutos se deja vacío porque
astillar ahí vuelve ilegible el rail.

**Trabajar algo no lo agota.** Una tarea de 45 minutos con 19 hechos deja su bloque
real y proyecta los 26 que faltan. En la primera versión lo trabajado reemplazaba a
la tarea entera, así que una tarea empezada desaparecía del resto del día justo
cuando más importa saber si el tiempo alcanza.

**El orden de los VEVENT de Google no es estable, y por eso una reunión movida
saltaba entre dos horarios.** Se midió: dos descargas seguidas del mismo feed
dejan al VEVENT maestro antes y después de la instancia editada. Las dos comparten
clave a propósito (para que el upsert deje una sola fila), así que "cuál gana" lo
decidía el orden del archivo y cambiaba de sincronización en sincronización. La
regla es que **la instancia editada siempre gana**: la repetición que el maestro
genera se descarta en una pasada previa. Google **no** pone `EXDATE` a las
repeticiones que moviste —solo a las que borraste antes de que existiera una
instancia—, así que no hay atajo por ahí. Y esa pasada no puede filtrar por
ventana: una instancia movida a dentro de un mes no se importa, pero su repetición
original sí cae en la ventana, y sin suprimirla la reunión queda clavada para
siempre en el horario del que la sacaste.

**Un evento ignorado se ignora de verdad, no se esconde.** La primera versión solo
lo sacaba de la columna y de la capacidad, y quedaba raro por una razón concreta:
seguía apareciendo en Focus a su hora y seguía contando como tiempo trabajado en la
review (por la regla 3 del rollup, que le da a una reunión sin trackear su
duración). Eso no es "un espacio reservado", es una tarea a medio esconder. Ahora
son **seis exclusiones** —tarjeta, capacidad, Focus, aviso de próxima reunión,
rollup y el día del ritual— y la fila queda solo para dibujar su hora en el rail.

Dos corolarios que no eran obvios. **El detalle de una ignorada esconde las
acciones de trabajo** —completar, play y los ajustes de tiempo—: el play sobre una
tarea que no tiene tarjeta en ninguna columna deja el taxímetro corriendo donde no
se puede ver ni detener. Y el detalle sigue siendo alcanzable desde el bloque del
rail, que es lo que permitió **descartar el popover** que primero se puso ahí para
desmarcarla: el control de volver atrás ya estaba en el detalle, y un popover
propio agregaba un comportamiento que hay que aprender y le daba al rail —que es
de solo lectura— un camino de escritura.

Y **ignorar no toca las repeticiones ya trabajadas**: esconder una con el taxímetro corriendo deja el timer contando sobre
algo que no se puede ver ni detener —la trampa que `reconcile_feed` ya documenta— y
esconder una trabajada deja su tiempo contado en la review, que es el estado
partido de la migración 6. Una corrida abierta es una `time_entry`, así que el
mismo filtro (`time_entries` o `DONE`) cubre las dos.

**Un "focus time" no se puede detectar: la marca la pone el usuario.** El ICS de
Google no emite `X-GOOGLE-EVENT-TYPE` ni nada equivalente; el VEVENT del almuerzo
es idéntico al de un evento suelto (medido sobre un feed real de 2.591 eventos: ni
la ausencia de participantes ni `TRANSP` sirven de pista). Así que "esto es espacio
reservado, no trabajo" es un dato nuestro, en columna propia (`rail_only`) para no
volver a meterle una tercera lectura a `source_state`. Se guarda **por serie**: el
almuerzo es semanal y una marca por instancia habría que renovarla cada semana,
para siempre.

**Las reuniones se ordenan por hora en la base, no al dibujar.** La tentación era
ordenar la columna en el front, y no funciona: el índice que escribe un arrastre se
cuenta contra la lista **que se ve**, así que con la vista ordenada distinto de
`position` la card aterriza donde no la soltaste. Se ubica al importar y solo si el
evento cambió de día o de hora; de ahí en adelante la columna es del usuario y el
poller no la reescribe.

**Y se ordenan solo entre ellas.** La primera versión agrupaba —día completo,
después lo que tiene hora, al final lo sin hora— y eso rompía la razón de ser de la
columna: **la columna del día es el plan del día**, y si la app manda todas las
tareas a mano abajo de todas las reuniones, arrastrar cards deja de servir para
decir cómo se va a ver el día. La regla quedó al revés: un evento nuevo se abre
paso entre otros eventos y **nunca desplaza una tarea tuya**. El corolario, en el
rail: **una reunión más arriba en la columna es una barrera y no solo un
obstáculo** —una tarea puesta debajo de la de las 15:00 se proyecta después de las
15:00, aunque la mañana esté libre—. Sin eso el rail dibujaba el mismo día para dos
órdenes distintos, que es exactamente lo que hacía inútil ordenar las cards.

---

## 4. Datos y ajustes

**La DB no se migra a UTC, porque los instantes ya están en UTC y las fechas
civiles no deben estarlo.** La regla que hay que tener presente antes de "arreglar"
esto: hay **tres** clases de columna temporal, no una.

| Clase | Columnas | Formato | Por qué |
|---|---|---|---|
| **Instantes** | `created_at`, `updated_at`, `completed_at`, `task_events.at`, `time_entries.started_at/ended_at`, `day_entries.closed_at`, `last_synced_at`, `event_start/event_end` | RFC 3339 **UTC**, todas de `repo::now()` | Son puntos en la línea del tiempo. La zona solo cambia cómo se etiquetan |
| **Fechas civiles** | `tasks.scheduled_date`, `day_entries.date`, `day_task_notes.date`, `task_events.from_date/to_date`, `objectives.iso_week` | texto, sin zona | "Esta tarea es para el 3 de septiembre" no tiene offset que aplicar |
| **Horas de reloj** | `scheduled_time`, `work_start`, `work_end`, `notified_for`, `backup_time`, `planned_at` | `HH:MM` / `YYYY-MM-DDTHH:mm` local | "A las nueve de la mañana" es una intención, no un instante |

Convertir las dos últimas a UTC es justo lo que hace saltar de día a una tarea:
una puesta a las 09:00 del martes pasaría a mostrarse el martes a las 21:00 si
alguien cambia de zona. Y al revés, `new Date('2026-08-21')` es medianoche **UTC**,
o sea el 20 a las 20:00 en Santiago — por eso ninguna fecha civil pasa por
`new Date()`.

**La zona es un ajuste (`settings.timezone`), y el valor no es "viajar".** Es un
usuario en una máquina, así que la ganancia de corrección en uso es chica. Lo que
compra es el **punto de inyección**: antes, "local" se resolvía desde el sistema en
~25 sitios independientes, y un test que afirmara algo sobre fechas solo podía
pedir `TZ=` en el entorno —global al proceso, imposible de variar entre casos—. Por
eso la suite tenía casos que pasaban por la zona de la máquina, y dos que fallaban
en `Pacific/Kiritimati` sin que nadie pudiera arreglarlos sin renunciar a la
fixture. Ahora cada test declara su zona.

Tres cosas que se decidieron y no se derivan:

- **Ausente = la del sistema, y no se siembra.** El ajuste arranca como un no-op y
  no hay datos que convertir. Es lo contrario de `collapsed_weekdays` (migración 9),
  que sí se siembra porque ahí ausente y vacío significan cosas distintas.
- **Cambiar la zona reinterpreta el historial, y es correcto.** Las horas de reloj
  no se mueven, pero **toda frontera de día sí**: `start_of_today`, `local_days`,
  `utc_range_of_day`, `segments_by_local_day`. Los rollups de semanas pasadas
  cambian. Los instantes están en UTC y la zona es solo el lente con que se agrupan
  por día; lo que sería un bug es que **no** cambiaran.
- **Solo nombres IANA, y `-04:00` se rechaza aunque `Intl` lo acepte.** `chrono_tz`
  no parsea desplazamientos fijos, así que tomarlo dejaría al front leyendo el día
  en −04:00 y a la base agrupándolo en la zona del sistema: dos "hoy" distintos en
  la misma app. Los dos lados aceptan hoy exactamente el mismo conjunto, y hay
  tests a los dos lados que lo fijan.

**Un caché por proceso, no un parámetro enhebrado hasta cada lector.** `start_of_today()`
no recibe `&Connection` y la llaman `bell.rs`, `seconds_today` desde dentro de un
`query_row`, y media docena más: pasar la zona desde arriba obligaba a cambiar
firmas en `bell.rs`, `notice.rs`, `backup.rs` y buena parte de `commands.rs` para
transportar un valor que en esta app es global de hecho. La testeabilidad no se
pierde porque **los helpers que hacen la aritmética la reciben por parámetro** y el
caché solo alimenta a los llamadores públicos. Lo invalida `set_setting`, que es el
único camino por el que puede cambiar. En el front la forma terminó siendo la misma
(`date.ts` guarda la zona y `useSettingsRuntime` la empuja) pero por otra razón:
preguntarle al store cerraría el ciclo `settings → ipc → mockDb → date`.

**Las reuniones importadas son el caso mixto, y por eso cambiar la zona re-sincroniza
los feeds.** Un evento del ICS **sí** tiene zona (su `TZID`), y el rail no lee su
instante sino `scheduled_time`, la hora de pared derivada al importar (ver §3). O
sea que al cambiar de zona una reunión de las 14:00 en Santiago debería mostrarse a
las 03:00 en Tokio, y `scheduled_time` quedó congelado. Se fuerza el re-sync en vez
de re-derivar a mano: reusa el camino que ya existe y ya está testeado, y el costo
es una llamada de red al tocar el ajuste.

**El `TZID` del evento manda sobre el ajuste, y el nombre de la variable importa.**
Al enhebrar la zona por `ics.rs` quedaron dos zonas en la misma expresión: la del
evento decide *qué instante* es, la del usuario *a qué hora de su reloj* se muestra.
Llamar `tz` a las dos hacía que la primera tapara a la segunda por shadowing, y el
evento salía con la hora de su propio calendario. Ahora la del evento se llama
`del_evento`. Lo pilló el test que existe justamente para eso
(`la_instancia_editada_calza_aunque_el_calendario_este_en_otra_zona`).

**Un evento de día completo guarda su fecha civil y no pasa por ningún instante.**
Un feriado no ocurre en un momento: ocurre el 10. Convertirlo obliga a inventarle
una medianoche, y peor, la inventa `rrule` al parsear el `DTSTART` **en su propia
zona** (`Tz::LOCAL`, la del sistema), que no se puede cambiar desde afuera. El
feriado aparecía un día antes en cualquier zona que no fuera la de la máquina. Se
guarda la fecha tal como viene.

**El inicio automático no vive en `settings`, y esa es la decisión del ítem.** La
verdad la tiene el sistema operativo, que lo puede apagar desde Ajustes sin pasar
por la app, así que una copia en la tabla mentiría la primera vez que eso pase. Y
peor: el respaldo se lleva la tabla entera, así que restaurar un zip de hace un mes
prendería o apagaría el arranque de **esta** máquina. Hay un test que se pone rojo
si alguien la mueve ahí "por consistencia".

**Los tres ajustes de respaldo cruzan la restauración.** Es el mismo problema
resuelto al revés: describen la máquina y no los datos, así que restaurar un zip
hecho antes de configurar la carpeta dejaba `backup_dir` vacío y el automático
dejaba de correr sin decir nada.

**Ausente y vacío no significan lo mismo** en las claves de lista (los días
plegados). Es lo que hace expresable "ningún día plegado", y la razón de que la
migración siembre la fila.

**Un parser de ajustes que falla cae del lado seguro.** Mismo criterio que el freno
de sincronización: el caso raro tiene que fallar hacia hacer algo, no hacia el
silencio.

**Dev y producción se separan por archivo, no por directorio.** El directorio lo
decide el identifier, y cambiarlo en dev se lleva a otro lado el permiso de
notificaciones y la ruta del LaunchAgent. El nombre del archivo no arrastra nada.

**El puente entre las dos bases ya existía: el respaldo.** Respaldas en producción,
restauras el zip en dev, y trabajas con datos reales sin tocarlos. Funciona porque
el nombre de la base *dentro* del zip no depende del perfil, y hay un test que lo
fija.

**El respaldo automático corre en dev, y el conflicto se resolvió por el nombre y
no por el interruptor.** Estaba apagado porque dev puede heredar `backup_dir` de
producción y la retención habría borrado los respaldos de verdad para dejar los de
prueba. Ahora dev escribe `sunrise-dev-…` y el permiso para borrar exige el prefijo
del propio perfil, así que los dos conjuntos son disjuntos aun apuntando a la misma
carpeta. Encenderlo importaba porque apagado no había forma de probarlo antes de
publicar una versión, que es exactamente cuando importa que funcione.

**Lo que costó del respaldo no fue respaldar: fue no borrar nada ajeno.** La
carpeta destino es la de sincronización del usuario, probablemente compartida con
el resto de su vida. La poda solo toca archivos cuyo nombre calza exactamente con
el patrón, lo comprueba dos veces y nunca toca un directorio; hay un test que se
pone rojo si el patrón se afloja a `*.zip`.

**La restauración extrae, valida y migra en un temporal antes de tocar nada.** La
versión ingenua —copiar y reabrir— deja la app sin base si el reabrir falla. Migrar
antes es además lo que hace que un respaldo de un build anterior sirva de verdad.

**El `rsync` al VPS quedó fuera a propósito.** Habrían sido credenciales SSH,
`shell-out` a un binario del sistema y cero tests posibles, para hacer lo que el
sistema operativo ya hace: apuntando la carpeta a un Drive, el respaldo sale de la
máquina sin que sunrise hable con ninguna nube.

**Una carpeta se valida escribiendo, al momento de elegirla.** Un volumen de solo
lectura es perfectamente legible, y un ajuste que se acepta y falla nueve horas
después no dice qué se escribió mal.

**Una `position` se renumera entera, y significa el índice final.** El atajo de
correr +1 todas las `>= position` vale mientras la tarea venga de otro día; dentro
del mismo, la tarea que se mueve deja libre su lugar. El índice final es
exactamente lo que dnd-kit dibuja mientras arrastras, que es con lo que el
resultado tiene que coincidir. Como son N escrituras, van en una transacción.

---

## 5. Sincronización entre ventanas

**Hay dos puertas y no una**: `bumpData()` invalida y avisa hacia afuera;
`markDataStale()` solo invalida. Responder a un aviso con `bumpData` genera un
ping-pong entre ventanas, así que todo lo que **entra** —el evento del poller de
Rust, el listener de `localStorage`— usa la segunda.

**El día también es estado.** Una sesión abierta cruzando la medianoche tiene que
rearrastrar, recentrar la semana y reanclar las vistas. Por eso la fecha se observa
en vez de leerse una vez al montar, y por eso las guardas de "una vez al día" son
condiciones sobre la fecha y no booleanos.

**"Hoy" se calcula con la fecha local, nunca con `toISOString()`.** Esa conversión
adelanta el día varias horas antes de medianoche. Y al leer, un string de fecha no
se pasa por `new Date()`: `new Date('2026-08-21')` es medianoche **UTC**, o sea acá
el día anterior a las 20:00.

**El taxímetro apilado (#19): el alto se calcula y la pausada vive dentro de la
pila.** Tres cosas que no eran obvias al pasar de una fila a varias:

- **El alto de la ventana sale del número de filas, no del DOM.** Medir con un
  `ResizeObserver` ataría el alto a un render, y un webview oculto en macOS no corre
  sus callbacks; una fila de alto fijo y dos márgenes dan un número estable que
  además se puede testear sin ventana. Lo pone Rust y reaplica la esquina de
  arriba, porque cuál esquina se queda quieta al cambiar el tamaño depende de la
  plataforma.
- **El hover por envolvente no escala a varias filas.** La envolvente se inventó
  para tragarse el hueco entre el botón y su panel; sobre los botones de toda la
  pila se tragaba la pila entera y el panel se abría en todas las filas a la vez.
  Ahora es por fila y sigue habiendo **un** sondeo: cada vuelta son cuatro
  llamadas a la ventana.
- **`last` tenía dos trabajos y con la pila se contradecían**: "la que quedó en
  pausa" y "la que `refresh` revisa para avanzar si la completaron por otro lado".
  Con un timer eran la misma. Con varios, pausar A de A+B dejaba `last = A`, y si B
  se completaba desde una card el taxímetro volvía a ofrecer A, que habías dejado a
  propósito. La regla es que mientras algo corra `last` es una de las que corren.

**El taxímetro no monta el store de ajustes.** Lo que necesita —el tema, la
tipografía— se espeja en `localStorage` y sigue el evento `storage`. Sin eso, la
app en una fuente y el taxímetro en otra se ven partidos.

---

## 6. Producto: dónde la app decide y dónde no

**El carry-over automático se retiró.** Arrastrar todo a hoy decidía por el usuario
antes de que viera nada, y el repaso del día anterior tuvo que reconstruirse desde
el historial dos veces seguidas. Ahora la degradación diaria preserva el último día
con actividad —el que repasa el ritual— y baja al backlog lo anterior.

Es el precedente que gobierna varias decisiones abiertas: **la app avisa y no
actúa**. Un objetivo no cumplido no se copia solo a la semana siguiente; una tarea
que lleva tres días arrastrándose no se parte, ni se cierra, ni se manda al backlog
sola. Arrastrar tres días es a veces exactamente lo correcto, y una app que
"arregla" eso pelea con quien planifica.

**Borrar es barato de equivocarse y caro de deshacer.** Es la razón por la que la
restauración deja la base anterior al lado, por la que la poda de respaldos es
paranoica con el patrón del nombre, y por la que bajarle los minutos a un día que
ya tiene tiempo trackeado no puede resolverse borrando la tarea.

**Una reunión no se mueve de su día.** Ni el repaso del ritual ni la degradación
diaria la tocan: es el registro de algo que pasó ese día. El único camino de rescate
es explícito, y existe porque una reunión sin cerrar se quedaba en su día para
siempre sin que ninguna vista la volviera a mostrar — salió de un caso real, una
tarea del sábado que no aparecía en el planner.

**El ritual repasa el último día con tareas, no "ayer".** Un lunes, ayer es domingo
y lo que hay que cerrar es el viernes.

**Un día pasado apaga lo que ya no pide nada, no la columna entera (#5).** La
columna completa a 0.62 hacía que una pendiente de ayer se viera igual de apagada
que una completada, y era justo la que había que ver al abrir la semana. Ahora se
apagan el encabezado —incluida la fila de "Agregar tarea" y la capacidad: es parte
de la cabecera del día, y un contador a todo color en un día que ya pasó compite
con la pendiente—, lo completado y las reuniones —sin cerrar también: el foco
está en lo que uno crea, y una reunión no se mueve de su día—, y la pendiente
manual queda como cualquier pendiente. **No lleva borde ni color**: el color
clasifica (`docs/specs/ui.md` §7) y "atrasada" no es una categoría; el contraste
contra el resto del día ya es la señal. La regla va en TS (`fadesInPast`) y no en
un selector CSS sobre `.is-done`, porque jsdom no aplica estilos y un selector es
invisible para los tests; un test que lee `week.css` como texto vigila que la
columna no se vuelva a apagar entera.

**El semáforo de capacidad pesa el día entero, no solo lo pendiente.** Completar
tareas no puede ir apagando la alarma de un día sobrecargado. Y las tareas sin
estimar se cuentan y se avisan en vez de rellenarse con un número.

**La capacidad de un día es la jornada menos sus eventos ignorados (#8), y no un
número fijo.** Los 480 minutos de Configs no seguían ni a la jornada ni a lo que de
verdad no es trabajo: el almuerzo del calendario se mueve y dura distinto cada día,
y un objetivo fijo lo trataba igual el día que duraba media hora que el que duraba
una y media. Ahora cada columna mide contra `(work_end − work_start)` menos la
**unión** de sus ignorados recortados a la jornada, y "Capacidad diaria" salió de
Configs: el número que se define es la jornada. La clave quedó en la base sin
leer —sin migración—, porque borrarla no gana nada y una migración es para
siempre.

Lo que resta es **la marca de ignorar, no una marca de almuerzo**. Una marca
propia obligaría a decidir qué es "almuerzo" y a pedir un gesto más por evento, y
la pregunta de fondo es la misma que ya contesta la de ignorar: este rato no es
trabajo. Además la de ignorar ya es de **serie**, que es lo que hace que el
almuerzo recurrente se marque una vez y cada ocurrencia reste con su hora real.
El precio es que cualquier ignorado resta —un trámite, un bloque personal—, y está
bien: si no es trabajo, tampoco es capacidad.

Tres precisiones que se decidieron al implementarla. **Se calcula al mirar y no se
guarda**, así que cambiar la jornada repinta también los días pasados: es una
lectura del plan, no un registro. **Un ignorado sin duración no resta**, aunque el
rail lo dibuje con media hora (`DURACION_POR_DEFECTO`): ahí es un alto legible,
acá sería restar un número que nadie puso. Y **una jornada ilegible da 0** en la
función, pero la vista recibe la de `workHours()`, que ya cae al default con
basura: si no, una fila editada a mano dejaría el rail en 09–18 y la capacidad en
cero, dos lecturas del mismo ajuste que se contradicen.

**La columna dice contra qué se pinta en el `title` del badge** ("2:00 de 8:00"),
no a la vista. Con un objetivo fijo el color bastaba; con uno que cambia por día,
el mismo color en dos columnas puede querer decir cosas distintas y no había dónde
leerlo. Es el mismo "X de Y" del pie del daily planning, sin el desglose.

**Escribir no es cerrar.** El autosave de la bitácora no toca el sello del día;
solo el botón sella. Si no, teclear una letra daría el día por terminado y no
habría forma de dejar una nota a medias. Y `closed_at` no se re-sella: "a qué hora
cerré" es el dato.

**Incluir y escribir son dos gestos.** Con dos estados en la nota, vaciar el
resumen bajaba la tarea de los highlights: borrar una palabra la hacía desaparecer.

**La bitácora no depende del ritual.** Sale del trabajo trackeado y de lo cerrado.
Un día que nunca cerraste aparece igual, como borrador. Si dependiera de la tabla,
arrancaría vacía y parecería rota.

**"Empezar el día" es un terminador de ritual, no un botón de guardar.** No hay
nada que guardar: todo lo que se toca ahí ya persiste. Está escrito así para que
nadie lo convierta en un save ni lo borre por inútil, y hay un test que exige que
montar la vista no escriba nada.

**Dos caminos para lo mismo obligan a mantener los dos.** Es el argumento que sacó
los botones de "mañana" y "al backlog" del ritual (el arrastre ya lleva la acción y
la intención), el que dejó el selector de día fuera del panel de agenda, y el que
descartó el punto en el ítem de Configs cuando la franja del sidebar ya era la
señal.

**La app no interrumpe al arrancar.** Ya interrumpe dos veces a hora fija —el aviso
de cerrar el día y el respaldo—; una tercera que aparece sola al abrir es la que
sobra. Por eso el updater sondea pero avisa con una franja en el sidebar, y por eso
el modal "Lo nuevo" dejó de abrirse solo.

**Un fallo no es rojo, y "estás al día" no es lo mismo que "no pude preguntar".** El
segundo disfrazado del primero deja a alguien tranquilo en una versión vieja.

**La tarea que crea el reparto de horas se llama como el objetivo** (Mej.15), sin
el día pegado atrás. Se evaluó "Objetivo — Lun", que desambigua si uno mira las
siete juntas en el backlog; se descartó porque el día ya lo dice la columna del
tablero, y el título es lo único que se lee en una card. Duplicar ahí un dato que
está al lado es ruido en el peor lugar posible.

**Bajar los minutos de un día nunca borra la tarea generada.** Ajusta el estimado,
y llevarla a "sin tiempo" la **desliga** del objetivo dejándola viva en su día. Es
el mismo principio del carry-over de más arriba llevado al otro extremo: la app no
decide por el usuario, y acá lo que estaría decidiendo es tirar tiempo trackeado
que no está en ningún otro lado. El costo asumido y consciente es el opuesto —un
reparto deshecho deja una tarea suelta en el tablero—, y se prefiere porque
borrarla de más no se puede deshacer y borrarla de menos sí. Se descartó pedir
confirmación: un diálogo por cada ajuste de minutos convierte el gesto rápido que
justifica el modal en un trámite.

**El filtro de la review es OR dentro de una dimensión y AND entre dimensiones.**
Dos objetivos elegidos muestran los dos; un objetivo más un channel muestra lo que
cumple los dos. La alternativa —AND en todo— vacía la vista al segundo click, que
es exactamente lo contrario de lo que uno espera al seguir eligiendo. Y **filtra
las cards de lo cerrado, no los gráficos**: esos responden "en qué se me fue el
tiempo", que no cambia porque uno esté mirando un objetivo.

**El objetivo que quedó en una semana pasada se trae a mano, no solo.** Es la
misma línea del carry-over: la app no arrastra por su cuenta, pero tiene que dar
la manija, y el botón vive donde uno se topa con el problema (mirando la semana
pasada), igual que "traer a hoy" del ritual diario. **Sus tareas se quedan donde
están** — reagendar lo que ya pasó es el error del carry-over de vuelta.

**Una semana sin objetivos corta la racha del histórico en vez de contar como
cumplida.** Con cero objetivos "todos cumplidos" es verdadero por vacuidad, y la
cifra terminaría premiando justo a quien no se propuso nada.

**El corte "objetivos vs lo demás" de la review cuenta cualquier objetivo, no solo
los de esa semana.** La pregunta que trae a esa caja es si el rato era parte de algo
propuesto, no de cuál; y una tarea de esta semana puede colgar de un objetivo de la
anterior. La consecuencia se aceptó explícitamente: puede haber horas en el corte
con la lista de la semana vacía.

---

## 7. UI: lo que se midió

**Los `-ink` de la paleta van en las tres ramas de tema.** Estaban declarados una
sola vez en `:root` pelado, así que el mismo hex servía a los dos temas: en oscuro
el chip quedaba en contraste 1.1–1.5, ilegible. La primera solución —chip a color
completo con un token de texto encima— se descartó **por los números**: seis de los
24 no llegan a 4.5 contra ningún extremo, ni negro ni blanco, porque el tono medio
tiene un valle de contraste.

**Un `-ink` no siempre es texto, y el corte no es "fondo sí, texto no".** Los fills
que llevan texto encima se fijan en los dos temas; los que no —el punto pulsante,
las barras— tienen que seguir al tema, porque un verde oscuro sobre fondo oscuro
desaparece. La pregunta es **¿lleva texto encima?**

**Los 24 colores se eligieron midiendo distancia perceptual, no a ojo.** Cada color
tiene que sobrevivir a cuatro usos —punto a saturación completa, chip al 35%,
bloque del rail al 18%, y su `-ink` encima— y **son los tintes los que
traicionan**: dos matices que se distinguen a full colapsan al 18%, así que mirar
las muestras del picker no alcanza.

Tres resultados que contradijeron la intuición:

- **Lo que hizo que cupieran 24 fue la luminosidad, no el matiz.** Ocho matices
  nuevos en la franja de los originales metía pares en ΔE 3.3, *bajo* el piso que
  ya existía. Abriendo el rango de luminosidad aparece sitio donde el círculo de
  matices ya estaba lleno. Hay margen medido hasta unos 32; pasado eso la salida es
  un segundo eje —una forma, una inicial—, no otro matiz.
- **Un anillo uniforme da peor resultado que la paleta pastel** (3.8 contra 4.2):
  15° de matiz no es un paso perceptual constante.
- **Optimizar sin restricciones llega a 13.8 rompiendo los nombres** (`sage` verde
  eléctrico, `amber` café).

**Lo pastel que la app necesita está en los tintes, y los tintes se calculan.** El
token puede ser saturado y los fondos siguen suaves; lo que gana es el punto, que
es lo que se sigue en una lista.

**El colapso del sidebar no se anima, y no por falta de ganas.** `transition` sobre
`grid-template-columns` con el valor viniendo de una custom property **no
interpola**: medido, el ancho se quedaba quieto casi un segundo y después saltaba.
Por eso el shell es flex y no grid — en flex el ancho es del elemento, que es el
caso normal de una transición.

**El ancho mínimo del rail lo fija la ventana, no la legibilidad de los iconos.**
Hay un piso duro donde llegan los botones nativos de macOS; más angosto y quedan
montados sobre el borde.

**La franja de arrastre no declara `z-index` a propósito.** Siendo `fixed` ya queda
sobre el contenido estático, y sin declararlo cualquier elemento posicionado
posterior le gana — que es lo que se quiere, porque las tabs `sticky` de Configs y
los modales se abren encima. Con un `z-index` propio les comía los clicks del borde
superior y se veía como un control que no responde.

**`focus()` sobre un elemento invisible no hace nada** — es la especificación, no
una rareza de un motor. Los popovers montan ocultos mientras miden su posición, así
que el efecto de foco al montar de cada campo no servía de nada. El foco es
responsabilidad de quien sabe cuándo ya es visible.

**Un alta se confirma con Enter o al salir de la fila completa, nunca en el blur de
un campo suelto.** Guardar en el blur del nombre destruye la fila a mitad de camino.
Y hacen falta **dos defensas**: mirar `relatedTarget` no alcanza sola, porque si un
click en un botón no lo enfoca el foco se va al `body` y llega `null`,
indistinguible de irse de la fila. El `preventDefault` en el `mousedown` no depende
de eso: en cualquier motor deja el foco donde está.

**dnd-kit ignora el `z-index`.** Un panel superpuesto a una columna no le quita a
esa columna su rectángulo de droppable, así que todo drop adentro produce al menos
dos colisiones y la de mayor cercanía al centro puede ser la columna escondida — la
tarea terminaba agendada en un día que no se ve. Se resuelve en la función de
colisión, y es la primera regla del proyecto que no es geometría.

**El `KeyboardSensor` no tiene coordenadas**, así que los fallbacks son el único
camino que le queda: excluir un panel de los fallbacks para que no capture drops
sobre espacio muerto lo deja inalcanzable por teclado. La exclusión va condicionada
a que haya puntero.

**Un reorden se dibuja optimista, en el mismo frame en que sueltas.** Si espera la
escritura, en el medio se ve el orden anterior y la card entra deslizándose desde
arriba: no es una animación de más, es la lista llegando tarde.

**El corrector ortográfico de macOS capitaliza al salir del campo**, y llegaba a
cambiar nombres de canales y de calendarios. Los tres atributos viven en una
constante que se spreadea: repetidos a mano, el cuarto campo se olvida y nadie lo
nota hasta que el corrector le cambia un nombre. El criterio para un campo nuevo no
es si molesta el subrayado, es **si alguien escribiría ahí una frase**.

**Las barras de scroll: `color-scheme` no cambia su forma.** Declararlo arregla el
color y de paso los `<select>` y el caret, pero WebKit en macOS dibuja barras
*overlay* y el navegador las clásicas — son dos implementaciones y no hay propiedad
que cambie de una a la otra. La que se quería había que dibujarla, y el costo
previsto se pagó: ocupa ancho permanente. Se aceptó porque una barra que aparece y
desaparece sobre las columnas de la semana tapa el borde de las cards justo cuando
las estás mirando.

Y trajo una consecuencia que el plan no anticipaba: `scrollbar-gutter: stable
both-edges` **se mide simétrico en el navegador y el webview de macOS no lo honra**.
Es el caso de manual de por qué esto se mira en la app: dos arreglos seguidos se
veían bien en el browser y solo uno lo estaba.

**Un diálogo de confirmación es un componente, no un `ask()` nativo.** Un `ask()` es
un título y un texto plano con dos botones: se perdería el nombre de la tarea con su
tiempo corriendo, el resumen de la restauración y el Enter/Escape propio. Antes de
que fuera componente, seis pantallas compartían las clases y cada una rearmaba el
overlay y su listener — dos se habían quedado **sin teclado**, así que la
confirmación de restaurar un respaldo no se cerraba con Escape.

**Un icono que no hace nada al apretarlo enseña que la barra no responde**, así que
solo se dibujan los botones que existen.

**El aviso de "sin channel" del rail es un icono, no un bloque teñido** (#7). Teñir el
bloque entero lo ponía a competir con los que sí tienen color, y lo que falta es un
dato, no un estado de la tarea. Dos cosas que costaron: el icono partió junto a la
hora, dentro de `.rail__bloque-hora`, y ahí el amarillo salía apagado — esa fila va
al 75% de opacidad, y **la opacidad de un hijo se multiplica con la del padre, no la
pisa**, así que un `opacity: 1` en el icono no hace nada. Por eso va en la esquina
del bloque. Y los keyframes son propios del rail en vez de reusar `tc-pulse`: una
animación nombrada es global, pero depender de que `week.css` esté cargada para que
el rail anime es un acoplamiento que no se ve. Un bloque ya completado sin channel
**sigue avisando**: el dato sigue faltando, y la weekly review lo va a pedir igual.

**El icono de la app: solo sol y horizonte, y el cielo oscuro aunque la app sea
clara.** Rayos o nubes son trazos finos que a 32px se vuelven suciedad, y 32px es el
tamaño en que un icono se usa. El cielo va oscuro porque el icono vive en el Dock
sobre el fondo de pantalla de cualquiera, y un sol pastel sobre un cielo pastel
desaparece: los colores siguen siendo los tokens, lo que cambia es la relación.

**El `#` de un channel se arregla al mostrar, no con una migración** (#9). Cada chip
armaba su propio numeral, y con un nombre guardado como "#foo" salía "##foo" o
"# #foo". Crear y renombrar ahora quitan los `#` del comienzo, pero reescribir los
nombres ya guardados no hacía falta: `bareName` los tolera en un solo lugar. El costo
aceptado es que enfocar y salir del campo de un channel antiguo en Configs lo
normaliza sin que el usuario lo haya editado. Lo que costó: al sacar el ícono del
chip con channel, se fue también el del chip vacío, y ese sí tiene que quedar —es el
único ícono del chip sin dato, y los demás chips de la barra lo llevan—.

**El cursor del título al crear se repone en cada cambio, no solo cuando la
limpieza tocó algo** (#3). El `textarea` es controlado y su valor se reescribe en
cada tecla —se cosechan links, se juntan espacios—, y cuando lo guardado difiere
del DOM React lo reemplaza y el cursor salta al final. Pero el dev reportó el
salto también al **borrar** una letra, donde la limpieza no cambia nada, y en
jsdom eso no se reproduce: la hipótesis es que el webview mueve la selección al
reescribir el `textarea` aunque el valor sea el mismo. Por eso el cursor se guarda
en cada `onChange` y se repone en un `useLayoutEffect`, y **como objeto nuevo y no
como número**: si la limpieza deja el título igual al anterior, React no vuelve a
dibujar, y sin ese estado no corre el efecto que lo repone.

Arreglar el cursor destapó dos reglas que el salto al final escondía:

- **Una URL con el cursor en su borde todavía se está escribiendo**, aunque tenga
  un espacio detrás. "Cerrada = con un espacio después" solo funcionaba porque se
  escribía al final; en la mitad del título siempre hay un espacio después, y el
  link se cosechaba en `https://x`.
- **El doble espacio que toca el cursor no se junta mientras se escribe**, salvo
  que venga de sacar un link. Juntarlo dejaba el cursor pegado a la palabra
  siguiente: escribir " y" antes de " esta" daba "tengo yesta". El que queda sin
  palabra lo junta `create()`, que limpia el título entero al crear.

**El rail del daily planning muestra el día de cada paso, no siempre hoy** (#6).
Con un solo rail de hoy para los dos pasos, el repaso del día anterior quedaba al
lado de las reuniones de hoy y se leía como si fueran del mismo día. Lo que costó
no fue cambiar la fecha sino lo trabajado: `useDayWork` devolvía las filas de la
fecha anterior hasta que llegaba la lectura nueva, y como una tarea traída a hoy
conserva su id, un frame la mostraba trabajada a una hora que no era de ese día.
Ahora el hook guarda la fecha junto a las filas y no devuelve las de otra.

Lo que costó la segunda vuelta fue otra cosa: el rail dibuja bloques trabajados
solo de las tareas que recibe, y se le pasaban las agendadas ese día. Pero el
tiempo se atribuye por `started_at`, no por `scheduled_date`, así que "Traer a
hoy" borraba el bloque trabajado del rail mientras la portada lo seguía contando.
El rail del paso 1 recibe además las tareas trabajadas ese día que viven en otro
lado, sin hora ni estimado para que no se les proyecte nada ahí.

**Los modales animan la salida con el mecanismo de los paneles, y navegar la
termina una copia del DOM** (#10). `usePanelPresence` pasó a `src/lib/presence.ts`
como `usePresence` y lo envuelve `ModalPresence`, que agrega lo que un panel no
necesita: quedarse con el último valor —borrar saca la tarea del board antes de
que el modal termine de irse— y una instancia nueva por apertura, porque el detalle
inicializa título y notas al montarse y reabrir otra tarjeta en plena salida le
habría dejado el título de la anterior.

Lo que no resuelve ninguna presencia es navegar: el play del detalle va a Focus, y
la vista que sostenía el modal se desmonta con él adentro. Se descartaron tres
caminos. **Esperar la salida para navegar** contradecía lo pedido —la app tiene que
cambiar de vista al instante— y además deja una ventana de 240 ms en la que la
tecla siguiente cae en la vista vieja. **Subir el detalle a un host global** en
`App` habría movido los siete lugares que lo abren, cada uno con su `onChanged` y
sus listas, por una animación. **Una copia automática en cada desmontaje** no se
construyó: se dispararía también en el desmontaje simulado de `StrictMode` y en la
limpieza de RTL, y la copia quedaría en el `body` del test siguiente. Quedó explícito: quien
cierra navegando llama a `exitAbove()` antes de `navigate`, y la copia —DOM suelto,
`inert` y `aria-hidden`— se borra sola. En los tests, `src/test/setup.ts` barre
las que queden al terminar cada uno: un test que da play termina antes de los
240 ms y su copia, con un botón "Iniciar" adentro, se colaba en el siguiente.

**Dos modales que se relevan comparten un fondo por CSS, no por estructura** (#40).
Al restaurar bien, la confirmación sale mientras entra el resultado, y cada `Dialog`
trae su overlay: dos fondos superpuestos durante la salida. Se descartaron dos
caminos. **Una sola presencia para los dos diálogos** remonta el `Dialog` al cambiar
de uno a otro, y el fondo hacía el fundido a claro y volvía a oscurecer: se veía
peor que el problema. **Sacar el overlay de `Dialog`** a un fondo compartido tocaba
todos los modales —`TaskModal` y `AddFeedModal` también lo usan— por un relevo que
hoy ocurre en un solo lugar. Quedó una regla en `modal-presence.css`: si a un modal
que sale lo sigue un hermano que entra, el fondo del que sale deja de desvanecerse
(`:has`) y el del que entra va transparente (`~`). Es opt-in (`relay` en los dos
`ModalPresence`): sin marca habría alcanzado también a los hermanos de `App`, que
se cierran uno con otro encima y no se relevan. Y va entero bajo `@supports
selector(:has(*))`, porque sin `:has` la mitad con `~` sola —el que entra
transparente mientras el otro se desvanece— parpadea peor que los dos fondos. Lo que no se ve a primera vista:
quitarle el fundido al overlay del que sale obliga a darle uno propio a su modal,
que hasta entonces se desvanecía heredando la opacidad del overlay. Y no se
cambió la animación del que entra: un `animation: none` que dejara de aplicar al
desmontarse el otro reiniciaría su fundido en ese momento. jsdom aplica la cascada
con `~` pero no evalúa `:has`, así que el test cuenta fondos visibles y vigila el
texto de la otra regla.

---

## 8. Notificaciones: lo que no está en nuestras manos

**Que un aviso se quede en pantalla no depende de una bandera: depende de que tenga
un botón.** Un aviso sin botón es un banner y se va solo; con botón de acción macOS
lo muestra como alerta.

**Pero el que decide de verdad es un switch del usuario** (`Notificaciones →
sunrise → Alert Style`). Comprobado: en `Persistent` se quedan las dos, alerta y
banner; en `Temporary` se van las dos. **No hay API para leerlo ni para cambiarlo**,
y macOS lo recuerda por identificador, así que reinstalar no lo reinicia. Lo único
que se puede hacer desde el código es **decirlo**: una feature que promete avisarte
y depende de un switch escondido no puede quedarse callada.

**El estilo lo decide el ajuste de la app a la que se atribuye el aviso**, y eso
depende de que la app esté instalada: si el sistema no conoce el identificador, se
cae a la Terminal.

**"Denegado" y "nunca se preguntó" no se pueden distinguir.** El plugin solo expone
un booleano, y averiguar la diferencia significa pedir el permiso — abrir el diálogo
de macOS al renderizar una card es exactamente lo que no se puede hacer.

**Un sonido que no existe no suena y no falla.** Por eso el selector necesita un
botón de probar: es lo único que distingue "elegí este sonido" de "elegí un nombre
que no está".

**El texto del aviso vive donde vive el que lo manda.** Si el botón de probar
escribiera su propia versión, la prueba diría una cosa y el aviso de verdad otra, y
no se notaría hasta que llegue el real. Es la misma razón por la que el changelog se
escribe una vez y se lee en tres lugares.

**El aviso de reunión no se pone al día.** Exige que la reunión todavía no haya
empezado: un "en 5 minutos" a las 09:30 para una reunión de 09:00 es basura, y ese
mismo borde evita que un Mac recién despertado mande seis avisos viejos de golpe. No
hizo falta un número de gracia arbitrario — la condición útil es "no empezó".

**La marca de "ya avisé" guarda la hora, no un booleano.** Si la sincronización
mueve la reunión de 15:00 a 16:00 es otra promesa y vuelve a avisar; con un flag la
tarea quedaba muda para siempre.

**El texto no dice los minutos que faltan.** El aviso puede salir en cualquier punto
de su ventana —app cerrada, máquina dormida, la sync moviendo la reunión—, así que
"en 5 min" es un número que se puede equivocar. La hora del evento no depende de
cuándo llegue el aviso.

**Se fue el botón "Cerrar" de la alerta.** La alerta ya se saca con el gesto de
siempre, y un botón para no hacer nada al lado del botón útil solo da una forma más
de ignorar el aviso.

**Un `notify` que devuelve `void` colapsa tres finales en uno.** Se marca el día
cuando el aviso salió y **también cuando el permiso está denegado** —reintentar cada
minuto no cambia nada—, pero **no** cuando falló, porque eso puede ser pasajero. Con
un retorno booleano, un aviso que falló queda marcado como dado y no llega nunca.

**Un esquema nuevo en las capabilities dejó la app sin avisos, y el mecanismo sigue
sin explicarse** (anotado como deuda en `specs/invariantes.md`, §9). El síntoma aparecía en la consola
del webview, lejos de lo que se había tocado. Se aisló revirtiendo los dos cambios
de esa tanda y probándolos de a uno. **La lección del método: dos cambios sin
verificar entremedio convierten una regresión de un minuto en una de veinte.**

---

## 9. Empaque, release y CI

**No se firma con Apple Developer.** Es una herramienta interna y no vale una cuenta
de US$99/año. La consecuencia es una sola: un `.dmg` descargado del navegador queda
en cuarentena.

**Le faltaba firma al bundle, no al binario**, y por eso la primera instalación
decía que la app estaba **dañada** y no "desarrollador no verificado". Sin
`signingIdentity`, Tauri no firma el `.app`; el único firmado queda siendo el
ejecutable, porque el linker de Apple Silicon lo firma solo. Esa firma a medias
promete recursos sellados que nadie selló, y ante la contradicción Gatekeeper
reporta daño. **Un estado a medias resultó peor que ninguno.** El arreglo es firma
ad-hoc, que no evita el bloqueo pero lo deja en el que sí se levanta con `xattr -cr`.

De regalo: **los docs afirmaban el síntoma equivocado**, en SPECS y en la skill de
release. Nadie lo había comprobado bajando el `.dmg`.

**El runner de CI es fijo y no `macos-latest`**, y por dos razones distintas que no
hay que copiar la una por la otra. En el release: **el SDK contra el que se enlaza
el binario decide la apariencia de la ventana**, así que lo publicado salía con los
botones de una versión vieja de macOS mientras en desarrollo se veían los actuales.
En los tests: `pnpm test:rust` compila el crate de Tauri entero, y en Linux eso
arrastra las dependencias de webkit2gtk.

**Los tests van en archivo aparte del release.** `release.yml` necesita permiso de
escritura y recibe la llave privada del updater por env; un workflow de tests es el
último lugar donde se quiere cualquiera de las dos. Corrían en cada push y en cada
PR hasta noviembre de 2026; desde entonces el CI es local (§12).

**El workflow de release no se puede correr a mano.** Disparado desde una rama, el
nombre del tag valía `main` y habría publicado un Release "sunrise main".

**Las notas salen del archivo, no del mensaje del tag.** El checkout trae el archivo
siempre; la anotación de un tag puede no estar según el `fetch-depth`, y ese paso es
justo uno de los que no se pueden ensayar antes del primer tag.

**Todo el updater quedó en Rust**, sin el paquete npm: la API de JavaScript del
plugin habría dejado a `ipc.ts` de ser la única puerta a la app.

**Un tag no se mueve: se saca otro.** Por eso lo que se puede verificar antes de
taguear, se verifica antes.

**Si el primer Release sale sin la llave en los secrets, los artefactos van sin
firmar y la app los rechaza sin decir por qué.**

**Publicar no depende de Actions** (noviembre de 2026). Sin minutos de runner, la
v0.12.0 iba a esperar casi un mes. `bin/release-local` hace lo de `release.yml` en
la máquina del dev: gates, build firmado con la copia local de la llave del
updater, y el Release con los mismos cuatro archivos y el mismo `latest.json`. Lo
que se pierde es el SDK fijo del runner: el binario se enlaza con el de esta
máquina. Por eso Actions sigue siendo el camino normal, y el script es el plan B.

---

## 10. Método: cómo se verifica acá

**UTC es una ventaja, no un estorbo.** El CI de Actions, que corría en UTC, encontró dos bugs de fecha que en
Santiago pasaban por casualidad:

- Un `TZID` que se ignoraba desde el primer commit —el parámetro existía en la firma
  con guion bajo y el doc comment describía un comportamiento que nunca se
  implementó—. Una instancia editada de una serie recibía una clave distinta a la
  repetición que reemplaza, y la reunión movida habría aparecido **dos veces** en la
  semana de cualquiera cuyo Mac no estuviera en la zona del calendario. **Un test de
  zonas horarias con fixtures en tu propia zona no prueba nada.**
- Tres tests que pasaban solo los martes, porque la semilla del mock ancla items a
  días de la semana. Lo peor era cómo fallaba: uno comprobaba `1/2 cerradas` **y
  pasaba**, porque el día equivocado tenía justo una cerrada y una abierta. Un test
  que verifica el número correcto del día equivocado.

La regla quedó en la skill de tests: **si tocas fechas, corre también
`TZ=UTC pnpm test`.** Desde que el CI es local (§12), `bin/gates` corre las dos
suites también en UTC, siempre.

**Pero `TZ=` era el único instrumento, y no alcanzaba.** Es global al proceso, así
que no se puede variar entre casos: un archivo con fixtures en Santiago y otro que
necesita Tokio no pueden convivir. Eso dejaba dos tests de ICS fallando en
`Pacific/Kiritimati` **sin arreglo posible**, porque su fixture solo es cierta leída
desde Chile. Desde que la zona viaja por parámetro, cada caso declara la suya:
`ics.rs` fija `TZ_FIXTURES` para todo su módulo, y `repo.rs` y `date.ts` pasan la
zona por argumento donde importa. La suite pasa hoy en `UTC`, `America/Santiago`,
`Pacific/Kiritimati` (+14), `Pacific/Chatham` (+13:45), `Asia/Kathmandu` (+5:45),
`Africa/Cairo`, `America/Havana`, `Asia/Tokyo` y `Europe/Madrid`.

`TZ=UTC` sigue valiendo como canario —lo corre `bin/gates`— pero ya no es lo único
que hay. **La regla nueva: un test sobre fechas declara su zona; si depende de la
del entorno, todavía no está terminado.**

**Un barrido vale más que un caso elegido a dedo.** Para las fronteras de día el
test que sirve no es "el 2026-04-05 funciona": es *toda medianoche de toda zona de
tzdata entre 2020 y 2030 resuelve y avanza*. Son ~2.500 días × ~600 zonas, corre en
menos de un segundo, y habría atrapado los dos bugs de `.single()` el día que se
escribieron. El equivalente end-to-end es el que barre dos años de semanas de
`local_days` exigiendo siete días y ventanas que se toquen sin huecos. Elegir la
fecha del salto a mano requiere acertarla; barrer no.

**El mock puede estar de acuerdo con el front y los dos equivocados.** Pasó dos
veces con nombres de campo, y la segunda dejó dos vistas rotas **días** dentro de
Tauri con las dos suites en verde: el mock recibe posicional, así que no puede estar
en desacuerdo con el front sobre un nombre. De ahí salieron dos tests que **no
prueban comportamiento sino el contrato**: uno que lee `ipc.ts`, `commands.rs` y
`lib.rs` como texto y verifica que cada clave de argumento sea el parámetro de Rust
en camelCase, y otro que serializa un struct y compara sus claves con las que lee el
front.

**Un dato que falta puede degradar lo que se ve; no puede apagar la pantalla.** Una
excepción al renderizar tumba el árbol entero — de ahí las pantallas en blanco.

**Un test se ve rojo antes de darlo por bueno.** Es lo que separa un test que cubre
el bug de uno que cubre el arreglo. Cuando el arreglo está en los dos lados (Rust y
el mock), los dos se verifican mutando el código de vuelta.

**`userEvent` y no `fireEvent` cuando lo que rompe es el foco.** `fireEvent.click`
no mueve el foco, así que el test pasaría igual con el bug puesto.

**Lo que jsdom no puede ver, se mira en el browser; lo que el browser no puede ver,
se mira en la app.** jsdom no implementa `scrollLeft`, no devuelve rectángulos, no
dibuja controles nativos y acepta el foco sobre elementos invisibles. El browser no
tiene barra de título nativa, ni eventos de cierre, ni sistema operativo al que
registrar un LaunchAgent, y dibuja scrollbars distintos al webview. Cuando un test
no puede fallar por la causa original, **eso se escribe en su comentario**.

Dos más que dejó #39, los dos de jsdom:

- **jsdom no reproduce el desmarcado de radios del mismo grupo** cuando no hay un
  `<form>`. La copia de `exitAbove` le quita el `name` a sus radios porque en el
  webview una copia marcada con el mismo `name` desmarca el original; en jsdom eso
  no pasa, así que un `toBeChecked()` sobre el original queda verde con o sin el
  arreglo. El test que lo cuida asierta que la copia no lleva `name`, que es lo
  que sí se pone rojo si alguien quita el arreglo.
- **El `afterEach` de un archivo corre antes que el `cleanup()` de RTL**: Vitest
  ejecuta los hooks de cierre en orden inverso, y el de RTL se registró primero.
  Restaurar un ajuste ahí, con el componente todavía montado, lo re-renderiza fuera
  de `act` y llena la salida de warnings. Hay que llamar a `cleanup()` a mano antes
  de restaurar (`BackupCard.test.tsx`, el describe "respaldar").

Y un detalle que costó tiempo: **el panel del browser oculto devuelve rectángulos en
cero**, así que la primera medición de un centrado da números sin sentido.

**Una decisión de UI se toma midiendo cuando se puede medir.** El overlay del
arrastre, el contraste de la paleta, el ancho del rail, el ΔE de los colores: todos
salieron de números, y en varios casos el número contradijo lo que parecía obvio.

---

## 11. Claude Desktop por MCP

El principio era "sin IA" (estaba en el README y en SPECS). Se levantó en octubre
de 2026 con una condición que sigue valiendo: **la IA no vive dentro de la app**.
Entra desde afuera, por un cliente que el usuario ya tiene, y pasa por las mismas
funciones de `repo.rs` que cualquier vista. Detalle en
[specs/mcp.md](specs/mcp.md) (§4.32).

**stdio y no HTTP en localhost.** Un puerto local lo puede tocar cualquier proceso
de la máquina —y una página web, con DNS rebinding—, así que habría pedido token y
chequeo de `Origin`. Con stdio solo habla quien lanzó el proceso. Además, los
conectores remotos de Claude Desktop pasan por la nube y no llegan a `localhost`:
HTTP habría obligado a un puente en Node igual.

**El mismo binario con `--mcp`, no un segundo binario.** Se evaluó un
`src/bin/sunrise-mcp.rs`, y pedía tres cosas: hacer públicos `repo` y `db` (hoy son
`mod` privados de `sunrise_lib`), declararlo como `externalBin` (con el nombre por
target triple y su propia firma) y confiar en que el updater lo actualizara junto
con la app. Con el flag nada de eso existe. El precio es un binario más grande
cargando para servir JSON, que no se nota.

**Abrir el SQLite y no hablarle a la app.** La alternativa era que el MCP le pidiera
las cosas a la app viva. Eso obliga a que esté abierta y a abrir un canal entre
procesos, que es justo el puerto que se quería evitar. SQLite en WAL está hecho para
dos procesos; lo que faltaba era el `busy_timeout`.

**Una conexión por llamada.** Restaurar un respaldo reemplaza el archivo. Una
conexión que el MCP tuviera abierta desde antes seguiría escribiendo en el archivo
viejo, y esas tareas se perderían sin ningún error a la vista.

**El MCP nunca migra.** Migrar desde un proceso que nadie mira dejaría una
migración a medio escribir sin testigos, y la app ya sabe hacerlo con respaldo y
aviso. El desfase es real en las dos direcciones: la app se actualiza sola y Claude
Desktop puede quedar apuntando a un binario viejo.

**El proceso viejo se reinicia solo, sin migrar (#45).** Claude Desktop lanza
`sunrise --mcp` una vez y lo deja vivo días. Al actualizarse, la app migra la base
y el proceso, que sigue corriendo el binario anterior en memoria, empezaba a
responder "actualiza sunrise" cuando sunrise ya estaba actualizado. El modelo no
tiene cómo reiniciar un servidor MCP y el usuario no sabía qué hacer. Se
descartaron dos salidas: una tool `restart` (depende de que el modelo elija
llamarla y cambia el contrato publicado) y salir ante cualquier base más nueva
(con un binario de verdad viejo, o la ruta de Claude Desktop apuntando a otro
lado, cada relanzamiento daría el mismo error en ciclo). Lo que distingue los dos
casos es el ejecutable en disco: si su inode o su fecha cambiaron desde el
arranque, el proceso quedó viejo. Solo entonces responde y sale. Sale con
`process::exit` y no volviendo de `run`, porque soltar el runtime de tokio espera
la lectura bloqueante de stdin y el proceso no moría.

**`PRAGMA data_version` y no un evento del MCP.** El MCP no puede emitir eventos de
Tauri: es otro proceso. Lo que se puede observar desde la app es la base, y
`data_version` tiene exactamente la semántica que hace falta: se mueve con los
commits **de otra conexión** y no con los propios. Eso hace imposible el eco que
§5.3 tuvo que evitar a mano. Vigilar el archivo `-wal` con el sistema de archivos
también funcionaría, pero se dispara con las escrituras de la propia app.

**Por qué no completar, timer ni borrar en la primera versión.** Completar la
tarea que tiene el timer corriendo lo detiene en la base (I5), y el taxímetro, el
`timerStore` de cada ventana y `bell.rs` no se enterarían: el aviso solo invalida
vistas. Antes de abrir esas tools, el aviso tiene que refrescar también el timer.

**El timer se abrió en #23 cumpliendo esa condición.** `main` ya releía los timers
con cada `dataVersion`; faltaba la **ventana flotante**, que no montaba el aviso, y
la campana, cuyo vigilante dormido no se enteraba de un timer abierto desde otro
proceso. Las dos se arreglaron en el mismo PR: la raíz del taxímetro monta
`ExternalChanges`, y `external.rs` toca `bell::Armed` con cada aviso. El listener
va en la raíz del taxímetro (`TimerRoot`) y no dentro de `useTimerRuntime` porque `main` ya lo monta en
`Shell`: en el hook, `main` quedaría con dos y cada aviso invalidaría dos veces.

**El aviso llegaba y la fila en pausa igual quedaba vieja (#38).** Un `stop_timer`
o un `log_time` del MCP no se veían en la fila en pausa del taxímetro, y la causa no
era el aviso: `external.rs` lo emitía, las dos ventanas corrían `refresh`, y las
filas que corren se veían bien porque salen de `get_active_timers`, que trae
`base_seconds` de la base (por eso el `start_timer` del MCP sí se veía). La pausada
no: `last` es una foto en `localStorage` y `refresh` le releía título y estimado,
no el contador. Tras un `stop_timer` quedaba con los segundos **de cuando
arrancó** —la foto que deja `start`— y se veía retroceder; un `log_time` no la
tocaba. La lección general: **un aviso solo invalida; lo que el store guarda como
foto queda viejo en cada campo que `refresh` no relea.**

**Un comando nuevo (`seconds_today`) y no calcularlo en el front.** Se podía sumar
lo de hoy con `list_time_entries`, sin tocar Rust, pero "hoy" tiene una sola
definición —`repo::start_of_today`, la que comparten el contador y la campana— y
una segunda copia en TS es justo la clase de divergencia que ya costó caro (el
contador y la campana hablando de días distintos). El comando envuelve la misma
función que alimenta `base_seconds`, así que la fila en pausa y la que corre miden
igual. Cuesta un IPC más por `refresh` con la pila vacía, en paralelo con
`get_task`. Y como las dos ventanas leen el mismo número de la base, `persistLast`
no arma un ida y vuelta.

Dos consecuencias a sabiendas: **la pausada de ayer vuelve a 0:00:00 con el primer
`refresh` de hoy** (antes conservaba el número hasta darle play, y al darle play
arrancaba igual en lo de hoy), y **el mock dejó de comparar la fecha UTC**:
`secondsToday` cortaba `startedAt` y lo comparaba con la fecha local, así que en
Chile lo arrancado después de las 21:00 contaba como de mañana y el test nuevo
dependía de la hora. Ahora mide desde `startOfDayAt`, como Rust. **Focus no tenía
el bug**: no guarda foto, muestra `actual_seconds` más lo corrido y relee la cola
con cada `dataVersion`; quedó un test que lo fija.

**`log_time` es una corrida, no un ajuste.** Se pudo resolver con
`set_actual_seconds`, pero el ajuste no tiene hora: el rail no lo dibuja y el
rollup lo fecha en el día de la tarea, no en el que se trabajó. El tramo entra como
lo habría dejado el taxímetro y **pasa por `close_entry`**, que es donde viven I1 e
I3; insertarlo ya cerrado (y no abrirlo para cerrarlo) evita chocar con el índice
de I4 cuando la tarea tiene su timer corriendo.

**`log_time` rechaza pisar otra corrida de la misma tarea.** La issue no lo pedía,
pero el uso esperado es reconstruir un día desde una conversación, y un modelo que
lo hace dos veces —o que registra el rato que el timer ya está contando— duplica
horas sin que nada lo muestre. Rechazar es más barato que corregir tramos, que
está fuera de alcance. Entre tareas distintas no se mira: con timers en paralelo,
dos tareas a la vez es legítimo.

**Fecha y hora completas, no `HH:MM`.** Con la hora sola, "23:00 a 00:30" obliga a
inventar una regla (¿el fin es del día siguiente?) que choca con "fin antes del
inicio se rechaza". `YYYY-MM-DD HH:MM` local es lo que el modelo ya maneja con
`list_tasks`, y no es ambiguo salvo en el salto de horario, donde se toma la
primera ocurrencia o se rechaza la hora que no existe.

**`parallel` sin valor por defecto.** `false` pausa lo que el usuario tiene
corriendo en la app; dejarlo implícito habría hecho que "anota que empecé X"
cortara el timer de otra cosa sin que nadie lo decidiera.

**`set_task_time` se rechaza con el timer corriendo.** El total no incluye la
corrida abierta y `stop_timer` la suma después: "déjala en dos horas" terminaba en
dos horas más lo que llevaba.

**Las tareas de calendario se leen y no se editan.** Su dueño es el reconciler, que
vuelve cada quince minutos y reescribe título, día y hora desde el feed. Una edición
desde Claude duraría hasta la próxima sincronización, y el usuario no sabría por
qué se deshizo.

**El `"default": null` que borraba datos.** El primer uso real del MCP editó las
notas de una tarea y le quitó el estimado. schemars publica `"default": null` por
cada campo con `#[serde(default)]`, y el cliente completa los campos que el modelo
no mandó con ese valor; en `update_task`, `null` significa "borrar". Los tests de
`tools.rs` estaban en verde porque prueban el JSON que llega, no el que el cliente
arma a partir del esquema. **El test que sirve lee el esquema publicado** por el
router, igual que el contrato IPC lee los dos lados del puente.

**Registrar desde Configs y no solo documentarlo.** Editar a mano el JSON de otra
app es el paso donde se cae la gente: ruta absoluta del binario, ⌘Q en vez de
cerrar la ventana. El botón lo hace, pero **solo agrega**: una entrada con nuestro
nombre que apunta a otro lado no se pisa (decisión del dev: puede ser una puesta a
mano con argumentos propios), y un JSON que no se entiende no se reescribe, porque
escribir encima borraría lo que la persona tenía. Copia antes de escribir y
conserva el orden de las claves. **Una entrada que ya apunta a este binario cuenta
como conectada aunque se llame distinto**: el caso real fue un `sunrise` puesto a
mano apuntando a dev, y el botón de dev (`sunrise-dev`) agregaba un segundo
servidor sobre la misma base.

**Lo que el MCP todavía no hace.** Completar tareas: desde #23 el taxímetro
escucha el aviso de `external.rs`, así que lo que la frenaba ya no está; falta
pedirla (y probar que `refresh` avance la tarea en pausa, `last`).

**Borrar se abrió con el basurero (#11), no antes.** Un `delete_task` directo le
daba al agente el único gesto irreversible de la app, y un error de modelo —el id
equivocado de un listado largo— no tenía vuelta. Con el basurero, `delete_task` es
destructiva solo en la anotación: se restaura con `restore_task` durante 30 días, y
el mismo agente puede deshacer su error (por eso `list_trash` y `restore_task`
también son tools, no solo `delete_task`).

**`deleted_at` es columna propia, no un tercer `source_state`.** Es la misma
lección del `rail_only`: `ORPHANED` ya significó "no la planifiques" y "no la
muestres" a la vez y desenredarlo costó la migración 6. Y no calzaba: el rollup
**quiere** las `ORPHANED` (I7) y **no quiere** lo del basurero (I12), así que un
mismo filtro no podía servir a las dos. El precio es que cada consulta lleva un
filtro más; lo cubre un test por listado en `repo.rs`, y en el mock la tarea sale
del arreglo, que no deja nada que olvidar.

**El tiempo de una tarea en el basurero deja de contar, incluso en semanas
cerradas.** Se discutió: mandar al basurero una tarea completada el mes pasado le
cambia los números a esa Weekly review. Se aceptó porque es lo que ya pasaba con el
borrado real (el CASCADE se llevaba los tramos), con la diferencia de que ahora
restaurar los devuelve.

**Sin "eliminar definitivamente" ni "vaciar".** Sería el único botón irreversible
de la app, para ganar espacio en una base que no lo necesita; los 30 días lo
hacen solos. La purga corre al abrir y con la degradación diaria, no en un
vigilante propio: un día de atraso en eliminar algo invisible no le cambia nada a
nadie.

**La sincronización no resucita una reunión del basurero**, pero las futuras sin
trabajar que el reconciler elimina por su cuenta siguen saliendo directo: esas las
decidió el calendario, y si vuelven, el calendario las vuelve a crear.

### Contextos y channels por MCP

**Archivar, no borrar.** Borrar un contexto en Configs se lleva sus channels por el
`CASCADE` y deja las tareas en `NULL`: un agente que se equivoca de id perdería la
clasificación de meses sin forma de volver. Archivar usa la columna `archived`, que
existía desde la migración 1 sin escritor, y desarchivar devuelve todo. El precio:
los rollups siguen resolviendo el contexto de una categoría archivada (no filtran
`archived`), y el donut la dibuja como "Sin nombre". Se dejó así: el tiempo
trabajado no puede desaparecer de una semana porque se archivó su channel.

**Sin `context_id` en las tareas.** Una tarea tiene un solo `category_id` y el
contexto se deriva (`parent_id ?? id`). Exponerlo como escribible obligaba a
decidir qué pasa con el channel al cambiarlo (¿se borra? ¿se rechaza?), y
cualquiera de las dos sorprende. La vista lo trae de solo lectura. Clasificar por un
segundo eje (frente, OKR) se decidió resolverlo **fuera** de sunrise: el sistema que
planifica guarda qué contextos y channels aplican a cada objetivo.

**Nombres únicos contando los archivados.** Las skills que crean channels corren
cada semana; sin la regla irían llenando la lista de duplicados, y un archivado con
el mismo nombre volvería al desarchivarlo. El error trae el id existente para que
el agente lo reuse. Configs no aplica la regla: es un usuario mirando la lista.

**Lo que no se revisa al archivar**: las reglas del sugeridor y el channel de un
objetivo. Una regla que apunta a uno archivado no lo encuentra y no propone nada,
y el reparto de horas crea sus tareas sin `#tag`; ninguna de las dos escribe en
silencio cada quince minutos, que es lo que sí hace el default de un feed y por eso
ese se rechaza.

## 12. Lo que falta vive en GitHub, no en el repo

**`docs/ROADMAP.md` se reemplazó por el [Project 3](https://github.com/users/devswert/projects/3)**
(octubre de 2026). El archivo mezclaba tres cosas que envejecen distinto —lo que
falta, el relato de lo hecho y las verificaciones a mano— y cada cierre pedía
podarlo a mano; llegó a 2600 líneas. Una issue tiene estado, prioridad, size,
sub-issues y su PR enlazado, y se cierra sola con el merge. Lo que se aprende al
cerrarla sigue viniendo acá, en el mismo PR: la issue no lleva el relato.

**El flujo** son tres skills que se piden con palabras: `sunrise-lifecycle`
("¿qué viene?", implementar hasta el QA), `sunrise-shaping` (refinar) y
`sunrise-ship` ("mándalo": gates, reviewer, PR y merge). **Mezclar no es publicar**: lo
mezclado queda en `Done`, y "vamos pa prod" es `sunrise-release`, que junta todo lo
de `Done` en una versión, le pone el milestone `vX.Y.Z` a cada issue y la pasa a
`Released`. Es la diferencia con un servicio web, donde mezclar es desplegar: acá
cada publicación la instala el equipo, y conviene juntar varias.

**Una worktree por issue, con el disco compartido.** `src-tauri/target` pesa
decenas de GB; `bin/worktree` lo enlaza al del checkout principal y deja que pnpm
clone `node_modules` desde su store. `node_modules` no se enlaza: dos ramas pueden
tener lockfiles distintos. El QA con `pnpm tauri dev` es de una worktree a la vez,
porque todas usan el puerto 1420 y la misma `sunrise-dev.sqlite`. Por la misma
razón `target/debug/sunrise` es una sola ruta para todas: el LaunchAgent y el MCP
registrados desde dev corren lo que haya compilado la última worktree.

**El CI es local, por costo** (#25, noviembre de 2026). `tests.yml` corría en cada PR
y en cada push a `main` sobre `macos-26`: 10-15 minutos por corrida, dos corridas
por issue (el PR y el merge), y duplicaba exactamente lo que `bin/gates` ya corría
antes de cada push. Se acabaron los minutos de Actions, y hubo días sin runners
macOS, con PRs esperando una cola que no avanzaba. Ubuntu no era salida: `cargo
test` compila el crate de Tauri entero, y en Linux arrastra webkit2gtk.

Ahora **`bin/gates` es el CI**: cada PR se abre ya en verde y se mezcla en una sola
ronda, sin nada que esperar. `tests.yml` quedó solo manual, y `release.yml` dejó de
correr las suites —eran 5 de sus 12,5 minutos, más 46 s de subir un caché de Rust
que un tag no puede restaurar nunca—: ~6-7 minutos por versión. Hasta #32, lo que
aseguraba que lo publicado estuviera en verde era `bin/gates` sobre el commit exacto
de `main`, que el hook exigía para empujar un tag `v*` (antes los tags pasaban
libres, porque el release corría las suites). Lo que **no** se negoció: un `reviewer` sin contexto
antes de cada merge, siempre. Sin CI remoto es la única segunda mirada.

**Y el release volvió a correr las suites** (#32, un día después). Exigir `bin/gates`
para el tag ataba la publicación a una máquina con el entorno completo, y la que
empuja el tag puede no tenerlo: un sandbox, otra laptop, un agente sin Rust. Las
suites se movieron a `release.yml`, **antes** de `tauri-action`: si una falla, el
job se corta y no se construye ni se publica nada, así que un tag en rojo no llega
a nadie. El hook ya no mira el sello para un tag; sigue exigiendo que exista, que
apunte a `origin/main` y que vaya en su propio comando. Cuesta ~5 minutos de runner
por versión (~11-12 en total), una vez por versión y no por issue, que era lo caro.
Corren en dos zonas —UTC, la del runner, y `America/Santiago`— por lo mismo que
`bin/gates` (§10); la segunda vuelta de Rust reusa el binario.

**Lo que se pierde es el entorno limpio**, y se mitigó en tres partes. (1) El hook
compara el sello con el árbol **commiteado**, no con el working tree: un archivo
sin trackear con el que los gates pasaban no viaja en el push, y un runner lo
habría notado. (2) `bin/gates` corre `pnpm install --frozen-lockfile`: un
`package.json` que diverge del lockfile, o un `node_modules` viejo, ya no pasa en
silencio (y si `cargo` reescribe `Cargo.lock`, el árbol deja de ser el commiteado y
el hook bloquea). (3) Al mezclar, el hook exige que la rama contenga `origin/main`:
`main` no tiene protección de rama y GitHub squashearía un PR atrasado, dejando en
`main` una mezcla que nadie probó; con varias sesiones mezclando en paralelo, eso
iba a pasar. Como el hook pasó a ser lo único que separa un cambio de `main` (y, hasta
#32, también de un `.dmg` público), tiene su propia prueba (`bin/test-hook`, dentro de los gates) y funciona por **lista
blanca**: cada `git … push` del comando tiene que ser exactamente `git push`
con `-u`, `-q` o `--force-with-lease` y, opcional, `origin` y `HEAD` (o la rama de la
issue o del release), o `git push origin vX.Y.Z`, y lo demás se bloquea, y un tag tiene que apuntar a un commit
de `origin/main`. Se llegó ahí después de tres revisiones sin contexto que
encontraron, cada una, formas nuevas de llegar a `main` o a un release que el
regex no reconocía —un `gh pr merge` sin `cd` pasaba sin mirar el sello, `git push
origin main` desde una rama, `'HEAD:main'` entre comillas, `git -c … push`, un tag
con `-f`—. Enumerar lo prohibido no converge; enumerar lo permitido sí. Además,
cualquier error inesperado del hook bloquea (`trap … ERR`): para Claude Code solo el
código 2 bloquea, y un fallo con otro código dejaba pasar el comando.

**El hook juzga el estado de antes del comando**, y de ahí salen dos reglas que
costaron rondas de revisión. Nada que mueva HEAD (`commit`, `pull`, `rebase`,
`reset`, `checkout`…) puede ir en el mismo comando que un push o un merge: `git pull
&& git tag vX && git push origin vX` con otro merge entremedio publicaba un commit que
nadie probó. Y un tag se crea en un comando y se empuja en otro, juzgando
`refs/tags/vX` tal como ya existe: intentar adivinar a qué commit apuntaría leyendo
los flags de `git tag` (`-f`, `-a -m … <rev>`, un `vX` local viejo) falló tres veces
seguidas. Lo que queda sin cubrir: dependencias del sistema distintas a las de
un macOS limpio (toolchain de Rust, Xcode), y un tag empujado a mano desde una
terminal, que se salta el hook, igual que `gh api` contra el endpoint de merge, otro
binario de git o editar el propio hook (el hook frena accidentes, no a alguien
decidido); la carrera de segundos entre el `fetch` del hook y el merge real si otra
sesión mezcla justo entremedio; y un comando con varios `cd` a carpetas distintas,
donde el hook juzga solo el primero. Al revés, hay falsos bloqueos aceptados: un
`git commit -m` cuyo texto cite un `git push` literal (por eso los mensajes van con
`-F <archivo>`, y el título de un PR no puede citarlo); flags después del refspec, `HEAD:<rama>`, y un `--subject` con espacios antes del
número del PR (las skills ponen el número primero). Para lo primero está `gh workflow run tests.yml`.

**Fuera de alcance**, desde el MVP y sin issue: recurrentes o rituales generados
solos; sync entre dispositivos (el modelo de datos queda listo, no se implementa);
resumen por email vía SMTP.
