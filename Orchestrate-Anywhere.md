# Orchestrate on the VPS or locally

![Two ways to orchestrate: on the VPS through an SSH tunnel, or on your machine as an outbound agent node; both read and write the same home](images/vowp-orchestrate.png)

- **On the VPS:** the orchestrator runs on the home — an opencode server on `127.0.0.1` or the Claude
  app through VOWP's MCP server. Attach from any device through a tunnel; close the lid and it keeps
  going.
- **On your machine:** enroll your Mac or Linux box as an **agent node**. It dials *out* to the home,
  runs a local chat or opencode surface where your files are, and can take opt-in offloaded jobs that
  return committed work. It has its own harness login and keys; home-only secrets never leave the home.

Either way it is the same session, the same databases and the same inbox, and you can switch between
them per task.

---

[← Universal sessions](Universal-Sessions)  ·  [Databases →](Databases)
