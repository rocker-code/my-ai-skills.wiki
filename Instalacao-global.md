## Instalação global (OpenCode)

Em Linux/macOS, instale para seu usuário sem clonar a fonte, copiar complementos
nem alterar cada repositório. É necessário ter Git, Python 3.10+ POSIX,
`curl`, `gh`, `jq` e OpenCode V2 no `PATH`. OpenSpec é obrigatório para **usar**
o fluxo, mas não precisa ser pré-instalado: o instalador preserva o CLI
existente ou prepara a distribuição standalone oficial no escopo do usuário.

### Instalar ou atualizar para a revisão mais recente

> Os lançadores abaixo entrarão na `main` após o merge da
> [PR #56](https://github.com/rocker-code/my-ai-skills/pull/56). Até lá, use a
> alternativa verificada desta página.

Instale diretamente do GitHub:

```bash
curl -fsSL https://raw.githubusercontent.com/rocker-code/my-ai-skills/main/scripts/install.sh | sh
```

Para atualizar sob pedido explícito:

```bash
curl -fsSL https://raw.githubusercontent.com/rocker-code/my-ai-skills/main/scripts/update.sh | sh
```

**Ambos instalam a revisão mais recente da `main` quando executados**, sem
atualizações agendadas. `update.sh` explicita a intenção de atualizar; resolve
a revisão de `main` e chama o mesmo instalador. `install.sh` baixa um
**instalador de entrada** fixado no commit
`57733e891659174b79c772fb4f16d8b47fe6c93c`, confere seu SHA-256 literal
`07caf29cb6a331fbb00310a3e3df836834b8f55aa89059f28032f6f8a8215fa1`
e o usa para instalar a revisão selecionada. Os lançadores baixados de `main`
**não são verificados por esse digest**: revise o código antes de executar.
Se o `curl` inicial falhar, ele avisa, mas o pipeline pode retornar sucesso sem
ter instalado nada. O instalador não altera projetos automaticamente.

### Alternativa: entrada verificada e revisão escolhida

Se não quiser executar um lançador mutável de `main`, use o comando abaixo.
Ele verifica a entrada **antes** de executá-la e instala a revisão indicada.
Confira a origem: o SHA completo da entrada aprovada é
`57733e891659174b79c772fb4f16d8b47fe6c93c` e seu SHA-256 **literal,
publicado aqui independentemente do download** é
`07caf29cb6a331fbb00310a3e3df836834b8f55aa89059f28032f6f8a8215fa1`.
Não obtenha o hash novamente do arquivo que acabou de baixar.

```bash
( tmp=$(mktemp) && trap 'rm -f "$tmp"' EXIT &&
  curl -fsSL 'https://raw.githubusercontent.com/rocker-code/my-ai-skills/57733e891659174b79c772fb4f16d8b47fe6c93c/scripts/install-global' -o "$tmp" &&
  python3 -c 'import hashlib,sys;sys.exit(0 if hashlib.sha256(open(sys.argv[1],"rb").read()).hexdigest()==sys.argv[2] else 1)' "$tmp" '07caf29cb6a331fbb00310a3e3df836834b8f55aa89059f28032f6f8a8215fa1' &&
  python3 "$tmp" --revision 57733e891659174b79c772fb4f16d8b47fe6c93c --agent opencode )
```

O CLI OpenSpec existente é preservado; se ausente, o instalador
usa a distribuição standalone oficial no escopo do usuário, verifica a versão
e solicita inclusão de seu diretório no `PATH` quando necessário. Não instala
Node, stacks Magento/Mobile, não autentica `gh` nem altera o shell.
Para operações GitHub, autentique-se com `gh auth login` por conta própria.
Somente `--agent opencode` tem integração verificada; Codex e Claude Code
não são suportados por este comando. ChatGPT Web não recebe instalação local.

O pacote versionado fica em `${XDG_DATA_HOME:-$HOME/.local/share}/my-ai-skills/`,
com `active/manifest.json` registrando origem, revisão, agentes, arquivos,
permissões e hashes. As skills são descobertas por
`${XDG_CONFIG_HOME:-$HOME/.config}/opencode/skills/` e somente um bloco
identificado é acrescentado ao `AGENTS.md` global. Repetir o comando é
idempotente; conflitos ou falhas não substituem arquivos personalizados nem
o ponteiro para a instalação anterior. Versões antigas permanecem disponíveis.
Arquivos `.ai-workflow/` e skills locais já existentes são preservados; no
OpenCode, a skill local homônima tem precedência sobre a global.

Para escolher manualmente outra revisão com o comando verificado, aprove um
SHA Git completo da fonte, revise a entrada e o digest literal acima, e
substitua **somente** o SHA de `--revision` pela revisão aprovada (a entrada
fica fixada no commit da URL). Não execute
`active/scripts/install-global` nem `npx skills update`: o ativo local não é
raiz de confiança, e o gerenciador de skills não atualiza o pacote inteiro.
A saída informa `state=installed|updated|already current|partial|blocked`,
`previous`, `target`, `active`, agente e pendências. `partial` indica pacote
global coerente com migração local pendente; `blocked` não declara sucesso.
Confira o `active` real após falha. O comando não troca binários de agentes,
credenciais, regras locais nem dependências da aplicação.

Skill global legada de `skills.sh` com o mesmo nome bloqueia a ativação: o
instalador confere `~/.agents/.skill-lock.json` (ou
`$XDG_STATE_HOME/skills/.skill-lock.json`), origem, `ref` completo, baseline
Git, bytes/modos e destino do link. Entradas editadas, de outra origem ou sem
baseline ficam intactas. Somente após inventário e autorização **separada**
por nome use `--migrate-global-skill <nome>`; o original fica em
`migration-backups/`, sem remover a instalação universal de outros agentes.
Skills sem colisão permanecem intactas. Backups em symlink ou migração entre
filesystems são recusados antes de mover qualquer cópia; mantenha os originais
e escolha uma localização segura no mesmo filesystem para nova tentativa.

Para diagnosticar sombras **somente** no projeto identificado, acrescente
`--project /caminho/absoluto/projeto`: é leitura local, mesmo se a cópia for
idêntica ao baseline. Uma autorização distinta de projeto e caminhos pode
usar `--project /caminho/absoluto/projeto --baseline-revision <SHA-antigo>
--reconcile-path .opencode/skills/<nome>` (repita a opção por caminho enumerado).
Só cópias byte-idênticas da revisão verificada são movidas para backup, nunca
regras locais. Cópias `.ai-workflow/` sem baseline, clones legados e projetos
fechados não são migrados automaticamente; nenhum outro repositório é varrido.
Faça nova sessão OpenCode para recarregar a descoberta.

Os lançadores `install.sh` e `update.sh` conferem automaticamente após a
execução o manifesto, um auxiliar executável, a skill `apply-issue` e a versão
do OpenSpec; uma falha retorna erro. Se usar o comando manual acima, ou para
diagnosticar uma instalação, verifique (sem entrar neste repositório):

```bash
test -f "${XDG_DATA_HOME:-$HOME/.local/share}/my-ai-skills/active/manifest.json"
test -x "${XDG_DATA_HOME:-$HOME/.local/share}/my-ai-skills/active/scripts/worktree-reservation"
test -f "${XDG_CONFIG_HOME:-$HOME/.config}/opencode/skills/apply-issue/SKILL.md"
openspec --version
```

No **primeiro uso de OpenSpec por projeto**, o agente inspeciona contexto,
perfil, resíduos e arquivos oficiais. Só com sua autorização inicializa
`openspec init --tools opencode` no root pretendido; em projetos existentes,
reutiliza a integração completa ou propõe atualização após
`openspec update --dry-run --json` e inspeção das outras ferramentas. Não há
`init/update` nem escrita no projeto durante a instalação global. Abra uma
nova sessão OpenCode após a preparação e confirme `/opsx-explore`,
`/opsx-propose`, `/opsx-apply`, `/opsx-archive` e respectivas skills antes
de começar a implementação. Regras e configurações locais prevalecem;
reservas/evidências continuam no Git common dir do checkout invocado.

Para reproduzir o smoke real sem usar seu HOME, rode
`python3 tests/smoke_global_opencode.py` neste checkout com OpenCode V2 e
OpenSpec no PATH. O script cria HOME/XDG descartáveis em `/tmp/opencode`,
instala o snapshot imutável, prepara dois projetos e uma worktree e confere,
em sessões novas, descoberta e expansão dos quatro `/opsx-*` e carregamento
das skills. Os registros ficam no diretório de evidências impresso. A
listagem da API V2 é assíncrona e depende da localização: a primeira resposta
vazia não prova ausência. O smoke não usa credenciais/modelo e não comprova
uma resposta de IA aos comandos.

Não há atualizações em segundo plano. Os lançadores consultam a `main` ao
serem chamados; repetir **o comando manual verificado** acima aplica apenas a
revisão escolhida. Não substitua os literais da URL ou do digest por `main` ou
por um hash calculado do próprio download.
