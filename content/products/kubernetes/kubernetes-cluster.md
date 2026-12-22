---
title: K8S Cluster
weight: 10
---
___
On this page, you can find an explanation of how to create, resize, delete Kubernetes Cluster and instructions for other steps to manage Kubernetes Cluster and its Node Pools in the Cloud Console.

# Table of contents
- [Table of contents](#table-of-contents)
  - [Clusters page](#clusters-page)
  - [Create Cluster](#create-cluster)
    - [Worker Node Image and Disk Driver](#worker-node-image-and-disk-driver)
  - [Cluster details page](#cluster-details-page)
  - [Node Pools Management](#node-pools-management)
    - [Node Pool Types and Scaling Behavior](#node-pool-types-and-scaling-behavior)
    - [Create Node Pool](#create-node-pool)
    - [Resize Node Pool](#resize-node-pool)
    - [Change Node Pool Flavor](#change-node-pool-flavor)
    - [Change Node Pool Image](#change-node-pool-image)
    - [Configure Node Pool](#configure-node-pool)
    - [Node Labels and Taints](#node-labels-and-taints)
    - [Upgrade Node Pool](#upgrade-node-pool)
  - [Cluster Features](#cluster-features)
    - [Enable OS Upgrade](#enable-os-upgrade)
    - [Change Network Driver](#change-network-driver)
    - [Switch Floating IPs of the Nodes](#switch-floating-ips-of-the-nodes)
  - [Upgrade Cluster](#upgrade-cluster)
  - [Rotate Certificate Authority](#rotate-certificate-authority)
  - [Download kubeconfig file](#download-kubeconfig-file)
  - [Delete Cluster](#delete-cluster)


## Clusters page
To get to the *Clusters page*, select the **Clusters** from the VIRTUAL DATACENTER block in the *side-bar menu*:
![](../../../assets/images/clusters/1.png?width=15pc&classes=border,shadow)  

On this page you can find all created Kubernetes Clusters in the current Project of the selected Organization, with the *Create button, Search bar* and *Actions icon* which opens a list of available management actions for the selected Cluster:
![](../../../assets/images/clusters/2.png?classes=border,shadow)   

**Actions** icon opens the next list of available management actions:
- *Download kubeconfig file* - this option is used to get the kubeconfig file, that pertains to the selected Cluster;
- *Delete* - this option is for Cluster removing.

## Create Cluster
To create new Cluster, do the following:
- go to the *Clusters page* and click on the CREATE CLUSTER icon in the upper left corner;
- fill in the form on the next opened *Create Cluster window* and click on the CREATE icon:

![](../../../assets/images/clusters/3.png?width=30pc&classes=border,shadow) 
  - *Name* - set a name for the Cluster;
  - *Cluster Template* - select the template that will be used to create Cluster;     
  - *Master Flavor* - select the size of the Cluster master-nodes (min is VC-2);  
      Available flavors for nodes (master or worker):
       ![](../../../assets/images/clusters/37.png?width=30pc&classes=border,shadow) 
      💡 If you need a custom flavor, you can request it via support.
  - *Node Flavor* - select the size of the Cluster worker-nodes (min is VC-2);  
  - *Worker node image* - keep the *Cluster template image* or select another OS image for the worker-nodes;  
    💡 the image also sets the disk driver of the worker-nodes - see [Worker Node Image and Disk Driver](#worker-node-image-and-disk-driver);  
  - *Key pair* - select the SSH Keypair that was previously created on the *Keypair page* or create a new one;   
    💡 SSH Keypair you will use to configure in the Cluster servers for ssh access;    
  - *Docker image size (GB)* - provide the preferred disc size where container images will be stored;  
    💡 the range - from 50 GB to 1000 GB;  
  - *Master Count* - set how many master-nodes the Cluster will contain;   
    💡 for production environments, use at least 3 master-nodes;  
  - *Node Count* - set how many worker-nodes the Cluster will contain;     
  - *Enable auto-scaling* - if you choose to enable this option, please set the  limits of node count;  
    💡 the max count is 10 nodes; 
  - *Accessible on private network only* - if you choose this option, the nodes get no floating IPs: they reach the internet through the router of the cluster network under one address, and the Kubernetes API and the nodes answer on the private network only;  
    💡 this option can be changed later - see [Switch Floating IPs of the Nodes](#switch-floating-ips-of-the-nodes);  
  - *Cluster settings* - expand this section to set up the new Cluster:
    - *Features* - switch on the optional cluster features you want to enable (see [Cluster Features](#cluster-features) for the full list of available features and storage options);
    - *Networking* > *Network driver (CNI)* - select *flannel* or *Cilium* (see [Change Network Driver](#change-network-driver)).

![](../../../assets/images/clusters/39.png?width=30pc&classes=border,shadow)

{{% notice note %}}
💡 All features and the network driver selected during creation can be changed later from the *Cluster details page*. See [Cluster Features](#cluster-features).
{{% /notice %}}

After these steps, the newly created Cluster will be added to the *Clusters page* with the status CREATE_COMPLETE.  
Estimate creation time about 5 minutes.

### Worker Node Image and Disk Driver

The *Worker node image* list shows the OS images of the Cluster's operating system that are available in the Project. Each image is shown with its name, OS version and disk driver. Master-nodes always use the image of the Cluster Template.

The disk driver decides how many volumes a node can attach:
- *virtio-blk (default)* - the best disk performance, but a node can attach only about 24 volumes;
- *virtio-scsi* - a node can attach many more volumes, at roughly 20-30 % lower disk performance.

Choose a *virtio-scsi* image for worker-nodes that host many persistent volumes - for example, many small databases on one node. Keep *virtio-blk* for everything else.

![](../../../assets/images/clusters/45.png?width=30pc&classes=border,shadow)

{{% notice note %}}
📌 A Node Pool keeps its disk driver for its whole life. To move workloads to another disk driver, add a new Node Pool on an image with that driver (see [Create Node Pool](#create-node-pool)).
{{% /notice %}}

## Cluster details page
To open the *Cluster details page*, click on the **Name** of the corresponding Cluster:
![](../../../assets/images/clusters/7.png?classes=border,shadow)

This action will redirect you to the *Cluster details page*, where you can find:  
- Cluster **details area** with actual information about it - Status, Health, Kube Version, Created timestamp, CA Expires date; Current Master Nodes count, Flavor and Connection section with API Address and, for a Cluster without floating IPs, its Egress IP:  

![](../../../assets/images/clusters/29.png?classes=border,shadow)

  - *CA Expires* - the date when the Certificate Authority of the Cluster expires. A tag *expires in Nd* appears next to it 90 days before the expiry, turns red 30 days before it and shows *expired* afterwards. Rotate the CA before it expires - see [Rotate Certificate Authority](#rotate-certificate-authority);
  - *Egress IP* - the single public address under which the nodes of a Cluster without floating IPs reach the internet. Allow this address in the external firewalls your workloads connect to.

- panel with available **quick actions** include management actions with this cluster such as: delete, download kubeconfig file and cluster upgrade:
![](../../../assets/images/clusters/30.png?width=15pc&classes=border,shadow)

- transition to the NODE POOLS, SETTINGS and LABELS pages related to this Cluster:  
![](../../../assets/images/clusters/31.png?width=20pc&classes=border,shadow)
  
**NODE POOLS TAB** - opens the *Cluster Node Pools page* where you can find all available Node Pools of corresponding Cluster with their details; add, delete, resize, change the flavor and the image, and configure autoscaling, node labels and taints for individual Node Pools.  

💡 More information about the **node pools management** will be provided in the following sections.  
![](../../../assets/images/clusters/32.png?classes=border,shadow)  

**SETTINGS TAB** - opens the *Cluster Settings page* where you can find all available optional **clusters features** that can be switched on or off to extend the cluster's capabilities, together with the networking settings of the Cluster. 

💡 More information about the **cluster features** will be provided in the following sections.  
![](../../../assets/images/clusters/43.png?width=45pc&classes=border,shadow)  

**LABELS TAB** - opens the *Cluster Labels page* with some additional information about this cluster:
![](../../../assets/images/clusters/33.png?classes=border,shadow) 

## Node Pools Management

The **NODE POOLS** tab displays all node pools within the selected Kubernetes cluster, showing their current status, node count, flavor specifications, and base images. Each node pool can be managed independently with different scaling and configuration options.

### Node Pool Types and Scaling Behavior

**Master Node Pool (default-master):**  
- Supports horizontal scaling up only (1→2→3 nodes)
- Cannot be scaled down once additional nodes are added
- Critical for cluster control plane high availability
- **Flavor**: Can be changed at any time using **Actions > Change Flavor** (see [Change Node Pool Flavor](#change-node-pool-flavor))
- **Image**: Always the image of the Cluster Template; it changes with the cluster upgrade
- **Labels and taints**: Managed by the platform, the **Configure** action is not available
- **Upgrade**: Requires whole cluster upgrade using **Action Button > Upgrade**

**Worker Node Pool (default-worker):**  
- Supports bidirectional scaling (scale up and down)
- Configurable autoscaling can be enabled or disabled
- Handles application workload distribution
- **Flavor**: Can be changed at any time using **Actions > Change Flavor** (see [Change Node Pool Flavor](#change-node-pool-flavor))
- **Image**: Can be changed at any time using **Actions > Change Image** (see [Change Node Pool Image](#change-node-pool-image))
- **Labels and taints**: Set using **Actions > Configure** (see [Node Labels and Taints](#node-labels-and-taints))
- **Upgrade**: Requires whole cluster upgrade using **Action Button > Upgrade**
- Cannot be deleted

**Additional Node Pools** (added with the **ADD NODE POOL** button):  
- Support the same actions as the Worker Node Pool
- **Upgrade**: Upgraded on their own using **Actions > Upgrade** (see [Upgrade Node Pool](#upgrade-node-pool))
- Can be deleted using **Actions > Delete**

### Create Node Pool

When creating new node pools using the **ADD NODE POOL** button, administrators can:

- **Kubernetes Version**: Deploy node pools with different Kubernetes versions than the cluster default
- **Node Sizing**: Configure specific node flavors and resource allocations
- **Node Image**: Keep the *Cluster template image* or select an OS image with the disk driver the pool needs (see [Worker Node Image and Disk Driver](#worker-node-image-and-disk-driver))
- **Autoscaling Options**: 
  - Enable autoscaling with minimum and maximum node limits
  - Create fixed-size pools without autoscaling
- **Custom Configuration**: Define node labels and taints to dedicate the pool to a specific workload (see [Node Labels and Taints](#node-labels-and-taints))
- **Independent Upgrades**: Create and upgrade separate node pools to newer versions independently

![](../../../assets/images/clusters/25.png?width=30pc&classes=border,shadow)

### Resize Node Pool

To resize the Node Pool, do the following:
- identify the Node Pool, that you want to resize, on the *Cluster details page*;
- click on the **Actions** icon  and select the **Resize** in the list of available options;
- update the count of Worker-nodes in the Node Pool on the opened *Resize Node Pool window* and click on the RESIZE icon:

![](../../../assets/images/clusters/27.png?width=30pc&classes=border,shadow)

💡 If Autoscaling is enabled for the Node Pool, the autoscaler may change this count later within its minimum and maximum node count.

### Change Node Pool Flavor

The flavor of an existing Node Pool can be changed at any time, for both master and worker Node Pools. Use it when the current flavor no longer fits the workload - for example, when the control plane needs more memory or when worker nodes have to run heavier applications.

To change the flavor of the Node Pool, do the following:
- identify the Node Pool, that you want to change, on the *Cluster details page*;
- click on the **Actions** icon and select the **Change Flavor** in the list of available options;
- select the new flavor for the selected Node Pool on the opened *Change Flavor window* and click on the CHANGE FLAVOR icon:

![](../../../assets/images/clusters/44.png?width=30pc&classes=border,shadow)

{{% notice note %}}
📌 Every node of the Node Pool is resized in place to the new flavor, one batch at a time. A node restarts during its resize, so the pods on it are restarted as well; the data on its disks and the persistent volumes are kept. Run important workloads with several replicas, and for a master Node Pool plan the change for a cluster with at least 3 master-nodes to keep the control plane available.
{{% /notice %}}

### Change Node Pool Image

The OS image of a worker Node Pool can be changed without upgrading the Cluster. Worker-nodes do not upgrade their OS automatically: they change it only with their image, on a cluster upgrade or with this action. Use it to move a Node Pool to a newer image of its OS.

To change the image of the Node Pool, do the following:
- identify the Node Pool, that you want to change, on the *Cluster details page*;
- click on the **Actions** icon and select the **Change Image** in the list of available options;
- select the new image for the selected Node Pool on the opened *Change Image window* and click on the CHANGE IMAGE icon:

![](../../../assets/images/clusters/46.png?width=30pc&classes=border,shadow)

The *Change Image window* offers only the images with the disk driver of the current image of the Node Pool; images with another disk driver are shown disabled. A different disk driver needs a new Node Pool (see [Worker Node Image and Disk Driver](#worker-node-image-and-disk-driver)).

{{% notice warning %}}
⚠️ Every node of the Node Pool is rebuilt on the new image, one at a time. Pods on a node restart while it rebuilds. Data on node-local disks is lost; persistent volumes are kept.
{{% /notice %}}

{{% notice tip %}}
💡 If the image change of a Node Pool failed, open the *Change Image window* again and select its current image: the nodes that were left on the old image are rebuilt.
{{% /notice %}}

The **Change Image** action is not available for the master Node Pool, whose image follows the Cluster Template. A Node Pool that runs another OS than the Cluster changes its image only with its template - see [Upgrade Node Pool](#upgrade-node-pool).

### Configure Node Pool

The *Configure Node Pool window* holds the autoscaling settings of the Node Pool together with its node labels and taints.

To configure the Node Pool, do the following:
- identify the Node Pool, that you want to configure, on the *Cluster details page*;
- click on the **Actions** icon and select the **Configure** in the list of available options;
- enable or disable the Autoscaling and change the minimum and maximum node count, add or remove node labels and taints, then click on the SAVE icon:

![](../../../assets/images/clusters/28.png?width=30pc&classes=border,shadow)

The **Configure** action is available for worker Node Pools only.

### Node Labels and Taints

**Node labels** are key/value pairs that mark the nodes of a pool with a property - a hardware class, an owner team, or a workload type. A pod picks such nodes with a `nodeSelector`.

**Taints** work in the opposite direction: a tainted node repels every pod that does not explicitly tolerate the taint. This keeps a pool reserved instead of merely preferred.

They are used together when a Node Pool must be dedicated to one workload:
- the label lets the right pod *select* the pool;
- the taint stops every other pod from landing on it.

Typical cases are database or stateful workloads that must not share nodes with the rest of the cluster, GPU pools that should only run GPU jobs, and pools with a licensed or expensive flavor.

Taint effects:
- *NoSchedule* - new pods without a matching toleration are not scheduled on the node;
- *PreferNoSchedule* - the scheduler avoids the node, but may still use it if no other node fits;
- *NoExecute* - new pods are not scheduled and the running pods without a matching toleration are evicted.

When you add labels and taints, keep in mind:
- a key is a name such as `team`, optionally with a DNS prefix such as `example.com/team`; a value may contain letters, digits, `.`, `_` and `-` (up to 63 characters);
- every taint needs an effect; one key can be used in several taints with different effects;
- the label keys `magnum.openstack.org/role` and `magnum.openstack.org/nodegroup` and the taint keys starting with `node-role.kubernetes.io/` or `node.kubernetes.io/` are reserved by the platform;
- saving replaces the whole set: the rows you remove are deleted from the nodes;
- labels and taints are applied to the existing nodes of the pool without recreating them, and to every node added to the pool later.

**Example.** The Node Pool `test-pool` gets the label `compute=database` and the taint `compute=database:NoSchedule`. Only a pod that selects the label and tolerates the taint is scheduled on this pool:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: postgres
spec:
  nodeSelector:
    compute: database
  tolerations:
    - key: compute
      operator: Equal
      value: database
      effect: NoSchedule
  containers:
    - name: postgres
      image: postgres:16
```

A pod without this toleration is never scheduled on `test-pool`, even when the pool is idle.

### Upgrade Node Pool

Additional Node Pools are upgraded on their own; the default master and worker Node Pools are upgraded together with the Cluster (see [Upgrade Cluster](#upgrade-cluster)).

To upgrade the Node Pool, do the following:
- identify the Node Pool, that you want to upgrade, on the *Cluster details page*;
- click on the **Actions** icon  and select the **Upgrade** in the list of available options;
- select the version to which you want to upgrade the selected Node Pool on the opened *Upgrade Node Pool window* and click on the UPGRADE icon:

![](../../../assets/images/clusters/47.png?width=30pc&classes=border,shadow)

💡 The list shows the versions of the Node Pool's OS that are equal to or higher than the current one. Choose the current version to re-apply the configuration.

{{% notice warning %}}
⚠️ When the selected version brings another OS image, every node of the Node Pool is rebuilt on it, one at a time: pods on a node restart while it rebuilds, data on node-local disks is lost, persistent volumes are kept. A Node Pool is never rebuilt onto another disk driver - if the new OS image uses another disk driver, the Node Pool keeps its current image. Use [Change Image](#change-node-pool-image) to move it to an image of its own disk driver, or add a Node Pool on the new image.
{{% /notice %}}

## Cluster Features

Kubernetes clusters support a set of optional features that can be switched on or off to extend the cluster's capabilities. These features can be enabled during [Cluster creation](#create-cluster) or changed at any time from the *Cluster details page*.

{{% notice note %}}
📌 The list below reflects the features available at the moment and will be expanded over time.
{{% /notice %}}

To manage cluster features, do the following:
- go to the *Cluster details page*;
- open the SETTINGS tab;
- switch the required features on or off and click on the SAVE icon:

![](../../../assets/images/clusters/40.png?width=45pc&classes=border,shadow)

**Features**
- *Enable Metrics Server for resource usage monitoring*;
- *Enable Kubernetes Dashboard web UI*;
- *Enable OpenStack cloud provider integration*;
- *Automatically replace unhealthy nodes*;
- *Enable cluster autoscaler for automatic node scaling*;
- *Enable automatic OS upgrades on control plane nodes* (see [Enable OS Upgrade](#enable-os-upgrade));
- *Enable NVIDIA GPU Operator for GPU workloads*.  
  💡 Enable this option only if your cluster has GPU nodes.

**Networking**
- *Cluster network (CNI) driver* - *flannel* or *Cilium* (see [Change Network Driver](#change-network-driver));
- *Floating IP on every node* (see [Switch Floating IPs of the Nodes](#switch-floating-ips-of-the-nodes)).

**Storage**
- *Enable Cinder CSI plugin for block storage volumes*.

After these steps, the selected features will be applied to the Cluster.

### Enable OS Upgrade

Automatic OS upgrades keep the operating system of the control plane nodes (master-nodes) patched and up to date, so they receive security and stability fixes without manual intervention. Worker-nodes change their OS only with their image: on a [cluster upgrade](#upgrade-cluster) or with [Change Node Pool Image](#change-node-pool-image).

To enable automatic OS upgrades, do the following:
- go to the *Cluster details page*;
- open the SETTINGS tab;
- switch on the *Enable automatic OS upgrades on control plane nodes* option and click on the SAVE icon:

![](../../../assets/images/clusters/41.png?width=45pc&classes=border,shadow)

After these steps, the master-nodes of the Cluster will be upgraded to the latest available OS version automatically.

{{% notice tip %}}
💡 The upgrade does not start immediately after you enable the option. Each master-node is scheduled its own upgrade time, so the nodes are updated one at a time rather than all at once. This keeps the control plane available during the OS upgrade.
{{% /notice %}}

💡 This option is available for Fedora CoreOS clusters.

### Change Network Driver

The network driver (CNI) connects the pods of the Cluster with each other. Two drivers are available:
- *flannel* - lightweight VXLAN overlay network; NetworkPolicies are not enforced;
- *Cilium* - eBPF networking that enforces Kubernetes NetworkPolicies; needs Kubernetes 1.30 or newer.

Choose *Cilium* when you need NetworkPolicies to isolate namespaces or applications from each other; *flannel* is enough when every pod may talk to every other pod.

The network driver is selected in *Cluster settings* during [Cluster creation](#create-cluster) and can be switched later in both directions. To change the network driver, do the following:
- go to the *Cluster details page*;
- open the SETTINGS tab;
- select the network driver in the *Networking* group and click on the SAVE icon;
- read the warning and confirm the switch on the opened *Switch network driver window*:

![](../../../assets/images/clusters/48.png?width=30pc&classes=border,shadow)

{{% notice warning %}}
⚠️ Switching the network driver replaces the cluster network: all pods are restarted and workloads are unavailable for a few minutes. Plan the switch for a maintenance window. After switching back to flannel, NetworkPolicies are no longer enforced.
{{% /notice %}}

💡 *Cilium* is offered only for a Cluster with Kubernetes 1.30 or newer. Upgrade an older Cluster first - see [Upgrade Cluster](#upgrade-cluster).

### Switch Floating IPs of the Nodes

The *Floating IP on every node* option decides how the Cluster is reachable:
- **On** - every node has its own public address for its internet traffic, and the Kubernetes API and the nodes answer on public addresses too;
- **Off** - the nodes reach the internet through the router of the cluster network under one address (the *Egress IP* on the *Cluster details page*), and the Kubernetes API and the nodes answer on the private network only.

The option is set with *Accessible on private network only* during [Cluster creation](#create-cluster). To switch it later, do the following:
- go to the *Cluster details page*;
- open the SETTINGS tab;
- switch the *Floating IP on every node* option in the *Networking* group and click on the SAVE icon;
- read the warning and confirm the change on the opened *Confirmation window*:

![](../../../assets/images/clusters/49.png?width=30pc&classes=border,shadow)

{{% notice note %}}
📌 Floating IPs are switched on their own. If you changed other settings too, save them first or undo them.
{{% /notice %}}

When you switch the floating IPs **off**:
- every node loses its floating IP and reaches the internet through the cluster router, under one address;
- the Kubernetes API moves to its private address: download the [kubeconfig file](#download-kubeconfig-file) again and connect from the private network - for example, from a VM in the same network or over a VPN;
- SSH and NodePort services stop answering on the public addresses of the nodes;
- all nodes are updated at once.

When you switch the floating IPs **on**:
- every node gets a new floating IP, not the one it had before;
- the Kubernetes API moves to a public address: download the [kubeconfig file](#download-kubeconfig-file) again;
- all control plane nodes restart their services at once, so the Kubernetes API is unavailable for a short time; workloads keep running;
- the Project needs free floating IP quota for every node.

## Upgrade Cluster

{{% notice note %}}
📌 For cluster upgrading you can select only a version that is higher than current one or you can choose the current version to re-apply the configuration.
{{% /notice %}}

To upgrade the Cluster, do the following:
- identify the Cluster, that you want to upgrade, on the *Clusters page*;
- go to the *Cluster details page*;
- click on the **Actions** icon  and select the **Upgrade** in the list of available options;

![](../../../assets/images/clusters/34.png?width=15pc&classes=border,shadow)

- select the version to which you want to upgrade the selected Cluster on the opened *Upgrade Cluster window* and click on the UPGRADE icon:

![](../../../assets/images/clusters/23.png?width=30pc&classes=border,shadow)

When the selected version brings another OS image, the *Upgrade Cluster window* shows a warning:
- the worker-nodes are rebuilt one at a time on the new OS image during the upgrade: pods on a node restart while it rebuilds, data on node-local disks is lost, persistent volumes are kept;
- a Node Pool is never rebuilt onto another disk driver: if the new OS image uses another disk driver than the worker-nodes, they keep their current image.

![](../../../assets/images/clusters/50.png?width=30pc&classes=border,shadow)

After these steps, the selected Cluster will be upgraded after a few minutes with the status UPDATE_COMPLETE.  

## Rotate Certificate Authority

Rotating the Certificate Authority (CA) replaces the cluster's CA certificates and keys. Use it for regular security compliance or when the current certificates are compromised or approaching expiry. The *CA Expires* field on the [Cluster details page](#cluster-details-page) shows when the current CA expires and warns you 90 days in advance.

{{% notice note %}}
📌 After a CA rotation the previous cluster credentials become invalid. Download a new [kubeconfig file](#download-kubeconfig-file) to continue accessing the cluster.
{{% /notice %}}

To rotate the cluster CA, do the following:
- go to the *Cluster details page*;
- click on the **Actions** icon and select the **Rotate CA** in the list of available options;
- confirm the CA rotation on the next opened *Confirmation window*:

![](../../../assets/images/clusters/42.png?width=15pc&classes=border,shadow)

After these steps, the cluster CA will be rotated after a few minutes.

## Download kubeconfig file

{{% notice note %}}
💡 The kubeconfig file is required to configure access to a cluster and switch between multiple clusters, multiple users, and with different authentication mechanisms such as passwords or tokens.
{{% /notice %}}

To download the kubeconfig file that pertains to Cluster, do the following:
- identify this desired Cluster on the *Clusters page*;
- click on the **Actions** icon and select the **Download kubeconfig file** in the list of available options.  

After these steps, the *kubeconfig file* will be downloaded. 

Also, you can download the kubeconfig file from *Cluster details page*, by clicking on the appropriative **quick actions** icon there:

![](../../../assets/images/clusters/35.png?width=15pc&classes=border,shadow)



## Delete Cluster
To delete the Cluster, do the following:
- identify this unnecessary Cluster on the *Clusters page*;
- click on the **Actions** icon and select the **Delete** in the list of available options;
- confirm the Cluster deletion on the next opened *Confirmation window*. 

After these steps, the selected Cluster will be deleted after a few minutes.  

Also, you can delete the Cluster from *Cluster details page*, by clicking on the appropriative **quick actions** icon there:
![](../../../assets/images/clusters/36.png?width=10pc&classes=border,shadow)
