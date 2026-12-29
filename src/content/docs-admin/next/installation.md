---
title: Installation
description: Add Rugix Admin to a system image with Rugix Bakery, NixOS, or Yocto.
order: 2
---

Install Rugix Admin as part of the system image whenever possible. This keeps
the interface and its service definition versioned with the rest of the device
software. Rugix provides integrations for Rugix Bakery, NixOS, and Yocto; a standalone
installer is also available for evaluating Rugix Admin on an existing system.

Rugix Admin 0.6.0 requires Rugix Ctrl 1.4.0 or later. Upgrade Rugix Ctrl before
upgrading Rugix Admin. Rugix Admin 0.5.0 uses the application inspection format
of Rugix Ctrl 1.3.x and cannot display application details with Rugix Ctrl 1.4.0.

## Install on NixOS

The Rugix Admin flake exports `nixosModules.rugix-admin` and packages for x86-64
and AArch64 Linux. The package builds and embeds the frontend; the module imports
the Rugix service module and enables its privileged daemon. Admin listens on
loopback by default, and daemon operations must be enabled explicitly.

See [Nix Integration](https://github.com/rugix/rugix-admin/blob/main/nix/README.md)
for a complete module configuration and build commands. These flake outputs
are available starting with Rugix Admin 0.6.0.

## Install with Rugix Bakery

### Prerequisites

You need a [Rugix Bakery project](/docs/bakery/projects) whose system uses
systemd. If you are starting a new project, follow the
[Build Your First Image](/docs/getting-started/rugix-bakery) guide first.

### Add Rugix Admin to a System Image

Add the `rugix-extra` repository to `rugix-bakery.toml`:

```toml title="rugix-bakery.toml"
[repositories]
rugix-extra = { git = "https://github.com/rugix/rugix-extra.git", branch = "v0.9" }
```

For production builds, pin the repository to a known revision with `rev`. See
[Repositories](/docs/bakery/repositories) for the available version selectors.

Apply the Rugix Admin and privileged Rugix Ctrl daemon recipes in the layer used
by your system:

```toml title="layers/customized.toml"
recipes = [
    "core/rugix-ctrl-daemon",
    "rugix-extra/rugix-admin",
]

[parameters."core/rugix-ctrl"]
version = "v1.4.0"

[parameters."rugix-extra/rugix-admin"]
source = "v0.6.0"
```

Pin both releases to keep their application inspection formats compatible.
The daemon recipe installs the privileged service required by Rugix Admin. See
[Configuration](../configuration) to select the available operations.

Build the system image as usual:

```sh
./run-bakery bake image <system>
```

Install the resulting image through your normal provisioning workflow.

## Install with Yocto

The `meta-rugix` layer currently packages Rugix Admin 0.5.0 with Rugix Ctrl
1.3.x. The following instructions install that pair. Rugix Admin 0.6.0 requires
updated recipes for both components.

For a Yocto image that already integrates Rugix Ctrl, use the official
[`meta-rugix`](https://github.com/rugix/meta-rugix) layer and add Rugix Admin
to the image:

```bitbake title="conf/local.conf"
IMAGE_INSTALL:append = " rugix-admin"
```

The recipe builds Rugix Admin and its embedded browser interface from a pinned
source revision. It also pulls in the privileged Rugix Ctrl daemon. Both
systemd services are enabled automatically.

Rugix Admin listens on the loopback interface by default. The daemon also uses
safe policy defaults: installation and status queries are available, while
optional operation families remain disabled until explicitly enabled. Follow
the [Yocto integration guide](/docs/ctrl/integration/build-systems/yocto) to
integrate Rugix Ctrl and see [Configuration](../configuration) before exposing
the interface or enabling additional operations.

## Open the Interface

Rugix Admin listens on the device's loopback interface by default. From the
device, open:

```text
http://127.0.0.1:7492/
```

To connect from another machine, first choose a trusted listen address as
described in [Configuration](../configuration#listen-address). For the
upcoming release, add any host name you use to connect to the
[allowed hosts](../configuration#allowed-hosts).

Check the service and follow its logs with:

```sh
systemctl status rugix-admin.service
journalctl -u rugix-admin.service -f
```

:::caution
Rugix Admin does not provide authentication or TLS. Do not expose port `7492`
to an untrusted network. Read the [secure deployment guidance](../security)
before deploying the service in production.
:::

## Install on an Existing System

For evaluation on an existing system, the Rugix Admin repository also provides
a standalone installer. It supports Debian-based systems with `apt-get` and
systemd on x86-64, 64-bit Arm, and 32-bit Arm devices.

Before using it, make sure that:

- the device uses systemd and has `apt-get` available;
- the device can download release assets from GitHub; and
- you have root access to install binaries and system services.

Download the installer from the Rugix Admin repository and inspect it before
running it as root:

```sh
curl -fL https://raw.githubusercontent.com/rugix/rugix-admin/main/installer/install-rugix-admin.sh \
  -o install-rugix-admin.sh
less install-rugix-admin.sh
sudo bash install-rugix-admin.sh
```

The installer downloads the latest stable release by default. Pass an exact
release tag as the first argument to install a specific version:

```sh
sudo bash install-rugix-admin.sh v0.6.0
```

Set `RUGIX_CTRL_VERSION` to an exact tag or a stable major-version selector
when the installer also needs to install Rugix Ctrl. It defaults to `v1`:

```sh
sudo env RUGIX_CTRL_VERSION=v1.4.0 \
  bash install-rugix-admin.sh v0.6.0
```

The installer then:

1. installs the latest stable Rugix Ctrl 1.x Debian package when `rugix-ctrl`
   is not already installed;
2. installs the `rugix-admin` binary at `/usr/bin/rugix-admin`;
3. creates the `rugix-daemon` system group when needed;
4. creates `/etc/rugix/daemon.toml` with system commit and reboot enabled
   when that file does not already exist;
5. installs and enables `rugix-ctrl-daemon.service` and
   `rugix-admin.service`; and
6. starts both services.

An existing `rugix-ctrl` installation and `/etc/rugix/daemon.toml` are
preserved. Upgrade an existing Rugix Ctrl installation to 1.4.0 or later
separately before installing Rugix Admin 0.6.0. The controls visible in Rugix
Admin reflect the policy that was already configured on the device.

To select different features on a fresh installation, set
`RUGIX_DAEMON_FEATURES` to a comma-separated list. The available names are
`system-commit`, `system-reboot`, `factory-reset`, and `app-lifecycle`.
An empty value disables all four. For example, to enable application
management alongside system commit and reboot, run:

```sh
sudo env RUGIX_DAEMON_FEATURES=system-commit,system-reboot,app-lifecycle \
  bash install-rugix-admin.sh
```

On an existing installation, change the policy in `/etc/rugix/daemon.toml`
and restart `rugix-ctrl-daemon.service`.

For binaries that support `allowed-hosts`, set `RUGIX_ADMIN_ALLOWED_HOSTS` to
comma-separated names without ports. For example, set
`RUGIX_ADMIN_ALLOWED_HOSTS=device.local` to allow requests addressed to
`device.local`. The installer writes the list when `/etc/rugix/admin.toml`
is absent. For an existing file, edit
[`allowed-hosts`](../configuration#allowed-hosts) directly.

## Shell Completion

You can complete options such as `--address` and `--log-level` without starting the Rugix Admin HTTP service.

Run `rugix-admin completions --help` to check that your version supports completion.
You can also download the script for your shell from the [matching release](https://github.com/rugix/rugix-admin/releases).
Save it at the destination shown below instead of generating it. For example, rename `rugix-admin.zsh` to `_rugix-admin` in `~/.zfunc/`.

Choose the commands for your shell. For Bash, enable `bash-completion` first.

```bash
mkdir -p ~/.local/share/bash-completion/completions
rugix-admin completions bash > ~/.local/share/bash-completion/completions/rugix-admin
```

For Fish, save the script in the user completions directory.

```fish
mkdir -p ~/.config/fish/completions
rugix-admin completions fish > ~/.config/fish/completions/rugix-admin.fish
```

For Zsh, save the script in a directory on `fpath`.

```zsh
mkdir -p ~/.zfunc
rugix-admin completions zsh > ~/.zfunc/_rugix-admin
```

In `~/.zshrc`, add `fpath=(~/.zfunc $fpath)` before calling `compinit`. If you haven't enabled completion yet, follow that line with `autoload -Uz compinit && compinit`.

Open a new shell. For example, type `rugix-admin --add` and press Tab. Regenerate manually installed scripts when you upgrade Rugix Admin.
