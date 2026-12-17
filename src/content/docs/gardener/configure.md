---
title: Configuring a repository
description: The repository's .github/codeflower-gardener.yml - scheduled tasks, issue runs, follow-ups, who may start them and the limits.
sidebar:
  order: 3
---

Each repository has its own config, `.github/codeflower-gardener.yml`, which `init` proposes in a pull request. The
gardener reads it, and the prompts it names, from the default branch, never from a pull request.
`codeflower-gardener validate` checks it and shows what each run would use;
[`codeflower-gardener.schema.json`](https://github.com/lutrarutra/codeflower-gardener/blob/main/codeflower-gardener.schema.json)
gives editors completion.

```yaml
version: 1

defaults:                   # every section below can override any of these
  agent: claude             # claude, codex, dsh, opencode, antigravity, copilot or pi
  model: opus
  effort: high
  max_rounds: 3             # turns per run at most: the first, plus being sent back to unfinished work
  timeout: 60m
  setup: npm ci             # a hint; the agent installs the toolchain itself
  isolate_network: true     # off unless set: limit the sandbox's network (Linux only)
  network: [registry.example.org]   # with isolate_network: hosts beyond the package sources

access:                     # who may start issue runs and follow-ups
  permission: write         # triage, write, maintain or admin
  users: [alice, bob]       # optional: only these people

limits:
  runs_per_day: 20
  runs_per_thread: 10
  concurrent: 1             # this repository's runs at once on the gardener's machine

tasks:
  dependencies:
    schedule: weekly        # daily, weekly, monthly, or cron in UTC ("0 4 * * 1")
    prompt: .github/gardener/dependencies.md
  security:
    schedule: monthly
    prompt: .github/gardener/security.md
    output: issue           # the report as an issue; a pull request only with changes
    agent: codex

issues:
  enabled: true             # off unless true
  label: gardener
  prompt: .github/gardener/issue.md   # your conventions for fixes and features
  effort: max
  access: {permission: maintain}

replies:
  enabled: true
  effort: medium            # agent and model always come from the chat
  max_rounds: 2
```

The repository's [`examples/`](https://github.com/lutrarutra/codeflower-gardener/tree/main/examples) has two
complete setups: a dependency upgrade, and a security review with issue runs.

## Run settings

`defaults` sets how runs work; each task, `issues` and `replies` can override any of it.

| Setting | Default | Meaning |
| --- | --- | --- |
| `agent` | `claude` | `claude`, `codex`, `dsh` (DeepSeek Harness), `opencode`, `antigravity`, `copilot` or `pi` |
| `model` | the agent's | as the agent names it, for example `opus`; for OpenCode, `provider/model`; for Copilot, a GitHub model's name or `provider/model`; for Pi, `provider/model` (`openrouter/<model>`, `codeflower/<model>`) |
| `effort` | the agent's | a reasoning effort the agent offers (`low`, `medium`, `high`, `max`) |
| `max_rounds` | `3` | turns per run at most: the first, plus each time the agent is sent back to unfinished work |
| `timeout` | `60m` | how long a run may take, for example `90m` or `1h30m` |
| `options` | | other agent settings, by id |
| `setup` | | a hint: the command that installs the repository's dependencies |
| `isolate_network` | `false` | limit the sandbox's network to the agent's provider and the package sources (Linux only); see [Network isolation](/guides/network-isolation/) |
| `network` | | with `isolate_network`: hosts the sandbox may reach beyond the package sources |

Which provider a key is for, and an endpoint of your own, are set on the gardener's machine in
[`serve.yml`](/gardener/set-up/#serveyml), never here.

## Scheduled tasks

Each entry under `tasks` is a task, named in lower case (`doctor` is taken). It has a `schedule`, a `prompt` file
in the repository, and optionally:

- `output`: `pull-request` (the default) or `issue`, for a report. An issue task opens a pull request only when it
  changed files.
- `title`: the pull request's or issue's title.
- `check`: a command that decides whether to run (below).

A task runs at the minute its schedule names. `daily`, `weekly` and `monthly` each get a fixed slot of their own,
so that not every repository runs at once; `validate --repo OWNER/NAME` and `doctor` show it. A cron expression
is in UTC. Each run is a new chat.

### A check before the agent

A `check` runs before the agent, in the sandbox image, on a read-only copy of the repository and without any
secrets. If it prints nothing, the run is skipped and costs no tokens. Otherwise its last line is the run's
target, which `{{target}}` stands for in the prompt and the title. When a pull request already proposes that
target, or people closed one for it without merging, the run is skipped.

Without a check, a task waits while its pull request is open: merge it, close it, or comment on it. Label a
task's pull request `gardener:needs-decision` to keep later runs from replacing it.

## Issues and follow-ups

Issue runs are off unless `issues.enabled` is `true`. Label an issue with `issues.label` (`gardener`), or mention
`@codeflower-gardener` on it (`trigger` sets another mention), and the agent works on it in a chat of its own, with `issues.prompt` for your
conventions.

A mention on the issue or its pull request, or a review requesting changes, continues that chat; turn this off
with `replies.enabled: false`. The agent gets the comments and reviews written since its last run, and the commits
people pushed to its branch. Mentions that come while it works are answered together by one run once it finishes.
A follow-up always keeps the chat's agent and model. If the chat is gone from the machine, the gardener starts a
new one that reads the pull request's discussion.

The gardener reacts with 👀, answers *Working on it*, and edits that comment to the result when it is done. If
someone pushes to the branch while the agent works, the gardener does not push over them: mention it again. If
you have the chat open in VS Code or the app's window, the gardener says so and waits: close it there and mention
it again.

## Who may start runs

`access` says who may start issue runs and follow-ups. `issues.access` and `replies.access` set their own rules for
those runs; what they leave out comes from `access`.

- `permission`: the role needed on the repository, `triage`, `write` (the default), `maintain` or `admin`.
- `users`: optionally, only these logins, who also need the role.

What counts is the person who adds the label or writes the mention, not the issue's author. Collaborators without
the role are told why nothing happens; bots and people without access are ignored. On a public repository anyone
can open an issue, so the label or the mention is the approval: read the issue first.

## Limits

| Limit | Counts | `0` means |
| --- | --- | --- |
| `runs_per_day` | issue and follow-up runs in the whole repository in 24 hours | no limit |
| `runs_per_thread` | runs on one issue or pull request | no limit |
| `concurrent` | this repository's runs at once on the gardener's machine | as many as `serve.yml`'s `parallel` allows |
