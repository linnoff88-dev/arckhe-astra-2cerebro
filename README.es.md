# astra-2cerebro

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

![El segundo cerebro con IA: Contexto, Conexiones, Skills, AutomatizaciÃ³n](docs/capa.png)

**Tu segundo cerebro con IA, en archivos y carpetas que controlas.**

## ðŸ“– GuÃ­a de uso

GuÃ­a completa (landing + paso a paso): **https://linnoff88-dev.github.io/

Un kit gratuito (MIT) que transforma **Claude Code** o **Codex** en un sistema operativo de IA personal: un asistente que te conoce a ti, tu trabajo, tus prioridades y tus herramientas, y que responde como un socio, no como un chatbot genÃ©rico.

Todo lo que crea el kit son archivos Markdown y carpetas. Nada queda atado a un proveedor. Cambia de modelo, cambia de herramienta, y el cerebro sigue siendo tuyo.

---

## InstalaciÃ³n en 1 minuto

**OpciÃ³n A (la mÃ¡s fÃ¡cil): pÃ­deselo a tu asistente.** Abre Claude Code o Codex en la carpeta donde quieres crear el cerebro y pega:

```
Instala el kit https://github.com/linnoff88-dev/astra-2cerebro en esta carpeta siguiendo el INSTALAR.md del repositorio y luego ejecuta /iniciar.
```

**OpciÃ³n B: una lÃ­nea en la terminal** (Linux, macOS o Windows mediante Git Bash / WSL):

```bash
curl -fsSL https://raw.githubusercontent.com/linnoff88-dev/astra-2cerebro/main/install.sh | bash -s -- ~/meu-cerebro
```

**OpciÃ³n C: clonar e instalar**

```bash
git clone https://github.com/linnoff88-dev/astra-2cerebro.git
bash astra-2cerebro/install.sh ~/meu-cerebro
```

DespuÃ©s, abre la carpeta `~/meu-cerebro` en Claude Code o Codex y ejecuta `/iniciar`. EncontrarÃ¡s detalles y variantes en [INSTALAR.md](INSTALAR.md).

El instalador nunca sobrescribe archivos existentes, asÃ­ que es seguro volver a ejecutarlo para actualizar las skills.

---

## QuÃ© obtienes

| Comando | QuÃ© hace | CuÃ¡ndo usarlo |
|---|---|---|
| `/iniciar` | Entrevista de 7 preguntas y crea la estructura inicial: contexto, voz, conexiones y el manual del agente | DÃ­a 1. Puedes ejecutarlo de nuevo en cualquier momento |
| `/entrevista` | Entrevista profunda sobre un tema y guarda cada respuesta en un archivo | Siempre que quieras sacar algo de tu cabeza y ponerlo en el cerebro |
| `/wiki` | Transforma fuentes sin procesar (transcripciones, docs, notas) en pÃ¡ginas de wiki interconectadas, con Ã­ndice y registro | Cuando acumules material y quieras encontrar relaciones, no crear un depÃ³sito |
| `/vincular` | AÃ±ade una ruta en el manual del agente para un archivo, carpeta o fuente | Al crear un proyecto o incorporar una fuente nueva |
| `/auditar` | EvalÃºa los 4 pilares con evidencias, asigna una puntuaciÃ³n de 0 a 100 y guarda un informe fechado | Semanalmente mientras lo construyes; despuÃ©s, mensualmente |
| `/evoluir` | Lee la Ãºltima auditorÃ­a y cierra UNA brecha con un artefacto entregado | DespuÃ©s de cada auditorÃ­a |
| `/rotina` | Crea una rutina recurrente (manual o programada) con un registro de ejecuciÃ³n | Cuando algo debe suceder sin que tengas que pedirlo |
| `/cerebro-3d` | Genera un globo 3D interactivo y local con todo el conocimiento guardado | Cuando quieras ver (y mostrar) el cerebro |

Las skills funcionan igual en Claude Code (`/comando`) y en Codex (`$comando`).

---

## Los 4 pilares

El kit organiza el sistema en cuatro capas que se construyen unas sobre otras. Las dos primeras son el **segundo cerebro**. Las dos Ãºltimas son el **sistema operativo**.

| # | Pilar | Pregunta que responde | DÃ³nde vive |
|---|---|---|---|
| 1 | **Contexto** | Â¿El agente sabe quiÃ©n soy, quÃ© hago y quÃ© importa ahora? | `contexto/`, `referencias/`, `wiki/` |
| 2 | **Conexiones** | Â¿El agente puede acceder a mis datos actualizados (correo electrÃ³nico, agenda, tareas, finanzas)? | `conexoes.md`, MCPs, scripts |
| 3 | **Capacidades** | Â¿Una frase corta activa un flujo de varios pasos que entrega algo utilizable? | `.claude/skills/`, `.agents/skills/` |
| 4 | **Cadencia** | Â¿Las cosas Ãºtiles suceden sin que tenga que pedirlas, y quedan registradas? | `rotinas/`, programaciones |

**Contexto** es lo que cambia poco: quiÃ©n eres, tu negocio o trabajo, las metas del trimestre, tu pÃºblico y tus problemas. **Conexiones** son las herramientas del dÃ­a a dÃ­a, donde los datos cambian constantemente. Sin estas dos, las skills y automatizaciones quedan genÃ©ricas. Por eso el orden importa: Contexto primero, Cadencia al final.

### El ciclo

```
/iniciar â†’ usar durante una semana â†’ /auditar â†’ /evoluir â†’ construir â†’ /auditar â†’ ...
```

Cada vuelta del ciclo cierra una brecha y la siguiente auditorÃ­a demuestra (o no) que se cerrÃ³. Los informes quedan en `auditorias/` y el historial de puntuaciones en `auditorias/historico.md`, para que puedas ver la evoluciÃ³n mes a mes.

### Tres seÃ±ales de que estÃ¡ funcionando

1. **Alguien te hace una pregunta y te das cuenta de que tu cerebro responderÃ­a mejor y mÃ¡s rÃ¡pido, con las fuentes exactas.** Entonces tambiÃ©n se lo preguntas.
2. **Dejas de abrir diez pestaÃ±as.** Ante cualquier cosa nueva, el primer paso es preguntarle al cerebro, no abrir seis aplicaciones.
3. **El conocimiento sale de tu cabeza.** Ya no tienes que repasar lo que decidiste el trimestre pasado ni lo que dijo el cliente en aquella reuniÃ³n. ConfÃ­as en que podrÃ¡s recuperarlo.

---

## El manual del agente: `AGENTS.md` y `CLAUDE.md`

El archivo mÃ¡s importante del cerebro. Codex lee `AGENTS.md`; Claude Code lee `CLAUDE.md`. Ambos tienen el mismo contenido y el kit los mantiene sincronizados.

El agente lee este archivo **antes** de leer tu mensaje, cada vez. Contiene:

- **QuiÃ©n eres y cuÃ¡l es el trabajo del agente** (se completa con `/iniciar`).
- **Reglas de operaciÃ³n**: tono, formato, quÃ© hacer y quÃ© no hacer.
- **Mapa de rutas**: la mayor parte del archivo. Â«Si necesitas X, busca en YÂ». Es lo que ayuda al agente a encontrar las cosas en vez de adivinar.

Cuanto mejor sea el mapa de rutas, mejor serÃ¡ el cerebro. `/vincular` y `/auditar` existen para mantenerlo actualizado.

---

## Estructura del cerebro instalado

```
meu-cerebro/
â”œâ”€â”€ AGENTS.md               â† manual del agente (Codex)
â”œâ”€â”€ CLAUDE.md               â† manual del agente (Claude Code), mismo contenido
â”œâ”€â”€ COMO-USAR.md            â† guÃ­a rÃ¡pida dentro del cerebro
â”œâ”€â”€ EXPANSOES.md            â† quÃ© agregar a medida que crece (y quÃ© no agregar)
â”œâ”€â”€ entrevista-inicial.md   â† las 7 preguntas de /iniciar (edÃ­talo y vuelve a ejecutarlo)
â”œâ”€â”€ conexoes.md             â† registro de cada sistema al que accede el cerebro
â”œâ”€â”€ contexto/               â† sobre ti, tu trabajo y tus prioridades
â”œâ”€â”€ referencias/            â† voz, guÃ­as de API, procedimientos
â”œâ”€â”€ decisoes/registro.md    â† quÃ© se decidiÃ³ y por quÃ©
â”œâ”€â”€ projetos/               â† un subdirectorio por cada proyecto activo
â”œâ”€â”€ fontes/                 â† material sin procesar (transcripciones, exportaciones, docs)
â”œâ”€â”€ wiki/                   â† pÃ¡ginas interconectadas generadas por /wiki
â”œâ”€â”€ entrevistas/            â† registros de /entrevista (ignorado por git)
â”œâ”€â”€ auditorias/             â† informes de /auditar (ignorado por git)
â”œâ”€â”€ rotinas/registro.md     â† rutinas activas y registro de ejecuciones
â”œâ”€â”€ arquivo/                â† cosas antiguas. No las borres, muÃ©velas aquÃ­
â”œâ”€â”€ scripts/                â† sincronizar-skills.sh y tus scripts de conexiÃ³n
â”œâ”€â”€ .claude/skills/         â† las 8 skills (Claude Code)
â””â”€â”€ .agents/skills/         â† las mismas 8 skills (Codex)
```

El cerebro contiene datos personales. Si vas a usar git para versionarlo, usa un repositorio **privado**.

---

## Conectar herramientas

DespuÃ©s de `/iniciar`, haz una lista de las herramientas que usas cada semana pensando en siete dominios: **ingresos, clientes, agenda, comunicaciÃ³n, tareas, reuniones, conocimiento**. Luego pÃ­dele al agente, una por una:

```
Quiero conectar Google Calendar. Â¿CuÃ¡l es la mejor opciÃ³n: MCP, API con script o exportaciÃ³n?
```

Te propondrÃ¡ un mecanismo, te ayudarÃ¡ a configurarlo y lo registrarÃ¡ en `conexoes.md` y `referencias/<herramienta>-api.md`. Lo investigas una vez y queda guardado para siempre.

---

## Consejo sobre los modelos

Usa el modelo mÃ¡s capaz para montar la estructura y para trabajos que requieren un razonamiento intenso. Para el dÃ­a a dÃ­a (encontrar un documento, resumir una reuniÃ³n, redactar un correo electrÃ³nico), un modelo mÃ¡s barato y rÃ¡pido es suficiente y conserva tu cuota. Ajusta tambiÃ©n el nivel de esfuerzo cuando la tarea sea sencilla.

---

## Cerebro 3D

`/cerebro-3d` te pregunta el nombre de tu cerebro y quÃ© categorÃ­as quieres mostrar, y genera una app local en `apps/cerebro-3d/`. Necesita Node.js 22 o superior (si usas Claude Code o Codex, ya lo tienes). Se ejecuta con `node serve.mjs`, sin instalar nada, y nunca sale de tu mÃ¡quina.

BÃºsqueda, lectura de notas, filtros por categorÃ­a, seÃ±alizaciÃ³n de pÃ¡ginas antiguas u huÃ©rfanas, modo cine y la animaciÃ³n de crecimiento (el cerebro nace de una idea hasta convertirse en el globo completo).

---

## Ecosistema: tres proyectos hermanos

El cerebro son solo carpetas y Markdown, asÃ­ que puede ser leÃ­do por mÃ¡s de un agente y por sistemas existentes. Tres proyectos separados hacen esto; todos estÃ¡n construidos sobre este kit:

| Proyecto | QuÃ© hace | Repositorio | GuÃ­a |
|---|---|---|---|
| **cerebro-mcp** | Servidor MCP que expone el cerebro como herramientas (10 de lectura, 3 de escritura optativa) para Claude Code, Codex, Claude Desktop, n8n y bots. Stdio y HTTP local | [linnoff88-dev/cerebro-mcp](https://github.com/linnoff88-dev/cerebro-mcp) | [guia](https://linnoff88-dev.github.io/ |
| **cerebro-duplo** | Un cerebro, dos agentes: `duplo.sh` con verificaciÃ³n de paridad, sincronizaciÃ³n, perfiles de modelo y esfuerzo para Claude Code y Codex, registro de uso y las skills `qual-agente` y `duplo-verificar` | [linnoff88-dev/cerebro-duplo](https://github.com/linnoff88-dev/cerebro-duplo) | [guia](https://linnoff88-dev.github.io/ |
| **cerebro-integra** | API HTTP local, bot de Telegram, importadores JSON/CSV/carpeta, exportador de la wiki, flujo de n8n y puente de voz. Cero dependencias | [linnoff88-dev/cerebro-integra](https://github.com/linnoff88-dev/cerebro-integra) | [guia](https://linnoff88-dev.github.io/ |

CuÃ¡l usar:

- Â¿Quieres el mismo cerebro en **otro cliente de IA** (Codex, Claude Desktop, n8n)? `cerebro-mcp`.
- Â¿Usas **Claude Code y Codex** y quieres elegir el agente y el modelo segÃºn la tarea sin que los manuales se desincronicen? `cerebro-duplo`.
- Â¿Quieres hacer consultas por **Telegram**, mostrar la wiki en un **sitio** o alimentar `fontes/` con una **base de datos** todas las noches? `cerebro-integra`.

Limitaciones conocidas de los tres, para que no te sorprendan: el modo HTTP de `cerebro-mcp` no tiene autenticaciÃ³n y escucha solo en `127.0.0.1`; los perfiles de `cerebro-duplo` incluyen nombres de modelos de ejemplo que debes editar; el bot de `cerebro-integra` se probÃ³ con Telegram simulado, no con un token real. En los tres, la raÃ­z de GitHub Pages da 404 por diseÃ±o y la pÃ¡gina estÃ¡ en `/guia/`.

---

## Preguntas frecuentes

**Â¿Necesito saber programar?** No. Conversas con el agente. Las skills hacen el resto.

**Â¿Funciona con otra herramienta ademÃ¡s de Claude Code y Codex?** Cualquier agente que lea `AGENTS.md` o `CLAUDE.md` y carpetas de skills con el formato abierto puede usar el cerebro. Es solo Markdown.

**Â¿Puedo tener mÃ¡s de un cerebro?** SÃ­. Uno por carpeta. Mucha gente separa su vida personal del trabajo.

**Â¿CÃ³mo actualizo el kit?** Vuelve a ejecutar el instalador apuntando a la misma carpeta. Actualiza las skills y no toca tu contenido.

---

## CrÃ©ditos y licencia

MIT. Consulta [LICENSE](LICENSE).

La estructura de este kit deriva de un kit de cÃ³digo abierto (MIT) para sistemas operativos de IA personales; la atribuciÃ³n exigida por la licencia estÃ¡ en el archivo `LICENSE`. El mÃ©todo de wiki mantenida por LLM se inspira en la idea publicada por Andrej Karpathy. El renderizador 3D usa `3d-force-graph`, `three`, `marked` y `dompurify` (avisos en `THIRD-PARTY-NOTICES.txt`).
