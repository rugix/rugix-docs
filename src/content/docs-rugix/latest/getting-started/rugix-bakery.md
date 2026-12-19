---
title: Build Your First Image
description: Build a Debian image with Rugix Bakery, boot it in a VM or on a Raspberry Pi, and install a system update with Rugix Ctrl.
order: 2
---

_Rugix Bakery_ builds custom Linux system images that are ready for
over-the-air updates. It builds on binary distributions, such as Debian, and
adds _Rugix Ctrl_, which installs updates on the device, together with a
partition layout and bootloader configuration that Rugix Ctrl can use.

In this guide, you build a customized Debian system, boot it in a VM, and
install a system update. Along the way, you see how Rugix Ctrl keeps the
previous system as a fallback until the new one has proven itself.

## Before You Start

You need:

- A computer running Linux or macOS on a 64-bit x86 or ARM CPU. On Windows,
  use [WSL](https://learn.microsoft.com/en-us/windows/wsl/about) and keep the
  project on WSL's own filesystem, not on the shared mount of your Windows
  drive.
- [Docker](https://www.docker.com/) or [Podman](https://podman.io/). Rugix
  Bakery runs in a container, so it needs no other tools on your computer. On
  macOS, Docker Desktop must use the [Virtualization framework and
  VirtioFS](https://docs.docker.com/desktop/settings/mac/#general), which is the
  default in recent versions.
- About 20 GB of free disk space for Rugix Bakery's build cache and the
  images.
- An SSH key pair to log in to the system. If you do not have one, create it
  with `ssh-keygen`.

On Linux, Rugix Bakery prefers Podman and builds without root privileges when
you run it as your normal user. See [Build
Privileges](/docs/bakery/#build-privileges) for details.

## Create a Project

Rugix Bakery ships as a small shell script, `run-bakery`, which starts Rugix
Bakery in a container. Create an empty directory for your project, change into
it, and download the script:

```shell
curl -sfSO https://raw.githubusercontent.com/rugix/rugix-bakery/v0.9/container/run-bakery && chmod +x ./run-bakery
```

The script pins the project to Rugix Bakery 0.9. Run `./run-bakery help` for
usage instructions.

Rugix Bakery comes with project templates. `./run-bakery init` lists them.
Initialize the project from the template for this guide:

```shell
./run-bakery init quickstart-guide
```

The project now contains three parts:

- `rugix-bakery.toml`, the _project configuration_. It declares _systems_,
  which are the targets you can build images and updates for. The template
  declares systems for x86 and ARM computers with EFI firmware and for
  Raspberry Pi 4 and 5.
- `recipes/`, with _recipes_ that each make one change to a system, such as
  installing a package or a configuration file.
- `layers/`, with _layers_ that combine recipes on top of a base system. All
  systems in this template build on the `customized` layer, which adds the
  template's recipes to Debian.

## Customize the System

The template's `hello-world` recipe installs a static website. Open
`recipes/hello-world/html/index.html` and change the page, for example by
adding your name.

To log in to the system later, add your public SSH key to the parameters of
the `core/ssh` recipe in `layers/customized.toml`:

```toml title="layers/customized.toml"
[parameters."core/ssh"]
root_authorized_keys = """
<INSERT YOUR PUBLIC SSH KEY HERE>
"""
```

Recipes take parameters like this one, so you can reuse a recipe and adapt it
to your system. If you can write a `Dockerfile`, writing your own recipes will
feel familiar. [Recipes](/docs/bakery/recipes) explains how.

## Build and Boot the System in a VM

Rugix Bakery can boot a system in a VM directly. Choose the system that matches
your computer's CPU, `customized-efi-amd64` on x86 or `customized-efi-arm64` on
ARM, such as Apple silicon. The other one would run in an emulated CPU, which is
much slower. This guide uses `customized-efi-amd64`:

```shell
./run-bakery run customized-efi-amd64
```

The command first builds an image of the system. The first build downloads and
installs Debian and takes several minutes. Later builds reuse what has not
changed. The VM then boots in your terminal.

In a second terminal, log in to the VM over SSH:

```shell
ssh -p 2222 -L 8080:localhost:80 root@127.0.0.1
```

`run-bakery` forwards port 2222 on your computer to the VM's SSH port. The
`-L` option forwards port 8080 on your computer to the VM's web server, so
`http://localhost:8080` shows your page.

Each `./run-bakery run` starts a fresh VM with new SSH host keys. If SSH warns
about a changed host key, remove the old entry for `[127.0.0.1]:2222` from
`~/.ssh/known_hosts`.

## Build an Update

Rugix Ctrl installs updates from _update bundles_. A bundle contains the new
system together with the hashes that Rugix Ctrl needs to verify it before
writing anything.

Change the page in `recipes/hello-world/html/index.html` again, so that you can
tell the versions apart. Then, in the project directory, build the system's
artifacts:

```shell
./run-bakery bake system customized-efi-amd64
```

The command writes the artifacts to `build/customized-efi-amd64/`:

- `system.img`: the disk image, which you can write to a drive.
- `system.rugixb`: the update bundle.
- `system.rugixb-hash`: the bundle hash.

Rugix Ctrl installs only bundles that it can verify: either the bundle carries
a signature from a key that the device trusts, or you pass the bundle's hash.
The hash covers the bundle's header, which in turn contains hashes of every
block of the bundle. This lets Rugix Ctrl verify each block before writing it,
so it can install a bundle while receiving it. In production, devices verify
[signed bundles](/docs/ctrl/updates/signed-updates) instead.

## Install the Update

Send the bundle to the VM over SSH and install it:

```shell
ssh -p 2222 root@127.0.0.1 \
  rugix-ctrl update install --bundle-hash "$(cat build/customized-efi-amd64/system.rugixb-hash)" - \
  < build/customized-efi-amd64/system.rugixb
```

The `-` tells Rugix Ctrl to read the bundle from standard input. Rugix Ctrl can
also download a bundle from an HTTP server, for example with
`rugix-ctrl update install --bundle-hash HASH URL`. [Installing a
Bundle](/docs/ctrl/updates/update-bundles#installing-a-bundle) describes all
three ways to provide a bundle.

The system has two copies of the root filesystem, called _A_ and _B_. Rugix
Ctrl writes the update to the copy that is not running, so the running system
stays intact. It then reboots the VM into the new system, which you can follow
in the VM's terminal.

Log in again and check which copy is running:

```shell
ssh -p 2222 -L 8080:localhost:80 root@127.0.0.1
rugix-ctrl system info
```

`http://localhost:8080` shows the updated page. Rugix Ctrl calls the two
copies, together with their boot partitions, _boot groups_. The output of
`rugix-ctrl system info` reports `"activeGroup": "b"`, the copy that is
running, and `"defaultGroup": "a"`, the copy that the device boots by default.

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
complete. In a product, a service on the device commits updates
after automated health checks. [System
Updates](/docs/ctrl/updates/system-updates/) describes the update process and
how to commit automatically.

You have built a system, booted it, and updated it.

## Boot the System on Hardware

The other systems in the template build images for hardware. For a Raspberry Pi
5, build its image:

```shell
./run-bakery bake system customized-pi5
```

Write `build/customized-pi5/system.img` to an SD card, for example with
[Raspberry Pi Imager](https://www.raspberrypi.com/software/), and boot the Pi
from it. For a Raspberry Pi 4, use `customized-pi4`. Its image also updates the
Pi's bootloader, which needs a recent version for updates. Write the images of
`customized-efi-amd64` and `customized-efi-arm64` to a USB or NVMe drive to
boot a computer with EFI firmware.

On first boot, Rugix Ctrl grows the partitions to fill the drive. Once the
device is on your network, open `http://rugix-template.local` to see your page
and log in with `ssh root@rugix-template.local`. If name resolution fails, use
the device's IP address. Updates work as in the VM.

## Next Steps

Rugix keeps the root filesystem read-only and discards changes outside
explicitly persisted directories on reboot. Read [State
Management](/docs/ctrl/state-management/) before you change files on a running
system.

To update many devices,
[Nexigon](https://nexigon.cloud/?utm_source=rugix.org&utm_campaign=rugix-getting-started),
the fleet management platform from the creators of Rugix, rolls out system
updates and provides remote access. [Build an Image with Rugix
Bakery](https://docs.nexigon.dev/connect/rugix-bakery?utm_source=rugix.org&utm_campaign=rugix-getting-started)
adds Nexigon to this project. For other options, see [Fleet
Management](/fleet-management/).

To deploy applications independently of system updates, see [Deploy Your First
App](/docs/getting-started/rugix-apps). The [Rugix Bakery
documentation](/docs/bakery/) covers recipes, layers, and supported devices.
