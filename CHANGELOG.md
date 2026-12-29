# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## Unreleased

## v0.1.4

Chart 0.1.4 installs this controller. Upgrade the Ankra Cloud API before requesting PROXY v2.

### Changed

- Chart 0.1.3: a stall of the Kubernetes API server or etcd of 10 to 30 seconds no longer restarts the controller. It
  exits when it cannot renew its leader lease, and with the defaults of Kubernetes controllers (15s lease, 10s to renew)
  every such stall did that. The chart now sets a 45s lease and 30s to renew it (`leaderElection`). After a crash the
  next controller waits up to 45s for the old lease, before up to 15s.

### Security

- Update OpenTelemetry to 1.47.0 for GO-2026-6975, GO-2026-6974 and GO-2026-6505.
- Chart 0.1.2: the ClusterRole no longer grants `serviceaccounts` create/get or `serviceaccounts/token` create. The
  controller runs every controller with the pod's own ServiceAccount (the chart never sets
  `--use-service-account-credentials`), so it never used them, and they let anyone who controls the pod mint a token
  for any ServiceAccount in the cluster. `extraArgs` that turn `--use-service-account-credentials` on are now refused
  at render time: the chart has no RBAC for per-controller ServiceAccounts, so that mode never worked with it.

### Added

- Dedicated TCP Services can request PROXY v2 with `load-balancer.ankra.cloud/proxy-protocol: "v2"` on a supporting cloud API. Existing Services keep plain TCP.

- Chart 0.1.2: `values.schema.json` types every value the chart reads (unknown keys are still accepted), and
  helm-unittest suites for the RBAC and the Deployment.

### Fixed

- A Service of type LoadBalancer now lists the IPv6 address of every VM of its load balancer, not only the first
  VM's. A load balancer pair has one IPv6 address per VM and none that moves between them, so with a single address
  on the Service a fault on the first VM's host took the Service's hostnames down while the second VM kept serving.
  Names published from the Service (external-dns, an ingress controller's published service) get one AAAA record per
  VM. The IPv4 address is unchanged: it already moves between the VMs.

## v0.1.1

### Fixed

- Services of type LoadBalancer no longer stay pending with "get_zone_capabilities: decode the answer: json: cannot
  unmarshal number into Go struct field zoneCapabilitiesDocument.stage of type string": the zone's `stage` is read
  as the number the API sends, and the compute node count comes from `compute_nodes`.
- A load balancer created without `load-balancer.ankra.cloud/ipv4` no longer gets the priced IPv4 address: the
  controller now always sends `public_ipv4`, which the API defaults to true.
- Load balancers past the first page of `list_load_balancers` are found again: the controller follows `next_cursor`.
- Labels are sent with `create_load_balancer`, so a new load balancer carries them from the start.

### Changed

- `api/openapi.yaml` and the generated client are synced with the current Ankra Cloud OpenAPI document;
  `update_load_balancer`, `replace_load_balancer_members` and `get_zone_capabilities` go through the generated client.

## v0.1.0

First public release.

### Added

- The cloud controller manager for provider `ankracloud`: InstancesV2 maps nodes to servers
  (`ankracloud://<zone>/<server-id>`) and sets their addresses (IPv6 first), instance type, zone and region.
- Services of type LoadBalancer: one Ankra load balancer per Service, or the Service's members on a combined edge
  (`load-balancer.ankra.cloud/edge`), with TCP ports, member swaps on node changes, health-check annotations, opt-in
  IPv4, and single-VM load balancers on zones with one compute node.
- The Helm chart `ankra-cloud-ccm`, published to https://ankraio.github.io/ankra-charts and
  `oci://share.ankra.cloud/charts`, and plain manifests in `deploy/`.
- Multi-arch images (linux/amd64, linux/arm64) at `share.ankra.cloud/library/ankra-cloud-ccm`, distroless and
  non-root, built without a daemon with ko, with an SPDX SBOM.
