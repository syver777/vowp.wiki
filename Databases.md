# Databases

![The global database holds the fleet; each project database holds its queue as pending, ready, running, review and done jobs, plus runs, gates, schedules and the inbox](images/vowp-databases.png)

SQLite is the truth for **decisions**; plain files are the truth for **content** (briefs, reports,
logs). The global DB knows the fleet; each project DB knows its own queue — what is pending, ready,
running, in review and done — plus every run, gate result, schedule and inbox item. Projects tick in
fairness order and are isolated: one can be paused or broken while the rest keep running. Kill
everything, restart, and the supervisor reconciles from the databases, the logs and git.

---

[← Orchestrate on the VPS or locally](Orchestrate-Anywhere)  ·  [Job graph and job nodes →](Job-Graph)
