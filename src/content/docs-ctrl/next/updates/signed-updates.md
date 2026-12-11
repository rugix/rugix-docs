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

Rugix Ctrl **requires every bundle to be verified before installation**, either by embedded signatures that satisfy the [configured signature settings](#configuring-signature-verification-on-devices) or by an explicit bundle hash passed via `--bundle-hash`. If neither is provided, the installation is refused.

This applies uniformly to [system updates](../system-updates/), [incremental updates](../incremental-updates), and [application updates](../../application-management/): the same bundle format means the same verification rules.

The hash-based path is useful when you control the distribution channel end-to-end (e.g., a known bundle pushed by your own backend). For untrusted channels (user uploads, public mirrors, third-party fleet managers), you want signed bundles.

## What Gets Signed

A signature covers the bundle's _header_, which itself contains hashes of every payload. Together with the [hash-tree integrity model](../update-bundles#bundle-integrity) of the bundle format, verifying the signature once at the start lets Rugix Ctrl trust each block as it is read during streaming installation. Nothing untrusted ever lands on disk.

For an [encrypted bundle](../encrypted-updates), the signature covers the encrypted header together with a commitment to the content key. Rugix Ctrl checks the signature before it decrypts anything, and anyone can verify the signature without the content key.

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
       -extfile <(printf "basicConstraints=CA:FALSE\nkeyUsage=digitalSignature\nextendedKeyUsage=codeSigning")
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
A bundle can carry multiple signatures, and with configured `roots`, Rugix Ctrl accepts a bundle when any of them verifies:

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

To check a bundle against all signature settings of a device, including [signature policies](#requiring-multiple-signatures), pass the device's configuration file instead of certificates:

```shell
rugix-bundler signatures verify --config ctrl.toml BUNDLE
```

The configuration refers to root certificates and [CRLs](#revoking-certificates) by path, and relative paths are resolved against the working directory.
To run the check on another machine, use a copy of the configuration whose paths point to local copies of these files.

### Signer Certificate Policy

Use a dedicated CA for update signing. Rugix Ctrl accepts a signer certificate only when it chains to a configured root, is valid at the device's current time, and permits digital signatures if it declares key usage. A signer certificate must not be a CA. If it declares extended key usage, that usage must include code signing. A certificate without extended key usage is also accepted, so a general-purpose CA can authorize more signers than intended.

Rugix Ctrl does not fetch revocation information, for example through OCSP. It checks revocation only against the certificate revocation lists in its configuration, as described in [Revoking Certificates](#revoking-certificates).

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

A bundle can carry at most 16 CMS messages within a signature section of at most 256 KiB. Rugix Ctrl rejects bundles that exceed these limits.

Each CMS message is checked only if it is at most 64 KiB. Rugix Ctrl ignores a larger message and logs a warning, and the other messages of the bundle decide whether it is accepted. This way, later versions can raise the limit without making bundles with larger messages invalid. Each checked message can contain at most 16 signer entries, and each collection within it, such as its certificates, at most 256 elements. A message counts as a valid signature when at least one of its signer entries verifies.

These limits accommodate ordinary signing certificates and intermediate chains.

ML-DSA keys and signatures are larger than classical ones. When the whole chain uses ML-DSA-87, a CMS message with the signer certificate takes about 12 KiB, and each intermediate certificate adds about 7.5 KiB. A message with three intermediate certificates takes about 35 KiB.

Rugix Ctrl checks CMS messages of up to 64 KiB and ignores larger ones since version 1.6.0. Rugix Ctrl 1.5.1 and earlier check messages of at most 16 KiB and reject a bundle with a larger message, even if another signature of the bundle verifies. While such devices remain in the field, including in rollback images, keep each signature at most 16 KiB.

## Configuring Signature Verification on Devices

For Rugix Ctrl to verify a bundle's embedded signature, the device must trust the signer's root certificate. Configure the trusted root certificates in `/etc/rugix/ctrl.toml`:

```toml title="/etc/rugix/ctrl.toml"
[signatures]
roots = ["/etc/rugix/root.crt"]
```

With this configuration, Rugix Ctrl will automatically verify bundle signatures against the specified root certificate when installing updates.
The root certificate can also be specified on the command line with `--root-cert CERT`, which replaces the configured roots.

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

### Requiring Multiple Signatures

With `roots`, a single signing key can authorize an update.
Some setups require several signatures on every bundle instead.
For example, a hybrid setup requires both a classical and a post-quantum signature, so that bundles stay protected as long as one of the two algorithms remains secure.
Signature policies express such requirements:

```toml title="/etc/rugix/ctrl.toml"
[[signatures.policies]]
signers = [
  { roots = ["/etc/rugix/ecdsa-root.crt"], algorithms = ["ecdsa-p256", "ecdsa-p384"] },
  { roots = ["/etc/rugix/ml-dsa-root.crt"], algorithms = ["ml-dsa-65", "ml-dsa-87"] },
]
```

Each entry of `signers` describes a signature that the bundle must carry.
A signature matches an entry when it chains to one of the entry's `roots` and satisfies its `algorithms`, which restrict the whole chain [as described above](#requiring-post-quantum-signatures).
Without `algorithms`, an entry accepts every supported algorithm.
The policy is satisfied when every entry is matched.
To produce such a bundle, sign it once with each key, as shown in [Signing with ML-DSA](#signing-with-ml-dsa).

A single signature can match several entries if it chains to the roots of each, for example, because one root has certified the other's CA.
In the hybrid policy above, the algorithm restrictions rule this out: no signature satisfies both.

Policies also let several parties approve each update.
For example, the following policy requires signatures from a vendor and a customer, each chaining to its own root:

```toml title="/etc/rugix/ctrl.toml"
[[signatures.policies]]
signers = [
  { roots = ["/etc/rugix/vendor-root.crt"] },
  { roots = ["/etc/rugix/customer-root.crt"] },
]
```

The two approvals stay independent only while each party keeps its own signing key and neither root certifies signers of the other party, as a signer certified by both roots would match both entries.

With several policies, Rugix Ctrl accepts a bundle when its signatures satisfy at least one of them.
The top-level `roots` and `algorithms` settings are equivalent to a single policy with a single entry and cannot be combined with `policies`.
Likewise, `--root-cert` cannot be used when policies are configured, as it would reduce them to a single root.

Rugix Ctrl checks the signature settings when it loads its configuration.
It refuses a configuration with an invalid policy, such as one without signers, and a configuration with signature settings it does not know.
Later versions may add settings that restrict policies further, and ignoring them would accept bundles that the configuration is meant to reject.
While Rugix Ctrl refuses its configuration, its operations fail, including those unrelated to updates, and its daemon does not start.

Rugix Ctrl supports signature policies since version 1.6.0.
Earlier versions fail to load a configuration with `policies` but without `roots`, and they ignore unknown signature settings.

### Revoking Certificates

A signer certificate can become untrustworthy before it expires, for example because its private key was stolen.
To keep devices from accepting its signatures, revoke the certificate with a _certificate revocation list_ (CRL): a list of revoked serial numbers that the issuing CA signs, as defined in [RFC 5280](https://www.rfc-editor.org/rfc/rfc5280#section-5).
Rugix Ctrl does not fetch CRLs, as devices may be offline for long periods.
Instead, the CRLs are part of the device's configuration and reach devices with an update.
Each CRL is configured together with the certificate of the CA that issued it:

```toml title="/etc/rugix/ctrl.toml"
[signatures]
roots = ["/etc/rugix/root.crt"]

[[signatures.revocation]]
crl = "/etc/rugix/root.crl"
issuer = "/etc/rugix/root.crt"
```

Rugix Ctrl authenticates each CRL when it loads its configuration: the CRL must name the subject of its issuer certificate as its issuer and be signed with the issuer certificate's key.
The CRL then applies to the certificates that this key issued, and a signature does not count if its chain to a root contains a certificate that the CRL lists.
This applies to signer certificates and to intermediate certificates, so revoking an intermediate certificate rejects every chain through it.
The CRLs apply to the chains to `roots`, to the roots of every signer of `policies`, and to a root given with `--root-cert`.

If your signer certificates are issued by an intermediate CA, the intermediate's CRL revokes them.
Add an entry with the intermediate's certificate as its issuer.
The issuer certificate only authenticates the CRL, and Rugix Ctrl does not trust it as a root:

```toml title="/etc/rugix/ctrl.toml"
[[signatures.revocation]]
crl = "/etc/rugix/issuing-ca.crl"
issuer = "/etc/rugix/issuing-ca.crt"
```

With the self-signed CA from [Creating a Self-Signed CA](#creating-a-self-signed-ca), OpenSSL creates a CRL that revokes `signer.crt` as follows:

```shell
cat > ca.cnf <<EOF
[ca]
default_ca = update_ca

[update_ca]
database = index.txt
crlnumber = crlnumber
certificate = root.crt
private_key = root.key
default_md = sha256
default_crl_days = 365
EOF
touch index.txt
echo 01 > crlnumber
openssl ca -config ca.cnf -revoke signer.crt -crl_reason keyCompromise
openssl ca -config ca.cnf -gencrl -out root.crl
```

`index.txt` records the revoked certificates and `crlnumber` numbers the CRLs.
Keep both with the root key, so that every later CRL lists all revocations.

Rugix Ctrl reads CRLs in PEM encoding, as above, and in DER encoding.
They must be version 2 CRLs, which `openssl ca` creates when its configuration sets `crlnumber` or `crl_extensions`.
Rugix Ctrl does not support delta CRLs, indirect CRLs, which list certificates of other CAs, and CRLs that cover only some revocation reasons.

To check a bundle against a CRL before you ship it, pass the CRL and its issuer certificate with `--crl`:

```shell
rugix-bundler signatures verify --crl root.crl root.crt BUNDLE root.crt
```

Revocation takes effect on a device once it has installed an update with the new CRL.
Sign this update with a key whose certificate is not revoked, so that devices accept it, and raise `minimum-system` in the same update, so that earlier updates without the CRL cannot be installed again.
[Recovering from a Key Compromise](../../integration/security#recovering-from-a-key-compromise) explains how to prepare for this.

Devices check revocation when they install a bundle, regardless of when it was signed.
From then on, they refuse every bundle that only the revoked certificate signed, including bundles that are already in distribution, for example on USB drives for service technicians.
Add a signature with a valid certificate to such bundles, which does not change their bundle hash.

Rugix Ctrl applies a CRL regardless of its next update time.
A device that stays offline therefore keeps accepting updates after its CRLs are outdated, and an outdated CRL still revokes the certificates it lists.
If a configured CRL or its issuer certificate cannot be read or parsed, or the CRL is not signed with the issuer certificate's key, Rugix Ctrl accepts no signature.
This way, a damaged CRL or a CRL signed with the wrong key cannot silently turn off revocation.
Installations with `--bundle-hash` still work.

As a CRL applies only to the certificates of the key that signed it, the CRL of one CA does not apply to the certificates of another CA with the same name, for example the old and the new root of a [root rotation](../../integration/security#rotating-roots).

A CRL revokes a certificate, not its key.
If a key has several certificates, for example from an old and a new root, revoke each of them.
Roots cannot be revoked, because no issuer vouches for them.
To distrust a root, remove it from the configuration with an update.

Rugix Ctrl supports CRLs since version 1.6.0.
Earlier versions ignore `revocation` and accept revoked certificates, also when a device falls back to an image with such a version.

### Updating CRLs Between Updates

With CRLs in the system image, a revocation reaches a device only with the next update.
If a service on the device can obtain newer CRLs, for example the agent of your fleet management, it can install them in between.
Rugix Ctrl reads the CRL files for every operation and authenticates each CRL with its issuer certificate, which stays in the system image.
A CRL that the service writes therefore cannot weaken the check: a forged or damaged file makes Rugix Ctrl accept no signature.

Configure each CRL twice, once in the system image, where updates replace it, and once in a persistent directory, where the service replaces it:

```toml title="/etc/rugix/ctrl.toml"
[[signatures.revocation]]
crl = "/etc/rugix/crls/root.crl"
issuer = "/etc/rugix/root.crt"

[[signatures.revocation]]
crl = "/var/lib/rugix-crls/root.crl"
issuer = "/etc/rugix/root.crt"
```

A certificate is revoked if either CRL lists it, so the CRL of an update applies even while the persistent copy is older.

The persistent copy must always exist, as Rugix Ctrl accepts no signature while a configured CRL is missing.
With [state management](../../state-management/), declare the directory as persistent and include it with the CRLs of the release in the system image:

```toml title="/etc/rugix/state/crls.toml"
[[persist]]
directory = "/var/lib/rugix-crls"
```

Rugix Ctrl copies the directory from the system image whenever its persistent state does not exist yet, for example on the first boot and after a factory reset.
Without state management, make sure in another way that the file exists before Rugix Ctrl verifies a bundle.

Rugix Ctrl accepts any CRL that its issuer signed, also an older one with fewer revocations.
The service must therefore replace a CRL only with a newer one, keep the directory writable by root only, and replace the file atomically, so that Rugix Ctrl never reads a partially written CRL.
For example, with OpenSSL:

```shell
openssl crl -in new.crl -CAfile /etc/rugix/root.crt -noout
openssl crl -in new.crl -noout -crlnumber
openssl crl -in /var/lib/rugix-crls/root.crl -noout -crlnumber
cp new.crl /var/lib/rugix-crls/.root.crl.tmp
mv /var/lib/rugix-crls/.root.crl.tmp /var/lib/rugix-crls/root.crl
```

The first command verifies the CRL's signature and fails if its issuer certificate did not sign it.
The next two print the CRL numbers, which increase with every CRL that a CA issues; install the new CRL only if its number is higher.
The last two commands write the CRL next to the old one and then rename it, which replaces the file atomically.
