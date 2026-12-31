---
---

# Lock Build Inputs and Reproduce a Release

A release can depend on a moving Git branch, the latest version of a tool, or a
package that disappears from a distribution mirror. A lockfile records which
versions and files to use. An input archive keeps the files so you can rebuild
the system offline and check whether it matches the original release.

## Lock a Project

Use a current `run-bakery` launcher. For example, to lock a system named
`device`, run the following commands at the root of your project.

```shell
./run-bakery bake system device --lock
```

If the first build fails, repeat it with `--lock`.
Once `rugix-bakery.lock` exists, ordinary `bake`, `run` and `test` commands
refresh the inputs they use. For example, a new bake can follow a Git branch,
fetch fresh APT indexes and resolve a new firmware version. Bakery reruns
steps that resolve mutable inputs even with a warm cache. This can repeat a
Debian bootstrap or rebuild a tooling image. Use `--frozen` for local iteration
when you want to reuse the recorded inputs, including with `run` and `test`.

Bakery saves generated identities as soon as their step succeeds. They stay
fixed even if a later step fails. Bakery saves refreshed dependencies only
after a successful build. For `test`, all selected workflows must pass. For
`run`, Bakery saves the changes before starting the VM.

The lockfile's `targets` section tracks which inputs each build uses. Different
systems, artifact selections, configuration paths, parameter file paths and
mixin selections can share inputs. When you refresh one variant, Bakery
removes superseded entries only if no other variant uses them. If you retire
a variant, delete its entry from `targets` and bake again. The local file
cache retains older downloads until you clear it.

If the lockfile has no `targets` section, Bakery keeps existing inputs under
`unassigned`. Build each variant you need without `--frozen`. Then remove
`unassigned` and bake again to discard unused entries.

Before the first commit, build every system and architecture you intend to
ship. Review `rugix-bakery.lock` and add it to Git.

For subsequent updates, bake again and review the changes.

```shell
./run-bakery bake system device
git diff -- rugix-bakery.lock
```

For CI and release builds, use `./run-bakery bake system device --frozen`.
Bakery requires a lockfile, rejects missing entries and leaves the file
unchanged. It can still download a missing file and checks its SHA-256 digest
against the lockfile. To test a release without network access, use an input
archive as described below.

Targets can share resolutions. For example, baking another system can move
the automatic Debian snapshot for the same suite. If you ship multiple systems
or architectures together, use a fixed snapshot timestamp for the release.
After the final refresh, build every release target with `--frozen` to verify
that the lockfile covers all of them.

### Prepare a Fresh CI Runner

The launcher selects the image before checking the lockfile. To avoid a moving
tag, set `RUGIX_BAKERY_IMAGE` to the registry reference with the digest in the
`bakery` entry for the host architecture. Use that exact reference when
switching between Podman and Docker. They can select different digests for
the same multi-architecture tag. For local development images the
entry contains a local image ID. Transfer those images using the same container
runtime's `save` and `load` commands.

To adopt a new image, change or unset `RUGIX_BAKERY_IMAGE` and bake again
without `--frozen`.

Keep `.rugix/inputs/blobs` in a private CI cache. It contains downloaded files
and the exact tooling images used by rules. For example, `core/rpi-u-boot`
requires its saved tooling image for a locked build even if your project has
no Dockerfile of its own. To seed a fresh checkout from a trusted release
archive, use GNU tar before running the build.

```shell
mkdir -p .rugix/inputs
tar -xf inputs.tar -C .rugix/inputs --wildcards 'blobs/*'
./run-bakery bake system device --frozen
```

The archive only includes files used by that system. Allow for cache growth
as you update dependencies. Before clearing the cache, verify that you have
archives for every release you need.

Use a standalone Git checkout with the project at the repository root.
Linked worktrees can reference Git metadata outside the container mount.
With a `.git` directory at the project root, locked tooling images use only
tracked working files as the build context. Add the Dockerfile and its inputs to the index. Buildah
applies `.dockerignore` to that context.

### Coverage

Locking covers the Bakery image, Git repositories, imported base layers, tooling
images, HTTP and HTTPS downloads through APT in the Debian bootstrap and chroot
steps, and inputs registered by rules and recipes. An arbitrary `curl` command
can still access the network. Alpine's `apk` downloads are outside this mechanism.
Use the helpers below for custom downloads. APT URLs and redirects containing
credentials or query strings are unsupported.

Frozen builds and offline replay allow expired APT metadata. Bakery verifies
each HTTP or HTTPS download against the lockfile. APT follows the configured
signature policy. For example, the Debian bootstrap recipe treats a custom
mirror as trusted. Ordinary builds keep APT's expiry checks except for Debian
snapshot sources, whose metadata may already have expired.

To pick up security fixes, schedule regular builds without `--frozen`.
If you pin a Debian snapshot, advance its timestamp first. With
[automatic snapshots](/docs/bakery/next/reference/core/recipes/debian-bootstrap/#automatic-snapshots),
an ordinary build selects a new timestamp and a frozen build reuses it.

## Archive a Release

Keep project inputs in Git. Rugix Bakery saves the working copies of files in
the Git index, including local edits. Track configuration, local overrides,
parameter files and tooling contexts. Untracked files are omitted. Use the
project root as the build context. Project submodules and tracked files under
`build/` or `.rugix/` are unsupported.

**Keep input archives private.** They can contain proprietary binaries, project
code, and tooling images. Check tracked files and Dockerfile contexts for
credentials. To distribute corresponding source code, use the separate
[`sources.tar` archive](/docs/bakery/next/source-archives/).

Keep secrets in untracked files or directories inside the project and outside
tooling contexts. You will need to supply them separately when rebuilding.

For example, archive the inputs for the locked system `device`.

```shell
./run-bakery bake system device --frozen --archive-inputs
```

Each `bake system` publishes `manifest.json`. It lists the selected build
options, the resolved inputs and their consumers, and the expected artifact
digests. A cached operation contributes its original input records. Without
locking, the manifest has no record of external resolutions.

In this example, `build/device/inputs.tar` includes the manifest, the lockfile
entries used by this build, a project snapshot, the Bakery image and files
stored by digest. Allow several gigabytes for the image and additional space
for package files. Copy the archive and `run-bakery` to release storage before
the next `bake`, `run` or `test` replaces the system output directory.

## Rebuild or Verify a Release Offline

Use `rebuild` to recover the system artifacts or `reproduce` to check for an
exact match. Both commands verify the archived files and run a frozen build
with the recorded options. Bakery hides the caller's checkout and cache,
disables networking for the build and fails if it consumes different inputs.

Use the same CPU architecture and container runtime as the original build
host. Image IDs can differ between Docker and Podman. Only use archives you
trust. Loading the image and running the build executes code from the archive.

### Select the Original Bakery Image

Place the saved launcher and `inputs.tar` in an empty directory. Bakery checks
the running image against the local image ID saved in the archive. To avoid
a registry lookup, select that ID before starting the launcher.

For example, with Podman, load the image if it is missing and select it for
this shell. For Docker, replace `podman` with `docker` in both commands and
set `export DOCKER=docker` if Podman is also installed.

```shell
export RUGIX_BAKERY_IMAGE="$(tar -xOf inputs.tar image.id)"
if ! podman image inspect "$RUGIX_BAKERY_IMAGE" >/dev/null 2>&1; then
    tar -xOf inputs.tar image.tar | podman load
fi
```

To check which secrets you need to supply, run
`tar -xOf inputs.tar manifest.json`. If the manifest lists entries under
`secrets`, place them in a separate directory under the current directory,
preserving their project-relative paths. For example, put `keys/signing` in
`secrets/keys/signing` and append `--secrets secrets` to either command below.

### Recover the Artifacts

```shell
./run-bakery rebuild inputs.tar
```

For the `device` system, Bakery writes the artifacts and a new `manifest.json`
to `build/device/`. If any output differs from the original release, Bakery
warns and keeps the results with their actual digests.

Choose a new directory under the current directory. For example, if
`build/device/` already exists, use `--output` to preserve the original
release.

```shell
./run-bakery rebuild inputs.tar --output build/recovered
```

### Verify an Exact Match

Run `reproduce` to fail on any difference in output digests. It discards the
temporary build in all cases.

```shell
./run-bakery reproduce inputs.tar
```

A matching input set alone cannot guarantee identical artifacts. For example,
a Debian bootstrap can copy the container's hostname and DNS configuration.
Set the device hostname and configure its resolver explicitly. See
[Reproducible Builds](/docs/bakery/next/advanced/reproducible-builds/) for
timestamps and other sources of variation.

## Register Inputs in Rules and Recipes

Use `rugix-build lock` to resolve an input once per build. Frozen builds reuse
the recorded result. Use `rugix-build record` to check an existing value or
file each time your script runs. If your script also supports unlocked builds, check
whether `RUGIX_INPUTS` is set before calling either command.

With `--frozen`, both commands require an existing lockfile entry. If only
the cached file is missing, `lock` can run the producer again. Bakery accepts
the result only if its digest matches the lockfile.

### Resolve an Input

For example, generate a project-wide product identifier once.

```sh
id=$(rugix-build lock generate product -- cat /proc/sys/kernel/random/uuid)
```

Use a unique name for each identity. Anyone with the lockfile can read it.
Do not use this mechanism for credentials or device-specific keys.

To resolve a moving release series, pass the constraint as the request. The
following recipe example assumes that `resolve-version` prints a tag such
as `v1.2.3`. Recipes receive `RUGIX_ARCH` from Rugix Bakery. In a command rule,
pass the architecture as a parameter instead.

```sh
tag=$(rugix-build lock resolve version --request v1 -- ./resolve-version v1)
rugix-build lock fetch firmware --url "https://example.org/$tag/$RUGIX_ARCH.bin" --output firmware.bin
```

The rule or recipe, name, and request identify an entry. Here the version is
shared across architectures. Each firmware URL identifies a separate file.
Include every parameter that affects resolution in the request. Like shell
command substitution, `lock resolve` removes trailing line feeds from the
command's output.

For a custom client, use `rugix-build lock file` and write the bytes to
standard output. For example, reuse the tag resolved above with a vendor
client that reads credentials from a secret binding. The request contains
only the version and architecture.

```sh
rugix-build lock file sdk --request "$tag/$RUGIX_ARCH" --output sdk.tar -- vendor-client download "$tag" "$RUGIX_ARCH"
```

Bakery retains file contents without their original permissions. Both
`lock file` and `lock fetch` write files with mode `0644`. Set the executable
bit explicitly if needed.

Keep credentials out of requests and values. The `fetch` helper requires a
public URL without credentials, a query, or a fragment. Install `curl` in the
environment or chroot that runs `fetch`.

### Record an Existing Input

For example, suppose a project rule named `package` consumes a version and
firmware produced by a separate build. Store both files under `vendor/` in
Git so they are available during offline replay. Register the paths so
Bakery reruns the rule when either file changes.

```sh
set -eu
printf '%s\n' vendor/version.txt vendor/firmware.bin >> "$RUGIX_REBUILD_IF_CHANGED"
version=$(cat "$RUGIX_PROJECT_DIR/vendor/version.txt")
rugix-build record value version "$version"
rugix-build record file firmware "$RUGIX_PROJECT_DIR/vendor/firmware.bin" --request arm64
```

The first build saves the UTF-8 value and the file's SHA-256 digest and size in
the lockfile. Bakery retains the file bytes in its cache and includes them in
`inputs.tar` when you use `--archive-inputs`. Keep credentials out of recorded
values, file contents and requests. The optional `--request` distinguishes
variants such as firmware for different architectures.

When an input changes, an ordinary build records its new value or digest.
A frozen build rejects the change even if the previous bytes are cached.
For values that change on each run, such as a random identifier, use
`lock generate` to reuse the original value.

If obtaining the files requires network access, use `rugix-build lock file`
instead. Replay can then reuse the archived bytes and skip the download.
