---
title: Build a Yocto Image
description: Build a Yocto reference image with meta-rugix, boot it in QEMU, install a system update, and find out what to add to your own build.
order: 3
---

The [`meta-rugix`](https://github.com/rugix/meta-rugix) layers integrate
_Rugix Ctrl_, which installs updates on the device, into a
[Yocto](https://www.yoctoproject.org/) distribution. They add Rugix Ctrl to the
image, set up a partition layout with two copies of the system, configure the
bootloader to switch between them, and build _update bundles_, the files from
which Rugix Ctrl installs updates.

In this guide, you build the reference image for QEMU from the `meta-rugix`
examples, boot it in a VM, and install a system update. You then see which
parts to take into your own Yocto build. The guide assumes that you know how to
work with Yocto layers and configuration.

## Before You Start

You need:

- A Linux computer with a 64-bit x86 CPU.
- [Podman](https://podman.io/) or [Docker](https://www.docker.com/). The
  build runs in a [kas](https://kas.readthedocs.io/) container.
- [Nix](https://nixos.org/download/) with flakes enabled and
  [mise](https://mise.jdx.dev/). The repository's tasks use them to provide
  kas, QEMU, and the other tools.
- About 150 GB of free disk space for the build directory and its caches.

A first Yocto build compiles the whole distribution from source and takes one
or more hours, depending on your computer. Later builds reuse the build cache.

## Build the Reference Image

The `main` branch of `meta-rugix`, which this guide uses, targets Yocto 6.0
_Wrynose_. For your own project, use the `meta-rugix` branch that matches your
Yocto release, as listed under [Supported Yocto
Versions](/docs/ctrl/integration/build-systems/yocto#supported-yocto-versions).

Clone `meta-rugix` with its submodules and install the tools:

```shell
git clone --recurse-submodules https://github.com/rugix/meta-rugix.git
cd meta-rugix
mise trust && mise install
```

Build the reference image for x86-64:

```shell
mise run build examples/qemu-x86_64-grub.yaml
```

The task uses Podman by default. To use Docker, set
`KAS_CONTAINER_ENGINE=docker`. The kas configuration
[`examples/qemu-x86_64-grub.yaml`](https://github.com/rugix/meta-rugix/blob/main/examples/qemu-x86_64-grub.yaml)
builds `core-image-minimal` for `qemux86-64` with:

- `meta-rugix-core`, which adds Rugix Ctrl when `DISTRO_FEATURES` contains
  `rugix`.
- `meta-rugix-qemu-x86_64-grub`, a _BSP layer_ that defines the partition
  layout and the GRUB integration for this machine.
- `rugixb` and `rugixb.hash` in `IMAGE_FSTYPES`, so that the build produces an
  update bundle and its hash next to the disk image.

The build writes its output to `build/tmp/deploy/images/qemux86-64/`. The
example image lets `root` log in without a password, which is convenient for
development only.

## Boot the Image in QEMU

Start a VM with the image:

```shell
mise run run-qemu-x86_64
```

The VM boots in your terminal. It writes changes to an overlay, so the disk
image in the build directory stays as it is. The overlay lasts until QEMU
exits, so keep the VM running for the rest of this guide. In a second
terminal, change into the `meta-rugix` directory and log in:

```shell
mise run ssh-qemu
```

Check which copy of the system is running:

```shell
rugix-ctrl system info
```

Rugix Ctrl calls each copy of the system, together with any partitions that
belong to it, a _boot group_. The output reports `"activeGroup": "a"`, the copy
that is running, and `"defaultGroup": "a"`, the copy that the VM boots by
default.

## Install an Update

An update is the bundle of a newer build. To tell the versions apart, add a
package to the image. Leave the SSH session with `exit`, and create
`examples/update.yaml` in the `meta-rugix` directory:

```yaml title="examples/update.yaml"
header:
  version: 14
local_conf_header:
  update: |
    IMAGE_INSTALL:append = " htop"
```

Build the image again with this addition:

```shell
mise run build examples/qemu-x86_64-grub.yaml:examples/update.yaml
```

This build reuses the cache and finishes in minutes. It replaces the bundle
`core-image-minimal-qemux86-64.rootfs.rugixb` and its hash,
`core-image-minimal-qemux86-64.rootfs.rugixb.hash`, in the output directory.

Rugix Ctrl installs only bundles that it can verify: either the bundle carries
a signature from a key that the device trusts, or you pass the bundle's hash.
The hash covers the bundle's header, which in turn contains hashes of every
block of the bundle. This lets Rugix Ctrl verify each block before writing it,
so it can install a bundle while receiving it. In production, devices verify
[signed bundles](/docs/ctrl/updates/signed-updates) instead.

From the `meta-rugix` directory, send the bundle to the VM over SSH and install
it with its hash:

```shell
D=build/tmp/deploy/images/qemux86-64
mise run ssh-qemu -- rugix-ctrl update install \
  --bundle-hash "$(cat $D/core-image-minimal-qemux86-64.rootfs.rugixb.hash)" - \
  < $D/core-image-minimal-qemux86-64.rootfs.rugixb
```

The `-` tells Rugix Ctrl to read the bundle from standard input. Rugix Ctrl can
also download a bundle from an HTTP server, for example with
`rugix-ctrl update install --bundle-hash HASH URL`. [Installing a
Bundle](/docs/ctrl/updates/update-bundles#installing-a-bundle) describes all
three ways to provide a bundle.

Rugix Ctrl writes the update to the boot group that is not running, so the
running system stays intact, and reboots the VM into it. Log in again with
`mise run ssh-qemu`. `rugix-ctrl system info` now reports `"activeGroup": "b"`
and still `"defaultGroup": "a"`, and `htop` is available.

## Commit the Update

The new system runs only on trial. Until you _commit_ it, the next reboot
returns to the previous system. If an update breaks the system, for example its
network connection, the device returns to the working version at its next
reboot, for example when someone power-cycles it or when a watchdog that you
configure resets it. Nobody has to repair the device by hand. Once you have checked
that the new system works, make it the default:

```shell
rugix-ctrl system commit
```

`rugix-ctrl system info` now reports `b` as the default group, and the update is
complete. [System Updates](/docs/ctrl/updates/system-updates/) describes the
update process and how to commit automatically after health checks.

## Add Rugix Ctrl to Your Own Build

The reference image shows the three parts that your own build needs:

1. **The core layer.** Add `meta-rugix-core` and set
   `DISTRO_FEATURES:append = " rugix"`.
2. **A BSP layer for your board.** It defines the partition layout, the
   bootloader integration, and the mapping of partitions to update slots.
   `meta-rugix` provides BSP layers for QEMU and Raspberry Pi, and its
   `scarthgap` branch adds one for NXP i.MX. For another board, start from the
   layer that is closest to it.
3. **Update bundles.** Add `rugixb` and `rugixb.hash` to `IMAGE_FSTYPES`.

The kas fragments in
[`examples/include/`](https://github.com/rugix/meta-rugix/tree/main/examples/include)
show the complete configuration of the reference image. Besides the parts
above, they select systemd as the init manager, pin the Rugix Ctrl version with
`PREFERRED_VERSION_rugix-ctrl`, and add optional features such as Docker
support for Rugix Apps.

[Yocto](/docs/ctrl/integration/build-systems/yocto) describes the layers,
variables, and recipes in detail. [Boot
Flows](/docs/ctrl/updates/system-updates/boot-flows) explains the bootloader
integrations.

## Next Steps

To update many devices,
[Nexigon](https://nexigon.cloud/?utm_source=rugix.org&utm_campaign=rugix-getting-started),
the fleet management platform from the creators of Rugix, rolls out system
updates and provides remote access. [Build an Image with
Yocto](https://docs.nexigon.dev/connect/yocto?utm_source=rugix.org&utm_campaign=rugix-getting-started)
adds Nexigon to a Yocto build. For other options, see [Fleet
Management](/fleet-management/).
