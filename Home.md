# VOWP wiki

**VOWP is a VPS framework for AI agents to work on projects.** It turns one Linux VPS into the
always-on **home** for a fleet of agents: a global database, one database per project, append-only
session logs, a deterministic supervisor, job graphs, loops, cron schedules, measured capacity and a
single merge queue. You talk to it from the apps you already use; the VPS owns the truth.

VOWP is not another agent harness and not a model. It drives the harnesses you already run — Claude
Code, opencode, Codex and other CLI agents — through their documented headless interfaces, keeps
their logins out of the loop, and gives them a shared home, history and delivery process. It is MIT
licensed.

[![VOWP overview](images/vowp-overview.png)](https://github.com/syver777/vowp/blob/main/docs/media/vowp-explainer.mp4)

**▶ [Watch the two-minute explainer](https://github.com/syver777/vowp/blob/main/docs/media/vowp-explainer.mp4)**

## Start here

- [How VOWP works](How-VOWP-Works) — the whole picture in one page
- [The always-on home](The-Home)
- [Universal sessions](Universal-Sessions)
- [Orchestrate on the VPS or locally](Orchestrate-Anywhere)
- [Databases](Databases)
- [Job graph and job nodes](Job-Graph)
- [Verify → fix → inbox](Verify-Fix-Loop-and-Inbox)
- [Long-horizon work](Long-Horizon-Work)
- [Secrets](Secrets)
- [Merge queue and Work → Production](Delivery)
- [Explainer video](Explainer-Video) — the video, the stills and how they are made

## Set up

Paste the setup prompt from the [README](https://github.com/syver777/vowp#set-up-vowp-040) into Claude Code or opencode on the
computer you want to control the home from. The full documentation lives in
[`docs/`](https://github.com/syver777/vowp/tree/main/docs); this wiki is the visual walkthrough.

## What you get

| Capability | What it means |
|---|---|
| **One home on a VPS** | The VPS owns the global DB, one DB per project, every session log, the supervisor and the snapshot. |
| **Interchangeable sessions** | A session is a harness-neutral append-only log. Switch model, harness, machine or surface with a capsule; the history stays. |
| **A built-in session database** | SQLite is the truth for decisions: jobs, gates, runs, costs, leases, capacity, schedules and inbox. Content stays in plain files. |
| **Fleet and worker tracking** | Register executor machines, track workers and see the whole fleet in one snapshot. |
| **Systematic execution** | Jobs form a DAG; deterministic L1–L9 loops keep it moving; cron and interval schedules make the work orderly. |
| **Harness and provider freedom** | Claude Code, opencode, Codex/generic CLI; profile ladders, provider limits and failover. Stock harnesses, no forks. |
| **Any surface** | opencode desktop, Claude app, `vowp chat` or MCP; SSH tunnels and no public port. |
| **Work where the files are** | An outbound Mac or Linux **agent node** can run a local chat or opencode surface and opt-in offloaded jobs; the VPS stays the only home. |
| **Guarded delivery** | Evidence gates, an independent verifier, one merge queue and reversible Work → Production. |

**Vocabulary:** a **machine** is a registered execution host — the VPS home, your Mac, a laptop. A
**job** is one unit of work; when talking about the graph, it is a **job node**. A **slot** is a
concurrency place, and a **window** is a tmux view. The CLI command `vowp node` manages SSH machines;
`vowp agent` manages the local agent node.

---

[How VOWP works →](How-VOWP-Works)
