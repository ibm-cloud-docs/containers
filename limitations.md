---

copyright:
  years: 2014, 2026
lastupdated: "2026-11-11"


keywords: kubernetes, infrastructure, rbac, policy, http2, quota, limitations, caveats, app protocol, application protocol

subcollection: containers


---

{{site.data.keyword.attribute-definition-list}}




# Service limitations and quotas
{: #limitations}

Review the service limitations and quotas that apply to clusters, and learn which limits can be adjusted when needed.
{: shortdesc}


If you anticipate reaching any of the following {{site.data.keyword.containerlong_notm}} limitations, [contact IBM Support](/docs/containers?topic=containers-get-help) and provide the cluster ID, the new quota limit, the region, and infrastructure provider in your support ticket.
{: tip}

## Service and quota limitations
{: #tech_limits}

{{site.data.keyword.containerlong_notm}} comes with the following service limitations and quotas that apply to all clusters, independent of what infrastructure provider you plan to use. Keep in mind that the [classic](#classic_limits) and [VPC](#ks_vpc_gen2_limits) cluster limitations also apply.
{: shortdesc}

To view quota limits on cluster-related resources in your {{site.data.keyword.cloud_notm}} account, use the `ibmcloud ks quota ls` command.
{: tip}

| Category | Description |
| -------- | ----------- |
| API rate limits | 200 requests per 10 seconds to the {{site.data.keyword.containerlong_notm}} API from each unique source IP address. |
| App deployment | The apps that you deploy to and services that you integrate with your cluster must be able to run on the operating system of the worker nodes. |
| Calico network plug-in | Changing the Calico plug-in, components, or default Calico settings is not supported. For example, don't deploy a new Calico plug-in version, or modify the daemon sets or deployments for the Calico components, default `IPPool` resources, or Calico nodes. Instead, you can follow the documentation to [create a Calico `NetworkPolicy` or `GlobalNetworkPolicy`](/docs/containers?topic=containers-network_policies), to [change the Calico MTU](/docs/containers?topic=containers-kernel#calico-mtu), or to [disable the port map plug-in for the Calico CNI](/docs/containers?topic=containers-kernel#calico-portmap). |
| Classic cluster creation restriction | Accounts that do not already have at least one Classic cluster in a region can no longer create new Classic clusters in that region. If you need new compute capacity, create a VPC cluster instead. |
| Cluster quota | You can't exceed 100 clusters per region and per [infrastructure provider](/docs/containers?topic=containers-overview#what-compute-infra-is-offered). However, as of 01 January 2024, quotas are increased incrementally before reaching 100. If you need more of the resource, [contact IBM Support](/docs/support?topic=support-using-avatar). In the support case, include the new quota limit for the region and infrastructure provider that you want.. To list quotas, run `ibmcloud quota ls`. |
| Cluster naming | To ensure that the Ingress subdomain and certificate are correctly registered, the first 24 characters of the clusters' names must be different. If you create and delete clusters with the same name or names that have the same first 24 characters 5 times or more within 7 days, such as for automation or testing purposes, you might reach the [Let's Encrypt Duplicate Certificate rate limit](/docs/containers?topic=containers-cs_rate_limit). |
| Context-based restrictions (CBR) | [Context-based restrictions](/docs/containers?topic=containers-cbr) rules that apply to {{site.data.keyword.containerlong_notm}} cluster APIs must not reference network zones that contain IPv6 addresses or other services (such as {{site.data.keyword.cos_full_notm}} or {{site.data.keyword.keymanagementserviceshort}}). `Report-only` enforcement mode is not supported for the cluster API type. Rules are limited to a maximum of 200 IPs or subnets for private rules and 500 IPs or subnets for public rules. Changes to CBR rules can take up to 10 minutes to take effect. |
| Kubernetes | Make sure to review the [Kubernetes project limitations](https://kubernetes.io/docs/setup/best-practices/cluster-large/){: external}. |
| KMS provider | Customizing the IP addresses that are allowed to connect to your {{site.data.keyword.keymanagementservicefull}} instance is not supported.|
| Kubernetes pod logs | To check the logs for individual app pods, you can use the command line to run `kubectl logs <pod name>`. Do not use the Kubernetes dashboard to stream logs for your pods, which might cause a disruption in your access to the Kubernetes dashboard. |
| Load balancers | Although the Kubernetes [SCTP protocol](https://kubernetes.io/docs/concepts/services-networking/service/#sctp){: external} is generally available in the Kubernetes community release, creating load balancers that use this protocol is not supported in {{site.data.keyword.containerlong_notm}} clusters. |
| Operating system | Worker nodes must run one of the supported operating systems. You can't create a cluster with worker nodes that run different types of operating systems. For more information, see the [Kubernetes version information](/docs/containers?topic=containers-cs_versions). For Ubuntu 24 worker nodes, `cgroup` v1 is not supported (`cgroup` v2 is enabled by default), and the `/tmp` directory is mounted with `nosuid`, `noexec`, and `nodev` options. |
| Pod instances | You can run 110 pods per worker node. If you have worker nodes with 11 CPU cores or more, you can support 10 pods per core, up to a limit of 250 pods per worker node. The number of pods includes `kube-system` and `ibm-system` pods that run on the worker node. For improved performance, consider limiting the number of pods that you run per compute core so that you don't overuse the worker node. For example, on a worker node with a `b3c.4x16` flavor, you might run 10 pods per core that use no more than 75% of the worker node total capacity. |
| Trusted profiles | After a [trusted profile](/docs/containers?topic=containers-trusted-profile) is configured for your cluster or resource group, reverting to using an API key is not supported. Trusted profile verification scope is currently limited to the `kube-system` namespace. |
| Worker node quota | A maximum 500 worker nodes for any accounts created before 01 January 2024. For accounts created on or after that date, the maximum quota is 200 after a period of lower quotas. Quotas apply per cluster [infrastructure provider](/docs/containers?topic=containers-overview#what-compute-infra-is-offered). If you need more of the resource, [contact IBM Support](/docs/support?topic=support-using-avatar). In the support case, include the new quota limit for the region and infrastructure provider that you want.. To list quotas run, `ibmcloud ks quota ls`. |
| Worker pool size | You must always have a minimum of 1 node in your cluster. Because of the worker node quota, you are limited in the number of worker pools per cluster and number of worker nodes per worker pool. For example, with the default worker node quota of 500 per region, you might have up to 500 worker pools of 1 worker node each in a region with only 1 cluster. Or, you might have 1 worker pool with up to 500 worker nodes in a region with only 1 cluster. |
| Red Hat Enterprise Linux CoreOS worker nodes | The maximum amount of zones added to a cluster is 12. For example, 3 RHCOS worker pools with 3 zones each will account for 9/12 of the quota for that cluster. |
| Number of worker nodes | Clusters can have a maximum of 500 worker nodes. |
| Resource groups | A cluster can be created in only one resource group that you can't change afterward. If you create a cluster in the wrong resource group, you must delete the cluster and re-create it in the correct resource group. Furthermore, if you need to use the `ibmcloud ks cluster service bind` command to [integrate with an {{site.data.keyword.cloud_notm}} service](/docs/containers?topic=containers-service-binding#bind-services), that service must be in the same resource group as the cluster. Services that don't use resource groups like {{site.data.keyword.registrylong_notm}} or that don't need service binding like {{site.data.keyword.logs_full_notm}} work even if the cluster is in a different resource group. |
{: caption="{{site.data.keyword.containerlong_notm}} limitations"}






## Classic cluster limitations
{: #classic_limits}

Classic infrastructure clusters in {{site.data.keyword.containerlong_notm}} are released with the following limitations.
{: shortdesc}

### Compute
{: #classic_compute_limit}

Keep in mind that the [service](#tech_limits) limitations also apply.

| Category | Description |
| -------- | ----------- |
| Cluster creation restriction | Accounts that do not already have at least one active Classic cluster in a region can no longer create new Classic clusters in that region. If you need new clusters, create a VPC cluster. |
| Reserved instances | [Reserved capacity and reserved instances](/docs/virtual-servers?topic=virtual-servers-provisioning-reserved-capacity-and-instances) are not supported. |
| Worker node flavors | Worker nodes are available in select flavors of compute resources. |
| Worker node host access | For security, you can't SSH into the worker node compute host. |
{: caption="Classic cluster compute limitations"}

### Networking
{: #classic_networking_limit}

Keep in mind that the [service](#tech_limits) limitations also apply.

| Category | Description |
| -------- | ----------- |
| Ingress ALBs |  \n - The Ingress application load balancer (ALB) can process 32,768 connections per second. If your Ingress traffic exceeds this number,  [scale up the number of ALB replicas](/docs/containers?topic=containers-comm-ingress-annotations) in your cluster to handle the increased workload. \n - ALBs that run the [{{site.data.keyword.containerlong_notm}} custom Ingress image](/docs/containers?topic=containers-managed-ingress-about) only: HTTP/2 is not supported. \n - ALBs that run the [{{site.data.keyword.containerlong_notm}} custom Ingress image](/docs/containers?topic=containers-managed-ingress-about) only: The names of the `ClusterIP` services that expose your apps must be unique across all namespaces in your cluster.  |
| Istio managed add-on | See [Istio add-on limitations](/docs/containers?topic=containers-istio-about#istio_limitations). |
| Network load balancers (NLB)| - You can't update an existing NLB from version 1.0 to 2.0. You must create a new NLB 2.0. \n - You can't create subdomains for private NLBs. \n - You can register up to 128 subdomains. This limit can be lifted on request by opening a [support case](/docs/containers?topic=containers-get-help).  |
| Subnets per VLAN | Each VLAN has a limit of 40 subnets. |
{: caption="Classic cluster networking limitations"}

### Storage
{: #classic_storage_limit}

Keep in mind that the [service](#tech_limits) limitations also apply.

| Category | Description |
| -------- | ----------- |
| Volume instances | You can have a total of 250 IBM Cloud infrastructure file and block storage volumes per account. If you mount more than this amount, you might see an `out of capacity` message when you provision persistent volumes. For more FAQ, see the [file](/docs/FileStorage?topic=FileStorage-file-storage-faqs#provision) and [block](/docs/BlockStorage?topic=BlockStorage-block-storage-faqs#authlimit) storage docs. If you want to mount more volumes, [contact IBM Support](/docs/containers?topic=containers-get-help). In your support ticket, include your account ID and the new file or block storage volume quota that you want.  |
| Portworx | Review the [Portworx limitations](/docs/containers?topic=containers-storage_portworx_plan#portworx_limitations). |
{: caption="Classic cluster storage limitations"}

## Classic user access
{: #classic_access_limit}

Keep in mind that the [service](#tech_limits) limitations also apply.

| Category | Description |
| -------- | ----------- |
| IP address access | Restricting access for specific users by enabling IP address access is not supported by {{site.data.keyword.containerlong_notm}}. If you want to restrict user access or restrict which services and VPCs a user can access, consider [context-based restriction](/docs/containers?topic=containers-cbr-tutorial).  |
{: caption="Classic cluster user access limitations"}



## VPC cluster limitations
{: #ks_vpc_gen2_limits}

VPC clusters in {{site.data.keyword.containerlong_notm}} are released with the following limitations. Additionally, all the underlying [VPC quotas, VPC limits](/docs/vpc?topic=vpc-quotas), [VPC service limitations](/docs/vpc?topic=vpc-limitations), and [regular service limitations](#tech_limits) apply.
{: shortdesc}

### Compute
{: #vpc_gen2_compute_limit}

Keep in mind that the [service](#tech_limits) limitations also apply.

| Category | Description |
| -------- | ----------- |
| Clusters per VPC | VPCs are limited to 25 clusters each. |
| Encryption | The secondary disks of your worker nodes are encrypted at rest by default by the [underlying VPC infrastructure provider](/docs/vpc?topic=vpc-block-storage-about#vpc-storage-encryption). However, you can't [bring your own encryption to the underlying virtual server instances](/docs/vpc?topic=vpc-file-storage-byok-encryption&interface=ui). |
| Location | VPC clusters are available only in [select multizone regions](/docs/containers?topic=containers-regions-and-zones#zones-vpc). |
| Virtual Private Cloud | See [Limitations](/docs/vpc?topic=vpc-limitations) and [Quotas](/docs/vpc?topic=vpc-quotas). |
| VPC resource quotas | VPC manages quotas for vCPU, memory, GPU, instance storage, and optimized instance storage resources on a per-account basis. When you provision virtual server instance (VSI) worker nodes on public infrastructure, these resources count against your VPC account quotas. If you reach a quota limit, worker node provisioning fails. To view your current quotas and usage, see [Viewing VPC resource metrics](/docs/vpc?topic=vpc-vpc-quota-metrics){: external}. To request a quota increase, open a support case with VPC. For more information, see [VPC quotas](/docs/vpc?topic=vpc-quotas){: external}. \n \n **Note**: This quota management currently applies only to VSI worker nodes on public infrastructure. {{site.data.keyword.containerlong_notm}} continues to manage quotas for dedicated host and bare metal worker nodes. |
| Worker node flavors | Only certain flavors are available for worker node virtual machines and bare metal workers. |
| Worker node host access | For security, you can't SSH into the worker node compute host. |
| Worker node updates | VPC worker update actions depend on the worker type. For VPC bare metal workers, you can use the `ibmcloud ks worker reload` command to apply a reload. For VPC virtual server instance workers, use the `ibmcloud ks worker replace` command. If you replace multiple worker nodes at the same time, they are deleted and replaced concurrently, not one by one. Make sure that you have enough capacity in your cluster to reschedule your workloads before you replace worker nodes. |
{: caption="VPC cluster compute limitations"}


### Networking
{: #vpc_gen2_networking_limit}

Keep in mind that the [service](#tech_limits) limitations also apply.

| Category | Description |
| -------- | ----------- |
| App URL length | DNS resolution is managed by the cluster's [virtual private endpoint (VPE)](/docs/containers?topic=containers-vpc-subnets#vpc_basics_vpe), which can resolve URLs up to 130 characters. If you expose apps in your cluster with URLs, such as the Ingress subdomain, ensure that the URLs are 130 characters or fewer. |
| Istio managed add-on | See [Istio add-on limitations](/docs/containers?topic=containers-istio-about#istio_limitations). |
| Network speeds | [VPC profile network speeds](/docs/vpc?topic=vpc-profiles) refer to the speeds of the worker node interfaces. The bandwidth available for VPC instances is shared between storage and network traffic. By default, the storage allocation is 25% of maximum bandwidth. Network speed, as shown in the tables below, is the network bandwidth available to a worker with a single network interface after deducting the default 25% storage bandwidth allocation. |
| NodePort | You can access an app through a NodePort only if you are connected to your private VPC network, such as through a VPN connection. To access an app from the internet, you must use a VPC load balancer or Ingress service instead. |
| Outbound traffic protection (Secure by Default) | New VPC clusters have outbound traffic protection enabled by default. Worker nodes have no direct outbound public internet access unless a Public Gateway or floating IP is attached to the VPC subnets, or outbound security group rules are configured to allow external access. |
| Pod IP address blocks (Calico) | When you use the Calico network plug-in, the pod subnet is divided into IP address management (IPAM) blocks that are assigned to worker nodes. The default pod subnet for VPC clusters provides 256 IPAM blocks, which limits the cluster to 256 worker nodes. A custom pod subnet provides a number of blocks that is based on its size. After you create a cluster, you can't change the pod subnet. If a worker node exhausts the IP addresses in its block and no unassigned IPAM blocks are available, the worker node can borrow IP addresses from the blocks of other worker nodes. This can happen when your cluster has more worker nodes than available IPAM blocks, but it can also happen with fewer worker nodes if block exhaustion leaves no unassigned blocks. Borrowed IP addresses cause BGP to advertise additional pod routes, which can put excessive load on the Calico mesh. Borrowed IP addresses that are still in use can also prevent the blocks of deleted worker nodes from being cleaned up. In clusters with many workloads or frequent worker node changes, these issues can cause pod connectivity problems. To avoid these issues, make sure that the pod subnet provides enough IPAM blocks for the worker nodes that you plan to have, including future growth. For more information, see the [pod subnet size requirements](/docs/containers?topic=containers-vpc-subnets#vpc_basics_subnets_pods) and [Why don't my containers start?](/docs/containers?topic=containers-ts-app-container-start).  |
| Pod network | VPC access control lists (ACLs) filter incoming and outgoing traffic for your cluster at the subnet level, and security groups filter incoming and outgoing traffic for your cluster at the worker nodes level. To control traffic within the cluster at the pod-to-pod level, you can't use VPC security groups or ACLs. Instead, use [Calico](/docs/containers?topic=containers-network_policies) and [Kubernetes network policies](/docs/containers?topic=containers-vpc-kube-policies), which can control the pod-level network traffic that uses IP in IP encapsulation. |
| Subnets |  \n - See [VPC networking limitations](/docs/containers?topic=containers-vpc-subnets#vpc_basics_limitations). \n - Do not delete the subnets that you attach to your cluster during cluster creation or when you add worker nodes in a zone. If you delete a VPC subnet that your cluster used, any load balancers that use IP addresses from the subnet might experience issues, and you might be unable to create new load balancers.  |
| Virtual Network Interfaces (VNI) | VNI support is available only on bare metal worker nodes. |
| VPC load balancer | See [VPC load balancer limitations](/docs/containers?topic=containers-vpclb-about#vpclb_limit). |
{: caption="VPC cluster networking limitations"}

### Storage
{: #vpc_gen2_storage_limit}

Keep in mind that the [service](#tech_limits) limitations also apply.

| Category | Description |
| -------- | ----------- |
| {{site.data.keyword.block_storage_is_short}} cluster add-on | The {{site.data.keyword.block_storage_is_short}} cluster add-on is enabled by default on VPC clusters. However, the add-on is not currently supported for clusters with `UBUNTU_18_S390X` worker nodes. When you create a VPC cluster with `UBUNTU_18_S390X` worker nodes, the add-on pods will remain in a `Pending` state. You can disable the add-on by running the `ibmcloud ks cluster addon disable` command. | 
| Storage class for profile sizes | For more information, see [available volume profiles](/docs/vpc?topic=vpc-block-storage-profiles). |
| Supported types | You can set up {{site.data.keyword.block_storage_is_short}}, [File Storage for VPC](/docs/containers?topic=containers-storage-file-vpc-install), {{site.data.keyword.cos_full_notm}} and {{site.data.keyword.databases-for}} only. \n - [{{site.data.keyword.block_storage_is_short}}](/docs/containers?topic=containers-vpc-block) is available as a cluster add-on. Make sure to [attach a public gateway to all the VPC subnets](/docs/vpc?topic=vpc-creating-vpc-resources-with-cli-and-api&interface=cli#attach-public-gateway-cli) that the cluster uses so that you can provision {{site.data.keyword.block_storage_is_short}}. \n - [{{site.data.keyword.cos_full_notm}}](/docs/containers?topic=containers-storage-cos-install-addon) is available as a cluster add-on, which is the recommended option. The legacy [Helm chart](/docs/containers?topic=containers-storage_cos_install) is also available.  |
| Volume attachments | See [Volume attachment limits](/docs/vpc?topic=vpc-attaching-block-storage#vol-attach-limits).|
| Portworx | Review the [Portworx limitations](/docs/containers?topic=containers-storage_portworx_plan#portworx_limitations). |
| {{site.data.keyword.block_storage_is_short}} | The default storage class in VPC clusters cannot be changed. However, you can [create your own storage class](/docs/containers?topic=containers-vpc-block#vpc-customize-storage-class). |
| File Storage for VPC | When you enable Encryption in Transit (EIT) for Regional File Storage, worker nodes are limited to 300 PVC mounts per node (one port per PVC from port range 11300–11599 bound on `127.0.0.1`). Application pods that use `hostNetwork: true` and bind to `127.0.0.1` in this port range might conflict with existing mounts. |
| Cloud Object Storage (COS) | {{site.data.keyword.cos_full_notm}} is based on the `s3fs-fuse` file system and is not a POSIX-compliant filesystem. Append operations rewrite the entire object, which can introduce latency. To access files with a non-root user, you must set `runAsUser` and `fsGroup` to the same value in your deployment. The legacy FlexVolume driver is deprecated; use the Object Storage CSI driver add-on instead. |
{: caption="VPC cluster storage limitations"}

## VPC user access
{: #vpc_access_limit}

Keep in mind that the [service](#tech_limits) limitations also apply.

| Category | Description |
| -------- | ----------- |
| IP address access | Restricting access for specific users by enabling IP address access is not supported by {{site.data.keyword.containerlong_notm}}. If you want to restrict user access or restrict which services and VPCs a user can access, consider [context-based restriction](/docs/containers?topic=containers-cbr-tutorial).  |
{: caption="VPC cluster user access limitations"}
