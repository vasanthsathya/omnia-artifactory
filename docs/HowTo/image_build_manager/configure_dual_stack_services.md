# Configure Image Build for Dual-Stack

## Overview

Image Build Manager runs MinIO (port `9000`, console `9001`) and the local container registry (port `5000`) on the Omnia Infrastructure Manager (OIM). When the OIM is dual-stack, both services answer over IPv4 and IPv6. Build hosts and nodes address them by the OIM host name in every deployment, dual-stack or IPv4-only.

Image Build Manager does the following:

- Makes MinIO, its console, and the local registry reachable over the OIM IPv4 address and, in a dual-stack deployment, the OIM IPv6 address. IPv6 exposure mirrors IPv4 exposure. It adds no port and no address scope that IPv4 does not already have.
- Configures the x86_64 build host (the OIM) and the aarch64 build host to address the registry and MinIO by the OIM host name.
- Writes `s3_configurations.endpoint_url` in `build_status.yml` with the OIM host name, and always writes `s3_configurations.boot_endpoint_url`.
- Checks that every built image contains the network components that nodes need to configure a static IPv6 address after boot.

Nodes boot over IPv4. Image Build Manager does not support fetching the root file system over IPv6 during boot.

## How the endpoints are chosen

### Storage endpoint in `build_status.yml`

| Storage | `endpoint_url` | `boot_endpoint_url` |
|---|---|---|
| Local MinIO (dual-stack or IPv4-only) | `http://<OIM host name>:9000` | Empty |
| External S3, host name or IPv4 address | The configured value | Empty. Orchestrator uses `endpoint_url`. |
| External S3, IPv6 address | The configured value | The IPv4-reachable `boot_endpoint_url` that you configure. Empty when you configure none; Orchestrator then stops provisioning before any node boots. |
| `build_status.yml` from an earlier release | Replaced by the host name on the first run | Empty. The key is added. |

`endpoint_url` for local MinIO never holds the IPv4 address. The OIM host name is mandatory: when no host name is available, the run fails before any build starts and names the missing input. The host name resolves to the OIM admin IPv4 address through the Omnia-managed `/etc/hosts` entry, so the same value works in IPv4-only and dual-stack deployments.

`boot_endpoint_url` is always present in `build_status.yml`. An empty value means that Orchestrator uses `endpoint_url`. Image Build Manager never writes an IPv6 address into it and rejects a configured value that is an IPv6 address, because the boot network is IPv4-only.

If you configure `boot_endpoint_url` but it is not used (local MinIO, or an external S3 whose `endpoint_url` is a host name or an IPv4 address), Image Build Manager ignores it. The run prints a warning that names the ignored value, pauses for 10 seconds, and continues with the field empty.

Because nodes fetch the root file system by the S3 host name, cluster DNS must resolve the OIM host name during network boot. See [Cluster DNS](../../Overview/cluster_dns.md). An external S3 given as an IPv4 address is used as is.

### External S3 endpoint

A user-provided endpoint (for example PowerScale) is passed through unchanged as `endpoint_url`. Use a host name, an IPv4 address, or an IPv6 address in brackets, for example `https://[fd00::200]:9021`. An IPv6 address without brackets fails validation with a message that IPv6 literals must be bracketed. Image Build Manager keeps the brackets in the client configuration that it derives, for example `host_base = [fd00::200]:9021` in the `s3cmd` configuration.

When `endpoint_url` is an IPv6 address, also set `s3_configurations.boot_endpoint_url` to a host name that has an A record, or to an IPv4 address:

```yaml title="File: /opt/omnia/image_build_manager/input/project_default/image_build_config.yml"
s3_configurations:
  provider: "powerscale"
  endpoint_url: "https://[fd00::200]:9021"
  boot_endpoint_url: "https://172.16.107.200:9021"
```

### Registry host form

The local registry serves plain HTTP. Build hosts address it as `<OIM host name>:5000` in every deployment. Every client setting that marks the registry as TLS-disabled names the same form, on the OIM and on the aarch64 build host, so a pull or push by `<OIM host name>:5000` does not fail on TLS.

## Prerequisites

- Enable dual-stack on the OIM. See [Enable or disable dual-stack](../main/configure_environment.md#enable-or-disable-dual-stack-optional). The run fails, and states that setup must be rerun, if the default Podman network has no IPv6 subnet.
- Allow TCP ports `9000`, `9001`, and `5000` over IPv6 in the OIM firewall, the same way you allow them over IPv4.
- Make sure the OIM host name resolves on every build host and node. The OIM resolves it through the Omnia-managed `/etc/hosts` entry. Nodes resolve it through the cluster DNS of the OIM.
- **aarch64 builds:** make sure the aarch64 build host resolves the OIM host name, through DNS or through an `/etc/hosts` entry. When the run writes the entry, it carries every declared OIM address: the IPv4 address and, in a dual-stack deployment, the IPv6 address. After the entry, the run checks that the OIM answers by that name and fails early with an error when it does not. If the host cannot resolve the name, the precheck stops before any build and names the host, the OIM host name, and this prerequisite.

    ```bash title="Run on: aarch64 build host"
    getent ahosts <OIM-host-name>
    ```

    If the command returns nothing, add the name to the DNS that the host uses, or add a line for each OIM address to `/etc/hosts` on the host.

- Make sure the package groups that build the images include the post-boot IPv6 components. See [IPv6 components in images](#ipv6-components-in-images).

## Set the build host and registry addresses

### `aarch64_inventory_host`

`aarch64_inventory_host` is the address of the aarch64 build host. It replaces `aarch64_inventory_host_ip`, which is accepted for one release as a deprecated name.

The value can be a DNS host name, an IPv4 address, or an IPv6 address (global unicast or unique-local). An empty value disables aarch64 builds. A link-local address fails validation, and the message names the field and the accepted forms. The reachability check uses the address family of the value, and Omnia brackets an IPv6 address wherever a tool requires it.

```yaml title="File: /opt/omnia/image_build_manager/input/project_default/image_build_config.yml"
aarch64_inventory_host: "arm01.site.example"
aarch64_ssh_user: "root"
```

If you set only `aarch64_inventory_host_ip`, validation passes with a warning that names `aarch64_inventory_host`. If you set both names to different values, validation fails and names both fields.

### `external_oci_registry.registry_host`

`registry_host` accepts a DNS host name, an IPv4 address, or an IPv6 address. Enter an IPv6 address without brackets. Image Build Manager adds the brackets in registry URLs and image references, for example `[fd00::90]:443/<namespace>/<image>`. A value that you enter in brackets fails validation. The IPv6 address must be global unicast or unique-local; link-local, loopback, multicast, unspecified, IPv4-mapped, site-local, and reserved ranges are rejected.

```yaml title="File: /opt/omnia/image_build_manager/input/project_default/image_build_config.yml"
external_oci_registry:
  registry_type: "harbor"
  registry_protocol: "https"
  registry_host: "fd00::90"
  registry_port: 443
```

With `tls_verify: true`, the registry certificate must name the form that you configure: a DNS name for a host name, or an IP entry for an IPv4 or IPv6 address. A certificate that does not name it fails verification, and the message names the host. If you cannot add an IP entry to the certificate, use the host name.

## IPv6 components in images

Every image must contain what a node needs to configure a static IPv6 address on the admin interface after boot: NetworkManager, the `nmcli` tool, and the cloud-init NetworkManager integration. DHCPv6 is not used, so no DHCPv6 client is required.

Image Build Manager checks the package-group entries that provide these components for the target OS, rather than fixed package names, so the check holds across RHEL 10 minor releases. If a component is missing, the build fails validation and the message names the missing component and the functional group. Add the package group that provides the component to the catalog or to `package_groups.yml`, and rerun the build.

## Enable dual-stack for image builds

1. Enable dual-stack on the OIM. See [Enable or disable dual-stack](../main/configure_environment.md#enable-or-disable-dual-stack-optional).
2. For aarch64 builds, make sure the aarch64 build host resolves the OIM host name.
3. Redeploy the services and run the build:

    ```bash title="Run on: OIM host"
    cd <OMNIA_SOURCE_PATH>/src/main
    ./omnia.sh --run image_build_manager --tags prepare
    ./omnia.sh --run image_build_manager --tags build
    ```

    The preparation checks the IPv4 address and the IPv6 address of MinIO and the registry separately. It stops, naming the IPv6 address and the port, if either family fails, even when the other family works. The run output lists the address families that MinIO and the registry serve and the endpoint that it writes to `build_status.yml`.

## Verification

1. Check that MinIO answers over each address family:

    ```bash title="Run on: OIM host"
    curl -s -o /dev/null -w '%{http_code}\n' -4 "http://$SYSTEM_OIM_HOSTNAME:9000/minio/health/live"
    curl -s -o /dev/null -w '%{http_code}\n' -6 "http://$SYSTEM_OIM_HOSTNAME:9000/minio/health/live"
    curl -s -o /dev/null -w '%{http_code}\n' -g "http://[$SYSTEM_ADMIN_NIC_IPV6]:9000/minio/health/live"
    ```

    Each command prints `200`.

2. Check that the registry answers over each address family:

    ```bash title="Run on: OIM host"
    curl -s -o /dev/null -w '%{http_code}\n' -4 "http://$SYSTEM_OIM_HOSTNAME:5000/v2/"
    curl -s -o /dev/null -w '%{http_code}\n' -6 "http://$SYSTEM_OIM_HOSTNAME:5000/v2/"
    ```

3. List the registry repositories by host name:

    ```bash title="Run on: OIM host"
    /usr/local/bin/regctl repo ls "$SYSTEM_OIM_HOSTNAME:5000"
    ```

4. Check `build_status.yml`:

    ```bash title="Run on: OIM host"
    grep -A3 '^s3_configurations:' "$OMNIA_DATA_PATH/image_build_manager/output/<project>/build_status.yml"
    ```

    For local MinIO, `endpoint_url` is `http://<OIM host name>:9000` and `boot_endpoint_url` is empty, in both IPv4-only and dual-stack deployments.

## Upgrade from an earlier release

The first run after the upgrade replaces the IPv4 `endpoint_url` in `build_status.yml` with the OIM host name and adds an empty `boot_endpoint_url`. IPv4-only deployments need no other change. Images that were built with a previous Pulp certificate, and any aarch64 build host that holds the old certificate, must be rebuilt or refreshed after the Pulp certificate is replaced.

## Disable dual-stack for image builds

1. Remove `SYSTEM_ADMIN_NIC_IPV6` from `/etc/omnia/omnia.env` and rerun setup. See [Enable or disable dual-stack](../main/configure_environment.md#enable-or-disable-dual-stack-optional).
2. Rerun `prepare` and `build`.

Removing the IPv6 value does not by itself remove IPv6 reachability. MinIO (`9000`, `9001`) and the registry (`5000`) stay reachable over IPv6 while the IPv6 subnet of the default Podman network exists. Remove that subnet manually, as setup advises, and rerun `prepare` so that the containers are recreated. After that, MinIO and the registry no longer accept IPv6 connections.

The Image Build Manager cleanup removes the MinIO and registry containers and their published ports for both address families.

## Troubleshooting

See [Image Build Manager Issues](../../Troubleshooting/image_build_manager/image_build_manager.md).
