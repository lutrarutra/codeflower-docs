---
title: What the gardener does
description: Coding agents on your GitHub repositories, run by code flower on your own machine.
sidebar:
  order: 1
---

The **gardener** (`codeflower-gardener`) runs coding agents on your GitHub repositories, in code flower
sandboxes on a machine of yours. It is a program of its own, next to the app: you run
`codeflower-gardener serve` once, it takes your GitHub App's webhooks, and it starts the agents.

| You | The agent |
| --- | --- |
| put a schedule and a Markdown prompt in the repository, for example a weekly dependency upgrade | runs on that schedule and opens a pull request, or an issue with its report |
| label an issue `gardener`, or mention `@codeflower-gardener` on it | fixes the bug or builds the feature and opens a pull request that closes the issue, or asks on the issue when something is unclear |
| mention `@codeflower-gardener` on the issue or its pull request, or request changes | goes on in the same chat, remembering what it did and why |

People review and merge: the gardener never merges.

## Every run is a chat

Every issue and every scheduled run is a chat in the repository's code flower project, named
`gardener-OWNER-NAME`. Open it in [VS Code](/guides/vscode/) or the [app's window](/guides/app-window/) to read
along, or to take over. The agent is Claude Code, Codex, DeepSeek Harness or OpenCode, with an API key, a
subscription, or a model on an OpenAI-compatible endpoint of your own.

## How a run works

1. GitHub sends the gardener a webhook: a label, a mention, a review. Scheduled tasks start on their own.
2. The gardener checks that the person may start runs (see [Who may start runs](/gardener/configure/#who-may-start-runs)),
   reacts with 👀 and answers *Working on it*.
3. It brings the chat's clone of the repository to the right commit and runs
   [`codeflower task`](/guides/sandbox-run-task/#task) in the repository's project. A follow-up runs
   `codeflower task --continue`, which resumes the same agent session.
4. When the agent is done, the gardener commits its changes with a git directory of its own and pushes them to a
   `gardener/…` branch with the App's token, so your CI runs on them.
5. It opens or updates the pull request or issue, and edits its *Working on it* comment to the result.

The sandbox never gets a GitHub token: the gardener holds every credential that can write to GitHub. See
[Security](/gardener/security/).

## What you need

- A Linux machine (WSL works) or a Mac with Docker or Podman, which stays on.
- The [code flower app](/start/install/) on the `PATH`: 0.51.0 or later for OpenCode, or for DeepSeek Harness on an
  endpoint of your own.
- The [GitHub CLI](https://cli.github.com) (`gh`), signed in as an admin of the repository.
- An `https://` address GitHub can reach the machine at, which a tunnel gives without opening a port.

Next: [set it up](/gardener/set-up/).
