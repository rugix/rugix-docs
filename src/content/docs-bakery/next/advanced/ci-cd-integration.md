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

If you enable [release compliance](/docs/bakery/next/compliance/) for
`customized`, add this step after the build. It preserves the release
directory even when a policy check fails, so you can open `compliance.html`
and verify the evidence offline.

```yaml
- name: Save release for review
  if: ${{ !cancelled() }}
  uses: actions/upload-artifact@v4
  with:
    name: customized-review
    path: build/customized/
```

Keep access to this artifact restricted to reviewers. It can contain source
code and build material. Store a trusted copy of `manifest.json` separately.

## GitLab CI/CD

To run Rugix Bakery in GitLab CI/CD it needs to be configured such that it is able to start Docker containers.
If you are using the Docker-based GitLab Runner you must configure it in privileged mode.
For details, we refer to [GitLab's documentation](https://docs.gitlab.com/ee/ci/docker/using_docker_build.html#use-docker-in-docker).
