---
title: Troubleshooting
description: What code flower's common error messages mean and how to fix them.
---

Each section starts with the message you see, so search this page for its first words. Start with
`codeflower check`: it says which container engine sandboxes will use, whether the sandbox image is there, and
how to fix what is missing.

## No container engine

> No container engine was found: code flower needs Docker, Podman or Apptainer to run its sandbox.

`codeflower check` lists each engine as *ready*, *not installed* or *installed, not usable* with the reason. Install
one ([A container engine](/start/install/#a-container-engine)), then run `codeflower check` again. On a cluster,
load Apptainer first (often `module load apptainer`) or ask its support.

> Docker is installed, but it is not running.

- **macOS and Windows:** start Docker Desktop and wait until it says the engine is running.
- **WSL:** start Docker Desktop on Windows with WSL integration on for your distribution (Settings → Resources → WSL
  integration), or, if Docker is installed inside Linux, `sudo service docker start`.
- **Linux:** `sudo systemctl enable --now docker`.

> Docker is installed, but this user may not use it.

Add yourself to the `docker` group, then log out and back in:

```sh
sudo usermod -aG docker $USER
```

> Podman is installed, but it cannot run containers yet.

On macOS and Windows, Podman runs in a small virtual machine. Create and start it once:

```sh
podman machine init
podman machine start
```

On Linux, run `podman info` to see what it is missing.

## The sandbox image is missing

> The sandbox image … is not downloaded yet.

Download it with `codeflower pull`; starting a sandbox does this too. `codeflower check` exits with code 4 until the
image is there (3 when there is no engine).

On a cluster, compute nodes often have no internet access, so download it once on the login node:

```sh
codeflower pull --engine apptainer
```

The image is saved in the image folder (`image_dir` in the config, or `CODEFLOWER_IMAGE_DIR`). For
[batch jobs](/guides/batch-jobs/#images-on-the-nodes), that folder must be on a filesystem every node shares;
otherwise a job fails with *the image … is not on this node*. See [HPC: set up once](/guides/hpc/#set-up-once).

> … update it with `codeflower pull`, or choose a newer --image

The image is older than the app. Run `codeflower pull`, then start the sandbox again.

## The agent is not installed

> Claude Code is not installed in this sandbox: press Install, or run `codeflower agents install claude` on this computer.

The agents are not in the image: each is installed once per machine. Press Install in the
sandbox, or run `codeflower agents install claude`. Without internet access, as on many compute nodes, the
download fails: run it once where there is internet access, such as the login node, into a folder the nodes share.
See [Installing agents](/guides/installing-agents/).

> … is not installed: run `codeflower agents add claude` …

A task or terminal UI does not download an agent you have never installed. Add it (`codeflower agents add claude`,
downloaded at the next start) or install it now (`codeflower agents install claude`).

## The agent is not signed in

> … is not signed in for this project. Run this task in a terminal to sign in, or sign in with "codeflower sandbox" before running it in batch.

A task in a batch job cannot ask you to sign in. Start the project once with
`codeflower sandbox --continue PROJECT`, sign in from a chat, then run the task again. Logins are kept per project
([Where logins are kept](/guides/sign-in/#where-logins-are-kept)).

A [run](/guides/sandbox-run-task/) whose agent is not signed in waits: connect to it and sign in, and its task starts.

## Projects

> no project … (add --create to start it new)

`--continue NAME` continues a project that exists. The first time, add `--create`:

```sh
codeflower sandbox --create --continue study42 --input ~/data/study42
```

If you mistyped the name, the message suggests the closest one. `codeflower projects` lists them all.

> the project … has no saved settings

The project's folder exists but was never started with `codeflower sandbox`, which saves its settings. Start it once
with its folders, or add `--create`.

> project "…" is already running

The app window starts one sandbox per project. Stop the running one first, or open it instead.

## Port is taken

> port … is taken

Something else uses the port. With `--port`, choose another, or `--port 0` for any free one. When the port comes
from the project's saved settings, stop what uses it, or give `--port 0`, which is then saved for next time.

Without `--continue`, a project whose saved port is taken starts on another one and warns you: VS Code's saved
connection will not reach it, so connect with the new link.

## Network isolation

> network isolation needs Linux

With `--isolate-network`, the app and the sandbox share sockets, which Docker Desktop and Podman on macOS and
Windows cannot do: their containers run in a virtual machine. Isolate the network on Linux, or start without
`--isolate-network`.

> this machine's Apptainer does not let you isolate the sandbox's network

The cluster's Apptainer does not allow `--net --network none`. Ask its administrators to allow it, or start without
`--isolate-network`.

> codeflower: HOST:PORT is not on the allowlist

The agent asked for a host that the allowlist does not have. Add it to the allowlist file, or add a
[preset](/reference/allowlist-presets/). The sandbox's log shows each refused address. A host that resolves to a
private address is refused unless you add that host yourself. See [The allowlist file](/guides/network-isolation/#the-allowlist-file).

## Reaching a sandbox on a cluster

A sandbox in a job runs on a compute node, which VS Code on your computer usually cannot reach. Start it with
`--forward-to "$SLURM_SUBMIT_HOST"` so the login node forwards its port ([Connect to it](/guides/hpc/#connect-to-it)).
If forwarding fails, the message says why:

| Message ends with                                    | Fix                                                                           |
| ---------------------------------------------------- | ----------------------------------------------------------------------------- |
| *ssh does not know …'s host key yet*                 | Run `ssh LOGIN-NODE true` once on the compute node and accept the key.        |
| *needs to log in to … without a password*            | Put an SSH key in `~/.ssh/authorized_keys` on the login node.                 |
| *the port is taken on …, or its sshd allows no forwarding* | Start with another `--port`.                                            |

> the scheduler no longer knows the job, and its sandbox left no result

The job was stopped by its time limit or memory, or cancelled outside code flower. Its scheduler log says which. To
let chats wrap up before a time limit, add `#SBATCH --signal=B:TERM@120` to the script
([Start a sandbox as a job](/guides/hpc/#start-a-sandbox-as-a-job)).

## Phones and the tunnel

> … holds the tunnel connection; it is released when its code flower client quits

One computer connects the tunnel at a time, and computers that share a home folder (such as a cluster's login
nodes) count as one. Quit the client on the computer it names, or wait: a computer that stopped without quitting
loses it after 90 seconds. See [Several computers](/guides/remote-access/#several-computers).

> This device may not use this sandbox

Either the sandbox was started with `--no-tunnel`, or `tunnel.hardened` is on and this browser was not paired for
this sandbox: pair it with `codeflower tunnel pair SANDBOX`. See
[What a paired browser can do](/guides/remote-access/#what-a-paired-browser-can-do).

> code flower client is not running

The tunnel goes through the client: start it with `codeflower client`.

## Terminal UIs

See [Terminal UI: troubleshooting](/guides/terminal-ui/#troubleshooting).

## Still stuck

Run the command again with the full message at hand and open an issue on
[GitHub](https://github.com/lutrarutra/codeflower-app/issues), with the output of `codeflower check` and
`codeflower --version`.
