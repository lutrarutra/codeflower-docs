---
title: Installing agents
description: Which agents are installed, how to add, update and remove them, and installing them on clusters and with plain Docker.
---

The sandbox image carries no agents. DeepSeek Harness (dsh), Claude Code, Codex, OpenCode, Copilot, Antigravity and
Pi are installed next to it, each downloaded unmodified from its publisher, once per machine. That keeps the image
small, and an agent update does not download the whole image again. For Pi, the image carries only `pi-acp`, the
community adapter code flower runs its chats with; Pi itself is installed like the others.

Each sandbox image names the version of each agent it was tested with. The app installs those versions into the
agents folder, `~/codeflower/agents` by default, and mounts the folder **read-only** into every sandbox: an agent in a
sandbox cannot change the agent programs your other projects run.

## Install an agent

Choose one of three ways:

- **Press Install** in a sandbox. An agent that is not installed shows *not installed* in the agent list and in
  *Manage*, with an Install button and its progress. The agent is ready when it ends, without restarting the
  sandbox.
- **Run `codeflower agents install claude`** to download it now (several at once: `codeflower agents install
  claude codex`).
- **Run `codeflower agents add claude`** to list it under `install_agents` in [config.yaml](/reference/config/). It
  is downloaded at the next sandbox start or `codeflower pull`.

```yaml
# ~/.codeflower/config.yaml
install_agents: [claude, copilot]
```

The agents are `dsh`, `claude`, `codex`, `opencode`, `copilot`, `antigravity` and `pi`. A sandbox with none installed
starts, and offers to install them.

## Updates

An app update runs a newer sandbox image, which may name newer agent versions. Every agent you have installed, and
every agent under `install_agents`, is brought to the image's versions when a sandbox starts (the start waits for the
download) and when you run `codeflower pull`. With no agent installed or listed, `codeflower pull` downloads only the
image and says how to install one. Pi runs with its own update checks and catalog refreshes off, and `pi update` in
the sandbox only says that the image sets Pi's version.

A [task](/guides/sandbox-run-task/) or [terminal UI](/guides/terminal-ui/) with an agent you have never installed
stops and asks you to install it or add it first.

## See and remove agents

`codeflower agents list` shows each agent: whether it is wanted (listed or installed), the version the image needs,
and every version in the folder with its size, which images need it, and when a sandbox last used it.

- `codeflower agents remove claude` deletes every version of Claude Code and takes it off `install_agents`. It asks
  first, and names the running sandboxes that use it. Install it again to bring it back.
- `codeflower agents prune` removes old versions no image you keep needs and that no sandbox used in the last 7
  days. `--dry-run` only shows them; `--yes` does not ask.
- `codeflower images prune` does both: it removes unused [images](/guides/engines/#removing-old-images), then
  unused agent versions.

Nothing is removed automatically.

## The agents folder

Choose another folder with `agents_dir` in config.yaml, or `CODEFLOWER_AGENTS_DIR`. By default it is `agents` next
to the image folder: `~/codeflower/agents`, or next to `image_dir` when you set one. Each version has its own folder
(`claude/0.3.330-linux-arm64`), so images of different releases share one folder.

## On a cluster

Compute nodes often have no internet access. Install on the login node, into a folder every node shares:

```yaml
# ~/.codeflower/config.yaml
image_dir: /groups/mylab/codeflower/images   # agents go to /groups/mylab/codeflower/agents
install_agents: [claude, codex]
```

```sh
codeflower pull --engine apptainer   # the image and the listed agents
```

A sandbox on a compute node then finds them installed. Pressing Install there fails without internet access and
says to run `codeflower agents install <agent>` on the login node. A lab can share one folder: whoever runs `pull`
first installs a version for everyone.

Behind a proxy, the download uses `HTTPS_PROXY`, `HTTP_PROXY` and `NO_PROXY` from your environment.

## With plain Docker

Without the app, give the image a volume at `/opt/codeflower/agent-store` and run its installer once:

```sh
docker volume create codeflower-agents
docker run --rm -v codeflower-agents:/opt/codeflower/agent-store \
  --entrypoint codeflower-agents ghcr.io/lutrarutra/codeflower-sandbox install codex
```

Then start the image with the same volume. `codeflower-agents list` shows which agents are installed, and
`codeflower-agents install all` installs every one. When the volume is writable inside the sandbox, the Install
button runs the installer itself.
