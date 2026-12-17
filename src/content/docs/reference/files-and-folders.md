---
title: Files and folders
description: Where code flower keeps projects, images, settings and state on your computer.
---

## In your home folder

| Path | What |
| --- | --- |
| `~/codeflower/projects/NAME/` | a [project](/guides/projects-and-folders/): chats, sign-ins, environment, workspace (private to you); `--projects-dir` or `projects_dir:` moves it |
| `~/codeflower/projects/NAME.sandbox.yaml` | the project's [saved settings](/guides/projects-and-folders/#starting-a-project-again), for `codeflower sandbox --continue`, and the project's own [agents' settings](/guides/authentication/#for-one-project-its-settings) (private to you: it holds the sandbox's key) |
| `~/codeflower/projects/NAME.allowed-hosts.txt` | the project's [network allowlist](/guides/network-isolation/#the-allowlist-file) |
| `~/codeflower/projects/NAME/tasks/ID/` | a [task](/guides/sandbox-run-task/#task)'s runs, for `--continue` |
| `~/codeflower/images/` | Apptainer images, and Podman's saved copies when you choose the folder (`image_dir`, `CODEFLOWER_IMAGE_DIR`) |
| `~/codeflower/agents/` | the installed agents, one folder per version, mounted read-only into sandboxes; next to the image folder (`agents_dir`, `CODEFLOWER_AGENTS_DIR`) |
| `~/.codeflower/` | the config directory: [config.yaml](/reference/config/), `skills/`, `icons/`, `tunnel/` |

## In the system's settings folder

`~/.config/codeflower/` on Linux, `~/Library/Application Support/codeflower/` on macOS, `%AppData%\codeflower\` on
Windows:

| File | What |
| --- | --- |
| `app.json` | the app window's last start form |
| `workers.json` | sandboxes added by address, with their tokens (private) |
| `running/` | the sandboxes running on this computer |

## In a project

| Folder | Inside the sandbox | What |
| --- | --- | --- |
| `workspace/` | `/codeflower-state/workspace` | the agent's scripts, figures, results, draft reports |
| `env/` | `/codeflower-state/env` | the software environment: venv, conda environments, R and npm packages |
| `cache/` | `/codeflower-state/cache` | package download caches |
| `sessions/` | | the chats |
| `harness/<agent>/`, `dsh-home/`, `home/.gemini/` | | the agents' sign-ins and settings (`home/.gemini/` is Antigravity's) |
| `instances/` | | the address of each running sandbox, in a private file, for scripts |
| `tasks/`, `runs/` | | `codeflower task` and `codeflower run` records |

With `--env-dir DIR` (or `env_dir:`), `env/` and `cache/` are in `DIR/NAME/` instead, except `env/exports`, the
environment's recipe, which stays in the project ([Environments on scratch](/guides/projects-and-folders/#environments-on-scratch)).
