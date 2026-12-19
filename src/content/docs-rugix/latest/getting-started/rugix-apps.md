---
title: Deploy Your First App
description: Install Rugix Ctrl on an existing Debian-based machine, then install, update, and roll back an app with Rugix Apps.
order: 1
---

_Rugix Apps_, part of Rugix Ctrl, installs and updates application workloads,
such as Docker Compose stacks, independently of the operating system. Each
installation of an app creates a new _generation_ of it. Earlier generations
stay on the device, so Rugix Ctrl can return to the previous one when an update
fails or when you roll back.

In this guide, you install Rugix Ctrl on a machine that already runs Linux,
install an example app over the network, and then package, update, and roll
back an app of your own. It takes about 15 minutes and requires no image build.

## Before You Start

You need a machine with:

- Debian, Ubuntu, Raspberry Pi OS, or another distribution with `apt-get` and
  systemd.
- A 64-bit x86 or ARM CPU. The prebuilt downloads in this guide exist for
  these architectures.
- Internet access and a root shell.

Use a VM or a spare machine. The installer is meant for evaluation: it
installs Docker from Docker's test channel if Docker is missing, and it
downloads the newest Rugix Ctrl release without verifying its authenticity.
For production, build Rugix Ctrl into your device image instead, as the
[Rugix Bakery](/docs/getting-started/rugix-bakery) and
[Yocto](/docs/getting-started/yocto) guides show.

## Install Rugix Ctrl

Open a root shell, for example with `sudo -i`, and run the installer:

```shell
curl -fsSL https://raw.githubusercontent.com/rugix/rugix/refs/heads/main/installer/install-rugix-apps.sh | bash
```

The installer sets up Docker, installs the newest Rugix Ctrl 1.x release from
its Debian package, and enables two systemd services. One restores apps after
a reboot, the other completes app updates that a power loss interrupted. The
[installer README](https://github.com/rugix/rugix/blob/main/installer/README.md)
describes its options.

Check that Rugix Ctrl is available:

```shell
rugix-ctrl --version
```

## Install an App over the Network

The [Rugix Apps examples](https://github.com/rugix/rugix-apps-examples)
publish ready-made app bundles. The `python-web-server` example serves a static
page on port 8080. Its release contains one bundle per architecture and, next to
each bundle, a file with the _bundle hash_.

Rugix Ctrl installs only bundles that it can verify: either the bundle carries
a signature from a key that the device trusts, or you pass the bundle's hash.
Because the bundle hash covers every part of the bundle, Rugix Ctrl verifies
each block before writing it, so it can install a bundle while downloading it.
Here, the hash comes from the same release as the bundle, which is fine for
trying Rugix. In production, devices verify [signed
bundles](/docs/ctrl/updates/signed-updates) instead.

Install the bundle that matches the machine's architecture directly from its
URL:

```shell
URL="https://github.com/rugix/rugix-apps-examples/releases/latest/download/python-web-server-$(uname -m).rugixb"
rugix-ctrl apps install --bundle-hash "$(curl -fsSL "$URL-hash")" "$URL"
```

Rugix Ctrl streams the bundle, loads its container image into Docker, and
starts the app. List the installed apps to check its state:

```shell
rugix-ctrl apps list
```

The app reports the state `running`. Open `http://<machine>:8080` in a
browser, where `<machine>` is the machine's address, or run
`curl http://localhost:8080` on the machine itself.

## Package Your Own App

To package an app, you need _Rugix Bundler_, the tool that builds bundles,
and [Skopeo](https://github.com/containers/skopeo), which Rugix Bundler uses
to copy container images into the bundle. To keep this guide on one machine,
install both on the machine that runs Rugix Ctrl:

```shell
curl -fsSL "https://github.com/rugix/rugix/releases/latest/download/binaries-$(uname -m)-unknown-linux-musl.tar" \
  | tar -x -C /usr/local/bin ./rugix-bundler
apt-get install -y skopeo
```

In practice, you build bundles on a development machine or in CI and transfer
them to devices.

Create a directory for the app with a Compose file and a page to serve:

```shell
mkdir hello && cd hello
echo '<h1>Hello from version 1</h1>' > index.html
```

```yaml title="docker-compose.yml"
services:
  web:
    image: nginx:1.29-alpine
    restart: unless-stopped
    ports:
      - "8081:80"
    volumes:
      - ./index.html:/usr/share/nginx/html/index.html:ro
```

The restart policy lets Docker start the app again after a reboot.

Pack the app into a bundle:

```shell
rugix-bundler apps pack docker-compose --app hello --include index.html \
  docker-compose.yml ./hello-v1.rugixb > hello-v1.rugixb-hash
```

`--app` names the app, and `--include` adds files that the Compose file uses.
Rugix Bundler also copies the `nginx` image into the bundle, so a device can
install the app without access to a container registry. The command prints the
bundle hash, which the redirection saves next to the bundle.

Install the bundle:

```shell
rugix-ctrl apps install --bundle-hash "$(cat hello-v1.rugixb-hash)" hello-v1.rugixb
curl http://localhost:8081
```

The page shows `Hello from version 1`.

## Update the App

An update is a new bundle for the same app. Change the page and pack a second
bundle:

```shell
echo '<h1>Hello from version 2</h1>' > index.html
rugix-bundler apps pack docker-compose --app hello --include index.html \
  docker-compose.yml ./hello-v2.rugixb > hello-v2.rugixb-hash
rugix-ctrl apps install --bundle-hash "$(cat hello-v2.rugixb-hash)" hello-v2.rugixb
curl http://localhost:8081
```

Rugix Ctrl installs the bundle as generation 2 of `hello`, stops generation 1,
and starts generation 2. The page now shows `Hello from version 2`. If
generation 2 had failed to start, Rugix Ctrl would have returned to generation
1 on its own.

## Roll Back

Generation 1 is still on the machine. Return to it:

```shell
rugix-ctrl apps rollback hello
curl http://localhost:8081
```

The page shows `Hello from version 1` again. No download was needed, because
Rugix Ctrl only switched the active generation. To see all generations and
which one is active, run:

```shell
rugix-ctrl apps info hello
```

You have installed an app over the network, updated your own app, and rolled
it back.

## Next Steps

To manage apps on many devices,
[Nexigon](https://nexigon.cloud/?utm_source=rugix.org&utm_campaign=rugix-getting-started),
the fleet management platform from the creators of Rugix, installs and updates
apps from a central web interface. Its [Getting
Started](https://docs.nexigon.dev/getting-started?utm_source=rugix.org&utm_campaign=rugix-getting-started)
guide installs Nexigon Agent on a machine like this one. [Set Up Rugix
Apps](https://docs.nexigon.dev/software/apps?utm_source=rugix.org&utm_campaign=rugix-getting-started)
then explains how to enable the agent's Rugix Apps integration in
`/etc/nexigon/agent.toml`. That guide describes devices whose image includes
the agent, but the configuration applies to this machine as well. After
changing the configuration, restart the agent with
`systemctl restart nexigon-agent`.

Rugix Apps updates applications but leaves the operating system as it is. To
update the operating system as well, build a device image with [Rugix
Bakery](/docs/getting-started/rugix-bakery) or
[Yocto](/docs/getting-started/yocto).

[Application Management](/docs/ctrl/application-management/) covers Rugix Apps
in depth, including persistent app data, app configuration, and other kinds of
workloads besides Docker Compose.
