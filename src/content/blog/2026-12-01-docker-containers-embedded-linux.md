---
slug: docker-containers-embedded-linux
title: "Docker Containers on Embedded Linux: A Practical Guide"
description: "When containers make sense on embedded Linux, which runtime to use, what fails in the field, and how balena, Torizon, Mender, and others compare."
authors: koehlma
date: 2026-12-01
tags:
  [
    rugix,
    containers,
    docker,
    docker compose,
    embedded linux,
    ota,
    edge,
    rugix apps,
  ]
---

A Docker Compose application on your laptop is easy to update: run `docker compose pull` and `docker compose up -d`, and if something goes wrong, look at the error and fix it. Once the application runs on a device inside a product, updates become much harder. A power cut during `docker compose up` can leave some services on the new version and others on the old one, and nobody is there to look at the error.

Containers are still a good fit for many embedded products. A gateway may run an MQTT broker, a protocol adapter, and a local dashboard, which are often developed by different teams and released more often than the operating system. With containers, each application ships with its own dependencies and on its own schedule, and devices in the same fleet can run different combinations of applications. Using containers in production, however, requires a few decisions: whether they fit your product at all, which runtime to build into your system image, and how to make application updates robust against power cuts, failed releases, and missing connectivity.

This article goes through these decisions in order, compares the tools that manage containerized applications on devices, and ends with a checklist for production.

<!-- truncate -->

:::tip
If you want a ready-made solution, [Rugix Apps](/docs/ctrl/application-management/), our open-source application manager for embedded Linux, handles the failures described here on any Linux system. Skip to [Application Management with Rugix Apps](#application-management-with-rugix-apps) to get started.
:::

## When Containers Make Sense on Embedded Devices

Containers cost storage, memory, and boot time, which are scarce on many embedded devices. Whether they are worth it depends mostly on how your applications are developed and released. They bring the most value when applications and the base system have different owners or release cycles:

- **Independent releases.** An application team can ship a new version without rebuilding and testing the entire system image, for example, a Yocto build that takes hours.
- **Dependency isolation.** Each application brings its own libraries and runtimes. A Python service can use a current Python version even when the vendor's board support package (BSP) is stuck on an old userland, and two applications with conflicting dependencies can run side by side.
- **Per-device composition.** All devices share one base image, and each device runs the applications it needs. This avoids building and maintaining a separate system image for every combination.
- **Consistent artifacts.** The container image that passes CI is the image that runs on the device. Developers can run it on their workstation with the same tools.
- **Third-party workloads.** Software from suppliers or customers runs in its own environment with limited access to the rest of the system.

These benefits have costs that weigh more on embedded hardware than on servers:

- **Storage.** Each container image carries its own userland. Keeping the previous version of an application for rollback adds the size of every layer that the two versions do not share.
- **Memory and boot time.** Docker runs two daemons, `dockerd` and `containerd`, which consume memory and delay the start of applications after boot.
- **Kernel requirements.** Containers need namespaces and cgroups in the kernel, and container engines usually store images on an overlay filesystem. Docker's [`check-config.sh`](https://github.com/moby/moby/blob/master/contrib/check-config.sh) script lists the required kernel options, which a custom BSP kernel may not enable by default.
- **Hardware access.** Applications that drive GPIOs, serial ports, cameras, or GPUs need access to device nodes, which weakens the isolation that containers provide.
- **A second update lifecycle.** Applications now have their own versions, rollbacks, and failure modes, which need the same reliability and security guarantees as system updates.

If a device runs a single application that you release together with the operating system, containers add costs without much benefit. In that case, building the application into the system image and shipping both with system updates is simpler. Containers start to pay off once applications have their own release cycle or devices need different sets of them.

## Choosing a Container Runtime

The container runtime is part of your system image. Changing it later requires a system update for every device in the field, and the runtime also determines which deployment files and tools you can use, so it is worth choosing carefully. Container images themselves are portable between runtimes, as long as you build them for the device's CPU architecture. The runtimes differ in resource usage, integration with the rest of the system, and how they describe applications that consist of several containers:

- **[Docker Engine](https://docs.docker.com/engine/) with [Docker Compose](https://docs.docker.com/compose/)** is the most widely known option and runs on common embedded platforms such as Raspberry Pi, NXP i.MX, and NVIDIA Jetson. A Compose file describes an application's containers, networks, and volumes in a single YAML file. Most tools for managing containers on devices, including all of those compared below, build on Compose.
- **[Podman](https://podman.io/)** runs containers without a central daemon. With [Quadlet](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html), containers become systemd units, which fits systems where systemd already supervises all services. For Compose files, [`podman compose`](https://docs.podman.io/en/latest/markdown/podman-compose.1.html) delegates to an external provider such as `docker-compose` or `podman-compose`.
- **[containerd](https://containerd.io/)** is the runtime underneath Docker. Used directly, for example with [nerdctl](https://github.com/containerd/nerdctl), it avoids the Docker daemon. nerdctl supports Compose files, with some [documented gaps](https://github.com/containerd/nerdctl/blob/main/docs/compose.md).
- **[balenaEngine](https://www.balena.io/engine)** is a Docker-compatible engine that balena builds for its platform. It adds features aimed at devices, such as image pulls that tolerate power loss and binary deltas.
- **[K3s](https://k3s.io/)** is a Kubernetes distribution for the edge that includes its own runtime. It makes sense when you need Kubernetes APIs on devices. A K3s server [requires](https://docs.k3s.io/installation/requirements) at least two cores and 2 GB of RAM before running any workloads, which rules it out for many embedded devices.

How the runtime gets into the system image depends on your build system. In Yocto, the [meta-virtualization](https://git.yoctoproject.org/meta-virtualization/) layer provides recipes for Docker, Podman, and containerd once you add `virtualization` to `DISTRO_FEATURES`. Buildroot has packages for Docker Engine and Docker Compose, and Debian-based images can install Docker's official packages. In each case, check that the kernel configuration provides the features that the runtime needs.

Because the runtime is part of the system image, updating it requires a system update, just like fixes for the kernel, the bootloader, and system libraries. Containers share the kernel of the host, so they do not replace system updates. Devices that run containers still need robust over-the-air (OTA) updates for the base system, typically with an A/B scheme that keeps the previous system as a fallback. Our [comparison of OTA update engines](/blog/2026-02-28-ota-update-engines-compared) covers the options.

Docker with Compose is a sensible default because of its ecosystem. The examples in this guide use it, but the problems described in the next section apply equally to the other runtimes.

## What Fails in the Field

The laptop workflow from the introduction downloads new images from a _container registry_, a server that stores and distributes images, and then replaces the running containers. It works because someone watches the output and steps in when something goes wrong. A device in the field has to handle this on its own. **At any time, it should run a complete version of each application that you released, and when an update fails, it should return to such a version without help.** Most of the problems below are ways in which the plain Docker workflow falls short of this.

### Interrupted Updates and Power Loss

A `docker compose pull` over a weak cellular connection may time out after downloading half of the images. The running application is unaffected, but the device has to retry later, and the half-finished download occupies storage in the meantime. A power cut during `docker compose up` is worse: it can leave some services on the new version and others on the old one, and nothing on the device records which version it is supposed to run. Power loss can also damage [files on Docker volumes](https://community.toradex.com/t/file-corruption-after-power-loss-on-docker-volume/28558) and [Docker's own state](https://community.toradex.com/t/how-to-avoid-metadata-writes-to-emmc-from-docker-engine-with-read-only-containers/29901), as users of devices with frequent power cuts report.

An update therefore needs the properties of a transaction. Download and verify everything before stopping the running version. Record the intended transition durably before starting it. On the next boot, check for an interrupted transition and complete it or undo it, so that the device always converges to a defined version without manual intervention.

### Rollback

Sooner or later, a new version will fail on some devices, for example, because of a hardware variant that the test lab does not have. Returning to the previous version requires its Compose file and all of its images on the device, together with a record of which version last worked. Two common practices break this. Image tags such as `latest` are mutable: they move to the new image, so the old Compose file now refers to new code. Cleanup commands such as `docker system prune -a` delete the images of every stopped version, including the rollback target.

To keep the previous version available for a rollback, reference images by _digest_ instead of by tag. A digest is the hash of the image content and therefore always identifies the same image. In addition, keep the images of the previous version on the device until the new version has proven to work, and remove them only then.

Automatic rollback also needs a definition of "works." Without [health checks](https://docs.docker.com/reference/compose-file/services/#healthcheck), Docker only knows whether a container's process is running, which says little about whether the service behind it is functional. `docker compose up --wait` waits until all services are running and every service with a health check reports healthy. Define a health check for each service, so that this command fails when the new version does not work, and treat its failure as the trigger for rollback.

### Persistent State

Containers are disposable by design, while devices accumulate state: databases, collected measurements, credentials, and calibration data. Keep this data in volumes or bind mounts on a writable data partition that survives system updates, never in a container's writable layer, which disappears when the container is recreated during an update. The same applies to the container engine's own storage, which holds the images of every installed version. Make sure that all of it ends up on the data partition. For example, fresh installations of Docker Engine 29 and later use the [containerd image store](https://docs.docker.com/engine/storage/containerd/), which keeps images under `/var/lib/containerd` instead of `/var/lib/docker`.

Schema changes need particular care. If version 2 migrates a database and then fails its health check, version 1 starts against a database in a format it does not understand, and the rollback fails exactly when you need it. Either keep migrations backward compatible for at least one version, or back up the data before migrating. No tool can make this decision for you, because only the application knows what its data means.

### Offline Devices and Registry Access

Many embedded devices cannot reach a container registry at update time. They run behind customer firewalls, on metered connections, or in air-gapped facilities where a technician brings updates on a USB stick. Pulling private images also requires registry credentials on every device, which you then have to scope, rotate, and revoke for the whole fleet.

The alternative is to bundle the images into the update itself. Export each image into an archive, for example, in the `docker-archive` format with [`skopeo copy`](https://github.com/containers/skopeo), and load it on the device with `docker image load`. The archive only carries a tag if you specify one when exporting, for example, `docker-archive:gateway.tar:example/gateway:1.2`, and the Compose file has to reference exactly that tag. Set `pull_policy: never` for each service, so that a missing image causes an error instead of an attempt to reach a registry. A bundled update can travel over any channel, and the device only needs to verify it.

### Bandwidth

Many devices are connected over cellular or satellite links, where you pay for every megabyte. Registry pulls reuse every layer whose digest has not changed, but they download each changed layer in full, even if only one file in it differs. Rebuilding a base image, for example, to pick up a security update, changes its layers and every layer built on top of them, so an update that changes a few files can still download most of the image. Ordering Dockerfile instructions from least to most frequently changing helps, but it does not remove the effect.

Binary delta updates compare the new version with the data that is already on the device and transfer only what differs, independent of layer boundaries. This can reduce download sizes substantially, as our [benchmarks of delta update techniques](/blog/efficient-delta-updates) show.

### Integrity and Authenticity

A device should only run software that you released. TLS verifies that the device talks to your registry, but anyone who can push to that registry, or compromise it, can still push code to your fleet. Verify each release separately against a publisher key that you trust. Image signing tools such as [Sigstore's cosign](https://docs.sigstore.dev/cosign/signing/signing_with_containers/) exist, but Docker is [retiring](https://www.docker.com/blog/retiring-docker-content-trust/) its own signature enforcement, Docker Content Trust, so the device needs a separate verification step and a trust policy. If updates are bundled, sign the bundle and verify the signature on the device before installing anything. The [Cyber Resilience Act](/cyber-resilience-act) makes integrity protection of software and updates a requirement for products sold in the EU, and it applies to application updates as much as to system updates.

### Per-Device Configuration

The same application often needs different settings on different devices, for example, the address of a site-specific server or a calibration value. Building a separate image for each configuration multiplies build and test effort. Editing files on the device leaves the configuration unversioned, so a rollback restores the old application with the new configuration, which may not work together. Keep configuration separate from the application, validate it before applying it, and version it together with the application so that a rollback restores both.

### Storage Growth

Docker does not remove images on its own, so every update adds images to the data partition. On a device with a few gigabytes of flash, the partition eventually fills up, and updates that worked at launch start failing months later. Layers shared between versions only help when their digests are identical. You need an explicit retention policy, for example, keeping the current and the previous version of each application, and a garbage collector that enforces it after each successful update.

### Diagnosing Failed Updates

When an update fails on a device that you cannot access, its logs are the only evidence of what went wrong. By default, Docker deletes a container's logs together with the container, and rolling back an update removes the containers of the failed version. Configure a [logging driver](https://docs.docker.com/engine/logging/configure/) such as `journald`, or save the logs of a failed version before removing it, and report the outcome of each update to your backend.

## Comparing balena, Torizon, Foundries.io, Mender, and Portainer

Implementing all of this yourself is a considerable amount of work, and several tools exist that do it for you. They differ in two ways that matter most when choosing one. First, some come with their own operating system and backend, while others work on any Linux system. Second, they differ in what triggers a rollback and whether a device can return to the previous version without network access. The following paragraphs describe each tool along these lines, based on its public documentation as of November 2026.

**A note on bias:** We develop Rugix, so we have an interest in how Rugix Apps compares. We have tried to describe each tool accurately and fairly. Please verify the claims against the linked documentation, which may have changed since publication, and [let us know](https://github.com/rugix/rugix/discussions) if we got something wrong.

**Docker Compose with your own scripts** gives you full control and no dependencies, but you implement and maintain everything this guide describes yourself: transactional updates, crash recovery, rollback, signing, and cleanup.

**[balena](https://www.balena.io/)** is a vertically integrated platform. Devices run balenaOS with balenaEngine, and a supervisor on the device pulls releases from balenaCloud or the self-hosted [openBalena](https://www.balena.io/open). On balenaCloud, [delta updates](https://docs.balena.io/learn/deploy/delta/) transfer binary differences between images, and [update strategies](https://docs.balena.io/learn/deploy/release-strategy/update-strategies/) trade downtime against memory and storage use. balena's documented [rollback framework](https://docs.balena.io/reference/os/updates/rollbacks) covers host OS updates. We did not find documentation of an automatic rollback for application releases; to return to an earlier release, you pin devices to it. balena is a strong choice if you want a complete platform and can adopt its operating system and backend.

**[Torizon](https://developer.toradex.com/torizon/)** from Toradex combines Torizon OS, the Aktualizr-Torizon update client, and Torizon Cloud, using [Uptane](https://uptane.org/) to secure update metadata. A device runs a single Compose file, and an application update replaces it: the device [pulls the referenced images and restarts the composition](https://developer.toradex.com/torizon/how-to/torizon-updates/torizon-updates-technical-overview/). If one of these commands fails, the device reapplies the previous Compose file. The documentation notes that it makes no further checks after the containers have started and covers health monitoring separately. [Lockboxes](https://developer.toradex.com/torizon/torizon-platform/torizon-updates/secure-offline-updates/secure-offline-updates-overview) package updates for offline installation.

**[Foundries.io](https://foundries.io/)** combines its Linux microPlatform (LmP) with FoundriesFactory and the open-source aktualizr-lite client. [Compose Apps](https://docs.foundries.io/latest/user-guide/containers-and-docker/compose-apps.html) are pinned to image digests when published, distributed through the factory's registry, and installed as part of targets signed according to [The Update Framework (TUF)](https://theupdateframework.io/). Devices can run a [selected subset](https://docs.foundries.io/latest/user-guide/fioctl/index.html) of a factory's apps, and aktualizr-lite [rolls back](https://docs.foundries.io/latest/reference-manual/ota/update-rollback.html) to the previous apps if the new ones fail to be created or started. By default, [Restorable Apps](https://docs.foundries.io/latest/reference-manual/docker/restorable-apps.html) keep a second copy of the app images on the device, so that apps can be restored without a download if Docker's image store breaks. [Offline updates](https://docs.foundries.io/latest/user-guide/offline-update/offline-update.html) install signed bundles that contain the operating system and, optionally, Compose Apps.

**[Mender](https://mender.io/)** added a [docker-compose update module](https://docs.mender.io/artifact-creation/create-a-docker-compose-update-artifact) in Mender Client 6.0, replacing its discontinued Application Update Module. The module, licensed under Apache 2.0, bundles the images into the Mender Artifact, which devices receive from a Mender Server or install standalone. It waits for the containers to become running and healthy and rolls back to the previous composition through Mender's update state machine. In its [current implementation](https://github.com/mendersoftware/mender-container-modules), it keeps one composition per device, so installing an artifact for a different Compose project replaces the running one. It also retains the previous composition only until the deployment finishes, so a later rollback means installing the old artifact again. A delta variant of the module exists but is not publicly available. The module is a natural fit if you already use Mender for system updates.

**[Portainer](https://www.portainer.io/)** manages Docker hosts through a web interface, and its Edge Agent extends this to devices that connect to the Portainer Server. [Edge Stacks](https://docs.portainer.io/portainer-documentation/2.39-lts/user/edge/stacks) deploy Compose files to groups of devices, which pull the images from a registry. Rollback works at the fleet level: in Portainer Business Edition, when a [staged rollout](https://docs.portainer.io/portainer-documentation/2.39-lts/user/edge/stacks/add#update-configurations) fails in one group, Portainer can roll back the devices that it has already updated. A device does not revert on its own when the new version fails a health check. Portainer suits teams that want to manage devices interactively, much like small servers.

The following two tables summarize the comparison and include Rugix Apps, which we describe in the next section. The first table shows what each tool requires and how images reach the device:

|                       | On the Device                  | Backend                      | Image Delivery          |
| --------------------- | ------------------------------ | ---------------------------- | ----------------------- |
| **Compose + scripts** | Docker and Compose             | Your own                     | Your choice             |
| **balena**            | balenaOS                       | balenaCloud or openBalena    | Registry pull           |
| **Torizon**           | Torizon OS                     | Torizon Cloud                | Registry pull, Lockbox  |
| **Foundries.io**      | Linux microPlatform            | FoundriesFactory             | Registry pull, bundle   |
| **Mender**            | Mender Client, Docker, Compose | Mender Server, or standalone | Bundled in the artifact |
| **Portainer Edge**    | Edge Agent, Docker             | Portainer Server             | Registry pull           |
| **Rugix Apps**        | Rugix Ctrl, Docker, Compose    | Any, or standalone           | Bundled, or registry    |

The second table shows how they behave during and after an update. Its _Independent Apps_ column counts the applications that a device can version and update separately. A single Compose file can contain many services, but they then share one version and are always updated together:

|                       | Automatic Rollback            | Offline Rollback                | Independent Apps | App Deltas             |
| --------------------- | ----------------------------- | ------------------------------- | ---------------- | ---------------------- |
| **Compose + scripts** | Self-built                    | Self-built                      | Several          | Registry layers        |
| **balena**            | Not documented                | Not documented                  | One release      | Binary deltas[^balena] |
| **Torizon**           | If an update command fails    | During an update                | One Compose file | Registry layers        |
| **Foundries.io**      | If an app fails to start      | During an update                | Several          | Registry layers        |
| **Mender**            | If not healthy in time        | During an update                | One composition  | Not public             |
| **Portainer Edge**    | Fleet-level, Business Edition | Not documented                  | Several          | Registry layers        |
| **Rugix Apps**        | If not healthy in time        | To any retained version[^rugix] | Several          | Block-based, static    |

[^balena]: Documented for balenaCloud. The self-hosted openBalena is not covered by the delta documentation.

[^rugix]: With bundled images, which is the default. `rugix-ctrl apps gc` keeps the current and the previous version by default.

## Application Management with Rugix Apps

The tools above fall into two groups. balena, Torizon, and Foundries.io handle application updates as part of a complete platform, including their own operating system and backend. Mender's module and Portainer work on systems that you build yourself, but Mender's module runs a single composition and keeps the previous one only until an update completes, and Portainer rolls back only at the fleet level. We built [Rugix Apps](/blog/2026-03-23-rugix-apps) for teams that build their own Linux system and want robust application updates on the device without committing to a specific operating system or backend. It is part of [Rugix Ctrl](/docs/ctrl), our open-source, on-device update engine for embedded Linux. It has been stable since Rugix Ctrl 1.5 and uses the same bundle format and verification as Rugix Ctrl's system updates. You can use it with Rugix system updates or on its own on any Linux system with Rugix Ctrl installed.

Rugix Apps installs each version of an app as a new, immutable _generation_ and keeps the previous generations on the device. For Docker Compose apps, Rugix Bundler, the build-side tool that creates Rugix bundles, packs the Compose file and all images into a single bundle:

```shell
rugix-bundler apps pack docker-compose \
    --platform linux/arm64 \
    --app iot-gateway \
    docker-compose.yml \
    ./iot-gateway-v2.rugixb
```

Rugix Bundler copies the images with `skopeo` and rewrites the Compose file to reference them under bundle-local tags with `pull_policy: never`. The device needs Docker with Docker Compose and installs the bundle from a file, a USB stick, or any HTTP server, without access to a registry. Rugix Ctrl refuses to install a bundle that it cannot verify. For a quick test, pass the hash that Rugix Bundler prints, which you transfer to the device through a channel that you trust:

```shell
rugix-ctrl apps install --bundle-hash HASH iot-gateway-v2.rugixb
```

In production, [sign](/docs/ctrl/updates/signed-updates) bundles instead, and Rugix Ctrl verifies the signature against the root certificates configured on the device. Installing a bundle creates a new generation, which Rugix Ctrl marks as complete only after all of its files have been written.

Rugix Ctrl then activates the new generation with `docker compose up --wait`. If a service fails its health check, Rugix Ctrl automatically attempts to switch back to the previous generation, whose images are still on the device, so the rollback needs no network connection. Rugix Ctrl records each transition before it starts. With its [recovery service](/docs/ctrl/application-management/internals#crash-recovery) enabled, it completes interrupted transitions on the next boot after a power cut. To keep the switch itself within a maintenance window, you can install a generation with `--no-activate` and activate it later. If version 2 starts but misbehaves in a way that its health checks do not catch, `rugix-ctrl apps rollback iot-gateway` returns to the previous generation.

Rugix Apps also covers the remaining problems from this guide:

- **Persistent state.** Each app has a data directory that survives across generations, which Compose files reference through the `RUGIX_APP_DATA_DIR` variable.
- **Bandwidth.** App bundles support the same [delta updates](/docs/ctrl/updates/delta-updates) as system updates: block-based dynamic deltas that reuse data already on the device, and pre-computed static deltas for the smallest downloads.
- **Configuration.** Apps can declare a JSON Schema for [device-specific configuration](/docs/ctrl/application-management/configuration). Rugix Ctrl validates configuration before applying it and restores the matching configuration revision on rollback.
- **Storage.** A content-addressed [store](/docs/ctrl/reference/store) keeps the images of all generations and saves each distinct chunk of data only once. Docker additionally holds the loaded images of the active generation. `rugix-ctrl apps gc` removes old generations and their data, keeping the current and the previous generation by default.
- **Diagnosis.** When an activation fails, Rugix Ctrl saves the recent [logs](/docs/ctrl/application-management/logs) of the failed containers before it removes them.

Besides Docker Compose, Rugix Apps manages single binaries supervised by systemd and arbitrary workloads through [custom scripts](/docs/ctrl/application-management/orchestrators/generic). Rugix Apps manages apps on a single device. To roll out app versions across a fleet, [Nexigon](https://docs.nexigon.dev/software/apps) manages Rugix Apps on each device, including maintenance windows and gradual rollouts. The [announcement of Rugix Apps](/blog/2026-03-23-rugix-apps) walks through a complete example, and the [documentation](/docs/ctrl/application-management/) covers all options.

## Production Checklist

Whichever tool you choose, check the following before shipping devices that run containers:

- The base system is updated as a whole, for example, with A/B updates, and includes the container engine.
- All container engine storage and application data live on a writable data partition, separate from the read-only system.
- Every image is referenced by digest or by a tag that never moves.
- Devices can install updates without registry access, or you have accepted that they cannot.
- Every service defines a health check, and an update counts as successful only once all services are healthy.
- The previous version stays on the device until the new version has proven to work.
- Interrupted updates complete or roll back automatically on the next boot.
- Database migrations keep the previous version working, or the data is backed up before migrating.
- Devices verify the signature of every update before installing it.
- Device-specific configuration is versioned together with the application.
- Old versions are garbage collected according to an explicit retention policy.
- Logs of failed updates survive the rollback and reach your backend.

Before the first devices ship, test these properties on real hardware. Install an update with the network disconnected: it should install and activate without reaching a registry. Cut the power while the new version is being activated: after the reboot, the device should run one complete version without operator intervention. Ship a version that fails its health check: the previous version should be running and healthy again, and the logs of the failed version should still be readable.

## Conclusion

Containers let embedded teams release applications independently of the base system and compose different workloads per device. Running them reliably in the field takes more than `docker compose up`: updates must be transactional, rollback must work without the network, and devices must verify what they install. To choose a tool, start with what it requires: balena, Torizon, and Foundries.io come with their own operating system and backend, while Mender's docker-compose module, Portainer, and Rugix Apps work on systems that you build yourself. Then check what triggers a rollback and whether a device can return to the previous version offline. Rugix Apps attempts to restore the previous version when a new one fails its health checks, can reactivate retained versions without registry access when their images are bundled, and does not depend on a specific backend. You can [try it](/docs/ctrl/application-management/) on any Linux device with Rugix Ctrl.

We welcome questions and feedback on [GitHub](https://github.com/rugix/rugix) and in our [Discord community](https://discord.gg/cZ8wP9jNsn).

---

At [Silitics](https://silitics.com), we help companies build robust and secure embedded Linux products. If you are planning how to deploy applications to your devices, [we'd love to hear from you](mailto:hello@silitics.com).
