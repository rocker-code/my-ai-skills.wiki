## Global installation (OpenCode)

On Linux/macOS, install for your user without cloning the source, copying
supporting files or changing each repository. You need Git, POSIX Python
3.10+, `curl`, `gh`, `jq`, and OpenCode V2 on `PATH`. OpenSpec is required
**to use** the workflow but need not be preinstalled: the installer keeps an
existing CLI or prepares the official standalone user-level distribution.

### Install or update to the latest revision

> The launchers below will be available on `main` after
> [PR #56](https://github.com/rocker-code/my-ai-skills/pull/56) is merged.
> Until then, use the verified alternative on this page.

Install directly from GitHub:

```bash
curl -fsSL https://raw.githubusercontent.com/rocker-code/my-ai-skills/main/scripts/install.sh | sh
```

To update on explicit request:

```bash
curl -fsSL https://raw.githubusercontent.com/rocker-code/my-ai-skills/main/scripts/update.sh | sh
```

**Both install the latest `main` revision when run**, with no scheduled
updates. `update.sh` makes the intent explicit: it resolves the `main` revision
and calls the same installer. `install.sh` downloads a pinned **installer
entrypoint** from commit `57733e891659174b79c772fb4f16d8b47fe6c93c`,
checks its literal SHA-256
`07caf29cb6a331fbb00310a3e3df836834b8f55aa89059f28032f6f8a8215fa1`,
then uses it to install the selected revision. The launchers fetched from
`main` **are not verified by this digest**: review their code before running
them. If the initial `curl` fails, it reports an error, but the pipeline may
still report success without installing anything. Installation does not change
projects automatically.

### Alternative: verified entrypoint and selected revision

To avoid executing a mutable launcher from `main`, use the command below.
It verifies the entrypoint **before** running it and installs the selected
revision. Check its provenance: the full approved entrypoint revision is
`57733e891659174b79c772fb4f16d8b47fe6c93c` and its **literal SHA-256,
published here independently of the download**, is
`07caf29cb6a331fbb00310a3e3df836834b8f55aa89059f28032f6f8a8215fa1`.
Do not fetch a checksum from the same downloaded artifact.

```bash
( tmp=$(mktemp) && trap 'rm -f "$tmp"' EXIT &&
  curl -fsSL 'https://raw.githubusercontent.com/rocker-code/my-ai-skills/57733e891659174b79c772fb4f16d8b47fe6c93c/scripts/install-global' -o "$tmp" &&
  python3 -c 'import hashlib,sys;sys.exit(0 if hashlib.sha256(open(sys.argv[1],"rb").read()).hexdigest()==sys.argv[2] else 1)' "$tmp" '07caf29cb6a331fbb00310a3e3df836834b8f55aa89059f28032f6f8a8215fa1' &&
  python3 "$tmp" --revision 57733e891659174b79c772fb4f16d8b47fe6c93c --agent opencode )
```

An existing OpenSpec CLI is preserved; when missing,
the installer uses the official standalone user-level distribution, verifies
its version and asks you to add its directory to `PATH` if needed. It does
not install Node, Magento/Mobile stacks, authenticate `gh`, or edit your shell.
For GitHub operations, run `gh auth login` yourself. Only `--agent opencode`
has a verified integration; Codex and Claude Code are not supported by this
command. ChatGPT Web does not receive a local installation.

The versioned package lives under
`${XDG_DATA_HOME:-$HOME/.local/share}/my-ai-skills/`; `active/manifest.json`
records origin, revision, agents, files, modes and hashes. OpenCode discovers
skills under `${XDG_CONFIG_HOME:-$HOME/.config}/opencode/skills/`; the installer
adds only an identified block to the global `AGENTS.md`. Repeated installs are
idempotent; conflicts/failures do not overwrite custom files or the previous
active pointer. Old versions are retained. Existing `.ai-workflow/` copies and
local skills are not touched; OpenCode prefers a project-local skill with the
same ID to the global one.

To choose another revision with the verified command, approve a full Git
source SHA, review the entrypoint and literal digest above, and replace
**only** the `--revision` SHA with the approved revision (the entrypoint
remains pinned to the URL's commit). Do not
run `active/scripts/install-global` or `npx skills update`: local active
content is not a trust root and the skills manager cannot update the entire
bundle. Output includes `state=installed|updated|already current|partial|blocked`,
`previous`, `target`, `active`, agent and pending items. `partial` means a
coherent global package with pending local migration; `blocked` is not success.
Check the actual `active` after failure. The command does not change agent
binaries, credentials, local rules or application dependencies.

A legacy `skills.sh` global skill occupying the same name blocks activation:
the installer checks `~/.agents/.skill-lock.json` (or
`$XDG_STATE_HOME/skills/.skill-lock.json`), origin, full `ref`, Git baseline,
bytes/modes and link destination. Modified, foreign or unproven entries stay
untouched. Only after inventory and **separate** per-name authorization pass
`--migrate-global-skill <name>`; the original remains under
`migration-backups/`, without removing other agents' universal installation.
Non-colliding legacy skills stay untouched. Symlinked backup directories or
cross-filesystem migrations are refused before moving any copies; retain the
originals and choose a safe same-filesystem location before retrying.

To diagnose shadows in **only** the identified project, add
`--project /absolute/project/path`: this reads local files only, even if a
copy matches the baseline. A separate authorization for that project and
enumerated paths can pass `--project /absolute/project/path
--baseline-revision <old-SHA> --reconcile-path .opencode/skills/<name>`
(repeat the option per listed path). Only byte-identical copies from the
verified revision are moved to backup; local rules are never changed.
Unproven `.ai-workflow/` copies, legacy clones and closed projects are not
automatically migrated; no other repository is scanned. Restart OpenCode to
reload discovery.

The `install.sh` and `update.sh` launchers automatically check the manifest,
an executable helper, the `apply-issue` skill, and the OpenSpec version at the
end; failures return an error. If you use the manual command above, or need
to diagnose an installation, verify (from any repository):

```bash
test -f "${XDG_DATA_HOME:-$HOME/.local/share}/my-ai-skills/active/manifest.json"
test -x "${XDG_DATA_HOME:-$HOME/.local/share}/my-ai-skills/active/scripts/worktree-reservation"
test -f "${XDG_CONFIG_HOME:-$HOME/.config}/opencode/skills/apply-issue/SKILL.md"
openspec --version
```

On a project's **first OpenSpec use**, the agent inspects context, profile,
leftovers and official integration files. Only with your authorization does
it run `openspec init --tools opencode` at the intended root; for existing
projects it reuses a complete integration or proposes an update after
`openspec update --dry-run --json` and inspection of other configured tools.
The global install never runs `init/update` or writes inside a project. Open
a new OpenCode session after setup and check `/opsx-explore`, `/opsx-propose`,
`/opsx-apply`, `/opsx-archive` and their official skills before implementing.
Local restrictions/configuration prevail; reservations and evidence remain
in the invoked checkout's Git common directory.

To reproduce the real smoke without using your HOME, run
`python3 tests/smoke_global_opencode.py` in this checkout with OpenCode V2
and OpenSpec on PATH. It creates disposable HOME/XDG directories under
`/tmp/opencode`, installs the immutable snapshot, prepares two projects and
a worktree, then checks discovery, expansion of all four `/opsx-*` commands,
and skill activation in fresh sessions. The printed evidence directory keeps
the records. V2 API discovery is asynchronous and location-scoped: an initial
empty list is not proof of absence. No model credentials are used, so the
smoke does not establish an AI response to the commands.

There are no background updates. The launchers consult `main` when run;
re-running **the verified manual command** above installs only its selected
revision. Do not replace the URL or digest literals with `main` or a digest
calculated from the downloaded file itself.
