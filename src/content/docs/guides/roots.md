---
title: Roots
description: The project's map of ideas, which the agents keep up to date as they work and you steer from.
---

**Roots** is the project's map of ideas: what was tried, what is being worked on, what is waiting and what came of
it. The agents keep it up to date as they work, in every chat of the sandbox, so a new chat, another agent or you a
week later can see where the analysis stands without reading every chat.

## Opening it

- **App window:** the **Roots** button in the sidebar opens the map in a tab.
- **VS Code:** the command *Roots: map of ideas*, or the button next to a connected sandbox in the code flower view.
  Each sandbox gets its own tab, titled *Roots: SANDBOX*.
- **Any chat:** the button in the chat's header, *Show the sandbox's map of ideas*.

An agent can also open it for you, at the idea it is talking about.

## What an idea holds

Each idea is a card in the map, drawn below the ideas it builds on. An idea that builds on nothing starts from the
data. A card holds:

- its **title** and **status**
- **todos**, the steps left, with a count of those done
- **needs**: what the idea waits for. A need is another idea, a condition in words (such as *the sequencing core
  sends the second batch*), or a [watch](/guides/chatting/#waiting-for-something)
- **files** it produced: figures, scripts, reports
- the **chats** that worked on it
- a **conclusion** in Markdown, once it is done or dropped
- **comments**, yours and the agent's answers

| Status  | Means                                               |
| ------- | --------------------------------------------------- |
| idea    | for later: noted, not started                       |
| active  | being worked on (a new idea starts here)            |
| blocked | a need is not met yet, so the work waits            |
| done    | finished, with its conclusion                       |
| dropped | given up, with the reason in its conclusion         |

## How the agents keep it

Every agent in the sandbox is told to look at the map before it starts an analysis, and to add to it as it goes: a
new idea for a follow-up or an alternative, todos as it plans, files as it makes them, a conclusion when it
finishes. That is also how one chat hands work to another: the next chat finds the open ideas and their todos.

To have a chat bring the map up to date now, queue the action *Update Roots map*.

The [orchestrator](/guides/orchestrator/) keeps the map too, limited to its own ideas. Its **Roots** access switch
turns that off.

## What you can do in the map

- **Set an idea's status**, for example drop an idea you do not want pursued.
- **Check off** todos, and needs written as conditions.
- **Comment** on an idea. Your comment goes to the idea's latest chat as a notice (comments made within a few
  seconds of each other go together), and the agent answers on the idea. A ✎ on the card counts the comments not
  answered yet.
- **Open** the idea's chats, files, and the output of a watch it waits for.
- **Start a new chat on this idea**: the chat opens with a first message about the idea, ready for you to edit and
  send.

To find your way in a large map, filter by status, search with **Find** (Ctrl+F, ⌘F on a Mac), zoom, pan, and
**Fit** to see it all.

Titles, what an idea builds on, and adding or removing ideas and todos are the agent's: ask in a chat, or comment on
the idea.

## Watches and blocked ideas

When an agent starts a watch for an idea, the watch becomes one of the idea's needs, and an active idea turns
blocked. The card shows the eye icon and what it waits for. When the watch ends with its condition met, and the
idea's other needs are met too, the idea is active again. Click the need to open the watch's output.

## Where it is kept

The map is plain Markdown files in the project's workspace, one per idea, in `roots/` (for example
`roots/003-batch-correction.md`). It belongs to the project, so it is kept when the sandbox stops and is there
again when you [continue the project](/guides/projects-and-folders/#starting-a-project-again). The view updates
within a few seconds of an agent's change.
