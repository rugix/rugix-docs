---
title: Signed Updates
order: 50
---

When updates are installed from untrusted sources, such as user-provided update bundles, it is important to verify that updates are genuine and have not been tampered with.
To this end, Rugix Ctrl supports _embedded signatures_ in update bundles.

Embedded signatures are based on the widely-adopted [_Cryptographic Message Syntax_ (CMS) standard](https://datatracker.ietf.org/doc/html/rfc5652), which supports certificate-based signature verification.
This allows existing CA infrastructure to be reused for signing and verifying update bundles.
Updates can also be signed using the PKCS#11 interface, which allows for secure key storage in _Hardware Security Modules_ (HSMs).

## Verification Is Mandatory

Rugix Ctrl **requires every bundle to be verified before installation**, either by a valid embedded signature against a configured root certificate or by an explicit bundle hash passed via `--bundle-hash`. If neither is provided, the installation is refused.

This applies uniformly to [system updates](../system-updates/), [incremental updates](../incremental-updates), and [application updates](../../application-management/): the same bundle format means the same verification rules.

The hash-based path is useful when you control the distribution channel end-to-end (e.g., a known bundle pushed by your own backend). For untrusted channels (user uploads, public mirrors, third-party fleet managers), you want signed bundles.

## What Gets Signed

A signature covers the bundle's _header_, which itself contains hashes of every payload. Together with the [hash-tree integrity model](../update-bundles#bundle-integrity) of the bundle format, verifying the signature once at the start lets Rugix Ctrl trust each block as it is read during streaming installation. Nothing untrusted ever lands on disk.

## Signing Bundles

To sign a bundle, you need a certificate and a private key.
You can then use the following command to sign a bundle:

```shell
rugix-bundler signatures sign BUNDLE CERT KEY OUT
```

Additional intermediate certificates can be included using the `--intermediate-cert` option.

The certificate must be one that devices accept for signing: an end-entity certificate, not a CA, that allows digital signatures and, if it restricts its extended key usage, code signing.
Rugix Bundler refuses other certificates.

### Creating a Self-Signed CA

If you do not have a certificate and private key, follow the steps below to create a simple self-signed CA:

1. Generate a root certificate and private key:
   ```shell
   openssl ecparam -name prime256v1 -genkey -noout -out root.key
   openssl req -x509 -new -key root.key -out root.crt -days 3650 -subj "/CN=Update CA"
   ```
2. Generate a short-lived certificate and private key for signing update bundles:
   ```shell
   openssl ecparam -name prime256v1 -genkey -noout -out signer.key
   openssl req -new -key signer.key -out signer.csr -subj "/CN=Update Signer"
   openssl x509 -req -in signer.csr \
       -CA root.crt -CAkey root.key -CAcreateserial \
       -out signer.crt -days 365 \
       -extfile <(printf "basicConstraints=CA:FALSE\nkeyUsage=digitalSignature")
   ```

The root certificate is valid for 10 years and should be deployed to the devices for verifying updates.
The signer certificate is valid for one year and should be used for signing bundles.
**Private keys must be kept secret!**

### Signing with ML-DSA

ML-DSA is the post-quantum signature algorithm standardized in [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final).
Unlike ECDSA, RSA, and Ed25519, ML-DSA is designed to resist attacks by quantum computers.
To create a CA with ML-DSA keys, follow the steps above but generate the keys with `openssl genpkey`, which requires OpenSSL 3.5 or later:

```shell
openssl genpkey -algorithm ML-DSA-65 -out root.key
openssl genpkey -algorithm ML-DSA-65 -out signer.key
```

Rugix Ctrl supports ML-DSA since version 1.5.1. Rugix Ctrl 1.5.0 and earlier cannot verify ML-DSA signatures.
While such devices remain in the field, sign each bundle with both the existing key and the ML-DSA key.
A bundle can carry multiple signatures, and Rugix Ctrl accepts a bundle when any of them verifies:

```shell
rugix-bundler signatures sign BUNDLE ecdsa-signer.crt ecdsa-signer.key bundle-ecdsa.rugixb
rugix-bundler signatures sign bundle-ecdsa.rugixb ml-dsa-signer.crt ml-dsa-signer.key OUT
```

Devices with ML-DSA support then need the ML-DSA root certificate among their [trusted roots](#configuring-signature-verification-on-devices).

## External Signing

Instead of signing a bundle directly through `rugix-bundler`, you can also create a raw _signed metadata_ file and sign it through some external means.
To generate a signed metadata file, use the following command:

```shell
rugix-bundler signatures prepare BUNDLE signed-metadata.raw
```

This creates a file `signed-metadata.raw`, which can then be signed externally, for instance, using `openssl cms`:

```shell
openssl cms -sign \
  -in signed-metadata.raw \
  -signer signer.crt -inkey signer.key \
  -out signed-metadata.cms -outform DER \
  -nosmimecap -nodetach -binary
```

The resulting CMS signature file must be in DER format and must include the signed content.
For ML-DSA keys, add `-md sha512`, as OpenSSL has no default digest algorithm for ML-DSA in CMS.

The externally created CMS signature file can then be added to a bundle using the following command:

```shell
rugix-bundler signatures add BUNDLE signed-metadata.cms OUT
```

It refuses a signature that does not sign `BUNDLE`.

This allows any external tool to be used to create a CMS signature for a bundle and then add it to the bundle.
In particular, this allows PKCS#11-compatible HSMs to be used for signing through `openssl cms`.

## Verifying Bundles

To verify that a bundle has been signed by a root of trust, use:

```shell
rugix-bundler signatures verify BUNDLE CERT...
```

The certificates do not need to be the certificates used for signing; they can be any certificates serving as roots of trust for which a certificate chain can be established using the certificates embedded in the CMS signature.
The bundle is accepted if a signature chains to any of the given roots.

The command applies the same check as Rugix Ctrl.
To check a bundle against a device that [restricts key algorithms](#requiring-post-quantum-signatures), pass the same algorithms with `--algorithm`:

```shell
rugix-bundler signatures verify --algorithm ml-dsa-65 --algorithm ml-dsa-87 BUNDLE CERT
```

### Signer Certificate Policy

Use a dedicated CA for update signing. Rugix Ctrl accepts a signer certificate only when it chains to a configured root, is valid at the device's current time, and permits digital signatures if it declares key usage. A signer certificate must not be a CA. If it declares extended key usage, that usage must include code signing. A certificate without extended key usage is also accepted, so a general-purpose CA can authorize more signers than intended.

Rugix Ctrl does not check certificate revocation through CRLs or OCSP. Maintain the device clock and trusted roots as part of the signing-key lifecycle.

### Signature Algorithms

Rugix Ctrl verifies CMS signatures created with the following algorithms. Each CMS signer also declares a digest algorithm for hashing the signed content, which must match the signature algorithm:

| Signature Algorithm                            | Digest Algorithms         |
| ---------------------------------------------- | ------------------------- |
| ECDSA P-256                                    | SHA-256                   |
| ECDSA P-384                                    | SHA-384                   |
| RSA PKCS#1 v1.5 and RSA-PSS, 2048 to 8192 bits | SHA-256, SHA-384, SHA-512 |
| Ed25519                                        | SHA-512                   |
| ML-DSA-44                                      | SHA-256, SHA-384, SHA-512 |
| ML-DSA-65                                      | SHA-384, SHA-512          |
| ML-DSA-87                                      | SHA-512                   |

ML-DSA signatures follow [RFC 9882](https://www.rfc-editor.org/rfc/rfc9882.html). `rugix-bundler` signs ML-DSA with SHA-512.

The CA certificates in a chain can use different algorithms than the signer certificate. For example, an ECDSA CA can issue an ML-DSA signer certificate.

### Verification Resource Limits

A bundle can carry at most 16 CMS messages, each at most 16 KiB, within a signature section of at most 256 KiB. Each CMS message can contain at most 16 signer entries. A message succeeds when at least one signer passes verification against a configured root.

These limits accommodate ordinary signing certificates and intermediate chains. Bundles exceeding them are rejected.

ML-DSA keys and signatures are larger than classical ones. When the whole chain uses ML-DSA-65, a CMS message with the signer certificate takes about 9 KiB, and about 15 KiB with an additional intermediate certificate. With ML-DSA-87 throughout, the message takes about 12 KiB, which leaves no room for an intermediate certificate.

## Configuring Signature Verification on Devices

For Rugix Ctrl to verify a bundle's embedded signature, the device must trust the signer's root certificate. Configure the trusted root certificates in `/etc/rugix/ctrl.toml`:

```toml title="/etc/rugix/ctrl.toml"
[signatures]
roots = ["/etc/rugix/root.crt"]
```

With this configuration, Rugix Ctrl will automatically verify bundle signatures against the specified root certificate when installing updates.
The root certificate can also be specified on the command line with `--root-cert CERT`, which overrides the configured default.

### Requiring Post-Quantum Signatures

By default, Rugix Ctrl accepts every [supported signature algorithm](#signature-algorithms).
To accept only post-quantum signatures, restrict the key algorithms to ML-DSA:

```toml title="/etc/rugix/ctrl.toml"
[signatures]
roots = ["/etc/rugix/ml-dsa-root.crt"]
algorithms = ["ml-dsa-65", "ml-dsa-87"]
```

The restriction applies to the CMS signature and to every certificate signature in its chain, so an ML-DSA root that issued an ECDSA signer certificate does not satisfy it.
A bundle with several signatures is accepted when one of them verifies against a configured root and satisfies the restriction, so bundles signed with both a classical and an ML-DSA key still install.
The restriction also applies to roots given with `--root-cert`.

Supported values are `ecdsa-p256`, `ecdsa-p384`, `ecdsa-p521`, `rsa`, `ed25519`, `ml-dsa-44`, `ml-dsa-65`, and `ml-dsa-87`.
Only CA certificates can use `ecdsa-p521` keys.

Rugix Ctrl supports this setting since version 1.5.1. Rugix Ctrl 1.5.0 and earlier silently ignore it.
If a device can roll back to an image with such a version, that image accepts classical signatures from the roots it trusts.
Installing with `--bundle-hash` skips signature verification and therefore the restriction.
