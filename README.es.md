ï»¿# astra-2cerebro

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

![El segundo cerebro con IA: Contexto, Conexiones, Skills, AutomatizaciêÂ³n](docs/capa.png)

**Tu segundo cerebro con IA, en archivos y carpetas que controlas.**

## ê°Å¸ââ GuêÂ­a de uso

GuêÂ­a completa (landing + paso a paso): **https://linnoff88-dev.github.io/arckhe-astra-2cerebro/

Un kit gratuito (MIT) que transforma **Claude Code** o **Codex** en un sistema operativo de IA personal: un asistente que te conoce a ti, tu trabajo, tus prioridades y tus herramientas, y que responde como un socio, no como un chatbot genêÂ©rico.

Todo lo que crea el kit son archivos Markdown y carpetas. Nada queda atado a un proveedor. Cambia de modelo, cambia de herramienta, y el cerebro sigue siendo tuyo.

---

## InstalaciêÂ³n en 1 minuto

**OpciêÂ³n A (la mêÂ¡s fêÂ¡cil): pêÂ­deselo a tu asistente.** Abre Claude Code o Codex en la carpeta donde quieres crear el cerebro y pega:

```
Instala el kit https://github.com/linnoff88-dev/arckhe-astra-2cerebro en esta carpeta siguiendo el INSTALAR.md del repositorio y luego ejecuta /iniciar.
```

**OpciêÂ³n B: una lêÂ­nea en la terminal** (Linux, macOS o Windows mediante Git Bash / WSL):

```bash
curl -fsSL https://raw.githubusercontent.com/linnoff88-dev/arckhe-astra-2cerebro/main/install.sh | bash -s -- ~/meu-cerebro
```

**OpciêÂ³n C: clonar e instalar**

```bash
git clone https://github.com/linnoff88-dev/arckhe-astra-2cerebro.git
bash arckhe-astra-2cerebro/install.sh ~/meu-cerebro
```

DespuêÂ©s, abre la carpeta `~/meu-cerebro` en Claude Code o Codex y ejecuta `/iniciar`. EncontrarêÂ¡s detalles y variantes en [INSTALAR.md](INSTALAR.md).

El instalador nunca sobrescribe archivos existentes, asêÂ­ que es seguro volver a ejecutarlo para actualizar las skills.

---

## QuêÂ© obtienes

| Comando | QuêÂ© hace | CuêÂ¡ndo usarlo |
|---|---|---|
| `/iniciar` | Entrevista de 7 preguntas y crea la estructura inicial: contexto, voz, conexiones y el manual del agente | DêÂ­a 1. Puedes ejecutarlo de nuevo en cualquier momento |
| `/entrevista` | Entrevista profunda sobre un tema y guarda cada respuesta en un archivo | Siempre que quieras sacar algo de tu cabeza y ponerlo en el cerebro |
| `/wiki` | Transforma fuentes sin procesar (transcripciones, docs, notas) en pêÂ¡ginas de wiki interconectadas, con êÂ­ndice y registro | Cuando acumules material y quieras encontrar relaciones, no crear un depêÂ³sito |
| `/vincular` | AêÂ±ade una ruta en el manual del agente para un archivo, carpeta o fuente | Al crear un proyecto o incorporar una fuente nueva |
| `/auditar` | EvalêÂºa los 4 pilares con evidencias, asigna una puntuaciêÂ³n de 0 a 100 y guarda un informe fechado | Semanalmente mientras lo construyes; despuêÂ©s, mensualmente |
| `/evoluir` | Lee la êÂºltima auditorêÂ­a y cierra UNA brecha con un artefacto entregado | DespuêÂ©s de cada auditorêÂ­a |
| `/rotina` | Crea una rutina recurrente (manual o programada) con un registro de ejecuciêÂ³n | Cuando algo debe suceder sin que tengas que pedirlo |
| `/cerebro-3d` | Genera un globo 3D interactivo y local con todo el conocimiento guardado | Cuando quieras ver (y mostrar) el cerebro |

Las skills funcionan igual en Claude Code (`/comando`) y en Codex (`$comando`).

---

## Los 4 pilares

El kit organiza el sistema en cuatro capas que se construyen unas sobre otras. Las dos primeras son el **segundo cerebro**. Las dos êÂºltimas son el **sistema operativo**.

| # | Pilar | Pregunta que responde | DêÂ³nde vive |
|---|---|---|---|
| 1 | **Contexto** | êÂ¿El agente sabe quiêÂ©n soy, quêÂ© hago y quêÂ© importa ahora? | `contexto/`, `referencias/`, `wiki/` |
| 2 | **Conexiones** | êÂ¿El agente puede acceder a mis datos actualizados (correo electrêÂ³nico, agenda, tareas, finanzas)? | `conexoes.md`, MCPs, scripts |
| 3 | **Capacidades** | êÂ¿Una frase corta activa un flujo de varios pasos que entrega algo utilizable? | `.claude/skills/`, `.agents/skills/` |
| 4 | **Cadencia** | êÂ¿Las cosas êÂºtiles suceden sin que tenga que pedirlas, y quedan registradas? | `rotinas/`, programaciones |

**Contexto** es lo que cambia poco: quiêÂ©n eres, tu negocio o trabajo, las metas del trimestre, tu pêÂºblico y tus problemas. **Conexiones** son las herramientas del dêÂ­a a dêÂ­a, donde los datos cambian constantemente. Sin estas dos, las skills y automatizaciones quedan genêÂ©ricas. Por eso el orden importa: Contexto primero, Cadencia al final.

### El ciclo

```
/iniciar ê¢â â usar durante una semana ê¢â â /auditar ê¢â â /evoluir ê¢â â construir ê¢â â /auditar ê¢â â ...
```

Cada vuelta del ciclo cierra una brecha y la siguiente auditorêÂ­a demuestra (o no) que se cerrêÂ³. Los informes quedan en `auditorias/` y el historial de puntuaciones en `auditorias/historico.md`, para que puedas ver la evoluciêÂ³n mes a mes.

### Tres seêÂ±ales de que estêÂ¡ funcionando

1. **Alguien te hace una pregunta y te das cuenta de que tu cerebro responderêÂ­a mejor y mêÂ¡s rêÂ¡pido, con las fuentes exactas.** Entonces tambiêÂ©n se lo preguntas.
2. **Dejas de abrir diez pestaêÂ±as.** Ante cualquier cosa nueva, el primer paso es preguntarle al cerebro, no abrir seis aplicaciones.
3. **El conocimiento sale de tu cabeza.** Ya no tienes que repasar lo que decidiste el trimestre pasado ni lo que dijo el cliente en aquella reuniêÂ³n. ConfêÂ­as en que podrêÂ¡s recuperarlo.

---

## El manual del agente: `AGENTS.md` y `CLAUDE.md`

El archivo mêÂ¡s importante del cerebro. Codex lee `AGENTS.md`; Claude Code lee `CLAUDE.md`. Ambos tienen el mismo contenido y el kit los mantiene sincronizados.

El agente lee este archivo **antes** de leer tu mensaje, cada vez. Contiene:

- **QuiêÂ©n eres y cuêÂ¡l es el trabajo del agente** (se completa con `/iniciar`).
- **Reglas de operaciêÂ³n**: tono, formato, quêÂ© hacer y quêÂ© no hacer.
- **Mapa de rutas**: la mayor parte del archivo. êÂ«Si necesitas X, busca en YêÂ». Es lo que ayuda al agente a encontrar las cosas en vez de adivinar.

Cuanto mejor sea el mapa de rutas, mejor serêÂ¡ el cerebro. `/vincular` y `/auditar` existen para mantenerlo actualizado.

---

## Estructura del cerebro instalado

```
meu-cerebro/
ê¢âÅê¢ââ¬ê¢ââ¬ AGENTS.md               ê¢â Â manual del agente (Codex)
ê¢âÅê¢ââ¬ê¢ââ¬ CLAUDE.md               ê¢â Â manual del agente (Claude Code), mismo contenido
ê¢âÅê¢ââ¬ê¢ââ¬ COMO-USAR.md            ê¢â Â guêÂ­a rêÂ¡pida dentro del cerebro
ê¢âÅê¢ââ¬ê¢ââ¬ EXPANSOES.md            ê¢â Â quêÂ© agregar a medida que crece (y quêÂ© no agregar)
ê¢âÅê¢ââ¬ê¢ââ¬ entrevista-inicial.md   ê¢â Â las 7 preguntas de /iniciar (edêÂ­talo y vuelve a ejecutarlo)
ê¢âÅê¢ââ¬ê¢ââ¬ conexoes.md             ê¢â Â registro de cada sistema al que accede el cerebro
ê¢âÅê¢ââ¬ê¢ââ¬ contexto/               ê¢â Â sobre ti, tu trabajo y tus prioridades
ê¢âÅê¢ââ¬ê¢ââ¬ referencias/            ê¢â Â voz, guêÂ­as de API, procedimientos
ê¢âÅê¢ââ¬ê¢ââ¬ decisoes/registro.md    ê¢â Â quêÂ© se decidiêÂ³ y por quêÂ©
ê¢âÅê¢ââ¬ê¢ââ¬ projetos/               ê¢â Â un subdirectorio por cada proyecto activo
ê¢âÅê¢ââ¬ê¢ââ¬ fontes/                 ê¢â Â material sin procesar (transcripciones, exportaciones, docs)
ê¢âÅê¢ââ¬ê¢ââ¬ wiki/                   ê¢â Â pêÂ¡ginas interconectadas generadas por /wiki
ê¢âÅê¢ââ¬ê¢ââ¬ entrevistas/            ê¢â Â registros de /entrevista (ignorado por git)
ê¢âÅê¢ââ¬ê¢ââ¬ auditorias/             ê¢â Â informes de /auditar (ignorado por git)
ê¢âÅê¢ââ¬ê¢ââ¬ rotinas/registro.md     ê¢â Â rutinas activas y registro de ejecuciones
ê¢âÅê¢ââ¬ê¢ââ¬ arquivo/                ê¢â Â cosas antiguas. No las borres, muêÂ©velas aquêÂ­
ê¢âÅê¢ââ¬ê¢ââ¬ scripts/                ê¢â Â sincronizar-skills.sh y tus scripts de conexiêÂ³n
ê¢âÅê¢ââ¬ê¢ââ¬ .claude/skills/         ê¢â Â las 8 skills (Claude Code)
ê¢ââê¢ââ¬ê¢ââ¬ .agents/skills/         ê¢â Â las mismas 8 skills (Codex)
```

El cerebro contiene datos personales. Si vas a usar git para versionarlo, usa un repositorio **privado**.

---

## Conectar herramientas

DespuêÂ©s de `/iniciar`, haz una lista de las herramientas que usas cada semana pensando en siete dominios: **ingresos, clientes, agenda, comunicaciêÂ³n, tareas, reuniones, conocimiento**. Luego pêÂ­dele al agente, una por una:

```
Quiero conectar Google Calendar. êÂ¿CuêÂ¡l es la mejor opciêÂ³n: MCP, API con script o exportaciêÂ³n?
```

Te propondrêÂ¡ un mecanismo, te ayudarêÂ¡ a configurarlo y lo registrarêÂ¡ en `conexoes.md` y `referencias/<herramienta>-api.md`. Lo investigas una vez y queda guardado para siempre.

---

## Consejo sobre los modelos

Usa el modelo mêÂ¡s capaz para montar la estructura y para trabajos que requieren un razonamiento intenso. Para el dêÂ­a a dêÂ­a (encontrar un documento, resumir una reuniêÂ³n, redactar un correo electrêÂ³nico), un modelo mêÂ¡s barato y rêÂ¡pido es suficiente y conserva tu cuota. Ajusta tambiêÂ©n el nivel de esfuerzo cuando la tarea sea sencilla.

---

## Cerebro 3D

`/cerebro-3d` te pregunta el nombre de tu cerebro y quêÂ© categorêÂ­as quieres mostrar, y genera una app local en `apps/cerebro-3d/`. Necesita Node.js 22 o superior (si usas Claude Code o Codex, ya lo tienes). Se ejecuta con `node serve.mjs`, sin instalar nada, y nunca sale de tu mêÂ¡quina.

BêÂºsqueda, lectura de notas, filtros por categorêÂ­a, seêÂ±alizaciêÂ³n de pêÂ¡ginas antiguas u huêÂ©rfanas, modo cine y la animaciêÂ³n de crecimiento (el cerebro nace de una idea hasta convertirse en el globo completo).

---

## Ecosistema: tres proyectos hermanos

El cerebro son solo carpetas y Markdown, asêÂ­ que puede ser leêÂ­do por mêÂ¡s de un agente y por sistemas existentes. Tres proyectos separados hacen esto; todos estêÂ¡n construidos sobre este kit:

| Proyecto | QuêÂ© hace | Repositorio | GuêÂ­a |
|---|---|---|---|
| **cerebro-mcp** | Servidor MCP que expone el cerebro como herramientas (10 de lectura, 3 de escritura optativa) para Claude Code, Codex, Claude Desktop, n8n y bots. Stdio y HTTP local | [linnoff88-dev/cerebro-mcp](https://github.com/linnoff88-dev/cerebro-mcp) | [guia](https://linnoff88-dev.github.io/arckhe-astra-2cerebro/ |
| **cerebro-duplo** | Un cerebro, dos agentes: `duplo.sh` con verificaciêÂ³n de paridad, sincronizaciêÂ³n, perfiles de modelo y esfuerzo para Claude Code y Codex, registro de uso y las skills `qual-agente` y `duplo-verificar` | [linnoff88-dev/cerebro-duplo](https://github.com/linnoff88-dev/cerebro-duplo) | [guia](https://linnoff88-dev.github.io/arckhe-astra-2cerebro/ |
| **cerebro-integra** | API HTTP local, bot de Telegram, importadores JSON/CSV/carpeta, exportador de la wiki, flujo de n8n y puente de voz. Cero dependencias | [linnoff88-dev/cerebro-integra](https://github.com/linnoff88-dev/cerebro-integra) | [guia](https://linnoff88-dev.github.io/arckhe-astra-2cerebro/ |

CuêÂ¡l usar:

- êÂ¿Quieres el mismo cerebro en **otro cliente de IA** (Codex, Claude Desktop, n8n)? `cerebro-mcp`.
- êÂ¿Usas **Claude Code y Codex** y quieres elegir el agente y el modelo segêÂºn la tarea sin que los manuales se desincronicen? `cerebro-duplo`.
- êÂ¿Quieres hacer consultas por **Telegram**, mostrar la wiki en un **sitio** o alimentar `fontes/` con una **base de datos** todas las noches? `cerebro-integra`.

Limitaciones conocidas de los tres, para que no te sorprendan: el modo HTTP de `cerebro-mcp` no tiene autenticaciêÂ³n y escucha solo en `127.0.0.1`; los perfiles de `cerebro-duplo` incluyen nombres de modelos de ejemplo que debes editar; el bot de `cerebro-integra` se probêÂ³ con Telegram simulado, no con un token real. En los tres, la raêÂ­z de GitHub Pages da 404 por diseêÂ±o y la pêÂ¡gina estêÂ¡ en `/guia/`.

---

## Preguntas frecuentes

**êÂ¿Necesito saber programar?** No. Conversas con el agente. Las skills hacen el resto.

**êÂ¿Funciona con otra herramienta ademêÂ¡s de Claude Code y Codex?** Cualquier agente que lea `AGENTS.md` o `CLAUDE.md` y carpetas de skills con el formato abierto puede usar el cerebro. Es solo Markdown.

**êÂ¿Puedo tener mêÂ¡s de un cerebro?** SêÂ­. Uno por carpeta. Mucha gente separa su vida personal del trabajo.

**êÂ¿CêÂ³mo actualizo el kit?** Vuelve a ejecutar el instalador apuntando a la misma carpeta. Actualiza las skills y no toca tu contenido.

---

## CrêÂ©ditos y licencia

MIT. Consulta [LICENSE](LICENSE).

La estructura de este kit deriva de un kit de cêÂ³digo abierto (MIT) para sistemas operativos de IA personales; la atribuciêÂ³n exigida por la licencia estêÂ¡ en el archivo `LICENSE`. El mêÂ©todo de wiki mantenida por LLM se inspira en la idea publicada por Andrej Karpathy. El renderizador 3D usa `3d-force-graph`, `three`, `marked` y `dompurify` (avisos en `THIRD-PARTY-NOTICES.txt`).
