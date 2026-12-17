---
title: Authentication
description: How the agents get their credentials (a subscription sign-in, Claude's setup token, Copilot's GitHub token, or an API key for every project or one) and which keeps them safest.
---

Each agent needs a credential for its maker's service. code flower takes these kinds, and where each one ends up
decides whether the agent itself can read it:

| Credential | Where it is kept | Can the agent read it? |
| --- | --- | --- |
| [A subscription sign-in](#a-subscription-sign-in): Claude, ChatGPT, a Google account, GitHub | the agent's files in the project | yes, with its refresh token |
| [Claude's setup token](#claudes-setup-token) (`claude setup-token`) | Claude Code's settings in the project | yes: one long-lived token |
| [Copilot's GitHub token](#copilots-github-token) | Copilot's environment in the sandbox | yes: one token |
| [An API key](#api-keys), for [every project](#for-every-project-configyaml) or [one](#for-one-project-its-settings) | with the app, outside the sandbox | no: the agent gets a placeholder |

:::caution[An API key is the safest credential]
Text the agent reads (a data file, a paper, a web page, an issue) can carry instructions meant to take it over:
[prompt injection](/security/security-model/#prompt-injection-and-credentials). An agent that is taken over can
read every file in its sandbox and send what it finds to any host its network reaches.

A sign-in and a setup token are files in the project, so such an agent can copy them, and with them use your
subscription elsewhere until you revoke them. An API key never enters the sandbox: the app adds it to each of the
agent's requests from outside, and the agent only has a placeholder that works for that sandbox while it runs. Taken
over, the agent can still spend on the key while the sandbox runs, but it cannot take the key with it.

So for data, code or web pages that others wrote, use an API key, with a spending limit at the provider.
:::

## A subscription sign-in

Claude Code (a Claude subscription), Codex (ChatGPT), OpenCode (ChatGPT, and others), Antigravity (a personal
Google account), Copilot (a GitHub account with a Copilot plan) and Pi (ChatGPT, Copilot, Google, xAI and others, but
not Claude) sign in with your subscription. DeepSeek Harness has no sign-in: it takes a key. You sign in from
the sandbox's *Manage* page or VS Code's *Agents* node; [Signing in agents](/guides/sign-in/) shows how for each
agent.

- The sign-in runs inside the sandbox and is kept in the project, in the agent's own files (`harness/`, and
  Antigravity's `home/.gemini/`), so every later sandbox of the project is signed in, batch tasks included.
- The agent can read those files, refresh token included: someone who has them can use your subscription until you
  sign out at the service.
- To sign a project out, delete the agent's folder in the project while none of its sandboxes runs (see
  [Where logins are kept](/guides/sign-in/#where-logins-are-kept)).

## Claude's setup token

`claude setup-token` makes a long-lived token for your Claude subscription, without the refresh token a sign-in
keeps. Run it where Claude Code is installed, sign in in the browser it opens, and give the token it prints (it
starts with `sk-ant-oat`) to code flower as Claude Code's key, in config.yaml or a project's settings:

```yaml
agents:
  claude:
    api_key_env: CLAUDE_CODE_OAUTH_TOKEN   # the variable you put the token in
```

Unlike an API key, the app writes it into Claude Code's settings in the project: Anthropic does not allow others to
route requests made with subscription credentials, so it cannot stay outside. The agent can read it. It is still a
better choice than a sign-in for runs nobody watches, such as [batch tasks](/guides/sandbox-run-task/#task), since it
is one token that you can revoke at Anthropic, and a sign-in in the project takes its place (delete the sign-in to
use the token).

## Copilot's GitHub token

Instead of signing in, Copilot can use a fine-grained GitHub token with the *Copilot Requests* permission (make one
at [github.com/settings/personal-access-tokens/new](https://github.com/settings/personal-access-tokens/new)); classic
tokens (`ghp_`) are refused. Give it as Copilot's key, with no `provider` or `base_url`:

```yaml
agents:
  copilot:
    api_key_env: COPILOT_GITHUB_TOKEN     # the variable you put the token in
```

It goes into the sandbox, where the agent can read it: Copilot trades the token for tokens of its own, so the app
cannot keep it outside. The sandbox's startup says so ("a GitHub token … in the sandbox where the agent can read
it"). A GitHub sign-in already in the project takes its place (delete `harness/copilot/config.json` to use the token).

## API keys

An API key from the provider (Anthropic, OpenAI, DeepSeek, Google AI Studio, OpenRouter, …) is billed per use.
Give it a spending limit at the provider.

The app keeps the key. When a sandbox starts, it gives the agent a placeholder shaped like a key, which works only
for that sandbox while it runs, and points the agent at a proxy in the app, which puts the real key in place of the
placeholder on each request. The sandbox's startup says where each key came from:

```
  api key  from the config, kept outside the sandbox, for Codex
  api key  from the project's settings, kept outside the sandbox, for Antigravity
```

The key can come from three places, in config.yaml or in a project's settings alike:

```yaml
agents:
  claude:
    api_key_env: ANTHROPIC_API_KEY        # an environment variable on this computer, read when the sandbox starts
  codex:
    api_key_file: ~/.secrets/openai-key   # a file on this computer (chmod 600)
  dsh:
    api_key: sk-…                          # or the key itself: then the file must not be readable by other users
```

What stays in the sandbox all the same:

- A key with `key_proxy: false`, which you set to put the key into the sandbox.
- [Copilot's GitHub token](#copilots-github-token).
- An OpenCode key for a provider the proxy does not know: it knows `openrouter`, `anthropic`, `openai`, `deepseek`,
  `opencode` (OpenCode Zen) and an endpoint of your own (`base_url`).
- A key for one of Pi's other providers: the proxy knows `anthropic`, `openai`, `openrouter`, `deepseek`, `google`
  and an endpoint of your own. Add another provider's key with Pi's `/login`, which keeps it in the project.
- Keys typed into a sign-in dialog or the *Manage* page, rather than given here: they are kept in the project.
- A sign-in already in the project takes the place of the key; delete it to use the key.

A provider that refuses a key may quote a few of its characters in the error the agent sees (OpenAI, DeepSeek).

### For every project: config.yaml

Keys in [config.yaml](/reference/config/), under `agents:`, are for every sandbox you start on this computer:

```yaml
agents:
  claude:
    api_key_env: ANTHROPIC_API_KEY
  opencode:
    provider: openrouter                   # which of OpenCode's providers the key is for
    api_key_env: OPENROUTER_API_KEY
  antigravity:
    api_key_env: GEMINI_API_KEY            # a Gemini API key from Google AI Studio
  copilot:
    provider: openrouter                   # openai, anthropic or openrouter: their models next to GitHub's
    api_key_env: OPENROUTER_API_KEY
  pi:
    provider: anthropic                    # anthropic, openai, openrouter, deepseek or google
    api_key_env: ANTHROPIC_API_KEY
```

Copilot's key with `provider` (`openai`, `anthropic` or `openrouter`) is for that provider, whose models Copilot then
offers next to GitHub's, and it stays outside the sandbox; no Copilot plan is needed for them. Another provider needs
`base_url`. `models` lists the provider's models to offer, else all it serves; without a GitHub sign-in or token, new
chats start on the first, so list the one you want first (`models: [openrouter/free]`) rather than leave it to the
provider's list, whose first may be an expensive model. DeepSeek Harness, OpenCode, Copilot and Pi can also use an
OpenAI-compatible endpoint of your own, such as vLLM on your cluster, with `base_url` and, optionally, `models`; see [Signing in agents](/guides/sign-in/#endpoints-of-your-own).

### For one project: its settings

A project can have its own keys, for a grant's budget or a collaborator's key. They go in the project's settings,
`NAME.sandbox.yaml` next to the project folder (`~/codeflower/projects/study42.sandbox.yaml`), under `agents:`, in
the same form as config.yaml's:

```yaml
agents:
  antigravity:
    api_key_file: ~/.codeflower/keys/gemini-study42
  claude:
    api_key_env: ANTHROPIC_API_KEY_STUDY42
    model: opus                            # model, effort and options for codeflower task too
```

- An agent's entry takes the place of config.yaml's for that project. Its key comes with what the key is for: when
  the entry names any of `api_key`, `api_key_env`, `api_key_file`, `key_proxy`, `provider`, `base_url` or `models`,
  none of config.yaml's are used, so a project's key never goes to an endpoint config.yaml names. `model`, `effort`,
  `options` and `telemetry` each replace config.yaml's.
- Every way of starting the project uses them: `codeflower sandbox`, `run`, `task`, `tui` and the app's window.
- The file is not in the project folder, so the sandbox cannot see it, and the keys stay outside it as config.yaml's
  do. A relative `api_key_file` is next to the settings file.
- `codeflower sandbox` writes the file each time it starts the project, and keeps your `agents:` as you wrote them,
  comments included. Edit it while the project's sandboxes are stopped. A file without them shows an example at its
  end.
- A mistyped setting is an error when the sandbox starts, as in config.yaml.

## Which to choose

Safest first:

1. **An API key**, in config.yaml or the project's settings, with a spending limit at the provider; or a model on
   your own endpoint. It never enters the sandbox.
2. **Claude's setup token**, for a Claude subscription, or **a GitHub token** for Copilot. The agent can read it,
   but it is one token you can revoke, without a refresh token.
3. **A sign-in in the sandbox.** The agent can read it, refresh token included.

For your own data on your own machine, a sign-in is fine. For data, repositories or web pages that others wrote,
use an API key, and [isolate the network](/guides/network-isolation/) where you can: that leaves only the agent's
service, the package sources you allow and your allowlist as places to send things.
