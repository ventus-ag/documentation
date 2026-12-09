---
title: Server Groups
weight: 12
---
___
On this page, you can find an explanation of how to create, delete Server Groups and instructions for other steps to manage Server Groups in the Cloud Console.

# Table of contents
- [Table of contents](#table-of-contents)
  - [Server Group](#server-group)
  - [Server Groups page](#server-groups-page)
  - [Create Server Group](#create-server-group)
  - [Add Virtual Machine to Server Group](#add-virtual-machine-to-server-group)
  - [Delete Server Group](#delete-server-group)

## Server Group
Server Group defines how its Virtual Machines are placed on physical hosts: on the same host or on different hosts.
For example, place VMs on different hosts to keep your application available if one host fails.

Each Server Group has one of the following **policies**:
- *Affinity* - VMs must run on the same physical host. Otherwise, the VM will not be created.
- *Anti-affinity* - VMs must run on different physical hosts. Otherwise, the VM will not be created.
- *Soft affinity* - VMs run on the same physical host when possible. Otherwise, the VM can be created on another host.
- *Soft anti-affinity* - VMs run on different physical hosts when possible. Otherwise, the VM can be created on a shared host.

{{% notice note %}}
📌 Server Group can be assigned to the VM only during VM creation and cannot be changed later. 

ℹ️ Server Group can be deleted only if it has no VMs.  
{{% /notice %}} 


## Server Groups page
To get to the *Server Groups page*, select the **Virtual Machines** from the VIRTUAL DATACENTER block in the *side-bar menu* and click the **SERVER GROUPS TAB**:
![](../../../assets/images/vms/1.png?width=15pc&classes=border,shadow)
![](../../../assets/images/vms/40.png?width=20pc&classes=border,shadow) 

On this page you can find all created Server Groups in the current Project, with the *Create button, Search bar* and *Actions icon*, which opens a list of available management actions for the selected Server Group.  
This list also includes the default Server Groups that were created automatically during the [K8S Cluster](https://docs.ventuscloud.eu/products/kubernetes/kubernetes-cluster/) creation.

![](../../../assets/images/vms/39.png?classes=border,shadow) 

For each Server Group, the table shows:
- *Name* and *ID* of the Server Group;
- *Policy* - main Server Group rule: 
  - **affinity** - VMs must run on the same physical host. Otherwise, the VM will not be created.
  - **anti-affinity** - VMs must run on different physical hosts. Otherwise, the VM will not be created.
  - **soft affinity** - VMs run on the same physical host when possible. Otherwise, the VM can be created on another host.
  - **soft anti-affinity** - VMs run on different physical hosts when possible. Otherwise, the VM can be created on a shared host;
- *Max servers per host* - the maximum number of VMs from this group on one physical host (only for the Anti-affinity policy);
- *Members count* and *Members* - the number and the list of VMs in the Server Group;
- *Region* - the region where the Server Group is created.

**Actions** icon opens the next list of available management actions for the selected Server Group:
- *Delete* - permanently removes the Server Group. Server Group can be deleted only if it has no VMs.

## Create Server Group
To create new Server Group, do the following:
- go to the *Server Groups page* and click on the CREATE SERVER GROUP icon in the upper left corner;
- fill in the form on the next opened *Create server group window* and click on the CREATE icon:
  - *Name* - specify a name for the Server Group.
  - *Policy* - choose the placement policy for VMs in this group (see [Server Group](#server-group));  
    by default, "Anti-affinity" is pre-selected.
  - *Max servers per host* - optional; available only for the Anti-affinity policy;  
    specify the maximum number of VMs from this group per physical host;  
    if not specified, only 1 VM per host is allowed.

![](../../../assets/images/vms/38.png?width=30pc&classes=border,shadow)

After these steps, the newly created Server Group will be added to the *Server Groups page*.

## Add Virtual Machine to Server Group

{{% notice note %}}
📌 A Server Group can be assigned only during VM creation and cannot be changed later.
{{% /notice %}}

To add a VM in a Server Group, do the following:
- ensure that you have created a Server Group (see [Create Server Group](https://docs.ventuscloud.eu/products/compute/server-groups/#create-server-group));
- go to the *Virtual Machines page* and click on the CREATE VM icon in the upper left corner;
- fill in the standard VM creation form (see [Create Linux Virtual Machine](#create-linux-virtual-machine) or [Create Windows Virtual Machine](#create-windows-virtual-machine) for details);
- check the **Advanced settings** checkbox at the bottom of the form to expand additional options;
- select the required Server Group in the *Server group* field and click on the CREATE icon.

![](../../../assets/images/vms/41.png?width=30pc&classes=border,shadow)

After these steps, the VM will be created according to the policy of the selected Server Group and will be added to its *Members* list on the *Server Groups page*.

{{% notice note %}}
ℹ️ With the **Affinity** or **Anti-affinity** policy, the VM will not be created if no physical host meets the policy (or the *Max servers per host* limit).
In this case, the VM will get the ERROR status.  

With the **Soft affinity** or **Soft anti-affinity** policy, the VM will still be created.
{{% /notice %}}

## Delete Server Group

{{% notice note %}}
📌 A Server Group can be deleted only if it has no VMs. Delete its VMs first.
{{% /notice %}}

To delete the Server Group, do the following:
- identify this unnecessary Server Group on the *Server Groups page*;
- click on the **Actions** icon and select the **Delete** in the list of available options;
- confirm the Server Group deletion on the next opened *Confirmation window*.

After these steps, the selected Server Group will be deleted.
