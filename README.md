# homeserver

This is my full homeserver setup.

## Hardware

- [ASUS PRIME B760M-A D4-CSM](https://www.asus.com/motherboards-components/motherboards/prime/prime-b760m-a-d4-csm/)
- [Intel® Core™ i3-12100](https://ark.intel.com/content/www/us/en/ark/products/134584/intel-core-i3-12100-processor-12m-cache-up-to-4-30-ghz.html)
- [CP2K16G4DFRA32A RAM](https://www.crucial.de/memory/ddr4/CP2K16G4DFRA32A)
- [LEICKE 120 W power supply](https://www.leicke.eu/de/products/NT03015)
- [PicoPSU-150-XT](https://www.mini-box.com/picoPSU-150-XT)
- [IPC-C236 Case](https://www.yakkaroo.de/19-zoll-2he-server-gehaeuse-ipc-c236-36cm-kurz)
- [Noctua NF-A8 PWM](https://www.noctua.at/en/products/nf-a8-pwm)
- [Delock SATA power Y-cable](https://www.delock.de/produkt/60135/merkmale.html?g=835)
- [SDDR-B531-GN6NN card reader](https://www.westerndigital.com/de-de/products/accessories/sandisk-mobilemate-uhs-i-usb-3-0-microsd-reader-writer?sku=SDDR-B531-GN6NN)
- [SDSQXAH-064G-GN6GN microSD](https://www.westerndigital.com/products/memory-cards/sandisk-extreme-uhs-i-for-mobile-gaming-microsd?sku=SDSQXAH-064G-GN6GN)
- [DIEWU TXA403-10G-4X](https://24wireless.info/diewu-txa403-and-txa405)
- [Intel I350-T2](https://www.intel.de/content/www/de/de/products/sku/84804/intel-ethernet-server-adapter-i350t2v2/specifications.html)
- WD Red WD40EFRX 4TB
- WD Blue SN580 2TB
- Samsung SSD 980 1TB
- Samsung SSD 860 1TB


### Smart Home

- [Pulse-Eight P8-USBCECv1](https://www.pulse-eight.com/p/104/usb-hdmi-cec-adapter)
- [nRF52840 Dongle](https://www.nordicsemi.com/Products/Development-hardware/nRF52840-Dongle)
- CC2652P USB dongle

## Installation

### CoreOS

Convert ignition config

```bash
podman run --interactive --rm quay.io/coreos/butane:release --pretty --strict < coreos/homeserver.bu > coreos/homeserver.ign
```

Download current OS image:

```bash
podman run --privileged --rm -v .:/data -w /data quay.io/coreos/coreos-installer:release download --architecture x86_64
```

Write to micro SD:

```bash
sudo podman run --privileged --rm -v /dev:/dev -v /run/udev:/run/udev -v .:/data -w /data quay.io/coreos/coreos-installer:release install --offline --image-file fedora-coreos-37.20221106.3.0-metal.x86_64.raw.xz --ignition-file coreos/homeserver.ign /dev/mmcblk0
```

### Install additional packages

```bash
rpm-ostree install dmidecode efivar gcc hdparm htop inotify-tools kernel-devel-matched lm_sensors make node-exporter pciutils powertop s-tui stress tcpdump usbutils
```

- dmidecode, efivar, lm_sensors, powertop, s-tui, stress: Useful on x86
- hdparm: For putting the backup HDD to sleep
- htop: it's just very useful
- inotify-tools: required for my syncthing rsyncd setup
- node-exporter: for recording system information
- pciutils, tcpdump, usbutils: useful for debugging
- gcc, kernel-devel-matched, make: for building r8127

### Trust my own CA

The gotify client needs this.

```bash
update-ca-trust
```

### Create containers user

Source: https://github.com/podman-container-tools/podman/blob/cde3c3fc285e60cd53b4766a69eab5e1be8904c2/troubleshooting.md?plain=1#L1478

```bash
useradd --comment "Helper user to reserve subuids and subgids for Podman" \
        --no-create-home \
        --shell /usr/sbin/nologin \
        containers
```

### Update

```bash
./update
```

## Manual Updates

### Updates on reboot

These use container images which are built and updated locally, but don't cause
a service restart to prevent interruption. A reboot of the OS or specific
containers will cause them to use the new image though.

- libvirt

### Manual image pull

These use public images but aren't auto updated, to prevent breaking changes to
interrupt the services that use them.

- homeassistant
- immich-*
- zigbee2mqtt

### Manual image version change

These pin a version in the container file and auto update from the registry.
This allows receiving security updates without causing breaking changes.

- bitwarden
- emqx
- gotify
- otbr
- share-media-webdav
- victoriametrics

### Manual Containerfile update

These are images I build locally, which fix base image or source code versions.

- jool
- libvirt
- radvd

### Manual code and image update

These are tools I maintain myself and need to be updated and built on their
GitHub repositories.

- restic-backup-1
- gitmirror

### uosserver

- Stop the container: `systemctl stop uosserver`
- Update the image: `systemctl start uosserver-image-update`
- Update APP_VERSION in uosserver-update and uosserver.container.
- `uosserver-update`
- `systemctl start uosserver`
