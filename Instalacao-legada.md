## Instalação passo a passo (legado, para instalações por projeto)

As etapas abaixo descrevem o procedimento anterior e **não são necessárias**
para a [instalação global](Instalacao-global); em particular, as etapas 4, 5
e 6 não fazem parte da instalação global. Não misture os dois métodos sem
conferir precedência de skills e personalizações existentes.

Use o terminal no repositório da aplicação em que os agentes vão trabalhar. Os exemplos usam Bash (Linux, macOS ou Git Bash) e OpenCode; substitua `opencode` por `codex` ou `claude-code` conforme seu agente.

### 1. Conferir pré-requisitos e acesso ao GitHub

Instale Git, Node.js/npm compatíveis com os [requisitos do OpenSpec](https://github.com/Fission-AI/OpenSpec), GitHub CLI, jq, Python 3.10+ e o agente escolhido. Confira:

```bash
git --version
node --version
npm --version
gh --version
jq --version
gh auth status
```

Se o GitHub CLI não estiver autenticado, execute `gh auth login` neste ambiente. O acesso a repositórios privados precisa estar disponível tanto para o instalador quanto para o agente executor. Os auxiliares usam a autenticação do GitHub CLI; agentes Web precisam de sua própria conexão ao GitHub.

### 2. Instalar as skills para seu agente

Na raiz do repositório da aplicação:

```bash
cd /path/to/your-project
npx skills add rocker-code/my-ai-skills --skill '*' -a opencode -y
```

Isso instala todas as skills para o agente selecionado no escopo do projeto. Para uma instalação pessoal compartilhada entre projetos, use:

```bash
npx skills add rocker-code/my-ai-skills --skill '*' -a opencode -g -y
```

Escolha o escopo conscientemente. Para vários agentes, informe `-a opencode -a codex -a claude-code`. Use `--skill '*'` para selecionar todas as skills desses agentes; `--all` seleciona todas as skills **e todos os agentes**. Consulte a [documentação do CLI de skills](https://github.com/vercel-labs/skills).

Para uma instalação parcial, repita `--skill <name>`. Instale também as skills chamadas pelo fluxo escolhido, além da skill de entrada; instalar somente `milestone-orchestrator` não instala todos os executores automaticamente.

### 3. Inicializar OpenSpec no repositório da aplicação

Neste método legado, as skills exigem OpenSpec, mas não instalam seu CLI nem
inicializam o projeto (diferentemente do instalador global, que prepara o CLI
quando ausente):

```bash
npm install -g @fission-ai/openspec@latest
openspec --version
openspec init
```

Selecione o agente executor no inicializador. Se o projeto já estiver inicializado, confira a configuração existente e use `openspec update` para atualizar as integrações geradas, sem recriar a configuração. Preserve as instruções e configurações específicas do repositório.

Use os comandos gerados para seu agente: a sintaxe pode variar entre agentes e versões do OpenSpec. A skill `openspec-workflow` verifica os comandos oficiais disponíveis na versão instalada. Consulte o [guia de início do OpenSpec](https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md).

### 4. Obter os arquivos complementares

O instalador de skills copia seus diretórios e referências embarcadas. Ele **não** copia `protocol/`, `templates/` ou `scripts/` da raiz do repositório para a aplicação.

Clone a fonte uma vez em um local separado. Mantenha o terminal no repositório da aplicação:

```bash
MY_AI_SKILLS_SOURCE="$HOME/.local/share/my-ai-skills-legacy-source"
mkdir -p "$(dirname "$MY_AI_SKILLS_SOURCE")"
gh repo clone rocker-code/my-ai-skills "$MY_AI_SKILLS_SOURCE"
```

Se já houver um clone, defina `MY_AI_SKILLS_SOURCE` com seu caminho absoluto e pule o comando de clonagem.

### 5. Copiar protocolos, modelos e auxiliares para o projeto

Este guia usa `.ai-workflow/` para cópias visíveis no projeto. É uma convenção documentada de instalação, não um caminho criado automaticamente pelo instalador de skills.

```bash
mkdir -p .ai-workflow/protocol .ai-workflow/templates .ai-workflow/scripts
cp "$MY_AI_SKILLS_SOURCE"/protocol/*.md .ai-workflow/protocol/
cp -R "$MY_AI_SKILLS_SOURCE"/templates/. .ai-workflow/templates/
cp "$MY_AI_SKILLS_SOURCE"/scripts/issue-context .ai-workflow/scripts/
cp "$MY_AI_SKILLS_SOURCE"/scripts/pr-context .ai-workflow/scripts/
cp "$MY_AI_SKILLS_SOURCE"/scripts/workflow-status .ai-workflow/scripts/
cp "$MY_AI_SKILLS_SOURCE"/scripts/workflow-event .ai-workflow/scripts/
cp "$MY_AI_SKILLS_SOURCE"/scripts/workflow-report .ai-workflow/scripts/
cp "$MY_AI_SKILLS_SOURCE"/scripts/workflow_metrics.py .ai-workflow/scripts/
cp "$MY_AI_SKILLS_SOURCE"/scripts/workflow_events.py .ai-workflow/scripts/
cp "$MY_AI_SKILLS_SOURCE"/scripts/worktree-reservation .ai-workflow/scripts/
cp "$MY_AI_SKILLS_SOURCE"/scripts/worktree_registry.py .ai-workflow/scripts/
cp "$MY_AI_SKILLS_SOURCE"/scripts/workflow-evidence .ai-workflow/scripts/
cp "$MY_AI_SKILLS_SOURCE"/scripts/workflow_evidence.py .ai-workflow/scripts/
cp "$MY_AI_SKILLS_SOURCE"/scripts/preflight-check .ai-workflow/scripts/
cp "$MY_AI_SKILLS_SOURCE"/scripts/attempt-log .ai-workflow/scripts/
cp "$MY_AI_SKILLS_SOURCE"/scripts/attempt_log.py .ai-workflow/scripts/
chmod +x .ai-workflow/scripts/issue-context \
  .ai-workflow/scripts/pr-context \
  .ai-workflow/scripts/workflow-status \
  .ai-workflow/scripts/workflow-event \
  .ai-workflow/scripts/workflow-report \
  .ai-workflow/scripts/worktree-reservation \
  .ai-workflow/scripts/workflow-evidence \
  .ai-workflow/scripts/preflight-check \
  .ai-workflow/scripts/attempt-log
```

| Arquivos instalados | Finalidade |
|---|---|
| `protocol/AI_WORKFLOW.md` | Ciclo de trabalho, prontidão e validações da implementação. |
| `protocol/GITHUB_CONVENTIONS.md` | Convenções duráveis para issues, decisões e PRs. |
| `protocol/REVIEW_POLICY.md` | Severidades de revisão e regras de evidência. |
| `protocol/CI_PERFORMANCE.md` | Otimização medida e preservação das obrigações de CI. |
| `protocol/TEST_STRATEGY.md` | Cobertura por risco, camadas de comprovação, diagnóstico e critérios de parada. |
| `templates/pull-request.md`, `templates/github/*.md` | Formatos de PR, pergunta, decisão, revisão e contrato de integração. |
| `scripts/issue-context`, `scripts/pr-context`, `scripts/workflow-status` | Consulta de contexto atual do GitHub; exige `gh` e `jq`. |
| `scripts/workflow-event`, `scripts/workflow-report`, `scripts/workflow_metrics.py`, `scripts/workflow_events.py` | Registro opcional de eventos e relatórios; exige `gh` e Python 3.10+. |
| `scripts/worktree-reservation`, `scripts/worktree_registry.py` | Reserva cooperante de escrita, fingerprint versionado, retomada com inventário e tratamento restrito de bytecode; exige Git e Python 3.10+ em POSIX (`fcntl`). Consulte `protocol/WORKTREES.md`. |
| `scripts/workflow-evidence`, `scripts/workflow_evidence.py`, `scripts/worktree_registry.py` | Registro, verificação e transporte de evidência de testes; exige Python 3.10+, Git e `gh` apenas para GitHub. |
| `scripts/preflight-check` | Pré-flight opcional de dependências Composer/npm versus lock e alterações de política desde o commit do plano; somente leitura, exige Python 3.10+ e Git para `policy`. Se indisponível, faça a verificação manual. |
| `scripts/attempt-log`, `scripts/attempt_log.py` | Verificação estrutural do bloco de hipóteses e tentativas no handoff/PR; exige Python 3.10+, sem ler o manifesto de evidência. |

Exemplo: `.ai-workflow/scripts/workflow-evidence record --obligation T1:src/** --selection tests/ -- python3 -m unittest discover -s tests` emite um ID antes de executar e armazena o log no diretório Git comum. `verify <id> --format json` confere HEAD, index/diff, configuração e identificadores de ambiente declarados; `export <id> --output bundle.tar.gz` e `import bundle.tar.gz` transportam logs entre clones. Declare `--env-id NAME=ID` não secreto para cada perfil relevante (não use valores de env/credenciais), e `--report`/`--output-dir` para saídas. `publish <id> --issue URL` publica apenas metadados: comentários locais sem pacote não são prova completa. Revise pacotes antes de compartilhá-los; `prune --older-than 30` apenas simula até `--yes`. O gate local final deve ser registrado e verificado no HEAD limpo depois do commit de archive/preparação da PR; seu ID fica fora do commit e qualquer commit seguinte exige novo gate. O helper não substitui a reserva de checkout nem testes obrigatórios.
Saídas declaradas não podem excluir código rastreado. Um registro local aprovado sem gate tipado (`required_gate: null`) pode ser inspecionado como `verified/passed`, mas sua obrigação é `not_required` e `verify` retorna 3: isso não comprova gate local obrigatório. Só gate local tipado no HEAD final limpo pode satisfazê-lo; confirme antes a exigência independentemente na política do repositório, não no manifesto, seleção ou status declarados pelo produtor importado. O checksum do pacote prova a integridade do transporte, não a confiabilidade das alegações do produtor. Uma projeção pública hospedada confirma apenas a execução: `verify <id> --from-github <URL> --base-branch main --hosted-obligation <ID>` exige vínculo independente à política protegida e ao job/check do run; sem obrigação ou vínculo, o exit code é 3. O vínculo atual suporta branch protection com checks; se a política depender só de rulesets ou a API não confirmar a origem do check, o gate permanece pendente. Importação limita a expansão do pacote (256 MiB no total, 64 MiB por membro, 1024 membros).

`scripts/sync-skill-references` mantém as referências das skills neste repositório. Não o instale como auxiliar de execução da aplicação.

As referências embarcadas nas skills já contêm os protocolos e modelos aplicáveis. As cópias no projeto tornam essas regras e ferramentas acessíveis à equipe; copiá-las, por si só, não registra skills no agente.

### 6. Vincular as instruções do projeto aos arquivos instalados

Acrescente a orientação abaixo ao `AGENTS.md` existente (ou ao arquivo de instruções efetivamente lido pelo agente), adaptando-a às regras do projeto. Preserve as instruções existentes; não substitua o arquivo:

```markdown
## Fluxo de desenvolvimento com IA

Use o fluxo AI Engineering Workflow instalado para trabalho orientado por issues.
Leia .ai-workflow/protocol/AI_WORKFLOW.md,
.ai-workflow/protocol/GITHUB_CONVENTIONS.md e
.ai-workflow/protocol/REVIEW_POLICY.md e
.ai-workflow/protocol/TEST_STRATEGY.md antes de executar esse fluxo.
Para trabalho de CI ou desempenho de testes, leia também
.ai-workflow/protocol/CI_PERFORMANCE.md.

Use .ai-workflow/templates/ para os formatos compartilhados de saída.
Atualize as evidências do GitHub com .ai-workflow/scripts/issue-context,
.ai-workflow/scripts/pr-context e .ai-workflow/scripts/workflow-status.
Preserve as restrições do projeto, o escopo e o modo de merge escolhidos pelo usuário.
```

Para Claude Code, coloque a orientação no `CLAUDE.md` ou referencie o arquivo compartilhado de instruções. Registre instruções, protocolos, modelos e auxiliares em commit se a instalação for destinada à equipe.

### 7. Verificar e iniciar o fluxo existente

```bash
npx skills list
test -f .ai-workflow/protocol/CI_PERFORMANCE.md
test -f .ai-workflow/protocol/TEST_STRATEGY.md
test -x .ai-workflow/scripts/issue-context
test -x .ai-workflow/scripts/pr-context
test -x .ai-workflow/scripts/workflow-status
test -x .ai-workflow/scripts/workflow-event
test -x .ai-workflow/scripts/workflow-report
test -f .ai-workflow/scripts/workflow_metrics.py
test -x .ai-workflow/scripts/worktree-reservation
test -f .ai-workflow/scripts/worktree_registry.py
test -x .ai-workflow/scripts/workflow-evidence
test -f .ai-workflow/scripts/workflow_evidence.py
test -x .ai-workflow/scripts/preflight-check
test -x .ai-workflow/scripts/attempt-log
test -f .ai-workflow/scripts/attempt_log.py
python3 --version
.ai-workflow/scripts/issue-context https://github.com/owner/repo/issues/123
```

Substitua a URL de exemplo por uma issue acessível. Para skills globais, confira também `npx skills list -g`. Reinicie o agente ou abra uma nova sessão para que ele descubra as skills instaladas.

Comece com **"Cuide da issue: URL"**, **"Cuide da fila deste projeto"** ou **"Cuide deste milestone: URL"**. O fluxo de entrada encaminha automaticamente às skills de apoio nas condições documentadas; não é necessário invocar cada caixa do diagrama. Carregar skills não cria um agendador em segundo plano: é preciso iniciar uma execução e o ambiente deve oferecer as ferramentas e sessões isoladas exigidas.

### 8. Manter a instalação atualizada

Depois de instalar `update-ai-workflow`, peça **“Atualize o my-ai-skills deste projeto”**. O agente identifica a instalação e atualiza as skills e os arquivos complementares existentes, preservando escopo, agentes e personalizações. Instalações completas recebem também as novas skills; seleções parciais são mantidas. A execução ocorre **somente quando você pedir**, sem agendamento ou atualização ao iniciar tarefas.

Instale a skill uma vez para seu agente e escopo (exemplo: OpenCode no projeto atual; adicione `-g` para uma instalação global):

```bash
npx skills add rocker-code/my-ai-skills --skill update-ai-workflow -a opencode -y
```

Consulte a [skill de atualização](https://github.com/rocker-code/my-ai-skills/blob/main/skills/update-ai-workflow/SKILL.md). Ela verifica também protocolos, modelos, scripts e instruções; apenas rodar `npx skills update` não cobre todas essas partes nem garante instalar skills novas. No Web, sem acesso ao computador, ela informa o que falta executar no CLI. O [bloco de instruções para o agente Web](Guia-do-fluxo#instruções-para-copiar) inclui esse encaminhamento; o exemplo de `AGENTS.md` da etapa 6 não o inclui.

Para atualização manual:

Atualize o clone da fonte complementar:

```bash
git -C "$MY_AI_SKILLS_SOURCE" pull --ff-only
```

Depois repita a etapa 2 para o agente/escopo escolhido e a etapa 5 para os arquivos copiados. Revise as diferenças antes do commit: a cópia sobrescreve os arquivos gerenciados, portanto mantenha acréscimos específicos do projeto em arquivos separados. Revise mudanças de protocolo junto às referências embarcadas. Em um novo terminal, defina `MY_AI_SKILLS_SOURCE` novamente com o caminho do clone existente.
