---

copyright:
  years: 2017, 2026
lastupdated: "2026-12-15"


keywords: containers
subcollection: containers

---


{{site.data.keyword.attribute-definition-list}}





# {{site.data.keyword.containerlong_notm}} documentation site map
{: #cs_sitemap}

Browse the site map for {{site.data.keyword.containerlong_notm}} documentation to find topics for cluster setup, networking, storage, security, troubleshooting, and more.
{: shortdesc}









## Containers
{: #sitemap_containers}


[Getting started](/docs/containers?topic=containers-getting-started#getting-started)

* [Ready to create your first cluster?](/docs/containers?topic=containers-getting-started#getting-started-quick-start)

* [Review the basics](/docs/containers?topic=containers-getting-started#getting-started-basics)

* [Prepare your account](/docs/containers?topic=containers-getting-started#getting-started-prepare-account)

    * [Pricing considerations](/docs/containers?topic=containers-getting-started#getting-started-pricing)

* [Choose your infrastructure type](/docs/containers?topic=containers-getting-started#getting-started-infra)

* [Create a cluster](/docs/containers?topic=containers-getting-started#getting-started-create)

* [Deploy a sample app](/docs/containers?topic=containers-getting-started#getting-started-deploy-app)

* [Quick actions](/docs/containers?topic=containers-getting-started#getting-started-quick-actions)

* [What's next?](/docs/containers?topic=containers-getting-started#getting-started-whats-next)

[Use cases](/docs/containers?topic=containers-use-cases#use-cases)

* [Financial services](/docs/containers?topic=containers-use-cases#uc-finance)

    * [Trim IT costs and accelerate regulatory compliance](/docs/containers?topic=containers-use-cases#uc-finance-mortgage)

    * [Deploy AI-enabled tools 4x faster](/docs/containers?topic=containers-use-cases#uc-finance-payments)

* [Healthcare](/docs/containers?topic=containers-use-cases#uc-health)

    * [Migrate patient systems from VMs to containers](/docs/containers?topic=containers-use-cases#uc-health-migrate)

    * [Securely host sensitive research data](/docs/containers?topic=containers-use-cases#uc-health-research)

* [Retail](/docs/containers?topic=containers-use-cases#uc-retail)

    * [Share data via APIs to drive omnichannel sales](/docs/containers?topic=containers-use-cases#uc-retail-data)

    * [Optimize inventory with digital insights](/docs/containers?topic=containers-use-cases#uc-retail-grocer)

* [Transportation](/docs/containers?topic=containers-use-cases#uc-transport)

    * [Build and deploy HR sites with AI in under 3 weeks](/docs/containers?topic=containers-use-cases#uc-transport-airline)

    * [Increase availability of worldwide partner systems](/docs/containers?topic=containers-use-cases#uc-transport-shipping)

* [Government](/docs/containers?topic=containers-use-cases#uc-gov)

    * [Secure data exchange between public and private organizations](/docs/containers?topic=containers-use-cases#uc-gov-port)

    * [Improve collaboration velocity with open data](/docs/containers?topic=containers-use-cases#uc-gov-data)

[Understanding the service](/docs/containers?topic=containers-overview#overview)

* [What is Kubernetes?](/docs/containers?topic=containers-overview#what-is-kube-overview)

* [What are containers?](/docs/containers?topic=containers-overview#what-are-containers-overview)

* [What compute host infrastructure does {{site.data.keyword.containerlong_notm}} offer?](/docs/containers?topic=containers-overview#what-compute-infra-is-offered)

* [What are the benefits of using the service?](/docs/containers?topic=containers-overview#benefits)

* [Comparison between {{site.data.keyword.redhat_openshift_notm}} and Kubernetes clusters](/docs/containers?topic=containers-overview#openshift_kubernetes)

* [Related resources](/docs/containers?topic=containers-overview#kubernetes-resources)

[Architecture and dependencies](/docs/containers?topic=containers-service-arch#service-arch)

* [Classic cluster](/docs/containers?topic=containers-service-arch#architecture_classic)

    * [Non-VRF or VRF-enabled account with public cloud service endpoint only](/docs/containers?topic=containers-service-arch#no-vrf-public-endpoint)

    * [VRF-enabled account with private and public cloud service endpoints](/docs/containers?topic=containers-service-arch#vrf-both-endpoints)

    * [Kubernetes master components](/docs/containers?topic=containers-service-arch#master-components)

    * [Worker node components](/docs/containers?topic=containers-service-arch#worker-components)

    * [`kube-system` namespace](/docs/containers?topic=containers-service-arch#kube-system-ns-resources)

    * [`ibm-system` namespace](/docs/containers?topic=containers-service-arch#ibm-system-ns-resources)

    * [`default` namespace](/docs/containers?topic=containers-service-arch#default-ns-resources)

* [VPC cluster](/docs/containers?topic=containers-service-arch#architecture_vpc)

[Learning path for administrators](/docs/containers?topic=containers-learning-path-admin#learning-path-admin)

* [Plan your environment](/docs/containers?topic=containers-learning-path-admin#admin_plan)

* [Create a cluster](/docs/containers?topic=containers-learning-path-admin#admin_cluster)

* [Manage the network](/docs/containers?topic=containers-learning-path-admin#admin_network)

* [Secure your cluster](/docs/containers?topic=containers-learning-path-admin#admin_secure)

* [Logging and monitoring](/docs/containers?topic=containers-learning-path-admin#admin_health)

* [Add a registry and CI/CD](/docs/containers?topic=containers-learning-path-admin#admin_registry)

* [Add storage](/docs/containers?topic=containers-learning-path-admin#admin_storage)

* [Add integrations](/docs/containers?topic=containers-learning-path-admin#admin_integrate)

* [Manage the lifecycle](/docs/containers?topic=containers-learning-path-admin#admin_lifecycle)

* [Migrate Classic clusters to VPC](/docs/containers?topic=containers-learning-path-admin#admin_migrate)

[Learning path for developers](/docs/containers?topic=containers-learning-path-dev#learning-path-dev)

* [Access the cluster](/docs/containers?topic=containers-learning-path-dev#dev_cluster)

* [Plan your deployment](/docs/containers?topic=containers-learning-path-dev#dev_plan)

* [Develop your app](/docs/containers?topic=containers-learning-path-dev#dev_develop)

* [Deploy your app](/docs/containers?topic=containers-learning-path-dev#dev_deploy)

* [Test, log, and monitor](/docs/containers?topic=containers-learning-path-dev#dev_test)

* [Update your app](/docs/containers?topic=containers-learning-path-dev#dev_update)

* [Secure your app](/docs/containers?topic=containers-learning-path-dev#dev_secure)

* [Expose your app](/docs/containers?topic=containers-learning-path-dev#dev_expose)

* [Add app storage](/docs/containers?topic=containers-learning-path-dev#dev_storage)

* [Add integrations](/docs/containers?topic=containers-learning-path-dev#dev_integrate)

* [Migrating from Classic to VPC](/docs/containers?topic=containers-learning-path-dev#dev_migrate)


### Plan your cluster
{: #sitemap_plan_your_cluster}


[Creating a highly available cluster strategy](/docs/containers?topic=containers-strategy#strategy)

* [Decide how many clusters to create](/docs/containers?topic=containers-strategy#env_multicluster)

* [Determine how many locations are needed](/docs/containers?topic=containers-strategy#plan_locations)

    * [Multizone clusters](/docs/containers?topic=containers-strategy#mz-strategy)

    * [Multiple clusters linked with load balancers](/docs/containers?topic=containers-strategy#mz-cluster-strategy)

    * [Single zone clusters](/docs/containers?topic=containers-strategy#sz-single-zone-strategy)

* [Select a cluster type](/docs/containers?topic=containers-strategy#env_flavors)

* [Select an operating system for the cluster](/docs/containers?topic=containers-strategy#os)

* [Define a cluster naming strategy](/docs/containers?topic=containers-strategy#naming)

* [Decide how many worker nodes for each cluster](/docs/containers?topic=containers-strategy#sizing_workers)

* [Select worker node flavors](/docs/containers?topic=containers-strategy#env_flavors_node)

* [Determine worker node capacity for the resources](/docs/containers?topic=containers-strategy#env_resources_worker_capacity)

* [Choose how many namespaces to create within the cluster](/docs/containers?topic=containers-strategy#env_resources_multiple_namespaces)

* [Establish resource requests and limits for the namespaces](/docs/containers?topic=containers-strategy#env_resources_resource_quotas)

* [Make your apps highly available too](/docs/containers?topic=containers-strategy#apps-ha)

* [Ongoing best practices](/docs/containers?topic=containers-strategy#best-practices-ongoing)

    * [Keep your cluster environment up to date](/docs/containers?topic=containers-strategy#bp-1)

    * [Keep your command line tools up to date](/docs/containers?topic=containers-strategy#bp-2)

    * [Regularly rotate your CA certificates](/docs/containers?topic=containers-strategy#bp-ca)

    * [Document your environment architecture](/docs/containers?topic=containers-strategy#bp-3)

    * [Subscribe to release note updates](/docs/containers?topic=containers-strategy#bp-4)

* [Next steps](/docs/containers?topic=containers-strategy#plan-network-next)

[Understanding VPC cluster networking](/docs/containers?topic=containers-plan_vpc_basics#plan_vpc_basics)

* [Worker-to-worker communication using VPC subnets](/docs/containers?topic=containers-plan_vpc_basics#vpc-worker-worker)

* [Worker-to-master and user-to-master communication using Virtual private endpoints or cloud service endpoints](/docs/containers?topic=containers-plan_vpc_basics#vpc-workeruser-master)

* [Worker-to-master communication in VPC clusters](/docs/containers?topic=containers-plan_vpc_basics#worker-to-master-comms)

* [User-to-master communication in VPC clusters](/docs/containers?topic=containers-plan_vpc_basics#user-to-master-comms)

* [Worker communication to other services or networks](/docs/containers?topic=containers-plan_vpc_basics#vpc-worker-services-onprem)

* [Communication with other {{site.data.keyword.cloud_notm}} services over the private or public network](/docs/containers?topic=containers-plan_vpc_basics#vpc-worker-services-onprem-cloud-service)

* [Communication with resources in on-premises data centers](/docs/containers?topic=containers-plan_vpc_basics#vpc-worker-services-onprem-resources)

    * [Communication with resources in other VPCs](/docs/containers?topic=containers-plan_vpc_basics#vpc-worker-services-onprem-other-vpcs)

    * [Communication with {{site.data.keyword.cloud_notm}} classic resources](/docs/containers?topic=containers-plan_vpc_basics#vpc-worker-services-onprem-classic)

* [External communication to apps that run on worker nodes](/docs/containers?topic=containers-plan_vpc_basics#vpc-external-workers)

* [Private traffic to cluster apps](/docs/containers?topic=containers-plan_vpc_basics#vpc-worker-services-onprem-apps-private)

* [Public traffic to cluster apps](/docs/containers?topic=containers-plan_vpc_basics#vpc-worker-services-onprem-apps-public)

* [Example scenarios for VPC cluster network setups](/docs/containers?topic=containers-plan_vpc_basics#vpc-scenarios)

    * [Scenario: Run internet-facing app workloads in a VPC cluster](/docs/containers?topic=containers-plan_vpc_basics#vpc-no-pgw)

    * [Worker-to-worker communication](/docs/containers?topic=containers-plan_vpc_basics#vpc-no-pgw-worker)

    * [Worker-to-master and user-to-master communication](/docs/containers?topic=containers-plan_vpc_basics#vpc-no-pgw-master)

    * [Worker communication to other services or networks](/docs/containers?topic=containers-plan_vpc_basics#vpc-no-pgw-services)

    * [External communication to apps that run on worker nodes](/docs/containers?topic=containers-plan_vpc_basics#vpc-no-pgw-external)

* [Scenario: Run internet-facing app workloads in a VPC cluster with limited public egress](/docs/containers?topic=containers-plan_vpc_basics#vpc-pgw)

    * [Worker-to-worker communication](/docs/containers?topic=containers-plan_vpc_basics#vpc-pgw-worker)

    * [Worker-to-master and user-to-master communication](/docs/containers?topic=containers-plan_vpc_basics#vpc-pgw-master)

    * [Worker communication to other services or networks](/docs/containers?topic=containers-plan_vpc_basics#vpc-pgw-services)

    * [External communication to apps that run on worker nodes](/docs/containers?topic=containers-plan_vpc_basics#vpc-pgw-external)

* [Extend your on-premises data center to a VPC cluster](/docs/containers?topic=containers-plan_vpc_basics#vpc-vpn)

    * [Worker-to-worker communication](/docs/containers?topic=containers-plan_vpc_basics#vpc-vpn-worker)

    * [Worker-to-master and user-to-master communication](/docs/containers?topic=containers-plan_vpc_basics#vpc-vpn-master)

    * [Worker communication to other services or networks](/docs/containers?topic=containers-plan_vpc_basics#vpc-vpn-services)

    * [External communication to apps that run on worker nodes](/docs/containers?topic=containers-plan_vpc_basics#vpc-vpn-external)

* [Next steps](/docs/containers?topic=containers-plan_vpc_basics#plan-encryption-next-vpc)

[Understanding Classic cluster networking](/docs/containers?topic=containers-plan_basics#plan_basics)

* [Worker-to-worker communication: classic VLANs and subnets](/docs/containers?topic=containers-plan_basics#worker-worker)

    * [VLAN connections for worker nodes](/docs/containers?topic=containers-plan_basics#worker-worker-nodes)

    * [Worker node communication across subnets and VLANs](/docs/containers?topic=containers-plan_basics#worker-worker-subnets)

* [Worker-to-master and user-to-master communication: Service endpoints](/docs/containers?topic=containers-plan_basics#workeruser-master)

    * [Public service endpoint only](/docs/containers?topic=containers-plan_basics#workeruser-master-endpoint)

    * [Public and private cloud service endpoints](/docs/containers?topic=containers-plan_basics#workeruser-master-pub-priv)

    * [Private service endpoint only](/docs/containers?topic=containers-plan_basics#workeruser-master-private)

* [Worker communication to other {{site.data.keyword.cloud_notm}} services or on-premises networks](/docs/containers?topic=containers-plan_basics#worker-services-onprem)

    * [Communication with other {{site.data.keyword.cloud_notm}} services over the private or public network](/docs/containers?topic=containers-plan_basics#worker-services-onprem-pub-priv)

    * [{{site.data.keyword.BluDirectLink}} for communication over the private network with resources in on-premises data centers](/docs/containers?topic=containers-plan_basics#worker-services-onprem-direct-link)

    * [VPN connection for communication over the public network with resources in on-premises data centers](/docs/containers?topic=containers-plan_basics#worker-services-onprem-vpn)

* [External communication to apps that run on worker nodes](/docs/containers?topic=containers-plan_basics#external-workers)

    * [Private traffic to cluster apps](/docs/containers?topic=containers-plan_basics#external-workers-private)

    * [Public traffic to cluster apps](/docs/containers?topic=containers-plan_basics#external-workers-public)

* [Scenario: Running internet-facing app workloads in a classic cluster](/docs/containers?topic=containers-plan_basics#internet-facing)

    * [Worker-to-worker communication in classic clusters with internet-facing workloads](/docs/containers?topic=containers-plan_basics#internet-facing-worker)

    * [Worker-to-master and user-to-master communication in classic clusters with internet-facing workloads](/docs/containers?topic=containers-plan_basics#internet-facing-master)

    * [Worker communication to other services or networks with internet-facing workloads](/docs/containers?topic=containers-plan_basics#internet-facing-services)

    * [External communication to apps that run on worker nodes with internet-facing workloads](/docs/containers?topic=containers-plan_basics#internet-facing-external)

* [Scenario: Allow limited public connectivity with a gateway appliance](/docs/containers?topic=containers-plan_basics#vyatta-gateway)

    * [Worker-to-worker communication, worker-to-master and user-to-master communication with a gateway appliance](/docs/containers?topic=containers-plan_basics#limited-public-gw-worker)

    * [Worker communication to other services or networks with a gateway appliance](/docs/containers?topic=containers-plan_basics#limited-public-gw-services)

    * [External communication to apps that run on worker nodes with a gateway appliance](/docs/containers?topic=containers-plan_basics#limited-public-gw-external)

* [Scenario: Extend your on-premises data center to a classic cluster](/docs/containers?topic=containers-plan_basics#private_clusters)

    * [Worker-to-worker communication for private clusters](/docs/containers?topic=containers-plan_basics#private_clusters-worker)

    * [Worker-to-master and user-to-master communication for private clusters](/docs/containers?topic=containers-plan_basics#private_clusters-master)

    * [Worker communication to other services or networks for private clusters](/docs/containers?topic=containers-plan_basics#private_clusters-services)

    * [External communication to apps that run on worker nodes for private clusters](/docs/containers?topic=containers-plan_basics#private_clusters-external)

* [Next steps](/docs/containers?topic=containers-plan_basics#plan-encryption-next-cl)

[Encryption overview](/docs/containers?topic=containers-encryption#encryption)

* [Control plane](/docs/containers?topic=containers-encryption#control-plane-encryption)

* [Worker node disks](/docs/containers?topic=containers-encryption#worker-node-encryption)

* [Cluster secrets](/docs/containers?topic=containers-encryption#cluster-secret-encryption)

* [Persistent storage](/docs/containers?topic=containers-encryption#persistent-encryption)

* [Worker-to-worker traffic](/docs/containers?topic=containers-encryption#worker-to-worker-encryption)

* [Next steps](/docs/containers?topic=containers-encryption#plan-storage-next)

[Documenting your environment architecture](/docs/containers?topic=containers-document-environment#document-environment)

* [Step 1: Understanding your app and architecture](/docs/containers?topic=containers-document-environment#understand-arch)

    * [Example 1: A basic app running in a single OpenShift cluster](/docs/containers?topic=containers-document-environment#example-arch-1)

    * [Example 2: A multi-cluster architecture with a global load balancer and Cloudant service](/docs/containers?topic=containers-document-environment#example-arch-2)

    * [Example 3: A VSI client contacting a VPC network load balancer with an external service backend](/docs/containers?topic=containers-document-environment#example-arch-3)

* [Step 2: Choose a tool](/docs/containers?topic=containers-document-environment#choose-arch-tool)

* [Step 3: Create the diagram](/docs/containers?topic=containers-document-environment#create-arch-diagram)

* [Next steps](/docs/containers?topic=containers-document-environment#plan-prepare)

[Security overview](/docs/containers?topic=containers-security#security)

* [Overview of security threats for your cluster](/docs/containers?topic=containers-security#threats)

* [Kubernetes API server and etcd](/docs/containers?topic=containers-security#apiserver)

    * [How is access to my API server granted?](/docs/containers?topic=containers-security#api-server-access)

    * [What does {{site.data.keyword.containerlong_notm}} do to secure my API server and etcd data store?](/docs/containers?topic=containers-security#secure-api-server)

    * [What else can I do to secure my API server?](/docs/containers?topic=containers-security#api-server-what-else)

* [Worker node](/docs/containers?topic=containers-security#workernodes)

    * [Who owns the worker node and am I responsible to secure it?](/docs/containers?topic=containers-security#worker-node-owner)

    * [How does my worker node setup look?](/docs/containers?topic=containers-security#worker-node-setup)

* [Network](/docs/containers?topic=containers-security#network)

    * [Network segmentation and privacy for classic clusters](/docs/containers?topic=containers-security#network_segmentation)

    * [What network traffic is allowed for my Classic cluster by default?](/docs/containers?topic=containers-security#default-network-traffic-allowed)

    * [What is network segmentation and how can I set it up for a Classic cluster?](/docs/containers?topic=containers-security#network-segmentation-setup)

    * [What else can I do to reduce the surface for external attacks for Classic clusters?](/docs/containers?topic=containers-security#external-what-else)

    * [What if I want to connect my cluster to an on-prem data center?](/docs/containers?topic=containers-security#onprem-network-setup)

    * [Network segmentation and privacy for VPC clusters](/docs/containers?topic=containers-security#network_segmentation_vpc)

    * [What network traffic is allowed for my VPC cluster by default?](/docs/containers?topic=containers-security#vpc-network-traffic-default)

    * [What is network segmentation and how can I set it up for a VPC cluster?](/docs/containers?topic=containers-security#network-segment-what-is)

    * [What else can I do to reduce the surface for external attacks for VPC clusters?](/docs/containers?topic=containers-security#vpc-external-what-else)

    * [Securely expose apps with LoadBalancer and Ingress services](/docs/containers?topic=containers-security#network_lb_ingress)

    * [Can I use security groups to manage my cluster's network traffic?](/docs/containers?topic=containers-security#can-i-use-security-groups)

    * [How can I secure the source IP within the cluster?](/docs/containers?topic=containers-security#secure-source-ip-cluster)

    * [How can I do TLS termination with LoadBalancer and Ingress services?](/docs/containers?topic=containers-security#tls-termination-lb)

* [Persistent storage](/docs/containers?topic=containers-security#storage)

* [Monitoring and logging](/docs/containers?topic=containers-security#monitoring_logging)

* [Image and registry](/docs/containers?topic=containers-security#images_registry)

* [Container isolation and security](/docs/containers?topic=containers-security#container)

    * [Should I set up a single-tenant or a multi-tenant cluster?](/docs/containers?topic=containers-security#single-tenant-or-multi)

* [Storing personal information](/docs/containers?topic=containers-security#pi)

* [Kubernetes security bulletins](/docs/containers?topic=containers-security#security_bulletins)


### Your responsibilities
{: #sitemap_your_responsibilities}


[Your responsibilities with using {{site.data.keyword.containerlong_notm}}](/docs/containers?topic=containers-responsibilities_iks#responsibilities_iks)

* [Overview of shared responsibilities](/docs/containers?topic=containers-responsibilities_iks#overview-by-resource)

* [Tasks for shared responsibilities by area](/docs/containers?topic=containers-responsibilities_iks#task-responsibilities)

    * [Incident and operations management](/docs/containers?topic=containers-responsibilities_iks#incident-and-ops)

    * [Change management](/docs/containers?topic=containers-responsibilities_iks#change-management)

    * [Identity and access management](/docs/containers?topic=containers-responsibilities_iks#iam-responsibilities)

    * [Security and regulation compliance](/docs/containers?topic=containers-responsibilities_iks#security-compliance)

    * [Disaster recovery](/docs/containers?topic=containers-responsibilities_iks#disaster-recovery)

    * [Applications and data](/docs/containers?topic=containers-responsibilities_iks#applications-and-data)


## Classic to VPC migration
{: #sitemap_classic_to_vpc_migration}


[Migrating Classic clusters to VPC overview](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-overview)

* [What does the migration tool handle?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-overview-scope)

* [Why should I migrate from Classic to VPC?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-overview-why)

* [What do I need before I start?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-overview-prereqs)

* [Which clusters are eligible for migration?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-overview-limitations-cluster)

* [What is migrated automatically and what is not?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-overview-limitations)

    * [Which add-ons are migrated?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-overview-limitations-addons)

    * [Which network policies are migrated?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-overview-limitations-networking)

    * [What happens to my storage?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-overview-limitations-storage)

    * [What workload considerations should I know about?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-overview-limitations-workloads)

* [How does the migration work?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-overview-how)

* [What are the migration steps?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-overview-phases)

* [What happens to my IAM and access configuration?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-faq-iam)

* [How does BRS copy my data?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-faq-brs)

* [How do I cut over traffic and delete the Classic cluster?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-faq-cutover)

* [Is my Classic cluster affected while migration is in progress?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-faq-classic-impact)

* [Does migration affect my pricing or license?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-faq-pricing)

* [Next steps](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-overview-next)


## Important notices
{: #sitemap_important_notices}


[Classic cluster creation restrictions](/docs/containers?topic=containers-classic-create-restriction#classic-create-restriction)

* [Who is affected by this restriction?](/docs/containers?topic=containers-classic-create-restriction#classic-create-restriction-affected)

* [Why does this restriction exist?](/docs/containers?topic=containers-classic-create-restriction#classic-create-restriction-why)

* [What error do I see when classic cluster creation is blocked?](/docs/containers?topic=containers-classic-create-restriction#classic-create-restriction-error)

* [What are my options if I'm affected?](/docs/containers?topic=containers-classic-create-restriction#classic-create-restriction-next)

* [How do I check whether my account has existing classic clusters?](/docs/containers?topic=containers-classic-create-restriction#classic-create-restriction-check)

[IAM VPE Gateway is being added to your VPC](/docs/containers?topic=containers-notice-vpc-iam-vpe-gateway#notice-vpc-iam-vpe-gateway)


## Release notes
{: #sitemap_release_notes}


[Release notes](/docs/containers?topic=containers-containers-relnotes#containers-relnotes)

* [December 2026](/docs/containers?topic=containers-containers-relnotes#containers-dec26)

    * [14 December 2026](/docs/containers?topic=containers-containers-relnotes#containers-dec1426)

        * Cluster autoscaler cluster add-on patch updates.

        * Istio cluster add-on patch updates.

        * Worker node fix packs are available for {{site.data.keyword.containerlong_notm}}.

    * [12 December 2026](/docs/containers?topic=containers-containers-relnotes#containers-dec1226)

        * IBM Storage Operator cluster add-on patch updates.

        * VPC File CSI Driver cluster add-on patch updates.

    * [11 December 2026](/docs/containers?topic=containers-containers-relnotes#containers-dec1126)

        * Istio cluster add-on patch updates.

        * IBM Object CSI Driver cluster add-on patch updates.

        * CLI version 1.0.907 is available.

    * [10 December 2026](/docs/containers?topic=containers-containers-relnotes#containers-dec1026)

        * {{site.data.keyword.containerlong_notm}} master fix packs are available.

    * [9 December 2026](/docs/containers?topic=containers-containers-relnotes#containers-dec0926)

        * Add-on Istio version `1.32` is available.

    * [3 December 2026](/docs/containers?topic=containers-containers-relnotes#containers-dec0326)

        * ALB OAuth Proxy cluster add-on patch updates.

    * [1 December 2026](/docs/containers?topic=containers-containers-relnotes#containers-dec0126)

        * IBM Storage Operator cluster add-on patch updates.

        * VPC File CSI Driver cluster add-on patch updates.

* [November 2026](/docs/containers?topic=containers-containers-relnotes#containers-nov26)

    * [30 November 2026](/docs/containers?topic=containers-containers-relnotes#containers-nov3026)

        * Worker node fix packs are available for {{site.data.keyword.containerlong_notm}}.

    * [13 November 2026](/docs/containers?topic=containers-containers-relnotes#containers-nov1326)

        * Istio cluster add-on patch updates.

    * [9 November 2026](/docs/containers?topic=containers-containers-relnotes#containers-nov0926)

        * IBM Object CSI Driver cluster add-on patch updates.

        * VPC File CSI Driver cluster add-on patch updates.

        * IBM Storage Operator cluster add-on patch updates.

        * CLI version 1.0.905 is available.

        * Cluster autoscaler cluster add-on patch updates.

    * [5 November 2026](/docs/containers?topic=containers-containers-relnotes#containers-nov0526)

        * Cluster autoscaler cluster add-on patch updates.

        * VPC File CSI Driver cluster add-on patch updates.

        * IBM Storage Operator cluster add-on patch updates.

        * Istio cluster add-on patch updates.

    * [3 November 2026](/docs/containers?topic=containers-containers-relnotes#containers-nov0326)

        * New! {{site.data.keyword.containerlong_notm}} version 1.37.

        * {{site.data.keyword.containerlong_notm}} master fix packs are available.

    * [2 November 2026](/docs/containers?topic=containers-containers-relnotes#containers-nov0226)

        * New! Migrate Classic clusters to VPC by using the migration wizard.

        * Worker node fix packs are available for {{site.data.keyword.containerlong_notm}}.

* [October 2026](/docs/containers?topic=containers-containers-relnotes#containers-oct26)

    * [30 October 2026](/docs/containers?topic=containers-containers-relnotes#containers-oct3026)

        * CLI version 1.0.904 is available.

    * [29 October 2026](/docs/containers?topic=containers-containers-relnotes#containers-oct2926)

        * CLI version 1.0.901 is available.

        * New! VPC bare metal worker node flavors are available for {{site.data.keyword.containerlong_notm}} version 1.35 with Ubuntu 24.

        * IBM Object CSI Driver cluster add-on patch updates.

        * {{site.data.keyword.containerlong_notm}} master fix packs are available.

    * [27 October 2026](/docs/containers?topic=containers-containers-relnotes#containers-oct2726)

        * ALB OAuth Proxy cluster add-on patch updates.

        * Worker node fix packs are available for {{site.data.keyword.containerlong_notm}}.

    * [26 October 2026](/docs/containers?topic=containers-containers-relnotes#containers-oct2626)

        * Cluster autoscaler cluster add-on patch updates.

    * [23 October 2026](/docs/containers?topic=containers-containers-relnotes#containers-oct2326)

        * New CLI version `1.0.899` available.

    * [22 October 2026](/docs/containers?topic=containers-containers-relnotes#containers-oct2226)

        * VPC File CSI Driver cluster add-on patch updates.

        * IBM Storage Operator cluster add-on patch updates.

    * [20 October 2026](/docs/containers?topic=containers-containers-relnotes#containers-oct2026)

        * New CLI version `1.0.896` available.

        * Worker node fix packs are available for {{site.data.keyword.containerlong_notm}}.

    * [16 October 2026](/docs/containers?topic=containers-containers-relnotes#containers-oct1626)

        * Migrate {{site.data.keyword.cos_full_notm}} PVCs from FlexVolume to CSI.

        * VPC File CSI Driver cluster add-on patch updates.

        * IBM Object CSI Driver cluster add-on patch updates.

        * IBM Storage Operator cluster add-on patch updates.

    * [14 October 2026](/docs/containers?topic=containers-containers-relnotes#containers-oct1426)

        * Kubernetes version 1.33 is no longer supported.

    * [12 October 2026](/docs/containers?topic=containers-containers-relnotes#containers-oct1226)

        * IBM Storage Operator cluster add-on patch updates.

        * VPC File CSI Driver cluster add-on patch updates.

        * Istio cluster add-on patch updates.

        * VPC Block CSI Driver cluster add-on patch updates.

    * [9 October 2026](/docs/containers?topic=containers-containers-relnotes#containers-oct0926)

        * New CLI version `1.0.892` available.

    * [7 October 2026](/docs/containers?topic=containers-containers-relnotes#containers-oct0726)

        * Cluster autoscaler cluster add-on patch updates.

    * [6 October 2026](/docs/containers?topic=containers-containers-relnotes#containers-oct0626)

        * Worker node fix packs are available for {{site.data.keyword.containerlong_notm}}.

    * [5 October 2026](/docs/containers?topic=containers-containers-relnotes#containers-oct0526)

        * ALB OAuth Proxy cluster add-on patch updates.

        * {{site.data.keyword.containerlong_notm}} master fix packs are available.

    * [1 October 2026](/docs/containers?topic=containers-containers-relnotes#containers-oct0126)

        * Classic cluster creation restriction

        * CLI version 1.0.877 is available.

* [September 2026](/docs/containers?topic=containers-containers-relnotes#containers-sep26)

    * [30 September 2026](/docs/containers?topic=containers-containers-relnotes#containers-sep3026)

        * Cluster autoscaler cluster add-on patch updates.

        * VPC Block CSI Driver cluster add-on patch updates.

    * [29 September 2026](/docs/containers?topic=containers-containers-relnotes#containers-sep2926)

        * IBM Storage Operator cluster add-on patch updates.

        * VPC File CSI Driver cluster add-on patch updates.

    * [28 September 2026](/docs/containers?topic=containers-containers-relnotes#containers-sep2826)

        * VPC Block CSI Driver cluster add-on patch updates.

        * Self-managed NVIDIA GPU driver documentation updates for Kubernetes version 1.36 and later

        * Istio cluster add-on patch updates.

    * [25 September 2026](/docs/containers?topic=containers-containers-relnotes#containers-sep2526)

        * IBM Object CSI Driver cluster add-on patch updates.

    * [21 September 2026](/docs/containers?topic=containers-containers-relnotes#containers-sep2126)

        * Worker node fix packs are available for {{site.data.keyword.containerlong_notm}}.

    * [18 September 2026](/docs/containers?topic=containers-containers-relnotes#containers-sep1826)

        * {{site.data.keyword.containerlong_notm}} version 1.34 is deprecated.

    * [16 September 2026](/docs/containers?topic=containers-containers-relnotes#containers-sep1626)

        * VPC Block CSI Driver cluster add-on patch updates.

    * [15 September 2026](/docs/containers?topic=containers-containers-relnotes#containers-sep1526)

        * VPC File CSI Driver cluster add-on patch updates.

        * IBM Storage Operator cluster add-on patch updates.

    * [14 September 2026](/docs/containers?topic=containers-containers-relnotes#containers-sep1426)

        * CLI version 1.0.864 is available.

        * ALB OAuth Proxy cluster add-on patch updates.

    * [11 September 2026](/docs/containers?topic=containers-containers-relnotes#containers-sep1126)

        * New! VPC bare metal worker node flavors are available for {{site.data.keyword.containerlong_notm}} version 1.36 with Ubuntu 24.

    * [10 September 2026](/docs/containers?topic=containers-containers-relnotes#containers-sep1026)

        * Istio cluster add-on patch updates.

    * [8 September 2026](/docs/containers?topic=containers-containers-relnotes#containers-sep0826)

        * Kubernetes version 1.36 is now the default version for {{site.data.keyword.containerlong_notm}}.

        * Worker node fix packs are available for {{site.data.keyword.containerlong_notm}}.

    * [2 September 2026](/docs/containers?topic=containers-containers-relnotes#containers-sep0226)

        * VPC File CSI Driver cluster add-on patch updates.

        * IBM Storage Operator cluster add-on patch updates.

    * [1 September 2026](/docs/containers?topic=containers-containers-relnotes#containers-sep0126)

        * IBM Object CSI Driver cluster add-on patch updates.

        * VPC Block CSI Driver cluster add-on patch updates.

* [August 2026](/docs/containers?topic=containers-containers-relnotes#containers-aug26)

    * [31 August 2026](/docs/containers?topic=containers-containers-relnotes#containers-aug3126)

        * ALB OAuth Proxy cluster add-on patch updates.

    * [27 August 2026](/docs/containers?topic=containers-containers-relnotes#containers-aug2726)

        * CLI version 1.0.843 is available.

    * [26 August 2026](/docs/containers?topic=containers-containers-relnotes#containers-aug2626)

        * VPC File CSI Driver cluster add-on patch updates.

        * IBM Storage Operator cluster add-on patch updates.

    * [25 August 2026](/docs/containers?topic=containers-containers-relnotes#containers-aug2526)

        * Worker node fix packs are available for {{site.data.keyword.containerlong_notm}} and OpenShift Virtualization Service.

    * [24 August 2026](/docs/containers?topic=containers-containers-relnotes#containers-aug2426)

        * Headlamp cluster add-on patch updates.

    * [20 August 2026](/docs/containers?topic=containers-containers-relnotes#containers-aug2026)

        * IBM Object CSI Driver cluster add-on patch updates.

    * [19 August 2026](/docs/containers?topic=containers-containers-relnotes#containers-aug1926)

        * CLI version 1.0.829 is available.

        * VPC Block CSI Driver cluster add-on patch updates.

    * [18 August 2026](/docs/containers?topic=containers-containers-relnotes#containers-aug1826)

        * VPC File CSI Driver cluster add-on patch updates.

        * IBM Storage Operator cluster add-on patch updates.

        * Istio cluster add-on patch updates.

    * [17 August 2026](/docs/containers?topic=containers-containers-relnotes#containers-aug1726)

        * ALB OAuth Proxy cluster add-on patch updates.

    * [12 August 2026](/docs/containers?topic=containers-containers-relnotes#containers-aug1226)

        * IBM Storage Operator cluster add-on patch updates.

        * VPC File CSI Driver cluster add-on patch updates.

        * Worker node fix packs are available for {{site.data.keyword.containerlong_notm}} and OpenShift Virtualization Service.

    * [10 August 2026](/docs/containers?topic=containers-containers-relnotes#containers-aug1026)

        * IBM Object CSI Driver cluster add-on patch updates.

    * [5 August 2026](/docs/containers?topic=containers-containers-relnotes#containers-aug0526)

        * IBM Storage Operator cluster add-on patch updates.

        * VPC File CSI Driver cluster add-on patch updates.

    * [3 August 2026](/docs/containers?topic=containers-containers-relnotes#containers-aug0326)

        * ALB OAuth Proxy cluster add-on patch updates.

        * CLI version 1.0.815 is available.

* [July 2026](/docs/containers?topic=containers-containers-relnotes#containers-jul26)

    * [29 July 2026](/docs/containers?topic=containers-containers-relnotes#containers-jul2926)

        * VPC Block CSI Driver cluster add-on patch updates.

    * [28 July 2026](/docs/containers?topic=containers-containers-relnotes#containers-jul2826)

        * {{site.data.keyword.containerlong_notm}} master fix packs.

        * Worker node fix packs are available for {{site.data.keyword.containerlong_notm}} and OpenShift Virtualization Service.

        * IBM Object CSI Driver cluster add-on patch updates.

    * [25 July 2026](/docs/containers?topic=containers-containers-relnotes#containers-jul2526)

        * CLI version 1.0.804 is available.

    * [23 July 2026](/docs/containers?topic=containers-containers-relnotes#containers-jul2326)

        * Headlamp cluster add-on patch updates.

    * [22 July 2026](/docs/containers?topic=containers-containers-relnotes#containers-jul2226)

        * CLI version 1.0.796 is available.

    * [14 July 2026](/docs/containers?topic=containers-containers-relnotes#containers-jul1426)

        * Action required: Migrate from origin endpoints before 31 July 2026.

    * [13 July 2026](/docs/containers?topic=containers-containers-relnotes#containers-jul1326)

        * Worker node fix packs are available for {{site.data.keyword.containerlong_notm}}.

        * Cluster autoscaler cluster add-on patch updates.

    * [10 July 2026](/docs/containers?topic=containers-containers-relnotes#containers-jul1026)

        * New! Traefik Ingress for {{site.data.keyword.containerlong_notm}}.

        * {{site.data.keyword.containerlong_notm}} version 1.33 is deprecated.

        * {{site.data.keyword.containerlong_notm}} version 1.36 Kubernetes certification

    * [09 July 2026](/docs/containers?topic=containers-containers-relnotes#containers-jul0926)

        * CLI version 1.0.791 is available.

    * [01 July 2026](/docs/containers?topic=containers-containers-relnotes#containers-jul0126)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

* [June 2026](/docs/containers?topic=containers-containers-relnotes#containers-jun26)

    * [26 June 2026](/docs/containers?topic=containers-containers-relnotes#containers-jun2626)

        * New! {{site.data.keyword.containerlong_notm}} version 1.36.

        * {{site.data.keyword.containerlong_notm}} master fix packs.

    * [25 June 2026](/docs/containers?topic=containers-containers-relnotes#containers-jun2526)

        * ALB OAuth Proxy cluster add-on patch updates.

        * IBM Storage Operator cluster add-on patch updates.

        * VPC File CSI Driver cluster add-on patch updates.

    * [22 June 2026](/docs/containers?topic=containers-containers-relnotes#containers-jun2226)

        * IBM Storage Operator cluster add-on patch updates.

        * VPC File CSI Driver cluster add-on patch updates.

        * IBM Object CSI Driver cluster add-on patch updates.

    * [19 June 2026](/docs/containers?topic=containers-containers-relnotes#containers-jun1926)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [17 June 2026](/docs/containers?topic=containers-containers-relnotes#containers-jun1726)

        * Istio cluster add-on patch updates.

    * [15 June 2026](/docs/containers?topic=containers-containers-relnotes#containers-jun1526)

        * Ingress ALB patch updates.

    * [10 June 2026](/docs/containers?topic=containers-containers-relnotes#containers-jun1026)

        * VPC Block CSI Driver cluster add-on patch updates.

    * [09 June 2026](/docs/containers?topic=containers-containers-relnotes#containers-jun0926)

        * VPC File CSI Driver cluster add-on patch updates.

        * IBM Storage Operator cluster add-on patch updates.

        * IBM Object CSI Driver cluster add-on patch updates.

        * ALB OAuth Proxy cluster add-on patch updates.

    * [03 June 2026](/docs/containers?topic=containers-containers-relnotes#containers-jun0326)

        * IBM Storage Operator cluster add-on patch updates.

        * VPC File CSI Driver cluster add-on patch updates.

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [01 June 2026](/docs/containers?topic=containers-containers-relnotes#containers-jun0126)

        * Ingress ALB patch updates.

        * **New**: HPCS to Key Protect migration steps

* [May 2026](/docs/containers?topic=containers-containers-relnotes#containers-may26)

    * [28 May 2026](/docs/containers?topic=containers-containers-relnotes#containers-may2826)

        * CLI version 1.0.775 is available

        * ALB OAuth Proxy cluster add-on patch updates.

        * VPC Block CSI Driver cluster add-on patch updates.

    * [29 May 2026](/docs/containers?topic=containers-containers-relnotes#containers-may2926)

        * VPC File CSI Driver cluster add-on patch updates.

    * [27 May 2026](/docs/containers?topic=containers-containers-relnotes#containers-may2726)

        * Kubernetes version 1.32 is no longer supported.

        * Version 1.35 is now the default version for {{site.data.keyword.containerlong_notm}}.

    * [25 May 2026](/docs/containers?topic=containers-containers-relnotes#containers-may2526)

        * IBM Object CSI Driver cluster add-on patch updates.

        * {{site.data.keyword.cos_full_notm}} plug-in version 2.2.53 is available.

    * [23 May 2026](/docs/containers?topic=containers-containers-relnotes#containers-may2326)

        * CLI version 1.0.773 is available

        * Static Route cluster add-on patch updates.

    * [22 May 2026](/docs/containers?topic=containers-containers-relnotes#containers-may2226)

        * {{site.data.keyword.containerlong_notm}} master fix packs.

    * [21 May 2026](/docs/containers?topic=containers-containers-relnotes#containers-may2126)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

        * ALB OAuth Proxy cluster add-on patch updates.

    * [20 May 2026](/docs/containers?topic=containers-containers-relnotes#containers-may2026)

        * Headlamp cluster add-on patch updates.

        * VPC Block CSI Driver cluster add-on patch updates.

    * [19 May 2026](/docs/containers?topic=containers-containers-relnotes#containers-may1926)

        * IBM Storage Operator cluster add-on patch updates.

        * VPC File CSI Driver cluster add-on patch updates.

    * [13 May 2026](/docs/containers?topic=containers-containers-relnotes#containers-may1326)

        * VPC Block CSI Driver cluster add-on patch updates.

        * IBM Storage Operator cluster add-on patch updates.

        * VPC File CSI Driver cluster add-on patch updates.

    * [12 May 2026](/docs/containers?topic=containers-containers-relnotes#containers-may1226)

        * Istio cluster add-on patch updates.

    * [11 May 2026](/docs/containers?topic=containers-containers-relnotes#containers-may1126)

        * CLI version 1.0.770 is available

    * [06 May 2026](/docs/containers?topic=containers-containers-relnotes#containers-may0626)

        * CLI version 1.0.768 is available

    * [05 May 2026](/docs/containers?topic=containers-containers-relnotes#containers-may0526)

        * ALB OAuth Proxy cluster add-on patch updates.

    * [04 May 2026](/docs/containers?topic=containers-containers-relnotes#containers-may0426)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [01 May 2026](/docs/containers?topic=containers-containers-relnotes#containers-may0126)

        * Ingress ALB patch updates.

* [April 2026](/docs/containers?topic=containers-containers-relnotes#containers-apr26)

    * [30 April 2026](/docs/containers?topic=containers-containers-relnotes#containers-apr3026)

        * CLI version 1.0.765 is available

        * Istio add-on patch updates.

        * Cluster autoscaler cluster add-on patch updates.

        * VPC Block CSI Driver cluster add-on patch updates.

    * [28 April 2026](/docs/containers?topic=containers-containers-relnotes#containers-apr2826)

        * CLI version 1.0.763 is available

        * Istio add-on patch updates.

    * [27 April 2026](/docs/containers?topic=containers-containers-relnotes#containers-apr2726)

        * {{site.data.keyword.containerlong_notm}} master fix packs.

        * IBM Storage Operator cluster add-on patch updates.

        * VPC File CSI Driver cluster add-on patch updates.

    * [26 April 2026](/docs/containers?topic=containers-containers-relnotes#containers-apr2626)

        * IBM Object CSI Driver cluster add-on patch updates.

    * [23 April 2026](/docs/containers?topic=containers-containers-relnotes#containers-apr2326)

        * CLI version 1.0.762 is available

        * Headlamp add-on beta is now available

    * [22 April 2026](/docs/containers?topic=containers-containers-relnotes#containers-apr2226)

        * Kubernetes version 1.31 is unsupported

        * Ingress ALB patch updates.

    * [21 April 2026](/docs/containers?topic=containers-containers-relnotes#containers-apr2126)

        * CLI version 1.0.760 is available

    * [20 April 2026](/docs/containers?topic=containers-containers-relnotes#containers-apr2026)

        * CLI version 1.0.759 is available

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [17 April 2026](/docs/containers?topic=containers-containers-relnotes#containers-apr1726)

        * {{site.data.keyword.cos_full_notm}} plug-in version 2.2.51 is available.

    * [14 April 2026](/docs/containers?topic=containers-containers-relnotes#containers-apr1426)

        * VPC Block CSI Driver cluster add-on patch updates.

        * Istio add-on version 1.25.5 reaches end of support on 15 May 2026

    * [07 April 2026](/docs/containers?topic=containers-containers-relnotes#containers-apr0726)

        * IBM Storage Operator cluster add-on patch updates.

    * [06 April 2026](/docs/containers?topic=containers-containers-relnotes#containers-apr0626)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

        * CLI version 1.0.756 is available

    * [02 April 2026](/docs/containers?topic=containers-containers-relnotes#containers-apr0226)

        * {{site.data.keyword.containerlong_notm}} master fix packs.

        * IBM Object CSI Driver cluster add-on patch updates.

* [March 2026](/docs/containers?topic=containers-containers-relnotes#containers-mar26)

    * [31 March 2026](/docs/containers?topic=containers-containers-relnotes#containers-mar3126)

        * VPC File CSI Driver cluster add-on patch updates.

    * [27 March 2026](/docs/containers?topic=containers-containers-relnotes#containers-mar2726)

        * {{site.data.keyword.cos_full_notm}} plug-in updates.

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

        * NodeLocal DNS enabled by default in version 1.35

    * [26 March 2026](/docs/containers?topic=containers-containers-relnotes#containers-mar2626)

        * ALB OAuth Proxy cluster add-on patch updates.

    * [25 March 2026](/docs/containers?topic=containers-containers-relnotes#containers-mar2526)

        * VPC Block CSI Driver cluster add-on patch updates.

    * [24 March 2026](/docs/containers?topic=containers-containers-relnotes#containers-mar2426)

        * New! Mumbai multizone region for VPC

        * Istio add-on patch updates.

        * IBM Object CSI Driver cluster add-on patch updates.

        * IBM Storage Operator cluster add-on patch updates.

        * VPC File CSI Driver cluster add-on patch updates.

        * ALB OAuth Proxy cluster add-on patch updates.

        * Cluster autoscaler cluster add-on patch updates.

    * [17 March 2026](/docs/containers?topic=containers-containers-relnotes#containers-mar1726)

        * {{site.data.keyword.containerlong_notm}} version 1.32 is deprecated.

        * {{site.data.keyword.cos_full_notm}} plug-in updates.

    * [12 March 2026](/docs/containers?topic=containers-containers-relnotes#containers-mar1226)

        * Ingress ALB patch updates.

    * [11 March 2026](/docs/containers?topic=containers-containers-relnotes#containers-mar1126)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [05 March 2026](/docs/containers?topic=containers-containers-relnotes#containers-mar0526)

        * New! {{site.data.keyword.containerlong_notm}} version 1.35.

    * [03 March 2026](/docs/containers?topic=containers-containers-relnotes#containers-mar0326)

        * ALB OAuth Proxy cluster add-on patch updates.

    * [02 March 2026](/docs/containers?topic=containers-containers-relnotes#containers-mar0226)

        * VPC File CSI Driver cluster add-on patch updates.

        * IBM Storage Operator cluster add-on patch updates.

        * Ingress ALB patch updates.

        * VPC Block CSI Driver cluster add-on patch updates.

* [February 2026](/docs/containers?topic=containers-containers-relnotes#containers-feb26)

    * [27 February 2026](/docs/containers?topic=containers-containers-relnotes#containers-feb2726)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [26 February 2026](/docs/containers?topic=containers-containers-relnotes#containers-feb2626)

        * VPC File CSI Driver cluster add-on patch updates.

        * IBM Storage Operator cluster add-on patch updates.

        * VPC Block CSI Driver cluster add-on patch updates.

    * [24 February 2026](/docs/containers?topic=containers-containers-relnotes#containers-feb2426)

        * {{site.data.keyword.cos_full_notm}} plug-in updates.

    * [23 February 2026](/docs/containers?topic=containers-containers-relnotes#containers-feb2326)

        * ALB OAuth Proxy cluster add-on patch updates.

    * [18 February 2026](/docs/containers?topic=containers-containers-relnotes#containers-feb1826)

        * {{site.data.keyword.containerlong_notm}} master fix packs.

        * Cluster autoscaler cluster add-on patch updates.

    * [16 February 2026](/docs/containers?topic=containers-containers-relnotes#containers-feb1626)

        * Ingress ALB patch updates.

        * Cluster autoscaler cluster add-on patch updates.

    * [10 February 2026](/docs/containers?topic=containers-containers-relnotes#containers-feb1026)

        * ALB OAuth Proxy cluster add-on patch updates.

        * VPC File CSI Driver cluster add-on patch updates.

        * IBM Storage Operator cluster add-on patch updates.

        * VPC Block CSI Driver cluster add-on patch updates.

    * [09 February 2026](/docs/containers?topic=containers-containers-relnotes#containers-feb0926)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [06 February 2026](/docs/containers?topic=containers-containers-relnotes#containers-feb0626)

        * {{site.data.keyword.cos_full_notm}} plug-in updates.

    * [02 February 2026](/docs/containers?topic=containers-containers-relnotes#containers-feb0226)

        * VPC Block CSI Driver cluster add-on patch updates.

* [January 2026](/docs/containers?topic=containers-containers-relnotes#containers-jan26)

    * [30 January 2026](/docs/containers?topic=containers-containers-relnotes#containers-jan3026)

        * Version 1.34 is now the default version for {{site.data.keyword.containerlong_notm}}.

    * [27 January 2026](/docs/containers?topic=containers-containers-relnotes#containers-jan2726)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [21 January 2026](/docs/containers?topic=containers-containers-relnotes#containers-jan2126)

        * {{site.data.keyword.containerlong_notm}} master fix packs.

        * VPC File CSI Driver cluster add-on patch updates.

        * IBM Storage Operator cluster add-on patch updates.

        * VPC Block CSI Driver cluster add-on patch updates.

    * [17 January 2026](/docs/containers?topic=containers-containers-relnotes#containers-jan1726)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [14 January 2026](/docs/containers?topic=containers-containers-relnotes#containers-jan1426)

        * CLI version `1.0.745` is available.

    * [13 January 2026](/docs/containers?topic=containers-containers-relnotes#containers-jan1326)

        * {{site.data.keyword.cos_full_notm}} plug-in updates.

    * [12 January 2026](/docs/containers?topic=containers-containers-relnotes#containers-jan1226)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [06 January 2026](/docs/containers?topic=containers-containers-relnotes#containers-jan0626)

        * Ingress ALB patch updates.

* [December 2025](/docs/containers?topic=containers-containers-relnotes#containers-dec25)

    * [29 December 2025](/docs/containers?topic=containers-containers-relnotes#containers-dec2925)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [16 December 2025](/docs/containers?topic=containers-containers-relnotes#containers-dec1625)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [12 December 2025](/docs/containers?topic=containers-containers-relnotes#containers-dec1225)

        * {{site.data.keyword.containerlong_notm}} master fix packs.

    * [10 December 2025](/docs/containers?topic=containers-containers-relnotes#containers-dec1025)

        * New! {{site.data.keyword.containerlong_notm}} version 1.34.

        * {{site.data.keyword.containerlong_notm}} version 1.34 Kubernetes certification

        * CoreDNS and NodeLocal DNS cache configuration changes in version 1.34 and later

    * [08 December 2025](/docs/containers?topic=containers-containers-relnotes#containers-dec0825)

        * New! Chennai multizone region for VPC

    * [04 December 2025](/docs/containers?topic=containers-containers-relnotes#containers-dec0425)

        * ALB OAuth Proxy cluster add-on patch updates.

    * [03 December 2025](/docs/containers?topic=containers-containers-relnotes#containers-dec0325)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [02 December 2025](/docs/containers?topic=containers-containers-relnotes#containers-dec0225)

        * Cluster autoscaler add-on patch updates for {{site.data.keyword.containerlong_notm}}.

        * {{site.data.keyword.cos_full_notm}} add-on patch updates.

        * Ingress ALB cluster add-on patch updates.

    * [18 November 2025](/docs/containers?topic=containers-containers-relnotes#containers-nov1825)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [17 November 2025](/docs/containers?topic=containers-containers-relnotes#containers-nov1725)

        * {{site.data.keyword.cos_full_notm}} add-on patch updates.

        * Ingress ALB cluster add-on patch updates.

    * [16 November 2025](/docs/containers?topic=containers-containers-relnotes#containers-nov1625)

        * {{site.data.keyword.containerlong_notm}} version 1.30 is unsupported.

    * [15 November 2025](/docs/containers?topic=containers-containers-relnotes#containers-nov1525)

        * {{site.data.keyword.containerlong_notm}} master fix packs.

    * [12 November 2025](/docs/containers?topic=containers-containers-relnotes#containers-nov1225)

        * {{site.data.keyword.cos_full_notm}} plug-in updates.

    * [11 November 2025](/docs/containers?topic=containers-containers-relnotes#containers-nov1125)

        * CLI version `1.0.732` is available.

        * {{site.data.keyword.block_storage_is_short}} cluster add-on patch updates.

        * VPC File CSI Driver cluster add-on patch updates.

    * [28 October 2025](/docs/containers?topic=containers-containers-relnotes#containers-oct2825)

        * The strongSwan IPSec VPN Service is deprecated

    * [27 October 2025](/docs/containers?topic=containers-containers-relnotes#containers-oct2725)

        * {{site.data.keyword.containerlong_notm}} version 1.31 is deprecated.

        * {{site.data.keyword.containerlong_notm}} version 1.30 is deprecated.

    * [23 October 2025](/docs/containers?topic=containers-containers-relnotes#containers-oct2325)

        * The Diagnostics and Debug Tool is deprecated and support ends on 20 December 2025.

    * [22 October 2025](/docs/containers?topic=containers-containers-relnotes#containers-oct2225)

        * CLI version `1.0.727` is available.

    * [21 October 2025](/docs/containers?topic=containers-containers-relnotes#containers-oct2125)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [14 October 2025](/docs/containers?topic=containers-containers-relnotes#containers-oct1425)

        * Ingress ALB cluster add-on patch updates.

    * [13 October 2025](/docs/containers?topic=containers-containers-relnotes#containers-oct1325)

        * New! General availability of the {{site.data.keyword.cos_full_notm}} cluster add-on

    * [08 October 2025](/docs/containers?topic=containers-containers-relnotes#containers-oct0825)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [07 October 2025](/docs/containers?topic=containers-containers-relnotes#containers-oct0725)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [06 October 2025](/docs/containers?topic=containers-containers-relnotes#containers-oct0625)

        * Version 1.33 is now the default version for {{site.data.keyword.containerlong_notm}}.

    * [03 October 2025](/docs/containers?topic=containers-containers-relnotes#containers-oct0325)

        * {{site.data.keyword.containerlong_notm}} master fix packs.

    * [02 October 2025](/docs/containers?topic=containers-containers-relnotes#containers-oct0225)

        * CLI version `1.0.724` is available.

* [September 2025](/docs/containers?topic=containers-containers-relnotes#containers-sep25)

    * [30 September 2025](/docs/containers?topic=containers-containers-relnotes#containers-sep3025)

        * Security Bulletin: {{site.data.keyword.containerlong_notm}} is affected by Kubernetes API server security vulnerabilities

    * [25 September 2025](/docs/containers?topic=containers-containers-relnotes#containers-sep2525)

        * CLI version `1.0.718` is available.

    * [23 September 2025](/docs/containers?topic=containers-containers-relnotes#containers-sep2325)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [22 September 2025](/docs/containers?topic=containers-containers-relnotes#containers-sep2225)

        * Cluster autoscaler add-on patch updates for {{site.data.keyword.containerlong_notm}}.

        * VPC File CSI Driver cluster add-on patch updates.

        * IBM Storage Operator cluster add-on patch updates.

    * [16 September 2025](/docs/containers?topic=containers-containers-relnotes#containers-sep1625)

        * Ingress ALB cluster add-on patch updates.

    * [09 September 2025](/docs/containers?topic=containers-containers-relnotes#containers-sep0925)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [08 September 2025](/docs/containers?topic=containers-containers-relnotes#containers-sep0825)

        * New! Version support timelines

    * [04 September 2025](/docs/containers?topic=containers-containers-relnotes#containers-sep0425)

        * CLI version `1.0.717` is available.

* [August 2025](/docs/containers?topic=containers-containers-relnotes#containers-aug25)

    * [26 August 2025](/docs/containers?topic=containers-containers-relnotes#containers-aug2625)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [22 August 2025](/docs/containers?topic=containers-containers-relnotes#containers-aug2225)

        * IBM Storage Operator cluster add-on patch updates.

        * VPC File CSI Driver cluster add-on patch updates.

        * {{site.data.keyword.containerlong_notm}} master fix packs.

    * [20 August 2025](/docs/containers?topic=containers-containers-relnotes#containers-aug2025)

        * {{site.data.keyword.cos_full_notm}} plug-in updates.

    * [19 August 2025](/docs/containers?topic=containers-containers-relnotes#containers-aug1925)

        * ALB OAuth Proxy cluster add-on patch updates.

        * Ingress ALB cluster add-on patch updates.

    * [14 August 2025](/docs/containers?topic=containers-containers-relnotes#containers-aug1425)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

        * CLI version `1.0.715` is available.

    * [12 August 2025](/docs/containers?topic=containers-containers-relnotes#containers-aug1225)

        * {{site.data.keyword.containerlong_notm}} version 1.33 Kubernetes certification

    * [08 August 2025](/docs/containers?topic=containers-containers-relnotes#containers-aug0825)

        * Trusted profiles

    * [05 August 2025](/docs/containers?topic=containers-containers-relnotes#containers-05aug25)

        * CLI version `1.0.714` is available.

        * {{site.data.keyword.cos_full_notm}} plug-in updates.

* [July 2025](/docs/containers?topic=containers-containers-relnotes#containers-jul25)

    * [31 July 2025](/docs/containers?topic=containers-containers-relnotes#containers-31july25)

        * {{site.data.keyword.containerlong_notm}} master fix packs.

        * New! {{site.data.keyword.containerlong_notm}} version 1.33.

        * {{site.data.keyword.containerlong_notm}} version 1.30 is deprecated.

        * {{site.data.keyword.containerlong_notm}} version 1.29 is unsupported.

    * [30 July 2025](/docs/containers?topic=containers-containers-relnotes#containers-30july25)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [25 July 2025](/docs/containers?topic=containers-containers-relnotes#containers-25july25)

        * Cluster autoscaler add-on patch updates for {{site.data.keyword.containerlong_notm}}.

    * [22 July 2025](/docs/containers?topic=containers-containers-relnotes#containers-22july25)

        * ALB OAuth Proxy cluster add-on patch updates.

    * [21 July 2025](/docs/containers?topic=containers-containers-relnotes#containers-21july25)

        * Ingress ALB cluster add-on patch updates.

    * [18 July 2025](/docs/containers?topic=containers-containers-relnotes#containers-18july25)

        * IBM Storage Operator cluster add-on patch updates.

        * VPC File CSI Driver cluster add-on patch updates.

        * Cluster autoscaler add-on patch updates for {{site.data.keyword.containerlong_notm}}.

    * [17 July 2025](/docs/containers?topic=containers-containers-relnotes#containers-17july25)

        * Ingress ALB cluster add-on patch updates.

    * [15 July 2025](/docs/containers?topic=containers-containers-relnotes#containers-15july25)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [14 July 2025](/docs/containers?topic=containers-containers-relnotes#containers-14july25)

        * VPC Block CSI Driver cluster add-on patch updates.

    * [01 July 2025](/docs/containers?topic=containers-containers-relnotes#containers-01july25)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [23 June 2025](/docs/containers?topic=containers-containers-relnotes#containers-june2325)

        * ALB OAuth Proxy cluster add-on patch updates.

    * [18 June 2025](/docs/containers?topic=containers-containers-relnotes#containers-june1825)

        * {{site.data.keyword.containerlong_notm}} master fix packs.

    * [17 June 2025](/docs/containers?topic=containers-containers-relnotes#containers-june1725)

        * Ingress ALB cluster add-on patch updates.

    * [16 June 2025](/docs/containers?topic=containers-containers-relnotes#containers-16june25)

        * CLI version `1.0.706` is available.

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

        * IBM Storage Operator cluster add-on patch updates.

        * VPC File CSI Driver cluster add-on patch updates.

    * [04 June 2025](/docs/containers?topic=containers-containers-relnotes#containers-04jun25)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [02 June 2025](/docs/containers?topic=containers-containers-relnotes#containers-02jun25)

        * VPC Block CSI Driver cluster add-on patch updates.

        * Ingress ALB cluster add-on patch updates.

* [May 2025](/docs/containers?topic=containers-containers-relnotes#containers-may25)

    * [30 May 2025](/docs/containers?topic=containers-containers-relnotes#containers-30may25)

        * {{site.data.keyword.containerlong_notm}} version 1.28 is unsupported.

        * Ubuntu 20 is unsupported.

    * [28 May 2025](/docs/containers?topic=containers-containers-relnotes#containers-28may25)

        * {{site.data.keyword.containerlong_notm}} master fix packs.

    * [20 May 2025](/docs/containers?topic=containers-containers-relnotes#containers-may2025)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [15 May 2025](/docs/containers?topic=containers-containers-relnotes#containers-may1525)

        * New! Montreal multizone region

    * [09 May 2025](/docs/containers?topic=containers-containers-relnotes#containers-09may25)

        * VPC Block CSI Driver cluster add-on patch updates.

    * [07 May 2025](/docs/containers?topic=containers-containers-relnotes#containers-07may25)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

        * Ingress ALB cluster add-on patch updates.

* [April 2025](/docs/containers?topic=containers-containers-relnotes#containers-apr25)

    * [30 April 2025](/docs/containers?topic=containers-containers-relnotes#containers-30april25)

        * {{site.data.keyword.containerlong_notm}} master fix packs.

    * [29 April 2025](/docs/containers?topic=containers-containers-relnotes#containers-apr2925)

        * Istio add-on patch updates.

    * [27 April 2025](/docs/containers?topic=containers-containers-relnotes#containers-27april25)

        * ALB OAuth Proxy cluster add-on patch updates.

    * [24 April 2025](/docs/containers?topic=containers-containers-relnotes#containers-24april25)

        * {{site.data.keyword.cos_full_notm}} plug-in updates.

    * [22 April 2025](/docs/containers?topic=containers-containers-relnotes#containers-22april25)

        * Cluster autoscaler add-on patch updates for {{site.data.keyword.containerlong_notm}}.

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [21 April 2025](/docs/containers?topic=containers-containers-relnotes#containers-21april25)

        * Ingress ALB cluster add-on patch updates.

    * [08 April 2025](/docs/containers?topic=containers-containers-relnotes#containers-08april25)

        * {{site.data.keyword.cos_full_notm}} plug-in updates.

    * [07 April 2025](/docs/containers?topic=containers-containers-relnotes#containers-07april25)

        * Ingress ConfigMap change log updates

    * [02 April 2025](/docs/containers?topic=containers-containers-relnotes#containers-02april25)

        * Ingress ALB cluster add-on patch updates.

    * [01 April 2025](/docs/containers?topic=containers-containers-relnotes#containers-01april25)

        * Creating Ubuntu 20 clusters or worker pools in cluster versions 1.29 - 1.31 is no longer supported.

* [March 2025](/docs/containers?topic=containers-containers-relnotes#containers-mar25)

    * [27 March 2025](/docs/containers?topic=containers-containers-relnotes#containers-27march25)

        * {{site.data.keyword.containerlong_notm}} master fix packs.

    * [25 March 2025](/docs/containers?topic=containers-containers-relnotes#containers-25march25)

        * Ingress ALB cluster add-on patch updates.

    * [24 March 2025](/docs/containers?topic=containers-containers-relnotes#containers-24march25)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [17 March 2025](/docs/containers?topic=containers-containers-relnotes#containers-17march25)

        * Ingress ALB cluster add-on patch updates.

    * [13 March 2025](/docs/containers?topic=containers-containers-relnotes#containers-13march25)

        * CLI version `1.0.687` is available.

        * ALB OAuth Proxy cluster add-on patch updates.

    * [11 March 2025](/docs/containers?topic=containers-containers-relnotes#containers-11march25)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

        * Ingress ALB cluster add-on patch updates.

    * [10 March 2025](/docs/containers?topic=containers-containers-relnotes#containers-10mar25)

        * Cluster autoscaler add-on patch updates for {{site.data.keyword.containerlong_notm}}.

        * {{site.data.keyword.cos_full_notm}} plug-in updates.

    * [05 March 2025](/docs/containers?topic=containers-containers-relnotes#containers-05march25)

        * Version 1.32 is now the default version for {{site.data.keyword.containerlong_notm}}.

        * Migrating from the Observability plug-in to {{site.data.keyword.logs_full_notm}}

    * [04 March 2025](/docs/containers?topic=containers-containers-relnotes#containers-mar0425)

        * Istio add-on patch updates.

    * [26 February 2025](/docs/containers?topic=containers-containers-relnotes#containers-26february25)

        * Ingress ALB cluster add-on patch updates.

    * [24 February 2025](/docs/containers?topic=containers-containers-relnotes#containers-feb2425)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [19 February 2025](/docs/containers?topic=containers-containers-relnotes#containers-feb1925)

        * {{site.data.keyword.filestorage_vpc_full_notm}} cluster add-on patch updates.

        * {{site.data.keyword.containerlong_notm}} master fix packs.

    * [17 February 2025](/docs/containers?topic=containers-containers-relnotes#containers-feb1725)

        * CLI version `1.0.679` is available.

        * {{site.data.keyword.block_storage_is_short}} cluster add-on patch updates.

    * [12 February 2025](/docs/containers?topic=containers-containers-relnotes#containers-feb1225)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [11 February 2025](/docs/containers?topic=containers-containers-relnotes#containers-feb1125)

        * CLI version `1.0.677` is available.

    * [10 February 2025](/docs/containers?topic=containers-containers-relnotes#containers-feb1025)

        * New! Worker node flavors with H200 GPU support are available on an allowlist basis for VPC clusters.

    * [06 February 2025](/docs/containers?topic=containers-containers-relnotes#containers-06february25)

        * Static Route cluster add-on patch updates.

* [January 2025](/docs/containers?topic=containers-containers-relnotes#containers-jan25)

    * [30 January 2025](/docs/containers?topic=containers-containers-relnotes#containers-jan3025)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [29 January 2025](/docs/containers?topic=containers-containers-relnotes#containers-jan2925)

        * New! {{site.data.keyword.containerlong_notm}} version 1.32.

    * [28 January 2025](/docs/containers?topic=containers-containers-relnotes#containers-jan2825)

        * Istio add-on patch updates.

    * [24 January 2025](/docs/containers?topic=containers-containers-relnotes#containers-jan2425)

        * {{site.data.keyword.cos_full_notm}} plug-in updates.

    * [23 January 2025](/docs/containers?topic=containers-containers-relnotes#containers-jan2325)

        * {{site.data.keyword.containerlong_notm}} master fix packs.

    * [13 January 2025](/docs/containers?topic=containers-containers-relnotes#containers-jan1325)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [08 January 2025](/docs/containers?topic=containers-containers-relnotes#containers-jan0825)

        * Ingress ALB cluster add-on patch updates.

    * [06 January 2025](/docs/containers?topic=containers-containers-relnotes#containers-jan0625)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

* [December 2024](/docs/containers?topic=containers-containers-relnotes#containers-dec24)

    * [16 December 2024](/docs/containers?topic=containers-containers-relnotes#containers-dec1624)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [11 December 2024](/docs/containers?topic=containers-containers-relnotes#containers-dec1124)

        * {{site.data.keyword.block_storage_is_short}} add-on versions `5.1.31_656` and `5.2.26_657`.

        * {{site.data.keyword.filestorage_vpc_full_notm}} cluster add-on patch updates.

        * Storage Operator cluster add-on patch update.

    * [05 December 2024](/docs/containers?topic=containers-containers-relnotes#containers-dec0524)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [04 December 2024](/docs/containers?topic=containers-containers-relnotes#containers-dec0424)

        * {{site.data.keyword.containerlong_notm}} master fix packs.

    * [03 December 2024](/docs/containers?topic=containers-containers-relnotes#containers-dec0324)

        * Istio add-on patch updates.

        * Ingress ALB cluster add-on patch updates.

    * [21 November 2024](/docs/containers?topic=containers-containers-relnotes#containers-nov2124)

        * {{site.data.keyword.cos_full_notm}} plug-in updates.

    * [20 November 2024](/docs/containers?topic=containers-containers-relnotes#containers-nov2024)

        * Ubuntu 24 is now the default operating system for {{site.data.keyword.containerlong_notm}} versions 1.29 and 1.30.

        * {{site.data.keyword.block_storage_is_short}} cluster add-on patch updates.

    * [19 November 2024](/docs/containers?topic=containers-containers-relnotes#containers-nov1924)

        * CLI version `1.0.674` is available.

    * [18 November 2024](/docs/containers?topic=containers-containers-relnotes#containers-nov1824)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [14 November 2024](/docs/containers?topic=containers-containers-relnotes#containers-nov1424)

        * Secure by default networking can now be enabled on VPC clusters that were created before 1.30.

        * CLI version `1.0.673` is available.

    * [13 November 2024](/docs/containers?topic=containers-containers-relnotes#containers-nov1324)

        * {{site.data.keyword.containerlong_notm}} master fix packs.

    * [07 November 2024](/docs/containers?topic=containers-containers-relnotes#containers-nov0724)

        * New! A new tutorial is available for {{site.data.keyword.containerlong_notm}} that covers how to migrate from a private service endpoint allowlist (PSE) to context based restrictions (CBR).

    * [05 November 2024](/docs/containers?topic=containers-containers-relnotes#containers-nov0524)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

* [October 2024](/docs/containers?topic=containers-containers-relnotes#containers-oct24)

    * [31 October 2024](/docs/containers?topic=containers-containers-relnotes#containers-oct3124)

        * ALB OAuth Proxy cluster add-on patch updates.

        * Version 1.31 is now the default version for {{site.data.keyword.containerlong_notm}}.

    * [30 October 2024](/docs/containers?topic=containers-containers-relnotes#containers-oct3024)

        * {{site.data.keyword.containerlong_notm}} master fix packs.

        * Ingress ALB updates.

    * [21 October 2024](/docs/containers?topic=containers-containers-relnotes#containers-oct2124)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs are available.

    * [17 October 2024](/docs/containers?topic=containers-containers-relnotes#containers-oct1724)

        * Ingress ALB cluster add-on patch updates.

    * [11 October 2024](/docs/containers?topic=containers-containers-relnotes#containers-oct1124)

        * Istio add-on patch update `1.22.5` has been reverted.

    * [10 October 2024](/docs/containers?topic=containers-containers-relnotes#containers-oct1024)

        * Istio add-on patch updates.

    * [09 October 2024](/docs/containers?topic=containers-containers-relnotes#containers-oct0924)

        * Ubuntu 20 for {{site.data.keyword.containerlong_notm}} clusters is deprecated and support ends on 31 May 2025.

        * {{site.data.keyword.containerlong_notm}} worker node fix packs.

    * [07 October 2024](/docs/containers?topic=containers-containers-relnotes#containers-oct0724)

        * New! The `gx3d.160x1792.8h100` worker node flavor with H100 GPU support is available for VPC clusters.

    * [03 October 2024](/docs/containers?topic=containers-containers-relnotes#containers-oct0324)

        * {{site.data.keyword.block_storage_is_short}} cluster add-on patch updates.

        * {{site.data.keyword.filestorage_vpc_full_notm}} cluster add-on patch updates.

        * Storage Operator cluster add-on patch update.

        * Static route add-on version patch update.

    * [01 October 2024](/docs/containers?topic=containers-containers-relnotes#containers-oct0124)

        * New! The {{site.data.keyword.cos_full_notm}} cluster add-on is available in Beta for allowlisted accounts.

* [September 2024](/docs/containers?topic=containers-containers-relnotes#containers-sep24)

    * [26 September 2024](/docs/containers?topic=containers-containers-relnotes#containers-sep2624)

        * {{site.data.keyword.cos_full_notm}} plug-in updates.

    * [25 September 2024](/docs/containers?topic=containers-containers-relnotes#containers-sep2524)

        * {{site.data.keyword.containerlong_notm}} master fix packs.

    * [24 September 2024](/docs/containers?topic=containers-containers-relnotes#containers-sep2424)

        * Ubuntu 24 is now available for {{site.data.keyword.containerlong_notm}} clusters.

        * {{site.data.keyword.cos_full_notm}} plug-in updates.

    * [23 September 2024](/docs/containers?topic=containers-containers-relnotes#containers-23september24)

        * Ingress ALB cluster add-on patch updates.

        * {{site.data.keyword.containerlong_notm}} worker node fix packs.

    * [20 September 2024](/docs/containers?topic=containers-containers-relnotes#containers-sep2024)

        * {{site.data.keyword.containerlong_notm}} version 1.31 Kubernetes certification

        * Istio add-on version `1.23.1` is available.

    * [18 September 2024](/docs/containers?topic=containers-containers-relnotes#containers-sep1824)

        * {{site.data.keyword.containerlong_notm}} CLI plug-in version `1.0.665` is available.

        * New! {{site.data.keyword.containerlong_notm}} version 1.31.

        * {{site.data.keyword.containerlong_notm}} version 1.28 is deprecated.

        * {{site.data.keyword.containerlong_notm}} version 1.27 is unsupported.

        * Istio add-on version `1.22.4` is available.

    * [16 September 2024](/docs/containers?topic=containers-containers-relnotes#containers-sep1624)

        * New! The {{site.data.keyword.cloud}} and Compliance Center Workload Protection integration is available for VPC clusters in the UI.

    * [12 September 2024](/docs/containers?topic=containers-containers-relnotes#containers-sep1224)

        * Ingress ALB patch updates.

    * [10 September 2024](/docs/containers?topic=containers-containers-relnotes#containers-sep1024)

        * CLI version `1.0.657` is available.

        * {{site.data.keyword.containerlong_notm}} worker node fix packs.

    * [29 August 2024](/docs/containers?topic=containers-containers-relnotes#containers-aug2924)

        * {{site.data.keyword.cos_full_notm}} plug-in updates.

    * [28 August 2024](/docs/containers?topic=containers-containers-relnotes#containers-aug2824)

        * {{site.data.keyword.containerlong_notm}} master fix packs.

    * [27 August 2024](/docs/containers?topic=containers-containers-relnotes#containers-27august24)

        * Ingress ALB cluster add-on patch updates.

    * [26 August 2024](/docs/containers?topic=containers-containers-relnotes#containers-aug2624)

        * {{site.data.keyword.filestorage_vpc_full_notm}} cluster add-on patch updates.

        * Storage Operator cluster add-on patch update.

        * {{site.data.keyword.containerlong_notm}} worker node fix packs.

    * [23 August 2024](/docs/containers?topic=containers-containers-relnotes#containers-aug2324)

        * CLI version `1.0.652` is available.

    * [22 August 2024](/docs/containers?topic=containers-containers-relnotes#containers-aug2224)

        * New audit events for cluster operations

    * [20 August 2024](/docs/containers?topic=containers-containers-relnotes#containers-aug2024)

        * Istio add-on versions `1.22.3`, `1.21.5`, and `1.20.8` are available.

* [July 2024](/docs/containers?topic=containers-containers-relnotes#containers-jul24)

    * [31 July 2024](/docs/containers?topic=containers-containers-relnotes#containers-july3124)

        * {{site.data.keyword.containerlong_notm}} master fix packs.

        * {{site.data.keyword.cos_full_notm}} plug-in updates.

    * [29 July 2024](/docs/containers?topic=containers-containers-relnotes#containers-july2924)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs.

    * [17 July 2024](/docs/containers?topic=containers-containers-relnotes#containers-july1724)

        * {{site.data.keyword.cos_full_notm}} plug-in updates.

        * {{site.data.keyword.containerlong_notm}} CLI version `1.0.640` is available.

    * [15 July 2024](/docs/containers?topic=containers-containers-relnotes#containers-july1524)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs.

        * {{site.data.keyword.block_storage_is_short}} cluster add-on patch updates.

        * {{site.data.keyword.filestorage_vpc_full_notm}} cluster add-on patch updates.

        * Storage Operator cluster add-on patch update.

        * Cluster autoscaler add-on patch updates for {{site.data.keyword.containerlong_notm}}.

    * [12 July 2024](/docs/containers?topic=containers-containers-relnotes#containers-july1224)

        * {{site.data.keyword.containerlong_notm}} CLI version `1.0.638` is available.

    * [11 July 2024](/docs/containers?topic=containers-containers-relnotes#containers-july1124)

        * Ingress ALB updates are available for {{site.data.keyword.containerlong_notm}}.

    * [10 July 2024](/docs/containers?topic=containers-containers-relnotes#containers-july1024)

        * {{site.data.keyword.containerlong_notm}} CLI version `1.0.635` is available.

    * [9 July 2024](/docs/containers?topic=containers-containers-relnotes#containers-july924)

        * {{site.data.keyword.containerlong_notm}} CLI version `1.0.632` is available.

        * {{site.data.keyword.containerlong_notm}} worker node fix packs.

    * [3 July 2024](/docs/containers?topic=containers-containers-relnotes#containers-july324)

        * {{site.data.keyword.filestorage_vpc_full_notm}} add-on version 2.0 is available in Beta.

* [June 2024](/docs/containers?topic=containers-containers-relnotes#containers-jun24)

    * [24 June 2024](/docs/containers?topic=containers-containers-relnotes#containers-june2424)

        * Version 1.30 is the default version for {{site.data.keyword.containerlong_notm}}.

        * Ubuntu 24 in Beta

        * Storage optimized flavors for {{site.data.keyword.containerlong_notm}} VPC clusters

        * {{site.data.keyword.containerlong_notm}} CLI version `1.0.630` is available.

    * [21 June 2024](/docs/containers?topic=containers-containers-relnotes#containers-june2124)

        * Cluster autoscaler add-on patch updates for {{site.data.keyword.containerlong_notm}}.

        * {{site.data.keyword.block_storage_is_short}} add-on patch updates.

        * {{site.data.keyword.filestorage_vpc_full_notm}} add-on patch updates.

    * [20 June 2024](/docs/containers?topic=containers-containers-relnotes#containers-june2024)

        * Cluster autoscaler add-on patch update for {{site.data.keyword.containerlong_notm}}.

        * Ingress ALB updates are available for {{site.data.keyword.containerlong_notm}}.

        * Istio add-on versions `1.22.1` is available.

    * [19 June 2024](/docs/containers?topic=containers-containers-relnotes#containers-june1924)

        * {{site.data.keyword.containerlong_notm}} master and worker node fix packs.

        * Istio add-on versions `1.21.3` and `1.20.7` are available.

    * [17 June 2024](/docs/containers?topic=containers-containers-relnotes#containers-june1724)

        * {{site.data.keyword.containerlong_notm}} CLI version `1.0.628` is available.

    * [5 June 2024](/docs/containers?topic=containers-containers-relnotes#containers-june0524)

        * {{site.data.keyword.cos_full_notm}} plug-in version `2.2.26`.

    * [4 June 2024](/docs/containers?topic=containers-containers-relnotes#containers-june0424)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs.

        * ALB OAuth Proxy add-on patch updates.

    * [3 June 2024](/docs/containers?topic=containers-containers-relnotes#containers-june0324)

        * {{site.data.keyword.containerlong_notm}} version 1.26 is no longer supported.

* [May 2024](/docs/containers?topic=containers-containers-relnotes#containers-may24)

    * [30 May 2024](/docs/containers?topic=containers-containers-relnotes#containers-may3024)

        * Ingress ALB updates are available for {{site.data.keyword.containerlong_notm}}.

    * [29 May 2024](/docs/containers?topic=containers-containers-relnotes#containers-may2924)

        * New! {{site.data.keyword.containerlong_notm}} version 1.30.

        * {{site.data.keyword.containerlong_notm}} version 1.30 Kubernetes certification

        * Important networking changes for {{site.data.keyword.containerlong_notm}} VPC clusters created at version 1.30.

        * Important changes to the default cluster provisioning behavior for new VPC clusters beginning with version 1.30.

        * Managing outbound traffic protection in new version 1.30 VPC clusters.

        * {{site.data.keyword.containerlong_notm}} version 1.27 is deprecated.

        * {{site.data.keyword.containerlong_notm}} master fix packs.

    * [23 May 2024](/docs/containers?topic=containers-containers-relnotes#containers-may2324)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs.

    * [10 May 2024](/docs/containers?topic=containers-containers-relnotes#containers-may1024)

        * {{site.data.keyword.block_storage_is_short}} add-on patch update.

        * {{site.data.keyword.filestorage_vpc_full_notm}} add-on patch update.

        * Istio add-on version `1.19` is no longer supported.

    * [08 May 2024](/docs/containers?topic=containers-containers-relnotes#containers-may0824)

        * Istio add-on versions `1.21.2` and `1.20.6` are available.

        * ALB OAuth Proxy add-on patch updates.

    * [07 May 2024](/docs/containers?topic=containers-containers-relnotes#containers-may0724)

        * {{site.data.keyword.containerlong_notm}} worker node fix packs.

    * [05 May 2024](/docs/containers?topic=containers-containers-relnotes#containers-may0524)

        * {{site.data.keyword.containerlong_notm}} cluster autoscaler add-on patch updates.

    * [02 May 2024](/docs/containers?topic=containers-containers-relnotes#containers-may0224)

        * {{site.data.keyword.containerlong_notm}} CLI version `1.0.618` is available.

* [April 2024](/docs/containers?topic=containers-containers-relnotes#containers-apr24)

    * [29 April 2024](/docs/containers?topic=containers-containers-relnotes#containers-apr2924)

        * Ingress ConfigMap update

    * [24 April 2024](/docs/containers?topic=containers-containers-relnotes#containers-apr2424)

        * {{site.data.keyword.containerlong_notm}} master and worker node fix packs.

        * Istio add-on versions `1.21.1`, `1.20.5`, and `1.19.9` are available.

        * {{site.data.keyword.cos_full_notm}} plug-in version `2.2.25`.

        * {{site.data.keyword.containerlong_notm}} CLI version `1.0.617` is available.

    * [18 April 2024](/docs/containers?topic=containers-containers-relnotes#containers-apr1824)

        * {{site.data.keyword.containerlong_notm}} CLI version `1.0.613` is available.

    * [09 April 2024](/docs/containers?topic=containers-containers-relnotes#containers-apr0924)

        * Worker node fix packs are available for {{site.data.keyword.containerlong_notm}}.

    * [03 April 2024](/docs/containers?topic=containers-containers-relnotes#containers-apr0324)

        * Istio add-on patch updates.

        * ALB OAuth Proxy add-on patch updates.

        * {{site.data.keyword.containerlong_notm}} cluster autoscaler add-on patch updates.

        * Version 1.0.9 of the cluster autoscaler add-on is deprecated with an end of support date of 30 April 2024.

        * ALB OAuth Proxy cluster add-on patch updates.

* [March 2024](/docs/containers?topic=containers-containers-relnotes#containers-mar24)

    * [27 March 2024](/docs/containers?topic=containers-containers-relnotes#containers-mar2724)

        * Master patch updates for {{site.data.keyword.containerlong_notm}} clusters. Master patches are applied automatically over the course of several days. You can choose to use the [`ibmcloud ks cluster master update`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-update-cli) command yourself without waiting for the update automation to apply the patch. Review the change logs for your cluster version.

    * [25 March 2024](/docs/containers?topic=containers-containers-relnotes#containers-mar2524)

        * Worker node fix packs are available for {{site.data.keyword.containerlong_notm}}.

        * New! NVIDIA L40 GPU support. You can now create VPC clusters with worker nodes which have NVIDIA L40 GPUs.

    * [18 March 2024](/docs/containers?topic=containers-containers-relnotes#containers-mar1824)

        * Ingress ALB updates are available for {{site.data.keyword.containerlong_notm}}.

    * [15 March 2024](/docs/containers?topic=containers-containers-relnotes#containers-mar1524)

        * Worker node fix packs are available for {{site.data.keyword.containerlong_notm}}.

        * Version 1.29 is the default version for {{site.data.keyword.containerlong_notm}}.

    * [08 March 2024](/docs/containers?topic=containers-containers-relnotes#containers-mar0824)

        * {{site.data.keyword.block_storage_is_short}} add-on patch updates.

        * {{site.data.keyword.filestorage_vpc_full_notm}} add-on patch update.

    * [06 March 2024](/docs/containers?topic=containers-containers-relnotes#containers-mar0624)

        * Istio add-on versions `1.20.3` and `1.19.7` are available.

        * CLI version `1.0.601` is available.

* [February 2024](/docs/containers?topic=containers-containers-relnotes#containers-feb24)

    * [28 February 2024](/docs/containers?topic=containers-containers-relnotes#containers-feb2824)

        * {{site.data.keyword.containerlong_notm}} cluster autoscaler version 1.2.1 is available.

        * Master patch updates for {{site.data.keyword.containerlong_notm}} clusters. Master patches are applied automatically over the course of several days. You can choose to use the [`ibmcloud ks cluster master update`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-update-cli) command yourself without waiting for the update automation to apply the patch. Review the change logs for your cluster version.

    * [27 February 2024](/docs/containers?topic=containers-containers-relnotes#containers-feb2724)

        * Worker node fix packs are available for {{site.data.keyword.containerlong_notm}}.

        * CLI version `1.0.597` is available.

    * [26 February 2024](/docs/containers?topic=containers-containers-relnotes#containers-feb2624)

        * New! NVIDIA L4 GPU support. You can now create VPC clusters with worker nodes which have NVIDIA L4 GPUs.

        * Ingress ALB patch updates `1.9.4_6376_iks`, `1.8.4_6375_iks`, and `1.6.4_6374_iks` for {{site.data.keyword.containerlong_notm}}.

        * New worker node flavors are available with L4 GPUs.

    * [22 February 2024](/docs/containers?topic=containers-containers-relnotes#containers-feb2224)

        * {{site.data.keyword.cos_full_notm}} plug-in version `2.2.24`.

    * [21 February 2024](/docs/containers?topic=containers-containers-relnotes#containers-feb2124)

        * Kubernetes version 1.29 certification

        * {{site.data.keyword.containerlong_notm}} cluster autoscaler add-on patch updates `1.0.9_377` and `1.2.0_365`.

    * [19 February 2024](/docs/containers?topic=containers-containers-relnotes#containers-feb1924)

        * Ingress ALB versions `1.9.4_6359_iks` and `1.8.4_6363_iks` are available for {{site.data.keyword.containerlong_notm}}.

    * [16 February 2024](/docs/containers?topic=containers-containers-relnotes#containers-feb1624)

        * {{site.data.keyword.containerlong_notm}} cluster autoscaler add-on patch update `1.1.0_362`.

    * [14 February 2024](/docs/containers?topic=containers-containers-relnotes#containers-feb1424)

        * New! {{site.data.keyword.containerlong_notm}} version 1.29.

        * Master fix pack `1.29.1_1524` and worker node fix pack `1.29.1_1525`.

        * Starting with {{site.data.keyword.containerlong_notm}} version 1.29, Calico components run in the `calico-system` namespace and the Tigera operator components run in the `tigera-operator` namespace.

        * {{site.data.keyword.containerlong_notm}} version 1.26 is deprecated.

    * [13 February 2024](/docs/containers?topic=containers-containers-relnotes#containers-feb1324)

        * Worker node fix packs are available for {{site.data.keyword.containerlong_notm}}.

        * Ingress ALB versions `1.9.4_6346_iks`, `1.8.4_6345_iks`, `1.6.4_6344_iks` are available for {{site.data.keyword.containerlong_notm}}.


## Container tutorials
{: #sitemap_container_tutorials}


[Create a VPC cluster with the CLI (recommended)](/docs/containers?topic=containers-vpc_ks_tutorial#vpc_ks_tutorial)

* [Audience](/docs/containers?topic=containers-vpc_ks_tutorial#vpc_ks_audience)

* [Objectives](/docs/containers?topic=containers-vpc_ks_tutorial#vpc_ks_objectives)

* [What you'll get](/docs/containers?topic=containers-vpc_ks_tutorial#vpc_rh_get)

* [Prerequisites](/docs/containers?topic=containers-vpc_ks_tutorial#vpc_ks_prereqs)

* [Create a cluster in VPC](/docs/containers?topic=containers-vpc_ks_tutorial#vpc_ks_create_vpc_cluster)

* [Deploy a privately available app](/docs/containers?topic=containers-vpc_ks_tutorial#vpc_ks_app)

* [Set up a Load Balancer for VPC to expose your app publicly](/docs/containers?topic=containers-vpc_ks_tutorial#vpc_ks_vpc_lb)

* [What's next?](/docs/containers?topic=containers-vpc_ks_tutorial#vpc_ks_next)

[Isolating apps with network policies on Classic](/docs/containers?topic=containers-policy_tutorial#policy_tutorial)

* [Objectives](/docs/containers?topic=containers-policy_tutorial#policies_objectives)

* [Audience](/docs/containers?topic=containers-policy_tutorial#policies_audience)

* [Prerequisites](/docs/containers?topic=containers-policy_tutorial#policies_prereqs)

* [Deploy an app and expose it by using an NLB](/docs/containers?topic=containers-policy_tutorial#lesson1)

* [Block all incoming traffic to all node ports](/docs/containers?topic=containers-policy_tutorial#lesson2)

* [Allow incoming traffic from a specific IP to the NLB](/docs/containers?topic=containers-policy_tutorial#lesson3)

* [Deny incoming traffic from specific IPs to the NLB](/docs/containers?topic=containers-policy_tutorial#lesson4)

* [Logging blocked traffic from specific IPs to the NLB](/docs/containers?topic=containers-policy_tutorial#lesson5)

* [What's next?](/docs/containers?topic=containers-policy_tutorial#whats_next)

[Tutorials library for Kubernetes Service](https://cloud.ibm.com/docs?tab=tutorials&tags=containers&page=1&pageSize=20){: external}


## Classic to VPC migration tutorials
{: #sitemap_classic_to_vpc_migration_tutorials}


[Migration wizard quickstart guide](/docs/containers?topic=containers-vpc-migrate-quickstart#vpc-migrate-quickstart)

* [Before you begin](/docs/containers?topic=containers-vpc-migrate-quickstart#vpc-migrate-quickstart-prereqs)

* [Step 1: Open the migration wizard](/docs/containers?topic=containers-vpc-migrate-quickstart#vpc-migrate-quickstart-open)

    * [Open the wizard from the Migration hub](/docs/containers?topic=containers-vpc-migrate-quickstart#vpc-migrate-quickstart-hub)

    * [Open the wizard from the Containers page](/docs/containers?topic=containers-vpc-migrate-quickstart#vpc-migrate-quickstart-containers)

* [Step 2: Follow the migration wizard](/docs/containers?topic=containers-vpc-migrate-quickstart#vpc-migrate-quickstart-wizard)

* [Next steps](/docs/containers?topic=containers-vpc-migrate-quickstart#vpc-migrate-quickstart-next)


## Prepare to create clusters
{: #sitemap_prepare_to_create_clusters}


[Preparing your account to create clusters](/docs/containers?topic=containers-clusters#clusters)

* [Create or upgrade your account](/docs/containers?topic=containers-clusters#prepare-create-account)

* [Set user permissions](/docs/containers?topic=containers-clusters#prepare-verify-permissions)

* [Optional: Create a trusted profile](/docs/containers?topic=containers-clusters#prepare-trusted-profile)

* [Plan your resource groups](/docs/containers?topic=containers-clusters#prepare-resource-groups)

* [Cluster-specific account setup](/docs/containers?topic=containers-clusters#prepare-cluster-account)

* [Next steps](/docs/containers?topic=containers-clusters#next-steps)


### IAM roles and access
{: #sitemap_iam_roles_and_access}


[IAM roles and actions](/docs/containers?topic=containers-iam-platform-access-roles#iam-platform-access-roles)

* [Kubernetes Service](/docs/containers?topic=containers-iam-platform-access-roles#iam-platform-access-roles-include-containers-kubernetes-roles)

* [Permissions to create a cluster](/docs/containers?topic=containers-iam-platform-access-roles#cluster-create-permissions)

* [Example custom IAM roles](/docs/containers?topic=containers-iam-platform-access-roles#example-iam)

* [Classic infrastructure roles](/docs/containers?topic=containers-iam-platform-access-roles#classic-roles)

    * [Required classic infrastructure permissions](/docs/containers?topic=containers-iam-platform-access-roles#required-classic-rbac)

    * [Suggested classic infrastructure permissions](/docs/containers?topic=containers-iam-platform-access-roles#classic-rbac-suggested)


## Set up your tools
{: #sitemap_set_up_your_tools}


[Installing the CLI](/docs/containers?topic=containers-cli-install#cli-install)

* [Understanding the CLI tools](/docs/containers?topic=containers-cli-install#cli-understand)

* [Running the installation command](/docs/containers?topic=containers-cli-install#cli-install-include-step1-install-idt)

* [Verifying the installation](/docs/containers?topic=containers-cli-install#cli-install-include-step2-verify-idt)

* [Installing CLI plug-ins and tools](/docs/containers?topic=containers-cli-install#cli-install-include-step3-install-idt-manually)

* [Install the Kubernetes CLI](/docs/containers?topic=containers-cli-install#install-kubectl-cli)

[Updating the CLI](/docs/containers?topic=containers-cli-update#cli-update)

* [Updating the {{site.data.keyword.cloud_notm}} CLI](/docs/containers?topic=containers-cli-update#cli-update-include-update-ibmcloud-cli)

* [Updating installed plug-ins](/docs/containers?topic=containers-cli-update#cli-update-include-cli-update-plugin)

[Uninstalling the stand-alone {{site.data.keyword.cloud_notm}} CLI](/docs/containers?topic=containers-uninstall-ibmcloud-cli#uninstall-ibmcloud-cli)

* [Uninstalling on Windows](/docs/containers?topic=containers-uninstall-ibmcloud-cli#uninstall-cli-windows)

* [Uninstalling on Linux and macOS](/docs/containers?topic=containers-uninstall-ibmcloud-cli#uninstall-cli-linux-macos)

[Setting up the API](/docs/containers?topic=containers-cs_api_install#cs_api_install)

* [About the API](/docs/containers?topic=containers-cs_api_install#api_about)

* [Automating cluster deployments with the API](/docs/containers?topic=containers-cs_api_install#cs_api)

* [Working with your cluster by using the Kubernetes API](/docs/containers?topic=containers-cs_api_install#kube_api)

* [Refreshing IAM access tokens with the API](/docs/containers?topic=containers-cs_api_install#cs_api_refresh)


## Create clusters
{: #sitemap_create_clusters}


[Creating VPC clusters (recommended)](/docs/containers?topic=containers-cluster-create-vpc-gen2#cluster-create-vpc-gen2)

* [Prerequisites and notes](/docs/containers?topic=containers-cluster-create-vpc-gen2#cluster-create-vpc-prereq)

* [Creating a VPC cluster in the console](/docs/containers?topic=containers-cluster-create-vpc-gen2&interface=ui#clusters_vpcg2_ui)

* [Creating VPC clusters from the CLI](/docs/containers?topic=containers-cluster-create-vpc-gen2&interface=cli#cluster_vpcg2_cli)

* [Example commands to create VPC clusters](/docs/containers?topic=containers-cluster-create-vpc-gen2&interface=cli#cluster_create_vpc)

* [Creating a VPC cluster with Terraform](/docs/containers?topic=containers-cluster-create-vpc-gen2&interface=terraform#cluster_vpcg2_tf)

* [Next steps for VPC clusters](/docs/containers?topic=containers-cluster-create-vpc-gen2&interface=terraform#cluster-create-vpc-next-steps)

[Creating clusters on dedicated hosts for VPC](/docs/containers?topic=containers-cluster-create-dedicated-hosts#cluster-create-dedicated-hosts)

[Creating classic clusters](/docs/containers?topic=containers-cluster-create-classic#cluster-create-classic)

* [Prerequisites](/docs/containers?topic=containers-cluster-create-classic#classic-cluster-prereqs)

* [Creating a classic cluster in the console](/docs/containers?topic=containers-cluster-create-classic&interface=ui#clusters_ui)

* [Creating a classic cluster in the CLI](/docs/containers?topic=containers-cluster-create-classic&interface=cli#clusters_cli_steps)

* [Example commands to create classic clusters](/docs/containers?topic=containers-cluster-create-classic&interface=cli#cluster_create_classic)

* [Creating a single-zone classic cluster with Terraform](/docs/containers?topic=containers-cluster-create-classic&interface=terraform#cluster_classic_tf)

* [Next steps for Classic clusters](/docs/containers?topic=containers-cluster-create-classic&interface=terraform#cluster-create-classic-next-steps)


## Access clusters
{: #sitemap_access_clusters}


[Accessing clusters](/docs/containers?topic=containers-access_cluster#access_cluster)

* [Before you begin](/docs/containers?topic=containers-access_cluster#access-prereqs)

* [Choosing an access method](/docs/containers?topic=containers-access_cluster#access-method-choose)

[Accessing clusters through the public cloud service endpoint](/docs/containers?topic=containers-cluster-access-public#cluster-access-public)

* [Before you begin](/docs/containers?topic=containers-cluster-access-public#access-public-prereqs)

* [Connecting from the CLI](/docs/containers?topic=containers-cluster-access-public#access-public-cli)

* [Connecting to the Headlamp dashboard](/docs/containers?topic=containers-cluster-access-public#access-public-dashboard)

    * [Legacy: Connecting with kubectl proxy](/docs/containers?topic=containers-cluster-access-public#access-public-dashboard-legacy)

* [Connecting with an API key](/docs/containers?topic=containers-cluster-access-public#access-public-cli-apikey)

[Accessing VPC clusters through the private cloud service endpoint](/docs/containers?topic=containers-cluster-access-private-vpc#cluster-access-private-vpc)

* [Before you begin](/docs/containers?topic=containers-cluster-access-private-vpc#access-private-vpc-prereqs)

* [Accessing a private VPC cluster from the CLI](/docs/containers?topic=containers-cluster-access-private-vpc#access-private-vpc-cli)

* [Accessing through the Virtual Private Endpoint (VPE) gateway](/docs/containers?topic=containers-cluster-access-private-vpc#access-private-vpc-vpe)

[Accessing VPC clusters through the Virtual Private Endpoint gateway](/docs/containers?topic=containers-cluster-access-vpe#cluster-access-vpe)

* [Before you begin](/docs/containers?topic=containers-cluster-access-vpe#cluster-access-vpe-prereqs)

* [Accessing a VPC cluster through the VPE gateway](/docs/containers?topic=containers-cluster-access-vpe#cluster-access-vpe-steps)

    * [Protecting clusters using context based restrictions](/docs/containers?topic=containers-cluster-access-vpe#protect-service-endpoints-with-cbr)

* [Creating additional VPE gateways in other VPCs and accounts](/docs/containers?topic=containers-cluster-access-vpe#vpc_cluster_new_vpe_access)

    * [Example: Target account commands](/docs/containers?topic=containers-cluster-access-vpe#vpc_cluster_new_vpe_target_example)

    * [Example: Source account commands](/docs/containers?topic=containers-cluster-access-vpe#vpc_cluster_new_vpe_source_example)

[Accessing Classic clusters through the private cloud service endpoint](/docs/containers?topic=containers-access-private-classic#access-private-classic)

* [Before you begin](/docs/containers?topic=containers-access-private-classic#access-private-classic-prereqs)

* [Exposing the master endpoint through a private NLB](/docs/containers?topic=containers-access-private-classic#access-private-classic-nlb)

[Accessing clusters from automation tools](/docs/containers?topic=containers-cluster-access-automation#cluster-access-automation)

* [Using an API key to log in](/docs/containers?topic=containers-cluster-access-automation#access-api-key)

* [Using a service ID to log in](/docs/containers?topic=containers-cluster-access-automation#access-service-id)

    * [Protecting clusters using context based restrictions](/docs/containers?topic=containers-cluster-access-automation#protect-service-endpoints-with-cbr)

[Accessing the cluster master with admission controllers and webhooks](/docs/containers?topic=containers-access_webhooks#access_webhooks)

* [What are the default admission controllers in my cluster?](/docs/containers?topic=containers-access_webhooks#access_webhooks-default-controllers)

* [Can I create my own admission controllers?](/docs/containers?topic=containers-access_webhooks#access_webhooks_create_controllers)

* [What are the best practices for using webhooks?](/docs/containers?topic=containers-access_webhooks#webhook-best-practice)

* [What other types of apps use admission controllers?](/docs/containers?topic=containers-access_webhooks#access_webhooks-app-use-controllers)

    * [Setting up admission controller webhooks](/docs/containers?topic=containers-access_webhooks#configure-webhooks-122)

* [I need help with a broken webhook. What can I do?](/docs/containers?topic=containers-access_webhooks#access_webhooks-help)

[Accessing private clusters](/docs/containers?topic=containers-cluster-access-wireguard#cluster-access-wireguard)

[Assigning cluster access by using Terraform for {{site.data.keyword.containerlong_notm}}](/docs/containers?topic=containers-terraform-setup#terraform-setup)

* [Creating a {{site.data.keyword.containershort}} cluster by using Terraform](/docs/containers?topic=containers-terraform-setup#terraform-cluster-create)

* [Assigning IAM user access to {{site.data.keyword.containershort}} clusters](/docs/containers?topic=containers-terraform-setup#terraform-cluster-IAM)


## Manage clusters
{: #sitemap_manage_clusters}



### Updating clusters and worker nodes
{: #sitemap_updating_clusters_and_worker_nodes}


[Updating clusters, worker nodes, and cluster components](/docs/containers?topic=containers-update#update)

* [Update checklist](/docs/containers?topic=containers-update#update-checklist)

* [Other update tasks](/docs/containers?topic=containers-update#update-other-tasks)

* [Troubleshooting update problems](/docs/containers?topic=containers-update#update-troubleshooting)

* [Next steps](/docs/containers?topic=containers-update#update-next-steps)

* [Related links](/docs/containers?topic=containers-update#update-related-links)

[Checking your cluster version, operating system, and Kubernetes server version](/docs/containers?topic=containers-flavor-os-check#flavor-os-check)

* [Checking your cluster master version, worker node version, and worker node operating system in the console](/docs/containers?topic=containers-flavor-os-check&interface=ui#cluster-version-ui)

* [Checking your cluster master version in the CLI](/docs/containers?topic=containers-flavor-os-check&interface=cli#cluster-version-cli)

* [Checking your worker node version in the CLI](/docs/containers?topic=containers-flavor-os-check&interface=cli#worker-version-cli)

* [Checking a cluster's Kubernetes server version in the CLI](/docs/containers?topic=containers-flavor-os-check&interface=cli#kube-version-check)

* [Checking your worker node operating system in the CLI](/docs/containers?topic=containers-flavor-os-check&interface=cli#worker-os-check)

* [Next steps](/docs/containers?topic=containers-flavor-os-check&interface=cli#flavor-os-check-next)

[Preparing to update your cluster](/docs/containers?topic=containers-update-prepare#update-prepare)

* [Before you begin](/docs/containers?topic=containers-update-prepare#update-prepare-permissions)

* [Reviewing version changes and backing up](/docs/containers?topic=containers-update-prepare#update-prepare-steps)

* [Checking add-ons](/docs/containers?topic=containers-update-prepare#update-prepare-addons)

* [Checking plug-ins](/docs/containers?topic=containers-update-prepare#update-prepare-plugins)

* [Next steps](/docs/containers?topic=containers-update-prepare#update-prepare-next)

* [Related links](/docs/containers?topic=containers-update-prepare#update-prepare-related)

[Updating the cluster master](/docs/containers?topic=containers-update-master#update-master)

* [How master updates work](/docs/containers?topic=containers-update-master#master-update-faq)

* [Steps to update the cluster master](/docs/containers?topic=containers-update-master#master-steps)

* [Next steps](/docs/containers?topic=containers-update-master#update-master-next)

* [Related links](/docs/containers?topic=containers-update-master#update-master-related)

[Updating VPC worker nodes](/docs/containers?topic=containers-update-workers-vpc#update-workers-vpc)

* [How VPC worker node updates work](/docs/containers?topic=containers-update-workers-vpc#vpc-worker-faq)

* [Prerequisites](/docs/containers?topic=containers-update-workers-vpc#vpc-worker-prereqs)

* [Updating VPC worker nodes in the CLI](/docs/containers?topic=containers-update-workers-vpc&interface=cli#vpc-worker-cli)

* [Updating VPC worker nodes in the console](/docs/containers?topic=containers-update-workers-vpc&interface=ui#vpc-worker-ui)

* [Next steps](/docs/containers?topic=containers-update-workers-vpc&interface=ui#vpc-worker-next-steps)

* [Related links](/docs/containers?topic=containers-update-workers-vpc&interface=ui#vpc-worker-related)

[Updating classic worker nodes](/docs/containers?topic=containers-update-workers-classic#update-workers-classic)

* [How classic worker node updates work](/docs/containers?topic=containers-update-workers-classic#classic-worker-faq)

* [Prerequisites](/docs/containers?topic=containers-update-workers-classic#worker-up-prereqs)

* [Updating classic worker nodes in the CLI with a ConfigMap](/docs/containers?topic=containers-update-workers-classic&interface=cli#worker-up-configmap)

* [Updating classic worker nodes in the console](/docs/containers?topic=containers-update-workers-classic&interface=ui#worker-up-console)

* [Next steps](/docs/containers?topic=containers-update-workers-classic&interface=ui#classic-worker-next-steps)

* [Related links](/docs/containers?topic=containers-update-workers-classic&interface=ui#classic-worker-related)

[Updating cluster components and managed add-ons](/docs/containers?topic=containers-update-components#update-components)

* [Understanding cluster components](/docs/containers?topic=containers-update-components#components)

* [Managing automatic updates for Fluentd](/docs/containers?topic=containers-update-components#logging-up)

* [Managing automatic updates for Ingress ALBs](/docs/containers?topic=containers-update-components#alb)

* [Updating managed add-ons](/docs/containers?topic=containers-update-components#addons-update)

* [Next steps](/docs/containers?topic=containers-update-components#update-components-next)

* [Related links](/docs/containers?topic=containers-update-components#update-components-related)


### Adding worker nodes
{: #sitemap_adding_worker_nodes}


[Adding worker nodes to VPC clusters](/docs/containers?topic=containers-add-workers-vpc#add-workers-vpc)

* [Resizing a worker pool](/docs/containers?topic=containers-add-workers-vpc#resize-pool-vpc)

* [Creating a new worker pool](/docs/containers?topic=containers-add-workers-vpc#vpc_add_pool)

* [Adding a zone to a worker pool](/docs/containers?topic=containers-add-workers-vpc#vpc_add_zone)

[Adding worker nodes to Classic clusters](/docs/containers?topic=containers-add-workers-classic#add-workers-classic)

* [Creating a new worker pool](/docs/containers?topic=containers-add-workers-classic#add_pool)

* [Resizing a worker pool](/docs/containers?topic=containers-add-workers-classic#resize-pool)

* [Adding a zone to a worker pool](/docs/containers?topic=containers-add-workers-classic#add_zone)


### Managing worker pools
{: #sitemap_managing_worker_pools}


[Updating flavors (machine types)](/docs/containers?topic=containers-update-flavors#update-flavors)

* [Before you begin](/docs/containers?topic=containers-update-flavors#machine-type-prereqs)

* [Updating the flavor](/docs/containers?topic=containers-update-flavors#machine-type-steps)

* [Next steps](/docs/containers?topic=containers-update-flavors#update-flavors-next)

* [Related links](/docs/containers?topic=containers-update-flavors#update-flavors-related)

[How worker pools are scaled down](/docs/containers?topic=containers-worker-scaledown-logic#worker-scaledown-logic)

* [Related links](/docs/containers?topic=containers-worker-scaledown-logic#worker-scaledown-related)


### Migrating worker node operating systems
{: #sitemap_migrating_worker_node_operating_systems}


[Migrating to a new Ubuntu version](/docs/containers?topic=containers-ubuntu-migrate#ubuntu-migrate)

* [Default operating system by cluster version](/docs/containers?topic=containers-ubuntu-migrate#ubuntu-default)

* [Ubuntu 24 limitations](/docs/containers?topic=containers-ubuntu-migrate#ubuntu-24-lim)

* [Migration steps](/docs/containers?topic=containers-ubuntu-migrate#ubuntu-migrate-steps)


### Managing worker node hosts
{: #sitemap_managing_worker_node_hosts}


[Creating and managing dedicated hosts on VPC infrastructure](/docs/containers?topic=containers-dedicated-hosts#dedicated-hosts)

* [Setting up dedicated hosts in the CLI](/docs/containers?topic=containers-dedicated-hosts#setup-dedicated-host-cli)

* [Removing worker nodes from a dedicated host in the CLI](/docs/containers?topic=containers-dedicated-hosts#remove-worker-nodes-cli)

* [Removing dedicated hosts in the CLI](/docs/containers?topic=containers-dedicated-hosts#remove-dedicated-hosts-cli)

* [Removing dedicated hosts pools in the CLI](/docs/containers?topic=containers-dedicated-hosts#remove-dedicated-host-pool-cli)

[Preparing IBM Cloud host maintenance updates security enhancements](/docs/containers?topic=containers-host-maintenance#host-maintenance)

* [Identifying your affected workers](/docs/containers?topic=containers-host-maintenance#worker-maintenance-list)

* [Actions to take before the maintenance period](/docs/containers?topic=containers-host-maintenance#worker-maintenance-actions)

    * [Workers in Classic clusters](/docs/containers?topic=containers-host-maintenance#worker-maintenance-classic)

    * [Workers in VPC clusters](/docs/containers?topic=containers-host-maintenance#worker-maintenance-vpc)


### Managing worker node resources
{: #sitemap_managing_worker_node_resources}


[Tagging and labeling clusters and services](/docs/containers?topic=containers-worker-tag-label#worker-tag-label)

* [Finding {{site.data.keyword.BluSoftlayer_notm}} resources with service tags from a specific cluster](/docs/containers?topic=containers-worker-tag-label#finding-services-tags)

* [Manually adding user tags to clusters in the console](/docs/containers?topic=containers-worker-tag-label&interface=ui#add-tags-console)

* [Manually adding user tags to clusters by using the CLI](/docs/containers?topic=containers-worker-tag-label&interface=cli#add-tags-cli)

* [Manually adding labels to existing worker pools](/docs/containers?topic=containers-worker-tag-label&interface=cli#worker_pool_labels)

[Worker node resource reserves](/docs/containers?topic=containers-resource-limit-node#resource-limit-node)

* [When to check resource reserves](/docs/containers?topic=containers-resource-limit-node#when-check-reserves)

* [Understanding resource reserve tiers](/docs/containers?topic=containers-resource-limit-node#reserve-tiers)


### Tuning performance
{: #sitemap_tuning_performance}


[Tuning performance](/docs/containers?topic=containers-kernel#kernel)

* [Default worker node settings](/docs/containers?topic=containers-kernel#worker-default)

    * [Customizing the operating system](/docs/containers?topic=containers-kernel#worker-default-os)

    * [Hardware changes](/docs/containers?topic=containers-kernel#worker-default-hw)

* [Modifying worker node kernel settings to optimize performance](/docs/containers?topic=containers-kernel#worker-kernel-ds)

* [Optimizing pod performance](/docs/containers?topic=containers-kernel#pod)

* [Optimizing network keepalive `sysctl` settings](/docs/containers?topic=containers-kernel#keepalive-iks)

* [Adjusting cluster metrics provider resources](/docs/containers?topic=containers-kernel#metrics)

    * [Modify the `metrics-server-config` config map](/docs/containers?topic=containers-kernel#metrics-server-config)

    * [Determining which resources to tune](/docs/containers?topic=containers-kernel#determine-resources)

* [Enabling huge pages](/docs/containers?topic=containers-kernel#huge-pages)

* [Changing the maximum transmission unit (MTU) for clusters using Calico](/docs/containers?topic=containers-kernel#calico-mtu)

* [Disabling the port map plug-in in Calico](/docs/containers?topic=containers-kernel#calico-portmap)

[Setting pod priority](/docs/containers?topic=containers-pod_priority#pod_priority)

* [How does priority scheduling and preemption work?](/docs/containers?topic=containers-pod_priority#priority_scheduling)

* [Understanding default priority classes](/docs/containers?topic=containers-pod_priority#default_priority_class)

* [Creating a priority class](/docs/containers?topic=containers-pod_priority#create_priority_class)

* [Assigning priority to your pods](/docs/containers?topic=containers-pod_priority#prioritize)

[Setting Kubernetes API priority and fairness](/docs/containers?topic=containers-kubeapi-priority#kubeapi-priority)

* [Reviewing default flow schema and priority levels](/docs/containers?topic=containers-kubeapi-priority#kubeapi-default-priority)

    * [Viewing {{site.data.keyword.containerlong_notm}} created priority level configurations](/docs/containers?topic=containers-kubeapi-priority#kube-api-prioritylevelconfig)


### Managing cluster costs
{: #sitemap_managing_cluster_costs}


[Managing costs for your clusters](/docs/containers?topic=containers-costs#costs)

* [Understanding costs by component](/docs/containers?topic=containers-costs#costs-for-clusters)

    * [Worker nodes](/docs/containers?topic=containers-costs#nodes)

    * [What is the difference between virtual and physical machines?](/docs/containers?topic=containers-costs#physical-vs-virtual)

    * [Public bandwidth](/docs/containers?topic=containers-costs#bandwidth)

    * [Subnet IP addresses](/docs/containers?topic=containers-costs#subnet_ips)

    * [Multizone load balancer](/docs/containers?topic=containers-costs#mzlb_pricing)

    * [Storage](/docs/containers?topic=containers-costs#persistent_storage)

    * [{{site.data.keyword.cloud_notm}} services](/docs/containers?topic=containers-costs#services)

    * [Operators and other third-party integrations](/docs/containers?topic=containers-costs#operators_pricing)

    * [VPC worker nodes](/docs/containers?topic=containers-costs#charges_vpc_gen2)

* [Estimating costs](/docs/containers?topic=containers-costs#costs-estimate)

* [Managing costs](/docs/containers?topic=containers-costs#costs-manage)

[Reservations for classic worker node costs](/docs/containers?topic=containers-reservations#reservations)

* [Migrating workloads from reservations](/docs/containers?topic=containers-reservations#reservations-deprecation-migrate)

* [Reviewing reservation usage](/docs/containers?topic=containers-reservations#ri-review)

* [Next steps](/docs/containers?topic=containers-reservations#reservations-next)


### Managing credentials and certificates
{: #sitemap_managing_credentials_and_certificates}


[Setting the cluster credentials](/docs/containers?topic=containers-access-creds#access-creds)

* [Considerations](/docs/containers?topic=containers-access-creds#creds-considerations)

* [Resetting the cluster API key](/docs/containers?topic=containers-access-creds#admin-set-credentials)

* [Removing user credentials and permissions](/docs/containers?topic=containers-access-creds#apikey-remove-user)

[Rotating CA certificates in your cluster](/docs/containers?topic=containers-cert-rotate#cert-rotate)

* [Rotation impacts on cluster upgrades](/docs/containers?topic=containers-cert-rotate#cert-upgrade-impact)

* [Certificate states and timestamps](/docs/containers?topic=containers-cert-rotate#cert-rotate-states)

* [FAQ about certificate rotation](/docs/containers?topic=containers-cert-rotate#cert-rotate-faq)


### Removing clusters
{: #sitemap_removing_clusters}


[Removing clusters](/docs/containers?topic=containers-remove#remove)

* [Removing {{site.data.keyword.satelliteshort}} worker nodes or clusters](/docs/containers?topic=containers-remove#satcluster-rm)

* [Next steps](/docs/containers?topic=containers-remove#cluster-remove-next-steps)


## Migrate clusters from Classic to VPC
{: #sitemap_migrate_clusters_from_classic_to_vpc}



### Migration wizard
{: #sitemap_migration_wizard}


[Migration wizard overview](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-overview)

* [What does the migration tool handle?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-overview-scope)

* [Why should I migrate from Classic to VPC?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-overview-why)

* [What do I need before I start?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-overview-prereqs)

* [Which clusters are eligible for migration?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-overview-limitations-cluster)

* [What is migrated automatically and what is not?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-overview-limitations)

    * [Which add-ons are migrated?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-overview-limitations-addons)

    * [Which network policies are migrated?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-overview-limitations-networking)

    * [What happens to my storage?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-overview-limitations-storage)

    * [What workload considerations should I know about?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-overview-limitations-workloads)

* [How does the migration work?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-overview-how)

* [What are the migration steps?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-overview-phases)

* [What happens to my IAM and access configuration?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-faq-iam)

* [How does BRS copy my data?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-faq-brs)

* [How do I cut over traffic and delete the Classic cluster?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-faq-cutover)

* [Is my Classic cluster affected while migration is in progress?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-faq-classic-impact)

* [Does migration affect my pricing or license?](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-faq-pricing)

* [Next steps](/docs/containers?topic=containers-vpc-migrate-overview#vpc-migrate-overview-next)

[Checking API key permissions](/docs/containers?topic=containers-vpc-migrate-api-key-permissions#vpc-migrate-api-key-permissions)

* [Step 1: Identify the API key owner](/docs/containers?topic=containers-vpc-migrate-api-key-permissions#vpc-migrate-api-key-permissions-owner)

* [Step 2: Check the permissions of the owner](/docs/containers?topic=containers-vpc-migrate-api-key-permissions#vpc-migrate-api-key-permissions-check)

    * [From the console](/docs/containers?topic=containers-vpc-migrate-api-key-permissions&interface=ui#vpc-migrate-api-key-permissions-check-ui)

    * [From the CLI](/docs/containers?topic=containers-vpc-migrate-api-key-permissions&interface=cli#vpc-migrate-api-key-permissions-check-cli)

* [Required permissions](/docs/containers?topic=containers-vpc-migrate-api-key-permissions&interface=cli#vpc-migrate-api-key-permissions-required)

    * [Service-to-service authorizations](/docs/containers?topic=containers-vpc-migrate-api-key-permissions&interface=cli#vpc-migrate-api-key-permissions-s2s)

* [Next steps](/docs/containers?topic=containers-vpc-migrate-api-key-permissions&interface=cli#vpc-migrate-api-key-permissions-next)

[Assessing your Classic cluster](/docs/containers?topic=containers-vpc-migrate-assess#vpc-migrate-assess)

* [Before you begin](/docs/containers?topic=containers-vpc-migrate-assess#vpc-migrate-assess-prereqs)

* [Generate VPC metadata](/docs/containers?topic=containers-vpc-migrate-assess#vpc-migrate-assess-generate)

    * [From the console](/docs/containers?topic=containers-vpc-migrate-assess&interface=ui#vpc-migrate-assess-ui)

    * [From the CLI](/docs/containers?topic=containers-vpc-migrate-assess&interface=cli#vpc-migrate-assess-cli)

    * [From the API](/docs/containers?topic=containers-vpc-migrate-assess&interface=api#vpc-migrate-assess-api)

* [Changing the Cloud Object Storage instance](/docs/containers?topic=containers-vpc-migrate-assess&interface=api#vpc-migrate-assess-change-cos)

    * [From the console](/docs/containers?topic=containers-vpc-migrate-assess&interface=ui#vpc-migrate-assess-change-cos-ui)

    * [From the CLI](/docs/containers?topic=containers-vpc-migrate-assess&interface=cli#vpc-migrate-assess-change-cos-cli)

* [Review add-on compatibility](/docs/containers?topic=containers-vpc-migrate-assess&interface=cli#vpc-migrate-assess-addons)

    * [From the console](/docs/containers?topic=containers-vpc-migrate-assess&interface=ui#vpc-migrate-assess-addons-ui)

    * [From the CLI](/docs/containers?topic=containers-vpc-migrate-assess&interface=cli#vpc-migrate-assess-addons-cli)

    * [From the API](/docs/containers?topic=containers-vpc-migrate-assess&interface=api#vpc-migrate-assess-addons-api)

* [Review persistent storage](/docs/containers?topic=containers-vpc-migrate-assess&interface=api#vpc-migrate-assess-storage)

    * [From the console](/docs/containers?topic=containers-vpc-migrate-assess&interface=ui#vpc-migrate-assess-storage-ui)

    * [From the CLI](/docs/containers?topic=containers-vpc-migrate-assess&interface=cli#vpc-migrate-assess-storage-cli)

    * [From the API](/docs/containers?topic=containers-vpc-migrate-assess&interface=api#vpc-migrate-assess-storage-api)

* [Next steps](/docs/containers?topic=containers-vpc-migrate-assess&interface=api#vpc-migrate-assess-next)

[Planning your VPC environment](/docs/containers?topic=containers-vpc-migrate-plan#vpc-migrate-plan)

* [Step 1: Confirm the VPC and subnets](/docs/containers?topic=containers-vpc-migrate-plan#vpc-migrate-plan-vpc)

    * [From the console](/docs/containers?topic=containers-vpc-migrate-plan&interface=ui#vpc-migrate-plan-vpc-ui)

    * [From the CLI](/docs/containers?topic=containers-vpc-migrate-plan&interface=cli#vpc-migrate-plan-vpc-cli)

* [Step 2: Confirm worker pool flavors](/docs/containers?topic=containers-vpc-migrate-plan&interface=cli#vpc-migrate-plan-flavors)

* [Step 3: Review your network policies](/docs/containers?topic=containers-vpc-migrate-plan&interface=cli#vpc-migrate-plan-network-policies)

* [Step 4: Plan private connectivity](/docs/containers?topic=containers-vpc-migrate-plan&interface=cli#vpc-migrate-plan-connectivity)

* [Step 5: Plan the Ingress migration](/docs/containers?topic=containers-vpc-migrate-plan&interface=cli#vpc-migrate-plan-ingress)

* [Next steps](/docs/containers?topic=containers-vpc-migrate-plan&interface=cli#vpc-migrate-plan-next)

[Creating your target VPC cluster](/docs/containers?topic=containers-vpc-migrate-create#vpc-migrate-create)

* [Before you begin](/docs/containers?topic=containers-vpc-migrate-create#vpc-migrate-create-prereqs)

* [Create the VPC cluster](/docs/containers?topic=containers-vpc-migrate-create#vpc-migrate-create-cluster)

    * [From the console](/docs/containers?topic=containers-vpc-migrate-create&interface=ui#vpc-migrate-create-ui)

    * [From the CLI](/docs/containers?topic=containers-vpc-migrate-create&interface=cli#vpc-migrate-create-cli)

    * [From the API](/docs/containers?topic=containers-vpc-migrate-create&interface=api#vpc-migrate-create-api)

* [Monitor cluster provisioning](/docs/containers?topic=containers-vpc-migrate-create&interface=api#vpc-migrate-create-wait)

    * [From the console](/docs/containers?topic=containers-vpc-migrate-create&interface=ui#vpc-migrate-create-wait-ui)

    * [From the CLI](/docs/containers?topic=containers-vpc-migrate-create&interface=cli#vpc-migrate-create-wait-cli)

    * [From the API](/docs/containers?topic=containers-vpc-migrate-create&interface=api#vpc-migrate-create-wait-api)

* [Next steps](/docs/containers?topic=containers-vpc-migrate-create&interface=api#vpc-migrate-create-next)

[Monitoring global resource migration](/docs/containers?topic=containers-vpc-migrate-global-resources#vpc-migrate-global-resources)

* [Before you begin](/docs/containers?topic=containers-vpc-migrate-global-resources#vpc-migrate-global-prereqs)

* [What is migrated automatically](/docs/containers?topic=containers-vpc-migrate-global-resources#vpc-migrate-global-auto)

* [Monitor migration status](/docs/containers?topic=containers-vpc-migrate-global-resources#vpc-migrate-global-monitor)

    * [From the console](/docs/containers?topic=containers-vpc-migrate-global-resources&interface=ui#vpc-migrate-global-monitor-ui)

    * [From the CLI](/docs/containers?topic=containers-vpc-migrate-global-resources&interface=cli#vpc-migrate-global-monitor-cli)

    * [From the API](/docs/containers?topic=containers-vpc-migrate-global-resources&interface=api#vpc-migrate-global-monitor-api)

* [Understanding network policy migration](/docs/containers?topic=containers-vpc-migrate-global-resources&interface=api#vpc-migrate-global-network-policies)

* [Troubleshoot a failed sub-operation](/docs/containers?topic=containers-vpc-migrate-global-resources&interface=api#vpc-migrate-global-troubleshoot)

    * [From the console](/docs/containers?topic=containers-vpc-migrate-global-resources&interface=ui#vpc-migrate-global-troubleshoot-ui)

    * [From the CLI](/docs/containers?topic=containers-vpc-migrate-global-resources&interface=cli#vpc-migrate-global-troubleshoot-cli)

    * [From the API](/docs/containers?topic=containers-vpc-migrate-global-resources&interface=api#vpc-migrate-global-troubleshoot-api)

* [Next steps](/docs/containers?topic=containers-vpc-migrate-global-resources&interface=api#vpc-migrate-global-next)

[Migrating workloads](/docs/containers?topic=containers-vpc-migrate-workloads#vpc-migrate-workloads)

* [Before you begin](/docs/containers?topic=containers-vpc-migrate-workloads#vpc-migrate-workloads-prereqs)

* [Workload migration prerequisites](/docs/containers?topic=containers-vpc-migrate-workloads#vpc-migrate-workloads-prereqs-workload)

* [Preparing a worker pool for BRS connectors](/docs/containers?topic=containers-vpc-migrate-workloads#vpc-migrate-workloads-prereqs-brs-pool)

    * [Option 1: Create a dedicated worker pool (recommended)](/docs/containers?topic=containers-vpc-migrate-workloads#vpc-migrate-brs-pool-dedicated)

    * [Option 2: Use an existing worker pool](/docs/containers?topic=containers-vpc-migrate-workloads#vpc-migrate-brs-pool-existing)

* [Step 1: Select a backup and recovery instance](/docs/containers?topic=containers-vpc-migrate-workloads#vpc-migrate-workloads-brs)

    * [From the console](/docs/containers?topic=containers-vpc-migrate-workloads&interface=ui#vpc-migrate-workloads-brs-ui)

    * [From the CLI](/docs/containers?topic=containers-vpc-migrate-workloads&interface=cli#vpc-migrate-workloads-brs-cli)

    * [From the API](/docs/containers?topic=containers-vpc-migrate-workloads&interface=api#vpc-migrate-workloads-brs-api)

* [Step 2: List namespaces](/docs/containers?topic=containers-vpc-migrate-workloads&interface=api#vpc-migrate-workloads-namespaces)

    * [From the console](/docs/containers?topic=containers-vpc-migrate-workloads&interface=ui#vpc-migrate-workloads-ns-ui)

    * [From the CLI](/docs/containers?topic=containers-vpc-migrate-workloads&interface=cli#vpc-migrate-workloads-ns-cli)

    * [From the API](/docs/containers?topic=containers-vpc-migrate-workloads&interface=api#vpc-migrate-workloads-ns-api)

* [Step 3: Create a migration plan](/docs/containers?topic=containers-vpc-migrate-workloads&interface=api#vpc-migrate-workloads-plan)

    * [From the console](/docs/containers?topic=containers-vpc-migrate-workloads&interface=ui#vpc-migrate-workloads-plan-ui)

    * [From the CLI](/docs/containers?topic=containers-vpc-migrate-workloads&interface=cli#vpc-migrate-workloads-plan-cli)

    * [From the API](/docs/containers?topic=containers-vpc-migrate-workloads&interface=api#vpc-migrate-workloads-plan-api)

* [Step 4: Review the migration plan](/docs/containers?topic=containers-vpc-migrate-workloads&interface=api#vpc-migrate-workloads-review-plan)

    * [From the console](/docs/containers?topic=containers-vpc-migrate-workloads&interface=ui#vpc-migrate-workloads-review-ui)

    * [From the CLI](/docs/containers?topic=containers-vpc-migrate-workloads&interface=cli#vpc-migrate-workloads-review-cli)

    * [From the API](/docs/containers?topic=containers-vpc-migrate-workloads&interface=api#vpc-migrate-workloads-review-api)

* [Step 5: Start workload migration](/docs/containers?topic=containers-vpc-migrate-workloads&interface=api#vpc-migrate-workloads-start)

    * [From the console](/docs/containers?topic=containers-vpc-migrate-workloads&interface=ui#vpc-migrate-workloads-start-ui)

    * [From the CLI](/docs/containers?topic=containers-vpc-migrate-workloads&interface=cli#vpc-migrate-workloads-start-cli)

    * [From the API](/docs/containers?topic=containers-vpc-migrate-workloads&interface=api#vpc-migrate-workloads-start-api)

* [Step 6: Verify workloads](/docs/containers?topic=containers-vpc-migrate-workloads&interface=api#vpc-migrate-workloads-verify)

    * [From the console](/docs/containers?topic=containers-vpc-migrate-workloads&interface=ui#vpc-migrate-workloads-verify-ui)

    * [From the CLI](/docs/containers?topic=containers-vpc-migrate-workloads&interface=cli#vpc-migrate-workloads-verify-cli)

    * [From the API](/docs/containers?topic=containers-vpc-migrate-workloads&interface=api#vpc-migrate-workloads-verify-api)

* [Re-running a migration](/docs/containers?topic=containers-vpc-migrate-workloads&interface=api#vpc-migrate-workloads-rerun)

    * [From the console](/docs/containers?topic=containers-vpc-migrate-workloads&interface=ui#vpc-migrate-workloads-rerun-ui)

* [Migrating cluster-scoped resources](/docs/containers?topic=containers-vpc-migrate-workloads&interface=ui#vpc-migrate-workloads-cluster-scoped)

    * [Step 1: Log in to the Classic cluster](/docs/containers?topic=containers-vpc-migrate-workloads&interface=ui#vpc-migrate-cluster-scoped-login-classic)

    * [Step 2: Discover cluster-scoped resource types](/docs/containers?topic=containers-vpc-migrate-workloads&interface=ui#vpc-migrate-cluster-scoped-discover)

    * [Step 3: Identify and export resources](/docs/containers?topic=containers-vpc-migrate-workloads&interface=ui#vpc-migrate-cluster-scoped-export)

    * [Step 4: Log in to the target VPC cluster](/docs/containers?topic=containers-vpc-migrate-workloads&interface=ui#vpc-migrate-cluster-scoped-login-vpc)

    * [Step 5: Apply manifests to the target VPC cluster](/docs/containers?topic=containers-vpc-migrate-workloads&interface=ui#vpc-migrate-cluster-scoped-apply)

    * [Step 6: Verify resource creation](/docs/containers?topic=containers-vpc-migrate-workloads&interface=ui#vpc-migrate-cluster-scoped-verify)

* [Cleaning up Backup and Recovery Service (BRS) registrations](/docs/containers?topic=containers-vpc-migrate-workloads&interface=ui#vpc-migrate-workloads-brs-cleanup)

    * [Step 1: Delete the protection group in the BRS dashboard](/docs/containers?topic=containers-vpc-migrate-workloads&interface=ui#vpc-migrate-brs-cleanup-protection-group)

    * [Step 2: Deregister the data source in the BRS dashboard](/docs/containers?topic=containers-vpc-migrate-workloads&interface=ui#vpc-migrate-brs-cleanup-deregister)

    * [Step 3: Remove the connector in the BRS dashboard](/docs/containers?topic=containers-vpc-migrate-workloads&interface=ui#vpc-migrate-brs-cleanup-remove-connector)

    * [Step 4: Uninstall the BRS Helm chart from the cluster](/docs/containers?topic=containers-vpc-migrate-workloads&interface=ui#vpc-migrate-brs-cleanup-helm)

    * [Step 5: Delete BRS-labeled namespaces and connector namespace](/docs/containers?topic=containers-vpc-migrate-workloads&interface=ui#vpc-migrate-brs-cleanup-namespaces)

* [Next steps](/docs/containers?topic=containers-vpc-migrate-workloads&interface=ui#vpc-migrate-workloads-next)

[Cutting over to VPC](/docs/containers?topic=containers-vpc-migrate-cutover#vpc-migrate-cutover)

* [Before you begin](/docs/containers?topic=containers-vpc-migrate-cutover#vpc-migrate-cutover-prereqs)

* [Step 1: Perform a final data sync](/docs/containers?topic=containers-vpc-migrate-cutover#vpc-migrate-cutover-sync)

    * [From the console](/docs/containers?topic=containers-vpc-migrate-cutover&interface=ui#vpc-migrate-cutover-sync-ui)

    * [From the CLI](/docs/containers?topic=containers-vpc-migrate-cutover&interface=cli#vpc-migrate-cutover-sync-cli)

    * [From the API](/docs/containers?topic=containers-vpc-migrate-cutover&interface=api#vpc-migrate-cutover-sync-api)

* [Step 2: Get the VPC cluster Ingress ALB addresses](/docs/containers?topic=containers-vpc-migrate-cutover&interface=api#vpc-migrate-cutover-alb)

    * [From the console](/docs/containers?topic=containers-vpc-migrate-cutover&interface=ui#vpc-migrate-cutover-alb-ui)

    * [From the CLI](/docs/containers?topic=containers-vpc-migrate-cutover&interface=cli#vpc-migrate-cutover-alb-cli)

    * [From the API](/docs/containers?topic=containers-vpc-migrate-cutover&interface=api#vpc-migrate-cutover-alb-api)

* [Step 3: Redirect DNS](/docs/containers?topic=containers-vpc-migrate-cutover&interface=api#vpc-migrate-cutover-dns)

    * [Transfer custom domains](/docs/containers?topic=containers-vpc-migrate-cutover&interface=ui#vpc-migrate-cutover-dns-domains)

* [Step 4: Validate workloads](/docs/containers?topic=containers-vpc-migrate-cutover&interface=ui#vpc-migrate-cutover-validate)

    * [From the console](/docs/containers?topic=containers-vpc-migrate-cutover&interface=ui#vpc-migrate-cutover-validate-ui)

    * [From the CLI](/docs/containers?topic=containers-vpc-migrate-cutover&interface=cli#vpc-migrate-cutover-validate-cli)

    * [From the API](/docs/containers?topic=containers-vpc-migrate-cutover&interface=api#vpc-migrate-cutover-validate-api)

* [Step 5: Stabilization period](/docs/containers?topic=containers-vpc-migrate-cutover&interface=api#vpc-migrate-cutover-stabilize)

    * [From the console](/docs/containers?topic=containers-vpc-migrate-cutover&interface=ui#vpc-migrate-cutover-stabilize-ui)

    * [From the CLI](/docs/containers?topic=containers-vpc-migrate-cutover&interface=cli#vpc-migrate-cutover-stabilize-cli)

    * [From the API](/docs/containers?topic=containers-vpc-migrate-cutover&interface=api#vpc-migrate-cutover-stabilize-api)

* [Step 6: Restore DNS TTLs](/docs/containers?topic=containers-vpc-migrate-cutover&interface=api#vpc-migrate-cutover-ttl)

* [Step 7: Finish migration](/docs/containers?topic=containers-vpc-migrate-cutover&interface=api#vpc-migrate-cutover-finish)

* [Next steps](/docs/containers?topic=containers-vpc-migrate-cutover&interface=api#vpc-migrate-cutover-next)

[Deleting Classic clusters](/docs/containers?topic=containers-vpc-migrate-decommission#vpc-migrate-decommission)

* [Before you begin](/docs/containers?topic=containers-vpc-migrate-decommission#vpc-migrate-decommission-prereqs)

* [Step 1: Verify no active traffic on the Classic cluster](/docs/containers?topic=containers-vpc-migrate-decommission#vpc-migrate-decommission-verify)

    * [From the console](/docs/containers?topic=containers-vpc-migrate-decommission&interface=ui#vpc-migrate-decommission-verify-ui)

    * [From the CLI](/docs/containers?topic=containers-vpc-migrate-decommission&interface=cli#vpc-migrate-decommission-verify-cli)

* [Step 2: Remove any remaining Classic-specific resources](/docs/containers?topic=containers-vpc-migrate-decommission&interface=cli#vpc-migrate-decommission-cleanup)

* [Step 3: Delete the Classic cluster](/docs/containers?topic=containers-vpc-migrate-decommission&interface=cli#vpc-migrate-decommission-delete)

    * [From the console](/docs/containers?topic=containers-vpc-migrate-decommission&interface=ui#vpc-migrate-decommission-delete-ui)

    * [From the CLI](/docs/containers?topic=containers-vpc-migrate-decommission&interface=cli#vpc-migrate-decommission-delete-cli)

    * [From the API](/docs/containers?topic=containers-vpc-migrate-decommission&interface=api#vpc-migrate-decommission-delete-api)

* [Next steps](/docs/containers?topic=containers-vpc-migrate-decommission&interface=api#vpc-migrate-decommission-next)

[Classic-to-VPC concept mapping](/docs/containers?topic=containers-vpc-migrate-concept-map#vpc-migrate-concept-map)

* [Networking](/docs/containers?topic=containers-vpc-migrate-concept-map#vpc-migrate-concept-map-networking)

* [Load balancers](/docs/containers?topic=containers-vpc-migrate-concept-map#vpc-migrate-concept-map-lb)

* [Storage](/docs/containers?topic=containers-vpc-migrate-concept-map#vpc-migrate-concept-map-storage)

    * [Storage class name mapping](/docs/containers?topic=containers-vpc-migrate-concept-map#vpc-migrate-concept-map-storage-classes)

* [Regions and zones](/docs/containers?topic=containers-vpc-migrate-concept-map#vpc-migrate-concept-map-regions)

* [Cluster infrastructure](/docs/containers?topic=containers-vpc-migrate-concept-map#vpc-migrate-concept-map-cluster)

* [IAM and access](/docs/containers?topic=containers-vpc-migrate-concept-map#vpc-migrate-concept-map-iam)

* [CLI commands](/docs/containers?topic=containers-vpc-migrate-concept-map#vpc-migrate-concept-map-cli)


### Manual migration
{: #sitemap_manual_migration}


[Migrating manually without the wizard](/docs/containers?topic=containers-vpc-migrate-manual#vpc-migrate-manual)

* [Step 1: Assess your Classic environment](/docs/containers?topic=containers-vpc-migrate-manual#vpc-migrate-manual-assess)

* [Step 2: Create a VPC environment](/docs/containers?topic=containers-vpc-migrate-manual#vpc-migrate-manual-vpc-env)

* [Step 3: Configure VPC security groups](/docs/containers?topic=containers-vpc-migrate-manual#vpc-migrate-manual-sg)

* [Step 4: Create the VPC cluster](/docs/containers?topic=containers-vpc-migrate-manual#vpc-migrate-manual-create)

* [Step 5: Set up your deployment and replicate data](/docs/containers?topic=containers-vpc-migrate-manual#vpc-migrate-manual-deploy)

* [Step 6: Configure load balancers](/docs/containers?topic=containers-vpc-migrate-manual#vpc-migrate-manual-lb)

* [Step 7: Validate and test](/docs/containers?topic=containers-vpc-migrate-manual#vpc-migrate-manual-validate)

* [Step 8: Update DNS and routing](/docs/containers?topic=containers-vpc-migrate-manual#vpc-migrate-manual-dns)

* [Step 9: Cut over to VPC](/docs/containers?topic=containers-vpc-migrate-manual#vpc-migrate-manual-cutover)

* [Step 10: Monitor and optimize](/docs/containers?topic=containers-vpc-migrate-manual#vpc-migrate-manual-monitor)

* [Next steps](/docs/containers?topic=containers-vpc-migrate-manual#vpc-migrate-manual-next)


## Secure clusters and manage access
{: #sitemap_secure_clusters_and_manage_access}



### Access management
{: #sitemap_access_management}


[Configuring a trusted profile for cluster components](/docs/containers?topic=containers-configure-trusted-profile#configure-trusted-profile)

* [About trusted profiles](/docs/containers?topic=containers-configure-trusted-profile#tp-about)

* [Minimum access requirements for all storage components](/docs/containers?topic=containers-configure-trusted-profile#tp-minreqs-all)

* [Minimum access requirements for individual components](/docs/containers?topic=containers-configure-trusted-profile#tp-minreqs-component)

    * [Advanced Cluster Management (ACM)](/docs/containers?topic=containers-configure-trusted-profile#tp-minreqs-acm)

    * [Classic block storage](/docs/containers?topic=containers-configure-trusted-profile#tp-minreqs-classic-block)

    * [Classic file storage](/docs/containers?topic=containers-configure-trusted-profile#tp-minreqs-classic-file)

    * [Cluster autoscaler](/docs/containers?topic=containers-configure-trusted-profile#tp-minreqs-autoscaler)

    * [Object Storage](/docs/containers?topic=containers-configure-trusted-profile#tp-minreqs-cos)

    * [ODF billing agent](/docs/containers?topic=containers-configure-trusted-profile#tp-minreqs-odf-billing)

    * [VPC block storage](/docs/containers?topic=containers-configure-trusted-profile#tp-minreqs-vpc-block)

    * [VPC file storage](/docs/containers?topic=containers-configure-trusted-profile#tp-minreqs-vpc-file)

* [Set up a trusted profile in the CLI](/docs/containers?topic=containers-configure-trusted-profile&interface=cli#tp-setup-cli)

* [Set up a trusted profile with the UI](/docs/containers?topic=containers-configure-trusted-profile&interface=ui#tp-setup-ui)

* [Set up a trusted profile with the API](/docs/containers?topic=containers-configure-trusted-profile&interface=api#tp-setup-api)

* [Setting the trusted profile for a cluster or resource group](/docs/containers?topic=containers-configure-trusted-profile&interface=api#tp-set-cluster-rg)

    * [Setting a trusted profile in the console](/docs/containers?topic=containers-configure-trusted-profile&interface=ui#tp-set-ui)

    * [Setting a trusted profile from the CLI](/docs/containers?topic=containers-configure-trusted-profile&interface=cli#tp-set-cli)

* [Limitations and considerations](/docs/containers?topic=containers-configure-trusted-profile&interface=cli#tp-limitations)

[Understanding RBAC permissions](/docs/containers?topic=containers-understand-rbac#understand-rbac)

* [What are the types of RBAC roles?](/docs/containers?topic=containers-understand-rbac#rbac-types)

* [What are RBAC role bindings and cluster role bindings?](/docs/containers?topic=containers-understand-rbac#what-is-rbac)

* [What do these roles look like in my cluster?](/docs/containers?topic=containers-understand-rbac#what-do-roles-look-like)

* [Can I create custom roles or cluster roles?](/docs/containers?topic=containers-understand-rbac#create-custom-rbac-roles)

* [When do I need to use custom cluster role bindings and role bindings?](/docs/containers?topic=containers-understand-rbac#when-do-i-use-custom-rbac)

* [Creating custom RBAC permissions for users, groups, or service accounts](/docs/containers?topic=containers-understand-rbac#rbac)

* [Extending existing permissions by aggregating cluster roles](/docs/containers?topic=containers-understand-rbac#rbac_aggregate)

    * [What are some common operations that I might want to extend permissions for a default cluster role?](/docs/containers?topic=containers-understand-rbac#common-rbac-operations)

* [Checking RBAC roles](/docs/containers?topic=containers-understand-rbac#checking-rbac)

    * [Checking RBAC roles from the UI](/docs/containers?topic=containers-understand-rbac#checking-rbac-ui)

    * [Checking RBAC roles with the CLI](/docs/containers?topic=containers-understand-rbac#checking-rbac-cli)

* [Kubernetes service access roles and corresponding RBAC roles](/docs/containers?topic=containers-understand-rbac#rbac_service)

    * [Kubernetes resource permissions per RBAC role](/docs/containers?topic=containers-understand-rbac#rbac_ref)

    * [{{site.data.keyword.cloud_notm}} IAM issuer details for RBAC users](/docs/containers?topic=containers-understand-rbac#iam-issuer-users)

[Authorizing resources with IAM trusted profiles](/docs/containers?topic=containers-pod-iam-identity#pod-iam-identity)

* [Creating an IAM trusted profile](/docs/containers?topic=containers-pod-iam-identity#iam-trusted-profile-create)

* [Set the default trusted profile for the cluster](/docs/containers?topic=containers-pod-iam-identity#iam-trusted-profile-set)

* [Get the details of your trusted profile](/docs/containers?topic=containers-pod-iam-identity#iam-trusted-profile-get)

* [Configure your application pods to authenticate with {{site.data.keyword.cloud_notm}} services](/docs/containers?topic=containers-pod-iam-identity#iam-identity-pod)

[Removing users](/docs/containers?topic=containers-removing-user-permissions#removing-user-permissions)

* [Checking whether the user's credentials are used for infrastructure permissions](/docs/containers?topic=containers-removing-user-permissions#removing_check_infra)

* [Removing {{site.data.keyword.cloud_notm}} IAM platform permissions and the associated pre-defined RBAC permissions](/docs/containers?topic=containers-removing-user-permissions#remove_iam_rbac)

    * [Removing custom RBAC permissions](/docs/containers?topic=containers-removing-user-permissions#remove_custom_rbac)

[Understanding Classic infrastructure credentials](/docs/containers?topic=containers-classic-credentials#classic-credentials)

* [Accessing a different classic infrastructure account](/docs/containers?topic=containers-classic-credentials#credentials)


### Encryption
{: #sitemap_encryption}


[Setting up a key management service (KMS) provider](/docs/containers?topic=containers-encryption-setup#encryption-setup)

* [Rotating your KMS root key](/docs/containers?topic=containers-encryption-setup#encryption-rotate)

[Setting up cluster secret encryption](/docs/containers?topic=containers-encryption-secrets#encryption-secrets)

* [Enabling secret encryption from the CLI](/docs/containers?topic=containers-encryption-secrets&interface=cli#encryption-secrets-cli)

* [Enabling secret encryption from the console](/docs/containers?topic=containers-encryption-secrets&interface=ui#encryption-secrets-console)

* [Rotating the root key for your cluster](/docs/containers?topic=containers-encryption-secrets&interface=ui#encryption-secrets-rotate)

* [Verifying secret encryption](/docs/containers?topic=containers-encryption-secrets&interface=ui#encryption-secrets-verify)

[Setting up worker node disk encryption for VPC clusters](/docs/containers?topic=containers-encryption-vpc-worker-disks#encryption-vpc-worker-disks)

[Encrypting worker-to-worker traffic with WireGuard](/docs/containers?topic=containers-encrypt-nodes-wireguard#encrypt-nodes-wireguard)

* [Enabling WireGuard encryption](/docs/containers?topic=containers-encrypt-nodes-wireguard#encrypt-nodes-wireguard-enable)

* [Disabling WireGuard encryption](/docs/containers?topic=containers-encrypt-nodes-wireguard#encrypt-nodes-wireguard-disable)

[Migrating cluster secrets and worker nodes from HPCS to Key Protect](/docs/containers?topic=containers-encryption-hpcs-to-kp-migration#encryption-hpcs-to-kp-migration)

* [Before you begin](/docs/containers?topic=containers-encryption-hpcs-to-kp-migration#encryption-hpcs-to-kp-migration-prereqs)

* [Step 1. Setting up service-to-service authorization](/docs/containers?topic=containers-encryption-hpcs-to-kp-migration#encryption-hpcs-to-kp-migration-auth)

    * [Authorization for cluster secret encryption](/docs/containers?topic=containers-encryption-hpcs-to-kp-migration#encryption-hpcs-to-kp-migration-auth-secrets)

    * [Authorizations for worker node disk encryption](/docs/containers?topic=containers-encryption-hpcs-to-kp-migration#encryption-hpcs-to-kp-migration-auth-workers)

* [Step 2. Identify key usage for migration](/docs/containers?topic=containers-encryption-hpcs-to-kp-migration#encryption-hpcs-to-kp-migration-detect)

    * [Optional: Using the Key Usage Reporter tool](/docs/containers?topic=containers-encryption-hpcs-to-kp-migration#kur-tool)

* [Step 3. Running the migration tool](/docs/containers?topic=containers-encryption-hpcs-to-kp-migration#encryption-hpcs-to-kp-migration-migrate)

    * [What happens during migration](/docs/containers?topic=containers-encryption-hpcs-to-kp-migration#encryption-hpcs-to-kp-migration-process)

    * [Step 4. Verifying the migration](/docs/containers?topic=containers-encryption-hpcs-to-kp-migration#encryption-hpcs-to-kp-migration-verify)

* [Next steps](/docs/containers?topic=containers-encryption-hpcs-to-kp-migration#encryption-hpcs-to-kp-migration-next)


### Security policies
{: #sitemap_security_policies}


[Overview of personal and sensitive data storage and removal options](/docs/containers?topic=containers-ibm-data#ibm-data)

* [What information is stored with IBM when using {{site.data.keyword.containerlong_notm}}?](/docs/containers?topic=containers-ibm-data#pi-info)

* [How is my information stored and encrypted?](/docs/containers?topic=containers-ibm-data#pi-storage)

* [Where is my information stored?](/docs/containers?topic=containers-ibm-data#pi-location)

* [How can I remove my information?](/docs/containers?topic=containers-ibm-data#pi-removal)

[Protecting cluster resources with context-based restrictions](/docs/containers?topic=containers-cbr#cbr)

* [How {{site.data.keyword.containerlong_notm}} integrates with context-based restrictions](/docs/containers?topic=containers-cbr#cbr-overview)

    * [Protecting cluster resources](/docs/containers?topic=containers-cbr#resources-types-cbr)

    * [Protecting specific APIs](/docs/containers?topic=containers-cbr#protect-api-types-cbr)

    * [Ensure {{site.data.keyword.containerlong_notm}} can maintain access to other {{site.data.keyword.cloud_notm}} resources when CBR is enabled for them](/docs/containers?topic=containers-cbr#cbr-integrations)

* [Creating network zones](/docs/containers?topic=containers-cbr#create-cbr-network-zone-containers)

    * [Creating network zones from the API](/docs/containers?topic=containers-cbr&interface=api#create-network-zone-api)

    * [Creating network zones from the CLI](/docs/containers?topic=containers-cbr&interface=cli#create-network-zone-cli)

    * [Creating network zones from the console](/docs/containers?topic=containers-cbr&interface=ui#create-network-zone-console)

* [Creating rules](/docs/containers?topic=containers-cbr&interface=ui#create-cbr-rule-containers)

    * [Creating rules by using the API](/docs/containers?topic=containers-cbr&interface=api#create-cbr-rule-api)

    * [Creating rules from the CLI](/docs/containers?topic=containers-cbr&interface=cli#create-cbr-rule-cli)

    * [Creating rules from the console](/docs/containers?topic=containers-cbr&interface=ui#create-cbr-rule-console)

* [Limitations](/docs/containers?topic=containers-cbr&interface=ui#cbr-limitations)

[Example context-based restrictions scenarios](/docs/containers?topic=containers-cbr-tutorial#cbr-tutorial)

* [Understanding the scenario](/docs/containers?topic=containers-cbr-tutorial#cbr-tutorial-scenario)

* [Prerequisites](/docs/containers?topic=containers-cbr-tutorial#cbr-tutorial-prereqs)

* [Creating your network zone](/docs/containers?topic=containers-cbr-tutorial#cbr-tutorial-create-zone)

* [Creating your CBR rule](/docs/containers?topic=containers-cbr-tutorial#cbr-tutorial-create-rule)

* [Testing your context-based restrictions](/docs/containers?topic=containers-cbr-tutorial#cbr-tutorial-create-test)

* [Additional scenarios](/docs/containers?topic=containers-cbr-tutorial#cbr-tutorial-create-additional-scenarios)

    * [Allowing different IPs to access the public and private service endpoints](/docs/containers?topic=containers-cbr-tutorial#cbr-tutorial-scenarios-pub-priv-one-ip)

    * [Allowing different IPs to access different API types over the public and private service endpoints](/docs/containers?topic=containers-cbr-tutorial#cbr-tutorial-scenarios-pub-priv-api-types)

[Migrating from a private service endpoint allowlist to context based restrictions (CBR)](/docs/containers?topic=containers-pse-to-cbr-migration#pse-to-cbr-migration)

* [Before you begin](/docs/containers?topic=containers-pse-to-cbr-migration#pse-cbr-before)

* [Step 1: Review the details of your allowlist](/docs/containers?topic=containers-pse-to-cbr-migration#pse-cbr-review)

* [Step 2: Creating a network zone](/docs/containers?topic=containers-pse-to-cbr-migration#pse-cbr-create)

    * [Creating a network zone in the console](/docs/containers?topic=containers-pse-to-cbr-migration&interface=ui#pse-cbr-create-ui)

    * [Creating a network zone by using the CLI](/docs/containers?topic=containers-pse-to-cbr-migration&interface=cli#pse-cbr-create-cli)

* [Step 3: Creating a CBR rule](/docs/containers?topic=containers-pse-to-cbr-migration&interface=cli#pse-cbr-rule)

    * [Creating a CBR rule in the console](/docs/containers?topic=containers-pse-to-cbr-migration&interface=cli#pse-cbr-rule-ui)

    * [Creating a CBR rule by using the CLI](/docs/containers?topic=containers-pse-to-cbr-migration&interface=cli#pse-cbr-rule-cli)

* [Step 4: Disabling the private service endpoint allowlist](/docs/containers?topic=containers-pse-to-cbr-migration&interface=cli#pse-cbr-disable)

* [Step 5: Testing the CBR rule](/docs/containers?topic=containers-pse-to-cbr-migration&interface=cli#pse-cbr-test)

* [Step 6: Adding or removing subnets that can access the cluster](/docs/containers?topic=containers-pse-to-cbr-migration&interface=cli#pse-cbr-update)

    * [Modifying your network zone from the console](/docs/containers?topic=containers-pse-to-cbr-migration&interface=ui#pse-zone-update-ui)

    * [Modify your network zone from the CLI](/docs/containers?topic=containers-pse-to-cbr-migration&interface=cli#pse-zone-update-cli)

* [Removing context based restrictions from the private service endpoint](/docs/containers?topic=containers-pse-to-cbr-migration&interface=cli#pse-cbr-remove)

    * [Deleting a rule from the console](/docs/containers?topic=containers-pse-to-cbr-migration&interface=ui#pse-cbr-remove-ui)

    * [Deleting a rule from the CLI](/docs/containers?topic=containers-pse-to-cbr-migration&interface=cli#pse-cbr-remove-cli)

* [Next steps](/docs/containers?topic=containers-pse-to-cbr-migration&interface=cli#pse-cbr-next)

[Pod security admission](/docs/containers?topic=containers-pod-security-admission#pod-security-admission)

* [Understanding security profiles](/docs/containers?topic=containers-pod-security-admission#pod_security_profiles)

* [What if Pod Security Admission isn't the right choice for me?](/docs/containers?topic=containers-pod-security-admission#what-if-psa)

* [Configuring Pod Security admission namespace labels](/docs/containers?topic=containers-pod-security-admission#psa-namespace-labels)

* [Default Pod Security Admission plug-in configuration](/docs/containers?topic=containers-pod-security-admission#psa-plugin-config-default)

* [Customizing the Pod Security Admission plug-in configuration](/docs/containers?topic=containers-pod-security-admission#psa-plugin-config-custom)

[Migrating from PSPs to Pod Security Admission](/docs/containers?topic=containers-pod-security-admission-migration#pod-security-admission-migration)

* [Upgrade requirements](/docs/containers?topic=containers-pod-security-admission-migration#psa-upgrade-reqs)

    * [Step 1: Check that all pods run under the ibm-privileged-psp PSP](/docs/containers?topic=containers-pod-security-admission-migration#psa-migration-pod-check)

    * [Step 2: Verify the privileged-psp-user cluster role binding uses the default configuration](/docs/containers?topic=containers-pod-security-admission-migration#psa-migration-verify-crb)

    * [Step 3: Verify the restricted-psp-user cluster role binding uses the default configuration](/docs/containers?topic=containers-pod-security-admission-migration#psa-migration-crb-verify)

    * [Step 4: Checking for non-IBM PSPs](/docs/containers?topic=containers-pod-security-admission-migration#psa-migration-check-psp)

* [Migration steps](/docs/containers?topic=containers-pod-security-admission-migration#psa-migration-steps)

    * [Step 1: Enable Pod Security admission in your 1.24 cluster](/docs/containers?topic=containers-pod-security-admission-migration#psa-migration-enable-124)

    * [Step 2: Review namespace permissions](/docs/containers?topic=containers-pod-security-admission-migration#psa-migration-namespace-perm)

    * [Step 3: Simplify and standardize PSPs](/docs/containers?topic=containers-pod-security-admission-migration#psa-migration-simplify)

    * [Step 4: Update the namespaces in your cluster](/docs/containers?topic=containers-pod-security-admission-migration#psa-migration-update-namespace)

    * [Step 5: Review the namespace creation process](/docs/containers?topic=containers-pod-security-admission-migration#psa-migration-namespace-creation)

    * [Step 6: Optional. Disable the PSP feature in the cluster](/docs/containers?topic=containers-pod-security-admission-migration#psa-migration-disable-psp)

    * [Step 7: Optional. Upgrade your cluster](/docs/containers?topic=containers-pod-security-admission-migration#psa-migration-cluster-upgrade)

* [References](/docs/containers?topic=containers-pod-security-admission-migration#psa-migration-references)


## Configure networking
{: #sitemap_configure_networking}



### VPC clusters
{: #sitemap_vpc_clusters}


[Understanding secure by default Cluster VPC Networking](/docs/containers?topic=containers-vpc-security-group-reference#vpc-security-group-reference)

* [Overview](/docs/containers?topic=containers-vpc-security-group-reference#sbd-overview)

* [Virtual private endpoint (VPE) gateways](/docs/containers?topic=containers-vpc-security-group-reference#sbd-managed-vpe-gateways)

    * [Shared VPE gateways](/docs/containers?topic=containers-vpc-security-group-reference#shared-gateways)

    * [Non-shared VPE gateways](/docs/containers?topic=containers-vpc-security-group-reference#non-shared-gateways)

    * [Accessing the cluster master VPE gateway from another VPC](/docs/containers?topic=containers-vpc-security-group-reference#non-shared-gateway-cross-vpc)

* [Managed security groups](/docs/containers?topic=containers-vpc-security-group-reference#sbd-managed-groups)

    * [Worker security group](/docs/containers?topic=containers-vpc-security-group-reference#vpc-sg-kube-clusterid)

    * [Master VPE gateway security group](/docs/containers?topic=containers-vpc-security-group-reference#vpc-sg-kube-vpegw-cluster-id)

    * [Shared VPE gateway security group](/docs/containers?topic=containers-vpc-security-group-reference#vpc-sg-kube-vpegw-vpc-id)

    * [Load balancer services security group](/docs/containers?topic=containers-vpc-security-group-reference#vpc-sg-kube-lbaas-cluster-ID)

* [User-provided {{site.data.keyword.security-groups}}](/docs/containers?topic=containers-vpc-security-group-reference#user-provided-sgs)

* [Limitations](/docs/containers?topic=containers-vpc-security-group-reference#vpc-sg-limitations)

[Understanding the IAM VPE Gateway for VPC clusters](/docs/containers?topic=containers-vpc-iam-vpe-gateway#vpc-iam-vpe-gateway)

* [Why is {{site.data.keyword.containerlong_notm}} adding an IAM VPE Gateway?](/docs/containers?topic=containers-vpc-iam-vpe-gateway#vpc-iam-vpe-why)

* [Who is affected by this change?](/docs/containers?topic=containers-vpc-iam-vpe-gateway#vpc-iam-vpe-impact)

* [Check whether your environment is affected](/docs/containers?topic=containers-vpc-iam-vpe-gateway#vpc-iam-vpe-check)

* [Before you begin](/docs/containers?topic=containers-vpc-iam-vpe-gateway#vpc-iam-vpe-prereqs)

* [Create the IAM VPE Gateway](/docs/containers?topic=containers-vpc-iam-vpe-gateway#vpc-iam-vpe-create)

* [Resolve connectivity issues](/docs/containers?topic=containers-vpc-iam-vpe-gateway#vpc-iam-vpe-resolve)

    * [Update security group rules](/docs/containers?topic=containers-vpc-iam-vpe-gateway#vpc-iam-vpe-update-sg-rules)

    * [Update custom network ACL rules](/docs/containers?topic=containers-vpc-iam-vpe-gateway#vpc-iam-vpe-update-acl-rules)

    * [Update Kubernetes and Calico network policies](/docs/containers?topic=containers-vpc-iam-vpe-gateway#vpc-iam-vpe-update-network-policies)

* [Next steps](/docs/containers?topic=containers-vpc-iam-vpe-gateway#vpc-iam-vpe-next)

[Managing outbound traffic protection in VPC clusters](/docs/containers?topic=containers-sbd-allow-outbound#sbd-allow-outbound)

* [Disabling outbound traffic protection](/docs/containers?topic=containers-sbd-allow-outbound#new-cluster-sbd)

    * [Option 1: Disabling outbound traffic protection when you create a cluster](/docs/containers?topic=containers-sbd-allow-outbound#sbd-disable-1)

    * [Option 2: Allowing outbound traffic through a custom security group](/docs/containers?topic=containers-sbd-allow-outbound#sbd-disable-2)

* [Disabling outbound traffic protection for existing clusters](/docs/containers?topic=containers-sbd-allow-outbound#existing-cluster-sbd)

    * [Option 1: Disabling outbound traffic protection from the CLI](/docs/containers?topic=containers-sbd-allow-outbound#sbd-disable-cli-option)

    * [Option 2: Adding a security group rule to the default cluster worker security group](/docs/containers?topic=containers-sbd-allow-outbound#sbd-disable-custom-sg)

* [Enabling outbound traffic protection for existing clusters](/docs/containers?topic=containers-sbd-allow-outbound#sbd-enable-existing)

* [Example scenarios for selectively allowing outbound traffic](/docs/containers?topic=containers-sbd-allow-outbound#sbd-examples)

    * [Accessing images from external container registries like DockerHub or `quay.io`](/docs/containers?topic=containers-sbd-allow-outbound#sbd-example-quay)

    * [Accessing 1.30 clusters and the web console over the VPE](/docs/containers?topic=containers-sbd-allow-outbound#sbd-example-vpe)

    * [Allowing outbound traffic for webhooks](/docs/containers?topic=containers-sbd-allow-outbound#sbd-example-webhook)

    * [Allowing outbound traffic to a public service](/docs/containers?topic=containers-sbd-allow-outbound#sbd-example-gh)

    * [Considerations for hub and spoke VPCs with outbound traffic protection](/docs/containers?topic=containers-sbd-allow-outbound#sbd-example-hubspoke)

    * [Allowing temporary traffic to the cluster API server over the public network](/docs/containers?topic=containers-sbd-allow-outbound#sbd-example-api-server-backup)

[Enabling secure by default for clusters created at 1.29 and earlier](/docs/containers?topic=containers-vpc-sbd-enable-existing#vpc-sbd-enable-existing)

* [Preparing to enable secure by default](/docs/containers?topic=containers-vpc-sbd-enable-existing#existing-cluster-sbd-prepare)

* [What happens when I enable secure by default?](/docs/containers?topic=containers-vpc-sbd-enable-existing#existing-cluster-what)

* [In what order are the changes applied?](/docs/containers?topic=containers-vpc-sbd-enable-existing#sbd-existing-update-order)

* [Enabling secure by default](/docs/containers?topic=containers-vpc-sbd-enable-existing#existing-cluster-sbd-enable)

[Creating and managing VPC security groups](/docs/containers?topic=containers-vpc-security-group-manage#vpc-security-group-manage)

* [Adding security groups during cluster creation](/docs/containers?topic=containers-vpc-security-group-manage#vpc-sg-cluster)

    * [If you only want the default security groups](/docs/containers?topic=containers-vpc-security-group-manage#default-sgs-only)

* [Viewing security groups](/docs/containers?topic=containers-vpc-security-group-manage&interface=cli#vpc-sg-cli)

* [Viewing security groups in the console](/docs/containers?topic=containers-vpc-security-group-manage&interface=ui#vpc-sg-ui)

* [Creating security group rules in the console](/docs/containers?topic=containers-vpc-security-group-manage&interface=ui#security-group-inbound-rules)

* [Creating security group rules in the command line](/docs/containers?topic=containers-vpc-security-group-manage&interface=cli#security_groups_cli)

[Controlling traffic with ACLs](/docs/containers?topic=containers-vpc-acls#vpc-acls)

* [Overview of ACLs](/docs/containers?topic=containers-vpc-acls#acls-overview)

[Controlling traffic between pods with Kubernetes policies](/docs/containers?topic=containers-vpc-kube-policies#vpc-kube-policies)

* [Isolate app services within a namespace](/docs/containers?topic=containers-vpc-kube-policies#services_one_ns)

* [Isolate app services between namespaces](/docs/containers?topic=containers-vpc-kube-policies#services_across_ns)

[Selecting a container network interface](/docs/containers?topic=containers-cni#cni)

* [Comparing Calico and OVN](/docs/containers?topic=containers-cni#cni-compare)

[Opening required ports and IP addresses in allowlists](/docs/containers?topic=containers-vpc-firewall#vpc-firewall)

* [Opening ports in a corporate allowlist](/docs/containers?topic=containers-vpc-firewall#vpc-corporate)

    * [Running `ibmcloud`, `ibmcloud ks`, and `ibmcloud cr` commands from behind an allowlist](/docs/containers?topic=containers-vpc-firewall#vpc-firewall_bx)

    * [Running `kubectl` commands from behind an allowlist](/docs/containers?topic=containers-vpc-firewall#vpc-firewall_kubectl)

    * [Running `calicoctl` commands from behind an allowlist](/docs/containers?topic=containers-vpc-firewall#vpc-firewall_calicoctl)

* [Allowing traffic from your cluster in other services' allowlists or in on-premises allowlists](/docs/containers?topic=containers-vpc-firewall#vpc-allowlist_workers)

    * [Allowing ingress from a cluster to another service](/docs/containers?topic=containers-vpc-firewall#vpc-allowlist_workers_ingress)

    * [Allowing egress to a cluster from another service](/docs/containers?topic=containers-vpc-firewall#vpc-allowlist_workers_egress)

* [Opening ports in VPC Security Groups or VPC ACLs](/docs/containers?topic=containers-vpc-firewall#vpc-opening-ports)

    * [Opening required ports in public allowlists](/docs/containers?topic=containers-vpc-firewall#vpc-firewall-public)

* [Updating IAM allowlists for {{site.data.keyword.containershort}} network zones](/docs/containers?topic=containers-vpc-firewall#iam_firewall)

[Configuring VPC subnets](/docs/containers?topic=containers-vpc-subnets#vpc-subnets)

* [Overview of VPC networking in {{site.data.keyword.containerlong_notm}}](/docs/containers?topic=containers-vpc-subnets#vpc_basics)

    * [Subnets](/docs/containers?topic=containers-vpc-subnets#vpc_basics_subnets)

    * [Public gateways](/docs/containers?topic=containers-vpc-subnets#vpc_basics_pgw)

    * [Virtual private endpoints (VPE)](/docs/containers?topic=containers-vpc-subnets#vpc_basics_vpe)

    * [Network segmentation](/docs/containers?topic=containers-vpc-subnets#vpc_basics_segmentation)

    * [VPC networking limitations](/docs/containers?topic=containers-vpc-subnets#vpc_basics_limitations)

* [Creating a VPC subnet and attaching a public gateway](/docs/containers?topic=containers-vpc-subnets#create_vpc_subnet)

    * [Creating a VPC subnet in the console](/docs/containers?topic=containers-vpc-subnets&interface=ui#create_vpc_subnet_ui)

    * [Creating a VPC subnet in the CLI](/docs/containers?topic=containers-vpc-subnets&interface=cli#create_vpc_subnet_cli)

* [Creating VPC subnets for classic access](/docs/containers?topic=containers-vpc-subnets&interface=cli#classic_access_subnets)

    * [Creating VPC subnets for classic access in the console](/docs/containers?topic=containers-vpc-subnets&interface=ui#ca_subnet_ui)

    * [Creating VPC subnets for classic access from the CLI](/docs/containers?topic=containers-vpc-subnets&interface=cli#ca_subnet_cli)

* [Restricting public network traffic to a subnet with a public gateway](/docs/containers?topic=containers-vpc-subnets&interface=cli#vpc-restrict-gateway)

[Setting up VPC VPN connectivity](/docs/containers?topic=containers-vpc-vpnaas#vpc-vpnaas)

* [Communication with resources in on-premises data centers](/docs/containers?topic=containers-vpc-vpnaas#onprem)

    * [{{site.data.keyword.vpc_short}} VPN](/docs/containers?topic=containers-vpc-vpnaas#vpc-vpn-def)

    * [{{site.data.keyword.dl_short}}](/docs/containers?topic=containers-vpc-vpnaas#vpc-directlink-def)

* [Communication with resources in other VPCs](/docs/containers?topic=containers-vpc-vpnaas#vpc-vpc)

    * [{{site.data.keyword.vpc_short}} VPN](/docs/containers?topic=containers-vpc-vpnaas#vpc-vpn-other)

    * [{{site.data.keyword.tg_full_notm}}](/docs/containers?topic=containers-vpc-vpnaas#vpc-transit-def)

* [Communication with {{site.data.keyword.cloud_notm}} classic resources](/docs/containers?topic=containers-vpc-vpnaas#vpc-classic)

    * [Create a classic-access VPC](/docs/containers?topic=containers-vpc-vpnaas#vpc-create-classic)

    * [Use {{site.data.keyword.tg_full_notm}}](/docs/containers?topic=containers-vpc-vpnaas#vpc-use-transit-gw)

[Adding static routes to worker nodes](/docs/containers?topic=containers-static-routes#static-routes)

* [About static routes](/docs/containers?topic=containers-static-routes#about-static-routes)

* [Enabling the static route add-on](/docs/containers?topic=containers-static-routes#enable-add-on)

    * [Enabling the static route add-on from the console](/docs/containers?topic=containers-static-routes#enable-add-on-console)

    * [Enabling the static route add-on with the CLI](/docs/containers?topic=containers-static-routes#enable-add-on-cli)

* [Creating static routes](/docs/containers?topic=containers-static-routes#create-route-resources)

[Configuring the cluster DNS provider](/docs/containers?topic=containers-cluster_dns#cluster_dns)

* [Autoscaling the cluster DNS provider](/docs/containers?topic=containers-cluster_dns#dns_autoscale)

* [Customizing the cluster DNS provider](/docs/containers?topic=containers-cluster_dns#dns_customize)

* [Setting up NodeLocal DNS cache](/docs/containers?topic=containers-cluster_dns#dns_cache)

    * [Enable NodeLocal DNS cache](/docs/containers?topic=containers-cluster_dns#dns_enablecache)

    * [Disable NodeLocal DNS cache](/docs/containers?topic=containers-cluster_dns#dns_disablecache)

* [Customizing NodeLocal DNS cache](/docs/containers?topic=containers-cluster_dns#dns_nodelocal_customize)

    * [Editing the `node-local-dns` ConfigMap for general configuration updates](/docs/containers?topic=containers-cluster_dns#dns_nodelocal_customize_configmap)

    * [Editing the `node-local-dns-config` ConfigMap to extend with stub domains or upstream servers](/docs/containers?topic=containers-cluster_dns#dns_nodelocal_customize_stub_upstream)

* [Setting up zone-aware DNS](/docs/containers?topic=containers-cluster_dns#dns_zone_aware)

    * [Setting up zone-aware DNS](/docs/containers?topic=containers-cluster_dns#dns_zone_aware_deploy)

    * [Disabling and deleting zone-aware DNS](/docs/containers?topic=containers-cluster_dns#dns_zone_aware_delete)


### Classic clusters
{: #sitemap_classic_clusters}


[Network policies (Classic)](/docs/containers?topic=containers-network_policies#network_policies)

* [Default Calico and Kubernetes network policies](/docs/containers?topic=containers-network_policies#default_policy)

* [Viewing network policies](/docs/containers?topic=containers-network_policies#view_policies)

* [Adding network policies](/docs/containers?topic=containers-network_policies#adding_network_policies)

* [Controlling inbound traffic to NLB or NodePort services](/docs/containers?topic=containers-network_policies#block_ingress)

* [Example Calico policies to restrict public or private network traffic](/docs/containers?topic=containers-network_policies#isolate_workers_public)

    * [Applying public network policies](/docs/containers?topic=containers-network_policies#calico-public)

    * [Applying private network policies](/docs/containers?topic=containers-network_policies#isolate_workers)

* [Controlling traffic between pods](/docs/containers?topic=containers-network_policies#isolate_services)

* [Logging denied traffic](/docs/containers?topic=containers-network_policies#log_denied)

[Opening required ports and IP addresses in your allowlist](/docs/containers?topic=containers-firewall#firewall)

* [Opening ports in a corporate allowlist](/docs/containers?topic=containers-firewall#corporate)

    * [Running `ibmcloud`, `ibmcloud ks`, and `ibmcloud cr` commands from behind an allowlist](/docs/containers?topic=containers-firewall#firewall_bx)

    * [Running `kubectl` commands from behind an allowlist](/docs/containers?topic=containers-firewall#firewall_kubectl)

    * [Running `calicoctl` commands from behind an allowlist](/docs/containers?topic=containers-firewall#firewall_calicoctl)

* [Opening ports in gateway appliance allowlists](/docs/containers?topic=containers-firewall#vyatta_firewall)

    * [Opening required ports in a public allowlist](/docs/containers?topic=containers-firewall#firewall_outbound)

    * [Opening required ports in a private allowlist](/docs/containers?topic=containers-firewall#firewall_private)

    * [Opening ports in a public or private allowlist for inbound traffic](/docs/containers?topic=containers-firewall#firewall_inbound)

* [Allowing the cluster to access resources through Calico network policies](/docs/containers?topic=containers-firewall#firewall_calico_egress)

* [Allowing traffic from your cluster in other services' allowlists or in on-premises allowlists](/docs/containers?topic=containers-firewall#firewall_workers)

* [Updating IAM allowlists for {{site.data.keyword.containershort}} network zones](/docs/containers?topic=containers-firewall#iam_firewall)

    * [Getting your {{site.data.keyword.containershort}} subnet IP addresses](/docs/containers?topic=containers-firewall#iam_cidr_ip)

[Configuring classic subnets and IP addresses](/docs/containers?topic=containers-subnets#subnets)

* [Overview of classic networking in {{site.data.keyword.containerlong_notm}}](/docs/containers?topic=containers-subnets#basics)

    * [VLANs](/docs/containers?topic=containers-subnets#basics_vlans)

    * [Subnets and IP addresses](/docs/containers?topic=containers-subnets#basics_subnets)

    * [Finding subnets provisioned in your account](/docs/containers?topic=containers-subnets#finding_subnets_account)

    * [Network segmentation](/docs/containers?topic=containers-subnets#basics_segmentation)

* [Using existing subnets to create a cluster](/docs/containers?topic=containers-subnets#subnets_custom)

* [Managing existing portable IP addresses](/docs/containers?topic=containers-subnets#managing_ips)

    * [Viewing available portable public IP addresses](/docs/containers?topic=containers-subnets#review_ip)

    * [Freeing up used IP addresses](/docs/containers?topic=containers-subnets#free)

* [Adding portable IP addresses](/docs/containers?topic=containers-subnets#adding_ips)

    * [Adding portable IPs by ordering more subnets](/docs/containers?topic=containers-subnets#request)

    * [Adding portable IPs by adding existing subnets to your cluster](/docs/containers?topic=containers-subnets#add-existing)

* [Managing subnet routing](/docs/containers?topic=containers-subnets#subnet-routing)

    * [Enabling routing between primary subnets on the same VLAN](/docs/containers?topic=containers-subnets#vlan-spanning)

    * [Managing subnet routing for gateway appliances](/docs/containers?topic=containers-subnets#vra-routing)

* [Removing subnets from a cluster](/docs/containers?topic=containers-subnets#remove-subnets)

[Changing service endpoints or VLAN connections](/docs/containers?topic=containers-cs_network_cluster#cs_network_cluster)

* [Setting up the private cloud service endpoint](/docs/containers?topic=containers-cs_network_cluster#set-up-private-se)

* [Setting up the public cloud service endpoint](/docs/containers?topic=containers-cs_network_cluster#set-up-public-se)

    * [Steps to enable the public cloud service endpoint](/docs/containers?topic=containers-cs_network_cluster#steps-set-up-public)

    * [Steps to disable the public cloud service endpoint](/docs/containers?topic=containers-cs_network_cluster#disable-public-se)

* [Switching from the public cloud service endpoint to the private cloud service endpoint](/docs/containers?topic=containers-cs_network_cluster#migrate-to-private-se)

* [Changing your worker node VLAN connections](/docs/containers?topic=containers-cs_network_cluster#change-vlans)

[Setting up classic VPN connectivity](/docs/containers?topic=containers-vpn#vpn)

* [Using a Virtual Router Appliance](/docs/containers?topic=containers-vpn#vyatta)


## Autoscale clusters
{: #sitemap_autoscale_clusters}


[Preparing your cluster for autoscaling](/docs/containers?topic=containers-cluster-scaling-classic-vpc#cluster-scaling-classic-vpc)

* [Understanding autoscaling](/docs/containers?topic=containers-cluster-scaling-classic-vpc#ca_about)

    * [What are the best practices for autoscaling?](/docs/containers?topic=containers-cluster-scaling-classic-vpc#scalable-practices)

    * [Can I change how scale-up and scale-down work?](/docs/containers?topic=containers-cluster-scaling-classic-vpc#customize-scale-up-down)

    * [Can I increase the minimum size per zone to trigger a scale up my cluster to that size?](/docs/containers?topic=containers-cluster-scaling-classic-vpc#trigger-scale-up)

    * [How is this behavior different from worker pools that are not managed by the cluster autoscaler?](/docs/containers?topic=containers-cluster-scaling-classic-vpc#scaling-pools-differences)

    * [How does GPU autoscaling work?](/docs/containers?topic=containers-cluster-scaling-classic-vpc#scaling-gpus)

    * [What are the limitations when using GPU flavors with the cluster autoscaler?](/docs/containers?topic=containers-cluster-scaling-classic-vpc#scaling-gpus-limitations)

    * [Can I autoscale multiple worker pools at once?](/docs/containers?topic=containers-cluster-scaling-classic-vpc#scalable-practices-multiple)

    * [How can I make sure that the cluster autoscaler responds to what resources my app needs?](/docs/containers?topic=containers-cluster-scaling-classic-vpc#scalable-practices-resrequests)

    * [Can I scale down a worker pool to zero (0) nodes?](/docs/containers?topic=containers-cluster-scaling-classic-vpc#scalable-practices-zero)

    * [Can I optimize my deployments for autoscaling?](/docs/containers?topic=containers-cluster-scaling-classic-vpc#scalable-practices-apps)

    * [Can I use taints and tolerations with autoscaled worker pools?](/docs/containers?topic=containers-cluster-scaling-classic-vpc#scalable-practices-taints)

* [Preparing clusters for autoscaling](/docs/containers?topic=containers-cluster-scaling-classic-vpc#prepare-autoscale-classic-vpc)

* [Next steps](/docs/containers?topic=containers-cluster-scaling-classic-vpc#autoscaling-next-steps)

[Enabling the cluster autoscaler add-on in your cluster](/docs/containers?topic=containers-cluster-scaling-install-addon#cluster-scaling-install-addon)

* [Enabling the cluster autoscaler add-on from the console](/docs/containers?topic=containers-cluster-scaling-install-addon&interface=ui#autoscaler-enable-console)

* [Enabling the cluster autoscaler add-on from the CLI](/docs/containers?topic=containers-cluster-scaling-install-addon&interface=cli#autoscaler-enable-CLI)

* [Updating the cluster autoscaler add-on](/docs/containers?topic=containers-cluster-scaling-install-addon&interface=cli#cluster-scaling-install-addon-update-addon)

* [Removing the cluster autoscaler add-on from the console](/docs/containers?topic=containers-cluster-scaling-install-addon&interface=ui#autoscaler-remove-console)

* [Removing the cluster autoscaler add-on from the CLI](/docs/containers?topic=containers-cluster-scaling-install-addon&interface=cli#autoscaler-remove-cli)

[Setting up autoscaling for your worker pools](/docs/containers?topic=containers-cluster-scaling-install-addon-enable#cluster-scaling-install-addon-enable)

* [Before you begin](/docs/containers?topic=containers-cluster-scaling-install-addon-enable#ca-before)

* [Customizing the cluster autoscaler configuration values](/docs/containers?topic=containers-cluster-scaling-install-addon-enable#ca_customize)

* [Cluster autoscaler configmap reference](/docs/containers?topic=containers-cluster-scaling-install-addon-enable#ca-configmap)

[Deploying apps to worker pools where autoscaling is enabled](/docs/containers?topic=containers-cluster-scaling-install-addon-deploy-apps#cluster-scaling-install-addon-deploy-apps)

* [Scaling up worker nodes before the worker pool has insufficient resources](/docs/containers?topic=containers-cluster-scaling-install-addon-deploy-apps#ca_scaleup)

* [Pause pods](/docs/containers?topic=containers-cluster-scaling-install-addon-deploy-apps#pause-pods-ca)

* [Horizontal pod autoscaling (HPA)](/docs/containers?topic=containers-cluster-scaling-install-addon-deploy-apps#hpca)

[Setting up horizontal pod autoscaling on GPU worker nodes](/docs/containers?topic=containers-cluster-scaling-hpa-gpu#cluster-scaling-hpa-gpu)

* [Prerequisites](/docs/containers?topic=containers-cluster-scaling-hpa-gpu#hpa-gpu-prereqs)

* [Setting up HPA](/docs/containers?topic=containers-cluster-scaling-hpa-gpu#hpa-gpu-setup)

[Rebalancing or resizing autoscaled worker pools](/docs/containers?topic=containers-ca_update_worker_node_pool#ca_update_worker_node_pool)


## Image registry
{: #sitemap_image_registry}


[Image registry](/docs/containers?topic=containers-registry#registry)

* [Planning image registries](/docs/containers?topic=containers-registry#planning_images)

* [Understanding how to authorize your cluster to pull images from a private registry](/docs/containers?topic=containers-registry#cluster_registry_auth)

    * [Default image pull secret setup](/docs/containers?topic=containers-registry#cluster_registry_auth_default)

    * [Private network connection to `icr.io` registries](/docs/containers?topic=containers-registry#cluster_registry_auth_private)

* [Updating existing clusters to use the API key image pull secret](/docs/containers?topic=containers-registry#imagePullSecret_migrate_api_key)

    * [Updating your image pull secret](/docs/containers?topic=containers-registry#update-pull-secret)

* [Using an image pull secret to access images in external private registries](/docs/containers?topic=containers-registry#other)

    * [Copying an existing image pull secret](/docs/containers?topic=containers-registry#copy_imagePullSecret)

    * [Creating an image pull secret with different IAM API key credentials](/docs/containers?topic=containers-registry#other_registry_accounts)

    * [Accessing images that are stored in other private registries](/docs/containers?topic=containers-registry#private_images)

* [Using the image pull secret to deploy containers](/docs/containers?topic=containers-registry#use_imagePullSecret)

    * [Storing the image pull secret in the Kubernetes service account for the selected namespace](/docs/containers?topic=containers-registry#store_imagePullSecret)

* [Setting up a cluster to pull entitled software](/docs/containers?topic=containers-registry#secret_entitled_software)

* [Updating an {{site.data.keyword.containerlong_notm}} containerd custom registry configuration](/docs/containers?topic=containers-registry#update_containerd_registry_config)

    * [Example daemonset to update a containerd custom registry configuration](/docs/containers?topic=containers-registry#ds-example-registry)


## Deploy apps
{: #sitemap_deploy_apps}


[Planning app deployments](/docs/containers?topic=containers-plan_deploy#plan_deploy)

* [Moving workloads to {{site.data.keyword.containerlong_notm}}](/docs/containers?topic=containers-plan_deploy#moving)

    * [What kind of apps can I run in {{site.data.keyword.containerlong_notm}}?](/docs/containers?topic=containers-plan_deploy#app_types)

    * [What are some guidelines for developing stateless, cloud-native apps?](/docs/containers?topic=containers-plan_deploy#12factor)

    * [What about serverless apps?](/docs/containers?topic=containers-plan_deploy#apps_serverless)

    * [I already have an app. How can I migrate it to {{site.data.keyword.containerlong_notm}}?](/docs/containers?topic=containers-plan_deploy#migrate_containerize)

* [Understanding Kubernetes objects for apps](/docs/containers?topic=containers-plan_deploy#kube-objects)

    * [I thought that I needed to put my app in a container. Now what's all this stuff about pods?](/docs/containers?topic=containers-plan_deploy#deploy_pods)

    * [So if I can use a pod, why do I need all these different types of objects?](/docs/containers?topic=containers-plan_deploy#deploy_objects)

    * [What type of Kubernetes objects can I make for my app?](/docs/containers?topic=containers-plan_deploy#object)

    * [What if I want my app configuration to use variables? How do I add these variables to the YAML?](/docs/containers?topic=containers-plan_deploy#variables)

    * [How can I make sure that my app has the correct resources?](/docs/containers?topic=containers-plan_deploy#resources)

    * [How can I add capabilities to my app configuration?](/docs/containers?topic=containers-plan_deploy#capabilities)

    * [How can I add IBM services to my app, such as {{site.data.keyword.watson}}?](/docs/containers?topic=containers-plan_deploy#services_ibm)

* [Planning highly available deployments](/docs/containers?topic=containers-plan_deploy#highly_available_apps)

    * [How can I increase the availability of my app?](/docs/containers?topic=containers-plan_deploy#increase_availability)

    * [How can I scale my app?](/docs/containers?topic=containers-plan_deploy#scale)

* [Versioning and updating apps](/docs/containers?topic=containers-plan_deploy#updating)

    * [How can I organize my deployments to make them easier to update and manage?](/docs/containers?topic=containers-plan_deploy#deploy_organize)

    * [What app update strategies can I use?](/docs/containers?topic=containers-plan_deploy#updating_apps_strategy)

    * [How can I automate my app deployment?](/docs/containers?topic=containers-plan_deploy#packaging)

* [Setting up service discovery](/docs/containers?topic=containers-plan_deploy#service_discovery)

    * [How can I make sure that my services are connected to the correct deployments and ready to go?](/docs/containers?topic=containers-plan_deploy#services_connected)

    * [How can I expose my services on the Internet?](/docs/containers?topic=containers-plan_deploy#services_expose_apps)

* [Securing apps](/docs/containers?topic=containers-plan_deploy#secure_apps)

* [Managing access and monitoring app health](/docs/containers?topic=containers-plan_deploy#app_plan_logmet)

    * [How can I control who has access to my app deployments?](/docs/containers?topic=containers-plan_deploy#app_plan_logmet_access)

    * [After I deploy my app, how can I monitor its health?](/docs/containers?topic=containers-plan_deploy#app_plan_logmet_monitor)

[Developing and testing apps for resiliency](/docs/containers?topic=containers-app-resiliency#app-resiliency)

* [Overview of cluster architecture and responsibilities](/docs/containers?topic=containers-app-resiliency#app-resiliency-overview)

* [How {{site.data.keyword.IBM_notm}} applies control plane patches](/docs/containers?topic=containers-app-resiliency#control-plane-patches)

* [Workload impact during control plane updates](/docs/containers?topic=containers-app-resiliency#workload-impact)

* [Simulating scenarios to test application resiliency](/docs/containers?topic=containers-app-resiliency#simulating-resiliency)

    * [Simulating a control plane patch with a control plane refresh](/docs/containers?topic=containers-app-resiliency#simulate-control-plane-refresh)

    * [Simulating network routing updates by adding and removing worker nodes](/docs/containers?topic=containers-app-resiliency#simulate-worker-routing)

* [Recommended practices for workload resiliency](/docs/containers?topic=containers-app-resiliency#resiliency-best-practices)

    * [Run multiple replicas for every workload](/docs/containers?topic=containers-app-resiliency#resiliency-replicas)

    * [Spread replicas across zones and worker nodes](/docs/containers?topic=containers-app-resiliency#resiliency-topology-spread)

    * [Configure Pod Disruption Budgets (PDBs)](/docs/containers?topic=containers-app-resiliency#resiliency-pdb)

    * [Define readiness and liveness probes](/docs/containers?topic=containers-app-resiliency#resiliency-probes)

    * [Set appropriate resource requests and limits](/docs/containers?topic=containers-app-resiliency#resiliency-resources)

    * [Implement graceful shutdown handling](/docs/containers?topic=containers-app-resiliency#resiliency-graceful-shutdown)

    * [Avoid relying on long-lived connections to the API server](/docs/containers?topic=containers-app-resiliency#resiliency-api-connections)

    * [Use retry logic and circuit breakers](/docs/containers?topic=containers-app-resiliency#resiliency-retry-logic)

* [Next steps](/docs/containers?topic=containers-app-resiliency#resiliency-next-steps)

* [Related links](/docs/containers?topic=containers-app-resiliency#resiliency-related-links)

[Building images for your apps](/docs/containers?topic=containers-images#images)

* [Deploying containers from an {{site.data.keyword.registrylong_notm}} image to the `default` Kubernetes namespace](/docs/containers?topic=containers-images#namespace)

* [Referring to the image pull secret in your pod deployment](/docs/containers?topic=containers-images#pod_imagePullSecret)

* [Pushing images to {{site.data.keyword.registrylong_notm}}](/docs/containers?topic=containers-images#push-images)

* [Managing security of images in {{site.data.keyword.registrylong_notm}} with Vulnerability Advisor](/docs/containers?topic=containers-images#va-images)

* [Setting up trusted content for container images](/docs/containers?topic=containers-images#trusted_images)

* [Enabling image security enforcement in your cluster](/docs/containers?topic=containers-images#portieris-image-sec)

    * [Enabling or disabling image security enforcement](/docs/containers?topic=containers-images#portieris-enable)

    * [Default image policies](/docs/containers?topic=containers-images#portieris-default-policies)

[Developing apps](/docs/containers?topic=containers-app#app)

* [Specifying your app requirements in your YAML file](/docs/containers?topic=containers-app#app_yaml)

    * [Basic deployment metadata](/docs/containers?topic=containers-app#metadata)

    * [Replica set](/docs/containers?topic=containers-app#replicaset)

    * [Labels](/docs/containers?topic=containers-app#label)

    * [Affinity](/docs/containers?topic=containers-app#affinity)

    * [Container image](/docs/containers?topic=containers-app#image)

    * [Port for the app's service](/docs/containers?topic=containers-app#port)

    * [Resource requests and limits](/docs/containers?topic=containers-app#resourcereq)

    * [Liveness and readiness probes](/docs/containers?topic=containers-app#probe)

    * [Pod Disruption Budget](/docs/containers?topic=containers-app#disruption-budget)

    * [Exposing the app service](/docs/containers?topic=containers-app#app-service)

    * [Configmaps for container environment variables](/docs/containers?topic=containers-app#configmap)

    * [Secrets for container environment variables](/docs/containers?topic=containers-app#secret)

    * [Persistent volumes for container storage](/docs/containers?topic=containers-app#pv)

* [Complete example deployment YAML](/docs/containers?topic=containers-app#yaml-example)

[Deploying Kubernetes-native apps in clusters](/docs/containers?topic=containers-deploy_app#deploy_app)

* [Launching the Kubernetes dashboard](/docs/containers?topic=containers-deploy_app#cli_dashboard)

    * [Launching the Kubernetes dashboard from the {{site.data.keyword.cloud_notm}} console](/docs/containers?topic=containers-deploy_app#db_gui)

    * [Launching the Kubernetes dashboard from the CLI](/docs/containers?topic=containers-deploy_app#db_cli)

* [Deploying apps with the Kubernetes dashboard](/docs/containers?topic=containers-deploy_app#app_ui)

* [Deploying apps with the CLI](/docs/containers?topic=containers-deploy_app#app_cli)

* [Deploying apps to specific worker nodes by using labels](/docs/containers?topic=containers-deploy_app#node_affinity)

* [Deploying an app on an NVIDIA GPU machine](/docs/containers?topic=containers-deploy_app#gpu_app)

    * [Prerequisites](/docs/containers?topic=containers-deploy_app#gpu-prereqs)

    * [Deploying a workload](/docs/containers?topic=containers-deploy_app#gpu-workload)

* [Installing self-managed NVIDIA GPU drivers](/docs/containers?topic=containers-deploy_app#gpu-migrate-136)

[Installing NVIDIA GPU drivers on Kubernetes 1.36 and later](/docs/containers?topic=containers-gpu-migrate-136#gpu-migrate-136)

* [What's changing?](/docs/containers?topic=containers-gpu-migrate-136#gpu-migrate-what-changed)

* [What's the impact?](/docs/containers?topic=containers-gpu-migrate-136#gpu-migrate-impact)

* [Before you begin](/docs/containers?topic=containers-gpu-migrate-136#gpu-migrate-prereqs)

* [Installing the GPU Operator on a new cluster](/docs/containers?topic=containers-gpu-migrate-136#gpu-migrate-new-cluster)

    * [Step 1: Verify cluster and worker nodes](/docs/containers?topic=containers-gpu-migrate-136#gpu-migrate-new-verify-nodes)

    * [Step 2: Install the NVIDIA GPU Operator](/docs/containers?topic=containers-gpu-migrate-136#gpu-migrate-new-install-operator)

    * [Step 3: Verify GPU operator components](/docs/containers?topic=containers-gpu-migrate-136#gpu-migrate-new-verify-operator)

    * [Step 4: Verify GPU workloads](/docs/containers?topic=containers-gpu-migrate-136#gpu-migrate-new-verify-workload)

* [Upgrading an existing cluster from version 1.35 or earlier](/docs/containers?topic=containers-gpu-migrate-136#gpu-migrate-upgrade)

    * [How the upgrade works](/docs/containers?topic=containers-gpu-migrate-136#gpu-migrate-process)

    * [Preparing your cluster for the upgrade](/docs/containers?topic=containers-gpu-migrate-136#gpu-migrate-prepare)

    * [Example 1: Single GPU node](/docs/containers?topic=containers-gpu-migrate-136#gpu-migrate-single-node)

    * [Example 2: Multiple GPU nodes](/docs/containers?topic=containers-gpu-migrate-136#gpu-migrate-multiple-nodes)

* [Next steps](/docs/containers?topic=containers-gpu-migrate-136#gpu-migrate-next-steps)

* [Related information](/docs/containers?topic=containers-gpu-migrate-136#gpu-migrate-related)

[Testing access to apps with NodePorts](/docs/containers?topic=containers-nodeport#nodeport)

* [About NodePorts](/docs/containers?topic=containers-nodeport#nodeport_planning)

* [Enabling access to an app by using a NodePort service](/docs/containers?topic=containers-nodeport#nodeport_config)

[Managing the app lifecycle](/docs/containers?topic=containers-update_app#update_app)

* [Update strategies](/docs/containers?topic=containers-update_app#updating_apps)

* [Scaling apps](/docs/containers?topic=containers-update_app#app_scaling)

* [Managing rolling deployments to update your apps](/docs/containers?topic=containers-update_app#app_rolling)

* [Setting up continuous integration and delivery](/docs/containers?topic=containers-update_app#app_cicd)

* [Copying deployments to another cluster](/docs/containers?topic=containers-update_app#copy_apps_cluster)


## Expose apps
{: #sitemap_expose_apps}


[Choosing an app exposure service](/docs/containers?topic=containers-cs_network_planning#cs_network_planning)

* [Understanding load balancing for apps through Kubernetes service discovery](/docs/containers?topic=containers-cs_network_planning#in-cluster)

* [Understanding Kubernetes service types](/docs/containers?topic=containers-cs_network_planning#external)

    * [`ClusterIP`](/docs/containers?topic=containers-cs_network_planning#cluster-ip-service)

    * [`NodePort`](/docs/containers?topic=containers-cs_network_planning#nodeport-service)

    * [`LoadBalancer`](/docs/containers?topic=containers-cs_network_planning#loadbalancer-service)

    * [`Ingress`](/docs/containers?topic=containers-cs_network_planning#ingress-service)

* [Planning public external load balancing](/docs/containers?topic=containers-cs_network_planning#public_access)

* [Choosing a deployment pattern for classic clusters](/docs/containers?topic=containers-cs_network_planning#pattern_public)

    * [NLB v1.0](/docs/containers?topic=containers-cs_network_planning#classic-nlb-1-pattern)

    * [NLB v2.0](/docs/containers?topic=containers-cs_network_planning#classic-nlb-2-pattern)

    * [Istio + NLB subdomain](/docs/containers?topic=containers-cs_network_planning#classic-nlb-with-istio-pattern)

    * [Ingress ALB](/docs/containers?topic=containers-cs_network_planning#classic-ingress-abl-pattern)

* [Choosing a deployment pattern for VPC clusters](/docs/containers?topic=containers-cs_network_planning#pattern_public_vpc)

    * [VPC load balancer](/docs/containers?topic=containers-cs_network_planning#vpc-loadbal-pattern)

    * [Istio](/docs/containers?topic=containers-cs_network_planning#vpc-istio-pattern)

    * [Ingress ALB](/docs/containers?topic=containers-cs_network_planning#vpc-ingress-alb-pattern)

* [Planning private external load balancing](/docs/containers?topic=containers-cs_network_planning#private_access)

    * [Choosing a deployment pattern for classic clusters](/docs/containers?topic=containers-cs_network_planning#pattern_private_classic)

    * [Choosing a deployment pattern for VPC clusters](/docs/containers?topic=containers-cs_network_planning#pattern_private_vpc)


### Exposing apps with VPC load balancers
{: #sitemap_exposing_apps_with_vpc_load_balancers}


[About VPC load balancers](/docs/containers?topic=containers-vpclb-about#vpclb-about)

* [Load balancer types](/docs/containers?topic=containers-vpclb-about#vpclb-types)

    * [Application load balancer for VPC](/docs/containers?topic=containers-vpclb-about#vpc-alb)

    * [Network load balancer for VPC](/docs/containers?topic=containers-vpclb-about#vpc-nlb)

* [Limitations](/docs/containers?topic=containers-vpclb-about#vpclb_limit)

[Setting up an Application Load Balancer (ALB) for VPC](/docs/containers?topic=containers-setup_vpc_alb#setup_vpc_alb)

* [Setting up a public or private VPC ALB](/docs/containers?topic=containers-setup_vpc_alb#setup_vpc_alb_pub_priv)

* [Registering a DNS record and TLS certificate](/docs/containers?topic=containers-setup_vpc_alb#vpc_lb_dns)

    * [Registering a private DNS record for a private VPC ALB](/docs/containers?topic=containers-setup_vpc_alb#vpc_alb_private_dns)

* [Annotations and specifications](/docs/containers?topic=containers-setup_vpc_alb#vpc_alb_annotations)

    * [Required annotations and specifications](/docs/containers?topic=containers-setup_vpc_alb#vpc_alb_annotations_req)

    * [Optional annotations and specifications](/docs/containers?topic=containers-setup_vpc_alb#vpc_alb_annotations_opt)

[Setting up a Network Load Balancer (NLB) for VPC](/docs/containers?topic=containers-setup_vpc_nlb#setup_vpc_nlb)

* [Setting up a public or private VPC NLB](/docs/containers?topic=containers-setup_vpc_nlb#vpc_nlb_pub_priv)

    * [Before you begin](/docs/containers?topic=containers-setup_vpc_nlb#vpc_nlb_before)

    * [Configure the `LoadBalancer` service](/docs/containers?topic=containers-setup_vpc_nlb#vpc_nlb_config)

    * [Setting up a public NLB using a port range](/docs/containers?topic=containers-setup_vpc_nlb#nlb-setup-portrange)

* [Registering a DNS record and TLS certificate](/docs/containers?topic=containers-setup_vpc_nlb#vpc_nlb_dns)

* [Annotations and specifications](/docs/containers?topic=containers-setup_vpc_nlb#vpc_nlb_annotations)

    * [Required annotations and specifications](/docs/containers?topic=containers-setup_vpc_nlb#vpc_nlb_annotations_req)

    * [Optional annotations and specifications](/docs/containers?topic=containers-setup_vpc_nlb#vpc_nlb_annotations_opt)

[Setting up a Private Path Network Load Balancer for VPC](/docs/containers?topic=containers-setup_vpc_nlb_pp#setup_vpc_nlb_pp)

* [Prerequisites](/docs/containers?topic=containers-setup_vpc_nlb_pp#vpc_nlb_pp_pre)

* [Configuring the `LoadBalancer` service](/docs/containers?topic=containers-setup_vpc_nlb_pp#vpc_nlb_pp_config)

* [Creating a Private Path service](/docs/containers?topic=containers-setup_vpc_nlb_pp#vpc_nlb_pp_setup)

* [Setting up a Virtual Private Endpoint Gateway](/docs/containers?topic=containers-setup_vpc_nlb_pp#vpc_nlb_pp_vpe)

* [Connecting to your apps through your VPE](/docs/containers?topic=containers-setup_vpc_nlb_pp#vpc_nlb_pp_vpe_con)

* [Annotations and specifications](/docs/containers?topic=containers-setup_vpc_nlb_pp#vpc_nlb_pp_annotations)

    * [Required annotations and specifications](/docs/containers?topic=containers-setup_vpc_nlb_pp#vpc_nlb_pp_annotations_req)

    * [Optional annotations and specifications](/docs/containers?topic=containers-setup_vpc_nlb_pp#vpc_nlb_pp_annotations_opt)

[Managing VPC load balancers](/docs/containers?topic=containers-vpclb_manage#vpclb_manage)

* [Persistent VPC load balancers](/docs/containers?topic=containers-vpclb_manage#vpc_lb_persist)

* [Moving a VPC load balancer from one cluster to another](/docs/containers?topic=containers-vpclb_manage#vpc_lb_move)

    * [Detaching a VPC load balancer from a cluster](/docs/containers?topic=containers-vpclb_manage#vpc_lb_move_detach)

    * [Attaching a VPC load balancer to a cluster](/docs/containers?topic=containers-vpclb_manage#vpc_lb_move_attach)

* [Health checks for load balancers](/docs/containers?topic=containers-vpclb_manage#vpc_lb_health)

    * [Customizing health checks for VPC load balancers](/docs/containers?topic=containers-vpclb_manage#vpc_lb_health_custom)

    * [Enabling TCP health checks for UDP load balancers](/docs/containers?topic=containers-vpclb_manage#vpc_lb_health_udp)

* [Changing a load balancer's subnet or zone](/docs/containers?topic=containers-vpclb_manage#lbaas_change_subnets)

[Exposing apps with load balancers for VPC](/docs/containers?topic=containers-vpc-lbaas#vpc-lbaas)

* [Loadbalancer types](/docs/containers?topic=containers-vpc-lbaas#vpc-lbaas-types)

    * [Network Load Balancer for VPC](/docs/containers?topic=containers-vpc-lbaas#nlb_vpc)

    * [Application Load Balancer for VPC](/docs/containers?topic=containers-vpc-lbaas#lb_vpc)

* [Setting up a Network Load Balancer for VPC](/docs/containers?topic=containers-vpc-lbaas#setup_vpc_nlb)

* [Setting up a public VPC NLB](/docs/containers?topic=containers-vpc-lbaas#setup_vpc_nlb_pub)

    * [Setting up an NLB using port range](/docs/containers?topic=containers-vpc-lbaas#nlb-setup-portrange)

    * [Setting up a private VPC NLB](/docs/containers?topic=containers-vpc-lbaas#setup_vpc_nlb_priv)

    * [Registering a DNS record and TLS certificate](/docs/containers?topic=containers-vpc-lbaas#vpc_nlb_dns__)

* [Setting up an Application Load Balancer for VPC](/docs/containers?topic=containers-vpc-lbaas#setup_vpc_ks_vpc_lb)

    * [Setting up a public or private VPC ALB](/docs/containers?topic=containers-vpc-lbaas#setup_vpc_alb_pub_priv)

    * [Registering a DNS record and TLS certificate](/docs/containers?topic=containers-vpc-lbaas#vpc_lb_dns)

    * [Registering a private DNS record for a private VPC ALB](/docs/containers?topic=containers-vpc-lbaas#vpc_alb_private_dns)

* [Persistent VPC load balancers](/docs/containers?topic=containers-vpc-lbaas#vpc_lb_persist)

* [Moving a VPC load balancer from one cluster to another](/docs/containers?topic=containers-vpc-lbaas#vpc_lb_move)

    * [Detaching a VPC load balancer from a cluster](/docs/containers?topic=containers-vpc-lbaas#vpc_lb_move_detach)

    * [Attaching a VPC load balancer to a cluster](/docs/containers?topic=containers-vpc-lbaas#vpc_lb_move_attach)

* [Health checks for load balancers](/docs/containers?topic=containers-vpc-lbaas#vpc_lb_health)

    * [Customizing health checks for VPC load balancers](/docs/containers?topic=containers-vpc-lbaas#vpc_lb_health_custom)

    * [Enabling TCP health checks for UDP load balancers](/docs/containers?topic=containers-vpc-lbaas#vpc_lb_health_udp)

* [Changing load balancer subnets or zones](/docs/containers?topic=containers-vpc-lbaas#lbaas_change_subnets)

* [Limitations](/docs/containers?topic=containers-vpc-lbaas#lbaas_limitations)


### Exposing apps with NGINX-Ingress
{: #sitemap_exposing_apps_with_nginx-ingress}


[Ingress-NGINX in {{site.data.keyword.cloud_notm}}](/docs/containers?topic=containers-managed-ingress-about#managed-ingress-about)

* [IBM-provided Ingress components](/docs/containers?topic=containers-managed-ingress-about#managed-ingress-components)

    * [Ingress domain](/docs/containers?topic=containers-managed-ingress-about#managed-ingress-subdomain)

    * [Ingress class](/docs/containers?topic=containers-managed-ingress-about#managed-ingress-class)

    * [Application Load Balancers (ALBs)](/docs/containers?topic=containers-managed-ingress-about#managed-ingress-albs)

    * [Default TLS certificate](/docs/containers?topic=containers-managed-ingress-about#managed-ingress-tls)

* [Getting started with Ingress](/docs/containers?topic=containers-managed-ingress-about#managed-ingress-getstarted)

[Setting up Ingress](/docs/containers?topic=containers-managed-ingress-setup#managed-ingress-setup)

* [Before you begin](/docs/containers?topic=containers-managed-ingress-setup#managed-ingress-steps-before)

* [Setup steps](/docs/containers?topic=containers-managed-ingress-setup#managed-ingress-steps)

    * [Step 1: Create a `ClusterIP` service](/docs/containers?topic=containers-managed-ingress-setup#managed-ingress-steps-clusterip)

    * [Step 2: Set up TLS termination with TLS certificates and Kubernetes secrets](/docs/containers?topic=containers-managed-ingress-setup#managed-ingress-steps-tls)

    * [Step 3: Create the Ingress resource](/docs/containers?topic=containers-managed-ingress-setup#managed-ingress-steps-resource)

    * [Step 4: Verify your Ingress setup](/docs/containers?topic=containers-managed-ingress-setup#managed-ingress-setup-verify)

* [Custom domains with Ingress](/docs/containers?topic=containers-managed-ingress-setup#ingress-custom-domain)

    * [Creating custom domains for public ALBs](/docs/containers?topic=containers-managed-ingress-setup#ingress-custom-domain-public)

    * [Creating custom domains for private ALBs](/docs/containers?topic=containers-managed-ingress-setup#ingress-custom-domain-private)

[Migrating from Ingress-NGINX to Traefik Ingress controller](/docs/containers?topic=containers-ingress-controller-migration#ingress-controller-migration)

* [Before you begin](/docs/containers?topic=containers-ingress-controller-migration#ingress-controller-migration-prereqs)

* [Strategy 1: Separate Ingress setup with different domain](/docs/containers?topic=containers-ingress-controller-migration#separate)

    * [Steps](/docs/containers?topic=containers-ingress-controller-migration#separate-steps)

* [Strategy 2: Dual load balancers with same workload](/docs/containers?topic=containers-ingress-controller-migration#dual)

    * [Steps](/docs/containers?topic=containers-ingress-controller-migration#dual-steps)

* [Strategy 3: Split DNS testing](/docs/containers?topic=containers-ingress-controller-migration#split-dns)

    * [Steps](/docs/containers?topic=containers-ingress-controller-migration#split-dns-steps)

* [Strategy 4: Direct migration](/docs/containers?topic=containers-ingress-controller-migration#direct-migration)

    * [Steps](/docs/containers?topic=containers-ingress-controller-migration#direct-migration-steps)

* [Making the switch to Traefik](/docs/containers?topic=containers-ingress-controller-migration#ingress-controller-migration-switch)

    * [Classic clusters](/docs/containers?topic=containers-ingress-controller-migration#switch-classic)

    * [VPC clusters](/docs/containers?topic=containers-ingress-controller-migration#switch-vpc)

* [Post-migration tasks](/docs/containers?topic=containers-ingress-controller-migration#post)

* [Troubleshooting](/docs/containers?topic=containers-ingress-controller-migration#ingress-controller-migration-troubleshooting)

[Managing ALBs](/docs/containers?topic=containers-ingress-alb-manage#ingress-alb-manage)

* [Updating ALBs](/docs/containers?topic=containers-ingress-alb-manage#alb-update)

    * [Enabling automatic updates](/docs/containers?topic=containers-ingress-alb-manage#autoupdate)

    * [Scheduling maintenance windows for automatic updates](/docs/containers?topic=containers-ingress-alb-manage#alb-scheduled-updates)

    * [Disabling automatic updates](/docs/containers?topic=containers-ingress-alb-manage#autoupdate_disable)

    * [Applying manual updates](/docs/containers?topic=containers-ingress-alb-manage#update-alb)

* [Choosing a supported image version](/docs/containers?topic=containers-ingress-alb-manage#alb-version-choose)

    * [Viewing supported image versions](/docs/containers?topic=containers-ingress-alb-manage#alb-version-list)

    * [Reverting to an earlier version](/docs/containers?topic=containers-ingress-alb-manage#revert-alb-version)

* [Manually scaling your ALBs](/docs/containers?topic=containers-ingress-alb-manage#scale_albs)

    * [Creating more ALBs in a zone](/docs/containers?topic=containers-ingress-alb-manage#create_alb)

    * [Changing the number of ALB pod replicas](/docs/containers?topic=containers-ingress-alb-manage#alb_replicas)

* [Dynamically scaling ALBs with autoscaler](/docs/containers?topic=containers-ingress-alb-manage#alb_replicas_autoscaler)

    * [Example commands for configuring dynamic ALB autoscaling](/docs/containers?topic=containers-ingress-alb-manage#alb_replicas_autoscaler_ex)

    * [Calculating average CPU utilization](/docs/containers?topic=containers-ingress-alb-manage#alb_scaling_average_cpu)

    * [Disabling ALB autoscaling](/docs/containers?topic=containers-ingress-alb-manage#alb_replicas_autoscaler_disable)

* [Disabling ALBs](/docs/containers?topic=containers-ingress-alb-manage#alb-disable)

* [Moving ALBs across VLANs in classic clusters](/docs/containers?topic=containers-ingress-alb-manage#migrate-alb-vlan)

* [Managing port 80 on the ALBs](/docs/containers?topic=containers-ingress-alb-manage#port80)

[Setting up a domain for your cluster](/docs/containers?topic=containers-ingress-domains#ingress-domains)

* [Accessing domains in the console](/docs/containers?topic=containers-ingress-domains&interface=ui#ingress-domains-ui-access)

* [Creating domains in the console](/docs/containers?topic=containers-ingress-domains&interface=ui#ingress-domains-ui)

    * [Domain details](/docs/containers?topic=containers-ingress-domains&interface=ui#ingress-domains-ui-details)

    * [Registration details](/docs/containers?topic=containers-ingress-domains&interface=ui#ingress-domains-ui-registration)

* [Managing your domain in the console](/docs/containers?topic=containers-ingress-domains&interface=ui#ingress-domains-ui-manage)

* [Setting up domains with the managed {{site.data.keyword.cloud_notm}} internal provider](/docs/containers?topic=containers-ingress-domains&interface=cli#ingress-domain-int)

* [Setting up domains with {{site.data.keyword.cis_full_notm}}](/docs/containers?topic=containers-ingress-domains&interface=cli#ingress-domain-cis)

    * [Set up service-to-service authorization](/docs/containers?topic=containers-ingress-domains&interface=cli#ingress-domain-cis-s2s)

    * [Create a domain](/docs/containers?topic=containers-ingress-domains&interface=cli#ingress-domain-cis-create)

* [Managing domains](/docs/containers?topic=containers-ingress-domains&interface=cli#ingress-domains-manage)

    * [Listing all domains in a cluster](/docs/containers?topic=containers-ingress-domains&interface=cli#ingress-domains-manage-view-ls)

    * [Getting the details of a single domain](/docs/containers?topic=containers-ingress-domains&interface=cli#ingress-domains-manage-view-get)

    * [Removing a domain from a cluster](/docs/containers?topic=containers-ingress-domains&interface=cli#ingress-domains-manage-rm)

    * [Updating a domain's IP addresses or hostname](/docs/containers?topic=containers-ingress-domains&interface=cli#ingress-domains-manage-update)

    * [Changing a cluster's default domain](/docs/containers?topic=containers-ingress-domains&interface=cli#ingress-domain-manage-default)

* [Managing domain secrets and certificates](/docs/containers?topic=containers-ingress-domains&interface=cli#ingress-domain-manage-secrets)

    * [Regenerating the certificate for an Ingress domain](/docs/containers?topic=containers-ingress-domains&interface=cli#ingress-domain-manage-secrets-regen)

    * [Deleting an Ingress domain secret](/docs/containers?topic=containers-ingress-domains&interface=cli#ingress-domain-manage-secrets-rm)

[Isolating Ingress resources to edge worker nodes](/docs/containers?topic=containers-edge#edge)

* [Before you begin](/docs/containers?topic=containers-edge#edge-prereqs)

* [Isolating workloads to edge worker nodes](/docs/containers?topic=containers-edge#edge-isolate)

[Customizing ALB routing](/docs/containers?topic=containers-comm-ingress-annotations#comm-ingress-annotations)

* [Adding a server port to a host header](/docs/containers?topic=containers-comm-ingress-annotations#add-sport-hheader)

* [Routing incoming requests with a private ALB](/docs/containers?topic=containers-comm-ingress-annotations#alb_id_anno)

* [Authenticating apps with {{site.data.keyword.appid_short_notm}}](/docs/containers?topic=containers-comm-ingress-annotations#app-id-authentication)

* [Setting the maximum client request body size](/docs/containers?topic=containers-comm-ingress-annotations#client-request-bodysize)

* [Enabling and disabling client response data buffering](/docs/containers?topic=containers-comm-ingress-annotations#client-response-data-buffering)

* [Customizing connect and read timeouts](/docs/containers?topic=containers-comm-ingress-annotations#custom-connect-read-timeouts)

* [Customizing error actions](/docs/containers?topic=containers-comm-ingress-annotations#custom-error-actions)

* [Changing the default HTTP and HTTPS ports](/docs/containers?topic=containers-comm-ingress-annotations#custom-http-https-ports)

* [Customizing the request header](/docs/containers?topic=containers-comm-ingress-annotations#custom-request-header)

* [Customizing the response header](/docs/containers?topic=containers-comm-ingress-annotations#custom-response-header)

* [Adding path definitions to external services](/docs/containers?topic=containers-comm-ingress-annotations#external-services-path)

* [Redirecting insecure requests](/docs/containers?topic=containers-comm-ingress-annotations#http-redirects-https)

* [Enabling and disabling HTTP Strict Transport Security](/docs/containers?topic=containers-comm-ingress-annotations#http-strict-transport-security)

* [Setting a maximum number of keepalive requests](/docs/containers?topic=containers-comm-ingress-annotations#keepalive-requests)

* [Setting a maximum keepalive request timeout](/docs/containers?topic=containers-comm-ingress-annotations#keepalive-request-timeout)

* [Setting a maximum number of large client header buffers](/docs/containers?topic=containers-comm-ingress-annotations#large-client-header-buffers)

* [Modifying how the ALB matches the request URI](/docs/containers?topic=containers-comm-ingress-annotations#location-modifier)

* [Adding custom location block configurations](/docs/containers?topic=containers-comm-ingress-annotations#location-snippets)

* [Configuring mutual authentication](/docs/containers?topic=containers-comm-ingress-annotations#mutual-authentication)

* [Configuring proxy buffer size](/docs/containers?topic=containers-comm-ingress-annotations#proxy-buffer-size)

* [Configuring proxy buffer numbers](/docs/containers?topic=containers-comm-ingress-annotations#config-proxy-buffers)

* [Configuring busy proxy buffer size](/docs/containers?topic=containers-comm-ingress-annotations#proxy-busy-buffer-size)

* [Configuring when an ALB can pass a request](/docs/containers?topic=containers-comm-ingress-annotations#proxy-next-upstream)

* [Rate limiting](/docs/containers?topic=containers-comm-ingress-annotations#rate-limiting)

* [Removing the response header](/docs/containers?topic=containers-comm-ingress-annotations#response-header-removal)

* [Rewriting paths](/docs/containers?topic=containers-comm-ingress-annotations#alb-rewrite-paths)

* [Customizing server block configurations](/docs/containers?topic=containers-comm-ingress-annotations#server-snippets-custom)

* [Routing incoming network traffic](/docs/containers?topic=containers-comm-ingress-annotations#session-affinity-cookies)

* [Allowing SSL services support to encrypt traffic](/docs/containers?topic=containers-comm-ingress-annotations#ssl-services-support)

* [Accessing apps with non-standard TCP ports](/docs/containers?topic=containers-comm-ingress-annotations#tcp-ports-non-standard)

* [Setting a maximum number of upstream keepalive requests](/docs/containers?topic=containers-comm-ingress-annotations#upstream-keepalive-requests)

* [Setting the maximum upstream keepalive timeout](/docs/containers?topic=containers-comm-ingress-annotations#upstream-keepalive-timeout)

* [Customizing the ALB deployment](/docs/containers?topic=containers-comm-ingress-annotations#comm-customize-deploy)

    * [Creating a ConfigMap to customize the Ingress deployment](/docs/containers?topic=containers-comm-ingress-annotations#create-ingress-configmap-custom)

* [Customizing the Ingress class](/docs/containers?topic=containers-comm-ingress-annotations#-custom-ingress-class)

* [Adding {{site.data.keyword.appid_short_notm}} authentication to apps](/docs/containers?topic=containers-comm-ingress-annotations#app-id-auth)

    * [Upgrading ALB OAuth Proxy add-on](/docs/containers?topic=containers-comm-ingress-annotations#upgrading-alb-oauth-proxy-add-on)

* [Preserving the source IP address](/docs/containers?topic=containers-comm-ingress-annotations#preserve_source_ip)

    * [Enabling the PROXY protocol in VPC clusters](/docs/containers?topic=containers-comm-ingress-annotations#preserve_source_ip_vpc)

    * [Changing the `externalTrafficPolicy` in classic clusters](/docs/containers?topic=containers-comm-ingress-annotations#preserve_source_ip_classic)

* [Configuring SSL protocols and SSL ciphers at the HTTP level](/docs/containers?topic=containers-comm-ingress-annotations#ssl_protocols_ciphers)

* [Sending your custom certificate to legacy clients](/docs/containers?topic=containers-comm-ingress-annotations#default_server_cert)

* [Fine-tuning connection handling](/docs/containers?topic=containers-comm-ingress-annotations#ingress-configure-connection-handling)

    * [Adjusting timeouts](/docs/containers?topic=containers-comm-ingress-annotations#adjusting-timeouts)

* [Tuning ALB performance](/docs/containers?topic=containers-comm-ingress-annotations#perf_tuning)

    * [Enabling log buffering and flush timeout](/docs/containers?topic=containers-comm-ingress-annotations#access-log)

    * [Changing the number or duration of keepalive connections](/docs/containers?topic=containers-comm-ingress-annotations#keepalive_time)

    * [Changing the number of simultaneous connections or worker processes](/docs/containers?topic=containers-comm-ingress-annotations#worker_processes_connections)

    * [Changing the number of open files for worker processes](/docs/containers?topic=containers-comm-ingress-annotations#max-worker-files)

    * [Tuning kernel performance](/docs/containers?topic=containers-comm-ingress-annotations#ingress_kernel)

[Observing Kubernetes Ingress](/docs/containers?topic=containers-cs_ingress_monitor#cs_ingress_monitor)

* [Setting up monitoring with {{site.data.keyword.mon_full_notm}}](/docs/containers?topic=containers-cs_ingress_monitor#ingress_health_mon)


### Exposing apps with Traefik Ingress
{: #sitemap_exposing_apps_with_traefik_ingress}


[Traefik Ingress in {{site.data.keyword.cloud_notm}}](/docs/containers?topic=containers-managed-traefik-ingress-about#managed-traefik-ingress-about)

* [IBM-provided Ingress components](/docs/containers?topic=containers-managed-traefik-ingress-about#traefik-managed-ingress-components)

    * [Ingress domain](/docs/containers?topic=containers-managed-traefik-ingress-about#traefik-managed-ingress-subdomain)

    * [Ingress class](/docs/containers?topic=containers-managed-traefik-ingress-about#traefik-managed-ingress-class)

    * [Application Load Balancers (ALBs)](/docs/containers?topic=containers-managed-traefik-ingress-about#traefik-managed-ingress-albs)

    * [Default TLS certificate](/docs/containers?topic=containers-managed-traefik-ingress-about#traefik-managed-ingress-tls)

* [Getting started with Ingress](/docs/containers?topic=containers-managed-traefik-ingress-about#traefik-managed-ingress-getstarted)

[Moving from Ingress-NGINX to Traefik on {{site.data.keyword.cloud_notm}}](/docs/containers?topic=containers-managed-ingress-move-traefik#managed-ingress-move-traefik)

* [Comparing Ingress-NGINX to Traefik on {{site.data.keyword.cloud_notm}}](/docs/containers?topic=containers-managed-ingress-move-traefik#comparing-ingress-nginx-to-traefik)

* [Behaviors to consider during migration](/docs/containers?topic=containers-managed-ingress-move-traefik#managed-traefik-move-behaviors)

    * [DNS handling on classic clusters](/docs/containers?topic=containers-managed-ingress-move-traefik#move-traefik-dns-classic)

    * [Default Ingress Class handling](/docs/containers?topic=containers-managed-ingress-move-traefik#move-traefik-default-ingress-class)

[Setting up Ingress](/docs/containers?topic=containers-managed-traefik-ingress-setup#managed-traefik-ingress-setup)

* [Before you begin](/docs/containers?topic=containers-managed-traefik-ingress-setup#managed-traefik-ingress-steps-before)

* [Setup steps](/docs/containers?topic=containers-managed-traefik-ingress-setup#managed-traefik-ingress-steps)

    * [Step 1: Create a `ClusterIP` service](/docs/containers?topic=containers-managed-traefik-ingress-setup#managed-traefik-ingress-steps-clusterip)

    * [Step 2: Set up TLS termination with TLS certificates and Kubernetes secrets](/docs/containers?topic=containers-managed-traefik-ingress-setup#managed-traefik-ingress-steps-tls)

    * [Step 3: Create the Ingress resource](/docs/containers?topic=containers-managed-traefik-ingress-setup#managed-traefik-ingress-steps-resource)

    * [Step 4: Verify your Ingress setup](/docs/containers?topic=containers-managed-traefik-ingress-setup#managed-traefik-ingress-setup-verify)

* [Traefik CRDs](/docs/containers?topic=containers-managed-traefik-ingress-setup#traefik-crds)

* [Ingress-NGINX annotations support in Traefik](/docs/containers?topic=containers-managed-traefik-ingress-setup#ingress-nginx-annotations-support-in-traefik)

* [Custom domains with Ingress](/docs/containers?topic=containers-managed-traefik-ingress-setup#ingress-custom-domain)

    * [Creating custom domains for public ALBs](/docs/containers?topic=containers-managed-traefik-ingress-setup#ingress-custom-domain-public)

    * [Creating custom domains for private ALBs](/docs/containers?topic=containers-managed-traefik-ingress-setup#ingress-custom-domain-private)

[Setting up a domain for your cluster](/docs/containers?topic=containers-ingress-domains#ingress-domains)

* [Accessing domains in the console](/docs/containers?topic=containers-ingress-domains&interface=ui#ingress-domains-ui-access)

* [Creating domains in the console](/docs/containers?topic=containers-ingress-domains&interface=ui#ingress-domains-ui)

    * [Domain details](/docs/containers?topic=containers-ingress-domains&interface=ui#ingress-domains-ui-details)

    * [Registration details](/docs/containers?topic=containers-ingress-domains&interface=ui#ingress-domains-ui-registration)

* [Managing your domain in the console](/docs/containers?topic=containers-ingress-domains&interface=ui#ingress-domains-ui-manage)

* [Setting up domains with the managed {{site.data.keyword.cloud_notm}} internal provider](/docs/containers?topic=containers-ingress-domains&interface=cli#ingress-domain-int)

* [Setting up domains with {{site.data.keyword.cis_full_notm}}](/docs/containers?topic=containers-ingress-domains&interface=cli#ingress-domain-cis)

    * [Set up service-to-service authorization](/docs/containers?topic=containers-ingress-domains&interface=cli#ingress-domain-cis-s2s)

    * [Create a domain](/docs/containers?topic=containers-ingress-domains&interface=cli#ingress-domain-cis-create)

* [Managing domains](/docs/containers?topic=containers-ingress-domains&interface=cli#ingress-domains-manage)

    * [Listing all domains in a cluster](/docs/containers?topic=containers-ingress-domains&interface=cli#ingress-domains-manage-view-ls)

    * [Getting the details of a single domain](/docs/containers?topic=containers-ingress-domains&interface=cli#ingress-domains-manage-view-get)

    * [Removing a domain from a cluster](/docs/containers?topic=containers-ingress-domains&interface=cli#ingress-domains-manage-rm)

    * [Updating a domain's IP addresses or hostname](/docs/containers?topic=containers-ingress-domains&interface=cli#ingress-domains-manage-update)

    * [Changing a cluster's default domain](/docs/containers?topic=containers-ingress-domains&interface=cli#ingress-domain-manage-default)

* [Managing domain secrets and certificates](/docs/containers?topic=containers-ingress-domains&interface=cli#ingress-domain-manage-secrets)

    * [Regenerating the certificate for an Ingress domain](/docs/containers?topic=containers-ingress-domains&interface=cli#ingress-domain-manage-secrets-regen)

    * [Deleting an Ingress domain secret](/docs/containers?topic=containers-ingress-domains&interface=cli#ingress-domain-manage-secrets-rm)

[Isolating Ingress resources to edge worker nodes](/docs/containers?topic=containers-edge#edge)

* [Before you begin](/docs/containers?topic=containers-edge#edge-prereqs)

* [Isolating workloads to edge worker nodes](/docs/containers?topic=containers-edge#edge-isolate)

* [Next steps](/docs/containers?topic=containers-edge#next)

[Customizing ALB routing](/docs/containers?topic=containers-traefik-ingress-customization#traefik-ingress-customization)

* [Adding a server port to a host header](/docs/containers?topic=containers-traefik-ingress-customization#add-serverport-header)

* [Routing incoming requests with a private ALB](/docs/containers?topic=containers-traefik-ingress-customization#alb_id_anno)

* [Authenticating apps with {{site.data.keyword.appid_short_notm}}](/docs/containers?topic=containers-traefik-ingress-customization#app-id-authentication)

* [Setting the maximum client request body size](/docs/containers?topic=containers-traefik-ingress-customization#client-request-bodysize)

* [Enabling client response data buffering](/docs/containers?topic=containers-traefik-ingress-customization#client-response-data-buffering)

* [Adjusting timeouts](/docs/containers?topic=containers-traefik-ingress-customization#adjusting-timeouts)

* [Customizing error actions](/docs/containers?topic=containers-traefik-ingress-customization#custom-error-actions)

* [Changing the default HTTP and HTTPS ports](/docs/containers?topic=containers-traefik-ingress-customization#custom-http-https-ports)

* [Customizing the request header](/docs/containers?topic=containers-traefik-ingress-customization#custom-request-header)

* [Customizing the response header](/docs/containers?topic=containers-traefik-ingress-customization#custom-response-header)

* [Redirecting insecure requests](/docs/containers?topic=containers-traefik-ingress-customization#http-redirects-https)

* [Enabling and disabling HTTP Strict Transport Security](/docs/containers?topic=containers-traefik-ingress-customization#http-strict-transport-security)

* [Modifying how the ALB matches the request URI](/docs/containers?topic=containers-traefik-ingress-customization#location-modifier)

* [Configuring mutual authentication](/docs/containers?topic=containers-traefik-ingress-customization#mutual-authentication)

* [Configuring retry behavior for upstream requests](/docs/containers?topic=containers-traefik-ingress-customization#proxy-next-upstream)

* [Rate limiting](/docs/containers?topic=containers-traefik-ingress-customization#rate-limiting)

* [Rewriting paths](/docs/containers?topic=containers-traefik-ingress-customization#alb-rewrite-paths)

* [Routing traffic with sticky cookies](/docs/containers?topic=containers-traefik-ingress-customization#session-affinity-cookies)

* [Encrypting traffic between your app and the ALB](/docs/containers?topic=containers-traefik-ingress-customization#ssl-services-support)

* [Customizing the ALB deployment](/docs/containers?topic=containers-traefik-ingress-customization#comm-customize-deploy)

* [Customizing the Ingress class](/docs/containers?topic=containers-traefik-ingress-customization#custom-ingress-class)

* [Adding {{site.data.keyword.appid_short_notm}} authentication to apps](/docs/containers?topic=containers-traefik-ingress-customization#app-id-auth)

* [Upgrading the ALB OAuth Proxy add-on](/docs/containers?topic=containers-traefik-ingress-customization#upgrading-alb-oauth-proxy-add-on)

* [Preserving the source IP address](/docs/containers?topic=containers-traefik-ingress-customization#preserve_source_ip)

    * [Enabling the PROXY protocol in VPC clusters](/docs/containers?topic=containers-traefik-ingress-customization#preserve_source_ip_vpc)

    * [Changing the `externalTrafficPolicy` in classic clusters](/docs/containers?topic=containers-traefik-ingress-customization#preserve_source_ip_classic)

* [Configuring TLS protocols and ciphers](/docs/containers?topic=containers-traefik-ingress-customization#ssl_protocols_ciphers)

* [Sending your custom certificate to legacy clients](/docs/containers?topic=containers-traefik-ingress-customization#default_server_cert)

* [Tuning ALB performance](/docs/containers?topic=containers-traefik-ingress-customization#perf_tuning)

* [Next steps](/docs/containers?topic=containers-traefik-ingress-customization#traefik-ingress-customization-next)

* [Related links](/docs/containers?topic=containers-traefik-ingress-customization#traefik-ingress-customization-related)

[Managing ALBs](/docs/containers?topic=containers-traefik-ingress-alb-manage#traefik-ingress-alb-manage)

* [Updating ALBs](/docs/containers?topic=containers-traefik-ingress-alb-manage#alb-update)

    * [Enabling automatic updates](/docs/containers?topic=containers-traefik-ingress-alb-manage#autoupdate)

    * [Scheduling maintenance windows for automatic updates](/docs/containers?topic=containers-traefik-ingress-alb-manage#alb-scheduled-updates)

    * [Disabling automatic updates](/docs/containers?topic=containers-traefik-ingress-alb-manage#autoupdate_disable)

    * [Applying manual updates](/docs/containers?topic=containers-traefik-ingress-alb-manage#update-alb)

* [Choosing a supported image version](/docs/containers?topic=containers-traefik-ingress-alb-manage#alb-version-choose)

    * [Viewing supported image versions](/docs/containers?topic=containers-traefik-ingress-alb-manage#alb-version-list)

    * [Reverting to an earlier version](/docs/containers?topic=containers-traefik-ingress-alb-manage#revert-alb-version)

* [Manually scaling your ALBs](/docs/containers?topic=containers-traefik-ingress-alb-manage#scale_albs)

    * [Creating more ALBs in a zone](/docs/containers?topic=containers-traefik-ingress-alb-manage#create_alb)

    * [Changing the number of ALB pod replicas](/docs/containers?topic=containers-traefik-ingress-alb-manage#alb_replicas)

* [Dynamically scaling ALBs with autoscaler](/docs/containers?topic=containers-traefik-ingress-alb-manage#alb_replicas_autoscaler)

    * [Example commands for configuring dynamic ALB autoscaling](/docs/containers?topic=containers-traefik-ingress-alb-manage#alb_replicas_autoscaler_ex)

    * [Calculating average CPU utilization](/docs/containers?topic=containers-traefik-ingress-alb-manage#alb_scaling_average_cpu)

    * [Disabling ALB autoscaling](/docs/containers?topic=containers-traefik-ingress-alb-manage#alb_replicas_autoscaler_disable)

* [Disabling ALBs](/docs/containers?topic=containers-traefik-ingress-alb-manage#alb-disable)

* [Moving ALBs across VLANs in classic clusters](/docs/containers?topic=containers-traefik-ingress-alb-manage#migrate-alb-vlan)

* [Managing port 80 on the ALBs](/docs/containers?topic=containers-traefik-ingress-alb-manage#port80)

[Observing Traefik Ingress](/docs/containers?topic=containers-cs_traefik_ingress_monitor#cs_traefik_ingress_monitor)

* [Setting up monitoring with {{site.data.keyword.mon_full_notm}}](/docs/containers?topic=containers-cs_traefik_ingress_monitor#traefik_ingress_health_mon)


### Managing certificates and secrets
{: #sitemap_managing_certificates_and_secrets}


[Managing TLS and non-TLS certificates and secrets](/docs/containers?topic=containers-secrets#secrets)

* [Managing TLS certificates and secrets with Ingress](/docs/containers?topic=containers-secrets#tls)

    * [Setting up TLS secrets for the IBM-provided Ingress subdomain](/docs/containers?topic=containers-secrets#tls-default)

    * [Setting up TLS secrets for custom subdomains](/docs/containers?topic=containers-secrets#tls-custom)

* [Managing non-TLS secrets](/docs/containers?topic=containers-secrets#non-tls)

    * [Creating a non-TLS secret in your cluster](/docs/containers?topic=containers-secrets#non-tls-create)

    * [Managing non-TLS secret fields](/docs/containers?topic=containers-secrets#non-tls-field)

* [Secrets FAQ](/docs/containers?topic=containers-secrets#secrets-faq)

[Setting up {{site.data.keyword.secrets-manager_short}} in your {{site.data.keyword.containershort}} cluster](/docs/containers?topic=containers-secrets-mgr#secrets-mgr)

* [About {{site.data.keyword.secrets-manager_short}}](/docs/containers?topic=containers-secrets-mgr#secrets-mgr_about)

    * [What functionality can I gain with {{site.data.keyword.secrets-manager_short}}?](/docs/containers?topic=containers-secrets-mgr#secrets-mgr_about_functionality)

* [{{site.data.keyword.secrets-manager_short}} FAQ](/docs/containers?topic=containers-secrets-mgr#secrets-mgr_migration_faq)

* [Setting up your {{site.data.keyword.secrets-manager_short}} instance](/docs/containers?topic=containers-secrets-mgr#secrets-mgr_setup)

    * [Enable service-to-service communication](/docs/containers?topic=containers-secrets-mgr#secrets-mgr_setup_s2s)

    * [Create a {{site.data.keyword.secrets-manager_short}} instance](/docs/containers?topic=containers-secrets-mgr#secrets-mgr_setup_create)

    * [Register your {{site.data.keyword.secrets-manager_short}} instance to your cluster](/docs/containers?topic=containers-secrets-mgr#secrets-mgr_setup_register)

    * [Set a default {{site.data.keyword.secrets-manager_short}} instance and regenerate your secrets](/docs/containers?topic=containers-secrets-mgr#secrets-mgr_setup_default)

* [Controlling access to your secrets with secret groups](/docs/containers?topic=containers-secrets-mgr#secrets-mgr_groups)

* [Registering a {{site.data.keyword.secrets-manager_short}} instance when creating a cluster](/docs/containers?topic=containers-secrets-mgr#secrets-mgr_cluster_create)


### Exposing apps with Classic load balancers
{: #sitemap_exposing_apps_with_classic_load_balancers}


[Quick start for load balancers](/docs/containers?topic=containers-loadbalancer-qs#loadbalancer-qs)

* [Exposing an app by using an NLB in a classic cluster](/docs/containers?topic=containers-loadbalancer-qs#lb_qs_classic)

* [Exposing an app by using a VPC load balancer in a VPC cluster](/docs/containers?topic=containers-loadbalancer-qs#lb_qs_vpc)

[Classic: About network load balancers (NLBs)](/docs/containers?topic=containers-loadbalancer-about#loadbalancer-about)

* [Comparison of basic and DSR load balancing in version 1.0 and 2.0 NLBs](/docs/containers?topic=containers-loadbalancer-about#comparison-lbs)

* [Components and architecture of an NLB 1.0](/docs/containers?topic=containers-loadbalancer-about#v1_planning)

    * [Traffic flow in a single-zone cluster](/docs/containers?topic=containers-loadbalancer-about#v1_single)

    * [Traffic flow in a multizone cluster](/docs/containers?topic=containers-loadbalancer-about#v1_multi)

* [Components and architecture of an NLB 2.0](/docs/containers?topic=containers-loadbalancer-about#planning_ipvs)

    * [Traffic flow in a single-zone cluster](/docs/containers?topic=containers-loadbalancer-about#ipvs_single)

    * [Traffic flow in a multizone cluster](/docs/containers?topic=containers-loadbalancer-about#ipvs_multi)

[Classic: Setting up basic load balancing with an NLB 1.0](/docs/containers?topic=containers-loadbalancer#loadbalancer)

* [Setting up an NLB 1.0 in a multizone cluster](/docs/containers?topic=containers-loadbalancer#multi_zone_config)

    * [Before you begin](/docs/containers?topic=containers-loadbalancer#multi_zone_config_prereqs)

* [Setting up an NLB 1.0 in a single-zone cluster](/docs/containers?topic=containers-loadbalancer#lb_config)

    * [Before you begin](/docs/containers?topic=containers-loadbalancer#lb_config_prereqs)

* [Enabling source IP preservation](/docs/containers?topic=containers-loadbalancer#lb_source_ip)

    * [Adding edge node affinity rules and tolerations](/docs/containers?topic=containers-loadbalancer#lb_edge_nodes)

    * [Adding affinity rules for multiple public or private VLANs](/docs/containers?topic=containers-loadbalancer#edge_nodes_multiple_vlans)

[Classic: Setting up DSR load balancing with an NLB 2.0](/docs/containers?topic=containers-loadbalancer-v2#loadbalancer-v2)

* [Prerequisites](/docs/containers?topic=containers-loadbalancer-v2#ipvs_provision)

* [Setting up an NLB 2.0 in a multizone cluster](/docs/containers?topic=containers-loadbalancer-v2#ipvs_multi_zone_config)

    * [Before you begin](/docs/containers?topic=containers-loadbalancer-v2#ipvs_multi_zone_config_prereqs)

* [Setting up an NLB 2.0 in a single-zone cluster](/docs/containers?topic=containers-loadbalancer-v2#ipvs_single_zone_config)

    * [Before you begin](/docs/containers?topic=containers-loadbalancer-v2#ipvs_single_zone_config_prereqs)

* [Scheduling algorithms](/docs/containers?topic=containers-loadbalancer-v2#scheduling)

    * [Supported scheduling algorithms](/docs/containers?topic=containers-loadbalancer-v2#scheduling_supported)

    * [Unsupported scheduling algorithms](/docs/containers?topic=containers-loadbalancer-v2#scheduling_unsupported)

[Isolating Classic NLBs to edge worker nodes](/docs/containers?topic=containers-edge-nlb-classic#edge-nlb-classic)

* [Before you begin](/docs/containers?topic=containers-edge-nlb-classic#edge-nlb-classic-prereqs)

[Isolating network workloads to edge nodes in VPC clusters](/docs/containers?topic=containers-edge-vpc-workloads#edge-vpc-workloads)

* [Prerequisites](/docs/containers?topic=containers-edge-vpc-workloads#edge-vpc-workloads-pre)

* [Isolating workloads to edge nodes](/docs/containers?topic=containers-edge-vpc-workloads#edge-vpc-workloads-steps)

* [Next steps](/docs/containers?topic=containers-edge-vpc-workloads#edge-workloads-vpc-next)

[Registering a DNS subdomain for an NLB](/docs/containers?topic=containers-loadbalancer_hostname#loadbalancer_hostname)

* [Registering NLB IPs with a DNS subdomain](/docs/containers?topic=containers-loadbalancer_hostname#loadbalancer_hostname_dns)

* [Understanding the subdomain format](/docs/containers?topic=containers-loadbalancer_hostname#loadbalancer_hostname_format)

* [Enable health checks on a subdomain by creating a health monitor](/docs/containers?topic=containers-loadbalancer_hostname#loadbalancer_hostname_monitor)

    * [Updating and removing IPs and monitors from subdomains](/docs/containers?topic=containers-loadbalancer_hostname#loadbalancer_hostname_delete)


## Use the Headlamp dashboard add-on
{: #sitemap_use_the_headlamp_dashboard_add-on}


[Setting up the Headlamp add-on](/docs/containers?topic=containers-headlamp-addon#headlamp-addon)

* [Understanding the Headlamp add-on](/docs/containers?topic=containers-headlamp-addon#headlamp-addon-about)

* [Prerequisites](/docs/containers?topic=containers-headlamp-addon#headlamp-prereqs)

* [Installing the Headlamp add-on](/docs/containers?topic=containers-headlamp-addon#headlamp-install)

    * [Installing the Headlamp add-on with the CLI](/docs/containers?topic=containers-headlamp-addon#headlamp-install-cli)

* [Accessing the Headlamp dashboard](/docs/containers?topic=containers-headlamp-addon#headlamp-access)

* [Migrating from kubernetes-dashboard](/docs/containers?topic=containers-headlamp-addon#headlamp-migrate-kube-dashboard)

* [Understanding Headlamp authentication](/docs/containers?topic=containers-headlamp-addon#headlamp-auth)

* [Updating the Headlamp add-on](/docs/containers?topic=containers-headlamp-addon#headlamp-update)

* [Disabling the Headlamp add-on](/docs/containers?topic=containers-headlamp-addon#headlamp-disable)

    * [Disabling the Headlamp add-on with the CLI](/docs/containers?topic=containers-headlamp-addon#headlamp-disable-cli)

* [Accessing Headlamp over private ingress on VPC clusters](/docs/containers?topic=containers-headlamp-addon#headlamp-private-ingress)

* [Exposing Headlamp with the Istio ingress gateway](/docs/containers?topic=containers-headlamp-addon#headlamp-istio)

    * [Before you begin](/docs/containers?topic=containers-headlamp-addon#headlamp-istio-before)

* [Kubernetes resources created by the addon](/docs/containers?topic=containers-headlamp-addon#headlamp-k8s-resources)

* [Enable OIDC for Headlamp add-on over public endpoints](/docs/containers?topic=containers-headlamp-addon#headlamp-oidc-override)

* [Troubleshooting the Headlamp add-on](/docs/containers?topic=containers-headlamp-addon#headlamp-troubleshooting)

    * [Cannot access the Headlamp dashboard](/docs/containers?topic=containers-headlamp-addon#headlamp-ts-access)

    * [Authentication fails](/docs/containers?topic=containers-headlamp-addon#headlamp-ts-auth)

    * [Pods are not running](/docs/containers?topic=containers-headlamp-addon#headlamp-ts-pods)


## Set up Istio service mesh
{: #sitemap_set_up_istio_service_mesh}


[Getting started with Istio](/docs/containers?topic=containers-istio-qs#istio-qs)

* [Step 1: Enable the Istio add-on](/docs/containers?topic=containers-istio-qs#istio-qs-1)

* [Step 2: Set up the BookInfo sample app](/docs/containers?topic=containers-istio-qs#istio-qs-2)

* [Step 3: Simulate a phased rollout of BookInfo](/docs/containers?topic=containers-istio-qs#istio-qs-3)

* [Step 4: Monitor BookInfo with {{site.data.keyword.mon_full_notm}}](/docs/containers?topic=containers-istio-qs#istio-qs-4)

* [Step 5: Secure in-cluster traffic by enabling mTLS](/docs/containers?topic=containers-istio-qs#mtls-qs)

[About the managed Istio add-on](/docs/containers?topic=containers-istio-about#istio-about)

* [What is Istio?](/docs/containers?topic=containers-istio-about#istio_ov_what_is)

* [What is Istio on {{site.data.keyword.containerlong_notm}}?](/docs/containers?topic=containers-istio-about#istio_ov_addon)

    * [What does this look like in my cluster?](/docs/containers?topic=containers-istio-about#istio-addon-resources)

    * [How does the update process work?](/docs/containers?topic=containers-istio-about#istio-addon-update)

* [What comes with the Istio add-on?](/docs/containers?topic=containers-istio-about#istio_ov_components)

* [Limitations](/docs/containers?topic=containers-istio-about#istio_limitations)

[Setting up the Istio managed add-on](/docs/containers?topic=containers-istio#istio)

* [Removing other Istio installations from a cluster](/docs/containers?topic=containers-istio#istio_uninstall_other)

* [Installing the Istio add-on](/docs/containers?topic=containers-istio#istio_install)

    * [Installing the Istio add-on from the console](/docs/containers?topic=containers-istio&interface=ui#istio_install_console)

    * [Installing the Istio add-on with the CLI](/docs/containers?topic=containers-istio&interface=cli#istio_install_cli)

    * [Installing the `istioctl` CLI](/docs/containers?topic=containers-istio&interface=cli#istioctl)

* [Customizing the Istio installation](/docs/containers?topic=containers-istio&interface=cli#customize)

* [Migrating from the Istio add-on to community Istio](/docs/containers?topic=containers-istio&interface=cli#migrate)

    * [Step 1: Disabling the Istio add-on from the console](/docs/containers?topic=containers-istio&interface=ui#migrate_disable_ui)

    * [Step 1: Disabling the Istio add-ons from the CLI](/docs/containers?topic=containers-istio&interface=cli#migrate_disable_cli)

    * [Step 2: Scale down the Istio operator](/docs/containers?topic=containers-istio&interface=cli#migrate_scale_operator)

    * [Step 3: Saving resources](/docs/containers?topic=containers-istio&interface=cli#migrate_resources)

    * [Step 4: Changing the installer of the IOPs](/docs/containers?topic=containers-istio&interface=cli#migrate_installer)

    * [Step 5: Removing the Istio operator and IOPs](/docs/containers?topic=containers-istio&interface=cli#migrate_uninstall_operator)

    * [Step 6: Removing the ConfigMap](/docs/containers?topic=containers-istio&interface=cli#migrate_configmap)

* [Uninstalling the Istio add-on](/docs/containers?topic=containers-istio&interface=cli#istio_uninstall)

    * [Step 1: Saving resources before uninstallation](/docs/containers?topic=containers-istio&interface=cli#uninstall_resources)

    * [Step 2: Uninstalling the Istio add-on](/docs/containers?topic=containers-istio&interface=cli#istio_uninstall_addon)

    * [Step 3: Removing resources](/docs/containers?topic=containers-istio&interface=cli#istio_remove_resources)

    * [Step 4: Remove the Istio operator](/docs/containers?topic=containers-istio&interface=cli#istio_uninstall_operator)

[Updating Istio](/docs/containers?topic=containers-istio-update#istio-update)

* [Before you begin](/docs/containers?topic=containers-istio-update#istio-update-prereq)

* [Updating to a minor version of the Istio add-on](/docs/containers?topic=containers-istio-update#istio_minor)

* [Updating the `istioctl` client and sidecars](/docs/containers?topic=containers-istio-update#update_client_sidecar)

* [Updating from an unsupported version of the Istio add-on](/docs/containers?topic=containers-istio-update#istio_update)

[Managing and exposing apps in the service mesh](/docs/containers?topic=containers-istio-mesh#istio-mesh)

* [Understanding the BookInfo sample app](/docs/containers?topic=containers-istio-mesh#istio_bookinfo)

* [Setting up the BookInfo sample app](/docs/containers?topic=containers-istio-mesh#bookinfo_setup)

* [Publicly accessing BookInfo](/docs/containers?topic=containers-istio-mesh#istio_access_bookinfo)

    * [Creating a gateway URL in Classic clusters](/docs/containers?topic=containers-istio-mesh#istio_create_gatewayURL_classic)

    * [Creating a gateway URL in VPC clusters](/docs/containers?topic=containers-istio-mesh#create-gateway-vpc)

    * [Viewing the BookInfo web page in a browser](/docs/containers?topic=containers-istio-mesh#viewing-bookinfo)

    * [Exposing BookInfo by using an IBM-provided subdomain without TLS](/docs/containers?topic=containers-istio-mesh#istio_expose_bookinfo)

    * [Exposing BookInfo by using an IBM-provided subdomain with TLS](/docs/containers?topic=containers-istio-mesh#istio_expose_bookinfo_tls)

    * [Configuring the bookinfo-gateway to use TLS termination](/docs/containers?topic=containers-istio-mesh#bookinfo-tls)

    * [Understanding what happened](/docs/containers?topic=containers-istio-mesh#istio_bookinfo_understanding)

* [Including apps in the Istio service mesh by setting up sidecar injection](/docs/containers?topic=containers-istio-mesh#istio_sidecar)

    * [Enabling automatic sidecar injection](/docs/containers?topic=containers-istio-mesh#istio_sidecar_automatic)

    * [Manually injecting sidecars](/docs/containers?topic=containers-istio-mesh#istio_sidecar_manual)

* [Enabling or disabling public Istio load balancers in `addon-istio` 1.23](/docs/containers?topic=containers-istio-mesh#config-gateways)

* [Exposing the Istio ingress gateway with DNS](/docs/containers?topic=containers-istio-mesh#istio_expose)

    * [Exposing the Istio ingress gateway with DNS without TLS termination](/docs/containers?topic=containers-istio-mesh#istio-no-tls)

    * [Exposing the Istio ingress gateway with DNS with TLS termination](/docs/containers?topic=containers-istio-mesh#istio_tls)

* [Securing in-cluster traffic by enabling mTLS](/docs/containers?topic=containers-istio-mesh#mtls)

[Deploying custom Istio gateways in Helm](/docs/containers?topic=containers-istio-custom-gateway-helm#istio-custom-gateway-helm)

* [Setting up Helm](/docs/containers?topic=containers-istio-custom-gateway-helm#istio-helm-install)

* [Modifying existing default gateways](/docs/containers?topic=containers-istio-custom-gateway-helm#istio-custom-gateway-defaults)

* [Creating additional gateways](/docs/containers?topic=containers-istio-custom-gateway-helm#custom_gateways_helm_add)

* [Example customizations](/docs/containers?topic=containers-istio-custom-gateway-helm#example-cust)

    * [Egress gateway](/docs/containers?topic=containers-istio-custom-gateway-helm#example-egress)

    * [Resource requests and limits](/docs/containers?topic=containers-istio-custom-gateway-helm#example-limits)

    * [Autoscaling](/docs/containers?topic=containers-istio-custom-gateway-helm#example-autoscaling)

    * [Graceful termination](/docs/containers?topic=containers-istio-custom-gateway-helm#example-term)

    * [Zone affinity](/docs/containers?topic=containers-istio-custom-gateway-helm#example-zone)

    * [Pinning the Istio version](/docs/containers?topic=containers-istio-custom-gateway-helm#example-version)

    * [Disabling the gateway](/docs/containers?topic=containers-istio-custom-gateway-helm#example-disable)

* [Removing gateway deployments](/docs/containers?topic=containers-istio-custom-gateway-helm#remove-gateway-dep)

[Deploying custom Istio gateways in an `IstioOperator`](/docs/containers?topic=containers-istio-custom-gateway#istio-custom-gateway)

* [Considerations](/docs/containers?topic=containers-istio-custom-gateway#considerations)

* [Creating a custom ingress gateway for public traffic](/docs/containers?topic=containers-istio-custom-gateway#custom-ingress-gateway-public)

    * [Set up the BookInfo sample](/docs/containers?topic=containers-istio-custom-gateway#custom-gateway-bookinfo)

    * [Exposing BookInfo by using an IBM-provided subdomain with TLS](/docs/containers?topic=containers-istio-custom-gateway#custom-gateway-bookinfo-dns)

* [Creating a custom ingress gateway for private network traffic](/docs/containers?topic=containers-istio-custom-gateway#custom-ingress-gateway-private)

* [Controlling custom gateway updates and versions](/docs/containers?topic=containers-istio-custom-gateway#custom-gateway-version)

* [Additional gateway customizations](/docs/containers?topic=containers-istio-custom-gateway#custom-gateway-options)

* [Creating a custom egress gateway](/docs/containers?topic=containers-istio-custom-gateway#custom-egress-gateway)

* [Disabling the default gateways](/docs/containers?topic=containers-istio-custom-gateway#disable-default-gateways)

[Observing Istio traffic](/docs/containers?topic=containers-istio-health#istio-health)

* [Enabling access logs for the entire mesh](/docs/containers?topic=containers-istio-health#enable_logs_entire)

* [Enabling access logs for individual containers](/docs/containers?topic=containers-istio-health#enable_logs_individual)

* [Setting up logging with {{site.data.keyword.logs_full_notm}}](/docs/containers?topic=containers-istio-health#istio_health_la)

* [Setting up monitoring with {{site.data.keyword.mon_full_notm}}](/docs/containers?topic=containers-istio-health#istio_health_mon)

* [Launching the ControlZ component inspection and Envoy sidecar dashboards](/docs/containers?topic=containers-istio-health#istio_inspect)

    * [ControlZ](/docs/containers?topic=containers-istio-health#controlz)

    * [Envoy](/docs/containers?topic=containers-istio-health#envoy)


## Install add-ons and operators
{: #sitemap_install_add-ons_and_operators}


[IBM Cloud services and third-party integrations](/docs/containers?topic=containers-ibm-3rd-party-integrations#ibm-3rd-party-integrations)

* [IBM Cloud services](/docs/containers?topic=containers-ibm-3rd-party-integrations#ibm-cloud-services)

    * [IBM Cloud platform services](/docs/containers?topic=containers-ibm-3rd-party-integrations#platform-services)

    * [IBM Cloud classic infrastructure services](/docs/containers?topic=containers-ibm-3rd-party-integrations#infrastructure-services)

    * [IBM Cloud VPC infrastructure services](/docs/containers?topic=containers-ibm-3rd-party-integrations#vpc-infrastructure-services)

* [Kubernetes community and open source integrations](/docs/containers?topic=containers-ibm-3rd-party-integrations#kube-community-tools)

    * [Integrations operated in partnership](/docs/containers?topic=containers-ibm-3rd-party-integrations#open-source-partners)

    * [Managed add-ons](/docs/containers?topic=containers-ibm-3rd-party-integrations#cluster-add-ons)

    * [Other third-party integrations](/docs/containers?topic=containers-ibm-3rd-party-integrations#kube-community-helm)

    * [Extending Kubernetes API and software with CRDs and Operators](/docs/containers?topic=containers-ibm-3rd-party-integrations#kube-crd-operators)

[Adding services by using managed add-ons](/docs/containers?topic=containers-managed-addons#managed-addons)

* [Adding managed add-ons](/docs/containers?topic=containers-managed-addons#adding-managed-add-ons)

* [Updating managed add-ons](/docs/containers?topic=containers-managed-addons#updating-managed-add-ons)

* [Reviewing add-on states and statuses](/docs/containers?topic=containers-managed-addons#debug_addons_review)

[Adding services by using Helm charts](/docs/containers?topic=containers-helm#helm)

* [About Helm in {{site.data.keyword.containerlong_notm}}](/docs/containers?topic=containers-helm#about-helm)

    * [What is Helm and how do I use it?](/docs/containers?topic=containers-helm#what-is-helm)

    * [What Helm charts are supported in {{site.data.keyword.containerlong_notm}}?](/docs/containers?topic=containers-helm#supported-charts)

* [Installing Helm v3 in your cluster](/docs/containers?topic=containers-helm#install_v3)

[Binding service credentials to your cluster](/docs/containers?topic=containers-service-binding#service-binding)

* [Manually binding service credentials to your cluster](/docs/containers?topic=containers-service-binding#add_services_manual)

* [Adding services to clusters by using the `service bind` CLI](/docs/containers?topic=containers-service-binding#bind-services)

* [Accessing service credentials from your apps](/docs/containers?topic=containers-service-binding#adding_app)

    * [Mounting the secret as a volume to your pod](/docs/containers?topic=containers-service-binding#mount_secret)

    * [Referencing the secret in environment variables](/docs/containers?topic=containers-service-binding#reference_secret)

* [Removing a service from a cluster](/docs/containers?topic=containers-service-binding#unbind-service)


## Set up storage
{: #sitemap_set_up_storage}


[Storage overview](/docs/containers?topic=containers-storage-plan#storage-plan)

* [Storage options at a glance](/docs/containers?topic=containers-storage-plan#storage-plan-comparison)

* [How to choose your storage type](/docs/containers?topic=containers-storage-plan#storage-plan-how-to-choose)

* [Non-persistent storage options](/docs/containers?topic=containers-storage-plan#storage-plan-non-persistent)

* [Single zone cluster storage](/docs/containers?topic=containers-storage-plan#storage-plan-single-zone)

    * [{{site.data.keyword.filestorage_short}}](/docs/containers?topic=containers-storage-plan#storage-plan-file-classic)

    * [{{site.data.keyword.blockstorageshort}}](/docs/containers?topic=containers-storage-plan#storage-plan-block-classic)

    * [{{site.data.keyword.filestorage_vpc_short}}](/docs/containers?topic=containers-storage-plan#storage-plan-file-vpc)

    * [{{site.data.keyword.block_storage_is_short}}](/docs/containers?topic=containers-storage-plan#storage-plan-block-vpc)

* [Multizone cluster storage](/docs/containers?topic=containers-storage-plan#storage-plan-multizone)

    * [{{site.data.keyword.cos_full_notm}}](/docs/containers?topic=containers-storage-plan#storage-plan-cos)

    * [Portworx](/docs/containers?topic=containers-storage-plan#storage-plan-portworx)

    * [{{site.data.keyword.cloud_notm}} Databases](/docs/containers?topic=containers-storage-plan#storage-plan-databases)

* [Next steps](/docs/containers?topic=containers-storage-plan#plan-document-next)

[Storage Operator add-on](/docs/containers?topic=containers-storage-operator#storage-operator)

* [Disabling the `ibm-storage-operator` add-on](/docs/containers?topic=containers-storage-operator#storage-operator-disable)

[Key management overview](/docs/containers?topic=containers-migrate_hpcs_kp#migrate_hpcs_kp)

* [Before you begin](/docs/containers?topic=containers-migrate_hpcs_kp#before)

* [Step 1. Get access to migration tools](/docs/containers?topic=containers-migrate_hpcs_kp#request)

* [Step 2. Identify key usage for migration](/docs/containers?topic=containers-migrate_hpcs_kp#encryption-hpcs-to-kp-migration-detect)

* [Step 3. Follow component migration steps](/docs/containers?topic=containers-migrate_hpcs_kp#migrate-script)


### Block Storage for VPC add-on
{: #sitemap_block_storage_for_vpc_add-on}


[Setting up {{site.data.keyword.block_storage_is_short}}](/docs/containers?topic=containers-vpc-block#vpc-block)

* [Quick start for {{site.data.keyword.cloud_notm}} {{site.data.keyword.block_storage_is_short}}](/docs/containers?topic=containers-vpc-block#vpc_block_qs)

* [Adding {{site.data.keyword.block_storage_is_short}} to your apps](/docs/containers?topic=containers-vpc-block#vpc-block-add)

* [Using an existing {{site.data.keyword.block_storage_is_short}} instance](/docs/containers?topic=containers-vpc-block#vpc-block-static)

* [Updating the {{site.data.keyword.block_storage_is_short}} cluster add-on](/docs/containers?topic=containers-vpc-block#vpc-addon-update)

    * [Re-creating your own storage classes after updating to version 4.2](/docs/containers?topic=containers-vpc-block#recreate-sc-42)

* [Setting up encryption for {{site.data.keyword.block_storage_is_short}}](/docs/containers?topic=containers-vpc-block#vpc-block-encryption)

* [Customizing the default storage settings](/docs/containers?topic=containers-vpc-block#vpc-customize-default)

    * [Changing the default storage class](/docs/containers?topic=containers-vpc-block#vpc-block-default-edit)

    * [Creating your own storage class](/docs/containers?topic=containers-vpc-block#vpc-customize-storage-class)

    * [Verifying your {{site.data.keyword.block_storage_is_short}} file system](/docs/containers?topic=containers-vpc-block#vpc-block-fs-verify)

    * [Updating the `VolumeAttachLimit`](/docs/containers?topic=containers-vpc-block#vpc-block-volume-attach-limit)

    * [Storing your custom PVC settings in a Kubernetes secret](/docs/containers?topic=containers-vpc-block#vpc-block-storageclass-secret)

    * [Enabling every user to customize the default PVC settings](/docs/containers?topic=containers-vpc-block#customize-with-secret)

    * [Enforcing base64 encoding for the {{site.data.keyword.keymanagementserviceshort}} root key CRN](/docs/containers?topic=containers-vpc-block#static-secret)

* [Setting up volume expansion](/docs/containers?topic=containers-vpc-block#vpc-block-volume-expand)

    * [Manually expanding volumes before add-on version 4.2](/docs/containers?topic=containers-vpc-block#expanding-existing-volumes)

* [Backing up and restoring data](/docs/containers?topic=containers-vpc-block#vpc-block-backup-restore)

* [Understanding volume request capacity](/docs/containers?topic=containers-vpc-block#vpc-block-volume-capacity)

* [Assigning trusted profiles to block storage](/docs/containers?topic=containers-vpc-block#block-vpc-trusted-profile)

[Setting up snapshots with the {{site.data.keyword.block_storage_is_short}} cluster add-on](/docs/containers?topic=containers-vpc-volume-snapshot#vpc-volume-snapshot)

* [Creating an app](/docs/containers?topic=containers-vpc-volume-snapshot#vpc-snapshot-deployment)

* [Creating a volume snapshot](/docs/containers?topic=containers-vpc-volume-snapshot#vpc-create-snapshot)

* [Creating snapshots in a different resource group](/docs/containers?topic=containers-vpc-volume-snapshot#vpc-snapshot-different-rg)

    * [Prerequisites](/docs/containers?topic=containers-vpc-volume-snapshot#vpc-snapshot-different-rg-prereqs)

    * [Creating a custom VolumeSnapshotClass](/docs/containers?topic=containers-vpc-volume-snapshot#vpc-snapshot-custom-class)

    * [Creating a snapshot with a custom resource group](/docs/containers?topic=containers-vpc-volume-snapshot#vpc-snapshot-create-custom-rg)

* [Restoring from a volume snapshot](/docs/containers?topic=containers-vpc-volume-snapshot#vpc-restore-from-snapshot)

* [Turning off snapshots](/docs/containers?topic=containers-vpc-volume-snapshot#vpc-turn-off-snapshots)

* [Next steps](/docs/containers?topic=containers-vpc-volume-snapshot#snapshot-next-steps)

* [Troubleshooting snapshots](/docs/containers?topic=containers-vpc-volume-snapshot#ts-snapshot-vpc-block-addon-next)

[Customizing the {{site.data.keyword.block_storage_is_short}} configmap](/docs/containers?topic=containers-storage-block-vpc-configmap#storage-block-vpc-configmap)

* [{{site.data.keyword.block_storage_is_short}} configmap reference](/docs/containers?topic=containers-storage-block-vpc-configmap#storage-block-vpc-configmap-reference)

[Setting up {{site.data.keyword.block_storage_is_short}} for unmanaged clusters](/docs/containers?topic=containers-vpc-block-storage-driver-unmanaged#vpc-block-storage-driver-unmanaged)

* [Prerequisites](/docs/containers?topic=containers-vpc-block-storage-driver-unmanaged#vpc-block-um-prereq)

    * [Labeling your worker nodes](/docs/containers?topic=containers-vpc-block-storage-driver-unmanaged#vpc-block-label-um)

    * [Retrieving IAM and VPC details](/docs/containers?topic=containers-vpc-block-storage-driver-unmanaged#vpc-block-driver-get-details)

* [Creating the image pull secret in your cluster](/docs/containers?topic=containers-vpc-block-storage-driver-unmanaged#vpc-block-create-storage-secret)

* [Creating the {{site.data.keyword.block_storage_is_short}} driver deployment](/docs/containers?topic=containers-vpc-block-storage-driver-unmanaged#vpc-block-um-deploy-cm)

* [Deploying a stateful set that uses {{site.data.keyword.block_storage_is_short}}](/docs/containers?topic=containers-vpc-block-storage-driver-unmanaged#vpc-block-stateful-set-deploy)

* [Removing the {{site.data.keyword.block_storage_is_short}} driver](/docs/containers?topic=containers-vpc-block-storage-driver-unmanaged#removing-the-block-storage-for-vpc-driver)

* [Config map reference](/docs/containers?topic=containers-vpc-block-storage-driver-unmanaged#vpc-block-um-cm-ref)

    * [RHEL or CentOS ConfigMap](/docs/containers?topic=containers-vpc-block-storage-driver-unmanaged#vpc-block-rhel-cm)

    * [Ubuntu ConfigMap](/docs/containers?topic=containers-vpc-block-storage-driver-unmanaged#vpc-block-ubuntu-cm)

[Removing {{site.data.keyword.block_storage_is_short}} from your cluster](/docs/containers?topic=containers-storage-block-vpc-remove#storage-block-vpc-remove)

* [Cleaning up {{site.data.keyword.block_storage_is_short}}](/docs/containers?topic=containers-storage-block-vpc-remove#cleaning-up-block-vpc)

[Migrating {{site.data.keyword.block_storage_is_short}} volumes from Gen-1 to Gen-2 profiles](/docs/containers?topic=containers-storage-block-vpc-profile-migration#storage-block-vpc-profile-migration)

* [Understanding the profile generations](/docs/containers?topic=containers-storage-block-vpc-profile-migration#vpc-block-profile-generations)

* [Before you begin](/docs/containers?topic=containers-storage-block-vpc-profile-migration#vpc-block-profile-migration-prereqs)

* [Identify volumes for migration](/docs/containers?topic=containers-storage-block-vpc-profile-migration#vpc-block-profile-identify)

* [Check the current volume configuration](/docs/containers?topic=containers-storage-block-vpc-profile-migration#vpc-block-profile-check)

* [Start the migration](/docs/containers?topic=containers-storage-block-vpc-profile-migration#vpc-block-profile-migrate)

* [Monitor migration progress](/docs/containers?topic=containers-storage-block-vpc-profile-migration#vpc-block-profile-monitor)

* [Verify migration completion](/docs/containers?topic=containers-storage-block-vpc-profile-migration#vpc-block-profile-verify)

* [Updating the PersistentVolume metadata](/docs/containers?topic=containers-storage-block-vpc-profile-migration#vpc-block-profile-update-pv)

* [Validate your application](/docs/containers?topic=containers-storage-block-vpc-profile-migration#vpc-block-profile-validate)

* [Create a Gen-2 StorageClass](/docs/containers?topic=containers-storage-block-vpc-profile-migration#vpc-block-profile-storageclass)

* [Adjust IOPS and throughput to optimize performance](/docs/containers?topic=containers-storage-block-vpc-profile-migration#vpc-block-profile-optimize)

    * [Updating IOPS](/docs/containers?topic=containers-storage-block-vpc-profile-migration#vpc-block-profile-update-iops)

    * [Updating throughput (bandwidth)](/docs/containers?topic=containers-storage-block-vpc-profile-migration#vpc-block-profile-update-bandwidth)

* [Troubleshooting](/docs/containers?topic=containers-storage-block-vpc-profile-migration#vpc-block-profile-troubleshooting)

    * [Migration stuck in updating status](/docs/containers?topic=containers-storage-block-vpc-profile-migration#vpc-block-profile-ts-stuck)

    * [PVC shows old StorageClass](/docs/containers?topic=containers-storage-block-vpc-profile-migration#vpc-block-profile-ts-pvc-class)

    * [Performance not improved](/docs/containers?topic=containers-storage-block-vpc-profile-migration#vpc-block-profile-ts-performance)

* [Next steps](/docs/containers?topic=containers-storage-block-vpc-profile-migration#vpc-block-profile-next-steps)

[{{site.data.keyword.block_storage_is_short}} storage class reference](/docs/containers?topic=containers-storage-block-vpc-sc-ref#storage-block-vpc-sc-ref)

[Migrating from HPCS to Key Protect](/docs/containers?topic=containers-migrate_hpcs_kms_block#migrate_hpcs_kms_block)

* [Before you begin](/docs/containers?topic=containers-migrate_hpcs_kms_block#hpcs-kms-block-before)

* [Prerequisites for migration](/docs/containers?topic=containers-migrate_hpcs_kms_block#hpcs-kms-block-prereqs)

* [Migration steps](/docs/containers?topic=containers-migrate_hpcs_kms_block#hpcs-kms-block-steps)

* [Next steps](/docs/containers?topic=containers-migrate_hpcs_kms_block#hpcs-kms-block-next)


### File Storage for VPC add-on
{: #sitemap_file_storage_for_vpc_add-on}


[Enabling the {{site.data.keyword.filestorage_vpc_full_notm}} cluster add-on](/docs/containers?topic=containers-storage-file-vpc-install#storage-file-vpc-install)

* [Considerations](/docs/containers?topic=containers-storage-file-vpc-install#file-vpc-addon-considerations)

* [Enabling the add-on](/docs/containers?topic=containers-storage-file-vpc-install#file-vpc-addon-enable)

* [Next steps](/docs/containers?topic=containers-storage-file-vpc-install#vpc-enable-next-steps)

* [Assigning trusted profiles to file storage](/docs/containers?topic=containers-storage-file-vpc-install#file-vpc-trustedprofile)

[Adding {{site.data.keyword.filestorage_vpc_short}} to apps](/docs/containers?topic=containers-storage-file-vpc-apps#storage-file-vpc-apps)

* [Quick start for {{site.data.keyword.filestorage_vpc_short}}](/docs/containers?topic=containers-storage-file-vpc-apps#vpc-add-file-dynamic)

* [Migrating to a new storage class](/docs/containers?topic=containers-storage-file-vpc-apps#storage-file-expansion-migration)

* [Setting up volume expansion](/docs/containers?topic=containers-storage-file-vpc-apps#storage-file-vpc-expansion)

    * [Before you begin](/docs/containers?topic=containers-storage-file-vpc-apps#before-vpc-file-expansion)

    * [Expanding a mounted volume](/docs/containers?topic=containers-storage-file-vpc-apps#vpc-file-volume-expansion)

* [Attaching existing file storage to an app](/docs/containers?topic=containers-storage-file-vpc-apps#vpc-add-file-static)

* [Creating your own storage class](/docs/containers?topic=containers-storage-file-vpc-apps#storage-file-vpc-custom-sc)

* [Setting the default storage class](/docs/containers?topic=containers-storage-file-vpc-apps#vpc-file-set-default-sc)

* [Deploying an app that runs as non-root](/docs/containers?topic=containers-storage-file-vpc-apps#vpc-file-non-root-app)

* [Setting up KMS encryption for {{site.data.keyword.filestorage_vpc_short}}](/docs/containers?topic=containers-storage-file-vpc-apps#storage-file-kms)

* [Setting up encryption in-transit (EIT)](/docs/containers?topic=containers-storage-file-vpc-apps#storage-file-vpc-apps-eit)

* [Updating container resource requests and limits](/docs/containers?topic=containers-storage-file-vpc-apps#storage-file-vpc-container-resources)

* [Limiting file share access by worker pool, zone, or worker node](/docs/containers?topic=containers-storage-file-vpc-apps#storage-file-vpc-vni-setup)

    * [Before you begin](/docs/containers?topic=containers-storage-file-vpc-apps#storage-file-vpc-vni-prereqs)

    * [Limiting file share access to pods on one worker node](/docs/containers?topic=containers-storage-file-vpc-apps#storage-file-vpc-vni-one-worker)

    * [Limiting file share access to pods on worker nodes in a single zone](/docs/containers?topic=containers-storage-file-vpc-apps#storage-file-vpc-vni-one-zone)

    * [Limiting file share access to pods on worker nodes in a single worker pool](/docs/containers?topic=containers-storage-file-vpc-apps#storage-file-vpc-vni-one-pool)

    * [Limiting file share access to pods on worker nodes in multiple worker pools](/docs/containers?topic=containers-storage-file-vpc-apps#storage-file-vpc-vni-multiple-pools)

[Encryption in transit for {{site.data.keyword.filestorage_vpc_full_notm}}](/docs/containers?topic=containers-storage-file-vpc-eit#storage-file-vpc-eit)

* [Zonal file shares — Setting up encryption in transit](/docs/containers?topic=containers-storage-file-vpc-eit#vpc-file-dp2-eit)

* [Regional file shares — Setting up encryption in transit](/docs/containers?topic=containers-storage-file-vpc-eit#vpc-file-rfs-eit)

    * [How it works](/docs/containers?topic=containers-storage-file-vpc-eit#vpc-file-rfs-eit-how)

    * [Before you begin](/docs/containers?topic=containers-storage-file-vpc-eit#vpc-file-rfs-eit-prereqs)

    * [Limitations](/docs/containers?topic=containers-storage-file-vpc-eit#vpc-file-rfs-eit-limits)

    * [Setting up encryption in transit for Regional File Storage](/docs/containers?topic=containers-storage-file-vpc-eit#vpc-file-rfs-eit-setup)

    * [Verifying encryption in transit is active](/docs/containers?topic=containers-storage-file-vpc-eit#vpc-file-rfs-eit-verify)

    * [Troubleshooting RFS EIT](/docs/containers?topic=containers-storage-file-vpc-eit#vpc-file-rfs-eit-ts)

* [Next steps](/docs/containers?topic=containers-storage-file-vpc-eit#storage-file-vpc-eit-next)

[Managing {{site.data.keyword.filestorage_vpc_full_notm}}](/docs/containers?topic=containers-storage-file-vpc-managing#storage-file-vpc-managing)

* [Updating the {{site.data.keyword.filestorage_vpc_short}} cluster add-on](/docs/containers?topic=containers-storage-file-vpc-managing#storage-file-vpc-update)

* [Setting resource and request limits in the configmap](/docs/containers?topic=containers-storage-file-vpc-managing#edit-vpc-file-configmap)

* [Disabling the add-on](/docs/containers?topic=containers-storage-file-vpc-managing#storage-file-vpc-disable)

* [Understanding your storage removal options](/docs/containers?topic=containers-storage-file-vpc-managing#vpc-storage-delete-options-file)

* [Cleaning up persistent storage](/docs/containers?topic=containers-storage-file-vpc-managing#vpc-storage-remove-file)

[Setting up snapshots for {{site.data.keyword.filestorage_vpc_short}}](/docs/containers?topic=containers-vpc-volume-snapshot-file#vpc-volume-snapshot-file)

* [Prerequisites](/docs/containers?topic=containers-vpc-volume-snapshot-file#snapshot-file-pre)

* [Creating an app](/docs/containers?topic=containers-vpc-volume-snapshot-file#vpc-snapshot-deployment-file)

* [Creating a volume snapshot](/docs/containers?topic=containers-vpc-volume-snapshot-file#vpc-create-snapshot)

* [Restoring from a volume snapshot](/docs/containers?topic=containers-vpc-volume-snapshot-file#vpc-restore-from-snapshot)

* [Restoring static snapshots](/docs/containers?topic=containers-vpc-volume-snapshot-file#file-static-snapshot-restore)

* [Turning off snapshots](/docs/containers?topic=containers-vpc-volume-snapshot-file#vpc-turn-off-snapshots)

[Storage class reference](/docs/containers?topic=containers-storage-file-vpc-sc-ref#storage-file-vpc-sc-ref)

* [Storage classes for OpenShift Virtualization](/docs/containers?topic=containers-storage-file-vpc-sc-ref#storage-file-vpc-sc-ocpvirt)


### Object Storage
{: #sitemap_object_storage}


[Setting up your {{site.data.keyword.cos_full_notm}} instance](/docs/containers?topic=containers-storage-cos-understand#storage-cos-understand)

* [Creating an {{site.data.keyword.cos_full_notm}} instance](/docs/containers?topic=containers-storage-cos-understand#create_cos_service)

* [Creating {{site.data.keyword.cos_full_notm}} service credentials](/docs/containers?topic=containers-storage-cos-understand#service_credentials)

* [Creating a secret for the object storage service credentials](/docs/containers?topic=containers-storage-cos-understand#create_cos_secret)

    * [Prerequisites](/docs/containers?topic=containers-storage-cos-understand#cos-secret-prereqs)

    * [Creating an object storage secret in your cluster](/docs/containers?topic=containers-storage-cos-understand#cos-secret-create)

* [Assigning trusted profiles to COS storage](/docs/containers?topic=containers-storage-cos-understand#cos-trusted-profile)

* [Limitations](/docs/containers?topic=containers-storage-cos-understand#cos_limitations)

[Installing the {{site.data.keyword.cos_full_notm}} plug-in](/docs/containers?topic=containers-storage_cos_install#storage_cos_install)

* [Installing the plug-in via Helm](/docs/containers?topic=containers-storage_cos_install#storage_cos_install_helm)

* [Updating the {{site.data.keyword.cos_full_notm}} plug-in](/docs/containers?topic=containers-storage_cos_install#update_cos_plugin)

* [Removing the {{site.data.keyword.cos_full_notm}} plug-in](/docs/containers?topic=containers-storage_cos_install#remove_cos_plugin)

* [Deciding on the object storage configuration](/docs/containers?topic=containers-storage_cos_install#configure_cos)

* [Verifying your installation](/docs/containers?topic=containers-storage_cos_install#cos-plugin-verify)

[Deploying an app that uses COS](/docs/containers?topic=containers-storage_cos_apps#storage_cos_apps)

* [Creating a deployment](/docs/containers?topic=containers-storage_cos_apps#create-cos-deployment-steps)

* [Using object storage in a stateful set](/docs/containers?topic=containers-storage_cos_apps#cos_statefulset)

[Setting capacity quotas for apps that use {{site.data.keyword.cos_full_notm}}](/docs/containers?topic=containers-storage-cos-tutorial-quota#storage-cos-tutorial-quota)

* [Objectives](/docs/containers?topic=containers-storage-cos-tutorial-quota#storage-cos-quota-objectives)

* [Prerequisites](/docs/containers?topic=containers-storage-cos-tutorial-quota#storage-cos-quota-prereqs)

* [Creating a set of service credentials](/docs/containers?topic=containers-storage-cos-tutorial-quota#storage-cos-quota-credentials)

* [Creating a secret to store your credentials](/docs/containers?topic=containers-storage-cos-tutorial-quota#storage-cos-quota-secret)

* [Installing the plug-in](/docs/containers?topic=containers-storage-cos-tutorial-quota#storage-cos-quota-install)

* [Dynamically provisioning a bucket with a quota](/docs/containers?topic=containers-storage-cos-tutorial-quota#storage-cos-quota-create-bucket)

* [Uploading a file to your bucket](/docs/containers?topic=containers-storage-cos-tutorial-quota#storage-cos-quota-create-file)

* [Creating an app that mounts the bucket](/docs/containers?topic=containers-storage-cos-tutorial-quota#storage-cos-quota-create-app)

* [Review](/docs/containers?topic=containers-storage-cos-tutorial-quota#storage-cos-quota-review)

* [Next steps](/docs/containers?topic=containers-storage-cos-tutorial-quota#storage-cos-quota-next)

[VPC: Setting up authorized IP addresses for {{site.data.keyword.cos_full_notm}}](/docs/containers?topic=containers-storage_cos_vpc_ip#storage_cos_vpc_ip)

[Migrating Cloud Object Storage (COS) apps and data between IBM Cloud accounts](/docs/containers?topic=containers-storage-cos-app-migration#storage-cos-app-migration)

* [Prerequisites](/docs/containers?topic=containers-storage-cos-app-migration#cos-migration-prereqs)

* [Optional: Deploy an app in your cluster](/docs/containers?topic=containers-storage-cos-app-migration#cos-mig-app-deploy)

* [Get the details of your app](/docs/containers?topic=containers-storage-cos-app-migration#cos-mig-app-details)

* [Install `rclone`](/docs/containers?topic=containers-storage-cos-app-migration#rclone-install)

* [Configure `rclone` for your bucket in Account 1](/docs/containers?topic=containers-storage-cos-app-migration#rclone-config-1)

* [Configure `rclone` for your bucket in Account 2](/docs/containers?topic=containers-storage-cos-app-migration#rclone-config-2)

* [View the contents of your COS buckets](/docs/containers?topic=containers-storage-cos-app-migration#rclone-inspect)

* [Syncing contents between buckets](/docs/containers?topic=containers-storage-cos-app-migration#rclone-sync)

* [Redeploy your app in Account 2](/docs/containers?topic=containers-storage-cos-app-migration#cos-app-redploy)

[Migrating {{site.data.keyword.cos_full_notm}} PVCs from FlexVolume to CSI](/docs/containers?topic=containers-storage-cos-flex-to-csi#storage-cos-flex-to-csi)

* [Why migrate to the CSI driver?](/docs/containers?topic=containers-storage-cos-flex-to-csi#cos-flex-to-csi-why)

* [Differences between FlexVolume and CSI](/docs/containers?topic=containers-storage-cos-flex-to-csi#cos-flex-to-csi-differences)

* [How the migration process works](/docs/containers?topic=containers-storage-cos-flex-to-csi#cos-flex-to-csi-how-it-works)

* [Before you begin](/docs/containers?topic=containers-storage-cos-flex-to-csi#cos-flex-to-csi-prereqs)

* [Required permissions](/docs/containers?topic=containers-storage-cos-flex-to-csi#cos-flex-to-csi-permissions)

* [Installing the migration tool](/docs/containers?topic=containers-storage-cos-flex-to-csi#cos-flex-to-csi-install)

* [Discovering FlexVolume PVCs](/docs/containers?topic=containers-storage-cos-flex-to-csi#cos-flex-to-csi-discover)

* [Previewing the migration with a dry run](/docs/containers?topic=containers-storage-cos-flex-to-csi#cos-flex-to-csi-dry-run)

* [Migrating your PVCs](/docs/containers?topic=containers-storage-cos-flex-to-csi#cos-flex-to-csi-migrate)

* [Verifying the migration and updating workloads](/docs/containers?topic=containers-storage-cos-flex-to-csi#cos-flex-to-csi-verify)

* [Understanding migrated resource names](/docs/containers?topic=containers-storage-cos-flex-to-csi#cos-flex-to-csi-naming)

    * [Single secret used by multiple PVCs](/docs/containers?topic=containers-storage-cos-flex-to-csi#cos-flex-to-csi-naming-shared-secret)

    * [Single secret used by single PVC](/docs/containers?topic=containers-storage-cos-flex-to-csi#cos-flex-to-csi-naming-dedicated-secret)

* [CLI reference](/docs/containers?topic=containers-storage-cos-flex-to-csi#cos-flex-to-csi-cli-reference)

* [Self-upgrade](/docs/containers?topic=containers-storage-cos-flex-to-csi#cos-flex-to-csi-upgrade)

* [Troubleshooting](/docs/containers?topic=containers-storage-cos-flex-to-csi#cos-flex-to-csi-troubleshooting)

    * [Resolving blocked PVCs](/docs/containers?topic=containers-storage-cos-flex-to-csi#cos-flex-to-csi-auto-delete-bucket)

    * [Resolving PVCs that fail to bind](/docs/containers?topic=containers-storage-cos-flex-to-csi#cos-flex-to-csi-failed-bind)

* [Limitations](/docs/containers?topic=containers-storage-cos-flex-to-csi#cos-flex-to-csi-limitations)

* [Next steps](/docs/containers?topic=containers-storage-cos-flex-to-csi#cos-flex-to-csi-next-steps)

* [Related links](/docs/containers?topic=containers-storage-cos-flex-to-csi#cos-flex-to-csi-related)

[Storage class reference](/docs/containers?topic=containers-storage_cos_reference#storage_cos_reference)

* [{{site.data.keyword.cos_full_notm}} Helm chart storage classes](/docs/containers?topic=containers-storage_cos_reference#cos-sc-ref-helm)

[Installing the {{site.data.keyword.cos_full_notm}} cluster add-on](/docs/containers?topic=containers-storage-cos-install-addon#storage-cos-install-addon)

* [Understanding bucket creation and removal](/docs/containers?topic=containers-storage-cos-install-addon#cos-addon-bucket-cd)

* [Enabling the {{site.data.keyword.cos_full_notm}} add-on from the console](/docs/containers?topic=containers-storage-cos-install-addon&interface=ui#enable-cos-addon-console)

* [Enabling the {{site.data.keyword.cos_full_notm}} add-on from the CLI](/docs/containers?topic=containers-storage-cos-install-addon&interface=cli#enable-cos-addon)

* [Restricting nodeserver pod scheduling](/docs/containers?topic=containers-storage-cos-install-addon&interface=cli#cos-addon-restrict-node-scheduling)

* [Setting the maximum volumes per node](/docs/containers?topic=containers-storage-cos-install-addon&interface=cli#cos-addon-max-volumes-per-node)

* [Deploying an app that uses {{site.data.keyword.cos_full_notm}}](/docs/containers?topic=containers-storage-cos-install-addon&interface=cli#cos-addon-app)

    * [Create a Kubernetes secret that contains your COS credentials.](/docs/containers?topic=containers-storage-cos-install-addon&interface=cli#cos-addon-app-secret)

    * [Create a PVC](/docs/containers?topic=containers-storage-cos-install-addon&interface=cli#cos-addon-app-pvc)

    * [Create a deployment](/docs/containers?topic=containers-storage-cos-install-addon&interface=cli#cos-addon-app-dep)

* [Disabling the {{site.data.keyword.cos_full_notm}} add-on](/docs/containers?topic=containers-storage-cos-install-addon&interface=cli#disable-cos-addon)

* [Migrating from the Helm plug-in to the cluster add-on](/docs/containers?topic=containers-storage-cos-install-addon&interface=cli#cos-addon-migrate-helm)

* [{{site.data.keyword.cos_full_notm}} cluster add-on storage classes](/docs/containers?topic=containers-storage-cos-install-addon&interface=cli#cos-sc-ref-addon)

    * [Storage class parameters](/docs/containers?topic=containers-storage-cos-install-addon&interface=cli#cos-sc-ref-addon-params)

    * [Default `s3fs` storage class mount options](/docs/containers?topic=containers-storage-cos-install-addon&interface=cli#cos-sc-ref-addon-s3fs)

    * [Default `rclone` storage class mount options](/docs/containers?topic=containers-storage-cos-install-addon&interface=cli#cos-sc-ref-addon-rclone)

[COS: Migrating from HPCS to Key Protect](/docs/containers?topic=containers-migrate_hpcs_kp_cos#migrate_hpcs_kp_cos)

* [Before you begin](/docs/containers?topic=containers-migrate_hpcs_kp_cos#before)

* [Prerequisites for migration](/docs/containers?topic=containers-migrate_hpcs_kp_cos#pre)

* [Migration steps](/docs/containers?topic=containers-migrate_hpcs_kp_cos#steps)

    * [Step 1. List PVCs to migrate](/docs/containers?topic=containers-migrate_hpcs_kp_cos#pvc)

    * [Step 2. List pods to migrate](/docs/containers?topic=containers-migrate_hpcs_kp_cos#pods)

    * [Step 3. Create new secrets](/docs/containers?topic=containers-migrate_hpcs_kp_cos#secrets-new)

    * [Step 4. Recreate PVCs](/docs/containers?topic=containers-migrate_hpcs_kp_cos#pvcs-new)

    * [Step 5. Update pods](/docs/containers?topic=containers-migrate_hpcs_kp_cos#pods-new)


### Portworx
{: #sitemap_portworx}


[About Portworx](/docs/containers?topic=containers-storage_portworx_about#storage_portworx_about)

* [What is software-defined storage (SDS)?](/docs/containers?topic=containers-storage_portworx_about#about-px-sds)

* [What are the benefits of Portworx?](/docs/containers?topic=containers-storage_portworx_about#portworx-benefits)

* [How does Portworx work?](/docs/containers?topic=containers-storage_portworx_about#about-px-work)

* [What are the requirements to run Portworx?](/docs/containers?topic=containers-storage_portworx_about#about-px-requirments)

* [How can I make sure that my data is stored highly available?](/docs/containers?topic=containers-storage_portworx_about#about-px-ha)

* [What volume topology offers the best performance for my pods?](/docs/containers?topic=containers-storage_portworx_about#about-px-topology)

* [Can I install Portworx in a private cluster?](/docs/containers?topic=containers-storage_portworx_about#about-px-private)

* [Can I install Autopilot while using Portworx?](/docs/containers?topic=containers-storage_portworx_about#about-px-ap)

* [How do I get support?](/docs/containers?topic=containers-storage_portworx_about#portworx-billing-support)

* [Next steps](/docs/containers?topic=containers-storage_portworx_about#about-px-next)

* [Explore other Portworx features](/docs/containers?topic=containers-storage_portworx_about#features)

[Planning your Portworx setup](/docs/containers?topic=containers-storage_portworx_plan#storage_portworx_plan)

* [Limitations](/docs/containers?topic=containers-storage_portworx_plan#portworx_limitations)

* [Overview of the Portworx lifecycle](/docs/containers?topic=containers-storage_portworx_plan#portowrx_lifecycle)

* [Encryption planning](/docs/containers?topic=containers-storage_portworx_plan#px_create_km_secret)

[Preparing your cluster for Portworx](/docs/containers?topic=containers-storage_portworx_preparing#storage_portworx_preparing)

* [Classic clusters](/docs/containers?topic=containers-storage_portworx_preparing#px-create-classic-volumes)

* [VPC clusters](/docs/containers?topic=containers-storage_portworx_preparing#px-create-vpc-volumes)

* [Satellite clusters](/docs/containers?topic=containers-storage_portworx_preparing#px-create-satellite-volumes)

[Setting up the Portworx key-value store](/docs/containers?topic=containers-storage_portworx_kv_store#storage_portworx_kv_store)

* [Setting up a key-value store for Portworx metadata](/docs/containers?topic=containers-storage_portworx_kv_store#portworx_database)

* [Using the Portworx key-value database](/docs/containers?topic=containers-storage_portworx_kv_store#portworx-kvdb)

[Understanding encryption for Portworx](/docs/containers?topic=containers-storage_portworx_encryption#storage_portworx_encryption)

* [Encryption overview](/docs/containers?topic=containers-storage_portworx_encryption#px_encryption)

* [Decryption overview](/docs/containers?topic=containers-storage_portworx_encryption#decryption-ov)

* [Setting up volume encryption](/docs/containers?topic=containers-storage_portworx_encryption#storage-portworx-volume-encryption)

    * [Getting your KMS instance and credentials](/docs/containers?topic=containers-storage_portworx_encryption#storage-portworx-credentials)

[Installing Portworx in your cluster](/docs/containers?topic=containers-storage_portworx_deploy#storage_portworx_deploy)

* [Creating a Portworx volume](/docs/containers?topic=containers-storage_portworx_deploy#add_portworx_storage)

* [Mounting the volume to your app](/docs/containers?topic=containers-storage_portworx_deploy#mount_pvc)

[Installing Autopilot for Portworx](/docs/containers?topic=containers-storage-portworx-autopilot#storage-portworx-autopilot)

* [Prerequisites](/docs/containers?topic=containers-storage-portworx-autopilot#autopilot-prereqs)

* [Installing Autopilot](/docs/containers?topic=containers-storage-portworx-autopilot#storage-portworx-install-ap)

* [Creating Rules](/docs/containers?topic=containers-storage-portworx-autopilot#storage-px-create-rules)

[Updating Portworx in your cluster](/docs/containers?topic=containers-storage_portworx_update#storage_portworx_update)

* [VPC: Updating worker nodes with Portworx volumes](/docs/containers?topic=containers-storage_portworx_update#portworx_vpc_up)

[Setting up disaster recovery with Portworx](/docs/containers?topic=containers-storage_portworx_recovery#storage_portworx_recovery)

[Backing up and restoring apps and data with Portworx Backup](/docs/containers?topic=containers-storage_portworx_backup#storage_portworx_backup)

* [Installing Portworx Backup](/docs/containers?topic=containers-storage_portworx_backup#px-backup-install)

* [Verifying your Portworx Backup installation](/docs/containers?topic=containers-storage_portworx_backup#px-backup-verify)

* [Logging in to the Portworx Backup console](/docs/containers?topic=containers-storage_portworx_backup#px-backup-ui)

* [Adding a backup location to your Portworx Backup service](/docs/containers?topic=containers-storage_portworx_backup#px-backup-storage)

* [Adding {{site.data.keyword.containerlong_notm}} clusters to your Portworx Backup service](/docs/containers?topic=containers-storage_portworx_backup#px-backup-cluster)

* [Installing Stork on a non-Portworx cluster](/docs/containers?topic=containers-storage_portworx_backup#px-backup-stork)

* [Creating a backup with the `kmpd` command](/docs/containers?topic=containers-storage_portworx_backup#px-kdmp)

* [Backing up and restoring cluster data with PX-Backup](/docs/containers?topic=containers-storage_portworx_backup#px-backup-and-restore)

    * [Upgrading PX-Backup](/docs/containers?topic=containers-storage_portworx_backup#px-backup-upgrade)

[Removing Portworx](/docs/containers?topic=containers-storage_portworx_removing#storage_portworx_removing)

* [Removing Portworx volumes from apps](/docs/containers?topic=containers-storage_portworx_removing#remove_pvc_apps_volumes)

* [Removing a worker node from your Portworx cluster or the entire Portworx cluster](/docs/containers?topic=containers-storage_portworx_removing#remove_storage_node_cluster-px)

* [Removing the Portworx DaemonSet](/docs/containers?topic=containers-storage_portworx_removing#remove_px_daemonset)

* [Removing Portworx from your cluster](/docs/containers?topic=containers-storage_portworx_removing#remove_portworx)

[Getting help and support](/docs/containers?topic=containers-storage_portworx_support#storage_portworx_support)

* [Gathering logs](/docs/containers?topic=containers-storage_portworx_support#portworx_logs)

[Migrate Portworx volumes from HPCS to Key Protect](/docs/containers?topic=containers-migrate_hpcs_kp_px#migrate_hpcs_kp_px)

* [Before you begin](/docs/containers?topic=containers-migrate_hpcs_kp_px#hpcs-kp-migration-px-prereqs)

* [Migrating Portworx encrypted volumes](/docs/containers?topic=containers-migrate_hpcs_kp_px#hpcs-kp-migration-px-steps)

[IBM Cloud storage utilities](/docs/containers?topic=containers-utilities#utilities)

* [Classic: Installing the IBM Cloud Block Storage Attacher plug-in (beta)](/docs/containers?topic=containers-utilities#block_storage_attacher)

    * [Updating the IBM Cloud Block Storage Attacher plug-in](/docs/containers?topic=containers-utilities#update_block_attacher)

    * [Removing the IBM Cloud Block Volume Attacher plug-in](/docs/containers?topic=containers-utilities#remove_block_attacher)

* [Classic: Manually adding block storage to specific worker nodes](/docs/containers?topic=containers-utilities#manual_block)

* [Classic: Attaching raw block storage to non-SDS worker nodes](/docs/containers?topic=containers-utilities#attach_block)

* [VPC: Adding raw {{site.data.keyword.block_storage_is_short}} to VPC worker nodes by using the API](/docs/containers?topic=containers-utilities#vpc_api_attach)

    * [Detaching raw and unformatted {{site.data.keyword.blockstorageshort}} from a worker node in a VPC cluster by using the API](/docs/containers?topic=containers-utilities#vpc_api_detach)

    * [Reviewing volume attachment details for a VPC worker node by using the API](/docs/containers?topic=containers-utilities#vpc_api_get_worker)

* [VPC: Attaching raw {{site.data.keyword.block_storage_is_short}} to VPC worker nodes by using the CLI](/docs/containers?topic=containers-utilities#vpc_cli_attach)

    * [Removing raw {{site.data.keyword.block_storage_is_short}} from VPC worker nodes by using the CLI](/docs/containers?topic=containers-utilities#storage-util-rm-vpc-cli)

* [Backing up and restoring PVC data for file and block storage](/docs/containers?topic=containers-utilities#ibmcloud-backup-restore)

    * [Setting up an {{site.data.keyword.cos_full_notm}} service instance](/docs/containers?topic=containers-utilities#backup_restore_setup_object_storage)

    * [Using {{site.data.keyword.cos_full_notm}} to back up and restore PVC data](/docs/containers?topic=containers-utilities#backup-restore-pvc)

* [Setting up {{site.data.keyword.mon_full_notm}} for storage volumes](/docs/containers?topic=containers-utilities#monitor_storage)

    * [Troubleshooting persistent storage when an {{site.data.keyword.mon_full_notm}} alert is triggered](/docs/containers?topic=containers-utilities#monitor_storage_ts)

[Backing up and restoring storage data](/docs/containers?topic=containers-storage_br#storage_br)


### Block Storage for Classic
{: #sitemap_block_storage_for_classic}


[Setting up {{site.data.keyword.blockstorageshort}}](/docs/containers?topic=containers-block_storage#block_storage)

* [Quick start for {{site.data.keyword.cloud_notm}} {{site.data.keyword.blockstorageshort}}](/docs/containers?topic=containers-block_storage#block_qs)

* [Deciding on the block storage configuration](/docs/containers?topic=containers-block_storage#block_predefined_storageclass)

* [Setting up encryption for {{site.data.keyword.blockstorageshort}}](/docs/containers?topic=containers-block_storage#block_encryption_setup)

    * [Encrypting volume data by using your own storage class](/docs/containers?topic=containers-block_storage#encrypt_custom_sc)

    * [Create a PVC that references your {{site.data.keyword.blockstorageshort}} secret](/docs/containers?topic=containers-block_storage#pvc_encrypt_label)

    * [Verifying the encryption of your {{site.data.keyword.blockstorageshort}} volumes](/docs/containers?topic=containers-block_storage#block_encrypt)

* [Adding block storage to apps](/docs/containers?topic=containers-block_storage#add_block)

* [Using existing block storage in your cluster](/docs/containers?topic=containers-block_storage#existing_block)

    * [Retrieving the information of your existing block storage](/docs/containers?topic=containers-block_storage#existing-block-1)

    * [Creating a persistent volume (PV) and a matching persistent volume claim (PVC)](/docs/containers?topic=containers-block_storage#existing-block-2)

* [Using block storage in a stateful set](/docs/containers?topic=containers-block_storage#block_statefulset)

    * [Creating the PVC by using dynamic provisioning when you create a stateful set](/docs/containers?topic=containers-block_storage#block_dynamic_statefulset)

    * [Static provisioning by using existing PVCs with a stateful set](/docs/containers?topic=containers-block_storage#block_static_statefulset)

* [Changing the size and IOPS of your existing storage device](/docs/containers?topic=containers-block_storage#block_change_storage_configuration)

* [Backing up and restoring data](/docs/containers?topic=containers-block_storage#block_backup_restore)

    * [Setting up periodic snapshots](/docs/containers?topic=containers-block_storage#block-snaps)

    * [Replicating snapshots to another zone](/docs/containers?topic=containers-block_storage#block-replicate)

    * [Duplicating storage](/docs/containers?topic=containers-block_storage#block-dupe)

    * [Backing up data to {{site.data.keyword.cos_full}}](/docs/containers?topic=containers-block_storage#block-cos-backup)

    * [Copying data to and from pods and containers](/docs/containers?topic=containers-block_storage#block-cp)

* [Storage class reference](/docs/containers?topic=containers-block_storage#block_storageclass_reference)

    * [Bronze](/docs/containers?topic=containers-block_storage#bronze-block)

    * [Silver](/docs/containers?topic=containers-block_storage#silver-block)

    * [Gold](/docs/containers?topic=containers-block_storage#gold-block)

    * [Custom](/docs/containers?topic=containers-block_storage#custom-block)

* [Sample customized storage classes](/docs/containers?topic=containers-block_storage#block_custom_storageclass)

    * [Creating topology-aware storage](/docs/containers?topic=containers-block_storage#topology_yaml)

    * [Specifying the zone and region](/docs/containers?topic=containers-block_storage#block_multizone_yaml)

    * [Mounting block storage with an `XFS` file system](/docs/containers?topic=containers-block_storage#xfs)

* [Removing persistent storage from a cluster](/docs/containers?topic=containers-block_storage#cleanup_block)

    * [Understanding your storage removal options](/docs/containers?topic=containers-block_storage#storage_delete_options_block)

    * [Cleaning up persistent storage](/docs/containers?topic=containers-block_storage#storage_remove_block)

* [Setting up monitoring for `limited` connectivity PVs](/docs/containers?topic=containers-block_storage#storage-block-vpc-limited-monitoring)

* [Assigning trusted profiles to block storage](/docs/containers?topic=containers-block_storage#block-classic-trusted-profile)

[Migrating from HPCS to Key Protect](/docs/containers?topic=containers-migrate_hpcs_kms_classic_block#migrate_hpcs_kms_classic_block)

* [Before you begin](/docs/containers?topic=containers-migrate_hpcs_kms_classic_block#hpcs-kms-classic-block-before)

* [Prerequisites for migration](/docs/containers?topic=containers-migrate_hpcs_kms_classic_block#hpcs-kms-classic-block-prereqs)

* [Migration steps](/docs/containers?topic=containers-migrate_hpcs_kms_classic_block#hpcs-kms-classic-block-steps)

    * [Step 1: Replace the HPCS secret with a Key Protect configuration](/docs/containers?topic=containers-migrate_hpcs_kms_classic_block#replace-secret)

    * [Step 2: Update PVC encryption keys to use Key Protect](/docs/containers?topic=containers-migrate_hpcs_kms_classic_block#migrate-keys)

* [Next steps](/docs/containers?topic=containers-migrate_hpcs_kms_classic_block#hpcs-kms-classic-block-next)

[File Storage for Classic](/docs/containers?topic=containers-file_storage#file_storage)

* [Quick start for {{site.data.keyword.filestorage_short}}](/docs/containers?topic=containers-file_storage#file_qs)

* [Deciding on the {{site.data.keyword.filestorage_short}} configuration](/docs/containers?topic=containers-file_storage#file_predefined_storageclass)

    * [File storage types](/docs/containers?topic=containers-file_storage#file-types)

    * [IOPS](/docs/containers?topic=containers-file_storage#file-iops)

    * [Reclaim policy](/docs/containers?topic=containers-file_storage#file-reclaim)

    * [Billing type](/docs/containers?topic=containers-file_storage#file-billing)

* [Adding {{site.data.keyword.filestorage_short}} to apps](/docs/containers?topic=containers-file_storage#add_file)

* [Using existing {{site.data.keyword.filestorage_short}} in your cluster](/docs/containers?topic=containers-file_storage#existing_file)

    * [Preparing your existing storage](/docs/containers?topic=containers-file_storage#existing-file-1)

    * [Creating a persistent volume and a persistent volume claim](/docs/containers?topic=containers-file_storage#existing-file-2)

* [Using {{site.data.keyword.filestorage_short}} in a stateful set](/docs/containers?topic=containers-file_storage#file_statefulset)

    * [Creating the PVC when you create a stateful set by using dynamic provisioning](/docs/containers?topic=containers-file_storage#file_dynamic_statefulset)

    * [Static provisioning: Using an existing PVC with your stateful set](/docs/containers?topic=containers-file_storage#file_static_statefulset)

* [Changing the size and IOPS of your existing storage device](/docs/containers?topic=containers-file_storage#file_change_storage_configuration)

* [Changing the default NFS version](/docs/containers?topic=containers-file_storage#nfs_version)

    * [Creating a customized storage class with a specific NFS version](/docs/containers?topic=containers-file_storage#custom-sc-nfs-creat)

    * [Changing your existing PV to use a different NFS version](/docs/containers?topic=containers-file_storage#changing-pv-nfs)

* [Scaling down the default {{site.data.keyword.filestorage_short}} plug-in](/docs/containers?topic=containers-file_storage#file_scaledown_plugin)

* [Backing up and restoring data](/docs/containers?topic=containers-file_storage#file_backup_restore)

    * [Setting up periodic snapshots](/docs/containers?topic=containers-file_storage#file-snapshots)

    * [Replicating snapshots to another zone](/docs/containers?topic=containers-file_storage#file-replicate-snapshot-diff-zone)

    * [Duplicating storage](/docs/containers?topic=containers-file_storage#file-dupe-storage)

    * [Backing up data to {{site.data.keyword.cos_full}}](/docs/containers?topic=containers-file_storage#file-backup-helm)

    * [Copying data to and from pods and containers](/docs/containers?topic=containers-file_storage#file-cp-data)

* [Storage class reference](/docs/containers?topic=containers-file_storage#file_storageclass_reference)

* [Sample customized storage classes](/docs/containers?topic=containers-file_storage#file_custom_storageclass)

    * [Creating topology-aware storage](/docs/containers?topic=containers-file_storage#file-topology)

    * [Specifying the zone for multizone clusters](/docs/containers?topic=containers-file_storage#file_multizone_yaml)

    * [Changing the default NFS version](/docs/containers?topic=containers-file_storage#nfs_version_class)

* [Removing persistent storage from a cluster](/docs/containers?topic=containers-file_storage#cleanup_file)

    * [Understanding your storage removal options](/docs/containers?topic=containers-file_storage#storage_delete_options_file)

    * [Cleaning up persistent storage](/docs/containers?topic=containers-file_storage#storage_remove_file)

* [Assigning trusted profiles to file storage](/docs/containers?topic=containers-file_storage#file-classic-trusted-profile)


## Set up observability
{: #sitemap_set_up_observability}


[Logging for {{site.data.keyword.containerlong_notm}}](/docs/containers?topic=containers-logging#logging)

* [Locations where logs are generated](/docs/containers?topic=containers-logging#log-locations)

* [Locations where logs are sent to {{site.data.keyword.logs_full_notm}}](/docs/containers?topic=containers-logging#la-legacy-locations)

* [Locations where logs are sent by {{site.data.keyword.logs_routing_full_notm}}](/docs/containers?topic=containers-logging#lr-locations)

* [Logs that are generated](/docs/containers?topic=containers-logging#log-platform)

* [Enabling logging](/docs/containers?topic=containers-logging#log-enable)

* [Enable logging in an existing cluster](/docs/containers?topic=containers-logging#log-enable-existing)

* [Enable logging while creating a cluster](/docs/containers?topic=containers-logging#log-enable-create)

* [Viewing logs](/docs/containers?topic=containers-logging#log-viewing)

* [Launching {{site.data.keyword.logs_full_notm}} from the Observability page](/docs/containers?topic=containers-logging#log-launch-standalone-ob)

* [Fields by log type](/docs/containers?topic=containers-logging#log-fields)

* [Line identifiers by type](/docs/containers?topic=containers-logging#line-indentifiers)

* [Analyzing {{site.data.keyword.containerlong_notm}} logs](/docs/containers?topic=containers-logging#cloud-logs)

[Monitoring metrics for {{site.data.keyword.containerlong_notm}}](/docs/containers?topic=containers-monitoring#monitoring)

* [Locations where metrics are generated](/docs/containers?topic=containers-monitoring#mon-locations)

* [Enabling metrics for {{site.data.keyword.containerlong_notm}}](/docs/containers?topic=containers-monitoring#monitoring-enable)

* [Enable monitoring in an existing cluster](/docs/containers?topic=containers-monitoring#monintoring-enable-existing)

* [Enable monitoring while creating a cluster](/docs/containers?topic=containers-monitoring#monintoring-enable-create)

* [Viewing metrics](/docs/containers?topic=containers-monitoring#monitoring-view)

    * [Launching {{site.data.keyword.mon_full}} from the Observability page](/docs/containers?topic=containers-monitoring#monitoring-view-ob)

* [Monitoring {{site.data.keyword.containerlong_notm}}](/docs/containers?topic=containers-monitoring#monitoring-monitor)

* [Migrating to the new monitoring agent](/docs/containers?topic=containers-monitoring#migrating-new-agent)

[Logging for clusters](/docs/containers?topic=containers-health#health)

* [Choosing a logging solution](/docs/containers?topic=containers-health#logging_overview)

* [Migrating logging and monitoring agents to Cloud Logs](/docs/containers?topic=containers-health#logging_forwarding)

    * [Removing the observability plug-in agents](/docs/containers?topic=containers-health#ob-remove)

* [Forwarding cluster and app logs to an external server](/docs/containers?topic=containers-health#configuring)

    * [Understanding log forwarding to an external server](/docs/containers?topic=containers-health#logging-external)

    * [Forwarding cluster and app logs](/docs/containers?topic=containers-health#enable-forwarding)

    * [Forwarding logs to your own server over the `udp` or `tcp` protocols](/docs/containers?topic=containers-health#enable-forwarding-udp-tcp)

    * [Forwarding logs to your own server over the `tls` protocol](/docs/containers?topic=containers-health#enable-forwarding-tls)

    * [Filtering logs that are forwarded](/docs/containers?topic=containers-health#filter-logs)

    * [Verifying, updating, and deleting log forwarding](/docs/containers?topic=containers-health#verifying-log-forwarding)

[Monitoring cluster health](/docs/containers?topic=containers-health-monitor#health-monitor)

* [Choosing a monitoring solution](/docs/containers?topic=containers-health-monitor#view_metrics)

* [Migrating logging and monitoring agents to Cloud Logs](/docs/containers?topic=containers-health-monitor#monitoring_forwarding)

    * [Reviewing your observability agents](/docs/containers?topic=containers-health-monitor#ob-review-mon)

    * [Removing the observability plug-in agents](/docs/containers?topic=containers-health-monitor#ob-remove-mon)

* [Setting up {{site.data.keyword.mon_full}} alerts](/docs/containers?topic=containers-health-monitor#monitoring-alerts)

    * [App alerts](/docs/containers?topic=containers-health-monitor#app-level-alerts)

    * [Worker node alerts](/docs/containers?topic=containers-health-monitor#worker-node-level-alerts)

    * [Zone alerts](/docs/containers?topic=containers-health-monitor#zone-level-alerts)

    * [Cluster alerts](/docs/containers?topic=containers-health-monitor#cluster-level-alerts)

    * [Account alerts](/docs/containers?topic=containers-health-monitor#account-level-alerts)

    * [{{site.data.keyword.block_storage_is_short}} alerts](/docs/containers?topic=containers-health-monitor#vpc-block-storage-alerts)

* [Monitoring worker node health with Autorecovery](/docs/containers?topic=containers-health-monitor#autorecovery)

    * [Understanding the configmap components](/docs/containers?topic=containers-health-monitor#configmap-components)

    * [Understanding the individual components of health checks](/docs/containers?topic=containers-health-monitor#health-check-components)

[Using {{site.data.keyword.mon_full_notm}} and {{site.data.keyword.logs_full_notm}} to debug your cluster](/docs/containers?topic=containers-debug-with-observability#debug-with-observability)

* [Before you begin](/docs/containers?topic=containers-debug-with-observability#debug-observability-prereqs)

* [Check worker node resource usage with {{site.data.keyword.mon_full_notm}}](/docs/containers?topic=containers-debug-with-observability#debug-observability-nodes)

* [Check pod health and restart counts with {{site.data.keyword.mon_full_notm}}](/docs/containers?topic=containers-debug-with-observability#debug-observability-pods)

* [Investigate container logs with {{site.data.keyword.logs_full_notm}}](/docs/containers?topic=containers-debug-with-observability#debug-observability-logs)

* [Check Kubernetes events with {{site.data.keyword.logs_full_notm}}](/docs/containers?topic=containers-debug-with-observability#debug-observability-events)

* [Next steps](/docs/containers?topic=containers-debug-with-observability#debug-observability-next)

* [Related links](/docs/containers?topic=containers-debug-with-observability#debug-observability-related)

[Reviewing service, API server, and worker node logs](/docs/containers?topic=containers-health-audit#health-audit)

* [Kubernetes API server audit logs](/docs/containers?topic=containers-health-audit#audit-api-server)

    * [Considerations and prerequisites](/docs/containers?topic=containers-health-audit#prereqs-apiserver-logs)

    * [Forwarding Kubernetes API audit logs to Cloud Logs](/docs/containers?topic=containers-health-audit#audit-api-server-la)

    * [Manage updates, rotate certificates, and encrypt in transit with HTTPS](/docs/containers?topic=containers-health-audit#secure-setup)

    * [Forwarding Kubernetes API audit logs to a resource in the {{site.data.keyword.cloud_notm}} private network](/docs/containers?topic=containers-health-audit#audit-api-server-priv)

    * [Forwarding Kubernetes API audit logs to an external server on the public Internet](/docs/containers?topic=containers-health-audit#audit-api-server-external)

    * [Managing API server log forwarding](/docs/containers?topic=containers-health-audit#audit-api-server-manage)

* [Service audit logs](/docs/containers?topic=containers-health-audit#audit-service)

[Enabling Flow Logs for VPC cluster components](/docs/containers?topic=containers-vpc-flow-log#vpc-flow-log)

* [Configuring a flow log collector](/docs/containers?topic=containers-vpc-flow-log#vpc-flow-log_create)

* [Viewing worker node flow logs](/docs/containers?topic=containers-vpc-flow-log#vpc-flow-log_view)

[{{site.data.keyword.logs_full_notm}} events](/docs/containers?topic=containers-at_events_ref#at_events_ref)

* [Cluster events](/docs/containers?topic=containers-at_events_ref#clusters-events)

* [Cluster account events](/docs/containers?topic=containers-at_events_ref#cluster-account-events)

* [Cluster add-on events](/docs/containers?topic=containers-at_events_ref#cluster-addons)

* [Fluentd logging events](/docs/containers?topic=containers-at_events_ref#at-fluentd)

* [Ingress ALB events](/docs/containers?topic=containers-at_events_ref#ingress-alb-events)

* [Ingress secret events](/docs/containers?topic=containers-at_events_ref#ingress-secret-events)

* [Observability events for logging and monitoring](/docs/containers?topic=containers-at_events_ref#at-lm)

* [NLB DNS events](/docs/containers?topic=containers-at_events_ref#ingress-nlb-dns-events)

* [Private service endpoint allowlist events](/docs/containers?topic=containers-at_events_ref#acl-events)

* [{{site.data.keyword.satelliteshort}} events](/docs/containers?topic=containers-at_events_ref#satellite-events)

* [Storage events](/docs/containers?topic=containers-at_events_ref#storage-events)

* [Worker node and worker pool events](/docs/containers?topic=containers-at_events_ref#worker-events)

* [Viewing your cluster events](/docs/containers?topic=containers-at_events_ref#at-ui)

[Deploying the Sysdig agent on edge worker nodes](/docs/containers?topic=containers-edge-sysdig#edge-sysdig)

[Preventing app workloads from running on edge worker nodes](/docs/containers?topic=containers-edge-workload-prevent#edge-workload-prevent)

* [Before you begin](/docs/containers?topic=containers-edge-workload-prevent#edge-workload-prereqs)


## Version history
{: #sitemap_version_history}


[Kubernetes version information](/docs/containers?topic=containers-cs_versions#cs_versions)

* [Available {{site.data.keyword.containerlong_notm}} versions](/docs/containers?topic=containers-cs_versions#cs_versions_available)

* [Update types](/docs/containers?topic=containers-cs_versions#update-types)

* [Release lifecycle](/docs/containers?topic=containers-cs_versions#release_lifecycle)

* [Preparing to update](/docs/containers?topic=containers-cs_versions#prep-up)

* [Archive](/docs/containers?topic=containers-cs_versions#k8s_version_archive)

[CIS Kubernetes Benchmark](/docs/containers?topic=containers-cis-benchmark#cis-benchmark)

* [Supported benchmark versions](/docs/containers?topic=containers-cis-benchmark#cis-benchmark-versions)

* [Using the benchmark](/docs/containers?topic=containers-cis-benchmark#cis-benchmark-use)

    * [What does the benchmark cover?](/docs/containers?topic=containers-cis-benchmark#benchmark-scope)

    * [What do the benchmark recommendations mean?](/docs/containers?topic=containers-cis-benchmark#benchmark-meaning)

    * [What parts of the benchmark am I responsible for?](/docs/containers?topic=containers-cis-benchmark#bencmark-resp)

    * [What if some part of the service fails to comply with a recommendation?](/docs/containers?topic=containers-cis-benchmark#bencmark-service-compliance)

    * [What else can I do to increase the security and compliance of my cluster?](/docs/containers?topic=containers-cis-benchmark#benchmark-what-else)

* [Running the worker node CIS Kubernetes benchmark](/docs/containers?topic=containers-cis-benchmark#cis-worker-test)


### Version 1.37
{: #sitemap_version_137}


[1.37 version information and update actions](/docs/containers?topic=containers-cs_versions_137#cs_versions_137)

* [Release timeline](/docs/containers?topic=containers-cs_versions_137#release_timeline_137)

* [Preparing to update](/docs/containers?topic=containers-cs_versions_137#prep-up-137)

    * [Update before master](/docs/containers?topic=containers-cs_versions_137#before-master-137)

    * [Update after master](/docs/containers?topic=containers-cs_versions_137#after-master-137)

[1.37 version change log](/docs/containers?topic=containers-changelog_137#changelog_137)

* [Overview](/docs/containers?topic=containers-changelog_137#changelog_overview_137)

* [Version 1.37](/docs/containers?topic=containers-changelog_137#137_components)

* [14 December 2026, Worker node fix pack 1.37.2_1524](/docs/containers?topic=containers-changelog_137#cl-boms-1372_1524_W)

* [10 December 2026, Master fix pack 1.37.2_1522](/docs/containers?topic=containers-changelog_137#cl-boms_master-1372_1522_M)

* [30 November 2026, Worker node fix pack 1.37.2_1523](/docs/containers?topic=containers-changelog_137#cl-boms-1372_1523_W)

* [03 November 2026, Master fix pack 1.37.1_1517](/docs/containers?topic=containers-changelog_137#cl-boms_master-1371_1517_M)

* [02 November 2026, Worker node fix pack 1.37.1_1521](/docs/containers?topic=containers-changelog_137#cl-boms-1371_1521_W)

* [27 October 2026, Worker node fix pack 1.37.1_1520](/docs/containers?topic=containers-changelog_137#cl-boms-1371_1520_W)

[1.37 CIS Kubernetes benchmark](/docs/containers?topic=containers-cis-benchmark-137#cis-benchmark-137)

* [1 Control plane components](/docs/containers?topic=containers-cis-benchmark-137#1-control-plane-components-137)

    * [1.1 Control plane node configuration files](/docs/containers?topic=containers-cis-benchmark-137#11-control-plane-node-configuration-files-137)

    * [1.2 API server](/docs/containers?topic=containers-cis-benchmark-137#12-api-server-137)

    * [1.3 Controller manager](/docs/containers?topic=containers-cis-benchmark-137#13-controller-manager-137)

    * [1.4 Scheduler](/docs/containers?topic=containers-cis-benchmark-137#14-scheduler-137)

* [2 Etcd](/docs/containers?topic=containers-cis-benchmark-137#2-etcd-137)

* [3 Control plane configuration](/docs/containers?topic=containers-cis-benchmark-137#3-control-plane-configuration-137)

    * [3.1 Authentication and authorization](/docs/containers?topic=containers-cis-benchmark-137#31-authentication-and-authorization-137)

    * [3.2 Logging](/docs/containers?topic=containers-cis-benchmark-137#32-logging-137)

* [4 Worker nodes](/docs/containers?topic=containers-cis-benchmark-137#4-worker-nodes-137)

    * [4.1 Worker node configuration files](/docs/containers?topic=containers-cis-benchmark-137#41-worker-node-configuration-files-137)

    * [4.2 Kubelet](/docs/containers?topic=containers-cis-benchmark-137#42-kubelet-137)

    * [4.3 Kube-proxy](/docs/containers?topic=containers-cis-benchmark-137#43-kube-proxy-137)

* [5 Policies](/docs/containers?topic=containers-cis-benchmark-137#5-policies-137)

    * [5.1 RBAC and service accounts](/docs/containers?topic=containers-cis-benchmark-137#51-rbac-and-service-accounts-137)

    * [5.2 Pod security standards](/docs/containers?topic=containers-cis-benchmark-137#52-pod-security-standards-137)

    * [5.3 Network policies and CNI](/docs/containers?topic=containers-cis-benchmark-137#53-network-policies-and-cni-137)

    * [5.4 Secrets management](/docs/containers?topic=containers-cis-benchmark-137#54-secrets-management-137)

    * [5.5 Extensible admission control](/docs/containers?topic=containers-cis-benchmark-137#55-extensible-admission-control-137)

    * [5.6 General policies](/docs/containers?topic=containers-cis-benchmark-137#56-general-policies-137)

* [{{site.data.keyword.IBM_notm}} remediations and explanations](/docs/containers?topic=containers-cis-benchmark-137#ibm-remediations-and-explanations-137)


### Version 1.36
{: #sitemap_version_136}


[1.36 version information and update actions](/docs/containers?topic=containers-cs_versions_136#cs_versions_136)

* [Release timeline](/docs/containers?topic=containers-cs_versions_136#release_timeline_136)

* [Preparing to update](/docs/containers?topic=containers-cs_versions_136#prep-up-136)

    * [Update before master](/docs/containers?topic=containers-cs_versions_136#before-master-136)

    * [Update after master](/docs/containers?topic=containers-cs_versions_136#after-master-136)

[1.36 version change log](/docs/containers?topic=containers-changelog_136#changelog_136)

* [Overview](/docs/containers?topic=containers-changelog_136#changelog_overview_136)

* [Version 1.36](/docs/containers?topic=containers-changelog_136#136_components)

* [14 December 2026, Worker node fix pack 1.36.6_1545](/docs/containers?topic=containers-changelog_136#cl-boms-1366_1545_W)

* [10 December 2026, Master fix pack 1.36.6_1543](/docs/containers?topic=containers-changelog_136#cl-boms_master-1366_1543_M)

* [30 November 2026, Worker node fix pack 1.36.6_1544](/docs/containers?topic=containers-changelog_136#cl-boms-1366_1544_W)

* [02 November 2026, Worker node fix pack 1.36.5_1540](/docs/containers?topic=containers-changelog_136#cl-boms-1365_1540_W)

* [29 October 2026, Master fix pack 1.36.5_1537](/docs/containers?topic=containers-changelog_136#cl-boms_master-1365_1537_M)

* [27 October 2026, Worker node fix pack 1.36.5_1539](/docs/containers?topic=containers-changelog_136#cl-boms-1365_1539_W)

* [20 October 2026, Worker node fix pack 1.36.5_1538](/docs/containers?topic=containers-changelog_136#cl-boms-1365_1538_W)

* [06 October 2026, Worker node fix pack 1.36.5_1536](/docs/containers?topic=containers-changelog_136#cl-boms-1365_1536_W)

* [05 October 2026, Master fix pack 1.36.5_1535](/docs/containers?topic=containers-changelog_136#cl-boms_master-1365_1535_M)

* [21 September 2026, Worker node fix pack 1.36.3_1530](/docs/containers?topic=containers-changelog_136#cl-boms-1363_1530_W)

* [08 September 2026, Worker node fix pack 1.36.3_1529](/docs/containers?topic=containers-changelog_136#cl-boms-1363_1529_W)

* [25 August 2026, Worker node fix pack 1.36.3_1527](/docs/containers?topic=containers-changelog_136#cl-boms-1363_1527_W)

* [12 August 2026, Worker node fix pack 1.36.3_1526](/docs/containers?topic=containers-changelog_136#cl-boms-1363_1526_W)

* [03 August 2026, Master fix pack 1.36.3_1525](/docs/containers?topic=containers-changelog_136#cl-boms_master-1363_1525_M)

* [28 July 2026, Worker node fix pack 1.36.2_1524](/docs/containers?topic=containers-changelog_136#cl-boms-1362_1524_W)

* [28 July 2026, Master fix pack 1.36.2_1523](/docs/containers?topic=containers-changelog_136#cl-boms_master-1362_1523_M)

* [13 July 2026, Worker node fix pack 1.36.2_1522](/docs/containers?topic=containers-changelog_136#cl-boms-1362_1522_W)

* [01 July 2026, Worker node fix pack 1.36.2_1519](/docs/containers?topic=containers-changelog_136#cl-boms-1362_1519_W)

[1.36 CIS Kubernetes benchmark](/docs/containers?topic=containers-cis-benchmark-136#cis-benchmark-136)

* [1 Control plane components](/docs/containers?topic=containers-cis-benchmark-136#1-control-plane-components-136)

    * [1.1 Control plane node configuration files](/docs/containers?topic=containers-cis-benchmark-136#11-control-plane-node-configuration-files-136)

    * [1.2 API server](/docs/containers?topic=containers-cis-benchmark-136#12-api-server-136)

    * [1.3 Controller manager](/docs/containers?topic=containers-cis-benchmark-136#13-controller-manager-136)

    * [1.4 Scheduler](/docs/containers?topic=containers-cis-benchmark-136#14-scheduler-136)

* [2 Etcd](/docs/containers?topic=containers-cis-benchmark-136#2-etcd-136)

* [3 Control plane configuration](/docs/containers?topic=containers-cis-benchmark-136#3-control-plane-configuration-136)

    * [3.1 Authentication and authorization](/docs/containers?topic=containers-cis-benchmark-136#31-authentication-and-authorization-136)

    * [3.2 Logging](/docs/containers?topic=containers-cis-benchmark-136#32-logging-136)

* [4 Worker nodes](/docs/containers?topic=containers-cis-benchmark-136#4-worker-nodes-136)

    * [4.1 Worker node configuration files](/docs/containers?topic=containers-cis-benchmark-136#41-worker-node-configuration-files-136)

    * [4.2 Kubelet](/docs/containers?topic=containers-cis-benchmark-136#42-kubelet-136)

    * [4.3 Kube-proxy](/docs/containers?topic=containers-cis-benchmark-136#43-kube-proxy-136)

* [5 Policies](/docs/containers?topic=containers-cis-benchmark-136#5-policies-136)

    * [5.1 RBAC and service accounts](/docs/containers?topic=containers-cis-benchmark-136#51-rbac-and-service-accounts-136)

    * [5.2 Pod security standards](/docs/containers?topic=containers-cis-benchmark-136#52-pod-security-standards-136)

    * [5.3 Network policies and CNI](/docs/containers?topic=containers-cis-benchmark-136#53-network-policies-and-cni-136)

    * [5.4 Secrets management](/docs/containers?topic=containers-cis-benchmark-136#54-secrets-management-136)

    * [5.5 Extensible admission control](/docs/containers?topic=containers-cis-benchmark-136#55-extensible-admission-control-136)

    * [5.6 General policies](/docs/containers?topic=containers-cis-benchmark-136#56-general-policies-136)

* [{{site.data.keyword.IBM_notm}} remediations and explanations](/docs/containers?topic=containers-cis-benchmark-136#ibm-remediations-and-explanations-136)


### Version 1.35
{: #sitemap_version_135}


[1.35 version information and update actions](/docs/containers?topic=containers-cs_versions_135#cs_versions_135)

* [Release timeline](/docs/containers?topic=containers-cs_versions_135#release_timeline_135)

* [Preparing to update](/docs/containers?topic=containers-cs_versions_135#prep-up-135)

    * [NodeLocal DNS enabled by default](/docs/containers?topic=containers-cs_versions_135#nodelocal-dns-135)

[1.35 version change log](/docs/containers?topic=containers-changelog_135#changelog_135)

* [Overview](/docs/containers?topic=containers-changelog_135#changelog_overview_135)

* [Version 1.35](/docs/containers?topic=containers-changelog_135#135_components)

* [14 December 2026, Worker node fix pack 1.35.10_1554](/docs/containers?topic=containers-changelog_135#cl-boms-13510_1554_W)

* [10 December 2026, Master fix pack 1.35.10_1552](/docs/containers?topic=containers-changelog_135#cl-boms_master-13510_1552_M)

* [30 November 2026, Worker node fix pack 1.35.10_1553](/docs/containers?topic=containers-changelog_135#cl-boms-13510_1553_W)

* [02 November 2026, Worker node fix pack 1.35.9_1551](/docs/containers?topic=containers-changelog_135#cl-boms-1359_1551_W)

* [29 October 2026, Master fix pack 1.35.9_1548](/docs/containers?topic=containers-changelog_135#cl-boms_master-1359_1548_M)

* [27 October 2026, Worker node fix pack 1.35.9_1550](/docs/containers?topic=containers-changelog_135#cl-boms-1359_1550_W)

* [20 October 2026, Worker node fix pack 1.35.9_1549](/docs/containers?topic=containers-changelog_135#cl-boms-1359_1549_W)

* [06 October 2026, Worker node fix pack 1.35.9_1547](/docs/containers?topic=containers-changelog_135#cl-boms-1359_1547_W)

* [05 October 2026, Master fix pack 1.35.9_1546](/docs/containers?topic=containers-changelog_135#cl-boms_master-1359_1546_M)

* [21 September 2026, Worker node fix pack 1.35.7_1544](/docs/containers?topic=containers-changelog_135#cl-boms-1357_1544_W)

* [08 September 2026, Worker node fix pack 1.35.7_1543](/docs/containers?topic=containers-changelog_135#cl-boms-1357_1543_W)

* [25 August 2026, Worker node fix pack 1.35.7_1541](/docs/containers?topic=containers-changelog_135#cl-boms-1357_1541_W)

* [12 August 2026, Worker node fix pack 1.35.7_1540](/docs/containers?topic=containers-changelog_135#cl-boms-1357_1540_W)

* [03 August 2026, Master fix pack 1.35.7_1539](/docs/containers?topic=containers-changelog_135#cl-boms_master-1357_1539_M)

* [28 July 2026, Worker node fix pack 1.35.6_1538](/docs/containers?topic=containers-changelog_135#cl-boms-1356_1538_W)

* [28 July 2026, Master fix pack 1.35.6_1536](/docs/containers?topic=containers-changelog_135#cl-boms_master-1356_1536_M)

* [13 July 2026, Worker node fix pack 1.35.6_1537](/docs/containers?topic=containers-changelog_135#cl-boms-1356_1537_W)

* [01 July 2026, Worker node fix pack 1.35.5_1535](/docs/containers?topic=containers-changelog_135#cl-boms-1355_1535_W)

* [26 June 2026, Master fix pack 1.35.5_1533](/docs/containers?topic=containers-changelog_135#cl-boms_master-1355_1533_M)

* [15 June 2026, Worker node fix pack 1.35.5_1534](/docs/containers?topic=containers-changelog_135#cl-boms-1355_1534_W)

* [03 June 2026, Worker node fix pack 1.35.5_1532](/docs/containers?topic=containers-changelog_135#cl-boms-1355_1532_W)

* [22 May 2026, Master fix pack 1.35.5_1530](/docs/containers?topic=containers-changelog_135#cl-boms_master-1355_1530_M)

* [20 May 2026, Worker node fix pack 1.35.5_1531](/docs/containers?topic=containers-changelog_135#cl-boms-1355_1531_W)

* [04 May 2026, Worker node fix pack 1.35.4_1528](/docs/containers?topic=containers-changelog_135#cl-boms-1354_1528_W)

* [27 April 2026, Master fix pack 1.35.4_1527](/docs/containers?topic=containers-changelog_135#cl-boms_master-1354_1527_M)

* [20 April 2026, Worker node fix pack 1.35.4_1527](/docs/containers?topic=containers-changelog_135#cl-boms-1354_1527_W)

* [06 April 2026, Worker node fix pack 1.35.3_1525](/docs/containers?topic=containers-changelog_135#cl-boms-1353_1525_W)

* [24 March 2026, Worker node fix pack 1.35.3_1523](/docs/containers?topic=containers-changelog_135#cl-boms-1353_1523_W)

* [11 March 2026, Worker node fix pack 1.35.1_1521](/docs/containers?topic=containers-changelog_135#cl-boms-1351_1521_W)

* [Worker node fix pack 1.35.1_1520, released 5 March 2026](/docs/containers?topic=containers-changelog_135#cl-boms-1351_1520_W)

[1.35 CIS Kubernetes benchmark](/docs/containers?topic=containers-cis-benchmark-135#cis-benchmark-135)

* [1 Master node security configuration](/docs/containers?topic=containers-cis-benchmark-135#1-master-node-security-configuration-135)

    * [1.1 Master node configuration files](/docs/containers?topic=containers-cis-benchmark-135#11-master-node-configuration-files-135)

    * [1.2 API server](/docs/containers?topic=containers-cis-benchmark-135#12-api-server-135)

    * [1.3 Controller manager](/docs/containers?topic=containers-cis-benchmark-135#13-controller-manager-135)

    * [1.4 Scheduler](/docs/containers?topic=containers-cis-benchmark-135#14-scheduler-135)

* [2 Etcd node configuration](/docs/containers?topic=containers-cis-benchmark-135#2-etcd-node-configuration-135)

* [3 Control plane configuration](/docs/containers?topic=containers-cis-benchmark-135#3-control-plane-configuration-135)

    * [3.1 Authentication and authorization](/docs/containers?topic=containers-cis-benchmark-135#31-authentication-and-authorization-135)

    * [3.2 Logging](/docs/containers?topic=containers-cis-benchmark-135#32-logging-135)

* [4 Worker node security configuration](/docs/containers?topic=containers-cis-benchmark-135#4-worker-node-security-configuration-135)

    * [4.1 Worker node configuration files](/docs/containers?topic=containers-cis-benchmark-135#41-worker-node-configuration-files-135)

    * [4.2 Kubelet](/docs/containers?topic=containers-cis-benchmark-135#42-kubelet-135)

* [5 Kubernetes policies](/docs/containers?topic=containers-cis-benchmark-135#5-kubernetes-policies-135)

    * [5.1 RBAC and service accounts](/docs/containers?topic=containers-cis-benchmark-135#51-rbac-and-service-accounts-135)

    * [5.2 Pod security policies](/docs/containers?topic=containers-cis-benchmark-135#52-pod-security-policies-135)

    * [5.3 Network policies and CNI](/docs/containers?topic=containers-cis-benchmark-135#53-network-policies-and-cni-135)

    * [5.4 Secrets management](/docs/containers?topic=containers-cis-benchmark-135#54-secrets-management-135)

    * [5.5 Extensible admission control](/docs/containers?topic=containers-cis-benchmark-135#55-extensible-admission-control-135)

    * [5.7 General policies](/docs/containers?topic=containers-cis-benchmark-135#57-general-policies-135)

    * [{{site.data.keyword.IBM_notm}} remediations and explanations](/docs/containers?topic=containers-cis-benchmark-135#ibm-remediations-and-explanations-135)


### Version 1.34
{: #sitemap_version_134}


[1.34 version information and update actions](/docs/containers?topic=containers-cs_versions_134#cs_versions_134)

* [Release timeline](/docs/containers?topic=containers-cs_versions_134#release_timeline_134)

* [Preparing to update](/docs/containers?topic=containers-cs_versions_134#prep-up-134)

    * [Update before master](/docs/containers?topic=containers-cs_versions_134#before_134)

    * [Update after master](/docs/containers?topic=containers-cs_versions_134#after_134)

[1.34 version change log](/docs/containers?topic=containers-changelog_134#changelog_134)

* [Overview](/docs/containers?topic=containers-changelog_134#changelog_overview_134)

* [Version 1.34](/docs/containers?topic=containers-changelog_134#134_components)

* [14 December 2026, Worker node fix pack 1.34.13_1576](/docs/containers?topic=containers-changelog_134#cl-boms-13413_1576_W)

* [10 December 2026, Master fix pack 1.34.13_1574](/docs/containers?topic=containers-changelog_134#cl-boms_master-13413_1574_M)

* [30 November 2026, Worker node fix pack 1.34.13_1575](/docs/containers?topic=containers-changelog_134#cl-boms-13413_1575_W)

* [02 November 2026, Worker node fix pack 1.34.12_1573](/docs/containers?topic=containers-changelog_134#cl-boms-13412_1573_W)

* [29 October 2026, Master fix pack 1.34.12_1570](/docs/containers?topic=containers-changelog_134#cl-boms_master-13412_1570_M)

* [27 October 2026, Worker node fix pack 1.34.12_1572](/docs/containers?topic=containers-changelog_134#cl-boms-13412_1572_W)

* [20 October 2026, Worker node fix pack 1.34.12_1571](/docs/containers?topic=containers-changelog_134#cl-boms-13412_1571_W)

* [06 October 2026, Worker node fix pack 1.34.12_1569](/docs/containers?topic=containers-changelog_134#cl-boms-13412_1569_W)

* [05 October 2026, Master fix pack 1.34.12_1568](/docs/containers?topic=containers-changelog_134#cl-boms_master-13412_1568_M)

* [21 September 2026, Worker node fix pack 1.34.10_1566](/docs/containers?topic=containers-changelog_134#cl-boms-13410_1566_W)

* [08 September 2026, Worker node fix pack 1.34.10_1565](/docs/containers?topic=containers-changelog_134#cl-boms-13410_1565_W)

* [25 August 2026, Worker node fix pack 1.34.10_1563](/docs/containers?topic=containers-changelog_134#cl-boms-13410_1563_W)

* [12 August 2026, Worker node fix pack 1.34.10_1562](/docs/containers?topic=containers-changelog_134#cl-boms-13410_1562_W)

* [03 August 2026, Master fix pack 1.34.10_1561](/docs/containers?topic=containers-changelog_134#cl-boms_master-13410_1561_M)

* [28 July 2026, Worker node fix pack 1.34.9_1560](/docs/containers?topic=containers-changelog_134#cl-boms-1349_1560_W)

* [28 July 2026, Master fix pack 1.34.9_1558](/docs/containers?topic=containers-changelog_134#cl-boms_master-1349_1558_M)

* [13 July 2026, Worker node fix pack 1.34.9_1559](/docs/containers?topic=containers-changelog_134#cl-boms-1349_1559_W)

* [01 July 2026, Worker node fix pack 1.34.8_1557](/docs/containers?topic=containers-changelog_134#cl-boms-1348_1557_W)

* [26 June 2026, Master fix pack 1.34.8_1555](/docs/containers?topic=containers-changelog_134#cl-boms_master-1348_1555_M)

* [15 June 2026, Worker node fix pack 1.34.8_1556](/docs/containers?topic=containers-changelog_134#cl-boms-1348_1556_W)

* [03 June 2026, Worker node fix pack 1.34.8_1554](/docs/containers?topic=containers-changelog_134#cl-boms-1348_1554_W)

* [22 May 2026, Master fix pack 1.34.8_1552](/docs/containers?topic=containers-changelog_134#cl-boms_master-1348_1552_M)

* [20 May 2026, Worker node fix pack 1.34.8_1553](/docs/containers?topic=containers-changelog_134#cl-boms-1348_1553_W)

* [04 May 2026, Worker node fix pack 1.34.7_1551](/docs/containers?topic=containers-changelog_134#cl-boms-1347_1551_W)

* [27 April 2026, Master fix pack 1.34.7_1550](/docs/containers?topic=containers-changelog_134#cl-boms_master-1347_1550_M)

* [20 April 2026, Worker node fix pack 1.34.7_1550](/docs/containers?topic=containers-changelog_134#cl-boms-1347_1550_W)

* [06 April 2026, Worker node fix pack 1.34.6_1548](/docs/containers?topic=containers-changelog_134#cl-boms-1346_1548_W)

* [24 March 2026, Worker node fix pack 1.34.6_1547](/docs/containers?topic=containers-changelog_134#cl-boms-1346_1547_W)

* [11 March 2026, Worker node fix pack 1.34.4_1545](/docs/containers?topic=containers-changelog_134#cl-boms-1344_1545_W)

* [24 February 2026, Worker node fix pack 1.34.4_1544](/docs/containers?topic=containers-changelog_134#cl-boms-1344_1544_W)

* [09 February 2026, Worker node fix pack 1.34.3_1542](/docs/containers?topic=containers-changelog_134#cl-boms-1343_1542_W)

* [27 January 2026, Worker node fix pack 1.34.3_1541](/docs/containers?topic=containers-changelog_134#cl-boms-1343_1541_W)

* [Master fix pack 1.34.3_1539, released 21 January 2026](/docs/containers?topic=containers-changelog_134#1343_1539_M)

* [17 January 2026, Worker node fix pack 1.34.2_1540](/docs/containers?topic=containers-changelog_134#cl-boms-1342_1540_W)

* [12 January 2026, Worker node fix pack 1.34.2_1537](/docs/containers?topic=containers-changelog_134#cl-boms-1342_1537_W)

* [29 December 2025, Worker node fix pack 1.34.2_1536](/docs/containers?topic=containers-changelog_134#cl-boms-1342_1536_W)

* [16 December 2025, Worker node fix pack 1.34.2_1535](/docs/containers?topic=containers-changelog_134#cl-boms-1342_1535_W)

* [Master fix pack 1.34.2_1534, released 10 December 2025](/docs/containers?topic=containers-changelog_134#1342_1534_M)

* [03 December 2025, Worker node fix pack 1.34.1_1531](/docs/containers?topic=containers-changelog_134#cl-boms-1341_1531_W)

* [17 November 2025, Worker node fix pack 1.34.1_1530](/docs/containers?topic=containers-changelog_134#cl-boms-1341_1530_W)

[1.34 CIS Kubernetes benchmark](/docs/containers?topic=containers-cis-benchmark-134#cis-benchmark-134)

* [1 Master node security configuration](/docs/containers?topic=containers-cis-benchmark-134#1-master-node-security-configuration-134)

    * [1.1 Master node configuration files](/docs/containers?topic=containers-cis-benchmark-134#11-master-node-configuration-files-134)

    * [1.2 API server](/docs/containers?topic=containers-cis-benchmark-134#12-api-server-134)

    * [1.3 Controller manager](/docs/containers?topic=containers-cis-benchmark-134#13-controller-manager-134)

    * [1.4 Scheduler](/docs/containers?topic=containers-cis-benchmark-134#14-scheduler-134)

* [2 Etcd node configuration](/docs/containers?topic=containers-cis-benchmark-134#2-etcd-node-configuration-134)

* [3 Control plane configuration](/docs/containers?topic=containers-cis-benchmark-134#3-control-plane-configuration-134)

    * [3.1 Authentication and authorization](/docs/containers?topic=containers-cis-benchmark-134#31-authentication-and-authorization-134)

    * [3.2 Logging](/docs/containers?topic=containers-cis-benchmark-134#32-logging-134)

* [4 Worker node security configuration](/docs/containers?topic=containers-cis-benchmark-134#4-worker-node-security-configuration-134)

    * [4.1 Worker node configuration files](/docs/containers?topic=containers-cis-benchmark-134#41-worker-node-configuration-files-134)

    * [4.2 Kubelet](/docs/containers?topic=containers-cis-benchmark-134#42-kubelet-134)

* [5 Kubernetes policies](/docs/containers?topic=containers-cis-benchmark-134#5-kubernetes-policies-134)

    * [5.1 RBAC and service accounts](/docs/containers?topic=containers-cis-benchmark-134#51-rbac-and-service-accounts-134)

    * [5.2 Pod security policies](/docs/containers?topic=containers-cis-benchmark-134#52-pod-security-policies-134)

    * [5.3 Network policies and CNI](/docs/containers?topic=containers-cis-benchmark-134#53-network-policies-and-cni-134)

    * [5.4 Secrets management](/docs/containers?topic=containers-cis-benchmark-134#54-secrets-management-134)

    * [5.5 Extensible admission control](/docs/containers?topic=containers-cis-benchmark-134#55-extensible-admission-control-134)

    * [5.7 General policies](/docs/containers?topic=containers-cis-benchmark-134#57-general-policies-134)

    * [{{site.data.keyword.IBM_notm}} remediations and explanations](/docs/containers?topic=containers-cis-benchmark-134#ibm-remediations-and-explanations-134)


## CLI reference
{: #sitemap_cli_reference}


[{{site.data.keyword.containerlong_notm}} CLI Map](/docs/containers?topic=containers-icks_map#icks_map)

* [`api` commands](/docs/containers?topic=containers-icks_map#icks_map_api)

* [`api-key` commands](/docs/containers?topic=containers-icks_map#icks_map_api-key)

* [`cluster` commands](/docs/containers?topic=containers-icks_map#icks_map_cluster)

* [`credential` commands](/docs/containers?topic=containers-icks_map#icks_map_credential)

* [`experimental` commands](/docs/containers?topic=containers-icks_map#icks_map_experimental)

* [`flavor` commands](/docs/containers?topic=containers-icks_map#icks_map_flavor)

* [`infra-permissions` commands](/docs/containers?topic=containers-icks_map#icks_map_infra-permissions)

* [`ingress` commands](/docs/containers?topic=containers-icks_map#icks_map_ingress)

* [`kms` commands](/docs/containers?topic=containers-icks_map#icks_map_kms)

* [`locations` commands](/docs/containers?topic=containers-icks_map#icks_map_locations)

* [`logging` commands](/docs/containers?topic=containers-icks_map#icks_map_logging)

* [`messages` commands](/docs/containers?topic=containers-icks_map#icks_map_messages)

* [`nlb-dns` commands](/docs/containers?topic=containers-icks_map#icks_map_nlb-dns)

* [`quota` commands](/docs/containers?topic=containers-icks_map#icks_map_quota)

* [`script` commands](/docs/containers?topic=containers-icks_map#icks_map_script)

* [`security-group` commands](/docs/containers?topic=containers-icks_map#icks_map_security-group)

* [`storage` commands](/docs/containers?topic=containers-icks_map#icks_map_storage)

* [`subnets` commands](/docs/containers?topic=containers-icks_map#icks_map_subnets)

* [`versions` commands](/docs/containers?topic=containers-icks_map#icks_map_versions)

* [`vlan` commands](/docs/containers?topic=containers-icks_map#icks_map_vlan)

* [`vni` commands](/docs/containers?topic=containers-icks_map#icks_map_vni)

* [`vpc` commands](/docs/containers?topic=containers-icks_map#icks_map_vpc)

* [`webhook-create` commands](/docs/containers?topic=containers-icks_map#icks_map_webhook-create)

* [`worker` commands](/docs/containers?topic=containers-icks_map#icks_map_worker)

* [`worker-pool` commands](/docs/containers?topic=containers-icks_map#icks_map_worker-pool)

* [`zone` commands](/docs/containers?topic=containers-icks_map#icks_map_zone)

[{{site.data.keyword.containerlong_notm}} CLI plug-in reference](/docs/containers?topic=containers-kubernetes-service-cli#kubernetes-service-cli)

* [Global options](/docs/containers?topic=containers-kubernetes-service-cli#ks-cli-global-options)

* [`ibmcloud ks help`](/docs/containers?topic=containers-kubernetes-service-cli#help-cli)

* [Api commands](/docs/containers?topic=containers-kubernetes-service-cli#api-cli)

    * [`ibmcloud ks api`](/docs/containers?topic=containers-kubernetes-service-cli#api-cli)

* [Api-key commands](/docs/containers?topic=containers-kubernetes-service-cli#api-key-cli)

    * [`ibmcloud ks api-key help`](/docs/containers?topic=containers-kubernetes-service-cli#api-key-help-cli)

    * [`ibmcloud ks api-key info`](/docs/containers?topic=containers-kubernetes-service-cli#api-key-info-cli)

    * [`ibmcloud ks api-key reset`](/docs/containers?topic=containers-kubernetes-service-cli#api-key-reset-cli)

* [Cluster commands](/docs/containers?topic=containers-kubernetes-service-cli#cluster-cli)

    * [`ibmcloud ks cluster addon disable acm`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-disable-acm-cli)

    * [`ibmcloud ks cluster addon disable alb-oauth-proxy`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-disable-alb-oauth-proxy-cli)

    * [`ibmcloud ks cluster addon disable cluster-autoscaler`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-disable-cluster-autoscaler-cli)

    * [`ibmcloud ks cluster addon disable debug-tool`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-disable-debug-tool-cli)

    * [`ibmcloud ks cluster addon disable headlamp`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-disable-headlamp-cli)

    * [`ibmcloud ks cluster addon disable help`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-disable-help-cli)

    * [`ibmcloud ks cluster addon disable hpcs-router`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-disable-hpcs-router-cli)

    * [`ibmcloud ks cluster addon disable ibm-storage-operator`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-disable-ibm-storage-operator-cli)

    * [`ibmcloud ks cluster addon disable image-key-synchronizer`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-disable-image-key-synchronizer-cli)

    * [`ibmcloud ks cluster addon disable istio`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-disable-istio-cli)

    * [`ibmcloud ks cluster addon disable istio-extras`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-disable-istio-extras-cli)

    * [`ibmcloud ks cluster addon disable istio-sample-bookinfo`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-disable-istio-sample-bookinfo-cli)

    * [`ibmcloud ks cluster addon disable knative`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-disable-knative-cli)

    * [`ibmcloud ks cluster addon disable kube-terminal`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-disable-kube-terminal-cli)

    * [`ibmcloud ks cluster addon disable openshift-data-foundation`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-disable-openshift-data-foundation-cli)

    * [`ibmcloud ks cluster addon disable static-route`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-disable-static-route-cli)

    * [`ibmcloud ks cluster addon disable vpc-block-csi-driver`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-disable-vpc-block-csi-driver-cli)

    * [`ibmcloud ks cluster addon enable acm`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-enable-acm-cli)

    * [`ibmcloud ks cluster addon enable alb-oauth-proxy`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-enable-alb-oauth-proxy-cli)

    * [`ibmcloud ks cluster addon enable cluster-autoscaler`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-enable-cluster-autoscaler-cli)

    * [`ibmcloud ks cluster addon enable debug-tool`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-enable-debug-tool-cli)

    * [`ibmcloud ks cluster addon enable headlamp`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-enable-headlamp-cli)

    * [`ibmcloud ks cluster addon enable help`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-enable-help-cli)

    * [`ibmcloud ks cluster addon enable hpcs-router`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-enable-hpcs-router-cli)

    * [`ibmcloud ks cluster addon enable ibm-storage-operator`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-enable-ibm-storage-operator-cli)

    * [`ibmcloud ks cluster addon enable image-key-synchronizer`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-enable-image-key-synchronizer-cli)

    * [`ibmcloud ks cluster addon enable istio`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-enable-istio-cli)

    * [`ibmcloud ks cluster addon enable istio-extras`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-enable-istio-extras-cli)

    * [`ibmcloud ks cluster addon enable istio-sample-bookinfo`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-enable-istio-sample-bookinfo-cli)

    * [`ibmcloud ks cluster addon enable openshift-data-foundation`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-enable-openshift-data-foundation-cli)

    * [`ibmcloud ks cluster addon enable static-route`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-enable-static-route-cli)

    * [`ibmcloud ks cluster addon enable vpc-block-csi-driver`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-enable-vpc-block-csi-driver-cli)

    * [`ibmcloud ks cluster addon get`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-get-cli)

    * [`ibmcloud ks cluster addon help`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-help-cli)

    * [`ibmcloud ks cluster addon ls`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-ls-cli)

    * [`ibmcloud ks cluster addon options`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-options-cli)

    * [`ibmcloud ks cluster addon update acm`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-update-acm-cli)

    * [`ibmcloud ks cluster addon update alb-oauth-proxy`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-update-alb-oauth-proxy-cli)

    * [`ibmcloud ks cluster addon update cluster-autoscaler`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-update-cluster-autoscaler-cli)

    * [`ibmcloud ks cluster addon update debug-tool`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-update-debug-tool-cli)

    * [`ibmcloud ks cluster addon update headlamp`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-update-headlamp-cli)

    * [`ibmcloud ks cluster addon update help`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-update-help-cli)

    * [`ibmcloud ks cluster addon update hpcs-router`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-update-hpcs-router-cli)

    * [`ibmcloud ks cluster addon update ibm-storage-operator`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-update-ibm-storage-operator-cli)

    * [`ibmcloud ks cluster addon update image-key-synchronizer`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-update-image-key-synchronizer-cli)

    * [`ibmcloud ks cluster addon update istio`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-update-istio-cli)

    * [`ibmcloud ks cluster addon update istio-extras`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-update-istio-extras-cli)

    * [`ibmcloud ks cluster addon update istio-sample-bookinfo`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-update-istio-sample-bookinfo-cli)

    * [`ibmcloud ks cluster addon update knative`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-update-knative-cli)

    * [`ibmcloud ks cluster addon update kube-terminal`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-update-kube-terminal-cli)

    * [`ibmcloud ks cluster addon update openshift-data-foundation`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-update-openshift-data-foundation-cli)

    * [`ibmcloud ks cluster addon update static-route`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-update-static-route-cli)

    * [`ibmcloud ks cluster addon update vpc-block-csi-driver`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-update-vpc-block-csi-driver-cli)

    * [`ibmcloud ks cluster addon versions`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-addon-versions-cli)

    * [`ibmcloud ks cluster ca create`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-ca-create-cli)

    * [`ibmcloud ks cluster ca get`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-ca-get-cli)

    * [`ibmcloud ks cluster ca help`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-ca-help-cli)

    * [`ibmcloud ks cluster ca rotate`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-ca-rotate-cli)

    * [`ibmcloud ks cluster ca status`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-ca-status-cli)

    * [`ibmcloud ks cluster config`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-config-cli)

    * [`ibmcloud ks cluster create classic`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-create-classic-cli)

    * [`ibmcloud ks cluster create help`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-create-help-cli)

    * [`ibmcloud ks cluster create satellite`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-create-satellite-cli)

    * [`ibmcloud ks cluster create vpc-classic`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-create-vpc-classic-cli)

    * [`ibmcloud ks cluster create vpc-gen2`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-create-vpc-gen2-cli)

    * [`ibmcloud ks cluster get`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-get-cli)

    * [`ibmcloud ks cluster help`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-help-cli)

    * [`ibmcloud ks cluster image-security disable`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-image-security-disable-cli)

    * [`ibmcloud ks cluster image-security enable`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-image-security-enable-cli)

    * [`ibmcloud ks cluster image-security help`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-image-security-help-cli)

    * [`ibmcloud ks cluster ls`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-ls-cli)

    * [`ibmcloud ks cluster master audit-webhook get`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-audit-webhook-get-cli)

    * [`ibmcloud ks cluster master audit-webhook help`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-audit-webhook-help-cli)

    * [`ibmcloud ks cluster master audit-webhook set`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-audit-webhook-set-cli)

    * [`ibmcloud ks cluster master audit-webhook unset`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-audit-webhook-unset-cli)

    * [`ibmcloud ks cluster master console-oauth-access get`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-console-oauth-access-get-cli)

    * [`ibmcloud ks cluster master console-oauth-access help`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-console-oauth-access-help-cli)

    * [`ibmcloud ks cluster master console-oauth-access set`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-console-oauth-access-set-cli)

    * [`ibmcloud ks cluster master help`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-help-cli)

    * [`ibmcloud ks cluster master pod-security get`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-pod-security-get-cli)

    * [`ibmcloud ks cluster master pod-security help`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-pod-security-help-cli)

    * [`ibmcloud ks cluster master pod-security policy disable`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-pod-security-policy-disable-cli)

    * [`ibmcloud ks cluster master pod-security policy enable`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-pod-security-policy-enable-cli)

    * [`ibmcloud ks cluster master pod-security policy get`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-pod-security-policy-get-cli)

    * [`ibmcloud ks cluster master pod-security policy help`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-pod-security-policy-help-cli)

    * [`ibmcloud ks cluster master pod-security set`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-pod-security-set-cli)

    * [`ibmcloud ks cluster master pod-security unset`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-pod-security-unset-cli)

    * [`ibmcloud ks cluster master private-service-endpoint allowlist add`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-private-service-endpoint-allowlist-add-cli)

    * [`ibmcloud ks cluster master private-service-endpoint allowlist disable`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-private-service-endpoint-allowlist-disable-cli)

    * [`ibmcloud ks cluster master private-service-endpoint allowlist enable`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-private-service-endpoint-allowlist-enable-cli)

    * [`ibmcloud ks cluster master private-service-endpoint allowlist get`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-private-service-endpoint-allowlist-get-cli)

    * [`ibmcloud ks cluster master private-service-endpoint allowlist help`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-private-service-endpoint-allowlist-help-cli)

    * [`ibmcloud ks cluster master private-service-endpoint allowlist rm`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-private-service-endpoint-allowlist-rm-cli)

    * [`ibmcloud ks cluster master private-service-endpoint enable`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-private-service-endpoint-enable-cli)

    * [`ibmcloud ks cluster master private-service-endpoint help`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-private-service-endpoint-help-cli)

    * [`ibmcloud ks cluster master public-service-endpoint disable`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-public-service-endpoint-disable-cli)

    * [`ibmcloud ks cluster master public-service-endpoint enable`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-public-service-endpoint-enable-cli)

    * [`ibmcloud ks cluster master public-service-endpoint help`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-public-service-endpoint-help-cli)

    * [`ibmcloud ks cluster master refresh`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-refresh-cli)

    * [`ibmcloud ks cluster master satellite-service-endpoint allowlist add`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-satellite-service-endpoint-allowlist-add-cli)

    * [`ibmcloud ks cluster master satellite-service-endpoint allowlist disable`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-satellite-service-endpoint-allowlist-disable-cli)

    * [`ibmcloud ks cluster master satellite-service-endpoint allowlist enable`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-satellite-service-endpoint-allowlist-enable-cli)

    * [`ibmcloud ks cluster master satellite-service-endpoint allowlist get`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-satellite-service-endpoint-allowlist-get-cli)

    * [`ibmcloud ks cluster master satellite-service-endpoint allowlist help`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-satellite-service-endpoint-allowlist-help-cli)

    * [`ibmcloud ks cluster master satellite-service-endpoint allowlist rm`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-satellite-service-endpoint-allowlist-rm-cli)

    * [`ibmcloud ks cluster master satellite-service-endpoint help`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-satellite-service-endpoint-help-cli)

    * [`ibmcloud ks cluster master update`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-master-update-cli)

    * [`ibmcloud ks cluster pull-secret apply`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-pull-secret-apply-cli)

    * [`ibmcloud ks cluster pull-secret help`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-pull-secret-help-cli)

    * [`ibmcloud ks cluster rm`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-rm-cli)

    * [`ibmcloud ks cluster service bind`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-service-bind-cli)

    * [`ibmcloud ks cluster service help`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-service-help-cli)

    * [`ibmcloud ks cluster service ls`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-service-ls-cli)

    * [`ibmcloud ks cluster service unbind`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-service-unbind-cli)

    * [`ibmcloud ks cluster subnet add`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-subnet-add-cli)

    * [`ibmcloud ks cluster subnet create`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-subnet-create-cli)

    * [`ibmcloud ks cluster subnet detach`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-subnet-detach-cli)

    * [`ibmcloud ks cluster subnet help`](/docs/containers?topic=containers-kubernetes-service-cli#cluster-subnet-help-cli)

* [Credential commands](/docs/containers?topic=containers-kubernetes-service-cli#credential-cli)

    * [`ibmcloud ks credential get`](/docs/containers?topic=containers-kubernetes-service-cli#credential-get-cli)

    * [`ibmcloud ks credential help`](/docs/containers?topic=containers-kubernetes-service-cli#credential-help-cli)

    * [`ibmcloud ks credential set classic`](/docs/containers?topic=containers-kubernetes-service-cli#credential-set-classic-cli)

    * [`ibmcloud ks credential set help`](/docs/containers?topic=containers-kubernetes-service-cli#credential-set-help-cli)

    * [`ibmcloud ks credential unset`](/docs/containers?topic=containers-kubernetes-service-cli#credential-unset-cli)

* [Experimental commands](/docs/containers?topic=containers-kubernetes-service-cli#experimental-cli)

    * [`ibmcloud ks experimental cluster help`](/docs/containers?topic=containers-kubernetes-service-cli#experimental-cluster-help-cli)

    * [`ibmcloud ks experimental cluster master help`](/docs/containers?topic=containers-kubernetes-service-cli#experimental-cluster-master-help-cli)

    * [`ibmcloud ks experimental cluster master update-versions`](/docs/containers?topic=containers-kubernetes-service-cli#experimental-cluster-master-update-versions-cli)

    * [`ibmcloud ks experimental help`](/docs/containers?topic=containers-kubernetes-service-cli#experimental-help-cli)

    * [`ibmcloud ks experimental trusted-profile default get`](/docs/containers?topic=containers-kubernetes-service-cli#experimental-trusted-profile-default-get-cli)

    * [`ibmcloud ks experimental trusted-profile default help`](/docs/containers?topic=containers-kubernetes-service-cli#experimental-trusted-profile-default-help-cli)

    * [`ibmcloud ks experimental trusted-profile default set`](/docs/containers?topic=containers-kubernetes-service-cli#experimental-trusted-profile-default-set-cli)

    * [`ibmcloud ks experimental trusted-profile get`](/docs/containers?topic=containers-kubernetes-service-cli#experimental-trusted-profile-get-cli)

    * [`ibmcloud ks experimental trusted-profile help`](/docs/containers?topic=containers-kubernetes-service-cli#experimental-trusted-profile-help-cli)

    * [`ibmcloud ks experimental trusted-profile set`](/docs/containers?topic=containers-kubernetes-service-cli#experimental-trusted-profile-set-cli)

* [Flavor commands](/docs/containers?topic=containers-kubernetes-service-cli#flavor-cli)

    * [`ibmcloud ks flavor get`](/docs/containers?topic=containers-kubernetes-service-cli#flavor-get-cli)

    * [`ibmcloud ks flavor help`](/docs/containers?topic=containers-kubernetes-service-cli#flavor-help-cli)

    * [`ibmcloud ks flavor ls`](/docs/containers?topic=containers-kubernetes-service-cli#flavor-ls-cli)

* [Infra-permissions commands](/docs/containers?topic=containers-kubernetes-service-cli#infra-permissions-cli)

    * [`ibmcloud ks infra-permissions get`](/docs/containers?topic=containers-kubernetes-service-cli#infra-permissions-get-cli)

    * [`ibmcloud ks infra-permissions help`](/docs/containers?topic=containers-kubernetes-service-cli#infra-permissions-help-cli)

* [Ingress commands](/docs/containers?topic=containers-kubernetes-service-cli#ingress-cli)

    * [`ibmcloud ks ingress alb autoscale get`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-alb-autoscale-get-cli)

    * [`ibmcloud ks ingress alb autoscale help`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-alb-autoscale-help-cli)

    * [`ibmcloud ks ingress alb autoscale set`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-alb-autoscale-set-cli)

    * [`ibmcloud ks ingress alb autoscale unset`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-alb-autoscale-unset-cli)

    * [`ibmcloud ks ingress alb autoupdate disable`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-alb-autoupdate-disable-cli)

    * [`ibmcloud ks ingress alb autoupdate enable`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-alb-autoupdate-enable-cli)

    * [`ibmcloud ks ingress alb autoupdate get`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-alb-autoupdate-get-cli)

    * [`ibmcloud ks ingress alb autoupdate help`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-alb-autoupdate-help-cli)

    * [`ibmcloud ks ingress alb create classic`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-alb-create-classic-cli)

    * [`ibmcloud ks ingress alb create help`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-alb-create-help-cli)

    * [`ibmcloud ks ingress alb create vpc-gen2`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-alb-create-vpc-gen2-cli)

    * [`ibmcloud ks ingress alb disable`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-alb-disable-cli)

    * [`ibmcloud ks ingress alb enable classic`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-alb-enable-classic-cli)

    * [`ibmcloud ks ingress alb enable help`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-alb-enable-help-cli)

    * [`ibmcloud ks ingress alb enable vpc-gen2`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-alb-enable-vpc-gen2-cli)

    * [`ibmcloud ks ingress alb get`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-alb-get-cli)

    * [`ibmcloud ks ingress alb health-checker disable`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-alb-health-checker-disable-cli)

    * [`ibmcloud ks ingress alb health-checker enable`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-alb-health-checker-enable-cli)

    * [`ibmcloud ks ingress alb health-checker get`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-alb-health-checker-get-cli)

    * [`ibmcloud ks ingress alb health-checker help`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-alb-health-checker-help-cli)

    * [`ibmcloud ks ingress alb help`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-alb-help-cli)

    * [`ibmcloud ks ingress alb ls`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-alb-ls-cli)

    * [`ibmcloud ks ingress alb update`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-alb-update-cli)

    * [`ibmcloud ks ingress alb versions`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-alb-versions-cli)

    * [`ibmcloud ks ingress domain create`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-domain-create-cli)

    * [`ibmcloud ks ingress domain default help`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-domain-default-help-cli)

    * [`ibmcloud ks ingress domain default replace`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-domain-default-replace-cli)

    * [`ibmcloud ks ingress domain get`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-domain-get-cli)

    * [`ibmcloud ks ingress domain help`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-domain-help-cli)

    * [`ibmcloud ks ingress domain ls`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-domain-ls-cli)

    * [`ibmcloud ks ingress domain rm`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-domain-rm-cli)

    * [`ibmcloud ks ingress domain secret help`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-domain-secret-help-cli)

    * [`ibmcloud ks ingress domain secret regenerate`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-domain-secret-regenerate-cli)

    * [`ibmcloud ks ingress domain secret rm`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-domain-secret-rm-cli)

    * [`ibmcloud ks ingress domain update`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-domain-update-cli)

    * [`ibmcloud ks ingress help`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-help-cli)

    * [`ibmcloud ks ingress instance default help`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-instance-default-help-cli)

    * [`ibmcloud ks ingress instance default set`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-instance-default-set-cli)

    * [`ibmcloud ks ingress instance default unset`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-instance-default-unset-cli)

    * [`ibmcloud ks ingress instance get`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-instance-get-cli)

    * [`ibmcloud ks ingress instance help`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-instance-help-cli)

    * [`ibmcloud ks ingress instance ls`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-instance-ls-cli)

    * [`ibmcloud ks ingress instance register`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-instance-register-cli)

    * [`ibmcloud ks ingress instance unregister`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-instance-unregister-cli)

    * [`ibmcloud ks ingress load-balancer backend help`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-load-balancer-backend-help-cli)

    * [`ibmcloud ks ingress load-balancer backend set`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-load-balancer-backend-set-cli)

    * [`ibmcloud ks ingress load-balancer get`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-load-balancer-get-cli)

    * [`ibmcloud ks ingress load-balancer help`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-load-balancer-help-cli)

    * [`ibmcloud ks ingress load-balancer proxy-protocol disable`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-load-balancer-proxy-protocol-disable-cli)

    * [`ibmcloud ks ingress load-balancer proxy-protocol enable`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-load-balancer-proxy-protocol-enable-cli)

    * [`ibmcloud ks ingress load-balancer proxy-protocol help`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-load-balancer-proxy-protocol-help-cli)

    * [`ibmcloud ks ingress secret create`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-secret-create-cli)

    * [`ibmcloud ks ingress secret field add`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-secret-field-add-cli)

    * [`ibmcloud ks ingress secret field help`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-secret-field-help-cli)

    * [`ibmcloud ks ingress secret field ls`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-secret-field-ls-cli)

    * [`ibmcloud ks ingress secret field rm`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-secret-field-rm-cli)

    * [`ibmcloud ks ingress secret get`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-secret-get-cli)

    * [`ibmcloud ks ingress secret help`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-secret-help-cli)

    * [`ibmcloud ks ingress secret ls`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-secret-ls-cli)

    * [`ibmcloud ks ingress secret rm`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-secret-rm-cli)

    * [`ibmcloud ks ingress secret update`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-secret-update-cli)

    * [`ibmcloud ks ingress security help`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-security-help-cli)

    * [`ibmcloud ks ingress security port80 disable`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-security-port80-disable-cli)

    * [`ibmcloud ks ingress security port80 enable`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-security-port80-enable-cli)

    * [`ibmcloud ks ingress security port80 get`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-security-port80-get-cli)

    * [`ibmcloud ks ingress security port80 help`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-security-port80-help-cli)

    * [`ibmcloud ks ingress status-report disable`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-status-report-disable-cli)

    * [`ibmcloud ks ingress status-report enable`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-status-report-enable-cli)

    * [`ibmcloud ks ingress status-report get`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-status-report-get-cli)

    * [`ibmcloud ks ingress status-report help`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-status-report-help-cli)

    * [`ibmcloud ks ingress status-report ignored-errors add`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-status-report-ignored-errors-add-cli)

    * [`ibmcloud ks ingress status-report ignored-errors help`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-status-report-ignored-errors-help-cli)

    * [`ibmcloud ks ingress status-report ignored-errors ls`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-status-report-ignored-errors-ls-cli)

    * [`ibmcloud ks ingress status-report ignored-errors rm`](/docs/containers?topic=containers-kubernetes-service-cli#ingress-status-report-ignored-errors-rm-cli)

* [Kms commands](/docs/containers?topic=containers-kubernetes-service-cli#kms-cli)

    * [`ibmcloud ks kms crk help`](/docs/containers?topic=containers-kubernetes-service-cli#kms-crk-help-cli)

    * [`ibmcloud ks kms crk ls`](/docs/containers?topic=containers-kubernetes-service-cli#kms-crk-ls-cli)

    * [`ibmcloud ks kms enable`](/docs/containers?topic=containers-kubernetes-service-cli#kms-enable-cli)

    * [`ibmcloud ks kms help`](/docs/containers?topic=containers-kubernetes-service-cli#kms-help-cli)

    * [`ibmcloud ks kms instance help`](/docs/containers?topic=containers-kubernetes-service-cli#kms-instance-help-cli)

    * [`ibmcloud ks kms instance ls`](/docs/containers?topic=containers-kubernetes-service-cli#kms-instance-ls-cli)

* [Locations commands](/docs/containers?topic=containers-kubernetes-service-cli#locations-cli)

    * [`ibmcloud ks locations`](/docs/containers?topic=containers-kubernetes-service-cli#locations-cli)

* [Logging commands](/docs/containers?topic=containers-kubernetes-service-cli#logging-cli)

    * [`ibmcloud ks logging autoupdate disable`](/docs/containers?topic=containers-kubernetes-service-cli#logging-autoupdate-disable-cli)

    * [`ibmcloud ks logging autoupdate enable`](/docs/containers?topic=containers-kubernetes-service-cli#logging-autoupdate-enable-cli)

    * [`ibmcloud ks logging autoupdate get`](/docs/containers?topic=containers-kubernetes-service-cli#logging-autoupdate-get-cli)

    * [`ibmcloud ks logging autoupdate help`](/docs/containers?topic=containers-kubernetes-service-cli#logging-autoupdate-help-cli)

    * [`ibmcloud ks logging config create`](/docs/containers?topic=containers-kubernetes-service-cli#logging-config-create-cli)

    * [`ibmcloud ks logging config get`](/docs/containers?topic=containers-kubernetes-service-cli#logging-config-get-cli)

    * [`ibmcloud ks logging config help`](/docs/containers?topic=containers-kubernetes-service-cli#logging-config-help-cli)

    * [`ibmcloud ks logging config rm`](/docs/containers?topic=containers-kubernetes-service-cli#logging-config-rm-cli)

    * [`ibmcloud ks logging config update`](/docs/containers?topic=containers-kubernetes-service-cli#logging-config-update-cli)

    * [`ibmcloud ks logging filter create`](/docs/containers?topic=containers-kubernetes-service-cli#logging-filter-create-cli)

    * [`ibmcloud ks logging filter get`](/docs/containers?topic=containers-kubernetes-service-cli#logging-filter-get-cli)

    * [`ibmcloud ks logging filter help`](/docs/containers?topic=containers-kubernetes-service-cli#logging-filter-help-cli)

    * [`ibmcloud ks logging filter rm`](/docs/containers?topic=containers-kubernetes-service-cli#logging-filter-rm-cli)

    * [`ibmcloud ks logging filter update`](/docs/containers?topic=containers-kubernetes-service-cli#logging-filter-update-cli)

    * [`ibmcloud ks logging help`](/docs/containers?topic=containers-kubernetes-service-cli#logging-help-cli)

    * [`ibmcloud ks logging refresh`](/docs/containers?topic=containers-kubernetes-service-cli#logging-refresh-cli)

* [Messages commands](/docs/containers?topic=containers-kubernetes-service-cli#messages-cli)

    * [`ibmcloud ks messages`](/docs/containers?topic=containers-kubernetes-service-cli#messages-cli)

* [Nlb-dns commands](/docs/containers?topic=containers-kubernetes-service-cli#nlb-dns-cli)

    * [`ibmcloud ks nlb-dns add`](/docs/containers?topic=containers-kubernetes-service-cli#nlb-dns-add-cli)

    * [`ibmcloud ks nlb-dns create classic`](/docs/containers?topic=containers-kubernetes-service-cli#nlb-dns-create-classic-cli)

    * [`ibmcloud ks nlb-dns create help`](/docs/containers?topic=containers-kubernetes-service-cli#nlb-dns-create-help-cli)

    * [`ibmcloud ks nlb-dns create vpc-gen2`](/docs/containers?topic=containers-kubernetes-service-cli#nlb-dns-create-vpc-gen2-cli)

    * [`ibmcloud ks nlb-dns get`](/docs/containers?topic=containers-kubernetes-service-cli#nlb-dns-get-cli)

    * [`ibmcloud ks nlb-dns help`](/docs/containers?topic=containers-kubernetes-service-cli#nlb-dns-help-cli)

    * [`ibmcloud ks nlb-dns ls`](/docs/containers?topic=containers-kubernetes-service-cli#nlb-dns-ls-cli)

    * [`ibmcloud ks nlb-dns monitor configure`](/docs/containers?topic=containers-kubernetes-service-cli#nlb-dns-monitor-configure-cli)

    * [`ibmcloud ks nlb-dns monitor disable`](/docs/containers?topic=containers-kubernetes-service-cli#nlb-dns-monitor-disable-cli)

    * [`ibmcloud ks nlb-dns monitor enable`](/docs/containers?topic=containers-kubernetes-service-cli#nlb-dns-monitor-enable-cli)

    * [`ibmcloud ks nlb-dns monitor get`](/docs/containers?topic=containers-kubernetes-service-cli#nlb-dns-monitor-get-cli)

    * [`ibmcloud ks nlb-dns monitor help`](/docs/containers?topic=containers-kubernetes-service-cli#nlb-dns-monitor-help-cli)

    * [`ibmcloud ks nlb-dns monitor ls`](/docs/containers?topic=containers-kubernetes-service-cli#nlb-dns-monitor-ls-cli)

    * [`ibmcloud ks nlb-dns replace`](/docs/containers?topic=containers-kubernetes-service-cli#nlb-dns-replace-cli)

    * [`ibmcloud ks nlb-dns rm classic`](/docs/containers?topic=containers-kubernetes-service-cli#nlb-dns-rm-classic-cli)

    * [`ibmcloud ks nlb-dns rm help`](/docs/containers?topic=containers-kubernetes-service-cli#nlb-dns-rm-help-cli)

    * [`ibmcloud ks nlb-dns rm vpc-gen2`](/docs/containers?topic=containers-kubernetes-service-cli#nlb-dns-rm-vpc-gen2-cli)

    * [`ibmcloud ks nlb-dns secret help`](/docs/containers?topic=containers-kubernetes-service-cli#nlb-dns-secret-help-cli)

    * [`ibmcloud ks nlb-dns secret regenerate`](/docs/containers?topic=containers-kubernetes-service-cli#nlb-dns-secret-regenerate-cli)

    * [`ibmcloud ks nlb-dns secret rm`](/docs/containers?topic=containers-kubernetes-service-cli#nlb-dns-secret-rm-cli)

* [Quota commands](/docs/containers?topic=containers-kubernetes-service-cli#quota-cli)

    * [`ibmcloud ks quota help`](/docs/containers?topic=containers-kubernetes-service-cli#quota-help-cli)

    * [`ibmcloud ks quota ls`](/docs/containers?topic=containers-kubernetes-service-cli#quota-ls-cli)

* [Script commands](/docs/containers?topic=containers-kubernetes-service-cli#script-cli)

    * [`ibmcloud ks script help`](/docs/containers?topic=containers-kubernetes-service-cli#script-help-cli)

    * [`ibmcloud ks script update`](/docs/containers?topic=containers-kubernetes-service-cli#script-update-cli)

* [Security-group commands](/docs/containers?topic=containers-kubernetes-service-cli#security-group-cli)

    * [`ibmcloud ks security-group help`](/docs/containers?topic=containers-kubernetes-service-cli#security-group-help-cli)

    * [`ibmcloud ks security-group ls`](/docs/containers?topic=containers-kubernetes-service-cli#security-group-ls-cli)

    * [`ibmcloud ks security-group reset`](/docs/containers?topic=containers-kubernetes-service-cli#security-group-reset-cli)

    * [`ibmcloud ks security-group sync`](/docs/containers?topic=containers-kubernetes-service-cli#security-group-sync-cli)

* [Storage commands](/docs/containers?topic=containers-kubernetes-service-cli#storage-cli)

    * [`ibmcloud ks storage attachment create`](/docs/containers?topic=containers-kubernetes-service-cli#storage-attachment-create-cli)

    * [`ibmcloud ks storage attachment get`](/docs/containers?topic=containers-kubernetes-service-cli#storage-attachment-get-cli)

    * [`ibmcloud ks storage attachment help`](/docs/containers?topic=containers-kubernetes-service-cli#storage-attachment-help-cli)

    * [`ibmcloud ks storage attachment ls`](/docs/containers?topic=containers-kubernetes-service-cli#storage-attachment-ls-cli)

    * [`ibmcloud ks storage attachment rm`](/docs/containers?topic=containers-kubernetes-service-cli#storage-attachment-rm-cli)

    * [`ibmcloud ks storage help`](/docs/containers?topic=containers-kubernetes-service-cli#storage-help-cli)

    * [`ibmcloud ks storage volume get`](/docs/containers?topic=containers-kubernetes-service-cli#storage-volume-get-cli)

    * [`ibmcloud ks storage volume help`](/docs/containers?topic=containers-kubernetes-service-cli#storage-volume-help-cli)

    * [`ibmcloud ks storage volume ls`](/docs/containers?topic=containers-kubernetes-service-cli#storage-volume-ls-cli)

* [Subnets commands](/docs/containers?topic=containers-kubernetes-service-cli#subnets-cli)

    * [`ibmcloud ks subnets`](/docs/containers?topic=containers-kubernetes-service-cli#subnets-cli)

* [Versions commands](/docs/containers?topic=containers-kubernetes-service-cli#versions-cli)

    * [`ibmcloud ks versions`](/docs/containers?topic=containers-kubernetes-service-cli#versions-cli)

* [Vlan commands](/docs/containers?topic=containers-kubernetes-service-cli#vlan-cli)

    * [`ibmcloud ks vlan help`](/docs/containers?topic=containers-kubernetes-service-cli#vlan-help-cli)

    * [`ibmcloud ks vlan ls`](/docs/containers?topic=containers-kubernetes-service-cli#vlan-ls-cli)

    * [`ibmcloud ks vlan spanning get`](/docs/containers?topic=containers-kubernetes-service-cli#vlan-spanning-get-cli)

    * [`ibmcloud ks vlan spanning help`](/docs/containers?topic=containers-kubernetes-service-cli#vlan-spanning-help-cli)

* [Vni commands](/docs/containers?topic=containers-kubernetes-service-cli#vni-cli)

    * [`ibmcloud ks vni attach baremetal`](/docs/containers?topic=containers-kubernetes-service-cli#vni-attach-baremetal-cli)

    * [`ibmcloud ks vni attach help`](/docs/containers?topic=containers-kubernetes-service-cli#vni-attach-help-cli)

    * [`ibmcloud ks vni attach virtual`](/docs/containers?topic=containers-kubernetes-service-cli#vni-attach-virtual-cli)

    * [`ibmcloud ks vni detach`](/docs/containers?topic=containers-kubernetes-service-cli#vni-detach-cli)

    * [`ibmcloud ks vni help`](/docs/containers?topic=containers-kubernetes-service-cli#vni-help-cli)

    * [`ibmcloud ks vni ls`](/docs/containers?topic=containers-kubernetes-service-cli#vni-ls-cli)

* [Vpc commands](/docs/containers?topic=containers-kubernetes-service-cli#vpc-cli)

    * [`ibmcloud ks vpc help`](/docs/containers?topic=containers-kubernetes-service-cli#vpc-help-cli)

    * [`ibmcloud ks vpc ls`](/docs/containers?topic=containers-kubernetes-service-cli#vpc-ls-cli)

    * [`ibmcloud ks vpc outbound-traffic-protection disable`](/docs/containers?topic=containers-kubernetes-service-cli#vpc-outbound-traffic-protection-disable-cli)

    * [`ibmcloud ks vpc outbound-traffic-protection enable`](/docs/containers?topic=containers-kubernetes-service-cli#vpc-outbound-traffic-protection-enable-cli)

    * [`ibmcloud ks vpc outbound-traffic-protection help`](/docs/containers?topic=containers-kubernetes-service-cli#vpc-outbound-traffic-protection-help-cli)

    * [`ibmcloud ks vpc secure-by-default enable`](/docs/containers?topic=containers-kubernetes-service-cli#vpc-secure-by-default-enable-cli)

    * [`ibmcloud ks vpc secure-by-default help`](/docs/containers?topic=containers-kubernetes-service-cli#vpc-secure-by-default-help-cli)

* [Webhook-create commands](/docs/containers?topic=containers-kubernetes-service-cli#webhook-create-cli)

    * [`ibmcloud ks webhook-create`](/docs/containers?topic=containers-kubernetes-service-cli#webhook-create-cli)

* [Worker commands](/docs/containers?topic=containers-kubernetes-service-cli#worker-cli)

    * [`ibmcloud ks worker get`](/docs/containers?topic=containers-kubernetes-service-cli#worker-get-cli)

    * [`ibmcloud ks worker help`](/docs/containers?topic=containers-kubernetes-service-cli#worker-help-cli)

    * [`ibmcloud ks worker ls`](/docs/containers?topic=containers-kubernetes-service-cli#worker-ls-cli)

    * [`ibmcloud ks worker reboot`](/docs/containers?topic=containers-kubernetes-service-cli#worker-reboot-cli)

    * [`ibmcloud ks worker reload`](/docs/containers?topic=containers-kubernetes-service-cli#worker-reload-cli)

    * [`ibmcloud ks worker replace`](/docs/containers?topic=containers-kubernetes-service-cli#worker-replace-cli)

    * [`ibmcloud ks worker rm`](/docs/containers?topic=containers-kubernetes-service-cli#worker-rm-cli)

    * [`ibmcloud ks worker update`](/docs/containers?topic=containers-kubernetes-service-cli#worker-update-cli)

* [Worker-pool commands](/docs/containers?topic=containers-kubernetes-service-cli#worker-pool-cli)

    * [`ibmcloud ks worker-pool create classic`](/docs/containers?topic=containers-kubernetes-service-cli#worker-pool-create-classic-cli)

    * [`ibmcloud ks worker-pool create help`](/docs/containers?topic=containers-kubernetes-service-cli#worker-pool-create-help-cli)

    * [`ibmcloud ks worker-pool create satellite`](/docs/containers?topic=containers-kubernetes-service-cli#worker-pool-create-satellite-cli)

    * [`ibmcloud ks worker-pool create vpc-classic`](/docs/containers?topic=containers-kubernetes-service-cli#worker-pool-create-vpc-classic-cli)

    * [`ibmcloud ks worker-pool create vpc-gen2`](/docs/containers?topic=containers-kubernetes-service-cli#worker-pool-create-vpc-gen2-cli)

    * [`ibmcloud ks worker-pool get`](/docs/containers?topic=containers-kubernetes-service-cli#worker-pool-get-cli)

    * [`ibmcloud ks worker-pool help`](/docs/containers?topic=containers-kubernetes-service-cli#worker-pool-help-cli)

    * [`ibmcloud ks worker-pool label help`](/docs/containers?topic=containers-kubernetes-service-cli#worker-pool-label-help-cli)

    * [`ibmcloud ks worker-pool label rm`](/docs/containers?topic=containers-kubernetes-service-cli#worker-pool-label-rm-cli)

    * [`ibmcloud ks worker-pool label set`](/docs/containers?topic=containers-kubernetes-service-cli#worker-pool-label-set-cli)

    * [`ibmcloud ks worker-pool ls`](/docs/containers?topic=containers-kubernetes-service-cli#worker-pool-ls-cli)

    * [`ibmcloud ks worker-pool operating-system help`](/docs/containers?topic=containers-kubernetes-service-cli#worker-pool-operating-system-help-cli)

    * [`ibmcloud ks worker-pool operating-system set`](/docs/containers?topic=containers-kubernetes-service-cli#worker-pool-operating-system-set-cli)

    * [`ibmcloud ks worker-pool rebalance`](/docs/containers?topic=containers-kubernetes-service-cli#worker-pool-rebalance-cli)

    * [`ibmcloud ks worker-pool resize`](/docs/containers?topic=containers-kubernetes-service-cli#worker-pool-resize-cli)

    * [`ibmcloud ks worker-pool rm`](/docs/containers?topic=containers-kubernetes-service-cli#worker-pool-rm-cli)

    * [`ibmcloud ks worker-pool taint help`](/docs/containers?topic=containers-kubernetes-service-cli#worker-pool-taint-help-cli)

    * [`ibmcloud ks worker-pool taint rm`](/docs/containers?topic=containers-kubernetes-service-cli#worker-pool-taint-rm-cli)

    * [`ibmcloud ks worker-pool taint set`](/docs/containers?topic=containers-kubernetes-service-cli#worker-pool-taint-set-cli)

    * [`ibmcloud ks worker-pool zones`](/docs/containers?topic=containers-kubernetes-service-cli#worker-pool-zones-cli)

* [Zone commands](/docs/containers?topic=containers-kubernetes-service-cli#zone-cli)

    * [`ibmcloud ks zone add classic`](/docs/containers?topic=containers-kubernetes-service-cli#zone-add-classic-cli)

    * [`ibmcloud ks zone add help`](/docs/containers?topic=containers-kubernetes-service-cli#zone-add-help-cli)

    * [`ibmcloud ks zone add satellite`](/docs/containers?topic=containers-kubernetes-service-cli#zone-add-satellite-cli)

    * [`ibmcloud ks zone add vpc-classic`](/docs/containers?topic=containers-kubernetes-service-cli#zone-add-vpc-classic-cli)

    * [`ibmcloud ks zone add vpc-gen2`](/docs/containers?topic=containers-kubernetes-service-cli#zone-add-vpc-gen2-cli)

    * [`ibmcloud ks zone help`](/docs/containers?topic=containers-kubernetes-service-cli#zone-help-cli)

    * [`ibmcloud ks zone ls`](/docs/containers?topic=containers-kubernetes-service-cli#zone-ls-cli)

    * [`ibmcloud ks zone network-set`](/docs/containers?topic=containers-kubernetes-service-cli#zone-network-set-cli)

    * [`ibmcloud ks zone rm`](/docs/containers?topic=containers-kubernetes-service-cli#zone-rm-cli)

[CLI change log](/docs/containers?topic=containers-cs_cli_changelog#cs_cli_changelog)

* [Version v1.0.907](/docs/containers?topic=containers-cs_cli_changelog#cli-01907)

* [Version v1.0.905](/docs/containers?topic=containers-cs_cli_changelog#cli-01905)

* [Version v1.0.904](/docs/containers?topic=containers-cs_cli_changelog#cli-01904)

* [Version v1.0.901](/docs/containers?topic=containers-cs_cli_changelog#cli-01901)

* [Version v1.0.899](/docs/containers?topic=containers-cs_cli_changelog#cli-01899)

* [Version v1.0.896](/docs/containers?topic=containers-cs_cli_changelog#cli-01896)

* [Version v1.0.892](/docs/containers?topic=containers-cs_cli_changelog#cli-01892)

* [Version v1.0.877](/docs/containers?topic=containers-cs_cli_changelog#cli-01877)

* [Version v1.0.864](/docs/containers?topic=containers-cs_cli_changelog#cli-01864)

* [Version v1.0.843](/docs/containers?topic=containers-cs_cli_changelog#cli-01843)

* [Version v1.0.829](/docs/containers?topic=containers-cs_cli_changelog#cli-01829)

* [Version v1.0.815](/docs/containers?topic=containers-cs_cli_changelog#cli-01815)

* [Version v1.0.804](/docs/containers?topic=containers-cs_cli_changelog#cli-01804)

* [Version v1.0.796](/docs/containers?topic=containers-cs_cli_changelog#cli-01796)

* [Version v1.0.791](/docs/containers?topic=containers-cs_cli_changelog#cli-01791)

* [Version v1.0.775](/docs/containers?topic=containers-cs_cli_changelog#cli-01775)

* [Version v1.0.773](/docs/containers?topic=containers-cs_cli_changelog#cli-01773)

* [Version v1.0.770](/docs/containers?topic=containers-cs_cli_changelog#cli-01770)

* [Version v1.0.768](/docs/containers?topic=containers-cs_cli_changelog#cli-01768)

* [Version v1.0.765](/docs/containers?topic=containers-cs_cli_changelog#cli-01765)

* [Version v1.0.763](/docs/containers?topic=containers-cs_cli_changelog#cli-01763)

* [Version v1.0.762](/docs/containers?topic=containers-cs_cli_changelog#cli-01762)

* [Version v1.0.760](/docs/containers?topic=containers-cs_cli_changelog#cli-01760)

* [Version v1.0.759](/docs/containers?topic=containers-cs_cli_changelog#cli-01759)

* [Version v1.0.756](/docs/containers?topic=containers-cs_cli_changelog#cli-01756)

* [Version v1.0.753](/docs/containers?topic=containers-cs_cli_changelog#cli-01753)

* [Version v1.0.745](/docs/containers?topic=containers-cs_cli_changelog#cli-01745)

* [Version v1.0.732](/docs/containers?topic=containers-cs_cli_changelog#cli-01732)

* [Version v1.0.727](/docs/containers?topic=containers-cs_cli_changelog#cli-01727)

* [Version v1.0.724](/docs/containers?topic=containers-cs_cli_changelog#cli-01724)

* [Version v1.0.718](/docs/containers?topic=containers-cs_cli_changelog#cli-01078)

* [Version v1.0.717](/docs/containers?topic=containers-cs_cli_changelog#cli-010717)

* [Version v1.0.715](/docs/containers?topic=containers-cs_cli_changelog#cli-010715)

* [Version v1.0.714](/docs/containers?topic=containers-cs_cli_changelog#cli-010714)

* [Version v1.0.706](/docs/containers?topic=containers-cs_cli_changelog#cli-010706)

* [Version v1.0.687](/docs/containers?topic=containers-cs_cli_changelog#cli-010687)

* [Version v1.0.679](/docs/containers?topic=containers-cs_cli_changelog#cli-010679)

* [Version v1.0.677](/docs/containers?topic=containers-cs_cli_changelog#cli-010677)

* [Version v1.0.674](/docs/containers?topic=containers-cs_cli_changelog#cli-010674)

* [Version v1.0.673](/docs/containers?topic=containers-cs_cli_changelog#cli-010673)

* [Version v1.0.665](/docs/containers?topic=containers-cs_cli_changelog#cli-010665)

* [Version v1.0.657](/docs/containers?topic=containers-cs_cli_changelog#cli-010657)

* [Version v1.0.652](/docs/containers?topic=containers-cs_cli_changelog#cli-010652)

* [Version v1.0.640](/docs/containers?topic=containers-cs_cli_changelog#cli-010640)

* [Version v1.0.638](/docs/containers?topic=containers-cs_cli_changelog#cli-010638)

* [Version v1.0.635](/docs/containers?topic=containers-cs_cli_changelog#cli-010635)

* [Version v1.0.632](/docs/containers?topic=containers-cs_cli_changelog#cli-010632)

* [Version v1.0.630](/docs/containers?topic=containers-cs_cli_changelog#cli-010630)

* [Version v1.0.628](/docs/containers?topic=containers-cs_cli_changelog#cli-010628)

* [Version v1.0.618](/docs/containers?topic=containers-cs_cli_changelog#cli-010618)

* [Version v1.0.617](/docs/containers?topic=containers-cs_cli_changelog#cli-010617)

* [Version v1.0.613](/docs/containers?topic=containers-cs_cli_changelog#cli-010613)

* [Version v1.0.601](/docs/containers?topic=containers-cs_cli_changelog#cli-010601)

* [Version v1.0.597](/docs/containers?topic=containers-cs_cli_changelog#cli-01597)

* [Version v1.0.595](/docs/containers?topic=containers-cs_cli_changelog#cli-01959)

* [Version v1.0.589](/docs/containers?topic=containers-cs_cli_changelog#cli-01589)


## API reference
{: #sitemap_api_reference}


[Rest API reference](https://cloud.ibm.com/apidocs/kubernetes/containers-v1-v2){: external}

[GraphQL API reference](/docs/containers?topic=containers-cs-graphql-api#cs-graphql-api)

* [Queries](/docs/containers?topic=containers-cs-graphql-api#queries)

    * [`node`](/docs/containers?topic=containers-cs-graphql-api#node)

    * [`resourceGroup`](/docs/containers?topic=containers-cs-graphql-api#resourcegroup)

    * [`satelliteConnectors`](/docs/containers?topic=containers-cs-graphql-api#satelliteconnectors)

* [Mutations](/docs/containers?topic=containers-cs-graphql-api#mutations)

    * [`addVirtualNetworkInterfaceToBareMetalNode`](/docs/containers?topic=containers-cs-graphql-api#addvirtualnetworkinterfacetobaremetalnode)

    * [`addVirtualNetworkInterfaceToVirtualNode`](/docs/containers?topic=containers-cs-graphql-api#addvirtualnetworkinterfacetovirtualnode)

    * [`createKubernetesWorkloadMigrationPlan`](/docs/containers?topic=containers-cs-graphql-api#createkubernetesworkloadmigrationplan)

    * [`createSatelliteConnector`](/docs/containers?topic=containers-cs-graphql-api#createsatelliteconnector)

    * [`createVPCKubernetesClusterFromTemplate`](/docs/containers?topic=containers-cs-graphql-api#createvpckubernetesclusterfromtemplate)

    * [`createVPCKubernetesClusterTemplate`](/docs/containers?topic=containers-cs-graphql-api#createvpckubernetesclustertemplate)

    * [`reinitializeKubernetesNode`](/docs/containers?topic=containers-cs-graphql-api#reinitializekubernetesnode)

    * [`removeSatelliteConnector`](/docs/containers?topic=containers-cs-graphql-api#removesatelliteconnector)

    * [`removeVirtualNetworkInterfaceFromNode`](/docs/containers?topic=containers-cs-graphql-api#removevirtualnetworkinterfacefromnode)

    * [`setKubernetesClusterTrustedProfile`](/docs/containers?topic=containers-cs-graphql-api#setkubernetesclustertrustedprofile)

    * [`setResourceGroupDefaultTrustedProfile`](/docs/containers?topic=containers-cs-graphql-api#setresourcegroupdefaulttrustedprofile)

    * [`startKubernetesWorkloadMigration`](/docs/containers?topic=containers-cs-graphql-api#startkubernetesworkloadmigration)

    * [`updateSatelliteLocation`](/docs/containers?topic=containers-cs-graphql-api#updatesatellitelocation)

* [Object types](/docs/containers?topic=containers-cs-graphql-api#object-types)

    * [Account](/docs/containers?topic=containers-cs-graphql-api#account)

    * [AddVirtualNetworkInterfaceToBareMetalNodePayload](/docs/containers?topic=containers-cs-graphql-api#addvirtualnetworkinterfacetobaremetalnodepayload)

    * [AddVirtualNetworkInterfaceToVirtualNodePayload](/docs/containers?topic=containers-cs-graphql-api#addvirtualnetworkinterfacetovirtualnodepayload)

    * [BareMetalNetworkAttachmentByVLAN](/docs/containers?topic=containers-cs-graphql-api#baremetalnetworkattachmentbyvlan)

    * [BareMetalVirtualNetworkInterface](/docs/containers?topic=containers-cs-graphql-api#baremetalvirtualnetworkinterface)

    * [ClassicKubernetesClusterServiceEndpointsTemplate](/docs/containers?topic=containers-cs-graphql-api#classickubernetesclusterserviceendpointstemplate)

    * [ClassicKubernetesClusterTemplate](/docs/containers?topic=containers-cs-graphql-api#classickubernetesclustertemplate)

    * [ClassicKubernetesClusterVPCMigrationStatus](/docs/containers?topic=containers-cs-graphql-api#classickubernetesclustervpcmigrationstatus)

    * [ClassicKubernetesNamespaceTemplate](/docs/containers?topic=containers-cs-graphql-api#classickubernetesnamespacetemplate)

    * [CreateKubernetesWorkloadMigrationPlanPayload](/docs/containers?topic=containers-cs-graphql-api#createkubernetesworkloadmigrationplanpayload)

    * [CreateSatelliteConnectorPayload](/docs/containers?topic=containers-cs-graphql-api#createsatelliteconnectorpayload)

    * [CreateVPCKubernetesClusterFromTemplatePayload](/docs/containers?topic=containers-cs-graphql-api#createvpckubernetesclusterfromtemplatepayload)

    * [CreateVPCKubernetesClusterTemplatePayload](/docs/containers?topic=containers-cs-graphql-api#createvpckubernetesclustertemplatepayload)

    * [InstanceNetworkAttachment](/docs/containers?topic=containers-cs-graphql-api#instancenetworkattachment)

    * [KeyValuePair](/docs/containers?topic=containers-cs-graphql-api#keyvaluepair)

    * [KubernetesCluster](/docs/containers?topic=containers-cs-graphql-api#kubernetescluster)

    * [KubernetesClusterAddOnTemplate](/docs/containers?topic=containers-cs-graphql-api#kubernetesclusteraddontemplate)

    * [KubernetesClusterKeyManagementTemplate](/docs/containers?topic=containers-cs-graphql-api#kubernetesclusterkeymanagementtemplate)

    * [KubernetesClusterVPCMigration](/docs/containers?topic=containers-cs-graphql-api#kubernetesclustervpcmigration)

    * [KubernetesClusterVPCMigrationPlan](/docs/containers?topic=containers-cs-graphql-api#kubernetesclustervpcmigrationplan)

    * [KubernetesNodePoolTemplate](/docs/containers?topic=containers-cs-graphql-api#kubernetesnodepooltemplate)

    * [KubernetesWorkloadMigrationPlan](/docs/containers?topic=containers-cs-graphql-api#kubernetesworkloadmigrationplan)

    * [KubernetesWorkloadMigrationPlanDetails](/docs/containers?topic=containers-cs-graphql-api#kubernetesworkloadmigrationplandetails)

    * [Region](/docs/containers?topic=containers-cs-graphql-api#region)

    * [ReinitializeKubernetesNodePayload](/docs/containers?topic=containers-cs-graphql-api#reinitializekubernetesnodepayload)

    * [RemoveSatelliteConnectorPayload](/docs/containers?topic=containers-cs-graphql-api#removesatelliteconnectorpayload)

    * [RemoveVirtualNetworkInterfaceFromNodePayload](/docs/containers?topic=containers-cs-graphql-api#removevirtualnetworkinterfacefromnodepayload)

    * [ResourceGroup](/docs/containers?topic=containers-cs-graphql-api#resourcegroup)

    * [SatelliteConnector](/docs/containers?topic=containers-cs-graphql-api#satelliteconnector)

    * [SatelliteLocation](/docs/containers?topic=containers-cs-graphql-api#satellitelocation)

    * [SecurityGroup](/docs/containers?topic=containers-cs-graphql-api#securitygroup)

    * [SetKubernetesClusterTrustedProfilePayload](/docs/containers?topic=containers-cs-graphql-api#setkubernetesclustertrustedprofilepayload)

    * [SetResourceGroupDefaultTrustedProfilePayload](/docs/containers?topic=containers-cs-graphql-api#setresourcegroupdefaulttrustedprofilepayload)

    * [StartKubernetesWorkloadMigrationPayload](/docs/containers?topic=containers-cs-graphql-api#startkubernetesworkloadmigrationpayload)

    * [Subnet](/docs/containers?topic=containers-cs-graphql-api#subnet)

    * [TrustedProfile](/docs/containers?topic=containers-cs-graphql-api#trustedprofile)

    * [UpdateSatelliteLocationPayload](/docs/containers?topic=containers-cs-graphql-api#updatesatellitelocationpayload)

    * [VPCBareMetalKubernetesNode](/docs/containers?topic=containers-cs-graphql-api#vpcbaremetalkubernetesnode)

    * [VPCKubernetesClusterTemplate](/docs/containers?topic=containers-cs-graphql-api#vpckubernetesclustertemplate)

    * [VPCMigrationCalicoNetworkPolicy](/docs/containers?topic=containers-cs-graphql-api#vpcmigrationcaliconetworkpolicy)

    * [VPCMigrationComponentAddOnStatus](/docs/containers?topic=containers-cs-graphql-api#vpcmigrationcomponentaddonstatus)

    * [VPCMigrationComponentClusterStatus](/docs/containers?topic=containers-cs-graphql-api#vpcmigrationcomponentclusterstatus)

    * [VPCMigrationComponentGlobalResourcesStatus](/docs/containers?topic=containers-cs-graphql-api#vpcmigrationcomponentglobalresourcesstatus)

    * [VPCMigrationComponentPolicyStatus](/docs/containers?topic=containers-cs-graphql-api#vpcmigrationcomponentpolicystatus)

    * [VPCMigrationExternalName](/docs/containers?topic=containers-cs-graphql-api#vpcmigrationexternalname)

    * [VPCMigrationHost](/docs/containers?topic=containers-cs-graphql-api#vpcmigrationhost)

    * [VPCMigrationHostMapping](/docs/containers?topic=containers-cs-graphql-api#vpcmigrationhostmapping)

    * [VPCMigrationIngress](/docs/containers?topic=containers-cs-graphql-api#vpcmigrationingress)

    * [VPCMigrationKubernetesNetworkPolicy](/docs/containers?topic=containers-cs-graphql-api#vpcmigrationkubernetesnetworkpolicy)

    * [VPCMigrationLoadBalancer](/docs/containers?topic=containers-cs-graphql-api#vpcmigrationloadbalancer)

    * [VPCMigrationLoadBalancerTypeMapping](/docs/containers?topic=containers-cs-graphql-api#vpcmigrationloadbalancertypemapping)

    * [VPCMigrationNamespaceDetails](/docs/containers?topic=containers-cs-graphql-api#vpcmigrationnamespacedetails)

    * [VPCMigrationNamespaceNetworking](/docs/containers?topic=containers-cs-graphql-api#vpcmigrationnamespacenetworking)

    * [VPCMigrationNamespaceStatus](/docs/containers?topic=containers-cs-graphql-api#vpcmigrationnamespacestatus)

    * [VPCMigrationNodePort](/docs/containers?topic=containers-cs-graphql-api#vpcmigrationnodeport)

    * [VPCMigrationNote](/docs/containers?topic=containers-cs-graphql-api#vpcmigrationnote)

    * [VPCMigrationRoute](/docs/containers?topic=containers-cs-graphql-api#vpcmigrationroute)

    * [VPCMigrationStorage](/docs/containers?topic=containers-cs-graphql-api#vpcmigrationstorage)

    * [VPCMigrationStorageClassNameMapping](/docs/containers?topic=containers-cs-graphql-api#vpcmigrationstorageclassnamemapping)

    * [VPCVirtualKubernetesNode](/docs/containers?topic=containers-cs-graphql-api#vpcvirtualkubernetesnode)

    * [VirtualServerVirtualNetworkInterface](/docs/containers?topic=containers-cs-graphql-api#virtualservervirtualnetworkinterface)

* [Interface types](/docs/containers?topic=containers-cs-graphql-api#interface-types)

    * [KubernetesNode](/docs/containers?topic=containers-cs-graphql-api#kubernetesnode)

    * [Location](/docs/containers?topic=containers-cs-graphql-api#location)

    * [NetworkAttachable](/docs/containers?topic=containers-cs-graphql-api#networkattachable)

    * [NetworkAttachment](/docs/containers?topic=containers-cs-graphql-api#networkattachment)

    * [Node](/docs/containers?topic=containers-cs-graphql-api#node)

    * [VirtualNetworkInterface](/docs/containers?topic=containers-cs-graphql-api#virtualnetworkinterface)

* [Input types](/docs/containers?topic=containers-cs-graphql-api#input-types)

    * [AddVirtualNetworkInterfaceToBareMetalNodeInput](/docs/containers?topic=containers-cs-graphql-api#addvirtualnetworkinterfacetobaremetalnodeinput)

    * [AddVirtualNetworkInterfaceToVirtualNodeInput](/docs/containers?topic=containers-cs-graphql-api#addvirtualnetworkinterfacetovirtualnodeinput)

    * [CreateKubernetesWorkloadMigrationPlanInput](/docs/containers?topic=containers-cs-graphql-api#createkubernetesworkloadmigrationplaninput)

    * [CreateSatelliteConnectorInput](/docs/containers?topic=containers-cs-graphql-api#createsatelliteconnectorinput)

    * [CreateVPCKubernetesClusterFromTemplateInput](/docs/containers?topic=containers-cs-graphql-api#createvpckubernetesclusterfromtemplateinput)

    * [CreateVPCKubernetesClusterTemplateInput](/docs/containers?topic=containers-cs-graphql-api#createvpckubernetesclustertemplateinput)

    * [KeyValuePairInput](/docs/containers?topic=containers-cs-graphql-api#keyvaluepairinput)

    * [KubernetesNodePoolVPCMigrationOverride](/docs/containers?topic=containers-cs-graphql-api#kubernetesnodepoolvpcmigrationoverride)

    * [ReinitializeKubernetesNodeInput](/docs/containers?topic=containers-cs-graphql-api#reinitializekubernetesnodeinput)

    * [RemoveSatelliteConnectorInput](/docs/containers?topic=containers-cs-graphql-api#removesatelliteconnectorinput)

    * [RemoveVirtualNetworkInterfaceFromNodeInput](/docs/containers?topic=containers-cs-graphql-api#removevirtualnetworkinterfacefromnodeinput)

    * [SetKubernetesClusterTrustedProfileInput](/docs/containers?topic=containers-cs-graphql-api#setkubernetesclustertrustedprofileinput)

    * [SetResourceGroupDefaultTrustedProfileInput](/docs/containers?topic=containers-cs-graphql-api#setresourcegroupdefaulttrustedprofileinput)

    * [StartKubernetesWorkloadMigrationInput](/docs/containers?topic=containers-cs-graphql-api#startkubernetesworkloadmigrationinput)

    * [UpdateSatelliteLocationInput](/docs/containers?topic=containers-cs-graphql-api#updatesatellitelocationinput)

* [Enum types](/docs/containers?topic=containers-cs-graphql-api#enum-types)

    * [SatelliteConnectorState](/docs/containers?topic=containers-cs-graphql-api#satelliteconnectorstate)

* [Scalar types](/docs/containers?topic=containers-cs-graphql-api#scalar-types)

    * [CloudResourceName](/docs/containers?topic=containers-cs-graphql-api#cloudresourcename)

    * [DateTime](/docs/containers?topic=containers-cs-graphql-api#datetime)

    * [IPv4Address](/docs/containers?topic=containers-cs-graphql-api#ipv4address)

    * [MACAddress](/docs/containers?topic=containers-cs-graphql-api#macaddress)

* [Internal queries](/docs/containers?topic=containers-cs-graphql-api#internal-queries)

    * [`globalSearchSatelliteConnectorAccounts`](/docs/containers?topic=containers-cs-graphql-api#globalsearchsatelliteconnectoraccounts)


## Add-on version history
{: #sitemap_add-on_version_history}


[Available add-ons](/docs/containers?topic=containers-addons#addons)

[Supported cluster add-on versions](/docs/containers?topic=containers-supported-cluster-addon-versions#supported-cluster-addon-versions)

[Istio add-on version change log](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio)

* [Supported versions](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-supported-versions)

* [Version 1.32](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1.32)

    * [14 December 2026, Version 1.32 - 1.32.1](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1321)

* [Version 1.31](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1.31)

    * [11 December 2026, Version 1.31 - 1.31.5](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1315)

    * [13 November 2026, Version 1.31 - 1.31.4](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1314)

    * [05 November 2026, Version 1.31 - 1.31.3](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1313)

    * [12 October 2026, Version 1.31 - 1.31.1](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1311)

    * [23 September 2026, Version 1.31 - 1.31.0](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1310)

* [Version 1.30](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1.30)

    * [11 December 2026, Version 1.30 - 1.30.9](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1309)

    * [13 November 2026, Version 1.30 - 1.30.8](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1308)

    * [05 November 2026, Version 1.30 - 1.30.7](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1307)

    * [12 October 2026, Version 1.30 - 1.30.5](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1305)

    * [10 September 2026, Version 1.30 - 1.30.4](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1304)

    * [18 August 2026, Version 1.30 - 1.30.3](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1303)

    * [21 July 2026, Version 1.30 - 1.30.2](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1302)

* [Version 1.29](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1.29)

    * [13 November 2026, Version 1.29 - 1.29.10-distroless](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-12910-distroless)

    * [05 November 2026, Version 1.29 - 1.29.10](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-12910)

    * [12 October 2026, Version 1.29 - 1.29.8](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1298)

    * [10 September 2026, Version 1.29 - 1.29.7](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1297)

    * [18 August 2026, Version 1.29 - 1.29.6](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1296)

    * [15 July 2026, Version 1.29 - 1.29.5](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1295)

    * [17 June 2026, Version 1.29 - 1.29.4](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1294)

    * [12 May 2026, Version 1.29 - 1.29.2](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1292)

* [Version 1.28](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1.28)

    * [13 November 2026, Version 1.28 - 1.28.10-distroless](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-12810-distroless)

    * [15 July 2026, Version 1.28 - 1.28.10](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-12810)

    * [17 June 2026, Version 1.28 - 1.28.8](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1288)

    * [30 April 2026, Version 1.28 - 1.28.6](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1286)

* [Version 1.27](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1.27)

    * [28 April 2026, Version 1.27 - 1.27.9](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1279)

    * [27 March 2026, Version 1.27 - 1.27.8](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1278)

* [Version 1.26](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1.26)

    * [21 January 2026, Version 1.26 - 1.26.8](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1268)

    * [15 December 2025, Version 1.26 - 1.26.6](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1266)

    * [21 January 2025, Version 1.26 - 1.26.8](/docs/containers?topic=containers-cl-add-ons-istio#cl-add-ons-istio-1268)

* [Unsupported: Version 1.25](/docs/containers?topic=containers-cl-add-ons-istio#v125)

    * [05 November 2025, Version 1.25.5](/docs/containers?topic=containers-cl-add-ons-istio#1255)

* [Unsupported: Version 1.24](/docs/containers?topic=containers-cl-add-ons-istio#v124)

    * [26 September 2025, Version 1.24.6](/docs/containers?topic=containers-cl-add-ons-istio#1246)

* [Unsupported: Version 1.23](/docs/containers?topic=containers-cl-add-ons-istio#v123)

    * [29 April 2025, Version 1.23.6](/docs/containers?topic=containers-cl-add-ons-istio#1236)

    * [4 March 2025, Version 1.23.5](/docs/containers?topic=containers-cl-add-ons-istio#1235)

    * [20 September 2024, Version 1.23.1](/docs/containers?topic=containers-cl-add-ons-istio#1231)

* [Unsupported: Version 1.22](/docs/containers?topic=containers-cl-add-ons-istio#v122)

    * [20 August 2024, Version 1.22.3](/docs/containers?topic=containers-cl-add-ons-istio#1223)

    * [18 August 2024, Version 1.22.4](/docs/containers?topic=containers-cl-add-ons-istio#1224)

    * [21 June 2024, Version 1.22.1](/docs/containers?topic=containers-cl-add-ons-istio#1221)

    * [3 Dec 2024, Version 1.22.6](/docs/containers?topic=containers-cl-add-ons-istio#1226)

    * [9 Oct 2024, Version 1.22.5](/docs/containers?topic=containers-cl-add-ons-istio#1225)

* [Unsupported: Version 1.21](/docs/containers?topic=containers-cl-add-ons-istio#v121)

    * [20 August 2024, Version 1.21.5](/docs/containers?topic=containers-cl-add-ons-istio#1215)

    * [19 June 2024, Version 1.21.3](/docs/containers?topic=containers-cl-add-ons-istio#1213)

    * [8 May 2024, Version 1.21.2](/docs/containers?topic=containers-cl-add-ons-istio#1212)

    * [26 April 2024, Version 1.21.1](/docs/containers?topic=containers-cl-add-ons-istio#1211)

    * [9 Oct 2024, Version 1.21.6](/docs/containers?topic=containers-cl-add-ons-istio#1216)

* [Unsupported: Version 1.20](/docs/containers?topic=containers-cl-add-ons-istio#v120)

    * [20 August 2024, Version 1.20.8](/docs/containers?topic=containers-cl-add-ons-istio#1208)

    * [19 June 2024, Version 1.20.7](/docs/containers?topic=containers-cl-add-ons-istio#1207)

    * [8 May 2024, Version 1.20.6](/docs/containers?topic=containers-cl-add-ons-istio#1206)

    * [24 April 2024, Version 1.20.5](/docs/containers?topic=containers-cl-add-ons-istio#1205)

    * [03 April 2024, Version 1.20.4](/docs/containers?topic=containers-cl-add-ons-istio#1204)

    * [06 March 2024, Version 1.20.3](/docs/containers?topic=containers-cl-add-ons-istio#1203)

    * [07 February 2024, Version 1.20.2](/docs/containers?topic=containers-cl-add-ons-istio#1202)

    * [10 January 2024, Version 1.20.1](/docs/containers?topic=containers-cl-add-ons-istio#1201)

    * [24 April 2024, Version 1.19.9](/docs/containers?topic=containers-cl-add-ons-istio#1199)

    * [03 April 2024, Version 1.19.8](/docs/containers?topic=containers-cl-add-ons-istio#1198)

    * [06 March 2024, Version 1.19.7](/docs/containers?topic=containers-cl-add-ons-istio#1197)

    * [07 February 2024, Version 1.19.6](/docs/containers?topic=containers-cl-add-ons-istio#1196)

    * [10 January 2024, Version 1.19.5](/docs/containers?topic=containers-cl-add-ons-istio#1195)

    * [07 February 2024, Version 1.18.7](/docs/containers?topic=containers-cl-add-ons-istio#1187)

    * [10 January 2024, Version 1.18.6](/docs/containers?topic=containers-cl-add-ons-istio#1186)

[Cluster autoscaler add-on version change log](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler)

* [Supported versions](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-supported-versions)

* [Version 2.0.0](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-2.0.0)

    * [14 December 2026, Version 2.0.0 - v200-24-0_388364591](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-v200-24-0_388364591)

    * [09 November 2026, Version 2.0.0 - v200-23-0_383663343](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-v200-23-0_383663343)

    * [05 November 2026, Version 2.0.0 - v200-22-0_380357599](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-v200-22-0_380357599)

    * [26 October 2026, Version 2.0.0 - v200-21-0_380175534](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-v200-21-0_380175534)

    * [07 October 2026, Version 2.0.0 - v200-20-0_374701188](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-v200-20-0_374701188)

    * [30 September 2026, Version 2.0.0 - v200-19-1_372827987](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-v200-19-1_372827987)

    * [17 September 2026, Version 2.0.0 - v200-18-0_369390702](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-v200-18-0_369390702)

    * [02 September 2026, Version 2.0.0 - v200-17-0_366057995](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-v200-17-0_366057995)

    * [27 August 2026, Version 2.0.0 - v200-16-2_364653497](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-v200-16-2_364653497)

    * [20 August 2026, Version 2.0.0 - v200-16-1_362894571](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-v200-16-1_362894571)

    * [10 August 2026, Version 2.0.0 - v200-16-0_360121060](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-v200-16-0_360121060)

    * [23 July 2026, Version 2.0.0 - v200-14-0_356116403](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-v200-14-0_356116403)

    * [13 July 2026, Version 2.0.0 - v200-13-0_353354474](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-v200-13-0_353354474)

    * [07 July 2026, Version 2.0.0 - v200-12-0_351296784](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-v200-12-0_351296784)

    * [30 April 2026, Version 2.0.0 - v200-7-0_332133224](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-v200-7-0_332133224)

    * [24 March 2026, Version 2.0.0 - v200-6-0_326846817](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-v200-6-0_326846817)

    * [18 February 2026, Version 2.0.0 - v200-4_316755565](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-v200-4_316755565)

    * [02 December 2025, Version 2.0.0 - v200-2_302959219](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-v200-2_302959219)

* [Version 1.2.4](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-1.2.4)

    * [14 December 2026, Version 1.2.4 - v124-20-0_388383121](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-v124-20-0_388383121)

    * [09 November 2026, Version 1.2.4 - v124-19-0_383663199](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-v124-19-0_383663199)

    * [26 October 2026, Version 1.2.4 - v124-18-0_380208188](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-v124-18-0_380208188)

    * [07 July 2026, Version 1.2.4 - v124-13-0_351834855](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-v124-13-0_351834855)

    * [24 March 2026, Version 1.2.4 - v124-8-0_326847250](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-v124-8-0_326847250)

    * [16 February 2026, Version 1.2.4 - v124-7_312863411](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-v124-7_312863411)

    * [18 September 2025, Version 1.2.4 - 1.2.4_793](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-124_793)

    * [18 July 2025, Version 1.2.4 - 1.2.4_680](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-124_680)

    * [18 July 2025, Version patch update 1.2.4_680.](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#124_680_ca)

    * [22 April 2025, Version 1.2.4 - 1.2.4_629](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-124_629)

    * [22 April 2025, Version patch update 1.2.4_629.](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#124_629_ca)

* [Version 1.2.3](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-1.2.3)

    * [25 July 2025, Version 1.2.3 - 1.2.3_716](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-123_716)

    * [25 July 2025, Version patch update 1.2.3_716.](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#123_716_ca)

    * [10 March 2025, Version 1.2.3 - 1.2.3_540](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-123_540)

    * [10 March 2025, Version patch update 1.2.3_540](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#123_540_ca)

    * [31 October 2024, Version 1.2.3 - 1.2.3_512](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-123_512)

    * [31 October 2024, Version patch update 1.2.3_512](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#123_512_ca)

* [Version 1.2.2](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-1.2.2)

    * [15 July 2024, Version 1.2.2 - 1.2.2_466](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-122_466)

    * [15 July 2024, Version patch update 1.2.2_466](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#122_466_ca)

    * [20 June 2024, Version 1.2.2 - 1.2.2_452](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-122_452)

    * [20 June 2024, Version patch update 1.2.2_452](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#122452_ca)

* [Version 1.2.1](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-1.2.1)

    * [15 July 2024, Version 1.2.1 - 1.2.1_467](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-121_467)

    * [15 July 2024, Version patch update 1.2.1_467](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#121_467_ca)

    * [21 June 2024, Version 1.2.1 - 1.2.1_444](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-121_444)

    * [21 June 2024, Version patch update 1.2.1_444](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#121444_ca)

    * [05 May 2024, Version 1.2.1 - 1.2.1_425](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-121_425)

    * [05 May 2024, Version patch update 1.2.1_425](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#121425_ca)

    * [02 April 2024, Version 1.2.1 - 1.2.1_418](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-121_418)

    * [02 April 2024, Version patch update 1.2.1_418](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#121418_ca)

    * [28 February 2024, Version 1.2.1 - 1.2.1_395](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-121_395)

    * [28 February 2024, Version patch update 1.2.1_395](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#121395_ca)

* [Version 1.2.0](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-1.2.0)

    * [15 July 2024, Version 1.2.0 - 1.2.0_468](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-120_468)

    * [15 July 2024, Version patch update 1.2.0_468](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#120_468_ca)

    * [21 June 2024, Version 1.2.0 - 1.2.0_443](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-120_443)

    * [21 June 2024, Version patch update 1.2.0_443](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#120443_ca)

    * [05 May 2024, Version 1.2.0 - 1.2.0_426](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-120_426)

    * [05 May 2024, Version patch update 1.2.0_426](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#120426_ca)

    * [02 April 2024, Version 1.2.0 - 1.2.0_410](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-120_410)

    * [02 April 2024, Version patch update 1.2.0_410](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#120410_ca)

    * [21 February 2024, Version 1.2.0 - 1.2.0_365](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-120_365)

    * [21 February 2024, Version patch update 1.2.0_365](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#120365_ca)

    * [16 January 2024, Version 1.2.0 - 1.2.0_322](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-120_322)

    * [16 January 2024, Version patch update 1.2.0_322](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#120322_ca)

    * [16 February 2024, Version 1.1.0 - 1.1.0_362](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-110_362)

    * [16 February 2024, Version patch update 1.1.0_362](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#110362_ca)

    * [02 April 2024, Version 1.0.9 - 1.0.9_411](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-109_411)

    * [02 April 2024, Version patch update 1.0.9_411](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#109411_ca)

    * [21 February 2024, Version 1.0.9 - 1.0.9_377](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-109_377)

    * [21 February 2024, Version patch update 1.0.9_377](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#109377_ca)

    * [16 January 2024, Version 1.0.9 - 1.0.9_328](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-109_328)

    * [16 January 2024, Version patch update 1.0.9_328](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#109328_ca)

    * [01 February 2024, Version 1.0.8 - 1.0.8_346](/docs/containers?topic=containers-cl-add-ons-cluster-autoscaler#cl-add-ons-cluster-autoscaler-108_346)

[IBM Storage Operator add-on version change log](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator)

* [Supported versions](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-supported-versions)

* [Version 1.0](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-1.0)

    * [12 December 2026, Version 1.0 - v1.0.72_388064304](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-v1072_388064304)

    * [01 December 2026, Version 1.0 - v1.0.71_386093802](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-v1071_386093802)

    * [09 November 2026, Version 1.0 - v1.0.69_383028708](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-v1069_383028708)

    * [05 November 2026, Version 1.0 - v1.0.68_381690929](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-v1068_381690929)

    * [22 October 2026, Version 1.0 - v1.0.64_379022441](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-v1064_379022441)

    * [15 October 2026, Version 1.0 - v1.0.63_377107229](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-v1063_377107229)

    * [12 October 2026, Version 1.0 - v1.0.62_374966560](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-v1062_374966560)

    * [29 September 2026, Version 1.0 - v1.0.61_372201350](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-v1061_372201350)

    * [15 September 2026, Version 1.0 - v1.0.59_369240550](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-v1059_369240550)

    * [02 September 2026, Version 1.0 - v1.0.58_365773320](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-v1058_365773320)

    * [26 August 2026, Version 1.0 - v1.0.57_364066782](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-v1057_364066782)

    * [18 August 2026, Version 1.0 - v1.0.56_362323509](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-v1056_362323509)

    * [12 August 2026, Version 1.0 - v1.0.55_360965725](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-v1055_360965725)

    * [05 August 2026, Version 1.0 - v1.0.53_359554333](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-v1053_359554333)

    * [29 July 2026, Version 1.0 - v1.0.52_358395144](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-v1052_358395144)

    * [25 June 2026, Version 1.0 - v1.0.45_349678516](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-v1045_349678516)

    * [22 June 2026, Version 1.0 - v1.0.44_347952047](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-v1044_347952047)

    * [09 June 2026, Version 1.0 - v1.0.43_345196902](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-v1043_345196902)

    * [03 June 2026, Version 1.0 - v1.0.42_343448801](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-v1042_343448801)

    * [19 May 2026, Version 1.0 - v1.0.40_340278420](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-v1040_340278420)

    * [19 May 2026, Version 1.0 - v1.0.41_341664770](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-v1041_341664770)

    * [13 May 2026, Version 1.0 - v1.0.39_338302625](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-v1039_338302625)

    * [27 April 2026, Version 1.0 - v1.0.37_333899629](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-v1037_333899629)

    * [07 April 2026, Version 1.0 - v1.0.36_328998949](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-v1036_328998949)

    * [24 March 2026, Version 1.0 - v1.0.35_325672265](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-v1035_325672265)

    * [02 March 2026, Version 1.0 - v1.0.34_321366482](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-v1034_321366482)

    * [26 February 2026, Version 1.0 - v1.0.32_319681464](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-v1032_319681464)

    * [10 February 2026, Version 1.0 - v1.0.31_316468084](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-v1031_316468084)

    * [21 January 2026, Version 1.0 - v1.0.30_310464697](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-v1030_310464697)

    * [05 December 2025, Version 1.0 - v1.0.29_301949998](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-v1029_301949998)

    * [22 September 2025, Version 1.0 - 1.0.27_264](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-1027_264)

    * [18 August 2025, Version 1.0 - 1.0.26_258](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-1026_258)

    * [18 July 2025, Version 1.0 - 1.0.25_248](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-1025_248)

    * [16 June 2025, Version 1.0 - 1.0.23_230](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-1023_230)

    * [19 February 2025, Version 1.0 - 1.0.17_173](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#cl-add-ons-ibm-storage-operator-1017_173)

* [Version 1.0.0](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#ibm-storage-operator-1.0.0)

    * [11 December 2024, Version 1.0.16_169](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#ibm-storage-operator-1.0.16_169)

    * [3 October 2024, Version 1.0.15_163](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#ibm-storage-operator-1.0.15_163)

    * [26 August 2024, Version 1.0.13_151](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#ibm-storage-operator-1.0.13_151)

    * [15 July 2024, Version 1.0.12_147](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#ibm-storage-operator-1.0.12_147)

    * [03 July 2024, Version 1.0.10_141](/docs/containers?topic=containers-cl-add-ons-ibm-storage-operator#ibm-storage-operator-1.0.0-initial)

[VPC Block CSI Driver add-on version change log](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver)

* [Supported versions](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-supported-versions)

* [Version 5.2](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-5.2)

    * [23 October 2026, Version 5.2 - v5.2.65_379715753](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5265_379715753)

    * [12 October 2026, Version 5.2 - v5.2.64_375350429](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5264_375350429)

    * [30 September 2026, Version 5.2 - v5.2.63_372871485](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5263_372871485)

    * [28 September 2026, Version 5.2 - v5.2.62_371105267](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5262_371105267)

    * [23 September 2026, Version 5.2 - v5.2.62_371105267](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5262_371105267)

    * [16 September 2026, Version 5.2 - v5.2.61_369265005](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5261_369265005)

    * [01 September 2026, Version 5.2 - v5.2.60_365903834](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5260_365903834)

    * [19 August 2026, Version 5.2 - v5.2.59_362336000](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5259_362336000)

    * [06 August 2026, Version 5.2 - v5.2.58_359719682](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5258_359719682)

    * [29 July 2026, Version 5.2 - v5.2.57_356951284](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5257_356951284)

    * [25 June 2026, Version 5.2 - v5.2.55_349394850](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5255_349394850)

    * [10 June 2026, Version 5.2 - v5.2.54_345553805](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5254_345553805)

    * [28 May 2026, Version 5.2 - v5.2.52_342345117](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5252_342345117)

    * [20 May 2026, Version 5.2 - v5.2.51_340196278](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5251_340196278)

    * [13 May 2026, Version 5.2 - v5.2.50_338659383](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5250_338659383)

    * [30 April 2026, Version 5.2 - v5.2.49_335380306](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5249_335380306)

    * [14 April 2026, Version 5.2 - v5.2.48_330814432](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5248_330814432)

    * [25 March 2026, Version 5.2 - v5.2.47_326490882](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5247_326490882)

    * [02 March 2026, Version 5.2 - v5.2.46_321044202](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5246_321044202)

    * [26 February 2026, Version 5.2 - v5.2.45_319683178](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5245_319683178)

    * [10 February 2026, Version 5.2 - v5.2.44_316463149](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5244_316463149)

    * [02 February 2026, Version 5.2 - v5.2.43_313466999](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5243_313466999)

    * [21 January 2026, Version 5.2 - v5.2.42_310488886](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5242_310488886)

    * [12 November 2025, Version 5.2 - 5.2.41_296897820](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-5241_296897820)

    * [05 November 2025, Version 5.2 - 5.2.40_293222012](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-5240_293222012)

    * [14 July 2025, Version 5.2 - 5.2.38_828](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-5238_828)

    * [30 May 2025, Version 5.2 - 5.2.36_778](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-5236_778)

    * [09 May 2025, Version 5.2 - 5.2.33_735](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-5233_735)

    * [17 February 2025, Version 5.2 - 5.2.31_687](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-5231_687)

* [Version 5.1](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-5.1)

    * [23 October 2026, Version 5.1 - v5.1.65_379715791](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5165_379715791)

    * [12 October 2026, Version 5.1 - v5.1.64_375569201](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5164_375569201)

    * [30 September 2026, Version 5.1 - v5.1.63_372876804](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5163_372876804)

    * [28 September 2026, Version 5.1 - v5.1.62_371311380](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5162_371311380)

    * [23 September 2026, Version 5.1 - v5.1.62_371311380](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5162_371311380)

    * [16 September 2026, Version 5.1 - v5.1.61_369264966](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5161_369264966)

    * [01 September 2026, Version 5.1 - v5.1.60_365903944](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5160_365903944)

    * [19 August 2026, Version 5.1 - v5.1.59_362336122](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5159_362336122)

    * [06 August 2026, Version 5.1 - v5.1.58_359720275](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5158_359720275)

    * [29 July 2026, Version 5.1 - v5.1.57_356951142](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5157_356951142)

    * [25 June 2026, Version 5.1 - v5.1.55_349394898](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5155_349394898)

    * [10 June 2026, Version 5.1 - v5.1.54_345553861](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5154_345553861)

    * [28 May 2026, Version 5.1 - v5.1.52_342345162](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5152_342345162)

    * [20 May 2026, Version 5.1 - v5.1.51_340196313](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5151_340196313)

    * [13 May 2026, Version 5.1 - v5.1.50_338876479](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5150_338876479)

    * [30 April 2026, Version 5.1 - v5.1.49_335379980](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5149_335379980)

    * [14 April 2026, Version 5.1 - v5.1.48_330814388](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5148_330814388)

    * [25 March 2026, Version 5.1 - v5.1.47_326491091](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5147_326491091)

    * [02 March 2026, Version 5.1 - v5.1.46_321044176](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5146_321044176)

    * [26 February 2026, Version 5.1 - v5.1.44_319682969](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5144_319682969)

    * [10 February 2026, Version 5.1 - v5.1.43_316462421](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5143_316462421)

    * [02 February 2026, Version 5.1 - v5.1.42_313460253](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5142_313460253)

    * [21 January 2026, Version 5.1 - v5.1.41_310494703](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-v5141_310494703)

    * [12 November 2025, Version 5.1 - 5.1.40_296898008](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-5140_296898008)

    * [05 November 2025, Version 5.1 - 5.1.39_293222093](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-5139_293222093)

    * [14 July 2025, Version 5.1 - 5.1.37_827](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-5137_827)

    * [30 May 2025, Version 5.1 - 5.1.35_763](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-5135_763)

    * [09 May 2025, Version 5.1 - 5.1.34_740](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-5134_740)

    * [17 February 2025, Version 5.1 - 5.1.33_685](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#cl-add-ons-vpc-block-csi-driver-5133_685)

    * [11 December 2024, Version 5.1.31_656](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#5.1.31_656_is_block_relnote)

    * [20 November 2024, Version 5.1.29_642](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#5.1.29_642_is_block_relnote)

    * [3 October 2024, Version 5.1.26_601](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#5.1.26_601_is_block_relnote)

    * [15 July 2024, Version 5.1.25_574](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#5.1.25_574_is_block_relnote)

    * [21 June 2024, Version 5.1.24_567](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#5.1.24_567_is_block_relnote)

    * [10 May 2024, Version 5.1.23_543](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#5.1.23_543_is_block_relnote)

    * [08 March 2024, Version 5.1.22_522](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#5.1.22_522_is_block_relnote)

    * [08 February 2024, Version 5.1.21_506](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#5.1.21_506_is_block_relnote)

    * [10 January 2024, Version 5.1.19_486](/docs/containers?topic=containers-cl-add-ons-vpc-block-csi-driver#5.1.19_486_is_block_relnote)

[VPC File CSI Driver add-on version change log](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver)

* [Supported versions](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-supported-versions)

* [Version 2.0](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-2.0)

    * [12 December 2026, Version 2.0 - v2.0.65_388064980](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-v2065_388064980)

    * [01 December 2026, Version 2.0 - v2.0.64_386093580](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-v2064_386093580)

    * [09 November 2026, Version 2.0 - v2.0.62_383039676](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-v2062_383039676)

    * [05 November 2026, Version 2.0 - v2.0.60_381677618](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-v2060_381677618)

    * [22 October 2026, Version 2.0 - v2.0.57_379023073](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-v2057_379023073)

    * [15 October 2026, Version 2.0 - v2.0.56_377110066](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-v2056_377110066)

    * [12 October 2026, Version 2.0 - v2.0.55_374967197](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-v2055_374967197)

    * [29 September 2026, Version 2.0 - v2.0.54_372210496](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-v2054_372210496)

    * [15 September 2026, Version 2.0 - v2.0.52_369240368](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-v2052_369240368)

    * [02 September 2026, Version 2.0 - v2.0.51_365773339](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-v2051_365773339)

    * [26 August 2026, Version 2.0 - v2.0.50_364067134](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-v2050_364067134)

    * [18 August 2026, Version 2.0 - v2.0.49_362519752](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-v2049_362519752)

    * [12 August 2026, Version 2.0 - v2.0.47_360961675](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-v2047_360961675)

    * [05 August 2026, Version 2.0 - v2.0.45_359566968](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-v2045_359566968)

    * [29 July 2026, Version 2.0 - v2.0.44_358039267](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-v2044_358039267)

    * [25 June 2026, Version 2.0 - v2.0.37_349678441](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-v2037_349678441)

    * [22 June 2026, Version 2.0 - v2.0.36_347951752](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-v2036_347951752)

    * [09 June 2026, Version 2.0 - v2.0.34_345194711](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-v2034_345194711)

    * [03 June 2026, Version 2.0 - v2.0.33_343448437](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-v2033_343448437)

    * [29 May 2026, Version 2.0 - v2.0.32_341664893](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-v2032_341664893)

    * [13 May 2026, Version 2.0 - v2.0.30_338302575](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-v2030_338302575)

    * [27 April 2026, Version 2.0 - v2.0.28_333900419](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-v2028_333900419)

    * [07 April 2026, Version 2.0 - v2.0.27_329001706](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-v2027_329001706)

    * [24 March 2026, Version 2.0 - v2.0.26_325670948](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-v2026_325670948)

    * [02 March 2026, Version 2.0 - v2.0.25_321043855](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-v2025_321043855)

    * [26 February 2026, Version 2.0 - v2.0.24_319692587](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-v2024_319692587)

    * [10 February 2026, Version 2.0 - v2.0.23_316463584](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-v2023_316463584)

    * [21 January 2026, Version 2.0 - v2.0.22_310489003](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-v2022_310489003)

    * [05 December 2025, Version 2.0 - v2.0.21_301434433](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-v2021_301434433)

    * [12 November 2025, Version 2.0 - 2.0.20_296667134](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-2020_296667134)

    * [05 November 2025, Version 2.0 - 2.0.19_294159886](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-2019_294159886)

    * [22 September 2025, Version 2.0 - 2.0.16_443](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-2016_443)

    * [18 July 2025, Version 2.0 - 2.0.14_403](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-2014_403)

    * [18 July 2025, Version 2.0 - 2.0.15_431](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-2015_431)

    * [16 June 2025, Version 2.0 - 2.0.13_370](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-2013_370)

    * [19 February 2025, Version 2.0 - 2.0.10_334](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-2010_334)

* [Version 1.2](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-1.2)

    * [19 February 2025, Version 1.2 - 1.2.14_332](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#cl-add-ons-vpc-file-csi-driver-1214_332)

    * [11 December 2024, Version 1.2.13_326](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#1.2.13_326_is_file_relnote)

    * [3 October 2024, Version 1.2.12_312](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#1.2.12_312_is_file_relnote)

    * [15 July 2024, Version 1.2.10_254](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#1.2.10_254_is_file_relnote)

    * [21 June 2024, Version 1.2.9_245](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#1.2.9_245_is_file_relnote)

    * [10 May 2024, Version 1.2.8_174](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#1.2.8_174_is_file_relnote)

    * [08 March 2024, Version 1.2.7_154](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#1.2.7_154_is_file_relnote)

    * [08 February 2024, Version 1.2.6_130](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#1.2.6_130_is_file_relnote)

    * [10 January 2024, Version 1.2.5_107](/docs/containers?topic=containers-cl-add-ons-vpc-file-csi-driver#1.2.5_107_is_file_relnote)

[IBM Object CSI Driver add-on version change log](/docs/containers?topic=containers-cl-add-ons-ibm-object-csi-driver#cl-add-ons-ibm-object-csi-driver)

* [Supported versions](/docs/containers?topic=containers-cl-add-ons-ibm-object-csi-driver#cl-add-ons-ibm-object-csi-driver-supported-versions)

* [Version 1.0](/docs/containers?topic=containers-cl-add-ons-ibm-object-csi-driver#cl-add-ons-ibm-object-csi-driver-1.0)

    * [11 December 2026, Version 1.0 - v1.0.33_386626851](/docs/containers?topic=containers-cl-add-ons-ibm-object-csi-driver#cl-add-ons-ibm-object-csi-driver-v1033_386626851)

    * [09 November 2026, Version 1.0 - v1.0.32_384363918](/docs/containers?topic=containers-cl-add-ons-ibm-object-csi-driver#cl-add-ons-ibm-object-csi-driver-v1032_384363918)

    * [29 October 2026, Version 1.0 - v1.0.31_379588168](/docs/containers?topic=containers-cl-add-ons-ibm-object-csi-driver#cl-add-ons-ibm-object-csi-driver-v1031_379588168)

    * [15 October 2026, Version 1.0 - v1.0.30_379049185](/docs/containers?topic=containers-cl-add-ons-ibm-object-csi-driver#cl-add-ons-ibm-object-csi-driver-v1030_379049185)

    * [25 September 2026, Version 1.0 - v1.0.29_373392591](/docs/containers?topic=containers-cl-add-ons-ibm-object-csi-driver#cl-add-ons-ibm-object-csi-driver-v1029_373392591)

    * [01 September 2026, Version 1.0 - v1.0.28_365471792](/docs/containers?topic=containers-cl-add-ons-ibm-object-csi-driver#cl-add-ons-ibm-object-csi-driver-v1028_365471792)

    * [20 August 2026, Version 1.0 - v1.0.27_360474192](/docs/containers?topic=containers-cl-add-ons-ibm-object-csi-driver#cl-add-ons-ibm-object-csi-driver-v1027_360474192)

    * [10 August 2026, Version 1.0 - v1.0.26_360474192](/docs/containers?topic=containers-cl-add-ons-ibm-object-csi-driver#cl-add-ons-ibm-object-csi-driver-v1026_360474192)

    * [28 July 2026, Version 1.0 - v1.0.25_357184891](/docs/containers?topic=containers-cl-add-ons-ibm-object-csi-driver#cl-add-ons-ibm-object-csi-driver-v1025_357184891)

    * [16 July 2026, Version 1.0 - v1.0.24_354254613](/docs/containers?topic=containers-cl-add-ons-ibm-object-csi-driver#cl-add-ons-ibm-object-csi-driver-v1024_354254613)

    * [03 July 2026, Version 1.0 - v1.0.23_349336907](/docs/containers?topic=containers-cl-add-ons-ibm-object-csi-driver#cl-add-ons-ibm-object-csi-driver-v1023_349336907)

    * [22 June 2026, Version 1.0 - v1.0.22_348679631](/docs/containers?topic=containers-cl-add-ons-ibm-object-csi-driver#cl-add-ons-ibm-object-csi-driver-v1022_348679631)

    * [09 June 2026, Version 1.0 - v1.0.21_333133599](/docs/containers?topic=containers-cl-add-ons-ibm-object-csi-driver#cl-add-ons-ibm-object-csi-driver-v1021_333133599)

    * [25 May 2026, Version 1.0 - v1.0.20_333133599](/docs/containers?topic=containers-cl-add-ons-ibm-object-csi-driver#cl-add-ons-ibm-object-csi-driver-v1020_333133599)

    * [26 April 2026, Version 1.0 - v1.0.19_333133599](/docs/containers?topic=containers-cl-add-ons-ibm-object-csi-driver#cl-add-ons-ibm-object-csi-driver-v1019_333133599)

    * [02 April 2026, Version 1.0 - v1.0.18_320539369](/docs/containers?topic=containers-cl-add-ons-ibm-object-csi-driver#cl-add-ons-ibm-object-csi-driver-v1018_320539369)

    * [24 March 2026, Version 1.0 - v1.0.17_320539369](/docs/containers?topic=containers-cl-add-ons-ibm-object-csi-driver#cl-add-ons-ibm-object-csi-driver-v1017_320539369)

    * [14 November 2025, Version 1.0 - v1.0.13_297764008](/docs/containers?topic=containers-cl-add-ons-ibm-object-csi-driver#cl-add-ons-ibm-object-csi-driver-v1013_297764008)

[Object Storage plug in](/docs/containers?topic=containers-cl-object-storage-plug-in#cl-object-storage-plug-in)

* [Version 2.2](/docs/containers?topic=containers-cl-object-storage-plug-in#cl-object-storage-plug-in-2.2)

    * [01 December 2026, Version 2.2 - 2.2.62](/docs/containers?topic=containers-cl-object-storage-plug-in#cl-object-storage-plug-in-2262)

    * [02 November 2026, Version 2.2 - 2.2.61](/docs/containers?topic=containers-cl-object-storage-plug-in#cl-object-storage-plug-in-2261)

    * [28 October 2026, Version 2.2 - 2.2.60](/docs/containers?topic=containers-cl-object-storage-plug-in#cl-object-storage-plug-in-2260)

    * [27 August 2026, Version 2.2 - 2.2.59](/docs/containers?topic=containers-cl-object-storage-plug-in#cl-object-storage-plug-in-2259)

    * [15 August 2026, Version 2.2 - 2.2.58](/docs/containers?topic=containers-cl-object-storage-plug-in#cl-object-storage-plug-in-2258)

    * [28 July 2026, Version 2.2 - 2.2.57](/docs/containers?topic=containers-cl-object-storage-plug-in#cl-object-storage-plug-in-2257)

    * [03 July 2026, Version 2.2 - 2.2.56](/docs/containers?topic=containers-cl-object-storage-plug-in#cl-object-storage-plug-in-2256)

    * [22 June 2026, Version 2.2 - 2.2.55](/docs/containers?topic=containers-cl-object-storage-plug-in#cl-object-storage-plug-in-2255)

    * [05 June 2026, Version 2.2 - 2.2.54](/docs/containers?topic=containers-cl-object-storage-plug-in#cl-object-storage-plug-in-2254)

[Static Route add-on version change log](/docs/containers?topic=containers-cl-add-ons-static-route#cl-add-ons-static-route)

* [Supported versions](/docs/containers?topic=containers-cl-add-ons-static-route#cl-add-ons-static-route-supported-versions)

* [Version 1.0.0](/docs/containers?topic=containers-cl-add-ons-static-route#cl-add-ons-static-route-1.0.0)

    * [23 May 2026, Version 1.0.0 - v1.0.0-342645253](/docs/containers?topic=containers-cl-add-ons-static-route#cl-add-ons-static-route-v100-342645253)

    * [06 February 2025, Version 1.0.0 - v1.0.0-1661](/docs/containers?topic=containers-cl-add-ons-static-route#cl-add-ons-static-route-v100-1661)

    * [14 November 2024, Version 1.0.0 - 1.0.0_1581](/docs/containers?topic=containers-cl-add-ons-static-route#cl-add-ons-static-route-100_1581)

[Back up and restore Helm chart](/docs/containers?topic=containers-backup_restore_changelog#backup_restore_changelog)

* [Change log for 1.0.12, released 21 July 2025](/docs/containers?topic=containers-backup_restore_changelog#01012_br_chart)

* [Change log for 1.0.5, released 17 December 2020](/docs/containers?topic=containers-backup_restore_changelog#0105_br_chart)

[ALB OAuth Proxy add-on version change log](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy)

* [Supported versions](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-supported-versions)

* [Version 2.0.0](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-2.0.0)

    * [03 December 2026, Version 2.0.0 - 2.0.0_388160147](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_388160147)

    * [27 October 2026, Version 2.0.0 - 2.0.0_379572292](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_379572292)

    * [05 October 2026, Version 2.0.0 - 2.0.0_373110464](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_373110464)

    * [14 September 2026, Version 2.0.0 - 2.0.0_367915291](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_367915291)

    * [31 August 2026, Version 2.0.0 - 2.0.0_364405571](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_364405571)

    * [17 August 2026, Version 2.0.0 - 2.0.0_360789565](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_360789565)

    * [03 August 2026, Version 2.0.0 - 2.0.0_357166617](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_357166617)

    * [09 July 2026, Version 2.0.0 - 2.0.0_351688260](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_351688260)

    * [25 June 2026, Version 2.0.0 - 2.0.0_348521235](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_348521235)

    * [09 June 2026, Version 2.0.0 - 2.0.0_345210432](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_345210432)

    * [28 May 2026, Version 2.0.0 - 2.0.0_342054714](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_342054714)

    * [21 May 2026, Version 2.0.0 - 2.0.0_339700227](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_339700227)

    * [05 May 2026, Version 2.0.0 - 2.0.0_334964365](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_334964365)

    * [26 March 2026, Version 2.0.0 - 2.0.0_328060981](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_328060981)

    * [24 March 2026, Version 2.0.0 - 2.0.0_325480053](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_325480053)

    * [03 March 2026, Version 2.0.0 - 2.0.0_320412247](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_320412247)

    * [23 February 2026, Version 2.0.0 - 2.0.0_318867667](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_318867667)

    * [10 February 2026, Version 2.0.0 - 2.0.0_315379759](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_315379759)

    * [04 December 2025, Version 2.0.0 - 2.0.0_302041660](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_302041660)

    * [18 August 2025, Version 2.0.0 - 2.0.0_2943](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_2943)

    * [16 August 2025, Version 2.0.0 - 2.0.0_2897](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_2897)

    * [22 July 2025, Version 2.0.0 - 2.0.0_2817](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_2817)

    * [23 June 2025, Version 2.0.0 - 2.0.0_2765](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_2765)

    * [27 April 2025, Version 2.0.0 - 2.0.0_2629](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_2629)

    * [13 March 2025, Version 2.0.0 - 2.0.0_2557](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_2557)

    * [15 January 2025, Version 2.0.0 - 2.0.0_2473](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_2473)

    * [31 October 2024, Version 2.0.0 - 2.0.0_2400](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_2400)

    * [03 September 2024, Version 2.0.0 - 2.0.0_2340](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_2340)

    * [06 June 2024, Version 2.0.0 - 2.0.0_2301](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_2301)

    * [04 June 2024, Version 2.0.0 - 2.0.0_2266](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_2266)

    * [08 May 2024, Version 2.0.0 - 2.0.0_2250](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_2250)

    * [03 April 2024, Version 2.0.0 - 2.0.0_2156](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_2156)

    * [16 January 2024, Version 2.0.0 - 2.0.0_2063](/docs/containers?topic=containers-cl-add-ons-alb-oauth-proxy#cl-add-ons-alb-oauth-proxy-200_2063)

[Headlamp add-on version change log](/docs/containers?topic=containers-cl-add-ons-headlamp#cl-add-ons-headlamp)

* [Supported versions](/docs/containers?topic=containers-cl-add-ons-headlamp#cl-add-ons-headlamp-supported-versions)

* [Version 0.1.0](/docs/containers?topic=containers-cl-add-ons-headlamp#cl-add-ons-headlamp-0.1.0)

    * [09 December 2026, Version 0.1.0 - headlamp-0.1.0-386758544](/docs/containers?topic=containers-cl-add-ons-headlamp#cl-add-ons-headlamp-headlamp-010-386758544)

    * [03 November 2026, Version 0.1.0 - headlamp-0.1.0-380724406](/docs/containers?topic=containers-cl-add-ons-headlamp#cl-add-ons-headlamp-headlamp-010-380724406)

    * [03 November 2026, Version 0.1.0 - headlamp-0.1.0-381793236](/docs/containers?topic=containers-cl-add-ons-headlamp#cl-add-ons-headlamp-headlamp-010-381793236)

    * [16 October 2026, Version 0.1.0 - headlamp-0.1.0-377245860](/docs/containers?topic=containers-cl-add-ons-headlamp#cl-add-ons-headlamp-headlamp-010-377245860)

    * [29 September 2026, Version 0.1.0 - headlamp-0.1.0-371553758](/docs/containers?topic=containers-cl-add-ons-headlamp#cl-add-ons-headlamp-headlamp-010-371553758)

    * [22 September 2026, Version 0.1.0 - headlamp-0.1.0-370836550](/docs/containers?topic=containers-cl-add-ons-headlamp#cl-add-ons-headlamp-headlamp-010-370836550)

    * [24 August 2026, Version 0.1.0](/docs/containers?topic=containers-cl-add-ons-headlamp#cl-add-ons-headlamp-)

    * [30 July 2026, Version 0.1.0 - headlamp-0.1.0-358109573](/docs/containers?topic=containers-cl-add-ons-headlamp#cl-add-ons-headlamp-headlamp-010-358109573)

    * [23 July 2026, Version 0.1.0 - headlamp-0.1.0-356396053](/docs/containers?topic=containers-cl-add-ons-headlamp#cl-add-ons-headlamp-headlamp-010-356396053)

    * [14 July 2026, Version 0.1.0 - headlamp-0.1.0-353565104](/docs/containers?topic=containers-cl-add-ons-headlamp#cl-add-ons-headlamp-headlamp-010-353565104)

    * [25 June 2026, Version 0.1.0 - headlamp-0.1.0-348715568](/docs/containers?topic=containers-cl-add-ons-headlamp#cl-add-ons-headlamp-headlamp-010-348715568)

    * [20 May 2026, Version 0.1.0 - headlamp-0.1.0-341854816](/docs/containers?topic=containers-cl-add-ons-headlamp#cl-add-ons-headlamp-headlamp-010-341854816)

* [Version 0.0.1](/docs/containers?topic=containers-cl-add-ons-headlamp#cl-add-ons-headlamp-0.0.1)

    * [07 April 2026, Version 0.0.1](/docs/containers?topic=containers-cl-add-ons-headlamp#cl-add-ons-headlamp-001)


## Ingress version history
{: #sitemap_ingress_version_history}


[Ingress ALB](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb)

* [Version 3.8.0](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3.8.0)

    * [07 December 2026, Version 3.8.0 - 3.8.0_388410590_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-380_388410590_iks)

* [Version 3.7.20](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3.7.20)

    * [07 December 2026, Version 3.7.20 - 3.7.20_388407872_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3720_388407872_iks)

* [Version 3.7.19](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3.7.19)

    * [07 December 2026, Version 3.7.19 - 3.7.19_388407864_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3719_388407864_iks)

* [Version 3.7.16](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3.7.16)

    * [07 December 2026, Version 3.7.16 - 3.7.16_388386782_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3716_388386782_iks)

    * [09 November 2026, Version 3.7.16 - 3.7.16_384448678_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3716_384448678_iks)

    * [29 October 2026, Version 3.7.16 - 3.7.16_382127996_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3716_382127996_iks)

* [Version 3.7.15](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3.7.15)

    * [09 November 2026, Version 3.7.15 - 3.7.15_384160887_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3715_384160887_iks)

    * [29 October 2026, Version 3.7.15 - 3.7.15_382127968_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3715_382127968_iks)

* [Version 3.7.14](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3.7.14)

    * [09 November 2026, Version 3.7.14 - 3.7.14_384149271_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3714_384149271_iks)

    * [29 October 2026, Version 3.7.14 - 3.7.14_382121212_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3714_382121212_iks)

    * [20 October 2026, Version 3.7.14 - 3.7.14_379840236_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3714_379840236_iks)

* [Version 3.7.13](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3.7.13)

    * [29 October 2026, Version 3.7.13 - 3.7.13_382110373_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3713_382110373_iks)

    * [20 October 2026, Version 3.7.13 - 3.7.13_379020891_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3713_379020891_iks)

    * [08 October 2026, Version 3.7.13 - 3.7.13_375345780_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3713_375345780_iks)

    * [28 September 2026, Version 3.7.13 - 3.7.13_371458947_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3713_371458947_iks)

* [Version 3.7.12](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3.7.12)

    * [20 October 2026, Version 3.7.12 - 3.7.12_379572444_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3712_379572444_iks)

    * [08 October 2026, Version 3.7.12 - 3.7.12_375345834_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3712_375345834_iks)

    * [28 September 2026, Version 3.7.12 - 3.7.12_370993582_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3712_370993582_iks)

    * [15 September 2026, Version 3.7.12 - 3.7.12_369902319_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3712_369902319_iks)

    * [07 September 2026, Version 3.7.12 - 3.7.12_367967461_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3712_367967461_iks)

* [Version 3.7.11](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3.7.11)

    * [08 October 2026, Version 3.7.11 - 3.7.11_375898575_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3711_375898575_iks)

    * [28 September 2026, Version 3.7.11 - 3.7.11_372218432_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3711_372218432_iks)

    * [15 September 2026, Version 3.7.11 - 3.7.11_369902325_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3711_369902325_iks)

    * [02 September 2026, Version 3.7.11 - 3.7.11_367269952_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3711_367269952_iks)

    * [31 August 2026, Version 3.7.11 - 3.7.11_366175407_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3711_366175407_iks)

* [Version 3.7.10](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3.7.10)

    * [15 September 2026, Version 3.7.10 - 3.7.10_369998842_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3710_369998842_iks)

    * [07 September 2026, Version 3.7.10 - 3.7.10_367635175_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3710_367635175_iks)

    * [02 September 2026, Version 3.7.10 - 3.7.10_367269787_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3710_367269787_iks)

    * [31 August 2026, Version 3.7.10 - 3.7.10_366465868_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3710_366465868_iks)

    * [24 August 2026, Version 3.7.10 - 3.7.10_365003730_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3710_365003730_iks)

    * [17 August 2026, Version 3.7.10 - 3.7.10_362601619_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3710_362601619_iks)

* [Version 3.7.8](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3.7.8)

    * [02 September 2026, Version 3.7.8 - 3.7.8_367267896_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-378_367267896_iks)

    * [31 August 2026, Version 3.7.8 - 3.7.8_366167192_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-378_366167192_iks)

    * [24 August 2026, Version 3.7.8 - 3.7.8_364997849_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-378_364997849_iks)

    * [17 August 2026, Version 3.7.8 - 3.7.8_360780167_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-378_360780167_iks)

    * [11 August 2026, Version 3.7.8 - 3.7.8_358418506_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-378_358418506_iks)

* [Version 3.7.7](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3.7.7)

    * [24 August 2026, Version 3.7.7 - 3.7.7_364982600_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-377_364982600_iks)

    * [11 August 2026, Version 3.7.7 - 3.7.7_360793979_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-377_360793979_iks)

    * [27 July 2026, Version 3.7.7 - 3.7.7_358058274_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-377_358058274_iks)

* [Version 3.7.6](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3.7.6)

    * [11 August 2026, Version 3.7.6 - 3.7.6_360793471_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-376_360793471_iks)

    * [27 July 2026, Version 3.7.6 - 3.7.6_356947877_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-376_356947877_iks)

    * [20 July 2026, Version 3.7.6 - 3.7.6_356092760_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-376_356092760_iks)

* [Version 3.7.5](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3.7.5)

    * [27 July 2026, Version 3.7.5 - 3.7.5_356968537_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-375_356968537_iks)

    * [20 July 2026, Version 3.7.5 - 3.7.5_356079678_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-375_356079678_iks)

    * [06 July 2026, Version 3.7.5 - 3.7.5_353228763_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-375_353228763_iks)

    * [01 July 2026, Version 3.7.5 - 3.7.5_351789633_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-375_351789633_iks)

* [Version 3.7.4](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3.7.4)

    * [20 July 2026, Version 3.7.4 - 3.7.4_356092722_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-374_356092722_iks)

    * [06 July 2026, Version 3.7.4 - 3.7.4_353221089_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-374_353221089_iks)

    * [01 July 2026, Version 3.7.4 - 3.7.4_351769381_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-374_351769381_iks)

    * [23 June 2026, Version 3.7.4 - 3.7.4_348800920_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-374_348800920_iks)

* [Version 3.7.3](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3.7.3)

    * [06 July 2026, Version 3.7.3 - 3.7.3_353225103_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-373_353225103_iks)

    * [01 July 2026, Version 3.7.3 - 3.7.3_351769298_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-373_351769298_iks)

    * [23 June 2026, Version 3.7.3 - 3.7.3_349786538_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-373_349786538_iks)

* [Version 3.7.1](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3.7.1)

    * [23 June 2026, Version 3.7.1 - 3.7.1_349762936_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-371_349762936_iks)

    * [15 June 2026, Version 3.7.1 - 3.7.1_347083875_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-371_347083875_iks)

    * [08 June 2026, Version 3.7.1 - 3.7.1_345548836_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-371_345548836_iks)

    * [01 June 2026, Version 3.7.1 - 3.7.1_342378879_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-371_342378879_iks)

* [Version 3.7.0](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-3.7.0)

    * [15 June 2026, Version 3.7.0 - 3.7.0_346531572_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-370_346531572_iks)

    * [08 June 2026, Version 3.7.0 - 3.7.0_345548812_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-370_345548812_iks)

    * [01 June 2026, Version 3.7.0 - 3.7.0_342381291_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-370_342381291_iks)

* [Version 1.15.16](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1.15.16)

    * [25 November 2026, Version 1.15.16 - 1.15.16_386696069_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-11516_386696069_iks)

* [Version 1.15.12](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1.15.12)

    * [09 November 2026, Version 1.15.12 - 1.15.12_383456558_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-11512_383456558_iks)

    * [05 November 2026, Version 1.15.12 - 1.15.12_382791975_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-11512_382791975_iks)

* [Version 1.15.10](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1.15.10)

    * [25 November 2026, Version 1.15.10 - 1.15.10_386168818_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-11510_386168818_iks)

    * [09 November 2026, Version 1.15.10 - 1.15.10_384448368_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-11510_384448368_iks)

    * [05 November 2026, Version 1.15.10 - 1.15.10_382472523_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-11510_382472523_iks)

    * [29 October 2026, Version 1.15.10 - 1.15.10_381939429_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-11510_381939429_iks)

    * [20 October 2026, Version 1.15.10 - 1.15.10_379572403_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-11510_379572403_iks)

    * [08 October 2026, Version 1.15.10 - 1.15.10_373802345_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-11510_373802345_iks)

    * [28 September 2026, Version 1.15.10 - 1.15.10_372196798_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-11510_372196798_iks)

    * [15 September 2026, Version 1.15.10 - 1.15.10_369973979_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-11510_369973979_iks)

    * [07 September 2026, Version 1.15.10 - 1.15.10_368272072_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-11510_368272072_iks)

    * [02 September 2026, Version 1.15.10 - 1.15.10_367083084_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-11510_367083084_iks)

    * [31 August 2026, Version 1.15.10 - 1.15.10_366115312_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-11510_366115312_iks)

    * [24 August 2026, Version 1.15.10 - 1.15.10_365003791_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-11510_365003791_iks)

    * [17 August 2026, Version 1.15.10 - 1.15.10_362585453_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-11510_362585453_iks)

* [Version 1.15.8](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1.15.8)

    * [31 August 2026, Version 1.15.8 - 1.15.8_366106637_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1158_366106637_iks)

    * [24 August 2026, Version 1.15.8 - 1.15.8_364997769_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1158_364997769_iks)

    * [17 August 2026, Version 1.15.8 - 1.15.8_362262238_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1158_362262238_iks)

    * [11 August 2026, Version 1.15.8 - 1.15.8_359618591_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1158_359618591_iks)

    * [20 July 2026, Version 1.15.8 - 1.15.8_356092614_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1158_356092614_iks)

    * [06 July 2026, Version 1.15.8 - 1.15.8_352185571_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1158_352185571_iks)

    * [01 July 2026, Version 1.15.8 - 1.15.8_351852518_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1158_351852518_iks)

* [Version 1.15.7](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1.15.7)

    * [24 August 2026, Version 1.15.7 - 1.15.7_364982634_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1157_364982634_iks)

    * [17 August 2026, Version 1.15.7 - 1.15.7_362266907_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1157_362266907_iks)

    * [11 August 2026, Version 1.15.7 - 1.15.7_359611426_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1157_359611426_iks)

    * [27 July 2026, Version 1.15.7 - 1.15.7_358001162_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1157_358001162_iks)

    * [20 July 2026, Version 1.15.7 - 1.15.7_356075333_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1157_356075333_iks)

    * [13 July 2026, Version 1.15.7 - 1.15.7_354913170_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1157_354913170_iks)

    * [06 July 2026, Version 1.15.7 - 1.15.7_352179683_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1157_352179683_iks)

    * [01 July 2026, Version 1.15.7 - 1.15.7_351812949_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1157_351812949_iks)

    * [23 June 2026, Version 1.15.7 - 1.15.7_349797741_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1157_349797741_iks)

* [Version 1.15.6](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1.15.6)

    * [15 June 2026, Version 1.15.6 - 1.15.6_347720691_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1156_347720691_iks)

    * [08 June 2026, Version 1.15.6 - 1.15.6_345933912_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1156_345933912_iks)

* [Version 1.15.1](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1.15.1)

    * [26 May 2026, Version 1.15.1 - 1.15.1_342408340_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1151_342408340_iks)

    * [01 May 2026, Version 1.15.1 - 1.15.1_337399295_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1151_337399295_iks)

    * [24 April 2026, Version 1.15.1 - 1.15.1_336158160_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1151_336158160_iks)

    * [25 March 2026, Version 1.15.1 - 1.15.1_328030458_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1151_328030458_iks)

* [Version 1.14.5](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1.14.5)

    * [01 July 2026, Version 1.14.5 - 1.14.5_351813502_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1145_351813502_iks)

    * [15 June 2026, Version 1.14.5 - 1.14.5_347711954_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1145_347711954_iks)

    * [08 June 2026, Version 1.14.5 - 1.14.5_346240330_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1145_346240330_iks)

    * [01 June 2026, Version 1.14.5 - 1.14.5_344257277_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1145_344257277_iks)

    * [26 May 2026, Version 1.14.5 - 1.14.5_342376339_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1145_342376339_iks)

    * [01 May 2026, Version 1.14.5 - 1.14.5_337399223_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1145_337399223_iks)

    * [22 April 2026, Version 1.14.5 - 1.14.5_334184664_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1145_334184664_iks)

    * [25 March 2026, Version 1.14.5 - 1.14.5_328030028_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1145_328030028_iks)

* [Version 1.14.4](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1.14.4)

    * [19 March 2026, Version 1.14.4 - 1.14.4_326635134_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1144_326635134_iks)

* [Version 1.13.9](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1.13.9)

    * [01 May 2026, Version 1.13.9 - 1.13.9_337399142_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1139_337399142_iks)

    * [22 April 2026, Version 1.13.9 - 1.13.9_334184586_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1139_334184586_iks)

    * [25 March 2026, Version 1.13.9 - 1.13.9_328029561_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1139_328029561_iks)

* [Version 1.13.8](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1.13.8)

    * [19 March 2026, Version 1.13.8 - 1.13.8_326635104_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1138_326635104_iks)

* [Version 1.13.7](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1.13.7)

    * [14 March 2026, Version 1.13.7 - 1.13.7_325797624_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1137_325797624_iks)

    * [12 March 2026, Version 1.13.7 - 1.13.7_324864768_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1137_324864768_iks)

    * [02 March 2026, Version 1.13.7 - 1.13.7_322286017_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1137_322286017_iks)

    * [16 February 2026, Version 1.13.7 - 1.13.7_318877466_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1137_318877466_iks)

    * [09 February 2026, Version 1.13.7 - 1.13.7_316768386_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1137_316768386_iks)

* [Version 1.13.2](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1.13.2)

    * [30 January 2026, Version 1.13.2 - 1.13.2_315158234_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1132_315158234_iks)

    * [07 January 2026, Version 1.13.2 - 1.13.2_310260758_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1132_310260758_iks)

    * [06 January 2026, Version 1.13.2 - 1.13.2_306610659_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1132_306610659_iks)

    * [04 December 2025, Version 1.13.2 - 1.13.2_303823545_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1132_303823545_iks)

    * [02 December 2025, Version 1.13.2 - 1.13.2_301309576_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1132_301309576_iks)

    * [17 November 2025, Version 1.13.2 - 1.13.2_297386853_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1132_297386853_iks)

    * [28 October 2025, Version 1.13.2 - 1.13.2_291202775_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1132_291202775_iks)

    * [14 October 2025, Version 1.13.2 - 1.13.2_288662581_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1132_288662581_iks)

    * [16 September 2025, Version 1.13.2 - 1.13.2_7820_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1132_7820_iks)

* [Version 1.12.1](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1.12.1)

    * [25 March 2026, Version 1.12.1 - 1.12.1_328057251_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1121_328057251_iks)

    * [19 March 2026, Version 1.12.1 - 1.12.1_326635030_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1121_326635030_iks)

    * [14 March 2026, Version 1.12.1 - 1.12.1_325797607_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1121_325797607_iks)

    * [12 March 2026, Version 1.12.1 - 1.12.1_324864805_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1121_324864805_iks)

    * [10 March 2026, Version 1.12.1 - 1.12.1_323806177_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1121_323806177_iks)

    * [02 March 2026, Version 1.12.1 - 1.12.1_322295655_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1121_322295655_iks)

    * [16 February 2026, Version 1.12.1 - 1.12.1_318860151_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1121_318860151_iks)

    * [30 January 2026, Version 1.12.1 - 1.12.1_315163011_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1121_315163011_iks)

    * [07 January 2026, Version 1.12.1 - 1.12.1_310259634_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1121_310259634_iks)

    * [06 January 2026, Version 1.12.1 - 1.12.1_307024864_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1121_307024864_iks)

    * [02 December 2025, Version 1.12.1 - 1.12.1_301902064_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1121_301902064_iks)

    * [17 November 2025, Version 1.12.1 - 1.12.1_297379442_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1121_297379442_iks)

    * [28 October 2025, Version 1.12.1 - 1.12.1_291242242_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1121_291242242_iks)

    * [14 October 2025, Version 1.12.1 - 1.12.1_288662251_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1121_288662251_iks)

    * [21 August 2025, Version 1.12.1 - 1.12.1_7792_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1121_7792_iks)

    * [16 July 2025, Version 1.12.1 - 1.12.1_7742_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1121_7742_iks)

    * [15 July 2025, Version 1.12.1 - 1.12.1_7702_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1121_7702_iks)

    * [17 June 2025, Version 1.12.1 - 1.12.1_7643_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1121_7643_iks)

    * [21 May 2025, Version 1.12.1 - 1.12.1_7581_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1121_7581_iks)

    * [08 May 2025, Version 1.12.1 - 1.12.1_7545_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1121_7545_iks)

    * [22 April 2025, Version 1.12.1 - 1.12.1_7518_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1121_7518_iks)

    * [02 April 2025, Version 1.12.1 - 1.12.1_7490_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1121_7490_iks)

* [Version 1.11.2](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1.11.2)

    * [30 January 2026, Version 1.11.2 - 1.11.2_315162975_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1112_315162975_iks)

    * [07 January 2026, Version 1.11.2 - 1.11.2_310259615_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1112_310259615_iks)

    * [06 January 2026, Version 1.11.2 - 1.11.2_306610636_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1112_306610636_iks)

    * [02 December 2025, Version 1.11.2 - 1.11.2_301599557_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1112_301599557_iks)

    * [17 November 2025, Version 1.11.2 - 1.11.2_297368181_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1112_297368181_iks)

    * [28 October 2025, Version 1.11.2 - 1.11.2_291246358_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1112_291246358_iks)

    * [14 October 2025, Version 1.11.2 - 1.11.2_288648329_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1112_288648329_iks)

    * [18 August 2025, Version 1.11.2 - 1.11.2_7782_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1112_7782_iks)

    * [21 July 2025, Version 1.11.2 - 1.11.2_7740_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1112_7740_iks)

    * [16 July 2025, Version 1.11.2 - 1.11.2_7732_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1112_7732_iks)

    * [15 July 2025, Version 1.11.2 - 1.11.2_7701_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1112_7701_iks)

    * [17 June 2025, Version 1.11.2 - 1.11.2_7646_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1112_7646_iks)

    * [21 May 2025, Version 1.11.2 - 1.11.2_7579_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1112_7579_iks)

    * [08 May 2025, Version 1.11.2 - 1.11.2_7546_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1112_7546_iks)

    * [22 April 2025, Version 1.11.2 - 1.11.2_7500_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1112_7500_iks)

    * [25 March 2025, Version 1.11.2 - 1.11.2_7469_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1112_7469_iks)

    * [17 March 2025, Version 1.11.2 - 1.11.2_7452_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1112_7452_iks)

    * [07 March 2025, Version 1.11.2 - 1.11.2_7418_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1112_7418_iks)

    * [26 February 2025, Version 1.11.2 - 1.11.2_7356_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1112_7356_iks)

    * [08 January 2025, Version 1.11.2 - 1.11.2_7300_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1112_7300_iks)

    * [03 December 2024, Version 1.11.2 - 1.11.2_7213_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1112_7213_iks)

    * [30 October 2024, Version 1.11.2 - 1.11.2_7190_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1112_7190_iks)

    * [14 October 2024, Version 1.11.2 - 1.11.2_7174_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1112_7174_iks)

    * [23 September 2024, Version 1.11.2 - 1.11.2_7140_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1112_7140_iks)

    * [12 September 2024, Version 1.11.2 - 1.11.2_7133_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1112_7133_iks)

    * [04 September 2024, Version 1.11.2 - 1.11.2_7069_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1112_7069_iks)

* [Version 1.9.6](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1.9.6)

    * [18 August 2025, Version 1.9.6 - 1.9.6_7781_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-196_7781_iks)

    * [16 July 2025, Version 1.9.6 - 1.9.6_7741_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-196_7741_iks)

    * [15 July 2025, Version 1.9.6 - 1.9.6_7700_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-196_7700_iks)

    * [17 June 2025, Version 1.9.6 - 1.9.6_7645_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-196_7645_iks)

    * [21 May 2025, Version 1.9.6 - 1.9.6_7580_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-196_7580_iks)

    * [08 May 2025, Version 1.9.6 - 1.9.6_7544_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-196_7544_iks)

    * [22 April 2025, Version 1.9.6 - 1.9.6_7513_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-196_7513_iks)

    * [25 March 2025, Version 1.9.6 - 1.9.6_7468_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-196_7468_iks)

    * [17 March 2025, Version 1.9.6 - 1.9.6_7453_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-196_7453_iks)

    * [11 March 2025, Version 1.9.6 - 1.9.6_7425_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-196_7425_iks)

    * [26 February 2025, Version 1.9.6 - 1.9.6_7357_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-196_7357_iks)

    * [13 January 2025, Version 1.9.6 - 1.9.6_7309_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-196_7309_iks)

    * [08 January 2025, Version 1.9.6 - 1.9.6_7296_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-196_7296_iks)

    * [30 October 2024, Version 1.9.6 - 1.9.6_7189_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-196_7189_iks)

    * [12 September 2024, Version 1.9.6 - 1.9.6_7132_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-196_7132_iks)

    * [27 August 2024, Version 1.9.6 - 1.9.6_7029_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-196_7029_iks)

    * [11 July 2024, Version 1.9.6 - 1.9.6_6846_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-196_6846_iks)

    * [20 June 2024, Version 1.9.6 - 1.9.6_6779_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-196_6779_iks)

    * [30 May 2024, Version 1.9.6 - 1.9.6_6650_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-196_6650_iks)

    * [18 May 2024, Version 1.9.6 - 1.9.6_6634_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-196_6634_iks)

    * [03 May 2024, Version 1.9.6 - 1.9.6_6587_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-196_6587_iks)

    * [17 April 2024, Version 1.9.6 - 1.9.6_6547_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-196_6547_iks)

    * [08 April 2024, Version 1.9.6 - 1.9.6_6505_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-196_6505_iks)

    * [18 March 2024, Version 1.9.6 - 1.9.6_6450_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-196_6450_iks)

* [Version 1.9.4](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1.9.4)

    * [27 August 2024, Version 1.9.4 - 1.9.4_7028_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-194_7028_iks)

    * [11 July 2024, Version 1.9.4 - 1.9.4_6848_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-194_6848_iks)

    * [20 June 2024, Version 1.9.4 - 1.9.4_6775_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-194_6775_iks)

    * [30 May 2024, Version 1.9.4 - 1.9.4_6675_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-194_6675_iks)

    * [18 May 2024, Version 1.9.4 - 1.9.4_6633_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-194_6633_iks)

    * [03 May 2024, Version 1.9.4 - 1.9.4_6586_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-194_6586_iks)

    * [17 April 2024, Version 1.9.4 - 1.9.4_6553_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-194_6553_iks)

    * [08 April 2024, Version 1.9.4 - 1.9.4_6489_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-194_6489_iks)

    * [18 March 2024, Version 1.9.4 - 1.9.4_6447_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-194_6447_iks)

    * [26 February 2024, Version 1.9.4 - 1.9.4_6376_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-194_6376_iks)

    * [22 February 2024, Version 1.9.4 - 1.9.4_6359_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-194_6359_iks)

* [Version 1.8.5](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1.8.5)

    * [22 April 2025, Version 1.8.5 - 1.8.5_7509_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-185_7509_iks)

    * [25 March 2025, Version 1.8.5 - 1.8.5_7467_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-185_7467_iks)

    * [17 March 2025, Version 1.8.5 - 1.8.5_7454_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-185_7454_iks)

    * [11 March 2025, Version 1.8.5 - 1.8.5_7417_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-185_7417_iks)

    * [26 February 2025, Version 1.8.5 - 1.8.5_7355_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-185_7355_iks)

    * [13 January 2025, Version 1.8.5 - 1.8.5_7310_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-185_7310_iks)

    * [08 January 2025, Version 1.8.5 - 1.8.5_7295_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-185_7295_iks)

    * [30 October 2024, Version 1.8.5 - 1.8.5_7191_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-185_7191_iks)

    * [12 September 2024, Version 1.8.5 - 1.8.5_7131_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-185_7131_iks)

    * [27 August 2024, Version 1.8.5 - 1.8.5_7030_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-185_7030_iks)

    * [11 July 2024, Version 1.8.5 - 1.8.5_6847_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-185_6847_iks)

    * [20 June 2024, Version 1.8.5 - 1.8.5_6773_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-185_6773_iks)

    * [30 May 2024, Version 1.8.5 - 1.8.5_6676_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-185_6676_iks)

    * [18 May 2024, Version 1.8.5 - 1.8.5_6632_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-185_6632_iks)

    * [03 May 2024, Version 1.8.5 - 1.8.5_6585_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-185_6585_iks)

    * [17 April 2024, Version 1.8.5 - 1.8.5_6560_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-185_6560_iks)

    * [08 April 2024, Version 1.8.5 - 1.8.5_6488_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-185_6488_iks)

    * [18 March 2024, Version 1.8.5 - 1.8.5_6449_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-185_6449_iks)

* [Version 1.8.4](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1.8.4)

    * [26 February 2024, Version 1.8.4 - 1.8.4_6375_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-184_6375_iks)

    * [22 February 2024, Version 1.8.4 - 1.8.4_6363_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-184_6363_iks)

* [Version 1.6.4](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-1.6.4)

    * [18 May 2024, Version 1.6.4 - 1.6.4_6631_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-164_6631_iks)

    * [03 May 2024, Version 1.6.4 - 1.6.4_6582_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-164_6582_iks)

    * [17 April 2024, Version 1.6.4 - 1.6.4_6555_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-164_6555_iks)

    * [08 April 2024, Version 1.6.4 - 1.6.4_6487_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-164_6487_iks)

    * [18 March 2024, Version 1.6.4 - 1.6.4_6448_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-164_6448_iks)

    * [26 February 2024, Version 1.6.4 - 1.6.4_6374_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-164_6374_iks)

    * [22 February 2024, Version 1.6.4 - 1.6.4_6344_iks](/docs/containers?topic=containers-cl-ingress-alb#cl-ingress-alb-164_6344_iks)

[Ingress ConfigMap change log](/docs/containers?topic=containers-ibm-k8s-controller-config-change-log#ibm-k8s-controller-config-change-log)

* [07 April 2025](/docs/containers?topic=containers-ibm-k8s-controller-config-change-log#ingress-cm-07-apr-2025)

* [29 April 2024](/docs/containers?topic=containers-ibm-k8s-controller-config-change-log#ingress-cm-29-apr-2024)

* [3 October 2022](/docs/containers?topic=containers-ibm-k8s-controller-config-change-log#ingress-cm-3-oct-2022)

* [17 August 2022](/docs/containers?topic=containers-ibm-k8s-controller-config-change-log#ingress-cm-17-aug-2022)


## Service settings
{: #sitemap_service_settings}


[Understanding {{site.data.keyword.cloud_notm}} locations and regions](/docs/containers?topic=containers-regions-and-zones#regions-and-zones)

* [VPC multizone regions](/docs/containers?topic=containers-regions-and-zones#zones-vpc)

* [Classic regions](/docs/containers?topic=containers-regions-and-zones#locations-classic)

    * [Classic regions with multiple data centers](/docs/containers?topic=containers-regions-and-zones#zones-mz)

    * [Classic regions with one data center](/docs/containers?topic=containers-regions-and-zones#zones-sz)

* [Where are the resources?](/docs/containers?topic=containers-regions-and-zones#regions_resources)

    * [Resources in single zone clusters](/docs/containers?topic=containers-regions-and-zones#regions_single_zone)

    * [Resources in multizone clusters](/docs/containers?topic=containers-regions-and-zones#regions_multizone)

[Integrations](/docs/containers?topic=containers-supported_integrations#supported_integrations)

* [Popular integrations](/docs/containers?topic=containers-supported_integrations#popular_services)

* [DevOps services](/docs/containers?topic=containers-supported_integrations#devops_services)

* [Hybrid cloud services](/docs/containers?topic=containers-supported_integrations#hybrid_cloud_services)

* [Logging and monitoring services](/docs/containers?topic=containers-supported_integrations#health_services)

* [Security services](/docs/containers?topic=containers-supported_integrations#security_services)

* [Storage services](/docs/containers?topic=containers-supported_integrations#storage_services)

* [Database services](/docs/containers?topic=containers-supported_integrations#database_services)

[Default settings](/docs/containers?topic=containers-service-settings#service-settings)

* [`kube-apiserver`](/docs/containers?topic=containers-service-settings#kube-apiserver)

* [`kube-controller-manager`](/docs/containers?topic=containers-service-settings#kube-controller-manager)

* [`kubelet`](/docs/containers?topic=containers-service-settings#kubelet)

    * [Pod eviction](/docs/containers?topic=containers-service-settings#pod-eviction)

* [`kube-scheduler`](/docs/containers?topic=containers-service-settings#kube-scheduler)

* [`kube-proxy`](/docs/containers?topic=containers-service-settings#kube-proxy)

* [Feature gates](/docs/containers?topic=containers-service-settings#feature-gates)

[Dependencies](/docs/containers?topic=containers-service-dependencies#service-dependencies)

* [Data and Control plane deployment for an MZR](/docs/containers?topic=containers-service-dependencies#data-and-control-plane-deployment-for-an-mzr)

* [Data and Control plane deployment for an NGDC MZR](/docs/containers?topic=containers-service-dependencies#data-and-control-plane-deployment-for-an-ngdc-mzr)

* [Understanding service dependency data](/docs/containers?topic=containers-service-dependencies#understand-dependency-data)

    * [What is the expected impact to the functions described?](/docs/containers?topic=containers-service-dependencies#expected-impact)

    * [What services does my service depend on?](/docs/containers?topic=containers-service-dependencies#dependent-services)

    * [What function does the dependency impact?](/docs/containers?topic=containers-service-dependencies#function-impact)

    * [What does customer provided mean for dependencies?](/docs/containers?topic=containers-service-dependencies#customer-provided-dep)

    * [Where do dependency services need to be deployed regarding my service?](/docs/containers?topic=containers-service-dependencies#deploy-dependencies)

    * [Where are the separate control plane and data plane located, if applicable?](/docs/containers?topic=containers-service-dependencies#separate-plans)

* [Additional resources](/docs/containers?topic=containers-service-dependencies#additional-resources)

[Limitations](/docs/containers?topic=containers-limitations#limitations)

* [Service and quota limitations](/docs/containers?topic=containers-limitations#tech_limits)

* [Classic cluster limitations](/docs/containers?topic=containers-limitations#classic_limits)

    * [Compute](/docs/containers?topic=containers-limitations#classic_compute_limit)

    * [Networking](/docs/containers?topic=containers-limitations#classic_networking_limit)

    * [Storage](/docs/containers?topic=containers-limitations#classic_storage_limit)

* [Classic user access](/docs/containers?topic=containers-limitations#classic_access_limit)

* [VPC cluster limitations](/docs/containers?topic=containers-limitations#ks_vpc_gen2_limits)

    * [Compute](/docs/containers?topic=containers-limitations#vpc_gen2_compute_limit)

    * [Networking](/docs/containers?topic=containers-limitations#vpc_gen2_networking_limit)

    * [Storage](/docs/containers?topic=containers-limitations#vpc_gen2_storage_limit)

* [VPC user access](/docs/containers?topic=containers-limitations#vpc_access_limit)

[High availability and disaster recovery](/docs/containers?topic=containers-iks-ha-dr#iks-ha-dr)

* [High availability architecture](/docs/containers?topic=containers-iks-ha-dr#ha-architecture)

    * [Resource distribution for high availability.](/docs/containers?topic=containers-iks-ha-dr#ha-architecture-dist)

* [High availability features](/docs/containers?topic=containers-iks-ha-dr#ha-features)

* [Disaster recovery features](/docs/containers?topic=containers-iks-ha-dr#dr-features)

* [Recovery time objective (RTO) and recovery point objective (RPO)](/docs/containers?topic=containers-iks-ha-dr#rto-rpo-features)

* [How {{site.data.keyword.IBM}} helps ensure disaster recovery](/docs/containers?topic=containers-iks-ha-dr#ibm-disaster-recovery)

    * [How {{site.data.keyword.IBM_notm}} recovers from failures](/docs/containers?topic=containers-iks-ha-dr#ibm-zone-failure)

* [How {{site.data.keyword.IBM_notm}} maintains services](/docs/containers?topic=containers-iks-ha-dr#ibm-service-maintenance)

* [Your responsibilities for high availability and disaster recovery](/docs/containers?topic=containers-iks-ha-dr#feature-responsibilities)

* [Change management](/docs/containers?topic=containers-iks-ha-dr#change-management-hadr)

* [Considerations for app and service deployment](/docs/containers?topic=containers-iks-ha-dr#app-considerations)

[Data portability](/docs/containers?topic=containers-data-portability#data-portability)

* [Responsibilities](/docs/containers?topic=containers-data-portability#data-portability-responsibilities)

* [Data export procedures](/docs/containers?topic=containers-data-portability#data-portability-procedures)

    * [Exporting data by using the `kubectl` CLI](/docs/containers?topic=containers-data-portability#export-procedure-kubectl)

    * [Exporting data by using Velero](/docs/containers?topic=containers-data-portability#export-velero)

    * [Other options for exporting data](/docs/containers?topic=containers-data-portability#data-other)

* [Exported data formats](/docs/containers?topic=containers-data-portability#data-portability-data-formats)

* [Data ownership](/docs/containers?topic=containers-data-portability#data-ownership)


## Worker node flavors
{: #sitemap_worker_node_flavors}


[VPC worker node flavors](/docs/containers?topic=containers-vpc-flavors#vpc-flavors)

* [Dallas (`us-south`)](/docs/containers?topic=containers-vpc-flavors#dallas-us-south)

* [Frankfurt (`eu-de`)](/docs/containers?topic=containers-vpc-flavors#frankfurt-eu-de)

* [London (`eu-gb`)](/docs/containers?topic=containers-vpc-flavors#london-eu-gb)

* [Madrid (`eu-es`)](/docs/containers?topic=containers-vpc-flavors#madrid-eu-es)

* [Montreal (`ca-mon`)](/docs/containers?topic=containers-vpc-flavors#montreal-ca-mon)

* [Osaka (`jp-osa`)](/docs/containers?topic=containers-vpc-flavors#osaka-jp-osa)

* [Sao Paulo (`br-sao`)](/docs/containers?topic=containers-vpc-flavors#sao-paulo-br-sao)

* [Sydney (`au-syd`)](/docs/containers?topic=containers-vpc-flavors#sydney-au-syd)

* [Tokyo (`jp-tok`)](/docs/containers?topic=containers-vpc-flavors#tokyo-jp-tok)

* [Toronto (`ca-tor`)](/docs/containers?topic=containers-vpc-flavors#toronto-ca-tor)

* [Washington DC (`us-east`)](/docs/containers?topic=containers-vpc-flavors#washington-dc-us-east)

[Classic worker node flavors](/docs/containers?topic=containers-classic-flavors#classic-flavors)

* [Amsterdam (`ams`)](/docs/containers?topic=containers-classic-flavors#amsterdam-ams)

* [Chennai (`che`)](/docs/containers?topic=containers-classic-flavors#chennai-che)

* [Dallas (`dal`)](/docs/containers?topic=containers-classic-flavors#dallas-dal)

* [Frankfurt (`fra`)](/docs/containers?topic=containers-classic-flavors#frankfurt-fra)

* [London (`lon`)](/docs/containers?topic=containers-classic-flavors#london-lon)

* [Montreal (`mon`)](/docs/containers?topic=containers-classic-flavors#montreal-mon)

* [Osaka (`osa`)](/docs/containers?topic=containers-classic-flavors#osaka-osa)

* [San Jose (`sjc`)](/docs/containers?topic=containers-classic-flavors#san-jose-sjc)

* [Sao Paulo (`sao`)](/docs/containers?topic=containers-classic-flavors#sao-paulo-sao)

* [Singapore (`sng`)](/docs/containers?topic=containers-classic-flavors#singapore-sng)

* [Sydney (`syd`)](/docs/containers?topic=containers-classic-flavors#sydney-syd)

* [Tokyo (`tok`)](/docs/containers?topic=containers-classic-flavors#tokyo-tok)

* [Toronto (`tor`)](/docs/containers?topic=containers-classic-flavors#toronto-tor)

* [Washington DC (`wdc`)](/docs/containers?topic=containers-classic-flavors#washington-dc-wdc)


## Monitoring {{site.data.keyword.cloud_notm}} status and maintenance windows
{: #sitemap_monitoring_status_and_maintenance_windows}


[Monitoring {{site.data.keyword.cloud_notm}} status and maintenance windows](/docs/containers?topic=containers-best-practices#best-practices)

* [Check for upcoming maintenance windows](/docs/containers?topic=containers-best-practices#monbp-checmaintwin)

* [Check for current maintenance windows or an incident in progress](/docs/containers?topic=containers-best-practices#monbp-checcurmaninprog)

* [Take advantage of multiple {{site.data.keyword.cloud_notm}} locations](/docs/containers?topic=containers-best-practices#monbp-multpreg)

* [Subscribing to email notifications](/docs/containers?topic=containers-best-practices#monbp-subscribing)


## FAQ
{: #sitemap_faq}


[FAQ](/docs/containers?topic=containers-faqs#faqs)

* [What is Kubernetes?](/docs/containers?topic=containers-faqs#kubernetes)

* [How do I create an {{site.data.keyword.containerlong_notm}} cluster?](/docs/containers?topic=containers-faqs#faq-cluster-create)

* [How does {{site.data.keyword.containerlong_notm}} work?](/docs/containers?topic=containers-faqs#kubernetes_service)

* [Why should I use {{site.data.keyword.containerlong_notm}}?](/docs/containers?topic=containers-faqs#faq_benefits)

* [What container platforms are available for my cluster?](/docs/containers?topic=containers-faqs#container_platforms)

* [Does the service come with a managed Kubernetes master and worker nodes?](/docs/containers?topic=containers-faqs#managed_master_worker)

* [What kinds of workloads can I move to {{site.data.keyword.containerlong_notm}}?](/docs/containers?topic=containers-faqs#move_to_cloud)

* [Can I automate my infrastructure deployments?](/docs/containers?topic=containers-faqs#infra_packaging)

* [What kind of apps can I run? Can I move existing apps, or do I need to develop new apps?](/docs/containers?topic=containers-faqs#app_kinds_dev)

* [What about serverless apps?](/docs/containers?topic=containers-faqs#apps_serverless-strategy)

* [What skills should I have before I move my apps to a cluster?](/docs/containers?topic=containers-faqs#knowledge_skills)

* [What options do I have to secure my cluster?](/docs/containers?topic=containers-faqs#secure_cluster)

* [What access policies do I give my cluster users?](/docs/containers?topic=containers-faqs#faq_access)

    * [What permissions does the user who sets the API key need? How do I give the user these permissions?](/docs/containers?topic=containers-faqs#what-perms-api-key)

    * [What happens if the user who set up the API key for a region and resource group leaves the company?](/docs/containers?topic=containers-faqs#apikey-user-leaves)

    * [How can I lock down my cluster if my API key becomes compromised?](/docs/containers?topic=containers-faqs#apikey-lockdown)

* [How do I rotate the cluster API key if there is a leak?](/docs/containers?topic=containers-faqs#faq_api_key_leak)

* [Where can I find a list of security bulletins that affect my cluster?](/docs/containers?topic=containers-faqs#faq_security_bulletins)

* [Does the service offer support for bare metal and GPU?](/docs/containers?topic=containers-faqs#bare_metal_gpu)

* [What is the minimum size cluster that I can make?](/docs/containers?topic=containers-faqs#smallest_cluster)

* [Which versions does the service support?](/docs/containers?topic=containers-faqs#supported_kube_versions)

* [Which worker node operating systems does the service support?](/docs/containers?topic=containers-faqs#supported_os_versions)

* [Where is the service available?](/docs/containers?topic=containers-faqs#supported_regions)

* [Is the service highly available?](/docs/containers?topic=containers-faqs#ha_sla)

* [How do multizone clusters work?](/docs/containers?topic=containers-faqs#mz-cluster-faq)

    * [How is my {{site.data.keyword.containerlong_notm}} master set up?](/docs/containers?topic=containers-faqs#mz-master-setup)

    * [Do I have to do anything so that the master can communicate with the workers across zones?](/docs/containers?topic=containers-faqs#mz-master-communication)

    * [Can I convert my single zone cluster to a multizone cluster?](/docs/containers?topic=containers-faqs#convert-sz-to-mz)

* [What if I want to set up multiple clusters across regions?](/docs/containers?topic=containers-faqs#multiple-regions-setup)

* [What options do I have to load balance workloads across multiple clusters?](/docs/containers?topic=containers-faqs#multiple-cluster-lb-options)

* [What if I want to load balance workloads on the private network?](/docs/containers?topic=containers-faqs#glb-private)

* [Are the master and worker nodes highly available?](/docs/containers?topic=containers-faqs#faq_ha)

* [Do my apps automatically spread across zones?](/docs/containers?topic=containers-faqs#multizone-apps-faq)

* [Are the worker nodes encrypted?](/docs/containers?topic=containers-faqs#encrypted-flavors)

* [What compliance standards does the service meet?](/docs/containers?topic=containers-faqs#standards)

* [Can I use other IBM Cloud services with my cluster?](/docs/containers?topic=containers-faqs#faq_integrations)

* [How do I install a Cloud Pak in my cluster?](/docs/containers?topic=containers-faqs#cloud_pak_manage)

* [Can I use the {{site.data.keyword.redhat_openshift_notm}} entitlement that comes with my Cloud Pak for my cluster?](/docs/containers?topic=containers-faqs#cloud_pak_byo_entitlement)

* [Can I install multiple Cloud Paks in the same {{site.data.keyword.openshiftlong_notm}} cluster?](/docs/containers?topic=containers-faqs#cloud_pak_multiple)

* [What is included in a Cloud Pak?](/docs/containers?topic=containers-faqs#cloud_pak_included)

* [What else do I need to know to use Cloud Paks?](/docs/containers?topic=containers-faqs#cloud_paks_other)

* [Does IBM support third-party and open source tools that I use with my cluster?](/docs/containers?topic=containers-faqs#faq_thirdparty_oss)

* [What am I charged for? Can I estimate and control costs in my cluster?](/docs/containers?topic=containers-faqs#charges)

* [Can I downgrade my cluster to a previous version?](/docs/containers?topic=containers-faqs#downgrade)

* [Can I move my current cluster to a different account?](/docs/containers?topic=containers-faqs#migrate-cluster-account)

* [How can I keep my cluster in a supported state?](/docs/containers?topic=containers-faqs#updating_kube)

* [What operations are blocked if my cluster is running an unsupported operating system?](/docs/containers?topic=containers-faqs#unsupported_os)

* [What is the default time zone for my VPC worker nodes?](/docs/containers?topic=containers-faqs#vpc)


## Troubleshooting
{: #sitemap_troubleshooting}


[Troubleshooting error message reference](/docs/containers?topic=containers-ts-error-glossary#ts-error-glossary)

* [Clusters and masters](/docs/containers?topic=containers-ts-error-glossary#ts-errors-cluster)

* [Worker nodes](/docs/containers?topic=containers-ts-error-glossary#ts-errors-workers)

* [Network health check (NHC) errors](/docs/containers?topic=containers-ts-error-glossary#ts-errors-nhc)

* [Ingress status errors (ERR and ESS codes)](/docs/containers?topic=containers-ts-error-glossary#ts-errors-ingress-codes)

* [Load balancers](/docs/containers?topic=containers-ts-error-glossary#ts-errors-lb)

* [Apps and services](/docs/containers?topic=containers-ts-error-glossary#ts-errors-apps)

* [Permissions and credentials](/docs/containers?topic=containers-ts-error-glossary#ts-errors-perms)

* [Secure by default (SBD)](/docs/containers?topic=containers-ts-error-glossary#ts-errors-sbd)

* [File Storage](/docs/containers?topic=containers-ts-error-glossary#ts-errors-file)

* [Block Storage](/docs/containers?topic=containers-ts-error-glossary#ts-errors-block)

* [Object Storage](/docs/containers?topic=containers-ts-error-glossary#ts-errors-cos)

* [Portworx Storage](/docs/containers?topic=containers-ts-error-glossary#ts-errors-portworx)

* [Related links](/docs/containers?topic=containers-ts-error-glossary#ts-errors-related)


### Clusters and masters
{: #sitemap_clusters_and_masters}


[Cluster states and statuses](/docs/containers?topic=containers-cluster-states-reference#cluster-states-reference)

* [Aborted](/docs/containers?topic=containers-cluster-states-reference#cluster-state-aborted)

* [Critical](/docs/containers?topic=containers-cluster-states-reference#cluster-state-critical)

* [Create failed](/docs/containers?topic=containers-cluster-states-reference#cluster-state-create-failed)

* [Delete failed](/docs/containers?topic=containers-cluster-states-reference#cluster-state-delete-failed)

* [Deleted](/docs/containers?topic=containers-cluster-states-reference#cluster-state-deleted)

* [Deleting](/docs/containers?topic=containers-cluster-states-reference#cluster-state-deleting)

* [Deployed](/docs/containers?topic=containers-cluster-states-reference#cluster-state-deployed)

* [Deploy failed](/docs/containers?topic=containers-cluster-states-reference#cluster-state-deploy-failed)

* [Deploying](/docs/containers?topic=containers-cluster-states-reference#cluster-state-deploying)

* [Error](/docs/containers?topic=containers-cluster-states-reference#cluster-state-error)

* [Normal](/docs/containers?topic=containers-cluster-states-reference#cluster-state-normal)

* [Pending](/docs/containers?topic=containers-cluster-states-reference#cluster-state-pending)

* [Requested](/docs/containers?topic=containers-cluster-states-reference#cluster-state-requested)

* [Scaled down](/docs/containers?topic=containers-cluster-states-reference#cluster-state-scaled-down)

* [Update failed](/docs/containers?topic=containers-cluster-states-reference#cluster-state-failed)

* [Updating](/docs/containers?topic=containers-cluster-states-reference#cluster-state-updating)

* [Update canceled](/docs/containers?topic=containers-cluster-states-reference#cluster-state-canceled)

* [Unavailable](/docs/containers?topic=containers-cluster-states-reference#cluster-state-unavailable)

* [Unsupported](/docs/containers?topic=containers-cluster-states-reference#cluster-state-unsupported)

* [Warning](/docs/containers?topic=containers-cluster-states-reference#cluster-state-warning)

[Troubleshooting webhook errors in IBM Cloud Kubernetes clusters](/docs/containers?topic=containers-ts-webhook-debug#ts-webhook-debug)

* [Reviewing the service that the webhook is calling](/docs/containers?topic=containers-ts-webhook-debug#review-webhook-service)

* [Disabling or removing a webhook](/docs/containers?topic=containers-ts-webhook-debug#webhook-disable-rm)

[Reviewing master health](/docs/containers?topic=containers-debug_master#debug_master)

* [Reviewing master health, status, and states](/docs/containers?topic=containers-debug_master#review-master-health)

* [Understanding the impact of a master outage](/docs/containers?topic=containers-debug_master#review-master-outage)

[Why do I see a `Cannot complete cluster master upgrade` message?](/docs/containers?topic=containers-ts-cluster-master-upgrade#ts-cluster-master-upgrade)

[Resolving cluster master upgrade issues: Migration in progress error](/docs/containers?topic=containers-ts-resource-migration#ts-resource-migration)

[Why is my Classic-to-VPC migration stuck in global resource migration?](/docs/containers?topic=containers-ts-migrate-lb-quota#ts-migrate-lb-quota)

[Debugging common CLI issues with clusters](/docs/containers?topic=containers-ts_clis#ts_clis)

* [Firewall prevents running CLI commands](/docs/containers?topic=containers-ts_clis#ts_firewall_clis)

* [`kubectl` commands don't work](/docs/containers?topic=containers-ts_clis#kubectl_fails)

* [`kubectl` commands time out](/docs/containers?topic=containers-ts_clis#exec_logs_fail)

[Why can't I create or delete clusters or worker nodes?](/docs/containers?topic=containers-cluster_infra_errors#cluster_infra_errors)

* [Unable to create or delete clusters or worker nodes due to permission and credential errors](/docs/containers?topic=containers-cluster_infra_errors#cs_credentials)

* [Unable to create or delete worker nodes due to incorrect account error](/docs/containers?topic=containers-cluster_infra_errors#orphaned)

* [Unable to create or delete worker nodes due to endpoints error](/docs/containers?topic=containers-cluster_infra_errors#vpe-ts)

* [Unable to create or delete worker nodes due to paid account or one time password error](/docs/containers?topic=containers-cluster_infra_errors#cs_totp)

    * [Disabling TOTP MFA for the account](/docs/containers?topic=containers-cluster_infra_errors#disable-totp-mfa-account)

    * [Using TOTP MFA to create an infrastructure API key for {{site.data.keyword.containerlong_notm}}](/docs/containers?topic=containers-cluster_infra_errors#create-api-key-totp-mfa)

[VPC: Why is no VPC available when I create a cluster in the console?](/docs/containers?topic=containers-ts_no_vpc#ts_no_vpc)

[Why can't I create or renew my CA cert?](/docs/containers?topic=containers-ts-cert-failed#ts-cert-failed)

[Why do I get an `infrastructure operation failed` error when creating a VPC cluster?](/docs/containers?topic=containers-ts-resource-group-permissions#ts-resource-group-permissions)

[Why do I see an `etcd database size is approaching the maximum` error?](/docs/containers?topic=containers-ts-etcd-capacity#ts-etcd-capacity)

[Why do I get an error that my PodSecurityConfiguration is not valid?](/docs/containers?topic=containers-ts-pod-security-reset#ts-pod-security-reset)

[Why can't the cluster pull images from {{site.data.keyword.registrylong_notm}} during creation?](/docs/containers?topic=containers-ts_image_pull_create#ts_image_pull_create)

[How do I rotate the cluster API key if there is a leak?](/docs/containers?topic=containers-ts-troubleshoot-api-key-leak#ts-troubleshoot-api-key-leak)

[Why do cluster master operations fail due to a broken webhook?](/docs/containers?topic=containers-webhooks_update#webhooks_update)

[Why is my Portieris cluster image security enforcement installation canceled?](/docs/containers?topic=containers-portieris_enable#portieris_enable)

[Troubleshooting Kubernetes cluster stuck pending state IBM Cloud](/docs/containers?topic=containers-cs_cluster_pending#cs_cluster_pending)

[Troubleshooting cluster access issues in IBM Cloud Kubernetes](/docs/containers?topic=containers-cs_cluster_access#cs_cluster_access)

[Classic: Why can't I access resources in my cluster?](/docs/containers?topic=containers-cs_firewall#cs_firewall)

[Why doesn't the `kubectl exec` command automatically timeout?](/docs/containers?topic=containers-ts-kubectl-exec-timeout#ts-kubectl-exec-timeout)

* [Links to additional information](/docs/containers?topic=containers-ts-kubectl-exec-timeout#additional-link-info)

[Why does my cluster master status say it is approaching its resource limit?](/docs/containers?topic=containers-master_resource_limit#master_resource_limit)

[Troubleshooting metrics server issues in Kubernetes clusters](/docs/containers?topic=containers-debug_metrics_server#debug_metrics_server)

[Why does the Kubernetes dashboard terminate with an out of memory error?](/docs/containers?topic=containers-ts-kube-dashboord-oom#ts-kube-dashboord-oom)

* [Changing the resource auto refresh time interval from the Kubernetes dashboard](/docs/containers?topic=containers-ts-kube-dashboord-oom#ts-dashboard-auto-refresh)

* [Changing the resource auto refresh time interval from the command line](/docs/containers?topic=containers-ts-kube-dashboord-oom#ts-dashboard-auto-refresh-cli)

[Why can't I create a VPC cluster with encrypted worker nodes?](/docs/containers?topic=containers-ts-vpc-byok-encrypted-storage#ts-vpc-byok-encrypted-storage)

[When I create a VPC cluster, my worker nodes are stuck in `Pending security group creation`](/docs/containers?topic=containers-ts-sbd-cluster-create-quota#ts-sbd-cluster-create-quota)

* [If you have reached the number of clusters allowed per VPC](/docs/containers?topic=containers-ts-sbd-cluster-create-quota#quota-cluster-max)

* [If you have reached the number of security groups allowed per VPC](/docs/containers?topic=containers-ts-sbd-cluster-create-quota#quota-num-of-rules-per-vpc)

[After creating a version 1.30 cluster, applications running in other clusters in my VPC are failing](/docs/containers?topic=containers-ts-sbd-other-clusters#ts-sbd-other-clusters)

[Why can't my VSIs access VPE gateway?](/docs/containers?topic=containers-ts-sbd-vsi-vpe#ts-sbd-vsi-vpe)

[Why can't I connect Cloud Logs to my cluster?](/docs/containers?topic=containers-ts-cloud-logs-refresh#ts-cloud-logs-refresh)


### Worker nodes
{: #sitemap_worker_nodes}


[Worker node states](/docs/containers?topic=containers-worker-node-state-reference#worker-node-state-reference)

* [`Critical` state](/docs/containers?topic=containers-worker-node-state-reference#worker-node-critical)

* [`Deleting` state](/docs/containers?topic=containers-worker-node-state-reference#worker-node-deleting)

* [`Deleted` state](/docs/containers?topic=containers-worker-node-state-reference#worker-node-deleted)

* [`Deployed` state](/docs/containers?topic=containers-worker-node-state-reference#worker-node-deployed)

* [`Deploying` state](/docs/containers?topic=containers-worker-node-state-reference#worker-node-deploying)

* [`Deploy_failed` state](/docs/containers?topic=containers-worker-node-state-reference#worker-node-deploy-failed)

* [`Normal` state](/docs/containers?topic=containers-worker-node-state-reference#worker-node-normal)

* [`NotReady` state](/docs/containers?topic=containers-worker-node-state-reference#worker-node-notready)

* [`Provisioned` state](/docs/containers?topic=containers-worker-node-state-reference#worker-node-provisioned)

* [`Provisioning` state](/docs/containers?topic=containers-worker-node-state-reference#worker-node-provisioning)

* [`Provision pending` state](/docs/containers?topic=containers-worker-node-state-reference#worker-node-provision-pending)

* [`Provision_failed` state](/docs/containers?topic=containers-worker-node-state-reference#worker-node-provision-failed)

* [`Reloading` state](/docs/containers?topic=containers-worker-node-state-reference#worker-node-reloading)

* [`reload_failed` state](/docs/containers?topic=containers-worker-node-state-reference#worker-node-reloading-failed)

* [`Reload_pending` state](/docs/containers?topic=containers-worker-node-state-reference#worker-node-reload-pending)

* [`Unknown` state](/docs/containers?topic=containers-worker-node-state-reference#worker-node-unknown)

* [`Warning` state](/docs/containers?topic=containers-worker-node-state-reference#worker-node-warning)

[Debugging worker nodes](/docs/containers?topic=containers-debug_worker_nodes#debug_worker_nodes)

* [Check worker node notifications and maintenance updates](/docs/containers?topic=containers-debug_worker_nodes#worker-debug-notifs)

* [Quick steps to resolve worker node issues](/docs/containers?topic=containers-debug_worker_nodes#worker-debug-quick)

* [Debugging your worker node](/docs/containers?topic=containers-debug_worker_nodes#worker-debug-steps)

    * [Step 1: Get the worker node state](/docs/containers?topic=containers-debug_worker_nodes#worker-debug-get-state)

    * [Step 2: Review the worker node state](/docs/containers?topic=containers-debug_worker_nodes#worker-debug-rev-state)

    * [Step 3: Get the details for each worker node](/docs/containers?topic=containers-debug_worker_nodes#worker-debug-get-details)

    * [Step 4: Review the infrastructure provider for the worker node](/docs/containers?topic=containers-debug_worker_nodes#worker-debug-rev-infra)

[Debugging worker nodes with Kubernetes API](/docs/containers?topic=containers-debug-kube-nodes#debug-kube-nodes)

[Common issues with worker nodes](/docs/containers?topic=containers-common_worker_nodes_issues#common_worker_nodes_issues)

* [Account prohibited from ordering](/docs/containers?topic=containers-common_worker_nodes_issues#order-prohibit)

* [Could not place order](/docs/containers?topic=containers-common_worker_nodes_issues#order-not-placed)

* [Could not obtain network VLAN](/docs/containers?topic=containers-common_worker_nodes_issues#no-network-vlan)

* [Location invalid](/docs/containers?topic=containers-common_worker_nodes_issues#location-invalid)

* [Permissions error](/docs/containers?topic=containers-common_worker_nodes_issues#permissions-error)

* [Firewall error](/docs/containers?topic=containers-common_worker_nodes_issues#firewall-error)

* [Hard reboot](/docs/containers?topic=containers-common_worker_nodes_issues#hard-reboot)

* [Instance can't be found](/docs/containers?topic=containers-common_worker_nodes_issues#instance-not-found)

[Troubleshooting worker nodes in `Critical` or `NotReady` state](/docs/containers?topic=containers-ts-critical-notready#ts-critical-notready)

* [Check the common causes of worker node failures](/docs/containers?topic=containers-ts-critical-notready#ts-critical-notready-common)

* [Troubleshooting steps](/docs/containers?topic=containers-ts-critical-notready#ts-critical-notready-steps)

    * [If one or some worker nodes are affected](/docs/containers?topic=containers-ts-critical-notready#ts-critical-notready-steps-some)

    * [If all worker nodes in a single zone, subnet, or VLAN are affected](/docs/containers?topic=containers-ts-critical-notready#ts-critical-notready-steps-zone)

    * [If all worker nodes in a cluster are affected](/docs/containers?topic=containers-ts-critical-notready#ts-critical-notready-steps-all)

    * [If worker nodes switch between normal and critical states](/docs/containers?topic=containers-ts-critical-notready#ts-critical-notready-steps-switch)

* [Gathering data for a support case](/docs/containers?topic=containers-ts-critical-notready#ts-critical-notready-gather)

    * [Before you begin](/docs/containers?topic=containers-ts-critical-notready#ts-critical-notready-gather-before)

    * [Gathering data](/docs/containers?topic=containers-ts-critical-notready#ts-critical-notready-gather-steps)

    * [Collecting worker node logs](/docs/containers?topic=containers-ts-critical-notready#collect-worker-logs)

[VPC: Why can't I create worker nodes on dedicated hosts?](/docs/containers?topic=containers-ts-worker-dedicated#ts-worker-dedicated)

[Why doesn't replacing a worker node create a worker node?](/docs/containers?topic=containers-auto-rebalance-off#auto-rebalance-off)

[Classic: Why is the bare metal instance ID inconsistent with worker records?](/docs/containers?topic=containers-bm_machine_id#bm_machine_id)

[After deleting all worker nodes, why don't my pods start on new worker nodes?](/docs/containers?topic=containers-zero_nodes_calico_failure#zero_nodes_calico_failure)

[After a worker node updates or reloads, why do duplicate nodes and pods appear?](/docs/containers?topic=containers-cs_duplicate_nodes#cs_duplicate_nodes)

[Classic: Why can't I add worker nodes with an invalid VLAN ID?](/docs/containers?topic=containers-suspended#suspended)

* [Resolving the issue](/docs/containers?topic=containers-suspended#suspended-resolve)

[Why do I see a timeout error when I try to log in to a pod?](/docs/containers?topic=containers-cs_nodes_duplicate_ip#cs_nodes_duplicate_ip)

[Why can't I SSH into my worker node?](/docs/containers?topic=containers-cs_ssh_worker#cs_ssh_worker)

* [Debugging by using `kubectl debug`](/docs/containers?topic=containers-cs_ssh_worker#oc-debug)

* [Debugging by using `kubectl exec`](/docs/containers?topic=containers-cs_ssh_worker#kubectl-exec)

* [Debugging by enabling root SSH access on a worker node](/docs/containers?topic=containers-cs_ssh_worker#pod-ssh)

    * [SSH into the worker on the private network](/docs/containers?topic=containers-cs_ssh_worker#ssh-private-network)

    * [SSH into the worker node on the public network](/docs/containers?topic=containers-cs_ssh_worker#public-network-only-classic-debug)

    * [Cleaning up after debugging](/docs/containers?topic=containers-cs_ssh_worker#ssh-debug-cleanup)

[Why do I see a `Registration failed` error when I try to provision or reload worker nodes?](/docs/containers?topic=containers-ts-worker-plan-not-avail#ts-worker-plan-not-avail)

[VPC worker nodes fail to provision due to quota limits](/docs/containers?topic=containers-ts-worker-vpc-quota#ts-worker-vpc-quota)

[Why do pods show `pull QPS exceeded` errors during image pulls?](/docs/containers?topic=containers-ts-vpc-image-pull-qps#ts-vpc-image-pull-qps)

* [Check disk I/O bandwidth](/docs/containers?topic=containers-ts-vpc-image-pull-qps#check-bandwidth)

    * [Check image pull times](/docs/containers?topic=containers-ts-vpc-image-pull-qps#check-pull-times)

* [Resolve the issue](/docs/containers?topic=containers-ts-vpc-image-pull-qps#resolve-bandwidth)

    * [Primary solution: Use worker pools with secondary storage](/docs/containers?topic=containers-ts-vpc-image-pull-qps#use-secondary-storage)

    * [Additional considerations](/docs/containers?topic=containers-ts-vpc-image-pull-qps#additional-considerations)


### Permissions and credentials
{: #sitemap_permissions_and_credentials}


[Resolving permission and credential errors](/docs/containers?topic=containers-ts-perms-creds#ts-perms-creds)

* [Invalid API key](/docs/containers?topic=containers-ts-perms-creds#invalid_apikey)


### Apps and services
{: #sitemap_apps_and_services}


[Troubleshooting apps in {{site.data.keyword.containerlong_notm}}](/docs/containers?topic=containers-debug_clusters#debug_clusters)

* [Review the status of {{site.data.keyword.cloud_notm}}](/docs/containers?topic=containers-debug_clusters#troubleshooting-environments)

* [Get your cluster state and status and review the common issues](/docs/containers?topic=containers-debug_clusters#ts-2)

* [Gather details and document the problem](/docs/containers?topic=containers-debug_clusters#ts-3)

* [Running tests to rule in or rule out each component](/docs/containers?topic=containers-debug_clusters#ts-4)

* [Gathering more data](/docs/containers?topic=containers-debug_clusters#ts-5)

* [Next steps](/docs/containers?topic=containers-debug_clusters#advanced-ts-next)

[Debugging app deployments](/docs/containers?topic=containers-debug_apps#debug_apps)

[Why do images fail to pull from registry with `ImagePullBackOff` or authorization errors?](/docs/containers?topic=containers-ts-app-image-pull#ts-app-image-pull)

* [Troubleshooting image pull secrets that use API keys](/docs/containers?topic=containers-ts-app-image-pull#img-pull-api-key)

[Why don't my containers start?](/docs/containers?topic=containers-ts-app-container-start#ts-app-container-start)

* [Fixing registry quota issues](/docs/containers?topic=containers-ts-app-container-start#regitry-quota)

* [Fixing IP address issues](/docs/containers?topic=containers-ts-app-container-start#calico-ips)

    * [Step 1: Releasing individual IP addresses](/docs/containers?topic=containers-ts-app-container-start#individual-ips)

    * [Step 2: Releasing IP address blocks](/docs/containers?topic=containers-ts-app-container-start#releasing-individual-ips)

[Why do my pods fail to deploy after applying a pod security policy?](/docs/containers?topic=containers-ts-app-psp#ts-app-psp)

[Why does my cluster upgrade fail due to Pod Security upgrade prerequisites?](/docs/containers?topic=containers-ts-app-pod-security#ts-app-pod-security)

* [Could not get `PodSecurityPolicies`](/docs/containers?topic=containers-ts-app-pod-security#could-not-get-psps)

* [Found non-IBM `PodSecurityPolicy`](/docs/containers?topic=containers-ts-app-pod-security#non-ibm-psp)

* [Could not get ClusterRoleBinding privileged-psp-user](/docs/containers?topic=containers-ts-app-pod-security#psp-user-not-get)

* [ClusterRoleBinding `privileged-psp-user` does not have expected `roleRef`](/docs/containers?topic=containers-ts-app-pod-security#unexpected-role-ref)

* [ClusterRoleBinding privileged-psp-user does not have expected subjects](/docs/containers?topic=containers-ts-app-pod-security#psp-privilieged-unexpected-subjects)

* [Could not get ClusterRoleBinding `restricted-psp-user`](/docs/containers?topic=containers-ts-app-pod-security#psp-restrictred-user-missing)

* [ClusterRoleBinding `restricted-psp-user` does not have expected `roleRef`](/docs/containers?topic=containers-ts-app-pod-security#psp-restricted-role-ref)

* [ClusterRoleBinding restricted-psp-user does not have expected subjects](/docs/containers?topic=containers-ts-app-pod-security#psp-restricted-subjects)

* [Creating or updating the `privileged-psp-user` ClusterRoleBinding](/docs/containers?topic=containers-ts-app-pod-security#create-privileged-psp-user)

* [Creating the `restricted-psp-user` cluster role binding](/docs/containers?topic=containers-ts-app-pod-security#create-restricted-psp-user)

[Why do pods remain in pending state?](/docs/containers?topic=containers-ts-app-pod-pending#ts-app-pod-pending)

[Why do pods repeatedly fail to restart or are unexpectedly removed?](/docs/containers?topic=containers-ts-app-pod-fail#ts-app-pod-fail)

* [Fixing container resource limits](/docs/containers?topic=containers-ts-app-pod-fail#pod-fail-resource-limits)

* [Fixing pod replacement by higher priority pods](/docs/containers?topic=containers-ts-app-pod-fail#pod-fail-higher-priority)

[Why does binding a service to a cluster result in a same name error?](/docs/containers?topic=containers-ts-app-svc-bind-name#ts-app-svc-bind-name)

[Resolving service binding errors in IBM Cloud clusters](/docs/containers?topic=containers-ts-app-svc-key#ts-app-svc-key)

[Troubleshooting helm chart installation updated configuration values](/docs/containers?topic=containers-ts-app-helm-install#ts-app-helm-install)

[After creating a version 1.30 cluster, my app no longer works](/docs/containers?topic=containers-ts-sbd-app-not-working#ts-sbd-app-not-working)

* [Allowing outbound access](/docs/containers?topic=containers-ts-sbd-app-not-working#allow-outbound-ts)

[Fixing nodeport apps after updating cluster version 1.30 or later](/docs/containers?topic=containers-ts-sbd-nodeport-not-working#ts-sbd-nodeport-not-working)


### Cluster autoscaler
{: #sitemap_cluster_autoscaler}


[Debugging the cluster autoscaler](/docs/containers?topic=containers-debug_cluster_autoscaler#debug_cluster_autoscaler)

* [Step 1: Check the version](/docs/containers?topic=containers-debug_cluster_autoscaler#ca-debug-version)

* [Step 2: Check the configuration](/docs/containers?topic=containers-debug_cluster_autoscaler#ca-debug-config)

* [Step 3: Review the cluster autoscaler status](/docs/containers?topic=containers-debug_cluster_autoscaler#ca-debug-status)

* [Step 4: Check the cluster autoscaler pod](/docs/containers?topic=containers-debug_cluster_autoscaler#ca-debug-pod)

* [Step 5: Search the pod logs](/docs/containers?topic=containers-debug_cluster_autoscaler#ca-debug-pod-logs)

* [Step 6: Restart the pod](/docs/containers?topic=containers-debug_cluster_autoscaler#ca-debug-pod-restart)

* [Step 6: Disable and reenable](/docs/containers?topic=containers-debug_cluster_autoscaler#ca-debug-disable)

* [Step 7: Check if the issue is resolved](/docs/containers?topic=containers-debug_cluster_autoscaler#ca-debug-more)

[Autoscaling fails after API key reset](/docs/containers?topic=containers-ts-storage-ca-apikey-reset#ts-storage-ca-apikey-reset)

[Why can't I resize or rebalance my worker pool?](/docs/containers?topic=containers-ts-ca-resize#ts-ca-resize)

[Why are my autoscaled worker pools unbalanced?](/docs/containers?topic=containers-ts-ca-unbalanced#ts-ca-unbalanced)


### Cluster health
{: #sitemap_cluster_health}


[Checking the status of Network components](/docs/containers?topic=containers-network-status#network-status)

* [Getting the status and message](/docs/containers?topic=containers-network-status#check_status)

* [Network statuses](/docs/containers?topic=containers-network-status#network_status)

* [Network messages](/docs/containers?topic=containers-network-status#network_message)

[Why does the Network status show an `NHC001` error?](/docs/containers?topic=containers-ts-network-nhc001#ts-network-nhc001)

[Why does the Network status show an `NHC003` error?](/docs/containers?topic=containers-ts-network-nhc003#ts-network-nhc003)

[Why does the Network status show an `NHC004` error?](/docs/containers?topic=containers-ts-network-nhc004#ts-network-nhc004)

* [How to find the VPE gateways for a VPC cluster](/docs/containers?topic=containers-ts-network-nhc004#find-vpe-gateways)

    * [Step 1. Use the IBM Cloud CLI to list endpoint gateways](/docs/containers?topic=containers-ts-network-nhc004#list-gateways-from-cli)

    * [Step 2. Use the IBM Cloud console to list endpoint gateways](/docs/containers?topic=containers-ts-network-nhc004#list-gateways-in-cloud-console)

    * [Step 3. After finding the VPE gateway hostname complete the following steps.](/docs/containers?topic=containers-ts-network-nhc004#error-checking)

[Why does the Network status show an `NHC005` error?](/docs/containers?topic=containers-ts-network-nhc005#ts-network-nhc005)

[Why does the Network status show an `NHC006` error?](/docs/containers?topic=containers-ts-network-nhc006#ts-network-nhc006)

[Why does the Network status show an `NHC007` error?](/docs/containers?topic=containers-ts-network-nhc007#ts-network-nhc007)

[Why does the Network status show an `NHC009` error?](/docs/containers?topic=containers-ts-network-nhc009#ts-network-nhc009)

[Why does the Network status show an `NHC010` error?](/docs/containers?topic=containers-ts-network-nhc010#ts-network-nhc010)

[Why does the Network status show an `NHC011` error?](/docs/containers?topic=containers-ts-network-nhc011#ts-network-nhc011)


### Cluster network
{: #sitemap_cluster_network}


[Debugging network connections between pods](/docs/containers?topic=containers-debug_pods#debug_pods)

* [Check the health of your cluster components and networking pods](/docs/containers?topic=containers-debug_pods#debug_pods_health)

* [Debug with test pods](/docs/containers?topic=containers-debug_pods#debug_pods_test)

    * [Setting up the pods](/docs/containers?topic=containers-debug_pods#debug_pods_test_setup)

    * [Running tests within the pods](/docs/containers?topic=containers-debug_pods#debug_pods_test_run)

    * [Identifying issues](/docs/containers?topic=containers-debug_pods#debug_pods_test_id)

[Why does DNS resolution fail when CoreDNS pods are restarted?](/docs/containers?topic=containers-coredns_lameduck#coredns_lameduck)

[Why does my worker node show a `NetworkUnavailable` error?](/docs/containers?topic=containers-ts-network-calico-node#ts-network-calico-node)

* [Workarounds for `calico-node`](/docs/containers?topic=containers-ts-network-calico-node#ts-network-calico-node-work)

[I deleted a portable subnet and now my Classic cluster's Load Balancers are failing. How do I recover?](/docs/containers?topic=containers-ts-network-subnet-recover#ts-network-subnet-recover)

[Why are certain packets dropped on the public VLAN?](/docs/containers?topic=containers-mangle-table#mangle-table)

[Debugging Calico components](/docs/containers?topic=containers-calico_log_level#calico_log_level)

* [Increasing the log level for the `calico-typha` components](/docs/containers?topic=containers-calico_log_level#calico-increase-logging-typha)

* [Increasing the log level for the `calico-cni` components](/docs/containers?topic=containers-calico_log_level#calico-increase-logging-cni)

* [Increasing the log level for the `calico-node` components](/docs/containers?topic=containers-calico_log_level#calico-increase-logging-node)

* [Increasing the log level for the `calico-kube-controllers` components](/docs/containers?topic=containers-calico_log_level#calico-increase-logging-kube-controllers)

* [Gathering Calico logs](/docs/containers?topic=containers-calico_log_level#calico-log-gather)

[Why does my pod with long running TCP connections get disconnected?](/docs/containers?topic=containers-ts-keepalive-sysctl#ts-keepalive-sysctl)

[Why are DNS lookups from certain pods so slow?](/docs/containers?topic=containers-ts-slow-dns-lookup#ts-slow-dns-lookup)

[Why do I see DNS failures after adding a custom DNS resolver?](/docs/containers?topic=containers-ts-sbd-custom-dns#ts-sbd-custom-dns)

* [Other scenarios](/docs/containers?topic=containers-ts-sbd-custom-dns#sbd-dns-scenarios)

    * [If the cluster is created after the DNS resolver is created](/docs/containers?topic=containers-ts-sbd-custom-dns#sbd-dns-after)


### Logging and monitoring
{: #sitemap_logging_and_monitoring}


[Why doesn't the Kubernetes dashboard display utilization graphs?](/docs/containers?topic=containers-cs_dashboard_graphs#cs_dashboard_graphs)

[Why are my log lines so long?](/docs/containers?topic=containers-long_lines#long_lines)

[Why am I seeing duplicate metrics or logs being sent from my clusters?](/docs/containers?topic=containers-ts-dupe-logs#ts-dupe-logs)


### Managed add-ons
{: #sitemap_managed_add-ons}


[Debugging cluster add-ons](/docs/containers?topic=containers-debug_addons#debug_addons)

[Debugging Istio](/docs/containers?topic=containers-istio_debug_tool#istio_debug_tool)

[Why are the `ibm-cloud-provider-ip` pods for the Istio ingress gateway stuck in `pending`?](/docs/containers?topic=containers-istio_gateway_affinity#istio_gateway_affinity)

* [Moving the `istio-ingressgateway` pod](/docs/containers?topic=containers-istio_gateway_affinity#move-gateway-pod)

* [Moving the `ibm-cloud-provider-ip` pod](/docs/containers?topic=containers-istio_gateway_affinity#move-ip-pod)

[Why are Istio components missing?](/docs/containers?topic=containers-istio_components_missing#istio_components_missing)

[Troubleshooting managed istio add-on upgrade to version 1.12](/docs/containers?topic=containers-ts-addon-istio-webhooks#ts-addon-istio-webhooks)

[Why does my custom gateway Istio operator have a reconcile loop error?](/docs/containers?topic=containers-istio_control_plane#istio_control_plane)

[How do I delete Operator Lifecycle Manager components?](/docs/containers?topic=containers-ts-delete-olm#ts-delete-olm)


### Load balancers
{: #sitemap_load_balancers}


[Why can't my app connect via a network load balancer (NLB) service?](/docs/containers?topic=containers-cs_loadbalancer_fails#cs_loadbalancer_fails)

[Classic clusters: Why can't I deploy a load balancer?](/docs/containers?topic=containers-cs_subnet_limit_lb#cs_subnet_limit_lb)

[Classic clusters: Why does source IP preservation fail when using tainted nodes?](/docs/containers?topic=containers-cs_source_ip_fails_lb#cs_source_ip_fails_lb)

[VPC clusters: Why can't my app connect via load balancer?](/docs/containers?topic=containers-vpc_ts_lb#vpc_ts_lb)

[VPC clusters: Why does a Kubernetes `LoadBalancer` service fail with no IPs?](/docs/containers?topic=containers-vpc_no_lb#vpc_no_lb)

[Why do I see `SyncLoadBalancerFailed` errors when creating a VPC cluster?](/docs/containers?topic=containers-ts-loadbalancer-sync-failed#ts-loadbalancer-sync-failed)

[Why are VPC load balancer health checks failing on my worker nodes?](/docs/containers?topic=containers-vpc-lb-healthcheck-fail#vpc-lb-healthcheck-fail)

[VPC Clusters: My VPC NLB has a zone error and does not update](/docs/containers?topic=containers-ts-nlb-vpc-zone#ts-nlb-vpc-zone)

[VPC clusters: Security group protocol error creating or updating a LoadBalancer](/docs/containers?topic=containers-vpc_ts_lb_security_group_error#vpc_ts_lb_security_group_error)


### Ingress
{: #sitemap_ingress}


[Checking the status of Ingress components](/docs/containers?topic=containers-ingress-status#ingress-status)

* [Getting the status and message](/docs/containers?topic=containers-ingress-status#check_status)

* [Ingress statuses](/docs/containers?topic=containers-ingress-status#ingress_status)

* [Ingress messages](/docs/containers?topic=containers-ingress-status#ingress_message)

[Debugging Ingress](/docs/containers?topic=containers-ingress-debug#ingress-debug)

* [Step 1: Check your app deployment](/docs/containers?topic=containers-ingress-debug#app-debug-ingress)

* [Step 2: Check for error messages in your Ingress deployment and the ALB pod logs](/docs/containers?topic=containers-ingress-debug#errors)

* [Step 3: Ping the ALB subdomain and public IP addresses](/docs/containers?topic=containers-ingress-debug#ping)

* [Step 4: Check your domain mappings and Ingress resource configuration](/docs/containers?topic=containers-ingress-debug#ts_ingress_config)

* [Removing an ALB from DNS for debugging on Classic](/docs/containers?topic=containers-ingress-debug#one_alb)

[Gathering Ingress details for debugging](/docs/containers?topic=containers-ingress-must-gather#ingress-must-gather)

[Ingress resource operations refused by validating webhook](/docs/containers?topic=containers-ts-ingress-webhook#ts-ingress-webhook)

* [Invalid configurations denied by the validation webhook](/docs/containers?topic=containers-ts-ingress-webhook#invalid-config)

* [The webhook itself is failing](/docs/containers?topic=containers-ts-ingress-webhook#webhook-debug)

* [Disabling the validation feature](/docs/containers?topic=containers-ts-ingress-webhook#disable-validation)

[Classic clusters: Why can't my app connect via Ingress?](/docs/containers?topic=containers-cs_ingress_fails#cs_ingress_fails)

[VPC clusters: Why can't my app connect via Ingress?](/docs/containers?topic=containers-vpc_ts_alb#vpc_ts_alb)

[Why does no Ingress subdomain exist after cluster creation?](/docs/containers?topic=containers-ingress_subdomain#ingress_subdomain)

* [Classic clusters](/docs/containers?topic=containers-ingress_subdomain#no-ingress-subdomain-classic)

    * [VPC clusters](/docs/containers?topic=containers-ingress_subdomain#no-ingress-subdomain-vpc)

[Why does no Ingress subdomain exist after I create clusters of the same or similar name?](/docs/containers?topic=containers-cs_rate_limit#cs_rate_limit)

[Why do ALB pods not deploy to worker nodes?](/docs/containers?topic=containers-alb-pod-affinity#alb-pod-affinity)

[Classic clusters: Why are no ALBs deployed in a zone?](/docs/containers?topic=containers-cs_subnet_limit#cs_subnet_limit)

[Classic clusters: Why does source IP preservation fail when using tainted nodes?](/docs/containers?topic=containers-cs_source_ip_fails#cs_source_ip_fails)

[Classic clusters: Why does enabling Ingress ALBs result in subnet errors?](/docs/containers?topic=containers-cs_alb_subnet#cs_alb_subnet)

[Why does a connection via WebSocket close after 60 seconds?](/docs/containers?topic=containers-cs_ingress_websocket#cs_ingress_websocket)

[Ingress error: ERRADNF](/docs/containers?topic=containers-ts-ingress-erradnf#ts-ingress-erradnf)

[Ingress error: ERRADRUH](/docs/containers?topic=containers-ts-ingress-erradruh#ts-ingress-erradruh)

[Ingress error: ERRAHCF](/docs/containers?topic=containers-ts-ingress-errahcf#ts-ingress-errahcf)

[Ingress error: ERRAHINF](/docs/containers?topic=containers-ts-ingress-errahinf#ts-ingress-errahinf)

[Ingress error: ERRAHSNF](/docs/containers?topic=containers-ts-ingress-errahsnf#ts-ingress-errahsnf)

[Ingress error: ERRAVUS](/docs/containers?topic=containers-ts-ingress-erravus#ts-ingress-erravus)

[Ingress error: ERRDRISS](/docs/containers?topic=containers-ts-ingress-errdriss#ts-ingress-errdriss)

[Ingress error: ERRDSIA](/docs/containers?topic=containers-ts-ingress-errdsia#ts-ingress-errdsia)

[Ingress error: ERRDSAISS](/docs/containers?topic=containers-ts-ingress-errdsaiss#ts-ingress-errdsaiss)

[Ingress error: ERRDSISS](/docs/containers?topic=containers-ts-ingress-errdsiss#ts-ingress-errdsiss)

[Ingress error: ERRHPAETPI](/docs/containers?topic=containers-ts-ingress-errhpaetpi#ts-ingress-errhpaetpi)

[Ingress error: ERRHPAIWC](/docs/containers?topic=containers-ts-ingress-errhpaiwc#ts-ingress-errhpaiwc)

[Ingress error: ERRHPANA](/docs/containers?topic=containers-ts-ingress-errhpana#ts-ingress-errhpana)

[Ingress error: ERRHPANF](/docs/containers?topic=containers-ts-ingress-errhpanf#ts-ingress-errhpanf)

[Ingress error: ERRICCNF](/docs/containers?topic=containers-ts-ingress-erriccnf#ts-ingress-erriccnf)

[Ingress error: ERRSAM](/docs/containers?topic=containers-ts-ingress-errsam#ts-ingress-errsam)

[Ingress error: ERRSNF](/docs/containers?topic=containers-ts-ingress-errsnf#ts-ingress-errsnf)

[Ingress error: ESSDNE](/docs/containers?topic=containers-ts-ingress-essdne#ts-ingress-essdne)

[Ingress error: ESSEC](/docs/containers?topic=containers-ts-ingress-essec#ts-ingress-essec)

[Ingress error: ESSEF](/docs/containers?topic=containers-ts-ingress-essef#ts-ingress-essef)

[Ingress error: ESSSMG](/docs/containers?topic=containers-ts-ingress-esssmg#ts-ingress-esssmg)

[Ingress error: ESSSMI](/docs/containers?topic=containers-ts-ingress-esssmi#ts-ingress-esssmi)

[Ingress error: ESSSMINF](/docs/containers?topic=containers-ts-ingress-esssminf#ts-ingress-esssminf)

[Ingress error: ESSVC](/docs/containers?topic=containers-ts-ingress-essvc#ts-ingress-essvc)

[Ingress error: ESSWS](/docs/containers?topic=containers-ts-ingress-essws#ts-ingress-essws)

[Why are my default `istio-ingressgateway` pods stuck in `pending`?](/docs/containers?topic=containers-ts-istio-ingressgateway-pending#ts-istio-ingressgateway-pending)


### File Storage
{: #sitemap_file_storage}


[Debugging persistent storage failures](/docs/containers?topic=containers-debug_storage#debug_storage)

* [Checking whether the pod that mounts your storage instance is successfully deployed](/docs/containers?topic=containers-debug_storage#check-pod-success-deploy)

* [Restarting your app pod](/docs/containers?topic=containers-debug_storage#ts-restart-app-pod)

* [Verifying that the storage driver and plug-in pods show a status of **Running**](/docs/containers?topic=containers-debug_storage#verify_driver_pod_running_status)

* [Checking whether your PVC is successfully provisioned.](/docs/containers?topic=containers-debug_storage#check_pvc_provision)

* [Portworx](/docs/containers?topic=containers-debug_storage#ts-portworx-helm)

* [OpenShift Data Foundation](/docs/containers?topic=containers-debug_storage#ts-ocs-debug)

[Debugging {{site.data.keyword.filestorage_full_notm}} failures](/docs/containers?topic=containers-debug_storage_file#debug_storage_file)

* [Checking whether the pod that mounts your storage instance is successfully deployed](/docs/containers?topic=containers-debug_storage_file#debug_storage_file_deploy)

* [Restarting your app pod](/docs/containers?topic=containers-debug_storage_file#debug_storage_file_restart)

* [Verifying that the storage driver and plug-in pods show a status of **Running**](/docs/containers?topic=containers-debug_storage_file#debug_storage_file_driver_plugin)

* [Checking whether your PVC is successfully provisioned.](/docs/containers?topic=containers-debug_storage_file#debug_storage_file_pvc)

* [Checking and updating the kubectl CLI version](/docs/containers?topic=containers-debug_storage_file#debug_storage_file_cli)

[What permissions do I need to manage storage and create PVCs?](/docs/containers?topic=containers-missing_permissions#missing_permissions)

[Why does my file storage PVC remain in a pending state?](/docs/containers?topic=containers-file_pvc_pending#file_pvc_pending)

[Why is my app pod stuck in `Container creating` when trying to mount {{site.data.keyword.filestorage_vpc_short}}?](/docs/containers?topic=containers-ts-vpc-file-container-creating#ts-vpc-file-container-creating)

[Why can't my app access or write to PVCs?](/docs/containers?topic=containers-file_app_failures#file_app_failures)

[Why does my app fail with a group ID error for NFS file storage permissions?](/docs/containers?topic=containers-root#root)

[Why does my app fail when a non-root user owns the NFS file storage mount path?](/docs/containers?topic=containers-nonroot#nonroot)

[Why does my {{site.data.keyword.filestorage_vpc_short}} deployment fail due to a permissions error?](/docs/containers?topic=containers-ts-storage-vpc-file-non-root#ts-storage-vpc-file-non-root)

* [Create your own storage class and specify the `uid` and `gid` your app needs](/docs/containers?topic=containers-ts-storage-vpc-file-non-root#ts-vpc-new-sc)

* [Edit your app to run as root with `fsGroup: 0`](/docs/containers?topic=containers-ts-storage-vpc-file-non-root#ts-vpc-yaml-sc)

[Why can't I add non-root user access to persistent storage?](/docs/containers?topic=containers-cs_storage_nonroot#cs_storage_nonroot)

* [Resolving the issue](/docs/containers?topic=containers-cs_storage_nonroot#nonroot-resolve)

* [Verifying the read and write permissions for the non-root user](/docs/containers?topic=containers-cs_storage_nonroot#verify-rw-permissions)

[Why are the file systems for worker nodes changed to read-only?](/docs/containers?topic=containers-readonly_nodes#readonly_nodes)

[Why can't I create {{site.data.keyword.filestorage_vpc_short}} snapshots?](/docs/containers?topic=containers-ts-storage-vpc-file-snapshot-create#ts-storage-vpc-file-snapshot-create)

[Why can't I restore my {{site.data.keyword.filestorage_vpc_short}} snapshot to a PVC?](/docs/containers?topic=containers-ts-storage-vpc-file-snapshot-restore#ts-storage-vpc-file-snapshot-restore)

[Why can't I delete my {{site.data.keyword.filestorage_vpc_short}} snapshot to a PVC?](/docs/containers?topic=containers-ts-storage-vpc-file-snapshot-delete#ts-storage-vpc-file-snapshot-delete)

[Why do I see a `MountingTargetFailed` error for {{site.data.keyword.filestorage_vpc_short}}?](/docs/containers?topic=containers-ts-storage-vpc-file-eit-mount-failed#ts-storage-vpc-file-eit-mount-failed)

[Why do I see an `UnresponsiveMountHelperContainerUtility` error for {{site.data.keyword.filestorage_vpc_short}}?](/docs/containers?topic=containers-ts-storage-vpc-file-eit-unresponsive#ts-storage-vpc-file-eit-unresponsive)

* [Resolving the issue](/docs/containers?topic=containers-ts-storage-vpc-file-eit-unresponsive#vpc-file-eit-resolve)

    * [Check which nodes have EIT enabled](/docs/containers?topic=containers-ts-storage-vpc-file-eit-unresponsive#ts-storage-vpc-file-eit-unresponsive-check-nodes)

    * [Confirm that your app pod is running on an EIT-enabled node](/docs/containers?topic=containers-ts-storage-vpc-file-eit-unresponsive#ts-storage-vpc-file-eit-unresponsive-confirm-node)

* [OS-specific considerations](/docs/containers?topic=containers-ts-storage-vpc-file-eit-unresponsive#ts-storage-vpc-file-eit-unresponsive-os)

    * [Ubuntu and RHEL](/docs/containers?topic=containers-ts-storage-vpc-file-eit-unresponsive#ts-storage-vpc-file-eit-unresponsive-ubuntu-rhel)

    * [RHCOS / CoreOS](/docs/containers?topic=containers-ts-storage-vpc-file-eit-unresponsive#ts-storage-vpc-file-eit-unresponsive-rhcos)

* [New nodes added to an EIT-enabled worker pool](/docs/containers?topic=containers-ts-storage-vpc-file-eit-unresponsive#ts-storage-vpc-file-eit-unresponsive-new-nodes)

[Why does PVC creation fail for {{site.data.keyword.filestorage_vpc_short}}?](/docs/containers?topic=containers-ts-storage-vpc-file-eit-pvc-fails#ts-storage-vpc-file-eit-pvc-fails)

[Why do I see a `MetadataServiceNotEnabled` error for {{site.data.keyword.filestorage_vpc_short}}?](/docs/containers?topic=containers-ts-storage-vpc-file-eit-metadata#ts-storage-vpc-file-eit-metadata)

* [Resolving the issue](/docs/containers?topic=containers-ts-storage-vpc-file-eit-metadata#ts-storage-vpc-file-eit-metadata-resolve)

    * [Root cause A — Cluster version is too old](/docs/containers?topic=containers-ts-storage-vpc-file-eit-metadata#ts-storage-vpc-file-eit-metadata-root-cause-a)

    * [Root cause B — Secure by Default cluster is missing the metadata outbound rule](/docs/containers?topic=containers-ts-storage-vpc-file-eit-metadata#ts-storage-vpc-file-eit-metadata-root-cause-b)

* [Related topics](/docs/containers?topic=containers-ts-storage-vpc-file-eit-metadata#ts-storage-vpc-file-eit-metadata-related)

[Troubleshooting Regional File Storage encryption in transit](/docs/containers?topic=containers-ts-storage-vpc-file-rfs-eit#ts-storage-vpc-file-rfs-eit)

* [Why is my PVC stuck in Pending with `'rfs' profile is not accessible`?](/docs/containers?topic=containers-ts-storage-vpc-file-rfs-eit#ts-rfs-eit-pvc-pending)

* [Why does my pod fail to mount with `stunnel manager is not initialized`?](/docs/containers?topic=containers-ts-storage-vpc-file-rfs-eit#ts-rfs-eit-stunnel-init)

* [Why does my application with `hostNetwork: true` fail to bind a port?](/docs/containers?topic=containers-ts-storage-vpc-file-rfs-eit#ts-rfs-eit-hostnetwork-port)

* [Related topics](/docs/containers?topic=containers-ts-storage-vpc-file-rfs-eit#ts-rfs-eit-related)

[Classic: Why am I denied server access when mounting a volume to a worker node?](/docs/containers?topic=containers-ts-storage-file-access-denied#ts-storage-file-access-denied)

* [In the CLI](/docs/containers?topic=containers-ts-storage-file-access-denied#cli)

* [In the UI](/docs/containers?topic=containers-ts-storage-file-access-denied#ui)

[Why is the {{site.data.keyword.filestorage_vpc_short}} add-on in `Critical` state](/docs/containers?topic=containers-ts-storage-file-addon-cm#ts-storage-file-addon-cm)

[Storage: Feedback, questions, and support](/docs/containers?topic=containers-getting_help_storage#getting_help_storage)


### Block Storage
{: #sitemap_block_storage}


[Debugging {{site.data.keyword.blockstorageshort}} failures](/docs/containers?topic=containers-debug_storage_block#debug_storage_block)

* [Checking whether the pod that mounts your storage instance is successfully deployed](/docs/containers?topic=containers-debug_storage_block#debug_storage_block_deploy)

* [Restarting your app pod](/docs/containers?topic=containers-debug_storage_block#debug_storage_block_restart)

* [Verifying that the storage driver and plug-in pods show a status of **Running**](/docs/containers?topic=containers-debug_storage_block#debug_storage_block_driver_plugin)

* [Checking whether your PVC is successfully provisioned.](/docs/containers?topic=containers-debug_storage_block#debug_storage_block_pvc)

* [Checking and updating the kubectl CLI version](/docs/containers?topic=containers-debug_storage_block#debug_storage_block_cli)

* [Checking and updating the {{site.data.keyword.blockstorageshort}} driver](/docs/containers?topic=containers-debug_storage_block#debug_storage_block_driver)

[Why can't my app access or write to PVCs?](/docs/containers?topic=containers-block_app_failures#block_app_failures)

[Why does mounting existing block storage to a pod fail with the wrong file system?](/docs/containers?topic=containers-block_filesystem#block_filesystem)

[Why does block storage change to read-only?](/docs/containers?topic=containers-readonly_block#readonly_block)

[Why does the Block storage plug-in Helm chart give CPU throttling warnings?](/docs/containers?topic=containers-block_helm_cpu#block_helm_cpu)

[Why does my block storage PVC remain in a pending state?](/docs/containers?topic=containers-block_pvc_pending#block_pvc_pending)

[{{site.data.keyword.block_storage_is_short}} PVC creation fails after API key reset](/docs/containers?topic=containers-vpc-block-api-key-reset-ts#vpc-block-api-key-reset-ts)

* [Resolving the issue](/docs/containers?topic=containers-vpc-block-api-key-reset-ts#vpc-block-api-key-resolve)

[Why do I get a `Volume not attached` error when trying to expand a {{site.data.keyword.block_storage_is_short}} volume?](/docs/containers?topic=containers-block_not_attached_vpc#block_not_attached_vpc)

[Debugging {{site.data.keyword.block_storage_is_short}} metrics](/docs/containers?topic=containers-debug_monitoring#debug_monitoring)

* [Manually viewing storage metrics in the CLI](/docs/containers?topic=containers-debug_monitoring#manual-monitor-metrics)

[Why am I still seeing charges for block storage devices after deleting my cluster?](/docs/containers?topic=containers-ts_storage_clean_volume#ts_storage_clean_volume)

[Why does mounting {{site.data.keyword.blockstorageshort}} fail with a file system check error?](/docs/containers?topic=containers-ts-storage-fsck#ts-storage-fsck)

[Why does my Block Storage persistent volume show a `limited` connectivity status?](/docs/containers?topic=containers-block-pv-limited-connectivity#block-pv-limited-connectivity)

[Why can't I delete my {{site.data.keyword.block_storage_is_short}} volume snapshot resources?](/docs/containers?topic=containers-ts-storage-volumesnapshotdelete#ts-storage-volumesnapshotdelete)

[Why can't I create {{site.data.keyword.block_storage_is_short}} snapshots?](/docs/containers?topic=containers-ts-storage-snapshotfails#ts-storage-snapshotfails)


### Object Storage
{: #sitemap_object_storage1}


[Debugging {{site.data.keyword.cos_full_notm}} failures](/docs/containers?topic=containers-debug_storage_cos#debug_storage_cos)

* [Checking whether the pod that mounts your storage instance is successfully deployed](/docs/containers?topic=containers-debug_storage_cos#debug_storage_cos_deploy)

* [Restarting your app pod](/docs/containers?topic=containers-debug_storage_cos#debug_storage_cos_restart)

* [Verifying that the storage driver and plug-in pods show a status of **Running**](/docs/containers?topic=containers-debug_storage_cos#debug_storage_cos_driver_plugin)

* [Checking whether your PVC is successfully provisioned](/docs/containers?topic=containers-debug_storage_cos#debug_storage_cos_pvc)

* [Checking and updating the kubectl CLI version](/docs/containers?topic=containers-debug_storage_cos#debug_storage_cos_cli)

* [Checking and updating the {{site.data.keyword.cos_short}} plug-in](/docs/containers?topic=containers-debug_storage_cos#debug_storage_cos_plugin)

* [Checking driver logs and the driver version installed](/docs/containers?topic=containers-debug_storage_cos#debug-storage-logs)

* [Updating the Helm chart](/docs/containers?topic=containers-debug_storage_cos#debug-helm-update)

[Why can't my PVC access an existing bucket?](/docs/containers?topic=containers-cos_access_bucket_fails#cos_access_bucket_fails)

[Why does installing the Object storage Helm plug-in fail?](/docs/containers?topic=containers-cos_helm_fails#cos_helm_fails)

[Resolving non-root user access issues to files in IBM Cloud](/docs/containers?topic=containers-cos_nonroot_access#cos_nonroot_access)

* [Verifying that the permissions for your files are updated](/docs/containers?topic=containers-cos_nonroot_access#verifying_file_permission_update)

[Why does my app pod fail with an `Operation not permitted` error?](/docs/containers?topic=containers-cos_operation_not_permitted#cos_operation_not_permitted)

[Why can't the ownership of the mount path be changed?](/docs/containers?topic=containers-cos_mountpath_error#cos_mountpath_error)

[Why does installing the {{site.data.keyword.cos_full_notm}} plug-in fail?](/docs/containers?topic=containers-cos_plugin_fails#cos_plugin_fails)

* [Resolving the issue](/docs/containers?topic=containers-cos_plugin_fails#cos-plugin-resolve)

[Debugging the Cloud Object Storage add-on](/docs/containers?topic=containers-ts-storage-cos-csi-addon#ts-storage-cos-csi-addon)

[Why do I see wrong credentials or access denied messages when I create a PVC?](/docs/containers?topic=containers-cred_failure#cred_failure)

[Why do I see wrong s3fs or IAM API endpoints when I create a PVC?](/docs/containers?topic=containers-cos_api_endpoint_failure#cos_api_endpoint_failure)

[Why does my PVC remain in a pending state?](/docs/containers?topic=containers-cos_pvc_pending#cos_pvc_pending)

[Why does PVC or pod creation fail due to not finding the Kubernetes secret?](/docs/containers?topic=containers-cos_secret_access_fails#cos_secret_access_fails)

* [Resolving the issue](/docs/containers?topic=containers-cos_secret_access_fails#cos-secret-resolve)

[Why is the transport endpoint not connected?](/docs/containers?topic=containers-cos_transport_ts_connect#cos_transport_ts_connect)

[Why do I see transport endpoint not connected errors when using the {{site.data.keyword.cos_full_notm}} cluster add-on?](/docs/containers?topic=containers-cos_transport_ts_connect_addon#cos_transport_ts_connect_addon)

* [Verifying recovery by simulating an error](/docs/containers?topic=containers-cos_transport_ts_connect_addon#cos_transport_verify)

[Why do I see a volume mounting error when using the {{site.data.keyword.cos_full_notm}} plug-in?](/docs/containers?topic=containers-ts-cos-storage-dep#ts-cos-storage-dep)


### Portworx Storage
{: #sitemap_portworx_storage}


[Debugging Portworx failures](/docs/containers?topic=containers-debug_storage_px#debug_storage_px)

* [Checking whether the pod that mounts your storage instance is successfully deployed](/docs/containers?topic=containers-debug_storage_px#debug_storage_px_deploy)

* [Restarting your app pod](/docs/containers?topic=containers-debug_storage_px#debug_storage_px_restart)

* [Verifying that the Portworx storage driver and plug-in pods show a status of **Running**](/docs/containers?topic=containers-debug_storage_px#debug_storage_px_driver_plugin)

* [Checking and updating the kubectl CLI version](/docs/containers?topic=containers-debug_storage_px#debug_storage_px_cli)

* [Updating Helm charts](/docs/containers?topic=containers-debug_storage_px#debug_storage_px_helm)

[Debugging your Portworx installation](/docs/containers?topic=containers-debug-portworx#debug-portworx)

* [Step 1: Verifying the {{site.data.keyword.cloud_notm}} catalog information](/docs/containers?topic=containers-debug-portworx#px-verify-catalog)

* [Step 2: Verifying the cluster setup](/docs/containers?topic=containers-debug-portworx#px-verify-cluster)

* [Step 3: Reach out to Portworx and IBM](/docs/containers?topic=containers-debug-portworx#px-support)

[Why does encryption fail with an invalid KMS endpoint?](/docs/containers?topic=containers-px-kms-endpoint#px-kms-endpoint)


## Getting help and support for your cluster
{: #sitemap_getting_help_and_support_for_your_cluster}


[Getting help and support for your cluster](/docs/containers?topic=containers-get-help#get-help)

* [Get your cluster details](/docs/containers?topic=containers-get-help#cluster-details)

* [Open a support case](/docs/containers?topic=containers-get-help#support-case)


## Service limitations and quotas
{: #sitemap_service_limitations_and_quotas}


[Service limitations and quotas](/docs/containers?topic=containers-limitations#limitations)

* [Service and quota limitations](/docs/containers?topic=containers-limitations#tech_limits)

* [Classic cluster limitations](/docs/containers?topic=containers-limitations#classic_limits)

    * [Compute](/docs/containers?topic=containers-limitations#classic_compute_limit)

    * [Networking](/docs/containers?topic=containers-limitations#classic_networking_limit)

    * [Storage](/docs/containers?topic=containers-limitations#classic_storage_limit)

* [Classic user access](/docs/containers?topic=containers-limitations#classic_access_limit)

* [VPC cluster limitations](/docs/containers?topic=containers-limitations#ks_vpc_gen2_limits)

    * [Compute](/docs/containers?topic=containers-limitations#vpc_gen2_compute_limit)

    * [Networking](/docs/containers?topic=containers-limitations#vpc_gen2_networking_limit)

    * [Storage](/docs/containers?topic=containers-limitations#vpc_gen2_storage_limit)

* [VPC user access](/docs/containers?topic=containers-limitations#vpc_access_limit)


## Requesting access to allowlisted features
{: #sitemap_requesting_access_to_allowlisted_features}


[Requesting access to allowlisted features](/docs/containers?topic=containers-allowlist-request#allowlist-request)

* [Standard, Advanced, or Premium support accounts](/docs/containers?topic=containers-allowlist-request#allowlist-standard)

* [Basic support accounts](/docs/containers?topic=containers-allowlist-request#allowlist-basic)
