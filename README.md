# astra-2cerebro

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

![O segundo cêÂ©rebro com IA: Contexto, ConexêÂµes, Skills, AutomaêÂ§êÂ£o](docs/capa.png)

**Seu segundo cêÂ©rebro com IA, em arquivos e pastas que vocêÂª controla.**

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/

Um kit gratuito (MIT) que transforma o **Claude Code** ou o **Codex** em um sistema operacional de IA pessoal: um assistente que conhece vocêÂª, seu trabalho, suas prioridades e suas ferramentas, e que responde como um sêÂ³cio, nêÂ£o como um chatbot genêÂ©rico.

Tudo o que o kit cria sêÂ£o arquivos Markdown e pastas. Nada fica preso a um fornecedor. Troque de modelo, troque de ferramenta, e o cêÂ©rebro continua seu.

---

## InstalaêÂ§êÂ£o em 1 minuto

**OpêÂ§êÂ£o A (mais fêÂ¡cil): peêÂ§a ao seu assistente.** Abra o Claude Code ou o Codex na pasta onde quer criar o cêÂ©rebro e cole:

```
Instale o kit https://github.com/linnoff88-dev/astra-2cerebro nesta pasta seguindo o INSTALAR.md do repositêÂ³rio e depois rode /iniciar.
```

**OpêÂ§êÂ£o B: uma linha no terminal** (Linux, macOS, ou Windows via Git Bash / WSL):

```bash
curl -fsSL https://raw.githubusercontent.com/linnoff88-dev/astra-2cerebro/main/install.sh | bash -s -- ~/meu-cerebro
```

**OpêÂ§êÂ£o C: clonar e instalar**

```bash
git clone https://github.com/linnoff88-dev/astra-2cerebro.git
bash astra-2cerebro/install.sh ~/meu-cerebro
```

Depois, abra a pasta `~/meu-cerebro` no Claude Code ou no Codex e rode `/iniciar`. Detalhes e variaêÂ§êÂµes em [INSTALAR.md](INSTALAR.md).

O instalador nunca sobrescreve arquivos existentes, entêÂ£o êÂ© seguro rodar de novo para atualizar as skills.

---

## O que vocêÂª ganha

| Comando | O que faz | Quando usar |
|---|---|---|
| `/iniciar` | Entrevista de 7 perguntas e cria a estrutura inicial: contexto, voz, conexêÂµes e o manual do agente | Dia 1. Pode rodar de novo a qualquer momento |
| `/entrevista` | Entrevista profunda sobre um tema, salvando cada resposta em arquivo | Sempre que quiser tirar algo da cabeêÂ§a e colocar no cêÂ©rebro |
| `/wiki` | Transforma fontes brutas (transcriêÂ§êÂµes, docs, notas) em pêÂ¡ginas de wiki interligadas, com êÂ­ndice e log | Quando acumular material e quiser relaêÂ§êÂµes, nêÂ£o um depêÂ³sito |
| `/vincular` | Adiciona uma rota no manual do agente para um arquivo, pasta ou fonte | Ao criar um projeto ou trazer uma fonte nova |
| `/auditar` | Avalia os 4 pilares com evidêÂªncias, dêÂ¡ nota de 0 a 100 e salva relatêÂ³rio datado | Semanalmente enquanto constrêÂ³i, depois mensalmente |
| `/evoluir` | LêÂª a êÂºltima auditoria e fecha UMA lacuna com um artefato entregue | Depois de cada auditoria |
| `/rotina` | Cria uma rotina recorrente (manual ou agendada) com registro de execuêÂ§êÂ£o | Quando algo precisa acontecer sem vocêÂª pedir |
| `/cerebro-3d` | Gera um globo 3D interativo e local com todo o conhecimento salvo | Quando quiser enxergar (e mostrar) o cêÂ©rebro |

As skills funcionam igual no Claude Code (`/comando`) e no Codex (`$comando`).

---

## Os 4 pilares

O kit organiza o sistema em quatro camadas que se constroem uma sobre a outra. As duas primeiras sêÂ£o o **segundo cêÂ©rebro**. As duas êÂºltimas sêÂ£o o **sistema operacional**.

| # | Pilar | Pergunta que responde | Onde vive |
|---|---|---|---|
| 1 | **Contexto** | O agente sabe quem eu sou, o que faêÂ§o e o que importa agora? | `contexto/`, `referencias/`, `wiki/` |
| 2 | **ConexêÂµes** | O agente alcanêÂ§a meus dados vivos (e-mail, agenda, tarefas, finanêÂ§as)? | `conexoes.md`, MCPs, scripts |
| 3 | **Capacidades** | Uma frase curta dispara um fluxo de vêÂ¡rios passos que entrega algo usêÂ¡vel? | `.claude/skills/`, `.agents/skills/` |
| 4 | **CadêÂªncia** | Coisas êÂºteis acontecem sem eu pedir, com registro? | `rotinas/`, agendamentos |

**Contexto** êÂ© o que muda pouco: quem vocêÂª êÂ©, seu negêÂ³cio ou trabalho, metas do trimestre, pêÂºblico, dores. **ConexêÂµes** sêÂ£o as ferramentas do dia a dia, onde o dado muda sempre. Sem esses dois, skills e automaêÂ§êÂµes saem genêÂ©ricas. Por isso a ordem importa: Contexto primeiro, CadêÂªncia por êÂºltimo.

### O ciclo

```
/iniciar ê¢â â usar por uma semana ê¢â â /auditar ê¢â â /evoluir ê¢â â construir ê¢â â /auditar ê¢â â ...
```

Cada volta do ciclo fecha uma lacuna e a auditoria seguinte prova (ou nêÂ£o) que fechou. Os relatêÂ³rios ficam em `auditorias/` e o histêÂ³rico de notas em `auditorias/historico.md`, para vocêÂª ver a evoluêÂ§êÂ£o mêÂªs a mêÂªs.

### TrêÂªs sinais de que estêÂ¡ funcionando

1. **AlguêÂ©m te faz uma pergunta e vocêÂª percebe que o seu cêÂ©rebro responderia melhor e mais rêÂ¡pido, com as fontes exatas.** EntêÂ£o vocêÂª pergunta a ele tambêÂ©m.
2. **VocêÂª para de abrir dez abas.** O primeiro movimento diante de qualquer coisa nova êÂ© perguntar ao cêÂ©rebro, nêÂ£o abrir seis aplicativos.
3. **O conhecimento sai da sua cabeêÂ§a.** VocêÂª nêÂ£o ensaia mais o que decidiu no trimestre passado nem o que o cliente disse naquela reuniêÂ£o. VocêÂª confia na recuperaêÂ§êÂ£o.

---

## O manual do agente: `AGENTS.md` e `CLAUDE.md`

O arquivo mais importante do cêÂ©rebro. O Codex lêÂª `AGENTS.md`; o Claude Code lêÂª `CLAUDE.md`. Os dois têÂªm o mesmo conteêÂºdo e o kit mantêÂ©m os dois em sincronia.

O agente lêÂª esse arquivo **antes** de ler a sua mensagem, toda vez. Ele contêÂ©m:

- **Quem vocêÂª êÂ© e qual êÂ© o trabalho do agente** (preenchido por `/iniciar`).
- **Regras de operaêÂ§êÂ£o**: tom, formato, o que fazer e nêÂ£o fazer.
- **Mapa de rotas**: a maior parte do arquivo. "Se precisar de X, olhe em Y." êâ° o que faz o agente achar as coisas em vez de chutar.

Quanto melhor o mapa de rotas, melhor o cêÂ©rebro. `/vincular` e `/auditar` existem para mantêÂª-lo vivo.

---

## Estrutura do cêÂ©rebro instalado

```
meu-cerebro/
ê¢âÅê¢ââ¬ê¢ââ¬ AGENTS.md               ê¢â Â manual do agente (Codex)
ê¢âÅê¢ââ¬ê¢ââ¬ CLAUDE.md               ê¢â Â manual do agente (Claude Code), mesmo conteêÂºdo
ê¢âÅê¢ââ¬ê¢ââ¬ COMO-USAR.md            ê¢â Â guia rêÂ¡pido dentro do cêÂ©rebro
ê¢âÅê¢ââ¬ê¢ââ¬ EXPANSOES.md            ê¢â Â o que adicionar conforme cresce (e o que nêÂ£o adicionar)
ê¢âÅê¢ââ¬ê¢ââ¬ entrevista-inicial.md   ê¢â Â as 7 perguntas do /iniciar (edite e rode de novo)
ê¢âÅê¢ââ¬ê¢ââ¬ conexoes.md             ê¢â Â registro de cada sistema que o cêÂ©rebro alcanêÂ§a
ê¢âÅê¢ââ¬ê¢ââ¬ contexto/               ê¢â Â sobre vocêÂª, seu trabalho, prioridades
ê¢âÅê¢ââ¬ê¢ââ¬ referencias/            ê¢â Â voz, guias de API, procedimentos
ê¢âÅê¢ââ¬ê¢ââ¬ decisoes/registro.md    ê¢â Â o que foi decidido e por quêÂª
ê¢âÅê¢ââ¬ê¢ââ¬ projetos/               ê¢â Â um subdiretêÂ³rio por projeto ativo
ê¢âÅê¢ââ¬ê¢ââ¬ fontes/                 ê¢â Â material bruto (transcriêÂ§êÂµes, exportaêÂ§êÂµes, docs)
ê¢âÅê¢ââ¬ê¢ââ¬ wiki/                   ê¢â Â pêÂ¡ginas interligadas geradas pelo /wiki
ê¢âÅê¢ââ¬ê¢ââ¬ entrevistas/            ê¢â Â capturas do /entrevista (ignorado pelo git)
ê¢âÅê¢ââ¬ê¢ââ¬ auditorias/             ê¢â Â relatêÂ³rios do /auditar (ignorado pelo git)
ê¢âÅê¢ââ¬ê¢ââ¬ rotinas/registro.md     ê¢â Â rotinas ativas e registro de execuêÂ§êÂµes
ê¢âÅê¢ââ¬ê¢ââ¬ arquivo/                ê¢â Â coisa velha. NêÂ£o apague, mova para cêÂ¡
ê¢âÅê¢ââ¬ê¢ââ¬ scripts/                ê¢â Â sincronizar-skills.sh e seus scripts de conexêÂ£o
ê¢âÅê¢ââ¬ê¢ââ¬ .claude/skills/         ê¢â Â as 8 skills (Claude Code)
ê¢ââê¢ââ¬ê¢ââ¬ .agents/skills/         ê¢â Â as mesmas 8 skills (Codex)
```

O cêÂ©rebro contêÂ©m dados pessoais. Se for versionar com git, use um repositêÂ³rio **privado**.

---

## Conectando ferramentas

Depois do `/iniciar`, liste as ferramentas que vocêÂª usa toda semana pensando em sete domêÂ­nios: **receita, clientes, agenda, comunicaêÂ§êÂ£o, tarefas, reuniêÂµes, conhecimento**. Depois peêÂ§a ao agente, uma de cada vez:

```
Quero conectar o Google Calendar. Qual êÂ© o melhor caminho: MCP, API com script, ou exportaêÂ§êÂ£o?
```

Ele vai propor o mecanismo, ajudar a configurar e registrar em `conexoes.md` e `referencias/<ferramenta>-api.md`. Pesquisou uma vez, salvou para sempre.

---

## Dica sobre modelos

Use o modelo mais capaz para montar a estrutura e para trabalhos que exigem raciocêÂ­nio pesado. Para o dia a dia (achar um documento, resumir uma reuniêÂ£o, redigir um e-mail), um modelo mais barato e rêÂ¡pido resolve e preserva sua cota. Ajuste tambêÂ©m o nêÂ­vel de esforêÂ§o quando a tarefa for simples.

---

## CêÂ©rebro 3D

`/cerebro-3d` pergunta o nome do seu cêÂ©rebro e quais categorias mostrar, e gera um app local em `apps/cerebro-3d/`. Precisa de Node.js 22 ou superior (se vocêÂª usa Claude Code ou Codex, jêÂ¡ tem). Roda com `node serve.mjs`, sem instalar nada, e nunca sai da sua mêÂ¡quina.

Busca, leitura da nota, filtros por categoria, sinalizaêÂ§êÂ£o de pêÂ¡ginas velhas ou êÂ³rfêÂ£s, modo cARCKHê e a animaêÂ§êÂ£o de crescimento (o cêÂ©rebro nascendo de uma ideia atêÂ© o globo completo).

---

## Ecossistema: trêÂªs projetos irmêÂ£os

O cêÂ©rebro êÂ© sêÂ³ pastas e Markdown, entêÂ£o ele pode ser lido por mais de um agente e por sistemas que jêÂ¡ existem. TrêÂªs projetos separados fazem isso, todos construêÂ­dos sobre este kit:

| Projeto | O que faz | RepositêÂ³rio | Guia |
|---|---|---|---|
| **cerebro-mcp** | Servidor MCP que expêÂµe o cêÂ©rebro como ferramentas (10 de leitura, 3 de escrita opt-in) para Claude Code, Codex, Claude Desktop, n8n e bots. Stdio e HTTP local | [linnoff88-dev/cerebro-mcp](https://github.com/linnoff88-dev/cerebro-mcp) | [guia](https://linnoff88-dev.github.io/ |
| **cerebro-duplo** | Um cêÂ©rebro, dois agentes: `duplo.sh` com verificaêÂ§êÂ£o de paridade, sync, perfis de modelo e esforêÂ§o para Claude Code e Codex, registro de uso, e as skills `qual-agente` e `duplo-verificar` | [linnoff88-dev/cerebro-duplo](https://github.com/linnoff88-dev/cerebro-duplo) | [guia](https://linnoff88-dev.github.io/ |
| **cerebro-integra** | API HTTP local, bot de Telegram, importadores JSON/CSV/pasta, exportador da wiki, fluxo n8n e ponte de voz. Zero dependêÂªncias | [linnoff88-dev/cerebro-integra](https://github.com/linnoff88-dev/cerebro-integra) | [guia](https://linnoff88-dev.github.io/ |

Qual usar:

- Quer o mesmo cêÂ©rebro em **outro cliente de IA** (Codex, Claude Desktop, n8n)? `cerebro-mcp`.
- Usa **Claude Code e Codex** e quer escolher agente e modelo por tarefa sem os manuais desandarem? `cerebro-duplo`.
- Quer perguntar pelo **Telegram**, mostrar a wiki num **site**, ou alimentar `fontes/` com um **banco** toda noite? `cerebro-integra`.

LimitaêÂ§êÂµes conhecidas dos trêÂªs, para vocêÂª nêÂ£o ser surpreendido: o modo HTTP do `cerebro-mcp` nêÂ£o tem autenticaêÂ§êÂ£o e escuta sêÂ³ em `127.0.0.1`; os perfis do `cerebro-duplo` trazem nomes de modelo de exemplo que vocêÂª edita; o bot do `cerebro-integra` foi testado com Telegram simulado, nêÂ£o com token real. Nos trêÂªs, a raiz do GitHub Pages dêÂ¡ 404 por desenho e a pêÂ¡gina fica em `/guia/`.

---

## Perguntas frequentes

**Preciso saber programar?** NêÂ£o. VocêÂª conversa com o agente. As skills fazem o resto.

**Funciona com outra ferramenta alêÂ©m de Claude Code e Codex?** Qualquer agente que leia `AGENTS.md` ou `CLAUDE.md` e pastas de skills no padrêÂ£o aberto consegue usar o cêÂ©rebro. êâ° sêÂ³ Markdown.

**Posso ter mais de um cêÂ©rebro?** Sim. Um por pasta. Muita gente separa vida pessoal e trabalho.

**Como atualizo o kit?** Rode o instalador de novo apontando para a mesma pasta. Ele atualiza as skills e nêÂ£o toca no seu conteêÂºdo.

---

## CrêÂ©ditos e licenêÂ§a

MIT. Veja [LICENSE](LICENSE).

A estrutura deste kit deriva de um kit de cêÂ³digo aberto (MIT) para sistemas operacionais de IA pessoais; a atribuiêÂ§êÂ£o exigida pela licenêÂ§a estêÂ¡ no arquivo `LICENSE`. O mêÂ©todo de wiki mantida por LLM se inspira na ideia publicada por Andrej Karpathy. O renderizador 3D usa `3d-force-graph`, `three`, `marked` e `dompurify` (avisos em `THIRD-PARTY-NOTICES.txt`).

---

Projeto adaptado da comunidade ARCKHê TDS - ARCKHÉe