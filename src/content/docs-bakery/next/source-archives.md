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
An exemption applies to all versions of the source.
The archive does not contain exempt sources, but its manifest lists them with your reasons.

Rugix Bakery identifies sources by name and version.
If you modify a package from Debian, give it a version of its own.
Otherwise, the archive contains Debian's source without your changes.

## What the Archive Contains

An archive contains the source packages of the distribution and a `manifest.json` file, which lists the sources of each installed package and the digest and download URL of each file.
A package can have multiple sources because it may contain code from other packages.
For example, the source package of a signed Debian kernel contains only the signatures and their packaging, so the archive also contains the source of the kernel itself.

Some [targets](/docs/bakery/next/systems#targets) add a bootloader without a Debian package:

- For `generic-grub-efi`, the archive contains the source of GRUB and the scripts that Rugix Bakery uses to build it.
- For `rpi-uboot`, the archive contains the same for U-Boot.
  This target also adds firmware from Raspberry Pi, whose source Rugix Bakery cannot provide.
  Exempt it as a component of Rugix Bakery:

  ```toml title="rugix-bakery.toml"
  [systems.device.sources.exemptions.bakery]
  raspberrypi-firmware = "Binary firmware under the license of Raspberry Pi."
  ```

Rebuilding these bootloaders does not reproduce all of their binaries bit for bit.
The U-Boot binary for the Raspberry Pi Zero W was apparently built from another configuration than the one in the archive.
Every `armhf` image for `rpi-uboot` contains this binary, even if you do not support this device.
Do not rely on the archive for its source.
The [rule reference](/docs/bakery/next/reference/core/rules/debian-sources#components-outside-of-dpkg) lists the differences.

Rugix Bakery cannot detect any other software without a Debian package.
Collect the sources of such software separately, for example:

- Files that your recipes copy and packages that they install with other package managers, such as `pip` or `npm`.
- Files from the core recipes `core/rpi-include-firmware` and, for architectures without a Debian package of Rugix Ctrl, `core/rugix-ctrl`.
- Firmware and other files from a board support package.
- The systemd-boot and EFI stub executables in verified EFI images.
  You can [use those of the Debian package](/docs/bakery/next/reference/core/rules/image-efi-verified#take-systemd-boot-and-the-efi-stub-from-the-root-filesystem) instead, whose source the archive contains.

See the [`core/debian-sources` rule](/docs/bakery/next/reference/core/rules/debian-sources) for the layout of the archive, the format of the manifest, and the locations where Rugix Bakery looks for sources.

## Rebuild Packages and Images

With the archived source packages, you can inspect and patch the versions that you shipped, for example, after Debian ends the support for a release.
Building them also requires their build dependencies, which the archive does not contain.

To retain the exact binary packages that APT downloads, [lock the build inputs and keep a separate input archive](/docs/bakery/next/advanced/build-inputs/).
Keep that archive private because it also contains project files and tooling images.
You can also [pin a Debian snapshot](/docs/bakery/next/layers#root-layers) to retrieve the same Debian packages from the snapshot service.
See [Reproducible Builds](/docs/bakery/next/advanced/reproducible-builds) for other inputs that affect an image.
