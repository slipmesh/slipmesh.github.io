---
title: OSPF, iBGP and BIRD on Talos Linux
description: How to run OSPF on Talos Linux with BIRD in a system extension, together with iBGP and BFD, before Kubernetes starts.
---

Talos Linux has had native BGP since 1.14, but no OSPF. slipmesh runs [BIRD](https://bird.nic.cz) in a system
extension, which gives a node OSPFv3, iBGP and BFD before kubelet starts.

## Who does what

- **OSPFv3** runs over the tunnels. It knows which links are up and finds the path to every node's loopback
  address.
- **BFD** notices a dead link sooner than OSPF's own timers do.
- **iBGP** runs between the loopback addresses and carries the pod and service ranges. With many nodes, some
  become route reflectors.
- **The kernel** gets the resulting routes, so any CNI that leaves a route to the node's pod range will do.

Kubelet and etcd use the loopback addresses. As long as any path to a node exists, its address stays the same.

## Why an extension and not a pod

A pod needs the Kubernetes API to be scheduled. If the API is reached over the network that this pod builds,
the cluster cannot start again after a full outage. A system extension starts from the machine config alone.

## Configuring it

You do not write BIRD's config by hand. The network is described in `slipmesh.yaml`:

```yaml
routing:
  bgp:
    as: 64500
  bfd: {}
  learn: [10.244.0.0/16]         # kernel routes to announce: the pod range
  announce: [10.96.0.0/12]       # the service range
```

`slipmesh-talos generate` turns the file into one machine config patch per node. The template of BIRD's config
can be replaced with your own. The [format's specification](https://github.com/slipmesh/sliplib/blob/main/docs/slipmesh-yaml.md)
lists every key, and [the router extension's documentation](https://github.com/slipmesh/talos-installer/blob/main/docs/router.md)
covers the extension itself.

## Looking at it on a node

```bash
talosctl -n 198.18.0.1 service ext-router
talosctl -n 198.18.0.1 logs ext-router
talosctl -n 198.18.0.1 get routes
```

The extension also runs `bird_exporter`, so Prometheus can collect the state of the protocols.
