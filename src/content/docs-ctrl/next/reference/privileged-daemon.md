---
title: Privileged Operation Daemon
order: 2
---

Rugix Ctrl can separate its command-line interface from operations that require
root privileges. A privileged `rugix-ctrl daemon` process listens on a Unix
socket, while an unprivileged `rugix-ctrl` process forwards supported typed
operations to it. When Rugix Ctrl itself runs as root, it executes the same
operations directly.

The socket protocol is an internal implementation detail. Integrations should
continue to invoke Rugix Ctrl's command-line interface rather than connect to
the socket directly.

## Configuration

The daemon reads `/etc/rugix/daemon.toml`:

```toml title="/etc/rugix/daemon.toml"
socket-path = "/run/rugix/ctrl.sock"
socket-group = "rugix-daemon"
verification-timeout = 1800
stream-idle-timeout = 300
dangerously-insecure = false

[features]
factory-reset = true
system-commit = true
system-reboot = true
app-lifecycle = true
```

Status queries and system or application installation are available without
feature flags. Additional operation families are disabled by default:

- `factory-reset` permits `rugix-ctrl state reset`.
- `system-commit` permits `rugix-ctrl system commit`.
- `system-reboot` permits explicit reboot commands and explicit update modes
  that request a reboot. It does not prevent a bundle's default post-install
  reboot behavior when `--reboot` is omitted.
- `app-lifecycle` permits starting, stopping, activating, deactivating, rolling
  back, removing, garbage collecting, inspecting device-specific configuration,
  and applying configuration to applications, including with
  `rugix-ctrl apps install --config`, as well as reading their logs.

The daemon applies these checks before invoking the canonical local operation
implementation.

## Effective Policy

Clients can query the policy enforced by the running daemon through Rugix
Ctrl's public command-line interface:

```sh
rugix-ctrl daemon info --json
```

The output reports `dangerouslyInsecure` and the effective state of every
optional operation family. The command queries the running daemon over its Unix
socket, so clients do not need to read or interpret `daemon.toml` themselves.
The socket protocol remains an internal implementation detail.

## Installation Security

An unprivileged caller cannot select its own trust policy by default. The daemon
rejects explicit bundle hashes, explicit root certificates, verification
bypasses, missing-block-index overrides, and compatibility-check bypasses.
Configured certificate roots from `/etc/rugix/ctrl.toml` remain available
because the daemon loads them itself.

Development systems can opt into those overrides:

```toml title="/etc/rugix/daemon.toml"
dangerously-insecure = true
```

This setting only changes daemon admission. A privileged Rugix Ctrl invocation
continues to support the existing command-line overrides directly.

## Resource Limits

The daemon runs operations with its own privileges and memory, so it limits what
clients can ask for. It handles at most 16 connections at once, and each
message on the socket is at most `max-control-frame-size` bytes, 8 MiB by
default and at least 1 KiB. Larger outputs span several messages. For bundles
installed over HTTP, it refuses more than 16 concurrent requests, requests larger
than 16 MiB, more than 100 retries, stall timeouts longer than 10 minutes, and
backoffs longer than 60 seconds. System updates take the update lock only once
their bundle is verified.

Two time limits keep clients from occupying the daemon:

- The bundle's signature must be verified within `verification-timeout`
  seconds, 30 minutes by default. Only the start of the bundle, its signed
  header, must arrive in this time. The header is at most a few hundred KiB, so
  the limit mostly leaves room for network outages. Once the bundle is verified,
  the limit no longer applies.
- A client that streams a bundle must send at least 64 KiB within every
  `stream-idle-timeout` seconds that the daemon waits for it, 5 minutes by
  default.

On unreliable networks, let the daemon download bundles over HTTP instead of
streaming them. Once the bundle is verified, the download has no overall time
limit: a request that receives no data for the stall timeout is retried, retries
back off, and the retry count resets whenever data arrives. With range requests,
which are enabled by default, an interrupted download resumes where it stopped,
so a long download survives many short outages. How long an outage may last is
up to the client's retry settings, such as `--http-max-retries` and
`--http-retry-max-backoff`. Raise `verification-timeout` together with them if
devices may lose their connection for longer than 30 minutes right as a
download starts, and raise `stream-idle-timeout` if clients stream bundles over
connections that may stall for longer than 5 minutes.

## Process Supervision

The daemon runs in the foreground and owns its socket, so it does not depend on
systemd or socket activation:

```sh
rugix-ctrl daemon
```

The daemon creates its socket with mode `0660`, and `socket-group` sets the
group whose members may connect. Without it, the socket belongs to the
daemon's effective group. Prefer `socket-group` and run the daemon as
`root:root`, because the files it creates belong to its effective group. The
directory of the socket must belong to the daemon's user and must not be
writable by its group or others, so that no client can replace the socket. Its
ancestors must belong to the daemon's user or root and must not be writable by
their group or others, unless they have the sticky bit set, as `/tmp` does. This
applies to every directory on the way to the socket, including those that
symbolic links lead to, and each symbolic link must also belong to the daemon's
user or root. The daemon logs the user, group, and process of each client
together with the operation it requests.

The `socket-path` must be absolute, so that the daemon and its clients reach the
same socket. Clients only send requests to a daemon that runs as root or as
their own user.
