# Job graph and job nodes

![A job graph: plan, spec, three parallel build and docs jobs run by different workers, then an end-to-end test and the merge into main](images/vowp-graph.png)

A **job node** is one unit of work with a contract: a brief, the paths it **owns**, the jobs it
**needs** and the **gates** that decide when it is done. Edges are `needs`, `verifies`, `fixes`,
`escalates` and `blocks`. The supervisor dispatches only `ready` nodes, by priority then age, after
checking measured capacity, provider limits and ownership locks — no two running jobs may own the same
paths. Each job gets its own worktree and branch `job/<id>`, and only the merge queue writes `main`.

| Worker role | Does |
|---|---|
| `planner` | Turns goals into jobs, reprioritises, reviews reports. |
| `worker` | Builds, tests, writes docs — runs a job from its brief. |
| `verifier` | Independently checks a report, diff and evidence; returns pass or findings. |
| `keeper` | Diagnoses stalls and failures: nudge, restart, replan, park or fail. |

---

[← Databases](Databases)  ·  [Verify → fix → inbox →](Verify-Fix-Loop-and-Inbox)
