---
title: Release Compliance
description: Collect notices and sources, investigate gaps in release evidence, and enforce review decisions in CI.
order: 110
---

Before shipping a system, you may need to answer three questions. Which software
is on the device? Where are the corresponding sources and notices? Which files
still need someone to review them? Rugix Bakery can collect that evidence in
the same build as your image and update bundle.

## Build a Release Report

Use the [launcher from the main branch](https://github.com/rugix/rugix-bakery/blob/main/container/run-bakery)
and a Bakery image that supports `check-release`. To try the development
version, select the image built from that branch in your shell.

```shell
export RUGIX_BAKERY_IMAGE=ghcr.io/rugix/rugix-bakery:branch-main
./run-bakery help check-release
```

For releases, [pin the image by digest](/docs/bakery/next/advanced/build-inputs/#prepare-a-fresh-ci-runner)
so you can use the same version for verification.

For an existing Debian or Raspberry Pi OS system named `device`, add this table
to your project.

```toml title="rugix-bakery.toml"
[systems.device.compliance]
enabled = true
```

Build all the system's artifacts together.

```shell
./run-bakery bake system device
```

Open `build/device/compliance.html` to see the components, license conclusions,
source coverage and findings. Keep the report with the files it links to.
If the build stops during source collection, [resolve missing sources](/docs/bakery/next/source-archives/#resolve-missing-sources)
and repeat the build. The report requires `sources.tar`. Even when the archive
builds successfully, check for `missing-source` findings. For example, Syft
may identify a library that no recipe registered for source collection.

| To investigate | Look in `build/device/` |
| --- | --- |
| What a recipe, rule or package contributed | `components.json` |
| Components assigned to each artifact | [Image and bundle SBOMs](/docs/bakery/next/sbom-generation/) |
| Attribution and unresolved license labels | `notices.txt` and `licenses.json` |
| Sources, build material and exemptions | [`sources.tar`](/docs/bakery/next/source-archives/) |
| File owners, expected checksums and actual digests | `files.json` |
| Findings, recorded decisions and policy errors | `compliance.json` |

Review `notices.txt` against the original notices and license terms before
distribution. A `missing-notice` finding can also mean that a notice refers
to a shared license text that is absent from the system.

For a smaller build, enable just the [license collector](/docs/bakery/next/reference/core/rules/debian-licenses/),
[component inventory](/docs/bakery/next/reference/core/rules/components/) or
[source archive](/docs/bakery/next/source-archives/). Selecting only
`--artifact system.img` skips the independent reports and their policy checks.

## Investigate a Finding

Suppose a recipe installs `/usr/bin/controller` from your own release tarball.
The file scan finds an executable that no Debian package claims. The report
lists it under `unowned-executable`.

Suppose you have verified that version `1.2.3` uses the MIT license. If
the recipe always installs this version, place the source archive and the
full license notice next to `recipe.toml`, then add a declaration to that file.

```toml title="recipes/controller/recipe.toml"
[[components]]
name = "controller"
version = "1.2.3"
license = "MIT"
files = ["/usr/bin/controller"]
notices = ["NOTICE"]
sources = ["controller-1.2.3.tar.gz"]
```

The declaration describes what the recipe installs. Keep the installation
step in place. If the step selects a version at build time,
[register the resolved component](/docs/bakery/next/recipes/#register-installed-software)
there instead. Rebuild and check the owner in `files.json` and the source
entry in the manifest inside `sources.tar`. The ownership finding should
disappear. You may still see `unverified-file` because there is no independent
package checksum for this binary.

The scan covers the root filesystem and the boot and configuration trees
prepared for assembly. Check any files that custom image rules add later
separately.

## Enforce a Release Policy

Findings start as warnings. Once you have investigated the first report,
choose which unresolved findings should fail CI. For example, require an
owner for executables and shared libraries in the scanned root filesystem.
The separate `unowned-firmware` check covers files in the boot and
configuration trees, plus paths under `/boot/` or containing `/firmware/`
in the root filesystem.

```toml title="rugix-bakery.toml"
[systems.device.compliance.policy]
unowned-executable = "error"
```

Run the full system build in CI and [retain the reports even on failure](/docs/bakery/next/advanced/ci-cd-integration/#retain-release-evidence).
A policy error gives the command a nonzero exit status after it writes the
reports. Use the [JSON field reference](/docs/bakery/next/reference/release-evidence/)
to process findings in your own tools.

Before adding `unknown-license = "error"`, inspect `licenses.json`. A Debian
package can contain files under several licenses, so Bakery may have no
single conclusion even with a complete copyright file. After checking the
terms, use [label mappings or package corrections](/docs/bakery/next/reference/core/rules/debian-licenses/#review-the-evidence)
for decisions that apply across versions.

For a decision specific to one finding, you can
[record a review](/docs/bakery/next/reference/core/rules/compliance-report/#record-a-review)
with its evidence digest and a reason. Commit the review with the project.
If the evidence changes, the old review stops clearing the error. A
`stale-review` finding identifies the decision to revisit.

Once you have reviewed the remaining gaps, add `unknown-license = "error"`
and `missing-source = "error"` to the policy to enforce both checks.

## Verify the Release Offline

Retain the complete release directory. Store an authenticated copy of its
`manifest.json` separately. Anyone who can replace both the manifest and
the artifacts can change the verification result.

Save the launcher and the Bakery container image used for the build. Use
your container runtime's `save` and `load` commands to transfer the image
to the offline machine. If you kept a private input archive, you can also
[recover the image from that archive](/docs/bakery/next/advanced/build-inputs/#select-the-original-bakery-image).

Set `RUGIX_BAKERY_IMAGE` to the local image ID. The launcher skips the
image pull for `check-release`. Compare the manifest with the trusted copy
before running the checker.

```shell
cmp /trusted/device/manifest.json build/device/manifest.json &&
    ./run-bakery check-release build/device
```

Bakery checks the recorded output digests and the files inside `sources.tar`,
then repeats the checks using the saved policy. An unresolved policy error
still causes a nonzero exit status even if every digest matches.

To rebuild the system and
compare the new artifacts with the original release, keep a separate
[private input archive](/docs/bakery/next/advanced/build-inputs/).
