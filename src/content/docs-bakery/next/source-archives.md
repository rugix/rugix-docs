---
order: 100
---

# Source Archives

When you ship a product with Debian or Raspberry Pi OS, licenses such as the GPL can require you to provide the source code that corresponds to the binaries on your devices.
Finding that source later is difficult because package repositories only list the source of current versions, and vendors may delete older files.
Rugix Bakery can therefore collect the sources of a system in an archive when you build a release.

Suppose that your project has a system named `device` with a layer based on Debian.
To create a source archive for it, add a `sources` table:

```toml title="rugix-bakery.toml"
[systems.device]
layer = "customized"
architecture = "arm64"
target = "generic-grub-efi"

[systems.device.sources]
```

`./run-bakery bake system device` then publishes `sources.tar` next to the image and the update bundle in `build/device`.
Generate the archive in the same build as the release, so it matches the packages in the image, and store both together.

Source archives can exceed 1 GB.
For development builds, you can skip the archive by [selecting other artifacts](/docs/bakery/next/systems), for example, with `--artifact system.img`.

## Resolve Missing Sources

The build fails if Rugix Bakery cannot find the source of an installed package.
The error lists each missing source with its version and the packages that need it.
This happens, for example, if you install your own application from a Debian package, or for proprietary packages such as `rpi-connect-lite` in Raspberry Pi OS.

If you need to provide the source, add an APT repository to your layer that contains the source package in this version.
Otherwise, exempt the source with a reason:

```toml title="rugix-bakery.toml"
[systems.device.sources.exemptions.debian]
product-app = "Proprietary software of Example Inc."
```

Use the name of the source package from the error, which may differ from the name of the installed package.
This form of exemption applies to all versions of the source.
The archive does not contain exempt sources, but its manifest lists them with your reasons.

To review each update separately, use an exact version instead. For example,
if your recipe declares a binary-only firmware component, record the version
and the reason for omitting its source.

```toml title="rugix-bakery.toml"
[[systems.device.sources.reviewed]]
kind = "declared"
name = "radio-firmware"
version = "2"
reason = "The vendor supplies version 2 as a binary under agreement 42."
```

Use `debian` for a Debian source package, `bakery` for a boot component that
Bakery adds or `declared` for a component registered by a recipe or rule.
If the version changes, Bakery needs the new source or another exemption.

Rugix Bakery identifies sources by name and version.
If you modify a package from Debian, give it a version of its own.
Otherwise, the archive contains Debian's source without your changes.

## What the Archive Contains

An archive contains the source packages of the distribution and a `manifest.json` file, which lists the sources of each installed package and the digest and download URL of each file.
A package can have multiple sources because it may contain code from other packages.
For example, the source package of a signed Debian kernel contains only the signatures and their packaging, so the archive also contains the source of the kernel itself.

Some [targets](/docs/bakery/next/systems#targets) add a bootloader without a Debian package:

- For `generic-grub-efi`, the archive contains the source of GRUB and the rule that creates the GRUB executable.
  If you [use the GRUB of your system](/docs/bakery/next/systems#targets), its Debian packages determine the source.
- For `rpi-uboot`, the archive contains the source of U-Boot and the rule that builds it.
  This target also adds firmware from Raspberry Pi, whose source Rugix Bakery cannot provide.
  Exempt it as a component of Rugix Bakery:

  ```toml title="rugix-bakery.toml"
  [systems.device.sources.exemptions.bakery]
  raspberrypi-firmware = "Binary firmware under the license of Raspberry Pi."
  ```

For verified EFI images, Bakery tracks the source of the systemd-boot and
EFI stub binaries that its core rules supply. The
[`core/rugix-ctrl` recipe](/docs/bakery/next/reference/core/recipes/rugix-ctrl/)
records the selected release or the Git revision bundled with Bakery.
If the recipe installs a release tarball, it registers the source URL and
license expression without a notice. Check the `missing-notice` finding
and include the release's license texts in your attribution.

If you use `core/rpi-include-firmware`, review each registered EEPROM binary,
such as `rpi-pieeprom.upd`. Use `kind = "declared"` for these exemptions.
The version is the file digest, so a version-specific exemption expires
when the file changes.

For software that your own recipes or rules copy, [declare the corresponding
sources](/docs/bakery/next/reference/core/rules/components/). Bakery puts them
under `declared/<name>/<version>/` in the archive. Include the patches,
configuration and build scripts needed to rebuild your version. Check these
files before sharing the archive.

Check packages installed with `pip` or `npm` and files from board support
packages separately. Source collection can succeed without them. Even when
Syft identifies an undeclared package, Bakery needs a declaration to locate
its source. In the [release report](/docs/bakery/next/compliance/), look
for `missing-source` on identified components and `unowned-firmware` or
`unowned-executable` on files with no owner. An ordinary data file may
trigger none of these checks.

See the [`core/debian-sources` rule](/docs/bakery/next/reference/core/rules/debian-sources) for the layout of the archive, the format of the manifest, and the locations where Rugix Bakery looks for sources.

## Rebuild Packages and Images

With the archived source packages, you can inspect and patch the versions that you shipped, for example, after Debian ends the support for a release.
Building them also requires their build dependencies, which the archive does not contain.

To retain the exact binary packages that APT downloads, [lock the build inputs and keep a separate input archive](/docs/bakery/next/advanced/build-inputs/).
Keep that archive private because it also contains project files and tooling images.
You can also [pin a Debian snapshot](/docs/bakery/next/layers#root-layers) to retrieve the same Debian packages from the snapshot service.
See [Reproducible Builds](/docs/bakery/next/advanced/reproducible-builds) for other inputs that affect an image.
