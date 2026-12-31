---
title: Compatibility Checks
order: 35
---

Compatibility checks let Rugix Ctrl reject an update before installation when the update is known to be incompatible with the device, the installed operating system, or active applications.

Component compatibility checks are an **experimental feature**. The component model, declaration format, CLI, and checking behavior may change as we gain practical experience with deployments.

The mechanism is based on **components**. A component describes one installed or candidate system component, app, runtime, hardware fact, or Rugix-provided fact. Components provide capabilities, claim exclusive resources, require capabilities, and may conflict with capabilities.

## Why It Matters

Version numbers alone are usually not enough to decide whether an update is safe for a device. Devices in a fleet may share a product name but differ in hardware revisions, CPU architecture, provisioned features, installed applications, or runtime services.

Compatibility metadata makes these constraints explicit. For example:

- A system image for an edge gateway revision 2 can require `hardware.edge-gateway` version `>=2,<3`.
- A base OS update can provide `system.edge-os` version `6.0.0`, while an active app requires `system.edge-os` version `>=5,<6`.
- An app bundle can require `rugix.ctrl` version `>=1.3` or a runtime capability such as `runtime.docker-compose`.
- A device can expose `host.arch = "aarch64"` so bundles can declare the architecture they support.

This does not replace testing. It encodes known constraints so obviously wrong updates fail early and the reason can be shown to an operator or fleet-management UI.

## Component Model

A component has:

- an `id`,
- an optional `owner`, which names the contributor of the component, such as `rugix.system` for the system image,
- an optional `version`,
- optional `provides`,
- optional `claims`,
- optional `requires`,
- optional `conflicts`.

A **capability** is a fact provided by a component. It has an `id` and may have either a `version` or a `value`.

A **claim** is an exclusive resource key owned by a component. It has only an `id`. Two active components must not claim the same ID. Claims are for resources where there can be only one owner, such as `network.tcp.8080`, `fs.path./var/lib/example`, or a systemd unit name.

A **requirement** is a selector that must match at least one provided capability.

A **conflict** is a selector that must not match any provided capability.

Each component is declared in a JSON file. The [System Runtime Specification](../../reference/system-runtime/components) defines the format and how components are checked, so other tools can read the same files as Rugix Ctrl.

Each component also implicitly provides a capability with its own component ID and version. For example, a component with the ID `system.edge-os` and the version `5.2.0` implicitly provides the capability `system.edge-os` at version `5.2.0`.

A component set is consistent when:

- no two components have the same component ID,
- no two components claim the same claim ID,
- every requirement selector matches at least one provided capability,
- no conflict selector matches any provided capability,
- no declaration was skipped because of an error.

Claims do not satisfy requirements. If another component should be able to depend on the resource or discover a service, publish a separate capability in `provides`.

Selectors match by capability ID first. A selector may include either `version` or `value`. A version selector requires a matching capability version, while a value selector requires an exact value match.

## Installed Components

Before Rugix Ctrl can check an update, it needs to know the components that are already installed. The system image, the device, and services declare theirs in the [standard directories](../../reference/system-runtime/discovery#directory-layout) of the System Runtime Specification. Select these directories as the component source in the configuration of Rugix Ctrl:

```toml title="/etc/rugix/ctrl.toml"
[compatibility]
source = "system-runtime"
```

:::caution
Without this setting, Rugix Ctrl ignores the standard directories and reads its own directories, which are deprecated. If your system already declares components there, see [Migrating from Earlier Component Directories](#migrating-from-earlier-component-directories).
:::

Rugix Ctrl then combines the components from the following locations:

| Source kind | Path                                                  | Intended use                                                             |
| ----------- | ----------------------------------------------------- | ------------------------------------------------------------------------ |
| `System`    | `/usr/lib/system-runtime/components`                  | Components of the system image.                                          |
| `Local`     | `/etc/system-runtime/components`                      | Facts about the device that persist, such as its provisioned hardware.   |
| `Runtime`   | `/run/system-runtime/components`                      | Facts that a service detects at boot or runtime.                         |
| `App`       | `.rugix/components` inside each active app generation | Components of active Rugix Apps. Inactive generations have no influence. |

[Directory configurations](../../reference/system-runtime/discovery#adding-directories) can add further directories. The source kind of their files depends on the location: `System` below `/usr`, `Runtime` below `/run`, and `Local` everywhere else. It determines which components a [system update replaces](#system-update-checks). Rugix Ctrl always reads the components of apps itself, so they count once even if a directory configuration adds them for other tools.

A device can override a component of the system image, for example, to adapt a requirement. To do so, place a declaration with the same `id` and the same `owner` in `/etc/system-runtime/components` or `/run/system-runtime/components`. If the declaration of the image has no `owner`, omit it from the override as well. Two components with the same ID and different owners are duplicates and make the components inconsistent.

If a file or directory cannot be used, for example, because a file contains invalid JSON, Rugix Ctrl skips it and reports the error with the result of the check. The skipped components could have declared a requirement or conflict, so the components count as inconsistent until the problem is fixed or an update replaces the file. This does not apply to the components of apps. Rugix Ctrl validates them when it installs an app, so an invalid file in an active generation makes every check fail.

### Declaring Host Facts

Bundles often depend on the CPU architecture of the device or on a version of Rugix Ctrl. To let them require these facts, declare a component for the host:

```json title="/etc/system-runtime/components/rugix-host.json"
{
  "id": "rugix.host",
  "provides": [
    { "id": "host.arch", "value": "aarch64" },
    { "id": "rugix.ctrl", "version": "1.6.0" }
  ]
}
```

Include this file in every system image, in `/etc` rather than `/usr/lib`. For the check of a full system update, Rugix Ctrl replaces the components below `/usr` with those that the bundle declares, and keeps the ones in `/etc`. A bundle that requires `host.arch` or `rugix.ctrl` is therefore compared with the running system that installs it, and a bundle for another architecture is rejected. For the same reason, do not add this component to the `components/` directory of the bundle.

Generate the file when you build the image, so that it contains the version of Rugix Ctrl that the image ships. `rugix-ctrl --version` prints this version with a leading `v`, which you need to remove. If the rest does not follow the [version syntax](#versions), as with some development builds, use `value` instead of `version`. An invalid version would make the whole declaration unusable. You can choose the names of architectures freely, as long as your bundles use the same ones. The NixOS module of Rugix generates this file if you select the component source in `services.rugix.ctrlSettings`.

Declare other hardware facts in the same way, such as the model and revision of the board or its peripherals. Use `/etc/system-runtime/components` for facts that are provisioned once and `/run/system-runtime/components` for facts that a service detects at boot.

## Bundle Components

A bundle may declare candidate components in a top-level `components/` directory next to `payloads/`:

```text
BUNDLE_DIR/
  rugix-bundle.toml
  payloads/
    system.ext4
  components/
    system.json
```

When `rugix-bundler bundle` packs the bundle, it embeds those files into an optional `components` section in the bundle header. Every file must be a regular file. Symlinks are rejected. Rugix Bundler also accepts TOML files, but this format is deprecated and causes a warning.

The `components` section is optional so bundles without compatibility metadata remain valid.

## System Update Checks

`rugix-ctrl update install` checks compatibility after bundle verification and before update hooks or payload installation, unless `--skip-compatibility-check` is passed.

For a full system update, Rugix Ctrl builds a candidate component set as:

- all currently installed components except source kind `System`,
- plus the components declared by the bundle.

This means the comparison uses the facts and apps of the device that is actually running the update. Rugix Ctrl does not maintain separate remembered state for previous system updates. If the device overrides a component of the system image, the override also takes the place of the component in the bundle.

The bundle must declare all components of the source kind `System` that the new image contains, including those in further directories below `/usr`. Otherwise, the check misses what they provide and require. Rugix Ctrl uses the declarations of the bundle before the installation. After the new system boots, future checks use the files of the image.

For an incremental update with component metadata, Rugix Ctrl replaces only installed components whose component IDs are declared by the bundle:

- all currently installed components except components with IDs declared by the bundle,
- plus the components declared by the bundle.

This lets an incremental bundle update a runtime, firmware component, or other named component without treating the bundle as a complete system replacement.

By default, if an update bundle does not declare components, Rugix Ctrl logs a warning and skips the compatibility check. Set `compatibility.require-bundle-components = true` to reject these bundles instead.

## App Lifecycle Checks

`rugix-ctrl apps install` uses the same compatibility mechanism, unless `--skip-compatibility-check` is passed. Rugix Ctrl locks the apps touched by the bundle before checking compatibility and keeps those locks until installation is complete.

For an app bundle that declares components, Rugix Ctrl first determines which app the bundle updates. Component-bearing app bundles must currently contain payloads for exactly one app. Bundles that declare components but touch zero apps or multiple apps are rejected.

The candidate component set is:

- all currently installed components except app-owned components for the touched app,
- plus the components declared by the bundle.

On successful installation, Rugix Ctrl writes the bundle-declared component files into the new app generation's `.rugix/components` directory. App component files therefore belong in the bundle's top-level `components/` directory, not inside the app archive.

If an app bundle declares components, those files are still validated and persisted even when `--skip-compatibility-check` is used. The skip flag bypasses the consistency decision, not metadata installation.

If an app bundle does not declare components, Rugix Ctrl still checks the candidate set with the touched apps' currently active components removed, unless `compatibility.require-bundle-components` is set to `true`. With this setting, it rejects the bundle. The check catches updates from an app generation that provided capabilities to a new generation that provides none.

Other app lifecycle commands are checked as well:

- `rugix-ctrl apps activate APP [GENERATION]` checks the candidate set with the selected generation's `.rugix/components` replacing the app's currently active components.
- `rugix-ctrl apps rollback APP` checks the same replacement, using the generation that rollback would activate.
- `rugix-ctrl apps deactivate APP` checks the candidate set with the app's active components removed.
- `rugix-ctrl apps remove APP` also checks the candidate set with the app's active components removed before deleting the app.

`rugix-ctrl apps start`, `rugix-ctrl apps stop`, and `rugix-ctrl apps gc` do not change the active component set and therefore do not run compatibility checks.

## Examples

A device can declare its hardware in `/etc/system-runtime/components`:

```json title="/etc/system-runtime/components/hardware.json"
{
  "id": "hardware.local",
  "provides": [
    { "id": "hardware.edge-gateway", "version": "2.1.0" },
    { "id": "hardware.revision", "value": "rev-b" }
  ]
}
```

A system image can ship `/usr/lib/system-runtime/components/system.json` and include the same file in the bundle's top-level `components/` directory:

```json title="components/system.json"
{
  "id": "system.edge-os",
  "owner": "rugix.system",
  "version": "5.2.0",
  "requires": [
    { "id": "hardware.edge-gateway", "version": ">=2,<3" },
    { "id": "host.arch", "value": "aarch64" }
  ]
}
```

An app bundle can declare its requirements in `components/app.json`. This app requires the operating system from the previous example and Docker Compose. The system image needs to declare the version of Docker Compose that it ships as the capability `runtime.docker-compose`, for example, in a component of its own:

```json title="components/app.json"
{
  "id": "app.analytics",
  "owner": "rugix.apps.analytics",
  "version": "1.4.0",
  "claims": [{ "id": "network.tcp.8080" }],
  "requires": [
    { "id": "system.edge-os", "version": ">=5" },
    { "id": "runtime.docker-compose", "version": ">=2.20" }
  ]
}
```

A service can publish what it detects in `/run/system-runtime/components`. For example, a probe at boot could publish a capability only when a TPM is present and provisioned:

```json title="/run/system-runtime/components/tpm.json"
{
  "id": "hardware.tpm",
  "provides": [{ "id": "hardware.tpm.provisioned", "value": "true" }]
}
```

## Versions

Component and capability versions use Rugix's component version grammar:

- one or more dot-separated numeric release components, such as `5`, `5.2.0`, `2026.05.12`, or `20260625071935`,
- an optional prerelease suffix introduced by `-`, such as `5.2.0-rc.1`,
- optional build metadata introduced by `+`, such as `5.2.0+build.7`.

Release components are compared numerically. Trailing zero components are ignored for comparison, so `5`, `5.0`, and `5.0.0` compare equal. Leading zeroes are accepted and preserved for display, so `2026.05.12` round-trips with the leading zeroes intact.

Prerelease versions sort before the corresponding final release. Build metadata is preserved for display but ignored for equality, ordering, and requirement matching.

Version requirements are comma-separated comparators. All comparators must match. Supported operators are `=`, `==`, `!=`, `>`, `>=`, `<`, and `<=`. A bare version is treated as an exact match, and `*` matches any version.

A comparator's version without a prerelease refers to a _line_ of versions: all versions whose release components start with it, including their prereleases. `>=5` matches from the start of the line `5`, and `<6` matches before the start of the line `6`, so `>=5,<6` matches `5.0.0-rc.1` and `5.3.1`, but not `6.0.0-rc.1`. `>5` matches after the end of the line `5`, and `<=5` up to its end, so `>5` does not match `5.1.0`, but `>5.0` does. `5.*` matches the line `5`, and `!=5.*` every other version. `==` and `!=` without a wildcard compare exact versions. A comparator's version with a prerelease, such as `>=6.0.0-rc.2`, follows the version order.

Examples:

- `>=5,<6`
- `5.*`
- `!=5.2.0`
- `2026.05.12`
- `*`

## Inspecting Components

The `rugix-ctrl components` command group prints structured JSON.

List all loaded components and the roots that were scanned:

```shell
rugix-ctrl components list
```

Show components with a specific component ID:

```shell
rugix-ctrl components info system.edge-os
```

Check the loaded component set for consistency:

```shell
rugix-ctrl components check
```

`components check` always prints a JSON report when component metadata can be loaded. It uses the following exit codes:

| Exit code | Meaning                                                      |
| --------- | ------------------------------------------------------------ |
| `0`       | The component set is consistent.                             |
| `1`       | The component set is inconsistent, or a file was skipped.    |
| `2`       | Component metadata could not be loaded or the report failed. |

The JSON report includes:

- the scanned `roots`,
- the loaded `components` with their source,
- a `consistent` boolean for `components check`,
- a `problems` array for duplicate component IDs, duplicate claims, unsatisfied requirements, and conflicts,
- a `diagnostics` array, if there are any, with files that were skipped (`Error`) and other findings that do not affect consistency (`Warning`).

`components check` warns about component files that Rugix Ctrl ignores and about deprecated directories. It also prints all diagnostics to stderr.

Source objects include the source `kind`, source `path`, and, for app-owned metadata, the app name and active generation number.

## Skipping Checks

System installs and app lifecycle commands that change the active component set accept `--skip-compatibility-check`:

```shell
rugix-ctrl update install --skip-compatibility-check BUNDLE.rugixb
rugix-ctrl apps install --skip-compatibility-check APP.rugixb
rugix-ctrl apps activate --skip-compatibility-check APP GENERATION
rugix-ctrl apps deactivate --skip-compatibility-check APP
rugix-ctrl apps rollback --skip-compatibility-check APP
rugix-ctrl apps remove --skip-compatibility-check APP
```

Use this only as an explicit operational override. Bundle verification and [rollback protection](../rollback-protection) still apply. The `--insecure-allow-downgrade` option skips the minimum version check independently.

## Preventing System Downgrades

To refuse older versions of the system or an app, or bundles for other products, configure [rollback protection](../rollback-protection). It compares the signed version and products of each bundle with the policy of the device. Component requirements are unsuited for this purpose, because they rely on what the components in a bundle declare about themselves, and `--skip-compatibility-check` skips them. Use them for constraints that a version of the bundle cannot express, such as a peripheral that the update needs or a runtime that an installed app needs.

## Practical Guidance

Use `/usr/lib/system-runtime/components` for metadata that belongs to the system image itself. Include the same metadata in the bundle's top-level `components/` directory so Rugix Ctrl can check the candidate system before installing it.

Use `/etc/system-runtime/components` for facts provisioned for a specific device and intended to persist across updates, such as hardware model, board revision, or customer-specific capabilities.

Use `/run/system-runtime/components` for facts detected dynamically and regenerated at boot or runtime.

Use bundle-declared components for apps. Rugix Ctrl persists them into the active app generation's `.rugix/components` directory during `rugix-ctrl apps install`.

## Migrating from Earlier Component Directories

Earlier versions of Rugix Ctrl read components only from directories of their own and accept TOML in addition to JSON. Rugix Ctrl still does so by default, so that existing systems keep working after an upgrade. These directories and TOML component files are deprecated. They work in all 1.x versions of Rugix Ctrl and may be removed in version 2.

Rugix Ctrl reads either its earlier directories or the standard ones, never both. The setting and the declarations therefore need to change together. Prepare the following changes and ship them in one system image:

1. Convert each TOML file to JSON. The names of the fields are the same in both formats. For example, with [`yq`](https://github.com/mikefarah/yq):

   ```shell
   yq -p toml -o json system.toml > system.json
   ```

2. Move the JSON files to the standard directories. Use the lowercase extension `.json`, and avoid names of files and directories that start with a dot. The standard directories ignore such files, while the earlier ones do not.

   | Earlier directory           | Standard directory                   |
   | --------------------------- | ------------------------------------ |
   | `/usr/lib/rugix/components` | `/usr/lib/system-runtime/components` |
   | `/etc/rugix/components`     | `/etc/system-runtime/components`     |
   | `/run/rugix/components`     | `/run/system-runtime/components`     |

   Change services that write to `/run/rugix/components` accordingly. If devices keep provisioned facts from `/etc/rugix/components` in persistent state, convert these files on each device as well, for example, with a service that runs at the first boot of the new image. Until then, the facts are missing from checks.

3. [Declare the host facts](#declaring-host-facts) if any component requires `host.arch` or `rugix.ctrl`. With its earlier directories, Rugix Ctrl adds the component `rugix.host` by itself. With the standard directories, it leaves the declaration to the image, so that other tools see the same components.

4. Set `source = "system-runtime"` under `[compatibility]` in `/etc/rugix/ctrl.toml`.

5. Boot the image and run `rugix-ctrl components check`. It warns about files that remain in the earlier directories and about TOML files in the standard ones.

The running system checks the bundle with this image before it installs it, still with the earlier directories. The components in the bundle must therefore be compatible with the declarations in `/etc/rugix/components` and `/run/rugix/components` on your devices.

You can convert the components in bundles from TOML to JSON independently, because they work with both settings. Rugix Ctrl reads JSON components in bundles since version 1.3. That version rejects fields that it does not know, so omit `owner` for devices that still run it. Later versions ignore unknown fields.

IDs of components, capabilities, and claims must consist of ASCII letters, digits, and punctuation, without spaces. Earlier versions accepted other characters. Rename such IDs before you upgrade Rugix Ctrl, even if you keep the earlier directories.
