# Secrets

![Secrets: set through a hidden prompt or a one-time loopback page, stored in a vault, injected into a worker by name; the model only sees the name and last four characters](images/vowp-secrets.png)

You enter a value through a hidden prompt (`vowp secret set NAME`) or a one-time page on `127.0.0.1`
that expires in ten minutes (`vowp secret request NAME`). The database stores only the name and last
four characters. A worker gets the value injected by **name** through its harness's `env_pass` list;
the model sees `NAME saved, ends in …4f2a`. Values are redacted from the snapshot, session events,
capsules and reports, blocked by the `secret_scan` gate and the merge queue, and never backed up. The
honest limit is stated [below](Secrets#secrets-honestly).


## Secrets, honestly

VOWP refers to a secret by **name** only. `secret set NAME` reads the value from a hidden prompt;
`secret request NAME` opens a one-time page on `127.0.0.1` with a ten-minute expiry and returns only a
name, URL and expiry. The AI sees `NAME saved, ends in …last4`, never the value.

- **Vault-user mode** stores files under the separate `vowp-vault` user when sudo can create it.
- **Basic mode** stores them under `~/.vowp/secrets/` owned by the runtime user at mode 0600. Basic
  mode does not separate the value from the agent's user; the harness runs as that same user.
- Injection is by name through a harness's `env_pass` list. The promoter does not add a secret
  environment to deploy commands in this build.
- Exact-value redaction covers session-service and remote-ingest events, the snapshot, capsules and
  the finished report and run mirror. It does **not** cover the supervisor log, gate command evidence,
  ledger rows, the switch turn path or the `session watch` importer in this build, so a command that
  prints a secret can still persist it there.
- **The honest limit:** any agent that can run arbitrary code inside a process that holds a secret can
  print it. Vault mode keeps the files out of the runtime user's direct readable tree, but the helper
  that reads them is a broad trust boundary. Neither mode encrypts the store at rest. Harness logins
  stay under the harness's own control, and a secret pasted into a chat is already in the model
  provider's transcript — rotate it and use the safe path. Secrets are never included in a backup.

The [security model](https://github.com/syver777/vowp/blob/main/docs/security.md) states the full coverage and the remaining gaps.

---

[← Long-horizon work](Long-Horizon-Work)  ·  [Merge queue and Work → Production →](Delivery)
