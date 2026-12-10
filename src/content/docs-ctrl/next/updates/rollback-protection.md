---
title: Rollback Protection
order: 37
---

A valid signature proves that you built a bundle. It does not prove that the bundle is still safe to install. An attacker who obtains an older, validly signed bundle can install it to bring back a vulnerability that a later release fixed. If several products share a signing root, a bundle for one product is also validly signed for every other product.

Rollback protection closes both gaps. Each bundle declares its version and the products it is built for in its signed header, and each device declares the minimum versions and the product it accepts. Rugix Ctrl refuses bundles below the minimum or for another product before it writes anything.

Prefer rollback protection over [component-based minimums](../compatibility#preventing-system-downgrades). It has its own override, which compatibility workarounds do not disable, it covers incremental and app updates, and app floors rise on the device without a system update.

## Declaring Versions and Products

Declare the version and products in the bundle manifest:

```toml title="rugix-bundle.toml"
update-type = "full"
version = "5.2.0"
products = ["acme-gateway"]
```

The fields are part of the bundle header, which the bundle's signature covers:

- `version` is the version of the bundle's line: the system's for full and incremental updates, the app's for app bundles.
- `products` lists the products that the bundle is built for.
- `version-floor` applies to app bundles only. See [App Floors](#app-floors).

Versions use the same grammar and order as [component versions](../compatibility#versions). For example, `5.2.0-rc.1` is below `5.2.0`, and build metadata is ignored.

Rugix Bundler can set or override the fields on the command line. This is useful in CI, where the version changes with every build:

```shell
rugix-bundler bundle --version 5.2.0 --product acme-gateway BUNDLE_DIR OUTPUT.rugixb
rugix-bundler apps pack docker-compose --app web --version 2.1.0 --version-floor 2.0.0 ...
```

`--product` may be repeated. Every `rugix-bundler apps pack` command accepts the same options.

[Rugix Bakery](../../integration/build-systems/rugix-bakery) writes the fields into the bundles of its predefined pipeline:

```shell
./run-bakery bake system device --bundle-version 5.2.0
```

```toml title="rugix-bakery.toml"
[systems.device.bundle]
products = ["acme-gateway"]
```

`rugix-bundler inspect` and `rugix-ctrl bundle inspect` show the fields of a bundle. For an [encrypted bundle](../encrypted-updates), they are part of the encrypted header. `rugix-ctrl bundle inspect` shows them only if the bundle's signatures satisfy the signature settings and a configured key decrypts it.

Rugix Ctrl releases without rollback protection ignore the fields and install the bundle as before.

## Configuring Devices

Configure the policy in `/etc/rugix/ctrl.toml`:

```toml title="/etc/rugix/ctrl.toml"
[bundle-policy]
product = "acme-gateway"
minimum-system-version = "5.0.0"

[bundle-policy.minimum-app-versions]
web = "2.0.0"
```

Rugix Ctrl applies the following rules:

- **System updates.** Full and incremental updates share the system's line. If `minimum-system-version` is set, Rugix Ctrl refuses updates below it and updates without a version.
- **App updates.** If `minimum-app-versions` sets a minimum for an app, Rugix Ctrl refuses bundles of the app below it and bundles without a version. The minimum applies even if the app is not installed.
- **Products.** If `product` is set, system bundles must list it. App bundles without `products` are product-independent and install on any device. App bundles with `products` must list the device's product. Set `require-app-products = true` to also refuse app bundles without products.

Without a minimum, bundles with and without a version install as before.

Rugix Ctrl checks the policy before it writes anything. A refused full system update leaves the spare partitions and the boot selection unchanged, and a refused incremental update never runs its payloads.

An invalid `[bundle-policy]`, with unknown keys, an invalid app name, or a value that is not a version, makes every `rugix-ctrl` command that loads `/etc/rugix/ctrl.toml` fail, including installations, app changes, `system info`, and `system commit`. The device still boots. A new system image with an invalid policy therefore cannot be committed during its trial, and the device returns to the previous system at the next reboot.

### Raising the Minimum

The `ctrl.toml` of the running system decides. To raise the minimum, ship a higher value in a new system image. The new value applies as soon as the new system boots, including during its trial. If the trial fails, the old system returns with its old minimum.

Installing a higher version does not raise the minimum by itself. To never accept a version below the running release, set each release's `minimum-system-version` to its own version, for example with the same value that you pass to `--bundle-version`. An incremental update changes the minimum only if it replaces `ctrl.toml`.

Rugix Ctrl and its [daemon](../../reference/privileged-daemon) read `ctrl.toml` for every operation, so a replaced file applies to the next operation without a restart.

### Products

Set the product on devices only once every system bundle that they may install lists it, because Rugix Ctrl refuses system bundles without it afterwards. To move a device to another product, install a system whose `ctrl.toml` names the new product, either by reflashing the device or with a bundle that lists both products.

A product mismatch cannot be overridden. Separate signing roots per product remain the stronger separation. Use [component requirements](../compatibility) to tell variants within a product apart.

Enable `require-app-products` only after the active generation of every app has been reinstalled from a bundle that lists the product. Afterwards, generations without products can no longer be activated, including the rollback target, and `rugix-ctrl apps gc` removes them.

## App Floors

An app bundle can declare a `version-floor`. Once the activation of its generation commits, Rugix Ctrl records the floor on the device and refuses versions of the app below it. The floor rises with every committed activation of a generation that declares a higher floor and never falls. A floor cannot exceed the bundle's version.

Floors let a fleet move past a vulnerable app version without a system update. For example, release `2.1.0` of an app with `version-floor = "2.1.0"` makes the device refuse `2.0.x` once `2.1.0` runs.

The effective minimum of an app is the stricter of its configured minimum and its floor. The floor survives removing the app, so reinstalling an older version is refused as well. A [factory reset](../../state-management/#factory-reset) clears it.

A generation that fails to activate never raises the floor, so restoring the previous generation keeps working.

### Activations and Rollbacks

Rugix Ctrl checks the version and products of a generation whenever it activates a different generation: with `rugix-ctrl apps install`, `rugix-ctrl apps activate`, and `rugix-ctrl apps rollback`. A generation installed with `--no-activate` is checked again when it is activated, in case the floor or the policy changed in between.

Rugix Ctrl never refuses keeping or restoring a generation that runs:

- Activating the active generation again, changing its configuration, and starting or stopping it are not checked.
- After a failed activation, Rugix Ctrl restores the previous generation without checking it.
- Crash recovery continues an interrupted switch only if the target passes the checks. Otherwise, it restores the previous generation.

A generation below a minimum that a system update raised therefore keeps running. `rugix-ctrl apps info` flags it. Install a newer version of the app to replace it.

### Garbage Collection

`rugix-ctrl apps gc` also removes generations that the policy or the floor refuses. It never removes the active generation or the generations of an interrupted or failed switch.

`apps gc` applies the policy of the running system. During the trial of a system that raised a minimum, it can therefore remove generations that the previous system would accept after a fallback. Run it once the system is committed.

## Overriding the Check

To install a version below the minimum, for example to recover a device, pass `--insecure-allow-downgrade`:

```shell
rugix-ctrl update install --insecure-allow-downgrade BUNDLE.rugixb
rugix-ctrl apps install --insecure-allow-downgrade APP.rugixb
rugix-ctrl apps activate --insecure-allow-downgrade APP GENERATION
rugix-ctrl apps rollback --insecure-allow-downgrade APP
```

The override skips only the comparison with the minimum. It never skips the product check, and it never lowers an app's floor. `--skip-compatibility-check` does not affect rollback protection.

Root may use the override directly. Clients of the [privileged daemon](../../reference/privileged-daemon) may use it only if the daemon runs with `dangerously-insecure = true`.

## Inspecting the Policy

`rugix-ctrl system info` reports the configured product, `minimum-system-version`, and `require-app-products` as `bundlePolicy`. `rugix-ctrl apps info APP` reports the app's effective minimum with its source, the configured minimum or the floor, and for each generation its version, floor, products, and the reason why the policy would refuse it.

## Limitations

Rollback protection depends on the Rugix Ctrl release that runs. After a failed system trial, or after `rugix-ctrl system reboot --spare` into an older system, the device runs the Rugix Ctrl of that system. A release without rollback protection enforces no minimums, floors, or products.

An app's floor can be lost in one case: its activation committed, the floor never durably reached the device's record of floors, for example because of a power loss or a write error, and the device then booted a Rugix Ctrl release without rollback protection, which rewrote the app's state. The configured minimum still applies, and the floor returns with the next activation of a generation that declares it.

Rugix Ctrl records floors next to the apps directory. If recording the floor fails right after an activation commits, Rugix Ctrl logs a warning and keeps the activation, whose state record still carries the floor. A later change that would replace that record first records the floor durably and fails if it cannot, so that a floor is never lost. A full or read-only state partition therefore stops such app changes until it is writable again. A corrupt record, `app-floors/<app>` next to the apps directory, blocks the app changes that read or record the floor and makes `rugix-ctrl apps info APP` fail. Restore the file from a known-good copy. Deleting it discards the floor, which may be its only copy, so configure an equivalent minimum in `minimum-app-versions` before you delete it.

## Configuration Reference

The `[bundle-policy]` section of `/etc/rugix/ctrl.toml` has the following keys:

| Key                      | Type              | Default | Meaning                                          |
| ------------------------ | ----------------- | ------- | ------------------------------------------------ |
| `product`                | string            | none    | Product of the device.                           |
| `require-app-products`   | boolean           | `false` | Refuse app bundles that list no products.        |
| `minimum-system-version` | version           | none    | Minimum version of full and incremental updates. |
| `minimum-app-versions`   | table of versions | none    | Minimum version of each app, by app name.        |

The bundle manifest has the following fields:

| Field           | Type            | Meaning                                                                                                               |
| --------------- | --------------- | --------------------------------------------------------------------------------------------------------------------- |
| `version`       | version         | Version of the bundle's line.                                                                                         |
| `version-floor` | version         | App bundles only. Floor that the device records once the bundle's generation is activated. Must not exceed `version`. |
| `products`      | list of strings | Products that the bundle is built for. Names must not be empty or repeated.                                           |
