## On-premises:
- [Cloud management gateway (CMG)](https://learn.microsoft.com/en-us/mem/configmgr/core/clients/manage/cmg/overview)
  - You also don't need to expose your on-premises infrastructure to the internet.

## IaaS:
- VM:
  - [Automatic VM guest patching](https://learn.microsoft.com/en-us/azure/virtual-machines/automatic-vm-guest-patching)
    - Patches classified as Critical or Security - only - are automatically downloaded and applied on the VM.
  - 🖥️ [Update Management in Azure Automation](https://learn.microsoft.com/en-us/azure/automation/update-management/overview)
    - 🚩 Some Linux distributions are not able to classify updates properly.


## PaaS / SaaS:

- As per [Microsoft shared responsibility model](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility#division-of-responsibility):
  - You not responsible for patching the OS in the PaaS model.  However, patching the application is a shared responsibility.
  - You are responsible for patching neither the OS nor the application in the SaaS model.