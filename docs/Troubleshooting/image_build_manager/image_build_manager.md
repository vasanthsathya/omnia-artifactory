# Image Build Manager Issues

Use this page to diagnose Image Build Manager input validation, repository,
image-build, S3, and aarch64 host failures.

## Input and playbook reference

Image Build Manager uses the following files. Replace `<project>` with
`OMNIA_PROJECT_NAME`; the default project is `project_default`.

| File | Location and purpose |
|---|---|
| `image_build_config.yml` | `$OMNIA_DATA_PATH/image_build_manager/input/<project>/image_build_config.yml`; required domain configuration. |
| `package_groups.yml` | `$OMNIA_DATA_PATH/image_build_manager/input/<project>/package_groups.yml`; provides packages and functional groups when `functional_groups_source: "config"`. |
| Catalog JSON | Exact file selected by `CATALOG_FILE_PATH`; provides packages and functional layers when `functional_groups_source: "catalog"`. |
| `image_build_credentials.yml` | `$OMNIA_DATA_PATH/image_build_manager/input/<project>/image_build_credentials.yml`; generated and encrypted during credential collection. Its Vault key is `.image_build_credentials_key` in the same directory. |
| `repo_status.yml` | Upstream Repository Manager output at the path configured by `repo_manager_output_path` in `image_build_config.yml`. |
| `build_status.yml` | `$OMNIA_DATA_PATH/image_build_manager/output/<project>/build_status.yml`; generated after a successful build. |

The customer-facing playbook entry point is:

```text
<OMNIA_SOURCE_PATH>/src/image_build_manager/playbooks/image_build_manager.yml
```

Choose one execution method:

=== "Using omnia.sh (recommended)"

    ```bash title="Run on: OIM host"
    cd <OMNIA_SOURCE_PATH>/src/main
    ./omnia.sh --run image_build_manager --tags <tag>
    ```

=== "Using ansible-playbook"

    ```bash title="Run on: OIM host"
    source /opt/omnia/activate-omnia.sh
    cd <OMNIA_SOURCE_PATH>/src/image_build_manager/playbooks
    ansible-playbook image_build_manager.yml --tags <tag>
    ```

Supported troubleshooting tags include `precheck`, `validate`, `prepare`, and
`build`. Run one tag at a time. The top-level `image_build_manager.yml`
playbook imports the phase playbooks below `playbooks/build/`,
`playbooks/prepare/`, and the other phase directories.

## An input file is missing or rejected

???+ note "Symptom"

    Validation reports that `image_build_config.yml`, `package_groups.yml`, a
    catalog JSON file, or `repo_status.yml` cannot be found or is invalid.

??? note "Cause"

    - The Image Build Manager inputs were not staged for the current project.
    - `functional_groups_source` does not match the selected package source.
    - `CATALOG_FILE_PATH` is unset or does not identify an existing JSON file.
    - `repo_manager_output_path` does not identify the successful Repository Manager
      output for the current project.

??? note "Resolution"

    1. Confirm the active project and Image Build Manager data path:

        ```bash title="Run on: OIM host"
        printf 'Project: %s\n' "${OMNIA_PROJECT_NAME:-project_default}"
        printf 'Image Build Manager path: %s\n' \
          "${OMNIA_DATA_PATH}/image_build_manager"
        ```

    2. If initialization did not stage the inputs, run it from Main:

        ```bash title="Run on: OIM host"
        cd <OMNIA_SOURCE_PATH>/src/main
        ./omnia.sh --init image_build_manager
        ```

    3. In the staged `image_build_config.yml`, set
       `functional_groups_source` to `catalog` or `config`:

        - For `catalog`, follow
          [Select or update the catalog](../../HowTo/main/update_catalog.md)
          and verify `CATALOG_FILE_PATH`.
        - For `config`, verify `package_groups.yml` in the same runtime project
          input directory.

    4. Confirm that `repo_manager_output_path` identifies the Repository Manager
       `repo_status.yml` for the current project.

    5. Validate the corrected inputs:

        === "Using omnia.sh (recommended)"

            ```bash title="Run on: OIM host"
            cd <OMNIA_SOURCE_PATH>/src/main
            ./omnia.sh --run image_build_manager --tags validate
            ```

        === "Using ansible-playbook"

            ```bash title="Run on: OIM host"
            source /opt/omnia/activate-omnia.sh
            cd <OMNIA_SOURCE_PATH>/src/image_build_manager/playbooks
            ansible-playbook image_build_manager.yml --tags validate
            ```

## No functional groups are selected

???+ note "Symptom"

    The build reports that no functional groups were found for `x86_64` or
    `aarch64`, or the expected functional-group image is absent from
    `build_status.yml`.

??? note "Cause"

    - In catalog mode, the selected catalog has no functional layer ending in
      the target `_x86_64` or `_aarch64` suffix.
    - In config mode, `package_groups.yml` has no matching key under
      `functional_groups`.
    - All matching catalog layers begin with `baseos`, so the catalog parser
      classifies them as base-image layers instead of functional-group images.

??? note "Resolution"

    1. Check `functional_groups_source` in the staged
       `image_build_config.yml`.
    2. For catalog mode, verify the `catalog.functionallayer[].name` values in
       the file selected by `CATALOG_FILE_PATH`.
    3. For config mode, verify the keys under `functional_groups` in the staged
       `package_groups.yml`.
    4. Run validation, and then rerun the build:

        === "Using omnia.sh (recommended)"

            ```bash title="Run on: OIM host"
            cd <OMNIA_SOURCE_PATH>/src/main
            ./omnia.sh --run image_build_manager --tags validate
            ./omnia.sh --run image_build_manager --tags build
            ```

        === "Using ansible-playbook"

            ```bash title="Run on: OIM host"
            source /opt/omnia/activate-omnia.sh
            cd <OMNIA_SOURCE_PATH>/src/image_build_manager/playbooks
            ansible-playbook image_build_manager.yml --tags validate
            ansible-playbook image_build_manager.yml --tags build
            ```

## Different RHEL Versions Contain the Same Base Packages

???+ note "Symptom"

    A multi-version catalog build creates separate version-tagged base images,
    but their base-package lists are identical.

??? note "Cause"

    The catalog has no functional layers whose names begin with `baseos`. In
    this case, Image Build Manager combines the packages from all groups whose
    `type` is `baseos` and assigns that union to every discovered RHEL
    version. A layer named `os_rhel_<version>_<architecture>` is classified as
    a compute layer, not a standalone base layer.

??? note "Resolution"

    1. Determine whether the combined package list is acceptable for every
       target RHEL version.
    2. If separate package lists are required, provide a `baseos`-prefixed
       functional layer for each version and ensure that it references the
       applicable `baseos` group.
    3. Validate the catalog and rerun the image build.

## Driver Packages Are Absent From the Built Image

???+ note "Symptom"

    GPU, InfiniBand, or storage driver packages referenced by the catalog are
    not present in the built OS image.

??? note "Cause"

    Image Build Manager excludes catalog keys containing `driver_group` from
    OS-image packages. Omnia installs these hardware-specific drivers after the
    node boots during provisioning.

??? note "Resolution"

    1. Review the Image Build Manager log for the `Skipping driver groups`
       message and confirm that it lists the expected groups.
    2. Continue with node provisioning.
    3. After the node boots, verify that provisioning installed the required
       drivers. Investigate provisioning if they remain unavailable.

## Repository input or package resolution fails

???+ note "Symptom"

    - `repo_status.yml` is missing or rejected.
    - A repository URL is unreachable.
    - A build reports `No match for argument: <package-name>`.
    - The Repository Manager certificate referenced by `repo_status.yml` does not
      exist.

??? note "Cause"

    Repository Manager did not publish a successful contract for the selected
    catalog, or the selected package is not available through one of the
    repository URLs in that contract.

??? note "Resolution"

    1. Open the `repo_status.yml` identified by `repo_manager_output_path` and
       confirm that `overall_status` is `success`.
    2. Confirm that `repositories` contains a non-empty URL for at least one
       supported architecture and that each required URL is reachable from
       the build host.
    3. If `repo_manager.certificates.server_crt` is set, confirm that the
       referenced certificate exists.
    4. Correct or synchronize the package through
       [Repository Manager](../../HowTo/repo_manager/configure_repos.md), and then
       regenerate `repo_status.yml`.
    5. Rerun the Image Build Manager build phase:

        === "Using omnia.sh (recommended)"

            ```bash title="Run on: OIM host"
            cd <OMNIA_SOURCE_PATH>/src/main
            ./omnia.sh --run image_build_manager --tags build
            ```

        === "Using ansible-playbook"

            ```bash title="Run on: OIM host"
            source /opt/omnia/activate-omnia.sh
            cd <OMNIA_SOURCE_PATH>/src/image_build_manager/playbooks
            ansible-playbook image_build_manager.yml --tags build
            ```

## S3 upload fails

???+ note "Symptom"

    The `build` phase fails while uploading an image, or expected artifacts do
    not appear in the `boot-images` bucket.

??? note "Cause"

    - The configured S3 endpoint is unavailable.
    - The generated `image_build_credentials.yml` does not contain valid S3
      credentials.
    - The storage backend does not have sufficient capacity.

??? note "Resolution"

    1. List the configured S3 buckets and image objects:

        ```bash title="Run on: OIM host"
        s3cmd ls
        s3cmd ls -r s3://boot-images
        ```

    2. When `s3_configurations.provider` is `minio`, verify the local service:

        ```bash title="Run on: OIM host"
        systemctl status minio.service
        ```

       MinIO is not deployed when the provider is `powerscale`; verify the
       configured external `endpoint_url` instead.

    3. Correct the endpoint, credentials, service, or storage issue. Run the
       `prepare` tag when the local service or credentials must be refreshed:

        === "Using omnia.sh (recommended)"

            ```bash title="Run on: OIM host"
            cd <OMNIA_SOURCE_PATH>/src/main
            ./omnia.sh --run image_build_manager --tags prepare
            ```

        === "Using ansible-playbook"

            ```bash title="Run on: OIM host"
            source /opt/omnia/activate-omnia.sh
            cd <OMNIA_SOURCE_PATH>/src/image_build_manager/playbooks
            ansible-playbook image_build_manager.yml --tags prepare
            ```

    4. Rerun the build:

        === "Using omnia.sh (recommended)"

            ```bash title="Run on: OIM host"
            cd <OMNIA_SOURCE_PATH>/src/main
            ./omnia.sh --run image_build_manager --tags build
            ```

        === "Using ansible-playbook"

            ```bash title="Run on: OIM host"
            source /opt/omnia/activate-omnia.sh
            cd <OMNIA_SOURCE_PATH>/src/image_build_manager/playbooks
            ansible-playbook image_build_manager.yml --tags build
            ```

## Kernel or image artifact is not found

???+ note "Symptom"

    Orchestrator cannot find the kernel, initramfs, or root filesystem recorded
    for a functional group.

??? note "Cause"

    - The Image Build Manager build did not complete successfully.
    - The S3 objects were removed or are not reachable.
    - The expected package or functional group was not resolved from the
      selected catalog or `package_groups.yml`.

??? note "Resolution"

    1. Inspect the current `build_status.yml`. Each `kernel`, `initrd`, and
       `image` value is the exact endpoint-relative S3 object path produced by
       the selected image builder.
    2. Join the configured `s3_configurations.endpoint_url` and the recorded
       artifact path once, without adding another bucket name or `s3://`
       prefix.
    3. Confirm that the recorded objects exist in `boot-images`:

        ```bash title="Run on: OIM host"
        s3cmd ls -r s3://boot-images
        ```

    4. Correct the package, repository, or functional-group selection, and
       rerun the build through the top-level playbook:

        === "Using omnia.sh (recommended)"

            ```bash title="Run on: OIM host"
            cd <OMNIA_SOURCE_PATH>/src/main
            ./omnia.sh --run image_build_manager --tags build
            ```

        === "Using ansible-playbook"

            ```bash title="Run on: OIM host"
            source /opt/omnia/activate-omnia.sh
            cd <OMNIA_SOURCE_PATH>/src/image_build_manager/playbooks
            ansible-playbook image_build_manager.yml --tags build
            ```

## aarch64 image build is skipped or fails

???+ note "Symptom"

    - The playbook reports that `aarch64_inventory_host` is not set and
      skips the aarch64 build.
    - The configured aarch64 host is unreachable.
    - Passwordless SSH setup or the builder-image or `regctl` transfer fails.

??? note "Cause"

    The ARM build-host settings or credentials are missing, the host is not
    reachable, or neither the OIM nor the ARM host can obtain a required
    artifact.

??? note "Resolution"

    1. In the staged `image_build_config.yml`, set
       `aarch64_inventory_host` and `aarch64_ssh_user`. An empty value disables
       aarch64 builds.
    2. Confirm that the host responds to ping, accepts SSH connections on port
       22, and reports `aarch64` from `uname -m`.
    3. Run `prepare` to collect `aarch64_ssh_password` in the generated
       `image_build_credentials.yml`:

        === "Using omnia.sh (recommended)"

            ```bash title="Run on: OIM host"
            cd <OMNIA_SOURCE_PATH>/src/main
            ./omnia.sh --run image_build_manager --tags prepare
            ```

        === "Using ansible-playbook"

            ```bash title="Run on: OIM host"
            source /opt/omnia/activate-omnia.sh
            cd <OMNIA_SOURCE_PATH>/src/image_build_manager/playbooks
            ansible-playbook image_build_manager.yml --tags prepare
            ```

    4. Confirm that the OIM Repository Manager is reachable from the ARM host or that
       the fallback upstream sources are reachable.
    5. Rerun the build. The build phase uses the collected password to
       configure SSH connectivity:

        === "Using omnia.sh (recommended)"

            ```bash title="Run on: OIM host"
            cd <OMNIA_SOURCE_PATH>/src/main
            ./omnia.sh --run image_build_manager --tags build
            ```

        === "Using ansible-playbook"

            ```bash title="Run on: OIM host"
            source /opt/omnia/activate-omnia.sh
            cd <OMNIA_SOURCE_PATH>/src/image_build_manager/playbooks
            ansible-playbook image_build_manager.yml --tags build
            ```

    The playbook creates the `admin_aarch64` inventory group dynamically from
    `aarch64_inventory_host`. Do not create or pass a separate inventory
    file for the ARM host.

    In a deployment where the build hosts use the OIM host name, confirm that the
    aarch64 host resolves it. See
    [The aarch64 Build Host Cannot Resolve the OIM Host Name](#the-aarch64-build-host-cannot-resolve-the-oim-host-name).

## Local registry reports a TLS error

???+ note "Symptom"

    `regctl` reports `http: server gave HTTP response to HTTPS client`.

??? note "Cause"

    The local OCI registry listens on HTTP port 5000, but the client attempted
    to use HTTPS, or the TLS-disabled entry names a different host form than the
    one the client uses.

??? note "Resolution"

    Configure `regctl` to use HTTP for the local registry. Use the OIM host name,
    the same form that the pull or push uses:

    ```bash title="Run on: OIM host"
    /usr/local/bin/regctl registry set --tls disabled \
      <SYSTEM_OIM_HOSTNAME>:5000
    ```

## A catalog dictionary entry is not reused

???+ note "Symptom"

    A catalog-mode build rebuilds a functional group even though
    `image_group_dictionary.json` contains a matching package hash.

??? note "Cause"

    - `build_image.force_rebuild` is `true`.
    - The repository configuration or image-build engine changed.
    - The dictionary entry does not match the functional group or architecture.
    - One or more recorded kernel, initramfs, or root filesystem objects are
      missing from S3.
    - The primary dictionary was invalid and no valid backup could be loaded.

??? note "Resolution"

    1. Confirm that `force_rebuild` is `false`.
    2. Inspect
       `$OMNIA_DATA_PATH/image_build_manager/output/<project>/image_group_dictionary.json`
       and its `.json.bak` recovery copy.
    3. Verify all three S3 object paths recorded by the candidate entry.
    4. Allow the workflow to rebuild the group when an artifact or matching
       entry is unavailable. A successful catalog build records a new entry.

## Catalog-specific build status is missing

???+ note "Symptom"

    The latest project `build_status.yml` exists, but no status appears below
    `<identifier>-v<version>`.

??? note "Cause"

    The build used configuration mode, or the catalog identifier or version
    was unavailable when status output was written.

??? note "Resolution"

    1. Confirm that `functional_groups_source` is `catalog`.
    2. Validate that the catalog contains nonempty `identifier` and `version`
       fields.
    3. Rerun the successful catalog build and inspect:

        ```text
        $OMNIA_DATA_PATH/image_build_manager/output/<project>/<identifier>-v<version>/build_status.yml
        ```

## The external OCI registry precheck fails

???+ note "Symptom"

    The run stops before any build work. The message contains `(phase: precheck)` and ends with `No image build was started.`

??? note "Cause"

    - `External OCI registry credentials are missing`: The registry user name or password is not stored. The message lists the missing values.
    - `cannot reach <URL> within 30 seconds`: The registry host name, port, or protocol is wrong, or the network blocks the connection.
    - `TLS verification failed for <URL>`: The OIM does not trust the registry certificate.
    - `External OCI registry authentication failed`: The registry rejected the credentials with HTTP 401 or 403.
    - `External OCI registry returned unexpected HTTP status`: The `/v2/` endpoint of the registry returned a status other than 200, 401, or 403.
    - `Harbor project '<project>' is inaccessible or does not exist`: The project name is wrong, the project does not exist, or the account cannot access it. The message includes the HTTP status.

??? note "Resolution"

    1. For missing credentials, store them with the `credentials` tag:

        ```bash title="Run on: OIM host"
        cd <OMNIA_SOURCE_PATH>/src/main
        ./omnia.sh --run image_build_manager --tags credentials
        ```

    2. For a connection error, confirm `registry_host`, `registry_port`, and `registry_protocol` in `image_build_config.yml`. Confirm that the OIM reaches the registry.

    3. For a TLS error, trust the registry CA on the OIM or set `external_oci_registry.ca_cert_path` to a PEM bundle. For a self-signed lab registry, set `external_oci_registry.tls_verify` to `false`.

    4. For an authentication error, check `oci_registry_username` and `oci_registry_password`. To replace the stored values, clear them and run the `credentials` tag again.

    5. For a Harbor project error, create the project or correct `external_oci_registry.namespace_name`.

    6. Run the build again.

## An image is not pushed to the external OCI registry

???+ note "Symptom"

    The build completes and `overall_status` is `success`. The `oci` section of a functional group in `build_status.yml` reports `registry_mode: local` and `push_status: failed`, with an `error` value. The build log contains `WARNING: OCI image for <functional_group> was not pushed to the external registry.`

??? note "Cause"

    The push failed immediately or after the retries. The `error` value holds up to 300 characters, names the error class as `class: <name>`, and masks the registry credentials. The following table lists the error classes.

    | Error class | Cause | Resolution |
    |---|---|---|
    | `dns` | The OIM cannot resolve the registry host name. | Check `registry_host` and the DNS configuration of the OIM. |
    | `connect` | The connection was refused or reset, or no route exists. | Check that the registry is reachable from the OIM on `registry_port`. |
    | `tls` | The registry certificate failed verification. | Trust the registry CA on the OIM, or set `tls_verify` to `false` in a lab. |
    | `auth` | The registry returned HTTP 401. | Check `oci_registry_username` and `oci_registry_password`. |
    | `forbidden` | The registry returned HTTP 403. | Grant the robot account push permission on the Harbor project. |
    | `not_found` | The registry returned HTTP 404. | Create the Harbor project or correct `namespace_name`. |
    | `quota` | The Harbor project has no storage left. | Free space or raise the storage quota of the Harbor project. |
    | `immutable_tag` | Harbor rejected a tag rewrite. | Disable tag immutability for the project, or build a new tag. |
    | `timeout` | An operation exceeded `timeout_seconds` after the retries. | Raise `timeout_seconds` or check the registry load. |
    | `unavailable` | The registry kept returning HTTP 429 or 5xx. | Retry later or raise `retry_count`. |
    | `tag_exists` | `tag_policy` is `fail_if_exists` and the tag holds a different digest. | Remove the tag in Harbor, or set `tag_policy` to `overwrite`. |
    | `digest_mismatch` | The remote digest differs from the local digest. | Run the build again. |
    | `unknown` | No other class matched. | Check the registry logs. |

??? note "Resolution"

    1. Read the `error` value in the `oci` section of `build_status.yml`, and find the error class in the table.

    2. Apply the resolution for the class.

    3. Run the build again. For the procedure, see [Recover from a failed push](../../HowTo/image_build_manager/build_images.md#recover-from-a-failed-push).

    The S3 artifacts and the local images remain unchanged after a failed push.

## The local registry volume is low on space

???+ note "Symptom"

    The build log contains `WARNING: the local registry volume <path> has <free> GiB free, below the local_registry_min_free_gib minimum of <minimum> GiB. The build continues.`

??? note "Cause"

    - The free space of the volume that holds the local registry data is below `local_registry_min_free_gib`. The default is 20 GiB.
    - The message `the free space of the local registry volume <path> could not be read` means that Image Build Manager could not read the free space. The build continues.

??? note "Resolution"

    1. Free space on the volume. To remove built images, use the `cleanup_images` tag. For the procedure, see [Clean up built images](../../Operations/cleanup_built_images.md).

    2. Alternatively, lower `local_registry_min_free_gib` in `image_build_config.yml`.

## Local images are retained although cleanup is enabled

???+ note "Symptom"

    `delete_local_registry_images_after_build` is `true`, and the build log contains a warning about retained local images. The `oci` section of `build_status.yml` reports `retained: true`.

??? note "Cause"

    - `the local registry does not run with REGISTRY_STORAGE_DELETE_ENABLED=true`: The local registry runs without deletion enabled. The run deletes nothing.
    - `the push of <functional_group> to the external registry did not complete`: The push to Harbor failed, so the run keeps the local images.
    - `OCI packaging of <functional_group> did not complete`: The image was not packaged, so the run keeps the local images.
    - `another Image Build Manager run is active`: The run does not delete the shared base image and skips garbage collection. They run after a later build.
    - `registry garbage collection failed`: The run deleted the images. The next successful run reclaims the blob space.
    - `Local OCI cleanup of <functional_group> reported`: A delete operation failed, and the images stay in the local registry.

??? note "Resolution"

    1. Read the warning in the build log, and find it in the list of causes.

    2. For a registry without deletion enabled, rerun the Image Build Manager playbook. The `registry.service` that Image Build Manager deploys sets `REGISTRY_STORAGE_DELETE_ENABLED=true`.

    3. For an incomplete push or packaging, fix the cause as described in [An image is not pushed to the external OCI registry](#an-image-is-not-pushed-to-the-external-oci-registry). Then run the build again.

    4. For an active run, wait until the other run finishes, and then run a build again. A run counts as active until its owner file is older than `build_image.build_timeout` plus 600 seconds (7,800 seconds by default).

    5. For a failed delete, remove the images with the `cleanup_images` tag. For the procedure, see [Clean up built images](../../Operations/cleanup_built_images.md).

## The aarch64 Build Host Cannot Resolve the OIM Host Name

???+ note "Symptom"

    The aarch64 precheck stops before any build. The message names the aarch64
    host, the OIM host name, and the name resolution prerequisite.

??? note "Cause"

    Build hosts address the registry and MinIO by the OIM host name. The aarch64
    build host cannot resolve the name through DNS or through an `/etc/hosts`
    entry, or the OIM does not answer by that name after the run writes the
    entry.

??? note "Resolution"

    1. Check the resolution on the aarch64 host:

        ```bash title="Run on: aarch64 build host"
        getent ahosts <OIM-host-name>
        ```

    2. Make the name resolve to the OIM addresses. Add it to the DNS that the
       host uses, or add a line for each OIM address (the IPv4 address and, in a
       dual-stack deployment, the IPv6 address) to `/etc/hosts` on the host.
    3. Confirm that the OIM answers on ports `5000` and `9000` over the
       address family that the host uses.
    4. Rerun the build.

## MinIO or the Registry Is Not Reachable Over IPv6

???+ note "Symptom"

    `prepare` or `build` fails with an error that names the IPv6 address and the
    port (`9000` for MinIO, `5000` for the registry), although the IPv4 check
    passes. Or the run stops and states that setup must be rerun to enable the
    dual-stack container network.

??? note "Cause"

    - The default Podman network has no IPv6 subnet.
    - The container was started before the subnet existed.
    - IPv6 forwarding to the container is broken or the port is blocked over IPv6.

??? note "Resolution"

    1. Check the default Podman network:

        ```bash title="Run on: OIM host"
        podman network inspect podman | grep -E '"subnet"|ipv6_enabled'
        ```

    2. If the IPv6 subnet is missing, rerun setup. See
       [Enable or disable dual-stack](../../HowTo/main/configure_environment.md#enable-or-disable-dual-stack-optional).
    3. Allow ports `9000`, `9001`, and `5000` over IPv6 in `firewalld`.
    4. Rerun `prepare`.

## The S3 Endpoint Is Rejected Because an IPv6 Address Has No Brackets

???+ note "Symptom"

    Validation fails with a message that IPv6 literals must be bracketed.

??? note "Cause"

    `s3_configurations.endpoint_url` contains an IPv6 address without brackets,
    for example `https://fd00::200:9021`.

??? note "Resolution"

    Enclose the address in brackets: `https://[fd00::200]:9021`.

## The Boot Endpoint Is Rejected, Ignored, or Empty

???+ note "Symptom"

    - Validation fails with a message that the boot endpoint must be reachable
      over IPv4.
    - The run prints a warning that names an ignored `boot_endpoint_url`, pauses
      for 10 seconds, and continues.
    - Orchestrator stops before any node boots because the root file system
      endpoint in `build_status.yml` is not usable over IPv4.

??? note "Cause"

    - `s3_configurations.boot_endpoint_url` is an IPv6 address.
    - `boot_endpoint_url` is configured, but `endpoint_url` is local MinIO, a
      host name, or an IPv4 address. Image Build Manager ignores the value and
      writes it empty.
    - The external S3 `endpoint_url` is an IPv6 address and no IPv4
      `boot_endpoint_url` is configured, so the field in `build_status.yml` is
      empty.

??? note "Resolution"

    1. Set `boot_endpoint_url` in `image_build_config.yml` only when the external
       S3 `endpoint_url` is an IPv6 address. Use an IPv4 address or a host name
       that has an A record. Remove the value in every other case.
    2. Rerun the build so that `build_status.yml` records the value.

## The Build Fails Because an Image Lacks an IPv6 Component

???+ note "Symptom"

    The build fails validation. The message names the missing component and the
    functional group.

??? note "Cause"

    Each image must contain NetworkManager, `nmcli`, and the cloud-init
    NetworkManager integration, so that nodes can configure static IPv6 after
    boot. The package groups of the functional group do not provide one of them.

??? note "Resolution"

    1. Add the package group that provides the named component to the catalog or
       to `package_groups.yml` for that functional group. See
       [Package groups](../../Reference/Configuration/package_groups.md).
    2. Rerun the build.

## The aarch64 Build Host Address Is Rejected

???+ note "Symptom"

    Validation fails and names `aarch64_inventory_host` and the accepted forms.

??? note "Cause"

    The value is a link-local, loopback, or malformed address. The field accepts
    a DNS host name, an IPv4 address, or an IPv6 address that is global unicast
    or unique-local. If you set both `aarch64_inventory_host` and the deprecated
    `aarch64_inventory_host_ip` to different values, validation names both
    fields.

??? note "Resolution"

    Use one of the accepted forms in `aarch64_inventory_host`, and remove the
    deprecated `aarch64_inventory_host_ip`.

## An IPv6 External Registry Address Is Rejected

???+ note "Symptom"

    Validation fails for `external_oci_registry.registry_host`, and the message
    states that the host must be given without brackets or that the host must be
    a global unicast or unique-local IPv6 address.

??? note "Cause"

    The value is in brackets, for example `[fd00::90]`, or it is an IPv6 address
    from an unsupported range, such as link-local. Image Build Manager adds the
    brackets itself.

??? note "Resolution"

    Enter a global unicast or unique-local address without brackets:
    `fd00::90`. With `tls_verify: true`, the registry certificate must name the
    configured address or host name; otherwise use the host name.

## Logs and related information

| Information | Location |
|---|---|
| Main playbook log | `/var/log/omnia/image_build_manager/image_build_manager.log` |
| Runtime and per-image logs | `$OMNIA_DATA_PATH/image_build_manager/log/<project>/` |
| Input-validation log | `$OMNIA_DATA_PATH/image_build_manager/log/<project>/image_build_validation_<project>.log` |
| Image Build Manager procedure | [Build OS Images](../../HowTo/image_build_manager/build_images.md) |
| Catalog selection | [Select or update the catalog](../../HowTo/main/update_catalog.md) |
| Repository preparation | [Create Local Repositories](../../HowTo/repo_manager/configure_repos.md) |
