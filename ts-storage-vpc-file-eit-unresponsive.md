---

copyright: 
  years: 2024, 2026
lastupdated: "2026-12-17"


keywords: kubernetes, containers

subcollection: containers


---

{{site.data.keyword.attribute-definition-list}}

# Why do I see an `UnresponsiveMountHelperContainerUtility` error for {{site.data.keyword.filestorage_vpc_short}}?
{: #ts-storage-vpc-file-eit-unresponsive}

[Virtual Private Cloud]{: tag-vpc}


Your app that uses encryption in-transit (EIT) with a zonal `dp2` profile {{site.data.keyword.filestorage_vpc_short}} fails with an `UnresponsiveMountHelperContainerUtility` error.
{: tsSymptoms}


Troubleshoot unresponsive VPC file storage systems with EIT (Encrypted In Transit).
{: shortdesc}

You see an error message similar to the following example:

```sh
Code: UnresponsiveMountHelperContainerUtility,
Description: Failed to mount target because unable to make connection to mount helper container service.,
BackendError: Failed to send EIT based request. Failed with error:
  Post "http://unix/api/mount": dial unix /var/lib/ibmshare.sock: connect: no such file or directory,
Action: Check if EIT is enabled from storage operator.
  Run command 'kubectl edit configmap addon-vpc-file-csi-driver-configmap -n kube-system'
  and set 'ENABLE_EIT' flag to 'true'.
```
{: screen}

Either EIT is not enabled on your worker pools, or your app pod is scheduled on a worker pool node where EIT is not enabled. One of the following conditions is true:
{: tsCauses}

- `ENABLE_EIT` is `false` or `EIT_ENABLED_WORKER_POOLS` is empty in the configmap.
- The worker pool that the pod is running on is not listed in `EIT_ENABLED_WORKER_POOLS`.

## Resolving the issue
{: #vpc-file-eit-resolve}

Complete the following steps to identify and resolve the cause.
{: tsResolve}

### Check which nodes have EIT enabled
{: #ts-storage-vpc-file-eit-unresponsive-check-nodes}

Review the `file-csi-driver-status` configmap to see which nodes have EIT packages installed and confirm the configuration is correct.

1. Describe the status configmap to see which nodes have EIT enabled. Look for the `EIT_ENABLED_WORKER_NODES` key, which lists worker pool names and the IP addresses of nodes where EIT installation is complete.

    ```sh
    kubectl describe cm file-csi-driver-status -n kube-system
    ```
    {: pre}

    Example output:
    ```sh
    EIT_ENABLED_WORKER_NODES:
    ----
    default:
    - 10.240.0.89
    - 10.240.0.87
    - 10.240.0.88
    ```
    {: screen}

    An empty value means no nodes have had EIT installed yet.

1. Verify that `ENABLE_EIT` is set to `true` and that the target worker pool is listed in `EIT_ENABLED_WORKER_POOLS`.

    ```sh
    kubectl describe cm addon-vpc-file-csi-driver-configmap -n kube-system
    ```
    {: pre}

### Confirm that your app pod is running on an EIT-enabled node
{: #ts-storage-vpc-file-eit-unresponsive-confirm-node}

List your pods to find out which node they are scheduled on, then cross-check against the list from the previous section.

1. List your pods and note the node IP address that each pod is running on.

    ```sh
    kubectl get pods -A -o wide
    ```
    {: pre}

1. Cross-check the node IP against the `EIT_ENABLED_WORKER_NODES` list from Step 1. If the pod is on a node that is not in that list, do one of the following:
    - Move the pod to an EIT-enabled node by using node selectors or affinity rules.
    - Add the worker pool that contains that node to `EIT_ENABLED_WORKER_POOLS` in the configmap, and wait for the operator to reconcile.

## OS-specific considerations
{: #ts-storage-vpc-file-eit-unresponsive-os}

### Ubuntu and RHEL
{: #ts-storage-vpc-file-eit-unresponsive-ubuntu-rhel}

No reboot is required. The packages become active immediately after installation. If the node IP appears in `EIT_ENABLED_WORKER_NODES` and the pod is on that node, EIT should be functional. If the socket is still missing, check the storage operator pod logs for installation errors.

```sh
kubectl logs -n kube-system -l app=ibm-vpc-file-csi-operator --tail=100
```
{: pre}

## New nodes added to an EIT-enabled worker pool
{: #ts-storage-vpc-file-eit-unresponsive-new-nodes}

When a new node joins a worker pool that is already listed in `EIT_ENABLED_WORKER_POOLS`, the storage operator automatically installs EIT packages on the new node during its next reconciliation cycle. No configmap update is required.
