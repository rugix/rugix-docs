---
title: SBOM Generation
description: Generate SPDX and CycloneDX inventories for factory images and update bundles.
order: 90
---

A software bill of materials (SBOM) lists the software in a release. You can
use a vulnerability scanner such as [Grype](https://github.com/anchore/grype)
to find releases that include an affected version of a library.
If you maintain technical documentation for the EU Cyber Resilience Act,
keep each SBOM with the release it describes so you can trace a newly
disclosed vulnerability to the affected releases.

By default, the predefined pipeline uses [Syft](https://github.com/anchore/syft)
to scan the root filesystem. A full build of a system named `device` writes
two SBOMs in `build/device/`. They describe the same software in different
formats, [SPDX](https://spdx.dev/) in `sbom.spdx.json` and
[CycloneDX](https://cyclonedx.org/) in `sbom.cdx.json`.

## Include Software Outside the Root Filesystem

A scan of the root filesystem can miss a bootloader that ships only in the
factory image. It can also miss binaries that a recipe copies directly into
the filesystem. To combine scan results with records from the build, add
this table to your project.

```toml title="rugix-bakery.toml"
[systems.device.components]
```

[Release compliance](/docs/bakery/next/compliance/) already enables this
inventory. If you use custom rules, remove any output bindings that would
publish the same file names. Remove any rules left without a consumer, such
as a [standalone SBOM rule](/docs/bakery/next/systems/#add-an-inventory-to-a-verified-system).

Run `./run-bakery bake system device` and inspect `build/device/components.json`.
It lists installed Debian packages and their source packages, including
`Built-Using` references, boot components supplied by Bakery, components
registered by recipes and rules, and additional packages found by Syft.
Check the `conflicts` array for discrepancies such as two versions reported
for the same component.

For software you add yourself, [register the installed version in the recipe](/docs/bakery/next/recipes/#register-installed-software)
or [connect a rule's component records](/docs/bakery/next/reference/core/rules/components/#include-rule-outputs)
to the system. Include the corresponding sources if you plan to publish a
[source archive](/docs/bakery/next/source-archives/).

## Choose the SBOM for Each Artifact

With the inventory enabled, Bakery produces a pair of SBOMs for each distribution.

| Distribution | SPDX | CycloneDX |
| --- | --- | --- |
| Factory image | `sbom.spdx.json` | `sbom.cdx.json` |
| Update bundle | `bundle.spdx.json` | `bundle.cdx.json` |

Bakery assumes that root filesystem packages ship in both artifacts. In a
[component declaration](/docs/bakery/next/reference/core/rules/components/#register-software),
set `distribution = "image"` for software installed only at the factory or
`distribution = "bundle"` for software shipped only in an update.
Bakery generates the SBOMs before assembling the final artifacts. Check that
the declarations match any changes your assembly rules make.
