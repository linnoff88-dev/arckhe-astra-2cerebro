# Instalar o astra-2cerebro

Este arquivo serve para duas leituras: a sua, e a do seu agente (Claude Code ou Codex). Se vocÃª colou a URL do repositÃ³rio no agente e pediu para instalar, ele deve seguir a seÃ§Ã£o **"InstruÃ§Ãµes para o agente"** abaixo.

## Requisitos

- Claude Code **ou** Codex (CLI ou app) instalado e com assinatura ativa.
- Uma pasta vazia (ou quase) onde o cÃ©rebro vai viver. Exemplo: `~/meu-cerebro`.
- Para o `/cerebro-3d` apenas: Node.js 22 ou superior. Quem usa Claude Code ou Codex jÃ¡ tem Node.

## Caminho 1: instalador no terminal (Linux, macOS, Git Bash, WSL)

```bash
curl -fsSL https://raw.githubusercontent.com/linnoff88-dev/astra-2cerebro/main/install.sh | bash -s -- ~/meu-cerebro
```

Ou, com o repositÃ³rio clonado:

```bash
bash astra-2cerebro/install.sh ~/meu-cerebro
```

OpÃ§Ãµes:

| OpÃ§Ã£o | Efeito |
|---|---|
| `install.sh <pasta>` | Cria a estrutura do cÃ©rebro na pasta e instala as skills em `<pasta>/.claude/skills` e `<pasta>/.agents/skills` |
| `install.sh <pasta> --global` | AlÃ©m do acima, instala as skills em `~/.claude/skills` e `~/.agents/skills`, para valerem em qualquer projeto. Substitui skills globais de mesmo nome (`wiki`, `rotina`, `entrevista`...) se jÃ¡ existirem |
| `install.sh <pasta> --so-skills` | SÃ³ atualiza as skills, sem tocar na estrutura |
| `install.sh --ajuda` | Mostra a ajuda |

O instalador **nunca sobrescreve** um arquivo que jÃ¡ existe na pasta de destino, exceto as skills do prÃ³prio kit (que ele atualiza). Rodar duas vezes Ã© seguro.

## Caminho 2: pelo agente (funciona em qualquer sistema, inclusive Windows puro)

Abra o Claude Code ou o Codex **na pasta onde quer o cÃ©rebro** e cole:

```
Instale o kit https://github.com/linnoff88-dev/astra-2cerebro nesta pasta seguindo o INSTALAR.md do repositÃ³rio e depois rode /iniciar.
```

## Depois de instalar

1. Abra a pasta do cÃ©rebro no Claude Code ou no Codex.
2. Rode `/iniciar` (Claude Code) ou `$iniciar` (Codex). Responda as 7 perguntas. Leva uns 15 minutos.
3. Abra uma conversa nova e pergunte: **"Quem sou eu e no que devo focar esta semana?"** Se a resposta citar seu contexto real, funcionou.
4. Use por uma semana. Depois `/auditar`, depois `/evoluir`.

## Windows

- **Git Bash** (vem com o Git para Windows) ou **WSL**: use o Caminho 1.
- **PowerShell puro**: use o Caminho 2. O agente copia os arquivos por vocÃª.

## Atualizar

Rode o instalador de novo apontando para a mesma pasta. SÃ³ as skills mudam. Seu contexto, wiki, decisÃµes e auditorias ficam intactos.

---

## InstruÃ§Ãµes para o agente

VocÃª Ã© um agente (Claude Code, Codex ou equivalente) e o usuÃ¡rio pediu para instalar o kit `astra-2cerebro` na pasta atual. FaÃ§a exatamente isto:

1. **Obtenha o kit.** Se `git` estiver disponÃ­vel: `git clone --depth 1 https://github.com/linnoff88-dev/astra-2cerebro.git` em uma pasta temporÃ¡ria. SenÃ£o, baixe e extraia `https://github.com/linnoff88-dev/astra-2cerebro/archive/refs/heads/main.tar.gz` (ou `.zip`).
2. **Confirme o destino.** Ã‰ a pasta de trabalho atual, a menos que o usuÃ¡rio tenha dito outra. NÃ£o instale dentro do clone temporÃ¡rio.
3. **Copie a estrutura.** Copie todo o conteÃºdo de `template/` do kit para o destino, **sem sobrescrever** nenhum arquivo que jÃ¡ exista lÃ¡. Inclua arquivos ocultos (`.gitignore`). Liste o que pulou por jÃ¡ existir.
4. **Instale as skills.** Copie cada pasta de `skills/` do kit para `<destino>/.claude/skills/<nome>/` **e** para `<destino>/.agents/skills/<nome>/`, com conteÃºdo idÃªntico nas duas (ou copie para a primeira e rode `bash scripts/sincronizar-skills.sh` na raiz do destino). Aqui pode sobrescrever: sÃ£o as skills do prÃ³prio kit. NÃ£o copie `node_modules`.
5. **Confira.** Devem existir `<destino>/AGENTS.md`, `<destino>/CLAUDE.md`, `<destino>/.claude/skills/iniciar/SKILL.md` e `<destino>/.agents/skills/iniciar/SKILL.md`.
6. **Limpe.** Remova o clone temporÃ¡rio. NÃ£o apague nada do destino.
7. **Diga ao usuÃ¡rio** que a instalaÃ§Ã£o terminou e que o prÃ³ximo passo Ã© rodar `/iniciar` (Claude Code) ou `$iniciar` (Codex). Se o usuÃ¡rio jÃ¡ pediu para rodar o `/iniciar`, rode.

NÃ£o peÃ§a chaves de API, nÃ£o crie `.env`, nÃ£o inicie repositÃ³rio git sem o usuÃ¡rio pedir.
