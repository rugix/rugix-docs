---
---

# Reproducible Builds

At Rugix, we are huge proponents of [_reproducible builds_](https://reproducible-builds.org/).

> “A build is _reproducible_ if given the same source code, build environment and build instructions, any party can recreate bit-by-bit identical copies of all specified artifacts.” – https://reproducible-builds.org/docs/definition/

We aim to enable reproducible builds of Rugix itself as well as of system images built with Rugix.

**Note that this is a work-in-progress effort and we are not fully there yet.**

To keep the inputs of a release available after upstream repositories change,
[lock the build inputs and archive them](/docs/bakery/next/advanced/build-inputs/).
Then test whether a clean build produces identical artifacts.

## Source Date

The source date is a fixed timestamp that build tools use when creating artifacts.
Rugix Bakery resolves it once per build, in this order:

1. `--source-date`, as an RFC 3339 timestamp.
2. The `SOURCE_DATE_EPOCH` environment variable, as nonnegative Unix seconds.
3. `0`, the Unix epoch.

All `bake` commands accept `--source-date`. For example:

```shell
./run-bakery bake system device --source-date 2024-01-01T00:00:00Z
SOURCE_DATE_EPOCH=1704067200 ./run-bakery bake rule filesystem.toml build/filesystem
```

Rugix Bakery carries this value through nested graphs and layer builds. Recipes and
command rules receive it as
[`SOURCE_DATE_EPOCH`](https://reproducible-builds.org/docs/source-date-epoch/).
The core filesystem and archive rules use it to fix creation timestamps and
clamp modification times. Release metadata and software inventories use the same
date. This also makes the default release version deterministic; specify release
information when building a named release.

A fixed date alone does not make arbitrary commands reproducible. Rules must use
tools and options that honor it. Pin distribution inputs and tool versions too.

## Build Rules

The core artifact rules produce reproducible outputs with the same input bytes
and filesystem metadata, parameters, effective source epoch, and Rugix Bakery container image.
Pin the image by digest to keep the tool versions fixed. A cache hit alone does
not demonstrate reproducibility: the same rule must also produce identical
bytes when executed again with a fresh cache.

Command rules consume the source epoch by default. Its value participates in
their cache identity, so changing it rebuilds affected commands. Graphs inherit
the epoch automatically and need no forwarding parameters.

A rule whose outputs are independent of the epoch can opt out. For example,
this execution fragment opts out for a compilation rule:

```toml
[execution]
type = "run"
command = ["/run/rugix/bakery/work/rule/compile.sh"]
uses-source-date-epoch = false
```

Rugix Bakery removes `SOURCE_DATE_EPOCH` from that command's environment, including any
Dockerfile default, and excludes the value from its cache identity. Changes to
other inputs still invalidate the cached result. Layer builds always consume the
source epoch because recipes and layer archives use it.

| Building Block       | Reproducibility Controls                                                                                    |
| -------------------- | ----------------------------------------------------------------------------------------------------------- |
| ext4                 | Derived UUID and directory hash seed; fixed creation, access, and change times; clamped modification times. |
| FAT                  | Derived volume ID, invariant format metadata, sorted insertion, and fixed UTC entry timestamps.             |
| SquashFS             | Fixed creation time, clamped file timestamps, and reproducible compression.                                 |
| Disk layouts         | MBR disk IDs and GPT GUIDs derived from the layout and resolved geometry.                                   |
| Software inventories | Source-date creation times and content-derived document identifiers.                                        |
| Rugix bundle         | Fixed manifest and payload bytes.                                                                           |

Extra `mkfs-options` can override reproducible defaults. Pin distribution
repositories when building the input root filesystem. See the
[core rule reference](/docs/bakery/next/reference/core/rules/) for each rule's
behavior.

## Reproducibility of Rugix

> Given a commit hash of Rugix, everyone should be able to reproduce all Rugix-related binaries that may end up in images as well as the Docker image for Rugix Bakery. This includes binaries of third-party software, e.g., Grub and U-Boot.

The local source build uses mise tasks and a pinned Nix environment for
native dependencies and musl cross compilers. From the Rugix Bakery source
checkout, install Nix with flakes enabled, mise, and rustup. The native
environment supports x86-64 and AArch64 Linux. Initialize the Rugix
submodule, then run:

~~~shell
git submodule update --init --recursive
mise install
mise run build
~~~

See the [source development setup](https://github.com/rugix/rugix-bakery#development-environment)
for tool ownership and build artifacts.

Pinned tools are one prerequisite for reproducible artifacts. Bit-for-bit
reproducibility of the Rust executables and Bakery container still requires
verification.

## Reproducibility of Images

**🚧 This is work-in-progress. 🚧**

Reproducibility of Rugix is a prerequisite for reproducible system images.

### Filesystem Images

Rugix Bakery represents a finished layer as a directory tree after all recipes have
run. It constructs ext4 filesystems directly from this tree and passes the
configured source date to `mkfs.ext4`. The core rule derives a stable UUID and
directory hash seed unless explicit options override them. Given the same input
tree, partition size, source date, formatter options, and Rugix Bakery image, it
produces a byte-for-byte identical ext4 filesystem image.

Rugix Bakery stores intermediate layer trees as PAX tar archives. These archives
preserve deployment-relevant filesystem metadata, including ownership,
permission and special mode bits, hardlinks, symbolic links, sparse files, device
nodes, FIFOs, POSIX ACLs, and extended attributes such as file capabilities and
SELinux labels. Rugix Bakery fails the build if it cannot restore this metadata. When
importing ext filesystems, Rugix Bakery rejects sockets, project quota IDs, and inode
flags such as immutable or append-only that the layer format cannot represent
instead of silently dropping them.

Modification times are clamped to the configured source date. Other timestamps,
source inode numbers, block placement, journal contents, and free-space history
are not layer semantics; they are normalized when constructing the output
filesystem.

Filesystem reproducibility does not by itself make the complete disk image
reproducible. Partition-table identifiers, FAT filesystems, and bootloader
artifacts must also be deterministic. This guarantee applies to each ext4
partition image, not the assembled disk image, unless the selected target
documents a stronger guarantee.

A clean rebuild needs the same distribution packages and repository metadata.
If you rely on upstream mirrors, select an immutable repository snapshot.
Alternatively, keep an [input archive](/docs/bakery/next/advanced/build-inputs/)
with the APT downloads for that build.

Debian [publishes repository snapshots](https://snapshot.debian.org/).
Furthermore, Debian also participates in the Reproducible Builds project's [continuous reproducibility testing of their packages](https://tests.reproducible-builds.org/debian/reproducible.html).
To use a snapshot, [set the `snapshot` parameter in a root layer](/docs/bakery/next/layers#root-layers). It pins the suite together with its updates and security updates.
We aim to eventually support building fully reproducible Debian images based on the official snapshots.

For other distributions and base layers built with third-party tools (e.g., Yocto Project and Buildroot), we aim to make images reproducible under the assumption that the external inputs (repositories, base layer, …) do not change.
