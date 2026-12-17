---
title: Move a project to another computer
description: Export a project's code and environment recipe to one file, and import it on another computer.
---

`codeflower projects export` writes a project to one file. `codeflower projects import` turns that file into a
new project on another computer, for example from your laptop to the cluster. By default the file is small: the
agent's code and the recipe of the software it installed, not the data or the installed packages. The other
computer reinstalls the packages from the recipe.

```sh
# on your laptop
codeflower projects export study42
# copy study42-20261216.codeflower.tar.gz over, then on the other computer:
codeflower projects import study42-20261216.codeflower.tar.gz -i ~/data/study42
codeflower sandbox --continue study42 -i ~/data/study42
```

Or send it straight over ssh, without a file in between:

```sh
codeflower projects export study42 - | ssh hpc codeflower projects import - study42
```

## Before you export, ask the agent

In the project's chat, open **Tools** and choose **Export check**, or ask in your own words, for example "check
the project for export". The agent cannot export anything itself. It sorts the workspace the way the export
does and tells you how big each part is. It moves what is in the wrong place, for example a large table in
`scripts/`, a figure at the top, or a path that only works on this computer. It ends with the exact
`codeflower projects export` command to run on your computer. It also writes `EXPORT.md` at the top of the
workspace, a note for the agent on the other computer:

- what the project is, and the input folders it needs and where they come from
- the steps to rerun, in order, and the results that show a rerun worked
- a table of what the export leaves behind, and how to get each item back

```md
| Path | Size | Why | How to get it |
|---|---|---|---|
| `data/` | 2.1 GB, 14 files | data folder | run `scripts/00_download.py` (GSE123456), then `01_qc.py` |
| `figures/` | 4.2 MB, 9 files | results folder | rerun `scripts/` in order (5 min) |
| `/data/input/raw/` | | input folder | ask the user: the clinic's export, not public |
```

`EXPORT.md` goes in every export. The archive lists everything it left out, with the reason and the agent's
"how" for each. If the workspace has no `EXPORT.md`, or the table leaves a "how" empty, the export says so.

## What goes in

| Part | Folders in the workspace | Exported |
| --- | --- | --- |
| code and configs | `scripts/`, `pipelines/`, `roots/`, `plans/`, `AGENTS.md` and any other file up to 10 MB | always |
| the environment's recipe | requirements files, conda `.yml`s, the R lockfile (`env/exports`) | always |
| results | `figures/`, `results/`, `reports/` | `--with-results` |
| data | `data/`, `logs/`, and any file over `--size-limit` (10 MB) | `--with-data` |
| input folders | the folders you mounted with `-i` | `--with-inputs` |
| installed environments | the venv, conda environments, R library, … | `--with-env` |

The agent keeps each kind in its own folder (its instructions tell it to): code and configs in `scripts/`, large
data in `data/`, what you read in `figures/`, `results/` and `reports/`. So the export needs no guessing. Check
what would go in first:

```sh
codeflower projects export study42 --dry-run
```

A file over the size limit outside `data/` is left out and named; move it to `data/`, or export `--with-data`. A
`.codeflowerignore` file at the top of the workspace (with `.gitignore`'s patterns) names what never goes in. What
the workspace's `.gitignore` names counts as data. Caches (`__pycache__`, `.snakemake`, …) never go.

**Never in the file:** sign-ins and API keys, the chats, the sandbox image and the agents. The other computer
downloads the image and agents the project used. You sign in there again. Of the project's settings, only the
image, network isolation, CPUs, memory, time limit, and the agents' models and effort go along. Mounts, engine
flags, environment variables and keys stay behind, and the export names the ones it left.

## The environment's recipe

Before it writes the file, the export runs `codeflower-env-export` in a short container of the project's image,
so the recipe lists what is installed now. This happens only if the image is on this computer; the export never
downloads one. `--no-refresh` skips it.

On import, the environment is reinstalled from the recipe in a short container of the project's image, which is
downloaded if needed. The container can reach only the package indexes where the engine can restrict it (on
Linux). Packages installed editable from a code folder (`/data/code/NAME`) are installed again when you give that
folder with `-c`. If a package fails, the rest is still installed. The sandbox's agent finds what failed in the
workspace's `IMPORTED.md` and fixes it. `--no-rebuild` leaves the whole job to the agent (`codeflower-env-restore`
in the sandbox).

`--with-env` packs the installed environments as well. Import uses them only on the same kind of processor
(both `amd64`, or both `arm64`) with the same image, and not on Windows, where the environments' links would not
work in the sandbox; otherwise it reinstalls from the recipe. Stop the project's sandboxes before exporting with
`--with-env`.

## On the other computer

`codeflower projects import FILE [NEW]` makes the project `NEW`. Without `NEW`, the new project takes the exported
project's name. If a project or folder of that name is already there, the import stops before it unpacks
anything and changes nothing: give another name, or remove the old project first. An import never merges into an
existing project. Until the import is complete, including rebuilding the environment, the new project cannot be
started or changed by other `codeflower` commands. If an import is killed halfway, starting the project says so
and how to clean up. The project gets its own key, so links to the original do not open it. Its env folder and
workspace go where a new project's would (`--env-dir`, `--workspace-dir`, or `env_dir:` and `workspace_dir:` in
the [settings](/reference/config/)).

Give the folders it should mount as `codeflower sandbox` takes them: `-i`, `-o`, `-c`, `-s`. The import lists
the folders the project used before and was not given here, by name. Give each one when you start the sandbox:
the agent's scripts find a folder at `/data/input/NAME`, where `NAME` is the folder's own name. Input folders
exported `--with-inputs` go next to the project, in `NEW.inputs/`, and are mounted.

On a cluster, run `codeflower pull` on the login node before you start the sandbox on a compute node without
internet, so the image and agents are there. The import says when they are missing.

The import writes `IMPORTED.md` into the workspace. It lists what is left to do and every missing file or folder,
with why it is missing and how to get it back, as `EXPORT.md` says. When the sandbox starts, the agent reads
`IMPORTED.md`, then `EXPORT.md`, and tells you what is left, such as data to download again or results to make
again.

## Options

| Option | Effect |
| --- | --- |
| `export --dry-run` | lists every workspace file by part, and what would go in; writes nothing |
| `export --size-limit SIZE` | the largest file that counts as code (default `10M`) |
| `export --no-refresh` | keeps the recipe as the agent last wrote it |
| `import -i/-o/-c/-s DIR` | folders to mount, as for `codeflower sandbox` |
| `import --no-rebuild` | leaves the environment for the agent to reinstall |
| `--engine NAME` | the engine that refreshes or reinstalls the environment |
