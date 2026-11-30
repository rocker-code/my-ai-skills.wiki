# AI Engineering Workflow

Português (Brasil) · [English](Workflow-guide)

![Como funciona: conversa com um agente Web, issue no GitHub, planejamento, implementação, verificação e merge.](https://raw.githubusercontent.com/rocker-code/my-ai-skills/2b77d984f9da55a1c27a9ad181cab6fdd2bbc776/docs/images/fluxo-my-ai-skills.svg)

## Da ideia à issue

No ChatGPT, Claude ou outro agente Web, descreva o que você quer construir ou corrigir. As skills `create-issue` e `refine-issue` organizam o escopo, os critérios de aceite e as decisões no GitHub. Elas também podem ser usadas no CLI. [Configurar o agente Web](https://github.com/rocker-code/my-ai-skills/blob/2b77d984f9da55a1c27a9ad181cab6fdd2bbc776/docs/setup.md#agentes-web)

## Da issue ao PR

A skill [`develop`](https://github.com/rocker-code/my-ai-skills/blob/main/skills/develop/SKILL.md) coordena duas sessões nativas na mesma worktree:

1. **Planejamento:** Explore → revisão da solução → Propose. A segunda sessão recebe a revisão exata da proposta.
2. **Implementação e entrega:** Apply → Verify → Archive. Testes e revisão final verificam a entrega. O PR registra os resultados dos testes e o commit verificado.

O fluxo completo está documentado para OpenCode e Codex. Claude Code e Google Gemini CLI podem carregar as skills pelo skills.sh. [Instalação e compatibilidade](Instalacao-global)

| Para | Digite no agente |
|---|---|
| Implementar uma issue | `Cuide da issue: <URL>` |
| Executar um milestone, uma issue por vez | `Cuide deste milestone: <URL>` |
| Fazer o merge manualmente | `Cuide da issue: <URL>, sem merge` |
| Retomar após uma interrupção | `Continue de onde parou` |

Para retomar, abra uma nova sessão na worktree da issue. O agente confere o trabalho já registrado antes de continuar. O merge padrão depende das verificações e revisões exigidas.

[Changelog](https://github.com/rocker-code/my-ai-skills/blob/main/CHANGELOG.md) · [Detalhes do fluxo](https://github.com/rocker-code/my-ai-skills/blob/main/skills/develop/references/AI_WORKFLOW.md)
