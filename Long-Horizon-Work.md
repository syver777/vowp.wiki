# Long-horizon work

![A week on the home: thousands of ticks, merged jobs, fix loops, provider handoffs and a few inbox answers, with crashes, limits and brakes handled automatically](images/vowp-long-horizon.png)

Because the home is always on and nothing important lives only in memory, VOWP can work on one goal
for days:

- **Lid closed?** Sessions and jobs keep running on the VPS.
- **Provider limit?** L6 failover writes a capsule and hands off to the next rung of the profile
  ladder, then probes the limited provider after its reset. It never moves work to an unlisted paid
  provider.
- **Crash or reboot?** The watchdog restarts the supervisor when the heartbeat is older than 180 s, and
  the next tick reconciles runs, jobs and leases.
- **Machine under pressure?** Capacity is measured every tick; a brake stops *new* runs on memory, swap,
  disk or provider pressure and never kills a running job.
- **Recurring work?** Cron and interval schedules create jobs, trigger loops or run commands; missed runs
  collapse to one.
- **Housekeeping?** A nightly `gc --apply` and backups keep the disk bounded without ever deleting
  production, truth, open work or secrets.

You check in from your phone, answer the few inbox items that need a human and come back to merged
work.

---

[← Verify → fix → inbox](Verify-Fix-Loop-and-Inbox)  ·  [Secrets →](Secrets)
