---
title: Signing in agents
description: Sign the agents in with your subscriptions or API keys; logins are kept per project.
---

This page shows how to sign each agent in. Which credential to use, and how API keys stay outside the sandbox, is
in [Authentication](/guides/authentication/).

Each agent signs in to its own service, **inside the sandbox**, and the login is kept in the
[project](/guides/projects-and-folders/). There is no separate login command. Every agent runs in a sandbox, and you
sign in those you want to use: the sandbox's *Manage* page in the app lists them with their logos and whether each
is signed in, and VS Code's *Agents* node under the worker does the same. Choosing an agent that is not signed in
for a new chat opens its sign-in instead.

| Agent | Sign in with |
| --- | --- |
| Claude Code | a Claude subscription or Anthropic Console account (a terminal in the sign-in dialog runs `claude auth login`), or an API key |
| Codex | ChatGPT (a device code: a link and a code to enter), or an OpenAI API key |
| DeepSeek Harness | a DeepSeek API key, or any OpenAI-compatible endpoint with its key |
| OpenCode | a terminal runs `opencode auth login`: a ChatGPT subscription, or a key for OpenAI, Anthropic, OpenRouter, OpenCode Zen and others |
| Antigravity | a personal Google account (a terminal shows a link: sign in there, then paste the code it gives), or a Gemini API key in config.yaml or the project's settings |
| Copilot | a GitHub account with a Copilot plan (a terminal runs `copilot login --device-code`: open the link and enter the code), or, in config.yaml or the project's settings, a GitHub token, a provider's API key or an endpoint of your own |
| Pi | a terminal runs pi: type `/login`, then add an API key for any of pi's providers or sign in with an account (ChatGPT, Copilot, Google, xAI and others); or, in config.yaml or the project's settings, a provider's API key or an endpoint of your own |

Terminal sign-ins run in a terminal in the dialog; links it prints become buttons, and codes it asks for get a
field. The sandbox needs to reach the agent's service, which a
[network-isolated](/guides/network-isolation/) sandbox always may.

Antigravity's dialog offers only the Google sign-in: its key goes in config.yaml or the project's settings (see
[API keys](#api-keys)), the only places it stays outside the sandbox.

Copilot signs in with any GitHub account that has a Copilot plan: Free, Pro, Pro+, Business, Enterprise or
Education. The sandbox has no credential store, so the sign-in is saved in plain text in the project
(`harness/copilot/config.json`), where the agent can read it. `GH_TOKEN` or `GITHUB_TOKEN` given to the sandbox (for
`gh`, with `--env`) are not passed to Copilot, so they cannot take the place of its sign-in.

Pi's dialog offers *Sign in in pi*, which opens pi in a terminal: type `/login` there. Signing in with an account
uses your subscription in a tool its provider may not allow: check the provider's terms first, or use an API key.
Pi has no Claude subscription sign-in. What you add there is kept in the project (`harness/pi/auth.json`), where the
agent can read it; a key for anthropic, openai, openrouter, deepseek or google in config.yaml or the project's
settings stays outside (see [API keys](#api-keys)).

## Endpoints of your own

For an OpenAI-compatible endpoint, give its base URL (`https://openrouter.ai/api/v1`, or a vLLM server's
`http://node:8000/v1`) and key, then:

- *Test the connection* says whether the endpoint answers and whether it takes the key. The key is tried without
  running a model, so it costs nothing.
- *Fetch the models* lists the models the endpoint serves, with what it says of each: its context window, whether it
  reads images, and whether it thinks (OpenRouter says so). Pin the ones the chat's model picker should offer; with
  hundreds, filter the list, and *Hide all* unpins them all.
- *Add a model by hand* adds one the endpoint does not list, or all of them when it lists none.
- Each model offered can have its context window, *image* and *thinks* changed. One that does not think gets no
  reasoning effort picker; the others offer the effort values below.

Once signed in, *Edit keys and models…* on the sandbox's *Manage* page opens the same form with what is saved: change
the models or the URL, and leave the key blank to keep the saved one. A saved key is only ever sent to the URL it was
saved with: with another URL, give the key again. Saving restarts the agent if it runs, so its chats in the middle of
a turn stop; the other agents' chats go on.

The keys go into `dsh-home/.env` in the project, readable only by you, and the endpoint and its models into
`dsh-home/codeflower-endpoint.patch.yml`, which holds no key.

In VS Code, *Sign in…* on the worker asks step by step: the URL, the key, then the models to use, picked from those
the endpoint lists (or typed, separated by commas, when it lists none), and the effort values. Testing the
connection, each model's settings and editing what is saved are on the app's page.

dsh, OpenCode, Copilot and Pi can also take an endpoint from config.yaml, or from a project's settings, instead of the dialog:

```yaml
agents:
  dsh:
    base_url: https://llm.example.org/v1   # the endpoint's API, ending where /models and /chat/completions are
    models: [qwen3-coder-30b]              # optional: else those its /models lists when the sandbox starts
    api_key_env: CLUSTER_LLM_KEY           # optional: an endpoint may need no key
```

For dsh it takes the place of the endpoint saved in the Manage view while config.yaml names it, which stays as it
is. For OpenCode, give `provider` too to name it (else it is `codeflower`), and choose the model as
`codeflower/<model>`. For Copilot likewise: its models are offered next to GitHub's, as `<provider>/<model>` or
`codeflower/<model>`, and without a GitHub sign-in or token new chats start on the endpoint's first model, so no
Copilot plan is needed. Copilot offers only the models it is told of: without `models`, those the endpoint lists
when the sandbox starts. For Pi, the models show as `codeflower/<model>` (or `<provider>/<model>` when `provider`
names it), and a new chat starts on the first one unless Pi has a key of its own. The app reaches the endpoint with
the key, so with network isolation the sandbox does not need to reach it; without a key the sandbox reaches it
itself, and isolation allows its host.

## API keys

Instead of signing in, give an agent an API key in config.yaml, for every project, or in a project's settings
(`NAME.sandbox.yaml`), for that one:

```yaml
agents:
  claude:
    api_key_env: ANTHROPIC_API_KEY        # an environment variable on this computer
  antigravity:
    api_key_file: ~/.secrets/gemini-key   # a file on this computer
```

The key stays outside the sandbox, where the agent cannot read it. How, the exceptions (Copilot's GitHub token is
one), Claude's setup token and which credential to choose are in [Authentication](/guides/authentication/).

## Where logins are kept

In the project's folder, in each agent's own files (e.g. `harness/claude` for Claude Code). Signing in once per
project is enough for every later sandbox of that project, including [batch tasks](/guides/sandbox-run-task/#task).
The agents never get credentials as environment variables, but they can read the files of a sign-in.

To sign a project out, delete that agent's folder in the project (e.g. `harness/claude`) while no sandbox of the
project runs. Antigravity keeps its files in `home/.gemini` instead; delete
`home/.gemini/antigravity-cli/antigravity-oauth-token-unified` (before 1.5.31: `antigravity-oauth-token`) to sign
it out. For Copilot, delete
`harness/copilot/config.json`; for Pi, `harness/pi/auth.json`.

## Antigravity and Google's terms

Google's terms for Antigravity allow using it through another interface, such as code flower's chats, and in
headless runs. They forbid using its Google sign-in outside Antigravity itself, so code flower never routes it: the
sign-in stays in the project, where the agent can read it, and only a Gemini API key from config.yaml or the project's
settings stays outside.
They also forbid sharing one person's sign-in between users: give each person's projects their own sign-in.

With a personal Google account, Google uses your chats to improve its products unless *Enable Telemetry* is off in
Antigravity's `/config` (a setting saved with your account; open it in [its terminal UI](/guides/terminal-ui/)).
The first time its terminal UI starts, it asks about this on its *Terms of Service & Data Use* page, with the box
that lets Google use your chats already ticked: untick it there if you do not want that.
code flower also starts Antigravity with `--disable-telemetry`. Some of its models from other makers need
telemetry: allow it with

```yaml
agents:
  antigravity:
    telemetry: true
```

## Copilot and GitHub's terms

GitHub's Terms of Service allow one person per account (a machine account for automation is allowed): give each
person's projects their own sign-in. Its Acceptable Use Policies forbid excessive automated bulk activity. On
individual plans, GitHub may use your prompts and suggestions to train models unless you opt out in your
[Copilot settings](https://github.com/settings/copilot).

code flower turns Copilot's client telemetry off, and does not sync a signed-in account's chats to GitHub
(`remoteExport: false` in `harness/copilot/settings.json`, which is written once and is yours to edit after). To leave
its telemetry on:

```yaml
agents:
  copilot:
    telemetry: true
```
