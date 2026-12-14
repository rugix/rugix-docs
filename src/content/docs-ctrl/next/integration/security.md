---
title: Securing Your Product
order: 40
---

Rugix Ctrl authenticates every update before it installs it, but some of its protections depend on how your product is built and configured. Which root certificates a device trusts, which versions it refuses, and whether its data is encrypted are decisions that only you can make. This guide walks through the decisions that a production device needs.

The [Rugix security model](https://github.com/rugix/rugix/blob/main/SECURITY-MODEL.md) describes what Rugix protects, against whom, and under which assumptions. It lists what integrators must do, which the sections below explain. Use the model for your product's risk assessment and this guide to meet its requirements.

## Require Signed Updates

Configure the root certificates or signature policies that devices trust in `/etc/rugix/ctrl.toml`, as described in [Signed Updates](../../updates/signed-updates#configuring-signature-verification-on-devices). Without them, signatures authenticate nothing, and Rugix Ctrl installs only bundles that root explicitly authorizes with one of the options below.

Rugix Ctrl offers options that replace or skip its checks for development and recovery, for example `--insecure-skip-bundle-verification`, `--root-cert`, `--insecure-allow-downgrade`, and `dangerously-insecure = true` in the [privileged daemon's](../../reference/privileged-daemon) configuration. Do not use them on production devices, and make sure that no script of your product passes them.

`--bundle-hash` replaces the signature check with a comparison against a hash that you supply. The hash is then the only thing that decides what the device installs, so it must come from a source that an attacker cannot influence, such as a backend that authenticates itself to the device independently of the bundle's delivery. A hash fetched from the same server as the bundle protects nothing, even over HTTPS.

## Set Up a Signing PKI

The signing keys decide what your devices run. Every key whose signature satisfies a device's signature policy can make the device run arbitrary code as root: through update handlers in system bundles or through the workloads of app bundles. A key meant only for apps is therefore as powerful as any other, and you need to protect all of them alike.

Start with who may authorize a release:

- **Use a dedicated CA for update signing.** Devices accept every valid end-entity certificate that chains to a configured root and permits digital signatures, including certificates without extended key usage. The root therefore decides who can sign your updates. A general-purpose company CA would let most certificates it issues sign them.
- **Use a separate root per product or product line.** Devices of one product then refuse bundles for another product outright, independently of [rollback protection](../../updates/rollback-protection).
- **Consider requiring several signatures.** A [policy that requires independent keys](../../updates/signed-updates#requiring-multiple-signatures), each under its own root, means that one stolen key cannot sign updates on its own.

Then decide how signer certificates are issued and keys are kept:

- **Limit the validity of signer certificates,** as described below, and issue them preferably with the code-signing extended key usage, as shown in [Creating a Self-Signed CA](../../updates/signed-updates#creating-a-self-signed-ca).
- **Keep signing keys in an HSM or a protected CI environment.** [External signing](../../updates/signed-updates#external-signing) and [HSM signing with Rugix Bakery](/docs/bakery/next/advanced/hsm-signing) keep the private key out of build machines.

Rugix Ctrl checks revocation only against [certificate revocation lists](../../updates/signed-updates#revoking-certificates) (CRLs) in its configuration, which reach devices with an update. Expiry, revocation, root rotation, and multi-signature policies together limit what a stolen key can do, so plan them before your devices ship.

### Choosing Signer Certificate Validity

Devices check the validity of a signer certificate when they install a bundle, not when it was signed. Once a certificate expires, its signature no longer counts, and the bundle installs only if its remaining valid signatures together satisfy a policy. Choose a validity that covers how long a bundle stays in distribution, for example on USB drives for service technicians. Alternatively, sign bundles again before their certificates expire: adding a signature does not change the bundle hash.

The validity is a tradeoff. A shorter validity limits how long a stolen signer key is useful on devices that have not received a CRL revoking its certificate, for example because they are offline, but it also means signing bundles again more often. Signing again can run automatically, for example in the CI pipeline that publishes bundles. Renew signer certificates well before they expire, so that a delayed renewal never blocks a release.

### Rotating Roots

To replace a root certificate without reprovisioning devices:

1. Ship a full system update that trusts both the old and the new root. If you have enabled revocation checking, include CRLs for every issuing CA in both chains. Sign it so that it satisfies the policy that devices have now, which means under the old root.
2. Wait until devices have booted and committed this update. Only then do they accept bundles signed under the new root.
3. Sign later bundles under the new root.
4. Once all devices have the update, ship an update that removes the old root. In the same update, raise `minimum-system` to its version, so that the earlier update, which still trusts the old root, cannot be installed again.

Until a later full update overwrites it, the spare slot still holds the previous system, with its own trusted roots and minimum versions. A device boots it only if the trial boot of the following update fails.

### Recovering from a Key Compromise

A compromised key raises two separate questions: how to stop devices from accepting it, and what to do with devices that may already have installed a malicious bundle.

To stop devices from accepting a stolen signer key, [revoke its certificates](../../updates/signed-updates#revoking-certificates) and ship the CRL in an update that satisfies the signature policy already on the devices without the stolen key. Raise `minimum-system` in the same update, so that earlier updates without the CRL cannot be installed again. Devices accept the stolen key until they have installed this update. Revocation also applies only when a bundle is installed: app generations installed from bundles that the stolen key signed stay installed and can still be activated, so remove them. A CRL cannot revoke a root, and the thief of a root's key can issue new certificates. If a root's key is stolen, remove the root with such an update instead.

This only works if a trusted update path survives the compromise. Provision a recovery route in advance that stays usable after the losses you plan for:

- A policy whose signer requirements no single key can match limits what one stolen key can sign, but it also blocks recovery if a required key is lost.
- A second policy for offline recovery keys keeps recovery possible. It is another way to authorize any bundle, so it needs the strongest custody, ideally several offline keys under separate roots.

If no trusted update path remains, devices must be reprovisioned.

A device that installed a bundle signed with the stolen key ran the attacker's code as root. It may no longer follow any policy, so an update cannot reliably repair it. Identify such devices, for example from the versions they report to your fleet management, and reprovision them.

## Enable Rollback Protection

An old bundle keeps its valid signature after you fix a vulnerability in a newer release. To keep devices from installing it again, declare the version and products of every bundle and configure each device's product and minimum versions, as described in [Rollback Protection](../../updates/rollback-protection). `minimum-system` applies to full and incremental system updates, and `minimum-apps` sets a minimum for each app.

Installing a newer version does not raise the minimum by itself. When a release fixes a vulnerability, ship a `ctrl.toml` with `minimum-system` set to that release, or raise the minimum of the affected app. An app that is already running below a raised minimum keeps running until you update it.

## Keep Configuration in the System Image

Rugix Ctrl's configuration decides what a device trusts, so it must not be writable by anything but root. Ship `/etc/rugix/ctrl.toml`, `/etc/rugix/daemon.toml`, `/etc/rugix/system.toml`, the [state configuration](../../state-management/) and the hooks in `/etc/rugix/hooks` as part of the system image. Do not declare their paths as persistent state. Keep the overlay in its default `discard` mode in production, and do not set the `force-persist-overlay` flag, so that changes outside persistent paths disappear on every boot.

Files in persistent paths survive reboots, so a compromised service can change the files it can write there. Services that read them should treat them as written by that service.

CRLs can live in a persistent directory, readable and writable by root only, so that a service can update them between updates. Rugix Ctrl authenticates them with the issuer keys in each certificate chain, as [Updating CRLs Between Updates](../../updates/signed-updates#updating-crls-between-updates) describes.

Store pre-shared keys for [encrypted updates](../../updates/encrypted-updates#configuring-devices) on the data partition instead, readable by root only, as that page explains. Rugix Ctrl warns if others can access a key file, but it does not refuse to use it.

## Keep the Clock Correct

Signer certificates are checked against the device clock. A clock set back can make an expired certificate valid again, and a clock set forward can make current certificates expire early and block updates. Keep the clock correct with authenticated time synchronization or a real-time clock, and protect the time source like the rest of the system.

## Trust HTTPS Servers

When Rugix Ctrl downloads bundles over HTTPS, it verifies the server's certificate against the operating system's trust store. Install and update `ca-certificates`, and add the certificates of any private CA that your update servers use. TLS authenticates the server and keeps others on the network from reading or replacing the download. What the device installs, however, is decided by the bundle's signatures, not by the server.

## Restrict the Privileged Daemon

Members of the [privileged daemon's](../../reference/privileged-daemon) socket group can install authentic bundles. This has effects beyond writing data: installing an app activates it unless the client stages it, and installing a system update reboots into it unless the client chooses otherwise, even with the `system-reboot` feature disabled. Clients can also make the device download from any URL that the device can reach, including addresses on networks that the client itself cannot reach.

Add only trusted users and services to the group, and enable optional operations, such as factory resets and commits, only where your device's workflow needs them.

## Protect App Services

Apps declare the services they offer, such as web interfaces, as [exports](../../application-management/exports). Rugix Ctrl does not make these services reachable itself; exports are metadata for other tools, such as remote access or fleet management tools, which can. You are responsible for these tools: make sure that they expose services only to authenticated users. Bind the services to `127.0.0.1`, so that they are reachable only through such tools.

## Protect Against Physical Access

Where attackers can reach a device's console or storage, Rugix's protections depend on the boot integrity of your platform:

- Enable secure boot with a verified root filesystem, and a bootloader that does not allow changes to the kernel command line. Rugix Bakery's verified image rules and the guide for [Raspberry Pi](/blog/raspberry-pi-secure-boot) show examples.
- Encrypt the data partition with the [`luks2-tpm2` driver](../../state-management/#tpm-20-encryption), bound to PCRs that reflect secure boot, such as PCR 7. Encryption keeps data confidential but does not detect modification. If your product needs to detect deliberate modification of the data partition, add integrity protection with a [custom driver](../../state-management/#custom-driver), for example dm-integrity with a keyed hash. Plain checksums only detect accidental corruption.
- Leave `rugix.init.shell_on_error` unset on the [kernel command line](../../reference/kernel-command-line), so that a failed boot does not offer a root shell.

## Check Updates Before Committing

A full system update boots once on trial and is rolled back unless it is committed. Add [pre-commit hooks](../../reference/hooks#example-pre-commit-health-check) that check your device's essential functions, including its ability to receive further updates. A failing hook blocks the commit, so the device returns to the previous system on its next reboot.

Slot rollback covers only the slots. [Incremental updates](../../updates/incremental-updates) change the running system in place, and update handlers can change anything, so their effects stay even if the device reboots. Make them safe to repeat and their side effects recoverable.

## Decommission Devices

Before you decommission or transfer a device, wipe its data partition:

```shell
rugix-ctrl data wipe --yes
```

The command reboots the device, which wipes and recreates the data partition during the next boot. Confirm that the device came back up with a fresh data partition before you hand it over.

With a built-in LUKS2 driver, the wipe destroys the partition's key, which makes the old data unrecoverable. A [custom driver](../../state-management/#custom-driver) wipes with its own `wipe-script`. On a plain partition, flash storage may still hold old data after a wipe, so use encryption wherever data must be unrecoverable. Erase data outside the data partition with the means of your platform.

A [factory reset](../../state-management/#factory-reset) with `rugix-ctrl state reset` is different: it returns state to its defaults but keeps the partition and its key.

## Keep Rugix Up to Date

The [security policy](https://github.com/rugix/.github/blob/main/SECURITY.md#supported-versions) states which releases receive security fixes. Ship fixed versions in your product's updates, watch the [security advisories](https://github.com/rugix/rugix/security/advisories), and add the CycloneDX SBOMs of each release to your vulnerability monitoring.

Verify release assets before you build them into your product. From Rugix 1.6.0 on, each release carries build provenance that shows it was built by Rugix's release workflow from the release tag:

```shell
gh attestation verify rugix-ctrl-musl_1.6.0_amd64.deb \
  --repo rugix/rugix \
  --signer-workflow rugix/rugix/.github/workflows/build.yml \
  --source-ref refs/tags/v1.6.0
```

Earlier releases have only `SHA256SUMS`, which detects damaged downloads but not replaced ones.

Rugix does not harden the rest of your operating system. Do not ship example images, images built with Rugix Bakery's development defaults, or systems set up with the installer script from Rugix's repository as products.

## Encrypt Confidential Content

Signatures do not keep a bundle's content secret. If your updates carry confidential content, such as proprietary models or licensed binaries, [encrypt them](../../updates/encrypted-updates). Every device that holds a pre-shared key can decrypt every bundle wrapped for that key, so use separate keys per product line or customer to limit what one extracted key exposes. Keep content keys as secret as the content: anyone who has one can decrypt the bundles that use it.
