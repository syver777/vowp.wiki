# Merge queue and Work → Production

![Delivery: one merge queue rebases, runs repository checks, scans for secrets and fast-forwards main; promotion runs guards, banks the live version, diffs, waits for your approval, deploys, probes and records a rollback](images/vowp-delivery.png)

A job is done when its gates pass with recorded evidence, not when an agent says so. One merge runs at a
time per project: rebase onto `main`, run the repository checks, scan the diff for secrets,
fast-forward and push. A conflict becomes a merge job in the same worktree. Shipping is a separate step:
`vowp promote` runs guards, snapshots what is live, checks the diff is exactly the intended change,
waits for your approval in the inbox, deploys, probes and records the rollback command.

---

[← Secrets](Secrets)  ·  [Explainer video →](Explainer-Video)
