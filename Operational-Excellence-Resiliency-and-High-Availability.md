## Resiliency:
Resiliency is a system’s ability to recover from failures and continue to function.

### [Regions:](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy#locally-redundant-storage)
- Each Azure region features datacenters deployed within a latency-defined perimeter and connected through a dedicated regional low-latency network.
- 🚩 [Not all resources may be deployed in all regions](https://azure.microsoft.com/en-ca/explore/global-infrastructure/products-by-region/?regions=canada-central,canada-east&products=all&rar=false).

### [Locally redundant storage:](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy#locally-redundant-storage)
- Locally redundant storage (LRS) replicates your storage account three times within a single data center in the primary region.
- LRS is the lowest-cost redundancy option.

### [Availability sets:](https://learn.microsoft.com/en-us/azure/virtual-machines/availability-set-overview#how-do-availability-sets-work)
- Ensure that the virtual machines deployed on Azure are distributed across multiple isolated hardware nodes in a cluster.
- Virtual machine in an availability set is assigned an update domain and a fault domain by the underlying Azure platform.
    - Fault domains define the group of virtual machines that share a common power source and network switch.
    - Update domains indicate groups of virtual machines and underlying physical hardware that can be rebooted at the same time when the Azure platform undergoes periodic maintenance.
    - VMs are also aligned with disk fault domains. This alignment ensures that all the managed disks attached to a VM are within the same fault domains.
    ![Fault domains and Update domains](https://github.com/regismartelFX/Workshops/blob/main/Operational%20Excellence/.wiki%20images/a750a1f1-6a8a-4179-8345-d6ed17cc1f82.png)

### [Availability zones:](https://learn.microsoft.com/en-us/azure/availability-zones/az-overview?context=%2Fazure%2Fvirtual-machines%2Fcontext%2Fcontext#availability-zones)
- 🖥️ Azure availability zones are physically separate locations within each Azure region that are tolerant to local failures.
- Connected by a high-performance network with a round-trip latency of less than 2ms.
- Effectively equivalent to a deployment in separate fault and update domains.
- 🚩 [Not all regions have availability zones](https://learn.microsoft.com/en-us/azure/availability-zones/az-region#azure-regions-with-availability-zones).
- 🚩 [Not all resources availaible in a given region may be provisionned in all 3 zones](https://learn.microsoft.com/en-us/azure/azure-resource-manager/troubleshooting/error-sku-not-available?tabs=azure-cli).
- 


Building resilient systems on Azure is a shared responsibility.
Cross-region replication
Pairings