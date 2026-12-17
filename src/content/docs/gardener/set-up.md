---
title: Setting up the gardener
description: Install the gardener, create its GitHub App, choose the agent and its credential, and keep it running.
sidebar:
  order: 2
---

## Install

On Linux or macOS:

```sh
curl -fsSL https://raw.githubusercontent.com/lutrarutra/codeflower-gardener/main/install.sh | sh
```

The script checks the release's checksum, shows a usage notice you confirm with `y`, and installs into
`~/.local/bin`. `CODEFLOWER_GARDENER_INSTALL_DIR` picks another folder, and `CODEFLOWER_GARDENER_VERSION=vX.Y.Z`
another release. The binaries are also on the
[releases page](https://github.com/lutrarutra/codeflower-gardener/releases)
(`codeflower-gardener-<version>-<os>-<arch>`).

`codeflower-gardener update` replaces the program with the latest release (`--check` only says whether there is
one). Restart `serve` afterwards; its runs resume. To uninstall, delete the binary.

## Set up a repository

In the repository's checkout:

```sh
codeflower-gardener init --public-url https://gardener.example.org
```

`--public-url` is the address GitHub reaches the gardener at (see [Making it reachable](#making-it-reachable)).
`init` then:

1. **Creates the gardener's GitHub App**, with its webhook at that address. The browser opens on GitHub's *new
   App* page, filled in, and you confirm; then you install the App on the repository. The App can write contents,
   pull requests and issues, and nothing else: it cannot change workflows or merge. One App serves all your
   repositories, and `init` in the next one reuses it.
2. **Asks for the agent and its credential** (below).
3. **Adds the repository to `serve.yml`**, the gardener's settings on this machine, in
   `~/.config/codeflower-gardener/`. The App's private key and webhook secret are next to it, readable only by you.
4. **Opens a pull request** that adds `.github/codeflower-gardener.yml`, the
   [repository's config](/gardener/configure/).

Nothing is stored in the repository's settings, and nothing runs in its Actions. Merge the pull request, then
start the gardener and check the setup:

```sh
codeflower-gardener serve       # keep it running: see "Running it as a service"
codeflower-gardener doctor      # in another terminal
```

`doctor` checks the App, its webhook and its latest delivery, `codeflower` and the engine, the App's installation
on each repository, each repository's config, and the agents' credentials.

## The agent's credential

An agent that something it reads takes over can read what its sandbox holds (see
[Prompt injection](/gardener/security/#prompt-injection)), so the choices differ in what it could give away.

### An API key (recommended)

`init` checks the key with the provider and keeps it in `secrets.env`, next to `serve.yml`. code flower keeps it
outside the sandbox: the agent gets a placeholder that works only while the run lasts, and the app adds the real
key to its requests. Give the key a spending limit at the provider.

| Agent | Variable in `secrets.env` | Key from |
| --- | --- | --- |
| Claude Code | `ANTHROPIC_API_KEY` | [console.anthropic.com](https://console.anthropic.com) |
| Codex | `OPENAI_API_KEY` | [platform.openai.com](https://platform.openai.com) |
| DeepSeek Harness | `DEEPSEEK_API_KEY` | [platform.deepseek.com](https://platform.deepseek.com) |
| DeepSeek Harness on an endpoint of your own | `DSH_ENDPOINT_API_KEY` | the endpoint (it may take none) |
| OpenCode | `OPENCODE_PROVIDER_API_KEY` | the provider you choose |
| Antigravity | `GEMINI_API_KEY` | [aistudio.google.com](https://aistudio.google.com/apikey) |
| Copilot with OpenAI, Anthropic, OpenRouter or an endpoint of your own | `COPILOT_ENDPOINT_API_KEY` | the provider you choose |
| Pi | `PI_PROVIDER_API_KEY` | the provider you choose |

For DeepSeek Harness, `init` first asks whether the key is DeepSeek's or for an OpenAI-compatible endpoint of your
own (vLLM, Open WebUI, LiteLLM), with its URL and, optionally, its models. For OpenCode it asks for the provider:
OpenRouter, Anthropic, OpenAI, DeepSeek, OpenCode Zen, or an endpoint of your own. For Copilot it asks for GitHub
(a [GitHub token](#copilots-github-token)), OpenAI, Anthropic, OpenRouter or an endpoint of your own. For Pi it asks
for the provider: OpenRouter, Anthropic, OpenAI, DeepSeek, Google, or an endpoint of your own. That goes into
`serve.yml`'s `agents:` (see [serve.yml](#serveyml)).

For Antigravity, use this key. Its Google sign-in also works (see [below](#a-sign-in-in-the-project)), but is likely
against Google's terms here.

### A Claude subscription token

For Claude Code with a Claude subscription: a token from `claude setup-token` (`CLAUDE_CODE_OAUTH_TOKEN`), kept in
`secrets.env`. It goes into the project, where the agent can read it: Anthropic does not allow others to route
requests made with subscription credentials, so code flower cannot keep it outside. It is still better than a
sign-in: one long-lived token, without a refresh token.

### Copilot's GitHub token

For Copilot with a Copilot plan: a fine-grained GitHub token with only the *Copilot Requests* permission
(`COPILOT_GITHUB_TOKEN`, from
[github.com/settings/personal-access-tokens/new](https://github.com/settings/personal-access-tokens/new); classic
`ghp_` tokens do not work), kept in `secrets.env`. It goes into the sandbox, where the agent can read it: Copilot
trades it for tokens of its own, so code flower cannot keep it outside.

:::caution[Use a machine account for Copilot]
A gardener answers other people's issues with one person's Copilot plan, while GitHub allows one person per account
and forbids excessive automated bulk activity. Make the token, or sign in, with a machine account that has a Copilot
plan of its own, or use a provider's key. `init`, `login` and `doctor` all say so.
:::

### A sign-in in the project

A subscription also works as a sign-in in the repository's project. At its end, `init` offers to do it: the
agent's own terminal UI opens in a sandbox on the project, you sign in there (`/login` in Claude Code, Copilot and
Pi) and quit. In Pi, `/login` also takes a key for a provider `serve.yml` cannot name.
`codeflower-gardener login OWNER/NAME` does the same later, or again.

:::caution
The agent can read a sign-in, refresh token included. Avoid it on public repositories. A sign-in in the project
also takes the place of an API key you set later; `doctor` says so.
:::

:::danger[Antigravity's sign-in is likely against Google's terms]
`init` and `login` offer it, but [Google's terms](https://antigravity.google/terms) for Antigravity forbid sharing one
person's entitlements with others, and a gardener answers issues and mentions from other people. Using your
personal Google sign-in in one is therefore likely a breach of those terms, which can cost you the account; it is your
call. A Gemini API key is not affected. `init`, `login` and `doctor` all say so. Its terminal UI starts with a terms
page whose box letting Google use your data is ticked; untick it if you do not want that.
:::

:::caution[Pi's account sign-ins]
Pi's `/login` also signs in with an account (ChatGPT, Copilot, Google, xAI and others). A gardener answers other
people's issues with that one person's subscription, which its provider's terms may not allow: check them, or use a
provider's API key. `init`, `login` and `doctor` all say so.
:::

## Making it reachable

`serve` listens on `127.0.0.1:8787`. GitHub needs an `https://` address that forwards to it; the webhook is
`PUBLIC_URL/webhook`. With a tunnel the machine connects out, so no port is opened and it works behind NAT.

| Way | Address |
| --- | --- |
| Tailscale Funnel: `tailscale funnel --bg 8787` | `https://MACHINE.TAILNET.ts.net`, which stays the same |
| A Cloudflare Tunnel with your own domain: a named tunnel with a hostname pointing at `http://127.0.0.1:8787` | your hostname, which stays the same |
| A quick tunnel, with no account: `cloudflared tunnel --url http://127.0.0.1:8787` | `https://….trycloudflare.com`, new on every start |
| A server with a public address: a reverse proxy on 443, for example Caddy's `gardener.example.org { reverse_proxy 127.0.0.1:8787 }` | your hostname |

With an address that changes, start the gardener with `codeflower-gardener serve --public-url URL`: it points the
App's webhook at the new address when it starts.

Every request is checked against the webhook's secret, and only the repositories in `serve.yml` are served. If the
gardener or the tunnel was down, `serve` asks GitHub at its start to send again what it missed, and scheduled
tasks whose time passed meanwhile run once.

## Running it as a service

On Linux, as a systemd user service, in `~/.config/systemd/user/codeflower-gardener.service`:

```ini
[Unit]
Description=codeflower-gardener
After=network-online.target

[Service]
ExecStart=%h/.local/bin/codeflower-gardener serve
# codeflower and docker (or podman) must be on this PATH, or set codeflower: in serve.yml
Environment=PATH=%h/.local/bin:/usr/local/bin:/usr/bin:/bin
Restart=on-failure
# A stop interrupts the runs going on; the next start continues them.
TimeoutStopSec=90

[Install]
WantedBy=default.target
```

```sh
systemctl --user enable --now codeflower-gardener
loginctl enable-linger "$USER"     # keep it running when you are logged out
journalctl --user -u codeflower-gardener -f
```

While it runs:

| Command | Does |
| --- | --- |
| `codeflower-gardener status` | shows the runs going on and waiting |
| `codeflower-gardener run OWNER/NAME TASK` | runs a scheduled task now |
| `codeflower-gardener run OWNER/NAME doctor` | checks one repository |

## serve.yml

The gardener's settings on this machine, in `~/.config/codeflower-gardener/serve.yml`. Relative paths are
relative to its folder.

```yaml
listen: 127.0.0.1:8787
public_url: https://gardener.example.org      # where the App's webhook points
app: {id: 123, client_id: Iv1.abc, key: apps/123.pem, webhook_secret: apps/123.secret}
engine: docker                                # or podman
parallel: 2                                   # runs at once on this machine
secrets: secrets.env                          # API keys; project sign-ins need none
# state: ~/.local/share/codeflower-gardener   # the chats' folders
# projects_dir: ~/codeflower/projects         # the code flower projects
# codeflower: ~/.local/bin/codeflower         # the app, when it is not on the PATH
repos:
  - OWNER/NAME
agents:                                       # what a key in secrets.env is for, where it is not plain
  opencode: {provider: openrouter}            # the provider of OpenCode's key
  copilot: {provider: anthropic}              # openai, anthropic, openrouter, or a base_url
  pi: {provider: openrouter}                  # openrouter, anthropic, openai, deepseek, google, or a base_url
  dsh:
    base_url: https://llm.example.org/v1      # an OpenAI-compatible endpoint of your own
    models: [qwen3-coder-30b]                 # optional: else those it lists
```

The provider and endpoint are only here, never in a repository's config, where a change in a pull request could
send the key to another server. In the repository's config, name the model as OpenCode does
(`openrouter/qwen/qwen3-coder`, or `codeflower/<model>` on an endpoint of your own); for Copilot likewise
(`anthropic/<model>`, `codeflower/<model>`), or one of GitHub's models by its name; for Pi, `openrouter/<model>` or
`codeflower/<model>`.
