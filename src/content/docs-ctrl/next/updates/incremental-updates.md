---
title: Incremental Updates
order: 30
---

A full [system update](../system-updates/) installs a new operating system and prepares it to boot. An **incremental update** applies individual payloads, such as a file, a partition image, or input to a custom handler. Rugix Ctrl verifies and delivers each payload. The bundle determines what changes on the device.

## When to Use Incremental Updates

Reach for an incremental update when a full [system update](../system-updates/) is more than you need:

- Updating a child device firmware or a single file without replacing the whole system.
- Shipping data or assets that are not part of the root filesystem.
- Driving a custom installation step through an `execute` payload handler.

For updating the base operating system with rollback safety, use a [system update](../system-updates/). For deploying and managing application workloads, use [application management](../../application-management/).

## Installing an Incremental Update

An incremental update is an ordinary [update bundle](../update-bundles) whose manifest declares its update type as `incremental`. It is installed with the same command as a system update:

```shell
rugix-ctrl update install BUNDLE_OR_URL
```

For an update that writes in place, you can omit `--boot-group`. Bundle verification, [delta updates](../delta-updates), and streaming installation work exactly as they do for system updates.

Rugix Ctrl leaves the device running after an incremental update by default.
Use `--reboot no` to select this behavior explicitly. The other reboot modes
require an inactive target boot group. On an A/B system, Rugix Ctrl uses the
spare group by default. On a system with more than two boot groups, specify
the target with `--boot-group`. The [reboot modes](../system-updates/#controlling-reboots)
control when Rugix Ctrl switches to that group.

For the manifest format, the `update-type` field, and the available payload delivery handlers, see the [Update Bundles reference](../update-bundles).
