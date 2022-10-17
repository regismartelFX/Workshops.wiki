## General:
- Change Tracking and Inventory:
    - Extends visibility for in-VM changes.
    - Allows tracking changes in VM hosted in Azure, on-premises, and other cloud environments.
    - Makes use of Azure Security Center File Integrity Monitoring (FIM) to examines operating system and application files, and Windows Registry.
    - Forwards data to Azure Monitor Logs, and this collected data is stored in a Log Analytics workspace.
- 🖥️ Items that are tracked by Change Tracking and Inventory include:
    - Windows software - Native  
    - Linux software (packages) - Native  
    - Windows and Linux files - Requires ASC FIM
    - Windows registry keys - Requires ASC FIM
    - Windows services - Native  
    - Linux daemons - Native  
- Requirements and limitations
    - 🚩 The File Integrity Monitoring (FIM) feature is available only when Azure Defender for servers is enabled. This will cause addition charges.
    - FIM uploads data to the same Log Analytics workspace as the one created to store data from Change Tracking and Inventory.
    - 🚩 There is [multiple limitations](https://learn.microsoft.com/en-us/azure/automation/change-tracking/overview?tabs=python-2#current-limitations) related to inventory & change tracking that are to be reviewed.

## Integration with Service Now:
- [IT Asset Management](https://www.servicenow.com/products/it-asset-management/what-is-itam.html):  
        *ITAM joins financial, inventory, contractual and risk management to manage the lifecycle of these assets including tactical and strategic decisions.*  
    - Service Now ITAM offer can be integreted with Azure and other cloud providers through an application called [Cloud Insights](https://docs.servicenow.com/en-US/bundle/tokyo-it-asset-management/page/product/cloud-insights/reference/cloud-insights-landing-page.html).  
    - Manage software licenses, hardware assets, and cloud assets with intuitive work flows and life cycle visibility.  Ref.: [Tokyo IT Asset Management](https://downloads.docs.servicenow.com/pdf/enus/servicenow-tokyo-it-asset-management-enus.pdf) documentation.  
- [IT Operations Management](https://docs.servicenow.com/bundle/tokyo-it-operations-management/page/product/it-operations-management/reference/r_ITOMApplications.html):  
        *Get better visibility into your infrastructure and services, prevent service outages, and expand your organization's operational agility.*  
    - The [ServiceNow Discovery application](https://docs.servicenow.com/bundle/tokyo-employee-service-management/page/product/service-mapping/reference/azure-resource-inventory-pattern.html) uses the Azure Inventory pattern for discovering resources available through Azure.  
    - You can configure the service to [auto-update the latest resource information](https://docs.servicenow.com/bundle/tokyo-it-operations-management/page/product/it-operations-management/concept/microsoft-azure-alert-driven-discovery.html) in the Configuration Management Database (CMDB) without waiting for the next scheduled Cloud Discovery to run.  
    - [Analytics and Reporting Solutions](https://docs.servicenow.com/bundle/tokyo-it-operations-management/page/use/dashboards/application-content-packs/cloud-resources-content-pack.html) contain prepackaged Performance Analytics and Reporting content for use with other Now Platform products.  
        - [Cloud Resources dashboard](https://docs.servicenow.com/bundle/tokyo-it-operations-management/page/use/dashboards/application-content-packs/cloud-resources-dashboard.html)  
        - [Cloud Resources Inventory dashboard](https://docs.servicenow.com/bundle/tokyo-it-operations-management/page/use/dashboards/application-content-packs/cloud-resources-inventory-dashboard.html)  
