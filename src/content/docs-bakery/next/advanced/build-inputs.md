---
---

# Lock Build Inputs and Reproduce a Release

A release can depend on a moving Git branch, the latest version of a tool, or a
package that disappears from a distribution mirror. A lockfile records which
versions and files to use. An input archive keeps the files so you can test the
release again without network access.

## Lock a Project

Use a current `run-bakery` launcher. For example, to lock a system named
`device`, run the following commands at the root of your project.

```shell
./run-bakery bake system device --lock
```

Once the lockfile exists, `bake`, `run` and `test` reuse its entries and add
missing ones. Build every system and architecture you intend to ship. Each successful
operation saves its entries, so a failed build can leave a partial lockfile.
After all the builds succeed, review `rugix-bakery.lock` and commit it.

In CI, use `./run-bakery bake system device --locked`. The build fails if a
required entry is missing. It can still download a missing file and checks the
SHA-256 digest before using it.

### Prepare a Fresh CI Runner

The launcher selects the image before checking the lockfile. To avoid a moving
tag, set `RUGIX_BAKERY_IMAGE` to the registry reference with the digest in the
`bakery` entry for the host architecture. Use that exact reference when
switching between Podman and Docker. They can select different digests for
the same multi-architecture tag. For local development images the
entry contains a local image ID. Transfer those images using the same container
runtime's `save` and `load` commands.

To adopt a new image, change or unset `RUGIX_BAKERY_IMAGE`, run
`./run-bakery lock update bakery`, then bake again without `--locked`.

Keep `.rugix/inputs/blobs` in a private CI cache. It contains downloaded files
and the exact tooling images used by rules. For example, `core/rpi-u-boot`
requires its saved tooling image for a locked build even if your project has
no Dockerfile of its own. To seed a fresh checkout from a trusted release
archive, use GNU tar before running the build.

```shell
mkdir -p .rugix/inputs
tar -xf inputs.tar -C .rugix/inputs --wildcards 'blobs/*'
./run-bakery bake system device --locked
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

For `--locked` builds and offline replay, Bakery allows expired APT metadata.
APT still checks signatures and Bakery verifies each HTTP or HTTPS download
against the lockfile. Ordinary builds that can add new entries keep APT's
validity checks. If a pinned index expires, build with `--locked` or run
`lock update apt` and bake again to refresh it. Prefer Debian snapshots to make old packages retrievable
when the local cache is empty.

## Update Dependencies

A locked build can keep using old packages after a security update. Schedule
regular updates and review the lockfile changes. The `lock update` command
removes selected entries. The next ordinary bake resolves them again.
For example, refresh the package indexes and packages as follows.

```shell
./run-bakery lock update apt
./run-bakery bake system device
git diff -- rugix-bakery.lock
```

The selector matches an exact key and keys that continue with `/` or `@`.
For example, `lock update recipe/core/rugix-ctrl` refreshes Rugix Ctrl on the
next build. Use `lock update layer` when you replace a local base image at the
same URL. Use `lock update environment` to rebuild tooling images with fresh
base images. Omit the selector to refresh all dependencies. Updates preserve
generated identities.

Running `lock update apt` leaves both explicit and automatic snapshot timestamps
unchanged. To advance a snapshot, edit the configured timestamp or refresh the
[automatic snapshot option](/docs/bakery/next/reference/core/recipes/debian-bootstrap/#automatic-snapshots).

## Archive and Verify a Release

Keep project inputs in Git. Rugix Bakery saves the working copies of files in
the Git index, including local edits. Track configuration, local overrides,
parameter files and tooling contexts. Untracked files are omitted. Use the
project root as the build context. Project submodules and tracked files under
`build/` or `.rugix/` are unsupported.

**Keep input archives private.** They can contain proprietary binaries, project
code, and tooling images. Check tracked files and Dockerfile contexts for
credentials. To distribute corresponding source code, use the separate
[`sources.tar` archive](/docs/bakery/next/source-archives/).

Only reproduce archives you trust. The launcher can load an image and execute
code from the archive. Keep secrets in untracked files or directories inside
the project. Before replay, set `RUGIX_REPRODUCE_SECRETS` to an absolute directory
containing the original files listed under `secrets` in the manifest. Preserve
their project-relative paths. Keep secrets outside tooling contexts.

For example, build the release, then check it on a host with the same CPU
architecture and the same container runtime. Image IDs can differ between
Docker and Podman. Replay ignores `DOCKER_FLAGS` to isolate the build.

```shell
./run-bakery bake system device --locked --archive-inputs
./run-bakery reproduce build/device/inputs.tar
```

Each `bake system` publishes `manifest.json`. It lists the selected build
options, the resolved inputs and their consumers, and the expected artifact
digests. A cached operation contributes its original input records. Without
locking, the manifest has no record of external resolutions.

The optional `inputs.tar` includes the manifest, the entries used by this build,
a project snapshot, the Bakery image, and files stored by digest. Allow several
gigabytes for the image and additional space for package files. Copy both the
archive and the launcher to release storage before the next `bake`, `run` or `test` replaces
the system output directory.

Reproduction runs in a fresh container with networking disabled. It compares
the inputs and output digests and discards the temporary build when it exits.
A matching input set alone cannot guarantee identical artifacts. For example,
a Debian bootstrap can copy the container's hostname and DNS configuration.
Set the device hostname and configure its resolver explicitly. See
[Reproducible Builds](/docs/bakery/next/advanced/reproducible-builds/) for
timestamps and other sources of variation.

## Register Inputs in Rules and Recipes

Use `rugix-build lock` to skip a command when Bakery can reuse its result.
Use `rugix-build record` to check a value or file another step produced each
time your script runs. If your script also supports unlocked builds, check
whether `RUGIX_INPUTS` is set before calling either command.

With `--locked`, both commands require an existing lockfile entry. If only
the cached file is missing, `lock` can run the producer again. Bakery accepts
the result only if its digest matches the lockfile.

### Resolve an Input Once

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

For a custom client, use `rugix-build lock file` and write the bytes to standard output. For
example, a vendor client can read credentials from a secret binding while
the request contains only the version and architecture.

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

If either input changes, `record` fails even if the previous bytes are cached.
For values that change on each run, such as a random identifier, use
`lock generate` to reuse the original value.

To accept a new release in this example, clear the version and all firmware
variants, then bake again without `--locked`.

```sh
./run-bakery lock update rule/package/version
./run-bakery lock update rule/package/firmware
./run-bakery bake system device
```

If obtaining the files requires network access, use `rugix-build lock file`
instead. Replay can then reuse the archived bytes and skip the download.
