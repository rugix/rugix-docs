---
title: Encrypted Updates
order: 55
---

Some updates carry content that must stay confidential, such as proprietary model weights, licensed third-party binaries, or calibration data.
TLS protects a bundle only while it is downloaded. Before and after that, bundles sit on build servers, content delivery networks, operator laptops, and USB sticks, where anyone who copies the file can read it.
Encrypted bundles stay confidential wherever they go: only devices that hold a matching key can decrypt them.

Encryption complements [signatures](../signed-updates). A signature shows who created a bundle and that nobody changed it. Encryption decides who can read it. Encrypted bundles still need to be signed, because a key that decrypts a bundle could also be used to create one.

## How Encryption Works

A bundle is encrypted with a random _content key_.
Encryption covers the bundle header with the manifest, the payload headers with their block hashes, and every payload block.
Without the content key, a bundle reveals its signatures, its encryption parameters, and the number and sizes of its payloads, but nothing about what it installs and where.
The encryption parameters identify the content key without revealing it, so observers can tell which bundles share a content key.
Because Rugix Ctrl still verifies each block as it reads it, encrypted bundles support streaming installation, deduplication, compression, and [delta updates](../delta-updates) like any other bundle.

A bundle does not say who may decrypt it.
Instead, a _key envelope_ wraps the content key for its recipients: devices or customers that hold a _pre-shared key_.
Envelopes are small files, delivered separately from the bundle or embedded into it.
Adding an envelope changes neither the bundle hash nor its signatures, so a single signed bundle can serve any number of audiences: to give an audience access, you give it an envelope.

The signed header of a bundle contains a _commitment_ to the content key, a value that identifies the key without revealing it.
Rugix Ctrl decrypts a bundle only after it has verified the signatures or the [bundle hash](../update-bundles#installing-a-bundle), and accepts a content key only if it matches the commitment.
This way, a corrupted or forged envelope can only make an installation fail. It cannot make a bundle decrypt to anything other than its signed content.
Envelopes need neither protection nor signatures: they are useless without a pre-shared key and cannot change what a device installs.

## Encrypting Bundles

Encrypting a bundle starts with a content key, which Rugix Bundler generates:

```shell
rugix-bundler encryption generate-content-key release.key
```

Keep content keys secret. Anyone with a content key can decrypt every bundle encrypted with it.
Keep them for as long as you may want to give new audiences access to the bundles, because creating an envelope requires the content key.
Several bundles can share a content key, for example the full and the delta bundle of a release, so that one envelope serves all of them.

To encrypt a bundle, pass the content key to `rugix-bundler bundle`:

```shell
rugix-bundler bundle --encrypt-with release.key bundle/ update.rugixb
```

`rugix-bundler apps pack` takes the same option.
Every payload of an encrypted bundle needs a [block encoding](../update-bundles#block-encoding), so that Rugix Ctrl can verify it block by block.
Bundles are encrypted with AES-256-GCM by default. On devices whose processors lack AES instructions, such as the Raspberry Pi 4 and older Raspberry Pi models, `--cipher chacha20-poly1305` selects ChaCha20-Poly1305, which is faster there.

Sign the encrypted bundle [as usual](../signed-updates#signing-bundles).

### Creating Key Envelopes

Devices decrypt bundles with a pre-shared key, which Rugix Bundler also generates:

```shell
rugix-bundler encryption generate-psk fleet.psk
```

The command prints the key's identifier, by which envelopes name their recipients. `rugix-bundler encryption psk-id fleet.psk` prints it again.
Identifiers reveal nothing about a key, but they do show which envelopes are for the same key.

A key envelope wraps a content key for one or more pre-shared keys:

```shell
rugix-bundler encryption create-envelope --content-key release.key --psk fleet.psk fleet.rugixk
```

`rugix-bundler encryption inspect-envelope fleet.rugixk` shows the commitment of the wrapped content key and the identifiers of the recipients.
`rugix-bundler inspect` shows the commitment of a bundle, so you can check which envelope belongs to which bundle.

You can deliver an envelope alongside the bundle or embed it, so that a single file is all a device needs, for example on a USB stick:

```shell
rugix-bundler encryption embed-envelope update.rugixb fleet.rugixk update-fleet.rugixb
```

### Delta Updates

`rugix-bundler delta` decrypts the old and the new bundle and encrypts the delta bundle:

```shell
rugix-bundler delta --old-content-key old.key --new-content-key release.key \
    --encrypt-with release.key old.rugixb update.rugixb delta.rugixb
```

A delta bundle contains the new release, so Rugix Bundler refuses to create one from encrypted bundles without `--encrypt-with`.
Encrypting it with the content key of the new bundle lets the same envelopes serve both.

### Inspecting and Unpacking

`rugix-bundler inspect`, `unpack`, and `extract` take the content key of an encrypted bundle with `--content-key`.
Without it, `rugix-bundler inspect` shows only the encryption parameters and the number of embedded envelopes.

## Configuring Devices

Rugix Ctrl decrypts bundles with the pre-shared keys configured in `/etc/rugix/ctrl.toml`:

```toml title="/etc/rugix/ctrl.toml"
[[encryption.keys]]
type = "pre-shared"
path = "/run/rugix/mounts/data/keys/fleet.psk"
```

Store pre-shared keys outside the system partitions, for example on the data partition, and make them readable by root only.
A key in the system image ends up in every copy of the image, and a device that rolls back to an older system would lose a key that a newer system brought along.

To install an encrypted bundle, pass its envelope with `--key-envelope`:

```shell
rugix-ctrl update install --key-envelope fleet.rugixk https://updates.example.com/update.rugixb
```

`rugix-ctrl apps install` and `rugix-ctrl bundle inspect` take the same option, which may be repeated.
Rugix Ctrl also uses the envelopes embedded in a bundle, so bundles with an embedded envelope install without the option.
Rugix Ctrl tries the envelopes that wrap the bundle's content key for one of the configured pre-shared keys and skips invalid ones. If none yields the content key, the installation fails before Rugix Ctrl writes anything.

Rugix Ctrl decrypts a bundle only once its header is authentic: its signatures must satisfy the [signature settings](../signed-updates#configuring-signature-verification-on-devices), or its hash must be given with `--bundle-hash`.
`--insecure-skip-bundle-verification` therefore does not apply to encrypted bundles, and `rugix-ctrl bundle inspect` shows the content of an encrypted bundle only if its signatures satisfy the signature settings.

Versions of Rugix Ctrl without encryption support reject encrypted bundles.
If devices can roll back to a system with such a version, keep a way to update them with unencrypted bundles.

## Keeping Content Confidential

Every holder of a pre-shared key can decrypt every bundle whose envelope names that key.
If an attacker extracts the key from one device, all bundles wrapped for it are exposed.
To limit the damage, use separate pre-shared keys for separate product lines or customers, and wrap new content keys only for the keys that should have access.
To replace a key, distribute the new key to the devices and wrap new content keys for the new key only, once all devices have it.

Encryption protects bundles, not the installed software.
Rugix Ctrl writes decrypted payloads to the device, where measures of the device itself protect them, such as secure boot and an [encrypted data partition](../../state-management/#data-partition-driver).

Encryption also does not hide how a device downloads a bundle.
When Rugix Ctrl installs a bundle over HTTP and reuses blocks that the device already has, the byte ranges it requests show the server which parts of a release changed.

## Reference

Encrypted bundles use the following algorithms:

| Purpose | Algorithm |
| --- | --- |
| Encryption of headers and blocks | AES-256-GCM or ChaCha20-Poly1305 |
| Key derivation | HKDF-SHA-512 with a random salt per bundle |
| Key commitment | HMAC-SHA-512, 64 bytes |
| Wrapping for pre-shared keys | AES-256-KW (RFC 3394) with a key derived by HKDF-SHA-512 |

Content keys and pre-shared keys have 256 bits and are stored as PEM files labeled `RUGIX CONTENT KEY` and `RUGIX PRESHARED KEY`.
Rugix Ctrl accepts at most 16 key envelopes per installation and per bundle, each at most 64 KiB in size.
