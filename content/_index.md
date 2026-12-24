---
title: Kubernetes on plain VMs from different providers
description: slipmesh builds the network of a Talos Linux Kubernetes cluster over public addresses, using WireGuard or AmneziaWG tunnels, OSPF and iBGP. No VPC, no managed control plane.
---

slipmesh is a set of Talos Linux system extensions and tools that join machines at different providers into
one Kubernetes cluster. All it needs from a provider is a Linux machine, and a public address on at least one
end of each tunnel. There is no VPC, no private network and no cloud load balancer to depend on.

The operating system brings the network up before kubelet starts, so the network never waits for the
Kubernetes API it carries.

![Three nodes at three providers: the tunnel between node-a and node-b is down, and their traffic goes through node-c](/network.svg)

## What it does

- **Tunnels.** WireGuard or AmneziaWG between the nodes, only where you want a link.
- **Routing.** OSPFv3 finds the path between nodes, and iBGP carries the pod and service ranges. When a link
  goes down, traffic goes through a neighbor.
- **Firewall.** An nftables ruleset closes internal ports on the public interface.
- **One file.** `slipmesh.yaml` describes the whole network. The tools check it and generate each node's config.
- **Routers too.** MikroTik RouterOS and OpenWrt devices can be nodes of the same network.

Two optional operators run inside the cluster: [egress](https://github.com/slipmesh/egress) sends chosen
destinations out through chosen nodes, and [roadwarriors](https://github.com/slipmesh/roadwarriors) gives
laptops and phones access to the network, with access rules.

## Is it for you?

It fits when your nodes are at several providers, when not all of them can reach each other, or when a router
outside the cluster has to be in the same network.

If all your nodes reach each other directly and only the cluster needs the network, use KubeSpan, which is
built into Talos. [KubeSpan or slipmesh](/kubespan-alternative/) compares the two.

## Where to start

- [Quick start](/quick-start/): three machines, one cluster.
- [OSPF and BIRD on Talos Linux](/talos-ospf-bird/): how routing works.
- [AmneziaWG on Talos Linux](/amneziawg-talos/): the kernel module and its config.
- [Troubleshooting](/troubleshooting/): error messages and what they mean.
