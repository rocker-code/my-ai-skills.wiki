# Global installation

[Português (Brasil)](Instalacao-global) · English

Install or update the skills for the complete development workflow:

```bash
npx skills add rocker-code/my-ai-skills -g -a opencode -a codex -s '*'
```

## CLI agents

Install or update the skills globally with [skills.sh](https://skills.sh). You need Node.js 22.20 or later and npm.

| Agent | Install flag | Start |
|---|---|---|
| OpenCode | `-a opencode` | `opencode` |
| Codex CLI | `-a codex` | `codex` |
| Claude Code | `-a claude-code` | `claude` |
| Google Gemini CLI | `-a gemini-cli` | `gemini` |

To install for Claude Code and Gemini CLI:

```bash
npx skills add rocker-code/my-ai-skills -g -a claude-code -a gemini-cli -s '*'
```

Keep only the flags for the agents you use. Claude Code and Gemini CLI can load the skills. The complete `develop` workflow with separate native planning and delivery sessions is documented for OpenCode and Codex. [Native execution details](https://github.com/rocker-code/my-ai-skills/blob/main/skills/develop/references/AI_WORKFLOW.md#native-execution-boundaries)

Gemini CLI still accepts API key authentication. Google retired sign-in for individual accounts, including Google AI Pro and Ultra, and directs those users to Antigravity CLI. [Google’s notice](https://developers.google.com/gemini-code-assist/docs/deprecations/code-assist-individuals) · [Agent Skills in Gemini CLI](https://geminicli.com/docs/cli/skills/)

## OpenSpec and GitHub

For the complete workflow, install Git, GitHub CLI (`gh`), Python 3.10+, and OpenSpec 2.x. Authenticate your coding agent and run `gh auth login`.

At first use, the agent checks the OpenSpec integration and asks for authorization if it needs to initialize or update the project. OpenSpec supplies its official skills through the project profile.

[Set up ChatGPT or Claude on the Web](https://github.com/rocker-code/my-ai-skills/blob/2b77d984f9da55a1c27a9ad181cab6fdd2bbc776/docs/setup.en.md#web-agents) · [Workflow guide](Workflow-guide)
