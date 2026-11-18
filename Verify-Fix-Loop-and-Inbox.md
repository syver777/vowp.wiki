# Verify → fix → inbox

![The verify/fix loop: a build fails verification, fix #1 and fix #2 run in the same worktree and fail, the job escalates to a decision and an inbox item explains why with evidence and options](images/vowp-loop.png)

![Animated verify/fix loop](images/vowp-loop.gif)

1. A worker finishes and writes a report. **Gates** run in the job's worktree: the report, commands
   such as `cargo test`, `owns_respected` and `secret_scan`. A gate must *run* the thing — `test -f`
   style checks are rejected.
2. An independent **verifier** reads the brief, diff and evidence and returns pass or concrete findings.
3. On a failure a **fix job** runs in the *same* worktree with every finding at once, then the job goes
   back to gating. This is bounded: `max_attempts` defaults to **2** fix rounds.
4. When both fixes fail, `on_exhausted = escalate` creates a **decision job** and an **inbox item**:
   why it failed, the gate tails, the verifier's findings and your options (answer and retry, replan,
   park, cancel). The same happens when one action repeats three times without new evidence.
5. Only that job and the jobs that need it wait. Every other job and project keeps running. Your answer
   unparks it.

---

[← Job graph and job nodes](Job-Graph)  ·  [Long-horizon work →](Long-Horizon-Work)
