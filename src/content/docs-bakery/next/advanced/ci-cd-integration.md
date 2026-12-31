---
---

# CI/CD Integration

You can run Rugix Bakery as part of a CI/CD pipeline, enabling a modern development workflow.
Please be aware that building an image is a rather resource-heavy process and may quickly consume your CI minutes.

For rootless builds on a Linux runner, use Podman as described in [Build Privileges](/docs/bakery/next/#build-privileges). The Docker examples below use privileged containers, including the host emulation setup step.

## GitHub Actions

Here is an example for using Rugix Bakery with GitHub Actions:

```yaml
jobs:
  bake-image:
    name: Bake Image
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install QEMU
        run: docker run --privileged --rm tonistiigi/binfmt --install all

      - name: Bake Image
        run: ./run-bakery bake system customized

      - name: Upload Image
        uses: actions/upload-artifact@v4
        with:
          name: customized.img
          path: build/customized/system.img
```

### Retain Release Evidence

For a system with [release compliance](/docs/bakery/next/compliance/)
enabled, keep the reports even when the policy check fails. The release
directory can contain source code and build material. Use the following
steps only if everyone who can download workflow artifacts may see those files.

Add these steps after the build of `customized`. Archive the directory before
uploading it to preserve hidden files, symbolic links and file permissions.
The archive step needs read access to every published file, including files
owned by root inside directory outputs.

```yaml
- name: Archive release for review
  id: archive
  if: ${{ !cancelled() && hashFiles('build/customized/compliance.json') != '' }}
  run: |
    tar --acls --xattrs --selinux --numeric-owner --sparse \
      -cf customized.tar build/customized

- name: Save release for review
  if: ${{ !cancelled() && steps.archive.outcome == 'success' }}
  uses: actions/upload-artifact@v4
  with:
    name: customized-review
    path: customized.tar
```

During the build job, save an authenticated copy of
`build/customized/manifest.json` separately. Anyone who can replace the
workflow artifact must have no write access to this copy.

Download the artifact from the expected workflow run and verify its origin
before extracting it. Unpack the workflow artifact and extract the tar
archive in a clean project directory with GNU tar. Use a filesystem and
user mapping that support the original file metadata. The extraction
process needs permission to restore all recorded owners and attributes.

```shell
tar --acls --xattrs --xattrs-include='*' --selinux --numeric-owner \
    --same-owner -xpf customized.tar
```

Open `build/customized/compliance.html` to review the findings. For
[offline verification](/docs/bakery/next/compliance/#verify-the-release-offline),
use `customized` in place of `device`. Resolve any extraction errors first.
Bakery includes owners, permissions and extended attributes in the digests
of all directory outputs, including `filesystems`, `artifacts` and `bsp`.

## GitLab CI/CD

To run Rugix Bakery in GitLab CI/CD it needs to be configured such that it is able to start Docker containers.
If you are using the Docker-based GitLab Runner you must configure it in privileged mode.
For details, we refer to [GitLab's documentation](https://docs.gitlab.com/ee/ci/docker/using_docker_build.html#use-docker-in-docker).
