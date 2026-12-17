---
title: Inside the sandbox
description: What the agent finds in the sandbox, how it installs software, and the tools code flower gives it.
---

## What is installed

The sandbox image is Debian with:

- **Python** with **conda** and **mamba** (conda-forge, from Miniforge), and **uv**
- **R** 4.5 with **ggplot2** (and ragg, svglite and patchwork for figures), **pak**, **renv** and **BiocManager**
- **Node.js**, **git**, **curl**, **ripgrep**, and build tools (a C/C++ compiler and make)
- command-line tools: jq, less, file, xxd, wget, rsync, tree, ncdu, sqlite3, bc, time, pigz, GNU parallel, tmux,
  htop, lsof, strace, ping, dig, nc, and the editors nano and vim-tiny (`vi`, `vim`)
- the system libraries common R packages need: HDF5, GLPK, GSL, cairo, udunits, SQLite and PostgreSQL
- the agents you installed: DeepSeek Harness, Claude Code, Codex, OpenCode, Copilot, Antigravity and Pi
  (see [Installing agents](/guides/installing-agents/)), mounted read-only; `agy` starts Antigravity in a terminal,
  `copilot` Copilot, `pi` Pi (with the same keys and packages as its chats)
- [storyteller](/guides/reports/), for reports

GPU tooling and other native libraries are not in the image: the agent installs what an analysis needs.

## The project's environment

The agent installs software into the **project**, not the image, so it is there next time:

- a Python virtual environment (`pip`/`uv pip install`), which also sees the image's own Python packages
- conda environments (`mamba create`), npm and cargo packages
- an R library (`install.packages()`, `BiocManager::install()` or `remotes::install_github()`), and renv
  environments when you want pinned R package versions
- their download caches

`codeflower-env-export` writes a readable recipe of everything installed (requirements files, conda
`.yml`s and an renv lockfile), and `codeflower-env-restore` installs it again, e.g. on another computer. Behind a [network allowlist](/guides/network-isolation/), installing needs
`@pypi`, `@conda`, `@cran`, `@bioconductor` or similar.

Before it makes the first figures of an analysis, the agent asks which plotting library you want them in
(matplotlib, Plotly, ggplot2 or another), unless you already said.

## Where the agent works

| Path | What |
| --- | --- |
| `/data/input/*`, `/data/output/*`, `/data/code/*`, `/data/skills/*` | [your folders](/guides/projects-and-folders/) |
| `/codeflower-state/workspace` | its working directory: `scripts/` (code and configs), `data/` (large data), `figures/`, `results/` (small tables), `reports/`, `logs/` |
| `/codeflower-state/env` | the project's software environment |

Its instructions (`AGENTS.md`, and `CLAUDE.md` for Claude Code) are in the workspace. They tell it how to work:
numbered, rerunnable scripts; code apart from data, so the project can [move to another
computer](/guides/move-a-project/) without it; checking its own results; showing figures; writing reports;
delivering to `/data/output`. You can edit them for a project; a newer image keeps your edits.

## code flower's tools

The agent uses these by itself; you can also run them with a `!` command in the [chat](/guides/chatting/#shell-commands).

| Command | What it does |
| --- | --- |
| `codeflower-show FILE…` | opens files in a tab beside the chat (figures, tables, Markdown, HTML, reports) |
| `codeflower-doctor` | what this sandbox may use: the job's CPUs, memory and end time, disk, GPUs, the network allowlist |
| `codeflower-inventory [PATHS]` | describes data folders: tables (CSV, Parquet), HDF5, AnnData, loom, 10x, Zarr, SQLite, zip |
| `codeflower-env-export` | records the installed environments |
| `codeflower-env-restore` | installs them again from that record, e.g. after an [import](/guides/move-a-project/) |
| `codeflower-export-check` | checks the workspace before you [export](/guides/move-a-project/) the project: sizes, misplaced files, and the `EXPORT.md` note |
| `codeflower-network [check HOST]` | in an [isolated](/guides/network-isolation/) sandbox: what it may reach |
| `codeflower-sketch` | the [icon gallery](/guides/skills-and-icons/#icons-for-figures) for scientific figures |
| `codeflower-chat` | the project's other chats: reads them, [forks or starts](/guides/chatting/#agents-and-other-chats) chats once you allow it, and [coordinates](/guides/chatting/#chats-working-side-by-side) with the chats working now |

When the sandbox starts, it also writes a snapshot of its environment and an inventory of your input folders,
which the agent reads first.
