# AI Engineering Workflow

Português (Brasil) · [English](Workflow-guide)

**AI Engineering Workflow** é o nome de apresentação do projeto. O repositório continua em `rocker-code/my-ai-skills`; URLs, comandos de instalação, caminhos e identificadores existentes permanecem válidos nesta etapa.

Skills e ferramentas reutilizáveis para um ciclo supervisionado de desenvolvimento com IA, orientado por issues, usando GitHub, OpenSpec, ChatGPT, Codex, Claude e Claude Code.

O repositório define um protocolo compartilhado entre duas camadas de trabalho:

- **Web / coordenação:** requisitos, decisões, arquitetura, entrega de contratos e revisão independente.
- **CLI / execução:** exploração do repositório, OpenSpec, implementação, testes, preparação de PRs e correções da revisão.

O GitHub é a fonte de verdade. Decisões relevantes devem ficar em uma issue, PR, documento de arquitetura, artefato OpenSpec ou código, além do histórico da conversa.

## Navegação

- [Instalação global e atualização](Instalacao-global)
- [Instalação legada por projeto](Instalacao-legada)
- [English](Workflow-guide)

## Visão rápida do roadmap

Use **“Charles, me situa”**, **“Como estamos no MVP?”** ou **“O que faço agora?”** para acionar `roadmap-status` no Web ou no CLI. A skill consulta o GitHub e entrega uma visão de uma tela: onde estamos, foco atual, tabela curta, um próximo passo e decisões pendentes. Pode reunir vários repositórios do mesmo produto; respeita o escopo aprovado e indica dados não verificados. A consulta é somente leitura. Para todas as issues, etapas e tempos de um milestone, use `milestone-progress`.

```bash
npx skills add rocker-code/my-ai-skills --skill roadmap-status
```

Na instalação global, a skill já vem no pacote. Este comando serve para o
método legado ou uma instalação parcial separada.

No agente Web, acrescente às instruções do projeto:

```text
Quando eu pedir “me situa”, “onde estamos”, “como estamos no MVP” ou “o que faço agora”,
consulte em main a skill skills/roadmap-status/SKILL.md do repositório
rocker-code/my-ai-skills pela integração GitHub e siga suas instruções.
Mostre uma visão curta, com tabela de até 5 linhas, um próximo passo e decisões pendentes.
Use o contexto do projeto para identificar os repositórios; consulte o estado atual no GitHub.
Informe limitações de acesso. A consulta não autoriza execução nem alterações no roadmap.
```

O bloco orienta a leitura da [skill](https://github.com/rocker-code/my-ai-skills/blob/main/skills/roadmap-status/SKILL.md); não instala capacidades nativas nem atualiza automaticamente instruções de projetos existentes.

## Worktrees e evolução do milestone

O [protocolo de worktrees](https://github.com/rocker-code/my-ai-skills/blob/main/protocol/WORKTREES.md) define inventário, uma branch/worktree por issue, um executor com escrita por vez, reaproveitamento entre planejamento e implementação, retomada e encerramento seguro. A sessão nova de Apply usa a mesma worktree verificada. Trabalho incompleto ou aguardando merge manual fica preservado; a limpeza automática ocorre após entrega/kaizen e verifica sobras em cada retomada e encerramento. Remove worktrees gerenciadas elegíveis sem confirmação adicional e lista o motivo de cada retenção. A remoção exige entrega confirmada e ausência de alterações/dados locais a preservar.

Use **“Mostre a evolução deste milestone: URL”** ou **“Como está o milestone 13 deste repositório?”** para acionar `milestone-progress`. A consulta retorna tabelas de resumo e de todas as issues com etapa verificada, entrega, PR/CI, bloqueios, próxima ação e tempos registrados. A consulta apenas lê o estado. Comparações históricas precisam de uma referência verificável; sem ela, mostra a fotografia atual e informa a ausência de histórico. Issues sem instrumentação continuam no relatório, com tempos indisponíveis.

```bash
npx skills add rocker-code/my-ai-skills --skill milestone-progress
```

Na instalação global, a skill já vem no pacote. Este comando serve para o
método legado ou uma instalação parcial separada.


## Fluxo de trabalho

O fluxo começa no agente Web: você descreve a necessidade, as skills consultam o contexto e criam/refinam a issue no GitHub. Depois, o agente CLI recebe a issue ou milestone e conduz o planejamento, a implementação e a revisão.

O ciclo passa por descoberta, prontidão, implementação, revisão e conclusão. OpenSpec é obrigatório; `openspec-workflow` rege exploração, propostas, validação da revisão exata, verificação da implementação e arquivamento.

![Fluxo do AI Engineering Workflow: da ideia à issue com agente Web, seguida de planejamento, implementação, validação e merge no CLI.](https://raw.githubusercontent.com/rocker-code/my-ai-skills/main/docs/images/fluxo-my-ai-skills.svg)

O diagrama acima usa diretamente a fonte SVG editável. Para exportar uma versão PNG, execute `inkscape docs/images/fluxo-my-ai-skills.svg --export-type=png --export-filename=docs/images/fluxo-my-ai-skills.png`.

### O fluxo em um olhar

![Planejamento: entender a issue, resolver dúvidas, escrever o OpenSpec e validar o plano.](https://raw.githubusercontent.com/rocker-code/my-ai-skills/main/docs/images/fluxo-planejamento.dark.svg)

![Implementação: codar, testar, validar e arquivar o OpenSpec, depois abrir a PR.](https://raw.githubusercontent.com/rocker-code/my-ai-skills/main/docs/images/fluxo-implementacao.dark.svg)

![Revisão: revisar de forma independente, corrigir achados, passar revisão final e CI, integrar.](https://raw.githubusercontent.com/rocker-code/my-ai-skills/main/docs/images/fluxo-revisao.dark.svg)

![Performance: detectar lentidão, medir o gargalo, otimizar e comparar tempo e cobertura.](https://raw.githubusercontent.com/rocker-code/my-ai-skills/main/docs/images/fluxo-performance-ci.dark.svg)

![Contrato: backend integrado, conferir API, congelar contrato e implementar o app com plano validado.](https://raw.githubusercontent.com/rocker-code/my-ai-skills/main/docs/images/fluxo-contrato.dark.svg)

<details>
<summary>Detalhes técnicos, skills e regras de cada etapa</summary>

### Referência técnica dos fluxos

Leia cada diagrama de cima para baixo. Caixas descrevem ações; losangos indicam decisões. As skills responsáveis aparecem abaixo de cada fluxo, permitindo entender a sequência sem conhecer os comandos instalados. As visões resumem o fluxo existente; validações, sessões independentes e regras do repositório continuam obrigatórias.

#### 1. Da issue à entrega

Comece por uma issue, pela fila do repositório ou por um milestone. O orquestrador aplica o mesmo ciclo de entrega a cada issue elegível.

```mermaid
flowchart TD
    A["1. Selecionar trabalho e conferir dependências"] --> B["2. Entender a issue e validar o plano"]
    B --> C["3. Implementar, testar e abrir a PR"]
    C --> D["4. Revisar, corrigir e passar verificações finais"]
    D --> E["5. Integrar, confirmar fechamento e registrar aprendizados"]
```

| Parte do fluxo | Skills responsáveis |
|---|---|
| Coordenar o escopo selecionado e as dependências | `milestone-orchestrator` |
| Conferir a issue e validar seu plano | `issue-audit`, `implement-issue` |
| Implementar e preparar a PR | `apply-issue`, `prepare-pr` |
| Revisar e resolver achados | `pr-audit`, `github-resolution`, `post-pr-audit` |
| Registrar melhorias comprovadas após o merge | `kaizen` |

Issues independentes podem executar em paralelo, em sessões e árvores de trabalho isoladas. Dependências obrigatórias aguardam merges confirmados. Com **"sem merge"**, o ciclo para em **READY_TO_MERGE**, após revisão e verificações exigidas. Publicação de versões e implantação exigem pedido separado.

#### 2. Planejamento: entender antes de implementar

O agente de planejamento confere a issue contra o código atual, resolve informações ausentes e valida uma revisão exata da proposta OpenSpec. Ele continua automaticamente quando há evidências suficientes.

```mermaid
flowchart TD
    A["Inspecionar a issue e o código atual"] --> B{"Há informações suficientes para planejar?"}
    B -->|Sim| C["Conferir prontidão e escrever a proposta"]
    B -->|Não| D["Refinar requisitos e resolver dúvidas"]
    D --> A
    C --> E["Revisar e validar a revisão exata da proposta"]
    E -->|Aprovado| F["Encaminhar para uma nova sessão de implementação"]
    E -->|Precisa de ajustes| C
```

| Responsabilidade | Skills |
|---|---|
| Coordenar o planejamento | `implement-issue` |
| Verificar afirmações e explorar o comportamento atual | `issue-audit`, `issue-explore` |
| Refinar requisitos ou resolver questões relevantes | `refine-issue`, `resolve-questions` |
| Exigir prontidão e validação da proposta OpenSpec | `issue-ready`, `openspec-workflow` |
| Conferir regras de domínio quando aplicáveis | `magento-review`, `expo-mobile-review` |

Após decisões relevantes, a exploração se repete antes da declaração de prontidão. Questões rotineiras são resolvidas por evidências; decisões materiais de produto ou arquitetura ainda pendentes exigem participação do responsável e bloqueiam apenas o trabalho afetado. Falhas na validação mantêm a issue no planejamento.

#### 3. Implementação: transformar o plano validado em PR

A implementação começa em uma nova sessão, usando a proposta identificada e validada. Os testes comprovam critérios de aceite e riscos concretos; as verificações aplicáveis do repositório continuam obrigatórias.

```mermaid
flowchart TD
    A["Implementar a proposta validada"] --> B["Executar testes focados e verificações exigidas"]
    B --> C{"Verificação aprovada?"}
    C -->|Não| D["Diagnosticar e corrigir a falha"]
    D --> B
    C -->|Sim| E["Validar e arquivar a mudança OpenSpec"]
    E --> F["Executar autorrevisão e abrir a PR"]
```

| Responsabilidade | Skills |
|---|---|
| Implementar e verificar em uma nova sessão | `apply-issue` |
| Exigir verificação, validação estrita e arquivamento | `openspec-workflow` |
| Executar a análise de qualidade aplicável | `sonar` |
| Preparar o commit e a PR com evidências | `prepare-pr` |

Em mudanças com muitas integrações, confira o ambiente e as massas de teste antes de uma execução cara. Comprove primeiro um cenário restrito e depois execute a suíte local completa exigida no commit candidato. Arquive somente após a verificação e a validação estrita passarem; inclua o arquivo e as especificações sincronizadas na mesma PR. Se novas evidências alterarem o contrato validado, retorne ao planejamento antes de continuar a implementação.

#### 4. Revisão: corrigir achados antes do merge

Uma revisão isolada relata achados. Correções e merge só ocorrem em uma execução de resolução autorizada.

```mermaid
flowchart TD
    A["Revisar a PR atual de forma independente"] --> B{"São necessárias correções?"}
    B -->|Sim| C["Corrigir achados válidos e atualizar verificações"]
    C --> A
    B -->|Não| D["Passar pela revisão final independente e CI exigido"]
    D --> E{"Qual o modo de merge?"}
    E -->|Automático, validações aprovadas| F["Integrar e verificar o fechamento da issue"]
    E -->|Manual| G["Pronto para merge pelo responsável"]
```

| Responsabilidade | Skills |
|---|---|
| Revisar requisitos, código e testes de forma independente | `pr-audit` |
| Conferir limites alterados e acoplamento quando aplicável | `architecture-audit` |
| Coordenar correções autorizadas e atualizar auditorias | `github-resolution` |
| Corrigir achados válidos da revisão | `address-pr-review` |
| Executar a validação final independente e o merge autorizado | `post-pr-audit` |
| Registrar aprendizados após merge e fechamento confirmados | `kaizen` |

Uma revisão final ou verificação de CI reprovada mantém a PR em revisão/correção. Um novo envio exige atualizar as evidências afetadas para a revisão atual do código. O merge automático nunca ignora verificações, revisões ou proteções de branch obrigatórias.

#### 5. Desempenho de CI: apoio às etapas existentes

O trabalho de desempenho é encaminhado automaticamente quando uma issue ou alteração aciona suas regras. Ele apoia planejamento, implementação e revisão dentro do ciclo de entrega.

| Quando é necessário | O que acontece | Skills |
|---|---|---|
| Uma issue relata pipeline lenta | Diagnosticar gargalos medidos antes de propor mudanças | `issue-audit` → `ci-performance-audit` |
| Planejar ou implementar melhoria de desempenho | Planejar um experimento limitado e comparar resultados | `implement-issue` / `apply-issue` → `optimize-ci` |
| Preparar ou revisar mudanças relevantes de CI/testes | Conferir evidências de desempenho e obrigações de teste preservadas | `prepare-pr` / `pr-audit` → `ci-performance-audit` |
| Lentidão recorrente comprovada após a entrega | Investigar se uma melhoria específica de processo é justificada | `kaizen` → `ci-performance-audit` |

Adições comuns de testes recebem uma verificação leve. `post-pr-audit` usa as evidências da revisão atual e não inicia automaticamente outra medição de desempenho.

#### 6. Backend para mobile: combinar o contrato primeiro

Os requisitos do consumidor são conferidos no planejamento. Após o merge da implementação do produtor, a entrega final do contrato verifica a API implementada antes do início da implementação do consumidor.

```mermaid
flowchart TD
    A["Implementação do produtor integrada"] --> B["Comparar contrato implementado e necessidades do consumidor"]
    B --> C{"O contrato atende ao consumidor?"}
    C -->|Não| D["Atualizar issues e resolver lacunas do contrato"]
    D -->|Mudanças exigidas no produtor integradas| B
    C -->|Sim| E["Congelar o contrato verificado"]
    E --> F["Iniciar o consumidor com plano validado"]
```

| Responsabilidade | Skills |
|---|---|
| Conferir cenários contra o produtor e congelar o contrato final | `contract-handoff` |
| Atualizar requisitos incompletos do produtor ou consumidor | `refine-issue` |
| Planejar e validar o trabalho do consumidor | `implement-issue` |
| Implementar somente após congelamento final e validação da proposta | `apply-issue` |

Capacidades ausentes no produtor tornam-se dependências obrigatórias. Se apenas a issue consumidora precisar de esclarecimento, atualize-a e repita a comparação; não é necessário alterar o produtor. Uma mudança de contrato após seu congelamento exige revisar a issue consumidora e repetir a entrega do contrato.

</details>

`pr-status` é uma ferramenta de consulta de status. `update-main` e `release` atendem pedidos explícitos de manutenção ou publicação de versões; o fluxo de milestone não publica versões nem implanta automaticamente.

Invocar `/prepare-pr` autoriza a skill a preparar e registrar em commit somente os arquivos da issue atual, enviar sua branch sem forçar e abrir a PR. Isso não autoriza merge. Um pedido explícito de apenas preparação mantém o trabalho local.

Após a implementação e os testes passarem, arquive a mudança OpenSpec concluída na branch da funcionalidade antes de `/prepare-pr`. O arquivo e as especificações vigentes sincronizadas pertencem à mesma PR da issue, evitando uma PR posterior apenas para arquivamento. Nas auditorias, revise a mudança validada em `openspec/changes/archive/` junto às especificações vigentes.

Comece com **"Cuide da issue: URL"** para uma issue, **"Cuide da issue: URL, sem merge"** para integração manual, **"Cuide da fila deste projeto"** para o repositório atual, **"Cuide da fila deste projeto, sem merges"** para impedir merges, ou **"Cuide deste milestone: URL"** para limitar o escopo. `milestone-orchestrator` executa uma vez para o escopo escolhido. Para uma issue, inventaria essa issue e sua PR vinculada verificada; para uma fila ou milestone, inventaria todas as issues selecionadas. Constrói um grafo de dependências e agenda trabalho independente em sessões e árvores de trabalho isoladas, serializando dependências obrigatórias e possíveis conflitos de arquivos. Revisa cada proposta OpenSpec elegível contra a issue e o código atual, valida seu SHA exato sem uma aprovação rotineira do responsável e executa automaticamente novas sessões de implementação, testes, verificação, arquivamento, preparação da PR, resolução, auditorias independentes e CI. O padrão é integrar quando tudo estiver aprovado, respeitando verificações, revisões e proteções de branch; "não faça merge" ou `merge_mode=manual` substitui esse padrão. Issues bloqueadas não interrompem trabalho independente. Se o ambiente não oferecer sessões filhas ou árvores de trabalho isoladas, o agente informa a capacidade ausente em vez de alegar automação completa.

A implementação de produção não começa enquanto houver questões bloqueantes ou antes da validação de prontidão do OpenSpec. Mudanças relevantes exigem uma segunda exploração após as decisões.

## Skills

### Fluxo compartilhado

| Skill | Responsabilidade |
|---|---|
| `roadmap-status` | Situar no roadmap com uma visão curta, foco, bloqueios e próximo passo; Web e CLI, somente leitura. |
| `milestone-orchestrator` | Executar uma issue, a fila atual ou um milestone; revisar e validar propostas OpenSpec identificadas, agendar executores isolados e integrar PRs elegíveis quando aprovadas por padrão. |
| `issue-explore` | Adicionar o protocolo supervisionado de perguntas/saídas do GitHub ao comando oficial `/opsx-explore`; não substitui o comando CLI. |
| `issue-ready` | Reler decisões e exigir a definição de prontidão. |
| `issue-audit` | Verificar as afirmações da issue contra o código atual antes da exploração. |
| `implement-issue` | Auditar, explorar, propor e validar a revisão OpenSpec exata; entregar para execução automaticamente, salvo decisão material pendente. |
| `apply-issue` | Implementar a revisão OpenSpec identificada e validada em uma nova sessão. |
| `openspec-workflow` | Exigir comandos oficiais do OpenSpec, revisão e validação exatas, verificação, validação estrita e arquivamento. |
| `prepare-pr` | Executar autorrevisão, validar e criar/preparar uma PR rastreável. |
| `pr-audit` | Conferir de forma independente as afirmações da PR, limites de confiança, requisitos, OpenSpec, código e testes; publicar achados quando autorizado. |
| `architecture-audit` | Conferir limites e novos acoplamentos sem exigir LikeC4. |
| `github-resolution` | Executar issues/PRs auditadas, corrigir achados válidos e encaminhar cada PR à auditoria final independente e ao merge autorizado. |
| `post-pr-audit` | Executar revisão final independente e validar elegibilidade de merge; integrar quando aprovado por padrão, salvo instrução contrária. |
| `update-ai-workflow` | Atualizar a instalação do my-ai-skills sob demanda, incluindo novas skills em instalações completas, protocolos e auxiliares, preservando agentes, escopo e ajustes locais. |
| `update-main` | Avançar a branch local `main` com segurança após o merge, preservando alterações sem commit. |
| `release` | Publicar uma versão verificada conforme o histórico de mudanças e a política de versões do repositório, somente após CI aprovado no commit exato da versão. |
| `kaizen` | Transformar falhas comprovadas em melhorias específicas do projeto ou processo. |
| `address-pr-review` | Atualizar comentários de revisão, corrigir achados válidos e responder com evidências. |
| `pr-status` | Consultar e classificar o estado atual da PR e a próxima ação. |
| `contract-handoff` | Rastrear cenários do consumidor até os contratos do produtor no planejamento, registrar dependências obrigatórias para lacunas e congelar o contrato implementado antes do trabalho consumidor. |
| `visual-artifact-implementation` | Aplicar exportações visuais aprovadas anexadas às issues usando componentes nativos e evidências de verificação visual, sem fluxo separado. |

### Supervisão Web

As duas skills `chatgpt-web-*` oferecem instruções Markdown portáveis para **ChatGPT, Claude e outros agentes Web com instruções de projeto**. Os nomes atuais são mantidos por compatibilidade. É necessário acesso de leitura às instruções e aos repositórios; alterações de issues exigem conector GitHub autorizado ou integração equivalente. As instruções não instalam capacidades nativas automaticamente e não substituem a execução CLI. Consulte o [protocolo de issues Web](https://github.com/rocker-code/my-ai-skills/blob/main/protocol/CHATGPT_WEB_ISSUES.md).


| Skill | Responsabilidade |
|---|---|
| `refine-issue` | Transformar uma ideia ou rascunho de issue em especificação implementável. |
| `resolve-questions` | Analisar comentários `[QUESTION]` e registrar respostas `[DECISION]` sustentadas por evidências. |
| `chatgpt-web-create-issue` | Supervisão Web: pesquisar contexto e criar issues detalhadas, vinculadas e prontas para implementação. |
| `chatgpt-web-refine-issue` | Supervisão Web: discutir e resolver dúvidas, refinar issues existentes e registrar decisões duráveis. |

### Configurar o projeto no agente Web

Para usar as duas skills nas conversas do projeto, mantenha o conector GitHub disponível com acesso ao `rocker-code/my-ai-skills` e aos repositórios de destino. Copie o bloco abaixo para as **instruções do projeto no agente Web** (ChatGPT, Claude ou equivalente). Ele orienta a consulta das instruções atuais no GitHub; não instala skills automaticamente nem altera as configurações da conta por si só.

Não é necessário anexar os arquivos das skills a cada conversa quando o conector consegue lê-los. As regras detalhadas ficam nos protocolos versionados: alterações passam a ser consultadas após o merge em `main`. Atualize este bloco nas configurações se o próprio texto de encaminhamento mudar. Se a leitura pelo conector falhar, o agente deve informar quais fontes não conseguiu consultar, sem afirmar que aplicou a versão atual.

O mesmo texto pode ser usado nas instruções de projeto do ChatGPT, Claude ou de outro agente que aceite descrições persistentes do projeto. A capacidade depende do ambiente: ler instruções não concede acesso ao GitHub nem permissão para criar issues. Se não houver integração de escrita, o agente pode preparar um rascunho, informando que a publicação não foi realizada.

#### Instruções para copiar

```text
# Rocker Code — Project Instructions

This project uses AI Engineering Workflow, available at
https://github.com/rocker-code/my-ai-skills, as its reference
for software engineering and GitHub issue management.

## Web agent skills (ChatGPT, Claude or equivalent)

Use these instructions in ChatGPT, Claude or another agent with project instructions.
The chatgpt-web-* names are retained for compatibility. Source read access is required;
issue mutations require an authorized GitHub integration.

At the start of each issue creation or review task, use the available GitHub
integration to read the current main version of the relevant skill and shared protocol:

- Creation: skills/chatgpt-web-create-issue/SKILL.md
- Review/refinement: skills/chatgpt-web-refine-issue/SKILL.md
- Protocol: protocol/CHATGPT_WEB_ISSUES.md
- Visual design, when applicable: protocol/VISUAL_ARTIFACTS.md

For quick roadmap queries (“me situa”, “where are we”, “how is the MVP”,
“what should I do next”), read skills/roadmap-status/SKILL.md on main through
GitHub integration and follow it. Show up to 5 table rows, one next step and
pending decisions; disclose access limitations and do not execute changes.

When I ask “update my-ai-skills” or “update this project’s AI workflow”, read
skills/update-ai-workflow/SKILL.md on main and follow it. Run only on explicit
request, preserving agents, scope and local changes. If local execution is
unavailable, report the limitation and give the next required CLI command;
do not claim my local installation was updated.

Also read the necessary references linked by these files. Reuse the reads within
the same task; refresh them after relevant changes. If a source is inaccessible,
report the limitation and do not invent its contents.

## Rules

- Apply the appropriate skill without requiring special commands.
- Inspect issues, comments, decisions, PRs and relevant code; identify the inspected
  revision and existing implementation to avoid duplicate work.
- Preserve Magento, Mobile and Operational App conventions. Distinguish verified
  facts, approved decisions, proposals and open questions.
- Start each issue with a plain summary: what changes, where and what it depends on.
  Define expected behavior, scope, non-goals and observable acceptance criteria.
- Include test scenarios in a table with setup/action, expected result and suggested
  proving layer. Focus on real risks, reuse tests and fixtures and avoid exhaustive
  matrices or duplicate coverage.
- For integrations, document current and expected signatures, examples, states,
  errors, authorization and producer/consumer dependencies. Mark proposed contracts
  as unimplemented/unfrozen; record the effective signature after the handoff
  before final integration.
- For backend, integration or architecture changes, include a simple Mermaid system
  design with verifiable responsibilities and data flow.
- For interfaces, include a character wireframe in a text block, key states/actions
  and accessible, versioned, approved visual references when a design exists.
  Illustrative values are not real data. Follow VISUAL_ARTIFACTS.md; a private
  Claude Artifacts link alone does not prove design access.
- For user-facing content, include i18n and translation using the project's existing
  mechanism and locale: copy, states, errors, accessibility, dates, numbers, currency
  and plurals. Define who localizes API text; do not expose raw enums or keys.
  Preserve domain names/data and provide safe translated fallbacks for unknown
  codes, with representative acceptance criteria and tests.
- Keep behavior, design, wireframes, contract, criteria and tests consistent.
  Narrow changes must preserve unrelated content and decisions.
- Explain technical questions and alternatives simply when a material user decision
  is pending. Resolve routine details through evidence and do not request extra
  confirmation for actions already requested or authorized.
- Record approved decisions in issues when requested. Verify GitHub mutations before
  claiming success and provide links and remaining blockers.
- Do not implement code while authoring/refining issues; execution follows the CLI
  workflow with OpenSpec. Do not invent inspected code, contracts, attachments
  or executed tests.

## Forma de trabalho

Aceite pedidos naturais como:
- "Crie uma issue para..."
- "Analise a issue #123."
- "Responda à dúvida desta issue."
- "Revise as issues do milestone."
- "Atualize a especificação considerando o design anexado."

Não exija que o usuário repita estas instruções.
```

#### Padrão esperado nas issues

| Situação | Conteúdo esperado |
|---|---|
| Toda issue | Resumo, comportamento esperado, limites, critérios de aceite e cenários de teste proporcionais. |
| Implementação existente | Situação atual com evidências/revisão, componentes e testes a reutilizar ou atualizar. |
| API ou integração | Contrato atual → esperado, exemplos, estados/erros, responsabilidades e ordem de entrega. |
| Backend, integração ou arquitetura | System design Mermaid legível em um olhar. |
| Interface | Wireframe em caracteres e referência aprovada/versionada quando disponível, com estados e ações relevantes. |
| Texto apresentado ao usuário | Seção de i18n/tradução, responsabilidade app/API, formatação local e validação representativa. |

As seções são condicionais e seguem o [protocolo compartilhado](https://github.com/rocker-code/my-ai-skills/blob/main/protocol/CHATGPT_WEB_ISSUES.md). O agente Web prepara e refina o backlog; o agente CLI continua responsável pela exploração, validação OpenSpec, implementação, testes e PR. Configurar o bloco acima é uma ação do usuário; uma PR neste repositório não atualiza as instruções de projetos já existentes no ChatGPT, Claude ou outro agente Web.

### Verificações de domínio

| Skill | Responsabilidade |
|---|---|
| `magento-review` | Conferir arquitetura e implementação Adobe Commerce/Magento, incluindo reutilização nativa e concorrência. |
| `expo-mobile-review` | Conferir navegação, estado, GraphQL, resiliência, acessibilidade e testes de ponta a ponta em Expo/React Native. |
| `sonar` | Executar análise de qualidade e segurança SonarQube independente de agente, busca de segredos, classificação e evidências de correção. |

### Aplicar designs aprovados

Anexe à issue a exportação aprovada e versionada do Claude Artifact (ZIP ou arquivos acessíveis) e capturas de referência. Inclua o link original como contexto opcional, as telas de destino e os comportamentos que devem ser preservados. Depois use **"Cuide da issue: URL"**. `issue-audit` e `apply-issue` aplicam automaticamente o [protocolo de artefatos visuais](https://github.com/rocker-code/my-ai-skills/blob/main/protocol/VISUAL_ARTIFACTS.md), planejamento OpenSpec, componentes nativos e verificação representativa. Links privados inacessíveis e falta de ferramentas visuais devem ser informados, sem suposições.

## Protocolo GitHub

Marcadores de discussão:

```text
[QUESTION]
[DECISION]
[IMPLEMENTATION NOTE]
[RESOLVED]
```

Severidades de revisão:

```text
[BLOCKER]
[MUST FIX]
[SHOULD FIX]
[NICE TO HAVE]
```

A cobertura segue [TEST_STRATEGY.md](https://github.com/rocker-code/my-ai-skills/blob/main/protocol/TEST_STRATEGY.md) automaticamente no planejamento, implementação e revisão. Os agentes selecionam cenários representativos a partir dos critérios de aceite e riscos concretos, reutilizam massas de teste e evitam duplicar toda a matriz de regras em testes unitários, integrados e GraphQL. Revisores devem justificar testes extras pela falha que as evidências atuais não detectariam. As verificações exigidas continuam obrigatórias; falhas repetidas são agrupadas por obrigação/assinatura num único bloco `attempt-log` do handoff, com diagnóstico antes da terceira tentativa e verificação pelo auxiliar; bloqueio válido não é aprovação para PR. Nenhuma instalação extra de skill ou etapa de aprovação é necessária. Testes existentes do comportamento afetado também são avaliados por redundância ou expectativas obsoletas. Uma simplificação ampla da suíte é uma tarefa dedicada e medida, preservando a comprovação de cada teste consolidado, migrado ou removido.
A revisão de pré-flight identifica consumidores reais de configuração compartilhada, amostra focal e premissas de fixture antes da suíte ampla, reconcilia política vigente na retomada e mantém verificações proporcionais para mudanças sem impacto transversal.

Consulte [AI_WORKFLOW.md](https://github.com/rocker-code/my-ai-skills/blob/main/protocol/AI_WORKFLOW.md), [GITHUB_CONVENTIONS.md](https://github.com/rocker-code/my-ai-skills/blob/main/protocol/GITHUB_CONVENTIONS.md), [REVIEW_POLICY.md](https://github.com/rocker-code/my-ai-skills/blob/main/protocol/REVIEW_POLICY.md) e [CI_PERFORMANCE.md](https://github.com/rocker-code/my-ai-skills/blob/main/protocol/CI_PERFORMANCE.md) para as regras oficiais.

## Scripts auxiliares

Os scripts de contexto exigem `gh` e `jq`; os scripts de tempo exigem Python 3.10+ e acesso pelo GitHub CLI. `workflow-event` atualiza um comentário estruturado oculto por issue/execução; `workflow-report` apenas consulta:

```bash
scripts/issue-context https://github.com/owner/repo/issues/123
scripts/pr-context https://github.com/owner/repo/pull/124
scripts/workflow-status https://github.com/owner/repo/issues/123
scripts/workflow-event new-run-id
scripts/workflow-report https://github.com/owner/repo/issues/123
```

### Métricas de tempo

O orquestrador cria um identificador de execução compartilhado e registra as fronteiras reais com `workflow-event`. Mantém um comentário estruturado oculto por issue/execução; cada evento atualiza esse comentário em vez de publicar outro. Para um milestone, inicialize todas as issues selecionadas com o mesmo identificador, inclusive bloqueadas ou em fila. Registre início/fim das etapas e início/fim explícitos das esperas. Retrabalho só é registrado quando uma etapa já concluída precisa ser refeita por achado de revisão, verificação reprovada, replanejamento ou reabertura. Os exemplos abaixo usam a CLI opcional.

```bash
RUN_ID=$(scripts/workflow-event new-run-id)
scripts/workflow-event run-start --issue https://github.com/owner/repo/issues/123 \
  --run-id "$RUN_ID" --scope single_issue --agent codex
scripts/workflow-event stage-start --issue https://github.com/owner/repo/issues/123 \
  --run-id "$RUN_ID" --stage issue_audit --worker-id orchestrator --agent codex
scripts/workflow-event stage-end --issue https://github.com/owner/repo/issues/123 \
  --run-id "$RUN_ID" --stage issue_audit --worker-id orchestrator --status completed
scripts/workflow-event dispatch --issue https://github.com/owner/repo/issues/123 \
  --run-id "$RUN_ID" --stage tests --worker-id worker-1 --execution-kind job --execution-id job-42
scripts/workflow-event observe --issue https://github.com/owner/repo/issues/123 \
  --run-id "$RUN_ID" --stage tests --worker-id worker-1 --execution-kind job --execution-id job-42 \
  --state completed --source runtime_event --report present --log-ref runtime:job-42
scripts/workflow-event stage-end --issue https://github.com/owner/repo/issues/123 \
  --run-id "$RUN_ID" --stage tests --worker-id worker-1 --execution-kind job --execution-id job-42 --status completed
scripts/workflow-event run-end --issue https://github.com/owner/repo/issues/123 \
  --run-id "$RUN_ID" --status completed

scripts/workflow-report https://github.com/owner/repo/issues/123
scripts/workflow-report https://github.com/owner/repo/milestone/7 --run-id "$RUN_ID"
scripts/workflow-report https://github.com/owner/repo/milestone/7 --format json
scripts/workflow-report https://github.com/owner/repo/milestone/7 --format csv
```

Nos eventos de espera, informe a etapa e um motivo: `owner_input`, `dependency`, `ci`, `tests` (testes locais), `review`, `environment` (ambiente indisponível), `runtime_capacity`, `external` ou `other`. Para retrabalho, use `--reason review|ci|replan|reopened|other` e vincule evidências com `--evidence` (URL do GitHub, SHA de commit ou `evidence:<id>`). Valores opcionais de agente/modelo só são registrados quando o ambiente os fornece. Não inclua prompts ou dados sensíveis.

`dispatch` abre a etapa de um worker assíncrono sem confundir retorno imediato com conclusão. `observe` aceita `--state running|completed|failed|interrupted|unknown` e `--source runtime_event|runtime_query|ci_api|process_exit|test_report` (confirmatórias) ou `agent_prose|container_state` (insuficientes). Informe `--observed-at` (ISO-8601 com fuso) para callbacks atrasados; `at` guarda o instante efetivo e `recorded_at` a gravação. Use `--execution-kind worker|process|job|test_run|ci_run` com `--execution-id` seguro, e repita ambos no `stage-end` tipado. Para testes com `workflow-evidence`, o ID emitido antes da execução é `--execution-kind test_run --execution-id <evidence_id>` e vincule `--evidence evidence:<evidence_id>`; para `ci_run`, use o ID do run de CI. `--report present` e `evidence:` são fatos/referências, **não** aprovação: somente `workflow-evidence verify` verifica a prova. `--log-ref` aceita URL HTTPS de `github.com` sem credenciais/consulta, SHA ou referência tipada segura (não `http`/`file`); `--next` descreve o próximo passo em uma linha.

O relatório mostra o tempo de ciclo da issue, trabalho registrado, esperas explícitas, etapas, retrabalho, achados de revisão e verificações reprovadas/pendentes. O resumo Markdown/JSON (`status_summary`) traz etapa atual, estado observado, última observação confirmada, bloqueio, próximo passo e horário da verificação; `incomplete_evidence` identifica execução de teste sem término ou relatório confirmado. No milestone, inclui contagens por estado e medianas por etapa; apresenta P90 apenas com pelo menos cinco amostras. Use `--run-id` para consultar uma execução comum do milestone. A soma do trabalho pode superar o tempo de calendário quando há execução paralela. Trabalho registrado termina na primeira observação terminal confirmatória da mesma execução e desconta esperas explícitas; não é tempo de raciocínio interno do modelo. Dados ausentes são indisponíveis, nunca inferidos de labels ou conversas. CSV mantém o formato anterior.

As métricas apoiam `kaizen`: após a conclusão, compare gargalos recorrentes com retrabalho e evidências de qualidade antes de sugerir mudanças no processo. Uma execução lenta isolada não justifica alterar uma etapa de validação. Tokens e custos não são estimados quando o ambiente não os fornece.


Os auxiliares de contexto normalizam os dados atuais do GitHub para que os agentes atualizem comentários, decisões, revisões e CI em vez de depender de conversas antigas.

## Manter referências das skills

Os diretórios `skills/`, `protocol/`, `templates/` e os scripts auxiliares na raiz continuam sendo as fontes oficiais usadas pelo `skills.sh`. Skills que referenciam protocolos ou modelos compartilhados recebem uma cópia gerada em seu próprio diretório `references/`, pois `skills.sh` instala apenas o diretório da skill. Após alterar as fontes oficiais, regenere as referências sem depender de plugin:

```bash
scripts/sync-skill-references
```

A antiga distribuição como plugin pessoal ChatGPT/Codex foi descontinuada neste repositório. Para OpenCode, use a [instalação global](Instalacao-global); para instalações por projeto ou outros agentes, consulte o [procedimento legado](Instalacao-legada). Instalações pessoais antigas não são desinstaladas automaticamente. O suporte às skills Codex e ao fluxo ChatGPT Web permanece disponível.

## Cuidar de uma issue

Use um dos pedidos:

```text
Cuide da issue: https://github.com/owner/repo/issues/123
Cuide da issue: https://github.com/owner/repo/issues/123, sem merge
```

O mesmo `milestone-orchestrator` atende à entrada com `scope=single_issue`; não é necessário outro nome de skill ou sequência manual. Ele audita, planeja/valida OpenSpec, implementa em nova sessão, verifica/arquiva, prepara a PR, revisa de forma independente, corrige achados e chega a merge/conclusão/kaizen quando todas as validações passam. O segundo pedido para em `READY_TO_MERGE`.

Uma proposta ou PR de implementação existente é retomada a partir das evidências atuais. Issues relacionadas são consultadas como dependências e não executadas automaticamente. Uma dependência obrigatória sem merge, decisão material pendente ou capacidade ausente do ambiente é informada como bloqueio. Uma issue fechada é inspecionada e relatada sem reabertura. O encaminhamento automático de desempenho de CI também se aplica aqui.

## Regras de milestones

- Invoque com a fila do repositório atual ou um milestone identificável. A primeira saída é um inventário de dependências e o próximo trabalho desbloqueado, com evidências para a ordem proposta.
- O estado é reconstruído a partir de decisões da issue, revisão OpenSpec registrada em commit, revisão atual da PR, revisões e CI. Um status inferido por ferramenta ou resumo do ai-memory não comprova validação da proposta nem decisão de produto.
- Agende trabalho independente por dependência e risco de conflito, usando sessões e árvores de trabalho isoladas. Aguarde pré-requisitos com merge para trabalhos dependentes. Resolva ciclos de dependência e vínculos incertos antes de executar o trabalho afetado.
- O agente revisa e valida a proposta OpenSpec identificada; a participação do responsável fica reservada a decisões materiais pendentes. O padrão é integrar quando tudo estiver aprovado após a revisão final e verificações exigidas; "não faça merge" ou `merge_mode=manual` substitui o padrão. O orquestrador não publica versões nem implanta.
- Se uma nova sessão de implementação não estiver disponível, preserve o plano registrado em commit e entregue instruções de continuidade para copiar. Uma execução interrompida ou reprovada retoma a última etapa comprovada.
- Merge da PR e fechamento da issue são verificados antes de kaizen. ghpending é opcional para triagem diária; GitHub Project é uma visão de planejamento do produto.

## Fluxo entre repositórios

Para trabalho backend → mobile:

1. faça merge das issues de contrato do backend;
2. execute `contract-handoff` contra o código final do backend e a issue mobile;
3. atualize a issue consumidora, se necessário;
4. declare `CONTRACT FROZEN`;
5. só então implemente o consumidor.

Se o contrato do produtor mudar após o congelamento, revise explicitamente a issue consumidora e repita a entrega do contrato.
## Otimização de CI

Os comandos existentes de fila e milestone encaminham automaticamente o trabalho relevante a duas skills de domínio:

| Skill | Responsabilidade |
|---|---|
| `ci-performance-audit` | Diagnosticar gargalos medidos e revisar de forma independente as evidências de otimização e a preservação das obrigações de CI. |
| `optimize-ci` | Orientar experimentos limitados pelas etapas existentes de planejamento OpenSpec, implementação em nova sessão e revisão. |

Não é necessária invocação manual. Issues de desempenho acionam diagnóstico/planejamento; mudanças relevantes em fluxos, massas de teste, preparação do ambiente ou seleção de testes acionam revisão proporcional; kaizen diagnostica lentidão recorrente comprovada. Adições comuns de testes recebem uma verificação leve, não uma medição hospedada obrigatória. Autoridade de agendamento e merge continua com o orquestrador e as skills de revisão.

Consulte [CI_PERFORMANCE.md](https://github.com/rocker-code/my-ai-skills/blob/main/protocol/CI_PERFORMANCE.md). Compare tempo decorrido, minutos de execução e comprovação de comportamento; uma pipeline verde e mais rápida, sozinha, não comprova melhoria. Orientações específicas de Magento estão embarcadas em ci-performance-audit. Após alterar fontes compartilhadas, regenere as referências com `scripts/sync-skill-references`.

## Referências e agradecimentos

Muitas das ideias, práticas e ferramentas usadas aqui não foram inventadas por mim. Estou reunindo, experimentando e adaptando soluções de diferentes projetos para construir um workflow de engenharia com IA que funcione para mim e para os meus projetos.

Minha contribuição está na combinação dessas peças, nas instruções que conectam cada etapa e nos ajustes que surgem do uso no dia a dia. O crédito pelas ferramentas e pelas ideias originais pertence aos seus respectivos autores e comunidades.

| Referência | Papel neste workflow |
|---|---|
| [OpenSpec](https://github.com/Fission-AI/OpenSpec) | Desenvolvimento orientado por especificações: exploração, proposta, validação, implementação e arquivamento. |
| [skills.sh / Vercel Skills CLI](https://github.com/vercel-labs/skills) | Distribuição e instalação das skills usadas pelos agentes. |
| [ai-memory — Fabio Akita](https://github.com/akitaonrails/ai-memory) | Continuidade de contexto e transferência de trabalho entre sessões e agentes. |
| [OpenAI Codex](https://github.com/openai/codex) | Agente de programação utilizado na execução e revisão do trabalho. |
| [Claude Code](https://code.claude.com/docs/en/overview) | Agente de programação utilizado na execução e revisão do trabalho. |
| [OpenCode](https://opencode.ai/) | Ambiente de execução de agentes de programação. |
| [ChatGPT](https://chatgpt.com/) e [Claude](https://claude.ai/) | Ambientes Web usados para discutir requisitos, criar/refinar issues e registrar decisões. |
| [GitHub](https://docs.github.com/) e [GitHub CLI](https://cli.github.com/) | Issues, PRs, decisões, revisões e acesso ao contexto do repositório. |
| [GitHub Actions](https://github.com/features/actions) | Automação das verificações de integração contínua. |
| [SonarQube](https://www.sonarsource.com/products/sonarqube/) | Análise de qualidade e segurança de código. |
