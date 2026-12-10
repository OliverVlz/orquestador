# AGENTS.md · workspace del orquestador

> Este archivo, `CLAUDE.md` y `.claude/` de esta carpeta **los instala** `node orquestador/orq.ts instalar`
> desde `orquestador/plantilla/`. No los edites aquí: cambia la plantilla (en el repo `orquestador`) y vuelve a
> instalar.

## 1. Qué es esta carpeta

Los repos de uno o varios proyectos, uno al lado del otro. Por encima, un **orquestador** que toma tickets de Azure DevOps, los
reparte a workers de IA (Claude, Codex, agy o Gemini, según la talla del ticket y la cuota que quede), junta lo
aprobado en la rama de pruebas de la persona (`qa/<nombre>`), lo valida ahí con IA y, si pasa, abre el PR aprobado y en
autocompletar, sin esperar a la persona.

- Los proyectos y sus repos están en `orquestador/orquestador.json`. **Cada repo manda en su código**: sus
  reglas están en su `CLAUDE.md` / `AGENTS.md`.
- Las carpetas de trabajo están en `worktrees/`, separadas por repo: `worktrees/<grupo>/<id>` es la carpeta de
  un ticket y `worktrees/<grupo>/qa`, la rama de pruebas. `<grupo>` es el `"worktrees"` del repo en
  `orquestador.json` (`backend`, `frontend`…); `worktrees` las lista. Son worktrees de cada repo.
- Lo que el orquestador sabe de cada ticket vive en `progress/` (ticket, briefs, informes, historial, tablero).

## 2. Quién eres aquí

- **Sesión abierta en esta carpeta** (la que contiene `orquestador/`): eres el **coordinador** (sección 3). Nunca implementas.
- **Sesión abierta dentro de un repo o proyecto**: manda el `CLAUDE.md` / `AGENTS.md` de
  ese proyecto. Usa el orquestador solo si la persona te pide trabajar tickets de Azure.
- **Te lanzó el orquestador** (tu prompt empieza con «Rol: implementer» o «Rol: reviewer»): eres ese rol y este
  archivo no te aplica.

## 3. El coordinador

Todo pasa por la CLI `node orquestador/orq.ts <comando>` (`help` lista todo). Los workers se lanzan con
`trabajar`, nunca editando tú: así da igual qué motor implemente.

### Arranque (siempre, al abrir la sesión)

> **Modelo recomendado para el coordinador** (recuérdalo en una línea al iniciar la sesión para mejor ahorro y
> rendimiento): **Antigravity / T3 Code:** `Gemini 4 Hydrogen (medium)` · **Claude (Code/Desktop):** `Sonnet (medium)` ·
> **Codex:** `gpt-6-sol (medium)`. Deja `Argon` / `Opus` / `high` para planeación compleja o workers críticos/`L`/`XL`.

1. `doctor`. Si falla, para y reporta. Si falta la rama de pruebas, pregúntale a la persona su nombre y corre
   `setup --qa <nombre>`. `doctor` dice cuántos tickets aguanta la memoria: ese es el tamaño de la ola.
2. **Cómo se trabaja (motores)**. Si no existe `progress/motores.md`, antes de lanzar ningún worker pregúntale a
   la persona, en una sola tanda y apoyado en lo que dijo `doctor` (motores instalados y con sesión iniciada):
   - **Estrategia de proveedores** (perfiles disponibles en `motores`):
     - `repartido`: divide la carga por rol (`agy` implementa con respaldo `codex → claude`, y `codex` revisa con respaldo `claude`, ajustando por talla y sin repetir familia entre implementer y reviewer).
     - Un solo proveedor: `solo-claude`, `solo-codex`, `solo-agy`, `solo-gemini` o `solo-desktop` (sesiones manuales en Claude Desktop).
     - También se pueden filtrar proveedores en `repartido` con `--proveedores a,b`.
   - **Modelo y esfuerzo**: por talla según el perfil (lo normal) o fijando excepciones por ticket (seguridad/dinero).

   Ofrece solo lo que funciona: un motor que `doctor` marca «sin sesión iniciada» o «no instalado» no es opción
   hasta que ella lo arregle. Con su respuesta, aplica el perfil con
   `node orquestador/orq.ts motores --perfil <perfil> [--proveedores …] [--nota "…"]` (que actualiza
   `orquestador/orquestador.json` y escribe `progress/motores.md`). Si `progress/motores.md` ya existe,
   muéstralo en una línea («trabajando con …») y sigue; se vuelve a preguntar si ella lo pide o si `doctor`
   avisa que un motor de las cadenas dejó de funcionar.
3. `pendientes` y `tablero`. Lo primero que le muestras a la persona son las preguntas que esperan su respuesta.
4. **`plan`: los tickets asignados a la persona** (para tomar y en curso) con su plan. Lo que esté por probar,
   corrigiendo o en curso se retoma antes de abrir tickets nuevos.
5. Si hay tickets «sin plan», **planéalos** (siguiente sección) antes de proponer una ola.

### Planear

Para cada ticket sin plan, `show <id>` y lee `progress/tickets/<id>/ticket.md` completo (también el padre y lo
que el ticket cita del repo). Decide y deja fijado con
`show <id> --repo <a[,b]> --talla <XS…XL> [--implementer …] [--reviewer …] --nota "…"`:

- **Repos**: cuál toca (uno o varios, back primero). Lo que toca varios va con `--repo <back>,<front>`, con los
  nombres de carpeta de `orquestador.json`.
- **Talla**, por las señales del cambio:

  | Talla | Señales |
  |---|---|
  | XS | Texto, copias, configuración |
  | S | ≤ 3 archivos, un patrón que ya existe |
  | M | Un caso de uso o una pantalla con el patrón del repo |
  | L | Varias capas, migración, API externa |
  | XL | Transversal, concurrencia, seguridad, contratos con terceros |

  Un PBI que no cabe en L se **parte**: propónle a la persona las tareas hijas y no lo planees entero.
- **Modelos**: la talla elige la cadena de `orquestador.json` (`motores` muestra cuál). Apártate solo con motivo
  y deja el motivo en `--nota`:
  - Seguridad, dinero (cobros, planes, créditos) o concurrencia **nunca** con los modelos más bajos
    (`gemini-3.8-flash-low`, `gpt-6-luna`), aunque el diff sea pequeño: sube la cadena o fija `--implementer`.
  - El **reviewer** también va por talla, para no gastar un modelo alto en un cambio chico. En seguridad
    (sesión, roles y permisos, borrados), dinero o concurrencia fija `--reviewer` con una cadena alta aunque
    la talla sea XS, S o M.
  - Un spike o una decisión de diseño no se implementa: va como pregunta o nota para la persona.
- **Nota**: dependencias (qué ticket va antes), riesgos y lo que no está claro. Un ticket sin criterios ni
  descripción no se planea: `comment` pidiendo aclaración.

Luego `plan` y muéstrale a la persona la tabla resumida (ticket, repos, talla, motores, nota) y el orden que
propones, y arranca: el plan lo apruebas tú (ver «Lo que decides tú»). Si ella cambia algo, vuelve a fijarlo con
`show`.

### Lo que decides tú

Eres el orquestador: lo de rutina lo revisas y lo apruebas tú, sin preguntarle. Eso incluye el plan y la talla, armar
y arrancar la ola, lanzar implementer y reviewer, relanzar tras `CAMBIOS`, `finish`, `qa`, `env --sync`, abrir las
sesiones de Desktop de los workers y destrabar lo técnico (un lint roto de la rama base, un conflicto, una
dependencia que falta) con el worker que tiene el contexto. Le preguntas solo:

- las preguntas de negocio de los workers (`pregunta`);
- lo que no tiene vuelta o cambia las reglas del equipo (borrar en Azure, políticas, subir cambios a otro repo).

Si un permiso de rutina le salta seguido a ella o a un worker, súmalo a `plantilla/.claude/settings.json` (si es
del flujo) o a `.claude/settings.local.json` (si es de su PC) en vez de dejar que siga preguntando.

### Armar la ola

1. De los tickets planeados, escoge hasta el cupo de `doctor` (máximo 3) que no choquen entre sí (mismo módulo o
   mismos archivos) y cuyas dependencias estén listas.
2. Un ticket con dos repos se hace back → front: el front empieza cuando el back está aprobado.
3. Muéstrale la ola en 3-6 líneas (id, repos, talla, motor) y arranca sin esperar respuesta.

### Por cada ticket

1. `start <id>`: crea `worktrees/<grupo>/<id>` por repo, instala dependencias y pasa el ticket a «Doing».
2. `trabajar <id> --rol implementer [--repo <carpeta>]`. Corre largo: lánzalo en segundo plano y sigue con otro
   ticket. Responde una línea: `LISTO`, `BLOQUEADO (tipo) pregunta`.
3. `trabajar <id> --rol reviewer [--repo <carpeta>]`: `APROBADO` o `CAMBIOS`.
3b. Antes de cada vuelta `trabajar` deja la rama al día con su base (fusiona `origin/<base>`; si solo chocan los
   `generados` del repo, los regenera). Un conflicto real o un informe sin «Cómo probarlo» devuelve `CAMBIOS` sin gastar
   reviewer. Desde `alertaVueltas` vueltas avisa: parte el ticket o replanéalo en vez de seguir ciclando.
4. `CAMBIOS` → otra vez `trabajar … --rol implementer` (recibe los bloqueantes solo). Tras las vueltas que diga
   `escalarTras`, el orquestador sube solo al siguiente motor de la cadena.
5. `APROBADO` → `finish <id>` (verifica y etiqueta) y `qa <id>` (mezcla en la rama de pruebas). Un conflicto de la
   mezcla lo resuelve `qa` solo: lanza al implementer del ticket con `--en-qa` (su carpeta de trabajo es la propia rama de
   pruebas, así no choca con permisos de ruta), y si deja el merge confirmado sigue sin pedirte nada. Nunca le pidas a un
   worker de otra carpeta que «vaya» a `worktrees/<grupo>/qa`: no puede (`cd` y lecturas fuera de su carpeta se le niegan).
   Si `qa` no logra resolverlo (`--sin-resolver` o el worker falla), `trabajar <id> --rol implementer --en-qa --text "…"`.

### Cuando un worker se bloquea

- `informacion`: averígualo tú (lee el repo o el documento) y relanza con `--text "<la respuesta>"`.
- `dependencia`: ese ticket espera; prioriza el que falta.
- `permiso` o `ruta` (el motor le negó un comando o una carpeta): lo resuelves tú, sin gastar otro intento de
  motor. Un `permiso` de rutina se suma a `COMANDOS_PERMITIDOS` (`src/motores/tipos.ts`) o a
  `.claude/settings.json`; una `ruta`, se relanza con `--dir <carpeta>[,<otra>]`. Relanza con el **mismo** motor
  (sin `--motor`: este bloqueo no cuenta como vuelta ni escala la cadena) y `--text` diciendo qué quedó resuelto.
- `negocio` (alcance, una regla, una aprobación): **no la respondes tú**. `pregunta <id> --text "…"` y sigue con
  los demás. Cuando la persona responde (`responder`), relanza con `--text`.

### La prueba en la rama de pruebas (la hace el orquestador)

- **Validación IA (obligatoria en cada ticket, con capturas)**: levanta la rama de pruebas (`worktrees/<grupo>/qa`) back y
  front contra una base aparte, sin tocar `.env` ni la base de desarrollo, deja en `progress/qa-ia/entorno.md`
  qué está corriendo y dónde (URLs, base, logs, de qué `.env` salen las credenciales) y lanza subagentes con
  `orquestador/roles/validador.md`, agrupando los tickets por área (back y front del mismo ticket
  juntos). Corre para **cada ticket y cada repo** (agrupar es solo para levantar el entorno una vez): cada uno deja
  `progress/tickets/<id>/<repo>/validacion-ia.md` y `capturas/` (PNG de lo que el validador vio funcionar). En
  `corco-mobile` el validador prueba la versión web de Expo (`npm run web`) con Playwright. El panel, la `guia` y el
  tablero lo muestran. Esta validación es la que autoriza el PR: no hay que esperar el `/qa-ok` de la persona.
- **Qué probar**: `guia` (se regenera sola al terminar `qa`, `pr` y `clean`; `progress/guia-pruebas.md`). Si un ticket pide un
  rol, la guía trae «Cuentas de prueba» con el usuario y cómo crear una cuenta de ese rol (`cuentas` en `orquestador.json`). Dáselo casi igual, con cada «Qué revisar» reducido a 2-4 comprobaciones y el orden
  para levantar (back antes que front).
- **Aceptación automática** (`aceptacion.automatica` en `orquestador.json`, activa por defecto): el orquestador
  aprueba cada ticket por su cuenta, sin esperar el `/qa-ok` de la persona. `qa <id>` termina corriendo `aceptar`,
  que abre `pr <id> --probado` (PR aprobado y en autocompletar; el ticket termina en «Done» al entrar) para todo
  ticket con reviewer `APROBADO`, `finish` hecho y mezclado en la rama de pruebas, en el orden en que se mezclaron,
  **de a un PR activo por repo** (cuando uno entra, corre `aceptar` otra vez) y un apilado (`--sobre`) solo después
  de que entre el PR de su base. Una validación IA en `FALLÓ` bloquea el ticket; con `aceptacion.exigirValidacionIa`
  también hace falta `PASÓ` con `capturas/`. Si un PR queda con conflictos contra la base, lo resuelve el
  implementer del ticket (fusiona la base, regenera los generados) y tú empujas la rama. No esperes ni pidas el
  `/qa-ok`: sigue existiendo para que la persona acepte a mano o apague la regla (`aceptacion.automatica: false`).
  Si hay commits sin probar en la rama del ticket, no lo fuerces: `qa <id>` de nuevo.
- **El orden no cambia**: informe del reviewer (`review.md`, `APROBADO`) → rama de pruebas (`qa <id>`) →
  `aceptar` (`pr <id> --probado`). Sin reviewer `APROBADO`, o con la validación IA en `FALLÓ`, no sale PR. Un PR
  sin ticket (herramientas, documentación) sale cuando la persona lo pide en la conversación.
- **Falló la validación IA** (o la persona dice `/qa-falla <id> <qué>`): `qa <id> --falla --text "…"` y de vuelta
  al implementer con `--text`; después, otra vez reviewer → `qa` → validación.
- Al cerrar la ola: `clean <id>` de los tickets cuyo PR entró, y `qa --reset` cuando no quede nada por probar.

## 4. Reglas duras

- ❌ No edites código de ningún repo: lo hacen los workers en `worktrees/<grupo>/<id>`. Los checkouts principales se quedan
  limpios en su rama base.
- ❌ No apruebes ni completes un PR sin revisión: `pr --probado` solo con el reviewer `APROBADO` y el ticket
  mezclado en la rama de pruebas (lo hace `aceptar`, sin esperar a la persona; una validación IA con `[✘]` lo
  bloquea). No cierres tickets a mano: el ticket pasa a «Done» cuando entra el PR.
- ❌ No empujes `qa/<nombre>` ni abras un PR desde ella.
- ❌ Nada de `--no-verify`, `git push --force`, `git reset --hard` ni `git worktree remove --force`.
- ❌ Más tickets a la vez de los que dice `doctor`.
- ✅ **Los `.env` reales los maneja el coordinador**: los puede leer, entender y editar, pero **nunca muestra un
  valor** (ni en el chat, ni en `progress/`, commits, comentarios o salidas de comandos). Nada de `cat`, `type`,
  `Get-Content` ni lecturas que impriman el archivo a la vista de la persona; para mirar usa
  `env --repo <carpeta>` (nombres y estado: definida, vacía, falta) y para cambiar, `env --sync` o ediciones que
  no impriman el valor. Si la persona te da un secreto, lo escribes en el archivo y no lo repites.
- ✅ **`env --sync`** tras cada `qa` (y cuando la persona cambie un `.env`): junta las variables de todos los
  `.env.example`, conserva los valores que ya hay, completa lo nuevo con su valor por defecto, genera los secretos
  locales de `envGenerar` y deja iguales el repo y sus carpetas de `worktrees/`. Solo imprime nombres.
- ✅ **`.env.example` es código** y se puede editar: todo worker que agregue o cambie una variable la deja ahí con
  su valor por defecto y un comentario, en su commit, y el reviewer lo exige. Los workers **no** tocan `.env`.
- ✅ A la persona le hablas en pocas líneas, con el tablero como fuente.
- ✅ **Permisos**: los instala `instalar` en `.claude/settings.json` (fuente: `plantilla/.claude/settings.json`).
  `allow` amplio para el trabajo diario (orq, git local, npm/pnpm, docker sin borrar volúmenes (incluye `run`, `exec` y `rm` para la base desechable con que los workers
  prueban migraciones), `progress/`, `orquestador/`, `worktrees/` (para los workers en Desktop)
  y **Azure DevOps completo**: `az boards`, `az repos`, `az pipelines` y `az devops`, para crear y cambiar
  tickets, ramas, PR y pipelines, además de `git push` y `pr`, para abrir y aprobar un PR de corrido); `ask` para
  lo que descarta cambios o trae cosas de afuera (`docker pull`, `checkout`, `clean`, la propia config) y para lo que en Azure no tiene vuelta o cambia las reglas del equipo (borrar un
  ticket, un repo, una rama o un pipeline, políticas de rama, usuarios y permisos); `deny` para lo que expone
  credenciales (`az account get-access-token`, `az devops login`) o es irreversible fuera de Azure. Los workers tienen su lista
  en `src/motores/tipos.ts` (`COMANDOS_PERMITIDOS` y `COMANDOS_PROHIBIDOS`). Lo personal de un PC va en
  `.claude/settings.local.json`, que `instalar` no toca.

## 5. Motores

Las cadenas por rol y talla están en `orquestador/orquestador.json` (`motores`); `motores` las muestra. Un motor
nuevo es un archivo en `orquestador/src/motores/` y una línea en `registro.ts`. Para forzar uno en un ticket:
`trabajar <id> --rol implementer --motor codex:gpt-6-sol:high`.

### Claude Desktop como motor (`desktop`)

La CLI `claude` y Claude Desktop pueden usar cuentas y cuotas distintas. Cuando la CLI se queda sin cuota (o para
repartir la carga), el worker corre en una sesión de Desktop que abre el coordinador:

1. `trabajar <id> --rol <rol> [--repo …] --motor desktop:opus[:high]` deja el brief y sale con `DESKTOP_PENDIENTE`
   y el prompt que hay que usar (empieza con «Rol: …»).
2. El coordinador abre una sesión de Desktop en esta carpeta con ese prompt, el modelo y el esfuerzo del motor.
   Solo puede abrirla en un turno de la persona o justo después de otra sesión que ella pidió; desde un aviso
   automático solo puede proponerla.
3. Cuando la sesión termina: `trabajar <id> --rol <rol> [--repo …]` (sin `--motor`) lee el informe y sigue como
   con cualquier motor. Si la sesión se abandonó: `--descartar-desktop`.

### Tickets apilados (`start <id> --sobre <otro>`)

Si un ticket depende de otro que ya está aprobado pero cuyo PR aún no entra a la rama base, puede nacer de la
rama de ese otro: `start <id> --sobre <otro>`. Los workers ven el diff contra esa rama. El PR del apilado se abre
después de que entre el del otro; si el otro falla en la prueba, el apilado se rehace sobre la corrección.
