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
and repeat the build. The report needs a complete source archive, including
the reasons for any exemptions.

| To investigate | Look in `build/device/` |
| --- | --- |
| What a recipe, rule or package contributed | `components.json` |
| What ships in each artifact | [Image and bundle SBOMs](/docs/bakery/next/sbom-generation/) |
| Attribution and unresolved license labels | `notices.txt` and `licenses.json` |
| Sources, build material and exemptions | [`sources.tar`](/docs/bakery/next/source-archives/) |
| File owners, expected checksums and actual digests | `files.json` |
| Findings, recorded decisions and policy errors | `compliance.json` |

For a smaller build, enable just the [license collector](/docs/bakery/next/reference/core/rules/debian-licenses/),
[component inventory](/docs/bakery/next/reference/core/rules/components/) or
[source archive](/docs/bakery/next/source-archives/). Selecting only
`--artifact system.img` skips the independent reports and their policy checks.

## Investigate a Finding

Suppose a recipe installs `/usr/bin/controller` from your own release tarball.
The file scan finds an executable that no Debian package claims. The report
lists it under `unowned-executable`.

If the recipe always installs version `1.2.3`, put the source archive and
notice next to `recipe.toml`, then add a declaration to that file.

```toml title="recipes/controller/recipe.toml"
[[components]]
name = "controller"
version = "1.2.3"
files = ["/usr/bin/controller"]
notices = ["NOTICE"]
sources = ["controller-1.2.3.tar.gz"]
```

The declaration describes what the recipe installs. Keep the installation
step in place. If the step selects a version at build time,
[register the resolved component](/docs/bakery/next/recipes/#register-installed-software)
there instead. Rebuild and check the owner in `files.json` and the source
entry in the manifest inside `sources.tar`.

The scan covers the root filesystem and the boot and configuration trees
prepared for assembly. Check any files that custom image rules add later
separately. Review the original notices and license terms before distribution.

## Enforce a Release Policy

Findings start as warnings. Once you have investigated the first report,
choose which unresolved findings should fail CI. For example, add this table
to require an owner for executables and a license conclusion for each component.

```toml title="rugix-bakery.toml"
[systems.device.compliance.policy]
unowned-executable = "error"
unknown-license = "error"
```

Run the full system build in CI and retain the reports even on failure. A
policy error gives the command a nonzero exit status after it writes the
reports. Use the [JSON field reference](/docs/bakery/next/reference/release-evidence/)
to process findings in your own tools.

When you have checked a specific finding, you can
[record a review](/docs/bakery/next/reference/core/rules/compliance-report/#record-a-review)
with its evidence digest and a reason. Commit the review with the project.
If the evidence changes, the old review stops clearing the error. A
`stale-review` finding identifies the decision to revisit.

## Verify the Release Offline

Retain the complete release directory. Store an authenticated copy of its
`manifest.json` separately. On a machine with the matching Bakery image
available locally, compare the manifest with that trusted copy before
running the checker.

```shell
cmp /trusted/device/manifest.json build/device/manifest.json &&
    ./run-bakery check-release build/device
```

Bakery checks the recorded output digests and the files inside `sources.tar`,
then repeats the checks using the saved policy. To rebuild the system and
compare the new artifacts with the original release, keep a separate
[private input archive](/docs/bakery/next/advanced/build-inputs/).
