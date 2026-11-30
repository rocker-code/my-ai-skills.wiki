# AI Engineering Workflow

[Português (Brasil)](Guia-do-fluxo) · English

![How it works: a Web agent conversation, GitHub issue, OpenSpec planning, implementation, verification, and merge.](https://raw.githubusercontent.com/rocker-code/my-ai-skills/2b77d984f9da55a1c27a9ad181cab6fdd2bbc776/docs/images/fluxo-my-ai-skills.en.svg)

## From idea to issue

Describe what you want to build or fix in ChatGPT, Claude, or another Web agent. The `create-issue` and `refine-issue` skills capture scope, acceptance criteria, and decisions in GitHub. You can use them from a CLI agent as well. [Set up a Web agent](https://github.com/rocker-code/my-ai-skills/blob/2b77d984f9da55a1c27a9ad181cab6fdd2bbc776/docs/setup.en.md#web-agents)

## From issue to PR

The [`develop`](https://github.com/rocker-code/my-ai-skills/blob/main/skills/develop/SKILL.md) skill coordinates two native sessions in the same worktree:

1. **Planning:** Explore → solution review → Propose. The second session receives the exact proposal revision.
2. **Implementation and delivery:** Apply → Verify → Archive. Tests and a final review verify the delivery. The PR records the test results and the verified commit.

The full workflow is documented for OpenCode and Codex. Claude Code and Google Gemini CLI can load the skills via skills.sh. [Installation and compatibility](Global-installation)

| To | Ask the agent |
|---|---|
| Implement an issue | `Handle this issue: <URL>` |
| Run a milestone one issue at a time | `Handle this milestone: <URL>` |
| Merge a PR manually | `Handle this issue: <URL>, no merge` |
| Resume after an interruption | `Continue where you left off` |

To resume, open a new session in the issue's worktree. The agent checks the recorded work before continuing. The default merge requires the relevant checks and reviews.

[Changelog](https://github.com/rocker-code/my-ai-skills/blob/main/CHANGELOG.md) · [Workflow details](https://github.com/rocker-code/my-ai-skills/blob/main/skills/develop/references/AI_WORKFLOW.md)
