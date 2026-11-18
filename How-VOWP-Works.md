# How VOWP works

[![The whole picture: you steer from any device, the VPS home runs the supervisor, databases, job graphs, the verify/fix loop and the universal session log, and workers or an agent node do the work](images/vowp-overview.png)](https://github.com/syver777/vowp/blob/main/docs/media/vowp-explainer.mp4)

**▶ [Watch the two-minute pixel explainer](https://github.com/syver777/vowp/blob/main/docs/media/vowp-explainer.mp4)** (1080p, with a chiptune soundtrack). Every
picture on this page is a frame of that video; the pictures, the music and the sound effects are made by code in
[`docs/media/src`](https://github.com/syver777/vowp/blob/main/docs/media/README.md), so they can be regenerated when VOWP changes.

In one paragraph: you give VOWP a goal from whatever app you are in. The **home** — an always-on
VPS — stores it in a project database, a planner turns it into a **job graph**, and a deterministic
**supervisor** starts workers (stock Claude Code, opencode or Codex CLI runs) on the ready job nodes,
each in its own git worktree. Every result is checked by **gates** and an independent **verifier**;
a failure gets a bounded **fix loop**, and if two fixes fail the job is parked with an explanation in
your **inbox** while everything else keeps going. Passing work goes through a single **merge queue**.
All of it is written to the home's databases and append-only **session logs**, so the work survives a
closed laptop, a crash or a provider limit and can run for days.


## The nine ideas

1. [The always-on home](The-Home)
2. [Universal sessions](Universal-Sessions)
3. [Orchestrate on the VPS or locally](Orchestrate-Anywhere)
4. [Databases](Databases)
5. [Job graph and job nodes](Job-Graph)
6. [Verify → fix → inbox](Verify-Fix-Loop-and-Inbox)
7. [Long-horizon work](Long-Horizon-Work)
8. [Secrets](Secrets)
9. [Merge queue and Work → Production](Delivery)

---

[← Home](Home)  ·  [The always-on home →](The-Home)
