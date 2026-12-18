# Configure Custom Hostnames

Use human-readable hostnames, such as `gpu-worker-01` or `login-server`, together with the standard NID hostnames, such as `nid001` or `nid1000`, while Cluster DNS is enabled.

## Overview

When `dns_enabled: true` (the default) in `orchestrator_config.yml`, the `HOSTNAME` column of `pxe_mapping_file.csv` accepts two kinds of hostnames. You can use either kind, or mix both in the same cluster:

- **NID hostnames**: `nid` followed only by digits, such as `nid1`, `nid001`, or `nid1000`. The OpenCHAMI State Management Database (SMD) assigns the node a positive integer NID, and CoreSMD resolves the hostname dynamically.
- **Custom hostnames**: any valid RFC 1123 hostname that is not in the NID format, such as `gpu-worker-01`, `storage-node-a`, `login-server`, or `slurm-ctrl-01`.

No additional configuration flag is needed. Omnia detects the format of each hostname and configures DHCP, DNS, and cloud-init so that they agree on the name of every node.

!!! note

    Earlier guidance stated that custom hostnames require `dns_enabled: false`. That restriction no longer applies. Custom hostnames are fully supported with Cluster DNS enabled.

## How Omnia handles each hostname type

| Hostname type | DHCP | DNS | Cloud-init |
| --- | --- | --- | --- |
| NID hostname | The general NID pattern offers the name. | CoreSMD resolves the name dynamically from the SMD inventory. | The `HOSTNAME` value is applied to the node. |
| Custom hostname | A static CoreDHCP lease, matched by the node's MAC address, offers the name. | A dedicated CoreDNS server block resolves the name to the node's admin IP address. | The `HOSTNAME` value is applied to the node. |

The `HOSTNAME` column of the PXE mapping file is the single source of truth for all three services.

!!! note

    Reverse DNS lookups continue to return inventory-based names (xnames or NIDs), even for nodes that have a custom forward hostname.

## Prerequisites

- Orchestrator is configured with `dns_enabled: true`, which is the default. See [Configure Cluster DNS](configure_cluster_dns.md).
- You have a PXE mapping file with a unique `HOSTNAME` for every node. See [PXE mapping file](../../Reference/SampleFiles/pxe_mapping_file.md).

## Procedure

1. Edit the `HOSTNAME` column of `pxe_mapping_file.csv`. The following example mixes custom hostnames and NID hostnames:

    ```csv title="Example: custom and NID hostnames in the same cluster"
    FUNCTIONAL_GROUP_NAME,GROUP_NAME,SERVICE_TAG,PARENT_SERVICE_TAG,HOSTNAME,ADMIN_MAC,ADMIN_IP,BMC_MAC,BMC_IP,IB_NIC_NAME,IB_IPV4,IB_IPV6
    slurm_node_rhel_10_2_x86_64,grp1,ABCD12,,gpu-worker-01,02:00:00:00:01:01,172.16.107.43,02:00:00:00:02:01,172.17.107.43,,,
    slurm_node_rhel_10_2_x86_64,grp2,ABCD34,,nid1000,02:00:00:00:01:02,172.16.107.44,02:00:00:00:02:02,172.17.107.44,,,
    login_node_rhel_10_2_x86_64,grp3,ABCD56,,login-server,02:00:00:00:01:03,172.16.107.45,02:00:00:00:02:03,172.17.107.45,,,
    ```

2. Run Orchestrator validation and provisioning as described in [Provision Nodes](provision_nodes.md).

3. After the nodes boot, verify the configuration:

    ```bash title="Run on: OIM"
    dig @<SYSTEM_ADMIN_NIC_IPV4> gpu-worker-01.<SYSTEM_DOMAIN_NAME> A +short
    dig @<SYSTEM_ADMIN_NIC_IPV4> nid1000.<SYSTEM_DOMAIN_NAME> A +short
    ```

    ```bash title="Run on: the provisioned node"
    hostname
    hostname -f
    ```

## Validation

When `dns_enabled: true`, the PXE mapping validator checks every `HOSTNAME` value before provisioning starts.

### Reserved NID format

A hostname that matches the pattern `^nid\d+$` (`nid` followed exclusively by digits) is reserved for NID naming. Consider the following rules:

- A custom hostname cannot use the reserved NID format.
- The number in a NID hostname must be positive. Zero-number NIDs (`nid0`, `nid00`, `nid000`, `nid0000`) are rejected before provisioning starts (fail-closed).
- A hostname that has letters or hyphens after `nid`, such as `nidhogg`, `nidus-compute`, or `nidserver-01`, does not match `^nid\d+$`. Such a name is a valid custom hostname.

### Why zero-number NIDs are rejected

OpenCHAMI SMD requires a positive integer NID. Omnia derives the NID from the hostname by removing the `nid` prefix and any leading zeros, as in the following node registration template:

```text
nid: {{ node['HOSTNAME'] | regex_replace('^nid0*', '') | int }}
```

For `nid000`, this expression evaluates to `0`. A NID of `0` is not valid in SMD and corrupts the node inventory. Omnia therefore rejects zero-number NIDs before it registers any node.

!!! note "Backward compatibility"

    Existing deployments are not affected. Standard zero-padded NIDs (`nid001`, `nid042`) and multi-digit NIDs (`nid1000`, `nid6000`) remain valid.

### Hostname formats

| Hostname format | Example | Accepted? | Reason |
| --- | --- | :---: | --- |
| Standard 3-digit NID | `nid001`, `nid042` | ✓ | Reserved NID format with a positive number. |
| Unpadded NID | `nid1`, `nid10` | ✓ | Reserved NID format with a positive number. |
| 4+ digit NID | `nid1000`, `nid6000` | ✓ | Reserved NID format with a positive number. |
| Zero-number NID | `nid0`, `nid00`, `nid000` | ✗ | SMD requires a positive integer NID. |
| Custom hostname | `gpu-worker-01`, `login-server` | ✓ | Valid RFC 1123 hostname that is not in the NID format. |
| NID-prefixed custom | `nidhogg`, `nidus-compute` | ✓ | Letters or hyphens after `nid`, so the name does not match `^nid\d+$`. |
| Uppercase letters | `GPU-Worker-01`, `NID001` | ✗ | Only lowercase letters are accepted. |
| Symbols or underscore | `worker_01`, `gpu@node` | ✗ | Only letters, digits, and hyphens are accepted. |
| Leading or trailing hyphen | `-worker-01`, `worker-01-` | ✗ | The name must start and end with a letter or a digit. |
| Length > 63 characters | 64 or more characters | ✗ | A hostname is limited to 63 characters. |

For the complete list of hostname rules, see [Hostname Requirements](../../Reference/Appendices/hostname_requirements.md).

### Error message

If a hostname is not valid, validation fails and prints the following message:

```text
orchestrator_config: HOSTNAME '<value>' at mapping row <row> must match either nid format (nid followed by digits, e.g., nid1, nid001, nid1000) or be a valid hostname (lowercase letters, numbers, hyphens; must start/end with letter or number) when dns_enabled is true (the default).
```

Correct the `HOSTNAME` value at the mapping row that the message names, and run validation again.

## Related documentation

- [Configure Cluster DNS](configure_cluster_dns.md)
- [Cluster DNS](../../Overview/cluster_dns.md)
- [Hostname Requirements](../../Reference/Appendices/hostname_requirements.md)
- [PXE mapping file](../../Reference/SampleFiles/pxe_mapping_file.md)
- [orchestrator_config.yml](../../Reference/Configuration/orchestrator_config.md)
