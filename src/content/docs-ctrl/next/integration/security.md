---
title: Securing Your Product
order: 40
---

Rugix Ctrl verifies every update before it installs it, but some of its protections depend on how your product is built and configured. Which root certificates a device trusts, which versions it refuses, and whether its data is encrypted are decisions that only you can make. This guide walks through the decisions that a production device needs.

The [Rugix security model](https://github.com/rugix/rugix/blob/main/SECURITY-MODEL.md) describes what Rugix protects, against whom, and under which assumptions. It lists requirements for integrators, R1 to R14, which the sections below follow in order. Use the model for your product's risk assessment and this guide to meet its requirements.

## Require Signed Updates

Configure the root certificates or signature policies that devices trust in `/etc/rugix/ctrl.toml`, as described in [Signed Updates](../../updates/signed-updates#configuring-signature-verification-on-devices). Without them, Rugix Ctrl refuses to install anything.

Rugix Ctrl offers options that replace or skip its checks for development and recovery: `--insecure-skip-bundle-verification`, `--root-cert`, `--skip-compatibility-check`, `--insecure-allow-downgrade`, and `dangerously-insecure = true` in the [privileged daemon's](../../reference/privileged-daemon) configuration. Do not use them on production devices, and make sure that no script of your product passes them.

`--bundle-hash` replaces the signature check with a comparison against a hash that you supply. Use it only with a hash from a source that an attacker cannot influence, such as a backend that authenticates itself to the device independently of the bundle's delivery. A hash taken from the same server as the bundle protects nothing.

## Set Up a Signing PKI

The signing keys decide what your devices run. Every key whose signature satisfies a device's signature policy can make the device run arbitrary code as root: through update handlers in system bundles or through the workloads of app bundles. A key meant only for apps is therefore as powerful as any other, and you need to protect all of them alike.

- **Use a dedicated CA for update signing.** Devices trust every certificate that chains to a configured root. A general-purpose company CA lets anyone it issues a code-signing certificate to sign your updates.
- **Use a separate root per product or product line.** Devices of one product then refuse bundles for another product outright, independently of [rollback protection](../../updates/rollback-protection).
- **Keep signing keys in an HSM or a protected CI environment.** [External signing](../../updates/signed-updates#external-signing) and [HSM signing with Rugix Bakery](/docs/bakery/next/advanced/hsm-signing) keep the private key out of build machines.
- **Issue short-lived signer certificates** with the code-signing extended key usage, as shown in [Creating a Self-Signed CA](../../updates/signed-updates#creating-a-self-signed-ca).
- **Consider requiring several signatures.** A [policy that requires independent keys](../../updates/signed-updates#requiring-multiple-signatures), each under its own root, means that one stolen key cannot sign updates on its own.

Rugix Ctrl does not check certificate revocation. Expiry, root rotation, and multi-signature policies take its place, so plan them before your devices ship.

### Choosing Signer Certificate Validity

Devices check the validity of a signer certificate when they install a bundle, not when it was signed. Once the certificate expires, a bundle that depends on it can no longer be installed, unless another of its signatures satisfies a policy. Choose a validity that covers how long a bundle stays in distribution, for example on USB drives for service technicians. Alternatively, sign bundles again before their certificates expire: adding a signature does not change the bundle hash.

A short validity limits how long a stolen signer key is useful. Renew signer certificates well before they expire, so that a delayed renewal never blocks a release.

### Rotating Roots

To replace a root certificate without reprovisioning devices:

1. Ship a full system update that trusts both the old and the new root.
2. Sign later bundles under the new root.
3. Once all devices have the update, ship an update that removes the old root. In the same update, raise `minimum-system` to its version, so that the earlier update, which still trusts the old root, cannot be installed again.

### Recovering from a Key Compromise

If a signing key is compromised, remove the root that it chains to with an update that satisfies the signature policy already on the devices, and raise `minimum-system` in the same update. Compromised signer certificates under other roots remain valid until they expire.

This only works if a trusted update path survives the compromise. Provision a recovery route in advance that stays usable after the losses you plan for:

- A policy whose signer requirements no single key can match limits what one stolen key can sign, but it also blocks recovery if a required key is lost.
- A second policy for offline recovery keys keeps recovery possible. It is another way to authorize any bundle, so it needs the strongest custody, ideally several offline keys under separate roots.

If no trusted update path remains, devices must be reprovisioned.

## Enable Rollback Protection

An old bundle keeps its valid signature after you fix a vulnerability in a newer release. To keep devices from installing it again, declare the version and products of every bundle and configure each device's product and minimum versions, as described in [Rollback Protection](../../updates/rollback-protection).

Installing a newer version does not raise the minimum by itself. When a release fixes a vulnerability, ship a `ctrl.toml` with `minimum-system` set to that release, or raise the minimum of the affected app. The [compatibility checks](../../updates/compatibility) additionally refuse updates that do not fit the device's installed components.

## Keep Configuration in the System Image

Rugix Ctrl's configuration decides what a device trusts, so it must not be writable by anything but root. Ship `/etc/rugix/ctrl.toml`, `/etc/rugix/daemon.toml`, the hooks in `/etc/rugix/hooks`, and the component declarations as part of the system image. Do not declare their paths as [persistent state](../../state-management/), and keep the overlay in its default `discard` mode in production, so that changes outside persistent paths disappear on every boot.

Store pre-shared keys for [encrypted updates](../../updates/encrypted-updates#configuring-devices) on the data partition instead, readable by root only, as that page explains.

## Keep the Clock Correct

Signer certificates are checked against the device clock. A clock set back makes expired certificates valid again; a clock set forward makes every certificate invalid and blocks updates. Keep the clock correct with authenticated time synchronization or a real-time clock, and protect the time source like the rest of the system.

## Trust HTTPS Servers

When Rugix Ctrl downloads bundles over HTTPS, it verifies the server's certificate against the operating system's trust store. Install and update `ca-certificates`, and add the certificates of any private CA that your update servers use. Bundle integrity does not depend on TLS, but TLS keeps others from serving bundles in place of your server.

## Restrict the Privileged Daemon

Members of the [privileged daemon's](../../reference/privileged-daemon) socket group can install authentic bundles. This has effects beyond writing data: installing an app activates it, and installing a system update reboots into it unless the client chooses otherwise. Add only trusted users and services to the group, and enable optional operations, such as factory resets and commits, only where your device's workflow needs them.

## Protect App Services

[Exports](../../application-management/exports) declare services that an app offers, but they carry no authentication. Bind exported services to `127.0.0.1` and make them reachable only through a tool that authenticates its users, such as an authenticated reverse proxy or a fleet management tunnel.

## Protect Against Physical Access

Where attackers can reach a device's console or storage, Rugix's protections depend on the boot integrity of your platform:

- Enable secure boot with a verified root filesystem, and a bootloader that does not allow changes to the kernel command line. Rugix Bakery's verified image rules and the guides for [Raspberry Pi](/blog/raspberry-pi-secure-boot) show examples.
- Encrypt the data partition with the [`luks2-tpm2` driver](../../state-management/#tpm-20-encryption), bound to PCRs that reflect secure boot, such as PCR 7. Encryption keeps data confidential but does not detect modification; add integrity protection, for example with dm-integrity through a [custom driver](../../state-management/#custom-driver), if your product needs it.
- Leave `rugix.init.shell_on_error` unset on the [kernel command line](../../reference/kernel-command-line), so that a failed boot does not offer a root shell.

## Check Updates Before Committing

A full system update boots once on trial and is rolled back unless it is committed. Add [pre-commit hooks](../../reference/hooks#example-pre-commit-health-check) that check your device's essential functions, including its ability to receive further updates, so that a faulty update never becomes permanent.

[Incremental updates](../../updates/incremental-updates) and update handlers change the running system without a trial boot. Make them safe to repeat and their side effects recoverable.

## Decommission Devices

Before you decommission or transfer a device, run `rugix-ctrl data wipe`. On an encrypted data partition, it destroys the key, which makes the old data unrecoverable. On a plain partition, flash storage may still hold old data after a wipe, so use encryption wherever data must be unrecoverable. Erase data outside the data partition with the means of your platform.

## Keep Rugix Up to Date

Silitics fixes vulnerabilities in the newest minor release of Rugix. Ship fixed versions in your product's updates, watch the [security advisories](https://github.com/rugix/rugix/security/advisories), and add the CycloneDX SBOMs of each release to your vulnerability monitoring.

Verify release assets before you build them into your product. Each release carries build provenance that shows it was built by Rugix's release workflow from the release tag:

```shell
gh attestation verify rugix-ctrl-musl_1.6.0_amd64.deb \
  --repo rugix/rugix \
  --signer-workflow rugix/rugix/.github/workflows/build.yml \
  --source-ref refs/tags/v1.6.0
```

Rugix does not harden the rest of your operating system. Do not ship example images, images built with Rugix Bakery's development defaults, or systems set up with the installer script from Rugix's repository as products.

## Encrypt Confidential Content

Signatures do not keep a bundle's content secret. If your updates carry confidential content, such as proprietary models or licensed binaries, [encrypt them](../../updates/encrypted-updates). Every device that holds a pre-shared key can decrypt every bundle wrapped for that key, so use separate keys per product line or customer to limit what one extracted key exposes.
