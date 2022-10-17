## On-premises:
- [Cloud management gateway (CMG)](https://learn.microsoft.com/en-us/mem/configmgr/core/clients/manage/cmg/overview)
  - You don't need to expose your on-premises infrastructure to the internet.  

## IaaS:  
- VM:  
  - [Automatic VM guest patching](https://learn.microsoft.com/en-us/azure/virtual-machines/automatic-vm-guest-patching)  
    - Patches classified as Critical or Security - only - are automatically downloaded and applied on the VM.  
  - 🖥️ [Update Management in Azure Automation](https://learn.microsoft.com/en-us/azure/automation/update-management/overview)  
    - 🚩 [Update classification](https://learn.microsoft.com/en-ca/azure/automation/update-management/overview#update-classifications) shown and reported for Linux by Update Management may be incorrect.  

## PaaS / SaaS:  
- Depending on the Cloud model you use, the responsibilities change. As you move from IaaS, to PaaS and then to SaaS, you’ll find that you are responsible for less and the cloud service provider is responsible for more.  
    ![Separation of responsibility](https://github.com/regismartelFX/Workshops/blob/main/Operational%20Excellence/.wiki%20images/ed000143-d7d8-46dd-9c8c-c503d99ec4d7.png)  
- As per [Microsoft shared responsibility model](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility#division-of-responsibility):  
  - You not responsible for patching the OS in the PaaS model.  However, patching the application is a shared responsibility.  
    ![Patching the application is a shared responsibility](https://github.com/regismartelFX/Workshops/blob/main/Operational%20Excellence/.wiki%20images/7b19d9f7-4489-4f5a-8f8f-a95187fc61a9.png)  
  - You are responsible for patching neither the OS nor the application in the SaaS model.  

## Integration with Service Now:  
- By using [Azure Automation spoke](https://docs.servicenow.com/bundle/tokyo-employee-service-management/page/administer/integrationhub-store-spokes/concept/azure-automation.html), one can integrate ServiceNow instance with Azure Automation and manage cloud-based automation and configuration services from a ServiceNow instance.  
