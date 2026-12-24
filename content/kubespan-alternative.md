---
title: "KubeSpan or slipmesh: which one for a multi-provider cluster"
description: What KubeSpan does well, where it stops being enough for a Talos Linux cluster across several providers, and what slipmesh does differently.
---

KubeSpan is the WireGuard network built into Talos Linux. It takes one setting to turn on. Start with it, and
look further only when you run into one of its limits.

## Use KubeSpan when

- all nodes reach each other directly;
- only cluster nodes need the network;
- you want no network config of your own to look after.

## Where it stops being enough

| You need | KubeSpan | slipmesh |
| --- | --- | --- |
| Traffic between nodes that cannot reach each other directly | No transit: a peer carries only its own addresses | OSPF finds a path through other nodes |
| A router or another non-Talos device in the network | Peers are cluster members only | RouterOS and OpenWrt devices are nodes too |
| Links only between the nodes you choose | Every node is a peer of every other | Only the links you list; the path has the fewest hops |
| No discovery service | Requires cluster discovery, an external service by default | All links are in your own file |
| Chosen traffic to leave through a chosen node | Not its job | The egress operator |

Both come up without Kubernetes, so neither depends on the cluster it carries.

## What slipmesh costs you

- You keep `slipmesh.yaml` and apply generated configs yourself. New nodes do not join on their own.
- It runs its own kernel build, because Talos only loads modules signed with the key of its kernel build. You
  upgrade to slipmesh's installer images, not to the stock ones.
- It is a small project. KubeSpan is supported by Sidero Labs.

The KubeSpan column was checked against the source of Talos 1.15.0. Its
[documentation](https://docs.siderolabs.com/talos/v1.15/networking/kubespan) has the current details.
