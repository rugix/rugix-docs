---
title: Application Management
order: 1
---

:::tip
**New to Rugix Apps?** [Deploy Your First App](/docs/getting-started/rugix-apps) installs Rugix Ctrl on an existing Linux machine and takes you through installing, updating, and rolling back an app.
:::

Rugix Apps is a mechanism for deploying and managing application workloads on embedded devices.
While Rugix Ctrl's core OTA update mechanism typically operates at the _system_ level, replacing entire root filesystem partitions, Rugix Apps operates at the _application_ level, allowing individual applications to be installed, updated, rolled back, and removed independently of system updates.

## Apps and Generations

An **app** is a named, self-contained application workload (e.g., `my-service`, `monitoring-agent`). App names consist of lowercase ASCII letters, digits, hyphens, and underscores, and start with a letter or an underscore. Multiple independent apps can coexist on the same device, each with its own lifecycle, and different devices in a fleet can run different combinations of apps on top of a shared base system.

Each install of an app produces a new **generation**: an immutable snapshot of the app's files. Previous generations stay on disk, so rollback is instant with nothing to re-download. Alongside its generations, each app has a **data directory** for persistent state that survives across generations, the right place for databases, caches, or any runtime state.

Keeping a full copy of every file for every generation is costly for large files such as container images. Such files can instead be kept in the **store**, a content-addressed storage area shared by all generations and apps. The store splits files into chunks, keeps each distinct chunk once, and compresses it. Two generations whose container images share most layers therefore use little more space than one. A bundle marks such files for the store, and bundles packed with `rugix-bundler apps pack docker-compose` keep their container images there by default. See [Stored Files](./internals#stored-files) for details.

Apps can also define a general JSON configuration contract. Rugix stores device-specific configuration independently from immutable app generations, validates it against the app's optional JSON Schema, and applies it with the same rollback guarantees as an app update. See [Application Configuration](./configuration).

## Orchestrators

Each app declares an **orchestrator** that knows how to start, stop, and check the workload. Rugix Apps ships with built-in orchestrators for common workload types:

| Orchestrator                                       | Use case                                             |
| -------------------------------------------------- | ---------------------------------------------------- |
| [`docker-compose`](./orchestrators/docker-compose) | Docker Compose stacks.                               |
| [`binary`](./orchestrators/binary)                 | A single executable supervised by a service manager. |
| [`generic`](./orchestrators/generic)               | Any workload, via a user-provided shell script.      |

See the [Orchestrators](./orchestrators/) section for details on each.

## Installing an App

Apps are packaged into bundles and installed with a single command:

```shell
rugix-ctrl apps install my-app.rugixb
```

This extracts the app's files into a new generation, marks it as ready, and activates it (starts the workload). App bundles use the same [Rugix Bundle format](../updates/update-bundles) as system updates, which means they benefit from delta updates, cryptographic verification, streaming installation, and compression.

Rugix Ctrl requires every bundle to be verified before installation. If your bundles are [signed](../updates/signed-updates), verification happens automatically. Otherwise, pass the bundle hash produced by `rugix-bundler` to verify integrity:

```shell
rugix-ctrl apps install --bundle-hash HASH my-app.rugixb
```

App bundles can also declare [compatibility metadata](../updates/compatibility), an experimental feature, in the bundle's top-level `components/` directory. Rugix Ctrl checks that metadata before installation and persists it into the new app generation's `.rugix/components` directory. App commands that change the active component set, such as install, activate, deactivate, rollback, and remove, accept `--skip-compatibility-check` when you intentionally want to bypass that consistency check.

For Docker Compose apps, `rugix-bundler` provides a dedicated packing command. See the [Docker Compose orchestrator](./orchestrators/docker-compose) page for details.

## Updating an App

To update an app, install a new bundle:

```shell
rugix-ctrl apps install my-app-v2.rugixb
```

The current generation is deactivated and the new generation is activated. The previous generation remains on disk for rollback.

If the new generation declares a configuration schema that no longer accepts the configuration stored on the device, the installation fails before the running workload is stopped. Pass a document for the new generation with `--config`, as described in [Application Configuration](./configuration).

## Staging an Update

To download and install a new generation while the current one keeps running, pass `--no-activate`, then activate the generation when the device may be interrupted, for example in a maintenance window:

```shell
rugix-ctrl apps install --no-activate my-app-v2.rugixb
rugix-ctrl apps activate my-app 2
```

`rugix-ctrl apps info` lists the staged generation as complete, inactive, and `staged`. Garbage collection keeps it until you activate it or a newer generation.

## Recording the Origin of a Generation

A management tool that installs apps needs to recognize the generations it installed, for example, to tell which release an app runs after a rollback. Pass a JSON document describing the bundle with `--origin`:

```shell
rugix-ctrl apps install --origin '{"release":"2.0.0"}' my-app-v2.rugixb
```

Rugix Ctrl stores the document with the new generation without interpreting it. `rugix-ctrl apps info` and `rugix-ctrl apps generations` report it as `origin` of the generation.

## Rollback

To roll back to the previous generation:

```shell
rugix-ctrl apps rollback APP
```

This deactivates the current generation and re-activates the generation that was active most recently before it, which may have a higher number, for example after an earlier rollback. Since the old generation's files are still on disk, rollback is instant.

If activation of a new generation fails, rollback to the previous generation is attempted automatically.

When switching generations, Rugix Ctrl checks the generation's version and products against the device's [rollback protection settings](../updates/rollback-protection#activations-and-rollbacks).

## Starting and Stopping

An active app's workload can be stopped and started without changing the active generation:

```shell
# Stop the workload:
rugix-ctrl apps stop APP

# Start the workload again:
rugix-ctrl apps start APP
```

Unlike `deactivate`, which tears down all resources and removes auto-start registration, `stop` simply stops the running workload processes. The app remains active and `start` can bring it back without re-running activation logic (image loading, unit rendering, etc.).

:::warning
Whether a stopped workload resumes after a reboot depends on the orchestrator. For example, the `binary` orchestrator keeps the systemd unit enabled, so the service restarts on boot. The `docker-compose` orchestrator's behavior depends on the restart policy in the compose file. See each orchestrator's documentation for details.
:::

## Reliability

Rugix Apps is designed to handle crashes and power loss gracefully:

- A new generation is only marked as ready once all of its files have been fully extracted. An interrupted installation never leaves a half-installed generation.
- If the device loses power during a generation switch, the interrupted operation is automatically replayed on the next boot.
- If activation fails and a previous generation exists, rollback is attempted automatically.
- If applying new configuration fails, the previously active combination of app generation and configuration revision is restored automatically.

:::warning
Crash recovery and boot-time restoration rely on two systemd services being installed and enabled on the device:

- [`rugix-apps-restore-units.service`](https://github.com/rugix/rugix/blob/main/crates/apps/rugix-ctrl/assets/rugix-apps-restore-units.service): restores systemd units for the `binary` orchestrator after a reboot.
- [`rugix-apps-recover.service`](https://github.com/rugix/rugix/blob/main/crates/apps/rugix-ctrl/assets/rugix-apps-recover.service): recovers interrupted transitions for all orchestrator types after the system is fully up.

Without them, apps using the `binary` orchestrator will not start after a reboot, and interrupted transitions (for any orchestrator) will not be recovered automatically.
:::

See the [Application Management reference](./internals) for details on the crash recovery mechanism, storage layout, bundle format, and the full CLI reference.

## Inspecting Apps

All inspection commands produce structured JSON output, described by published [JSON Schemas](https://github.com/rugix/rugix/tree/main/schemas):

```shell
# List all apps with their status:
rugix-ctrl apps list

# Show details for a specific app:
rugix-ctrl apps info APP
```

`apps list` reports the **status** of each app, and `apps info` also reports its **lifecycle** state. The two are worth keeping apart. The status is the live state of the workload, observed from the orchestrator every time you ask: whether containers are running, healthy, or gone. The lifecycle state is what Rugix persisted about the app itself: which generation and configuration revision are deployed, and whether a transition needs recovery. An app can be lifecycle-active while its status reports `failed`, which is exactly the case where a workload crashed without Rugix having changed anything.

`apps info` also reports the configured minimum version, the version and products of each generation, and any reason the current [rollback protection settings](../updates/rollback-protection) would refuse activation.

## Reading Logs

To find out why a workload failed, read its logs:

```shell
rugix-ctrl apps logs APP
```

The command reads the logs from wherever the app's orchestrator keeps them and prints them in one format, for all orchestrators. See [Application Logs](./logs) for its options, the format of log records, and structured logs.

## Garbage Collection

Over time, old generations accumulate on disk. To clean them up:

```shell
rugix-ctrl apps gc [app] [--keep N]
```

By default, this keeps the currently active generation and the one active most recently before it (for rollback). The `--keep` flag controls how many previously active generations to retain, choosing the most recently active ones. Generations whose metadata cannot be read are kept. Generations that were never activated are removed, for example after a failed installation or activation. Staged generations are the exception: a complete generation installed with `--no-activate` is kept until it or a newer generation is activated. Afterwards, Rugix Ctrl deletes stored content that no remaining generation uses.

## Removing an App

To remove an app entirely, including all generations, their stored files, and its data directory:

```shell
rugix-ctrl apps remove APP
```

Removal first deactivates the app, including both generations of an interrupted or failed update. If a deactivation fails, the app stays installed, so that its workload does not keep running without the files that manage it. Fix the cause, for example, a failing orchestrator script, and run the command again. Until then, the app remains subject to [crash recovery](./internals#crash-recovery) at boot. If the cause cannot be fixed, remove the app by hand:

1. Stop the workload. For a binary app, also delete its unit from `/run/systemd/system` and run `systemctl daemon-reload`.
2. Delete the app's directory in the [apps directory](./internals#storage-layout).
3. Run `rugix-ctrl apps gc` to delete the app's stored files.
