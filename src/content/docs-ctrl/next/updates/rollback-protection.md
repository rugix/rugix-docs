---
title: Rollback Protection
order: 37
---

An older bundle can still have a valid signature after you fix a vulnerability. If several products share a signing root, a bundle for one product can also have a valid signature on another.

To restrict what a device can install, record the version and products in each bundle and configure the device's product and minimum versions. The signature covers this metadata. Rugix Ctrl checks it before installing any payloads.

## Declaring Versions and Products

Add `version` and `products` to your existing bundle manifest. For a full or incremental system update, use the system version. For an app update, use the app version.

```toml title="rugix-bundle.toml"
version = "2.3.0"
products = ["acme-gateway"]
```

Versions follow the same [syntax and ordering as component versions](../compatibility#versions). For example, `2.3.0-rc.1` comes before `2.3.0`.

Set or override both fields at build time when your CI pipeline assigns the version:

```shell
rugix-bundler bundle --version 2.3.0 --product acme-gateway BUNDLE_DIR OUTPUT.rugixb
rugix-bundler apps pack docker-compose --app web --version 1.4.0 --product acme-gateway compose.yaml web.rugixb
```

Repeat `--product` to list multiple products. If you build with Rugix Bakery's predefined pipeline, set the bundle's products in the [system configuration](/docs/bakery/next/systems#bundle-versions-and-products) and pass `--bundle-version` for each build.

Use `rugix-bundler inspect` or `rugix-ctrl bundle inspect` to see the fields. For [encrypted bundles](../encrypted-updates), use `rugix-ctrl bundle inspect` on a device with signature settings that accept the bundle and a key that can decrypt it.

## Configuring Devices

Set the device's product and minimum versions in `/etc/rugix/ctrl.toml`:

```toml title="/etc/rugix/ctrl.toml"
product = "acme-gateway"

[versions]
minimum-system = "2.3.0"
minimum-apps = { web = "1.4.0" }
```

- `product` is optional. When set, every system bundle must list that product. App bundles may omit the list or set it to `[]`. A nonempty list must include the configured product.
- `minimum-system` is the minimum version for both full and incremental system updates. When set, the bundle must declare a version at or above the minimum.
- `minimum-apps` sets a minimum for each named app, including apps that have yet to be installed. An app with a minimum requires a bundle version at or above it.

If no minimum applies, Rugix Ctrl accepts any valid version or a bundle without a version.

Rugix Ctrl rejects an empty product, unknown keys under `[versions]`, and invalid versions or app names when it loads the file. Commands that load the file, including `rugix-ctrl system commit`, fail until the configuration is valid. The [privileged daemon](../../reference/privileged-daemon) loads it on each request.

### Rolling Out Policy Changes

Installing a higher version does not raise the minimum by itself. To raise the system minimum with a full update, ship the higher value in the new system's `ctrl.toml`. It applies as soon as the new system boots. If its trial fails, the previous system boots with its own minimum. To refuse system bundles older than the running release, ship `minimum-system` set to that release's bundle version.

Set the device's product after the system bundles it needs to install include that product. To move a device to another product, build a bundle that lists both products and installs a system configured with the new product. The device checks the bundle against its old product before it can boot with the new one.

These settings apply when Rugix Ctrl checks incoming bundles. After a [fallback](../system-updates/#the-two-stage-update-process), the device enforces the settings of the system that booted, if its Rugix Ctrl release supports rollback protection.

## Activations and Rollbacks

Rugix Ctrl records the version and products with the installed app generation. It checks the current configuration when activating a different generation, including the target of an explicit rollback. A staged generation installed with `--no-activate` is checked again when it is activated.

An active generation can keep running after an administrator raises the minimum above its version. If a switch fails, Rugix Ctrl can restore the previous generation. When recovering an interrupted switch, Rugix Ctrl checks the target before continuing forward and can restore the previous generation if the target is refused.

### Garbage Collection

`rugix-ctrl apps gc` removes generations refused by the current policy unless the app's state still references them. This protects the active generation and generations involved in a pending or failed switch. If a new system raises a minimum, wait until the system is committed before running garbage collection so the fallback system can still activate its generations if the trial fails.

## Overriding the Version Check

To recover a device with a bundle or generation below the minimum, use `--insecure-allow-downgrade`:

```shell
rugix-ctrl update install --insecure-allow-downgrade BUNDLE.rugixb
rugix-ctrl apps install --insecure-allow-downgrade APP.rugixb
rugix-ctrl apps activate --insecure-allow-downgrade APP GENERATION
rugix-ctrl apps rollback --insecure-allow-downgrade APP
```

The override also permits a missing version. The product check still applies. Daemon clients can use the override only with `dangerously-insecure = true` in `/etc/rugix/daemon.toml`.

## Inspecting the Policy

`rugix-ctrl system info` reports `product` and `minimumSystemVersion` when configured in its JSON output. `rugix-ctrl apps info APP` reports `minimumVersion` when configured and includes `version` and `products` for generations that declare them. A refused generation has a `refused` field that explains why it cannot be activated under the current policy.
