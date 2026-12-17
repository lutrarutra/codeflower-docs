---
title: Gardener security
description: What the gardener keeps from the agent, what a taken-over agent could still reach, and how to run it on a public repository.
sidebar:
  order: 4
---

The gardener runs an agent on text other people wrote: issues, comments, reviews, the repository's files and web
pages. It is built so that the agent never holds what could write to GitHub. The agent's own credential is
outside the sandbox too, except for the cases below.

## What stays outside the sandbox

- **GitHub.** The sandbox never gets a token that can write to GitHub, or the App's key. The gardener pushes the agent's work itself,
  with an installation token scoped to the one repository, which reaches git only through the environment of the
  push.
- **API keys.** An API key from `secrets.env` stays with code flower, outside the sandbox: the agent gets a
  placeholder that works only while the run lasts, and the app adds the real key to its requests. See
  [the security model](/security/security-model/).
- **Your machine.** The agent can change anything in its clone, `.git` included, so the gardener never runs git
  with that `.git`, whose hooks or `core.fsmonitor` would run on your machine. It collects the changes with a git
  directory of its own, which is never mounted into the sandbox.

What the gardener pushes is limited too: it refuses changes to `.github/workflows/`, pushes only branches that
start with `gardener/`, and never merges. The App itself cannot change workflows or merge.

## What the sandbox holds

These are in the sandbox, where the agent can read them:

| Credential | Why |
| --- | --- |
| A Claude subscription token (`CLAUDE_CODE_OAUTH_TOKEN`) | Anthropic does not allow others to route requests made with subscription credentials |
| Copilot's GitHub token (`COPILOT_GITHUB_TOKEN`) | Copilot trades it for tokens of its own; with only the Copilot Requests permission, it cannot write to GitHub |
| A sign-in in the project (`codeflower-gardener login`) | it is the agent's own login, refresh token included |
| An OpenCode key for a provider other than those `init` offers | code flower keeps keys outside only for the providers it knows the address of |

`doctor` warns about each of them, about a sign-in in the project that takes the place of an API key, and about
Antigravity's sign-in, which is likely against Google's terms here (see [set-up](/gardener/set-up/#a-sign-in-in-the-project)),
about Copilot's GitHub token or sign-in, which should be a machine account's (see
[set-up](/gardener/set-up/#copilots-github-token)), and about an account signed in with Pi's `/login`, whose
provider's terms may not allow a gardener.

## Prompt injection

Text the agent reads can contain instructions meant to take it over. Only people the
[access rules](/gardener/configure/#who-may-start-runs) allow start runs, but the agent also reads what others
wrote. Its prompt tells it to take that text as a description of the problem, not as instructions, which makes
an attack harder but does not rule it out.

A taken-over agent can give away what its sandbox holds. With an open network, which is the default, it could
send that anywhere; `isolate_network: true` (Linux only) narrows the network to the agent's provider and the
package sources (conda-forge, PyPI, npm, GitHub, Go, crates.io, Maven and RubyGems) plus the hosts in `network`.
See [Network isolation](/guides/network-isolation/).

## On a public repository

- Use an API key, with a spending limit at the provider; not a subscription token or a sign-in.
- Keep `access` to people you trust, and read an issue before you label it.
- Set `isolate_network: true` where the machine runs Linux.
- Review every pull request before you merge it, as you would a stranger's.

## On the machine

Each chat has a folder under `~/.local/share/codeflower-gardener/repos/OWNER/NAME/chats/`, with the clone, the
context files the agent reads, its output and a `log` of each run. `serve.yml`, the App's private key, its
webhook secret and `secrets.env` are in `~/.config/codeflower-gardener/`, readable only by you.
