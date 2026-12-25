---
title: AmneziaWG on Talos Linux
description: Run AmneziaWG on Talos Linux with a signed kernel module and a system extension that configures the interfaces from the machine config.
---

AmneziaWG is a fork of WireGuard with extra parameters for the look of its packets. slipmesh brings it to
Talos Linux as a kernel module and a service that configures the interfaces. The same module also runs plain
WireGuard links.

## Why it needs its own kernel

Talos only loads kernel modules signed with the key made during its kernel build, and that key is thrown away
afterwards. A module built separately is rejected. So [talos-kernel](https://github.com/slipmesh/talos-kernel)
builds the kernel and the module together, and signature checking stays on.

## Installing

A node gets the kernel and the extensions by upgrading to slipmesh's installer of the same Talos version:

```bash
talosctl -n 192.0.2.10 upgrade --image ghcr.io/slipmesh/talos-installer:v1.15.0-sm.2
```

Siderolabs extensions with kernel modules, such as ZFS, DRBD and NVIDIA, have to come from
`ghcr.io/slipmesh/talos-installer/extensions/<name>:v1.15.0-sm.2`. The modules in siderolabs' own images are
signed with another key, and this kernel does not load them. The README of talos-installer shows how to build
[an installer with more extensions](https://github.com/slipmesh/talos-installer#an-installer-with-more-extensions).

Releases are listed in [talos-installer](https://github.com/slipmesh/talos-installer/releases).

## Configuring

Load the module in the machine config:

```yaml
machine:
  kernel:
    modules:
      - name: amneziawg
```

For a whole network, describe the links in `slipmesh.yaml` with `type: amneziawg` and let
`slipmesh mint` create the keys and the parameters. The [quick start](/quick-start/) shows the steps with plain
WireGuard links. Both ends of a link get matching parameters from the same file.

To configure an interface by hand, see
[the mesh extension's documentation](https://github.com/slipmesh/talos-installer/blob/main/docs/mesh.md).

## Checking

```bash
talosctl -n 192.0.2.10 get extensions
talosctl -n 192.0.2.10 service ext-mesh
talosctl -n 192.0.2.10 get links
```

## Other platforms

Packages for OpenWrt, with the kernel module and LuCI support, have their own
[install page](https://slipmesh.github.io/openwrt/).
