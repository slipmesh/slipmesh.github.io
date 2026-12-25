---
title: "Troubleshooting: BIRD, OSPF and kernel modules on Talos Linux"
description: "What these errors mean on Talos Linux and how to fix them: strange next-hop, MTU mismatch with nbr, module with unavailable key is rejected."
---

## KRT: Received route ... with strange next-hop

BIRD found a kernel route whose gateway is not on any network of the interface. It is common at providers that
give a machine a `/32` address with the gateway outside it.

- For the default route it is harmless, as long as BIRD does not have to announce that route.
- A route that you add for BIRD to pick up needs the `onlink` flag. Without it BIRD ignores the route.

## MTU mismatch with nbr

The two ends of a link have different MTUs. The OSPF neighbors see each other, but never finish exchanging their
databases, so no routes appear.

Use one MTU for the whole network and change it on all nodes in one go. While the values differ, the link does
not carry OSPF routes.

## Loading of module with unavailable key is rejected

The kernel refused a module signed with a key it does not know. `modprobe` reports the same as
`Key was rejected by service`. The module and the kernel come from different builds, usually because a node
runs a stock Talos kernel with a slipmesh extension, or the other way round.

Take the installer and all extensions with kernel modules from the same slipmesh release.

## Error loading module "amneziawg": module not found

The node runs the stock Talos image. If the disk already had Talos when the config was applied, the image from
`UnattendedInstallConfig` is not installed. Upgrade the node to slipmesh's installer, as in
[step 4 of the quick start](/quick-start/#4-apply-the-configs).

## A node does not come back after installing over a running system

Write the image from the provider's rescue mode instead.

## Nodes stay NotReady

There is no CNI until you install one. See [step 5 of the quick start](/quick-start/#5-install-a-cni).
