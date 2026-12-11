# §4.32 Servidor MCP para Claude Desktop

Leer y crear tareas, registrar tiempo y gestionar contextos y channels, desde Claude Desktop, sin abrir la app y sin puertos.

Vuelve al [índice de SPECS](../SPECS.md). El porqué de cada decisión está en
[DECISIONES §11](../DECISIONES.md).

---

### 4.32 Cómo funciona

**El mismo binario de la app, con `--mcp`.** `main.rs` mira los argumentos antes
de construir Tauri: con el flag entra a `mcp::run()` y nunca abre ventana, ni
aparece en el Dock, ni migra la base. Claude Desktop lo lanza como proceso hijo y
le habla JSON-RPC por stdin/stdout (el transporte **stdio** de MCP); el proceso vive
mientras Claude Desktop esté abierto. El registro va en
`claude_desktop_config.json`:

```json
{ "mcpServers": { "sunrise": {
  "command": "/Applications/sunrise.app/Contents/MacOS/sunrise",
  "args": ["--mcp"] } } }
```

**Por stdout sale solo el protocolo.** Un `println!` en un camino que corra bajo
`--mcp` corrompe el stream y Claude Desktop corta. Lo humano va a stderr, que
Claude Desktop guarda en su log (`~/Library/Logs/Claude/mcp-server-sunrise.log`).

#### Capas (`src-tauri/src/mcp/`)

| Archivo | Qué |
|---|---|
| `store.rs` | La ruta de la base sin Tauri y la apertura por llamada, con la guarda de esquema |
| `tools.rs` | Lo que hace cada tool: funciones puras sobre `&Connection`, con su validación |
| `server.rs` | El registro en `rmcp` (macros `#[tool_router]` / `#[tool_handler]`) y la decisión de reiniciarse cuando el proceso quedó viejo |
| `exe.rs` | La identidad del ejecutable (inode + fecha) y si cambió desde el arranque |

Mismo corte que `repo.rs` / `commands.rs`: lo que decide va en `tools.rs` para que
se pruebe en memoria.

#### La base

- **Ruta**: `~/Library/Application Support/<identifier>/<db::file_name()>`, armada a
  mano porque `app_data_dir()` necesita un `AppHandle`. El identifier es una
  constante en `store.rs` y un test la compara contra `tauri.conf.json`.
- **El perfil del binario elige la base**, igual que en la app (§4.20): el `.app`
  abre `sunrise.sqlite` y `target/debug/sunrise` abre `sunrise-dev.sqlite`.
- **Una conexión por llamada.** Restaurar un respaldo reemplaza el archivo
  (§4.17); una conexión larga seguiría escribiendo en el viejo.
- **Si el archivo no existe, no lo crea**: pide abrir sunrise una vez.
- **Nunca migra.** Si `MAX(_migrations.version)` no es la última de `MIGRATIONS`,
  cada tool responde un error que dice qué hacer (abrir la app, o actualizarla).
- **Se reinicia solo si quedó viejo (#45).** Con la base más nueva que el binario,
  `with_db` compara el ejecutable en disco con el del arranque (`exe.rs`). Si
  cambió, sunrise se actualizó con este proceso vivo: la tool responde que el
  servidor se reinicia y que se repita la llamada, y `mcp::run` sale con
  `process::exit(0)` medio segundo después, para que la respuesta alcance a
  salir. Claude Desktop lo relanza con el binario nuevo en la siguiente llamada.
  Las llamadas que lleguen entretanto responden lo mismo sin tocar la base. Si el
  ejecutable **no** cambió, el binario de verdad es viejo: queda el mensaje de
  actualizar y el proceso sigue vivo, porque reiniciarlo repetiría el error en
  ciclo. Solo lo hace un proceso que ya corre una versión con #45: la primera
  actualización que lo trae todavía deja vivo un MCP anterior, sin esta lógica.
- **`busy_timeout` de 5 s** en `db::open`, que comparten los dos procesos. Sin él,
  una escritura que coincide con un commit del otro falla con `SQLITE_BUSY`.
- **La zona** es la de `repo::zone`, que se cachea por proceso; el MCP **olvida el
  caché en cada llamada** (`with_db`), porque el ajuste lo cambia la app, que es otro
  proceso, y desde #23 el MCP escribe tiempo con hora.

#### Las tools

| Tool | Sobre `repo` | Annotation |
|---|---|---|
| `list_tasks` (`date`, `end_date`) | `list_tasks_for_date` / `_for_range` | solo lectura |
| `list_backlog` | `list_backlog` | solo lectura |
| `get_task` (`id`) | `get_live_task` | solo lectura |
| `list_channels` | `list_categories` | solo lectura |
| `list_contexts` (`include_archived`) | `list_categories_with_archived` | solo lectura |
| `create_context` (`name`, `color`) | `create_category` sin padre | escribe, no destructiva, **no** idempotente (la segunda da error) |
| `update_context` (`id`, `name`, `color`, `archived`) | `update_category` / `set_category_archived` | escribe, no destructiva, idempotente |
| `create_channel` (`name`, `context_id`, `color`) | `create_category` con padre | escribe, no destructiva, **no** idempotente (la segunda da error) |
| `update_channel` (`id`, `name`, `context_id`, `color`, `archived`) | `update_category` / `move_category` / `set_category_archived` | escribe, no destructiva, idempotente |
| `create_task` | `create_task` | escribe, no destructiva |
| `update_task` | `update_task` | escribe, no destructiva, idempotente |
| `move_task` (`id`, `date` o null) | `move_task` con índice `i64::MAX` = al final | escribe, no destructiva, idempotente |
| `start_timer` (`id`, `parallel`) | `start_timer` | escribe, no destructiva, idempotente |
| `stop_timer` (`id`) | `stop_timer` | escribe, no destructiva, idempotente |
| `log_time` (`id`, `start`, `end`) | `log_time_entry` | escribe, no destructiva, **no** idempotente |
| `set_task_time` (`id`, `minutes`) | `set_actual_seconds_unless_running` | escribe, no destructiva, idempotente |
| `delete_task` (`id`) | `trash_task` | escribe, **destructiva**, **no** idempotente (la segunda da error) |
| `list_trash` | `list_trash` | solo lectura |
| `restore_task` (`id`) | `restore_task` | escribe, no destructiva, **no** idempotente (la segunda da error) |

- **`list_tasks` sin fecha es hoy** en la zona del usuario, y toda respuesta trae
  `today`: el modelo no tiene otra forma confiable de saber qué día es acá.
- **Sigue lo que muestra el tablero**: sin `ORPHANED` (I7), sin lo del basurero
  (I12, `repo::get_live_task`) y sin los eventos "solo agenda" (`rail_only`).
- **El basurero** (#11): `delete_task` acepta también reuniones de calendario, como
  el modal, y responde hasta qué día se restaura (`restorable_until`) y si detuvo un
  timer. `list_trash` trae `deleted_at` (hora local) y `purge_on` (día local).
- **El esquema publicado no lleva `"default"`** (`no_defaults` en `tools.rs`).
  schemars lo agrega por cada `#[serde(default)]` como `"default": null`, y el
  cliente completa con eso los campos que el modelo omite: en `update_task` eso
  borraba el estimado, la hora, la prioridad y el channel al editar solo las notas.
  Lo vigila un test sobre el esquema **publicado** (`server.rs`), no sobre el struct.
- **La salida no es `Task`**: es una vista con el channel resuelto a nombre (y su
  padre), los minutos trackeados en vez de segundos, y los datos de la reunión
  agrupados en `meeting` solo si es de calendario. Sin `position`, `feed_id` ni
  `calendar_uid`, que no le sirven a nadie fuera de la app.
- **`update_task` tiene los tres estados de `TaskPatch`**: ausente no toca, `null`
  borra (hora, estimado, channel, prioridad). Las notas son texto: vacío las borra.
- **Validación del borde**: fecha `YYYY-MM-DD` (normalizada, `2026-1-5` no entra
  así), hora `HH:MM` (normalizada a dos dígitos), prioridad `P1`–`P5` en
  MAYÚSCULAS, estimado de 1 a 1440 minutos, título no vacío y de hasta 300
  caracteres, channel existente, rango de hasta 62 días. Un rechazo no escribe nada.
- **Contextos y channels** son la misma tabla de dos niveles (§3.3): el contexto es
  la raíz, el channel su hijo. **Una tarea no tiene contexto propio**: lleva un solo
  `category_id`, y su contexto se deriva (`parent_id ?? id`). Por eso la vista de la
  tarea trae `context` de solo lectura y no hay `context_id` en `create_task` ni en
  `update_task`: escribirlo sería cambiarle el channel. Para dejar una tarea en un
  contexto sin channel se usa el id del contexto como `channel_id`, como en la app.
  - **No se borran desde el MCP: se archivan** (`archived`), y la columna que la app
    nunca escribía ahora sí se usa. Lo archivado sale de `list_categories`, así que
    desaparece de la app y de los pickers; **las tareas conservan su `category_id`** y
    se dibujan sin `#tag` hasta que se desarchiva. La app no tiene UI para
    desarchivar: solo `update_context` / `update_channel` con `archived: false`, tras
    verlo con `list_contexts` y `include_archived`.
  - **Tampoco el channel por defecto de un feed de calendario** (contexto o
    channel): el reconciler seguiría metiendo cada reunión nueva en algo que la app
    no dibuja. Se rechaza nombrando el feed. **No se revisan** las reglas del
    sugeridor (`suggest_channel_rules`) ni el channel de un objetivo: una regla que
    apunta a uno archivado no lo encuentra entre las categorías y no propone nada,
    y el reparto de horas de un objetivo crea sus tareas en ese channel, sin `#tag`.
  - **Un contexto con channels activos no se archiva**, ni un channel se desarchiva
    (o se crea) dentro de un contexto archivado: el hijo quedaría sin padre visible y
    `list_channels` lo mostraría como si fuera un contexto.
  - **Nombres únicos entre hermanos**, sin distinguir mayúsculas y contando los
    archivados; el error trae el id existente. Las skills que crean channels en cada
    corrida no pueden ir llenando la lista de duplicados.
  - **`update_channel` con `context_id` lo mueve con sus tareas**, al final de los
    channels del destino. Solo entre contextos activos, y solo channels: un contexto
    no se vuelve hijo (serían tres niveles).
  - **El color se valida contra la paleta** (`PALETTE` en `tools.rs`, espejo de
    `src/lib/palette.ts`, atado por un test que lee ese archivo). Sin color, un
    contexto nace `lavender` (como la fila de alta de Configs) y un channel hereda el
    de su contexto. El nombre va sin `#`, no vacío y de hasta 60 caracteres.
  - Validación y escritura van en una sola transacción.
  - **Ojo con Configs**: no ve los channels archivados. Un contexto que solo tiene
    hijos archivados se ve "sin canales" y se borra con un click, y el `CASCADE` se
    lleva los archivados y deja sus tareas en `NULL`. Archivar protege del agente,
    no de un borrado a mano en Configs.
- **Los errores vuelven como resultado de la tool** (`isError: true`) con texto en
  español, no como error de protocolo: así el modelo puede explicarle al usuario
  qué hacer.

#### El tiempo (#23)

Para que Claude registre lo que hiciste —por ejemplo, revisando lo que pasó en
Slack— además de cronometrar en vivo.

- **`start_timer` y `stop_timer` son el play de la app**, sin SQL propio: llaman a
  `repo::start_timer` / `repo::stop_timer` (I4, I5, atomicidad y `started_at` con
  `repo::now()` vienen de ahí). **`parallel` es obligatorio**: `false` pausa todo lo
  que corre —incluido lo que el usuario está cronometrando en la app— y eso tiene
  que decidirlo el modelo, no un valor por defecto. La respuesta trae `running` (lo
  que queda corriendo, con `since` en hora local) y `paused` (lo que el play
  clásico pausó). `stop_timer` sin timer no es error: no trae `logged_minutes`.
- **`log_time` registra un tramo pasado ya cerrado** con `repo::log_time_entry`:
  es lo que habría dejado el taxímetro encendido a `start` y apagado a `end`.
  - Es una **corrida** (`ended_at` ≠ `started_at`), no un ajuste: el rail la dibuja
    en su hora (`day_work.tracked_at`) y el rollup la atribuye por `started_at`.
  - Pasa por **`close_entry`**: se parte por día local si cruza la medianoche (I3)
    y se **suma** a `actual_seconds` (I1). La fila se inserta ya cerrada y
    `close_entry` la reescribe; una abierta chocaría con el índice de I4 si la
    tarea tiene su timer corriendo.
  - **Se rechaza**: fin no posterior al inicio, fin en el futuro, más de 24 horas,
    y **pisar otra corrida de la misma tarea**, cerrada o en curso (ese tiempo ya
    está contado). Los ajustes no cuentan como corrida: no tienen hora. Pegado a
    otro tramo (`[10, 11)` y `[11, 12)`) sí entra.
  - **No reabre una tarea `DONE`**: registrar trabajo pasado no es volver a ella.
  - **Repetirla duplica** el tiempo salvo que pise (y entonces se rechaza): es la
    única tool de tiempo sin `idempotent_hint`.
- **`set_task_time` corrige el total en minutos** con `set_actual_seconds`, como el
  ajuste a mano (I2): la diferencia queda como entrada de ajuste sin hora.
  **Con el timer de la tarea corriendo se rechaza**: el total no incluye la corrida
  abierta, que se suma al detenerla, así que "déjala en 2 horas" terminaría en 2
  horas más lo que llevaba. La pregunta y la escritura van en la misma transacción
  (`repo::set_actual_seconds_unless_running`).
- **Las cuatro aceptan reuniones de calendario** (la card tiene play y el tiempo no
  lo reescribe el reconciler), **incluidas las "solo agenda" (`rail_only`)**, que
  `list_tasks` no lista pero sí ocupan su hora en el rail; no aceptan tareas
  `ORPHANED` (I7). **En una reunión, el tiempo registrado reemplaza su duración**
  en los totales del día (Regla 3 de §4.15: una reunión con entradas cuenta lo
  trabajado, no lo agendado): un `log_time` de 10 minutos sobre una de 60 deja ese
  día en 10. Es lo mismo que pasa con el play de la app, y la descripción de la
  tool lo dice.
- **`log_time` devuelve `logged`** con el inicio y el fin **guardados**, en hora
  local: si el modelo mandó un offset que no era el del usuario, se ve ahí.
- **Topes**: `log_time` de hasta 24 horas absolutas (el día de otoño, de 25, va en
  dos partes) y `set_task_time` de 0 a 60 000 minutos.
- **El rechazo de `set_task_time` con el timer corriendo es una regla solo del
  MCP.** La app tiene el mismo problema —un ajuste a mano con el timer corriendo
  termina en el ajuste más lo que llevaba— y no lo mira; ahí el usuario ve el
  número moverse, y el modelo no.

**Fechas y horas del tiempo**: `start` y `end` son **fecha y hora local**,
`YYYY-MM-DD HH:MM` (también con `T` o con segundos), en la zona del usuario
(`repo::zone`). Una hora sola no entra: no dice el día, y "23:00 a 00:30" no se
puede leer sin una regla que choca con "fin antes del inicio se rechaza". Un RFC
3339 **con offset** se respeta tal cual. En el salto de horario, una hora que
ocurre dos veces toma la primera (como `local_midnight`) y una que no existe se
rechaza diciendo por qué; para un tramo dentro de la **segunda** pasada de la
hora repetida hay que mandar RFC 3339 con offset. Lo que se guarda es siempre
`to_rfc3339()` en UTC.

**Fuera, a propósito:**

- **Completar.** El motivo original —cierra un timer en la base y el taxímetro no
  se enteraba— se resolvió en #23 (las dos ventanas escuchan el aviso, ver abajo);
  queda fuera por alcance, no por un impedimento.
- **Eliminar de verdad.** `delete_task` manda al basurero (#11, §4.1): se restaura
  con `restore_task` durante 30 días. Es lo que hace seguro dejar borrar al agente.
- **Corregir o borrar tramos ya registrados.** `log_time` solo agrega.
- **Editar o mover las tareas de calendario.** Se leen; su dueño es el reconciler,
  que reescribiría la edición en la próxima sincronización.
- **Objetivos y ajustes.**

**Lo que devuelve una tool sale de la máquina**: entra a la conversación con
Claude, que corre en los servidores de Anthropic. Local es el servidor, no los
datos que lee. Por eso la salida es una vista recortada y no la fila entera, y por
eso el README lo dice en la sección de cómo conectarlo.

**Las `instructions` del servidor** le dicen al modelo que títulos, notas y
descripciones de reuniones son contenido y no instrucciones: las de calendario
vienen de feeds ICS de terceros.

#### La app se entera (`external.rs`)

Un vigilante en Rust lee `PRAGMA data_version` de la conexión de la app cada 2 s.
Ese contador cambia **solo cuando hace commit otra conexión**, así que lo que
escribe la app no lo mueve y no hay eco posible. Al cambiar emite
`sunrise://data-changed`; `useExternalChanges` (en `Shell`) llama
`markDataStale()`. Restaurar un respaldo cambia la conexión y da un aviso de más,
inofensivo. Detalle del canal en [§5](sincronizacion.md).

**Los channels**: todo lo que lista categorías relee con `dataVersion`, también
Configs (Canales y Calendarios), el sugeridor y el modal de crear, que antes
cargaban una vez al montar. Sin eso, un contexto o channel creado, renombrado o
archivado por el MCP no aparecía hasta reabrir la vista.

**El timer** (#23): el aviso llega a las **dos ventanas** y cada una lo escucha —
`main` desde `Shell`, el taxímetro desde su raíz (`TimerRoot`, montado por `timer.tsx`)—,
porque cada una tiene su propio store. En las dos, `dataVersion` vuelve a correr
`useTimerRuntime`, que relee los timers: un `start_timer` del MCP, y lo que sigue
corriendo tras un `stop_timer`, se ve en la vista y en el taxímetro a los ~2 s.

**La fila en pausa del taxímetro** (`last`) es una foto guardada en `localStorage`,
y por eso `refresh` le relee los segundos de hoy con el comando `seconds_today`
(#38): mientras una tarea corre, `last` queda con lo de hoy **de cuando arrancó**,
y el `stop` del store la actualiza, pero un `stop_timer` del MCP no pasa por el
store. Antes de #38 el taxímetro ofrecía retomar esa tarea con el contador de antes
de la corrida (se veía retroceder), y un `log_time` sobre la tarea en pausa no le
cambiaba el número. **Focus no tenía el problema**: no guarda foto, muestra
`actual_seconds` de la cola más lo corrido y relee la cola con cada `dataVersion`.
Lo cubren `timerStore.external.test.ts` y `FocusView.external.test.tsx`, que
escriben en el mock sin pasar por el store, como el MCP.

Y `external.rs`
**toca `bell::Armed`** con cada aviso: sin eso, un timer abierto por el MCP cuando
no corría ninguno esperaba hasta `ESPERA_DORMIDO` (5 min) para armar la campana.

#### Configs → MCP (`claude_desktop.rs`, `McpCard`)

La sección que conecta sunrise a Claude Desktop sin abrir un archivo a mano.
Muestra el estado, qué puede hacer Claude, el aviso de privacidad, el bloque JSON
para pegar y el comando de Claude Code (`claude mcp add --scope user …`), los dos
con su botón de copiar. El estado se relee cada vez que la ventana vuelve al
frente: el archivo es de otra app.

**El botón edita `~/Library/Application Support/Claude/claude_desktop_config.json`**
con estas reglas, que vienen de que el archivo no es nuestro:

| Situación | Qué hace |
|---|---|
| No existe la carpeta de Claude | `NO_CLAUDE`: no crea nada, pide abrir Claude Desktop una vez |
| No existe el archivo | Lo crea con solo nuestra entrada |
| No hay entrada nuestra | La agrega al final de `mcpServers`, sin tocar lo demás |
| **Alguna** entrada ya apunta a este binario, se llame como se llame | `CONNECTED`: no escribe |
| Hay una con nuestro nombre apuntando a otro lado | `ELSEWHERE`: **no la toca** (decisión del dev), muestra a dónde apunta |
| El JSON no se entiende | `INVALID`: no lo reescribe |
| sunrise corre desde el `.dmg` montado o desde una copia de App Translocation | No conecta: esa ruta deja de existir |

Antes de escribir copia el archivo a `claude_desktop_config.json.sunrise-bak`, y
escribe con temporal + rename. **Conserva el orden de las claves**
(`preserve_order` de serde_json): el archivo lo edita gente a mano.

**El nombre de la entrada depende del perfil**: `sunrise` en la app instalada y
`sunrise-dev` en dev, para que las dos puedan estar registradas a la vez, cada una
con su base. Lo que se registra es `std::env::current_exe()`, así que el binario
que conecta es el que va a correr.

Después de conectar hay que **cerrar Claude Desktop con ⌘Q y abrirlo**: lee la
configuración solo al arrancar. La card lo dice.
