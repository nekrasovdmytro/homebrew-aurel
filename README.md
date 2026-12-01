# aurel — Homebrew Tap for the Terminal AI Agent CLI

```sh
brew install nekrasovdmytro/aurel/aurel
```

**`aurel` is an open-source, zero-dependency terminal agent harness** for local sandboxed coding and secure connections to hosted or
private-VPN/VPS [Aurel](https://ai-agents-farm.de/cli) workspaces. Start it in any project folder and it reads, searches and edits
code inside an OS sandbox (`sandbox-exec` / `bwrap`) with any model (Anthropic, OpenRouter, OpenAI, Ollama, LM Studio, or workspace
credit). Pair it with an Aurel workspace to query private **RAG knowledge bases** (`aurel rag`), call **100+ connectors**, run
multi-trigger workflows, inspect logs/databases, and manage workspace setup as code — while every outbound send, post, payment or
delete stays a `✅` draft approved by a human.

- **Dev console & full guide:** [ai-agents-farm.de/cli](https://ai-agents-farm.de/cli)
- **Source, issues & test matrix:** [nekrasovdmytro/aurel-cli](https://github.com/nekrasovdmytro/aurel-cli) · [TEST-MATRIX.md](https://github.com/nekrasovdmytro/aurel-cli/blob/main/docs/TEST-MATRIX.md)
- **Runtime:** Python 3.9+ stdlib only (0 third-party packages), MIT license.

## Why use only the CLI

Some people never want to open a web panel. If that's you, aurel covers the daily work:

- **One place.** Your code and your workspace answer in the same prompt. `/agents`, `/workflows run 12`, `/logs` sit next to
  "fix the failing test".
- **Scriptable.** `aurel -p "…"` runs one task and prints the answer; `--json` gives JSON lines. Cron, CI and shell pipes
  just work.
- **Repeatable setup.** The whole workspace setup is one JSON file: export it, edit it (by hand or with Claude), see the plan,
  apply, undo.
- **Your model, your choice.** The workspace's AI credit, your own Anthropic / OpenRouter / OpenAI key, or a local model in
  Ollama or LM Studio, where nothing leaves the computer.
- **Nothing to run.** No daemon, no Node, no Docker. One Python package that `brew upgrade` keeps current.

The panel is still there for the moments that need a person: approving what agents want to send.

## 30-second start

```sh
brew install nekrasovdmytro/aurel/aurel
cd your-project
aurel                     # it tells you if it still needs a model
```

Then give it a model, one of:

```sh
aurel login https://YOUR-WORKSPACE.ai-agents-farm.de   # the workspace's AI credit + its tools
aurel keys set anthropic                               # or openrouter · openai (typed hidden, kept in the Keychain)
ollama pull qwen3:8b                                   # or a local model
```

`aurel doctor` checks the install, the model, the sandbox and the workspace, and says what to fix.

### Signing in to a workspace

`aurel login` works like `gh auth login`:

1. It prints a short code (like `KDRT-WMPX`) and opens your workspace panel.
2. You check the code matches and pick what this computer may do. «Use agents and tools» is the usual choice; «Also change
   setup» adds setup changes; «Read only» only looks.
3. You approve. The key goes straight to the waiting terminal, never through the browser. Each computer has its own key, and you
   can switch it off in the panel.

On a server with no browser: open the printed link on your phone and type the code, or run `aurel login URL --key` and paste
a key from the panel (API → Connect the aurel CLI → «Make a key to paste»).

## With a workspace or on its own

| | on its own | with an Aurel workspace |
|---|---|---|
| model | your key or a local model | also the workspace's AI credit, no key needed |
| work in your project | read, search, edit, shell in a sandbox | the same |
| tools | files, shell, public web pages | plus every connected service as `ws.<connection>.<tool>` (Gmail, CRM, calendar, shop …) |
| slash commands | `/model` `/config` `/status` `/context` `/cost` `/compact` `/resume` `/init` `/doctor` | plus `/ws` `/agents` `/ask` `/workflows` `/approvals` `/routines` `/connections` `/db` `/logs` `/credit` `/setup` |
| sends, posts, payments | not available | become drafts a person approves |

Workspace commands without a workspace print one line on how to connect one; everything else keeps working.

## Commands you'll use

| command | what it does |
|---|---|
| `aurel` · `aurel -c` | the agent in this folder · continue the last conversation |
| `aurel -p "TASK"` · `--json` | one task, answer on stdout · JSON lines for scripts |
| `aurel login URL` · `aurel use NAME` · `aurel logout` | connect a workspace · switch · forget it on this computer |
| `aurel ws` · `aurel agents` · `aurel ask AGENT "…"` | the workspace at a glance · the team · one message to one agent |
| `aurel rag "QUERY"` · `aurel rag status` | search private workspace RAG knowledge · inspect indexed collections |
| `aurel workflows` · `run ID name=value` · `watch RUN` | list, run with inputs, follow a run step by step |
| `aurel approvals` · `aurel logs` · `aurel credit` | drafts waiting for a person · problems and recent tasks · today's AI budget |
| `aurel setup export\|plan\|apply FILE` · `undo ID` | the whole workspace setup as one JSON file |
| `aurel models` · `aurel keys set PROVIDER` | every model you can use now · save your own key |
| `aurel doctor` · `aurel update [--apply]` · `aurel upgrade` | check everything (incl. `AUREL_CA_BUNDLE`) · check or run upgrade |

Inside the agent, `/help` lists every slash command. The full list is in the
[aurel-cli README](https://github.com/nekrasovdmytro/aurel-cli#every-command).

## Safety

- **Sends become approvals.** Whatever an agent wants to send, post, pay or delete in the workspace becomes a draft. A person
  approves it in Telegram or the panel. aurel can't approve drafts, not even with `--yes`.
- **You decide on your machine.** Reads inside the project run; file writes, shell commands and web pages ask first. Your rules
  live in `~/.aurel/permissions.json`.
- **Sandbox.** Shell commands run in the OS sandbox (`sandbox-exec` on macOS, `bwrap` on Linux): writes only in the project, no
  network, `~/.ssh`, `~/.aws` and the Keychain out of reach.
- **Keys stay secret.** In the macOS Keychain (elsewhere a file only you can read), never on a command line, masked in every
  output.

Found a security problem? See [SECURITY.md](https://github.com/nekrasovdmytro/aurel-cli/blob/main/SECURITY.md).

## Upgrade, remove

```sh
brew upgrade aurel
brew uninstall aurel && brew untap nekrasovdmytro/aurel
```

## About this tap

`Formula/aurel.rb` is generated by `scripts/brew-formula.sh` in the aurel-cli repository and attached to every release. Change
it there, not here. The `test` workflow installs from this tap on macOS and Linux every week and runs one task against a fake
model.
