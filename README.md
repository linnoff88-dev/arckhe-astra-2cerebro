# astra-2cerebro

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

![O segundo cÃ©rebro com IA: Contexto, ConexÃµes, Skills, AutomaÃ§Ã£o](docs/capa.png)

**Seu segundo cÃ©rebro com IA, em arquivos e pastas que vocÃª controla.**

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/astra-2cerebro/guia/**

Um kit gratuito (MIT) que transforma o **Claude Code** ou o **Codex** em um sistema operacional de IA pessoal: um assistente que conhece vocÃª, seu trabalho, suas prioridades e suas ferramentas, e que responde como um sÃ³cio, nÃ£o como um chatbot genÃ©rico.

Tudo o que o kit cria sÃ£o arquivos Markdown e pastas. Nada fica preso a um fornecedor. Troque de modelo, troque de ferramenta, e o cÃ©rebro continua seu.

---

## InstalaÃ§Ã£o em 1 minuto

**OpÃ§Ã£o A (mais fÃ¡cil): peÃ§a ao seu assistente.** Abra o Claude Code ou o Codex na pasta onde quer criar o cÃ©rebro e cole:

```
Instale o kit https://github.com/inematds/astra-2cerebro nesta pasta seguindo o INSTALAR.md do repositÃ³rio e depois rode /iniciar.
```

**OpÃ§Ã£o B: uma linha no terminal** (Linux, macOS, ou Windows via Git Bash / WSL):

```bash
curl -fsSL https://raw.githubusercontent.com/inematds/astra-2cerebro/main/install.sh | bash -s -- ~/meu-cerebro
```

**OpÃ§Ã£o C: clonar e instalar**

```bash
git clone https://github.com/inematds/astra-2cerebro.git
bash astra-2cerebro/install.sh ~/meu-cerebro
```

Depois, abra a pasta `~/meu-cerebro` no Claude Code ou no Codex e rode `/iniciar`. Detalhes e variaÃ§Ãµes em [INSTALAR.md](INSTALAR.md).

O instalador nunca sobrescreve arquivos existentes, entÃ£o Ã© seguro rodar de novo para atualizar as skills.

---

## O que vocÃª ganha

| Comando | O que faz | Quando usar |
|---|---|---|
| `/iniciar` | Entrevista de 7 perguntas e cria a estrutura inicial: contexto, voz, conexÃµes e o manual do agente | Dia 1. Pode rodar de novo a qualquer momento |
| `/entrevista` | Entrevista profunda sobre um tema, salvando cada resposta em arquivo | Sempre que quiser tirar algo da cabeÃ§a e colocar no cÃ©rebro |
| `/wiki` | Transforma fontes brutas (transcriÃ§Ãµes, docs, notas) em pÃ¡ginas de wiki interligadas, com Ã­ndice e log | Quando acumular material e quiser relaÃ§Ãµes, nÃ£o um depÃ³sito |
| `/vincular` | Adiciona uma rota no manual do agente para um arquivo, pasta ou fonte | Ao criar um projeto ou trazer uma fonte nova |
| `/auditar` | Avalia os 4 pilares com evidÃªncias, dÃ¡ nota de 0 a 100 e salva relatÃ³rio datado | Semanalmente enquanto constrÃ³i, depois mensalmente |
| `/evoluir` | LÃª a Ãºltima auditoria e fecha UMA lacuna com um artefato entregue | Depois de cada auditoria |
| `/rotina` | Cria uma rotina recorrente (manual ou agendada) com registro de execuÃ§Ã£o | Quando algo precisa acontecer sem vocÃª pedir |
| `/cerebro-3d` | Gera um globo 3D interativo e local com todo o conhecimento salvo | Quando quiser enxergar (e mostrar) o cÃ©rebro |

As skills funcionam igual no Claude Code (`/comando`) e no Codex (`$comando`).

---

## Os 4 pilares

O kit organiza o sistema em quatro camadas que se constroem uma sobre a outra. As duas primeiras sÃ£o o **segundo cÃ©rebro**. As duas Ãºltimas sÃ£o o **sistema operacional**.

| # | Pilar | Pergunta que responde | Onde vive |
|---|---|---|---|
| 1 | **Contexto** | O agente sabe quem eu sou, o que faÃ§o e o que importa agora? | `contexto/`, `referencias/`, `wiki/` |
| 2 | **ConexÃµes** | O agente alcanÃ§a meus dados vivos (e-mail, agenda, tarefas, finanÃ§as)? | `conexoes.md`, MCPs, scripts |
| 3 | **Capacidades** | Uma frase curta dispara um fluxo de vÃ¡rios passos que entrega algo usÃ¡vel? | `.claude/skills/`, `.agents/skills/` |
| 4 | **CadÃªncia** | Coisas Ãºteis acontecem sem eu pedir, com registro? | `rotinas/`, agendamentos |

**Contexto** Ã© o que muda pouco: quem vocÃª Ã©, seu negÃ³cio ou trabalho, metas do trimestre, pÃºblico, dores. **ConexÃµes** sÃ£o as ferramentas do dia a dia, onde o dado muda sempre. Sem esses dois, skills e automaÃ§Ãµes saem genÃ©ricas. Por isso a ordem importa: Contexto primeiro, CadÃªncia por Ãºltimo.

### O ciclo

```
/iniciar â†’ usar por uma semana â†’ /auditar â†’ /evoluir â†’ construir â†’ /auditar â†’ ...
```

Cada volta do ciclo fecha uma lacuna e a auditoria seguinte prova (ou nÃ£o) que fechou. Os relatÃ³rios ficam em `auditorias/` e o histÃ³rico de notas em `auditorias/historico.md`, para vocÃª ver a evoluÃ§Ã£o mÃªs a mÃªs.

### TrÃªs sinais de que estÃ¡ funcionando

1. **AlguÃ©m te faz uma pergunta e vocÃª percebe que o seu cÃ©rebro responderia melhor e mais rÃ¡pido, com as fontes exatas.** EntÃ£o vocÃª pergunta a ele tambÃ©m.
2. **VocÃª para de abrir dez abas.** O primeiro movimento diante de qualquer coisa nova Ã© perguntar ao cÃ©rebro, nÃ£o abrir seis aplicativos.
3. **O conhecimento sai da sua cabeÃ§a.** VocÃª nÃ£o ensaia mais o que decidiu no trimestre passado nem o que o cliente disse naquela reuniÃ£o. VocÃª confia na recuperaÃ§Ã£o.

---

## O manual do agente: `AGENTS.md` e `CLAUDE.md`

O arquivo mais importante do cÃ©rebro. O Codex lÃª `AGENTS.md`; o Claude Code lÃª `CLAUDE.md`. Os dois tÃªm o mesmo conteÃºdo e o kit mantÃ©m os dois em sincronia.

O agente lÃª esse arquivo **antes** de ler a sua mensagem, toda vez. Ele contÃ©m:

- **Quem vocÃª Ã© e qual Ã© o trabalho do agente** (preenchido por `/iniciar`).
- **Regras de operaÃ§Ã£o**: tom, formato, o que fazer e nÃ£o fazer.
- **Mapa de rotas**: a maior parte do arquivo. "Se precisar de X, olhe em Y." Ã‰ o que faz o agente achar as coisas em vez de chutar.

Quanto melhor o mapa de rotas, melhor o cÃ©rebro. `/vincular` e `/auditar` existem para mantÃª-lo vivo.

---

## Estrutura do cÃ©rebro instalado

```
meu-cerebro/
â”œâ”€â”€ AGENTS.md               â† manual do agente (Codex)
â”œâ”€â”€ CLAUDE.md               â† manual do agente (Claude Code), mesmo conteÃºdo
â”œâ”€â”€ COMO-USAR.md            â† guia rÃ¡pido dentro do cÃ©rebro
â”œâ”€â”€ EXPANSOES.md            â† o que adicionar conforme cresce (e o que nÃ£o adicionar)
â”œâ”€â”€ entrevista-inicial.md   â† as 7 perguntas do /iniciar (edite e rode de novo)
â”œâ”€â”€ conexoes.md             â† registro de cada sistema que o cÃ©rebro alcanÃ§a
â”œâ”€â”€ contexto/               â† sobre vocÃª, seu trabalho, prioridades
â”œâ”€â”€ referencias/            â† voz, guias de API, procedimentos
â”œâ”€â”€ decisoes/registro.md    â† o que foi decidido e por quÃª
â”œâ”€â”€ projetos/               â† um subdiretÃ³rio por projeto ativo
â”œâ”€â”€ fontes/                 â† material bruto (transcriÃ§Ãµes, exportaÃ§Ãµes, docs)
â”œâ”€â”€ wiki/                   â† pÃ¡ginas interligadas geradas pelo /wiki
â”œâ”€â”€ entrevistas/            â† capturas do /entrevista (ignorado pelo git)
â”œâ”€â”€ auditorias/             â† relatÃ³rios do /auditar (ignorado pelo git)
â”œâ”€â”€ rotinas/registro.md     â† rotinas ativas e registro de execuÃ§Ãµes
â”œâ”€â”€ arquivo/                â† coisa velha. NÃ£o apague, mova para cÃ¡
â”œâ”€â”€ scripts/                â† sincronizar-skills.sh e seus scripts de conexÃ£o
â”œâ”€â”€ .claude/skills/         â† as 8 skills (Claude Code)
â””â”€â”€ .agents/skills/         â† as mesmas 8 skills (Codex)
```

O cÃ©rebro contÃ©m dados pessoais. Se for versionar com git, use um repositÃ³rio **privado**.

---

## Conectando ferramentas

Depois do `/iniciar`, liste as ferramentas que vocÃª usa toda semana pensando em sete domÃ­nios: **receita, clientes, agenda, comunicaÃ§Ã£o, tarefas, reuniÃµes, conhecimento**. Depois peÃ§a ao agente, uma de cada vez:

```
Quero conectar o Google Calendar. Qual Ã© o melhor caminho: MCP, API com script, ou exportaÃ§Ã£o?
```

Ele vai propor o mecanismo, ajudar a configurar e registrar em `conexoes.md` e `referencias/<ferramenta>-api.md`. Pesquisou uma vez, salvou para sempre.

---

## Dica sobre modelos

Use o modelo mais capaz para montar a estrutura e para trabalhos que exigem raciocÃ­nio pesado. Para o dia a dia (achar um documento, resumir uma reuniÃ£o, redigir um e-mail), um modelo mais barato e rÃ¡pido resolve e preserva sua cota. Ajuste tambÃ©m o nÃ­vel de esforÃ§o quando a tarefa for simples.

---

## CÃ©rebro 3D

`/cerebro-3d` pergunta o nome do seu cÃ©rebro e quais categorias mostrar, e gera um app local em `apps/cerebro-3d/`. Precisa de Node.js 22 ou superior (se vocÃª usa Claude Code ou Codex, jÃ¡ tem). Roda com `node serve.mjs`, sem instalar nada, e nunca sai da sua mÃ¡quina.

Busca, leitura da nota, filtros por categoria, sinalizaÃ§Ã£o de pÃ¡ginas velhas ou Ã³rfÃ£s, modo cinema e a animaÃ§Ã£o de crescimento (o cÃ©rebro nascendo de uma ideia atÃ© o globo completo).

---

## Ecossistema: trÃªs projetos irmÃ£os

O cÃ©rebro Ã© sÃ³ pastas e Markdown, entÃ£o ele pode ser lido por mais de um agente e por sistemas que jÃ¡ existem. TrÃªs projetos separados fazem isso, todos construÃ­dos sobre este kit:

| Projeto | O que faz | RepositÃ³rio | Guia |
|---|---|---|---|
| **cerebro-mcp** | Servidor MCP que expÃµe o cÃ©rebro como ferramentas (10 de leitura, 3 de escrita opt-in) para Claude Code, Codex, Claude Desktop, n8n e bots. Stdio e HTTP local | [inematds/cerebro-mcp](https://github.com/inematds/cerebro-mcp) | [guia](https://inematds.github.io/cerebro-mcp/guia/) |
| **cerebro-duplo** | Um cÃ©rebro, dois agentes: `duplo.sh` com verificaÃ§Ã£o de paridade, sync, perfis de modelo e esforÃ§o para Claude Code e Codex, registro de uso, e as skills `qual-agente` e `duplo-verificar` | [inematds/cerebro-duplo](https://github.com/inematds/cerebro-duplo) | [guia](https://inematds.github.io/cerebro-duplo/guia/) |
| **cerebro-integra** | API HTTP local, bot de Telegram, importadores JSON/CSV/pasta, exportador da wiki, fluxo n8n e ponte de voz. Zero dependÃªncias | [inematds/cerebro-integra](https://github.com/inematds/cerebro-integra) | [guia](https://inematds.github.io/cerebro-integra/guia/) |

Qual usar:

- Quer o mesmo cÃ©rebro em **outro cliente de IA** (Codex, Claude Desktop, n8n)? `cerebro-mcp`.
- Usa **Claude Code e Codex** e quer escolher agente e modelo por tarefa sem os manuais desandarem? `cerebro-duplo`.
- Quer perguntar pelo **Telegram**, mostrar a wiki num **site**, ou alimentar `fontes/` com um **banco** toda noite? `cerebro-integra`.

LimitaÃ§Ãµes conhecidas dos trÃªs, para vocÃª nÃ£o ser surpreendido: o modo HTTP do `cerebro-mcp` nÃ£o tem autenticaÃ§Ã£o e escuta sÃ³ em `127.0.0.1`; os perfis do `cerebro-duplo` trazem nomes de modelo de exemplo que vocÃª edita; o bot do `cerebro-integra` foi testado com Telegram simulado, nÃ£o com token real. Nos trÃªs, a raiz do GitHub Pages dÃ¡ 404 por desenho e a pÃ¡gina fica em `/guia/`.

---

## Perguntas frequentes

**Preciso saber programar?** NÃ£o. VocÃª conversa com o agente. As skills fazem o resto.

**Funciona com outra ferramenta alÃ©m de Claude Code e Codex?** Qualquer agente que leia `AGENTS.md` ou `CLAUDE.md` e pastas de skills no padrÃ£o aberto consegue usar o cÃ©rebro. Ã‰ sÃ³ Markdown.

**Posso ter mais de um cÃ©rebro?** Sim. Um por pasta. Muita gente separa vida pessoal e trabalho.

**Como atualizo o kit?** Rode o instalador de novo apontando para a mesma pasta. Ele atualiza as skills e nÃ£o toca no seu conteÃºdo.

---

## CrÃ©ditos e licenÃ§a

MIT. Veja [LICENSE](LICENSE).

A estrutura deste kit deriva de um kit de cÃ³digo aberto (MIT) para sistemas operacionais de IA pessoais; a atribuiÃ§Ã£o exigida pela licenÃ§a estÃ¡ no arquivo `LICENSE`. O mÃ©todo de wiki mantida por LLM se inspira na ideia publicada por Andrej Karpathy. O renderizador 3D usa `3d-force-graph`, `three`, `marked` e `dompurify` (avisos em `THIRD-PARTY-NOTICES.txt`).

---

Projeto adaptado da comunidade INEMA TDS - Marca Arckhe