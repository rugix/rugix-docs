---
title: Getting Started
description: Choose a starting point and take a device from nothing to its first update with Rugix.
order: 0
---

Rugix is an open-source toolkit for keeping Linux devices up to date without
putting them at risk. Its central tool, _Rugix Ctrl_, runs on the device and
installs updates from _bundles_, files that carry an update together with the
hashes needed to verify it. When an update fails, Rugix Ctrl returns the device
to the version that worked before.

Rugix Ctrl updates devices at two levels. An _app update_ replaces a single
application, such as a Docker Compose stack, and leaves the operating system
untouched. It works on any Linux system with Rugix Ctrl and the tools that the
app needs, such as Docker, so you can try it on a machine you already have. A
_system update_ replaces the whole operating system and switches to it on the
next boot. It requires an image built for it, typically with two system
partitions and a bootloader that Rugix Ctrl can control. You can use both on
the same device.

Each guide below takes you from nothing to a device that has installed its
first update. Choose the one that matches where you start.

## Choose a Starting Point

### Deploy an App with Rugix Apps

**[Deploy Your First App](/docs/getting-started/rugix-apps)** introduces
_Rugix Apps_, the part of Rugix Ctrl that installs and updates applications.
It installs Rugix Ctrl on a machine running Debian, Ubuntu, or Raspberry Pi
OS. You then install an app over the network, package an app of your own,
update it, and roll it back. No image build is needed, so this is the fastest
way to see Rugix at work. Use a VM or a spare machine, because the installer is
meant for evaluation.

### Build an OTA-Ready Image with Rugix Bakery

**[Build Your First Image](/docs/getting-started/rugix-bakery)** uses
_Rugix Bakery_, Rugix's build system for custom Debian, Alpine Linux, and
Raspberry Pi OS images. You build an image from a template, boot it in a VM or
on a Raspberry Pi, and install a system update. Start here if you build a new
product on Debian-based hardware or do not have an image build yet.

### Add Rugix Ctrl to a Yocto Build

**[Build a Yocto Image](/docs/getting-started/yocto)** builds a reference
image with the [`meta-rugix`](https://github.com/rugix/meta-rugix) layers,
boots it in QEMU, and installs a system update. It then shows what to take into your own Yocto
build. Start here if your product already uses Yocto.

If you use another build system, such as Buildroot, see [Other Build
Systems](/docs/ctrl/integration/build-systems/others) for what your image needs.

## After Your First Update

Once a device installs updates, the next questions are how updates reach many
devices and how to prepare for production.

Rugix Ctrl installs updates on a single device. Deciding which devices receive
which update, and when, is the job of a fleet management platform.
[Nexigon](https://nexigon.cloud/?utm_source=rugix.org&utm_campaign=rugix-getting-started),
the fleet management platform from the creators of Rugix, connects your devices
for remote access and rolls out system and app updates. Its [Getting
Started](https://docs.nexigon.dev/getting-started?utm_source=rugix.org&utm_campaign=rugix-getting-started)
guide connects a first device in a few minutes. Rugix Ctrl also works with
[other fleet management solutions](/fleet-management/).

Before you ship devices, work through the [Production
Checklist](/docs/production-checklist). Among other things, it covers [signed
updates](/docs/ctrl/updates/signed-updates), which let devices install only
bundles that you signed.
