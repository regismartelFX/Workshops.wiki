## General:
- [Azure Site Recovery documentation](https://learn.microsoft.com/en-us/azure/site-recovery/)  
- Azure Site Recovery (ASR) is a DRaaS offered by Azure.  ASR offers support for multiple scenarios:  
    - Replication of physical servers from on-premises and third party service providers to Azure  
    - Windows and Linux VMs hosted in VMware and Hyper-V to Azure  
    - Windows VMs hosted in AWS to Azure  
    - Windows and Linux VMs in Azure Stack to Azure  
    - 🖥️ Windows and Linux VMs in one Azure region to another Azure region:  
        - The following design demonstrate the architecture elements needed before replicating VMs:  
        ![Architecture elements needed before replicating VMs](https://github.com/regismartelFX/Workshops/blob/main/Operational%20Excellence/.wiki%20images/317920bb-8a9b-4a85-8c35-441078be99b3.png)  
        - The following design demonstrate the architecture elements in play when VMs are replicated:  
        ![Architecture elements in play when VMs are replicated](https://github.com/regismartelFX/Workshops/blob/main/Operational%20Excellence/.wiki%20images/17add507-90e4-48b2-a624-17eda8fae700.png)  
        - The following design demonstrate the architecture elements after a failover has occurred:  
        ![Architecture elements after a failover has occurred](https://github.com/regismartelFX/Workshops/blob/main/Operational%20Excellence/.wiki%20images/4813baff-7dd8-4516-a18b-7e6e808a42d5.png)         
        - 🚩 This is a one-way trip!  There is no turning around.  This is not HA, this is DR...  (VM01 => VM02 => VM03)  
        - You can test failovers in an isolated Test failover network  
    - ASR is an implementation of a "Active-passive with cold standby" [failover solution](https://learn.microsoft.com/en-us/azure/networking/disaster-recovery-dns-traffic-manager).  Other approaches exists but there is always a balancing act between disaster recovery readiness and cost management.   
    - 🚩 [Failover isn't automatic](https://docs.microsoft.com/en-us/azure/site-recovery/site-recovery-faq#is-failover-automatic-)
    - Use [recovery plans](https://docs.microsoft.com/en-us/azure/site-recovery/recovery-plan-overview) to gather machines into recovery groups in order to define a systematic recovery process