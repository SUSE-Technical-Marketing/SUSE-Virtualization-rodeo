---
slug: harvester-portworx-overview
id: eu8fvp8sytmr
type: challenge
title: Your first VM with SUSE Virtualization
teaser: Understand VM provisioning
tabs:
- id: qb6uoe5rxt6s
  title: Terminal
  type: terminal
  hostname: cloud-client
  cmd: su - root
- id: ioqbebe5ywu6
  title: Rancher UI
  type: service
  hostname: cloud-client
  path: /
  port: 91
- id: lvy0y4n1jwmr
  title: Harvester UI
  type: service
  hostname: cloud-client
  path: /
  port: 90
difficulty: basic
timelimit: 28800
enhanced_loading: null
---

Connecting to SUSE Virtualization
=====

In this lab, we will be interacting with SUSE Virtualization using SUSE Rancher Prime. Rancher Prime provides a unified interface for managing Kubernetes clusters, including SUSE Virtualization.

### Logging in to the Rancher Prime UI

Let's open the [button label="Rancher" variant="success"](tab-1) tab.

Log in to Rancher Prime, if necessary, with the following credentials:

- Username:

```txt
admin
```

- Password:

```txt
[[ Instruqt-Var key="RANCHER_PASSWORD" hostname="cloud-client" ]]
```

### Accessing the SUSE Virtualization Cluster

From the Rancher Prime UI, select the `Virtualization Management` menu item from the left-hand menu. Then select the `harvester` cluster from the menu

![01-connect_to_cluster.gif](../assets/01-connect_to_cluster.gif)

### The SUSE Virtualization UI

It is also possible to log in to SUSE Virtualization using the built in management interface. Although we will not be using this interface in this lab, it is available for your reference.

Let's open the [button label="Harvester UI" variant="success"](tab-2) tab.

Log in to Rancher Prime, if necessary, with the following credentials:

- Username:

```txt
admin
```

- Password:

```txt
Portworx123!
```

### The Command Line Interface

This lab has also been configured with a command line interface. Kubectl has been pre-configured to connect to the SUSE Virtualization cluster.

Let's open the [button label="Terminal" variant="success"](tab-0) tab.

Run the following command to test connectivity:

```bash,run
kubectl get nodes
```

Kubevirt Storage Concepts
=====

Kubevirt (and more specifically, the [containerized data importer](https://github.com/kubevirt/containerized-data-importer)) adds some additional CRDs that provide some useful features for managing data volumes for VMs. Let's take a look at some of the key concepts.

## Data Volumes

One of the most common use cases for virtual machines is template based provisioning. It is rare that anyone installs a new VM using an ISO, instead we create templates that our users can clone from. Kubernetes doesn't have built in support for cloning (at least in the way we need it), and why would they? A PV attached to a container is only storing the unique persistent data. The image the container runs is stored elsewhere in a registry.

Data volumes solve this problem by providing an abstraction on top of Persistent Volume Claims (PVCs) that allows declarative image management.

Data volumes are deployed as a Kubernetes custom resource definition (CRD). The CRD is called `DataVolume` and is part of the `kubevirt.io` API group. Let's take a look at the definition of a DataVolume:

```yaml
apiVersion: cdi.kubevirt.io/v1beta1
kind: DataVolume
metadata:
  name: vm-test
  namespace: default
spec:
  source:
    http:
      url: "https://download.opensuse.org/repositories/Cloud:/Images:/Leap_15.6/images/openSUSE-Leap-15.6.x86_64-NoCloud.qcow2"
  storage:
    volumeMode: Block
    storageClassName: longhorn-vm
    accessModes:
      - ReadWriteMany
    resources:
      requests:
        storage: 10Gi
```

Notice that the `DataVolume` specifies a `source` and a `storage` section. The `source` section defines where the data for the volume comes from. In this case, we are using an HTTP URL to download the image. The `storage` section defines the storage class and size of the volume. Applying the above `DataVolume` will create a new volume and download the image from the specified URL. It is possible to have a blank source (which just creates a PVC) as well as a source that clones an existing PVC.

There is no need to apply the above manifest now, we will have lots of practice deploying virtual machines later.

## Storage Profiles

In the above `DataVolume` example, we specified a few parameters to tell the CSI driver what sort of storage we wanted, but what if we don't know what storage parameters are available? Or maybe we would like to set some defaults for our users? This is the job of the Storage Profile.
Storage Profile is the resource that serves the information about recommended parameters for the PVC.

This can be used by CDI controllers when creating a PVC for DV. That way the DataVolume can be simplified and if the properties are missing, defaults can be applied from the StorageProfile.

Storage profiles are automatically created when a new storage class is created. It will use a set of default parameters provided by the CDI operator, but the values can be overridden.

Let's look at the configuration parameters of the `longhorn-vm` storage profile that is used to provide storage for VMs.

```bash,run
kubectl get storageprofile px-csi-vm -o yaml
```

Notice that our `.spec` node is blank. This means that the defaults provided by the CDI operator are being used. These defaults can be viewed in the `.status` node.

Most notably, the ClaimPropertySets define the access modes and volume modes that are supported by the storage profile. In this case, we are using `ReadWriteMany` access mode and `Block` volume mode.

This means that all new volumes created using the `px-csi-vm` storage profile will be created with 2 replicas and will support `ReadWriteMany` access mode and `Block` volume mode.


> [!NOTE]
> RWX block volumes are essential for VM storage as it allows for live migration of VMs between nodes.



That's it for this lesson! Click the `Check` button to move on!