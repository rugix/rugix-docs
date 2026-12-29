---
order: 100
---

# Source Archives

Many packages in a Debian system use licenses, such as the GPL, that require you to provide their source code to everyone who receives your images.
The source must match the shipped binaries, but the Debian and Raspberry Pi repositories only list the source of the newest version of a package.
Rugix Bakery can therefore archive the exact sources of a system when you build a release.

To create a source archive, add a `sources` table to a system based on Debian or Raspberry Pi OS:

```toml title="rugix-bakery.toml"
[systems.device]
layer = "customized"
architecture = "arm64"
target = "generic-grub-efi"

[systems.device.sources]
```

`./run-bakery bake system device` then also publishes `sources.tar`.
The archive of a typical system is larger than 1 GB, so you may want to enable it only for a system that you use for releases.
To create just the archive, select it as an [artifact](/docs/bakery/next/systems):

```shell
./run-bakery bake system device --artifact sources.tar --output build/device-sources
```

Store the archive together with the images and update bundles of the release.
Your obligations may last for years, and repositories outside of Debian may delete old sources in the meantime.

## Exempt Sources

The build fails and lists all missing sources if Rugix Bakery cannot find the source of an installed package.
This applies, for example, to your own application if you install it from a Debian package, and to proprietary packages such as `rpi-connect-lite` in Raspberry Pi OS.
Check whether you need to provide the source of each listed package.
If not, exempt it with a reason:

```toml title="rugix-bakery.toml"
[systems.device.sources.exemptions]
product-app = "Proprietary software of Example Inc."
```

The keys are names of source packages, which may differ from the names of the packages installed in the system.
The archive does not contain exempt sources, but its manifest lists them with your reasons.

## What the Archive Contains

An archive contains the original source packages from the distribution and a `manifest.json` file.
For each installed package, the manifest lists the exact versions of its sources.
A package can have multiple sources because it may include code from others.
For example, the source package of a signed Debian kernel only contains the signatures, so the archive also contains the source of the kernel itself.
For each source, the manifest lists the files with their origins and SHA-256 digests.

Some targets add a bootloader without a Debian package:

| Target             | Sources                                                                                                                                                                           |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `generic-grub-efi` | The archive contains the source of GRUB and the scripts that build it.                                                                                                            |
| `rpi-uboot`        | The archive contains the source of U-Boot and the scripts that build it. Exempt the Raspberry Pi firmware, `raspberrypi-firmware`, whose source is not available to Rugix Bakery. |

Rugix Bakery cannot detect other software that you install without a Debian package.
Examples are files copied by recipes, language packages from `pip` or `npm`, and firmware from a board support package.
Collect the sources of such software separately.
The same applies to verified EFI images, which contain systemd-boot from Rugix Bakery by default.
Set `boot-efi-source = "rootfs"` on [their image rule](/docs/bakery/next/reference/core/rules/image-debian-efi-verified) to use the Debian package instead, whose source the archive contains.

See the [`core/debian-sources` rule](/docs/bakery/next/reference/core/rules/debian-sources) for the layout of the archive, the schema of the manifest, and the locations that Rugix Bakery searches for sources.

## Rebuild a Release

A source archive allows you to rebuild individual packages, for example, to patch a package that Debian no longer supports.
It does not contain the binary packages that Rugix Bakery installs.
To rebuild an image from the same binary packages, [pin a Debian snapshot](/docs/bakery/next/layers#root-layers).
