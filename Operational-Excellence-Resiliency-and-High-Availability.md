## Resiliency:
Resiliency is a system’s ability to recover from failures and continue to function.

Azure offers various services that targets Compute or Storage resources and that may be combined to reach an equilibrium between resiliency and cost management.

### [Regions](https://learn.microsoft.com/en-us/azure/availability-zones/az-overview#regions):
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

### [Zone-redundant storage:](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy#zone-redundant-storage)
- Zone-redundant storage (ZRS) replicates your storage account synchronously across three Azure availability zones in the primary region.
- Data is still accessible for both read and write operations even if a zone becomes unavailable.
- ZRS is recommended for restricting replication of data to a particular country or region to meet data governance requirements.

### [Cross-region replication:](https://learn.microsoft.com/en-us/azure/availability-zones/cross-region-replication-azure#cross-region-replication)
- Asynchronously replicates the same applications and data across other Azure regions for disaster recovery protection.
- 🚩 Not all Azure services automatically replicate data or automatically fall back from a failed region to cross-replicate to another enabled region. In these scenarios, recovery and replication must be configured by the customer.

### [Geo-redundant storage:](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy#redundancy-in-a-secondary-region)
- Replicates the data in your storage account to a secondary region that is hundreds of miles away from the primary region
    - 🚩 The [paired secondary region](https://learn.microsoft.com/en-us/azure/availability-zones/cross-region-replication-azure#azure-cross-region-replication-pairings-for-all-geographies) is determined based on the primary region, and can't be changed.
- You can configure your storage account for [read access to the secondary region](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy#read-access-to-data-in-the-secondary-region).
- Using [Geo-zone-redundant storage](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy#geo-zone-redundant-storage), you can combine the high availability provided by redundancy across availability zones with protection from regional outages provided by geo-replication.
    - 🚩 The data in the secondary region remains locally redundant, it is not spread across separate availability zones.
- Read-access geo-zone-redundant storage combines read access to the secondary region and geo-zone-redundant storage, offering intra-regional and inter-regional high availability and disaster protection for your applications.  
- 🚩 Not all [redundancy options are supported](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy#supported-azure-storage-services) by each Azure Storage service.
- 🖥️ Redundancy options also applies to resources that manage data.   Ex.:
    - [Recovery Services vault](https://learn.microsoft.com/en-us/azure/backup/backup-create-rs-vault#set-storage-redundancy)
    - [Azure SQL Managed Instance backup storage](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/automated-backups-overview?view=azuresql)

### To sum up: [Reliability with Microsoft Azure](https://azure.microsoft.com/files/Features/Reliability/AzureResiliencyInfographic.pdf)

## High Availability:

High availability is a quality of computing infrastructure that allows it to continue functioning, even when some of its components fail.

The following three elements are essential to a highly available system:
- Redundancy — ensuring that any elements critical to system operations have an additional, redundant component that can take over in case of failure.- Monitoring — collecting data from a running system and detecting when a component fails or stops responding.
- Failover — a mechanism that can switch automatically from the currently active component to a redundant component, if monitoring shows a failure of the active component.

Building resilient systems on Azure is a shared responsibility.

Architecture styles:
- [N-tier architecture on virtual machines](https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/n-tier#n-tier-architecture-on-virtual-machines)
- [High Availability Across Availability Zones](https://github.com/regismartelFX/Workshops/blob/main/Operational%20Excellence/.wiki%20images/500524e0-e367-4e1c-bab0-b9d793cb4372.png)
- [Multi-region N-tier application](https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/n-tier/multi-region-sql-server#architecture)
- [Highly available multi-region web application](https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/app-service-web-app/multi-region#architecture)
