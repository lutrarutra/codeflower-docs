---
title: Sandbox
description: "Release notes of the sandbox image and the agents in it."
sidebar:
  order: 2
---

<!-- The ship skill adds an entry for each release, newest first. -->

## v0.53.4

*2026-12-19*

- A chat named after its first message no longer shows that message's markdown in its title: code blocks are left out, and asterisks and backticks dropped.
- The chat page it serves is ui 0.56.0: your messages show their markdown and long pastes go as files.
- The docs in the image, for the codeflower-help skill, are those of 0.53.3's release.

## v0.53.3

*2026-12-19*

- Claude chats run the Claude ACP adapter 0.118.1 with Claude Code 2.1.347 (Agent SDK 0.3.347). A fresh chat shows the model it really runs on, a Write's approval shows the file's old text, and a model switch made just as a turn starts is no longer ignored. Read-only and accept-edits Bash commands with `$`, brackets, comments or newlines now ask before running.
- Codex chats run codex-acp 2.16.1 with Codex 0.178.0. A reopened chat keeps its model, reasoning effort and permissions, and speed is one choice that includes Ultrafast.
- Copilot chats run GitHub Copilot CLI 1.0.129. It loads project skills from `.copilot/skills` and MCP servers from `.copilot/mcp-config.json` in trusted workspaces, and switches to an available model when yours is retired.
- Antigravity chats run Antigravity CLI 1.6.1. A chat reopened in another folder runs its commands there, and attachments survive a switch to a model that cannot read them.
- The docs in the image, for the codeflower-help skill, are those of 0.53.2's release.

## v0.53.2

*2026-12-18*

- Audits use codeflower-audit 0.5.1: the agent gives you the exact commands to push a sealed audit to GitHub.
- A new pipeline's `.gitignore` no longer hides its reference values (`expected/reference/results/`), which a sealed audit has to include.
- The docs in the image, for the codeflower-help skill, are those of 0.53.1's release.

## v0.53.1

*2026-12-18*

- The chat page is ui 0.55.1: questions from agents show their markdown.
- The docs in the image, for the codeflower-help skill, are those of 0.53.0's release.

## v0.53.0

*2026-12-17*

- New agent: Pi 1.10.0 (pi.dev), through its community ACP adapter pi-acp 0.0.36. Give it an API key for a provider it knows, which the app keeps outside the sandbox, or an endpoint of your own; pi's own sign-ins work in its terminal. `codeflower tui` opens pi's terminal UI.
- Pi packages are Pi's plugins: add a pinned npm, GitHub, git or local package in Plugins…, and the sandbox fetches it with pi's installer, install scripts off. Packages you or the agent install with `pi install` stay and show in Plugins… read-only. A repository's own pi settings and extensions load only after you trust the workspace once, when a chat asks.
- `codeflower task` checks the work each time the agent stops: a fresh session of the same agent looks at the results against the task and sends the agent back with what is missing, until it finds the task done or the rounds run out. A task ends as impossible only when the agent says so and the check agrees.
- The agent can answer questions about code flower itself: the image holds these docs, and the codeflower-help skill has the agent answer from them, with links to the pages.
- Stop ends a turn even when the agent does not: 15 seconds after a Stop it has not followed, the chat takes messages again.
- The Export check is quick on large or older workspaces, says when the code part is too big and why, and flags `data/` or `results/` folders below the top.
- Antigravity 1.5.31's Google sign-in is found again; 0.52.0 took a signed-in project for signed out.
- ui 0.55.0.

## v0.52.0

*2026-12-17*

- The image no longer contains any agent, so it is about 0.9 GB to download instead of 1.5 GB, and updating an agent no longer downloads the whole runtime again. It pins each agent's version, and `codeflower-agents` installs them, unmodified, into the agent store the app mounts. With plain Docker, mount a volume at `/opt/codeflower/agent-store` and run `codeflower-agents install`.
- New agent: GitHub Copilot CLI 1.0.127. It signs in with a GitHub device code in a terminal and restarts by itself once signed in. It shows its plan's quota and takes messages while it works. `codeflower tui` opens its terminal UI.
- Codex runs in Full access only. Its other modes run commands in a sandbox of their own, where code flower's commands failed.
- Chats can work side by side: `codeflower-chat who` lists the other chats, what they run and which files they edited, and `codeflower-chat send` asks one of them something. A chat that is working gets the message during its turn if its agent can take it. Otherwise you choose whether to wake it, give it with your next message there, or skip it. When two chats edit the same file, the later one is told.
- The Export check action gets a project ready to move to another computer: it checks where the files are, moves stray ones, and writes `EXPORT.md`, which says how to rerun the project and how to get back what an export leaves out. Agents now keep code in `scripts/`, data in `data/` and small tables in `results/`. An imported project's `IMPORTED.md` is the first thing the agent reads, and `codeflower-env-restore` rebuilds its environments from the recipe.
- storyteller 0.9.1 and ui 0.54.0.

## v0.51.0

*2026-12-15*

- Claude Code moves to Agent SDK 0.3.341 (Claude Code 2.1.341, ACP adapter 0.117.1). A message you send now while Claude works no longer cuts its reply off: Claude reads it at its next step, and a command it is running still moves to the background so it reads the message at once. Auto mode asks you about an action it cannot check instead of refusing it, a forked chat starts in its source chat's permission mode, and a refused request or API key is reported as such instead of as a sign-out. `/clear` is refused, and plan approval no longer offers to clear the context. In the accept-edits mode, Claude now asks before `mv`.
- Codex moves to 0.177.4 (ACP adapter 2.15.0): Ultrafast mode, quota meters labelled by their window, and more reliable resuming and sign-in.
- Antigravity moves to 1.5.31: chats no longer hang when the sign-in is renewed, `/usage` shows context and quota, and each model family starts at its own default effort.
- While you have a chat's browser, the agent's connection to it is closed until you hand it back. On an isolated network, when the agent hands you the browser and captchas cannot load there, it says so and asks you to add `@captcha` to the allowlist.

## v0.50.0

*2026-12-15*

- Antigravity is a fifth agent: Google's Gemini models, signed in with a personal Google account in the sandbox or with a Gemini API key that the app keeps outside it. Its CLI is not in the image (Google's terms do not allow passing it on): the app downloads release 1.5.30 for your machine, checks it and mounts it in, as it does for Claude Code. Its telemetry is off unless the config allows it.
- The sign-in dialog offers only the Antigravity sign-in that works in the sandbox.
- Roots, `codeflower-show`, `codeflower-chat`, jobs, watches and uploads know which Antigravity chat runs them.
- Reports and audits come with storyteller 0.9.0 and codeflower-audit 0.5.0.

## v0.49.0

*2026-12-14*

- API keys from the app's config stay outside the sandbox: Claude Code, Codex, OpenCode and DeepSeek Harness get only a placeholder, worthless outside the run, and call their provider through the app, which adds the real key. Text that takes the agent over (prompt injection) can no longer read the key and send it out.
- OpenCode takes a key from the config for the provider you name, or an OpenAI-compatible endpoint of your own; DeepSeek Harness can also use an endpoint of your own, with its models listed from it.
- `claude`, `codex` and `opencode` typed in the chat's shell terminal use the same key through the app.
- A placeholder left in a project by an earlier run is removed when the config no longer has a key for that agent.
- A task sent as `/goal` no longer keeps Claude Code pursuing the goal during the wrap-up turn.
- Agents check the project's environments before installing, and no longer create a conda environment over one another chat may use.
- The chat page has the changes of ui 0.53.0.

## v0.48.1

*2026-12-10*

- Reports can show math, with storyteller 0.8.0.
- Audits use codeflower-audit 0.4.1, which accepts reports with math.
- The chat page has the changes of ui 0.52.1: links to a section of a report scroll to it.

## v0.48.0

*2026-12-08*

- A reproducible pipeline can list inputs that only a person can download (behind a bot check, a sign-in or an access agreement), with the page and the steps to get each. They are never packed; the archive says how to get them, and `codeflower-repro test --data FOLDER` takes them from a folder after checking their checksums.
- `codeflower-repro freeze` keeps a copy of every `values.json` a pipeline writes, so the archive carries the reproduced values themselves.
- Audits use codeflower-audit 0.4.0: recorded values come from the pipeline, and a sealed audit says how to rerun it.
- The chat page has the changes of ui 0.52.0.

## v0.47.1

*2026-12-08*

- Claude Code: Claude ACP adapter 0.115.1 (Agent SDK 0.3.337). You can edit a sent message and rewind the same session, use `/plugin`, and the command list shows only the commands that work in the chat. Chats follow the permission mode Claude Code reports, and a session no longer starts silently when Claude Code skipped an invalid settings file: it tells you which file to fix.
- Codex: Codex ACP adapter 2.13.0 with Codex 0.172.0. Editing a message rewinds the session in place, chats get their title during the first turn, messages between subagents and their parents are shown, MCP tool calls have clearer titles and permission prompts, and spend-limit and provider errors are reported as soon as they arrive.
- Updated base images.

## v0.47.0

*2026-12-01*

- Files you attach in the chat land in `attachments/` in the workspace, and the agent opens them before it answers.
- Agents can ask you for files with `codeflower-upload`, e.g. a paper or dataset whose site blocks downloads from the sandbox (a bot check, a login, a licence), or data only on your computer. You choose the files in a dialog in the chat; the agent gets their paths.
- The page shows attachments (ui 0.51.0).

## v0.46.0

*2026-11-27*

- Orchestrators come as pairs with an executor chat of their own, which works in its own folder with a short prompt for executors, one step at a time, and asks about anything a step leaves open. Orchestrators attached to an existing chat are disconnected. See [Sensitive data and orchestrators](/guides/orchestrator/).
- The orchestrator checks every step: each reply carries the commands' outcome and exit code (never their output), a count of what the step did, the scripts it wrote, which the orchestrator can read, and the files it showed. A figure or report shown during a step asks you to share it, and the orchestrator waits for your answer.
- A message you send the orchestrator while the executor works reaches it after the current step, not at the end of its turn.
- The orchestrator writes reports and keeps its plan and decisions in Roots, seeing only the ideas it started; the executor builds the report and rechecks its claims against the data, as it does for an answer that concludes an analysis.
- DeepSeek Harness runs with full access, as Codex does: the sandbox is the boundary.
- The page shows orchestrated pairs (ui 0.50.0).

## v0.45.0

*2026-11-27*

- Orchestrators: a Claude Code chat can direct another chat of the project that runs on a model you may send your data to, and check its work without seeing the data. It asks that chat to do things and gets back its final message and the commands it ran, answers its questions (`codeflower-orchestrator ask`), lists the names of the files it works with, and sees the figures and reports you allow. Both are told what they may send. See [Sensitive data and orchestrators](/guides/orchestrator/).
- The page shows orchestrators (ui 0.49.0).

## v0.44.0

*2026-11-27*

- `codeflower-watch start` takes `--fail match:REGEX`, so a watch ends as failed as soon as the output shows a failure, and `--pid PID`, so it ends when a process does, with one last run for the output. Several words after `--` stay one command and its arguments, `start` prints the exact line it runs, and a first run that says the command is wrong (usage error, file not found) does not start the watch.
- Claude Code may run a background command for up to 7 days (unless you set `BASH_MAX_TIMEOUT_MS` yourself), so agents run long pipelines in the background and hear when they end, rather than with `nohup`.
- Stop on a running Claude Code subagent stops it.
- A message you send while a stopped turn is still winding down is sent once it ended, rather than waiting in a paused queue.
- Paper audits use codeflower-audit 0.3.0 (a review before sealing, and the report sealed as a PDF) and storyteller 0.7.1; the chat page has the changes of ui 0.48.0.

## v0.43.2

*2026-11-25*

- The chat page the sandbox serves has the changes of ui 0.47.0: a Roots button in the chat's header.

## v0.43.1

*2026-11-25*

- Paper audits use codeflower-audit 0.2.0: each result that did not reproduce says what differs from the paper and why, first in the report, and the agent reads other audits of the paper only after you reviewed its own outcomes.
- The chat page the sandbox serves has the changes of ui 0.46.1.

## v0.43.0

*2026-11-25*

- **Watches**: to wait for something (a pull request merged, a result file written, a server up), agents start a watch with `codeflower-watch` and end their turn. The sandbox runs its command every so often until the condition holds, then tells the chat, also with no window connected. A watch started for an idea in Roots blocks it until the condition holds.
- *Send now* with Claude Code no longer stops a command it is running: the command moves to the background and goes on, and Claude stops it only if your message asks for that.
- A new chat action, *Update Roots map*, brings the project's map of ideas up to date with the chat's work.
- DeepSeek Harness 0.2.2-rc.5, on Node 24: its reasoning effort is a setting of its own, and chats started on 0.1 continue with their full context. Models on an OpenAI-compatible endpoint keep the earlier default limits (256K context, 32K output).
- The chat page the sandbox serves has the changes of ui 0.46.0.

:::caution
A DeepSeek Harness chat continued in this release opens read-only, with an error, in an older sandbox image.
:::

## v0.42.0

*2026-11-25*

- **Paper audits**: the image has `codeflower-audit` 0.1.0 and its skill. A sandbox started with `--audit DOI` audits that paper, and *Audit a paper* joins the chat actions. A sealed audit keeps the chat's transcript and the plan kept in Roots.
- **Fork a chat**, all of it or from before one of your messages, to try another way. A whole Claude or Codex chat is forked by the agent itself; otherwise the new chat gets the earlier history with its first message.
- Agents can work with the project's other chats through `codeflower-chat`: read any chat's history, and fork a chat or start a new one (on any agent) once you allow it.
- Roots: `codeflower-roots todos` lists what is left across the map, and `codeflower-roots open` shows you the map next to the chat. Ideas name the OpenCode, DeepSeek Harness and subagent chats that worked on them.
- Agents now see the codeflower-batch-jobs skill, which the image had but did not offer them.
- The chat page the sandbox serves has the changes of ui 0.45.0, and reports can use storyteller 0.7.0's scorecard and idea map.

## v0.41.0

*2026-11-25*

- **Roots**, a map of the project's ideas: agents record each line of work in the workspace's `roots/` folder with `codeflower-roots`, with what it builds on, its todos, its files and its conclusion, so several chats and subagents keep track of each other. Your comments on an idea reach the chat working on it.
- Claude Code: Claude ACP adapter 0.110.1 (Agent SDK 0.3.330), with Fable 5.2 (1M context) as the default Fable model, effort and fast mode in the chat settings, and the output of Bash commands while they run.
- Codex 0.171.0 with its ACP adapter 2.11.0: GPT-6.1 Terra and GPT-6.2 Sol and Astra (Sol is the default), each with its own reasoning efforts; subagents and plans show live.
- OpenCode 1.19.6: chats with many images no longer fail with oversized requests.
- Asking to submit a batch job lists its resources a line each, and for an array how many tasks run and how many at once.
- The chat page the sandbox serves has the changes of ui 0.44.0.

:::caution
New Claude chats now start in Auto mode, the adapter's new default. Pick another mode in the chat's settings if you want to approve more of what the agent does.
:::

## v0.40.1

*2026-11-24*

- Reports use storyteller 0.6.5.

## v0.40.0

*2026-11-23*

- With a workspace kept outside the project (`workspace_dir`, app 0.45.0), the agent's `codeflower-path` and `codeflower-doctor` give the workspace's real folder on your computer, so the agent tells you where its results are.
- The chat page the sandbox serves has the changes of ui 0.43.0.

## v0.39.0

*2026-11-22*

- New chats start with the mode, model and effort you chose last for that agent in the project, in VS Code and the app alike, where the agent still offers them.
- Each chat keeps its own settings: opened again, also after the sandbox restarted, it gets back its mode, model and effort instead of falling back to the agent's defaults.
- Messages the sandbox sends the agent by itself (a batch job that was submitted or ended, the wrap-up, the browser handed back) carry a title and a summary, so the chat shows them apart from yours.
- The agent is told when batch jobs are worth their cost: to keep small work in its own sandbox, to group small pieces into array tasks that run for at least half an hour, and that work limited by reading and writing files does not get faster with more tasks on a shared filesystem.
- The chat page the sandbox serves has the changes of ui 0.42.0.

## v0.38.0

*2026-11-21*

- A chat can be taken over from another sandbox: when a window of another sandbox asks for a chat open here, this sandbox lets go of it once the chat is idle (no turn, background work, question or batch job running), and the chat's windows here are told.
- A chat no window has open lets go about a minute after it went idle, so another sandbox can open it without waiting for this one to stop.
- Codex's remaining quota shown under the chat now updates after every turn, also after a turn that failed because it hit the limit, and after a turn typed in Codex's terminal UI.
- The chat page the sandbox serves has the changes of ui 0.41.0.

## v0.37.0

*2026-11-20*

:::caution
Agents no longer find or use scheduler commands (`sbatch`, `qsub`) that a site mounted into the sandbox. Batch jobs now go through the app, which runs each one in a sandbox: turn them on in the app's config (`jobs.scheduler`). See [Batch jobs](/guides/batch-jobs/).
:::

- When the app has batch jobs on, the agent submits them with `codeflower-job`, and follows, waits for and cancels them. Unless the config says otherwise, you are asked in the chat to allow each job first. The chat gets a message when a job ends, and job output opens like a workspace file.
- `codeflower-doctor` reports the jobs' scheduler, approval, defaults, limits and queues, and a new skill tells the agent how to use them.
- The chat page the sandbox serves has the changes of ui 0.40.0.

## v0.36.1

*2026-11-19*

- The chat page the sandbox serves has the changes of ui 0.39.0: click a chat's title to switch to another chat of the sandbox.

## v0.36.0

*2026-11-19*

- The sandbox keeps the choice of the queue's **All together** switch, so all the queued messages of a chat can go in the agent's next turn as one message, also while no window is open.
- Programs in a terminal (your shell, an agent's own terminal UI) follow the terminal's size: `htop`, `less`, `vim` and other full-screen programs no longer keep the size the terminal had when it opened.
- The chat page the sandbox serves has the changes of ui 0.38.0.

## v0.35.1

*2026-11-19*

- The sandbox answers the search of the app's window (Ctrl+K): files by name in the workspace and the mounts, what files say (except in the inputs, whose data can be large), and what its chats say.
- The chat page the sandbox serves has the changes of ui 0.37.0.
- v0.35.0 was tagged but never published; use v0.35.1.

## v0.34.0

*2026-11-18*

- `codeflower-doctor` reports whether batch jobs can be submitted from the sandbox: which scheduler commands (`sbatch`, `qsub`, `bsub`, `condor_submit`) the site has made available, and for Slurm whether the controller answers and how many of your jobs are queued. It reminds the agent that jobs run outside the sandbox with your account's access, so they need host paths and the cluster's own software, and that it should ask you before submitting any.
- The chat page the sandbox serves has the changes of ui 0.36.0.

## v0.33.2

*2026-11-18*

- Has storyteller 0.6.4: long paths and error messages wrap in reports, and prose is justified in wide columns.
- The chat page the sandbox serves has the changes of ui 0.35.0.

## v0.33.1

*2026-11-18*

- The chat page the sandbox serves has the changes of ui 0.34.0.

## v0.33.0

*2026-11-18*

- Files the agent shows with `codeflower-show` are listed in the chat's shown files also when no window is connected, so you find them when you open the chat; the agent is told they were noted for later. Every window with the chat open lists them.
- The sandbox reports which versions it runs (the app that started it, its image, its chat page, storyteller and the agents), which the app's window shows in the sandbox's *Manage* tab.
- The chat page the sandbox serves has the changes of ui 0.33.0.

## v0.32.0

*2026-11-17*

- A wrap-up, when the sandbox stops or its batch job ends, asks only the chats whose agent or a subagent is working; idle chats are left alone, and with none working the sandbox stops at once.
- The worker prints its links as a table, each alone on its line, so a terminal's Ctrl+click takes the whole link.
- The chat page the sandbox serves has the changes of ui 0.32.0: times on prompts and turns, and day separators.

## v0.31.2

*2026-11-17*

- The chat page the sandbox serves has the changes of ui 0.31.1.

## v0.31.1

*2026-11-17*

- The chat page the sandbox serves has the changes of ui 0.31.0: a *Shown files* menu in the header.

## v0.31.0

*2026-11-16*

- The agent can package an analysis as a reproducible pipeline: the chat action *Reproducible pipeline* builds a Snakemake workflow with pinned packages, the data bundled or with download links, seeded random steps and the expected results, tests the packed archive, and hands it over for `codeflower reproduce`. See [Reproducible pipelines](/guides/reproducible-pipelines/).
- Snakemake is in the image.
- The chat page shows reports interactive in the file's own tab (ui 0.30.0), and the report skill describes it (storyteller 0.6.3).

## v0.30.1

*2026-11-15*

- The chat page the sandbox serves has the changes of ui 0.29.0, and reports and decks use storyteller 0.6.2, which saves the order of moved parts.

## v0.30.0

*2026-11-15*

- More command-line tools in the sandbox, which agents and your shells could not install without root: jq, less, file, xxd, wget, rsync, tree, ncdu, sqlite3, bc, time, pigz, GNU parallel, tmux, htop, lsof, strace, the editors nano and vim (`vi`, `vim`), and ping, dig and nc to see why a host is out of reach in an isolated sandbox.
- The system libraries common R packages need come with the image (HDF5, GLPK, GSL, cairo, udunits, SQLite and PostgreSQL clients), so packages such as hdf5r (for Seurat), igraph and units install.

## v0.29.0

*2026-11-15*

- Each chat can have its own browser, a Chromium in the sandbox: the agent uses it (`codeflower-browser`) to check web apps it serves and pages that need a real browser, and you can watch it and take it over. When a page needs a password, a two-factor code or a captcha, the agent hands the browser to you instead of asking for your credentials. Logins stay in the chat's browser until the chat is deleted. The browser is downloaded on its first use in a project (about 115 MB); in an isolated sandbox that needs the `github` preset, or the agent asks you for the file.
- Icons from Servier's slide kits: importing a kit (.pptx), or the zip of all kits, gives one SVG icon per drawing, named after its label, instead of only the kit's pictures. These icons go into slide decks as shapes you can edit and recolour.
- Files the agent shows open in the chat they come from, in a window that has it open, even when another chat or window is in front.
- The chat page served with `--server` is ui 0.28.0, and reports use storyteller 0.6.1.

## v0.28.2

*2026-11-15*

- The chat page served with `--server` is ui 0.27.0.

## v0.28.1

*2026-11-14*

- The chat page served with `--server` is ui 0.26.0.

## v0.28.0

*2026-11-13*

- The sandbox reports a chat as working while its agent runs a background command or subagent, also after the turn that started it ended. You can still send such a chat a message.
- The chat page served with `--server` is ui 0.25.0.

## v0.27.1

*2026-11-13*

- The chat page served with `--server` is ui 0.24.0.

## v0.27.0

*2026-11-13*

- The bridge keeps each chat's queued prompts and sends them one per turn, also while no window is open, so every window shows and changes the same queue. A turn that does not end normally pauses the queue until a window resumes it. The queue outlives windows and agent restarts.
- The chat page served with `--server` is ui 0.23.0.

## v0.26.0

*2026-11-13*

- Claude Code's turn ends when its answer is done, even while subagents it started in the background still run, so the chat no longer shows working all that time. Their permission requests come afterwards, and the chat takes messages meanwhile.
- When a chat opens, the bridge sends every file the agent showed in it, so windows list them all without scrolling back.
- The chat page served with `--server` is ui 0.22.0.

## v0.25.0

*2026-11-12*

- The bridge tells the windows which commands each chat's agent runs, and lets them watch a command's output live, read-only. Claude Code's foreground commands run through `codeflower-cmd` to show their output (unless you set `CLAUDE_CODE_SHELL_PREFIX` yourself); its background commands and Codex's commands stream their output too.
- A window that opens a chat while Claude Code runs background tasks sees them.
- Subagents that were still running end with their chat when the agent lets go of it, instead of showing as running for good.
- A chat's title no longer takes the note windows add to a message sent while the agent works.
- The image has storyteller 0.6.0, and the chat page served with `--server` is ui 0.21.0.

## v0.24.0

*2026-11-11*

- When Claude Code carries on by itself, for example after a background command it was waiting for finishes, the chat shows it as working, also in a window that reconnects.
- A chat whose Claude Code process ended, for example out of memory on a cluster node, resumes with its settings at your next message, instead of failing every prompt. The turn that was running says what happened.
- When Codex's server ends by itself, Codex restarts and its chats resume.
- A sandbox says what it is doing while it starts (creating the Python environment, installing storyteller, describing the input data, starting the bridge).
- The chat page served with `--server` is ui 0.20.0.

## v0.23.3

*2026-11-05*

- storyteller 0.5.0: agents build slides you can edit in PowerPoint, with native charts, diagrams and SVG figures.

## v0.23.2

*2026-11-05*

- A message sent from a window just as Claude Code's terminal UI moved to another session (`/resume`, `/clear`) is answered in the chat, instead of being typed into the other session and cancelled.

## v0.23.1

*2026-11-05*

- The page the sandbox serves with `--server` takes ui 0.19.1: what you are writing in a chat stays there as you switch views and chats.

## v0.23.0

*2026-11-05*

- Agents can make PowerPoint slide decks with storyteller 0.4.0, in code flower's look or your own template, and you watch the slides appear beside the chat. The image includes LibreOffice to draw them, which makes it about 300 MB larger.
- The page the sandbox serves with `--server` takes ui 0.19.0: printing reports, downloading a deck's slides, and stepping through the files shown beside a chat.

## v0.22.1

*2026-11-04*

- The page the sandbox serves with `--server` takes ui 0.18.0: a *New chat* dialog to choose the agent and a title, and pinned models for OpenAI-compatible endpoints.

## v0.22.0

*2026-11-04*

- Every agent of the image runs in one sandbox, side by side; each chat is one agent's, and an agent that cannot start (Claude Code without its download) is shown as unavailable while the others run.
- R 4.5 is installed, with ggplot2, ragg, svglite, patchwork, renv, pak, BiocManager and remotes. Packages you install go to the project's R library; `codeflower-env-export` records it as an renv lockfile ([Inside the sandbox](/guides/inside-the-sandbox/)).
- Before the first figure, the agent asks which plotting library you want (matplotlib, seaborn, Plotly, ggplot2…).
- The agent works as a general assistant: on a greeting it looks at what you mounted, says what it probably is, and offers next steps (analysis, coding or troubleshooting) instead of proposing a workflow you did not ask for.
- The chat page can open a terminal into the sandbox.
- For DeepSeek Harness with an OpenAI-compatible endpoint, sign-in can test the endpoint and the key, list the endpoint's models with their context windows and abilities, and edit what was saved.
- The chat page served with `--server` takes ui 0.17.0.

## v0.21.0

*2026-11-03*

- With OpenCode, each mode (build, plan) keeps its own model: switching modes switches to that mode's model, and new chats start on build's. OpenCode's terminal UI uses the same choices from the sandbox's next start ([Chatting](/guides/chatting/)).
- OpenCode offers OpenCode Zen's free models again (`"disabled_providers": ["opencode"]` in `opencode.jsonc` turns them off), and counts keys saved with `opencode auth login` as signed in.
- With DeepSeek Harness, new chats start on the model you chose last in the project, or, with only an OpenAI-compatible endpoint, on its first model, instead of failing on DeepSeek's without a DeepSeek key.
- DeepSeek Harness's commands that exit with an error show as failed, and its file and search tools name the file or what they search for.
- Codex runs with its newer subagents (multi-agent v2).
- A stopped OpenCode turn no longer resets the chat's context size.
- The chat page served with `--server` takes ui 0.16.0.

## v0.20.2

*2026-11-02*

- Tasks that need a sign-in tell you to sign in with `codeflower sandbox` (app 0.25.0), the new name of `codeflower interactive`.

## v0.20.1

*2026-11-02*

- The chat page served with `--server` folds turns to their answers with the eye button (ui 0.15.0).

## v0.20.0

*2026-11-02*

- At the end of `codeflower tui`, the sandbox finds the chat the agent's terminal UI used (Claude Code, Codex or OpenCode), so the app can say how to open it again.

## v0.19.0

*2026-11-02*

- Subagents run in chats of their own: Claude Code's and Codex's subagents no longer show their work in the chat that started them, and each one's chat is recorded beside it, opened only when you ask, and deleted with it. Their permission requests and questions come to the chat you work in.
- The default model of Claude Code's subagents, and the model and effort of Codex's, can be set per project from the chat's **More** menu; Codex takes them at its next start. OpenCode and DeepSeek Harness keep showing subagents as tool calls for now.
- The page comes from ui 0.14.0.

## v0.18.0

*2026-11-02*

- Chats can be opened in the agent's own terminal UI with [`codeflower attach`](/guides/terminal-ui/): OpenCode and Codex share the chat live with the page and VS Code, and Claude Code takes it over while its terminal UI runs, with the page following along. Files the agent shows come as links that open beside the chat in your browser; `codeflower-open FILE` gives one yourself.
- Agents know where the mounted folders are on your computer: `codeflower-path` translates paths either way, so they understand paths from your notes, sample sheets and data files, and tell you where results are on your computer.
- Claude Code writes its plans to `plans/` in the workspace, and the plan it asks to approve opens beside the chat, to read and edit before you answer.
- Images in chats are thumbnails the sandbox draws, including microscopy TIFFs, which previews now show too.
- Long chats open with their newest messages and load earlier ones as you scroll up.
- The worker's start message gives a link that connects VS Code on the same computer, or over Remote-SSH, in one click.
- Files in the project's private state stay hidden when the project folder is reached through a link.
- The page comes from ui 0.13.0.

## v0.17.0

*2026-11-01*

- Agents get the [Single-cell best practices](https://www.sc-best-practices.org/) book as a skill: every chapter with its references, to look up and cite when analysing single-cell or spatial omics data.
- The page comes from ui 0.12.0.

## v0.16.0

*2026-11-01*

:::caution
Update the VS Code extension to 0.13.0 as well: older extensions cannot connect to sandboxes from this release, which use TLS.
:::

- Sandboxes serve TLS with a certificate the app makes for each start, and their `codeflower://` line carries its fingerprint, which VS Code and the app check.
- The page `--server` serves takes its key as a bearer token instead of a cookie, and says on start that it is plain HTTP, meant for a TLS [reverse proxy](/guides/sandbox-run-task/#a-browser-directly) or `ssh -L`.
- The page comes from ui 0.11.0.

## v0.15.1

*2026-11-01*

- Maintenance release: the page `--server` serves comes from ui 0.10.0.

## v0.15.0

*2026-11-01*

- The agent's own plugins (Claude Code first), from the app's config and the chat's *Plugins…*: kept in the project and active after the agent restarts.
- The chat page served with `--server` comes from ui 0.9.0.

## v0.14.1

*2026-11-01*

- Maintenance release.

## v0.14.0

*2026-11-01*

The first release documented on this site. For earlier changes, see the [repository's history](https://github.com/lutrarutra/codeflower-sandbox/releases).
