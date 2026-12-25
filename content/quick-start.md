---
title: "Quick start: a Talos cluster on three VMs at different providers"
description: Build a Kubernetes cluster from three VMs at different providers with Talos Linux and slipmesh, step by step, with the full configs.
---

The result is a three-node Kubernetes cluster whose nodes talk over their own encrypted, routed network. Each
node is at its own provider and runs the control plane.

> If a step does not work for you, open an issue in
> [talos-installer](https://github.com/slipmesh/talos-installer/issues).

## What you need

- Three machines, amd64 or arm64, each with a public IPv4 address.
- UDP ports 51830 to 51832 open between them, and TCP 6443 and 50000 open to you.
- A DNS name with the addresses of all three machines behind it, `api.example.com` below.
- On your workstation: `talosctl` 1.15, `kubectl`, and Rust to build the two tools.

```bash
cargo install --locked --git https://github.com/slipmesh/sliplib --tag v0.45.0 slipmesh
cargo install --locked --git https://github.com/slipmesh/talos-extensions --tag v1.15.0+sm.1 slipmesh-talos
```

Both are also attached to the releases as ready binaries for Linux.

## 1. Describe the network

Save this as `mesh.yaml` and put your own addresses in. The addresses here are documentation ranges: for
`loopback` and `tunnel`, take two private ranges that are free in your networks, and use the `loopback` one in
the next step too. Every node has two links, so any one of them can fail.

```yaml
slipmesh:
  kind: network
  version: 2
  revision: 1
addressing:
  loopback:                      # internal addresses of the nodes
    ipv4: 198.18.0.0/24
    ipv6: 3fff:0:0:1::/64
  tunnel:                        # addresses on the links, kube-proxy needs them
    ipv4: 198.18.1.0/24
routing:
  bgp:
    as: 64500
  bfd: {}                        # default timers
  learn: [10.244.0.0/16]         # the pod range
  announce: [10.96.0.0/12]       # the service range
mesh:
  links:
    a-b:
      type: wireguard
      ends: {node-a: {}, node-b: {}}
      wireguard: {port: 51830}
    b-c:
      type: wireguard
      ends: {node-b: {}, node-c: {}}
      wireguard: {port: 51831}
    a-c:
      type: wireguard
      ends: {node-a: {}, node-c: {}}
      wireguard: {port: 51832}
nodes:
  node-a:                        # provider 1
    platform: talos
    node_id: 0.0.0.1
    underlay:
      wan: {endpoint: {ipv4: 192.0.2.10}}
  node-b:                        # provider 2
    platform: talos
    node_id: 0.0.0.2
    underlay:
      wan: {endpoint: {ipv4: 198.51.100.20}}
  node-c:                        # provider 3
    platform: talos
    node_id: 0.0.0.3
    underlay:
      wan: {endpoint: {ipv4: 203.0.113.30}}
---
slipmesh:
  kind: vars
internal_ports:                  # closed on the public interface
  tcp: [179, 2379, 2380, 10250]
```

Create the keys, check the files and generate a patch for each node:

```bash
slipmesh mint --in mesh.yaml --edit mesh-secrets.yaml
slipmesh check --in mesh.yaml mesh-secrets.yaml
slipmesh-talos generate --in mesh.yaml mesh-secrets.yaml
```

`mesh-secrets.yaml` and `patches/` hold private keys. Do not commit them unencrypted.

## 2. Generate the Talos config

Kubelet and etcd have to use the internal addresses, which is what `nodeIP` and `advertisedSubnets` are for.
Set the disk to the one your machines have.

```yaml
# common.yaml
machine:
  kernel:
    modules:
      - name: amneziawg
  sysctls:
    net.ipv6.conf.all.forwarding: "1"
    net.ipv6.conf.default.keep_addr_on_down: "1"
---
apiVersion: v1alpha1
kind: UnattendedInstallConfig
installer:
  image: ghcr.io/slipmesh/talos-installer:v1.15.0-sm.1
provisioning:
  diskSelector:
    match: disk.dev_path == "/dev/sda"
---
apiVersion: v1alpha1
kind: KubeNodeConfig
nodeIP:
  validSubnets: [198.18.0.0/24, "3fff:0:0:1::/64"]
---
apiVersion: v1alpha1
kind: KubeNetworkConfig
podSubnets: [10.244.0.0/16]
serviceSubnets: [10.96.0.0/12]
---
apiVersion: v1alpha1
kind: KubeFlannelCNIConfig
$patch: delete
```

```yaml
# controlplane-patch.yaml
apiVersion: v1alpha1
kind: EtcdMemberConfig
advertisedSubnets: [198.18.0.0/24, "3fff:0:0:1::/64"]
```

```bash
talosctl gen config demo https://api.example.com:6443 \
  --config-patch @common.yaml \
  --config-patch-control-plane @controlplane-patch.yaml
```

## 3. Boot Talos on the machines

How to do it depends on the provider: start the machine from a Talos image, boot the ISO, or write the disk
image from rescue mode. The Talos documentation has
[instructions for many platforms](https://docs.siderolabs.com/talos/v1.15/platform-specific-installations/).

## 4. Apply the configs

A machine that booted Talos without a config waits for one. Do this for every node with its own address and
patch:

```bash
talosctl apply-config --insecure -n 192.0.2.10 -f controlplane.yaml -p @patches/node-a.yaml
```

A machine booted from the ISO or over the network now installs slipmesh's image by itself. A machine whose disk
already had a Talos image, from the provider or written in rescue mode, keeps the stock one. Upgrade every such
node before going on:

```bash
talosctl --talosconfig talosconfig -e 192.0.2.10 -n 192.0.2.10 upgrade --drain=false --wait=false \
  --image ghcr.io/slipmesh/talos-installer:v1.15.0-sm.1
```

Both flags are required here: there is no Kubernetes to drain, and the node is not ready until etcd starts. The
node reboots in the background. Go on when this says `Running` on every such node:

```bash
talosctl --talosconfig talosconfig -e 192.0.2.10 -n 192.0.2.10 service ext-mesh
```

Then start etcd once, on one node, and get the kubeconfig:

```bash
talosctl --talosconfig talosconfig config endpoint 192.0.2.10 198.51.100.20 203.0.113.30
talosctl --talosconfig talosconfig -n 192.0.2.10 bootstrap
talosctl --talosconfig talosconfig -n 192.0.2.10 kubeconfig
```

## 5. Install a CNI

Pods need a bridge on each node, and the routes between nodes are already there. The small
[cni-config](https://github.com/slipmesh/cni-config) sets the bridge up:

```bash
kubectl apply -f https://github.com/slipmesh/cni-config/releases/download/v0.2.0/daemonset.yaml
```

## 6. Check

```bash
kubectl get nodes -o wide
talosctl --talosconfig talosconfig -n 192.0.2.10 service ext-mesh
talosctl --talosconfig talosconfig -n 192.0.2.10 service ext-router
```

The nodes are `Ready` with internal addresses from `198.18.0.0/24`, and both services are `Running`. If not,
see [Troubleshooting](/troubleshooting/).

All three nodes run the control plane, and Talos keeps ordinary pods off such nodes by default. Your own pods
stay `Pending` until you add a worker or remove the `node-role.kubernetes.io/control-plane` taint. This is
normal.
