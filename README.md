# assh — ssh that can't hang

[![test](https://github.com/abeitnl/assh/actions/workflows/test.yml/badge.svg)](https://github.com/abeitnl/assh/actions/workflows/test.yml) ![license: MIT](https://img.shields.io/badge/license-MIT-blue)

A 40-line wrapper around `ssh` for **unattended callers**: cron jobs, CI, deploy scripts and
AI coding agents. It guarantees a remote command either finishes or fails within a deadline.
It never sits waiting on a prompt that nobody will answer.

```bash
assh web1 'systemctl is-active nginx'
ASSH_TIMEOUT=300 assh db1 'mysqldump --single-transaction app | gzip > /backup/app.sql.gz'
```

## The problem

We run several AI coding agents against our production servers. Plain `ssh` hung them in
four different ways:

| Hang | Cause | assh fix |
|---|---|---|
| `Are you sure you want to continue connecting (yes/no)?` | unknown host key | `StrictHostKeyChecking=accept-new` |
| `password:` / `Enter passphrase` | key not loaded / wrong user | `BatchMode=yes` |
| Interactive shell that never returns | called without a command | a command is required |
| Frozen forever after a network flap | **dead ControlMaster socket** | `ssh -O check`, reset if dead |

The last one is the nasty one. Turning multiplexing off sounds like the fix, but then every
call does a fresh TCP + auth handshake, and a busy automation host gets banned by
fail2ban/CrowdSec. assh keeps multiplexing on and checks that the master is alive first.

Each `ssh` call also runs under `timeout --kill-after`. A process that ignores `SIGTERM`
still gets `SIGKILL`.

## Install

```bash
sudo install -m 0755 assh /usr/local/bin/assh
```

Optional `~/.ssh/config` for multiplexing:

```
Host *
  ControlMaster auto
  ControlPath ~/.ssh/cm-%r@%h:%p
  ControlPersist 10m
```

## Notes

- `accept-new` is trust-on-first-use. New hosts are added; a **changed** key still fails
  hard, as it should.
- No stdin is passed (`-n`), so `cat file | assh host 'cat > file'` writes an **empty**
  file. Use `scp`/`rsync` for transfers and verify with a checksum. We learned this the
  hard way.
- Exit code 124 means the deadline was hit.

MIT licensed.
