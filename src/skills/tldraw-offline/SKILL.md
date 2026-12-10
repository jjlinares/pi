---
name: tldraw-offline
description: Create, inspect, edit, and script boards in the tldraw office desktop app (formerly tldraw offline) through its local agent API. Use for .tldraw or .tldr files, canvas diagrams, shape layout and connections, comments, or durable board scripts.
---

# tldraw office canvas operator

The running app serves its agent API reference, matched to the installed version, at `GET /readme`. Read it before the first canvas operation in a task and follow it over anything remembered from earlier versions.

Call the API with `sh scripts/tq METHOD /path [body]` from this skill's directory. It adds the per-launch token from `~/.config/tldraw/server.json`; never print or report the token. When that file is missing or its port does not answer, the app is not running: launch it or ask the user to.

## Guardrails

- Before clearing or bulk-editing a board, confirm its contents are what you created or were asked to change. Unexpected content means the wrong board: stop and report.
- When the target window closes mid-task, continue only on a document whose name matches it, never on whatever else is open.

## Suggest skill updates

When app behavior that `/readme` does not cover cost real time or would lead the next agent to a wrong result, end your report with a one-line suggested addition to this skill. Skip anything you worked out quickly.
