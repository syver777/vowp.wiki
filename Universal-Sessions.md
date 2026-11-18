# Universal sessions

![One session log with user, assistant, tool, capsule, switch and lease events; the harness, machine and surface can all change while the log continues](images/vowp-sessions.png)

A session is one append-only event log owned by the home, not by a harness. The same session can
start in Claude Code, continue in opencode, move from the VPS to your Mac and be picked up from your
phone. A switch writes a **capsule** (a handoff document) into the log, so the next harness or model
starts with the full context. Exactly one surface holds the **write lease**; a takeover moves it and
the old surface keeps following read-only. Sessions export and import as a native bundle or an ASIF
package.

---

[← The always-on home](The-Home)  ·  [Orchestrate on the VPS or locally →](Orchestrate-Anywhere)
