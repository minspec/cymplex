# Contributing to Cymplex

Cymplex is in the design stage. A checkout is enough to work on the current Markdown files.
There is no application bootstrap, package install, or runtime test suite yet.

## Pick a small change

1. Start with one user-visible outcome. Use the [topic index](README.md#read-by-task) to find its owner.
2. Check what exists on your branch. Keep open questions separate from decisions and working behavior.
3. Make the smallest change that demonstrates the outcome. Update the relevant note or example where needed.

For a first task, trace a lost notification through the [shared task list](docs/direction/first-application.md).
Can a second client identify the operation and its result without the first client? Compare the answer with
[the recovery scenarios](docs/direction/verification.md). Document a gap only if you find one.

## Work with an agent

Open the repository root in a client you trust. The same [project guide](AGENTS.md) and
[task procedures](.agents/skills/) work with or without an agent. Each procedure is a standalone Markdown file.

| Client | Project instructions | Check discovery |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `AGENTS.md` | Find `cymplex-design` in `/skills` or type `$cymplex-design` |
| [Grok Build](https://github.com/xai-org/grok-build/blob/main/crates/codegen/xai-grok-pager/docs/user-guide/08-skills.md) | `AGENTS.md` in a trusted project | Check the source paths with `grok inspect` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `CLAUDE.md` imports `AGENTS.md` | Check `/memory` and look for `/cymplex-design` in the command menu |
| [Antigravity CLI](https://antigravity.google/docs/customization-discovery/?tab=cli) (`agy`) | `AGENTS.md` | Look for `/cymplex-design`. Use `/skills reload` after changes |

Try a read-only task with the design procedure. Ask which identifier lets a caller look up the outcome
after a task changes again, and which note supports the answer. Expect an operation ID and a reference
to [operations and outcomes](docs/direction/operations.md).

If a procedure is missing, check for local overrides or a same-named personal skill. Some checkouts
materialize symlinks as text files. Every client can follow the plain file links in [AGENTS.md](AGENTS.md).

Keep your editor, model selection, providers, permissions, and personal automation local.
Use personal settings or Git's `.git/info/exclude` for untracked checkout-specific files.
No particular shell, service, agent, or account is required.

## Verify the change

- **Documentation.** Follow changed links from the file that contains them. Confirm that examples distinguish
  proposed behavior from what a checkout can run. Check whitespace with `git diff --check` and
  `git diff --cached --check` or the equivalent in your client.
- **Contributor guidance.** Edit procedures in `.agents/skills/<name>/SKILL.md`. Keep the directory and
  frontmatter name identical and give each description a distinct trigger. Add its row to `AGENTS.md` and
  a relative directory link at `.claude/skills/<name>` targeting `../../.agents/skills/<name>`.
  Check the link in the Git tree and try the read-only task above in an available client.
- **Executable behavior.** Use the checks supplied by the change or the current checkout. Show a failing
  case before the fix and a passing result afterward. Keep a control case that should continue to work.

## Submit a pull request

Work on a topic branch and target `main` through a pull request. Check the intended Git identity
and review the staged diff for unrelated files, personal settings, or private logs.

Explain the outcome and include exact verification evidence and any gaps. Resolve review conversations
after addressing them. Maintainers decide when to merge.
