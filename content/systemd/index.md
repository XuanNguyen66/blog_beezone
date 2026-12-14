---
title: "Add Systemd With Yocto"
---

## Configuring `systemd` on Yocto

In the current Yocto version, the default init system is **SysVinit**. To switch to `systemd`, remove `sysvinit` from the system by adding the following configuration to your `local.conf` or `distro` configuration file:

```bitbake
DISTRO_FEATURES_BACKFILL_CONSIDERED = "sysvinit"
VIRTUAL-RUNTIME_initscripts = " "
```

## Adding a Service

### 1. Recipe Directory Structure

{{< figure src="image1.png" caption="Directory structure of the hellosystemd recipe in meta-mycustom" class="my-custom-class" width="100%" >}}

### 2. Writing the Recipe File (`hellosystemd_1.00.bb`)

```bitbake
DESCRIPTION = "This is learn add service with systemd"
SECTION = "examples"

LICENSE = "MIT"
LIC_FILES_CHKSUM = "file://${COMMON_LICENSE_DIR}/MIT;md5=0835ade698e0bcf8506ecda2f7b4f302"

inherit systemd

SYSTEMD_SERVICE:${PN} = "hello.service"

SRC_URI:append = " file://hello-service.c \
                   file://hello.service"

S = "${WORKDIR}"

do_compile() {
    ${CC} ${CFLAGS} ${LDFLAGS} hello-service.c -o hello-service
}

do_install:append() {
    install -d ${D}${bindir}
    install -m 0755 hello-service ${D}${bindir}

    install -d ${D}${systemd_unitdir}/system
    install -m 0644 ${WORKDIR}/hello.service ${D}${systemd_unitdir}/system
}
```

{{< figure src="image2.png" class="my-custom-class" width="100%" >}}

### 3. Verifying the Service on the Target System

{{< figure src="image3.png" caption="Output of checking hello.service status with systemctl on QEMU" class="my-custom-class" width="100%" >}}

## Adding a Supervisor

In addition to launching processes, `systemd` acts as a **process supervisor** that monitors and automatically restarts a service if the process stops or crashes. To enable this behavior, add the `Restart` and `RestartSec` options under the `[Service]` section in `hello.service`:

```ini
[Unit]
Description=Hello Service

[Service]
ExecStart=/usr/bin/hello-service
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

After updating the recipe and running it on the target system, you can verify the supervision mechanism by terminating the process (`kill`) and observing `systemd` automatically restart the service via `systemctl status hello`:

{{< figure src="image4.png" class="my-custom-class" width="100%" >}}