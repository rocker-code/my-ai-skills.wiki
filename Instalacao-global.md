# Instalação global

Português (Brasil) · [English](Global-installation)

Instale ou atualize as skills para o fluxo completo de desenvolvimento:

```bash
npx skills add rocker-code/my-ai-skills -g -a opencode -a codex -s '*'
```

## Agentes CLI

Instale ou atualize as skills globalmente com o [skills.sh](https://skills.sh). Você precisa de Node.js 22.20 ou superior e npm.

| Agente | Opção de instalação | Para abrir |
|---|---|---|
| OpenCode | `-a opencode` | `opencode` |
| Codex CLI | `-a codex` | `codex` |
| Claude Code | `-a claude-code` | `claude` |
| Google Gemini CLI | `-a gemini-cli` | `gemini` |

Para instalar no Claude Code e no Gemini CLI:

```bash
npx skills add rocker-code/my-ai-skills -g -a claude-code -a gemini-cli -s '*'
```

Mantenha apenas as opções dos agentes que você usa. Claude Code e Gemini CLI carregam as skills. O fluxo completo do `develop`, com sessões nativas separadas para planejamento e entrega, está documentado para OpenCode e Codex. [Detalhes de execução](https://github.com/rocker-code/my-ai-skills/blob/main/skills/develop/references/AI_WORKFLOW.md#native-execution-boundaries)

O Gemini CLI continua aceitando autenticação por chave de API. O Google encerrou o login para contas individuais, incluindo Google AI Pro e Ultra, e direciona esses usuários ao Antigravity CLI. [Comunicado do Google](https://developers.google.com/gemini-code-assist/docs/deprecations/code-assist-individuals) · [Agent Skills no Gemini CLI](https://geminicli.com/docs/cli/skills/)

## OpenSpec e GitHub

Para executar o fluxo completo, instale Git, GitHub CLI (`gh`), Python 3.10+ e OpenSpec 2.x. Autentique o agente escolhido e execute `gh auth login`.

No primeiro uso, o agente confere a integração com OpenSpec e pede autorização se precisar inicializar ou atualizar o projeto. O OpenSpec disponibiliza as skills oficiais pelo perfil do projeto.

[Configurar ChatGPT ou Claude no navegador](https://github.com/rocker-code/my-ai-skills/blob/2b77d984f9da55a1c27a9ad181cab6fdd2bbc776/docs/setup.md#agentes-web) · [Guia do fluxo](Guia-do-fluxo)
