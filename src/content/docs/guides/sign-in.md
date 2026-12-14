---
title: Signing in agents
description: Sign the agents in with your subscriptions or API keys; logins are kept per project.
---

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

Terminal sign-ins run in a terminal in the dialog; links it prints become buttons, and codes it asks for get a
field. The sandbox needs to reach the agent's service, which a
[network-isolated](/guides/network-isolation/) sandbox always may.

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

## API keys in config.yaml

Instead of signing in each project, give an agent an API key in [config.yaml](/reference/config/), from one of
three places:

```yaml
agents:
  claude:
    api_key_env: ANTHROPIC_API_KEY        # an environment variable on this computer
  codex:
    api_key_file: ~/.secrets/openai-key   # a file on this computer
  dsh:
    api_key: sk-…                          # or the key itself
  opencode:
    provider: openrouter                   # which of OpenCode's providers the key is for
    api_key_env: OPENROUTER_API_KEY
```

dsh and OpenCode can also use an OpenAI-compatible endpoint of your own, such as vLLM on your cluster, Open WebUI or
LiteLLM:

```yaml
agents:
  dsh:
    base_url: https://llm.example.org/v1   # the endpoint's API, ending where /models and /chat/completions are
    models: [qwen3-coder-30b]              # optional: else those its /models lists when the sandbox starts
    api_key_env: CLUSTER_LLM_KEY           # optional: an endpoint may need no key
```

For dsh it takes the place of the endpoint saved in the Manage view while config.yaml names it, which stays as it
is. For OpenCode, give `provider` too to name it (else it is `codeflower`), and choose the model as
`codeflower/<model>`.

- With `api_key` written in the file, config.yaml must not be readable by other users (`chmod 600`); code flower
  refuses it otherwise.
- The agents' keys stay **outside the sandbox**: the app adds the key to each of the agent's requests, and the
  agent gets only a placeholder, which works for that sandbox while it runs. Set `key_proxy: false` for the agent to
  put the key into the sandbox instead.
- For OpenCode this holds for `openrouter`, `anthropic`, `openai`, `deepseek`, `opencode` (OpenCode Zen) and an
  endpoint of your own. A key for another of OpenCode's providers goes into the agent's environment, where it can
  read it. Without `provider` or `base_url`, OpenCode does not take the key, since a key alone does not say which
  provider it is for.
- A Claude subscription token from `claude setup-token` (it starts with `sk-ant-oat`) is written into Claude Code's
  settings in the project. The app does not route requests with a subscription token: Anthropic does not allow
  others to.
- A subscription login already in the project is kept, and takes the place of the key: delete it (below) to use
  the key.
- An endpoint of your own is reached by the app, with the key, so with network isolation the sandbox does not need
  to reach it; without a key the sandbox reaches it itself, and isolation allows its host.

## Which to choose

An agent can read what is in its sandbox, and text it reads can try to take it over
([prompt injection](/security/security-model/#prompt-injection-and-credentials)). So, safest first:

1. **An API key in config.yaml**, with a spending limit at the provider, or a model on your own endpoint. It never
   enters the sandbox.
2. **For a Claude subscription, a token from `claude setup-token`** as Claude Code's key. The agent can read it, but
   it is one long-lived token, without the refresh token a sign-in keeps.
3. **A sign-in in the sandbox.** The agent can read it, refresh token included.

For your own data on your own machine a sign-in is fine. For data, repositories or web pages others wrote, use the
first.

## Where logins are kept

In the project's folder, in each agent's own files (e.g. `harness/claude` for Claude Code). Signing in once per
project is enough for every later sandbox of that project, including [batch tasks](/guides/sandbox-run-task/#task).
The agents never get credentials as environment variables, but they can read the files of a sign-in.

To sign a project out, delete that agent's folder in the project (e.g. `harness/claude`) while no sandbox of the
project runs.
