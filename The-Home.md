# The always-on home

![Why a VPS: a laptop sleeps, changes networks and stops its agents; a VPS is always on with one address and one database](images/vowp-why.png)

A laptop sleeps, changes networks and carries local state. A VPS stays on, has one address and one
database. VOWP puts the fleet there and makes it the **home**: the only writer and the single source of
truth. Your Mac, desktop and phone become **control surfaces** — they send commands over key-only SSH
and keep nothing but a cached snapshot.

![The home: control surfaces connect over SSH to one VPS that runs the supervisor, the global DB, one DB per project, the session logs, the snapshot and the workers](images/vowp-home.png)

| On the home (`~/.vowp`) | What it is |
|---|---|
| **Supervisor** | One deterministic process. Ticks every 60 s for every active project, runs loops L1–L9, never "decides to stop". A watchdog restarts it. |
| **Global DB** `vowp.db` | The fleet: project registry, session index, surfaces and leases, machines and workers, capacity, provider limits, the machine inbox and secret *names*. |
| **Project DBs** `projects/<p>/project.db` | One per project: jobs and edges, runs, gate results, loops, schedules, the project inbox, ledger and releases. |
| **Session logs** `sessions/<id>/log.jsonl` | The conversation itself, append-only and harness-neutral, plus blobs, capsules and summaries. |
| **Snapshot** `snapshot.json` | The read model every surface shows, rewritten atomically each tick. |
| **Workers** | Stock harnesses in tmux windows and git worktrees. VOWP drives their documented headless modes and never touches their logins. |

The home opens **no public port**. App servers and the one-time secret page listen on `127.0.0.1` and
are reached through SSH tunnels.

---

[← How VOWP works](How-VOWP-Works)  ·  [Universal sessions →](Universal-Sessions)
