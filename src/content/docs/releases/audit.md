---
title: codeflower-audit
description: "Release notes of codeflower-audit, which checks, scores, seals and verifies paper audits."
sidebar:
  order: 7
---

<!-- The ship skill adds an entry for each release, newest first. -->

## v0.5.1

*2026-12-18*

- After sealing, `seal` prints the commands that publish the audit unchanged: a commit of the folder, a new GitHub repository named `cf-audit-` and the DOI, and the `codeflower-audit` topic. The commit includes files a pipeline's `.gitignore` would leave out, which the registry needs to verify the audit.

## v0.5.0

*2026-12-15*

- An audit run in an Antigravity chat records the chat's agent and model and seals its transcript, as in Claude Code and Codex.

## v0.4.1

*2026-12-10*

- Accepts reports written with storyteller 0.8.0.

## v0.4.0

*2026-12-08*

- Every value an audit records comes from its pipeline: a step writes what a result reproduced to `results/<id>/values.json`, and `check`, `score` and `compare` read the values from there instead of from `targets.yaml`. Values typed by hand that differ are an error, and `check --final` compares the values with the copy in the packed pipeline.
- A sealed audit's README says how to rerun it: the command, every input and how to get it (including files to download by hand, with the steps), the environment and what each result needs (seal version 3). `verify` also checks that `pipeline/` is what `pipeline.tar.gz` holds and that every value in `audit.json` is the one the pipeline wrote. Audits sealed with earlier releases still verify.
- The agent adds a file you downloaded for it by hand (behind a bot check, a sign-in or an access agreement) to the pipeline as an input by hand, with the steps to get it.

## v0.3.0

*2026-11-27*

- Before sealing, the agent goes through a review checklist (`codeflower-audit review`, which records it in `audit/pre-seal.yaml`); `check --final` and `seal` refuse an audit whose checklist is missing or older than its `audit.json`, report or archive. `check --final` also checks more: impacts need the alternatives that were rerun, the depth on the scorecard must be one the audit reached, and reported values that do not fit an outcome are warned about.
- A seal now covers the report printed as a PDF (`report/report.pdf`, seal version 2). Audits sealed with earlier releases still verify.
- The report's safety check reads HTML the way a browser does, closing ways a script or link could slip past it.

## v0.2.0

*2026-11-25*

- Every result that did not reproduce as the paper reports it now says what the paper reports, what the audit found, why they differ and the most likely cause (`finding` in `audit.json`). The report starts with these findings, right under the scorecard, each linking to its evidence; the results that reproduced share one table.
- An audit stays blind to other audits of the same paper until its own outcomes are reviewed with you: lookup records only where they are, and `compare` refuses before that. It keeps the outcomes as they were then, so any change made after reading the others shows as a recorded revision. The report has a section on how this audit compares with the others.

## v0.1.0

*2026-11-25*

- First release: `codeflower-audit` checks, scores, seals and verifies paper audits, for the sandbox and the app (`codeflower audit`).
- A sealed audit keeps the plan the auditor kept in Roots (`provenance/roots.json`), checked by `verify`; `seal --no-roots` leaves it out.
